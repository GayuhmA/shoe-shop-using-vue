<template>
  <nav class="bg-white/80 backdrop-blur-md border-b border-gray-200/50 fixed top-0 w-full z-50 shadow-sm">
    <div class="px-6 lg:px-20 xl:px-32 py-5 flex justify-between items-center">
      
      <!-- Logo -->
      <div class="flex items-center">
        <div class="text-2xl font-bold tracking-tight bg-gradient-to-r from-gray-900 via-gray-700 to-gray-900 bg-clip-text text-transparent">
          ANY STORE
        </div>
      </div>
      
      <!-- Navigation Links -->
      <div class="hidden md:flex items-center space-x-10">
        <a href="#" class="relative text-sm font-medium text-gray-700 hover:text-gray-900 transition-colors duration-300 group">
          Men
          <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-gray-900 transition-all duration-300 group-hover:w-full"></span>
        </a>
        <a href="#" class="relative text-sm font-medium text-gray-700 hover:text-gray-900 transition-colors duration-300 group">
          Women
          <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-gray-900 transition-all duration-300 group-hover:w-full"></span>
        </a>
        <a href="#" class="relative text-sm font-medium text-red-600 hover:text-red-700 transition-colors duration-300 group">
          Sale
          <span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-red-600 transition-all duration-300 group-hover:w-full"></span>
        </a>
      </div>
      
      <!-- Action Buttons -->
      <div class="flex items-center space-x-6">
        
        <!-- Search Button -->
        <button class="group relative text-gray-600 hover:text-gray-900 transition-all duration-300">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor" class="w-5 h-5 group-hover:scale-110 transition-transform duration-300">
            <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
          </svg>
        </button>
        
        <!-- Cart Button -->
        <button class="group relative text-gray-600 hover:text-gray-900 transition-all duration-300">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor" class="w-5 h-5 group-hover:scale-110 transition-transform duration-300">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 10.5V6a3.75 3.75 0 1 0-7.5 0v4.5m11.356-1.993 1.112 11.55a1.125 1.125 0 0 1-1.12 1.243H4.412a1.125 1.125 0 0 1-1.12-1.243l1.112-11.55a1.125 1.125 0 0 1 1.12-1.243h12.72c.538 0 1.02.398 1.12.921Z" />
          </svg>
          <span class="absolute -top-2 -right-2 bg-gradient-to-br from-red-500 to-red-600 text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-bold shadow-lg group-hover:scale-110 transition-transform duration-300">
            0
          </span>
        </button>
        
        <!-- User Account Button -->
        <button class="hidden sm:flex items-center space-x-2 text-gray-600 hover:text-gray-900 transition-colors duration-300 group">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor" class="w-5 h-5 group-hover:scale-110 transition-transform duration-300">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 20.118a7.5 7.5 0 0 1 14.998 0A17.933 17.933 0 0 1 12 21.75c-2.676 0-5.216-.584-7.499-1.632Z" />
          </svg>
        </button>
        
      </div>
      
    </div>
  </nav>
</template>