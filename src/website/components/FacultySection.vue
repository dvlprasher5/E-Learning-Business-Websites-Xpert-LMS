<script setup>
import { defineProps } from 'vue';
import { ArrowRight } from 'lucide-vue-next';

const props = defineProps({
  facultyDepartments: Array,
});
</script>

<template>
  <section class="py-16 px-4 md:px-8 lg:px-16 bg-white   ">
    <div class="text-center mb-12">
      <h2 class="text-3xl md:text-4xl font-bold mb-4">Our Faculty</h2>
      <p class="text-text-light max-w-2xl mx-auto">
        If you are going to use a passage of you need to be sure there isn't anything embarrassing hidden in the middle of text
      </p>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-12">
      <div v-for="(faculty, index) in facultyDepartments" :key="index"
        :class="[faculty.color, 'p-6 rounded-lg text-white bg-pink-300 text-center shadow-xl transform transition-all duration-300 hover:scale-[1.02] hover:shadow-xl cursor-pointer']">
        <h3 class="text-xl font-semibold mb-2">{{ faculty.title }}</h3>
        <p class="text-sm">{{ faculty.description }}</p>
      </div>
    </div>
    <div class="text-center">
      <button class="bg-bright-yellow bg-pink-400 px-8 py-3  cursor-pointer font-semibold hover:bg-opacity-80 transition-all duration-300 flex items-center gap-2 mx-auto rounded-xl">
        View All Faculty <ArrowRight :size="18" />
      </button>
    </div>
  </section>
</template>
