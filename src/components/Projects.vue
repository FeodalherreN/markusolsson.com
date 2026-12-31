<template>
  <section id="work" class="section projects" aria-labelledby="work-title">
    <div class="container">
      <header class="section-heading">
        <p class="section-heading__index mono">01 / Selected work</p>
        <div class="section-heading__copy">
          <h2 id="work-title">Building Ulna in Rust.</h2>
          <p>
            Ulna is an old-school pixel MMORPG. I’m building the engine,
            multiplayer server, and tools that bring its world to life.
          </p>
        </div>
      </header>

      <article class="project">
        <a
          class="project__hero"
          href="https://playulna.com/"
          target="_blank"
          rel="noopener"
        >
          <UlnaLandscape
            class="project__landscape"
            alt="Pixel art of a traveler beside a blue lantern, looking across the river at Stonebrook at dusk"
          />
          <span class="project__brand" aria-hidden="true">
            <img src="/ulna.svg" width="660" height="210" alt="" />
            <span>The Bone of the World</span>
          </span>
          <span class="project__hero-caption">
            <span class="mono">Stonebrook at dusk</span>
            <strong>Explore playulna.com <span aria-hidden="true">↗</span></strong>
          </span>
        </a>

        <div class="project__body">
          <div class="project__story">
            <p class="project__eyebrow mono">
              Flagship project · Active development
            </p>
            <h3>Five ways to fight</h3>
            <p>
              Ulna has five vocations. I designed their abilities to work
              together. A Gloamknife can poison a scarab with Venom Cut.
              An Ashcaller can then ignite the venom with Cinderwake.
            </p>
            <a
              class="project__link"
              href="https://playulna.com/world"
              target="_blank"
              rel="noopener"
            >
              Explore the world map
              <span aria-hidden="true">↗</span>
            </a>
          </div>

          <dl class="project__facts">
            <div>
              <dt class="mono">01 / Engine &amp; server</dt>
              <dd>
                The client and authoritative server share game systems
                written in Rust with Bevy ECS.
              </dd>
            </div>
            <div>
              <dt class="mono">02 / Content runtime</dt>
              <dd>Lua scripts request actions. Rust validates each change to the world.</dd>
            </div>
            <div>
              <dt class="mono">03 / Asset pipeline</dt>
              <dd>
                Python tooling for deterministic world generation, validation,
                and content audits.
              </dd>
            </div>
            <div>
              <dt class="mono">04 / Companion site</dt>
              <dd>An interactive atlas, bestiary, and spellbook built with Next.js on Vercel.</dd>
            </div>
          </dl>
        </div>

        <div class="project__evidence" role="group" aria-label="Ulna screenshots">
          <button
            v-for="(shot, index) in screenshots"
            :key="shot.src"
            type="button"
            class="project__capture"
            aria-haspopup="dialog"
            :aria-label="'Enlarge ' + shot.title"
            @click="openScreenshot(index, $event)"
          >
            <span class="project__image-frame">
              <img
                :src="shot.src"
                :width="shot.width"
                :height="shot.height"
                :alt="shot.alt"
                loading="lazy"
              />
            </span>
            <span class="project__caption">
              <strong>{{ shot.title }}</strong>
              <span class="mono">
                Enlarge
                <svg aria-hidden="true" width="14" height="14" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M2 6V2h4m4 0h4v4m0 4v4h-4m-4 0H2v-4" />
                </svg>
              </span>
            </span>
          </button>
        </div>

        <dialog
          ref="viewer"
          class="project-viewer"
          aria-label="Ulna screenshots"
          @click.self="$refs.viewer.close()"
          @keydown.left.prevent="step(-1)"
          @keydown.right.prevent="step(1)"
          @close="current = null"
        >
          <div v-if="current !== null">
            <img :src="selected.src" :alt="selected.alt" :width="selected.width" :height="selected.height" />
            <div class="project-viewer__bar">
              <strong aria-live="polite">{{ selected.title }}</strong>
              <button type="button" aria-label="Previous screenshot" @click="step(-1)">←</button>
              <button type="button" aria-label="Next screenshot" @click="step(1)">→</button>
              <button type="button" autofocus aria-label="Close screenshots" @click="$refs.viewer.close()">×</button>
            </div>
          </div>
        </dialog>

        <ul class="project__stack" aria-label="Ulna technology stack">
          <li>Rust</li>
          <li>Bevy ECS</li>
          <li>Lua</li>
          <li>Python</li>
          <li>Next.js</li>
          <li>Vercel</li>
        </ul>
      </article>
    </div>
  </section>
