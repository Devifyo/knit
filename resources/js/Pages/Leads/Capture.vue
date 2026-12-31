<script setup>
import { computed, nextTick, ref } from 'vue';
import { Head, useForm } from '@inertiajs/vue3';
import { ArrowRightIcon, CheckIcon, EnvelopeIcon, PhoneIcon, UserIcon } from '@heroicons/vue/24/outline';
import KnitLogo from '@/Components/marketing/KnitLogo.vue';

defineOptions({ layout: null });
const props = defineProps({ workspace: Object, submitted: Boolean });
const form = useForm({ name: '', email: '', phone: '', message: '' });
const confirmation = ref(null);
const fields = [
    { key: 'name', label: 'Full name', type: 'text', placeholder: 'Your name', icon: UserIcon, autocomplete: 'name' },
    { key: 'email', label: 'Email address', type: 'email', placeholder: 'you@company.com', icon: EnvelopeIcon, autocomplete: 'email' },
    { key: 'phone', label: 'Phone number', type: 'tel', placeholder: 'Your phone number', icon: PhoneIcon, autocomplete: 'tel', optional: true },
    { key: 'message', label: 'Message', placeholder: 'How can we help?', optional: true },
];
const accent = computed(() => props.workspace.brand_color || '#4f46e5');
const submit = () => {
    if (form.processing) return;
    form.post(`/f/${props.workspace.slug}`, {
        onSuccess: () => {
            form.reset();
            nextTick(() => confirmation.value?.focus());
        },
        onError: () => nextTick(() => document.querySelector('[aria-invalid="true"]')?.focus()),
    });
};
</script>

<template>
    <Head :title="`Contact ${workspace.name}`">
        <link rel="preload" as="image" href="/images/site/contact-plane.webp"/>
    </Head>
    <main class="capture" :style="{ '--accent': accent }">
        <div class="contact-card">
            <header class="intro">
                <div class="identity">
                    <img v-if="workspace.logo_path" :src="workspace.logo_path" alt="" class="size-10 rounded-xl object-contain"/>
                    <span v-else class="monogram" aria-hidden="true">{{ workspace.name[0] }}</span>
                    {{ workspace.name }}
                </div>
                <h1>Let’s talk<span class="period">.</span></h1>
                <p>Have a question or a project in mind? We’d love to hear from you.</p>
                <img src="/images/site/contact-plane.webp" width="1254" height="1254" class="plane" alt="" fetchpriority="high"/>
            </header>

            <section class="panel">
                <div v-if="submitted" ref="confirmation" tabindex="-1" role="status" class="text-center outline-none">
                    <div class="mx-auto mb-6 grid size-16 place-items-center rounded-full bg-emerald-500/15 text-emerald-600">
                        <CheckIcon class="size-8" stroke-width="2.2"/>
                    </div>
                    <h2>Thanks for reaching out!</h2>
                    <p class="mx-auto mt-3 max-w-xs text-base leading-relaxed text-muted">Your form was submitted to {{ workspace.name }}.</p>
                </div>
                <form v-else @submit.prevent="submit">
                    <h2>Send us a message</h2>
                    <div v-for="field in fields" :key="field.key" class="field">
                        <label :for="field.key">{{ field.label }} <span v-if="field.optional"> (optional)</span></label>
                        <div class="control">
                            <component v-if="field.icon" :is="field.icon" class="field-icon" aria-hidden="true"/>
                            <component :is="field.type ? 'input' : 'textarea'" :id="field.key" :value="form[field.key]" @input="form[field.key] = $event.target.value"
                                :name="field.key" :type="field.type" :autocomplete="field.autocomplete"
                                :placeholder="field.placeholder" :required="!field.optional"
                                :maxlength="field.key==='message' ? 2000 : field.key==='phone' ? 50 : 255"
                                :aria-invalid="!!form.errors[field.key]" :aria-describedby="form.errors[field.key] ? field.key+'-error' : undefined"/>
                        </div>
                        <p v-if="form.errors[field.key]" :id="field.key+'-error'" role="alert" class="mt-1.5 text-sm text-critical">{{ form.errors[field.key] }}</p>
                    </div>
                    <button type="submit" :disabled="form.processing">
                        {{ form.processing ? 'Sending…' : 'Send message' }} <ArrowRightIcon class="size-5"/>
                    </button>
                </form>
            </section>
        </div>
        <footer>Powered by <KnitLogo class="text-[17px] text-ink-soft"/></footer>
    </main>
</template>

