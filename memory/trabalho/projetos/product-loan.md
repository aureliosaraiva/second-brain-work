---
name: Arquitetura para Product Loan
type: projeto
role: autor e responsável pela arquitetura
status: em produção, em evolução
space: Confluence PT (Product Technology)
source: https://creditas.atlassian.net/wiki/spaces/PT/pages/5553061973/Arquitetura+para+Product+Loan
updated: 2026-09-15
---

# Product Loan — a plataforma unificada de originação

**É o principal projeto do Aurelio na Creditas.** Ele é o autor de todas as
páginas da árvore no Confluence (espaço `PT` — Product Technology), incluindo a
Visão Executiva, e é quem define os fundamentos arquiteturais que os times de
produto seguem.

**A tese em uma linha:** uma arquitetura única de originação para todos os
produtos de crédito com garantia, com variação por produto **só** onde regra,
integração ou política realmente diferem. Melhoria na plataforma beneficia todos
os produtos de uma vez; produto novo entra reaproveitando o que existe.

## Produtos cobertos — todos em produção

| Produto | Garantia |
|---|---|
| **AutoEquity** | veículo |
| **HomeEquity** | imóvel |
| **Consignado Trabalhador** | desconto em folha, via Dataprev |

Canais: app, web, WhatsApp e agente de IA — **multicanal por padrão, não por
adaptação**. As mesmas regras de negócio nos quatro.

## Os quatro princípios

- **Componentes reutilizáveis** — construímos uma vez, usamos em todos os produtos.
- **Parametrização** — adaptamos o que existe antes de construir algo novo.
- **Escalabilidade** — produto novo entra sem retrabalho na base.
- **Plataforma como produto** — cada capacidade tem um time dono, com compromisso
  de evolução e entrega.

Dois princípios transversais sustentam os quatro: **multicanalidade**,
**autosserviço** (o cliente avança sozinho, sem intervenção humana por etapa) e
**única fonte da verdade** (cada informação tem um único local de referência).

## `LoanApplication` — o centro de tudo

A entidade central. É a **foto exata da proposta num ponto do tempo**: estado,
steps e tudo que a operação precisa. Criada **antes de qualquer processo de
originação**, sem exigir autenticação do usuário, e gera o `LAP-UUID` — a
referência que amarra tudo o que vier depois.

Relaciona: `Participants` (via Persons), `Assets` (a garantia), `Offer`
(condições comerciais) e `BankAccount` (liquidação).

Status: `ONGOING` · `DISCARDED` · `DONE`. **Armadilha:** em evento Kafka e em doc
de serviço integrado o estado final aparece como `COMPLETED` — é o mesmo estado.
O valor canônico da API REST é `DONE`.

`productType` ativos: `AUTO_FIN`, `AUTO_REFIN` (esteira atual de auto equity),
`TOPUP_AUTO`, `AUTO_EQUITY` (**esteira nova**), `HOME_REFIN`, `TOPUP_HOME`,
`PAYROLL_DATAPREV`, `INSURANCE`, `AUTO_FIN_C2C`.

### A jornada, e por que ela varia sem mudar

```
authentication → offer → biometry → document → bank_account → contract_sign → completed
```

Nem todo produto tem todas as etapas, nem todo cliente percorre o mesmo caminho,
e o motor de risco aprova atalho (skip) conforme a política vigente. **O
funcionamento arquitetural é o mesmo em todos os casos** — a variação é de
política, não de arquitetura.

## O Orquestrador não expõe API, e isso é deliberado

O **LoanApplication Orchestrator** decide qual é a próxima step. E é a peça mais
fácil de entender errado:

- **Nenhum produto ou canal se integra a ele.** Ele não expõe API. Canal e
  produto falam **sempre** com o `LoanApplication`, que usa o Orchestrator por
  dentro. É isso que garante que os quatro canais sigam a mesma sequência.
- **Event-driven.** `LoanApplication` publica evento Kafka
  (`loan_application_created_v1`, `loan_application_updated_v4`,
  `step_created_v2`) → Orchestrator consome, aplica as regras → escreve de volta
  em `POST /loan-application/{id}/steps`.
- **Macro-workflow, nunca micro.** Ele decide "a próxima step é biometria
  facial"; **não** controla quantas tentativas de captura o cliente fez nem como
  a API do fornecedor foi chamada.
