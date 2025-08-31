<script setup>
defineProps({
  score: { type: Number, required: true },
  best: { type: Number, required: true }
})
</script>

<template>
  <div class="glass px-4 py-2 flex gap-4 items-center justify-center">
    <div class="text-gray-700 text-sm md:text-base">
      امتیاز : <span class="font-bold text-gray-900text-indigo-700">{{ score }}</span>
    </div>
    <div class="text-gray-700 text-sm md:text-base">
      رکورد : <span class="font-bold text-gray-900">{{ best }}</span>
    </div>
  </div>
</template>