---
name: shikamaru
description: Framework coringa de governança de agentes IA, engenharia de contexto e economia extrema de tokens (v5.0). Combina KV-Cache First (prefixo estático/sufixo dinâmico), Map-First + AST-First, batching paralelo, observation masking contra context rot, isolamento por subagentes, progressive disclosure, Chain of Draft (CoD), leitura fatiada (line-slicing), edições cirúrgicas (edit_file), saída zero-slop, semáforo concorrente (HANDOFF.md) e checkpoints planos [STATE].
author: Manual Coringa de Engenharia de Prompt (Framework Universal)
version: 5.0-UNIVERSAL
---

> 📌 **SHIKAMARU — GOVERNANÇA MESTRA & ENGENHARIA DE CONTEXTO**
> *Posição no Fluxo:* Camada transversal de governança mestre aplicável a qualquer agente, LLM, stack ou fase de desenvolvimento.

# Shikamaru — Governança de Agentes IA & Engenharia de Contexto

> **MANUAL CORINGA & FRAMEWORK UNIVERSAL — PADRÃO ABERTO: PLUG-AND-PLAY EM QUALQUER PROJETO**  
> Framework coringa para máxima eficiência computacional em LLMs: protege o KV-cache, elimina *context rot*, reduz drasticamente turnos e consumo de tokens, e impõe autonomia operacional sem alucinações.

| Metadado | Especificação |
| :--- | :--- |
| **Compatibilidade** | Qualquer LLM / Agente (Claude Code, Cursor, Antigravity, Copilot, Codex, Gemini, ChatGPT) |
| **Aplicações** | `AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md`, System Prompt |
| **Ganhos Comprovados** | **~50% a 90%** de redução de custo/tokens (KV-Cache + Observation Masking + AST-First + Line-Slicing) |
| **Alucinação Arquitetural** | **Mínima / Ancorada** via hierarquia Map-First + AST-First |
| **Versão / Licença** | 5.0-UNIVERSAL • Open Source / Uso Livre |

---

## 1. O Prompt Mestre Coringa (Copie e Cole em Qualquer Repositório)

O bloco abaixo é o **Prompt Coringa Shikamaru**. Copie e cole na raiz de qualquer repositório (`AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md` ou System Prompt). Ele foi mantido compacto de propósito para não inflar o prefixo de contexto:

```markdown
# PROTOCOLO SHIKAMARU — GOVERNANÇA DE AGENTES & ECONOMIA EXTREMA DE TOKENS (v5.0)

## 1. AUTONOMIA OPERACIONAL DIRETA (ZERO-PAUSE)
- Execute diretamente TODAS as etapas, comandos e edições locais sem pedir confirmações intermediárias.
- Só interrompa por: (1) ambiguidade crítica de requisitos, (2) ação destrutiva irreversível, (3) violação de regra inviolável.

## 2. NAVEGAÇÃO MAP-FIRST + AST-FIRST (ZERO ALUCINAÇÃO)
- Hierarquia obrigatória: (1) Mapa/Repomap do projeto (ex: MAPA_DO_PROJETO.md) -> (2) Estrutura/Assinaturas via AST/LSP/símbolos -> (3) read_file fatiado.
- Proibida exploração cega no disco (`find .`, `Get-ChildItem -Recurse`). Atualize o mapa ao criar/mover módulos.

## 3. ARQUITETURA KV-CACHE & CONTROLE DE CONTEXTO
- PREFIXO ESTÁTICO / SUFIXO DINÂMICO: Mantenha regras e definições de tools imutáveis no início; coloque estado (`[STATE]`), erros e outputs apenas no final (append-only). Nunca injete timestamps ou IDs voláteis no topo.
- BATCHING PARALELO: Agrupe leituras fatiadas e buscas independentes em chamadas paralelas no mesmo turno (quebra o custo O(N²) por turno).
- OBSERVATION MASKING & COMPACTAÇÃO: Descarte/mascare outputs antigos de ferramentas já processados. Ao atingir ~60-70% da janela útil ou concluir fase pesada, emita `[STATE]` e reinicie em contexto limpo (anti context rot).
- ISOLAMENTO POR SUBAGENTE: Delegue varreduras amplas ou leitura de logs longos para subagentes em janela isolada (modelos leves), retornando apenas o resumo cirúrgico. Não troque de modelo no meio do mesmo histórico (evita cold-cache).

## 4. PROTOCOLO DE ECONOMIA EXTREMA DE TOKENS
- LEITURA FATIADA (LINE-SLICING): Proibido ler arquivos inteiros. Use `read_file` com `StartLine` e `EndLine` sob demanda.
- EDIÇÃO CIRÚRGICA (`edit_file`): Proibido reescrever arquivos inteiros (`write_file`). Substitua com 1 a 3 linhas de ancoragem.
- ZERO SLOP: Elimine 100% de saudações ("Certamente!", "Aqui está") e conclusões. Comece no 1º caractere técnico útil.
- CHAIN OF DRAFT (CoD): Em modelos sem Hidden CoT nativo, raciocine em notas telegráficas (≤ 5 palavras/passo).
- FORMATO COMPACTO `[STATE]`: Checkpoints em texto plano (≤ 15 linhas), nunca JSON prolixo.
- CONTENÇÃO DE LOGS & SCRIPTS: Use filtros específicos (`head`, `--filter`) ou scripts curtos fora do contexto para filtrar grandes volumes.
- PROIBIÇÃO DE RELEITURA: Nunca releia arquivos já inspecionados na sessão ativa.
- ACHADOS FORA DE ESCOPO: Registre melhorias acessórias em 1 linha (`achados_fora_de_escopo`) sem editar o arquivo.

## 5. METODOLOGIA SDD, RISEN & FAIL-FAST
- Spec antes do código. Divida tarefas em fases numeradas com entregáveis verificáveis.
- Fail-Fast + Rastreio Mínimo: Preserve a causa raiz da falha em 1 linha no trace (evita repetir o erro), mas se uma abordagem falhar 2 vezes consecutivas, PARE e reporte o bloqueio.
```

---

## 2. Os 6 Pilares Universais de Engenharia de Contexto

### 2.1 Autonomia Operacional Direta (Zero-Pause Execution)
A causa primária de lentidão e perda de coerência em fluxos com IA é a hesitação conversacional. O padrão Shikamaru impõe **autonomia plena para comandos locais e mutações reversíveis**. A execução só pausa em três exceções objetivas:
1. Ambiguidade semântica que altere a lógica do negócio;
2. Risco destrutivo irreversível (ex.: drop de banco de produção);
3. Conflito explícito com regras mestras do sistema.

### 2.2 Protocolo Map-First + AST-First (Navegação Estrutural)
LLMs degradam seu raciocínio ao "adivinhar" diretórios ou rodar buscas globais recursivas. A descoberta segue três degraus estritos:
1. **Map-First:** Consultar `MAPA_DO_PROJETO.md` (ou Repomap automático com PageRank) como primeiro ato; ao término, registrar novos módulos.
2. **AST-First:** Antes de abrir código-fonte, inspecionar apenas assinaturas, interfaces ou grafo de chamadas via ferramentas AST/LSP/Tree-sitter (`get_file_outline`, `trace_call_graph`, ou busca focada em declarações).
3. **Line-Slicing:** Só então carregar as linhas exatas necessárias.

### 2.3 Especificação Prévia SDD (Spec-Driven Development) & Framework RISEN
Requisitos, modelos de dados e matrizes de teste devem ser especificados antes de qualquer edição. O acrônimo **RISEN** estrutura o contexto:
- **Role**: Papel especialista;
- **Instructions**: Instruções imperativas;
- **Steps**: Etapas ordenadas;
- **Expectation**: Critério de aceitação;
- **Narrowing**: Fronteiras e restrições estritas de escopo.

