---
name: pr-review
description: |
  Review GitHub pull requests for correctness, feature/config bloat,
  performance, and leaked secrets or local environment information.
  Outputs a concise summary of breaking changes and risks.
  Recommends splitting oversized PRs. Use when asked to review a PR, branch,
  or diff.
---

# PR Review

Review a pull request, branch, or diff. Use `gh` CLI to fetch PR details and diffs. Do not rely on web fetching for PR content.

## Workflow

0. **Resolve the PR target.** If the user provides a PR number or URL, use it directly. If not, resolve it from the current branch:
   - Run `git branch --show-current` to get the branch name.
   - Run `gh pr list --head <branch> --json number` to find the associated PR.
   - If multiple PRs or no PR is found, ask the user to clarify.
   - Use the resolved PR number for all subsequent steps.

1. **Fetch the PR.** Run `gh pr view <number-or-url> --json title,body,files,state,mergeable,reviewDecision,additions,deletions,changedFiles` to get metadata, then `gh pr diff <number-or-url>` for the full diff. Read the PR description (body) carefully.
2. **Verify description vs. changes.** Compare what the PR description claims against the actual diff:
   - Every feature/fix mentioned in the description must have corresponding code changes.
   - Every non-trivial code change (new files, new public APIs, removed logic) must be mentioned or implied in the description.
   - Flag missing details: e.g., the body says "fix auth bug" but the diff also adds a new config flag and changes the database schema.
   - Flag misleading claims: e.g., the body describes a small refactor but the diff adds an entirely new module.
3. **Inspect key files.** For non-trivial changes, read the full source of affected files to understand context the diff alone hides.
4. **Independently verify the changes** when practical (see "Independent Verification" below).
5. **Evaluate against criteria** (see below).
6. **Output the summary** (see format below).

## Independent Verification

Don't take the PR's word for it — tests passing is evidence, not proof. Tests written in the same PR often encode the same misunderstanding as the code. When practical, verify the claimed behavior yourself:

- **Check out the PR branch** (`gh pr checkout <number>`) and exercise the changed behavior directly: run the CLI command, call the function in a REPL or scratch script, hit the endpoint, reproduce the bug the PR claims to fix and confirm it's gone.
- **Verify the bug existed before.** For bug fixes, confirm the broken behavior on the base branch first — otherwise you can't tell whether the fix does anything.
- **Probe edge cases the tests skip:** empty inputs, boundary values, error paths, the states flagged in the criteria below.
- **Read test assertions skeptically:** do they assert the actual desired outcome, or just that the code ran? Watch for tests that mock away the very thing the PR changes.

Only do this when it's practical. Skip independent verification when:

- The change has no runtime surface to exercise (docs, comments, formatting, pure renames).
- Setup cost is prohibitive: the change needs credentials, external services, production data, or infrastructure you don't have.
- The change is mechanical and low-risk (dependency bumps with no API changes, generated code).

When you skip it, don't pretend otherwise — note in the summary that the review was static-only and why. When you do verify, state what you ran and what you observed, not just "verified."

## Criteria

### Correctness

- Logic errors, off-by-one, null/undefined paths, race conditions, error handling gaps
- Type safety: missing type constraints, `any` abuse, broken generics
- Regression risk: does the change break existing callers, public APIs, or documented contracts?
- Test coverage: are new code paths tested? Are existing tests still relevant?

### Test Value

Not all tests are worth their cost. Review added tests for whether they actually catch regressions or encode real behavior:

- **Tests that don't add value:** tests that only restate the implementation (mirror the code's structure and assert it did what it just did), assert trivial invariants (`not null`, `length > 0`), or mock away the behavior under test so they can never fail for the right reason. Flag them as noise that adds maintenance burden without reducing risk.
- **Unit tests where integration/e2e belongs:** outside of core algorithms (pure logic, parsers, state machines, data transformations, numerical code), most bugs live at boundaries — framework wiring, config loading, serialization, network/DB interactions, module composition. Prefer integration/e2e tests there over tests that mock collaborators to exercise a unit in isolation. Flag unit tests glued to internals (private methods, implementation details, specific call sequences) that should be replaced by a coarser test through the real public surface.
- **Coverage-chasing tests:** tests added to move a coverage number rather than to protect a real code path. Signal: they exercise happy-path branches already covered by existing tests, or assert on incidental details (exact log strings, internal field order) that lock in implementation rather than contract.
- **Where unit tests *do* belong:** core algorithms and pure logic with well-defined inputs/outputs and many edge cases — these are exactly where focused unit tests pay off, and their absence is worth flagging.

