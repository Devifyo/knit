<script setup>
import { ListBulletIcon, Squares2X2Icon } from '@heroicons/vue/24/outline';
const grid = defineModel({ type: Boolean });
defineProps({ gridLabel: { type: String, default: 'Grid' } });
</script>

<template>
    <div class="inline-flex rounded-xl border border-hairline bg-sunken p-1" role="group" aria-label="View">
        <button v-for="(label, i) in ['List',gridLabel]" :key="label" :aria-pressed="grid === !!i" :aria-label="label" @click="grid = !!i"
            class="flex items-center gap-2 rounded-lg px-3 py-1.5 text-sm font-medium text-muted aria-pressed:bg-surface aria-pressed:text-ink aria-pressed:shadow-sm">
            <component :is="i ? Squares2X2Icon : ListBulletIcon" class="size-4"/><span class="hidden sm:inline">{{ label }}</span>
        </button>
    </div>
</template>
