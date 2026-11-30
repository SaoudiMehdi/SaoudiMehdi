<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b3d91,100:1d7fd1&height=190&section=header&text=Mehdi%20Saoudi&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Backend%20Software%20Engineer%20%C2%B7%20Java%20%C2%B7%20Spring%20Boot%20%C2%B7%20Cloud-native&descAlignY=58&descSize=17&animation=fadeIn" alt="Mehdi Saoudi, Backend Software Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/SaoudiMehdi">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=1D7FD1&center=true&vCenter=true&width=640&lines=Java+21+%26+Spring+Boot+backends;Event-driven+systems+with+Kafka+%26+Cassandra;CI%2FCD+and+GitOps+with+GitHub+Actions+%26+Argo+CD;Clean+code%2C+tests%2C+and+clear+trade-offs" alt="Java 21 and Spring Boot backends · Event-driven systems with Kafka and Cassandra · CI/CD and GitOps with GitHub Actions and Argo CD · Clean code, tests, and clear trade-offs" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mehdi-saoudi-819b66176/"><img src="https://img.shields.io/badge/LinkedIn-Mehdi%20Saoudi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Paris-1d7fd1?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Based in Paris" />
</p>

---

### 👋 About me

I'm a backend software engineer in Paris. I build services in **Java 21 and Spring Boot**, design **event-driven systems** with Kafka, and ship them with **containers, Kubernetes and GitOps**.

I care about code that is easy to read, tested where it matters, and honest about its trade-offs: idempotency, concurrency, failure handling and observability are where I like to spend my time.

### 🚀 Featured projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://github.com/SaoudiMehdi/newsreel">Newsreel</a>: a real-time, event-driven news platform</h4>
      <p>The public edition of a platform I built and run in production. It follows ~74,000 actors indexed daily from Wikidata, collects news from public RSS feeds every 15 minutes, and links each article to the actors it names.</p>
      <ul>
        <li><b>Kafka</b> as the backbone: compacted and keyed topics, plain consumers, a dead-letter topic with replay</li>
        <li><b>Cassandra</b> with a query-first data model, written at least once with idempotent upserts</li>
        <li><b>Spring Boot</b> read API and website, hardened for a public front end</li>
        <li><b>Prometheus, Alertmanager and Grafana</b> for alerting, plus daily backups whose restore is tested in CI</li>
        <li>An end-to-end check that starts the whole stack in GitHub Actions and verifies it in 12 stages</li>
        <li>80+ Architecture Decision Records, from the first design choices to production fixes</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" alt="Java 21" />
        <img src="https://img.shields.io/badge/Apache%20Kafka-event--driven-231F20?logo=apachekafka&logoColor=white" alt="Apache Kafka" />
        <img src="https://img.shields.io/badge/Cassandra-5.0-1287B1?logo=apachecassandra&logoColor=white" alt="Cassandra 5.0" />
        <img src="https://img.shields.io/badge/Prometheus-monitoring-E6522C?logo=prometheus&logoColor=white" alt="Prometheus" />
        <img src="https://img.shields.io/badge/Docker%20Compose-stack-2496ED?logo=docker&logoColor=white" alt="Docker Compose" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SaoudiMehdi/fizzbuzz-api">fizzbuzz-api</a></h4>
      <p>A production-grade take on a classic exercise: a REST API that generates FizzBuzz sequences and tracks the most frequent request.</p>
      <ul>
        <li>Spring Boot 4 on Java 21, with virtual threads</li>
        <li>OpenAPI / Swagger UI, Actuator health probes, Prometheus metrics</li>
        <li>Docker image, Kubernetes manifests, CI on GitHub Actions</li>
        <li>Architecture Decision Records that explain every trade-off</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" alt="Java 21" />
        <img src="https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 4" />
        <img src="https://img.shields.io/badge/Kubernetes-ready-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SaoudiMehdi/spring-petclinic">Spring PetClinic, GitOps pipeline</a></h4>
      <p>An end-to-end delivery pipeline built around Spring PetClinic, from commit to a running cluster.</p>
      <ul>
        <li>Images built with Cloud Native Buildpacks and pushed to GHCR (version, SHA and latest tags)</li>
        <li>Helm chart and Kustomize overlays in a <a href="https://github.com/SaoudiMehdi/kustomize">separate deployment repo</a></li>
        <li>Argo CD with Image Updater, and a PreSync hook that runs a migration step before each sync</li>
        <li>Custom GitHub Actions (composite, Docker, JavaScript) and tests on a kind cluster</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions" />
        <img src="https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white" alt="Argo CD" />
        <img src="https://img.shields.io/badge/Helm-Kustomize-0F1689?logo=helm&logoColor=white" alt="Helm and Kustomize" />
      </p>
    </td>
  </tr>
</table>


### 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,maven,gradle,ts,astro,svelte&theme=light" alt="Java, Spring, Maven, Gradle, TypeScript, Astro, Svelte" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,prometheus,grafana,postgres,mysql,git,linux&theme=light" alt="Docker, Kubernetes, GitHub Actions, Prometheus, Grafana, PostgreSQL, MySQL, Git, Linux" />
</p>
<p>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
  <img src="https://img.shields.io/badge/Apache%20Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white" alt="Apache Cassandra" />
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm" />
  <img src="https://img.shields.io/badge/Kustomize-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kustomize" />
  <img src="https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5" />
</p>

### 📈 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SaoudiMehdi/SaoudiMehdi/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SaoudiMehdi/SaoudiMehdi/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/SaoudiMehdi/SaoudiMehdi/output/github-snake.svg" alt="Animated snake eating my GitHub contribution graph" />
</picture>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1d7fd1,100:0b3d91&height=100&section=footer" alt="" width="100%" />
</p>
