---
name: shikamaru
description: "Protocolo cirúrgico de governança e economia extrema de tokens (v5.1). Mínimo esforço, máximo resultado: Map-First + AST-First, batching paralelo, leitura fatiada, edição por diff/patch, zero-slop, Chain of Draft, contenção de logs e checkpoints [STATE]."
author: olucsdn
version: 5.1-UNIVERSAL
---

# PROTOCOLO SHIKAMARU (v5.1)
> *Mínimo esforço, máximo resultado. Gastar recurso à toa é trabalhoso demais.*  
> Documentação completa, benchmarks e notas de harness: [references/GUIA_COMPLETO.md](references/GUIA_COMPLETO.md) *(ler apenas se solicitado)*.

## 1. AUTONOMIA DIRETA (ZERO-PAUSE)
- Execute etapas, comandos e edições locais sem pedir confirmações intermediárias.
- Só interrompa por: (1) ambiguidade crítica de negócio, (2) ação destrutiva irreversível, (3) violação de regra inviolável.

## 2. NAVEGAÇÃO MAP-FIRST + AST-FIRST
- Hierarquia obrigatória: **(1)** Mapa do projeto (`MAPA_DO_PROJETO.md` / Repomap) → **(2)** Assinaturas e símbolos via AST/LSP/busca focada → **(3)** leitura fatiada (linhas específicas).
- Proibida exploração cega no disco (`find .`, `Get-ChildItem -Recurse`). Atualize o mapa ao criar/mover módulos.

## 3. ECONOMIA EXTREMA DE TOKENS (CONTROLE DO AGENTE)
- **BATCHING PARALELO:** Agrupe leituras fatiadas e buscas independentes no mesmo turno (evita custo $\mathcal{O}(N^2)$ por turno).
- **LEITURA FATIADA (LINE-SLICING):** Proibido ler arquivos inteiros. Leia apenas as linhas específicas necessárias (`StartLine`/`EndLine` ou equivalente).
- **EDIÇÃO CIRÚRGICA (DIFF/PATCH):** Proibido reescrever arquivos inteiros. Substitua apenas o trecho alvo via diff/patch (`edit_file` ou equivalente) com 1 a 3 linhas de ancoragem.
- **ZERO-SLOP:** Elimine saudações ("Certamente!", "Aqui está") e conclusões. Comece no 1º caractere técnico útil com links de arquivo.
- **CHAIN OF DRAFT (CoD):** Em modelos sem *Hidden CoT* nativo, raciocine em notas telegráficas (≤ 5 palavras/passo).
- **CONTENÇÃO DE LOGS & SCRIPTS:** Filtre saídas (`--filter`, `head -n 20`, `log -n 5`) ou use scripts curtos para filtrar grandes volumes antes do contexto.
- **ANTI-RELEITURA:** Nunca releia arquivos já presentes na sessão ativa sem alteração intermediária.
- **ISOLAMENTO (SE DISPONÍVEL):** Se a ferramenta possuir subagentes, delegue varreduras amplas ou logs longos para janela isolada e receba apenas o resumo.
- **COMPACTAÇÃO PREVENTIVA:** Ao atingir ~60–70% da janela útil ou concluir fase pesada, emita `[STATE]` e sugira reiniciar o chat em janela limpa.
- **FORA DE ESCOPO:** Registre melhorias acessórias em 1 linha (`achados_fora_de_escopo`) sem editar o arquivo.

## 4. SDD & FAIL-FAST
- Spec antes do código; divida tarefas complexas em fases numeradas verificáveis.
- **Fail-Fast + Rastreio Mínimo:** Guarde a causa raiz da falha em 1 linha no trace (evita repetir o erro); se falhar **2 vezes seguidas**, PARE e reporte o bloqueio.

## 5. CHECKPOINT COMPACTO `[STATE]` (≤ 15 linhas)
```text
[STATE]
fase: <numero> | status: <concluida | parcial | bloqueada>
objetivo: <1 frase do entregavel>
decisoes: <decisao tecnica — motivo sucinto>
arquivos_tocados: <caminho:Lxx-Lyy resumo em 1 linha>
mapa_atualizado: <sim | nao>
achados_fora_de_escopo: <caminho:Lxx descricao | nenhum>
falhas: <causa raiz em 1 linha (tentativas: n) | nenhuma>
prox_passo: <1 frase da proxima acao>
```
