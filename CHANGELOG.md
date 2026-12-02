# Changelog

## v0.2.5 — 2026-12-01

- **Licence grants are signed with a new key; Pro needs Pylae 0.2.5 or later.**
- **The placeholder CVE feed is gone.** Earlier versions shipped a placeholder
  list, matched by server name alone — all but one of its entries named an
  advisory that does not exist or that concerns other software. 0.2.5 ships
  none.
- **Opt-in telemetry sent without a licence key is stored under a random key
  for each snapshot**, without your IP address or anything derived from it.

## v0.2.4 — 2026-11-12

- **`pylae compact` reclaims disk**, with a sealed receipt of what it freed.
- **A webhook key resolves escalations** — approvals and rejections carry their
  token.
- **Saved policy changes take effect without a restart.**
- **A contract's version history is a Pro feature**, as a policy's is.
- **Signed reports download exactly as they were signed.**
- **The bundled OpenSSL moves past eight advisories.**

## v0.2.3 — 2026-11-05

- **What the live proxy observes is sealed into the chain and alerted on.**

## v0.2.2 — 2026-10-19

- **`pylae start --wait-for-lease`** — nodes coordinate on one chain: a node
  waits for the chain writer, a crashed owner is replaced at once, and the
  handover is sealed into the chain.
- **The control plane answers from the start of boot**, and a planned stop
  drains.
- **Every boot digests the `pylae.yaml` it read.**

## v0.2.1 — 2026-09-29

- **Agent management commands** — `pylae agent add`, `list`, and `remove`.
- **Licence-key rotation** — `pylae license rotate` and `pylae license status`.
- **Email and Slack alerts** for system events.
- **`pylae init` ships a starter policy.**
- **The published container image** can be reached by an agent and can hold a
  Pro identity.
- **The evidence format is specified for conformance**, and the release
  archives and the container carry `THIRD-PARTY-NOTICES.md`.

## v0.2.0 — 2026-07-23

This release introduces the Intelligence layer — actionable recommendations
with one-click apply, preview simulation, and signed provenance — plus portable
audit-chain evidence export, offline license resilience, an in-place Free→Pro
upgrade path, and a set of durability guarantees that make operator state
(emergency stops, security posture, and the exact configuration behind every
decision) survive restarts and storage outages. The schema gains additive
tables only; migrations run automatically on first boot, and existing sealed
reports and chains continue to verify without changes.

### Added

- **Intelligence Insights** (new dashboard page): the engine analyzes traffic,
  configuration, and contracts and surfaces recommendations across four
  categories — configuration warnings, security posture, policy suggestions,
  and contract intelligence — with severity and category filters, collapsible
  evidence, and dismissal. Recommendations range from unprotected destructive
  tools and repetitive automation patterns to contract drift, unused contract
  grants, and cost-ceiling suggestions.
- **Apply with preview** (Pro): applicable recommendations can generate policy
  and contract drafts. A preview simulates the impact against recorded traffic
  before anything is written; applied drafts are created disabled for operator
  review, and every apply is recorded as a signed audit-chain event.
- **Provenance**: policy and contract detail views show whether an entity was
  created by an operator or by an applied recommendation, verified against the
  signed audit-chain event — a claim without its backing signed event is
  labeled as unverified, never presented as proof.
- **Health score**: new intelligence-backlog component reflecting open
  recommendations, weighted by severity (eight components total).
- **`pylae chain export`**: writes a portable evidence bundle on every tier —
  all leaf kinds and sealed blocks as JSONL, identity metadata, a human-readable
  report, and a SHA-256 manifest. Two verification levels: structural (always,
  no key material required) and attribution (when key material is available;
  anything non-derivable is reported as a skip, never a failure).
- **Offline license boots**: a successful validation persists a signed grant
  that is honored across server outages within a configurable grace window
  (`license_grace_days`, 1–90, default 14) after independent local
  verification. Definitive server rejections take effect immediately and are
  never bridged by grace.
- **In-place Free→Pro upgrade**: activating a license on an existing deployment
  no longer requires a fresh database. The chain identity transition is
  executed at boot, recorded as a signed event, and verification is
  regime-aware end to end — history from both eras verifies across the pivot.
- **Configuration archive**: rule manifests, the effective rule set in force,
  and the vulnerability feed are stored content-addressed and append-only, so
  every configuration hash the audit chain references resolves to durable,
  reproducible content. The evidence bundle carries the archive, and its report
  includes a resolution check.
- **`pylae mcp-echo`**: a minimal embedded MCP server used by `pylae init` and
  the zero-config demo, so a fresh install has a working upstream out of the
  box on every platform.
- **Simulation enhancements**: a time-period selector with an explicit replay
  ceiling and truncation notice; agent-behavior-contract conflict analysis
  using the same evaluation semantics as the live pipeline; and the policy
  editor can simulate an unsaved draft and apply it directly.

### Fixed

- The HTTP daemon exited shortly after boot when no shutdown signal was ever
  sent; it now runs until signaled.
- Free-tier deployments could fail to boot without a license key configured;
  identity derivation no longer depends on licensing.
- Tool-pin revalidation could return unactionable errors after a server
  reinstall or upgrade. The router now retains the upstream's own tool listing
  for control-plane use (never served to agents), revalidation reads it
  directly, and every error names the condition and the remedy.
- Emergency stops issued while storage is unavailable are now durable: they are
  journalled with a signed record beside the database and reconciled into
  storage at the next boot before any traffic is served, recording a sealed
  audit event. A stop that was durably lifted never reappears.
- A manually set security posture now survives restarts, including its reason,
  operator, and cost multiplier; resetting to automatic is equally durable.
- The notification queue could stall when an entry referenced a record that no
  longer existed; such entries are now dropped with an audit event and
  delivery continues.
- Clearing demo data failed on demo agents that had accumulated cost history;
  the history is now removed with the agents, and in-memory accumulators are
  released so background flushes stay clean.
- Agent MCP sessions failed on deployments whose upstream servers come only
  from configuration; config-declared servers are now persisted at boot with
  stable identity across restarts.
- A license key carrying a stray character (for example a quote picked up from
  shell or YAML quoting) now produces a precise error naming the character and
  the fix, both locally and at the validation service.
- Boot-time license evidence events are recorded as chain-sealed entries; the
  required ordering is enforced by an automated check.

### Changed

- The data plane binds to loopback by default (secure by default, no firewall
  prompt on first run); listening on other interfaces is a documented opt-in
  for remote-agent deployments.
- Fatal chain-identity errors now distinguish the actual situations — a license
  server outage, a removed key with identity material still present, a genuine
  mismatch — and name the remedy for each, including evidence export before
  starting a fresh chain.
- The compliance configuration anchor additionally commits the fingerprint of
  the effective rule set, so the audit chain names the exact rules governing
  each period.
- The startup acknowledgment for running with protections disabled is recorded
  as a sealed audit-chain entry.
- First-run flow: `pylae init` prints a single ready-to-run command, secret
  material is discovered from the deployment file with environment variables
  taking precedence, and connection instructions document both transports.

### Security

- Identity derives from the best available key material, never from the
  license tier: a deployment that temporarily resolves to Free (removed key,
  or degraded without a stored grant) continues its established identity with
  Free-gated features instead of failing or forking. Nothing is ever generated
  without the required material, and a mismatched anchor remains fatal.
- Kill-switch journal records are HMAC-signed; at boot reconciliation, a record
  whose signature cannot be verified is still applied — blocking traffic is
  the fail-closed direction — and the recovery event marks it for review.
- Upstream server credentials from configuration are never written to the
  database; stored rows carry identity and metadata only.
