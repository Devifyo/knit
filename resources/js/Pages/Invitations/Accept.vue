<script setup>
import AuthLayout from '@/Layouts/AuthLayout.vue';
import { Head, useForm } from '@inertiajs/vue3';
import { Button, Input } from '@/Components/ui';

defineOptions({ layout: null });
const props = defineProps({ token: String, email: String, role: String, workspace: String });

const form = useForm({ name: '', password: '', password_confirmation: '' });
const submit = () => form.post(`/invite/${props.token}`);
</script>

<template>
    <Head title="Join workspace" />
    <AuthLayout :title="`Join ${workspace}`">
        <template #subtitle>You've been invited as <strong>{{ role }}</strong> · {{ email }}</template>
        <form class="space-y-4" @submit.prevent="submit">
            <Input v-model="form.name" label="Your name" :error="form.errors.name" />
            <Input v-model="form.password" type="password" label="Password" :error="form.errors.password" />
            <Input v-model="form.password_confirmation" type="password" label="Confirm password" />
            <Button type="submit" class="w-full" :loading="form.processing">Join workspace</Button>
        </form>
    </AuthLayout>
</template>
