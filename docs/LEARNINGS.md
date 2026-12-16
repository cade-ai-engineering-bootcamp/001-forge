# Learning Record

This document captures concepts learned while building Forge. Each entry
explains the concept plainly, why it exists, where it is used professionally,
common mistakes, and recommended practices.

## Local Repositories and GitHub Remotes

### Simple Explanation

A local Git repository stores history on one computer. A GitHub repository is a
remote copy used for collaboration, backup, review, and automation. The
`origin` remote connects the two repositories.

### Why It Exists

Separating local work from shared history allows changes to be developed and
reviewed before they affect other contributors.

### Professional Use

Teams use branches, commits, pull requests, and protected default branches to
review work and preserve an auditable history.

### Common Mistakes

- Assuming a local commit automatically appears on GitHub
- Committing generated environments or secrets
- Staging every file without reviewing the scope
- Working directly on the default branch after repository bootstrap

### Best Practices

- Inspect `git status` and the staged diff before committing.
- Stage only the files belonging to the approved feature.
- Use focused commit messages and short-lived feature branches.
- Treat commit, push, pull-request creation, and merge as separate actions.

## Virtual Environments

### Simple Explanation

A virtual environment is an isolated directory containing the Python
interpreter context and packages for one project. Forge's environment lives in
`.venv` and is generated rather than committed.

### Why It Exists

Projects often require different package versions. Isolation prevents one
project's dependencies from changing or breaking another project.

### Professional Use

Development machines, CI jobs, and build systems create isolated environments
from committed dependency metadata instead of sharing global packages.

### Common Mistakes

- Installing project dependencies globally
- Committing `.venv`
- Assuming activation changes the lockfile
- Trusting the prompt label instead of verifying the interpreter path

### Best Practices

- Generate the environment from `pyproject.toml` and `uv.lock`.
- Ignore `.venv` in Git.
- Verify with `python --version`, `which python`, or `uv run python`.
- Use `uv run` when explicit activation is unnecessary.

## Dependency Metadata and Lockfiles

### Simple Explanation

`pyproject.toml` declares the project's direct dependencies and allowed version
ranges. `uv.lock` records the exact direct and transitive versions selected for
a reproducible installation.

### Why It Exists

Compatible ranges allow controlled upgrades, while the lockfile makes today's
working environment repeatable.

### Professional Use

Teams review dependency changes in pull requests and use frozen installation in
CI so builds cannot silently select different versions.

### Common Mistakes

- Editing dependency declarations without refreshing the lockfile
- Committing a lockfile generated from unrelated requirements
- Deleting the lockfile when resolution fails
- Confusing a direct dependency with every transitive package it installs

### Best Practices

- Declare only dependencies the project imports or directly operates.
- Commit `pyproject.toml` and `uv.lock` together when dependencies change.
- Use `uv sync --frozen` for verification and CI.
- Review both dependency intent and resolved changes.

## Tool Versions and Reproducibility

### Simple Explanation

Reproducibility means another environment can recreate the same important
runtime and dependency state from versioned project files.

### Why It Exists

Uncontrolled interpreter, tool, and package upgrades can make a project behave
differently across machines or over time.

### Professional Use

Teams pin runtimes, lock application dependencies, and use explicit CI and
container baselines to reduce environmental drift.

### Common Mistakes

- Pinning nothing and relying on whatever is globally installed
- Pinning every declaration rigidly without an upgrade process
- Claiming reproducibility without testing a clean installation

### Best Practices

- Pin the Python patch version for this starter kit.
- Use compatible constraints for dependency intent and a lockfile for exact
  resolution.
- Verify with frozen synchronization.
- Upgrade versions deliberately in a focused change.

## Scope Control as an Engineering Practice

### Simple Explanation

Scope control means defining exactly what a change will accomplish and stopping
when that result is complete.

### Why It Exists

Unplanned additions make changes harder to review, test, explain, and reverse.

### Professional Use

Engineering teams use tickets, acceptance criteria, small pull requests, and
Definitions of Done to keep delivery predictable.

### Common Mistakes

- Treating nearby improvements as implicitly approved
- Refactoring unrelated code during a focused feature
- Adding abstractions for hypothetical future needs
- Continuing merely because time remains

### Best Practices

- Work on one approved feature at a time.
- Record good adjacent ideas without implementing them immediately.
- Keep diffs aligned with acceptance criteria.
- Stop for review at the declared boundary.

## Distribution Names, Import Packages, and the `src/` Layout

### Simple Explanation

