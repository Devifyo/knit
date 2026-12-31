<script setup>
defineProps({
    title: { type: String, default: null },
    subtitle: { type: String, default: null },
    flush: { type: Boolean, default: false }, // remove body padding (e.g. for tables)
});
</script>

<template>
    <div class="min-w-0 rounded-[var(--radius-card)] border border-hairline bg-surface shadow-e1">
        <div v-if="title || $slots.header || $slots.actions" class="flex flex-wrap items-center justify-between gap-3 border-b border-hairline px-4 py-4 sm:px-6 sm:py-5">
            <div class="min-w-0">
                <h3 v-if="title" class="text-base font-semibold tracking-tight text-ink">{{ title }}</h3>
                <p v-if="subtitle" class="mt-1 text-[13px] text-muted">{{ subtitle }}</p>
            </div>
            <slot name="header" />
            <slot name="actions" />
        </div>
        <div :class="flush ? '' : 'p-4 sm:p-6'">
            <slot />
        </div>
        <div v-if="$slots.footer" class="border-t border-hairline-soft px-5 py-3">
            <slot name="footer" />
        </div>
    </div>
</template>
