# Ecosystem pass 2026-12-15 — principal synthesis

## Runners (real)

| Model | Runner line | Result |
|-------|-------------|--------|
| DeepSeek | `deepseek-chat @ https://api.deepseek.com` | OK → `ecosystem_pass_2026-12-15_deepseek.md` |
| Qwen Max (DashScope) | `dashscope.aliyuncs.com` SSL EOF; `dashscope-intl` **401 Unauthorized** | Cloud Qwen Max **not used** |
| Qwen family fallback | `Ollama qwen2.5:14b @ http://127.0.0.1:11434/api/generate` | OK → `ecosystem_pass_2026-12-15_qwen_ollama.md` |

No Grok stand-in. No invented PASS/soak.

## Consensus

1. **Tier split OK** — main tools / reliability tools / R&D archive. Do **not** merge BlackBox↔ProofPack or PolicyGate→Radar.
2. **Fix now:** Gruver87 link to archived `dup-lab`; productize READMEs for `dup-agent-skills`, soften soak theatre on `dup-radar-news-mcp` / `dup-market-radar` hero; rescue unpushed commit on archived `dup-protocol-experimental` (unarchive→push→rearchive).
3. **Leave alone:** `dup-protocol` money/soak discipline; other GitHub archives.
4. **Ship later (needs «залей»):** push+PyPI for blackbox 0.2.78, proofpack 0.9.9, faultline 0.2.34, policy-gate, skill-security-scan, protocol ARCHIVE docs, Gruver87.
5. **No merge** of agent-skills into market-radar (Qwen floated it; DeepSeek correctly vetoed until after README cleanup — skipped).

## Principal actions this pass

See commits on Gruver87 / agent-skills / market-radar / radar-news-mcp / protocol-experimental.
