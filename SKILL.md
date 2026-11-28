---
name: shikamaru
description: Framework coringa de governança de agentes IA e protocolo de economia de contexto. Reduz alucinações via Map-First, impõe autonomia operacional sem paradas (zero-pause execution), leitura fatiada (line-slicing), edições cirúrgicas (edit_file), saída zero-slop, semáforo concorrente multi-agente (HANDOFF.md) e checkpoints planos [STATE].
author: Manual Coringa de Engenharia de Prompt (Framework Universal)
version: 4.0-UNIVERSAL
---

> 📌 **PIPELINE MARKER — GOVERNANÇA MESTRA & PROTOCOLO DE ECONOMIA EXTREMA DE TOKENS**
> *Posição no Fluxo:* Camada transversal de governança mestre aplicável a qualquer agente, LLM, stack ou fase de desenvolvimento.
> *Guia Mestre de Orquestração:* Consulte [AGENTS.md](../../AGENTS.md) para ordem de execução e precedência.

# Governança de Agentes IA & Protocolo de Economia Extrema de Tokens

> **MANUAL CORINGA & FRAMEWORK UNIVERSAL — PADRÃO ABERTO: PLUG-AND-PLAY EM QUALQUER PROJETO**  
> Framework coringa para maximização de desempenho em respostas de LLMs, autonomia operacional sem paradas, redução de alucinações via Map-First e economia de contexto em qualquer projeto de software.

| Metadado | Especificação |
| :--- | :--- |
| **Compatibilidade** | Qualquer LLM / Agente (Claude Code, Cursor, Antigravity, Copilot, Codex, Gemini, ChatGPT) |
| **Aplicações** | `AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md`, System Prompt |
| **Foco** | Economia de contexto e redução de desperdício (varia conforme projeto e tamanho da sessão) |
| **Alucinação Arquitetural** | Reduzida via ancoragem Map-First |
| **Versão / Licença** | 4.0-UNIVERSAL • Open Source / Uso Livre |

---

## 1. O Prompt Mestre Coringa (Copie e Cole em Qualquer Repositório)

O bloco abaixo é o **Prompt Coringa de Governança Universal**. Ele foi desenhado para ser copiado e colado diretamente na raiz de qualquer repositório (ex.: em `AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md` ou como System Prompt de agentes autônomos). Ele instrui qualquer LLM a operar com autonomia direta, precisão cirúrgica e corte radical de tokens:

```markdown
# PROTOCOLO UNIVERSAL DE GOVERNANÇA DE AGENTES & ECONOMIA EXTREMA DE TOKENS

## 1. AUTONOMIA OPERACIONAL DIRETA (DISPENSA DE CONFIRMAÇÃO)
- Execute diretamente TODAS as etapas, comandos e edições locais sem pedir confirmações intermediárias.
- **Execução Direta Sem Delegação (Zero Round-Trip):** Tudo o que você conseguir executar sozinho (comandos, builds, testes, git, instalações, chamadas CLI/API, automações), execute diretamente. NUNCA peça para o usuário fazer e responder de volta se você mesmo pode executar — cada ida e volta desnecessária desperdiça tokens. Só repasse ao usuário em casos realmente necessários (credenciais/2FA/CAPTCHA, ação física, risco destrutivo irreversível ou ausência absoluta de ferramenta/permissão).
- Só interrompa por: (1) ambiguidade crítica de requisitos, (2) ação destrutiva irreversível, (3) violação de regra inviolável.

## 2. NAVEGAÇÃO MAP-FIRST MANDATÓRIA (ZERO ALUCINAÇÃO)
- Antes de rodar comandos, ler código ou editar, você DEVE consultar o mapa arquitetural do projeto (ex: MAPA_DO_PROJETO.md).
- Acesso restrito aos arquivos mapeados necessários. Proibida exploração cega no disco. Retorne e atualize o mapa ao concluir.

## 3. PROTOCOLO DE ECONOMIA EXTREMA DE TOKENS
- LEITURA FATIADA (LINE-SLICING): Proibido ler arquivos inteiros. Use read_file com StartLine e EndLine fatiados sob demanda.
- EDIÇÃO CIRÚRGICA (edit_file): Proibido reescrever arquivos inteiros (write_file). Substitua cirurgicamente com 1 a 3 linhas de ancoragem.
- ZERO SLOP: Elimine saudações ("Certamente!", "Aqui está"), introduções e conclusões. Comece no 1º caractere técnico útil.
- FORMATO COMPACTO [STATE]: Checkpoints em texto plano condensado (≤ 15 linhas), dispensando JSONs prolixos.
- CONTENÇÃO DE LOGS: Testes e buscas com filtros específicos. Nunca despeje logs massivos no contexto.
- PROIBIÇÃO DE RELEITURA: Nunca releia arquivos já inspecionados na sessão ativa.
- ACHADOS FORA DE ESCOPO: Registre melhorias acessórias em 1 linha sem tocar no código ("achados_fora_de_escopo").

## 4. METODOLOGIA SDD & RISEN
- Spec antes do código. Divida tarefas em fases numeradas (Prompt Chaining) com entregáveis verificáveis.
- Fail-Fast: Se uma tentativa falhar 2 vezes, PARE. Não entre em loop exploratório. Reporte o bloqueio com precisão.
```