A distribution name identifies an installable project to packaging tools,
while an import-package name identifies the module used in Python code. Forge's
distribution is `forge-ai-starter-kit`, while its Python import is `forge`.

The `src/` layout places that import package under `src/forge` rather than in
the repository root.

### Why It Exists

Separating installable source from repository files prevents Python from
finding a local module merely because the current directory happens to contain
it. Successful imports must come through the configured package installation.

### Professional Use

Libraries and service repositories use build backends to turn source trees
into installable distributions. Editable local installations preserve that
packaging behavior while allowing source changes to appear immediately during
development.

### Common Mistakes

- Assuming the repository, distribution, and import names must match
- Importing directly from the repository root without testing installation
- Adding `src` to `PYTHONPATH` to hide broken packaging
- Duplicating the project version manually inside `__init__.py`

### Best Practices

- Configure the build backend explicitly.
- Map nonmatching distribution and import names deliberately.
- Keep `__init__.py` small until a public package API is required.
- Test imports from an installed environment outside the repository root.

## Editable and Non-Editable Installations

### Simple Explanation

An editable installation connects the environment to the working source tree,
so code changes are immediately visible. A non-editable installation places
the built package in the environment's `site-packages`, matching deployment
behavior more closely.

### Why It Exists

Editable installs make development fast, while non-editable installs prove the
package can stand on its built artifact rather than local repository behavior.

### Professional Use

Developers commonly use editable installations locally and non-editable
installations in deployment images or release validation. Testing both reduces
the chance that packaging omissions reach production.

### Common Mistakes

- Treating an import from an existing development environment as clean proof
- Relying on the repository root or a manual `PYTHONPATH`
- Testing with stale installed files from an earlier build
- Confirming the import name without checking distribution metadata

### Best Practices

- Start clean-install validation with a new checkout and environment.
- Use frozen synchronization so validation cannot rewrite the lockfile.
- Run the installed interpreter outside the checkout with `PYTHONPATH` unset.
- Confirm the imported file lives in the expected environment.

## Formatting and Linting

### Simple Explanation

A formatter decides how code should look and rewrites it consistently. A
linter analyzes code for likely mistakes, suspicious patterns, and project
conventions without owning the complete visual style.

### Why It Exists

Automated formatting removes subjective style debates, while linting catches
problems that valid syntax and consistent formatting cannot detect.

### Professional Use

Teams run the same formatting and linting commands locally and in CI. A failed
check blocks inconsistent or suspicious code before it reaches the shared
branch.

### Common Mistakes

- Enabling two formatters that repeatedly rewrite each other's output
- Treating a formatter as a correctness checker
- Selecting every lint rule without evaluating conflicts and false positives
- Duplicating the Python target in several places until the settings drift
- Silencing a warning without understanding the behavior it protects

### Best Practices

- Give each tool one explicit responsibility.
- Share settings, such as line length, where tool behavior overlaps.
- Infer Python compatibility from standard project metadata when supported.
- Begin with useful correctness rules and add stricter rules deliberately.
- Run check-only commands before committing.

## Static Type Checking

### Simple Explanation

Static type checking analyzes how values flow through annotated Python code
without executing the program. It can identify incompatible arguments,
incorrect return values, and incomplete function contracts before runtime.

### Why It Exists

Python's runtime flexibility is useful, but it can defer interface mistakes
until a particular path executes. Type checking provides earlier feedback and
makes module boundaries easier to understand.

### Professional Use

Teams type-check production modules locally and in CI. Editors also use the
same annotations for navigation, completion, and immediate diagnostics.

### Common Mistakes

- Assuming type annotations automatically enforce values at runtime
- Allowing untyped functions to create hidden `Any` values
- Globally ignoring missing imports instead of addressing one dependency
- Adding broad suppressions without an error code and explanation
- Treating static typing as a substitute for runtime input validation

### Best Practices

- Type production boundaries and return values explicitly.
- Keep error codes visible so each failure is actionable.
- Use narrow exceptions only when a real library incompatibility requires one.
- Pair static typing with runtime validation for external data.
- Run MyPy through the project's locked environment.

## Test Discovery and Coverage

### Simple Explanation

Test discovery is the set of rules Pytest uses to find test files and
functions. Coverage measures which executable source lines and branches run
during those tests.

### Why It Exists

Predictable discovery prevents tests from silently disappearing, while a
coverage gate reveals untested production paths before they reach the shared
branch.

### Professional Use

Teams centralize test options so local development and CI run the same suite.
Coverage reports help reviewers find missing behavior, especially around
errors and conditional branches.

