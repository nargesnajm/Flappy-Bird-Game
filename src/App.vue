<script setup>
import GameCanvas from './components/GameCanvas.vue'
</script>

<template>
  <main class="min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-3xl">
      <header class="glass p-5 mb-4 flex items-center justify-between">
        <h1 class="text-2xl md:text-3xl font-extrabold text-indigo-700">
          بازی پرنده پرنده
        </h1>
        <h1 class="text-xl md:text-2xl font-extrabold text-gray-800">
        Flappy Bird
        </h1>
        
      </header>

      <section class="glass p-4">
        <GameCanvas />
      </section>

      <footer class="text-center text-xs text-gray-500 mt-4">
       
      </footer>
    </div>
  </main>
</template>