# Scoped Agent Review

**Solves:** Keeping an agent's review verdict from being used beyond what the review covered \
**Used in:** No architecture yet; proposed for the producer–reviewer architecture in [Discussion #61](https://github.com/aaif/wg-workflows-and-process-integration/discussions/61) \
**Requires capabilities:** Execution engine · reviewer agent with read-only access · state/context store · audit log \
**Related patterns:** [Deterministic acceptance gate](deterministic-acceptance-gate.md) · [Bounded convergence loop](bounded-convergence-loop.md) · [Human approval gate](human-approval-gate.md) · [Proposal/execution split](proposal-execution-split.md)

> **Terminology:** Core terms follow the [workflow taxonomy](../../taxonomy/terms.md).
> A **brief** is the instructions and material the workflow gives the reviewer.
> *Brief* is not yet a taxonomy term.

## Problem

One agent produces an artifact and another agent reviews it. The review comes
back as "pass" or "needs changes". The verdict alone does not say what the
reviewer was asked, which version it read, or what it left unchecked.

## Why this is hard

- The request shapes the review. A reviewer told that a part is already fine
  may not look there. In a study of 14 LLM judges,
  [the framing of the question shifted their judgments](https://arxiv.org/abs/2601.13537).
- A fix made for one reviewer can break an area that another reviewer has
  already passed. It can also add a defect that no earlier finding mentions.
- A repeat review needs the earlier findings to confirm the fixes, but the same
  history can influence the new verdict. In one study, prior scores placed in
  the prompt
  [shifted LLM judges' ratings toward those scores](https://arxiv.org/abs/2608.25869).
- Reviewers that agree can share a blind spot.
  [Errors are correlated across language models](https://proceedings.mlr.press/v267/kim25e.html),
  including models from different providers.
- A reviewer can be wrong. Following a false finding can damage a correct
  artifact.

The linked studies support these risks; they do not test this pattern. The
invariants below are proposed WG guidance.

## Solution

The brief tells the reviewer which version to examine, what question to
answer, and which constraints and material apply. The workflow saves the review
with its brief: the version, what was checked, what was not checked, and the
findings with their evidence.

```mermaid
flowchart TD
    B["Workflow issues the brief"] --> R("Reviewer examines one exact version")
    R --> C["Review saved for that version"]
    C --> D["Workflow applies its declared rule:<br/>accept, revise, escalate, or stop"]
    D -->|"revised version"| B

    class R agent
    class B,C,D workflow
    classDef workflow fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef agent fill:#ffedd5,stroke:#ea580c,color:#7c2d12
```

> **Diagram legend:** Orange = agent-driven work. Blue = workflow-controlled
> activities and decisions.

The list of what was checked is the reviewer's own claim. Where reads are
logged, the workflow can compare that list with the files opened. Opening a
file does not prove it was reviewed well.

A revised version gets two separate checks:

1. **A new review.** The reviewer examines the new version without seeing
   earlier verdicts or findings.
2. **A check of earlier findings.** Each one is compared with the new version
   and marked resolved, open, or disputed.

A deterministic rule can check that the saved review is complete, matches the
current version, and has no open blocking finding. It cannot check whether the reviewer
was right; review quality belongs to the Accuracy & Reliability WG.

As in the related patterns, a missing, failed, or abandoned review never counts
as acceptance, and a verdict does not authorize a protected effect.

## Invariants (must hold in any implementation)

- The workflow issues the brief and stores it with the review. Producer text
  is marked as such.
- The brief does not state or suggest an expected verdict for any part of the
  artifact.
- The reviewer does not share the producer's working context and cannot change
  the artifact.
- The saved review lists what was not checked, including material the reviewer could
  not open. "Not checked" is never shown as "no findings".
- A new version reopens every required review, including those that passed the
  previous version. A declared rule may narrow the scope; parts left out are
  recorded as not checked.
- The new review and the check of earlier findings are recorded separately.
  Resolving old findings does not count as reviewing the new version.
- Every finding gives a location and evidence. A declared rule or a person
  settles a disputed finding; the producer or reviewer cannot settle it alone.
- When several reviews are used together, the workflow records the model,
  brief, and context they shared. Disagreements stay visible. Agreement alone
  is not treated as independent confirmation.
- The saved review outlives the reviewer's session. A finding guides later reviews
  only after a person authorized to change the review criteria confirms it. It
  is then written as something to check, without the earlier verdict.

## Failure modes when violated

- Brief written by the producer, or carrying an expected verdict → the review
  passes without examining the risky part.
- Shared working context → the reviewer repeats the producer's mistake.
- Unchecked parts not listed → a person sees "no findings" and approves a
  section nobody opened.
- Only old findings rechecked → a fix breaks an area another reviewer passed,
  and the old pass is still displayed.
- Finding accepted without evidence → the producer changes correct work.
- Shared model or brief not shown → one common error appears as three separate
  passes.
- Review lost with the session → open findings disappear.
- Unconfirmed finding reused in later briefs → later reviews repeat one
  reviewer's mistake.

## Implementation approaches (illustrative, not requirements)

Implementations differ in **which part of the review they control**. None
supplies the whole pattern.

| Part controlled | Documented mechanism | What it provides | What must be added |
|---|---|---|---|
| Reviewer context and tools | [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) | Fresh context window, configurable tool list, choice of model | Workflow-issued brief (the calling agent writes the delegation message); check on shared instruction files; version binding; stored review |
| Review of a versioned change | [GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) | Pull request comments. By default they do not count toward required approvals, and new pushes are not automatically re-reviewed | Reopening required reviews on each new version; list of unchecked parts; separate check of earlier findings |
| Record format | [in-toto attestation Statement](https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md) | A typed statement about artifacts identified by digest | Fields for brief, coverage, and findings; source authentication; rule that reads the record |

## Known uses outside agents

Financial audits report limits on what was examined: under
[PCAOB AS 3105](https://pcaobus.org/oversight/standards/auditing-standards/details/AS3105),
scope restrictions may require a qualified opinion or a disclaimer. The
agent-specific delta is volume and shared origin: many reviews can arrive
quickly from one model and one brief.
