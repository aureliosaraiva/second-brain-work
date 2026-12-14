---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-04-09
datetime_madrid: "2026-04-09 16:25"
datetime_brt: "2026-04-09 11:25"
source: gemini-meet-notes
drive_id: 1Kca_0zloAeF6xAx-OBUq_4td-StEnCtHoOiO0ZXpvdU
drive_url: "https://docs.google.com/document/d/1Kca_0zloAeF6xAx-OBUq_4td-StEnCtHoOiO0ZXpvdU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Andre Da Silva Cardoso, Aurelio Saraiva]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-09_daily-cj-tools-backoffice-platform-squad/gemini-O0ZXpvdU.md
raw_id: reu-2026-04-09-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Problemas de acesso ao Cloud por incompatibilidade com Linux, ausências de participantes confirmadas, e ajustes necessários para migração de componentes e teste de agentes de IA.

**Acesso Cloud e SO Preferido**
O acesso à ferramenta Cloud não foi solicitado por todos e é inviável no momento devido à incompatibilidade do Linux com a versão oficial, forçando a dependência de versões não homologadas. Houve um breve debate sobre a preferência por Linux para desenvolvimento, contra Mac para design.

**Progresso e Aprovações Pendentes**
A aplicação MDO/Tarefitas foi implantada sem problemas, mas o backoffice e outra tarefa aguardam aprovação de Aurélio e da equipe home, respectivamente, antes de serem movidas para “Done”. Um ajuste de fluxo na IA foi concluído e uma nova tarefa foi aberta para criar o ambiente de produção do agente.

**Filtro de Seguros e V1**
O filtro para a área de Seguros continua sendo um ponto pendente, e uma reunião adicional foi agendada para discutir a implementação de uma solução elegante. Foi decidido que Seguros fará a primeira implementação do filtro, que deve ser o mais agnóstico possível, e o time principal não precisará fazê-lo para a V1.

## Detalhes

- **Acesso à ferramenta Cloud**: Erika Miwa Takahama iniciou a reunião perguntando sobre o acesso ao Cloud, e Kauan Takeda e Eduardo Alves Leonardo indicaram que ainda não o haviam solicitado. Naionara Ramos De Maceda explicou que usam Linux, o que impede o uso da versão oficial do Cloud, que não é compatível com esse sistema operacional, dependendo de versões não homologadas da comunidade, e eles precisariam aguardar uma solução da Anthropic. A conversa desviou brevemente para a preferência de sistemas operacionais para desenvolvimento, com Naionara Ramos De Maceda e Eduardo Alves Leonardo defendendo o Linux devido ao Windows ser lento para desenvolver, enquanto Erika Miwa Takahama defendia o Mac, que consideravam mais adequado para designers.
  - **Atualizações sobre a Participação na Reunião**: Erika Miwa Takahama notou a ausência de dois participantes e verificou que André tinha uma reunião de liderança no mesmo horário, e Naionara Ramos De Maceda confirmou que Túlio também havia avisado que não compareceria. Após a verificação dos presentes, Naionara Ramos De Maceda se preparou para compartilhar a tela e iniciar a discussão sobre as tarefas pendentes.
  - **Progresso da Tarefa MDO (Tarefitas) e Backoffice**: Naionara Ramos De Maceda informou que subiram a parte da aplicação do MDO/Tarefitas e que, até o momento, não houve problemas reportados. Eles notaram que a parte do backoffice está pendente de aprovação de Aurélio, que está de folga, e por isso a tarefa ainda não foi movida para "Done". Outra tarefa está pronta para subir, mas aguarda a aprovação da equipe de \*home\*, e por essa razão será mantida em espera.
  - **Ajustes e Preparação para o Agente em Produção**: Eduardo Alves Leonardo relatou que moveu uma tarefa relacionada à IA para "Done" após realizar testes e um pequeno ajuste no fluxo. Uma nova tarefa foi criada para alterar a URL de consumo do chat, que agora acessará o \*link flow\* diretamente, sem a camada de proxy do Lflow. Eduardo Alves Leonardo também abriu um \*card\* para a equipe de \*foundation\* criar o ambiente de produção do projeto, após o qual a equipe de MLE fará a configuração das variáveis de ambiente e do banco de dados, indicando que o agente estará pronto em produção em alguns dias.
  - **Desafios nos Testes e Ajustes no Código**: Eduardo Alves Leonardo mencionou uma dificuldade em realizar testes locais, especialmente com os que envolvem o \*graph\*, e precisará subir o código para \*stage\* para validação. Kauan Takeda esclareceu que há uma distinção entre os testes unitários quebrados e o teste normal que não pôde ser executado localmente. Naionara Ramos De Maceda também finalizou uma tarefa, mas está segurando a submissão do \*Pull Request\* (PR) até que a parte do \*graphic\* esteja resolvida, mas se ofereceu para enviar o código para revisão.
  - **Configuração de Queries e Migração de Componentes**: Kauan Takeda observou que Aurélio já preparou a configuração inicial do \*graphic\*, e Kauan Takeda acredita que as tarefas não devem entrar em conflito. Eduardo Alves Leonardo informou que fez ajustes na sua tarefa, principalmente na criação de novos arquivos de configuração para registrar as \*queries\*. Kauan Takeda está finalizando os testes unitários e planeja subir o código para \*stage\* para testes; Kauan Takeda também concluiu a migração e criação do componente de \*autocomplete\* da busca, restando apenas o componente PFF.
  - **Adaptações para a Área de Seguros**: Erika Miwa Takahama perguntou sobre o resultado da conversa com a área de Seguros e as adaptações necessárias. Kauan Takeda explicou que houve conversas técnicas para verificar a viabilidade das implementações e que, embora a maioria dos pontos pareça ter um bom caminho, o filtro é uma questão pendente. Fabi, da área de Seguros, marcou outra reunião para discutir o filtro, pois não encontraram uma maneira "elegante" de implementá-lo sem adicionar muita especificidade ao filtro na página de busca.
  - **Implementação do Filtro e Escopo da V1**: A discussão do filtro foi aprofundada, com Erika Miwa Takahama sugerindo que o filtro deveria ser geral, mas ponderando que a necessidade de filtragem pode ser específica para informações exclusivas de Seguros. Kauan Takeda confirmou que, como Seguros é o primeiro a usar e tem a necessidade inicial, eles farão a primeira implementação do filtro, tentando deixá-lo o mais agnóstico possível, e o time principal não precisará fazê-lo para as versões V1 ou V2. Também foi mencionado que se combinou em não criar muitas funcionalidades no momento, pois a solução atual poderá ser descontinuada em breve, o que simplifica o desenvolvimento e o distanciamento das especificações dos \*stakeholders\*.

## Próximos passos

- \[Eduardo Alves Leonardo\] Alterar URL: Modificar chamada de URL que chat consome. Remover camada adicional do proxy do L flow.
  - \[time de foundation\] Criar Ambiente: Criar ambiente de produção para o projeto.
  - \[pessoal de MLE\] Configurar Ambiente: Fazer setup das variáveis de ambiente, banco de dados, após criação do ambiente de produção.
  - \[Eduardo Alves Leonardo\] Validar Tarefa: Ajustar testes unitários que quebraram. Subir código para staging para validação da tarefa.
  - \[Naionara Ramos De Maceda\] Enviar Código: Mandarmos código com commit para revisão, verificando se está no caminho certo.
  - \[Kauan Takeda\] Testar Código: Finalizar testes unitários do código. Subir para staging para realizar testes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PIgF8FtKFRRkDVlcR3ttDxIPOAIIigIgABgFCA&detailid=standa
