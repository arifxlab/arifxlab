# Arif Khan

**Backend AI Engineer** · Karachi, Pakistan

I build backend systems that put language models to work: FastAPI and Spring Boot services, PostgreSQL and pgvector for data and retrieval, and Celery with Redis for slow jobs that should not block an API.

[LinkedIn](https://www.linkedin.com/in/arifkhan-backend-ai/) · [Portfolio](https://engineering-portfolio-liard.vercel.app/) · Open to **Backend AI Engineer**, **AI Engineer** and **Backend Software Engineer** roles

## What I focus on

- **Making AI output safe to use.** Validate it at the boundary, and put deterministic rules between a model's answer and a decision.
- **Keeping slow work off the request path.** Queue it, track its state, and make failures visible.
- **Handling untrusted input and failing dependencies.** Rate limits, tenant scoping, fallbacks, and side effects that cannot break the main operation.

## Selected projects

| Project | What it shows | Built with |
|---|---|---|
| **[EmbedLead](https://github.com/arifxlab/EmbedLead)** | Multi-tenant lead capture through an embeddable widget. Handles public traffic with rate limiting, spam protection and geolocation fallback. 21 tests. *FlyRank AI capstone.* | FastAPI, PostgreSQL, Redis, Celery |
| **[Image Relevance](https://github.com/arifxlab/ImageRelevance)** | Matches images to articles with vector search, then rejects lookalikes with a rule-based guard and human review. 144 tests. Model providers are interfaces for now. | FastAPI, pgvector, Celery, Redis |
| **[TaskForge-AI](https://github.com/arifxlab/TaskForge-AI)** | Runs Gemini calls as background jobs, with status and errors stored in PostgreSQL. | FastAPI, Celery, Redis, Gemini |
| **[TrustMesh-AI](https://github.com/arifxlab/TrustMesh-AI)** | JWT authentication, organizations and role-based access: the groundwork for a planned AI knowledge platform. 81 tests. | FastAPI, PostgreSQL, SQLAlchemy |
| **[ReportForge](https://github.com/arifxlab/reportforge)** | Sales reporting with SQL aggregation, Redis caching and PDF export. | FastAPI, PostgreSQL, Redis |
| **[AquaGrid Core](https://github.com/arifxlab/aquagrid-core)** | Water zone management API with JWT security and consistent error handling. | Java 21, Spring Boot, PostgreSQL |

Each README lists what works, how it was tested, and what is still missing.

## Tools I use

| | |
|---|---|
| **Backend** | Python, FastAPI, Java, Spring Boot, REST API design |
| **Data** | PostgreSQL, pgvector, SQLAlchemy, Alembic, Redis |
| **AI** | LLM APIs, embeddings, vector search, structured output validation |
| **Async and delivery** | Celery, Docker Compose, pytest, Ruff, mypy |

## Experience

**Backend AI Engineering Intern, FlyRank AI** · July 1 – September 1, 2026

Completed 34 assignments and 449+ documented program hours. My capstone, [EmbedLead](https://github.com/arifxlab/EmbedLead), was reviewed and accepted.

## Education

**BSc in Computer Software Engineering**, Iqra University
