<script setup>
import { ref, computed } from 'vue';
import { Head, Link, usePage } from '@inertiajs/vue3';
import { ArrowRightIcon, ArrowUpRightIcon, Bars3Icon, XMarkIcon, CheckIcon, PlayCircleIcon, ChevronDownIcon } from '@heroicons/vue/24/outline';
import KnitLogo from '@/Components/marketing/KnitLogo.vue';
import WorkspacePreview from '@/Components/marketing/WorkspacePreview.vue';

defineOptions({ layout: null });
const appName = usePage().props.appName || 'Knit';
const menuOpen = ref(false);
const stages = [
    ['New lead', '#8eb89e'], ['Qualified', '#254e44'],
    ['Proposal', '#edac5a'], ['Won', '#46ad85'],
];
const deals = ref([
    { name: 'Lumen Labs', amount: 12500, stage: 0, contact: 'Sofia Chen', task: 'Schedule a demo', date: 'Jun 12' },
    { name: 'Brightwave', amount: 24000, stage: 1, contact: 'David Okafor', task: 'Confirm team size', date: 'Jun 14' },
    { name: 'Vertex Studio', amount: 18200, stage: 2, contact: 'Lena Fischer', task: 'Send revised quote', date: 'Jun 16' },
    { name: 'Northwind', amount: 32000, stage: 3, contact: 'Marco Bellini', task: 'Plan kickoff', date: 'Jun 18' },
    { name: 'Orbit Design', amount: 8700, stage: 0, contact: 'Priya Raman', task: 'Reply to inquiry', date: 'Jun 19' },
    { name: 'Cedar & Co.', amount: 9800, stage: 1, contact: 'Anna Ortiz', task: 'Review timeline', date: 'Jun 20' },
    { name: 'Halcyon', amount: 34500, stage: 2, contact: 'James Lee', task: 'Check contract', date: 'Jun 21' },
    { name: 'Summit', amount: 12500, stage: 3, contact: 'Theo Nguyen', task: 'Introduce support', date: 'Jun 22' },
]);
const groups = computed(() => stages.map(([name, color], i) => {
    const rows = deals.value.filter(d => d.stage === i);
    return { name, color, rows, total: rows.reduce((sum, d) => sum + d.amount, 0) };
}));
const money = n => '$' + n.toLocaleString('en-US');

const selected = ref(null);
const total = computed(() => groups.value.reduce((sum, g) => sum + g.total, 0));
const ring = computed(() => {
    if (!total.value) return '#eee';
    let start = 0;
    const slices = groups.value.filter(g => g.total).map(g => {
        const end = start + 100 * g.total / total.value;
        const slice = g.color + ' ' + start + '% ' + end + '%';
        start = end;
        return slice;
    });
    return 'conic-gradient(' + slices.join(',') + ')';
});
const nav = [
    ['Features', '#features'], ['Why Knit', '#why'], ['Testimonials', '#testimonials'], ['Pricing', '#pricing'],
];

const steps = [
    { n: '01', t: 'Create your workspace', d: 'Sign up, name your workspace and invite the team. Roles and permissions are ready out of the box.' },
    { n: '02', t: 'Bring in your contacts', d: 'Import companies and contacts, connect your inbox and publish a lead-capture form in minutes.' },
    { n: '03', t: 'Watch the pipeline move', d: 'Deals, tickets and campaigns flow through one live board, with AI summaries and insights on tap.' },
];

const testimonials = [
    { q: 'We replaced three tools with Knit in a week. The shared inbox alone paid for itself — nothing falls through the cracks anymore.', who: 'Sofia Chen', role: 'Head of Sales, Northwind', ini: 'SC' },
    { q: 'Support tickets, SLAs and the knowledge base live next to the deal that created them. Our agents finally have context.', who: 'David Okafor', role: 'Customer Success Lead, Vertex', ini: 'DO' },
    { q: 'The automation builder is the first one my team actually uses. Triggers, waits, conditions — it just works, reliably.', who: 'Lena Fischer', role: 'Operations, Lumen Labs', ini: 'LF' },
];

