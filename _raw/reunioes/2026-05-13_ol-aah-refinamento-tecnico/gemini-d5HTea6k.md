# ð Observações  

 mai. 13, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA1MTNUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### Resumo

A equipe debateu estratégias de teste e部署, decidindo padronizar aprovações para deploys em Staging.  
  
**Estratégias de teste e Staging**  
A equipe avaliou o uso de ambientes de preview e testes unitários para evitar concorrência. Foi decidido padronizar a aprovação de deploy para Staging em todos os repositórios.  
  
**Otimização de processos e ferramentas**  
Discussões incluíram o uso de automação para pipelines e melhorias na segurança de acesso a dados. Avaliou-se a implementação de testes de fumaça para monitoramento automático.  
  
**Versionamento de workflows no Temporal**  
O grupo analisou desafios de imutabilidade no Temporal durante atualizações de fluxos de trabalho. A solução envolve implementar versionamento para garantir a estabilidade de processos em execução.

  
  

### Próximas etapas

  - \[O grupo\] Investigar Erro Tela: Investigar problema da tela de erro que direciona muitos usuários. Analisar o que pode estar causando este comportamento.
  - \[Renan Santos\] Configurar Aprovação Deploy: Configurar aprovação manual de deploy. Aplicar no staging de todos os repositórios.
  - \[Aurelio Saraiva\] Liberar Acesso Admin: Conceder acesso de administrador para Renan Santos. Garantir autonomia para configurar repositórios.
  - \[Renan Santos\] Criar História Preview: Criar história de implementação de ambiente preview. Focar nas aplicações frontend (Cloudflare).
  - \[Renan Santos\] Renomear Task ID: Renomear tarefa de serialização de Platform ID. Mudar de Orchestrator para Microservice Toolkit.
  - \[O grupo\] Revisar Migração DevX: Revisar quais projetos precisam migrar. Confirmar uso da Dev Experience em todos os projetos da tribo.
  - \[Renan Santos\] Lincar Task: Lincar a tarefa pendente ao Pull Request em draft. Garantir o rastreamento do item.
  - \[Marcelo Rodrigues (Marcelinho)\] Atualizar Descrição Copilot: Atualizar descrição de revisores automáticos. Incluir o contexto de uso do GitHub Copilot.
  - \[Marcelo Rodrigues (Marcelinho)\] Verificar Cancelamento: Checar histórico de atividades recentes no Jira. Confirmar se a tarefa relacionada foi cancelada.
  - \[Renan Santos\] Compartilhar Link: Enviar o link da tarefa para Marcelo. Garantir que ele possa verificar o status posteriormente.
  - \[Mari\] Estudar Alertas: Estudar o Data Dog para gerar alertas de dados de front-end. Identificar alertas para views com pé duplicado ou views sem caminho correto.
  - \[Gustavo Bertolino\] Mover Discussão: Levar discussão sobre versionamento de workflow para o canal. Discutir estratégia de inserção de novo step de cartão de crédito.
  - \[Gustavo Bertolino\] Agendar Call: Marcar call separada para discussão aprofundada (DIP) de versionamento. Falar no SNC sobre os pontos levantados.
  - \[Marcelo Rodrigues (Marcelinho)\] Documentar Versionamento: Estudar documentação de versionamento do Temporal. Gerar documento detalhando alternativas e estratégias.
  - \[Gustavo Bertolino\] Publicar Vídeo: Postar vídeo gravado no canal de comunicação. Fornecer contexto para entendimento da situação.

  
  

