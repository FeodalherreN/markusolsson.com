<template>
  <picture>
    <source media="(max-width: 800px)" type="image/avif" srcset="/ulna-stonebrook.avif" />
    <img
      loading="lazy"
      src="/ulna-stonebrook.webp"
      width="1620"
      height="720"
      decoding="async"
      :alt="alt"
    />
  </picture>
</template>

<script>
export default {
  name: "UlnaLandscape",
  props: {
    alt: { type: String, default: "" },
  },
};
</script>

<style scoped>
picture,
img {
  display: block;
  width: 100%;
  height: 100%;
}

img {
  object-fit: cover;
  object-position: 35% center;
}
</style>