</template>

<script>
import UlnaLandscape from "./UlnaLandscape.vue";
import venom from "../assets/ulna/venom.webp";
import rime from "../assets/ulna/rime.webp";

export default {
  name: "Projects",
  components: { UlnaLandscape },
  data() {
    return {
      current: null,
      screenshots: [
        {
          src: venom,
          title: "Cinderwake in the dunes",
          alt: "An Ashcaller and a Gloamknife surround two scarabs as fire erupts across the sand.",
          width: 1280,
          height: 800,
        },
        {
          src: rime,
          title: "Urr the Hollow Voice",
          alt: "Ice bursts beneath an Ironbound facing Urr between the glowing pillars of a crystal cavern.",
          width: 1040,
          height: 650,
        },
      ],
    };
  },
  computed: {
    selected() {
      return this.screenshots[this.current];
    },
  },
  methods: {
    openScreenshot(index, event) {
      if (!this.$refs.viewer.showModal) {
        window.location.assign(this.screenshots[index].src);
        return;
      }
      event.currentTarget.focus({ preventScroll: true });
      this.current = index;
      this.$nextTick(() => this.$refs.viewer.showModal());
    },
    step(direction) {
      const count = this.screenshots.length;
      this.current = (this.current + direction + count) % count;
    },
  },
};
</script>

<style lang="scss" scoped>
.projects {
  position: relative;
}

.project {
  position: relative;
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  background: var(--surface);
  box-shadow: var(--shadow);
}

.project::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
  border-radius: inherit;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.04);
  pointer-events: none;
}

.project__hero {
  position: relative;
  display: grid;
  place-items: center;
  overflow: hidden;
  aspect-ratio: 9 / 4;
  border-bottom: 1px solid var(--border);
  background: var(--bg);
  color: var(--text);
}

.project__hero::before,
.project__landscape {
  position: absolute;
  inset: 0;
}

.project__hero::before {
  content: "";
  z-index: 1;
  background:
    radial-gradient(ellipse 29% 35% at center, #050b1b8c, transparent),
    linear-gradient(0deg, #030810e6, transparent 25%);
}

.project__landscape {
  transition: transform 900ms cubic-bezier(0.22, 1, 0.36, 1);
}

.project__hero:hover {
  text-decoration: none;
}

.project__hero:hover .project__landscape {
  transform: scale(1.018);
}

.project__hero:focus-visible {
  outline-offset: -5px;
}

.project__brand {
  position: relative;
  z-index: 1;
  display: grid;
  gap: clamp(4px, 0.9vw, 11px);
  width: 35%;
  filter: drop-shadow(0 3px 8px #030816);
}

.project__brand img {
  display: block;
  width: 100%;
  height: auto;
}

.project__brand span {
  display: flex;
  align-items: center;
  gap: 0.85em;
  color: #ffe4ab;
  font-family: Georgia, serif;
  font-size: clamp(9px, 1.15vw, 15px);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  white-space: nowrap;
  text-shadow: 0 1px 5px #050b1b;
}

.project__brand span::before,
.project__brand span::after {
  content: "";
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--accent-2));
}

.project__brand span::after {
  transform: rotate(180deg);
}

.project__hero-caption {
  position: absolute;
  inset: auto clamp(16px, 3vw, 36px) clamp(14px, 2.4vw, 28px);
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--text);
  text-shadow: 0 1px 6px var(--bg);
}

.project__hero-caption > span {
  font-size: 10px;
  letter-spacing: 0.11em;
  text-transform: uppercase;
}

.project__hero-caption strong {
  font-size: 13px;
  font-weight: 680;
}

.project__hero-caption strong span {
  margin-left: 5px;
  color: var(--accent);
}

.project__body {
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(360px, 0.95fr);
  gap: clamp(42px, 7vw, 86px);
  padding: clamp(36px, 6vw, 72px);
}

.project__eyebrow {
  margin: 0 0 var(--space-4);
  color: var(--accent);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.11em;
  text-transform: uppercase;
}

.project__story h3 {
  max-width: 14ch;
  font-size: clamp(32px, 4.3vw, 52px);
  font-weight: 700;
  letter-spacing: -0.05em;
  line-height: 1.02;
}

.project__story > p:not(.project__eyebrow) {
  max-width: 59ch;
  margin: var(--space-5) 0 0;
  color: var(--muted);
  font-size: 16px;
  line-height: 1.75;
}