### Common Mistakes

- Adding `src` to `PYTHONPATH` and hiding broken package installation
- Assuming installed distribution metadata proves its editable path is active
- Confusing a high coverage percentage with correct behavior
- Writing assertions only to execute lines rather than verify outcomes
- Allowing unknown markers or configuration keys to pass silently
- Measuring tests themselves instead of the production package

### Best Practices

- Use explicit test directories and conventional test names.
- Import the installed package instead of modifying Python's import path.
- Inspect `.pth` processing when editable metadata exists but imports fail.
- Enable branch coverage and enforce a documented minimum.
- Treat coverage as a navigation aid, not proof of correctness.
- Test behavior and failure paths as meaningful modules are introduced.

## Environment Configuration Contracts

### Simple Explanation

An environment configuration contract names the values an application accepts
from its runtime environment. A committed `.env.example` shows that contract
with safe defaults and empty secret placeholders, while a local `.env` stores
developer-specific values and stays out of version control.

### Why It Exists

Applications need different settings in development, tests, and production
without changing source code. A visible contract makes those inputs
discoverable while separating documentation from sensitive values.

### Professional Use

Teams commit an example file, inject real values through local environments or
deployment systems, and validate them at the application boundary. A shared
prefix such as `FORGE_` identifies which variables belong to the application.

### Common Mistakes

- Committing a populated `.env` file or real credentials in the example
- Inventing settings before the application has a concrete need for them
- Treating an empty secret placeholder as permission to add an integration
- Assuming an example file provides runtime type validation
- Letting documentation and the implemented settings model drift apart

### Best Practices

- Keep `.env.example` safe to commit and `.env` ignored.
- Use non-secret defaults only where development behavior is unambiguous.
- Leave secret placeholders empty.
- Give application variables a consistent prefix.
- Keep the contract minimal and add settings only when requirements demand
  them.
- Validate and type the contract in application code separately.

## Typed Settings and Controlled Loading

### Simple Explanation

A typed settings model turns environment-variable strings into application
values such as enums, booleans, and protected secrets. A loader function
controls when that conversion happens and returns the validated result.

### Why It Exists

Reading raw strings throughout an application spreads parsing, defaults, and
error handling across unrelated modules. Loading settings during import also
creates hidden global state that is difficult to replace or reload safely.

### Professional Use

Applications load settings at a composition root, then pass the resulting
object to the components that need it. Deployment environment variables take
precedence over optional local dotenv values, while secret types prevent
routine representations from exposing credentials.

### Common Mistakes

- Calling `os.getenv` throughout application code
- Creating a settings singleton as an import side effect
- Treating static type annotations as runtime validation
- Logging or printing a secret's revealed value
- Allowing an empty secret placeholder to become a meaningful credential
- Caching settings before tests or runtime contexts can control their inputs

### Best Practices

- Validate external configuration once at an explicit boundary.
- Represent closed sets of values with enums.
- Let process environment values override local dotenv files.
- Use secret-aware types and reveal values only at the integration boundary.
- Return fresh settings objects unless caching has a demonstrated need.
- Pass settings explicitly to keep dependencies visible and testable.

## Testing Environment-Driven Configuration

### Simple Explanation

Configuration tests temporarily control environment variables and dotenv
files, load a settings object, and then verify the resulting typed values or
validation errors. Each test must begin from a known environment.

### Why It Exists

A test that inherits a developer's shell variables or reads their local `.env`
can pass on one machine and fail on another. Cached settings can also preserve
values from an earlier test and make results depend on execution order.

### Professional Use

Teams remove relevant environment variables before each test, create dotenv
files under the test framework's temporary directory, and restore process
state automatically afterward. They test source precedence and failure paths
as part of the public configuration contract.

### Common Mistakes

- Reading the repository's real `.env` during a unit test
- Depending on whichever variables exist in the developer's shell
- Changing `os.environ` without automatic cleanup
- Reusing a cached settings object between test cases
- Testing only valid inputs and defaults
- Printing revealed secrets in assertions or diagnostic output

### Best Practices

- Clear every application-owned variable before each test.
- Disable dotenv loading when a test only needs process variables or defaults.
- Use temporary files for dotenv scenarios.
- Verify environment variables take precedence over file values.
- Assert validation errors identify the affected field.
- Exercise secret representations without emitting revealed values.
- Confirm repeated loads are independent and order-insensitive.

## Structured Logging Modes and Ownership

### Simple Explanation

