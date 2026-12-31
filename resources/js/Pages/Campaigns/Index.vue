<script setup>
import { computed, ref } from 'vue';
import { Head, Link, useForm } from '@inertiajs/vue3';
import {
    PlusIcon, EnvelopeIcon, MegaphoneIcon, CalendarDaysIcon, MagnifyingGlassIcon,
    ChevronRightIcon, DocumentTextIcon, PaperAirplaneIcon, CursorArrowRaysIcon, EnvelopeOpenIcon,
} from '@heroicons/vue/24/outline';
import { Button, Input, Modal, EmptyState, Tag } from '@/Components/ui';
import TemplateGallery from '@/Components/marketing/TemplateGallery.vue';
import EmailPreview from '@/Components/marketing/EmailPreview.vue';

const props = defineProps({ campaigns: Array });
const templates = [
    { title: 'Welcome email', description: 'Introduce your team', icon: EnvelopeIcon, subject: 'Welcome! Here’s where to start', body: '<p>Hello,</p><p>Thanks for joining us. What would you like to accomplish first? Reply with your goals and our team will help you get started.</p>' },
    { title: 'Product update', description: 'Share a new release', icon: MegaphoneIcon, subject: 'What’s new this month', body: '<p>Hi there,</p><p>Here’s a look at what changed this month and how to try it.</p><p>[Add your release highlights here.]</p>' },
    { title: 'Event invitation', description: 'Invite your audience', icon: CalendarDaysIcon, subject: 'Join our next live session', body: '<p>Hello,</p><p>Join us for a live walkthrough on [date and time]. We’ll leave time for your questions.</p>', cta_label: 'Reserve a spot' },
];
const filter = ref('all');
const search = ref('');
const tabs = { all:'All', draft:'Drafts', sending:'Sending', sent:'Sent' };
const matches = status => props.campaigns.filter(c => status==='all' || status===c.status);
const visible = computed(() => matches(filter.value).filter(c =>
    [c.name,c.subject,c.audience].some(value => value?.toLowerCase().includes(search.value.trim().toLowerCase()))
));
const summary = computed(() => {
    const total = key => props.campaigns.reduce((sum,c) => sum + Number(c[key] || 0), 0);
    const sent = total('sent');
    const rate = key => (100 * total(key) / sent).toLocaleString(undefined,{maximumFractionDigits:1}) + '%';
    return sent ? [
        ['Emails sent',sent.toLocaleString(),PaperAirplaneIcon],
        ['Open rate',rate('opens'),EnvelopeOpenIcon],
        ['Click rate',rate('clicks'),CursorArrowRaysIcon],
    ] : [];
});
const open = ref(false);
const preview = ref(false);
const form = useForm({ name:'', subject:'', subject_b:'', body:'', cta_label:'', cta_url:'', audience:'contacts' });
function create(item) {
    form.reset();
    form.clearErrors();
    if (item) {
        form.name = item.title;
        form.subject = item.subject;
        form.body = item.body;
        form.cta_label = item.cta_label || '';
    }
    preview.value = false;
    open.value = true;
}
function submit() {
    if (form.processing) return;
    form.post('/campaigns', { onSuccess: () => { open.value = false; } });
}
</script>