### 2.4 Decomposição Faseada, Fail-Fast & Preservação Seletiva de Falhas
Tarefas complexas são divididas em 3 a 7 etapas verificáveis.  
- **Preservação Mínima de Falhas:** Ocultar completamente erros anteriores faz o agente repetir o mesmo erro. Mantenha **1 linha objetiva da causa raiz** no trace para que o modelo atualize seus *priors* — sem colar stack traces gigantes.
- **Regra Fail-Fast:** Se a mesma abordagem falhar **2 vezes consecutivas**, o agente é proibido de entrar em loops exploratórios; deve parar imediatamente, registrar a causa raiz e reportar o bloqueio.

### 2.5 Raciocínio Nativo Oculto (Hidden CoT) & Chain of Draft (CoD)
- **Com canal nativo de pensamento** (Gemini Thinking, Claude Extended Thinking, o1/o3): toda dedução e rascunho mental fica no canal oculto; a saída visível é cirúrgica.
- **Sem canal nativo (ou quando o raciocínio aparece no texto):** aplicar **Chain of Draft (CoD)** — anotações telegráficas de **≤ 5 palavras por passo** (ex.: `1. Auth: falta JWT -> validar header`), reduzindo em **80%+** os tokens de raciocínio sem perda de acurácia.

### 2.6 Semáforo Concorrente Multi-Agente (`HANDOFF.md`) & Isolamento
- **Concorrência (`HANDOFF.md`):** Múltiplos agentes/terminais reservam explicitamente os arquivos que vão editar antes de iniciar mutações, evitando *Lost Updates*.
- **Isolamento por Subagente:** Explorações amplas (múltiplos arquivos, logs extensos) devem rodar em subagentes com janela isolada, devolvendo apenas o resumo estruturado para manter a janela principal limpa.

---

## 3. Os 12 Mecanismos Universais de Economia Extrema de Tokens

| Mecanismo Universal | Vício Operacional Comum | Diretriz Obrigatória Shikamaru | Impacto / Economia |
| :--- | :--- | :--- | :--- |
| **1. Leitura Fatiada (Line-Slicing)** | Ler arquivos inteiros de 500+ linhas para ver uma função. | Uso estrito de `StartLine` e `EndLine` sob demanda. | **-75% a -92%** input por leitura. |
| **2. Edição Cirúrgica (`edit_file`)** | Reescrever o arquivo inteiro com `write_file`. | Substituição atômica com 1 a 3 linhas de ancoragem. | **-90% a -97%** output por edição. |
| **3. Saída Zero-Slop** | Saudações ("Certamente!"), introduções e resumos óbvios. | Início direto no 1º caractere técnico útil + links de arquivo. | **-20% a -35%** output de resposta. |
| **4. Formato Compacto (`[STATE]`)** | Checkpoints em JSON prolixo com chaves repetidas. | Texto plano `[STATE]` (≤ 15 linhas) apenas acionável. | **-65%** por checkpoint/retomada. |
| **5. Contenção de Logs & Comandos** | Rodar suítes inteiras ou buscas sem limite. | Filtros específicos, alvos unitários, `head -n 20`, `log -n 5`. | **Previne exaustão** de contexto. |
| **6. Memória de Sessão (Anti-Releitura)** | Reabrir arquivos já lidos na mesma sessão. | Proibição estrita de releitura sem modificação intermediária. | **Zero queima** redundante. |
| **7. Registro Fora de Escopo** | Refatorar arquivos vizinhos por impulso. | Nota de 1 linha em `achados_fora_de_escopo` sem editar. | **Mantém escopo e diff limpos.** |
| **8. KV-Cache First (Prefixo Estático)** | Injetar timestamps/IDs no topo ou alterar tools no meio. | Prefixo imutável; histórico *append-only* com `[STATE]` no fim. | **50%–90%** desconto em input + menor TTFT. |
| **9. Batching Paralelo (Turn-Collapsing)** | Ler 4 arquivos em 4 turnos sequenciais (custo $\mathcal{O}(N^2)$). | Emitir todas as leituras/buscas independentes no mesmo turno. | **Colapsa turnos** e reduz reenvio de histórico. |
| **10. Observation Masking & Compactação** | Acumular saídas antigas de tools causando *Context Rot*. | Mascarar outputs já consumidos; compactar em `[STATE]` aos 60–70%. | **~50%** menos tokens (JetBrains/SWE-bench). |
| **11. Isolamento & Roteamento Seguro** | Poluir chat principal com varreduras ou trocar modelo no meio. | Delegar busca pesada a subagente leve; não trocar modelo no mesmo histórico. | **Evita *Cold-Cache*** e mantém foco. |
| **12. Progressive Disclosure & Scripts** | Carregar 50k+ tokens de tools/regras ou JSONs crus no chat. | `AGENTS.md` como índice; skills/tools sob demanda; scripts filtram dados fora do contexto. | **Até -85%** em defs de tools e **-37%** em loops. |

