<!-- OecNote — compact labeled note card (left turquoise rule). -->
<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <div class="oec-note">
    <div v-if="label" class="oec-note__label">{{ label }}</div>
    <div class="oec-note__body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.oec-note {
  background: #fff;
  border: 1px solid #e3e8ea;
  border-left: var(--accent-w) solid var(--oec-turquoise);
  border-radius: var(--radius);
  padding: var(--sp-2);
  height: 100%;
}
.oec-note__label {
  color: var(--oec-navy);
  font-weight: 600;
  font-size: var(--fs-body);
  margin-bottom: var(--sp-1);
}
.oec-note__body {
  font-size: var(--fs-body);
  line-height: 1.6;
  color: var(--oec-gray-d);
}
.oec-note__body :deep(p) { margin: 0; }
</style>
