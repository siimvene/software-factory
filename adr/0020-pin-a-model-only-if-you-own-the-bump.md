# 0020. The factory names model tiers; a pin belongs to whoever owns the bump

- **Status:** accepted
- **Date:** 2026-12-22
- **Deciders:** the operator
- **Supersedes:** [0015](0015-every-agent-station-runs-the-top-tier.md) (every station on the top
  tier, alias pinned to one release in every config directory)

## Context

The factory is applied to a project once. After that the project lives on its own: the team
changes its copy, and a central update does not reach it, nor should it change a team's line
without the team's decision.

0015 put a model release into the design. The workstation runbook then handed that release to
every adopter, as an environment pin and an override in three settings blocks. By 2026-12-22 the
reference machine had moved on and the runbook still installed the previous release
`[measured 2026-12-22]`. In a project nobody updates centrally, such a pin fails slowly: the team
stays on an old model until the vendor retires it.

An unpinned alias has the opposite risk: behaviour can change on the vendor's schedule. On one
vendor benchmark a new release scored 78.6 % against its predecessor's 91.2 %, and 95.4 % against
91.1 % once the harness showed the remaining context
`[field: vendor system card, as reported by llm-stats.com, 2026-12-21]`. Whether a release is an
improvement depends on the harness it runs in, so only someone who measures their own line can
say when to move.

0015 also ruled out mid-tier stations. The operator reopened that on 2026-12-22: bounded work
with a tight mechanical check may run on the mid tier. This is a routing decision, not a new
measurement. 0015's finding stands: no tier effect has been measured either way.

## Decision

**We will name tiers in the design and leave releases to the people who run it.**

1. **The factory ships no model release.** Documents, templates and settings blocks name a tier
   (top, mid, reviewer) or the vendor's bare alias. Dated records and evidence keep the release
   they measured.
2. **Pin only if you own the bump.** A pin needs a named owner, a way to compare the old release
   with the new one on the owner's own tasks, and a check of the served model. Without all three,
   use the alias. A team may pin for a delicate stretch, with an owner and an expiry date.
3. **A pin is bumped after a replay.** Run a fixed set of past tasks on both releases, several
   runs each, and compare gate results, known defects found, cost and wall-clock. No clear
   regression: bump, and keep the old release as the rollback. One run per side cannot separate an
   effect from variance (about 35 % on cost between equivalent runs `[measured 2026-09-29]`), so
   the replay catches breakage and large shifts only.
4. **Routing is by payoff.** Mid tier for bounded, well-specified work with a tight mechanical
   check. Top tier for architecture, money paths, security, persistence and concurrency, debugging
   with an unknown root cause, findings-driven fixes and high ambiguity. When unsure, top tier.
   Every station on a review path runs the top tier or the reviewer model, including one that only
   merges or filters findings. No low-tier stations.
5. **Unchanged from 0015:** the model is passed explicitly on every spawn; effort floor medium,
   high for the risk classes 0015 lists; the orchestrating session runs high; escalation is by
   re-brief; cross-vendor reviewers are not stations.
6. **Central updates are offered, not pushed.** The changelog says what changed and why, and the
   team decides whether to take it. A security fix or a broken gate may be sent as a pull request,
   which the team can refuse.

## Consequences

- **Positive:** a scaffolded project carries nothing that expires with a model release. Check: no
  release identifier in the settings blocks of `deploy/01-workstation-macos.md` or in `templates/`.
- **Positive:** the gates have to hold whichever model wrote the code, which is what they are for.
- **Cost:** a team on the alias can see behaviour shift mid-project with no change of its own. Its
  tests, review gate and required checks are the detection.
- **Cost:** routing is a judgement per station again, the surface 0015 removed because it had
  leaked. The routing audit ([docs/10](../docs/10-measurement.md)) covers it by comparing the
  served model with the tier the brief asked for.
- **Follow-ups:** the replay set does not exist yet (operator) `[proposed]`. Until it does, the
  reference machine's own pin meets only part of rule 2.

## Alternatives considered

- **One central manifest mapping tiers to releases:** correct only while every project keeps
  pulling from it. A project scaffolded once does not, so the manifest becomes the stale pin again.
- **Pin everywhere and bump centrally:** changes a team's line without its decision.
- **Alias everywhere, the reference machine included:** gives up a controlled comparison where
  there is an owner and an audit to run one.
- **Keep the single-tier rule of 0015:** simpler to audit, at about twice the station bill
  `[measured 2026-09-08..09]`, for bounded work whose result a mechanical check already decides.

## Evidence

- `evidence/reference-sensor-trial-2026-09-29.md`: run-to-run spread.
- [docs/13](../docs/13-failure-catalogue.md): the alias leak of 2026-09-08.
- [docs/07](../docs/07-roles-and-authority.md): the six mid-tier build cycles.
