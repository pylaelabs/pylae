<p align="center">
  <img src="pylae-dashboard/public/logos/pylae_logomark.svg" width="80" alt="Pylae" />
</p>

<h1 align="center">Pylae</h1>
<p align="center">
  <strong>Security, governance and audit for your MCP agents.</strong><br>
  See everything your agents do. Prove it when asked - and let anyone verify it without trusting us.
</p>

<p align="center">
  <a href="https://github.com/pylaelabs/pylae/releases"><img src="https://img.shields.io/github/v/release/pylaelabs/pylae?style=flat-square&color=5C4EE5" alt="Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/core-proprietary-5C4EE5?style=flat-square" alt="License" /></a>
</p>

<p align="center">
  <a href="https://pylae.net">Website</a> •
  <a href="https://github.com/pylaelabs/pylae/issues">Issues</a> •
  <a href="SECURITY.md">Security</a> •
  <a href="https://x.com/pylaelabs">X/Twitter</a>
</p>

<p align="center">
  <code>0 runtime dependencies · Single binary · Self-hosted</code>
</p>

---

## Your MCP servers can attack your agents

2026 has been an open season on MCP: dozens of new CVEs in MCP servers - command injection, SSRF, session-isolation failures, tool poisoning, parasitic injection - and flaws in the official SDKs themselves. A proxy that just forwards traffic is a liability. Pylae sits in the path and enforces.

## What is Pylae?

A transparent proxy between AI agents and MCP servers. Every tool call is intercepted, evaluated against policies, scanned for threats, and logged to a tamper-evident audit chain - without modifying the agent or the server.

```text
Agent (Claude Code, Cursor, Windsurf, etc.)
    ↓
  Pylae  ← policies · security · audit
    ↓
MCP Server (filesystem, GitHub, Stripe, etc.)
```

**Self-hosted by design - data sovereignty is the point.** Your audit trails, evidence and governance data never leave your infrastructure. A single Rust binary with no runtime dependencies that, by default, makes no network call of its own: its only traffic is to the MCP servers you configure (verify it with your own firewall). Zero sub-processors on that default path; enabling email alerts adds one, because Resend is the binary's only email transport - see the network table below.

