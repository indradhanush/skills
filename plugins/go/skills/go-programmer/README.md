# go-programmer

Conventions for writing idiomatic Go in backend repositories. The skill is
available as `go:go-programmer`.

## When it triggers

Writing, editing or reviewing `.go` files, or any work inside a Go module.

## What it does

- Sets rules for imports, error handling, logging, tests, comments, naming and
  concurrency.
- Keeps package choices per project. It matches what the module already uses.
- Asks for `go build`, `go vet` and `go test` before the work counts as done, or
  the matching `Makefile` target.
