<template>
  <section id="skills" class="section" aria-labelledby="skills-title">
    <div class="container">
      <div class="surface skills">
        <div class="skills__intro">
          <h2 id="skills-title" class="header">Technical range</h2>
          <p class="muted">
            A practical stack shaped by enterprise .NET delivery, modern web
            work, cloud platforms, identity systems, and game development.
          </p>
        </div>

        <div class="skills__grid">
          <section>
            <h3>Architecture &amp; backend</h3>
            <p>C#, .NET, ASP.NET, Java, Node.js, Go, Rust, Bevy ECS</p>
          </section>
          <section>
            <h3>Web &amp; application UI</h3>
            <p>Vue, Angular, AngularJS, Next.js, WPF, Episerver, DevExpress</p>
          </section>
          <section>
            <h3>Cloud &amp; delivery</h3>
            <p>Azure, AWS, Kubernetes, Docker, DevOps</p>
          </section>
          <section>
            <h3>Data, search &amp; identity</h3>
            <p>SQL, MongoDB, Elasticsearch, FIM / MIM</p>
          </section>
          <section>
            <h3>Tooling &amp; scripting</h3>
            <p>Python content pipelines, Lua content scripting</p>
          </section>
          <section>
            <h3>Product craft</h3>
            <p>UX, design systems, performance, maintainable interfaces</p>
          </section>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "Skills",
};
</script>

<style lang="scss" scoped>
.skills {
  padding: 28px;
}

.skills__intro {
  max-width: 70ch;
}

.skills__grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
  margin-top: 24px;
}

.skills__grid section {
  padding: 18px;
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  background: rgba(7, 10, 18, 0.42);
}

.skills__grid h3 {
  margin-bottom: 8px;
  color: var(--text);
  font-size: 14px;
}

.skills__grid p {
  margin: 0;
  color: var(--muted);
  font-size: 13px;
}

@media (max-width: 780px) {
  .skills__grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 520px) {
  .skills {
    padding: 22px;
  }

  .skills__grid {
    grid-template-columns: 1fr;
  }
}
</style>
