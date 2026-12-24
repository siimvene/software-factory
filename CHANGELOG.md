# Changelog

## 0.2.36 (2026-12-22)

The factory names model tiers, not releases, and long runs get a context budget.

- `adr/0020`: a project takes the factory once and then lives on its own, so the design ships no
  model release. Use the vendor's alias, or pin if someone owns the bump. Bounded work with a
  mechanical check may run the mid tier again. Supersedes `adr/0015`.
- `deploy/01-workstation-macos.md` section 7: the three settings blocks no longer pin a release
  (they still installed the previous one). How to pin is described below them. **If you copied a
  block earlier**, remove `ANTHROPIC_DEFAULT_OPUS_MODEL` and `modelOverrides`, or take ownership of
  the pin.
- `docs/03-operating-contract.md` section 10: a runner without compaction shows the remaining
  window, handover triggers key off the compaction point, a long station commits each working
  slice. `[designed]`
- `docs/00`, `docs/07`, `docs/10`, `docs/13`, `STATUS.md`: routing and audit text follow.

## 0.2.35 (2026-11-22)

The repository has a licence.

- `LICENSE`: MIT. It covers everything here except `deploy/marketplace/plugins/chisle`, which is a
  copy of a third-party project and keeps its own MIT licence and copyright notice.
- The five plugins that did not declare a licence in their manifest now say `MIT`, like the other
  three.

## 0.2.34 (2026-11-22)

The PM workspace can use GitHub issues as its tracker.

- `pm-workspace` is `1.9.1+sf.1`: the vendored 1.9.1 plus one change made here, recorded in the
  plugin's `VENDORED.md`. Conventions 2.9.0 add a tracker kind to `TRACKER.md` (`jira` or `github`)
  and a section that maps the staged ticket format onto a repository's issues and a GitHub
  Project: the repository slug as the project, `org/repo#N` as the key, organisation issue types
  or type labels, sub-issues for the epic parent, Project fields in place of required create
  fields, the `Status` options as the workflow. `ticket`, `apply` and `pm-workspace-setup` follow
  it. `[designed]`
- Three rules exist only for GitHub: an issue in a public repository takes public-tier content
  only; a connector without Project calls leaves a named hand step, never a workaround; the skills
  never close an issue.
- An existing workspace keeps working: a `TRACKER.md` without the `Kind` column is read as `jira`,
  and setup offers the one-column edit on upgrade.

## 0.2.33 (2026-11-15)

No product is named anywhere in this repository.

- The reference implementation is "the reference product" throughout. Its name, its repository
  names and the vocabulary of its market are gone: ticket keys read `REFAPP-N`, repositories
  `<org>/refapp`, customers are "organisations". `WRITING.md` states the rule.
- The five evidence reports are renamed `evidence/reference-*.md`; links follow.
- `deploy/templates/ci/jira_sync.py` and the two ledger workflows default the project key to
  `REFAPP`, a placeholder. An adopter sets `JIRA_PROJECT_KEY`, as before; with it unset the
  ledger matches no ticket of theirs, which was already the case with the previous default.
- A compiled `.pyc` that had been committed under `deploy/templates/ci/__pycache__/` is removed.
- `.gitignore` no longer lists a canvas runtime's directory.

## 0.2.32 (2026-11-12)

A field guide for the people on the line.

- New `docs/19-field-guide.md`: the design from the seat of an engineer, a PM or a team lead. The
  three prompts that have an agent do the setup, the five principles, where context lives, the
  brownfield onboarding day, what the workstation runbook installs per role and per platform, the
  everyday loop with who does each step, the ticket bar, memory and the review gate in brief, the
  hygiene list, a blank first-assessment sheet, and the questions people ask. It adds no mechanism:
  every section links to the design document or decision record it summarises.
- `README.md`: the reading order points to it first for a team adopting the line, and lists it as
  item 20.

## 0.2.31 (2026-11-12)

ripwire moves from 0.4.0 to 0.6.10, installed from the release archive.

- `deploy/01-workstation-macos.md` section 4: the pinned release binary, verified against its published
  `.sha256`, replaces the source build at `e663ca8f8`. 0.6.10 was released 2026-11-08; the 30-day
  release-age floor was waived for this pin by the repository owner. Checked against 0.4.0: every MCP
  tool is kept (`affected` and `rank_by` are new) and every CLI flag the rule file names still exists.
  Apple silicon only: the 0.6 line has no Intel macOS asset.

## 0.2.30 (2026-11-11)

The marketplace's copy of chisle no longer tells the model to offer an edit of the user's settings.

- `deploy/marketplace/plugins/chisle/hooks/chisle-activate.js`: the status-line nudge is off unless
  `CHISLE_STATUSLINE_NUDGE=1`. Upstream, when `settings.json` has no `statusLine`, the SessionStart
  hook tells the model to proactively offer to add one. This is the second change to upstream; the
  first (0.2.27) switched the npm update check off. `VENDORED.md` lists both.
- The copy's version is `3.0.0+sf.2` (plugin manifest and marketplace entry). Claude Code caches an
  install under its version, so without a new version the change would not reach a machine that
  already installed the copy. `check-workstation.sh` reports an install whose version is not the
  copy's (`claude plugin update chisle@software-factory --scope user`).
- New `deploy/bin/test_chisle_copy.sh` runs the hook against throwaway config directories with a
  recorder in place of `fetch`: by default it emits the ruleset, no settings instruction, and makes
  no network call; each opt-in still works.

## 0.2.29 (2026-11-09)

The enola Stop hook grades a worktree against the main checkout's baseline, taken from the
reference implementation.

