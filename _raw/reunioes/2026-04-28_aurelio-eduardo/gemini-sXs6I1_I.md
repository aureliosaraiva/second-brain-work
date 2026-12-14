# ð Observações  

 abr. 28, 2026

## Aurelio / Eduardo

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=Zml2OGIxNWxjcDNiNDNmNG8xYjYya2w2MzJfMjAyNjA0MjhUMTQwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Revisão da padronização de histórias com IA e Cloud, debates sobre a centralização de documentação em repositórios, e considerações sobre a utilização de agentes de IA em ambientes Git worktree.  
  
**Padronização de Histórias de Usuário**  
A equipe do City C está desenvolvendo um método padronizado para definir histórias de usuário usando IA e Cloud para alimentar o Jira. Esta padronização é vista como valiosa, principalmente pela documentação e histórico gerado no processo.  
  
**Documentação e Fluxos de IA**  
Aurelio Saraiva expressou a preferência por documentação de projeto em repositórios de nicho, divergindo do uso de Jira ou Confluence, que são considerados temporários. Foi levantada a preocupação sobre como centralizar a documentação de APIs e como armazenar os prompts de IA e as definições que levam a commits específicos no código.  
  
**Otimização de Workflows e Pessoal**  
Foi discutido que a execução de múltiplos agentes de IA em paralelo é feita por meio de múltiplas worktrees, com o Cloud 4.7 consumindo 7 vezes mais recursos que o esperado. Houve uma preocupação sobre a ansiedade gerada pelo acúmulo de tarefas antes das férias, e a avaliação do candidato Cláudio foi mista, sendo ele considerado organizado, mas com ressalvas técnicas.

  
  

### Próximas etapas

  - \[Eduardo Maçan\] Chamar Pessoal: Contatar equipe de seguros para discutir andamento do trabalho de inurance.
  - \[Eduardo Maçan\] Testar Backoffice: Tentar subir Backoffice localmente, rodar e executar experimentos.
  - \[Eduardo Maçan\] Obter Credenciais: Verificar processo para obter chaves de autenticação de stage do Backoffice.
  - \[Ronaldo\] Convidar Teste: Enviar convite de acompanhamento para teste end-to-end do Decisioning Engine.
  - \[Eduardo Maçan\] Verificar Teste: Perguntar ao Ronaldo sobre o horário e as expectativas do teste de end-to-end.
  - \[Eduardo Maçan\] Conversar Toca: Falar com Toca sobre a possibilidade de assumir posição de manager, detalhando expectativas e situação atual.

  
  

### Detalhes

  - **Padronização de Histórias de Desenvolvimento e Documentação**: Eduardo Maçan mencionou que a equipe do City C está desenvolvendo um método padronizado para definir histórias de usuário usando IA em conjunto com o Cloud, permitindo a criação de histórias diretamente no Jira, o que servirá como insumo para o desenvolvimento. Eles concordaram que a padronização é valiosa, principalmente pela documentação e pelo histórico gerado, que é frequentemente ausente em processos menos estruturados.
  - **Integração de Ferramentas de Documentação**: Eduardo Maçan reforçou a importância do fluxo de integração entre Jira, Confluence e Cloud para fins de documentação e incentivou a participação da equipe nesse processo. Aurelio Saraiva expressou uma preferência por ter a documentação de projeto nos repositórios de nicho, em vez do Jira, argumentando que a documentação em ferramentas como Jira e Confluence é temporária e frequentemente se perde devido a mudanças de equipe e estrutura.
  - **Discussão sobre a Centralização de Documentação e Prompts de IA**: Eduardo Maçan e Aurelio Saraiva discutiram a necessidade de centralizar a documentação, especialmente para APIs, onde o código bem documentado e a geração automática de documentação a partir dele seriam o ideal. Eduardo Maçan levantou a questão de onde armazenar os prompts e as definições criadas durante o planejamento das implementações de IA, pois não há um histórico claro de quais prompts ou planos levaram a \*commits\* específicos no código.
  - **Gerenciamento Pessoal de Prompts e Fluxos de Trabalho (Workflow)**: Aurelio Saraiva relatou que eles salvam todos os seus prompts localmente, incluindo um prompt específico que realiza uma retrospectiva do prompt, analisando o resultado e sugerindo melhorias. Eles utilizam esta retrospectiva para gerar um arquivo Markdown, que a IA (mencionada como "Claudinha") lê semanalmente para identificar as principais melhorias a serem aplicadas ao fluxo de trabalho.
  - **Utilização de Worktree e Agentes de IA para Tarefas Simultâneas**: Eduardo Maçan perguntou sobre a utilização do \`git worktree\` para trabalhar com tarefas simultâneas, notando que o Cloud decide autonomamente quando invocar um sub-agente com base nas \*skills\* definidas. Aurelio Saraiva explicou que, no seu fluxo de trabalho, a execução de vários agentes em paralelo é feita por meio de múltiplas \*worktrees\*, que são cópias do projeto, cada uma rodando o Cloud em um terminal separado, embora eles tenham scripts automatizados que ajudam a configurar esses ambientes.
  - **Consumo de Recursos pelo Cloud 4.7**: Eduardo Maçan comentou que o Cloud 4.7 consome significativamente mais recursos (7 vezes mais) do que o esperado. Aurelio Saraiva usa o Cloud Opus principalmente para planejamento, o que gera a estrutura de \*markdown\* antes que a implementação real seja executada por outro agente. Eduardo Maçan adotou uma abordagem semelhante, passando a usar o Cloud para planejamento e trocando o agente para a implementação após consumir quase 30% de sua cota semanal.
  - **Acompanhamento do Teste de End-to-End e Assuntos do Setor de Seguros (Insurance)**: Eduardo Maçan mencionou que o teste de \*end-to-end\* (ponta a ponta) seria realizado após a finalização da nova política com a equipe de \*Fin Risk\* no \*Joeng Engine\* e pediu para ser convidado a acompanhar. Em seguida, eles expressaram preocupação com o andamento dos assuntos relacionados a Seguros (\*Insurance\*) e o desejo de ter uma conversa com a equipe de lá.
  - **Delegação de Tarefas para Operações e Criação de Módulos (Portal de Operações)**: Aurelio Saraiva sugeriu a possibilidade de, em algum momento, delegar o desenvolvimento de interfaces no Portal de Operações para a própria equipe de Operações, talvez criando um módulo tipo "laboratório" no \*backoffice\* para que o pessoal de BP (Business Process) possa fazer testes. Eles pensaram que essa equipe já entende dos fluxos de API, já que acessam o Postman para interagir com as APIs e, assim, poderiam especificar as interfaces que lhes dariam autonomia para distribuir as informações.
  - **Possível Aplicação no Portal de Operações para Recuperação de Dados do Glacier**: Eduardo Maçan propôs a inclusão de uma aplicação no Portal de Operações para facilitar a recuperação de gravações de chamadas armazenadas no Glacier para a Ouvidoria e auditoria, o que atualmente requer uma interface direta com a AWS. Aurelio Saraiva concordou que isso seria cabível dentro da estrutura do Portal de Operações, pois a autenticação e auditoria já estão funcionando ali, e poderia haver uma estrutura que permite a criação desses módulos separados.
  - **Acesso e Experimentos com o Código do Backoffice**: Eduardo Maçan mencionou que baixou o código do Portal de Operações, \*Backoffice\* e \*Backoffice Platform\* para realizar experimentos e tentar rodá-los localmente. Aurelio Saraiva explicou que o \*Backoffice\* funciona como um proxy (núcleo sem interface), enquanto o \*Backoffice Platform\* contém as interfaces e a estrutura de regras. Para rodar o \*Backoffice\* localmente e acessar as APIs (como a de \*person\*), Eduardo Maçan precisará de uma chave de autenticação de \*stage\* (o mesmo token usado pelo time de FD).
  - **Ansiedade e Gerenciamento de Ruídos**: Eduardo Maçan compartilhou que a proximidade de suas férias está gerando ansiedade e preocupações sobre o avanço dos projetos e o aumento de tarefas, como otimizar \*headcounts\* e fazer reconstrução de equipes. Aurelio Saraiva concordou, citando que a pior parte é gerenciar a ansiedade causada pelos "ruídos" e informações desencontradas vindas de diferentes fontes, como de equipes ou indivíduos com jargões confusos.
  - **Avaliação do Candidato Cláudio**: Aurelio Saraiva compartilhou sua avaliação do candidato Cláudio, indicando que gostaram do trabalho dele, embora considerassem que ele não é muito técnico em termos de arquitetura, mas pode conversar sobre o tema. Eduardo Maçan manifestou um "pé atrás" com o candidato, apesar de reconhecer que Cláudio é organizado e manteria a calma em situações de estresse, mas prefere entrevistar outro candidato que pareceu mais interessante, indicado por Rafael Borges.
  - **Discussão sobre a Posição de Manager e o Candidato Toca**: Eduardo Maçan mencionou que o candidato Toca foi sugerido como \*manager\* para desenvolvimento, o que seria uma solução mais rápida por ele já estar na Creditas. No entanto, Eduardo Maçan tem ressalvas, pois Toca lideraria líderes de equipe, algo que ainda não fez, mas o considera uma possibilidade para resolver rapidamente a falta de um \*manager\* na estrutura.
  - **\*\*Estrutura Temporária de \*Cateló\* e Previsões Estruturais\*\***: Eles discutiram se a estrutura atual de \*Cateló\* é temporária, com Aurelio Saraiva expressando o pressentimento de que ela pode ser mantida até 2027 se funcionar bem, devido às vantagens de gestão de custo e demandas. Eduardo Maçan argumentou que essa premissa pode ser falsa porque novas necessidades de negócio estão surgindo, citando o exemplo de uma PoC com a Latam Seguros.
  - **Discussão sobre as Novas Demandas de Negócio em Seguros (Latam)**: Eduardo Maçan detalhou uma nova necessidade de negócio com a Latam Seguros, onde o pagamento de parcelas do seguro Creditas gera milhas na Latam, mas o processo é manual e baseado na verificação de listas de inadimplentes, o que aumenta o potencial de fraude e está em desacordo com o princípio de fazer as coisas de forma automatizada (\*AI first\*). A expectativa de Eduardo Maçan é que, uma vez que a empresa volte a evoluir produtos, a estrutura colapse para um modelo de evolução e manutenção de arquitetura, com times menores dentro das BUs, com conversas sobre isso começando por volta do meio do ano.
  - **Datas do Offsite**: Eles confirmaram que o offsite já está marcado no calendário, com \*invite\* para o período de 30 de agosto a 1º de setembro.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qXRjCQ7i8n07TwGr55VYDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis