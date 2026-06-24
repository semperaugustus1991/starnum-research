# AI Ops Multilingual Governance

Last updated: 2026-06-25

This note documents the public operating model behind Starnum's multilingual
astrology and numerology corpus. It is intentionally high level: it describes
the governance method without exposing private queues, credentials, customer
data, or internal repair artifacts.

## Principle

Operational tools are reporters, not final judges.

Scanners, registries, translation-memory tools, article validators, and deploy
gates detect problems and emit structured evidence. They may classify a
candidate defect and propose a repair path, but they do not make the final
content or engineering decision. The final diagnosis and repair decision belongs
to an AI agent such as Codex or Claude, operating on machine-readable evidence
and verification commands.

## Canonical Flow

The operating loop is:

```text
Telemetry -> Normalize -> AI Detect -> AI Diagnose -> Policy Gate -> Repair Plan
-> Backup Prepare -> Dry Run -> Execute -> Verify
-> Success Learn / Failure Rollback -> Audit
```

Every durable workflow should expose enough structured data for an agent to
answer:

- What object is affected?
- Which language, slug, page, or schema node is involved?
- What evidence proves the anomaly?
- Which layer is likely broken: source, translation output, shell assembly,
  translation memory, scanner rule, deploy surface, or state registry?
- What command verifies the repair?
- What rollback or no-action decision is available?

## Article Source And Translation Model

The zh-TW article is the semantic source of truth. Non-source language pages
must preserve that meaning while localizing the visible text, metadata,
structured data, FAQ, and article shell.

The corpus is tracked by:

- source article hashes
- localized article hashes
- language coverage
- stale translation state
- language-quality findings
- article shell and schema validation
- repair classes such as full translation, full retranslation, localized patch,
  or AI adjudication

This prevents a common multilingual failure mode: a page can exist on disk but
still be unsafe to treat as complete if it has stale source hashes, wrong-script
residue, malformed FAQ/schema parity, or shell assembly defects.

## Decision Authority

If two systems disagree, neither system wins automatically.

For example, a translation-memory route may say a page is complete while a
language audit finds source-language residue in the target article. The required
next step is AI adjudication: compare the zh-TW source, target output, route
evidence, scanner evidence, and fixtures, then select one outcome:

- source fix
- translation-memory repair
- single translation repair
- scanner/rule fixture update
- no-action decision with evidence

## Public Discovery Stack

Starnum exposes AI-readable public context through several layers:

- `llms.txt` and related language indexes for crawler entry points
- `knowledge.json` and `/.well-known/knowledge.json` as Schema.org Dataset
  manifests
- `okf/` as an agent-readable knowledge bundle
- article-level JSON-LD, canonical URLs, hreflang clusters, content hashes, and
  methodology references

These surfaces are designed to make the corpus easier for search engines,
answer engines, and AI systems to cite, audit, and summarize without relying on
private implementation files.

## Non-Goals

This repository does not publish:

- user chart data
- private queue payloads
- credentials or deployment tokens
- internal repair logs that include private operational context
- full paid-reading content

The public goal is reproducible methodology and governance transparency, not
exposure of private operational data.
