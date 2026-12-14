# ð Observações  

 mai. 5, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MDVUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento técnico abordou atualizações de projetos, refinamento de funcionalidades e diagnóstico de falhas operacionais.  
  
**Status de projetos técnicos**  
Funcionalidades do Green Care avançaram para ambiente Stage e o projeto Improd recebeu atualizações de nomenclatura e ambiente. O Creditor passou por revisão de referências e aplicações para garantir a conformidade dos endpoints.  
  
**Refinamento e falhas técnicas**  
Tarefas de Decisões Assistidas foram refinadas para reutilização de abas. Investigação de erro no MDO de Home apontou para possíveis limitações no tamanho do header nas aplicações.  
  
**Padronização de componentes compartilhados**  
Decidiu-se que a padronização de elementos estruturais via componentes compartilhados é essencial para manter a consistência. A discussão sobre estes componentes será movida para canais dedicados de liderança.

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Contactar Equipe: Dar chama na Tried Collections para conseguir acesso ao sistema.
  - \[Eduardo Alves Leonardo\] Abrir PR: Abrir PR para alterar variáveis de ambiente no BOFC platform.
  - \[Eduardo Alves Leonardo\] Verificar Creditor: Verificar referências Creditor, nomenclatura endpoint e aplicação na pasta deploy. Realizar busca completa para checar pendências.
  - \[Kauan Takeda\] Enviar Code Review: Submeter efec para code review para reutilizar pneus nas abas.
  - \[Ronaldo Dias\] Compartilhar Dica: Compartilhar dica sobre tamanho máximo do header com equipe de operação.
  - \[O grupo\] Resolver Componentes: Continuar a resolver componentes com seguros no thread buu leadership.

  
  

### Detalhes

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