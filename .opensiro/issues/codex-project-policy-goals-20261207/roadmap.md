# Codex — mission policy

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: openai/codex
- Original HEAD: ccb6f95ebe53faf249a778b4f93302331774b1ea
- Observed at: 2026-12-07
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/042d1184dc00f41df41165aff670e0be1fbc9c22/assessments/co/codex.md
- Accepted assessment blob SHA: 60c8459fdf05904f9ed29f552816ace9486e8410
- Accepted review ref: b974893c90048d147207ae9004489c02f3116426
- Accepted reviewed at: 2026-09-17
- System in focus: One trusted repository and managed Codex Goals.
- Repository-wide source map: CLI/TUI/app-server, Goals, agents, Guardian, message board, model/memory, config/trust, tests; source screen, not exhaustive verification.
- Priority rationale: distinct S5 governance hypothesis; S4 separate case; S2 unresolved.
- Accepted VSM vector: S1=A · S2=— · S3=C · S3*=C · S4=— · S5=—
- Target transition: S5=— -> S5=C
- Proposed C construction: Developer-composed, owner-delegated autonomous project mission choice; native Goal admission effects and feedback.
- C sufficiency falsifier: Parent makes every choice, prompt-only advice, no effect/feedback, or native equivalent already exists.

## Rights and authority
Apache-2.0; original welcomes issues/discussion, not external code PRs. Matching fork ACTIVE/ALLOW; Issues disabled. No public action authorized.

## Existing work / overlap
Open RFC https://github.com/openai/codex/issues/65305 proposes repository-owned governance including Decapod. Open PR https://github.com/openai/codex/pull/30604 head 4f9870ea143b272929d0d8672ad0a403a359af19 concerns continuation permission context, not delegated mission choice. Existing S4 case model-lifecycle-s4-20261118 is distinct. No maintainer adoption verified. HISTORY_UNVERIFIED: GraphQL discussion scan bound reached; no approval request.

## Function ownership
- S1 disposition: A; coding turn/tools; no target.
- S2 disposition: —; message board/subscriptions/worktrees, peer interference closure not established; defer.
- S3 disposition: C; agent list/followup/interrupt and graph; no target.
- S3* disposition: C; Guardian independent reviewer; no target.
- S4 disposition: —; model/memory and continuation alone not strategic adaptation; separate case.
- S5 disposition: —; owner instructions/permissions not an autonomous policy loop; P0.
- Scenario basis: HYPOTHETICAL
Owner permits normal feature work or maintenance-only. Breaking dependency deadline conflicts with feature commitments. Composed actor chooses mission; native managed goals defer/continue accordingly and return actual results. Parent charter bounds choice; no distinct parent identity closure demonstrated.

## Parallel contribution-on-top review
- Evaluation object: native managed Goal policy decision and effect loop.
- Existing-work overlap: RFC governance; PR permission context; external Decapod adapters not native proof.
- Our on-top contribution: delegated mission decision, revision-bound native admission and result feedback.
- Incremental benefit: consistent admission across managed goals without manual reconciliation; hypothetical.
- Decision scope: architecture proposal only.

## Capability priority
- P0: Owner-delegated autonomous project mission choice, native Goal effect and feedback.
- P1 dependencies: Trusted project identity, actor authentication/revocation, CAS revision, compatibility binding, all managed admission paths and feedback.
- P2 optional: NONE

## Implementation options
Reuse configured role and project trust; proposed host-validated charter and CAS revision, bind goal class, check at mutation/start/resume/automatic continuation including restored state; typed disposition and actual result to actor. Preserve stop, disabled default and host permission denials. Relevant paths at original HEAD: codex-rs/tools/src/goal_spec.rs; ext/goal/src/api.rs and runtime.rs (under codex-rs); app-server/src/request_processors/thread_goal_processor.rs; config/src/project_trust.rs; agent-roles/src/agent_role_config.rs.

## Specification and domain alternatives
Manual mode choice/reconciliation baseline. External governance adapter optional. No Profile/Skills or domain fork change. Historical assessment age 81 days; recommend rereview, no regrade.

## Cost experiment
Matched two-goal fixture; compare operator interventions/errors, not run.
- Cost status: NOT_MEASURED

## Delivery and publication
- Result: NEEDS_EVIDENCE
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: compatible/incompatible goals, restored stale revision, wrong project, revoked actor, disabled default, host permission unchanged, observed feedback.
- Validation state: NOT_RUN
- Proposal falsifier: No autonomous choice, no actual effect or feedback, stale authorization accepted, or native equivalent.
- External issue: DRAFT — NOT PUBLISHED
History gate blocked. No external publication, no code changes. Protocol: https://github.com/opensiro/upstream/blob/570e3cfc4dffa5e9ef7b6e519f336262779b7598/PROTOCOL.md

Pre-write drift check: main advanced to 474d0572d3bd0ae6f75a88d350a17180ca628e74 (#66170, spawn model catalog visibility). Diff inspected; no Goal admission seam changed. Preserve observed source pin; fresh recheck mandatory before outreach.
