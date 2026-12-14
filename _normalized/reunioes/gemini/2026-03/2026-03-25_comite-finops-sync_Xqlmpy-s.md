---
title: Comitê FinOps - Sync
date: 2026-03-25
datetime_madrid: "2026-03-25 15:51"
datetime_brt: "2026-03-25 11:51"
source: gemini-meet-notes
drive_id: 1OQhZ3C2TCc9Zdqqx4p4DoJxCdH9emXbDIizXqlmpy-s
drive_url: "https://docs.google.com/document/d/1OQhZ3C2TCc9Zdqqx4p4DoJxCdH9emXbDIizXqlmpy-s/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Aurelio Saraiva, Bel Reis, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Foundation Tribe, Idamar Bochnia, Igor Oliveira, Ivan Domingos Francisco, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Mendes Ferreira, Leandro Varella Tocachelis, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Matheus Albarello, Mirella Rodrigues, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Rodrigo Chinaglia, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sone, Thyago Ranzula Nemeth, Victor Valar]
absent: [Augusto Ikuta, Felipe Dias, Fernanda Romano Teixo, Leandro Zacarias, Paulo Henrique Amorim, Renato Filippelli, Renato Zannon, Sergio Orugian Scudelari Telles]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-25_comite-finops-sync/gemini-Xqlmpy-s.md
raw_id: reu-2026-03-25-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

A reunião quinzenal de FinOps revisou 6 oportunidades de otimização de infraestrutura e detalhou grandes economias alcançadas por meio de ações concluídas.

**Otimização de Infraestrutura Mapeada**
6 oportunidades principais de otimização foram mapeadas, priorizando a redução de 6 mil em custos de log e o upgrade do ElastiCache para cessar um custo mensal de $3400 em suporte estendido.

**Anomalias e Recomendações CCM**
Foi identificado um aumento de custo anômalo de $387 no AWS Bedrock em 1 semana, demandando investigação com os times de MLE e Brain. A funcionalidade CCM recomenda reduções de reserva de CPU e memória em containers, com potencial de 70% de economia em 1 aplicação de auto equity.

**Ações Concluídas e Economias**
A desativação de um cluster EMR ocioso foi a principal decisão, gerando uma economia de aproximadamente $34.000 por ano. O total de economias anuais estimadas, incluindo ações em andamento e mapeadas, alcança 278 mil.

## Detalhes

