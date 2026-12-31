<script setup>
import ViewSwitch from '@/Components/ui/ViewSwitch.vue';
import draggable from 'vuedraggable';
import { PlusIcon, ScaleIcon, BriefcaseIcon, TrophyIcon, ChartPieIcon, MagnifyingGlassIcon, ArrowsRightLeftIcon } from '@heroicons/vue/24/outline';
import { ref, watch, onMounted, computed } from 'vue';
import { Head, Link, router, useForm } from '@inertiajs/vue3';
import { Button, DataTable, Avatar, Modal, Input } from '@/Components/ui';
import { useTenant } from '@/Composables/useTenant';
import { useEcho } from '@/Composables/useEcho';
import { useToastStore } from '@/Stores/toast';
import { usePermissions } from '@/Composables/usePermissions';

const props = defineProps({ pipeline: Object, pipelines: Array, columns: Array, contacts: { type: Array, default: () => [] }, companies: { type: Array, default: () => [] } });
const { tenant } = useTenant();
const { can } = usePermissions();
const toast = useToastStore();

// Local reactive board (drag mutates this; Inertia reloads replace it).
// JSON clone — the board is plain data and Vue's reactive proxy can't be
// structuredCloned.
const clone = (v) => JSON.parse(JSON.stringify(v));
const board = ref(clone(props.columns));
watch(() => props.columns, (v) => { board.value = clone(v); });

const query = ref('');
const scope = ref('All');
const moving = ref(false);
const palette = ['#5799f6', '#a38af8', '#e7a342', '#36b8c4'];
const isClosed = col => ['won', 'lost'].includes(col.type);
const color = (col, i) => ({ won: '#28bc89', lost: '#ed7784' }[col.type] || palette[i % palette.length]);
const matching = computed(() => {
    const term = query.value.trim().toLowerCase();
    return board.value.map((col, i) => ({
        ...col, accent: color(col, i),
        cards: col.cards.filter(card => !term || [card.title, card.contact, card.company, card.owner]
            .some(value => value?.toLowerCase().includes(term))),
    }));
});
const visible = computed(() => matching.value.filter(col => scope.value === 'All' || isClosed(col) === (scope.value === 'Closed')));
const rows = computed(() => visible.value.flatMap(col => col.cards.map(card => ({ ...card, stage: col.title, accent: col.accent }))));
const formatNumber = new Intl.NumberFormat('en-US', { maximumFractionDigits: 2 });
function money(minor, currency) {
    const value = formatNumber.format(minor / 100);
    return currency === 'USD' ? '$' + value : value + ' ' + currency;
}
function total(cols, weighted = false) {
    const sums = new Map();
    for (const col of cols) {
        for (const card of col.cards) {
            const amount = card.amount_minor * (weighted ? col.probability / 100 : 1);
            sums.set(card.currency, (sums.get(card.currency) || 0) + amount);
        }
    }
    return Array.from(sums, ([currency, amount]) => money(Math.round(amount), currency)).join(' · ') || '—';
}
const metrics = computed(() => {
    const active = matching.value.filter(col => !isClosed(col));
    const won = matching.value.filter(col => col.type === 'won');
    const count = cols => cols.reduce((n, col) => n + col.cards.length, 0);
    const closedCount = count(matching.value.filter(isClosed));
    const rate = closedCount ? Math.round(count(won) * 100 / closedCount) : null;
    return [
        { label: 'Open pipeline', value: total(active), icon: BriefcaseIcon, color: '#619bf9' },
        { label: 'Weighted value', value: total(active, true), icon: ScaleIcon, color: '#a38af8', hint: 'Open deal values multiplied by their stage probabilities' },
        { label: 'Won value', value: total(won), icon: TrophyIcon, color: '#26b382' },
        { label: 'Win rate', value: rate === null ? '—' : rate + '%', icon: ChartPieIcon, color: '#e39e35', hint: count(won) + ' won out of ' + closedCount + ' closed deals' },
    ];
});

