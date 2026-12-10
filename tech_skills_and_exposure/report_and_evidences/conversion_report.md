# Conversion Report: FastAPI → Spring Boot

**Service:** Student CRUD API (in-memory, v1.0.0)
**Source:** `student-crud-api` (Python 3 / FastAPI / Pydantic / pytest)
**Target:** `converted-student-crud-api` (Java 17 / Spring Boot 3.5.0 / Maven 3.10.2 / springdoc 2.8.6)
**Date:** 2026-12-10

## 1. Build & Test Result

| Item | Result |
|---|---|
| `mvn clean verify` | **BUILD SUCCESS** (16.9 s, all deps from Maven Central) |
| Compilation | 14 main + 1 test source file(s), `--release 17` |
| Parity tests (MockMvc, JUnit 5) | **17 run, 0 failures, 0 errors, 0 skipped** |
| Artifact | `target/student-crud-api-1.0.0.jar` (executable Spring Boot jar) |

Test mapping: the pytest suite's 12 test functions (17 executions incl. 6 parameterised
invalid-input cases) were converted 1:1 into `StudentParityTest` — 11 `@Test` methods
plus one `@ParameterizedTest` with the same 6 payloads. Storage is cleared before every
test, mirroring the autouse `clear_storage` fixture.

## 2. API Contract Coverage

| FastAPI element | Spring Boot equivalent | Status |
|---|---|---|
| `POST /students` → 201 | `@PostMapping @ResponseStatus(CREATED)` | ✅ covered |
| `POST /students` → 409 `{"detail": "Student with ID {id} already exists"}` | `StudentAlreadyExistsException` → `GlobalExceptionHandler` | ✅ covered |
| `GET /students` → 200 (list, `[]` when empty, insertion order) | `@GetMapping`, synchronized `LinkedHashMap` | ✅ covered |
| `GET /students/{student_id}` → 200 / 404 `{"detail": "Student not found"}` | `@GetMapping("/{student_id}")` + `StudentNotFoundException` | ✅ covered |
| `PUT /students/{student_id}` → 200 / 404 / 422 | `@PutMapping`, ID preserved from URL | ✅ covered |
| `DELETE /students/{student_id}` → 204 / 404 | `@DeleteMapping @ResponseStatus(NO_CONTENT)` | ✅ covered |
| Validation: `name` 1–100 chars | `@NotBlank @Size(min=1,max=100)` | ✅ covered |
| Validation: `age` 1–120 | `@Min(1) @Max(120)` | ✅ covered |
| Validation: `email` pattern `^[^@\s]+@[^@\s]+\.[^@\s]+$` | `@NotNull @Pattern(same regex)` | ✅ covered |
| Validation: `id` ≥ 1 | `@NotNull @Min(1)` | ✅ covered |
| 422 on invalid body (FastAPI-style body) | remapped from Spring's 400 in `GlobalExceptionHandler` | ✅ covered |
| In-memory dict, data lost on stop | `InMemoryStudentRepository` (`LinkedHashMap`) | ✅ covered |
| Swagger docs (FastAPI `/docs`) | springdoc: `/swagger-ui.html`, OpenAPI at `/v3/api-docs` | ⚠️ path differs (see §4) |
| OpenAPI title/description/version/operationIds/summaries | `OpenApiConfig` + `@Operation(operationId=...)` matching api-docs.json exactly | ✅ covered |
| Port 8080 | `server.port: ${SERVER_PORT:8080}` in `application.yml` | ✅ covered |

### Error-body parity

- `404` → `{"detail": "Student not found"}` — byte-identical to FastAPI.
- `409` → `{"detail": "Student with ID 1 already exists"}` — identical.
- `422` → `{"detail": [{"loc": ["body", "age"], "msg": "...", "type": "less_than_equal"}]}` —
  same shape as FastAPI's `HTTPValidationError`; pydantic error **type names** are
  reproduced (`string_too_short`, `string_too_long`, `greater_than_equal`,
  `less_than_equal`, `string_pattern_mismatch`, `int_parsing`, `int_type`, `string_type`,
  `missing`, `json_invalid`).
- Unknown routes / unsupported methods → `404 {"detail":"Not Found"}` / `405 {"detail":"Method Not Allowed"}`
  via `ApiErrorController` (servlet error dispatch), matching Starlette behaviour.
- Non-numeric path variables (`/students/abc`) → 422 `int_parsing` with `loc: ["path", "student_id"]`, matching FastAPI.

## 3. Source → Target Mapping (summary)

| Python element | Java class |
|---|---|
| `app/main.py` (app + routes) | `StudentCrudApplication` + `api/StudentController` |
| `app/models.py::StudentUpdate` | `dto/StudentUpdate` (record) |
| `app/models.py::Student` | `dto/Student` (record) |
| `app/storage.py` (dict + CRUD) | `repository/StudentRepository` + `InMemoryStudentRepository`, logic in `service/StudentServiceImpl` |
| `HTTPException(404/409)` | `exception/StudentNotFoundException`, `exception/StudentAlreadyExistsException`, `exception/GlobalExceptionHandler` |
| FastAPI `HTTPValidationError` | `dto/ValidationError` + 422 handlers (body, path param, JSON read) |
| `/docs` Swagger UI | `config/OpenApiConfig` (springdoc) |
| `tests/test_students.py` | `StudentParityTest` (MockMvc) |
| `requirements.txt` | `pom.xml` (web, validation, springdoc, test starters) |
| `README.md` | `README.md` (same endpoint table & cURL examples, unchanged) |

## 4. Gaps, Differences & Manual Follow-ups

1. **Docs URL differs (cosmetic, optional).** FastAPI serves Swagger UI at `/docs` and
   OpenAPI JSON at `/openapi.json`; this project uses springdoc defaults
   `/swagger-ui.html` and `/v3/api-docs`. If exact URL parity is desired, set in
   `application.yml`: `springdoc.api-docs.path: /openapi.json` and
   `springdoc.swagger-ui.path: /docs` (2-line change + rebuild).
2. **422 `msg` text is paraphrased, not byte-identical** to pydantic's messages
   (e.g. `Input should be less than or equal to 120`). The `loc` and `type` fields
   follow pydantic conventions; clients must not assert exact message strings.
3. **422 `ctx` field omitted; `input` included only when known.** Both are optional in
   the api-docs.json schema (`required: [loc, msg, type]`), so schema compatibility is preserved.
4. **Build environment notes.**
   - No system Maven was installed → Maven **3.10.2** was downloaded to
     `..\student-crud-api\.tools\apache-maven-3.10.2` (sibling folder; safe to delete after building, or keep for repeat builds).
   - The machine's JDK is **Java 25 (Temurin)**; the project compiles with `--release 17` as required. A JDK 17/21 can be installed if a matching runtime is preferred.
5. **Generated OpenAPI JSON** is served at runtime at `/v3/api-docs`; the canonical
   contract remains the checked-in `api-docs.json` of the source project. Minor cosmetic
   differences (springdoc response defaults) are expected.
6. **No auth, no DB, no external integrations** in the source — none were invented.

## 5. Generated Project Layout

```
converted-student-crud-api/
├── pom.xml
├── .gitignore
├── README.md
├── CONVERSION_REPORT.md
├── src/main/java/com/example/studentcrud/
│   ├── StudentCrudApplication.java
│   ├── api/StudentController.java
│   ├── config/OpenApiConfig.java
│   ├── dto/{Student,StudentUpdate,ValidationError}.java
│   ├── exception/{GlobalExceptionHandler,ApiErrorController,StudentNotFoundException,StudentAlreadyExistsException}.java
│   ├── repository/{StudentRepository,InMemoryStudentRepository}.java
│   └── service/{StudentService,StudentServiceImpl}.java
├── src/main/resources/application.yml
└── src/test/java/com/example/studentcrud/StudentParityTest.java
```

## 6. How to Run

```bash
# build + test (using the local Maven copy)
..\.tools\apache-maven-3.10.2\bin\mvn.cmd -f converted-student-crud-api\pom.xml clean verify

# run the API (http://127.0.0.1:8080)
..\.tools\apache-maven-3.10.2\bin\mvn.cmd -f converted-student-crud-api\pom.xml spring-boot:run
# or, after packaging:
java -jar converted-student-crud-api\target\student-crud-api-1.0.0.jar
```

All cURL examples from the original README work unchanged (same paths, port, and JSON field names).
