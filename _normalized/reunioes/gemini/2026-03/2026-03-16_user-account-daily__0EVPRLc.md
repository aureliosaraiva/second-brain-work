---
title: "[User Account] Daily"
date: 2026-03-16
datetime_madrid: "2026-03-16 14:45"
datetime_brt: "2026-03-16 10:45"
source: gemini-meet-notes
drive_id: 1eQkINBWWks3bExPPL07QsyUAjDnSX30DHno_0EVPRLc
drive_url: "https://docs.google.com/document/d/1eQkINBWWks3bExPPL07QsyUAjDnSX30DHno_0EVPRLc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-16_user-account-daily/gemini-_0EVPRLc.md
raw_id: reu-2026-03-16-user-account-daily
---

# [User Account] Daily

## Resumo

A consolidação do fluxo de integração em 1 PR e a preocupação com a passagem de dados sensíveis para o PF via front foram os principais tópicos da reunião.

**Integração e Testes do Fluxo**
Todo o fluxo de integração, incluindo validação de ATP e reenvio, foi consolidado na PR 250 devido à dependência entre as alterações. Foi aberta 1 PR para adicionar cobertura de testes no bas layout, atendendo à exigência da pipeline.

**Debate sobre Dados Sensíveis**
Houve uma preocupação levantada sobre a passagem de dados sensíveis, como o proof token e o CPF, do front para o PF. Os participantes concordaram que o uso do LAP ou Person ID seria mais seguro, mas o ALF exige o CPF para a requisição.

**Mapeamento de Eventos e Pendências**
Foi decidido que é necessário envolver Erika Miwa Takahama para definir o mapeamento dos eventos, já que as propriedades no repositório de benefícios são muito específicas. A implementação de um mock e a divisão de tarefas foram adiadas até que o alinhamento sobre dados sensíveis com Aurélio seja concluído.

## Detalhes

- **Atualizações de Integração e Fluxo Completo**: Rudolfo Borges Oliveira informou que consolidou todo o fluxo de integração em uma única \*Pull Request\* (PR), a 250, devido à dependência entre as alterações e à falta de revisores durante o fim de semana. Essa PR já contém o fluxo de integração com o \*ALF\*, o fluxo de chamada para validação de ATP, alteração e reenvio, abrangendo todo o processo.
  - **Cobertura de Testes e Estrutura de Eventos do Frontend**: Rudolfo Borges Oliveira mencionou que abriu outra PR para adicionar a cobertura de testes ao \`bas layout\`, pois a \*pipeline\* estava exigindo essa validação. Thiago Kido relatou que estava verificando o repositório de benefícios para entender a implementação dos eventos do \*Front\*, e puxou a tarefa recém-criada por Rudolfo Borges Oliveira. Rudolfo Borges Oliveira destacou a ausência de estrutura no \*Apple\* para a coleta de eventos.
  - **Mapeamento e Propriedades de Eventos**: Rudolfo Borges Oliveira sugeriu que fariam sentido envolver Erika Miwa Takahama para entender como mapear os eventos, indicando que deve existir uma estrutura próxima no repositório de benefícios que poderia ser adaptada. Erika Miwa Takahama pontuou que o repositório de benefícios possui propriedades de eventos muito específicas e que talvez seja necessário repensar a estrutura para os componentes atuais. Eles concordaram em discutir as necessidades específicas posteriormente.
  - **Status da PR de David Alves Pereira e Preocupação com Dados Sensíveis**: David Alves Pereira informou que sua PR está aberta e funcionando localmente, com a criação de um novo componente, mas necessita de mais uma aprovação para teste em \*stage\*, dependendo também da criação do \*user and password\* do \*client\*. Thiago Kido confirmou que o chamado para o \*Tech Devops\* foi aberto, mas ainda não foi atendido. David Alves Pereira levantou uma preocupação sobre a potencial objeção do Aurélio em relação à passagem de dados sensíveis (como \*proof token\* e CPF) do \*front\* para o \*PF\*.
  - **Alternativas para a Transmissão de Dados Sensíveis**: David Alves Pereira sugeriu que talvez fosse suficiente passar apenas o \*proof token\*, pois as informações necessárias (como e-mail ou telefone) poderiam ser recuperadas por meio desse \*token\* consultando o \*ALF\* no \*Persons\*. Rudolfo Borges Oliveira relembrou que a estratégia inicial não envolvia o CPF, e a inclusão dele foi sugerida devido à falta do \*LOA\* no \*ALF\*. Eles concordaram que, idealmente, seria mais seguro usar o \*LAP\* ou \*Person ID\* em vez do CPF na requisição, mas o \*ALF\* só reconhece o CPF.
  - **Alinhamento com Aurélio e Próximos Passos no Desenvolvimento**: Rudolfo Borges Oliveira se comprometeu a discutir o assunto dos dados sensíveis com Aurélio para antecipar a decisão, reconhecendo a validade da preocupação. Enquanto esperam a resolução da dependência do \*Cong\*, David Alves Pereira sugeriu que poderia puxar a tarefa da \*web\* para chamar o \*BFF\* de \*Persons\*. Rudolfo Borges Oliveira concordou que a tarefa está disponível para quem estiver livre, pois dependia da aprovação do \*Cong\*.
  - **Implementação de Mock e Divisão de Tarefas**: David Alves Pereira perguntou se a tela já estava chamando um \*mock\* para enviar informações, e Rudolfo Borges Oliveira informou que não, mas que poderia implementar o \*mock\* assim que o contrato fosse definido. Eles concordaram em dividir as tarefas: David Alves Pereira mexeria no \*client\* para expor a informação à tela, e Rudolfo Borges Oliveira mexeria na tela para chamar o \*client\*. David Alves Pereira expressou preocupação em realizar esse trabalho sem o alinhamento de Aurélio, o que poderia resultar em retrabalho, e decidiu esperar antes de dar seguimento.
  - **Confusão do Fluxo Devido à Ausência de Endpoints no ALF**: Rudolfo Borges Oliveira reconheceu que o fluxo ficou confuso no código devido à ausência de um \*endpoint\* específico e simplificado no \*ALF\*. Eles esclareceram que essa confusão não é aparente para o usuário, que tem uma experiência consistente, pois o sistema mantém o foco no e-mail que está sendo alterado até que o fluxo seja concluído ou reiniciado. Rudolfo Borges Oliveira expressou que a confusão no código deve ser resolvida quando um \*endpoint\* definitivo for disponibilizado.

## Próximos passos

- Erika Miwa Takahama e Rudolfo Borges Oliveira vão bater um papo para entender como mapear os eventos do Front-end.
  - Rudolfo Borges Oliveira vai abordar o assunto da passagem de dados sensíveis com o Aurélio para antecipar uma decisão.
  - David Alves Pereira vai deixar o PR aberto pronto para revisão e enviar no grupo, esperando antes de iniciar a atividade do client.
  - Rudolfo Borges Oliveira vai puxar a criação do mock para chamada da tela, após o contrato ser definido.
  - David Alves Pereira vai mexer no client para expor a informação para a tela e Rudolfo Borges Oliveira vai mexer na tela para chamar o client.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=oP_mdW-gjORLR7SUNv60DxIPOAIIigIgABgFCA&detailid=standa
