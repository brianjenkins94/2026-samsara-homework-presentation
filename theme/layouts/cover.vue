<!--
  cover — dark-navy title slide with the OEC dotted-ring motif on the
  right, and the white wave swoosh along the bottom. Content (title, kicker, subtitle, meta) comes from the slot.
-->
<template>
  <div class="slidev-layout cover oec-cover oec-dark">
    <div class="oec-cover__rings">
      <OecRings :size="640" :rings="8" :opacity="0.9" />
    </div>

    <div class="oec-cover__content">
      <slot />
    </div>

    <OecWave :height="120" fill="#ffffff" />
  </div>
</template>

<style scoped>
.oec-cover {
  position: relative;
  height: 100%;
  overflow: hidden;
  background:
    radial-gradient(120% 120% at 85% 20%, #0a3358 0%, var(--oec-deep) 55%);
  padding: 2.6rem 3rem;
}
.oec-cover__rings {
  position: absolute;
  top: 50%;
  right: -120px;
  transform: translateY(-50%);
  opacity: 0.85;
}
.oec-cover__content {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: calc(100% - 3rem);
  max-width: 62%;
}
</style>
