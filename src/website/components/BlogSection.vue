<script setup>
import { defineProps } from 'vue';
import { Calendar, MessageCircle } from 'lucide-vue-next';

const props = defineProps({
  blogPosts: Array,
});
</script>

<template>
  <section class="py-16 px-4 md:px-8 lg:px-16 bg-white   ">
    <div class="text-center mb-12">
      <h2 class="text-3xl md:text-4xl font-bold mb-4">Our Blog</h2>
      <p class="text-text-light max-w-2xl mx-auto">
        If you are going to use a passage of Lorem Ipsum, you need to be sure there isn't anything embarrassing hidden in the middle of text.
      </p>
    </div>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
      <div v-for="(post, index) in blogPosts" :key="index"
        class="bg-white rounded-lg shadow-md overflow-hidden transform transition-all duration-300 hover:scale-[1.02] hover:shadow-lg">
        <img src="/src/assets/carousel3.jpg" :alt="post.title" class="w-full h-48 object-cover" />
        <div class="p-4">
          <h3 class="text-lg font-semibold mb-2">{{ post.title }}</h3>
          <p class="text-sm text-text-light mb-3">
            <Calendar :size="14" class="inline-block mr-1" /> {{ post.date }}
            <MessageCircle :size="14" class="inline-block ml-4 mr-1" /> {{ post.comments }} Comment
          </p>
          <a href="#" class="text-bright-yellow font-semibold text-sm hover:underline">Read More</a>
        </div>
      </div>
    </div>
  </section>
</template>
