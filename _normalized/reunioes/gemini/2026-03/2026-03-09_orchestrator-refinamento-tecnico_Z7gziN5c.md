---
title: "[Orchestrator] Refinamento Técnico"
date: 2026-03-09
datetime_madrid: "2026-03-09 19:27"
datetime_brt: "2026-03-09 15:27"
source: gemini-meet-notes
drive_id: 1C57LpVHvTgNrRqbPoJouAdi79zyYPwOcDoGZ7gziN5c
drive_url: "https://docs.google.com/document/d/1C57LpVHvTgNrRqbPoJouAdi79zyYPwOcDoGZ7gziN5c/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Core Components - Orchestrator & LAP - Devs, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-09_orchestrator-refinamento-tecnico/gemini-Z7gziN5c.md
raw_id: reu-2026-03-09-orchestrator-refinamento-tecnico
---

# [Orchestrator] Refinamento Técnico

## Resumo

O encontro debateu o fluxo macro do workflow agnóstico, com foco na definição de etapas e status, além de tratar a análise de crédito como uma caixa preta e o dilema da inclusão da autenticação no fluxo principal.

**Análise de Crédito como Macro**
Decidiu-se tratar a análise de crédito como uma tarefa macro, ou caixa preta, focando apenas no resultado final, como aprovado ou rejeitado, sem detalhar as ações internas de validação. A confusão inicial entre a visão micro do processo e a representação do stepper no frontend foi resolvida, priorizando o desenho do workflow agnóstico ao canal.

**Inclusão do Step de Autenticação**
A equipe concordou em incluir a autenticação como um step separado no fluxo principal, focando na visibilidade do abandono do cliente, embora o workflow deva ser agnóstico ao canal. A ordem de execução de elegibilidade e análise de crédito foi debatida, mas o fluxo provisório consolidou análise de crédito, elegibilidade, oferta e autenticação.

**Definição de Tarefas de Documentos**
Determinou-se que o upload de documentos e a validação automática são tarefas distintas, sendo que a validação precisa ser um step separado para garantir que o resultado esteja pronto antes da política de contrato. O front end deverá enviar um callback para finalizar a tarefa do usuário, embora essa seja uma solução temporária de menor segurança.

## Detalhes

- **Discussão da Estrutura Inicial e Escopo**: A reunião começou com a discussão sobre o repositório das notas do Gustavo, que estão no Confluence e não no Miro, exceto por um diagrama que Marcelo Rodrigues (Marcelinho) indicou que já existia, mas que eles adicionaram tipos de tarefas. O objetivo era revisar cada etapa para confirmar a lista de \*steps\* e definir as etapas com seus respectivos \*status\*. O escopo atual inclui três grandes áreas: análise de crédito, fechamento de propostas e geração de contrato.
  - **Foco na Análise de Crédito como "Caixa Preta"**: Foi definido que a análise de crédito é uma tarefa macro e deve ser tratada como uma "caixa preta". Não é necessário detalhar as ações internas (como validação de renda, residência ou veículo) porque a preocupação principal é com o resultado final (aprovado, rejeitado ou \*grayzone\*), já que o time de crédito tem autonomia para gerenciar o fluxo de trabalho interno.
  - **Separação entre Workflow Macro e Representação Frontend (Stepper)**: Marcelo Rodrigues (Marcelinho) destacou que houve confusão ao misturar a visão micro dos \*steps\* com a visão macro do \*stepper\* no frontend, sugerindo focar primeiro no desenho micro. Aurélio Saraiva enfatizou que o foco deve ser no \*step\* macro, orquestrando tarefas que são "caixas pretas", e que a representação no frontend é um desafio à parte.
  - **Definição de Workflow Agnóstico e Responsabilidade do Frontend**: O workflow deve ser estático e agnóstico ao canal, com a responsabilidade de representação visual sendo do frontend. Aurélio Saraiva mencionou que a criação de \*endpoints\* complementares pode ser necessária para o frontend, mas isso não deve alterar o workflow central.
  - **Status da Tarefa de Elegibilidade**: Renan Santos esclareceu que, na primeira entrega, a elegibilidade será apenas uma tarefa. Embora possa evoluir para incluir etapas automáticas de validação (como residência), por enquanto, a elegibilidade terá apenas um bloco de \*status\*, semelhante à análise de crédito (pending, complete, \*grayzone\*, erro, rejected ou approved).
  - **Uso do Status 'Skiped'**: Aurélio Saraiva confirmou que o conceito de \*skip\* (pular etapa) existe e pode ser usado no orquestrador. Embora não fosse ser usado inicialmente para análise de crédito ou elegibilidade, ele seria relevante em cenários futuros, como com clientes \*ouro\* e vistoria.
  - **Revisão da Estrutura da Elegibilidade**: Concordou-se que a parte detalhada à direita do diagrama (que representava o micro) deveria ser abstraída por enquanto, ficando apenas o equivalente aos \*status\* à esquerda para a elegibilidade.
  - **Posição da Elegibilidade no Fluxo (Macro)**: Aurélio Saraiva explicou que a tarefa de elegibilidade deve ser executada antes da análise de crédito para determinar, por exemplo, se o cliente é \*ouro\*. No entanto, Renan Santos discordou da ordem, afirmando que a análise de crédito vem antes pela lógica atual.
  - **Ajuste na Representação Visual do Fluxo**: Renan Santos notou que o desenho precisa ser ajustado, pois a elegibilidade está incorretamente representada como "filha" de outras tarefas, quando deveria estar em sequência. Concordou-se que cada caixa verde é uma tarefa.
  - **Tratamento do Status de Erro**: O status de erro deve ser mantido, pois o orquestrador precisa saber se houve uma falha na tarefa. Marcelo Rodrigues (Marcelinho) sugeriu que, em caso de erro, o sistema poderia reprocessar a tarefa, voltando-a para o status \*pending\*. Aurélio Saraiva concordou que um \*timeout\* poderia ser definido para tarefas automáticas.
  - **Definição dos Próximos Steps (Após Elegibilidade)**: Debora Araujo Pereira sintetizou a ordem até então: \*credit analises\* (análise de crédito) e \*elegibilidade\* seriam \*steps\* separados. O processo começaria na análise de crédito e seguiria para a oferta.
  - **Exclusão de 'Dossier Completed' e Tarefas Paralelas**: Renan Santos descartou a necessidade de um \*step\* para \*dossier completed\*. O orquestrador deve gerenciar automaticamente o paralelismo das tarefas (cerca de oito tarefas separadas) com uma dependência final.
  - **\*\*Discussão sobre o \*Step\* de OTP (One-Time Password)\*\***: Renan Santos inicialmente viu a OTP como uma tarefa necessária para validar o e-mail e telefone do usuário. Aurélio Saraiva argumentou que a validação deveria idealmente ocorrer antes da criação da \*Long Application\*.
  - **Decisão sobre a Inclusão de Autenticação como Step**: A equipe discutiu se a OTP deveria ser uma tarefa no workflow. Mateus Alcova destacou que o pessoal de negócios pode precisar de rastreabilidade (visibilidade) do abandono do cliente nas etapas de validação de e-mail/celular. No entanto, Marcelo Rodrigues (Marcelinho) e Aurélio Saraiva reforçaram que o workflow deve ser agnóstico ao canal. Ronaldo Dias e Debora Araujo Pereira sugeriram que incluir o \*step\* de autenticação como uma única fonte de verdade para o frontend seria vantajoso.
  - **Identificação do Novo Step como 'Autenticação'**: Foi acordado que, se incluído, o \*step\* não seria chamado OTP, mas sim \*Authentication\* (autenticação), focando na necessidade de autenticação do cliente. Aurélio Saraiva notou que o frontend ainda precisaria gerenciar cenários como \*tokens\* expirados.
  - **Estrutura de Steps Consolidada (Parcial)**: Debora Araujo Pereira sintetizou os \*steps\* até o momento: \*análise de crédito\*, \*elegibilidade\*, \*oferta\*, \*autenticação\*, e \*documento\* (coleta de documento).
  - **Documento de Identidade como Step Inicial**: Marcelo Rodrigues (Marcelinho) sugeriu que a coleta de documentos deveria ser simplificada inicialmente para apenas o documento de identidade (\*Documento de identidade\*). O \*step\* de \*documentoscopia\* seria uma caixa preta de validação automática dentro do componente.
  - **Natureza da Tarefa de Documento (Usuário vs. Sistema)**: Houve debate sobre se a tarefa de documento era puramente do usuário (upload) ou se misturava com uma tarefa de sistema (validação). Aurélio Saraiva esclareceu que a conclusão da tarefa do usuário (\*upload\*) poderia disparar uma análise automática em \*background\*, sendo a validação gerenciada pelo componente Trust, que notifica a conclusão via evento Kafka.
  - **Processamento da Validação de Documento**: Debora Araujo Pereira confirmou que, no momento, a ingestão de documento valida apenas o tipo do documento e não se ele pertence ao usuário. Concordou-se que a ingestão deve ser considerada válida, mas a regra do orquestrador decidirá se o cliente deve esperar o resultado da \*documentoscopia\* para seguir.
  - **Definição de Duas Tarefas Distintas para Documentos**: Do ponto de vista do orquestrador, o upload de documento e a validação automática são duas tarefas separadas. A sugestão foi documentar que o componente de \*documentoscopia\* tem um comportamento de orquestração própria, algo que o orquestrador eventualmente deveria gerenciar. Renan Santos destacou que, devido ao custo, idealmente a validação automática não deveria ser iniciada imediatamente.
  - **Início de Componentes de Biometria e Documentoscopia**: Aurelio Saraiva explicou que, para instanciar o componente de biometria ou documentoscopia (BMT e documoscopia), o processo exige uma etapa inicial de \*backend\* para obter e usar um ID de sessão (session ID), que contém todos os parâmetros de sessão para iniciar o componente \*front end\*. O componente \*front end\* só pode ser instanciado e o upload de documentos realizado após a criação da sessão. Este processo é descrito como uma "intenção de biometria" e "intenção de documentoscopia," que na verdade consiste em abrir uma sessão.
  - **Fechamento Automático de Tarefas (Auto-Long)**: Discutiu-se a necessidade de ter um mecanismo para fechar a tarefa de upload após a conclusão. Renan Santos concordou com a sugestão de Marcelo Rodrigues (Marcelinho) de que o próprio componente deveria fechar o \*Auto-Long\* para fazer sentido, embora Debora Araujo Pereira tenha sugerido, como solução temporária, que a equipe pudesse ouvir o evento no LOA e disparar o \*completed\* da \*task\* para o orquestrador. Eles concordaram que, para o momento, o \*Auto-Long\* ouvir o evento parece ser uma solução viável para facilitar, mas, futuramente, o componente deveria ser o responsável por fechar a tarefa.
  - **Opções para Finalização de Tarefas de Usuário**: A equipe discutiu como o sistema pode saber quando a tarefa do usuário (upload de documentos) foi concluída. Mateus Alcova apresentou o "Plano C," que é o método usado em \*Benefícios\*, onde o \*front end\* executa um \*callback\* de \*on success\* (ao término do processo, como o de biometria) e faz uma requisição para finalizar a \*task\*. Renan Santos e Mateus Alcova concordaram que o \*front end\* avisar o BFF ou \*backend\* para atualizar o \*step\* da tarefa do usuário seria o caminho mais fácil.
  - **Segurança e Confiança no Front End**: Marcelo Rodrigues (Marcelinho) enfatizou que o ideal seria que o componente realizasse a finalização pelo \*backend\*, pois o \*front end\* é "totalmente hackeável," e confiar nele para finalizar tarefas de segurança, como validação de fraude, não é recomendável a longo prazo. Eles concordaram que a solução do \*front end\* era um "Plano C" temporário, e o "Plano A" seria o componente realizar o fechamento via \*backend\*, que oferece maior segurança e controle.
  - **Estrutura e Status das Etapas (Steps)**: Debora Araujo Pereira e Renan Santos resumiram os \*steps\* definidos para o processo, que incluem status de Pendente, Completo e Erro, e as etapas de Análise de Crédito (AC), Elegibilidade de Oferta, Autenticação, Coleta e Validação de Documento de Identidade. Eles confirmaram que o status \*Grezone\* (GR) existirá, mas que, nessa primeira etapa, um \*Grezone\* fará com que o \*lead\* seja descartado.
  - **Necessidade de Separar Tarefas de Validação Automática**: A equipe determinou que a etapa de Validação de Documento de Identidade deve ser separada da tarefa de usuário, pois a política de contrato só pode ser executada se o resultado da validação estiver pronto. Eles concluíram que a validação automática precisa existir como um \*step\* para evitar que a política de contrato retorne que o cliente está em \*Grezone\* ou rejeitado, caso a análise não tenha terminado.
  - **Próximos Passos e Componentes de Trusth**: A equipe decidiu encerrar a discussão devido a compromissos de Renan Santos e agendou uma nova reunião para a próxima quarta-feira para confirmar as decisões e levantar mais informações. Eles também confirmaram que, para esta entrega, os componentes de \*Trusth\* para biometria e documentoscopia seriam usados em sua estrutura atual, sem serem integrados como \*widgets\* na nova arquitetura.

## Próximos passos

- Renan Santos irá alinhar com a user assets se o OTP será feito diretamente do frontend com o ALF, sem passar pelo BFF.
  - O grupo precisará definir se a autenticação será uma tarefa no workflow (que substitui o OTP) ou não.
  - O grupo deve tratar manualmente os casos de documentoscopia e biometria, e pensar posteriormente em como mudar o funcionamento nesses dois componentes.
  - Mateus Alcova enviará o guia de integração do componente, que inclui informações sobre o callback de sucesso.
  - The group (Renan Santos, Debora Araujo Pereira, Marcelo Rodrigues (Marcelinho), Aurelio Saraiva, and Mateus Alcova) terá uma nova reunião na quarta-feira para bater o martelo sobre as respostas e definições.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8Upi2MLpieBzySwnxjjcDxIYOAIIigIgABgFCA&detailid=standa