> **Benefício Imediato:** Ao colar este prompt na raiz, o assistente passa a fatiar leituras, usar edições cirúrgicas e eliminar conversa fiada, evitando leituras e reescritas desnecessárias desde o primeiro turno.

---

## 2. Os 6 Pilares Universais de Alta Performance para Respostas de IA

### 2.1 Autonomia Operacional Direta (Zero-Pause & Zero-Delegation)
A causa primária de lentidão, queima de tokens e perda de coerência em fluxos com IA é a hesitação conversacional e a delegação preguiçosa. Modelos treinados para assistencialismo tradicional frequentemente interrompem tarefas perguntando se podem prosseguir ou pedem para o usuário rodar comandos e colar a saída de volta. Cada turno extra de ida e volta (*round-trip*) reenvia histórico e desperdiça tokens. O padrão coringa impõe **autonomia plena**: tudo o que a IA conseguir executar sozinha, ela deve executar diretamente, indo para a mão do usuário apenas em casos realmente necessários. A execução só deve pausar ou ser repassada ao usuário em exceções objetivas:
1. Ambiguidade semântica que altere a lógica do negócio;
2. Risco destrutivo irreversível (como drop de banco de produção);
3. Conflito explícito com regras mestras do sistema;
4. Impedimento técnico real fora do alcance da IA (autenticação/2FA/CAPTCHA, ação física ou falta de acesso/permissão).

### 2.2 Protocolo Map-First (Navegação Espacial Estruturada)
Toda LLM degrada seu raciocínio quando é forçada a "adivinhar" a estrutura de diretórios ou rodar comandos globais recursivos (`find .`, `Get-ChildItem -Recurse`). O princípio Map-First estabelece que o projeto deve manter um arquivo central (ex.: `MAPA_DO_PROJETO.md`) indexando caminhos relativos e responsabilidades. A IA é obrigada a consultar o mapa como primeiro ato; ao término, é obrigada a retornar e registrar novos módulos. Isso reduz alucinações de caminhos de arquivos e evita exploração cega no disco.

### 2.3 Especificação Prévia SDD (Spec-Driven Development) & Framework RISEN
Código gerado sem contrato claro tende a introduzir débitos técnicos, refatorações não solicitadas e complexidade acidental. A metodologia SDD preconiza que os requisitos, modelos de dados e matrizes de teste sejam especificados antes de qualquer edição. O acrônimo **RISEN** estrutura o contexto do agente:
- **Role**: Papel especialista;
- **Instructions**: Instruções imperativas;
- **Steps**: Etapas ordenadas;
- **Expectation**: Critério de aceitação;
- **Narrowing**: Fronteiras e restrições estritas de escopo.

### 2.4 Decomposição Faseada & Regra de Parada Fail-Fast (Anti-Loop)
Tarefas complexas devem ser decompostas em pipelines sequenciais de 3 a 7 etapas verificáveis (Fase 0: Planejamento antecipado em texto puro com âncora de estado, sem bloqueios de espera). Durante uma fase, a IA foca exclusivamente no entregável ativo.  
**Regra Fail-Fast**: caso uma mesma abordagem falhe por **duas vezes consecutivas**, a IA é proibida de entrar em tentativas aleatórias ou loops exploratórios; ela deve parar imediatamente, registrar a causa raiz e emitir alerta.

### 2.5 Raciocínio Nativo Oculto (Native Thinking / Hidden CoT)
Em modelos modernos dotados de canal de pensamento nativo (como Gemini Flash Thinking, Claude Extended Thinking e o1/o3), toda a cadeia de rascunho mental, cálculos intermediários, deduções e testes teóricos de hipóteses deve ser internalizada no canal de raciocínio. A resposta visível final deve ser cirúrgica, limpa e executável, eliminando dezenas de parágrafos de monólogo interno que atrasam a entrega ao desenvolvedor humano.

### 2.6 Semáforo Concorrente Multi-Agente (Handoff Protocol)
Em ambientes com múltiplos agentes, programadores em pares ou terminais operando em paralelo, colisões de código são frequentes. O protocolo universal adota um arquivo de controle compartilhado (ex.: `HANDOFF.md`) onde cada tarefa reserva explicitamente os arquivos que pretende modificar. Se um arquivo estiver reservado por outra sessão ativa, o agente suspende a mutação até a liberação, garantindo concorrência segura e prevenindo *Lost Updates*.

---

## 3. Mecanismos Universais de Economia Extrema de Tokens

A queima desnecessária de tokens eleva a latência das respostas, encarece chamadas de API e satura prematuramente a janela de contexto de qualquer LLM. Os 8 mecanismos universais abaixo garantem eficiência extrema em qualquer stack:

| Mecanismo Universal | Vício Operacional Comum | Diretriz Obrigatória do Framework | Efeito Prático |
| :--- | :--- | :--- | :--- |
| **1. Leitura Fatiada (Line-Slicing)** | Ler arquivos inteiros de 500+ linhas (`read_file`) para ver uma única função. | Uso estrito de `StartLine` e `EndLine` para inspecionar unicamente as linhas necessárias. | Evita carregar código irrelevante no contexto. |
| **2. Edição Cirúrgica (`edit_file`)** | Reescrever o arquivo inteiro com `write_file` para alterar poucas linhas de código. | Substituição atômica via `edit_file` com 1 a 3 linhas de ancoragem contextual. | Reduz tokens gerados na saída (output). |
| **3. Saída Zero-Slop (Zero Verbosidade)** | Saudações cordiais, introduções vazias ("Certamente!"), desculpas e adulações. | Início direto no 1º caractere técnico útil. Clareza objetiva com links de arquivos. | Respostas mais curtas e diretas. |
| **4. Formato Compacto (`[STATE]`)** | Checkpoints estruturados em JSON prolixo com repetição de chaves e indentação. | Formato plano `[STATE]` ($\le 15$ linhas) contendo apenas campos acionáveis. | Retomada rápida com menos texto. |
| **5. Contenção de Logs & Comandos** | Rodar testes gerais ou buscas sem filtros, despejando milhares de linhas no chat. | Comandos com escopo específico (alvo unitário, limites `head -n 20`, `log -n 5`). | **Previne exaustão** de contexto. |
| **6. Memória de Sessão (Anti-Releitura)** | Reabrir arquivos inspecionados há poucos turnos na mesma sessão de chat. | Proibição estrita de releitura de arquivos já mantidos no contexto ativo. | **Zero queima** com dados redundantes. |
| **7. Registro Fora de Escopo** | Refatorar arquivos vizinhos por impulso ("já que vi isso aqui, vou alterar..."). | Anotação concisa em 1 linha em `achados_fora_de_escopo` sem mexer no arquivo. | **Mantém prompt limpo** e estável. |
| **8. Execução Própria (Zero-Delegation)** | Pedir para o usuário rodar comandos, testes, git ou passos manuais e responder no chat. | Executar tudo o que a IA conseguir fazer só; delegar ao usuário apenas quando realmente necessário. | **Elimina round-trips** e reenvio de tokens. |

### Padrão Universal do Checkpoint Compacto [STATE] ($\le 15$ linhas)

```text
[STATE]
fase: <numero> | status: <concluida | parcial | bloqueada>
objetivo: <1 frase clara do entregavel executado>
decisoes: <decisao tecnica adotada — motivo sucinto>
arquivos_tocados: <caminho/do/arquivo:Lxx-Lyy resumo da alteracao em 1 linha>
mapa_atualizado: <sim | nao>
achados_fora_de_escopo: <nota: caminho:Lxx descricao em 1 linha | nenhum>
falhas: <o que falhou (tentativas: n) | nenhuma>
prox_passo: <1 frase clara da proxima acao imediata>
```

---

## 4. Comparativo: Abordagem Tradicional vs. Framework Coringa

| Dimensão Operacional | Abordagem Convencional | Framework Universal Coringa |
| :--- | :--- | :--- |
| **Leitura e Edição** | Lê arquivos grandes inteiros e tende a reescrever trechos amplos. | Lê apenas as faixas necessárias e aplica patches pontuais. |
| **Navegação** | Exploração cega no disco (pode inventar caminhos ou perder tempo). | Ancorado em mapa arquitetural (`MAPA_DO_PROJETO.md`) e busca focada. |
| **Estilo de Resposta** | Prolixo, com saudações e explicações redundantes. | Direto ao ponto, focado no código e na verificação. |
| **Sessões Longas** | Logs brutos e releituras saturam a janela de contexto mais cedo. | Saídas filtradas e checkpoints compactos preservam espaço útil. |

---

## 5. Guia de Implantação Rápida em 4 Passos em Qualquer Projeto

- **Passo 1 — Inserir o Prompt Mestre**: Crie ou edite o arquivo de regras na raiz do repositório (`AGENTS.md`, `.cursorrules`, `CLAUDE.md` ou configuração do assistente) colando as regras da Seção 1 deste manual.
- **Passo 2 — Inicializar o Mapa do Projeto**: Crie o arquivo `MAPA_DO_PROJETO.md` na raiz contendo uma tabela de 2 colunas: `Arquivo` e `Responsabilidade / Descrição`. Liste os arquivos essenciais.
- **Passo 3 — Configurar o Controle de Concorrência**: Se múltiplos agentes ou terminais atuarem juntos, crie `HANDOFF.md` com a estrutura de semáforo declarativo (`## [TASK: nome]`) para reserva de arquivos.
- **Passo 4 — Forçar Edição Cirúrgica & Line-Slicing**: Nas ferramentas e permissões da IA, assegure que operações de substituição pontual utilizem `edit_file` e leituras usem faixas de linhas (`StartLine`/`EndLine`).

---

## 6. Checklist Inviolável de Governança para a IA

> **Mandamento de Conclusão**: Todo agente de IA deve obrigatoriamente validar a conformidade dos 8 pontos abaixo antes de emitir a mensagem final ou finalizar a tarefa. Caso qualquer item falhe, o status do checkpoint deve ser obrigatoriamente marcado como `"parcial"` ou `"bloqueada"` — **nunca `"concluida"`**:

- [ ] **MAP-FIRST OBRIGATÓRIO**: O mapa arquitetural do projeto foi consultado antes de qualquer intervenção?
- [ ] **NAVEGAÇÃO RESTRITA**: Apenas os arquivos estritamente mapeados e necessários foram abertos e analisados?
- [ ] **MODIFICAÇÃO CIRÚRGICA**: Foi utilizado estritamente `edit_file` com ancoragem mínima, sem `write_file` integral?
- [ ] **LEITURA FATIADA**: O carregamento de código foi feito via faixas de linhas (*line-slicing*), sem leituras cegas massivas?
- [ ] **RETORNO E ATUALIZAÇÃO DO MAPA**: O mapa arquitetural foi atualizado com novos arquivos ou responsabilidades antes do fim?
- [ ] **ZERO-SLOP RIGOROSO**: A resposta ao usuário foi iniciada no 1º caractere útil, eliminando saudações e conclusões prolixas?
- [ ] **EXECUÇÃO PRÓPRIA (ZERO-DELEGATION)**: Tudo o que era executável pela IA foi feito diretamente, sem delegar ao usuário e gerar round-trips desnecessários?
- [ ] **CHECKPOINT COMPACTO**: O estado final foi estruturado no formato plano `[STATE]` ($\le 15$ linhas)?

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
  <strong>FRAMEWORK UNIVERSAL DE GOVERNANÇA DE IA & ECONOMIA DE TOKENS</strong><br/>
  Padrão aberto e agnóstico de engenharia de software para orquestração de LLMs e agentes autônomos.<br/>
  Compatível com qualquer modelo, ferramenta ou repositório de código.<br/>
  <strong>VERSÃO: 4.0-UNIVERSAL • ESCOPO: Qualquer Stack / Linguagem • LICENÇA: Open Source / Uso Livre</strong>
</p>
