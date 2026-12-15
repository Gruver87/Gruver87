# Max audit 2026-12-15 — principal synthesis

## Runners

| Model | Result |
|-------|--------|
| DeepSeek `deepseek-chat @ api.deepseek.com` | OK → `max_audit_2026-12-15_deepseek.md` |
| DashScope `qwen-max` | SSL EOF (aliyuncs); **401** (intl) — not used |
| Ollama `qwen2.5:14b` | OK → `max_audit_2026-12-15_qwen_ollama.md` |

## Local gates (Windows host)

Green exit: blackbox (+selftest), proofpack, chronoforge (+selftest), roomba, faultline, policy-gate, skill-scan, radar-news, market-radar, agent-skills validate.

False alarms cleared:
- agent-skills MCP: needs `pip install -e packages/radar_mcp` (CI already does) → **11 passed** after install.
- presenter: **1227 tests, 1 error** = missing local Playwright browser; CI installs `--with-deps`.

## Consensus (prefer DeepSeek over Qwen where they conflict)

- **Do not** strip `Not PASS` / `ready=false` from protocol/chronoforge (Qwen suggested; wrong for money/honesty contract).
- Docs gaps: Roomba CHANGELOG 0.5.15, skills install note, presenter Playwright note, chronoforge ready=false note — **fixed this pass**.
- Biggest operational gap: **unpushed ahead + PyPI lag** (needs «залей»).
- Presenter WIP stash recovered on `stash@{0}` + branch `recovery/wip-before-product-readme-refactor` (was briefly dropped; restored).

## Not touched

GitHub archives; protocol L1 fail-closed; market-radar live fail-closed behavior.
