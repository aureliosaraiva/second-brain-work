# ð Observações  

 mai. 25, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MjVUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento sobre status de PRs, organização de tarefas e estratégias de IA com lançamentos definidos.  
  
**Status PRs e Organização**  
Equipe revisou andamento de solicitações de pull e resolveu problemas de visibilidade no quadro de tarefas. Organização de épicos e histórias foi priorizada para evitar confusões futuras.  
  
**Documentação e Acesso Confluence**  
Criação do time CJ Tools centralizou permissões de documentação. Estratégia de linkagem no Confluence foi definida para manter o agente de IA atualizado automaticamente.  
  
**Estratégias de IA e Lançamento**  
Decidido o desenvolvimento paralelo para Decisões Assistidas e o uso do LangFlow para monitorar métricas. Ficou acordado elaborar anúncio oficial para o lançamento da funcionalidade de IA.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Limpar PR Greenc: Limpar o código de console logs na PR do projeto Greenc e reduzir o tamanho da solicitação de envio.
  - \[Naionara Ramos De Maceda\] Enviar PR Proxy: Enviar a PR para a equipe responsável referente aos erros encontrados no proxy.
  - \[Kauan Takeda\] Criar Demonstração: Criar um vídeo ou apresentação simples demonstrando a implementação das novas funcionalidades para compartilhar com o restante do time.
  - \[Andre Da Silva Cardoso\] Organizar Confluence: Migrar ou organizar a documentação das ferramentas de gestão para uma subpasta dedicada no Confluence.
  - \[Eduardo Alves Leonardo\] Investigar Rastreamento de IA: Verificar com o time de engenharia de aprendizado de máquina se é possível rastrear o texto das perguntas inseridas pelos usuários na ferramenta de IA.
  - \[Eduardo Alves Leonardo\] Comunicar Lançamento: Redigir e publicar um comunicado de lançamento para divulgar a disponibilidade da IA no portal para todo o time.

  
  

### Detalhes

  - **Status das Pull Requests (PRs)**: Naionara iniciou a reunião detalhando o andamento das solicitações de pull, mencionando que o código do Oráculo foi enviado para a equipe responsável e que estão no aguardo de uma resposta. A maioria das outras microfrontends está direcionada à equipe de Funding, e Naionara está verificando os canais apropriados para PRs. Sobre a PR do projeto Greenc, houve o relato de que o código estava extenso, e esforços estão sendo feitos para limpá-lo antes do envio. Adicionalmente, erros no proxy foram movidos para a história de gestão de débitos, conforme solicitado por Túlio, e Naionara planeja enviar a PR em breve para resolver esses pontos.
  - **Visualização do Quadro de Tarefas**: O grupo identificou dificuldades em visualizar tickets específicos, o que levou a uma investigação sobre os filtros ativos no quadro. Com a ajuda de Erika e Ronaldo, foi constatado que o problema de visibilidade estava relacionado a filtros aplicados aos usuários, e não a uma falha no sistema. Andre destacou a necessidade de organizar o quadro, que é considerado confuso, e o grupo discutiu a importância de definir melhor o funcionamento de épicos, histórias e subtarefas para evitar problemas futuros.
  - **Desenvolvimento e Refatoração de Código**: Kauan informou que está trabalhando na adição de configurações e aproveitando para realizar uma refatoração no mesmo PR, visando evitar a duplicação de código. Kauan também confirmou que as funcionalidades da "outra parte" já estão em produção e necessitam apenas do card na página inicial do backoffice. Erika e Kauan alinharam a criação de uma nova tarefa para esse card, esclarecendo a confusão sobre épicos duplicados que haviam sido criados anteriormente.
  - **Acesso e Organização no Confluence**: Eduardo relatou problemas de permissão para criar documentação no espaço do Confluence, o que impediu o progresso em algumas tarefas. Andre, após buscar soluções e verificar o acesso de outros participantes, tomou a iniciativa de criar um time chamado "CJ Tools" para gerenciar as permissões e organizar o espaço de trabalho. A equipe discutiu formas de mover ou consolidar pastas existentes para este novo espaço, com menção à necessidade de consultar colegas em licença caso a migração técnica apresente desafios.
  - **Desenvolvimento Paralelo de "Decisões Assistidas"**: Ronaldo enfatizou a importância de adotar uma estratégia de desenvolvimento paralelo para o projeto de Decisões Assistidas, visando cumprir os prazos do trimestre, em vez de seguir um modelo sequencial. Para apoiar os outros times, Kauan e Andre concordaram com a proposta de criar uma apresentação ou demo gravada que possa ser disponibilizada em um repositório, permitindo que as pessoas consultem as informações conforme necessário, sem a necessidade de reuniões síncronas constantes.
  - **Centralização de Documentação para IA**: Eduardo sugeriu uma estratégia para manter o agente de IA atualizado sem a necessidade de replicar conteúdos manualmente. A ideia é criar uma página no Confluence contendo links para as documentações relevantes, permitindo que o agente acesse essas informações sempre que necessário, mantendo o conteúdo atualizado automaticamente.
  - **Monitoramento e Métricas da IA**: Erika trouxe à pauta a necessidade de métricas de interação para o campo de busca da IA na página inicial, visando entender o uso pela plataforma. Kauan observou limitações técnicas na página inicial atual, que não é em React, tornando o mapeamento complexo, ao contrário da página de resultados. Eduardo apresentou a plataforma LangFlow, que já permite o gerenciamento de chamadas, latência e custos, reportando que nove pessoas interagiram com a ferramenta recentemente.
  - **Investigação sobre Consultas de Usuários**: Erika questionou a possibilidade de rastrear os termos específicos que os usuários digitam no campo de busca da IA, o que ajudaria a refinar as bases de conhecimento. Andre e Eduardo discutiram métodos empíricos e o uso de tokens para estimar custos, reconhecendo que não há um caminho claro para obter esses dados específicos no momento. Eduardo comprometeu-se a consultar a equipe de MLE para verificar se existe viabilidade técnica para esse tipo de rastreamento de consultas.
  - **Divulgação do Lançamento da IA**: O grupo discutiu a importância de comunicar oficialmente a presença da IA no portal. Ficou acordado que será elaborado um anúncio para o canal de releases, garantindo que todos os interessados fiquem cientes da funcionalidade, independentemente de já estarem acessando a ferramenta por curiosidade.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9wARaTwSKpAjvOjIvCE-DxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis