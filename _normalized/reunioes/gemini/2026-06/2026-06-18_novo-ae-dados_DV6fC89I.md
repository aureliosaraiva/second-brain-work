---
title: Novo AE <> dados
date: 2026-06-18
datetime_madrid: "2026-06-18 20:58"
datetime_brt: "2026-06-18 15:58"
source: gemini-meet-notes
drive_id: 1yaT2ZZHttyM66eRPm1uHy0FqO4i_9Ux017NDV6fC89I
drive_url: "https://docs.google.com/document/d/1yaT2ZZHttyM66eRPm1uHy0FqO4i_9Ux017NDV6fC89I/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Damares Gois, Daniely Luz Santos, Elisama Santana Freitas, Ivan Domingos Francisco, Kauann Henrique De Oliveira, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Marina Prevot, Matheus Andrade, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Gomes Felipe, Yasmin Alves]
absent: [Ana Peres, Fabricio D'Morison Da Silva Marinho, Felipe Garcia De Oliveira, Max Barroso, Raul Sobota, Victor Valar]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-18_novo-ae-dados/gemini-DV6fC89I.md
raw_id: reu-2026-06-18-novo-ae-dados
---

# Novo AE <> dados

## Resumo

Reunião definiu a estruturação de dados do TopUp visando integração à arquitetura e ao sistema Braze.

**Estruturação de Dados TopUp**
Definiu-se a necessidade de estruturar dados até junho para integrar o TopUp à nova arquitetura de crédito. O grupo identificou a falta de eventos transacionais específicos como obstáculo crítico.

**Mapeamento e Identificação**
Consolidou-se a necessidade de parâmetros distintivos para diferenciar TopUp de First Loan em eventos. O time utilizará o produto de dados para integrar informações ao CRM com eficiência.

**Fluxos e Implementação**
Decidiu-se que a comunicação transacional será migrada para a plataforma Braze utilizando eventos de fluxo. O grupo consolidará as necessidades em um documento único para validação técnica.

## Detalhes

- **Objetivo da Reunião - Estruturação de Dados TopUp**: Tatiana Nogueira estabelece a necessidade de estruturar os dados para o produto "TopUp" até o final de junho, visando a implementação na nova arquitetura de crédito. O desafio principal é a falta de uma estrutura de dados definida e a necessidade de compreender se o fluxo para TopUp requer eventos exclusivos ou se pode utilizar a infraestrutura existente de "First Loan".
  - **Mapeamento de Dados e Dores do Time**: Paula Carolina Silva relata que a equipe está mapeando os dados essenciais com base em relatórios e automações da área de AutoEquity. A principal dificuldade identificada é a falta de eventos específicos para o fluxo transacional de TopUp, o que impede a criação de réguas de comunicação personalizadas para leads com características particulares.
  - **Fluxo de Esteira e Eventos**: Renan Santos esclarece que, na nova esteira, o TopUp passará pelo mesmo fluxo de originação de crédito, mas com variações de perfil e etapas. Os eventos serão disparados com base na conclusão de etapas (Step Created), mas há a possibilidade de serem necessárias etapas específicas para TopUp, exigindo clareza sobre se serão necessários novos nomes de eventos ou parâmetros distintivos.
  - **Necessidade de Identificação de Leads**: Marina Prevot e Vinicius Gomes Felipe enfatizam a necessidade crítica de incluir um parâmetro que identifique se o evento pertence a um "TopUp" ou "First Loan". Esta distinção é fundamental para que as equipes de mídia paga e CRM realizem a negativação ou segmentação correta, evitando comunicações inadequadas.
  - **Armazenamento de Informações e Produto de Dados**: Renan Santos sugere que as informações de originação devem estar contidas na Loan Application (LAP). Marina Prevot defende que, como nem todos os dados (como "Good Standing") provêm de eventos, é necessário criar um produto de dados para TopUp, integrando a equipe de dados (Dani) para garantir que as informações necessárias ao CRM estejam disponíveis.
  - **Validação de Erros e Pormenores Estruturais**: Lucas Satiro expressa preocupação com a necessidade de monitorar erros no processo e validar taxas, assegurando que o fluxo de TopUp (como leads PA ou PN) esteja operando conforme o planejado e alinhado com as estratégias de crédito.
  - **Alinhamento Técnico e Organização de Fórum**: Tatiana Nogueira se compromete a consolidar as necessidades levantadas pelos participantes e realizar uma reunião técnica específica com desenvolvedores (incluindo Edu, Renan Santos e Ronaldo Dias) para definir a implementação técnica e o mapeamento dos eventos.
  - **Comunicação Transacional e Braze**: Discute-se a transição para a plataforma Braze para a comunicação transacional. Vinicius Gomes Felipe aponta que, se a disponibilidade dos dados estiver garantida, o objetivo é que os novos fluxos já nasçam na Braze, utilizando os eventos mapeados.
  - **Gestão de Fluxos de Refluxo**: Tatiana Nogueira explica que o portal "Hub" centralizará a experiência do cliente, inclusive em casos de pendências ou refluxos. Renan Santos detalha que os eventos de refluxo utilizarão a dinâmica de "Step Created" com marcações de status, permitindo que a comunicação seja personalizada para orientar o cliente na correção de erros.
  - **Categorização de Perfis (Quitados e Segunda Garantia)**: Paula Carolina Silva e Tatiana Nogueira discutem se perfis como "Quitados" (que pagaram o contrato anterior) e "Segunda Garantia" devem ser tratados como TopUp ou First Loan. Renan Santos esclarece que, do ponto de vista de orquestração de fluxo, eles operam como First Loan, embora possam exigir diferenciações futuras na análise de crédito.
  - **Consolidação de Mapeamento de Dados**: Tatiana Nogueira, Paula Carolina Silva e Lucas Satiro concordam em consolidar a planilha de dados em um único documento. Paula Carolina Silva se encarrega de adicionar as informações faltantes, permitindo que Tatiana Nogueira verifique o que é exclusivo de TopUp e o que é compartilhado com First Loan antes da implementação.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0UdzMJMPsOnx40ONAtGrDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
