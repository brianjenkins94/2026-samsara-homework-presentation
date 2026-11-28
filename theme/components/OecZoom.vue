<!--
  OecZoom — a full product screenshot, kept whole so the surrounding app gives
  context, with one region magnified in place: the detail grows outward from
  where it actually sits, and everything else dims behind it.

  `rect` is [x, y, w, h] as percentages of the image and is the only thing you
  tune — it drives both what is magnified and where the magnifier sits, so
  re-aiming a callout is a number change in the markdown, never a re-crop.

  The magnifier is the same file drawn as a background, sized so the rect fills
  it exactly. `zoom` is the growth factor; the box is centred on the rect and
  clamped to the frame so it never hangs off an edge. One oversized box-shadow
  dims the rest of the app instead of four overlay elements.
-->
<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  src: string
  alt: string
  rect: number[]      // [x, y, w, h] in % of the image
  zoom?: number
  caption?: string
}>(), {
  zoom: 2.2,
})

const clamp = (value: number, size: number) => Math.min(Math.max(value, 0), 100 - size)

// Anchored to the region rather than centred on it: the magnifier starts at the
// rect's own corner and grows down and to the right, so the enlarged detail
// stays visibly tied to the spot it came from.
const BIAS_X = 0.25
const BIAS_Y = 0.5

const lensStyle = computed(() => {
  const [x, y, w, h] = props.rect
  const lw = Math.min(w * props.zoom, 100)
  const lh = Math.min(h * props.zoom, 100)

  return {
    left: `${clamp(x + w * BIAS_X, lw)}%`,
    top: `${clamp(y + h * BIAS_Y, lh)}%`,
    width: `${lw}%`,
    height: `${lh}%`,
  }
})

// The enlargement itself, drawn into the inner element so the outer box can be
// a plain white mat. Percentages resolve against the inner box, which is
// exactly the rect's aspect.
const innerStyle = computed(() => {
  const [x, y, w, h] = props.rect
  return {
    backgroundImage: `url(${props.src})`,
    backgroundSize: `${10000 / w}% auto`,
    backgroundPosition: `${w >= 100 ? 0 : (x / (100 - w)) * 100}% ${h >= 100 ? 0 : (y / (100 - h)) * 100}%`,
  }
})
</script>

<template>
  <figure class="oec-zoom">
    <div class="oec-zoom__stage">
      <img class="oec-zoom__img" :src="src" :alt="alt" />
      <div class="oec-zoom__lens" :style="lensStyle">
        <div class="oec-zoom__inner" :style="innerStyle" />
      </div>
    </div>
    <figcaption v-if="caption" class="oec-zoom__cap">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.oec-zoom { margin: 0; }

.oec-zoom__stage {
  position: relative;
  overflow: hidden;
  border: 1px solid #e3e8ea;
  border-radius: var(--radius);
}
.oec-zoom__img {
  display: block;
  width: 100%;
  height: auto;
}

/* The magnifier is also the spotlight: it dims everything outside itself.
   Padding plus content-box origin/clip insets the enlarged detail so it sits
   on a white mat rather than bleeding into the teal rule. */
.oec-zoom__lens {
  position: absolute;
  /* content-box, deliberately: width/height size the magnified region itself,
     so the padding is a white mat around it and the enlargement keeps the
     rect's exact aspect. */
  box-sizing: content-box;
  padding: var(--sp-1);
  background: #fff;
  border: 2px solid var(--oec-teal);
  border-radius: var(--radius);
  box-shadow: 0 0 0 9999px rgba(255, 255, 255, 0.72);
}
.oec-zoom__inner {
  width: 100%;
  height: 100%;
  background-repeat: no-repeat;
}

.oec-zoom__cap {
  margin-top: var(--sp-1);
  font-size: var(--fs-caption);
  color: var(--oec-gray-m);
}
</style>
