<script setup>
import { computed } from 'vue';
import { EnvelopeIcon } from '@heroicons/vue/24/outline';

const props = defineProps({ email: Object });
// Only display text. Never load tracking pixels, styles, or scripts from an email.
const text = computed(() => {
    const body = (props.email.body || '').replace(/<br\s*\/?\s*>|<\/(p|div|li|h[1-6])>/gi, '\n');
    const template = document.createElement('template');
    template.innerHTML = body;
    template.content.querySelectorAll('script, style, title').forEach(el => el.remove());
    return template.content.textContent.trim();
});
</script>

<template>
    <section class="overflow-hidden rounded-2xl border border-hairline bg-surface">
        <h2 class="flex items-center gap-2 border-b border-hairline bg-canvas px-5 py-4 text-sm font-semibold"><EnvelopeIcon class="size-5 text-muted"/>Plain text preview</h2>
        <div class="space-y-4 p-5 wrap-anywhere sm:p-7">
            <p class="text-lg font-semibold tracking-tight">{{ email.subject || 'Your subject line' }}</p>
            <p class="text-[15px] leading-relaxed whitespace-pre-line text-ink-soft">{{ text || 'Your message will appear here.' }}</p>
            <div v-if="email.cta_url" class="pt-2 text-sm">
                <span class="font-semibold text-ink">{{ email.cta_label || 'Learn more' }}</span>
                <p class="mt-1 text-muted">{{ email.cta_url }}</p>
            </div>
        </div>
    </section>
</template>
