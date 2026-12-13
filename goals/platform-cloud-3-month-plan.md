# Senior → Principal Platform & Cloud Engineering: 3-Month Plan

**Goal:** Build verifiable, public Principal-level proof in platform, cloud, and distributed systems over 90 days.

**Scope:** This roadmap targets cross-system reliability, multi-tenant control planes, and high-signal open-source engineering anchored in existing strengths: Go, C#/.NET Core, TypeScript/Node.js, Kafka, RabbitMQ, Redis, MongoDB, multi-tenant quotas and throttling, batched storage services, observability, and Model Context Protocol (MCP) tooling. Low-signal documentation edits, unbenchmarked prototypes, and sprawling side projects stay out of scope.

**Baseline date:** `2026-12-13` (live repository star counts and recent push dates checked via the GitHub API on that date).

---

## Principal-level contribution bar

Senior engineers ship reliable services inside one team boundary. Principal engineers define **cross-system contracts and failure boundaries**: multi-tenant isolation, backpressure (slowing producers before queues or memory collapse), observability guardrails, and reusable primitives that cut latency, outage blast radius, or cloud cost across teams.

| Signal level | What to target | What to skip |
|---|---|---|
| **Principal-grade** | Concurrency race fixes, failure behavior under load, quota or backpressure edge cases, deterministic fault-injection tests, benchmarked CPU or memory optimizations, and focused RFCs (Request for Comments—written design proposals aligned with maintainers before coding) | Typo fixes, README touch-ups, dependency version bumps without risk analysis, and unmeasured refactors |

---

## Track 1: Upstream open-source contributions

Focus on **one primary Cloud Native Computing Foundation (CNCF) infrastructure repository** and **one secondary MCP SDK repository** for the full 90 days so maintainers recognize your reviews and PRs.

