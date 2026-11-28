<div align="center">

# 🌑 SHIKAMARU

### *Mínimo esforço, máximo resultado.*
**Gastar tokens, turnos e contexto à toa é trabalhoso demais.**

[![Version](https://img.shields.io/badge/version-5.1--UNIVERSAL-111827?style=for-the-badge)](SKILL.md)
[![Prompt Size](https://img.shields.io/badge/SKILL.md-~450_tokens-10b981?style=for-the-badge)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-6366f1?style=for-the-badge)](LICENSE)
[![Compatibility](https://img.shields.io/badge/LLM-Agnóstico-f59e0b?style=for-the-badge)](#instalação-em-30-segundos)

</div>

---

> *"Que saco... pra que ler 800 linhas e fazer 10 chamadas se dá pra resolver em 1 turno cirúrgico?"*  
> **Shikamaru** é um framework aberto de **Governança de Agentes IA & Engenharia de Contexto**. Ele corta texto inútil, protege o KV-cache, elimina *context rot* e força qualquer LLM a trabalhar com precisão fria — gastando o mínimo possível de tokens.

---

## ⚡ Por que o Shikamaru existe?

Agentes de código comuns queimam tokens com três vícios caros:
1. **Exploração cega:** `find .`, leitura de arquivos inteiros e buscas sem filtro.
2. **Loops e prolixidade:** explicações sociais ("Certamente!"), chamadas sequenciais $\mathcal{O}(N^2)$ e reescrita de arquivos inteiros.
3. **Context Rot:** acúmulo de logs gigantes que degrada a atenção do modelo e invalida o **KV-cache**.

O **Shikamaru** resolve isso aplicando **6 pilares** e **12 mecanismos** ancorados em pesquisas reais de engenharia de contexto (Anthropic, Manus, JetBrains Research, Aider e *Chain of Draft*).

---

## 🧠 Fluxo Operacional

```mermaid
flowchart LR
    A["1. Map-First + AST-First<br/>(Índice e Assinaturas)"] --> B["2. Batch Paralelo<br/>(1 Turno, Zero Espera)"]
    B --> C["3. Line-Slicing<br/>(Só as Linhas Exatas)"]
    C --> D["4. Edição Cirúrgica<br/>(Diff/Patch Mínimo)"]
    D --> E["5. Zero-Slop + [STATE]<br/>(≤ 15 Linhas)"]
    E -. "Janela > 60%?" .-> F["Observation Masking<br/>& Reinício Limpo"]
```

---

## 🛠️ Instalação em 30 Segundos

Escolha uma das formas abaixo:

### Opção 1: Plug-and-Play (Qualquer Projeto)
Copie o conteúdo do arquivo [`SKILL.md`](SKILL.md) (~450 tokens) e cole na raiz do seu repositório em:
- `AGENTS.md` (Universal / Codex / Antigravity)
- `.cursorrules` (Cursor)
- `CLAUDE.md` (Claude Code)
- `.github/copilot-instructions.md` (GitHub Copilot)

### Opção 2: Com Templates de Apoio
Copie também os templates prontos da pasta [`templates/`](templates/) para a raiz do seu projeto:
- [`templates/MAPA_DO_PROJETO.md`](templates/MAPA_DO_PROJETO.md) — Âncora contra alucinação de caminhos.
- [`templates/HANDOFF.md`](templates/HANDOFF.md) — Semáforo para múltiplos agentes/terminais sem sobrescrita.

---

## ⚙️ Os 12 Mecanismos

| # | Mecanismo | Regra Direta | Ganho / Efeito |
| :-: | :--- | :--- | :--- |
| **1** | **Line-Slicing** | Proibido ler arquivo inteiro; leia apenas as linhas necessárias. | **-75% a -92%** input por leitura |
| **2** | **Edição Cirúrgica** | Proibido reescrever tudo; aplique diff/patch com ancoragem mínima. | **-90% a -97%** output por edição |
| **3** | **Zero-Slop** | Zero saudações e conclusões; comece no 1º caractere útil. | **-20% a -35%** output de resposta |
| **4** | **Checkpoint `[STATE]`** | Estado em texto plano (≤ 15 linhas), nunca JSON prolixo. | **-65%** por retomada |
| **5** | **Contenção de Logs** | Filtros específicos (`--filter`, `head -n 20`, `log -n 5`). | **Previne exaustão** de janela |
| **6** | **Anti-Releitura** | Nunca releia arquivo já presente na sessão ativa. | **Zero queima** redundante |
| **7** | **Fora de Escopo** | Anote melhorias vizinhas em 1 linha sem editar o arquivo. | **Diff e prompt limpos** |
| **8** | **KV-Cache First** *(Harness)* | Prefixo estático imutável; histórico *append-only* no fim. | **50%–90%** desconto + menos TTFT |
| **9** | **Batching Paralelo** | Agrupe leituras/buscas independentes no mesmo turno. | **Quebra o custo $\mathcal{O}(N^2)$** |
| **10** | **Observation Masking** *(Harness)* | Mascare outputs antigos; agente emite `[STATE]` aos 60–70%. | **~50%** menos custo (JetBrains) |
| **11** | **Isolamento por Subagente** | Varreduras pesadas em janela isolada (se disponível na tool). | **Evita *Cold-Cache*** |
| **12** | **Progressive Disclosure** | `AGENTS.md` enxuto como índice; scripts filtram dados fora do chat. | **Até -85%** em defs de tools |

---

## 📊 Base Técnica & Benchmarks

| Técnica | Referência | Impacto Medido |
| :--- | :--- | :--- |
| **KV-Cache (Prefixo Estático)** | Manus Context Engineering / Anthropic / OpenAI / Gemini | **50%–90%** menor custo de input e até **80%** menos TTFT |
| **Observation Masking** | JetBrains Research (*"The Complexity Trap"*, SWE-bench Verified) | **~50%** menos tokens mantendo/superando taxa de acerto |
| **AST / Repomap** | Aider RepoMap (Tree-sitter + PageRank) / AST MCPs | **70%–90%** menos tokens de exploração |
| **Tool Search & Scripts** | Anthropic (*Advanced Tool Use*) | **~85%** menos tokens em tools e **~37%** em fluxos multi-etapa |
| **Chain of Draft (CoD)** | Paper *Chain of Draft* (2025) | **80%+** menos tokens de raciocínio vs. CoT padrão |

---

## 📂 Estrutura do Repositório

```text
shikamaru/
├── README.md                      # Visão geral e guia rápido
├── SKILL.md                       # Protocolo cirúrgico ativo (~450 tokens)
├── LICENSE                        # Licença MIT
├── references/
│   └── GUIA_COMPLETO.md           # Pilares, benchmarks e notas de harness (sob demanda)
└── templates/
    ├── MAPA_DO_PROJETO.md         # Modelo de mapa arquitetural (Map-First)
    └── HANDOFF.md                 # Modelo de semáforo multi-agente
```

---

## Licença

[MIT](LICENSE) — Use, adapte e distribua livremente.
