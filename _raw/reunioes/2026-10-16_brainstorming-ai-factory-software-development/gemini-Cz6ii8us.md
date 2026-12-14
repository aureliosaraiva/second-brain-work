# **ð Observações**  

 out. 16, 2026

## **\<Brainstorming\> AI Factory Software Development**

convidado [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [~~Evandro Chimatti de Camargo~~](mailto:evandro.camargo@creditas.com)

Anexos [\<Brainstorming\> AI Factory Software Development](https://calendar.google.com/calendar/event?eid=MGJpaThqNzEyN244dmVydjBxdGxrcnI1YzlfMjAyNjEwMTRUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?usp=drive_web&tab=t.e6ggpb4lb4v8) 

  
  

### **Resumo**

Reunião de engenharia debateu autonomia com inteligência artificial e riscos  
  
**Fluxo e Custos**  
Discussão sobre automação do ciclo de desenvolvimento e custos de IA.  
  
**Riscos e Automação**  
Debate sobre alucinações de modelos e mitigação de código legado.  
  
**Otimização e Conclusão**  
Propostas de uso de protocolos MCP e ferramentas para evitar acoplamento.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Fluxos determinísticos e uso de hooks** Manoel propôs evitar prosas e deixar os fluxos mais determinísticos no Harness utilizando hooks e estratégias de leitura de arquivos.
  - **Integração de MCPs e subagentes** Mateus sugeriu a implementação de MCPs (Model Context Protocol) integrados ao Harness e o uso de subagentes com modelos definidos para reduzir o consumo de tokens.
  - **Previsão de tamanho de PRs pelo Harness** Os participantes debateram a possibilidade de ensinar o Harness a prever o tamanho das features e classificar PRs com base no planejamento.
  - **Ampliação do uso do Sensei** Aleff sugeriu dar mais ênfase e responsabilidades à ferramenta Sensei para analisar acoplamentos e evitar que o código se torne um legado complexo.

  

## **Alinhada**

  - **Não se limitar por falta de Bedrock** Os participantes alinharam que a equipe não deve se limitar apenas por conta da falta de disponibilidade de modelos no Bedrock.
  - **Adoção de classificação de risco** Os participantes alinharam a adoção de uma classificação de risco e de PRs para auxiliar na tomada de decisões e no controle do fluxo.

  
  

### **Próximas etapas**

  - \[Aleff Alves Porto\] Ajustar Limites de Revisão: Analisar e definir limites para a quantidade de revisões em solicitações de pull request. Avaliar a implementação de limites de custo ou quantidade de revisões.
  - \[Mateus Teixeira Castro\] Estudar Calibração de Agentes: Estudar e implementar mecanismos para calibrar a confiança dos agentes nas decisões tomadas. Avaliar a atribuição de níveis de confiança para cada achado identificado.
  - \[Aurelio Saraiva, Daniel Gonçalves, Manoel Jose De Freitas Neto\] Classificar Riscos PR: Implementar classificação de risco para pull requests no harness. Utilizar ferramentas como Jev ou outras para determinar se uma alteração de código exige revisão humana ou pode ser aprovada automaticamente com base na criticidade das mudanças.
  - \[Manoel Jose De Freitas Neto, Mateus Teixeira Castro\] Desenvolver MCP: Desenvolver um MCP para o harness. Criar uma interface que forneça ferramentas determinísticas para busca, edição e atualização de código, visando reduzir custos de tokens e melhorar a eficácia dos agentes.
  - \[Manoel Jose De Freitas Neto\] Prever Tamanho PR: Integrar a previsão de tamanho de pull request ao planejamento. Utilizar as métricas do Pull Request Analyzer para que o harness possa estimar a complexidade da funcionalidade e fragmentar demandas grandes antes da execução.
  - \[A group\] Testar Modelos Open Source: Explorar o uso de modelos open source. Investigar a implementação de modelos abertos fora do Bedrock para superar limitações de disponibilidade e otimizar a qualidade das revisões automáticas.
  - \[A group\] Analisar Acoplamento: Reforçar a análise de acoplamento com o Sensei. Aumentar a utilização das capacidades de grafo do Sensei para prevenir o aumento da complexidade e o acoplamento excessivo em projetos longos.

  
  

### **Detalhes**

**Problemas de Deploy e Alarme com MCPs do Jira**: Aleff Alves Porto relatou o surgimento de alarmes e problemas de timeout nos MCPs do Jira ao subir novos pods ([00:03:28](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.brtsbubjja7h)). Aleff Alves Porto também comentou sobre o aprendizado do processo de deploy manual na arquitetura da factory ([00:02:27](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.jm2rgyqw7v63)). Manoel Jose De Freitas Neto e Aleff Alves Porto discutiram atrasos de participantes no início da sessão ([00:00:40](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.5u68pffsv09l)).

-----

**Descrição de Pull Requests Baseada em ISO**: Manoel Jose De Freitas Neto apresentou um modelo de Pull Request criado por Daniel Gonçalves com base em uma ideia de Aurelio Saraiva, onde a descrição da ISO é colocada de forma colapsada nos comentários. A decisão visa facilitar a leitura tanto para humanos quanto para bots, eliminando a necessidade de integração direta com o Jira ([00:03:28](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.brtsbubjja7h)). Daniel Gonçalves apontou que o bot XI já realizou apontamentos nessa Pull Request ([00:04:47](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.vyyk10k9zsd7)).

-----

**Custos e Limitações de Revisões por Inteligência Artificial**: Aleff Alves Porto e Daniel Gonçalves discutiram a limitação de duas revisões automáticas, avaliando se o limite é insuficiente ([00:04:47](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.vyyk10k9zsd7)). Aleff Alves Porto propôs aumentar o limite ou estabelecer restrições de custo. Manoel Jose De Freitas Neto sugeriu separar os modelos de inteligência artificial, utilizando opções mais econômicas como Luna 5.6 ou 6 para reduzir os custos de inferência na leitura completa das Pull Requests ([00:05:48](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.fz6shtq4fyqv)).

-----

**Apresentação e Integração de Mateus Teixeira Castro na Equipe**: Daniel Gonçalves introduziu Mateus Teixeira Castro ao time de desenvolvimento de software, formalizando o início das atividades ([00:06:49](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.rymxqt55g0q4)) ([00:12:01](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.v36uhv839yi3)). Mateus Teixeira Castro compartilhou sua trajetória profissional prévia no time de payments e na plataforma multiagentes de cobrança (catelhot) do time de collections ([00:15:31](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.rx6a82orouv2)). Evandro Chimatti de Camargo apresentou seu histórico de atuação com DevOps por mais de dez anos na Foundation ([00:14:26](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.o26l49kzz1yu)).

-----

**Visão Geral do Fluxo de Desenvolvimento Autônomo com Inteligência Artificial**: Daniel Gonçalves apresentou a visão estratégica do fluxo de desenvolvimento na Creditas, abrangendo etapas como definição de KPIs, discovery de negócio e engenharia, experimentação opcional, prototipagem de interface (CLI, API, tópicos de Kafka), definição de ready para cards do Jira, development loop com Harness e revisões por inteligência artificial (XI e zelador), ambiente de preview, período de hypercare de quinze dias com rollback automático, e sinais de produto gerados por ferramentas como DataDog e Mixpanel para feedback contínuo ([00:20:59](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.lmlfznp3kpz4)).

-----

**Dinâmica de Brainstorming sobre o Ciclo Downstream**: Daniel Gonçalves propôs uma dinâmica periódica de brainstorming mensal focada em ideias disruptivas para o uso de inteligência artificial no ciclo de desenvolvimento e discovery ([00:18:47](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.mn51jlnvie7)). Daniel Gonçalves estruturou a atividade no Miro para que o grupo avaliasse valor gerado, potenciais riscos e soluções estudadas para cada etapa do downstream, como o development loop ([00:31:26](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.l8ab1vbrn2ax)). Após ajustes de acesso ao Miro relatados por Mateus Teixeira Castro, a equipe iniciou a dinâmica ([00:34:19](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.hhiwqpkxcge)).

-----

**Medição de Confiança na Tomada de Decisão de Agentes**: Mateus Teixeira Castro apresentou uma proposta para atribuir uma medida de confiança a cada achado (finding) gerado pelos agentes, em vez de utilizar apenas o rótulo binário de confirmado ([00:41:00](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.g6pys35f35kd)). Mateus Teixeira Castro fundamentou a ideia em um artigo da Universidade Federal de Minas Gerais sobre calibração de confiança na tomada de decisão de agentes conversacionais, argumentando que a métrica evita que modelos aprovem alterações incorretas ao atingirem alta autoconfiança sem validação humana adequada ([00:44:14](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.a8qo0q96e3yy)). Daniel Gonçalves avaliou a sugestão como um aprimoramento relevante ([00:46:36](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.pv8j4uk16kez)).

-----

**Manutenção Automática de Documentação Técnica e de Negócio**: Evandro Chimatti de Camargo propôs a manutenção automática de documentação, gerando discussão com Manoel Jose De Freitas Neto, Aurelio Saraiva e Daniel Gonçalves sobre o escopo ideal ([00:46:36](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.pv8j4uk16kez)). Aurelio Saraiva argumentou que documentações em Markdown de fluxos de aplicação tornam-se obsoletas e a fonte real da verdade é o código, enquanto documentações de alto nível, microserviços e bibliotecas funcionam melhor ([00:48:37](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.ykcik8kvcvw1)). Daniel Gonçalves e Aurelio Saraiva destacaram que o Developer Hub é o ponto oficial de documentação, enquanto o Confluence tem apresentado falhas e acúmulo de informações obsoletas para produtos e negócios ([00:51:25](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.ofa0pe3wred6)).

-----

**Testes com Modelos Open Source e Classificação de Risco de Pull Requests**: Aleff Alves Porto sugeriu testar modelos de código abertos em fluxos específicos de revisão, enquanto Mateus Teixeira Castro mencionou o uso do modelo Dev ([00:55:38](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.2cs6bzgv5wy8)) ([00:58:56](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.vqbbrp7x2zzu)). Aurelio Saraiva apresentou uma proposta para implementar a classificação de risco de Pull Requests, permitindo que alterações de baixo risco (como modificações exclusivas em Markdown ou testes) recebam merge automático sem necessidade de revisão humana, enquanto Pull Requests de alto risco (como migrações de banco de dados ou alteração de contratos de API) sejam direcionadas obrigatoriamente a humanos ([00:57:12](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.9ff6w1tca78g)). Aleff Alves Porto complementou sugerindo que revisões iniciais utilizem modelos abertos com fallback para modelos mais avançados em caso de falhas ([00:58:56](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.vqbbrp7x2zzu)).

-----

**Limitações da Plataforma Bedrock e Custos**: Manoel Jose De Freitas Neto aponta que a dependência da plataforma Bedrock nos sistemas Light\_LL e Harness limita o uso de modelos avançados e restringe a inovação, permitindo apenas versões mais antigas como o Gemini 3.5. Daniel Gonçalves argumenta que a otimização de custos e o uso de código aberto são prioridades secundárias a serem abordadas após a resolução do problema principal e a geração de valor, enquanto Manoel Jose De Freitas Neto reforça que essa limitação impede testes solicitados pelas lideranças ([00:59:57](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.ydavcacl6yze)).

-----

**Automação do Fluxo de Desenvolvimento e Classificação**: Daniel Gonçalves apresenta propostas para o ciclo de desenvolvimento, incluindo a classificação de PRs para o período de hyper care e mecanismos de atualização automática no Jira sem intervenção humana. Evandro Chimatti de Camargo esclarece que sua contribuição envolve a manutenção automática da documentação, e Manoel Jose De Freitas Neto propõe nivelar essa automação com a classificação de risco, esbarrando nas restrições de modelos da plataforma ([01:03:37](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.thje8kigponc)).

-----

**Brainstorming sobre Riscos da Automação Total**: Daniel Gonçalves conduz um exercício de brainstorming sobre os riscos de automatizar cerca de 100% do fluxo de desenvolvimento com seres humanos atuando apenas como exceção ([01:06:21](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.m98djbwv66zf)). Mateus Teixeira Castro aponta o "erro confiante", cenário em que o modelo corrige ou descarta dados com alta certeza, mas comete erros encobertos por métricas de erro que parecem estáveis ([01:11:41](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.4l84si7ntqp5)). Mateus Teixeira Castro sugere a adoção da métrica de aprendizado de máquina Balanced Brier Score para avaliar a calibração e a probabilidade de confiança de modelos de classificação ([01:13:16](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.qrdlog59udz2)).

-----

**Alucinações de Inteligência Artificial e Impactos em Produção**: Daniel Gonçalves e Manoel Jose De Freitas Neto discutem o risco de análises autônomas gerarem problemas críticos, como a aplicação de descontos indevidos. Manoel Jose De Freitas Neto relata um caso real no projeto Factory Collections, onde uma alucinação autônoma enviada à produção aplicou descontos excessivos a clientes sem gerar erros de código detectados no momento, exigindo um portão humano de validação baseado no risco ([01:14:26](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.sbu548a6ix7c)).

-----

**Perda de Conhecimento Estrutural e Riscos de Código Legado**: Daniel Gonçalves levanta o risco de perder o controle do estado da aplicação e o conhecimento arquitetural devido à subida autônoma de funcionalidades, o que criaria dependência de LLMs para a solução de incidentes futuros ([01:16:00](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.z3spuwf2bb79)). Aleff Alves Porto corrobora citando um projeto desenvolvido por cinco meses com codificação automatizada que gerou problemas típicos de código legado, onde alterações em pontos específicos quebravam partes desconexas do sistema ([01:17:17](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.gh80h4mxuxj0)). Manoel Jose De Freitas Neto destaca que problemas semelhantes com PRs alterando múltiplos arquivos já ocorrem no Harness e defende o uso de ferramentas que priorizem a simplicidade e a manutenção de objetos sólidos ([01:18:19](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.ob9isdgnyub1)).

-----

**Mitigação de Custos e Uso de Hooks Determinísticos**: Manoel Jose De Freitas Neto propõe reduzir o uso de prosa e aumentar o determinismo no Harness através de hooks, citando uma pesquisa do Spotify que reduziu custos de cloud code em 90% com ajustes de modelos e ganchos para evitar a releitura de arquivos grandes ([01:21:58](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.g30e4bl2zk3)). Manoel Jose De Freitas Neto detalha testes realizados em arquivos com mais de 1000 linhas, nos quais o armazenamento em cache via hooks reduziu o custo de leitura em 50% ([01:23:12](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.cvpb82q6xjea)).

-----

**Uso de Protocolos MCP para Otimização de Tokens**: Mateus Teixeira Castro compartilha a experiência no projeto Collections de utilizar um Model Context Protocol (MCP) em conjunto com a aplicação para lidar com chamadas de endpoints e consultas de banco de dados, reduzindo o custo de tokens e elevando a resolução de chamados ([01:24:28](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.2hznk2g392pi)). Mateus Teixeira Castro e Manoel Jose De Freitas Neto discutem a definição prévia de subagentes com modelos específicos como o Sonnet para maior eficiência e a criação de um MCP para o Harness que expõe ferramentas de busca semântica e sintática baseadas em scripts Python determinísticos, citando o projeto Serena ([01:25:49](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.6cgq3jmgykha)) ([01:30:28](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.5k8hvysr0gfq)).

-----

**Previsão de Tamanho de PR e Classificação de Riscos**: Daniel Gonçalves e Manoel Jose De Freitas Neto debatem a criação de um processo de descoberta e spikes para a classificação de PRs ([01:33:43](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.qy20y3niiw3e)). Manoel Jose De Freitas Neto sugere integrar o Harness para prever o tamanho de uma funcionalidade por meio do analisador de currículo, permitindo que features grandes sejam divididas no momento do planejamento. Aleff Alves Porto aponta que a regra de dimensionamento por contagem de linhas de código pode ser implementada de forma determinística diretamente no Harness ([01:36:12](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.r2m9jwcwjlx0)) ([01:38:40](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.dg0nmz7yp51n)).

-----

**Prevenção de Acoplamento e Conclusão da Reunião**: Aleff Alves Porto sugere explorar a ferramenta Sensei, que utiliza grafos para evitar o acoplamento excessivo de código e impedir que o projeto se torne inviável de manter ([01:41:36](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.yli0b9beypal)). Daniel Gonçalves encerra a sessão de brainstorming avaliando positivamente as discussões e ressaltando que os insumos gerados servirão para subsidiar priorizações futuras conforme as necessidades do projeto avancem ([01:43:18](https://docs.google.com/document/d/1UF691tpEmwOUNSojN2nwc9EifkUixNbD2geCz6ii8us/edit?ouid=108913238464406425154#heading=h.ghrsuat6111t)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gQPHS5oGxYhxMteXoX4HDxIXOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 16, 2026

## **\<Brainstorming\> AI Factory Software Development - Transcrição**

### **00:00:40**

  

**Manoel Jose De Freitas Neto:** Sì.

**Aleff Alves Porto:** Fala, Manu.

**Manoel Jose De Freitas Neto:** E aí, meu querido, como que você tá?

**Aleff Alves Porto:** Ah, tô bem demais. Você cestou,

**Manoel Jose De Freitas Neto:** Tô bem, mano.

**Aleff Alves Porto:** né, velho? Uh,

**Manoel Jose De Freitas Neto:** Boa,

**Aleff Alves Porto:** até um banho ali agora.

**Manoel Jose De Freitas Neto:** velho. Que é isso? Que coisa boa. Eu preciso falar, eu preciso, preciso demandar um negócio aí pro pro Daniel, velho. Como é que ele marca reunião 9 horas?

**Aleff Alves Porto:** 9 horas, pô. Que isso? Nem ele conseguiu tá aqui.

**Manoel Jose De Freitas Neto:** Tô tomando,

**Aleff Alves Porto:** Nóvel.

**Manoel Jose De Freitas Neto:** tô tomando café aqui ainda, velho.

**Aleff Alves Porto:** Não, isso aí é sacanagem, velho. Sério mesmo.

**Manoel Jose De Freitas Neto:** Não, se ele se ele, se ele se ele se ele não chegar em 2 minutos, eu saio da reunião, falou: "Esperão você tempo de mais.

  
  

### **00:02:27**

  

**Aleff Alves Porto:** Tchau, Dani. Sério mesmo, pô. Ah, mas tá bom. Tomei até um banho ali. U, a reunião tá marcada que 2 horas. Falei que tem que tá, tem que tá acordado. É bom. E no mais

**Manoel Jose De Freitas Neto:** mano por aí. Como é que vocês estão? Como é que você tá?

**Aleff Alves Porto:** bem, muito bem.

**Manoel Jose De Freitas Neto:** Tá, você tá curtindo aí trabalhar com ti?

**Aleff Alves Porto:** Oxi, o xi é da hora, pô. Prendendo ele ali aos poucos, né? Arquiteturinha ali da hora. Já aprendi como é que faz o merge, que eu achei que era só, era só, quer dizer, o deploy, né? Achei que era só mergiar.

**Manoel Jose De Freitas Neto:** PR, né?

**Aleff Alves Porto:** Depoy para pro tem que ser manual ali, né? É boa. Dá, tá dando para testar umas paradas aqui.

  
  

### **00:03:28**

  

**Aleff Alves Porto:** Aí ontem, ontem começou a pipocar uns alarmes, só que tá rolando tipo uma parada assim, quando sobe um pó de novo, as reviews que chamam os MCPs do do Gira ali entra tipo em time out, sabe? Eu tô vendo como é que eu ajo essa p\*\*\*\* aqui.

**Manoel Jose De Freitas Neto:** Mas E aí,

**Daniel Gonçalves:** Yeah.

**Manoel Jose De Freitas Neto:** daí você você viu um trem que eu que a gente

**Aleff Alves Porto:** Fala, Dani

**Manoel Jose De Freitas Neto:** subiu no no Harvas,

**Aleff Alves Porto:** do Acho que não.

**Manoel Jose De Freitas Neto:** ó, dá uma olhada do SPR aqui, ó. Aqui foi uma ideia do do Aurelio.PRque o Dan criou recentemente. Se você for ali na incômicos, tem a descrição da ISO todinha, só que sepada, só que colapsada, saca? Porque aixo tava a iso tava grande demais, a o per tava ficando grande demais para pro humano ler.

**Aleff Alves Porto:** Entendi.

**Manoel Jose De Freitas Neto:** Só que eu acho a a descrição desse do jeito que tá aí agora, o bote consegue ler e o humano consegue ler também, tipo num resuminho, sabe?

  
  

### **00:04:47**

  

**Aleff Alves Porto:** Ah, entendi.

**Manoel Jose De Freitas Neto:** Aí desse jeito não precisa de de integração com gira porque tá tudo aí, né?

**Aleff Alves Porto:** Entendi. Talvez o o Chino precisa ir no gira mais, né? Nem precisa, né? A descrição tá aqui no velho.

**Manoel Jose De Freitas Neto:** Nem o chem o velador.

**Aleff Alves Porto:** Boa, hein?

**Manoel Jose De Freitas Neto:** Põe dedo,

**Aleff Alves Porto:** Hum,

**Manoel Jose De Freitas Neto:** pô.

**Aleff Alves Porto:** entendi. Fica escondidinho aqui da hora.

**Daniel Gonçalves:** Ficou bom mesmo, hein? Inclusive, acabei de ver que o XI fez apontamentos nessa PR aí.

**Manoel Jose De Freitas Neto:** Mas o o zelador já colocou lá, você viu? Já fez já fez até coisa também, só que ele ele passou do do ele passou do ponto ali.

**Aleff Alves Porto:** Ele fez mais de duas reviews, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Aleff Alves Porto:** É, eu ainda não fiz, eu não vi nenhum PR que ele conseguiu aprovar.

**Daniel Gonçalves:** É porque dois eu acho que é muito pouco,

  
  

### **00:05:48**

  

**Aleff Alves Porto:** pensando,

**Daniel Gonçalves:** né?

**Aleff Alves Porto:** é, eu tô pensando em aumentar esse trem ou a gente definir tipo um limite de custo, né? O quê?

**Manoel Jose De Freitas Neto:** É, eu acho Yeah. Tem que ser que nem o time, mano. Tem que ser curto também.

**Aleff Alves Porto:** É, acho que eu vou dar uma olhada nisso então, porque duas só é muito pouco.

**Daniel Gonçalves:** Não sei se dá ali pra gente fazer uma inferência tamanho do PR, quantidade de de reviews.

**Aleff Alves Porto:** Eu acho que dá, viu?

**Manoel Jose De Freitas Neto:** Ah, não sei, velho.

**Daniel Gonçalves:** Ка.

**Aleff Alves Porto:** Mas a questão é o custo também,

**Manoel Jose De Freitas Neto:** Porque não é,

**Aleff Alves Porto:** né? F.

**Manoel Jose De Freitas Neto:** entendeu? Se a gente só só se a gente conseguir, sei lá, separar os modelos, sabe? Sei lá, usar um high que é baratinho, ou um Luna Luna 5.6 ali ou seis para fazer isso daí, porque senão porque só essa inferência aí que o dinheirinho, né?

  
  

### **00:06:49**

  

**Aleff Alves Porto:** É.

**Manoel Jose De Freitas Neto:** Ele já vai ter que ler o modelo inteiro, né? o PR inteiro. Aí depois ele vai ter que reler e assim por diante.

**Daniel Gonçalves:** E Mateus

**Mateus Teixeira Castro:** Opa, perdão aí atrase o PC não tava conectando nada aqui, não tava os monitor conectando. Tive que reiniciar tudo aqui.

**Daniel Gonçalves:** Ah,

**Manoel Jose De Freitas Neto:** Tá tudo bem.

**Daniel Gonçalves:** tranquilo.

**Aleff Alves Porto:** Opa, Mateus.

**Daniel Gonçalves:** Bom, pessoal, eu chamei o Mateus aqui porque ele já começa conosco. O dia oficial é hoje, só que eu falei: "Ah, vamos partir de segunda, né?" Mas aí eh,

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** a gente já tinha essa agenda de brainstoring aqui. Aí fal se quiser participar às vezes mais com convite, mas se quiser contribuir também. Eh, sou bem bem-vindo. Eu não sei se vocês já se conhecem, mas Mateus, Manu, Alef, eh, não sei se já conversaram antes, mas quiser se apresentarem rapidinho aí para ele e Mateus se apresentar também.

  
  

### **00:07:59**

  

**Daniel Gonçalves:** Tá

**Manoel Jose De Freitas Neto:** Começa aí a você fala aí o quanto tempo você tá de Credit. Tá no bloco seu.

**Daniel Gonçalves:** mutado.

**Manoel Jose De Freitas Neto:** Você tá no mundo só tira do mudo primeiro aí.

**Aleff Alves Porto:** p\*\*\*\*, mano. Tô falando aqui sozinho, então. Ô, e aí, Mateus? Prazer. Eh, Alif aqui, né? Eh, acho que a gente nunca conversou,

**Manoel Jose De Freitas Neto:** M.

**Aleff Alves Porto:** mas eu acho que eu já vi algumas postagens suas em algum lugar. Eh, tô aqui na Factory. A gente tá aqui, acho que desde março, né? Na Creditas eu tô desde junho do ano passado. Eh, já passei ele por alto e autor fim. Ã, sou mineiro. Ai, casado, tenho 30 anos. Ahã. Falar de hobby, cara, eu não sou muito de hobby, eu não tenho uma coisa específica, mas meus tempos livres ali, eu tô tô sempre fazendo um churrasquinho, tomando a cerveja, mais para descontrair mesmo.

  
  

### **00:09:07**

  

**Aleff Alves Porto:** Gosto de ficar em casa, ver filme, séries. Basicamente é isso. Precisar de mim aí, só chamar no Slack. É isso.

**Mateus Teixeira Castro:** É mineiro. Da onde?

**Evandro Chimatti de Camargo:** filme mandar um agente. E aí, pessoal?

**Aleff Alves Porto:** Ô, eu sou de de BH, não, né? Eu moro em Brité, mas é do lá de de Belgica.

**Mateus Teixeira Castro:** Mano, então não sou Luizinho, então não,

**Aleff Alves Porto:** Você é de Brité também?

**Mateus Teixeira Castro:** eu sou de Santa Luzia. É região de BH ali.

**Aleff Alves Porto:** Ah, não. Metropolitano aqui. Legal. MSpace.

**Mateus Teixeira Castro:** É, moro, moro próximo ao backpace.

**Aleff Alves Porto:** Ah, legal. Ah, então

**Evandro Chimatti de Camargo:** Dominado pelo pão de queijo e cafezinho aqui.

**Daniel Gonçalves:** tem três contra dois aí, ó.

**Manoel Jose De Freitas Neto:** Pô, velho. E eu, eu sou eu sou cearense, mano. Pelo menos aqui a gente tem queijo também, né?

  
  

### **00:10:00**

  

**Evandro Chimatti de Camargo:** Diversidade.

**Manoel Jose De Freitas Neto:** Se ferrou,

**Evandro Chimatti de Camargo:** Universidade

**Manoel Jose De Freitas Neto:** não, eu sou de zero. Nome bonito, né? Mas ô, você termina, termina aí, chama, chama, chama alguém aí.

**Aleff Alves Porto:** Ah, vai segue tu, hein? Já, já tá com a voz aí.

**Manoel Jose De Freitas Neto:** Ô, Mateus, prazer de novo, mais uma vez trabalhando junto aí. Muito feliz estar aqui novamente. Eh, já me conhece, mas prazer. Gosto muito de dançar, jogar videogame, capino. E, pô, é isso, pô. Faz dois anos que eu tô na acreditas. Vamos, vamos trampar a massa aqui. Aqui na minha, eu moro, eu moro hoje no Ceará, então é muito calor. Pouco calor aqui. Pouco calor. Às vezes tá frio, quando tá 24º assim, tá um friozão gostoso.

  
  

### **00:10:58**

  

**Manoel Jose De Freitas Neto:** Eh, e aqui também tem de queijo. A gente gosta do queijo qual demais. Dia vou levar um queijo qual para vocês. Uma peça de queijo quem o Dan levou muitos.

**Mateus Teixeira Castro:** Eu jurava que você morava em São Paulo.

**Manoel Jose De Freitas Neto:** Não, três meses atrás eu morava.

**Mateus Teixeira Castro:** Ah.

**Manoel Jose De Freitas Neto:** Eu morava e eu me libertei,

**Mateus Teixeira Castro:** M.

**Manoel Jose De Freitas Neto:** graças a Deus. Hoje eu sou devoto de Patricísa. E aí, às vezes, às vezes você vai escutar aqui que eu roco por Patric alguma coisa dar certo, ele ajuda a gente. E é isso. Fala aí, fala aí.

**Daniel Gonçalves:** Pô, eh, você trocou uma ideia ontem, né, Mateus, mas também sou mineiro. Eh, morei em BH até ano passado, retrasado, não é verdade? Só que eu sou natural da cidade que eu tô morando hoje em dia, que chama Bambui, que da verdadeira capital de Minas.

  
  

### **00:12:01**

  

**Daniel Gonçalves:** pessoal só não não sabe ainda, mas eh eu vi uma notícia que o esse novo governador que foi eleito aí, ele de Minas, ele tava querendo mudar a sede, na verdade ele tava querendo fazer governo de Divinópolis, que é uma cidade da região metropolitana daqui de Minas, aí de de Bambuí que eu falo. Aí eu brinquei que daqui a pouco vai ter uns ministérios, algumas coisas aqui em Bambuí, então a cidade vai começar a crescer, sabe? Mas o Tono, acreditase, tem 2 anos e 6 meses. Eh, entrei no time de communication como é desde janeiro, eh, eu tô com a L das Factories aí agora desde junho, julho, oficialmente julho, acho, na verdade, desse ano que eu tô como business owner da factory aqui de software development também. E de hobbies eu tenho parecido com o do ALF também de um churrasquinho, uma cerveja de vez em quando. Eh, tem um hobby meio caro que é Colena Avenil, que queria depois eu me arrependi, só que aí agora que já tem também não vou desfazer. Aí gosto bastante de música mesmo,

  
  

### **00:13:28**

  

**Manoel Jose De Freitas Neto:** Так.

**Daniel Gonçalves:** fico pesquisando, ouvindo muita coisa diferente. E acho que é isso. Aproveita que chegou aí, Evandro, que você comenta aí.

**Evandro Chimatti de Camargo:** Pera aí que eu vou vou trocar aqui para conseguir abrir a câmera. Só um segundinho. Certo. Ó um instantinho só. Ah, aberta. Tá. Yeah.

**Evandro Chimatti de Camargo:** Pronto, tão me vendo, né? Bom dia. E aí aí, pessoal, tudo bom? Bom, eh, meu nome é Evandro. Eh, eu eu sou aqui do interior de São Paulo, cidade de Rio Claro, próximo de Campinas. Ã, provavelmente vocês me conhecem um pouquinho, tava aqui na factory desde o comecinho também. Ah, saí agora de volta, né? Voltei para falar um deixo que a minha casa aqui no Acreditas. Tô aqui, não acredito tem mais ou menos um um ano e um mês agora.

  
  

### **00:14:26**

  

**Evandro Chimatti de Camargo:** Acho que um ano e um mês. Hã, é isso. Trabalho já com Develops há uns bons 10 e algum tantos anos. Então é natural que eu quis voltar pr pra Foundation. Ah, cara, de hobby, deixa eu ver. Eh, eu acho que eu meio que misturo um pouco o trabalho hobby, porque eu acabo gostando muito do que eu faço. Então, nas horas vagas eu acabo mexendo com homeelb. Eu faço umas coisas retardadas, né? Ã, drogaming, gosto bastante também. Eh, jogos no geral. Hã, cara, tem uma coisa que eu adoro, é não sair de casa, mas assim de vez em quando eu saio, né? Porque não tem como. E minha esposa fica louca com isso. Mas pode passear também, sair um pouquinho com ela, viajar quando estou realmente de férias é bom, né? Mas eu só não gosto de sair de casa para resolver problema, porque daí é chave.

  
  

### **00:15:31**

  

**Mateus Teixeira Castro:** É, realmente não gosto de sair para resolver problema não. Boa apresentar um pouquinho também. Bom, eu tô na acredit que de julho. É, eu entrei em julho do ano passado de 25. Aí eu entrei para na época o time de payments, na época meu maior no how era parte de app mobile, acabei tendo uma carreira muito tempo em focada em reactate, mobile. E aí eu vi para Creditas, só que eu sempre gostei muito de estudar por fora algumas coisas. E aí eu estudava a parte de Igo, que já estudei bastante, já estudava antes, eh, por influência de de um amigo meu. Então ele me influencia e falou: "Pô, velho, ess parada de reactive aí vai acabar, mano. Muito focado nessa parada não, que vai estudar i e tal." E aí eu comecei curtir para caramba. Então hoje meu hobby ali, igual o I falou, meu hobby também acaba misturando um pouco com o meu trabalho. Eu não sei se vocês acompanharam ali, mas time de collections onde eu tava antes, a gente entregou a plataforma de catelhot, que é uma plataforma multiagentes ali que para resolução de chamadas.

  
  

### **00:16:51**

  

**Mateus Teixeira Castro:** Então assim, eh, eu usava aquilo ali como um la um laboratório de estudo, então ficava até mais tarde assim trabalhando, estudando. E aí eu até falo pro pessoal, fala: "Pô, posso meu projeto agora aí toma cuidado que eu tenho carinho por ele igual um pai por um filho, então vou ficar olhando os PR lá para enchir o saco lá. Eh, mas tirando isso, parte de hobby assim que eu tenho, eu gosto muito de carro, então eh intenção aí vendi meu meu carro que eu tinha, tô com intenção de comprei um outro, mas agora tô com intenção de pegar um outro carrinho mais velho. Aí eu gosto de carro antigo, então tenho que pegar um para reformar e gosto de esporte também. Então gosto muito de esporte. Eu hoje eu tô na pira do do Crossfit e, pô, tô querendo pegar um gol. Se pira é gol. Meu pai tinha um gol quadradinho e eu era louco com ele. E aí eu falava com ele, falou: "Pô, não vende o carro, não, vende para mim. Eu tive até uns 15 anos.

  
  

### **00:17:50**

  

**Mateus Teixeira Castro:** E aí ele falou: "Não, eu vou vender para você". Aí pegou, vendeu pro outro cara. Tipo, mano, o cara era, o carro era muito bonitinho.

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** M.

**Mateus Teixeira Castro:** Aí ele vendeu pro cara lá. O cara ficou duas semanas com carro bateu no poste PT no cara. Pô, tivesse deixado o carro comigo aí, ia ficar com carro aí para cima. Então aí agora tô na pira de tentar comprar um parecido, tentando achar um igual, mas tá difícil achar, tá muito caro. Eh, outro R tava falando, eu gosto de esporte, então a esporte da vez que eu tô agora eh fissurado é Crossfit e LPO, que é o levantamento de peso, levantamento de peso olímpico.

**Daniel Gonçalves:** Вот.

**Mateus Teixeira Castro:** Então participei do campeonato no último mês, fiquei até bem colocado ali para que não que não praticava esse esse esporte. Ah, comecei praticamente pouco tempo, participei da competição porque até bem colocado, ganhei uma medalhinha ali, então briestes não podem ouvir falar que vou participar de alguma coisa no campeonato.

  
  

### **00:18:47**

  

**Mateus Teixeira Castro:** E é isso, tô indo entrando pro time de factory agora aí espero conseguir ajudar o pessoal aí.

**Daniel Gonçalves:** É competição de esporte, eu sou da existência, eu só como compito comigo mesmo, mas muito legal. Vários hobbies aí. Eh, pessoal, tem, veja se vocês estão conseguindo acessar esse Miro. Preparei uma dinâmica pra gente fazer esse brainstorming. Eu tentei pegar um link que move para onde vocês tinham que cair, que é

**Evandro Chimatti de Camargo:** Como a sessão funciona?

**Manoel Jose De Freitas Neto:** É, eu não, eu não caí ali.

**Daniel Gonçalves:** tentem achar o brainstorm 16/10 aí.

**Evandro Chimatti de Camargo:** Ó, só clicar no Daniel ali na nos usuários também. Aí você já segue.

**Manoel Jose De Freitas Neto:** Um segundo. Uh.

**Daniel Gonçalves:** Achou.

**Evandro Chimatti de Camargo:** Achou.

**Daniel Gonçalves:** Vou compartilhar a tela para explicar. Então, a ideia desse brainstorming, ele é foi até uma ideia do Manu, na real, da gente fazer periódico, tipo uma vez no mês, pra gente poder debater ideias disruptivas, né, em relação a uso de EA dentro da Creditas ali para o nosso ciclo de desenvolvimento software, mas também de produto ali com na para Discovery, enfim, Aqui é o momento pra gente poder discutir coisas que não necessariamente estão no roadmap.

  
  

### **00:20:59**

  

**Daniel Gonçalves:** Eh, e na verdade a gente poder discutir coisas que eventualmente a gente pode pensar, será que daria pra gente colocar isso aqui no roadmap, né? Tipo, que ganho que a gente poderia ter dentro da da Creditas em respeitar isso? Acho que eh imagino que vocês também façam bastante estudos, leituras eh de outros temas relacionados a IA e talvez eh não tenham tanta oportunidade de trazer a essas ideias para cá. Eu acho que o brainstorm é mais para isso, né? pra gente poder expor algumas ideias, algumas iniciativas e eventualmente a gente ver se encaixa dentro do objetivo que a gente tem, mas também a gente poder eh conar isso facilita também, né, da gente fazer algumas side quests, coisas desse tipo e e a gente poder discutir para tirar as ideias do lugar também, né? Aí, como esse é o primeiro, aí pra gente não sair muito do zero, aí eu queria rodar essa dinâmica pra gente partir de um ponto zero. Aí as próximas a gente pode fazer ou nesse formato ou num formato diferente também, mas é mais pra gente começar aí aqui, só trazendo uma visão pro Mateus, que eu acho que ele não tinha visto ainda eh essa visão de futuro do que a gente vê.

  
  

### **00:22:19**

  

**Daniel Gonçalves:** Acho que talvez o EV também não. Não sei se já viu dessa eh esse fluxo aqui especificamente, mas uma visão de praia do que que a gente enxerga dentro da acreditas ali de fluxos eh com IA, fluxos autônomos, né? Eh, é um, claro que tem uns pormenores entre cada fluxo, mas ele no geral ele é isso aqui, né? Idealmente, um time de produto, eh, seja ele de prateleira, ali de customer facing ou um time de plataforma, de infraestrutura, eh, para ele começar a trabalhar em alguma atividade, eh, ele em teoria aí, em teoria, porque não acreditas nem todo o time é muito bom em fazer isso, precisa definir um KPI que quer perseguir ali, né? Tipo, tem um indicador de algum produto, algum indicador de negócio ou um conjunto de indicadores que aquele time tá disposto a mover num quarter, num trimestre, no semestre, no ano, enfim, eh, o lado estratégico da empresa que precisa ser perseguido. Aqui é essa etapa do KPI definition. Aí depois que define, ah, beleza, é qual o poter que a gente precisa mover, aí vai para uma etapa de discovery que é de negócio engenharia.

  
  

### **00:23:44**

  

**Daniel Gonçalves:** político tem o o universo de discover al lead para entender tendências de mercado, oportunidades, eh de negócio também, tipo entender, ah, que tipo de tecnologia a gente pode usar, fornecedor, Oh. ferramenta. Eh, então existe um discovery tanto de negócio quanto de engenharia ali para entender as oportunidades para poder mover o KPI que foi definido aqui. Eh, tem a etapa de experimentação. Eh, ela tá em um cor diferente porque ela é uma etapa, digamos, opcional, né? Tipo, nem toda eh evolução e melhoria ela tem que passar por um experimento AB, mas ela pode passar, que aqui também vai definir, né? se for um experimento, tipo, qual que é o baseline, qual que é o o limite ali daquela métrica, tipo o que que aquela pessoa aquele time quer provar com aquela modificação. E aí depois tem etapa de prototipação de interface building, né? Isso aqui às vezes a gente fica muito atrelado a produtos que têm interface gráfica, né, com aplicativo, com tela, só que produtos também que são de plataforma, de infraestrutura, eles também tm a interface a ser construída, né?

  
  

### **00:24:54**

  

**Daniel Gonçalves:** Seja uma CLI, seja uma API, um tópico de CAFCA e afins, ele tem interfaces, né? Tipo, fazem interfaces com outros produtos. Aí depois que passa por essa prototipação interface building, aí vai para eh o definition ofred, que é quando, beleza, esse aqui é o card do gira pronto para ser de fato eh desenvolvido ali, entrar na esteira de desenvolvimento. Quando o C do G ele tá pronto, né, ele tem os critérios de aceite, tem os cenários, tem a definição ali, aí ele entra no development dup, que é hoje onde o o harness, quando a gente chama o harness ali, é onde ele tá mais atuante hoje. A gente já tem alguns comandos que estão eh fazendo alguns papéis aqui de discovery, prototipação e interface building com design system também. Eh, só que os principais, né, que os devs utilizam hoje tá dentro desse development club, né, que aí tem n coisas aí que eu acho que todo mundo já conhece. Imagino que o Mateus também já esteja conhecendo um pouco sobre o Harness MD, que ele faz n coisas ali para eh durante o desenvolvimento, né?

  
  

### **00:26:05**

  

**Daniel Gonçalves:** Ele tem fluxo de autocorreção, fluxo de guard raios e afins que ele tem loops ali acontecendo. E o a revisão por IA, né, tipo com X e o Autofix con zelador, ela tá aqui dentro desse development troop também. Uma vez que a gente eh o PR tá aberto, né? Na verdade, o PR tá foi mergeado, né? Tipo, ele na verdade quando ele foi aprovado, né, tipo, ele, isso aqui é uma etapa que ainda tá sendo construída, né, pelo time ali de foundation, que é um fluxo de preview, né, acho que não sei se todos já tá um fluxo homologado para todo mundo. Sei, talvez até o Evandropode me tirar essa dúvida. Eh, que é beleza, né? Tipo, validamos o código por IA e uma IA foi lá e validou o aquele código, né? O XI aprovou depois dos apontamentos eh corrigidos ali com isolador e afins. Aí entra no ambiente de preview, que seria uma homologação, né? Tipo, beleza, a nível de código tá certo e vamos ver se a nível de aplicação aquela alteração, aquela modificação tá certa, né?

  
  

### **00:27:22**

  

**Daniel Gonçalves:** E o Ben preview ele seria mais para resolver esse cenário aqui. E aí, tipo, eh, tem uma etapa do fluxo que aí é mais um momento, né, tipo, que é o do repercare, que é um período ali de 15 dias que, beleza, subimos a aplicação em produção, vamos garantir que ela não quebre, que ela não gerou nenhum incidente, nenhum problema. E caso ela gera algum incidente, algum problema, né, ter algum fluxo ali, isso aqui não tá pronto também hoje em dia, né, que é um hback automático do tipo, ah, eh, subimos uma aplicação nova, ela girou X alerta. se ela for acima ou abaixo do bas line, dependendo da do indicador, né, se é melhor para cima ou melhor para baixo, aí tem uma automação também que passa aquele rollback para um um estado anterior mais estável daquela aplicação. Hypercare, ele é mais olhando para esse cenário, passando dessa etapa e de fato a del a entrega ela tá entra como concluída de fato. E quando é experimentar B, né, tipo também vai ter um momento ali de validação, né, tipo entender ali se aquele experimento ele tá funcionando ou não e tem n coisas ali para validar durante o experimento.

  
  

### **00:28:38**

  

**Daniel Gonçalves:** Independente se é uma entrega comum e ou uma entrega de experimentação AB, eh o produto ele gera sinais, né? Aqui eu peguei exemplos do Mixpen, Data Dog, Bird, pode ser outro, ou qualquer outro gerador de eventos de uma aplicação ali. E a partir desses sinais de produto, eh, a ideia, né, de ter um loop autônomo mesmo é que, igual o zelador já faz hoje, né, ele pega sinais do data Dog, por exemplo, identifica eh possíveis problemas ali e ele mesmo já faz um fluxo de discover, implementação e afins. Eh, esse aqui que é uma linha de feedback, discovery contínuo. E aí, tipo, para pequenos erros, pequenas correções, ter esse fluxo a partir dos sinais ali que atualmente o zelador já faz via data do Dog para algumas explicações. E um outro caminho também que é o outro com review que aí, tipo, beleza, além dos sinais de produto, eu tenho que olhar outros indicadores do produto, outros indicadores de negócio, eh outros pontos ali que é pessoas de negócio, de produto, de engenharia, fazem essa revisão para depois entender, beleza?

  
  

### **00:29:56**

  

**Daniel Gonçalves:** Dada aquela mudança,

**Evandro Chimatti de Camargo:** Tak.

**Daniel Gonçalves:** Se a gente moveu o KPI pro patamar que a gente queria, não movemos, quais oportunidades a gente tem, né? E aí, tipo, de novo, volta para aquele fluxo inteiro, né? Então, eh, a ideia, uma visão de praia de pro fluxo de desenvolvimento de produtos aqui na Creditas, é a gente ter quase tudo isso aqui de uma forma autônoma para pequenas coisas e o humano ele entrando eh não como exceção, mas tipo mais para construir coisas novas e coisas mais repetitivas, coisas mais são correções ou pequenas melhorias. eh ter esse fluxo autônomo ali funcional, independente se é mais para eh mais pro fluxo aqui de de feedback ou pro de oportunidades. E aí, Or, beleza?

**Aurelio Saraiva:** E aí, tudo bom?

**Evandro Chimatti de Camargo:** Eh,

**Daniel Gonçalves:** Mandar o link do Miro aqui, você acessa aí.

**Aurelio Saraiva:** Valeu,

**Daniel Gonçalves:** Eh, quanto a esse flux, eh, vocês entenderam, tipo, concordam, discordam?

**Evandro Chimatti de Camargo:** Cara, acho que eu entendi. que na pior das hipóteses no meio levantar a mão e fecha o saco.

  
  

### **00:31:26**

  

**Daniel Gonçalves:** Não. Beleza. Aí a ideia aqui para pra gente fazer a dinâmica, eu queria pegar eh para todas as cada um desses cards aqui, né, desses quadrados retângulos, eles têm o seu microuniverso de problemas e soluções ali para serem resolvidos. para esse brainstorming. Eh, eu não queria focar tanto no momento em upstream, porque eu acho que talvez seria bom trazer a Carol ou outras pessoas de produto ali pra gente, eh, fazer o brainstorming juntos. Eh, eu acho que para hoje, né, dado forum que a gente tem, seria interessante a gente fazer o do downstream. Eh, aí o que que eu pensei para cada um desses fluxos, desses etapas do fluxo, o development loop,

**Aurelio Saraiva:** Ora

**Daniel Gonçalves:** por exemplo, eh, eu acho que aqui vai est o mais quente pra gente, né, que a gente já tá fazendo automações diversas aqui, seja de implementação, de revisão, de, eh, aprovação de PR ali. Eh, a gente tem um tempo para falar o que que a IA poderia fazer aqui que gera valor. Aí a gente pode ser fora da casinha mesmo, tipo coisas que a gente viu no mercado ou ideias mirabolantes que você teve na cabeça, mas talvez a gente não conseguiu aplicar de alguma forma.

  
  

### **00:32:49**

  

**Daniel Gonçalves:** eh a gente usar os sticks aqui e ter um momento para falar sobre eles. Eh, aí depois a gente tem um momento para falar o que que pode dar errado nessa etapa hoje como ela está ou se a gente automatizar, que é do tipo daqui 4 meses, quando esse cara aqui tiver 100% autônomo, que tipo de de caca que pode acontecer, que pode quebrar coisas, pode gerar incidente, pode, sei lá, aqui também a gente pensar no eh a gente pode ser extremista também no lado tipo do que que pode dar errado do tipo Sérgio bater na nossa porta aqui e falar corrige aí porque deu zebra. Eh, e uma outra etapa é aí aqui vocês não precisam ter resposta para tudo também, né? Mas eh trazer alguma visão, gente, porque que vocês têm estudado ou testado que pode fazer uma dessas oportunidades acontecer ou evitar um dos riscos que a gente foi pontuando ali, sabe? Aí a ideia é fazer isso com cada uma, eh, development loop, preview, hyperc, eh, delivery e os sinais de auto. Mm. Eh, queria ver o que que vocês acham da ideia.

  
  

### **00:34:19**

  

**Manoel Jose De Freitas Neto:** Cara, achei massa para caramba, tá?

**Daniel Gonçalves:** Vamos ver se funciona então.

**Aurelio Saraiva:** É,

**Daniel Gonçalves:** Aí eu acho que é legal a gente

**Aurelio Saraiva:** eu preciso, eu preciso sair da metade, tá gente? Para dar uma acompanhada aqui, mas tem conflitos aí.

**Daniel Gonçalves:** tranquilo. Aí eu acho que vou precisar. Ah, hoje eu tô conseguindo colocar privado. Deixa eu

**Manoel Jose De Freitas Neto:** Já tava tudo segurado aqui

**Daniel Gonçalves:** conseguem ler o que eu escrevi? Não, né? Adicionado.

**Manoel Jose De Freitas Neto:** Да.

**Daniel Gonçalves:** Boa aí. Eh, colocar um timer.

**Mateus Teixeira Castro:** Então tô conseguindo pegar o adesivo de novo.

**Daniel Gonçalves:** Ué, mais alguém com esse problema?

**Evandro Chimatti de Camargo:** Aqui de bom. M.

**Mateus Teixeira Castro:** É porque o meu tá como, tem que solicitar acesso de edição. Ah, não, pera aí.

**Manoel Jose De Freitas Neto:** Pega, pega,

**Mateus Teixeira Castro:** O meu tá não,

**Manoel Jose De Freitas Neto:** pega algum e copia e cola para ver Funciona.

**Mateus Teixeira Castro:** eu não consigo, eu consigo só ler, visualizar, não consigo editar ele.

  
  

### **00:36:07**

  

**Daniel Gonçalves:** Você pediu acesso que aí eu consigo aqui

**Mateus Teixeira Castro:** Ó, tá falando aqui, você é comentarista nesse board, você tem acesso de leitura e comentário de créditas. Para colaborar nesse board, precisa ter acesso à edição. Aí na hora que eu clico para solicitar acesso, me joga lá para para Iebem abrir chamada para IABEB.

**Daniel Gonçalves:** deixa eu pegar o link aqui.

**Manoel Jose De Freitas Neto:** Põe uma senha,

**Aurelio Saraiva:** Você você realmente tá logado ou

**Mateus Teixeira Castro:** Top. Eu tenho logado

**Aurelio Saraiva:** assim?

**Manoel Jose De Freitas Neto:** põe uma senha no no e manda pro e manda pro Mateus.

**Daniel Gonçalves:** É, vou

**Mateus Teixeira Castro:** aí.

**Daniel Gonçalves:** Tenta de novo aí, Mateus.

**Mateus Teixeira Castro:** Agora consegui.

**Daniel Gonçalves:** Ah, ué.

**Mateus Teixeira Castro:** Não sei o que aconteceu aqui.

**Daniel Gonçalves:** Enfim, o importante é conseguir

**Manoel Jose De Freitas Neto:** Vou fazer a da vez. Vou colocar uma música pra gente pra gente ficar fazer fazer a dinâmica.

**Evandro Chimatti de Camargo:** Coloca a versão de uma hora, por favor,

**Mateus Teixeira Castro:** Mano,

  
  

### **00:38:12**

  

**Evandro Chimatti de Camargo:** mano.

**Mateus Teixeira Castro:** um ponto rápido, não, uma vez eu fui falar sobre o peão da Casas Bahia da Casas Bahia não, o peão da casa própria. Eu tava num ciclo assim de pessoal mais novo. E aí eu falei: "Pô, velho, isso aqui tá igual eh estava jogando alguma coisa, eu falei: "Agora é o peão da casa própria". A galera não sabia o que que era isso. E eu falei: "Mano, não, não é possível que vocês nunca viram isso. A galera mais nova não sabe que é um peão da casa própria. Eu acho que eu nunca me senti tão velho na minha vida igual nesse dia. É, eu tô realmente eu tô idoso para caramba.

**Manoel Jose De Freitas Neto:** Não, agora, agora vou fazer, vou fazer uma música mais mais suave. Eu

**Mateus Teixeira Castro:** É para fazer todos os os quadros ou salvo por enquanto?

**Manoel Jose De Freitas Neto:** entendi que é só da vela lup, né?

**Mateus Teixeira Castro:** Não. Então, mas é tipo o o que a IA pode fazer para gerar aqui que gera valor, o que pode dar errado e o que eu tenho estudado?

  
  

### **00:41:00**

  

**Daniel Gonçalves:** É, a ideia era falar do verdinho primeiro,

**Mateus Teixeira Castro:** Ah,

**Daniel Gonçalves:** do que pode gerar valor,

**Mateus Teixeira Castro:** beleza.

**Daniel Gonçalves:** mas se veio a ideia na cabeça e não quer perder, pode preencher de outro dentro. Amen.

**Mateus Teixeira Castro:** 자.

**Manoel Jose De Freitas Neto's Presentation:** Oh. Oh.

**Manoel Jose De Freitas Neto:** Vai lá,

**Daniel Gonçalves:** Bom,

**Mateus Teixeira Castro:** Sì.

**Daniel Gonçalves:** alguém precisa quer mais tempo ou podemos

**Manoel Jose De Freitas Neto:** eu tá tranquilo.

**Daniel Gonçalves:** revelar os cards. Compartilhar a tela aqui. Eu pensei da gente agrupar o que fizer sentido que for junto, né? Eh, começando por cima aqui, atribuir a cada find uma confiança medida e não só o rótulo confirmed

**Manoel Jose De Freitas Neto:** Eco.

**Daniel Gonçalves:** plausive. Plaus. Alguém quer comentar?

**Mateus Teixeira Castro:** Oi. Esse eu peguei eh ontem depois a gente trocou uma ideia ali, eu peguei, já tinha baixado o repositório e aí eu comecei a estudar algumas coisas sobre ele, né? E e aí tem um comando que a gente tem ali que é o o find.

  
  

### **00:44:14**

  

**Mateus Teixeira Castro:** O que ele faz é a decisão dele é reportar o achado, né? startar, entende? E o que traria como acertou é a o humano aceitar e corrigir o aceitou e corrigiu o find. Então acho que o que seria da hora pra gente isso já meio que entra também na parte ali do que eu tenho estudado. Eh, porque que eu levantei esse ponto? Eu ter estudado uma eh eu tenho estudado um artigo em paralelo, tenho testado e feito um também que é paraa parte de calibração de confiança de tomada de decisões dos agentes. Então a gente conseguia medir isso. E aí, eu acho que seria interessante a gente ter esse e atribuir a o a cada find uma confiança, né, quanto o quão confiável foi aquele, porque quando a gente chega num certo ponto que a os modelos começam a ter uma confiança a mais, assim, os ag começam já a ter uma confiança maior do que eles ainda estão fazendo, eles acabam não validando se aquilo realmente foi feito corretamente.

  
  

### **00:45:21**

  

**Mateus Teixeira Castro:** a gente conseguir medir aquilo que que foi proposto realmente faz sentido para que para que a gente possa aprovar ali depois ali com o valor.

**Manoel Jose De Freitas Neto:** É interessante isso aí, velho.

**Mateus Teixeira Castro:** Tem um tem um artigo do um um pessoal aqui da da UFMG que eles fizer eles falaram justamente sobre isso, sobre essa o artigo deles é sobre a tomada de decisão do agente na parte conversacional, quando o agente tem já tá já tem uma confiança, como que ele calibra isso e quando que ele começa a tomar decisões sem validar pelo fato que a calibração dele vai tipo a tá com 90% de de apurassok. E aí eles fizeram um estudo mostrando que nem sempre o que ele propõe, se não tiver uma uma uma medida ali, né, uma realmente ali ele ele propõe o correto. Então isso aí acaba os agentes modelos acabam devaneando com isso. Então acho que seria interessante a gente ter ali também quando quanto de confiança a gente teve para aquela mudança ali que ele fez. Vale um estudo sobre isso depois.

  
  

### **00:46:36**

  

**Mateus Teixeira Castro:** Yeah.

**Daniel Gonçalves:** Boa. É, isso aí acho que é pode ser um uma aprimoramento, né, da fat que já existe ali do eh dessa questão relacionada aos findings mesmo, né?

**Manoel Jose De Freitas Neto:** Ja.

**Daniel Gonçalves:** Eh, tenho aqui que é manutenção automática da documentação. Aqui eu tô curioso, é, é documentação técnica, tipo a documentação que vive no development negócio também, né? Quem preencheu? Se alguém tá falando, tá mutando.

**Manoel Jose De Freitas Neto:** Pô, preenchir isso daí, mas me parece que é uma que é uma documentação mais técnica esse daí, mas eu eu eu fico eu fico pensando uma em umas coisas que a fala que a principal documentação é o é o código Угу. Até quando pensando assim no naquele comando que a gente tem do AI Context, eh, na minha cabeça, ele é muito ele ele é muito ele gera muita documentação meio que desnecessário, que fica desatualizada rápido, porque se a gente pega o as boas práticas de do que colocarem cloud ND, a NDB e tudo mais, são coisas mais mais não não precisa colocar o padrão do projeto, o padrão de projeto, não precisa colocar muita coisa por dentro, sabe?

  
  

### **00:48:37**

  

**Manoel Jose De Freitas Neto:** São coisas mais específicas porque o o agente consegue ler o código e entender, né? Então, quando eu fico pensando nessa manutenção automática de documentação, me vem na cabeça que são os fluxos da que são os fluxos que aparecem ali no CRD, que que eles, beleza, podem ser atualizados ali porque a gente tem a gente tá sempre mudando alguma coisa, né? Mas é é isso, velho.

**Aurelio Saraiva:** Eh, ah, negócio manutenção de documentação é um negócio complexo, não tá aqui. Eh, eu acho que tem vários níveis aqui de informação, cara. Eh, documentação de fluxo da aplicação, pode dizer assim, cara, fazer o uma documentação em MarkD é b\*\*\*\*\*\*\*, assim, f\*\*\*-se, não faz não serve para nada. O código sempre vai ser fonte da verdade, nunca o markd, tá? Agora, se eu quero eh criar uma documentação um pouco mais alto nível só sobre a nível de negócio de funcionamento daquela aplicação, OK? ela serve como referência para para documentar, né? Eh, e poderia ser tranquilamente, talvez eh atualizável pelo pelo agente, só que eh como que o agente vai distinguir ainda o que que mudou no fluxo, né?

  
  

### **00:50:15**

  

**Aurelio Saraiva:** Claro, ele consegue saber o que mudou no fluxo, né? Mas como que ele não transforma essa essa documentação aí assim numa uma documentação técnica de representação do código, né, que não vai servir para muita coisa, né? Eh, eu não sei onde que ele vai encontrar esse limar aí de separação, né? E aí tem um terceiro tipo de documentação que tem funcionado muito bem, tá? Eh, no caso, eh, não é aplicação, mas são eh eh documentação, por exemplo, do Microservice t\*\*, tá? Lá eu tenho uma página de documentação de uso da biblioteca, sabe? Então, o próprio agente mantém a própria documentação atualizada à medida que o pessoal vai querer nova novos recursos, novos métodos, né? Mas ele é um processo um pouco mais técnico, é é mais fácil dele conseguir se organizar, né? A mesma coisa a gente usa para outros processos, como por exemplo, eh, documentação do request analyz, documentação do develop, né? E meio que o próprio agente atualiza a documentação em si ali, né? Eh, mas eu eu não sei como isso funcionaria na camada de negócio, né?

  
  

### **00:51:25**

  

**Aurelio Saraiva:** para aplicações que têm acabado de negócio em si, né?

**Manoel Jose De Freitas Neto:** Eu eu só só concordar, cara.

**Daniel Gonçalves:** Deve ter sido, talvez o Evand colocou aqui, deve tá ausente eh para explicitar qual documentação que ele tá falando, mas é, eu acho que tem algumas oportunidades se for para esse nível de documentação, sem ser a técnica necessariamente, né? Porque de fato a técnica deve ser o código, né? tem que ser o código. Eu acho que tem até um desafio do tipo, a gente tem muito, tá meio derramado documentações de de aplicações hoje, né? Tem coisas no Consules, tem coisas no eh no próprio developer Hub, tem coisas que documentações que são canais de Slack que não tem em outro lugar. Então, acho que antes de manter essa documentação automática, qualquer que seja, talvez existe um desafio de padronizar pelo menos o local onde elas devem ficar, né, e qual tipo de documentação também. Eh, mas enfim, é uma uma ideia de talvez dentro do lup a gente se se a gente tá consumindo artefatos para implementar alguma coisa, depois que a gente implementar faz sentido autorizar esses artefatos.

  
  

### **00:53:02**

  

**Daniel Gonçalves:** Eu acho que talvez seja o caminho aqui, né?

**Aurelio Saraiva:** Eh, assim como eh ponto de decisão, tá? O developer hub é o ponto de documentação, tá? Da aplicação, tá? E aí a gente tem outro repositório de creditor que é architectural visualization, tá? E lá tem eh eh mais documentação também. Eh, só que elá documentação um pouco mais alto nível, nível, ou seja, como que eh como que os sistemas se conversam, né? Ou seja, qual que aplicação depende de qual como que isso se relaciona, os domínios de Creditas,né? Tá mais alto nível, né? Geralmente tem lá tem um C4 model e não documentação markd, tá? Eh, e assim confluência, eh, a gente tá chegando à conclusão em vári gente em vários fóruns assim que tá cada vez mais um sustent entá manter, tá? Eh, ele tem se tornado mais lixo de informação do que benefício. Claro, tem coisas que funcionam muito bem, cara. A documentação de people, cara, documentação de pipo funciona muito bem. Documentação de processos de abertura de ticket ou documentação de processo de contrato, eh, como de fornecedor, sabe?

  
  

### **00:54:18**

  

**Aurelio Saraiva:** Mas assim, eh, nistidamente ele tem falhado muito em documentação de de produto, né, até de produto e até de negócio, né, ele funciona muito bem como uma camada de, olha, ou seja, vou criar um grande documento de discovery pra gente iniciar o projeto para debater, né? Eh, mas depois de começar a executado, ele perde valor porque ninguém mais mexe nele, né? Só que até isso eu tô me questionando ultimamente também, porque os próprios PM estão usando HTML do cloud, né, como documentação de discovery também, né? Então gera uma dúvida também até o quanto que o que o Confluência aí tá, eu diria que ele vai sobreviver, tá?

**Daniel Gonçalves:** É, principalmente se for documentações efêmeras mesmo, né? Tipo, eh, esses também eles o o difícil é retomar eles em algum momento, né, tipo para entender histórico, coisa desse tipo. Mas enfim, eh temos oportunidades aqui também. Eh, review, testar modelos open source.

**Aleff Alves Porto:** Ah, fui eu que pus isso aí. Aí já é mais a loucura de tentar testar em algum fluxo modelos abertos, sabe?

  
  

### **00:55:38**

  

**Aleff Alves Porto:** Mesmo que ainda tenham estudos ainda que modelos locais não são tão efetivos, mas eu acho que pode ser um ponto que a gente tenha que olhar também. Pode falar aí, Mat.

**Mateus Teixeira Castro:** Bom, eh, a gente tem alguma coisa aqui já relacionada ao Jeev, alguma coisa assim, ainda não.

**Aleff Alves Porto:** Ainda não.

**Mateus Teixeira Castro:** O que eu acho que talvez seria interessante a gente testar, tipo, a juntar esse ponto que você trouxe, a gente testar modelos eh open source e testar o Dev, que tipo ele é voltado mais para código dele, né? não é uma LLM em si, não gera texto, por se dizer, mas e ele e a gente consegue rodar eles. Eu vi o pessoal rodando ele, até nos próprios podes, né? Então local aqui sem pesar nada. Talvez seria um caso ali que daria pra gente caso de estudo ali. Não sei. Posso estar falando também aqui, alucinando aqui, então. M.

**Daniel Gonçalves:** o JEV e soluções similares, eu acho que ele tem muita sinergia com essa etapa aqui, ó, que é de product signals, que aí ele E dado sinais, ali, né, de mixpin do Dog, ele decide, ah, isso aqui é um bug, isso aqui é um uma melhoria, isso aqui é qual etapa do fluxo que seja e ele jogar aqueles findings pro fluxo certo, sabe?

  
  

### **00:57:12**

  

**Aurelio Saraiva:** É,

**Daniel Gonçalves:** Eh,

**Aurelio Saraiva:** eu acho que tem um card que eu coloquei que ele se encaixa bem nesse ponto aí, tá, Dan? Se quiser, a gente pode até falar dele, que é esse aí, ó, classificação de risco de PR, tá? Eh, esse é o é um negócio que a gente pode fazer no a nível de desenvolvimento, tá? que a gente pode usar o JVS ou qualquer outro tipo de modelo,

**Daniel Gonçalves:** o sea,

**Aurelio Saraiva:** tá? Para classificar qual que é qual que é o risco daquele PR, tá? Se aquele PR tá alterando só documentação, por exemplo, só markdal, cara, eu não preciso de de revisão humana pedir pro C de aula não provar. Se o X aprovou, eu deveria já liberar o M automático. Ele não precisa de pessoa. Ou seja, eu eu elimino o gargalo de review aqui. Se o P tá editando só testes da aplicação, né, como acontece com o zelador, tá em vários casos aqui, cara, por que que eu preciso de um um code de review humano, né?

  
  

### **00:57:59**

  

**Aurelio Saraiva:** E qual que é o risco? O risco é de o quê? Baixar a cobertura de teste, aumentar a cobertura de teste. Qual que é o risco? Sabe? baixíssimo. Então eu acho que a gente tem vários peres aí assim que a gente precisa entender qual que é o nível de classificação de risco, né, para dizer se a gente abre mão de um review humano ou se simplesmente a gente delega pro humano. Pô, tá, esse PR aqui é é um risco alto e esse eu preciso delegar pro humano porque ele tá tocando, por exemplo, no CDTA ou ele tá fazendo uma migraation do banco de dados agora ou ele tá trocando o contrato de uma IPI, de uma IPI risco alto, mexendo no código interno de uma aplicação, sabe? Fazendo um pequeno ajuste lá, cara. Às vezes é o code review do X é o suficiente e manda bala e manda manda para pra frente. Então eu acho que esse aqui a gente tem uma oportunidade boa, tá?

**Manoel Jose De Freitas Neto:** Pô, eu eu a gente já tem essa classificação de risco,

  
  

### **00:58:56**

  

**Aurelio Saraiva:** Não,

**Manoel Jose De Freitas Neto:** em algum lugar.

**Aurelio Saraiva:** porque é um negócio que tem precisa ser criado,

**Manoel Jose De Freitas Neto:** Ah, tá.

**Aurelio Saraiva:** não tem, tá? Eu tava olhando,

**Manoel Jose De Freitas Neto:** Vai aí.

**Aurelio Saraiva:** eu tava olhando algumas possibilidades aqui, né, eh, de ter isso no próprio por request analizer, né, ele definir a classificação, né, e aí ele libera o merge de acordo com a rol 7, né?

**Manoel Jose De Freitas Neto:** É, não, eu pensei, eu pensei exatamente que o o Quest teria alguma coisa ali, mas eh seria muito interessante a gente trabalhar nisso mesmo. Mas eu acho que especificamente do review ali, o tá vai querer falar outra coisa, outras coisas, não só não em relação ao Jeb, né?

**Aleff Alves Porto:** Sim, sim. Talvez algum fluxo ali, talvez o autofix, tipo uma coisa de maluca que talvez subiu um modelo open source as primeiras reviews de algum algum PR ela rodar nesse modelo, caso ele não consiga finalizar as trads, aí ele jogue para um modelo melhor, coisas desse tipo, sabe?

  
  

### **00:59:57**

  

**Aleff Alves Porto:** M. tentar otimizar custo e testar essas.

**Manoel Jose De Freitas Neto:** Mas Pode terminar de falar.

**Aleff Alves Porto:** Pode falar.

**Manoel Jose De Freitas Neto:** Desculpa, desculpa.

**Aleff Alves Porto:** Não, pode ir lá.

**Manoel Jose De Freitas Neto:** Não é que eu tava falando exatamente sobre isso com um dos problemas que a gente tem sobre essa questão é que a gente tá muito ligado a bad rock, tanto no light ll quanto canto. E o bad rock é horrível para para modelos. Então a gente hoje não consegue usar o 5v4, por exemplo, porque o bedrock não existe, não tem ele, tem o V3.1. E a gente seria muito interessante se a gente conseguisse ter ali, outros gateways pra gente ter ter uma melha, né? Acho que o Evandro tava fazendo ali um esquema com o pinhal, mas o Bed Rock ele é muito ruim de modelo, muito ruim de modelo mesmo.

**Daniel Gonçalves:** É, eu acho que assim, eh, open source é sempre bom de usar, né, em questão de custo, até que o Alf comentou, só que eu acho que a gente, esse momento de tipo, ah, vamos refinar o custo do fluxo, essas coisas, eu acho que eh é um momento posterior, sabe?

  
  

### **01:01:14**

  

**Daniel Gonçalves:** Tipo, depois que a gente resolve o problema principal, a gente tá gerando valor, tipo, tá conseguindo, beleza, a gente tá conseguindo resolver eh o problema e tipo, beleza, agora esse aqui tá caro e vamos voltar e tentar otimizar o custo, velocidade e outros pontos.

**Manoel Jose De Freitas Neto:** Mas é, mas é que isso da que isso que eu comentei e a gente fica muito limitado até mesmo na inovação. Se a gente, por exemplo, se a gente quiser usar o J ou L, hoje a gente não consegue por conta que não tem o no backro, sabe? Então assim, a gente tá limitado ao que o bad rock faz, porque tudo nosso tá dentro do badrock. Então a gente não teria que fazer uma certa gambiarra para usar o L. Aí não sei se é tão interessante assim.

**Daniel Gonçalves:** Uhum. Ah, tipo, se a gente vê que tem oportunidade de usar modelos que não estão disponíveis do bat rock, por exemplo, a gente pode trazer esse problema paraas lideranças ali e a gente resolver, sabe?

  
  

### **01:02:21**

  

**Daniel Gonçalves:** É, eh, não vamos nos limitar apenas por conta do bad rock não ter disponível. Se a gente entender que, ah, o que a gente precisa não tá ali, tipo, a gente vai dar um jeito de usar de alguma forma, sabe?

**Manoel Jose De Freitas Neto:** É, eh, eu ia até falar sobre isso contigo depois, porque ali, ó, hoje o próprio Forcano Ele mandou ali um um comentário falando tipo garantir que todas as squads da Factor também teste algum modelo open source, open skin, quen, sic. Só que como a gente tá muito limitado a a A o caramba, mano. A ao B rock. A gente pode até testar essas coisas, mas são os modelos muito antigos, né? Então, por exemplo, tem uma trad aqui que é, mano, o pessoal tá usando Ginai 3.5, p\*\*\*\*, não é nem um 3.8. Não faz nem sentido a gente usar mais 3.5.

**Daniel Gonçalves:** Uhum. Sim, faz sentido. Eh, esse ponto que o Aurélio comentou sair, né?

  
  

### **01:03:37**

  

**Daniel Gonçalves:** Eu acho que vale a gente dar uma olhada mesmo. Eu não sei se a solução é o Jev ou alguma outra, mas essa classificação de PR, ela pode ser relevante lá até na questão do momento de hyper care e tal, né? que pra gente conferir se vai voltar ou não a aplicação. Eh, acho que é é uma boa ideia mesmo. Esse aqui fui eu que pus, acho que é o mais simples de todos, que é tipo conforme as coisas vão avançando, né? Tipo, deve não ter que voltar lá no card do gira para mover ele para dano, para validação e afins. Conforme a o loop vai andando, a gente tem uma um mecanismo ali que atualiza, né? tipo, sem precisar de um algo humano. Eh,

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** e tem uma outra aqui que é criar features pequenas, ajuste simples de texto, layout, etc.

**Manoel Jose De Freitas Neto:** não entendi essa altura não.

**Daniel Gonçalves:** Foi ninguém que tá aí? Não.

**Aleff Alves Porto:** Não.

**Evandro Chimatti de Camargo:** Perdão.

  
  

### **01:04:58**

  

**Evandro Chimatti de Camargo:** Você perguntou qual?

**Daniel Gonçalves:** Criar features pequenas.

**Manoel Jose De Freitas Neto:** Essa última aí.

**Daniel Gonçalves:** Ajuste cinto de texto layout.

**Evandro Chimatti de Camargo:** Ah, tá. Não, o meu foi manutenção automática da documentação.

**Daniel Gonçalves:** Ah, então deve ter sido daurel.

**Manoel Jose De Freitas Neto:** Mas eu eu eu vou colocar essa daí igual no mesmo patamar ali da classificação de risco, tá velho? Porque se p intuito de tomara decisões assim, né? o que é uma futura pequena e o que é assim, a gente vai ter que entender o que é isso, ter que classificar, né? Seria muito interessante que que a gente usasse o para isso, mas voltamos ao mesmo problema do

**Daniel Gonçalves:** da limitação da plataforma que a a gente usa hoje para os modelos, né? Eh, daí acho que a gente, nossa, eh, já são 10:7, né? Não sei se vai dar tempo de passar por todos, mas se a gente concluir esse development loop aqui, eu já tô satisfeito pra gente experimentar o esse brainstorming hoje.

  
  

### **01:06:21**

  

**Daniel Gonçalves:** Eh, aí eu queria que a gente tess tivesse um tempo agora para, beleza, isso aqui são ideias baseadas em no que a gente conhece, do que de como tá o cenário Credditas hoje. É, a gente fazer um exercício do o que que pode dar errado, tipo, extremamente errado, caso a gente automatize, não essas somente essas ideias que a gente deu aqui agora, mas se a gente automatiza o fluxo de development loop, colocando mano como exceção ali e tal, né? Eh, que tipo de zebra pode dar se a gente automatizar perto de 100% isso, né? Aí é a gente tem mais 5 minutos aqui. Vou ver que alguém já pôs coisas ali. Eh, mas a gente ter 5 minutos pra gente poder debater sobre aí. He. M. Так. M.

**Manoel Jose De Freitas Neto:** Pô, aqui eu tenho

**Aleff Alves Porto:** também.

**Daniel Gonçalves:** Bom,

**Aleff Alves Porto:** Всё.

**Daniel Gonçalves:** então acho que Mateus terminou

**Aleff Alves Porto:** Yeah.

**Daniel Gonçalves:** também. Quase fechou a aba errada daí.

**Mateus Teixeira Castro:** Sim. Yeah.

  
  

### **01:11:41**

  

**Daniel Gonçalves:** Aba errada aí.

**Aleff Alves Porto:** อ

**Daniel Gonçalves:** Oh. finalizar aqui. Acho que a primeira foi algo que até o Mateus colocou, né, antes ali. Acho que foi, foi você. Acho que foi, né? Nessa confiança sem medida, não sabemos se um confirmer acerta 95 ou 60% das vezes.

**Mateus Teixeira Castro:** Isso. Eh, eu coloquei esses dois, é, o erro confiante também é meu ali. E aí o erro confiante já entra na parte de da de automação. Então, porque o modelo pode descartar ou ou corrigir o corrige, né, os gastos ali algo com muita certeza e erra, porque ele não tem uma medida ali. Então, e como os erros às vezes a gente tem erros que não são que são mais raros, eh, as métricas acabam caindo e pode dizer que tipo tá tudo bem, o código tá certo, só que por trás pode tá escondendo justamente um erro ali por por trás. Eh, é um caso que também a a pensar se a gente automatizar tudo hoje sem ter essa essa méa métrica aí.

  
  

### **01:13:16**

  

**Daniel Gonçalves:** É, tipo, a gente ter um critério claro, né? Tipo,

**Mateus Teixeira Castro:** Uhum.

**Daniel Gonçalves:** não se caixa preta ali do que que é um confirm do que que é um não confirmado,

**Mateus Teixeira Castro:** Isso,

**Daniel Gonçalves:** né?

**Mateus Teixeira Castro:** isso. Eh, tem até um um um uma métrica, né, que o pessoal usa em Machinelana, que é o Balance Brid Bers, que é sobre justamente isso, né, usado para avaliar a calibração e confiança de probabilidade prevista por modelo de classificação. Assim, eu tenho batido mais essa téc maluco. H há pouco tempo, tô com conversando com o professor que escreveu assim esse artigo. Então assim, minha tá mais fresca assim, eu tô conseguindo mais ver a aplicação dentro dos modelos de aplicações de que a gente tem aí hoje no mercado, não só aqui na entrevista, mas no mercado tem. Então, e éí por isso que tô batendo um pouco mais nisso.

**Daniel Gonçalves:** Hum. Não, mas faz total sentido. Eh, acho que você até colocou, falou, né, eh, de um ponto de como a gente poderia aplicar.

  
  

### **01:14:26**

  

**Daniel Gonçalves:** Eu não sei se já é desse artigo aqui que você falou ou seria um card além desse. Se quiser já colocar o azul aí. Eh, deixa eu ver outro aqui. Análises alucinógenas. Vai ter uns cogumelos aí. eh podem subir para e gerar problemas que não sejam quebras de mais erros, fluxos dando desconto indevido, por exemplo,

**Manoel Jose De Freitas Neto:** É, isso daí foi foi eu que mandei. Eh, essa aí a de baixo aí também, porque a gente automatizando tudo. Eh, e aí sem e eu vou trazer que eu o a classificação de risco ali que é que eu aoro cois que eu acho eu achei da hora para caramba. vai que a gente se a gente eh a gente vai já tá já vai começar a trabalhar em análises e análises autônomas, sugestões autônomas, né, e tudo mais. Se a gente começar a criar essas coisas e a gente só aceitar no VIing, eh, a gente já teve casos, a gente já teve casos ali na Factory de Collections, que foi esse foi esse aí que eu dei, que eu dei de exemplo e o a gente tava dando um desconto no locaço pro pros clientes ali.

  
  

### **01:16:00**

  

**Manoel Jose De Freitas Neto:** Claro que foi ele, sta, né, e tudo mais, tava tudo bem. Mas isso isso era uma alucinação que deu que subiu com a PROD, não era um erro e a gente só pegou depois. da mesma forma. Eh, e aí, tipo, tem que ter uma, na minha cabeça, sempre eu tenho que ter um humano ali fazendo, dependendo do que aí eu acho que gostei ali, dependendo do risco que precisa ser o gate disso daí, sabe? Porque senão a gente vai subir coisa aqui, velho. A gente nem sabe o que é que tá mais subindo.

**Daniel Gonçalves:** Sim. Eh, que eu acho que tem um pouco a ver também. Acho que esse aqui tem um pouco a ver com esse aí. E esse aqui também que é o que eu pus, que é perder conhecimento estrutural do projeto, sem conhecer a estrutura, perdemos o filho do que é viável fazer arquiteturalmente em novas features. Aqui embaixo eu coloquei mais genérico, mas é tipo, vamos supor que a gente destrava esse problema do review, o review fica autônomo também e depois o merge em algum momento, dependendo da feature, eh, que a gente passa a subir tanta coisa nova que a gente perde o controle do estado da aplicação ali, né?

  
  

### **01:17:17**

  

**Daniel Gonçalves:** Tipo, que que de fato aconteceu, que que como é que ela tá hoje e tal. Eh, mas como a gente também não tá codando nada diretamente, não sei o quanto que isso vai ser um problema lá na frente. Eh, mas assim, é um é um ponto que eu acho que pode dar zebra, né? Tipo, se gera um incidente, o dependendo do incidente, a gente vai ter que se apoiar numa LLM para resolver, porque a gente realmente não vai saber como é que vai tá aquela aquela aplicação. A gente não vai conseguir lá manualmente alterar o código para um estado que funcione. a gente depender de uma LM para eh interpretar aquilo ali pra gente, porque foi ela que fez e não a gente. eh

**Aleff Alves Porto:** Eh, Eh, sobre esse ponto também, eu já li um artigo de um, eu não lembro o nome de do cara que fez os projetos, mas ele atuou 5 meses um projeto meio que vai bicodando. E aí chega momentos que acontece o que a maioria dos legados, projetos antigos aconteciam.

  
  

### **01:18:19**

  

**Aleff Alves Porto:** Tipo, você vai mexer em alguma coisa, ela tá tão amarrada que ela altera tantos arquivos, muitas coisas para mexer em features pequenas. E beleza, LML, mas chega um ponto que talvez tá quebrando o projeto em um lugar que não faz nem sentido do que você tá mexendo. E esse é o esse é o principal ponto de, tipo, você perdeu, você nem sabe mais aonde que você tocar no projeto tá afetando o outro ponto. Então eu acho que isso aí é o ter pelo menos uma pessoa na frente da da LLM, velho. Deixar ela sozinha uma hora isso vai acontecer ainda, né? pelo menos n hoje assim, né, dessa inteligência que a gente tem.

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** Pô, eu eu vou além, cara. Eu eu acho que a gente tá não é que a gente tá começando a ter esse problema agora, mas a gente já tem esse problema com o key e o Har. Eh, eu foi muito uma sensação minha de que, tipo, o R, todos os perros do Raschem em vários arquivos.

  
  

### **01:19:27**

  

**Manoel Jose De Freitas Neto:** Eh, acho que no hardas em si é muito por conta que, p\*\*\*\*, é só markds, então de fato vai ter que mexer em muitos arquivos mesmo. Então, assim, tá tudo bem. Mas no tive,

**Daniel Gonçalves:** Так.

**Manoel Jose De Freitas Neto:** quando eu abri ali os PRs, p\*\*\*\* bicho, eu eu mexi todos os PRs, eu não sei se você fica abriu PRs novos, mas aqueles PRs que eu abri, cara, mexeram em muitos arquivos e eu não sei se precisava mexer em tantos arquivos daquele jeito, sabe? Por isso que a gente tem que tomar muito cuidado até nas, tudo bem, nessas aplicações que a gente tá aqui, nem tanto, porque não são tão críticas pra empresa, né? Mas eu uso, eu gosto muito de usar o Pony Tail, por exemplo. Gosto muito de de dar, de dar ferramentas tipo kiss, skip simple e deixar essas coisas desse tipo, não porque são é muito importante que a gente ainda mantenha o solid object porque senão bicho vai ser isso daí, cara.

  
  

### **01:20:36**

  

**Manoel Jose De Freitas Neto:** Vai acontecer isso.

**Daniel Gonçalves:** Sim.

**Aleff Alves Porto:** e numa velocidade muito mais rápida, né?

**Manoel Jose De Freitas Neto:** Exatamente. É BR field, Greenfield. Pô, para caramba, velho.

**Daniel Gonçalves:** É, eu acho que vocês já tão dando ideias dessa parte aqui, né? Eh, acho que a gente pode ir para ela. Inclusive, eh aqui eu acho que a gente não precisa eh colocar escondido, né? Acho que a gente pode discutir juntos. Mas é isso, né? Tipo, dado essas oportunidades que a gente comentou e dado esses problemas que a gente comentou, eh, como que a gente poderia mitigar os problemas e como que a gente poderia executar as oportunidades, né? Tipo, Mateus, por exemplo, deu o exemplo do JEV para esse ponto do eh da classificação dos PRs. Eh, vocês comentaram agora também de alguns pontos para resolver esse problema do eh da gente subir nas coisas sem saber e tal. Eu acho que é mais a gente conseguir colocar em ideias práticas aqui ou ferramentas ou enfim, para de fato a gente pensar em priorizar isso em algum momento, sabe?

  
  

### **01:21:58**

  

**Manoel Jose De Freitas Neto:** Pô, eu vou eu vou dar uma primeira ideia que é a gente começar, eu vou eu vou falar, eu vou falar isso pro hardl, tá? especificamente, que é onde é onde eu tô mais focado, mas eh é começar a a tirar as provas e deixar mais determinist com hooks e assim coisa do tipo. Ontem eu subi um ontem eu subi dois PR, ontem eu subi um PR ali no Ross com um hook de book e um agente de rido. Ele evita é um, eu fiz uma pesquisa no, no Spotify, eles lá fizer cortar os custos do cloud code em 90% com fazendo algumas maracutaas de modelo o um o um um modelo mais usar um modelo mais simples para fazer alguma coisa, usar um um outro modelo, chamar um outro LLM, chamar um outro code, enfim, como a gente ainda não pode fazer isso aqui, Mas outras coisas que eles fizeram foi também criar hooks específicos para fazer para evitar a releitura de arquivos grandes.

  
  

### **01:23:12**

  

**Manoel Jose De Freitas Neto:** Então é isso que eu falei, é isso que eu fiz. Eh, e não é tipo prosa, sabe? Não foi tipo prosa, foi ebook mesmo. Ó, você vai ler esse arquivo e esse arquivo tem tem 1000 linhas, pô. Você guarda ele num cash, numa leitura sua e isso tá em rook, não tá em não tá em pra, sabe? Aí eu fiz a ali no card inclusive tem uma eu fiz uma pesquisa de eu fiz um um b de de de leitura de custo, né? Pô, diminuiu um c uma um foi salvo e tanto, sabe? Tipo, teve mais de mais de 1000 linhas diminuir 50% de leitura. M. Então é é basicamente isso, sabe? É a gente começar a a evitar as prosas do dentro ali do Harners e colocar coisas mais determinísticas, pô, forçar mesmo a a aplicação do resultado, né?

**Daniel Gonçalves:** Entendi. E como que a gente traduz isso num stick?

  
  

### **01:24:28**

  

**Manoel Jose De Freitas Neto:** Não é, é, é deixar e é evitar prosas e e evitar prosas e deixar deixar deixar frutas mais determinísticos, sabe?

**Daniel Gonçalves:** Boa.

**Manoel Jose De Freitas Neto:** Vou no banheiro.

**Daniel Gonçalves:** Beleza.

**Mateus Teixeira Castro:** esse ponto que o o Manu levantou, eh, de evitar usar muito o agente, a parte de ponto MD, né, deixar muitos MDS ali, eh, um, por melhoria que a gente fez ali, que posso trazer para cá, que a gente fez em collections, na época, eh, antes, antes da plataforma que a gente utilizou nos agentes cloud coach, foi justamente pra gente não gastar tanto token que a gente estava gastando antes. a gente tirou muita coisa que era parte de código e dentro do prompt, ou seja, o agente ele sabia o que dava para usar, eh ele sabe sabe as ferramentas que tinha e a gente tinha um MCP que subia junto com com a aplicação Coding, ou seja, startei o cloud coding, som subiu o MCT do projeto e aí nesse no caso nosso lá era mais focado pra resolução dos chamados. Não sei, pô, precisava bater em end point, precisava buscar eh dados em tabela de banco, precisava fazer qu de banco.

  
  

### **01:25:49**

  

**Mateus Teixeira Castro:** E aí em vez da gente ficar passando isso pro agente, pro COD, para ele fazer essa busca, o que o que que eu fiz na lá na época foi eu criei esse MCP e aí eu só passava dentro do cloud, eu só passava o que a função do MCP que eu precisava e aí sim MCP ali criava via código mesmo, fazia ali a a chamada, já fazia essa antiização e isso ajudou a gente a diminuir muito o custo de tokens que a gente tinha e consequentemente resolver mais chamados no lá. era focado mais em em resolver os chamados, a gente conseguia resolver mais chamados gastando menos toque. Então, talvez isso também faria sentido pra gente poder talvez assim algumas coisas eh que são mais determinísticas ali, que não são tão necessário, tão necessariamente um ajuste tomar a frente para escrever. Eh, talvez seria interessante a gente ter essa parte aqui do harness que quer ter realmente o ICP dele ali rodando junto ao modelo. Então quando ele starta a aplicação ali subindo um CP que e ali assim ele executa tarefas ali e e também pode chamar outros modelos.

  
  

### **01:26:52**

  

**Mateus Teixeira Castro:** No no nosso time a gente tinha o a gente orquestrador, tem o lenda lá no collections. tem o agente orquestrador e o suagência. Então, em alguns casos, alguns subagêncies, a gente viu que fazia sentido usar o modelo do sonet e não assim, pô, o cara podia estar usando o Fable ali para chamar, mas quando rodava o agente mesmo ali por por trás ali, rodava o sonetê. Então isso também acaba diminuindo o token e acaba deixando que isso fique mais leve e mais eficaz, né? Não sei se faz sentido aqui pro pro hardness assim. M.

**Daniel Gonçalves:** Eu acho que facinho. Eh, é algo que a gente poderia pensar. Eh, se a gente fosse traduzir, você comentou em um F.

**Mateus Teixeira Castro:** Pera aí, deixa eu pensar então. Pera aí, para traduzir, porque meio que eu eu completei o que o Manu falou, trazendo um pouco ali da evitar prosas e deixar fluxos mais determins. É, aí eu não sei como que que faria essa questão da aplicação do MCP dentro do hard validação de alguns fluxos.

  
  

### **01:28:09**

  

**Mateus Teixeira Castro:** Eu eu comentei com o com o

**Manoel Jose De Freitas Neto:** Me fala aí o que você falou.

**Mateus Teixeira Castro:** Daniel e com o Alef aqui depois quando saiu ali, o que a gente fez lá em Collections na época dos agentes lá do cloud Code, que foi eh tirar chamada de de end points, tirar chamada de de execução mesmo de de scripts do agente e deixar isso dentro do MCP e o agente só chama MCP e aí o MCP fica responsável por chamar depois. chamar fazer query de banco, sinetizar alguma coisa e aí se a gente fazer isso a nível de código. E com isso a gente conseguiu reduzir muito custo de token e também eh deixar, né, aí em paralelo também deixar subagentes já definido com qual modelo a gente vai usar. Então o cara poderia estar usando o Fable no terminal, mas na hora que disparavam sobre a gente já disparavam sobre a gente com sono que a gente viu que que conseguia resolver as tarefas e gastava bem menos. Então, deixava isso já meio que pré-definido para justamente para fazer economia de token ali.

  
  

### **01:29:16**

  

**Manoel Jose De Freitas Neto:** Pois o os modelos pré-definidos já tem no R,

**Mateus Teixeira Castro:** Ah, boa.

**Manoel Jose De Freitas Neto:** Já tem a maioria usa ali só e

**Mateus Teixeira Castro:** Uhum. No Har tem MCP dentro dele? Tem alguma coisa de MCP assim que eu falo relacionado dele mesmo ou não?

**Manoel Jose De Freitas Neto:** não, mas é é proposital porque a gente não tem o o hardness, ele como ele é para desenvolvimento não não tem certeza ali, sabe?

**Mateus Teixeira Castro:** É, e é usado meio de forma genérica em todos os os repositórios, né?

**Daniel Gonçalves:** É,

**Manoel Jose De Freitas Neto:** Agora,

**Daniel Gonçalves:** eventualmente ele consom ele pode consumir MCPs, né? tipo gator e alguma outra coisa ali.

**Manoel Jose De Freitas Neto:** Agora, uma coisa que nós poderíamos fazer é que é é é que nada de nada disso que a gente tá falando, eu não sei, não sei se até gostam deixar no eh eh ele tá ali os riscos que a gente falou ali ali, mas falando especificamente de custo e outras coisas do tipo.

  
  

### **01:30:28**

  

**Manoel Jose De Freitas Neto:** O que a gente poderia fazer era criar um MCP do hardness que faria que emitisse tools numa como se fosse uma ideia. Eh, vocês já viram? Eu não sei se eu já mostrei para vocês um projeto chamado Serena.

**Daniel Gonçalves:** Não tô lembrado.

**Manoel Jose De Freitas Neto:** Esse cara aqui, ô, o esse cara aí, ele é um MCP que ele é um MCP de código pra gente, para ele, ele ele ele dá literalmente uma ide para para pro agente, sabe? Então, tipo, ele faz exatamente como o Mateus falou, só que ele não faz para eh chamada de código, não sei o quê. Ele expõe ferramentas para grap, para para edição, para atualização, para criação, enfim. semântica, busca semântica, busca sintática, ao invés do do agente usar isso. E ele e ele, se você for ver no código, ele emite essas ferramentas, a gente chama VMCP e essas ferramentas usam script em Python, né? Então é é determinístico, acaba sendo determinístico.

  
  

### **01:31:53**

  

**Manoel Jose De Freitas Neto:** Ao invés da gente usar o comando do o comando o comando no shell ali, o agente usa isso daí e aí sim evita custos, né? Porque a gente tá o isso daí vai fazer mais coisas, vai fazer mais coisas pra gente, mas eu não sei se isso, apesar de de ser uma coisa bastante bacana, queria me propor eh eh isso daí não resolve o problema ali de confiança, não resolve o problema ali de subidas subida, os riscos que a gente tava tendo.

**Daniel Gonçalves:** Uhum. É, é um ponto que dá paraa gente entender onde a gente poderia encaixar isso. Olhando esse arquitetura aqui, eu penso Se a gente passa a ter aquele design create outros caras ali, se a conversação entre eles vale ser entre VMCPs ou não vai ser dentro daquele mesmo monorraap ali que todas as coisas vão viver

**Manoel Jose De Freitas Neto:** É, então é é são coisas pra gente pensar depois, sabe? Eu eu concordo. Acho acho que é interessante a gente pensar pensar até nessas questões de de agente agênticas aí pro hard, sabe?

  
  

### **01:33:43**

  

**Daniel Gonçalves:** Mais algum ponto? sobre eh sobre essa questão da classificação de PRs ali. Eh, tem o Jev, tem outras coisas, tipo, o que que vocês acham que a gente poderia eh talvez fazer um discover e um spike para entender?

**Manoel Jose De Freitas Neto:** Eu acho que a primeira coisa seria, eu acho que uma das coisas que a gente poderia fazer sem nenhum modelo, coisa parecida, do jeito que a gente tá aqui agora, é a gente eleger os riscos de UPR ou assim, a gente já tem ali o os os marcadores do PR, né? Então, poxa, eh, quando currícul, quando o Build, o pleno, o Bild faz ali um um planejamento de uma tarefa, ele talvez ia ali no no currículo analizer para entender como é que o que é um PRL, XS, em XL, para ele ver se aquela demanda vai ser uma demanda grande ou não. Que é que vocês acham?

**Aleff Alves Porto:** Eu entendi, mas eu acho que a classificação seria mais de risco. Não,

  
  

### **01:35:02**

  

**Manoel Jose De Freitas Neto:** Não,

**Aleff Alves Porto:** não de

**Manoel Jose De Freitas Neto:** não é de de é porque hoje a gente não tem essa classificação, né?

**Aleff Alves Porto:** Uhum.

**Manoel Jose De Freitas Neto:** Mas se a gente já, se a gente colocar essa classificação no futuro, se a gente já tiver essa integração entre o Haral, minimamente para ler o que já existe hoje, para quando a gente quando existir vai ser mais fácil, tá?

**Aleff Alves Porto:** Entendi. É, acho que tipo a questão do risco seria tipo uma DR, né? Tipo, tem uma DR também para todo mundo entender o que seria terres graves ou não, né?

**Manoel Jose De Freitas Neto:** M.

**Aleff Alves Porto:** E aí o Harness poderia consumir lá, né? Entendi.

**Daniel Gonçalves:** É, se a gente já conseguir validar a hipótese sem precisar olhar uma ferramenta que a gente ainda Yeah. Tô usando. Acho que seria o melhor dos mundos, né?

**Manoel Jose De Freitas Neto:** É porque pensa assim, ó. Hoje o o Quick Quest Analy ele sabe validar se um PR ele é XS, XL.

  
  

### **01:36:12**

  

**Manoel Jose De Freitas Neto:** Ele usa lá o esquema lá do do Google. Como é que a gente faz hoje para validar que hoje a gente tem hoje uma classificação, a gente já tem uma classificação hoje no Armas, né, para que se aquele vai, qual vai ser aquele tamanho, qual vai ser o tamanho da feature ali, mas a gente não tem hoje uma classe, ele ele não sabe que para aquela ele vai gerar um per grande e sabe que ele vai mexer nas coisas. Então, de repente a gente pode ensinar pro Radas que o que é um per grande, o que é um perqueno e assim por diante para ele entender, sabe?

**Mateus Teixeira Castro:** Tipo, seria ele fazer tipo como se fosse um plan mode antes, ele entender o que que ele ia, aonde ele ia mexer primeiro.

**Manoel Jose De Freitas Neto:** Não, ele já faz isso.

**Aleff Alves Porto:** O sea,

**Mateus Teixeira Castro:** Não,

**Manoel Jose De Freitas Neto:** O R já faz isso,

**Mateus Teixeira Castro:** então e então é é isso que eu tô tentando entender.

  
  

### **01:37:11**

  

**Mateus Teixeira Castro:** Falou assim, ah, ele não sabe quando vai ficar como, se o PR vai ficar grande ou se vai ficar pequeno. É.

**Manoel Jose De Freitas Neto:** não. Então ele sabe que o PR vai, ele sabe que ele vai ter que mexer no PR,

**Mateus Teixeira Castro:** Não

**Manoel Jose De Freitas Neto:** só que ele as eh as mudanças que ele vai fazer eh não são não são classificáveis pelo currículo analiser. Curricor analis vai classificar depois,

**Mateus Teixeira Castro:** entendi.

**Manoel Jose De Freitas Neto:** sabe?

**Mateus Teixeira Castro:** Entendi.

**Daniel Gonçalves:** Entendeu? Eu penso que isso aí seria talvez um pré-requisito pro hyper care que talvez a gente começa a tocar no ou não necessariamente, né? Mas seria um baño se tivesse, né?

**Manoel Jose De Freitas Neto:** Uhum. É, mas porque eu penso que a gente já tem hoje a gente já classifica, né, os as kits, mas a gente não classifica os PR, sabe?

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** Você acha que você tá meio pensativo aí?

  
  

### **01:38:40**

  

**Aleff Alves Porto:** É, eu acho que teria que ter uma regra dentro do É, mas ficaria f\*\*\* que ele não entendeu o criticidade do repo, né, para classificar isso, né, isso deveria talvez ser uma label, né, no com request analyze. Así. a gente ter essas labels e o próprio Harness inferir isso, né?

**Manoel Jose De Freitas Neto:** Não, acho que não precisa porque o request analise eu já tem. É mais o request analyz é a gente de repente fazer uma integração para pro hard prever qual é o qual vai ser o tamanho daquela feature e se for tipo uma fit muito grande quebrar essa fit na hora do planejamento.

**Aleff Alves Porto:** Ah, entendi. Você fala do da quantidade, né? Ah, eu acho que acho que essa regra é determinística, né? Então, talvez pode trazer ela pro hard, que isso lá deve ser por número de linhas, coisas do tipo, né?

**Manoel Jose De Freitas Neto:** É.

**Aleff Alves Porto:** É, ele ele deve ter uma mais ou menos uma noção, né? Ele vai ter que raciocinar ali antes de de executar, né?

  
  

### **01:39:55**

  

**Aleff Alves Porto:** Tipo, a SPR, tá? Vai ser mais ou menos 200 linhas, né?

**Manoel Jose De Freitas Neto:** É porque ele já tem um plano. O plano ele já sabe.

**Aleff Alves Porto:** É, ele já imagina, né, assim, quanto que ele vai, o que ele vai mudar, né?

**Daniel Gonçalves:** Boa. Eh, sobre esse ponto do dos problemas que a gente viu ali, só pra gente fechar também, eh, vocês vem alguma solução assim? Porque assim, mesmo se a gente coloca um humano no meio do caminho para esses pontos aqui, né, que a gente mencionou, mesmo se a gente eh coloca ele, só que vai ter x coisas para ele validar, né? Tipo, e a gente tem uma carga cognitiva bem mais finita do que um Llm, vocês veem algum caminho? Porque acho que uma coisa que não vai conseguir que a gente não vai conseguir reduzir é quantidade de coisa nova que vai chegar em PR. Eh, mas eu penso se teria alguma forma da gente instrumentar um alguma Tem esse lado da confiança até que o Mateus comentou, mas tem um um lado da gente ter mais garantias que as coisas estão funcionando.

  
  

### **01:41:36**

  

**Daniel Gonçalves:** ou talvez já nos steps que a gente faz, né, a gente tem um code review, eh, no ambiente de preview, provavelmente a gente vai conseguir criar outras validações no hypercare, outras validações também. Eh, eu acho que é mais isso, né? Talvez cada step a gente ter artefatos ali, verificar.

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** de alguma forma.

**Aleff Alves Porto:** É, acho,

**Manoel Jose De Freitas Neto:** eu pode falar

**Aleff Alves Porto:** é, acho que a maioria dos riscos ali estão mais de conhecimento, né? Não deixar virar uma bola de neve o projeto. Assim, o sensei ele ele é meio que voltado em grafos e para não ter muito acoplamento, sabe? Eu acho que talvez a gente pode explorar mais o sense, entrar em detalhes ali o como que ele faz isso e talvez deixar mais, deixar ele com mais responsabilidades, né? Porque hoje ele só dá uma nota no repositório e beleza, ele não trava nada. Eh, ele ainda ele faz uma leve análise ali, ele pode dar até um apontamento ali, ah, tal coisa tá tá com muita dependência de outra, mas isso pode ser um produto que a gente dê mais ênfase para ele, né, de entender mesmo se ele funcionaria para isso, para não deixar o o código virar bola de neve ali aqui, que pode acontecer, né?

  
  

### **01:43:18**

  

**Daniel Gonçalves:** Uhum. Boa. Eh, acabou que a gente falou só de um loop, só de um step, mas eh queria ver o que que vocês acharam do formato, porque eu acho que acho que eu fui muito ousado de achar que a gente ia falar de todos

**Manoel Jose De Freitas Neto:** Да.

**Daniel Gonçalves:** em um em apenas um coisa aqui, mas a gente vai ter outros que a gente pode falar. E eu acho que conforme a gente vai avançando, né, a gente vai chegar no ambiente pervil, vai chegar no ambiente care, a gente vai estar mais fresco também para poder falar, né, sobre eles. Угуm.

**Manoel Jose De Freitas Neto:** Cara, eu gostei, viu, velho. A gente falou muita coisa legal.

**Aleff Alves Porto:** Eu

**Manoel Jose De Freitas Neto:** Eu também acho que tá usado que a gente gosta de falar, mas pô, gostei, velho.

**Aleff Alves Porto:** acho que na próxima já vai ter uma visão. Acho que a gente vai vir com mais ideias também.

**Daniel Gonçalves:** Beleza? Acho que é isso aí. A ideia do brainstorming é do tipo, não necessariamente a gente fazer essas coisas que a gente tá falando já a semana que vem, mas também já gerar insumos pra gente poder priorizar coisas conforme elas surgem aí, né? E a gente provocar também a nossa mente pra gente pensar em coisas. mais fora da casinha mesmo. Beleza. Então pessoal, acho que de brainstorming é isso. Tem quase 2 horas aí sentados aí.

**Aleff Alves Porto:** Beleza, então.

**Daniel Gonçalves:** Valeu, pessoal.

**Aleff Alves Porto:** Valeu,

**Manoel Jose De Freitas Neto:** Gente,

**Mateus Teixeira Castro:** Valeu,

**Manoel Jose De Freitas Neto:** bora Oo.

**Mateus Teixeira Castro:** pessoal.

  
  

### **A transcrição foi encerrada após 01:45:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr