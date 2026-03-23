# PRD: Ad Unit Web Component Library v1

## Problem Statement

Publishers and ad-tech vendors need a standardized, framework-agnostic way to declare and manage ad slots on web pages. Today, ad integration requires tightly coupling page markup to specific header bidding frameworks (Prebid.js, Amazon TAM/apstag) and ad servers (Google Ad Manager). This coupling makes it difficult to swap vendors, test alternative configurations, or build reusable ad layouts. There is no declarative, encapsulated primitive for "an ad goes here" that cleanly separates slot lifecycle concerns from vendor-specific orchestration.

## Solution

An open-source web component library centered on an `<ad-unit>` custom element that acts as a pure lifecycle component. The `<ad-unit>` knows nothing about Prebid, GAM, or any third party — it manages its own DOM lifecycle, viewport detection, and container div, emitting synchronous custom DOM events at each stage. Vendor-specific logic lives in adapter modules (Prebid, GAM, apstag) that subscribe to these events and react accordingly. Publishers wire up adapters and bid configuration in their own JavaScript, giving them full control over auction orchestration while the component handles the declarative, reusable parts.

The library follows SOLID principles with a dependency injection pattern via a global adapter registry. Adapters are ES module imports that are tree-shakeable. The architecture is designed so the community can build and publish additional adapters for other header bidding frameworks and ad servers.

### Usage Example

```html
<ad-unit code="header-ad" sizes="728x90,970x250" gpid="/1234/homepage/header" pos="1">
</ad-unit>

<ad-unit code="sidebar-ad" sizes="300x250,300x600" gpid="/1234/homepage/sidebar" pos="6"
         fetch-margin="300px" render-margin="50px">
</ad-unit>
```

```js
import { AdServerRegistry, HeaderBiddingRegistry } from "ad-unit-component";
import { GamAdapter } from "ad-unit-component/adapters/gam";
import { PrebidAdapter } from "ad-unit-component/adapters/prebid";
import { ApstaAdapter } from "ad-unit-component/adapters/apstag";

// Register adapters globally
AdServerRegistry.register("gam", GamAdapter);
HeaderBiddingRegistry.register("prebid", PrebidAdapter);
HeaderBiddingRegistry.register("apstag", ApstaAdapter);

// Publisher configures bids however they want
PrebidAdapter.init({
  units: {
    "header-ad": [
      { bidder: "appnexus", params: { placementId: 13144370 } },
      { bidder: "rubicon", params: { accountId: 14062, siteId: 70608 } },
    ],
    "sidebar-ad": [
      { bidder: "appnexus", params: { placementId: 9876543 } },
    ],
  },
});

GamAdapter.init({ networkId: "/1234" });
```

## User Stories

1. As a publisher, I want to declare ad slots in HTML with `<ad-unit>` elements, so that my ad layout is readable and maintainable without JavaScript.
2. As a publisher, I want ad slots to automatically detect when they enter the viewport, so that ads are fetched and rendered at the right time without manual scroll listeners.
3. As a publisher, I want to configure fetch and render distance thresholds per ad unit, so that I can tune lazy-loading behavior for different placements (e.g., aggressive prefetch for above-the-fold, lazy for below).
4. As a publisher, I want to receive synchronous DOM events when an ad unit reaches each lifecycle stage, so that I can orchestrate auction timing without latency overhead.
5. As a publisher, I want to register a GAM adapter and have it automatically define GPT slots and render creatives when ad units emit events, so that I don't write boilerplate GPT integration code.
6. As a publisher, I want to register a Prebid adapter and configure bids per ad unit in JavaScript, so that I maintain full control over bidder selection and params.
7. As a publisher, I want to register an apstag adapter alongside Prebid, so that I can run Amazon TAM bids in parallel with Prebid.
8. As a publisher, I want to use multiple header bidding adapters simultaneously, so that I can maximize competition and yield.
9. As a publisher, I want ad unit events to bubble through the DOM, so that I can use event delegation with a single document-level listener instead of tracking individual elements.
10. As a publisher, I want events to be `composed: true`, so that they cross shadow DOM boundaries and reach document-level listeners.
11. As a publisher, I want the ad container div to live inside the ad unit's shadow DOM, so that ad styles and scripts are encapsulated from my page.
12. As a publisher, I want the shadow DOM to use open mode, so that GPT can render into the container via element reference (as officially supported by Google).
13. As a publisher, I want to trigger a single-unit auction on demand (e.g., for dynamically inserted units), so that I don't need a full page-level auction orchestrator for simple use cases.
14. As a publisher, I want ad units to self-clean when removed from the DOM (disconnect event, GPT slot cleanup), so that single-page apps don't leak ad state.
15. As a publisher, I want to refresh an ad unit programmatically, so that I can implement timed refresh or user-action-based refresh.
16. As an ad-tech vendor, I want to build a custom adapter for my header bidding framework, so that publishers using this library can integrate my product without forking.
17. As an ad-tech vendor, I want to build a custom ad server adapter, so that publishers not using GAM can still use this library.
18. As a developer, I want to import only the adapters I need via ES module imports, so that unused adapter code is tree-shaken from my bundle.
19. As a developer, I want TypeScript type definitions for the component, adapters, and registry, so that I get autocompletion and type safety.
20. As a developer, I want clear adapter interfaces documented and exported, so that I can implement a new adapter without reading library internals.
21. As a publisher, I want the `<ad-unit>` element to carry slot-level attributes (`code`, `sizes`, `gpid`, `pos`, `format`), so that slot configuration stays declarative and co-located with the markup.
22. As a publisher, I want sizes to support multiple formats (`"728x90,300x250"`, JSON arrays, ORTB format objects), so that I can use whichever notation I prefer.
23. As a publisher, I want adapters to be registered via a global registry, so that I configure them once and they apply to all ad units on the page.
24. As a publisher, I want to use `preventDefault()` on ad unit events, so that an adapter can signal "not ready yet" (e.g., bids still pending) and delay the next lifecycle stage.

