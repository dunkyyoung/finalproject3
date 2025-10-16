<template>
  <div class="container">
    <h1 class="title">Product List</h1>
    <div class="grid">
      <div v-for="product in products" :key="product.id" class="card">
        <img :src="product.thumbnail" alt="Product" class="thumb"/>
        <h3>{{ product.title }}</h3>
        <p>\${{ product.price }}</p>
      </div>
    </div>
    <div ref="bottom" class="bottom-sentinel"></div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const products = ref([])
const limit = 12
const skip = ref(0)
const bottom = ref(null)
const isLoading = ref(false)
const total = 190

const fetchProducts = async () => {
  if (isLoading.value || skip.value >= total) return
  isLoading.value = true
  const res = await fetch(`https://dummyjson.com/products?limit=${limit}&skip=${skip.value}`)
  const data = await res.json()
  const ids = new Set(products.value.map(p => p.id))
  products.value.push(...data.products.filter(p => !ids.has(p.id)))
  skip.value += limit
  isLoading.value = false
}

onMounted(() => {
  fetchProducts()
  const observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) fetchProducts()
  })
  if (bottom.value) observer.observe(bottom.value)
})
</script>

<style scoped>
.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 1rem;
}
.title {
  font-size: 2rem;
  text-align: center;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}
.card {
  border: 1px solid #ccc;
  padding: 1rem;
  border-radius: 8px;
  text-align: center;
}
.thumb {
  width: 100%;
  height: 150px;
  object-fit: cover;
  margin-bottom: 1rem;
}
.bottom-sentinel {
  height: 50px;
}
</style>