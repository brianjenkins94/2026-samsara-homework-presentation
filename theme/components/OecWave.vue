<!--
  OecWave — the signature OEC white "swoosh" curve that sweeps across
  the bottom of cover/section slides. Absolutely positioned to the
  bottom edge of its container; fill is configurable.
-->
<script setup lang="ts">
withDefaults(defineProps<{
  fill?: string
  height?: number  // px height of the wave band
}>(), {
  fill: '#ffffff',
  height: 130,
})
</script>

<template>
  <svg
    class="oec-wave"
    :style="{ height: `${height}px` }"
    viewBox="0 0 1000 130"
    preserveAspectRatio="none"
    aria-hidden="true"
  >
    <path
      :fill="fill"
      d="M0,130 L1000,130 L1000,58
         C820,58 760,10 560,10
         C360,10 250,72 0,72 Z"
    />
  </svg>
</template>

<style scoped>
.oec-wave {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  display: block;
  pointer-events: none;
}
</style>
