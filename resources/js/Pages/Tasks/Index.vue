<script setup>
import { ref, computed } from 'vue';
import { Head, router, useForm } from '@inertiajs/vue3';
import { CheckIcon, PlusIcon, CalendarDaysIcon } from '@heroicons/vue/24/outline';
import { Button, Card, Input, EmptyState, Avatar } from '@/Components/ui';

const props = defineProps({ tasks: Array });
const filter = ref('All');
const completed = computed(() => props.tasks.filter(t => t.done).length);
const progress = computed(() => props.tasks.length ? Math.round(completed.value / props.tasks.length * 100) : 0);
const visible = computed(() => props.tasks.filter(t => filter.value === 'All' || Boolean(t.done) === (filter.value === 'Done')));
const form = useForm({ title: '' });
const add = () => form.post('/tasks', {
    preserveScroll: true,
    onSuccess: () => { form.reset(); filter.value = 'All'; },
});
const toggle = id => router.patch(`/tasks/${id}/toggle`, {}, { preserveScroll: true });
</script>

<template>
    <Head title="Tasks" />
    <div class="mx-auto max-w-5xl space-y-6">
        <div>
            <h1 class="text-xl font-semibold text-ink">Tasks</h1>
            <p class="mt-1 text-sm text-muted">Reminders and follow-ups from your workflows</p>
        </div>
        <Card>
            <form class="flex items-start gap-2" @submit.prevent="add">
                <div class="min-w-0 flex-1"><Input v-model="form.title" aria-label="Task title" placeholder="What needs to get done?" :error="form.errors.title"/></div>
                <Button type="submit" :loading="form.processing" :disabled="!form.title.trim()"><PlusIcon class="size-4"/>Add</Button>
            </form>
        </Card>
        <div class="grid items-start gap-5" :class="{'lg:grid-cols-[1fr_225px]': tasks.length}">
            <Card flush>
                <div v-if="tasks.length" class="flex gap-1 border-b border-hairline p-3">
                    <button v-for="tab in ['All','Open','Done']" :key="tab" :aria-pressed="filter===tab" class="rounded-lg px-4 py-2 text-sm font-medium text-muted aria-pressed:brand-wash aria-pressed:text-ink" @click="filter=tab">{{ tab }}</button>
                </div>
                <ul v-if="visible.length" class="divide-y divide-hairline-soft">
                    <li v-for="t in visible" :key="t.id" class="flex items-center gap-3 px-4 py-4 sm:px-6">
                        <button role="checkbox" :aria-checked="!!t.done" :aria-label="t.title" class="grid size-6 shrink-0 place-items-center rounded-full border border-hairline hover:border-brand aria-checked:border-brand aria-checked:bg-brand aria-checked:text-white" @click="toggle(t.id)">
                            <CheckIcon v-if="t.done" class="size-4" stroke-width="2.5"/>
                        </button>
                        <div class="min-w-0 flex-1">
                            <p class="text-[15px]" :class="t.done ? 'text-muted line-through' : 'text-ink'">{{ t.title }}</p>
                            <span v-if="t.due_at" class="mt-1 flex items-center gap-1 text-xs text-muted"><CalendarDaysIcon class="size-4"/>{{ t.due_at }}</span>
                        </div>
                        <Avatar v-if="t.assignee" :name="t.assignee" :title="t.assignee"/>
                    </li>
                </ul>
                <EmptyState v-else-if="tasks.length" :title="filter === 'Done' ? 'No completed tasks' : 'All caught up'" description="Select All to see your full task list."/>
                <EmptyState v-else title="Your task list is ready" description="Add a reminder above or create a follow-up from a workflow."/>
            </Card>
            <Card v-if="tasks.length" title="Task progress">
                <p class="text-3xl font-semibold tracking-tight tabular-nums">{{ progress }}%</p>
                <div class="my-3 h-2 overflow-hidden rounded-full bg-sunken"><div class="h-full rounded-full bg-brand" :style="{width:progress+'%'}"/></div>
                <p class="text-sm text-muted">{{ completed }} of {{ tasks.length }} complete</p>
            </Card>
        </div>
    </div>
</template>