**Prove it without trusting us.** The audit chain is cryptographically verifiable and the evidence format is open. `pylae chain export` produces a portable evidence bundle with a two-level verification report you can re-run yourself - structural integrity works with no keys at all. A standalone open-source verifier, [`pylae-verify`](https://github.com/pylaelabs/pylae-verify) (Apache 2.0), lets anyone re-check a bundle without Pylae's binary at all: download a [signed release](https://github.com/pylaelabs/pylae-verify/releases) or build it from source. `pylae chain export` ends with the verdict as its exit code, with `pylae-verify`'s meanings: 0 when both levels and what is checked beside them read PASSED, 1 when one reads FAILED, 2 when it could not run (an error or a panic), 3 otherwise. A cloud-telemetry vendor can't offer this; it's what a self-hosted, verifiable design makes possible.

**Compliance, as a tailwind - not the pitch.** When you need it, the built-in engine maps production evidence to 7 EU AI Act articles. (Note: the AI Act Omnibus, Regulation (EU) 2026/1744, moved the high-risk obligations of Annex III to Dec 2, 2027 and those of Annex I to Aug 2, 2028; what has applied since Aug 2, 2026 is the Art. 50 transparency obligations and the enforcement of the GPAI rules.) The point of Pylae today is runtime security and a durable, verifiable record - the compliance evidence falls out of it.

## Why Pylae?

| What happens | With Pylae |
|---|---|
| An agent tries to delete `/etc/passwd` | Blocked by policy and logged, with an alert if the policy asks for one |
| An agent calls `transfer_funds` | Escalated to a human for approval |
| An agent loops on the same tool call | The circuit breaker trips: an escalation opens, and that agent's calls to that tool are refused for an hour by default |
| A compromised server injects instructions | Parasitic injection detected, server quarantined, the answer withheld if you opt in |
| A multi-MB tool output drowns your evidence | Truncated to a marker, the SHA-256 of the original folded into the chain |
| EU AI Act audit in 3 months | Pylae generates compliance evidence automatically |

No SDK changes. No agent modifications. Drop Pylae in, point your agent at it.

**Secure by default.** Runtime defenses - description firewall, circuit breaker, auto-remediation - are enabled out of the box, and the agent listener binds to loopback unless you explicitly opt in to remote access. A `pylae start` invocation with all three disabled in YAML refuses to boot unless the operator declares the deployment as `mode: testing_only`. Production deployments cannot accidentally launch unprotected.

**What Pylae does not see.** Pylae governs the calls that go through it: a tool an agent reaches by another route is outside its view, so make Pylae the only route to your MCP servers. And it judges what a call names and carries (tool, parameters, data types, patterns), not what the agent meant by it: no model sits in the path.

## Quick Start

### macOS (Intel or Apple Silicon) / Linux (x86_64)

```bash
curl -fL https://github.com/pylaelabs/pylae/releases/latest/download/pylae-$(uname -s | tr A-Z a-z)-$(uname -m | sed 's/x86_64/x64/;s/aarch64/arm64/').tar.gz | tar xz

./pylae demo
```

### Windows (PowerShell)

```powershell
Invoke-WebRequest -Uri "https://github.com/pylaelabs/pylae/releases/latest/download/pylae-windows-x64.zip" -OutFile pylae.zip
Expand-Archive pylae.zip -DestinationPath .

.\pylae.exe demo
```

Open `http://localhost:8080` - the dashboard shows sample actions, security scores, compliance readiness, and policies. The demo also ships a small embedded MCP server, so you'll see live traffic flowing through the pipeline alongside the seeded data - no external agent required.

**What it needs from the system.** On Linux, glibc 2.34 or later and OpenSSL 3 (`libssl.so.3`): Ubuntu 22.04, Debian 13, RHEL 9 and Amazon Linux 2023 have both, and Debian 12 once its `libssl3` package is installed. On Windows, the Microsoft Visual C++ runtime (`VCRUNTIME140.dll`). On Alpine or an older Linux, use the [Docker image](#docker). There is no build for Linux on ARM: the Linux archive and the image are x86_64.

## Connect Your Agent

Pylae works with any MCP-compatible agent. There are two ways to connect:

- **stdio** - the agent launches Pylae as a local MCP server (`pylae stdio`). Governance and audit logging run inline. A configuration's evidence chain has one writer, so `pylae stdio` and `pylae start` do not run on the same config at the same time; if one is already running, `pylae stdio` answers the agent's first request with the reason and exits. To keep the dashboard open while the agent works, connect it over HTTP instead.
- **HTTP** - the agent connects to an already-running `pylae start` proxy over its data plane (`http://<host>:8081/mcp` by default), authenticated with an `agent_only` API key. A single process serves both the dashboard and agent traffic.

### Claude Code

```bash
# stdio - the agent launches Pylae
claude mcp add pylae -- pylae stdio --config pylae.yaml

# HTTP - connect to a running `pylae start` daemon.
# First mint an agent key:  pylae key-gen --scope agent_only --config pylae.yaml
claude mcp add --transport http pylae http://127.0.0.1:8081/mcp \
  --header "Authorization: Bearer pl_sk_ag_…"
```

### Cursor / Windsurf

```json
{
  "mcpServers": {
    "pylae": {
      "command": "pylae",
      "args": ["stdio", "--config", "pylae.yaml"]
    }
  }
}
```

To connect over HTTP instead, mint an `agent_only` key (`pylae key-gen --scope agent_only`, or **Settings › API Keys** in the dashboard) and point the client at `http://127.0.0.1:8081/mcp` with an `Authorization: Bearer` header. The agent data plane defaults to loopback `:8081`. It speaks plain HTTP, so remote agents should reach it through a TLS-terminating reverse proxy - see [Beyond this host: TLS](#beyond-this-host-tls).

The agent sees all upstream tools merged into a single connection. Pylae handles routing transparently.

## Features

### EU AI Act Compliance

- **Compliance engine** - Automated evaluation against 7 EU AI Act articles (Art. 9, 10, 11, 12, 13, 14, 15) with per-article scoring, evidence collection, and gap analysis
- **Readiness badge** - 16-check assessment with semaphore status: compliant (green), partial (yellow), non-compliant (red)
- **Signed rule provenance** - Firewall patterns and PII detectors delivered as a cryptographically signed manifest with deployment-specific calibration. Tamper-evident by design - the active rule set is hashable, auditable, and visible in the dashboard at any time. Maps to Art. 15 cybersecurity (Pro)
- **Compliance reports** - Full evaluation with evidence, gaps, and overall compliance score exportable for auditors. Each article carries a `below_shipped_defaults` flag distinguishing the customer-relative status from the shipped-baseline status - a manifest that changes the scores a status needs is refused, and one that lowers the chain coverage Art. 12 asks for cannot surface `compliant` there (Pro)
- **Insurability reports** - 9-section governance posture report for cyber insurance underwriting, downloaded as JSON and signed over its whole body with the deployment's Ed25519 key (Pro)
- **GDPR data erasure** - Selective redaction of agent data with PDF certificate preserving audit structure under Art. 6(1)(f) (Pro)
- **Forensic export** - Evidence packages for incident response and regulatory inquiries, each carrying the SHA-256 of its content (Pro)

| Article | Requirement | What Pylae evaluates |
|---------|-------------|---------------------|
| **Art. 9** | Risk Management System | Active policies, and how many block and how many escalate; the starter policy `pylae init` writes counts once you adopt it |
| **Art. 10** | Data and Data Governance | PII detection on recent actions, and Article 17 erasure available |
| **Art. 11** | Technical Documentation | Active Agent Behavioral Contracts, each with its agent and version |
| **Art. 12** | Record-keeping | Chain coverage; every leaf recomputed from audit genesis by a full audit after each boot and every day, and the newest 300 sealed blocks with up to 2,000 leaves above them every minute (hashes, gaps, duplicates, event signatures); per-block Merkle roots and the register of sealed blocks; slots declared lost; stored responses bound to their leaves; the content in force held to its sealed record |
| **Art. 13** | Transparency and Information | Agents identified, and the decision source recorded on recent actions |
| **Art. 14** | Human Oversight | Escalation policies, recent escalations, and the escalation flow (approve, reject, timeout) |
| **Art. 15** | Accuracy, Robustness, Cybersecurity | Tool pinning, the description firewall with the active rule manifest's patterns, the description sanitizer, and security blocks in recent traffic |

### Policy & Governance

- **Policy enforcement** - Block, allow, escalate, rate-limit, log-only, or transform any tool call with YAML rules and glob matching
- **Agent Behavioral Contracts (ABCs)** - Declarative YAML contracts per agent defining authorization boundaries. Intersection model: policy ∩ contract = most restrictive wins
- **Policy simulation** - Replay policies against historical traffic over a selectable period (7/30/90 days or custom) before deploying - see exactly what would change, get flagged when your policy conflicts with an agent contract, and simulate unsaved edits with one-click apply from the panel (Pro)
- **Contract validation** - Replay recent actions against contracts to detect violations before they happen (Pro)
- **Human-in-the-loop escalation** - Escalate sensitive operations for manual approval with configurable timeout and secure tokens
- **Kill switch** - Emergency stop for all traffic, per-agent, or per-server. In-memory, works even if the database is down. The global and per-server scopes cannot be evaded: neither keys on anything the client supplies. The per-agent scope binds to the credential that owns the identity, so a stopped agent cannot come back under another name - on a credential-less transport (`pylae stdio`) the name is self-declared instead, which is why `reject_unknown` now defaults to true: register your stdio agents with `pylae agent add <name>` (keyless — an assigned name is refused to a transport that carries no credential)
- **Cost ceiling** - Per-agent budget enforcement (hourly / daily / monthly)
- **Multi-server routing** - Connect multiple MCP servers through a single endpoint. A `tools/list`, `resources/list`, `resources/templates/list` or `prompts/list` lists every server's items in one page, each server's listing governed and recorded as its own action; an item two servers offer is shown once, from the first server in the configuration that offers it, and a tool call, resource read, prompt get or completion for it goes there. A `ping` is answered by Pylae
- **Unknown is not allowed** - A request outside MCP as Pylae speaks it (a newer revision's method, a vendor extension, a typo) gets `-32601` and reaches no server. To forward one anyway, name it in `proxy.forward_unknown_methods`: it goes to the first healthy upstream in your configuration, is recorded and meets your policy by name, but no control of Pylae's understands it. The boot records the list, and each request's evidence says what admitted it
- **Policy versioning** - Every edit creates a new version with full audit history. One-click restore to any previous version (Pro)
- **Contract versioning** - Same append-only versioning for Agent Behavioral Contracts, with a side-by-side diff viewer and restore (Pro)
- **Hot-reload** - Edit policies and Pylae picks up changes within seconds. No restart required

### Runtime Security

8 dedicated security subsystems in the request path:

- **Description firewall** - Scores tool descriptions against 18 built-in injection and attack patterns, which a Pro deployment's signed rule manifest extends. Your own patterns (`security.firewall.custom_patterns`) add to them on both tiers
- **Tool pinning** - Lock tool definitions by hash to detect tampering. Pins record the rules manifest fingerprint in force at evaluation time; on boot, pins judged by other firewall rules are demoted to pending revalidation and the operator drives the recheck from the dashboard. Quarantine or revoke pins on mismatch
- **PII sanitization** - Detect and flag personally identifiable information in tool call parameters and responses
- **Blast radius scoring** - Track cumulative destructive potential per session via behavioral contracts
- **Circuit breaker** - Detect and stop looping agents with parameter fingerprinting and configurable trip thresholds
- **Adaptive posture** - Automatic security level escalation (NORMAL → ELEVATED → HIGH), re-evaluated every 60 seconds from the last hour's security events: ELEVATED at two events, at a tool pin that is quarantined, revoked or pending revalidation, or at a sustained parasitic pattern; HIGH at three events or an active kill switch. CRITICAL is set manually
- **Auto-remediation** - Automated response to security events: quarantine compromised servers, block an agent's route to a server after a cross-server PII flow, refuse an agent's calls to the tool it was looping on. A remediation lifts itself after `cooldown_minutes` (60 by default), and an admin can lift it sooner (`POST /api/v1/security/remediation/dismiss`). Approving the escalation of a loop ends the circuit breaker's own cooldown, not the remediation
- **Data flow control** - Cross-server PII flow tracking: when a call to one MCP server carries a type of personal data the same agent was handed by another in the last five minutes, in a result or an error's message, Pylae flags the action, records the event and blocks that agent's route to the destination server from the agent's next request on, whatever the method. The call that revealed the flow is not stopped, unless a policy with `cross_server_pii: same_type` blocks or escalates it before it is forwarded: the flow is then still recorded, and the route is not blocked for it. With `cross_server_pii: same_value` instead, the policy acts only when the call carries the same value the agent was handed, not only a value of the same type: a phone number by its number, not its extension, and, in doubt (for instance a value glued to another, cut short, or a phone, card or SSN number with a digit other than 0-9), not the same; values are compared by a keyed digest held only in memory, never written, the 4096 most recent per agent and server. An answer withheld from the agent is not something it was handed

### Additional security capabilities:

- **Parasitic injection detection** - Detects prompt injection hidden in what an MCP server answers - a result, or an error's message and data - and, through auto-remediation, quarantines the server when it reaches the quarantine level. In an answer only prompt-injection signals count toward that level — URLs, commands and paths are what documentation carries — while every signal still counts toward the detection; a `tools/list` result counts every signal, and a `prompts/list` or `resources/templates/list` result every signal in what names and describes its items and in the strings outside them (a URI template is not prose). With `security.response_sanitization.tools_call` or `resources_read` set to `true` (both off by default; they need the description firewall on), an answer at that level does not reach the agent, who is told that the call ran and its result was withheld. The answer is recorded as any other
- **Sustained-pattern aggregator** - Per-server tracking of repeated parasitic-firewall observations. Emits a chain-stamped `security.parasitic_zone_pattern` event and contributes an `ELEVATED`-class posture signal when the configured pattern fires, so persistent low-grade abuse escalates before it turns into a quarantine incident. Available via `GET /api/v1/security/mid-zone`
- **Server quarantine** - Isolate suspicious MCP servers without stopping the proxy or affecting other connections
- **Tool description sanitization** - Clean malicious content from tool descriptions before they reach the agent
- **Agent profiler** - Tracks per-agent behavioral patterns (method distribution, tool usage frequency, security signals). Materialized hourly for baseline analysis
- **Anomaly detection** - Z-score analysis against historical baselines. Detects behavioral drift, security spikes, and volume anomalies with configurable thresholds
- **SSRF protection** - Webhook and Slack destinations, configured or tested, are validated against internal, private, and cloud metadata addresses, and a delivery connects only to the address that was validated, directly, never through an HTTP proxy, so where the only way out is a proxy these deliveries fail; email and license validation are sent to endpoints fixed in the binary, which no configuration can change
- **Rotational pepper with grace period** - Rotate the master secret without invalidating active keys. Verification accepts the current pepper plus a configurable list of previous peppers, and active keys are opportunistically re-hashed under the new pepper on next use. Every rotation is recorded in the audit trail as `api_key.pepper_rotated`.

### Audit & Traceability

- **SHA-256 audit chain** - Tamper-evident hash chain with Merkle block integrity. Every action is cryptographically chained to the previous one
- **Forensic snapshot binding** - Every action persists a snapshot of the deployment state at decision time (security posture, active policies, contract, cost ceiling configuration, damage estimate) and binds that SHA-256 hash into the chain leaf. The leaf commits to the stored hash, so recomputation catches a rewritten hash; the snapshot's own columns are held by an append-only trigger that refuses any UPDATE. Auditors read the snapshot directly from the bundle endpoint - incident reports reflect the state Pylae actually saw, not a reconstruction from HEAD
- **Deployment-posture disclosure** - The compliance readiness endpoint surfaces a typed `testing_only_mode` flag when the operator declared the deployment non-production. External auditors and compliance officers can disregard reports from non-authoritative deployments via a structured field - not buried in metadata or relying on operator honor. The score itself remains evidence-driven (computed from actions, contracts, retention, escalations); the disclosure is a separate, machine-readable signal
- **Interleaved chain (4 leaf kinds)** - Actions, responses, GDPR erasures, and system events (server quarantine, parasitic detection, payload truncation, chain-gap, and more) all stamp into a single chain in monotonic order. The verifier walks the unified sequence, so every audit-relevant event carries the same cryptographic guarantees: its own chain slot, leaf-kind domain separation in the preimage, and, in block verification and in the export's Level 1 check, recomputation against the sealed Merkle root. No two leaves may claim one slot: responses, erasures and system events are held to that by a `UNIQUE(chain_version)` constraint, and a collision in any of the four is reported by the verifier and withholds the intact verdict. System events additionally carry append-only database triggers
- **Action logging** - Every request that reaches a policy decision, and its response, recorded with full context: agent, server, tool, parameters, decision, policy trace, security flags
- **Chain verification** - Coverage percentage, gap detection, and integrity validation: under `pylae start` and `pylae demo`, a live pass every minute over the newest 300 sealed blocks and up to 2,000 leaves above them, and a full audit of the entire audit trail after each boot and every day at `storage.full_audit_time` (default `03:00`), each full audit sealed as `chain.audit_completed`; `pylae stdio` runs neither, and verifies with `pylae chain export`
- **Single-writer guarantee** - Only the process that owns the deployment's writer lease can advance or persist chain state. Ownership is re-verified before every chain-advancing operation, the security layer refuses to activate as a parallel writer on a shared store, and ownership is decided by the owner's boot identity, re-checked on every chain write, so an owner that wakes up late, even with its clock moved back, finds another boot in the slot and cannot write past the one that replaced it. The slot's epoch only moves forward on reclaim and is kept as a forensic record. Two processes pointed at the same database cannot interleave writes into one chain. Beside the lease, an operating-system lock on the database's `.writer.lock` file refuses a second `pylae start` on the same database wherever the file system's locks exclude; where they do not, the lease decides alone. Started with `--wait-for-lease` (the Docker image's default), the second waits instead, its `/health` answering `standby`, and takes the chain when the first lets it go: after a `kill -9` under load it served a median 1.3 s later on Windows and 1.5 s on Linux (measured).
- **Event-leaf signature verification** - Every chain-stamped event carries an HMAC signature over its canonical preimage. Signatures are checked not only in offline block verification but also during full-chain verification and boot recovery, so a tampered or forged event leaf is detected on every path rather than only when an auditor runs an offline check. A signature failure forces the chain to report as not intact while the record is still folded into the recompute, keeping content tampering independently detectable
- **Validated boot recovery** - On startup the audit chain rehydrates its resumed state through an explicit replay phase that validates linkage (version continuity, no duplicates, no missing hashes) before it accepts new stamps. A chain whose resumed state fails validation surfaces a typed error instead of silently continuing from a partial state
- **Verification from audit genesis** - No row that entered the chain is ever deleted, so the full audit recomputes every leaf from audit genesis, and its cost grows with the length of the chain: on a million actions, 54.5–70 s on Windows and 68.9–82 s on Linux, the longer at boot (release build, measured). The verifier can also anchor on the most recent sealed audit block and walk the chain of blocks back to genesis; when that linkage cannot be re-derived it reports `verifiable = false` for what lies past the break, and the break itself as a finding that withholds the intact verdict, which the compliance report names rather than calling it `Indeterminate`. That path applies only when the oldest leaf on record is past version 1, which the no-deletion rule above keeps from happening. Anchor source (`Genesis` / `SealedBlock` / `ChainOfBlocksBroken`) is exposed on the verification payload. The Merkle root of every sealed block is recomputed by block verification (`GET /api/v1/audit/verify-block/{n}` for any block, and the dashboard's Verify all over the blocks it shows) and by the export's Level 1 check
- **Payload truncation commitment** - Requests and responses whose canonical payload exceeds the configured threshold (`proxy.truncation.max_payload_bytes`, default 10 KiB) persist a truncation marker plus the canonical pre-truncation byte count and the SHA-256 of the original payload. The hash is folded into the chain leaf - an auditor with the original payload reproduces the commitment from the row. A chain-stamped `proxy.payload_truncated` event surfaces every truncated request in the events stream; a truncated response is carried by its own leaf
- **Duplicate / null version classification** - Chain recompute results report `duplicate_count` and `null_version_count` as separate fields. Block-level verification surfaces `BlockIssue::DuplicateVersion { chain_version, leaf_kind }` so operators distinguish replay-style collisions from missing hashes or absent rows. Merkle leaves carry their `LeafKind` (Action / Response / Event / Erasure) throughout
- **Forgery-resistant degraded rows** - When the chain is temporarily unavailable, a system event is still persisted with its chain linkage left empty. It holds no chain slot, so the chain shows no gap for it: the compliance verification and the export report count such events beside their verdict, as records outside the chain, together with responses recorded without a response leaf. The event keeps its own HMAC signature, so it stays attributable rather than becoming an unsigned blank; deleting one leaves no trace in the chain, so that count is a lower bound. If a buffer overflow evicts such an event, the eviction is itself recorded as a signed event so the loss is accounted for rather than silent
- **Article 17 erasure trail** - Every GDPR erasure recorded as a chain-stamped event committing to the actor, reason, target action, and a hash of the erased data. Chain integrity is preserved across legitimate erasures (Pro)
- **PII forensic hash** - Every PII detection emits a chain-stamped `pii.detected` event with a per-deployment one-way hash of the matched value. Operators can correlate incidents across logs without retaining plaintext. The salt is derived per-deployment, so cross-deployment correlation by hash is not possible by construction. It starts at the first boot that anchors the deployment as Pro, with a confirmed license; what was written before stays as it was written (Pro)
- **Tombstone verifier** - Cross-checks action rows against erasure events and surfaces six classes: unauthorized data loss, forged tombstone, tombstone mismatch, orphan erasure event, missing target action and partial erasure. It reports what the full audit the verdict rests on read — the last of this process that walked the chain or, while none has, one that could not — with when it ended (`audited_at`); until a full audit of this process has run, `audited_at` is empty and nothing is reported clean. Available on both tiers via `GET /api/v1/audit/verify-tombstones`, since retention erases on both; on Pro also on the dashboard Erasures page
- **Incident replay** - Full-screen timeline reconstruction of security events with context, chain verification, and policy evaluation trace (Pro)
- **Incident narrative** - Natural language summary of security events for non-technical stakeholders (Pro)
- **Decision source tracing** - Every action records which policy, contract, or security rule produced the decision
- **CSV export** - Export action logs, and on Pro the erasure trail, for external analysis and reporting
- **Reports** - Activity summaries and incident reports export as PDF, and an erasure certificate as a PDF carrying the SHA-256 its sealed erasure record commits to; the compliance audit view prints, and downloads its evidence pack as JSON with the SHA-256 of its bytes (Pro)

### Dashboard & Observability

- **14-page dashboard** - Overview, Actions, Insights, Agents, Policies, Contracts, Escalations, Security Overview, Tool Pins, Active Rules, System Events, Compliance, Erasures, Settings
- **Health score** - Single 0–100 score with weighted breakdown across chain integrity, security posture, storage health, anomaly status, cost headroom, block rate, pin freshness, and the open-recommendation backlog
- **Intelligence Insights** - 23 recommendation types generated from real deployment traffic: policy suggestions, configuration warnings, contract intelligence, and security posture. Dismiss with smart re-surfacing, or one-click Apply (Pro) that creates a disabled, reviewable draft with a preview simulation before anything changes
- **Policy & contract provenance** - Every entity answers "where did this come from?": manually created, applied from a recommendation (verified against a signed audit leaf), or an unverifiable claim
- **System events viewer** - Filterable timeline of chain-stamped audit events: severity, event-type prefix, exact types, actor, target id, time window. Drill down to the chain verification context for stamped rows. Available via `GET /api/v1/system/events` and on the dashboard System Events page
- **Notification system** - In-dashboard alerts for security events, escalations, and posture changes
- **Webhooks, Slack & email alerts** - HTTP callbacks, Slack messages, and email notifications for escalations, security events, and policy violations (Pro)

### Deployment & Operations

- **Single binary** - Rust binary with embedded React dashboard. No runtime dependencies, no containers required
- **Self-hosted** - Your data never leaves your infrastructure. No cloud dependency
- **SQLite storage** - WAL mode, 25 tables, zero configuration. Production-ready out of the box
- **Fail-open mode with attribution** - When storage hiccups, the proxy keeps serving requests. Actions, system events, and dashboard notifications all route to in-memory buffers (default 1,000, configurable via `PYLAE_BUFFER_CAPACITY`) and a background flush service drains them on recovery. If the outage outlasts the buffer, FIFO eviction is recorded: actions and system events emerge as chain-stamped, HMAC-signed `chain_gap_due_to_buffer_overflow` events so the verifier can attribute the gap rather than treat it as silent loss; notification drops emit typed operational events. Configurable to fail-closed if your policy requires it
- **Demo mode** - Launch with `pylae demo` to explore the dashboard with 50 sample actions plus live traffic from an embedded MCP echo server, no config needed
- **4 API key scopes** - admin, read_only, agent_only, webhook. HMAC-SHA256 with rotational pepper, shown once at creation
- **Config validation** - `pylae validate` checks configuration before starting
- **Bidirectional transport** - stdio and Streamable HTTP (SSE) support for MCP server connections
- **Docker image** - `ghcr.io/ykonyk/pylae`, tagged with each release (`0.2.6`, `0.2`, `latest`)
- **First-run setup wizard** - Guided bootstrap via dashboard for API key creation and initial configuration

## Production Setup

```bash
# Generates the config, the API-key pepper and a starter policy that
# blocks tools whose name has delete, drop, destroy, purge, truncate or
# remove in it as a word; start picks them up
./pylae init

# Generate an admin API key (shown once - save it)
./pylae key-gen --scope admin --name dashboard

./pylae start --config pylae.yaml
```

For production, supply the pepper through your secret manager instead - the `PYLAE_API_KEY_PEPPER` environment variable takes precedence over the file `init` writes.

`pylae init` writes an evaluation scaffold: it allows whatever no policy names, registers an unknown agent on first contact and keeps forwarding while the action store is down. For production, `pylae init --hardened` writes `default_action: block`, `reject_unknown: true` and `proxy.failure_mode: closed` instead, with the same starter policy. Whatever no policy names is blocked, listing tools included; only registered agents connect; and a request whose action the store cannot record is refused. It prints the steps that follow, with your paths: allow rules for what your agents call, `tools/list` included, registering each agent before it connects, and a key for the dashboard.

### Docker

```bash
git clone https://github.com/pylaelabs/pylae && cd pylae
# In pylae.yaml, set storage.path to /app/data/pylae.db and name your own
# servers: the example's needs npx, which the image does not have
cp pylae.example.yaml pylae.yaml
# Supply PYLAE_API_KEY_PEPPER via your secrets mechanism (env/secret)
docker run -d --name pylae --restart unless-stopped --stop-timeout 45 \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 \
  -v "$PWD/pylae.yaml:/app/pylae.yaml:ro" -v "$PWD/policies:/app/policies:ro" \
  -v pylae-data:/app/data -v pylae-secret:/var/lib/pylae \
  -e PYLAE_API_KEY_PEPPER ghcr.io/ykonyk/pylae:0.2
docker exec pylae pylae key-gen --scope admin --name dashboard
```

The image runs `pylae start --wait-for-lease`. A stop drains, seals and lets the chain go within 40 s; pass `--stop-timeout 45` to `docker run`: Docker's default of 10 s can kill it before it ends, and the next start takes the chain as it would after a crash. Two containers on one host exclude each other on the same database, on a volume or a bind mount. A Pylae on a Windows host and one in a container over a bind mount of the same database do not see each other's lock, and that setup is not supported.

### Beyond this host: TLS

Pylae serves both of its listeners - the dashboard and API on `:8080`, the agent data plane on `:8081` - over plain HTTP, and terminates no TLS itself. On the default loopback binds that traffic never leaves the machine. Once anything connects from another host, put a reverse proxy that terminates TLS (Caddy, nginx, a cloud load balancer) in front, and let only the proxy reach Pylae:

- When the proxy runs on the same host, keep `server.bind` and `server.data_plane_bind` on `127.0.0.1`. When it runs elsewhere, bind an interface address (or `0.0.0.0`) and firewall the ports so that only the proxy reaches them.
- With Docker, publish the ports on loopback (`"127.0.0.1:8081:8081"`) instead of on every interface.
- List the name clients use in `server.allowed_hosts` (for example `["pylae.example.com"]`), and behind a proxy the public name the browser shows. Pylae answers 403 to a request whose `Host` is a domain it does not know, or whose browser `Origin` is neither the request's own host, this machine, nor a listed name - which is what keeps out a web page that rebinds its own name to your machine. Addresses and `localhost` always work as `Host`, and so does a name without a dot (a Compose or cluster service name) on a listener beyond loopback while the list is empty.

Without it, agent keys, admin keys and every tool call and result cross the network readable by anyone on the path. The boot log warns whenever either listener binds beyond loopback.

### Disk, and `pylae compact`

**Retention empties rows; it does not give the disk back.** Past the horizon a row is emptied in place, or deleted when it never entered the chain, and SQLite keeps the pages that frees for its own reuse: the file does not shrink. Erasing even grows it, by the record each erasure writes. `pylae compact` gives those pages back to the volume: it rebuilds the database in place, with the same content, and leaves it occupying what that content takes.

Measured with the reference load — responses of 120 B, 1 KiB, 10 KiB and 100 KiB in 40/40/15/5 proportion, one action in 50 carrying personal data, one in 20 blocked, 20 agents, 8 concurrent clients — at N = 20,000 actions, on commit `af1e2aa`, in bytes per action:

| Platform | Tier | Active | Erased, not compacted | Erased and compacted |
|---|---|---:|---:|---:|
| Windows 10 | Pro | 3,214 | 3,724 | 2,510 |
| Windows 10 | Free | 3,041 | 3,552 | 2,508 |

Linux figures are added to this table, with the commit they were measured on, once measured.

The indexes by time stay at least three quarters full once they span more than a few pages: under the reference load, those of actions and erasures were 87 to 89 % full, while those of system events, four or five pages each, were 66 to 79 % full: at that size one page partly filled weighs a fifth of the index. The exception is one whose fill the client decides: the one by the session id the client sends. Under the reference load it was 12 % unused on both tiers; a client that opens many sessions at once interleaves their entries, and leaves more of it empty.

An erased row stays: it is a leaf of the chain, and only its content goes. So a database keeps growing with every action it ever records, by about the compacted figure once the horizon has passed and it has been compacted.

**Projected, not measured:** at 10,000 actions a day, about 32 MB a day on Pro and 30 MB on Free while the content is retained, and about 25 MB a day of erased rows once compacted; before the first erasure, about 5.9 GB of retained content on Pro, whose horizon is 184 days, and 0.9 GB on Free, whose horizon is 30. These multiply the figures above by an assumed rate: your rate, and the size of your responses, decide yours.

**Running it.** `compact` runs in a planned stop, with every Pylae process that uses the database stopped — both nodes of a pair, wherever they run — and nothing else reading it:

```bash
pylae compact --config pylae.yaml
```

In Docker, stop the service, run it in a one-off container on the same volumes, and start the service again:

```bash
docker stop pylae
docker run --rm -v "$PWD/pylae.yaml:/app/pylae.yaml:ro" -v pylae-data:/app/data \
  -v pylae-secret:/var/lib/pylae -e PYLAE_API_KEY_PEPPER \
  ghcr.io/ykonyk/pylae:0.2 compact --config /app/pylae.yaml
docker start pylae
```

It refuses, leaving the database's content as it was, while another process holds the database or its writer lock, while the chain has not been let go after a clean stop, and while the evidence verification `pylae chain export` runs over it does not pass; gaps and declared losses do not stop it. It says on stderr when it starts verifying and when it starts compacting, and Ctrl+C, or SIGTERM on Unix, stops it at once with exit code 130 or 143. Killed at any moment, it leaves the database whole, with its content of before or the same content compacted; its `-wal` can then hold the compacted database until Pylae next takes the chain. On Windows, a power loss during a compaction can also leave SQLite's temporary beside the database, hidden, holding the compacted database: the next Pylae process that takes the writer lock removes it.

**Free space.** A compaction needs free space on the database's volume of about twice what the compacted database occupies: SQLite writes the compacted image to a temporary beside the database, then copies it back through the `-wal`. Measured on the reference load, on Windows 10 with the test build (unoptimised) on commit `af1e2aa`, as the median of three runs on each tier: 99.0 MB at its peak on Pro and 98.1 MB on Free, for a database of 74.5 and 71.0 MB that compacted to 50.2 MB, in 11.2 and 10.1 s, the two reads of its content and SQLite's check of it included. The evidence verification it runs first took 17.5 and 16.5 s more.

**What the data volume carries.** The volume that holds the database (`pylae-data` in Docker) carries `pylae.db`, its `-wal` and `-shm`, the writer lock beside it (`pylae.db.writer.lock`, and its `.holder` note), the kill-switch journal (`pylae-killswitch.jsonl`), the record a panic leaves for the next boot (`pylae-panic.jsonl`), in a demo sandbox the request of a reset (`pylae.db.reset-requested`), and, while `pylae compact` runs, SQLite's temporary of the rebuild. The `-wal` is part of the database: it holds commits not yet copied into `pylae.db`.

**The pages of before an erasure.** SQLite keeps the page versions a write replaced, erased content included: in the `-wal` until it is truncated, and in the database file until a checkpoint copies the newer versions over them. While Pylae holds the evidence chain it tries to truncate the `-wal`, with everything copied into the database file first, every 4 minutes and right after each Art. 17 erasure request; a clean stop tries in its last stretch, and when that does not get there, the next process to take the chain does. A read held open (by Pylae or another process; `pylae chain export` holds one for as long as it runs, and the `-wal` grows with every write until it ends), another process writing to the database or copying its `-wal`, or a full volume can keep a try from getting there; three ticks in a row that fail are recorded as a `storage.log_truncation_blocked` event. A try that gets there, with Art. 17 erasures no receipt covers yet, seals into the chain a signed receipt of the chain position up to which it covers them. `GET /api/v1/erasures/purge/{certificate_hash}` answers, for the erasure certificate with that hash:

- `found`: the erasure's event is in the database, sealed and signed;
- `consistent`: the actions the erasure emptied are still emptied;
- `partial`: the certificate gave actions as failed, and of those the answer says nothing;
- `purged`: `found` and `consistent`, and a receipt covers the erasure. Then neither the database file nor its `-wal` holds the pages of before the erasure of the actions it emptied. In any other case it is false;
- `purged_at`: if `purged`, when the receipt that covers it checked.

## Configuration

```yaml
# pylae.yaml - minimal production config
server:
  bind: "127.0.0.1"
  port: 8080

servers:
  - name: filesystem
    transport: stdio
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user"]

storage:
  backend: sqlite
  path: "./pylae.db"
  # retention_days: 90   # unset, your tier's horizon applies: 30 days on Free,
  #                      # 184 on Pro; set, the lesser applies

policies:
  - policies/example.yaml

default_action: allow
```

### Deployment mode

The top-level `mode` field declares the operator's intent for the deployment:

```yaml
# mode: testing_only   # uncomment for dev/testing deployments
```

- `production` (default) - Pylae refuses to boot when all three core defenses (`firewall`, `circuit_breaker`, `auto_remediation`) are disabled. The compliance readiness endpoint reports the score as authoritative.
- `testing_only` - explicit operator declaration that this is a dev/testing deployment. The startup gate is bypassed; the readiness endpoint surfaces `testing_only_mode: true` so external auditors can disregard the report.

For CI workflows that cannot edit `pylae.yaml` (read-only mounts, Helm charts), the `PYLAE_ACKNOWLEDGE_TESTING_ONLY=1` environment variable acts as an imperative escape hatch - boot is allowed and `testing_only_mode` stays false, but the readiness endpoint reports `running_without_defenses: true`, and a sealed `proxy.boot_without_defenses` event records the boot.

If `pylae start` exits with *"Refusing to start: all three core runtime defenses are disabled"*, the error message names every escape hatch - set `mode: testing_only` in `pylae.yaml` (recommended), re-enable at least one defense, or set the env var.

`pylae start` and `pylae stdio` end with 0 only after a clean stop. A stop that is not clean ends them with 1, as a boot that gives up, an error or a panic does, and the log says why, so a supervisor sees it.

See [`pylae.example.yaml`](pylae.example.yaml) for the full reference with security, proxy, and logging options, and [`policies/example.yaml`](policies/example.yaml) for the policies it loads.

## Verifying releases

All release artifacts are signed with [Sigstore cosign](https://www.sigstore.dev/) using OIDC keyless signing - no long-lived private keys to trust, just the short-lived certificate issued to the GitHub Actions workflow that produced the binary. Each archive ships alongside a single self-contained `.cosign.bundle` (signature, certificate, and transparency-log entry) with the same base name.

To verify a downloaded artifact (requires [cosign](https://docs.sigstore.dev/cosign/system_config/installation/)):

```bash
cosign verify-blob \
  --certificate-identity-regexp '^https://github\.com/ykonyk/pylae/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  --bundle <artifact>.cosign.bundle \
  <artifact>
```

The identity in that command, `ykonyk/pylae`, is the private repository that holds Pylae's source and the workflow that builds each release. `pylaelabs/pylae` publishes the releases and the documentation.

Replace `<artifact>` with the filename you downloaded:

| Platform | Artifact |
| --- | --- |
| Linux x86_64 | `pylae-linux-x64.tar.gz` |
| macOS Intel | `pylae-darwin-x64.tar.gz` |
| macOS Apple Silicon | `pylae-darwin-arm64.tar.gz` |
| Windows x86_64 | `pylae-windows-x64.zip` |

Output `Verified OK` confirms the artifact was produced by the official Pylae release workflow. The same verification works for `SHA256SUMS.txt` and `pylae-sbom.spdx.json`, which are signed as well.

Each release also includes an SPDX SBOM listing every direct and transitive dependency, useful for vulnerability triage and compliance audits.

## Policies

YAML rules evaluated by priority (highest first, first match wins). Hot-reloaded - edit and Pylae picks up changes within seconds.

```yaml
policies:
  - name: "block-destructive"
    priority: 200
    match:
      method: "tools/call"
      tool_name: ["delete_*", "remove_*"]
    action: block

  - name: "escalate-payments"
    priority: 150
    match:
      tool_name: ["create_payment", "transfer_*"]
    action: escalate
    escalation:
      timeout_seconds: 300
      default_on_timeout: block

  - name: "rate-limit-api"
    priority: 100
    match:
      method: "tools/call"
    action: rate_limit
    rate_limit:
      max_requests: 60
      window_seconds: 60
      per: agent
```

**Actions:** `allow` · `block` · `escalate` · `rate_limit` · `log_only` · `transform`

**Match fields:** `server` · `agent` · `method` · `tool_name` · `resource_uri` · `prompt_name` · `schedule` · `params` · `conditions` · `cross_server_pii`. An unknown field is refused, rather than ignored and the match widened: when a policy file loads, and when a policy's match is sent through the API or the dashboard, where `server` and `agent` are spelled `server_name` and `agent_name`. `cross_server_pii: same_type` matches the call that reveals a cross-server flow of personal data, and `same_value` only one that carries the very value it was handed (see Data flow control). In `params`, in `conditions` (`params.amount`) and in a `transform`, a path names an argument of the call, unless it starts with `name`, `arguments` or `_meta`, the request's own fields: an argument called `name` is `arguments.name` (`params.arguments.name` in `conditions`).

**Patterns:** exact text · globs: `*` any chars, `?` single char, `**` path wildcard, `[abc]` character class, `{a,b}` alternatives · a list, which matches any of its items · `/regex/`, a regular expression

## Architecture

Single Rust binary with embedded React dashboard. No runtime dependencies.

```text
┌──────────────────────────────────────────────────────┐
│                     Pylae Binary                     │
│                                                      │
│  ┌───────────┐  ┌────────────┐  ┌──────────────────┐ │
│  │  Proxy    │  │   Policy   │  │  Security Layer  │ │
│  │  Pipeline │→ │   Engine   │→ │  (8 subsystems)  │ │
│  │ (10-step) │  │  (globset) │  │                  │ │
│  └───────────┘  └────────────┘  └──────────────────┘ │
│       │                               │              │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐   │
│  │ Storage  │  │ Auth     │  │ Compliance Engine │   │
│  │ (SQLite) │  │ (HMAC +  │  │ (7 EU AI Act      │   │
│  │ 25 tables│  │ pepper)  │  │ articles)         │   │
│  └──────────┘  └──────────┘  └───────────────────┘   │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │  Dashboard (React 18 + Vite + Tailwind)      │    │
│  │  14 pages · Embedded at compile time         │    │
│  └──────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────┘
```

**Security subsystems:** description firewall · tool pinning · PII sanitization · blast radius scoring · circuit breaker · adaptive posture · auto-remediation · data flow control

**Pipeline:** 10-step bidirectional processing with security extensions integrated into Step 4 EVALUATE and Step 10 CAPTURE

**Audit:** SHA-256 hash chain with Merkle blocks, append-only, tamper-evident

## Telemetry & Privacy

**Default: fully offline.** Without a license key and without opting into telemetry, Pylae makes no network call of its own: its only traffic is to the MCP servers you configure. The table below is exhaustive: nothing else leaves the host, and nothing in it goes to Pylae except the first four rows. The last two are the ones you switch on — an email destination routes alert payloads through Resend, the binary's only email transport, and a webhook or Slack destination posts the same payloads to a URL you supply. **All three alert channels are Pro**: a Free deployment sends no alert content off the host whatever it configures, because the tier gate is checked per dispatch. Tool-call parameters, responses, policy configuration and the audit chain are never transmitted anywhere, in any configuration.

| Configuration | Network calls | What is sent |
|---|---|---|
| No license key, telemetry off (default) | **None** | Nothing - 100% offline |
| No license key, telemetry on | `POST license.pylae.net/telemetry` every 24h | Anonymous: version, OS, aggregate counts |
| License key, telemetry off | `POST license.pylae.net/validate` at boot, every 24h, and when an administrator runs `pylae license status` or `pylae license rotate`, and on a license check once the last result kept has lapsed (a result is kept at most 24h at a time, and at most 5 minutes after a license check whose request failed), each check made while that request waits sending its own<br>`POST rules.pylae.net/v1/manifest` at every boot, every 14 days, every hour while on a cached or compiled-in copy, and when an administrator asks for it | License key and instance identifier |
| License key, telemetry on | `POST license.pylae.net/validate` at boot, every 24h, and when an administrator runs `pylae license status` or `pylae license rotate`, and on a license check once the last result kept has lapsed (a result is kept at most 24h at a time, and at most 5 minutes after a license check whose request failed), each check made while that request waits sending its own<br>`POST rules.pylae.net/v1/manifest` at every boot, every 14 days, every hour while on a cached or compiled-in copy, and when an administrator asks for it | License key and instance identifier, with the aggregate telemetry counts attached |
| Pro, email alerts configured | `POST api.resend.com/emails` per alert | An escalation alert: escalation and session ids, agent and server names, MCP method, tool name, the policy's name, when a policy opened it, and the reason. A policy-decision alert, from a policy whose notification block names the channel: the decision, session id, agent and server names, MCP method, tool name, the policy's name and its reason; and the count of that policy's further decisions on the agent within five minutes: the decision, agent and policy names, the count and the window's start and end. A system-event alert: kind, event type, severity, actor, target type and id, chain version, timestamp. Plus a link to your configured dashboard URL on the escalation and system-event alerts. Never an approval token |
| Pro, webhook or Slack configured | `POST` to the URL you configure, per alert | The same payloads, and to the webhook, when a restart regenerates a pending escalation's approval token, a notice with the escalation and action ids, the time, the reason and the boot's id. The webhook envelope adds an `event` label, a delivery timestamp, the notification id, and an escalation's approval-token **expiry** — never the token. Slack gets a rendered message from the same fields, with your dashboard link on the escalation and system-event alerts. |
| Pro, an administrator tests a webhook URL | `POST` to that URL (`POST /api/v1/system/webhook-test`) | A `test.ping`: a fixed message, its source and the time |

Deployments with a license key fetch their signed rule manifest at every boot, every 14 days while running, every hour while running on a cached or compiled-in copy, and when an administrator asks for it. The request carries the license key and an instance identifier; the response is a JWS-signed manifest. No agent traffic, action content, or policy configuration is involved. If the rules service is unreachable, Pylae uses the cached copy and continues running.

**What telemetry includes** — every field of it: product version, OS and architecture, uptime, storage backend (`sqlite`, the only one available), database size, totals for actions, agents and servers, active policies, sessions and contracts, and 24-hour counts of actions, blocked actions, escalated actions, contract violations, firewall evaluations and firewall blocks. No PII, no action content, no policy configurations.

**What telemetry never includes:** IP addresses, agent names, server URLs, action payloads, policy rules, user data, or any content from your MCP traffic.

**First run:** started from a terminal, Pylae asks once whether you want to opt in, and saves your choice to `pylae.yaml` as `telemetry: true` or `telemetry: false`. You can change it at any time. Without a terminal (Docker, CI, a service), in the demo, or on a node waiting for the chain, it asks nothing and telemetry stays off until you set it.

**Server-side retention:** telemetry auto-deletes within 48 hours. License data auto-deletes 90 days after cancellation. Full details: [Privacy Policy](https://pylae.net/privacy) · [Security FAQ](https://pylae.net/faq)

## Pricing

| | Free | Pro |
|---|---|---|
| **Price** | €0/mo | €349/mo |
| Self-hosted proxy, multi-server, unlimited contracts, up to 1,000 policies in force | ✓ | ✓ |
| 8 runtime security subsystems · kill switch · cost ceiling | ✓ | ✓ |
| Dashboard (14 pages) · Insights (23 recommendation types) | ✓ | ✓ |
| **Tamper-evident audit chain + live verification** | ✓ | ✓ |
| Chain keyed to a host secret — signing keys **not** derivable from an exported bundle | - | **✓** |
| **Readiness badge** (16-check EU AI Act assessment) | ✓ | ✓ |
| System events viewer · CSV export of actions | ✓ | ✓ |
| Embedded rule baseline (firewall + PII) | ✓ | ✓ |
| Retention horizon of action content (the chain itself stays whole) | 30 days | 184 days |
| **EU AI Act compliance engine (7 articles) + reports + insurability** | - | **✓** |
| **GDPR erasure with PDF certificate, purge query and Erasures page** | - | **✓** |
| **Signed rule manifest (firewall, PII) + local overlay** | - | **✓** |
| Policy simulation · contract validation · policy and contract version history | - | **✓** |
| Incident replay & narrative · forensic export (with the SHA-256 of its content) | - | **✓** |
| One-click Apply · webhooks, Slack & email alerts | - | **✓** |

Past the retention horizon, a pass erases expired content until nothing is owed, yielding to the chain so its own unsealed leaves stay under half of what the boot was measured replaying, at the default settle. A deployment whose actions expire faster keeps content past its horizon, and every pass that falls behind leaves a record of what it owes, sealed whenever the chain can stamp it.

On both tiers the chain detects tampering by recomputation: edit a field the chain commits, such as a decision or the parameters, and the hashes stop reproducing. It does not commit the evaluation trace. The tiers differ in *authorship*. Pro mixes a host secret into the deployment seed, so the keys that sign events cannot be reconstructed from anything the bundle carries. Free derives that seed from the `instance_id` alone, and the bundle carries the `instance_id` — so on Free the signature layer proves integrity, not authenticity: a holder of the bundle can derive the same keys. Treat Free's chain as tamper-evident against edits, not as proof of who wrote it. A chain that moved from Free to Pro keeps its Free part: the leaves up to the move stay signed under the Free keys.

Self-hosted. **No per-agent pricing. One license covers three concurrent deployments. A public, flat price** - no "contact sales" to see a number. Enterprise (SSO, DPA, SLA, extra frameworks): [contact us](https://pylae.net/pricing).

[See plans →](https://pylae.net/pricing)

### Rotating a license, and the one file to back up

```bash
pylae license status                      # what you have, and what an outage would leave you
pylae license rotate --key pl_lic_...     # confirm the new key, then write it
```

**Rotating costs you nothing in evidence.** The audit chain is anchored to the deployment's instance, not to the license: the same identity, the same seed, the same fingerprint before and after. Everything already written stays verifiable, and a bundle exported before the rotation verifies after it.

`rotate` confirms the new key with the licensing server **before** touching `pylae.yaml`. That order is the reason the command exists. The offline grant that lets a licensed deployment reboot through a licensing outage is bound to the key that earned it, so the moment the key changes the old grant stops applying — and a key that was never confirmed leaves nothing in its place. If the server is unreachable, `rotate` refuses and says so, and the deployment keeps working on the key it already had. A successful rotation writes the new grant too, so the next boot needs no network within the grant's grace and before its expiry — `rotate` and `status` say until when — unless the chain has not yet moved from Free to Pro: the boot that moves it needs the licensing server reachable, and without it that boot stops, deleting nothing.

`status` answers the question before it becomes an incident: whether a grant is persisted for the key you are actually configured with. A key edited into the YAML by hand has none until it is confirmed, and nothing else tells you until a boot coincides with an outage.

**Back up the host secret.** On Pro, `security.host_secret_path` (default `/var/lib/pylae/host.secret` on Linux, `/usr/local/var/pylae/host.secret` on macOS, `%ProgramData%\Pylae\host.secret` on Windows) is what makes the chain's signatures *authorship* rather than just integrity — the signing keys cannot be derived from an exported bundle precisely because that file never leaves the host. That is also why there is no recovery path: a way to reconstruct it would be a way to forge with it.

Losing it does not invalidate the evidence you have already exported, and it does not corrupt the database. What it ends is the ability to keep signing under the same authorship. Export the chain (`pylae chain export`) to preserve what exists, then start a fresh database; the new deployment gets a new secret and a new identity, and the exported bundle remains independently verifiable: its Level 1 check needs no key, and its Level 2 check needs the key the lost secret derived, so keep the `REPORT.md` the export wrote. Keep the backup somewhere that is **not** the directory holding `storage.path` — one backup carrying both the database and the secret hands its holder the ability to forge, not merely to read. Pylae warns at boot when the two share a directory.

**Keep the host secret's directory writable.** On both tiers, Pylae keeps the anchors that vouch for the chain's in-flight writes in that directory (`PYLAE_HOST_SECRET_PATH` when set and not empty, else `security.host_secret_path`, else the default) — Free too, where no secret is kept — so it must be writable by the user Pylae runs as. Once the chain-owner slot names an anchor, a stop that cannot write its own last one is not clean: `pylae compact` and `pylae migrate` refuse, and name the directory when that write failed, as they resolve it themselves: run them with the service's configuration, environment and working directory.

## API Keys

| Scope | Permissions | Use Case |
|-------|-------------|----------|
| `admin` | Full access | Dashboard, management |
| `read_only` | Every read of the dashboard API (`GET`), save those only `admin` may make | Monitoring integrations |
| `agent_only` | MCP proxy only | Agent connections |
| `webhook` | Approve or reject escalations with each one's approval token, which an admin reveals | External approval systems |

```bash
pylae key-gen --scope admin --name "Dashboard"
pylae key-gen --scope read_only --name "Monitoring"
```

Keys are shown once at creation and stored as HMAC-SHA256 hashes keyed with a rotational server-side pepper. Prefix: `pl_sk_`, then the scope's own: `ad_`, `ro_`, `ag_` or `wh_`.

### Registering an agent

Since v0.2.1 `reject_unknown` defaults to **true**: a `clientInfo.name` with no agent row is refused at `initialize` instead of being auto-registered. Auto-registration is what makes the per-agent kill switch optional on a transport that carries no credential — `pylae stdio` lets the client pick its own name, so a stopped agent relaunches under a new one and no stop names it.

Two forms, and on stdio only one of them works:

```bash
pylae agent add my-bot                    # the name may connect
pylae agent add my-bot --key <key-id>     # ...and only this credential may present it
```

**Use the keyless form for `pylae stdio`.** A name *assigned* to a credential is refused to a claim that carries none — deliberately, so a local process cannot walk into an identity you handed to a key — and a stdio claim never carries one. Assigning a name you then connect to over stdio locks it out permanently.

The `--key` form takes the `Key ID` line `pylae key-gen` prints, and the key must be `agent_only` (the data plane admits no other scope, so any other kind could never be exercised). Re-running either form changes nothing.

```bash
pylae agent list                          # who is on the register, and what is assigned
pylae agent remove my-bot --yes           # take a name off it
```

`remove` **retires** the row rather than deleting it: every action references its agent by id, so the row has to survive for that history to stay attributable — a forensic export of a retired agent still prints its name. What the retirement releases is the name and its credential, both immediately reusable. It is not an emergency stop: a running daemon keeps that agent's cached sessions until they expire, and an open session keeps serving. Use the kill switch to stop an agent now.

Upgrading an existing deployment is not disturbed: only names with **no row** are refused, and agents that have connected before already have theirs. Set `reject_unknown: false` to restore auto-registration.

## Troubleshooting

```bash
RUST_LOG=pylae=debug ./pylae start   # verbose logs
./pylae validate --config pylae.yaml # check config before starting
```

## Verify & contribute

Pylae's core is **closed-source**: the binary is free to run (see License), but the source is private, so a fork can't repackage the product. You don't verify Pylae by reading its code — you verify its **output**: every release is cosign-signed and ships an SBOM (verifiable supply chain), and the audit chain has an open, independently checkable evidence format. What's open:

- **[`pylae-verify`](https://github.com/pylaelabs/pylae-verify)** (Apache 2.0) - an independent, open-source verifier for the audit-chain evidence format, with [signed releases](https://github.com/pylaelabs/pylae-verify/releases) from v0.2.0 on. Contributions will be welcome on the verifier and the format spec.
- **Bug reports & feature requests:** [GitHub Issues](https://github.com/pylaelabs/pylae/issues)
- **Security vulnerabilities:** [SECURITY.md](SECURITY.md) - private disclosure, do not open public issues

## License

The Pylae binary is proprietary (closed-source), distributed under an end-user license: the Free tier is free for any use, including commercial; Pro requires a license key. The `pylae-verify` verifier ([releases](https://github.com/pylaelabs/pylae-verify/releases)) and the evidence-format spec are Apache 2.0. Full terms: [LICENSE](LICENSE).

---

<p align="center">
  Built by <a href="https://pylae.net">Pylae</a><br>
  <sub>Pylae™ trademark application filed with the Spanish Patent and Trademark Office (OEPM).</sub>
</p>
