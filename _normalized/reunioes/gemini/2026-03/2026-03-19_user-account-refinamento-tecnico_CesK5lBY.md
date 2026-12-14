---
title: "[User Account] Refinamento Técnico"
date: 2026-03-19
datetime_madrid: "2026-03-19 19:55"
datetime_brt: "2026-03-19 15:55"
source: gemini-meet-notes
drive_id: 1qiHKAnl7hsw4J5tG7rHpdzWEYq0fHcD8d-CCesK5lBY
drive_url: "https://docs.google.com/document/d/1qiHKAnl7hsw4J5tG7rHpdzWEYq0fHcD8d-CCesK5lBY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Henrique Luiz Sousa, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-19_user-account-refinamento-tecnico/gemini-CesK5lBY.md
raw_id: reu-2026-03-19-user-account-refinamento-tecnico
---

# [User Account] Refinamento Técnico

## Resumo

Reunião de alinhamento destacou preocupações com definições obsoletas da Versão V2 e a complexidade de iniciar o desenvolvimento antes do PI Planning, resultando na decisão de adiar o fluxo de retentativa para a V1.

**Definições V2 e PI Planning**
Preocupações foram levantadas sobre definições obsoletas da V2, datadas de Outubro, e a possibilidade de retrabalho ao iniciar o desenvolvimento antes do PI Planning de Quinta-feira. A equipe decidiu aguardar as decisões da próxima Segunda-feira para evitar riscos de desalinhamento.

**Gargalo Aurélio e Migração V2**
Foi identificado Aurélio como um gargalo em decisões difíceis, levando a um pedido de apoio a Gabi para resolver a questão com Maçã e garantir uma pessoa de contato. A migração completa para Person V2 no Communication não foi confirmada, com planos de falar com todas as equipes na Segunda-feira para garantir a transição.

**Retentativa e Arquitetura V1**
A equipe decidiu remover o fluxo de retentativa da V1, que visa validar a arquitetura, devido à necessidade de um banco de dados e maior complexidade. Eles confirmaram que o fluxo será assíncrono para o usuário, mas internamente síncrono, optando pelo polling em vez do Web Socket ABL para a V1.

## Detalhes

