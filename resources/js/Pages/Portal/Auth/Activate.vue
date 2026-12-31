<script setup>
import AuthLayout from '@/Layouts/AuthLayout.vue';
import { onMounted } from 'vue';
import { Head, useForm } from '@inertiajs/vue3';
import { Button, Input } from '@/Components/ui';

defineOptions({ layout: null });

const props = defineProps({ token: String, email: String, name: String, workspace: Object });

onMounted(() => {
    if (props.workspace?.brand_color) document.documentElement.style.setProperty('--brand', props.workspace.brand_color);
});

const form = useForm({ password: '', password_confirmation: '' });
const submit = () => form.post(`/portal/activate/${props.token}`, { onError: () => form.reset('password', 'password_confirmation') });
</script>

<template>
    <Head title="Set your password" />
    <AuthLayout portal title="Set your password">
        <template #subtitle>{{ workspace?.name ? `Activate your ${workspace.name} portal account` : 'Activate your portal account' }}<span v-if="email"> for <span class="font-medium text-ink-soft">{{ email }}</span></span>.</template>
        <form class="mt-5 space-y-4" @submit.prevent="submit">
            <Input v-model="form.password" type="password" label="New password" :error="form.errors.password" placeholder="At least 8 characters" />
            <Input v-model="form.password_confirmation" type="password" label="Confirm password" placeholder="••••••••" />
            <Button type="submit" class="w-full" :loading="form.processing">Activate &amp; sign in</Button>
        </form>
    </AuthLayout>
</template>