When flagging, suggest the replacement: drop the test, or replace it with an integration/e2e test that exercises the behavior through the real entry point.

### Description Alignment

- The PR description must accurately reflect all changes in the diff.
- If the description omits significant changes (new endpoints, schema changes, dependency upgrades, breaking API changes), flag them.
- If the description claims changes that are not present in the diff, flag the mismatch.
- If the description is vague ("misc fixes", "updates") while the diff is substantial, call it out.

### State and Enum Modeling

- **One dimension per enum:** each enum/status field should represent a single axis of meaning. Flag cases where a state conflates two independent concerns (e.g., a `status` field mixing "is this approved" with "is this archived" — that's two booleans wearing one enum).
- **No overloaded members:** flag values that are reused to signal different things in different contexts (e.g., `null`/`"pending"`/`-1` each meaning something different depending on which code path reads them), or a single member standing in for multiple distinct real-world states (e.g., `"inactive"` meaning both "never activated" and "deactivated after use" when callers need to distinguish them).
- **Exhaustive and non-overlapping:** the set of values should cover every state the domain can actually be in, with no two values describing the same underlying condition. Watch for missing states that get bolted on later as a stringly-typed workaround (e.g., a `notes` or boolean flag added beside the enum instead of extending it).
- **Exhaustiveness at the call site:** switch/match statements over the enum should handle every member explicitly (or have a clearly-intentional default); a new enum value added without updating existing switches is a correctness risk, not just a style nit.
- **Derived vs. stored state:** if a "state" can be computed from other fields (e.g., `isExpired` from a timestamp), flag storing it redundantly as its own enum member — it can drift out of sync.
- **Naming clarity:** state names should describe what *is true now*, not a past action or transition (e.g., prefer `archived` over `deleted` if the record still exists and is just hidden).

### Implicit vs. Explicit Behavior

Explicit behavior should be preferred whenever possible. Call out places where behavior is implicit instead of explicit:

- **Hidden defaults:** behavior that depends on an unstated default (e.g., a function silently falling back to a default value, region, or config when an argument is omitted) instead of requiring the caller to state intent
- **Magic values and conventions:** behavior triggered by naming conventions, file locations, environment variables, or sentinel values (`null`, `-1`, empty string) rather than an explicit parameter or setting
- **Implicit type coercion and truthiness:** logic that relies on coercion or loose truthiness checks where an explicit comparison would state the intended condition
- **Side effects and action at a distance:** functions that mutate shared state, auto-register handlers, or change behavior elsewhere without the call site making that visible
- **Implicit ordering dependencies:** code that only works if callers invoke things in a particular order, without enforcing or documenting that order
- **Silent fallbacks:** catch-and-continue or default-on-error paths that mask failures instead of surfacing them explicitly

When flagging, suggest the explicit alternative (a required parameter, a named constant, an explicit check, a raised error).

### Special Cases

Look for special cases: branches, early returns, or lookup entries that handle specific values, inputs, or callers differently from the general path (e.g., `if user.id == 42`, `if region == "eu-west-1"`, a hardcoded allowlist, a one-off flag check). For each one, understand why it exists before accepting it:

- **Is it actually needed?** Confirm the general path fails for this case. Often a special case papers over a bug in the general logic, and fixing that bug removes the need for the branch.
- **Why only these cases?** If the code handles `A` and `B` specially, ask what makes them different from `C` and `D`. A special case usually implies a category; check whether other members of that category are silently unhandled.
- **Is the rationale recorded?** The reason for a special case should be in a comment, the PR description, or a linked issue. An unexplained special case becomes untouchable code that nobody dares to remove.
- **Does it belong in data or config?** A growing list of hardcoded cases may be better expressed as a property of the data (a field, a type, a capability) than as branches in code.
- **Is it tested?** Each special case is a distinct code path. Confirm a test covers it and that the test states why the case is special.
- **Will it go stale?** Special cases for a specific customer, migration, date, or temporary incident should have a removal condition or a tracking issue.

When flagging, ask the author the specific question (why this case, why only these cases) and suggest the general alternative if one exists.

### Technical Solutions to Human Problems

Treat code that tries to solve a human or process problem with a technical mechanism as a likely antipattern. The root cause is usually communication, ownership, process, or trust, and the code only hides the symptom while adding permanent complexity.

Signals to look for:

- **Guarding against teammates:** checks, locks, or validations that exist because one team or person keeps misusing an API, instead of fixing the contract or talking to them (e.g., a runtime check that rejects calls from a specific service).
- **Encoding a process in code:** approval gates, manual-override flags, or workflow states added because people skip a step, when the real fix is a review process, a checklist, or a clear owner.
- **Compensating for unclear ownership:** retry loops, reconciliation jobs, or "self-healing" logic that cleans up after another system nobody owns or nobody will fix.
- **Working around missing communication:** compatibility shims, duplicate code paths, or feature flags kept alive because coordinating a change with another team feels harder than writing code.
- **Policing behavior:** linters, hooks, or CI rules added in response to one incident, with no agreement from the team that the rule is the right norm.
- **Tooling instead of a decision:** configuration knobs or abstractions added because stakeholders disagree, so the code supports every option instead of someone making a choice.

For each case, ask:

- What human or organizational problem caused this change?
- Did anyone try to solve that problem directly (a conversation, a documented contract, an owner, a process change)?
- Who will maintain this mechanism, and will it still make sense after the people or situation change?

Not every case is wrong. Automation that enforces a norm the team already agreed on (e.g., a formatter, a required CI check) is legitimate. Flag the change when the technical mechanism is a substitute for a missing agreement, not the enforcement of one. When flagging, name the underlying human problem and suggest the non-code action (talk to the owning team, document the contract, assign an owner, make the decision) alongside or instead of the code.

### Implementation Approach (new features only)

For PRs that introduce new features (as opposed to pure refactors, bug fixes, dependency bumps, docs, or formatting), produce an *independent* explanation of how the change is implemented — not a restatement of the PR description. Read the actual code and describe it in your own terms so a reviewer can sanity-check the approach without reading every line.

Cover what's actually relevant to the change (not every item applies to every feature; omit the irrelevant ones):

- **Algorithms and data structures:** the core logic — what algorithm is used, what data structures carry the state, why those choices fit the problem (or don't). Note complexity where it matters.
- **Control flow and state transitions:** how the feature moves through its states, where decisions branch, where state is held and mutated, and what invariant (if any) the design relies on.
- **Integration with the existing system:** how the new code connects to what's already there — entry points, call sites, shared modules, framework hooks, persistence, configuration, and anything the feature depends on or alters. Reference the existing code by file and line.
- **Boundaries and contracts:** what the feature assumes about its inputs and downstream consumers, where it crosses module/service boundaries, and whether those contracts are explicit.
- **Concurrency and ordering:** any reliance on ordering, locking, queues, or eventual consistency, and the failure modes if those assumptions break.
- **Notable design tradeoffs:** places where the implementation picked one of several viable approaches — name the alternative considered implicitly, if it matters for review.

This section is your own account of the implementation, not a summary of the PR body. If the PR description's explanation of approach conflicts with what the code actually does, call that out here.

### Missed Existing Abstractions

For new features or logic, check whether the codebase already has abstractions that would serve the same purpose. This requires reading code outside the diff — look at the broader module, sibling files, shared utilities, base classes, middleware, and established patterns.

- **Reimplemented patterns:** new code that duplicates logic already available in a utility function, helper, base class, or shared module (e.g., hand-rolled auth check when a middleware already exists, manual pagination when a helper is available)
- **Parallel types:** a new type, interface, or struct that shadows an existing one with the same shape or intent, instead of reusing or extending it
- **Bypassed middleware/hooks/interceptors:** business logic that manually replicates what a framework hook, middleware, interceptor, or decorator already provides
- **Inconsistent conventions:** new code that follows a different pattern from what the rest of the codebase uses (e.g., callbacks where the project uses async/await, manual resource management where a context manager or defer exists)
- **Library ecosystem:** new dependencies added when existing dependencies already solve the problem

When flagging, reference the existing abstraction (file + line) and suggest how the new code could use or extend it instead.

### Duplicated Logic

Check for non-trivial logic repeated across the diff or copied from existing inline code elsewhere in the codebase that should be extracted into a shared function or helper:

- **Intra-PR duplication:** identical or near-identical logic repeated across multiple functions, branches, or files in the PR (e.g., validation sequences, query building, error mapping, data transformations)
- **Cross-codebase inline duplication:** new code that repeats inline logic already present in another file where no shared helper exists yet
- **Drift-prone variants:** copy-pasted blocks that differ only by a parameter, field name, or constant — these tend to diverge silently when a bug is fixed in one copy and missed in the others

Do not flag coincidental similarity. Skip extraction when:

- Two blocks look similar today but represent independent domain concepts that will evolve on different axes.
- The repeated code is trivial (one or two straightforward lines) where a helper adds indirection without reducing complexity.
- The duplication is in test setup where explicit inline code keeps each test self-contained and readable.

When flagging, reference all duplicate locations (file + line), explain what varies between them, and suggest the shared function and where it should live.

### Feature and Config Bloat

- **Scope creep:** does the PR mix unrelated changes, or add features beyond the stated goal?
- **Unnecessary abstractions:** premature generalization, layers with no current consumer
- **Config sprawl:** new flags, settings, or knobs that solve a single case instead of simplifying the default
- **Dead code:** imports, branches, or parameters that exist only for a hypothetical future use
- **One more rule of thumb:** if a change could be a separate PR without coordination cost, flag it

### Performance

- Complexity changes: new O(n²) patterns, unnecessary allocations, synchronous blocking in async paths
- Network and I/O: extra roundtrips, missing batching, unbounded reads, missing caching
- Startup and memory: eager initialization, unbounded growth, missing cleanup

### Documentation

- **Missing docs:** public API changes, new config flags, new commands, or behavioral changes should be reflected in documentation
- **Stale documentation:** existing docs that contradict the new behavior (e.g., outdated examples, removed flags still listed, changed defaults not noted)
- **README / usage updates:** if the PR changes how users interact with the project, the README or usage docs should be updated accordingly
- **Changelog:** significant changes should have a corresponding entry; a version bump **requires** a changelog entry describing what changed

### Leaked Secrets and Local Environment Information

- **Hardcoded secrets:** API keys, tokens, passwords, private keys, connection strings, certificates, signing keys, or any credential-like value committed directly in source code
- **Accidental leaks in diffs:** secrets visible in removed lines (even if added in a later commit), config files with real values, or dumped logs/stack traces containing sensitive data
- **Environment-specific paths:** absolute local filesystem paths (e.g., `/Users/...`, `C:\...`, `/home/...`), machine hostnames, internal IPs, or localhost URLs committed in config, logs, or tests
- **Machine-specific identifiers:** device IDs, serial numbers, internal service endpoints, or cloud account IDs
- **Unsafe patterns:** `gitignore` files that should exclude but don't (`.env`, `*.pem`, `secrets.json`, etc.), or config files that should be templated but contain real values

## PR Size Gate

Before deep review, assess scope. The goal is reviewability, not hitting a number. Use judgment:

- Count changed lines **excluding documentation files** (e.g., `*.md`, `*.rst`, `*.txt`, `docs/**`, `README*`, `CHANGELOG*`). Around 1500 changed lines (excluding docs) is a rough guideline, not a hard cutoff. A 1200-line PR touching core architecture may need splitting; a 1800-line PR of straightforward renames and formatting does not.
- **Touches more than 3 subsystems or domains** without a single unifying change: recommend splitting
- **Mixes refactoring with new features or bug fixes:** recommend splitting
- **Has no clear single-purpose description:** recommend splitting
- **Complexity matters more than line count.** If the logic is dense, interdependent, or hard to follow, recommend splitting even under the guideline. Conversely, large but mechanical changes (migrations, renames, formatting) are fine above it.

When a PR should be split, say so upfront. Suggest concrete split boundaries (e.g., "extract the logging refactor into its own PR") rather than just saying "this is too big."

## Output Format

Produce a short summary. No preamble, no filler. Use this structure:

```
## PR Review

**Scope:** <one-line summary of what the PR does>

**Verification:** <what was independently exercised and observed, or "static review only" with the reason>

### Implementation Approach
- <only for PRs introducing new features: an independent explanation of the implementation — algorithms, data structures, control flow, integration with the existing system (with file and line references), boundaries, concurrency, and notable design tradeoffs. Omit the whole section for refactors, bug fixes, dependency bumps, docs, and formatting changes.>

### Breaking Changes
- <list breaking changes, or "None">

### Risks
- <list risks with severity: HIGH / MEDIUM / LOW>

### Documentation
- <flag missing, stale, or outdated documentation, or "None">

### Secrets and Environment Leaks
- <flag any leaked secrets, credentials, or local environment information with file and line references, or "None">

### Findings
- <correctness issues, with file and line references>
- <implicit behavior that should be explicit, with the suggested explicit alternative>
- <unjustified or incomplete special cases, with the question for the author and the general alternative>
- <technical solutions to human or process problems, with the underlying problem and the suggested non-code action>
- <duplicated logic that should be extracted into a shared function, with all locations and the suggested helper>
- <bloat or scope concerns>
- <performance concerns>

### Description Alignment
- <describe mismatches between the PR body and the actual diff, or "PR description accurately reflects changes">

### Split Recommendation
- <recommend splitting with concrete boundaries, or "Not needed — PR is appropriately scoped">
```

Keep findings to the top 5–8 items. If the PR is clean, say so explicitly. Omit entire sections that have no items rather than writing "None" for everything.
