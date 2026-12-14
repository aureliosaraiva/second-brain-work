# ð Observações  

 abr. 22, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA0MjJUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião abordou fluxos de trabalho e avanços no protótipo da plataforma Decisões Assistivas para modernização arquitetural.  
  
**Status de implementações técnicas**  
Equipes finalizaram abas de detalhes e busca, enquanto investigam falhas em staging e problemas de dados nulos. Ajustes pontuais no cabeçalho seguem em desenvolvimento.  
  
**Protótipo Decisões Assistivas**  
Apresentado protótipo da plataforma de gerenciamento de atividades que centralizará notificações e tarefas. Decidiu-se que a estrutura será padronizada e modular para reutilização.  
  
**Responsabilidades e Escopo**  
Time de CJ Tools criará a estrutura base, delegando customizações funcionais aos times de componentes via permissionamento. Refinamentos do escopo serão concluídos na próxima semana.

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Validar Problema: Falar com Aurélio sobre o problema descoberto no MDO para validar sentido.
  - \[Naionara Ramos De Maceda\] Abrir PR: Tentar novo Pull Request com o time de Home.
  - \[Eduardo Alves Leonardo\] Escalar Chamado: Avisar Tulio se o chamado de criação de ambiente não avançar até amanhã ao meio-dia para escalonamento.
  - \[Eduardo Alves Leonardo\] Investigar Nulo: Investigar a fundo a questão de cor e estado do automóvel retornando nulo. Buscar asset completo em staging para realizar testes.
  - \[Erika Miwa Takahama\] Testar Header: Tirar tempo à tarde de hoje para testar a task do header default para Home Equity.
  - \[O grupo\] Refinar Protótipo: Refinar o protótipo de Decisões Assistivas. Definir escopo e priorização, e validar reuso do código da busca de LEPs com Aurélio.

  
  

