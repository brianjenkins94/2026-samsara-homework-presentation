<!--
  OecCard — surface card with a top accent bar and optional title.
  tone: "teal" (default) | "coral" (risk) | "turquoise" | "navy" (the far end of
  a progression — deepest, not riskiest).
-->
<script setup lang="ts">
withDefaults(defineProps<{
  title?: string
  tone?: 'teal' | 'coral' | 'turquoise' | 'navy'
}>(), {
  tone: 'teal',
})

const toneVar: Record<string, string> = {
  teal: 'var(--oec-teal)',
  coral: 'var(--oec-coral)',
  turquoise: 'var(--oec-turquoise)',
  navy: 'var(--oec-navy)',
}
</script>

<template>
  <div class="oec-card" :style="{ '--accent': toneVar[tone] }">
    <h3 v-if="title" class="oec-card__title">{{ title }}</h3>
    <div class="oec-card__body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.oec-card {
  background: var(--oec-gray-l);
  border-top: var(--accent-w) solid var(--accent);
  border-radius: var(--radius);
  padding: var(--sp-3);
  height: 100%;
}
.oec-card__title {
  color: var(--oec-navy);
  font-weight: 600;
  font-size: var(--fs-body);
  margin: 0 0 var(--sp-1);
}
.oec-card__body {
  font-size: 18px;
  line-height: 1.6;
  color: var(--oec-gray-d);
}
.oec-card__body :deep(p) { margin: 0; }
.oec-card__body :deep(strong) { color: var(--oec-navy); }
/* Same rhythm principle as the slide body: stacked blocks inside a card get a
   consistent gap (e.g. prose above a route list). */
.oec-card__body :deep(> * + *) { margin-top: var(--sp-2); }
</style>