Structured logging represents each event as named data instead of assembling
an unstructured sentence. The same event can be rendered for a person at a
terminal or as JSON for a log-processing system.

### Why It Exists

Consistent fields make production logs searchable and machine-readable.
Explicit logger ownership also prevents repeated setup or embedded libraries
from duplicating output and disrupting unrelated logging systems.

### Professional Use

Applications configure logging at their startup boundary, emit records beneath
an owned logger namespace, and send container-friendly output to standard
output. Local renderers favor readability, while production renderers favor
stable structured data.

### Common Mistakes

- Adding a new handler every time configuration runs
- Configuring logging as an import side effect
- Replacing the root logger inside reusable infrastructure
- Sending human-readable colors into machine log collectors
- Building unrelated pipelines for structured and standard-library records
- Assuming a log level changes records that were already created

### Best Practices

- Configure logging explicitly during application startup.
- Give the application a named logger hierarchy it owns.
- Share processors between structured and standard-library records.
- Emit UTC timestamps and normalized level names.
- Write service logs to standard output.
- Replace owned handlers during reconfiguration.
- Test the rendered output and repeated-configuration behavior.

## Contextual Logging and Redaction Boundaries

### Simple Explanation

Contextual logging attaches fields such as a request identifier to every event
created during one unit of work. Redaction replaces values under sensitive
field names before a renderer converts the event to text or JSON.

### Why It Exists

Context connects related events during debugging, while redaction reduces the
risk of credentials reaching log storage. Async-aware context prevents one
concurrent request from using another request's identifiers.

### Professional Use

Applications bind context at a request, job, or command boundary and clear it
when that work finishes. A shared processor enforces the same field policy for
local output, production JSON, and standard-library records.

### Common Mistakes

- Storing request context in one mutable global dictionary
- Forgetting to clear context at the end of a unit of work
- Redacting only the top level of nested payloads
- Applying different security rules to different renderers
- Removing safe metrics such as `token_count` through broad substring matching
- Interpolating credentials into free-form event messages
- Assuming key-based redaction can recognize an unlabeled secret value

### Best Practices

- Use context variables for concurrent or asynchronous work.
- Bind context at entry boundaries and clear it at exit boundaries.
- Prefer named structured fields over interpolated messages.
- Normalize field names before applying a documented policy.
- Redact recursively before rendering.
- Apply one processor to every supported logging path.
- Test with dummy values and assert they never reach rendered output.

## Public Errors and Internal Diagnostics

### Simple Explanation

An application error can carry two different kinds of information: a stable,
safe explanation for a caller and diagnostic information for trusted code.
Keeping them separate prevents internal implementation details from becoming
part of a public response by accident.

### Why It Exists

Raw exceptions may contain file paths, dependency names, query fragments, or
other operational details. Stable error codes let callers respond consistently
without depending on changing diagnostic text.

### Professional Use

Application layers raise framework-independent errors. Boundary adapters map
those errors to HTTP responses, command exit codes, job states, or other
transport-specific results. Low-level exceptions remain connected through
exception chaining for diagnosis.

### Common Mistakes

- Returning `str()` from an arbitrary exception to a user
- Allowing each error instance to invent a new public message
- Adding HTTP status codes to reusable application errors
- Dropping the original exception instead of chaining it
- Logging internal diagnostics without considering sensitive data
- Treating an internal-detail field as a safe place for credentials

### Best Practices

- Use fixed public messages and stable machine-readable codes.
- Keep internal diagnostics out of exception arguments and public payloads.
- Catch expected failures through one shared base type.
- Preserve root causes with `raise ... from error`.
- Translate errors only at the relevant system boundary.
- Test strings, representations, serialization, logging, and chaining.

## ASGI Application Factories and Runtime Entry Points

### Simple Explanation

An application factory is a function that builds and returns a new web
application. A runtime entry point is the importable application object an ASGI
server uses to start serving requests.

### Why It Exists

Separating construction from runtime exposure makes startup dependencies
visible and replaceable. Tests can build an application with controlled
settings, while Uvicorn still receives the simple module-level object it
expects.

### Professional Use

Services commonly perform composition in a factory: load validated settings,
configure infrastructure, create the framework application, and attach shared
resources. A small runtime module calls that factory once and gives deployment
tools a stable import path.

### Common Mistakes

- Loading configuration in every module that needs it
- Hiding one cached settings singleton behind imports
- Putting routes, business logic, and server launch code in one file
- Enabling framework debug output in a production-capable foundation
- Hardcoding package metadata in multiple places
- Testing only the module-level application and not the factory branches

