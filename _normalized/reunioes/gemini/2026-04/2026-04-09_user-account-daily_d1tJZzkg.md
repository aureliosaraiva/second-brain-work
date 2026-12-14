---
title: "[User Account] Daily"
date: 2026-04-09
datetime_madrid: "2026-04-09 15:50"
datetime_brt: "2026-04-09 10:50"
source: gemini-meet-notes
drive_id: 1amI1FAcfjWDGTuCdfFTc4wtIowRC1SPQl20d1tJZzkg
drive_url: "https://docs.google.com/document/d/1amI1FAcfjWDGTuCdfFTc4wtIowRC1SPQl20d1tJZzkg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-09_user-account-daily/gemini-d1tJZzkg.md
raw_id: reu-2026-04-09-user-account-daily
---

# [User Account] Daily

## Resumo

Revisão tipográfica resultou em padronização de fontes via criação de novo componente e a equipe alinhou a estratégia de implementação do AB, decidindo por uma abordagem de segurança via BFF para geração de token.

**Tipografia de Títulos Padronizada**
Foi identificado o uso de fontes de títulos inconsistentes em vários componentes, levando à decisão de criar um componente único de título/subtítulo para padronização. Isso exigirá a revisão de cada tela com Erika Miwa Takahama para ajustes finos de espaçamento.

**Investigação da Implementação AB**
O desenvolvimento da última tarefa foi concluído, e o foco agora é na implementação do AB, investigando aplicações similares para base. Foi confirmado que o back-end do AB existe na Creditas, mas informações adicionais e uma "PQ" são necessárias, além de possível configuração de segurança.

**Estratégia de Autenticação do AB**
A equipe decidiu que o BFF deve gerar um token de segurança para o front-end, em vez de expor a API key diretamente, permitindo permissões restritas e aumentando a segurança do canal.

## Detalhes

- **Status e Ajustes de Tipografia**: Rudolfo Borges Oliveira indicou que os testes existentes estão aguardando a próxima janela de validação. Eles estão considerando mover esses testes para "Done" (Concluído), pois não têm certeza se a manutenção deles afeta as métricas de tempo da equipe. Rudolfo Borges Oliveira e Erika Miwa Takahama discutiram a tipografia de títulos, e Rudolfo Borges Oliveira conseguiu encontrar a configuração tipográfica correta no Figma, observando que estavam sendo usadas fontes de títulos diferentes em vários componentes. Rudolfo Borges Oliveira planeja criar um componente de título/subtítulo para padronizar e aplicar em todos os componentes e irá revisar cada tela com Erika Miwa Takahama para ajustar detalhes como espaçamento.
  - **Investigação da Implementação do AB**: David Alves Pereira concluiu o desenvolvimento da última tarefa e a moveu, e agora está focado no trabalho relacionado ao AB, investigando uma aplicação de "Home Rentals" que é similar à atual. David Alves Pereira confirmou que existe uma API de back-end em Creditas para o AB, mas será necessário solicitar informações e a "PQ" que Thiago Kido mencionou, e que há a necessidade de investigar se é preciso pedir ao time de segurança para configurar algo na aplicação. Lucas Souza informou que, para o back-end do AB, David Alves Pereira pode falar com Wendel, e para o front-end, o contato é Kauan, que atualmente está no time de "Citus".
  - **Dúvidas sobre o Processo de Implementação do AB**: David Alves Pereira observou que as aplicações mais parecidas com o que o time possui hoje são as de "Home Rentals" e que o time pode se basear nelas. Eles acreditam que o primeiro passo para o AB será obter acesso ao \*dashboard\* para criar o cliente e o produto, e configurar um nome para o \*websocket\*. David Alves Pereira investigou o evento de consumo para receber o \*websocket\* e planeja discutir isso com a equipe à tarde.
  - **Discussão sobre Autenticação e Segurança do AB**: Thiago Kido investigou a autenticação do AB e notou que o \*front-end\* precisará solicitar um \*token\* ao BFF, o que exigirá a criação de um \*endpoint\* para buscar esse \*token\*. David Alves Pereira mencionou que a aplicação de \*front-end\* que eles estavam usando como base estava chamando o AB diretamente, expondo a \*API key\*. Thiago Kido reforçou que a documentação sugere manter a \*API key\* no BFF e fazer uma requisição para o BFF para obter um \*token\* mais seguro, com expiração mais curta, para abrir o \*channel\*.
  - **Decisão sobre a Estratégia de Autenticação do AB**: A equipe concordou em seguir a abordagem de segurança onde o BFF gera um \*token\* mais seguro para o \*front-end\*. Thiago Kido explicou que se a \*API key\* for exposta, qualquer pessoa poderá usá-la, mas o \*token\* gerado pelo BFF permite configurar permissões restritas (como apenas escutar, e não publicar), aumentando a segurança. David Alves Pereira concordou que faz sentido seguir o caminho do BFF.
  - **Atualizações e Código em Revisão (Code Review)**: Thiago Kido está removendo a "UF" do \*update\* que foi subido e está testando antes de liberar o \*Pull Request\* (PR). Thiago Kido também mencionou que há um PR em \*code review\* para manter o \*toolkit\* atualizado, mas que não é urgente. Eles confirmaram que a "UF" já estava na criação do \*asset\*, apesar de a equipe não saber disso inicialmente, o que simplificou o trabalho, deixando apenas o Renatão responsável pela atualização da política.
  - **Refinamento da Tarde e Ausências**: Rudolfo Borges Oliveira sugeriu incluir a parte do AB no mesmo \*epic\* que está em aberto. O refinamento agendado para a tarde focará no AB, mas será principalmente técnico e abordará detalhes da implementação, como a troca do \*pulling\* pelo AB no \*front-end\*. Erika Miwa Takahama e Andre Da Silva Cardoso informaram que terão que comparecer a outra reunião no mesmo horário, mas que podem ser chamados se necessário.

## Próximos passos

- \[Rudolfo Borges Oliveira\] Criar Componente: Criar componente title subtitle. Aplicar este padrão em todos os componentes.
  - \[Rudolfo Borges Oliveira, Erika Miwa Takahama\] Revisar Telas: Passar tela a tela. Revisar detalhes com Erika.
  - \[Thiago Kido\] Liberar PR: Finalizar testes da remoção da UF. Liberar Pull Request para o time.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-jYbwP5mEv_H2rbv5plrDxIPOAIIigIgABgFCA&detailid=standa
