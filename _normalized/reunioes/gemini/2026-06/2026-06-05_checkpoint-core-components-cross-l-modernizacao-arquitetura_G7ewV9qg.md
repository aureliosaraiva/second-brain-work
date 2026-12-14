---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-06-05
datetime_madrid: "2026-06-05 17:00"
datetime_brt: "2026-06-05 12:00"
source: gemini-meet-notes
drive_id: 1Y2El3fz-bGVoEsyCO2yXlSPTzzmNk_lwSDgG7ewV9qg
drive_url: "https://docs.google.com/document/d/1Y2El3fz-bGVoEsyCO2yXlSPTzzmNk_lwSDgG7ewV9qg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, André Paz, Aurelio Saraiva, Daniel Gonçalves, Eduardo Maçan, Erika Miwa Takahama, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marina Prevot, Max Barroso, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas, Yasmin Alves]
absent: [Chinnon Santos, Daniely Luz Santos, Eduardo Costa, Flávio Costa Schechter, Gabriela Marques, Marcelo Rodrigues (Marcelinho), Maria Moreira, Miriam Komatsu, Paluan Batista Zamproni, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-05_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-G7ewV9qg.md
raw_id: reu-2026-06-05-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Reunião definiu arquitetura técnica e prazos do cronograma trimestral para alinhar entregas da equipe.

**Planejamento e Alinhamento Trimestral**
Definições de cronogramas e datas foram estabelecidas para melhorar o alinhamento das entregas no terceiro trimestre. A complexidade do perfil garantidor exigirá propostas técnicas adicionais.

**Decisões de Arquitetura Técnica**
A descontinuação do componente Bassen Alfs foi decidida por falta de utilidade na arquitetura atual. A validação de orquestração ocorrerá no ambiente de staging para garantir a funcionalidade.

**Inovação e Processos Operacionais**
Resultados positivos com extração de dados via reconhecimento óptico de caracteres foram apresentados para análise de viabilidade. Problemas técnicos com iframe exigirão alternativas caso a solução não ocorra.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Alinhamento Inicial da Agenda**: A reunião foi iniciada por Tatiana Nogueira, que pontuou a necessidade de revisar os convites de agenda, visto que participantes essenciais estavam marcados como opcionais, dificultando o alinhamento das pautas.
  - **Definição de Datas para o Terceiro Trimestre**: Aurélio Saraiva destacou a importância de estabelecer datas acordadas para as próximas entregas do trimestre, argumentando que a falta de prazos claros leva ao desperdício de tempo e à indefinição de escopo, citando como exemplo positivo o perfil Ouro, onde prazos foram usados como referência para ajustes de escopo. Tatiana Nogueira confirmou que o objetivo é expandir o público elegível ao longo do terceiro trimestre.
  - **Jornada do Perfil Garantidor**: Foi discutida a complexidade da jornada do garantidor, que representa cerca de 5% a 6% do público. Surgiu um debate sobre a necessidade de validação manual via equipe comercial versus automação total, considerando que o processo atual de verificação é feito manualmente e há um risco de fraude. Ronaldo Dias sugeriu questionar a equipe de fraude sobre a eficácia da verificação atual, enquanto Renan Santos ressaltou a importância de confirmar o consentimento do garantidor para alienar o veículo. A conclusão preliminar foi avaliar o esforço de criar uma jornada automatizada versus manter o processo manual intermediado pelo comercial para este público específico, com o compromisso de Tatiana Nogueira desenhar propostas para discussão técnica.
  - **Descontinuação do Bassen Alfs**: Ficou decidido que o componente Bassen Alfs não será adaptado para a nova arquitetura, pois não está atuando como componente na arquitetura atual e não faz sentido manter o acoplamento, sendo preferível orquestrar chamadas de pontos específicos. O componente poderá deixar de existir no futuro.
  - **Atualizações do Roadmap e Pendências**: Foram discutidos itens pendentes no roadmap, incluindo a expansão do público elegível e o impacto na originação, com Lucas Satiro pontuando foco atual em erros técnicos e sem data definida. Outras áreas como Data, Martech e AI Factory ainda necessitam de detalhamento de datas.
  - **Testes em Ambiente de Stage**: André Da Silva Cardoso alertou que, embora o orquestrador tenha sido desenvolvido, não foram realizados testes ponta a ponta, sendo necessário criar componentes fictícios para validar a fila e o cancelamento. Ficou decidido centralizar esse teste no ambiente de \*staging\* para garantir que a orquestração funcione corretamente antes de integrar todos os componentes.
  - **Resultados de OCR e Extração de Dados**: Guilherme Malinski apresentou resultados positivos de um \*back test\* com OCR para extração de dados de residência e renda, inclusive de extratos de motoristas de aplicativo. Foi acordada uma apresentação desses resultados na semana seguinte para o time de formalização avaliar a viabilidade de implementação e os custos por volume. Também será avaliado o uso do OCR já implementado na AI Factory como alternativa aos fornecedores externos.
  - **Backlog do CJ Tools**: André Da Silva Cardoso pontuou três pontos principais para discussão na semana seguinte: permissionamento, carterização e edição de dados. Tatiana Nogueira enfatizou que, enquanto não houver uma solução de autoatendimento, a edição de dados deve ser tratada pelo \*backoffice\*, e que é importante mensurar a taxa de falha por este motivo.
  - **Bloqueio no componente de Vistoria**: Lucas Satiro informou um impedimento técnico onde o link do fornecedor de vistoria não tem permissão para abrir dentro de um \*iframe\*. Foi estabelecido que, se não houver solução do fornecedor até o início da próxima semana, a equipe implementará uma alternativa, como abrir a vistoria em uma nova aba e retornar para a experiência principal após a conclusão.
  - **Prazo para Atualização do Cronograma**: Tatiana Nogueira reforçou que o roadmap deve ser atualizado por todos os responsáveis até o final do dia da próxima quinta-feira, para garantir que as datas reflitam a realidade e permitam uma visão de \*milestones\* precisa.
  - **Estratégia de Refluxo e Métricas**: Lucas Souza levantou a necessidade de mapear a metrificação da equipe de formalização na nova arquitetura. Tatiana Nogueira confirmou que a discussão sobre os refluxos (incluindo automáticos e de novos componentes) será aprofundada em uma reunião agendada para segunda-feira.
  - **Material de Apoio de Arquitetura**: Aurélio Saraiva compartilhou um documento de arquitetura consolidado e informou que todas as informações, decisões e princípios de organização estão estruturados na página do Confluence da equipe de Prodtec, servindo como material de apoio para futuras \*spikes\* ou atividades de \*discovery\*.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3WJg7OLkHqHZBoi9Mfu5DxIVOBABMgUIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
