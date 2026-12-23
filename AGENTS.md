# Conflux - Agent Instructions

## Purpose

This document defines repository-specific guidance for AI coding agents and automated tooling working within the Conflux codebase. Conflux is an organisational knowledge platform that models ownership, responsibilities, and dependencies across digital organisations.

Agents should prioritise:

1. Correctness
2. Consistency with existing patterns
3. Minimal, targeted changes
4. Backwards compatibility
5. Test coverage
6. Maintainability

When uncertain, prefer conservative implementations that preserve existing architecture and behaviour.

## Source of Truth and Precedence

When repository artifacts disagree, prefer the following order of precedence:

1. Existing runtime behaviour and tests
2. Database models (`app/models.py`) and migrations (`migrations/versions/`)
3. OpenAPI schema (`openapi.json`)
4. `README.md` and supporting documentation
5. `AGENTS.md`

If introducing intentional behavioural changes, update tests, API documentation, and the README. Do not leave behaviour, tests, and API documentation inconsistent.

## Before Completing Work

Use uv 0.14.0 and Python 3.15, as pinned by `pyproject.toml` and `.python-version`. Do not install project dependencies with pip or use pip-tools. Sync the locked development environment and run Python commands through `uv run --locked`:

```shell
uv sync --locked --dev
```

For Python changes, run the same dependency audit, lint, formatting, type-check, and test commands as the Python Actions workflow. Ruff replaces separate isort, Black, and Flake8 runs; its configured rules include flake8-bugbear, pep8-naming, and Bandit checks.

1. **Dependency audit:** `uv audit --locked`
2. **Lint:** `uv run --locked ruff check .`
3. **Formatting check:** `uv run --locked ruff format --check .`
4. **Type check:** `uv run --locked mypy .`
5. **Run tests:** `uv run --locked pytest --cov=app --cov-report=term-missing --cov-branch`

If changes need formatting or safe automatic lint fixes, run `uv run --locked ruff check --fix .` and `uv run --locked ruff format .` before the checks above. Change dependency declarations in `pyproject.toml`, regenerate `uv.lock` with `uv lock`, and commit both files; never edit the lock file manually.

For frontend changes, use Node.js 26 (Lithium) and run the same build command as the frontend Actions workflow:

```shell
cd web
npm install
npm run build
cd ..
```

Before declaring the project ready to push, build the production Docker image from the repository root. This also exercises the frontend production build and its `prebuild` formatting and lint checks:

```shell
docker build --tag conflux:local .
```

GitHub runs CodeQL on pushes and pull requests targeting `latest`, and dependency review on pull requests targeting `latest`; there is no equivalent local command in this project. Check these GitHub results as well as the Python, frontend, and Docker workflows. A push to `latest` also publishes and signs the image; do not attempt to publish it as a local validation step.

Only let the above tools change files that you have changed yourself, and they must be configured with additional parameters to ignore files in the virtual environment folder if one is present.

If a test fails after your changes, do not modify the test to force it to pass. You must fix the underlying implementation, unless the prompt explicitly dictates a change to the expected behaviour.

## Configuration & Security

- Configuration is environment-variable driven (`DATABASE_URL`, `VALKEY_URL`, `SECRET_KEY`, `DOMAIN`, `GRADES`, `LOCATIONS`, `TEAM_TYPES`). Do not hardcode configuration values.
- Maintain consistency across all layers when modifying enumerated domain values (`GRADES`, `LOCATIONS`, and `TEAM_TYPES`).
- Never expose, log, or hardcode the `SECRET_KEY`.
- Always use the `SECRET_KEY` for session cookie signing and CSRF token protection.

## Architecture & Structural Boundaries

- Use the **Application Factory Pattern**. Extensions must be instantiated globally in `app/__init__.py` but initialised strictly inside `create_app()`.
- `app/models.py` contains ALL SQLAlchemy models. Do not create separate model files to avoid circular import loops.
- `app/{domain}/` contains domain-specific Flask Blueprints. Respect the strict MVC-style internal split:
  - `api.py` & `ui.py` (Controllers): Handle request parsing, form validation, and response formatting ONLY. **Strict Rule: These files MUST NEVER import the database session or execute SQLAlchemy queries.**
  - `service.py` (Service Layer): Contains ALL business logic, orchestration, and database interactions. This is the ONLY layer permitted to execute SQLAlchemy queries. Controllers must delegate to these service functions.
  - `forms.py`: WTForms definitions and validation.
