<template>
  <section id="about" class="section" aria-labelledby="about-title">
    <div class="container">
      <div class="surface surface--hover about">
        <div class="about__inner">
          <h2 id="about-title" class="header">Full-stack, end to end</h2>

          <p class="muted">
            I’m a full-stack developer with an enterprise .NET background
            spanning e-commerce, payments, and CMS work for major Nordic
            brands. My roles have ranged from hands-on development to CTO and
            solution architect, with responsibility for technical direction
            and delivery.
          </p>

          <p class="muted">
            I work across backend services, cloud infrastructure, web
            interfaces, UX, and design systems. Outside client work, I go
            deeper into systems programming through
            <a href="#work">Ulna</a> and
            <a href="https://www.rust-lang.org/" target="_blank" rel="noreferrer">Rust</a>.
            Away from the keyboard, I make time for the gym, after-work
            gatherings, and learning new things.
          </p>

          <div class="about__chips" aria-label="Highlights">
            <span class="badge"><span class="badge__spark"></span>Solution architecture</span>
            <span class="badge"><span class="badge__spark"></span>Full-stack delivery</span>
            <span class="badge"><span class="badge__spark"></span>Technical leadership</span>
            <span class="badge"><span class="badge__spark"></span>Systems development</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: "About" };
</script>

<style scoped>
.about {
  padding: clamp(24px, 4vw, 40px);
}

.about__inner {
  max-width: 820px;
}

.about__inner > p {
  font-size: 16px;
}

.about__chips {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
  margin-top: var(--space-5);
}
</style>
