---
title: "[Orchestration] Refinamento Técnico"
date: 2026-12-09
datetime_madrid: "2026-12-09 19:00"
datetime_brt: "2026-12-09 15:00"
source: gemini-meet-notes
drive_id: 1eXOlB8NRRzpF9lcEWon5Nmjy1lMYtnr-bjo7GdBuZI4
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Leonardo Willers Alves Pinto, Marcelo Rodrigues (Marcelinho), Mariana Munari, Mateus Alcova, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-09_orchestration-refinamento-tecnico/gemini-7GdBuZI4.md
raw_id: reu-2026-12-09-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

Revisão de crédito e rollout discutidos com ajustes definidos para o primeiro trimestre.

**Bloqueio de Reanálise de Crédito**
Implementação atual impede a mesa de efetuar recusas se houver crédito aprovado anteriormente. Correção na lógica de idempotência permitirá sobrescrever dados e recusar conforme necessário.

**Metricas e Rollout**
Rollout avançará para 10 por cento no dia seguinte e 30 por cento na terça feira. Decisão conjunta determinou prosseguir com ajustes em vez de pausar o processo.

**Planejamento do Primeiro Trimestre**
Diretrizes priorizam conclusão de funcionalidades pendentes e estímulo ao autoserviço via web. Unificação de workflows de pessoa consolidará as iniciativas no planejamento de janeiro.

## Detalhes

**Bloqueio de Recusa na Reanálise de Crédito**: Gustavo Bertolino relata que no novo fluxo de reanálise de crédito, caso o lead seja aprovado automaticamente mas encaminhado para a mesa de crédito, a implementação atual impede a mesa de efetuar a recusa se houver um crédito aprovado anteriormente. O problema decorre de regras na low application que bloqueiam recusas e desabilitam limitadores e dívida BASSEM, gerando erro 409 que se traduz em erro 500 no backoffice. Como solução, Gustavo Bertolino ajustará a lógica de idempotência para verificar o identificador da análise (ANID) no low application, permitindo que novas reanálises permitam sobrescrever dados, aprovar ou recusar conforme necessário.

-----

**Restrições de Edição e BFF na Tela de Backoffice**: Gustavo Bertolino observa que a interface de backoffice não disponibiliza a opção para modificar limitadores ou salvar novos dados nesse cenário. Discute-se se o comportamento resulta de restrições de permissão ou de bloqueios impostos pelo BFF e pelo backend. Renan Santos orienta a checagem direta do código para validar a restrição, e o time conclui que o BFF e o backend bloqueiam alterações quando há uma análise de crédito aprovada, exigindo correção na regra de código.

-----

**Métricas e Cronograma de Rollout**: Tatiana Nogueira conduz a avaliação do andamento do rollout, propondo elevar o percentual para 10% no dia seguinte e para 30% na terça-feira. Os principais entraves técnicos levantados envolvem a edição de renda, a aprovação de tickets altos e o bloqueio de reanálise na mesa de crédito. Embora Tatiana Nogueira considere pausar temporariamente frentes adicionais, Renan Santos argumenta que interromper o processo agora geraria erros operacionais no fluxo em andamento, motivando a decisão conjunta de prosseguir com a finalização dos ajustes atuais.

-----

**Fluxo de Assinatura de Contrato com Garantidor**: O time discute a experiência de assinatura de contratos envolvendo o solicitante e o garantidor. O solicitante assina diretamente na interface web, enquanto o garantidor recebe um link automático via Clicksign. Marcelo Rodrigues (Marcelinho) aponta que a ausência de um campo específico para o garantidor na interface de tarefas do backoffice pode dificultar o rastreio do status de assinatura. Para mitigar o problema, o grupo combinará um alinhamento prévio com a equipe de contratos na próxima segunda-feira para validar o comportamento e a visibilidade dos fluxos.

-----

**Planejamento do Roadmap para o Primeiro Trimestre**: Tatiana Nogueira apresenta a proposta de planejamento estratégico para o primeiro trimestre da squad de orquestração. As diretrizes priorizam a conclusão das funcionalidades pendentes, a migração de PQ transferida para janeiro, e o estímulo ao autoserviço via web para fluxos como IQ garantidor e licenciamento, com o objetivo de reduzir custos e dependência de atendimento humano. Mateus Alcova sugere otimizações de performance com a adoção de um novo design system nos widgets, enquanto Marcelo Rodrigues (Marcelinho) reforça a necessidade de unificar os workflows de pessoa, consolidando as iniciativas no planejamento de janeiro.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=OSLSzSpNHGUXVaE31RcZDxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
