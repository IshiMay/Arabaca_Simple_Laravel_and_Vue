<template>
  <SiteHeader />
  <div class="container mx-auto py-10 flex flex-col items-center justify-center min-h-[60vh]">
    <h1 class="text-5xl font-extrabold mb-8 text-purple-800 text-center drop-shadow">About Us</h1>
    <div class="w-full max-w-2xl bg-white rounded-lg shadow p-8 flex flex-col gap-6 items-center">
      <div class="text-center">
        <h2 class="text-xl font-semibold mb-2 text-purple-700">Quote</h2>
        <p class="italic text-gray-700">"Empowering readers, one book at a time."</p>
      </div>
      <div class="text-center">
        <h2 class="text-xl font-semibold mb-2 text-purple-700">Mission</h2>
        <p class="text-gray-700">To provide accessible, high-quality books that inspire learning and imagination for everyone.</p>
      </div>
      <div class="text-center">
        <h2 class="text-xl font-semibold mb-2 text-purple-700">Vision</h2>
        <p class="text-gray-700">To be the leading online destination for book lovers, fostering a global community of lifelong learners.</p>
      </div>
      <div class="text-center">
        <h2 class="text-xl font-semibold mb-2 text-purple-700">Goal</h2>
        <p class="text-gray-700">To continually expand our collection and reach, making books available to all corners of the world.</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// Add logic here if needed
import SiteHeader from '@/components/SiteHeader.vue';
</script>
