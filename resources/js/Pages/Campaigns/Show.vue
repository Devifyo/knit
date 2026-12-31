<script setup>
import { ref } from 'vue';
import { Head, Link, router } from '@inertiajs/vue3';
import { ArrowLeftIcon, PaperAirplaneIcon } from '@heroicons/vue/24/outline';
import { Card, Tag, Button, Modal } from '@/Components/ui';
import EmailPreview from '@/Components/marketing/EmailPreview.vue';

const props = defineProps({ campaign: Object, stats: Object, variants: Array });
const confirming = ref(false);
const processing = ref(false);
function send() {
    if (processing.value || props.campaign.status !== 'draft') return;
    processing.value = true;
    router.post(`/campaigns/${props.campaign.id}/send`, {}, {
        preserveScroll:true,
        onSuccess: () => { confirming.value=false; },
        onFinish: () => { processing.value=false; },
    });
}
</script>

<template>
    <Head :title="campaign.name"/>
    <div class="mx-auto max-w-5xl space-y-6">
        <Link href="/campaigns" class="inline-flex items-center gap-2 text-sm text-muted hover:text-ink"><ArrowLeftIcon class="size-4"/>Email campaigns</Link>
        <header class="flex flex-wrap items-center justify-between gap-4">
            <div class="flex flex-wrap items-center gap-3">
                <h1 class="text-xl font-semibold text-ink">{{ campaign.name }}</h1>
                <Tag dot class="capitalize" :color="campaign.status==='sent' ? 'positive' : 'neutral'">{{ campaign.status }}</Tag>
            </div>
            <Button v-if="campaign.status==='draft'" @click="confirming=true"><PaperAirplaneIcon class="size-4"/>Send campaign</Button>
        </header>
        <div v-if="campaign.status!=='draft'" class="grid gap-4 sm:grid-cols-3">
            <Card v-for="[label,value,rate] in [['Emails sent',stats.sent],['Opens',stats.opens,stats.open_rate],['Clicks',stats.clicks,stats.click_rate]]" :key="label">
                <p class="text-sm text-muted">{{ label }}</p>
                <p class="mt-2 text-2xl font-semibold tabular-nums">{{ value }} <span v-if="rate!=null" class="text-sm font-medium text-muted">{{ rate }}%</span></p>
            </Card>
        </div>
        <div class="grid items-start gap-5 xl:grid-cols-[1fr_320px]">
            <EmailPreview :email="campaign"/>
            <Card title="Delivery details">
                <p class="text-xs font-medium text-muted">Audience</p>
                <p class="mt-1 text-sm font-semibold">All {{ campaign.audience }} with email addresses</p>
                <div class="mt-5 space-y-4 border-t border-hairline pt-5">
                    <div v-for="v in variants.length ? variants : [{subject: campaign.subject}]" :key="v.variant">
                        <p class="text-xs font-medium text-muted">Subject {{ v.variant }}</p>
                        <p class="mt-1 text-sm">{{ v.subject }}</p>
                        <p v-if="v.sent" class="mt-1 text-xs text-muted">{{ v.opens }} opens from {{ v.sent }} emails</p>
                    </div>
                </div>
            </Card>
        </div>
        <Modal :open="confirming" title="Send this campaign?" @close="confirming=false">
            <p class="text-sm leading-relaxed text-ink-soft">This will email <strong>{{ campaign.name }}</strong> to all {{ campaign.audience }} with an email address. You can’t undo this action.</p>
            <template #footer>
                <Button variant="secondary" @click="confirming=false">Cancel</Button>
                <Button :loading="processing" @click="send">Send now</Button>
            </template>
        </Modal>
    </div>
</template>
