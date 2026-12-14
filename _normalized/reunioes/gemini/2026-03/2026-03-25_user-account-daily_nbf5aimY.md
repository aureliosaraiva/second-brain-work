---
title: "[User Account] Daily"
date: 2026-03-25
datetime_madrid: "2026-03-25 15:04"
datetime_brt: "2026-03-25 11:04"
source: gemini-meet-notes
drive_id: 1tvV8OYr6zXYsJ7S1PzHc1qvVl77ingELGB9nbf5aimY
drive_url: "https://docs.google.com/document/d/1tvV8OYr6zXYsJ7S1PzHc1qvVl77ingELGB9nbf5aimY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-25_user-account-daily/gemini-nbf5aimY.md
raw_id: reu-2026-03-25-user-account-daily
---

# [User Account] Daily

## Resumo

Arquitetura de integração com LOAN e Decision Engine foi o foco, com alinhamento sobre o fluxo de validação e preocupações acerca do prazo.

**Integração LOAN Decision Engine**
Foi discutida a arquitetura de integração com o Decision Engine, onde a LOAN Application precisa do analysis ID para persistir a resposta, mesmo que a execução da validação ocorra externamente. Thiago Kido confirmou que o Decision Engine cria um Policy ID específico para cada produto, o que é necessário para a política Pix.

**Alinhamento Arquitetônico e Fluxo**
Aurélio Saraiva definiu que o processo de validação ocorrerá dentro da LOAN Application, em vez de uma aplicação apartada, justificando que a lógica envolve apenas uma política. O grupo decidiu criar um endpoint de validação na LAAP, com a LOAN Application orquestrando a chamada síncrona ao Decision Engine, e a resposta retornando via evento Kafka.

**Dados Adicionais e Prazo**
Foi acordado que a tela de dados adicionais será inicialmente implementada de forma fixa para não atrasar a entrega de 6 de abril, e esses dados serão persistidos no Person. Aurélio Saraiva sugeriu que essa tela pode ser eliminada no futuro, buscando obter dados de birôs.

## Detalhes

