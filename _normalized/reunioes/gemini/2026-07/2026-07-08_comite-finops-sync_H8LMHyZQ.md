---
title: Comitê FinOps - Sync
date: 2026-07-08
datetime_madrid: "2026-07-08 16:44"
datetime_brt: "2026-07-08 11:44"
source: gemini-meet-notes
drive_id: 1wYnH3x_aeaJBqF3J8nE5rvEZzicanzehL-BH8LMHyZQ
drive_url: "https://docs.google.com/document/d/1wYnH3x_aeaJBqF3J8nE5rvEZzicanzehL-BH8LMHyZQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Felipe Streese Evangelista, Fernanda Romano Teixo, Foundation Tribe, Giovanna Almeida Sousa, Hithalo Da Silva Borges, Igor Oliveira, Jefferson Schwantes, Jessica Bazilio, Jonattas Pedroso, Julia Chiba, Julia Franco Grimaldi, Leandro Varella Tocachelis, Leandro Zacarias, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Mateus Malvar, Matheus Albarello, Olívia Gabardo, Paulo Henrique Amorim, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sathya Quatrina, Thyago Ranzula Nemeth, Victor De Macedo Leme, Victor Valar, Vinicius Rodrigues, Willian Dos Reis]
absent: [Adriano Goncalves Da Silva, Chinnon Santos, Felipe Dias, Idamar Bochnia, Ivan Domingos Francisco, Rafael Leonardo, Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-08_comite-finops-sync/gemini-H8LMHyZQ.md
raw_id: reu-2026-07-08-comite-finops-sync-2
---

# Comitê FinOps - Sync

## Resumo

Revisão da fatura de junho consolidou redução de custos via gestão de observabilidade e governança de aplicações.

**Revisão do faturamento mensal**
A fatura totalizou 581 mil, mantendo estabilidade em relação ao mês anterior. Foi definido que a planilha oficial de FinOps será a fonte única de verdade para controle de custos.

**Análise técnica de custos**
Reduções no Kubernetes geraram economias significativas, enquanto instâncias de Amazon Simple Storage Service elevaram gastos em ambientes de teste. O mês atingiu recorde de 15.291 em reduções validadas.

**Otimização de métricas e governança**
Custos de infraestrutura aumentaram devido ao volume de hosts no Datadog. A governança foi reforçada através da limpeza de aplicações órfãs e padronização de etiquetas para recursos.

## Detalhes

- **Abertura e conversas iniciais**: A reunião começou com uma breve interação casual entre os participantes, incluindo Evandro Chimatti de Camargo, Julia Franco Grimaldi, Giovanna Almeida Sousa, Ludmila Chagas, Aurelio Saraiva, Hudson Douglas Pereira e Antonio Gean Rodrigues De Sousa.
  - **Problemas técnicos no Google Meet**: Durante o início da chamada, Jeferson Silva (Jef), Julia Franco Grimaldi, Antonio Gean Rodrigues De Sousa e outros participantes discutiram um bug na interface do Google Meet que impedia a visualização dos nomes dos colaboradores na tela, sendo este um comportamento atípico do sistema.
  - **Introdução ao Comitê de FinOps**: Julia Franco Grimaldi iniciou a reunião oficial focada na revisão da fatura de junho. Foi reforçada a importância de utilizar o canal de Slack para comunicações, a necessidade de adicionar a label específica de FinOps nas tarefas do Jira para possibilitar o rastreamento, e a obrigatoriedade de registrar todas as ações de redução de custos na planilha oficial de FinOps, descrita como a fonte da verdade para a equipe.
  - **Visão geral do faturamento de junho**: A fatura de junho totalizou 581 mil, mantendo estabilidade com variação de 0% em comparação ao mês de maio. Julia Franco Grimaldi destacou que, considerando que junho possui um dia a menos que maio, o custo manteve-se estável.
  - **Divisão de custos por Organization e contas**: Na Creditas Organization, o custo foi de 527 mil, representando um aumento de 0,4%, enquanto a SCD registrou uma diminuição de 2,5%, totalizando 54 mil. Entre as contas de maior impacto, o Bank Fácil teve redução de 0,4%, a Creditas Prod apresentou aumento de 3,9%, e a conta de Staging registrou um aumento de 16,9% devido a um erro técnico na Foundation relacionado ao S3.
  - **Análise de custos por serviços**: Nos principais serviços, o Redshift teve uma diminuição de 5%, impulsionada pela redução no uso de concurrency scaling e snapshots, embora tenha havido um aumento no uso de Redshift Serverless. O S3 registrou um aumento de 17%, influenciado por requisições em buckets de dados e pelo processamento de logs em Staging.
  - **Redução em EKS**: O custo de EKS apresentou uma queda de 79% em relação a maio. Jeferson Silva (Jef) liderou a atualização dos clusters de Kubernetes, eliminando a cobrança por suporte estendido, o que gerou uma economia de 22.216.
  - **Custos por Tribes**: As tribos de Data e Foundation concentraram os maiores custos de plataforma. A Foundation registrou 72,5 mil (aumento de 1%) e a Data fechou com 299 mil (redução). Outras tribos relevantes incluíram Insurance (69 mil, redução de 5%), Home Equity (15 mil) e Infosec (12,6 mil).
  - **Detalhes de custos em Data Engineering e Foundation**: Em Data Engineering, o custo do Redshift caiu, enquanto o S3 subiu para 66,2 mil devido a operações no Data Lake. Em Foundation, a redução em EC2 e EKS foi compensada pelo aumento de custos em instâncias spot e S3, este último impactado por uma transição de logs do OpenTelemetry Collector que gerou requisições tier 3 inesperadas.
  - **Ações de redução finalizadas**: O mês de junho registrou um recorde de redução total de 15.291. As iniciativas incluíram a deleção de snapshots manuais do Redshift, a desativação de Net Gateway para acesso ao S3, e a exclusão de buckets órfãos do Kubecost. A meta de redução de 55 mil mensais atingiu 77% de progresso, restando 12.800 para o objetivo.
  - **Insights de custos no Datadog**: Joseph Lopes apresentou os dados do Datadog para junho, totalizando 54 mil. Comparado a maio, houve um gasto proporcionalmente maior considerando que junho possui um dia a menos. O custo com logs foi de 16,7 mil, mas apresentou uma redução de 17% devido a ações nos projetos Hermes e WhatsApp.
  - **Aumento de custos em infraestrutura e APM**: Joseph Lopes identificou um aumento no número de hosts do Kubernetes, o que elevou os custos de infraestrutura em 26% e APM em 22% em relação a maio, uma vez que o Datadog contabiliza recursos com base no número de nodes.
  - **Estratégias de otimização e alertas no Datadog**: Joseph Lopes e o time de Observability implementaram a redução de métricas de alta cardinalidade e o gerenciamento de índices para conter custos. O foco futuro, em colaboração com a equipe de Platform Engineering, será investigar como reduzir o número de nodes do Kubernetes e implementar alertas de custo proativos para evitar picos inesperados.
  - **Gestão de aplicações órfãs**: Aurelio Saraiva discutiu a iniciativa de revisar o catálogo de aplicações e remover sistemas sem uso. Aurelio Saraiva identificou que havia cerca de 60 aplicações rodando sem informações no catálogo do Backstage e está trabalhando para sincronizar esses dados e registrar as remoções na planilha de FinOps.
  - **Melhorias na governança e catálogo**: Ingrid Rosselis detalhou planos para aprimorar o Creditas Operator, permitindo identificar repositórios arquivados no GitHub para futuras automações de desligamento de recursos. A discussão abordou o desafio de namespaces ou recursos da AWS que permanecem ativos mesmo após o arquivamento de um repositório.
  - **Padronização e identificação de recursos**: Joseph Lopes destacou a dificuldade de mapear custos de aplicações sem tags definidas. Para solucionar isso, a equipe de Observability está criando documentações e documentos de design (ADRs) para orientar os times na identificação de proprietários de serviços durante o deploy. Aurelio Saraiva mencionou que está em andamento um processo de classificação do ecossistema que será aplicado via pull request analyzer, garantindo que toda aplicação tenha classificação e contexto definidos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=JSnDfusFIdlp7qO015TrDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