| Repository | Stack & scale (`2026-12-13`) | Why it matches your profile | Principal-grade PR targets |
|---|---|---|---|
| [dapr/dapr](https://github.com/dapr/dapr) | Go · ★26.2k · CNCF Graduated | Directly extends your Celigo sync engine and [pKalaga/tinkerbox](https://github.com/pKalaga/tinkerbox) Resilience Kit (circuit breakers, retries, Kafka/RabbitMQ pub-sub, Redis/MongoDB state stores) | Resiliency policy bugs under partial downstream failure, pub-sub backpressure or dead-letter queue fixes, deterministic fault-injection tests |
| [open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) | Go · ★5.1k · CNCF | Extends your Kusto observability and Go background into the standard cloud telemetry pipeline | Batch-processor memory or backpressure fixes, metric cardinality limits (capping runaway label combinations so cloud costs stay bounded), exporter retry benchmarks |
| [open-telemetry/opentelemetry-dotnet](https://github.com/open-telemetry/opentelemetry-dotnet) | C# · ★3.8k · CNCF | Pairs C#/.NET Core production depth with distributed tracing and metrics instrumentation | Allocation-free hot-path improvements with benchmarks, exporter shutdown and flush edge cases, diagnostic test hardening |
| [kedacore/keda](https://github.com/kedacore/keda) | Go · ★10.8k · CNCF Graduated | Showcases event-driven Kubernetes autoscaling on Kafka, RabbitMQ, and cloud queues | Lag-scaler cooldown and flapping edge cases, authentication and retry hardening, concurrency tests |
| [envoyproxy/gateway](https://github.com/envoyproxy/gateway) | Go · ★3.2k · CNCF | Directly showcases Kubernetes Gateway API multi-tenant rate limiting and traffic policies | Per-tenant quota conformance tests, degraded-mode rate-limit handling, control-plane translation edge cases |
| [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) | Go · ★5.5k · Official SDK | Leverages rare production SharePoint MCP depth in Go | OAuth permission-scoping middleware, transport cancellation and reconnect reliability, batched tool-call benchmarks |
| [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) | C# · ★4.7k · Official SDK | Fastest route to recognized external authority given C#/.NET Core and SharePoint MCP production work | Least-privilege auth handlers, cancellation and timeout reliability, cross-transport conformance tests |

**Recommended pairing:** Pair **one CNCF infrastructure repository** (`dapr/dapr` or `open-telemetry/opentelemetry-collector-contrib`) for unmistakable cloud-platform credibility with **one MCP SDK** (`modelcontextprotocol/csharp-sdk` or `modelcontextprotocol/go-sdk`) where you hold an immediate production edge.

---

## Track 2: Marquee self-authored projects

Ship **one** project to production-grade rigor in 90 days rather than three half-finished prototypes. A single deployable system backed by an Architecture Decision Record (ADR—a concise document capturing tradeoffs and rejected alternatives), fault-injection tests, and reproducible p95/p99 load benchmarks demonstrates Principal judgment.

### Option A: `quota-plane` — Multi-Tenant Cloud Rate-Limiter & Fair-Queuing Proxy

- **Stack:** Go, Redis, OpenTelemetry, HTTP/gRPC middleware.
- **Career signal:** Elevates your Microsoft tenant-quota experience and [pKalaga/tinkerbox](https://github.com/pKalaga/tinkerbox) Token Bucket and Resilience Kit into a runnable cloud control plane.
- **Core scope:**
  - Enforce per-tenant token-bucket and concurrency limits with hot-reloaded quota rules.
  - Isolate noisy neighbors with weighted fair queuing so one high-volume tenant cannot starve others.
  - Handle Redis outages explicitly with a local fallback mode and configurable fail-open or fail-closed policy.
  - Emit OpenTelemetry metrics and traces with bounded label cardinality.
- **Verification bar:** Reproducible load and chaos test suite (Redis partition, slow downstream, bursty tenant) publishing measured p50, p95, and p99 added proxy latency in the README.

### Option B: `mcp-guard` — Permission-Scoped Enterprise MCP Gateway

- **Stack:** Go or C#/.NET Core, OpenTelemetry.
- **Career signal:** Connects Platform and Cloud Engineering with enterprise AI infrastructure—a reliability and security boundary most cloud organizations are actively staffing Principal engineers to own.
- **Core scope:**
  - Run as a reverse proxy in front of MCP servers enforcing OAuth on-behalf-of (OBO, forwarding the caller's delegated permissions rather than a broad service token) least-privilege scopes.
  - Enforce per-tenant tool-call quotas and request coalescing (merging duplicate concurrent downstream reads into one call).
  - Gate mutating tool calls behind explicit human-approval hooks and emit structured audit logs.
- **Verification bar:** Automated failure, permission-boundary, and concurrency test suite plus measured latency overhead and read-coalescing savings under concurrent load.

---

## 90-day execution milestones

### Month 1 (Days 1–30): First merged signal & design foundation

- [ ] Select one primary CNCF repository and one secondary MCP SDK repository; run both test suites locally.
- [ ] Triage 3–5 open reliability, concurrency, or backpressure issues and comment with concrete reproductions.
- [ ] Land 1–2 non-trivial merged PRs backed by deterministic regression tests.
- [ ] Pick one marquee project (`quota-plane` or `mcp-guard`), publish a 1-page ADR documenting tradeoffs and rejected options, and ship the core request path with GitHub Actions CI.

### Month 2 (Days 31–60): Cross-cutting depth & maintainer trust

- [ ] Author 1 focused upstream RFC or multi-file reliability/performance PR backed by before-and-after benchmarks or CPU/memory profiles.
- [ ] Review 3–5 community PRs in your primary upstream repository to build maintainer trust.
- [ ] Ship v1 of your marquee project with deterministic fault-injection tests (network partition, backend outage, slow downstream).
- [ ] Run a reproducible load test and publish p50/p95/p99 latency and resource numbers in the repository README.

### Month 3 (Days 61–90): External authority & portfolio upgrade

- [ ] Land 1 signature upstream PR (release-note-worthy reliability fix, resiliency capability, or benchmarked performance improvement).
- [ ] Publish 2 engineering notes on [pkalaga.github.io/#notes](https://pkalaga.github.io/#notes):
  - One dissecting an upstream cloud failure mode you diagnosed and fixed.
  - One sharing chaos-test findings and latency tradeoffs from your marquee project.
- [ ] Update `#projects`, `#oss`, and `/resume/` on [pkalaga.github.io](https://pkalaga.github.io/) with measured outcomes and merged PR links.

---

## Day 90 exit criteria

1. **Upstream impact:** At least 3 merged non-trivial PRs (each with tests or benchmarks) plus 1 accepted RFC or multi-file reliability/performance contribution across your chosen repositories.
2. **Marquee artifact:** 1 public repository (`quota-plane` or `mcp-guard`) with a written ADR, passing CI, deterministic chaos tests, and reproducible p95/p99 benchmark data.
3. **Public narrative:** 2 technical engineering notes live on [pkalaga.github.io/#notes](https://pkalaga.github.io/#notes) and updated Platform & Cloud resume highlights reflecting measured results.
