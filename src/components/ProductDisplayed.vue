<script setup>
import { computed } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

// COMPUTED PROPERTY - Discounted Price
const discountedPrice = computed(() => {
  return props.product.price - (props.product.price * props.product.discount / 100)
})
</script>

<template>
  <section class="mb-16">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-start bg-white p-8 rounded-lg border border-neutral-200">
      <!-- Product Image -->
      <div class="flex justify-center items-center bg-neutral-100 rounded-xl p-8">
        <img 
          :src="product.image" 
          :alt="product.name"
          class="max-w-full h-auto rounded-lg transition-transform duration-300 hover:scale-105"
        />
      </div>

      <!-- Product Information -->
      <div class="flex flex-col gap-6">
        <!-- Badge -->
        <div v-if="product.badge" class="badge badge-neutral uppercase font-semibold text-xs py-2 px-3 tracking-wider rounded-md w-fit">
          {{ product.badge }}
        </div>

        <!-- Product Name -->
        <h2 class="text-2xl md:text-3xl font-semibold text-neutral-800 leading-tight">{{ product.name }}</h2>

        <!-- Product Description -->
        <p class="text-[1rem] text-neutral-600 leading-relaxed border border-neutral-200 p-4 rounded-lg bg-neutral-50">
          {{ product.description }}
        </p>

        <!-- Product Price Section -->
        <div class="flex items-center gap-4">
          <!-- Original Price -->
          <span v-if="product.discount > 0" class="text-lg md:text-xl text-neutral-400 line-through font-medium">
            ${{ product.price.toFixed(2) }}
          </span>
          <!-- Discounted Price -->
          <span class="text-2xl md:text-[1.8rem] font-bold text-neutral-800">
            ${{ discountedPrice.toFixed(2) }}
          </span>
        </div>

        <!-- Add to Cart Button -->
        <button class="btn btn-neutral w-full py-4 h-auto rounded-lg text-white font-semibold transition-all border-none shadow-none hover:bg-neutral-800 active:scale-95">
           Add to Cart
        </button>

        <!-- Tags Section -->
        <div class="flex flex-wrap gap-3">
          <span 
            v-for="tag in product.tags" 
            :key="tag"
            class="px-4 py-2 bg-neutral-100 text-neutral-800 rounded-full text-sm font-medium border border-neutral-200/60"
          >
            {{ tag }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