<template>
    <Head title="Email campaigns"/>
    <div class="space-y-8">
        <header class="flex flex-wrap items-center justify-between gap-4">
            <div>
                <h1 class="text-xl font-semibold text-ink">Email campaigns</h1>
                <p class="mt-1 text-sm text-muted">Create emails, test subject lines and track engagement.</p>
            </div>
            <Button @click="create()"><PlusIcon class="size-5"/>New campaign</Button>
        </header>
        <div v-if="summary.length" class="grid gap-px overflow-hidden rounded-2xl border border-hairline bg-hairline sm:grid-cols-3">
            <div v-for="[label,value,icon] in summary" :key="label" class="flex items-center gap-4 bg-surface p-5">
                <span class="brand-wash grid size-11 place-items-center rounded-xl text-[var(--brand)]"><component :is="icon" class="size-5"/></span>
                <div><p class="text-sm text-muted">{{ label }}</p><strong class="text-2xl font-semibold tracking-tight">{{ value }}</strong></div>
            </div>
        </div>
        <TemplateGallery :items="templates" :collapsed="campaigns.length > 5" @choose="create"/>
        <section class="overflow-hidden rounded-2xl border border-hairline bg-surface shadow-e1">
            <div v-if="campaigns.length" class="flex flex-wrap items-center justify-between gap-4 border-b border-hairline p-4 sm:px-5">
                <div class="flex flex-wrap gap-1" role="group" aria-label="Filter campaigns">
                    <template v-for="(label,status) in tabs" :key="status">
                        <button v-if="status !== 'sending' || matches(status).length || filter===status" :aria-pressed="filter===status" @click="filter=status"
                            class="flex items-center gap-2 rounded-lg px-3 py-2 text-[13px] font-medium text-muted hover:bg-sunken aria-pressed:brand-wash aria-pressed:text-ink">
                            {{ label }} <span class="text-xs tabular-nums opacity-75">{{ matches(status).length }}</span>
                        </button>
                    </template>
                </div>
                <label class="flex h-10 w-full items-center gap-2 rounded-xl border border-hairline bg-canvas px-3 focus-within:brand-ring sm:w-60">
                    <MagnifyingGlassIcon class="size-4 shrink-0 text-muted"/>
                    <input v-model="search" type="search" aria-label="Search campaigns" placeholder="Search campaigns" class="min-w-0 flex-1 text-sm outline-none"/>
                </label>
            </div>
            <template v-if="visible.length">
                <div class="campaign-row hidden border-b border-hairline bg-canvas py-3 text-xs font-medium text-muted md:grid">
                    <span>Campaign</span><span>Audience</span><span>Status</span><span>Last updated</span>
                </div>
                <Link v-for="c in visible" :key="c.id" :href="`/campaigns/${c.id}`" class="campaign-row grid border-b border-hairline-soft py-5 text-sm last:border-0 hover:bg-sunken/60">
                    <div class="flex min-w-0 items-center gap-3 max-md:col-span-3">
                        <span class="brand-wash grid size-10 shrink-0 place-items-center rounded-xl text-[var(--brand)]">
                            <component :is="c.status==='draft' ? DocumentTextIcon : PaperAirplaneIcon" class="size-5"/>
                        </span>
                        <div class="min-w-0">
                            <p class="truncate font-semibold">{{ c.name }}</p>
                            <p class="mt-1 truncate text-[13px] text-muted">
                                {{ c.status==='draft' ? c.subject : `${c.sent} sent · ${c.opens} opens · ${c.clicks} clicks` }}
                            </p>
                        </div>
                    </div>
                    <span class="text-[13px] text-ink-soft">{{ c.audience==='leads' ? 'All leads' : 'All contacts' }}</span>
                    <div><Tag :color="c.status==='sent' ? 'positive' : c.status==='sending' ? 'warning' : 'neutral'" dot class="capitalize">{{ c.status }}</Tag></div>
                    <span class="text-[13px] text-muted">{{ c.updated_at || c.sent_at }}</span>
                    <ChevronRightIcon class="size-4 text-muted max-md:hidden"/>
                </Link>
            </template>
            <EmptyState v-else-if="campaigns.length" title="No matching campaigns" description="Try another search or clear your filters.">
                <Button variant="secondary" @click="search='';filter='all'">Clear filters</Button>
            </EmptyState>
            <EmptyState v-else title="Create your first email" description="Choose a template above or write your own. You can review your draft before sending."/>
        </section>

        <Modal :open="open" title="New campaign" size="lg" @close="open=false">
            <form id="campaign-editor" class="space-y-5" @submit.prevent="submit">
                <div class="grid gap-4 sm:grid-cols-[1fr_200px]">
                    <Input v-model="form.name" label="Campaign name" placeholder="Internal name" :error="form.errors.name" required/>
                    <label class="text-xs font-medium text-muted">Audience
                        <select v-model="form.audience" class="mt-1.5 block h-10 w-full rounded-[10px] border border-hairline bg-surface px-3 text-sm text-ink">
                            <option value="contacts">All contacts</option><option value="leads">All leads</option>
                        </select>
                    </label>
                </div>
                <div class="grid gap-4 sm:grid-cols-2">
                    <Input v-model="form.subject" label="Subject line" :error="form.errors.subject" required/>
                    <Input v-model="form.subject_b" label="Second subject for A/B testing (optional)" :error="form.errors.subject_b"/>
                </div>
                <div>
                    <label class="mb-1.5 block text-xs font-medium text-muted" for="email-body">Email body (HTML)</label>
                    <textarea id="email-body" v-model="form.body" required rows="6" placeholder="Write your email here" class="w-full rounded-xl border border-hairline bg-canvas p-3 font-mono text-sm leading-relaxed"/>
                    <p v-if="form.errors.body" class="text-sm text-critical">{{ form.errors.body }}</p>
                </div>
                <div class="grid gap-4 sm:grid-cols-2">
                    <Input v-model="form.cta_label" label="Link text (optional)" placeholder="Learn more" :error="form.errors.cta_label"/>
                    <Input v-model="form.cta_url" label="Tracked URL (optional)" type="url" placeholder="https://" :error="form.errors.cta_url"/>
                </div>
                <button type="button" class="text-sm font-medium text-[var(--brand)]" :aria-expanded="preview" @click="preview=!preview">{{ preview ? 'Hide preview' : 'Preview email' }}</button>
                <EmailPreview v-if="preview" :email="form"/>
            </form>
            <template #footer>
                <Button variant="secondary" @click="open=false">Cancel</Button>
                <Button type="submit" form="campaign-editor" :loading="form.processing">Save draft</Button>
            </template>
        </Modal>
    </div>
</template>

<style scoped>
.campaign-row { grid-template-columns:minmax(0,1fr) 16% 15% 17% 16px; align-items:center; gap:12px; padding-inline:24px }
@media(max-width:767px){.campaign-row{grid-template-columns:repeat(3,auto);justify-content:space-between;padding-inline:16px;gap:12px 6px}}
</style>
