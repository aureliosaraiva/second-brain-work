# **ð Observações**  

 out. 6, 2026

## **Fórum - Arquitetura KTLO-Agents**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Karla Andreza Pacheco](mailto:karla.pacheco@creditas.com) [Gabriel Da Costa Alves Junior](mailto:gabriel.junior@creditas.com) [Samuel Cezar Da Silva Chagas](mailto:samuel.chagas@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br)

Anexos [Fórum - Arquitetura KTLO-Agents](https://calendar.google.com/calendar/event?eid=MTI2cGowOXM2ZjNyamU2cGVhZ2UydmE3M2QgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?usp=drive_web&tab=t.y2ggeaps4njb) [Gravação](https://drive.google.com/file/d/1U16FvyYljqIVjrTgvU67ryA0Xyje2Brq/view?usp=drive_web) 

  
  

### **Resumo**

Reforma arquitetural do projeto Catalog via monorepositório e automação com inteligência artificial  
  
**Arquitetura e Monorepositório**  
Reestruturação do projeto Catalog para monorepositório com pacotes isolados por domínio de problema. Automatização da triagem utilizando inteligência artificial.  
  
**Auditoria e Base de Conhecimento**  
Ajuste na auditoria para rastrear acurácia com painel no Datadog. Atualização da base de conhecimento gerida pelos próprios desenvolvedores.  
  
**Histórico Git e Repositório**  
Decisão de criar um novo repositório mantendo a árvore de commits e o histórico via Git. Tratamento de rejeições de planos de ação humanos para aprendizado.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de arquitetura monorepo com pacotes** A equipe adotará uma estrutura de monorepo inspirada na Backoffice Platform, dividindo a aplicação em pacotes modulares de responsabilidade por domínio.
  - **Definição de pacotes baseados em domínios** Os pacotes dos agentes serão estruturados por domínios de problemas específicos e não por nomes de times ou áreas da empresa.
  - **Mecanismo de triagem baseado nos pacotes** O agente de triagem lerá automaticamente os pacotes e suas bases de conhecimento para classificar os tickets, evitando dependência do time de catálogo.
  - **Gatilho inicial manual com evolução para webhooks** O acionamento inicial dos agentes ocorrerá manualmente via bot do Slack, com planejamento para evoluir para webhooks automáticos.
  - **Tratamento de rejeição humana de planos** Caso um plano de ação sugerido pelo agente seja rejeitado por um humano, o ticket será resolvido manualmente e o aprendizado servirá para atualizar a base de conhecimento.
  - **Criação de novo repositório clonado** Será criado um novo repositório por meio de um clone completo do original para isolar o desenvolvimento da refatoração sem interromper a operação atual.

  
  

### **Próximas etapas**

  - \[O grupo\] Reorganizar Arquitetura: Implementar a nova estrutura de monorepo com pacotes isolados para cada agente. Focar na separação de responsabilidades entre times para escalar a plataforma.
  - \[Aurelio Saraiva\] Implementar Webhook: Desenvolver o mecanismo de automação para a abertura de chamados no Jira. Substituir o acionamento manual por um processo automatizado entre as ferramentas.
  - \[O grupo\] Refinar Base Conhecimento: Configurar a estrutura documental para que o sistema de triagem classifique chamados automaticamente. Manter o conteúdo atualizado para reduzir falsos positivos e garantir a precisão do roteamento.
  - \[O grupo\] Atualizar starter pack: Incluir premissas de atualização de agentes e bases de conhecimento no starter pack da equipe.
  - \[O grupo\] Criar documentação: Elaborar documentação detalhando o processo para importar novos agentes para a plataforma.
  - \[O grupo\] Configurar repositório: Criar um novo repositório com o código original para viabilizar a refatoração do projeto. Copiar a árvore de commits completa para garantir a preservação do histórico.
  - \[O grupo\] Criar Jira: Realizar a criação e configuração do Jira para suportar as operações da nova plataforma.

  
  

### **Detalhes**

  - **Problemas e Oportunidades na Arquitetura do Projeto Catalog**: Aurelio Saraiva iniciou a reunião avaliando o projeto Catalog, apontando que, embora funcione bem tecnicamente para as necessidades de collection, ele serve como um projeto maduro para ser replicado para outras áreas da empresa ([00:00:14](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.ypbmspypolan)). Para escalar essa estratégia, Aurelio Saraiva indicou que será necessário reorganizar a arquitetura interna do código para padronizar estruturas comuns, evitando a reinvenção de processos em cada nova implementação ([00:01:22](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.3s1rclnbmvlb)).
  - **Janela de Oportunidade e Impactos na Operação**: Aurelio Saraiva destacou que o momento atual é ideal para reformular a aplicação, mesmo que isso cause instabilidade ou fique dois dias fora do ar, visto que a operação de collection ainda está no início do uso em produção ([00:02:52](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.lrwqyjmdi9y8)). Caso a modernização seja adiada, o crescimento da operação tornará qualquer instabilidade em um incidente crítico ([00:03:53](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.lp56zlh1gmjy)). Mateus Teixeira Castro concordou, afirmando que o impacto para collection não será tão grande, pois o time já está finalizando a portabilidade de seus agentes e possui soluções em cloud code ([00:05:11](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.9481mfe7qqee)).
  - **Adaptação para Estrutura de Monorepositório Baseada em Pacotes**: Aurelio Saraiva sugeriu adotar uma estrutura semelhante à utilizada no projeto Backoffice Platform, que opera como um monorepositório contendo pacotes sob a responsabilidade de cada time (como trust e contract) ([00:06:08](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.5rott0di67it)). Essa abordagem garante uma estrutura uniforme de deploy, testes, monitoramento e logs, permitindo que cada time gerencie seu próprio pacote e realize code reviews de forma isolada, evitando sobrecarga na equipe do Catalog ([00:07:20](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.wgpvhv5p8ixc)).
  - **Proposta de Estrutura de Backend e Agentes Isolados**: Aurelio Saraiva apresentou uma proposta estrutural contendo uma ferramenta de geração automática de pacotes (generic agent) para simplificar a criação de novas estruturas pelos times. A responsabilidade do time de Catalog incluirá a definição de contratos, esquemas, auditoria e motor de ingestão, enquanto cada time de engenharia manterá seus agentes e serviços de forma isolada em um pacote próprio, impedindo que falhas afetem outras áreas ([00:09:25](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.ojl0bma28dpy)).
  - **Definição de Pacotes por Domínio de Tarefa em Vez de Nomes de Times**: Aurelio Saraiva e Mateus Teixeira Castro debateram a granularidade dos pacotes, com Aurelio Saraiva desaconselhando a criação de pacotes com nomes de times como collection, defendendo pacotes focados em domínios de problemas específicos, a exemplo de emissão de segunda via de boleto ou cancelamento de contratos. Aurelio Saraiva explicou que fragmentar em tarefas específicas evita o medo de remoção futura de código obsoleto e facilita a criação rápida de novos agentes ([00:11:41](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.7zwknbv9zyz9)).
  - **Mecanismo de Triagem e Classificação de Chamados**: Aurelio Saraiva abordou a necessidade de um pacote de triagem para capturar eventos de tickets do Jira e direcioná-los ao agente correto ([00:14:01](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.j69d63em0mmv)). Para essa classificação em alta velocidade e baixo custo, Aurelio Saraiva sugeriu o uso de um modelo leve de inteligência artificial chamado Jeeves, descartando modelos de linguagem sofisticados desnecessários para a tomada de decisão inicial ([00:15:17](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.fqcxepf1y52h)).
  - **Auditoria e Observabilidade Atual na Plataforma**: Aurelio Saraiva enfatizou a importância de ajustar a auditoria e as métricas para rastrear a acurácia dos agentes, resoluções sem interação humana e transbordo ([00:17:37](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.tvy5z234bsl0)). Mateus Teixeira Castro confirmou que a plataforma já salva no banco de dados o estado de todas as operações executadas pelos agentes e que já há testes em andamento com um painel no Datadog para rastreamento e auditoria ([00:19:56](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.d9xtfd7y3bir)).
  - **Esclarecimento sobre Orquestradores Globais e por Time**: Mateus Teixeira Castro levantou dúvidas sobre a necessidade de subagentes orquestradores por time conectados a um orquestrador global ([00:21:04](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.fx6e22ofiu05)). Aurelio Saraiva esclareceu que a triagem inicial atua apenas como um classificador baseado nas funções dos agentes e não na divisão de times, devendo o sistema conhecer todos os pacotes existentes sem amarras estruturais corporativas ([00:22:17](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.bme8yqiq3t1e)).
  - **Autonomia da Triagem e Atualização da Base de Conhecimento**: Mateus Teixeira Castro e Gabriel Da Costa Alves Junior expressaram preocupação sobre a dependência do time de Catalog na manutenção contínua das regras de triagem a cada novo agente criado ([00:23:19](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.809w9xed9x1m)). Como alternativa, Gabriel Da Costa Alves Junior sugeriu que a triagem leia automaticamente os pacotes e utilize uma base de conhecimento atualizada pelos próprios desenvolvedores que criam os novos agentes, proposta aprovada por Aurelio Saraiva ([00:24:31](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.bo0us9g7gecg)).
  - **Gatilhos de Acionamento e Evolução para Automação**: Samuel Cezar Da Silva Chagas questionou sobre o gatilho inicial para a execução da aplicação ([00:29:09](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.6u70clvuggxx)). Aurelio Saraiva respondeu que o acionamento atual é feito manualmente por meio de um bot no Slack onde se insere o código do ticket, mas planeja evoluir para webhooks automáticos e eliminação da validação humana caso o agente atinja 100% de confiabilidade ao longo de um ou dois meses ([00:30:03](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.iwx3d3kvzs2m)).
  - **Validação Humana e Fluxos de Aprovação de Planos de Ação**: Gabriel Da Costa Alves Junior apontou que o processo envolve momentos de interação humana, como o acionamento do runner e a aprovação do plano de ação determinado pelo agente. Aurelio Saraiva concordou que a validação humana por amostragem e métricas é indispensável na fase inicial para garantir a segurança antes de permitir que a automação execute tarefas de forma independente ([00:31:02](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.4u0jdfk4qwdw)).
  - **Comparação de Planos entre Modelos Diferentes**: Aurelio Saraiva discutiu com Samuel Cezar Da Silva Chagas sobre a viabilidade de comparar o plano de ação gerado pelo agente da plataforma com o plano gerado localmente pelo desenvolvedor ([00:36:10](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.1t5jf95916dt)). Aurelio Saraiva concluiu que tal comparação é inviável devido às divergências geradas por modelos de linguagem diferentes e à variabilidade de respostas de um mesmo modelo em execuções paralelas ([00:37:17](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.201ne1x2s6p6)).
  - **Estrutura do Pacote de Base de Conhecimento e Rastreamento no Jira**: Samuel Cezar Da Silva Chagas tirou dúvidas sobre a competência do pacote de base de conhecimento (KB), com Aurelio Saraiva explicando que ele serve para estruturar memória e gestão de resoluções de tickets. Samuel Cezar Da Silva Chagas sugeriu padronizar uma coluna específica nos quadros do Jira para que o agente identifique tickets pendentes de resposta, ideia elogiada por Aurelio Saraiva como alternativa ao uso do Slack ([00:38:36](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.jdbetimejdjo)).
  - **Integrações Técnicas, Autenticação e Webhooks**: Aurelio Saraiva comentou sobre a integração com o Jira, explicando que usou o N8N como middleware anteriormente para contornar limitações de autenticação e chamadas automáticas via webhooks. Aurelio Saraiva criticou as limitações de lógica das automações nativas do Jira, mas destacou que a autenticação atual do Acreditas facilita novas implementações técnicas ([00:40:39](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.atvqgsutf5x6)).
  - **Tratamento de Rejeição de Planos de Ação por Humanos**: Gabriel Da Costa Alves Junior questionou o fluxo quando um ser humano rejeita o plano de ação proposto pelo agente. Aurelio Saraiva respondeu que o ticket é delegado integralmente para resolução manual, devendo essa tratativa servir de aprendizado para atualizar a base de conhecimento do agente por meio da documentação do starter pack do respectivo time ([00:42:30](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.ox02wc4qszzk)).
  - **Estratégia de Criação de Repositório e Histórico Git**: Aurelio Saraiva e Gabriel Da Costa Alves Junior discutiram a criação de um novo repositório para o projeto modernizado ([00:44:56](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.189gprwkvfkt)). Decidiu-se criar um novo repositório copiando todo o código e mantendo a árvore de commits via Git para preservar o histórico e a autoria dos desenvolvedores, enquanto a aplicação antiga de collection continua rodando sem sofrer interferências ([00:46:10](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.8x26deve4ny0)).
  - **Configuração de Contas de Serviço e Visão Futura de Formulário Único no Jira**: Mateus Teixeira Castro e Aurelio Saraiva conversaram sobre o uso de contas de serviço do Jira na plataforma, avaliando a necessidade de contas dedicadas para o agente ([00:48:05](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.5580p7irvl5i)). Por fim, Aurelio Saraiva mencionou a visão de longo prazo de unificar todos os formulários da empresa em um único ponto no Jira, utilizando o sistema de classificação para direcionar automaticamente os chamados ao contexto correto ([00:49:01](https://docs.google.com/document/d/1-i9X0WNO20etdJpnF_PWNMhV2NYKFfm6cyqfqF1HSe4/edit?ouid=108913238464406425154#heading=h.nod3cq637bfg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=O9wXUYz-IxvHnQmdkc-kDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 6, 2026

## **Fórum - Arquitetura KTLO-Agents - Transcrição**

### **00:00:14**

  

**Aurelio Saraiva:** Já acabei criando um plano em relação a isso, orelho, mas eh mas para ver se tem alguma coisa que tá deixando passar aí por isso papo e que você mencionou também queria trocar uma ideia sobre isso, sobre essa arquitetura. Tá beleza? Quero começar aqui compartilhar aqui o pessoal. Boa. Pessoal, vocês me escutam?

**Samuel Cezar Da Silva Chagas:** Escutamos sim. Aele.

**Aurelio Saraiva:** Fala alguma coisa aí.

**Gabriel Da Costa Alves Junior:** Sim. M.

**Aurelio Saraiva:** Fala aí.

**Samuel Cezar Da Silva Chagas:** Opa, opa.

**Aurelio Saraiva:** Ah, tá saindo o áudio aqui. Pera aí, deixa eu ver se eu consigo mudar o áudio para lá. Fala de novo aí.

**Samuel Cezar Da Silva Chagas:** Alô, alô, alô, alô.

**Aurelio Saraiva:** Aí, aí que microfone também funciona.

**Samuel Cezar Da Silva Chagas:** Eu

**Aurelio Saraiva:** Não sei como bom ele é a gente. Tá melhor agora ou tá pior,

**Samuel Cezar Da Silva Chagas:** acho para mim tá pior. Tava melhor antes.

**Gabriel Da Costa Alves Junior:** Tá pior

**Aurelio Saraiva:** tá?

  
  

### **00:01:22**

  

**Aurelio Saraiva:** Vou deixar o Mac então, que o Mac parece melhor ainda. Eh, beleza. Tá. O que que o que que acontece sobre aquele projeto de de Ateli, tá? Eh, assim, tecnicamente o projeto ele funciona, funciona bem, tá? Então assim, não é um problema, mas eh a questão é que esse esse projeto ele tá ele tá muito no atendendo as necessidades de colum, tá? Uhum. Só que eh ao mesmo tempo que ele só atende a necessidade de collection, a gente também vê uma oportunidade que ele é um dos projetos mais de certa forma mais maduro, né, pra gente replicar a estrutura dele para os outros outros áreas de acreditos, tá? Eh, então por isso que a gente acabou, vamos pegar esse projeto e vamos usar ele como como base, tá? E e pra gente conseguir escalar, né, eh, a estratégia dele para outras outras áreas da empresa, eh a gente inevitavelmente vai ter que mexer na estrutura dele, ou seja, a gente vai ter que mexer na arquitetura dentro dele, reorganizar a o processo para que a gente consiga pegar o que é comum, né, deixar estruturas que sejam comum, eh, para não ser reinventado a toda a toda a nova implementação que entra, né?

  
  

### **00:02:52**

  

**Aurelio Saraiva:** né? E que os times que venham e e coloquem alguma atividade extra, eh, eles apenas eh coloca um pedacinho do da da sua tarefa. Eles não têm que se preocupar com a integração com Gira, eles não têm que se preocupar com integração com os lecker, eh, integração com LM, por exemplo, eles só vão ali, colocam os prompt dele lá, chama de um agente XPTO lá e diz do o que que tem que ser feito paraa resolução, tá? Então, é isso que a gente precisa, de certa forma, organizar o projeto para ele atender essa eh essa essas demandas aqui, tá? E aí eu tinha até comentado com com Mocelinque eh o prazo que a gente tem para fazer isso é agora, né? Assim, não dá pra gente dá para colocar outro time agora aqui dentro? Dá, dá para colocar outro time do jeito que tá, mas vai ficar da melhor forma, não vai ficar meio que uma coisa amarrada com a outra e depois vai, cada vez que ele colocar mais time vai ficando mais difícil da manutenção, tá?

  
  

### **00:03:53**

  

**Aurelio Saraiva:** Porque a gente não sabe onde começa um, onde termina outro, tá? E e Collection recém começou a utilizar esse processo em produção, né? Então, se a gente tem uma janela, né, para reformular essa aplicação, eh, causando instabilidade nela para por causa da da mudança de de arquitetura, o momento é agora, né, tipo, hoje é tranquilo pegar essa aplicação e deixar dois dias ela talvez fora do ar, né, eh, porque a gente tá reformulando a arquitetura dela e depois eu recupero. Agora, se eu atrasar demais a parte de modernização dela aqui, Uhum. Eh, a operação de collection não vai parar de utilizar, vai aquela vez usar mais e vai chegar no ponto que qualquer estabilidade nessa aplicação haverá um incidente, porque assim aí a gente gera um outro problema. Então, por isso que a gente precisa de certa forma acelerar o quanto antes essa parte de reorganizar o código, né, e deixar a collection utilizando novamente, né? Tá? Então tá claro daqui, né? Uhum. Uhum. E tá bem bem acho que acho que para collection já tem impacto, né, de deixar interromper por dois dias a aplicação.

  
  

### **00:05:11**

  

**Aurelio Saraiva:** E é, eu dei um exemplo de dois dias, sim, mas dá para dá para criar outros mecanismos pra gente minimizar. Mas a questão é hoje o se eu criar uma estabilidade, né, nem que seja temporária ao longo do dia e assim, o impacto ainda é baixo. Entendi. Do que quando eu começar a escalar eh com muito mais processo, muito mais agente. Uhum. 10 contextos diferentes. 10 contextos diferentes, sabe? Então é mais fácil. Fala aí, Mateus.

**Mateus Teixeira Castro:** Boa. Eh, então, Collections a gente tá utilizando, mas assim, eh, não vai ter um impacto tão grande porque a gente tá finalizando a portabilidade dos nossos agentes. Agora a gente tava focado e a gente tem a nossa gama de agentes ali e cloud code que já resolvem chamadas já. Então a gente não pararia de resolver chamada utilizando talvez a gente pararia de usar a plataforma assim, mas não impactaria, tipo, não seria um impacto muito grande assim pra gente. Por isso que a gente tá meio que fazendo um board na plataforma também.

  
  

### **00:06:08**

  

**Mateus Teixeira Castro:** Aleluja.

**Aurelio Saraiva:** É então sabe? Então, corrobora que a gente tem uma uma janela aqui para para reorganizar, tá? E aí aqui, tá, não necessariamente, tá? Eh, eu, por exemplo, pode ser que a gente trabalhe no mesmo repositório aqui, mas eu posso criar outro repositório, não tem problema não. Ele pode chamar de, sei lá, eh, catelor, plum, ou seja, porque não vai englobar todo, não tem problema, sabe? Uhum. Porque em algum momento a gente vai ter que desligar, digamos assim, qual é que tá hoje e religar ela numa nova, um novo modelo, tá? É, eh, talvez até até seja mais fácil, né? Eh, e aí aqui, tá? Eh, esse aqui é um plano que eu criei ali junto com junto com close, né? Eh, analisando a estrutura que tem hoje dentro do projeto, tá? E trazendo um pouco do que a gente fez no Bec platform, tá? Que que acontece com o Backout Platform? Ele é um grande monorp, tá? Ele é uma única aplicação, só que dentro dele eu tenho pacotes, né, que são de responsabilidade de cada Teams, tá?

  
  

### **00:07:20**

  

**Aurelio Saraiva:** Então eu tenho um pacote lá que é de trusth, um pacote que é de contract, um pacote que é, sei lá, de auto equity, né, e assim por diante, né? eles usam, né, só eh eh eles usam só a base, ou seja, a estrutura de deploy é é igual, a estrutura de validação é igual, a estrutura de teste, de link, eh componentes reutilizados, né, como que é feito monitoramento é igual, como é feito log é igual, né, como é feito controle de permissionamento é igual também. Ele só reaproveita os pacotes, né, que são compartilhados e dentro do dos pacotinhos que ele tem ali, sim. Tá? E aí isso permite com que a gente faça o seguinte, que é cada time é responsável por seu por seu pedacinho. Uhum. Então se eh se o time de trechos, vai lá, mudou uma mudou uma chamada, eh alguma coisa no agente dele, o impacto é somente interest, não vai afetar o outro. Isso permite com que a gente delegue a responsabilidade do Code Review, né, desse pedaço o tipo de trânsite.

  
  

### **00:08:24**

  

**Aurelio Saraiva:** Então eu não preciso delegar pro pro time de Cateleó aqui, né, que tá olhando a plataforma, todo review novo, né, tá? Imagine só eh dois, três times, OK, né? Agora imagine todas as áreas da empresa criando novos agentes de Catelió, né, aqui dentro vai ficar aí sustentável, né? Eh, vocês vão revisar novos agentes, mas vocês não vão revisar e evolução desse agente toda hora e sem contexto. Eh, sem contexto, porque no final do dia você voltar conheço a regra de negócio que tá sendo resolvida ali. Sim. Então, a ideia é trabalhar com mais ou menos a mesma estrutura do backof com essa parte de pacote, né? Aqui depois eu posso mandar para vocês aqui o o plano aqui, né? Eu já compartilhei com ele. Isso é o mesmo que você que você me mandou. Compartilhei com isso. Pô, eu ia perguntar se ele teve alguma atualização. Não, não, não teve, não teve nenhuma atualização. Eu acho que o que teve atualização é a M que foi analisada, que o Mateus tá metralhando de pé lá.

  
  

### **00:09:25**

  

**Aurelio Saraiva:** Ah, e aí, né, aqui, por exemplo, ele tem uma uma proposta de estatura, né? Tem até eh, fou exemplos de do próprio lá no Beof tem o genitódulo lá que cria módulos automaticamente, né? Aqui ele ele trouxe uma proposta da gente criar o generic agent, né, para simplificar, né? Se o time quer criar um um agente novo, né, tipo usa o generate e ele cria uma estrutura básica de agente com Hello World para pessoa editar. né? Então isso simplificaria bastante o processo do dia a dia, tá? Uhum. Estrutura de back end, que ou seja, tudo aqui é compartilhado, né? Corner aqui, quem que é responsável por essa parte aqui, tá? Eh, o time de esse time de catelhor, tá? Aqui que ele vai definir, cara, contrato, como que funciona a parte de graf, de escrita, auditoria, como que vai ser, como que vai ser a entrada de tickets, né, da operação, né? Eh, o motor de motor de inestão, né? Tem toda a parte de sh aqui também, que é esquima, gato, né, e tudo mais.

  
  

### **00:10:32**

  

**Aurelio Saraiva:** É tudo isso é responsabilidade do time de catal, tá? O o que a gente deixaria aqui como responsabilidade do time, né, é esse daqui. Ou seja, vamos supor, eu tenho um pacote aqui que é cinco que recupera. Esse aqui é um único agente, tá? deveria ser tratado como único agente e não vários agentes dentro de de catalog. Então aí o time aí tem uma estrutura aqui, né, o agente serviço, quais são os serviços que ele consome, né, para para operação, gatos, esquimas, né, base de conhecimento, outras coisas, tá tudo aqui dentro. Então tá tudo dentro desse pacotinho. Então se o time de collection fizer alguma cagada, fazer cagada ver seu pacotinho, não vai quebrar ninguém, tá? Eh, e aí que tá, cada projeto, né, cada time vai criando o seu próprio pacote aqui, que é uma uma estrutura similar aqui, tá? Que isso aqui vai ser gerado por esse generate automaticamente e deixar ele funcional já. Tá, mas nessa nessa estrutura, Aurélio, eh, você vai isolar o contexto de cada time. Isso.

  
  

### **00:11:41**

  

**Aurelio Saraiva:** Pensando no em components, a gente tem a gente tem contexto de contract contexto de trust. Eu pensaria em fazer um sync trust ou fazer um sync biometria, um syc documentoscopia, por exemplo, um sy trust, um sy biometria ou contexto e não um crime de trust, porque trust CR é uma estrutura que existe hoje, mas não existe amanhã. É, tá, eu não criaria um pacote chamado do domínio falando domínio de negócio. Eu não criaria um pacote chamado collection porque, cara, collection é um nome que a gente deu pro time hoje no final do dia, sabe? Mas não é o eh mas não é o nome de uma de um domínio de do que eu tô querendo resolver. Então, por exemplo, se eu tenho um agente que resolve problemas de segunda via de boleto, eu crio um pacote, um agente de segunda via de boleto, né? cinco boletos, cinco boletos, sei lá, qualquer coisa do gênero, né? Então, eh, por isso que a ideia é a gente criar, usar o generate para criar rápido, né, novos agentes, tá? Mesmo que a gente esteja criando 20, 30, 40, 50 gente, não tem problema, porque isso permite com que depois a gente olhe, a gente resolve o problema de sincronização, sincronização, resolve o problema de segunda vida do boleto.

  
  

### **00:12:52**

  

**Aurelio Saraiva:** Agora entreguei autopia pro cliente, agora não gera mais ticket. Uhum. E se a gente uma chamada vem dialeto. Agora, se eu criar um grande pacote aqui de agente de collection, eh, tenta remover depois ali o o esse agente ali, você não consegue remover. E talvez as pessoas que tão no time atualmente, quando as o problema foi resolvido, já não foram a mesma pessoa que criaram isso aqui. Aí, ou seja, já tem aquele medo do assim, se eu remover, eu vou quebrar alguma coisa. E aí, mais uma duas dúvidas, na verdade, tá? Pensando no contexto de contracts, por exemplo, né? A gente tem a gente tem um uma vamos chamar de agente, tá? Mas é uma skill que eh uma estrutura que a gente resolve a questão do recebimento do link para assinar. Tem outra que cada uma tem uma ação diferente. E aí esse esse contexto faria sentido tá dentro de uma uma estrutura só. Contrabs, por exemplo, com n com n serviço, n ações ali que a gente executa.

  
  

### **00:14:01**

  

**Aurelio Saraiva:** Hoje nós partiremos para um para um isolamento de de agentes ali. Eh, depende o contexto, tá? Por exemplo, se você tá lidando com link de contract, por exemplo, para reenviar ou coisa assim via token, né? Talvez eu trataria isso como agente, mas só tem uma tarefa de KLO que é cancelar contrato, é outra gente. Poderia ser um Eu não misturaria, por exemplo, eh a parte reenviar token, né, com o processo de cancelar contrato. Para mim são duas atividades diferentes. Agora, se dentro da tarefa de enviar contrato, eu tenho várias bif por caçõ do tipo, às vezes só tenho que mandar o token de SMS, às vezes eu tenho que mandar o token de e-mail, às vezes eu tenho que mandar o link, sei lá, às vezes eu tenho que corrigir alguma coisa na base para poder funcionar o o a assinatura do contrato novamente, tá? Eu colocaria num único agente de resolução de assinatura, por exemplo, né? Boa. Eu não queb eu não eu não fragmentaria tanto. Tá? E aí uma outro ponto nessa estrutura, onde que que nós teríamos ali um orquestrador, por exemplo, que que é quem quem seria responsável por, sei lá, pegar um um chamado do gira, fazer a classificação desse chamado para saber para qual agente direcionar.

  
  

### **00:15:17**

  

**Aurelio Saraiva:** Eh, esse daqui, triagem, vai ter um pacote, dentro de tri aí, dentro de triag, tem um pacote triagem, ele captaria eh ter queboçar um pouquinho mais ele aqui, tá? Mas tá, ele seria responsável em capturar todos os a digamos os eventos, né, que vendia de ticket, tá? E ele vai meio que vai, ele tem que saber eh rotear, né? p\*\*\*, isso aqui é um evento de é um ticket de contrato eh relacionado a token de assatura, delega pro pro agente de PTO, tá? Tá. Um agente para fazer isso ou algo determinístico assim? Eh, request type do gira XPTO, agente X. Não, deveria ser um agente, um agente que, perdão, deveria ser um agente, só que não um agente eh tão eh tão sofisticado. Aqui a gente pode usar o Jeev Jeev Jeff Jeeves. Uhum. Classificador, tá? É o novo modelo aí que tem. Existe um modelo que é muito pequenininho e serve para tomar decisões de classificação muito rápida para tomar decisão. Não necessariamente eu tô usando o Cloud, um GLM, um GPT da vida para fazer o roteamento.

  
  

### **00:16:31**

  

**Aurelio Saraiva:** Não, não preciso sair para classificar um ticket. Existe. Isso existe, existe existe um modelo novo um novo conceito no mercado que é o Jeeves. Depois eu tenho que dar uma olhada a pronúncia certa. chef que ele faz essa classificação já rápida, né, em alta velocidade e o custo é baixíssimo. E a gente já tem ele disponível para Tem duas formas. A gente pode embedar ele. Aham. A gente pode simplesmente a gente, a gente mesmo executar ele, porque ele é um modelo muito simples, rodaria no núcleo, no pod aqui, tá? Ou a gente pode usar ele via light. Aí a gente tem que, eu não sei se tá disponível ainda, tá? Mas daria pra gentear aqui, tá? o próprio projeto subi um pod aqui com com ele resolveria também. Boa, tá? Ele é bem simples de de rodar, tá? Para pensando num MVP aí nessa em um em um em uma primeira estruturação para já permitir que outros entrem também, a gente pode pensar em manter o que já tem de triagem ali feito por collections e expandir de alguma forma e em um segundo momento olhar pro pro Jeb.

  
  

### **00:17:37**

  

**Aurelio Saraiva:** Sim, sim, sim. Não, pode pode ser feito, tá? Nesse, no primeiro momento, se a gente quiser usar o o light ll para bater num algum modelo para fazer classificaçãoagem, car, mas da base, né? Mas daqui existe o só que esses modelos vão ser muito caros para fazer esse tipo de coisa. Entendi. Então existe outras formas mais rápidas de fazer isso aí. Então é uma oportunidade para rever. O mais importante, a gente ganar garantir que a gente tá trabalhando com essas estruturas aqui, tá? E que a gente tem essa parte de auditoria, de entrada, né, de essas estruturas bem definidas aqui, né, para quê? para que aqui dentro dos agentes que a gente tá criando, né, a gente tem as métricas, né, de funcionamento que garante que eh ter rastreabilidade, né, que tem a log, né, que o time não precisa se preocupar com isso. Sim, é algo que a gente tava estressando um pouco hoje mais cedo com com o Igor ali, porque ele vai querer, ele quer trazer alguns números ali para levar para se level também depois de aidade, a curácia do agente, eh quanto foi resolvido sem interação humana, transbordo e uma série de de coisas assim que que a gente vai ter que dar uma um um pensar, né, se a gente monta talvez até um dash com isso ou como que a gente vai extrair essas informações,

  
  

### **00:18:48**

  

**Aurelio Saraiva:** mas é um papo um pouco mais para futuro assim, né? Mas eh a as questões de auditoria e métrica elas precisam ser bem bem ajustados, né? Beleza? Então assim, eh acho que de começo eh eu tentaria estruturar essa reformular a aplicação para trabalhar com isso. Precisa ter tudo. Eu pod, por exemplo, eu preciso da auditoria agora imediato pra gente eh liberar collection novamente na nova estrutura e permitir com que contract criam a gente. Cara, não preciso, né? Eu posso trabalhar com auditoria paralelo aqui, né? Quanto conta que tá tá tá sendo integrando, mas eu preciso pelo menos que reorganizar essa estrutura aqui para permitir com que eles consigam desenvolver nova novas fichas, né? Boa. Acho que o Mateus se quiser falar sobre mas a gente tem já alguma coisa relacionada à auditoria e também observabilidade. Concordou.

**Mateus Teixeira Castro:** Boa. Ah, não. Achei que estava tava só concordando. Realmente a gente já tem hoje eh essa parte de auditoria a gente já tá salvando no banco toda, tudo aquilo que o agente faz, né?

  
  

### **00:19:56**

  

**Mateus Teixeira Castro:** todas as proposições que ele coloca ali para as chamadas de quais são as operações que ele vai chamar, qual foi o agente, quem aprovou, tudo isso a gente deixa o estado ali. E e a gente também aqui já tem um board no data doog aqui, tô testando ele aqui agora para pros agentes que a gente já tem aqui pra gente conseguirrificar. Então ver o que que ele foi feito, consegui ter o trace dele aqui, eh, as escritas, o que que ele, o que que ele fez, o que deixou de fazer, quais são os agentes que executaram ali. Consegue ter essa parte onde estoria aqui.

**Aurelio Saraiva:** Aproveitar o Mateus aí e já tirar dúvida com ele de eh como como você já tem o conhecimento, Mateus, da estrutura atual aí, como que tá, quão difícil e ou trabalhoso, né, eh, seria para nós já eh ajustarmos aí a aplicação para essa estrutura proposta aí do do Aurélio.

**Mateus Teixeira Castro:** Cara, não é tão complexo assim. justamente a gente tentou deixar, por mais que tem muita coisa de de collections dentro do cóo da plataforma, mas não é tanta coisa que demanda.

  
  

### **00:21:04**

  

**Mateus Teixeira Castro:** Eh, os contextos estão dentro do dos próprios agentes. Então, os próprios agentes já sabem, eh, já tem ali todas as as suas tools seus clientes que eles precisam para para executar suas chamadas ali. Então, ou seja, aquele contexto tá fechado somente para dentro de um agente. O que teria que ser feito é realmente fazer essa separação ali aonde teria um agente orquestrador meio que é um orquestrador global, né, que saberia de qual é o time aquele de qual é o time aquele chamado e pertence e aí sim ele orquestrar ali fazer ali a definição e chamar talvez o próximo orquestrador que é do time ali específico. Eh, é até um ponto que eu tenho para tirar uma dúvida com Aurélio, que é quando você fala em um agente orquestrador, eu penso o seguinte, eu penso da seguinte maneira, eh, aonde teríamos um agente orquestrador da plataforma e cada time teria seu subagente orquestrador que chamaria um suagente. Porque pensando em escalabilidade, isso hoje um sobre a gente, ele precisa ter o contexto a qual aquele chamado pertence, ou seja, qual o time aquele chamado pertence e o contexto a qual a gente aquele chamado pertence.

  
  

### **00:22:17**

  

**Mateus Teixeira Castro:** Então eu veria, eu vejo dessa maneira assim, eh, um sub teria um orquestrador da plataforma e cada time tem o seu orquestrador aí dentro e esse orquestrador de cada time vai ter o contexto de cada time, vai ter o contexto a qual cada time trabalha, né? Não sei se é essa visão de orquestrador que olha ele tem ou se ele tem uma outra diferente ali também. Pode trazer aí pra gente.

**Aurelio Saraiva:** Não, não. Eh, eu acho que assim, o, eh, talvez a palavra orquestrador tá meio ruim aqui, tá? Mas no final do dia eu tô fazendo uma, é um, tá entrando ticket e eu tô fazendo classificação dela, tá? E essa classificação ela vai me dizer qual que é o agente que resolve aquele ticket, tá? Não, e não tem nada a ver com o time aqui, tá? Eh, ou seja, eu existe um, eu tenho um agente e esse agente tem uma função, tá? E aí é chegou um ticket que ele é compatível com aquele com aquela com aquela com aquela função aí em si e ele vai delegar para lá nesse ele vai delegar tudo que ele puder de de informação.

  
  

### **00:23:19**

  

**Aurelio Saraiva:** Ele vai delegar o ticket, informação, sei lá, qualquer coisa possível no ticket para para resolver, tá? Eh, se ele tem vários subgênstica dentro daquele daquele contexto, daquela função, sabe? Então aí isso meio que tá livre com o time, mas eu não entraria com essa de eh eu tenho um uma classificação no começo e o e cada time tem um orquestrador próprio, né? Até porque a gente não quer trazer a visão de times para cá e sim a a visão de que eu tenho agente que resolve um problema, né, independente do time, né? Então a essa parte inicial aqui, né, que é o volagem, né, ela vai ter que ser capaz de lidar com qualquer tipo de de agente independente do time. Tem que conhecer os pacotes que existem. Tem que conhecer os pacotes, né? Eu tenho que dar minimamente para esse agente um contexto. Minimamente não, tem que dar um contexto legal sobre cada um dos pacotes. Sobre cada um dos pacotes. Sim. É. E, e isso, isso me causa um pouco de de receio assim, Aurélio, porque quem vai ficar responsável por essa triagem, por essa parte, seria o time de Cataló para desenvolver isso.

  
  

### **00:24:31**

  

**Aurelio Saraiva:** Cada vez que algum time de engenharia introduzir um novo pacote, um novo agente, eles vão ter que mexer nessa triagem também. Uhum. Para passar o contexto, ó, tem um agente novo que faz isso, X, Y e Z. E você não vai criar um gap ali, tipo, vai sempre criar uma dependência tipo de Celhot? Eh, vai, vai. Mas aí, será que a gente não consegue pegar num ponto de a triagem se embasar no, por exemplo, no pacote knowledge ali que a gente tem dentro de cada agente para que ela consiga com essa base de conhecimento classificar? Dá disso. Dá para pensar em outras estruturas para como que isso aqui alimenta automaticamente, tipo ler todos os pacotes, ler a a o que que é importante para cair nesse nesse ambiente spec, mas de categorias ele consiga gerar a partir da próprio e acho que ali faz sentido usar um sistema para fazer essa esse compamento. Oã é o gioqu isso. Qual coisa do gênero aí é o que eu comentei antes aqui que é a classificação é tão simples que não vale a pena usar um um um LLM sofisticado, né?

  
  

### **00:25:40**

  

**Aurelio Saraiva:** Hora que LM sofisticado capaz que crie uma categoria que nem existe para ajudar também tem tem esse problema.

**Gabriel Da Costa Alves Junior:** É, o só um adendo, acho que vocês já tocaram nesse assunto. Acho que a minha sugestão seria realmente a triagem ler os pacotes e o que tiver de novo, ele ter uma base de conhecimento, um contexto, knowledge ali, ah, que ensine naquele momento o que,

**Aurelio Saraiva:** M.

**Gabriel Da Costa Alves Junior:** como criar as, ou seja, como que um ticket se encaixaria para aquele agente. Então pode ter uma também uma base na hora de criar, ele tem um modelo na hora de criar o agente. Mas então o time que for adicionar agentes novos, ele também fica incumbido de explicar nessa base de conhecimento as características daquele ticket. Isso é lido automaticamente toda vez.

**Aurelio Saraiva:** É, o agente que será criado pel por esse time já vai precisar fazer isso de qualquer forma. ele precisa ter contexto do que que ele tá resolvendo. Então, eh, não acho que seja um um mega problemão, mas eu eu gosto dessa ideia que o Henrique trouxe de tipo fazer com que esse agente conheça os outros agentes e o que eles resolvem pra gente conseguir fazer essa essa triagem.

  
  

### **00:26:58**

  

**Aurelio Saraiva:** Acho que funciona e assim não cria uma dependência eh com o time de Cataló, porque eu não me sinto apto a avaliar uma coisa lá que acontece com o recupera, eu não conheço. Como é que eu vou dizer que aquilo tá satisfatório? Não. Ah, levaria tempo, entendeu? O que que é? Então isso vai criaria uma trava muito grande ali para para fazer um deploy, por exemplo. Então, é, não só isso, né? Mas é que essa base de conhecimento aqui, ela tem que estar tá o tempo inteiro sendo refinada, né? Porque assim, vai ter que ter alguma alguma aqui de fallback. Cara, a Triagem não conseguiu classificar aquele ticket de para nada. Chegou, tipo, chegou um ticket de não consigo fazer login no meu, no meu notebook. Tem a gente para resolver isso aí, cara? Não tem. Eu vou ter que delegar para humano. Sim. Então, a drenagem vai ter que delegar para alguém. Eu tem que ter um eh vai acontecer vários falsos, inclusive falsos positivos sobre coisas que deveria cair na gente e o time vai ter que recalibrar o a a classificação conforme vai aprendendo sobre sobre os que estão chegando, né?

  
  

### **00:28:03**

  

**Aurelio Saraiva:** E aí, claro, dá para colocar alguns tipos de peso, né? Categoria do ticket, né? Pô, tem um ticket relacionado a collection, tem um peso maior pro pros agentes de collection. Aí eu tenho posso ter outras tipos de de pesos aí que não necessariamente é só eh que a gente consegue nesse caso ser mais determinístico, né? É, eu acho que dá para dá para usar até o próprio request type do giro assim para atribuir esse peso. Ah, request type é relacionado a collection. Beleza. É, é uma coisa mais fácil de de determinística de de fazer a atribuição desse peso, mas não não colocar como uma certeza, ah, porque é assim, porque a collections vai cair nesse é porque a galera, o pessoal sempre escreve ticket errado, né? Vai, sim. abre abre abre lugares errados, mas para ele olhar com mais carinho para esse cenário, né? Assumindo que o usuário que tá abrindo o ticket sabe o que ele tá fazendo. Mas é muito difícil a gente assumir isso. Tem ticket errado todos os dias aí.

  
  

### **00:29:09**

  

**Aurelio Saraiva:** Beleza. É isso, né? Eu acho que aí agora a gente tem que reorganizar e ver como é como executar isso aí, né? Fala aí.

**Samuel Cezar Da Silva Chagas:** Eh, uma dúvida aqui do mais pro início do fluxo, a gente vai ter no momento inicial e nessa

**Aurelio Saraiva:** Essa

**Samuel Cezar Da Silva Chagas:** V1, como que como que a gente qual que vai ser o trigger, qual que vai ser o estímulo ali para pra aplicação são rodar e pegar o ticket. A gente vai ter o web hook ali, que a cada momento em que cai um ticket no giro, eles já chamam a gente ou vai ser uma ação manual? A gente tem que chamar o agente, passar o ticket.

**Aurelio Saraiva:** eu posso falar?

**Samuel Cezar Da Silva Chagas:** Vocês já tem isso mais ou menos em mente?

**Aurelio Saraiva:** Eh, boa. Eh, por enquanto, eh, o que o Mateus estruturou, tem um canal no Slack que tem um bote e tem que chamar o bote e passar o o código do do ticket.

  
  

### **00:30:03**

  

**Aurelio Saraiva:** Esse é o gatilho. Então, hoje existe etapas que a gente pode melhorar ali, porque ainda depende de um humano para fazer o acionamento da execução desse agente, né? Então pode ser no futuro, sei lá, viajando um uma gira action, né, que é a automação do gira que dispara o web hook e aciona e manda lá no canal. Eh, isso isso acho que fica mais com como parte de melhoria da plataforma, mas hoje o gatilho é esse.

**Samuel Cezar Da Silva Chagas:** Sim, inclusive foi daquela cal que a gente teve com o Mateus. Então tá mantido ali aquele estímulo no momento inicial.

**Aurelio Saraiva:** É, eu desenhei em plano.

**Samuel Cezar Da Silva Chagas:** Vai ser.

**Aurelio Saraiva:** Eu desenhei em plano e coloquei coloquei esse essa preocupação como uma evolução mesmo, sabe? eh, para que no futuro ele nem precise me avisar que o ticket foi aberto e foi resolvido.

**Samuel Cezar Da Silva Chagas:** M.

**Aurelio Saraiva:** Se a gente entender que ter uma curácia é boa do do agente, a gente habilita a parte, elimina a parte de de bater com o humano para ver se o plano de execução daquele ticket tá correto.

  
  

### **00:31:02**

  

**Aurelio Saraiva:** Se a gente entender que ele tá, sei lá, um, dois meses resolvendo 100% das vezes, nem me avisa que teve um ticket, só resolve e deu. Acho que não precisa parar uma pessoa para ficar validando isso se a gente tiver confiança, né?

**Samuel Cezar Da Silva Chagas:** О.

**Gabriel Da Costa Alves Junior:** Eh, naquela apresentação que a gente teve semana passado, então foi mostrado dois momentos de necessidade de interação humana.

**Samuel Cezar Da Silva Chagas:** Ok.

**Gabriel Da Costa Alves Junior:** O primeiro deles é o acionamento do runner, indicando qual é o chamado que deve ser triado ali, né? E o segundo momento era quando um plano de ação já foi determinado pelo agente, ele precisava ser aprovado pelo ser humano também. Ah, esse segundo ponto acho que ele a gente tem que definir esse esse essa estratégia se ela se mantém também, porque eh isso compromete,

**Aurelio Saraiva:** Eu

**Gabriel Da Costa Alves Junior:** né, ou resolução automática de de tickets ou pelo menos a gente ter uma estratégia para verificar se das aprovações que aconteceram, como você mesmo tocou, citou agora, né, se é confiável os caminhos que foram sugeridos ali, os planos de ação para a partir de um certo ponto a gente não precisar mais dessa aprovação para certos alunos.

  
  

### **00:32:23**

  

**Aurelio Saraiva:** acho que tem que ter amostragem. Tem que ter amragem do quão eficaz tá o o agente. E aí a gente tem que coletar a métrica para ter essa certeza.

**Gabriel Da Costa Alves Junior:** É, no início não vai ter métrica, né? No início não tem métrica, não tem amostragem. Então, a gente tá falando de 100 de ver até Угуm.

**Aurelio Saraiva:** Validação humana, com toda a certeza. Eh, eu não e também não vejo não vejo outra forma de fazer pra gente validar. A gente precisa entender se tá confiável suficiente para habilitar uma automação ali, que ele resolva sozinho, sem avisar, só executar, porque a gente pode enlouquecer,

**Gabriel Da Costa Alves Junior:** Sì.

**Aurelio Saraiva:** ele pode propor um plano que talvez não esteja funcionando mais ou que mudou alguma coisa na aplicação, sei lá, nas outras aplicações que vai ser vão ser chamadas, então pode ser um um problema. Acho que você ia falar, tá? Eh, ah, volando um ponto ali do ticket, tá? Eh, OK. E dá para começar com dois agentes ali com tipo sendo acionados manualmente, mas eu não esperaria muito tempo pra gente colocar um web hook para delegar os tít gente no final do dia, eu quero que eu queria que o dev car não tivesse que preocupar por que o dev ele só ti só caísse para ele quem tiver lá na no no dia do suporte de catelor, né?

  
  

### **00:33:54**

  

**Aurelio Saraiva:** Especificamente, cara, só cai para ele o que o agente não conseguiu resolver, não conseguiu identificar que que ele poderia resolver ou caísse uma numa numa opção pro só pro pro deve aprovar o plano do agente, sabe? Agora, se eu tiver que o deve receber a cada ticket ter que ler o ticket, entendeu que ele tava falando, p\*\*\*, não, esse ticket aqui eu acho que dá para resolver via o agente de cateló. E aí ele vai lá no SL e marca o bote, né, e executa. Ah, esse processo é caótico, né? Sim. Então, forçou bem pro pra gente validar inicialmente. Mas assim, eh, eu acho que a gente tem que partir logo para Hook. Sim. Acho que uma próxima entrega já seria partir para isso e a gente pensar num fluxo de aprovação. Então, enquanto o a gente tá tá em validação, o web chegou o chamado, o webook dispara o agente, a gente classifica, executa, eh, a gente para num ponto ali de aprovar, alguém vai e entende que o caminho do a gente tá eh é o desejado, aprova a gente executa, entendeu?

  
  

### **00:35:04**

  

**Aurelio Saraiva:** E aí já elimina uma parte de alguém acionar, ele passa a ser já disparado. O o bote mesmo de ser acionado, ele já manda mensagem, ó, tem chegou um ticket, tem com esse plano aqui. Você chegou um ticket, classifiquei assim, ação é essa, posso executar? A gente aprova, dá para fazer. E tem algum É, e não só isso, tá? Mas eu acho que em alguns casos a gente tem que pensar essa estrutura aqui que eh nem tudo deveria cair pro humano para resolver, porque às vezes o bot identificou que falta informação, né? Por exemplo, se o agente ficou que falta de informação, ele deveria responder o que te perguntando pro pra pessoa. Cara, me dá mais detalhe disso aqui, porque não ficou claro. É, deveria deveria evoluir para algum nível de de dele do próprio agente interagir com a pessoa que abriu o ticket para coletar mais dados, mais contexto. Eu vou ter que fazer algum web hook para puxar mensagens do ticket depois. Sim. para enviar e e tipo, ah beleza, a pessoa respondeu, ele retoma um processo que já tava já tava acontecendo, né?

  
  

### **00:36:10**

  

**Aurelio Saraiva:** Aí a gente tem precisa agora não, mas só para ficar até tava viajando nisso, porque os tickets às vezes precisa de mais e mais detalhes, né? Nessa, desculpa Samuel, deixa eu cortar a fila aqui. Nessa etapa de validação, não daria paraa gente comparar o o plano de ação proposto pelo agente da plataforma com o plano de ação proposto pelo agente que tá no cloud Code. Seria uma forma um pouco mais automática de validação. É que eh depende. Se tiver rodando sobre o mesmo modelo, mesma informação, OK, tá? Agora, se não tiver rodando sobre o mesmo modelo,

**Samuel Cezar Da Silva Chagas:** Что?

**Aurelio Saraiva:** imagina só aqui, você vai lá e usa o GLM para fazer a para fazer escrever o plano, tá? Chegou a conclusão que funciona melhor ali. Aí o D vai lá na máquina dele e faz o avaliação com o Fable, né? Aí o que acontece, p\*\*\*, o plano do Fable versus o plano GLM é são incomparáveis quase. Sim. Mas aí não sei o que que você acha desse dessa ideia de comparar planos entre modelos diferentes?

  
  

### **00:37:17**

  

**Aurelio Saraiva:** Pô, boa ideia, cara. 5.1 no Facebook 5.1 isso. E a aplicação não vai daí a gente vê se chegar, se chegar prontinho pra aplicação, ela vamos ter que resolver nada. Então, mas esse entendeu? É, eu acho que esse é o problema de tipo eh querer comparar o plano do agente feito com LM diferente com o que o Dev executa num local que cara e a gente não vai colocar isso aqui para rodar com OP da e nenhum feb, sabe? E se o mesmo modelo traçar planos diferentes aí fodeu de vez, né? Não, não, não. Com toda certeza eles vão tratar tratar. Se você pegar o mesmo ali assim, capaz ele executar plano diferente 10 vezes. Você abrir uma sessão, cinco sessão em paralelo, você mensagem, coisa, um deles vai fazer a a solução mais simples e fácil e o outro vai fazer uma p\*\*\* do caramba.

**Samuel Cezar Da Silva Chagas:** Ah, pessoal, eu tenho duas dúvidas, tem uma dúvida e o pitaco. Verdade. A dúvida eu queria que vocês explicassem melhor qual que é o pensamento para aquele pacote KB ali que tá como motor de busca em ingestão.

  
  

### **00:38:36**

  

**Samuel Cezar Da Silva Chagas:** Sim. Eh, eu queria para entender melhor o qual que seria a competência dele. E naquele ponto que você tocou aí, meu lindo, eh, no final da conversa de talvez o ter que ter um web hook que vá buscar comentários ali que o próprio agente deixou para ver se ah, já veio uma resposta coerente ali. Eu não sei o quão difícil é isso pro futuro, mas talvez ah se se nós ah padronizássemos uma coluna em todos os boardes Gira, porque o Gira vai ser a fonte inicial do do start ali, né, a gente poderia pensar numa padronização de de uma coluna em todos os bordes gira que todos os carros movidos para aquela coluna. Aí a o próprio agente já identifique que tá pendente ali de alguma resposta e tal. Poderia ser ser uma ideia. Esse é o obtaco e a minha dúvida é sobre o o pacote de cab ali. Que que vocês pensam para ele?

  
  

### **00:39:32**

  

**Samuel Cezar Da Silva Chagas:** Qual que seria a funcionalidade dele do core ali?

**Aurelio Saraiva:** Eh, cara, acabei tá muito ruim aí, mas seria pra gente colocar uma estrutura de memória aí dentro, sabe? Em gestão. É assim, busquem memória de de ticket de de resoluções, tá?

**Samuel Cezar Da Silva Chagas:** Hum. para resoluções,

**Aurelio Saraiva:** Queria colocar de memória assim pra gente ter algum tipo

**Samuel Cezar Da Silva Chagas:** beleza?

**Aurelio Saraiva:** de algum tipo de memória sobre o que que tá rolando aí internamente. Só só para mas assim cabível de discussão ainda, né? Só para reagir ao ponto do Samuel ali da coluna no gira. Talvez compense a gente estudar, trazer pro slack, né? usar uma, ao invés de responder no giro, de sinalizar de alguma forma, você manda mensagem pro owner do ticket via slack e pede informações, alguma coisa assim também, né? Na trad mesmo, né? É, pode virar uma neve meio ruim aí. É que assim, mais importante é dá para fazer. Ponto é aqui. Aí é como que a gente vai orquear essa aplicação para coletar a informação do giro, informação de slack e conectar as coisas.

  
  

### **00:40:39**

  

**Aurelio Saraiva:** Quanto quanto o inicial do ticket, isso gira faz tranquilo assim, já tem aplicações que são tickets que são autores resesolvíveis com web hooks que chamam aplicações acreditas. Só que tem que passar por um, por exemplo, eu usei o N8N para ser o midware ali dessa dessa comunicação, porque o Gira não consegue de uma maneira fácil autenticar nas nossas aplicações para fazer uma chamada. Então ele passa para uma aplicação que daí tem um HMC e daí faz a chamada, mas agora já tá configurado a autenticação de acreditas do Nun, fica mais fácil para fazer isso. Mas é só mandar via AMC. Qual o problema? Depende do que que você vai colocar no HAMC, né? Porque o Gira não consegue, não tem uma ferramenta para fazer isso, sabe? automática e simples de de de manutenção. Por exemplo, crio uma action, que é um gira action e daí é tipo meio que um low code ali, se falar se critério X, Y Z, web hook para esse lugar e daí a autenticação do web hook é eh tem que ser fixa.

  
  

### **00:41:35**

  

**Aurelio Saraiva:** Eu não consigo botar uma lógica ali para criar um HMEC, entendeu? Ah, tá. Não, a gente resolve isso aí, mas a gente não vai passar pel N88. Não, não, não. Não tem necessá falando que foi o que a gente dá resolve. Foi o que tinha. Você tá falando gera actions, realmente uma m\*\*\*\*. É exato. Exato. Eh, só porque tá tá é fácil de usar. É simples, mas é que é um header text assim, sabe? Ora, você ter ideia, para fazer um if, eu tive que usar ele lm. É bem ruim para web hook funciona. Só fazer um se for pensar, eu também faço isso hoje em dia. Já não escreve mais. Obrigado. Eu tinha uma lista e falar, eu preciso fazer tipo, preciso dar um net. DL porque não tinha uma opção. Galera lá podia dar uma modernizada no giro, né? Reescrever, cara. Usa e reescreve gira. Mas beleza. Eu acho que a gente detalhe técnico, a gente olha depois, né?

  
  

### **00:42:30**

  

**Aurelio Saraiva:** Mas eh Uhum. Boa. E Gabriel.

**Gabriel Da Costa Alves Junior:** Eh, só voltando a ao assunto de talvez haver necessidade de uma aprovação do

**Aurelio Saraiva:** Да.

**Gabriel Da Costa Alves Junior:** plano do agente, nem sempre isso vai ser verdade, porque provavelmente esse agente tem que validar também se esse problema persiste acontece muito no nos atendimentos que a gente faz automatizados, que a o problema foi temporário ou se resolveu de alguma forma a interação, sem que a sem atuação. Então isso não não vai ter plano de ação nesse caso, porque o problema não não existe mais. E tem um outro ponto até uma uma curiosidade. Hoje o que acontece se o ser humano ele negar o plano de ação com a gente?

**Aurelio Saraiva:** Se negar o ticket de delegá-lo 100% pro humano e o humano resolve manualmente.

**Gabriel Da Costa Alves Junior:** Tá?

**Aurelio Saraiva:** Não volta pra gente, né? Quem apertar um não aprovo então resolve aí. Resolve aí. Eh, claro, aí a resolução manual desse processo deveria girar virar base de conhecimento para atualizar o agente para ver, cara, por que você não fez o plano correto aqui.

  
  

### **00:43:51**

  

**Aurelio Saraiva:** Sei lá,

**Gabriel Da Costa Alves Junior:** É esse.

**Aurelio Saraiva:** aí a interação do time de catedral tem que tá revisando isso aqui tempo inteiro, né? É,

**Gabriel Da Costa Alves Junior:** Esse é o ponto.

**Aurelio Saraiva:** eu acho que a gente tem que incluir isso num starter pack aí,

**Gabriel Da Costa Alves Junior:** Ponto.

**Aurelio Saraiva:** porque a gente deve habilitar o pessoal, a gente criar uma documentação para que como trazer os seus agentes para dentro da plataforma e colocar isso como premissa. se não resolvido, atualizar a base de conhecimento, eh, para que para que ele consiga atuar e evoluindo. E eu não sei daí se é o time de catelor mesmo. Eu acho que não, o time de cateló do da do do da Exato. Aí sim, aí eu concordo. É isso. Boa. Acho que temos um plano, né? Temos uma ideia de como fazer. Fechou. Podemos colocar LM para para trabalhar em breve, ó. Teoricamente aqui, ó, já tá todo estaturado. Estruturado. Como que vai organizar?

  
  

### **00:44:56**

  

**Aurelio Saraiva:** Ali vai ter que ser atualizado. Aí é só executar. Uhum. Vai ficar lá, vai ficar lá umas 3 horas. B resolve isso aí. A gente vai criar um monte de coisa junto que não tem necessidade. Resolve.

**Gabriel Da Costa Alves Junior:** Então, novo, seria melhor ter um novo repositório e cópia desse. Угуm.

**Aurelio Saraiva:** É, a gente pode criar um novo, tá? Aí a gente começa a partir dele. Enquanto isso, o collection tá ali, mas eu não avançaria com a adição de novos agentes, né? E nesse projeto, né, deixa ali, né, deixa rodando lá para poder coletar os aprendizados com que tem, né,

**Gabriel Da Costa Alves Junior:** Угу.

**Aurelio Saraiva:** e tenta e tentar acelerar isso aí o quanto antes, tá? Assim, o usando usando o OPS ali para executar esse plano aí, cara, a gente deveria ter essa aplicação no ar aí em uma semana fácil, tá? Porque assim, ele vai pegar o que já existe, vai reorganizar, né? que a gente deveria conseguir subir rápido isso aí.

  
  

### **00:46:10**

  

**Gabriel Da Costa Alves Junior:** Ja.

**Aurelio Saraiva:** Isso acho que isso é queimatou aqui. Você acha que vale a gente não valeria a pena a gente reaproveitar já o repositório que existe para aproveitar a estrutura de depós? Não, a gente criou não, a gente cria, a gente cria o novo e copia tudo. Copia tudo para copia tudo para começar, porque senão é porque senão ele vai começar do zero, porque assim, porque esse plano aqui ele não começa do zero, né? Ele começa com reflector do que existe hoje ali. Então, se eu começar um reposório do zero, ele não vai ter, não vai nem saber como executar. Aham. Tá, mas aí a gente vai criar um repositório do zero e vai mandar sair dele para pro para que no repó o código todo. Ah, tá. copio o código para ele e inicia o teste. Isso. Deixa aquela rodando lá, só para não atrapalhar e trabalha nesse aqui. Beleza.

**Gabriel Da Costa Alves Junior:** Clone do original,

**Aurelio Saraiva:** É.

**Gabriel Da Costa Alves Junior:** né?

  
  

### **00:47:02**

  

**Gabriel Da Costa Alves Junior:** Parte dele.

**Aurelio Saraiva:** Hã.

**Gabriel Da Costa Alves Junior:** Um clone desse que já existe hoje para não comprometer nada que esteja já sendo executado também parte delicentro. Vido.

**Aurelio Saraiva:** Sim. O clone completo. Template aí. Clone dá para fazer também, mas dá para copiar e colar. É, não é tranquilo. Beleza. Bele, não dá para usar o eh só usar o git também e aí ele copia toda a árvore de comit, tá? Ah, legal. Eh, para não perder os comit, inclusive do Mateusali, senão vai perder a história. Quem começou esse projeto? Mocelin,parabéns. Olha só, Mocelincriou o primeiro agente de catelão de collect. Olha o primeiro nunca ficou, nunca trabalhou na trib, mas foi ele.

**Samuel Cezar Da Silva Chagas:** É,

**Aurelio Saraiva:** Então aí a gente ele chora,

**Samuel Cezar Da Silva Chagas:** o Mateus vai ter que pedir o exame de DNA do Ra ali para aprovar paternidade.

**Aurelio Saraiva:** né?

**Mateus Teixeira Castro:** Eu vou eu vou vou colocar ali uma backdor ali no ali agora.

  
  

### **00:48:05**

  

**Mateus Teixeira Castro:** Já vou aproveitar que todo mundo aqui já vou colocar isso agora. Não vai copiar lá, vai deixar backdó lá. Quem criou vai tá lá, Mateus,

**Samuel Cezar Da Silva Chagas:** Ah\!

**Mateus Teixeira Castro:** vai aparecer nem uma foto assim.

**Aurelio Saraiva:** Boa,

**Mateus Teixeira Castro:** Sì.

**Aurelio Saraiva:** boa. É isso. Acho que fechamos. Fechou. E aí a gente criou um a gente criou um slack, né? Aqui uma uma um backup. E tem mais alguma coisa que a gente criou externo? Não sei. O Mateus sabe dizer talvez se tem mais alguma coisa externa além do Slack App. Não, só slack app, né? Aí só tem que depois criar o giro, né?

**Mateus Teixeira Castro:** É,

**Aurelio Saraiva:** Então aí o giro

**Mateus Teixeira Castro:** o giro eu tô usando do que o Ariel me passou. me passou aqui porque é a conta de serviço que o pessoal usa.

**Aurelio Saraiva:** é Ah, eu girei aí,

**Mateus Teixeira Castro:** Então é,

**Aurelio Saraiva:** tá?

**Mateus Teixeira Castro:** então essa conta, mas não sei se talvez talvez faria sentido, né, ter uma conta só pro pro agente aí paraa plataforma.

  
  

### **00:49:01**

  

**Aurelio Saraiva:** Aí o do jeito a gente vai trabalhar com N words ali dentro do contexto de minha ajuda. Entra numa configuração específica ali do do agente que cada um tá criando e boa. Isso é em algum momento que tiver mais maduro, uma das coisas que a gente tinha discutido era que a gente deveria ter o único o único formulário do gira pra empresa. Únic formulário. Mas esse vai demorar um pouquinho mais.

**Samuel Cezar Da Silva Chagas:** Nossa, isso aí ia ser OP.

**Aurelio Saraiva:** Porque aí sim a gente usa o sistema de classificação para delegar pro time certo, contexto certo, né? É, em vez de o time da operação, p\*\*\*, o problema de quem é? É de contract, é de collection, é de origination.

**Gabriel Da Costa Alves Junior:** Uma das formas que viabilizaram a automatização de chamados aqui foi a gente padronizar campos. Não, não dá assim, fica bem menos confiável a categorização se você só se baseia na descrição ali dos tickets e seria ótimo realmente chegar nesse ponto, mas fod

**Aurelio Saraiva:** Fechou, gente. Fechou. Valeu,

**Samuel Cezar Da Silva Chagas:** Beleza,

**Aurelio Saraiva:** hein. Valeu,

**Samuel Cezar Da Silva Chagas:** pessoal.

**Aurelio Saraiva:** galera. Até mais.

**Samuel Cezar Da Silva Chagas:** Valeu,

**Aurelio Saraiva:** Oh.

**Gabriel Da Costa Alves Junior:** Só

  
  

### **A transcrição foi encerrada após 00:50:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr