# Sprint 2 — CampusMeal iOS

CampusMeal helps students decide whether to cook, walk to a restaurant, or order food according to their available time, budget, dietary preferences and inventory. This page documents the Swift implementation and its integration with the shared backend.

**Reviewed version:** [`develop` at `702b258`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258), September 25, 2026. The integration into `main` is proposed in [PR #35](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/35); it was open at the time of review. Compilation and source inspection are recorded below; live backend and device validation are separate checks.

## 1. Implemented Business Questions

The sprint connects immediate meal decisions with historical measurement. BQ2 makes expiring ingredients visible, BQ4 narrows restaurant choices using context, and BQ5 compares alternatives. BQ8 measures which explanations accompany higher selection rates, providing evidence for later product improvements.

The responsibility assignments below follow the team's existing sprint plan; they do not imply that every contribution or peer review has been independently verified.

| ID | Business question | Type | Assigned owner | Rationale and Swift implementation |
|---|---|---|---|---|
| BQ2 | Which inventory items expire within three days, and in which order should they be consumed? | Type 2 | Juan Pablo Bedoya Cruz | Prioritizing perishable food supports waste reduction. `InventoryRepository` requests the backend's ordered results; Home and Inventory display them. |
| BQ4 | Which open restaurants fit the user's location, available time, budget and dietary preferences? | Type 2 | Natalia Espitia | A nearby restaurant is useful only if the whole meal fits the user's constraints. `RestaurantsRepository` sends the shared context and returns restaurant and route information. |
| BQ5 | Which cooking, walking or delivery alternative best balances time, cost, expiration priority and context? | Type 2 | Daniel Vargas | A common comparison makes the trade-offs visible. `DecisionRepository` requests the server's ranked alternatives; `ComparisonView` displays their scores and explanations without recalculating the ranking. |
| BQ8 | Which recommendation explanation has the highest selection rate? | Type 3 | Carlos Poveda | Recommendation impressions and selections connect an explanation with a subsequent action. `AnalyticsTracker` sends events linked by `recommendationId`; aggregation belongs to the backend. |

### Business-question traceability

| Question | Inputs | Processing boundary | Client result | Evidence |
|---|---|---|---|---|
| BQ2 | Authenticated user and `withinDays=3` | Backend inventory filtering and ordering | Expiration list, empty state or retry | [PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28) |
| BQ4 | Coordinates, campus, time, budget, diet, delivery flag and request time | Backend restaurant search and route integration | Restaurant cards, detail, route availability status | [PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29) |
| BQ5 | Shared context and server-side inventory | Backend comparison service | Cook / Walk / Order alternatives and explanations | [PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30) |
| BQ8 | Recommendation id, impression or selection, platform and event timestamp | Backend event ingestion and aggregation | Event submission; no BQ8 dashboard in this Swift target | [PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) |

## 2. Analytics Pipeline

The client sends authenticated requests to a versioned NestJS API. PostgreSQL stores operational data, generated recommendations and analytics events. BQ2, BQ4 and BQ5 answer immediate user questions. BQ8 groups historical interactions by the explanation associated with the server's recommendation.

```mermaid
flowchart TD
    IOS[SwiftUI client] -->|Context and authenticated requests| API[NestJS REST API]
    ANDROID[Android client: shared system design] --> API
    API --> DB[(PostgreSQL)]
    ROUTES[Route provider adapter] --> API
    DB --> OPER[BQ2, BQ4 and BQ5 processing]
    OPER -->|Results and recommendationId| API
    API --> IOS
    IOS -->|Impression and selection events| EVENTS[Analytics ingestion]
    EVENTS --> DB
    DB --> METRICS[BQ8 explanation selection metrics]
```

### Event contract

`POST /api/v1/analytics/events` receives `clientEventId`, `recommendationId`, `eventType`, `selectedAlternative`, `platform` and `occurredAt`. The client uses `platform = IOS`, an ISO-8601 timestamp and a UUID created once per event. Impression payloads encode `selectedAlternative` as JSON `null`; selection payloads use `COOK`, `WALK` or `ORDER`.

The explanation category is resolved by the backend from the recommendation. The event body contains no coordinates, passwords or authentication tokens; authentication travels in the HTTP header.

`AnalyticsTracker` attempts delivery up to three times for retryable errors, reusing the event id. It remembers impression ids in memory to avoid repeated submission for the same recommendation during the process lifetime. Delivery failures do not block the screen. There is no persistent offline queue: an event can be lost after retries or app termination.

In the inspected backend implementation, `selectionRate` is the number of distinct selected recommendations divided by distinct displayed recommendations, grouped by explanation type. A selection also establishes that the recommendation was displayed. The rate ranges from 0 to 1 and is rounded to four decimals. `GET /api/v1/analytics/explanation-selection` exposes these metrics to an authorized analyst; the Swift app does not currently display this report.

## 3. Complete Application Architecture Design

### Architectural overview

The shared design uses one NestJS backend for Swift and Kotlin clients. It centralizes validation, authentication, recommendation rules and analytics so the platforms can use the same API contracts. PostgreSQL supports relationships among users, inventory, recommendations and events. External route-provider details are isolated behind an adapter.

The iOS source was inspected at the revision above. Backend descriptions were cross-checked against the local `CampusMealBack` source. Android implementation and a production deployment were not independently validated in this review.

```mermaid
flowchart LR
    subgraph Client[iOS application]
        V[SwiftUI feature views]
        C[ContextStore and LocationProvider]
        R[Feature repositories]
        N[APIClient]
        S[SessionManager]
        K[KeychainSessionStore]
        V --> C
        V --> R
        R --> N
        S --> K
        S -->|Authorization and refresh callbacks| N
    end
    N -->|JSON over HTTP in local development| API[NestJS API]
    API --> DB[(PostgreSQL)]
    API --> ROUTE[RouteProviderPort and adapters]
```

**Why these boundaries:** views handle presentation and interaction; repositories define feature-specific requests; `APIClient` handles serialization and HTTP errors; `SessionManager` owns authentication state and token refresh. Features do not manipulate Keychain or implement their own authentication retry loops. `ContextStore` gives Home, Restaurants and Decision a common context.

### Component responsibilities

| Component | Responsibility | Source |
|---|---|---|
| Navigation | Switch between Login and the Home / Inventory / Decide / Profile tabs | [Navigation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258/iOS/Navigation) |
| Network | JSON requests, typed decoding, HTTP error mapping and one retry after successful token refresh | [APIClient](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Network/APIClient.swift) |
| Session | Observable login state, Keychain token storage, refresh and logout operations | [SessionManager](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Session/SessionManager.swift) |
| Context | In-memory context and BQ4/BQ5 request construction | [ContextModels](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Feature/Context/ContextModels.swift) |
| Location | Request device coordinates; return no coordinates on denial or location error | [LocationProvider](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Location/LocationProvider.swift) |
| Feature repositories | Auth, inventory, restaurant and comparison API contracts | [Features](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258/iOS/Feature) |
| Analytics | Impression and selection submission with bounded retry | [AnalyticsTracker](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/702b258/iOS/Core/Analytics/AnalyticsTracker.swift) |
| Design system | Shared colors, Inter fonts and typography | [DesignSystem](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258/iOS/Core/DesignSystem) |

### Recommendation communication flow

```mermaid
sequenceDiagram
    participant User
    participant View as SwiftUI
    participant Context as ContextStore
    participant Repo as DecisionRepository
    participant API as Backend
    participant Tracker as AnalyticsTracker
    User->>View: Save time, budget, diet and location
    View->>Context: Update MealContext
    View->>Repo: Compare using current context
    Repo->>API: POST meal-decisions/compare
    API-->>Repo: recommendationId and ranked alternatives
    Repo-->>View: Decoded response
    View->>Tracker: Record impression when alternatives exist
    Tracker->>API: POST analytics/events
    User->>View: Choose an alternative
    View->>Tracker: Record selection
    Tracker->>API: POST analytics/events
```

The shared `recommendationId` links the displayed comparison to analytics. Choosing an alternative marks the UI selection and submits an event; it does not place an order or initiate payment.

## 4. API Communication Contracts

The current client base URL is `http://localhost:3000/api/v1/`, configured in `APIClient.shared`. Protected requests include `Authorization: Bearer <accessToken>`. Successful responses are decoded directly from the JSON root, without a generic `data` envelope.

| Operation | Endpoint | Swift consumer |
|---|---|---|
| Register | `POST auth/register` | `AuthRepository` |
| Login | `POST auth/login` | `AuthRepository` |
| Refresh tokens | `POST auth/refresh` | `SessionManager` |
| Logout | `POST auth/logout` | `SessionManager.endSession()`; no Profile button yet |
| Expiring inventory | `GET inventory/expiring?withinDays=3` | `InventoryRepository` |
| Restaurant search | `POST restaurants/search` | `RestaurantsRepository` |
| Restaurant detail | `GET restaurants/:id` | `RestaurantsRepository` |
| Meal comparison | `POST meal-decisions/compare` | `DecisionRepository` |
| Analytics event | `POST analytics/events` | `AnalyticsTracker` |

The backend also defines inventory management and analyst-report endpoints. Their availability in the backend does not imply an implemented management or reporting screen in this Swift target.

Error decoding expects `statusCode`, `code`, `message`, `timestamp` and `path`. `APIError` maps HTTP statuses to typed client errors. After a protected request returns 401, the client attempts refresh and repeats that request once if refresh succeeds. Refresh failure clears the local session.

## 5. Architectural and Design Patterns

| Pattern | Implementation | Reason |
|---|---|---|
| Client-server | Swift client calls the shared REST API | Centralizes data and business rules across platforms |
| Repository per feature | `AuthRepository`, `InventoryRepository`, `RestaurantsRepository`, `DecisionRepository` | Keeps endpoint and DTO knowledge outside view layout |
| Observable state | `@Observable` on `SessionManager` and `ContextStore`; SwiftUI `@State` for screen state | Updates the UI when observed state changes |
| Dependency injection | Repositories accept an `APIClient`; the client accepts a `URLSession` | Allows controlled network behavior in tests |
| Modular layered backend | NestJS controllers, services and persistence components | Separates request validation, business processing and storage |
| Strategy | Time fit, budget fit, expiration priority and context compatibility strategies in the backend | Makes scoring rules independently changeable |
| Adapter | `RouteProviderPort` with deterministic and external adapters | Separates route-provider configuration and response shapes from business rules |

The current Swift implementation does not introduce a formal ViewModel for every feature: SwiftUI views own loading/result/error state and call small repositories. Analytics uses a dedicated tracker rather than a repository struct. The shared Android design uses MVVM; its implementation requires evidence from the Kotlin repository.

The backend comparison combines four strategy scores and associates an explanation with the result. Route-provider mode matters: the deterministic adapter is a local estimate, and its use is not evidence of a successful external-service call.

### Architectural tactics

| Attribute | Implemented tactic | Practical limit |
|---|---|---|
| Security | Keychain token storage, bearer authentication and session refresh | Client behavior still needs live expiry and revocation testing |
| Privacy | Coordinates belong to contextual requests, not analytics event payloads | Backend storage policies require separate verification |
| Modifiability | Separate feature repositories, network core and backend strategies/adapters | Views still construct their repositories directly |
| Availability | Loading/error states, retries and route-status banners | Analytics delivery is best-effort |
| Context continuity | One observable in-memory context store | Context does not persist across process restarts |
| Interoperability | Versioned REST API, JSON and typed DTOs | Client and backend contracts must remain aligned |
| Testability | Injectable network dependencies | No automated test target is configured in this Xcode project |

## 6. List of Implemented Features

| Functionality | Implementation and visible behavior | Evidence |
|---|---|---|
| Authentication | Login and registration use the backend; tokens are stored in Keychain | [PR #25](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/25), [PR #26](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/26), [PR #27](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/27) |
| BQ2 | Home and Inventory load expiring ingredients with loading, empty and error states | [PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28) |
| BQ4 | Restaurant search uses shared context; details load from the backend | [PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29) |
| Smart comparison / BQ5 | Displays backend scores, ranking and explanations for meal alternatives | [PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30) |
| Analytics / BQ8 input | Sends impression and selection events | [PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) |
| Phone sensor | CoreLocation request with a usage-description entry in Info.plist | [PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34) |
| Context-aware flow | Home → Change edits time, budget, diet, delivery and location; manual Uniandes campus fallback | [PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34) |
| External-service integration boundary | The app displays backend route status and estimates | [PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29); a live external-provider run is not established by source inspection |

### Team responsibility and contribution evidence

The original sprint plan assigns BQ2 to Juan Pablo, BQ4 to Natalia, BQ5 to Daniel and BQ8 to Carlos. iOS networking, session, authentication and context changes are traceable through PRs #25–#27 and #34; inventory, restaurants, decision and analytics are traceable through PRs #28–#31. Home and comparison presentation originated in issues #8 and #9, with tab navigation in PR #14.

Merged pull requests establish integration history, not proof that every team member reviewed every feature. Individual authorship, review participation and Android implementation should be supported by the corresponding repository records.

## 7. Branches and Integration Status

The following feature branches are already published on GitHub, and their changes are merged into `develop`:

| Branch | Integration |
|---|---|
| `feature/inventory-#21` | [PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28) |
| `feature/restaurants-#22` | [PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29) |
| `feature/decision-#23` | [PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30) |
| `feature/analytics-#24` | [PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) |

`develop` also contains the context/location integration from [PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34). Use `develop` to review the combined Sprint 2 implementation while [PR #35](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/35) remains open. Older local demonstration work is not the basis of this page.

## 8. Execution and Validation

1. Check out `develop` and open `CampusMeal/CampusMeal.xcodeproj` in Xcode.
2. Select the `CampusMeal` scheme and an available iOS Simulator.
3. Start the shared backend and its database using the backend repository's configuration and seed instructions.
4. Confirm the API URL. The current `localhost` address is intended for local development; a physical phone needs an address it can reach and an appropriate transport configuration.
5. Register or log in, open Home, edit context and exercise Inventory, Restaurants and Decide.
6. Check loading, empty and failure states as well as successful responses.

The reviewed build used the installed Xcode and iPhoneSimulator 27.0 SDK. The compiler invocation resolved the application target to iOS 17.0; the project uses the recommended deployment-target setting at target level. Use the resolved target settings when selecting a device.

See [Review and validation](Review-and-validation) for the build result, reproducible checks and outstanding issues. Compilation does not establish successful login, database connectivity, GPS behavior or analytics ingestion.

## 9. Screenshots and Demonstration Evidence

No current-build screenshots or demonstration video were supplied with the reviewed wiki. The following evidence is still to be captured from the documented revision:

| Screen or flow | Evidence to capture |
|---|---|
| Login / registration | Successful authentication and an error state |
| Home / Inventory | Backend expiration data and empty state |
| Context | Device-location permission and manual-campus fallback |
| Restaurants | Filtered results, restaurant detail and unavailable-route state |
| Decide | Backend-ranked alternatives, explanation and chosen alternative |
| Analytics | Matching backend event records and authorized BQ8 report |

## 10. Remaining Work

Profile remains a placeholder; logout exists in the session layer but has no visible Profile control. Inventory currently exposes the expiring-items query rather than full create/edit/delete management. Analytics lacks durable offline delivery. Context changes update the shared state, but loaded results need a new request to match it. These limitations and the remaining runtime checks are detailed in [Review and validation](Review-and-validation).
