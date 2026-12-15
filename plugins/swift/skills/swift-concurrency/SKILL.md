---
name: swift-concurrency
description: Swift 6 strict concurrency — `Sendable` and isolation, actors versus the main actor, structured concurrency with task groups, cancellation and progress for long computations, bridging callback APIs, and keeping heavy CPU work off the main actor. Use when writing or reviewing `async` code, actors, tasks, or when fixing data-race diagnostics.
---

# Swift Concurrency

Assumes the Swift 6 language mode, where data-race safety is checked by the compiler. A concurrency diagnostic is the compiler describing a possible race: fix the design, don't silence it.

Isolation defaults differ between toolchains and build settings (newer toolchains can make a module main-actor-isolated by default). Read the package's `swiftSettings` before assuming which actor un-annotated code runs on.

## 1. Decide where state lives

Every piece of mutable state has exactly one of these owners:

| Owner | Use for |
|---|---|
| A local variable or a value passed by copy | Almost everything. No sharing, no problem |
| `@MainActor` | State the UI reads: view models, selection, what is on screen |
| An `actor` | Shared mutable state off the main actor: a cache, an archive index, a job table |
| A lock (`Mutex` from `Synchronization`) | A tiny critical section that must be synchronous |

Don't make something an actor because it is "a service". An actor is for protecting state; a set of pure functions needs none.

## 2. `Sendable`

A value may cross between isolation domains only if it is `Sendable`.

- Structs and enums of `Sendable` members are `Sendable` automatically inside a module; declare it explicitly on `public` types.
- A `final class` is `Sendable` only if all stored properties are immutable `let`s of `Sendable` type.
- Closures passed to tasks must be `@Sendable`: capture values, not mutable references.
- `@unchecked Sendable` is a promise the compiler cannot check. Allow it only on a type that guards all its state with a lock, and write the invariant in a comment.
- Large buffers: pass an immutable `Array`/`Data` (copy-on-write, so no copy happens) or transfer ownership with a `sending` parameter. Never share an `UnsafeMutablePointer` between tasks.

## 3. Structured concurrency first

Prefer `async let` and task groups, which cancel and propagate errors for you, over unstructured `Task { }`.

```swift
func loadSeries(_ urls: [URL]) async throws -> [Slice] {
    try await withThrowingTaskGroup(of: Slice.self) { group in
        for url in urls { group.addTask { try await readSlice(url) } }
        var slices: [Slice] = []
        for try await slice in group { slices.append(slice) }
        return slices.sorted { $0.position < $1.position }
    }
}
```

- Bound the width of a group when each child holds memory or a file handle: add N tasks, then add the next as each finishes.
- Results arrive in completion order. Sort or index them; never rely on arrival order.
- `Task { }` is for the edge where synchronous code starts async work (a button handler). Keep the handle if it must be cancellable. `Task.detached` is rarely right.

## 4. Cancellation and progress

Long computations (resampling, registration, dose sums) must stop promptly when cancelled.

- Call `try Task.checkCancellation()` once per outer iteration (per slice, per optimiser step), not per voxel.
- Clean up with `defer`; cancellation arrives as a thrown `CancellationError`.
- Use `withTaskCancellationHandler` to cancel work that is not Swift async (a GPU job, a child process).
- Report progress through an `AsyncStream` or a callback marked `@Sendable`, at a bounded rate. Don't hop to the main actor per voxel.

## 5. Keep the main actor free

- UI types are `@MainActor`. Anything that takes more than a few milliseconds must not run there.
- Mark heavy functions so they run off the caller's actor (`nonisolated` plus `async`, or `@concurrent` on toolchains that have it), or put them in a non-main actor.
- An `await` inside an actor method is a suspension point: other calls can run and change the actor's state. Re-check assumptions after every `await` (re-read the cache entry; don't trust a value captured before).
- Don't block a thread of the cooperative pool: no semaphores, no `sleep`, no synchronous file reads of large files in async code. For unavoidable blocking calls, move them to a dedicated thread or queue and bridge with a continuation.

## 6. Bridging callbacks

```swift
func fetch() async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        legacyFetch { result in continuation.resume(with: result) }
    }
}
```

A continuation must be resumed exactly once on every path. Use the `Checked` variants; the unsafe ones are for measured hot paths only. A stream of events becomes an `AsyncStream`, with `onTermination` unregistering the callback.

## 7. Testing async code

- Tests are `async` and `await` the result; never sleep to wait for a task.
- Inject the clock (`any Clock<Duration>`) so timeouts and debounces are tested with a controllable clock.
- Test cancellation: start the work, cancel the task, and assert that it throws `CancellationError` and leaves no partial output.

## 8. Escape hatches

`nonisolated(unsafe)`, `@unchecked Sendable`, `@preconcurrency import` and `assumeIsolated` each need a comment stating why it is safe and what would make it unsafe. A pull request that adds one says so in its description.
