# FAQ

### Can I look up anyone I want?

Technically yes, which is exactly why [LEGAL.md](https://github.com/fabriziosalmi/naso/blob/main/LEGAL.md) exists. The intended use is your own organisation's exposure, systems you operate, engagements with written authorisation, research under an ethics framework, or CERT work within its mandate. Looking up individuals outside that is the prohibited-use list, and in most jurisdictions parts of it are criminal.

### I found a working password in a corpus. Can I test it?

No. Quoting the legal notice: **finding a password does not entitle you to use it.** Accessing a system with credentials from a breach is unauthorised access, in the same way it would be with credentials obtained any other way. Authorisation must be specific, written and current.

### Does the AGPL licence let me do what I want with it?

The licence gives you the software freedoms it gives you, and the acceptable-use section is explicitly **not** additional terms on top of it. What the licence does not do is make an unlawful act lawful, or shield you from criminal or civil liability. Those are separate questions from software licensing.

### Am I the data controller?

If you ingest a breach corpus, you are processing personal data of people who never heard of you. Under GDPR and equivalents that comes with a lawful basis to establish, a retention period to justify, access to control, and usually a DPIA. See [Before you ingest anything](Before-You-Ingest).

### How much machine does it need?

Fifteen containers including Elasticsearch, PostgreSQL, MinIO, RabbitMQ and a five-node Tor cluster. Treat it as a server workload. Disk is the constraint that surprises people: a corpus is stored, indexed and correlated, so the footprint is a multiple of the raw dump. See [What you are running](What-You-Are-Running).

### Can I run the LLM elsewhere?

Yes. The AI co-analyst talks to an Ollama or LM Studio compatible endpoint over SSE, so it can live on another machine. Answers are cached in Redis under a key that includes the tenant id, so nothing leaks between tenants.

### Is the shipped docker-compose good enough for production?

No, and the project says so rather than leaving you to find out. It mounts generated secrets from a local directory and publishes management ports. See [From evaluation to production](Evaluation-To-Production).

### The ingest webhook returned 200 but nothing appeared

The webhook queues to RabbitMQ and returns; the workers do the analysis. A 200 means accepted, not processed. Check the queue depth and the worker logs. Bulk dumps run on `worker-massive` at concurrency 1 by design, so a large corpus takes a while and does not starve the per-hit path.

### Why five Tor nodes?

Throughput and resilience for dark-web recon, behind HAProxy. Before using them, change the control password: the image defaults to `naso-dev` and must be rebuilt with your own, matched by the worker's `NASO_DARKWEB_TOR_CONTROL_PASSWORD`.

### Does Tor make my recon anonymous?

It hides where you are, not that someone is looking. Traffic patterns remain observable to the sites you visit, and in some jurisdictions fetching certain content carries legal weight independent of your intent.

### Someone needs to be deleted from the database

Plan for this before it happens rather than after. An erasure request against a breach corpus is a real scenario, and how you answer it depends on the lawful basis and scope you established at the start. It is one of the reasons that decision belongs before the install.

### How do I report a vulnerability?

Through [SECURITY.md](https://github.com/fabriziosalmi/naso/blob/main/SECURITY.md), which documents the process, what to expect and a safe-harbour statement. Not in a public issue.
