# Change Workflow

## Purpose

One agreed path from a request to a shipped change: what to read first, how to classify an input,
which skill to load at each step, how to prove the change, and which gates close it. This doc owns
the step map and the concern routing.

Review lens definitions, reviewer skills, and the read-only protocol live in
[reviews.md](reviews.md). Skill sources and the installation boundary live in
[agent-skills.md](agent-skills.md). Language and package rules stay in the Go and web pattern docs.
Operations stay in [`docs/ops/`](../ops/). The system shape stays in
[`docs/architecture.md`](../architecture.md).

## Rules

1. **Start at the entry point.** Follow the root [`AGENTS.md`](../../AGENTS.md) mandatory read,
   then read the [architecture doc](../architecture.md) and the `AGENTS.md` of the scope you will
   touch.
2. **Classify every input before planning.** Use the root vocabulary: stored-data evidence, decided
   target, open decision, deferred future work. A blocking open choice goes to the owner, and its
   ruling lands in the pattern or feature doc that owns the fact.
3. **Agree the slice before the code.** State the definition of ready, the acceptance criteria, and
   the tests. Prefer one small vertical slice.
4. **Load the skill for the step.** `caveman` comes first in every session. A Go task loads
   `golang-how-to` first, then the primary concern skill and every applicable secondary at the same
   time. A web task loads `modern-web-guidance` and runs its search-and-retrieve preflight before
   writing UI; the repository browser policy in [web/toolchain.md](web/toolchain.md) rule 2 overrides
   the guide's fallback default. A skill's write or network behavior follows the step: a reviewer
   stays read-only, and the main agent owns edits, installs, and preflight retrieval. Skills advise;
   the pattern docs rule. A library-specific skill never authorizes a new dependency.
5. **Dependency updates are owner-gated.** At the start of a session, pass, batch, or slice, ask the
   owner once whether to run the Go or Bun update commands. Name the command and the manifest it
   would touch. Run it only on the owner's word (root `AGENTS.md` rule 19). Loading a
   dependency-management skill is not permission to update.
6. **Tests and docs travel with behavior.** A behavior change updates its regression test and the
   owning pattern or feature doc in the same change. `make docs-lint` stays green.
7. **Review is read-only and parallel.** The per-slice lens vocabulary, reviewer skill routing,
   shared context pack, and finding format live in [reviews.md](reviews.md). Release review adds
   pass roles and links there. Reviewers do not run gates unless the owner explicitly asks; the main
   agent runs them before the spawn and after fixes.
8. **Close with the gates.** Run `make go-fix` before a commit, then `make check`. `make docs-lint`
   is the fast documentation loop. A stable release also requires the closed whole-app review in
   [release-review.md](../ops/release-review.md). Do not commit, branch, or tag unless the owner
   asks.
9. **Keep one source of truth.** Link to the doc that owns a fact instead of restating it here.

## Pattern

### Step map

| Step                   | Read first                                                                      | Skill                                                                                                                                                  | Done when                                                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Orient                 | root mandatory read, [architecture](../architecture.md), scope `AGENTS.md`      | `caveman`; `golang-how-to` for Go; `codebase-design` for a structural question                                                                         | You can name the scope, its contracts, and the doc that owns each fact.                                                                                                                    |
| Classify and scope     | root vocabulary, the relevant pattern doc, [wire contract](../api/openapi.yaml) | `grilling` for an owner decision; `domain-modeling` for terminology only                                                                               | Every input is classified; no blocking open choice is silent; the ruling lands in its owning doc.                                                                                          |
| Diagnose (conditional) | the bug report, the scope docs, the failing path                                | `diagnosing-bugs`; `golang-troubleshooting` for a hard Go failure                                                                                      | A reproduction and a root cause exist before any fix.                                                                                                                                      |
| Research (conditional) | the question, the owning doc, primary sources                                   | `research`                                                                                                                                             | Findings land in `.scratch/` or the research home the owning doc names; never a new doc kind.                                                                                              |
| Design                 | pattern docs, feature docs, [architecture](../architecture.md)                  | `codebase-design`; for Go `golang-design-patterns`, `golang-structs-interfaces`, `golang-naming`; `modern-web-guidance` for web; `tdd` when test-first | The smallest slice, its seams, and its acceptance tests are agreed.                                                                                                                        |
| Implement Go           | [Go rules](go/), scope `AGENTS.md`                                              | `golang-how-to`, then the concern skill and every applicable secondary at the same time; `golang-code-style` and `golang-naming` throughout            | The change follows the pattern docs and adds no dependency without a ruling.                                                                                                               |
| Implement web          | [web rules](web/), scope `AGENTS.md`                                            | `modern-web-guidance` preflight (search, retrieve, verify); `tdd` for behavior                                                                         | The change follows the Lit, Vite, and CSS pattern docs and the retrieved guide; fallbacks follow `web/toolchain.md` rule 2; the summary names Modern Web Guidance when it shaped the code. |
| Test Go                | [go/testing.md](go/testing.md)                                                  | `golang-testing`, `tdd`; `golang-benchmark` only for a measured comparison                                                                             | The promised behavior and failure paths have tests that fail before the fix.                                                                                                               |
| Test web               | [web/testing.md](web/testing.md)                                                | `tdd`; the web pattern docs; main-agent `modern-web-guidance` when network is allowed                                                                  | The promised behavior and failure paths have tests that fail before the fix.                                                                                                               |
| Document               | [docs-conventions.md](docs-conventions.md), the owning pattern or feature doc   | `writing-for-agents`; `golang-documentation` for Go doc comments                                                                                       | The owning doc describes the behavior; `make docs-lint` is green.                                                                                                                          |
| Review                 | [reviews.md](reviews.md)                                                        | the lens skills and main-agent `code-review` checklist in [reviews.md](reviews.md)                                                                     | Every finding is verified and has a disposition.                                                                                                                                           |
| Fix Go                 | [reviews.md](reviews.md), the finding's owning doc                              | `tdd`, `golang-refactoring`, `golang-modernize`, `golang-lint` as the finding needs                                                                    | Tests and docs travel with the fix; `make go-fix`, then `make check`, is green.                                                                                                            |
| Fix web                | [reviews.md](reviews.md), the finding's owning doc                              | `tdd`; the web pattern docs                                                                                                                            | Tests and docs travel with the fix; `make check` is green.                                                                                                                                 |
| Stable release         | [release-review.md](../ops/release-review.md)                                   | none                                                                                                                                                   | The whole-app review is closed before a stable tag.                                                                                                                                        |
| Commit and deploy      | [Makefile](../../Makefile), [ops/deploy.md](../ops/deploy.md)                   | none; owner-gated                                                                                                                                      | The owner asked for it; the gates are green; a stable tag has the closed release review.                                                                                                   |

