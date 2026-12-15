---
name: swift-cross-platform
description: Portable Swift packages — SwiftPM layout for a core library that builds on Windows, macOS, iOS and Linux, which frameworks are Apple-only, Foundation differences off Apple platforms, exposing a stable C interface so another runtime (Node, Electron) can load the library, memory ownership across that boundary, and CI on each platform. Use when writing a shared Swift core, editing `Package.swift`, or adding code that must compile outside Apple platforms.
---

# Cross-Platform Swift

A shared core must give the same answers everywhere. Keep it free of platform frameworks, and prove it by building and testing it on every target in CI.

Toolchain details here change between Swift releases, especially on Windows. Check the installed toolchain's documentation before relying on a specific flag or attribute.

## 1. Package layout

```
Package.swift
Sources/
  Core/            # pure Swift: data model, geometry, algorithms. No platform imports
  CoreC/           # the C interface over Core (see §4)
Tests/
  CoreTests/
```

- One `Package.swift` with `swiftLanguageModes: [.v6]` and explicit `platforms:` minimums for Apple targets.
- Pin dependencies in `Package.resolved` and commit it. Prefer few dependencies: each one must build on every platform.
- UI, Metal and file-dialog code live in the app, never in `Core`.

## 2. What is Apple-only

These do not exist on Windows or Linux and must not be imported by the core: SwiftUI, UIKit, AppKit, Combine, Metal, Accelerate, CoreGraphics, CoreImage, Network, os (`Logger`, signposts), CryptoKit, and Objective-C interop (`@objc`, `NSObject` subclasses, selectors, key-value observing).

Portable replacements:

| Need | Use |
|---|---|
| Collections, algorithms | The standard library, `swift-collections`, `swift-algorithms` |
| SIMD maths | The standard library's `SIMD4<Float>` and friends, not `simd`/Accelerate |
| Atomics, locks | `Synchronization` (`Mutex`, `Atomic`) |
| Logging | `swift-log` |
| Hashing, crypto | `swift-crypto` |
| Networking | `swift-nio`, behind your own small protocol |
| Reactive streams | `AsyncSequence` / `AsyncStream` |

If one platform has a faster path (Accelerate on Apple), put it behind `#if canImport(Accelerate)` with the portable implementation as the reference, and test that both give the same result within a stated tolerance.

## 3. Foundation off Apple platforms

Foundation is available on Windows and Linux, but it is a different implementation with gaps.

- Import only what is needed (`import Foundation` in the core is acceptable; avoid it in hot numeric files, which need only the standard library).
- `URLSession` and other networking types need `import FoundationNetworking` behind `#if canImport(FoundationNetworking)`.
- Paths: use `URL(fileURLWithPath:)` and `appending(path:)`; never build a path with `"/"`. Windows paths can exceed 260 characters and contain drive letters.
- Text: don't assume a file-system encoding or case sensitivity. Decode bytes explicitly (`String(decoding:as:)` or a named encoding).
- Byte order: read binary formats with explicit `littleEndian`/`bigEndian` conversions through `loadUnaligned(as:)`; never cast a pointer to a struct.
- `Int` is 64-bit on every supported target; still use fixed-width types (`UInt16`, `Int32`) for anything read from or written to a file.
- Floating-point results can differ in the last bits between platforms and between debug and release builds. Compare with tolerances and avoid fast-math flags in the core.

Use `#if os(Windows)` / `#if canImport(...)` sparingly and only at the edge. A core full of conditionals is two cores.

## 4. A C interface for other runtimes

Another runtime cannot call Swift directly: the Swift ABI is not stable on Windows or Linux. Export plain C functions and treat that header as the product's contract.

- Export with the toolchain's C-export attribute (`@_cdecl("sw_volume_resample")`, or the official `@c` attribute where the toolchain supports it) on `public` functions, and ship a hand-written or generated C header that matches.
- Only C types cross: fixed-width integers, `Double`/`Float`, pointers, and `@convention(c)` function pointers. No Swift strings, arrays, optionals of structs, generics or errors.
- Strings are UTF-8 `UnsafePointer<CChar>` with a documented owner. Buffers are pointer plus count.
- **Errors:** return a status code; never let a Swift error or trap escape. Provide `sw_last_error_message` or an out-parameter for the text.
- **Handles:** hand out opaque pointers made with `Unmanaged.passRetained(obj).toOpaque()` and require a matching `sw_x_release` call. Document that every handle is released exactly once.
- **Memory:** whoever allocates frees. Either the caller passes a buffer and its capacity, or the library returns a buffer with a `sw_buffer_free` function. Never free across allocators.
- **Threads:** state which functions are thread-safe. Callbacks into the host (progress) arrive on a library thread unless documented otherwise; a JavaScript host must marshal them to its own thread.
- **Versioning:** export `sw_abi_version()` and check it at load. Add functions; don't change existing signatures.
- Build as a dynamic library (`type: .dynamic` product) and ship the Swift runtime libraries beside it on Windows.
- A long computation takes a cancellation flag or handle and reports progress through a C callback at a bounded rate.

Keep this layer thin: convert arguments, call the core, convert the result. No logic lives here, so the core's tests cover the behaviour and a small set of C-level tests cover the conversions.

## 5. CI on every platform

- Build and run `swift test` on Windows, macOS and Linux for every pull request. A core that is only built on a Mac is not portable.
- Pin the toolchain version (`.swift-version` or the CI image) and use the same one on all platforms.
- Build release as well as debug: optimisation exposes undefined behaviour in unsafe code and changes floating-point results.
- Cache the `.build` folder keyed on `Package.resolved` and the toolchain version.
- Hold all platforms to one set of golden inputs and expected outputs, stored once, so a difference between platforms is a test failure.

## 6. Unsafe code

Scoped `withUnsafeBytes` / `withUnsafeBufferPointer` closures are fine for parsing and for the C boundary. Never let a pointer escape its closure, never keep one across an `await`, and bounds-check every offset computed from file contents before reading.
