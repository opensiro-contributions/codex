# Codex — native mission-policy constructor
**Canonical decision receipt:** [roadmap.md](roadmap.md)
**Level 1:** [issue.md](issue.md)
PLAN_ONLY · **DRAFT — NOT PUBLISHED**

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** One trusted project and managed Codex Goals; not arbitrary shell or company governance.
**Target transition:** S5=— -> S5=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 goals execute; S3 current commitments; Guardian unchanged; prospective input supplied without assuming S4; no S2 closure claimed; S5 mission decision.
**Function witness:** Hypothetical dependency deadline vs current features; actor chooses maintenance-only or normal mode within charter; operational results return.
**Counterfactual owner test:** No actor means no autonomous mission choice; manual baseline.
**Possible methodological negative control:** Static AGENTS.md or per-action permissions alone are not autonomous identity decisions.
**Contributor / maintainer priorities:** Open RFC, adoption unverified.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** At ccb6f95ebe53faf249a778b4f93302331774b1ea: codex-rs/tools/src/goal_spec.rs; codex-rs/ext/goal/src/api.rs and runtime.rs; codex-rs/app-server/src/request_processors/thread_goal_processor.rs; codex-rs/config/src/project_trust.rs; codex-rs/agent-roles/src/agent_role_config.rs.
**Closest existing solution:** GoalService and automatic continuation check status and deferral; trusted config constrains access, not autonomous mission choice.
**Relevant original Issues/PRs:** https://github.com/openai/codex/issues/65305 ; https://github.com/openai/codex/pull/30604 head 4f9870ea143b272929d0d8672ad0a403a359af19 concerns permission context.
**On-top distinctness:** Native mission decision and revision-bound downstream admission, not permission snapshot or external custody.
**Source ambiguity / rights blockers:** Bounded scan complete after Upstream #130; comment-channel novelty not certified by generic classifier; original does not accept external code PRs; fork Issues disabled.

## 3. Minimal complete S5 first-party C construction
**Required property:** Developer composes an autonomous bounded mission decision owner with actual operational effect and feedback.
Host authenticates configured actor using trusted project identity and revocable owner charter. Actor selects allowed mode and expected revision; host atomically records accepted decision. Extend managed Goal state with compatibility class and admitted revision; evaluate policy before goal create/start/resume/automatic continuation, including restored state. At GoalService and continuation admission use consistent revision check and native deferral, avoiding check/start races. Return actual typed disposition and observed result to actor. Stop remains available, default off.
**Architectural C-sufficiency argument:** Role is configurable but choice not parent-selected per decision; policy revision affects operation and feedback closes loop. Actor cannot modify charter or grant permission.
**Explicit non-goals:** Arbitrary shell restriction, permission expansion, bypassing Guardian, full governance replacement, S4 implementation, external integration requirement.

## 4. Priorities, optional alternative and stopping rules
**Implementation dependency graph:** project identity + charter/auth -> policy CAS -> Goal binding -> native admission -> effect/result feedback.
**P0 and P1:** Autonomous project mission choice/effect/feedback; trusted identity, auth/revocation, CAS revision, compatibility binding, all admission paths.
**P2:** NONE
**Alternative path:** Manual project policy and per-goal reconciliation.
**Stop:** Parent chooses every mode, prompt-only advice, no effect/feedback, or native equivalent.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** Proposed tests in codex-rs/ext/goal/tests/goal_extension_backend.rs and app-server v2 goal tests. Exact commands to be resolved against implementation checkout.
**Positive functional closure:** Two managed Goals in same project; actor changes charter-permitted mode; conflicting continuation deferred, compatible starts, dispositions and actual result returned.
**Independent alternative (where applicable):** Owner manually chooses mode and pauses/resumes each goal.
**Negative authority and compatibility (where applicable):** Revoked/absent actor, stale CAS, wrong project, incompatible restored Goal, disabled feature, host permission denial unchanged; stop always allowed.
**Matched native alternative:** Same fixture; measure manual interventions and errors.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** No autonomous decision, actual effect or feedback; stale authorization admitted; native equivalent.
**Validation state:** NOT_RUN
**Ownership of truth:** Index historical vector only; original source owns runtime facts; proposed design.
**Cost status:** NOT_MEASURED
**Next permitted action:** Exact comment review and owner consent after persisted-case gate; no implementation or publication.
**Human backlink:** [issue.md](issue.md)
**case receipt:** [roadmap.md](roadmap.md)
**AI disclosure:** AI-assisted hypothesis; no implementation, tests, maintainer acceptance or measured benefit claimed.
