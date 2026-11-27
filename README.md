<!-- markdownlint-disable MD033 -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,100:2c5364&height=170&section=header&text=Satya%20Kodamanchili&fontSize=46&fontColor=ffffff&fontAlignY=42&desc=Lead%20Software%20Engineer%20at%20Freshworks%20%C2%B7%20Agentic%20AI%20%C2%B7%20MCP%20Servers%20%C2%B7%20Orchestration&descSize=17&descAlignY=66" alt="Satya Kodamanchili, Lead Software Engineer at Freshworks" width="100%"/>

[![Field Guide](https://img.shields.io/badge/Field%20Guide-Java%20Engineering-0A66C2?style=flat-square&logo=bookstack&logoColor=white)](https://kssasarma.github.io/java-engineering-field-guide/)
[![Email](https://img.shields.io/badge/Email-kssasarma%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kssasarma@gmail.com)
![Location](https://img.shields.io/badge/Hyderabad%2C%20India-555?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## About

**Lead Software Engineer at Freshworks.** Expert in **agentic AI, MCP servers and agent orchestration.**

I design and build LLM-powered agent systems on the JVM: tool-calling agents, retrieval and matching pipelines, and the backend services around them. My focus is what makes AI features dependable in production: structured outputs, explainable decisions, human review paths, and clean, testable architecture.

**What I work on**

- Agentic AI and multi-step agent orchestration
- MCP servers and tool design for LLM clients
- Agent frameworks and tool calling with Spring AI
- Retrieval and ranking: vector pre-filtering with LLM re-ranking
- Explainability, fairness checks and human-in-the-loop review for AI decisions

The projects below are my personal work.

---

## AI agent projects

### [ResumeAI](https://github.com/kssasarma/ai-job-builder-agent)

**An AI hiring platform.**

A full-stack applicant tracking system where an LLM scores resumes, matches candidates to roles, tailors documents and runs practice interviews. Built to show **how AI decisions can be made accountable**.

```mermaid
flowchart LR
    A["React + TypeScript UI"] --> B["Spring Boot API"]
    B --> C["PostgreSQL + pgvector"]
    B --> D["LLM via Spring AI"]
    B --> E["Vector pre-filter"]
    E --> F["LLM re-rank, top candidates only"]
    F --> G["Interview kit"]
    F --> H["AI decision ledger"]
    H --> I["Human review request"]
```

| Capability | How it works |
|---|---|
| **Resume scoring** | Async ATS scoring with strict JSON output schemas |
| **Candidate matching** | Vector pre-filter, then LLM re-rank on the top candidates only, which keeps cost down |
| **Explainability** | An AI decision ledger answers "why this result?" for every score, match and generated document |
| **Human in the loop** | Any AI result can be flagged for human review |
| **Fairness** | Score-distribution check per job |
| **Interview prep** | Gap-aware mock interviews with AI-scored feedback, plus targeted interview kits for recruiters |
| **Safety in prompts** | Prompts forbid inventing skills or experience the candidate does not have |
| **Real time** | STOMP WebSocket status pushes instead of polling |

`Java 21` `Spring Boot` `Spring AI` `PostgreSQL` `pgvector` `React` `TypeScript` `Docker`

### [agent-builder4j](https://github.com/kssasarma/agent-builder4j)

**A Spring Boot starter for AI agents.**

A small library for building tool-calling agents with **zero-config auto-configuration**. Extend `AbstractAgent`, declare your tools, and the framework runs the LLM and tool loop.

```java
public class SQLAgent extends AbstractAgent {
    public SQLAgent(ChatClient.Builder builder) { super(builder); }

    @Override
    public List<ToolCallback> getTools() {
        return List.of(FunctionToolCallback
            .builder("execute_sql_query", this::executeSql)
            .description("Executes a read-only SQL SELECT query and returns the result")
            .inputType(String.class)
            .build());
    }
}
```

Template Method, Builder and Strategy patterns · tool registry · externalised configuration · SOLID throughout.

`Java` `Spring AI` `Spring Boot`

### [aiClient](https://github.com/kssasarma/aiClient)

**A reusable LLM gateway service.**

A lightweight Spring Boot service: send a system prompt and a user prompt over REST and get the model's answer back, so any application can use an LLM without its own integration.

`Java` `Spring Boot` `REST`

---

## Learning in public

### [Java Engineering Field Guide](https://kssasarma.github.io/java-engineering-field-guide/)

A free guide of **140 concepts across 7 tracks**, taking readers from data structures to AI agents in Java. Every concept has an analogy, when to use it and when not to, side effects, configuration, runnable Java with expected output, a lab and an interview question. [Source](https://github.com/kssasarma/java-engineering-field-guide).

| Track | Coverage |
|---|---|
| Data Structures and Algorithms | Arrays and hashing through graphs, Dijkstra, greedy and dynamic programming |
| Low-Level Design | OOP, UML, SOLID, 13 design patterns, thread safety, machine coding |
| Backend Engineering | HTTP, REST, databases, transactions, auth, Redis, queues, WebSockets, testing |
| Cyber Security | OWASP Top 10, TLS, JWT, OAuth, XSS, CSRF, SSRF, prompt injection |
| DevOps | Linux, Docker, CI/CD, AWS, Terraform, Kubernetes, Helm, observability |
| High-Level Design | Scalability, sharding, CAP, Kafka, microservices, sagas |
| AI Agentic Engineering | LLMs, RAG, tool calling, MCP, agents, guardrails, evals, LoRA |

### Low-level design practice

Machine-coding problems, one repo each: [parking-lot](https://github.com/kssasarma/parking-lot) · [splitwise](https://github.com/kssasarma/splitwise) · [bms-lld](https://github.com/kssasarma/bms-lld) · [ecommerce-ordering-system](https://github.com/kssasarma/ecommerce-ordering-system) · [smart-home-automation-hub](https://github.com/kssasarma/smart-home-automation-hub) · [tictactoe_lld](https://github.com/kssasarma/tictactoe_lld)

---

## Currently learning

- **Go**: [go-basics-practice](https://github.com/kssasarma/go-basics-practice)
- **Kubernetes**: [k8s-voting-app](https://github.com/kssasarma/k8s-voting-app)
- **React**: [my-first-react-project](https://github.com/kssasarma/my-first-react-project), [tic-tac-toe-project](https://github.com/kssasarma/tic-tac-toe-project)

---

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,python,ts,react,postgres,docker,kubernetes,go,git&theme=dark" alt="Tech stack"/>

</div>

| Area | Tools |
|---|---|
| **AI** | Spring AI, LLM tool calling, structured outputs, pgvector, retrieval and re-ranking, prompt design |
| **Backend** | Java 21, Spring Boot, Spring Security (JWT, OAuth2), JPA, Flyway, REST, WebSocket |
| **Data** | PostgreSQL, pgvector, Redis (field guide) |
| **Frontend** | React, TypeScript, Vite, Tailwind |
| **Delivery** | Docker, Docker Compose, Kubernetes basics, Maven |

---

## GitHub activity

<div align="center">

[![Followers](https://img.shields.io/github/followers/kssasarma?style=flat-square&logo=github&label=Followers)](https://github.com/kssasarma?tab=followers)
[![Field Guide updated](https://img.shields.io/github/last-commit/kssasarma/java-engineering-field-guide?style=flat-square&label=Field%20Guide%20updated)](https://github.com/kssasarma/java-engineering-field-guide)
[![agent-builder4j updated](https://img.shields.io/github/last-commit/kssasarma/agent-builder4j?style=flat-square&label=agent-builder4j%20updated)](https://github.com/kssasarma/agent-builder4j)

<img src="https://streak-stats.demolab.com?user=kssasarma&theme=tokyonight&hide_border=true" alt="Contribution streak"/>

<img src="https://ghchart.rshah.org/2c5364/kssasarma" alt="Contribution chart" width="100%"/>

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kssasarma&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&exclude_repo=java-engineering-field-guide&cache_seconds=21600" alt="Top languages"/>

</div>

---

## Contact

Talk to me about agentic AI, MCP servers and orchestration: **kssasarma@gmail.com**.
