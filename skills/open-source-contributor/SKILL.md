---
name: open-source-contributor
description: >
  Help users contribute to open-source projects. Use when finding contribution
  opportunities, triaging GitHub issues, reproducing bugs, planning minimal
  fixes, validating changes locally, or preparing and following up on pull requests.
---

# Open-source contributor

Start at the stage that matches the request. Stop at the requested deliverable.
A reproducible issue report can be a complete contribution.

## Core principles

- Understand the intended behavior and maintainer guidance before proposing changes.
- Keep each PR focused on one problem. Reuse existing helpers and test infrastructure.
- Preserve compatibility, error handling, resource ownership, and existing safeguards.
- Distinguish observations, hypotheses, controlled results, and real-world verification.
- Protect local changes, original failure evidence, and sensitive information.
- Stay within the authorization given for commits, pushes, and external communication.

## 1. Understand the project and find opportunities

Read the relevant contribution guide, development instructions, issue and PR
templates, and representative merged and declined PRs. For stablyai/orca,
also read [Orca contribution notes](references/orca.md).

Look for unexpected behavior in actual use, local logs, and unresolved issues
that maintainers welcome help with. Check whether a warning reflects a defect,
an intentional fallback, or a missing local dependency.

Prefer issues with clear user impact, agreed expectations, a feasible local
reproduction, and a small change that fits the existing architecture.
Check for active fixes and contributors already working on the issue.

When comparing candidates, rank them by value, reproduction difficulty,
regression risk, and fit with upstream priorities. Explain the ranking.

## 2. Check prior work, investigate, and reproduce

Search open and closed issues, PRs, commits, and releases. For a closed issue,
check why it closed, what the fix covered, and whether the affected version
contains the change. Identify any distinct path left uncovered.

Record the affected version, running build, environment, and source revision.
Trace the operation from its entry point to the observed outcome. Identify
the first divergence from expected behavior and separate downstream symptoms.

Reproduce in isolation when possible.

- Preserve the first failure and its exact inputs.
- Compare a failing case with a working control. Change one variable at a time.
- For concurrency bugs, exercise the actual lifecycle and relevant event order.
- Use the real decision logic under investigation. Document simulated boundaries.
- Record what would disprove the leading explanation.

Report impact, reproduction steps, evidence, relevant upstream work, likely
cause, and what remains unverified.

## 3. Plan a focused fix

Use the source, experiments, and maintainer feedback to propose the smallest
change that addresses the cause. Include the following where relevant.

- Root cause and intended behavior
- Recommended approach and meaningful alternatives
- Affected files, scope, and behavior to preserve
- Compatibility risks and rollback
- Regression cases and acceptance criteria

By default, present the plan in Chinese for review before implementation.
Proceed without asking again when the user has already authorized implementation.

## 4. Implement and validate locally

Confirm the upstream baseline. Use a dedicated branch or isolated worktree.

1. Add a regression test that captures the reported behavior.
2. Run it on the baseline and verify that it fails for the intended reason.
3. Implement the smallest sufficient fix.
4. Rerun the same test and confirm that it passes.
5. Run related tests and applicable project checks.
6. Review the final diff for unrelated changes and preserve existing user work.

For higher-risk changes, arrange independent review when authorized. Focus on
missed entry points, compatibility, concurrency, cleanup, and test effectiveness.

Record commands, revisions, results, failures, and coverage gaps. State which
parts ran end to end and which were tested only in isolation.

## 5. Contribute upstream and follow through

Recheck current templates, contribution rules, and overlapping work before
submission. If maintainers announce a planned fix, clarify ownership before
duplicating their effort.

For issues, describe impact, steps, expected and actual behavior, evidence,
and the confidence level of the diagnosis. Sanitize public attachments and
verify that redaction preserves the reported results.

For PRs, explain the change, rationale, tests, risks, and related issue.
Use closing keywords only when the PR fully resolves the issue. Accurately
report incomplete checks and follow the project policy on AI disclosure.

When reviewing feedback, check the revision and behavior it refers to.
Evaluate each suggestion against the evidence. Respect product decisions,
narrow scope where appropriate, rerun affected tests, and reply courteously.

Track merge, release inclusion, local installation, and real-world verification
separately. Before retrying old work, check whether another task completed it.

## Output conventions

- Use Chinese for user communication, analysis, and plans by default.
- Use English for issues, PRs, commits, and maintainer replies unless the project
  or user specifies another language.
- Provide copy-ready Markdown for drafts.
- For analysis-only requests, leave code and external services unchanged.
