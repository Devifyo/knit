<script setup>
import { ref, computed, watch } from 'vue';
import { Head, Link, router, useForm } from '@inertiajs/vue3';
import { Button, Input, DataTable, Tag, Modal } from '@/Components/ui';
import draggable from 'vuedraggable';
import ViewSwitch from '@/Components/ui/ViewSwitch.vue';
import {
    ArrowsRightLeftIcon, ArrowsUpDownIcon, ArrowUpRightIcon, CalendarDaysIcon, CheckCircleIcon,
    ClockIcon, DocumentDuplicateIcon, FunnelIcon, GlobeAltIcon, InboxIcon, LinkIcon,
    MagnifyingGlassIcon, MinusCircleIcon, PlusIcon, TagIcon, UsersIcon,
} from '@heroicons/vue/24/outline';
import { usePermissions } from '@/Composables/usePermissions';
import { useToastStore } from '@/Stores/toast';

const props = defineProps({ leads: Array, captureUrl: String });
const { can } = usePermissions();
const toast = useToastStore();

const sharing = ref(false);
async function copyCapture() {
    try {
        await navigator.clipboard.writeText(props.captureUrl);
        toast.success('Form link copied');
    } catch {
        toast.error('Select the link and copy it manually.');
    }
}
const open = ref(false);
const form = useForm({ name: '', email: '', phone: '', source: '' });
const submit = () => form.post('/leads', { preserveScroll: true, onSuccess: () => { open.value = false; form.reset(); } });

const convert = (id) => router.post(`/leads/${id}/convert`);
const scoreAi = (id) => router.post(`/leads/${id}/score`, {}, { preserveScroll: true });

const isBoard = ref(localStorage.getItem('knit-leads-view') !== 'list');
watch(isBoard, value => localStorage.setItem('knit-leads-view', value ? 'board' : 'list'));
const query = ref('');
const source = ref('');
const order = ref('Newest');
const sources = computed(() => [...new Set(props.leads.map(l => l.source).filter(Boolean))].sort());
const filtered = computed(() => {
    const term = query.value.toLowerCase().trim();
    const rows = props.leads.filter(l => (!isBoard.value || !l.converted)
        && (!source.value || source.value === l.source)
        && (!term || [l.name, l.email, l.source, l.assignee].some(v => v?.toLowerCase().includes(term))));
    if (order.value === 'Top score') rows.sort((a, b) => b.score - a.score);
    if (order.value === 'Name') rows.sort((a, b) => a.name.localeCompare(b.name));
    return rows;
});

const stages = [
    { id: 'new', title: 'New', color: '#6295fa', icon: InboxIcon },
    { id: 'working', title: 'Working', color: '#e9a032', icon: ClockIcon },
    { id: 'qualified', title: 'Qualified', color: '#19b88a', icon: CheckCircleIcon },
    { id: 'unqualified', title: 'Unqualified', color: '#989bad', icon: MinusCircleIcon },
];
const board = ref([]);
function resetBoard() {
    board.value = stages.map(s => ({ id: s.id, title: s.title, color: s.color, cards: filtered.value.filter(l => l.status === s.id) }));
}
watch(filtered, resetBoard, { immediate: true });

const moving = ref(false);
function move(card, status) {
    moving.value = true;
    router.patch(`/leads/${card.id}/move`, { status }, {
        preserveScroll: true, preserveState: true,
        onError: () => toast.error('Could not move lead'),
        onFinish: () => { moving.value = false; resetBoard(); },
    });
}
const displayName = name => name.replace(/\s*\(Demo\)$/, '').trim();
const initials = name => displayName(name).split(/\s+/).slice(0, 2).map(w => w[0]).join('').toUpperCase();
const avatarColors = ['#9b80ee', '#3cb9b3', '#e98b60', '#5e9dfd', '#de77ac', '#90b95d'];
const sourceIcon = value => ({ website: GlobeAltIcon, referral: UsersIcon, event: CalendarDaysIcon }[value?.toLowerCase()] || TagIcon);