const plans = [
    { name: 'Free', price: '$0', per: 'forever', seats: 'Up to 3 seats', items: ['Contacts, deals & pipeline', '1 automation workflow', 'Shared inbox', 'Community support'] },
    { name: 'Pro', price: '$49', per: 'per month', seats: 'Up to 10 seats · 14-day trial', items: ['Everything in Free', '25 automation workflows', 'AI assist (scoring, summaries)', 'Campaigns & support desk', 'Email support'], hot: true },
    { name: 'Business', price: '$199', per: 'per month', seats: 'Unlimited seats · 14-day trial', items: ['Everything in Pro', 'Unlimited workflows', 'Industry modules', 'Audit log, 2FA & IP policies', 'Priority support'] },
];
const features = [
    ['Sales pipeline', 'Track deal values, move opportunities between stages and see where your team needs to follow up.'],
    ['Shared inbox', 'Open the customer record alongside the conversation so anyone on the team can pick up the thread.'],
    ['Automated workflows', 'Set a trigger when a lead arrives, assign an owner and schedule the next follow-up.'],
    ['Projects and support', 'Keep tasks, quotes and support tickets connected to the customer after a deal closes.'],
];
</script>
<template>
    <Head title="CRM for growing teams">
        <link rel="preload" as="image" href="/images/site/lake.webp" fetchpriority="high" />
    </Head>
    <div id="top" class="site">
        <header class="relative z-10 mx-auto flex h-20 max-w-[1240px] items-center justify-between px-5 sm:px-10 lg:h-24" @keydown.esc="menuOpen = false">
            <a href="#top" aria-label="Knit home" class="flex text-[30px]"><KnitLogo /></a>
            <nav class="hidden gap-8 text-[15px] font-medium lg:flex lg:gap-10">
                <a v-for="[label, href] in nav" :key="href" :href="href">{{ label }}</a>
            </nav>
            <div class="flex items-center gap-3 sm:gap-6">
                <Link href="/login" class="hidden text-[15px] font-medium sm:block">Sign in</Link>
                <Link href="/contact" class="action primary compact">Contact us <ArrowRightIcon /></Link>
                <button aria-label="Menu" :aria-expanded="menuOpen" class="grid size-11 place-items-center lg:hidden" @click="menuOpen = !menuOpen">
                    <component :is="menuOpen ? XMarkIcon : Bars3Icon" class="size-6"/>
                </button>
            </div>
            <nav v-if="menuOpen" class="absolute inset-x-4 top-full grid rounded-2xl bg-white p-4 shadow-xl lg:hidden" @click="menuOpen=false">
                <a v-for="[label, href] in nav" :key="href" :href="href" class="p-3">{{ label }}</a>
                <Link href="/login" class="p-3">Sign in</Link>
            </nav>
        </header>
        <main>
            <section class="hero mx-auto grid max-w-[1240px] items-center gap-10 px-5 sm:px-10 lg:grid-cols-[.95fr_1.05fr]">
                <div>
                    <p class="mb-6 inline-flex items-center gap-2 rounded-full border border-[#cfdfd4] bg-[#f3f8f3] px-3 py-1.5 text-[13px] font-medium">
                        <KnitLogo mark-only class="text-[14px]"/> CRM for growing teams
                    </p>
                    <h1>Every customer.<br/><em>One workspace.</em></h1>
                    <p class="mt-6 max-w-[470px] text-base leading-relaxed text-[#496057] sm:text-[18px]">
                        Track deals, reply to customers, and manage projects in {{ appName }}. Your team can see the full story behind every conversation.
                    </p>
                    <div class="mt-8 flex flex-wrap gap-3">
                        <Link href="/register" class="action primary">Get started free <ArrowRightIcon /></Link>
                        <a href="#product" class="action secondary"><PlayCircleIcon class="play"/> Explore demo</a>
                    </div>
                    <p class="mt-4 text-[13px] text-[#52685e]">Free for up to 3 people. No credit card required.</p>
                </div>
                <div class="scene grid min-w-0 place-items-center rounded-[32px] px-4 py-12 sm:px-10 lg:py-20">
                    <div class="w-full max-w-[410px] rounded-[22px] border border-white bg-white/95 p-5 shadow-[0_18px_55px_#102d2c35] backdrop-blur-md sm:p-7">
                        <div class="flex items-center justify-between gap-2">
                            <h2 class="text-lg font-semibold tracking-tight">Sales pipeline</h2>
                            <span class="text-xs text-[#54655f]">Sample data</span>
                        </div>
                        <div class="my-5 flex items-center justify-between gap-3">
                            <div class="min-w-0">
                                <p class="text-sm text-[#53675c]">{{ selected === null ? 'Total deal value' : groups[selected].name }}</p>
                                <p class="mt-1 text-[clamp(23px,3vw,38px)] font-semibold leading-tight tracking-[-.05em] tabular-nums wrap-anywhere">{{ money(selected === null ? total : groups[selected].total) }}</p>
                                <p class="mt-1 text-sm text-[#53675c]">{{ selected === null ? deals.length : groups[selected].rows.length }} deals</p>
                            </div>
                            <div class="grid size-20 shrink-0 place-items-center rounded-full sm:size-28" :style="{background:ring}">
                                <span class="grid size-[72%] place-items-center rounded-full bg-white"><KnitLogo mark-only class="text-xl"/></span>
                            </div>
                        </div>
                        <button v-for="(g,i) in groups" :key="g.name" class="flex w-full items-center gap-2 border-t border-[#dfe6e1] px-1 py-2.5 text-sm hover:bg-[#f0f6ee] aria-pressed:bg-[#e3efe4]" :aria-pressed="selected===i" @click="selected = selected===i ? null : i">
                            <span class="size-2.5 rounded-full" :style="{background:g.color}"/>{{ g.name }}
                            <span class="ml-auto font-medium tabular-nums">{{ money(g.total) }}</span>
                        </button>
                        <a href="#product" class="mt-3 flex items-center justify-between text-sm font-semibold text-[#166349]">Try the pipeline <ArrowUpRightIcon class="size-4"/></a>
                    </div>
                </div>
            </section>

            <section class="bg-[#edf3ed] px-3 py-16 sm:px-8 sm:py-20">
                <div class="mx-auto mb-9 flex max-w-[1040px] flex-wrap items-end justify-between gap-4">
                    <h2 class="text-[clamp(32px,3.4vw,52px)] font-semibold leading-tight tracking-[-.05em]">Explore {{ appName }}</h2>
                    <p class="max-w-sm text-sm leading-relaxed text-[#465e54]">Open a deal to update its stage or value. Changes stay in this demo and update the summary above.</p>
                </div>
                <WorkspacePreview v-model="deals" :groups="groups" :aria-label="`${appName.toLowerCase()}.devifyo.com/deals`" />
            </section>

            <section id="features" class="wrap split">
                <div>
                    <p class="kicker">Features</p>
                    <h2>One place for every<br/><em>customer story.</em></h2>
                </div>
                <div>
                    <details v-for="([title,body],i) in features" :key="title" :open="i===0" class="border-b border-[#dce3db] py-5 first:pt-0">
                        <summary class="flex cursor-pointer list-none items-center justify-between text-xl font-medium tracking-tight">{{ title }}<ChevronDownIcon class="size-5"/></summary>
                        <p class="copy">{{ body }}</p>
                    </details>
                </div>
            </section>
            <section id="why" class="bg-[#e9efe6]">
                <div class="wrap split">
                    <div>
                        <p class="kicker">Why {{ appName }}</p>
                        <h2>From first contact<br/><em>to follow-up.</em></h2>
                        <Link href="/register" class="action primary mt-8">Create a workspace <ArrowRightIcon /></Link>
                    </div>
                    <ol class="space-y-8">
                        <li v-for="s in steps" :key="s.n" class="flex gap-5">
                            <span class="grid size-11 shrink-0 place-items-center rounded-full border border-[#aac1b4] text-sm">{{ s.n }}</span>
                            <div><h3 class="text-xl font-medium tracking-tight">{{ s.t }}</h3><p class="copy">{{ s.d }}</p></div>
                        </li>
                    </ol>
                </div>
            </section>
            <section id="testimonials" class="wrap">
                <p class="kicker">Testimonials</p>
                <h2>Teams using <em>{{ appName }}</em></h2>
                <div class="mt-12 grid gap-10 md:grid-cols-3">
                    <figure v-for="t in testimonials" :key="t.who" class="flex flex-col border-t border-[#cbd8cf] pt-6">
                        <blockquote class="grow text-lg leading-relaxed">“{{ t.q }}”</blockquote>
                        <figcaption class="mt-6 flex items-center gap-3 text-sm">
                            <span class="grid size-11 place-items-center rounded-full bg-[#e9efe6]">{{ t.ini }}</span>
                            <div><strong>{{ t.who }}</strong><br/>{{ t.role }}</div>
                        </figcaption>
                    </figure>
                </div>
            </section>
            <section id="pricing" class="wrap border-t border-[#dce3db]">
                <p class="kicker">Pricing</p>
                <h2>Start free. <em>Grow at your pace.</em></h2>
                <div class="mt-12 grid gap-4 md:grid-cols-3">
                    <article v-for="p in plans" :key="p.name" class="flex flex-col rounded-3xl border border-[#dce3db] p-6 lg:p-8" :class="p.hot ? 'bg-[#153f32] text-white' : 'bg-white'">
                        <h3 class="text-xl font-medium">{{ p.name }}</h3>
                        <p class="my-3 text-sm"><strong class="text-4xl font-medium tracking-tight">{{ p.price }}</strong> {{ p.per }}</p>
                        <p class="text-sm">{{ p.seats }}</p>
                        <ul class="my-7 grow space-y-3 border-t border-current/15 pt-6 text-sm">
                            <li v-for="item in p.items" :key="item" class="flex gap-2"><CheckIcon class="size-5 shrink-0"/>{{ item }}</li>
                        </ul>
                        <Link href="/register" class="action" :class="p.hot ? 'secondary' : 'primary'">{{ p.name !== 'Free' ? 'Start 14-day trial' : 'Start for free' }}</Link>
                    </article>
                </div>
            </section>
        </main>
        <footer class="bg-[#10392e] text-white">
            <div class="mx-auto flex max-w-[1140px] flex-wrap items-center justify-between gap-6 px-6 py-12">
                <a href="#top" class="inline-flex text-2xl"><KnitLogo/></a>
                <div class="flex flex-wrap gap-5 text-sm">
                    <a href="#features">Features</a><a href="#pricing">Pricing</a>
                    <Link href="/contact">Contact</Link><Link href="/privacy">Privacy</Link><Link href="/terms">Terms</Link>
                </div>
                <span class="text-sm text-white/75">© {{ new Date().getFullYear() }} {{ appName }}</span>
            </div>
        </footer>
    </div>
