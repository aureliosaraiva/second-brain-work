---
title: Comitê FinOps - Sync
date: 2026-01-29
datetime_madrid: "2026-01-29 18:46"
datetime_brt: "2026-01-29 14:46"
source: gemini-meet-notes
drive_id: 1ztssWkRBEnNsiAy-wbuCk0JOsj8pB6x08MfvdLbOtag
drive_url: "https://docs.google.com/document/d/1ztssWkRBEnNsiAy-wbuCk0JOsj8pB6x08MfvdLbOtag/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Alexandre Santos, Augusto Ikuta, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Idamar Bochnia, Ivan Domingos Francisco, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Mendes Ferreira, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Paulo Henrique Amorim, Pedro Correia, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sergio Orugian Scudelari Telles, Victor Valar]
absent: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Aurelio Saraiva, Felipe Dias, Fernanda Romano Teixo, Leandro Varella Tocachelis, Leandro Zacarias, Mirella Rodrigues, Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-01-29_comite-finops-sync/gemini-vdLbOtag.md
raw_id: reu-2026-01-29-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Julia Franco Grimaldi conduziu a reunião, apresentando a agenda e ferramentas de FinOps, incluindo o rastreamento via Slack, JIRA com a *label* "Finops action item," e a planilha "ação FINOPS". Julia Franco Grimaldi e Marina Vital discutiram o alto custo de recursos *idle*, como o *overprovisioning* de nós em *standby*, e Marina Vital mapeou um desperdício de aproximadamente $3.000 mensais em *workloads* e $1.000 mensais em mais de 40 volumes não utilizados de EBS na conta da Minuton, além de identificar oportunidades de otimização de contêineres utilizando a ferramenta Auto Resource Tuning. Ações finalizadas, como a desativação de um *cluster* de *sandbox* não utilizado pela Foundation e a redução de custos em S3 de Data, resultaram em economias mensais significativas, com Cleonice Dos Santos Cavalcante estimando que a migração de produtos de dados do Redshift no Q1 trará uma economia mensal de $10.000. Jefferson Schwantes reforçou a importância da planilha de ações para o reporte à alta liderança sobre a meta de 10% de redução de custos, enquanto Rafael Poltronieri Xavier Borges compartilhou um caso bem-sucedido de redução de custos na Twilio e destacou a necessidade de engajamento da liderança para a priorização de ações. Sergio Orugian Scudelari Telles levantou questões sobre os ambientes e a identificação de aplicações esquecidas, e Julia Franco Grimaldi e Marina Vital informaram que priorizaram o ajuste das *tags* no CCM do Data Dog para normalizar a visualização e o filtro dos custos.

## Detalhes

- **Orientação Geral e Ferramentas** Julia Franco Grimaldi apresentou a agenda quinzenal, que inclui a discussão dos custos do mês anterior e as ações atuais de FinOps. Ela reforçou a importância do canal no Slack, da utilização da *label* "Finops action item" no JIRA para rastrear ações, e da colaboração na planilha "ação FINOPS" para sumarizar as ações concluídas e em andamento, visando o acompanhamento através do *dashboard* do JIRA. Todos os dados apresentados são extraídos do CCM no Data Dog, e a colaboração de todos é esperada.
  - **Oportunidades Mapeadas e Economias (Savings)** Julia Franco Grimaldi destacou que uma planilha de oportunidades mapeadas foi atualizada com o *status* das ações. Ela citou o exemplo da finalização de um *cluster* de *sandbox* não utilizado pela Foundation, resultando em uma economia de $1.000 mensais. Marina Vital mencionou a otimização de contêineres e a ferramenta Auto Resource Tuning, que ajusta CPU e memória com base no histórico de uso. Marina Vital indicou um desperdício aproximado de $3.000 mensais em *workloads* dentro dos *clusters*.
  - **Otimização de Contêineres e Desperdício** Marina Vital apresentou uma visão do *cluster* da Fintec (o maior), focando em *Container Cost Allocation*. Eles identificaram aplicações com potencial para se beneficiar da automação do Auto Resource Tuning. Marina Vital destacou o alto desperdício de recursos ociosos, citando o caso do pré-PQ consignado com 95% dos recursos *idle* e a necessidade de a Foundation olhar para os recursos de CUB System.
  - **Recursos Ociosos e Automação** Julia Franco Grimaldi e Marina Vital discutiram o alto volume de recursos *idle* na Foundation. Julia Franco Grimaldi explicou que a maioria desses recursos ociosos é devido ao recurso de *overprovisioning* (nós em *standby*) e é um custo necessário para garantir a disponibilidade do *cluster*. Marina Vital reforçou que esse desperdício reflete a necessidade de garantir a integridade e disponibilidade do *cluster* em momentos de problema de *scale*. Eles incentivaram o compartilhamento de casos de habilitação ou não da automação de recursos.
  - **Ações em Andamento e Finalizadas** Julia Franco Grimaldi relatou que na Foundation está em andamento a desativação de uma aplicação legada, com economia mensal de $84 e anual de $1.000. Em Data, estão em andamento o *upgrade* do Marcell (economia mensal de $1.000) e a migração de produtos de dados do Headshift, com valores de economia ainda a serem definidos. Sergio Orugian Scudelari Telles perguntou sobre o ambiente, e eles esclareceram que as economias consideram todos os ambientes (produção e *staging*).
  - **Identificação de Aplicações Esquecidas** Marina Vital comentou sobre a desativação da aplicação legada esquecida, que estava rodando por cerca de um ano. Ela destacou a oportunidade de buscar uma iniciativa na Foundation para identificar aplicações esquecidas, com base em características como tempo sem *deploy* ou *releases* antigas. Sergio Orugian Scudelari Telles mencionou a redução de instância do PostgreSQL em ambientes de *staging* para aplicações legadas.
  - **Economias e Contribuições do Time de Data** Julia Franco Grimaldi listou as ações finalizadas, incluindo a desativação do ambiente de *sandbox* ($1.000 mensais) e a redução de custos em S3 de Data ($14.000 mensais). Cleonice Dos Santos Cavalcante estimou que a migração de produtos de dados do Redshift no Q1 trará uma economia mensal de $10.000. As melhorias no S3 incluíram a deleção de *Deep Archive* e *Get Object*, com remoção de 12 terabytes de dados. Marina Vital sumarizou que as ações em andamento e concluídas totalizam uma expectativa de redução de $16.000 mensais e $193.000 anuais, com as ações de Data sendo as mais impactantes até o momento.
  - **Meta de Redução de Custos e Engajamento** Jefferson Schwantes reforçou a importância da planilha de ações para sumarizar os valores monetários e reportar para a alta liderança, dando visibilidade às contribuições de cada tribo. Ele abordou o questionamento sobre a meta de 10% de redução de custos, explicando que foi definida globalmente no final do ano passado para o Prodtec, baseada em ações viáveis. Eles não definiram metas financeiras a nível de tribo devido à variação no consumo de *cloud* e impacto das ações.
  - **Experiências de Redução de Custos e Priorização** Rafael Poltronieri Xavier Borges compartilhou uma ação de redução de custos na área dele, onde o armazenamento de gravações da Twilio foi migrado para S3 e Glacier, resultando em uma redução de $80.000 para $8 mensais. Ele enfatizou que a priorização é mais fácil quando a liderança (*Head*) se engaja com a meta. Rafael Poltronieri Xavier Borges mencionou que as futuras economias virão naturalmente com a implementação da nova arquitetura. Marina Vital identificou uma oportunidade na conta da Minuton de rever mais de 40 volumes não utilizados de EBS, com uma estimativa de economia de quase $1.000 mensais.
  - **Ajuste na Tagging do CCM** Julia Franco Grimaldi e Marina Vital informaram que priorizaram uma tarefa para ajustar as tags no CCM do Data Dog. O trabalho realizado foi a criação de um *alias* para que as tags *team* e *tribe* tenham os mesmos valores, normalizando a visualização e permitindo o filtro correto dos custos.

## Próximos passos

- Marina Vital irá buscar uma iniciativa em Foundation para identificar aplicações esquecidas, usando características como muito tempo sem deploy ou releases antigas do Creditas.
  - Rafael Poltronieri Xavier Borges irá revisar se há algum outro plano de ação para redução de custos, e se houver, o colocará na planilha.
  - Rafael Poltronieri Xavier Borges irá estudar a oportunidade de rever e deletar discos EBS não utilizados na conta da Minuton para uma economia estimada de quase $1.000 por mês.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hnKGJl3gXVomf8E-vcqxDxIVOAIIigIgABgFCA&detailid=standa
