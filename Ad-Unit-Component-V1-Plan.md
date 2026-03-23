# Plan: Ad Unit Web Component Library v1

> Source PRD: ~/Development/docs/prd/ad-unit-component-v1.md

## Architectural decisions

Durable decisions that apply across all phases:

- **Custom element name**: `<ad-unit>` — registered via `customElements.define("ad-unit", AdUnit)`
- **Shadow DOM**: Open mode, contains a managed container div for ad rendering
- **Event contract**: All lifecycle events are `CustomEvent` with `bubbles: true`, `composed: true`, `cancelable: true`. Events are synchronous via `dispatchEvent()`.
- **Event names**: `ad-unit:connected`, `ad-unit:fetch`, `ad-unit:render`, `ad-unit:refresh`, `ad-unit:disconnected`
- **Event detail shape**: Contains ad unit configuration — `code`, `sizes` (as `number[][]`), `gpid`, `pos`, `format`, and a reference to the container element
- **Attributes**: `code`, `sizes`, `gpid`, `pos`, `format`, `fetch-margin`, `render-margin`
- **Adapter pattern**: Two global registries (`AdServerRegistry`, `HeaderBiddingRegistry`) with `register(name, adapter)` / `get(name)` / `getAll()`. Adapters listen to ad-unit events via document-level event delegation.
- **Distribution**: ES module package. Core at root import, adapters via subpath exports (e.g., `ad-unit-component/adapters/gam`)
- **No runtime dependencies**: Adapters expect vendor libraries (GPT, Prebid, apstag) to be loaded by the publisher
- **Testing**: `bun:test` with `@happy-dom/global-registrator`. Mock vendor globals. Test external behavior only.
- **`<ad-bid>` is removed**: Bid configuration lives in publisher JavaScript, passed to header bidding adapters

---

## Phase 0: Research — Raw Custom Elements API vs Lit

**User stories**: Foundational decision affecting all subsequent phases

### What to build

Evaluate whether Google's Lit library provides meaningful benefits over the raw Custom Elements API for this project. The decision should be based on:

