<script setup>
import { computed, onMounted } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { ArrowUpRightIcon, UserPlusIcon, TrophyIcon, TicketIcon, BriefcaseIcon } from '@heroicons/vue/24/outline';
import { Card, Avatar } from '@/Components/ui';
import { useTenant } from '@/Composables/useTenant';
import { useEcho } from '@/Composables/useEcho';
import { usePermissions } from '@/Composables/usePermissions';

const props = defineProps({ kpis: Object, won: Object, byStage: Array, leaderboard: Array });
const { tenant } = useTenant();
const { can } = usePermissions();

// Until the workspace adds its own SMTP, email uses the platform default.
const mailNeedsSetup = computed(() => tenant.value?.mail_configured === false && can('settings.update'));

// Live: refresh widgets when a workspace metric changes (e.g. a deal closes).
onMounted(() => {
    const id = tenant.value?.id;
    if (id) {
        useEcho(`tenant.${id}.dashboard`, '.StatsUpdated', () =>
            router.reload({ only: ['kpis', 'won', 'byStage', 'leaderboard'] }));
    }
});

const largestStage = computed(() => Math.max(1, ...props.byStage.map(s => s.count)));
const page = usePage();
const firstName = computed(() => page.props.auth?.user?.name?.trim().split(' ')[0]);
const cards = computed(() => [
    { icon: BriefcaseIcon, label: 'Open deals', value: props.kpis.open_deals, href: '/deals' },
    { icon: UserPlusIcon, label: 'Leads in 7 days', value: props.kpis.new_leads, href: '/leads' },
    { icon: TrophyIcon, label: 'Won this month', value: props.won.revenue, href: '/reports' },
    { icon: TicketIcon, label: 'Open tickets', value: props.won.open_tickets, href: '/tickets' },
]);
</script>

