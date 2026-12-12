# Security policy

## Reporting a vulnerability

Report privately through GitHub's
[security advisory form](https://github.com/org-runink/barn/security/advisories/new).
Please do not open a public issue for a suspected vulnerability.

Include what you can: affected crate and version, what an attacker achieves,
and a reproduction. A failing test is ideal.

**What to expect:** acknowledgement within 5 working days, an assessment within
10, and a fix released before public disclosure where one is warranted. You will
be credited unless you ask not to be.

## Supported versions

These crates are pre-1.0. Fixes are released on the latest published version of
the affected crate; there are no backports to earlier ones. Pin an exact version
if you need to control when a change reaches you.

## What this repository is, and what it is not

This repository holds the **open library crates** of Runink BARN. It is not the
whole product: the replicated object store, the console, tenancy and model
routing are not here. A security property you rely on may therefore live in a
component this repository cannot show you.

## The dependency surface, stated exactly

Most crates here declare no external dependency at all. These six do, and they
are the whole third-party surface:

| Crate | Depends on |
| --- | --- |
| `runi-barn` | `serde_json` |
| `runi-barn-opensearch` | `serde_json`, `ureq` |
| `runi-barn-otel` | `opentelemetry` |
| `runi-chain` | `sha2` |
| `runi-delta` | `serde_json` |
| `runi-seal` | `aes-gcm`, `aes`, `libc`, `zeroize` |

Two consequences worth stating plainly:

- **`runi-seal` is a cryptographic crate.** It performs AES-GCM envelope
  encryption and zeroizes key material. Treat it as security-critical and report
  anything suspicious about it through the form above rather than an issue.
- **`runi-barn-opensearch` makes outbound network requests** through `ureq`, to
  the endpoint its caller configures. Every other crate in this table computes
  over values the caller supplies.

## What these crates do not do

Stated so nobody infers it:

- They perform **no authentication and no authorisation**. Access control is the
  caller's, or the gateway's, and is not in this repository.
- They do **not validate untrusted input for you**. Data read back out of a
  table is only as trustworthy as whatever put it in.
- `runi-chain`'s hashing derives content identifiers. It is not a message
  authentication code and must not be used to authenticate anything.

## What runs on a pull request

`ci` builds, tests, lints and checks every crate's licence metadata on our own
runner. `gatekeeper`, the org-wide gate, runs the secret scan, the workflow
security lint, the credential checks and dependency review as a single required
status check.
