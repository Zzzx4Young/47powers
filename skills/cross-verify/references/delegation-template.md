# Independent Verification Delegation Brief

> Sole input for the verification agent. Exclude the implementing agent's conversation history, self-test conclusions, and leading hints.
> **ID Consistency Rule:** Every ID in Section 1 must have a matching entry in Section 4.

## Metadata
- **Task:** `<name / ID>`
- **Implementing Model Provider / Model:** `<provider>` / `<model>`
- **Target Verification Model Provider / Model:** `<provider>` / `<model>`
- **Model Priority Tier:** `P1` / `P2` / `P3` *(if not P1, state reason)*
- **Target Commit SHA / Artifact Hash:** `<commit SHA or artifact hash>`

## 1. Task Requirements
- **Original Requirements:**
  - `REQ-1` [Mandatory]: `<requirement>`
  - `REQ-2` [Mandatory]: `<requirement>`
- **Confirmed Changes:** `<approved changes or None>`
- **Boundaries:** In-scope: `<scope>` | Out-of-scope: `<exclusions>`

## 2. Necessary Context
- **Business Rules:** `<rules>`
- **References:** `<doc / spec paths>`
- **Dependencies & Constraints:** `<dependencies, limits, security/perf constraints>`

## 3. Verification Environment
- **Deliverable Version:** `<branch / tag / commit SHA / artifact path>`
- **Workspace:** `<absolute path>`
- **Runtime & Test Data:** `<runtime versions, env vars, start command, fixtures/accounts>`
- **Permissions:** `<allowed commands, read/write scope, network limits>`

## 4. Acceptance Criteria
### `REQ-1` [Mandatory]
- **Steps:** `1. ... 2. ...`
- **Expected Result:** `<observable outcome>`
- **Failure Condition:** `<explicit fail condition>`
- **Required Evidence:** `<command output / logs / HTTP response / screenshot>`

### `REQ-2` [Mandatory]
- **Steps:** `1. ... 2. ...`
- **Expected Result:** `<observable outcome>`
- **Failure Condition:** `<explicit fail condition>`
- **Required Evidence:** `<command output / logs / HTTP response / screenshot>`
