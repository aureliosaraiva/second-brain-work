# ð Observações  

 mai. 11, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MTFUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento técnico abordou migrações de microfrontends e estabilização de instâncias no sistema Backoffice.  
  
**Migração de microfrontends iniciada**  
Projeto Greencare identificou 12 microfrontends para migração. Equipes de Home e Auto equity foram notificadas sobre os testes.  
  
**Instabilidade no sistema Backoffice**  
Tráfego excessivo causou inatividade no Backoffice. Decidiu-se aumentar o número de instâncias para suportar o fluxo operacional.  
  
**Paralelização de tarefas técnicas**  
Definiu-se a separação de tarefas entre BFF e UI. As atividades serão divididas após a finalização dos esquemas.

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Aumentar Instâncias: Mapear necessidade de aumento de instâncias do backoffice. Verificar com Aurélio ou Infraestrutura como resolver a configuração.
  - \[Naionara Ramos De Maceda\] Informar André: Avisar Andre Da Silva Cardoso caso não consiga resposta sobre aumento de instâncias hoje.
  - \[Andre Da Silva Cardoso\] Contatar Aurélio: Enviar mensagem para Aurélio novamente sobre pendência anterior.
  - \[Eduardo Alves Leonardo\] Puxar BFF: Pegar tarefas relacionadas ao BFF após a conclusão do esquema.
  - \[Kauan Takeda\] Puxar UI: Pegar tarefas relacionadas ao UI após a conclusão do esquema.

  
  

### Detalhes

  - **Preâmbulo e Condições Climáticas**: A reunião foi iniciada às 11h da manhã com uma saudação formal e discussões sobre a temperatura ambiente. Andre Da Silva Cardoso comentou que estava em sua terceira reunião com Erika Miwa Takahama naquele dia, e o tópico se voltou para o clima, com Erika Miwa Takahama expressando inveja, pois Andre Da Silva Cardoso estava com 20 graus no Rio de Janeiro. Eduardo Alves Leonardo mencionou que São Paulo teria uma temperatura de 8 graus durante a madrugada devido à proximidade com a serra do mar, enquanto Tulio Coelho Lemos Freitas relatou que sua cidade estava com 25 graus, e Erika Miwa Takahama alertou Tulio Coelho Lemos Freitas para se preparar para um frio e chuva mais intensos na semana seguinte em "In Person".
  - **Atualizações sobre Microfrontends e Migração**: Naionara Ramos De Maceda informou que está atualmente mapeando microfrontends que precisam ser migrados no projeto "Greencare," identificando cerca de 12 itens que exigirão um esforço considerável. Eles também notificaram a equipe de "Home" sobre a migração, o que já resultou em relatórios de bugs, e a equipe de "Auto equity" também foi alertada para iniciar os testes. Naionara Ramos De Maceda mencionou ter problemas relatados e chamados abertos, indicando que estavam preparados para uma "enxurrada de erros".
  - **Questões de Estresse no Backoffice e Necessidade de Instâncias Adicionais**: Houve estresse no Backoffice, com o Gabriel Greco e consultores de auto operação relatando que não conseguiam acessar o sistema, o que Naionara Ramos De Maceda atribuiu a um possível excesso de tráfego das equipes "Home" e "Auto equity" acessando simultaneamente. Naionara Ramos De Maceda verificou que o Backoffice tem apenas duas instâncias, enquanto o Backoffice Platform tem quatro, e sugeriu que seria necessário aumentar o número de instâncias para evitar impactos. Eles pretendem mapear a situação para resolver a questão com Aurélio e com a equipe de infraestrutura, com Andre Da Silva Cardoso oferecendo-se para conversar com "os anunos" caso Naionara Ramos De Maceda não consiga uma resposta até o final do dia.
  - **Gerenciamento da Transição e Comunicação com as Equipes**: Naionara Ramos De Maceda tranquilizou Andre Da Silva Cardoso de que a situação no Backoffice não envolveu grosseria, mas sim questionamentos sobre a inacessibilidade, e que o problema pode estar relacionado ao excesso de tráfego e ao fato de o Zorro Zorro também não estar funcionando. Eles comunicaram à equipe que a queda do MDO (sistema antigo) demorará, e que funcionalidades que não podem ser realizadas no Backoffice devem continuar sendo feitas no MDO, que ainda funciona, para uma transição mais tranquila. Kauan Takeda sugeriu que as pessoas deveriam continuar usando o MDO para funcionalidades não exclusivas do Backoffice para evitar sobrecarregá-lo, e Naionara Ramos De Maceda confirmou que já havia feito essa comunicação, alertando que em casos de problemas, como uma página em produção que não abre no "Auto equity," o MDO deve ser usado.
  - **Atualização e Paralelização de Tarefas (Esquemas, BFF, UI)**: Eduardo Alves Leonardo perguntou a Andre Da Silva Cardoso se havia novidades sobre Aurélio, mas Andre Da Silva Cardoso indicou que não havia recebido resposta e que o cutucaria novamente. Kauan Takeda relatou que finalizou o refinamento de três épicos ou histórias (esquemas, BFF, e UI), que possuem interdependência, e não está claro o quanto pode ser paralelizado. Kauan Takeda sugeriu que eles pudessem parear inicialmente para entender a possibilidade de paralelização, e Eduardo Alves Leonardo propôs que, após a conclusão dos esquemas, eles poderiam separar as tarefas, com Eduardo Alves Leonardo cuidando do BFF e Kauan Takeda do UI. Kauan Takeda confirmou que compartilhou o PRD e o Texpack e que as tarefas estão bem descritas.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=A5aIhGOm28oqh5Ur9m_MDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis