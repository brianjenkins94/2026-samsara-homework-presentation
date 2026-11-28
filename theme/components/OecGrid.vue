<!-- OecGrid — responsive equal-width grid for cards/stats. -->
<script setup lang="ts">
withDefaults(defineProps<{
  cols?: number
  gap?: string
}>(), {
  cols: 3,
  gap: '24px',
})
</script>

<template>
  <div
    class="oec-grid"
    :style="{ gridTemplateColumns: `repeat(${cols}, minmax(0, 1fr))`, gap }"
  >
    <slot />
  </div>
</template>

<style scoped>
.oec-grid {
  display: grid;
  align-items: stretch;
  margin: 0;
}
</style>
