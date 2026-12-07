A narrow Codex-native experiment for this RFC: distinguish a delegated project policy decision from custody, decision revalidation and per-action approval.

[Decision Continuity](https://github.com/openai/codex/discussions/39488) makes a useful distinction between tool permissions and decision authority. Its solo MVP leaves revalidation with the owner. An opt-in complementary test could let the owner delegate selection among predefined project mission modes (e.g. normal feature work versus maintenance-only) to a configured policy actor, without permitting that actor to expand its charter or host permissions.

Bind participating managed Goals to a project policy revision. If the actor legitimately changes the mode, an incompatible idle or restored Goal must not automatically resume under stale admission. Return the actual deferral and observed execution outcomes to the policy actor.

Codex already has native seams in [GoalService](https://github.com/openai/codex/blob/474d0572d3bd0ae6f75a88d350a17180ca628e74/codex-rs/ext/goal/src/api.rs) and [continue_if_idle](https://github.com/openai/codex/blob/474d0572d3bd0ae6f75a88d350a17180ca628e74/codex-rs/ext/goal/src/runtime.rs); #30604 addresses continuation permission context. The experiment is not a replacement for Decapod or a claim about its missing features.

A minimal fixture would use two managed Goals in one trusted project. Compare manual owner reconciliation against the delegated path: compatible work continues, conflicting work defers, and the decision actor receives actual outcomes. Negative controls: revoked actor, stale revision, wrong project, unchanged host permission denial, and unchanged default-disabled behavior.

This is a VSM-informed architecture hypothesis from OpenSiro, not implemented behavior or measured benefit. AI-assisted; native tests not run.
