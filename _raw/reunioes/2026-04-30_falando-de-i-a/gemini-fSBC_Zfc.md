# ð Observações  

 abr. 30, 2026

## Falando de I.A.

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Falando de I.A.](https://calendar.google.com/calendar/event?eid=N2FudGtrbHB0dTM1aG81dHV1aGZqNzhxN2ogaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) [Notes - Falando de I.A.](https://docs.google.com/document/d/1NzZlxkW2x8OBva-fMX4RPKozDC4uYr6L27YYHQ5ow3o/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?usp=drive_web&tab=t.6sf94844io6) 

  
  

### Resumo

Reunião focada na engenharia de IA aplicada para otimização de desenvolvimento de software e automação de processos.  
  
**Fundamentos de Engenharia IA**  
A equipe definiu categorias de IA como Prompt, Context e Agent Engineering. O foco principal foi a implementação de RAG para gerenciar contextos e evitar inchaço.  
  
**Automação e Skills**  
Demonstraram o uso de skills personalizadas para automação de commits e criação de pull requests. A principal decisão foi adotar a estruturação de conhecimentos em Obsidian versionado via Git.

  
  

### Próximas etapas

  - \[Henrique Luiz Sousa\] Ajustar Recorrência: Ajustar recorrência da agenda para 2 ou 3 semanas.
  - \[Luiz Morais\] Compartilhar Conteúdo: Compartilhar conteúdo do curso de engenharia de prompt.
  - \[Luiz Morais\] Compartilhar Apresentação: Deixar apresentação disponível nos canais da equipe.

  
  

### Detalhes

  - **Introdução e Abertura da Reunião**: A reunião começou com saudações entre os participantes, incluindo Gustavo Akira Uekita, Henrique Luiz Sousa, Samuel Cezar Da Silva Chagas, Maicon Barbosa Fiuza, Luiz Morais e Gabriel Da Costa Alves Junior. Foi estabelecido um tempo de tolerância de cinco minutos para a entrada de participantes ([00:00:00](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.kvepqeejrdfa)).
  - **Discussão Informal sobre Inteligência Artificial (IA)**: Luiz Morais iniciou uma conversa informal sobre um vídeo relacionado ao trabalho com IA, notando que as IAs estão se tornando cada vez mais avançadas, especialmente em comparação com o ano anterior. Henrique Luiz Sousa e Luiz Morais comentaram sobre o avanço das IAs, destacando que as atuais revisam "o pensamento da gente" ([00:01:13](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.yh8s73dpswhb)).
  - **Conversa sobre Café Gourmet e Viagens**: Guilherme Malinski juntou-se à conversa, mencionando que começou a comprar cafés gourmet de melhor qualidade. Seguiu-se uma breve discussão sobre as diferenças regionais no acesso a produtos e o desenvolvimento de São Paulo em comparação com outras cidades, como São Roque ([00:02:43](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.m17e13uyhu3t)).
  - **Diálogo sobre a Estrada do Vinho em São Roque**: Guilherme Malinski e Henrique Luiz Sousa discutiram suas experiências na Estrada do Vinho em São Roque ([00:03:27](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.waaxqmn9987u)). Henrique Luiz Sousa comentou que visitou a área cerca de dez vezes, geralmente ao visitar seu sogro que mora lá, passando por vinícolas como a Gois e a Frank ([00:04:22](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.eu9fhnvrutxe)).
  - **Definição de Agenda e Objetivos de Compartilhamento de Conhecimento**: Henrique Luiz Sousa iniciou a agenda, agradecendo a presença de todos e propondo que o encontro seja um momento para compartilhar conhecimento sobre o uso de IA no dia a dia ([00:05:16](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.468hjxdeabmd)). Ele sugeriu que a frequência do encontro seja ajustada para a cada duas ou três semanas, incentivando a todos a trazerem novos temas e casos de uso de IA ([00:06:35](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.t0ijeypmjr2p)).
  - **Categorias Fundamentais da Engenharia de IA Aplicada**: Luiz Morais compartilhou conhecimentos sobre engenharia de IA aplicada ao desenvolvimento de software, compilando técnicas em quatro categorias principais: Fundamentos de LLM, Prompt Engineering, Context Engineering e Agent Engineering, além do conceito de Harness ([00:06:35](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.t0ijeypmjr2p)). Ele explicou que essas categorias formam a espinha dorsal do tema, abordando como estruturar instruções e contexto (Prompt Engineering) e como adicionar contexto para melhorar a precisão (Context Engineering) ([00:08:28](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.duwdlrnkf7yk)).
  - **Conceitos Fundamentais de LLM e Limitações de Contexto**: Luiz Morais destacou a importância de entender a morfologia do token (como peças de Lego), o Self-Attention (atribuindo peso aos tokens) e o Transformer (comparando os pesos para entender textos longos) para tirar proveito de recursos avançados ([00:10:04](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.7tyg9ewsvx06)). Ele também abordou as limitações do contexto, como o \`context window limit\` e problemas como o \`context overflow\`, que podem levar à perda de informações ([00:14:08](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.6f86dmek0fd7)).
  - **Estratégias de Context Engineering e Base de Conhecimento Local**: Foram discutidas estratégias de Context Engineering para mitigar problemas como \`noise injection\` e \`context drift\` ([00:20:06](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.ibodtfkjcvks)). Luiz Morais enfatizou as vantagens de criar uma base de conhecimento local para injetar conhecimento nos modelos de forma estratégica e persistente, permitindo o compartilhamento entre sessões e agentes diferentes ([00:23:34](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.m4jap3vwuprp)).
  - **Demonstração da Estrutura de Base de Conhecimento (RAG) e Fluxos**: Luiz Morais demonstrou uma estrutura de Retrieval-Augmented Generation (RAG) usando Obsidian, Python, banco vetorial e um Retriever para a recuperação de informações ([00:25:13](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.lhvj8f7blq9m)). Ele explicou o fluxo de ingestão de conhecimento (indexação e criação de chunks) e o fluxo de recuperação, onde o LLM usa o \`top K\` para buscar de forma eficiente, evitando o inchaço do contexto ([00:26:41](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.x0zr8hymlzr5)) ([00:37:06](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.z7jkwiqfkzmz)).
  - **Aplicações de Agent Engineering e Padrões de Agentes**: Luiz Morais introduziu o Agent Engineering, destacando que ele permite um nível maior de automação e coordenação de ferramentas, especialmente usando o paralelismo ([00:39:14](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.kuh6kbuzacc2)). Ele apresentou o \`SOP Agent\` (Standard Operation Procedure), especializado em procedimentos operacionais padrões, e o \`RPI Agent\` (Research, Plan, Implement), mais adequado para tarefas complexas e que reduz erros em contextos longos ([00:40:32](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.6qmdto6a5n84)) ([00:45:00](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.7gs6rcm2dlv9)).
  - **Caminho Sugerido para o Estudo e Prática de IA Aplicada**: Em resposta a Henrique Luiz Sousa, Luiz Morais recomendou um caminho de estudo que começa pelos Fundamentos de LLM, segue para o Prompt Engineering e, em seguida, aprofunda-se no Context Engineering ([00:52:40](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.mq30de76d5lj)). Ele enfatizou que entender o Context Engineering é crucial antes de implementar um RAG local para evitar problemas como o inchaço da janela de contexto ([00:55:36](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.cdszc8puka9r)).
  - **Complexidade da Migração de Agentes para Outros Projetos**: Questionado sobre a migração de agentes para outros projetos, Luiz Morais afirmou que a migração técnica do código (por exemplo, do Cloud Code para o Open Code) é simples. No entanto, a principal complexidade reside em ajustar a estrutura da engenharia de contexto para que o agente possa descobrir e carregar dinamicamente as regras de negócio e a arquitetura do novo repositório ([00:57:55](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.vvxv4uze0fob)).
  - **Revisão de Conceitos e o Uso do Agente para System Prompts**: Luiz Morais recomendou que as pessoas deem uma olhada nos conceitos de system prompts para entenderem um pouco antes de pedir ao próprio agente que crie, revise e verifique a aplicação correta desses conceitos. Ele mencionou que o mais complexo não é a criação de um agente, que é simples (pedir a um agente para criar outro), mas sim as técnicas conceituais aplicadas neles ([00:59:20](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.rbsstdd3g9d5)).
  - **Obsidian, Contexto de Prompts e Versionamento no Git**: Natan Rodrigues De Oliveira expressou interesse na discussão sobre Obsidian e a dificuldade em reduzir o tamanho dos prompts sem perder o contexto, o que é vital para que os agentes codifiquem corretamente, aderindo ao contexto de negócio, codebase e às ADRs ([00:59:20](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.rbsstdd3g9d5)). Ele perguntou se seria possível versionar a estrutura do Obsidian no Git para compartilhar e colaborar na base de conhecimento, facilitando o onboarding de novas pessoas ([01:00:41](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.6d0s1j99zakc)).
  - **Vantagens do Obsidian e Cuidados com o Conteúdo Indexado**: Luiz Morais confirmou que a pergunta de Natan Rodrigues De Oliveira tocou em pontos principais e que uma das principais vantagens do Obsidian é ter uma base de conhecimento grande, mas que carrega poucos tokens para o agente. Eles indicaram que a estrutura permite incluir ADRs e documentações de negócio, mas é crucial ter o cuidado de adicionar apenas o material necessário para as tarefas específicas, evitando inchar a base de conhecimento com informações desnecessárias ([01:02:01](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.kis7q4xiaclc)).
  - **Versionamento da Estrutura e Facilitação do Onboarding**: Luiz Morais afirmou que o versionamento de toda a estrutura do Obsidian facilita o onboarding, permitindo que as pessoas já tenham essa base de conhecimento ao clonar o projeto. No entanto, eles destacaram a necessidade de amadurecer e discutir regras de ingestão de conhecimento na equipe para evitar problemas, garantindo que o versionamento seja válido e útil ([01:03:31](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.pr2rolh5stes)).
  - **Apresentação de Skills para Automação de Tarefas de Desenvolvimento**: Luiz Morais apresentou outras "skills" que eles usam para automação de tarefas, como criar branches e realizar commits ([01:03:31](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.pr2rolh5stes)). Eles demonstraram a criação de uma skill para gerar um rascunho de Spike (Spike Writer) em um arquivo temporário no cloud, onde o agente gera rascunhos técnicos e depois compila o spike ([01:05:26](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.iwmg8ik0v7is)).
  - **Demonstração da Skill de Create Commit**: Luiz Morais demonstrou uma skill de "create commit" que lê arquivos não comitados, gera uma lista para seleção e, após a escolha, gera sugestões de títulos de commit ([01:07:01](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.npkliu6vz971)) ([01:10:02](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.u2z6ax3x1elr)). Samuel Cezar Da Silva Chagas confirmou que a skill foi criada através de um comando e perguntou se era um comando nativo ou uma skill customizada, ao que Luiz Morais respondeu que era uma skill personalizada, mostrando a lógica de criação a partir de um prompt descritivo ([01:08:49](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.ob79o21779k7)).
  - **Demonstração da Skill Open PR para Automatização de Pull Requests**: Luiz Morais apresentou a skill "Open PR," que consideram uma ferramenta muito útil, pois infere a tarefa no prefixo do commit, lê as alterações no JIRA e propõe um corpo de Pull Request usando o template definido ([01:10:02](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.u2z6ax3x1elr)). Essa skill acelera o processo, pois ao ser aprovada, o PR é escrito com todas as labels e o template correto ([01:11:15](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.rn9n6reae23r)).
  - **Discussão sobre o Template de PR e Acesso ao Git**: Samuel Cezar Da Silva Chagas questionou se a skill Open PR lê o template de PR do Git ou se o template foi inserido manualmente na skill, mencionando que templates podem variar entre projetos (como BSP Contracts e Trusth). Luiz Morais confirmou que o template foi inserido na skill, embora acreditem que possa haver uma forma de o agente ler o template diretamente do Git, dado o acesso que eles têm ([01:15:36](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.x8njwhj01gyn)).
  - **Uso do Copilot em Comparação com o Cloud**: Luiz Morais mencionou que usa muito pouco o Copilot agora, pois o Cloud tem uma extensão que funciona de forma parecida, solicitando que a pessoa aprove as alterações, indicando que o Cloud é muito poderoso e inteligente, especialmente quando combinado com as estratégias de prompt engineering ([01:19:27](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.o0heaqlgvhac)).
  - **Recomendação Final sobre o Uso de Conceitos e Criação de Skills**: Luiz Morais reforçou a sugestão de pesquisar rapidamente os conceitos de context engineering e, a partir daí, começar a criar e usar skills, aplicando esses conceitos na prática. Eles indicaram que quebrar informações em arquivos Markdown diferentes já é uma forma de aplicar várias estratégias de context engineering, como a descoberta dinâmica ([01:20:25](https://docs.google.com/document/d/1HBDXiRIoDZFPmw6OwDjBc16bYNjX56iXYYifSBC_Zfc/edit?ouid=108913238464406425154#heading=h.wvdkgtkml294)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ekDxIHlBSb9XNqj_LhE8DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 30 de abr. de 2026

## Falando de I.A. - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Hi.  
**Henrique Luiz Sousa:** Bom dia, Mr.  
**Gustavo Akira Uekita:** Bom dia. Quanto tempo,  
**Henrique Luiz Sousa:** Akira  
**Gustavo Akira Uekita:** pessoal? Há quanto tempo não vejo senhores.  
**Henrique Luiz Sousa:** Samuel,  
**Gustavo Akira Uekita:** Bom dia,  
**Henrique Luiz Sousa:** bom dia.  
**Samuel Cezar Da Silva Chagas:** Bom dia, senhores.  
**Gustavo Akira Uekita:** Samuel.  
**Samuel Cezar Da Silva Chagas:** Tudo bem?  
**Henrique Luiz Sousa:** Beleza.  
**Maicon Barbosa Fiuza:** Bom dia, gente.  
**Luiz Morais:** Bom dia,  
**Henrique Luiz Sousa:** Bom  
**Gustavo Akira Uekita:** Bom dia.  
**Samuel Cezar Da Silva Chagas:** Bom  
**Gustavo Akira Uekita:** É.  
**Luiz Morais:** pessoal.  
**Maicon Barbosa Fiuza:** Sì.  
**Henrique Luiz Sousa:** dia.  
**Samuel Cezar Da Silva Chagas:** dia.  
**Maicon Barbosa Fiuza:** Ok.  
**Gabriel Da Costa Alves Junior:** Bom dia,  
**Henrique Luiz Sousa:** Bom  
**Gustavo Akira Uekita:** Bom dia,  
**Samuel Cezar Da Silva Chagas:** Bom  
**Gabriel Da Costa Alves Junior:** pessoal.  
**Henrique Luiz Sousa:** dia,  
**Gustavo Akira Uekita:** Yeah.  
**Samuel Cezar Da Silva Chagas:** dia.  
**Luiz Morais:** um pouquinho, 5 minutos sem tolerância para se alguém entrar.  
**Henrique Luiz Sousa:** Tranquilo.  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Luiz Morais:** Vocês viram o vídeo?  
   
 

### 00:01:13

   
**Samuel Cezar Da Silva Chagas:** Да.  
**Luiz Morais:** É só para quebrar o gelo um pouquinho. Vocês viram o vídeo que acho que o Manuel que postou lá no canal de eu e a Cláudia trabalhando. Eu falo aí a gostando tá bem assim, né, mano?  
**Gabriel Da Costa Alves Junior:** Não vi não. M.  
**Henrique Luiz Sousa:** Porque Ah, tá. Foi o que o Evandro postou.  
**Luiz Morais:** Foi, Evandro.  
**Henrique Luiz Sousa:** Aham.  
**Luiz Morais:** Foi eu e a Cláudia trabalando.  
**Henrique Luiz Sousa:** Eu tinha visto esse aí no Instagram, cara.  
**Luiz Morais:** É muito  
**Henrique Luiz Sousa:** Muito bom. É.  
**Luiz Morais:** as IAS estão cada vez mais avançadas, né, cara? E a do ano passado nem se compara as desse ano. Você é doido.  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** Passado era muita revisão que precisava. E agora, esse ano, praticamente ela revisa o pensamento da gente,  
**Samuel Cezar Da Silva Chagas:** Так.  
**Luiz Morais:** Ло.  
**Henrique Luiz Sousa:** Será que dá para compartilhar o som do Slack também? Acho que não, né?  
**Guilherme Malinski:** Fui passar um café ali, galera.  
**Henrique Luiz Sousa:** Opa.  
   
 

### 00:02:43

   
**Henrique Luiz Sousa:** Aí sim. Cafezinho é bom,  
**Guilherme Malinski:** Ô, mano,  
**Henrique Luiz Sousa:** hein?  
**Guilherme Malinski:** agora que eu comecei a comprar aqueles cafezinho melhorzinho lá que a galera compra, pegmezinho.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Po, mano,  
**Henrique Luiz Sousa:** Vermelho.  
**Guilherme Malinski:** é muito tomar sem açúcar.  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** Ah, cara, legal.  
**Henrique Luiz Sousa:** melhora muito, né,  
**Gustavo Akira Uekita:** Facilitar muito.  
**Henrique Luiz Sousa:** cara?  
**Guilherme Malinski:** O o meu o meu pai fazia um café pilão sem açúcar, dava até, nossa senhora, dava até dor de cabeça, né? Agora comprei um outro aqui. Nossa,  
**Henrique Luiz Sousa:** Угуm.  
**Guilherme Malinski:** muito gostoso. Chegou, hein? Chegou agora, Lucas. O café gourmet aqui em São já tá vendendo no mercado já. Tá fácil de comprar agora. As coisas demora chegar aqui, mano. Eu falei pro Lucas que eu vivi a época, né, do da fita cete, né, e eu sou de 2003, né? Então demorou chegar as coisas aqui.  
   
 

### 00:03:27

   
**Guilherme Malinski:** Videogame demorou a chegar, pá.  
**Henrique Luiz Sousa:** Caraca, pô, mas tá d tá fácil buscar lá em São Paulo também, pô. Você tá pertinho  
**Guilherme Malinski:** É, então agora que eu vou para lá, tá, né?  
**Henrique Luiz Sousa:** aí.  
**Guilherme Malinski:** Quando eu chego lá, eu fico admirado com as coisas, né? Vejo muito pô, isso aqui não tem lá  
**Henrique Luiz Sousa:** Pois é, cara.  
**Guilherme Malinski:** não.  
**Henrique Luiz Sousa:** Eu ainda fico admirado de ver a a Paulista, a Faria Lima, a JK também. Eu sempre chego ali, falo: "Putz, que que lugar bonito, cara".  
**Guilherme Malinski:** É, eu também acho. Ali no Morumbi é muito bonito também. Ali aquela região ali toda é  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** bem  
**Henrique Luiz Sousa:** aqui em Campinas não tem muitos muitos lugares assim, não.  
**Guilherme Malinski:** e só tem barro e vinho. Só isso que tem aqui também. Não tem nem shopping para cá.  
**Henrique Luiz Sousa:** Povinho aí é bom demais, hein, cara?  
**Guilherme Malinski:** É bom, mas eu quase não ando para esses lados lá também.  
**Henrique Luiz Sousa:** É.  
   
 

### 00:04:22

   
**Guilherme Malinski:** A não tem nada de nossa.  
**Henrique Luiz Sousa:** Você não vai na nas vinículas,  
**Guilherme Malinski:** Pior que não. Se cara, se eu fui uma vez na minha vida toda,  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** foi muito, sabe? Tipo, eu fui uma vez só assim na minha vida toda, eu acho. Lá fui no restaurante lá umas umas três,  
**Henrique Luiz Sousa:** Caraca, já é.  
**Guilherme Malinski:** quatro vezes, mas na vinícula lá passear lá, experimentar, não foi uma vez  
**Henrique Luiz Sousa:** Uhum. É,  
**Guilherme Malinski:** só.  
**Henrique Luiz Sousa:** eu passei umas umas 10 vezes já na na pela estrada do vinho, cara. Toda vez que que eu passava por São Roque,  
**Guilherme Malinski:** Угу.  
**Henrique Luiz Sousa:** eu gostava de ir ir por lá. Ã, o meu sogro mora aí, né? Tinha comentado. Aí sempre que a gente ia visitar ele, a gente passava por lá. Agora que tá mais tá mais enjoado um pouquinho, já cansou de ir. Mas a gente foi muito, cara, passava lá na na Gois, no Frank, várias vinícolas para conhecer e degustar ali um suco de  
   
 

### 00:05:16

   
**Guilherme Malinski:** É do Franklin lá.  
**Henrique Luiz Sousa:** uva.  
**Guilherme Malinski:** A gente foi bastante lá, aquele amigo do meu pai também. E aí a gente viia lá.  
**Henrique Luiz Sousa:** Aham.  
**Guilherme Malinski:** Mas foi uma vez assim que eu fui, né, no geral, mas eu nunca andei para lá, não. Se que nem mora aqui, andou mais do que eu, pô.  
**Henrique Luiz Sousa:** turista, né? Tava conhecendo a cidade  
**Guilherme Malinski:** Da hora.  
**Henrique Luiz Sousa:** aí.  
**Luiz Morais:** Boa. Eh, 10:06 já aqui. Henrique, você quer introduzir para você falar sobre a agenda e tudo? Vamos puxar aqui.  
**Henrique Luiz Sousa:** Boa. Vamos lá. Eh, bom, gente, obrigado primeiro por todos reservarem um tempinho aí para vir aqui conversar com a gente. Eh, a ideia dessa agenda é que a gente comece a a a ter um momento de compartilhar conhecimento, né, né, da utilização de a no nosso dia a dia. Então, hoje o Luís trouxe algum uma algumas pautas ali resultado do do que ele tem estudado para compartilhar. E eu já gostaria de deixar aberto para todo mundo assim que tiver algum que que tiver aplicado alguma coisa que foi legal, quiser compartilhar um case, uma alguma alguma forma ali de estruturar um prompt diferente ou alguma técnica nova que saiu para trazer temas também.  
   
 

### 00:06:35

   
**Henrique Luiz Sousa:** Eh, eu vou ajustar a recorrência dessa agenda para duas ou três semanas e e a gente vai eh trazendo novos assuntos aí para bater um papo aí. A ideia é seja e é é ser bem livre assim, né? seja fazer uma apresentação ou compartilhar a tela aqui do no terminal ali ou no do cloud, fazer alguma coisa diferente. Então, acho que vale a gente trazer a criatividade aí e aproveitar para dividir cases que que funcionaram, que estão funcionando, né? Luiz, fica fica à vontade aí para começar.  
**Luiz Morais:** Boa. Ah, tô compartilhando a tela. Regar aí. já apareceu, como o Henrique falou, pessoal, trouxe alguns conhecimentos para compartilhar aqui, coisas que durante cursos e pesquisas, vem fazendo algumas bastante anotações, depois eu posso até compartilhar eh com quem se interessar. Eh, para facilitar a conversa aqui, eu trouxe os principais aqui, coloquei nesse slide, eh, puxar aqui canto o envolto desse tema, né, de engenharia aplicada ao desenvolvimento de softwares, envolve per aí que não passou. Eh, compilei mais aqui mais alguns conhecimentos e técnicas e de engenharia aplicada dessas quatro categorias, fundamentos de LLM, prompt engineiro, contacto, agentir e essas coisas. Somando também com harness, que a gente não vai se aprofundar muito aqui, elas formam a espinha dorsal desse tema, né, de engenharia aplicada, óbvio que muitas outras coisas dentro delas, fala de MCP, de R, etc., mas tudo tá dentro.  
   
 

### 00:08:28

   
**Luiz Morais:** basicamente dessas quatro categorias, juntando com Harness. Eh, aqui para começar, né, trouxe um pra gente falar das diferenças sobre elas. Eh, o prompt engineir é mais a forma como a gente estrutura as instruções e o contexto para orientar o comportamento do modelo, né? O context engineiro, como a gente adiciona, estrutura contexto para melhorar a precisão, a consistência, a eficiência, né? Ah, eu vou pedir licença rapidinho. Tá chovendo. Tem fechar a janela. Só fechar a janela rapidinho. Pronto, voltei. Né? Com a gente engin já é mais já entra no nível de automação, né? a gente combinar raciocínio, ferramenta, coordenar, eh, coordenação de ferramenta de fluxo para criar sistemas autônomos. E o Harness de Nir é um conceito ainda mais novo, mas tá explodindo. A gente teve um workshop aí muito bom. Eh, eu mesmo tinha confundia um pouquinho o conceito de R engineer antes, né? achava que tudo isso estava dentro dele, mas, por exemplo, a gente pode ter agentução, né, fora do Harness engenheiro, mas tudo tem relação. E o Harness ele e eh tem mais é mais voltado para orquestrar ferramentas guardios, fluxos, né, para ter maior confiabilidade, controle, observabilidade.  
   
 

### 00:10:04

   
**Luiz Morais:** Ah, e tudo isso, né, forma e já existe alguns conceitos, né, de desenvolvimento assistido com IA. Eh, mas, ah, um conceito que eu gosto muito é de IA aplicada, né, stack de aplicada. is aqui. Eh, e para a gente entender e conseguir tirar melhor proveito de coisas mais avançadas, como prompio engenheiro, contatinheiro, leings, etc., é fundamental a gente entender o que roda por trás dele, né? Essas coisas aqui elas estão desde o a conversa que a gente tá fazendo no prompt até coisas mais avançadas, mais avançados, né? Gentes e tudo. E, eh, óbvio que são muitos conceitos, mas eu trouxe alguns aqui que abriram mais a minha mente. Ah, desde que desde entender a morfologia do token, como ele funciona como Legos, o Llm vai encaixando um token no outro como peças de Lego mesmo para montar as palavras e depois disso vem um self aten como ele atribui os o peso aos tokens para dar atenção no quando se fala de atenção, tá falando de desse peso aí que ele dá a mais a uns tokens ou outro. esse B head que na verdade ele fazendo isso em paralelo em vários pontos do sistema para ali eh determinar quais são os a os a parte mais importante do contexto.  
   
 

### 00:11:32

   
**Luiz Morais:** E o transformer que é como ele compara essas partes, esses tokens a o peso dos tokens para entender textos longos, né? Não, eh, óbvio que é uma forma bem superficial de falar nisso, né? Mas só citar aqui, dá pra gente entender que ele já tá dizendo como é que o cérebro lá do Llmun, um pouco de como ele funciona, o que é muito importante quando a gente vai projetar desde promptimi até outras coisas mais avançadas como HAG, agentes, etc. Entender a entrada também é muito importante, né? O prompt, né? Muita gente pensa que o prompt é só o chat ali, o que a gente envia no chat, mas a gente vê em prompt engenheiro que tem muitas coisas do prompt que a gente não vê. Tem coisas do prompt que como prompt base que o próprio agente vai fazendo, vai atualizando ali, né? Essas outras eh tocenização bed também são coisas um pouco mais complexas, mas é muito interessante, muito importante a gente entender elas. para poder tirar maior proveito dessas outras coisas, eh, de ainda de fundamentos, né? Outros que me ajudaram bastante a abrir minha mente para entender melhor outras coisas, como principalmente context indir daqui, né? Como inferência, tem mais coisas do que essa, bem mais coisas.  
   
 

### 00:12:52

   
**Luiz Morais:** Mas o que mais me ajudou, que mais me chamou a atenção foi eh sempre, que é a estratégia, mecanismo que ele seleciona o próximo token, né? Ã, tem alguns mecanismos como esse grid, que é mais determinístico, ele seleciona lá depois que ele faz o cálculo de probabilidade, seleciona o que tá mais provável, só que ele não é muito criativo, né? tem a questão das temperaturas já é mais conhecida também por a gente tá colocando mais eh em alguns modelos até mesmo chado GPT seleciona mais criativo, mais rápido, a gente tá influenciando isso daqui e coisas que são um pouco mais avançadas, mais usadas em a base de conhe conhecimento externas, como esse, por exemplo, esse top K que faz a busca o carro de probabilidade, no caso aqui traz por exemplo os primeiros 1000 tokens mais prováveis. Esse top P ele vai fazer outra forma de trabalhar, vai fazer o cálculo de probabilidade, cria um monte de conjuntos e escolhe o conjunto menor. Então, cada um tem uma finalidade, a depender se você quer o modelo mais criativo, mais rápido, mais equilibrado, etc., né? Então, eh, entender um pouco, pelo menos assim, conceitualmente, inferência ajuda muito, eh, quando a gente vai para essas outras estratégias mais avançadas.  
   
 

### 00:14:08

   
**Luiz Morais:** E por último aqui, muito importante entender as limitações do contexto, né? Desde essa limitação que já é mais conhecida como a context window limit, que é aquele, por exemplo, cloud, é 1 milhão de contexto, GPT, né, 500.000, por exemplo. Eh, e porque isso influencia muito em muitos problemas que ele vai ter, desde problemas mais simples, como encher, estourar aquele limite que é chamado de context overflow, que provoca outro problema que chamado context trunque, que ele vai comprimir e aí ele pode perder informações, né? Tem muita coisa relacionada a isso, não dá para aprofundar porque sen não vai gastar muito tempo, né? Mas pelo menos a gente entender, por exemplo, attention de luition, quanto mais vai enchendo a genada de contexto, eh, na verdade daion, acho certo, quando ele vai enchendo a gen não consegue ter tanta eficiência aqui no céu que atende esses pesos que ele atribui a o transforme que a relação entre o os contexto por entendimento texto longo, quando vai enchendo a gela do contexto, ele vai tendo esse problema de atenion, que é quanto mais o texto cresce, mais ele tem dificuldade para focar nos pontos. os importantes e ele pode acabar ali eh você falando de uma coisa, ele ainda tá focado em outra coisa, né?  
   
 

### 00:15:23

   
**Luiz Morais:** A sensibilidade à ordem é outra coisa fundamento importante também, apesar de na matemática a ordem dos fatores não alterar o produto pro llão, ela altera a inferência, a interpretação dele e o comportamento, as saídas. alucinação, que é mais conhecido aqui, que é quando ele gera respostas plausíveis, que parecem plausíveis, mas que é errado, né? E a gente já indo para pro de eh é muito importante entender essas três coisas, né? Eh, daqui a pouco, mais na frente, eu vou mostrar um pouco aplicando essas técnicas, né, tanto essas quanto algumas que a gente vai ver de context engineir também, mas ainda a nível conceitual em prompt enerrasa componente do prompt, como eu falei, não é só o chat, não é só o que a gente envia no chat, que a gente envia esse user prompt, tem o system prompt que são as instruções, como por exemplo cloud.m, Mend, as skills, tudo que é carregado na sessão. Eh, e juntamente user prompt, system prompt e juntamente com o contexto forma esse carinha aqui que é o prompt base, que é o que o próprio modelo cria. Ainda que você não fale nada, não não induza, ele vai sempre tá criando que ele tem esse essa estrutura aqui, RTSO, que é um acrônomo de r test, contact e output de saída.  
   
 

### 00:16:54

   
**Luiz Morais:** Então ele monta o prompt base automaticamente. Se você der um oi, ele já cria, já vai tentar inferir lá como que você quer conversar com ele, se ele vai se comportar como engenheiro de de software, engenheiro de teste, etc. E é por isso que existem técnicas e frameworks paraa gente orientar esse comportamento, a gente induzir essa estrutura do prompt base para que ele se comporte da melhor forma para o problema que a gente quer resolver, né? Por exemplo, esse term work é mais indicado para conversar, o craft mais para resolver tesques mais simples, esse reason mais para tesques ã mais eh com multietapas, por exemplo, esse esse aqui é do de steps, passa steps para eles. Outras técnicas aqui, as mais conhecidas, né? Eh, fi shot prompt, por exemplo, você passar um exemplo, você quer, por exemplo, que ele gira uma lista, uma planilha e gere uma lista com formato lá no CPF, etc. Você passar o exemplo da saída que você quer, cha, que é a cadeia de pensamento, é você quebrar ele, o raciocínio em etapas, promptimor, você projetar o prompt no futuro, quando você quer induzir que ele já faça um planejamento, por exemplo, ao invés de você dizer como eu faço isso? tá não tá usando pronto contoro ainda, mas se você falar, é uma, óbvio que é um exemplo bem simples para ser rápido, mas se você falar, eu vou fazer isso aí, reticências, então você já vai induzir ele a planejar,  
   
 

### 00:18:27

   
**Luiz Morais:** provavelmente no retorno dele, ele já vai indicar passo para você fazer isso aí. Eh, como mais no tom de planejamento. Essas outras aqui são bem conhecidas também, mas pra gente ganhar tempo aqui, vamos passar paraa próxima. Vou deixar o material aqui, quem quiser depois dar uma olhada, se aprofundar mais. Eh, falando de context engineering, eh, óbvio que tem ainda mais coisas, né, de context engenheiro, mas no núcleo, digamos assim, do context en do contexto, né, fica essas coisas aqui, né, desde o user prompt, que é o que a gente tá falando com ele, as instruções, o system prompt, as instruções que já carrega no início da sessão, como falei, Cláudio. Ôp de um agente, né, etc. Eh, as ferramentas disponíveis, a memória ah de estado de histórico da conversa ali, o shot memory. Shot em inglês significa jogada, né? Só memória, tá jogada só a memória que ele tá precisa ali na sessão. E o longo termo, membro que a memória persistida e também faz parte o retorno, né? a, o output que ele tá se entregando também fica dentro da janela do contexto. Consome os tokens. Além de consumir os tokens, eh, quando, por exemplo, é muito grande o output, ele vai, eh, pode gerar interferir também em outros problemas, né?  
   
 

### 00:20:06

   
**Luiz Morais:** E falando de alguns problemas estratégia, são várias, são várias, mas eu trouxe alguns aqui dos mais tem sido mais importante para mim ter entendido com mais importante, mais relevante, é como noise injection, noise em inglês é eu se pronunci, mas a tradução é ruído, uma das traduções, então é quando informações irrelevantes eh entram no contexto. contexto drift, quando ele vai perdendo o foco ali do contexto central, eh, do contexto principal, aliás, Lost in the middle, quando ele vai perdendo, quando informações centrais do contexto, eh, vai perdendo, ele vai perdendo o foco dela, né? é um problema relacionado à tension de luu também, mas tem um o aqui tem mais a ver com ele perder o o foco de a eh informações centrais do contexto, tá? Ge o attention de Luís, ele tem relação, mas ele, como já foi falado ali, ele tem problema lá com o self atenjo. Conforme o texto vai aumentando, ele não consegue eh entender quais são os pontos mais importantes, o que é que você quer que ele dê atenção. Ah, o aumento de latência, conforme vai aumentando o contexto, é mais óbvio, né? e problemas mais graves, como estouro de limite e o tronqueixo quando ele comprime, isso pode fazer perder informações importantes, porque ele critério de julgamento dele, por exemplo, um deles é informações do início, informações velhas, que vai fazer ele eliminar, enxugar informações do início.  
   
 

### 00:21:48

   
**Luiz Morais:** E normalmente tem muita coisa relevante, né? estratégias ã de contexto engenheiro, né? tem bastante, mas algumas que eu venho praticando aqui, mas no final eu mostro um pouco. Eh, desde estratégias de eficiência de token, no final eu tenho um artigo aqui sobre estratégias para melhorar a eficiência de token. Deixa eu deixar eh outra que dá pra gente eh usar localmente é essa externalização de contexto, né, desacoplamento de camada de negócio. eh descoberta dinâmica de conteúdo e carregamento eh sobre demanda também. Eh, esse progressivo discusure a gente também pode influenciar no system promp dos agentes, das skills, etc. Isso aqui já tem mais a ver com a exibição, mas lembra que o output faz parte do contexto. Então o a saída dele também tá influenciando no contexto e também pode eh provocar esses problemas. a gente sabendo influenciar a saída dele também, a gente vai evitar problemas e melhorar a eficiência na recuperação de contexto, eh, no consumo de tokens e na rapidez, na leveza dele, etc. na precisão do raciocínio. Esses outros que são mais relacionados à, né, como a indexação do contexto, chunk, eh, segmentação, retrieval, retriever, eh, inclusive que não passou falando em hard, é melhor falar dessas coisas já mostrando um pouco.  
   
 

### 00:23:34

   
**Luiz Morais:** Essa base de conhecimento, esse print aqui é de uma base de conhecimento local que eu criei. com obsídia, mais alguns escribos Python, banco vetorial. Ela dea mostrar, desculpe que saiu aqui. Não sei se apareceu para vocês. Saiu. Eh, mas antes de se aprofundar um pouquinho aqui, né, é importante entender por que fazer isso, por que criar uma base de conhecimento local, um rádio local, para que que serve isso vai me ajudar em quê? uma base de conhecimento local, né? Tem algumas vantagens. Uma da principal, uma das principais dela é você injetar conhecimento dos modelos da forma certa, aplicando estratégias de estratégias que a gente viu de contact dinheiro. A outra grande vantagem é você ter esse esse conhecimento que você bot persistido. E por você ter assistido, você vai compartilhar entre sessões diferentes, não vai perder na sessão. Você pode também compartilhar entre agentes diferentes do Open Code, do Cloud Code, eh até mesmo em sessões de de front, de back, né? Por exemplo, você tem um ADR que envolve front e back. você tá na sessão do BEC, tanto o agente lá pode consultar quanto se você for paraa fronte, ele pode consultar aquele ADR também, uma documentação externa, no caso da gente aqui, Serasa único, né, é interessante para tanto para projeto envolve projetos eh repositório de front, de back, etc.  
   
 

### 00:25:13

   
**Luiz Morais:** Então, eh, com a base de conhecimento, ele pode ser acessada de qualquer ponto, por qualquer agente, por qualquer orquestrador de agente. E o melhor é com as estratégias certas de recuperação de contexto, o que já leva para uma melhor eficiência no consumo de tokens, a evitar problemas relacionados a ao consumo ineficiente de tokens, né? entre outros problemas relacionado à inchaço de contexto, porque, né, já entrando na nas nos detalhes aqui, quando ele faz indexação, chunk, ele cria caminhos mais curtos para encontrar aquela informação, ele não recupera tudo. E aí já vem aquela, lembra dos fundamentos de LLM? Quando ele faz o o top car, ele não vai carregar todo esse conhecimento na memória. É diferente da gente copiar lá uma documentação do Casa e colocar no prom colocar copiar um adr que tá no creditas deve colocar no promp. Coisas que estão no confluence é melhor acessar por MCT, né? Mas coisas, principalmente coisas que são externas que a gente colaria no promo, a janela de contexto, dando problemas com eficiência outros, é mais indicado a gente criar uma base conhecimento estético. Eh, a Steck tá assim, né? Obsídia como base de conhecimento, o indexador em Python, o Proma Debetorial para armazenar e um retríve pro a gente eh conseguir fazer a recuperação.  
   
 

### 00:26:41

   
**Luiz Morais:** Mostrar rápido aqui para vocês. Vou mudar aqui a tela só para mostrar aqui como é. Vamos táar. Olha aqui. Desculpa, deixa eu voltar. Ah, eu criei no workpace, onde eu coloco desde os projetos de os repositórios mesmo, repositórios aqui de de de back, de front, etc. Porque facilita se eu quiser até mesmo pedir pra gente entrar e fazer acesso para fazer gestão de conhecimento também traz, por exemplo, puxar alguns MDs daqui e colocar na base de conhecimento, então fica tudo próximo. Organizei tudo no work só. E no lado dos projetos tem aqui a base de conhecimento, né? né? O V do obsidian, eh, aqui, aqui o banco de dados, promb, o indexador Python, ah, o retriever, na verdade, tem que, eh, renomear que ele tá como surf. Eh, e esses carinhas trabalham com esse fluxo aqui. Tá, eles trabalham com esse fluxo aqui. Primeiramente, tem um fluxo de ingestão de conhecimento, onde eu tenho uma skill para fazer essa ingestão, essa indexação. Tem também um plugin para, por exemplo, se eu entrar na documentação pelo navegador lá do Serasa. É, ela injeta rapidamente e facilmente já faz algumas coisas com essa informação.  
   
 

### 00:28:23

   
**Luiz Morais:** Eh, mas também eh entrando em arquivos locais, em repositórios para ele buscar os MBs, etc., eu cri essa esqui onde ele chama indexação, quebra ench, fazed, tudo, armazena no choma db. Essa indexação ainda tem melhorar algum tipo de plugin para fazer automaticamente tô acionando essa indexação pela skill. e o fluxo de recuperação. Dessa forma, quando o usuário, no caso aqui eu envio prompt, o LLM interpreta, verifica se precisa fazer alguma queda, alguma query. Eh, se tiver, ele monta query, chama o retriever que faz a busca no DB, retorna o stop cargo chunks, conforme a busca, monta o contexto, gera resposta e responde. Ah, deixa eu mostrar outra tela aqui. Está aparecendo instantela inteira. Então, a janela do Obsí, ó, essa janela do obsidian, uma base de conhecimento. Quando eu faço a ingestão de conhecimento, ele fica assim, sem links. E aí eu chamo a skill pouco monstro abe a indexação e criar esses links aqui, né? Esses links eles formam o o caminho pro a gente eh não ter que carregar muito conhecimento eh com aquelas estratégias de de recuperação de contexto, como eu falei, né? Também eh de biométrica, pode fazer busca também biométricos anuais.  
   
 

### 00:30:21

   
**Luiz Morais:** Então muito massa, né? Eh, Gabriela, a mão.Á,  
**Gabriel Da Costa Alves Junior:** Só uma curiosidade,  
**Luiz Morais:** Gabriela.  
**Gabriel Da Costa Alves Junior:** essa ligação que ele faz em cada um, cada uma dessas são aps,  
**Luiz Morais:** Hum. Não são eh conteúdos, né?  
**Gabriel Da Costa Alves Junior:** Não.  
**Luiz Morais:** Aqui só a base de conhecimento, é só conteúdo. Regra de negócio, informação de ADR. uma toque que do CERAS que é importante, a gente tem que filtrar para quanto mais a gente deixar em chuto, melhor. Então vou lá numa eh daqui a pouco mostro a extensãozinha. Entra no na documentação da UN em Giro, ele vem para cá. Eh coisas como APIs, eh NCPs, coisas que estão no gira, tesca gira, spike, etc. É bom a gente usar como eh tools, como ferramentas, né? O MCP é um tool em que ele pode acessar qualquer coisa que tá no gira. E MCP que não utiliza ainda é uma coisa muito fácil, a gente pode passar a olhar, pede a ele em alto nível mesmo, integre eh, conecte com o MCP do gira, ele vai gerar uma URL, cair no navegador, você vai autorizar, pronto, ele já vai acessar tudo que tem no giro lá, tudo que você acessa, né?  
   
 

### 00:31:46

   
**Luiz Morais:** Então, tudo que tem em em APIs, em em coisas que a gente pode usar como MCP, como por exemplo, o GitHub, é interessante ele acessar pelo próprio GitHub, pelo desculpa, pela própria Tool. Eh, mas por exemplo, o Vithub, ele pode acessar eh o repositório do customer journey, para fazer a questão do monorrepo lá, mas é muita informação. Eu posso ingerir alguns MDS que eu acho mais relevante, fazer essa indexação para que esse essa base de conhecimento tenha um um link com essa documentação lá do monorret, mas de uma forma mais enxuta, né? E assim, ele lendo essas informações aqui, ele vai achar um link comum no R. Depois disso, ele pode até entrar via e ver mais informações. Então, eh, a mágica toda, o poder está nas técnicas que a gente utiliza. Isso que eu acabei de escrever aqui são técnicas de externalização de contexto, de eh descoberta de conhecimento, eh descoberta de conhecimento, dinâmica, né? Carregamento sobre demanda, né? Então, eh, o mais importante é a gente ver, aprender essas técnicas para aplicar elas. E a gente, por exemplo, não enche a base de conhecimento com qualquer conhecimento, senão ela vai inchar, vai ter problemas com os de tokens e vai acabar sendo pior.  
   
 

### 00:33:16

   
**Luiz Morais:** Mas a gente aplica estratégias  
**Gabriel Da Costa Alves Junior:** Então, perfeito.  
**Luiz Morais:** certas.  
**Gabriel Da Costa Alves Junior:** Então essa praticamente essa rede neural que ele monta com essas ligações nos contextos, ele faz isso sozinho com baseado nessa estrutura que foi montada.  
**Luiz Morais:** Ó, você fez uma pergunta muito boa que já leva para esse próximo assunto aqui.  
**Gabriel Da Costa Alves Junior:** Tô adiantando.  
**Luiz Morais:** Compartilhar.  
**Gabriel Da Costa Alves Junior:** Foi mal. Yeah.  
**Luiz Morais:** Não, esse foi ótimo porque você já significa que você tá conectado aí, você já inferiu a próxima coisa que eu i falar. Então, eh, ao fazer a ingestão de conhecimento, aliás, deixa eu ir pro navegador que vai vai ser mais didático. Vou fazer uma gestão de conhecimento aqui de, sei lá, vamos entrar o tempo rápido, por exemplo, vou entrar na documentação da Único. E aí eu achei interessante eh colocar isso daqui, né? Então eu aqui tem ele tem uma extensãozinha a gente, ó, ele já monta aqui um cabeçalho, a forma que ele vai salvar lá, né? Eh, esse lugar aqui é o lugar que ele vai salvar. Eh, não vai dar tempo de explicar muito aqui, mas o obsídia tem uma estrutura que é interessante, tem um R, que é onde a gente chama as informações e depois a pasta onde ele indexa.  
   
 

### 00:34:37

   
**Luiz Morais:** Eh, mas aqui você diz para onde você vai enviar. No meu caso, eu tenho aquela pasta projects e a pasta docs. Aqui eu vou enviar para doc externos. Aí apertando aqui, ele já vai ingerir. Muito simples. Só que quando ele ingerir fica dessa forma  
**Samuel Cezar Da Silva Chagas:** Ô Luiz,  
**Luiz Morais:** aqui.  
**Samuel Cezar Da Silva Chagas:** eu não sei se é só para mim, mas quando você clicou no plugin ali, já não apareceu nada na minha tela ali, não foi só para mim? Acho que ele não  
**Luiz Morais:** Isso. Deixa eu enviar aqui.  
**Samuel Cezar Da Silva Chagas:** veio.  
**Luiz Morais:** Deixa eu ver qual a pasta que eu coloco para ele. Projects blogs. Bom, eu vou só descrever para ser rápido aqui, porque senão a gente não vai conseguir eh falar das outras coisas, mas quando a gente envia aqui, ele vem para essa tela do obsídiia e ele cria dessa forma aqui, ó, sem links, tá vendo? E aí já leva para paraa skill de ingestão. Ó, tô no na tela do tô com open code aqui. Essa esquiva, ela tá no repositório de trust, quem quiserar ela lá.  
   
 

### 00:35:55

   
**Luiz Morais:** Então, ao chamar aqui, tanto ela pergunta se eu quero fazer uma ingestão nova, por exemplo, ela quer sa ela pergunta se eu quero fazer ingestão do da parte subpastes locais de todos os MDS ou se eu quero só do MD atual ou se eu quero fazer ingestão de conhecimento que está em outro caminho específico. Posso passar o caminho aqui para ela. Ela também vai ingerir, né, do jeito que a extensão do objeto dela faz. além de ingerir, ela já faz a indexação. No caso, quando a ingestão é externa, como no Obsían, a gente precisa pedir para ele fazer essa indexação aqui. eh meio que manualmente. A gente pede para ele fazer a indexação. Um prompt que eu coloco é: "Procure os os conhecimentos que estão sem sem links, sem indexação e providencie os links a indexação. Ele já vai entender, porque ele já sabe que tem essa skill, ele já leu o system prompt da skill e já executa também. É uma melhoria que eu preciso fazer aqui para automatizar para assim que eu ingerir ele já entrar. Se eu apertar aqui, ele vai fazer, né, isso que eu acabei de descrever. A questão de tempo aqui não não é muito interessante.  
   
 

### 00:37:06

   
**Luiz Morais:** Eh, mas interessante mostrar aqui o system prompt dessa skill para vocês verem já o link com os fundamentos de LLM e aquelas estratégias de context engine, né? Ó, aqui em trusth, em cloud, skills, skill aqui do Ridum e no system dela, né? A gente vai encontrar ela um pouco mais complexa, mas na verdade foi construído pelo próprio cloud. Eh, aqui vai ter discussões sobre indexação, pontos aqui, discussões sobre indexação, sobre como criar chunks, né, etc. para que ele deixe dessa forma aqui, ó. Quando você roda ela, ele vai finder aqui, por exemplo, ele cria os index, ele vai criar os indic e aqui ele vai criar os chunks, os chunks aqui. Isso aqui ele vai fazer o top K na hora que ele for fazer a recuperação de contexto. Vai procurar o o fazer o cálculo de probabilidade dele aí. eh vai usar aquela estratégia topic e fazer a recuperação do contexto mais eficiente, como eu falei. Deixa eu voltar aqui. Voltando aqui, ó que eu já descrevi o já descrevi o fluxo aqui também, né? Então, outra coisa legal que complementa isso daqui, obviamente tudo tem ligação desde as estratégias, implementação das estratégias, eh, mas algo que complementa bastante é o agenting, eh, como a gente utiliza agentes, como a gente pode criar nossos próprios agentes.  
   
 

### 00:39:14

   
**Luiz Morais:** O agente a gente consegue um nível maior de automação, né? eh coordenação de ferramentas e fluxos e tudo, especialmente se a gente usar o paralelismo. O o Aurélio colocou um post lá no no canal de A sobre work tre. É uma forma que a gente pode usar agentes em paralela, uma coisa mais complexa, que ele pode passar ali vários minutos, a gente pode deixar ele rodando, entrar no outro work, chamar outro agente ou até mesmo chamar um agente nativo que já vem o plen execut eh, e a gente conseguir esse paralelismo de tarefas e esse nível maior de automação e esse essa elevação na nossa produtividade. O exemplo que eu gosto de fazer, por exemplo, às vezes é uma tarefa muito complexa, eu deixo esse agente aqui que eu criei o RP, na verdade são três agentes processando algo ali, às vezes ele leva 10, 15 minutos e eu vou olhar um PR, às vez tem a sugestão, eu já abro outro, vou fazer o ajuste daquele PR. Dependendo do ajuste do PR, posso usar o planeo, que já vem com a gente, eu posso chamar esse SOP agent, né? E já falando dele aqui são ex patters, padrões de agentes, em que ele tem estruturas eh específicas voltadas para resolver determinado tipo de problemas.  
   
 

### 00:40:32

   
**Luiz Morais:** Esse daqui são os nativos, né, como falei, mas esse daqui eu criei um trust, daqui a pouco eu mostro vocês tem prompto dele. Eh, esse termo aqui é um termo ecanônico. O, a gente vai achar sobre ele artigos no Archive, que é um artigo que a Meta, que é Open Oxford, colocam. Inclusive, eu deixei esse link, esse artigo lá no no final aqui de referências. Eh, esse aqui é um acrônimo de standard operation eh procedury. Então ele é um agente que ele é especializado no domínio em que ele executa procedimentos operacionais padrões, como eh eh ele ele pode ser voltado, por exemplo, para executar teste, executar revisões. Eh, eu posso fazer revisão com ele, por exemplo, e mas ele é mais voltado a ele é mais guiado por eh regras de negócios eurísticas de de domínio em geral, né? coisas que exigem um raciocínio, um alto profundo conhecimento em regra de negócio. Eh, então ele vai entender mais rápido essa regra de negócio e desde buscas até procedimentos, como eu falei, revisão de código, etc. Na revisão ele vai ver se a regra tá sendo implementada direito, né? eh mostrar ele aqui no repositório e a gente pra gente até entender a relação já disso com a Deixa eu ver a protejar só um segundo.  
   
 

### 00:42:11

   
**Luiz Morais:** Tá, ó, aqui tá em trust, se você quiserem dar uma olhada, eh, ele é um agente especialista no domínio, por isso o próprio nome dele aqui que eu acabei foi agent trust agent. Eh, pode ver que o system prompt dele é bem chuto, né? E ele já porque já utiliza aquelas outras estratégias de contextrico, como descoberta dinâmica de contexto, carregamento dinâmico, etc. Por exemplo, aqui ele é especialista no domínio, recebe as convenções, arquiteturas, regras de negócio, ã, guideline de código. Eh, mas ele a gente não coloca tudo no sistema prompt dele, nem vai passar no prompt lá para não inchar o a janela de contexto. E ele vai fazer a descoberta dinâmica aqui, ó. contar para as regras de negócio. Quando quando você precisa eh você fala de regra de negócio, fala de algo que precisa da regra de negócio, ele vai inferir no momento certo. Pode ser no primeiro, pronto, no segundo, terceiro. Eh, ele vai aqui, tá em recursos, ó. Ele vem para cá, ó, regra de negócio. As regras de negócio elas também não estão juntas. também não vai jogar tudo aqui. Ele vai fazer a descoberta dinâmica conforme a necessidade.  
   
 

### 00:43:32

   
**Luiz Morais:** Se ele precisar de regras de biometria, ele vai inferir o serviometria, onde tem regras, né? E tá apontando pro servo de proposta, porque se a regra mudar, ele já vai pegar a regra atualizada. Se precisar de regra de face, mas se ele não precisar de documento, regra de análise de documentos, ele não vai se envolver com isso, vai se envolver só com o que ele eh realmente necessitar, que já são aquelas estratégias de engenharia de contexto, né, dentro da engenharia de agente. Então tá tudo ligado, isso é importante a gente entender. Esse outro pattern, cadê ela? aqui mesmo, não, na verdade. Então, esse outro agent pattern aqui, eh, que é o RPI, RPI, eh, eles são em três agentes que trabalham de forma coordenada nesse ciclo, né, de investigar, planejar e executar ou implementar. Eles são mais indicados para testes complexas. Não adianta, não é bom fazer usar em teste simples. Eh, daqui a pouco eu mostro ele. Ele pode ser acionado automaticamente também pelo pelo cloud, por exemplo, quando você faz uma pergunta. Eh, às vezes você vê ele usando o research sozinho, ele mesmo seleciona sozinho.  
   
 

### 00:45:00

   
**Luiz Morais:** Mas, eh, quando você mesmo vai eh selecionar ele, é importante que você não use em tesque simples, porque ele pode acabar gastando mais tokens, né? ele vai entender que é mais complexo, vai fazer toda uma coisa rebuscada, mas em tex complexa, eh, ele vai quebrar a complexidade da teste, fragmentando a dificuldade, separando em várias etapas, desde separar o raciocínio em várias etapas, planejamento, execução, eh, para que ele simplifique a tesque e uma das grandes vantagens dele é reduzir os erros. que ocorre em contextos longos, né, como attenstion los de todos aqueles erros que a gente viu. Eh, é ideal também quando a gente deixar ele processando, a gente poder usar algum outro, combinar com o work lá para usar algum outro agente paralelo, porque ele normalmente vai demorar um pouco para processar. eh mostrar o system prompt dele aqui. Ah, já tá nessa janela, na verdade aqui, usted. Dar uma olhada. Eh, ele, na verdade, são três agentes, né? O research, o implement eh tem esse sistema prom aqui com o RPI F que orienta como ele tem que trabalhar. E aí a gente já tá aplicando outra estratégia aqui, ó. apareceu lá nos fundamentos de LLM, não me aprofundei muito, mas tá lá, que é o model selection, né, onde ele vai ter uma melhor eficiência do uso de tokens e conforme a complexidade de cada etapa.  
   
 

### 00:46:39

   
**Luiz Morais:** Aqui o session us o ha super plan son para implementar o system prompt, né? Sempre bem chuto, né? preservando aquelas estratégias de de contacto. Eh, aqui ele esse trabalho de forma coordenada, quando, né, o SEO termino, ele passa pro plenito. ele inferir que você não quer planejar, se você só tá querendo conhecer uma informação. Por exemplo, às vezes eu quero ter alguma regra de document, eh, eu fiz uma pergunta para ele sobre algumas regras de do fluxo, na verdade, de documento manager. Ele inferiu que eu só queria entender melhor a regra, ele mesmo acionou o agente e eh fez, usou ele para pesquisar. Por quê? A vantagem é que ele também já tem um pouco de especialidade no no domínio. Vou entrar aqui pelo menos no primeiro dele aqui, ó. Ou seja, ele também já conhece, ó, já tá apontando para as rules as convenções, as regras de negócio, já com a estratégia de engenharia do contexto para fazer a descoberta, né, sobre demanda. Então ele acaba que ele ele tem um pouco de do SPO agente dentro, mas ele vai além eh com essa estrutura aí para trabalhar em tesques mais complexas. Eh, vou mostrar rapidinho aqui, ó, chamando ele.  
   
 

### 00:48:02

   
**Luiz Morais:** Ele é reconhecido automaticamente nesse caso aqui do cloud code, mas a gente pode e migrar ele pro Open Code. Quem tiver usando Open Code pode com em alto nível mesmo pedir para ele migrar pro Open Code, que ele vai fazer a migração e vai reconhecer automaticamente. Ah, deixa eu fechar aqui e à vontade. Ó, quando digita@ aparece os agentes. Na verdade, digitar um pouquinho do nome dele aqui, ó, o search, né? Eu selecionei. Então, significa que o que eu pedi aqui, ele já vai executar com research. O que eu editar aqui, ele já vai executar com o research. Eh, e ao terminar, ele já vai automaticamente enviar pro outro. Se ele inferir que eu quero fazer o ciclo inteiro, ele vai gerar um resultado da pesquisa aí e passar pro outro agente já. Eh, acho que eu já falei, né, que ele pode também acionar automaticamente quando ele entender que você precisa dele. Os outros agentes são meio parecidos, então eh meio parecidos assim na no system pront diferente propósito. Então, para ganhar tempo, vou passar pro próximo aqui. na verdade é nessa tela mesmo aqui. Eh, no browser. Pronto. Esses outros agent pattern aqui, ã, eu estou, na verdade, avaliando ainda, estudando melhor sobre ele, entendendo.  
   
 

### 00:49:53

   
**Luiz Morais:** Coloquei aqui, caso alguém já conhece, já utilizar, quiser comentar, mas a verdade é que eu não implementei eles ainda, só mais para ficar aqui. sabe, numa próxima a gente pode falar deles ou até mesmo eh aprofundar melhor alguns desses temas aqui, né? E na verdade já é a última tela aqui do slide, onde eu deixei algumas referências ah e artigos. Eh, eu procurei selecionar artigos renomados da comunidade, artigos confiáveis. Eh, deixa eu ver alguns bem interessantes aqui, ó. Aquilo que eu falei de estratégia de eficiência de toque, tá vendo? Aquela de de descoberta dinâmica de de conteúdo, né? Interessante para ver aqui. Eh, deixa eu ver outro interessante aqui, ó. Esse esse cara aqui aqui na verdade leva para um link, um esse YouTube aqui que eu gosto muito de seguir ele, eu coloquei aqui porque ele descreve essas coisas aqui, o progressor do cloud e fala até um pouco da descoberta dinâmica de uma forma bem clara, bem simples, ilustrada aqui. Então ajuda muito a entender eh esse agente quatro, por exemplo, aqui, ó, CSP agents, né? Esse artigo aqui, artigo científico que mostra um pouco do conceito de como é o S of Agent aqui o da Cornel University.  
   
 

### 00:51:26

   
**Luiz Morais:** Aqui a gente vai achar arquivos de de instituições bem famosas, né? O RPI agents também interessante aqui como ele funciona, como implementa, né? Esses artigos bem interessantes vale a pena dar uma lida. Eh, deixa eu ver se eu aqui, ó, guia de engenharia de pronto. Aqui tem técnica de engenharia de pronto, ó. Zer shot, shot, time of dot. Bem interessante sobre engenharia de prontos. Esse curso aqui, a verdade é que eu não fiz esse, eu fiz outro curso de engenharia de prontos, mas depois eu achei esse e ele tem muitas técnicas aqui e eu pego para ver a lista de técnicas de de área de trist pesquisar sobre elas, né? Eu fiz outro, mas eu vi esse mais completo, a quantidade de técnica que você tem aqui. É óbvio que alguns não vai servir pra gente. Interessante entender aquela que mais eh vai servir. Eh, model selection técnicos eh sobre attention. Eh, tem outros interessantes aqui. Vocês puderem dar uma olhada, vai ser legal. É isso, pessoal. Acabou aqui. Alguém quiser discutir algum ponto  
**Henrique Luiz Sousa:** Opa. Eh, bom, primeiro, parabéns pela apresentação.  
   
 

### 00:52:40

   
**Luiz Morais:** Угу.  
**Henrique Luiz Sousa:** Ficou, ficou bem legal. Trouxe bastante conhecimento pra gente. E aí, eu tenho duas perguntas que eu que eu queria fazer para você, Luiz. Primeiro, eu queria que você eh eh eu sei que você apresentou muita coisa, mas eh eh cada um aqui na nessa sala tá em níveis diferentes, né? Eu queria eh queria que você fizesse uma sugestão pra gente eh qual seria o caminho ali, né, pensando da pessoa que tá tá começando agora até as que estão mais avançadas, mas qual o caminho você recomendaria para começar a estudar e e chegar até essa esse nível de conhecimento, né?  
**Luiz Morais:** Massa. Eh, a pergunta muito boa. Eh, inclusive, eh, eu recomendo o caminho que eu fiz. Eh, foi muito, foi um caminho assim, como eu posso dizer, que veio construindo gradualmente o conhecimento e na segunda etapa fui praticando mais. Eh, esses primeira coisa que eu indico é entender um pouco desses fundamentos aqui de LLM, né? A princípio é quando a gente estuda aqui, a gente não entende muito. Parece que é uma coisa que a gente nunca vai utilizar, mas quando a gente chega na prompt de ní context ní começa a fazer sentido. Então se rolar isso com vocês também, como aconteceu comigo, né?  
   
 

### 00:54:20

   
**Luiz Morais:** Fiquem tranquilos que a princípio vai fazer pouco sentido, mas com o uso, a prática e relacionando com os conceitos vai fazer bastante sentido. E foi bem nessa ordem que eu fiz mesmo. Eh, depois prompt engineer. Eu fiz um curso de prompt engineer. Esse curso tá conteúdo, já compartilhei com algumas pessoas, né? Ah, tem aqui embaixo, ó, possa compartilhar com vocês também. Esse aqui, curso de engenharia de prontos. Na verdade, eu fiz esse daqui, eu peguei essa da só para comparar. Eu fiz esse daqui. Ele é mais objetivo do que aquele outro que tá no no slide lá. do slide é mais completo. Eu fiz esse até indico, começando por um mais objetivo mesmo, que ele vai indicar as principais técnicas, vai explicar eh também fundamentos de LLM, ele vai explicar um pouco menos, falar mais de token, de contexto, de temperatura, essas coisas, mas foi um curso que me ajudou bastante. Vou compartilhar depois esse conhecimento, esse esse conteúdo aqui com vocês. Depois desse curso de prompt engineering, eh, fiz, eu comecei a praticar, óbvio, algumas coisas de prompt, comecei a criar skills, né, coisas mais simples. Aí eu posso aqui no finalzinho, quem ainda tiver tempo, compartilhar algumas skills que que já tenho aqui.  
   
 

### 00:55:36

   
**Luiz Morais:** Depois de promptin começar a praticar em skills, etc., entrar. Me aprofundei mais em context engineering e o context engineering me levou para coisas mais avançadas, como essa base de conhecimentos. sem esses conhecimentos aqui de context engineer, eu não indico pra gente, por exemplo, criar um um rag local com com Obsí aqui, porque senão a gente vai acabar eh criando problema pro modelo. a gente pode eh, por exemplo, se a gente não fizer a indexação chunk direito, a ingestão do crescimento correto, a gente pode aumentar a quantidade de tx que ele carrega na sessão, eh, deixar o sistema prompinchado e gerar aqueles outros problemas lá como context drifting, em que ele vai desviando progressivamente o contexto qual você vai usando e vários outros problemas relacionados à inchaço de janela de contexto. Então, é muito interessante o contexto de engir a gente aprofundar um pouco mais. Esse aqui eu considero os principais, se quiserem começar por esse. Eh, e então recapitulando o fundamento de LLM, eu fiz o curso de prompir, pesquisei mais sobre isso, não achei curso sobre prompir, achei faculdades, achei eh pós-graduações, na verdade, só porque pós-graduações elas estão um ano, então não achei interessante.  
   
 

### 00:56:49

   
**Luiz Morais:** O que foi que eu fiz? Eu fui lá e li a grade das pós-graduações, peguei as coisas mais interessantes lá, pós-graduação de aplicada, peguei a grade e comecei a estudar, né? Mas sempre nessas três categorias aqui. E depois comecei a praticar agentes. Então foi exatamente nessa ordem mesmo aqui, né, que eu indico também a vocês. Natã levantou a mão.  
**Henrique Luiz Sousa:** Pode falar, Natã.  
**Luiz Morais:** Não,  
**Natan Rodrigues De Oliveira:** Opa,  
**Luiz Morais:** pode falar.  
**Natan Rodrigues De Oliveira:** acho que eu tava no mudo, gente. Perdão.  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** Eh, Henrique, eu acho que tu tinha uma segunda pergunta, né? Se tu quiser fazer,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** fa depois.  
**Henrique Luiz Sousa:** eu tinha eh essa segunda acho que pode ser mais rápido e pode ser até assim que depois nós queria entender eh  
**Luiz Morais:** Essa  
**Henrique Luiz Sousa:** o quão eh complexo é a gente aplicar esses agentes, essa estrutura que a gente que foi feita em Trust em outros projetos, né? pensando ali em cont em em person também que o time de componentes tá tá atuando, né?  
**Luiz Morais:** daí.  
   
 

### 00:57:55

   
**Luiz Morais:** Aí acho que dá para resolver, responder rápido aqui. Eh, a forma de migrar, eh, na verdade é simples. Eu, e, por exemplo, eu migrei do cloud open coach que fiz inicialmente, eu preciso licença do cloud Code e eu simplesmente pedi para ele migrar. Então, a migração é simples. Agora, o que é interessante, né, caso alguém não esteja esteja um pouco eh atrás nessa jornada, seria de eh dar uma olhada logo e entender essas técnicas aqui, porque pode ser o caso de fazer algum tipo de ajuste eh na forma em que você vai, você é modo falar qualquer pessoa, na forma em que vai eh modelar, por exemplo, aqui, ó, o essa engenharia de contexto. aqui que o Mas vocês lembram, né, que apontam paraas paraas regras, paraa arquitetura e as regras já tem outros aqui, ó, já tem, né? Então, ao migrar para outro repositório, eu vou precisar entender eh como fica essa estrutura aqui de conhecimento em que eu vou colocar para ele ir descobrindo, né? eh de uma forma dinâmica e carregando sobre demanda. Então isso aqui é o que pode mudar mais de um para o outro, né? Eh, então dá logo uma olhada nessas técnicas, entender um pouquinho delas vai ajudar.  
   
 

### 00:59:20

   
**Luiz Morais:** Então indico, dar logo uma olhada nesses conceitos aí, entender um pouquinho e depois pedir pro próprio agente fazer, revisar e ver se ele tá aplicando certinho. Próprio agente faz esses system promot aqui, eles criam. para criar um agente é só você pede um agente para criar outro agente. É uma coisa muito simples. O mais complexo mesmo são as técnicas que vai aplicar nos agentes, que que essas técnicas que é algo mais conceitual mesmo. Eu falei que era rápido, acabei gastando uns 3 minutos, né? Desculpa, quem levantou a outra mão foi lá eh Natã, né?  
**Natan Rodrigues De Oliveira:** Opa, exatamente, gente. Eh, ô, eh, Luiz, eh, muitos parabéns aí pela apresentação, acho que ficou muito bom também, tá? Eh, estendo minhas palavras aí que o Henrique comentou. E aí, cara, eh, algumas pessoas estavam me chamando aqui no privado, então eu perdi algumas partes aí. Então, desculpa se eu tiver sendo um pouco prolixo aqui, mas eu achei bastante interessante ali quando você comentou sobre obsidian, porque um dos pontos que eu mais tenho dificuldade hoje é justamente tentar reduzir um pouco os meus promptes, mas não perder o contexto para que meus agentes possam eh codificar da forma mais correta e aderente, né, ao que a gente tem hoje, tanto de contexto de negócio quanto de contexto de codebase e e aderente às ADRs  
   
 

### 01:00:41

   
**Natan Rodrigues De Oliveira:** que acredita também tem, né? Eh, aí, aí eu queria entender contigo, cara, principalmente num contexto que a gente tem em que os papéis estão sendo um pouco mais eh tão tendo intersecções maiores ali, né, de PM, designer e devs, a gente tá sendo muito mais exigido para participar ali de discoverys, eh PMs pedindo para que a gente tenha um pouco mais de visão estratégica, pensando no futuro, o que que a gente pode melhorar de produto e negócio. designers também fazendo essa participação, PMs, eh, entrando em codebase para descobrir contexto de fluxos determinados, fazendo queries e tudo mais. Aí, pensando também no contexto de onboarding de novas pessoas em novos contextos, aí acho que Samuel e Gabriel, principalmente sofreram bastante com se contra eh eh por exemplo tivesse toda essa estrutura, acho que seria muito mais fácil essa rampagem, né? Eh, é possível versionar, cara, toda essa estrutura do Obsidian lá no Git para que a gente possa, por exemplo, meio que compartilhar, né, todo esse essa base de conhecimento e que outras pessoas também podem colaborar para colocar outras referências para dentro.  
**Luiz Morais:** Cara, pergunta muito boa, cara. Você inferiu exatamente os pontos principais aí. Deixa eu puxar pra janela aqui.  
   
 

### 01:02:01

   
**Luiz Morais:** Eh, mostrar como ela do obsídian. Cadê o racioc? Eh, cara, muito importante essa pergunta. você, né, inferiu muito bem, tocou nos três pontos principais. O primeiro é realmente uma das principais vantagens dela, dele é você ter um uma base de conhecimento grande, mas você carregar de uma forma a usar muito poucos tokens no agente, né? Eh, você falou aí também do da dificuldade de onbard, da questão de versionamento. E já conectando com o segundo ponto que você tocou, foi de a gente ter, a gente tá um pouco mais nosso range mais amplo, eh, onde a gente se envolve um pouco mais com negócio, né, com ADRs. Essa parte tem uma parte muito boa, vantajosa, que a gente pode colocar aqui ADR, pode colocar documentações de negócios, eh, mas sempre com aquele cuidado da gente colocar somente os necessários, o que a gente for precisar. Então, se a gente for precisar de alguma informação de negócio, não tem regra de negócio, um spike de negócio, eh, é interessante colocar fazendo essa indexação certinha, mas com cuidado de não colocar muita coisa desnecessária, senão o, não digo desnecessária assim para para entendimento, mas para o as tarefas que a gente vai fazer.  
   
 

### 01:03:31

   
**Luiz Morais:** E a questão de versionamento, ela facilita sim o onboard, porque a gente pode versionar toda essa estrutura, ver qual a estrutura que funciona melhor para cada projeto, já pensando nessa questão de não inchar a base de conhecimento, é uma coisa que vai uma discussão da equipe ou das equipes, de repente criar um padrão e a gente criar uma forma de inversionar, uma estrutura em que quando alguém fizer um board já pode desde dentro do projeto aqui ao colonar já ter essa base de conhecimento, mas é interessante ter regras de ingestão de conhecimento, porque se a gente fizer da forma errada a gente pode causar problemas. Então é algo que eh deve ser amadurecido ainda discutido entre a equipe, mas que é muito válido eh fazer esse versionamento aí para facilitar o onboard, né? Alguém baixar, pessoal baixa trust aqui já tem tudo isso, né? ao perguntar lá no cloud sobre alguma coisa, como integrar o front aqui ao Jour Widget, que é o Monet, ele já conseguir fazer os links aqui, entrar e ter aquela informação que você nem geriu. É muito bom. Espero ter respondido.  
**Natan Rodrigues De Oliveira:** Pô demais, cara.  
**Luiz Morais:** Bacana, pessoal. Até bateu o horário aqui, mas se alguém quiser é mais algumas mais alguma pergunta. Tem algumas skills, outras skills aqui que eh desde para automatizar aqui, ó, desde vocês quiserem dar uma olhada em trust, desde skill para criar a brand, óbvio que dá pra gente criar um agente que ele faz tudo isso.  
   
 

### 01:05:26

   
**Luiz Morais:** Eh, não cheguei esse nível ainda, mas ainda tenho esqueço para automatizar várias tarefinhas, ó, desde criar brand, desde de realizar comit. Essa daqui é bem interessante porque quando chama,  
**Gabriel Da Costa Alves Junior:** Você não tá mostrando  
**Luiz Morais:** se ele tem arquivos, não é essa daqui de criar o comit, ó, deixa eu, deixa eu tirar aqui do do Gitnore algumas coisas para mostrar aqui para vocês. né? Cloud acho que tá aqui ele vai conhecer que tem como tá esse TMP que eu coloquei, eu criei para ele ignorar a cloud TMP que é uma skill que eu coloquei para criar  
**Gabriel Da Costa Alves Junior:** A gente tá vendo o gráfico, Luiz?  
**Luiz Morais:** spike e eu vendo no gráfico tem que mudar aqui  
**Gabriel Da Costa Alves Junior:** É isso mesmo.  
**Luiz Morais:** mesmo. Acho que é isso. Eh, então, criei um skill, por exemplo, que cria Spike, em que eu vou passando links de documentações, conversando com ele, ele vai gerando eh aqui dentro do cloud um TMP com draft do Spike, Spike Writer. E aqui em TMP, olha, vai colocando, por exemplo, aqui as diferenças técnicas entre o monorrepo e o nosso. Eh, aí análise de migração, adequações necessárias e depois ele compilando tudo aqui e aí já manda ele escrever, ele já usa o MCP, já escreve, altera no spike lá.  
   
 

### 01:07:01

   
**Luiz Morais:** Ah, ele não está com ele não não é versionado essa parte porqueente são coisas temporárias. Deixa eu só tirar do MD para mostrar outro skill aqui. Má cit aqui para ele para ele reconhecer como arquivo alterado. Já reconheceu. Já reconheceu. Então vou usar outra extensão aqui de comments. Essa aqui é uma mão na roda porque, por exemplo, vou acionar ela aqui. Ele vai ler os arquivos não alterados e ele vai colocar a listinha aqui dos arquivos. Pedi para eu selecionar. Eu acho que eu apertei alguma coisa aqui. Tem três claras. Deixa eu abrir na outra aqui abrir mais rápido. Ah, esse comando aqui, ó, dangels skip permission. Às vezes eu gosto de chamar ele porque ele fica pedindo permissão para toda hora. Deixa eu abrir aqui do create, então ele vai ele vai ler os arquivos, vai inferir aqui, vai gerar a listinha. Deixa eu ver. Agora gerou a lista dos arquivos que tem para alterado, né? Eh, às vezes ele coloca check box quando é uma lista menor de arquivos só lá e aperta o enter, ele marca aqui. Como ele inferiu com uma lista bem maior e são arquivos que são de categorias parecidas, ele já colocou um menu diferente.  
   
 

### 01:08:49

   
**Luiz Morais:** Ó, listou os arquivos aqui. Ah, eu sei que você quer adicionar um, dois, quer adicionar todas. Ostra, gostumo que ela quando é uma lista menor que ele coloca o check. Então, deixa eu deixa eu selecionar todos aqui, ó, só para vocês verem o próximo passo. Se você tem coisa diferente para comentar, você pode selecionar os arquivos. Após cada etapa, ele vai gerar a lista de sugestão ditos de comit. já perguntou todos os arquivos que incluem.  
**Samuel Cezar Da Silva Chagas:** Esse comando create commit barra create commit que você deu ali em cima, Luiz, é uma skill que você inseriu aí no cloud ou já é um comando  
**Luiz Morais:** Isso é um skill.  
**Samuel Cezar Da Silva Chagas:** nativo skill?  
**Luiz Morais:** Daqui a pouco eu mostro o system prompt dela. A forma de criar skill, pessoal, fazendo processo aqui é simples. Você pode pedir para ele cria um skill que faça isso. Eu pedi cria um skill que lê os lê os arquivos não comitados. Eh, coloque a lista de arquivos para eu selecionar os que eu quero. Quando eu selecionar e enviar, gera uma lista de sugestões. Eh, tá apenas um e dois, né? Colocar aquele aqui.  
   
 

### 01:10:02

   
**Luiz Morais:** Um e dois. É quando eu selecionar ger a lista de sugestão de títulos. Eh, e ele foi e criou, né? E o É interessante a gente olhar depois o sistema prompt dele, dar uma olhada para ver ah se ele tá aplicando direito aquelas técnica de context de email. No caso aqui não não envolve muito que ele vai fazer mais a leitura. Ó, ele já gerou aqui, ó. Ele colocou, ó, os arquivos que eu pedi para ele selecionar e ele colocou aqui as sugestões de título, né? Eu seleciono sugestão, ele comita, tendo mais arquivos, ele coloca a lista dos próximos arquivos, gera outra sugestão. Então isso aqui no dia a dia acaba acelerando, né? Depois posso ver uma forma de automatizar um agente só para fazer d um harness automatizado, mas por enquanto chamo ele para fazer o commit. Depois que faz o commit, né? Chama outro aqui, ó, que Openpr. Isso aqui já é ainda mais mão na roda. Aí daqui a pouco te mostra já as duas. É assim, ó. Aqui já é mais mão na roda. Porque o que vai acontecer depois que eu comito, ele vai gerar, ele vai consultar, ele tá programado no sistema para inferir qual é a tesca aqui na no prefixo, né?  
   
 

### 01:11:15

   
**Luiz Morais:** Elefere essa tesca, ele vai lá no MCP, lê essa tesca no gira, eh, lê as alterações comitadas e vai propor aqui um bar pro comit aquele template, né? Aí se eu quiser não aprovar de primeiro, posso pedir para ele ajustar alguma coisa. Às vezes eu coloco deixa essa parte aqui, mas concisa, por exemplo, né? Ou detalhe mais referências técnicas aqui, mas normalmente ele já vai de primeira. Aí eu aprovar, ele já vai escrever o TR já com aquelas labels de de plan, de fit, aquelas defens tem seguindo o template todo e já tá o PR lá. É uma mão na roda também porque acelera bastante o PR. Ó, já gerou aqui o PR, tá vendo? Conforme o todo o template, ó, já marcou aquele xzinho, já colocou o a ele colocou até conciso aqui, ó. Normalmente desse tipo aqui eu só a prova, colocou o link, tudo, ó. Tá vendo que ele inferiu automaticamente aqui buscar e tal. Eh, então a gente faz bastante coisa, né, automaticamente a gente vai fazer umas três ou quatro tarefinhas manualmente gastar alguns minutos a mais. Se eu aprovar aqui, ele já mandou o PR.  
   
 

### 01:12:28

   
**Luiz Morais:** Depois é só aguardar aquelas as sugestões que faz, que os colegas fazem. E aqui eh já posso ir para outra gente, abrir outra work para fazer isso. Falando em work tre, o cloud work usava muito, ele já tinha uma ferramenta de selecionar o work tre aqui e ele tirou. Pera, eu não tô mostrando não, né? Então ele tirou. Então vou fazer como no meu playground local que eu uso no Open Code para ele já abrir o Work. Assim que eu entro na sessão, ele pergunta se eu quero usar o work atual, se quero criar um novo work trepat. E assim ele fica com a gente trabalhando em paralelo. Falando sobre o system prompt, deixa eu cancelar aqui se não vai abrir o falando sobre o system prompt, eh, estáado aqui dentro de cloud.skskills. skills. Então, qualquer pessoa que usar o cloud, eh, pode colocar já, já tá, pode colocar barra que ele já vai reconhecer essa daqui de opade commit, criar brand a partir da tes que gira. Eh, se quiser dar uma olhada no create commit, é um MD, efeito MD mesmo que vale mais são as estratégias que ele trabalha, as instruções para ele fazer o comate semântico fixo e tal.  
   
 

### 01:13:52

   
**Luiz Morais:** Ó, a instrução para ele gerar o menu, gerar as opções. Eu coloquei aqui para ele fazer da mais refinada até a mais concisa. Gerar opções. Ao pressionar o número, ao digitar o número da opção, ele já vai comitar e fazer o push. A do open aqui o template para eles, né? ele basicamente vai preencher aqui. São os mais simples. Eh, gente, que eu já mostrei de falar mais skill mais complexo mesmo essa daqui do obsígeno porque tem aquelas técnicas mais avançadas de ontex engineer e tal, né? Então, a skill é é simples da gente criar. A gente pode pedir para ele criar em alto nível mesmo. Crie uma skill, um comando. Eh, no caso do Open Close tal chama mais de skill mesmo. Crie uma skill e aí pode descrever a skill. Eh, e é interessante já usar os conhecimento de prompt context engineer na própria skill. Às vezes faz sentido criar um executável,  
**Samuel Cezar Da Silva Chagas:** А  
**Luiz Morais:** arquivo das best para ele acionar e sentido você quer falar alguma coisa. Eh, se você quiser colocar esses eh coisas em instruções BH e e Power Shell, etc., Você pode colocar aqui o executável dentro e aí na skill você coloca a instrução para ele usar o executável.  
   
 

### 01:15:36

   
**Luiz Morais:** Nessa do Obsí, ele tá chamando diretamente. É uma prática também que evita você lidar com permissões e arquivos, mas quando é algo mais robusto, mais pesado, normalmente é interessante que é o arquivo b de rodar, mas só quando é algo mais arrudo  
**Samuel Cezar Da Silva Chagas:** Aquela skill de open PR, eu fiquei curioso.  
**Luiz Morais:** mesmo.  
**Samuel Cezar Da Silva Chagas:** Ele sem você inseriu aquele template de PRS que a gente tem no Git aí dentro da ESK ou ele meio que que lê ela, ele ele acessa o git e lê ali aquele template  
**Luiz Morais:** Não, eu inseri eh,  
**Samuel Cezar Da Silva Chagas:** ser.  
**Luiz Morais:** eu inseri o template. Ah,  
**Samuel Cezar Da Silva Chagas:** Hum.  
**Luiz Morais:** pode ter alguma forma de ler também,  
**Samuel Cezar Da Silva Chagas:** Eh,  
**Luiz Morais:** mas aqui eu  
**Samuel Cezar Da Silva Chagas:** eu tô te perguntando isso por quê? Porque agora, como por exemplo, uma um exemplo,  
**Luiz Morais:** ligar.  
**Samuel Cezar Da Silva Chagas:** o template que a gente tem para BSP Contracts, ele é mais inxuto do que o template que a gente tem para para trusth, sabe? Eles não são iguaizinhos. Então, por isso que eu te perguntei se tem como ele sair lendo e dependendo do projeto, ele fazer o template já adequado para aquele projeto, sabe?  
   
 

### 01:16:43

   
**Luiz Morais:** Boa. Se eu não me engano tem, eh, porque ele tem acesso ao git, no meu caso aqui pelo Git Humal, eu acho mais tranquilo,  
**Samuel Cezar Da Silva Chagas:** Угуm.  
**Luiz Morais:** porque eu rodo o GH al Lorin, ele abre o browser e autoriza. Pronto, já acessa tudo. Eh, mas a gente para ele pegar o template a gente precisa eh passar as instruções. Eu nem lembro como é que seria. Eu sei que quando a gente abre a tela lá de de de para ETR, ele gera o templatezinho,  
**Samuel Cezar Da Silva Chagas:** Угу.  
**Luiz Morais:** né? Deve ter alguma forma lá, alguma URL que ele acessa e que ele pega esse template.  
**Samuel Cezar Da Silva Chagas:** Ah, beleza. Show de bola. Legal. Show de bola. Legal. Tá tudo ali dentro do rapt trush mesmo. O negócio é abrir ali, dar uma fuçada He. Boa. Você nem tá usando o copilot mais muito agora, né, Luiz?  
   
 

### 01:19:27

   
**Samuel Cezar Da Silva Chagas:** Ou ainda tá? Hum. Não é fanático, né? Já  
**Luiz Morais:** para ele. Deixa eu pedir para ele. Mas é muito pouco.  
**Samuel Cezar Da Silva Chagas:** entendi.  
**Luiz Morais:** Eh, tem uma extensãozinha se você já usa do cloud que ele funciona parecido com compil. Eh,  
**Samuel Cezar Da Silva Chagas:** É,  
**Luiz Morais:** ele, né?  
**Samuel Cezar Da Silva Chagas:** eu já  
**Luiz Morais:** Ele pede aqui, coloca o DIF, coloca o DIF aqui,  
**Samuel Cezar Da Silva Chagas:** vi.  
**Luiz Morais:** pede para você aprovar, fica abrindo aqui os textos de você. Então, é basicamente mesma coisa do copilot. Eu raramente uso o copilot mais aqui, ó. Bem na semana muito, mas é massa demais. E com a Cláudia, mano. Cláudo poderosa, sabe? Muito inteligente. Aí a gente aplicando essa estratégias combinando, Cláudio funciona bem demais.  
**Samuel Cezar Da Silva Chagas:** Legal, pô, Luiz. Show de bola, mano. Top demais. Muita coisa nova ali para mim.  
   
 

### 01:20:25

   
**Samuel Cezar Da Silva Chagas:** Eu tô num estágio mais com certeza, mais inicial ali, mas dá, deu para ter um overview bem legal ali pelas coisas que você passou aí.  
**Luiz Morais:** Valeu. Eu vou deixar essa apresentação lá nos nossos canais.  
**Samuel Cezar Da Silva Chagas:** Parabéns.  
**Luiz Morais:** Aí, como eu falei, indico vocês verem primeiro os conceitos, vem pesquisa rápido mesmo, preciso nem fazer um curso e a partir daí começar a não só usar as skills,  
**Samuel Cezar Da Silva Chagas:** Uhum.  
**Luiz Morais:** mas até criar as skills e tentando aplicar esses conceitos. Mas na prática tem algumas regrinhas que a gente pode traduzir de uma forma mais simples. Por exemplo, aquelas técnicas de context engenhari, em vez de você da gente jogar muita coisa junto, a gente quebra, né? Ele já vai fazer a descoberta dinâmica. a gente quebra em MDS diferentes, né? Só isso aí já tá aplicando várias estratégias de quant dinheiro, né?  
**Samuel Cezar Da Silva Chagas:** Mhm.  
**Luiz Morais:** A forma de quebrar também a gente a gente quebra em vários níveis,  
**Samuel Cezar Da Silva Chagas:** M.  
**Luiz Morais:** a gente já vai aplicar mais o descoberta dinâmica, né? É isso aí. Qualquer coisa que vocês quiserem trocar uma ideia, a gente pode começar aí à vontade, tá?  
**Samuel Cezar Da Silva Chagas:** Beleza, show de bola.  
**Luiz Morais:** Fechou,  
**Samuel Cezar Da Silva Chagas:** É isso. O corrego,  
**Luiz Morais:** né?  
**Samuel Cezar Da Silva Chagas:** eu tenho que pular para outra aqui também, mas top demais.  
**Luiz Morais:** Valeu,  
**Samuel Cezar Da Silva Chagas:** Parabéns aí.  
**Luiz Morais:** valeu,  
**Maicon Barbosa Fiuza:** Boa noite,  
**Luiz Morais:** pessoal.  
**Maicon Barbosa Fiuza:** gente.  
**Luiz Morais:** Até mais aí.  
**Maicon Barbosa Fiuza:** Parabéns,  
**Luiz Morais:** Obrigado por ter preso.  
**Maicon Barbosa Fiuza:** Lu.  
**Samuel Cezar Da Silva Chagas:** Valeu,  
**Luiz Morais:** Valeu.  
**Samuel Cezar Da Silva Chagas:** gente.  
**Luiz Morais:** Tchau.  
**Samuel Cezar Da Silva Chagas:** Trabalho aí.  
   
 

### A transcrição foi encerrada após 01:21:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr