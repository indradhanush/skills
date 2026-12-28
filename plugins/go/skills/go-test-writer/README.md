# go-test-writer

Guide for unit, integration and E2E tests in Go, with a focus on Kubernetes
controllers. The skill is available as `go:go-test-writer`.

## When it triggers

Writing or adding Go tests. Phrases such as "write tests", "table-driven test",
"envtest", "fake client", "test reconciler".

## What it does

- Requires plain `testing.T` tests with testify. Ginkgo and Gomega are banned.
- Requires a direct unit test for every new function or helper.
- Shows patterns for table-driven tests, fake clients, mocks and assertions.

`PROJECT_WRITING_TESTS_INSTRUCTIONS.md` holds the longer patterns, such as
envtest, webhook and E2E tests.