### Best Practices

- Accept validated dependencies explicitly when practical.
- Keep the runtime module thin and predictable.
- Derive application metadata from package metadata.
- Use application state only for application-lifetime resources.
- Keep debug behavior secure by default.
- Test both injected and default construction paths.

## Typed Liveness Endpoints

### Simple Explanation

A liveness endpoint is a small HTTP route that confirms a service process is
running and able to answer requests. A typed response model fixes the shape and
allowed values of that answer.

### Why It Exists

Operators and automated systems need a cheap way to distinguish a responsive
service from a stopped or stuck process. A stable schema also makes the health
contract visible in generated API documentation.

### Professional Use

Load balancers, container runtimes, deployment systems, and monitoring tools
call health endpoints to observe service state. Liveness is normally kept
simple so it does not fail merely because an optional downstream service is
temporarily unavailable.

### Common Mistakes

- Mixing liveness with expensive dependency checks
- Returning an untyped, changing payload
- Including secrets or internal diagnostics in health data
- Adding business behavior to an operational endpoint
- Treating HTTP 200 alone as proof that every dependency is ready
- Forgetting to verify the documented response schema

### Best Practices

- Keep liveness checks fast and deterministic.
- Return a small, stable, typed response.
- Use readiness checks separately when real dependencies exist.
- Avoid exposing configuration or environment details.
- Test the status code, media type, body, and API schema.

## Error Translation at System Boundaries

### Simple Explanation

An error adapter converts an application failure into the language of the
system exposing it. For an HTTP API, that language consists of a status code
and a response body.

### Why It Exists

Application code should not depend on one delivery mechanism, while clients
still need predictable transport behavior. The adapter provides that mapping
without making reusable errors aware of FastAPI or HTTP.

### Professional Use

Services map domain or application failures at their outer boundary. Expected
failures receive deliberate client-visible contracts, while unexpected
failures receive a generic response and remain available only through trusted
diagnostic channels.

### Common Mistakes

- Putting HTTP status codes on framework-independent errors
- Returning `str(exception)` to an external caller
- Treating every application failure as the same client error
- Exposing stack traces when framework debug mode is enabled
- Replacing useful framework validation behavior without a requirement
- Adding failure-simulation routes to the production application

### Best Practices

- Map each expected error category explicitly.
- Reuse stable, reviewed public error data.
- Return one fixed response for unexpected failures.
- Keep internal details and tracebacks outside response bodies.
- Test through the real framework boundary with exception propagation disabled.
- Build failure routes only on isolated test applications.

## Secure and Cache-Efficient Container Images

### Simple Explanation

A container image packages an application and its runtime files into immutable
layers. A multi-stage build uses one temporary environment to assemble the
application and a smaller final environment to run it.

### Why It Exists

Copying an entire development repository into one image can include secrets,
tools, and files the service never needs. Poorly ordered layers also reinstall
dependencies whenever application source changes.

### Professional Use

Production services use narrow build contexts, deterministic dependency
installation, non-root users, and direct process startup. Build systems reuse
unchanged layers to make frequent source-only builds faster.

### Common Mistakes

- Sending `.env`, `.git`, or local virtual environments to the builder
- Installing test and formatting tools in the runtime image
- Copying source before resolving dependencies and defeating the cache
- Running the service as root
- Using shell-form commands that interfere with signal delivery
- Installing an operating-system HTTP client only for health checks
- Baking environment-specific configuration into image layers

### Best Practices

- Deny the build context by default and allow only required inputs.
- Separate dependency and application installation layers.
- Enforce the committed lockfile during image construction.
- Use build-cache mounts without copying caches into the final image.
- Install the project non-editably for an immutable runtime layout.
- Copy only runtime artifacts into the final stage.
- Use a fixed unprivileged identity and exec-form startup.
- Supply configuration at container runtime.

## Secure Local Orchestration with Compose

### Simple Explanation

Compose stores the instructions for building, starting, checking, and stopping
one or more containers. It replaces a long collection of repeated command-line
options with one reviewed configuration file.

### Why It Exists

Manual container commands are easy to mistype and may omit a port, setting, or
security rule. A committed Compose file gives every developer the same local
runtime behavior.

### Professional Use

Teams use Compose for repeatable local service topologies and lifecycle
commands. Production-like image behavior can be preserved while local settings
remain externally configurable.

### Common Mistakes

