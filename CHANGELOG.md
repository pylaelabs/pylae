# Changelog

## v0.2.7 — 2026-12-31

- **A stdio server no longer inherits Pylae's environment.** It receives a
  short list of system variables and its own `env` block; Pylae's secrets are
  no longer passed to it. Before upgrading, declare in `env` every other
  variable it needs: tokens, `HTTPS_PROXY`, also those of `docker run -e`.
- **A remote server can take a fixed token in an HTTP header:** `headers`, in
  the entry of an `http` or `sse` server. Pylae sends them to that server alone
  and keeps their values out of its database, API, dashboard, logs, exports and
  alerts. The URL has to be https, or http on this machine.
- **Of a server's URL, only the origin is kept or shown,** and a stdio server's
  arguments stay out of the errors an agent receives and of the events; the log
  still has them, and `pylae validate --show` prints both. An earlier version's
  logs, backups and events keep what they had: replace a credential that was in
  a URL or in an argument.
- **The evidence says when an allowed action was not sent.** `allow` says that
  Pylae decided to send a request; when it knows that the request did not
  leave, it now seals a `proxy.action_not_sent` event that says why. The
  absence of that record does not prove that the request was sent.
- **A sealed decision names the key that took it:** the events of 26 kinds of
  decision taken over the control API carry the key's id and fingerprint. The
  author of an erasure asked for over the API is `key:<id>:<fingerprint>`, not
  the key's name, and restricting a tool pin is recorded as `pin.relabeled`.
- **The evidence format specification is version 0.3,** with the two new event
  types. `pylae-verify` built from its source after 0.2.0 refuses a bundle in
  which a JSON object repeats a member name, notes which records accompany each
  allowed action, and no longer fails a bundle that carries its `instance_id`
  because its chain began on Free and moved to Pro. Its 0.2.0 release does none
  of the three.
- **`pylae chain export` and `pylae compact` fail on evidence whose forensic
  snapshots were changed,** with exit code 1; the report read PASSED over a
  bundle `pylae-verify` rejected. A `REPORT.md` written by an earlier version
  may still read so: run `pylae-verify` on its bundle.
- **A restart no longer forgets what an agent spent.** An agent whose spend had
  not been saved yet, which happens every five minutes, began again from zero.
  After upgrading, one that had already spent its limit in the current window
  can be refused from the first start: raise the limit if it has to go on. With
  a cost ceiling and many actions stored, a start can take longer; past 31
  seconds `/health` answers 503 until Pylae serves.
- **A call refused because its cost cannot be resolved is sealed as blocked,**
  with `cost_unresolved` as its source, where it was sealed as allowed: on Pro,
  with a cost ceiling. The limits of the commented `cost_ceiling` in
  `pylae.example.yaml` were a thousand times lower than their comments said: if
  you copied them, check.
- **A policy that would not be enforced is refused** (409 or 400), where the
  API answered as done: past 1,000 enabled policies, or with rules that do not
  compile. `pylae validate` now reads the policy files and ends with 1 if one
  is missing or has an error: on upgrade, run it before restarting.
- **A policy that a policy file declares is changed in the file only:** the API
  and the dashboard refuse the change (409). The first start after upgrading
  undoes one made that way, and takes out of each policy what its rule does not
  say. Without its `notification` a rule stops alerting, without its
  `rate_limit` it refuses every call it matches, and without its `transform` it
  redacts nothing: write them in the file first.
- **Pylae says which rules outlived their policy file.** A rule taken out of
  its file, or whose file is gone, stays in force, an `allow` included. Each
  start names up to 50 in the log and in a `policy.left_its_file` system event,
  given a signing key and no configured file that Pylae could not read.
- **A contract or a policy reaches its agent whatever the case of the name,**
  from a to z. One written for `claude-code` did nothing on an agent registered
  as `Claude-Code`: on upgrade it starts to apply, an `allow` too, and a
  `block` for everyone but an agent no longer reaches it in another case.
  Compare the names in `GET /api/v1/agents` with your contracts and policies
  first.
- **The API refuses (400) what did not work as written:** a contract with a
  pattern where it takes an exact name, or with a `rate_limit` action; a
  `rate_limit` policy without a valid rate; a `transform` policy with no rules.
  Those already stored load and act as they did: review them.
- **A tool that is escalated stays in `tools/list`, and one that the agent's
  contract blocks leaves it,** so an agent sees other tools after upgrading.
  For a tool a policy hides, the sealed `tool_excluded` says `policy_filter` or
  `policy_and_abc_filter`, not `abc_filter`: change what reads it.
- **Personal data and prompt injections behind JSON escapes are detected;** not
  every encoding is covered. Expect more events, crosses, blocked routes and
  quarantines, and a higher posture, which can escalate more calls. A
  tool whose description reaches the firewall's threshold behind an escape is
  withheld: before upgrading, look for backslashes in the descriptions. A text
  with escapes takes two to three times as long to read, or more.
- **A quarantine or a route block lifted by hand comes back when the same thing
  is detected again.** Until its cooldown had passed, 60 minutes by default, a
  second detection was recorded and nothing was applied. To keep one from
  coming back, turn off its rule in `security.auto_remediation.rules`, which
  does so for every agent and server.
- **Health says more of what fails.** In `/health`, `audit_chain` now covers
  the evidence chain and reads `degraded` while its verdict holds a finding,
  and after a start until the first full audit ends; the HTTP code does not
  change for it. `GET /api/v1/servers` shows a server Pylae could not reach as
  `unhealthy`.
- **A `storage.path` with a `%20`, a `?` or a leading `//` may name another
  file than before:** Pylae read it as a URL and now takes it as written. One
  that begins with `sqlite:` is refused, and so is, on Windows, one with a
  colon anywhere but after the drive letter: it kept the database in a hidden
  stream of a file, so copy it out, with Pylae stopped, before upgrading. Where
  Pylae refuses to start a new database, it says where the earlier one is:
  write that path.
- **Two slow paths are gone.** One character outside ASCII in an answer no
  longer makes its reading take many times longer with the built-in patterns.
  On Linux, a start with tens of `http` or `sse` servers no longer leaves
  healthy ones out until a restart.
- **No longer failing:** a `transform` policy emptied the listings of a client
  that sends no `params`, the rate limit template made a policy that refused
  every call it matched, and the contract Pylae suggests blocked `tools/list`.
  One already made stays as it is: give that policy a rate, and that contract
  an `allow` for `tools/list` before its last rule.
- **Also on upgrade:** the URL of an `http` server is used as written, its
  final slash included: if yours answers only without it, take it out of `url`.
  On Windows, a stdio `command` given by name is looked up first in the `PATH`
  its server receives: give the full path if two share the name. Coming from
  v0.2.5, read v0.2.6 below too, and copy the database first.

## v0.2.6 — 2026-12-24

- **Approving an escalation now lets the call through.** The same call, sent
  again before the escalation's deadline, goes on once: for what a policy or a
  contract escalates, not for what a threshold does.
- **A rule that names an argument of a call now reads it.** `params.amount` in a
  condition, or `applicant.email` in a `transform`, as our example policies
  write them, found nothing: the redaction forwarded the data in clear. One
  that looks inside an argument also decides when that argument is sent as the
  JSON text of an object, which some servers open.
- **A policy can stop a cross-server flow of personal data** at the call that
  reveals it: `cross_server_pii: same_type`, or `same_value`.
- **An answer that carries a prompt injection can be withheld from the agent**
  when it reaches the quarantine level — `security.response_sanitization`, for
  `tools/call` and `resources/read`, off by default.
- **`pylae init --hardened`** writes a configuration for production.
- **`proxy.failure_mode: closed` refuses a call whose action could not be
  recorded.**
- **Detected now:** a card followed by its expiry or in a column beside other
  numbers and, with the built-in rules, a phone (after its `+` code) or an IBAN
  of Europe and a few other countries written in groups. Ten digits inside a
  longer number or a hash are no longer taken for a phone.
- **Who decided:** when a control and not the policy decides, the agent's
  answer, the alerts, the incident report and the actions CSV (in a new last
  column) name the control.
- **Exit codes:** `pylae chain export` ends with its verdict; `pylae start` and
  `pylae stdio` end with 1 when their stop is not clean.
- **Calls made after a database lock are recorded again.** A node that had
  never been able to write in the host secret's directory (on Linux only root
  can create the default, `/var/lib/pylae`) stopped recording once another
  process had kept its database locked for more than five seconds, and lost
  those calls at its next stop. It now records them as soon as the database
  takes writes again. Since v0.2.3. Keep that directory writable all the same:
  a node that wrote in it once, and no longer can, still waits until it can.
- **Two identical events at the same instant leave a record each.** Where the
  clock is coarse, as on Windows, the second was kept out of the table and its
  place in the chain read as a failed write.
- **Updated libraries:** `serde_json` and, in the dashboard, `js-yaml`,
  `dompurify`, `lodash`, `fflate` and React Router move to versions that fix
  published security advisories. Four of React Router stay until its version 7.
- **Before upgrading:** copy the database, with Pylae stopped, if you may go
  back: the first start migrates it, and v0.2.5 does not open it afterwards.
  Review the rules that name an argument without `arguments.`: they start to
  act, and take their calls from the rules below them. Any rule that restricts
  by what is inside an argument, written with `arguments.` or without it, now
  also stops a text there that begins with `{` and is not JSON: name its tool.
  `default_on_timeout` admits only `block`, a policy sent through the API
  whose `match_rules` has a top-level key Pylae does not read is refused, and
  a custom firewall pattern quarantines a server for an answer only with
  `category: prompt_injection`. A route blocked after a cross refuses every
  request of that agent to that server, not only `tools/call`, and, on Pro, an
  escalation that no policy decided goes to every configured destination.

## v0.2.5 — 2026-12-01

- **License grants are signed with a new key; Pro needs Pylae 0.2.5 or later.**
- **The placeholder CVE feed is gone.** Earlier versions shipped a placeholder
  list, matched by server name alone — all but one of its entries named an
  advisory that does not exist or that concerns other software. 0.2.5 ships
  none.
- **Opt-in telemetry sent without a license key is stored under a random key
  for each snapshot**, without your IP address or anything derived from it.

## v0.2.4 — 2026-11-12

- **`pylae compact` reclaims disk**, with a sealed receipt of what it freed.
- **A webhook key resolves escalations** — approvals and rejections carry their
  token.
- **Saved policy changes take effect without a restart.**
- **A contract's version history is a Pro feature**, as a policy's is.
- **Signed reports download exactly as they were signed.**
- **The `openssl` crate moves past eight advisories.**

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
- **License-key rotation** — `pylae license rotate` and `pylae license status`.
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
