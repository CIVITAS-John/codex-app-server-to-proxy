# Repository guide

This guide is for contributors to `codex-openai-proxy`. User installation, API behavior, and `x_codex` extensions belong in the [root README](../README.md). Runtime design lives in [architecture](architecture.md), [continuation](continuation.md), and [compatibility](compatibility.md); release gates live in the [release checklist](../RELEASE.md).

## Requirements

- Node.js 20 or newer; Node.js 24 is the primary supported LTS
- npm
- A ChatGPT login only for opt-in live tests

Install dependencies and run the complete offline gate:

```sh
npm install
npm run check
```

## Source layout

The maintained TypeScript modules are grouped by domain so the public HTTP contract remains separate from app-server details:

| Path | Responsibility |
| --- | --- |
| `src/bin.ts` | Root executable shim that preserves the published `dist/bin.js` entry point |
| `src/cli/` | CLI lifecycle, authentication, app-server recovery, and shutdown |
| `src/core/` | CLI configuration, loopback/path validation, and structured logging |
| `src/app-server/` | Child-process ownership, authentication flows, and JSON-RPC transport |
| `src/http/` | HTTP routing, Chat Completions translation, SSE output, and OpenAI-shaped errors |
| `src/continuation/` | Durable response mapping, pending tool coordination, and continuation validation |

`test/` mirrors the maintained source domains under `test/cli/`, `test/core/`, `test/app-server/`, `test/http/`, and `test/continuation/`. Cross-domain protocol contract and offline spike coverage lives under `test/contract/` and `test/spike/`. Shared fake backends, repository-path helpers, and typed protocol fixture builders live under `test/support/`.

The offline Vitest setup mocks the idle-usage grace to zero so ordinary requests do not spend five seconds waiting. Delayed-wire integration cases opt into a short local window. Clock-driven execution tests load the production duration and advance fake timers to verify late corrections, repeated idle notifications, the terminal backstop, and aborts. The live configuration and built CLI retain the production timing; do not raise offline test timeouts to accommodate the grace period.

`protocol/` contains the generated app-server protocol structures consumed by maintained code and tests. The exact `@openai/codex` dependency in `package.json` is the single version source for default runtime startup, generation, and the checked-in contract metadata. Runtime startup and generation invoke the package-owned JavaScript entry point through the current Node.js executable so it works consistently across supported operating systems; an explicit override remains a directly spawned host executable. Regenerate the artifacts with `npm run generate:protocol` after changing that pin; the command rejects an install/version mismatch, recreates both generated trees, and updates `protocol/VERSION.json`. Do not hand-edit generated output. `npm run check:protocol` seeds and regenerates a temporary protocol root, then compares every generated file and `VERSION.json` with the checked-in tree, so required CI detects removed, added, or changed artifacts without rewriting the workspace or using the network.

`docs/codex-app-server.md` is a checked-in upstream protocol reference. [Architecture](architecture.md), [continuation](continuation.md), and [compatibility](compatibility.md) describe proxy-owned decisions.

## Development commands

| Command | Purpose |
| --- | --- |
| `npm start` | Build and run the local proxy |
| `npm run build` | Compile strict TypeScript |
| `npm test` | Build, type-check tests, and run deterministic offline tests |
| `npm run check` | Check formatting, lint, build, and offline tests |
| `npm run format` | Apply Prettier formatting |
| `npm run generate:protocol` | Refresh generated app-server protocol structures |
| `npm run check:protocol` | Regenerate in a temporary root and reject checked-in protocol drift |
| `npm run update:codex` | Attempt an upstream Codex update and run offline compatibility gates |
| `npm run update:codex -- --check` | Repeat upgrade validation after agent repairs without reinstalling |
| `npm run models:live` | List the authenticated live Codex model catalog without starting a model turn |
| `npm run test:live` | Run the opt-in live contract suite |

The default local test command excludes `*.live.test.ts`, never makes a model call, and enables V8 coverage for maintained `src/` code. Generated protocol files, tests, and the executable shim do not inflate thresholds. Property tests use seed `17072026`, bounded run counts, and checked-in minimal regression examples under `protocol/fixtures/property-regressions.json`.

The protocol cleanliness check seeds a temporary protocol root, regenerates there with the package-owned executable and version pin, compares the complete file set and contents, and removes the temporary root in a `finally` path. It never rewrites checked-in artifacts; `npm run generate:protocol` remains the explicit mutating command.

