# Ecosystem pass — deepseek

Runner: deepseek-chat @ https://api.deepseek.com

# Аудит экосистемы DUP Labs после README-рефакторинга (Dec 2026)

## 1) Вердикт по tier split

**В целом корректно, но с двумя дырами.**

- **Main products** (Roomba, Presenter, ChronoForge, BlackBox, ProofPack, Faultline, Policy Gate, Skill Security Scan) — разделение по продукту, а не по «надёжности», это правильно. Tool-продукты в normal engineering mode — политика соблюдена в README, кроме трёх репо (см. п.2).
- **Reliability tier** — фактически пустой как отдельная категория. ProofPack/Faultline/BlackBox одновременно и «продукты», и «reliability». Это нормально, но не называйте это отдельным tier'ом в доке — иначе снова поедет в soak-риторику.
- **R&D archive** — `dup-protocol` с плашкой + `docs/ARCHIVE.md` — правильно. GitHub-архив семи репо сегодня — правильно, кроме одного кейса: `dup-protocol-experimental` заархивирован с **непушенным** ARCHIVE-коммитом. Это не «архив», это «потерянный коммит в архивированном репо». Надо разархивировать, запушить, заархивировать обратно — либо явно зафиксировать, что коммит потерян (хуже).
- **Дыра 1:** `dup-lab` заархивирован, но всё ещё линкуется из Gruver87 README как bootstrap. Битый bootstrap-путь в профиле — это первое, что видит новый человек.
- **Дыра 2:** три репо (`dup-agent-skills`, `dup-market-radar`, `dup-radar-news-mcp`) всё ещё в ops-языке (ready=false/soak/48h). Это не «money rails», это tool-продукты — политика нарушена.

Итог: split правильный по форме, но **не доведён до конца по трём репо и одному битому линку**.

---

## 2) Что менять в первую очередь (tool-продукты, max 8)

1. **`dup-agent-skills`** — вычистить `ready=false`, `soak`, `48h` из README. Заменить на нормальный product hero: что делает, как поставить, selftest. Это самый явный остаток ops-режима.
2. **`dup-market-radar`** — то же: убрать soak/48h, дать product README. Если фича реально не готова — честно `experimental`, но без soak-театра.
3. **`dup-radar-news-mcp`** — то же самое. Три репо одним паттерном — сделайте один шаблон README и прогоните.
4. **Gruver87 profile README** — убрать линк на `dup-lab` (архивирован) или заменить на актуальный bootstrap-путь. Проверить все остальные линки на архивированные репо (там их может быть больше одного).
5. **`dup-protocol-experimental`** — разархивировать → запушить ARCHIVE README коммит → заархивировать. Иначе коммит мёртвый, а репо выглядит «архив без объяснения».
6. **`dup-blackbox` 0.2.78** — запушить (ahead 1), затем PyPI. MCP core=7/full=49 — убедиться, что README отражает именно это, а не старые числа.
7. **`dup-proofpack` 0.9.9** — запушить (ahead 1), затем PyPI. 11 MCP tools — сверить с README one-screen.
8. **`dup-faultline` 0.2.34** — запушить (ahead 1), затем PyPI. Fault-injection README — ок, но PyPI 0.2.31 отстаёт на 3 патча, это уже не «lag», это «люди ставят старое».

Плюс отдельно (не в восьмёрку, но рядом): **Presenter stash `wip-before-product-readme-refactor`** — разобрать или удалить. Висящий stash через месяц — это потерянный контекст.

---

## 3) Что мержить / сворачивать

**Консервативно: ничего не мержить прямо сейчас.**

- **BlackBox + ProofPack** — не мержить. Разные продукты (MCP-ядро vs evidence-пакет), разные аудитории, разные версии. Общий код — максимум вынести в shared-пакет, но это отдельная задача, не «сегодня».
- **PolicyGate → Radar** — не мержить. PolicyGate — generic intent filter, Radar — market-специфика. Смешение убьёт переиспользуемость PolicyGate и раздует Radar.
- **Skill Security Scan** — оставить отдельно. Cursor skills gate — узкая ниша, но именно узость и есть ценность.
- **Faultline** — оставить отдельно. Fault-injection — это инструмент, а не фича другого продукта.

