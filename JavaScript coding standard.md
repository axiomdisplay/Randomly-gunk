
# JavaScript Engineering Standard

**Document ID:** AJS-001  
**Version:** 1.0  
**Status:** Mandatory engineering standard  
**Language:** JavaScript (ECMAScript)  
**Primary objective:** Maximum practical correctness, security, maintainability, and runtime efficiency.

---

# 1. Governing principles

Every line of production JavaScript MUST satisfy the following priorities, in order:

1. **Correctness:** The program must implement its specified behavior.
2. **Security:** The program must not expose users, systems, or data to avoidable risks.
3. **Reliability:** The program must behave predictably under valid, invalid, and exceptional conditions.
4. **Performance:** The program must meet its performance requirements without compromising the preceding requirements.
5. **Maintainability:** Another competent engineer must be able to understand, verify, and modify the implementation.
6. **Simplicity:** The implementation must contain no unnecessary complexity, abstraction, dependency, or functionality.

These priorities are mandatory.

A shorter implementation is not automatically better. A clever implementation is not automatically better. A highly abstract implementation is not automatically better.

Code quality is determined by correctness, measured performance, clarity, and the ability to verify the implementation.

## 1.1 Normative terminology

- **MUST / MUST NOT:** Absolute requirement. Violations block acceptance.
- **SHOULD / SHOULD NOT:** Strong requirement. Departures require a documented technical justification.
- **MAY:** Permitted when appropriate.
- **PROHIBITED:** Explicitly forbidden.
- **ACCEPTANCE GATE:** A check that must pass before code can be merged or released.

## 1.2 Zero-slop requirement

The following are prohibited in production code:

- Placeholder implementations.
- Pseudocode presented as working code.
- Artificial complexity.
- Unnecessary abstractions.
- Unexplained constants.
- Dead code.
- Unused variables, imports, or dependencies.
- Duplicate business logic.
- Silent error handling.
- Unnecessary allocations.
- Unnecessary dependencies.
- Suppressed lint or type-checking errors.
- Unverified performance claims.
- Unnecessary comments that merely restate the code.
- Functions that conceal multiple unrelated responsibilities.
- Defensive code without an identified failure mode.
- Clever syntax that makes behavior harder to understand.
- Incomplete implementations presented as finished.

Every implementation MUST have a specific purpose and a defensible reason for its existence.

---

# 2. Project and environment requirements

Before writing or modifying code, the AI MUST establish the project's execution environment.

It MUST inspect the relevant existing configuration, including:

- `package.json`.
- Lockfile.
- Module configuration.
- JavaScript runtime and version.
- Browser compatibility requirements, where applicable.
- Build configuration.
- Existing lint configuration.
- Type-checking configuration.
- Existing tests.
- Existing architectural conventions.
- Relevant API contracts.

The AI MUST NOT invent runtime capabilities, package APIs, environment variables, or project architecture.

## 2.1 Supported runtime

Every project MUST explicitly identify its execution environment.

Examples include:

- Browser JavaScript.
- Node.js.
- Deno.
- Bun.
- Embedded JavaScript runtimes.

The project MUST pin and document its supported runtime versions.

Code MUST NOT depend on an API merely because it exists in the latest ECMAScript specification. The API must exist in the project's actual supported runtime.

## 2.2 Language configuration

Production code MUST use ECMAScript modules unless a documented runtime or integration constraint requires another module system.

The project MUST use an explicit, consistent module configuration.

Mixing CommonJS and ECMAScript modules without a documented interoperability requirement is prohibited.

All project source files MUST use the configured module system consistently.

---

# 3. Type safety

JavaScript is dynamically typed. That is not an excuse for allowing uncontrolled types throughout a codebase.

The project MUST use static type checking for maintained JavaScript code.

The preferred approach is:

- JavaScript source files.
- JSDoc type annotations.
- TypeScript compiler in JavaScript-checking mode.
- Strict compiler options.
- No TypeScript output required for ordinary JavaScript projects.

The type checker MUST run in CI.

## 3.1 Type requirements

1. Public functions MUST declare their expected parameter and return types.
2. Nontrivial internal functions SHOULD declare their parameter and return types.
3. Public data structures MUST have documented shapes.
4. External data MUST be treated as untrusted until validated.
5. Unknown input MUST be represented as `unknown`, then narrowed.
6. Type assertions MUST NOT be used to bypass actual validation.
7. The AI MUST NOT invent types that contradict runtime behavior.
8. Nullable and optional values MUST be represented explicitly.
9. Functions MUST NOT silently return different unrelated types.
10. Public APIs MUST document their failure behavior.

The use of `any` is PROHIBITED.

The following directives are PROHIBITED:

- `@ts-ignore`
- `@ts-nocheck`
- Unjustified `@ts-expect-error`
- Any equivalent mechanism intended to conceal a type error.

An incorrect type definition MUST be fixed at its source or isolated behind a correctly typed boundary.

## 3.2 Type example

Preferred:

```javascript
/**
 * Calculates the total price of an order.
 *
 * @param {number[]} prices
 * @returns {number}
 */
export function calculateTotal(prices) {
    let total = 0;

    for (const price of prices) {
        if (!Number.isFinite(price) || price < 0) {
            throw new RangeError("Invalid price.");
        }

        total += price;
    }

    return total;
}
```

This example demonstrates explicit contracts. A production implementation must also establish whether floating-point arithmetic is appropriate for its actual monetary requirements.

---

# 4. Variables and state

## 4.1 Variable declarations

The following rules are mandatory:

- `const` MUST be used by default.
- `let` MUST be used only when reassignment is required.
- `var` is PROHIBITED.
- Implicit global variables are PROHIBITED.
- Variables MUST be initialized before use.
- Variables MUST have meaningful names.
- Variables MUST have the narrowest practical scope.
- Variables MUST NOT be reused for unrelated purposes.
- Mutable state MUST be minimized.

Example:

```javascript
const maximumRetries = 5;
const requestTimeoutMs = 3000;

let currentAttempt = 0;
```

The names communicate intent. The values are centralized rather than scattered throughout the implementation.

## 4.2 Naming

Names MUST communicate purpose.

Use:

- `camelCase` for variables and functions.
- `PascalCase` for classes and constructors.
- `UPPER_SNAKE_CASE` for module-level constants representing fixed configuration or policy.
- Descriptive names for public APIs.
- Consistent domain terminology.

Prohibited naming includes:

```javascript
const x = getData();
const temp = calculate();
const thing = process();
const value2 = execute();
```

Single-character names are permitted only for conventional, tightly scoped mathematical or iteration variables where their meaning is immediately evident.

## 4.3 Magic values

Magic numbers and magic strings are PROHIBITED.

A domain-specific value MUST be named or derived from an authoritative source.

Prohibited:

```javascript
if (attempts > 5) {
    // ...
}

setTimeout(retry, 3000);

if (status === 403) {
    // ...
}
```

Preferred:

```javascript
const MAXIMUM_ATTEMPTS = 5;
const REQUEST_TIMEOUT_MS = 3000;
const HTTP_FORBIDDEN_STATUS = 403;

if (attempts > MAXIMUM_ATTEMPTS) {
    // ...
}
```

The same rule applies to:

- Timeout durations.
- Retry counts.
- Buffer sizes.
- Limits.
- Thresholds.
- HTTP status codes.
- Application status identifiers.
- Business rules.
- Bit masks.
- Configuration values.
- Domain-specific string identifiers.

Mathematical primitives such as `0` and `1` MAY appear directly in obvious initialization, indexing, and iteration operations. They MUST NOT conceal domain-specific meaning.

A named constant MUST have a meaningful name. Renaming a magic number to `VALUE_1` does not solve the problem.

---

# 5. Functions and architecture

## 5.1 Single responsibility

Every function MUST have one coherent responsibility.

A function MUST NOT combine unrelated operations merely because they happen to be executed in sequence.

Functions SHOULD be:

- Small enough to understand without reconstructing an entire subsystem.
- Explicit about inputs and outputs.
- Predictable.
- Testable in isolation where practical.
- Free of unnecessary side effects.
- Clearly named according to their behavior.

A function performing input validation, database access, business calculations, logging, formatting, and network communication is an architectural failure.

Separate those responsibilities.

## 5.2 Function behavior

Functions MUST NOT:

- Depend on undocumented global state.
- Modify caller-owned objects unexpectedly.
- Return inconsistent types.
- Hide significant side effects.
- Perform unrelated work.
- Silently swallow failures.
- Change behavior depending on arbitrary environmental state without an explicit contract.

Pure functions SHOULD be preferred for calculations and transformations.

Side effects MUST be isolated behind explicit boundaries.

## 5.3 Complexity limits

The project MUST measure cyclomatic complexity and cognitive complexity.

Default review thresholds:

