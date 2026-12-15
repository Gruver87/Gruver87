# ship_order_2026-12-15_deepseek.md

Runner: deepseek-chat @ https://api.deepseek.com/v1

{
  "order": [
    "dup-blackbox",
    "dup-proofpack",
    "dup-chronoforge",
    "dup-faultline",
    "dup-policy-gate",
    "dup-skill-security-scan",
    "dup-agent-roomba",
    "dup-agent-skills",
    "dup-lab",
    "dup-radar-news-mcp",
    "dup-presenter",
    "dup-market-radar",
    "dup-protocol",
    "Gruver87"
  ],
  "per_repo": {
    "dup-blackbox": {
      "local_gates": [
        "git status --porcelain: убедиться, что dirty только .cursor (не коммитить)",
        "git diff --stat origin/main..HEAD: проверить 2 ahead коммита",
        "pytest -q (или эквивалент из pyproject)",
        "ruff check .",
        "проверить, что версия 0.2.78 в pyproject совпадает с ожидаемым тегом v0.2.78"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.2.78 or skip-if-on-pypi",
      "watch_ci": [
        "publish.yml"
      ],
      "red_flags": [
        ".cursor в dirty — не коммитить",
        "не тегировать до CI green",
        "если 0.2.78 уже на PyPI — skip retag"
      ]
    },
    "dup-proofpack": {
      "local_gates": [
        "git status --porcelain: dirty только .cursor",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check .",
        "сверка версии 0.9.9 с pyproject"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.9.9 or skip-if-on-pypi",
      "watch_ci": [
        "release.yml"
      ],
      "red_flags": [
        ".cursor не коммитить",
        "не тегировать до CI green",
        "если 0.9.9 уже на PyPI — skip retag"
      ]
    },
    "dup-chronoforge": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check .",
        "сверка версии 0.1.17 с pyproject"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.1.17 or skip-if-on-pypi",
      "watch_ci": [
        "publish.yml"
      ],
      "red_flags": [
        "не тегировать до CI green",
        "если 0.1.17 уже на PyPI — skip retag"
      ]
    },
    "dup-faultline": {
      "local_gates": [
        "git status --porcelain: dirty только .cursor",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check .",
        "сверка версии 0.2.34 с pyproject"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.2.34 or skip-if-on-pypi",
      "watch_ci": [
        "publish-pypi.yml"
      ],
      "red_flags": [
        ".cursor не коммитить",
        "не тегировать до CI green",
        "если 0.2.34 уже на PyPI — skip retag"
      ]
    },
    "dup-policy-gate": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check ."
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "pypi=false — не тегировать и не публиковать",
        "не смешивать с Radar"
      ]
    },
    "dup-skill-security-scan": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 3 ahead",
        "pytest -q",
        "ruff check ."
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "pypi=false — не тегировать",
        "3 ahead — проверить каждый коммит перед push"
      ]
    },
    "dup-agent-roomba": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check .",
        "сверка версии 0.5.15 с pyproject"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.5.15 or skip-if-on-pypi",
      "watch_ci": [
        "release.yml"
      ],
      "red_flags": [
        "не тегировать до CI green",
        "если 0.5.15 уже на PyPI — skip retag"
      ]
    },
    "dup-agent-skills": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 5 ahead",
        "проверить docs/skills на консистентность",
        "markdown lint / ссылки (если есть)"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "pypi=false — не тегировать",
        "5 ahead — ревью каждого коммита"
      ]
    },
    "dup-lab": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "проверить bootstrap-скрипты на идемпотентность"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "pypi=false — не тегировать",
        "bootstrap — не запускать деструктивные шаги"
      ]
    },
    "dup-radar-news-mcp": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check ."
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "pypi=false — не тегировать",
        "не смешивать BlackBox/ProofPack/PolicyGate в Radar"
      ]
    },
    "dup-presenter": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "tsc --noEmit",
        "eslint .",
        "ruff check .",
        "unittest / pytest -q",
        "сверка версии 0.1.50 с pyproject"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "v0.1.50 or skip-if-on-pypi",
      "watch_ci": [
        "publish-pypi.yml"
      ],
      "red_flags": [
        "обязательны tsc+eslint+ruff F+unittest до push",
        "не тегировать до CI green",
        "если 0.1.50 уже на PyPI — skip retag"
      ]
    },
    "dup-market-radar": {
      "local_gates": [
        "git status --porcelain: dirty только TEMP/ (не коммитить)",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "pytest -q",
        "ruff check ."
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "TEMP/ не коммитить",
        "pypi=false — не тегировать",
        "не смешивать BlackBox/ProofPack/PolicyGate в Radar"
      ]
    },
    "dup-protocol": {
      "local_gates": [
        "git status --porcelain: чисто",
        "git diff --stat origin/main..HEAD: 2 ahead",
        "проверить, что изменения только docs/CI",
        "убедиться, что нет намеренного bump версии"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "archive protocol — осторожно: push docs/CI only",
        "не выпускать новый wheel без намеренного bump",
        "нет soak/PASS — не заявлять PASS",
        "pypi_on_release=true — не триггерить release без явного решения"
      ]
    },
    "Gruver87": {
      "local_gates": [
        "git status --porcelain: untracked topics deliberation md",
        "git diff --stat origin/main..HEAD: 3 ahead",
        "сначала commit deliberation md, затем push",
        "проверить, что deliberation md не содержит секретов"
      ],
      "push": true,
      "tag_pypi": false,
      "tag_if": "skip-if-on-pypi",
      "watch_ci": [],
      "red_flags": [
        "сначала commit deliberation, потом push",
        "не тегировать",
        "проверить содержимое deliberation на секреты"
      ]
    }
  },
  "global_checklist": [
    "fail-closed: при любом сомнении — остановиться и не пушить/не тегировать",
    "CI green ≠ soak: не заявлять PASS/soak без реальных данных",
    "не коммитить .cursor/ и TEMP/",
    "Gruver87: сначала commit deliberation md, затем push",
    "PyPI только через tag workflow (publish.yml / release.yml / publish-pypi.yml)",
    "тег vX.Y.Z должен совпадать с версией в pyproject",
    "если версия уже на PyPI — skip retag",
    "не смешивать BlackBox/ProofPack/PolicyGate в Radar",
    "presenter: tsc+eslint+ruff F+unittest до push",
    "protocol archive: push docs/CI only, без нового wheel release без намеренного bump",
    "synced_skip_push: dup-content-engine, dup-protocol-experimental, dup-evidence-graph, dup-market-ping, dup-skill-trust-plane, dup-skills-eval — не пушить",
    "skip_forever: ComfyUI, DUP_Video, absolute-trading-bot-final — не трогать",
    "после push каждого репо — дождаться CI green перед следующим шагом тегирования",
    "логировать результат каждого репо (push ok / CI status / tag skipped)"
  ],
  "notes_ru": [
    "Порядок: сначала репо с PyPI tag workflow (blackbox, proofpack, chronoforge, faultline, agent-roomba, presenter), затем остальные, Gruver87 последним из-за commit deliberation.",
    "Тегирование и PyPI — отдельный шаг после push и CI green; не совмещать с push.",
    "Для репо с pypi=false тегирование запрещено.",
    "dup-protocol — архив: только docs/CI, без нового wheel release; pypi_on_release=true не триггерить.",
    "dup-market-radar: TEMP/ в dirty — не коммитить, push только отслеживаемых изменений.",
    "dup-blackbox/proofpack/faultline: .cursor в dirty — не коммитить.",
    "Gruver87: untracked deliberation md — сначала commit, потом push.",
    "CI green ≠ soak: не писать PASS/soak в отчётах без реальных прогонов.",
    "synced_skip_push и skip_forever — не трогать в этой серии."
  ]
}
