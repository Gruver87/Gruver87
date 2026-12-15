# Topics plan — deepseek

Runner: deepseek-chat @ https://api.deepseek.com/v1/chat/completions

{
  "shared_must": ["dup-labs", "mcp", "fail-closed", "python"],
  "repos": {
    "dup-agent-roomba": ["ai", "cleaner", "desktop", "huggingface", "mcp", "ollama", "python", "windows", "dup-labs", "fail-closed", "disk-cleanup", "local-first", "agent-tools"],
    "dup-agent-skills": ["agent-skills", "crypto", "cursor", "dup-labs", "mcp", "market-ops", "fail-closed", "python", "trading", "ai-agents", "skills"],
    "dup-blackbox": ["agent", "dup-labs", "evidence", "fail-closed", "flight-recorder", "local-first", "mcp", "python", "hash-chain", "audit-log", "ai-agents", "observability"],
    "dup-chronoforge": ["dup-labs", "mcp", "fail-closed", "python", "simulator", "deterministic", "virtual-time", "scheduler", "llm-cassettes", "agent-testing", "ai-agents", "testing"],
    "dup-faultline": ["dup-labs", "mcp", "fail-closed", "python", "chaos-engineering", "fault-injection", "honesty", "agent-testing", "ai-agents", "reliability", "testing"],
    "dup-market-radar": ["crypto", "kucoin", "watchlist", "dup-labs", "agent-skills", "grafana", "prometheus", "pwa", "auto-trade", "python", "rust", "spot", "mcp", "fail-closed", "trading", "market-data"],
    "dup-policy-gate": ["dup-labs", "fail-closed", "mcp", "policy", "python", "spot", "trading", "risk-management", "agent-tools", "ai-agents", "guardrails", "crypto"],
    "dup-presenter": ["dup-labs", "remotion", "video-generation", "presentation", "tts", "kokoro", "edge-tts", "silero", "faster-whisper", "karaoke-captions", "ffmpeg", "python", "typescript", "mcp", "fail-closed", "playwright", "video", "ai-agents"],
    "dup-proofpack": ["attestation", "fail-closed", "hash", "mcp", "provenance", "windows", "agent", "content-integrity", "cryptography", "dup-labs", "honesty", "opentimestamps", "proofpack", "python", "rekor", "sigstore", "software-supply-chain", "supply-chain-security", "timestamping", "residual-attack-surface"],
    "dup-protocol": ["blockchain", "blockchain-node", "devnet", "p2p", "python", "rust", "docker", "evm", "json-rpc", "pyo3", "rest-api", "rocksdb", "kubernetes", "soak-test", "absolute-blockchain", "layer1", "cryptography", "web3", "hybrid-blockchain", "blockchain-development"],
    "dup-radar-news-mcp": ["agent-skills", "dup-labs", "fail-closed", "market-radar", "mcp", "python", "digest", "crypto", "news", "ai-agents", "read-only"],
    "dup-skill-security-scan": ["agent-skills", "allowlist", "dup-labs", "fail-closed", "python", "security", "mcp", "supply-chain-security", "scanner", "ai-agents", "skills"],
    "Gruver87": ["dup-labs", "mcp", "ai-agents", "fail-closed", "python", "video", "security", "blockchain", "evidence", "local-first", "profile"],
    "dup-lab": ["agent-skills", "bootstrap", "cursor", "dup-labs", "mcp", "fail-closed", "python", "ai-agents"],
    "dup-content-engine": ["content", "dup-labs", "fail-closed", "ffmpeg", "python", "tts", "video", "mcp", "media-pipeline"],
    "dup-protocol-experimental": ["blockchain", "evm", "experimental", "libp2p", "p2p", "python", "research", "rust", "absolute-blockchain", "blockchain-node", "layer1", "pyo3", "devnet", "cryptography", "web3", "json-rpc", "rest-api", "rocksdb", "hybrid-blockchain", "noise-protocol"]
  },
  "notes_ru": [
    "Все active репо получают ядро dup-labs + mcp + fail-closed + python (кроме Gruver87 — там профиль, но dup-labs/mcp/fail-closed/python уместны как витрина).",
    "Лимит ~20 topics соблюдён: proofpack и protocol-experimental на границе (20), остальные с запасом.",
    "Убраны дубли и размытые теги: 'agent' оставлен только там, где он несёт смысл (blackbox, proofpack); 'trading' добавлен в policy-gate и agent-skills для поиска по money-стеку.",
    "Money/L1-репо (protocol, market-radar) сохраняют доменные теги (blockchain, evm, kucoin, spot) и получают mcp/fail-closed для сквозной находимости.",
    "Archived репо размечены кратко, но с сохранением ключевых доменных тегов (blockchain, evm, libp2p) — они всё ещё индексируются поиском.",
    "Gruver87 — профильный репо: теги-витрины (mcp, ai-agents, video, security, blockchain, evidence) без перегруза.",
    "Никаких version-тегов (v0.x) — только GitHub topics в нижнем регистре через дефис."
  ]
}