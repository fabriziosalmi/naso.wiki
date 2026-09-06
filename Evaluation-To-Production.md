# From evaluation to production

The README and SECURITY.md both say it: **the shipped `docker-compose.yml` is a development and evaluation baseline, not a production configuration.** This page is what that means in practice.

## Secrets

`make bootstrap` generates `.secrets-mock/` and renders `.env` with matching values. That directory is written as 0755 with 0444 files, mirroring how Docker mounts real secrets so that a `cap_drop: ALL` container, which has no `CAP_DAC_OVERRIDE` and therefore cannot ignore file permissions, can read them regardless of which host user created them.

That is correct for development credentials on your own machine, and it is **not a production secret store**. In production, mount real Docker secrets or a secret manager at `/run/secrets`.

Never reuse the values from `.env.example`. Generate your own:

```bash
python cli/generate_secrets.py
```

There is one documented exception worth knowing rather than rediscovering: Elasticsearch takes its password from `.env` rather than a 0600 secret file, because satisfying both constraints on one shared directory was not possible. The reasoning is in a comment in `docker-compose.yml`.

## TLS and cookies

```bash
NASO_COOKIE_SECURE=true
```

and terminate TLS in front of the API. Setting the flag without HTTPS breaks the session; serving HTTPS without the flag leaves the cookie unmarked. Both together, or neither.

## CORS

Restrict `ALLOWED_CORS_ORIGINS` to the real frontend origin. A permissive value on an application holding breach data means any page a user visits can attempt requests against it with their session.

## Management ports

Keep Jaeger (`16686`), the MinIO console and RabbitMQ management **off any untrusted network**. They have no authentication worth the name in this configuration and each of them is a window into the system.

The simplest correct answer is to publish nothing but the API, behind a reverse proxy, and reach the rest through an SSH tunnel or a private network when you need them.

## The Tor control password

Rebuild the Tor images with your own:

```bash
docker compose build --build-arg TOR_CONTROL_PASSWORD=<strong-pw>
```

and set the worker's `NASO_DARKWEB_TOR_CONTROL_PASSWORD` to the same value. The default is `naso-dev`. These two must change together.

## What is already hardened

Worth knowing so you do not redo it:

- API and worker containers run as **uid 10001**, `cap_drop: ALL`, `no-new-privileges:true`, **read-only root filesystem**
- JWT signing keys are mounted as files under `/run/secrets` and **never appear in the environment**
- Sessions are **EdDSA (Ed25519)** with `iss`, `aud` and `nbf` verified on every decode
- **Redis JTI blacklisting** gives immediate revocation, so a compromised session can be killed rather than waiting for expiry
- The AI response cache is keyed on a SHA-256 over the conversation **and the tenant id**, so no cache entry can be shared across tenants

That is a stronger baseline than most self-hosted stacks start from. The gap between it and production is configuration, not architecture.

## A deployment checklist

1. Own secrets generated, real secret store mounted at `/run/secrets`
2. `NASO_COOKIE_SECURE=true`, TLS terminated in front
3. `ALLOWED_CORS_ORIGINS` restricted to the real origin
4. Only the API published; Jaeger, MinIO console and RabbitMQ management unreachable
5. Tor control password rebuilt and matched in the worker
6. Backups encrypted, and treated as being as sensitive as the database
7. Individual accounts, never shared, and someone who actually reads the audit ledger
8. [Before you ingest anything](Before-You-Ingest) answered, in writing, before real data
