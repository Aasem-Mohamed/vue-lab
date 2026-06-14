<script setup>
import { ref } from 'vue'
import Header from './components/Header.vue'
import ProductDetails from './components/ProductDetails.vue'
import Footer from './components/Footer.vue'

// PRODUCT DATA 
const product = ref({
  id: 1,
  name: 'Cozy Sneakers',
  description: 'High-quality sneakers that go with everything you wear.',
  image: 'https://blob.sxv.pl/shops/media/f1000/2025/jordan/249591/wmns-air-jordan-4-retro-hv0823-200-692ecabc381b2.webp',
  badge: 'NEW',
  price: 120,
  discount: 20,
  tags: ['Fashion', 'Casual', 'Sport']
})

// RELATED PRODUCTS DATA
const relatedProducts = ref([
  {
    id: 2,
    name: 'Running Shoes',
    price: 90,
    discount: 10,
    image: 'https://sportsmallegypt.com/cdn/shop/files/777.png?v=1753117052'
  },
  {
    id: 3,
    name: 'Casual Boots',
    price: 150,
    discount: 0,
    image: 'https://oxfordriderwear.com/wp-content/uploads/2022/10/zz-bm23430140.png'
  },
  {
    id: 4,
    name: 'Flip Flops',
    price: 30,
    discount: 50,
    image: 'https://contents.mediadecathlon.com/p2829863/k$2df4cef4161889fdf98285feea456b32/men-s-flip-flops-to-100-black.jpg'
  }
])
</script>

<template>
  <!-- HEADER SECTION -->
  <Header />

  <!-- MAIN CONTENT -->
  <main class="max-w-[1200px] mx-auto my-12 px-8">
    <ProductDetails 
      :product="product" 
      :relatedProducts="relatedProducts" 
    />
  </main>

  <!-- FOOTER SECTION -->
  <Footer />
</template>
