---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-05-19
datetime_madrid: "2026-05-19 16:22"
datetime_brt: "2026-05-19 11:22"
source: gemini-meet-notes
drive_id: 19i3glDiA0taeW9UQJ9CN2LSiPw4ZiVwG1Dvew9QkXAw
drive_url: "https://docs.google.com/document/d/19i3glDiA0taeW9UQJ9CN2LSiPw4ZiVwG1Dvew9QkXAw/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda]
absent: [Eduardo Alves Leonardo, Ronaldo Dias, Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-19_daily-cj-tools-backoffice-platform-squad/gemini-ew9QkXAw.md
raw_id: reu-2026-05-19-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de alinhamento sobre status do projeto Greencare, arquitetura de eventos e organização de épicos existentes.

**Status do projeto Greencare**
Conclusão de 4 microfrontends e avanço na funcionalidade da interface do backoffice. Correções pendentes estão em fase final de validação.

**Arquitetura e métricas Segment**
Discussão sobre estruturação de eventos via Segment para monorepos. Necessidade de suporte de infraestrutura para garantir a separação correta de dados.

**Organização de iniciativas**
Reutilização do épico 261 para centralizar novas tarefas do portal de operações. A estratégia visa consolidar o trabalho em vez de criar novas estruturas.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Status da equipe**: Andre Da Silva Cardoso e Erika Miwa Takahama notaram a ausência de Eduardo e Túlio na reunião. Andre Da Silva Cardoso informou que Eduardo completou suas tarefas, incluindo a análise de testes, e que o trabalho de revisão está com Ana e Kauan Takeda.
  - **Atualização do projeto Greencare**: Naionara Ramos De Maceda relatou a conclusão de quatro microfrontends no Greencare, deixando a interface do backoffice quase totalmente funcional. Naionara Ramos De Maceda está finalizando a correção de um bug antes de realizar o envio do código (Pull Request) e mencionou que possui correções prontas para outros itens que planeja subir ainda hoje.
  - **Status de desenvolvimento e métricas**: Kauan Takeda atualizou sobre os ajustes realizados nos itens disponíveis e esclareceu que aguardará Eduardo para refinar itens dependentes de seu trabalho. Kauan Takeda iniciou um estudo (spike) sobre a implementação de métricas, investigando o uso de um canal de eventos para realizar o rastreamento.
  - **Configuração de eventos e arquitetura**: Andre Da Silva Cardoso e Kauan Takeda debateram a estrutura de rastreamento de eventos no Segment, considerando as especificidades do projeto para o México e a necessidade de diferenciar aplicações e unidades de negócio em um monorepo. Eles discutiram a necessidade de solicitar suporte de infraestrutura para garantir que a separação dos dados seja feita corretamente no Segment.
  - **Integração com CJ Tools Widgets**: Erika Miwa Takahama e Kauan Takeda discutiram o uso do repositório CJ Tools Widgets, questionando se há relação com o backoffice e se essa estrutura deve ser adotada pela equipe. Naionara Ramos De Maceda e Erika Miwa Takahama observaram que o repositório é gerenciado por outra frente de trabalho, a Orchestration Laps, e que não há clareza sobre uma possível conexão técnica com o backoffice da tribo.
  - **Mapeamento de eventos e validação técnica**: Erika Miwa Takahama e Kauan Takeda planejaram validar com Renan San se a forma de envio de eventos para o Segment deve seguir o padrão utilizado em projetos como Auto Equity, que emprega estruturas de "Page View" e "Formed". Erika Miwa Takahama se dispôs a mapear os eventos do portal de operações seguindo essas diretrizes, aguardando a confirmação sobre o método de implementação.
  - **Organização de iniciativas no sistema**: Erika Miwa Takahama e Kauan Takeda discutiram a organização de tarefas para a criação de um card na home do portal de operações. Eles decidiram que Erika Miwa Takahama irá reutilizar um épico já existente, identificado como 261, que estava em estado de "discovery", para agrupar as novas tarefas em vez de criar uma nova estrutura.
  - **Reunião de alinhamento sobre busca de propostas**: Andre Da Silva Cardoso reforçou a necessidade de suporte da equipe para uma reunião agendada para a tarde do dia seguinte. Erika Miwa Takahama contextualizou que a pauta da reunião será a busca de propostas e o histórico da LEP, sem previsão inicial de abordar decisões assistidas.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-EPD-Bs4mvh_RuA_jXGDDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