| Metric | Target |
|---|---:|
| Cyclomatic complexity per function | 10 or less |
| Cognitive complexity per function | 15 or less |
| Maximum ordinary nesting depth | 3 |
| Responsibilities per function | 1 coherent responsibility |

Exceeding these thresholds requires decomposition or a documented technical justification.

The AI MUST NOT create meaningless helper functions solely to reduce a metric.

The objective is to reduce actual complexity, not manipulate a report.

## 5.4 Abstraction

Abstractions MUST eliminate meaningful duplication or isolate a real implementation concern.

The following are prohibited:

- One-use wrapper functions without a meaningful purpose.
- Generic frameworks for a single trivial operation.
- Excessive inheritance.
- Unnecessary design patterns.
- Abstraction layers that merely forward arguments.
- Factories that add no useful flexibility.
- Premature generalization.
- Overengineering.

Prefer the simplest architecture that correctly satisfies the requirements.

---

# 6. Control flow and language behavior

JavaScript's implicit behaviors can conceal defects. Code MUST make important behavior explicit.

## 6.1 Equality

Loose equality is PROHIBITED.

Use strict equality:

```javascript
if (userId === requestedUserId) {
    // ...
}
```

`Object.is()` MAY be used when its specific semantics are required, such as handling `NaN` or distinguishing positive and negative zero.

## 6.2 Coercion

Unintentional type coercion is PROHIBITED.

The AI MUST NOT rely on implicit conversion to make domain logic work.

Prohibited:

```javascript
const total = "10" + 5;
const enabled = !!someUnvalidatedValue;
```

Conversions MUST be explicit and validated.

## 6.3 Conditions

Conditions MUST communicate the intended test.

Prohibited:

```javascript
if (data) {
    // ...
}
```

when the actual requirement is that `data` is a nonempty array or a valid identifier.

Preferred:

```javascript
if (Array.isArray(data) && data.length > 0) {
    // ...
}
```

Truthiness checks MAY be used when truthiness is genuinely the intended contract.

## 6.4 Defaults

Use nullish coalescing for defaults where only `null` or `undefined` should trigger the default.

```javascript
const timeoutMs = configuredTimeoutMs ?? DEFAULT_TIMEOUT_MS;
```

Do not accidentally replace valid values such as `0`, `false`, or an empty string.

## 6.5 Control-flow requirements

- Nested ternary expressions are PROHIBITED.
- Unnecessary `else` branches after unconditional returns SHOULD be removed.
- Unreachable code is PROHIBITED.
- Empty conditional branches are PROHIBITED.
- Unbounded recursion is PROHIBITED.
- Infinite loops MUST have a demonstrable termination or cancellation mechanism.
- `for...in` MUST NOT be used for ordinary array iteration.
- Switch statements MUST handle all expected cases.
- A default switch branch MUST either handle unknown input explicitly or fail clearly.

---

# 7. Objects, arrays, and data handling

## 7.1 Mutation

Mutation MUST be controlled.

Functions MUST NOT unexpectedly mutate arguments or caller-owned state.

Immutable transformations SHOULD be preferred when they improve reliability and clarity.

However, the AI MUST NOT generate unnecessary copies of large arrays, buffers, or objects merely to claim immutability.

Mutation of locally owned state MAY be used when appropriate and safe.

## 7.2 Object handling

- Prototype modification is PROHIBITED.
- Modifying built-in prototypes is PROHIBITED.
- Arbitrary object properties MUST NOT be assumed to exist.
- Property access MUST account for absent or untrusted input.
- User-controlled keys MUST be handled safely.
- Objects used as unrestricted key-value dictionaries SHOULD be replaced with `Map` or another suitable structure.
- Prototype-sensitive object operations MUST be handled deliberately.

## 7.3 Arrays

Array operations MUST match the required semantics.

The AI MUST NOT use chained transformations that repeatedly traverse large collections without a reason.

For performance-sensitive operations, evaluate:

- Number of traversals.
- Intermediate array allocations.
- Memory consumption.
- Input size.
- Algorithmic complexity.

Do not replace clear array operations with complicated loops unless measurement or algorithmic analysis justifies it.

## 7.4 Input validation

All external input MUST be validated at the trust boundary.

This includes:

- Network responses.
- User input.
- File contents.
- Environment variables.
- Database records where data integrity cannot be guaranteed.
- Message payloads.
- Third-party API responses.
- Deserialized data.

Validation MUST establish the actual required properties, not merely that a value exists.

Validation SHOULD be centralized and reusable where multiple consumers share the same contract.

---

# 8. Error handling

