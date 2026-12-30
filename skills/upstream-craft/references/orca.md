# Orca contribution notes

Use these examples for stablyai/orca. Recheck current upstream guidance before
applying a past decision to new work.

- [Windows Git fallback](https://github.com/stablyai/orca/pull/74901). Maintainers
  preferred host Git installation guidance over routing plugin operations through
  WSL. Check product expectations before changing a shared execution path.
- [Simulator selection](https://github.com/stablyai/orca/pull/77510). Prefer an
  available booted simulator when appropriate. Preserve ownership and teardown
  behavior when changing resource selection.
- [Git capability probing](https://github.com/stablyai/orca/pull/79097). Test
  recovery after a failed probe and preserve unrelated fallback behavior.
- [ACP discovery](https://github.com/stablyai/orca/pull/79086). Distinguish
  missing observations from evidence of failure. Check the issue-linking rule
  and verify the closing reference after submission.
- [Worker follow-up report](https://github.com/stablyai/orca/issues/80743) and
  [maintainer fix](https://github.com/stablyai/orca/pull/80812). A controlled
  experiment isolated a circular wait. The fix preserved the guard and changed
  provider selection. Verify old queued work separately before resending it.
