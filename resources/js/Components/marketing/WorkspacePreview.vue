<script setup>
import { ref, computed } from 'vue';
import {
    Squares2X2Icon, InboxIcon, UsersIcon, BriefcaseIcon, CheckCircleIcon,
    Bars3Icon, ViewColumnsIcon, PlusIcon, XMarkIcon, CalendarDaysIcon,
    ChartBarIcon, PaperAirplaneIcon, BoltIcon, CubeIcon, GlobeAltIcon,
} from '@heroicons/vue/24/outline';
import KnitLogo from './KnitLogo.vue';

const sections = [
    ['Dashboard', Squares2X2Icon], ['Inbox', InboxIcon], ['Contacts', UsersIcon],
    ['Deals', BriefcaseIcon], ['Tasks', CheckCircleIcon], ['Reports', ChartBarIcon],
];
const active = ref('Deals');
const list = ref(false);
const mobileStage = ref(0);
const deals = defineModel({ type: Array, required: true });
const props = defineProps({ groups: Array });
const stages = computed(() => props.groups.map(g => [g.name,g.color]));
const marks = [CubeIcon, BoltIcon, GlobeAltIcon, PaperAirplaneIcon];
const colors = ['#5265ed', '#ef794a', '#252b2e', '#158665'];
const money = n => '$' + n.toLocaleString('en-US');
const editor = ref(null);
const draft = ref({});
const editing = ref(null);
function edit(deal) {
    editing.value = deal;
    draft.value = deal ? { ...deal } : { name: '', amount: '', stage: mobileStage.value, contact: '', task: 'Follow up' };
    editor.value.showModal();
}
function save() {
    if (editing.value) Object.assign(editing.value, draft.value);
    else deals.value.unshift(draft.value);
    mobileStage.value = draft.value.stage;
    editor.value.close();
}
</script>

