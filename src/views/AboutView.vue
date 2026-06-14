<script setup>
import { onMounted, onUnmounted } from 'vue'

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log('AboutView mounted')
})

onUnmounted(() => {
  console.log('AboutView unmounted')
})
</script>

<template>
  <div class="max-w-2xl mx-auto py-10">
    <!-- Page Title -->
    <h1 class="text-4xl font-bold text-neutral-800 mb-2">About</h1>
    <div class="w-12 h-1 bg-neutral-800 rounded-full mb-10"></div>

    <!-- Info Card -->
    <div class="bg-white border border-neutral-200 rounded-2xl p-8 flex flex-col gap-6 shadow-sm">

      <!-- Our Story -->
      <div class="flex flex-col gap-2">
        <span class="text-xs font-semibold uppercase tracking-widest text-neutral-400">Our Story</span>
        <h2 class="text-xl font-bold text-neutral-800">Who We Are</h2>
        <p class="text-sm text-neutral-600 leading-relaxed">
          ShopHub started with a simple idea: to create a premium, seamless, and delightful online shopping experience for footwear enthusiasts. We curate high-quality sneakers, boots, and casual shoes from top designers to make sure you step out in style and comfort every day.
        </p>
      </div>

      <div class="border-t border-neutral-100"></div>

      <!-- Mission & Vision -->
      <div class="flex flex-col gap-2">
        <span class="text-xs font-semibold uppercase tracking-widest text-neutral-400">Our Mission</span>
        <h2 class="text-xl font-bold text-neutral-800">Quality & Comfort</h2>
        <p class="text-sm text-neutral-600 leading-relaxed">
          We believe that premium footwear shouldn't compromise on comfort or accessibility. Our team works directly with trusted manufacturers to deliver footwear that looks good, feels incredible, and is built to last.
        </p>
      </div>

      <div class="border-t border-neutral-100"></div>

      <!-- Why Shop With Us -->
      <div class="flex flex-col gap-2">
        <span class="text-xs font-semibold uppercase tracking-widest text-neutral-400">Why ShopHub?</span>
        <ul class="list-disc pl-5 text-sm text-neutral-600 space-y-2 leading-relaxed">
          <li><strong>Curated Selection:</strong> Hand-picked styles that match modern trends.</li>
          <li><strong>Eco-Friendly Packaging:</strong> Committed to reducing our carbon footprint.</li>
          <li><strong>Fast Shipping:</strong> Quick processing and reliable delivery right to your door.</li>
          <li><strong>Customer First:</strong> 30-day hassle-free returns and dedicated support.</li>
        </ul>
      </div>

    </div>
  </div>
</template>