- **Introdução e Logística da Reunião FinOps**: Marina Vital iniciou a agenda quinzenal da SINC de FinOps, focada em oportunidades de otimização de custos e insights observados nas semanas anteriores. As reuniões também incluem o status das ações em andamento e finalizadas pela AWS, seguidas por um espaço aberto para discussão, colaboração, e a apresentação de casos.
  - **Canais de Comunicação e Rastreamento de Ações**: Foi reforçada a importância do canal FinOps no Slack para dúvidas e discussões relacionadas a custos, bem como o uso da \*label\* \`finops action item\` nos tickets do Jira para rastrear atividades de otimização de custos, tanto em andamento quanto em \*backlog\*. Além disso, uma planilha de ações, disponível no Slack, é usada para resumir todas as atividades e seus impactos financeiros mensais e anuais.
  - **Oportunidades de Otimização em Infraestrutura**: Seis oportunidades principais relacionadas à infraestrutura foram mapeadas, incluindo a otimização do envio de logs do OpenTelemetry Collector, que visa uma redução de cerca de 6 mil. Outra prioridade é o \*upgrade\* do ElastiCache, pois a empresa está pagando um custo mensal de $3400 por suporte estendido desde fevereiro, uma vez que algumas versões atingiram o fim do suporte padrão da AWS.
  - **Detalhes do Upgrade do ElastiCache**: Manoel Jose De Freitas Neto perguntou sobre o suporte estendido, e Marina Vital explicou que é o custo cobrado pela AWS para continuar suportando versões de produtos que passaram da data de suporte padrão. A ação de otimização é fazer o \*upgrade\* da versão (idealmente para a versão 7) para cessar o pagamento, embora a equipe esteja analisando as documentações para evitar quebras e garantir que as aplicações não sejam impactadas.
  - **Outras Ações Mapeadas e Recomendações de RDS**: Outras atividades mapeadas incluem a desativação do Security Hub e do Inspector no ambiente de \*staging\*, ajustes de CPU e memória nos \*namespaces\* do kube-system em produção, e a remoção de volumes DBS e instâncias RDS não utilizadas. Julia Franco Grimaldi mencionou uma lista de instâncias RDS obsoletas, incluindo um banco de dados de teste na conta de produção que estava custando cerca de 600 por mês.
  - **Análise de Otimização de Containers via CCM**: Julia Franco Grimaldi apresentou a funcionalidade de recomendações do CCM para \*deployments\* de containers, que agrupa potenciais economias por \*tribe\*. O CCM baseia suas recomendações na utilização de CPU e memória em uma janela de 8 dias e pode sugerir a redução da reserva de recursos para obter economias significativas, como o exemplo de 70% de economia mensal em uma aplicação de auto equity.
  - **Anomalia de Custo com o AWS Bedrock**: Foi identificado um \*insight\* sobre o uso do Bedrock, que teve um aumento de custo anômalo entre 11 e 16 de março, totalizando $387 em uma semana, em contraste com o uso anterior quase zerado. Jefferson Schwantes e Rafael Leonardo sugeriram investigar o uso junto aos times de MLE e Brain para entender a fonte do consumo e avaliar oportunidades de desconto, já que o consumo pode se tornar constante.
  - **Análise do Consumo do Modelo Bedrock e Responsabilidades de Acompanhamento**: Manoel Jose De Freitas Neto observou que a utilização estava concentrada no modelo Claude v4, sugerindo que modelos mais simples e baratos poderiam ser usados para certas instruções. Marina Vital planeja abrir uma \*thread\* no Slack para discutir as observações sobre o Bedrock, envolvendo o time de MLE, especificamente Alexandre Keller, que também é o novo ponto de contato para o acompanhamento do suporte estendido do RDS, sucedendo Cleonice Dos Santos Cavalcante.
  - **Ações em Andamento e Status do RDS Hermes**: Duas ações estão em andamento: o ajuste de CPU e memória no \*namespace\* do Cubesystem em \*staging\* (com economia esperada de $400 por mês) e a atualização da instância de RDS Hermes. O status do RDS Hermes foi transferido para Alexandre Keller, e Marina Vital abrirá uma \*thread\* para buscar um \*update\*.
  - **Ações Finalizadas em Março (Desativação de Cluster EMR)**: Uma ação finalizada em março foi a desativação de um cluster EMR ocioso, identificada após uma anomalia de faturamento. Esta desativação resultou em uma economia diária de $98 (aproximadamente $2.900 por mês ou $34.000 por ano), destacando a importância do comitê para identificar desperdícios.
  - **Ações Finalizadas em Março (Métricas do CloudWatch)**: Outra ação finalizada foi a desativação da coleta de métricas do CloudWatch, que não gerou o impacto esperado de $900 em economias mensais. A equipe encerrou esta \*task\* e abriu uma nova para investigar a origem das requisições na API do CloudWatch para otimizar o consumo diretamente na fonte.
  - **Total de Economias e Próximos Passos**: Somando todas as ações em andamento, finalizadas e oportunidades mapeadas, o total de economias anuais estimadas é de 278 mil. Marina Vital encorajou os participantes a continuarem compartilhando ações e usando a \*label\* de rastreamento FinOps, e Jefferson Schwantes reiterou o espaço aberto para discussões e \*drill downs\* em dados específicos de \*tribes\*.
  - **Demonstração de Uso do CCM para Recomendações**: Marina Vital demonstrou como acessar as recomendações de otimização de custos no CCM, que está disponível na conta Creditas Prod, e como agrupar as visualizações por \*tribe\* usando a \*tag\* \`creditras.io/tribe\`. Foi usado o exemplo da \*tribe\* FinOps, mostrando que há 28 \*deployments\* com potencial de economia, como um com 82% de \*saving\* potencial.
  - **Análise Detalhada de Recomendações de Recursos**: A demonstração continuou mostrando como o CCM sugere a redução drástica do \*request\* de CPU, de 1000 milicores para 50, em um \*deployment\*. Marina Vital explicou que, no Kubernetes, o custo é baseado no que é reservado (\*request\*) e não apenas no que é usado, o que pode levar a um alto custo \*idle\*.
  - **Uso do Data Dog e CCM para Análise de Longo Prazo**: Foi mostrado que, embora a seção de Recomendações do CCM use uma janela curta de 8 dias, é possível estender o período de análise de consumo dentro da seção de \*Containers\* do CCM ou usando o Data Dog para confirmar se o ajuste de recurso faz sentido em uma janela de tempo maior (por exemplo, um mês). A análise de métricas mostrou que, mesmo nos picos, a utilização de recursos estava muito abaixo do que estava sendo requisitado.

## Próximos passos

- Manoel Jose De Freitas Neto irá olhar as oportunidades na parte de recomendações do CCM para Finops e, se fizer sentido, criar a tarefa no Gira e incluir a label Finops action item.
  - Marina Vital irá abrir uma thread no canal de Finops para (1) coletar observações sobre as oportunidades de consumo do Bad Rock, (2) incluir Alexandre Keller (MLE time) na discussão e (3) comentar sobre a instância dos anões (RDS de teste).
  - Manoel Jose De Freitas Neto irá compartilhar na thread as observações sobre a utilização de modelos mais caros (como o Claude 4) no Bad Rock.
  - Marina Vital irá abrir uma thread para obter o status da instância RDS do Hermes com Alexandre Keller.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xOY2DOcc9P-_BugkoLFGDxIQOAIIigIgABgFCA&detailid=standa
