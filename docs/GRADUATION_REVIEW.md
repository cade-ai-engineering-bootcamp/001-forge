# Forge Graduation Review

## Review Status

- **Review date:** 2026-12-16
- **Runtime source commit:** `cab63f5e9feaad6142c06d4b83ed3b28aa5c428d`
- **Feature 9.2 audit baseline:** `62a8137`
- **Review branch:** `feature/step-9-graduation-review`
- **Current result:** Features 9.1 and 9.2 passed; Feature 9.3 remains pending

This document collects the final engineering evidence for Forge. A passing
command is recorded only when its expected behavior was observed. Environmental
friction, retries, limitations, and pending work remain visible rather than
being treated as successful product behavior.

## Validation Environment

| Component | Observed value |
| --- | --- |
| Host | Darwin 25.6.0 arm64 |
| uv | 0.12.3 |
| Python | 3.14.7 |
| Docker Engine | 29.6.2 |
| Docker Compose | v5.3.1 |
| Hosted CI runner | `ubuntu-24.04` |

## Feature 9.1 — Complete Validation Suite

**Result: Passed.** The local environment, source quality, tests, HTTP boundary,
container workflow, clean-room setup, and existing hosted CI evidence all met
their documented acceptance criteria.

### Reproducible Environment

| Check | Result | Evidence |
| --- | --- | --- |
| `uv --version` | Pass | Reported uv 0.12.3. |
| `uv python find` | Pass | Selected the repository `.venv` interpreter. |
| `uv lock --check` | Pass | Resolved the committed graph of 37 packages without changing the lockfile. |
| `uv sync --frozen` | Pass | Checked all 36 installed packages without changing project inputs. |
| `uv run python --version` | Pass | Reported Python 3.14.7. |

### Local Quality Gates

| Gate | Result | Evidence |
| --- | --- | --- |
| `uv run black --check .` | Pass | All 12 Python files would remain unchanged. |
| `uv run ruff check .` | Pass | No lint or import-order violations. |
| `uv run mypy src` | Pass | No issues in the six production source files. |
| `uv run pytest` | Pass | 43 tests passed with 100% statement and branch coverage. |

The first Pytest collection attempt could not import `forge` even though uv
reported the editable distribution as installed. Inspection showed that macOS
had marked the environment's `.pth` files as hidden. The existing documented
repair, `chflags -R nohidden .venv`, restored the package path; the import and
complete test gate then passed. The flag recurred during a later combined gate
sequence and the same repair again restored the import before all 43 tests
passed. This is persistent host filesystem metadata friction, not a test
bypass, and remains documented in the README troubleshooting guide for the
Feature 9.2 portability review.

### Local HTTP Flow

The local functional check exercised the complete implemented user story:

```text
Uvicorn startup -> GET /health -> FastAPI route -> typed JSON response
```

- Uvicorn started from `forge.main:app` using safe defaults with no `.env`.
- `GET http://127.0.0.1:8765/health` returned `{"status":"ok"}` and HTTP 200.
- The access log recorded `GET /health HTTP/1.1` with `200 OK`.
- The server completed a clean shutdown.

Forge has no browser interface, database, or external service in its approved
scope, so this request-to-response path is the complete runtime boundary.

### Container Validation

- Docker Engine 29.6.2 responded successfully.
- Docker Compose v5.3.1 parsed `compose.yaml` without error.
- `scripts/container_smoke_test.sh` built `forge:local`, started the Compose
  service, waited for health, and passed every public-response, process-
  identity, settings, runtime-content, and container-security assertion.
- The smoke-test container and network were removed, and their absence was
  confirmed after the run.

The first image-build attempt timed out while BuildKit resolved the standard
`docker/dockerfile:1` frontend from Docker Hub. A direct pull of that exact
frontend succeeded, and the single smoke-test retry passed. No project file,
dependency, or validation rule was changed to obtain the passing result.

### Clean-Room Setup and Reuse

- Exported the source commit with `git archive` into
  `/private/tmp/forge-graduation.G2uQ8P`.
- Confirmed the snapshot contained no `.git`, `.venv`, `.env`, Python cache, or
  Pytest cache.
- Used a new empty cache at `/private/tmp/forge-uv-cache.0ivDvA`.
- `uv sync --frozen` created a new environment, downloaded and installed all 36
  locked packages, and completed in 5.30 seconds.
- Python imported `forge` from the temporary snapshot's `src/forge` directory.
- The isolated server returned `{"status":"ok"}` and HTTP 200, recorded the
  successful request, and shut down cleanly.
- Both exact temporary directories were deleted and confirmed absent.

This repeat trial verifies the current committed snapshot independently of the
original workspace. The fuller timed derivative exercise remains documented in
`docs/REUSE_VALIDATION.md`, including its 1 minute 58 second milestone and
limitations.

### Hosted CI Evidence

