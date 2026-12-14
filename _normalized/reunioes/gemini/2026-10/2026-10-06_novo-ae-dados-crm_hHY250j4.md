---
title: Novo AE <> Dados & CRM
date: 2026-10-06
datetime_madrid: "2026-10-06 22:45"
datetime_brt: "2026-10-06 17:45"
source: gemini-meet-notes
drive_id: 1Mumsxp55xMOgjCALVXCMCdCjpEk0hN0V2oIhHY250j4
drive_url: null
owner: null
language: null
guests: [Alexandre Keller Albalustro, Ana Peres, Aurelio Saraiva, Beatriz Sanches Da Silva, Daniel Cosceli, Daniely Luz Santos, Felipe Bergamin, Felipe Garcia De Oliveira, Felipe Lopes Cuore, Guilherme Mello Santos, Ingrid Daniel, Leonardo Sciola, Leonardo Vance, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Marcos Ferreira, Matheus Andrade, Paula Carolina Silva, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Vilka Beckler, Vinicius Gomes Felipe, Weverton De Souza Cruz]
absent: [Carolina Gancev, Damares Gois, Fabricio D'Morison Da Silva Marinho, Guilherme Dekker, Max Barroso, Raul Sobota, Rodrigo Silva De Carvalho, Victor Valar, Yasmin Alves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-06_novo-ae-dados-crm/gemini-hHY250j4.md
raw_id: reu-2026-10-06-novo-ae-dados-crm
---

# Novo AE <> Dados & CRM

## Resumo

Apresentação da nova arquitetura e discussão de métricas com definição de fóruns.

**Apresentação da Nova Arquitetura**
Equipes estabeleceram a meta de operar na Nova Arquitetura até o final do ano.

**Mapeamento de Tarefas e Dados**
Necessidade de rastrear status, motivos de pendência e tempos de execução por analista.

**Ampliação de Fóruns de Alinhamento**
Decisão de programar fóruns adicionais com Analytics e Risco para mapear escopo.

## Detalhes

- **Apresentação da Nova Arquitetura e Objetivo de Dados**: Leonardo Sciola e Weverton De Souza Cruz apresentaram o problema de garantir a disponibilidade de dados para os times gerenciarem a esteira e a carteira, estabelecendo a meta de que todas as equipes estejam operando na Nova Arquitetura até o final do ano. Weverton De Souza Cruz atuou como o gerente de dados de originação, crédito e marketing, detalhando que a equipe criou um canal no Slack para listar e mapear os dados existentes ou criar novos produtos de dados conforme a necessidade.
  - **Mapeamento de Status e Descartes de Tarefas na Formalização**: Felipe Lopes Cuore abordou o problema da falta de visibilidade granular nas tarefas da nova arquitetura, argumentando que a operação e o time de risco precisam do status detalhado de cada tarefa (incluindo aprovações, pendências e descartes por documentação ou cliente) para calcular indicadores de conversão. Leonardo Sciola corroborou a necessidade de rastrear datas de abertura e conclusão para gerenciar o tempo e a carteira, consolidando o consenso de que todos os dados úteis para futuros indicadores devem ser mapeados.
  - **Registro de Motivos de Pendência e Contratos Emitidos**: Felipe Lopes Cuore especificou a necessidade de incluir colunas na query para retornar os motivos específicos selecionados no back-office durante pendências e descartes, além de solicitar uma base detalhada de contratos pagos e de contratos emitidos aguardando assinatura. O pedido foi direcionado para que a equipe de dados viabilize esses dados, permitindo que o time comercial atue na cadência para entender a falta de assinatura dos clientes.
  - **Rastreamento de Tempos e Identificação de Analistas por Tarefa**: Felipe Lopes Cuore e Leonardo Sciola discutiram o problema do controle de tempo nas tarefas, definindo que a equipe de dados precisa registrar marcos temporais de criação da tarefa, momento em que o analista inicia a execução ao clicar na tarefa, e a respectiva conclusão. Adicionalmente, Felipe Lopes Cuore solicitou o registro do nome e e-mail do analista executores para mensurar o tempo despendido por pessoa e subsidiar análises de dimensionamento de quadro de pessoal.
  - **Diferenciação de Tratativas entre Analistas e Agentes de Inteligência Artificial**: Felipe Lopes Cuore apontou a necessidade de diferenciar no sistema as tratativas executadas por analistas humanos daquelas realizadas por agentes de inteligência artificial. A solicitação visa permitir que a operação metrifique qual percentual da esteira é processado via inteligência artificial em comparação ao encaminhado para a mesa de atendimento humano.
  - **Segmentação por Tipos de Lead, Canais e Isenções de Tarefas**: Felipe Lopes Cuore destacou a necessidade de segmentar os dados por tipo de lead (como top-up e empréstimo novo), canais de entrada (parcerias, diretos e indiretos) e distinguir tarefas aprovadas automaticamente por regras de motor de risco daquelas aprovadas manualmente por analistas. O consenso estabeleceu que essas métricas auxiliam no acompanhamento detalhado do funil e do controle de originação.
  - **Monitoramento de SLA Ponta a Ponta**: Felipe Lopes Cuore e Leonardo Sciola alinharam a necessidade de registrar o tempo de permanência do lead desde a criação inicial até o desembolso final ao cliente. A tratativa prevê a geração de eventos para cada etapa percorrida na esteira, viabilizando o monitoramento do acordo de nível de serviço ponta a ponta.
  - **Integração de Leads de API de Parcerias na Nova Arquitetura**: Leonardo Vance levantou o problema da ausência de leads da API de parcerias na Nova Arquitetura e a urgência em adaptar esses eventos conforme o volume de leads aumenta. O alinhamento foi direcionado para acompanhar os lançamentos por meio de reuniões dedicadas e canais de comunicação específicos no Slack.
  - **Disponibilidade de Dados em Tempo Real (D-Zero) versus D-Menos-Um**: Leonardo Sciola e Guilherme Mello Santos discutiram o problema da latência de dados, apontando que a maioria das informações consome D-menos-um, enquanto o comercial e o marketing exigem dados em tempo real (D-zero) para disparos rápidos a clientes descartados e para a gestão instantânea de filas nas operações de formalização, crédito e comercial.
  - **Ampliação do Fórum de Alinhamento com Analytics, Business Partners e Risco**: Felipe Lopes Cuore e Leonardo Sciola decidiram programar fóruns adicionais e incluir representantes focais das áreas de Analytics, Business Partners de formalização, crédito e comercial, e do time de risco. O objetivo é mapear o escopo completo de 360 graus das necessidades de dados dessas áreas e validar com a equipe técnica o que pode ser entregue em tempo real ou sob demanda de desenvolvimento.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=UuRUUQEx5uzXhTwAN1XtDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
