<!--
NOTE FOR THE TEAM (delete this note before publishing):
- All regular content (tables, code, names) is verified against the real repo.
- Daniel's blocks (BQ5, Strategy, Adapter, iOS Repository, recommendation flow) are already drafted — Daniel reviews/adjusts them before publishing; this is his individual responsibility.
- Blocks marked [WRITE HERE: ...] are still pending from Juan Pablo / Natalia / Carlos — per the course's AI policy, each person writes their own rationale.
- Changes vs. the current wiki: correct names in the BQ table, new "Implemented Features" section (mandatory, didn't exist), corrected API contract, Daniel's patterns added, Swift architecture added, Screenshots section restored with a table + video link.
-->

# Sprint 2

## 1. Implemented Business Questions

[WRITE HERE (team): 1-2 sentences explaining why the team prioritized these 4 questions over the other Sprint 1 candidates. Points to cover: reducing food waste, context-aware recommendations, comparing alternatives, and evaluating which explanation convinces users most — and how this connects the Type 2 questions (immediate answer to the user) with the analytics pipeline (BQ8, historical evaluation).]

| ID | Business Question | Type | Responsible Member | Brief Rationale |
|---|---|---|---|---|
| BQ2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Type 2 | **Juan Pablo Bedoya Cruz** | [WRITE HERE (Juan Pablo): why this question addresses the food-waste problem identified in Sprint 1. Mention that the backend filters active inventory items, calculates remaining days, and orders them by urgency — implemented in `iOS/Feature/Inventory/InventoryRepository.swift` on the Swift side.] |
| BQ4 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Type 2 | **Natalia Espitia** | [WRITE HERE (Natalia): why this is the sprint's "context-aware" functionality. Mention that it combines location, time, available lunch time, budget, dietary preferences, restaurant opening hours, and estimated walking time — implemented in `iOS/Feature/Restaurants/RestaurantsRepository.swift` on the Swift side.] |
| BQ5 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Type 2 | **Daniel Vargas** | This is CampusMeal's main smart feature. It integrates the user's inventory (soon-to-expire ingredients), the restaurant catalog, walking-time estimates from the route provider, and the cost of each alternative. The backend evaluates Cook/Walk/Order with four independent strategies (time, budget, expiration priority, context compatibility — Strategy pattern), averages the four scores, and returns the recommended alternative together with an explanation generated from the dominant strategy. Implemented in `src/recommendations/` (backend, NestJS) and consumed from `iOS/Feature/Decision/DecisionRepository.swift` + `ComparisonView.swift` (Swift). Verified end to end against real seeded data in PostgreSQL. |
| BQ8 | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Type 3 | **Carlos Poveda** | [WRITE HERE (Carlos): why this question provides evidence that the analytics pipeline supports product decisions. Mention that the system records impressions, the explanation associated with each recommendation, and the option the user selected, and that these events are aggregated to determine which explanation has the best selection rate — implemented in `iOS/Core/Analytics/AnalyticsTracker.swift` (Swift).] |

### 1.1 Business Question Traceability

| Business Question | Main Data Sources | Processing | Result |
|---|---|---|---|
| BQ2 | User inventory, expiration dates, quantities, and consumption status | Calculate remaining days, filter items expiring within three days, and sort by urgency | Prioritized expiration list in the mobile application |
| BQ4 | User context, restaurant catalog, menus, prices, opening hours, dietary categories, and routing information | Filter open restaurants, calculate estimated walking time, apply budget and dietary restrictions, and rank valid alternatives | Context-aware restaurant list |
| BQ5 | Inventory, preparation time, restaurant options, delivery estimates, costs, and expiration risk | Calculate normalized scores for cooking, walking, and ordering via four independent strategies (time, budget, expiration priority, context compatibility); rank the alternatives and generate explanations | Cook / Walk / Order comparison screen |
| BQ8 | Recommendation impressions, explanation types, selections, timestamps | Calculate the selection rate for each explanation type and compare the results | Recommendation-effectiveness chart |

### 1.2 Relationship With the Analytics Pipeline

The mobile applications and backend generate the data required to answer these Business Questions:

- Inventory changes are recorded when users add, update, consume, or remove food items.
- Contextual restaurant searches record the filters and context used in each request.
- Meal comparisons record the alternatives generated, their scores, and their explanations.
- User selections are recorded as analytics events (idempotent via `clientEventId`, so retries never double-count).
- The analytics processor aggregates the collected events and produces the results required by each question.

The Type 2 questions provide immediate personalized answers to the user, while BQ8 analyzes accumulated interaction events to support improvements to the recommendation experience.

### 1.3 Individual Responsibilities

Each responsible member must contribute to all the elements required to implement their assigned Business Question:

- Definition of the required data.
- Backend processing or aggregation logic.
- API endpoint or analytics query.
- Connection with the corresponding mobile view or dashboard.
- Automated tests.
- Documentation of the implemented solution.
- Repository evidence through issues, commits, pull requests, and code reviews.

---

## CampusMeal Analytics Pipeline

### Pipeline description

The Android and iOS applications collect user preferences, inventory information, context data, and recommendation interactions.

The NestJS REST API receives and validates the data. It also obtains restaurant and route information from an external walking-route provider through a dedicated adapter.

PostgreSQL stores operational records and analytics events in a centralized database.

The operational analytics process uses the stored data to answer:

- BQ2: Which inventory products are close to expiration?
- BQ4: Which restaurants are appropriate for the user's current context?
- BQ5: Which option is more convenient among cooking, walking to a restaurant, or ordering food?

The historical analytics process uses recommendation interaction events to answer:

- BQ8: Which recommendation explanations achieve the highest user selection rate?

The backend returns the calculated results through the REST API so that both mobile applications can display the same recommendations.

When users view or select a recommendation, the application sends a new analytics event to the backend (`POST /api/v1/analytics/events`, idempotent via `clientEventId`). This interaction completes the feedback loop used by BQ8.

## CampusMeal Analytics Pipeline

```mermaid
flowchart TD
    A["Mobile clients<br/>Android — Kotlin<br/>iOS — Swift"]
    B["External services<br/>Restaurants and routes"]
    C["NestJS REST API<br/>Data validation and ingestion"]
    D["PostgreSQL<br/>Operational data and analytics events"]

    A -->|"User data, context and interactions"| C
    B -->|"Restaurant and route data"| C
    C -->|"Validated records"| D

    D --> E["Operational analytics<br/>BQ2, BQ4 and BQ5"]
    D --> F["Historical analytics<br/>BQ8"]

    E --> G["Expiring-product alerts<br/>Context-aware restaurants<br/>Cook–walk–order comparison"]
    F --> H["Recommendation explanation<br/>selection metrics"]

    G --> I["API results"]
    H --> I

    I --> A
    A -->|"Recommendation viewed or selected"| C
```


---

## Complete Application Architecture Design

### 1. Architectural Overview

CampusMeal follows a client-server architecture supported by a single NestJS backend. The Android application developed in Kotlin and the iOS application developed in Swift consume the same versioned REST API (`/api/v1`).

The backend centralizes authentication, inventory management, contextual recommendations, smart decision logic, external-service integration, and analytics processing. PostgreSQL stores the operational and analytical data.

**Diagram 1 — System Architecture**

## Diagram 1 — System Architecture

```mermaid
flowchart TD
    subgraph CLIENTS["Mobile clients"]
        ANDROID["Android application — Kotlin"]
        IOS["iOS application — Swift"]
    end

    subgraph BACKEND["CampusMeal backend — NestJS"]
        API["REST API — /api/v1"]
        AUTH["Authentication module"]
        CORE["Users and inventory module"]
        RECOMMEND["Context and recommendation module"]
        ANALYTICS["Analytics module"]
    end

    DATABASE[("PostgreSQL database")]
    EXTERNAL["External restaurant and route services"]

    ANDROID -->|"HTTPS and JSON"| API
    IOS -->|"HTTPS and JSON"| API

    API --> AUTH
    API --> CORE
    API --> RECOMMEND
    API --> ANALYTICS

    AUTH --> DATABASE
    CORE --> DATABASE
    RECOMMEND --> DATABASE
    ANALYTICS --> DATABASE

    RECOMMEND -->|"Provider adapters"| EXTERNAL
```
**Diagram 1 justification**

[WRITE HERE (team): why a single modular NestJS backend for both platforms, and why PostgreSQL. Points to cover: one source of business rules and data, clients focus on presentation/interaction/local state, the backend does validation/authentication/scoring/analytics.]

#### Main component responsibilities

| Component | Main responsibilities |
|---|---|
| Android application | Kotlin user interface, context collection, authentication screens, recommendation presentation, local state and analytics-event generation |
| iOS application | Swift implementation of the same user journeys using the shared API contract: `Core/Network` (APIClient), `Core/Session` (Keychain-backed SessionManager with automatic 401 refresh/retry), `Core/Location` (CLLocationManager wrapper), and one `Feature/<X>/` module per screen (models + repository + SwiftUI view) |
| REST API | Common communication interface, request validation, API versioning and standardized responses |
| Authentication module | Registration, login, password protection, JWT generation and authorization |
| Users and inventory module | User profile, dietary preferences, budget, ingredients and expiration dates |
| Context and recommendation module | Context processing, restaurant discovery, route estimation and smart comparison |
| Analytics module | Interaction-event ingestion, BQ calculations and aggregated results |
| PostgreSQL | Centralized operational and analytical data storage |
| External services | Walking-route/time estimation via a Route Provider Port, isolating provider credentials and response shapes from business logic |

### 2. Architectural Design and Component Communication

The mobile clients communicate with the backend using HTTPS requests and JSON responses. Every protected operation includes a JWT access token.

For contextual recommendations, the mobile application sends the available context, such as location, available time, budget and current date. The backend combines this information with the user's preferences, inventory and external restaurant or route data.

**Diagram 2 — Contextual Recommendation Flow**

## Diagram 2 — Contextual Recommendation Flow

```mermaid
sequenceDiagram
    participant Mobile as Mobile client
    participant API as NestJS API
    participant BQ as Recommendation service
    participant DB as PostgreSQL
    participant External as External services

    Mobile->>API: Request recommendation with JWT and context
    API->>API: Validate token and request data
    API->>BQ: Send authenticated user and context
    BQ->>DB: Read profile, preferences and inventory
    DB-->>BQ: Return relevant user data
    BQ->>External: Request nearby places and route estimates
    External-->>BQ: Return restaurant and travel data
    BQ->>BQ: Filter, score and explain alternatives
    BQ->>DB: Store generated recommendation
    BQ-->>API: Return ranked alternatives
    API-->>Mobile: Return JSON result and explanation
    Mobile->>API: Report viewed or selected option
    API->>DB: Store analytics event
```

**Diagram 2 justification**

The backend owns the entire Cook/Walk/Order comparison so both platforms always render the same ranking. The recommendation service combines three inputs: the context supplied by the mobile client (location, available time, budget, dietary preferences), the user's stored inventory (for the Cook candidate's expiring ingredients), and restaurant/route data obtained through the Route Provider adapter (for the Walk and Order candidates). Doing this calculation once, server-side, avoids Android and iOS ever computing different scores from the same inputs, and the `recommendationId` returned to the client is the same identifier later attached to BQ8 analytics events — connecting what the user saw to what they picked, without either mobile app needing to know how the score was derived.

#### Main API communication contracts

| Module | Endpoint | Purpose |
|---|---|---|
| Authentication | `POST /api/v1/auth/register` | Create a user account |
| Authentication | `POST /api/v1/auth/login` | Authenticate the user and return tokens |
| Authentication | `POST /api/v1/auth/refresh` | Rotate the access/refresh token pair |
| Authentication | `POST /api/v1/auth/logout` | Revoke the current session |
| Authentication | `GET /api/v1/auth/me` | Retrieve the authenticated user |
| Inventory | `GET /api/v1/inventory` | Retrieve stored ingredients |
| Inventory | `POST /api/v1/inventory` | Add an ingredient and expiration date |
| Inventory | `PATCH /api/v1/inventory/:id` / `DELETE /api/v1/inventory/:id` | Update / deactivate an ingredient |
| BQ2 | `GET /api/v1/inventory/expiring?withinDays=3` | Find products close to expiration, backend-ordered by priority |
| BQ4 | `POST /api/v1/restaurants/search` | Obtain context-aware restaurants |
| Restaurants | `GET /api/v1/restaurants/:id` | Restaurant detail and menu |
| BQ5 | `POST /api/v1/meal-decisions/compare` | Compare cooking, walking and ordering |
| Analytics | `POST /api/v1/analytics/events` | Register recommendation interactions (idempotent via `clientEventId`) |
| BQ8 | `GET /api/v1/analytics/explanation-selection` | Obtain explanation-selection metrics (analyst role only) |

#### Standard API response

Successful responses return the resource's DTO directly at the JSON root — no `success`/`data` wrapper:

```json
{
  "items": []
}
```

#### Standard API error

```json
{
  "statusCode": 400,
  "code": "VALIDATION_ERROR",
  "message": "availableMinutes must be greater than zero",
  "timestamp": "2026-09-21T17:30:00.000Z",
  "path": "/api/v1/restaurants/search"
}
```

#### Communication rules

- All protected endpoints require a valid JWT (`Authorization: Bearer <accessToken>`).
- Request and response bodies use JSON; successful bodies have no wrapper, errors always use the shape above.
- Coordinates are sent only when a context-aware request requires them, and are never persisted alongside recommendation or analytics history.
- The API validates every DTO before invoking business logic.
- External-service credentials remain in the backend, injected via environment variables.
- Both clients use the same endpoint definitions and response models.
- Error `code` values are stable so each client can branch on them without depending on the HTTP status alone.
- Analytics events include a recommendation identifier, event type, platform and a client-generated idempotency id.

### 3. Architectural Patterns and Design Patterns

The mobile applications and backend use separate internal patterns suited to their responsibilities. The Android application uses MVVM and a Repository layer. The iOS application uses a lightweight Repository-per-feature pattern over a shared network/session core. The NestJS backend uses a modular layered architecture with Strategy and Adapter implementations.

**Diagram 3 — Internal Patterns and Responsibilities**

## Diagram 3 — Internal Patterns and Responsibilities

```mermaid
flowchart TD
    subgraph MOBILE["Mobile architecture — Juan Pablo"]
        UI["Compose or SwiftUI view"]
        VM["ViewModel — MVVM"]
        REPOSITORY["Repository pattern"]
        REMOTE["Remote data source"]
        UI --> VM
        VM --> REPOSITORY
        REPOSITORY --> REMOTE
    end

    subgraph SERVER["Backend architecture — Natalia"]
        CONTROLLER["Controller layer"]
        SERVICE["Application service layer"]
        STRATEGY["Recommendation strategy"]
        PORTS["Repository and provider ports"]
        CONTROLLER --> SERVICE
        SERVICE --> STRATEGY
        SERVICE --> PORTS
    end

    DBADAPTER["PostgreSQL adapter"]
    APIADAPTER["External-service adapter"]

    REMOTE -->|"REST request"| CONTROLLER
    PORTS --> DBADAPTER
    PORTS --> APIADAPTER
```
**Diagram 3 justification**

[WRITE HERE (team): why MVVM+Repository on Android, why Repository-per-feature on iOS (simpler, no formal ViewModel because SwiftUI + `@Observable` already manages state), why separate layers + Strategy + Adapter on the backend. Key point: improves modifiability and testability — a provider or persistence implementation can change without touching the central recommendation rules or the screens.]

### 4. Architectural Pattern Assignment

| Architectural pattern | Application in CampusMeal | Responsible member | Contribution of the other members |
|---|---|---|---|
| MVVM | Organizes Android screens into UI, ViewModel and observable UI state | Juan Pablo | Reviews API state mapping and integration behavior |
| Modular layered architecture | Organizes NestJS into controllers, application services, domain rules and infrastructure adapters | Natalia | Reviews contracts according to mobile requirements |
| Repository-per-feature (iOS) | Each Swift feature (Auth, Inventory, Restaurants, Decision, Analytics) exposes one repository struct wrapping `APIClient` calls | **Daniel** | Carlos reviews UI integration and state handling |
| Client-server | Connects Kotlin and Swift clients to one centralized backend | Shared | All members implement and validate their respective side of each API integration |
| REST architecture | Defines resource-based endpoints, HTTP methods, status codes and JSON contracts | Shared | All members validate the contract through integration tests |

#### Architectural-pattern contribution evidence

- Juan Pablo contributes to the MVVM implementation by creating ViewModels, screen states and data flows for authentication, inventory, context and recommendations.
- Natalia contributes to the modular layered architecture by creating NestJS modules, controllers, services and persistence boundaries.
- Daniel contributes the iOS Repository-per-feature pattern (`AuthRepository`, `InventoryRepository`, `RestaurantsRepository`, `DecisionRepository`), each wrapping `Core/Network/APIClient` and `Core/Session/SessionManager`, plus the shared `Core/Network` and `Core/Session` layers every other Swift feature builds on.
- All members contribute to client-server integration through API-contract definition, test requests and end-to-end feature validation.

### 5. Design Pattern Assignment

| Design pattern | Application | Responsible member | Expected implementation evidence |
|---|---|---|---|
| Repository | Provides a stable interface between ViewModels and remote or local data sources (Android); provides the same stable interface between SwiftUI views and `APIClient` (iOS) | Juan Pablo (Android) / **Daniel** (iOS) | Repository interfaces/structs, implementations and tests on each platform |
| Strategy | Encapsulates the four independent scoring rules used to compare cook, walk and order alternatives | **Daniel** | `RecommendationStrategy` interface + `TimeFitStrategy`, `BudgetFitStrategy`, `ExpirationPriorityStrategy`, `ContextCompatibilityStrategy` (`src/recommendations/strategies/`) |
| Adapter | Converts an external walking-route provider's response into internal domain models, isolating provider credentials/DTOs from business logic | **Daniel** | `RouteProviderPort` interface + `DeterministicRouteAdapter` (local dev, no network) and `ExternalRouteAdapter` (real provider), selected via `ROUTE_PROVIDER_MODE` (`src/routes/`) |
| Observer through StateFlow / `@Observable` | Automatically updates UI when state changes | Juan Pablo (Android, StateFlow) / **Daniel** (iOS, Swift `@Observable` on `SessionManager` and `ContextStore`) | StateFlow-based ViewModels (Android); `@Observable` classes read directly by SwiftUI views (iOS) |
| Dependency Injection | Provides repositories, services, strategies and adapters to their consumers | Shared | Hilt modules on Android, NestJS providers on the backend, default-parameter injection (`apiClient: APIClient = .shared`) on iOS |

#### Strategy pattern (real code, backend)

```typescript
interface RecommendationStrategy {
  readonly explanationType: ExplanationType;
  calculate(input: RecommendationCandidateInput): RecommendationScore;
}
```

Implementations: `TimeFitStrategy`, `BudgetFitStrategy`, `ExpirationPriorityStrategy`, `ContextCompatibilityStrategy`. The recommendation service averages the four scores for the overall ranking and reports whichever strategy scored highest as the `explanationType` — the same value BQ8 later groups by.

Strategy was chosen over a single monolithic score calculation because each rule (time fit, budget fit, expiration priority, context compatibility) is a distinct, independently testable piece of business logic with its own inputs and its own notion of "good". Isolating them behind one interface means a rule can be tuned or replaced — for example, changing how heavily expiring ingredients are weighted — without touching how candidates are built or how the final ranking and tie-breaking work. It also gives BQ8 a natural, already-computed label (`explanationType`) for grouping selection rates, instead of having to re-derive "why" a recommendation won after the fact.

#### Adapter pattern (real code, backend)

```typescript
interface RouteProviderPort {
  getWalkingTimes(origin: Coordinates, destinations: Coordinates[]): Promise<RouteMatrixResult>;
}
```

The Adapter isolates the external walking-route provider's request/response shape and credentials from the rest of the backend — `RestaurantsService` and the BQ5 recommendation service only ever depend on `RouteProviderPort`, never on a specific provider's DTOs. This made it possible to develop and test the whole app against `DeterministicRouteAdapter` (a haversine-distance calculation with no network call and no API key) while keeping `ExternalRouteAdapter` ready to swap in via a single environment variable (`ROUTE_PROVIDER_MODE`) once a real provider is configured — and a provider outage degrades to `UNAVAILABLE`/`PARTIAL` route data instead of breaking the restaurant or decision endpoints.

#### Repository pattern (real code, iOS)

```swift
struct DecisionRepository {
    private let apiClient: APIClient
    init(apiClient: APIClient = .shared) { self.apiClient = apiClient }

    func compare(_ request: CompareMealOptionsRequest) async throws -> CompareMealOptionsResponse {
        let endpoint = APIEndpoint(path: "meal-decisions/compare", method: .post, body: request)
        return try await apiClient.send(endpoint)
    }
}
```

Every Swift feature (Auth, Inventory, Restaurants, Decision) has its own small repository struct instead of one shared network client scattered across views. Each repository only knows its own endpoint(s) and request/response shapes; it delegates authentication, the base URL, and the 401 refresh/retry flow entirely to the shared `Core/Network/APIClient` and `Core/Session/SessionManager`. That separation is what let each feature (issues #20–#24 and #33) be built and tested independently against the real backend without any feature needing to know how another one talks to the network.

### 6. Architectural Tactics

| Quality attribute | Tactic | Application in CampusMeal | Responsible |
|---|---|---|---|
| Security | Authentication and authorization | JWT access tokens, protected endpoints and user ownership checks | Natalia: backend validation; Juan Pablo/Daniel: secure client session handling (Room-backed on Android, Keychain-backed `SessionManager` on iOS) |
| Security | Password protection | Password hashing (Argon2id) and exclusion of password hashes from API responses | Backend team |
| Privacy | Data minimization | Exact user coordinates are used only during the request and never stored in recommendation or analytics history | Shared |
| Modifiability | Separation of concerns | UI, business rules, persistence and external integrations use separate components on every platform | Shared |
| Modifiability | Stable interfaces | Repositories, strategies and adapters communicate through defined contracts | Shared |
| Interoperability | Versioned REST API | Kotlin and Swift use `/api/v1` and the same JSON schema | Shared |
| Availability | Timeout and controlled retry | External route-provider requests have a configurable timeout (`ROUTE_PROVIDER_TIMEOUT_MS`) and fail gracefully to `UNAVAILABLE`/`PARTIAL` instead of crashing | Daniel (backend) |
| Availability | Graceful degradation | The UI presents retry and unavailable-service states when data cannot be obtained; a denied location permission falls back to manual campus selection instead of blocking the app (iOS `Feature/Context`) | Juan Pablo (Android) / Daniel (iOS) |
| Performance | Database indexing | Indexes on user, expiration date, recommendation and event timestamp | Backend team |
| Performance | Local state preservation | ViewModels retain screen state during configuration changes (Android); `@Observable` stores retain state across navigation (iOS) | Juan Pablo / Daniel |
| Testability | Dependency injection | Mock repositories, strategies and provider adapters can replace production implementations; iOS repositories default-inject `APIClient.shared` so tests can substitute a fake | Shared |
| Observability | Structured events and logs | Requests, errors and recommendation interactions use identifiers and timestamps; analytics events are idempotent via `clientEventId` | Carlos: storage/aggregation; Daniel: iOS event generation (`AnalyticsTracker`) |

### 7. Cross-Feature Participation

| Required functionality | Juan Pablo contribution | Natalia contribution | Daniel contribution | Carlos contribution |
|---|---|---|---|---|
| Type 2 Business Question | Implements request states and BQ2 result visualization (Android) | Implements BQ4 queries, calculations and endpoint | Implements BQ5 backend + iOS `DecisionRepository` | Reviews iOS `ComparisonView` integration |
| Context-aware functionality | Collects location, time, budget and permission state (Android) | Validates context and applies it to restaurant filtering (backend) | Implements iOS `Feature/Context` (device location + manual campus fallback) | — |
| Smart feature | — | — | Implements the BQ5 recommendation strategies (backend) and wires it end to end | Implements the iOS `ComparisonView` presentation and "Choose" interaction |
| Authentication | Implements registration, login and authenticated navigation (Android) | Implements credentials, password hashing, JWT and authorization (backend) | Implements iOS `AuthRepository` + Keychain-backed `SessionManager` | Reviews iOS auth UI states |
| External services | Implements loading, error and unavailable-provider UI states (Android) | — | Implements the `RouteProviderPort` adapter (backend) | — |
| Backend-connected feature | Integrates recommendation repositories with the REST API (Android) | Implements recommendation endpoints and database persistence | Implements the iOS networking core (`Core/Network`, `Core/Session`) all features build on | — |
| Analytics | Generates viewed/selected interaction events (Android) *[WRITE HERE (Juan Pablo/Natalia): actual status — see note below]* | — | — | Implements `POST analytics/events` + `GET explanation-selection` (backend, BQ8) and the iOS `AnalyticsTracker` |

> ⚠️ [WRITE HERE / VERIFY WITH THE TEAM]: check whether Android's `AnalyticsTracker` is already connected to the real backend or is still `NoOpAnalyticsTracker`, and whether Android's Decision screen is already wired to `MealDecisionRepository` or still shows a placeholder. If either one is still unwired, say so explicitly here instead of reporting it as done — it's better to be honest in the wiki than to have a TA discover it while testing the app.

### 8. Main Architectural Decisions

| Decision | Rationale |
|---|---|
| One NestJS backend | Ensures consistent business rules for Android and iOS |
| Modular monolith | Reduces deployment complexity while preserving clear module boundaries |
| PostgreSQL | Supports users, inventory, recommendations and analytics relations in one persistent database |
| REST with JSON, no envelope | Direct interoperability with Retrofit (Kotlin) and `Codable`/`URLSession` (Swift) — no generic wrapper to unwrap on either client |
| MVVM on Android / Repository-per-feature on iOS | Each platform separates UI rendering from asynchronous operations using the idiom natural to its framework |
| Backend recommendation processing | Produces the same ranking and explanation on both platforms — clients never recalculate or reorder |
| External-service adapters | Limits provider-specific code to replaceable infrastructure components |
| Analytics events | Provides measurable evidence for recommendation usage and BQ8, idempotent via `clientEventId` |
| Versioned API | Allows future contract changes while protecting existing clients |

### 9. Resulting Architecture

The proposed architecture supports all minimum Sprint 2 functionalities using a shared backend:

- Authentication is handled through the NestJS authentication module, with Keychain/Room-backed session storage on each client.
- BQ2 identifies ingredients close to expiration.
- BQ4 generates context-aware restaurant recommendations.
- BQ5 provides the smart cook–walk–order comparison via a Strategy-pattern scoring engine.
- BQ8 processes recommendation-interaction events into explanation-selection rates.
- An external walking-route service is accessed through a backend Adapter, swappable without touching business logic.
- Android and iOS consume the same API contracts and receive consistent results.
- All four team members contribute to every required architectural/design pattern and functionality area.

---

## Screenshots

| View | Platform | Responsible |
|---|---|---|
| Login | iOS | Daniel |
| Home | iOS | Carlos / Daniel |
| Restaurants | iOS | Daniel |
| Decision (Cook/Walk/Order) | iOS | Daniel / Carlos |
| Context | iOS | Daniel |
| *(equivalent views)* | Android | Juan Pablo / Natalia |

---

## List of Implemented Features

*(New section — the deliverable requires it explicitly and it did not exist in the wiki. "Failure to submit this component will result in the deliverable not being graded".)*

### iOS (Swift)

| Required functionality | Implementation | Responsible | Evidence |
|---|---|---|---|
| Phone sensor | GPS via `CoreLocation` (`Core/Location/LocationProvider.swift`) | Daniel Vargas | Issue #33 |
| Type 2 Business Question | BQ5 Cook-Walk-Order | Daniel Vargas | Issue #23 |
| Context-aware | `Feature/Context/` — real device location or manual campus, time, budget, diet | Daniel Vargas | Issue #33 |
| Smart feature | Cook/Walk/Order comparison with the Strategy pattern | Daniel Vargas | Issues #6, #23 |
| Authentication | Real login/registration, JWT + Keychain | Daniel Vargas | Issue #20 |
| External service | External walking-route provider, result visible in the app | Daniel Vargas | Issue #4 |

### Android (Kotlin)

*[WRITE HERE (Juan Pablo/Natalia): equivalent table with real data — not filled in here because Android's code wasn't verified with the same level of detail as iOS/backend. Remember to honestly flag whether Decision or Analytics still lack a connected real UI.]*
