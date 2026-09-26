# Sprint 2 — Review and validation

Reviewed on September 25, 2026 against [`develop` at `702b258`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258).

## Validation performed

- Inspected the networking, session, authentication, inventory, restaurant, decision, analytics, context and location implementations.
- Compared the four local feature implementations with their published counterparts: the inventory, restaurant and decision branches have equivalent final file contents despite differing commit histories; analytics is already synchronized.
- Confirmed that PRs #28, #29, #30 and #31 are merged into `develop`, followed by the context/location work in PR #34. PR #35 was still open.
- Built the integrated revision for the generic iOS Simulator destination in Debug with signing disabled. **Result: BUILD SUCCEEDED** for the simulator build, including arm64 and x86_64 compilation.
- The compiler reports an isolation warning in `InventoryRepository.swift:19`: the default argument references the main-actor-isolated `defaultWithinDays` property from a nonisolated context. This is not a build failure under the reviewed configuration, but should be resolved before stricter concurrency settings are enabled.
- No test target is configured in the Xcode project. This review did not execute authenticated backend journeys or a physical-device GPS test.

Reproducible build command, run from the repository root:

```sh
xcodebuild \
  -project CampusMeal/CampusMeal.xcodeproj \
  -scheme CampusMeal \
  -configuration Debug \
  -sdk iphonesimulator \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath /tmp/campusmeal-swift-validation \
  CODE_SIGNING_ALLOWED=NO build
```

## Findings from source review

The following findings describe the reviewed implementation. Runtime reproduction remains pending where indicated; this documentation update does not modify application code.

### Concurrent refresh requests can invalidate a recovered session

[`SessionManager.refreshSession()`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Session/SessionManager.swift#L72) starts a refresh for every caller and clears the session on any refresh failure. If two protected requests return 401 together, both can submit the same refresh token. With token rotation, one can succeed and another fail, allowing the failure to clear newly saved credentials. Main-actor isolation does not serialize the entire operation across the network await.

Recommended correction: share one in-flight refresh task among concurrent callers and ensure an older response cannot overwrite a newer session. Validate using two simultaneous 401 responses and a single-use refresh token.

### Repeated location requests can overwrite a waiting continuation

[`LocationProvider.requestCoordinates()`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Location/LocationProvider.swift#L33) stores only one authorization continuation and one location continuation. The location toggle can start another task while a previous request is pending. Toggling it off and on before a location response can replace the waiting continuation, leaving the earlier task suspended.

Recommended correction: coalesce requests or prevent a second request while one is active, and explicitly complete or cancel all waiters. Validate rapid toggle changes while permission or location acquisition is pending.

### The Restaurants “Filters” label has no action

[`RestaurantsView`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Feature/Restaurants/RestaurantsView.swift#L50) renders “Filters” as `Text`, not as a button. Context can currently be edited through Home → Change. Wire the label to the shared context editor if filtering is intended to be available directly from this screen.

### Context display and previously loaded results have separate lifetimes

Restaurants and Decision observe `ContextStore` for their summary text, but their loaded responses are separate state. Requests run on view appearance and explicit refresh/retry, without a context-keyed task. Consequently, a context update does not itself guarantee that every cached result is invalidated, and old cards can remain visible while a new request is pending.

Recommended correction: key requests by a context revision, clear or label outdated results during reload, and discard responses that belong to an older context. Validate changing the budget after viewing a comparison and returning to the retained tab.

## Current product limits

| Area | Verified limit |
|---|---|
| Profile | Placeholder view; no visible account management or logout action |
| Inventory | Expiring-items list; full add/edit/delete workflow is not implemented in the Swift UI |
| Analytics | Bounded retry with in-memory deduplication; no persistent offline queue |
| Context | In-memory storage; only Universidad de los Andes is defined as a manual campus |
| Base URL | Fixed to `http://localhost:3000/api/v1/`; physical-device configuration needs an accessible host |
| Restaurant/decision data | Live backend responses required; no successful runtime integration is claimed by the build result |
| External routes | Actual behavior depends on backend provider configuration; deterministic mode is not a live provider test |
| Evidence | Current-build screenshots, video and backend event evidence remain to be captured |

## Runtime checks still to execute

| Scenario | Expected result |
|---|---|
| Register, login and relaunch | Session is established and restored from Keychain |
| Two simultaneous unauthorized requests | One shared refresh succeeds without accidental logout |
| Invalid or revoked refresh token | Local session clears and Login appears |
| Expiring inventory with zero and multiple items | Correct empty state or backend-prioritized list |
| Restaurant search with tight time/budget constraints | Matching results or an explicit empty state |
| Route provider unavailable | Clear availability status and no screen crash |
| Change context after loading results | Result cards and displayed context stay consistent |
| Deny GPS permission or toggle location repeatedly | Manual campus remains usable and no location task hangs |
| Show a comparison and select an option | Backend receives correctly linked impression/selection events |
| Retry the same analytics event | Backend idempotency prevents duplicate storage |

[Return to Sprint 2](Sprint-2)
