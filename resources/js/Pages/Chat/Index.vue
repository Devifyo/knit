<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick, watch } from 'vue';
import { Head, usePage } from '@inertiajs/vue3';
import { ChatBubbleLeftRightIcon, MagnifyingGlassIcon, PaperAirplaneIcon, XMarkIcon, UserGroupIcon, ArrowDownIcon } from '@heroicons/vue/24/outline';
import { Avatar, Modal } from '@/Components/ui';
import { useTenant } from '@/Composables/useTenant';

const props = defineProps({ messages: Array });
const me = usePage().props.auth.user;
const { tenant } = useTenant();
const channel = tenant.value?.id ? `tenant.${tenant.value.id}.chat` : null;
const messages = ref([...props.messages]);
const online = ref([]);
const membersOpen = ref(false);
const searching = ref(false);
const query = ref('');
const searchInput = ref(null);
const composer = ref(null);
const box = ref(null);
const draft = ref('');
const sending = ref(false);
const error = ref('');
const unread = ref(0);
const starters = [
    ['Share an update', 'Quick update — '],
    ['Ask a question', 'Can someone help me with '],
    ['Plan a check-in', 'When is everyone free for a team check-in?'],
];
const results = computed(() => {
    const term = query.value.trim().toLowerCase();
    return messages.value.filter(m => !term || [m.author, m.body].some(v => v?.toLowerCase().includes(term)));
});

function scrollDown() {
    nextTick(() => {
        if (box.value) box.value.scrollTop = box.value.scrollHeight;
        unread.value = 0;
    });
}
function nearBottom() {
    const el = box.value;
    return !el || el.scrollHeight - el.scrollTop - el.clientHeight < 48;
}
function toggleSearch() {
    searching.value = !searching.value;
    query.value = '';
    if (searching.value) nextTick(() => searchInput.value?.focus());
    else scrollDown();
}
function start(text) {
    draft.value = text;
    nextTick(() => composer.value?.focus());
}
watch(draft, async () => {
    await nextTick();
    if (!composer.value) return;
    composer.value.style.height = 'auto';
    composer.value.style.height = composer.value.scrollHeight + 'px';
});
async function send() {
    const body = draft.value.trim();
    if (!body || sending.value) return;
    sending.value = true;
    error.value = '';
    try {
        const { data } = await window.axios.post('/chat', { body }, { headers: { Accept: 'application/json' } });
        if (!data?.id) throw new Error('Missing message');
        if (!messages.value.some(m => m.id === data.id)) messages.value.push(data);
        draft.value = '';
        if (searching.value) toggleSearch();
        scrollDown();
    } catch (e) {
        error.value = e.response?.data?.errors?.body?.[0] || 'Message could not be sent. Your draft is here to try again.';
    } finally {
        sending.value = false;
        nextTick(() => composer.value?.focus());
    }
}
function onEnter(event) {
    if (event.shiftKey || event.isComposing) return;
    event.preventDefault();
    send();
}
onMounted(() => {
    if (messages.value.length) scrollDown();
    if (!channel || !window.Echo) return;
    window.Echo.join(channel)
        .here(users => { online.value = users; })
        .joining(user => { if (!online.value.some(u => u.id === user.id)) online.value.push(user); })
        .leaving(user => { online.value = online.value.filter(u => u.id !== user.id); })
        .listen('.ChatMessageSent', message => {
            if (messages.value.some(m => m.id === message.id)) return;
            const follow = nearBottom() && !searching.value;
            messages.value.push(message);
            if (follow) scrollDown();
            else unread.value++;
        });
});
onBeforeUnmount(() => { if (channel) window.Echo?.leave(channel); });
</script>

