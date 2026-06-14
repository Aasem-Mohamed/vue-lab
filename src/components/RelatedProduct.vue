<script setup>
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

// Calculate discounted price for related products
const getDiscountedPrice = (originalPrice, discount) => {
  return originalPrice - (originalPrice * discount / 100)
}
</script>

<template>
  <div class="bg-white rounded-lg border border-neutral-200 p-4 transition-all duration-300 hover:border-neutral-300 hover:shadow-[0_1px_3px_rgba(0,0,0,0.03)]">
    <img 
      :src="product.image" 
      :alt="product.name"
      class="w-full h-[180px] object-cover rounded-lg mb-4"
    />
    <h4 class="text-base font-semibold text-neutral-800 mb-3">{{ product.name }}</h4>
    
    <!-- Price for related products -->
    <div class="flex items-center gap-3">
      <!-- Original price with strikethrough - v-if for discount > 0 -->
      <span v-if="product.discount > 0" class="text-[0.95rem] text-neutral-400 line-through font-medium">
        ${{ product.price.toFixed(2) }}
      </span>
      <!-- Discounted price -->
      <span class="text-lg font-bold text-neutral-800">
        ${{ getDiscountedPrice(product.price, product.discount).toFixed(2) }}
      </span>
    </div>
  </div>
</template>
