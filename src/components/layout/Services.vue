<template>
  <section id="services" class="relative text-white mt-32">
    <SectionHeader title="My Services" />

    <div
      class="mt-20 py-8 xl:px-16 px-4 sm:py-16 grid grid-cols-1 gap-6 pt-10 sm:grid-cols-2 
             md:gap-10 md:pt-12 lg:grid-cols-3"
    >
      <article
        v-for="element in services"
        :key="element.id"
        class="relative flex flex-col items-center text-center bg-primary dark:bg-[#ffffff29] 
               rounded-3xl border border-secondary shadow-lg p-8 transition-transform 
               hover:scale-105 duration-300 ease-out"
        data-aos="fade-up"
        :data-aos-delay="element.id * 100"
      >
        <!-- Icon Container -->
        <div
          class="relative flex items-center justify-center w-[100px] h-[100px] bg-primary 
                 rounded-full border-2 border-secondary -mt-16 shadow-md"
        >
          <img
            :src="element.icon"
            alt="services"
            class="w-[45px] h-[45px]"
          />
        </div>

        <!-- Content -->
        <div class="mt-6">
          <h3
            class="text-secondary font-semibold text-lg uppercase mb-2 tracking-wide"
          >
            {{ element.name }}
          </h3>
          <p class="text-sm text-gray-200 leading-relaxed px-3">
            {{ element.description }}
          </p>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import SectionHeader from '@/components/UI/SectionHeader.vue';
import { ref } from 'vue';

const services = ref([
    {
        id:1,
        icon:'https://img.icons8.com/?size=100&id=46851&format=png&color=000000',
        name:'Business Strategy Development',
        description:'Crafting effective strategies to achieve sustainable growth',
    },
    {
        id:2,
        icon:'https://img.icons8.com/?size=100&id=UKRRxDvDbbdj&format=png&color=000000',
        name:'Market & Competitor Analysis',
        description:'Delivering actionable insights for better decision-making.',
    },
    {
        id:3,
        icon:'https://img.icons8.com/?size=100&id=COzM5bdMLExM&format=png&color=000000',
        name:'Operational Improvement',
        description:'Streamlining processes to boost efficiency and profitability.',
    },
    {
        id:4,
        icon:'https://img.icons8.com/?size=100&id=apsEwjRsibDJ&format=png&color=000000',
        name:'Financial & Performance Review',
        description:'Evaluating metrics to ensure long-term business health.',
    },
    {
        id:5,
        icon:'https://img.icons8.com/?size=100&id=OF7nFeWw8gwm&format=png&color=000000',
        name:'Brand & Marketing Strategy',
        description:'Enhancing market presence through data-driven branding.',
    },
]);
</script>
