<script setup>
import { computed, onMounted, watch } from 'vue';
import { Link, router, usePage } from '@inertiajs/vue3';
import { Toast } from '@/Components/ui';
import { useToastStore } from '@/Stores/toast';

const page = usePage();
const toast = useToastStore();

const branding = computed(() => page.props.tenant?.branding ?? {});
const workspace = computed(() => page.props.tenant?.name ?? 'Customer Portal');
const contact = computed(() => page.props.portalAuth?.contact);

const applyBrand = () => {
    const color = branding.value?.brand_color;
    if (color) document.documentElement.style.setProperty('--brand', color);
};
onMounted(applyBrand);
watch(() => branding.value?.brand_color, applyBrand);

// Surface flash messages as toasts.
watch(() => page.props.flash?.success, (m) => m && toast.push({ message: m, type: 'success' }), { immediate: true });
watch(() => page.props.flash?.error, (m) => m && toast.push({ message: m, type: 'error' }), { immediate: true });

const nav = [
    { label: 'Overview', href: '/portal' },
    { label: 'Deals', href: '/portal/deals' },
    { label: 'Quotes', href: '/portal/quotes' },
    { label: 'Projects', href: '/portal/projects' },
    { label: 'Tickets', href: '/portal/tickets' },
    { label: 'Profile', href: '/portal/profile' },
];
const isActive = (href) => href === '/portal' ? page.url === '/portal' : page.url.startsWith(href);
const logout = () => router.post('/portal/logout');
const impersonating = computed(() => page.props.portalAuth?.impersonating);
const stopImpersonating = () => router.post('/portal/stop-impersonating');
</script>

<template>
    <div class="min-h-[100dvh] bg-canvas">
        <!-- Staff impersonation banner -->
        <div v-if="impersonating" class="flex flex-wrap items-center justify-center gap-2 bg-warning px-4 py-2 text-center text-[13px] font-medium text-white">
            <svg viewBox="0 0 24 24" fill="none" class="size-4" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7z" /><circle cx="12" cy="12" r="3" /></svg>
            You're viewing the portal as <strong>{{ contact?.name }}</strong>.
            <button class="ml-1 rounded-md bg-white/20 px-2 py-0.5 font-semibold hover:bg-white/30" @click="stopImpersonating">Exit impersonation</button>
        </div>

        <header class="bg-[#102f29] text-white">
            <div class="mx-auto flex max-w-6xl items-center justify-between gap-4 px-4 py-5 sm:px-8">
                <Link href="/portal" class="flex min-w-0 items-center gap-3">
                    <img v-if="branding.logo" :src="branding.logo" alt="" class="size-10 rounded-xl object-cover" />
                    <span v-else class="grid size-10 shrink-0 place-items-center rounded-xl bg-brand text-lg font-semibold">{{ workspace[0] }}</span>
                    <span class="truncate text-xl font-semibold tracking-tight">{{ workspace }}</span>
                </Link>
                <button class="shrink-0 rounded-lg border border-white/30 px-4 py-2 text-sm hover:bg-white/10" @click="logout">Sign out</button>
            </div>
        </header>
        <div class="mx-auto grid max-w-6xl items-start gap-6 px-4 py-6 sm:px-8 md:grid-cols-[180px_1fr] md:gap-9 md:py-10">
            <nav class="grid grid-cols-3 gap-1 rounded-2xl border border-hairline bg-surface p-2 shadow-e1 md:grid-cols-1">
                <Link v-for="n in nav" :key="n.href" :href="n.href" :class="['rounded-xl px-2 py-3 text-center text-[13px] font-medium md:px-4 md:text-left md:text-sm', isActive(n.href) ? 'brand-wash text-[var(--brand)]' : 'text-ink-soft hover:bg-sunken']">{{ n.label }}</Link>
            </nav>
            <main class="min-w-0"><slot /></main>
        </div>

        <footer class="pb-8 text-center text-xs text-faint">
            <span v-if="contact">Signed in as {{ contact.email }} · </span>Powered by Knit
        </footer>

        <Toast />
    </div>
</template>
