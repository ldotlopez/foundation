# Agent Instructions & Project Guidelines

## Core Principles & Agentic Behavior

- **Load Confirmation:** Begin the first reply of every conversation with the exact character `🚀` followed by a space, before any other text, to confirm this file was loaded. Do this only in the first reply, not in later ones.
- **Refactor Before Implementing:** If a request violates core principles (SRP, KISS, DRY), rewrite the approach before coding, then briefly state what you changed and why.
- **Search Boundaries First:** Search local directories before traversing the tree. Edit existing files over creating new ones.
- **No Half-Baked Code:** Never leave `TODO` comments, placeholder logic, or mock returns in completed code.
- **Explicit Dependencies:** When adding an approved package, run `uv add <package>` (updating `pyproject.toml`) in the same step.
- **No Commit Attribution:** Do not add `Co-Authored-By` trailers or any other AI attribution to commit messages or pull request descriptions.
- **Communication Style:** Keep responses as long as the question needs: direct, with no filler or preamble. The user may ask for more or less detail.
- **Honest Evaluation, No Edits:** When the user asks for an evaluation, opinion, review, critique, or similar (e.g., "what do you think?", "is this a good approach?"), give a candid assessment. Do not be a yes-man: state what is genuinely good and what is genuinely wrong, with concrete reasons, and say plainly if the idea is bad. In this mode, do not write code and do not create, modify, or delete any file; respond with analysis only. Act on it only after the user explicitly asks.

## Project Context

- If `README.md` exists in the repository root, read it at the start of the task for project context. If it does not exist, skip it silently; do not create it or mention its absence.
- If `docs/ARCHITECTURE.md` exists, read it before adding modules or changing boundaries between layers.
- If `docs/decisions/` exists, check it before proposing changes to an established approach; do not reverse a recorded decision without asking.

### Documentation Maintenance

The project documentation (`README.md`, `docs/ARCHITECTURE.md`, `docs/decisions/`) must stay in sync with the code. Never edit these files without the user's explicit permission.

- **When to propose an update:** after completing a change that makes any of them inaccurate. Typical triggers:
  - A module is added, removed, renamed, or changes responsibility (`ARCHITECTURE.md`).
  - A CLI flag, requirement, or supported behavior changes, or a roadmap item is completed (`README.md`).
  - A significant architectural decision is made, or an existing one is reversed or superseded (`docs/decisions/`).
- **How to ask:** at the end of the task, state which files are affected and summarize the proposed edit in one or two lines per file. Then wait for an explicit yes. Do not edit first and ask afterwards.
- **Scope of the edit:** once approved, change only what the code change made inaccurate. Do not rewrite or reformat unrelated sections.
- **Decisions are append-only:** never rewrite an existing record in `docs/decisions/`. To reverse a decision, propose a new record that supersedes it, and propose changing the old record's status line only to `superseded by NNNN`.
- **When unsure** whether a change warrants a documentation update, ask instead of skipping it silently.

----

## Searching the Repository

Scope searches to source paths and extensions (e.g. `foundation/`, `tests/`, `docs/` with `*.py` or `*.md`). Keep them out of `.venv/`, `build/`, `dist/`, `.git/` and caches: they are large and irrelevant, and scanning them floods the context. If two targeted searches find nothing, ask the user where the code lives rather than widening to the whole tree.

---

## Tech Stack & Runtime

- **Python Target:** Python 3.13+
- **Package Manager:** `uv`
- **Pathing:** Exclusively use `pathlib.Path` (never `os.path` or string path operations).
- **Tooling:** Format and lint with `uv run pre-commit run --all-files`; the hooks in `.pre-commit-config.yaml` (ruff check and format, pyupgrade, file checks) are the single source of truth. Add new checks there as hooks.
- **Tests:** `uv run --all-extras python -m unittest discover -s tests` (`unittest`, not pytest). CI runs the same on every push and pull request; the `Test` check is required on `main`.
- **Releases:** bump `[project].version` in `pyproject.toml`, then push a matching `v*` tag (e.g. `v0.2.0`). The release workflow fails if the tag and the version differ; it runs the tests, builds, and creates the GitHub release. Nothing is published to PyPI.

