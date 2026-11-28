<!--
  OecEyebrow — small uppercase letterspaced section label with a hairline
  beneath it. The quiet structural divider inside a content slide; carries
  hierarchy by case + tracking + rule rather than by size or fill.
-->
<template>
  <div class="oec-eyebrow">
    <slot />
  </div>
</template>

<style scoped>
.oec-eyebrow {
  font-size: var(--fs-caption);
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--oec-gray-m);
  padding-bottom: var(--sp-1);
  border-bottom: 1px solid #e6e6e6;
  margin: var(--sp-3) 0 var(--sp-2);
}
.oec-eyebrow:first-child { margin-top: 0; }
</style>
