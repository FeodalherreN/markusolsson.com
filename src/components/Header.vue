<template>
  <header class="hero">
    <div class="container">
      <nav class="hero__nav" aria-label="Primary navigation">
        <a class="hero__brand mono" href="#top" aria-label="Markus Olsson, home">
          MO<span aria-hidden="true">.</span>
        </a>
        <div class="hero__nav-links">
          <a href="#work">Work</a>
          <a href="#about">About</a>
          <a href="#experience">Experience</a>
          <a href="#skills">Skills</a>
        </div>
      </nav>

      <div id="top" class="hero__card surface">
        <div class="hero__layout">
          <div class="hero__content">
            <div class="kicker">
              <span class="kicker__dot"></span>
              <span>Software engineering · Malmö</span>
            </div>

            <h1 class="hero__title">Markus Olsson</h1>
            <p class="hero__subtitle">Full-stack engineer &amp; solution architect</p>

            <p class="hero__blurb muted">
              I design and build enterprise .NET, web, and cloud systems—and
              develop Ulna’s Rust-based engine and multiplayer server.
            </p>

            <div class="hero__cta">
              <a class="btn btn--primary" href="#work">Explore Ulna</a>
              <a class="btn btn--ghost" href="#experience">View experience</a>
            </div>

            <div class="hero__areas" aria-label="Areas of focus">
              <span>Enterprise .NET</span>
              <span>Solution architecture</span>
              <span>Rust systems</span>
            </div>
          </div>

          <figure class="hero__portrait">
            <img
              src="/portrait.webp"
              width="640"
              height="800"
              decoding="async"
              alt="Portrait of Markus Olsson"
            />
          </figure>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
export default { name: "Header" };
</script>

<style lang="scss" scoped>
.hero {
  padding: var(--space-7) 0 0;
}

.hero__card {
  position: relative;
  padding: clamp(34px, 7vw, 76px);
  overflow: hidden;
}

.hero__card::after {
  content: "MO";
  position: absolute;
  right: clamp(20px, 5vw, 64px);
  bottom: -0.22em;
  color: rgba(122, 211, 193, 0.045);
  font-size: clamp(140px, 24vw, 270px);
  font-weight: 750;
  letter-spacing: -0.12em;
  line-height: 1;
  pointer-events: none;
}

.hero__layout {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: minmax(0, 1fr) clamp(150px, 18vw, 210px);
  gap: clamp(32px, 5vw, 64px);
  align-items: center;
}

.hero__nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-5);
  padding: 0 var(--space-2) var(--space-5);
  font-size: 13px;
  font-weight: 600;
}

.hero__nav-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: clamp(14px, 3vw, 28px);
}

.hero__nav-links a {
  color: var(--muted);
}

.hero__nav-links a:hover {
  color: var(--text);
}

.hero__brand {
  color: var(--text);
  font-size: 18px;
  font-weight: 750;
  letter-spacing: -0.04em;
}

.hero__brand span {
  color: var(--accent);
}

.hero__brand:hover {
  text-decoration: none;
}

.hero__content {
  max-width: 700px;
}

.hero__portrait {
  position: relative;
  margin: 0;
}

.hero__portrait::before {
  content: "";
  position: absolute;
  inset: -8px;
  border: 1px solid rgba(121, 210, 192, 0.2);
  border-radius: calc(var(--radius-lg) + 6px);
  pointer-events: none;
}

.hero__portrait img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
}

.hero__title {
  margin-top: var(--space-4);
  font-size: clamp(44px, 7vw, 76px);
  font-weight: 720;
  line-height: 0.98;
}

.hero__subtitle {
  margin-top: var(--space-3);
  color: var(--text-soft);
  font-size: clamp(18px, 2vw, 22px);
  font-weight: 520;
}

.hero__blurb {
  max-width: 62ch;
  margin-top: var(--space-5);
  font-size: clamp(17px, 2vw, 20px);
}

.hero__cta {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-3);
  margin-top: var(--space-6);
}

.hero__areas {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-4);
  margin-top: var(--space-6);
  color: var(--muted);
  font-size: 12px;
  font-weight: 650;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.hero__areas span {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
}

.hero__areas span::before {
  content: "";
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--accent-2);
}

@media (max-width: 600px) {
  .hero {
    padding-top: var(--space-5);
  }

  .hero__nav {
    align-items: flex-start;
    gap: var(--space-3);
    padding-bottom: var(--space-4);
  }

  .hero__nav-links {
    gap: 10px 16px;
  }

  .hero__card {
    padding: 32px 24px;
  }

  .hero__layout {
    grid-template-columns: 1fr;
    gap: 0;
  }

  .hero__portrait {
    grid-row: 1;
    width: 104px;
    margin: 0 0 var(--space-5);
  }

  .hero__content {
    grid-row: 2;
  }

  .hero__title {
    font-size: clamp(40px, 13vw, 54px);
  }

  .hero__cta .btn {
    flex: 1 1 150px;
  }

  .hero__areas {
    gap: 10px 16px;
  }
}
</style>
