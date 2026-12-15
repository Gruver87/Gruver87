# GitHub topics applied — 2026-12-15

## Runners

- DeepSeek: `deepseek-chat @ api.deepseek.com` — `topics_plan_2026-12-15_deepseek.md`, `topics_remainder_2026-12-15_deepseek.md`
- Qwen: `Ollama qwen2.5:14b` — `topics_plan_2026-12-15_qwen_ollama.md`, `topics_remainder_2026-12-15_qwen_ollama.md`
- DashScope qwen-max: FAIL (см. `topics_plan_2026-12-15_qwen_max*_FAIL.md`) — не подменялся Grok
- Apply: `gh api -X PUT repos/Gruver87/{repo}/topics` (лимит ≤20)

## Policy

- Prefer DeepSeek plan; roomba +`linux`/`macos`/`cross-platform`; protocol ensure `dup-labs`
- Remainder: DeepSeek + лёгкая нормализация (l1→layer1; futures без auto-trade)

## Batch 1 (active product set) — 16 OK

Gruver87, dup-agent-roomba, dup-agent-skills, dup-blackbox, dup-chronoforge, dup-content-engine, dup-faultline, dup-lab, dup-market-radar, dup-policy-gate, dup-presenter, dup-proofpack, dup-protocol, dup-protocol-experimental, dup-radar-news-mcp, dup-skill-security-scan

## Batch 2 (remainder / legacy) — 9 OK

absolute-blockchain, absolute-futures-bot, absolute-trading-bot-final, dup-evidence-graph, dup-market-ping, dup-protocol-v2, dup-skill-trust-plane, dup-skills-eval, trading-terminal

## Skipped

- `absolute-blockchain-ultimate` — уже 20 topics, не трогали

## Honesty

- Topics = discoverability only. Не PASS / soak / audit.
- Не путать absolute-futures-bot с market-radar spot auto.