- **Infra: [Temporal](https://temporal.io/)** — retry automático, histórico
  auditável, tolerância a falha distribuída. UI local em `localhost:8233`.
- **Produto novo é um YAML, não código.** `src/main/resources/products/<produto>.yaml`
  com `loanApplicationProductType`; a app carrega o diretório inteiro no start.

Quem quer saber step atual, steps finalizadas ou histórico **pergunta ao
`LoanApplication`**, que persiste tudo.

### Os três tipos de step

| Tipo | Quem executa | Exemplo |
|---|---|---|
| 👤 **Usuário** | o cliente, pelo canal | biometria, envio de documento, aceite de oferta |
| 🤖 **Automática** | sistema, em background | análise de crédito, bureau, OCR, cálculo de taxa |
| 🏢 **Backoffice** | tripulante ou IA especializada | gray zone, exceção, revisão manual |

## Os microserviços da jornada

| Serviço | Responsabilidade única |
|---|---|
| **LoanApplication** | estado da proposta — fonte única da verdade do ciclo de vida |
| **LoanApplication Orchestrator** | decide a próxima step (event-driven, sem API) |
| **Persons** | identidade dos participantes (`PER-`) |
| **Asset** | a garantia — veículo ou imóvel, com valoração e elegibilidade |
| **Offer** (ex-**Pricing**) | taxa, prazo, parcela, valor liberado. **Renomeado** porque o resultado é uma proposta selecionável, não um cálculo de preço |
| **DecisionEngine** | política de risco — aprova, pendencia ou recusa, e define que etapa é obrigatória |
| **Trust** | biometria facial, análise documental, comprovação de renda — centralizado para nenhum produto reinventar validação de identidade |
| **Document** | **todo** arquivo da jornada |
| **Contract** | monta, envia para assinatura, coleta aceite, arquiva |
| **Inspection** | vistoria veicular / laudo de imóvel — pode mudar a valoração e a oferta final |
| **Authentication** | entrada na jornada — sessão e OTP de posse de canal |
| **Banking Payment** | valida conta, liquida débito existente (refin) e desembolsa |
| **Loan** | o empréstimo já ativo. **É a fronteira** entre originação e gestão de carteira |

### Document: o `LoanApplication` não referencia arquivo

Detalhe que se erra por intuição — **a LAP não tem nenhuma referência a
documento**. Para obter os arquivos de uma jornada, sempre se acessa o Document
filtrando por `LAP-`, `PER-` e `AST-`:

```
GET /?productName=AUTO_REFI&relation.with=LAP-<UUID>&relation.type=BELONGS_TO_LOAN_APPLICATION
```

Canal **não envia arquivo direto** para outro serviço: tudo passa pelo Document,
que armazena, versiona, indexa e associa. Trust, Contract e Inspection **não
carregam arquivo** — referenciam por `DOC-UUID`.

Filtrar só por `LAP-` numa operação com mais de um participante devolve documento
de **todos** eles; para uma pessoa só, some `PER-` ao filtro.

## External IDs — `<PREFIXO>-<UUIDv4>`

Chave de referência entre serviços e domínios, exposta em API, evento e log.
**Nunca é a PK interna do banco** — PK vaza volume, cardinalidade e permite
enumeração, e acopla contrato externo ao modelo físico. O prefixo diz de cara
**qual serviço é o dono** daquela entidade, o que resolve ambiguidade de
integração e encurta troubleshooting.

| Prefixo | Dono |
|---|---|
| `LAP-` | LoanApplication |
| `PER-` | Person |
| `AST-` | Asset |
| `DOC-` | Document |
| `LOA-` | Loan |
| `BIO-` | Trust (biometria) |
| `DOM-` | Trust (documentoscopia) |

Regras: obrigatório entre serviços; **imutável**; **nunca reutilizado**, mesmo se
o serviço for descontinuado; **sem semântica de negócio** no sufixo; validado por
prefixo conhecido + UUID canônico. Cada serviço mantém o mapa `platformId` →
PK interna. Prefixo novo passa por governança (ADR/RFC) — o catálogo é a fonte da
verdade.

## Catálogo de tarefas

Cada tarefa orquestrável ganha uma página, a partir de um `TEMPLATE` que ele
escreveu. A tese do template: **documentar decisão, não implementação** — por que
existe, quando entra, do que depende, o que bloqueia, quem decide, quem executa.
Nível 1 cabe em 5 minutos; nível 2 só para tarefa crítica (bloqueia contrato,
gravame, funding ou compliance); nível 3 é opcional. Saídas canônicas:
`approved` · `rejected` · `gray_zone` · `skipped`.

Catalogada até agora: **`BACEN_AUTH`** — autorização para consultar histórico de
crédito no Banco Central. Automática, dispara no evento `BACEN_AUTH:PENDING`,
bloqueia a análise de crédito, depende de Person, LoanApplication e Acquisition
(que precisa ter avisado o cliente com texto visível). Serviço:
`Creditas/bacen-auths`.

## Estado atual

**Consolidado:** os três produtos em produção na plataforma unificada; jornada
multicanal em app, web e WhatsApp; motor de decisão com personalização por
perfil; contratação 100% digital com assinatura eletrônica.

**Em evolução:** canal de agente de IA para contratação assistida; consolidação
de componentes de interface entre produtos (redução de duplicidade); ampliação da
cobertura do autosserviço.

## Onde está a documentação

Confluence, espaço `PT` (Product Technology), sob
[Arquitetura para Product Loan](https://creditas.atlassian.net/wiki/spaces/PT/pages/5553061973/Arquitetura+para+Product+Loan):

| Página | ID |
|---|---|
| Visão Executiva da Arquitetura (para liderança) | `5885984770` |
| Conceitos Fundamentais Básicos | `5553848322` |
| Microserviços da Jornada | `5552898112` |
| ├ Loan Application | `5553717253` |
| ├ LoanApplication Orchestrator | `5550604439` |
| └ Document | `5565546546` |
| Catálogo de Identificadores (External IDs) | `5552898119` |
| Tarefas (`TEMPLATE`, `BACEN AUTH`) | `5601099843` |

**Fonte que não está no Confluence:** o sumário da página raiz aponta para
`~/projects/architecture-visualization/docs/architecture-loan-product/` — sete
markdowns locais (escopo, canais, widgets, fluxo de API, jornada ponta a ponta,
matriz de variação, microserviços) e os guias de consumo de cada serviço. Os
links do Confluence são `file+.vscode-resource` — **quebrados para qualquer
outra pessoa**. API viva em `creditas.dev/catalog`.

Há ainda um embed "Customer Journey — Visão Geral" sob Microserviços da Jornada
(`5819170913`), que o conector não devolve como página.
