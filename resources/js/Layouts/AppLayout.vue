<script setup>
import { MagnifyingGlassIcon, Bars3Icon, XMarkIcon, ChevronUpDownIcon, Squares2X2Icon, ChartBarIcon, BriefcaseIcon, ChatBubbleLeftRightIcon, LifebuoyIcon, MegaphoneIcon, UserGroupIcon, BoltIcon, CubeIcon } from '@heroicons/vue/24/outline';
import KnitLogo from '@/Components/marketing/KnitLogo.vue';
import { computed, onMounted, onBeforeUnmount, nextTick, ref, watch, h } from 'vue';
import { Link, router, usePage } from '@inertiajs/vue3';
import { Avatar, Toast, CommandPalette, Dropdown, DropdownItem } from '@/Components/ui';
import { useTenant } from '@/Composables/useTenant';
import { useEcho } from '@/Composables/useEcho';
import { usePermissions } from '@/Composables/usePermissions';
import { useToastStore } from '@/Stores/toast';

const page = usePage();
const { can } = usePermissions();

// Nudge Owners/Admins to configure their own SMTP (until they do, email uses the
// platform default). Drives the dashboard banner + a red dot on the account menu.
const mailNeedsSetup = computed(() => page.props.tenant?.mail_configured === false && can('settings.update'));
const { tenant } = useTenant();
const toast = useToastStore();

const branding = computed(() => tenant.value?.branding ?? {});
const user = computed(() => page.props.auth?.user);

// Mobile navigation drawer (the sidebar is a slide-in overlay below lg).
const mobileNav = ref(false);

const applyBrand = () => {
    const color = branding.value?.brand_color;
    if (color) document.documentElement.style.setProperty('--brand', color);
};
onMounted(applyBrand);
watch(() => branding.value?.brand_color, applyBrand);

onMounted(() => {
    const id = tenant.value?.id;
    if (id) {
        useEcho(`tenant.${id}.notifications`, '.NoteCreated', (e) => toast.push({ message: e.message, type: 'info' }));
        useEcho(`tenant.${id}.notifications`, '.UserMentioned', (e) => {
            if (e.to_user_id === user.value?.id) toast.push({ message: e.message, type: 'info' });
        });
    }
});

