# ð Observações  

 mai. 8, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MDhUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião abordou incidentes técnicos, organização do backlog e definição das ações para conclusão de tarefas.  
  
**Incidentes e Status Técnico**  
Equipe discutiu alta frequência de incidentes no canal Home e atualizações dos projetos Green Cell e Redes D.  
  
**Estrutura do Backlog**  
Identificaram confusão na nomenclatura e estrutura de épicos e histórias, exigindo ajustes para correta extração de métricas.  
  
**Definição de Ações**  
Decidiram buscar esclarecimentos com o responsável sobre o padrão de botões para aprovação ou rejeição de tarefas.

  
  

### Próximas etapas

  - \[Eduardo Alves Leonardo\] Enviar Ticket: Mandar o ticket e dados via Slack.
  - \[Andre Da Silva Cardoso\] Contatar Aurélio: Dar uma cutucada em Aurélio para conseguir uma resposta.
  - \[Kauan Takeda\] Pedir Conclusão: Solicitar a Cloud que finalize a parte do Critas Lab dos endpoints.
  - \[Kauan Takeda\] Compartilhar Resultados: Enviar os resultados e testes finalizados para o grupo revisar.
  - \[Kauan Takeda\] Organizar Board: Renomear os épicos e criar as histórias dentro.
  - \[Erika Miwa Takahama\] Detalhar Spike: Pedir ajuda a Cloud para escrever a descrição detalhada da Spike.
  - \[Erika Miwa Takahama\] Perguntar Aurélio: Questionar Aurélio sobre o fluxo de aprovar reprovar pendenciar tarefas.

  
  

### Detalhes

  - **Atraso Inicial e Presença dos Participantes**: A reunião começou com uma breve espera, enquanto os participantes comentavam que alguns membros, incluindo Andre Da Silva Cardoso e Erika Miwa Takahama, estavam em outra reunião que havia se estendido. Andre Da Silva Cardoso e Erika Miwa Takahama se juntaram e pediram desculpas pelo atraso, explicando que estavam na mesma reunião.
  - **Discussão sobre Incidentes de Produção (BOPs) e Canais de Comunicação**: Eduardo Alves Leonardo e Kauan Takeda comentaram sobre a frequência de incidentes de produção (BOPs) no canal de "Home", que parecia seguir a "Lei de Murphy" desde que a equipe foi reduzida. Andre Da Silva Cardoso e Erika Miwa Takahama confirmaram a alta frequência e a natureza bizarra dos problemas recentes, como o sumiço de vídeos e issues persistentes de biometria e Serasa, além de um problema de marketing no SMS de template que interrompeu os envios.
  - **Atualização do Green Cell e Redes D**: Naionara Ramos De Maceda atualizou a equipe sobre o projeto Green Cell, onde eles estão replicando a configuração do \*backoffice\* em oito \*packages\* – algo inédito em outros projetos. Naionara Ramos De Maceda está investigando os BOPs relacionados a "Home" para garantir que nenhum erro tenha sido causado por eles, mas suspeita que a causa possa estar ligada a algo em "Redes D" ocorrido na semana.
  - **Progresso de Endpoints e Dúvidas sobre Nomenclatura de Tarefas**: Kauan Takeda relatou ter finalizado os \*endpoints\* que já podiam ser concluídos e que Aurélio havia feito o \*merge\* dos novos \*endpoints\* de plataforma. Kauan Takeda notou que os itens de trabalho foram criados com nomes estranhos (P e C, e TCOR e PSJT) e em um projeto diferente (PJT em vez de BPCT), sugerindo que pode ter havido um erro na criação das subtarefas. Andre Da Silva Cardoso compartilhou que também havia questionado as siglas com Aurélio, mas não obteve resposta clara.
  - **Questões sobre Organização de Épicos e Histórias**: Foi discutida a estrutura dos itens de trabalho, pois haviam sido criados vários épicos onde deveriam estar histórias ou subtarefas, o que Kauan Takeda considerou confuso e potencialmente problemático para a extração de métricas. Erika Miwa Takahama concordou que a estrutura estava estranha e sugeriu que Túlio tentasse alterar os épicos para tarefas. Kauan Takeda planeja, por enquanto, renomear os épicos e criar histórias dentro deles.
  - **Protótipos Navegáveis e Spike para Busca de Placa de Veículo**: Erika Miwa Takahama explicou que as \*tasks\* que estão aparecendo se referem à criação de protótipos navegáveis para todas as versões de "Decisão Assistida" para diferentes equipes (formalização, crédito e agora comercial). Erika Miwa Takahama também informou que Tulio concordou em tratar a questão da busca por placa de veículo como uma \*spike\*, que será priorizada após o lançamento de "Decisões Assistidas", e já criaram uma \*spike\* no \*backlog\* para registro.
  - **Revisão da Ação de Concluir Tarefa (Aprovar/Rejeitar)**: Kauan Takeda levantou a necessidade de ter botões de "aprovar" e "rejeitar" na conclusão da tarefa, em vez de apenas um "OK", como atualmente. A equipe discutiu se essa decisão final seria necessária, já que o processo de vistoria não tem uma inteligência automática que calcule o parecer final. Andre Da Silva Cardoso sugeriu que seria útil modularizar a criação desses botões (aprovar/reprovar/pendenciar) para facilitar futuras mudanças e evitar o retrabalho.
  - **Ações e Padrões no Sistema "Autofim"**: A equipe considerou a possibilidade de ter três ações (aprovar, reprovar e pendenciar). Naionara Ramos De Maceda sugeriu que o padrão de "Autofim" fosse mantido, que atualmente possui aprovar e rejeitar e depois um modal de completar a tarefa. Erika Miwa Takahama confirmou que em "Autofim" a decisão é tomada apenas no final da análise, e não por item. A equipe decidiu que Erika Miwa Takahama buscará esclarecimentos com Aurélio sobre as ações necessárias para a conclusão da tarefa.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kjtao2uXjPx1SCPKLVXyDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis