<!--
  OecRings — the signature OEC "data ripple" motif: concentric dotted
  rings in teal/turquoise. Decorative; positioned absolutely by the caller
  (layouts place it via the `class` prop / wrapper).
-->
<script setup lang="ts">
const props = withDefaults(defineProps<{
  size?: number      // outer diameter in px
  rings?: number     // number of concentric rings
  opacity?: number
}>(), {
  size: 620,
  rings: 7,
  opacity: 0.9,
})

const ringList = Array.from({ length: props.rings }, (_, i) => i)
</script>

<template>
  <svg
    class="oec-rings"
    :width="size"
    :height="size"
    :viewBox="`0 0 ${size} ${size}`"
    :style="{ opacity }"
    aria-hidden="true"
  >
    <g fill="none" stroke-linecap="round">
      <circle
        v-for="i in ringList"
        :key="i"
        :cx="size / 2"
        :cy="size / 2"
        :r="(size / 2) * (0.16 + (i / rings) * 0.84)"
        :stroke="i % 2 === 0 ? 'var(--oec-teal)' : 'var(--oec-turquoise)'"
        :stroke-width="1.5"
        stroke-dasharray="1.5 9"
        :style="{ opacity: 0.35 + (i / rings) * 0.65 }"
      />
    </g>
  </svg>
</template>

<style scoped>
.oec-rings {
  pointer-events: none;
  display: block;
}
</style>
