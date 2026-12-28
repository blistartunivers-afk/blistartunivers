# Ejes fríos — agentes IA de código (27/12/2026)

**Fuente:** artificialanalysis.ai/es/agents/coding-agents — datos públicos de terceros, extraídos y verificados el 27/12/2026.
**Método:** `indexScore` = media ponderada de `mean.reward` en 3 evals con peso 1/3 cada uno (`frontiercode-v2.0`, `swe-atlas-qna`, `terminal-bench-v4`). Verificado: `indexScore == media de los 3 evals` en los 9 agentes (diferencia < 1e-9).

> Este documento **re-publica datos de terceros**. No es una medición del arnés BLIST/Nexus y no modifica el ranking original.

## Calidad (reward medio por eval)

| # | Agente | Modelo | indexScore | FrontierCode 2.0 | SWE-Atlas QnA | Terminal-Bench v4 |
|---|--------|--------|-----------:|-----------------:|--------------:|-------------------:|
| 1 | Claude Code | Claude Opus 5.6 (Max) | 0.5980 | 0.5318 | 0.5753 | 0.6869 |
| 2 | Antigravity CLI | Gemini 4 Neon (Xhigh) | 0.5881 | 0.4303 | 0.6774 | 0.6566 |
| 3 | Codex | GPT-6.3 Astra (Max) | 0.5529 | 0.4459 | 0.5511 | 0.6616 |
| 4 | Muse Code | Muse Wonder Full (Max) | 0.5448 | 0.3502 | 0.6882 | 0.5960 |
| 5 | GitHub Copilot CLI | MAI Code 2.1 (Max) | 0.5350 | 0.3922 | 0.6774 | 0.5354 |
| 6 | DeepSeek Harness | DeepSeek V4.1 Flash 1214 (Max) | 0.4899 | 0.2949 | 0.6344 | 0.5404 |
| 7 | Kimi Code CLI | Kimi K3.1 Pro (Max) | 0.4864 | 0.2202 | 0.5672 | 0.6717 |
| 8 | Mistral Vibe | Mistral 5 Flash (Max) | 0.4746 | 0.2643 | 0.6290 | 0.5303 |
| 9 | Grok Build | Grok 4.7 (Xhigh) | 0.4164 | 0.2969 | 0.6290 | 0.3232 |

## Coste y fricción

| Agente | coste medio | tiempo (s) | pasos | tokens totales |
|--------|------------:|-----------:|------:|---------------:|
| DeepSeek Harness | $0.43 | 1163 | 78.7 | 15.7 M |
| GitHub Copilot CLI | $0.52 | 2233 | 208.1 | 10.4 M |
| Mistral Vibe | $0.63 | 1473 | 105.0 | 17.2 M |
| Kimi Code CLI | $2.94 | 2509 | 185.2 | 8.9 M |
| Codex | $6.20 | 1360 | 90.2 | 6.6 M |
| Antigravity CLI | $9.96 | 1829 | 177.2 | 13.9 M |
| Claude Code | $10.92 | 3913 | 69.9 | 21.9 M |
| Grok Build | $15.35 | 2198 | 174.2 | 17.1 M |
| Muse Code | no reporta | 2023 | 202.4 | 15.7 M |

## Notas de validez

- `Muse Code` y `GitHub Copilot CLI` aparecen marcados `isUnavailable: true` en la fuente (registro inactivo).
- `Muse Code` no publica `costUsd`.
- Diferencia entre #1 y #2: **0.0099**. En `swe-atlas-qna`, Antigravity CLI (0.6774) supera a Claude Code (0.5753).
- Mejor coste/calidad: DeepSeek Harness ($0.43 · 0.4899). Mejor eficiencia en pasos/tokens del top 3: Codex (90.2 pasos · 6.6 M). Peor ratio: Grok Build ($15.35 · 0.4164).

## Arnés local BLIST

Scripts de agente presentes en el árbol (`~/blist`): 6 — `agents/agent_evolution.py`, `agents/agent_code_investigator.py`, `agents/agent_meta_dashboard.py`, `agents/agent_integrator.py`, `agents/moe_experts.py`, `scripts/bench_agent_repair.py`.
**Ninguno tiene puntuación en este índice**: no existe medición con estos 3 evals contra el arnés BLIST. Cualquier comparación directa está pendiente.

---
Datos crudos: `ejes_frios_coding_agents_20261227.json` (misma carpeta).