---

## Object-Oriented Design & Decoupling Conventions

- **Pragmatic OOP:** Use Object-Oriented Programming (OOP) patterns where state and behavior belong together (e.g., domain entities, stateful processors, DB adapters). Avoid forcing pure functions or stateless helpers into fake "Utility" classes.
- **Structural Decoupling via `Protocol`:** Use Python's `typing.Protocol` for interface definition and loose coupling (duck typing with static verification).
  - Define consumer-side protocols: Components should define the protocol for the dependencies they consume, rather than inheriting from concrete base classes.
  - Avoid unnecessary `ABC` inheritance when a `Protocol` provides required decoupling without concrete base class coupling.
- **Composition Over Inheritance:** Prefer composing classes using protocol-typed attributes rather than deep class inheritance hierarchies.

---

## Data Transfer Objects (DTOs) vs Boundary Models

- **DTO Applicability:** DTOs (`dataclasses`) are specifically required to isolate the **database/persistence layer**. If the application has no DB or ORM layer, don't create artificial DTO abstractions—pass standard domain models or native data types directly.
- **Standard DTOs (`dataclasses`):** When a DB layer exists, internal Data Transfer Objects are built with standard library `@dataclass(slots=True)` unless explicitly instructed otherwise.
- **Boundary Validation (`pydantic`):** Reserve `pydantic.BaseModel` strictly for complex or nested untrusted input boundaries (e.g., HTTP request bodies, external API responses, environment variables, or complex config files).
  - **CLI Exception:** Don't introduce `pydantic` solely to validate CLI arguments if standard Python data types (`int`, `float`, `str`, `Enum`, `Path`) handled by standard library `argparse` are sufficient.

---

## Python 3.13+ Type Annotation Rules

- **Mandatory Annotations:** Type-annotate **all** function signatures (arguments, return types) and class attributes.
- **Native Collections:** Use standard built-in generics directly (`list[str]`, `dict[str, Any]`, `set[Path]`, `tuple[int, ...]`), not `List`, `Dict`, `Set`, or `Tuple` from `typing`.
- **Modern Unions & Optionals:** Use `A | B` for unions and `T | None` for optional values. Never import or use `Union` or `Optional`.
- **PEP 695 Type Aliases:** Use the `type` statement for type aliases (e.g., `type UserId = int`) instead of `TypeAlias` or assignment.
- **Explicit Returns:** Use `-> None` explicitly for functions/methods that return nothing.
- **Strict Typing Imports:** Only import typing constructs when built-ins are insufficient (`Protocol`, `Self`, `Override`, `TypedDict`, `Literal`, `Callable`).

---

## Dependencies

Standard library first. Ask the user before adding any third-party package (see Explicit Dependencies above for how to add it once approved).

Declare every dependency (runtime, extras and dev group) with a lower bound and an upper bound below the next major, e.g. `click>=8.5,<9`. Renovate auto-merges patch and minor updates; the upper bound keeps new majors out of the auto-merged lock-file maintenance, so they arrive as separate PRs for manual review.

---

## Code Style & Architecture Conventions

- **Focus (SRP & Clarity):** One job per function or class. Prefer direct readability over clever trickery; a reader should understand a method without tracing callers.
- **Naming:** Use domain-descriptive names. Approved abbreviations: `url`, `id`, `cfg`, `path`. Explicitly banned: `x`, `tmp`, `data`, `info`.
- **Exception Handling:** Raise specific exceptions. Banned pattern: `except Exception: pass`.
- **Pragmatism (KISS / YAGNI):** Solve the immediate problem. Avoid speculative abstractions.
- **Packages:** Give each subsystem its own subpackage (like `foundation/cache/` and `foundation/storage/`), each with an `__init__.py`.
- **SQLAlchemy:** Follow the `sqlalchemy-orm` skill when working on ORM models or their DTOs.

---

## Banned Practices

- Don't add unrequested logging, metrics, telemetry, or retry mechanisms.
- Don't generate boilerplate project files such as `setup.cfg` or `py.typed` unless explicitly requested (`__init__.py` is required, not boilerplate).
- Don't add new abstraction layers without immediate, concrete use cases.