- `tests/` is strictly split into `unit/`, `functional` and `integration/`.
- `web/` contains Node.js/Webpack frontend assets (including GOV.UK Frontend) and Nginx configuration. Do not leak these concerns into the Flask backend.
- **No HTTP Leakage**. The service layer must NEVER return HTTP status codes, `jsonify` payloads, or Werkzeug response objects. It must return native Python objects (dicts, lists, models) or raise custom domain exceptions. The view layer is strictly responsible for catching these exceptions and translating them into HTTP 400/404/500 responses.
- **Caching:** Valkey is the dedicated in-memory cache and session store. Do not introduce Redis, Memcached, or in-memory Python dictionaries for global state caching.
- **Container Orchestration & Health:** The application runs in a strictly constrained Docker Compose environment (e.g., 1024MB memory limit for the app). Do not write memory-heavy operations (like loading massive querysets into RAM). Furthermore, the `/health` endpoint is critical for container startup sequencing (`service_healthy` conditions) and must never be modified, renamed, or removed.

## Logging Expectations

- **Format:** All logging must be structured and output in **JSON format**. Do not use plain text strings for log messages.
- **Separation of Concerns:** Strictly avoid duplicating log messages between the view and service layers.
- **View Layer (`api.py` & `ui.py`):** Logging in controllers must focus ONLY on the HTTP request/response cycle (e.g., incoming request paths, WTForms validation failures, and final HTTP status codes).
- **Service Layer (`service.py`):** The service layer is strictly responsible for logging the outcomes of business logic, database transactions, and model persistency (both successes and failures).
- **Data Sanitisation:** Never log sensitive organisational data, credentials, or Personally Identifiable Information (PII) such as email addresses in the JSON log payloads. Log identifiers (UUIDs) and state changes instead.

## Exception Handling Expectations

- **No Generic Catching:** Never use bare `except:` or catch the base `Exception` class unless operating within a top-level global error handler. Always catch explicit, specific exception types.
- **Service Layer (Library Exceptions):** Do not invent custom domain exception class hierarchies. The service layer must leverage the exceptions provided by underlying packages (e.g., `sqlalchemy.exc.NoResultFound` or `sqlalchemy.exc.IntegrityError`).
- **Log and Re-raise:** When an exception is caught in the service layer, log the specific error context using structured JSON (utilising Python f-strings for message formatting), and then explicitly re-raise the exception to be handled upstream. It must never call `flask.abort()`.
- **View Layer (Translation):** Controllers (`api.py` and `ui.py`) are strictly responsible for catching these specific integration/library exceptions from the service layer and translating them into the appropriate HTTP status codes (e.g., mapping `NoResultFound` to a 404) and JSON error payloads.
- **No Silent Failures:** Never swallow exceptions silently using `pass`.

## Code Style & Type Hinting

- **Native Typing:** Strictly use Python built-in types for annotations wherever possible (e.g., use `list`, `dict`, `set`, `tuple` instead of importing `List`, `Dict`, `Set`, `Tuple` from the `typing` module).
- Avoid unnecessary imports from `typing` unless using specific constructs that don't have built-in equivalents (like `Any`, `Callable`, or `Literal`).
- **Return Types:** Every function and method must have an explicit return type annotation, even if it is `-> None`.
- **String Formatting:** Strictly use Python f-strings for all string interpolation and formatting. Do not use older methods such as `.format()` or `%` formatting.

## Documentation & Commenting Expectations

- **Docstrings:** Provide concise, PEP-compliant docstrings for all public modules, classes, and methods. Focus on the "what" and "why" to support editor autocomplete and static analysis.
- **Style:** Do not use overly dense or decorative comment blocks (e.g., massive ASCII art headers or redundant file headers).
- **In-line Comments:** Use in-line comments sparingly. They must only be used to explain complex logic, non-obvious intent, or specific domain context. Do not use them to explain what the code is doing line-by-line.
- **Language:** All documentation, docstrings, and comments must use **UK English** (e.g., _behaviour_, _initialise_, _authorised_).
- **Type Information:** Since the codebase targets Python 3.15 and uses strict type hinting, avoid duplicating type information within docstrings. Let the type annotations serve as the source of truth.

## Database & ORM Expectations (SQLAlchemy)

- Strictly use **SQLAlchemy 2.0 style** model class and attribute definitions (e.g., `Mapped[str]`, `mapped_column()`) via Flask-SQLAlchemy v3.x. Do not use legacy 1.x declarative styles.
- All database models must be strictly normalised to **3rd Normal Form (3NF)**.
- **Many-to-Many Relationships:** Always resolve M2M relationships using explicit link (association) tables or models. Never use PostgreSQL arrays or JSON fields to fake relations.
- **Domain Rules:** People belong to teams; People perform roles; Teams own services; Services depend on components; **People can manage other People (self-referential).**
- **Delete Semantics:** Preserve existing behaviours:
  - `Role -> Person` uses `ON DELETE RESTRICT`
  - `Team -> Person` and `Team -> Service` use `ON DELETE SET NULL`
  - **`Person -> Manager` self-reference uses `ON DELETE SET NULL`**
  - `Service <-> Component` is many-to-many via explicit link table `service_components`
