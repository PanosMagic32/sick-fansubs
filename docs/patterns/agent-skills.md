# Agent Skills

## Purpose

Reference for the globally installed agent skills this repository uses: where each source lives,
what it contributes, and the boundary between a skill and a project rule. The used set is defined
by the routing docs, not repeated here.

Step and concern routing live in [change-workflow.md](change-workflow.md). Review lens definitions
and reviewer skills live in [reviews.md](reviews.md). This doc owns the source list, the runtime
tool notes, and the installation boundary.

## Rules

1. **Skills are developer tools, not repository dependencies.** Do not vendor them, copy them into
   the tree, or add them to `go.mod`, `package.json`, or a lockfile.
2. **`caveman` comes first in every session.** It sets the chat style; persisted files stay normal
   prose.
3. **Load the skill for the step, not the whole catalog.** Follow the routing in
   [change-workflow.md](change-workflow.md) and [reviews.md](reviews.md).
4. **Skills advise; pattern docs rule.** A skill recommendation never overrides a recorded pattern,
   feature doc, or owner ruling, and it never authorizes a new dependency.
5. **A skill's write or network behavior follows the step.** A reviewer may load a read-only lens
   skill; it does not edit, install, update, or configure a skill. The main agent owns write-mode
   skills and any pre-review retrieval.
6. **Installation and updates are owner-gated.** Do not install or update a skill as part of an
   ordinary change or a review. Reinstall only when the owner asks.
7. **The repository must work without any skill.** Pattern docs, feature docs, the wire contract,
   and `make check` are the contract. Skills are accelerators, not build inputs.
8. **Do not bake skill versions into docs.** Read the version metadata a skill records where it
   exists; otherwise use the local install record or the upstream source. This doc names sources,
   not pins.

## Pattern

### Sources

| Skill source               | Upstream                                                                                | Contributes                                                                                                           | Repository use                                                   |
| -------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Caveman                    | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)                       | Terse chat style with technical detail preserved                                                                      | Every session, loaded first                                      |
| Matt Pocock's skills       | [mattpocock/skills](https://github.com/mattpocock/skills)                               | Engineering workflow skills: review, design, diagnosis, domain terms, research, TDD, agent-facing writing             | Design, review, fix, and documentation steps                     |
| Google Modern Web Guidance | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Searchable modern HTML, CSS, JavaScript, accessibility, and performance guidance                                      | Web implementation; main-agent preflight before a web review     |
| Go skills                  | [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang)                   | Go orchestrator and concern skills for language, tests, data, concurrency, security, tooling, and review              | Go implementation, review, and fix                               |
| Cloudflare security audit  | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)   | Boundary-first security review workflow; guidance mode for focused work, full audit only on an explicit owner request | Security lens                                                    |
| Skill discovery            | [vercel-labs/skills](https://github.com/vercel-labs/skills)                             | Searching and installing ecosystem skills                                                                             | Optional discovery outside a review; installation is owner-gated |

Each upstream repository owns its license and release process. This repository links to the source;
it does not redistribute the skill text.

The local install records provenance unevenly. Some sources carry a lock entry, the Matt skills are
installed from a local clone, and the Go skills carry metadata. Read the installed metadata where it
exists; this doc does not copy a version.

### Where the used set lives

The step and concern routing is [change-workflow.md](change-workflow.md). Review-lens skills, their
modes, and the read-only rule are [reviews.md](reviews.md). This doc does not duplicate those tables.

### Unused library and config skills

The installed catalog is larger than the used set. A skill outside the routing tables is not part of
the project workflow unless the owner names it for the task.

Go library-specific skills need special care. `golang-stretchr-testify`, `golang-spf13-cobra`,
`golang-spf13-viper`, `golang-grpc`, `golang-graphql`, `golang-swagger`,
the dependency-injection libraries, and the `samber/*` package skills target modules this tree does
not use. Load one only when that module is already a dependency or the owner has approved adding it.

`golang-samber-slog` is the exception. It may be loaded when working on the standard `log/slog`
usage in this tree. Loading it never authorizes adding a `github.com/samber/slog-*` module.

Some Matt skills also change dependencies or repository configuration: `migrate-to-shoehorn`,
`setup-pre-commit`, `setup-ts-deep-modules`, and `git-guardrails-claude-code`. They are not part of
the project workflow. Load one only on an explicit owner request.

### Runtime tools

- `modern-web-guidance` runs through `npx` or `pnpx` and needs outbound network. The main agent
  owns every run; a reviewer never executes it. Run the preflight before web implementation and
  before a web review: search one capability with a 2–5 word action query that names the UI
  primitive, split multi-feature work into separate searches, rephrase once on weak results, and use
  `list` only for a broad audit. Retrieve the matching guide and its discipline guide, record the
  guide IDs and version in the change's scratch context, and check the implementation against them.
- The repository browser policy overrides the guide's fallback default.
  [web/toolchain.md](web/toolchain.md) rule 2 targets current engines with `build.target: "esnext"`
  and no obsolete-browser floor; Baseline status is information, not a gate, and a guide fallback is
  not added unless the owning web doc requires one.
- Request network approval before the first run. When approval or network is unavailable, record
  `Web guidance: not run: network unavailable`; do not present the guide as consulted. `legacy-scan`
  is only for a broad modernization request, never a slice or release batch.
- `golang-how-to` declares `gopls` for navigation. Use it when present; reading and editing can
  proceed without it, and no repository gate requires it.
- `gopls`, `godig`, and `golangci-lint` are optional tools. Their absence is not a defect, and
  installing one is an owner decision.

### For a new developer

1. Install the sources above in the agent environment. The repository does not install them.
2. Load `caveman` first; its style is a repository rule.
3. Read [change-workflow.md](change-workflow.md) and load only the skill for the current step.
4. If a skill is unavailable, follow the pattern docs and feature docs directly. The change is still
   reviewable and the gates still run.

## Examples

A Go handler change loads `caveman`, `golang-how-to`, the handler feature doc, and the relevant
concern skills. The step map, tests, and gates are in [change-workflow.md](change-workflow.md).

A web dialog change loads `caveman` and `modern-web-guidance`, then follows the web component and
CSS pattern docs. A web review loads the Accessibility, Standards, and Spec lenses; the main agent
runs the `modern-web-guidance` preflight before the spawn and puts the guide facts in the context
pack.

## Gotchas

- **A missing skill is not a missing rule.** The pattern and feature docs carry the contract.
- **A library-specific skill is not permission to add its library.** The standard-library-first
  rule and the owner gate still apply.
- **A write-mode skill belongs to the main agent.** Reviewers report findings; they do not run
  `research`, `tdd`, `diagnosing-bugs`, `domain-modeling`, or a full security audit.
- **A skill update can change advice.** Do not update one mid-review; finish the review on the
  installed set and let the owner schedule the refresh.
- **A reviewer that installs or updates a skill breaks the read-only rule.** Report the missing
  capability instead.
- **Global installations vary by developer.** Do not assume another user has the same skill set or
  the same version.

## Pointers

- Index: [../README.md](../README.md)
- Step map and skill routing: [change-workflow.md](change-workflow.md)
- Review lenses and their skills: [reviews.md](reviews.md)
- Whole-app review: [../ops/release-review.md](../ops/release-review.md)
- Root working rules: [../../AGENTS.md](../../AGENTS.md)
