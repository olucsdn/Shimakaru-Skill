# Shikamaru — Guia Completo, Arquitetura de Harness & Benchmarks

> **Nota de Economia (Progressive Disclosure):** Este arquivo existe para consulta humana e referência sob demanda. Não o carregue no prompt padrão de sessão — use apenas o [SKILL.md](../SKILL.md) enxuto (~450 tokens).

---

## 1. Separação de Responsabilidades: Agente (LLM) vs. Harness (Ferramenta)

Para não desperdiçar tokens com instruções que o modelo não consegue controlar, o Shikamaru v5.1 separa o que pertence ao **Prompt** do que pertence ao **Harness** (Claude Code, Cursor, Antigravity, OpenHands, ou seu orquestrador próprio):

| Camada | Responsável | O que faz |
| :--- | :--- | :--- |
| **Prompt (`SKILL.md`)** | **LLM / Agente** | Batching paralelo, Map-First + AST-First, Line-Slicing, edição via diff/patch, Zero-Slop, Chain of Draft, contenção de logs, anti-releitura, Fail-Fast e emissão de `[STATE]` aos 60–70% da janela. |
| **Harness / Infra** | **Ferramenta / Dev** | **KV-Cache First** (manter prefixo estático sem timestamps/IDs voláteis e histórico *append-only*), **Observation Masking / Tool-Result Clearing** (ocultar outputs antigos já consumidos), **Tool Search** (`defer_loading`) e **Roteamento Estático de Modelos** (evitar *cold-cache*). |

---

## 2. Os 6 Pilares de Engenharia de Contexto

1. **Autonomia Operacional Direta (Zero-Pause):** Execução contínua de comandos locais e mutações reversíveis; pausa apenas em ambiguidade crítica de negócio, ação destrutiva irreversível ou conflito com regras mestras.
2. **Map-First + AST-First:** `MAPA_DO_PROJETO.md` / Repomap → assinaturas via AST/LSP → leitura fatiada (linhas específicas).
3. **SDD & RISEN:** Especificação antes do código (*Role, Instructions, Steps, Expectation, Narrowing*).
4. **Fail-Fast & Rastreio Mínimo:** Preservar 1 linha da causa raiz evita repetição do erro; 2 falhas seguidas disparam parada imediata.
5. **Hidden CoT & Chain of Draft (CoD):** Raciocínio oculto quando nativo; notas de ≤ 5 palavras/passo como fallback.
6. **Concorrência & Isolamento:** `HANDOFF.md` para reserva de arquivos entre terminais; subagentes isolados quando suportado pela ferramenta.

---

## 3. Benchmarks de Referência (Literatura & Produção)

| Técnica | Referência | Impacto Medido |
| :--- | :--- | :--- |
| **KV-Cache (Prefixo Estático)** | Manus Context Engineering / Anthropic / OpenAI / Gemini | **50%–90%** menor custo de input e até **80%** menos TTFT |
| **Observation Masking** | JetBrains Research (*"The Complexity Trap"*, SWE-bench Verified) | **~50%** menos tokens mantendo/superando taxa de acerto |
| **AST / Repomap** | Aider RepoMap (Tree-sitter + PageRank) / AST MCPs | **70%–90%** menos tokens de exploração |
| **Tool Search & Scripts** | Anthropic (*Advanced Tool Use*) | **~85%** menos tokens em tools e **~37%** em fluxos multi-etapa |
| **Chain of Draft (CoD)** | Paper *Chain of Draft* (2025) | **80%+** menos tokens de raciocínio vs. CoT padrão |

---

## 4. Checklist de Conformidade

- [ ] **MAP-FIRST + AST-FIRST:** Mapa e/ou assinaturas consultados antes de ler código?
- [ ] **BATCHING PARALELO:** Leituras/buscas independentes agrupadas no mesmo turno?
- [ ] **LEITURA FATIADA:** Uso estrito de faixas de linhas específicas (`StartLine`/`EndLine` ou equivalente)?
- [ ] **MODIFICAÇÃO CIRÚRGICA:** Uso estrito de diff/patch (`edit_file` ou equivalente), sem reescrita integral?
- [ ] **ZERO-SLOP:** Resposta iniciada no 1º caractere técnico útil?
- [ ] **RETORNO AO MAPA:** `MAPA_DO_PROJETO.md` atualizado se novos módulos foram criados?
- [ ] **CHECKPOINT `[STATE]`:** Emitido em ≤ 15 linhas ao pausar ou atingir 60–70% da janela?