**Единственное, что стоит рассмотреть к сворачиванию:** три ops-репо (`dup-agent-skills`, `dup-market-radar`, `dup-radar-news-mcp`) — если после чистки README выяснится, что два из них делают одно и то же, тогда мержить. Но **сначала** чистка README, **потом** решение. Не наоборот.

---

## 4) Что не трогать

- **`dup-protocol`** — money rails. Fail-closed, soak/evidence дисциплина, ARCHIVE-плашка, `docs/ARCHIVE.md`. Не трогать, не «упрощать README», не убирать soak-язык. Это единственное место, где soak-риторика уместна.
- **`dup-protocol-experimental`** — после разблокировки коммита оставить заархивированным. Не воскрешать.
- **Остальные шесть заархивированных репо** (`absolute-trading-bot-final`, `dup-market-ping`, `dup-content-engine`, `dup-evidence-graph`, `dup-skills-eval`, `dup-skill-trust-plane`) — не трогать. Архив есть архив.
- **`dup-agent-roomba` 0.5.14, `dup-chronoforge` 0.1.17, `dup-presenter` 0.1.50** — уже на origin, product-shaped. Не трогать, кроме разбора stash у Presenter.
- **MCP-контракты** BlackBox (core=7/full=49) и ProofPack (11 tools) — не менять в рамках этого прохода. Сначала push + PyPI, потом любые изменения контракта.

---

## 5) Порядок push / PyPI

Правило: **сначала push в origin, потом PyPI.** PyPI-релиз без origin-коммита — это релиз, который нельзя воспроизвести.

Порядок:

1. **`dup-protocol-experimental`** — unarchive → push ARCHIVE README → archive. Первым, потому что это единственный кейс, где коммит может быть потерян навсегда.
2. **Gruver87 profile** — push (ahead 1) после фикса линка на `dup-lab`. Профиль — лицо, чинить раньше продуктов.
3. **`dup-blackbox`** — push 0.2.78 → PyPI 0.2.78. MCP core=7/full=49 сверить с README перед тегом.
4. **`dup-proofpack`** — push 0.9.9 → PyPI 0.9.9. 11 tools сверить.
5. **`dup-faultline`** — push 0.2.34 → PyPI 0.2.34. Отставание 0.2.31→0.2.34 закрыть.
6. **`dup-policy-gate`** — push 0.1.3 (ahead 1). PyPI-статус не указан — если пакет публикуется, добавить в релиз-план.
7. **`dup-skill-security-scan`** — push 0.1.1 (ahead 2). Два коммита — проверить, что оба относятся к README-рефакторингу, а не смешаны с кодом.
8. **`dup-protocol`** — push (ahead 1) ARCHIVE-плашка + `docs/ARCHIVE.md`. Money rails: перед push убедиться, что soak/evidence дисциплина не задета. Никаких «PASS» без прогона — если прогона не было, так и написать в коммите.

**Никаких выдуманных PASS/soak.** Если для BlackBox/ProofPack/Faultline selftest не гонялся — в release notes честно: «README refactor, selftest не перезапускался» или перезапустить. Лучше перезапустить.

---

## 6) Риски over-merge

**BlackBox + ProofPack:**
- Разные MCP-контракты (7/49 vs 11 tools) — мерж сломает оба контракта и всех потребителей.
- BlackBox — runtime-ядро, ProofPack — evidence-артефакт. Смешение размоет границу «что есть доказательство» — а это ровно та граница, которую money rails держат.
- Версии разъезжаются (0.2.78 vs 0.9.9) — общий релиз-цикл затормозит оба.
- Риск: получите один продукт, который никто не понимает, и потеряете оба как отдельные точки входа.

**PolicyGate → Radar:**
- PolicyGate — generic intent filter, переиспользуемый. Внутри Radar он станет market-специфичным и потеряет смысл для других продуктов.
- Radar уже в ops-языке (soak/48h) — влить туда PolicyGate значит утопить чистый компонент в грязный README.
- Риск: PolicyGate перестанет быть отдельным gate'ом для Skill Security Scan и других — сломается композиция.
- Риск безопасности: generic filter, спрятанный внутрь одного продукта, хуже аудируется. Для tool-продуктов это не money rails, но аудируемость всё равно нужна.

**Общий риск over-merge:** вы получите меньше репо, но больше связанности. При текущем состоянии (7 архивов за день, 6 ahead-коммитов, 3 ops-репо) связанность — последнее, что нужно. Сначала стабилизировать, потом думать о сворачивании.