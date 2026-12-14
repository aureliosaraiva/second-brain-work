# **ð Observações**  

 ago. 5, 2026

## **Agent autonomo de manutenção**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Agent autonomo de manutenção](https://calendar.google.com/calendar/event?eid=NWNkcHFpa2Jna3BuZ3IwbHJmaTJlb251MmQgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?usp=drive_web&tab=t.3gkebapq9ot2) 

  
  

### **Resumo**

A discussão abordou problemas de arquitetura macro e a implementação estratégica de agentes autônomos para automação de repositórios.  
  
**Problemas na arquitetura macro**  
O fluxo entre as áreas comercial e formalização apresenta complexidade excessiva. Decidiu-se limitar a criação de tarefas comerciais para evitar acúmulo operacional desnecessário.  
  
**Automação via agentes autônomos**  
Agentes autônomos gerenciam backlogs, criam issues e geram pull requests. O objetivo é focar em tarefas simples de manutenção para facilitar o processo de revisão.  
  
**Otimização de ferramentas técnicas**  
A análise de dependências será centralizada no Snyk em vez de múltiplas ferramentas. A implementação de rollback automatizado visa garantir maior confiabilidade na integração de código.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Alterar versao: Atualizar o agente para utilizar a versao 1 como padrao.
  - \[Aurelio Saraiva\] Desabilitar bot: Desabilitar o Dependency Bot em todos os repositorios da empresa.
  - \[Aurelio Saraiva\] Conectar Snyk: Integrar o Snyk ao fluxo de trabalho para identificar vulnerabilidades.
  - \[Aurelio Saraiva\] Integrar Datadog: Configurar o acesso do agente ao Datadog para coletar metricas de logs de erro.
  - \[Aurelio Saraiva\] Atualizar prompts: Padronizar os prompts de configuracao em todos os repositorios.
  - \[Aurelio Saraiva\] Liberar Bedrock: Submeter pull request via Terraform para liberar acesso ao Bedrock em outros repositorios.
  - \[Aurelio Saraiva\] Conversar equipe: Conversar com o time de Catelior sobre a utilizacao do agente autonomo.
  - \[Marcelo Rodrigues (Marcelinho)\] Testar bugs JIRA: Selecionar um bug específico na plataforma e solicitar ao agente a abertura do chamado.

  
  

### **Detalhes**

  - **Preocupações com a Arquitetura Macro**: Renato Filippelli e Aurelio Saraiva discutem problemas no fluxo atual, especificamente sobre a arquitetura macro e as tarefas que transitam entre a área comercial e a formalização. Existe uma preocupação de que o processo esteja se tornando complexo demais, com "emaranhados" de tarefas, como a coleta de PDFs pelo comercial, a imputação em tarefas e a necessidade de validação pela formalização ([00:00:38](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.d8oaleeevbct)). Aurelio Saraiva concorda que a criação excessiva de tarefas de estilo comercial é problemática e deve ser evitada, salvo em casos de exceções pontuais já discutidos com a liderança ([00:01:49](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.y01h0yf2k5af)).
  - **Introdução de um Agente Autônomo para Repositórios**: Aurelio Saraiva apresenta o conceito de um agente autônomo que trabalha diariamente vasculhando repositórios em busca de melhorias, como questões de segurança, cobertura de testes e dependências desatualizadas ([00:01:49](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.y01h0yf2k5af)). O agente gera seu próprio backlog e cria \*issues\* no repositório, enquanto outros agentes refinam estratégias de resolução, executam as tarefas, criam \*pull requests\* (PRs) e revisam o conteúdo ([00:03:02](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.3bz0dsfniobt)).
  - **Processo de Revisão e Automação de Código**: Aurelio Saraiva explica que a revisão automática de código foi ajustada para focar apenas na compatibilidade entre o que é solicitado na \*issue\* e o que é implementado no \*pull request\* (PR), removendo a revisão de código mais profunda que estava se tornando complexa demais para o agente ([00:03:02](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.3bz0dsfniobt)). O processo ainda não realiza \*merge\* automático, exigindo revisão humana, embora o objetivo seja atingir esse nível de automação no futuro ([00:04:28](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.803hym6dfskz)).
  - **Desempenho e Abrangência do Agente**: O projeto está em execução há cerca de duas ou três semanas, resultando em mais de 150 PRs integrados em projetos como \*catalog overview\*, \*person\*, \*asset\* e \*toolkit\*. A intenção é expandir o uso para outros componentes, como \*long\* e \*autoact long\*, mantendo o foco em PRs pequenos e simples para facilitar a revisão ([00:04:28](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.803hym6dfskz)).
  - **Configurações de Controle e Fluxo de Trabalho**: Aurelio Saraiva detalha que o orquestrador funciona como um líder de equipe, verificando o backlog e o andamento das tarefas a cada hora. Existem guardrails configurados para evitar sobrecarga, incluindo um limite de trabalho em progresso (WIP) de três itens, um máximo de cinco \*issues\* abertas por dia e um backlog limitado a dez itens para evitar poluição ([00:07:15](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.mketudfphimv)).
  - **Limites de Execução e Prevenção de Loops**: Para evitar que a IA entre em loops infinitos ou desperdice \*tokens\*, foram configurados limites nas interações e um orçamento (\*budget\*) de 20 interações por tarefa ([00:08:31](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.aod5mc1qr5k6)). Caso o limite seja atingido, o processo é encerrado ([00:09:22](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.bhkjsf38ps7m)). O agente também pode utilizar um \*Docker Compose\* na raiz da aplicação para subir a infraestrutura necessária, como Kafka e Mongo, para rodar testes completos localmente ([00:10:34](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.v66oewa2in3d)).
  - **Qualidade e Seleção de Modelos**: A execução não é determinística, e o agente pode optar por rodar ou não os testes, sendo necessário o ajuste contínuo de \*prompts\* para garantir o cumprimento das normas de qualidade ([00:10:34](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.v66oewa2in3d)). Quanto aos modelos de linguagem utilizados, o \*Claude 3.5 Sonnet\* tem sido o mais eficaz, embora haja limitações técnicas para usar versões mais recentes em alguns ambientes ([00:11:47](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.cvqxdc33liy)).
  - **Gestão de Issues e Integração com Jira**: O agente cria \*issues\* tanto no GitHub quanto no Jira ([00:13:55](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.eyi07y2amnyl)). Existe uma regra de validação no \*pull request\* onde, se o autor for um bot, é necessário que haja um link válido para uma \*issue\* no Jira, garantindo que o trabalho esteja rastreado ([00:15:13](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.z5ic4xlzvqx3)).
  - **Apetite de Custo e Gestão de Falhas**: Aurelio Saraiva destaca que o custo de manter o agente rodando é aceitável, e a estratégia para PRs que falham ou não atingem um nível de qualidade adequado é fechar a \*branch\* e solicitar uma nova execução, em vez de investir esforço manual excessivo ([00:16:35](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.fk5ylifww5r)). Para coisas muito simples, Marcelo Rodrigues sugere usar o \*Copilot\* diretamente na \*issue\* para resolver ([00:17:54](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.r2oqn02pjoyn)).
  - **Substituição de Ferramentas de Dependências**: Há um consenso de que o \*Dependency Bot\* atual da empresa não é eficaz e gera sobreposição de trabalho com o \*Snyk\* ([00:17:54](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.r2oqn02pjoyn)). A intenção é desabilitar o \*Dependency Bot\* e consolidar as análises através do \*Snyk\*, além de integrar o \*Datadog\* para coletar métricas de erros e logs ([00:19:50](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.mhhzpy7untua)).
  - **Estratégias para Segurança e Monitoramento**: Aurelio Saraiva planeja implementar um processo de \*rollback\* automatizado no núcleo, permitindo a reversão de \*merges\* em produção caso a taxa de erro aumente após a integração de um PR, aumentando a confiança na automação ([00:19:50](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.mhhzpy7untua)). Sobre segurança, foi notado que o agente foca muito em dados sensíveis (PII) em logs, levando à sugestão de renomear essas tarefas de "Segurança" para algo focado em "Logs" ([00:21:26](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.d49u8rzgvxmq)).
  - **Gerenciamento de Prompts**: Os \*prompts\* utilizados pelo agente ficam armazenados no próprio repositório, permitindo controle e personalização específica por projeto ([00:23:17](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.i87zs7layor6)). É possível sobrescrever os \*prompts\* padrão e adicionar instruções extras por meio de arquivos de contexto, garantindo que o agente foque em necessidades específicas de cada aplicação ([00:24:09](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.7ygh3u3o70k5)).
  - **Onboarding de Repositórios e Automação**: Aurelio Saraiva explica que a instalação do agente em novos repositórios é feita automaticamente via \*action\*, que varre o repositório e configura os agentes necessários sem intervenção manual. O sistema garante que as configurações padrão sejam aplicadas e permite a atualização global de configurações de forma eficiente ([00:31:22](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.amr102cwdiv7)).
  - **Utilização de Tags e Tarefas Customizadas**: O agente utiliza \*labels\* (etiquetas) para gerenciar o fluxo de trabalho, como \*discover\* para iniciar a análise de uma \*issue\*, e \*hold\* ou \*ignore\* para evitar que o agente trabalhe em itens não desejados. É possível forçar a execução de tarefas personalizadas marcando as \*issues\* com as \*labels\* apropriadas, permitindo que a equipe delegue pequenas tarefas de manutenção para o agente ([00:34:46](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.mfc26b4ew5fw)) ([00:36:36](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.uffy9tpyamaj)).
  - **Considerações Finais e Próximos Passos**: A equipe conclui que, embora o backlog atual contenha tarefas complexas que dificultam o uso imediato do agente, a ferramenta é promissora para automações recorrentes. Aurelio Saraiva acompanhará os projetos e incentivará a equipe a testar a ferramenta em bugs menores, mantendo o foco em otimizar os fluxos de trabalho sem que isso demande tempo excessivo dos desenvolvedores ([00:38:47](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.qqcox1xffny1)) ([00:42:17](https://docs.google.com/document/d/1PvHZgT5xvSFvjXncUmDB3DYQFBzkUX67zkzcUvaRNCA/edit?ouid=108913238464406425154#heading=h.z1bjwg11vbem)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=5c7Ej_NqTm_F4nxuvCrhDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 5, 2026

## **Agent autonomo de manutenção - Transcrição**

### **00:00:38**

  

**Renato Filippelli:** Ho,

**Aurelio Saraiva:** E aí, beleza?

**Renato Filippelli:** beleza. E aí,

**Aurelio Saraiva:** Ver se o Marcelinho er

**Renato Filippelli:** a gente tava em outra quente.

**Aurelio Saraiva:** problema.

**Renato Filippelli:** Ah, não, mas definição de como a gente quer encaixar as coisas, não quebrando arquitetura, pensando em passos, não sei, cara. Tem muita coisa. Então a gente tá saindo muito da visão do da arquitetura macro. Na minha concepção,

**Aurelio Saraiva:** Que sentido?

**Renato Filippelli:** pressão assistida, tem parte de formalização que vai para comercial, aí tem o F divergente que volta paraa formalização, tem Q externo que tá com comercial também. Tá virando um emaranhado, sabe?

**Aurelio Saraiva:** Ah, mas que externo era comunalização, não era?

**Renato Filippelli:** Então, na verdade, o comercial que vai coletar do cliente PDF,

**Aurelio Saraiva:** Já

**Renato Filippelli:** vai imputar numa tarefa e depois formalização que tem que fazer o approve e validar se de fato faz sentido ou não. S,

**Aurelio Saraiva:** é, é isso. Tá um problema.

**Renato Filippelli:** eu tem refluxo em cima disso.

  
  

### **00:01:49**

  

**Renato Filippelli:** Tá indo,

**Aurelio Saraiva:** Não deveria eh é a gente não deveria ter tarefas

**Renato Filippelli:** tá perdendo a mão no meu ponto de vista.

**Aurelio Saraiva:** de comercial no estilo. Já falei isso pro pro Ronaldo lá e pro Renan já. Tipo, fizemos uma exceção ali para um caso lá específico, mas é, a gente não deve criar mais nada.

**Marcelo Rodrigues (Marcelinho):** E aí,

**Aurelio Saraiva:** E aí, gente, beleza?

**Marcelo Rodrigues (Marcelinho):** beleza?

**Aurelio Saraiva:** Eh, boa, bora falar aí. Eh, queria comentar com vocês, gente, o o bote do agente autônomo, tá? Nos últimos dias aí tem trabalhado de uma forma aí de ter um botezinho, né? Tem um um agente autônomo, né? Corrigindo. Na verdade não é não é corrigindo, tá? Mas ele diariamente, né? ele vasculha o repositório, eh, e busca oportunidades de melhorias no, no na aplicação, tá? Eh, segurança, eh, falta de cobertura de teste, eh dependência desatualizadas, né? Eh, E dá para configurar várias outras coisinhas também, tá?

  
  

### **00:03:02**

  

**Aurelio Saraiva:** Eh, o bot basicamente ele ele gera seu próprio backlog, né, que ele ele e ele vai criando isso aí em issos no próprio repositórios. O Renato morreu aí eh isso no próprio repositório, tá? E aí, né, eh a gente vai registrando todo esse esses achados aí, né? E um outro agente basicamente pega aquela aquele achado e começa a refinar para traçar uma estratégia de para resolver. E outro agente quando uma vez foi finalizado, pega aquela tarefa, executa, abre o brint e cria o PR, né, com tudo que precisa também, tá? Eh, também tem um o outro gente que faz uma revisão, tá? Eh, até então, eh, essa parte de revisão, ele tava revisando no código, coisas assim. Eh, eu tirei essa revisão dele, né, essa revisão porque ele tava perdendo a mão, tava muito difícil revisar. Então, a revisão ficou somente baseado em eh se o que tá pedindo na ISO é compatível com o que tá sendo feito no PCEC, não se se tem falha de segurança, coisas assim, né? Eh, eu tenho o projeto tá rodando já há algum tempo, já algum tempo não, tá, gente?

  
  

### **00:04:28**

  

**Aurelio Saraiva:** Eh, duas, três semanas aí, tá? Em alguns projetos e, cara, já tem mais de 150 PR já mergiados, né, criados pelo projeto, né, no catálogo overview lá em Person, em asset. Eh, eu acho que a gente meregiu alguns em no to kit também, tá? E e a ideia era expandir um pouquinho mais aí para long, né, e para autoact long e também para stre outros os outros componentes em si, né? E aí a ideia era comentar um pouquinho mais sobre esse processo aí, né? E e contar com vocês aí para ajudar a revisar, né? A gente não faz o mé automático ainda, tá? processo. Eh, por enquanto ainda ainda não temos esse recurso, né? Uma hora a gente vai ter o recurso funcionando em si, tá? Mas em princípio eh são geralmente são pers muito pequenos, tá? Com alterações que realmente deveriam ser simples para revisar, tá? T

**Marcelo Rodrigues (Marcelinho):** Não, achei, acho que é legal a ideia mesmo. É, o único receio é essa questão da cadência, né?

  
  

### **00:05:51**

  

**Marcelo Rodrigues (Marcelinho):** Só pra gente não entulhar muito, né? Ele vai parando assim o ele vai segurando o backlog. Como que funciona? M.

**Aurelio Saraiva:** Tem uma, deixa eu mostrar aqui. Deixa eu abrir

**Marcelo Rodrigues (Marcelinho):** Tipo, se tiver um feriado estendido aí,

**Aurelio Saraiva:** person.

**Marcelo Rodrigues (Marcelinho):** como é que fica a fila?

**Aurelio Saraiva:** Ó, vou voltar um pouquinho, tá? Aí, eh, existe vários workflows aqui, tá? Eles que rodam os agentes em si, tá? Em si não precisa modificar nada, tá? Que eu tenho o processo ali que toda vez que eu faço uma modificação, uma atualização ali em cima disso aqui, né, eu sincronizo novamente automaticamente. Então, se se editar qualquer coisa nesses arquivos aqui, eu vou sobreescrever. em seguida, tá? Eh, mas esses arquivos aqui são um padrão, tá? O que tem aqui é um arquivo de configuração que a gente pode configurar algumas coisas aqui, tá? Que a linguagem, né, a Chrom, né, a cada cada quanto tempo que ele vai começar a rodar o orquestrador?

  
  

### **00:07:15**

  

**Aurelio Saraiva:** O orquestrador aqui ele ele funciona como um team líder, né? Ele verifica se tem backlog, se precisa ser coisa ser sendo refinada, se precisa ser eh alguma coisa executada e ele meio que vai orquestrando todo o processo, tá? Aqui ela tá configurado como padrão a cada a cada hora, tá? Eh, deixa eu ver. Ah, tem algumas configurações aqui, né, que são budget e coisas assim, né? qual que é o custo do do L que vai rodar, né? E tem essa questão aqui de de wip, né? Ou seja, né? Eh, ele nunca vai passar de três pergos eh naquele nesse repositório, tá? Então, mesmo que passe, por exemplo, 5 dias sem vocês revisarem per, tá? Eh, ele não vai acumular 20 PR ali para vocês avançarem, né? O IP dele é três, né? Enquanto ele não dá vazão nesses três, ele não vai puxar uma próxima tarefa, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Ótimo. Acho que a gente já resolve

  
  

### **00:08:31**

  

**Aurelio Saraiva:** aqui o máximo de iso que ele vai abrir, tá? No caso eh do backlog, por exemplo, quanto que ele vai investigar? Então ele vai tentar sempre abrir no máximo cinco issos por dia,

**Marcelo Rodrigues (Marcelinho):** tudo.

**Aurelio Saraiva:** né, justamente para não poluir também o backlog. Eh, o backlog tá configurado para no máximo 20 itens, tá? Aqui tá 20, mas eu mudei para 10. Eu tenho que atualizar aqui, tá? Tá, é que tá comentado, mas o padrão tá para 10, né? Eh, 20 começou. eh ficar muito muito grande o backlock, né? E ele começou a comecei a perder uns um umas interações ali, né? Aqui o máximo de interações, né? De loop que o Aia fazendo para resolver para executar as tarefas, né? Eh, a configuração dos tá funciona bem, tá?

**Marcelo Rodrigues (Marcelinho):** Esse é o loop para tentar resolver.

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** Não

**Aurelio Saraiva:** é, não é que assim, pensa que quando você roda o cloud local,

  
  

### **00:09:22**

  

**Marcelo Rodrigues (Marcelinho):** entendi.

**Aurelio Saraiva:** né, a cada chamada na IP tool, né, eh, conta como uma interação. Então, ah, fiz um grap, uma interação,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** fiz um write, uma interação, fiz um ls, uma interação. Qualquer coisa que eu faça nesse sentido, eu conto como uma interação. Isso aqui serve para a IA não entrar em loop, né, do tipo, cara, fica ali eternamente trabalhando, né, eh, e não resolver o problema. né?

**Marcelo Rodrigues (Marcelinho):** Só queimando

**Aurelio Saraiva:** Isso é, tá queimando token, né?

**Marcelo Rodrigues (Marcelinho):** toque.

**Aurelio Saraiva:** Mas de qualquer jeito também eu tenho um budget de 20, né? Então, ou seja, um dos dois, o que chegar primeiro, ele vai ele vai matar o processo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** tá? Eh, algumas coisas de discovery aqui, né? Ou seja, o discover ele tem buscar eh itens de segurança, dependência, reflexor, testes, né? eh de o DPO aqui, né, que tá configurado para ele ler o DPO, tipo de arquivos que eh o o agente não pode modificar, tá?

  
  

### **00:10:34**

  

**Aurelio Saraiva:** Sim. Eh, que mais? O Docker Composer, tá? Da da aplicação aqui. Precisa do Docker Composer na raiz, né? especificando ali para que que ele precisa para poder rodar eh subir a infraestrutura de CAFC Mongo, database para conseguir rodar os testes completos da aplicação, tá? Local.

**Marcelo Rodrigues (Marcelinho):** O aí uma dúvida esse ó, esse essa execução ela é determinística e ela faz um processamento ali antes de mandar para Iá, tipo de trabalho ou eh sempre gerenciado com chama IA e ela avalia e depois retorna essa dos

**Aurelio Saraiva:** Eh, não é determinístico, tá? Eh, quem executar o doc composer,

**Marcelo Rodrigues (Marcelinho):** limites.

**Aurelio Saraiva:** eu vou executar, ele vai manter rodando um contêiner durante a sessão do workflow, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** só que quem executa lá o grad, coisas assim, né, é o agente, né? Tá lá,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** tem gatos de qualidade e tudo mais, né? Mas eh, se ele quiser, ele pode pular, simplesmente ele pode finalizar, executar e não rodar os testes ou rodar os testes, quebrar e ele simplesmente abre o PR.

  
  

### **00:11:47**

  

**Aurelio Saraiva:** Aí é ter que ajustar o o tem que ir ajustando o prompt, né,

**Marcelo Rodrigues (Marcelinho):** Че?

**Aurelio Saraiva:** do para poder garantir que tá respeitando a quality gate, né? Так. Ah, tem uma configuração desativada aqui, né? Eh, a review do estratégia vai ser mais alguma coisa interessante aqui, que é o máximo de refinamento que ele vai fazer, qual que é o bedrock? Eh, aqui e tá configurado um monte de modelo padrão ali, tá? Mas, por exemplo, se algum projeto, vocês quiserem mudar o modelo, tá? Eh, dá para mudar o modelo para para ver qual se o resultado é melhor, tá? Até agora o da Z foi o melhor aí que tem, tá? Eu não consigo usar o Sonet, tá? E nem o Ops, tá? Eh, o Sonet até consigo usar, mas é essa versão aqui e ela é antiga, né? Então não tem muita muita liberdade de de usar o son aqui. Não tá disponível na nossa WS, né? Eh, deixa eu ver. É isso aqui.

  
  

### **00:12:53**

  

**Aurelio Saraiva:** Aí que é o backlog que ele cria. Nossa, ficou meio estranho essa visualização aqui. Gostava da anterior. Deixa eu ver. Sim. Eh, esse aqui é o backlog. Ele vai fazendo um estagueamento correto? Tá. Pegar uma aqui. Pegar. Ó, isso aqui é um item de segurança, né? Ó, ela tá weding. Então, ou seja, na próxima vez que o sharador passar, se tiver item disponível, o IP disponível, ele vai pegar esse item e vai executar, tá? Eh, esse aqui é o plano de execução, tá? Todos os detalhes, né? Tarefa um, tarefa dois, ele tem os critérios de aceite. Tudo isso aqui foi gerado como refinamento pela própria IA, né? E aqui é o que foi encontrado inicialmente, né? Que é o problema, né? Ele pegou esse problema aqui e transformou num plano de execução. Tá? Cadê?

  
  

### **00:13:55**

  

**Aurelio Saraiva:** É aqui. Eh, deixa eu ver, deixa eu pegar uma outra, pegar um dan aqui. Eh, a ele faz alguns comentários, né? Faz falando, por exemplo, custo, desenvolvimento daquela tarefa, tá? Nossa, tarefa aqui custou 6. Eh, o número deções aqui tá 300 porque eu tinha configurado para aumentar o número deações, quantos token, qual modelo, quanto tempo durou, né? E aí ele vai fazendo, por exemplo, quanto custou a revisão. Aqui falhou porque provavelmente foi muito baixo, né? E deixa eu ver, cadê o perret aqui? Ah, tá aqui. Esse aqui é o PR. Ele abre já com os padrões também da Acreditas, tudo direitinho, tá? Eh. E basicamente tem o

**Marcelo Rodrigues (Marcelinho):** Ele cria gira isso no Ele também cria gira

**Aurelio Saraiva:** o não é só iso no GitHub,

**Marcelo Rodrigues (Marcelinho):** ou porque ele tá com

**Aurelio Saraiva:** tá? E aí tem uma eh existe uma exceção no P request

**Marcelo Rodrigues (Marcelinho):** plenend, né?

  
  

### **00:15:13**

  

**Marcelo Rodrigues (Marcelinho):** Aí como é que passa o gate?

**Aurelio Saraiva:** analyzer, tá? Se o usuário que tá criando a ISO é de um tipo bot,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** né? Eh, é do tipo, no caso, app do GitHub, eh, a gente valida se o eh o Giralink, na verdade é um, é uma ISO válida, tá? Então, tem que ter uma ISO válida para isso, tá?

**Marcelo Rodrigues (Marcelinho):** T

**Aurelio Saraiva:** Então aí a aí já tem a marcação aqui.

**Marcelo Rodrigues (Marcelinho):** bom.

**Aurelio Saraiva:** Quando fecha quando esse pé remergeado aqui, automaticamente encerra a iso. E aí, deixa eu ver. É, tem todo o processo aqui. Esse aqui quebrou, deu ruim. Preciso ver o que que falou no meu prompt, mas não sei. Eh, acho que é isso em si, tá?

**Renato Filippelli:** Qual o apetite que a gente tá para testar de fato?

**Aurelio Saraiva:** Renato.

**Renato Filippelli:** ou se vale a gente faziar, por exemplo, não sei se pelo que entendi é possível, mas sei lá, abrir issues e a gente priorizar alguma issue para ir pra frente ou se a gente pode ligar no no autoacto por exemplo, sem se preocupar com o custo.

  
  

### **00:16:35**

  

**Aurelio Saraiva:** Eh, não pode ligar sem se preocupar com custo, tá? Eh, pode se preocupar, sem se preocupar com o custo. O que dá para fazer é controlar eh que tipo de itens, por exemplo, você gostaria de de habilitar aqui, tá? Aqui, onde é que tá? Eh, aqui são as tarefas que ele tá priorizando, né? Permissão para executar automaticamente, tá? Então, tarefas, por exemplo, de teste, ele não executa automaticamente, né? Ou eu poderia botar aqui só para executar testes, né? E eu não quero que ele execute tarefas de bug, ou seja, ele só vai abrir a a só vai abrir a ISO, né? E vai depender de alguém eh marcar aquela ISO para poder ser executada, tá? Dá para configurar, tá? Mas eh o nosso apetite de custo eh tá bem alto, tá? Então daria para manter ligado tranquilamente, tá? Inclusive, inclusive alguns cenários, tá? Às vezes é melhor eh é melhor fechar. Por exemplo, seu PR quebrou, sabe, cara? Teste.

  
  

### **00:17:54**

  

**Aurelio Saraiva:** Ele não chegou num per decente ali, né? É, às vezes é melhor fechar a branch que eh deletar a branch e mandar executar novamente do que eh o esforço de fazer alguma coisa,

**Marcelo Rodrigues (Marcelinho):** Happ.

**Aurelio Saraiva:** tá? O que tenho feito, o que eu tenho feito com alguma algumas coisas que são pequeninas, são coisas bestas, né? Eu acabo pedir eu acabo mandando comando pro copilot na própria is para ele resolver. Se for coisa muito simples, eu deixo copilot resolver e ele resolve e depois eu volto ali e dou, né? por coisas grandes, cara, nem vale a pena. Fecha e manda executar novamente, né? Volta para fila. E aí, e assim e a ideia é evoluir para coletar coletar eh itens a ser desenvolvido, né? A partir do data doog também e a partir do Srap, tá? Então a aqui a gente tem o eu eu coloquei o DP da Bot, né? que ele eh analisa lá as dependências lá para criar isso automaticamente. Eh, mas muito provavelmente a gente vai desabilitar o DP na BOS da empresa inteira, tá?

  
  

### **00:19:06**

  

**Aurelio Saraiva:** Verdade é que ninguém usa,

**Marcelo Rodrigues (Marcelinho):** É, então ele tá muito fraquinho,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** né? Eu vi muita coisa ali que sugeriu

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** que

**Aurelio Saraiva:** tem bastante gente que usa também, Renato, mas assim, mas é muito pouco, sabe? o esforço de manter.

**Marcelo Rodrigues (Marcelinho):** é porque ele não consegue fazer nada.

**Aurelio Saraiva:** E aí alguém é porque ele não

**Marcelo Rodrigues (Marcelinho):** Aí tem que ficar @copilot corrige aí. Aí não adianta.

**Aurelio Saraiva:** roda os testes, ele só vai lá, faz as mudanças do DIF e eu te vira aí agora se isso quebra ou não quebra, né? E aí eh esse processo de eu colocar aqui, tá? Ele resolveu de certa forma,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Aurelio Saraiva:** tá? Ou seja, eu não abro iso automaticamente, eu vou lá, pego um item, crio uma ISO, ele faz o discover, ele implementa e de certa forma ele resolve, tá? O ponto é que o DP na bot acaba se sobrepondo ao sem grap, né?

  
  

### **00:19:50**

  

**Aurelio Saraiva:** E o pessoal quer desabilitar ele porque não vale a pena, né? Eu vou ter duas bases de dados, né? Com a lista de vulnerabilidades que eu preciso resolver. Então eu vou muito provavelmente vou desligar o TP na Bost e conectar o Srap aqui, né? E devo conectar o datadog também para coletar métricas de logs de erro, tá? Eh, então se eu pego o log de erro ali assim, eu posso abrir uma iso já com um problema, ele investiga eh como que ele deveria resolver e depois manda isso para um agente eh resolver o problema.

**Marcelo Rodrigues (Marcelinho):** Esse é um bom ponto, né? Ele não faz nenhuma análise no data Dog durante um tempo depois que ele faz deploy,

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** isso aí então a gente a gente não consegue ainda, né? Eh, o que eu tô tentando ver com Rafa ali, Fish, né? Eh, é a gente ter algum pelo menos um processo de RBEC automatizado no no núcleo, né? Ou seja, eh, permite com que eu faço merge de algo de alguma produção sem que eu precise me preocupar tanto em ficar acompanhando, que eu sei que se aumentar x% a taxa de erro por causa daquele PR que acabou de gerar um problema, né, ele faz o hback automaticamente, né, e me alerta, coisas assim, né, isso aumenta um pouco mais a segurança, eh, de eu confiar mais no code review, às vezes da das ferramentas, né, eh, sem que eu tenha que parar muito tempo para analisar o código,

  
  

### **00:21:26**

  

**Aurelio Saraiva:** né, fazer o MG e ainda ficar acompanhando Endo per no data dog para ver se nada quebrou. É uma bosta.

**Marcelo Rodrigues (Marcelinho):** Pois é, o que gasta mais tempo é isso, né? Verdade acompanhar P.

**Aurelio Saraiva:** É assim, alguma algumas tarefas aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Boa.

**Aurelio Saraiva:** Eu acabo nem acompanhando, tá? Por exemplo, atualização de dependência dificilmente, tá?

**Marcelo Rodrigues (Marcelinho):** É meio tudo ou nada,

**Aurelio Saraiva:** Eh, é assim, se a aplicação não buildou,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** tá rodando, rodou todos os testes ali, cara, a probabilidade de ter alguma coisa em produção é baixa, sabe? Não é impossível,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** mas é baixo. Eh, cobertura de teste, cara, ele ele criou teste que tava faltando. Ah, cara, manda e f\*\*\*-se, né? É só teste,

**Marcelo Rodrigues (Marcelinho):** É só teste ou doc.

**Aurelio Saraiva:** né? Eh, o que acaba o que acaba gerando um pouco mais de

  
  

### **00:22:10**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Aurelio Saraiva:** eh de necessidade de acompanhamento é segurança e refactor, né? Aí aí depende mais,

**Marcelo Rodrigues (Marcelinho):** Mum.

**Aurelio Saraiva:** né? Refect ele acaba removendo o código duplicado, ele faz asas otimizações, né? E na parte de segurança, ele ele acaba pegando muito item voltado a a dados PII, tá? Eh, vazamento de datos pa em log, em quer string e coisas assim, né? Eh, talvez esteja falha do meu prompt lá, por isso que tá pegando isso. Eh, talvez eu deveria até renomear de security para logs pii só.

**Marcelo Rodrigues (Marcelinho):** É isso. Verdade. É,

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** mas não deixa de ser um ponto,

**Aurelio Saraiva:** e focar, é, e aí focar e e focar um um tipo de tarefa somente em logs,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** né? análise de logs de eh e deixar o security por 100 grap detectar, né? É, eu não sei o quanto que a LLM vai ser boa o suficiente para analisar o código em busca de falha de segurança.

  
  

### **00:23:17**

  

**Aurelio Saraiva:** Eh, claro, dá para fazer isso, mas eh talvez eu precise dos modelos muito mais sofisticados.

**Marcelo Rodrigues (Marcelinho):** É, e o harness, né, tem todo um harness ali, né, com os pronto certo já.

**Aurelio Saraiva:** Sim, sim. Ele já tá preparado para

**Marcelo Rodrigues (Marcelinho):** Uhum. Ele é focado, né? Especialista naquilo.

**Aurelio Saraiva:** isso.

**Marcelo Rodrigues (Marcelinho):** Muito bom. O os prompts ficam aonde? Como que funciona? É um prompt fixo a cada interação,

**Aurelio Saraiva:** É, é um prompt fixo,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** tá? Isso fica no próprio projeto. Isso não fica na Deixa eu ver. Deixa eu abrir aqui rapidinho. Ah, se você abrir o o os coisos aqui, tá? Eles não tem nada, tá? Não tem nada do prompt, tá? É tudo workflow compartilhado, tá? Então, eh,

**Marcelo Rodrigues (Marcelinho):** Угуm.

  
  

### **00:24:09**

  

**Aurelio Saraiva:** tá tudo no próprio repositório, tá? Eh, aí tem aqui e tá, os propos estão aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Ele é mais controlado,

**Aurelio Saraiva:** Isso. Tá aqui os prompt,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** tá? Então, prompt de de scan, de dependência, né? Eh, tá aqui, né? Pode ter melhorado bastante ainda. Ref, né?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Mas é legal ficar mais controlado,

**Aurelio Saraiva:** Os prompres estão isso, mas dá para sobrescrever,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** tá? Eh, porque assim, dependendo do projeto, cara, eu quero que foque em coisas muito específicas, tá?

**Marcelo Rodrigues (Marcelinho):** Alô.

**Aurelio Saraiva:** Então você consegue sobrescrever eh alguns prompt aqui,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** tá? Eh, tem configuração para isso no repositório, tá? E aí, cara? Deixa eu pegar lá, Pers.

  
  

### **00:25:19**

  

**Aurelio Saraiva:** Eh, gente. Ah, acho que é esse aqui. Eh, eu tenho um específico de segurança. Hã, por isso que ele tá falando com algumas coisas que eu tô comando. Eu tô corrigindo algumas coisas no prompt original lá e ele tá falhando porque eu deixei aqui o prompt, né? Não tô atualizando, né? sobrecrevi o prompt, né? Então assim, aí eu tenho aqui o prompt de segurança, tá? E eu poderia criar um outro prompt aqui só de testes automatizados ou de factory, coisas assim. E ele vai carregar isso aqui especificamente para aquele repositório, tá? Então, se você quiser, por exemplo, focar em segurança em coisas muito específicas, você deixa o prompt aqui, né? E ele vai gerar o backlog com base nesse nesse prompt que você criar, tá? A a basicamente é só criar os arquivos aqui com a mesma nomenclatura lá, tá? Ele vai pegar. E existe também esse engit context aqui, tá? Que é um outro property, tá? Se você quiser eh utilizar para passar instruções adicionais pro agente, tá?

  
  

### **00:26:35**

  

**Aurelio Saraiva:** Então você pode usar esse prompt aqui para passar instruções adicionais aí que você queira pro pro agente aqui. E aqui a gente usa o eh o openh hands, tá? Como como executor, né? E é basicamente executor via bedrock, tá? Eh, ele carrega, tá, tudo que ele precisa aqui Eh, do eng, do cloud, tudo que tá em aqui, assim, tá? Ele carrega como contexto na memória. Só que o que acontece, né? Esse esse cloud aqui, eles estão muito, eles estão muito otimizados para pessoas humanas e às vezes eu preciso passar algumas instruções que é o processo autônomo, né? Que aí eu passo por aqui e eu passo algumas instruções especificamente, tá? Eh, aqui não tem nada muito específico não, tá? Eu acabei criar para testar, tá? Eu vou até remover isso aqui depois. Talvez seja por isso que tá causando problema na qualidade do do código que tá sendo criado, tá? Mas assim, dá para só para escrever os prompts que ali também, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, aí fica na config lá que para apontar onde fica ou ele que é um diretório

  
  

### **00:27:50**

  

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** padrão.

**Aurelio Saraiva:** não, já tem diretório padrão já.

**Marcelo Rodrigues (Marcelinho):** Como é tela?

**Aurelio Saraiva:** Tá. Então, quando ele roda o agente, ele verifica se existe os arquivos, né, num diretório específico. Se existir, ele utiliza. Se não existir, não, ele ignora. Ele usa o

**Marcelo Rodrigues (Marcelinho):** B

**Aurelio Saraiva:** padrão.

**Marcelo Rodrigues (Marcelinho):** muito legal mesmo. Acho que vai ajudar um monte de coisa mesmo aí para mudar.

**Aurelio Saraiva:** É, aí o que vocês podem fazer é tentar fazer alguns ajustes do tipo, é, cara, ficar ajustando coisas de manutenção do dia a dia, que não vale a pena vocês gastarem muito tempo, né? Como por exemplo, o Marcelin tava falando ali de logs, né, com para revisar, né,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Aurelio Saraiva:** cara, eh, vale a pena ajustar um prompt, poder gerar backlock sozinho, resolver isso, né, e chegar de manhã, abrir o PR, né, abrir o GitHub e apenas revisar o que o que existe ali, né, revisar

**Marcelo Rodrigues (Marcelinho):** Sim. É porque eu tô lá no o time de foundation puxou, né, o a guilda de habilidade, aí eu tô participando lá,

  
  

### **00:29:00**

  

**Aurelio Saraiva:** Ah,

**Marcelo Rodrigues (Marcelinho):** né, aí tô com aquele papel rotativo, né, de eh de champion, né, do servility champion. Aí eles colocaram lá esses itens, né? Eu só copiei o prompt lá, dei um print do slide deles lá na hora do voo, coloquei aqui no cloud e falei: "Cara, avalie os prompt". Eu já tenho aquele bar spad system.

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** minha minha skill aqui que lista quais são todos os nossos repos. Aí ele fez essa análise.

**Aurelio Saraiva:** em busca do do das falhas de

**Marcelo Rodrigues (Marcelinho):** Isso em busca da Sop.

**Aurelio Saraiva:** loges.

**Marcelo Rodrigues (Marcelinho):** Cara, foi um pr desse tamanho assim, só foi pequeno assim. Ah, verifica tal e tá aqui o print.

**Aurelio Saraiva:** Vale a pena pegar esse prompt e atualizar aqui no reposo como padrão.

**Marcelo Rodrigues (Marcelinho):** É, então, e o do CRD a mesma coisa. também fiz isso. E aí do CRD eu coloquei lá também O, na verdade que o print foi só do do CRD porque eles mostraram um slide, né?

  
  

### **00:30:03**

  

**Marcelo Rodrigues (Marcelinho):** Só que tem o print ali, ele extraiu todos os dados do e fez sozinho. Mas dá para otimizar esse prompt aí para fazer recorrente, né, em texto. Qual que é o diretório dele para colocar então, né, para E ele tá habilitado só em porções, né, do nosso

**Aurelio Saraiva:** Eh, eu eu habilitei já no em dois projetos já,

**Marcelo Rodrigues (Marcelinho):** aqui.

**Aurelio Saraiva:** é que eu tenho que liberar algumas permissões para usar eh o bedrock usar em alguns repositórios, né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** Aí os que eu tinha liberado era só o do eh era só o do Long queixo e

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** autoex long, né? Eu tive que tenho que cadastrar outro repositório lá. Tô abrindo PR para lá do Terraform para liberar o bedrock pros outros repositórios, né? Não liberar para todos os repositórios, né? Eh, mas deixa eu ver os repositórios que são scripts. Não, esse não. Ó, atualmente esses repositórios aqui que estão configurados, tá?

  
  

### **00:31:22**

  

**Aurelio Saraiva:** Eu configurei agora a pouco esses três repositórios, tá? Eh, o que que eu faço aqui, né? Eu tenho uma action aqui, né, que é toda vez que eu faço uma atualização, eu posso executar aqui, né, e ele varre tudo que tá lá no repositório e atualiza todos os agentes que estão em repositório, né? Por exemplo, se eu fiz alguma correção, né, ou vamos supor, ah, vou remover o DP da bot, né, posso vir aqui executar, ele vai, ele varre todos os repositórios e garante que tá atualizado, né? ou eu coloco um repositório novo aqui, né? Eh, e ele instala a a as dependências, né? E adiciona na lista de dependência já do projeto. E aí dá para usar a V1 ou a M, né? Eh, pro padrão acho que tá todo mundo utilizando a mim, tá? Mas eu acho que eu vou mudar ali para V1, senão os testes que eu vou fazer vai quebrar vocês de vez em quando, tá? Eh, e aí manter a a V1 como ponto de partida, né? Mas assim, não precisa instalar nada manualmente no repositório, tá?

  
  

### **00:32:30**

  

**Aurelio Saraiva:** Aqui eu consigo instalar automaticamente

**Marcelo Rodrigues (Marcelinho):** Muito bom. Isso é ótimo. Ele já faz todo o setup também inicial, né? Então,

**Aurelio Saraiva:** já faz o setup e usa as configurações padrões já também, né?

**Marcelo Rodrigues (Marcelinho):** muito

**Aurelio Saraiva:** Deixa eu ver aqui.

**Marcelo Rodrigues (Marcelinho):** bom.

**Aurelio Saraiva:** Hum.

**Marcelo Rodrigues (Marcelinho):** Что?

**Aurelio Saraiva:** L application aqui já coloquei. Ó, já tá tudo aqui já no aplication. Faz 51 minutos que eu coloquei isso. E aí, deixa eu ver. É, ele ainda não executou. Daqui a pouco dá mais uma uns 15 minutos aí ele vai executar paraa primeira vídeo e vou começar a encher o backlog.

**Marcelo Rodrigues (Marcelinho):** Show muito bom.

**Aurelio Saraiva:** É, e dá para mandar executar manualmente também, tá?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** Quando precisar. Eh, ah, tem outras coisas aqui, né? Ele faz auto review também, faz review de réplica também de outros botes.

  
  

### **00:33:39**

  

**Aurelio Saraiva:** Então, se você comentar ali coisas assim, não, se você comentar, acho que ele não tá, mas se ele pegar review do Copilot e outros botes de revisão, né, ele pega o review e aplica essas alterações também, tá?

**Marcelo Rodrigues (Marcelinho):** É isso. É legal que às vezes tem um PR lá falando alguma coisa e dá

**Aurelio Saraiva:** É, tem bastante coisa para melhorar aqui,

**Marcelo Rodrigues (Marcelinho):** pega.

**Aurelio Saraiva:** mas já tá para já funciona legal já.

**Marcelo Rodrigues (Marcelinho):** Sim, jornal. Ótimo, cara. Muito bom. testar aí essa as coisas evoluindo aos poucos. E se tem tem alguma coisa lá do time de AI Factory também que tava vendo isso ou é uma

**Aurelio Saraiva:** Een

**Marcelo Rodrigues (Marcelinho):** coisa independente assim?

**Aurelio Saraiva:** não, eles estão vendo a parte de code review, né? Eh,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** a parte quando viu muito provavelmente eh eh a gente deve eu eu vou fazer uma conversa com o time de catelior, né, para que eles possam utilizar esse mesmo agente aqui para fazer as coisas relacionadas a Catóol também, né?

  
  

### **00:34:46**

  

**Aurelio Saraiva:** Então tem muita coisa que eles acham em tickets lá, né? Ah, resolver bug tal, resolver XPTO aqui, né? Eh, basta eles criar uma integração para abrir uma iso, né? Eh, abrir uma iso, automaticamente o a gente já vai refinar e vou executar, né?

**Marcelo Rodrigues (Marcelinho):** Nossa, muito bom isso.

**Aurelio Saraiva:** É sempre baseado em isso, né? Só abrir uma eixo com as tag correta, ele vai ele vai atribuir corretamente, né?

**Marcelo Rodrigues (Marcelinho):** Olha

**Aurelio Saraiva:** Aí dá para ter várias fontes de dados, né? Dá até eh eh funciona até mesmo se p\*\*\*, eu mesmo queria uma uma iso ali aleatória sobre alguma coisa que eu quero eh que eu preciso fazer, sabe? Eh, marquei a tag do agente, ele mesmo vai refinar, ele mesmo vai executar, tá? Então, se vocês também têm backlogs de coisas para fazer, tá? Coisas assim que são pequenas que vocês não tão ali, mas não teve tempo, né? Se vocês escreverem só uma uma pequena descrição do do problema e passar algum algumas exemplos na isso, né, e automaticamente ele vai pegar para refinar e vai executar para vocês, tá?

  
  

### **00:35:55**

  

**Marcelo Rodrigues (Marcelinho):** Bem legal, hein? Essa tag aí. Tá, tem Ela já tem criada no repositório

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** lá.

**Aurelio Saraiva:** na primeira execução ele vai criar essas tag, tá?

**Marcelo Rodrigues (Marcelinho):** Alô. Uhum.

**Aurelio Saraiva:** Deixa eu ver aqui.

**Marcelo Rodrigues (Marcelinho):** Então lá na lata ele já criou ainda.

**Aurelio Saraiva:** Eh, não, ele não criou porque não executou ainda,

**Marcelo Rodrigues (Marcelinho):** Ah, não. Ainda não.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, tá. Ele tava pendente, é verdade.

**Aurelio Saraiva:** É, ainda não executou, né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** Mas person já tem já.

**Marcelo Rodrigues (Marcelinho):** Que é no primeiro PR que ele abri, né? aqui

**Aurelio Saraiva:** É, não é no nem no primeiro PR, tá?

**Marcelo Rodrigues (Marcelinho):** criando.

**Aurelio Saraiva:** Na primeira execução dele, a primeira coisa que ele faz é garantir que o o projeto está com todas as tags sincronizadas, né? Todas as letras,

  
  

### **00:36:36**

  

**Marcelo Rodrigues (Marcelinho):** Ah.

**Aurelio Saraiva:** né, cara? A a label é essa aqui,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** ó. Aí a gente essas daqui, tá? Então se vocês aqui tá meio duplicado,

**Marcelo Rodrigues (Marcelinho):** M.

**Aurelio Saraiva:** tá? Mas essa aqui, tá? Engit eh stage discover. Por exemplo, se pegar criar uma iso, né, e marcar ela como discovery aqui, eh, o agente de refinamento vai pegar ela e vai analisar o código, analisar o que você tá pedindo ali e vai sobrescrever a isa, né, com todo o plano de execução, com todo o plano de execução. Aí ele vai marcar ela como widing e aí ela na próxima passada do agente ele vai, se tiver slot disponível, né, ele vai ele vai pegar, tá? Se é uma tarefa urgente, tá? Porque assim, a a ordem de execução é pelo número da ISO, ou seja, isos mais antigas, né? Tem gente entrar primeiro no processo. Mas se for prioridade, né? Se eu não me engano, eu tinha criado aqui, ó.

  
  

### **00:37:46**

  

**Aurelio Saraiva:** A gente priority high, eu vou botar esse aqui. Ele passa na frente da das priorizações ali também,

**Marcelo Rodrigues (Marcelinho):** А вот tentar

**Aurelio Saraiva:** tá? Deixa eu ver. Eh, eu acho que é isso, tá? Ah, e às vezes, né? Eh, às vezes os agentes também eh de descover começa a buscar coisas que são cara, ele encontrou um negócio que não vale a pena, não quero que ele trabalhe naquele, né? Aí você pode marcar também a ISO como hold ignory, né? E ele mantém isso na memória. Na próxima vez que ele fazer fizer o descover de novas tarefas, né? Eh, tarefas dentro daquele contexto que você ignorou, né? Eh, ele não vai reabrir novamente, né? Porque o que acontece, né? Eh, ele vai lá fazer o descobre. Aí eu não gostei daquela tarefa ali p\*\*\*, eu não quero que você mexe com isso aqui, tá errado, né? Aí eu fecho a iso e na próxima passagem ele vai lá e pega esse novo.

  
  

### **00:38:47**

  

**Marcelo Rodrigues (Marcelinho):** Pega de novo, cara. É que não depende da bote lá querendo upar o spring 4, cara. A gente não pode. Toda vez ele volta lá. Speć

**Aurelio Saraiva:** Não é isso?

**Marcelo Rodrigues (Marcelinho):** Boa, cara. Muito

**Aurelio Saraiva:** E aí, Renato, dúvidas fazer os testes assim,

**Marcelo Rodrigues (Marcelinho):** bom.

**Renato Filippelli:** Vamos.

**Aurelio Saraiva:** mas não não precisa assim, gente, não precisa gastar muito tempo do do tempo de vocês, não, tá? assim, se tiver quebrando alguma coisa, eh, não é para parar para investigar muita coisa, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** M.

**Aurelio Saraiva:** eu de qualquer forma eu vou estar acompanhando todos os projetos aqui para acompanhar o que que tá rolando também, tá? Mas aí se no dia a dia vocês tiverem sugestões, é, melhoria de fluxo, cara, eh, vocês podem abrir um PR lá no projeto ou você pode falar comigo aí, a gente abre o PR também já.

**Marcelo Rodrigues (Marcelinho):** B Agent Stovery aqui.

**Aurelio Saraiva:** Ah, é, ainda não executou nada aqui.

  
  

### **00:40:17**

  

**Aurelio Saraiva:** É, inclusive seis que estão aqui, sabe? Não fui eu que criei esses negócios ainda. Eh, tipo, se eu marcar, se eu vir aqui e marcar elas com aquela tag lá, né, com aquela label, ele vai pegar isso aqui, já vai refinar e vai tentar executar. Nem sei se esse negócio ainda é relevante,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** tá? Começar.

**Marcelo Rodrigues (Marcelinho):** É, então por isso que eu não tenho essa tag aqui para saber desse porque eu acho que tem iso

**Aurelio Saraiva:** É assim, o que é o que dá o que dá para fazer também às vezes é eu já fiz em alguns testes, tá, Renato Marcelin? Eh, via Cláud, né? Às vezes dentro do projeto eu vou ali e falo para ele fazer uma análise, né, por exemplo, dos logí, tá, cara? para eh você pode falar o seguinte pro cloud, olha, para cada para cada item que você encontrou de problema de log, abre uma iso com todo o contexto necessário ali e já marque a tag XPTO ali, né? Teoricamente deveria eh começar a executar depois com para você no dia a dia, tá?

  
  

### **00:41:24**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** É assim, tem tem várias formas de de gerar backlog,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Aurelio Saraiva:** tá? Ele pode gerar backlock sozinho, mas também você pode gerar o próprio backlock dele. O que não funciona aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** Eh, feature, tá? Eh, não é, não é que não funciona, tá? Eh, se você pedir para ele criar um end point ali, provavelmente vai funcionar,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Aurelio Saraiva:** né? Coisas simples, mas prompt não estão tão refinados para poder criar features ainda, né? Então é o, sei lá, se quiser testar, pode testar, mas eu acho que o, talvez o resultado seja ruim ainda. Ainda tá, não é, não é, ainda não tá workflow não tá muito bom ainda na minha opinião, para pegar uma tarefa do gira, né? Poderia mais paraa frente pegar tranquilamente, né?

**Marcelo Rodrigues (Marcelinho):** M.

**Aurelio Saraiva:** Eu poderia talvez marcar uma tarefa do jeito lá com uma lebo específica, né? Uma coluna específica e automaticamente entrar num processo de issue aqui, né?

  
  

### **00:42:17**

  

**Aurelio Saraiva:** E e executar depois, né? Mas eu acho que esse é um próximo passo. Eu acho que a gente precisa garantir que nesse momento, né, cada vez que o agente descubra uma tarefa, abra um PR, ele sempre abra o PR na com a melhor qualidade possível para eu só revisar, né, se eu tenho que pedir pro compadre de fazer um fix, se ele quebrou um teste ou eu tenho tive que intervir manualmente muitas vezes, né? Eh, não tá bom. assim, a gente eh a ideia é tirar o fator humano do de do processo aqui, né, que no máximo eu tenho alguém revisando, fazendo a prova, beleza, passa, passa, passa, passa, né? E aí em algum outro momento, é para tarefas desse tipo aqui, né, a gente pode deixar para ele mandar automaticamente se eu tiver o hback automático lá.

**Marcelo Rodrigues (Marcelinho):** Uhum. Sim. É, eu tava dando uma olhada aqui no no que a gente tem de back log, mas não dá não. Eles são muito complexos.

**Aurelio Saraiva:** Não é assim,

**Marcelo Rodrigues (Marcelinho):** Foi muita linda discussão aqui, realmente.

**Aurelio Saraiva:** se quiser testar bugs, né, por exemplo, pegar algum bug específico, né, você pode pegar lá a descrição do bug da do gira, né, abrir uma e mandar abrir aqui,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** né? Eh, você assim, não, você não vai gastar muito tempo.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** Você vai pegar alguma coisa que não tá paralizada, jogar lá, ele vai executar. Depois você vê o

**Marcelo Rodrigues (Marcelinho):** Uhum. Ah, sim. É,

**Aurelio Saraiva:** resultado.

**Marcelo Rodrigues (Marcelinho):** mas eu quer achar algo mais direcionado que as tret o que a gente tem aqui no backlog é só treta cabulosa, cara. A gente colocou de limitação aqui, cara. Cada um pior que o outro.

**Aurelio Saraiva:** Beleza, gente. É isso,

**Marcelo Rodrigues (Marcelinho):** Chou muito

**Aurelio Saraiva:** tá? Eu vou acompanhando ali,

**Marcelo Rodrigues (Marcelinho):** bom.

**Aurelio Saraiva:** tá? Mas no dia a dia, eh, a gente vai se conversando.

**Marcelo Rodrigues (Marcelinho):** Fechou combinado. Valeu, pessoal. Até mais.

**Aurelio Saraiva:** Ho.

  
  

### **A transcrição foi encerrada após 00:44:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr