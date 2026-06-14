<script setup>
import { computed, onMounted, onUnmounted } from 'vue'

// ─── PROPS & EMITS ──────────────────────────────────────────────────────────
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['buy'])

// ─── COMPUTED ───────────────────────────────────────────────────────────────
const discountedPrice = computed(() => {
  return props.product.price - (props.product.price * props.product.discount / 100)
})

// ─── BUY HANDLER ────────────────────────────────────────────────────────────
function onBuy() {
  emit('buy', props.product.id)
}

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log('ProductDetails mounted')
})

onUnmounted(() => {
  console.log('ProductDetails unmounted')
})
</script>

<template>
  <section class="mb-10">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-start bg-white p-8 rounded-xl border border-neutral-200">

      <!-- Product Image -->
      <div class="flex justify-center items-center bg-neutral-100 rounded-xl p-8 min-h-[320px]">
        <img
          :src="product.image"
          :alt="product.name"
          class="max-w-full h-auto rounded-lg transition-transform duration-300 hover:scale-105"
        />
      </div>

      <!-- Product Information -->
      <div class="flex flex-col gap-5">

        <!-- Badge -->
        <div v-if="product.badge" class="badge badge-neutral uppercase font-semibold text-xs py-2 px-3 tracking-wider rounded-md w-fit">
          {{ product.badge }}
        </div>

        <!-- Product Name -->
        <h2 class="text-2xl md:text-3xl font-semibold text-neutral-800 leading-tight">
          {{ product.name }}
        </h2>

        <!-- Product Description -->
        <p class="text-sm text-neutral-600 leading-relaxed border border-neutral-200 p-4 rounded-lg bg-neutral-50">
          {{ product.description }}
        </p>

        <!-- Price Section -->
        <div class="flex items-center gap-4">
          <span v-if="product.discount > 0" class="text-lg text-neutral-400 line-through font-medium">
            ${{ product.price.toFixed(2) }}
          </span>
          <span class="text-3xl font-bold text-neutral-800">
            ${{ discountedPrice.toFixed(2) }}
          </span>
          <span v-if="product.discount > 0" class="text-sm font-semibold text-emerald-600 bg-emerald-50 px-3 py-1 rounded-full">
            -{{ product.discount }}% OFF
          </span>
        </div>

        <!-- Stock Indicator -->
        <div class="flex items-center gap-2">
          <div
            :class="[
              'w-2 h-2 rounded-full',
              product.stock > 5 ? 'bg-emerald-500' :
              product.stock > 0 ? 'bg-amber-400' : 'bg-red-500'
            ]"
          ></div>
          <span
            :class="[
              'text-sm font-medium',
              product.stock > 5 ? 'text-emerald-600' :
              product.stock > 0 ? 'text-amber-500' : 'text-red-500'
            ]"
          >
            <template v-if="product.stock > 0">{{ product.stock }} in stock</template>
            <template v-else>Out of Stock</template>
          </span>
        </div>

        <!-- Buy Now Button -->
        <button
          :disabled="product.stock === 0"
          :class="[
            'btn w-full py-4 h-auto rounded-lg font-semibold transition-all border-none',
            product.stock === 0
              ? 'btn-disabled bg-neutral-200 text-neutral-400 cursor-not-allowed'
              : 'btn-neutral text-white hover:bg-neutral-700 active:scale-95'
          ]"
          @click="onBuy"
        >
          <template v-if="product.stock === 0">Out of Stock</template>
          <template v-else>🛒 Buy Now</template>
        </button>

        <!-- Tags -->
        <div class="flex flex-wrap gap-2">
          <span
            v-for="tag in product.tags"
            :key="tag"
            class="px-3 py-1 bg-neutral-100 text-neutral-700 rounded-full text-xs font-medium border border-neutral-200"
          >
            {{ tag }}
          </span>
        </div>

      </div>
    </div>
  </section>
</template>
