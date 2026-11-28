<!--
  OecEndpoint — a method pill + monospace path, with the human-readable name
  underneath (the API-reference convention: machine identity first, prose second).
  Simplified from the Alpharetta deck: no gated-route flag or token badge.
-->
<script setup lang="ts">
import OecMethod from './OecMethod.vue'

withDefaults(defineProps<{
  method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'
  path: string
  title?: string
  note?: string
}>(), {
  method: 'GET',
})
</script>

<template>
  <div class="oec-endpoint">
    <div class="oec-endpoint__line">
      <OecMethod :method="method" />
      <span class="oec-endpoint__path">{{ path }}</span>
      <span v-if="note" class="oec-endpoint__note">{{ note }}</span>
    </div>
    <div v-if="title" class="oec-endpoint__title">{{ title }}</div>
  </div>
</template>

<style scoped>
.oec-endpoint { margin-bottom: var(--sp-2); }
.oec-endpoint__line {
  display: flex;
  align-items: center;
  gap: var(--sp-1);
}
.oec-endpoint__path {
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: var(--fs-body);
  color: var(--oec-gray-d);
}
.oec-endpoint__note {
  font-size: var(--fs-caption);
  color: var(--oec-gray-m);
  border: 1px solid #e6e6e6;
  border-radius: 4px;
  padding: 2px 8px;
}
.oec-endpoint__title {
  color: var(--oec-navy);
  font-size: var(--fs-lead);
  font-weight: 600;
  margin-top: var(--sp-2);
}
</style>