## Implementation Decisions

### Core Component: `<ad-unit>`

- Pure lifecycle web component — zero vendor knowledge
- Shadow DOM (open mode) containing a managed container div for ad rendering
- IntersectionObserver for viewport detection with two configurable thresholds:
  - **Fetch zone**: when the unit is approaching the viewport (default ~200px margin). Emits `ad-unit:fetch`.
  - **Render zone**: when the unit is in or near the viewport (default 0px margin). Emits `ad-unit:render`.
- Thresholds configurable via `fetch-margin` and `render-margin` attributes
- All events are CustomEvents with `bubbles: true`, `composed: true`, and `cancelable: true`
- `dispatchEvent()` is synchronous — all listeners execute before the call returns, meeting latency requirements for header bidding
- Adapters (or publishers) can call `preventDefault()` to pause lifecycle progression (e.g., hold rendering until bids resolve)
- Event `detail` carries the ad unit's configuration (code, sizes, gpid, pos, container element reference, etc.)

### Lifecycle Events

| Event | Trigger | Purpose |
|---|---|---|
| `ad-unit:connected` | `connectedCallback` | Unit entered DOM, ready for slot definition |
| `ad-unit:fetch` | IntersectionObserver (fetch margin) | Time to start auction / request bids |
| `ad-unit:render` | IntersectionObserver (render margin) | Time to render the creative |
| `ad-unit:refresh` | Programmatic call | Unit should be refreshed |
| `ad-unit:disconnected` | `disconnectedCallback` | Unit leaving DOM, clean up slots |

### `<ad-bid>` Element — Removed

The `<ad-bid>` child element is scrapped. Bid configuration is a header-bidding concern and belongs in publisher JavaScript, passed to the appropriate adapter. This keeps the `<ad-unit>` component vendor-agnostic and avoids the ergonomic problems of passing complex bidder params through HTML attributes.

### Adapter Architecture

Two registries, both following the same pattern:

- `AdServerRegistry` — registers ad server adapters (GAM, future others)
- `HeaderBiddingRegistry` — registers header bidding adapters (Prebid, apstag, future others)

Registration pattern:
```
Registry.register(name: string, adapter: Adapter): void
Registry.get(name: string): Adapter | undefined
Registry.getAll(): Map<string, Adapter>
```

Adapters implement a defined interface and subscribe to `<ad-unit>` DOM events (typically at the document level via event delegation). The library exports the adapter interfaces so third parties can implement their own.

### Header Bidding Adapter Interface

Each header bidding adapter must handle:
- Listening for ad-unit lifecycle events
- Registering/unregistering ad units with the framework
- Managing bid configuration (accepting it from the publisher via `init()` or similar)
- Coordinating with the auction lifecycle

### Ad Server Adapter Interface

Each ad server adapter must handle:
- Defining slots when ad units connect
- Rendering creatives when ad units enter the render zone
- Setting targeting from header bidding results
- Cleaning up slots when ad units disconnect
- Refreshing slots on demand

### v1 Adapter Implementations

Three adapters ship with v1 to validate the architecture:

