# Contributing to Runink BARN connectors

Thank you for helping. This repository is small on purpose, so a change is
easy to review.

## Ground rules

- **Licence.** Everything here is Apache-2.0. By submitting a contribution you
  license it under Apache-2.0 (Section 5 of the licence). Every source file
  starts with the line `// SPDX-License-Identifier: Apache-2.0`, in Go and
  in Rust.
- **Languages.** Go and Rust. No other language is accepted for library code.
- **Dependencies.** Prefer none. A new dependency needs a reason in the pull
  request, a permissive licence (Apache-2.0, MIT, BSD, ISC), and, for Go, must
  keep the module on Go 1.24. Do not raise a module's `go` directive to take
  the newest release of a dependency; pin the older release instead.
- **Tests.** A change comes with tests that fail without it. The Go packages
  test against an in-memory object store and a fake server, so no network or
  cloud account is needed.
- **No secrets, customer data or real tenant names** in code, tests, fixtures
  or examples. Use `example.invalid` and placeholders.

## Go

```sh
go vet ./opensearch && go test -race ./opensearch
cd otel && go vet ./... && go test -race ./...
gofmt -l .        # must print nothing
```

## Rust

See [rust/README.md](rust/README.md) for the build and test commands.

## Pull requests

- Branch from `main`; keep a pull request to one change.
- Describe what changed and why, and how you tested it.
- Say so if you could not run a part of the test suite.
- Security problems: do not open a public issue; email the address in the
  repository's security policy once one is published.