### Detalhes

  - **Bug no componente Pix**: Marcelo Rodrigues (Marcelinho) relatou falhas na validação do componente Pix, apresentando erro 409, e iniciou uma investigação sobre a relação do problema com um Pull Request recente. Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) discutiram a alta quantidade de Pull Requests sendo gerados e a necessidade de cautela na sincronização de branches.
  - **Backlog e Refinamento**: Tatiana Nogueira e Renan Santos discutiram a necessidade de realizar o refinamento de melhorias no backlog, priorizando correções de bugs, incluindo um problema de direcionamento e um erro frequente de usuários na tela de erro que necessita de investigação.
  - **Concorrência no Ambiente de Staging**: Marcelo Rodrigues (Marcelinho) destacou problemas com a concorrência na branch de Staging, onde múltiplos usuários sobrescrevem o trabalho uns dos outros devido à falta de testes de ponta a ponta e à dependência de testes manuais. Aurelio Saraiva sugeriu que, embora modelos de deploy sejam necessários, o ambiente de preview poderia ser uma alternativa viável para isolar testes.
  - **Ambientes de Preview e Feature Flags**: Marcelo Rodrigues (Marcelinho) argumentou que o uso de feature flags com desenvolvimento baseado em tronco (trunk-based) ou ambientes de preview isolados permitiria testar funcionalidades sem conflitos, especialmente em sistemas assíncronos como Kafka e SQS.
  - **Estratégias de Teste**: Aurelio Saraiva sugeriu focar em testes unitários e de contrato em vez de testes de ponta a ponta (end-to-end), que são considerados caros e difíceis de manter, defendendo que cada aplicação deve ser testada isoladamente. Marcelo Rodrigues (Marcelinho) expressou preocupação sobre a falta de testes automáticos de ponta a ponta para garantir a integração dos serviços.
  - **Isolamento de Infraestrutura**: Aurelio Saraiva explicou que o ambiente de preview cria uma réplica da infraestrutura da branch, exceto por bancos de dados e sistemas de mensageria, resolvendo problemas de concorrência encontrados no ambiente de Staging.
  - **Contratos de Interface**: Renan Santos e Aurelio Saraiva discutiram que, com contratos bem definidos, testes integrados tornam-se menos necessários se os campos de comunicação entre front-end e back-end estiverem claros, permitindo testes isolados da aplicação.
  - **Dependência entre Aplicações**: Gustavo Bertolino e Aurelio Saraiva analisaram como a dependência entre serviços, como as aplicações de Crédito e Documentação, pode ser otimizada testando o contrato diretamente, em vez de passar por todo o fluxo de ponta a ponta.
  - **Aprovações de Deploy**: Renan Santos e Gustavo Bertolino discutiram a implementação de um processo de aprovação para deploys em Staging, permitindo uma comunicação mais efetiva entre a equipe para evitar que um desenvolvedor sobrescreva o ambiente de teste de outra pessoa.
  - **Fluxos de Teste e Validação**: Gustavo Bertolino exemplificou o sucesso ao testar o back-end de forma isolada, despachando mudanças antes de integrar com o front-end, o que facilitou o progresso do desenvolvimento. Aurelio Saraiva e Renan Santos reforçaram que testes diretos nos endpoints são mais rápidos e eficientes do que testar através da interface de usuário.
  - **Integridade de Branches**: Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva ressaltaram a importância de garantir que as branches estejam sempre atualizadas com a master antes de qualquer deploy em Staging, utilizando o novo pipeline que implementa essa verificação.
  - **Padronização de Aprovações**: Aurelio Saraiva enfatizou que exigir aprovação de deploy em todos os repositórios é uma boa prática para evitar gastos desnecessários com pipelines e garantir que os deploys sejam intencionais. A equipe concordou em adotar esse padrão de aprovação de deploy para Staging em todos os repositórios relevantes.
  - **Implementação de Ambientes de Preview**: Renan Santos verificou a viabilidade de implementar ambientes de preview para o front-end (via Cloudflare) e back-end (via Creditas), destacando que, embora o front-end possa não ser a prioridade imediata, é uma tarefa importante para o futuro.
  - **Automação com Testes de Fumaça (Smoke Tests)**: Aurelio Saraiva compartilhou um projeto em Python criado para rodar testes de fumaça (smoke tests) em todos os endpoints de aplicações em Staging, com o objetivo de capturar erros automaticamente, e planeja escalar essa solução para outros serviços.
  - **Autenticação no Temporal IO**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram a migração da autenticação do Temporal IO para Mutual TLS (MTLS) para aumentar a segurança. Ficou decidido que, por ser uma tarefa complexa que envolve renovação automática de certificados, será mantida como média prioridade, já que a autenticação por token não apresenta risco crítico no momento.
  - **Gestão de Dependências com Dependabot**: Aurelio Saraiva sugeriu que, em vez de realizar ajustes manuais, a equipe pode utilizar o GitHub Copilot via comando nos Pull Requests do Dependabot para resolver problemas de pipeline automaticamente, o que otimiza o fluxo de trabalho.
  - **Refatoração do Microservice Toolkit**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues identificaram a necessidade de mover a lógica de serialização de "platform ID" do Orchestrator para o Microservice Toolkit, criando uma solução global para evitar conflitos de desserialização em diferentes projetos.
  - **Padronização com Dev Experience**: A equipe discutiu a migração de projetos para a utilização do novo repositório Dev Experience, com foco em padronizar os deploys de aplicações como o Orchestrator e o Proposo, verificando quais ainda precisam ser ajustados.
  - **Pipeline de Front-end**: Marcelo Rodrigues (Marcelinho) reportou um travamento no pipeline de front-end durante a etapa de atualização de mapa de portas (update port map) em Staging, indicando a necessidade de monitoramento.
  - **Segurança de Acesso a Dados**: Renan Santos identificou uma vulnerabilidade onde usuários logados poderiam acessar dados de outras pessoas alterando a URL da API, e reforçou a necessidade de implementar validações adicionais de usuário após a primeira requisição.
  - **Uso de Revisores Automáticos**: Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) propuseram configurar o GitHub Copilot nos repositórios para atuar como um revisor automático, focando na aplicação de boas práticas de orientação a objetos, transformando essa iniciativa em uma tarefa de investigação (spike).
  - **Revisão e Prioridade de Widgets**: Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram a criação de widgets e as preocupações com o processo de validação durante a revisão técnica. Marcelo Rodrigues (Marcelinho) observou que, se o widget passar pela revisão sem uma validação adequada, isso pode causar problemas, embora o impacto pareça ser limitado principalmente a questões de layout. Renan Santos ponderou que, no pior cenário, o widget simplesmente não funcionaria conforme o esperado, mas concordou em manter a prioridade como "média", uma vez que o item não foi considerado crítico para a operação.
  - **Gerenciamento de Tarefas e Spike**: Renan Santos e Marcelo Rodrigues (Marcelinho) revisaram o status de uma tarefa antiga relacionada à autenticação ATP. Marcelo Rodrigues (Marcelinho) expressou dúvida sobre se havia cancelado a tarefa correta, dado que o assunto se relaciona com um estudo de caso (spike) que está sendo desenvolvido. Renan Santos sugeriu que Marcelo Rodrigues (Marcelinho) consulte o histórico de suas atividades no Jira para confirmar o status da tarefa, e Marcelo Rodrigues (Marcelinho) se comprometeu a realizar essa verificação.
  - **Revisão de Propriedades na LIB e Consumer Car**: Renan Santos revisou diversas pendências, incluindo falhas na biblioteca quando novas propriedades são criadas e problemas detectados no cabeçalho. Em relação ao "consumer car" com aplicação incorreta, Marcelo Rodrigues (Marcelinho) explicou que, embora o problema não tenha impacto imediato devido a uma coincidência nas permissões, o orquestrador está utilizando o usuário de "auto equity loan". Renan Santos decidiu manter a prioridade como "baixa" para esta correção, observando que ela não bloqueia transições de rota automatizadas recentemente.
  - **Estratégias para Testes de Ponta a Ponta**: A equipe discutiu as dificuldades técnicas de implementar testes automatizados de ponta a ponta devido ao alto custo e à complexidade da autenticação em áreas logadas. Renan Santos sugeriu a criação de um script que permita a execução manual dos testes no ambiente local como uma alternativa viável. Adicionalmente, Renan Santos propôs que a equipe estude a implementação de alertas no Data Dog para monitorar caminhos de visualização duplicados ou incorretos, o que poderia eliminar a necessidade de testes automatizados complexos. Renan Santos registrará essa opção na tarefa correspondente para futura revisão.
  - **Desafio de Versionamento no Workflow de Cartão de Crédito**: Gustavo Bertolino apresentou um desafio técnico sobre a inserção de uma nova etapa de cartão de crédito no fluxo de trabalho. O problema identificado é que o orquestrador utiliza uma fotografia (snapshot) do workflow no momento da criação da lead, e a introdução de um novo passo causaria erros em leads que já estão em andamento. Marcelo Rodrigues (Marcelinho) confirmou que leads que já ultrapassaram o ponto onde o novo passo seria inserido fatalmente sofreriam falhas.
  - **Limitações Técnicas do Temporal e Versionamento**: Marcelo Rodrigues (Marcelinho) explicou que o erro ocorre devido à natureza imutável do Temporal, que realiza o "replay" de estados anteriores para processar fluxos. Para contornar essa limitação tecnológica sem causar falhas nas execuções existentes, a equipe discutiu a necessidade de implementar o versionamento de workflows. A estratégia proposta envolve verificar a versão do workflow no orquestrador: se a versão for superior à anterior, a nova etapa é executada; caso contrário, ela é ignorada para manter a estabilidade das leads antigas.
  - **Planejamento de Pesquisa e Revisão de Front-End**: A equipe concordou em estudar a documentação e explorar alternativas para implementar o versionamento de workflows no Temporal, sendo sugerido o uso de inteligência artificial para auxiliar nessa pesquisa. Renan Santos confirmou que já existe uma tarefa específica para este fim no projeto. Por fim, Gustavo Bertolino se comprometeu a compartilhar um vídeo no canal da equipe para detalhar problemas observados no front-end relacionados ao customer, encerrando a reunião.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RcF3KQVrfLwp5Aqsiz0YDxIVOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis