---
title: Refluxos no Orquestrador
date: 2026-06-17
datetime_madrid: "2026-06-17 15:11"
datetime_brt: "2026-06-17 10:11"
source: gemini-meet-notes
drive_id: 1wkDXkYSEP7Y70OotxOlp8FXnisrjqhKceaFVdbk8rYs
drive_url: "https://docs.google.com/document/d/1wkDXkYSEP7Y70OotxOlp8FXnisrjqhKceaFVdbk8rYs/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Lucas Souza, Marcelo Rodrigues (Marcelinho), Renan Santos, Renato Filippelli, Ronaldo Dias]
absent: [Tatiana Nogueira]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-17_refluxos-no-orquestrador/gemini-Vdbk8rYs.md
raw_id: reu-2026-06-17-refluxos-no-orquestrador
---

# Refluxos no Orquestrador

## Resumo

A reunião definiu estratégias de testes em produção e fluxos de autosserviço com otimizações operacionais.

**Estratégia de testes implementada**
Foi decidido criar um produto de teste em produção para validar fluxos sem comprometer métricas de negócio. A modelagem do produto será exclusiva para isolar experimentações e garantir a integridade do ambiente.

**Otimização de fluxos operacionais**
Discussões focaram na estruturação de fluxos de refluxo e na uniformização de motivos de pendência entre equipes. A equipe planeja reduzir a dependência de planilhas externas através de ferramentas administrativas próprias.

**Papel do comercial definido**
O modelo de autosserviço será priorizado para os clientes. O time comercial atuará apenas como suporte em casos críticos, sem a criação de novas tarefas formais para cada intervenção.

## Detalhes

