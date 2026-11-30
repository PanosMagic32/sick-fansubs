# Reviews

## Purpose

The one agreed way to run a per-slice adversarial review before a commit or tag: the review lenses,
the shared context every reviewer receives, the read-only rule, and the main agent's gate ownership.

This is the diff review. The whole-application review that runs before a stable release is a
different procedure ([release-review.md](../ops/release-review.md)); it never re-litigates a slice
finding this review already closed.

## Rules

1. **State the fixed point and the complete scope.** A review names the commit or tag it starts
   from, the tracked working-tree changes, and every untracked file. `git diff` omits untracked
   files, so the scope comes from `git status --porcelain` plus the changed-path list. Reviewers
   inspect the changed files and the code they touch, not the whole tree.
2. **Spawn every lens in parallel.** Spec, Standards, Accessibility, Security, and any other lens
   the owner names start at the same time with read-only, disjoint review questions. Lenses run
   sequentially only when one lens's fixes would invalidate another lens's scope.
3. **Reviewers are read-only.** A reviewer reads, greps, and inspects git metadata. It does not
   edit files, install or update a dependency, or start a service. It runs a build, test, lint, or
   format command only when the owner explicitly asks for that gate run. The main agent runs the
   gates before spawning and again after fixes.
4. **Every reviewer receives the same context pack.** The pack states the scope, fixed point,
   changed paths (untracked marked), governing pattern and feature docs, owner rulings, known
   constraints, the last gate result, and the output contract. Write it once under
   `.scratch/review/` or paste identical text into every prompt; a sub-agent cannot see the parent
   conversation.
5. **Skills are loaded on demand; `caveman` is always first.** Every agent loads the `caveman`
   skill before any other tool call. A Go reviewer then loads `golang-how-to`, followed by the
   primary skill from the lens table below. `code-review` is a main-agent checklist only; it does
   not run inside a lens. Loading a skill never authorizes edits, gates, network access, or
   dependency changes.
6. **Tool use is batched and read-only.** Prefer the repository tools (`read_file`, `grep`,
   `find_path`, `list_directory`) over shell commands. When a shell is needed, group related
   read-only commands into one call, use `--no-pager` for git, and never request network,
   filesystem-write, or unsandboxed approval. One discovery pass should need one approval at most.
7. **Findings are evidence, not code.** Every finding names its severity, lens, `file:line`, the
   observed evidence, the impact, and a recommended fix. Mark anything inferred rather than
   verified. A finding is a report to the main agent, never an edit.
8. **The main agent triages before fixing.** Verify each finding against the current code. Fix a
   blocker immediately. Take behavior, security, or policy choices to the owner and record the
   ruling in the pattern or feature doc that owns the fact. Never weaken a guard to make a finding
   disappear.
9. **A pre-existing issue is still reported.** "Outside this slice" is not a disposition. The owner
   decides fix now, park with a ruling, or accept; the review never silently drops the finding.
10. **Docs and tests travel with the fix.** A fix updates the owning pattern or feature doc, adds or
    adjusts the regression test, and leaves `make check` and `make docs-lint` green in the same
    commit.
11. **Re-review only what the fixes invalidated.** If a fix changes behavior another lens reviewed,
    run that lens again on the new diff. Otherwise the main agent validates the fixes with the gates
    and reports the result; a full re-review is not a substitute for testing.

## Pattern

### Lenses

| Lens          | Primary question                                                                                          |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| Spec          | Does the change match the wire contract, feature docs, and accepted behavior?                             |
| Standards     | Does it follow the Go and web pattern docs, tests, comments, and architecture guards?                     |
| Correctness   | Are concurrency, cancellation, nil/zero values, overflow, resource lifetime, and failure paths correct?   |
| Architecture  | Are package boundaries, interfaces, seams, and dependency directions sound?                               |
| Accessibility | Are semantics, names, focus, keyboard use, target size, contrast, and new-tab cues correct?               |
| Security      | Are authentication, authorization, sessions, CSRF/origin, validation, secrets, and data exposure correct? |
| Platform      | Do the Makefile, CI workflow, Docker files, deploy docs, and config match the change?                     |

The default four are Spec, Standards (including Platform), Accessibility, and Security. Add
Correctness or Architecture when the owner names them.

### Lens skills

A Go review loads `caveman`, then `golang-how-to`, then the primary skill for its lens, if any.
Add a secondary skill only when the batch touches its concern.

| Lens         | Primary skill                                        | Add when                                                                                                                                      |
| ------------ | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Spec         | the wire contract and feature docs; no primary skill | `code-review` as a main-agent checklist; `golang-structs-interfaces`, `golang-error-handling`, `golang-database` for DTO, error, or SQL scope |
| Standards    | `golang-how-to`                                      | `golang-code-style`, `golang-naming`, `golang-documentation`, `golang-modernize`, `golang-lint`                                               |
| Correctness  | `golang-how-to`                                      | `golang-safety`, `golang-error-handling`, `golang-concurrency`, `golang-context`, `golang-database`, `golang-testing`                         |
| Architecture | `codebase-design`                                    | `golang-design-patterns`, `golang-structs-interfaces`, `golang-project-layout`; `golang-refactoring` for fixes                                |
| Security     | `security-audit` (guidance mode)                     | `golang-security`, `golang-safety`, `golang-database`                                                                                         |
| Platform     | `golang-how-to`                                      | `golang-cli`, `golang-continuous-integration`, `golang-dependency-management`, `golang-observability`                                         |

