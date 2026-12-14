---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-05-05
datetime_madrid: "2026-05-05 16:34"
datetime_brt: "2026-05-05 11:34"
source: gemini-meet-notes
drive_id: 1RBwu5yVzNTw6FpjBCcXz0dwX02uocJFM-rcRwfoos0k
drive_url: "https://docs.google.com/document/d/1RBwu5yVzNTw6FpjBCcXz0dwX02uocJFM-rcRwfoos0k/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-05_daily-cj-tools-backoffice-platform-squad/gemini-Rwfoos0k.md
raw_id: reu-2026-05-05-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de alinhamento técnico abordou atualizações de projetos, refinamento de funcionalidades e diagnóstico de falhas operacionais.

**Status de projetos técnicos**
Funcionalidades do Green Care avançaram para ambiente Stage e o projeto Improd recebeu atualizações de nomenclatura e ambiente. O Creditor passou por revisão de referências e aplicações para garantir a conformidade dos endpoints.

**Refinamento e falhas técnicas**
Tarefas de Decisões Assistidas foram refinadas para reutilização de abas. Investigação de erro no MDO de Home apontou para possíveis limitações no tamanho do header nas aplicações.

**Padronização de componentes compartilhados**
Decidiu-se que a padronização de elementos estruturais via componentes compartilhados é essencial para manter a consistência. A discussão sobre estes componentes será movida para canais dedicados de liderança.

## Detalhes

- **Atualizações sobre o Green Care**: Naionara Ramos De Maceda relatou que a funcionalidade do Green Care foi subida para o ambiente Stage mais cedo, e quaisquer problemas iniciais já foram corrigidos, permitindo testes adequados. Eles enviaram uma mensagem ao canal da Tried Collections buscando permissão para acessar o restante do sistema, a fim de preencher as páginas e permitir a navegação, mas ainda aguardam uma resposta.
  - **Atualizações sobre o Leng Flow**: Eduardo Alves Leonardo está aguardando o processo de criação do projeto Improd. Foi feita uma atualização no nome do projeto e as alterações foram subidas para fazer referência ao novo projeto, além de ser aberto um PR para alterar as variáveis de ambiente na plataforma BOFC. Aurélio Saraiva confirmou a renomeação do projeto, e Eduardo Alves Leonardo indicou que já integrou um PR para modificar as referências no Yemo, pois estava ocorrendo uma quebra ao tentar acessar referências do repositório anterior.
  - **Ajustes de Creditor e Aplicações**: Aurélio Saraiva destacou a necessidade de verificar as referências no Creditor, incluindo a nomenclatura de \*endpoints\* e aplicações, que estão na pasta \*deploy\*. Eduardo Alves Leonardo concordou com a verificação e confirmou o \*commit\* para a plataforma, que agora pode ser acessada pela aplicação para verificação.
  - **Refinamento de Histórias e Decisões Assistidas**: Kauan Takeda mencionou que a funcionalidade faz parte das tarefas de Decisões Assistidas, cujo nome não é o ideal. Eles se reuniram para refinar as histórias e, embora algumas dúvidas tenham permanecido, algumas tarefas já podiam ser iniciadas, como um esforço para reutilizar abas na página. Kauan Takeda planeja enviar a tarefa para revisão de código em breve, e foi confirmado que haverá um refinamento adicional das demais atividades relacionadas ao tema na tarde do mesmo dia, com a participação de Aurélio Saraiva, para sanar dúvidas.
  - **Investigação de Problema no MDO de Home**: Ronaldo Dias levantou uma questão sobre um possível bug no MDO de Home, que está funcionando nas máquinas de tecnologia, mas não nas da operação, sugerindo que poderia ser um problema de antivírus. Naionara Ramos De Maceda confirmou que o Green Care subiu para o Stage, não para o Improd, e a única coisa em Improd é a originação, que foi atualizada há duas semanas, indicando que a equipe não subiu nada para produção naquele dia.
  - **Análise Técnica e Possível Causa de Erro**: Ronaldo Dias mencionou que o erro reportado é de um \*content type\* vazio e especulou que o problema poderia ser devido a VPN ou antivírus, pois as máquinas da operação são mais gerenciadas do que as de tecnologia. Eduardo Alves Leonardo sugeriu que o problema pode estar relacionado ao tamanho máximo do \*header\* nas aplicações, citando um problema similar recente que foi resolvido aumentando-o.
  - **Impacto do Backoffice no Tamanho do Header**: Aurélio Saraiva questionou se os usuários estavam acessando via link do backoffice ou via URL antiga, destacando que o backoffice insere \*headers\* adicionais, como o \*token\* do usuário e o \*security context\*, o que aumenta drasticamente o tamanho do \*header\* nas aplicações. Se as aplicações na ponta não estiverem configuradas para receber um tamanho de \*header\* maior (como 2048 \*bytes\*), isso pode causar erros, o que exige a modificação das aplicações para suportar \*headers\* maiores.
  - **Discussão sobre Componentes Compartilhados**: Andre Da Silva Cardoso propôs discutir sobre os componentes na reunião da tarde, mas Aurélio Saraiva sugeriu focar a reunião da tarde exclusivamente no \*telef\*, para evitar desvios. Aurélio Saraiva enfatizou que a criação de componentes compartilhados é crucial, pois elementos estruturais idênticos, como títulos, devem ser padronizados e reutilizados, e não configurados manualmente em diferentes abas. O uso de componentes compartilhados evita a necessidade de alterar centenas de arquivos caso haja uma mudança de estilo, como cores ou \*case\*.
  - **Reuniões Futuras e Finalização**: Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas confirmaram que uma reunião sobre os componentes pode ser discutida em outra \*thread\* (como a de \*leadership\*) ou no CJ Tools daily. Ao final da reunião, Tulio Coelho Lemos Freitas e Andre Da Silva Cardoso pediram para Aurélio Saraiva ficar por mais cinco minutos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=cQkByEWpIAVGicvB8TXuDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