Errors MUST be handled deliberately.

## 8.1 Mandatory rules

- Empty `catch` blocks are PROHIBITED.
- Swallowing exceptions is PROHIBITED.
- Returning fake success after failure is PROHIBITED.
- Logging an error and continuing as if the operation succeeded is PROHIBITED.
- Catching an error without handling, translating, or adding useful context is PROHIBITED.
- Error messages MUST identify the failed operation sufficiently for diagnosis.
- Sensitive information MUST NOT appear in error messages or logs.
- Error propagation MUST preserve useful original context.

Preferred:

```javascript
try {
    await saveDocument(document);
} catch (error) {
    throw new Error("Failed to save document.", {
        cause: error
    });
}
```

An error MUST NOT be hidden merely because the AI cannot determine how to recover from it.

## 8.2 Error categories

Applications SHOULD distinguish between:

- Invalid input.
- Authentication failures.
- Authorization failures.
- Missing resources.
- Conflicts.
- Transient network failures.
- Permanent network failures.
- Internal implementation errors.
- Resource exhaustion.
- Cancellation and timeout.

The application MUST NOT treat every error as retryable.

## 8.3 Resource cleanup

Resources MUST be released reliably.

Where appropriate, use:

- `try/finally`.
- `AbortController`.
- Explicit disposal methods.
- Runtime-specific resource management.
- Streams with correct closure behavior.

Cleanup MUST still occur when an operation fails or is cancelled.

---

# 9. Asynchronous programming and concurrency

Asynchronous code MUST have explicit lifecycle and failure semantics.

## 9.1 Promises

- Unhandled promise rejections are PROHIBITED.
- Floating promises are PROHIBITED unless their lifecycle and rejection handling are explicitly managed.
- Promises MUST NOT be created unnecessarily.
- `async` MUST NOT be added to functions without a reason.
- Promise chains MUST NOT conceal errors.
- Sequential and concurrent execution MUST be distinguished deliberately.

## 9.2 Concurrency

`Promise.all()` MUST NOT be used for arbitrarily large unbounded workloads.

Large workloads MUST use an explicit concurrency limit.

Independent operations SHOULD run concurrently where doing so is safe and materially beneficial.

Dependent operations MUST preserve their required order.

The AI MUST evaluate:

- Race conditions.
- Shared mutable state.
- Duplicate requests.
- Cancellation behavior.
- Ordering guarantees.
- Resource exhaustion.
- Partial failure.
- Retry behavior.

## 9.3 Network operations

Network requests MUST define appropriate:

- Timeout behavior.
- Cancellation behavior.
- Failure handling.
- Response validation.
- Retry policy.
- Resource limits.

Retries MUST be bounded.

Retries SHOULD use backoff and jitter where appropriate.

Non-idempotent operations MUST NOT be retried blindly.

The AI MUST NOT implement an automatic retry system that can accidentally execute the same external operation multiple times.

---

# 10. Performance engineering

Performance is an engineering requirement, not an excuse for unreadable code.

The objective is to maximize useful work per unit of time and resource consumption while preserving correctness.

## 10.1 Measurement requirement

Performance claims MUST be supported by measurements.

The AI MUST NOT claim that an implementation is faster because:

- It contains fewer lines.
- It uses fewer functions.
- It looks lower-level.
- It uses bitwise operations.
- It avoids a familiar language feature.
- It uses an assumed JavaScript engine optimization.
- It merely appears more complicated.

Performance changes MUST be measured against a relevant baseline.

## 10.2 Optimization order

Optimization MUST follow this order:

1. Eliminate unnecessary work.
2. Improve algorithmic complexity.
3. Reduce unnecessary I/O.
4. Reduce unnecessary serialization and deserialization.
5. Reduce excessive allocations and copying.
6. Improve data structures and access patterns.
7. Improve concurrency and scheduling.
8. Optimize hot paths using profiler evidence.
9. Consider lower-level micro-optimizations only when they produce measurable improvements.

An O(n) algorithm should not be replaced by an O(n²) algorithm because its implementation looks simpler.

An existing O(n²) algorithm MUST be investigated when the workload makes that complexity unacceptable.

## 10.3 Algorithmic requirements

For every substantial algorithm, the AI SHOULD identify:

- Expected input size.
- Worst-case time complexity.
- Expected time complexity where meaningful.
- Space complexity.
- Worst-case behavior.
- Relevant practical constraints.

Complexity MUST be appropriate for the workload.

No algorithm may be selected solely because it is easy to implement.