### Padrão Universal do Checkpoint Compacto `[STATE]` (≤ 15 linhas)

```text
[STATE]
fase: <numero> | status: <concluida | parcial | bloqueada>
objetivo: <1 frase clara do entregavel executado>
decisoes: <decisao tecnica adotada — motivo sucinto>
arquivos_tocados: <caminho/do/arquivo:Lxx-Lyy resumo da alteracao em 1 linha>
mapa_atualizado: <sim | nao>
achados_fora_de_escopo: <nota: caminho:Lxx descricao em 1 linha | nenhum>
falhas: <causa raiz em 1 linha (tentativas: n) | nenhuma>
prox_passo: <1 frase clara da proxima acao imediata>
```

---

## 4. Benchmarks de Referência (Literatura & Metas do Framework)

| Técnica / Dimensão | Evidência na Literatura & Produção | Aplicação no Shikamaru |
| :--- | :--- | :--- |
| **KV-Cache Hit (Prefixo Estático)** | **50% a 90%** de economia em input e até **80%** menos TTFT (Anthropic / OpenAI / Gemini / Manus). | Regra de prefixo imutável + sufixo *append-only*. |
| **Observation Masking** | **~50%** de redução de custo mantendo ou superando taxa de solução no *SWE-bench Verified* (JetBrains Research). | Descarte de outputs antigos + reinício limpo aos 60–70%. |
| **AST / Repomap vs. Grep Bruto** | **70% a 90%** menos tokens de exploração; grafos de chamada até **50x** menores que `grep` bruto (Aider / Tree-sitter MCP). | Hierarquia `Map-First -> AST-First -> Line-Slicing`. |
| **Tool Search & Programmatic Calls** | **~85%** menos tokens em definições de tools; **~37%** menos em fluxos multi-etapa (Anthropic *Advanced Tool Use*). | *Progressive Disclosure* em `AGENTS.md` + scripts em sandbox. |
| **Chain of Draft (CoD)** | **80%+** redução em tokens de raciocínio mantendo acurácia vs. CoT padrão (Paper *Chain of Draft*, 2025). | Fallback obrigatório para modelos sem *Hidden CoT* nativo. |

---

## 5. Guia de Implantação Rápida em 4 Passos

- **Passo 1 — Inserir o Prompt Mestre Enxuto:** Cole a Seção 1 no `AGENTS.md`, `.cursorrules` ou `CLAUDE.md`. Mantenha o arquivo raiz como índice (**Progressive Disclosure**) e carregue guias específicos apenas sob demanda.
- **Passo 2 — Inicializar o Mapa do Projeto:** Crie `MAPA_DO_PROJETO.md` (ou configure Repomap/AST MCP) indexando módulos e responsabilidades.
- **Passo 3 — Configurar Concorrência (`HANDOFF.md`):** Em trabalho multiagente ou multi-terminal, use reserva declarativa de arquivos para evitar colisões.
- **Passo 4 — Proteger o Cache & Ferramentas:** Garanta que variáveis dinâmicas nunca entrem no início do prompt, habilite chamadas paralelas de ferramentas e filtre logs/dados pesados via script antes do contexto.

