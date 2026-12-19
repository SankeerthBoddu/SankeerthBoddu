# Hey, I'm Sankeerth 👋

Platform and data architect, 20+ years. I build the platform layer that makes
enterprise AI safe to run in production — controls, evaluation, and governance —
because I've spent two decades building the data and cloud platforms underneath it.

My background is cloud, platform, data, DevOps/SRE, and security-conscious
delivery across Azure, AWS, and GCP, much of it in regulated financial services:
landing zones, project vending, Terraform and policy-as-code, security controls,
and the operational readiness work that decides whether a system survives contact
with production. The projects below are hands-on proof-of-work around the same
question, applied to AI: what has to be true before this can be measured,
governed, and operated after the demo?

## Current proof of work

**RAGAssure**
Identity-aware contract testing and release assurance for RAG. The `0.1.0` alpha
is available on PyPI and combines normal RAG quality checks with
principal-aware required/forbidden evidence, latency/cost budgets, reports, and
CI release gates.

**Secure Enterprise AI Assistant**
Reference application that makes authorization explicit before generation. The
current public baseline uses employee/manager principals, allowed-only evidence
and citations, and a live RAGAssure CI gate to prove the security boundary
before the stack moves to semantic retrieval, a real model, identity, and
stronger policy controls.

**ha-rustdesk-server**
Home Assistant App for self-hosting RustDesk ID/rendezvous and relay services,
with multi-architecture container builds, checksum verification, security
scanning, and a governed release path. 1,000+ container pulls.

## Product labs

**EditKindly.com**
Single-task AI photo editing with a plan-before-pay review flow: describe one
fix, review the plan, pay $0.99, download the result. The engineering lessons
are in the unglamorous parts — per-edit Stripe payments, refunds, abuse
controls, person-fit review gates, and degrading to a deliverable result
instead of a silent failure.

**LeadRear.com**
On-device boxing coach: camera-based punch counting and round feedback, with
video staying on the device. Counting is experimental and labelled that way —
the accuracy gates decide what the product is allowed to claim.

**ApplyBench.com**
AI-assisted career workflows grounded in a resume and actual job information.
The useful engineering lessons have been around source trust, identity, credits
and AI budgets, rate limits, durable results, recovery/refunds, retention, and
turning model output into an actionable workflow.

I did limited distribution for these product labs, so I do not treat them as
traction stories. Their value in this portfolio is the end-to-end engineering
around the AI feature — not just the prompt or model call.

## Writing

[sankeerth.com](https://sankeerth.com) — a five-part Enterprise AI series
(POC failures, use-case selection, constraints, deployment, evals) and platform
notes.

## What I use

Azure · AWS · GCP · Terraform · Kubernetes · Docker · Python · TypeScript ·
Next.js · FastAPI · Snowflake · Kafka · OpenTelemetry · GitHub Actions

## Certifications

Claude Certified Architect – Professional · Azure AI Engineer Associate ·
Azure Fundamentals · AWS Solutions Architect – Associate · Google Associate
Cloud Engineer · CKA · HashiCorp Terraform Associate · CCSK
(verify on Credly)

## Find me

- [sankeerth.com](https://sankeerth.com)
- [linkedin.com/in/sankeerth](https://www.linkedin.com/in/sankeerth)