- `deploy/templates/claude-hooks/enola-stop.sh`: roots on the stdin `cwd` (as the wrapper does,
  so the script also works without it); when the checkout has no `.enola/baseline`, it passes the
  main checkout's (the common git dir's `core.worktree`, as in a submodule, else the first entry
  of `git worktree list`) with
  `--baseline`. `deploy/templates/README.md` describes it. Before, a worktree entered
  mid-session blocked once on "no baseline" every time. Measured on a two-layer fixture with a
  remote: clean worktree exit 0, a planted `bottom -> top` import exit 2 ("Layer violation:
  bottom -> top"). Without a remote, enola declines the pair as different repositories (exit 3,
  blocks once, as before). A main-checkout baseline from another producer set yields a partial
  verdict; the comment says to re-pin it after pulling.

## 0.2.28 (2026-11-09)

Two fixes from reviewing an onboarding PR and #13.

- `deploy/templates/claude-hooks/at-root.sh` (new) and `deploy/templates/claude/settings.json`: every
  hook runs at the git top level of the directory named by the `cwd` field of its stdin JSON, then
  the process directory, then `CLAUDE_PROJECT_DIR`, with stdin replayed to the hook. Before, the
  cleat guard and Stop hooks looked for `quality/bin/gate.py` in the process directory, so a session
  started from a package subdirectory ran no gate at all (silently); the SessionStart enola hook
  pinned `.enola/` there; and the enola Stop hook followed `CLAUDE_PROJECT_DIR`, which stays on the
  starting checkout after the session enters a worktree. The process directory itself is not
  reliable either: Claude Code starts some hooks in the home directory and says to use
  `CLAUDE_PROJECT_DIR` or the stdin `cwd`. A project without the wrapper falls back to the git top
  level of the process directory.
- `deploy/templates/claude-hooks/enola-stop.sh`: git top level first, `CLAUDE_PROJECT_DIR` as the
  fallback. The settings run the launch checkout's copy of the script (and of `at-root.sh`, found at
  `CLAUDE_PROJECT_DIR`'s git top level) inside the session's worktree, so a branch's own edit to
  the hook script does not run on Stop. A worktree without an `.enola/` baseline still blocks once
  ("the gate did not run"), as before.
- `check-project.sh`: `scripts/claude-hooks/at-root.sh` is reported (`OPTIONAL` when absent); the
  scaffold runbook copies it.
- `templates/sensor-config-examples.md` §3: the documented hook shapes carry the same `cd`, with
  the reason.
- `deploy/01-workstation-macos.md` §4: the ripwire check runs `~/.local/bin/ripwire` by path, since
  that directory may not be on PATH yet at that step (and another `ripwire` on PATH would be checked
  instead).

## 0.2.27 (2026-11-09)

chisle comes from the factory's own marketplace, and it is optional. An onboarding run flagged
that the scaffold's tracked settings fetched chisle from its author's marketplace by tag, which
the author can move, so different code could load on every machine; Claude Code's marketplace
source takes a branch or tag, never a commit.

- `deploy/marketplace/plugins/chisle`: a copy of `JayPokale/Chisle` at `a5486fa112` (v3.0.0,
  MIT): the manifest, hooks, skills and license. One change: the npm update check is off unless
  `CHISLE_UPDATE_CHECK=1`, since upstream it tells every session to update past the pin.
  `VENDORED.md` records the pin and how to move it.
- `deploy/templates/claude/settings.json`: enables `chisle@software-factory`; the
  `extraKnownMarketplaces` entry for the upstream source is gone.
- `check-project.sh`: chisle not enabled is `OPTIONAL` (was `MISSING`); tracked settings that still
  name chisle's upstream source, under any marketplace name, are `MISSING`. Eight new fixtures,
  red-proofed against the previous checker.
- `check-workstation.sh`: checks the user-scope install of the copy (optional, and only from a
  directory-source `software-factory` marketplace), flags a leftover upstream install under any
  marketplace name, and fails when either name is on at user scope. The commit and tag checks are
  gone: the copy is the pin.
- `deploy/01-workstation-macos.md`, `deploy/02-scaffold-a-project.md`, `deploy/README.md`,
  `docs/05-sensor-stack.md`, `docs/16-inventory.md`, `STATUS.md`: the install, the opt-out, the
  migration from the upstream install, and the exception to "third-party tools are not vendored".

## 0.2.26 (2026-11-09)

The ripwire install line in the workstation runbook installs the binary.

- `deploy/01-workstation-macos.md` §4: sensor 1 runs the repository-root `install.sh` at the
  pinned commit with `RIPWIRE_INSTALL_PREFIX="$HOME/.local"`, then `ripwire --version`. The old
  line ran `skills/install.sh`, which only links skills and leaves the checker's `ripwire` line
  MISSING; the `RIPWIRE_NO_ACTIVATE` it set is read by neither script. The new line built and
  installed 0.4.0 on a fresh workstation `[measured 2026-11-09]`.
- §1: `cmake` joins the brew line; the build needs CMake 3.24 or later.

## 0.2.25 (2026-11-09)

Design-system repositories are repos in the loop, not only a knowledge layer.

- `docs/15-design-system.md`: a section on the design-system repo in the loop. Four shapes
  (derived, package, export home, structural catalogue) with where a value comes from in each;
  the mirror rule's direction flips in the package shape (the design-system repo releases, the
  product repo adopts the version in its own PR); the loop table for a package repo (release is
  SHIP, the component catalogue is the spec layer, visual tests are the browser QA leg); two new
  failure modes with proposed checks (an edited vendored copy, consumer version drift); binding
  to the owning team's context.
- `docs/17-onboarding.md` §8 and flightlist D1.9: an existing design-system repo is scaffolded as
  a code repo on Day 1; extraction is only for a design system that has no repo yet.
- `deploy/02-scaffold-a-project.md`: one run per repo, design-system repos included.
- `check-project.sh` unchanged: against three design-system repos it reported 18, 21 and 20
  MISSING lines, every one an unwired loop artifact.

## 0.2.24 (2026-11-07)

A Codex-only reviewer route for teams that have Codex but no reachable second vendor (no Vertex
access on the billing project, no other non-OpenAI provider in Pi).

- `deploy/01-workstation-macos.md` §3: the route, its settings block, what it keeps (cross-vendor
  axis, hard-fail when Codex is down) and what it loses (the second reading); it is named in the
  team's ADR 0001 and replaced by a two-leg route when access lands.
- `factory-reviewer-setup`: offers it as a third option and refuses to call the factory ready
  while it is unrecorded.
- `check-reviewers.py`: an explicit all-Codex panel prints `OPTIONAL reviewer panel  Codex-only
  route`; an unset `CONSORT_REVIEWERS` prints that it is Consort's default, not a chosen route; and
  legs that all land on one vendor (`codex,pi:openai-codex:...`) print `one vendor (openai)`. All
  three passed silently before. Four new cases in `test_check_workstation.py`, each failing against
  the previous checker.
- The skill refuses to switch to Codex-only to get past a failing leg, or to record the shortcut
  on the operator's behalf. Scaffold runbook G1-G3 gets the route's fail-closed command.

## 0.2.23 (2026-11-07)

`check-project.sh` stops reporting layout differences as gaps. Measured before and after on four
repos: the reference repo 3 MISSING to 0, two brownfield repos 23 and 24 to 9 each, a fresh
adoption 23 to 13; every remaining line is a real gap.

- Git hooks are looked up in the `core.hooksPath` directory, not only `scripts/git-hooks`; an
  absolute `core.hooksPath` fails (every worktree would run the main checkout's hooks, docs/13).
- A pre-v0.5 header without a `team-context` field passes when the memspec binding names a
  read-only store (either key order in the entry; `.memspec.yaml` alone is enough); a v0.5 header
  must carry the field; `team-context: unset` still fails. The standard version is one OPTIONAL line
  (`v0.3, current v0.5`).
- `memspec stores` passes only for a store this repo's `.memspec/config.yaml` binds. Before, a repo
  with no binding passed on whatever the user's own config listed.
- `.gitignore ignores .enola/` checks the directory form, so a fresh checkout without a baseline
  no longer fails (the reference repo's false MISSING).
- A sensor that is not installed (cleat, enola) is one MISSING line instead of one per file, hook,
  pre-push and CI job; the required gate checks and jobs are trivy plus the installed sensors.
- Required checks are the ones that apply to the default branch: the rules-for-branch API (repo
  and org rulesets, so a `release/*` ruleset no longer counts for `main`) plus classic protection.
  Every `gh api` call is exit-checked, since gh prints a 4xx body to stdout.
- Ledger: `jira_sync.py` in `scripts/ci/` or `scripts/`; tests anywhere tracked; the driver is the
  CI workflow (secrets and variables checked), a tracked `.jira-sync.toml`, or an external poller,
  proven like the ticket-key gate by the `pr-ticket-key` status on the last merged PR.
- The chisle probe runs `python3 -I`, so a `json.py` in the checked repo is not imported; the header
  says the checker runs the repo's own cleat gate.
- New `deploy/bin/test_check_project.sh`, 33 fixture cases with stubbed `gh` and `memspec`;
  22 of the first 28 fail against the previous checker, and every new guard was mutation-tested.

## 0.2.22 (2026-11-06)

The repo contract moves to `AGENTS.md`, which every agent tool reads, behind a `CLAUDE.md` stub
that Claude Code needs because it reads `AGENTS.md` only as a fallback (adr 0019).

- `deploy/standard/context-standard/`: v0.5. `template/AGENTS.md` holds the sentinel and body,
  `template/CLAUDE.md` is the `@AGENTS.md` stub (new `stub` class in MANIFEST). `adopt.sh` seeds
  both, prepends the import to an existing `CLAUDE.md`, migrates a v0.4 `CLAUDE.md` contract with
  `--migrate-rule-file`, and `--check` fails a missing import and warns on v0.4. New
  `adopt.test.sh` (32 cases, a missing import among them). adopt.sh refuses any symlink on a
  path it writes (parent directories included) and rewrites through a `mktemp` file, never a
  fixed `.tmp` name; every managed file is pinned to LF in `.gitattributes`. STANDARD §2/§4, VERSIONING, the
  distribution note, the seeded ADR 0001 (pointer topology, v0.5) and `docs-lint.yml` paths follow.
- `deploy/bin/check-project.sh`: checks the contract in `AGENTS.md` plus the stub import, and
  reports a v0.4 layout with the migration command.
- `deploy/02-scaffold-a-project.md`: D0.3 describes the v0.5 seed; the two worked-around seed
  defects are gone, replaced by the gitignored-`CLAUDE.md` step. `deploy/README.md` drops both
  rows and names v0.5.

## 0.2.21 (2026-10-29)

The vendored PM plugin catches up with its source again, so a PM following the workstation guide
gets the product-context-repository offer.

- `deploy/marketplace/plugins/pm-workspace/`: re-vendored at the group catalog's `main` @
  `ff7c175` (1.9.1, conventions 2.8.1): setup discovers the organisation's `<product>-context`
  repositories and offers them for `POINTERS.md`; graduation opens the PR and stops unless the
  target repo's `.graduation.yml` opts in to auto-merge (adr 0018). The source verbatim plus the
  two-step scrub, eleven lines and nothing else (1.9.1 already dropped the example repository
  name that 1.8.0 needed scrubbed). The marketplace index entry and the pin table follow.
- `deploy/01-workstation-macos.md`, `STATUS.md`: name 1.9.1.

## 0.2.20 (2026-10-18)

Two gaps found by reading against the design: the reviewer is never handed the code a change
affects, and a repository-wide mechanical change has no lane of its own. Both proposed.

- `adr/0016`: a script computes the affected modules from the changed symbols plus a declared
  `seams.yaml` (dispatch, registrations, shared tables, whole-tree fences); every leg gets the set
  as a pack and owes one evidenced verdict per module; the gate refuses a module no repo-reading
  leg checked, with a citation inside that module and outside the diff; the set is bound to the
  panel's base and head; escapes add seams; CI test selection reads the same file.
- `adr/0017`: a `mechanical` ticket class; the builder writes a codemod recipe with its tests;
  the PR is recipe, recipe output, hand edits; a script re-runs the recipe on commit 2's parent
  and requires a byte-identical result, a residual query at 0 and the full suite; the panel reviews
  the recipe and a sampled output; a moved base is a re-run of the recipe and of every check,
  never a hand-resolved conflict. Both revised after a two-leg panel (Codex 3, Gemini 4 findings).
- `evidence/field-evidence.md`: §9 deterministic refactoring for agents, §10 Ponytail 5's
  caller-reading review, each with its caveats.
- `adr/README.md`, `STATUS.md`: the rows.

## 0.2.19 (2026-10-18)

The workstation guide moves to memspec 0.12.3, which honours `CLAUDE_CONFIG_DIR` and takes the
store path positionally, so the 0.11.0 workarounds from 0.2.18's contributed fix come out.

- `deploy/01-workstation-macos.md`: sections 2 and 9 pin memspec 0.12.3 and run
  `memspec init ~/.memspec` (hooks land in `$CFG`; `.mcp.json` lands inside the store, not the
  home directory, and the `jq` line drops its memspec entry). The hand-copied hook install for a
  second config directory is gone: the init line runs once per `CLAUDE_CONFIG_DIR` and repoints
  an old `~/.claude` registration. `CLAUDE_CONFIG_DIR` must be absolute. Section 3 notes that
  Consort 0.13.1 finds the Codex plugin under `CLAUDE_CONFIG_DIR`; the pin stays at 5f68ef6. Known
  traps rewritten. The `--min-release-age=0` paragraph no longer claims the flag lifts the gate
  for memspec alone: it drops it for the whole dependency tree, which is stated and accepted.
- `deploy/02-scaffold-a-project.md`: the team-context repo's `memspec init .` gains `--force`.
  On a workstation that followed section 2 the repo sits under the home store, and init refuses
  to nest a store without it (rehearsed on 0.12.3); 0.11.0 refused the positional path as well.
- `deploy/bin/check-workstation.sh`: hook commands are split like a shell would, so a quoted
  path with a space (`Application Support`) or memspec's single-quoted form is recognised, and
  so is an exec-form entry (`command` plus `args`); the old split broke such paths and reported
  `not registered`. Hints name the new init line. With `CLAUDE_CONFIG_DIR` set, a memspec older
  than 0.12.3 is an OPTIONAL warning.
- `deploy/bin/test_check_workstation.py`: the fixture's config directory has a space in it;
  three new cases (single-quoted form, exec form, old memspec version). 54 tests.

## 0.2.18 (2026-10-17)

The vendored PM plugin catches up with its source, and the tracker skill stops being "not here".

- `deploy/marketplace/plugins/pm-workspace/`: re-vendored at the group catalog's `main` @
  `9c32239` (1.8.0, conventions 2.7.0): the new `apply` skill, per-project `TRACKER.md` blocks,
  `project:` front matter, the development and owner-authorised write remotes, the setup upgrade
  notice. The previous copy had been edited in place after vendoring (`a74fdbd`, `cead07b`) and
  matched neither 1.7.0 commit of its source; this one is the source verbatim plus the two-step
  scrub, twelve lines and nothing else. The marketplace index entry and the pin table follow; the
  pin table also stops counting `rule-packs`, which is written here, as vendored.
- `README.md`, `docs/14-pm-surface.md`, `templates/skills/README.md`, `STATUS.md`: `apply` as the
  shipped write path of `tracker-mcp` `[designed]`; the catalogue count corrected to nineteen.

## 0.2.17 (2026-10-01)

Merge on green leaves the reference design: it is the operator's local practice, and at the
reference level the owner merges (adr 0006).

- `adr/0014-agents-merge-on-green-in-the-operators-own-repositories.md`: rejected, withdrawn the
  day after 0.2.16 merged it. The file stays, as every record does.
- `README.md`, `docs/02-loop.md`, `docs/03-operating-contract.md`,
  `docs/07-roles-and-authority.md`, `docs/13-failure-catalogue.md`, `docs/18-flightlist.md`,
  `STATUS.md`, `templates/dogfood-cycle-report.md`, `templates/feature-spec.md`,
  `deploy/02-scaffold-a-project.md`, `docs/img/the-line.png` and its source, the adr index and
  the 0005/0006 status lines: back to the owner merge, as in 0.2.14.
- Unchanged from 0.2.16: adr 0015 (every station on the top tier) and the routing edits in
  `docs/00-glossary.md`, `docs/03`, `docs/07`, `docs/10`, `docs/13`, `STATUS.md` and
  `deploy/01-workstation-macos.md`.

## 0.2.16 (2026-10-01)

The spec catches up with two operator decisions: merge on green in the operator's own
repositories, and one model tier for every station. (0.2.15 and adr 0013 are taken by the
unmerged merge-serialization branch.)

- `adr/0014-agents-merge-on-green-in-the-operators-own-repositories.md` (accepted, 2026-09-30):
  the agent arms auto-merge when it opens a PR and the forge merges on green; a capped watcher
  merges directly, pinned to the checked head with `--match-head-commit`, when armed auto-merge
  does not fire (the reference product #333 and #356). Arming only where required checks exist: elsewhere
  `--auto` merges at once, so the watcher is the only path; with no checks at all the merge is
  the owner's. Never red, never unrun, never a head the checks did not see, never admin. Organisations keep adr 0006. 0006's weekly identity check is retired for
  these repositories; its replacement counts merges on red, target 0. The named-human sign-off
  on money, tenant, identity and migration changes moves to the release.
- `adr/0015-every-agent-station-runs-the-top-tier.md` (accepted, 2026-09-29): every station on
  the top tier, reviewers may run the reviewer model, effort floor medium, model passed
  explicitly, alias pinned in every config directory. The mid-tier record is kept as history;
  cost per commit is re-measured.
- `README.md`, `docs/02-loop.md`, `docs/03-operating-contract.md`,
  `docs/07-roles-and-authority.md`, `docs/00-glossary.md`, `docs/10-measurement.md`,
  `docs/13-failure-catalogue.md`, `STATUS.md`, `templates/dogfood-cycle-report.md`,
  `deploy/01-workstation-macos.md` (pin `claude-opus-5-5`, both knobs),
  `deploy/02-scaffold-a-project.md` (choose the merge shape; allow auto-merge),
  `docs/18-flightlist.md` (S2 per merge shape), `templates/feature-spec.md` (money sign-off
  before release under merge on green): both shapes
  described where the merge was stated; the routing rule where the tiers were.
- `docs/img/the-line.png` re-rendered from its source: the human gate is pre-release, and
  pre-merge where the repository keeps a human merge. `docs/img/the-loop.png` still reads "the
  owner merges" in SHIP; it has no source in the repository and is left for a redraw.
- adr 0005 and 0006 status lines and the adr index name the qualification.

## 0.2.15 (2026-09-29)

A green is valid only on its base: two green PRs turned the reference product's main red in 20 minutes.

- `evidence/reference-stale-green-merges-2026-09-29.md`: the stale-base break, the selection-gap
  break, the stale local ref, and the re-check applied to the last three merges.
- `docs/06-verify-gate.md`: "A green is bound to its base": repo-wide fences on every PR,
  merges only on the current base.
- `adr/0013`: one merge serializer in two layers; layer 1 never merges, layer 2 is ADR 0006's
  delegated merge under the bot identity. An arm binds to one head; it is a human decision only
  where agents cannot arm under the human's identity; the serializer's own config and the gate's
  tests are never in a delegated class. Proposed. Panel-reviewed (two vendors plus a blind
  security pass) before merge.
- `docs/08-sandbox-and-isolation.md`: worktrees start from the remote default branch; a
  session-start hook fetches, then fast-forwards the local ref only where git allows it (not
  `fetch <b>:<b>` into a checked-out branch).
- `docs/11-scaling.md`: red-main-after-green-merge as a promotion criterion; stale greens as a
  scale failure. `docs/13-failure-catalogue.md`: one new row, one fix mechanised.
- `STATUS.md`: one row.

## 0.2.14 (2026-09-29)

Sensors 1, 2 and 4 on the ledger: what a trial could measure and what it could not.

- `evidence/reference-sensor-trial-2026-09-29.md`: five instruments on the reference product. The ripwire index
  across worktrees (4 of 4 cases). chisle's install scope and an audit of its output elisions (67,
  1 suspected silent loss). An enola backtest over 201 merges (0 regressions, planted control
  caught) with the live false-block record. One brief built three times with one sensor varied
  per run, and a two-vendor review of each.
- `STATUS.md`: ripwire and chisle move to measured for the index and the elision; their effect on
  a build stays designed. enola's catch stays designed, with the backtest and false-block record
  in the note.
- `docs/05-sensor-stack.md`: the measured results in layers 1, 2 and 4 and the wiring table;
  plugins install at user scope and are enabled per project.
- `deploy/01-workstation-macos.md`, `deploy/02-scaffold-a-project.md`: chisle installs at user
  scope behind a pinned marketplace, switched off there and on per project.
  `deploy/bin/check-workstation.sh` checks the installed commit against the literal pin, the
  install path, and the marketplace source and ref, and fails on a missing, unpinned or
  project-scope install and on a plugin switched on for every repository.
  `deploy/bin/check-project.sh` fails when the project does not switch it on.

## 0.2.13 (2026-09-28)

Lights-on, company-agnostic, and pictures that read.

- `README.md`: the Mermaid line diagram is replaced by a rendered PNG
  (`docs/img/the-line.png`, source `docs/img/src/the-line.html`, `render.sh`), and three slide
  images join it: the factory as components, where the cost went (captioned illustrative, with
  its measured anchor), and the loop, in a new short section.
- Lights-on: the README and `docs/00-glossary.md` say the factory runs lights-on, as a factory
  for one or for a team; the glossary gains the term. Every "lights-out" loop or mode in
  `docs/`, `adr/0003` and `evidence/` is now "unattended", which is what it meant. The public
  post title in `evidence/field-evidence.md` is quoted as published.
- `deploy/`: the vendored trees are company-agnostic. The organisation's rule packs, wiki
  pointers, domain glossary and adoption profile are removed; the `rule-packs` plugin replaces
  the old one and ships one generic example pack (`rules/common/ci-gates.md`). Identifiers are
  placeholders (`<org>`, `group-*`, `dev@example.com`). `WRITING.md` and `deploy/README.md`
  state the rule. History was rewritten to match.

## 0.2.12 (2026-09-19)

The README says what the line is, and where the PM half of it lives.

- `README.md`: the opening states the three human decisions the measured line keeps (ticket
  Ready, merge, release) and places lights-out on the scaling ladder rather than in the present
  tense. New section "Before the code: the PM surface": the intake-to-ticket mechanisms with
  their skills and evidence classes (ingest, ticket, readiness-evaluator, task-improver,
  task-splitter, graduate, the three spec skills, the program design note, the spec as a gate
  input) and where each lives in this repository (`templates/skills/`, `deploy/marketplace/`).
  The line diagram and the layer table gain the ticket as layer 0; a "Where the humans are"
  table names each decision, who takes it and what they read. The measured table points at
  `STATUS.md` rows instead of narrative files.
- `docs/00-glossary.md`: the software-factory definition matches the README (no "runs
  lights-out", no "dark").
- `STATUS.md`: two rows said "Dark-factory"; the design has been called software factory since
  0.2.0.

## 0.2.11 (2026-09-16)

The setup becomes a runbook a second engineer can execute.

- `deploy/`: how the factory is stood up, in the shape it runs on the reference implementation.
  `01-workstation-macos.md` (the tools, plugins, credentials and settings for one Mac, an
  engineer profile and a PM profile, the traps from the reference machine);
  `02-scaffold-a-project.md` (the agent runbook: inputs to collect, then the flightlist's D0, G
  and M legs as commands with a check and an evidence pointer each, test-the-test, verify on
  arrival, the run record); `bin/check-workstation.sh` and `bin/check-project.sh` (one line per
  requirement, exit 1 on a missing required item, tested against a known-true and a known-false
  case); `marketplace/` (a Claude Code marketplace holding the eight plugins from the group's
  catalog the loop uses, verbatim at pinned commits, `pm-workspace` at 1.6.0); `standard/` (the
  group's context standard v0.4 with its adopt script, the operating contract, the team-context
  and instructions templates); `templates/` (the reference product's wiring: tracked agent settings with the
  sensor hooks, MCP servers, rule files, git hooks including the provenance trailer, the ledger
  script with its tests, the gate and ledger workflows, the ruleset body, the memory binding, the
  Jira workflow payload). Two changes to the copied workflows: both ledger workflows now pass
  `JIRA_PROJECT_KEY` from a repository variable, so the key regex is not hard-wired to the
  reference project.
- `README.md`, `WRITING.md`, `STATUS.md`, `docs/18-flightlist.md`: the pointer, the file-taxonomy
  entry with the anonymisation exemption for vendored trees, the status row (designed until a
  second engineer runs it), and the flightlist's link to the commands that execute its legs.

## 0.2.10 (2026-09-15)

Design before the plan; red-first becomes a gate.

- `docs/02-loop.md`: program design as the first step of BUILD for sized tickets, with a sizing
  rule (one-shot, one-note, full), the cycle-4 contract as its measured precursor, the trial's
  round-3 redesign and cycle 2's planning document as its cost, two mechanical checks (the module
  list as the spillover scope, section 6 as the fail-on-base list), the rejected alternatives,
  and starter kits as the architecture layer a note builds on.
- `templates/program-design.md`: the note, seven sections.
- `adr/0010`: the decision record for both changes, with the public argument they trace to.
- `docs/05-sensor-stack.md` layer 3: the fail-on-base check `[proposed]`: select by the diff, run
  at the merge base with the branch's tests applied, record the failure kind, declared exemptions
  only, deleted tests always reported, Stop hook or receipt, rehearse both directions; wired-where
  row 3a.
- `docs/01-principles.md` §3: the change has a known-false case of its own, the code before it.
- `docs/06-verify-gate.md`: design review before the build; the note joins the spec pack.
- `docs/14-pm-surface.md`: what the program design note needs from the ticket, section by section,
  the sizing signals only the PM can write, the prototype as a readiness condition for UI work,
  what the PM must not write, and the evaluator's question order on a sized ticket.
- `templates/skills/readiness-evaluator/SKILL.md`: the "Bigger tickets: one extra question"
  section, written for the person who maintains the skill rather than for the design: when it
  applies (from the ticket text only, score-neutral), the four questions in order, the plain-words
  line the author sees, what the skill never asks for and points out as misplaced. Not yet run on
  such a ticket.
- `docs/10-measurement.md`: rework after the first review as the instrument that decides whether
  the note pays; a design-quality row in the instruments table.
- `evidence/field-evidence.md` §7: the talk the two gaps trace to, what is taken and what is not.
- Pointers and rows in 00, 03, 07, 12, 13, 16, 18, README, STATUS, the ADR index, and the gate
  report, cycle report and delegation brief templates.

## 0.2.9 (2026-09-15)

The PM surface after the group's planning session.

- `docs/14-pm-surface.md`: the PM runs the same tooling as the engineer (decided 2026-09-15,
  tooling and access parity, authority unchanged); tracker fields are deduced from the source, the
  code and a `TRACKER.md` configured once, shown with a reason each, approved or corrected, with
  corrections written back so nothing is asked twice; attachments on issues and epics through the
  tracker's REST endpoint because the hosted MCP has none; prototypes are clickable and navigable,
  published only on the PM's explicit decision.
- `templates/skills/ticket/SKILL.md`: step 4b, tracker fields; the never-list now distinguishes
  what is proposed (type, project, parent, labels, links) from what stays with grooming.
- `templates/skills/ticket/references/style-rules.md`: the eleven rules the skill has named since it
  shipped, now present. Step 4b measured on the reference workspace in two fresh sessions, with and
  without the configuration file; both passed, both surfaced the missing epic-key mapping.

## 0.2.8 (2026-09-15)

Test the test applies to the tests.

- `docs/01-principles.md` §3: the suite is a predicate over the code; coverage is its known-true
  case and mutation its known-false case. Numbers from the reference implementation's first
  mutation campaign: kill rate 30.3 % (database-free) and 39.9 % (database-coupled) under green
  changed-line coverage, 11.2 % on the largest billing module.
- `docs/05-sensor-stack.md` layer 3: the mutation kill rate as a ratchet on the touched modules,
  `[proposed]`: scope by the diff, per-module baseline, killed over total, refuse a drop, targets
  on the money lane, generated tests exit on their kills, template-cloned database per run for
  the coupled half.
- Pointers and rows in 00, 06, 09, 10, 11, 13, 16, README, STATUS.

## 0.2.7 (2026-09-10)

The skills ship, and the setup sequence becomes a list you tick.

- `templates/skills/`: ten skills a team copies on day one, anonymised from the reference
  implementation and the group's spec-repos plugin, one directory per skill with scripts beside
  it, indexed in `templates/skills/README.md`. The PM chain that produces the structured input
  every later stage reads: `ticket`, `readiness-evaluator`, `task-improver`, `task-splitter`,
  `graduate`. The spec chain: `retrogenerate-specs` (with the owner-review, check and
  findings-file steps the reference run added), `update-specs-for-commits`,
  `check-specs-references`. Two new: `check-specs`, the three-check spec checker whose original
  lived in a scratch directory and was gone by cycle 1, tested against a clean and a dirty
  folder before landing; and `mine-decision-records`, the Day 1 ADR procedure of 17-onboarding
  §6 made repeatable.
- `docs/18-flightlist.md`: the setup sequence for the next project as legs with a mechanical
  check, an evidence pointer and an owner each: pre-flight decisions, Day 0 repositories,
  Day 1 knowledge plane, gate wiring, sandbox and identity, the PM surface, the first cycle,
  verify on arrival. A skipped leg is a named shortcut in ADR 0001 the day it is skipped.
- `docs/12-adoption-playbook.md`, `docs/14-pm-surface.md`, `docs/16-inventory.md`,
  `docs/17-onboarding.md`, `README.md`, `WRITING.md`: pointers to the skills and the list;
  `templates/skills/` joins the file taxonomy.
- Ported skills keep their logic; every em dash is gone, every employer, product, person and
  example ticket key is generic, every frontmatter `name` matches its directory.

## 0.2.6 (2026-09-10)

The spec becomes a VERIFY input, proposed.

- `adr/0009`: the spec is a gate input; scope drift is a finding with its own disposition.
  Context from cycle 4: the panels ran before the decisions existed, the scope question came
  from code and was adjudicated by the authoring session alone, the pre-build spec and its
  delta were both unmerged; cycle 5's delta open at handoff. Four alternatives weighed,
  including the one that looked obvious (compare with the ticket text) and the one that looked
  disciplined (fold every decision in first); both rejected with reasons.
- `docs/06-verify-gate.md`: "Spec conformance" section: injected spec pack to every leg, the
  spec-drift class both ways, REFINE-SPEC, the delta as a receipt-checked pre-push gate, and
  the test the class must pass before it is trusted.
- `docs/02-loop.md`: REFINE-SPEC in the disposition list; LEARN item 1 names the receipt.
- `docs/03-operating-contract.md`: §11, a decision that changes behaviour also goes into the
  delta; enforcement table row.
- `docs/16-inventory.md`, `STATUS.md`, `adr/README.md`: the rows.
- Merge note: a parallel session designed the same finding class the same evening as a
  "Spec-conformance finding" section in 06, from the principles (NOTE default, flag never fix,
  test the test). That section is kept as the home of the mechanism and this entry's material
  is folded into it; its assumption that the reviewer already holds the spec was checked and
  corrected, the class keeps its name `spec-drift`, and adr/0009 is the decision record for
  both.

## 0.2.5 (2026-09-10)

Sensor 2 changes tool: chisle replaces ponytail on the reference implementation, same ladder.

- `docs/05-sensor-stack.md`: Layer 2 names chisle, what it adds (prose ruleset, tool-output
  elision with its kill switch), why the swap (the vendor's 20-task comparison), the caveats
  (hooks read in full, a tag pin rather than a commit pin, elision as a possible new failure
  class); the wired-where row.
- `evidence/field-evidence.md`: section 5a, the chisle record with the comparison table and the
  pre-adoption audit; section 5 stays as the dated ponytail record.
- `docs/16-inventory.md`, `README.md`, `STATUS.md`: the Sensor 2 rows and the picture.
- `WRITING.md`: chisle joins the nameable tools.
- `templates/ticket.md`: "Escalation triggers" section. Without an explicit list of escalate-when
  conditions the agent infers its own bail-out criteria; the section makes them a first-class
  part of the spec `[field: Ichigo, "Harness Engineering", 2026-08-29]`.
- `docs/10-measurement.md`: headline ratio, accepted outputs over human review minutes. The
  numerator is merged PRs a human said yes to; the denominator is review-active minutes with
  idle wait excluded. The per-turn numbers diagnose; this ratio is the mandate signal.
- Merge note: a parallel session published the tool swap plus the two items above as a second
  "0.2.4" on 2026-09-10 morning; that entry is folded here, and 0.2.4 stays the browser QA
  runtime.

## 0.2.4 (2026-09-10)

The browser QA runtime, after evaluating the Playwright CLI against the reference product stack.

- `adr/0008`: the browser QA pass drives a CLI, not a protocol server or a browser extension;
  one session per persona, state saved once and restored; evidence on disk, a few lines in
  context; a missing runtime stops the pass instead of a hand-written script; the skill is
  tracked so a station worktree has it.
- `docs/06-verify-gate.md`: the runtime paragraph under the receipt gates, with the shakedown.
- `docs/05-sensor-stack.md`, `docs/15-design-system.md`: the row notes; the page tree the runtime
  writes is the input for the still-designed patterns check.
- `docs/13-failure-catalogue.md`: three rows (a gitignored skill is absent from every worktree;
  browser state saved during the SPA callback; the 0-byte auto-named page tree).
- `STATUS.md`: Browser QA pass row carries the runtime, the shakedown, the cold rehearsal and the
  gate on the skill itself (security pass, two-vendor panel, dispositions).

## 0.2.3 (2026-09-09, evening)

The evening's eight loop-infrastructure PRs on the reference product, and two decisions the day forced.

- `adr/0004`: decided, option (b): the guard permits a baseline write that only lowers a
  number. The day's seven collisions split into five from a merge-base diff bug and two real
  deadlocks.
- `adr/0006`: incident recorded, an agent merged a green PR under the owner's login on a
  handoff's instruction; decided that the loop does not merge and a handoff never instructs
  one; the qualified class waits for the bot identity to merge as itself.
- `docs/02-loop.md`: receipt-checked pre-push gates as a VERIFY step (browser pass measured,
  static analysis designed); the merge line; cycle 3 and cycle 4 rows in the cost table.
- `docs/05-sensor-stack.md`, `docs/06-verify-gate.md`: the receipt pattern, the rehearse-the-
  blocked-direction rule with its three defects, the strict-mode base_ref hardening, the
  worktree scanner degradation.
- `docs/07-roles-and-authority.md`: the measured worker-tier routing rule and the served-model
  audit (alias leak).
- `docs/14-pm-surface.md`: the tracker is real; the status-line shortcut is a dated past state.
- `docs/03-operating-contract.md`: claim a broken shared gate before fixing it; commit the real
  change before a throwaway commit; a handoff instructs a verify, never a merge.
- `docs/10-measurement.md`: factory-on-itself share (8 of 13 merges on 2026-09-09).
- `docs/13-failure-catalogue.md`: eight rows (introducing PR cannot exercise itself, two
  sessions on one red gate, the probe that swept an uncommitted fix, stale lock and a stale
  shared checkout, a baseline staged but not committed, a gate that cannot fail on bash 3.2,
  base_ref = HEAD, the alias leak).
- `templates/handoff.md`: the merge line.
- `STATUS.md`: static-analysis receipt gate (designed), worker-tier routing, the merge
  incident on the ruleset row, the factory-on-itself metric, the scanner caveat.

## 0.2.2 (2026-09-09)

Cycle 4 on the reference product: first batch (an epic with four stories) through the loop with three parallel
stations against a written contract. What it exposed, and where it landed:

- `docs/03-operating-contract.md` §11: agent-surfaced decisions (questions, dismissals,
  deviations) go to the escalation channel and the ledger, with default and deadline; labels
  on the ticket; write-back by hand until automated. Recorded after a measured lapse.
- `docs/13-failure-catalogue.md`: nine rows (queued canvas station, worktree provisioning
  drift, station wiped its venv, brief-planted field name, strict ratchet vs guard deadlock,
  impact-slice coverage floor, two PRs tightening one baseline, a false "suite is red", a
  review finding that contradicts the spec).
- `adr/0004`: follow-up on strict mode versus the agent guard, three options, one recommended.
- `STATUS.md`: escalation row updated; two new measured rows (contract-first parallel
  stations; fix station after the panel).

## 0.2.1 (2026-09-07)

Downstream fixes referenced. The design named the sensors; this records what broke in them on
the first full day and where each fix landed.

- `docs/05-sensor-stack.md`: four new layer-3 rules (a Stop hook reports a failure set once, a
  formatter pass is not a change, a gate that cannot fail is not a gate, a pre-push gate must
  read the ref list), the fork-and-PR path for a third party's tool, and the layer-4 Stop hook
  replaced by a check that blocks once, with its planted cases.
- `STATUS.md`: the ratchet and architecture rows carry the fix references; the pre-push and
  worktree rows carry the open defect and the pile.

## 0.2.0 (2026-09-07)

Coverage of the surfaces the first cut only named.

- `docs/14-pm-surface.md`: the PM workspace, a catalogue of its skills, the readiness rubric,
  the intake-to-ticket pipeline and the proposed/implemented/released boundary.
- `docs/15-design-system.md`: the design-standards repo as a knowledge-plane layer.
- `docs/16-inventory.md`: every mechanism mapped to what provides it today and what an adopter
  without an organisational standard must build.
- `docs/17-onboarding.md`: the Day 1 runbook (team-context repo, standard adoption, instruction
  split, memory move, three-mode spec retro-generation with owner review, ADR candidate table
  and mining, PM workspace, design system), with the reference product numbers.
- `templates/pm-skill.md`: a generic skill skeleton.
- `STATUS.md` and the README reading order extended.

## 0.1.1 (2026-09-07)

Visuals. The design had none: every mechanism was prose and tables only.

- `README.md`: the delivery line end to end, 9 layers in 3 frames (ergonomics, gates,
  after the PR), with an index table naming what each layer refuses and its evidence class.
- `docs/02-loop.md`: the loop redrawn with the knowledge plane at the centre, replacing the
  ASCII sketch that showed LEARN returning straight to SPEC without the hub. Both write-backs
  are now edges, and the memory arrow is drawn dashed because it fired zero times in two
  measured cycles.
- `docs/05-sensor-stack.md`: where each sensor fires inside one agent turn, plus a table of
  which checks are wired on the reference product and on the legacy core.

Diagrams are mermaid so they render on the forge, diff as text and can be adapted by a reader.
Fill encodes the evidence class from `WRITING.md`, never severity. `STATUS.md` stays the ledger.

## 0.1.0 (2026-09-07)

First consolidation. Derived from:

- The reference product dogfood, 2026-09-07: Day 1 bootstrap, cycle 1 (public-route fix), cycle 2
  (retire a payment path), the sensor-stack wiring;
- the head-and-hands harness trial on the reference product, 2026-09-05;
- the legacy-core flywheel work, 2026-09-04 to 09-07: design v0 and re-base, turn 0 adoption,
  turn 1 verification net, money tiering, ratchets, layering gate, complexity ratchet, sandbox
  boot;
- the operator contract and its rule set as of 2026-09-07;
- the planning-to-validation evidence audit and proposal v3, 2026-09-05;
- the measurement baseline and the scaling analysis, 2026-09-07.

Contents: 14 design documents, 3 case studies, 4 evidence files, 8 templates, 7 decision
records, the status ledger.
