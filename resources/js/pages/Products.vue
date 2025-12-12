<template>
  <SiteHeader />
  <div class="container mx-auto py-10 flex flex-col items-center justify-center min-h-[60vh]">
    <h1 class="text-5xl font-extrabold mb-8 text-purple-800 text-center drop-shadow">Products</h1>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 w-full">
      <div
        v-for="book in books"
        :key="book.title"
        class="border rounded-lg shadow-md p-4 flex flex-col items-center bg-white"
      >
        <img
          :src="book.image"
          :alt="book.title"
          class="w-32 h-40 object-cover mb-4 border border-gray-200 rounded"
        />
        <div class="w-full">
          <h2 class="text-xl font-semibold text-black">{{ book.title }}</h2>
          <p class="text-gray-600 mb-1">Version: <span class="font-medium">{{ book.version }}</span></p>
          <p class="text-gray-600 mb-1">Author: <span class="font-medium">{{ book.author }}</span></p>
          <p class="text-green-700 font-bold mt-2">${{ book.price }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import SiteHeader from '@/components/SiteHeader.vue';

const books = [
  {
    image: '/images/books/book1.jpg',
    title: 'The Art of Vue',
    version: '2nd Edition',
    author: 'Jane Doe',
    price: '29.99',
  },
  {
    image: '/images/books/book2.jpg',
    title: 'Laravel for Beginners',
    version: '1st Edition',
    author: 'John Smith',
    price: '24.99',
  },
  {
    image: '/images/books/book3.jpg',
    title: 'Mastering Inertia.js',
    version: '3rd Edition',
    author: 'Alex Lee',
    price: '34.99',
  },
];
</script>
