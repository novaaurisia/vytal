# Vytal — Technology Decisions

Decisions made during architecture review (April 2026). Each section captures what was chosen, what was rejected, and why.

---

## 1. Backend Framework: FastAPI + SQLAlchemy 2.0 + Alembic

**Chosen:** FastAPI with SQLAlchemy 2.0 ORM and Alembic migrations

**Rejected:** Django + DRF, Django Ninja

**Rationale:**
- Vytal is an API-first platform (REST/GraphQL to Next.js and Flutter frontends). Django's template engine, form handling, and built-in auth views are unused weight.
- SQLAlchemy 2.0 is a stronger ORM for Vytal's query patterns: complex time-series joins, statistical aggregations across sessions, and TimescaleDB-specific operations (time_bucket, continuous aggregates). Django ORM requires `.raw()` SQL for these.
- SQLAlchemy 2.0 has first-class async support. Django's ORM is still fundamentally synchronous, which matters for WebSocket biometric streams and streaming AI chat responses.
- Pydantic models (FastAPI's native schema layer) map directly to the structured JSON metrics the deterministic model produces. One class serves as validation, serialization, and documentation. Django requires separate models + serializers.
- Alembic with `--autogenerate` handles migration auto-detection for column additions, removals, type changes, indexes, and foreign keys. CI check (`alembic check`) enforces model-migration sync.
- FastAPI's auto-generated OpenAPI docs are superior and important for the Sport Module Plugin Interface.
- Django Ninja was considered as a hybrid (Django ORM + Pydantic APIs) but rejected: ~5K GitHub stars, maintained primarily by one developer, no public large-scale production case studies. Too risky for a platform handling biometric data of minors.

**Migration discipline:**
- Every model change: `alembic revision --autogenerate -m "description"`
- Review generated migration before applying
- CI check: `alembic check` fails if models are out of sync
- Data migrations written explicitly

---

## 2. Deployment: ECS Fargate + EC2 GPU Workers

**Chosen:** AWS ECS with Fargate for CPU services, EC2 with GPU instances for video processing

**Rejected:** Kubernetes (too much operational overhead for team size), Docker Compose on bare metal (insufficient orchestration), raw EC2 with manual management

**Rationale:**
- ECS Fargate is the middle ground: no cluster management, native auto-scaling, health checks, rolling deploys, and tight AWS integration (S3, CloudWatch, ECR, ALB) — without the Kubernetes operational tax.
- A 3-4 person dev team cannot afford to spend 30-40% of their time on K8s infrastructure. ECS is operationally simpler while still providing proper container orchestration.
- Fargate does not support GPU instances, so video processing workers run on ECS with EC2 launch type using g4dn.xlarge (NVIDIA T4) instances. These can use spot pricing since video processing is interruptible and retry-safe.
- ECS scales from launch to 1000+ players without re-architecting. Migration to K8s only if multi-cloud becomes a hard requirement.

**Service layout:**

| Service | Compute | Scaling |
|---|---|---|
| Core API (FastAPI) | ECS Fargate | Target-tracking on request count |
| Biometric sync workers | ECS Fargate | Scheduled tasks (Celery Beat equivalent) |
| Alert engine | ECS Fargate | Always-on, single task |
| AI service | ECS Fargate | Target-tracking on request count |
| Video processing workers | ECS EC2 (GPU) | Queue-depth scaling (SQS) |

---

## 3. Application Architecture: Modular Monolith

**Chosen:** Single deployable FastAPI application with clean internal module boundaries

**Rejected:** Microservices from day one

**Rationale:**
- The system design document described 7+ microservices. For a 3-4 person team, this is premature — the operational overhead of inter-service communication, distributed tracing, independent deployments, and cross-service debugging outweighs the benefits at this scale.
- A modular monolith with well-defined module interfaces (players, biometrics, video, alerts, AI, progression, coaching) provides the same logical separation without the infrastructure cost.
- The only service that naturally separates early is video processing (GPU-bound, queue-driven, independently scalable). This runs as a separate worker from the start.
- Module boundaries are enforced by convention: each module has its own router, service, schemas, and accesses other modules only through their service layer — never by importing models directly.
- Extraction to microservices is possible later when specific modules need independent scaling, but the modular monolith is the right starting point.

---

## 4. Task Queue: Dramatiq + Redis

**Chosen:** Dramatiq with Redis as message broker

**Rejected:** Celery + Redis

**Rationale:**
- Celery has known operational pain at scale: silent task drops, memory leaks in long-running workers, poor built-in observability, and complex broker connection recovery.
- Dramatiq is simpler, more reliable, and has better error handling and retry semantics out of the box.
- Redis is kept as the broker — it's also used as a caching layer and for pub/sub (real-time updates).
- For scheduled tasks (biometric sync polling), APScheduler or Dramatiq's periodic tasks are sufficient. No need for Celery Beat's complexity.
- For the video processing pipeline specifically, SQS is used as the queue (natural fit with ECS auto-scaling on queue depth).

---

## 5. LLM Strategy: Three-Tier with Templates for Tier 1

**Chosen:** Three-tier LLM routing via LiteLLM, with string templates for critical alerts

**Rationale:**
- The three-tier strategy (alerts, chat, deep analysis) is kept because the routing logic is simple (use-case-based, not complexity-based) and LiteLLM makes model switching a config change. Building this now avoids a painful retrofit.
- Tier 1 modification: critical alerts use string templates (faster, free, more reliable), not LLMs. Info-level alerts use a cheap fast model (Haiku-class) via API.
- No local model hosting (Ollama/Llama). The operational overhead of GPU memory contention with video processing, model updates, and inference reliability is not justified. All LLM inference goes through cloud APIs via LiteLLM.

| Tier | Use Case | Model | Approach |
|---|---|---|---|
| Tier 1 | Critical alerts | None (templates) | String formatting with deterministic model data |
| Tier 1 | Info alerts | Claude Haiku / cheap API | Low-cost API call via LiteLLM |
| Tier 2 | Chat Q&A | Claude Sonnet | Standard API call via LiteLLM |
| Tier 3 | Reports, deep analysis | Claude Opus | Standard API call via LiteLLM |

---

## 6. Pose Estimation: YOLO26-Pose Primary, MediaPipe Later

**Chosen:** YOLO26-Pose as the only model at launch. MediaPipe BlazePose added in Phase 3.

**Rejected:** Four-model strategy (YOLO26 + RTMPose + MediaPipe + ViTPose) from day one

**Rationale:**
- Four pose estimation models means four pre/post-processing pipelines, four keypoint mapping layers, and four sets of model-specific edge cases. This is unjustified complexity at launch.
- YOLO26-Pose handles multi-person detection, runs at 30+ FPS on a T4 GPU, and has sufficient accuracy (up to 71.6% AP) for cricket analysis.
- MediaPipe BlazePose is the only model that provides genuinely different data: 33 keypoints (vs 17), 3D depth estimation, and finger/foot tracking. Added in Phase 3 for detailed single-person batting analysis.
- RTMPose (dense scenes with 10+ people) solves a problem that doesn't exist in cricket nets. Add only if validated by real usage.
- ViTPose (offline reprocessing) is premature optimization. Reprocessing can use the same YOLO26 model with updated weights.

---

## 7. Frontend: Next.js (Web) + Flutter (Mobile)

**Chosen:** Next.js 14+ for web dashboard, Flutter for mobile app

**Rationale:**
- Next.js: SSR for dashboards, API routes, TypeScript, component ecosystem. Standard choice, no debate needed.
- Flutter over React Native: superior rendering performance for data visualization (charts, skeleton overlays on video), better animation support, higher single-codebase quality. The backend is Python — there is no "team already knows JS" argument for React Native.
- This is a firm choice, not a "React Native or Flutter" hedge. Pick one and commit.

---

## 8. Auth: Auth0

**Chosen:** Auth0 for authentication and authorization

**Rejected:** Keycloak (self-hosted), Clerk

**Rationale:**
- The platform processes biometric data of minors under COPPA, DPDP Act, and GDPR. Do not self-host auth at launch — the compliance burden is too high.
- Auth0 provides: OAuth2/OIDC, RBAC, parental consent workflow support, MFA, and compliance certifications (SOC 2, GDPR, HIPAA).
- Keycloak is a fallback if data residency requirements force self-hosting (India deployments). Migrate only when there is dedicated DevOps capacity and a legal requirement.

---

## 9. Observability Stack

**Chosen:** Prometheus + Grafana + Loki + Sentry

| Tool | Purpose |
|---|---|
| Prometheus | Infrastructure and application metrics |
| Grafana | Dashboards and alerting |
| Loki | Log aggregation (pairs with Grafana) |
| Sentry | Error tracking and performance monitoring |

**Missing from original doc:** Structured logging, error tracking, and APM were not specified. These are essential for debugging biometric sync failures, video processing errors, and AI grounding issues in production.

---

## 10. Database: PostgreSQL 16 + TimescaleDB

**Unchanged from original doc.** This is the right choice:
- PostgreSQL for relational data (players, coaches, academies, sessions, interventions)
- TimescaleDB extension for time-series biometric data (hypertables, compression, continuous aggregates, time_bucket queries)
- JSONB columns for flexible metric schemas that evolve across phases
- Single database engine reduces operational complexity

---

## 11. Object Storage: S3 / MinIO

**Unchanged from original doc.**
- S3 for production (ECS integration, CloudFront CDN for video delivery)
- MinIO for local development (S3-compatible API)
- Used for: raw video files, skeleton/pose data (Parquet), exported reports

---

## 12. Real-Time: FastAPI Native WebSockets

**Chosen:** FastAPI's built-in WebSocket support

**Rejected:** Socket.IO

**Rationale:**
- Socket.IO adds an unnecessary abstraction layer. FastAPI handles WebSocket connections natively via Starlette.
- For the scale of real-time needs (biometric stream updates, readiness dashboard, AI chat streaming), native WebSockets are sufficient.
- If broadcast/fan-out becomes a bottleneck at scale, add Centrifugo as a dedicated real-time server rather than Socket.IO.

---

## 13. Other Tools

| Tool | Purpose | Rationale |
|---|---|---|
| Prefect | Data pipeline orchestration | For video reprocessing batches and biometric backfill jobs. Python-native, lighter than Airflow. |
| PostHog | Feature flags + product analytics | Safe rollout to real academies with real minors. Also provides usage analytics. |
| CloudFront / Bunny CDN | Video delivery | Coaches reviewing sessions need fast playback, not direct S3 pulls. |
| ONNX Runtime | ML model serving | Standardized model format, GPU inference, model versioning. Skip TorchServe. |
