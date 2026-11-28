<!--
  OecMethod — the one HTTP-verb chip. Every place a method appears (a single
  endpoint header, an inline token run) renders THIS, so the pill's size, shape,
  and verb→color mapping are defined once and can't drift between components.

  Emits no external margin: consumers space it themselves (OecEndpoint via its
  flex row gap, OecTokens via a margin on the following path).
-->
<script setup lang="ts">
defineProps<{
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'
}>()

// Reads teal, writes navy, updates turquoise, destructive coral.
const methodColor: Record<string, string> = {
  GET: 'var(--oec-teal)',
  POST: 'var(--oec-navy)',
  PUT: 'var(--oec-turquoise)',
  PATCH: 'var(--oec-turquoise)',
  DELETE: 'var(--oec-coral)',
}
</script>

<template>
  <span class="oec-method" :style="{ background: methodColor[method] }">{{ method }}</span>
</template>

<style scoped>
.oec-method {
  display: inline-block;
  color: #fff;
  font-family: var(--oec-font);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
  padding: 3px 10px;
  border-radius: 4px;
}
</style>
