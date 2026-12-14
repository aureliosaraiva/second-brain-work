---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-09-22
datetime_madrid: "2026-09-22 16:07"
datetime_brt: "2026-09-22 11:07"
source: gemini-meet-notes
drive_id: 1tEV61KMgElo5HJR8XFG0_WGCHkDLR7uVJJu6-OSlBzI
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Carolina Gancev, Marcos Masuchi, rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-22_alinhamento-novo-ae-prodtech-e-design/gemini-6-OSlBzI.md
raw_id: reu-2026-09-22-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião de alinhamento com análise de conversão e modernização e planejamento estratégico.

**Problemas de Conversão em Auto Equity**
Instabilidade técnica e falhas no envio de dados externos impactaram severamente a taxa de conversão. A equipe decidiu desligar a ferramenta temporariamente para refinar o fluxo.

**Retrospectiva e Lições Aprendidas**
A estratégia inicial de priorizar o autoatendimento estrito gerou sobrecarga e complexidade desnecessária. O plano foi ajustado para integrar o atendimento comercial em paralelo.

**Diretrizes para Home Equity**
A conversão de crédito foi definida como prioridade máxima para o novo projeto. A equipe adotará uma migração parcial direcionando etapas complexas para a esteira antiga.

## Detalhes

- **Atualização de Auto Equity e Problemas de Conversão com IQ**: Tatiana Nogueira iniciou a reunião discutindo a preparação para o comitê a pedido de Marcos, levantando uma retrospectiva da modernização de Auto Equity. Foi apontado por Tatiana Nogueira que o crédito externo (IQ externo) passou por ajustes e foi temporariamente desligado, embora os débitos veiculares tenham entrado com sucesso. Adicionalmente, ocorreu uma instabilidade na Enfocar na semana anterior, o que impactou severamente a taxa de conversão. Ronaldo Dias notou a queda acentuada na conversão de clientes, corroborada por dados do DataDog que mostraram apenas 5 clientes fechados em alguns dias. Renan Santos esclareceu que o IQ externo permaneceu ligado por cerca de 4 ou 5 dias enviando dados incorretos, o que gerou leads que não puderam ser convertidos. A equipe decidiu desligar a ferramenta, refinar o fluxo e planeja religá-la na semana vigente.
  - **Desempenho da Conversão de Auto Equity e Evolução do Atendimento por Agentes e Backoffice**: Tatiana Nogueira destacou que, apesar dos problemas recentes, o mês fechado de setembro apresenta uma conversão ligeiramente melhor, aproximando-se de 3% de crédito. No atendimento comercial, observou-se evolução, embora persistam limitações nas telas de resumo e documentos, onde agentes conseguem processar apenas documentos de identidade. O time de Inteligência Artificial está focado em melhorar o transbordo para consultores, pois atualmente o histórico da conversa é perdido, exigindo que a pessoa consultora comece o atendimento do zero. Para mitigar isso, o sistema está disponibilizando a transcrição da conversa do agente para o consultor, enquanto CJTS trabalha na carterização direta e em ferramentas de backoffice comercial. Ronaldo Dias confirmou a finalização da parte de backoffice para o comercial.
  - **Status do Canal B2B e Análise da Queda de Conversão de Leads**: Tatiana Nogueira informou que o canal B2B permanece desativado até que a estabilidade e a conversão da esteira alcancem os patamares desejados. Ronaldo Dias observou, com base na daily, que um registro B2B entrou indevidamente. Ao analisar as métricas diárias, Ronaldo Dias apontou que a queda na conversão começou antes da semana passada, com taxas caindo de 5, 6 ou 7 leads fechados por dia até 9 e 10 de setembro para cerca de 3 leads. Tatiana Nogueira e Renan Santos confirmaram que o IQ externo foi ativado exatamente no dia 10 de setembro, coincidindo com a queda no volume e gerando atraso na identificação do problema.
  - **Retrospectiva de Modernização de Arquitetura para Auto Equity e Lições Aprendidas**: Tatiana Nogueira conduziu uma discussão sobre os aprendizados da modernização arquitetural para Auto Equity, apontando que a estratégia inicial priorizou o autoatendimento estrito, deixando o atendimento humano para exceções. Como a conversão esperada não foi atingida, o plano foi ajustado para priorizar o atendimento comercial em paralelo com a evolução do autoatendimento. Ronaldo Dias concordou que a equipe postergou a atenção ao backoffice comercial, sugerindo que o ideal teria sido paralelizar as frentes de autoatendimento e backoffice desde o início. Eduardo Maçan ponderou que a tentativa de mudar o produto, a tecnologia, a arquitetura e o uso de Inteligência Artificial simultaneamente gerou sobrecarga e complexidade desnecessária.
  - **O Papel da Inteligência Artificial e a Integração com o Atendimento Comercial**: Renan Santos avaliou que a aposta inicial na Inteligência Artificial como substituta total do comercial não entregou o resultado esperado na esteira nova de imediato, pois a tecnologia foi validada na esteira antiga. Renan Santos e Ronaldo Dias concordaram que a integração da Inteligência Artificial deveria ter ocorrido de forma mais planejada e que a conversão da esteira precisava ser monitorada desde os primeiros marcos (milestones), e não apenas a entrega de funcionalidades de autoatendimento. Aurélio Saraiva apresentou uma visão distinta, argumentando que o erro principal foi tentar acoplar estratégias diferentes — como substituir o consultor por Inteligência Artificial ao mesmo tempo em que se migrava a arquitetura —, o que travou o planejamento. Aurélio Saraiva defendeu que a Inteligência Artificial deveria seguir como um canal independente, sem bloquear o desenvolvimento das telas de backoffice.
  - **Diretrizes para o Planejamento de Home Equity e Priorização de Conversão**: Tatiana Nogueira propôs que para o projeto de Home Equity a conversão de crédito seja tratada como prioridade máxima, invertendo a ordem anterior em que a expansão de público era o principal ponteiro perseguido. Ronaldo Dias corroborou essa visão, afirmando que expandir o público sem garantir uma conversão eficiente gera prejuízos com fluxos de fallback na esteira antiga. Aurélio Saraiva enfatizou que a migração de Home Equity não deve amarrar-se à maturidade da Inteligência Artificial ou do autoatendimento completo, visto que Home Equity possui processos extremamente manuais devido à complexidade de lidar com cartórios. A meta para o quarto trimestre em Home Equity será colocar o primeiro perfil de pé, deixando metas complexas de conversão em larga escala para o ano seguinte.
  - **Desafios da Etapa Jurídica e Estratégia de Migração Parcial em Home Equity**: Ronaldo Dias levantou forte preocupação com a etapa de jurídico em Home Equity, classificando-a como um processo puramente interno, altamente complexo, com checklist de documentos e validações que exigem intervenção humana obrigatória para praticamente todos os perfis. Como alternativa para mitigar esse obstáculo sem sobrecarregar o desenvolvimento, Ronaldo Dias sugeriu que a nova esteira conduza o início da jornada (preenchimento de dados e envio de documentos) e, ao chegar na etapa de jurídico, derive o fluxo para a esteira antiga. A liderança demonstrou interesse em reduzir o tempo para o cliente visualizar propostas, tornando essa entrega parcial viável e vantajosa.
  - **Alinhamentos Finais e Preparação para Apresentação ao Comitê**: Tatiana Nogueira encerrou a reunião organizando os preparativos para a apresentação ao comitê junto a Masuchi, Sérgio Luiz e Forcano, utilizando a transcrição atualizada para gerar os slides com os principais aprendizados da retrospectiva. Renan Santos confirmou a manutenção da agenda de risco de crédito e o andamento da entrada do perfil turbo na semana passada. Por fim, Tatiana Nogueira e Ronaldo Dias alinharam um horário alternativo durante a reunião de refinamento de CJTS para revisar o material da apresentação com a participação de Renan Santos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=y9Zac_0KJQLss9mWyIcCDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
