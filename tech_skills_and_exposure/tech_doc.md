# Colleague Platform Modernization


## 1. Project Overview

The project focused on modernizing a bank's internal colleague platform used by customer service teams to support everyday customer requests. The existing solution involved several connected applications and backend systems. The modernization work moved key journeys toward a more modular, API-based microservices architecture.

The main goal was to make the platform following microservices architecture, easier to maintain, improve the reliability of customer-facing operations and allow teams to develop and release services with less dependency on the wider application.


## 2. Business Context

When a customer contacts the bank, a service colleague may need to update personal details, review identity information, or change communication preferences. These requests involve more than updating a screen. The bank must verify that the colleague is authorized, process the request in the right backend system and keep a suitable record of important changes.

The platform supported journeys such as:

- Updating a customer's address(es) details.
- Handling identity verification and supporting documents.
- Managing customer communication and marketing preferences.
- Recording important business actions for audit and traceability.
- Checking related customer indicators and access permissions.

The business needed these journeys to remain available and dependable while the technology was being modernized.


## 3. System Overview

At a high level, the system followed a layered architecture:

1. **Colleague application:** The internal user interface where a bank employee starts and completes a customer request.
2. **Authentication and access:** Single sign-on, session/context tokens, and access validation to make sure requests come from an authorized colleague.
3. **Experience APIs:** APIs designed around user journeys. They accept requests from the UI and coordinate the required backend operations.
4. **Business microservices:** Services responsible for business functions such as profile updates, identity information, preferences, and customer indicators.
5. **API gateway and integration layer:** A controlled route between the microservices and existing banking systems.
6. **Core and supporting systems:** Existing customer data systems, document-related services, audit services, and other banking integrations.

**Simplified request path:**

```mermaid
flowchart LR
  A["Colleague web app"] --> B["Authentication/API Gateway"]
  B --> C["Experience APIs"]
  C --> D["Business Microservices"]
  D --> E["API gateway"]
  E --> F["Banking Backend"]
  G["Vault"] -.-> D
```

Supporting audit, document, entitlement and indicator integrations were involved where required by the journey. The diagram shows these as separate dependencies; the exact order of calls depends on the operation.


## 4. Existing Challenges

The following challenges reflect common modernization concerns suggested by the architecture and migration scope. They are not presented as measured defects of the previous system.

- **Complex integrations:** A single customer journey could involve several applications, APIs and legacy backend systems.
- **Limited clarity around existing behavior:** Understanding the full journey required tracing UI actions, service calls, business rules and downstream dependencies.
- **Tightly connected changes:** Updates in one area could require coordination with other components and teams.
- **Release coordination:** Deployments and infrastructure changes needed careful planning because multiple systems participated in the same business process.
- **Production troubleshooting:** Failures could happen at different layers, making it important to trace requests from the colleague application to backend services.
- **Security and audit requirements:** The platform had to preserve authentication, authorization and traceability during modernization.


## 5. Architecture Approach

We approached the modernization by breaking the platform into smaller services aligned with business responsibilities rather than simply splitting code into multiple deployments.

- **Separate UI, orchestration, and business logic:** Keep colleague screens, journey-specific APIs and reusable business capabilities in distinct layers.
- **Design services around business functions:** Use clear service boundaries for customer details, identity-related operations, preferences and supporting indicators.
- **Reuse existing backend systems:** Connect new services to established banking systems through managed APIs instead of replacing every downstream dependency at once.
- **Keep security central:** Continue using enterprise authentication, token validation and access checks across the request flow.
- **Handle cross-service dependencies explicitly:** Identify where audit, customer indicators and supporting documents are required.
- **Modernize incrementally:** Migrate and validate journeys in manageable releases to reduce disruption to active operations.

This is a sample description of the architectural direction, not a claim that every component was replaced or deployed independently.

```mermaid
flowchart LR
  CUST[Customer] --> TEL[Contact Channel]
  TEL --> AGENT[Service Agent]
  AGENT --> DESK[Agent Desktop Application]

  DESK --> SSO[Enterprise SSO]
  SSO --> IDP[Identity Provider]
  DESK --> TOK[Token Service]
  TOK --> TVAL[Token Validation Service]

  DESK --> GW[Internal API Gateway]
  TVAL --> GW

  subgraph EXP[Experience API Layer]
    E1[Profile Experience API]
    E2[Account Experience API]
    E3[Preference Experience API]
  end

  subgraph BUS[Business API Layer]
    B1[Profile Business API]
    B2[Account Business API]
    B3[Preference Business API]
    B4[Indicator Business API]
  end

  GW --> E1
  GW --> E2
  GW --> E3

  E1 --> B1
  E2 --> B2
  E3 --> B3
  E1 --> B4
  E2 --> B4

  B1 --> S1[Core System A]
  B2 --> S2[Core System B]
  B3 --> S3[Customer Data Platform]
  B1 --> S4[Document Repository]
  B2 --> S5[Entitlements Service]
  B4 --> S6[Indicator Store A]
  B4 --> S7[Indicator Store B]

  B1 --> AUD[Audit Service]
  B2 --> AUD
  B3 --> AUD

  %% Color classes
  classDef actor fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1,stroke-width:1px;
  classDef channel fill:#F3E5F5,stroke:#8E24AA,color:#4A148C,stroke-width:1px;
  classDef security fill:#FFF3E0,stroke:#FB8C00,color:#E65100,stroke-width:1px;
  classDef gateway fill:#E8F5E9,stroke:#43A047,color:#1B5E20,stroke-width:1px;
  classDef exp fill:#E1F5FE,stroke:#039BE5,color:#01579B,stroke-width:1px;
  classDef bus fill:#EDE7F6,stroke:#5E35B1,color:#311B92,stroke-width:1px;
  classDef systems fill:#FBE9E7,stroke:#F4511E,color:#BF360C,stroke-width:1px;
  classDef audit fill:#FFEBEE,stroke:#E53935,color:#B71C1C,stroke-width:1px;

  class CUST,AGENT actor;
  class TEL,DESK channel;
  class SSO,IDP,TOK,TVAL security;
  class GW gateway;
  class E1,E2,E3 exp;
  class B1,B2,B3,B4 bus;
  class S1,S2,S3,S4,S5,S6,S7 systems;
  class AUD audit;
```


### Logical architecture

The application module is `business-svc-api`. Shared properties and logging configuration live in `common-config`.

```mermaid
flowchart TB
  IN["Inbound request"] --> F["MDCFilter"]
  F --> I["HeaderInterceptor"]
  I --> R["HeaderArgumentResolver"]
  R --> C["Controller"]
  C --> V["Bean Validation and reference data"]
  C --> S["BusinessService"]
  S --> W["WebClientUtil"]
  W --> OUT["Downstream systems"]
  C -.-> E["GlobalExceptionHandler"]

  %% Color classes
  classDef ingress fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1,stroke-width:1px;
  classDef middleware fill:#F3E5F5,stroke:#8E24AA,color:#4A148C,stroke-width:1px;
  classDef app fill:#E8F5E9,stroke:#43A047,color:#1B5E20,stroke-width:1px;
  classDef validation fill:#FFF3E0,stroke:#FB8C00,color:#E65100,stroke-width:1px;
  classDef integration fill:#E0F7FA,stroke:#00ACC1,color:#006064,stroke-width:1px;
  classDef external fill:#FBE9E7,stroke:#F4511E,color:#BF360C,stroke-width:1px;
  classDef error fill:#FFEBEE,stroke:#E53935,color:#B71C1C,stroke-width:1px;

  %% Apply classes
  class IN ingress;
  class F,I,R middleware;
  class C,S app;
  class V validation;
  class W integration;
  class OUT external;
  class E error;
```

| Layer | Main classes | Responsibility |
|---|---|---|
| Filter | `MDCFilter` | Copies configured request headers into the logging context, with optional masking |
| Interceptor | `HeaderInterceptor`, `HeaderValidationUtil` | Validates required headers and their formats using `header.properties` |
| Argument resolver | `KycHeaderArgumentResolver` | Builds a `KycHeaders` object for the controller |
| Controller | `KnowYourCustomerBusinessController` | Exposes GET and POST on `/know-your-customer` |
| Validation | `validation.*`, `JsonCacheUtil`, `TinValidationUtil` | Checks request fields against reference JSON and per-country tax ID rules |
| Service | `KnowYourCustomerBusinessService` | Orchestrates downstream calls and applies business rules |
| Mapping | `RequestBuilder`, `ResidencyDetailsUtil`, `PersonalDetailsUtil`, `TaxResidencyUtil` | Converts between the API model and OCIS models |
| Downstream clients | `PartyDetailsApiClient`, `EmploymentDetailsApiClient`, `ResidencyDetailsApiClient`, `ContactNotesDetailsApiClient` | One client per downstream resource |
| HTTP | `WebClientConfig`, `WebClientUtil`, `DownStreamErrorHandlerUtil` | Shared HTTP client, timeout, optional proxy, error mapping |
| Errors | `GlobalExceptionHandler` | Maps exceptions to the standard error response |


## 6. Delivery Flow

The work followed a practical, iterative delivery process:

