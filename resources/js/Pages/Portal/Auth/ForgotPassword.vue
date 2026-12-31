<script setup>
import AuthLayout from '@/Layouts/AuthLayout.vue';
import { computed } from 'vue';
import { Head, Link, useForm, usePage } from '@inertiajs/vue3';
import { Button, Input } from '@/Components/ui';

defineOptions({ layout: null });

const page = usePage();
const status = computed(() => page.props.flash?.success);

const form = useForm({ email: '' });
const submit = () => form.post('/portal/forgot-password');
</script>

<template>
    <Head title="Reset your password" />
    <AuthLayout portal title="Reset your password">
        <template #subtitle>Enter your email and we'll send you a link to set a new password.</template>
        <div v-if="status" class="mt-4 rounded-[var(--radius-control)] bg-positive/10 px-3 py-2.5 text-sm text-positive">{{ status }}</div>

        <form v-else class="mt-5 space-y-4" @submit.prevent="submit">
            <Input v-model="form.email" type="email" label="Email" :error="form.errors.email" placeholder="you@company.com" />
            <Button type="submit" class="w-full" :loading="form.processing">Email me a link</Button>
        </form>

        <p class="mt-4 text-center text-xs text-muted"><Link href="/portal/login" class="text-[var(--brand)] hover:underline">Back to sign in</Link></p>
    </AuthLayout>
</template>
