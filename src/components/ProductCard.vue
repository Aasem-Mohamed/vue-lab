<script setup>
import { onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

// ─── PROPS ──────────────────────────────────────────────────────────────────
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const router = useRouter()

// ─── NAVIGATION ─────────────────────────────────────────────────────────────
function goToProduct() {
  router.push({ name: 'product', params: { id: props.product.id } })
}

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log(`ProductCard mounted — ${props.product.name}`)
})

onUnmounted(() => {
  console.log(`ProductCard unmounted — ${props.product.name}`)
})
</script>

<template>
  <div
    class="bg-white rounded-xl border border-neutral-200 overflow-hidden transition-all duration-300 hover:shadow-md hover:border-neutral-300 hover:-translate-y-1 cursor-pointer group"
    @click="goToProduct"
  >
    <!-- Product Image -->
    <div class="relative overflow-hidden bg-neutral-100 h-[200px] flex items-center justify-center">
      <img
        :src="product.image"
        :alt="product.name"
        class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
      />
      <!-- Badge -->
      <span
        v-if="product.badge"
        class="absolute top-3 left-3 badge badge-neutral text-xs font-bold uppercase tracking-wider"
      >
        {{ product.badge }}
      </span>
    </div>

    <!-- Product Info -->
    <div class="p-4 flex flex-col gap-3">
      <h3 class="text-base font-semibold text-neutral-800 leading-snug">{{ product.name }}</h3>

      <!-- Price -->
      <div class="flex items-center gap-2">
        <span v-if="product.discount > 0" class="text-sm text-neutral-400 line-through">
          ${{ product.price.toFixed(2) }}
        </span>
        <span class="text-lg font-bold text-neutral-800">
          ${{ (product.price - (product.price * product.discount / 100)).toFixed(2) }}
        </span>
        <span v-if="product.discount > 0" class="text-xs font-semibold text-emerald-600 bg-emerald-50 px-2 py-0.5 rounded-full ml-auto">
          -{{ product.discount }}%
        </span>
      </div>

      <!-- View Product Button -->
      <button
        class="btn btn-neutral btn-sm w-full rounded-lg font-medium border-none mt-1 hover:bg-neutral-700 active:scale-95 transition-all"
        @click.stop="goToProduct"
      >
        View Product
      </button>
    </div>
  </div>
</template>