- **Bundle size**: Lit adds ~5-7KB minified+gzipped. For a library that publishers embed on every page, this cost matters. Measure against the expected size of the raw implementation.
- **Shadow DOM and event ergonomics**: Does Lit simplify the event dispatching pattern (CustomEvent with bubbles/composed) or the shadow DOM container div management? Or does it add abstraction over things we need fine-grained control of?
- **Reactive attribute handling**: Lit's `@property` decorator handles attribute reflection and type coercion. Compare ergonomics vs manual `observedAttributes` + `attributeChangedCallback`.
- **Community precedent**: Are similar ad-tech or infrastructure-level web component libraries built with Lit or raw API?
- **Consumer impact**: If a publisher already uses Lit (or doesn't), does our choice create conflicts or version coupling?

Output a short decision document with the recommendation. If the raw API is chosen, note any specific Lit patterns worth borrowing (e.g., attribute reflection approach).

### Acceptance criteria

- [ ] Bundle size comparison documented (raw vs Lit)
- [ ] Ergonomic comparison for the specific patterns this library needs (events, shadow DOM, attribute reflection)
- [ ] Community precedent surveyed (at least 3 comparable libraries checked)
- [ ] Decision documented with rationale
- [ ] If Lit is chosen: add as a dependency. If raw API: document which Lit patterns to borrow.

---

## Phase 1: Core component rewrite + event system

**User stories**: 1, 4, 9, 10, 11, 12, 14, 21, 22

### What to build

Rewrite `<ad-unit>` as a pure lifecycle component with zero vendor knowledge. Remove `<ad-bid>` entirely (element, tests, exports, demo references). The component should:

- Attach an open shadow DOM containing a managed container div
- Reflect attributes (`code`, `sizes`, `gpid`, `pos`, `format`) as properties with appropriate type coercion
- Emit `ad-unit:connected` in `connectedCallback` with the unit's configuration in `event.detail`
- Emit `ad-unit:disconnected` in `disconnectedCallback`
- Expose the container div reference via `event.detail` so adapters can pass it to ad servers
- Retain the existing `parseSizes` utility (already generic)

Strip all Prebid-specific code: remove `window.pbjs` references, `toAdUnit()`, `#registerWithPrebid()`, `#unregisterFromPrebid()`, `#collectBids()`. Remove the `bids` attribute. Update types to remove Prebid-specific interfaces from the core (they'll move to the Prebid adapter later).

### Acceptance criteria

- [ ] `<ad-bid>` element, its tests, and all references removed
- [ ] `<ad-unit>` has no imports or references to Prebid, GAM, or any vendor
- [ ] Shadow DOM (open mode) renders with a container div inside
- [ ] `ad-unit:connected` fires synchronously when element enters DOM, with `detail` containing `code`, `sizes`, `gpid`, `pos`, `format`, and container element reference
- [ ] `ad-unit:disconnected` fires when element leaves DOM
- [ ] Events have `bubbles: true`, `composed: true`, `cancelable: true`
- [ ] A document-level `addEventListener("ad-unit:connected", ...)` receives the event (proving bubbling + composed works through shadow DOM)
- [ ] Attribute reflection works for all observed attributes with correct types
- [ ] `parseSizes` utility and its tests still pass
- [ ] All new behavior covered by tests

---

## Phase 2: Viewport detection (IntersectionObserver)

**User stories**: 2, 3, 15, 24

### What to build

Add IntersectionObserver-based viewport detection to `<ad-unit>`. The component should emit `ad-unit:fetch` when the element enters the fetch zone and `ad-unit:render` when it enters the render zone. Each event fires only once per lifecycle (reset on disconnect/reconnect).

- **Fetch zone**: configurable via `fetch-margin` attribute (default `"200px"`). Uses `rootMargin` on the observer.
- **Render zone**: configurable via `render-margin` attribute (default `"0px"`).
- Two separate IntersectionObserver instances (one per threshold) created in `connectedCallback`, disconnected in `disconnectedCallback`.
- If a listener calls `preventDefault()` on `ad-unit:fetch` or `ad-unit:render`, the component should track that the lifecycle stage was blocked. The component should expose a method to retry the blocked stage (e.g., `element.proceed()`), allowing adapters to release the hold when ready.
- Add a `refresh()` method on the element that emits `ad-unit:refresh`.

### Acceptance criteria

- [ ] `ad-unit:fetch` fires when element is within `fetch-margin` of the viewport
- [ ] `ad-unit:render` fires when element is within `render-margin` of the viewport
- [ ] Default margins are 200px (fetch) and 0px (render)
- [ ] Custom margins work via `fetch-margin` and `render-margin` attributes
- [ ] Each event fires at most once per connected lifecycle
- [ ] `preventDefault()` on fetch/render prevents the next lifecycle stage from auto-progressing
- [ ] `refresh()` method emits `ad-unit:refresh` event
- [ ] Observers are cleaned up on disconnect
- [ ] Re-connecting the element resets the lifecycle (events can fire again)
- [ ] All behavior covered by tests

---

## Phase 3: Registry + adapter interfaces

**User stories**: 16, 17, 19, 20, 23

### What to build

Create the adapter registry infrastructure and TypeScript interfaces that adapters must implement. This is the extension point that makes the library open for community adapters.

Two registries with identical APIs:
- `AdServerRegistry` — for ad server adapters (GAM, etc.)
- `HeaderBiddingRegistry` — for header bidding adapters (Prebid, apstag, etc.)

Registry API: `register(name, adapter)`, `get(name)`, `getAll()`. Registering a duplicate name should warn and overwrite (not throw), since hot-reload scenarios may re-register.

Define and export TypeScript interfaces for both adapter types. The interfaces should define:
- An `init()` method for publisher configuration
- A `destroy()` method for cleanup
- The adapter `name` property

The interfaces should NOT prescribe which events to listen to or how — that's the adapter's concern. The interfaces exist to give type safety and discoverability to adapter authors.

### Acceptance criteria

- [ ] `AdServerRegistry` and `HeaderBiddingRegistry` exported from the package root
- [ ] `register(name, adapter)` stores the adapter, retrievable via `get(name)`
- [ ] `getAll()` returns all registered adapters
- [ ] Duplicate registration warns (console) and overwrites
- [ ] `get()` for unknown name returns `undefined`
- [ ] TypeScript interfaces exported: `AdServerAdapter`, `HeaderBiddingAdapter`
- [ ] Interfaces include `name`, `init()`, and `destroy()` at minimum
- [ ] All registry behavior covered by tests

---

## Phase 4: Demo rewrite + packaging

**User stories**: 18

### What to build

Rewrite the demo page to use the new event-driven architecture. This becomes the end-to-end development harness that adapter phases build against. Update the build system for subpath exports.

**Demo:**
- Multiple `<ad-unit>` elements with different configurations
- Document-level event listeners that log all lifecycle events to a visible debug panel
- Manual wiring of GPT and Prebid via their raw APIs in response to ad-unit events (this proves the event contract works before adapters encapsulate it)
- Show the full flow: connected → fetch → render → (optional refresh) → disconnected

**Packaging:**
- Update `build.ts` to support multiple entry points (core + each adapter subpath)
- Update `package.json` `exports` map with subpath entries for adapters (even though adapter implementations don't exist yet, the paths should be reserved)
- Update `index.ts` exports to include registries, interfaces, and remove all Prebid/AdBid exports
- Verify tree-shaking works: importing only the core should not pull in adapter code

### Acceptance criteria

- [ ] Demo page shows ad-unit lifecycle events firing in real-time in a debug panel
- [ ] Demo manually wires GPT slot definition and display in response to ad-unit events (proving the pattern)
- [ ] Build produces separate chunks for core and each adapter subpath
- [ ] `package.json` exports map includes `"."` and `"./adapters/*"` paths
- [ ] Importing `"ad-unit-component"` gives core only (AdUnit, registries, interfaces, parseSizes)
- [ ] Dev server runs and serves the updated demo

---

## Phase 5: GAM adapter

**User stories**: 5, 14

### What to build

The first real adapter — wraps Google Publisher Tag (`googletag`). The adapter listens to ad-unit lifecycle events at the document level and manages GPT slots accordingly.

Event handling:
- `ad-unit:connected` → `googletag.defineSlot(adUnitPath, sizes, container)` using the element reference from `event.detail`, then `googletag.enableServices()`
- `ad-unit:render` → `googletag.display(container)` using the shadow DOM container element reference
- `ad-unit:refresh` → `googletag.pubads().refresh([slot])`
- `ad-unit:disconnected` → `googletag.destroySlots([slot])`

The adapter must:
- Accept configuration via `init()` (at minimum: network ID / ad unit path prefix)
- Maintain a mapping of ad-unit `code` → GPT `Slot` object
- Use GPT's command queue pattern (`googletag.cmd.push`) for safe async initialization
- Provide a method to set targeting on a slot (used by header bidding adapters after auction)
- Implement the `AdServerAdapter` interface

### Acceptance criteria

- [ ] Adapter registers with `AdServerRegistry`
- [ ] Implements `AdServerAdapter` interface
- [ ] Defines GPT slot on `ad-unit:connected` using element reference (not string ID)
- [ ] Calls `googletag.display()` on `ad-unit:render` with shadow DOM container element
- [ ] Refreshes slot on `ad-unit:refresh`
- [ ] Destroys slot on `ad-unit:disconnected`
- [ ] Exposes method to set key-value targeting on a slot by ad-unit code
- [ ] Uses `googletag.cmd` queue pattern for initialization safety
- [ ] Importable via `"ad-unit-component/adapters/gam"`
- [ ] Tests mock `googletag` and verify correct method calls in response to events

---

## Phase 6: Prebid adapter

**User stories**: 6, 8, 13

### What to build

Wraps Prebid.js (`pbjs`). The adapter listens to ad-unit lifecycle events and manages Prebid ad unit registration and auction triggering.

Event handling:
- `ad-unit:connected` → Register the ad unit with Prebid (if bid config exists for this unit's code)
- `ad-unit:fetch` → Trigger `requestBids()` for this unit. On bid response, set targeting on the ad server adapter's slot. Optionally use `preventDefault()` on the fetch event to hold rendering until bids resolve.
- `ad-unit:disconnected` → `removeAdUnit(code)`

The adapter must:
- Accept bid configuration via `init()` — a mapping of ad-unit code → array of bidder configs
- Use Prebid's command queue pattern (`pbjs.que.push`)
- Coordinate with the registered ad server adapter to set targeting after bids return
- Support single-unit auction (not just page-level)
- Implement the `HeaderBiddingAdapter` interface

Move Prebid-specific types (`PrebidAdUnit`, `Bid`, `BidParams`, etc.) from core into this adapter module.

### Acceptance criteria

- [ ] Adapter registers with `HeaderBiddingRegistry`
- [ ] Implements `HeaderBiddingAdapter` interface
- [ ] Accepts per-unit bid config via `init()`
- [ ] Registers ad units with Prebid on `ad-unit:connected`
- [ ] Calls `requestBids()` on `ad-unit:fetch` for the specific unit
- [ ] Sets targeting on the ad server slot after bids return
- [ ] Removes ad unit on `ad-unit:disconnected`
- [ ] Uses `pbjs.que` command queue pattern
- [ ] Prebid-specific types live in this adapter module, not in core
- [ ] Importable via `"ad-unit-component/adapters/prebid"`
- [ ] Tests mock `pbjs` and verify correct method calls in response to events

---

## Phase 7: apstag adapter

**User stories**: 7, 8

### What to build

Wraps Amazon TAM (`apstag`). This phase proves the adapter pattern works with a fundamentally different vendor API — apstag uses a different initialization flow, bid request shape, and targeting format than Prebid.

Event handling:
- `ad-unit:connected` → Register the slot with apstag
- `ad-unit:fetch` → Call `apstag.fetchBids()` for this slot. On response, set targeting via the ad server adapter.
- `ad-unit:disconnected` → Clean up any apstag state

The adapter must:
- Accept configuration via `init()` (publisher ID, slot-level config)
- Handle apstag's async initialization (`apstag.init()`)
- Coordinate with the ad server adapter for targeting, same as the Prebid adapter
- Implement the `HeaderBiddingAdapter` interface
- Work alongside the Prebid adapter simultaneously (multiple header bidding adapters active at once)

### Acceptance criteria

- [ ] Adapter registers with `HeaderBiddingRegistry`
- [ ] Implements `HeaderBiddingAdapter` interface
- [ ] Accepts slot config via `init()`
- [ ] Registers slots with apstag on `ad-unit:connected`
- [ ] Calls `apstag.fetchBids()` on `ad-unit:fetch`
- [ ] Sets targeting on the ad server slot after bids return
- [ ] Works simultaneously with the Prebid adapter (both registered, both responding to events)
- [ ] Importable via `"ad-unit-component/adapters/apstag"`
- [ ] Tests mock `apstag` and verify correct method calls in response to events
- [ ] Integration test: both Prebid and apstag adapters active, both respond to same ad-unit events without conflict
