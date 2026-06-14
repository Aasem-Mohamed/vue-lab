<script setup>
import RelatedProduct from './RelatedProduct.vue'

const props = defineProps({
  relatedProducts: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <section class="mb-12">
    <h3 class="text-[1.8rem] text-neutral-800 mb-8 pb-4 border-b border-neutral-200 font-semibold">Related Products</h3>
    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-6 md:gap-8">
      <!-- loop through related products -->
      <RelatedProduct 
        v-for="relatedProduct in relatedProducts" 
        :key="relatedProduct.id"
        :product="relatedProduct"
      />
    </div>
  </section>
</template>
