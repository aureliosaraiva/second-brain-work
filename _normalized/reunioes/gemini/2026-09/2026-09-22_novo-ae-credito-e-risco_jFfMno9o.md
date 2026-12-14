---
title: Novo AE - crédito e risco
date: 2026-09-22
datetime_madrid: "2026-09-22 21:01"
datetime_brt: "2026-09-22 16:01"
source: gemini-meet-notes
drive_id: 1hm3zmOR1tYe_09TC07nbm9jddA6xiCUvoYfjFfMno9o
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Bruna Iosimura, Caio Quini, Carolina Panissa, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Julia Santos, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Natasha Barros, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vilka Beckler, Vinny Albuquerque]
absent: [Andre Sanches Baliulevicius, Dalton Concencio, Guilherme Malinski, Guilherme Mello Santos, Gustavo Bertolino, Leonardo Sciola, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Renato Filippelli, Silvio Luiz Gualberto Junior, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-22_novo-ae-credito-e-risco/gemini-jFfMno9o.md
raw_id: reu-2026-09-22-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião abordou métricas de dados e testes de top-up com alçadas de crédito.

**Métricas e dados**
Volume de leads cresceu exigindo migração para Data Bricks e consolidação via Kafka.

**Testes de top-up**
Testes revelaram falhas de validação e necessidade de verificação em três pontos cruciais.

**Regras de alçada**
Necessidade de limitar valores em 150.000 e integrar com pricing para validar limites.

## Detalhes

- **Métricas e Acompanhamento de Dados na Nova Arquitetura**: Vilka Beckler relatou que o volume de leads que chegam à mesa tem crescido bastante, mas o acompanhamento ainda é feito por planilhas manuais preenchidas pelos analistas, gerando trabalho extra e margem de erro. Vilka Beckler solicitou dados e métricas oficiais do portal novo para integrar aos controles e avaliação dos analistas. Tatiana Nogueira confirmou que todas as áreas precisarão de dados, e Ronaldo Dias apontou que atualmente o sistema de decisão assistida gera o evento de criação, mas não registra conclusões, motivos de rejeição ou aprovação em dados analíticos. Marcelo Rodrigues (Marcelinho) e Ronaldo Dias discutiram a migração para o uso de Data Bricks com emissão de eventos via Kafka para consolidação, permitindo que cada área trate os dados conforme suas necessidades. Renan Santos mencionou que já existe uma agenda com o time de dados para criar um produto específico para essa finalidade. Tatiana Nogueira estabeleceu que os times devem fechar suas necessidades de dados para levar uma proposta consolidada na reunião agendada.
  - **Testes e Aprovação Automática de Top-up com CCB Mãe**: Tatiana Nogueira apresentou atualizações sobre os top-ups na nova arquitetura, informando que os casos com CCB mãe ainda não obtiveram leads para testes em produção, exceto por um lead interno que caiu em \*grey zone\* de crédito, levantando o questionamento se seria possível forçar uma aprovação para testar o restante da esteira. Felipe Lopes Cuore e Bruna Iosimura identificaram que testes recentes chegaram até a assinatura (BSP), mas houve divergências na documentoscopia e falhas de validação que permitiram o avanço da política com erro. Bruna Iosimura explicou que, para viabilizar a entrada de top-up na nova arquitetura, foi aplicado um \*bypass\* temporário na documentoscopia, mas o ideal é que a esteira exija a verificação de três pontos cruciais (documentoscopia da lead anterior, e-mail/telefone e residência) para garantir a conformidade antes da emissão do contrato. Fernando Guimaraes De Andrade Ferreira Dos Santos realizou ajustes anteriores nos motores para permitir aprovações automáticas, mas Tatiana Nogueira e Bruna Iosimura alinharam que o sistema precisa evoluir para consultar o ID da lead anterior e tomar decisões automáticas ou direcionar para \*grey zone\* de forma correta.
  - **Regras de Alçada e Limites de Aprovação para Top-up**: Vilka Beckler apontou que a área de crédito não foi consultada sobre as regras de alçada de aprovação automática e renda aplicadas aos top-ups na plataforma nova, gerando casos inesperados de \*grey zone\*. Lilian Celeguim complementou que o time identificou a necessidade de limitar valores (como o teto de 150.000) e aguarda o retorno da área de \*pricing\* para ajustar os limitadores de alçada de aprovação automática via motores. Gustavo De Paschoa Nolasco De Castro sugeriu criar um mecanismo em que o motor se comunique diretamente com a plataforma de \*pricing\* (atuando como um birô) para validar limites, taxas e diretrizes de alçada durante a análise de crédito, reduzindo o tempo de resposta e garantindo maior controle normativo e de \*guard rails\*. Fernando Guimaraes De Andrade Ferreira Dos Santos e Renan Santos discutiram a viabilidade técnica dessa integração com \*pricing\* dentro dos motores para simplificar as etapas futuras na nova arquitetura.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jDKTiYgWc7QwDSpqVXXGDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
