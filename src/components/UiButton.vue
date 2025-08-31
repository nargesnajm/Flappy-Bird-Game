<script setup>
const props = defineProps({
  variant: { type: String, default: 'primary' }
})
</script>

<template>
  <button :class="variant === 'primary' ? 'btn-primary' : 'btn-ghost'">
    <slot />
  </button>
</template>