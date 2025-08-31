<script setup>
import UiButton from './UiButton.vue'
const props = defineProps({
  score: Number,
  best: Number
})
const emit = defineEmits(['restart'])
</script>

<template>
  <div class="absolute inset-0 flex items-center justify-center">
    <div class="glass p-6 w-[90%] max-w-sm text-center">
      <h2 class="text-xl font-extrabold text-gray-800 mb-3">باختی!</h2>
      <p class="text-gray-700 mb-1">امتیاز شما: <span class="font-bold">{{ score }}</span></p>
      <p class="text-gray-700  mb-4">بهترین رکورد: <span class="font-bold text-indigo-700">{{ best }}</span></p>
      <div class="flex items-center justify-center gap-2">
        <UiButton variant="primary" @click="$emit('restart')">شروع دوباره </UiButton>
      </div>
    </div>
  </div>
</template>