1. **GAM Adapter** — wraps Google Publisher Tag (`googletag`). Defines GPT slots, calls `display()`, sets targeting, handles refresh and cleanup.
2. **Prebid Adapter** — wraps Prebid.js (`pbjs`). Registers ad units, accepts bid config, coordinates `requestBids()`, sets targeting on the ad server.
3. **apstag Adapter** — wraps Amazon TAM (`apstag`). Registers slots with Amazon, fetches bids, sets targeting. Proves the pattern works beyond Prebid.

### Distribution

- ES module package with tree-shakeable imports
- Core: `import { AdUnit, AdServerRegistry, HeaderBiddingRegistry } from "ad-unit-component"`
- Adapters: `import { GamAdapter } from "ad-unit-component/adapters/gam"`
- TypeScript declarations included
- No runtime dependencies — adapters expect the vendor library (GPT, Prebid, apstag) to be loaded by the publisher

### Rendering

- The `<ad-unit>` creates and manages a container div inside its open shadow DOM
- GPT officially supports rendering into shadow DOM containers when passed an element reference instead of a string ID
- When Prebid wins via GAM, the Prebid Universal Creative (loaded in GAM's iframe) walks up `window.parent` frames to find `pbjs` and calls `renderAd()` — this works regardless of shadow DOM since iframes have their own browsing context
- The component is responsible for the container div lifecycle; the ad server adapter is responsible for what gets rendered into it

## Testing Decisions

### What makes a good test

Tests should verify external behavior through the component's public API — attributes, properties, emitted events, and DOM output. Tests should NOT assert on internal implementation details like private method calls or internal state. A test should break only when the component's behavior changes, not when its internals are refactored.

### Modules to test

1. **`<ad-unit>` component** — lifecycle events fire at the right times, attributes reflect correctly, shadow DOM contains the container div, IntersectionObserver thresholds are configurable, `preventDefault()` pauses lifecycle, cleanup on disconnect
2. **Size parser utility** — all input formats produce correct output (existing tests are a good foundation)
3. **AdServerRegistry / HeaderBiddingRegistry** — register, get, getAll, duplicate handling, unknown adapter lookup
4. **GAM Adapter** — responds to ad-unit events, calls correct GPT methods, sets targeting, handles refresh/cleanup (mock `googletag`)
5. **Prebid Adapter** — responds to ad-unit events, calls correct Prebid methods, passes bid config correctly (mock `pbjs`)
6. **apstag Adapter** — responds to ad-unit events, calls correct apstag methods (mock `apstag`)

### Prior art

The existing test suite (`ad-unit.test.ts`, `ad-bid.test.ts`, `parse-sizes.test.ts`) uses `bun:test` with `@happy-dom/global-registrator` for DOM APIs and mocks `window.pbjs`. The same pattern extends naturally to adapter tests — mock the vendor global and assert the adapter calls the right methods in response to ad-unit events.

## Out of Scope

- **Auction orchestration** — the library does not own when or how auctions are triggered across multiple units. Publishers orchestrate this themselves (or a future higher-level package could).
- **Video and native ad formats** — v1 focuses on banner/display ads. Video (`mediaTypes.video`) and native (`mediaTypes.native`) support can be added later.
- **Server-side header bidding** (Prebid Server, Amazon UAM server-side) — v1 targets client-side only.
- **Ad quality / brand safety** — not a component-level concern.
- **Analytics / reporting adapters** — could be built as adapters listening to the same events, but not in v1.
- **SSR / server-side rendering** — web components require a browser; no SSR story in v1.
- **Package naming / npm scope** — to be decided before publish.
- **Visual UI** (loading states, placeholder skeletons, collapse-on-no-fill) — possible future enhancement, not in v1.

## Further Notes

- The `<ad-bid>` element from the current codebase will be removed entirely. Its test file and any references in the demo should be cleaned up.
- The current `<ad-unit>` implementation has direct Prebid.js coupling (`window.pbjs.que`, `addAdUnits`, `removeAdUnit`) that must be fully removed and replaced with the event-driven architecture.
- Google's official GPT shadow DOM sample confirms that `googletag.display(element)` works with open shadow DOM, which validates the rendering approach.
- The synchronous nature of `dispatchEvent()` is critical for header bidding latency. Adapters can block on events and even use `preventDefault()` as a coordination mechanism — no custom event bus or callback management needed.
- Community extensibility is a first-class goal. The adapter interfaces and registry should be well-documented and stable, since third-party adapters will depend on them.
- Best-practice examples and documentation for common setups (Prebid + GAM, Prebid + GAM + apstag, GAM-only) should accompany the library, though documentation authoring is not part of this PRD's implementation scope.