**Step 1: Understand the existing system**  
Review the current application, trace end-to-end business journeys, inspect existing APIs and identify dependencies and business rules.

**Step 2: Prepare technical documentation**  
Document current behavior, service interactions, integration points, request flows and areas that need clarification.

**Step 3: Plan the migration**  
Break the work into manageable stories and sprints. Discuss dependencies, technical risks, priorities and acceptance criteria with the relevant teams.

**Step 4: Review the architecture**  
Agree on service boundaries, API responsibilities, authentication flow, downstream integration approach, and expected failure behavior.

**Step 5: Design and implement services**  
Develop Java-based microservices and APIs for the selected business journeys, while keeping the existing banking integrations working as required.

**Step 6: Integrate and validate**  
Test service-to-service interactions, authorization, business outcomes, audit-related flows and failure scenarios. Coordinate environment and infrastructure readiness with other teams.

**Step 7: Release and monitor**  
Support releases, monitor production behavior, investigate incidents, perform root cause analysis (RCA) and make stability improvements based on findings.


## 7. Key Engineering Decisions

| Area | Engineering direction | Why it mattered |
|---|---|---|
| Service boundaries | Organize APIs and services around business capabilities | Clear ownership and easier maintenance |
| API layering | Separate experience APIs from business services | Keeps UI-specific orchestration apart from core business logic |
| Legacy integration | Use gateway/integration layers to access existing systems | Limits direct coupling to backend implementations |
| Authentication | Validate identity, context, and permissions before sensitive operations | Protects customer information and business actions |
| Audit | Treat audit as an explicit part of important customer changes | Supports traceability and compliance needs |
| Supporting services | Keep indicator and document-related responsibilities identifiable | Makes dependencies easier to understand and manage |
| Delivery | Release in smaller, testable increments | Reduces the risk of broad changes |
| Operations | Monitor production and use RCA findings to improve services | Helps maintain application stability |

These are architectural principles reflected in the diagram and migration work. Exact framework versions, database choices, messaging technology and cloud deployment details are intentionally omitted because they are not established by the provided material.


## 8. Design Decisions

The design emphasized simplicity, separation of responsibilities and safe integration with existing banking systems.

**Journey-focused APIs:** Each user journey has an API layer that understands the request from the colleague application and coordinates the required work.

**Business-focused services:** Core business rules belong in business services rather than being spread across screens or gateway configuration.

**Controlled downstream access:** Services communicate with existing banking applications through managed integration routes, helping isolate differences in backend protocols and interfaces.

**Security throughout the flow:** The platform checks colleague identity and request context. Sensitive operations should also enforce the required business permissions.

**Failure-aware design:** Because a journey can touch multiple systems, timeouts, partial failures, duplicate requests, and audit failures need defined handling. The architecture diagram does not specify all recovery mechanisms, so these remain design areas to validate rather than completed implementation claims.

**Operational visibility:** Requests should be traceable across the UI, APIs, services, and backend integrations so that production issues can be investigated efficiently.


## 9. Business Impact

The modernization was intended to provide several practical benefits:

- **Better maintainability:** Smaller, clearly defined services are easier to understand and update.
- **Safer change delivery:** Teams can plan and validate changes around individual business journeys.
- **More reliable operations:** Better dependency handling, monitoring, and incident investigation support application stability.
- **Improved traceability:** Security and audit integrations help the bank track important customer changes.
- **A foundation for future development:** A modular architecture makes it easier to extend existing journeys or introduce new capabilities.

**Important:** These are qualitative outcomes and expected benefits. No verified metrics, such as performance improvement percentages, deployment frequency, incident reduction, or cost savings, were supplied.


## 10. My Role & Contribution

I worked as a **key contributor to the end-to-end modernization of the bank's internal colleague platform**, covering both development and delivery activities.

My responsibilities included:

- **Reverse engineering:** Studied the existing application and traced business workflows, APIs and backend integrations to understand how the system worked.
- **Technical documentation:** Prepared and reviewed workflow documentation, service interaction details and technical design inputs for the migration.
- **Sprint planning:** Helped break the modernization work into manageable tasks, identify dependencies and plan implementation across sprints.
- **Technical discussions and architecture reviews:** Participated in design discussions, reviewed service boundaries, raised integration concerns and helped align the solution with project requirements.
- **Microservice design and development:** Contributed to designing and implementing Java-based APIs and microservices for the migrated journeys.
- **Cross-team coordination:** Worked with infrastructure, platform and dependent application teams to resolve environment, access, connectivity and integration requirements.
- **Release support:** Supported deployment and release activities, including coordination and verification across services.
- **Production troubleshooting:** After releases, investigated issues, performed RCA and contributed fixes and improvements to application stability.
