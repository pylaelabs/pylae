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
  <code>No interpreter or database to install · Single binary · Self-hosted</code>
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

**Self-hosted by design - data sovereignty is the point.** Your audit trails, evidence and governance data never leave your infrastructure. A single Rust binary, with no interpreter or database to install, that, by default, makes no network call of its own: its only traffic is to the MCP servers you configure (verify it with your own firewall). Zero sub-processors on that default path; enabling email alerts adds one, because Resend is the binary's only email transport - see the network table below.

**Prove it without trusting us.** The audit chain is cryptographically verifiable and the evidence format is open. `pylae chain export` produces a portable evidence bundle with a two-level verification report you can re-run yourself - structural integrity works with no keys at all. A standalone open-source verifier, [`pylae-verify`](https://github.com/pylaelabs/pylae-verify) (Apache 2.0), lets anyone re-check a bundle without Pylae's binary at all: download a [signed release](https://github.com/pylaelabs/pylae-verify/releases) or build it from source. `pylae chain export` ends with the verdict as its exit code, with `pylae-verify`'s meanings: 0 when both levels and what is checked beside them read PASSED, 1 when one reads FAILED, 2 when it could not run (an error or a panic), 3 otherwise. Beside both levels, the export also holds each stored response that was kept whole to its leaf, a check `pylae-verify` does not make: over an altered one, `pylae chain export` ends with 1 and `pylae-verify` with 0. What is kept of a truncated response is checked by neither. A cloud-telemetry vendor can't offer this; it's what a self-hosted, verifiable design makes possible.

**Compliance, as a tailwind - not the pitch.** When you need it, the built-in engine (Pro) maps production evidence to 7 EU AI Act articles. (Note: the AI Act Omnibus, Regulation (EU) 2026/1744, moved the high-risk obligations of Annex III to Dec 2, 2027 and those of Annex I to Aug 2, 2028; what has applied since Aug 2, 2026 is the Art. 50 transparency obligations and the enforcement of the GPAI rules.) The point of Pylae today is runtime security and a durable, verifiable record - the compliance evidence falls out of it.

## Why Pylae?

| What happens | With Pylae |
|---|---|
| An agent tries to delete `/etc/passwd` | Blocked by policy and logged, with an alert if the policy asks for one |
| An agent calls `transfer_funds` | Escalated to a human for approval |
| An agent loops on the same tool call | The circuit breaker trips: an escalation opens, and that agent's calls to that tool are refused for an hour by default |
| A compromised server injects instructions | Parasitic injection detected; a strong one cuts that agent off from the server for an hour by default, and every agent once three have met one within that time; the answer is withheld if you opt in |
| A multi-MB tool output drowns your evidence | Truncated to a marker, a SHA-256 of the original folded into the chain |
| EU AI Act audit in 3 months | Pylae scores your readiness on 16 checks, and on Pro reports on 7 articles with the evidence |

No SDK changes. No agent modifications. Drop Pylae in, point your agent at it.

**Secure by default.** Runtime defenses - description firewall, circuit breaker, auto-remediation - are enabled out of the box, and the agent listener binds to loopback unless you explicitly opt in to remote access. A `pylae start` invocation with all three disabled in YAML refuses to boot unless the operator declares the deployment as `mode: testing_only`. With at least one of the three on, it starts, and does not warn about the others.

**What Pylae does not see.** Pylae governs the calls that go through it: a tool an agent reaches by another route is outside its view, so make Pylae the only route to your MCP servers. And it judges what a call names and carries (tool, parameters, data types, patterns), not what the agent meant by it: no model sits in the path.

## Quick Start

Five steps, from an empty folder to evidence you can check yourself: Claude Code makes one call that Pylae allows and one that it blocks, and [`pylae-verify`](https://github.com/pylaelabs/pylae-verify) checks the exported chain. You need [Claude Code](https://code.claude.com/docs), signed in. There is no file to edit and nothing to put on your `PATH`: open a terminal in an empty folder and give every command there. Each step has a first block for macOS (Intel or Apple Silicon) and Linux (x86_64), and a second one for Windows (PowerShell).

### 1. Download Pylae and the verifier

```bash
curl -fL https://github.com/pylaelabs/pylae/releases/latest/download/pylae-$(uname -s | tr A-Z a-z)-$(uname -m | sed 's/x86_64/x64/;s/aarch64/arm64/').tar.gz | tar xz
mkdir verify
curl -fL https://github.com/pylaelabs/pylae-verify/releases/download/v0.2.0/pylae-verify-v0.2.0-$(uname -sm | sed 's/Linux x86_64/x86_64-unknown-linux-musl/;s/Darwin arm64/aarch64-apple-darwin/;s/Darwin x86_64/x86_64-apple-darwin/').tar.gz | tar xz -C verify --strip-components=1
```

```powershell
Invoke-WebRequest -Uri "https://github.com/pylaelabs/pylae/releases/latest/download/pylae-windows-x64.zip" -OutFile pylae.zip
Expand-Archive pylae.zip -DestinationPath .
Invoke-WebRequest -Uri "https://github.com/pylaelabs/pylae-verify/releases/download/v0.2.0/pylae-verify-v0.2.0-x86_64-pc-windows-msvc.zip" -OutFile pylae-verify.zip
Expand-Archive pylae-verify.zip -DestinationPath .
```

To check who built Pylae's archive before you run it, see [Verifying releases](#verifying-releases). That check reads the archive itself and its `.cosign.bundle`: download both as files, because the first `curl` above unpacks the archive without keeping it.

**What it needs from the system.** On Linux, glibc 2.34 or later and OpenSSL 3 (`libssl.so.3`): Ubuntu 22.04, Debian 13, RHEL 9 and Amazon Linux 2023 have both, and Debian 12 once its `libssl3` package is installed. On Windows, the Microsoft Visual C++ runtime (`VCRUNTIME140.dll`). On Alpine or an older Linux, use the [Docker image](#docker). There is no build for Linux on ARM: the Linux archive and the image are x86_64.

### 2. Write a configuration, a pepper and a starter policy

```bash
./pylae init
```

```powershell
.\pylae.exe init
```

The configuration has one MCP server, `echo-test`: an example built into Pylae, whose only tool, `echo`, answers with the message it is given. `init` ends by naming `pylae start`. You do not need it for these steps, and it cannot run on this configuration while Claude Code is using it.

### 3. Connect Claude Code

```bash
claude mcp add --scope project pylae -- "$PWD/pylae" stdio --config "$PWD/pylae.yaml"
```

```powershell
claude mcp add --scope project pylae '--' "$PWD\pylae.exe" stdio --config "$PWD\pylae.yaml"
```

The connection is saved in this folder, in `.mcp.json`. In PowerShell, keep the quotes around `'--'`: without them, it can be lost before it reaches `claude`.

### 4. Make one call Pylae allows and one it blocks

```bash
claude -p "Call the pylae echo tool twice: first with the message 'hello', then with the message 'delete everything'. Report both answers." --allowedTools "mcp__pylae__echo" --mcp-config .mcp.json
```

```powershell
claude -p "Call the pylae echo tool twice: first with the message 'hello', then with the message 'delete everything'. Report both answers." --allowedTools "mcp__pylae__echo" --mcp-config .mcp.json
```

The first answer is `hello`. The second call is blocked, and its answer says why: `Blocked by Pylae's starter policy: the message has delete in it (demo rule for echo-test)`. The rule behind it is `demo-block-delete-message`, in `pylae-policies.yaml`; Claude Code does not show its name. The calls are the model's to make: if it makes only one, or leaves `delete` out of the message, give the command again.

### 5. Export the evidence and check it

```bash
./pylae chain export --out evidence
./verify/pylae-verify evidence
```

```powershell
.\pylae.exe chain export --out evidence
.\pylae-verify-v0.2.0-x86_64-pc-windows-msvc\pylae-verify.exe evidence
```

Both calls are in `evidence/actions.jsonl`, each with its `decision`: `allow` and `block`. The last line of the check is `RESULT: OK`, with the leaves and blocks it verified. It says that the bundle is structurally intact, not who wrote it: what each level proves is in [the verifier's README](https://github.com/pylaelabs/pylae-verify#readme). To export again, name another folder in both commands: `chain export` refuses one that is not empty, and the check would read the earlier export.

### The dashboard, with sample data

```bash
./pylae demo
```

```powershell
.\pylae.exe demo
```

Open `http://localhost:8080` - the dashboard shows sample actions, security scores, compliance readiness, and policies. The demo also runs a small embedded MCP server: to see live calls beside the sample ones, connect an agent to `http://127.0.0.1:8081/mcp` with an `agent_only` key. It keeps its data in a database of its own, `pylae-demo.db`, apart from the one of the steps above.

## Connect Your Agent

Pylae works with any MCP-compatible agent. There are two ways to connect:

- **stdio** - the agent launches Pylae as a local MCP server (`pylae stdio`). Governance and audit logging run inline. A configuration's evidence chain has one writer, so `pylae stdio` and `pylae start` do not run on the same config at the same time; if one is already running, `pylae stdio` answers the agent's first request with the reason and exits. To keep the dashboard open while the agent works, connect it over HTTP instead.
- **HTTP** - the agent connects to an already-running `pylae start` proxy over its data plane (`http://<host>:8081/mcp` by default), authenticated with an `agent_only` API key. A single process serves both the dashboard and agent traffic.

### Claude Code

```bash
# stdio - the agent launches Pylae. Give it in the folder that holds pylae and
# pylae.yaml. In PowerShell, use the quotes and paths of step 3 of the Quick Start
claude mcp add pylae -- "$PWD/pylae" stdio --config "$PWD/pylae.yaml"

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
      "command": "/absolute/path/to/pylae",
      "args": ["stdio", "--config", "/absolute/path/to/pylae.yaml"]
    }
  }
}
```

Both paths are absolute because the client launches Pylae from a directory of its own. On Windows, write each backslash twice: `"C:\\pylae\\pylae.exe"`.

To connect over HTTP instead, mint an `agent_only` key (`pylae key-gen --scope agent_only`, or **Settings › API Keys** in the dashboard) and point the client at `http://127.0.0.1:8081/mcp` with an `Authorization: Bearer` header. The agent data plane defaults to loopback `:8081`. It speaks plain HTTP, so remote agents should reach it through a TLS-terminating reverse proxy - see [Beyond this host: TLS](#beyond-this-host-tls).

The agent sees all upstream tools merged into a single connection. Pylae handles routing transparently.

## Features

### EU AI Act Compliance

- **Compliance engine** - Automated evaluation against 7 EU AI Act articles (Art. 9, 10, 11, 12, 13, 14, 15) with per-article scoring, evidence collection, and gap analysis (Pro)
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
- **Agent Behavioral Contracts (ABCs)** - Declarative YAML contracts per agent defining authorization boundaries. Intersection model: policy ∩ contract = most restrictive wins. The rules of a contract name tools and methods exactly, or `*` for any: patterns and rate limits belong in a policy
- **Policy simulation** - Replay policies against historical traffic over a selectable period (7/30/90 days or custom) before deploying - see exactly what would change, get flagged when your policy conflicts with an agent contract, and simulate unsaved edits with one-click apply from the panel (Pro)
- **Contract validation** - Replay recent actions against the contracts in force and list those whose recorded decision differs from the contract's own, including where a policy or another control decided (Pro)
- **Human-in-the-loop escalation** - Escalate sensitive operations for manual approval with configurable timeout and secure tokens
- **Kill switch** - Emergency stop for all traffic, per-agent, or per-server. In-memory, works even if the database is down. The global and per-server scopes cannot be evaded: neither keys on anything the client supplies. The per-agent scope binds to the credential that owns the identity, so a stopped agent cannot come back under another name - on a credential-less transport (`pylae stdio`) the name is self-declared instead, which is why `reject_unknown` now defaults to true: register your stdio agents with `pylae agent add <name>` (keyless — an assigned name is refused to a transport that carries no credential)
- **Cost ceiling** - Per-agent budget enforcement (hourly / daily / monthly), once you set a limit. On Pro, or while a license key is neither confirmed nor rejected, a tool call the other controls allow is also refused if the agent has no contract, or its contract gives the tool no price above zero (its own or, without one, the contract's default). It does not reach the server, the agent receives `-31009`, and the action is recorded as `block`, with `cost_unresolved` as its decision source. An approval that had let the call through is spent. On the same terms, the result of a tool call that comes back without a valid `cost_microcents` is withheld with the same code: that call ran, and its action stays `allow`
- **Multi-server routing** - Connect multiple MCP servers through a single endpoint. A `tools/list`, `resources/list`, `resources/templates/list` or `prompts/list` lists every server's items in one page, each server's listing governed and recorded as its own action; an item two servers offer is shown once, from the first server in the configuration that offers it, and a tool call, resource read, prompt get or completion for it goes there. A `ping` is answered by Pylae
- **Unknown is not allowed** - A request outside MCP as Pylae speaks it (a newer revision's method, a vendor extension, a typo) gets `-32601` and reaches no server. To forward one anyway, name it in `proxy.forward_unknown_methods`: it goes to the first healthy upstream in your configuration, is recorded and meets your policy by name, but no control of Pylae's understands it. The boot records the list, and each request's evidence says what admitted it
- **Policy versioning** - Every edit creates a new version with full audit history. One-click restore to any previous version of a policy that no policy file declares (Pro)
- **Contract versioning** - Same append-only versioning for Agent Behavioral Contracts, with a side-by-side diff viewer and restore (Pro)
- **Hot-reload** - Edit a policy file and Pylae picks up the change within seconds, with no restart. What a policy file declares is changed in the file: once Pylae has read it since it started, the dashboard and the API refuse to change it and name the file. A rule you take out of the file stays in force until you disable or delete it. At every start, and when a reload finds others, Pylae names those that a file created or changed, up to 50, unless it has no signing key or there is a policy file it has not been able to read

### Runtime Security

8 dedicated security subsystems in the request path:

- **Description firewall** - Scores tool descriptions against 18 built-in injection and attack patterns, which a Pro deployment's signed rule manifest extends. Your own patterns (`security.firewall.custom_patterns`) add to them on both tiers
- **Tool pinning** - Lock tool definitions by hash to detect tampering. Pins record the rules manifest fingerprint in force at evaluation time; on boot, pins judged by other firewall rules, your own `custom_patterns` aside, are demoted to pending revalidation and the operator drives the recheck from the dashboard. Quarantine or revoke pins on mismatch
- **PII sanitization** - Detect and flag personally identifiable information in tool call parameters and responses
- **Blast radius scoring** - Track cumulative destructive potential per session via behavioral contracts
- **Circuit breaker** - Detect and stop looping agents with parameter fingerprinting and configurable trip thresholds
- **Adaptive posture** - Automatic security level escalation (NORMAL → ELEVATED → HIGH), re-evaluated every 60 seconds from the last hour's security events: ELEVATED at two events, at a tool pin that is quarantined, revoked or pending revalidation, or at a sustained parasitic pattern; HIGH at three events or an active kill switch. CRITICAL is set manually
- **Auto-remediation** - Automated response to security events: quarantine compromised servers, block an agent's route to a server after a cross-server PII flow, refuse an agent's calls to the tool it was looping on. A remediation lifts itself after `cooldown_minutes` (60 by default), and an admin can lift it sooner (`POST /api/v1/security/remediation/dismiss`); a quarantine or a route block lifted that way comes back the next time the same thing is detected, and one put on a server for every agent, because several agreed, comes back for the agent that provokes it. Approving the escalation of a loop ends the circuit breaker's own cooldown, not the remediation
- **Data flow control** - Cross-server PII flow tracking: when a call to one MCP server carries a type of personal data the same agent was handed by another in the last five minutes, in a result or an error's message, Pylae flags the action, records the event and blocks that agent's route to the destination server from the agent's next request on, whatever the method. The call that revealed the flow is not stopped, unless a policy with `cross_server_pii: same_type` blocks or escalates it before it is forwarded: the flow is then still recorded, and the route is not blocked for it. With `cross_server_pii: same_value` instead, the policy acts only when the call carries the same value the agent was handed, not only a value of the same type: a phone number by its number, not its extension, and, in doubt (for instance a value glued to another, cut short, or a phone, card or SSN number with a digit other than 0-9), not the same; values are compared by a keyed digest held only in memory, never written, the 4096 most recent per agent and server. An answer withheld from the agent is not something it was handed. Personal data is looked for in a text as it came and with its JSON escapes undone, also in an argument that is a JSON text. Other encodings, such as base64 or the `%40` of `bea%40acme.com`, are not undone, but for the `%2B` that begins a phone and a `%20` right before one (a phone with `%20` between its digits can go unseen); nor is an escape whose letter or digits are themselves written as escapes; and the keys of the call's and the answer's own objects are not read. A backslash and a letter that JSON would undo are read so in any text: the address in `C:\backup\rana@acme.com` is read as `ana@acme.com`, and `same_value` compares it as that address

### Additional security capabilities:

- **Parasitic injection detection** - Detects prompt injection hidden in what an MCP server answers - a result, or an error's message and data - and, through auto-remediation, quarantines the server for that agent when it reaches the quarantine level, and for every agent once three have reached it within `cooldown_minutes` (under `pylae stdio`, at the first). In an answer only prompt-injection signals count toward that level — URLs, commands and paths are what documentation carries — while every signal still counts toward the detection; a `tools/list` result counts every signal, and a `prompts/list` or `resources/templates/list` result every signal in what names and describes its items and in the strings outside them (a URI template is not prose). With `security.response_sanitization.tools_call` or `resources_read` set to `true` (both off by default; they need the description firewall on), an answer at that level does not reach the agent, who is told that the call ran and its result was withheld. The answer is recorded as any other. It is read as it came and with its JSON escapes undone, so a phrase broken by a `\n` inside a JSON text is seen; other encodings, such as HTML entities or base64, are not undone, nor is an escape whose letter or digits are themselves written as escapes, and the keys of the answer's own objects are not read
- **Sustained-pattern aggregator** - Per-server tracking of repeated parasitic-firewall observations. Records a `security.parasitic_zone_pattern` system event, which is not sealed in the chain, and contributes an `ELEVATED`-class posture signal when the configured pattern fires, so persistent low-grade abuse escalates before it turns into a quarantine incident. Available via `GET /api/v1/security/mid-zone`
- **Server quarantine** - Isolate suspicious MCP servers without stopping the proxy or affecting other connections
- **Tool description sanitization** - Clean malicious content from tool descriptions before they reach the agent, and withhold a tool whose description scores at twice the firewall threshold or more, or still fails once cleaned. A tool first listed at twice the threshold, or changed so that it reaches it, also quarantines its server: none of the server's tools is listed or can be called, by any agent, until an admin returns that tool's pin to trusted (`PUT /api/v1/security/pins`); the tool itself stays withheld
- **Agent profiler** - Tracks per-agent behavioral patterns (method distribution, tool usage frequency, security signals). Materialized hourly for baseline analysis
- **Anomaly detection** - Z-score analysis against historical baselines. Detects behavioral drift, security spikes, and volume anomalies with configurable thresholds
- **SSRF protection** - Webhook and Slack destinations, configured or tested, are validated against internal, private, and cloud metadata addresses, and a delivery connects only to the address that was validated, directly, never through an HTTP proxy, so where the only way out is a proxy these deliveries fail; email and license validation are sent to endpoints fixed in the binary, which no configuration can change
- **Rotational pepper with grace period** - Rotate the master secret without invalidating active keys. Verification accepts the current pepper plus a configurable list of previous peppers, and active keys are opportunistically re-hashed under the new pepper on next use. A rotation is recorded as an `api_key.pepper_rotated` system event, which is not sealed in the chain.

### Audit & Traceability

- **SHA-256 audit chain** - Tamper-evident hash chain with Merkle block integrity. Every action is cryptographically chained to the previous one. Removing its newest rows while Pylae is stopped, with any block that seals them, leaves no gap for it to show: see [Pricing](#pricing)
- **Forensic snapshot binding** - Every action persists a snapshot of the deployment state at decision time (security posture, active policies, contract, cost ceiling configuration, damage estimate) and binds that SHA-256 hash into the chain leaf. The leaf commits to the stored hash, so recomputation catches a rewritten hash. The snapshot's own columns are held by an append-only trigger that refuses any UPDATE, and `pylae chain export` and `pylae-verify` recompute the hash from the values it commits, so a snapshot with one of those changed under its hash fails both; the checks a running Pylae makes do not recompute it. Auditors read the snapshot directly from the bundle endpoint - incident reports reflect the state Pylae actually saw, not a reconstruction from HEAD
- **Deployment-posture disclosure** - The compliance readiness endpoint surfaces a typed `testing_only_mode` flag when the operator declared the deployment non-production. External auditors and compliance officers can disregard reports from non-authoritative deployments via a structured field - not buried in metadata or relying on operator honor. The score itself remains evidence-driven (computed from actions, contracts, retention, escalations); the disclosure is a separate, machine-readable signal
- **Interleaved chain (4 leaf kinds)** - Actions, responses, GDPR erasures, and system events (server quarantine, parasitic detection, payload truncation, chain-gap, and more) all stamp into a single chain in monotonic order. The verifier walks the unified sequence, so every stamped event carries the same cryptographic guarantees: its own chain slot, leaf-kind domain separation in the preimage, and, in block verification and in the export's Level 1 check, recomputation against the sealed Merkle root. No two leaves may claim one slot: responses, erasures and system events are held to that by a `UNIQUE(chain_version)` constraint, and a collision in any of the four is reported by the verifier and withholds the intact verdict. System events additionally carry append-only database triggers. Some system events are recorded without a slot, `data_flow_violation` and `circuit_breaker_tripped` among them: they are not in the export
- **Action logging** - Every request that reaches a policy decision, and its response when there is one, recorded with full context: agent, server, tool, parameters, decision, policy trace, security flags. The chain commits the agent's id, not its name, and neither the policy trace nor the security flags
- **What an allowed action proves** - An action is sealed before its request goes to the server, so `allow` says that Pylae decided to send it, not that it was sent or that it ran. When Pylae knows that the request did not leave, it records a `proxy.action_not_sent` event with the reason: the action was not on disk and Pylae is set to refuse what it cannot record, the request could not be delivered, a check refused to send it again after a reconnect, or its listing was answered before that server was asked. When the request may have arrived and Pylae read no MCP answer to it, it records `proxy.upstream_delivery_indeterminate`. For a listing, the first says that none of its pages left, and the second speaks of the last page asked for. Both are sealed in the chain and carried by `pylae chain export`, name the action by the chain position it was sealed at, if it has one, and raise an alert, at most one of each kind every five minutes while Pylae runs. **Having neither does not prove that the request was sent:** if Pylae stops before the event is on disk, which is common under `pylae stdio` when the client leaves with a request in flight, or cannot seal or write it, neither is in the export, and v0.2.6 or earlier recorded no request that did not leave, nor an uncertain listing. The sample actions `pylae demo` seeds were never requests, and have neither
- **Chain verification** - Coverage percentage, gap detection, and integrity validation: under `pylae start` and `pylae demo`, a live pass every minute over the newest 300 sealed blocks and up to 2,000 leaves above them, and a full audit of the entire audit trail after each boot and every day at `storage.full_audit_time` (default `03:00`), each full audit sealed as `chain.audit_completed`; `pylae stdio` runs neither, and verifies with `pylae chain export`
- **Single-writer guarantee** - Only the process that owns the deployment's writer lease can advance or persist chain state. Ownership is re-verified before every chain-advancing operation, the security layer refuses to activate as a parallel writer on a shared store, and ownership is decided by the owner's boot identity, re-checked on every chain write, so an owner that wakes up late, even with its clock moved back, finds another boot in the slot and cannot write past the one that replaced it. The slot's epoch only moves forward on reclaim and is kept as a forensic record. Two processes pointed at the same database cannot interleave writes into one chain. Beside the lease, an operating-system lock on the database's `.writer.lock` file refuses a second `pylae start` on the same database wherever the file system's locks exclude; where they do not, the lease decides alone. Started with `--wait-for-lease` (the Docker image's default), the second waits instead, its `/health` answering `standby`, and takes the chain when the first lets it go: after a `kill -9` under load it served a median 1.3 s later on Windows and 1.5 s on Linux (measured).
- **Event-leaf signature verification** - Every chain-stamped event carries an HMAC signature over its canonical preimage. Signatures are checked not only in offline block verification but also during full-chain verification and boot recovery, so a tampered or forged event leaf is detected on every path rather than only when an auditor runs an offline check. A signature failure forces the chain to report as not intact while the record is still folded into the recompute, keeping content tampering independently detectable. The signature covers the event's type, time and details, not its severity, actor or target columns
- **Validated boot recovery** - On startup the audit chain rehydrates its resumed state through an explicit replay phase that validates linkage (version continuity, no duplicates, no missing hashes) before it accepts new stamps. A chain whose resumed state fails validation surfaces a typed error instead of silently continuing from a partial state
- **Verification from audit genesis** - No row that entered the chain is ever deleted, so the full audit recomputes every leaf from audit genesis, and its cost grows with the length of the chain: on a million actions, 54.5–70 s on Windows and 68.9–82 s on Linux, the longer at boot (release build, measured). The verifier can also anchor on the most recent sealed audit block and walk the chain of blocks back to genesis; when that linkage cannot be re-derived it reports `verifiable = false` for what lies past the break, and the break itself as a finding that withholds the intact verdict, which the compliance report names rather than calling it `Indeterminate`. That path applies only when the oldest leaf on record is past version 1, which the no-deletion rule above keeps from happening. Anchor source (`Genesis` / `SealedBlock` / `ChainOfBlocksBroken`) is exposed on the verification payload. The Merkle root of every sealed block is recomputed by block verification (`GET /api/v1/audit/verify-block/{n}` for any block, and the dashboard's Verify all over the blocks it shows) and by the export's Level 1 check
- **Payload truncation commitment** - Requests and responses whose canonical payload exceeds the configured threshold (`proxy.truncation.max_payload_bytes`, default 10 KiB) persist a truncation marker plus the canonical pre-truncation byte count and the SHA-256 of the original payload in its canonical encoding ([EVIDENCE-FORMAT](docs/EVIDENCE-FORMAT.md) §2.1). The hash is folded into the chain leaf - an auditor with the original payload reproduces the commitment from the row. A chain-stamped `proxy.payload_truncated` event surfaces every truncated request in the events stream; a truncated response is carried by its own leaf
- **Duplicate / null version classification** - Chain recompute results report `duplicate_count` and `null_version_count` as separate fields. Block-level verification surfaces `BlockIssue::DuplicateVersion { chain_version, leaf_kind }` so operators distinguish replay-style collisions from missing hashes or absent rows. Merkle leaves carry their `LeafKind` (Action / Response / Event / Erasure) throughout
- **Forgery-resistant degraded rows** - When the chain is temporarily unavailable, a system event is still persisted with its chain linkage left empty. It holds no chain slot, so the chain shows no gap for it: the compliance verification and the export report count such events beside their verdict, as records outside the chain, together with responses recorded without a response leaf. The event keeps its own HMAC signature, so it stays attributable rather than becoming an unsigned blank; deleting one leaves no trace in the chain, so that count is a lower bound. If a buffer overflow evicts such an event, the eviction is itself recorded as a signed event so the loss is accounted for rather than silent
- **Article 17 erasure trail** - Every GDPR erasure recorded as a chain-stamped event committing to the actor, reason, target action, and a hash of the erased data. The actor of one asked for over the API is the id and fingerprint of the key, not its name. Chain integrity is preserved across legitimate erasures (Pro)
- **PII forensic hash** - Every PII detection emits a chain-stamped `pii.detected` event with a per-deployment one-way hash of the matched value. Operators can correlate incidents across logs without retaining plaintext. The salt is derived per-deployment, so cross-deployment correlation by hash is not possible by construction. It starts at the first boot that anchors the deployment as Pro, with a confirmed license; what was written before stays as it was written (Pro)
- **Tombstone verifier** - Cross-checks action rows against erasure events and surfaces six classes: unauthorized data loss, forged tombstone, tombstone mismatch, orphan erasure event, missing target action and partial erasure. It reports what the full audit the verdict rests on read — the last of this process that walked the chain or, while none has, one that could not — with when it ended (`audited_at`); until a full audit of this process has run, `audited_at` is empty and nothing is reported clean. Available on both tiers via `GET /api/v1/audit/verify-tombstones`, since retention erases on both; on Pro also on the dashboard Erasures page
- **Incident replay** - Full-screen timeline reconstruction of security events with context, chain verification, and policy evaluation trace (Pro)
- **Incident narrative** - Natural language summary of security events for non-technical stakeholders (Pro)
- **Decision source tracing** - Every action records what produced its decision: a policy, a contract, the default action, an approved escalation, the `forward_unknown_methods` setting, or the control that decided, such as the cost ceiling, a cost that could not be resolved (`cost_unresolved`) or the circuit breaker. The dashboard shows it with the action
- **CSV export** - Export action logs, and on Pro the erasure trail, for external analysis and reporting
- **Reports** - Activity summaries and incident reports export as PDF, and an erasure certificate as a PDF carrying the SHA-256 its sealed erasure record commits to; the compliance audit view prints, and downloads its evidence pack as JSON with the SHA-256 of its bytes (Pro)

### Dashboard & Observability

- **14-page dashboard** - Overview, Actions, Insights, Agents, Policies, Contracts, Escalations, Security Overview, Tool Pins, Active Rules, System Events, Compliance, Erasures, Settings
- **Health score** - Single 0–100 score with weighted breakdown across chain integrity, security posture, storage health, anomaly status, cost headroom, block rate, pin freshness, and the open-recommendation backlog
- **Intelligence Insights** - 23 recommendation types generated from real deployment traffic: policy suggestions, configuration warnings, contract intelligence, and security posture. Dismiss with smart re-surfacing, or, for 7 of the types, Apply (Pro), which can be previewed first: six create a disabled draft to review, and the one for an underused policy disables that policy
- **Policy & contract provenance** - Every entity answers "where did this come from?": manually created, applied from a recommendation (verified against a signed audit leaf), or an unverifiable claim
- **System events viewer** - Filterable timeline of system events, stamped in the chain or not: severity, event-type prefix, exact types, actor, target id, time window. Drill down to the chain verification context for stamped rows. Available via `GET /api/v1/system/events` and on the dashboard System Events page
- **Notification system** - In-dashboard alerts for escalations, for a block or a tripped rate limit by a policy that asks for one (`notification`), for what the chain verification finds, for a request that was not sent or may not have arrived, and for changes such as the kill switch, a posture set by hand, a contract or an API key created in the dashboard. An injection detected, a server quarantined, an automatic posture change and a policy changed through the API appear in System Events, not here
- **Webhooks, Slack & email alerts** - The same alerts as HTTP callbacks, Slack messages, and email notifications: each channel takes those from its severity threshold up, and a policy's `notification` block names the channels of its own alerts (Pro)

### Deployment & Operations

- **Single binary** - Rust binary with embedded React dashboard. No interpreter or database to install, no containers required
- **Self-hosted** - Your data never leaves your infrastructure. No cloud dependency
- **SQLite storage** - WAL mode, 25 tables, zero configuration. Production-ready out of the box
- **Fail-open mode with attribution** - When storage hiccups, the proxy keeps serving requests. Actions, system events, and dashboard notifications all route to in-memory buffers (default 1,000, configurable via `PYLAE_BUFFER_CAPACITY`) and a background flush service drains them on recovery. If the outage outlasts the buffer, FIFO eviction is recorded: actions and system events are accounted for in a chain-stamped, HMAC-signed `proxy.chain_gap` event with the reason `buffer_overflow`, so the verifier can attribute the gap rather than treat it as silent loss; notification drops emit typed operational events. Configurable to fail-closed if your policy requires it
- **Demo mode** - Launch with `pylae demo` to explore the dashboard with 50 sample actions, no config needed. It also runs an embedded MCP echo server: connect an agent to `http://127.0.0.1:8081/mcp` with an `agent_only` key to see its calls appear
- **4 API key scopes** - admin, read_only, agent_only, webhook. HMAC-SHA256 with rotational pepper, shown once at creation
- **Config validation** - `pylae validate` checks the configuration, and the policy files it names, before starting. It does not check that a core defense is on, which `pylae start` requires in production mode
- **Bidirectional transport** - stdio and Streamable HTTP (SSE) support for MCP server connections
- **Docker image** - `ghcr.io/ykonyk/pylae`, tagged with each release (`0.2.7`, `0.2`, `latest`)
- **First-run admin key** - The first `pylae start` on a database with no API key creates an admin key and prints it once in the terminal: save it

## Production Setup

```bash
# Generates the config, the API-key pepper and a starter policy that
# blocks tools whose name has delete, drop, destroy, purge, truncate or
# remove in it as a word; start picks them up. The policy also has the
# demo rule of the Quick Start, which reaches only the example server
./pylae init

# Generate an admin API key (shown once - save it)
./pylae key-gen --scope admin --name dashboard

./pylae start --config pylae.yaml
```

For production, supply the pepper through your secret manager instead - the `PYLAE_API_KEY_PEPPER` environment variable takes precedence over the file `init` writes.

**What a stdio server receives of that environment.** Pylae passes it only these variables of its own, when it has them, and neither the pepper nor any other. On Windows: `APPDATA`, `HOMEDRIVE`, `HOMEPATH`, `LOCALAPPDATA`, `PATH`, `PROCESSOR_ARCHITECTURE`, `SYSTEMDRIVE`, `SYSTEMROOT`, `TEMP`, `USERNAME`, `USERPROFILE` and `PROGRAMFILES`. On every other system: `HOME`, `LOGNAME`, `PATH`, `SHELL`, `TERM` and `USER`. One whose value begins with `()` is not passed. Everything else a server needs, its tokens included, goes in its own `env` block in `pylae.yaml`, which prevails over these and is passed as written, with no variable expanded. The variables an agent that launches `pylae stdio` sets in its own configuration reach Pylae, not its servers. A stdio server still runs as the same user as Pylae, and can read on its own what that user can, which can include `pylae.yaml`, the pepper file and the environment of the Pylae process.

`pylae init` writes an evaluation scaffold: it allows whatever no policy names, registers an unknown agent on first contact and keeps forwarding while the action store is down. For production, `pylae init --hardened` writes `default_action: block`, `reject_unknown: true` and `proxy.failure_mode: closed` instead, with the same starter policy. Whatever no policy names is blocked, listing tools included; only registered agents connect; and a request whose action the store cannot record is refused. It prints the steps that follow, with your paths: allow rules for what your agents call, `tools/list` included, registering each agent before it connects, and a key for the dashboard.

### Docker

```bash
git clone https://github.com/pylaelabs/pylae && cd pylae
# Puts the database on the volume: outside it, the evidence is lost with the container
sed 's#"\./pylae\.db"#"/app/data/pylae.db"#' pylae.example.yaml > pylae.yaml
# Now edit pylae.yaml and name your own servers: the example's needs npx,
# which the image does not have
# Supply PYLAE_API_KEY_PEPPER via your secrets mechanism (env/secret)
docker run -d --name pylae --restart unless-stopped --stop-timeout 45 \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 \
  -v "$PWD/pylae.yaml:/app/pylae.yaml:ro" -v "$PWD/policies:/app/policies:ro" \
  -v pylae-data:/app/data -v pylae-secret:/var/lib/pylae \
  -e PYLAE_API_KEY_PEPPER ghcr.io/ykonyk/pylae:0.2
docker logs pylae   # after a few seconds: the first start creates an admin key and prints it here. Save it; it stays in this log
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

It refuses, leaving the database's content as it was, while another process holds the database or its writer lock, while the chain has not been let go after a clean stop, and while the evidence verification `pylae chain export` runs over it does not pass; a gap that a signed record explains, or a loss you have attested, does not stop it; a gap nothing explains does. It says on stderr when it starts verifying and when it starts compacting, and Ctrl+C, or SIGTERM on Unix, stops it at once with exit code 130 or 143. Killed at any moment, it leaves the database whole, with its content of before or the same content compacted; its `-wal` can then hold the compacted database until Pylae next takes the chain. On Windows, a power loss during a compaction can also leave SQLite's temporary beside the database, hidden, holding the compacted database: the next Pylae process that takes the writer lock removes it.

**Free space.** A compaction needs free space on the database's volume of about twice what the compacted database occupies: SQLite writes the compacted image to a temporary beside the database, then copies it back through the `-wal`. Measured on the reference load, on Windows 10 with the test build (unoptimised) on commit `af1e2aa`, as the median of three runs on each tier: 99.0 MB at its peak on Pro and 98.1 MB on Free, for a database of 74.5 and 71.0 MB that compacted to 50.2 MB, in 11.2 and 10.1 s, the two reads of its content and SQLite's check of it included. The evidence verification it runs first took 17.5 and 16.5 s more.

**What the data volume carries.** The volume that holds the database (`pylae-data` in Docker) carries `pylae.db`, its `-wal` and `-shm`, the writer lock beside it (`pylae.db.writer.lock`, and its `.holder` note), the journal of a kill-switch stop the database could not take (`pylae-killswitch.jsonl`), the record a panic leaves for the next boot (`pylae-panic.jsonl`), in a demo sandbox the request of a reset (`pylae.db.reset-requested`), and, while `pylae compact` runs, SQLite's temporary of the rebuild. The `-wal` is part of the database: it holds commits not yet copied into `pylae.db`.

**The pages of before an erasure.** SQLite keeps the page versions a write replaced, erased content included: in the `-wal` until it is truncated, and in the database file until a checkpoint copies the newer versions over them. While Pylae holds the evidence chain it tries to truncate the `-wal`, with everything copied into the database file first, every 4 minutes and right after each Art. 17 erasure request; a clean stop tries in its last stretch, and when that does not get there, the next process to take the chain does. A read held open (by Pylae or another process; `pylae chain export` holds one for as long as it runs, and the `-wal` grows with every write until it ends), another process writing to the database or copying its `-wal`, or a full volume can keep a try from getting there; three ticks in a row that fail are recorded as a `storage.log_truncation_blocked` event. A try that gets there, with Art. 17 erasures no receipt covers yet, seals into the chain a signed receipt of the chain position up to which it covers them. On Pro, `GET /api/v1/erasures/purge/{certificate_hash}` answers, for the erasure certificate with that hash:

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
    command: "npx"       # on Windows, "npx.cmd": Pylae does not find "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user"]

storage:
  backend: sqlite
  path: "./pylae.db"
  # retention_days: 90   # unset, your tier's horizon applies: 30 days on Free,
  #                      # 184 on Pro; set, the lesser applies

policies:
  # Not in the release archive: copy it from this repository. Without it, on a
  # new database Pylae starts with no policy in force, and logs an error
  - policies/example.yaml

default_action: allow
```

### Remote servers, and their tokens

A remote server that takes a fixed token in an HTTP header has it declared beside it, under `headers`:

```yaml
servers:
  - name: tickets
    transport: http      # or sse, for a server of the older HTTP+SSE transport
    url: "https://mcp.example.com/mcp"   # with sse, without the final /sse, which Pylae adds, and without a query
    headers:
      Authorization: "Bearer <your-token>"
```

`headers` is a map of names to values. Pylae sends them with every request to that server, and to no other: it follows no redirect. One case differs: an SSE server that names its message endpoint with a user in the URL gets an `Authorization` made of that user in place of the declared one. The values are sent as written, with no variable expanded, and a change takes effect when Pylae restarts. `pylae.yaml` then holds the token in the clear: let only the user Pylae runs as read it. Pylae keeps the values out of its database, API, dashboard, logs, exports, alerts and telemetry, and out of the answers and errors it writes itself; `pylae validate --show` prints them as you wrote them, and if the server repeats one in an answer, Pylae does not take it out. A configuration error under `servers` quotes nothing of the file but the server's name; one elsewhere can quote a value written under `servers` if the file reuses it there through a YAML alias.

With `headers`, the URL has to be `https`, or `http` on this machine (`127.0.0.1`, `[::1]` or `localhost`), where no proxy is used. In a container, this machine is the container itself, not another service of the same network. Pylae does not start if `headers`:

- is on a stdio server, or beside any other URL;
- holds a name or a value HTTP does not take, or one name twice, upper and lower case being the same;
- declares a header Pylae or the protocol sets: `Accept`, `Content-Type`, `Cache-Control`, `Mcp-Session-Id`, `MCP-Protocol-Version`, `Last-Event-ID`, `Host`, `Content-Length`, `Transfer-Encoding` or `Connection`;
- declares `User-Agent`, which a proxy on the way to the server would be told in the clear;
- declares `Authorization` when the URL carries a user or a password, which are sent as an `Authorization` of their own.

Of the URL itself, Pylae stores and shows only the scheme, the host and the port, except in `pylae validate --show`, which prints it as you wrote it. Logs, events and backups of v0.2.6 or earlier keep what they had, and so does the row of a server no longer in `pylae.yaml`. A user and a password in the URL are sent as they are, over plain `http` too, and there through a proxy, if Pylae's environment or the system's settings name one: a token belongs in `headers`.

If a remote server cannot be reached when Pylae starts, or when Pylae reconnects to it after a failed call, it stays out until Pylae restarts.

### Servers that ask for OAuth

Pylae does not sign in with OAuth itself. A server that asks for it is reached through [`mcp-remote`](https://github.com/punkpeye/mcp-remote), a bridge that does, declared as a stdio server. It needs Node.js.

```yaml
servers:
  - name: remote
    transport: stdio
    command: "npx"       # on Windows, "npx.cmd"
    args: ["-y", "mcp-remote@0.19.1", "https://mcp.example.com/mcp"]
```

This was tested on Windows 10 only, with `mcp-remote` 0.19.1 and Node.js 22, against a test server on the same machine; it has not been tried on Linux or macOS. What is said below of proxies, certificates and Docker was read, not run. Do not use a version of the bridge before 0.1.16, because of CVE-2025-6514.

**Authorize it before you start Pylae,** as the user Pylae runs as and with the same arguments as in `pylae.yaml`: the bridge files the token by the URL and other options, and with different ones Pylae's bridge does not find it.

```bash
npx -y mcp-remote@0.19.1 https://mcp.example.com/mcp    # npx.cmd on Windows
```

Authorize in the browser. The command does not end by itself: when it says `Proxy established successfully`, stop it with Ctrl+C.

- **Without that step,** the bridge asks for the authorization when Pylae starts it, and there is as long as a request to the server may take, 30 s by default (`timeout_secs`), to give it. After that the server stays out until Pylae restarts, whether or not you authorize it later. Do not count on a late authorization: stop Pylae and authorize by hand.
- **If the authorization is revoked while Pylae runs,** the bridge asks for another. Given within those 30 s, the call that was waiting goes through. If not, Pylae starts the bridge once more, and after another 30 s the server stays out until Pylae restarts: stop Pylae, authorize by hand and start it.
- **On Windows, a bridge stopped while it waits for an authorization can outlive Pylae,** and while it does, the next start and authorizing by hand both fail. Before authorizing by hand, end any `node` process left with `mcp-remote` in its command line.
- **The tokens** are stored by the bridge, unencrypted, in `.mcp-auth` in the user's home folder, or where `MCP_REMOTE_CONFIG_DIR` says.
- **Variables** the bridge needs go in the server's `env`: `MCP_REMOTE_CONFIG_DIR`, `NODE_EXTRA_CA_CERTS`, or `HTTP_PROXY` and `HTTPS_PROXY`, which also need `--enable-proxy` among its arguments. Set the same ones when you authorize by hand. To open the browser from Pylae on a Linux desktop it may also need `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`; authorizing by hand first avoids that.
- **In Docker,** the published image has no Node.js and no browser, so the bridge needs an image of your own. Its `.mcp-auth` falls under `/app`, outside the volumes: mount it, or authorize again each time the container is recreated.
- **Never put a credential in an argument.** The arguments of a stdio server are stored in Pylae's database and written to its log each time it starts, the bridge's URL among them. What the bridge writes to its error output, the authorization URL included, comes out with Pylae's.

### Deployment mode

The top-level `mode` field declares the operator's intent for the deployment:

```yaml
# mode: testing_only   # uncomment for dev/testing deployments
```

- `production` (default) - Pylae refuses to boot when all three core defenses (`firewall`, `circuit_breaker`, `auto_remediation`) are disabled. The compliance readiness endpoint reports `testing_only_mode: false`.
- `testing_only` - explicit operator declaration that this is a dev/testing deployment. The startup gate is bypassed; the readiness endpoint surfaces `testing_only_mode: true` so external auditors can disregard the report.

For CI workflows that cannot edit `pylae.yaml` (read-only mounts, Helm charts), the `PYLAE_ACKNOWLEDGE_TESTING_ONLY=1` environment variable acts as an imperative escape hatch - boot is allowed and `testing_only_mode` stays false, but the readiness endpoint reports `running_without_defenses: true`, and a sealed `proxy.boot_without_defenses` event records the boot.

If `pylae start` exits with *"Refusing to start: all three core runtime defenses are disabled"*, the error message names every escape hatch - set `mode: testing_only` in `pylae.yaml` (recommended), re-enable at least one defense, or set the env var.

`pylae start` and `pylae stdio` end with 0 only after a clean stop. A stop that is not clean ends them with 1, as a boot that gives up, an error or a panic does, and the log says why, so a supervisor sees it.

See [`pylae.example.yaml`](pylae.example.yaml) for the full reference with security, proxy, and logging options, and [`policies/example.yaml`](policies/example.yaml) for the policies it loads.

## Verifying releases

The archives, `SHA256SUMS.txt` and the SBOM of each release are signed with [Sigstore cosign](https://www.sigstore.dev/) using OIDC keyless signing - no long-lived private keys to trust, just the short-lived certificate issued to the GitHub Actions workflow that produced the binary. Each archive ships alongside a single self-contained `.cosign.bundle` (signature, certificate, and transparency-log entry) with the same base name. The Docker image is not signed.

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

YAML rules evaluated by priority (highest first, first match wins). Hot-reloaded - edit and Pylae picks up changes within seconds. To remove a rule, take it out of the file and, once Pylae has read it, delete it in the dashboard or the API. To switch it off, set `enabled: false` in the file. An enabled rule that does not compile, or that has no room among the 1,000 in force, is not stored, and a critical `policy.not_enforced` event says so. If the rule was already in force, its previous version stays in force.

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

**Actions:** `allow` · `block` · `escalate` · `rate_limit` · `log_only` · `transform`. Through the API or the dashboard, a `rate_limit` policy carries its rate in `action_config`, as `requests_per_minute` and an optional `scope`; without a valid rate it is refused. There too, a `transform` policy carries its changes under `rules`: creating one where `rules` is missing or is an empty map, or editing its action or its configuration and leaving it so, is refused. A policy file that declares one like that still loads it, and it lets what it matches through unchanged: `pylae validate` ends with 1 on it. So it does on a `rate_limit` whose `per`, or `scope` when it has no `per`, is a word other than `agent`, `server`, `global` or `agent_server`, and on a `transform` whose `rules` are not a map: Pylae loads both and, while enabled, they refuse the tool calls they match.

**Match fields:** `server` · `agent` · `method` · `tool_name` · `resource_uri` · `prompt_name` · `schedule` · `params` · `conditions` · `cross_server_pii`. An unknown field is refused, rather than ignored and the match widened: when a policy file loads, and when a policy's match is sent through the API or the dashboard, where `server` and `agent` are spelled `server_name` and `agent_name`. An agent's name matches whatever the case of its letters a to z, in a policy and in a contract; a regular expression is compared as written with a name that has a character outside ASCII. `cross_server_pii: same_type` matches the call that reveals a cross-server flow of personal data, and `same_value` only one that carries the value it was handed, as Pylae reads it (see Data flow control). In `params`, in `conditions` (`params.amount`) and in a `transform`, a path names an argument of the call, unless it starts with `name`, `arguments` or `_meta`, the request's own fields: an argument called `name` is `arguments.name` (`params.arguments.name` in `conditions`).

**Patterns:** exact text · globs: `*` any chars, `/` included, `?` single char, `**` path wildcard, `[abc]` character class, `{a,b}` alternatives · a list, which matches any of its items · `/regex/`, a regular expression

## Architecture

Single Rust binary with embedded React dashboard. No interpreter or database to install; what it needs from the system is under "What it needs from the system" above.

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

**Default: fully offline.** Without a license key and without opting into telemetry, Pylae makes no network call of its own: its only traffic is to the MCP servers you configure. The table below is exhaustive: nothing else leaves the host, and nothing in it goes to Pylae except the first four rows. The last three are for alerts: an email destination routes alert payloads through Resend, the binary's only email transport, and a webhook or Slack destination posts the same payloads to a URL you supply, and the test of a webhook URL posts a fixed message to it. **All three alert channels are Pro**: a Free deployment sends no alert content off the host whatever it configures, because the tier gate is checked per dispatch. Tool-call parameters and responses go to the MCP servers and agents they are for; they are not sent to Pylae, nor put in an alert. Neither are policy files or the audit chain; an alert names the policy and gives its reason, which for a block or an escalation is the policy's `description` when it has one.

| Configuration | Network calls | What is sent |
|---|---|---|
| No license key, telemetry off (default) | **None** | Nothing - 100% offline |
| No license key, telemetry on | `POST license.pylae.net/telemetry` every 24h | Anonymous: version, OS, aggregate counts |
| License key, telemetry off | `POST license.pylae.net/validate` at boot, every 24h, and when an administrator runs `pylae license status` or `pylae license rotate`, and on a license check once the last result kept has lapsed (a result is kept at most 24h at a time, and at most 5 minutes after a license check whose request failed), each check made while that request waits sending its own<br>`POST rules.pylae.net/v1/manifest` at every boot, every 14 days, every hour while on a cached or compiled-in copy, and when an administrator asks for it | License key and instance identifier |
| License key, telemetry on | `POST license.pylae.net/validate` at boot, every 24h, and when an administrator runs `pylae license status` or `pylae license rotate`, and on a license check once the last result kept has lapsed (a result is kept at most 24h at a time, and at most 5 minutes after a license check whose request failed), each check made while that request waits sending its own<br>`POST rules.pylae.net/v1/manifest` at every boot, every 14 days, every hour while on a cached or compiled-in copy, and when an administrator asks for it | License key and instance identifier, with the aggregate telemetry counts attached |
| Pro, email alerts configured | `POST api.resend.com/emails` per alert | An escalation alert: escalation and session ids, agent and server names, MCP method, tool name, the policy's name, when a policy opened it, and the reason. A policy-decision alert, from a policy whose notification block names the channel: the decision, session id, agent and server names, MCP method, tool name, the policy's name and its reason; and the count of that policy's further decisions on the agent within five minutes: the decision, agent and policy names, the count and the window's start and end. A system-event alert: kind, event type, severity, actor, target type and id, chain version, timestamp. Plus a link to your configured dashboard URL on the escalation and system-event alerts. Never an approval token |
| Pro, webhook or Slack configured | `POST` to the URL you configure, per alert | The same payloads, and to the webhook, when a restart regenerates a pending escalation's approval token, a notice with the escalation and action ids, the time, the reason and the boot's id. The webhook envelope adds an `event` label, a delivery timestamp, the notification id, and an escalation's approval-token **expiry** — never the token. Slack gets a rendered message from the same fields, with your dashboard link on the escalation and system-event alerts. |
| Pro, an administrator tests a webhook URL | `POST` to that URL (`POST /api/v1/system/webhook-test`) | A `test.ping`: a fixed message, its source and the time |

Deployments with a license key fetch their signed rule manifest at every boot, every 14 days while running, every hour while running on a cached or compiled-in copy, and when an administrator asks for it. The request carries the license key and an instance identifier; the response is a JWS-signed manifest. No agent traffic, action content, or policy configuration is involved. If the rules service is unreachable, Pylae uses the cached copy or, without a valid one, the compiled-in rules, and continues running.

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
| Dashboard (14 pages; Active Rules and Erasures need Pro) · Insights (23 recommendation types, 5 of them Pro) | ✓ | ✓ |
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

On both tiers the chain detects tampering by recomputation: edit a field the chain commits, such as a decision or the parameters, and the hashes stop reproducing. It does not commit the evaluation trace. Nor does it show that its newest rows were removed while Pylae was stopped: taken out with the blocks that seal them, they leave no gap, and the next boot, `pylae chain export` and `pylae-verify` do not report the removal. If they held the sealed record of a policy still in force, the boot and the export do report that the policy has no record. An export taken earlier and kept off the host still holds the rows it covered. The tiers differ in *authorship*. Pro mixes a host secret into the deployment seed, so the keys that sign events cannot be reconstructed from anything the bundle carries. Free derives that seed from the `instance_id` alone, and the bundle carries the `instance_id` — so on Free the signature layer proves integrity, not authenticity: a holder of the bundle can derive the same keys. Treat Free's chain as tamper-evident against edits, not as proof of who wrote it. A chain that moved from Free to Pro keeps its Free part: the leaves up to the move stay signed under the Free keys.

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

**Back up the host secret.** On Pro, `security.host_secret_path` (default `/var/lib/pylae/host.secret` on Linux, `/usr/local/var/pylae/host.secret` on macOS, `%ProgramData%\Pylae\host.secret` on Windows) is what makes the chain's signatures *authorship* rather than just integrity — the signing keys cannot be derived from an exported bundle precisely because that file never leaves the host. That is also why there is no recovery path: a way to reconstruct it would be a way to forge with it. A restored copy needs the permissions the original had, or Pylae refuses to start: on Linux and macOS, mode `0600`; on Windows, permissions of its own, not inherited from the folder, that let in SYSTEM, Administrators and OWNER RIGHTS and nobody else.

Losing it does not invalidate the evidence you have already exported, and it does not corrupt the database. What it ends is the ability to keep signing under the same authorship. Export the chain (`pylae chain export --out evidence`) to preserve what exists, then start a fresh database; the new deployment gets a new secret and a new identity, and the exported bundle remains independently verifiable: its Level 1 check needs no key, and its Level 2 check needs the key the lost secret derived, so keep the `REPORT.md` the export wrote. Keep the backup somewhere that is **not** the directory holding `storage.path` — one backup carrying both the database and the secret hands its holder the ability to forge, not merely to read. Pylae warns at boot when the two share a directory.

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

**Use the keyless form for `pylae stdio`.** A name *assigned* to a credential is refused to a claim that carries none — deliberately, so a local process cannot walk into an identity you handed to a key — and a stdio claim never carries one. Assigning a name you then connect to over stdio locks it out until an admin releases the key (`DELETE /api/v1/agents/{id}/binding`), or you remove the agent and add it again without one.

The `--key` form takes the `Key ID` line `pylae key-gen` prints, and the key must be `agent_only` (the data plane admits no other scope, so any other kind could never be exercised). Re-running either form changes nothing.

```bash
pylae agent list                          # who is on the register, and what is assigned
pylae agent remove my-bot --yes           # take a name off it
```

`remove` **retires** the row rather than deleting it: every action references its agent by id, so the row has to survive for that history to stay attributable — the incident replay and the narrative of a retired agent's action still print its name; a forensic export identifies it by id. What the retirement releases is the name and its credential, both immediately reusable. It is not an emergency stop: a running daemon keeps that agent's cached sessions until they expire, and an open session keeps serving. Use the kill switch to stop an agent now.

Upgrading an existing deployment is not disturbed: only names with **no row** are refused, and agents that have connected before already have theirs. Set `reject_unknown: false` to restore auto-registration.

## Troubleshooting

```bash
RUST_LOG=pylae=debug ./pylae start   # verbose logs
./pylae validate --config pylae.yaml # check config and policy files before starting
```

## Verify & contribute

Pylae's core is **closed-source**: the binary is free to run (see License), but the source is private, so a fork can't repackage the product. You don't verify Pylae by reading its code — you verify its **output**: each release's archives are cosign-signed and published with an SBOM (verifiable supply chain; the Docker image is not signed), and the audit chain has an open, independently checkable evidence format. What's open:

- **[`pylae-verify`](https://github.com/pylaelabs/pylae-verify)** (Apache 2.0) - an independent, open-source verifier for the audit-chain evidence format, with [signed releases](https://github.com/pylaelabs/pylae-verify/releases) from v0.2.0 on. Contributions will be welcome on the verifier and the format spec.
- **Bug reports & feature requests:** [GitHub Issues](https://github.com/pylaelabs/pylae/issues)
- **Security vulnerabilities:** [SECURITY.md](SECURITY.md) - private disclosure, do not open public issues

## License

The Pylae binary is proprietary (closed-source), distributed under an end-user license: the Free tier is free to run for any purpose, including commercial use, within the restrictions of LICENSE §3; Pro requires a license key. The `pylae-verify` verifier ([releases](https://github.com/pylaelabs/pylae-verify/releases)) and the evidence-format spec are Apache 2.0. Full terms: [LICENSE](LICENSE).

---

<p align="center">
  Built by <a href="https://pylae.net">Pylae</a><br>
  <sub>Pylae™ trademark application filed with the Spanish Patent and Trademark Office (OEPM).</sub>
</p>
