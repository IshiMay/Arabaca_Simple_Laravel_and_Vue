<template>
  <header class="w-full bg-purple-200 py-4 mb-8">
    <nav class="container mx-auto flex gap-4 justify-center">
      <Link href="/" class="px-6 py-2 rounded bg-purple-400 text-black font-bold hover:bg-purple-300 transition">Home</Link>
      <Link href="/products" class="px-6 py-2 rounded bg-purple-400 text-black font-bold hover:bg-purple-300 transition">Products</Link>
      <Link href="/about" class="px-6 py-2 rounded bg-purple-400 text-black font-bold hover:bg-purple-300 transition">About Us</Link>
      <Link href="/contact" class="px-6 py-2 rounded bg-purple-400 text-black font-bold hover:bg-purple-300 transition">Contact Us</Link>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
</script>
