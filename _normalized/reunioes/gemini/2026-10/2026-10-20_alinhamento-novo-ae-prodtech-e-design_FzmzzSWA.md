---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-10-20
datetime_madrid: "2026-10-20 16:07"
datetime_brt: "2026-10-20 11:07"
source: gemini-meet-notes
drive_id: 1DO3VHL_I8ZTAm2kr8h13YclHDOCuCQx5CY-FzmzzSWA
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Carolina Gancev, Gabriela Marques, rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-20_alinhamento-novo-ae-prodtech-e-design/gemini-FzmzzSWA.md
raw_id: reu-2026-10-20-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Análise de esteira comercial com alinhamento de métricas e correção de falhas técnicas

**Lacuna de dados e dashboard**
Discrepância de 17% identificada no Datadog motivou isolamento de etapas. Script criado para consultar API do Zorro.

**Alinhamento de relógios de controle**
Necessidade de base de dados oficial e unificada destacada. Filtros atualizados para alinhar relatórios.

**Baixa conversão em Topups**
Conversão de 1.4% em Topup investigada devido a problema técnico na arquitetura legada.

## Detalhes

**Lacuna de dados entre etapas da esteira**: Ronaldo Dias apontou uma discrepância de 17% entre os leads aprovados em crédito e o início da escolha de proposta com base em uma análise realizada no Datadog. Tatiana Nogueira mencionou que a proposta possui uma tela comparativa adicional e etapas de biometria que podem influenciar a contagem do fluxo. Ronaldo Dias decidiu isolar o step "top" da análise para verificar se há distorções na leitura dos dados.

-----

**Criação de dashboard para acompanhamento comercial e de formalização**: Ronaldo Dias desenvolveu um script para consultar a API do Zorro e acompanhar a formalização e o trabalho do comercial de forma automatizada, utilizando a identidade visual da Creditas. Tatiana Nogueira sugeriu apresentar a ferramenta na reunião de core components para avaliar a utilidade para as equipes responsáveis.

-----

**Análise de conversão da nova esteira e impacto do tempo de atendimento**: Ronaldo Dias destacou que a conversão atual está sendo comparada incorretamente com dados de julho da esteira antiga, pontuando que, embora mais clientes fechem pastas completas na nova esteira, há perdas nas etapas seguintes de formalização, revisão de proposta e assinatura de contrato. A hipótese levantada por Ronaldo Dias é de que o tempo de transbordo e a velocidade de atuação (com contatos estendendo-se de um dia para o outro) podem ser gargalos críticos, motivando a inclusão de métricas de tempo e SLA no dashboard.

-----

**Falhas de integração e uso de canais antigos de comunicação (MDO)**: Tatiana Nogueira relatou um caso em que um atendimento foi realizado por meio da plataforma MDO antiga porque o lead não subiu automaticamente para a planilha ou para a ferramenta Twilio. Ronaldo Dias e Eduardo Maçan discutiram que o MDO de comunicação deveria estar desativado e que o uso imprevisto dessa ferramenta antiga compromete as métricas e o rastreamento oficial.

-----

**Alinhamento de métricas e unificação de relógios de controle**: Eduardo Maçan relatou uma reunião com Slebios, na qual foram discutidas as dificuldades de comparar dados atuais e antigos, reforçando a necessidade de uma base de dados oficial e unificada. Ronaldo Dias enfatizou a urgência de estabelecer um único "relógio de controle" para evitar divergências entre o painel de Zé e o de Ronaldo Dias, solicitando atualizações diárias automatizadas via AppScript para eliminar a necessidade de extrações manuais recorrentes.

-----

**Divergências de relatórios por inclusão de leads não proprietários**: Ronaldo Dias explicou que seus relatórios divergiam do controle de Zé porque Zé incluía leads não proprietários, enquanto Ronaldo Dias os excluíra devido a limitações operacionais da esteira após a análise de crédito. Ronaldo Dias atualizou o próprio controle com filtros para incluir ou passar a aceitar garantidores e o fluxo "top", alinhando os números com o modelo de Zé.

-----

**Baixa conversão e correção de falhas técnicas em Topups**: Ronaldo Dias relatou que a conversão de Topup está baixa, registrando 1.4% no período analisado, embora a expectativa inicial fosse de menor atrito por se tratar de clientes já conhecidos. Tatiana Nogueira explicou um problema técnico em que clientes com CCB mãe perdiam o vínculo original ao passar pela arquitetura legada, gerando gravame incorreto no Topup (filhote) e afetando seis casos com cartões ativos que exigiram intervenção manual para desativação e reativação. Ronaldo Dias e Tatiana Nogueira acordaram revisar os dados junto a Zé para investigar os gargalos na conversão de Topups.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8haLg9AQF-wAZgE7BYE2DxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
