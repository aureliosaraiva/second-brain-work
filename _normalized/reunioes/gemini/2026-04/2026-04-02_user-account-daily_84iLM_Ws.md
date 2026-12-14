---
title: "[User Account] Daily"
date: 2026-04-02
datetime_madrid: "2026-04-02 14:44"
datetime_brt: "2026-04-02 09:44"
source: gemini-meet-notes
drive_id: 1RT3yUoWBkiW0ki348cQAr7y3G2Uxa_BHmNd84iLM_Ws
drive_url: "https://docs.google.com/document/d/1RT3yUoWBkiW0ki348cQAr7y3G2Uxa_BHmNd84iLM_Ws/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Andre Da Silva Cardoso]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-02_user-account-daily/gemini-84iLM_Ws.md
raw_id: reu-2026-04-02-user-account-daily-2
---

# [User Account] Daily

## Resumo

A revisão técnica cobriu testes de integração frontend-BFF, refatoração de providers e a investigação de erros de validação e criação de LAP, resultando na decisão de simplificar o esquema de dados.

**Status da Integração Frontend-BFF**
Os testes iniciais focaram na integração frontend-BFF, corrigindo erros de ambiente e polling, embora a validação do redirecionamento para telas de confirmação ou rejeição ainda estivesse pendente. A refatoração dos providers, unificando-os em um app provider, facilitou o teste bem-sucedido de criação.

**Validação de Pix e Estrutura Root**
Foi levantada a preocupação sobre a validação de Pix, que depende de uma aplicação externa (BSP), e a dificuldade em rastrear problemas via CAFKA. A estrutura do módulo root, que simula o orquestrador web para desenvolvimento local, foi detalhada por gerenciar as custom props para os microfrontends.

**Remoção de Campos no Schema**
O erro 2011 durante a criação da LAP foi rastreado à ausência do campo 'validation ID' na resposta do post de criação. Foi decidido remover o campo 'validation ID' do schema no frontend e subsequentemente no BFF, pois ele não é essencial para o frontend.

## Detalhes

- **Discussão Inicial e Atualização de Status**: Rudolfo Borges Oliveira e Thiago Kido iniciaram a reunião, com Rudolfo Borges Oliveira mencionando que estava sem câmera e compartilhando o status de seus testes, os quais foram focados na integração do \*frontend\* com o BFF. Rudolfo Borges Oliveira relatou que corrigiu um erro simples de ambiente e outro de \*polling\* que estava estourando o tempo. Eles confirmaram que o retorno do \*polling\* está ok, mas o redirecionamento para as telas de confirmação ou de tentativa em caso de rejeição ainda não foi validado devido à ausência de uma \*branch\*.
  - **Refatoração de Providers e Unificação**: Rudolfo Borges Oliveira achou a questão dos \*providers\* confusa e realizou uma refatoração, unificando vários \*providers\* em um só chamado \`app provider\` para simplificar internamente o entendimento. A unificação e refatoração facilitaram o teste de criação bem-sucedida, e eles conseguiram testar a criação com sucesso.
  - **Gerenciamento da Branch de Stage e Erros de Troca de Campo**: Thiago Kido mencionou que estava resetando a \*branch\* de \*stage\* para evitar problemas, pois a \*branch\* dele continha campos adicionais e estava trocando 'validation' por 'trusted', o que causava quebras ao tentar recuperar uma LAP antiga em \*stage\*. Eles acompanharam alguns erros que ocorreram durante a subida, relacionados às trocas de campos, e a dúvida principal era se os eventos estavam sendo recebidos corretamente.
  - **Questão da Validação de Pix e Dependências Externas**: Thiago Kido levantou a preocupação de que talvez não estivesse havendo validação de Pix naquele horário por meio do \*decision engine\*, uma vez que essa validação é operada por uma aplicação externa da BSP. Eles notaram que descobrir a causa dos problemas de validação na aplicação, que envolve o CAFKA, havia sido demorado.
  - **Estrutura do Módulo Root e Custom Props**: Rudolfo Borges Oliveira explicou a estrutura do \`root\`, que simula o papel do \*web\* (orquestrador) localmente no ambiente de desenvolvimento, e não existe em produção. Eles detalharam que o \*web\* é responsável por passar as propriedades compartilhadas (\*custom props\*) para os microfrontends, incluindo \*access token\*, o cliente Transak, e as funções de \*callback\* como \`onComplete\` e \`onError\`.
  - **Configuração e Acesso em Ambiente de Desenvolvimento**: Para o desenvolvimento, o \`root\` obtém o \*access token\* e a LAP via \*environments\*, e funções de \*callback\* são apenas logadas, embora Rudolfo Borges Oliveira considerou criar uma tela simples de conclusão ou erro para melhor sinalização. Para acessar o ambiente de \*staging\* localmente, eles usam um \*proxy\* configurado no VIT, que manipula a \*Origin\* para contornar problemas de CORS, uma configuração que é exclusiva do desenvolvimento.
  - **Debugging de Erros na Criação da LAP**: Durante os testes, ocorreu um erro 2011 ao tentar criar uma LAP, o que parecia ser um erro no \*frontend\*, possivelmente relacionado à refatoração dos \*providers\*. Eles observaram que a LAP já estava sendo aprovada, indicando que o problema estava na resposta ou no redirecionamento do \*frontend\*.
  - **Problema com o Campo 'Validation ID' no Response**: David Alves Pereira e Rudolfo Borges Oliveira identificaram um problema no \*response\* do \*post\* de criação, onde o campo 'validation ID' não estava vindo e o \*frontend\* estava esperando um valor de \*string\*, causando o erro. Eles concordaram que o 'validation ID' não é essencial para o \*frontend\*, sendo usado apenas no \*backend\* para validação de eventos, e discutiram a possibilidade de remover esse campo do \*response\* tanto no \*frontend\* quanto no BFF.
  - **Decisão sobre a Remoção de Campos no Schema**: A discussão final confirmou que o campo 'validation ID' não é utilizado em nenhuma parte do \*frontend\* para fins de estado ou lógica. Eles decidiram que a melhor solução seria remover o campo do \*schema\* no \*frontend\* e depois removê-lo do BFF, já que ele não é um dado essencial.

## Próximos passos

- \[Rudolfo Borges Oliveira\] Remover Campos: Remover campos validation ID e trusted ID do esquema de front-end.
  - \[David Alves Pereira\] Ajustar BFF: Remover campos validation ID e trusted ID do esquema de resposta do BFF.
  - \[Rudolfo Borges Oliveira\] Separar Esquemas: Separar definições dos esquemas de BFF e Front-end.
  - \[Rudolfo Borges Oliveira\] Criar Tela: Desenvolver tela simples no root para exibir status de conclusão ou erro.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rtKsCk2Ejt-PmBkWv4KBDxIPOAIIigIgABgFCA&detailid=standa