### Go concern skills

| Concern                                 | Primary skill                    | Also load                                                                                                          |
| --------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Errors and boundaries                   | `golang-error-handling`          | `golang-safety`                                                                                                    |
| Nil, zero value, aliasing, overflow     | `golang-safety`                  | `golang-code-style`                                                                                                |
| Goroutines, channels, worker pools      | `golang-concurrency`             | `golang-context` when cancellation is involved                                                                     |
| Cancellation, deadlines, request values | `golang-context`                 | `golang-concurrency` when goroutines are involved                                                                  |
| SQL, transactions, scans, pool          | `golang-database`                | `golang-error-handling`, `golang-safety`                                                                           |
| Tests                                   | `golang-testing`                 | `tdd`; `golang-benchmark` for measurement                                                                          |
| Failure diagnosis                       | `golang-troubleshooting`         | `diagnosing-bugs` for the reproduction loop                                                                        |
| Commands and flags                      | `golang-cli`                     | `golang-error-handling`, `golang-safety`                                                                           |
| Logging and production signals          | `golang-observability`           | `golang-error-handling`                                                                                            |
| Types, interfaces, embedding            | `golang-structs-interfaces`      | `golang-design-patterns`, `golang-naming`                                                                          |
| Package layout and seams                | `codebase-design`                | `golang-project-layout`                                                                                            |
| Modernization                           | `golang-modernize`               | `golang-lint`                                                                                                      |
| Safe refactor                           | `golang-refactoring`             | the target-shape skill: `golang-naming`, `golang-code-style`, `golang-project-layout`, or `golang-design-patterns` |
| Security                                | `security-audit` (guidance mode) | `golang-security`, `golang-safety`                                                                                 |
| CI and dependency surface               | `golang-continuous-integration`  | `golang-dependency-management`, `golang-lint`                                                                      |

The review lenses, their primary skills, and the parallel spawn rule live in
[reviews.md](reviews.md). The unused library and config skills live in
[agent-skills.md](agent-skills.md).

## Examples

A Go handler change:

1. Read [`internal/handler/AGENTS.md`](../../internal/handler/AGENTS.md),
   [`docs/api/openapi.yaml`](../api/openapi.yaml), and the route-chain rules.
2. Design the smallest contract-preserving change with `codebase-design`.
3. Implement with `golang-error-handling` and `golang-safety`.
4. Test with `golang-testing` and `tdd`.
5. Update the handler feature doc and the wire contract.
6. Review with the Spec, Standards, and Security lenses.
7. Run `make go-fix`, then `make check`.

A bug fix starts at Diagnose: reproduce the failure, isolate the cause, then enter Design and Test.
A web review keeps `modern-web-guidance` in the main-agent preflight; reviewers read the web
pattern docs and the facts in the context pack.

## Gotchas

- **A skill is advisory; a pattern doc is a rule.** When they disagree, follow the pattern doc and
  record the disagreement as a finding for the owner.
- **Load the skill for the concern, not every installed skill.** Loading the whole catalog wastes
  context and hides the question the step is asking.
- **Library-specific skills do not create a dependency.** The unused set and its boundary live in
  [agent-skills.md](agent-skills.md).
- **A skill's write or network behavior follows the step.** A reviewer stays read-only; the main
  agent owns edits, installs, and any pre-review retrieval.
- **A reviewer that runs the gates wastes the batch.** Reviewers read and report; the main agent
  owns the gate before the spawn and after the fixes.
- **A fix without its test and doc is incomplete.** The owning doc and the regression test move in
  the same change as the behavior.

## Pointers

- Index: [../README.md](../README.md)
- Documentation rules: [docs-conventions.md](docs-conventions.md)
- Skill sources and the installation boundary: [agent-skills.md](agent-skills.md)
- Slice review: [reviews.md](reviews.md)
- Whole-app release review: [../ops/release-review.md](../ops/release-review.md)
- System shape: [../architecture.md](../architecture.md)
- Go rules: [go/](go/); web rules: [web/](web/)
- Wire contract: [../api/openapi.yaml](../api/openapi.yaml)
- Operations: [../ops/](../ops/)
- Commands: [../../Makefile](../../Makefile)
- Root working rules: [../../AGENTS.md](../../AGENTS.md)
