---
name: swift-testing
description: Testing Swift code — the Swift Testing framework (`@Test`, `#expect`, `#require`, parameterised tests, traits) and when XCTest is still needed, structuring code so logic is testable without I/O, fakes over mocks, golden data shared across platforms and languages, numeric tolerances, testing view models and the C interface, and running `swift test` in CI. Use when writing or reviewing Swift tests.
---

# Swift Testing

Most tests should be fast, deterministic unit tests of pure logic that run with `swift test` on every platform the package supports.

## 1. Swift Testing for new tests

```swift
import Testing
@testable import Core

@Suite struct SliceOrderingTests {
    @Test func sortsByPositionAlongTheNormal() throws {
        let slices = try makeSlices(positions: [10, -5, 2.5])
        #expect(ordered(slices).map(\.position) == [-5, 2.5, 10])
    }

    @Test(arguments: [(0.0, 1.0), (2.5, 0.5), (-3.0, 2.0)])
    func resamplesAtAnySpacing(origin: Double, spacing: Double) throws {
        let grid = try #require(Grid(origin: origin, spacing: spacing, count: 8))
        #expect(resample(ramp, to: grid).count == 8)
    }
}
```

- `#expect` records a failure and continues; `#require` stops the test and unwraps optionals. Use `#require` for preconditions of the test, `#expect` for what is being checked.
- `#expect(throws: DicomError.missingTag(.rows)) { try parse(data) }` checks the specific error, not just that something threw.
- Parameterised tests replace loops: each argument is reported and re-runnable on its own.
- Suites are structs; each test gets a fresh instance, so set-up goes in `init` and there is no shared mutable state.
- Tests run in parallel by default. A test that needs exclusive access to something is a design smell; if unavoidable, mark its suite `.serialized`.
- Name tests by behaviour (`rejectsADoseGridWithZeroSpacing`), not by method.

XCTest is still needed for UI tests (XCUITest) and performance measurement (`measure`). The two frameworks can live in one target; don't mix their assertions inside one test.

## 2. Make logic testable

- Keep decisions in pure functions: values in, a value out. Parsing takes bytes, not a path. Geometry takes numbers, not a view.
- Put file, network, clock and GPU access behind small protocols owned by the code that uses them, and pass them in.
- Prefer a hand-written fake (an in-memory store, a fixed clock) over a mocking library. A fake that implements the protocol is checked by the compiler.
- Don't test private methods; test the behaviour through the type's interface.

## 3. Numbers

- Compare floating-point values with an explicit tolerance and a unit: `#expect(abs(got - want) < 1e-6)  // mm`. Write a small `isClose(_:_:tolerance:)` helper rather than repeating the expression.
- Test the awkward cases: anisotropic spacing, oblique orientations, flipped axes, a single slice, an empty structure, values at the limits of the stored type.
- Use non-symmetric matrices and non-square grids so a transposition or swapped axis fails.
- Seeded random round trips (transform then inverse, write then read) catch what hand-picked cases miss. Print the seed on failure.
- Never assert exact equality of results that depend on summation order or on a platform maths library.

## 4. Golden data

- Store inputs and expected outputs as files in the test target's resources (`resources: [.copy("Golden")]`) and load them through `Bundle.module`.
- Golden files are small, synthetic and reviewed. Regenerating them is a deliberate step with a script, never a side effect of running tests.
- When a second implementation exists in another language, both read the same golden files, so the two cannot drift.
- For DICOM, follow the dicom-rt plugin's test-data rules: synthetic only, in the designated folder.

## 5. View models and UI

- Test `@Observable` models directly: call the method, await it, assert the published state. Mark such tests `@MainActor`.
- Cover loading, empty, failed and loaded states, and cancellation.
- Test what a custom renderer is asked to draw (its input description), not pixels.
- Keep XCUITests few: one per whole user path, finding elements by accessibility identifier or label, waiting on `waitForExistence` rather than sleeping.
- Pencil pressure and hover cannot be exercised in the simulator. Keep the stroke maths pure and unit-tested, and check the real input on a device by hand.

## 6. The C interface

Where the package exports a C interface (see [swift-cross-platform](../swift-cross-platform/SKILL.md)), a few tests call the exported functions as a host would: a round trip of each argument type, an error path returning a status and message, a handle released once, and an oversized or null input refused without a crash.

## 7. Async tests

Tests are `async`. Await results; never sleep. Inject a clock for timeouts. Use `confirmation(expectedCount:)` to assert that a callback or stream event happened the expected number of times.

## 8. CI

- `swift test --parallel` on every supported platform, in debug, plus a release build.
- Treat warnings as errors in CI, including in test targets.
- Collect coverage (`swift test --enable-code-coverage`) as a guide to untested logic, not a target to pad.
- No retries. A flaky test is fixed or removed, with a note of the bug it exposed.
