<script setup>
import UiButton from './UiButton.vue'
const emit = defineEmits(['start'])
</script>

<template>
  <div class="absolute inset-0 flex items-center justify-center">
    <div class="glass p-6 w-[90%] max-w-sm text-center">
      <h2 class="text-xl font-extrabold text-gray-800 mb-2">جوجه رو نجات بده!</h2>
      <p class="text-gray-700 text-sm mb-4">با دکمه Space یا کلیک روی صفحه، بپر </p>
      <UiButton variant="primary" @click="$emit('start')">شروع بازی</UiButton>
    </div>
  </div>
</template>