---
title: Performance Pessoal — Aurelio Saraiva @ Creditas
type: dossie
domain: carreira / impacto / conteudo
window: 2023-09 → 2026-08
consolidated_at: 2026-09-23
ingested_at: 2026-09-23
origin: "~/workspace/cowork-personal/segundo-cerebro-performance-pessoal.md"
sources:
  - memória persistente do projeto "Performance Pessoal" (10 arquivos)
  - sessão "Análise de informações Creditas" (30/08 → 08/09/2026)
  - sessão "Plano de conteúdo LinkedIn Creditas" (07/09/2026)
  - sessões "Creditas PR evolution timeline", "Creditas AI pull request dashboard",
    "Redshift metrics analysis", "SOZO talk", "Creditas IA engineering presentation",
    "Organizational improvements", "Apresentação Zelador"
tags: [carreira, distinguished-engineer, auto-analise, creditas, linkedin, ai-adoption, harness, adr, arquitetura]
---

# Performance Pessoal — Aurelio Saraiva @ Creditas

> Dossiê consolidado para o segundo cérebro. Reúne a auto-análise de impacto (set/2023 → ago/2026), as métricas de engenharia que sustentam a narrativa, o material de thought leadership (fala SOZO, decks, timeline de PRs) e o plano de conteúdo de LinkedIn.
>
> **Convenção de confiança** usada ao longo do documento:
> - ✅ **Evidência**: tem fonte identificada (link, repo, dataset ou documento datado).
> - 🟡 **Hipótese ou inferência**: plausível, mas não verificada.
> - ⚠️ **Correção**: uma leitura anterior estava errada. Registro o antes e o depois para o erro não voltar.

---

## 0. Estado desta base: leia primeiro

**Os arquivos de trabalho originais não existem mais.** A pasta `~/workspace/cowork-personal/` hoje contém apenas `.DS_Store`. Com isso, sumiram:
- `analise-impacto/` (arquivos 01 a 06, inclusive `06-prs-historico-completo.md`)
- `plano-linkedin-ciclo-dev-ai.md`

**Como este dossiê foi reconstruído:** a partir das memórias persistentes e do texto das conversas. As transcrições não guardam o conteúdo dos arquivos escritos, então tudo abaixo vem de números e conclusões ditos em texto.

**O que não foi possível recuperar:**
- O texto integral do post nº1 do LinkedIn.
- A tabela completa dos 8 posts, com datas e CTAs.
- Os documentos numerados da análise na íntegra.

Se essas versões estiverem em outro lugar (Time Machine, outro checkout, iCloud), vale anexá-las a este dossiê.

---

## 1. Identidade e trajetória

| Campo | Valor |
|---|---|
| Nome | Aurelio Saraiva |
| Cargo | **Distinguished Software Engineer**, desde **março/2024** ✅ (LinkedIn + menção de stakeholder no ciclo de abr/24) |
| Na Creditas desde | jul/2017, 9 anos |
| Base | Valência, Espanha |
| Liderança direta atual | [[eduardo-macan|Eduardo Marcel Maçan]] |
| Par no mesmo nível | [[renato-zannon|Renato Zannon]], também Distinguished. É uma comparação útil e desconfortável |
| Slack ID | `U63MN6ENR` |
| GitHub login | `aureliosaraiva` |
| Escopo formal (Confluence/Jira) | Acquisition, Auto, App, Collections, Mexico |
| Time | Plataforma de Contratação |
| Formação | [[master-ia-universidad-europea|Mestrado em IA, Universidad Europea]]. **Em texto público, não citar a data de conclusão** |

**Trajetória:** Specialist → Eng. Manager (2018) → Platform PM (2019) → Global Technology Leader (2020) → Principal @ Insurance (2021) → Principal @ Benefits (2023) → **Distinguished (mar/2024)**.

É uma carreira "em rede", com passagem por gestão e por produto antes de voltar à trilha técnica.

**Stack e contexto técnico:**
- Kotlin/Spring Boot com Clean Architecture, TypeScript/Node e Python.
- Ambiente multi-repo e monorepo NX.
- Lidera a **modernização de arquitetura 2026**: AutoEquity → decommission, e 80/20 de reuso em Consignado e HomeEquity.

**Rotatividade de liderança:** cinco gestores em 30 meses (Gabriel Cunha → Carlos Irano → Patricia Facincani → Ana Lima → [[eduardo-macan|Eduardo Maçan]]), alguns por períodos muito curtos. Esse contexto é necessário para ler as avaliações (seção 5).

---

## 2. Método da auto-análise

### 2.1 Enquadramento
- **Papel do analista:** analista, não advogado de defesa. Contra-evidência é obrigatória.
- **Janela:** set/2023 → ago/2026 (36 meses).
  - Recorte longo, com granularidade grossa, para a narrativa.
  - Recorte curto (12 meses), com granularidade fina, para o plano.
- **Regra central, output ≠ outcome:** volume de PR e de ticket descreve um Staff produtivo, não um Distinguished. O peso maior vai para:
  - ADRs adotadas por times que ele não lidera;
  - decisões atribuídas a ele por terceiros;
  - menções escritas por terceiros;
  - reviews fora do escopo direto;
  - adoção mensurável.
- **Modelo de dados:** um registro por evidência, com os campos data · fonte · link · tipo (código | decisão | influência | mentoria | operação) · projeto · blast radius (time | tribe | organização).
- **Eixos de classificação:** Qi, DX Infra / Agent Pipeline, MCP Standardization, Kotlin Architecture, GitHub Org Migration e Outros.
- **Fases:**
  1. Setup
  2. Coleta bruta
  3. Enriquecimento
  4. Análise contra a ladder
  5. Síntese

### 2.2 Estado das fontes (recon de 30/08/2026)