// Minimal stroke icons (no emoji per design system).
const icon = (d) => () => h('svg', { viewBox: '0 0 24 24', fill: 'none', class: 'size-[18px]', stroke: 'currentColor', 'stroke-width': '1.6', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [h('path', { d })]);
const icons = {
    help: icon('M12 22a10 10 0 100-20 10 10 0 000 20zM9.1 9a2.9 2.9 0 015.6 1c0 1.9-2.9 2.5-2.9 2.5M12 17h.01'),
    settings: icon('M12 15a3 3 0 100-6 3 3 0 000 6zM19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 11-2.83 2.83l-.06-.06a1.65 1.65 0 00-2.82 1.17V21a2 2 0 11-4 0v-.09A1.65 1.65 0 007 19.4l-.06.06a2 2 0 11-2.83-2.83l.06-.06A1.65 1.65 0 004.6 9H4.5a2 2 0 110-4h.09A1.65 1.65 0 006 4.6l-.06-.06a2 2 0 112.83-2.83l.06.06A1.65 1.65 0 0011 2.6V2.5a2 2 0 014 0v.09c0 .67.39 1.27 1 1.51.34.14.72.06 1-.2l.06-.06a2 2 0 112.83 2.83l-.06.06c-.26.28-.34.66-.2 1V9c.24.61.84 1 1.51 1h.09a2 2 0 010 4h-.09c-.67 0-1.27.39-1.51 1z'),
};

// Keep all destinations in the command palette, including collapsed groups.
const baseSections = [
    { items: [
        { label: 'Dashboard', href: '/dashboard' },
        { label: 'Reports', href: '/reports' },
    ] },
    { label: 'Sales', items: [
        { label: 'Contacts', href: '/contacts' },
        { label: 'Companies', href: '/companies' },
        { label: 'Leads', href: '/leads' },
        { label: 'Deals', href: '/deals' },
        { label: 'Quotes', href: '/quotes' },
        { label: 'Accounts', href: '/accounts' },
    ] },
    { label: 'Communicate', items: [
        { label: 'Inbox', href: '/inbox' },
        { label: 'Team chat', href: '/chat' },
    ] },
    { label: 'Support', items: [
        { label: 'Tickets', href: '/tickets' },
        { label: 'Knowledge base', href: '/kb' },
    ] },
    { label: 'Marketing', items: [
        { label: 'Campaigns', href: '/campaigns' },
        { label: 'Forms', href: '/forms' },
    ] },
    { label: 'Collaborate', items: [
        { label: 'Projects', href: '/projects' },
        { label: 'Activity feed', href: '/feed' },
    ] },
    { label: 'Automate', items: [
        { label: 'Tasks', href: '/tasks' },
        { label: 'Workflows', href: '/workflows' },
    ] },
    { items: [
        { label: 'User guide', href: '/guide' },
    ] },
];

// Workspace / admin — surfaced in the account menu and ⌘K, not the main nav.
const workspaceLinks = [
    { label: 'Settings', href: '/settings/branding' },
    { label: 'Email', href: '/settings/email' },
    { label: 'Members', href: '/members' },
    { label: 'Billing', href: '/settings/billing' },
    { label: 'Security', href: '/settings/security' },
    { label: 'Audit log', href: '/settings/audit' },
    { label: 'Developer', href: '/settings/webhooks' },
    { label: 'Modules', href: '/settings/modules' },
];

// Inject a dynamic "Industry" section for the tenant's enabled modules.
const sections = computed(() => {
    const entries = page.props.industryNav ?? [];
    if (!entries.length) return baseSections;
    return [...baseSections, { label: 'Industry', items: entries.map((e) => ({ label: e.label, href: e.href })) }];
});

const isActive = (href) => page.url.split('?')[0] === href || page.url.startsWith(href + '/');
const groupIcons = {
    Sales: BriefcaseIcon, Communicate: ChatBubbleLeftRightIcon, Support: LifebuoyIcon,
    Marketing: MegaphoneIcon, Collaborate: UserGroupIcon, Automate: BoltIcon, Industry: CubeIcon,
};
const groups = computed(() => sections.value.filter(section => section.label));
const currentGroup = computed(() => groups.value.find(g => g.items.some(item => isActive(item.href))));
const expanded = ref(currentGroup.value?.label || 'Sales');
watch(currentGroup, group => { if (group) expanded.value = group.label; });

const commands = computed(() => [
    ...sections.value.flatMap((s) => s.items),
    ...workspaceLinks,
].map((n, i) => ({ id: i, label: n.label, href: n.href, group: 'Go to' })));
const openSearch = () => window.dispatchEvent(new CustomEvent('knit:open-command-palette'));
const logout = () => router.post('/logout');

// Dark mode — persisted to localStorage, applied to <html> (init script in app.blade).
const isDark = ref(false);
onMounted(() => { isDark.value = document.documentElement.classList.contains('dark'); });
const toggleTheme = () => {
    isDark.value = !isDark.value;
    document.documentElement.classList.toggle('dark', isDark.value);
    localStorage.setItem('knit-theme', isDark.value ? 'dark' : 'light');
};
const sun = icon('M12 1v2M12 21v2M4.2 4.2l1.4 1.4M18.4 18.4l1.4 1.4M1 12h2M21 12h2M4.2 19.8l1.4-1.4M18.4 5.6l1.4-1.4M12 8a4 4 0 100 8 4 4 0 000-8z');
const moon = icon('M21 12.8A9 9 0 1111.2 3a7 7 0 009.8 9.8z');
const chevron = icon('M6 9l6 6 6-6');

// First-visit coachmark — points new users at the User guide nav link, once.
// Dismissal is remembered per user on this device (localStorage).
const guideHint = ref(false);
const guideHintCard = ref(null);
const guideHintStyle = ref({});
const guideHintArrowStyle = ref({});
const guideHintKey = computed(() => `knit-guide-hint-seen:${user.value?.id ?? 'anon'}`);

// Anchor the card beside the link, but clamp it inside the viewport (the link
// sits near the bottom edge) and let the arrow track the link's true centre.
const positionGuideHint = () => {
    const el = document.querySelector('[data-nav="/guide"]');
    if (!el) return;
    const r = el.getBoundingClientRect();
    const margin = 10;
    const cardH = guideHintCard.value?.offsetHeight || 150;
    const linkCenter = r.top + r.height / 2;
    const top = Math.max(margin, Math.min(linkCenter - cardH / 2, window.innerHeight - cardH - margin));
    guideHintStyle.value = { top: `${Math.round(top)}px`, left: `${Math.round(r.right + 14)}px` };
    guideHintArrowStyle.value = { top: `${Math.round(Math.max(14, Math.min(linkCenter - top, cardH - 14)))}px` };
};

const stopTrackingGuideHint = () => {
    window.removeEventListener('resize', positionGuideHint);
    window.removeEventListener('scroll', positionGuideHint, true);
};

const dismissGuideHint = () => {
    if (!guideHint.value) return;
    guideHint.value = false;
    try { localStorage.setItem(guideHintKey.value, '1'); } catch { /* ignore */ }
    stopTrackingGuideHint();
};

let guideTimer;
onMounted(() => {
    if (!user.value || page.url.startsWith('/guide')) return;
    try { if (localStorage.getItem(guideHintKey.value) === '1') return; } catch { return; }
    guideTimer = setTimeout(() => {
        const el = document.querySelector('[data-nav="/guide"]');
        if (!el) return;
        if (!window.matchMedia('(min-width:1024px)').matches) return;
        guideHint.value = true;
        nextTick(positionGuideHint); // measure the rendered card, then place it
        window.addEventListener('resize', positionGuideHint);
        window.addEventListener('scroll', positionGuideHint, true); // follow nav/page scroll
    }, 650);
});

// Close the mobile drawer on navigation; visiting the guide dismisses the hint.
watch(() => page.url, (url) => { mobileNav.value = false; if (url.startsWith('/guide')) dismissGuideHint(); });
onBeforeUnmount(() => { clearTimeout(guideTimer); stopTrackingGuideHint(); });
</script>

<template>
    <div class="workspace flex min-h-dvh bg-canvas" @keydown.esc="mobileNav = false">
        <!-- Mobile drawer backdrop -->
        <Transition enter-active-class="transition-opacity duration-200" leave-active-class="transition-opacity duration-200" enter-from-class="opacity-0" leave-to-class="opacity-0">
            <div v-if="mobileNav" class="fixed inset-0 z-40 bg-gray-900/40 backdrop-blur-sm lg:hidden" @click="mobileNav = false" />
        </Transition>

        <aside :class="mobileNav ? 'translate-x-0' : '-translate-x-full'"
            class="fixed inset-y-0 left-0 z-50 flex h-dvh w-[248px] shrink-0 flex-col side-panel transition-transform lg:transition-none lg:sticky lg:top-0 lg:z-auto lg:translate-x-0">
            <div class="flex h-[76px] shrink-0 items-center justify-between px-6">
                <Link href="/dashboard" class="flex min-w-0 items-center gap-3 text-white">
                    <img v-if="branding.logo" :src="branding.logo" alt="" class="size-9 rounded-xl object-cover" />
                    <KnitLogo v-if="!branding.logo && (!branding.name || branding.name === 'Knit')" class="text-[28px]" />
                    <span v-else class="truncate text-xl font-semibold tracking-tight">{{ branding.name || 'Knit' }}</span>
                </Link>
                <button class="p-2 lg:hidden" aria-label="Close menu" @click="mobileNav=false"><XMarkIcon class="size-5"/></button>
            </div>
            <nav class="min-h-0 flex-1 overflow-y-auto px-4 py-2" aria-label="Workspace">
                <Link v-for="item in baseSections[0].items" :key="item.href" :href="item.href" class="nav-row" :aria-current="isActive(item.href) ? 'page' : undefined">
                    <component :is="item.href==='/dashboard' ? Squares2X2Icon : ChartBarIcon" class="size-5"/>{{ item.label }}
                </Link>
                <p class="mb-3 mt-6 border-t border-white/15 px-3 pt-6 text-[10px] font-semibold tracking-[.18em] text-white/65">WORKSPACE</p>
                <div v-for="group in groups" :key="group.label">
                    <button class="nav-row" :aria-expanded="expanded === group.label" @click="expanded = expanded === group.label ? null : group.label">
                        <component :is="groupIcons[group.label]" class="size-5" />{{ group.label }}
                        <component :is="chevron" class="ml-auto size-4 transition-transform" :class="expanded === group.label ? 'rotate-180' : ''"/>
                    </button>
                    <div v-if="expanded === group.label" class="mb-2 ml-[22px] border-l border-white/20 pl-3">
                        <Link v-for="item in group.items" :key="item.href" :href="item.href" class="nav-row sub" :aria-current="isActive(item.href) ? 'page' : undefined">{{ item.label }}</Link>
                    </div>
                </div>
            </nav>
            <div class="border-t border-white/10 px-4 py-3">
                <Link href="/settings/branding" class="nav-row"><component :is="icons.settings"/> Settings</Link>
                <Link href="/guide" data-nav="/guide" class="nav-row" :class="{'guide-hint-target':guideHint}"><component :is="icons.help"/> User guide</Link>
            </div>
        </aside>

        <div class="flex min-w-0 flex-1 flex-col">
            <header class="relative z-20 flex h-[72px] items-center gap-3 border-b border-hairline bg-surface px-4 sm:px-7">
                <button class="p-2 lg:hidden" aria-label="Open navigation menu" @click="mobileNav=true"><Bars3Icon class="size-6"/></button>
                <slot name="header">
                    <div class="hidden items-center gap-3 text-sm font-medium xl:flex">
                        <span class="text-muted">{{ currentGroup?.label || 'Workspace' }}</span>
                        <span class="text-faint">/</span>{{ $page.props.title || commands.find(item => isActive(item.href))?.label }}
                    </div>
                </slot>
                <button @click="openSearch" class="ml-auto flex min-w-0 items-center gap-2 rounded-xl border border-hairline bg-canvas px-3 py-2.5 text-sm text-muted hover:border-faint sm:w-72">
                    <MagnifyingGlassIcon class="size-4 shrink-0"/><span class="truncate">Search<span class="hidden sm:inline"> workspace</span></span>
                    <kbd class="ml-auto hidden rounded-md border border-hairline bg-surface px-1.5 text-xs sm:block">⌘ K</kbd>
                </button>
                <button class="rounded-xl p-3 hover:bg-sunken" aria-label="Toggle dark mode" @click="toggleTheme"><component :is="isDark ? sun : moon" /></button>
                <Dropdown v-if="user" class="shrink-0">
                    <template #trigger>
                        <button aria-label="Account menu" class="flex w-full items-center gap-2.5 rounded-[var(--radius-control)] px-2 py-1.5 text-left transition-colors hover:bg-sunken">
                            <div class="relative shrink-0">
                                <Avatar :name="user.name" />
                                <span v-if="mailNeedsSetup" class="absolute -right-0.5 -top-0.5 size-2.5 rounded-full bg-critical ring-2 ring-surface" title="Set up email sending" />
                            </div>
                            <div class="hidden min-w-0 max-w-40 md:block">
                                <p class="truncate text-[13px] font-medium text-ink">{{ user.name }}</p>
                                <p class="truncate text-[11px] text-muted">{{ user.email }}</p>
                            </div>
                            <ChevronUpDownIcon class="hidden size-4 text-muted md:block" />
                        </button>
                    </template>
                    <p class="px-2.5 pb-1 pt-1.5 text-[10px] font-semibold uppercase tracking-wider text-faint">Workspace</p>
                    <DropdownItem v-for="w in workspaceLinks" :key="w.href" :href="w.href">
                        <span class="flex items-center gap-2">
                            {{ w.label }}
                            <span v-if="w.href === '/settings/email' && mailNeedsSetup" class="size-1.5 rounded-full bg-critical" title="Not configured" />
                        </span>
                    </DropdownItem>
                    <div class="my-1 border-t border-hairline-soft" />
                    <DropdownItem as="button" @click="logout">Sign out</DropdownItem>
                </Dropdown>
            </header>
            <main class="flex-1 overflow-y-auto">
                <div class="mx-auto max-w-[1400px] px-4 py-6 sm:px-6 lg:px-9 lg:py-9">
                    <slot />
                </div>
            </main>
        </div>

        <!-- First-visit coachmark pointing at the User guide link -->
        <Transition name="guide-hint">
            <div v-if="guideHint" class="fixed z-40 hidden lg:block" :style="guideHintStyle">
                <div ref="guideHintCard" class="relative w-[244px] rounded-[var(--radius-control)] border border-hairline bg-surface p-3.5 shadow-e2">
                    <span class="absolute right-full -mr-[5px] -translate-y-1/2" :style="guideHintArrowStyle">
                        <span class="block size-2.5 rotate-45 border-b border-l border-hairline bg-surface" />
                    </span>
                    <p class="text-[13px] font-semibold text-ink">New to Knit?</p>
                    <p class="mt-1 text-[12px] leading-relaxed text-muted">
                        Step-by-step help for every feature lives in the
                        <span class="font-medium text-ink">User guide</span> — right here in the sidebar.
                    </p>
                    <div class="mt-3 flex items-center gap-2">
                        <Link
                            href="/guide"
                            class="rounded-[var(--radius-control)] bg-[var(--brand)] px-2.5 py-1.5 text-[12px] font-medium text-white transition-opacity hover:opacity-90"
                            @click="dismissGuideHint"
                        >
                            Open the guide
                        </Link>
                        <button
                            class="rounded-[var(--radius-control)] px-2 py-1.5 text-[12px] font-medium text-muted transition-colors hover:text-ink"
                            @click="dismissGuideHint"
                        >
                            Got it
                        </button>
                    </div>
                </div>
            </div>
        </Transition>

        <Toast />
        <CommandPalette :commands="commands" />
    </div>
</template>

<style scoped>
.side-panel {
    background:color-mix(in srgb, var(--brand) 23%, #0e1920);
    color: #dce4ea;
}
.side-panel nav {scrollbar-width:thin; scrollbar-color:#ffffff30 transparent}
.nav-row {
    display:flex; align-items:center; gap:12px; padding:0 12px; width:100%; min-height:44px;
    font-size:14px; font-weight:500; border-radius:10px; transition:background .18s;
}
.nav-row:hover, .nav-row[aria-expanded=true] { background:#ffffff0e; color:white }
.nav-row.sub { min-height:36px; font-size:13px; margin-top:3px }
.nav-row[aria-current] { background:color-mix(in srgb,var(--brand) 18%,white); color:#15202a }
.workspace main :deep(h1.text-xl) { font-size:clamp(24px,2.2vw,32px); line-height:1.2; letter-spacing:-.04em }

/* Coachmark target — a gentle brand ring that breathes to draw the eye. */
.guide-hint-target {
    animation: guide-hint-pulse 1.8s ease-in-out infinite;
}
@keyframes guide-hint-pulse {
    0%, 100% { box-shadow: 0 0 0 0 color-mix(in srgb, var(--brand) 45%, transparent); }
    50% { box-shadow: 0 0 0 4px color-mix(in srgb, var(--brand) 12%, transparent); }
}

.guide-hint-enter-active { transition: opacity 0.3s ease, transform 0.3s ease; }
.guide-hint-leave-active { transition: opacity 0.2s ease; }
.guide-hint-enter-from { opacity: 0; transform: translateX(-6px); }
.guide-hint-leave-to { opacity: 0; }
</style>
