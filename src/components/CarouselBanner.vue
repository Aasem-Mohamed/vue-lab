<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// ─── PROPS ──────────────────────────────────────────────────────────────────
const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

// ─── ACTIVE SLIDE STATE ──────────────────────────────────────────────────────
const activeSlide = ref(0)

function setSlide(index) {
  activeSlide.value = index
}

function prevSlide() {
  if (props.products.length === 0) return
  activeSlide.value = (activeSlide.value === 0) ? props.products.length - 1 : activeSlide.value - 1
}

function nextSlide() {
  if (props.products.length === 0) return
  activeSlide.value = (activeSlide.value === props.products.length - 1) ? 0 : activeSlide.value + 1
}

// ─── LIFECYCLE HOOKS ────────────────────────────────────────────────────────
onMounted(() => {
  console.log('CarouselBanner mounted')
})

onUnmounted(() => {
  console.log('CarouselBanner unmounted')
})
</script>

<template>
  <div class="w-full overflow-hidden rounded-2xl mb-10 shadow-sm border border-neutral-200">
    <div class="relative w-full h-[400px]">
      <!-- Slide for each product -->
      <div
        v-for="(product, index) in products"
        :key="product.id"
        v-show="index === activeSlide"
        class="absolute inset-0 w-full h-full transition-opacity duration-500 ease-in-out"
      >
        <img
          :src="product.image"
          :alt="product.name"
          class="w-full h-full object-cover"
        />
        <!-- Slide overlay label -->
        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/60 to-transparent px-8 py-6">
          <span v-if="product.badge" class="badge badge-neutral text-xs font-bold uppercase tracking-wider mb-2">
            {{ product.badge }}
          </span>
          <h2 class="text-white text-2xl font-bold">{{ product.name }}</h2>
          <p class="text-neutral-200 text-sm mt-1">${{ (product.price - (product.price * product.discount / 100)).toFixed(2) }}</p>
        </div>
      </div>

      <!-- Navigation arrows -->
      <div class="absolute left-4 right-4 top-1/2 -translate-y-1/2 flex justify-between z-10">
        <button
          @click="prevSlide"
          class="btn btn-circle btn-sm bg-white/80 border-none shadow text-neutral-800 hover:bg-white active:scale-95 transition-all"
        >
          ❮
        </button>
        <button
          @click="nextSlide"
          class="btn btn-circle btn-sm bg-white/80 border-none shadow text-neutral-800 hover:bg-white active:scale-95 transition-all"
        >
          ❯
        </button>
      </div>
    </div>

    <!-- Dot indicators -->
    <div class="flex justify-center gap-2 py-3 bg-white border-t border-neutral-100">
      <button
        v-for="(product, index) in products"
        :key="product.id"
        @click="setSlide(index)"
        :class="[
          'w-2 h-2 rounded-full transition-all duration-300',
          index === activeSlide ? 'bg-neutral-800 w-4' : 'bg-neutral-300 hover:bg-neutral-400'
        ]"
      ></button>
    </div>
  </div>
</template>
