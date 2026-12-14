---
title: Comitê FinOps - Sync
date: 2026-02-12
datetime_madrid: "2026-02-12 18:48"
datetime_brt: "2026-02-12 14:48"
source: gemini-meet-notes
drive_id: 1ivBZzDSEGTYZIiH1vVDi_k0tms1T5UT4qZN871XZpIQ
drive_url: "https://docs.google.com/document/d/1ivBZzDSEGTYZIiH1vVDi_k0tms1T5UT4qZN871XZpIQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Aurelio Saraiva, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniela Borges, Daniely Luz Santos, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Mendes Ferreira, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Paulo Henrique Amorim, Pedro Correia, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Renato Zannon, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sergio Orugian Scudelari Telles, Victor Valar]
absent: [Augusto Ikuta, Douglas Oliveira Apolinario, Felipe Dias, Fernanda Romano Teixo, Idamar Bochnia, Ivan Domingos Francisco, Leandro Varella Tocachelis, Leandro Zacarias, Mirella Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-02-12_comite-finops-sync/gemini-871XZpIQ.md
raw_id: reu-2026-02-12-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Marina Vital iniciou a agenda focando no faturamento da AWS de janeiro, que subiu para $553 mil, um aumento de 2,4% em relação a dezembro, impulsionado principalmente por Redshift e EC2, conforme detalhado por Julia Franco Grimaldi, com a organização Fintec contribuindo com $504 mil e SCD com $49 mil. Sergio Orugian Scudelari Telles e Marina Vital discutiram o aprofundamento nos detalhes de serviço do EC2, e os aumentos em Redshift (concorrência scaling) e EC2 (instâncias otimizadas para armazenamento) foram os principais impulsionadores do custo, enquanto o custo do S3 foi anulado por aumentos no uso de operações de \`list object\` e \`put object\` para logs brutos do OpenTelemetry Collector. Aurelio Saraiva e Jefferson Schwantes sugeriram a Marina Vital aprimorar a visualização de custos por Tribe, separando "estruturas cross" de "custos de tribe", já que Data e Foundation, as tribes de maior custo, ocultam o potencial de redução das outras unidades de negócio, e Aurelio Saraiva comunicou uma mudança estrutural no Pradotec que impactará o *taggeamento* e exigirá a atualização do Catálogo Info. Jefferson Schwantes informou que a meta de redução de 10% sobre $550 mil (para $500 mil) não foi atingida, apesar de $5 mil em ações finalizadas (incluindo desativação de ambiente *sandbox* e migração de instâncias de RDS liderada por Renato Filippelli) e $33 mil em custo evitado. Rafael Leonardo compartilhou que a Prova de Conceito com a Level 4 na conta de *staging* identificou uma oportunidade de redução de $200 mil.

## Detalhes

- **Apresentação da Agenda e Regras de Operação** Marina Vital agradeceu a presença de todos e iniciou a terceira agenda do ano, focando no faturamento da AWS de janeiro versus dezembro, o progresso da meta de redução global de 10% da fatura, e as ações rastreadas que impactaram essa redução. Eles reforçaram o uso do canal do Slack para tirar dúvidas e compartilhar insights, a importância da label \`final item\` nos cards do Jira para rastreamento de custos, e a utilização do Cloud Cost Management (CCM) do DataDog como fonte de dados para todos os relatórios de custos.
  - **Análise do Faturamento e Variações de Custo** O faturamento bruto consolidado de serviços em janeiro foi de $553 mil, um aumento de 2,4% em relação a dezembro, que fechou em $540 mil. Os principais impulsionadores desse aumento foram os custos com Redshift e EC2. Julia Franco Grimaldi detalhou que a organização Fintec contribuiu com $504 mil e SCD com $49 mil, com as contas Bank Fácil, Creditas Organization e Creditas Prod sendo as mais impactadas. Sergio Orugian Scudelari Telles perguntou sobre o aprofundamento nos detalhes de serviço do EC2, o que foi confirmado por Marina Vital.
  - **Detalhamento dos Principais Serviços com Aumento de Custo** Redshift teve o maior aumento, $9 mil em janeiro, impulsionado pelo uso de *concorrência scaling* na conta Bank Fácil, um custo que tem crescido gradualmente desde meados do ano anterior, levando a discussões com o time de Data para otimização. O custo de EC2, o segundo maior, aumentou devido ao uso de instâncias otimizadas para armazenamento na conta Security, notavelmente o *Carpenter* optando por instâncias maiores para acomodar o uso. O terceiro maior custo foi em S3, onde uma ação de redução do time de Data foi parcialmente anulada por um aumento no uso de operações de \`list object\` no mesmo *bucket* e um aumento em \`put object\` relacionado ao armazenamento de logs brutos do OpenTelemetry Collector, implementado pela Foundation.
  - **Discussão sobre a Estrutura de Custos por Tribe** Julia Franco Grimaldi apresentou as cinco tribes com maior custo, destacando Data com um aumento de 3,56% e um custo mensal de $290 mil, seguido por Insurance, Foundation, Home Equity e IBSP. Aurelio Saraiva questionou o alto custo da Foundation, que teoricamente deveria ser distribuído para as unidades de negócio, sugerindo que parte do problema pode ser a falta de catálogo correto de distribuição ou a natureza de custos de infraestrutura base e reservas centralizadas. Marina Vital concordou que existe uma oportunidade para melhorar a alocação de custos, especialmente em Data e Foundation.
  - **Sugestões para Melhorar a Visualização de Custos por Tribe** Aurelio Saraiva sugeriu separar os custos em "estruturas cross" e "custos de tribe", argumentando que o modelo atual com Data e Foundation oculta o custo das outras unidades de negócio e torna irrelevantes as iniciativas de redução de custo de outras tribes. Jefferson Schwantes endossou a sugestão de separar o que é plataforma *cross* dos custos por tribe para dar visibilidade ao potencial de redução em todas as Business Units (BOs). Marina Vital destacou que o custo do Redshift, de $165 mil, exemplifica essa dificuldade de distribuição, pois não é o time de Data que o utiliza.
  - **Progresso da Meta de Redução de Custo** Jefferson Schwantes informou que as ações de redução executadas e confirmadas em janeiro resultaram em $5 mil de redução, mas o aumento em Redshift e outros serviços resultou em um incremento geral no faturamento. A meta de redução de custo é de 10% sobre a média de custo de $550 mil, buscando chegar a uma fatura média de $500 mil. Eles reportaram ao comitê de corporate um custo evitado de $33 mil com a renovação da reserva do Redshift e ações de redução confirmadas totalizando $5 mil, mas que os aumentos em outros produtos ofuscaram essa redução.
  - **Ações de Redução Finalizadas e Próximos Passos** Julia Franco Grimaldi detalhou duas ações finalizadas: a desativação de um ambiente *sandbox* não utilizado, com economia mensal de $1 mil, e a migração de instâncias de RDS com versão defasada, economizando $894 por mês. Renato Filippelli, do time DBRE, liderou a iniciativa do RDS, com trabalhos adicionais pendentes no Dexter. Marina Vital e Jefferson Schwantes reforçaram a necessidade de preencher a planilha de ações e usar a label \`fins action item\` no Jira para o rastreamento e crédito das reduções de custo, mencionando um caso de redução em S3 com *benefits* e *data* que ainda precisa ser validado em fatura.
  - **Discussão sobre Mudança Estrutural e POC Level 4** Aurelio Saraiva comunicou uma grande mudança estrutural no Pradotec, com a criação de novas tribes e a extinção de outras, o que impactará significativamente o *taggeamento* de aplicações e exigirá uma ação coordenada para atualizar o Catálogo Info e refletir as mudanças na AWS e DataDog. Rafael Leonardo compartilhou que estão conduzindo uma Prova de Conceito (POC) com a startup Level 4, que utiliza inteligência artificial para identificar oportunidades de redução de custo não óbvias, indo além das ferramentas FinOps existentes. Após 30 dias de análise na conta de *staging*, a ferramenta mapeou uma oportunidade de redução de $200 mil, que foi considerada um resultado bem empolgante.

## Próximos passos

- Lucas Oliveira Bispo e Marina Vital se reunirão para discutir o cálculo da redução de custos nas ações executadas com os "buckets" de S3 de Data em janeiro, pois a redução não foi totalmente identificada na fatura, e para ajustar os processos para os próximos meses.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8MIWpZ0ItVYD52JWSgY7DxIXOAIIigIgABgFCA&detailid=standa
