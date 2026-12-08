# Contributing to the Runink BARN Rust connectors

Thank you for helping. This repository is small on purpose, so a change is
easy to review. Go changes belong in
[`org-runink/runi`](https://github.com/org-runink/runi), where the Go engine and
the Go connectors live.

## Ground rules

- **Licence.** Everything here is Apache-2.0. By submitting a contribution you
  license it under Apache-2.0 (Section 5 of the licence). Every source file
  starts with the line `// SPDX-License-Identifier: Apache-2.0`.
- **Language.** Rust.
- **Dependencies.** Prefer none. A new dependency needs a reason in the pull
  request and a permissive licence (Apache-2.0, MIT, BSD, ISC).
- **Tests.** A change comes with tests that fail without it. The tests use an
  in-memory object store and a fake server, so no network or cloud account is
  needed.
- **No secrets, customer data or real tenant names** in code, tests, fixtures
  or examples. Use `example.invalid` and placeholders.

## Build and test

```sh
cd rust
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all --check
```

## Pull requests

- Branch from `main`; keep a pull request to one change.
- Describe what changed and why, and how you tested it.
- Say so if you could not run a part of the test suite.
- Security problems: do not open a public issue; report them privately to the
  maintainers.