const columns = [
    { key: 'name', label: 'Lead' },
    { key: 'email', label: 'Email' },
    { key: 'source', label: 'Source' },
    { key: 'score', label: 'Score', align: 'right', mono: true },
    { key: 'status', label: 'Status' },
    { key: 'actions', label: '', align: 'right' },
];
const statusColor = (s) => ({ new: 'info', working: 'warning', qualified: 'positive', unqualified: 'neutral' }[s] ?? 'neutral');
const scoreTone = (v) => v >= 60 ? 'high-score' : v >= 30 ? 'mid-score' : 'text-ink-soft';
</script>

<template>
    <Head title="Leads" />
    <div class="space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-4">
            <div>
                <h1 class="text-xl font-semibold text-ink">Leads</h1>
                <p class="mt-1 text-sm text-muted" aria-live="polite">
                    {{ filtered.length }} {{ isBoard ? 'in the pipeline' : 'in the list' }} · {{ filtered.filter(l => l.status === 'qualified' && !l.converted).length }} qualified
                    <span v-if="leads.length === 100"> · Latest 100 records</span>
                </p>
            </div>
            <div class="flex items-center gap-2">
                <Button variant="secondary" @click="sharing = true"><LinkIcon class="size-4"/>Share form</Button>
                <Button v-if="can('leads.manage')" @click="open = true"><PlusIcon class="size-4"/>Capture lead</Button>
            </div>
        </div>

        <div class="flex flex-wrap items-center gap-2 border-t border-hairline pt-5">
            <label class="control w-full sm:w-64">
                <MagnifyingGlassIcon class="size-4 shrink-0 text-muted"/>
                <input v-model="query" type="search" placeholder="Search leads…" aria-label="Search leads" class="min-w-0 flex-1 bg-transparent outline-none"/>
            </label>
            <label class="control max-w-44 flex-1 sm:flex-none">
                <FunnelIcon class="size-4 shrink-0"/>
                <select v-model="source" class="min-w-0 cursor-pointer bg-surface outline-none" aria-label="Filter by source">
                    <option value="">All sources</option>
                    <option v-for="s in sources" :key="s">{{ s }}</option>
                </select>
            </label>
            <label class="control flex-1 sm:flex-none">
                <ArrowsUpDownIcon class="size-4 shrink-0"/>
                <select v-model="order" class="min-w-0 cursor-pointer bg-surface outline-none" aria-label="Sort leads">
                    <option>Newest</option><option>Top score</option><option>Name</option>
                </select>
            </label>
            <ViewSwitch v-model="isBoard" grid-label="Board" class="ml-auto"/>
        </div>

        <div v-if="!filtered.length && (query || source)" class="rounded-xl border border-hairline bg-surface p-10 text-center">
            <p class="mb-3 font-medium text-ink">No matching leads</p>
            <Button variant="secondary" @click="query = ''; source = ''">Clear filters</Button>
        </div>
        <div v-else-if="isBoard" class="pipeline">
            <section v-for="(column, i) in board" :key="column.id" :style="{ '--accent': column.color }" class="lane">
                <header class="flex items-center gap-2 px-2 py-3">
                    <component :is="stages[i].icon" class="size-5 text-[var(--accent)]"/>
                    <h2 class="text-sm font-semibold text-ink">{{ column.title }}</h2>
                    <span class="ml-auto rounded-md bg-surface px-2 py-0.5 text-xs font-medium text-ink-soft">{{ column.cards.length }}</span>
                </header>
                <draggable :list="column.cards" group="leads" item-key="id" ghost-class="opacity-40"
                    :disabled="!can('leads.manage') || moving" :sort="false" :delay="180" :delay-on-touch-only="true"
                    filter="select" :prevent-on-filter="false" class="flex min-h-32 flex-1 flex-col gap-3"
                    @change="event => event.added && move(event.added.element, column.id)">
                    <template #item="{ element: card }">
                        <article class="rounded-xl border border-hairline bg-surface p-3.5 shadow-e1 transition hover:border-[var(--accent)] hover:shadow-e2" :class="can('leads.manage') && 'cursor-grab'">
                            <div class="flex items-center gap-2.5">
                                <span class="portrait" :style="{ '--tint': avatarColors[card.name.charCodeAt(0) % avatarColors.length] }">{{ initials(card.name) }}</span>
                                <Link :href="`/leads/${card.id}`" class="flex min-w-0 flex-1 items-center gap-1.5 text-sm font-semibold text-ink hover:underline" :title="card.name">
                                    <span class="truncate">{{ displayName(card.name) }}</span>
                                    <span v-if="card.name.endsWith('(Demo)')" class="text-[10px] font-medium text-muted">Demo</span>
                                </Link>
                                <label v-if="can('leads.manage')" class="relative shrink-0 rounded-md p-1 text-muted hover:bg-sunken focus-within:ring-2" title="Move to stage">
                                    <ArrowsRightLeftIcon class="size-4"/>
                                    <select class="absolute inset-0 w-full cursor-pointer opacity-0" :value="column.id" :aria-label="`Move ${card.name} to stage`" :disabled="moving" @change="move(card, $event.target.value); $event.target.value = column.id">
                                        <option v-for="stage in stages" :key="stage.id" :value="stage.id">{{ stage.title }}</option>
                                    </select>
                                </label>
                            </div>
                            <p class="my-3 truncate text-xs text-muted" :title="card.email">{{ card.email || 'No email address' }}</p>
                            <div class="flex items-center justify-between gap-2 border-t border-hairline pt-3 text-xs">
                                <span class="flex min-w-0 items-center gap-1.5 text-ink-soft">
                                    <component :is="sourceIcon(card.source)" class="size-4 shrink-0 text-muted"/>
                                    <span class="truncate" :title="card.source">{{ card.source || 'Unknown source' }}</span>
                                </span>
                                <span class="score" :class="scoreTone(card.score)" :title="`Lead score: ${card.score ?? '—'} / 100`">
                                    <span class="sr-only">Score</span>
                                    <span class="flex items-end gap-0.5" aria-hidden="true">
                                        <i v-for="n in 4" :key="n" class="w-[3px] rounded-sm bg-current" :class="card.score > (n-1)*25 ? '' : 'opacity-25'" :style="{ height: 3*n + 'px' }"/>
                                    </span>{{ card.score ?? '—' }}
                                </span>
                            </div>
                        </article>
                    </template>
                    <template #footer>
                        <p v-if="!column.cards.length" class="rounded-xl border border-dashed border-hairline px-2 py-10 text-center text-sm text-muted">No leads in this stage</p>
                    </template>
                </draggable>
            </section>
        </div>

        <!-- List -->
        <DataTable v-else :columns="columns" :rows="filtered" empty-title="No leads yet" empty-description="Capture your first lead to start the pipeline.">
            <template #cell:name="{ row }">
                <Link :href="`/leads/${row.id}`" class="font-medium text-ink hover:text-[var(--brand)] hover:underline">{{ row.name }}</Link>
            </template>
            <template #cell:source="{ row }">
                <div class="flex items-center gap-1.5">
                    <span class="text-ink-soft">{{ row.source || '—' }}</span>
                    <a v-if="row.source_url" :href="row.source_url" target="_blank" :title="row.source_url" class="text-faint hover:text-[var(--brand)]" @click.stop>
                        <svg viewBox="0 0 24 24" fill="none" class="size-3.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6M15 3h6v6M10 14L21 3" /></svg>
                    </a>
                </div>
            </template>
            <template #cell:score="{ value }">
                <span class="nums" :class="scoreTone(value)">{{ value }}</span>
            </template>
            <template #cell:status="{ row }">
                <Tag v-if="row.converted" size="sm" color="positive" dot>converted</Tag>
                <Tag v-else size="sm" :color="statusColor(row.status)">{{ row.status }}</Tag>
            </template>
            <template #cell:actions="{ row }">
                <div class="flex items-center justify-end gap-1.5">
                    <Button v-if="can('leads.manage')" variant="ghost" size="sm" @click="scoreAi(row.id)">Score with AI</Button>
                    <Button v-if="!row.converted && can('leads.convert')" variant="secondary" size="sm" @click="convert(row.id)">Convert</Button>
                </div>
            </template>
        </DataTable>

        <Modal :open="sharing" title="Share capture form" @close="sharing = false">
            <p class="mb-4 text-sm text-muted">Anyone with this link can submit a lead and start your new lead workflows.</p>
            <input readonly :value="captureUrl" aria-label="Public form link" class="w-full rounded-lg border border-hairline bg-sunken p-3 text-sm text-ink" @focus="$event.target.select()"/>
            <template #footer>
                <a :href="captureUrl" target="_blank" rel="noopener" class="mr-auto flex items-center gap-2 text-sm font-medium text-ink hover:underline">View form <ArrowUpRightIcon class="size-4"/></a>
                <Button @click="copyCapture"><DocumentDuplicateIcon class="size-4"/>Copy link</Button>
            </template>
        </Modal>

        <Modal :open="open" title="Capture lead" @close="open = false">
            <form class="space-y-4" @submit.prevent="submit">
                <Input v-model="form.name" label="Name" :error="form.errors.name" />
                <Input v-model="form.email" type="email" label="Email" :error="form.errors.email" />
                <div class="grid grid-cols-2 gap-3">
                    <Input v-model="form.phone" label="Phone" />
                    <Input v-model="form.source" label="Source" placeholder="Website" />
                </div>
            </form>
            <template #footer>
                <Button variant="secondary" @click="open = false">Cancel</Button>
                <Button :loading="form.processing" @click="submit">Capture</Button>
            </template>
        </Modal>
    </div>