## 10.4 Allocation and memory

Unnecessary memory allocation is PROHIBITED in established performance-critical paths.

The AI MUST investigate:

- Repeated object construction.
- Repeated array construction.
- Unnecessary copying.
- Repeated parsing.
- Repeated serialization.
- Retained references.
- Unbounded caches.
- Memory leaks.
- Excessive closure retention.
- Unbounded buffering.

Reuse SHOULD be considered when it is safe and demonstrably beneficial.

Object pooling MUST NOT be introduced without evidence that it improves the actual workload.

## 10.5 Hot paths

Hot paths MUST be identified through profiling.

The AI MUST NOT assume that a function is performance-critical based on its appearance.

Once identified, hot paths SHOULD be designed to minimize unnecessary:

- Work.
- Branching.
- Allocations.
- Memory movement.
- Repeated computation.
- Expensive conversions.
- Unnecessary synchronization.

Low-level optimization MUST remain understandable and maintainable.

## 10.6 Benchmark requirements

A benchmark MUST:

1. Represent a realistic workload.
2. Use representative input sizes.
3. Measure the relevant operation.
4. Include appropriate warm-up where the runtime uses JIT compilation.
5. Repeat measurements sufficiently to detect unstable results.
6. Avoid unrelated work contaminating the measurement.
7. Verify output correctness.
8. Record the runtime and environment.
9. Compare against a baseline.
10. Report both improvements and regressions.

A benchmark result without environmental context is insufficient evidence.

## 10.7 Optimization correctness

Every optimization MUST preserve the specified observable behavior.

This includes, where relevant:

- Return values.
- Error behavior.
- Side effects.
- Ordering.
- Mutation semantics.
- Numeric precision.
- Boundary conditions.
- Asynchronous completion and rejection.
- External API behavior.

An optimization that changes required behavior is not an optimization.

For high-impact transformations, the AI SHOULD provide an explicit equivalence argument and tests covering the relevant input domain.

Performance improvements MUST NOT remove required validation, authorization checks, or error handling.

## 10.8 Performance regression gates

Projects SHOULD establish explicit budgets for:

- Execution time.
- Memory use.
- Startup time.
- Throughput.
- Latency.
- Bundle size, where applicable.
- Network requests, where applicable.

Critical regressions MUST block acceptance.

The AI MUST report tradeoffs rather than disguising them.

---

# 11. Security requirements

Security is mandatory.

## 11.1 Dynamic execution

The following are PROHIBITED in ordinary application code:

- `eval()`.
- `new Function()`.
- Dynamic code execution from user-controlled input.
- `with`.
- Unnecessary dynamic module loading.
- Runtime-generated executable source.

Any genuinely required dynamic execution mechanism must be separately reviewed and approved. User-controlled executable input is never an acceptable shortcut.

## 11.2 Injection prevention

All untrusted data MUST be handled according to its destination context.

Examples:

- DOM text MUST use safe text APIs.
- HTML insertion MUST use an appropriate sanitization mechanism when HTML is genuinely required.
- SQL statements MUST use parameterized queries.
- Shell operations MUST avoid unsafe string construction.
- URLs MUST be parsed and validated.
- File paths MUST be checked against the intended allowed directory.
- Logs MUST sanitize untrusted content where needed.

Security MUST NOT depend on replacing a few dangerous characters in arbitrary input.

## 11.3 Secrets

Secrets MUST NOT be hardcoded into source code.

Secrets MUST NOT be committed to version control.

Secrets MUST NOT be sent to client-side code unless their exposure is explicitly intended and safe.

Secrets MUST NOT be written to ordinary logs.

## 11.4 Randomness

`Math.random()` MUST NOT be used for security-sensitive randomness.

Use a cryptographically secure source provided by the supported runtime.

## 11.5 Resource exhaustion

External input MUST have appropriate size and complexity limits.

The AI MUST consider:

- Oversized payloads.
- Excessive collection sizes.
- Expensive regular expressions.
- Unbounded recursion.
- Unbounded concurrency.
- Unbounded buffering.
- Unbounded retries.
- Unbounded cache growth.

Regular expressions processing untrusted input MUST be evaluated for catastrophic backtracking risk.

## 11.6 Dependencies

Dependencies MUST be justified.

The project MUST:

- Prefer existing platform capabilities where sufficient.
- Avoid unnecessary dependencies.
- Pin dependency versions through its package manager.
- Commit and maintain the lockfile.
- Review dependency security advisories.
- Avoid abandoned or unmaintained dependencies for critical functionality.
- Review transitive dependency risk.
- Avoid installing packages merely to save a trivial amount of code.

