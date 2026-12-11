# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository. It defines repo-wide, tool-agnostic expectations for agents contributing to `litellm-connector-copilot`.

> This is the single source of truth for agent behavior. Any tool-specific instruction files should **reference** this file and avoid duplicating it.

## Project Overview

`litellm-connector-copilot` is a VS Code extension that integrates a LiteLLM proxy into VS Code's Language Model APIs. It exposes the proxy's models as user-selectable chat models for GitHub Copilot Chat, streams chat responses and tool calls, and reports per-model pricing and estimated request costs. The codebase is TypeScript, bundled with esbuild, and targets the VS Code 1.125 Language Model API surface with per-group provider configuration.

## Prerequisites

- Node.js and npm. No Node version is pinned in the manifest.
- Run `npm ci`, not `npm install`: `npm ci` installs the committed `package-lock.json` exactly and never rewrites it, so the versions that produce the shipped `.vsix` stay pinned. Both run `npm run download-api` afterwards, which refreshes `src/vscode.d.ts` and the `src/vscode.proposed.*.d.ts` files from `@vscode/dts`. That download needs network access to `microsoft/vscode`. A proposal that only switches on a `package.json` capability has no typings, so the script lists it in `CAPABILITY_ONLY_PROPOSALS` and skips it. Any other proposal without typings on VS Code `main` fails the install, because the manifest then names a proposal that VS Code does not have.
- VS Code 1.125 or newer (`engines.vscode` is `^1.125.0`). `README.md` records the releases verified against the connector under the `Supported VS Code versions` heading.
- A LiteLLM proxy (or compatible OpenAI-like gateway) exposing `/chat/completions`, `/completions`, or `/responses` endpoints, with a base URL and API key.
- GitHub Copilot Chat, which hosts the chat models this extension provides.

## Core Philosophy

### Trade-off Priority (when conflicts arise)

1. **Correctness**: code does what it should
2. **Simplicity and readability**: code is easy to understand
3. **Testability**: code is easy to test
4. **Performance**: code is fast enough
5. **Abstraction and reuse**: code is DRY

### Ground Rules

- Read and understand existing code before modifying it.
- Treat the project's existing patterns and code as a starting point, not as evidence of correctness. Legacy code can carry bad practices, over-complex code, and code smells. If something looks wrong, speak up and write new code the right way (correct, secure, performant, readable, maintainable) instead of propagating the problem, even if that means departing from existing code.
- Isolate new code from legacy where possible, and never copy legacy code into new code without reviewing its quality.
- If a requirement is ambiguous, ask before writing code.
- Prefer incremental delivery. Core logic first, then edge cases, then refinements.
- Do not overengineer. Build for today's requirements, not hypothetical future ones.
- Do not break foundation code. Changes to widely-depended-on modules ripple into every dependent, so verify dependents before changing a shared field, method, or contract.

## Design Principles

### SOLID

| Principle | Rule | Common Mistake |
|-----------|------|----------------|
| **SRP** (Single Responsibility) | Each class/function/file has ONE reason to change. If you need "and" or "or" to describe it, split it. | Interpreting SRP as "one function per class." SRP means one *axis of change*. |
| **OCP** (Open/Closed) | Add new behavior by writing new code, not modifying existing code. Use polymorphism or strategy patterns where change is expected. | Over-engineering with premature abstractions. Apply OCP where you have *evidence* of changing requirements. |
| **LSP** (Liskov Substitution) | Subclasses must honor the contract of their parent. Prefer composition over inheritance when "is-a" is not strict. | Overriding a method to throw or do nothing. |
| **ISP** (Interface Segregation) | Define small, role-specific interfaces. Clients depend only on methods they use. | Creating one "service" interface stuffed with methods for many unrelated roles. |
| **DIP** (Dependency Inversion) | Depend on abstractions at module boundaries, not concrete implementations. | Confusing DIP with "just use dependency injection." DIP is about inverting the *direction of source-code dependency*. |

### DRY (Don't Repeat Yourself)

- Extract duplicated logic when the copies are the same business rule and the duplication already costs more than a shared implementation would.
- Single source of truth for configuration, constants, and schema definitions.
- **Prefer duplication over wrong abstraction.** Two pieces of code that look similar but serve different business purposes are NOT duplication, because merging them creates accidental coupling.
- "Wrong abstraction" means premature generalization, unclear purpose, or coupling unrelated concerns.
- Reusable by default: extract pure helpers and shared utilities instead of copy/paste.
- Avoid duplicate branches of logic when a shared helper, adapter, or base-class method can express the behavior once.

### KISS (Keep It Simple)

- Choose the simplest implementation that satisfies current requirements.
- Prefer simple, explicit code over cleverness.
- Prefer standard library solutions over custom implementations.
- A plain function call beats metaprogramming. A plain object beats a class when all you need is data grouping.
- Do not add design patterns, abstractions, or frameworks "just in case."

### YAGNI (You Aren't Gonna Need It)

- Implement features only when there is a concrete, current requirement.
- Do not build generic or extensible frameworks before you have at least two concrete use cases.
- Delete speculative code and unused feature flags regularly.
- Three similar lines of code is better than a premature abstraction.

## Code Quality

### Linting and Formatting

- We use **ESLint** for linting and **Prettier** for formatting. Match the existing TypeScript patterns and the repo's ESLint and Prettier configuration.
- After making changes, run `npm run lint` to lint and `npm run format` to check formatting. Use `npm run lint:fix` and `npm run format:fix` to autofix.
- Ensure all rules defined in the linter config (`eslint.config.*`) and the Prettier config are followed (e.g. standard line length, quotes, no unused imports).

#### Handling Linter Violations (Decision Tree)

When the linter reports a violation, follow this decision tree **in order**. Use the **least invasive** option that keeps the codebase correct and the rule meaningful. Do not jump straight to suppressing a rule. Always evaluate fixing or configuring it first.

1. **Fix the code** (preferred, almost always the right choice)
   - Resolve the underlying issue so the rule passes naturally.
   - Example: remove an unused import, rename a shadowed variable, simplify a complex conditional, add a type annotation.
   - This is the only option that improves the codebase.

2. **Configure the rule** (when the rule is valid but its default settings or thresholds do not fit the project). Tuning keeps the rule active while fitting the project's conventions.
   - Example tuning knobs: line length, complexity thresholds, quote style.
   - Add an inline comment in the config when the reason is not obvious from the setting name.

3. **Per-line suppression** (when the violation is a genuine, localized exception and fixing it would make the code worse).
   - Use the **specific rule name(s)**, never a blanket suppression:

     ```typescript
     const proposed = vscode.lm as any; // eslint-disable-next-line @typescript-eslint/no-explicit-any -- proposed-API shape is untyped in the current @vscode/dts snapshot
     ```

   - Add a brief reason explaining *why* the suppression is necessary.
   - Suppress only the offending rule(s), not everything on that line.
   - Valid reasons: false positive, a necessary inline pattern, or a framework or proposed-API quirk.

4. **Block-scope suppression** (when a contiguous block of lines legitimately violates a rule and per-line suppression would be noisy).
   - Wrap the block between disable and enable markers:

     ```typescript
     /* eslint-disable @stylistic/max-len -- generated data table with intentionally wide lines */
     const PAYLOAD_TABLE = [
       // ...
     ];
     /* eslint-enable @stylistic/max-len */
     ```

   - Use the specific rule name(s), and always re-enable on the other side. Never leave a rule disabled for the rest of the file.
   - Prefer this over per-line when the block spans more than ~3 lines, or the rule would be violated on every line of the block.

5. **Per-file ignore in the linter config** (when a whole file or directory legitimately violates the rule).
   - Scope the glob pattern as narrowly as possible (e.g. `src/test/**`, not `**/*.ts`).
   - Document *why* each rule is ignored for that path with an inline config comment.

