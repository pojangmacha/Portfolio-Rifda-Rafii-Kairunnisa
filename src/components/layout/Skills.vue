<template>
  <section class="mt-24 px-4 sm:px-6 md:px-10" id="skills">
    <SectionHeader title="My Skills" />
    <div
      class="mt-10 space-y-6 w-full max-w-2xl mx-auto bg-[#1f2937]/40 p-6 sm:p-8 rounded-2xl shadow-lg"
    >
      <div v-for="skill in skills" :key="skill.title">
        <!-- Judul & Persentase -->
        <div
          class="flex justify-between mb-2 flex-wrap gap-1 text-sm sm:text-base"
        >
          <span class="text-white font-medium">{{ skill.title }}</span>
          <span class="text-white font-semibold">{{ skill.percentage }}%</span>
        </div>

        <!-- Progress Bar -->
        <div class="w-full bg-gray-700/70 rounded-full h-2 sm:h-3 overflow-hidden">
          <div
            class="h-full rounded-full transition-all duration-700 ease-out"
            :style="{
              width: skill.percentage + '%',
              backgroundColor: skill.color,
            }"
          ></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import SectionHeader from "@/components/UI/SectionHeader.vue";

const skills = [
  { title: "Microsoft Office", percentage: 90, color: "#FFE600" },
  { title: "Communication", percentage: 90, color: "#59c378" },
  { title: "Team Work", percentage: 100, color: "#dd584f" },
];
</script>

<style scoped>
section {
  color: white;
}
</style>
