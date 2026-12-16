# Changelog

All notable changes to Forge will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project intends to follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Initial project scope, architecture, and implementation agenda.
- Reproducible uv environment using Python 3.14.7.
- Runtime and development dependency lockfile.
- Project journal, decision record, and learning record.
- MIT license and initial repository documentation.
- Minimal `forge` import package and uv build configuration.
- Verified frozen, non-editable installation and package metadata.
- Compatible Black formatting and Ruff linting configuration.
- Strict MyPy checking for production source code.
- Pytest discovery, branch coverage enforcement, and the first package test.
- Safe example contract for Forge environment variables and optional secrets.
- Typed settings model with validated values, masked secrets, and controlled
  dotenv loading.
- Isolated configuration tests for defaults, overrides, validation failures,
  fresh loading, and secret-safe representations.
- Idempotent Forge logging with human-readable and JSON renderers, UTC
  timestamps, level filtering, and standard-library interoperability.
- Async-safe contextual logging with recursive, key-based sensitive-field
  redaction across structured and standard-library records.
- Framework-independent application errors with stable codes, safe public
  messages, internal diagnostics, and explicit public serialization.
- Injectable FastAPI application factory and a conventional Uvicorn-compatible
  ASGI runtime entry point.
- Typed `GET /health` liveness endpoint with a stable `200 OK` response
  contract.
- Safe API-boundary translation for known application errors and unexpected
  exceptions, backed by HTTP integration tests.
- Secure multi-stage container image with a minimal allowlisted build context,
  frozen runtime dependencies, non-root execution, and an HTTP health check.
- Local Compose workflow with safe configuration defaults, localhost-only
  publishing, health-aware startup, and hardened runtime controls.
- Executable container smoke test covering build, health, configuration,
  non-root execution, runtime contents, and security controls.
- Least-privilege GitHub Actions workflow shell with immutable action pinning,
  protected triggers, bounded execution, and credential-safe checkout.
- Frozen CI environment synchronization using pinned uv and Python versions
  with a lockfile-driven, automatically protected uv artifact cache.
- Continuous integration checks for formatting, linting, static typing, tests,
  and enforced branch-coverage thresholds, with status and troubleshooting
  documentation.
- Complete operator-facing setup, quick-start, configuration, testing,
  container, CI, troubleshooting, and repository-layout documentation.
- Architecture overview covering module dependencies, runtime flows, execution
  environments, validation layers, security properties, extension points, and
  current limitations, plus an indexed and audited decision record.
- Timed clean-room reuse evidence demonstrating a healthy independent project
  in under 10 minutes, followed by complete local and container validation.
- Graduation-review evidence covering reproducible setup, local quality gates,
  the HTTP health flow, container security checks, clean-room reuse, and hosted
  continuous integration.
- Engineering-readiness audit covering architecture, secret safety, reliability,
  portability, documentation accuracy, classified limitations, and deferred
  enhancements.
- Evidence-based graduation summary, resume bullets, portfolio case-study and
  demo outlines, interview preparation, claim guardrails, owner sign-off, and
  clearly separated future improvements.
- Final graduation acceptance record for pull request #10, its successful
  hosted CI run, and the squash merge to `main`.

[Unreleased]: https://github.com/cade-ai-engineering-bootcamp/001-forge/commits/main
