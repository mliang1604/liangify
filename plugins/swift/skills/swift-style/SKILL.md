---
name: swift-style
description: Swift language best practices — value types first, optionals without force-unwrapping, enums with associated values and exhaustive switches, typed errors, access control and module boundaries, naming per the API Design Guidelines, and numeric safety for scientific code. Use when writing or reviewing `.swift` files.
---

# Swift Style

Assumes Swift 6 language mode (`swiftLanguageModes: [.v6]` in `Package.swift`) with warnings treated as errors in CI. If the package is still in Swift 5 mode, moving it to 6 comes first; see [swift-concurrency](../swift-concurrency/SKILL.md).

## 1. Value types first

Model data as `struct` and `enum`. Reach for `final class` only when identity or shared mutable state is the point (a cache, a device handle), and for `actor` when that state is touched from more than one task.

```swift
// Bad — reference semantics for plain data; two owners can disagree
class Spacing { var x = 1.0, y = 1.0, z = 1.0 }

// Good
struct Spacing: Equatable, Sendable { var x, y, z: Double }
```

- Make stored properties `let` unless mutation is needed.
- Derive `Equatable`, `Hashable`, `Codable` and `Sendable`; don't hand-write what the compiler synthesizes.
- Large buffers inside a struct are still cheap to pass: `Array` and `Data` are copy-on-write. Avoid accidental copies in hot loops by mutating in place (`inout`, `withUnsafeMutableBufferPointer`).

## 2. Optionals: no force-unwrap

`!`, `try!` and `as!` crash the process. They are allowed only where failure is a programmer error that a test would catch on first run (a literal regex, a bundled resource), with a comment saying so.

```swift
// Bad
let rows = dataset.rows!

// Good — fail with a reason the caller can act on
guard let rows = dataset.rows else { throw DicomError.missingTag(.rows) }
```

- `guard let` for early exit, `if let` for a short optional branch, `??` for a real default. Don't default a missing value to `0` to make the code compile.
- Don't use implicitly unwrapped optionals (`var x: T!`) outside framework-imposed lifecycles.

## 3. Enums for state, exhaustive switches

When a value has several valid shapes, use an enum with associated values, not a struct of optionals.

```swift
enum LoadState {
    case idle
    case loading(progress: Double)
    case loaded(Volume)
    case failed(LoadError)
}
```

Switch without `default` over your own enums so that adding a case is a compile error at every use. Use `@unknown default` only for enums from other modules that may grow.

## 4. Errors

- Throw; don't return `nil` or a sentinel for a failure the caller needs to tell apart.
- Define one error enum per module boundary, with cases the caller can act on and associated values that say what was wrong. Conform to `LocalizedError` only at the UI edge.
- Typed throws (`throws(DicomError)`) suit a small closed module where callers switch over every case; plain `throws` is fine elsewhere.
- Never `catch {}`. Either handle the error, rethrow it, or convert it with the original attached.
- `precondition` for programmer errors that must also stop a release build; `assert` for debug-only checks. Never use either to validate input from a file or the network.

## 5. Access control and module boundaries

- Default to `internal`; mark only the intended API `public`. Use `private` for anything a file's other types should not touch.
- `package` access shares helpers between targets of one package without publishing them.
- A `public` struct needs an explicit `public init`; the synthesized one is internal.
- Avoid `open` and `@inlinable` until there is a measured need: both freeze implementation details into the API.

## 6. Naming

Follow the Swift API Design Guidelines:

- Clarity at the point of use: `volume.resampled(to: grid)`, not `volume.resample(grid)`.
- Methods that mutate are verbs (`sort()`); those that return a new value are nouns or participles (`sorted()`).
- Booleans read as assertions: `isEmpty`, `hasDose`.
- Types and protocols `UpperCamelCase`; everything else `lowerCamelCase`. Acronyms keep one case: `dicomURL`, `URLSession`.
- No type prefixes; the module is the namespace.

## 7. Protocols and generics

- Start with a concrete type. Extract a protocol when a second conformer or a test fake exists.
- Prefer `some Protocol` (one concrete type, no boxing) for parameters and results; use `any Protocol` only when values of different types must be stored together.
- Constrain generics as narrowly as the body needs (`<T: BinaryFloatingPoint>`), and specialise hot numeric paths rather than routing them through an existential.

## 8. Numeric safety

Swift integer arithmetic traps on overflow, which is the right default.

- Convert between integer widths with `Int(exactly:)` or `numericCast` when the value comes from a file; `Int16(x)` traps on overflow and `truncatingIfNeeded:` silently wraps.
- Use `&+`, `&*` only where wrap-around is intended, and say so in a comment.
- Compare floating-point results with a tolerance, and state its unit (`abs(a - b) < 1e-6 // mm`).
- Keep units in names or types (`spacingMM`, `struct Millimetres`), never in a comment alone.
- `Float` and `Double` are not interchangeable in reproducible maths: pick one per algorithm and keep it the same on every platform.

## 9. Miscellaneous

- `// MARK: -` sections over thousand-line types; extensions to group protocol conformances.
- `defer` for cleanup that must run on every exit path.
- No global mutable state. A `static let` is fine; a `static var` needs an owner (an actor) or a reason.
- Don't silence a warning with `@unchecked Sendable`, `nonisolated(unsafe)` or `@preconcurrency` without a comment that states the invariant making it safe.
- Format with the project's `swift-format` configuration if it has one; otherwise match the surrounding code.
