# Pylae — Vendor Trust Pack

*Version 0.2.7 · 2026-12-31 · Pylae (commercial name of the operator — see the [Legal Notice](https://pylae.net/legal/)) · security@pylae.net*

> The claims in this pack were verified against the Pylae source code on 2026-12-25.

This pack exists to turn a multi-week vendor security review into a short checklist. Its
thesis is simple and, unusually, **checkable**: Pylae is self-hosted, the vendor never
receives your data, and the compliance evidence Pylae produces can be **independently
verified** — you do not have to trust our binary to trust the evidence.

If your process needs something not covered here (a specific questionnaire, a signed
agreement), see **[Available on request](#available-on-request)** or email security@pylae.net.

---

## At a glance

| Question | Answer |
|---|---|
| Deployment model | Self-hosted, single binary, on infrastructure **you** control |
| Does agent/audit data leave the host? | **No.** The audit chain, tool-call payloads and policy config are never transmitted anywhere. Alert content does, on Pro, if you configure an email, webhook or Slack destination — never on Free (see §1) |
| Sub-processors in the runtime data path | **Zero** by default; **one** (Resend) if you enable email alerts (see §1) |
| Telemetry | **Opt-in only**, aggregate counts, no content/PII — disableable |
| Is the evidence verifiable without trusting Pylae? | **Yes, structurally** — keyless, with an open-source verifier (see §2) |
| Supply chain | SBOM + signed releases (cosign); all dependencies permissively licensed (see §3) |
| What happens if Pylae disappears? | Your evidence stays verifiable forever — no lock-in (see §4) |

---

## 1. Zero-egress architecture

Pylae is a single self-hosted binary. It runs in your environment; **we do not host,
receive, or have access to your data by operating the software.**

What can leave the host, and what never does:

- **Agent actions, policy configuration, dashboard data, and the audit chain are never
  transmitted to Pylae.** No code path sends this content to us, on any tier, with any
  configuration. This is a property of the binary, not a promise — it is verifiable by
  network inspection.
- **One configuration sends alert content off the host, it is the one you switch on, and it
  does not exist on Free.** Email, webhook and Slack alerts are Pro features and the tier is
  checked at every dispatch, so **a Free deployment sends no alert content off the host
  whatever it configures**. On Pro, if you set an email destination the alert payload is
  delivered through Resend (`https://api.resend.com/emails`), which is the only email
  transport the binary has — there is no SMTP path. The destination receives **the whole
  payload**, so the fields are listed exhaustively here. There are five kinds of alert:

  | Alert | Every field delivered |
  |---|---|
  | Escalation (an action needs approval) | `type`, `escalation_id`, `session_id`, `agent_name`, `server_name`, `method`, `tool_name`, `policy_name`, `reason` |
  | Policy decision (a policy with a notification block blocked an action, or its frequency limit tripped) | `type`, `decision`, `session_id`, `agent_name`, `server_name`, `method`, `tool_name`, `policy_name`, `reason` |
  | Count of policy decisions (the further decisions of one policy on one agent within five minutes, sent when the five minutes are up) | `type`, `decision`, `agent_name`, `policy_name`, `count`, `window_started_at`, `window_ended_at` |
  | System event (quarantine, key lifecycle, chain gap, …) | `alert_kind`, `event_type`, `severity`, `actor`, `target_type`, `target_id`, `chain_version`, `timestamp` |
  | Approval token regenerated (an escalation still pending when Pylae restarted, announced again to the webhook that had it) | `type`, `escalation_id`, `action_id`, `regenerated_at`, `reason`, `boot_id` |

  None carries tool-call parameters, responses, the chain itself, or policy configuration
  — the `tool_name` is the tool's advertised name, not its arguments, and `chain_version` is
  a position, not chain content. A policy's notification block names channels, never
  destinations: its alerts go to the destinations you configure for the deployment, and
  only to those it names. An escalation of a policy with no such block, or that another
  control opened, goes to all of them. The block's `message` is shown on the dashboard and
  sent nowhere else.

  Each channel adds what it needs to carry them, and nothing else:

  - **Email** renders those fields as a message and appends one value that is not in the
    table: a link to the dashboard base URL you configured (`…/escalations` or
    `…/security/events`). A policy decision, and a count of them, are sent as their fields
    in JSON, without the link. No approval token is ever emailed — approval is completed in the dashboard or
    the API.
  - **Webhook** wraps the payload in an envelope carrying a constant `event` label, a
    delivery `timestamp`, the `notification_id` used as an idempotency key for retries, and,
    for an escalation, `approval_token_expires_at` — the token's *expiry* so a receiver can
    render a countdown. The token itself is never sent. The regenerated-token notice goes
    to the webhook alone, without the envelope: its fields, the `notification_id` and the
    token's expiry.
  - **Slack** receives a rendered message built from the same fields, plus the same
    dashboard link; a policy decision's names the policy, the decision, the agent and the
    tool, and a count's the policy, the count, the decision and the agent, both without
    the link. It carries no field the table does not list.

  **Leave all three destinations unset — or run Free — and no alert content leaves the host.**
- **Telemetry: opt-in and disableable.** With telemetry unset the binary sends nothing; it
  transmits only if you explicitly enable it — `telemetry: true` in `pylae.yaml`, or a yes
  when `pylae start` or `pylae stdio`, started from a terminal, asks. When enabled, the payload is
  **aggregate counts only**, and this is every field of it: product version, OS and
  architecture, uptime, storage backend (`sqlite`, the only one available), database size,
  totals for actions/agents/servers, active policies, active sessions, active contracts,
  and 24-hour counts of actions, blocked actions, escalated actions, contract violations,
  firewall evaluations and firewall blocks. No action content, no policy config, no chain
  data, no personal data.
  Where it goes depends on whether a license key is set. Without a license key it is posted to
  `https://license.pylae.net/telemetry` on its own. With a license key it travels inside the
  license check below, in the same request as the license key and the instance identifier,
  so with a license key the counts are attributable to your license rather than anonymous.
- **License validation (with a license key).** When a license key is set, the binary calls
  `https://license.pylae.net/validate` with the license key and an instance identifier to
  confirm entitlement. It is offline-tolerant: while the server cannot be reached, the signed
  grant stored at the last successful validation keeps the tier through a grace period
  (`license_grace_days`, 14 days by default), after which the deployment falls back to Free.
- **Signed rule manifest (with a license key).** With a license key, the binary calls
  `https://rules.pylae.net/v1/manifest` — at every boot,
  every 14 days while it runs, every hour while the copy in use is the cached or the
  compiled-in one, and when an administrator asks for it (`POST /security/rules/refresh`) —
  sending the same two values, to fetch the signed detection rules
  (PII patterns, description-firewall patterns, calibrated thresholds). The response is
  verified against a pinned signing key before anything is installed; a fetch that fails
  falls back to the cached manifest, and then to the rules compiled into the binary. This
  is a second Pylae host and it is listed here for that reason: run the binary behind
  a proxy and you will see these two Pylae hosts, not one — plus `api.resend.com` if,
  and only if, you have configured an email destination for alerts (§1). Everything else it
  reaches is yours: the MCP servers your agents use, and the webhook and Slack URLs you
  configure or test.

  A deployment **with no license key and telemetry off runs fully offline** — it never
  reaches either host —
  and demo mode reaches neither host and sends no alert off the host.
- **The credentials of your MCP servers stay with you.** The token of a remote server is
  declared in your `pylae.yaml`, under `headers` in that server's entry. Pylae sends it with its
  requests to that server and to no other, over TLS or without leaving the machine, and does not
  store it: it is not in Pylae's database, API, dashboard, logs, exports, alerts or telemetry, nor
  in the answers and errors Pylae writes itself. Of a remote server's URL, Pylae stores and shows
  only the scheme, the host and the port. A user and a password written in that URL are sent as
  they are, over plain http too, where a proxy named in Pylae's environment or in the system's
  settings sees them. `pylae validate --show` prints token and URL as you wrote them, and an
  error in another part of that file can quote either if the file reuses it there through a YAML
  alias.
- **What a server answers is not cleaned of credentials.** If a server repeats in an answer the
  credential it was sent, it reaches the agent, and it can end in the log, the database, the API
  (for a read-only key too) and the evidence export. If it puts it in the name of a tool, it can
  also end in the dashboard, the alerts and sealed records, which are never deleted.
- **A stdio server receives a fixed list of variables, not Pylae's environment.** Of its own
  variables Pylae passes it only these, when it has them: on Windows `APPDATA`, `HOMEDRIVE`,
  `HOMEPATH`, `LOCALAPPDATA`, `PATH`, `PROCESSOR_ARCHITECTURE`, `SYSTEMDRIVE`, `SYSTEMROOT`,
  `TEMP`, `USERNAME`, `USERPROFILE` and `PROGRAMFILES`; on every other system `HOME`, `LOGNAME`,
  `PATH`, `SHELL`, `TERM` and `USER`. The API key pepper is not among them; but the server runs as
  the same user as Pylae, and can read on its own what that user can. Its credentials go in
  the `env` block of its entry, which Pylae passes to it and does not store. Its command and its
  arguments **are** stored in the database and written to the log each time it starts, and the
  API and the dashboard show the command, so a credential does not belong there; Pylae writes the
  arguments in no answer to an agent and in no event. An `env` that an administrator sends
  through the API (`PUT /api/v1/servers/{id}`) is stored, and passed to no server.
- **What v0.2.6 or an earlier version wrote is not rewritten.** Its logs and events, and an export
  that carries those events, can hold the arguments of a stdio server; its logs, and the row of a
  remote server no longer in `pylae.yaml`, the whole URL; and its backups, both. Replace a
  credential that was in either.
- **Sub-processors on the runtime data path: zero by default, one if you enable email
  alerts.** Payment (Stripe) never touches deployment data at all. Transactional email
  (Resend) supports the commercial relationship — and, if and only if you configure
  `destinations.email`, it also carries your alert payloads, because it is the binary's only
  email transport. For a DPIA: on Free, and on Pro with email alerts off, the sub-processor
  count for your runtime data path is **zero**; on Pro with them on it is **one**, and what
  that processor receives is at most the field lists tabulated above for escalations, policy
  decisions, counts of them and system events, plus, for escalations and system events, your
  dashboard link — never tool-call payloads, responses or the audit chain.

---

## 2. Independently verifiable evidence

Most governance tools ask you to trust their output. Pylae lets a third party **re-check** it.

- **Tamper-evident chain.** Every recorded action, event, and erasure is committed to an
  append-only, hash-linked chain (SHA-256), with a Merkle-sealed block layer. The genesis is
  bound to the deployment identity, so rows cannot be replayed under a different deployment.
- **Content-addressed configuration.** The rule manifest and the effective detection rules
  the chain anchors are archived by their content hash, and each
  one re-hashes to its own address, with no secrets. A policy change is sealed in the chain
  with the hash of the policy's content, and each action records the policy that matched it,
  when one did, and what decided it; the policy's text itself is not in the export.
- **GDPR erasure without breaking the chain.** Erasures are closed with cryptographic
  *tombstones*: the chain remains recomputable across a deletion, and out-of-band database
  wipes or forged tombstones are **detectable**, not silent.
- **Standalone export.** `pylae chain export` emits a self-contained bundle — JSONL files,
  an `identity.json`, a human-readable `REPORT.md`, and a `MANIFEST.json` containing a
  SHA-256 of every other file. It is plain data, not tied to our code.
- **Open verifier.** `pylae-verify` (Apache 2.0, *published separately*: [releases](https://github.com/pylaelabs/pylae-verify/releases)) together with the
  published evidence-format specification re-computes, with no key, the chain, its blocks, its
  forensic snapshots, its archived configuration and each erasure's tombstone, and reports the
  keyed level as skipped. `pylae-verify` does not hold a stored response to its leaf, nor look for
  an erasure mark on a row that no erasure targets; `pylae chain export` does both, except for a
  response that was truncated before it was stored, which neither checks.

**Honest scope — what the verifier does and does not prove.** We state this precisely so you
can rely on it:

- **Verifiable by anyone, keyless, without trusting our binary:** the chain's *structural*
  integrity (hash-linkage, Merkle roots, the leaf-count binding), the forensic
  snapshots, the content-addressed anchors, and tombstone consistency. `pylae-verify` catches an
  edit made without recomputing the hashes when it falls on a value a leaf commits or on a
  forensic snapshot's inputs. It does not catch one to an operational column that no leaf
  commits, such as the latency, or to the text of a stored response, nor the removal of the
  newest rows with the blocks that seal them.
- **Verifiable asymmetrically by a third party — on Pro:** the signed insurability report,
  via its exported ed25519 public key. The signing key is derived from the deployment seed,
  and on Pro that seed mixes in a host secret that never leaves the machine.
  The report carries its own public key. A signature therefore proves the report reached you
  unmodified from whoever holds that key — it does not, on its own, establish which deployment
  that is. Origin follows only if you already hold that key from a prior exchange. The chain
  does not help: it does not carry the key, and the deployment fingerprint the report signs
  over is public in every exported bundle, so a report signed under anyone's key can carry
  the right one. Anchoring the key in the chain is the roadmap item named below.
- **On Free, the keyed layer is integrity, not authenticity.** Free derives the seed from
  the `instance_id` alone, and the exported bundle carries the `instance_id` in
  `identity.json`. Anyone holding a bundle can therefore re-derive the seed and every key
  under it, including the ed25519 report key. Free's chain still detects edits — that part
  is keyless — but a Free signature does not establish *who* produced the evidence. We say
  this here rather than let the ✓ in the feature table imply otherwise.
- **Not (yet) a third-party guarantee, on either tier:** proving that the *operator* did not
  recompute their own chain. Chain attribution today uses a per-deployment symmetric key;
  stronger anti-operator tamper-evidence (ed25519 signatures over block roots and/or external
  timestamp anchoring) is on the roadmap. We would rather scope this correctly than overstate
  it.
- **What an allowed action proves.** An action is sealed before its request goes to the server:
  `allow` says that Pylae decided to send it, not that it was sent or that it ran. The export
  carries two sealed events that say more. `proxy.action_not_sent` says that the request did not
  leave, and why; for a listing, that none of its pages left. `proxy.upstream_delivery_indeterminate`
  says that the request may have reached the server and Pylae read no MCP answer to it; for a
  listing, it speaks of the last page asked for. An action with either can also hold a response:
  the answer Pylae gave in the server's place. With neither, the response of a listing can still
  be Pylae's: when a listing fails because of another server or of a later page, or leaves a
  server out after a page of it was answered, Pylae's answer is recorded also for a server that
  had answered, and no event says so. **Having neither does not prove that the request was
  sent:** if Pylae stops before the event is on disk, or cannot seal or write it, neither is in
  the export, and v0.2.6 or earlier wrote no event for a request that did not leave, nor for an
  uncertain listing.
  Both events are Pylae's account of the sending, not the server's: the verifier recomputes them as
  it does every sealed event, and does not judge what they say. The specification says how each
  names its action.

---

## 3. Supply chain: SBOM and signed releases

- **Signed binaries.** Every release **file** — the platform archives, `SHA256SUMS.txt` and the
  SBOM — is signed with [cosign](https://github.com/sigstore/cosign) using keyless OIDC; the
  signing identity is the build workflow itself. Verification steps (`cosign verify-blob …`)
  are published on each release — see the release page and the README so the canonical command
  never drifts from this document. The container image published to `ghcr.io` is **not** signed,
  and any provenance its build attaches is unsigned; verify a release file if you need a
  signature.
- **SBOM.** A Software Bill of Materials is published with each release.
- **Dependencies.** The binary bundles **366 third-party Rust crates and the 101 JavaScript
  packages of the embedded dashboard, all under permissive licenses** (MIT / Apache-2.0 / BSD /
  ISC / Unicode-3.0 / OFL-1.1 / …) with **zero copyleft obligations**. Where a component offers
  a choice of licenses, Pylae elects the permissive one. The full itemized list is in
  [`THIRD-PARTY-NOTICES.md`](./THIRD-PARTY-NOTICES.md), which ships inside every release archive
  and container image, and which CI checks, on every push and pull request to `main`, lists
  every component the binary ships.
- **Integrity check.** You can reproduce the SHA-256 values in an exported bundle's
  `MANIFEST.json` yourself to confirm nothing was altered in transit or at rest.

---

## 4. Continuity and exit — no lock-in

- Because Pylae is self-hosted, your data and your evidence already live on **your**
  infrastructure. There is no vendor cloud to migrate out of.
- **If Pylae ceased to exist tomorrow, your exported evidence would remain structurally
  verifiable forever** with the open-source `pylae-verify` and the published specification. The
  proof does not depend on our continued existence, our servers, or our goodwill.
- **A Pro license that stops being confirmed does not shorten what you keep.** Whether the
  license server rejects the key or stays out of reach past the grace period, the deployment
  runs on Free's features and its chain goes on under the same identity. Free's 30-day horizon
  is not applied to it: `storage.retention_days` alone decides, and nothing is erased if you
  did not set it. Taking the key out of the configuration is another matter: that makes it a
  Free deployment, and what is older than 30 days is erased: the content of actions, the
  reasons and notes of resolved escalations, notifications and agent profiles. Export the
  chain first (`pylae chain export`): of all that, the export carries only the content of
  actions.
- This is why a single-vendor / bus-factor concern is addressed **by design** here — the
  durability of your compliance evidence is a property of open cryptography and an open format,
  not of a vendor relationship or a certificate.

---

## 5. "Nothing to certify": why self-hosted does not need our SOC 2 / ISO

- SOC 2 and ISO 27001 reports certify how a **vendor** handles **your data inside the vendor's
  systems**. Pylae never receives your data; it runs inside your environment. **There is no
  vendor-side data plane to audit.**
- The assurance that actually matters for a self-hosted tool is: (a) the binary does what it
  claims — verifiable evidence and zero egress, both checkable above — and (b) supply-chain
  integrity — SBOM and signatures. This pack provides both **directly and verifiably**.
- If your framework still expects a vendor attestation, the sections here map to the controls
  that matter (data residency, sub-processors, integrity) without
  a certification that would only attest to an empty data plane.

---

## Available on request

- **CAIQ / SIG-lite questionnaire**, pre-filled — the majority is self-answered by the
  self-hosted model. *Coming.*
- **Data Processing Agreement (DPA)** — provided before a paid engagement. Note that for
  self-hosted use, Pylae is **not a processor of your agent data**; the DPA covers only the
  commercial-service data (billing, license validation, support).

---

## Contact

Security & trust: **security@pylae.net** · Legal Notice: <https://pylae.net/legal/> ·
Coordinated vulnerability disclosure: see [`SECURITY.md`](./SECURITY.md).
