---
title: "[User Account] Daily"
date: 2026-03-23
datetime_madrid: "2026-03-23 14:48"
datetime_brt: "2026-03-23 10:48"
source: gemini-meet-notes
drive_id: 1OF4Tf7pfbeRmAx1Wzi-G9bHF3J0rctemBogqp0FToUQ
drive_url: "https://docs.google.com/document/d/1OF4Tf7pfbeRmAx1Wzi-G9bHF3J0rctemBogqp0FToUQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-23_user-account-daily/gemini-qp0FToUQ.md
raw_id: reu-2026-03-23-user-account-daily
---

# [User Account] Daily

## Resumo

O status do filho de David Alves Pereira foi discutido com validação pendente do teste integrado, enquanto problemas de Linter levaram à remoção de itens com início do trabalho na tela Pix.

**Validação de Teste Integrado**
O teste integrado com Mateus está em validação, apesar de o local já ter sido validado. Rudolfo Borges Oliveira aguarda resposta para agendar o teste e irá compartilhar o horário com a equipe.

**Remoção de Linter e Tela Pix**
Problemas de Linter em componentes existentes retornaram ao gerar o MFE, exigindo a remoção de itens. O trabalho na tela de Pix começou com verificação de regras de CPF, inferindo o tipo pelo formato.

**Decisão de Backend Low Application**
Foi decidida a criação de uma tarefa para o backend 'low application bank details' seguindo o padrão de nomenclatura 'bank details' do monorepo. A equipe concordou em usar Kotlin, Spring 3, e Java 25 para a aplicação.

## Detalhes

- **Status de Saúde do Filho de David Alves Pereira**: David Alves Pereira relatou que seu filho está melhor após uma ida ao hospital na sexta-feira, onde recebeu antibióticos devido a um quadro de diarreia. O antibiótico parece estar fazendo efeito, com os sintomas diminuindo significativamente no domingo, e a criança pôde ir para a creche; a medicação deve ser tomada até o dia seguinte. Andre Da Silva Cardoso sugeriu que David Alves Pereira pergunte à médica sobre a Enterogermina, um probiótico líquido, que auxilia na recuperação da flora intestinal.
  - **Validação e Teste Integrado com Mateus**: Rudolfo Borges Oliveira mencionou que a tarefa de teste integrado com Mateus está em validação e pendente, mesmo que o local já tenha sido validado. Rudolfo Borges Oliveira sinalizou que está aguardando uma resposta de Mateus para agendar o teste e irá compartilhar o horário com a equipe, abrindo uma agenda para quem quiser participar, e David Alves Pereira confirmou que participará se Rudolfo Borges Oliveira apenas enviar o link.
  - **Remoção de Linter e Criação de Tela de Pix**: Rudolfo Borges Oliveira relatou que o problema de Linter em componentes existentes retornou ao gerar o MFE, e eles tiveram que remover itens, o que levou tempo, e a PR está sendo subida para resolver esse problema. Rudolfo Borges Oliveira também começou a trabalhar na tela de Pix, verificando regras de CPF, e acredita que o processo funcionará sem um seletor de tipo, inferindo o tipo a partir do formato.
  - **Discussão sobre o Backend Low Application Bank Details**: Rudolfo Borges Oliveira identificou a necessidade de criar uma tarefa para a aplicação de backend \`low application bank details\`, seguindo o padrão de nomenclatura \`bank details\` do monorepo. David Alves Pereira levantou a questão sobre a linguagem de backend a ser usada, pois essa aplicação estará fora dos serviços existentes, e o time concordou em seguir a mesma estratégia do \`low application proposal\`, utilizando Kotlin e Spring 3 com Java 25.
  - **Finalização da Tarefa de David Alves Pereira**: David Alves Pereira estava finalizando sua tarefa na quinta-feira, mas devido a questões pessoais na sexta, acabou se dedicando mais tarde, e eles informaram que já está concluindo e irá subir a PR em breve. Rudolfo Borges Oliveira solicitou que David Alves Pereira sinalize assim que subir a branch, pois a construção de uma página depende do trabalho deles, e eles planejam usar a branch de David Alves Pereira mesmo que ainda não tenha sido aprovada.
  - **Status do PR e Analytics de Thiago Kido**: Thiago Kido abriu o PR da sua tarefa, mas o deixou em rascunho enquanto aguarda o pessoal gerar o \*event track\*. Eles decidiram que irão passar as flags de \*analytics\* para \`false\` e liberar o PR, voltando posteriormente para liberar as flags e adicionar as chaves, para não deixar o PR parado e permitindo que Rudolfo Borges Oliveira possa puxar a tarefa \`loan application bank details\`.
  - **Decisão sobre Telas de Erro de Retentativa**: Rudolfo Borges Oliveira discutiu com Erika Miwa Takahama e Lucas Souza a decisão de que as telas de retentativa de erro não fazem mais sentido, pois, em caso de erro, a lógica definida é devolver o fluxo para o orquestrador. Erika Miwa Takahama confirmou que irá remover essas telas do Figma, permanecendo apenas o erro genérico para casos como a falha ao buscar o Pix pelo CPF.
  - **Pendências de Telas de Erro e Steps**: Rudolfo Borges Oliveira levantou que a equipe precisa decidir sobre o tratamento da tela de erro e os \*steps\* do processo, pontos que ninguém estava trabalhando. Lucas Souza havia entendido que a equipe de orquestrador estava lidando com os \*steps\*, mas Rudolfo Borges Oliveira esclareceu que eles estão focados na persistência dos \*steps\* no banco, enquanto o time precisa cuidar da visualização dos \*steps\* entre o componente e o orquestrador web. Lucas Souza afirmou que irá sinalizar para Tati, a pessoa de produto, para ajudar a definir se essas tarefas devem cair para a equipe ou se a outra turma deve priorizá-las.
  - **Esclarecimento da Estrutura Low Application Bank Details**: Thiago Kido pediu esclarecimentos sobre a função da aplicação \`low application bank details\`, e Rudolfo Borges Oliveira explicou que ela seguirá o padrão de nomenclatura do componente no monorepo e terá o domínio da \*Loan Application\* sem engordar o repositório principal. A principal função inicial será chamar o \*Decision\* para iniciar o fluxo de validação e tratar quaisquer regras de negócio, mas o serviço foi pensado para não ter banco de dados, seguindo o modelo do \*Proposal\*.

## Próximos passos

- Rudolfo Borges Oliveira irá compartilhar o horário da reunião para o teste integrado com Mateus, assim que ele colocar um horário, e criar a task de criação do low application bank details.
  - David Alves Pereira irá mandar o PR da atividade que está finalizando em cerca de 10 minutos e sinalizar Rudolfo Borges Oliveira quando subir a branch.
  - Rudolfo Borges Oliveira irá puxar a branch de David Alves Pereira para continuar a construção da página que depende dela, assim que David Alves Pereira sinalizar que subiu.
  - Thiago Kido irá passar as flags de analytics para false e liberar o PR em rascunho, retornando para liberar as flags e adicionar as keys mais tarde.
  - Erika Miwa Takahama irá remover as telas de retentativa de erro do Figma, mantendo apenas a tela de erro genérico.
  - Lucas Souza irá sinalizar a Tati sobre o ponto dos steps, para que ela ajude a entender se o trabalho cairá para o time ou se a turma de orquestrador deve priorizar.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=bu_Z-G1gDhna1p2DRdRPDxIPOAIIigIgABgFCA&detailid=standa
