---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-11-03
datetime_madrid: "2026-11-03 15:03"
datetime_brt: "2026-11-03 11:03"
source: gemini-meet-notes
drive_id: 1Ouq3S4GeuDTd_Kp1uq_SGR-EkpE5XBfUunG98PGcsxo
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Carolina Gancev, Erika Miwa Takahama, Gabriela Marques, leonardo.sciola@creditas.com, rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-03_alinhamento-novo-ae-prodtech-e-design/gemini-98PGcsxo.md
raw_id: reu-2026-11-03-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião de alinhamento com análise de métricas e resolução de gargalos operacionais.

**Metas e conversão**
Conversão melhorou para 5,1 porcento. Analise incluiu perfil IQ e garantidores B2B.

**Desenvolvimento e trade-offs**
Funcionalidade de edição de dados restringe troca de placa se lead virar top-up.

**Apresentacao e estrategia**
Checkpoint técnico será agendado para unificar discurso da apresentação para liderança.

## Detalhes

**Análise das taxas de conversão e métricas de perfil**: Tatiana Nogueira e Eduardo Maçan discutem que as metas de conversão ainda não foram atingidas, embora tenha havido uma melhoria de 4,5% para 5,1%. Surge um questionamento sobre uma taxa de conversão de 9% reportada no grupo GT, que divergia do patamar de 6% mencionado anteriormente por Zé. Tatiana Nogueira explica que a análise de Zé incluiu o perfil IQ, elevando a conversão para 9,23%, enquanto o uso de garantidores B2B resulta em 6,76%. A inclusão combinada de IQ e top-up eleva a base para valores entre 6% e 7%, gerando confusão inicial devido à falta de clareza na explicação de Zé. Além disso, nota-se uma queda para 2,57%, atribuída a problemas no fluxo de top-up que precisam ser acompanhados na semana seguinte.

-----

**Volume de contratos assinados e dados do Datadog**: O problema central envolve divergências entre os registros de contratos assinados e os números reais do final de semana. Ronaldo Dias relata que foram assinados mais de 10 contratos por dia, com um volume superior a cem leads diários. Utilizando o Datadog, Ronaldo Dias demonstra que, ao filtrar por tipo de operação, nove contratos de top-up foram assinados no dia e vinte e dois novos leads entraram, após a resolução de um problema no sistema. Tatiana Nogueira solicita os registros de leads de reestruturação — totalizando trinta e dois desde sexta-feira — e os erros de Know Your Customer para auditar as regras e os fluxos. Ronaldo Dias aponta que há trinta casos parados em formalização e cinco em New Customer, enviando os logs e erros via Slack para a análise conjunta.

-----

**Desenvolvimento da funcionalidade de edição de dados e trade-offs**: A equipe discute a estruturação a curto prazo da interface de edição de dados pessoais e de veículos (placa) para os clientes. Ronaldo Dias menciona que Luiz foi transferido de Trust para Orquestração para priorizar a edição de dados junto com Marcelinho, focando inicialmente em nome, e-mail, telefone e garantia. Tatiana Nogueira confirma que os protótipos em Figma criados por Érica para dados pessoais e veículos já estão anexados no Jira. Ronaldo Dias aponta um trade-off na alteração da placa: se a mudança transformar o lead em top-up, o tipo de operação e o fluxo mudam completamente, exigindo o reinício do processo, o que motiva a decisão de restringir essa troca caso o perfil vire top-up. Adicionalmente, Aurélio e Eduardo Maçan revisaram o conceito do Person V2 para simplificar o uso sem depender exclusivamente de fontes altamente restritivas. Ronaldo Dias agenda uma reunião matinal com os desenvolvedores para alinhar a interface.

-----

**Ferramentas comerciais e gestão do refluxo de documentos**: O problema abordado é o alto índice de refluxos de documentos na esteira de formalização, agravado pelo fato de a inteligência artificial ainda não avaliar documentos com a mesma precisão humana. Ronaldo Dias confirma que as alterações nas ferramentas comerciais para a carteira de crédito foram finalizadas, restando priorizar a formalização. Tatiana Nogueira propõe estimular a interação com agentes e inteligência artificial em vez de enviar os refluxos repetidamente de forma direta ao cliente. A proposta técnica consiste em fazer o agente ou a inteligência artificial identificar o número de tentativas de refluxo: após duas falhas, o sistema faz o transbordo automático para um consultor humano. Ronaldo Dias e Tatiana Nogueira alinham que ajustes na comunicação via CRM e no roteamento da inteligência artificial viabilizarão essa melhoria. Tatiana Nogueira valida os prazos dessa entrega diretamente com Bia.

-----

**Análise de descartes na esteira nova e o ofensor de 7 dias**: O problema investigado refere-se aos leads descartados na esteira nova que acabam fechando contratos na esteira antiga após um período de inatividade. Ronaldo Dias apresenta dados analisados desde o dia 24, apontando que vinte e sete leads descartados por tempo na esteira nova (ultrapassando o limite de sete dias) reengajaram e fecharam na esteira antiga. Ronaldo Dias questiona se existem comunicações automáticas de régua relacional configuradas para esses momentos de inatividade. Tatiana Nogueira esclarece que as regras relacionais entram em ação após o descarte na esteira nova. Como consenso, Ronaldo Dias compromete-se a enviar as listas de leads correspondentes para que Tatiana Nogueira conduza uma análise detalhada das intervenções de consultores ou comunicações enviadas.

-----

**Alinhamento técnico e estratégico para a apresentação do Imperson à liderança**: O tema central é a preparação para a apresentação do projeto Imperson direcionada a Ricardo de Romit na semana seguinte. Eduardo Maçan alerta sobre a necessidade de realizar um alinhamento prévio para unificar o discurso técnico e estratégico entre os participantes envolvidos — Aurélio, Edu, Gabi, Ronaldo Dias e Eduardo Maçan —, evitando divergências perante a liderança. Como decisão, Ronaldo Dias encarrega-se de agendar um checkpoint técnico interno entre quarta e quinta-feira da mesma semana para revisar o formato da apresentação de trinta minutos marcada para terça-feira.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_lG4BXZOzSc8nVzfJZOADxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