</template>

<style scoped>
.control {
    display: flex;
    align-items: center;
    gap: 8px;
    height: 40px;
    padding: 0 11px;
    border: 1px solid var(--color-hairline);
    border-radius: 10px;
    background: var(--color-surface);
    color: var(--color-ink-soft);
    font-size: 13px;
}
.control:focus-within { outline: 2px solid var(--brand); }
.pipeline {
    display: grid;
    grid-template-columns: repeat(4, minmax(245px, 1fr));
    gap: 14px;
    overflow-x: auto;
    padding-bottom: 16px;
    scroll-snap-type: x proximity;
}
.lane {
    display: flex;
    flex-direction: column;
    padding: 2px 10px 10px;
    scroll-snap-align: start;
    border-radius: 15px;
    background: linear-gradient(color-mix(in srgb, var(--accent) 10%, transparent), transparent 180px),
                color-mix(in srgb, var(--color-sunken) 65%, transparent);
}
.portrait, .score {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    font-size: 12px;
    font-weight: 600;
    border-radius: 999px;
}
.portrait {
    width: 34px;
    height: 34px;
    color: color-mix(in srgb, var(--tint) 52%, var(--color-ink));
    background: color-mix(in srgb, var(--tint) 19%, transparent);
}
.high-score { color: #087956; }
.mid-score { color: #994d04; }
.dark .high-score { color: #52dfab; }
.dark .mid-score { color: #ffb553; }
.score {
    gap: 6px;
    padding: 3px 9px;
    background: color-mix(in srgb, currentColor 10%, transparent);
}
@media (max-width: 640px) {
    .pipeline { grid-template-columns: repeat(4, 88%); }
    .control { padding: 0 7px; gap: 4px; }
}
</style>
