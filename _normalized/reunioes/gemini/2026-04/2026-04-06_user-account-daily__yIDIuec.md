---
title: "[User Account] Daily"
date: 2026-04-06
datetime_madrid: "2026-04-06 15:44"
datetime_brt: "2026-04-06 10:44"
source: gemini-meet-notes
drive_id: 1U_M7rjzFNvr0pA2wZs-5h-5tvFILFEoephl_yIDIuec
drive_url: "https://docs.google.com/document/d/1U_M7rjzFNvr0pA2wZs-5h-5tvFILFEoephl_yIDIuec/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-06_user-account-daily/gemini-_yIDIuec.md
raw_id: reu-2026-04-06-user-account-daily
---

# [User Account] Daily

## Resumo

O encontro de atualizações de tarefas envolveu a conclusão de pendências de David Alves Pereira e Thiago Kido, com Rudolfo Borges Oliveira apresentando correções aprovadas e um plano para desenvolver a estrutura de *steps* antes do *hábito*.

**Atualizações e pendências em andamento**
Thiago Kido e David Alves Pereira atualizaram o status de suas tarefas, com a tarefa de *asset* de Thiago Kido pendente apenas de testes em *stage*. David Alves Pereira estava finalizando sua tarefa da sexta-feira e subindo para *stage* para testes.

**Correções e priorização de** ***steps***
Rudolfo Borges Oliveira relatou que 2 correções foram aprovadas em PR, e decidiu priorizar a implementação da estrutura dos *steps* após a reunião de quinta-feira. O desenvolvimento dos *steps* será feito de modo que a estrutura possa ser desativada para não aparecer nas etapas não-atuais.

**Dúvidas sobre o CNPJ em** ***Assets***
Lucas Souza consultou a equipe sobre a presença de CNPJ em *assets* para auxiliar a *squad* de KLO a ajustar o sistema para CNPJ alfanumérico. A equipe não conseguiu confirmar a presença do CNPJ em *assets* V1, mas especularam que a informação poderia estar em *trust* ou *autofin*.

## Detalhes

