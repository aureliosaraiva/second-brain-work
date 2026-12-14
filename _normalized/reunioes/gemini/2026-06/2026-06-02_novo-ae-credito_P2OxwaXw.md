---
title: Novo AE - crédito
date: 2026-06-02
datetime_madrid: "2026-06-02 21:07"
datetime_brt: "2026-06-02 16:07"
source: gemini-meet-notes
drive_id: 10mgYdijwaIcH3LWtWa4aMRcyblyo1jY0H6aP2OxwaXw
drive_url: "https://docs.google.com/document/d/10mgYdijwaIcH3LWtWa4aMRcyblyo1jY0H6aP2OxwaXw/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Aurelio Saraiva, Flávio Costa Schechter, Marcelo Rodrigues (Marcelinho), Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-02_novo-ae-credito/gemini-P2OxwaXw.md
raw_id: reu-2026-06-02-novo-ae-credito
---

# Novo AE - crédito

## Resumo

Revisão da esteira de crédito e métricas de conversão para melhoria da experiência do usuário.

**Análise da esteira crédito**
O tempo de processamento elevado na política de inspeção impacta a conversão dos usuários. Decidiu-se manter o tempo limite atual enquanto aguarda a nova implementação.

**Otimização da jornada**
A equipe focará na melhoria da interface e na segmentação 2 para reduzir o impacto negativo do modo de sombra. Alterações na mensagem de espera visam reduzir o abandono.

**Gestão e roadmap**
A equipe deve atualizar a planilha do Project Management Office com iniciativas e marcos trimestrais. O objetivo é unificar o planejamento até o final da semana.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Abertura e Pauta da Reunião**: Tatiana Nogueira iniciou a reunião apresentando os dois tópicos da pauta: um acompanhamento (\*follow-up\*) sobre a política de segmentação de leads e uma revisão da planilha de PMO (Project Management Office).
  - **Análise da Nova Esteira de Auto-crédito**: Ronaldo Dias explicou que a análise de gravações revelou que muitos clientes encontravam a tela de espera e precisavam atualizar a página manualmente. O objetivo da discussão foi investigar o tempo de processamento da nova esteira de auto-crédito, que envolve a autorização do Bassen, análise de crédito e políticas de isenção antes de exibir uma oferta.
  - **Métricas de Tempo de Espera**: Ronaldo Dias apresentou dados indicando que o tempo médio de processamento até a escolha de propostas é de 120 a 125 segundos, enquanto a tela de carregamento é limitada a 60 segundos. O P90 dos usuários leva 214 segundos, e o tempo máximo registrado chegou a 486 segundos, o que afeta a conversão.
  - **Desempenho das Políticas**: Ronaldo Dias detalhou que, embora as etapas de autorização do Bassen e análise de crédito sejam rápidas, a política de inspeção apresenta uma média de 81 segundos. Esse tempo elevado na inspeção foi uma decisão intencional para aumentar o \*timeout\* e reduzir erros, permitindo que os usuários sigam na esteira.
  - **Propostas de Melhoria na Experiência do Usuário**: Ronaldo Dias sugeriu tornar a política de inspeção não bloqueante ou manter o usuário na tela consultando, realizando o redirecionamento automático para as propostas assim que o processo terminar, em vez de exibir uma tela de espera parada.
  - **Nuances na Análise de Crédito**: Gustavo De Paschoa Nolasco De Castro ressaltou que a média da política de análise de crédito gira em torno de 19,8 segundos. Foi enfatizado que as métricas devem considerar separadamente os casos de aprovação, recusa e erro, para evitar distorções nos indicadores de performance.
  - **Impacto do Shadow Mode e Segmentação V2**: Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que o "Shadow Mode" (modo de sombra) ativado para públicos aprovados estava impactando negativamente os tempos de processamento. Gustavo De Paschoa Nolasco De Castro confirmou que a parametrização da "Segmentação V2" começa na próxima semana, o que permitirá a desativação desse modo.
  - **Taxas de Conversão e Escolha de Propostas**: Lucas Satiro expressou preocupação com a baixa taxa de escolha de propostas, que permanece em torno de 9%. Ronaldo Dias observou que, desde os ajustes realizados na sexta-feira, houve 34 clientes aptos na tela de escolha e 8 concretizaram a seleção, sugerindo uma possível melhoria.
  - **Discussão sobre o Tempo de Carregamento**: O grupo debateu a viabilidade de aumentar o tempo limite da tela de carregamento de 60 para 120 segundos. Ronaldo Dias ponderou que, embora possível, a alteração poderia causar desconforto ao usuário, sendo preferível aguardar a implementação do componente de vistoria, prevista para este mês.
  - **Desafios com Provedores Externos**: O grupo discutiu o contrato com a Car Big Data. Raquel Freitas e Gustavo De Paschoa Nolasco De Castro mencionaram tentativas anteriores de negociar o início do processo sem cobrança imediata. Fernando Guimaraes De Andrade Ferreira Dos Santos comprometeu-se a enviar os dados atuais de performance para que Raquel Freitas possa tratar com a equipe comercial do fornecedor.
  - **Otimização da Interface de Usuário**: Rafaela Grochewski propôs alterar a mensagem exibida na tela de carregamento para instruir o usuário a continuar na tela e aguardar o redirecionamento automático, em vez de sugerir que a notificação chegará por e-mail ou WhatsApp, o que pode levar ao abandono da jornada.
  - **Atualização da Planilha de PMO**: Tatiana Nogueira solicitou a colaboração da equipe para atualizar a planilha de PMO até quinta-feira, garantindo que a visão unificada do \*roadmap\* esteja pronta para sexta-feira. O documento deve conter as iniciativas de cada \*squad\* e marcos para o terceiro e quarto trimestres.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rfGcIkLYK96ujpBQYH3KDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