`code-review` is a main-agent checklist only. It computes its own fixed-point diff and spawns both
axes, so running it inside a lens duplicates work and can miss untracked files. The repository
context pack, fixed point, and read-only rules override its defaults. Do not ask the user to run
`/setup-matt-pocock-skills`; this repo uses its own docs and slice workflow.

Web Accessibility review uses the web component and CSS pattern docs. `modern-web-guidance` is a
main-agent preflight aid: the main agent may retrieve it before the spawn and put the relevant facts
in the context pack. No reviewer runs `npx` or uses the network.

The implementation, test, and documentation step map is [change-workflow.md](change-workflow.md).

### Context pack

```text
Scope: <branch> working tree against <fixed point>
Changed paths: <tracked list; mark untracked files>
Governing docs: <pattern docs, feature docs, wire contract>
Owner rulings: <accepted decisions and constraints>
Gate state: <command and result, run before spawn>
Out of scope: <earlier slices, dependency bumps outside the change>
Output: per-finding blocks plus a short "areas checked" list
```

### Sequence

1. The main agent runs the gates and records the result.
2. The main agent writes the context pack and lists every untracked file.
3. The main agent spawns all lenses in parallel, each with the same pack and its own question.
4. The reviewers report findings; none edits a file or runs a gate unless the owner asked for that
   gate run.
5. The main agent deduplicates and verifies findings, takes owner rulings, fixes, updates tests and
   docs, runs `make go-fix`, and reruns the gates.
6. The change is ready to commit or tag when no blocker or major finding is open and the final gate
   run is green.

### Skills

The lens tables above own reviewer routing. This table separates reviewer aids from main-agent
follow-up work.

| Need                                | Skill                | Mode                                                                                         |
| ----------------------------------- | -------------------- | -------------------------------------------------------------------------------------------- |
| Every session, every agent          | `caveman`            | Both                                                                                         |
| Go review routing                   | `golang-how-to`      | Reviewer                                                                                     |
| Main-agent review checklist         | `code-review`        | Main agent only; repo protocol overrides its fixed point, spawn, and setup                   |
| Architecture lens                   | `codebase-design`    | Reviewer                                                                                     |
| Security lens                       | `security-audit`     | Reviewer, guidance mode; full audit only on owner request                                    |
| Owner ruling or stress test         | `grilling`           | Main agent                                                                                   |
| Terminology                         | `domain-modeling`    | Main agent; terminology only, rulings go in the owning doc, no `GLOSSARY.md` or ADR creation |
| Regression test or fix              | `tdd`                | Main agent after review                                                                      |
| Hard failure or performance finding | `diagnosing-bugs`    | Main agent after review                                                                      |
| Editing docs                        | `writing-for-agents` | Main agent                                                                                   |
| Primary-source research             | `research`           | Main agent; output goes to `.scratch/review/`                                                |
| Discovering an ecosystem skill      | `find-skills`        | Outside review; owner-gated install, no `npx` during review                                  |

## Examples

A lens prompt carries the pack, the lens question, and the read-only line:

```text
Load the caveman skill first. Read .scratch/review/context.md.

You are the Accessibility reviewer. Review only the changed files against the accessibility
lens. Report findings with severity, file:line, evidence, impact, and a recommended fix.
Do not edit files. Do not run make, bun, go, tests, lint, or format commands unless the owner
asks for that gate run. Do not install or update dependencies. Use read-only tools; group shell
commands into one call.
```

A recorded finding:

```text
A11Y-03 (major) web/src/core/shell/app-footer.ts:42
Evidence: the icon links open a new tab but carry no accessible new-tab cue.
Impact: screen-reader users lose the context change when the tab opens.
Fix: add the shared hidden new-tab suffix from the Greek catalog.
Confidence: confirmed
```

## Gotchas

- **`git diff` hides new files.** Use `git status --porcelain` as the scope source and pass the
  untracked paths to every reviewer.
- **A sub-agent starts empty.** It cannot see the parent conversation, the handoff, or an earlier
  reviewer's findings; the context pack must stand alone.
- **A reviewer that runs the gates wastes the batch.** The main agent owns the gate before spawn and
  after fixes; a reviewer reports what it could not verify. The owner-requested gate run is the only
  exception.
- **Overlapping lenses duplicate findings.** Give each lens one primary question, then deduplicate
  by `file:line` when the reports arrive.
- **"Pre-existing" is not a ruling.** Report it and let the owner decide; an accepted issue needs a
  recorded disposition.
- **A green pre-fix gate is not a green post-fix gate.** Rerun the full gate after the last edit.
- **Dependency bumps have their own review surface.** Check the manifest and lockfile, CI pins,
  Docker tags, and any version-sensitive code or docs; never run an update command during review.

## Pointers

- Change step map and skill routing: [change-workflow.md](change-workflow.md)
- Skill sources and the installation boundary: [agent-skills.md](agent-skills.md)
- Whole-app release review: [../ops/release-review.md](../ops/release-review.md)
- Documentation rules and skeletons: [docs-conventions.md](docs-conventions.md)
- Root working rules: [../../AGENTS.md](../../AGENTS.md)
- Wire contract: [../api/openapi.yaml](../api/openapi.yaml)
