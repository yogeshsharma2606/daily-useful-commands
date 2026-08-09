# Golang Commands for Daily Use and Debugging

## 1) Run app directly for quick iteration
**Scenario:** You are developing locally and want to run without building a binary every time.

```bash
go run .
```

**Notes:** Fast feedback loop for small/medium projects.

## 2) Build project binary
**Scenario:** You need a compiled artifact for testing, deployment, or distribution.

```bash
go build ./...
```

**Notes:** `./...` builds all packages in module.

## 3) Run all tests
**Scenario:** You changed code and need confidence that behavior still works.

```bash
go test ./...
```

**Notes:** Standard pre-commit sanity check in Go projects.

## 4) Run tests with race detector
**Scenario:** You suspect concurrency bugs (data races) in goroutines/channels.

```bash
go test -race ./...
```

**Notes:** Slower than normal tests but valuable for multithreaded code.

## 5) Run a specific test
**Scenario:** You are debugging one failing case and want a tight feedback loop.

```bash
go test -run TestUserService_Create ./...
```

**Notes:** Use regex patterns for partial matching.

## 6) Show test coverage
**Scenario:** You need to check how much of code paths are exercised by tests.

```bash
go test -cover ./...
```

**Notes:** Good for identifying untested modules before refactor.

## 7) Inspect coverage report visually
**Scenario:** You want line-by-line coverage details for targeted test improvements.

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

**Notes:** Opens an interactive HTML coverage view.

## 8) Format Go code automatically
**Scenario:** Style inconsistencies cause noisy diffs or lint failures.

```bash
go fmt ./...
```

**Notes:** Run before commit to keep formatting consistent.

## 9) Static checks with vet
**Scenario:** Code compiles, but you want extra checks for suspicious constructs.

```bash
go vet ./...
```

**Notes:** Catches common mistakes not always found by compiler.

## 10) Manage dependencies
**Scenario:** `go.mod` or `go.sum` has stale/unneeded entries after code changes.

```bash
go mod tidy
```

**Notes:** Cleans and syncs module dependency files.

## 11) Download dependencies explicitly
**Scenario:** CI or offline prep requires fetching all module dependencies in advance.

```bash
go mod download
```

**Notes:** Useful in Docker builds for caching dependency layers.

## 12) Debug with Delve
**Scenario:** You need breakpoints/step-through debugging for complex runtime issues.

```bash
dlv debug
```

**Notes:** Install Delve once via `go install github.com/go-delve/delve/cmd/dlv@latest`.