- **Status Pessoal e Contexto de Reunião**: Andre Da Silva Cardoso e David Alves Pereira conversaram sobre a importância da honestidade a respeito do bem-estar pessoal, citando um colega com o filho doente. Lucas Souza mencionou que a saída de contexto anterior não foi um problema para eles, pois sua pergunta havia sido respondida nos primeiros cinco minutos da reunião.
  - **Preocupações com a Versão V2 e Definições Antigas**: Lucas Souza expressou preocupação sobre a possível recusa em utilizar a Versão V2, indicando que as definições em discussão datam de Outubro e se tornaram obsoletas. Andre Da Silva Cardoso concordou que o mundo mudou desde Outubro, mas achava incorreto descartar todo o trabalho anterior, sugerindo que encontrassem um meio-termo. Eles decidiram esperar pelas decisões a serem tomadas na próxima Segunda-feira.
  - **PI Planning e Alinhamento de Desenvolvimento**: Andre Da Silva Cardoso mencionou que o PI Planning agendado para a próxima Quinta-feira pode ser o início das novas decisões. Eles se preocuparam com o desejo de começar o desenvolvimento na Segunda-feira sem um alinhamento prévio, o que poderia resultar em retrabalho. Lucas Souza observou o material do PI Planning e confirmou que a equipe estava tranquila, sem dependências mapeadas, podendo seguir com seu plano.
  - **Compromisso de Horário e Agenda de Refinamento Técnico**: Lucas Souza informou que teria que sair da reunião no máximo às 3:30 ou 3:40 para cuidar de um problema dentário. Andre Da Silva Cardoso aconselhou que eles priorizassem seus tópicos no início do refinamento técnico, que esperavam ter poucas dúvidas devido ao refinamento de produto prévio. David Alves Pereira concordou que o refinamento de produto ajuda bastante e que não deveriam ter muitas dúvidas, já que poucas definições estavam prontas.
  - **Gargalo de Dependência com Aurélio**: Lucas Souza comunicou que levou o ponto de Aurélio ser um gargalo para Gabi, alertando sobre a falta de uma pessoa de contato para decisões difíceis caso Aurélio tivesse problemas. Andre Da Silva Cardoso citou o exemplo de Aurélio ter um bebê pequeno, indicando a necessidade de tempo para imprevistos. Eles reconheceram que não tinham autonomia para decidir isso, mas solicitaram apoio de Gabi para resolver a questão com Maçã.
  - **Status de Migração para Person V2 em Communication**: Lucas Souza perguntou se o Communication já estava utilizando a Person V2 para puxar dados. Thiago Kido respondeu que, aparentemente, a migração para Person V2 não havia sido feita, exceto pelo Billing Services. Lucas Souza estava investigando um problema de contato incorreto no fluxo de envio de boletos, suspeitando de falha no Hermes ou no Billing Service, e planejava falar com todas as equipes na Segunda-feira para garantir que começassem a usar a Person V2.
  - **Discussão sobre o Hermes e a Person V2**: Rudolfo Borges Oliveira mencionou que, se o problema estivesse no Hermes, a situação seria complicada, mas, na teoria, deveria estar pegando os dados da Person V2. Lucas Souza relatou que a equipe de Service indicou que o ID usado era do Hermes e que o fluxo em questão era uma "gambiarra". Thiago Kido e Rudolfo Borges Oliveira notaram que não havia nenhuma aplicação de Communication mapeada, apenas o \*fin collet\*.
  - **Comportamento de Tela de Erro de API e On Error**: Rudolfo Borges Oliveira levantou uma dúvida sobre a tela de erro de API, questionando se ela deveria estar no orquestrador, como é no fluxo de autenticação, ou no componente. Eles recebem três funções do orquestrador (\*on error\*, \*on complete\*, e \*on back\*), e Rudolfo Borges Oliveira imaginou que a tela de erro estaria no orquestrador. A presença de um botão "tente novamente" na tela levantou a questão sobre retentativas.
  - **Retentativa e Responsabilidade do Orquestrador vs. Componente**: Erika Miwa Takahama sugeriu que talvez fosse bom ter um limitador de tentativas, similar ao que existe em outros produtos. Ela concordou que se tecnicamente fizesse mais sentido, a tela de erro poderia ser responsabilidade do orquestrador. Rudolfo Borges Oliveira explicou que tratar o erro dentro do componente permite implementar a retentativa, mas chamar o \*on error\* transfere o controle para o orquestrador.
  - **Argumentos sobre a Localização da Retentativa e Experiência Unificada**: David Alves Pereira sugeriu que a retentativa deveria ser responsabilidade do orquestrador, que toma as decisões de negócio. Lucas Souza argumentou que o controle deveria estar no componente para garantir uma experiência de OTP unificada para todos. Rudolfo Borges Oliveira concordou, observando que, se a responsabilidade fosse do orquestrador, ele precisaria de um mecanismo próprio de contagem de tentativas.
  - **Implicações da Retentativa e Necessidade de Banco de Dados**: Rudolfo Borges Oliveira e Lucas Souza discutiram que a retentativa exigiria um banco de dados para armazenar as tentativas, já que o \*local storage\* não é seguro. Este banco de dados implicaria a necessidade de um serviço específico de \*bank\*, o que aumentaria a complexidade do projeto. Erika Miwa Takahama apoiou que o tratamento de erro deveria estar com a equipe, pois eles seriam responsáveis por conhecer o retorno dos fornecedores (como Netrin ou Stark Bank).
  - **Tempo Limite de 15 Segundos e Confiabilidade da Netrin**: Rudolfo Borges Oliveira questionou se 15 segundos era um tempo limite adequado para a resposta do fornecedor, sugerindo que era pouco e que eles deveriam entender o escopo de trabalho. Thiago Kido e Andre Da Silva Cardoso concordaram que 15 segundos é pouco, especialmente porque a Netrin depende de outros fornecedores e frequentemente apresenta problemas. David Alves Pereira mencionou que o fluxo de decisão assíncrono permite mais tempo de resposta, o que seria benéfico se a resposta demorasse.
  - **Decisão sobre a Retentativa para V1 e Próximos Passos**: Lucas Souza e David Alves Pereira concordaram que, para a Versão 1 (V1), que visa validar a arquitetura e emitir o contrato, seria mais seguro não incluir o fluxo de retentativa, pois isso obrigaria a ter um banco de dados. Erika Miwa Takahama concordou, sugerindo o monitoramento de métricas para ligar um alerta se o problema de falha for frequente e que consultem a equipe de Risco. Eles também decidiram verificar com a equipe de Benefícios qual é a abordagem deles quando ocorre uma falha.
  - **Fluxo Assíncrono para o Usuário e Síncrono Internamente**: Andre Da Silva Cardoso expressou preocupação com a arquitetura, questionando se o Pix seria uma jornada síncrona ou assíncrona. Rudolfo Borges Oliveira esclareceu que o fluxo é assíncrono para o usuário, que vê uma tela de \*load\*, mas internamente ele é síncrono, segurando a requisição. O componente de \*bank\* (ou o APP) chamaria a política, o crivo e ficaria aguardando a resposta, sendo o responsável por chamar o ABL.
  - **Uso de Web Socket (ABL) versus Polling**: Rudolfo Borges Oliveira mencionou que, embora o uso do ABL (Web Socket) tenha sido sugerido, ele preferiria usar o \*polling\* para evitar complexidade. Eles concordaram que o ABL é um ponto de atenção, mas se não for resolvido até a próxima semana, usarão \*polling\* para a V1. Eles confirmaram que o ABL será o \*trigger\* para iniciar a consulta de status, mas não a fonte de dados, que deve ser consultada novamente para confirmar o status da validação.
  - **Próximas Atividades de Desenvolvimento e Nomenclatura**: Eles identificaram que as atividades que podem ser feitas sem as definições pendentes são a parte de \*front-end\* (telas) e a criação do BFF. David Alves Pereira sugeriu mudar a nomenclatura de \*deposit\* para \*bank details\* no BFF e \*front-end\*. Rudolfo Borges Oliveira concordou em atualizar as tarefas pendentes, como a criação do componente web e do BFF, usando a nomenclatura \*bank details\*.
  - **Discussão sobre a Tela de Erro de API e o Orquestrador**: Rudolfo Borges Oliveira mencionou que, sem a retentativa, a tela de erro de API não faria sentido no componente, sugerindo devolver a responsabilidade ao orquestrador. Erika Miwa Takahama solicitou que confirmassem com o Alcovo, da equipe de Orquestrador, se essa responsabilidade estava com eles. Eles decidiram conversar com o Cova para definir quem ficará com essa responsabilidade e garantir a padronização das telas de erro.
  - **Importância da Pontuação de Histórias e Estimativa de Tempo**: David Alves Pereira e Andre Da Silva Cardoso defenderam a importância de pontuar as histórias para ter uma estimativa de \*throughput\* e planejar melhor. Eles consideraram diferentes métodos, incluindo \*t-shirt sizing\* e \*planning poker\* baseado em complexidade. David Alves Pereira sugeriu definir uma tabela de pontuação e fazer a pontuação no final da atividade para maior assertividade.
  - **Contexto de Arquitetura Nova e Fatores de Produtividade**: Andre Da Silva Cardoso reforçou que, como estão trabalhando em um campo não mapeado e com a nova arquitetura, a previsão de tempo é difícil. Ele mencionou o "coeficiente Aurélio" como um fator de incerteza. Eles concordaram em começar a pontuar no futuro, após ganharem mais contexto, seguindo o modelo que Rudolfo Borges Oliveira e David Alves Pereira usavam anteriormente, que não associava diretamente pontos a dias.
  - **Teste Integrado e Uso do TCK**: Rudolfo Borges Oliveira informou sobre um teste integrado a ser realizado na Segunda-feira com o Cova, que envolve o TCK (um componente para \*cache\* de requisições web). Eles esclareceram que o orquestrador deveria ser o responsável pelo \*cache\*, mas isso não impactaria o componente. David Alves Pereira expressou o desejo de participar do teste.

## Próximos passos

- David Alves Pereira usará o nome "bank details" no lugar de "deposit" ou "depósito de conta" para o package do BFF e do frontend e atualizará o nome nas duas atividades antes de gerar o package.
  - Rudolfo Borges Oliveira conversará com o Cova sobre a responsabilidade da tela de erro de API para decidir se ela deve ficar no componente ou no orquestrador.
  - Rudolfo Borges Oliveira tentará obter informações sobre o teste do Cova com a ABL para caminhar a solução de Web Socket.
  - David Alves Pereira participará do teste integrado abrindo o orquestrador na segunda-feira, sobre o qual Rudolfo Borges Oliveira sinalizará a agenda amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3CWiiyFbcYniJSJ3SDFVDxIUOAIIigIgABgFCA&detailid=standa
