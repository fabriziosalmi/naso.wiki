# Before you ingest anything

Three questions, in this order. The first two are not about software.

## 1. Is this lawful for you, for this target?

[LEGAL.md](https://github.com/fabriziosalmi/naso/blob/main/LEGAL.md) is the authority and it is worth reading in full. The short version of what it says NASO is for:

- monitoring **your own organisation's** exposure in breach corpora
- incident response and forensics on systems **you operate**
- red team and penetration testing **with written authorisation from the system owner**
- academic and security research under an ethics and legal framework
- threat intelligence work by a CERT or CSIRT within its mandate

And the line that catches people, quoted because it is the whole point:

> **finding a password does not entitle you to use it**

In most jurisdictions, accessing a system with credentials found in a breach corpus is a criminal offence, exactly as it would be with credentials found any other way. So is probing infrastructure you are not authorised in writing to test. Authorisation has to be **specific, written and current**: a past engagement, an unread bug bounty policy, or an assumption that a target will not mind, are none of them authorisation.

The prohibited uses are equally explicit: no stalking, doxing or surveillance of individuals; no targeting journalists, activists, dissidents or minority groups; no profiling for advertising, credit, insurance or employment screening without a lawful basis; no credential stuffing, extortion or resale of breach data.

One legally interesting detail worth understanding: those restrictions are **not additional terms on top of the AGPL**. The licence's freedoms are intact. They are a statement of intent by the authors and a warning that the licence does not shield you from criminal or civil liability. Nothing in a software licence makes an unlawful act lawful.

## 2. Are you ready to be the data controller?

Under GDPR and its equivalents, ingesting a breach corpus means **processing the personal data of people who never heard of you**, did not consent, and cannot easily be informed. That is a processing activity with obligations, not a technical operation.

At minimum, before real data, you should be able to answer:

- **What is my lawful basis?** Legitimate interest is the usual answer for defensive monitoring of your own organisation, and it needs to be assessed and written down, not assumed
- **What is the scope?** Monitoring your own domains is a narrow, defensible purpose. Ingesting a corpus wholesale and correlating everyone in it is a different activity with a different answer
- **How long do I keep it?** Breach data does not become less sensitive with age, and indefinite retention is difficult to justify
- **Who can query it?** Every operator with access can look up any person in the corpus. That is the capability you are creating
- **What happens on a subject access or erasure request?**
- **Have I done a DPIA?** For large-scale processing of this category of data, the answer is usually that you must

Section 4 of LEGAL.md covers this ground. If your organisation has a DPO or legal counsel, this is the conversation to have before the install, not after the first dump is indexed.

## 3. Can you protect it?

You are about to build a searchable, correlated index of leaked credentials and identities. **That is a more attractive target than most of what it is protecting.** An attacker who reaches it gets a curated, deduplicated, enriched version of what would otherwise take them weeks to assemble.

So the deployment is not an implementation detail:

- It must not be reachable from an untrusted network
- Access must be individual and auditable, never a shared account
- The management ports must not be exposed. [What you are running](What-You-Are-Running) lists which ones
- Backups of this database are as sensitive as the database, and they leave the machine

The good news is that the project is built for this: containers run as uid 10001 with all capabilities dropped, `no-new-privileges`, a read-only root filesystem, JWT signing keys mounted as files rather than environment variables, Ed25519 sessions with issuer, audience and not-before verified on every decode, and Redis JTI blacklisting for immediate revocation.

But the shipped compose file is a development baseline. See [From evaluation to production](Evaluation-To-Production).

## A reasonable first step

Evaluate it against **your own domains only**, on a machine that is not exposed, with the demo or a small corpus you are entitled to hold. That answers "does this tool do what I need" without any of the three questions above becoming urgent.

Scope creep in this category of tool is not a productivity problem: it is how a defensive deployment becomes a surveillance database.
