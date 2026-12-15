# Max audit — qwen_ollama

Runner: Ollama qwen2.5:14b @ http://127.0.0.1:11434/api/generate

Note: DashScope qwen-max failed or unused; this is Ollama qwen2.5:14b.

```markdown
## Вердикт по каждому ACTIVE репо:

- **dup-agent-roomba**: OK
- **dup-agent-skills**: GAP (необходимо обновить версию и README)
- **dup-blackbox**: OK
- **dup-chronoforge**: GAP (необходимо обновить версию и README, исправить "ready": false)
- **dup-faultline**: OK
- **dup-market-radar**: OK
- **dup-policy-gate**: OK
- **dup-proofpack**: OK
- **dup-protocol**: RISK (необходимо исправить "Not PASS" в README)
- **dup-presenter**: GAP (необходимо исправить ошибку в unittest и обновить README)
- **dup-radar-news-mcp**: OK
- **dup-skill-security-scan**: OK
- **Gruver87**: GAP (необходимо обновить README)

## Топ-10 конкретных пропусков (repo + действие), приоритет:

1. **dup-proofpack**: Обновить версию на PyPI.
2. **dup-chronoforge**: Обновить версию и исправить "ready": false.
3. **dup-presenter**: Исправить ошибку в unittest и обновить README.
4. **dup-agent-skills**: Обновить версию и README.
5. **dup-blackbox**: Обновить версию на PyPI.
6. **dup-faultline**: Обновить версию на PyPI.
7. **dup-agent-roomba**: Обновить CHANGELOG.
8. **dup-protocol**: Исправить "Not PASS" в README.
9. **Gruver87**: Обновить README.
10. **dup-market-radar**: Обновить README.

## Что НЕ трогать:

- **absolute-trading-bot-final**
- **dup-protocol-experimental**
- **dup-market-ping**
- **dup-content-engine**
- **dup-evidence-graph**
- **dup-skills-eval**
- **dup-skill-trust-plane**
- **dup-lab**

## Документация: где README/CHANGELOG расходятся с кодом:

- **dup-agent-roomba**: CHANGELOG не содержит секции 0.5.15.
- **Gruver87**: README нуждается в обновлении.

## Готовность к «залей» (push/tag/PyPI) — порядок:

1. **dup-proofpack**
2. **dup-chronoforge**
3. **dup-blackbox**
4. **dup-faultline**
5. **dup-agent-roomba**
6. **dup-protocol**
7. **dup-presenter**
8. **dup-agent-skills**
9. **Gruver87**
10. **dup-market-radar**

## Риски ложных «всё зелёное»:

- **dup-protocol**: Необходимо убедиться, что "Not PASS" в README не влияет на функциональность.
- **dup-presenter**: Необходимо убедиться, что ошибка в unittest не влияет на функциональность приложения.
- **dup-chronoforge**: Необходимо убедиться, что "ready": false не влияет на работу системы.
```