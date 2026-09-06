# What you are running

`docker compose up` starts fifteen containers. Knowing what each is for makes the resource cost and the exposure surface obvious.

## The services

| Service | Role |
| --- | --- |
| `backend` | The FastAPI application. Publishes **8000** |
| `worker-pipeline` | Celery workers on the per-hit path, concurrency 4 |
| `worker-massive` | Celery workers for bulk dump processing, concurrency 1 |
| `db` | PostgreSQL 15: identities, hits, the audit ledger |
| `redis` | Cache, AI response cache, JWT blacklist |
| `elasticsearch` | Full-text index over the corpora |
| `minio` | Object store: screenshots, dossiers |
| `rabbitmq` | The broker between the API and the workers |
| `jaeger` | OpenTelemetry tracing. Publishes **16686**, **4317**, **4318** |
| `naso-tor-1` to `naso-tor-5` | The Tor cluster for dark-web recon |
| `naso-tor-lb` | HAProxy in front of the Tor nodes |

The two worker pools are deliberate: bulk dump processing runs at concurrency 1 so one large job cannot starve the per-hit path. If ingestion of a big corpus seems slow, that is the design working.

## What the machine needs

Elasticsearch alone wants several gigabytes, PostgreSQL and MinIO grow with your corpora, and five Tor nodes plus HAProxy are small but not free. Treat this as a **server workload**, not something to run alongside your normal desktop work: it is a fifteen-container stack with a search engine and an object store in it.

Disk is the one that surprises people. A breach corpus is stored, indexed and correlated, so the on-disk footprint is a multiple of the raw dump.

If you also run the local LLM on the same machine, add its memory requirement on top. The AI co-analyst talks to an Ollama or LM Studio compatible endpoint, which can be elsewhere.

## Ports that must not be exposed

The compose file publishes:

| Port | What |
| --- | --- |
| `8000` | The API. Put TLS and authentication in front of it |
| `16686` | Jaeger UI. **Traces of a breach-monitoring system** |
| `4317`, `4318` | OTLP ingest |

Plus the MinIO console and RabbitMQ management, which SECURITY.md calls out explicitly.

Jaeger is the one people underestimate. A tracing UI for this application exposes request shapes and operational detail about a system whose whole content is sensitive, with no authentication of its own.

## The Tor cluster deserves its own thought

Dark-web recon runs through five Tor nodes behind HAProxy. Three things follow:

**The control password has a default.** `infrastructure/tor/Dockerfile.tor` ships with `naso-dev`, and it must be overridden in tandem with the worker's `NASO_DARKWEB_TOR_CONTROL_PASSWORD`:

```bash
docker compose build --build-arg TOR_CONTROL_PASSWORD=<strong-pw>
```

A Tor control port with a known password is remote control of your circuits.

**Your traffic is identifiable as yours.** Tor hides where you are, not that you are looking. Recon patterns are observable to the sites you visit.

**Fetching content has legal weight in some jurisdictions**, independent of intent. LEGAL.md's section on prohibited uses and the authorisation requirement applies to recon as much as to scanning. See [Before you ingest anything](Before-You-Ingest).

## Ingestion path

`POST /leaks/ingest/webhook` streams raw data into RabbitMQ with `orjson` and `aio_pika` and returns; the workers do the analysis. The API stays responsive during a large ingest because it is not doing the work.

That also means **a successful webhook response is not a successful ingest**. It means the data was queued. Watch the workers and the queue depth for the actual outcome.

## The audit ledger

The system keeps a tamper-evident audit ledger. For a tool where any operator can look up any person in the corpus, that ledger is the control that makes access accountable rather than merely restricted.

It only works if someone reads it. Decide who, and how often, at deployment time rather than after an incident.
