<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { Head, Link, usePage } from '@inertiajs/vue3';

defineOptions({ layout: null });

const appName = usePage().props.appName || 'Knit';

const scrolled = ref(false);
const menuOpen = ref(false);

/* ---- Scroll-driven hero motion ----
   One rAF-throttled listener writes two CSS vars on the hero; CSS does the rest
   (transform/opacity only, so layout never changes and nothing jerks). */
const heroEl = ref(null);
let raf = 0, motionOk = true;
const paint = () => {
    raf = 0;
    const y = window.scrollY;
    scrolled.value = y > 8;
    if (!motionOk || !heroEl.value) return;
    const p = Math.min(1, Math.max(0, y / (window.innerHeight * 0.7)));
    heroEl.value.style.setProperty('--sy', `${y}px`);
    heroEl.value.style.setProperty('--p', p.toFixed(4));
};
const onScroll = () => { if (!raf) raf = requestAnimationFrame(paint); };
onMounted(() => {
    motionOk = !window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    window.addEventListener('scroll', onScroll, { passive: true });
    paint();
});
onUnmounted(() => { window.removeEventListener('scroll', onScroll); raf && cancelAnimationFrame(raf); });

const vReveal = {
    mounted(el, binding) {
        el.classList.add('reveal');
        if (binding.value) el.style.transitionDelay = `${binding.value}ms`;
        const io = new IntersectionObserver(([e]) => {
            if (e.isIntersecting) { el.classList.add('is-visible'); io.disconnect(); }
        }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
        io.observe(el);
    },
};

const nav = [
    { label: 'Home', href: '#top' },
    { label: 'Features', href: '#features' },
    { label: 'Why Knit', href: '#why' },
    { label: 'Testimonials', href: '#testimonials' },
    { label: 'Pricing', href: '#pricing' },
];

/* ---- Live pipeline animation (hero product window) ---- */
const stages = ['New', 'Qualified', 'Won'];
const deals = ref([
    { id: 1, co: 'Northwind Traders', amt: 42000, who: 'SC', stage: 0 },
    { id: 2, co: 'Vertex Industries', amt: 18500, who: 'MD', stage: 0 },
    { id: 3, co: 'Lumen Labs', amt: 61000, who: 'AO', stage: 1 },
    { id: 4, co: 'Brightwave', amt: 27300, who: 'JL', stage: 1 },
    { id: 5, co: 'Cedar & Co.', amt: 9800, who: 'PR', stage: 2 },
    { id: 6, co: 'Halcyon Group', amt: 34500, who: 'TN', stage: 0 },
]);
const inStage = (s) => deals.value.filter((d) => d.stage === s);
const fmt = (n) => '$' + (n / 1000).toFixed(n % 1000 === 0 ? 0 : 1) + 'K';
const openValue = computed(() => deals.value.filter((d) => d.stage < 2).reduce((a, d) => a + d.amt, 0));

let ptr = 2, timer = null, boardIO = null, boardVisible = true;
const productEl = ref(null);
const advance = () => {
    if (!boardVisible || document.hidden) return;
    const d = deals.value[ptr % deals.value.length];
    d.stage = (d.stage + 1) % 3;
    ptr++;
};
onMounted(() => {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    timer = setInterval(advance, 2100);
    boardIO = new IntersectionObserver(([e]) => { boardVisible = e.isIntersecting; }, { threshold: 0.05 });
    if (productEl.value) boardIO.observe(productEl.value);
});
onUnmounted(() => { timer && clearInterval(timer); boardIO && boardIO.disconnect(); });

const navMock = [
    { label: 'Dashboard', d: 'M4 13h6V4H4v9zm10 7h6v-9h-6v9z' },
    { label: 'Contacts', d: 'M16 11a4 4 0 10-8 0 4 4 0 008 0zM4 21a6 6 0 0112 0' },
    { label: 'Deals', d: 'M3 7h18l-2 13H5L3 7z', active: true },
    { label: 'Inbox', d: 'M22 12h-6l-2 3h-4l-2-3H2' },
    { label: 'Analytics', d: 'M3 3v18h18M7 13l3-3 3 3 5-6' },
];

const roles = [
    { label: 'Sales', cls: 'left-[2%] top-[-18px] lg:left-[6%]' },
    { label: 'Support', cls: 'right-[2%] top-[-18px] lg:right-[6%]' },
    { label: 'Marketing', cls: '-left-28 top-[42%] hidden xl:flex' },
    { label: 'Founders', cls: '-right-28 top-[42%] hidden xl:flex' },
];

const logos = ['Northwind', 'Vertex', 'Lumen Labs', 'Halcyon', 'Brightwave'];

const pipelineRows = [
    { label: 'New', n: 24, w: 100, c: 'var(--brand)' },
    { label: 'Qualified', n: 13, w: 56, c: '#8b5cf6' },
    { label: 'Proposal', n: 9, w: 38, c: '#a78bfa' },
    { label: 'Won', n: 6, w: 25, c: '#22c55e' },
];
const inbox = [
    { who: 'Priya Raman', sub: 'Re: Q3 renewal — pricing', t: '2m', unread: true },
    { who: 'David Okafor', sub: 'Demo follow-up + next steps', t: '24m' },
    { who: 'Lena Fischer', sub: 'Contract redlines attached', t: '1h' },
    { who: 'Marco Bellini', sub: 'Can we move the kickoff?', t: '3h' },
];
const projects = [
    { name: 'Onboarding — Lumen Labs', team: ['AO', 'JL'], pct: 72 },
    { name: 'Migration — Halcyon', team: ['TN', 'SC', 'PR'], pct: 41 },
    { name: 'Q4 launch campaign', team: ['MD'], pct: 88 },
];

const stats = [
    { v: '40%', label: 'Faster deal cycles with automated follow-ups and reminders.', tint: true },
    { v: '3×', label: 'More replies handled per agent from the shared inbox.' },
    { v: '100%', label: 'Real-time: pipeline, inbox and dashboards update live.', tint: true },
    { v: '12', label: 'Connected modules — CRM, support, marketing, projects, billing.' },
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
</script>

<template>
    <Head title="Knit — Simplify your CRM, grow your pipeline">
        <link rel="preload" as="image" href="/images/site/hero-sky.webp" fetchpriority="high" />
    </Head>

    <div id="top" class="min-h-[100dvh] bg-white text-zinc-900 antialiased">
        <!-- NAV -->
        <header :class="['fixed inset-x-0 top-0 z-50 transition-all duration-300', scrolled ? 'bg-white/85 shadow-[0_1px_0_rgba(24,24,27,0.06)] backdrop-blur-xl' : '']">
            <div class="mx-auto flex h-[72px] max-w-[1180px] items-center justify-between px-5 lg:px-8">
                <Link href="/" class="flex items-center gap-2.5">
                    <span class="grid size-8 place-items-center rounded-xl text-sm font-bold text-white shadow-sm" :style="{ background: 'var(--brand)' }">{{ appName[0] }}</span>
                    <span class="text-[17px] font-semibold tracking-[-0.01em]">{{ appName }}</span>
                </Link>
                <nav class="hidden items-center gap-8 text-[13.5px] font-medium text-zinc-600 md:flex">
                    <a v-for="n in nav" :key="n.href" :href="n.href" class="transition-colors hover:text-zinc-900">{{ n.label }}</a>
                </nav>
                <div class="flex items-center gap-2">
                    <Link href="/login" class="hidden rounded-full px-3.5 py-2 text-[13px] font-medium text-zinc-700 transition-colors hover:bg-zinc-100 sm:inline-flex">Sign in</Link>
                    <Link href="/contact" class="inline-flex items-center rounded-full bg-zinc-900 px-4.5 py-2 text-[13px] font-semibold text-white shadow-sm transition-transform hover:-translate-y-0.5">Contact us</Link>
                    <button class="grid size-9 place-items-center rounded-full text-zinc-700 hover:bg-zinc-100 md:hidden" aria-label="Menu" @click="menuOpen = !menuOpen">
                        <svg viewBox="0 0 24 24" fill="none" class="size-5" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path :d="menuOpen ? 'M6 6l12 12M18 6L6 18' : 'M4 7h16M4 12h16M4 17h16'" /></svg>
                    </button>
                </div>
            </div>
            <div v-if="menuOpen" class="border-t border-zinc-100 bg-white px-5 py-3 md:hidden">
                <a v-for="n in nav" :key="n.href" :href="n.href" class="block rounded-lg px-2 py-2 text-sm font-medium text-zinc-700" @click="menuOpen = false">{{ n.label }}</a>
                <Link href="/login" class="block rounded-lg px-2 py-2 text-sm font-medium text-zinc-700">Sign in</Link>
            </div>
        </header>

        <!-- HERO -->
        <section ref="heroEl" class="hero relative isolate overflow-hidden px-5 pb-6 pt-36 lg:px-8 lg:pt-44">
            <div class="hero-bg pointer-events-none absolute inset-x-0 top-0 -z-10 h-[820px] lg:h-[980px]" style="background: linear-gradient(to bottom, #c7c4f6 0%, #dedbfb 42%, #fff 100%)">
                <img src="/images/site/hero-sky.webp" alt="" class="hero-sky fade-img px-sky absolute inset-0 h-full w-full object-cover object-top" fetchpriority="high" decoding="async" @load="$event.target.classList.add('is-loaded')" />
                <div class="absolute inset-x-0 bottom-0 h-56 bg-gradient-to-b from-transparent to-white" />
                <div class="cloud cloud-a absolute w-[260px] lg:w-[380px]"><img src="/images/site/cloud.webp" alt="" class="fade-img px-cloud w-full" decoding="async" @load="$event.target.classList.add('is-loaded')" /></div>
                <div class="cloud cloud-b absolute w-[220px] lg:w-[320px]"><img src="/images/site/cloud.webp" alt="" class="fade-img px-cloud w-full" decoding="async" @load="$event.target.classList.add('is-loaded')" /></div>
            </div>

            <div class="hero-copy mx-auto max-w-[820px] text-center">
                <h1 class="rise text-[clamp(2.5rem,6.2vw,4.1rem)] font-semibold leading-[1.06] tracking-[-0.035em] text-zinc-900" style="animation-delay:.06s">
                    Simplify Your CRM.<br />Grow Your Pipeline.
                </h1>
                <p class="rise mx-auto mt-5 max-w-lg text-[16px] leading-relaxed text-zinc-600 lg:text-[17px]" style="animation-delay:.14s">
                    Contacts, deals, inbox, support and marketing in one calm workspace — so your team closes more and juggles less.
                </p>
                <div class="rise mt-8 flex flex-wrap items-center justify-center gap-3" style="animation-delay:.22s">
                    <Link href="/register" class="inline-flex items-center gap-2 rounded-full px-6 py-3 text-sm font-semibold text-white shadow-[0_8px_24px_-8px_var(--brand)] transition-transform hover:-translate-y-0.5" :style="{ background: 'var(--brand)' }">
                        Get started free
                    </Link>
                    <Link href="/contact" class="inline-flex items-center rounded-full border border-zinc-300/80 bg-white/70 px-6 py-3 text-sm font-semibold text-zinc-900 backdrop-blur transition-colors hover:bg-white">Book a demo</Link>
                </div>
            </div>

            <!-- Product window -->
            <div id="product" ref="productEl" class="rise relative mx-auto mt-16 max-w-[1040px] xl:overflow-visible" style="animation-delay:.3s; perspective: 1400px">
                <span v-for="r in roles" :key="r.label" :class="['role absolute z-10 items-center gap-1.5 rounded-full border border-white/80 bg-white/90 px-3 py-1 text-[11.5px] font-medium text-zinc-700 shadow-[0_6px_20px_-8px_rgba(79,70,229,0.5)] backdrop-blur flex', r.cls]">
                    <span class="size-1.5 rounded-full" :style="{ background: 'var(--brand)' }" />{{ r.label }}
                </span>
                <div class="float">
                    <div class="tilt overflow-hidden rounded-2xl border border-white/70 bg-white shadow-[0_30px_80px_-30px_rgba(79,70,229,0.35),0_2px_6px_rgba(24,24,27,0.05)]">
                        <div class="flex items-center gap-1.5 border-b border-zinc-100 px-4 py-2.5">
                            <span class="size-2.5 rounded-full bg-zinc-200" /><span class="size-2.5 rounded-full bg-zinc-200" /><span class="size-2.5 rounded-full bg-zinc-200" />
                            <span class="mx-auto rounded-md bg-zinc-50 px-3 py-0.5 text-[11px] text-zinc-400">{{ appName.toLowerCase() }}.devifyo.cloud/deals</span>
                        </div>
                        <div class="grid grid-cols-[56px_1fr] sm:grid-cols-[190px_1fr]">
                            <div class="border-r border-zinc-100 bg-white p-2.5 sm:p-3">
                                <div class="mb-3 flex items-center gap-2 px-1">
                                    <span class="grid size-6 place-items-center rounded-lg text-[10px] font-bold text-white" :style="{ background: 'var(--brand)' }">{{ appName[0] }}</span>
                                    <span class="hidden text-[13px] font-semibold sm:inline">{{ appName }}</span>
                                </div>
                                <div v-for="n in navMock" :key="n.label" :class="['mb-0.5 flex items-center gap-2.5 rounded-lg px-2 py-1.5 text-[12px] font-medium', n.active ? 'bg-indigo-50 text-[var(--brand)]' : 'text-zinc-600']">
                                    <svg viewBox="0 0 24 24" fill="none" class="size-4 shrink-0" :class="n.active ? 'text-[var(--brand)]' : 'text-zinc-400'" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path :d="n.d" /></svg>
                                    <span class="hidden sm:inline">{{ n.label }}</span>
                                </div>
                            </div>
                            <div class="bg-zinc-50/70 p-3 sm:p-4">
                                <div class="mb-3 flex items-center justify-between">
                                    <div>
                                        <p class="text-[13px] font-semibold tracking-[-0.01em]">Sales Pipeline</p>
                                        <p class="text-[11px] text-zinc-500">Open value <span class="nums font-medium text-zinc-900">{{ fmt(openValue) }}</span></p>
                                    </div>
                                    <span class="rounded-full px-2.5 py-1 text-[11px] font-semibold text-white" :style="{ background: 'var(--brand)' }">+ New deal</span>
                                </div>
                                <div class="grid grid-cols-3 gap-2 sm:gap-2.5">
                                    <div v-for="(label, s) in stages" :key="label" class="h-[236px] overflow-hidden rounded-xl bg-zinc-100/70 p-1.5 sm:h-[252px] sm:p-2">
                                        <div class="mb-2 flex items-center justify-between px-1 text-[9px] font-semibold uppercase tracking-wide text-zinc-400">
                                            {{ label }} <span class="rounded-full bg-white px-1.5 ring-1 ring-zinc-200">{{ inStage(s).length }}</span>
                                        </div>
                                        <TransitionGroup tag="div" name="flow" class="relative space-y-1.5">
                                            <div v-for="d in inStage(s)" :key="d.id" :class="['rounded-lg border bg-white p-2 shadow-sm', s === 2 ? 'border-emerald-200' : 'border-zinc-200/80']">
                                                <p class="truncate text-[11px] font-semibold tracking-[-0.01em] text-zinc-900">{{ d.co }}</p>
                                                <div class="mt-1.5 flex items-center justify-between">
                                                    <span class="nums text-[11px] font-medium" :class="s === 2 ? 'text-emerald-600' : 'text-zinc-500'">{{ fmt(d.amt) }}</span>
                                                    <span class="grid size-4 place-items-center rounded-full bg-zinc-100 text-[8px] font-semibold text-zinc-600 ring-1 ring-zinc-200">{{ d.who }}</span>
                                                </div>
                                            </div>
                                        </TransitionGroup>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- LOGO STRIP -->
        <section class="px-5 pb-12 pt-8 lg:px-8">
            <div v-reveal class="mx-auto flex max-w-[1180px] flex-col items-center gap-5 lg:flex-row lg:gap-10">
                <p class="max-w-[180px] text-center text-[13px] leading-snug text-zinc-500 lg:text-left">Trusted by growing teams across sales, support and services.</p>
                <div class="hidden h-10 w-px bg-zinc-200 lg:block" />
                <div class="flex flex-1 flex-wrap items-center justify-center gap-3">
                    <span v-for="l in logos" :key="l" class="inline-flex h-12 min-w-[150px] items-center justify-center rounded-full border border-zinc-200 bg-white px-6 text-[15px] font-semibold tracking-[0.08em] text-zinc-400 uppercase">{{ l }}</span>
                </div>
            </div>
        </section>

        <!-- FEATURES BENTO -->
        <section id="features" class="scroll-mt-24 px-5 py-16 lg:px-8 lg:py-24">
            <div class="mx-auto max-w-[1180px]">
                <div v-reveal class="mx-auto mb-12 max-w-2xl text-center">
                    <h2 class="text-[clamp(1.9rem,4vw,2.7rem)] font-semibold leading-tight tracking-[-0.03em]">Unlock Premium Benefits With<br class="hidden sm:block" /> One Connected Workspace.</h2>
                    <p class="mt-3 text-zinc-600">Every record links to the next — a contact's deals, a deal's quotes, the ticket it raised, the project it won.</p>
                </div>

                <div class="grid gap-5 lg:grid-cols-3">
                    <!-- Card 1: pipeline stats -->
                    <div v-reveal class="bento">
                        <h3 class="bento-t">Smart Pipeline Organization</h3>
                        <p class="bento-d">Stages, owners and custom fields — drag deals across a live board.</p>
                        <div class="mini mt-5">
                            <div class="flex items-center justify-between">
                                <div><p class="text-[10px] text-zinc-400">Open deals</p><p class="nums text-[18px] font-semibold">52 deals</p></div>
                                <span class="rounded-full border border-zinc-200 px-2.5 py-1 text-[10px] font-medium text-zinc-600">View board</span>
                            </div>
                            <div class="mt-3 space-y-2">
                                <div v-for="r in pipelineRows" :key="r.label" class="flex items-center gap-2 text-[11px]">
                                    <span class="size-1.5 rounded-full" :style="{ background: r.c }" /><span class="w-16 text-zinc-600">{{ r.label }}</span>
                                    <span class="h-1.5 flex-1 rounded-full bg-zinc-100"><span class="block h-full rounded-full" :style="{ width: r.w + '%', background: r.c }" /></span>
                                    <span class="nums w-5 text-right text-zinc-400">{{ r.n }}</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Card 2: automation -->
                    <div v-reveal="60" class="bento">
                        <h3 class="bento-t">Automated Workflows</h3>
                        <p class="bento-d">Triggers, waits, conditions and actions — follow-ups that never slip.</p>
                        <div class="mini mt-5">
                            <p class="text-[10px] font-semibold uppercase tracking-wide text-zinc-400">When a lead is created</p>
                            <div class="mt-2 space-y-1.5">
                                <div class="flex items-center gap-2 rounded-lg border border-zinc-200 bg-white px-2.5 py-2 text-[11px]"><span class="rounded bg-indigo-50 px-1.5 py-0.5 text-[9px] font-semibold text-[var(--brand)]">WAIT</span>1 day</div>
                                <div class="flex items-center gap-2 rounded-lg border border-zinc-200 bg-white px-2.5 py-2 text-[11px]"><span class="rounded bg-amber-50 px-1.5 py-0.5 text-[9px] font-semibold text-amber-600">IF</span>score ≥ 70 <span class="ml-auto text-zinc-400">→ assign owner</span></div>
                                <div class="flex items-center gap-2 rounded-lg border border-zinc-200 bg-white px-2.5 py-2 text-[11px]"><span class="rounded bg-emerald-50 px-1.5 py-0.5 text-[9px] font-semibold text-emerald-600">SEND</span>Intro email</div>
                            </div>
                            <div class="mt-2 rounded-lg border border-dashed border-indigo-200 px-2.5 py-1.5 text-center text-[10.5px] font-medium text-[var(--brand)]">+ Add step</div>
                        </div>
                    </div>

                    <!-- Card 3: inbox (tall) -->
                    <div v-reveal="120" class="bento lg:row-span-2">
                        <h3 class="bento-t">Shared Inbox &amp; Support</h3>
                        <p class="bento-d">Email, tickets and internal notes threaded onto the contact — with SLA timers.</p>
                        <div class="mini mt-5 flex-1">
                            <div class="flex items-center justify-between"><p class="text-[12px] font-semibold">New messages <span class="ml-1 rounded-full px-1.5 text-[10px] text-white" :style="{ background: 'var(--brand)' }">3</span></p><span class="text-zinc-300">•••</span></div>
                            <div class="mt-3 divide-y divide-zinc-100">
                                <div v-for="m in inbox" :key="m.who" class="flex items-center gap-2.5 py-2.5">
                                    <span class="grid size-7 shrink-0 place-items-center rounded-full bg-indigo-50 text-[10px] font-semibold text-[var(--brand)]">{{ m.who.split(' ').map(w => w[0]).join('') }}</span>
                                    <div class="min-w-0 flex-1"><p class="truncate text-[11.5px] font-semibold">{{ m.who }}</p><p class="truncate text-[10.5px] text-zinc-500">{{ m.sub }}</p></div>
                                    <span class="text-[10px] text-zinc-400">{{ m.t }}</span>
                                </div>
                            </div>
                            <div class="mt-3 rounded-lg bg-indigo-50/70 px-2.5 py-2 text-[10.5px] text-zinc-600"><span class="font-semibold text-[var(--brand)]">SLA</span> · 2 tickets due within 1h</div>
                        </div>
                    </div>

                    <!-- Card 4: projects (wide) -->
                    <div v-reveal="60" class="bento lg:col-span-2 lg:flex-row lg:items-center lg:gap-8">
                        <div class="lg:w-[42%]">
                            <h3 class="bento-t">Real-Time Progress Tracking</h3>
                            <p class="bento-d">Projects hang off won deals. Tasks, time and files roll up live for the whole team.</p>
                        </div>
                        <div class="mini mt-5 flex-1 lg:mt-0">
                            <p class="text-[12px] font-semibold">Project overview</p>
                            <div class="mt-2 grid grid-cols-[1fr_auto_70px] items-center gap-x-3 text-[10px] text-zinc-400"><span>Project</span><span>Team</span><span>Progress</span></div>
                            <div v-for="p in projects" :key="p.name" class="mt-2 grid grid-cols-[1fr_auto_70px] items-center gap-x-3 border-t border-zinc-100 pt-2 text-[11px]">
                                <span class="truncate font-medium text-zinc-800">{{ p.name }}</span>
                                <span class="flex -space-x-1.5"><span v-for="t in p.team" :key="t" class="grid size-5 place-items-center rounded-full bg-zinc-100 text-[8px] font-semibold text-zinc-600 ring-2 ring-white">{{ t }}</span></span>
                                <span class="h-1.5 rounded-full bg-zinc-100"><span class="block h-full rounded-full" :style="{ width: p.pct + '%', background: 'var(--brand)' }" /></span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- WHY -->
        <section id="why" class="scroll-mt-24 px-5 py-16 lg:px-8 lg:py-20">
            <div class="mx-auto max-w-[1180px]">
                <div v-reveal class="mx-auto mb-12 max-w-2xl text-center">
                    <h2 class="text-[clamp(1.9rem,4vw,2.7rem)] font-semibold tracking-[-0.03em]">Why Teams Choose {{ appName }}</h2>
                    <p class="mt-3 text-zinc-600">Built for teams that want one fast system instead of five slow ones. Multi-tenant, real-time and secure by design.</p>
                </div>
                <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
                    <div v-for="(s, i) in stats" :key="s.v" v-reveal="i * 60" :class="['stat relative overflow-hidden rounded-2xl border border-zinc-200/80 p-6', s.tint ? 'stat-tint' : 'bg-white']">
                        <div class="flex items-start justify-between">
                            <p class="nums text-[34px] font-semibold tracking-[-0.03em]">{{ s.v }}</p>
                            <span class="grid size-5 place-items-center rounded-full border border-zinc-200 bg-white"><span class="size-2 rounded-full" :style="{ background: 'var(--brand)' }" /></span>
                        </div>
                        <p class="mt-10 text-[13px] leading-snug text-zinc-600">{{ s.label }}</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- STEPS -->
        <section class="px-5 py-16 lg:px-8 lg:py-20">
            <div class="mx-auto max-w-[1180px]">
                <div v-reveal class="mx-auto mb-12 max-w-2xl text-center">
                    <h2 class="text-[clamp(1.9rem,4vw,2.7rem)] font-semibold tracking-[-0.03em]">Get Started In Just 3 Easy Steps</h2>
                    <p class="mt-3 text-zinc-600">A guided setup designed for speed and simplicity. No credit card required.</p>
                </div>
                <div class="grid items-stretch gap-6 lg:grid-cols-[1fr_1.1fr]">
                    <div v-reveal class="relative min-h-[320px] overflow-hidden rounded-3xl border border-indigo-100 bg-gradient-to-br from-indigo-50 via-violet-50 to-white">
                        <img src="/images/site/shapes.webp" alt="Abstract illustration of connected workspace blocks" class="absolute inset-0 h-full w-full object-cover" loading="lazy" />
                        <div class="absolute bottom-5 left-5 rounded-xl border border-white/70 bg-white/85 px-4 py-3 shadow-sm backdrop-blur">
                            <p class="text-[10px] font-semibold uppercase tracking-wide text-zinc-400">Workspace ready</p>
                            <p class="text-[13px] font-semibold">acme.{{ appName.toLowerCase() }}.app</p>
                        </div>
                    </div>
                    <div class="space-y-4">
                        <div v-for="(s, i) in steps" :key="s.n" v-reveal="i * 80" class="flex gap-5 rounded-2xl border border-zinc-200/80 bg-white p-6 shadow-[0_8px_30px_-18px_rgba(24,24,27,0.25)]">
                            <span class="grid size-11 shrink-0 place-items-center rounded-full text-[13px] font-semibold text-white" :style="{ background: 'var(--brand)' }">{{ s.n }}</span>
                            <div><h3 class="text-[16px] font-semibold tracking-[-0.01em]">{{ s.t }}</h3><p class="mt-1 text-[13.5px] leading-relaxed text-zinc-600">{{ s.d }}</p></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- TESTIMONIALS -->
        <section id="testimonials" class="scroll-mt-24 px-5 py-16 lg:px-8 lg:py-20">
            <div class="mx-auto max-w-[1180px]">
                <div v-reveal class="mx-auto mb-12 max-w-2xl text-center">
                    <h2 class="text-[clamp(1.9rem,4vw,2.7rem)] font-semibold leading-tight tracking-[-0.03em]">Real Results, Real Impact.<br />Our Success Stories</h2>
                    <p class="mt-3 text-zinc-600">Teams that moved their pipeline, inbox and support into one place.</p>
                </div>
                <div class="grid gap-5 md:grid-cols-3">
                    <figure v-for="(t, i) in testimonials" :key="t.who" v-reveal="i * 80" class="flex flex-col rounded-2xl border border-zinc-200/80 bg-white p-7">
                        <div class="flex gap-0.5 text-amber-400"><svg v-for="k in 5" :key="k" viewBox="0 0 20 20" class="size-4" fill="currentColor"><path d="M10 1.5l2.6 5.4 5.9.8-4.3 4.1 1.1 5.9L10 14.9l-5.3 2.8 1.1-5.9L1.5 7.7l5.9-.8z" /></svg></div>
                        <blockquote class="mt-4 flex-1 text-[15px] leading-relaxed text-zinc-700">“{{ t.q }}”</blockquote>
                        <figcaption class="mt-6 flex items-center gap-3">
                            <span class="grid size-10 place-items-center rounded-full bg-indigo-50 text-[12px] font-semibold text-[var(--brand)]">{{ t.ini }}</span>
                            <div><p class="text-[13.5px] font-semibold">{{ t.who }}</p><p class="text-[12px] text-zinc-500">{{ t.role }}</p></div>
                        </figcaption>
                    </figure>
                </div>
            </div>
        </section>

        <!-- PRICING -->
        <section id="pricing" class="scroll-mt-24 px-5 py-16 lg:px-8 lg:py-20">
            <div class="mx-auto max-w-[1180px]">
                <div v-reveal class="mx-auto mb-12 max-w-2xl text-center">
                    <h2 class="text-[clamp(1.9rem,4vw,2.7rem)] font-semibold tracking-[-0.03em]">Simple, Transparent Pricing</h2>
                    <p class="mt-3 text-zinc-600">Start free. Upgrade when the team grows. Cancel anytime.</p>
                </div>
                <div class="grid gap-5 md:grid-cols-3">
                    <div v-for="(p, i) in plans" :key="p.name" v-reveal="i * 80" :class="['relative flex flex-col rounded-2xl border p-7', p.hot ? 'border-transparent bg-zinc-900 text-white shadow-[0_30px_60px_-30px_rgba(79,70,229,0.6)]' : 'border-zinc-200/80 bg-white']">
                        <span v-if="p.hot" class="absolute right-5 top-5 rounded-full px-2.5 py-1 text-[10.5px] font-semibold text-white" :style="{ background: 'var(--brand)' }">Most popular</span>
                        <p class="text-[14px] font-semibold">{{ p.name }}</p>
                        <p class="mt-3 flex items-baseline gap-1.5"><span class="nums text-[40px] font-semibold tracking-[-0.03em]">{{ p.price }}</span><span :class="['text-[13px]', p.hot ? 'text-zinc-400' : 'text-zinc-500']">{{ p.per }}</span></p>
                        <p :class="['mt-1 text-[12.5px]', p.hot ? 'text-zinc-400' : 'text-zinc-500']">{{ p.seats }}</p>
                        <ul class="mt-6 flex-1 space-y-2.5 text-[13.5px]">
                            <li v-for="it in p.items" :key="it" class="flex items-start gap-2.5">
                                <svg viewBox="0 0 24 24" fill="none" class="mt-0.5 size-4 shrink-0" :class="p.hot ? 'text-indigo-300' : 'text-[var(--brand)]'" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12l5 5L20 7" /></svg>
                                <span :class="p.hot ? 'text-zinc-200' : 'text-zinc-700'">{{ it }}</span>
                            </li>
                        </ul>
                        <Link href="/register" :class="['mt-7 inline-flex justify-center rounded-full px-5 py-2.5 text-sm font-semibold transition-transform hover:-translate-y-0.5', p.hot ? 'bg-white text-zinc-900' : 'border border-zinc-300 text-zinc-900 hover:bg-zinc-50']">
                            {{ p.name === 'Free' ? 'Start for free' : 'Start 14-day trial' }}
                        </Link>
                    </div>
                </div>
            </div>
        </section>

        <!-- CTA -->
        <section class="px-5 py-16 lg:px-8">
            <div v-reveal class="relative mx-auto max-w-[1180px] overflow-hidden rounded-3xl px-6 py-16 text-center text-white" :style="{ background: 'linear-gradient(135deg, var(--brand), #7c3aed)' }">
                <img src="/images/site/cloud.webp" alt="" class="pointer-events-none absolute -left-16 -top-10 w-[300px] opacity-40" loading="lazy" />
                <img src="/images/site/cards.webp" alt="" class="pointer-events-none absolute -bottom-10 -right-6 hidden w-[260px] rotate-[-8deg] rounded-3xl opacity-90 mix-blend-luminosity lg:block" loading="lazy" />
                <h2 class="relative text-[clamp(1.9rem,4vw,2.8rem)] font-semibold tracking-[-0.03em]">Bring your whole pipeline together.</h2>
                <p class="relative mx-auto mt-3 max-w-lg text-white/80">Create a workspace in under a minute. Invite your team. No credit card required.</p>
                <div class="relative mt-8 flex flex-wrap justify-center gap-3">
                    <Link href="/register" class="inline-flex items-center rounded-full bg-white px-6 py-3 text-sm font-semibold text-zinc-900 shadow-lg transition-transform hover:-translate-y-0.5">Get started free</Link>
                    <Link href="/contact" class="inline-flex items-center rounded-full border border-white/40 px-6 py-3 text-sm font-semibold text-white transition-colors hover:bg-white/10">Talk to us</Link>
                </div>
            </div>
        </section>

        <!-- FOOTER -->
        <footer class="border-t border-zinc-100 px-5 py-10 lg:px-8">
            <div class="mx-auto flex max-w-[1180px] flex-col items-center justify-between gap-4 sm:flex-row">
                <div class="flex items-center gap-2.5">
                    <span class="grid size-7 place-items-center rounded-lg text-xs font-bold text-white" :style="{ background: 'var(--brand)' }">{{ appName[0] }}</span>
                    <span class="text-sm text-zinc-500">© {{ new Date().getFullYear() }} {{ appName }} — the all-in-one CRM for growing teams.</span>
                </div>
                <div class="flex flex-wrap justify-center gap-6 text-sm text-zinc-500">
                    <a href="#features" class="hover:text-zinc-900">Features</a>
                    <a href="#pricing" class="hover:text-zinc-900">Pricing</a>
                    <Link href="/contact" class="hover:text-zinc-900">Contact</Link>
                    <Link href="/privacy" class="hover:text-zinc-900">Privacy</Link>
                    <Link href="/terms" class="hover:text-zinc-900">Terms</Link>
                </div>
            </div>
        </footer>
    </div>
</template>

<style scoped>
@keyframes rise-kf { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: none; } }
.rise { opacity: 0; animation: rise-kf 0.75s cubic-bezier(0.2, 0.7, 0.3, 1) forwards; }

.reveal { opacity: 0; transform: translateY(22px); transition: opacity 0.75s cubic-bezier(0.2,0.7,0.3,1), transform 0.75s cubic-bezier(0.2,0.7,0.3,1); }
.reveal.is-visible { opacity: 1; transform: none; }

@keyframes float-kf { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
.float { animation: float-kf 7s ease-in-out infinite; animation-delay: 1.4s; animation-fill-mode: both; transform: translate3d(0,0,0); backface-visibility: hidden; }

/* Paint the final look before any image arrives, then cross-fade images in — no flash, no shift. */
.hero-bg { background: linear-gradient(to bottom, #c7c4f6 0%, #dedbfb 42%, #fff 100%); }
.hero-sky { mask-image: linear-gradient(to bottom, #000 55%, transparent 100%); -webkit-mask-image: linear-gradient(to bottom, #000 55%, transparent 100%); }
/* Scroll-driven motion: --sy = scrollY (px), --p = 0..1 progress through the hero. */
.hero { --sy: 0px; --p: 0; }
.px-sky { transform: translate3d(0, calc(var(--sy) * 0.35), 0) scale(1.04); }
.px-cloud { transform: translate3d(0, calc(var(--sy) * -0.18), 0); }
.hero-copy { transform: translate3d(0, calc(var(--p) * -48px), 0); opacity: calc(1 - var(--p) * 1.25); will-change: transform, opacity; }
.tilt { transform: rotateX(calc(9deg * (1 - var(--p)))) scale(calc(0.965 + var(--p) * 0.035)); transform-origin: 50% 0; will-change: transform; transition: transform 0.08s linear; }
.role { opacity: calc(1 - var(--p) * 1.6); transform: translate3d(0, calc(var(--p) * 24px), 0); }
.fade-img { opacity: 0; transition: opacity 0.9s ease; }
.fade-img.is-loaded { opacity: 1; }
.px-sky.is-loaded, .px-cloud.is-loaded { transition: opacity 0.9s ease; }
.cloud { opacity: 0.95; transform: translate3d(0,0,0); backface-visibility: hidden; }
.cloud-a { left: -6%; top: 34%; animation: drift-a 26s ease-in-out infinite; }
.cloud-b { right: -5%; top: 22%; animation: drift-b 30s ease-in-out infinite; }
@keyframes drift-a { 0%,100% { transform: translate3d(0,0,0); } 50% { transform: translate3d(40px,0,0); } }
@keyframes drift-b { 0%,100% { transform: translate3d(0,0,0); } 50% { transform: translate3d(-36px,0,0); } }

.flow-move { transition: transform 0.55s cubic-bezier(0.2,0.7,0.3,1); }
.flow-enter-active { transition: opacity 0.45s ease, transform 0.45s cubic-bezier(0.2,0.7,0.3,1); }
.flow-leave-active { transition: opacity 0.3s ease, transform 0.3s ease; position: absolute; left: 0; right: 0; }
.flow-enter-from { opacity: 0; transform: translateX(-16px) scale(0.95); }
.flow-leave-to { opacity: 0; transform: translateX(16px) scale(0.95); }

.bento { display: flex; flex-direction: column; border-radius: 1.25rem; border: 1px solid rgb(228 228 231 / 0.8); background: linear-gradient(180deg, #fff, #fafafa); padding: 1.6rem; box-shadow: 0 10px 30px -22px rgb(24 24 27 / 0.3); }
.bento-t { font-size: 17px; font-weight: 600; letter-spacing: -0.01em; }
.bento-d { margin-top: 0.35rem; font-size: 13.5px; line-height: 1.55; color: rgb(82 82 91); }
.mini { border-radius: 0.9rem; border: 1px solid rgb(228 228 231 / 0.8); background: #fff; padding: 0.9rem 1rem; }

.stat-tint { background: linear-gradient(180deg, color-mix(in srgb, var(--brand) 14%, #fff), #fff 70%); }

@media (max-width: 768px) {
    .float, .cloud { animation: none !important; }
    .cloud-b { display: none; }
}
@media (prefers-reduced-motion: reduce) {
    .rise, .float, .cloud { animation: none; }
    .px-sky, .px-cloud, .hero-copy, .tilt, .role { transform: none; opacity: 1; }
    .rise { opacity: 1; transform: none; }
    .reveal { opacity: 1; transform: none; transition: none; }
    .flow-move, .flow-enter-active, .flow-leave-active { transition: none; }
}
</style>
