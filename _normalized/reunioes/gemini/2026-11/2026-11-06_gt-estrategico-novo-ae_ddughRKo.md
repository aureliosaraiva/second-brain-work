---
title: GT Estratégico Novo AE
date: 2026-11-06
datetime_madrid: "2026-11-06 15:05"
datetime_brt: "2026-11-06 11:05"
source: gemini-meet-notes
drive_id: 1WUXwKl2hfeH2kk65A9J-3AQP7TMlq0OSqXgddughRKo
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Lucia, Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Henrique Luiz Sousa, Igor Oliveira, Karina Lima Guimarães Firmino, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marcos Masuchi, Maria Moreira, Paula Carolina Silva, Raquel Freitas, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Carolina Gancev, Leonardo Cruz, Tiago Corga]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-06_gt-estrategico-novo-ae/gemini-ddughRKo.md
raw_id: reu-2026-11-06-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Reunião de alinhamento com foco na conversão da nova esteira e melhorias no processo.

**Análise de conversão e esteiras**
Dados indicam variações nas taxas de conversão entre a esteira nova e a atual. Gargalos em mesas de crédito exigem correções em andamento.

**Fluxo de refluxo e inteligência artificial**
Proposta de adaptação no WhatsApp visa resolver o refluxo até a segunda tentativa. Ferramentas de edição e transbordo serão liberadas em lotes.

**Custos e verificação de processos**
Tatiana Nogueira concordou em revisar os custos de mensagens junto à Meta. Luccas Speranzini expressou preocupação com falhas na vistoria.

## Detalhes

**Faturas de Cartão e Clientes Topup**: Tatiana Nogueira relatou o surgimento de oito CPFs com faturas de topup aditivo referentes a faturas de cartão, pontuando que esses casos ainda não aparecem no portal de operações, o que exigirá desenvolvimento por parte de Rodrigo Silva De Carvalho. Fabio Zveibil destacou que o volume inicial era baixo, mas está aumentando com o crescimento da base de cartões, reforçando que a equipe de formalização e BSP precisa realizar o acompanhamento adequado dessas operações.

-----

**Comparação de Conversão de Baselines e Esteiras**: Lucas Satiro apresentou a evolução semanal da conversão com base em uma visão fechada em D+7 para comparar a esteira atual com a nova esteira. Os dados indicam taxas de conversão de ouro mais não isentos de 5.29% na esteira nova contra 6.09% na esteira atual, e de 1.93% na esteira atual contra 0.44% na esteira nova para IKE externo. Tatiana Nogueira e Lucas Satiro apontaram que as diferenças de conversão decorrem de gargalos nas mesas de renda, residência, vistoria e formalização, havendo correções em andamento.

-----

**Hipóteses e Regras para IKE Externo e B2B**: Tatiana Nogueira explicou que o descarte de leads no IKE externo foi ajustado de 7 para 15 dias em 30/10 para evitar perdas antes da entrega de boletos de quitação. Luccas Speranzini questionou sobre a ativação do B2B, ao que Tatiana Nogueira esclareceu que a integração está pronta, mas sua liberação na nova jornada do PicPay permanece pausada até que a conversão geral esteja equalizada, gerando uma discussão técnica sobre a arquitetura da jornada embedada com Fabio Zveibil, Ronaldo Dias e Eduardo Maçan.

-----

**Investimentos e Gargalos no Fluxo de Refluxo**: Luccas Speranzini levantou dúvidas sobre onde concentrar os investimentos para resolver problemas de refluxo e formalização. Tatiana Nogueira indicou que as melhorias abrangem três frentes principais: novas funcionalidades de edição nas mesas, aprimoramento da atuação do agente de inteligência artificial via WhatsApp e organização da carteira de atendimento dos consultores humanos. Maria Moreira complementou que as limitações anteriores forçavam a equipe a excluir leads para recriá-los na esteira antiga, evidenciando falhas integradas entre formalização, tomadores de crédito e área comercial.

-----

**Cronograma de Desenvolvimento de Edições e Transbordo**: Ronaldo Dias e Eduardo Maçan detalharam que as ferramentas de edição de dados (nome, telefone, e-mail e endereço) no orquestrador e backoffice serão liberadas em lotes a partir de segunda-feira, seguidas pelas informações de garantia. Sobre o transbordo para atendimento humano em casos de refluxo após tentativas sem sucesso, Paula Carolina Silva, Luccas Speranzini e Guilherme Dekker debateram a capacidade operacional, concluindo com o aval de Fabio Zveibil de que o processo otimizado será mais eficiente do que o fallback antigo.

-----

**Atualizações e Métricas de Conversão em Top-up**: Lucas Satiro e Tatiana Nogueira discutiram as correções aplicadas em 30/10 no top-up, permitindo a entrada de leads com CCB mãe e elevando o nível de isenção de renda. A conversão de pago para aprovado no top-up registra 17.7% na esteira nova frente a 28% na atual, mas Tatiana Nogueira ressaltou que o número ainda está em maturação e que o rollout completo aguarda a equalização da conversão e a entrega de correções em formalização.

-----

**Ofensores de Top-up e Validação de Documento do Veículo (DUT)**: Tatiana Nogueira identificou como principais ofensores no top-up os erros de UF divergente e a ausência de marcação em leads garantidores, totalizando cerca de 250 casos corrigidos manualmente. Luccas Speranzini, Fabio Zveibil e Tatiana Nogueira debateram a exigência de atualização do DUT para contratos com CCB mãe, onde Fabio Zveibil estimou que a eliminação dessa verificação irrelevante para aditivos poderia gerar um crescimento de 50% na conversão.

-----

**Análise de Descarte de Leads e Fallback**: Lucas Satiro mapeou as perdas de leads na mesa de renda, residência, vistoria e formalização devido a edições pendentes, erros de UF, reenvio de documentos e excesso de tentativas de refluxo. Em resposta a um questionamento de Fabio Zveibil sobre o destino desses leads descartados, Ronaldo Dias confirmou que recebem fallback para a esteira antiga, onde uma parcela significativa acaba convertendo com sucesso, embora o objetivo seja reter essa conversão na nova esteira.

-----

**Novo Fluxo de Tratamento de Refluxo via Inteligência Artificial**: Tatiana Nogueira apresentou a proposta de adaptar o fluxo de WhatsApp para que a inteligência artificial tente resolver o refluxo até a segunda tentativa da clientela, direcionando diretamente para o consultor humano a partir do segundo refluxo para evitar loops infinitos. Ronaldo Dias estimou a entrega desta melhoria estrutural para a próxima semana, enquanto Guilherme Dekker e Beatriz Sanches Da Silva detalharam o plano de fases para diferentes tipos de pendências.

-----

**Priorização de Follow-up e Fases de Inteligência Artificial**: Beatriz Sanches Da Silva explicou que o projeto de inteligência artificial para refluxo será entregue de forma faseada, priorizando a renda na primeira semana e residência/identidade nas seguintes. Guilherme Dekker propôs priorizar o desenvolvimento do follow-up (retomada de conversas pausadas) antes de avançar nas demais fases de refluxo, empurrando o cronograma em uma semana para reduzir transbordos desnecessários.

-----

**Avaliação de Atendimento Prático de Ponta a Ponta**: Tatiana Nogueira apresentou um caso prático de atendimento automatizado bem-sucedido até a assinatura do contrato, destacando a agilidade no processo e um único transbordo final para esclarecimento sobre o DUT. Fabio Zveibil criticou uma resposta robotizada da ferramenta ("vale o que está no contrato") geradora de atrito na comunicação, enquanto Guilherme Dekker e Beatriz Sanches Da Silva concordaram em revisar esse tipo de instrução para evitar mensagens reativas.

-----

**Transição de Atendimento Pós-Venda e Canais de CX**: Guilherme Dekker, Fabio Zveibil, Ronaldo Dias e Eduardo Maçan discutiram o desafio de gerenciar dúvidas pós-assinatura (como esclarecimentos sobre o DUT) que chegam pelo mesmo número de WhatsApp de vendas. Guilherme Dekker levou o ponto para alinhamento com Zanonal em reunião sequencial, avaliando a necessidade de melhorar a transição para a equipe de experiência do cliente (CX) sem gerar atritos adicionais para quem contratou.

-----

**Redirecionamento de Atendimento via WhatsApp**: Fabio Zveibil aponta que ligações telefônicas para cobrança prejudicam o relacionamento e dificultam futuras vendas no portfólio. Como solução, Fabio Zveibil propõe inserir um link de WhatsApp para direcionar clientes diretamente à equipe de CX, confirmada por Eduardo Maçan como composta por Ana Bia e Carol A B C. Eduardo Maçan faz uma menção lúdica ao uso de Ana e Bob em criptografia, enquanto Tatiana Nogueira resume que as melhorias e correções serão endereçadas, com conversões e uma análise externa aprofundada programadas para a próxima semana.

-----

**Gestão de Custos de Mensagens com a Meta**: Tatiana Nogueira alerta sobre o aumento dos custos de mensagens em relação à quantidade junto à Meta, pontuando que os valores devem ser mantidos até o início do próximo ano. Eduardo Maçan complementa que o modelo anterior cobrava uma vez a cada 24 horas, enquanto o atual passou a ser unitário. Para mitigar o impacto financeiro, Guilherme Dekker sugere a remoção de quebras de mensagem para envio de blocos maiores ou a adoção de um modelo de inteligência artificial de menor desempenho para otimizar custos, com Tatiana Nogueira concordando em iniciar uma revisão imediata.

-----

**Verificação de Processos de Vistoria**: Luccas Speranzini expressa forte preocupação com o teor das mensagens de vistoria e recomenda uma checagem tripla rigorosa, alertando que falhas no processo podem ser interpretadas como fraude e gerar graves penalidades no portfólio. Diante do alerta, Tatiana Nogueira assume o compromisso de entrar em contato com Raquel para revisar o assunto.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LYL8P2zA3FTPctP_hDyRDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