- **Estratégia de Teste de Produto em Produção**: Marcelo Rodrigues (Marcelinho) propôs a criação de um produto específico em produção para realizar testes de refluxo, permitindo que a equipe valide o fluxo de ponta a ponta sem comprometer as métricas de negócio, mantendo o produto configurado apenas para ambiente de \*stage\*. Aurélio Saraiva validou a sugestão, propondo o nome "Damy" para o produto de teste, seguindo nomenclaturas padrão da indústria, e confirmando que o item deve permanecer em produção para viabilizar testes integrados.
  - **Status de Contratos e Desempenho do Funil**: Ronaldo Dias informou o fechamento de mais um contrato e relatou que sete clientes chegaram à etapa de "proposal choice" entre ontem e hoje, sendo que dois completaram o processo, um assinou o contrato e o outro seguiu para a formalização, indicando que o fluxo atual está funcional.
  - **Modelagem do Produto de Teste**: Marcelo Rodrigues (Marcelinho) e Aurélio Saraiva confirmaram que a modelagem para o produto de teste será separada e exclusiva, permitindo a execução de baterias de testes massivos e experimentações sem interferir na configuração dos demais produtos.
  - **Estratégia de Registro de Reuniões**: Os participantes discutiram a transição para a gravação de vídeos em reuniões em vez de apenas anotações textuais, visando materializar melhor as explicações e apresentações. Renato Filippelli sugeriu testar a funcionalidade de capturas de tela ou gravação de apresentações via Gemini para otimizar o registro de insights.
  - **Estruturação do Fluxo de Refluxo**: Marcelo Rodrigues (Marcelinho), Renato Filippelli e Erika Miwa Takahama discutiram a implementação de um campo adicional no evento do \*step\* para identificar o tipo de refluxo (interno, externo ou rejeitado). Essa abordagem permitirá que o orquestrador direcione o fluxo corretamente sem a necessidade de manter regras de negócio rígidas internamente.
  - **Definição da Planilha de Motivos de Pendência**: Erika Miwa Takahama apresentou a planilha correta de mapeamento de motivos de pendência, validada com a equipe de formalização, que contém os motivos por componentes (ex: residência, biometria). A equipe esclareceu que a coluna "prioridade" presente no arquivo destina-se apenas ao time de risco.
  - **Necessidade de Material de Apoio para Analistas**: Aurélio Saraiva e Erika Miwa Takahama debateram a necessidade de incluir textos de suporte para os motivos de pendência. Erika Miwa Takahama argumentou que a equipe de formalização já está familiarizada com os motivos via \*dropdown\*, tornando descrições detalhadas desnecessárias no momento, mas comprometeu-se a verificar a existência de material de treinamento interno.
  - **Gestão de Listas de Motivos de Descarte**: Aurélio Saraiva e Ronaldo Dias destacaram a necessidade de criar um módulo administrativo (\*CRUD\*) para que a operação tenha autonomia para gerenciar e editar os motivos de descarte, reduzindo a dependência de planilhas externas para a gestão das regras de negócio.
  - **Uniformização da Árvore de Motivos**: Ronaldo Dias enfatizou a importância de garantir que a nova árvore de motivos esteja uniformizada entre as equipes e que seja realizado um treinamento adequado, visto que os colaboradores estão acostumados com o modelo atual de descarte.
  - **Classificação de Tipos de Rejeição**: Renato Filippelli e Erika Miwa Takahama alinharam a necessidade de incluir a classificação das pendências (se destinadas ao cliente, se internas ou se são rejeições da operação) na estrutura do fluxo, com Erika Miwa Takahama comprometendo-se a ajustar a planilha para incluir essa especificação.
  - **Alinhamento de Planilhas e Mapeamento de Ações**: Renan Santos, Erika Miwa Takahama e Aurélio Saraiva discutiram a existência de uma planilha desatualizada com ações duplicadas ou confusas. Renan Santos alertou sobre a necessidade de definir como o orquestrador decidirá entre múltiplas ações possíveis para um mesmo problema de fluxo.
  - **Atuação do Comercial no Fluxo de Autosserviço**: Aurélio Saraiva e Renan Santos discutiram que, embora o foco seja o autosserviço, o time comercial poderá atuar ponta a ponta na jornada do cliente, intervindo caso o cliente não consiga resolver um problema por conta própria, sem a necessidade imediata de criar tarefas formais específicas para o comercial.
  - **Isolamento de Fluxos por Produto**: Marcelo Rodrigues (Marcelinho) e Aurélio Saraiva reforçaram que cada produto deve ter sua própria modelagem e isolamento para evitar que problemas específicos (ex: falta de documentação) impactem o orquestrador de forma incorreta, mantendo o fluxo determinístico por produto.
  - **Complexidade de Tarefas Internas e Direcionamento**: Renan Santos e Marcelo Rodrigues (Marcelinho) abordaram o desafio de tarefas internas onde o resultado de uma atividade gera uma nova demanda para outra equipe. A equipe reconheceu este ponto como uma preocupação futura, para garantir clareza no mapeamento de tarefas e evitar confusão operacional.
  - **Papel do Comercial vs. Autosserviço**: Renan Santos e Ronaldo Dias discutiram que, estrategicamente, o comercial deve fomentar o uso do autosserviço, intervindo apenas quando necessário. Para casos críticos onde o autosserviço não é possível, Ronaldo Dias sugeriu a criação de uma tarefa comercial única como medida transitória.
  - **Fluxos de Análise de Crédito e Vistoria**: Ronaldo Dias e Renan Santos abordaram o fluxo de vistoria, no qual a necessidade de reprificar a garantia pode desencadear uma nova análise de crédito. Este processo pode ser automatizado pelo motor de crédito ou, em casos de zona cinzenta, resultar em uma tarefa humana para revisão.
  - **Alinhamento Final sobre Autosserviço**: Os participantes concluíram que o fluxo de refluxo externo é viável no modelo atual, mantendo o foco no autosserviço. Erika Miwa Takahama e Renan Santos confirmaram que investigarão a origem da planilha desatualizada para finalizar o mapeamento correto dos motivos e encerrar as dúvidas remanescentes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8QqgB_es3NcIJCRhvfrEDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
