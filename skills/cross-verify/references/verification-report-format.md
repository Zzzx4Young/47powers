# Independent Verification Report

> **ID Consistency Rule:** Report must cover the exact set of IDs from the delegation brief. Any omitted mandatory ID is treated as `UNVERIFIED`.

## Summary
- **Task:** `<name / ID>`
- **Implementing Model Provider:** `<provider>`
- **Verification Model Provider:** `<provider>`
- **Actual Verification Model:** `<actual runtime model>` (`P1` / `P2` / `P3`)
- **Verified Commit SHA / Artifact Hash:** `<actual verified commit SHA or artifact hash>`
- **Overall Verdict:** `ACCEPTED` / `REJECTED` / `BLOCKED`
- **Mandatory Items:** `<passed>/<total> PASS`, `<failed> FAIL`, `<unverified> UNVERIFIED`

## Per-Item Results

| ID | Level | Verdict | Summary |
| :--- | :--- | :--- | :--- |
| `REQ-1` | Mandatory | `PASS` / `FAIL` / `UNVERIFIED` | `<one-line result or blocker>` |
| `REQ-2` | Mandatory | `PASS` / `FAIL` / `UNVERIFIED` | `<one-line result or blocker>` |

## Evidence

### `REQ-1` — `<PASS / FAIL / UNVERIFIED>`
- **Executed:** `<commands or actions run>`
- **Observed:** `<actual output or behavior>`
- **Raw Evidence:**
  ```text
  <stdout/stderr, log excerpt, or artifact/screenshot path>
  ```
- **Failure / Blocker** *(if `FAIL` or `UNVERIFIED`)*: `<repro steps or missing env/permission>`

### `REQ-2` — `<PASS / FAIL / UNVERIFIED>`
- **Executed:** `<commands or actions run>`
- **Observed:** `<actual output or behavior>`
- **Raw Evidence:**
  ```text
  <stdout/stderr, log excerpt, or artifact/screenshot path>
  ```
- **Failure / Blocker** *(if `FAIL` or `UNVERIFIED`)*: `<repro steps or missing env/permission>`

## Gate Rule
- **`ACCEPTED`:** All mandatory items are `PASS` with raw evidence (and verified commit/artifact hash matches).
- **`REJECTED`:** Any mandatory item is `FAIL`.
- **`BLOCKED`:** No mandatory item is `FAIL`, but at least one mandatory item is `UNVERIFIED` (including omitted items).