- Publishing development services on every network interface
- Running as root even when the image defines a non-root user
- Mounting source over an immutable production package
- Giving containers capabilities they do not need
- Making the full filesystem writable by default
- Passing an entire dotenv file when only a few settings are required
- Assuming service startup means the application is healthy

### Best Practices

- Bind local-only services to `127.0.0.1`.
- Keep one clear service name and lifecycle.
- Wait for a real health check before treating startup as successful.
- Make runtime configuration explicit and overridable.
- Reinforce user, filesystem, capability, and privilege boundaries.
- Use temporary filesystems only for paths that genuinely need writes.
- Tear down containers and networks after local work.

## Container Smoke Tests and Cleanup

### Simple Explanation

A smoke test performs a short trip through the most important parts of a
running system. For Forge, it proves that the image can build, start securely,
answer a request, receive settings, and shut down cleanly.

### Why It Exists

Unit tests cannot prove that a container definition, runtime user, port,
health check, and orchestration file work together. A repeatable smoke test
finds packaging and operational mistakes before deployment.

### Professional Use

Teams run smoke tests locally and in delivery pipelines after producing a
deployable artifact. Tests use isolated resource names, emit useful diagnostics
on failure, and clean up whether they pass, fail, or are interrupted.

### Common Mistakes

- Checking only that a container process started
- Trusting a health status without calling the public endpoint
- Leaving failed containers and networks behind
- Hiding service logs when an assertion fails
- Depending on a developer's uncontrolled environment values
- Reusing resource names that interfere with normal local services
- Deleting the built image needed for later inspection

### Best Practices

- Use strict shell error handling and explicit assertions.
- Validate prerequisites before creating resources.
- Give test resources an isolated project name.
- Supply deterministic, non-secret settings.
- Test behavior and security properties through the running container.
- Print logs only when they aid diagnosis.
- Register cleanup before starting resources.
- Preserve the test's original exit code during cleanup.

## Least-Privilege and Immutable CI Workflows

### Simple Explanation

A CI workflow is a robot that follows instructions inside GitHub. The robot
should receive only the keys it needs, and every borrowed tool should point to
one exact, reviewed version.

### Why It Exists

Workflow jobs execute repository code automatically. Explicit read-only
permissions reduce the damage a faulty or compromised step could cause, while
full commit-SHA action pins prevent a tag from silently selecting different
code on a later run.

### Professional Use

Teams treat workflow files as production code. They minimize token permissions,
pin external actions immutably, limit execution time, avoid retaining
credentials, and cancel obsolete runs to protect both repositories and CI
capacity.

### Common Mistakes

- Accepting broad default token permissions
- Giving write access to a read-only quality job
- Pinning actions only to moving tags such as `v7`
- Persisting credentials when later steps do not need Git authentication
- Omitting timeouts from jobs that can stall
- Spending runner time on commits superseded by newer pushes

### Best Practices

- Declare workflow permissions explicitly.
- Add permissions only when a step proves it needs them.
- Pin every external action to a full commit SHA.
- Preserve the human-readable release tag in an adjacent comment.
- Disable persisted checkout credentials for read-only jobs.
- Use fixed runner labels, timeouts, and concurrency controls.
- Review action upgrades as dependency changes.

## Frozen CI Environments and Safe Dependency Caching

### Simple Explanation

The lockfile is a shopping list with exact items. CI follows that list without
changing it, while its cache is only a pantry of reusable packages that can be
thrown away and rebuilt at any time.

### Why It Exists

Using the latest available tools or allowing CI to rewrite dependency choices
can make a passing job impossible to reproduce. Caching a whole virtual
environment creates another hidden source of truth. Frozen synchronization
keeps correctness in versioned files while an artifact cache improves speed.

### Professional Use

Teams pin runtimes and package managers, install from committed lockfiles, and
cache downloadable or buildable artifacts using keys derived from dependency
inputs. CI environments themselves remain ephemeral and reconstructible.

### Common Mistakes

- Installing whichever Python or package-manager version is newest
- Updating the lockfile inside a verification job
- Treating a restored virtual environment as the source of truth
- Using cache keys unrelated to dependency inputs
- Assuming a cache hit proves the environment is correct
- Making builds fail merely because a disposable cache is missing

### Best Practices

- Pin the interpreter and dependency-management tool.
- Commit the lockfile and synchronize it in frozen mode.
- Cache artifacts rather than complete environments.
- Derive cache invalidation from the lockfile.
- Keep cache behavior aware of sensitive workflow event types.
- Prune CI caches before saving when supported.
- Design every job to succeed from an empty cache.