- **Discussão da arquitetura de integração com LOAN e Decision Engine**: Rudolfo Borges Oliveira e Thiago Kido discutiram a arquitetura de integração, com Thiago Kido sugerindo que o \*deposit account\* na LOAN faz sentido para a execução, mas Rudolfo Borges Oliveira levantou a necessidade de o \*Decision Engine\* ter o \*analysis ID\* para persistir a resposta na LOAN. A referência para a análise é sempre o \*analysis ID\*, e mesmo que a execução ocorra externamente, a LOAN precisa escutar o evento do \*Decision Engine\* e ter esse ID.
  - **Questões sobre hardware e equipamentos de trabalho**: A conversa desviou brevemente para a situação do hardware de Rudolfo Borges Oliveira, que recebeu um Mac M1 arranhado e amassado, mais antigo do que o anterior, após o dispositivo original apresentar problemas. Thiago Kido comentou que novos funcionários deveriam receber equipamentos mais novos, como o M4, que foi o modelo fornecido ao irmão deles.
  - **Fluxo de criação e validação na LOAN Application**: O grupo revisou a proposta de fluxo. Inicialmente, a ideia era guardar a LOAN primeiro e depois realizar a validação via evento assíncrono. No entanto, David Alves Pereira indicou que, segundo Aurélio Saraiva, todo o processo ficaria dentro da LOAN Application, exigindo duas chamadas do BFF: uma para criar e outra para validar.
  - **Comparação com o fluxo de benefícios e preocupações com arquitetura**: David Alves Pereira descreveu o fluxo atual em benefícios, onde uma aplicação \*back-end\* orquestra a chamada ao \*Credit Experience\* e realiza \*polling\* para a aprovação antes de chamar a LOAN. Rudolfo Borges Oliveira concordou que a abordagem de orquestração interna se alinha ao pensamento inicial do grupo, mas Aurélio Saraiva insistiu para que a lógica ficasse na LOAN Application, ignorando a sugestão de uma aplicação apartada para evitar "lixo" na LAAP.
  - **Desafio da arquitetura imposta e o risco de gambiarra**: David Alves Pereira expressou preocupação de que a decisão de Aurélio Saraiva levaria a uma "gambiarra", pois a LOAN Application é usada por benefícios e exigiria uma lógica condicional (\*if\*) para decidir se deve chamar o \*Decision Engine\*. Eles temem que dados inválidos ou fraudulentos permaneçam na LOAN, defendendo a necessidade de uma aplicação separada para orquestração e validação de risco.
  - **Sugestão de aplicação apartada e o alinhamento com Renato**: Rudolfo Borges Oliveira mencionou ter conversado com Renato, que sugeriu o uso de uma aplicação paralela, semelhante à estrutura de benefícios (\*Loan Application Proposal\*), para não centralizar tudo na LOAN Application. David Alves Pereira sugeriu que uma chamada com Aurélio Saraiva seria a melhor forma de resolver o impasse, pois o método assíncrono não estava funcionando para alinhar a visão.
  - **Esclarecimento sobre o mecanismo AB (Application Bridge)**: Andre Da Silva Cardoso perguntou sobre a função do AB, sendo informado que é um mecanismo de comunicação \*front-end\* (semelhante a um \*websocket\* ou \*Firebase Realtime\*) que utiliza um sistema de tópicos para enviar eventos aos ouvintes. Rudolfo Borges Oliveira mencionou que o AB fará parte da integração futura da LOAN Application.
  - **Necessidade de alinhamento estratégico com Aurélio Saraiva**: Andre Da Silva Cardoso reforçou que Aurélio Saraiva é o ponto de referência arquitetônico e que o desenvolvimento não deve prosseguir com dúvidas para evitar retrabalho. Rudolfo Borges Oliveira concordou que o retrabalho é "horrível" e que é preciso alinhar, mas destacou que o prazo apertado impede um \*discovery\* aprofundado.
  - **Contexto da nova arquitetura e abordagem de destravamento**: Aurélio Saraiva explicou que a nova modernização está impactando todos os times e que a falta de documentação o obriga a estar "muito próximo das soluções" para destravar problemas à medida que surgem. Ele propôs abrir \*threads\* de alto nível no canal \*Core Component\* para discutir ideias de novos componentes ou aplicações antes da implementação, evitando a necessidade de \*calls\* iniciais.
  - **Justificativa para a complexidade e a centralização em LAAP**: Aurélio Saraiva defendeu que aplicações como \*Loan Proposal\* e \*Loan Orchestration\* são complexas e precisam de aplicações separadas. No entanto, a validação de dados bancários envolve apenas uma política e pode ser orquestrada pela própria LOAN Application, pois criar uma aplicação nova geraria sobrecarga de manutenção.
  - **Tratamento de retentativa e a política de validação de dados**: Rudolfo Borges Oliveira levantou a questão de onde deveria ocorrer o tratamento de retentativa. Aurélio Saraiva confirmou que a retentativa pode ser feita na própria LOAN Application. Eles discutiram a necessidade futura de permitir que o cliente retente o fluxo após uma resposta negativa da política (por exemplo, chave Pix incorreta), um fluxo que precisa existir.
  - **Flexibilização do momento de validação e o problema do fornecedor**: Aurélio Saraiva informou que há discussões para validar os dados bancários em um momento posterior, talvez após a assinatura do contrato, devido a problemas de \*drops\* causados por um fornecedor (ou o sistema Pix). A ideia é separar o cadastro da validação, permitindo a execução em momentos diferentes, de forma semelhante à documentoscopia.
  - **Fluxo de validação na LOAN Application e a sobrescrita de dados**: David Alves Pereira confirmou que o fluxo será coletar o dado primeiro e validar na sequência, e que, no caso de reprovação, a nova tentativa do cliente sobrescreverá o dado anterior. A LOAN Application já possui a estrutura para salvar dados bancários, incluindo ID de execução da política, e a equipe só precisará adicionar o \*status\* de validação.
  - **Mecanismos de consulta e notificação de status**: Aurélio Saraiva confirmou que a devolução da resposta para a tela será via \*polling\* (GET no \*endpoint\* existente), consultando o novo atributo de status de validação. Futuramente, isso será substituído por um \*socket\* para notificar o \*frontend\*, uma mudança que deve ser aplicada a todas as estruturas de \*widget\*.
  - **End points na LAAP e o fluxo síncrono com Decision Engine**: O consenso é que o BFF bate diretamente na LOAN Application, que chama o \*Decision Engine\*, escuta o evento Kafka com a resposta, realiza o \*polling\* e, no futuro, usa o AB. Eles confirmaram que o \*validate endpoint\* não existe e precisa ser criado, mas o \*Decision Engine\* já está disponível no \*toolkit\*.
  - **\*\*Detalhes da política de validação e o \*Policy ID\*\*\***: Aurélio Saraiva informou que a política de validação de Pix é genérica, mas o \*Decision Engine\* cria um ID de decisão por chamada. Thiago Kido afirmou que o \*Decision Engine\* cria um \*Policy ID\* para cada produto, o que já contempla o centro de custo. O \*Policy ID\* específico do produto é necessário para a política de Pix.
  - **Validação do CPF do cliente na política**: Aurélio Saraiva enfatizou que a LOAN Application não dará a opção de informar o CPF, mas usará o \*Personal ID\* da LOAN para a validação. A política precisa garantir que o dado bancário seja da pessoa vinculada ao \*Person ID\* da LOAN. A regra de negócio deve residir na LOAN Application, e não no BFF.
  - **Inferência do tipo de chave Pix**: Lucas Souza perguntou se o tipo da chave Pix (CPF, CNPJ, etc.) precisaria ser enviado para a política. Rudolfo Borges Oliveira explicou que a inferência do tipo de chave Pix será feita com base na regra de validação no \*frontend\*, sem a necessidade de o usuário informar o tipo.
  - **Esclarecimento final sobre o status e os próximos passos**: Thiago Kido e Aurélio Saraiva confirmaram que o campo para salvar o ID de execução da política já existe na LOAN Application, mas o campo de \*status\* de validação (se foi validado ou não) não existe e precisa ser criado. David Alves Pereira considerou que o fluxo está claro para o desenvolvimento subsequente.
  - **\*\*Atualização de \*status\* e pendências\*\***: Rudolfo Borges Oliveira detalhou que não avançou na \*feature\* de \*loading\* devido ao tempo gasto com a troca do seu Mac novo. Ele mencionou que a \*pull request\* da tela já avançou, e precisa apenas do \*merge\* e abertura da \*pull request\*. Ele ainda tem pendência com Lucas Souza para finalizar o teste integrado com o TP.
  - **\*\*Desenvolvimento de telas e a situação do \*code review\*\*\***: Rudolfo Borges Oliveira planeja finalizar a tela atual e, em seguida, as telas de confirmação e de erro de fluxo. David Alves Pereira informou que uma \*task\* está em \*code review\* e que notificaria os responsáveis. Thiago Kido cancelará uma \*pull request\* antiga e solicitará a inativação de um repositório.
  - **Discussão sobre dados adicionais e a abordagem inicial de implementação**: Lucas Souza questionou se a implementação do componente de dados adicionais (patrimônio, PEP) deve começar com dados fixos (\*hard coded\*) específicos para \*auto\*, conforme sugerido por Ronaldo, e só depois tornar a solução parametrizável. Aurélio Saraiva concordou em deixar a tela fixa por enquanto, expressando dúvidas sobre a utilidade a longo prazo dessa tela, que coleta poucos campos e pode ser eliminada futuramente.
  - **\*\*Preocupação com o prazo de entrega e a data alvo de \*auto\*\*\***: Andre Da Silva Cardoso expressou preocupação com o prazo de entrega para o final de março. Lucas Souza esclareceu que a data alvo para \*auto\* é 6 de abril, exigindo entrega prévia para testes. O consenso é seguir com a implementação fixa no início para evitar atrasos.
  - **Local de persistência dos dados adicionais e a necessidade de validação**: Aurélio Saraiva confirmou que os dados adicionais serão persistidos diretamente no \*Person\*. Rudolfo Borges Oliveira levantou a discussão sobre a necessidade de um \*backend\* específico para validar essas informações no futuro. Aurélio Saraiva reiterou que o objetivo é eliminar essa tela, buscando obter esses dados de birôs para evitar que o usuário precise preenchê-los manualmente.

## Próximos passos

- Rudolfo Borges Oliveira tentará marcar uma reunião com Aurelio Saraiva para discutir a abordagem de arquitetura da Low Application, que deve incluir o tratamento de retentativa e o uso de uma aplicação apartada (LOAN orchestration) em vez de centralizar tudo na LAAP.
  - Rudolfo Borges Oliveira colocará a imagem do fluxo de decisão no 'dev' para referência da equipe.
  - Rudolfo Borges Oliveira, David Alves Pereira e Thiago Kido devem se reunir novamente por volta das 11h30/12h para planejar as atividades de backend.
  - Rudolfo Borges Oliveira deve retornar com o 'oca' para finalizar o teste integrado com o TP.
  - David Alves Pereira irá marcar o pessoal do code review para analisarem o ticket em aberto.
  - Thiago Kido deve pedir para inativar o repositório relacionado ao código que estava em code review e que será cancelado.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qZfxF8kNRCyt-1oAW-TgDxIPOAIIigIgABgFCA&detailid=standa
