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
Open RFC https://github.com/openai/codex/issues/65305 proposes repository-owned governance including Decapod. Open PR https://github.com/openai/codex/pull/30604 head 4f9870ea143b272929d0d8672ad0a403a359af19 concerns continuation permission context, not delegated mission choice. Existing S4 case model-lifecycle-s4-20261118 is distinct. No maintainer adoption verified. Historical 500-object Discussion scan blocker resolved by Upstream PR #130; 1,271 native Discussions read with no search errors. The generic channel classifier remains HISTORY_UNVERIFIED for existing-Issue comments by design; complete bounded evidence and manual channel/semantic reconciliation are required, not a NEW_PROPOSAL label.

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
No external publication or code changes. Exact existing-Issue comment requires owner approval and fresh recheck. Protocol: https://github.com/opensiro/upstream/blob/570e3cfc4dffa5e9ef7b6e519f336262779b7598/PROTOCOL.md

Pre-write drift check: main advanced to 474d0572d3bd0ae6f75a88d350a17180ca628e74 (#66170, spawn model catalog visibility). Diff inspected; no Goal admission seam changed. Preserve observed source pin; fresh recheck mandatory before outreach.

### Publication review — 2026-12-07
Accepted assessment blob and catalog review_ref unchanged at current Index 1b949ee5726b778aed211ddb02695352c5a69dfb. Original current HEAD 474d057; relevant Goal lifecycle unchanged from historical pin. Upstream patch https://github.com/opensiro/upstream/pull/130 merged at 0567fec7071dfada857b5cef9cb111bf11da7fd3. Bounded history scan complete, archive CHECKED_BOUNDED, two fork cases, zero recorded publications; historical completeness not asserted. All 25 target comments reviewed, none authored by xLagerFeuer; target OPEN, unlocked. RFC author seeks native governance and cautions against hypothetical questions about Decapod internals. No claim of a Decapod gap. Discussion https://github.com/openai/codex/discussions/39488 proposes owner revalidation of engineering decisions and future team authority; reuse its distinction between tool and decision rights. The proposed test specifically exercises an already delegated project mission-mode choice and native managed-Goal admission/feedback, rather than asking whether Decapod has a generic feature. Discussion #26901 addresses command environment contracts. Issues #19125, #33244, #37015, #41863, #43297, #48940 concern plan display, role selection, cross-repository coordinator, connector branch/project capabilities and write denial; adjacent or unrelated, no equivalent delegated mission loop established. Current PR #30604 remains open at 4f9870e and applies permission context, not project mission choice. Existing composition: roles, trusted project config, hooks and external kernel can support cooperation, but native continue_if_idle checks per-thread goal status/deferral; no verified first-party project-revision admission and return loop from these alone. Native experiment not run.

- Publication review source HEAD: 474d0572d3bd0ae6f75a88d350a17180ca628e74
- Publication review action: original_issue_comment
- Publication review destination: https://github.com/openai/codex/issues/65305
- Publication review title SHA256: 1b4cf890425bfdfde361d2cc2cda6310fc2261f1bcc292aa45385f355c378af6
- Publication review history SHA256: f1d0f0f31fe9e0e76da1ee8f5fad0c83a9aac7d1d0b553bb1e5f62974d1f429b
- Publication review resolution: REUSE_EXISTING
- Publication review rationale: Existing RFC #65305 covers broad governance; #39488 explicitly retains owner authority in solo mode, #30604 handles permission context, and no identical delegated mission choice with native Goal revision/admission/result feedback was identified in the bounded review. Offer a concrete scoped test, not a duplicate issue or a claim about missing Decapod internals. Target open/unlocked, 25 comments reviewed, no publisher comment; complete bounded search, generic comment-channel novelty unverified by design; no publication without exact consent.
