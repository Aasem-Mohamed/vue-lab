<script setup>
import { onMounted, onUnmounted } from 'vue'
import CarouselBanner from '../components/CarouselBanner.vue'
import ProductCard from '../components/ProductCard.vue'

// ─── PROPS ──────────────────────────────────────────────────────────────────
const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log(`HomeView mounted — ${props.products.length} products loaded`)
})

onUnmounted(() => {
  console.log('HomeView unmounted')
})
</script>

<template>
  <div>
    <!-- Carousel Banner -->
    <CarouselBanner :products="products" />

    <!-- Section Title -->
    <div class="flex items-center justify-between mb-6">
      <h2 class="text-2xl font-semibold text-neutral-800">All Products</h2>
      <span class="text-sm text-neutral-500">{{ products.length }} items</span>
    </div>

    <!-- Products Grid -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :product="product"
      />
    </div>
  </div>
</template>
