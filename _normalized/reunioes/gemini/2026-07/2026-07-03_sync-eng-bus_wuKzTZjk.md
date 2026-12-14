---
title: Sync Eng BUs
date: 2026-07-03
datetime_madrid: "2026-07-03 21:57"
datetime_brt: "2026-07-03 16:57"
source: gemini-meet-notes
drive_id: 1OjHIfMFjrh1WxwSh3JZp5zm5WFtoL0HvXaJwuKzTZjk
drive_url: "https://docs.google.com/document/d/1OjHIfMFjrh1WxwSh3JZp5zm5WFtoL0HvXaJwuKzTZjk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Maçan, Henrique Luiz Sousa, Jonattas Pedroso, Leandro Varella Tocachelis, Rafael Poltronieri Xavier Borges, Renan Santos, Ronaldo Dias, Thyago Ranzula Nemeth]
absent: [Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-03_sync-eng-bus/gemini-wuKzTZjk.md
raw_id: reu-2026-07-03-sync-eng-bus
---

# Sync Eng BUs

## Resumo

Reunião abordou gargalos operacionais na arquitetura AutoEquity e inovações técnicas com foco na escalabilidade da plataforma.

**Eficiência e Arquitetura AutoEquity**
Implementação do Microservice ToolKit minimiza dependências externas durante aprovações. Nova arquitetura visa reduzir peso operacional até 2026.

**Iniciativa Pressure Test**
Utilização do Produto DAM valida o orquestrador via biblioteca Hypothesis. O objetivo é garantir robustez diante de múltiplas bifurcações operacionais.

**Estratégia e Operações**
Integração futura de IA nas unidades de negócio garante autonomia. Incidentes no backoffice foram resolvidos mediante reinicialização da aplicação.

## Detalhes

- **Desafios com Aprovações de Princípios e Distintos**: Eduardo Maçan e Ronaldo Dias discutiram os gargalos enfrentados na aprovação de processos devido à ausência de engenheiros de nível "principal" e "distinguished" que estavam de férias. Como solução parcial, Ronaldo Dias mencionou que foi implementada uma alteração no Microservice ToolKit, permitindo que cada pessoa aprove sua própria estrutura, minimizando dependências externas.
  - **Progresso da Nova Arquitetura de AutoEquity**: Eduardo Maçan detalhou os avanços na nova arquitetura de AutoEquity, afirmando que a formalização no portal de operações está próxima de cobrir todas as necessidades até o momento do contrato. Ronaldo Dias pontuou que, apesar do progresso, ainda existem "zonas cinzentas" na política de contratos que exigem atenção, embora o processo de assinatura em si seja automático.
  - **Divergências de UF e Transferência de Garantia**: Foi debatido o impacto operacional de casos como a divergência de Unidade Federativa (UF) no cadastro do cliente e a transferência de garantia. Ronaldo Dias observou que esses casos, embora não sejam raros, exigem ações específicas dos clientes, como a transferência do veículo ou alteração de endereço, para resolução.
  - **Visão Estratégica e Transição de Arquitetura**: Eduardo Maçan explicou que a atual estrutura de nova arquitetura e o modelo de "Cateló" são temporários, com o objetivo de reduzir o peso operacional até 2026. A expectativa é que, em 2027, a organização alcance um modelo de "business as usual", com um planejamento estratégico a ser discutido em um encontro de liderança agendado para o final de agosto.
  - **Modelo Operacional da AI Factory**: Houve uma discussão sobre a escalabilidade da AI Factory. Eduardo Maçan e Ronaldo Dias concordaram que, embora a estrutura atual seja necessária para aprender e construir uma base, o modelo ideal a longo prazo envolve incorporar o conhecimento de IA dentro das próprias Unidades de Negócio (BUs) para garantir autonomia e escalabilidade.
  - **Conceito do Teste de Pressão (Pressure Test)**: Eduardo Maçan e Ronaldo Dias apresentaram a iniciativa de "Pressure Test" para o orquestrador de AutoEquity. O objetivo é utilizar um produto fictício, denominado "Produto DAM", para simular conversas não lineares e validar o comportamento do orquestrador sem gerar efeitos colaterais em outros produtos.
  - **Metodologia Técnica do Teste de Pressão**: Ronaldo Dias detalhou que a implementação utiliza a biblioteca "Hypothesis" em Python, que permite determinar uma variedade de entradas e validar resultados baseados em propriedades. Essa abordagem visa estressar aspectos funcionais e a modelagem do orquestrador, e não a capacidade de infraestrutura.
  - **Roadmap e Próximos Passos do Teste de Pressão**: Ronaldo Dias informou que o fluxo linear já está em fase de revisão de código, com previsão de conclusão. As próximas etapas incluem o desenvolvimento do fluxo de "decisões assistidas" (com meta para 31 de julho) e o fluxo de "alteração de dados", este último ainda sem data definida devido a dependências de outros projetos do trimestre.
  - **Complexidade de Refluxos Operacionais**: Ronaldo Dias apresentou um levantamento que categorizou mais de 80 motivos para refluxos de formalização e crédito. Esta complexidade justifica a implementação do Teste de Pressão para garantir que o orquestrador consiga lidar com todas as bifurcações e cenários adversos de forma automatizada.
  - **Continuidade Técnica e Handovers**: Ronaldo Dias assegurou que, durante suas férias, foi realizado um handover técnico para Vinícius e Gustavo. Há planos para retomar o tema na semana seguinte e, após a conclusão dos testes, apresentar artefatos visuais dos resultados para o restante da equipe.
  - **Resolução de Incidente (BOP) no Backoffice**: Ronaldo Dias reportou sobre um incidente ocorrido no backoffice e nos serviços de autorização, que causou lentidão em algumas requisições. A equipe, após investigar, identificou que a aplicação estava em um estado inconsistente e conseguiu restabelecer o serviço após um reinício.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=upfrUYrIFJT5hYh5UE_TDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