- **Atualizações de tarefas do Thiago Kido**: Thiago Kido relatou que tinha duas tarefas em andamento, priorizando uma delas ("deet") e deixando a atualização do "toolkit", solicitada por Aurelio, flegada por estar demorando mais do que o esperado. A tarefa de \*asset\* estava pendente apenas de testes em \*stage\* antes de ser liberada para revisão.
  - **Atualizações de tarefas do David Alves Pereira**: David Alves Pereira informou que a tarefa que havia sido combinada na sexta-feira estava prestes a ser concluída e que estava subindo para \*stage\* para testes. Eles planejavam enviar o \*Pull Request\* (PR) logo em seguida para o pessoal validar.
  - **Atualizações de correções do Rudolfo Borges Oliveira**: Rudolfo Borges Oliveira comunicou que as correções sob sua responsabilidade foram subidas na quinta-feira, e duas delas já haviam sido aprovadas em PR e colocadas em validação para a próxima janela de validação. Eles também subiram uma alteração recente relacionada ao \*skip\* de telefone do OTP e iriam verificar com David Alves Pereira e Thiago Kido se havia mais tarefas para começar, ou então iniciariam o \*discover\* para o desenvolvimento da parte de \*hábito\*.
  - **\*\*Ajustes de \*frontend\* e \*layout\*\*\***: Erika Miwa Takahama levantou a necessidade de ajustes de \*layout\* no \*frontend\*, mencionando especificamente a fonte, que estava parecendo estranha. Rudolfo Borges Oliveira se comprometeu a criar uma \*task\* para isso, coletar todos os pontos levantados por Erika Miwa Takahama em uma única \*task\* e compartilhá-la para garantir que nada fosse esquecido.
  - **\*\*Implementação de \*steps\*\*\***: Rudolfo Borges Oliveira considerou priorizar a implementação dos \*steps\* (passos) antes do \*hábito\*, pois seria um ajuste rápido, após a reunião de quinta-feira, onde Mateus mostrou a estrutura no orquestrador para passar a quantidade de \*steps\* e o \*step\* atual como \*custom props\*. Eles planejavam coordenar com Mateus e aplicar isso no componente de Pix Dados Adicionais.
  - **\*\*Discussão sobre a exibição de \*steps\* em outras etapas\*\***: Lucas Souza questionou se outras etapas teriam a funcionalidade de \*steps\*. Rudolfo Borges Oliveira explicou que, por enquanto, apenas a etapa atual teria a estrutura de \*steps\*, pois a interface para isso ainda não havia sido definida ou discutida para outras etapas como \*trusth\*, \*documentoscopia\* e \*biometria\*, que sequer estavam no \*Customer Journey\* (CJ).
  - **\*\*Acordo sobre o desenvolvimento e desativação dos \*steps\*\*\***: Erika Miwa Takahama e Lucas Souza discutiram a possibilidade de desenvolver a estrutura dos \*steps\* e deixá-la desligada para que estivesse pronta quando \*Trust\* fosse integrado ao \*Customer Journey\*. Rudolfo Borges Oliveira concordou em criar a estrutura e deixá-la desativada por enquanto, evitando que apenas as etapas atuais tivessem os passos visíveis.
  - **\*\*Consulta sobre o CNPJ em \*Assets\*\*\***: Lucas Souza perguntou aos colegas que trabalharam em \*assets\* se havia alguma informação de CNPJ armazenada, pois a \*squad\* de \*KLO\* precisaria ajustar o sistema para aceitar CNPJ alfanumérico e eles não tinham experiência com \*assets\*. Thiago Kido e David Alves Pereira informaram que, apesar de terem olhado pouco, não viram entrada de dados para CNPJ; David Alves Pereira notou apenas solicitações de CPF, mas sugeriu verificar a base de dados.
  - **Localização de informações de CNPJ**: Rudolfo Borges Oliveira e David Alves Pereira confirmaram que focaram na V1 do sistema e não olharam a V0. André Da Silva Cardoso e Rudolfo Borges Oliveira especularam que informações de CNPJ poderiam estar mais relacionadas a \*trust\* ou \*autofin\* (devido a lojas e pacotes), e não a \*asset\* puro, com a possibilidade de existir no \*Collection Platform\* ou em tabelas de relacionamento com logistas. Lucas Souza confirmou a presença de CNPJ na V0 de \*home\*.

## Próximos passos

- \[Thiago Kido\] Testar Asset: Testar a funcionalidade de asset no ambiente de stage. Liberar para a equipe revisar após a conclusão dos testes.
  - \[David Alves Pereira\] Deploy Stage: Subir a tarefa concluída (deets) para o ambiente de stage. Realizar testes necessários no stage.
  - \[David Alves Pereira\] Enviar PR: Enviar o Pull Request (PR) para validação da equipe após finalizar os testes no stage.
  - \[Rudolfo Borges Oliveira\] Verificar Tarefas: Verificar com David e Kido se existem mais tarefas pendentes para serem puxadas.
  - \[Rudolfo Borges Oliveira\] Iniciar Discover: Iniciar o processo de descoberta (discover) para o desenvolvimento da funcionalidade hábito, caso não haja outras tarefas pendentes.
  - \[Rudolfo Borges Oliveira\] Corrigir Layout: Criar uma única task para consolidar todos os pontos de correção de layout, incluindo a fonte. Compartilhar a task consolidada com Erika para revisão.
  - \[Rudolfo Borges Oliveira\] Implementar Steps: Coordenar com Mateus para utilizar a estrutura de steps via custom props do orquestrador. Implementar o componente de passos no componente Pix dados adicionais, mantendo-o desabilitado.
  - \[KLO squad\] Conduzir Spike: Conduzir uma spike para investigar a aceitação de CNPJ alfanumérico em assets. Realizar busca no código, verificar a V0 e a base de dados (Collection Platform).
  - \[David Alves Pereira, Thiago Kido, Rudolfo Borges Oliveira\] Suporte KLO: Fornecer suporte e orientação à equipe KLO sobre o conhecimento de assets durante a spike.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6wVCfHNm7XnFKJJiBljpDxIOOAIIigIgABgFCA&detailid=standa
