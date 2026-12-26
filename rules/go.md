---
trigger: glob
globs: "**/*.go, **/go.mod"
description: Go coding rules covering exported surface, package organization, dependency assembly, concurrency and locking, error handling, variadic options, code style, completion checks, and version migrations.
---

# Go coding rules

Applies to any task that reads, writes, reviews, or refactors Go code. More
specific project rules take precedence when they conflict; project-specific Go
conventions live in the owning repository's `AGENTS.md`.

## Exported surface

- Decide visibility from the package interface and caller value, not from file
  placement. Export a declaration only when callers must name, construct,
  configure, embed, wrap, inspect, or branch on it as part of the supported
  package contract; keep compiled state, parser state, caches, routing, and
  internal reuse helpers unexported even when shared across files.
- Prefer accepting interfaces and returning concrete types. Export built-in
  and default adapters as ordinary concrete types with usable zero values when
  practical, so callers can compose or wrap them without losing capabilities;
  return an interface only when concrete identity is outside the contract.
- Expose fields callers are expected to configure on exported structs. Keep
  fields private only when direct construction or mutation would bypass an
  invariant, and document that invariant on the type or field.
- Keep method receivers consistent across a type: use pointer receivers when
  any method mutates state, holds a `sync.Mutex` or other non-copyable field,
  or is large; use value receivers for small immutable values (such as
  concrete option types). Never copy structs containing `sync.Mutex` or other
  `noCopy` fields.
- Document every exported type, interface, function, method, constant,
  variable, and struct field at its declaration (including each interface
  method). Begin declaration comments with the declared name and state domain
  meaning and caller contract (references, units, sign rules, allowed values,
  zero/omitted semantics); audit all affected declarations for missing or
  stale comments before finishing a public-interface change.
- Treat every exported declaration as a compatibility commitment and verify
  its observable behavior through an external-package test.

## Package organization

- Never create or use a Go `internal` package or an `internal/` directory in
  any scenario (production code, tests, generated code, adapters, or tooling).
  Place shared or implementation-specific code in a regular package named for
  its responsibility.
- Organize files by owned behavior, not by declaration kind. A file named
  after its package holds package docs, primary domain types, and primary
  interface when cohesive; do not split files mechanically by options,
  dependencies, constructors, or startup declarations.
- Do not create `types.go`, `helper.go`, `helpers.go`, `misc.go`, or
  `utils.go` by default. Keep types and small helpers with their owning
  behavior; extract a file only for a named cohesive responsibility (such as
  `validation.go` or `pagination.go`, or `api.go` with `API` / `HTTPAPI` when
  a package owns an HTTP adapter).
- Maintain strict implementation/test file pairs (`foo.go` and `foo_test.go`).
  Do not create test files without a matching implementation file or generic
  files such as `extension_test.go`, `misc_test.go`, or `helpers_test.go`.
  Update paired test files in the same change and check for orphaned
  `*_test.go` files before finishing.

## Entry points, dependency assembly, and options

- **No `init()` or global singletons**: do not define `init()` functions in
  new code (including tests, generated code, tools, and examples) and do not
  create global singleton package variables.
- **Standard `Run` composition root**: expose runnable services and components
  as `func Run(ctx context.Context, options *Options) error` (or
  `Run<Role>(ctx context.Context, options *Options) error` when a package owns
  multiple roles), paired with `NewDefaultOptions() *Options` when defaults
  apply. `Run` validates options, constructs shared dependencies once, injects
  direct dependencies explicitly, owns reverse-order `defer` teardown of
  resources it creates, and blocks until `ctx` cancellation or component
  failure.
- **Thin `cmd/...` and strict parameter roles**: keep `cmd/...` limited to
  flag/config binding, signal context, logging, error reporting, and dispatch
  to `Run` / `Run<Role>`. `Options` holds pure configuration, not constructed
  dependencies; `context.Context` controls lifetime and is not a dependency
  container.

### Variadic options

- **Operation options** (recurring hot-path calls such as Store
  Get/List/Create/Watch): use an open interface (`XxxOption` with exported
  `ApplyToXxx(*XxxOptions)`) implemented by concrete immutable value types
  (`<Stem>Option`) rather than captured closures, plus one `ApplyXxxOptions`
  expander per accumulator. Keep constructor and type stems aligned
  (`WithSort` -> `SortOption`, `DefaultSize` -> `DefaultSizeOption`); one
  shared concrete option implements every applicable `ApplyToXxx` without
  operation-prefixed duplicates. Use `WithXxx` to set/enable, `DefaultXxx`
  only for omitted values, and parameterless `WithXxx()` for booleans (add
  `WithoutXxx` only when callers need explicit disabling).
- **Construction options** (low-frequency startup/constructor setup outside
  hot paths): open functional options (`type XxxOption func(*XxxOptions)`)
  with exported accumulator fields are fine; resolve defaults first, apply
  options once in declaration order, and validate in the owner. Choose between
  interface and function options by lifecycle semantics and verify performance
  claims with benchmarks rather than assumptions.

## Concurrency, context, and locking

