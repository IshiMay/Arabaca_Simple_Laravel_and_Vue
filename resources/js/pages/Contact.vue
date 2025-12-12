<template>
  <SiteHeader />
  <div class="container mx-auto py-10 flex flex-col items-center justify-center min-h-[60vh]">
    <h1 class="text-5xl font-extrabold mb-8 text-purple-800 text-center drop-shadow">Contact Us</h1>
    <form class="w-full max-w-md bg-white rounded-lg shadow p-8 flex flex-col gap-6">
      <div>
        <label for="name" class="block text-gray-700 font-semibold mb-1">Name:</label>
        <input type="text" id="name" name="name" class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-purple-300" />
      </div>
      <div>
        <label for="email" class="block text-gray-700 font-semibold mb-1">Email:</label>
        <input type="email" id="email" name="email" class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-purple-300" />
      </div>
      <div>
        <label for="concern" class="block text-gray-700 font-semibold mb-1">Concern:</label>
        <textarea id="concern" name="concern" rows="4" class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-purple-300"></textarea>
      </div>
      <button type="submit" class="bg-purple-600 text-white font-semibold py-2 rounded hover:bg-purple-700 transition">Submit</button>
    </form>
  </div>
</template>

<script setup lang="ts">
import SiteHeader from '@/components/SiteHeader.vue';
</script>
