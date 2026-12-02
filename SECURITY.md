# Security Policy

Pylae is security software. We take vulnerabilities seriously and
appreciate coordinated disclosure.

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Email **security@pylae.net** with:

- a description of the issue and its impact,
- the affected version (`pylae --version`) and platform,
- steps to reproduce (a proof of concept if you have one), and
- any suggested remediation.

If you need to encrypt your report, ask us for a PGP key at the same
address before sending details.

## What to expect

- **Acknowledgement** within 3 business days.
- **An initial assessment** (severity, whether we can reproduce) within
  7 business days.
- We will keep you updated on remediation progress and coordinate a
  disclosure timeline with you. Our default target is a fix within 90
  days of a confirmed report; critical issues are handled faster.
- With your permission, we credit reporters in the release notes.

We do not currently run a paid bug-bounty program.

## Scope

In scope:

- the Pylae binary and its embedded dashboard,
- the release artifacts and their signatures (cosign) and SBOM,
- the audit-chain evidence format and its verification.

Notable out of scope (by design, not bugs):

- **Demo mode** (`pylae demo`) intentionally bypasses tier gating and
  seeds sample data — it is not a production configuration.
- **`testing_only` deployments**, which self-declare as non-production.
- Findings that require a pre-compromised host, physical access, or
  control of the operator's own infrastructure.

## Supported versions

Security fixes are released for the **latest** version. Self-hosted
operators should track the latest release. Because Pylae is self-hosted,
you control when you upgrade — we publish signed releases and advisories
so you can verify and apply them on your own schedule.

## Verifying releases

Every release **file** — the archives, `SHA256SUMS.txt` and the SBOM — is
signed with Sigstore cosign (keyless OIDC). See the "Verifying releases"
section of the README for the exact `cosign verify-blob` steps. A
tampered or unofficial file fails verification. The container image
published to `ghcr.io` is **not** signed or attested; verify a release
file if you need a signature.

## Our own posture (context, not a guarantee)

Pylae is self-hosted: your data never leaves your infrastructure, and the
Free tier makes zero network calls by default. Webhook and Slack
destinations, configured or tested, are validated against internal,
private, and cloud-metadata addresses (SSRF protection), and a delivery
connects only to the address that was validated, directly, never through
an HTTP proxy, so where the only way out is a proxy these deliveries fail.
Email and license validation are sent to endpoints fixed in the binary,
which no configuration can change. API keys are stored as HMAC-SHA256
hashes under a rotational server-side pepper. None of this substitutes for
the disclosure process above — if you find a gap, tell us.

Contact: **security@pylae.net**