.project__link {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-top: var(--space-6);
  padding-bottom: 4px;
  border-bottom: 1px solid rgba(124, 226, 201, 0.42);
  color: var(--text);
  font-size: 13px;
  font-weight: 680;
}

.project__link:hover {
  border-color: var(--accent);
  color: var(--accent-strong);
  text-decoration: none;
}

.project__facts {
  margin: 0;
  padding: 0;
  border-top: 1px solid var(--border);
}

.project__facts > div {
  display: grid;
  grid-template-columns: 144px minmax(0, 1fr);
  gap: var(--space-4);
  padding: 17px 0;
  border-bottom: 1px solid var(--border);
}

.project__facts dt {
  color: var(--accent-2);
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.project__facts dd {
  margin: 0;
  color: var(--text-soft);
  font-size: 12px;
  line-height: 1.55;
}

.project__evidence {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--space-4);
  padding: 0 clamp(18px, 3vw, 36px) clamp(18px, 3vw, 36px);
}

.project__capture {
  display: block;
  padding: 0;
  border: 0;
  background: none;
  font: inherit;
  color: inherit;
  text-align: left;
  cursor: zoom-in;
}

.project__image-frame {
  display: block;
  overflow: hidden;
  border-radius: var(--radius-md);
  background: var(--bg);
}

.project__capture img {
  display: block;
  width: 100%;
  height: auto;
  transition: transform 500ms ease;
}

.project__capture:hover img {
  transform: scale(1.015);
}

.project__caption {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: 2px 12px;
  padding: 12px 3px 0;
  color: var(--text-soft);
}

.project__caption strong {
  font-size: 14px;
}

.project__caption .mono {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  color: var(--accent);
  font-size: 10px;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.project-viewer {
  width: fit-content;
  max-width: 96vw;
  max-height: 96vh;
  max-height: 96dvh;
  margin: auto;
  padding: 0;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-md);
  color: var(--text);
  background: var(--surface-solid);
  box-shadow: var(--shadow);
}

.project-viewer::backdrop {
  background: rgba(3, 7, 11, 0.9);
}

.project-viewer img {
  display: block;
  width: auto;
  height: auto;
  max-width: calc(96vw - 2px);
  max-height: calc(96vh - 76px);
  max-height: calc(96dvh - 76px);
  object-fit: contain;
}

.project-viewer__bar {
  display: flex;
  align-items: center;
  padding: 6px 8px 6px 16px;
  gap: 4px;
}

.project-viewer__bar strong {
  margin-right: auto;
  font-size: 14px;
  line-height: 1.25;
}

.project-viewer__bar button {
  flex: 0 0 44px;
  height: 44px;
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--accent);
  background: var(--surface-2);
  font-size: 22px;
  cursor: pointer;
}

.project-viewer__bar button:hover {
  border-color: var(--accent);
}

.project__stack {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  margin: 0;
  padding: 0;
  border-top: 1px solid var(--border);
  background: rgba(6, 10, 14, 0.42);
  list-style: none;
}

.project__stack li {
  padding: 15px 10px;
  border-right: 1px solid var(--border);
  color: var(--muted);
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
  font-size: 9px;
  font-weight: 650;
  letter-spacing: 0.09em;
  text-align: center;
  text-transform: uppercase;
}

.project__stack li:last-child {
  border-right: 0;
}

@media (max-width: 860px) {
  .project__hero {
    aspect-ratio: 16 / 9;
  }

  .project__body {
    grid-template-columns: 1fr;
    gap: 42px;
  }

  .project__evidence {
    grid-template-columns: 1fr;
  }

  .project__stack {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .project__stack li:nth-child(3) {
    border-right: 0;
  }

  .project__stack li:nth-child(n + 4) {
    border-top: 1px solid var(--border);
  }
}

@media (max-width: 600px) {
  .project {
    border-radius: var(--radius-lg);
  }

  .project__brand {
    width: 50%;
  }

  .project__brand span {
    font-size: clamp(7px, 2.2vw, 10px);
    letter-spacing: 0.11em;
  }

  .project__hero-caption {
    justify-content: flex-end;
  }

  .project__hero-caption > span {
    display: none;
  }

  .project__hero-caption strong {
    font-size: 11px;
  }

  .project__body {
    padding: 34px 22px 40px;
  }

  .project__facts > div {
    grid-template-columns: 1fr;
    gap: 6px;
  }

  .project__evidence {
    padding: 0 12px 16px;
  }

  .project__caption {
    padding: 10px 4px 0;
  }
}
</style>
