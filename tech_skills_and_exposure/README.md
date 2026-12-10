# fastapi-to-springboot-converter-agent

Converts a Python FastAPI microservice into a functionally equivalent Java 17, Spring Boot 3, Maven microservice. The API contract, business rules and data model are preserved.

## Inputs

| Input | Purpose |
|---|---|
| Source FastAPI project | Source code to convert. It is never modified. |
| `README.md` | Describes the source service. Read first. |
| `api-docs.json` | OpenAPI contract. Read first and treated as the source of truth. |
| Output location (absolute path) | Local folder where the target service is generated. The Agent asks for it. |
| Tech stack versions and server port | The Agent asks for them. Defaults apply if none are given. |

**Defaults:** Java 17, Spring Boot 3.5, Maven 3.10, server port 8080.

## How the Agent Works

| Step | What the Agent does | Why |
|---|---|---|
| 1. Read documentation | Reads `README.md` and `api-docs.json` before anything else. | Understands the service purpose and API contract up front. |
| 2. Analyse source | Analyses routes, Pydantic models, dependencies, DB models, auth and integrations. | Identifies everything that must be carried over. |
| 3. Ask for output location | Asks for the absolute local path where files and folders are generated. | Writes output to the right place and leaves the source untouched. |
| 4. Ask for versions and port | Asks for the Java, Spring Boot and Maven versions and the server port. Uses the defaults if none are given. | Makes the target stack match the user's environment. |
| 5. Create mapping matrix | Builds a table that maps each Python element to its Java class. | Gives traceability from source to target. |
| 6. Design target structure | Produces the low-level design (layers and packages) and gets it reviewed. | Confirms the structure before any code is written. |
| 7. Generate code layer by layer | Generates DTOs, entities, repositories, services, controllers, exception handling, security, configuration and API documentation, in that order. | Keeps the output consistent and easy to review. |
| 8. Generate tests | Creates JUnit and MockMvc tests, plus parity tests derived from the existing pytest cases. | Verifies the Java service behaves like the original. |
| 9. Build and fix | Builds with Maven and fixes compile and test errors. Repeats up to 3 times. | Delivers a service that compiles and passes its tests. |
| 10. Conversion report | Produces a report listing coverage, gaps and manual follow-ups. | Shows what was converted and what still needs attention. |

## Rules the Agent Follows

**Fidelity**
- Treats the source code and `api-docs.json` as the source of truth. It never invents endpoints or fields.
- Keeps paths, HTTP methods, status codes and JSON field names identical.
- Adds unclear behaviour to an **Open Questions** section instead of guessing.

**Code standards**
- Follows Java and Spring Boot standards: constructor injection, no field injection, and records for DTOs.
- Does not hardcode secrets. Configuration is externalised to `application.yml` or environment variables.

**Safety and process**
- Does not modify the source files or folders.
- Works on one module at a time.
- Stops and reports if the build still fails after 3 fix attempts.

## Outputs

- A Java 17, Spring Boot 3 Maven project generated in the chosen location.
- A mapping matrix (Python element to Java class).
- The target low-level design (layers and packages).
- JUnit, MockMvc and parity tests.
- A conversion report covering coverage, gaps, manual follow-ups and open questions.
