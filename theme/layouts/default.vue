<!--
  default — white content slide with a minimal footer (deck title · page
  number), sitting low so the body gets the vertical room. Disable the
  footer per-slide with `footer: false`.
-->
<template>
  <div class="slidev-layout default oec-default">
    <div class="oec-default__content">
      <slot />
    </div>

    <footer v-if="$frontmatter.footer !== false" class="oec-footer">
      <span />
      <span class="oec-footer__page">{{ $page }} / {{ $nav.total }}</span>
    </footer>
  </div>
</template>

<style scoped>
.oec-default {
  display: flex;
  flex-direction: column;
  height: 100%;
  position: relative;   /* positioning context for corner annotations (OecPackages) */
}
.oec-default__content {
  flex: 1 1 auto;
  min-height: 0;
}
.oec-footer {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 12px;
  font-size: 0.68rem;
  color: var(--oec-gray-m);
  opacity: 0.75;
}
.oec-footer__page { font-variant-numeric: tabular-nums; }
</style>