- **Structured goroutine lifetimes**: never launch fire-and-forget goroutines
  (`go fn()`) without a clear exit condition, cancellation path, and join
  point. Prefer `errgroup.WithContext` (or `sync.WaitGroup.Go` on Go 1.25+ for
  error-free fan-out) over hand-rolled goroutine and error-channel loops.
- **`context.Context`-driven lifecycle**: prefer `ctx` cancellation
  (`Run(ctx context.Context) error`) over ad-hoc `Start`/`Stop` methods with
  manual `stopCh` channels and state flags unless an explicit contract needs a
  non-blocking handle. Pass `ctx` as the first parameter of blocking, I/O, or
  lifecycle functions and never store `context.Context` in a struct field;
  every blocking read, wait, or loop inside an `errgroup` must respond
  directly to `ctx.Done()`.
- **Ownership of `Close`**: whoever constructs or opens a resource registers
  `defer r.Close()` (checking close errors when required); constructors
  receiving an external client, store, or connection borrow it and never close
  it. Make `Close` idempotent and clean up partially initialized resources
  before returning a constructor error.
- **Minimal lock scopes**: never hold a `sync.Mutex` across blocking I/O,
  network calls, or callbacks into external code—copy needed state or release
  the lock before invoking callbacks. Use `atomic` types when a single atomic
  value avoids mutex contention.

## Error handling

- Never write success-path checks such as `if err == nil` (including
  `if err == nil { ... } else { ... }`). Handle `err != nil` first—including
  expected errors such as not-found inside the `err != nil` branch—and let the
  successful path continue linearly.
- Wrap errors with `fmt.Errorf("<operation>: %w", err)` when callers may
  inspect them with `errors.Is` / `errors.As`, or `%v` when intentionally
  hiding internal errors at a boundary. Never compare errors with `==` or
  substring matching when `errors.Is` / `errors.As` applies.
- Handle each error once: either log it at the boundary or return it wrapped,
  never both.
- Return `error` for all runtime and I/O failures; reserve `panic` strictly
  for unreachable programmer invariants or `Must*` helpers documented to panic.

## Code style

- Format Go source with `gofmt`.
- Declare every local variable as close as possible to its first use. Never
  use grouped `var (...)` blocks inside function bodies (zero-valued,
  initialized, or mixed); declare each local variable individually with `:=`
  or a single-line `var name Type` at its use point. Reserve grouped
  `var (...)` exclusively for related package-level declarations such as
  sentinel errors.
- Name functions and methods by their complete domain operation or returned
  concept (avoid vague names such as `Process`, `Handle`, `Execute`,
  `Configuration`, or `Data`).
- Keep function return lists small (typically `(T, error)` or
  `(T, func(), error)`); group four or more return values into a named struct.
- Encapsulate resource cleanup inside the producer as an opaque, idempotent
  `destroy`/`cleanup` callback (e.g., `sync.OnceFunc`) or on the returned
  handle rather than returning internal paths or teardown flags.
- Keep short declarations, keyed struct literals (2–3 short fields), and short
  call chains (e.g., `log.FromContext(ctx).Error(err, "refresh cache")`) on
  one line; expand only when length, >3 fields, nesting, or comments harm
  readability, reformatting only the level that needs expansion.
- Order interface methods by semantic capability with blank lines separating
  distinct groups; group comments carry semantics not evident from method
  names.

```go
// Compact when short (<=3 fields); expand only the level that needs it.
user := UserInfo{Name: "user", Enabled: true}
config := Config{
  Name:    "worker",
  Policy:  Policy{Mode: "strict", Retries: 3},
  Targets: []Target{{Name: "primary", Weight: 100}},
}
```

## Completion checks

- Run the repository's canonical formatting, generation, test, vet, lint, and
  static-analysis commands for the affected scope. Without canonical checks,
  run `gofmt`, `go test ./...`, `go vet ./...`, and a maintained static
  analyzer such as `staticcheck`.
- Run official Go `modernize` analyzers on affected packages (including tests
  and applicable build tags); verify which analyzers `gopls` or `go fix`
  enables and report unavailable checks as unverified.
- For sequential benchmarks targeting Go 1.24+, prefer `for b.Loop()` where
  applicable, verify timer boundaries and compiler optimizations, and preserve
  `b.RunParallel` semantics.
- Resolve every diagnostic in the changed scope by fixing the owning code and
  removing unused declarations, unreachable branches, ineffective assignments,
  stale compatibility code, and orphaned helpers rather than suppressing valid
  diagnostics.
- Regenerate generated Go and schema artifacts through their owning generator
  after contract changes and verify a second run produces no diff.

## Supported-version migrations

- Read supported Go language, toolchain, and dependency versions from module
  and build configuration; write for that declared range without preserving
  older-version compatibility unless an explicit external contract requires it.
- Treat deprecation and version-compatibility diagnostics in the affected path
  as migration work: confirm replacements against the module's selected
  version, preserve observable semantics, and migrate every equivalent use in
  scope without narrowing the supported public surface.
- When the supported minimum version advances, remove obsolete compatibility
  branches, wrappers, build constraints, and tests, and update generated
  artifacts and caller documentation when contracts change.
