---
title: "[User Account] Daily"
date: 2026-03-13
datetime_madrid: "2026-03-13 15:03"
datetime_brt: "2026-03-13 11:03"
source: gemini-meet-notes
drive_id: 1S9cCm7TClttFwTbRRlnVX9bKrD50W5L1f2gsmY8B2qg
drive_url: "https://docs.google.com/document/d/1S9cCm7TClttFwTbRRlnVX9bKrD50W5L1f2gsmY8B2qg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-13_user-account-daily/gemini-smY8B2qg.md
raw_id: reu-2026-03-13-user-account-daily
---

# [User Account] Daily

## Resumo

Reunião focou em desafios de testes de autenticação e na finalização de telas, junto com o detalhamento das prioridades do segundo trimestre, incluindo a arquitetura de Microservice Control Plane.

**Integração e Desafios de Teste**
Problemas de CORS e autenticação dificultaram os testes de current user, mas a funcionalidade foi concluída utilizando um proxy para requisições backend-to-backend. Todas as telas em desenvolvimento foram finalizadas e o código está na master, concluindo a integração inicial com as APIs de Auth.

**Fluxo de Navegação e Orquestrador**
Foi identificado que o Produto orquestrará a conclusão dos steps, mas a equipe precisa definir como o frontend sinalizará o término do processo de validação. Foi solicitado que se envie uma mensagem para o time Alcoa com os pontos de dúvida, buscando clareza sobre o callback de sinalização agnóstica para o orquestrador.

**Prioridades do Q2 e MCPs**
As prioridades do Q2 incluem expandir o componente de vistoria, tornando-o agnóstico para Auto e Home, e desenvolver APIs para consulta de dados de Person. Foi apresentada a visão de desenvolver MCPs (Microservice Control Plane) dos assets da equipe para permitir a gestão agnóstica de dados pelas ferramentas de operações.

## Detalhes

- **\*\*Dificuldade de Teste e Integração com \*Authentication\*\*\***: Rudolfo Borges Oliveira detalhou os desafios na implementação da funcionalidade \*current user\* devido a questões de \*cross-origin\* (\*CORS\*) e \*authentication\*. Eles implementaram um \*proxy\* no \*Vic\* para que a requisição fosse direcionada para o \*authentication\*, observando que as requisições de \*back-end\* para \*back-end\* não consideram o \*CORS\*, o que permitiu o teste da funcionalidade. Rudolfo Borges Oliveira mencionou que testar foi mais difícil do que implementar, mas o processo foi concluído com sucesso.
  - **\*\*Diferenças no Ambiente de Trabalho \*In-Person\*\*\***: Lucas Souza comentou sobre as diferenças notáveis entre trabalhar no 10º e no 30º andar do prédio, observando que o 30º andar parece "outra empresa". As diferenças incluem melhor iluminação no 30º andar (o 10º é "super escuro") e maior disponibilidade de lanches, já que no 10º andar o lanche acaba rapidamente. Rudolfo Borges Oliveira notou que a luta no 10º andar é por \*Red Bull\*, que acaba rápido devido à pouca reposição e à maior concentração de pessoas (operações, comercial e atendimento).
  - **\*\*Atualização de \*Tasks\* e Conclusão de Telas\*\***: Rudolfo Borges Oliveira iniciou a parte de \*updates\*, puxando e cancelando \*tasks\* que perderam o sentido após as inscrições de \*Auth\*. Todas as telas que estavam sendo trabalhadas foram concluídas, e o código já está na \*master\*.
  - **\*\*Integração com \*APIs\* de \*Auth\* e Estrutura de Código\*\***: Rudolfo Borges Oliveira informou a conclusão da integração com as \*APIs\* de \*Auth\*, que foi finalizada recentemente. Essa integração envolve a estrutura para comunicação com o \*Auth\*, chamando a API para enviar o \*payload\* e receber o \*verification ticket\*. Rudolfo Borges Oliveira mencionou que puxaram duas \*tasks\* de uma vez por estarem relacionadas à mesma estrutura de código, resultando em uma \*Pull Request\* (PR) pequena, e outras \*tasks\* semelhantes devem ser puxadas em conjunto para encerrar essa parte de integração com \*Auth\*.
  - **\*\*Dúvidas sobre o Orquestrador e Conclusão de \*Steps\*\*\***: Thiago Kido confirmou ter conversado com Marcelinho sobre a questão de completar os \*steps\* de componentes. Marcelinho indicou que o produto será o responsável por orquestrar essa parte, o que sugere que a equipe não precisa se preocupar com a \*task\* 258. Rudolfo Borges Oliveira e David Alves Pereira levantaram a questão de como o \*front-end\* sinalizará o final do processo de validação, pois o orquestrador precisa saber que o fluxo terminou para realizar o redirecionamento.
  - **Definição de Fluxo de Navegação e Sinalização para o Orquestrador**: A equipe discutiu a necessidade de clareza sobre o fluxo após a finalização da tela de telefone, particularmente como o \*front-end\* deve navegar ou sinalizar o término do processo. David Alves Pereira sugeriu que o time deve entender como o orquestrador saberá que o processo foi concluído, possivelmente solicitando um \*callback\* que permita a sinalização agnóstica de que terminaram o processo, deixando o orquestrador responsável pela próxima etapa. Andre Da Silva Cardoso solicitou que Rudolfo Borges Oliveira redija uma mensagem com os pontos de dúvida para ser enviada, buscando uma definição clara com o time do Alcoa.
  - **\*\*Finalização de \*Task\* e Implementação de BFF para \*Person\*\*\***: David Alves Pereira finalizou uma \*task\* e está atualmente trabalhando em uma atividade de BFF para seguir o fluxo de benefícios, criando um contato do tipo \*Personal\* dentro da aplicação PSON com base nos dados validados pelo ATP. Essa implementação de BFF faz parte do fluxo final que envolve a verificação da conta (já sendo trabalhada por Rudolfo Borges Oliveira) e está bem avançada.
  - **\*\*Necessidade de Credenciais de Acesso (\*Username\* e \*Password\*)\*\***: David Alves Pereira ressaltou a necessidade de obter novamente as credenciais (\*username\* e \*password\*) para o ATP, que serão utilizadas para fazer a chamada para o \*Person\*. Sem essas credenciais, David Alves Pereira consegue testar localmente, mas não no ambiente \*Stage\*. Rudolfo Borges Oliveira mencionou que enviou uma mensagem para Aurélio, mas ele estava de folga. Eles decidiram criar uma nova \*task\* para garantir que a obtenção das credenciais não seja esquecida, e Rudolfo Borges Oliveira se comprometeu a mandar mensagem para o Edu sobre as credenciais.
  - **Visão de Planejamento e Próximas Prioridades (Q2)**: Andre Da Silva Cardoso compartilhou que os alinhamentos recentes \*in-person\* foram produtivos, e as prioridades estão mais claras, incluindo uma visão de Lucas Souza sobre priorizações para o Q2. As futuras demandas devem estar conectadas com \*Auto Equity\*, que é um grande originador da Creditas, e a equipe precisa planejar o Q2 inteiro, possivelmente focando em \*Pix\* e dados bancários após o User. Lucas Souza ofereceu um \*overview\* rápido sobre a visão conversada com Andre Da Silva Cardoso.
  - **Visão Geral dos Temas de Trabalho (Q2) e Prioridade de Vistoria**: Lucas Souza detalhou os temas de trabalho, que se dividem em evoluir componentes existentes e construir novos. A construção de componentes novos inclui o componente de vistoria, que é prioridade para se expandir para o restante dos perfis de \*Auto\*. A intenção é que este componente de \*asset\* se torne agnóstico, englobando também a vistoria da \*Home\*.
  - **\*\*Desenvolvimentos em \*Person\* e Dependências de \*Trust\*\*\***: Em relação a \*Person\*, o principal desenvolvimento é a API para consultar dados de produção, já que não há acesso direto ao banco. Foi mapeada uma potencial dependência com o time de \*Trust\* para implementação da coleta de comprovante de residência e renda, o que pode exigir que a equipe mapeie eventos. Outros itens mapeados incluem a viabilização da edição de dados de usuários (que hoje só permite a alteração de dados consultando o parceiro) e a gestão de dados sensíveis.
  - **\*\*Contextos de \*Colaterals\*, Dados Bancários, \*Pix\* e ATP\*\***: A parte de \*Colaterals\* (retomada de veículo/reposse) não deve ser prioridade por enquanto. Em dados bancários, a implementação de \*Pix\* (chave \*Pix\*) está em andamento, mas a inclusão da versão de conta bancária para pagamento talvez não seja a prioridade. Para o ATP, há planos de migrar o fluxo de \*passwordless\* para o modelo correto e implementar o \*assertion\* no \*authenticator\* para que os usuários possam retornar à esteira sem o \*token\* JWT.
  - **\*\*Desenvolvimento de MCPs (\*Microservice Control Plane\*) para \*Assets\*\*\***: Andre Da Silva Cardoso trouxe a visão de um \*want\* de liderança para o desenvolvimento de \*MCPs\* dos \*assets\* da equipe. O objetivo é que, até o final do ano, as ferramentas de operações (CJ Tools) possam ter uma interface conectada à Acreditas para buscar e editar dados de \*assets\* de forma agnóstica. Andre Da Silva Cardoso sugeriu que a equipe estude o tema, pois isso pode se tornar uma prioridade futura, e mencionou a intenção de levantar um movimento dentro da Creditas para desenvolver \*MCPs\*.
  - **\*\*Discussão sobre \*Score\* Interno de \*Persona\* e Uso de IA (\*LangFlow\*)\*\***: Rudolfo Borges Oliveira resgatou uma iniciativa anterior para classificar o \*score\* interno de uma \*persona\* da Creditas, utilizando IA para entender a degradação ou evolução da \*persona\*. David Alves Pereira mencionou que times estão sendo formados e que o Ridec foi para um time focado em IA, mexendo com \*LangFlow\* e definições iniciais. David Alves Pereira sugeriu que, quando o tema de IA estiver mais evoluído, ele provavelmente ficará centralizado na equipe \*Core\* de IA, onde o \*MCP\* também pode se encaixar. Rudolfo Borges Oliveira esclareceu que o \*LangFlow\* da \*Acquisition\* já existe e está sob a responsabilidade do time, pois ninguém da \*Acquisition\* está olhando para ele.

## Próximos passos

- Rudolfo Borges Oliveira terminará a descrição da PR para enviar no canal.
  - Rudolfo Borges Oliveira e Andre Da Silva Cardoso irão escrever e enviar uma mensagem, respectivamente, no canal sobre a definição de sinalização do orquestrador, marcando Arelli e Renan.
  - Rudolfo Borges Oliveira criará tarefas para (1) obter o username e password do ATP para a chamada para Person e (2) integrar as chamadas de BFF no front-end.
  - Rudolfo Borges Oliveira mandará mensagem para Edu para perguntar sobre a criação de username e password.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=awyBxipCwV9rFOSz1pO9DxIOOAIIigIgABgFCA&detailid=standa
