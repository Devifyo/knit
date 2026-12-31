<script setup>
import { Link } from '@inertiajs/vue3';
import KnitLogo from '@/Components/marketing/KnitLogo.vue';
import { ArrowLeftIcon } from '@heroicons/vue/24/outline';

defineProps({ title: String, subtitle: String, portal: Boolean });
</script>

<template>
    <div class="auth-page relative isolate flex min-h-dvh flex-col overflow-hidden bg-canvas text-ink">
        <svg class="pointer-events-none absolute inset-0 -z-10 h-full w-full text-brand opacity-20" viewBox="0 0 1440 900" fill="none" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <path v-for="i in 36" :key="i" :d="`M-50 ${230 + i*10} C300 ${100+i*16} 260 ${900-i*5} 720 480 S1200 ${660-i*15} 1490 ${230+i*11}`" stroke="currentColor" stroke-width="1.3"/>
        </svg>
        <header class="flex items-center justify-between px-5 py-6 sm:px-10">
            <Link href="/" class="flex text-2xl"><KnitLogo /></Link>
            <Link href="/" class="flex items-center gap-2 text-sm font-medium text-ink-soft hover:underline"><ArrowLeftIcon class="size-4"/> Back to site</Link>
        </header>
        <main class="my-auto px-3 py-5">
            <div class="auth mx-auto w-full max-w-[480px] rounded-[26px] border border-hairline bg-surface px-5 py-8 shadow-[0_20px_70px_-24px_#18362932] sm:p-10">
                <div class="mb-7 text-center">
                    <span class="mx-auto mb-5 grid size-13 place-items-center rounded-[16px] bg-brand text-white shadow-e1">
                        <KnitLogo mark-only class="text-[28px]" />
                    </span>
                    <p v-if="portal" class="mb-2 text-xs font-semibold uppercase tracking-widest text-muted">Customer portal</p>
                    <h1 class="text-[30px] font-semibold leading-tight tracking-[-.045em] wrap-anywhere">{{ title }}</h1>
                    <p v-if="subtitle || $slots.subtitle" class="mt-2 text-[15px] leading-relaxed text-muted wrap-anywhere"><slot name="subtitle">{{ subtitle }}</slot></p>
                </div>
                <slot />
            </div>
        </main>
        <footer class="flex justify-center gap-6 px-4 py-7 text-[13px] text-muted">
            <Link href="/privacy">Privacy policy</Link><Link href="/terms">Terms &amp; conditions</Link>
        </footer>
    </div>
</template>

<style scoped>
.auth-page { background-image:radial-gradient(ellipse at top, color-mix(in srgb,var(--brand) 10%,transparent),transparent 72%) }
.auth :deep(input:not([type='checkbox'])) { height:48px; font-size:16px }
.auth :deep(label) { font-size:14px; color:var(--color-ink-soft) }
.auth :deep(button[type='submit']) { min-height:48px; font-size:15px; margin-top:6px }
.auth :deep(a:hover), footer a:hover { text-decoration:underline }
.auth :deep(form > .flex) { flex-wrap:wrap; gap:.5rem }
</style>
