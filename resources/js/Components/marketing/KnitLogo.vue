<script setup>
import { usePage } from '@inertiajs/vue3';
defineProps({ markOnly: Boolean });
const name = usePage().props.appName || 'Knit';
</script>

<template>
    <span class="inline-flex items-center gap-[.28em] font-semibold leading-none tracking-[-.055em]">
        <svg viewBox="0 0 36 36" class="size-[1.13em]" aria-hidden="true" stroke="currentColor" stroke-width="5.6" stroke-linecap="round" fill="none">
            <path d="M4 16 16 4M4 26 26 4M10 32 32 10M20 32 32 20"/>
            <path d="m6 14 16 16M14 6l16 16"/>
        </svg><template v-if="!markOnly">{{ name }}</template>
    </span>
</template>
