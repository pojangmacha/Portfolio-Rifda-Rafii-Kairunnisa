<template>
    <section class="p-16">
        <header class="text-center">
            <h3 class="text-4xl font-bold text-primary dark:text-white">Experience</h3>
        </header>
        <ul class="mt-10 space-y-8">
            <li class="w-full rounded-xl shadow-lg border bg-gradient-to-t to-[#acac39]
            from-[#1f1elc99]" v-for="(item,index) in Experience" :key="index"
            >
            <article class="flex flex-col lg:flex-row items-center lg:items-start rounded-[12px] bg-primary
            mt-[3px] mx-[3px] p-6 md:p-8 lg:p-10 ">
            <figure class="w-full lg:w-1/4 flex justify-center lg:justify-start mb-4 lg:mb-0">
                <Icon icon="material-symbols-light:work" class="text-4xl md:text-6xl lg:text-7xl text-secondary"/>
            </figure>
            <section class="w-full lg:w-3/4 lg:pl-4 text-center lg:textleft">
                <header>
                    <h3 class="text-xl md:text-2xl font-semibold uppercase text-secondary"> {{ item.title }}</h3>
                </header>
                <p class="text-sm md:text-base text-white">{{ item.company }}</p>
                <p class="text-sm md:text-base text-white">{{ item.duration }}</p>
            </section>
            </article>
        </li>
        </ul>
    </section>
</template>
<script setup>
import { Icon } from '@iconify/vue';
import { ref } from 'vue';
const Experience=ref([
    {
        duration:'2020 - 2021',
        title:'Asisten Kasir',
        company:'Hotel Infinity Jakarta'
    },
    {
        duration:'2023',
        title:'Sales Admin',
        company:'PT. Sincerity Energy Indonesia'
    },
    {
        duration:'2024 - Present',
        title:'Administration and Supporting Invoicing',
        company:'PT. Altus Logistic Indonesia'
    },
])
</script>