<template>
    <div id="product" class="preview mx-auto max-w-[1060px] scroll-mt-24 rounded-[22px] border border-white/70 bg-white/45 p-1.5 text-left text-[13px] text-[#25332f] shadow-[0_22px_55px_-18px_#092f3440] sm:p-2">
        <div class="overflow-hidden rounded-[15px] bg-white md:grid md:grid-cols-[165px_1fr] lg:grid-cols-[192px_1fr]">
            <aside class="border-[#e5eae6] bg-[#f8faf8] p-2 max-md:border-b md:border-r md:p-4">
                <KnitLogo class="mb-7 ml-2 mt-2 text-[23px] text-[#124c39] max-md:hidden" />
                <nav aria-label="Sample workspace" class="flex justify-between gap-1 md:flex-col">
                    <button v-for="[name, icon] in sections" :key="name" :aria-label="name" :aria-pressed="active === name"
                        class="flex min-h-9 items-center justify-center gap-2.5 rounded-lg px-2 font-medium text-[#54615c] hover:bg-black/5 aria-pressed:bg-[#dfefe6] aria-pressed:text-[#14593f] md:justify-start md:px-3"
                        @click="active = name">
                        <component :is="icon" class="size-[17px]" stroke-width="1.8" />
                        <span class="max-md:hidden">{{ name }}</span>
                    </button>
                </nav>
            </aside>
            <div class="min-w-0 p-3 sm:p-6">
                <div class="mb-5 flex flex-wrap items-center gap-2">
                    <h2 class="mr-auto text-lg font-semibold tracking-tight sm:text-[22px]">{{ active === 'Deals' ? 'Sales pipeline' : active }}</h2>
                    <template v-if="active === 'Deals'">
                        <div class="flex rounded-lg border border-[#dfe5e1] bg-[#f6f8f7] p-0.5">
                            <button v-for="(icon, i) in [ViewColumnsIcon, Bars3Icon]" :key="i" :aria-label="i ? 'List' : 'Board'" :aria-pressed="list === !!i" @click="list = !!i"
                                class="flex items-center gap-1.5 rounded-md px-2 py-1.5 text-xs font-medium text-slate-500 aria-pressed:bg-white aria-pressed:text-[#214635] aria-pressed:shadow-sm">
                                <component :is="icon" class="size-4" /><span class="hidden sm:inline">{{ i ? 'List' : 'Board' }}</span>
                            </button>
                        </div>
                        <button class="flex items-center gap-1.5 rounded-lg bg-[#14563f] px-3 py-2.5 text-xs font-medium text-white hover:bg-[#103f30]" aria-label="Add deal" @click="edit()">
                            <PlusIcon class="size-4" /><span class="hidden sm:inline">Add deal</span>
                        </button>
                    </template>
                </div>
                <div v-if="active === 'Deals' && !list" class="grid gap-3 sm:grid-cols-2 lg:grid-cols-4">
                    <select v-model="mobileStage" aria-label="Pipeline stage" class="sm:hidden">
                        <option v-for="(g, i) in groups" :key="g.name" :value="i">{{ g.name }} ({{ g.rows.length }})</option>
                    </select>
                    <div v-for="(g, index) in groups" :key="g.name" class="min-w-0 rounded-xl bg-[#f5f7f6] p-2" :class="{ 'max-sm:hidden': index !== mobileStage }">
                        <div class="hidden items-center gap-2 px-1 py-2 font-semibold sm:flex">
                            <span class="size-2 rounded-full" :style="{ background: g.color }" />{{ g.name }}
                            <span class="rounded bg-black/5 px-1.5 text-[11px] text-[#63716b]">{{ g.rows.length }}</span>
                        </div>
                        <p v-if="!g.rows.length" class="p-3 text-[#53665b]">Add a deal to this stage to get started.</p>
                        <button v-for="(d, i) in g.rows" :key="i" class="mt-2 block w-full rounded-[10px] border border-[#e4e9e6] bg-white p-3 text-left shadow-xs transition hover:-translate-y-0.5 hover:shadow-md" @click="edit(d)">
                            <span class="flex items-center gap-2 font-semibold tracking-tight">
                                <span class="grid size-6 shrink-0 place-items-center rounded-md text-white" :style="{ background: colors[d.stage] }"><component :is="marks[d.stage]" class="size-4" stroke-width="2"/></span>
                                <span class="truncate">{{ d.name }}</span>
                            </span>
                            <span class="mt-3 block text-[17px] font-semibold tracking-tight">{{ money(d.amount) }}</span>
                            <span class="mt-3 flex items-center gap-1 text-[11px] text-[#68736e]">
                                <CalendarDaysIcon class="size-3.5"/>{{ d.date || 'Unscheduled' }}
                                <span class="ml-auto grid size-6 place-items-center rounded-full bg-[#f6e3cc] text-[10px] font-semibold text-[#734726]">{{ d.contact.split(' ').map(n => n[0]).join('').slice(0,2) }}</span>
                            </span>
                        </button>
                    </div>
                </div>
                <div v-else-if="active === 'Reports'" class="space-y-6 py-4">
                    <div v-for="g in groups" :key="g.name">
                        <div class="mb-2 flex justify-between font-medium">{{ g.name }} · {{ g.rows.length }} deals <span>{{ money(g.total) }}</span></div>
                        <div class="h-4 rounded bg-[#f4f6f4]"><div class="h-full rounded" :style="{background:g.color,width:g.total / Math.max(1,...groups.map(x=>x.total))*100+'%'}"/></div>
                    </div>
                </div>
                <div v-else-if="active === 'Dashboard'" class="grid gap-3 sm:grid-cols-2">
                    <div v-for="g in groups" :key="g.name" class="rounded-xl border border-[#e1e9e4] p-6">
                        <div class="flex items-center gap-2 font-medium"><span class="size-2 rounded-full" :style="{background:g.color}"/>{{ g.name }}</div>
                        <p class="my-2 text-2xl font-semibold">{{ money(g.total) }}</p>
                        {{ g.rows.length }} deals
                    </div>
                </div>
                <template v-else>
                    <button v-for="(d, i) in deals" :key="i" class="flex w-full flex-wrap justify-between gap-2 border-t border-[#e4e9e6] py-3 hover:bg-[#f8faf8]" @click="edit(d)">
                        <strong>{{ ['Inbox','Contacts'].includes(active) ? d.contact : d.name }}</strong>
                        <span v-if="active==='Deals'">{{ stages[d.stage][0] }} · {{ money(d.amount) }}</span>
                        <span v-else>{{ active==='Contacts' ? d.name : d.task }}</span>
                    </button>
                </template>
            </div>
        </div>
        <dialog ref="editor" aria-label="Sample deal" class="fixed m-auto w-[min(90vw,380px)] rounded-2xl bg-white p-6 text-[#17362c] shadow-xl backdrop:bg-black/40">
            <form class="space-y-4" @submit.prevent="save">
                <div class="flex items-center justify-between text-xl font-semibold">Sample deal<button type="button" aria-label="Close" @click="editor.close()"><XMarkIcon class="size-5"/></button></div>
                <p>Changes stay in this preview until you leave the page.</p>
                <label>Company<input v-model="draft.name" required pattern=".*\S.*" maxlength="40"/></label>
                <label>Contact<input v-model="draft.contact" required pattern=".*\S.*" maxlength="40"/></label>
                <label>Value ($)<input v-model.number="draft.amount" type="number" min="0" max="99999999" required/></label>
                <label>Stage<select v-model="draft.stage"><option v-for="([name],i) in stages" :key="name" :value="i">{{ name }}</option></select></label>
                <button class="w-full rounded-lg bg-[#14563f] py-3 text-white">Save deal</button>
            </form>
        </dialog>
    </div>
</template>

<style scoped>
label { display:block; font-weight:500 }
input, select { display:block; width:100%; border:1px solid #ced7d2; border-radius:8px; padding:9px; margin-top:5px }
</style>
