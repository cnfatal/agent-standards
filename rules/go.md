---
trigger: glob
globs: "**/*.go, **/go.mod"
description: Go coding rules covering exported surface, package organization, dependency assembly, variadic options, code style, error flow, completion checks, and supported-version migrations.
---

# Go coding rules

Applies to any task that reads, writes, reviews, or refactors Go code. More
specific project rules take precedence when they conflict. Project-specific Go
conventions live in the owning repository's `AGENTS.md`.

## Exported surface

- Decide visibility from the package interface and caller value, not from file
  placement. Files organize one package implementation; crossing a file does
  not by itself justify exporting a declaration.
- Export a declaration when callers must name, construct, configure, embed,
  wrap, inspect, or branch on it as part of the supported package interface.
- Export built-in and default adapters as ordinary concrete types when they
  occupy an open interface seam. Make their zero value usable when practical,
  and have constructors return the concrete type so callers can compose or
  wrap it without losing capabilities.
- Prefer accepting interfaces and returning concrete types. Return an interface
  only when the concrete identity is intentionally outside the contract and
  exposing it would provide no supported caller operation.
- Keep compiled representations, parser state, reflection metadata, routing,
  merge machinery, caches, and other invariant-bearing implementation details
  unexported, even when several files in the package collaborate through them.
- Expose fields callers are expected to configure on exported structs. Keep
  fields private only when direct construction or mutation would bypass an
  invariant; document that invariant on the type or field.
- Export constructors and operations needed to use an exported type without
  duplicating package logic. Do not export implementation helpers merely to
  make package-internal reuse visible.
- Document every exported type, interface, function, method, constant,
  variable, and struct field at its declaration, including each interface
  method. Begin declaration comments with the declared name and explain its
  domain meaning and caller contract (references, units, sign rules, allowed
  values, zero or omitted semantics). Check all affected declarations and
  fields for missing or stale comments before completing a public-interface
  change.
- Treat every exported declaration as a compatibility commitment. Document it
  and test its observable behavior through an external-package test.

## Package organization

- Never create or use a Go `internal` package, and never place Go code under an
  `internal/` directory. This prohibition applies in all scenarios, including
  production code, tests, generated code, shared implementations, adapters,
  and development tooling. Put shared or implementation-specific code in a
  regular package whose name describes its responsibility.
- Organize files by owned behavior, not by declaration kind. A file named after
  its package is a conceptual entry point only; use it for package docs,
  primary domain types, and primary interface when cohesive.
- Do not create `types.go` by default; keep a type with the interface or
  behavior that owns it unless a substantial set of domain types is shared by
  several equally important implementations.
- Do not create generic `helper.go`, `helpers.go`, `misc.go`, or `utils.go`
  files. Keep a small helper with its primary caller; extract a file only for
  a named, cohesive responsibility such as `validation.go` or `pagination.go`.
- When a package owns an HTTP adapter, `api.go` may contain it and its route
  registration (`API` if HTTP is the only protocol adapter; `HTTPAPI` when
  multiple protocol adapters exist or are expected).
- Maintain strict implementation/test file pairs (`foo.go` and `foo_test.go`).
  Do not create a test file without its corresponding implementation file, or
  generic test files such as `extension_test.go`, `misc_test.go`, or
  `helpers_test.go`. When renaming, moving, splitting, merging, or deleting an
  implementation file, update its paired test file in the same change and check
  for orphaned `*_test.go` files before finishing.

## Entry points and dependency assembly

- Do not define `init()` functions in new code (including production code,
  tests, generated code, tools, and examples) and do not create global
  singleton package variables. Construct shared instances once in the
  composition root (`Run`) and pass direct dependencies explicitly.
- Keep `cmd/...` limited to process configuration, context, logging, error
  reporting, and dispatch to `Run` or `Run<Role>`. Options contain
  configuration, not constructed dependencies; `context.Context` controls
  lifetime and is not a dependency container.
- Organize files by runtime or domain behavior rather than splitting
  mechanically by options, dependencies, constructors, or startup declarations.

