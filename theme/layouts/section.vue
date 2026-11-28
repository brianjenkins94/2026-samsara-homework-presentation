<!--
  section — divider slide. Navy (or `tone: teal|coral`) background with
  a large step number, faint ring motif, and the wave swoosh.
  Frontmatter: `number: "02"`, `tone: navy|teal|coral`.
-->
<script setup lang="ts">
import { computed } from 'vue'

const bg: Record<string, string> = {
  navy: 'radial-gradient(120% 120% at 85% 15%, #0a3358 0%, #003c71 60%)',
  teal: 'linear-gradient(135deg, #12b3a8, #0e8f86)',
  coral: 'linear-gradient(135deg, #de4f38, #b83b28)',
}
</script>

<template>
  <div
    class="slidev-layout section oec-section oec-dark"
    :style="{ background: bg[$frontmatter.tone] || bg.navy }"
  >
    <div class="oec-section__rings">
      <OecRings :size="560" :rings="7" :opacity="0.5" />
    </div>

    <div class="oec-section__content">
      <div v-if="$frontmatter.number" class="oec-section__num">
        {{ $frontmatter.number }}
      </div>
      <slot />
    </div>

    <OecWave :height="110" fill="rgba(255,255,255,0.10)" />
  </div>
</template>

<style scoped>
.oec-section {
  position: relative;
  height: 100%;
  overflow: hidden;
  padding: 2.6rem 3rem;
  display: flex;
  align-items: center;
}
.oec-section__rings {
  position: absolute;
  top: 50%;
  right: -140px;
  transform: translateY(-50%);
}
.oec-section__content {
  position: relative;
  z-index: 2;
  max-width: 70%;
}
.oec-section__num {
  font-size: 4.5rem;
  font-weight: 700;
  line-height: 1;
  color: rgba(255, 255, 255, 0.28);
  margin-bottom: 0.3rem;
}
.oec-section :deep(h1) {
  color: #fff;
  font-size: 2.8rem;
  margin: 0;
  padding: 0;
}
.oec-section :deep(h1)::after { content: none; }
.oec-section :deep(p) {
  color: rgba(255, 255, 255, 0.85);
  font-size: 1.2rem;
  margin-top: 0.6rem;
}
</style>
