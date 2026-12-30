---
name: cross-verify
description: Use when a single task implementation is complete and requires unbiased acceptance verification by a fresh, independent agent before claiming completion, closing the task, or merging.
disable-model-invocation: true
---

# Independent Task Verification

Verify a completed single task with a fresh, isolated agent that has no access to the implementing agent's history or self-test conclusions.

## Workflow

1. **Gather baseline & deliverables:** Collect original requirements, confirmed changes, scope boundaries, and exact deliverable commit SHA / artifact hash.
2. **Draft the delegation brief:** Fill all 4 mandatory sections using [references/delegation-template.md](references/delegation-template.md). Do not launch verification if any section is missing.
3. **Select & verify model:** Follow `P1 → P2 → P3` priority below; record both providers, actual model used (to catch silent fallback), and tier.
4. **Launch a fresh, independent agent:** Start with zero inherited conversation history. Pass **only** the delegation brief and [references/verification-report-format.md](references/verification-report-format.md).
5. **Judge overall acceptance:** Verify ID coverage, verified commit/artifact hash, raw evidence, and apply the acceptance gate.

## Delegation Brief: 4 Mandatory Sections

1. **Task Requirements:** Original requirements, confirmed changes, and functional boundaries (in-scope vs. out-of-scope). Number each item (`REQ-1`, ...) and mark mandatory vs. optional.
2. **Necessary Context:** Business rules, docs, dependencies, and constraints. Objective facts only.
3. **Verification Environment:** Deliverable version (commit SHA / artifact hash), workspace, runtime dependencies, test data, and permissions.
4. **Acceptance Criteria:** Per-item steps, expected results, failure conditions, and required evidence (command output, logs, screenshots, API responses).

**ID Consistency Rule:** `Task Requirements IDs == Acceptance Criteria IDs == Verification Results IDs`. Any missing mandatory requirement in the criteria or report is treated as `UNVERIFIED`.

## Model Selection Priority

- **P1:** Model from a **different provider** than the implementing agent.
- **P2:** **Different model** from the same provider.
- **P3:** **Fresh, independent instance** of the same model.

## Isolation Rules

- Never inherit the implementing agent's conversation history or debugging chain.
- Never disclose the implementing agent's self-test results or leading hints (e.g., "already passes").
- Never accept code reading or handoff summaries as verification; require direct execution evidence.

## Verdict & Acceptance Gate

Judge each requirement independently with primary evidence:

- **`PASS`:** Executed per criteria, meets expected result, no failure conditions triggered, raw evidence attached.
- **`FAIL`:** Mismatches expected result or hits a failure condition, with reproduction steps and failure evidence.
- **`UNVERIFIED`:** Cannot be executed due to missing environment, permissions, dependencies, or omitted from criteria/report.

### Overall Acceptance Status

| Overall Status | Condition |
| :--- | :--- |
| **`ACCEPTED`** | All mandatory items are `PASS` with raw evidence (and verified commit/artifact hash matches). |
| **`REJECTED`** | Any mandatory item is `FAIL`. |
| **`BLOCKED`** | No mandatory item is `FAIL`, but at least one mandatory item is `UNVERIFIED` (including omitted items). |

Never downgrade `UNVERIFIED` to `PASS`.
