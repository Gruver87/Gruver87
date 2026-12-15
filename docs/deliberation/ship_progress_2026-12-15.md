# Ship progress — 2026-12-15

## Done

| Repo | Push | CI | Tag/PyPI |
|------|------|-----|----------|
| dup-blackbox | yes | green (macos rerun once) | **v0.2.78** on PyPI |
| dup-proofpack | yes | green | **v0.9.9** on PyPI |
| dup-chronoforge | yes | green | no tag (0.1.17 already) |
| dup-faultline | yes | green | **v0.2.34** on PyPI |
| dup-policy-gate | yes | green | no PyPI |
| dup-skill-security-scan | yes | green | no PyPI |
| dup-agent-roomba | yes | green after purge dry-run fix + macos rerun | tagging v0.5.15 |

## Notes

- DeepSeek+Qwen used for ship order + per-repo checks; Qwen ship-order timed out once then recovered on short prompts
- macos-14 unsupported on org; stick with macos-latest; occasional ~15m cancel → `gh run rerun --failed`
- Roomba: R02 kept; dashboard maps empty-cache dry-run → 200
- Honesty: CI green ≠ soak / PASS

## Remaining

agent-skills → lab → radar-news-mcp → presenter (no retag 0.1.50) → market-radar → protocol → Gruver87 docs
