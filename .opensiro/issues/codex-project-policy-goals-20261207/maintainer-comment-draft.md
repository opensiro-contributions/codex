One narrow native Codex experiment for this RFC would distinguish project identity decisions from custody and per-action approvals.

In an opted-in trusted project, let the owner explicitly delegate selection among chartered mission modes (for example, normal feature work versus maintenance-only) to a configured policy actor, without delegating any ability to expand host permissions. Bind participating managed Goals to a project policy revision. When the actor changes the mission mode, an incompatible idle or restored Goal must not automatically continue under stale admission; return the actual deferral and observed execution outcomes to the actor.

GoalService and continue_if_idle already provide native lifecycle seams; #30604 addresses permission context. The additional experiment is an identity-level decision with revision-bound native admission and operational feedback, not another permission approval or a replacement for Decapod.

A minimal acceptance fixture would use two managed Goals in one trusted project, with compatible work continuing and conflicting work deferred after an authorized mode change. Negative controls: revoked actor, stale revision, wrong project, unchanged host permission denial, and unchanged default-disabled behavior.

This is a VSM-informed architecture hypothesis from OpenSiro, not a claim of implemented behavior or measured benefit. AI-assisted; native tests not run.
