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

The following challenges reflect the concerns suggested by the architecture and migration scope. They are not presented as measured defects of the previous system.

- **Limited clarity around existing behavior:** Understanding the full journey required tracing UI actions, service calls, business rules and downstream dependencies.
- **Complex integrations:** A single customer journey could involve several applications, APIs and legacy backend systems. For example, *One of the major challenges was maintaining API response times within the defined SLA. A single update request involved multiple downstream service calls, and any slow dependency could affect the overall response time.* To address this, we optimized the request flow through the following improvements:
  - **Synchronous critical path:** read current state, risk scoring, then the write. These run in sequence because each depends on the previous result.
  - **Asynchronous side effects:** audit, notifications, customer notes and indicator clean-up are published as a post-process activity and run on a bounded thread pool, so the client gets its response as soon as the write completes.
  - **Fail-fast timeouts:** the HTTP client has 2s connect and response timeouts, so a slow dependency can't hold a request thread.
  - **Selective retry:** exponential backoff for transport failures only; business errors are not retried.
  - **Optimistic concurrency:** the `Last-Modified` value from the read is passed to the write, avoiding locks.
  - **Fault isolation:** side-effect failures are caught and logged without affecting the response.
  - **Traceability:** correlation ID and trace context are propagated to the worker threads.
- **Tightly connected changes:** Updates in one area could require coordination with other components and teams.
- **Release coordination:** Deployments and infrastructure changes needed careful planning because multiple systems participated in the same business process.
- **Production troubleshooting:** Failures could happen at different layers, making it important to trace requests from the colleague application to backend services.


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
| Argument resolver | `HeaderArgumentResolver` | Builds a `Headers` object for the controller |
| Controller | `BusinessController` | Exposes GET and POST on `/customer` |
| Validation | `validation.*` | Checks request fields against reference JSON |
| Service | `BusinessService` | Orchestrates downstream calls and applies business rules |
| Mapping | `RequestBuilder`, | Converts between the API model and downstream models |
| Downstream clients | `DownstreamApiClient` | One client per downstream resource |
| HTTP | `WebClientConfig`, `WebClientUtil` | Shared HTTP client, timeout, error mapping |
| Errors | `GlobalExceptionHandler` | Maps exceptions to the standard error response |


## 6. Key Engineering Decisions

| Decision | Reason | How implemented |
|---|---|---|
| API layering | Keeps UI-specific orchestration apart from core business logic | Separate experience APIs from business services |
| Keep only outcome-deciding calls on the request thread | Response time should not grow with audit, notes and notification calls | Work submitted to a fixed `ExecutorService` pool |
| Non-blocking HTTP client with fail-fast timeouts and selective retry | A slow dependency must not hold threads, and business errors should not be retried | Spring `WebClient` on Reactor Netty, 2s connect and response timeouts, Reactor `Retry.backoff` for transport errors only |
| End-to-end traceability across threads | Async and parallel work must stay linked to the original request | Micrometer context propagation (`ContextSnapshotFactory`), Reactor automatic context propagation, MDC correlation ID |
| Config-driven header validation and one error contract | Consistent request checks and error responses on every endpoint | Spring `HandlerInterceptor` with property-driven required and regex rules, `@RestControllerAdvice` returning a uniform `ErrorResponse`, Jakarta Bean Validation on bodies |
| Enforced quality gates | Catch regressions before deployment | JaCoCo 80% instruction-coverage check, SonarQube, JUnit 5 with Mockito and MockWebServer, Cucumber BDD module |


## 7. Design Decisions

The design emphasized simplicity, separation of responsibilities and safe integration with existing banking systems.

| Pattern | Reason | Decision | How implemented |
|---|---|---|---|
| **Gateway** (with a Facade over the HTTP client) | Each downstream system has its own URLs, headers, credentials and error formats; business logic should not know about them | One gateway class per downstream system, all sharing a single HTTP helper | Spring `@Component` gateways (`CustomerGateway`, `IndicatorGateway`, `AuditGateway` and others); `WebClientUtil` wraps Spring `WebClient` on Reactor Netty with common retry, timeout and error decoding |
| **Interceptor / Chain of Responsibility** | Header validation, correlation ID and downstream logging apply to every request and should not be repeated in controllers | Handle cross-cutting concerns in a chain before and around the business code | Servlet `Filter` (`MDCFilter`) for the correlation ID in MDC, Spring MVC `HandlerInterceptor` for property-driven header validation, `WebClient` `ExchangeFilterFunction` for request and response logging |
| **Proxy (Aspect-Oriented Programming)** | We needed execution time per layer to find latency hotspots, without adding timing code to every method | Measure timing as a cross-cutting concern outside the business code | `TimingAspect` using Spring AOP (`spring-boot-starter-aop`) with AspectJ `@Aspect` and `@Around` pointcuts on the controller, service and HTTP client packages. It wraps `ProceedingJoinPoint.proceed()` and logs elapsed milliseconds through Flogger |
| **API Composition (Aggregator)** | The data sits in several systems and the caller should not have to call and join them itself | One endpoint collects and merges the results | Service layer calls core banking and customer master in parallel with `ExecutorService` and `Future` and returns one merged response |
| **Orchestration** | An address change is a multi-step flow with strict ordering: read, risk check, write, follow-ups | This service is the single coordinator of the flow | Spring `@Service` classes sequence the gateway calls; a failed risk decision stops the flow with 403 before any write |
| **Saga (orchestration-based)** | The flow writes to more than one system with no distributed transaction, so a mid-flow failure could leave data inconsistent | The orchestrator runs a compensating action for each completed step when a later step fails | Service layer keeps the previous address from the initial read and re-applies it through the same gateway if a later write fails; each step and compensation is audited |


## 8. Business Impact

The modernization was intended to provide several practical benefits:

- **Better maintainability:** Smaller, clearly defined services are easier to understand and update.
- **Safer change delivery:** Teams can plan and validate changes around individual business journeys.
- **More reliable operations:** Better dependency handling, monitoring, and incident investigation support application stability.
- **Improved traceability:** Security and audit integrations help the bank track important customer changes.
- **A foundation for future development:** A modular architecture makes it easier to extend existing journeys or introduce new capabilities.

**Important:** These are qualitative outcomes and expected benefits. No verified metrics, such as performance improvement percentages, deployment frequency, incident reduction, or cost savings, were supplied.


## 9. My Role & Contribution

I worked as a **key contributor to the end-to-end modernization of the bank's internal colleague platform**, covering both development and delivery activities.

My responsibilities included:

- **Reverse engineering:** Studied the existing application and traced business workflows, APIs and backend integrations to understand how the system worked.
- **Technical documentation:** Prepared and reviewed workflow documentation, service interaction details and technical design inputs for the migration.
- **Sprint planning:** Helped break the modernization work into manageable tasks, identify dependencies and plan implementation across sprints.
- **Technical discussions and architecture reviews:** Participated in design discussions, reviewed service boundaries, raised integration concerns and helped align the solution with project requirements.
- **Microservice design and development:** Contributed to designing and implementing Java-based APIs and microservices for the migrated journeys.
---
  | Area | What I did | Tech stack |
  |---|---|---|
  | **API design** | Designed and built the REST endpoints for address get and update | Java 17, Spring Boot 3.5, Spring Web MVC, OpenAPI 3 with springdoc |
  | **REST integrations** | Built a gateway per downstream system and a shared HTTP helper with typed error decoding, timeouts and retry with backoff | Spring `WebClient`, Reactor Netty, Project Reactor `Retry` |
  | **Performance** | Ran the two systems of record in parallel and moved audit, notes and notifications off the request thread | `ExecutorService`, `Future` |
  | **Data mapping** | Wrote the mappers between API, downstream REST and SOAP models | Lombok, Jackson |
  | **Validation and error handling** | Added body validation, a custom validator, config-driven header validation and one error response format | Jakarta Bean Validation, Spring `HandlerInterceptor`, `@RestControllerAdvice` |
  | **Testing and quality** | Wrote unit and integration tests with stubbed downstreams, BDD scenarios and load tests; kept the build above the coverage gate | JUnit 5, Mockito, MockWebServer, Cucumber, JaCoCo (80%), SonarQube |
  | **Configuration and deployment** | Set up per-environment config and secrets, container images and deployment values and ran the pipelines | Spring profiles, Vault, Docker, Helm, Kubernetes on GCP, Istio, Harness |
---
- **Cross-team coordination:** Worked with infrastructure, platform and dependent application teams to resolve environment, access, connectivity and integration requirements.
- **Release support:** Supported deployment and release activities, including coordination and verification across services.
- **Production troubleshooting:** After releases, investigated issues, performed RCA and contributed fixes and improvements to application stability.
