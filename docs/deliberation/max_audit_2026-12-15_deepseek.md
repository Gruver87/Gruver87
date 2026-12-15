# Max audit — deepseek

Runner: deepseek-chat @ https://api.deepseek.com/v1/chat/completions

# Аудит DUP Labs — Dec 2026

## 1) Вердикт по ACTIVE репо

| Репо | Вердикт | Что чинить |
|---|---|---|
| dup-agent-roomba | **GAP** | CHANGELOG без секции 0.5.15 (код 0.5.15 есть); ahead=1 не запушен; PyPI 0.5.14 vs local 0.5.15. |
| dup-agent-skills | **RISK** | `dup-agent-skills-mcp` exit=2 (collection error без `pip install -e packages/radar_mcp`); ahead=4; версии нет. |
| dup-blackbox | **GAP** | ahead=2 не запушен; PyPI 0.2.77 vs local 0.2.78. Тесты/selftest зелёные. |
| dup-chronoforge | **GAP** | ahead=1; PyPI 0.1.16 vs local 0.1.17; selftest OK, но `"ready": false` в выводе — проверить, что это ожидаемо. |
| dup-faultline | **GAP** | ahead=2; PyPI 0.2.27 vs local 0.2.34 (отставание 3 патча — самое большое). |
| dup-market-radar | **OK** | 485 passed, ahead=2 — запушить. Live path: fail-closed уместен, не трогать. |
| dup-policy-gate | **OK** | 13 passed, ahead=2 — запушить. |
| dup-presenter | **RISK** | unittest exit=1 (errors=1, skipped=11) — Playwright browser missing локально; CI ubuntu ставит `--with-deps`. Плюс висящий stash `wip-before-product-readme-refactor`. |
| dup-proofpack | **GAP** | ahead=2; PyPI 0.9.8 vs local 0.9.9. |
| dup-protocol | **RISK** | `paranoia: Not PASS` (ожидаемо для L1, но это блокер для «залей»); версии нет; ahead=2. |
| dup-radar-news-mcp | **OK** | 7 passed, ahead=2 — запушить. |
| dup-skill-security-scan | **OK** | 8 passed, ahead=3 — запушить. |
| Gruver87 | **OK** | profile переписан, deliberation packs есть; ahead=2 — запушить. |

## 2) Топ-10 пропусков (repo + действие), по приоритету

1. **dup-protocol** — `paranoia: Not PASS`. До выяснения статуса L1 не тегировать и не релизить; зафиксировать в README явный статус (fail-closed) и критерий снятия.
2. **dup-agent-skills** — `dup-agent-skills-mcp` exit=2 при локальном прогоне. Добавить в README/CI-док явный шаг `pip install -e packages/radar_mcp` (или в dev-зависимости), чтобы локальный прогон не падал collection error. Затем запушить ahead=4.
3. **dup-presenter** — разобрать stash `wip-before-product-readme-refactor` (apply/drop), зафиксировать в README, что unittest требует Playwright browsers (`playwright install --with-deps`), чтобы exit=1 локально не читался как регрессия.
4. **dup-faultline** — синхронизировать PyPI: 0.2.27 → 0.2.34 (3 патча), запушить ahead=2, тег.
5. **dup-agent-roomba** — добавить секцию `0.5.15` в CHANGELOG (код уже 0.5.15), запушить ahead=1, релиз 0.5.15 на PyPI.
6. **dup-blackbox** — запушить ahead=2, релиз 0.2.78 (PyPI 0.2.77).
7. **dup-proofpack** — запушить ahead=2, релиз 0.9.9 (PyPI 0.9.8).
8. **dup-chronoforge** — запушить ahead=1, релиз 0.1.17; проверить, что `"ready": false` в выводе — ожидаемое состояние, а не деградация.
9. **dup-market-radar / dup-policy-gate / dup-radar-news-mcp / dup-skill-security-scan / Gruver87** — запушить ahead (2/2/2/3/2), тесты зелёные.
10. **dup-agent-skills** — проставить версию (поле `ver` пустое) и синхронизировать с `validate_skills PASS n=13 pin=0.1.12`.

## 3) Что НЕ трогать

- **Архивы GitHub (skip):** `absolute-trading-bot-final`, `dup-protocol-experimental`, `dup-market-ping`, `dup-content-engine`, `dup-evidence-graph`, `dup-skills-eval`, `dup-skill-trust-plane`, `dup-lab`.
- **dup-protocol fail-closed логика** — L1, paranoia Not PASS ожидаем; не «упрощать» до зелёного ради галочки.
- **dup-market-radar live path** — fail-closed уместен, 485 passed; не менять поведение при сбоях.
- **CI-матрицы** — macos/ubuntu/windows уже настроены; не урезать ради скорости.
- **XP-фиксы** — Roomba Trash POSIX, protocol compat-smoke Win/macOS, radar `verify_quick.sh`/`go_ready.sh` — не откатывать.
- **Gruver87 profile** — переписан, deliberation packs на месте; не переписывать заново.

## 4) Документация: где README/CHANGELOG расходятся с кодом

- **dup-agent-roomba**: CHANGELOG не содержит секцию `0.5.15`, при этом код уже 0.5.15 (подтверждено: `CHANGELOG has 0.5.15: False`). Явный gap docs.
- **dup-protocol**: README (206 строк) содержит `Not PASS` — это соответствует реальному состоянию L1, но нужно явно описать, что это осознанный fail-closed статус, а не «забыли обновить».
- **dup-agent-skills**: README 38 строк, версии нет; не описана зависимость `packages/radar_mcp` (иначе локальный MCP-прогон падает collection error).
- **dup-presenter**: README 78 строк; не описано требование Playwright browsers для unittest (локальный exit=1).
- **PyPI vs local (все):** blackbox 0.2.77/0.2.78, proofpack 0.9.8/0.9.9, faultline 0.2.27/0.2.34, roomba 0.5.14/0.5.15, chronoforge 0.1.16/0.1.17, presenter 0.1.46/0.1.50 — README/CHANGELOG не отражают, что релиз ещё не выложен.
- **dup-chronoforge**: README 106 строк; вывод `"ready": false` не задокументирован как ожидаемое состояние.

## 5) Готовность к «залей» (push/tag/PyPI) — порядок

1. **Сначала push (без тегов):** все ahead-коммиты — roomba(1), agent-skills(4), blackbox(2), chronoforge(1), faultline(2), market-radar(2), policy-gate(2), presenter(1), proofpack(2), radar-news-mcp(2), skill-security-scan(3), Gruver87(2). Это снимет расхождение local vs origin.
2. **Доки до тега:** CHANGELOG roomba 0.5.15; README agent-skills (radar_mcp install); README presenter (Playwright); README chronoforge (`ready:false`).
3. **Разобрать presenter stash** (`wip-before-product-readme-refactor`) — apply или drop, чтобы не висел.
4. **Теги и PyPI — по возрастанию риска:**
   - Tool-продукты с зелёными тестами: policy-gate, radar-news-mcp, skill-security-scan, market-radar, Gruver87 (без PyPI-релиза, если не публикуются).
   - PyPI-пакеты: blackbox 0.2.78, proofpack 0.9.9, chronoforge 0.1.17, roomba 0.5.15, faultline 0.2.34, presenter 0.1.50.
5. **dup-protocol — НЕ тегировать** до снятия `Not PASS` (L1 fail-closed). Только push.
6. **dup-agent-skills** — после фикса install-шага и проставления версии.

## 6) Риски ложных «всё зелёное»

- **Локальный прогон ≠ CI:** `dup-agent-skills-mcp` exit=2 локально, но 11 passed после `pip install -e packages/radar_mcp`; CI уже делает install. «Зелёное» в CI маскирует, что локальный dev-путь сломан.
- **Presenter exit=1** — не регрессия XP, а отсутствие Playwright browsers локально. Если смотреть только на exit-код, можно ложно запаниковать; если смотреть только на CI — пропустить, что локальный unittest не воспроизводим без `--with-deps`.
- **PyPI отстаёт от local:** «тесты зелёные» на local-коде, но пользователи ставят старые версии (faultline отстаёт на 3 патча). Зелёный CI не означает, что релиз доставлен.
- **ahead-коммиты не запушены:** зелёные локальные гейты на коде, которого нет в origin — CI на origin мог не видеть эти изменения.
- **dup-protocol `Not PASS`:** для L1 это ожидаемо, но если кто-то прочитает «тесты прошли» без контекста paranoia — получит ложное «всё ок».
- **chronoforge `"ready": false`** при exit=0 — зелёный exit не означает готовность; нужно явно проверять поле.
- **Roomba CHANGELOG без 0.5.15** — код новее документации; «зелёные тесты» не ловят docs-gap.
- **Presentер stash** — незакоммиченная работа может содержать изменения, не покрытые тестами; «чистое дерево» (dirty=0) не означает отсутствие скрытого WIP.