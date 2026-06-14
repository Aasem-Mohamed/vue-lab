<script setup>
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import Footer from './components/Footer.vue'

// ─── PRODUCT DATA (owned by App.vue) ───────────────────────────────────────
const products = ref([
  {
    id: 1,
    name: 'Cozy Sneakers',
    description: 'High-quality sneakers that go with everything you wear.',
    image: 'https://blob.sxv.pl/shops/media/f1000/2025/jordan/249591/wmns-air-jordan-4-retro-hv0823-200-692ecabc381b2.webp',
    badge: 'NEW',
    price: 120,
    discount: 20,
    stock: 10,
    tags: ['Fashion', 'Casual', 'Sport']
  },
  {
    id: 2,
    name: 'Running Shoes',
    description: 'Built for speed and comfort on any terrain.',
    image: 'https://sportsmallegypt.com/cdn/shop/files/777.png?v=1753117052',
    badge: '',
    price: 90,
    discount: 10,
    stock: 5,
    tags: ['Sport', 'Running']
  },
  {
    id: 3,
    name: 'Casual Boots',
    description: 'Rugged boots for everyday adventures.',
    image: 'https://oxfordriderwear.com/wp-content/uploads/2022/10/zz-bm23430140.png',
    badge: 'SALE',
    price: 150,
    discount: 0,
    stock: 8,
    tags: ['Casual', 'Winter']
  },
  {
    id: 4,
    name: 'Flip Flops',
    description: 'Light and breezy for sunny days.',
    image: 'https://contents.mediadecathlon.com/p2829863/k$2df4cef4161889fdf98285feea456b32/men-s-flip-flops-to-100-black.jpg',
    badge: '',
    price: 30,
    discount: 50,
    stock: 20,
    tags: ['Summer', 'Casual']
  }
])

// ─── STOCK UPDATE LOGIC (owned by App.vue) ─────────────────────────────────
function handleBuy(productId) {
  const product = products.value.find(p => p.id === productId)
  if (product && product.stock > 0) {
    product.stock--
  }
}
</script>

<template>
  <!-- NAVBAR -->
  <NavBar />

  <!-- MAIN CONTENT — RouterView receives products and @buy event -->
  <main class="max-w-[1200px] mx-auto my-12 px-8">
    <RouterView :products="products" @buy="handleBuy" />
  </main>

  <!-- FOOTER -->
  <Footer />
</template>
