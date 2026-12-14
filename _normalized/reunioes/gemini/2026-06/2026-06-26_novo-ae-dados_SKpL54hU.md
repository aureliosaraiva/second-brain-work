---
title: Novo AE <> dados
date: 2026-06-26
datetime_madrid: "2026-06-26 20:47"
datetime_brt: "2026-06-26 15:47"
source: gemini-meet-notes
drive_id: 1o2hg8nU5Ml345TKn5dE3HDdR2XQPlJzGIgPSKpL54hU
drive_url: "https://docs.google.com/document/d/1o2hg8nU5Ml345TKn5dE3HDdR2XQPlJzGIgPSKpL54hU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Ana Peres, Daniely Luz Santos, Elisama Santana Freitas, Ivan Domingos Francisco, Kauann Henrique De Oliveira, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Marina Prevot, Matheus Andrade, Max Barroso, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Valar, Vinicius Gomes Felipe, Yasmin Alves]
absent: [Aurelio Saraiva, Damares Gois, Fabricio D'Morison Da Silva Marinho, Felipe Garcia De Oliveira]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-26_novo-ae-dados/gemini-SKpL54hU.md
raw_id: reu-2026-06-26-novo-ae-dados
---

# Novo AE <> dados

## Resumo

Reunião de integração de esteiras e estratégia de dados para o produto TopUp com alinhamento de modelagem.

**Integração e Eventos Técnicos**
A equipe planeja unificar a análise de crédito em uma estrutura de eventos única. A emissão de eventos reais de rejeição ocorrerá após a integração total no novo orquestrador.

**Estratégia de Dados TopUp**
A coexistência de origens de dados será mantida durante a migração para a nova arquitetura. A identificação de clientes TopUp ocorrerá através do campo de tipo de operação na estrutura da Low Application.

**Eficiência e Modelagem Analytics**
O detalhamento de casos de uso é essencial para otimizar a modelagem de dados e custos de processamento. Ficou decidido incluir o valor do crédito aprovado nos eventos de criação de etapas.

## Detalhes

- **Integração de PQ e AC na Nova Esteira**: Renan Santos esclareceu que, atualmente, o orquestrador não processa a etapa de Pré-Qualificação (PQ), motivo pelo qual não existe uma etapa de rejeição na nova esteira. A equipe planeja, futuramente, unificar a análise de crédito em uma estrutura de eventos única que contemple tanto a PQ quanto a AC (Análise de Crédito).
  - **Tratamento de Eventos de Rejeição**: Marina Prevot e Renan Santos discutiram a emissão de eventos. Ficou esclarecido que, embora a pequena esteira emita atualmente um evento como um procedimento de controle ("fake"), a implementação de eventos de rejeição reais ocorrerá quando o processo for totalmente integrado ao novo orquestrador.
  - **Estratégia de Dados para TopUp**: Tatiana Nogueira introduziu a necessidade de estruturação de dados para o produto "TopUp". Daniely Luz Santos explicou que o cálculo de pré-aprovados é realizado pelo time do "Tega", e que o foco da discussão é o acompanhamento do funil e da experiência do cliente nessa jornada.
  - **Coexistência de Fontes de Dados para TopUp**: Vinicius Gomes Felipe e Daniely Luz Santos confirmaram que, durante a migração para a nova arquitetura, duas origens de dados precisarão coexistir. A tabela "Tempestes", gerida pelo time de Estratégia de Crédito, continuará sendo utilizada para a busca de pré-aprovados enquanto a nova arquitetura é desenvolvida.
  - **Arquitetura e Handoff do Fluxo TopUp**: Tatiana Nogueira e Rodrigo Silva De Carvalho discutiram a necessidade de eliminar processos manuais, como o uso de planilhas, na nova estrutura de TopUp. Rodrigo Silva De Carvalho assumiu a responsabilidade de revisar o fluxo de handoff da esteira antiga para a nova, visto que a arquitetura ideal ainda não foi finalizada.
  - **Rastreamento da Experiência e Funil TopUp**: Daniely Luz Santos, Tatiana Nogueira e Lucas Satiro abordaram como rastrear o funil de TopUp. A equipe definiu que a identificação de clientes TopUp ocorrerá através da estrutura da "Low Application" (LAP), utilizando um campo de "tipo de operação".
  - **Necessidade de Definição de Casos de Uso**: Daniely Luz Santos ressaltou a importância de as equipes detalharem os casos de uso para cada dado solicitado. Ao entender exatamente para quais relatórios ou análises os dados serão utilizados, a equipe de dados pode realizar a modelagem e o cruzamento de tabelas de forma mais eficiente, reduzindo a complexidade de consultas e custos de processamento.
  - **Modelagem de Dados e Eficiência**: Daniely Luz Santos explicou que, ao conhecer os casos de uso, é possível criar tabelas já cruzadas, evitando que cada pessoa precise repetir cruzamentos complexos individualmente. O objetivo é tornar a modelagem agnóstica e eficiente, permitindo que a equipe de análise consuma os dados diretamente através de consultas simplificadas.
  - **Status da Análise de Dados para Analytics Growth**: Vinicius Gomes Felipe e Daniely Luz Santos conversaram sobre o status das tabelas de "Analytics Growth" e "Lead Returning". Ficou estabelecido que o trabalho de modelagem para essas tabelas já está em andamento, visando substituir os processos atuais que utilizavam tabelas temporárias.
  - **Identificação de TopUp na Estrutura de Dados**: Renan Santos e Daniely Luz Santos esclareceram que a marcação de TopUp estará disponível na estrutura da "Low Application" (LAP). A informação não será um parâmetro booleano em todos os eventos, mas sim um campo de "tipo de operação" (utilizando uma enumeração) gravado na "Low Application" a partir da versão 4.
  - **Planejamento para Definição dos Casos de Uso**: Tatiana Nogueira solicitou que as equipes finalizassem o detalhamento dos casos de uso para garantir o planejamento do terceiro trimestre. Daniely Luz Santos e Lucas Satiro planejaram uma reunião de 30 minutos para alinhar esses requisitos técnicos.
  - **Inclusão do Valor de Crédito Aprovado**: Marina Prevot e Tatiana Nogueira destacaram a necessidade de disponibilizar o valor do crédito aprovado em tempo real para comunicação via CRM. Renan Santos concordou em incluir essa informação no evento de criação de etapa ("step created"), observando que o campo poderá ser nulo em cenários onde o valor não se aplica.
  - **Fluxo de Aprovação Automática versus Backoffice**: Vinicius Gomes Felipe questionou a distinção entre eventos de aprovação automática e aprovação via backoffice. Tatiana Nogueira explicou que o valor do crédito pode variar após a análise de backoffice (por exemplo, em casos de home equity), e que a comunicação ao cliente precisará ser ajustada conforme essas atualizações, mantendo o valor na estrutura do evento para garantir consistência.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=C_PtTnS7mxsU2jfWFWMEDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