<style scoped>
.capture {
    --action: color-mix(in srgb,var(--accent) 92%,#17163f);
    display:flex;
    min-height:100dvh;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    background:color-mix(in srgb,var(--accent) 3%,var(--color-canvas));
    padding:clamp(24px,5vh,68px) 32px 24px;
    overflow-wrap:anywhere;
}
.contact-card {
    display:grid;
    grid-template-columns: 46fr 54fr;
    width:min(100%,1060px);
    padding:12px;
    border-radius:32px;
    background:var(--color-surface);
    border:1px solid color-mix(in srgb,var(--accent) 9%,var(--color-surface));
    box-shadow:0 24px 65px -28px #161a5426,0 3px 10px #17162f05;
}
.intro {
    position:relative;
    isolation:isolate;
    overflow:hidden;
    background:linear-gradient(150deg,#f0efff,#dedfff 60%);
    color:#19193c;
    border-radius:22px;
    padding:clamp(30px,3.3vw,48px);
    padding-bottom: min(28vw,320px);
}
.plane {
    position:absolute;
    inset:auto 0 0;
    z-index:-1;
    width:100%;
    mask-image:linear-gradient(transparent,#17163f 30%);
}
.identity { display:flex; gap:12px; align-items:center; font-size:21px; font-weight:650; letter-spacing:-.045em }
.monogram { display:grid; place-items:center; width:40px; height:40px; flex:none; border-radius:12px; color:white; background:var(--action); font-weight:700; }
h1 { font-size:clamp(54px,5.7vw,80px); line-height:1.02; font-weight:600; letter-spacing:-.055em; margin-top:clamp(50px,5vw,76px) }
.period { color:var(--action) }
.intro p { font-size:17px; line-height:1.55; letter-spacing:-.015em; margin-top:18px; max-width:320px; color:#464866; text-wrap:balance }
.panel {display:grid; align-items:center; min-width:0; padding:clamp(32px,4.3vw,64px)}
h2 {font-size:clamp(26px,2.4vw,32px); letter-spacing:-.045em; line-height:1.2; font-weight:600}
form { min-width:0 }
form h2 {margin-bottom:28px}
.field + .field {margin-top:18px}
label {display:block; font-size:14px; font-weight:550; letter-spacing:-.01em; margin-bottom:7px}
label span {font-weight:400; color:var(--color-muted)}
.control {position:relative}
.field-icon {position:absolute; top:14px; left:15px; width:19px; height:19px; color:var(--color-muted); pointer-events:none}
input, textarea {
    display:block; width:100%; border:1px solid color-mix(in srgb,var(--color-hairline) 85%,#afb1c3);
    border-radius:11px; padding:12px 15px; font-size:15px; line-height:22px;
    background:var(--color-surface); transition:border-color .18s,box-shadow .18s;
}
input {padding-left:44px}
textarea {min-height:110px; resize:vertical}
input::placeholder,textarea::placeholder {color:var(--color-muted)}
input:focus,textarea:focus {outline:none; border-color:var(--accent); box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 14%,transparent)}
[aria-invalid=true] {border-color:var(--color-critical)}
button {
    display:flex; width:100%; align-items:center; justify-content:center; gap:10px;
    margin-top:24px; min-height:51px; border-radius:12px; color:white; background:var(--action); font-size:15px; font-weight:600;
    transition:filter .2s;
}
button:hover {filter:brightness(.94)}
button svg {transition:transform .2s}
button:hover svg {transform:translateX(3px)}
button:disabled {opacity:.65}
button:focus-visible {outline:3px solid var(--accent); outline-offset:3px}
footer {display:flex; align-items:center; gap:7px; color:var(--color-muted); margin-top:24px; font-size:13px}
@media(max-width:850px){
    .capture {padding:16px 12px 20px}
    .contact-card {max-width:565px; grid-template-columns:100%; border-radius:24px; padding:8px}
    .intro {padding:24px; border-radius:18px}
    .identity {font-size:18px; gap:9px; max-width:75%}
    .monogram {width:34px; height:34px; border-radius:10px}
    h1 {font-size:clamp(35px,9.5vw,52px); margin-top:26px}
    .intro p {display:none}
    .plane {width:min(58%,255px); left:auto; right:-2%; bottom:-22%; mask-image:linear-gradient(90deg,transparent 14%,#17163f 49%)}
    .panel {padding:26px 16px 20px}
    form h2 {margin-bottom:20px; font-size:23px}
    .field + .field {margin-top:14px}
    input,textarea {font-size:16px}
    textarea {min-height:96px}
}
</style>
