# ð Observações  

 mai. 28, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA1MjhUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento estratégico abordou migrações, novas funcionalidades, ferramentas oficiais e organização do backlog de épicos.  
  
**Status da Migração e Rastreamento**  
A migração do Green Care avança com feedback jurídico positivo. A instalação do rastreador de eventos no backoffice foi concluída com sucesso.  
  
**Organização do Backlog CJ Tools**  
Decidiu-se cancelar épicos obsoletos de Decisões Assistidas para otimizar o refinamento. A equipe focará na implementação de edição de dados em solicitações.  
  
**Definições Estratégicas e Ferramentas**  
O Zorro foi validado como a ferramenta oficial para caracterização de Decisões Assistidas. Novas funcionalidades de busca em portais foram integradas ao planejamento.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Kauan Takeda, Edu\] Estudar Carterização: Estudar a solução de carterização de alto fim utilizando os materiais de referência disponíveis no Confluence e Miro para retomar o conhecimento sobre a integração com o CRM.
  - \[Kauan Takeda, Edu\] Documentar Conhecimento: Criar um documento de conhecimento no Confluence após a realização do estudo da solução de carterização.
  - \[Kauan Takeda, Edu\] Analisar Busca: Analisar a possibilidade de adicionar a busca por placa de veículo nas tabelas de visualização de LAEP e decisões assistidas.
  - \[Kauan Takeda, Edu\] Consultar User Asset: Consultar o time de user asset para verificar a viabilidade técnica da busca por placa de veículo na base de dados.
  - \[Kauan Takeda, Naionara Ramos De Maceda, Tulio Coelho Lemos Freitas, Andre Da Silva Cardoso\] Participar Reunião: Participar da reunião de alinhamento sobre carterização e levar dúvidas caso a solução seja definida.

  
  

### Detalhes

  - **Status da Migração "Green Care"**: Naionara relatou que a maioria dos micro-frontends do Green Care já foi migrada, com exceção de dois itens que foram cancelados. Naionara mencionou ter criado um chamado de erro para investigar um problema identificado após mover um card, e observou que, embora existam solicitações de revisão de código (pull requests) e aprovações pendentes, houve falhas no pipeline de um item aprovado que ainda estão sob investigação. Feedback positivo foi recebido da equipe jurídica, indicando que a parte do sistema sob sua responsabilidade está funcionando sem intercorrências.
  - **Estratégia de Novos MDOs**: Andre discutiu a necessidade futura de realizar a transição dos usuários para os novos Objetos de Dados de Mercado (MDOs). O plano estratégico será definido em conjunto com Tulio e Ronaldo, incluindo o suporte de Renato para auxiliar a equipe de Experiência do Cliente (CX) durante a implementação para minimizar resistências.
  - **Implementação do Rastreador de Eventos**: Kauan confirmou a conclusão da instalação do "Event Tracker" para o envio de eventos ao Amplitude, ressaltando que a implementação geral está pronta para uso. O sistema abrange o repositório do backoffice da plataforma e foca especificamente em páginas que contêm o caminho de URL "/application/", como "Decision Reviews" e buscas de leads. Erika solicitou esclarecimentos sobre o escopo exato para garantir o posicionamento correto de métricas de acompanhamento.
  - **Limpeza e Organização dos Épicos CJ Tools**: Tulio revisou o backlog de épicos da iniciativa "CJ Tools" (Ferramentas de Jornada do Cliente). Foi decidido que os épicos relacionados à iniciativa de "Decisões Assistidas"—especificamente a aba de resumo de propostas, o botão de concluir atividade com modal e as regras de bloqueio—devem ser cancelados por estarem desatualizados. Kauan validou essa decisão, e Tulio procedeu com a limpeza para facilitar o refinamento da equipe.
  - **Estratégia de Caracterização (Carterização)**: Tulio apresentou o planejamento para a caracterização de "Decisões Assistidas" e "Comercial", destacando que esses requisitos diferem das tarefas de propostas atuais. Dois épicos distintos foram criados para formalização e comercial. O próximo passo é realizar um estudo da solução de caracterização de "Auto Fim" desenvolvida no final do ano passado, utilizando documentação no Confluence e fluxogramas no Miro como referência. Andre enfatizou que o domínio desse conhecimento é vital para a escalabilidade e agilidade futura em implementações similares. A equipe planeja discutir os detalhes em uma reunião agendada para a tarde.
  - **Edição de Dados em Solicitações de Empréstimo**: Tulio abordou a necessidade de implementar a edição de dados na visualização de solicitações de empréstimo (Loan Applications), funcionalidade que atualmente é restrita à apenas visualização. Esta iniciativa ficará a cargo da equipe de CJ Tools, e foram criadas "spikes" de pesquisa para compreender a execução, divididas entre a solução de visualização completa e o resumo na tela de decisões assistidas.
  - **Discovery do Portal de Operações Agêntico**: Foi mencionado um tópico de descoberta (discovery) de longo prazo referente a um portal de operações agêntico. O tema está sendo gerenciado pelo produto e não requer ações imediatas por parte da equipe técnica.
  - **Melhoria na Busca por Placa de Veículo**: Erika propôs a inclusão de uma funcionalidade de busca por placa de veículo nos portais de LAEP e Decisões Assistidas, além dos campos existentes de CPF e nome, atendendo a uma solicitação anterior da equipe de formalização. Tulio e a equipe decidiram associar essa "spike" ao épico de "Adicionar Card" para garantir o devido acompanhamento, com a concordância de que a equipe de ativos de usuário (User Assets) deve ser consultada para viabilizar a busca na base de dados deles.
  - **Validação do Zorro como Ferramenta Oficial**: Kauan questionou se a caracterização seria desenvolvida internamente ou através de ferramentas externas. Tulio confirmou que o Zorro será utilizado como a ferramenta oficial, devido ao custo-benefício e alinhamento estratégico da Creditas desde o desligamento do Salesforce. A equipe do portal de operações focará em consumir as APIs fornecidas pelo Zorro, evitando a criação de um novo orquestrador de tarefas interno.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qXcAZuD-Q3-LI_6LRRMFDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis