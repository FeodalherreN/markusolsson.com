<template>
  <section id="work" class="section projects" aria-labelledby="work-title">
    <div class="container">
      <div class="surface project">
        <div class="project__intro">
          <div>
            <p class="project__eyebrow mono">Flagship project · Active development</p>
            <h2 id="work-title" class="header">Selected work</h2>
            <h3 class="project__title">Ulna — a 2D isometric MMORPG</h3>
          </div>

          <a
            class="btn btn--primary project__link"
            href="https://ulna-web.vercel.app"
            target="_blank"
            rel="noreferrer"
          >
            Visit the Ulna site
            <span aria-hidden="true">↗</span>
          </a>
        </div>

        <p class="project__summary muted">
          Ulna is a dark pixel-art world built around story-driven,
          hand-authored regions and an authoritative multiplayer architecture.
          The engine, server, tooling, and content runtime are designed as one
          production system.
        </p>

        <dl class="project__stack">
          <div>
            <dt>Engine &amp; server</dt>
            <dd>Rust with Bevy ECS, including the authoritative multiplayer server.</dd>
          </div>
          <div>
            <dt>Content runtime</dt>
            <dd>Lua scripting for content authoring and modding.</dd>
          </div>
          <div>
            <dt>Asset pipeline</dt>
            <dd>
              Python tooling for deterministic world generation, validation,
              and content audits.
            </dd>
          </div>
          <div>
            <dt>Companion site</dt>
            <dd>Next.js, deployed on Vercel.</dd>
          </div>
        </dl>

        <div class="project__gallery">
          <figure>
            <img
              src="../assets/ulna/stonebrook-market.webp"
              width="1280"
              height="800"
              loading="lazy"
              alt="Ulna gameplay in Stonebrook market, showing the player, townspeople, stalls, and game interface"
            />
            <figcaption>Stonebrook market</figcaption>
          </figure>
          <figure>
            <img
              src="../assets/ulna/ashen-seal.webp"
              width="1280"
              height="800"
              loading="lazy"
              alt="Ulna gameplay in the dark Ashen Seal region, with the player near a glowing rift and dungeon entrance"
            />
            <figcaption>Ashen Seal</figcaption>
          </figure>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default { name: "Projects" };
</script>

<style lang="scss" scoped>
.project {
  position: relative;
  padding: clamp(26px, 5vw, 48px);
  overflow: hidden;
}

.project::before {
  content: "";
  position: absolute;
  inset: 0 0 auto;
  height: 2px;
  background: linear-gradient(90deg, var(--accent), var(--accent-2), transparent 72%);
}

.project__intro {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-6);
}

.project__eyebrow {
  margin-bottom: var(--space-2);
  color: var(--accent);
  font-size: 11px;
  font-weight: 650;
  letter-spacing: 0.09em;
  text-transform: uppercase;
}

.project__title {
  font-size: clamp(28px, 4.5vw, 46px);
  font-weight: 680;
  line-height: 1.08;
}

.project__link {
  flex: 0 0 auto;
  margin-top: var(--space-2);
}

.project__summary {
  max-width: 72ch;
  margin: var(--space-5) 0 0;
  color: var(--text-soft);
  font-size: 17px;
}

.project__stack {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--space-3);
  margin: var(--space-6) 0 0;
  padding: 0;
  border-radius: var(--radius-md);
  background: transparent;
}

.project__stack > div {
  padding: var(--space-5);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  background: rgba(8, 12, 17, 0.48);
}

.project__stack dt {
  margin-bottom: var(--space-2);
  color: var(--text);
  font-size: 13px;
  font-weight: 650;
}

.project__stack dd {
  margin: 0;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.55;
}

.project__gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--space-4);
  margin-top: var(--space-6);
}

.project__gallery figure {
  margin: 0;
}

.project__gallery img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 8 / 5;
  object-fit: cover;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  background: var(--bg);
}

.project__gallery figcaption {
  margin-top: var(--space-2);
  color: var(--muted);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

@media (max-width: 700px) {
  .project {
    padding: 28px 20px 22px;
  }

  .project__intro {
    display: block;
  }

  .project__link {
    width: 100%;
    margin-top: var(--space-5);
  }

  .project__stack,
  .project__gallery {
    grid-template-columns: 1fr;
  }

  .project__gallery {
    gap: var(--space-5);
  }
}
</style>