```go
// Forbidden: package variable creates a global singleton.
var defaultCache = NewCache()

// Forbidden: init performs implicit initialization outside the composition root.
func init() {
  RegisterCache(NewCache())
}

// Each structure declares only the direct dependencies it uses.
type API struct {
  Store Store
  Cache *Cache
}

type Worker struct {
  Cache *Cache
}

type Runtime struct {
  API    *API
  Worker *Worker
}

// Run is the composition root. Options contain configuration, not constructed
// dependencies. Context controls lifetime; it is not a dependency container.
func Run(ctx context.Context, options *Options) error {
  storage, err := NewStore(ctx, options.Store)
  if err != nil {
    return err
  }

  // Shared lifetime does not require a global singleton. Create one instance
  // here and inject it into every structure that directly depends on it.
  cache := NewCache(storage)

  target := &Runtime{
    API:    NewAPI(storage, cache),
    Worker: NewWorker(cache),
  }
  return target.Run(ctx)
}
```

## Variadic options

Choose the option representation from its lifecycle and extension semantics.
Do not assume either a function or an interface is inherently faster; use
benchmarks and escape analysis for performance claims.

### Operation options

Operation options are expanded on recurring calls such as Store List, Get,
Create, Watch, or controller event processing. Model them as open interfaces
implemented by concrete values:

```go
type ListOptions struct {
  Size int
  Sort string
}

type ListOption interface {
  ApplyToList(*ListOptions)
}

type DefaultSizeOption int

func (option DefaultSizeOption) ApplyToList(options *ListOptions) {
  if options.Size == 0 {
    options.Size = int(option)
  }
}

func DefaultSize(size int) DefaultSizeOption {
  return DefaultSizeOption(size)
}
```

- Use an exported `ApplyToXxx(*XxxOptions)` method and an exported accumulator
  when external packages may define operation options. Do not seal the option
  vocabulary behind a private method or an unexported accumulator.
- Have constructors return concrete option types. Do not return a captured
  closure for an operation option.
- When one semantic option applies to several operations, use one concrete type
  that implements each applicable `ApplyToXxx` interface.
- Provide one `ApplyXxxOptions` expansion function per accumulator. Store and
  adapter implementations use it instead of repeating option loops.
- Keep option values immutable while applying them. Scalar fields may replace
  earlier values in declaration order; collection semantics must be explicit.

#### Operation option naming

- Name the accumulator `XxxOptions`, its variadic interface `XxxOption`, the
  application method `ApplyToXxx`, and the expansion function
  `ApplyXxxOptions`.
- Name a concrete option by its semantic setting as `<Stem>Option`. Do not put
  the target operation in the concrete type or constructor name. One concrete
  option implements every applicable operation interface.
- Keep the constructor suffix and concrete type stem identical:
  `WithSort` returns `SortOption`, `WithFieldRequirements` returns
  `FieldRequirementsOption`, and `DefaultSize` returns `DefaultSizeOption`.
- Use `WithXxx` to set, append, or enable a value unconditionally. Use
  `DefaultXxx` only to fill an omitted value. Use `WithXxxFromYyy` when the
  constructor converts another representation.
- Model a boolean capability as a parameterless `WithXxx()`. Do not use
  `WithXxx(bool)`. Add `WithoutXxx` only when callers currently need an
  explicit disabling operation.
- Do not duplicate a shared semantic option as operation-prefixed constructors
  such as `WithGetResourceVersion` or `WithDeleteResourceVersion`; use one
  `WithResourceVersion` constructor and implement the applicable interfaces.

### Construction options

Functional options remain appropriate for low-frequency construction and
startup configuration when callers intentionally need arbitrary accumulator
mutation or the option itself can fail:

```go
// Bad: external packages cannot add or compose options.
type ProgramOption interface {
  apply(*programOptions)
}

// Good: the option vocabulary and accumulator are open.
type ProgramOptions struct {
  Sources []Source
}

type ProgramOption func(*ProgramOptions)

func WithSources(sources ...Source) ProgramOption {
  return func(options *ProgramOptions) {
    options.Sources = sources
  }
}
```

- Use construction functional options only outside recurring request, storage,
  event, and reconciliation hot paths.
- Export both the function type and accumulator type, and export the fields
  that external construction options need to modify.
- A captured closure in a construction option is acceptable only when its
  initialization-only lifecycle makes that allocation immaterial or a
  benchmark demonstrates that it is acceptable.
- Resolve defaults first, then apply option functions once in declaration
  order. Keep validation with the module that owns the resulting settings.

## Code style and error flow

- Format Go source with `gofmt`.
- Declare every local variable as close as possible to its first use. Never use
  grouped `var (...)` blocks inside function bodies (whether zero-valued,
  initialized, or mixed); declare each local variable individually with `:=` or
  a single-line `var name Type` at its point of use. Reserve grouped `var (...)`
  exclusively for related package-level declarations such as sentinel errors.
