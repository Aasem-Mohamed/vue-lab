<script setup>
import { computed, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import ProductDetails from '../components/ProductDetails.vue'
import ProductCard from '../components/ProductCard.vue'

// ─── PROPS & EMITS ──────────────────────────────────────────────────────────
const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['buy'])

// ─── ROUTE ──────────────────────────────────────────────────────────────────
const route = useRoute()

// ─── COMPUTED ───────────────────────────────────────────────────────────────
// Find the product matching the route :id param
const currentProduct = computed(() => {
  return props.products.find(p => p.id === Number(route.params.id))
})

// All other products as related products
const relatedProducts = computed(() => {
  if (!currentProduct.value) return []
  return props.products.filter(p => p.id !== currentProduct.value.id)
})

// ─── EVENT RELAY ────────────────────────────────────────────────────────────
function onBuy(productId) {
  // Relay buy event up to App.vue
  emit('buy', productId)
}

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log(`ProductView mounted for ID: ${route.params.id}`)
})

onUnmounted(() => {
  console.log('ProductView unmounted')
})
</script>

<template>
  <div>
    <!-- Product not found guard -->
    <div v-if="!currentProduct" class="text-center py-20">
      <p class="text-neutral-400 text-xl font-medium">Product not found.</p>
    </div>

    <template v-else>
      <!-- Main Product Details -->
      <ProductDetails
        :product="currentProduct"
        @buy="onBuy"
      />

      <!-- Related Products Section -->
      <div v-if="relatedProducts.length > 0">
        <h3 class="text-xl font-semibold text-neutral-800 pb-4 mb-6 border-b border-neutral-200">
          Related Products
        </h3>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <ProductCard
            v-for="product in relatedProducts"
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </template>
  </div>
</template>
