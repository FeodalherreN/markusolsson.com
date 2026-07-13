<template>
  <section id="experience" class="section" aria-labelledby="experience-title">
    <div class="container">
      <div class="surface experience">
        <div class="experience__head">
          <h2 id="experience-title" class="header">Experience</h2>
          <div class="muted experience__hint">
            Product development, consulting, technical leadership, and solution architecture.
          </div>
        </div>

        <div class="experience__timeline">
          <Timeline
            :timeline-items="timelineItems"
            :message-when-no-items="messageWhenNoItems"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import Timeline from "timeline-vuejs";

export default {
  name: "Experience",
  components: { Timeline },
  data() {
    return {
      messageWhenNoItems: "No items found",
      timelineItems: [
        {
          from: new Date(2022, 1),
          title: "Developer at Softhouse",
          description:
            "Consultant at Softhouse, serving as a solution architect at Skånetrafiken in Malmö. C#, WPF, Azure, Kubernetes, DevOps and Angular.",
        },
        {
          from: new Date(2020, 5),
          title: "Developer at Telenor",
          description:
            "Worked on telenor.se using C#, Episerver, ASP.NET, Vue, Docker and AWS services including Elastic Beanstalk and CloudWatch.",
        },
        {
          from: new Date(2018, 9),
          title: "CTO and consultant at Digital Spark",
          description:
            "Co-founded the consultancy. Led technical delivery and knowledge development while consulting at Telenor.",
        },
        {
          from: new Date(2016, 10),
          title: "Consultant at XLENT",
          description:
            "Resource consultant for Assembly, Kunskapsskolan, Interflora, Tunstall and Telenor. Worked with .NET, Java, Node.js, Episerver, Golang, Vue, AngularJS and SQL.",
        },
        {
          from: new Date(2016, 3),
          title: "Consultant at Axians",
          description:
            "Built web applications and APIs for IAM projects using Forefront Identity Manager, now Microsoft Identity Manager. Synchronized identity data across customer systems and kept it consistent.",
        },
        {
          from: new Date(2015, 9),
          title: "Developer at Cloudfinder",
          description:
            "My first developer job, learning from senior colleagues. Built a cloud file search and versioning product spanning Box, Office 365, Salesforce and Google. Java, C#, Docker, Elasticsearch and MongoDB.",
        },
        {
          from: new Date(2014, 6),
          title: "Trainee at CGI",
          description:
            "Summer trainee while in school. Modernized internal salary interfaces using DevExpress components.",
        },
      ],
    };
  },
};
</script>

<style lang="scss" scoped>
.experience {
  padding: clamp(24px, 4vw, 40px);
}

.experience__head {
  max-width: 760px;
}

.experience__hint {
  margin-top: calc(var(--space-3) * -1);
  font-size: 14px;
}

.experience__timeline {
  margin-top: var(--space-6);
  padding: var(--space-2) 0 0;
}

/* timeline-vuejs overrides */
::v-deep .timeline {
  max-width: none !important;
}

::v-deep .timeline .wrapper-item {
  grid-template-columns: 90px minmax(0, 1fr) !important;
  margin-bottom: var(--space-4);
}

::v-deep .section-year {
  padding: 16px 14px;
  color: var(--text-soft);
  font-size: 16px;
}

::v-deep .timeline-item .item {
  border: 1px solid var(--border);
  border-left: 2px solid rgba(121, 210, 192, 0.6);
  border-radius: var(--radius-md);
  background: rgba(8, 12, 17, 0.42);
  box-shadow: none;
  padding: 18px 20px;
}

::v-deep .timeline-item .item:hover {
  border-color: rgba(121, 210, 192, 0.26);
}

::v-deep .timeline-item .title-item {
  color: var(--text);
  font-weight: 650;
}

::v-deep .timeline-item .date-item {
  color: var(--accent);
  font-size: 12px;
  font-weight: 650;
  letter-spacing: 0.1em;
}

::v-deep .timeline-item .description-item {
  color: var(--muted);
  font-size: 14px;
  font-weight: 400;
  line-height: 1.6;
}

::v-deep .timeline-item .dot {
  top: 25px;
  left: -7px;
  width: 12px;
  height: 12px;
  background: var(--accent);
  box-shadow: 0 0 0 4px rgba(121, 210, 192, 0.1);
}

@media (max-width: 600px) {
  .experience {
    padding: 28px 20px;
  }

  ::v-deep .timeline .wrapper-item {
    display: block !important;
  }

  ::v-deep .timeline .section-year {
    display: block !important;
    padding: 0 0 var(--space-2) 2px;
    font-size: 14px;
  }

  ::v-deep .timeline-item .item {
    padding: var(--space-4);
  }
}
</style>