- **Primary Keys:** Use PostgreSQL UUID identifiers for all primary entities. Avoid introducing integer identifiers.
- **Timestamps:** Timestamps must always be timezone-aware and in UTC. When in string format, they must always be in strict ISO 8601 format, explicitly substituting `+00:00` for `Z` (Zulu time). Use existing utilities like `app.utils.govuk_datetime` where appropriate.
- **Archival:** Primary entities use soft archival through `archived_at` and `updated_at`. Avoid hard deletes.
- **Performance / N+1 Prevention:** When querying lists of records that require relationship expansion, you must use explicit SQLAlchemy 2.0 eager loading (e.g., `options(selectinload(...))`) in the service layer. Do not rely on lazy loading inside loops.

### Serialisation Patterns

Models must implement explicit `to_dict()` serialisers to prevent recursive serialisation and support the API's Nested vs Detailed schema pattern.
Example structure:

```python
def to_dict(self, include_relations: bool = False) -> dict:
    # Baseline matches the *Nested OpenAPI schemas
    data = {
        "id": str(self.id),
        "name": self.name,
        # Ensure UTC datetime objects are strictly formatted with Z instead of +00:00
        "updated_at": self.updated_at.isoformat().replace("+00:00", "Z") if self.updated_at else None,
    }

    # Expanded relations match the Detailed OpenAPI schemas
    if include_relations:
        # Use eager loaded relationships here
        pass

    return data
```

## Database Migrations

- Keep migrations small, focused, and additive.
- Do not modify historical migrations in `migrations/versions/`.
- Strict Rule: Do not manually write Alembic migration scripts. Always generate them using the containerised CLI, e.g., `docker compose exec app flask db migrate -m "description"`, and then manually review the output in `migrations/versions/`.

## API Expectations

- **Read-Only Baseline:** The API is versioned under `/api/v1/`, primarily read-only (`GET` only), JSON-based, and UUID-driven. Do not introduce mutating endpoints (`POST`, `PUT`, `DELETE`) unless explicitly instructed.
- **Timestamp Formats:** All API timestamp responses must be UTC, timezone-aware, and strictly formatted as ISO 8601 strings ending in `Z` (not `+00:00`).
- **Collection Filtering & Sorting:** All list endpoints (e.g., `/api/v1/components`) must implement standard query parameters:
  - `status`: Must accept `active`, `archived`, or `all` (defaulting to `active`).
  - `sort`: Must accept specific, documented entity fields (defaulting to `name`).
- **Nested vs. Detailed Representations:** Strictly adhere to the schema patterns defined in `openapi.json`:
  - List endpoints (e.g., `GET /teams`) must return lightweight `*Nested` schemas (no expanded relationships).
  - Detail endpoints (e.g., `GET /teams/{id}`) must return full, detailed schemas with expanded relationships.
- Always update `openapi.json` at the repository root when modifying API behaviour.

## Testing Expectations

### Framework and Style

- Strictly use `pytest`. Do not use Python's built-in `unittest.TestCase` classes.
- Name all test files, test classes, and test functions with the `test_` prefix.
- **Docstrings:** All tests must include BDD-style docstrings using the exact format:
  ```python
  """
  GIVEN [initial state or context]
  WHEN [action or event occurs]
  THEN [expected outcome or state]
  """
  ```
- Use `@pytest.mark.parametrize` to test multiple sets of inputs and expected outputs.

### Test Categorisation (Unit and Functional)

Use Unit and Functional tests where appropriate. Do not write end-to-end or acceptance tests. Place tests in their respective directories:

- Unit Tests (`tests/unit/`): Test the functionality of an individual unit of code isolated from its dependencies. These act as the first line of defence, testing from the inside out (from the programmer's point of view). Use `monkeypatch` to mock external dependencies.
- Functional Tests (`tests/functional/`): Test multiple components working together properly, focusing on functionality the user will utilise. These test from the outside in (from the end user's point of view). Use the client fixture (`app.test_client()`) here to issue HTTP requests.

### Fixtures and Setup (`tests/conftest.py`)

- Place all shared test setup logic and factory data in `tests/conftest.py` using `@pytest.fixture`.
- Always rely on an app fixture configured with `TESTING=True` and an isolated test database.
- Build domain-specific fixtures (e.g., `authenticated_client`, `mock_person`, `mock_team`) to encapsulate complex state setup.

### Context Management

- Strict Rule: Always execute database queries, model assertions, or service layer calls inside an explicit application context using `with app.app_context():` within your tests.
- Do not attempt to query the database using the test client response object directly.