### Detalhes

  - **Atualizações sobre Feriado e Próximos Dias de Folga**: A reunião começou com comentários informais sobre o término do feriado prolongado e a menção de que a próxima sexta-feira seria dia primeiro, indicando outro dia de folga. Tulio Coelho Lemos Freitas relatou que, apesar de não estar se sentindo totalmente bem, houve uma melhora.
  - **Alinhamento e Estrutura de Comunicação**: Foi discutida a criação de um grupo paralelo de comunicação, que causou confusão para Erika Miwa Takahama, mas Tulio Coelho Lemos Freitas confirmou que Gabi, Maçã e Tati já se alinharam. Tulio Coelho Lemos Freitas acredita que a confusão ocorreu porque Marcos não estava presente nas discussões da semana anterior, e que a visão do projeto não deve ser míope, pois envolve a modernização da arquitetura, e não apenas o CJ Tools.
  - **Status da Implementação do MDO**: Naionara Ramos De Maceda relatou que voltou totalmente à tarefa do MDO após a entrega do visualizador de LPS. Eles descobriram um possível problema durante os testes em \*staging\* e pretendem conversar com Aurélio para validar o achado e submeter um novo \*Pull Request\* (PR).
  - **Acompanhamento do Chamado de Ambiente**: Eduardo Alves Leonardo informou que reabriu um chamado para outro time na segunda-feira para a criação do ambiente, e o time prometeu prioridade. Tulio Coelho Lemos Freitas solicitou que Eduardo Alves Leonardo os notificasse até a hora do almoço do dia seguinte se não houvesse progresso, para que Tulio Coelho Lemos Freitas pudesse escalar a questão.
  - **Atualizações de Desenvolvimento e Ajustes de Seguros**: Kauan Takeda informou que todas as abas na página de detalhes e a funcionalidade de busca estão operacionais após a conclusão das entregas na segunda-feira. Eles estão trabalhando em ajustes identificados durante os testes, como ordenação incorreta de tabelas, e também estão implementando ajustes solicitados pela equipe de seguros. Um desses ajustes é uma correção técnica para evitar chamadas duplicadas no \*header\*.
  - **\*\*Ajustes de \*Header\* Padrão e Testes Pendentes\*\***: Erika Miwa Takahama questionou se a tarefa de ajustar os \*cards\* de resumo no topo estava em andamento, e Kauan Takeda confirmou que está sendo finalizada, incluindo a criação de um \*header\* padrão para \*home equity\*. Kauan Takeda também confirmou que a tarefa de remover a versão e o ID externo (mencionados por Erika Miwa Takahama) está inclusa nesta mesma \*task\*. Erika Miwa Takahama planeja testar as atualizações na tarde daquele dia.
  - **Problema de Retorno Nulo em Dados do Automóvel**: Kauan Takeda relatou que Ronaldo mencionou um problema onde a cor e o estado do automóvel estão sempre retornando nulo, mesmo quando os dados estão preenchidos, indicando um possível problema do lado da equipe. Eduardo Alves Leonardo vai investigar o problema e tentar encontrar um ativo mais completo no \*staging\* para testar.
  - **Discussão e Contexto da Plataforma de Tarefas (Decisões Assistivas)**: Tulio Coelho Lemos Freitas abordou o tópico "Decisões Assistivas", que Erika Miwa Takahama prefere chamar de "Gerenciador de Atividades". Erika Miwa Takahama explicou que a plataforma é para notificação e listagem de tarefas para consultores, operação e formalização, seguindo uma estrutura semelhante à busca de LPS. O objetivo é garantir à liderança que todas as funcionalidades do MDO atual serão atendidas na nova plataforma, motivando o avanço de um protótipo para visualização.
  - **Apresentação do Protótipo de Decisões Assistivas**: Tulio Coelho Lemos Freitas compartilhou um vídeo de um protótipo atualizado, gerado pela Tati, que inclui visões para formalização, crédito e comercial. O protótipo mostra a visão da carteira com filtros, um resumo da proposta, e abas de detalhes para documentos, notas de outras áreas, e a decisão geral (aprovar, pendenciar ou reprovar). Erika Miwa Takahama destacou que o design do protótipo não está 100% finalizado e será ajustado para seguir a mesma estrutura da busca de LPS, mas com um sistema de distribuição de tarefas.
  - **Definição de Escopo e Responsabilidades dos Times**: Tulio Coelho Lemos Freitas e Erika Miwa Takahama esclareceram que o time de CJ Tools é responsável por criar a "casca" ou a estrutura principal da plataforma (cabeçalho, abas, padronização), mas o preenchimento e a customização das abas específicas (como Vistoria, Docs, Biometria) serão responsabilidade dos respectivos times de componentes. O objetivo é evitar customizações específicas para \*Business Units\* (BUs), fazendo a migração para a Creditas como um todo.
  - **Permissionamento e Dúvidas de Reutilização**: Foi esclarecido que o sistema de Decisões Assistivas será o mesmo para todos, mas a visualização e as ações (ex: aprovar/reprovar) serão definidas pelo permissionamento do usuário (formalização, crédito, etc.). Houve uma discussão sobre se a Busca de LPS e o Gerenciador de Atividades deveriam ser blocos separados ou uma solução única, com Erika Miwa Takahama apontando as diferenças de acesso (Busca de LPS é geral, o Gerenciador é carterizado). Kauan Takeda afirmou que as abas que já foram feitas estão separadas e prontas para reuso, mesmo em modais ou outros componentes.
  - **Próximos Passos para o Desenvolvimento da Plataforma**: Tulio Coelho Lemos Freitas ressaltou a necessidade de refinar o protótipo e definir o escopo exato do time de CJ Tools (incluindo Notas e Histórico) em conjunto com Tati, antes de iniciar o desenvolvimento. Ele também enfatizou a importância de definir a ordem de priorização e discutir com Aurélio o que pode ser reaproveitado da solução de LPS. O objetivo é finalizar este refinamento no máximo até o final da próxima semana para iniciar o desenvolvimento.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=i4MLZc0qty1G6QGf1EpUDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis