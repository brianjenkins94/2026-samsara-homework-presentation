<!-- OecStat — big headline metric with a supporting label. -->
<script setup lang="ts">
defineProps<{
  value: string
  label?: string
}>()
</script>

<template>
  <div class="oec-stat">
    <div class="oec-stat__value">{{ value }}</div>
    <div class="oec-stat__label">
      <slot>{{ label }}</slot>
    </div>
  </div>
</template>

<style scoped>
.oec-stat {
  border-left: var(--accent-w) solid var(--oec-teal);
  padding-left: var(--sp-2);
}
.oec-stat__value {
  font-size: var(--fs-h1);
  font-weight: 700;
  line-height: 1;
  color: var(--oec-navy);
}
.oec-stat__label {
  margin-top: var(--sp-1);
  font-size: 17px;
  line-height: 1.6;
  color: var(--oec-gray-d);
}
</style>