From a repository checkout, `npm run models:live` lists full app-server model metadata without starting a model turn; add `-- --include-hidden` for hidden entries or `-- --json` for complete metadata. App-server can return bundled models when the remote catalog is unavailable, so a displayed slug alone does not prove account access. The [README](../README.md#whats-supported) owns the public `GET /v1/models` behavior, and [compatibility](compatibility.md#temporary-model-catalog-override) explains startup catalog refresh.

## Updating upstream Codex

Use the repository-local `$update-codex` skill (`.agents/skills/update-codex/SKILL.md`) to update the pin and handle compatibility repairs. Its automated first attempt is:

```sh
npm run update:codex
```

This resolves the npm `latest` release to an exact version; pass `-- <exact-version>` to choose a target. The command requires clean package manifests, generated protocol trees, and `protocol/VERSION.json`, installs with dependency lifecycle scripts disabled, regenerates the contract, and runs formatting, lint, protocol drift, offline tests, and packed-CLI checks. It makes zero live model calls. Installation requires registry access; all subsequent gates are offline.

Failures return a nonzero exit code and leave the attempted update available for agent inspection. The script does not launch an agent: invoke `$update-codex` to diagnose and repair compatibility, then run `npm run update:codex -- --check` to repeat validation without reinstalling or regenerating the working tree. Installation or generation failures stop immediately; independent validation gates all run even if one fails.

Even a green run requires review of upstream protocol changes, policy behavior, existing proxy homes and continuation stores, and the version-specific Responses Lite workaround. Record the decision and persistence consequence in [compatibility](compatibility.md) and update current-version documentation before release. The normal pull-request OS matrix remains required; live verification is a separate opt-in below.

## Continuous integration

Required CI runs `npm ci`, then the full `npm run check` on Linux and `npm test` on macOS and Windows. Formatting, linting, and protocol regeneration produce platform-independent results, so they are gated once rather than three times; every platform still builds, type-checks, runs the whole offline suite, and tests the packed CLI. Linux, macOS, and Windows all exercise the primary Node.js 24 LTS. Node.js 20 is the minimum supported line; the `engines` range accepts newer majors, and matrix lines are added as they are validated.

CI sets `CODEX_TEST_COVERAGE` explicitly. The primary Node.js 24 Linux job alone runs coverage and its floors and publishes the offline `coverage/` directory; the other operating-system and Node.js compatibility jobs run the same tests without redundant instrumentation. Omitting the variable locally keeps coverage enabled. Coverage is limited to maintained source. Pull requests never run the live suite.

The recorded floors describe a complete offline run, so they are enforced only where one is possible. Windows skips the POSIX-only fixture, permission, and executable suites and therefore reports coverage without enforcing the floors; `npm run check` is expected to pass there. Treat the Linux coverage job as the authoritative gate.

## Live contract tests

The dedicated system-prompt contract checks aggregate and SSE responses to a system-only random nonce with conflicting user input. It disables execution environments, web search, and subagents, uses only `gpt-6-luna`, and has its own two-response ceiling:

```sh
npm run test:live -- test/contract/system-prompt.live.test.ts
```

The core contract below retains its separate 32-response ceiling. Running all live files now permits at most 34 responses in total (32 core plus two system-prompt responses). The system-prompt cases also run against the deterministic fake in the default offline suite.

All model-reaching requests in the shared contract explicitly send `reasoning_effort: "high"`, including initial turns, tool continuations, filesystem corrections, and system-prompt checks. The offline fake contract uses the same setting. This replaces mixed or omitted effort settings for consistent usage diagnostics; the response-count budgets are unchanged, but token consumption can change.

Each completed live Chat Completions request prints one `[live] usage` line from the proxy's HTTP response, before scenario assertions. It includes the request number within that backend's contract, JSON/SSE format, input, output, cached input, reasoning, and total tokens. SSE reporting selects the final usage object regardless of its chunk position. Missing or invalid counters print `unreported`; an exact zero prints `0`. Cached input is a subset of input, and reasoning is a subset of output: do not add either detail to the total.

Companion `[live] usage-evidence` lines use the same request number and show:

- The proxy's selected `source`: `raw_response`, `thread_token_usage`, or `none`.
- Requested reasoning effort (`omitted` when absent), thread effort returned by `thread/start` or `thread/resume`, and effective effort. `effort_evidence=turn_override` means the effort sent in `turn/start`; `thread_response` means the returned thread setting. This is configuration evidence, not provider confirmation. Unknown effort stays `unreported`.
- Each root-turn raw completion and its deduplicated sum, followed by `http_comparison` and `reasoning_comparison`: `match`, `mismatch`, or `unavailable`. The latter does not imply agreement. No partial sum is compared when the 128-event capture cap is exceeded or a raw completion lacks an identifier.
- The final thread `last` and cumulative `total` snapshots, plus counts of updates, duplicates, excluded events, and dropped events. Thread totals include earlier requests; they are not directly comparable to one HTTP response. Child and unrelated-turn events are excluded from the raw sum.

For example, positive `raw_sum` reasoning with HTTP zero produces `reasoning_comparison=mismatch`. Check `source` and `thread_last`/`thread_total` to see whether a later thread update supplied zero. Matching zeros establish agreement with the observed app-server counts, not independently verified provider billing. These diagnostics do not assert that reasoning must be positive or fail tests on a mismatch.

Evidence collection observes existing RPCs and the proxy's final usage-selection log; it adds no RPCs or model calls and changes no HTTP fields or accounting rules. It verifies the HTTP request ID before reporting correlated evidence, and resets between serial requests and backend restarts. These are proxy request counts, not complete child-agent cost accounting or monetary estimates. Incomplete or malformed responses print a bounded unavailable reason, and HTTP failures have no usage line. Reporting prints no response content or identifiers, and default offline contracts remain quiet.

The live suite runs serially with only `gpt-6-luna`, caps captured diagnostics, and remains excluded from default tests. In addition to role-history, dynamic-tool, restart (the restart step expects fresh fallback with delivered tool batches), and disabled-capability coverage, its opt-in scenarios exercise a platform-neutral `workspace-write` flow that reads a random fixture through `commandExecution`, writes the same nonce through `fileChange`/`apply_patch`, and verifies the file on disk; a live `webSearch` turn with filesystem and agents unavailable; and exactly one spawned child that returns a nonce to its parent. Child completion is proven by a nonce-bearing `agentsStates` entry or completed `subAgentActivity` plus the exact nonce in that child's completed thread history (read without starting model work). The child scenario supplies explicit system instructions requiring the spawn and reports bounded call counts if that assertion fails. If the filesystem turn stops after its successful read without attempting the required write, the test permits one corrective continuation and combines both turns' lifecycle evidence; the suite-wide response ceiling includes that correction. The file/web app-server starts with subagents disabled; the separate spawn app-server starts with them explicitly enabled. This process-level separation proves filesystem access does not imply spawning and adds no per-request `x_codex` multi-agent field.

The core contract's hard cost guard is 32 distinct upstream model responses, deduplicated by `(threadId, responseId)` from `rawResponse/completed` across parent and child threads and retained across app-server restarts and both live backends. Here, the provider is the upstream model service used by app-server; one proxy-issued `turn/start` can produce several of these responses around tool calls, and child threads produce their own. The guard interrupts further work at the limit. A spawn run fails rather than undercounting if the app-server does not expose the child thread's raw completion. No expected normal count is stated until an authorized live calibration records one.

At the response limit, the guard lets a root turn with a final answer and no outstanding tool work finish normally. Codex's `configuration_update` item records the selected reasoning effort and does not count as tool work. Tool calls, unknown raw item kinds, and child work still trigger the interrupt at the limit.

```sh
npm run test:live
```

Running that dedicated command is the explicit local opt-in. It uses an existing ChatGPT login when available and otherwise preserves the normal interactive login fallback in a TTY. The default executable is owned by the pinned npm package. Set `CODEX_PATH` only for an explicit override; it must report the exact pinned contract version.

The checked-in online workflow is manual, serial, protected by the `codex-live-tests` GitHub environment, and fails before dependency installation when `CODEX_ACCESS_TOKEN` is absent. Headless CI suppresses device-code URLs and one-time codes; credentials are never printed. The workflow is optional and never a required pull-request or release gate. Before either live path, state the `gpt-6-luna` model and the selected budget: two responses for the system-prompt file, 32 for the core contract, or 34 for all live files; record the normal count only after live calibration.

Transport framing, malformed-frame handling, process failures, and other fault injection remain fake-only because a live app-server cannot provide those cases deterministically.

## Documentation ownership

Keep documentation aligned with its audience:

- Describe installation, OpenAI compatibility, observable behavior, and `x_codex` extensions in `README.md`.
- Record architecture, repository layout, contributor workflows, and testing details under `docs/`.
- Record current runtime decisions in [architecture](architecture.md) and [continuation](continuation.md), upstream compatibility decisions in [compatibility](compatibility.md), and release gates in the [release checklist](../RELEASE.md).

When a design decision changes, update its topic page and any user-facing contract it affects. Label `previous_response_id`, reasoning deltas, and internal tool-result deltas as nonstandard extensions; only namespaced controls and metadata live under `x_codex`.
