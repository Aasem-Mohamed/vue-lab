<script setup>
import { onMounted, onUnmounted } from 'vue'
import { RouterLink } from 'vue-router'

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log('NavBar mounted')
})

onUnmounted(() => {
  console.log('NavBar unmounted')
})
</script>

<template>
  <header class="sticky top-0 z-50 bg-white border-b border-neutral-200/80 shadow-[0_1px_3px_rgba(0,0,0,0.05)]">
    <div class="max-w-[1200px] mx-auto px-8 h-16 flex items-center justify-between">
      <!-- Logo -->
      <RouterLink to="/" class="text-[1.5rem] font-semibold tracking-tight text-neutral-800 no-underline hover:text-neutral-600 transition-colors">
        🛍️ ShopHub
      </RouterLink>

      <!-- Navigation Links -->
      <nav class="flex items-center gap-2">
        <RouterLink
          to="/"
          class="px-4 py-2 rounded-lg text-sm font-medium text-neutral-600 hover:bg-neutral-100 hover:text-neutral-900 transition-all no-underline"
          active-class="bg-neutral-100 text-neutral-900 font-semibold"
        >
          Home
        </RouterLink>
        <RouterLink
          to="/about"
          class="px-4 py-2 rounded-lg text-sm font-medium text-neutral-600 hover:bg-neutral-100 hover:text-neutral-900 transition-all no-underline"
          active-class="bg-neutral-100 text-neutral-900 font-semibold"
        >
          About
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