## Local and CI Quality-Gate Parity

### Simple Explanation

Developers and GitHub should use the same checklist. If both run the same
commands, a green check on a laptop means the GitHub robot is likely to agree.

### Why It Exists

Special CI-only commands create two definitions of correctness and make
failures harder to reproduce. Exact command parity turns CI failures into local
problems that can be diagnosed before another push.

### Professional Use

Teams keep tool configuration in versioned project files and give each CI gate
its own named step. Pull requests expose the failing category immediately,
while developers can copy the same command into their terminal.

### Common Mistakes

- Combining every check into one opaque shell command
- Running different options locally and in CI
- Defining coverage thresholds only in workflow YAML
- Skipping a failing gate instead of fixing its cause
- Treating a green dependency-install step as proof that code is correct
- Claiming CI works before observing a real hosted run

### Best Practices

- Use one clearly named workflow step per quality category.
- Keep shared tool behavior in `pyproject.toml`.
- Run the exact local commands in CI.
- Stop on the first failing command and preserve its output.
- Reproduce failures from a frozen environment.
- Require hosted-run evidence before declaring CI complete.

## Task-Oriented Operational Documentation

### Simple Explanation

Good documentation is a map for someone who was not in the room when the
project was built. It tells them what they need, what to type, what success
looks like, and what to check when something goes wrong.

### Why It Exists

Code can be correct while the project remains unusable. Missing prerequisites,
unstated expected results, and vague troubleshooting force users to reverse-
engineer decisions that the repository already knows.

### Professional Use

Teams organize operating guides around user tasks: install, configure, run,
test, observe, stop, and diagnose. Commands are copied from the real workflow,
claims are tied to evidence, and incomplete future work is not presented as a
current capability.

### Common Mistakes

- Listing commands without prerequisites or expected results
- Requiring environment activation when the package tool can run commands
  directly
- Mixing focused tests with the authoritative coverage gate
- Describing intended configuration values instead of implemented values
- Offering generic troubleshooting that cannot be acted on
- Claiming portability or setup speed before testing it
- Letting the repository map drift behind the actual tree

### Best Practices

- Lead with the shortest verified path to a successful result.
- Separate required tools from feature-specific tools.
- Explain how to stop and clean up long-running resources.
- Keep local and CI commands identical.
- State expected outputs and accepted configuration values.
- Connect common symptoms to concrete diagnostic commands.
- Audit documentation against code and configuration before publishing it.

## Architecture Documentation and Decision Audits

### Simple Explanation

An architecture overview is a map of the system today. A decision record is the
notes explaining why the builders chose those roads instead of other roads.

### Why It Exists

Source files reveal implementation details one at a time, but they do not show
the system boundary, dependency direction, execution environments, or intended
extension points. Decision records preserve tradeoffs that code alone cannot
explain.

### Professional Use

Teams document current structure separately from historical decisions. They
audit both against implementation, link each decision for navigation, correct
factual errors transparently, and add superseding records when direction
changes.

### Common Mistakes

- Documenting an aspirational architecture as though it already exists
- Listing components without showing dependency direction
- Hiding operational and security boundaries from the architecture view
- Rewriting old tradeoffs when a decision changes
- Adding an ADR for every minor edit
- Repeating an incorrect tool claim across multiple documents
- Mixing current limitations with promised future capabilities

### Best Practices

- Start with purpose, scope, and explicit exclusions.
- Map modules to one clear responsibility each.
- Document startup, request, failure, and deployment flows.
- Connect validation layers to what they prove and cannot prove.
- Treat security controls and limitations as first-class architecture.
- Index ADRs and keep their status visible.
- Verify factual tool semantics against primary documentation.

## Clean-Room Reuse Validation

### Simple Explanation

A clean-room trial pretends the project has arrived on a new desk. Old virtual
environments, Git history, secret files, and generated caches are removed so
the instructions—not hidden leftovers—must make the project work.

### Why It Exists

Passing checks in the original workspace can hide undeclared dependencies and
stale state. A timed isolated trial turns “easy to reuse” from an opinion into a
measured claim with visible conditions and limitations.

### Professional Use

Teams validate templates and starter kits from committed snapshots in temporary
directories. They define a milestone, measure wall-clock time, use isolated
dependency state, run the documented acceptance path, record environmental
advantages, and delete temporary resources afterward.

### Common Mistakes

