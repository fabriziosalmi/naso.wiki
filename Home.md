# NASO Wiki

Self-hosted breach and dark-web exposure monitoring: ingest leak corpora, correlate identities across them, and triage with a local LLM. Your infrastructure, your data.

The [documentation site](https://fabriziosalmi.github.io/naso/) is the reference, with thirteen guide pages covering architecture, dark recon, the identity hub, the AI co-analyst, deployment, the runbook and more. This wiki is for the decisions you make **before** any of that.

## Pages

- **[Before you ingest anything](Before-You-Ingest)**: the three questions to answer in order, because this tool processes other people's personal data
- **[What you are running](What-You-Are-Running)**: fifteen containers, what each is for, and what the machine needs
- **[From evaluation to production](Evaluation-To-Production)**: the shipped compose file is explicitly not a production configuration. This is what changes
- **[FAQ](FAQ)**

## Reference

[Getting started](https://fabriziosalmi.github.io/naso/guide/) · [Architecture](https://fabriziosalmi.github.io/naso/guide/architecture) · [Deployment](https://fabriziosalmi.github.io/naso/guide/deployment) · [Dark recon](https://fabriziosalmi.github.io/naso/guide/dark-recon) · [Identity hub](https://fabriziosalmi.github.io/naso/guide/identity-hub) · [Runbook](https://fabriziosalmi.github.io/naso/guide/runbook) · [Security guide](https://fabriziosalmi.github.io/naso/guide/security) · [LEGAL.md](https://github.com/fabriziosalmi/naso/blob/main/LEGAL.md) · [SECURITY.md](https://github.com/fabriziosalmi/naso/blob/main/SECURITY.md)

## The one paragraph that matters

NASO holds a searchable database of **other people's leaked credentials and personal data**. That single fact drives everything else: it makes you a data controller with obligations, it makes your deployment a high-value target, and it makes "is this lawful for me to do" a question you answer before installing rather than after.

The project takes this seriously and documents it well: [LEGAL.md](https://github.com/fabriziosalmi/naso/blob/main/LEGAL.md) is a genuine legal notice rather than a disclaimer, and [SECURITY.md](https://github.com/fabriziosalmi/naso/blob/main/SECURITY.md) states operator responsibilities plainly. Read both. [Before you ingest anything](Before-You-Ingest) puts them in the order you need them.
