<!--
  OecShot — a product screenshot in a quiet frame. Hairline border and the
  standard radius, no drop shadow: the image is evidence, not a hero.

  Sources are 3200px-wide captures, so anything shown at up to half slide
  width still lands above 1:1 on a 1080p projector. Don't upscale past that.
-->
<script setup lang="ts">
defineProps<{
  src: string
  alt: string
  caption?: string
}>()
</script>

<template>
  <figure class="oec-shot">
    <img class="oec-shot__img" :src="src" :alt="alt" />
    <figcaption v-if="caption" class="oec-shot__cap">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.oec-shot {
  margin: 0;
}
.oec-shot__img {
  display: block;
  width: 100%;
  height: auto;
  border: 1px solid #e3e8ea;
  border-radius: var(--radius);
}
.oec-shot__cap {
  margin-top: var(--sp-1);
  font-size: var(--fs-caption);
  color: var(--oec-gray-m);
}
</style>