<template>
    <Head title="Team chat"/>
    <section class="chat mx-auto flex min-h-[390px] max-w-[1080px] flex-col overflow-hidden rounded-[22px] border border-hairline bg-surface shadow-e1">
        <header class="flex items-center gap-3 border-b border-hairline px-4 py-4 sm:px-6 sm:py-5">
            <span class="brand-wash hidden size-12 place-items-center rounded-2xl text-[var(--brand)] sm:grid"><ChatBubbleLeftRightIcon class="size-6"/></span>
            <div class="mr-auto">
                <h1 class="text-xl font-semibold tracking-tight">Team chat</h1>
                <p class="mt-1 hidden text-sm text-muted sm:block">Shared with everyone in this workspace</p>
            </div>
            <button class="flex items-center gap-2 rounded-xl px-2 py-2 text-sm text-muted hover:bg-sunken" aria-label="Online members" @click="membersOpen=true">
                <span class="hidden -space-x-2 md:flex">
                    <Avatar v-for="u in online.slice(0,4)" :key="u.id" :name="u.name" class="ring-2 ring-surface"/>
                </span>
                <span v-if="online.length" class="size-2 rounded-full bg-emerald-500"/>
                <UserGroupIcon v-else class="size-5"/>
                <span v-if="online.length" class="whitespace-nowrap">{{ online.length }} online</span>
                <span v-else class="hidden sm:inline">Members</span>
            </button>
            <button class="grid size-10 shrink-0 place-items-center rounded-xl border border-hairline text-ink-soft hover:bg-sunken" :aria-expanded="searching" aria-label="Search messages" @click="toggleSearch">
                <component :is="searching ? XMarkIcon : MagnifyingGlassIcon" class="size-5"/>
            </button>
        </header>
        <div v-if="searching" class="flex items-center gap-3 border-b border-hairline bg-canvas px-5 py-3">
            <MagnifyingGlassIcon class="size-5 text-muted"/>
            <input ref="searchInput" v-model="query" aria-label="Search recent messages" class="min-w-0 flex-1 text-sm" placeholder="Search recent messages or names" @keydown.esc="toggleSearch"/>
            <span class="text-xs text-muted">{{ results.length }} of {{ messages.length }}</span>
        </div>
        <div ref="box" class="chat-log flex min-h-0 flex-1 flex-col overflow-y-auto overscroll-contain p-4 sm:p-6" role="log" aria-label="Team messages" @scroll="nearBottom() && (unread=0)">
            <div v-if="!messages.length" class="m-auto py-3 text-center">
                <svg class="mx-auto mb-4 w-32 text-[var(--brand)] sm:w-40" viewBox="0 0 160 104" aria-hidden="true">
                    <circle cx="80" cy="52" r="51" fill="currentColor" opacity=".08"/>
                    <g transform="rotate(9 100 56)">
                        <path d="M82 33h42q10 0 10 10v24q0 10-10 10h-4v13l-17-13H82q-10 0-10-10V43q0-10 10-10" fill="var(--brand)"/>
                        <path d="M94 54h26m-26 9h17" stroke="white" stroke-width="3" stroke-linecap="round"/>
                    </g>
                    <g transform="rotate(-8 58 44)">
                        <path d="M37 17h43q12 0 12 12v24q0 12-12 12H57L39 79V65h-2q-12 0-12-12V29q0-12 12-12Z" fill="var(--color-surface)" stroke="currentColor" stroke-width="2"/>
                        <circle v-for="x in [45,58,71]" :key="x" :cx="x" cy="41" r="3.5" fill="currentColor"/>
                    </g>
                    <path d="M117 6v14m-7-7h14M13 64v10m-5-5h10" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                </svg>
                <h2 class="text-xl font-semibold tracking-tight sm:text-2xl">Start the conversation</h2>
                <p class="mx-auto mt-2 max-w-sm text-sm leading-relaxed text-muted">Share what you’re working on or ask your team a question.</p>
                <div class="mt-5 flex flex-wrap justify-center gap-2">
                    <button v-for="[label,text] in starters" :key="label" class="rounded-full border border-hairline bg-surface px-4 py-2.5 text-[13px] font-medium text-ink-soft hover:bg-sunken" @click="start(text)">{{ label }}</button>
                </div>
            </div>
            <p v-else-if="!results.length" class="m-auto text-sm text-muted">No matches in recent messages.</p>
            <div v-else class="space-y-5">
                <article v-for="m in results" :key="m.id" class="flex items-start gap-3" :class="{'flex-row-reverse':m.user_id===me.id}">
                    <Avatar :name="m.author || '?'"/>
                    <div class="flex min-w-0 max-w-[80%] flex-col sm:max-w-[68%]" :class="m.user_id===me.id ? 'items-end' : 'items-start'">
                        <div class="mb-1.5 flex flex-wrap items-baseline gap-2">
                            <strong class="text-[13px] font-semibold">{{ m.user_id===me.id ? 'You' : m.author || 'Team member' }}</strong>
                            <time class="text-xs text-muted">{{ m.at }}</time>
                        </div>
                        <p class="rounded-2xl px-4 py-2.5 text-[15px] leading-relaxed whitespace-pre-wrap wrap-anywhere" :class="m.user_id===me.id ? 'rounded-tr-sm bg-brand text-white':'rounded-tl-sm bg-sunken'">{{ m.body }}</p>
                    </div>
                </article>
            </div>
        </div>
        <button v-if="unread && !searching" class="mx-auto mb-2 flex items-center gap-2 rounded-full bg-brand px-4 py-2 text-sm text-white" @click="scrollDown">{{ unread }} new <ArrowDownIcon class="size-4"/></button>
        <form class="p-3 pt-1 sm:p-5 sm:pt-1" @submit.prevent="send">
            <p v-if="error" role="alert" class="mb-2 text-sm text-critical">{{ error }}</p>
            <div class="flex items-end gap-2 rounded-2xl border border-hairline bg-canvas p-2 focus-within:border-brand focus-within:brand-ring">
                <textarea ref="composer" v-model="draft" :readonly="sending" rows="1" maxlength="2000" placeholder="Message your team…" aria-label="Message your team" class="max-h-32 min-h-11 min-w-0 flex-1 resize-none px-2 py-2.5 text-base leading-6 outline-none sm:px-3" @keydown.enter="onEnter"/>
                <button type="submit" aria-label="Send message" :disabled="!draft.trim() || sending" class="flex h-11 items-center justify-center gap-2 rounded-xl bg-brand px-3 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50 sm:px-5">
                    <span class="hidden sm:inline">{{ sending ? 'Sending…' : 'Send' }}</span><PaperAirplaneIcon class="size-5"/>
                </button>
            </div>
            <div class="mt-2 hidden justify-between px-1 text-xs text-muted sm:flex"><span>Enter to send · Shift + Enter for a new line</span><span>{{ draft.length }} / 2,000</span></div>
        </form>
        <Modal :open="membersOpen" title="Online now" @close="membersOpen=false">
            <p v-if="!online.length" class="text-sm text-muted">Online status is unavailable.</p>
            <div v-for="u in online" :key="u.id" class="flex items-center gap-3 py-2 text-sm"><Avatar :name="u.name"/>{{ u.name }} {{ u.id===me.id ? '(you)' : '' }}<span class="ml-auto size-2 rounded-full bg-emerald-500"/></div>
        </Modal>
    </section>
</template>

<style scoped>
.chat { height:calc(100dvh - 120px) }
.chat-log { background: radial-gradient(ellipse at center, color-mix(in srgb, var(--brand) 4%, transparent), transparent 75%) }
@media(min-width:1024px) { .chat { height:calc(100dvh - 144px) } }
@media(max-height:650px) { .chat-log svg { display:none } }
</style>
