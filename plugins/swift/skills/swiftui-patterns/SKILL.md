---
name: swiftui-patterns
description: SwiftUI app structure for iPad and Mac — state ownership with the Observation framework, small views and view models, navigation and multi-window scenes, async work tied to view lifetime, hosting a Metal or other custom-drawn view, Apple Pencil and pointer input, adapting one layout to iPad and Mac, accessibility and performance. Use when writing or reviewing SwiftUI views, view models or app scenes.
---

# SwiftUI Patterns

Assumes a recent deployment target with the Observation framework (`@Observable`). Check the project's minimum OS before using an API; note availability with `if #available` only where the older path is really supported.

## 1. State has one owner

| State | Where it lives |
|---|---|
| Transient view state (a toggle, a text field, a hover) | `@State private var` in the view |
| Screen or document state shared by several views | An `@Observable` model class, owned with `@State` by the view that creates it |
| App-wide services (the archive, settings) | Created once in the `App`, passed down with `.environment(_:)` |
| A value a child may change | `@Binding` (or `@Bindable` for a property of an observable model) |

```swift
@Observable @MainActor
final class ViewerModel {
    var slice = 0
    private(set) var state: LoadState = .idle
    func load(_ id: SeriesID) async { /* ... */ }
}
```

- Views read only what they show. Observation tracks property reads per view, so a view that reads `model.slice` is not redrawn when another property changes.
- Don't copy model state into `@State`; derive it. Two copies of one fact drift apart.
- Models are `@MainActor`. They call into the core for work and hold the result; they contain no drawing code.
- Avoid singletons. Passing dependencies through `init` or the environment keeps previews and tests possible.

## 2. Small views

- A view's `body` fits on a screen. Extract a subview (a new `struct`, not a computed property returning `some View`) when a part has its own state or is reused: a struct gets its own invalidation scope.
- Keep `body` pure: no side effects, no formatting of large data, no creating models.
- Put shared styling in a `ViewModifier` or a `ButtonStyle`, and colours, spacing and type in one tokens file. No literal colours in views.
- Give `ForEach` stable identities from the data (`Identifiable`), never array indices for content that can reorder.

## 3. Async work follows the view

```swift
.task(id: seriesID) { await model.load(seriesID) }
```

`.task` starts when the view appears and is cancelled when it disappears or `id` changes. Use it instead of `onAppear { Task { } }`. Long work runs off the main actor (see [swift-concurrency](../swift-concurrency/SKILL.md)) and the model publishes progress and results.

Show every state: loading, empty, failed (with what the user can do) and loaded.

## 4. Navigation and windows

- `NavigationSplitView` for sidebar and detail on iPad and Mac; `NavigationStack` with a typed path for drill-down. Navigation state is data in the model, so it can be restored and tested.
- Sheets and popovers are driven by an optional item (`.sheet(item:)`), not by a separate Boolean plus a value.
- Mac and iPad can open several windows: declare `WindowGroup(for:)` with a value type, and keep per-window state out of app-wide singletons.
- Add menu commands and keyboard shortcuts with `.commands` and `.keyboardShortcut` on Mac; the same actions must be reachable by touch on iPad.

## 5. Hosting a custom-drawn view

A Metal viewport is wrapped in `UIViewRepresentable` (iPad) or `NSViewRepresentable` (Mac).

- `makeUIView` creates the view once; `updateUIView` pushes changed values into it and must be cheap and idempotent. Don't recreate the renderer there.
- The `Coordinator` holds delegates and gesture targets. Release GPU resources in `dismantleUIView`.
- The renderer is a plain class that takes a description of what to draw (a value type) and knows nothing about SwiftUI. That description is what tests assert.
- Draw on demand (when the description changes), not on a free-running display link, unless something is animating.
- Overlay labels, handles and menus as SwiftUI views above the viewport so they are accessible and testable.

## 6. Pencil, touch and pointer

- Read `UITouch.type` to tell pencil from finger. A common rule is pencil draws and fingers pan and zoom; make it a setting.
- Use coalesced touches for smooth strokes and predicted touches for low latency, replacing predictions when the real samples arrive.
- Use pressure, azimuth and altitude where they mean something (brush size), and keep the tool usable at fixed pressure with a mouse.
- Pencil hover (`UIHoverGestureRecognizer`) previews the brush before contact. Squeeze and double-tap (`UIPencilInteraction`) should follow the user's system preference before any custom action.
- On Mac and with an iPad trackpad, support pointer hover, scroll to page slices, and secondary click.
- Hit targets are at least 44 points for touch. Don't rely on hover alone to reveal a control.

## 7. One layout for iPad and Mac

- Size views from the space they are given (`GeometryReader` sparingly, `ViewThatFits`, size classes), not from the device idiom.
- Respect safe areas and the iPad's resizable windows and split view.
- Isolate the few real platform differences behind `#if os(macOS)` in small wrapper views, not scattered through feature code.

## 8. Accessibility and text

- Every control has a label (`.accessibilityLabel`) that says what it acts on; icon-only buttons always need one.
- Support Dynamic Type: use text styles or scaled metrics, and let text wrap or truncate with a tooltip (`.help`).
- Don't convey state by colour alone. Honour Reduce Motion and Reduce Transparency.
- User-visible strings go through the string catalog, including ones built with interpolation.

## 9. Performance

- Measure with Instruments (SwiftUI and Time Profiler templates) before optimising.
- Keep expensive values out of `body`: compute them in the model and cache them.
- Use `List` or lazy stacks for long content; give rows a fixed, cheap layout.
- Avoid `AnyView` and frequent identity changes (`.id(UUID())`), which throw away view state and force a rebuild.
- High-frequency input (a drag, a pencil stroke) updates the renderer directly through the model, at most once per frame.