GitHub Actions run
[`37660346026`](https://github.com/cade-ai-engineering-bootcamp/001-forge/actions/runs/37660346026)
passed for the exact source commit on `main`. It completed frozen dependency
synchronization, Black, Ruff, MyPy, Pytest, and coverage on Ubuntu 24.04.

The final Step 9 pull request must still pass its own hosted CI run before the
project can be declared graduated.

### Feature 9.1 Conclusion

No application source, tests, dependencies, lockfile, container definition, or
CI workflow required modification. Feature 9.1 supplies current passing
evidence; it does not pre-approve the architecture and risk review in Feature
9.2 or the graduation materials in Feature 9.3.

## Feature 9.2 — Engineering Readiness Review

**Result: Passed with documented limitations and no graduation-blocking
defects.** The audit checked every tracked implementation, test, container,
workflow, architecture, decision, and operator-documentation file.

### Architecture

- All six production modules retain one focused responsibility.
- Dependency direction matches the architecture diagram: configuration and
  errors are framework-independent, logging depends only on configuration, and
  the API boundary owns FastAPI composition and HTTP translation.
- The application factory remains injectable, while `forge.main` is a minimal
  conventional ASGI entry point.
- All 17 accepted decisions have one index entry and one working anchor, and
  their implemented consequences match the repository.
- No unsupported service layer, plugin system, provider integration, database,
  or deployment abstraction entered the project.

### Security and Secret Safety

- No local dotenv file is tracked; `.env`, `.env.*`, virtual environments,
  coverage data, and common generated state are ignored as intended.
- A scan for common provider credential formats found no matching file in the
  current tree and no matching commit in repository history.
- Configuration uses `SecretStr`, and tests prove secrets remain masked in
  settings strings, representations, and normal log output.
- Structured and standard-library logging redact documented sensitive keys at
  the top level and inside mappings and sequences. Free-form messages remain an
  explicitly documented caller responsibility.
- Expected and unexpected HTTP failures return fixed public-safe payloads;
  internal details, exception types, and tracebacks do not enter responses.
- The allowlisted Docker context excludes dotenv files, Git history, tests,
  caches, and other development state. The built image contains no source tree,
  project metadata, uv executable, or local secret file.
- The image and Compose service run as `10001:10001`; Compose uses a read-only
  root filesystem, a constrained temporary filesystem, no Linux capabilities,
  no privilege escalation, and localhost-only port publishing.
- CI has read-only repository permission, disables persisted checkout
  credentials, and pins both external actions to full 40-character SHAs.

### Reliability and Maintainability

- Black, Ruff, strict MyPy, Pytest, branch coverage, container checks, and CI
  have distinct, documented responsibilities.
- The installed environment contains 36 mutually compatible packages, and the
  committed lockfile passes its explicit freshness check.
- Settings loads are fresh and injectable, logging reconfiguration is
  idempotent, and tests isolate process environment and logging state.
- The liveness endpoint, error-status mapping, generic unexpected-error
  response, image health check, Compose health wait, job timeout, run
  cancellation, and smoke-test cleanup are all explicit and tested at the
  appropriate boundary.
- The container smoke script passes Bash syntax validation and uses strict
  shell mode plus exit-triggered cleanup.

### Portability and Reuse

- Local macOS arm64, an isolated clean-room copy, a Linux container, and Ubuntu
  hosted CI all supply successful evidence for the same package and entry
  point.
- No tracked symbolic link can escape the allowlisted build context.
- The exact Python and uv versions, OS-specific evidence, Docker cache
  conditions, and clean-room timing limits are documented.
- Cross-platform claims remain deliberately narrow: one macOS host and one
  Ubuntu CI image are evidence, not a universal compatibility matrix.

### Documentation Accuracy

- Every local Markdown link resolves, all code fences are balanced, and every
  major repository file appears in the README map.
- Setup, configuration, logging, errors, runtime, testing, container, CI, and
  troubleshooting commands match the implementation and current versions.
- The architecture overview describes current behavior rather than planned
  capabilities, and the clean-room timing claim retains its host and cache
  limitations.
- Decision 014 now states explicitly that version-specific image tags are
  mutable; this is a factual clarification, not an architecture change.

### Classified Findings

| Finding | Classification | Graduation impact |
| --- | --- | --- |
| macOS can repeatedly mark editable-install `.pth` files hidden | Known portability limitation | Non-blocking: documented repair works, and isolated macOS plus Ubuntu CI imports pass. |
| Dockerfile frontend, Python, and uv images use version tags rather than immutable digests | Known supply-chain and byte-reproducibility limitation | Non-blocking: versions are explicit and the built artifact passed security checks; digest pinning is future work. |
| CI runs `uv sync --frozen` but not the separate `uv lock --check` freshness command | Known dependency-governance limitation | Non-blocking: the distinction is documented and the graduation audit ran both; adding the CI step is future work. |
| The catch-all HTTP handler protects clients but does not itself emit a structured diagnostic log | Known operational limitation | Non-blocking for the scoped starter with no business routes; future applications need boundary logging and correlation. |
| CI covers one Python version on Ubuntu, while Docker checks remain local | Explicit validation limitation | Non-blocking and already documented; broader matrices and hosted image checks are future work. |
| Automated vulnerability scanning, SBOM generation, authentication, rate limiting, and production observability are absent | Deferred enhancement | Outside Project 001's approved scope and not represented as current capability. |

### Feature 9.2 Conclusion

The repository is internally consistent, its security claims match tested
controls, and its limitations are explicit. No source, test, dependency,
lockfile, container, or workflow change was required. The remaining work is
Feature 9.3's graduation and portfolio material plus fresh CI on the final pull
request.

## Feature 9.3 — Graduation and Portfolio Materials

Pending separate approval.
