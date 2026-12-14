---
title: Comitê FinOps - Sync
date: 2026-04-22
datetime_madrid: "2026-04-22 16:37"
datetime_brt: "2026-04-22 11:37"
source: gemini-meet-notes
drive_id: 1lB0-ONH3aJ9F2wc0Oavdb88vGxfm60WlbUJ8QEj_Hz0
drive_url: "https://docs.google.com/document/d/1lB0-ONH3aJ9F2wc0Oavdb88vGxfm60WlbUJ8QEj_Hz0/edit?usp=drivesdk&ouid=108913238464406425154"
owner: marina.vital@creditas.com.br
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Aurelio Saraiva, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Foundation Tribe, Hithalo Da Silva Borges, Ivan Domingos Francisco, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Varella Tocachelis, Leandro Zacarias, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Matheus Albarello, Paulo Henrique Amorim, Rafael Poltronieri Xavier Borges, Renato Rodrigo Chinaglia, Renato Zannon, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sathya Quatrina, Thyago Ranzula Nemeth, Victor De Macedo Leme, Victor Valar, Willian Dos Reis]
absent: [Augusto Ikuta, Bel Reis, Douglas Oliveira Apolinario, Felipe Dias, Fernanda Romano Teixo, Idamar Bochnia, Igor Oliveira, Leandro Mendes Ferreira, Lucas Oliveira Bispo, Rafael Leonardo, Renato Filippelli, Sergio Orugian Scudelari Telles]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-22_comite-finops-sync/gemini-8QEj_Hz0.md
raw_id: reu-2026-04-22-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Revisão de oportunidades de infraestrutura, atualizações de status de economia e consolidação de custos de plataforma.

**Oportunidades de Otimização**
Ajustes de CPU e memória em instâncias de produção oferecem economias significativas. Identificação de recursos ociosos permite redução de custos operacionais mensais.

**Ações e Upgrades Técnicos**
Atualizações de versões do ElastiCache e EKS estão em progresso. A otimização da configuração de logs reduziu custos operacionais em 9600 dólares.

**Governança e Rateio**
Adoção de planilha centralizada garante visibilidade das economias. Iniciativa de rateio de custos de plataforma aumentará transparência entre as áreas.

## Detalhes

- **Introdução e Orientações Gerais**: Julia Franco Grimaldi iniciou o comitê FINOPS, delineando os tópicos a serem abordados, incluindo oportunidades mapeadas, insights de custos, ações em andamento e finalizadas. Foi reforçada a existência de um canal Slack para atualizações, a necessidade de usar a \*label\* FINOPS no Jira para acompanhamento, e a importância da planilha de sumarização como "fonte da verdade" para todas as ações e reduções de custo.
  - **Oportunidades Mapeadas na Infraestrutura**: Foram identificadas oportunidades de economia na infraestrutura com foco em ajustes de CPU e memória no \*namespace\* CUB System Fintech Prod, que está sob a responsabilidade da \*foundation\*. Outras oportunidades incluem a deleção de instâncias RDS e a remoção de volumes EBS não utilizados, com um \*saving\* total estimado de 7k por mês para essas iniciativas.
  - **\*\*Oportunidades de \*Deployment\* no Cluster de Produção (Tribe Data Engineering)\*\***: Marina Vital destacou um \*deployment\* específico da \*Tribe Data Engineering\* que está requisitando grandes quantidades de CPU e memória (três \*cores\* e 8.5 de memória), mas cujo uso real está significativamente abaixo do solicitado. Foi demonstrado, usando dados do CCM (Cloud Cost Management), que o uso real da API durante um mês não chega perto do que está sendo requisitado, indicando uma oportunidade de ajuste de recursos.
  - **\*\*Identificação do \*Owner\* do Deployment\*\***: Foi discutida a identificação do responsável pelo \*deployment\* 'préq é consignado', que estava inicialmente associado à \*Tribe Data Engineering\*, mas o \*owner\* não foi reconhecido por Leandro Varella Tocachelis. Após a verificação, foi confirmado que o \*deployment\* está classificado sob a \*squad\* de \*machine learning\* (MLE) e foi criado por Felipe Dias, o qual será contatado por Marina Vital para analisar o ajuste de recursos.
  - **Insights de Custo de ElastiCache Sem Uso**: Julia Franco Grimaldi e Marina Vital compartilharam um \*insight\* do CCM sobre instâncias de ElastiCache sem utilização, resultando em um possível \*saving\* de quase $500 por mês. Embora o CCM recomende a exclusão com base na métrica de \*requests\* zeradas, a necessidade de análise foi ressaltada, pois não significa que os caches estão, de fato, sem utilização.
  - **Alinhamento sobre o Upgrade de Versão do ElastiCache**: Marina Vital informou que foi lançado um comunicado e que a planilha de \*caches\* foi atualizada com as versões, visando impedir que novas versões do Creditas subam \*caches\* em versões inferiores a sete. Foi reforçada a necessidade de os times atualizarem o manifesto para a versão 7 ou 7.01, e Julia Franco Grimaldi emitirá um comunicado adicional no canal FINOPS para reforçar o \*upgrade\* de versão.
  - **Ações em Andamento - Upgrade de ElastiCache, Sky Zero e EKS**: Três iniciativas estão em andamento: o \*upgrade\* do ElastiCache, com acompanhamento de economia junto ao time de \*data engineering\*; a \*spike\* Sky Zero, que visa desligar \*workloads\* não críticos nos finais de semana e madrugadas no ambiente \*staging\* para validar economias; e o \*upgrade\* de versão do EKS, que tem o objetivo de eliminar o custo de $350 por mês por \*cluster\* de suporte estendido, com foco na atualização de componentes e pré-requisitos para subir da versão 132 para 134.
  - **Ações Finalizadas - OTel Collector Logs**: Uma ação concluída foi a atualização da configuração de \*logs\* do OTel Collector, que estava exportando lotes pequenos e gerando muitas chamadas PUT Object na API do S3. A atualização da configuração resultou em uma redução de custo mensal estimada em $9.600 a partir de maio, devido à queda do custo de operação de $400 para cerca de $150 por dia.
  - **Ações Finalizadas - Desativação de Serviços e Ajustes de Recursos**: Outras ações finalizadas incluíram a desativação do Security Hub e Inspector no ambiente \*staging\*. A exclusão de quatro das cinco instâncias RDS mais onerosas rendeu um \*saving\* mensal de $1.114. Além disso, o ajuste de recursos de CPU e memória no \*cubicista\* (ambiente \*staging\*) foi concluído, resultando em um \*saving\* mensal de $210.
  - **Projeção de Economia e Necessidade de Tracking**: A economia total mensal projetada, incluindo ações finalizadas e em andamento (excluindo o ElastiCache), é de, no mínimo, $10.000, com uma estimativa total de quase $200.000 anuais. Marina Vital reforçou a importância de todas as \*tribes\* adicionarem suas ações na planilha, pois o \*dashboard\* de acompanhamento baseado na \*label\* Finops Action Item não reflete as tarefas de outros times além de \*data\* e \*foundation\*.
  - **Proposta de Rateio de Custos de Plataforma**: Jefferson Schwantes compartilhou que está em andamento uma proposta de \*showback\* para ratear os custos de plataforma (data e foundation) entre as demais \*tribes\*. Esta iniciativa, que usa um recurso do Datadog, visa dar mais visibilidade ao rateio desses custos, sem impactar o orçamento ou centro de custo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BYw9zZ8COe1E5WGQc-2TDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