- Copying the existing `.venv` into the trial
- Including uncommitted files that users cannot obtain
- Calling a warm dependency cache a cold install
- Reporting summed command time as though it were end-to-end elapsed time
- Ignoring Git-history dependence
- Hiding friction or workarounds from the final report
- Claiming one host proves universal portability or timing
- Leaving temporary directories, containers, or networks behind

### Best Practices

- Export only committed files into a unique temporary path.
- Verify forbidden local state is absent before starting.
- Define the timed success milestone before running the trial.
- Record both wall-clock and important command-level timings.
- Separate prerequisite caches from deliberately isolated caches.
- Continue beyond startup through quality and container checks.
- State exactly what the evidence proves and does not prove.
- Clean up explicit temporary targets and verify their removal.

## Graduation Validation as Evidence

### Simple Explanation

A final review is like checking every part of a finished bicycle before calling
it ready: the brakes, wheels, frame, and instructions must all work together.
One successful test cannot stand in for the rest of the checklist.

### Why It Exists

Individual features can pass when they are built while the surrounding machine
changes later. A graduation validation reruns the supported workflows from one
identified source commit and separates product failures from host, network, or
tooling friction.

### Professional Use

Teams preserve commands, versions, outputs, retries, and cleanup evidence in a
review record. They explain environmental failures instead of hiding them and
rerun the unchanged acceptance check after the dependency becomes available.

### Common Mistakes

- Treating a tool startup failure as proof that application code is broken
- Omitting the source commit or host conditions from the evidence
- Recording only the successful retry and hiding the initial failure
- Changing a check merely to make the final report green
- Assuming a unit-test pass proves HTTP, container, or clean-room behavior
- Leaving temporary environments or container resources after validation

### Best Practices

- Validate one identified source state across every supported boundary.
- Preserve exact expected outputs, counts, versions, and coverage results.
- Diagnose environmental failures before modifying project code.
- Allow a bounded retry only after the failed external dependency is understood.
- Keep unresolved findings visible for the engineering-readiness review.
- Require the final pull request to produce fresh hosted CI evidence.

## Engineering Readiness Reviews and Finding Classification

### Simple Explanation

A test answers whether one expected behavior works. A readiness review asks a
bigger question: whether the whole project is understandable, safe enough for
its stated job, honest about its limits, and ready for someone else to use.

### Why It Exists

Green checks can coexist with unclear boundaries, hidden security assumptions,
mutable build inputs, inaccurate instructions, or unsupported claims. A final
audit connects implementation evidence to architecture and operating promises.

### Professional Use

Teams inspect code, configuration, artifacts, workflows, documentation, and
history together. They classify findings before acting so a real defect is not
minimized and an optional enhancement is not allowed to derail delivery.

### Common Mistakes

- Treating every missing enterprise feature as a release-blocking defect
- Treating every passing test as proof that security and documentation are done
- Hiding a limitation because a workaround exists
- Mixing future improvements into the audit implementation
- Claiming that version tags provide the immutability of content digests
- Confusing safe client errors with sufficient internal diagnostics

### Best Practices

- Compare implemented dependency direction with the architecture diagram.
- Trace secrets through configuration, logging, errors, Git, and artifacts.
- Check both positive controls and explicitly unsupported capabilities.
- Classify each finding as a defect, known limitation, or deferred enhancement.
- Record why a limitation does or does not block the stated use case.
- Keep evidence-based future work separate from the completed scope.

## Evidence-Based Portfolio Claims

### Simple Explanation

A portfolio claim is like a label on a science project: it should say exactly
what was built and measured, not what might be possible someday.

### Why It Exists

Strong engineering work can lose credibility when a resume, demo, or interview
turns a local test into a universal guarantee. Evidence boundaries make a claim
both more trustworthy and easier to defend under detailed questions.

### Professional Use

Teams connect public claims to source commits, automated checks, measured
environments, and documented limitations. They distinguish a tested control
from a deployed service and a reusable foundation from a completed product.

### Common Mistakes

- Calling a local container image a production deployment
- Presenting one host's timing as a universal performance guarantee
- Treating 100% coverage as proof that no bugs or security issues exist
- Listing deferred authentication, observability, or AI integration as current
  features
- Hiding known limitations during a demo or interview
- Memorizing tool names without understanding their separate responsibilities

### Best Practices

- Preserve exact counts, versions, platforms, commands, and observed results.
- State the scope and exclusions before presenting technical depth.
- Pair every impressive metric with what it does and does not prove.
- Use limitations to demonstrate judgment rather than disguising them.
- Separate foundation improvements from derivative product features.
- Require the project owner to explain the architecture and dependencies in
  their own words before claiming graduation.
