---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-17
datetime_madrid: "2026-03-17 15:16"
datetime_brt: "2026-03-17 11:16"
source: gemini-meet-notes
drive_id: 1bEquuRUoCaXCrz5LrJPBsMDgZO-osrAsGzHKcT-TWnM
drive_url: "https://docs.google.com/document/d/1bEquuRUoCaXCrz5LrJPBsMDgZO-osrAsGzHKcT-TWnM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda]
absent: [Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-17_daily-cj-tools-backoffice-platform-squad/gemini-KcT-TWnM.md
raw_id: reu-2026-03-17-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O progresso de tarefas atuais foi revisado com foco na barra de busca, incluindo ajustes visuais e a definição da URL de redirecionamento, junto com uma discussão sobre o tema visual da página inicial.

**Status e progresso de tarefas**
A tarefa principal foi enviada e requer a instalação do enabler para avançar com outras demandas. A barra de busca foi finalizada, mas a submissão para validação de PR levanta preocupações sobre a estabilidade do pipe.

**Redirecionamento da barra de busca**
Os ajustes visuais da barra de busca foram concluídos, e foi decidido usar a query na URL em vez do cache para manter a persistência da mensagem. A estrutura da URL para o redirecionamento foi definida, utilizando o parâmetro message em /AI/chat/.

**Discussão sobre tema visual**
Foi levantada a questão de a página home não estar usando o tema Material, devido à sua tecnologia ser EJS e não React. A equipe discutiu a inconsistência de ícones, observando que o backoffice utiliza Lucid Icons, e verificará a implementação do sistema Autofim como referência.

## Detalhes

- **Status e Progresso das Tarefas Atuais**: Kauan Takeda informou que a tarefa deles foi enviada pela manhã e requer a instalação do \*enabler\* para prosseguir com outras demandas. Kauan Takeda finalizou a barra de busca, que está rodando em \*pipe\* e foi submetida para validação (PR), embora exista a preocupação de que isso possa quebrar o \*pipe\*. Eduardo Alves Leonardo está aguardando o \*ticket\* com a equipe de dados para a tarefa de mais de 10 \*pikes\* sobre o \*brain\*.
  - **Ajustes Visuais e Redirecionamento da Barra de Busca**: Eduardo Alves Leonardo finalizou os ajustes visuais da barra de busca na \*home\* do \*backoffice\*. Havia um detalhe pendente sobre a persistência da mensagem ao redirecionar para a página de chat, que inicialmente envolveria usar o \*cache\* da aplicação, mas agora a abordagem será usar a \*query\* na URL, conforme sugestão de Kauan Takeda. Eduardo Alves Leonardo está ajustando para essa abordagem e verificando se é possível testar localmente com as duas aplicações rodando, ou se a validação do redirecionamento exigirá o \*stage\*.
  - **Definição da URL para Redirecionamento**: Kauan Takeda e Eduardo Alves Leonardo definiram a estrutura da URL para o redirecionamento da barra de busca. O \*package\* está atualmente em \`/AI\`, e foi sugerido usar \`/AI/chat/\` seguido pelo conteúdo, sendo acordado que \`message\` seria um bom nome para o parâmetro. Eduardo Alves Leonardo mencionou que vai tentar apontar para a \*master\*, mesmo que a página de destino ainda não esteja disponível.
  - **\*\*Discussão sobre o Tema Visual da Página Inicial (\*Home\*)\*\***: Erika Miwa Takahama levantou uma dúvida sobre se a página inicial está usando o tema \*Material\*. Kauan Takeda expressou a crença de que a \*home\* não está usando a biblioteca \*Material\* modificada da Creditas, pois a tecnologia dela é EJS (HTML puro \*embedado\* em JavaScript), e não React, que é a tecnologia da biblioteca. A equipe reconheceu que a transição para incluir o tema seria complicada e talvez envolvesse a necessidade de consultar Aurélio sobre a decisão original de fazer a página dessa forma, o que possivelmente foi um esforço apressado.
  - **Discussão sobre a Estilização e o Uso de Ícones**: Eduardo Alves Leonardo notou que transferir a página \*home\* para o \*backoffice platform\* facilitaria problemas de estilização, pois o desenvolvimento direto em HTML/CSS limita o acesso às bibliotecas disponíveis no React. Erika Miwa Takahama mencionou que o \*card\* na \*home\* estava com um ícone diferente do esperado e que o problema pode ser devido ao \*backoffice\* usar \*Lucid Icons\*, e não os ícones \*Material\*. Kauan Takeda havia usado inicialmente ícones do Google, que é a base do \*Material\*, por ser a opção mais próxima, e propôs tentar usar os \*Lucid Icons\* também, observando que o botão de envio no \*Figma\* também é diferente do que está sendo usado no \*Material\*.
  - **\*\*Ícones no Contexto do \*Autofim\*\*\***: Erika Miwa Takahama sugeriu que a transição para os \*Lucid Icons\* ocorreu possivelmente com o desenvolvimento do sistema \*Autofim\*. Kauan Takeda se comprometeu a verificar como o \*Autofim\* está implementando os ícones para tentar replicar o uso. A questão do uso de ícones foi classificada como um detalhe extra.
  - **Encerramento da Reunião**: Andre Da Silva Cardoso encerrou a reunião, confirmando que não havia mais reuniões agendadas para eles naquele dia e desejou um bom dia a todos .

## Próximos passos

- Kauan Takeda vai tentar pegar os ícones do Lucid, verificando como o autofim está usando, e tentar copiar o padrão para uso.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hoL21EU7lTDyI15Q0FqJDxIOOAIIigIgABgFCA&detailid=standa
