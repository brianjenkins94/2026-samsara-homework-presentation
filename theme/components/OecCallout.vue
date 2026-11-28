<!-- OecCallout — light teal-tinted panel for the "so what" line. -->
<template>
  <div class="oec-callout">
    <slot />
  </div>
</template>

<style scoped>
.oec-callout {
  margin-top: var(--sp-4);
  background: var(--tint);
  border-left: var(--accent-w) solid var(--oec-teal);
  color: var(--oec-navy);
  border-radius: var(--radius);
  padding: var(--sp-2) var(--sp-3);
  font-size: 19px;
  line-height: 1.6;
}
.oec-callout :deep(strong) { color: var(--oec-teal); }
.oec-callout :deep(p) { margin: 0; }
</style>