function move(card, stageId, index = 0) {
    const target = board.value.find(col => col.id === stageId);
    const source = board.value.find(col => col.cards.some(item => item.id === card.id));
    if (!target || !source || source === target || moving.value) return;
    const position = source.cards.findIndex(item => item.id === card.id);
    source.cards.splice(position, 1);
    target.cards.splice(index, 0, card);
    moving.value = true;
    let saved = false;
    router.patch(`/deals/${card.id}/move`, { stage_id: stageId, board_order: index }, {
        preserveScroll: true, preserveState: true,
        onSuccess: () => { saved = true; },
        onError: () => toast.error('Could not move deal'),
        onFinish: () => {
            moving.value = false;
            if (!saved) board.value = clone(props.columns);
        },
    });
}

function createDeal(stage = props.columns[0]?.id) {
    form.clearErrors();
    form.stage_id = stage;
    open.value = true;
}

// Live: when another user moves a deal, reflect it on this board.
onMounted(() => {
    const t = tenant.value?.id;
    if (t && props.pipeline) {
        useEcho(`tenant.${t}.pipeline.${props.pipeline.id}`, '.DealStageChanged', (e) => {
            let moved;
            board.value.forEach((col) => {
                const i = col.cards.findIndex((c) => c.id === e.deal_id);
                if (i !== -1) moved = col.cards.splice(i, 1)[0];
            });
            const target = board.value.find((c) => c.id === e.to_stage_id);
            if (moved && target) { target.cards.splice(e.board_order ?? 0, 0, moved); toast.push({ message: `${moved.title} moved`, type: 'info' }); }
        });
    }
});

const grid = ref(true);
const fields = [
    { key: 'title', label: 'Deal', sortable: true },
    { key: 'company', label: 'Company', sortable: true },
    { key: 'stage', label: 'Stage', sortable: true },
    { key: 'owner', label: 'Owner' },
    { key: 'amount', label: 'Value', align: 'right' },
];
const open = ref(false);
const form = useForm({ name: '', amount: '', stage_id: props.columns[0]?.id, contact_id: '', company_id: '' });
const submit = () => form.post('/deals', { preserveScroll: true, onSuccess: () => { open.value = false; form.reset(); router.reload({ only: ['columns'] }); } });
</script>

