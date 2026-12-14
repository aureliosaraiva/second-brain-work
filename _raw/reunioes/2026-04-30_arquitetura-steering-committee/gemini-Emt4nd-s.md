# ð Observações  

 abr. 30, 2026

## Arquitetura: Steering Committee

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Arquitetura: Steering Committee](https://calendar.google.com/calendar/event?eid=cGY3cW9xb2JsdTFlYmQ0dDgyMHY5bWhmb25fMjAyNjA0MzBUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1IR2LC6aORzWQWWO0aVbpglLP1LLer_pfZYpT6_WAUw0/edit?usp=meet_tnfm_calendar) [Notes - Arquitetura: Steering Committee](https://docs.google.com/document/d/1kgzzLHDd0Xqew9mZtTX717NgFXRnRBOkLQfxZay_K8c/edit)

  
  

### Resumo

A reunião abordou estratégias de rollout para fluxo Auto Equity, evolução em arquitetura e novas políticas de autorização.  
  
**Fluxo Auto Equity definido**  
A equipe decidiu manter o fluxo de Auto Equity ativo durante o feriado, monitorando o processo com aviso presencial. A estratégia de rollout será revisada para garantir controle adequado.  
  
**Evolução em Arquitetura**  
Foram consolidados avanços significativos em Architecture Decision Records e o uso de agentes especializados para normalização. A equipe implementará o Open Policy Agent para autorização.  
  
**Modelo de Permissões unificado**  
A proposta é aplicar permissões delegadas específicas por tipo de usuário e agente. O plano inclui migração gradual utilizando logs históricos e convenções de prefixo de API.

  
  

### Próximas etapas

  - \[Eduardo Maçan\] Verificar Atualizações: Enviar ping no canal para checar se há novidades sobre métricas e ADRs para debater.
  - \[Eduardo Maçan\] Revisar Estratégia: Rever a estratégia de rollout do fluxo auto equity junto com Ronaldo e equipe.
  - \[Renato Zannon\] Abrir Discussão: Preparar e abrir discussão no canal ADRs sobre o tema de autorização de aplicações internas.
  - \[Eduardo Maçan\] Analisar Contrato: Identificar linhas na planilha de renovação de contrato Click para projetar custos e crescimento.
  - \[Eduardo Costa\] Verificar Templates: Obter lista de templates cadastrados por ID de conta Click. Tentar descobrir origem dos contratos.
  - \[Eduardo Maçan\] Solicitar Acesso: Pedir acesso a todas as contas Click.
  - \[Eduardo Maçan\] Contatar Equipe: Falar com pessoal de context.
  - \[Eduardo Maçan\] Finalizar Análise: Fazer projeção anual do consumo para discutir renovação de contrato. Preparar a melhor recomendação possível antes das férias.
  - \[Eduardo Maçan\] Pedir Suporte: Solicitar ajuda da Lu para continuar trabalho.

  
  

### Detalhes

  - **Checagem de Novidades e Prioridade de Entregas**: Eduardo Maçan iniciou a reunião mencionando a necessidade de verificar se havia novidades sobre métricas e ADRs (Architecture Decision Records) para debater, priorizando as entregas urgentes, caso não houvesse atualizações. Foi observado que o fluxo de "auto equity" recentemente colocado em produção resultou na negação de todos os primeiros clientes devido à política.
  - **Discussão sobre o Fluxo Auto Equity no Feriado**: Houve um debate sobre manter o fluxo de "auto equity" ligado durante o feriado. Eduardo Maçan expressou desconforto em deixá-lo sem atenção, propondo desligar durante o feriado e ligar na segunda-feira, possivelmente automatizando no Flagsmith para ligar de manhã e desligar à noite para monitoramento. Aurelio Saraiva defendeu ser mais agressivo, deixando-o ligado e colocando alguém de aviso, mencionando que o baixo percentual de dropagem e a projeção de originação de crédito impulsionada pela Fábio justificavam a agressividade.
  - **Estratégia de Rollout e Risco**: A equipe decidiu que a estratégia de rollout seria revisada com Ronaldo e outros membros. A preocupação era que um erro grave pudesse descartar mais tráfego do que o devido, embora a questão do tráfego já tivesse sido contornada, e a necessidade de garantir que apenas 1% fosse direcionado ao novo fluxo. O risco de perdas na originação foi discutido, mas Aurelio Saraiva incentivou a manter o processo rodando.
  - **Atualizações sobre Metrificação e ADRs**: Após a chegada de mais participantes, Eduardo Maçan retomou a pauta sobre metrificação e ADRs, notando a falta de avanços na última reunião. Eduardo Costa e Aurelio Saraiva confirmaram uma evolução significativa, mencionando o padrão de arquitetura de adapter e diversas ADRs criadas por Aurelio Saraiva, incluindo o uso de Git.
  - **ADRs de Arquitetura e Uso de Agentes de Análise**: Aurelio Saraiva detalhou as ADRs que subiram, como a de arquitetura para aplicações Kotlin, o uso do Toolkit como padrão e a atualização do API Guide para o português. Aurelio Saraiva também informou sobre a criação de agentes especializados em analisar arquitetura de projetos e APIs, que podem gerar planos de execução para normalizar aplicações à arquitetura desejada, um processo que ainda está em fase de testes.
  - **Revisão de Aplicações com Agentes**: Renato Zannon mencionou estar experimentando um "skill" para revisão de aplicação para produção (production relevance) usando um agente, apontando para o repositórios, Confluence e Jira para checar critérios. Aurelio Saraiva demonstrou interesse em evoluir essa ferramenta em conjunto, visto que já havia atualizado as ADRs de novas aplicações Kotlin para incluir um checklist de avaliação com referências a outras ADRs (Tier 1/2, arquitetura, Style Guide, uso do Toolkit).
  - **Discussão sobre Autorização de APIs e Renovação de Contrato**: O grupo planejava dar continuidade ao tema de autorização, que fazia parte dos tópicos da última reunião. Eduardo Maçan solicitou ajuda para entender as linhas de uma planilha referente à renovação de contrato com a Click, a fim de fazer projeções de crescimento e custos. Eles suspeitavam que um aumento de custos estava ligado ao consignado.
  - **Custos e Estrutura de Contratos da Clicksign**: Renato Zannon expressou frustração com a cobrança de R$ 200/mês da Clicksign apenas para incluir o serviço como iframe (iFrame) em produção, algo que não era bloqueado em ambientes de teste. Eduardo Maçan comentou que a Creditas já pagava isso em uma conta, mas não na outra, e sugeriu a unificação dos múltiplos contratos para simplificar. A possibilidade de uso não autorizado de APIs, se a equipe de desenvolvimento não precisasse esperar pela burocracia do contrato, foi mencionada como uma facilidade aparente para o desenvolvimento.
  - **Autorização para Aplicações Internas (ADR)**: Renato Zannon introduziu a discussão sobre a criação de uma ADR para o tema de autorização, focando em como lidar com a autorização de aplicações internas, que atualmente não possuem um permissionamento granular. A proposta é aplicar a mesma estrutura de permissões usada para usuários externos (clientes e consultores), mas com cada permissão aplicável apenas a um tipo específico de usuário, evitando confusão de atores.
  - **Modelagem de Permissão e Endpoints Dedicados**: A discussão sobre a modelagem de permissão levou à sugestão de ter permissões distintas para diferentes tipos de usuários e que um mesmo endpoint poderia ter múltiplas permissões, mas não uma relação "OU" entre elas, incentivando a especialização dos endpoints para evitar exposição de dados sensíveis ou reuso inadequado. A complicação surge em cenários de chamadas encadeadas, como no padrão BFF, onde o permissionamento pode envolver a permissão do usuário, da aplicação intermediária, ou de ambos.
  - **Modelo de Permissões Delegadas**: Para simplificar, a proposta é que as permissões sejam específicas por tipo de usuário, introduzindo o conceito de "permissão de delegar", onde uma aplicação (como um BFF) pode assumir uma permissão de forma delegada do usuário que a chamou. Isso permitiria replicar a lógica de permissões existente em "Person" e simplificaria a complexidade de ter que checar a cadeia de permissões completa, focando apenas no iniciador (usuário) e no destinatário final.
  - **Estratégia de Migração para o Novo Modelo de Permissões**: Eduardo Costa perguntou sobre o plano de implementação e migração para o novo modelo. Renato Zannon afirmou que a implementação técnica não é tão grande, pois as peças principais já existem, mas a migração é o desafio. Duas ideias foram propostas: 1) Criar uma permissão "legacy" para todas as aplicações existentes e fazer a migração gradualmente. 2) Usar agentes de inteligência artificial (LLM) para analisar logs históricos e tentar criar clusters de permissões de forma retroativa, o que seria o ideal, mas ainda é exploratório.
  - **Implementação e Contenção de Acesso (Service-to-Service)**: Aurelio Saraiva sugeriu uma abordagem intermediária, focada em garantir quais aplicações podem se comunicar, criando uma barreira de acesso de alto nível antes de granularizar por endpoints e usuários. Essa abordagem criaria uma permissão "legacy" de serviço (e não de endpoint) que seria atribuída a todos os serviços que acessam, por exemplo, "Person", para que o IAM (Identity and Access Management) tenha visibilidade sobre o consumo de dados.
  - **Convenções e Automação para Migração**: O grupo concordou que uma convenção de prefixo de API (por exemplo, \`B2B\_\`, \`client\_\`) ajudaria na migração e nas regras de permissão. A ideia é usar logs para que agentes auxiliem a criar endpoints separados para o desenvolvedor revisar, simplificando a refatoração.
  - **Viabilidade Técnica e Estrutura de Implementação**: Eduardo Maçan questionou a viabilidade do modelo com a estrutura existente. Renato Zannon confirmou que as peças já existem: o Kong, que atua como API Gateway e autoriza requisições, e um plugin customizado. O plano é substituir a engine de autorização customizada por uma solução como o Open Policy Agent (OPA) e manter o processamento em memória para evitar latência extra, garantindo que não haja requisições críticas novas.
  - **Implicações do Modelo em MCPs e Agentes**: A discussão se expandiu para como o novo modelo de autorização lidaria com o Machine Comprehension Program (MCP) e agentes de IA. A conclusão é que o agente, no papel de um sistema (não um usuário), deve ser tratado de forma análoga ao BFF: ele está agindo em nome do usuário e, portanto, pode fazer no máximo o que aquele usuário pode fazer. Eduardo Maçan concordou que o ideal seria uma estrutura única de permissão para agentes e pessoas.
  - **Organização das Tools e Endpoints para Agentes**: Aurelio Saraiva questionou a organização dos endpoints para agentes, dado que as tools do MCP ficariam na própria aplicação. Renato Zannon concluiu que, se há a decisão de ter endpoints segregados por tipo de usuário para restringir dados (exemplo: não expor score Serasa para o agente que interage com o cliente), é necessário ter "tools" (funcionalidades do agente) específicas para cada tipo de usuário.
  - **Estratégias de Exposição de Dados e Agentes de Decisão**: Aurelio Saraiva sugeriu a implementação de estratégias de \*tools\* para expor dados pessoais, mas não informações sensíveis como o \*score\* do SERASA, para a maioria dos agentes. Eles propuseram que um agente específico poderia ter uma \*tool\* mais permissível para retornar o \*score\* do SERASA, limitando esse acesso a um grupo específico que tomaria decisões. Essa abordagem modelaria o que é comum a todos os agentes e o que é um motor de decisão que requer agentes mais especializados, onde o agente acessa dados em seu próprio nome, e não em nome do cliente.
  - **Restrições de Acesso para Agentes de Front-End**: Renato Zannon apontou a diferença entre um agente de \*front\* e um consultor, notando que o agente não receberá uma punição administrativa por restringir informações ao cliente. Eles sugeriram restringir o nível de acesso dos agentes de \*front\* ao que o próprio usuário poderia fazer, e se for necessário um acesso mais especializado, utilizar uma camada de agentes mais especializados para essa função. Um exemplo dado foi o caso de ofertas, onde um agente especializado acessa todos os detalhes, incluindo \*score\* Serasa, para decidir as melhores ofertas e repassar a decisão para um agente de \*front\* que lida com a apresentação ao cliente.
  - **Identificação e Uso das Contas Creditas LRT**: Eduardo Maçan levantou uma dúvida sobre o que significava "Creditas LRT" nas contas, notando que havia várias contas e pouca clareza sobre quem usava cada ID. Eduardo Costa supôs que Creditas LRT poderia ser uma conta sendo compartilhada por vários contextos (como Auto-Ex e Auto-Fin) devido ao seu alto volume de uso, sugerindo que ela seria a maior conta depois do consignado antigo (ATK). Renato Zannon confirmou que o ID que estava sendo verificado estava em uso pelo BSP Compress.
  - **Verificação da Volumetria e Crescimento de Contratos**: O alto volume de uso da conta Creditas LRT foi justificado por Aurelio Saraiva, pois o consignado, o auto e o cartão de crédito (embora com volumetria baixa para auto) estariam passando por ali. Eduardo Maçan mencionou a necessidade de fazer uma projeção de uso para o ano para discutir a renovação do contrato. Aurelio Saraiva sugeriu verificar a lista de \*templates\* de cada conta para tentar identificar a origem e o propósito de cada uma.
  - **Estratégia para a Renovação do Contrato**: Eduardo Maçan expressou a necessidade de analisar o crescimento de volume de assinaturas na conta Creditas LRT, pois o grande volume concentrava-se ali e no \*network\*. Eles notaram que, com base em dois meses de amostra (março e abril), o consumo parecia estar estabilizado, mas expressaram a necessidade de entender melhor o crescimento. Como estava perto de suas férias, Eduardo Maçan indicou que tentaria obter a melhor recomendação possível antes de sair e pediria ajuda a Lu para dar continuidade ao trabalho.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0AKvwO-LvVU1STdvmc-nDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis