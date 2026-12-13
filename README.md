# Hi there, I'm Yusuf Taha Kayış 👋

### 🚀 Backend Software Engineer | .NET & Java/Spring Boot Ecosystems

Passionate Backend Engineer focused on building scalable event-driven architectures, high-performance core engines, and secure RESTful APIs. Strong commitment to Clean Code, SOLID principles, Docker containerization, and automated CI/CD pipelines.

---

### ⚙️ Tech Stack

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Backend</h4>
      <a href="https://skillicons.dev">
        <img src="https://skillicons.dev/icons?i=cs,dotnet,java,spring,rabbitmq" />
      </a>
    </td>
    <td width="50%" valign="top">
      <h4>Databases</h4>
      <a href="https://skillicons.dev">
        <img src="https://skillicons.dev/icons?i=postgres,redis,mongodb,elasticsearch" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Cloud • DevOps</h4>
      <a href="https://skillicons.dev">
        <img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,prometheus,linux" />
      </a>
    </td>
    <td width="50%" valign="top">
      <h4>Tools & Build</h4>
      <a href="https://skillicons.dev">
        <img src="https://skillicons.dev/icons?i=git,github,maven,postman" />
      </a>
    </td>
  </tr>
</table>

---

### 🏗️ Event-Driven Microservices Architecture

```text
[Client] ──► [api-gateway :8080] (JWT Auth • Redis Rate Limit • Circuit Breaker)
                    │
                    ▼
          [ecommerce-core-api :8081] (Order & Inventory Saga Orchestrator)
                    │
             (RabbitMQ Broker)
             ├──► [payment-service :8083]      (Idempotent • Transactional Outbox • Saga Rollback)
             └──► [notification-service :8082] (Async Event Consumer • Distributed Tracing)
```

---

### 🌟 Featured Architecture & Engineering Projects

| Project | Description | Tech Stack | Build & Test Status |
| :--- | :--- | :--- | :---: |
| 🛒 **[ecommerce-core-api](https://github.com/yusufkayiss/ecommerce-core-api)** | Event-driven e-commerce core featuring Transactional Outbox, Saga compensation, Resilience4j fallbacks, Elasticsearch search, and Testcontainers CI. | `Java 17`, `Spring Boot 3`, `PostgreSQL`, `RabbitMQ`, `Redis`, `Elasticsearch`, `Kubernetes`, `Testcontainers` | [![Enterprise CI Pipeline](https://github.com/yusufkayiss/ecommerce-core-api/actions/workflows/ci.yml/badge.svg)](https://github.com/yusufkayiss/ecommerce-core-api/actions/workflows/ci.yml) |
| 🚪 **[api-gateway](https://github.com/yusufkayiss/api-gateway)** | Central API Gateway with stateless JWT security, Redis rate limiting, and Resilience4j circuit breakers. | `Java 21`, `Spring Cloud Gateway`, `Redis`, `JWT`, `Resilience4j`, `Kubernetes` | [![Java CI with Maven](https://github.com/yusufkayiss/api-gateway/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/api-gateway/actions/workflows/maven.yml) |
| 💳 **[payment-service](https://github.com/yusufkayiss/payment-service)** | Idempotent payment microservice implementing the Transactional Outbox pattern, RabbitMQ DLX routing, and Saga compensation. | `Java 21`, `Spring Boot 3.2`, `PostgreSQL`, `Flyway`, `RabbitMQ`, `Redis` | [![Java CI with Maven](https://github.com/yusufkayiss/payment-service/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/payment-service/actions/workflows/maven.yml) |
| 🔔 **[notification-service](https://github.com/yusufkayiss/notification-service)** | Decoupled microservice consuming real-time order events via RabbitMQ message queue for async notifications. | `Java 21`, `Spring Boot 4`, `RabbitMQ`, `Docker` | [![Java CI with Maven](https://github.com/yusufkayiss/notification-service/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/notification-service/actions/workflows/maven.yml) |
| 🎬 **[video-processing](https://github.com/yusufkayiss/video-processing)** | Event-driven asynchronous video processing architecture offloading heavy tasks from Web API. | `.NET 8`, `RabbitMQ`, `Worker Service`, `Docker Compose` | [![.NET 8 CI](https://github.com/yusufkayiss/video-processing/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/video-processing/actions/workflows/dotnet.yml) |
| ⚙️ **[video-codec](https://github.com/yusufkayiss/video-codec)** | High-performance core transcoding and processing engine designed for decoupled scalability. | `.NET 8`, `FFmpeg`, `xUnit`, `SOLID Principles` | [![.NET Core Codec CI & Tests](https://github.com/yusufkayiss/video-codec/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/video-codec/actions/workflows/dotnet.yml) |

---

### 📊 Stats

<p align="left">
  <img src="https://github-readme-stats-one-bice-82.vercel.app/api?username=yusufkayiss&show_icons=true&include_all_commits=true&hide=prs,issues,contribs&hide_rank=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&icon_color=58a6ff&border_color=30363d" alt="Yusuf Taha Kayış GitHub Stats" />
  <img src="https://github-readme-stats-one-bice-82.vercel.app/api/top-langs/?username=yusufkayiss&exclude_repo=github-readme-stats-private&layout=compact&langs_count=2&hide=inno%20setup,powershell,javascript,dockerfile&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&border_color=30363d" alt="Most Used Languages" />
</p>

---

### 📫 Let's Connect!

- 💼 **LinkedIn:** [linkedin.com/in/yusuftahakayis](https://linkedin.com/in/yusuftahakayis)
- 📧 **Email:** [kayissyusuf@gmail.com](mailto:kayissyusuf@gmail.com)
