---
title: Serverless Function - Creditas
date: 2025-10-07
datetime_madrid: "2025-10-07 19:36"
datetime_brt: "2025-10-07 14:36"
source: gemini-meet-notes
drive_id: 1ORoG7CrfSYC5KWHgEk4tZ5vnk3CG976m3WbpN42QwAk
drive_url: null
owner: gabriel.mocelin@creditas.com
language: null
guests: [Aurelio Saraiva, Gabriel Mocelin, Marlon Rodrigo Serra]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2025-10-07_serverless-function-creditas/gemini-pN42QwAk.md
raw_id: reu-2025-10-07-serverless-function-creditas
---

# Serverless Function - Creditas

## Resumo

Aurelio Saraiva apresentou os serviços existentes, "Paron" e "ASS", e anunciou a criação do "CRM Breeder" para comunicação com o Zorro CM, com foco na minimização de dados enviados e comunicação via VIP. Marlon Rodrigo Serra e Gabriel Mocelin questionaram sobre a identificação e atribuição de propostas a consultores, a plataforma de backoffice, e o mecanismo de atualização e atribuição de oportunidades. Gabriel Mocelin e Aurelio Saraiva concordaram em iniciar uma prova de conceito (POC) simples para validar a hipótese, focando na atualização e criação de um único endpoint para todos os dados via upsert.

## Detalhes

- **Visão Geral dos Serviços e Dados** Aurelio Saraiva descreveu os serviços existentes, incluindo "Paron" para dados pessoais e "ASS" para dados de veículos, que se relacionam para formar uma "application" ou proposta. Eles explicaram que cada produto tem suas próprias estéticas, e que os preços e valores de empréstimo e parcelas também são armazenados.
  - **Criação de um Novo Serviço CRM Breeder** Aurelio Saraiva anunciou a criação de um novo serviço, o "CRM Breeder", que será responsável pela comunicação com o Zorro CM. Eles enfatizaram a necessidade de comunicação via VIP para garantir que a informação seja escrita, pois webhooks e eventos não oferecem essa garantia. O processo de comunicação do CRM Breeder será iniciado via evento Cáphca, exigindo que o CRM Breeder escute as alterações na "application" e replique os dados para o Zorro.
  - **Minimização de Dados Enviados para o Zorro** Aurelio Saraiva explicou a intenção de enviar o mínimo de dados possível para o Zorro, evitando a sincronização completa de todas as informações da "application" ou de dados pessoais e de veículos. O objetivo é que esses dados mínimos sejam usados apenas para regras de parametrização e filtragem em filas, como a divisão de filas de crédito em "premium" e "básica" com base em valores de empréstimo ou localização.
  - **Identificação de Propostas e Atribuição de Consultores** Marlon Rodrigo Serra questionou como as propostas seriam identificadas e atribuídas. Aurelio Saraiva explicou que, dentro do Zorro, há a oportunidade, que é inicialmente criada com um usuário global. Um fluxo de trabalho (workflow) é então executado para distribuir essas oportunidades, atribuindo-as a consultores de crédito específicos, como Gabriel Mocelin, com base em critérios como localização e valor da proposta.
  - **Backoffice e Acesso às Oportunidades** Aurelio Saraiva descreveu uma plataforma interna, o backoffice de carteira, utilizada pelos consultores como Gabriel Mocelin, que não tem acesso direto ao Zorro. Essa plataforma faz uma chamada de API usando o CRM Breeder como camada de comunicação para retornar todas as propostas vinculadas ao e-mail do consultor em tempo real. Aurelio Saraiva reconheceu que essa dependência em tempo real pode exigir uma camada de cache para persistir informações e evitar instabilidade.
  - **Mecanismo de Atualização e Atribuição de Oportunidades** Gabriel Mocelin questionou o modelo de atualização das informações no backoffice. Aurelio Saraiva esclareceu que não é um modelo de "pulling", mas sim um refresh da página ou um clique em um botão que aciona uma requisição para buscar os dados. Eles explicaram que a atribuição de oportunidades aos consultores pode ser feita de duas formas: diretamente via workflow no Zorro ou através de um botão "surprise" no backoffice que busca o próximo lead mais prioritário de uma fila, atribuindo-o ao consultor e exibindo os detalhes da proposta.
  - **Flexibilidade na Atribuição de Propostas** Gabriel Mocelin e Aurelio Saraiva discutiram a flexibilidade nos modelos de atribuição de propostas. Aurelio Saraiva afirmou que a ideia é disponibilizar ambos os modelos (atribuição direta ou via filas/surprise) e que ambos funcionam nas conversas que tiveram com o Zorro CM. Eles também abordaram a questão das "tarefas" no Zorro, com Aurelio Saraiva indicando que é necessário entender se essa funcionalidade faz sentido e como ela operaria no contexto das estruturas de crédito.
  - **Próximos Passos e Validação** Gabriel Mocelin propôs que eles, junto com Marlon Rodrigo Serra, iniciassem uma prova de conceito (POC) simples para validar a hipótese, criando uma estrutura mínima para testes via Postman. Aurelio Saraiva concordou, sugerindo que alterassem dados para ver se a atualização funciona, e que a ideia é ter um único endpoint para criação e atualização, enviando sempre todos os dados novamente (upsert). A validação desse contrato de API será o próximo passo antes de avançar com o CRM Breeder.

## Próximos passos

- Aurelio Saraiva vai criar um novo serviço chamado CRM Breeder com um endpoint para replicar alterações de long.
  - Gabriel Mocelin e Marlon Rodrigo Serra vão tentar fazer uma POC criando uma estrutura simples para bater no Postman e validar a hipótese de atualização de dados.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=JgcqS3qCqtAph-PfxN39DxIYOAIIigIgABgFCA&detailid=unspecifi
