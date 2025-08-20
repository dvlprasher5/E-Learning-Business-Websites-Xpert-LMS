<script setup>
import { ref } from 'vue'
import { Play, X } from 'lucide-vue-next'

const showVideo = ref(false)
</script>

<template>
  <section class="relative h-[400px] md:h-[500px] flex items-center justify-center text-white overflow-hidden">
    <!-- Background Image -->
    <img
      v-if="!showVideo"
      src="/src/assets/carousel1.jpg"
      alt="Video thumbnail"
      class="absolute inset-0 w-full h-full object-cover z-0"
    />

    <!-- Overlay -->
    <div class="absolute inset-0  bg-opacity-60 z-10"></div>

    <!-- Play Button -->
    <div
      v-if="!showVideo"
      @click="showVideo = true"
      class="relative z-20 w-20 h-20 rounded-full bg-white/80 flex items-center justify-center cursor-pointer animate-pulse shadow-lg hover:scale-105 transition-transform"
    >
      <Play :size="32" class="text-yellow-400" />
    </div>

    <!-- Video Modal -->
    <div
      v-if="showVideo"
      class="fixed inset-0 z-50 bg-black bg-opacity-90 flex items-center justify-center px-4"
    >
      <div class="relative w-full max-w-4xl aspect-video">
        <video
          class="w-full h-full object-contain rounded-xl"
          autoplay
          loop
          muted
          controls
          src="/src/assets/screen-capture (20).webm"
        ></video>

        <!-- Close Button -->
        <button
          @click="showVideo = false"
          class="absolute top-2 right-2 bg-white text-black rounded-full p-2 hover:bg-gray-200"
        >
          <X :size="24" />
        </button>
      </div>
    </div>
  </section>
</template>
