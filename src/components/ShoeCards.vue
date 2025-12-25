<script setup>
import Button from './Button.vue'

defineProps({
  shoe: Object
})
</script>

<template>
  <div class="max-w-xl mx-auto">
    <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:shadow-2xl transition-shadow duration-300">
      <div class="relative overflow-hidden bg-linear-to-br from-gray-50 to-gray-100">
        <img 
          :src="shoe.cleanImage" 
          :alt="shoe.title" 
          class="w-full h-80 object-cover hover:scale-105 transition-transform duration-500"
        >
      </div>
      
      <div class="p-6 space-y-4">
        <h1 class="text-xl font-bold text-gray-900 tracking-tight line-clamp-2 h-14">
          {{ shoe.title }}
        </h1>
        
        <div class="flex items-baseline gap-1">
          <p class="text-sm text-gray-500 font-medium">$</p>
          <span class="text-4xl font-bold text-gray-900">{{ shoe.price }}</span>
        </div>
        
        <p class="text-gray-600 text-sm line-clamp-3 overflow-hidden h-15">
          {{ shoe.description }}
        </p>
        
        <div class="pt-2">
          <Button />
        </div>
      </div>
    </div>
  </div>
</template>