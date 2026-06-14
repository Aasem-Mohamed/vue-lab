<script setup>
import ProductDisplayed from './ProductDisplayed.vue'
import RelatedProducts from './RelatedProducts.vue'

const props = defineProps({
  product: {
    type: Object,
    required: true
  },
  relatedProducts: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div class="flex flex-col gap-8">
    <ProductDisplayed :product="product" />
    <RelatedProducts :relatedProducts="relatedProducts" />
  </div>
</template>