</template>

<style scoped>
.site {
    color-scheme: light;
    color: #10382d;
    background: #fcfdfb;
}
.scene { background: #f9edd7 url('/images/site/lake.webp') center/cover }
nav a:hover, footer a:hover { text-decoration:underline; text-underline-offset:5px }
.hero { padding-block:clamp(32px,3.5vw,58px) clamp(52px,6vw,96px) }
h1 { font-size:clamp(48px,5.1vw,74px); font-weight:600; line-height:1.01; letter-spacing:-.066em }
em { font-style:normal; color:#227456 }
.action { display:inline-flex; justify-content:center; align-items:center; gap:12px; border-radius:12px; padding:0 24px; min-height:52px; font-weight:550; font-size:15px; transition:transform .2s,box-shadow .2s }
.action:hover { transform:translateY(-2px); box-shadow:0 6px 18px #113b3026 }
.action svg { width:18px; stroke-width:2 }
.action .play { width:22px; stroke-width:1.7 }
.primary { background:#104e39; color:white }
.secondary { background:white; color:#153f32; border:1px solid #18362933 }
.compact { min-height:44px; font-size:14px; padding:0 20px }
.wrap { max-width:1140px; margin:auto; padding:clamp(64px,8vw,116px) 24px }
.split { display:grid; gap:44px; grid-template-columns:1fr 1fr }
.wrap h2 { font-size:clamp(40px,4vw,62px); line-height:1.07; font-weight:500; letter-spacing:-.055em }
.kicker { margin-bottom:20px; font-size:13px; font-weight:600; text-transform:uppercase; letter-spacing:.13em; color:#426b59 }
.copy { margin-top:10px; line-height:1.65; color:#485e55 }
details[open] svg { transform:rotate(180deg) }
@media(max-width:767px){
    .split { grid-template-columns:1fr }
    h1 { font-size:clamp(34px,11vw,64px) }
    .action { padding:0 13px; font-size:14px; gap:6px; min-height:46px }
}
</style>
