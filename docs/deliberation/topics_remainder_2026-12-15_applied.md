# Topics remainder — applied

Runner: principal merge after DeepSeek + Ollama qwen2.5:14b plans
Sources: topics_remainder_2026-12-15_deepseek.md, topics_remainder_2026-12-15_qwen_ollama.md

{
  "source": "deepseek preferred + qwen notes; principal lightly normalized",
  "repos": {
    "absolute-blockchain": [
      "dup-labs",
      "blockchain",
      "layer1",
      "legacy",
      "archived",
      "python",
      "rust",
      "evm",
      "p2p"
    ],
    "absolute-futures-bot": [
      "dup-labs",
      "futures",
      "mexc",
      "trading-bot",
      "research",
      "measurement",
      "python",
      "crypto",
      "archived"
    ],
    "absolute-trading-bot-final": [
      "dup-labs",
      "spot",
      "kucoin",
      "paper-trading",
      "trading-bot",
      "research",
      "measurement",
      "python",
      "crypto",
      "archived"
    ],
    "dup-evidence-graph": [
      "dup-labs",
      "mcp",
      "evidence",
      "evidence-graph",
      "agent-skills",
      "skills",
      "python",
      "fail-closed"
    ],
    "dup-market-ping": [
      "dup-labs",
      "market-data",
      "healthcheck",
      "monitoring",
      "python",
      "crypto",
      "fail-closed"
    ],
    "dup-protocol-v2": [
      "dup-labs",
      "blockchain",
      "layer1",
      "experimental",
      "devnet",
      "python",
      "rust",
      "p2p",
      "archived"
    ],
    "dup-skill-trust-plane": [
      "dup-labs",
      "mcp",
      "trust",
      "trust-plane",
      "agent-skills",
      "security",
      "fail-closed",
      "python"
    ],
    "dup-skills-eval": [
      "dup-labs",
      "mcp",
      "agent-skills",
      "evaluation",
      "skills",
      "python",
      "fail-closed"
    ],
    "trading-terminal": [
      "dup-labs",
      "trading",
      "terminal",
      "crypto",
      "spot",
      "python",
      "ui"
    ]
  },
  "notes_ru": [
    "DeepSeek: futures без auto-trade; spot paper-trading для absolute-trading-bot-final; archived на legacy.",
    "Qwen: короче и слабее — взяты только пересечения/идеи (dup-labs, research, evaluation), не generic bot.",
    "Нормализация: l1→layer1; market-ping→market-data+healthcheck; protocol-v2 — доменные blockchain-теги вместо пустого v2."
  ]
}
