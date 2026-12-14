# ð Observações  

 jun. 9, 2026

## Alinhamento Novo AE \[prodtech e design\]

convidado [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjA2MDlUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### Resumo

Reunião de alinhamento sobre unificação de equipes, integração de sistemas e planejamento estratégico de componentes do projeto.  
  
**Unificação e escopo operacional**  
Equipes de User Assets foram unificadas para integrar novos membros durante bloqueios de fornecedores. A gestão de escopo priorizou evitar hiperespecialização para garantir conhecimento distribuído.  
  
**Planejamento de prazos e componentes**  
Componentes de vistoria serão tratados individualmente para melhorar o acompanhamento de dependências. Decidiu-se adiar a funcionalidade de refluxo para o terceiro trimestre.  
  
**Arquitetura e gestão de dados**  
Consultas via API substituirão a dependência de eventos para obter dados de contratos. O foco permanece no desenvolvimento atual enquanto se planeja a integração com o orquestrador.

  
  

### Próximas etapas

  - \[Leonardo Sciola\] Unificar Times: Confirmar com Gabi a efetivação da unificação das equipes de orquestração e implantação.
  - \[Renan Santos\] Obter Contexto: Acompanhar a reunião com Gustavo e o time de desenvolvimento para obter contexto sobre o portal de operações.
  - \[Renan Santos\] Compartilhar Projetos: Adicionar Leonardo Sciola aos compartilhamentos do projeto para permitir acompanhamento direto.
  - \[Leonardo Sciola\] Estruturar Épicos: Separar a estrutura de épicos na planilha de controle para integrar vistoria, residência e os respectivos componentes individualmente.
  - \[Leonardo Sciola, Renan Santos\] Alinhar Dados: Definir os requisitos de implementação para os campos de dados do projeto com Aurélio.
  - \[Leonardo Sciola\] Mapear Refluxos: Finalizar o mapeamento dos fluxos de refluxo existentes no orquestrador.

  
  

### Detalhes

  - **Início da reunião e alinhamento de agenda**: Tatiana Nogueira, Renan Santos e Leonardo Sciola realizaram um alinhamento inicial para a reunião, resolvendo questões técnicas de áudio que estavam ocorrendo. Tatiana Nogueira confirmou com Renan Santos a disponibilidade para a agenda de crédito às 15 horas, com Renan Santos pontuando que participaria apenas da primeira meia hora devido a um compromisso prévio com Gustavo.
  - **Unificação das equipes de User Assets**: Leonardo Sciola e Renan Santos discutiram a unificação das equipes de User Assets, aproveitando o retorno de Gustavo de férias. O foco imediato será integrar Gustavo e Kiddo às atividades em curso, dado que o trabalho de vistoria está temporariamente bloqueado por uma dependência de fornecedor, mantendo o foco no portal de operações enquanto essa questão não é resolvida. Renan Santos agendou uma reunião com Gustavo e Kiddo para nivelar o contexto técnico e alinhar os próximos passos.
  - **Nomenclatura e escopo da equipe**: O grupo debateu o nome e o escopo da equipe unificada, considerando utilizar "Arquitetura" ou "Orquestração" para melhor refletir as responsabilidades que envolvem user assets, pessoas e contas. Leonardo Sciola enfatizou a necessidade de uma gestão de escopo consistente, destacando a importância de evitar a hiperespecialização de desenvolvedores para que o conhecimento seja distribuído, prevenindo dependências críticas em uma única pessoa.
  - **Gestão de metas e prioridades**: Leonardo Sciola apresentou a planilha de controle de tarefas, e o grupo revisou as prioridades até o final do mês. Eles identificaram a necessidade de ajustar as datas de entrega de User Assets devido a mudanças na capacidade da equipe e notaram a inclusão de uma tarefa para implementação de parâmetros de CRM, solicitada por Renan Santos.
  - **Desafios com fornecedor e experiência do parceiro**: Foi discutida a dependência atual do fornecedor para a funcionalidade de vistoria, que utiliza uma integração de iframe não ideal. Renan Santos explicou que, embora a experiência atual baseada em link seja funcional, a equipe está buscando outros fornecedores para melhorar a experiência do parceiro, uma vez que a solução atual é considerada insuficiente.
  - **Progresso da Orquestração e do Hub**: A equipe alinhou que começará a implementação de novos componentes pelo de vistoria, dada a estrutura replicável, e avançará para os demais conforme a viabilidade. Leonardo Sciola e Renan Santos avaliaram que a conclusão dos testes dependerá da disponibilidade de componentes geridos por outras squads, como os de vistoria e residência.
  - **Segregação de componentes e planejamento de prazos**: Para garantir maior clareza nas dependências, Renan Santos sugeriu tratar cada novo componente (como vistoria e residência) como um item separado na gestão. Leonardo Sciola concordou com a estratégia de separar esses fluxos, incluindo o refluxo do orquestrador, para facilitar o acompanhamento. Foi decidido que a funcionalidade de refluxo será movida para o Q3, permitindo um planejamento adequado sem comprometer as entregas do trimestre atual.
  - **Gestão de dados e integrações**: Leonardo Sciola pontuou dificuldades em obter informações específicas, como dias de atraso de contratos, que não estão estruturadas na plataforma atual e residem em sistemas de Loa servicing. O grupo concordou que, em vez de depender de eventos para propagar esses dados, a solução ideal para o futuro seria realizar consultas via API no momento da necessidade, evitando a propagação de informações voláteis.
  - **Estratégia para refluxo e decisões assistidas**: Renan Santos detalhou a necessidade de adaptar o orquestrador para lidar com a lógica de refluxo, permitindo que tarefas retornem ao estado pendente conforme necessário. Essa dinâmica envolve integrar o orquestrador com o sistema de Decisões Assistidas. Leonardo Sciola e Renan Santos discutiram a possibilidade de futuras automatizações para o refluxo, mas reconheceram que, no momento, o processo depende de ações manuais, sendo necessário planejar e consultar Aurélio para definir a arquitetura correta nos próximos passos.
  - **Encerramento da discussão**: A equipe reafirmou o plano de manter o foco no desenvolvimento atual e adiar a implementação completa do refluxo para o Q3, utilizando o tempo restante para planejamento técnico e alinhamento com os responsáveis pelas áreas de dados e arquitetura.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VfVhuSFYCdlcdtTITgvnDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis