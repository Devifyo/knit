<script setup>
import { ref, computed } from 'vue';
import { Head, Link, useForm } from '@inertiajs/vue3';
import draggable from 'vuedraggable';
import { Button, Input, Modal } from '@/Components/ui';
import { PlusIcon, UserPlusIcon, CalendarDaysIcon, EnvelopeIcon, PencilSquareIcon, LinkIcon, ArrowTopRightOnSquareIcon, ClipboardDocumentListIcon, ArrowRightIcon, BoltIcon } from '@heroicons/vue/24/outline';
import TemplateGallery from '@/Components/marketing/TemplateGallery.vue';
import { useToastStore } from '@/Stores/toast';

defineProps({ forms: Array, workflows: Array });

const fieldTypes = [
    { value: 'text', label: 'Text' },
    { value: 'email', label: 'Email' },
    { value: 'tel', label: 'Phone' },
    { value: 'number', label: 'Number' },
    { value: 'date', label: 'Date' },
    { value: 'datetime', label: 'Date & time' },
];

// Stable keys so vuedraggable can track rows across reordering.
let fieldKey = 0;
const newField = (f = {}) => ({ label: '', type: 'text', required: false, ...f, _k: fieldKey++ });

const open = ref(false);
const editingId = ref(null);
const toast = useToastStore();
const identity = [{label:'Name', type:'text', required:true}, {label:'Email', type:'email', required:true}];
const contact = [...identity, {label:'Phone', type:'tel'}];
const templates = [
    {title:'Contact request', description:'Collect inquiries and contact details', icon:UserPlusIcon, fields:[...contact,{label:'Message',type:'text'}]},
    {title:'Book a demo', description:'Ask for a preferred meeting time', icon:CalendarDaysIcon, fields:[...identity,{label:'Company',type:'text'},{label:'Preferred time',type:'datetime',required:true}]},
    {title:'Newsletter signup', description:'Grow your email list', icon:EnvelopeIcon, fields:identity},
];
const form = useForm({ name: '', nurture_workflow_id: '', fields: [] });

const isEditing = computed(() => editingId.value !== null);

function openCreate(template) {
    editingId.value = null;
    form.reset();
    form.clearErrors();
    form.name = template?.title || '';
    form.fields = (template?.fields || contact).map(newField);
    open.value = true;
}

const openEdit = (f) => {
    editingId.value = f.id;
    form.clearErrors();
    form.name = f.name;
    form.nurture_workflow_id = f.nurture_workflow_id ?? '';
    form.fields = (f.schema || []).map((x) => newField({ label: x.label, type: x.type, required: !!x.required }));
    open.value = true;
};

const addField = () => form.fields.push(newField());
const removeField = (i) => form.fields.splice(i, 1);

const submit = () => {
    form.transform((data) => ({
        ...data,
        fields: data.fields
            .filter((f) => f.label.trim() !== '')
            .map((f) => ({ label: f.label, type: f.type, required: !!f.required })),
    }));
    const opts = { preserveScroll: true, onSuccess: () => { open.value = false; form.reset(); editingId.value = null; } };
    isEditing.value ? form.put(`/forms/${editingId.value}`, opts) : form.post('/forms', opts);
};

async function copy(url) {
    try {
        await navigator.clipboard.writeText(url);
        toast.success('Form link copied');
    } catch {
        toast.error('Open the form and copy the address from your browser.');
    }
}
const selStyle = 'h-9 w-full rounded-[var(--radius-control)] bg-surface px-3 text-sm text-ink ring-1 ring-inset ring-hairline focus:outline-none focus:ring-2 focus:ring-[var(--brand)]';
</script>

<template>
    <Head title="Forms" />
    <div class="space-y-8">
        <header class="flex flex-wrap items-center justify-between gap-4">
            <div>
                <h1 class="text-xl font-semibold text-ink">Lead capture forms</h1>
                <p class="mt-1 text-sm text-muted">Collect leads with a shareable form and choose how to follow up.</p>
            </div>
            <Button @click="openCreate()"><PlusIcon class="size-5"/>New form</Button>
        </header>

        <TemplateGallery forms :items="templates" :collapsed="forms.length>4" @choose="openCreate"/>

        <section class="overflow-hidden rounded-2xl border border-hairline bg-surface shadow-e1">
            <header class="flex items-center gap-3 border-b border-hairline px-5 py-4 sm:px-6">
                <h2 class="text-[17px] font-semibold tracking-tight">Your forms</h2>
                <span class="rounded-lg bg-sunken px-2 py-0.5 text-xs font-medium text-muted">{{ forms.length }}</span>
            </header>
            <div v-if="!forms.length" class="grid items-center gap-8 p-6 md:grid-cols-2 sm:p-9">
                <div>
                    <h3 class="text-xl font-semibold tracking-tight">How forms bring in leads</h3>
                    <p class="mt-2 max-w-sm text-sm leading-relaxed text-muted">Share your form link. Each submission creates a lead in Knit. Connect a workflow to send a welcome email or schedule a follow-up.</p>
                    <Link href="/leads" class="mt-5 inline-flex items-center gap-2 text-sm font-semibold text-[var(--brand)]">View leads <ArrowRightIcon class="size-4"/></Link>
                </div>
                <div class="flex items-center justify-center gap-2 rounded-2xl bg-canvas p-5 text-center text-[13px] font-medium sm:gap-4 sm:py-9">
                    <template v-for="([icon,label],i) in [[ClipboardDocumentListIcon,'Form'],[UserPlusIcon,'Lead'],[BoltIcon,'Workflow']]" :key="label">
                        <ArrowRightIcon v-if="i" class="mb-7 size-4 shrink-0 text-faint"/>
                        <span>
                            <span class="mx-auto mb-2 grid size-11 place-items-center rounded-xl border border-hairline bg-surface text-[var(--brand)] shadow-e1 sm:size-14">
                                <component :is="icon" class="size-6"/>
                            </span>
                            {{ label }}
                        </span>
                    </template>
                </div>
            </div>
            <article v-for="f in forms" :key="f.id" class="flex flex-wrap items-center gap-4 border-b border-hairline-soft p-5 last:border-0 sm:px-6">
                <span class="brand-wash grid size-11 place-items-center rounded-xl text-[var(--brand)]"><ClipboardDocumentListIcon class="size-6"/></span>
                <div class="min-w-0 flex-1 basis-44">
                    <a :href="f.url" target="_blank" rel="noopener" class="inline-flex items-center gap-2 font-semibold tracking-tight hover:underline">{{ f.name }}<ArrowTopRightOnSquareIcon class="size-4 shrink-0"/></a>
                    <p class="mt-1 text-[13px] text-muted">{{ f.fields }} fields · {{ f.nurture || 'No workflow' }}</p>
                </div>
                <div class="text-[13px] text-muted sm:mr-6"><strong class="mr-1 text-base text-ink">{{ f.submissions }}</strong> submissions</div>
                <div class="flex gap-2">
                    <Button variant="secondary" @click="openEdit(f)"><PencilSquareIcon class="size-4"/>Edit</Button>
                    <Button variant="secondary" @click="copy(f.url)"><LinkIcon class="size-4"/>Copy link</Button>
                </div>
            </article>
        </section>

        <Modal size="lg" :open="open" :title="isEditing ? 'Edit form' : 'New capture form'" @close="open = false">
            <form class="space-y-5" @submit.prevent="submit">
                <Input v-model="form.name" label="Form name" placeholder="e.g. Request a consultation" :error="form.errors.name" />

                <div>
                    <div class="mb-1.5 flex items-center justify-between">
                        <label class="block text-xs font-medium text-muted">Fields <span class="text-faint">— drag to reorder</span></label>
                        <button type="button" class="text-xs font-medium text-[var(--brand)] hover:underline" @click="addField">+ Add field</button>
                    </div>
                    <p v-if="form.errors.fields" class="mb-2 text-xs text-critical">{{ form.errors.fields }}</p>

                    <!-- Fully customizable fields (draggable to reorder) -->
                    <draggable v-if="form.fields.length" v-model="form.fields" item-key="_k" handle=".field-grip" ghost-class="opacity-40" class="space-y-2">
                        <template #item="{ element: f, index: i }">
                            <div class="flex flex-wrap items-center gap-2 max-sm:rounded-xl max-sm:border max-sm:border-hairline max-sm:p-2">
                                <button type="button" class="field-grip grid size-8 shrink-0 cursor-grab place-items-center rounded-[var(--radius-control)] text-faint hover:bg-sunken active:cursor-grabbing" title="Drag to reorder">
                                    <svg viewBox="0 0 24 24" fill="currentColor" class="size-4"><circle cx="9" cy="6" r="1.4" /><circle cx="9" cy="12" r="1.4" /><circle cx="9" cy="18" r="1.4" /><circle cx="15" cy="6" r="1.4" /><circle cx="15" cy="12" r="1.4" /><circle cx="15" cy="18" r="1.4" /></svg>
                                </button>
                                <input v-model="f.label" :aria-label="`Field ${i+1} label`" placeholder="Field label" :class="selStyle" class="min-w-0 flex-1 max-sm:basis-[70%]" />
                                <select v-model="f.type" :aria-label="`Field ${i+1} type`" :class="selStyle" class="!w-32 max-sm:mr-auto">
                                    <option v-for="t in fieldTypes" :key="t.value" :value="t.value">{{ t.label }}</option>
                                </select>
                                <label class="flex shrink-0 items-center gap-1.5 text-xs text-muted">
                                    <input v-model="f.required" type="checkbox" class="rounded border-hairline text-[var(--brand)] focus:ring-[var(--brand)]" /> Required
                                </label>
                                <button type="button" class="grid size-8 shrink-0 place-items-center rounded-[var(--radius-control)] text-faint hover:bg-sunken hover:text-critical" title="Remove field" @click="removeField(i)">
                                    <svg viewBox="0 0 24 24" fill="none" class="size-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12" /></svg>
                                </button>
                            </div>
                        </template>
                    </draggable>
                    <p v-else class="text-xs text-faint">No fields yet — add at least one. Tip: include an Email field so leads can be de-duplicated and scored.</p>
                </div>

                <div>
                    <label class="mb-1.5 block text-xs font-medium text-muted">Follow-up workflow (optional)</label>
                    <select v-model="form.nurture_workflow_id" :class="selStyle">
                        <option value="">No workflow</option>
                        <option v-for="w in workflows" :key="w.id" :value="w.id">{{ w.name }}</option>
                    </select>
                    <p class="mt-1.5 text-xs text-muted">
                        Select a workflow to run after each submission, or leave it blank to collect leads only.
                    </p>
                    <p v-if="form.errors.nurture_workflow_id" class="text-xs text-critical">{{ form.errors.nurture_workflow_id }}</p>
                    <p v-if="!workflows.length" class="mt-1 text-xs text-faint">
                        No automations yet — create one in
                        <Link href="/workflows" class="text-[var(--brand)] hover:underline">Automate → Workflows</Link>
                        and it’ll appear here.
                    </p>
                </div>
            </form>
            <template #footer>
                <Button variant="secondary" @click="open = false">Cancel</Button>
                <Button :loading="form.processing" @click="submit">{{ isEditing ? 'Save changes' : 'Create form' }}</Button>
            </template>
        </Modal>
    </div>
</template>