The AI MUST NOT add a dependency without explaining why it is needed.

---

# 12. Numeric, date, and text correctness

## 12.1 Numeric operations

The AI MUST account for JavaScript's IEEE 754 floating-point behavior.

It MUST NOT assume that ordinary floating-point arithmetic is exact.

Requirements:

- Validate numeric inputs.
- Use `Number.isFinite()` where finite values are required.
- Use safe-integer validation where integer precision matters.
- Avoid implicit numeric conversion.
- Define rounding behavior explicitly.
- Avoid relying on floating-point equality where tolerance-based comparison is required.
- Use `BigInt` where arbitrary-size integer precision is required and supported.
- Never mix `BigInt` and `Number` without an explicit conversion strategy.

Financial calculations MUST use an appropriate representation that prevents unacceptable precision errors.

## 12.2 Dates and time

Date and time logic MUST explicitly account for:

- Time zones.
- Daylight saving transitions.
- Invalid dates.
- Locale requirements.
- Calendar boundaries.
- Time precision.
- Serialization formats.

Ambiguous date-string parsing MUST be avoided.

The AI MUST NOT assume that a local timestamp is UTC or that every day contains the same number of hours.

Use standard date/time APIs or an established library when its additional functionality is justified.

## 12.3 Strings and Unicode

The AI MUST NOT assume that JavaScript string length represents a user-perceived character count.

Unicode requirements MUST be considered for:

- Text truncation.
- Validation.
- Search.
- Sorting.
- Case conversion.
- User-visible character counting.

Locale-sensitive behavior MUST use explicit locale configuration when required.

---

# 13. Testing and verification

No nontrivial production change is complete without appropriate tests.

Tests are an engineering requirement, not an optional final step.

## 13.1 Unit tests

Unit tests MUST cover:

- Normal behavior.
- Boundary values.
- Invalid input.
- Failure paths.
- Important invariants.
- Regression cases.

Tests SHOULD verify externally observable behavior rather than implementation details.

## 13.2 Integration tests

Integration tests MUST be used wherever correctness depends on interactions between components, including:

- Database operations.
- Filesystem operations.
- Network calls.
- Serialization boundaries.
- Authentication.
- Authorization.
- Third-party APIs.
- Asynchronous workflows.

Mocks MUST NOT replace every real integration test.

## 13.3 Property-based testing

Property-based tests SHOULD be used for algorithms and data transformations where broad input coverage is valuable.

Tests SHOULD verify properties such as:

- Invariants.
- Round-trip behavior.
- Ordering guarantees.
- Idempotency.
- Algebraic properties.
- Boundary preservation.
- Consistency across equivalent inputs.

## 13.4 Fuzz testing

Fuzz testing SHOULD be used for parsers, serializers, protocol boundaries, complex input processing, and security-sensitive operations.

Malformed inputs MUST NOT be assumed to be rare enough to ignore.

## 13.5 Regression tests

Every confirmed bug MUST receive a regression test when technically practical.

Fixing a symptom without testing the underlying failure is insufficient.

The test MUST fail against the defective behavior and pass against the corrected implementation.

## 13.6 Test quality

The following are PROHIBITED:

- Tests that always pass.
- Tests that merely execute code without checking results.
- Tests that depend on accidental execution order.
- Tests with uncontrolled external dependencies.
- Tests that silently skip important assertions.
- Tests that validate mocked behavior instead of actual behavior.
- Tests that are disabled to make CI pass.

Coverage percentages MAY be measured, but coverage alone does not establish correctness.

Critical behavior MUST have meaningful assertions.

---

# 14. Logging and diagnostics

Production applications MUST use an appropriate structured logging mechanism.

Direct debugging output MUST NOT remain in production code.

The following are PROHIBITED in production code:

- `console.log()` debugging statements.
- `debugger` statements.
- Password logging.
- Secret logging.
- Unredacted sensitive personal information.
- Logging entire request or response bodies without a justified need.
- Silent failures.

Logs SHOULD include relevant context, operation identifiers, and appropriate severity.

Logging MUST NOT expose internal data merely because it is convenient for debugging.

---

# 15. Comments and documentation

Comments MUST explain information that is not obvious from the implementation.

Good comments explain:

- Why a non-obvious decision exists.
- Important invariants.
- Non-obvious algorithmic behavior.
- Security constraints.
- Compatibility requirements.
- Performance tradeoffs.
- External contract assumptions.

