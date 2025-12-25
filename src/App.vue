<script setup>
import { ref, onMounted } from 'vue'
import ShoeCards from './components/ShoeCards.vue'
import Navbar from './components/Navbar.vue'

const shoes = ref([])

onMounted(async () => {
  const response = await fetch('https://api.escuelajs.co/api/v1/products/?categoryId=4')
  const data = await response.json()
  shoes.value = data.map(item => ({
    ...item,
    cleanImage: item.images[0].replace(/[\[\]\"]/g, '')
  }))
})
</script>

<template>
  <header>
    <Navbar />
  </header>

  <main class="pt-24 pb-20 bg-gray-50 min-h-screen">
    <div class="px-28 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6 mx-auto justify-items-center">
      <ShoeCards 
        v-for="item in shoes" 
        :key="item.id" 
        :shoe="item"
      />
    </div>
  </main>
</template>

<style scoped>

</style>
