<script setup>
import { usePage } from '@inertiajs/vue3';
import { computed } from 'vue';
import {
    BuildingOffice2Icon, UserGroupIcon, DocumentTextIcon, PaperAirplaneIcon, FolderOpenIcon,
    RectangleStackIcon, BookOpenIcon, CheckCircleIcon, InboxIcon, TicketIcon, BoltIcon, ChartBarIcon,
    BriefcaseIcon, ChatBubbleLeftRightIcon, IdentificationIcon, ClipboardDocumentListIcon,
} from '@heroicons/vue/24/outline';

defineProps({
    title: { type: String, default: 'Nothing here yet' },
    description: String,
});
const icons = {
    Accounts: BriefcaseIcon, Contacts: UserGroupIcon, Leads: IdentificationIcon,
    Companies: BuildingOffice2Icon, Quotes: DocumentTextIcon, Campaigns: PaperAirplaneIcon,
    Projects: FolderOpenIcon, Tasks: CheckCircleIcon, Inbox: InboxIcon, Tickets: TicketIcon,
    Kb: BookOpenIcon, Feed: ChatBubbleLeftRightIcon, Workflows: BoltIcon, Forms: ClipboardDocumentListIcon,
    Deals: BriefcaseIcon, Reports: ChartBarIcon, Notes: DocumentTextIcon, Members: UserGroupIcon,
};
const page = usePage();
const symbol = computed(() => icons[page.component.replace(/^Portal\//, '').split('/')[0]] || RectangleStackIcon);
</script>

<template>
    <div class="empty flex flex-col items-center justify-center rounded-2xl px-5 py-12 text-center sm:py-16">
        <div class="relative mb-6 grid h-20 w-28 place-items-center text-[var(--brand)]" aria-hidden="true">
            <span class="brand-wash absolute size-16 -translate-x-4 -rotate-12 rounded-[18px]"/>
            <span class="brand-wash absolute size-16 translate-x-4 rotate-12 rounded-[18px]"/>
            <span class="relative grid size-16 place-items-center rounded-[18px] border border-hairline bg-surface shadow-e2">
                <slot name="icon"><component :is="symbol" class="size-8" stroke-width="1.6"/></slot>
            </span>
        </div>
        <h3 class="text-xl font-semibold tracking-tight text-ink">{{ title }}</h3>
        <p v-if="description" class="mt-2 max-w-sm text-sm leading-relaxed text-balance text-muted">{{ description }}</p>
        <div v-if="$slots.action || $slots.default" class="mt-5 empty:hidden">
            <slot name="action"><slot /></slot>
        </div>
    </div>
</template>

<style scoped>
.empty {background:radial-gradient(ellipse at center, color-mix(in srgb, var(--brand) 5%, transparent), transparent 68%)}
</style>