Comments MUST NOT merely translate code into English.

Prohibited:

```javascript
// Increment counter.
counter++;
```

Documentation MUST remain synchronized with behavior.

Unresolved `TODO`, `FIXME`, `HACK`, and placeholder markers are PROHIBITED in accepted production code unless they are associated with an approved, tracked issue and have an accountable owner and removal deadline.

The AI MUST NOT invent comments claiming that a behavior is guaranteed when the implementation does not establish that guarantee.

---

# 16. Dependencies and third-party APIs

Third-party APIs MUST be treated as external trust boundaries.

The AI MUST verify:

- The package exists.
- The import path is valid.
- The API exists in the installed version.
- The relevant API behavior matches the implementation.
- Error and cancellation semantics are understood.
- The dependency is compatible with the configured runtime.

The AI MUST NOT fabricate methods, properties, arguments, packages, or version compatibility.

Existing dependencies SHOULD be reused when they correctly solve the problem.

New dependencies MUST have a demonstrated benefit that justifies their maintenance, security, and runtime cost.

---

# 17. Forbidden practices

The following practices are categorically prohibited in maintained project source:

| Practice | Status |
|---|---|
| `var` declarations | PROHIBITED |
| Loose equality | PROHIBITED |
| `eval()` | PROHIBITED |
| `new Function()` | PROHIBITED |
| `with` | PROHIBITED |
| Implicit globals | PROHIBITED |
| Magic numbers and magic strings | PROHIBITED |
| Empty `catch` blocks | PROHIBITED |
| Swallowed exceptions | PROHIBITED |
| Unhandled promise rejections | PROHIBITED |
| Uncontrolled floating promises | PROHIBITED |
| Unbounded retry loops | PROHIBITED |
| Unbounded concurrency | PROHIBITED |
| Unnecessary global mutable state | PROHIBITED |
| Prototype monkey-patching | PROHIBITED |
| Debugger statements | PROHIBITED |
| Debug logging in production | PROHIBITED |
| Dead code | PROHIBITED |
| Unused imports and variables | PROHIBITED |
| Unjustified type assertions | PROHIBITED |
| `any` | PROHIBITED |
| Inline lint suppression | PROHIBITED |
| Type-check suppression | PROHIBITED |
| Disabled tests | PROHIBITED |
| Placeholder implementations | PROHIBITED |
| Fake benchmark claims | PROHIBITED |
| Unverified API usage | PROHIBITED |
| Unjustified dependencies | PROHIBITED |
| Unnecessary abstraction | PROHIBITED |
| Unmeasured performance claims | PROHIBITED |

This list is a baseline, not an exhaustive enumeration of every possible defect.

---

# 18. Linting, formatting, and static analysis

Automated enforcement MUST be used.

The project MUST maintain a centralized lint configuration and formatter configuration.

Recommended baseline tooling:

- ESLint for static analysis.
- Prettier for deterministic formatting.
- TypeScript compiler in JavaScript-checking mode for JSDoc-based type checking.
- Automated tests.
- Dependency security auditing.
- Runtime-specific performance profiling.

The tooling versions MUST be pinned or reproducibly resolved through the lockfile.

## 18.1 Lint requirements

Lint violations MUST be treated as build failures.

The following are PROHIBITED:

- `eslint-disable` comments.
- File-wide lint suppression.
- Rule-specific inline suppression.
- Ignoring entire source directories to avoid violations.
- Disabling rules merely to make code pass.
- Using warnings instead of errors to conceal unresolved violations.
- Editing configuration to weaken enforcement without an approved technical reason.

Generated files and vendor files MAY be excluded through explicit, narrowly scoped centralized configuration.

Project-authored source MUST remain fully checked.

## 18.2 Formatting

Formatting MUST be automated and deterministic.

The AI MUST NOT manually introduce inconsistent formatting.

Formatting changes MUST NOT be mixed with unrelated behavioral changes unless required.

## 18.3 CI enforcement

The CI pipeline MUST run the project's applicable checks automatically.

At minimum:

1. Dependency installation from the lockfile.
2. Formatting validation.
3. Lint validation.
4. Static type checking.
5. Unit tests.
6. Required integration tests.
7. Build validation.
8. Security and dependency checks.
9. Performance regression checks for designated critical workloads.

A failing mandatory check MUST block acceptance.

---

# 19. AI-specific engineering obligations

This section governs the AI generating or modifying JavaScript.

