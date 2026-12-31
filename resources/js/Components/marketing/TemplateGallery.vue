<script setup>
import { ArrowUpRightIcon, ChevronDownIcon } from '@heroicons/vue/24/outline';
import { ref } from 'vue';

const props = defineProps({ items: Array, forms: Boolean, collapsed: Boolean });
defineEmits(['choose']);
const expanded = ref(!props.collapsed);
const palettes = [
    ['#e4e2ff', '#7365df', '#4839ae'],
    ['#cef1e8', '#26a78e', '#116954'],
    ['#ffe6c4', '#e89441', '#a85021'],
];
</script>

<template>
    <section>
        <button class="mb-4 flex w-full items-center gap-2 text-left text-[17px] font-semibold tracking-tight" :aria-expanded="expanded" @click="expanded=!expanded">
            Start from a template
            <ChevronDownIcon class="size-4 text-muted transition-transform" :class="{'rotate-180':expanded}"/>
        </button>
        <div v-show="expanded" class="grid gap-4 md:grid-cols-3">
            <button v-for="(item,i) in items" :key="item.title" type="button" @click="$emit('choose',item)"
                class="group flex min-w-0 items-center overflow-hidden rounded-2xl border border-hairline bg-surface text-left shadow-e1 transition hover:-translate-y-1 hover:shadow-e2 md:block"
                :style="{'--paper':palettes[i][0],'--tint':palettes[i][1],'--ink':palettes[i][2]}">
                <span class="art relative flex w-24 shrink-0 self-stretch items-end justify-center overflow-hidden md:h-[126px] md:w-full">
                    <svg viewBox="0 0 260 135" class="w-[148px] max-w-none shrink-0 origin-bottom transition-transform duration-300 group-hover:scale-105 md:w-[255px]" aria-hidden="true">
                        <path d="M24 65h12m-6-6v12M210 35h16m-8-8v16M206 102h8m-4-4v8" stroke="var(--ink)" stroke-width="2" stroke-linecap="round" opacity=".6"/>
                        <g transform="rotate(-10 125 88)">
                            <rect x="56" y="31" width="135" height="127" rx="10" fill="var(--tint)" opacity=".36"/>
                            <rect x="64" y="24" width="135" height="127" rx="10" fill="var(--ink)" opacity=".15"/>
                        </g>
                        <g transform="rotate(5 130 90)">
                            <rect x="63" y="19" width="140" height="144" rx="10" fill="var(--ink)" opacity=".18"/>
                            <rect x="60" y="16" width="140" height="144" rx="10" fill="#fff"/>
                            <rect x="74" y="31" width="52" height="6" rx="3" fill="var(--ink)"/>
                            <rect x="74" y="43" width="80" height="3" rx="1.5" fill="var(--paper)"/>
                            <g v-if="forms">
                                <g v-for="j in 3" :key="j" :transform="`translate(74 ${32+j*22})`">
                                    <rect width="111" height="15" rx="4" fill="var(--paper)" opacity=".7"/>
                                    <rect x="6" y="6" width="42" height="3" rx="1.5" fill="var(--ink)" opacity=".37"/>
                                </g>
                                <rect x="74" y="121" width="56" height="14" rx="4" fill="var(--tint)"/>
                            </g>
                            <g v-else>
                                <rect x="74" y="55" width="112" height="46" rx="5" fill="var(--paper)"/>
                                <circle cx="153" cy="70" r="9" fill="var(--tint)"/>
                                <path d="M74 92q20-33 51-7t61-7v18q0 5-5 5H79q-5 0-5-5Z" fill="var(--tint)" opacity=".55"/>
                                <path d="M74 94q36 7 63-9t49 5v6q0 5-5 5H79q-5 0-5-5Z" fill="var(--ink)"/>
                                <path d="M76 111h95m-95 8h79m-79 8h58" stroke="var(--tint)" opacity=".45" stroke-width="3" stroke-linecap="round"/>
                            </g>
                        </g>
                        <g transform="rotate(-10 72 87)">
                            <rect x="45" y="65" width="53" height="53" rx="15" fill="var(--ink)" opacity=".18"/>
                            <rect x="45" y="60" width="53" height="53" rx="15" fill="var(--tint)"/>
                            <svg x="56" y="71" width="31" height="31" class="text-white"><component :is="item.icon"/></svg>
                        </g>
                    </svg>
                </span>
                <span class="flex flex-1 items-center justify-between gap-3 p-4 sm:px-5">
                    <span>
                        <span class="block text-[15px] font-semibold tracking-tight">{{ item.title }}</span>
                        <span class="mt-1 block text-[13px] leading-5 text-muted">{{ item.description }}</span>
                    </span>
                    <ArrowUpRightIcon class="size-4 shrink-0 text-muted group-hover:text-ink"/>
                </span>
            </button>
        </div>
    </section>
</template>

<style scoped>
.art {
    background-color:var(--paper);
    background-image:radial-gradient(color-mix(in srgb,var(--ink) 18%,transparent) .8px,transparent 1px);
    background-size:13px 13px;
}
.dark .art {background-color:color-mix(in srgb,var(--tint) 25%,#151b22);background-image:radial-gradient(#ffffff24 .8px,transparent 1px)}
</style>