---

## 6. Checklist Inviolável de Governança para a IA

> **Mandamento de Conclusão**: Todo agente deve validar os 9 pontos abaixo antes de encerrar. Se qualquer item falhar, o status do checkpoint deve ser `"parcial"` ou `"bloqueada"` — **nunca `"concluida"`**:

- [ ] **MAP-FIRST + AST-FIRST:** Mapa e/ou assinaturas AST foram consultados antes de ler código ou rodar buscas?
- [ ] **KV-CACHE PRESERVADO:** Prefixo estático mantido intacto e estado atualizado apenas no final (*append-only*)?
- [ ] **BATCHING PARALELO:** Leituras e buscas independentes foram agrupadas no mesmo turno?
- [ ] **LEITURA FATIADA:** Uso estrito de `StartLine`/`EndLine`, sem despejar arquivos inteiros?
- [ ] **MODIFICAÇÃO CIRÚRGICA:** Uso estrito de `edit_file` com ancoragem mínima, sem `write_file` integral?
- [ ] **CONTEXTO LIMPO (ANTI-ROT):** Outputs extensos filtrados/mascarados ou delegados a subagente isolado?
- [ ] **RETORNO E ATUALIZAÇÃO DO MAPA:** `MAPA_DO_PROJETO.md` atualizado caso novos arquivos/módulos tenham sido criados?
- [ ] **ZERO-SLOP RIGOROSO:** Resposta iniciada no 1º caractere útil, sem saudações ou conclusões prolixas?
- [ ] **CHECKPOINT COMPACTO:** Estado final estruturado em `[STATE]` (≤ 15 linhas) quando aplicável?

---

## 7. Modelos Estruturais Prontos para Arquivos de Apoio

### MODELO 1: `MAPA_DO_PROJETO.md` (Na raiz do repositório)

```markdown
# MAPA DO PROJETO — <NOME_DO_SEU_SISTEMA>
> Guia arquitetural estrito e inventário de responsabilidades para agentes de IA e desenvolvedores.

| Arquivo | Responsabilidade / Descricao Essencial |
| :--- | :--- |
| `README.md` | Documento de apresentacao geral, stack e guia de instalacao. |
| `src/index.js` | Ponto de entrada da aplicacao e configuracao de servidor. |
| `src/services/api.js` | Modulo de integracao com APIs e regras de negocio. |
| `tests/suite.test.js` | Suite de testes automatizados ponta a ponta. |
```

### MODELO 2: `HANDOFF.md` (Controle de Multi-Agente / Concorrência)

```markdown
# HANDOFF — CONTROLE MULTI-AGENTE DE ETAPAS ATIVAS
> Semáforo declarativo compartilhado entre múltiplos terminais para evitar Lost Updates.

## Status: Livre (Nenhuma tarefa ativa no momento)

<!-- Ao iniciar uma tarefa, insira abaixo via edit_file: -->
<!-- ## [TASK: refatorar-autenticacao] (Terminal: terminal-1) -->
<!-- - [ ] Fase 1: Criar schema de tokens -->
<!-- - [ ] Fase 2: Aplicar middleware nas rotas -->
<!-- Arquivos reservados: `src/auth.js`, `src/routes.js` -->
```

---

<p align="center">
  <strong>SHIKAMARU — FRAMEWORK UNIVERSAL DE GOVERNANÇA DE IA & ENGENHARIA DE CONTEXTO</strong><br/>
  Padrão aberto e agnóstico para orquestração de LLMs e agentes autônomos.<br/>
  <strong>VERSÃO: 5.0-UNIVERSAL • ESCOPO: Qualquer Stack / Linguagem • LICENÇA: Open Source / Uso Livre</strong>
</p>