- Name functions and methods by their complete domain operation or returned
  concept (avoid vague names such as `Process`, `Handle`, `Execute`,
  `Configuration`, or `Data`). Rename a function in the same change when its
  responsibility or return concept changes.
- Never write success-path checks such as `if err == nil` (including
  `if err == nil { ... } else { ... }`). Handle `err != nil` first—including
  expected errors such as not-found inside the `err != nil` branch—and let the
  successful path continue linearly.
- Keep function return lists small (typically `(T, error)` or
  `(T, func(), error)`). When a function would return four or more values,
  group the result into a named struct.
- Encapsulate resource cleanup and post-processing inside the producer as an
  opaque, idempotent `destroy`/`cleanup` callback (for example via
  `sync.OnceFunc`) or on the returned handle rather than returning internal
  paths, handles, or teardown flags for callers to clean up.

### Function and interface declarations

- Keep a function or method declaration on one line when the complete
  declaration remains reasonably short and readable. Do not vertically expand
  parameters merely because there is more than one parameter.
- Split a declaration across lines only when the single-line form is too long
  or when the parameter structure materially benefits from grouping.
- Order interface methods by semantic capability. Keep closely related methods
  together and separate distinct groups with one blank line. Make each group
  evident through method names and contracts; group comments carry semantics
  not expressed by the methods themselves.

### Composite literals and chained calls

```go
// Good: a short two-field value stays compact.
user := UserInfo{Name: "user", Enabled: true}

// Good: expand when the value has several fields or complex nesting.
config := Config{
  Name:    "worker",
  Enabled: true,
  Policy:  Policy{Mode: "strict", Retries: 3},
  Targets: []Target{{Name: "primary", Weight: 100}},
}
```

- Keep a keyed struct literal with two or three short fields on one line when
  the complete value remains easy to scan. The same applies to short nested
  literals and short slice or map elements.
- Expand a literal when it has more than three fields, contains long
  expressions, needs comments, or its nesting makes the single-line form hard
  to read. Use one field per line at the level that needs expansion; simple
  nested values may remain compact. Do not expand a readable literal
  mechanically.
- Keep short, readable call chains on one line (such as
  `log.FromContext(ctx).Error(err, "cache billing account")` and
  `time.Now().UTC()`). Split a chain across lines only when its length or
  structure harms readability; choose breaks that expose meaningful stages.

## Completion checks

- Before finishing a Go change, run the repository's canonical formatting,
  generation, test, vet, lint, and static-analysis commands for the affected
  scope. When the repository defines no canonical checks, run `gofmt`,
  `go test ./...`, `go vet ./...`, and a maintained static analyzer such as
  `staticcheck`.
- Run official Go `modernize` analyzers on affected packages (including tests
  and applicable build tags). Passing `go test`, `go vet`, or `staticcheck`
  covers those tools only; verify which `modernize` analyzers are enabled in
  `gopls` or `go fix` and report unavailable checks as unverified.
- For sequential benchmarks targeting Go 1.24 or newer, prefer `for b.Loop()`
  where applicable, verify timer boundaries and compiler optimizations, and
  preserve `b.RunParallel` semantics.
- Resolve every diagnostic in the changed scope by fixing the owning code and
  removing unused declarations, unreachable branches, ineffective assignments,
  stale compatibility code, and orphaned helpers rather than suppressing valid
  diagnostics.
- Regenerate generated Go and schema artifacts through their owning generator
  after contract changes and verify a second run produces no diff.

## Supported-version migrations

- Read the supported Go language, toolchain, and dependency versions from the
  repository's module and build configuration. Write for that declared range;
  do not preserve compatibility with older versions unless an explicit
  external contract requires it.
- Treat deprecation and version-compatibility diagnostics in the affected call
  path as migration work. Confirm the replacement against the version actually
  selected by the module, preserve observable semantics, and migrate every
  equivalent use in the affected scope.
- A language, toolchain, or dependency migration does not itself authorize
  narrowing exported names, visibility, or signatures. Preserve the supported
  public surface unless an explicit versioned contract requires a breaking
  change.
- When the supported minimum version advances, remove compatibility branches,
  wrappers, build constraints, and tests whose only purpose was the previous
  version. Update generated artifacts and caller documentation when the
  migration changes an observable contract.
