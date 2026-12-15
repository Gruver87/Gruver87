# Ship order triple — 2026-12-15

## Runners

- DeepSeek: `deepseek-chat @ api.deepseek.com` — OK (`ship_order_2026-12-15_deepseek.md`)
- Qwen Ollama `qwen2.5:14b`: **timeout** ×2 (300s / 240s) — FAIL files if any; **не подменён Grok**
- Principal: merge DeepSeek order + live PyPI/tag facts

## Order (execute)

1. dup-blackbox → push → CI → tag `v0.2.78` (PyPI 0.2.77)
2. dup-proofpack → push → CI → tag `v0.9.9` (PyPI 0.9.8)
3. dup-chronoforge → push → CI → **no tag** (0.1.17 already on PyPI)
4. dup-faultline → push → CI → tag `v0.2.34` (PyPI 0.2.31)
5. dup-policy-gate → push → CI (no PyPI package)
6. dup-skill-security-scan → push → CI
7. dup-agent-roomba → push → CI → tag `v0.5.15` (PyPI 0.5.14)
8. dup-agent-skills → push → CI
9. dup-lab → push → CI
10. dup-radar-news-mcp → push → CI
11. dup-presenter → push → CI → **no tag** (0.1.50 already on PyPI)
12. dup-market-radar → push → CI (ignore TEMP/)
13. dup-protocol → push → CI only (archive; no new wheel unless intentional)
14. Gruver87 → commit topics deliberation → push

## Hard rules

- Never commit `.cursor/` or `TEMP/`
- CI green before any tag/PyPI
- CI green ≠ soak / PASS
- Watch CI workflow (ci.yml), not only publish

## Honesty

Qwen timeout recorded; ship continues with DeepSeek + principal PyPI facts. Retry Qwen mid-queue when Ollama free.