<template>
    <Head title="Dashboard" />

    <div class="space-y-6">
        <!-- Nudge to configure the workspace's own SMTP (email uses the platform default until then). -->
        <div v-if="mailNeedsSetup" class="flex flex-wrap items-start gap-3 rounded-[var(--radius-card)] border border-warning/30 bg-warning/10 px-4 py-3">
            <svg viewBox="0 0 24 24" fill="none" class="mt-0.5 size-5 shrink-0 text-warning" stroke="currentColor" stroke-width="1.6"><path d="M12 9v4M12 17h.01M10.3 3.9L1.8 18a2 2 0 001.7 3h17a2 2 0 001.7-3L14.7 3.9a2 2 0 00-3.4 0z" stroke-linecap="round" stroke-linejoin="round" /></svg>
            <div class="flex-1">
                <p class="text-sm font-medium text-ink">Set up email sending for your workspace</p>
                <p class="mt-0.5 text-sm text-muted">You're using Knit's default email server. Add your own SMTP so emails (invites, campaigns, notifications) send from your address.</p>
            </div>
            <Link href="/settings/email" class="shrink-0 self-center rounded-[var(--radius-control)] bg-[var(--brand)] px-3 py-1.5 text-[13px] font-medium text-white transition-opacity hover:opacity-90">Add SMTP</Link>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-4">
            <div>
                <h1 class="text-[clamp(26px,2.4vw,36px)] font-semibold tracking-[-.045em] wrap-anywhere">{{ firstName ? 'Welcome back, ' + firstName : 'Workspace overview' }}</h1>
                <p class="mt-1 text-sm text-muted">Your sales pipeline and customer activity</p>
            </div>
            <Link href="/reports" class="inline-flex items-center gap-3 rounded-xl bg-brand px-4 py-3 text-sm font-medium text-white">View reports <ArrowUpRightIcon class="size-4"/></Link>
        </div>

        <div class="grid grid-cols-2 gap-px overflow-hidden rounded-2xl border border-hairline bg-hairline shadow-e1 xl:grid-cols-4">
            <Link v-for="card in cards" :key="card.href" :href="card.href" class="group min-w-0 bg-surface p-4 transition hover:bg-canvas sm:p-6">
                <div class="flex items-center gap-2 text-[13px] font-medium text-muted">
                    <component :is="card.icon" class="size-5 shrink-0 text-ink-soft"/>
                    {{ card.label }}
                    <ArrowUpRightIcon class="ml-auto hidden size-4 group-hover:block max-sm:group-hover:hidden"/>
                </div>
                <p class="mt-4 text-[clamp(20px,2vw,30px)] font-semibold tracking-tight tabular-nums wrap-anywhere">{{ card.value }}</p>
            </Link>
        </div>

        <div class="grid gap-5 xl:grid-cols-[1.65fr_1fr]">
            <section class="rounded-2xl border border-hairline bg-surface p-5 shadow-e1 sm:p-7">
                <div class="flex flex-wrap items-start justify-between gap-3">
                    <div>
                        <h2 class="text-sm font-medium text-muted">Open pipeline value</h2>
                        <p class="mt-1 text-3xl font-semibold tracking-tight tabular-nums">{{ kpis.pipeline_value }}</p>
                    </div>
                    <Link class="inline-flex items-center gap-2 rounded-lg border border-hairline px-3 py-2 text-sm hover:bg-sunken" href="/deals">Open pipeline <ArrowUpRightIcon class="size-4"/></Link>
                </div>
                <div class="mt-7 flex items-center justify-between border-t border-hairline pt-5 text-sm font-medium">
                    <h3>Pipeline by stage</h3><span class="text-xs text-muted">Deals</span>
                </div>
                <div v-if="byStage.length" class="mt-5 space-y-5">
                    <div v-for="s in byStage" :key="s.name" class="grid grid-cols-[minmax(72px,28%)_1fr_auto] items-center gap-3 text-sm">
                        <span class="truncate text-ink-soft" :title="s.name">{{ s.name }}</span>
                        <div class="h-4 overflow-hidden rounded-md bg-sunken">
                            <div class="h-full rounded-md bg-brand" :style="{width:100*s.count/largestStage+'%',opacity:0.55+s.probability/225}" />
                        </div>
                        <span class="w-7 text-right font-medium tabular-nums">{{ s.count }}</span>
                    </div>
                </div>
                <p v-else class="py-6 text-sm text-muted">No pipeline configured.</p>
            </section>

            <div class="space-y-5">
                <section class="flex flex-wrap items-center justify-between gap-4 rounded-2xl bg-[#10372c] p-6 text-white">
                    <div>
                        <h2 class="font-medium">Win rate</h2>
                        <p class="mt-1 text-sm text-white/75">All closed deals</p>
                        <p class="mt-5 text-sm">{{ won.count }} won this month</p>
                    </div>
                    <div class="grid size-26 place-items-center rounded-full" :style="{background:'conic-gradient(#c3efab '+won.win_rate+'%, #ffffff29 0)'}">
                        <strong class="grid size-22 place-items-center rounded-full bg-[#10372c] text-2xl font-semibold tracking-tight">{{ won.win_rate }}%</strong>
                    </div>
                </section>
                <Card v-if="leaderboard.length" title="Top reps" subtitle="Total won revenue">
                    <ol class="space-y-4">
                        <li v-for="r in leaderboard" :key="r.name" class="flex items-center gap-3 text-sm">
                            <Avatar :name="r.name" /><span class="truncate">{{ r.name }}</span>
                            <span class="ml-auto whitespace-nowrap font-medium tabular-nums">{{ r.won }}</span>
                        </li>
                    </ol>
                </Card>
                <Card v-else title="Customer records">
                    <Link href="/contacts" class="flex items-center justify-between text-sm">{{ kpis.contacts }} contacts <ArrowUpRightIcon class="size-4"/></Link>
                </Card>
            </div>
        </div>
    </div>
</template>