<template>
    <Head title="Deals" />
    <div class="space-y-5">
        <div class="flex items-center justify-between gap-2">
            <div class="min-w-0">
                <h1 class="text-xl font-semibold text-ink">{{ pipeline?.name ?? 'Deals' }}</h1>
                <p class="mt-1 text-sm text-muted" aria-live="polite">{{ rows.length }} {{ rows.length === 1 ? 'deal' : 'deals' }} across {{ visible.length }} stages</p>
            </div>
            <Button v-if="can('deals.manage')" class="shrink-0" :disabled="!columns.length" @click="createDeal()"><PlusIcon class="size-4"/>New deal</Button>
        </div>

        <dl class="grid grid-cols-2 gap-px overflow-hidden rounded-2xl border border-hairline bg-hairline shadow-e1 md:grid-cols-4">
            <div v-for="metric in metrics" :key="metric.label" class="flex items-center gap-3 bg-surface p-4 lg:px-5" :title="metric.hint">
                <span class="symbol hidden xl:grid" :style="{ '--accent': metric.color }"><component :is="metric.icon" class="size-5"/></span>
                <div class="min-w-0">
                    <dt class="text-xs font-medium text-muted">{{ metric.label }}</dt>
                    <dd class="mt-1 text-lg font-semibold tracking-tight text-ink tabular-nums sm:text-xl">{{ metric.value }}</dd>
                </div>
            </div>
        </dl>

        <div class="flex flex-wrap items-center gap-3">
            <label class="flex h-10 w-full items-center gap-2 rounded-xl border border-hairline bg-surface px-3 text-sm text-muted focus-within:ring-2 focus-within:ring-[var(--brand)] sm:w-64">
                <MagnifyingGlassIcon class="size-4"/>
                <input v-model="query" type="search" aria-label="Search deals" placeholder="Search deals, people…" class="min-w-0 flex-1 bg-transparent text-ink outline-none"/>
            </label>
            <div class="flex gap-1 text-[13px] font-medium" role="group" aria-label="Deal status">
                <button v-for="option in ['All','Open','Closed']" :key="option" :aria-pressed="option === scope" class="rounded-lg px-3 py-2 text-muted transition hover:text-ink aria-pressed:bg-sunken aria-pressed:text-ink" @click="scope = option">{{ option }}</button>
            </div>
            <ViewSwitch v-model="grid" grid-label="Board" class="ml-auto"/>
        </div>

        <div v-if="!rows.length && (query || scope !== 'All')" class="rounded-xl border border-hairline bg-surface py-10 text-center">
            <p class="mb-3 text-sm text-muted">No deals match this view.</p>
            <Button variant="secondary" @click="query = ''; scope = 'All'">Show all deals</Button>
        </div>
        <DataTable v-else-if="!grid" :columns="fields" :rows="rows" clickable empty-title="No deals yet" empty-description="Create a deal to track its value and progress through the pipeline." @row-click="row => router.visit('/deals/' + row.id)">
            <template #cell:title="{ row }"><Link :href="`/deals/${row.id}`" class="font-semibold text-ink hover:underline" @click.stop>{{ row.title }}</Link></template>
            <template #cell:stage="{ row }"><span class="inline-flex items-center gap-2"><i class="size-2 rounded-full" :style="{ background: row.accent }"/>{{ row.stage }}</span></template>
            <template #cell:amount="{ row }"><span class="font-semibold text-ink tabular-nums">{{ money(row.amount_minor, row.currency) }}</span></template>
        </DataTable>
        <div v-else class="lanes" :style="{ '--count': visible.length || 1 }">
            <section v-for="col in visible" :key="col.id" class="lane" :style="{ '--accent': col.accent }">
                <header class="px-0.5 pt-1 pb-3">
                    <div class="flex items-center gap-1">
                        <i class="size-2 shrink-0 rounded-full bg-[var(--accent)]"/>
                        <h2 class="truncate text-[13px] font-semibold text-ink" :title="col.title">{{ col.title }}</h2>
                        <span class="rounded-md bg-surface px-1.5 py-0.5 text-[11px] font-medium text-muted">{{ col.cards.length }}</span>
                        <button v-if="can('deals.manage')" :aria-label="'New deal in ' + col.title" class="ml-auto rounded p-0.5 text-muted hover:bg-surface hover:text-ink" @click="createDeal(col.id)"><PlusIcon class="size-4"/></button>
                    </div>
                    <div class="mt-2 flex flex-wrap items-center justify-between gap-1">
                        <strong class="text-sm font-semibold text-ink tabular-nums">{{ total([col]) }}</strong>
                        <span v-if="!isClosed(col)" class="text-xs text-muted" title="Win probability">{{ col.probability }}%</span>
                    </div>
                    <div class="mt-2 h-1 overflow-hidden rounded-full bg-hairline">
                        <div class="h-full rounded-full bg-[var(--accent)]" :style="{width: (isClosed(col) ? 100 : col.probability) + '%'}"/>
                    </div>
                </header>
                <draggable :model-value="col.cards" group="deals" item-key="id" :disabled="!can('deals.manage') || moving" :sort="false"
                    :delay="180" :delay-on-touch-only="true" filter="select" :prevent-on-filter="false" ghost-class="opacity-40"
                    class="flex min-h-32 flex-1 flex-col gap-2.5" @change="e => e.added && move(e.added.element, col.id, query.trim() ? 0 : e.added.newIndex)">
                    <template #item="{element: card}">
                        <article class="deal" :class="can('deals.manage') && 'cursor-grab'">
                            <Link :href="`/deals/${card.id}`" class="block hover:underline" :title="card.title">
                                <h3 class="line-clamp-2 text-[13px] leading-[18px] font-semibold text-ink">{{ card.title }}</h3>
                            </Link>
                            <p v-if="card.company || card.contact" class="mt-1 truncate text-xs text-muted" :title="card.company || card.contact">{{ card.company || card.contact }}</p>
                            <div class="mt-auto flex items-center gap-1 pt-3">
                                <span class="mr-auto text-sm font-semibold text-ink tabular-nums" :title="card.amount">{{ money(card.amount_minor, card.currency) }}</span>
                                <Avatar v-if="card.owner" :name="card.owner" :title="card.owner" size="sm"/>
                                <label v-if="can('deals.manage')" class="relative rounded p-1 text-muted hover:bg-sunken focus-within:ring-2" title="Move to stage">
                                    <ArrowsRightLeftIcon class="size-3.5"/>
                                    <select class="absolute inset-0 w-full cursor-pointer opacity-0" :value="col.id" :aria-label="'Move ' + card.title" :disabled="moving" @change="move(card, Number($event.target.value))">
                                        <option v-for="stage in board" :key="stage.id" :value="stage.id">{{ stage.title }}</option>
                                    </select>
                                </label>
                            </div>
                        </article>
                    </template>
                    <template #footer>
                        <p v-if="!col.cards.length" class="rounded-xl border border-dashed border-hairline py-8 text-center text-xs text-muted">No deals here</p>
                    </template>
                </draggable>
            </section>
        </div>

        <Modal :open="open" title="New deal" @close="open = false">
            <form class="space-y-4" @submit.prevent="submit">
                <Input v-model="form.name" label="Deal name" :error="form.errors.name" />
                <Input v-model="form.amount" type="number" label="Amount (USD)" :error="form.errors.amount" placeholder="5000" />
                <div>
                    <label class="mb-1.5 block text-xs font-medium text-muted">Stage</label>
                    <select v-model="form.stage_id" class="h-9 w-full rounded-[var(--radius-control)] bg-surface px-3 text-sm text-ink ring-1 ring-inset ring-hairline focus:outline-none focus:ring-2 focus:ring-[var(--brand)]">
                        <option v-for="c in columns" :key="c.id" :value="c.id">{{ c.title }}</option>
                    </select>
                </div>
                <div>
                    <label class="mb-1.5 block text-xs font-medium text-muted">Contact <span class="text-faint">(optional)</span></label>
                    <select v-model="form.contact_id" class="h-9 w-full rounded-[var(--radius-control)] bg-surface px-3 text-sm text-ink ring-1 ring-inset ring-hairline focus:outline-none focus:ring-2 focus:ring-[var(--brand)]">
                        <option value="">—</option>
                        <option v-for="c in contacts" :key="c.id" :value="c.id">{{ c.name }}</option>
                    </select>
                </div>
                <div>
                    <label class="mb-1.5 block text-xs font-medium text-muted">Company <span class="text-faint">(optional — inherited from contact if blank)</span></label>
                    <select v-model="form.company_id" class="h-9 w-full rounded-[var(--radius-control)] bg-surface px-3 text-sm text-ink ring-1 ring-inset ring-hairline focus:outline-none focus:ring-2 focus:ring-[var(--brand)]">
                        <option value="">—</option>
                        <option v-for="c in companies" :key="c.id" :value="c.id">{{ c.name }}</option>
                    </select>
                </div>
            </form>
            <template #footer>
                <Button variant="secondary" @click="open = false">Cancel</Button>
                <Button :loading="form.processing" @click="submit">Create deal</Button>
            </template>
        </Modal>
    </div>
</template>

<style scoped>
.symbol {
    place-items: center;
    width: 42px;
    height: 42px;
    flex-shrink: 0;
    border-radius: 13px;
    background: color-mix(in srgb, var(--accent) 13%, transparent);
    color: color-mix(in srgb, var(--accent) 80%, var(--color-ink));
}
.lanes {
    display: grid;
    grid-template-columns: repeat(var(--count), minmax(164px, 1fr));
    gap: 12px;
    overflow-x: auto;
    scroll-snap-type: x proximity;
    padding-bottom: 16px;
}
.lane {
    display: flex;
    flex-direction: column;
    scroll-snap-align: start;
    padding: 8px;
    border-radius: 15px;
    background: linear-gradient(color-mix(in srgb, var(--accent) 12%, transparent), transparent 200px),
                color-mix(in srgb, var(--color-sunken) 68%, transparent);
}
.deal {
    display: flex;
    flex-direction: column;
    min-height: 112px;
    padding: 12px;
    border: 1px solid var(--color-hairline);
    background: var(--color-surface);
    border-radius: 11px;
    box-shadow: 0 2px 3px #00000006;
    transition: border-color 150ms;
}
.deal:hover { border-color: var(--accent); }
.lanes, dd { overflow-wrap: anywhere; }
@media (max-width: 767px) {
    .lanes { grid-template-columns: repeat(var(--count), 86%); }
}
</style>