6. **Global ignore of the rule** (last resort, only when the rule is incompatible with the project's conventions or produces widespread false positives).
   - Before adding it, confirm the rule is not catching real bugs across the codebase, and check that it is not already ignored.
   - Always add an inline comment explaining *why* it is disabled.

### Naming

- Use clear, meaningful, intention-revealing names. The name should answer *why* it exists and *what* it does.
- Functions start with a verb that names the action they perform.
- When a framework or convention dictates the name (interface implementations, overrides, event handlers, generated hooks), follow it.
- Classes are nouns: the type is a thing, and its functions are its behavior.
- Booleans read as a yes/no question to the reader. A prefix (`is`, `has`, `can`, `should`) works, and so does a plain adjective or past participle (`enabled`, `deprecated`) when the declaration or context makes the type clear. Prefer whichever form the surrounding code already uses, so related names stay consistent.
- No abbreviations unless universally understood (`id`, `url`, `api`).
- No generic names: `data`, `result`, `obj`, `thing`, `temp`, `misc`, `utils`.
- The joiners "and" or "or" in a unit's name signal that the unit may hold two responsibilities. Treat them as a reason to re-examine the unit, and usually to split it, not as words that must never appear. When the joined form is genuinely one domain concept, the name is fine.

### Strong Typing

- Use strong typing everywhere. Avoid `any`, `object`, or untyped escape hatches.
- Use typed parameters and return types for all public functions.
- Never cast to `any` just to make something compile.
- Tests must not use or target `any` as an item or constraint either. `any` leads to confusion and black-box type code. Use `unknown` plus narrowing, or a typed test seam, instead.

### Immutability

- Default to immutable. Use `const`, `readonly`, `ReadonlyArray`, and `ReadonlyMap`.
- Return new objects from transformation functions instead of mutating inputs.
- Never expose mutable internal collections. Return copies or read-only views.
- Mutable local variables inside a function are fine. The danger is mutable *shared state*.

### Early Returns and Guard Clauses

- Validate preconditions at the top of functions and return or throw early.
- Reduce nesting by inverting conditions and returning early.
- Keep the happy path at the lowest indentation level.

### No Magic Values

- Extract repeated numbers and strings to named constants.
- Use descriptive variable names instead of inline literals.

### Comments and Docstrings

- Do not comment obvious code. Prefer self-explanatory code through good naming. A comment that exists only to compensate for a poor name is a failure to express yourself in code.
- Comments explain **WHY**, never **WHAT**. Before writing a comment, ask whether removing it leaves the code harder to understand. If not, delete it.
- Document non-obvious code blocks, especially around request shaping, streaming, retries, and error handling. State the assumptions, invariants, and failure modes the next reader cannot infer from the code.
- **No black boxes**: if something just works, document *why* (assumptions, invariants, and failure modes).
- No section separator comments (`// ====== banners` between functions), since file structure already separates the sections.
- No commented-out code. Use version control.
- No TODO comments without ticket references (the referenced ticket must be findable by a cold reader).
- **Cold-reader oriented.** Every comment must make sense to a reader with no prior context. Do not reference internal plans, phases, iterations, decision tables, meetings, or documents the reader cannot find. If a design decision needs context, state the constraint itself.
- **No change narration.** Comments describe the current code, not how it got there. No "previously", "no longer", "was removed", "was refactored", "moved to", "used to". If a negative statement is genuinely needed for correctness (e.g. a guard that explicitly rejects an input), state the positive contract (what *is* required).
- **Describe the unit, not its sibling.** Do not write that code "mirrors", "reflects", or "matches" another module as a substitute for describing it. State each fact directly where it lives.
- **No unverified performance claims.** Do not write estimated timings in comments unless they were actually measured and the measurement is load-bearing for the design.

### Functions

- Keep functions short with a single level of abstraction.
- One function does one thing. If it does two things, split it.
- Do not use boolean parameters that switch behavior. Split them into two named functions.
- Eliminate dead code and unused imports on every change.

### Performance

- Avoid N+1 patterns. Batch work instead of issuing per-item calls in loops, including HTTP requests, discovery fetches, and telemetry events.
- Reach for raw escape hatches only for what the framework cannot express, and never at the cost of type safety.

## Architecture

```
src/
├── extension.ts         # activation, provider registration, command wiring
├── types.ts             # shared extension types
├── providers/           # Language Model provider implementations
│   ├── base/            # shared support modules for the orchestrator and the registry
│   └── chat/            # chat-protocol modules the chat provider delegates to
├── adapters/            # HTTP client, payload shaping, SSE and stream parsing, tokenizers
├── config/              # configuration and secrets
├── commands/            # command registrations and UI entry points
├── observability/       # structured logging, .copilotmd debug export, final usage line
├── utils/               # shared utilities (logging, model helpers, pricing)
└── test/                # integration tests and shared test utilities
```

This structure can be updated as the project evolves. If you add new files or modules, update this diagram and the corresponding sections to reflect the changes.

### Separation of Concerns

- Prefer small, hierarchical modules with one clear responsibility each.
- Keep orchestration thin. Push protocol and payload shaping and parsing into adapters, and shared transformations into pure utilities.
- Pure transformations (input to output) stay separated from side effects (I/O, VS Code APIs, HTTP, telemetry).
- Centralize cross-cutting concerns: logging, telemetry, model capability logic, and token budgeting and output reservation.

### Layer Rules

| Layer | CAN | CANNOT |
|-------|-----|--------|
| **Provider** (`src/providers/`) | Orchestrate the request lifecycle, emit VS Code protocol parts | Shape HTTP payloads, parse SSE streams, own transport policy |
| **Adapter** (`src/adapters/`) | Translate payloads, parse streams, route endpoints | Make product decisions, own telemetry policy |
| **Client** (`litellmClient.ts`) | Execute HTTP, retries, endpoint routing | Contain chat-protocol logic |
| **Config** (`src/config/`) | Read and convert configuration and secrets | Contain request logic |
| **Utils** (`src/utils/`) | Pure helpers, validation, formatting, request-local policy such as the retry budget and rate-limit rules, the in-process state one request carries, and the process-wide logger and metric sink | Perform request I/O, report to VS Code, or keep state that outlives a request apart from that sink |

### Dependency Injection

- Inject dependencies through constructors or method parameters. Make all dependencies explicit.
- Inject I/O boundaries (HTTP clients, VS Code API surfaces, clock, logger) so they are swappable in tests.
- Keep the composition root at the extension entry point (`src/extension.ts`), separate from business logic.
- Only inject things that have *side effects* or *vary between environments*. Do not inject pure utility functions.

### Dependency Direction

- Base and shared modules are depended upon by feature modules, never the reverse. Foundation code must not import feature code.
- Derived providers extend `LiteLLMProviderBase` and add VS Code protocol handling only. Shared cross-provider behavior belongs in the base class or adapters.
- Do not modify vendored or generated code (`src/vscode.d.ts`, `src/vscode.proposed.*.d.ts`), because those are upstream snapshots refreshed by `npm run download-api`. The only exception is a minimal, clearly-marked patch for a confirmed upstream bug.

## File Structure

### Avoid Over-Engineering

- Split when you have clear, reusable responsibilities. Keep together when separation adds complexity without benefit.
- Prefer extending an existing module before creating a parallel one with overlapping behavior.
- Keep files focused and avoid monolithic logic. Limit any TypeScript file to **1000 lines of code**. Break larger files into smaller modular files or submodules before they exceed this threshold.

### File Naming

- **NEVER** use generic names: `utils`, `helpers`, `misc`, `common`, `shared` as standalone files.
- Name files after what they do, not after a contract nickname or an internal artifact.
- Prefer names that convey intent (`*Client`, `*Adapter`, `*Utils`, `*Provider`).
- Keep new file names consistent with the project's existing naming scheme.
- Place new code in the most specific folder that owns the responsibility.
- When introducing a new folder or module, make the ownership boundary obvious from the name.

Folder ownership (unit tests are co-located with the module under test in `src/**/test/`):

- `src/providers/`: Language Model provider implementations (`liteLLMProviderBase.ts`, `liteLLMChatProvider.ts`, `liteLLMProviderRegistry.ts`, `backendSession.ts`, `activeRequests.ts`, `index.ts`), `chat/`, the chat-protocol modules the chat provider delegates to (`responseStream.ts`, `turnReport.ts`), and `base/`, the shared modules behind the provider orchestrator and the discovery registry: `requestBuilder.ts`, `transport.ts`, `requestOutcome.ts`, `proxyParameterRejection.ts`, `usageOptOutRejection.ts`, `types.ts`, `errorLogFields.ts`, `apiErrorMessage.ts`, `discoveryBackoff.ts`, `backendIdentity.ts`, `discoveryFailure.ts`, `pausedModelListing.ts`, `usageReport.ts`
- `src/adapters/`: HTTP clients, payload shaping, endpoint-specific parsing, SSE and streaming (`sse/`, `streaming/`), tokenizers
- `src/utils/`: shared utilities (logging, local request metrics, model helpers, pricing, message and tool conversion (`messageConversion.ts`), `mapChatRoles`, `modelCapabilities`, `modelUtils`, `groupNameFromUrl`, `discoveryHash`, `chatSessionId`, `thinkingBlocks`, `promptCaching`, `connectorNotice`, `transportRetry`, `retryBudget`, `requestCancellation`, `rateLimitRetryPolicy`, `rateLimitNotice`, `toolNameUtils`, `proxyBaseUrl`)
- `src/config/`: configuration and secrets, the `modelOverrides` resolution, and the single reasoning-effort table (`reasoningEfforts.ts`)
- `src/commands/`: command registrations and UI entry points
- `src/observability/`: structured logging, the `.copilotmd` debug export, and `finalUsageEnvelope.ts`, which writes the token and cost totals of every finished request, whatever its outcome, to a single `[TokenUsage][Final]` line
- `src/test/`: integration tests (`integration/`) and shared test utilities (`utils/`)

## Error Handling

- Handle expected errors explicitly. No silent failures.
- Use domain-relevant error types where they exist instead of generic throws.
- Do not swallow errors silently. If an upstream or external call fails, log the failure (with approved identifiers, not payloads or secrets) and surface a meaningful error to the caller.
- Return or throw errors with meaningful context: what failed, what input caused it, and how to fix it.
- Errors are part of the API contract.
- Validate inputs at system boundaries (request ingress, configuration conversion). Fail fast on invalid data.
- Distinguish between recoverable errors (retryable transport failures, rate limits, reasoning-only responses) and fatal exceptions. The retry budgets in the client layer exist for the recoverable class.
- Never silently coerce or fix invalid input. Reject it with a clear message.

```typescript
// BAD
try {
  const result = doSomething();
} catch {
  // ignored
}

// GOOD
try {
  const result = doSomething();
} catch (err) {
  throw new Error("Do something failed", { cause: err });
}
```

### Error Chaining

When wrapping a caught error in a new one, pass the original through `cause` so diagnostics survive the layer boundary.

- Use `{ cause: err }` when the original error adds diagnostic value across a layer boundary.
- Omit `cause` only when the original would leak internals into a user-facing message. In that case fold the useful facts into the new message instead.
- Do not both embed the cause's text in the new message and attach `cause`. Pick one, so the error is not reported twice.

## Security

- Sanitize and validate all user and external input at the boundary. Model lists, configuration values, and streamed SSE payloads are external input. Never trust data from outside the system boundary.
- Use allowlists, not denylists. Reject by default, accept only known-good patterns.
- Store API keys only as provider configuration: declare the group with `"secret": true` in the `languageModelChatProviders` contribution in `package.json`, and let VS Code encrypt it. **Never** store secrets in `globalState`.
- No hardcoded API keys, tokens, or passwords.
- Do not expose internal details in error messages to end users.
- Use fake or anonymized data in tests, never real user data. Tests must never hit a real LiteLLM proxy: they stub `fetch`, or point the real `fetch` at a local server the test starts itself.

## Observability

### Logging

- Use the structured log channel ("LiteLLM Structured") with consistent key-value fields, not interpolated strings.
- Log at key decision points and boundaries (discovery, request routing, retries, quota errors), not inside tight loops or per-chunk stream handling.
- Include the operation name, the model id, the endpoint, the outcome (success or failure), and the duration where relevant.
- Use consistent field names across the entire codebase.
- Add logging at major function entry and exit and at critical decisions where applicable.

### Log an Error at Exactly One Layer

A given error should be logged by exactly **one** handler: the layer that **terminates** its lifecycle (it swallows the error, converts it into a user-facing message, or surfaces it to VS Code). Every other layer that touches it must either re-throw silently or transform it without logging.

- You **swallow** the error (catch and continue, return a fallback): **log it**. No caller will see it, so this is your last chance.
- You **re-throw**: **do not log**. Let the next handler own the log.
- You are at the **top boundary** (stream failure surfaced to VS Code, activation failure): **log it**.
- You are an **intermediate layer** translating infra errors: **do not log**. Attach `cause` and let the boundary log.

### Upstream Error Text Never Reaches the Logs

A proxy rejection body can echo the prompt, and a mid-stream failure detail can carry generated content. `toErrorLogFields` in `src/providers/base/errorLogFields.ts` turns a failure into log fields: the error name, plus status, upstream `type` and `code`, and a body or detail length for an upstream failure, and the message, root cause, and stack only for an error the connector or the runtime wrote. A connector-authored message never starts with `LiteLLM API error:`, which is the prefix that marks upstream text. The user-facing notice and the opt-in `.copilotmd` export still carry the full text.

### Log Levels

| Level | When to Use |
|-------|-------------|
| **Error** | Something is broken and needs human attention |
| **Warn** | Degraded but self-recoverable (retrying, falling back) |
| **Info** | Significant events (backend registered, models discovered) |
| **Debug/Trace** | Diagnostic detail (payload summaries, stream state) |

### PII and Secrets in Logs (Zero Tolerance)

- **NEVER** log API keys, Authorization headers, raw prompt content, user message text, or tool call payloads.
- Approved log content: model identifiers, endpoint paths, HTTP status codes, durations, token counts, and error codes.
- One exception: when tool call arguments are unusable, `stream.tool_call_args_invalid_json`, `vscode.tool_call_parse_failed`, and the `[vscodePartEmitter] Part #<n>: Dropped a tool call whose arguments are not a JSON object` warning keep an `argsPreview` of at most 160 characters. Merged or truncated arguments can only be diagnosed from their content, for example two calls whose fragments share one buffer. A `/responses` drop (`stream.responses_tool_call_buffer_dropped`) carries the argument length only.
- Even at trace level, log the **length** of a payload, delta, or reasoning chunk instead of a slice of it, apart from the tool-argument preview above. The structured channel is mirrored to a file, so a `preview` field is a persisted copy of model output or tool arguments.
- No `console.log()` with user data, since these lines go to production logs.

## Testing

> **Test code is production code.** It receives the same care, review, and quality standards.

### Core Principles

- Write unit tests for all core logic. Unit tests are co-located with the module under test in `src/**/test/` as `*.test.ts` files. Integration tests live in `src/test/`. A suite that covers one unit but grows large splits by behaviour into aspect-suffixed files next to it (`chatProvider.retry.test.ts`, `chatProvider.cancellation.test.ts`), with the helpers they share in `src/test/utils/`.
- Write integration tests for external integrations (the LiteLLM HTTP surface, VS Code protocol wiring).
- `src/test/integration/runtimeFetch.test.ts` is the one client suite that sends real requests: it drives `LiteLLMClient` through the extension host's own `fetch` against a `node:http` server the test owns on the loopback interface. Every other client test stubs `fetch`, so only this suite sees the error shapes and stream behaviour the retry loop, the cancellation path, discovery and the spend accounting read from VS Code's bundled HTTP stack. Add a case there when new code depends on a runtime error shape or stream behaviour.
- Distribute tests as a pyramid: many fast unit tests at the base, focused integration tests at the boundaries, and only a few end-to-end tests for critical user journeys.
- Follow Arrange-Act-Assert (AAA) structure. ONE act per test, ONE logical assertion per test.
- Tests MUST be independent, deterministic, and not depend on execution order.
- Mock or fake all external dependencies (HTTP, VS Code APIs, filesystem, time, randomness). Never hit real external services in tests.
- Test behavior through public APIs rather than calling private or internal methods directly. Preserve meaningful branch coverage while minimizing coupling to implementation details.
- When a mock must throw, have it throw a concrete type (the error the real code would raise), not a bare or generic `Error`.
- Use the test commands documented in this file for the touched modules. Do not invent new test commands.
- Tests must be explanatory: intent is obvious from the name and structure.
- Tests must be clean and well documented. Prefer clarity in setup, act, and assert.
- Prefer small, focused unit tests with deterministic inputs.

### How to Run Tests

```bash
npm run test:coverage
```

This is the only test command agents should use. It compiles first, runs the VS Code-hosted Mocha suite with coverage enabled, and prints a text summary. HTML and lcov reports land in `coverage/`.

On Windows the run starts on a second, invisible desktop: the test host is an Electron window, and any window it opens on the interactive desktop takes focus from whatever the developer is doing. The test CLI forwards no launch switches, so `scripts/hidden-desktop-launcher.ps1` creates the desktop with `CreateDesktop` and starts the whole run there, and `scripts/test-coverage.mjs` relaunches itself through it. A launcher failure fails the run instead of opening a window. The host's output arrives when it exits, from `.vscode-test/test-host-output.log`.

### Test Naming

- Test files are named after the unit under test, optionally with an aspect suffix (`mapChatRoles.test.ts`, `liteLLMProviderBase.transport.test.ts`), and live in the `test/` folder of the module they cover.
- Suites (`suite(...)`) name the unit under test and may nest per function (e.g. `suite("lmcr_toString")` inside `suite("mapChatRoles")`).
- Test cases (`test(...)`) name the behavior they protect: subject plus scenario or outcome (e.g. `test("converts User role to 'user'")`, `test("defaults unknown roles to 'system'")`).
- Keep names concise and readable. Prefer "not found" over "doesn't exist". Do not pad names with should or when ceremony.
- Do not encode the assertion type or the fixture names in the test name.

### Tests Must Also Challenge the Code, Not Only Confirm It

**Happy path tests are the foundation**, because they validate the code works under normal conditions. Always start with these.

**But happy path tests ALONE are not enough.** You MUST also write adversarial tests that actively try to break the code and find defects:

- Unexpected input types: `null`, `""`, `[]`, `{}`, `0`, `-1`
- Boundary values: max token budget, exactly at the limit, one past the limit
- Malformed data: missing fields, extra fields, wrong types, invalid formats (malformed SSE frames, truncated JSON)
- Error states: what happens when dependencies fail?
- What should NOT happen: verify that forbidden states are correctly rejected
- Error messages and types: not just that it fails, but *how* it fails

**Write tests based on REQUIREMENTS/SPEC, not on what the source code currently does.** This is how you catch bugs where the code diverges from expected behavior.

**When a test fails:** first ask if the CODE is wrong, not the test. Do NOT silently change a failing assertion to match the current code without understanding WHY.

When fixing bugs, add a regression test that captures the bug so it cannot silently return.

### Test File Rules

- Split test files by logical separation, not by an arbitrary line count. One file per unit, module, or service is fine even at 800+ lines, and unrelated behaviors belong in separate files.
- Keep the Arrange part of each test small. When one test's setup grows past ~20 lines, extract it into helpers or factories. Shared helpers live in `src/test/utils/`.

### Coverage

- **Minimum acceptable: 85% lines.** Below it, the task is not complete.
- **No category (statements, branches, functions, lines) may regress by more than 1%** relative to the previous coverage state.
- Strive for 90%+ on statements, branches, and functions.
- Focus on **branch coverage** (both sides of `if/else`, all `catch` blocks), not just line coverage.
- High coverage with no assertions is worthless. Every test MUST have at least one meaningful assertion.
- Coverage must be **run and shown** at the end for ALL created tests.

### All Created Tests MUST Pass

- Every test you create or modify MUST pass. Zero failures, zero skips.
- Never disable, skip, or delete a test to hide a failure.
- Never leave a test "to fix later". Fix it now.
- If coverage is below the agreed minimum: write more tests, re-run, repeat until the minimum is met.

### What NOT to Test

- Simple getters, setters, and trivial mappers are not worth testing.
- Implementation details such as method call order or internal state. Test behavior instead.
- Do not inflate coverage with meaningless assertions.

### Anti-Patterns (Forbidden)

| Pattern | Problem |
|---------|---------|
| **The Liar** | Test passes but doesn't verify the behavior it claims to test |
| **The Mirror** | Test reads the source code and asserts exactly what the code does, so it finds zero bugs |
| **The Giant** | 50+ lines of setup, multiple acts, and dozens of assertions. Should be 5+ separate tests |
| **The Mockery** | So many mocks that the test only tests the mock setup |
| **The Inspector** | Coupled to implementation details, breaks on any refactor |
| **The Chain Gang** | Tests depend on execution order or share mutable state |
| **The Flaky** | Sometimes passes, sometimes fails with no code changes |

## Change Workflow (Agent and CI)

### Commands (permitted only)

- `npm run clean`: clean build artifacts
- `npm run compile`: TypeScript typecheck and build validation
- `npm run lint`: ESLint checks
- `npm run lint:fix`: ESLint checks with autofix
- `npm run format`: Prettier formatting check
- `npm run format:fix`: Prettier formatting with fix
- `npm run test:coverage`: unit tests with coverage report (use this for testing)
- `npm run bump-version patch|minor|dev`: version bumps

> ⚠️ **Do not use any other npm scripts.** They may cause issues. Only run the commands listed above.

### When to Run What

- Cover non-trivial logic changes with tests, added or updated alongside the change.
- Before and after non-trivial edits: run `npm run compile` and `npm run test:coverage`.
- Before finishing the task: verify the changed files contain the intended code, or that new files exist with the expected contents.
- Before finishing the task: run `npm run lint`, then `npm run format`, then `npm run test:coverage` independently, and verify each succeeds.
- Before opening or updating a PR: run `npm run lint`, then `npm run format`, then `npm run test:coverage` independently, and verify each succeeds.

### Validation Requirements

- Do not assume an edit succeeded. Confirm the change by inspecting the file contents or verifying the new file exists on disk with the expected content.
- Validate both behavior and implementation presence: passing tests alone are not enough if the requested file edits did not land.
- When reporting completion, ensure the repository state reflects the requested changes and the final file contents match the intended outcome.

## Code Review

### Priority (blockers first)

1. **Security and PII**: no PII in logs, no hardcoded secrets, secrets only as provider configuration (`"secret": true` in `package.json`)
2. **DRY**: no duplicate types, classes, functions, or logic
3. **File Structure**: single responsibility per file, naming respected
4. **Architecture**: layer separation, base and derived provider split respected
5. **Code Quality**: SOLID, strong typing, error handling
6. **Testing**: both happy path and adversarial tests, coverage minimums met
7. **Observability**: structured logging, no PII

### Review Questions for Tests

1. "Are there BOTH happy path AND adversarial tests?"
2. "Would these tests catch a regression if someone broke the logic?"
3. "Are there edge cases or failure modes that aren't being tested?"
4. "If I remove a line of business logic, will at least one test fail?"

### Legacy Code

- Do NOT prolong bad patterns. Even if the surrounding code is bad, write good code.
- Do NOT copy-paste from legacy code without reviewing quality.
- Isolate new code from legacy where possible.

## Documentation

- Update `README.md` when you add new features, endpoints, or significant changes.
- Update this file (`AGENTS.md`) when you add new modules, classes, or change architecture. Both `README.md` and `AGENTS.md` must be kept in sync with the codebase.
- If a file is renamed or responsibility moves, update the architecture notes in this file in the same change.
- Prefer pointing at the exact module that owns the behavior (single source of truth).

## Communication Artifacts (commit messages, PRs, issues, changelogs)

- **Be clear and concise**: state *what* changed and *why* in as few words as possible.
- **Use emojis for visual scanning**: include 1 to 2 relevant emojis at the start of titles (commit, PR, issue) to improve readability.
  - Examples: `🛠️ Fix tool-call id normalization`, `🧼 Sanitize provider error logs`, `🚀 Release v1.3.x`.
- **Prefer outcome-focused wording**: describe user impact (e.g. "prevents hard failure", "reduces false redactions").
- **Avoid noise**: no walls of text. Prefer short summaries and bullet points for PR descriptions and changelog entries.

## Updating Existing Code

Any code you edit must be brought up to these standards:

- simplify and clarify while touching it
- keep the design KISS and remove duplication while preserving readability
- improve module placement if the touched code is in the wrong logical home and the move is justified
- add comments that explain expectations or invariants where the logic is not obvious
- add or adjust tests to cover new and existing behavior
- ensure coverage does not regress beyond the allowed threshold

## Definition of Done (Agent Checklist)

- [ ] Relevant tests were written or updated for behavior changes.
- [ ] Code is readable at a glance; no unnecessary complexity.
- [ ] Code follows KISS and DRY; duplication has been removed or consciously justified.
- [ ] New logic is modular and reused where appropriate.
- [ ] Files and folders reflect clear ownership and logical placement.
- [ ] Logging added at major function entry/exit and critical decisions (where applicable).
- [ ] Telemetry updated for request outcomes and performance (where applicable).
- [ ] Comments/documentation explain non-obvious expectations, assumptions, and failure modes.
- [ ] Tests added/updated; intent is clear from test names.
- [ ] Coverage meets minimums and does not regress more than 1% in any category.
- [ ] Changed files were re-read or otherwise verified to confirm the requested code exists in the repository state.
- [ ] No secret persisted outside VS Code's provider configuration.

### Provider-Specific Requirements (if working on `src/providers/`)

- [ ] Base class changes benefit all derived providers automatically (shared orchestration)
- [ ] Protocol-specific code stays in derived classes only (chat protocol)
- [ ] Shared request pipeline (message normalization, parameter filtering, token budgeting) unchanged unless fixing a bug that affects all providers
- [ ] The chat provider is tested for any base class change
- [ ] New provider types extend base and reuse the pipeline (no duplication of request processing or endpoint-specific logic)
- [ ] Configuration handling respects the VS Code per-group provider config system
  - Provider secrets handled via `languageModelChatProviders.configuration` in `package.json`
  - Per-group `options.configuration` is read on every discovery call (no global config caching)
  - Response-time routing resolves the group by the model object VS Code passes back
  - Workspace settings retrieved via `vscode.workspace.getConfiguration()`
  - Use `ConfigManager.convertProviderConfiguration()` to unify config sources
- [ ] All `LanguageModelChatInformation` entries returned from `provideLanguageModelChatInformation` set `isUserSelectable: true` so they appear in the VS Code model picker
- [ ] Telemetry carries the caller exactly as `getTelemetryOptions` resolves it from `options.requestInitiator` (`"unknown"` when the host omits it), with no tag or option inference
- [ ] Model discovery tested for correctness and performance via the BackendRegistry (shared across all providers)

## Key Concepts

> This section is a reference for AI agents to understand the domain and architecture of the project. Update it whenever key concepts, modules, or architecture change. It must be kept in sync with the codebase.

### VS Code Extension Rules

This repository is a **VS Code extension**. Agents must follow these rules when changing extension code.

- **Target harness**: the extension is used from the VS Code Agents window with the Copilot SDK harness, not the local Copilot Chat harness. Analyze behavior on that path first. A request travels from the SDK in the agent host through `byokLmProxyService.ts`, then `agentHostClientByokLmChannel.ts`, then the renderer's `AgentHostByokLmHandler` (`src/vs/workbench/contrib/chat/browser/agentSessions/agentHost/`), then `ILanguageModelsService.sendChatRequest`, and reaches this provider through `extHostLanguageModels.ts`. Facts on that path, as of VS Code main:
  - The channel passes `CancellationToken.None`, so Stop never cancels a provider request.
  - The handler streams: every text, reasoning and tool-call part of a request that carries a `requestId` is published as an `onDidDelta` event. The agent host opens the SDK's `text/event-stream` response on the first visible delta (non-whitespace text, non-whitespace reasoning, or a tool call), and holds any earlier delta until then. It then writes each later delta as it arrives. When no delta was visible and the request completes without error, the stream opens at completion if the request continues after tool results, and a reply to a user message gets a 422 JSON error instead, which the Copilot SDK runtime shows to the user without retrying. The agent host mints `requestId` only when the request asked to stream, so a request without one is answered from the handler's final result.
  - `requestInitiator` is `"core"`. `options.configuration.reasoningEffort` holds the SDK's effort, merged over the schema default. `modelOptions` carries only `temperature`, `top_p`, `max_tokens`, and `_conversationId` (the SDK session id). `toolMode` is never set.
  - Thinking metadata (`signature`, `_completeThinking`, `redactedData`) round-trips inside the Responses `encrypted_content`, prefixed with `vscode-reasoning-metadata:`. An empty `_completeThinking` is dropped on that hop.
  - Tool names are the SDK's own, and a function tool may carry no parameter schema at all.
- **VS Code API**: Always target the `vscode` namespace.
- **Proposed APIs**: Use `@vscode/dts` and keep `src/vscode.d.ts` and the `src/vscode.proposed.*.d.ts` files current when relying on proposed types.
- **Engine target**: `package.json` `engines.vscode` is `^1.125.0`. All provider code must assume the VS Code 1.125 Language Model API surface.
- **Node extension host only**: the extension runs in a Node extension host in local, remote, and Agents windows, and never in a web worker, which is why VS Code for the Web is not supported. `package.json` declares no `browser` entry point, so Node built-ins such as `Buffer` are available everywhere the extension runs.
- **Configuration and secrets (per-group configuration)**:
  - Language model provider configuration (base URL, API key, and any per-backend settings) is declared via the `languageModelChatProviders` contribution point in `package.json`.
  - VS Code supports **per-group configuration**: each configured provider group passes its own `options.configuration` into `provideLanguageModelChatInformation`. The provider must read configuration from `options.configuration` for every discovery call rather than caching globally.
  - At **response time**, `options.configuration` is the per-model picker configuration (`reasoningEffort`, `temperature`), not the group's credentials. Resolve credentials by the model object VS Code passes back (`registry.lookupInfo(model)`), falling back to the id only when the object was not produced by this registry.
  - Configuration properties marked with `"secret": true` are encrypted by VS Code.
  - Use `ConfigManager.convertProviderConfiguration()` to convert VS Code's per-group config object into a `BackendSession` (backend label, base URL, API key, and its HTTP client).
  - Provider secrets are the only secrets: VS Code encrypts them and passes them in `options.configuration`, so the connector never reads `vscode.SecretStorage` itself. **Never** store a secret in `globalState`.
- **Model picker visibility**: every `LanguageModelChatInformation` returned from `provideLanguageModelChatInformation` must set `isUserSelectable: true` so the model appears in VS Code's model picker dropdown. Models that omit this flag (or set it to `false`) are hidden from the picker even when discovery succeeds.
- **Backend grouping**: per-backend sectioning in the picker is driven by VS Code's `(vendor, groupName)` lookup, not by anything this provider returns. `category` must be a string, one of `lightweight`, `versatile`, `powerful`, or `undefined`: the picker calls `getCategoryLabel(category)` and crashes with `TypeError: a.charAt is not a function` on an object or `null`. `toVSCodeInfo` passes `derivePickerCategory`, a capability tier.
- **Reasoning effort picker (`group: "navigation"`)**: when a model supports reasoning, its `configurationSchema.properties.reasoningEffort` must include `group: "navigation"`. Only navigation-grouped properties are surfaced as inline picker actions. Without it the effort selector is hidden behind the secondary settings UI and users cannot change effort from the chat picker.
- **Reasoning effort list (explicit by design)**: `src/config/reasoningEfforts.ts` holds the one level table, the flag map and the reader both the picker and the request use, so neither can drift from the other. The picker offers exactly the levels whose `supports_<level>_reasoning_effort` flag is `true` in the proxy's `/model/info`, or the levels a `forceMandatory` `modelOverrides` entry lists, which replaces those flags. A model that declares `supports_reasoning: false` is the exception: its own flags decide, and the override is not read. No level is implied, not even `medium` or `high`. The proxy's model config declares every level each model accepts, and some models reject levels such as `medium`. A reasoning model with no effort flags at all gets the full canonical list (`none` to `max`), so its default is `max`, unless its `supported_openai_params` is a non-empty list without `reasoning_effort`: with no flag to read, such a model gets no list and no picker, and not even a `forceMandatory` entry can add one, because without flags that list is the only evidence the connector has. Upstream LiteLLM treats `medium` and `high` as implied, and its stock model map flags only the extra levels. That convention does not apply to this connector. Do not report the explicit list, or a default it produces, as a bug, and do not reason about it from the stock model map.
- **Reasoning effort default**: `getSupportedReasoningEfforts` returns the model's effort list in ascending order, and `getDefaultReasoningEffort` picks the last entry, the highest level the model lists, keeping a `modelOverrides` `defaultEffort` only when that list contains it. A fixed `medium` would sit outside the enum of a model that never offers it, and VS Code merges the schema `default` into `options.configuration` on every request (`_resolveModelConfigurationWithDefaults` in `languageModels.ts` of the VS Code source), so the picker would advertise a level the model never lists and the request builder would silently drop the stored value. There is no effort fallback: a rejected effort fails the turn with the proxy's message, because the picker offers exactly the levels the proxy declares and a rejection means that declaration is wrong. `isReasoningEffortRejection` (`src/providers/base/proxyParameterRejection.ts`) requires the body to name the effort input and to read as a refusal. The request builder sends `reasoning_effort` only when that same list offers the level the request carries, or when the model's capabilities were never read (`modelAcceptsReasoningEffort` in `src/providers/base/requestBuilder.ts`), resolved under the namespaced id so a `modelOverrides` entry affects the picker and the request alike. `supported_openai_params` is not consulted for that gate once the model declares effort flags, because it reports the provider's own knobs while a model config that declares effort flags states the levels the deployment accepts. A deployment that declares effort flags therefore receives the effort even when its `supported_openai_params` omits the parameter, and one that still refuses it fails the turn with the guidance below. The list check is what keeps the picker and the request in agreement: VS Code keeps merging a level the user picked earlier into every request after the control disappears, so a stored value would otherwise reach a model that refuses it. `describeTurnFailure` turns such a rejection into a notice: for a rejected level it names `supports_<level>_reasoning_effort` and the `modelOverrides` `forceMandatory` alternative, for a rejected parameter (`rejectsReasoningEffortParameter`, which reads `findRejectedParameter`) it branches on who refused it: a proxy-written `UnsupportedParamsError` means LiteLLM never forwarded the parameter, so the notice names `allowed_openai_params: ["reasoning_effort"]` in that deployment's `litellm_params`, which is what the proxy text recommends; any other refusal came from the upstream, which already received the parameter, so the notice names `supports_reasoning: false` with the level entries set to false, because the proxy's model map refills a deleted key, and a body that names a different rejected parameter keeps the generic `drop_params` hint. It never suggests `drop_params` for the effort itself. `getDefaultEffort` in `src/config/modelOverrides.ts` resolves the default the same way against the list the override declares, so the membership check against the model's own list stays with `getDefaultReasoningEffort`.
- **Output reservation**: `deriveCapabilitiesFromModelInfo` caps the reserved output tokens at half the context window. LiteLLM's model map declares `max_output_tokens` at or above the window for many models, so reserving it whole would hand the picker an input limit near zero. The reservation becomes `maxOutputTokens` (what requests send as `max_tokens`) and the remainder is `maxInputTokens`.
- **No model tags**: discovered models carry no `tags`. VS Code's model metadata mapping has no `tags` field, so a tag would be computed and never read.

### Reload and refresh

- **Settings that trigger a refresh**: `src/extension.ts` watches only the settings that shape discovery output (`modelOverrides`, `enableModelOverrides`, `modelCapabilitiesOverrides`, `displayPricingInPicker`, `forceResponsesEndpoint`) and calls `reloadModelDiscovery()`. Adding a setting that changes what discovery returns means adding it to that list.
- **Reload semantics**: `reloadModelDiscovery()` clears the discovery response cache and every backend's backoff history through `registry.clearDiscoveryCaches()`, then fires the change event. The routing table and the per-model capability cache survive, so a request from a running session keeps resolving while VS Code re-queries each group. A discovery that was already awaiting the proxy when the reload happened carries the older epoch and skips both its cache write and its per-backend write, so it cannot undo those clears with a pre-change list.
- **Reload Models**: the command calls `reloadModels()`, which forgets every learned limit through `clearLearnedLimits()` (the `include_usage` opt-out, learned only when a rejection names the flag or names no parameter at all while refusing the flag within 60 characters of it in the same sentence, and the registry's learned parameters) and then runs the reload above. A settings-triggered refresh calls `reloadModelDiscovery()` alone, because learned limits describe the proxy rather than the settings.
- **Show Available Models**: the command asks VS Code for the models it currently holds for this vendor (`vscode.lm.selectChatModels`). VS Code may also include models the user hid from the picker.
- **Cancelled discovery**: a discovery VS Code cancels returns the backend's last known models unchanged. It does not advance the backoff, sleep, or mark the list stale, because a cancellation says nothing about the backend's health.
- **Lifecycle**: `LiteLLMChatProvider` is pushed onto `context.subscriptions` after its registration and disposes its registry subscription, change emitter, and registry on deactivation.
- **`.copilotmd` rendering**: every free-text value inside the Metadata `<pre><code>` block (URL, model, location, other options, reasoning, resolved model, usage, tool names and tool definitions) goes through `escapeHtml`, headings through `toHeadingText`, and `fenceFor` picks each block's fence, longer than the longest `~` run in its content. A failed request renders its collected response parts before the failure heading.
- **Structured log files**: `src/observability/structuredLogFileSink.ts` counts bytes with `Buffer.byteLength`, prunes expired files at startup and at every rollover, and deletes the oldest files once the folder passes `maxTotalBytes` (default 256 MB = 8 × the per-file cap), never the active file.

### Architecture and Data Flow

This extension integrates LiteLLM proxies into VS Code's Language Model APIs. It uses a **shared orchestration plus protocol handler** pattern: exactly **one** chat provider, and no version-suffixed variants.

- **Base Orchestrator**: `src/providers/liteLLMProviderBase.ts`
  - Owns the shared request lifecycle used by provider implementations.
  - Wires the BackendRegistry's `onDidChange` event to VS Code's `onDidChangeLanguageModelChatInformation` so the picker refreshes when a backend's model set actually changes.
  - Runs the common ingress pipeline (normalization, validation, parameter filtering).
  - Delegates transport concerns to adapter and client layers.
  - Centralizes telemetry, logging, and shared error handling.

- **Chat Provider** (single, unified): `src/providers/liteLLMChatProvider.ts`
  - There is **one** chat provider class named `LiteLLMChatProvider`. Do **not** introduce or reintroduce version-suffixed siblings (`LiteLLMChatProviderV2`, `LiteLLMChatProviderV3`, etc.). The previous V1/V2/V3 split has been collapsed into this single implementation.
  - Implements `vscode.LanguageModelChatProvider` against the current stable API surface.
  - Extends `LiteLLMProviderBase` and adds chat-protocol behavior only.
  - Handles chat-specific streaming, tool call buffering, response part emission (text, thinking, data, tool calls), and message parsing.
  - One instance serves every concurrent request (chat sessions, subagents, and background requests such as title generation), so request state never lives in instance fields. Shared instance state would let one session's tool calls, text, or usage reach another session's response.
    - The stream interpreter state is created per upstream attempt in `processResponseStream` (`src/providers/chat/responseStream.ts`), because a resumed retry is a new upstream response.
    - `StreamTokenCapture` and the retry accumulators are locals of `provideLanguageModelChatResponse`, because they span every attempt of one request.
  - Reads the per-group credentials from the model object VS Code passes back (see [Configuration Flow](#configuration-flow-per-group)); the per-model picker configuration still arrives on `options.configuration`.
  - Resolves the session id once per request through `resolveChatSessionId` and attaches it to `metadata.session_id` and the `.copilotmd` entry (see [Session Identity](#session-identity)).
  - Returns `LanguageModelChatInformation` entries with `isUserSelectable: true` so models appear in the picker.
  - Reuses the base request pipeline for normalization, filtering, and routing.

- **Entry Point**: `src/extension.ts`
  - Activates the extension and instantiates exactly one `LiteLLMChatProvider`.
  - Registers `LiteLLMChatProvider` with `vscode.lm.registerLanguageModelChatProvider("litellm-connector", provider)`.
  - The extension does NOT register a `LanguageModelTextCompletionProvider`.
  - Creates what the provider takes (the User-Agent string and an optional `ActiveRequestRegistry` shared with the cancel command) and registers the commands. The provider builds its own model registry, and nothing here reads a secret, because provider secrets arrive per group in `options.configuration`.
  - Receives per-group configuration from VS Code via `options.configuration` in `provideLanguageModelChatInformation`; response-time routing follows the model object VS Code passes back.
  - The configuration schema is defined in the `package.json` `languageModelChatProviders` contribution point (VS Code per-group format).

- **Adapters**:
  - `src/adapters/litellmClient.ts`: HTTP client and endpoint routing integration.
  - `src/adapters/responsesAdapter.ts`: LiteLLM `/responses` endpoint payload translation. It converts a named `tool_choice` to the top-level `{ type: "function", name }` shape and passes `auto` / `required` through. A named choice whose tool is not in the tools it sends is dropped, because the endpoint rejects a choice for a missing tool. The output-token cap travels as `max_output_tokens`, because the Responses API has no `max_tokens` parameter. System messages before the first other role are joined with a blank line into `instructions`; a later one becomes a `role: "system"` input item at its position, because the endpoint has a single instructions slot and dropping the later message would lose an instruction mid-conversation. A `function_call_output` with no matching `function_call` before it is dropped rather than attributed to a tool the model never called. Anthropic `thinking_blocks` are not sent: the endpoint has no field for a signature, and replaying one as `encrypted_content` would present Anthropic data in an OpenAI field. Every function tool carries `strict: false`, because the Responses request schema requires that field and documents true as its default, which would enforce a schema stricter than the caller's, while LiteLLM's bridge reads a missing value as false.
  - `/responses` stream event handling (`response.reasoning_summary_text.delta` and `response.reasoning_text.delta` as thinking, `output_text.delta`, the complete function calls on `output_item.done`, and the `response.completed` and `response.incomplete` settlements) lives in `src/adapters/streaming/responsesEventInterpreter.ts`. `interpretStreamEvent` in `src/adapters/streaming/liteLLMStreamInterpreter.ts` stays the single entry point and hands each `/responses` frame to it, so the two endpoints keep one emission order.
  - `src/adapters/streaming/streamingState.ts`: the state both endpoints share (`StreamingState`, `createInitialStreamingState`), the chat buffer's shape (`ChatToolCallBuffer`), the shape of the emitted part (`EmittedPart`), and the helpers over that state, the log tag, the tool-name translation, and the thinking-block ids, so neither endpoint module owns the other's dependency.
  - `src/adapters/streaming/upstreamStreamError.ts`: reads a mid-stream failure frame (`{"error": ...}`, a Responses `error` event, or `response.failed`) into an `UpstreamStreamError`, including LiteLLM's three-digit `code` status and the length-capped detail.
  - `src/adapters/streaming/usagePayload.ts`: normalizes LiteLLM's usage variants into the internal shape and resolves the Anthropic cache-write and cache-read counters from `prompt_tokens_details`, the plural `input_tokens_details` (LiteLLM's `ResponseAPIUsage` spelling), the singular `input_token_details`, or the top-level mirrors (in that precedence). A detail object the payload omits stays absent rather than being created as zeros. One the payload carries but leaves uncounted still reports zero.
  - `src/adapters/tokenUtils.ts`: token counting, output reservation, and related helpers.

- **Config**: `src/config/configManager.ts`
  - Handles per-group provider configuration from `options.configuration` (Base URL, API key, and any group-scoped settings supplied by VS Code).
  - Also manages workspace settings via `vscode.workspace.getConfiguration()` (model overrides, caching, etc.).
  - `convertProviderConfiguration()` converts the per-group VS Code provider config into a `BackendSession` (backend label, base URL, API key, and its HTTP client).

**Key design principle**: There is exactly one chat provider. It reuses the shared message ingress pipeline owned by the base orchestrator. This eliminates code duplication, ensures consistent behavior, and avoids version-suffixed provider sprawl.

**Structural rule of thumb**: shared cross-provider behavior belongs in the base class or adapters. VS Code protocol specifics belong in the single derived provider that owns that protocol. Do not fork chat-protocol logic into version-suffixed siblings.

When architecture changes, update this section in the same change so the document remains a reliable map of the codebase.

### Shared Message Ingress Pipeline (Base Orchestrator)

All incoming requests flow through this pipeline:

1. **Normalize**: Convert to `OpenAIChatCompletionRequest` format. Chat messages are already in the correct format.
2. **Validate**: Get model info, check if model exists and is configured.
3. **Filter parameters**: Strip unsupported params via `KNOWN_PARAMETER_LIMITATIONS`.
4. **Route**: Send to appropriate endpoint via `LiteLLMClient.getEndpoint()`.
5. **Process response**: Extract completion text or stream response parts.

No message is dropped to fit a token budget. A context-overflow rejection from the proxy is surfaced to the turn as an error.

Keep this pipeline shared unless the change is intentionally protocol-specific and cannot be expressed in the common path.

A message with no parts is rejected before routing, except an assistant turn VS Code sends with none, which carries nothing to forward; VS Code can send one after it strips the thinking parts of a reasoning-only reply on replay. Every assistant tool call must be answered: each following user message, until every call is answered, has to contribute at least one matching `LanguageModelToolResultPart`, and it may carry text or images beside the results, because a tool result is not the whole turn. A message that contributes no match ends the pairing window, so a result has to follow its call directly. What a result message carries beside its results waits until the run of tool messages ends, so no user message ever sits between two `tool` messages. Text parts of a user or system message join with a blank line, so two blocks stay apart, and empty parts are dropped first; an assistant message's parts concatenate, because they are streamed deltas of one sentence.

### Chat-Specific Logic (Chat Provider)

- **Request part conversion**: handle `LanguageModelTextPart` and `LanguageModelBinaryPart` (vision). Images must be encoded for OpenAI-compatible payloads. Tool result images follow the provider-specific shapes described in [Multimodal Tool Results](#multimodal-tool-results).
- **Module layout**: the provider is the wiring and the retry loop. The per-attempt stream read lives in `src/providers/chat/responseStream.ts` (`processResponseStream`, given the body and the inactivity bound), and the success, cancellation, and failure reports live in `src/providers/chat/turnReport.ts` (`reportTurnSuccess`, `reportConnectorCancellation`, `reportHostCancellation`, `reportTurnFailure`, `describeTurnFailure`). The user-facing message for an upstream rejection is built there too, over `parseApiError` in `src/providers/base/apiErrorMessage.ts`.
- **Streaming state management**: buffer partial tool calls when SSE frames arrive fragmented. When a stream ends without a finish frame, either closing cleanly or closing before `[DONE]` with an unterminated frame, its buffered chat-completions tool calls are settled by the rules of a non-`tool_calls` finish frame: complete calls reach VS Code, incomplete or invalid ones are dropped with a `stream.tool_call_buffer_dropped` warning tagged with the request id, and ids already emitted are skipped. If an unterminated-frame ending recovers no call, the retry loop resumes the request. A transport read error such as `terminated` or an inactivity abort after a turn-ending finish closes the turn the way a clean end does, and before one it resumes the request, while a cancelled stream discards its buffers. A call whose arguments are not a JSON object is dropped, so the tool never runs on an input the model did not produce. Every such call is recorded on the stream state, on both endpoints, and the stream reader decides once whether the turn was answered, from two proofs. An incomplete call, one missing its id, its name or its arguments, is only logged: the model never finished declaring it, so no notice claims a tool that did not run. A `stop` finish proves the model ended its turn, so the drop is its answer and an attempt that completes says so. A chat `tool_calls` finish proves it too, and that turn is never retried as a reasoning-only reply anyway, because the call set `sawToolCallPart` before the emitter dropped it. Anything else, a length limit, a content filter or a closed stream, truncated the call, and the turn is a reasoning-only reply that the retry resumes, provided the attempt streamed no text and delivered no other call. An attempt that did either completes with its notices instead. An attempt whose body fails before it completes, on a socket error or on an unterminated frame that recovers no call, reports no drop notice, and the request is retried as a transport failure or fails with it. A turn that ends with a drop reported carries a `describeDroppedToolCalls` notice naming the tools that did not run, after the stop notice when the turn also has one. Three limits come from the proxy fork. Its chat finish handler rewrites `stop` to `tool_calls` for a turn that carried a tool call and ended the stream, and turns a stream that ends with no upstream finish into `stop`; a `stop` that arrives on an empty final chunk passes through unchanged, and is its own proof. The limit is that a stream whose upstream finish was cut off entirely reads as finished, so a call it cut short reads as complete. Its bridge to `/responses` marks every call completed, so only the finish can be read there. The fork's finish map (`map_finish_reason`) turns several failures into `stop` (GLM `network_error`, Cohere `ERROR`, some Gemini reasons, any unmapped reason), which can make a truncated call read as a finished one. The resume rule has the first and third limits too.
- **Upstream failures inside the stream**: the interpreter throws `UpstreamStreamError` for a chat-completions `{"error": ...}` frame (the proxy's mid-stream failure shape) and for the Responses API `error` and `response.failed` events. The retry loop treats a transient one (408, 409, 425, 429, 5xx including Anthropic's 529, or an overloaded / rate-limit / timeout / unavailable code) exactly like a dropped socket: it resumes, except when a tool call was already delivered. A rejected request surfaces the upstream message instead. Never let one of these frames fall through to the reasoning-only detector, which would retry a hard failure.
- **Visible stop reasons**: a `length` or `content_filter` finish reason reports a `stream.stopped_early` warning and appends a connector notice text part to the response, because an incomplete answer is otherwise indistinguishable from a finished one. A `/responses` turn that ends with `response.incomplete` produces the same notice: a reason of `max_output_tokens` maps to `length`, `content_filter` maps to itself, and an unrecognized reason emits no finish part at all rather than claiming a cause. An incomplete turn still reports its usage and still settles buffered tool calls.
- **A transport failure after a proven finish closes the way a clean end does**: a proven finish is a `stop` or a `tool_calls` finish. A body cut between a frame's JSON and its separator is reported as a truncation by the decoder even though the payload was delivered, and a socket error or an inactivity abort can follow the finish frame too. In each of those cases the reader runs the same settlement it runs after a completed stream, so a turn that carried text completes (resuming it would pay a full prompt to append to a finished answer) while a reasoning-only or empty reply still reaches its retry. An upstream error frame is the exception: it reports a request the proxy failed, so a rejection reaches the turn, while a transient frame (408, 409, 425, 429, 5xx or an overloaded code) is resent like a dropped socket unless a tool call already reached VS Code.
- **A response only ever ends when its body is closed**: `processResponseStream` cancels the upstream body in `finally`; every exit path (error frame, retry, recovered tool calls) must stop the provider from generating and billing.
- **A resumed turn needs proof of a `stop`**: the interpreter emits `reason: "stop"` for a chat `finish_reason` of `stop`, and for a `/responses` `response.completed` whose `status` is not `incomplete`, because the chat-to-Responses bridge reports every one of its turns as completed, including the ones a length limit or content filter cut short. The provider treats only that reason as proof the model chose to end its turn, so a resumed attempt that adds nothing can complete the turn only when the attempt ended that way. A clean close without a finish frame, a usage-only tail on chat completions, an unrecognized incomplete reason, or a cut-short finish is not proof on either endpoint. The bridge settles its own function calls before it completes, which is why a `/responses` drop is judged by the finish rather than by the item status.
- **Response emission**: emit `LanguageModelResponsePart`, `LanguageModelToolCallPart`, `LanguageModelToolResultPart` to the progress callback.
- **Tool call parsing**: extract and validate tool calls from the structured streaming fields only. Text that looks like a tool call (`<tool_call>`, `<|tool_call_begin|>`) is model output and is emitted verbatim: turning it into a `LanguageModelToolCallPart` would let a model's explanation of a tool-call format execute a real tool.
- **Tool names**: `sanitizeToolName` (`src/utils/toolNameUtils.ts`) is the single sanitizer. A name matching `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$` passes through unchanged, so `github__create_issue` stays distinct from `github_create_issue`; any other name has invalid characters replaced, gains a `tool_` prefix when it does not start with a letter, and is truncated to 64 characters for the Bedrock Converse API. Repeated underscores are never collapsed, because collapsing merges two declared tools into one name. `deriveWireToolNames` then makes the advertised list unique: two declared names that sanitize or truncate to the same wire name would otherwise let a call resolve to the wrong tool, so the later one gains a numeric suffix and `tools.name_collision` records it. `buildToolNameMapping` returns both directions in one `ToolNameMapping`. `convertTools` returns that mapping with the tool definitions, and `buildOpenAIChatRequest` returns it with the body. Two consumers read it: `convertMessages` replays a tool call under the wire name the request advertised, and `createInitialStreamingState` carries the wire-to-declared direction so `resolveToolCallName` can translate a model's call at every place the interpreter reads a tool name (the chat delta and update buffers, and the `/responses` done frame). `LanguageModelToolCallPart.name` is then a name VS Code declared, and both directions come from the same list the request advertised.
- **Tool schemas**: a declared `inputSchema` is forwarded by reference, exactly as the caller wrote it. The LiteLLM fork already converts schemas where a provider needs another shape, and a rewrite in the connector can only lose information the provider needs. `convertTools` substitutes `{ "type": "object", "properties": {} }` only when a tool declares no schema, or declares one that is not a JSON object, because every endpoint validates tool arguments as an object.
- **Tool selection**: a caller that forces a tool call (`LanguageModelChatToolMode.Required`) with one tool sends `tool_choice: { type: "function", function: { name } }`; with several tools it sends `tool_choice: "required"`, which LiteLLM maps onto Anthropic's `any` and OpenAI's `required`. `Auto` leaves the field to the request builder, which adds `"auto"` only when the model declares support.
- **Connector notices**: text the connector writes itself (failure explanations, stop notices) is `formatConnectorNotice(...)` from `src/utils/connectorNotice.ts`, and the stop notice for a `length` or `content_filter` finish reason is `describeStoppedEarly(...)` from the same module. A notice starts the response or a new block, so a notice appended to streamed text carries `\n\n` before the prefix.
- **A failed turn ends with the notice, not with a throw**: the Agents window handler catches a thrown error and returns an empty output with its message, so the handler's final result carries nothing the model produced. Before any visible output the agent host answers with a 502, which the Copilot SDK runtime retries, so the SDK resends the whole request, and a request that did not stream also loses what the model produced. After visible output the streamed parts stay with the SDK, and the agent host closes the stream with a generic incomplete-answer note in place of the connector's explanation, because failing the stream would make the Copilot SDK runtime retry and duplicate what the SDK already has. Reporting the notice as an assistant text part keeps the connector's explanation in the reply, and the turn reaches the SDK as an ordinary reply that the Copilot SDK runtime does not retry. A host cancellation is thrown instead, because VS Code renders that state itself. A connector cancellation ends with its own notice.
- **Reasoning-only responses are retried**: without the retry, a reply truncated before its first token of text ends the SDK turn with no answer at all. The retry resumes from the reasoning already streamed, so the model continues instead of restarting. A `/responses` request has no field for `reasoning_content`, so its reasoning cannot be replayed: such a turn is resent unchanged rather than answered with a bare "Continue" nudge. An empty resumed attempt completes the turn only when it adds no reasoning, ends on a proven `stop`, and the earlier attempt had already delivered text; every other empty resumed attempt spends the empty-retry budget. A proven empty `stop`, one with no reasoning at all, is resent once even when the empty-retry budget has room for more, because two identical empty replies are not worth a third full prompt.
- **Cost tracking**: pricing from LiteLLM `/model/info` is extracted and propagated through `StreamTokenCapture`. Request-level estimated costs are attached to usage payloads and telemetry metrics.

### Anthropic Thinking Preservation (Claude)

Claude reasoning arrives as thinking deltas plus signature and redacted-thinking frames in the LiteLLM stream. Because the connector wraps Claude without a protocol layer of its own, tool call rounds replay history through VS Code, so signed reasoning must survive as VS Code-replayable parts or the model re-derives (and re-bills) its reasoning and can drift mid-task. The stream interpreter seals each signed block into an empty-value thinking part whose `metadata` carries `signature` plus `_completeThinking` (the exact block text), or `redactedData` for redacted blocks. The metadata keys match what the built-in Copilot providers already persist, so VS Code stores and replays these parts in later tool call rounds (its one-sealed-thinking-part-per-round rule makes the last sealed block of a round the one replayed).

- **Emission**: `src/adapters/streaming/liteLLMStreamInterpreter.ts`; part ids are `litellm-thinking-N`, numbered across the whole request, so a retry continues the sequence instead of reusing an id the host would merge into the earlier reasoning item. Unsigned or malformed signed blocks are ignored rather than reconstructed.
- **Replay**: `convertMessages` (`src/utils/messageConversion.ts`, via `src/utils/thinkingBlocks.ts`) rebuilds `thinking_blocks` from sealed parts and omits `reasoning_content` when blocks exist. Unsigned reasoning parts keep `reasoning_content`, so the transport-retry resume path is unchanged.
- **Role safety**: blocks and signatures are only attached to assistant messages; user and system roles never carry them.

### DeepSeek reasoning_content Passback

DeepSeek thinking mode requires `reasoning_content` on every assistant turn in the active tool loop whenever the request carries `tools`, including turns where the model produced no reasoning. Omitting the field returns `400 ... The reasoning_content in the thinking mode must be passed back to the API.` VS Code replays the reasoning part within a tool loop but strips it from completed turns on a new user turn; the latter is tolerated because the upstream validates the active tool-call continuation.

- **Fill**: `convertMessages` (`src/utils/messageConversion.ts`) accepts `ensureReasoningContentInActiveTurn`. When enabled, assistant messages after the latest real user message carry a string `reasoning_content`; turns with replayed reasoning keep it, turns without reasoning get `""`. The boundary is precomputed so completed turns are not rewritten, and hoisted tool-result image messages do not move it.
- **Gating**: `isDeepSeekModel` (`src/utils/modelUtils.ts`) matches `litellm_provider` or the raw model id. `RequestBuilder` enables the fill only for a DeepSeek model whose request carries tools. No other model receives the field.
- **Scope**: the fill targets chat-completions requests. `transformToResponsesFormat` (`src/adapters/responsesAdapter.ts`) drops `reasoning_content`, so a DeepSeek model forced onto `/responses` receives no fill and can return the same 400.
- **Empty-string safety**: the two `reasoning_content` spreads test `!== undefined`, not truthiness; `""` is a valid value and must reach the wire.
- **Tests**: `src/utils/test/convertMessages.reasoning.test.ts` covers the active-turn boundary, completed-turn isolation, reasoning preservation, hoisted tool-result images, and the empty-string regression. `src/utils/test/isDeepSeekModel.test.ts` covers DeepSeek detection, and `src/providers/test/liteLLMProviderBase.requestBuilder.test.ts` covers the tools-present gate.

### Multimodal Tool Results

Images returned by a tool (a screenshot tool, a chart renderer, an MCP server) travel to the model instead of being dropped. `convertMessages` collects them into `image_url` items, but the wire shape depends on the provider family because LiteLLM's transforms disagree about tool message content.

- **Native shape**: the Anthropic, Gemini and Bedrock transforms listed under mode selection parse `image_url` parts inside a `role: "tool"` message, so the images stay in the tool message.
- **Hoisted shape**: OpenAI-compatible providers run tool messages through `convert_content_list_to_str`, which keeps only text, so the tool message carries a placeholder and one user message after the run carries the images. Grouping after the last tool message preserves the tool-call adjacency that strict providers require, and each image group is attributed to its tool so parallel calls stay distinguishable.
- **Mode selection**: `resolveToolResultImageMode` in `src/utils/modelUtils.ts` picks the shape from `modelInfo.litellm_provider`, and `src/providers/base/requestBuilder.ts` passes it to `convertMessages`. The provider names are matched exactly against the families whose transforms read tool content lists (`anthropic`, `vertex_ai-anthropic_models`, `gemini`, `vertex_ai-language-models`, `bedrock`, `bedrock_converse`). A bare `vertex_ai` hoists, because it also covers OpenAI-like partners such as xAI. Unknown providers and `/responses` requests hoist, because hoisting keeps the images reachable while native content risks silent loss.
- **No audience filtering**: a tool result part is never dropped for its `audience`. The Agents window harness does not set one.
- **Responses API**: `src/adapters/responsesAdapter.ts` carries message images as `input_image` items, the only shape LiteLLM's Responses-to-chat transform reads.

### Tool Result Content

A tool result may carry several content parts. `collectToolResultContent` (`src/utils/messageConversion.ts`) keeps one text entry per non-empty part, so the wire shape can preserve the boundaries the caller gave.

- **Separate text items**: the provider names `anthropic`, `vertex_ai-anthropic_models`, `bedrock` and `bedrock_converse` keep the items apart, because `convert_to_anthropic_tool_result` maps each item to its own block and the Bedrock parser keeps the items as separate entries. Those requests carry one `text` item per part.
- **Joined text**: every other provider receives the parts joined with `"\n\n"`, because LiteLLM's transforms concatenate list items with no separator (Gemini's `convert_to_gemini_tool_call_result` glues them). An unknown provider joins, the shape every OpenAI-compatible transform preserves. A `/responses` model joins as well, because that endpoint's tool output is a plain string and the adapter flattens any content array.
- **Single part**: one part is sent as a plain string in both modes, so an ordinary tool result is unchanged.
- **Images**: the image mode is independent, see [Multimodal Tool Results](#multimodal-tool-results).

### Anthropic Prompt Caching

- `litellm-connector.anthropicPromptCaching` (`off` | `5m` | `1h`, default `5m`) adds a top-level `cache_control: {type: "ephemeral"}` directive (plus `ttl: "1h"` on the higher tier) to chat requests; LiteLLM forwards it to the Claude API as the automatic prompt-caching marker. Unrelated to `disableCaching`, which bypasses the proxy response cache.
- **Gating**: `src/utils/promptCaching.ts` allows the marker only for Anthropic-family requests where `modelInfo.litellm_provider` is authoritative and `supports_prompt_caching` is not explicitly false.
- **Live learning**: when a 400 or 403 names `cache_control` or the `no-cache` directive and says it refused an input, `litellmClient.chat` reports it through `onUnsupportedParameter`, which the transport forwards to the registry (`recordUnsupportedParameter`), and then retries once without it. The name alone is not enough, because the body can echo the prompt: an unrelated 400 that quotes `cache_control` would otherwise strip the marker and learn it as unsupported, silently disabling prompt caching for the session. The acceptance test is `isUnsupportedParameterError` (its seven phrases) plus the phrase "not allowed to set", which is the proxy cache-permission wording (`litellm/proxy/hooks/cache_control_check.py`: "Not allowed to set no-cache as a cache control"). The marker family matches the name `cache_control`; the bypass family matches a word-bounded `cache`, which the hyphen in `no-cache` also bounds, so the marker name itself does not select the bypass family. The request builder consults `getUnsupportedParameters`, so later requests omit the marker without paying a failed round trip, and the base skips the cache directive up front for a model whose key refused it. The learned key is the namespaced picker id, because a learned limit describes one proxy's model config. Reload Models clears them.

### Session Identity

`src/utils/chatSessionId.ts` resolves one canonical lowercase UUID per chat request. The same id is sent as `metadata.session_id` (LiteLLM promotes it to `litellm_session_id`) and used as the `.copilotmd` session folder, so spend logs and transcripts group identically.

- **Preferred source**: the internal `options.modelOptions._conversationId` field, which VS Code forwards from the originating conversation. Copilot Chat sets it in editor windows (subagents share the parent's id); the agent host BYOK proxy sets it to the Copilot SDK session id from VS Code 1.143 on. The field is undocumented, so it is validated rather than trusted.
- **Shape allowlist**: an already-canonical UUID passes through unchanged (so LiteLLM rows match VS Code's session id); any other non-empty string is hashed to a namespaced UUID v5. Because the id becomes a directory name, this allowlist is also what prevents path traversal.
- **Fallback**: when the host sends no id (title generation, other extensions calling `vscode.lm`, Agents window on VS Code before 1.143), the id is a UUID v5 of the conversation's opening context: every message before the first assistant reply, system prompt included. That fingerprint is stable across turns unless the system prompt is rebuilt mid-conversation, and it separates sessions running under different agents or modes. It still collides when two conversations share both the system prompt and the opening request, so it must not be treated as a substitute for the host id.
- **Recorded source**: the resolution source (`conversation`, `conversation-hashed`, `fingerprint`) is written as `sessionIdSource` into each `.copilotmd` Metadata block and the info-level `copilotmd.exported` event, because `request.session_resolved` is debug-level and rarely reaches the log file.

### `.copilotmd` Retention

`selectFilesForDeletion` in `src/observability/copilotMdCaps.ts` is pure and owns the three caps; `CopilotMdWriter` runs it after every export and deletes what it selects.

- **Whole-session byte eviction**: once `maxTotalBytes` is exceeded, whole sessions go, oldest first by newest-file mtime, until the total is at or under 80% of the cap or only the written session is left. An old transcript is then kept complete or removed, never stripped of its opening turns, and the old folders the byte cap keeps are not touched: deleting a file updates its folder's modified time, which would make an old session look recently active. The margin below the cap keeps later exports from triggering another deletion.
- **Written session**: the byte cap evicts every other session before the one just written. If that session alone still exceeds the cap, its oldest files are deleted until the total fits the cap (not the 80% mark), which removes the file just written when that file alone exceeds the cap. Only the byte cap defers the written session; `maxSessions` ranks it by mtime like any other. When the written session alone is above the 80% mark, one over-cap export evicts every other session, including chats active at the same time.

### Configuration Flow (per-group)

Configuration from user settings reaches providers via VS Code's language model API on a per-group basis:

1. User configures Base URL, API Key, and any other declared properties for a provider group in the language model provider settings UI. The base URL runs through `normalizeProxyBaseUrl` (`src/utils/proxyBaseUrl.ts`), which trims whitespace, strips every trailing slash, strips one terminal `/chat/completions`, `/completions`, `/responses`, or `/model/info`, then strips any slash the removal exposes. A pasted endpoint path therefore collapses to the same base URL as the same address typed without it, so no request is built as `<url>/chat/completions/chat/completions`. A `/v1` suffix is kept, because gateways commonly mount the API under it, so `https://p/v1` is not reduced to the bare host.
2. VS Code encrypts secrets (fields marked `"secret": true` in `package.json`).
3. VS Code passes the per-group configuration to the provider via `options.configuration` on `provideLanguageModelChatInformation`.
4. `ConfigManager.convertProviderConfiguration()` converts the per-group object to a `BackendSession` (backend label, base URL, API key, and its HTTP client).
5. Discovery uses that config for model discovery and records each returned model object in the registry (see [BackendRegistry Contract](#backendregistry-contract)).
6. Response-time resolution differs by shape, and both paths must work:
   - `options.configuration` at response time is the **per-model picker configuration** (`reasoningEffort`, `temperature`), not the group's credentials. Treat it as group credentials only when it carries both a usable `baseUrl` and `apiKey`.
   - Otherwise resolve by the model object VS Code passed back (`lookupInfo(model)`), falling back to the id (`lookup(model.id)`). The object is the exact one this group's discovery returned, which is what distinguishes two groups on the same host.
7. Workspace-level settings (model overrides, caching preferences) are retrieved via `vscode.workspace.getConfiguration()`.

Provider code must not assume a single global configuration. Multiple groups may be active simultaneously and each call must use its own `options.configuration` at discovery time and its own model object at response time.

### Endpoint Agnosticism

The ingress pipeline is agnostic to endpoint choice:

- `LiteLLMClient.getEndpoint()` decides routing based on model info and endpoint availability.
- Request building happens once in base, regardless of endpoint choice.
- Responses are parsed uniformly (SSE format compatible across endpoint types).
- **Benefit**: `/responses` endpoint support is uniform across all models: reasoning streams as thinking parts there, though a `/responses` turn cannot replay it.

### Rate-Limit Retries (HTTP 429)

A 429 on the HTTP response is retried inside `LiteLLMClient.fetchWithRateLimit`, within a wait budget of `litellm-connector.rateLimitMaxDelaySeconds` (default 120 s, 0 disables the retries). The budget covers one provider attempt, so the calls that resend the same body inside it (a connector-parameter strip-and-retry, the `/responses` fallback, the `include_usage` retry) share a `RateLimitWaitLedger` that accumulates their waits. A `networkRetries` resume or a reasoning-only retry starts a new attempt, and therefore a new budget. A 429 that arrives as a mid-stream error frame takes a different path. It is an `UpstreamStreamError` resumed by the `networkRetries` loop.

- **Wait planning**: `planRateLimitRetry` in `src/utils/rateLimitRetryPolicy.ts` is pure and owns the rules. Without `Retry-After` (or with `Retry-After: 0`) the wait starts at 500 ms and doubles within one call, each wait capped at 60 s and clipped to the budget left, so a resend after the wait starts its own backoff while the budget continues. A `Retry-After` that fits in the budget left is honored exactly. A longer one gives up at once, because waiting out the budget would only buy a retry the proxy already said it would refuse.
- **Give-up**: the client throws `LiteLLMRateLimitError` (a `LiteLLMApiError` with status 429) carrying a `RateLimitFailure` (reason, time waited, budget, `Retry-After`). Its message keeps the `LiteLLM API error: 429 ...` shape, so the transport retry loop does not resend it. The chat provider appends `appendRateLimitHint` (`src/utils/rateLimitNotice.ts`) to the connector notice so the user sees which setting bounds the wait.
- **Logging**: each wait writes a `[rateLimitRetry] request=<id> ...` warning and a `request.rate_limit_retry` structured event. The chat provider passes its request id down through the base provider and `Transport` to `LiteLLMClient.chat`, so these entries correlate with `request.transport_retry` and `request.failed`. The client does not log the give-up. It reaches the user and the logs through the provider's `request.failed`.

### Time Bounds on a Request

The target harness passes `CancellationToken.None`, so VS Code's own Stop button cannot cancel a provider request there and the host cancellation guards stay inert. Time bounds and the connector's cancel command are what end such a turn.

- **One retry owner per failure class**: `LiteLLMClient.fetchWithRetry` retries a 5xx response only. A thrown `fetch` error propagates to the provider's `networkRetries` loop, which is the single budget for connection failures, because only the provider knows whether the failed attempt produced output. Retrying in both layers would multiply the attempts (3 client tries inside 4 provider attempts).
- **Resend versus resume**: when no attempt produced output a resume can carry, the provider resends the same body and keeps the same prompt estimate. Only an attempt with replayable output goes through `buildResumeMessages` with the "Continue" nudge, because a nudge would otherwise ask the model to continue output no attempt produced. The decision is `selectResumableContent` (`src/utils/transportRetry.ts`), whose whitespace rule matches `buildResumeMessages`, so whitespace-only output counts as nothing to continue. It takes whether the endpoint can replay reasoning as an argument, and the provider passes false for a `/responses` model, which has no field for `reasoning_content`, so reasoning alone is not a reason to resume there.
- **Headers timeout**: `litellm-connector.headersTimeout` (default 300 s, 1 to 300) becomes `headersTimeoutMs` and is enforced in `fetchWithRetry` with the connector's own timer. The ceiling matches the runtime's own 300 s header limit, which a larger value cannot exceed: an extension host's `fetch` does not consult a caller-supplied `dispatcher`, so the runtime's undici header timer cannot be configured. The proxy buffers the first streamed chunk before writing headers, so this phase is invisible to the inactivity watchdog, which starts after headers and is reset by every chunk the decoder reads (`onActivity` in `src/adapters/sse/sseDecoder.ts`), including a keep-alive comment frame that yields no payload. The expiry throws `HeadersTimeoutError` (`src/utils/transportRetry.ts`), which `isTransportRetriableError` accepts; a `headersTimedOut` flag keeps it distinct from a user cancellation, which is never retried. A request may spend one headers timeout retry: the second ends the turn with a message naming the setting, because repeating a wait that already expired only multiplies a guaranteed failure. A fetch rejection carrying `UND_ERR_HEADERS_TIMEOUT` is the runtime's timer rather than the setting, so it becomes a `HeadersTimeoutError` with `source: "runtime"` and a message that names no setting value, because the value that expired belongs to the runtime. Error bodies are read within the same bound (`readBodyText`), because the body watchdog starts only once the stream reaches the provider.
- **Retry budget**: `litellm-connector.retryBudgetSeconds` (default 300 s, 0 disables) becomes `retryBudgetMs` and is owned by `RetryBudget` (`src/utils/retryBudget.ts`), which takes the clock as a parameter. Its clock starts at the **first failure**, so the time before it, which includes the first attempt, is not charged; each failed retry attempt and each sleep after it is. It gates only *starting* another attempt, covering both the transport resume and the reasoning-only retry, and the backoff sleep is clipped to the time left (`clipDelay`). An attempt that delivered new text or reasoning restarts the clock, because it proves the upstream was working; the attempt counters still bound a proxy that dies after output every time. A turn that delivered a tool call is never retried, so it never reaches this rule. The budget also does not interrupt waits inside one client call: a 429 back-off budget and the two 5xx retries each keep their own bound. When the budget is spent, the provider throws `retryBudgetError`, a connector-authored message that names `litellm-connector.retryBudgetSeconds` and, when the last attempt ended on a timeout, that timer's setting as well; for the runtime's own header limit it says the setting cannot move the limit. It never carries upstream text, because a connector-authored message is logged verbatim. The provider logs the failure once, at its boundary; the throw site does not log.

### Cancelling a Request

The harness gives a provider request no host cancellation, so the connector offers its own way to end one the user has abandoned. The time bounds above end such a turn eventually, unless the response keeps sending bytes, such as keep-alive comment frames, without completing an event. The connector's cancel command ends that turn at once.

- **Composite token**: `RequestCancellation` (`src/utils/requestCancellation.ts`) implements `vscode.CancellationToken` over the host token plus a local flag. The provider creates one per request and passes it wherever the host token would go, so every guard, the client's `fetch` abort, the stream loop and the retry sleeps react to either origin. `cancelledByConnector` distinguishes the two.
- **Registry**: `ActiveRequestRegistry` (`src/providers/activeRequests.ts`) holds the in-flight requests with their model, caller, start time and phase. The provider registers before the try, moves the phase to `sending` at the start of every attempt and to `streaming` once the response headers arrive, and removes the entry in its `finally`, so a finished turn is never listed. `list` hands out the stored entries, whose identity is stable, so a caller that kept one can tell whether it is still live. The registry is created at the composition root and handed to both the provider and the command.
- **Command**: `litellm-connector.cancelActiveRequest` ("LiteLLM: Cancel Active Request") lists the live requests in a QuickPick, adds a "Cancel all active requests" row when several are live, and reports when none are. Cancel all acts on the list the user saw, so a request that started while the picker was open is left running, and a request that finished meanwhile is skipped, with the user told when none was left.
- **Outcome**: the provider records the turn through `recordCancelledTurn` (`src/providers/base/requestOutcome.ts`), which reports the metric as `cancelled` and writes the transcript with status `canceled`. The provider then appends `formatConnectorNotice(...)`, which names the origin, and returns normally. Throwing would not end the turn cleanly: before any visible output the agent host answers with a 502, which the Copilot SDK runtime retries, resending the request the user just cancelled, and after visible output a generic incomplete-answer note replaces the connector's. Returning keeps the cancellation notice in the reply as an ordinary answer. A host cancellation records the same way and keeps its throw, because VS Code renders that state itself. Closing the socket is the only way the connector can stop the upstream work, so a proxy that keeps generating may still record spend.

### Token Counting

`provideTokenCount` must answer before a request is sent, while Copilot assembles the prompt to decide what fits, so it returns a local estimate and never calls the proxy. `selectTokenizer` (in `src/adapters/tokenizers/`) currently resolves to `HeuristicTokenizer` for every model: `max(ceil(chars / 3.5), ceil(words * 1.3))` for text, the same formula over `name + JSON(input)` for tool-call parts, and a byte-size estimate for images and PDFs. `HeuristicTokenizer` deliberately overestimates, so a prompt errs toward fitting.

The authoritative counts are the upstream usage numbers reported with each reply, which flow through `StreamTokenCapture` into telemetry and the estimated request cost. Do not reintroduce a per-message cache or a server round trip in `provideTokenCount`: VS Code calls it without the group configuration, so a remote count cannot be routed, and a per-message cache would hold up to 100 full message payloads, image bytes included, for the life of the process.

### Cost Tracking Pipeline

- **Pricing extraction**: `src/utils/pricingCalculator.ts` provides pure helpers to extract pricing from `LiteLLMModelInfo` (including nested `pricing` fallback), format display strings, derive price categories, and calculate request costs from token snapshots. A rate may arrive as a number or as a decimal string; `toFiniteNumber` accepts a string only when it is a plain decimal literal, so hex, `NaN`, `Infinity`, and an overflow are refused.
- **Model picker pricing surfaces**: `src/providers/liteLLMProviderRegistry.ts` maps per-token LiteLLM pricing to VS Code per-1M fields (`inputCost`, `outputCost`, `cacheCost`, `cacheWriteCost`, `priceCategory`) and sets `pricing` for compact labels.
- **Fallback picker detail/tooltip**: when enabled by `displayPricingInPicker`, `toVSCodeInfo()` appends compact pricing to `detail` and appends a pricing breakdown to `tooltip` for environments where hover pricing tables are unavailable.
- **Price category strategy**: `derivePriceCategory()` categorizes by `maxCost` (highest per-1M input/output cost) using thresholds `<=10` low, `<20` medium, `<=100` high, otherwise very_high.
- **Token snapshot cost fields**: `src/adapters/streaming/streamTokenCapture.ts` stores flat estimated fields (`estimatedInputCost`, `estimatedOutputCost`, `estimatedTotalCost`) on `TokenSnapshot`. `completionTokens` is the upstream `completion_tokens` when the gateway reported one, otherwise the local text estimate with thinking included. `outputTokens` is what the request produced: that upstream count, or the local text plus tool-call estimate when there is none. The usage payload, the estimated cost, and the telemetry metric all read `outputTokens`. `resetAccumulation()` folds the attempt being replaced into a per-request spend total before clearing the estimator, and `getSpendSnapshot()` reports the last attempt plus those totals; the metrics, the final usage line and the transcript read that, because the proxy bills every attempt a retry ran, while the usage part sent to VS Code stays one attempt's numbers because the host reads it for context size. An attempt a retry replaced contributes its prompt only when it reached the proxy: a completed header wait proves it did, and a failure outside the connect phase counts as reached because the proxy may already have billed it. The attempt the turn ended on is counted too, unless it is marked unbilled, which a connect-phase failure, a 4xx refusal or an attempt that never carried a request to the transport earns, because the proxy recorded no cost for any of them. `sawUpstreamUsage` is folded the same way rather than inferred from the prompt count, so a retried turn on a gateway that never streamed usage still reports an estimate as an estimate.
- **Cache usage parsing**: `src/adapters/streaming/usagePayload.ts` resolves `cache_creation_input_tokens` (cache write) and `cache_read_input_tokens` (cache read) from `prompt_tokens_details`, the plural `input_tokens_details`, the singular `input_token_details`, or the top-level mirrors (in that precedence). `StreamTokenCapture` bills cache-write tokens at the cache-write price and cache-read tokens at the cache-read price, and Snapshots carry the separate write/read tallies.
- **Cache-write tiers**: `prompt_tokens_details.cache_creation_token_details` carries LiteLLM's split between five-minute and one-hour cache writes. `calculateRequestCost` prices the one-hour tokens at `cache_creation_input_token_cost_above_1hr` (a missing key bills zero) and the five-minute tokens at the base cache-write rate. A tier the reported split omits is billed as zero rather than inferred from the total, which is how LiteLLM reads the same details. Without the split, every cache-write token uses the base rate.
- **Tiered pricing**: LiteLLM charges a higher rate once the prompt passes a declared threshold. `extractPricing` reads the thresholds from the `input_cost_per_token_above_<N>k_tokens` / `_above_<N>_tokens` keys alone, then reads each other category at those same thresholds, so an output-only key never moves a request onto a tier. Service-tier variants (`_auto`, `_flex`, `_priority`) are ignored, because the connector sends no `service_tier` and those rates can never apply. `calculateRequestCost` picks the highest threshold the prompt is larger than, uses that tier's rates for every category, and falls back to the base rate for a category the tier omits. The picker surfaces keep showing base rates.
- **Usage payload enrichment**: usage DataParts include `estimated_input_cost`, `estimated_output_cost`, and `estimated_total_cost` in `OpenAIUsagePayload` for downstream consumers, while remaining compatible with VS Code's required usage fields.
- **One report shape for every outcome**: `src/providers/base/usageReport.ts` turns a request's spend snapshot into the metric and `[TokenUsage][Final]` fields, so a failed or cancelled turn reports the same totals a successful one does. A zero counter becomes an absent field, because a reported zero cannot be told from a missing count. `src/utils/telemetry.ts` carries the flat estimated cost fields in `IMetrics` and logs each finished request through `LiteLLMTelemetry.reportMetric()`.
- **Numeric handling**: scientific-notation pricing values are supported as native `number`. `calculateRequestCost()` normalizes floating artifacts with fixed precision while display formatting handles human-readable rounding.

### BackendRegistry Contract

The `BackendRegistry` (class `LiteLLMProviderRegistry` in `src/providers/liteLLMProviderRegistry.ts`) is the **single source of truth for backends and their associated models**. It owns the discovery HTTP fetch, the per-group namespacing, the change detection, and the per-model capability cache.

The contract is **public read, internal write**:

- **Public surface (read + ingress)**:
  - `discoverModels(options, token)`: the only way for VS Code (or any consumer) to fetch a model list and populate the registry. The registry owns the HTTP fetch, the namespacing (`<routing>/<rawModel>` ids), and the change detection. Consumers see a single ingress that returns the model list, updates the registry, and fires the change event as a unit. Discovery applies LiteLLM's paused-model listing rule (see `toListableDeployments` in `src/providers/base/pausedModelListing.ts`): deployments with `model_info.blocked === true` are dropped, each public `model_name` is listed once from its first live deployment, and a name whose every deployment is paused is hidden. The registry builds its cache keys with `toBackendIdentityKey` (`src/providers/base/backendIdentity.ts`) and classifies refresh failures with `isTransientDiscoveryFailure` (`src/providers/base/discoveryFailure.ts`).
  - `lookup(id)`: resolve a namespaced id to its routing entry (`{baseUrl, apiKey, rawModelName, routingIdentity}`). This is the fallback for a model object the registry did not produce.
  - `lookupInfo(info)`: resolve the exact model object VS Code passes back at request time. This is the primary response-time path, because two groups on the same host produce the same namespaced ids but different credentials. The registry records each object in a `WeakMap` as it returns it from discovery. Known limitation: a discovery that a reload superseded still hands VS Code the model objects it built, and those were not recorded, so their `lookupInfo` misses and falls back to the id, which resolves to whichever group wrote that id last. Two provider groups on one host are therefore only safe once each has completed a discovery that no reload superseded.
  - `extractRawName(id)`: strip the routing prefix from a namespaced id.
  - `getModelInfo(id)`: reads the per-model capability cache. Discovery writes it under the same epoch guard as the response cache, so a superseded discovery never overwrites what the newer one derived. This is NOT a model-list cache. It caches the capability info for known models and feeds the request hot path. Ids are per host, so two groups on one host share these entries.
  - `clearDiscoveryCaches()`: wipes the discovery response cache and every backend's backoff history, and bumps the discovery epoch, which is what a model reload uses. The routing table and the per-model capability cache survive it.
  - `recordUnsupportedParameter(modelId, param)` / `getUnsupportedParameters(modelId)`: the in-session store of parameters a live rejection taught the client to strip. Keyed by the namespaced picker id, because a learned limit describes one proxy's model config. The transport wires the client's strip-and-retry callback into `recordUnsupportedParameter`; the request builder reads `getUnsupportedParameters` to skip re-sending what a model already rejected. Only connector-added parameters (the `cache_control` marker and the `cache` directive) are recorded: a model parameter the proxy's `/model/info` claimed to support is surfaced to the user instead of being stripped. `clearUnsupportedParameters()` forgets them on a user-initiated reload.
  - `onDidChange`: fires when a backend's model set has actually changed. The base provider subscribes once and forwards to VS Code's `onDidChangeLanguageModelChatInformation`.

- **Internal surface (write, NOT part of the public contract)**:
  - `setModelsForBackend(backendKey, baseUrl, apiKey, routingIdentity, models)`, `getModelsForBackend(backendKey)`, `getModelIdsForBackend(backendKey)`: internal write/read, used only by `discoverModels` itself for change detection and stale fallback. They are TypeScript `private` and MUST NOT be called from outside the class. Tests that need to seed a known (id to backend) mapping cast via `unknown` to a typed test seam. `backendKey` is the backend identity: the server URL plus an API-key hash suffix, so two groups on one host keep separate change-detection state.

**Why merge discovery into the registry?** The previous design kept `ModelDiscovery` as a separate class and the registry as a pure data structure. The base provider had to call `modelDiscovery.discover(...)`, then `registry.setModelsForBackend`, then check `registry.getModelIdsForBackend` for change detection, a three-step orchestration that was easy to get wrong (write-before-compare silently broke change detection). With the merge, `discoverModels` is the only call site that needs to know the write protocol exists, and consumers see a single ingress.

**Short-lived discovery cache**: the registry keeps a TTL-bound response cache keyed by backend identity (the server URL with trailing slashes trimmed, plus a hash suffix of the API key) rather than by host alone. Cache entries are invalidated by `clearDiscoveryCaches()` and manual reloads. Set `discoveryCacheTtlMs=0` to disable caching entirely.

**Stale-while-error**: a refresh that fails for a transient reason (network, timeout, 5xx, anything except a 400/401/403/404 response) returns the models this backend delivered last time, copied with a warning `statusIcon` and `warningText` so the failure stays visible in the picker. The stale list wins even after the failure threshold, because blocking a group that still has models would drop the model choice of a running chat session. A misconfigured group (400/401/403/404) returns an empty list so the real error is not hidden. A group with no prior successful discovery does the same. Those failures also log a `discovery.failed_without_last_known` warning naming the reason and the server URL, and once the failure threshold blocks the group it logs `discovery.blocked` with the same reason, because the `Blocked` error is thrown by the layer that also has to record it. A cancelled discovery is not a failure: it returns the last known models unmarked and leaves the backoff untouched.

**Backoff is per backend**: `sharedDiscoveryBackoff` keeps one `DiscoveryBackoffController` per backend identity, so a dead group's failures cannot delay or block another group's discovery, and a successful discovery clears that backend's history. Once a backend is blocked, only the group with nothing to serve receives the `Blocked` error. The backoff wait stops when VS Code cancels the discovery call.

**Change notifications are immediate**: `discoverModels` fires `onDidChange` as soon as a backend's model id set differs from its prior delivery, with no debounce and no minimum interval. A timing setting would only delay the picker refresh the change is meant to trigger.

### External Dependencies

- **LiteLLM**: expects a compatible OpenAI-like proxy with `/chat/completions`, `/completions`, and/or `/responses` endpoints.
  - The proxy runs a custom LiteLLM fork: `kevinkwee/litellm`, branch `litellm_spend_log_growth_fixes`, checked out locally at `C:\Users\micha\Documents\Apps\litellm\litellm`. Verify every LiteLLM wire-format or behavior claim against that fork, not against upstream `BerriAI/litellm`.
  - Per-model values (context limits, effort flags, pricing, `litellm_provider`) come from the proxy's model config, which is in neither repository. Never derive a finding from the stock `model_prices_and_context_window.json`, and use synthetic `model_info` fixtures in tests.
- **GitHub Copilot Chat**: this extension is a *provider* for the official Copilot Chat extension (chat provider).
- **VS Code 1.125+** (declared in `package.json` `engines.vscode` as `^1.125.0`): required for the `languageModelChatProviders` contribution point with per-group configuration schema, the stable `LanguageModelChatProvider` API used by the unified `LiteLLMChatProvider`, the `isUserSelectable` flag on `LanguageModelChatInformation` for model picker visibility, and proper secrets encryption for provider configuration.

## Rule of Thumb

**When in doubt, choose simplicity. When trade-offs arise, follow the priority order in [Core Philosophy](#core-philosophy).**
**Build for correctness first. Optimize later. Test always.**
