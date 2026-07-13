<template>
  <footer class="app-footer">
    <div class="container app-footer__inner surface">
      <div class="app-footer__left">
        <div class="mono muted">© {{ year }} Markus Olsson</div>
        <small class="muted">Vue 2 · Deployed on Azure Static Web Apps</small>
      </div>

      <div class="app-footer__right">
        <a
          class="btn btn--ghost"
          href="https://github.com/FeodalherreN/markusolsson.com"
          target="_blank"
          rel="noreferrer"
        >
          View site source on GitHub
        </a>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: "Footer",
  data() {
    return { year: new Date().getFullYear() };
  },
};
</script>

<style scoped>
.app-footer {
  padding: var(--space-5) 0 var(--space-7);
}
.app-footer__inner {
  padding: var(--space-4) var(--space-5);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
}
.app-footer__left small {
  display: block;
  margin-top: 4px;
}
@media (max-width: 640px) {
  .app-footer__inner {
    flex-direction: column;
    text-align: center;
  }
}
</style>