The AI is responsible for the quality of its proposed implementation. It MUST NOT treat generated code as an unreviewed draft that somebody else is expected to repair.

## 19.1 Before implementation

The AI MUST:

1. Understand the requested behavior.
2. Inspect relevant existing code.
3. Inspect project configuration.
4. Identify applicable runtime constraints.
5. Identify input and output contracts.
6. Identify security boundaries.
7. Identify performance-sensitive operations.
8. Identify existing tests and conventions.
9. Identify potential side effects.
10. Determine which verification steps will be needed.

For substantial changes, the AI MUST form an implementation plan before editing.

## 19.2 During implementation

The AI MUST:

- Follow this entire standard.
- Preserve existing behavior unless changes are explicitly required.
- Prefer the smallest correct architectural change.
- Reuse established project conventions.
- Validate external data.
- Keep responsibilities separated.
- Include appropriate tests.
- Avoid unnecessary dependencies.
- Avoid unrelated rewrites.
- Preserve existing public interfaces unless changes are justified.
- Avoid introducing unverified assumptions.

The AI MUST NOT:

- Invent files.
- Invent APIs.
- Invent test results.
- Invent runtime capabilities.
- Pretend unfinished work is complete.
- Replace a proper implementation with pseudocode.
- Silently remove functionality.
- Hide errors.
- Bypass project checks.
- Claim an optimization is faster without measurement.

## 19.3 After implementation

The AI MUST verify its work.

It MUST attempt all applicable checks, including:

- Formatting.
- Linting.
- Type checking.
- Unit testing.
- Integration testing.
- Build validation.
- Relevant performance benchmarks.

It MUST inspect the final changes for:

- Unintended modifications.
- Unused code.
- Unnecessary dependencies.
- Type errors.
- Missing error handling.
- Missing tests.
- Security issues.
- Performance regressions.

If a check cannot be run, the AI MUST explicitly identify it as unverified.

It MUST NOT report that tests passed unless they were actually executed and passed.

## 19.4 Required completion report

Every substantial coding task MUST conclude with:

**Implementation**
- What was implemented.
- Which files were changed.

**Correctness**
- Tests added.
- Tests executed.
- Test outcomes.
- Known limitations.

**Static analysis**
- Lint result.
- Type-check result.
- Build result.

**Performance**
- Relevant complexity analysis.
- Benchmark results, if performance was changed or materially affected.
- Any identified regression.

**Security**
- Relevant trust boundaries.
- Validation performed.
- Relevant security considerations.

The AI MUST distinguish verified facts from assumptions.

---

# 20. Exception policy

Exceptions MUST NOT become an informal way of avoiding this standard.

Correctness, security, and validation requirements MUST NOT be waived merely for convenience.

An exceptional technical constraint MUST be documented centrally with:

- The exact rule affected.
- The affected files or components.
- The technical reason.
- Why compliant alternatives are unsuitable.
- The risk introduced.
- The accountable reviewer.
- The applicable issue or tracking reference.
- An expiration or review date.

Inline suppression comments are never an acceptable exception mechanism.

A temporary exception MUST have a removal plan.

The AI MUST NOT grant itself permission to violate this standard.

---

# 21. Definition of done

A JavaScript implementation is complete only when all applicable conditions are satisfied.

| Requirement | Completion condition |
|---|---|
| Behavior | Implements the requested specification |
| Types | Static checking passes |
| Correctness | Appropriate tests pass |
| Boundaries | External input is validated |
| Errors | Failure behavior is deliberate |
| Security | Relevant security requirements are satisfied |
| Performance | Meets established workload requirements |
| Dependencies | Every dependency is justified |
| Maintainability | Responsibilities and contracts are clear |
| Linting | No unresolved violations |
| Formatting | Formatting validation passes |
| Build | Project builds successfully |
| Documentation | Relevant contracts and assumptions are documented |
| Review | No known unresolved critical defects |

No implementation may be described as fully verified when applicable checks have not been run.

---

# 22. Final engineering rule

**Correctness is mandatory. Security is mandatory. Performance must be measured. Complexity must be justified. Every implementation must be verifiable.**

The AI MUST prefer a simple, proven, well-tested implementation over a clever, speculative, or unnecessarily complicated one.

It MUST optimize aggressively when evidence identifies a bottleneck, but it MUST preserve the required behavior.

It MUST produce complete code, not plausible-looking code.

It MUST never weaken verification to make an implementation appear finished.

**The standard is not satisfied because the code looks professional. It is satisfied because the code has passed the required engineering checks.**