| Fonte | Status | Notas |
|---|---|---|
| Slack | ✅ responde | Menções de terceiros são o sinal de maior peso. **O filtro `from:` não funciona em nenhuma sintaxe** |
| Datadog | ✅ | Catálogo de serviços |
| Notion | ✅ | Indexa Slack, Drive, GitHub e Jira |
| Google Drive | ✅ | ADRs, decks e Visão 2026 |
| Confluence / Jira | ✅ desde 30/08 | Busca unificada pelo painel de browser, sem MCP |
| Redshift PR Analyzer | ✅ com VPN | `eventsv2.creditas_pull_request_analyzer_actions_merged_v1` |
| Repo de ADRs | ✅ | Clone local de `Creditas/architecture-decision-record` |
| `merged_prs.csv` | ✅ | Backfill de 251.503 PRs, jan/2017 → set/2026 |
| Qulture.Rocks | ✅ via PDF | 7 PDFs de avaliação colocados na pasta |
| GitHub API / `gh` | ❌ | Trava a adoção dos reusable workflows e a lista de aprovadores das ADRs desde mar/26 |
| Backstage MCP | ❌ | Desconectado durante a análise |

### 2.3 Regras de leitura aprendidas (não violar)
1. ⚠️ **ADR mergeada na `main` = ADR aceita.**
   - O campo `## Status` é metadado manual e desatualizado.
   - Ler o Status produziu um "30% de conversão" falso.
2. ⚠️ **PRs se filtram por `payload.actor` / `payload.reviewers` = `aureliosaraiva`.**
   - Os campos `*SsoLogin` estão vazios em todo o backfill. Foi isso que gerou a falsa "janela de 3 meses".
3. ⚠️ **Ele não criou nem implementou o Qi.**
   - A relação é de gate de decisão: a PRR passa pelo OK dele ou do [[rafael-leonardo|Rafael Leonardo]] (Evandro Camargo, #ai-factory-sd, 26/08/26).
   - Qi é eixo de classificação, não autoria. Nunca escrever "criou o Qi".
4. **O Rovo não serve de régua.** Perguntado sobre o nível Distinguished, ele parafraseia a própria Visão 2026 do Aurelio. Usar isso seria medi-lo contra ele mesmo.
5. **O Radar de Atividades (Notion) é um snapshot de um dia**, não um histórico (seção 3.3).
6. **Uma janela curta não se generaliza.** A conclusão errada de deriva (seção 6.3) veio de olhar só 3 meses.
7. **`reworkPercentage` vale `-1` em 100% do backfill**, então não há fonte de qualidade de PR. Os tempos estão em minutos.
8. Dados de terceiros entram só como contexto do impacto dele, nunca como avaliação de outras pessoas.

---

## 3. Fase zero: não existe career ladder

### 3.1 O que foi encontrado (Confluence, 30/08/2026) ✅
- **Não existe ladder de engenharia com expectativas por nível.** O que há é material genérico de RH:
  - [Trilhas e Carreiras](https://creditas.atlassian.net/wiki/spaces/MenuTripulacao/pages/2576548021/Trilhas+e+Carreiras)
  - [Carreira na Creditas](https://creditas.atlassian.net/wiki/spaces/GDL/pages/5075140611/Carreira+na+Creditas): carreira em Y, marcada "In progress"
  - O framework Job Design, com os níveis só em imagem.
- As páginas "Engenharia - <nível>" no space PT são **templates de vaga** e param em Principal Engineer.
- **Não há página de Distinguished nem nível documentado acima dele.**

### 3.2 Consequências
- Na trilha técnica escrita, **Distinguished é o topo**.
- O "próximo passo" provavelmente não tem resposta institucional. Ou atravessa para a perna de liderança do Y, ou precisa ser definido com a liderança.
- **Pendências:**
  - Confirmar com Eduardo Maçan se existe nível técnico acima.
  - Abrir o **Menu de Competências**, último candidato a régua formal.
  - Extrair as imagens da grade de níveis.
  - Ler a página "2026 Modernização da [[arquitetura|Arquitetura]] Creditas" do [[eduardo-macan|Maçan]].
- **Lente complementar aceita:** arquétipos Staff+ de Larson (Tech Lead, Architect, Solver, Right Hand).

### 3.3 Radar de Atividades (Notion)
- Base `collection://6b3bf66b-191f-42ce-9b91-46dc195a8996` · [página](https://app.notion.com/p/d35338183f2444808b91cad17408fa54).
- Tem cerca de 65 registros, **todos detectados em 2026-08-28**.
- Volume no snapshot: Kotlin Architecture 15 · Outro 13 · DX Infra 10 · GitHub Org Migration 9 · Qi 7 · MCP 4.
- **Contra-evidência:** a ferramenta de triagem não sobreviveu ao dia em que nasceu. Na mesma data há duas notas dele sobre agenda impossível e 1:1s sem pauta.

---

## 4. Evidência quantitativa: PRs (36 meses)

Fonte: `merged_prs.csv`, backfill do pull-request-analyzer.

| Métrica (set/23 → ago/26) | Valor |
|---|---|
| PRs autorados | **1.351** |
| Reviews em PR de terceiros | **1.402**: revisa mais do que escreve |
| Merges de PR de terceiros | 205 |
| Tribes distintas revisadas por trimestre | **4 → 5 → 7 → 9 → 10 → 14**, subida monotônica, 19 no total |
| Mediana de linhas por PR, 2023 → 2026 | 8 → 24 → 57 → 84 |
| Reviews como **único reviewer** | **528 / 1.402 (38%)**. Por ano: 54 → 142 → 92 → **240 (2026)** |
| Tempo até o 1º review | 84 min, contra 63 min da média da org (~33% mais lento; n ≈ 80 mil) |

### Leituras
- **A métrica de progressão mais limpa é a dispersão, não o volume.**
  - O escopo migrou de `tribe-benefits` (338 reviews, sumindo em 2026) para core-components + engineering (536, quase tudo em 2026).
  - É a passagem de uma BU única para plataforma transversal.
- **Volume caindo e tamanho subindo** é o perfil de quem sai da execução para a arquitetura.
- **2025 é o vale.**
  - Q1/25 teve 23 PRs autorados, o mínimo da janela.
  - Coincide com os 7 meses sem commit no repo de ADR e com as trocas de liderança. 🟡 A causa não foi investigada.
- **2026, por modo de atuação:** tooling/IA lidera em autoria (247) e originação lidera em review (224). Ele codifica ferramenta e governa produto.

### 2026 nos repos das apostas da Visão (autorados / reviews)

| Repo | Autorados | Reviews |
|---|---|---|
| `loan-application` | 67 | 47 |
| `microservice-toolkit` | 27 | 71 |
| `auto-equity-loans` | 5 | 44 |
| `loan-application-orchestrator` | 0 | 29 |
| `loan-application-proposal` | incluído no total | incluído no total |
| **Total** | **106** | **224** |

A atividade **começa em fev/2026**, logo depois da Visão (20/01/2026). Em 2025 Q4, ele tinha zero PRs autorados nesses repos.

### Recorte de 3 meses (jun → ago/2026, Redshift)
- **Reviews:** 189 reviews em 31 repos e 11 tribes.
  - Por tribe: engineering 76, core-components 33, acquisition 19, auto-equity 16, foundation 15, entre outras.
  - Inclui 7 reviews no repo de ADRs.
- **Autoria:** 268 PRs autorados, 120 deles (45%) em `creditas-ia-agent`, e 67% em tribe-engineering.
- Esse recorte isolado sugeria deriva, e essa leitura foi derrubada pelo histórico completo (seção 6.3).

---

## 5. Evidência qualitativa: avaliações (Qulture.Rocks)

São 7 PDFs, de jul/2023 a jan/2026. É a fonte mais forte da análise: julgamento escrito por terceiros, com data.

| Ciclo | Conceito | Observação |
|---|---|---|
| jul/2023 | Tá voando | Gabriel Cunha |
| out/2023 | Tá voando | Carlos Irano: Dexter com 2 meses de antecipação em Q1/24 |
| jan/2024 | Tá voando | Irano |
| abr/2024 | **Bien hecho** | Queda isolada. Foi o 1º ciclo após a promoção e o 1º com a Patricia, que tinha acabado de herdá-lo |
| out/2024 | He Ido Más Lejos | Ana Lima |
| *(abr/2025)* | *ausente* | Vão de 15 meses. Provavelmente se perdeu na troca de liderança |
| jan/2026 | Fui Além | [[eduardo-macan|Eduardo Maçan]] |

### 5.1 Padrão de crítica: 4 ciclos, 4+ avaliadores, 30 meses
1. **Comunicação:** tom duro, pouca empatia, técnica demais para o fórum. Aparece com Gabriel (jul/23), Patricia (abr/24), Ana Lima (out/24) e dois anônimos.
2. **Delegação e ponto único de falha:** de abr/24 a jan/26, sem resolução.
3. **Distanciamento dos times e 1:1s desmarcados.** Ele próprio reconhece isso na nota de 28/08/2026.
4. **Falta de documentação de arquitetura:** pediram C4 AS IS / TO BE.

**Citação mais dura** (stakeholder anônimo, jan/2026): *"a nova esteira de Auto Equity ficou sem direcionamento e andamento"* durante as ausências dele, *"evidenciando dependência crítica"*. Duas semanas depois, ele escreve a Visão 2026 com AutoEquity como aposta nº 1.

**Rayos X (jul/2024):** ele escreveu que queria "continuar no puesto atual" e escolheu *Comunicação Colaborativa* como cross skill a desenvolver. Ou seja, a crítica já era conhecida havia dois anos.

**Contrapesos:**
- O próprio avaliador registra que a falta de gente sênior na empresa dificulta delegar.
- Cinco gestores em 30 meses **reforçam** a convergência da crítica: são observadores independentes, sem herdar opinião um do outro.
- Ao mesmo tempo, isso **enfraquece** o "não resolveu em 3 anos": ninguém acompanhou um PDI de ponta a ponta.
- Não dá para separar falha do avaliado de falha da estrutura. People/RH deve ter o histórico completo.

### 5.2 Outcomes atribuídos por terceiros ✅
- **Carteirização no Auto Fin:** permitiu desligar Salesforce e Mulesoft, **R$ 2MM/ano** de economia ([[eduardo-macan|Maçan]], jan/26).
- **Dexter:** entregue com 2 meses de antecipação em Q1/24 (Irano).
- **`backoffice-platform`**, a estrutura de **CJ Tools com ZohoCRM** e o padrão de orquestração com **Temporal.io**. Nenhum deles está nos 5 eixos, e provavelmente deveriam estar.

---

## 6. Governança e arquitetura

### 6.1 Repo de ADRs: `Creditas/architecture-decision-record` ✅
- **Repo:** history de nov/2024 a ago/2026, 484 commits, 34 autores, 35 ADRs + 11 PRRs. CODEOWNERS: `@creditas/technology-leadership`.
- **Participação dele:**
  - **218 dos 484 commits (45%)** e **44 dos ~110 merges (40%)**. O 2º colocado é um bot, com 28.
  - **12 ADRs de autoria dele, 12 aceitas** (todas mergeadas):
    - 0001 API Style Guide
    - 0004 Arquitetura Kotlin
    - 0005 microservice-toolkit
    - 0009 **[[mcp|MCP Style Guide]]**
    - 0011 descontinuação de GraphQL
    - 0013 workflow CI/CD
    - Stacks Autorizadas
    - Kotlin + Spring Boot (coautoria com mais 4 pessoas)
    - entre outras
  - **Aprovador em ADRs de terceiros:** `backend/0002` (Eduardo Costa) e `data/0001`. É o sinal de maior peso: decisão atribuída a ele em documento que não é dele.
  - **Commits em picos:** 7 meses da janela sem nenhum commit (fev–abr/25, ago–out/25, dez/25–fev/26).
- ⚠️ **Contra-evidência operacional: a automação de aprovadores está quebrada.**
  - `scripts/on_merge.py` parou de anexar `## Metadata` + `## Aprovadores` entre fev e mar/2026.
  - A última ADR com o bloco é `frontend/0005` (24/02/2026). A primeira sem é `global/0004` (24/03/2026).
  - **19 ADRs** foram mergeadas depois disso sem registrar quem aprovou. `merge-adr.yml` não é tocado desde jan/2025.
  - A trilha de auditoria do repo de governança que ele lidera está quebrada há meio ano. É barato de corrigir.
- 🟡 **O MCP Style Guide teve 8 revisões em 12 dias**, várias corrigindo JSON inválido e tipos não oficiais. Pode ser rigor ou publicação prematura; o texto das revisões pende para a segunda leitura.
- **Pergunta aberta:** aceita não quer dizer seguida. Falta medir a adoção real:
  - 0009 contra os serviços MCP no Datadog;
  - 0013 contra os repos que consomem os reusable workflows de `dev-experience`.

### 6.2 ADR global 0014 e o modelo de domínios ✅
- **[ADR global 0014: Padrão de organização e classificação do ecossistema](https://creditas.dev/docs/default/component/architecture-decision-record/global/0014-padrao-organizacao-classificacao-ecossistema/)**
  - Hierarquia Domain → System → Component/API.
  - Annotations `architecture.creditas.io/{domain,class,layer,product,geo}`.
  - `spec.lifecycle` com production, experimental ou deprecated, obrigatório também para `kind: API`.
  - Lint no CI.
- **Modelo:**
  - 18 domínios em Core, Supporting e Generic, com uma estratégia por classe: construir, padronizar/compartilhar, comprar/SaaS.
  - 37 systems no padrão `<domínio>-<capacidade>`.
  - Camadas: platform, product, channel, foundation e data.
  - Regra para agentes: a camada segue a função do agente, não o fato de ele ser IA.
- **Verticais e tese de reuso:**
  - Auto (AutoEquity em decommission, AutoFin, C2C), Home, Consignado e Seguros.
  - O "80% reusável" são os domínios; o "20%" que fica na BU é o `product-loan-modeling`.
  - México é overlay de geografia.
- **Catálogo:**
  - 773 componentes após a limpeza: 563 production · 179 deprecated · 31 experimental.
  - Por camada: platform 205 · foundation 287 · data 176 · channel 76 · product 29.
- **Acoplamento:**
  - 810 dependências, 703 arestas depois de tirar `authentication`.
  - Topo de fan-in: persons 32, hermes 26, asset 24, loan-application 23, dexter 22 (I = 0,52, o legado mais enredado).
- **Kubernetes:** 393 namespaces em `nucleon-2022-1`, dos quais 69 órfãos.
- **Backstage:**
  - 3.970 entidades e 800 componentes, revisados por 8 subagents: 591 OK, 207 ajustados.
  - 🟢 **Adoção espontânea:** o `aifredo`, da AI Factory, já usava as annotations `architecture.creditas.io/*`.
- **Métrica de modernização corrigida:** adoção de componentes **28% → 58%**, esteira do Consignado **80% → 90%**.
- **Lançamento:**
  - Página [creditas.dev/architecture](https://creditas.dev/architecture).
  - Entidades em [Creditas/architecture-visualization](https://github.com/Creditas/architecture-visualization/).
  - Planilha do catálogo proposto: [Google Sheets](https://docs.google.com/spreadsheets/d/1Cim71_luvk8INlPIBrXg-RL-jlKZdgUbqpMZZOAQasg).
  - Rascunho de anúncio em #product-technology, **não enviado**.
- **Pendências:**
  - Alinhar a documentação e a ADR aos nomes compactos.
  - Decidir onde fica o dev-tooling de IA: foundation ou data-genai.
  - A remoção de capability tirou a marcação transversal de IA/ML de 73 componentes.
  - A contagem de depreciados diverge: 190 no modelo contra 161 na fala dele.

### 6.3 Visão 2026 e a divergência resolvida
- **[Visão 2026 - AURELIO SARAIVA](https://docs.google.com/document/d/1Tjt4rCJ-FRIEiHKS_G134uBaNim-qYM0meSm46_hR38/edit)**, de 20/01/2026. É uma declaração de intenção, não um critério.
- **Apostas declaradas:**
  1. Modernização da arquitetura: reduzir legado, desacoplar, modularizar.
  2. **Nova esteira de [[autoequity|AutoEquity]]** em nova [[arquitetura|arquitetura]], para escalar a partir de 2027.
  3. **Reestruturação de contratos:** top-up, alteração de vencimento, pula parcela ("contratos como produtos vivos").
  4. Indiretas: habilitar **AI First** e reduzir **KTLO**.
- **Objetivos Creditas 2026:**
  - #1 crescimento rentável.
  - #2 pilares da Creditas do futuro: arquitetura, AI First, KTLO, resiliência.
- ⚠️ **Divergência resolvida (08/09/2026), leitura (a):**
  - Os 5 eixos do projeto não aparecem nominalmente na Visão.
  - **Antes:** a leitura (b), deriva para tooling/IA com a agenda parada. Ela se apoiava em 3 meses de dado: 4 PRs em `microservice-toolkit` contra 120 em `creditas-ia-agent`.
  - **Depois:** o histórico completo mostra 106 PRs autorados e 224 reviews em originação em 2026, começando em fev/26. É divisão de modo de atuação, não deriva.
  - O que sobrevive do alerta de jan/26 é a **dependência dele**, não a ausência de trabalho.

---

## 7. Impacto por eixo

| Eixo | Evidência | O que falta |
|---|---|---|
| **Qi (AI PR reviewer)** | Ecossistema `qi` com 5 serviços em tribe-ai-factory. Papel dele: **gate de decisão da PRR** (ele ou Rafael Leonardo). NUCLEON-3624/3635 codificam "aprovação de Distinguished" como gate de tier 0/1 no pull-request-analyzer, mas estão atribuídas ao Rafael Leonardo. Qi revisou 283 PRs em ago/26, **7,5%** do mês | Verificar a autoria da decisão do gate. **Não é autoria do Qi** |
| **DX Infra / Agent Pipeline** | `dev-experience` em tribe-engineering (padrão de GitHub Actions para Kotlin). ADR 0013 aceita. 247 PRs de tooling em 2026. Configurou e evoluiu a **GitHub App `creditas-ai-agent`** (PRs creditas-ia-agent#6, dev-experience#70, catalog-overview#80 e #143, 08–21/07/26). Corrigiu o produtor de métricas do PR Analyzer para incluir bots | 🟡 Os 6 `dev-experience-*` em tribes que ele não lidera (acquisition, auto-refin, autofin, benefits, collections, foundation) podem ser adoção ou fragmentação. Adoção dos reusable workflows depende de export `gh` |
| **[[agentes-de-ia-para-ktlo|Zelador (agente autônomo de KTLO)]]** | Primeiro mês (revisão de KTLO de agosto): **224 PRs**, **9 falhas de segurança** corrigidas, **20 mil linhas de teste**, cobertura **62% → 96%** em ~10 repos, **20×** capacidade de análise. Em um repo: 121 → 1.380 testes em 6 semanas. Bot `creditas-ai-agent[bot]`: ~121 PRs/mês, 49% refactory, rework de 46% | Validar os números de setembro. O rework alto do bot é contra-evidência de qualidade. Decidir se vira eixo próprio ou fica em DX Infra |
| **MCP Standardization** | ADR 0009 (MCP Style Guide) aceita. 4 itens no Radar | Medir quantos serviços MCP seguem o guia. Explicar as 8 revisões em 12 dias |
| **Kotlin Architecture** | ADRs 0004 e 0005, mais a de Kotlin+Spring Boot (coautoria). `microservice-toolkit`: 27 PRs autorados e 71 reviews em 2026. 15 itens no Radar, o maior volume | Adoção do toolkit nos serviços |
| **GitHub Org Migration** | 9 itens no Radar | Sem outra evidência recuperada. É lacuna |
| **Arquitetura / modernização** | ADR global 0014, 18 domínios, creditas.dev/architecture, adoção de componentes 28% → 58% | Adoção das annotations fora da AI Factory |
| **Originação / AutoEquity / contratos** | 106 PRs autorados e 224 reviews em 2026 | Reduzir a dependência dele (revisor único) |
| **Outros com outcome** | Carteirização (R$ 2MM/ano), Dexter, `backoffice-platform`, CJ Tools + ZohoCRM, **Temporal.io** | Temporal.io merece virar eixo |

---

## 8. Síntese: forças, pontos cegos, gap

### 8.1 Forças (com evidência)
1. **Blast radius organizacional crescente e mensurável:** de 4 para 14 tribes por trimestre, 19 no total.
2. **Dono de fato da governança arquitetural:**
   - 45% dos commits do repo de ADRs;
   - 12/12 ADRs aceitas;
   - aprovador em ADRs de terceiros;
   - autor da ADR global 0014.
3. **Revisa mais do que escreve**, e em escopo transversal.
4. **Outcome financeiro atribuído por terceiro:** R$ 2MM/ano.
5. **Execução da Visão 2026** a partir de fev/26.
6. **Indutor da virada de IA na engenharia:**
   - fala para as ~40 lideranças no SOZO;
   - GitHub App do agente;
   - Zelador;
   - métricas públicas de PR.
7. **Avaliações altas** em 5 de 6 ciclos.

### 8.2 Pontos cegos / contra-evidência
1. **Ponto único de falha, agora medido:** 38% dos reviews dele são como único reviewer, com 240 casos em 2026, e o número está subindo. É a crítica de delegação em forma de número.
2. **Comunicação:** a mesma crítica aparece em 4 ciclos.
3. **Distanciamento e 1:1s desmarcados.** Ele mesmo reconhece em 28/08/26.
4. **Documentação de arquitetura (C4) ausente.** Pedido repetido.
5. **Trilha de auditoria das ADRs quebrada** desde mar/26.
6. **Iniciativas não sustentadas:** o Radar de Atividades morreu em 1 dia; há 7 meses sem commit no repo de ADRs.
7. **Primeiro review ~33% mais lento** que a média.
8. **Vale de 2025** sem explicação documentada.
9. **Distinguir sempre proposta de adoção:** 0009 e 0013 estão aceitas, mas a adoção não está medida.

### 8.3 Leitura contra os arquétipos de Larson (🟡 inferência)
- **Perfil dominante:** *Architect*, pela governança de ADR e pelo modelo de domínios. Tem traços de *Solver* em originação e no agente de IA.
- **O que falta para operar como *Right Hand* ou como executivo técnico:** alavancagem por outras pessoas, isto é, delegação, presença e comunicação no nível do fórum.

### 8.4 Gap para o próximo nível
- **Não há régua institucional.** Distinguished é o topo da trilha técnica documentada.
- O gap que **todas as fontes independentes** apontam é comportamental e organizacional, não técnico:
  - comunicação adequada ao fórum;
  - delegação e fim do ponto único de falha;
  - presença junto aos times;
  - documentação de arquitetura.
- Se o próximo passo for a perna de liderança do Y, esses quatro pontos são exatamente o critério.

---

## 9. Plano de 6–12 meses (proposto, a validar com Maçan)

| # | Ação | Métrica de sucesso | Endereça |
|---|---|---|---|
| 1 | Conversa formal com [[eduardo-macan|Eduardo Maçan]]: existe nível acima? Qual régua vale? | Critério escrito | Fase zero |
| 2 | **Reduzir a taxa de revisor único**: CODEOWNERS com 2º revisor e rodízio de reviewers em originação | 38% → < 20%, e absoluto em queda trimestral | Delegação |
| 3 | Nomear e formar sucessores técnicos em AutoEquity/originação, com decisões delegadas por escrito | Esteira avança nas ausências dele | Dependência |
| 4 | **C4 AS IS / TO BE** da modernização publicado e mantido | Documento vivo, citado por times | Documentação |
| 5 | Consertar `on_merge.py` / `merge-adr.yml` | 100% das ADRs com aprovadores desde o fix | Auditoria |
| 6 | Medir adoção: 0009 × serviços MCP; 0013 × consumidores de reusable workflows; annotations 0014 | % de adoção publicada | Proposta ≠ adoção |
| 7 | Rito fixo de 1:1s e presença em fóruns dos times | Zero 1:1 desmarcado sem aviso | Distanciamento |
| 8 | Adaptar a comunicação ao fórum: executivo vs. técnico | Feedback no próximo ciclo | Comunicação |
| 9 | Resgatar com People/RH o histórico completo do Qulture, inclusive abr/25 | Série completa | Base de evidência |
| 10 | Autoridade externa: arco de LinkedIn + palestras | 8 posts publicados | Influência externa |

---

## 10. Métricas de engenharia da Creditas (material de narrativa)

> Fonte e critérios: [[fonte-metricas-ai-creditas]]. São números da organização, não conquistas pessoais. Servem como pano de fundo da tese de IA e como insumo de conteúdo.

### 10.1 Série longa: timeline de PRs, 2014 → 2026
- **Base:** 254.276 PRs mergeados úteis, de nov/2014 a ago/2026, em 2.086 repos.
- **Vazão descolada do headcount:**
  - Autores ativos: 570 no pico de 2022, 307 em 2024 e ~189/mês em 2026 (**−53%**).
  - Mesmo assim, **recorde de 3.738 PRs em ago/2026**.
- **Tamanho de PR inverteu a tendência:**
  - A mediana caiu de 71 para 38 linhas entre 2017 e 2024.
  - Depois subiu de 56 (jan/25) para **145 (ago/26)**. XL/XXL foi de 9% para 23%.
- **Revisão virou o gargalo:**
  - Comentários por PR: 1,4 → 4,25.
  - p50 aberto→merge: 2,1h → 8h no trimestre.
  - Cobertura de review: 85% → ~95%.
- **Inflexão em junho/2026:** os três indicadores se movem juntos a partir daí.
- **Tese:** produzir código deixou de ser a restrição.
- **Artefato:** `pages/pull-request-metrics-timeline.html`, assinado "Criado por Aurelio Saraiva · Plataforma de Contratação · setembro de 2026".
- **Ressalva:** a cobertura de review sai de 0% para 47% em set/2016 porque foi quando o GitHub lançou PR Reviews. É instrumentação, não prática.

### 10.2 Curva de adoção de IA, várias fontes e com ressalvas

| Fonte / critério | Pontos |
|---|---|
| PR Analyzer, proveniência AI (plano LinkedIn) | mai/26 **46,3%** (1.065/2.299) → jun **74,3%** (1.908/2.567) → jul **85,4%** (2.656/3.111) → ago **89,9%** (3.392/3.775) |
| Label `ai:generated`, só ago/26 | 3.026 / 3.775 = 80% |
| Engineering Metrics v14 (SOZO, até 27/08) | ~92% |
| Label `ai:generated`, trimestre jul → set | 52,1% → **82,5%**. A label nasceu em 13/07 |
| Dashboard de mai–jun | `creditas:ai:assisted` começa em 04/05. ~50% em 3 semanas; ~55% em 05/06 |

- **Meta interna:** 80% em setembro, batida em julho.
- ⚠️ **Caveat obrigatório:**
  - A cobertura de label foi de 46% para 99,9% no mesmo período.
  - Em mai e jun, "sem label" não quer dizer "sem AI".
  - **O piso confiável é jul/26.**

### 10.3 Produtividade e custo

**Produtividade (Engineering Metrics v14):**

| Mês/2026 | PRs | Devs | PRs/dev |
|---|---|---|---|
| Abr | 2.057 | 168 | 12,2 |
| Mai | 2.299 | 179 | 12,8 |
| Jun | 2.558 | 182 | 14,1 |
| Jul | 3.116 | 187 | 16,7 |
| Ago (parcial) | 3.382 | 188 | 18,0 |

**Leitura:** +65% de volume, mas os devs também subiram 12%. A frase honesta é "cada pessoa entrega ~50% mais".

**Dev mediano:** de 84 PRs/ano (out/25) para 132 PRs/ano (ago/26). O ganho se concentrou no topo da distribuição: p90 foi de 230 para 460 por ano.

**Trimestre jul–set/26:**
- 9.267 PRs, +33,9% sobre o trimestre anterior.
- Não planejado estável em 15,3%.
- 63% das interrupções concentradas em 4 tribes que têm 24,7% do volume.
- A interrupção vem de escopo, não de qualidade.

**Dev humano vs. `creditas-ai-agent[bot]`:**

| | Dev mediano | Bot |
|---|---|---|
| PRs/ano | 132 | ~1.456 |
| Linhas por PR | 746 | 195 |
| Lead time | 49h | 35h |
| Rework | 28% | 46% |

- O bot é muito volátil: 63, 249 e 52 PRs/mês.
- **Tese:** a comparação honesta é IA assistida vs. IA autônoma.

**Qualidade, dado de ago/26:**
- Rework praticamente igual com e sem AI: 34,5% vs 34,7%.
- Arquivos por PR: 8,7 com AI vs 5,9 sem.

**Custo em tokens:** abrir PR no fluxo completo tem mediana de **403 mil tokens**, contra **103 mil** quando é o 1º comando da sessão. É 4× para o mesmo PR.

**Onde está o gargalo:**
- Só a fase abertura→review piorou: 26,2h → 35,4h.
- Review→merge melhorou: 13,1h → 10,6h.
- *"Não é a revisão que está lenta, é a fila."*

---

## 11. Thought leadership já produzido

### 11.1 Fala no Offsite SOZO (31/08/2026, 5 min, ~40 lideranças C-level/VP/diretores)
- **Artefatos:**
  - [página no Notion](https://app.notion.com/p/3cced3be185b81b0b8ebcf23f97039ae)
  - `~/workspace/todo-list-claude/fala-offsite-sozo.md`
- **Tese:** *"a pergunta não é mais se a IA escreve código, é quanto do processo a gente entrega pra ela e sob qual governança."*
- **Clímax:** *"a engenharia aprendeu a produzir mais rápido do que aprende a conferir."*
- **Abertura:** em março ainda se escolhia a ferramenta; hoje nove em cada dez entregas têm IA.
- **Três decisões:**
  1. **Esteira, não ferramenta.** "O modelo fica plugado, não soldado." Prova: a queda de acesso de IA por um problema de pagamento em agosto.
  2. **Padronizar o jeito de pedir trabalho.** SDD+BDD e rastreabilidade nas 10 orgs.
  3. **Tirar opção.** Foram de 14 para 5 comandos, número que ficou fora da fala.
- **Autonomia com limite:**
  - Tier em vez de repo; merge de produção continua humano.
  - Piloto autônomo, explicitamente chamado de piloto.
  - "IA não avalia IA."
- **Pedido à sala:** investimento (buy-or-build da revisão) e mandato (cobrar que o trabalho passe pela esteira, que tem um gap de adoção de ~25%).
- **Passagem para a Carol (Design System):** "a esteira leva até a porta do domínio; quem abre é o dono do domínio."
- **Adaptação de oratória:** ~520 palavras, 6 frases-âncora, ordem de cortes definida, técnica de "repetir a frase do começo" se travar.
- **Autocrítica deixada de fora:** embaixadores "mortos" em #tech-ia-code-assist e harness anunciado rápido demais. É material honesto para um post futuro.

### 11.2 Decks
- **Plataforma do agente autônomo (creditas-ia-agent), 21 slides, template Creditas:**
  - Bedrock agnóstico de modelo e sem lock-in; OIDC sem chaves estáticas.
  - Discovery com OpenHands read-only (segurança, testes, refactor, dependências) + Dependabot, Semgrep e Datadog.
  - 9 workflows (CI → Fix-CI → Review → Review-Reply); guardrails; proveniência.
- **Zelador:**
  - Deck detalhado de 24 slides e visão executiva de 8 slides.
  - Mensagem: descobre → especifica → implementa → conduz; opera 24x7 sob orçamento; "não contorna a verificação".
  - **Roadmap:** corrigir antes do ticket existir (métricas, logs e traces de produção) e receber a triagem do agente de KTLO.
- **Achado lateral:** os ícones da skill `pptx-creditas` têm nomes trocados. Vale reportar a quem mantém.

### 11.3 Dashboards e páginas
- Timeline de PRs 2014–2026 (seção 10.1).
- Dashboard de IA em PRs (`ai-prs-dashboard.html`, 6 abas).
- Página creditas.dev/architecture.

---

## 12. Plano de conteúdo LinkedIn: arco "harness"

> A estratégia de doze semanas vive em [[plano-linkedin]]; aqui fica o arco específico do harness.

### 12.1 Objetivo e tese
- **Objetivo:** autoridade técnica como **evidência externa de influência** para o eixo Distinguished.
- **Formato:** 8 posts semanais a partir de set/2026.
- **Tese v1 (descartada como abertura):** "o gargalo migrou de escrever pra julgar."
- ⚠️ **Tese v2 (atual), por correção dele:** começar pela adoção do harness como ponto de partida para toda a engenharia.
  > Em quatro meses o harness virou o caminho padrão de escrever código na engenharia da Creditas. O que ele não mudou foi o review — o gargalo mora ali agora.
- **Ângulo diferenciador:** o rollout foi **estrutural, não ferramental**.
  - All Hands em 27/05.
  - Kickoff com Staffs e ELs em 29/05.
  - Duas pessoas de referência por squad: uma em métricas, uma em suporte.
  - Resumo: "#rollout com dono, não com anúncio".

### 12.2 Estrutura do arco (o que foi recuperado)

| # | Tema | Dado central | Status |
|---|---|---|---|
| 1 | **Adoção do harness como marco zero** | Meta de 80% em set batida em jul; 46,3% → 89,9%; caveat de instrumentação | Escrito, versão final com hashtags ajustadas (texto integral perdido) |
| 2 | *(não recuperado)* | — | — |
| 3 | Cycle time: média e mediana invertidas | Na mediana AI é 6× mais lenta; na média, 4,5× mais rápida. É distribuição, não performance | Opcional; pode ser cortado |
| 4 | Qi / review | — | Rascunho v1 |
| 5 | **Custo de contexto** | 403k vs 103k tokens por PR (4×). "O mais original da série" | Planejado |
| 6 | Reusable workflows `dev-experience` | Adoção por repo | **Bloqueado**: sem export `gh`, "é hipótese e não deve ir ao ar". Virou reserva |
| 7 | **Gap geração × revisão** | 80–90% de geração vs 7,5% de revisão via Qi. Percepção interna de "adoção baixa" vs 85% medidos (sem nomear ninguém) | Planejado |
| 8 | *(não recuperado)* | — | — |

**Candidatos para completar o arco ou uma segunda temporada**, com material já levantado:
- **"Doze anos de PRs":** headcount −53% com volume recorde; inflexão de junho/2026 (timeline).
- **"Não é a revisão que está lenta, é a fila":** 26,2h → 35,4h vs 13,1h → 10,6h.
- **IA assistida vs. IA autônoma:** o bot tem 11× os PRs do dev mediano, mas rework de 46%. Honestidade sobre qualidade.
- **Zelador:** o backlog que ninguém abria. 224 PRs, 9 falhas de segurança e cobertura 62% → 96% no 1º mês.
- **"Tirar opção aumentou adoção":** de 14 para 5 comandos.
- **"Esteira, não ferramenta":** o modelo plugado, não soldado; a queda de pagamento como prova.
- **Arquitetura como catálogo vivo:** 18 domínios, lifecycle, 179 componentes deprecated, adoção espontânea das annotations.
- **"O que deu errado":** embaixadores que sumiram, harness anunciado rápido demais.

### 12.3 Regras de estilo (valem só para LinkedIn)
1. **Voz em "nós"** ("chegamos", "medimos", "não sabíamos"). Sem "eu" como sujeito principal.
2. **Mínimo de 3 hashtags**, e **`#creditas` + `#fintech` em todos os posts**.
3. **Hashtags contextuais**, não genéricas: `#harness`, `#AgenticCoding`, `#AICodeReview`, `#MCP`, `#ContextEngineering`, `#AIAdoption`. Evitar `#AIEngineering` e `#PlatformEngineering`.
4. **Substituir palavra do texto por hashtag** onde couber, no máximo 2–3 inline por post ("mais que isso parece legenda de Instagram").
5. **Emoji liberados.**
6. **Sem acento em hashtag** (`#AIProvenance`, não `#proveniência`).
7. **Hashtags no corpo**, não no primeiro comentário.
8. **Tom:** direto, humano, inovador, sem hype (tom e voz Creditas). Precisa soar como engenharia séria.
9. Slack, Confluence e ADR continuam sóbrios.

**Post nº1: elementos confirmados.**
- **Abertura:** a meta de 80% em setembro batida em julho, "fato datado, não interpretação".
- **Parágrafo do caveat:** *"não sabíamos se a adoção real era 46% ou 90%, só sabíamos que não sabíamos."*
- **Hashtags inline:** "dentro de um #harness", "#rollout com dono, não com anúncio", "começando pelo #CodeReview, que não melhorou".
- **Fechamento:** `#AgenticCoding #AIAdoption #creditas #fintech`.
- **Decisão pendente:** `#proveniência` inline (exceção consciente) ou `#AIProvenance` no fim.

### 12.4 Riscos e decisões pendentes
- [ ] Confirmar se **"harness"** e **"Qi"** podem ser termos públicos.
- [ ] Decidir se o absoluto (**3.775 PRs/mês**) sai ou fica como "nove de cada dez".
- [ ] Manter ou cortar o post de cycle time.
- [ ] `#proveniência` vs `#AIProvenance`.
- [ ] Rodar o export `gh` para destravar o post de reserva (reusable workflows).
- [ ] **Nunca escrever que ele criou o Qi.**
- [ ] Não publicar a data de conclusão do mestrado.
- [ ] Todo número de adoção sai com o caveat de instrumentação (piso confiável = jul/26).
- [ ] Números de outras fontes (92%, 82,5%) não se misturam com a série do arco (89,9%) sem explicar o critério.

---

## 13. Pendências consolidadas

**Evidência / dados**
- [ ] Recuperar os arquivos perdidos (`analise-impacto/`, `plano-linkedin-ciclo-dev-ai.md`).
- [ ] Export `gh` / GitHub API para:
  - aprovadores das ADRs desde mar/26;
  - consumidores dos reusable workflows;
  - reviews fora do escopo.
- [ ] Verificar se os 6 `dev-experience-*` derivam do padrão (adoção) ou são paralelos (fragmentação).
- [ ] Medir a adoção das ADRs 0009, 0013 e 0014.
- [ ] Verificar a autoria da decisão em NUCLEON-3624/3635.
- [ ] Explicar o vale de 2025 e os 7 meses sem commit no repo de ADRs.
- [ ] Encontrar uma fonte de qualidade de PR (rework inutilizável no backfill).
- [ ] Validar os números do Zelador para setembro.
- [ ] Histórico completo do Qulture com People/RH.
- [ ] Coleta em batch por trimestre (12 batches) com menções de terceiros no Slack, ainda não feita de forma sistemática.

**Carreira**
- [ ] Conversa com [[eduardo-macan|Maçan]] sobre régua e próximo nível.
- [ ] Menu de Competências, grade de níveis e página de modernização do Maçan.
- [ ] Decidir se Temporal.io, carteirização, backoffice-platform e Zelador viram eixos.

**Operação**
- [ ] Consertar `on_merge.py` / `merge-adr.yml`.
- [ ] Alinhar a documentação da ADR 0014 aos nomes compactos das entities.
- [ ] Decidir o anúncio de creditas.dev/architecture em #product-technology (rascunho não enviado).

---

## 14. Glossário rápido

| Termo | Significado |
|---|---|
| **Harness** | Esteira padronizada de desenvolvimento com IA (comandos `agentic-*`, SDD+BDD, rastreabilidade) |
| **Qi** | AI PR reviewer (tribe-ai-factory). Aurelio atua como gate de decisão, não como autor |
| **Zelador** | Agente autônomo que trabalha o backlog de KTLO e entrega em PR (`creditas-ia-agent`, bot `creditas-ai-agent[bot]`) |
| **PRR** | Production Readiness Review |
| **PR Analyzer** | `pull-request-analyzer` (tribe-foundation), com a tabela Redshift `eventsv2.creditas_pull_request_analyzer_actions_merged_v1` |
| **KTLO** | Keep The Lights On |
| **Carteirização** | Solução que permitiu desligar Salesforce e Mulesoft no Auto Fin (R$ 2MM/ano) |
| **Revisor único** | PR em que só Aurelio revisou. É a proxy de ponto único de falha |

---

## 15. Relacionado

- Pessoas: [[eduardo-macan]] · [[renato-zannon]] · [[rafael-leonardo]]
- Temas: [[arquitetura]] · [[ia-agentes]] · [[mcp]] · [[autoequity]]
- Conteúdo: [[plano-linkedin]] · [[fonte-metricas-ai-creditas]]
- Contexto pessoal: [[USER]] · [[master-ia-universidad-europea]]
