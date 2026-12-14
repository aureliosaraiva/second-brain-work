# **ð Observações**  

 ago. 10, 2026

## **Agent Autonomo de manutenção**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Agent Autonomo de manutenção](https://calendar.google.com/calendar/event?eid=NjhiZnFoY2d0Z2MxcDZzbnNucWJvamxiMW4gYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?usp=drive_web&tab=t.umt7103btpek) 

  
  

### **Resumo**

Agentes autônomos de manutenção reduzem débito técnico e aprimoram segurança através de fluxos automatizados no GitHub.  
  
**Desenvolvimento de agentes autônomos**  
Os agentes foram desenvolvidos para resolver backlogs de manutenção, falhas de segurança e dependências desatualizadas de forma autônoma. O processo envolve descoberta, refinamento e execução com revisão humana.  
  
**Operação e fluxo técnico**  
A solução utiliza contêineres e modelos de linguagem para criar Pull Requests no GitHub com 70% de assertividade. Decidiu-se manter as bases do Jira separadas para evitar excesso de notificações.  
  
**Segurança e melhoria contínua**  
A priorização foca em correções de segurança e automação de regras de mascaramento de dados. O monitoramento contínuo refina a classificação de tarefas e melhora a qualidade da IA.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Evoluir agentes para Ruby: Desenvolver melhorias no processo de agentes para garantir suporte a linguagem Ruby.
  - \[Aurelio Saraiva\] Participar de fóruns: Integrar os fóruns de discussão sobre arquitetura de agentes junto a equipe.
  - \[Aurelio Saraiva\] Criar Apresentação: Criar um slide detalhando a oportunidade explorada pelo uso do agente, incluindo resultados obtidos e próximos passos, para ser apresentado na reunião de quinta-feira.
  - \[Igor Oliveira\] Finalizar Apresentação: Incorporar o conteúdo do slide na apresentação geral e coordenar a participação no fórum.

  
  

### **Detalhes**

  - **Introdução e contexto**: O encontro iniciou com uma breve conversa informal entre Eduardo Maçan, Aurelio Saraiva e Igor Oliveira, abordando temas cotidianos, como o clima e futebol ([00:00:56](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.y5cygpjm641k)). Igor Oliveira iniciou a discussão técnica contextualizando uma conversa prévia com Ricardo e Marcos sobre os agentes de manutenção desenvolvidos por Aurelio Saraiva, buscando alinhar como essas iniciativas se encaixam no ecossistema de manutenção atual ([00:04:52](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.ugpx7hbhnkwd)).
  - **Projeto de Agentes de Manutenção**: Aurelio Saraiva explicou que o desenvolvimento dos agentes foi rápido, iniciado e expandido em cerca de duas semanas, com o objetivo de resolver problemas de backlog de manutenção de forma autônoma ([00:05:59](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.tzj2xnrtcoih)). O projeto visa resolver problemas de segurança, ausência de testes automatizados, dependências desatualizadas ou críticas, e realizar pequenos refatoramentos nas aplicações ([00:08:12](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.44v4x47ogpi7)).
  - **Funcionalidade das Dependências**: Aurelio Saraiva detalhou que o agente atua sobre bibliotecas desatualizadas da comunidade, prevenindo que aplicações fiquem obsoletas ao ponto de requererem uma reescrita total, exemplificando que a falta de manutenção ao longo do tempo impede a atualização de componentes críticos ([00:09:12](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.op2sxztarrvz)).
  - **Fluxo de Trabalho Autônomo**: Os agentes operam criando seu próprio backlog no GitHub, analisando repositórios e abrindo Issues de forma autônoma. O processo envolve um agente para descoberta, outro para refinamento da estratégia e critérios de aceite, e um terceiro para execução, resultando na abertura de um Pull Request que é revisado por humanos ou outros agentes ([00:10:13](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.2vn7h63rda21)).
  - **Intervenção Humana e Validação**: Foi esclarecido que o único ponto de validação humana ocorre na entrega (entrega do Pull Request), devido à cautela em relação à maturidade da IA e ao apetite ao risco de cada aplicação, sendo que em muitos casos a IA é 100% autônoma até esse estágio ([00:11:25](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.h1qm0gnjb6c2)).
  - **Infraestrutura Técnica**: Aurelio Saraiva detalhou que a solução utiliza o GitHub App e uma infraestrutura operada por contêineres sem travas, utilizando modelos do AWS Bedrock e scripts Python e Bash ([00:12:23](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.hkttxsoxf6eb)). O ambiente é isolado, permitindo que a IA tenha permissão total para operar, inclusive para descartar e recomeçar tarefas se necessário ([00:13:26](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.by7gfy7s4rbg)).
  - **Configuração e Seleção de Modelos**: A escolha do modelo de IA é determinística e definida por padrão, porém, equipes específicas podem configurar modelos diferentes por repositório para realizar testes de desempenho conforme a necessidade da aplicação ([00:14:30](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.4dmybwyeoo2)).
  - **Gerenciamento de Contexto**: A IA utiliza 100% do conteúdo do repositório para obter contexto ([00:15:17](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.nrxvbcga92c5)). Eduardo Maçan e Igor Oliveira discutiram a dependência do processo em relação a ferramentas como o Cloud, notando que, se a ferramenta mudar, pode haver perda de desempenho, embora a arquitetura atual (usando AWS Bedrock) permita a troca de modelos sem alterar a implantação ([00:16:18](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.wxmkxtvyf3n7)).
  - **Estágios do Fluxo de Trabalho**: O fluxo é gerenciado por etiquetas no GitHub, que classificam o estado da tarefa (Descoberta, Refinamento, Pronto para desenvolvimento, Executando, Concluído) ([00:18:31](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.e3sse5a7y1kj)). Após o encerramento da tarefa, existe um agente de revisão que compara a entrega com a solicitação original para garantir que a IA não divergiu do escopo ([00:19:35](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.j50gfr5x6rgx)).
  - **Assertividade da IA**: Aurelio Saraiva estimou a assertividade dos agentes em cerca de 70%, sendo que em 30% dos casos o Pull Request é fechado e enviado para reprocessamento ([00:19:35](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.j50gfr5x6rgx)). A qualidade tem melhorado conforme o refinamento dos comandos (prompts) ([00:20:32](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.94q08mxvl42e)).
  - **Revisão de Código e Integração Contínua**: O Pull Request passa pela integração contínua e, se houver falhas, um agente de correção é acionado ([00:20:32](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.94q08mxvl42e)). Aurelio Saraiva observou que, na maioria das vezes, o fluxo segue direto para a revisão humana e merge, pois os problemas de teste são evitados através do refinamento dos comandos ([00:21:43](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.iz65mht8nyko)).
  - **Pós-entrega e Monitoramento**: Após o merge, a responsabilidade de verificar a subida em produção permanece com os desenvolvedores humanos, embora a natureza das tarefas (geralmente pequenas, como atualizações de bibliotecas) reduza o risco de quebras críticas ([00:21:43](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.iz65mht8nyko)).
  - **Fontes de Dados Externas**: Aurelio Saraiva mencionou a integração com ferramentas externas como Srap, para problemas de segurança, e a intenção de conectar o Datadog para monitorar logs e erros em produção, o que permitiria ao agente investigar e corrigir problemas automaticamente ([00:23:49](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.c6c9kdopuasc)).
  - **Alinhamento com Observabilidade**: Igor Oliveira sugeriu que as iniciativas de Aurelio Saraiva podem convergir com o programa de observabilidade e arquitetura que está sendo desenhado, visando acelerar a resolução de débitos técnicos e vulnerabilidades sistêmicas ([00:25:05](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.8gy2n3fz4707)).
  - **Sincronização com Jira**: Igor Oliveira ponderou sobre a necessidade de duplicar os chamados no Jira para ter um registro consolidado, mas Aurelio Saraiva alertou para o risco de gerar um volume excessivo de notificações, sugerindo manter as bases separadas devido à alta frequência de abertura de tarefas ([00:29:43](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.7eiluqkppbl2)).
  - **Volumetria de Tarefas**: Aurelio Saraiva explicou que o agente é configurado para um limite máximo de 10 itens de backlog por repositório para evitar um volume incontrolável de tickets ([00:30:43](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.5sz3p2bq0nga)).
  - **Dashboard de Métricas**: Aurelio Saraiva demonstrou o uso do "Pull Request Analyzer" para acompanhar a performance dos agentes, incluindo tempo de resposta, quantidade de repositórios atendidos e métricas de horários de trabalho, destacando a capacidade da IA de operar 24 horas por dia, 7 dias por semana ([00:31:37](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.6mk66qc608h)).
  - **Colaboração e Compartilhamento**: Igor Oliveira convidou Aurelio Saraiva para participar de fóruns de discussão e apresentar os resultados em uma reunião com a equipe de engenharia (Monfley/Cateló), visando dar visibilidade à iniciativa ([00:25:05](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.8gy2n3fz4707)) ([00:34:55](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.92qo6946wzv6)).
  - **Desafios de Contexto**: Aurelio Saraiva explicou que, às vezes, é necessário fornecer instruções específicas (prompts) para ignorar falsos positivos, como falhas de autenticação que, dentro da estrutura atual, são esperadas, evitando que o agente abra tickets desnecessários ([00:37:23](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.c46r98wgeme)).
  - **Viés de Confirmação**: Eduardo Maçan e Aurelio Saraiva discutiram o viés de confirmação dos agentes, que tendem a buscar melhorias mesmo quando estas são triviais ou desnecessárias. Foi mencionado o mecanismo de "ignorar" certas tarefas para evitar que o agente reabra o mesmo problema recorrentemente ([00:41:36](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.nhjm0omev5o4)).
  - **Priorização de Segurança**: Cerca de 70% das ações dos agentes focam em correções de segurança, como injeção de SQL e exposição de dados sensíveis, o que justifica a priorização dessas tarefas ([00:43:29](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.d30c5155far6)).
  - **Estratégia de Guardrails**: Devido à dificuldade de conscientizar constantemente todos os desenvolvedores sobre padrões de segurança, a equipe está optando por automatizar a criação de regras de mascaramento de dados (guardrails) usando a IA, em vez de depender apenas de treinamento humano ([00:44:31](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.3eqbdt35hgt8)).
  - **Classificação de Tarefas**: Aurelio Saraiva observou que muitas tarefas classificadas como "bug" pelo agente são, na verdade, melhorias ou alterações de feature, indicando a necessidade de refinar a classificação automática ([00:48:10](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.u4m13826ox0z)).
  - **Próximos Passos**: Igor Oliveira e Aurelio Saraiva acordaram a preparação de um material para apresentação na reunião da próxima quinta-feira, focando nos resultados alcançados e nos próximos passos da iniciativa ([00:48:10](https://docs.google.com/document/d/1ALFI8c25g0dlcXOmoszRSXx9Er73fkoN3KHfk20fzzc/edit?ouid=108913238464406425154#heading=h.u4m13826ox0z)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=bf-Ju2eyfhxHDmaWEWyLDxIUOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **Agent Autonomo de manutenção - Transcrição**

### **00:00:56**

  

**Eduardo Maçan:** อ Sì.

**Aurelio Saraiva:** E aí, beleza? Só um minutinho, trocando meus áudios aqui. Beleza. Ah, agora sim tô

**Eduardo Maçan:** Beleza.

**Aurelio Saraiva:** escrando

**Eduardo Maçan:** M.

**Aurelio Saraiva:** se entrar aí. E aí, como é que tá final de semana?

**Eduardo Maçan:** Tranquilo. Dia dos pais.

**Aurelio Saraiva:** Muito vento por aí?

**Eduardo Maçan:** Oi.

**Aurelio Saraiva:** Muito vento por

**Eduardo Maçan:** Nem tanto.

**Aurelio Saraiva:** aí.

**Eduardo Maçan:** Eh, foi tranquilo em termos de clima e em termos de atividades também. Ganhei uma camisa da seleção da Itália de Dia dos Pais. Até brinquei, né? Tipo, postei no Instagram com a música Don't Stop Beliving, né? Porque faz três Copas que a Itália nem vai.

**Aurelio Saraiva:** Ah, o Brasil também tá aí. É o favorito, o favorito mundial não tá não tá chegando nem na nas

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** finais. Uma vergonha também. A galera só coloca da dá valor a a um mané que valoriza festa e balada do que jogar futebol.

  
  

### **00:04:04**

  

**Eduardo Maçan:** realmente não entendo cultou Neymar. Não

**Aurelio Saraiva:** Cara,

**Eduardo Maçan:** é?

**Aurelio Saraiva:** para mim não faz sentido, cara. Foi, foi o a maior decepção e a galera ainda fica

**Eduardo Maçan:** É, não, para você ter uma ideia, eu não entendi. Eu tava aqui trabalhando, né, janela aberta e ainda me lembro,

**Aurelio Saraiva:** Eh

**Eduardo Maçan:** era uma, sei lá, uma sexta-feira ou quinta-feira, 5 da tarde, assim, um dia normal de trabalho, de repente começa a escutar um monte de rojão, gente festejando na rua. O que que tá rolando, né? Era, era convocação da seleção brasileira, o momento que anunciaram o Neymar. Falei, pelo amor de Deus. E aí, Igor?

**Aurelio Saraiva:** decepção. E aí,

**Igor Oliveira:** Bom dia.

**Aurelio Saraiva:** Igor? Tudo

**Igor Oliveira:** Pouco atraso aí.

**Aurelio Saraiva:** bom?

**Eduardo Maçan:** Imagina.

**Igor Oliveira:** E aí, vamos falar de coisa boa,

**Aurelio Saraiva:** Vamos, vamos sim.

**Igor Oliveira:** você não tá de

**Aurelio Saraiva:** É mais ou menos assim.

  
  

### **00:04:52**

  

**Igor Oliveira:** férias.

**Aurelio Saraiva:** Eu tiro um dia de folga na sexta e trabalho o

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** restante. Eh, que eu tô no Brasil, né? Então, aí eu tô meio meio de férias, meio trabalhando,

**Igor Oliveira:** Entendi.

**Aurelio Saraiva:** né?

**Igor Oliveira:** Legal. E deixa te dar um contexto rápido,

**Aurelio Saraiva:** Diz aí.

**Igor Oliveira:** Oré. Eh, só que na sua ausência vi nas suas férias, o logo que você saiu, sei lá,

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** e no numa das reuniões do Ricardo, aquela que a gente faz ali com ele, ele comentou sobre os agentes seus. Eu não tinha ciência ainda do do que tava rolando. E ele até falou: "Poxa, leva na". E pelo Marcos, né? E conversando com o Marcos, eles eles me trouxeram: "Poxa, leva no na Monfley, porque tem a ver e tal". Eu peguei um pouquinho do que era assim com eles. Eh, a própria Monfle e o o Ricardo comentou um pouco sobre o funcionamento e depois você mostrar o o teu, a gente pode passar ali naquele slide e que eu montei. provavelmente não tá preciso com o que você tá fazendo, mas a ideia é que ele se encadeia nesse esse esse ecossistema de manutenção que eu

  
  

### **00:05:59**

  

**Aurelio Saraiva:** Mhm.

**Igor Oliveira:** coloquei ali. Depois que você mostrar, eu queria discutir alguns detalhezinhos eh de como encaixar essas coisas, mas eh é isso, tá? Eu fiquei sabendo ali pro Ricardo e tal e a gente acabou levando na mão a tempo para discutir, mas agora a ideia é aprofundar com você para ver se a gente chega numa convergência mesmo.

**Aurelio Saraiva:** Não, legal. Eh, cara, nem tinha muito muito que comentar também antes, tá? Eh, se aí, cara, eu basicamente eu fiz isso em três, qu dias, tá? Comecei a testar, deu muito certo, comecei a expandir para algumas coisas, tipo, em duas semanas,

**Igor Oliveira:** Да.

**Aurelio Saraiva:** eh, foi muito rápido a, eh, o processo, né? Então, nem deu tempo, nada. Aí eu comentei nessa reunião antes de sair de férias, né, para para não deixar todo mundo sem nenhum tipo de visibilidade. E aí eu comentei inclusive com o Daniel também, cara, se quiser colocar alguma coisa no de parte de factory também, né, que ateli dá uma comentada e aí depois que eu voltar de férias a gente trabalha com mais contextos

**Igor Oliveira:** Legal,

**Aurelio Saraiva:** aqui e vou puxando todo mundo aqui em si,

  
  

### **00:07:05**

  

**Igor Oliveira:** legal.

**Aurelio Saraiva:** tá? Mas é assim, foi um projeto bem rápido mesmo, tá?

**Igor Oliveira:** Não é bacana. Eu tô torcendo para eu expandir o máximo possível aí, porque a chance que a gente tá

**Aurelio Saraiva:** Tá legal. Eh,

**Igor Oliveira:** falando.

**Aurelio Saraiva:** deixa eu compartilhar minha tela rapidinho aqui.

**Igor Oliveira:** Você vai ficar no Brasil já pro offsite?

**Aurelio Saraiva:** Vou, eu volto só depois do offside.

**Igor Oliveira:** Entendi.

**Aurelio Saraiva:** Ah, deixa eu ver aqui. Você tá vendo minha tela aí?

**Igor Oliveira:** Sim.

**Aurelio Saraiva:** Tá pequ tá muito ruim de ver.

**Igor Oliveira:** Estranho. Ela tá meio vertical. É assim mesmo tua tela?

**Aurelio Saraiva:** É que eu tô com, tá dividida a minha tela aqui em duas aqui.

**Igor Oliveira:** Ó lá. Dá para ver?

**Aurelio Saraiva:** Deixa,

**Igor Oliveira:** Pode assim.

**Aurelio Saraiva:** deixa eu ver se eu

**Igor Oliveira:** Bom, consigam

**Eduardo Maçan:** De boa.

**Aurelio Saraiva:** consigo.

**Igor Oliveira:** se

**Eduardo Maçan:** Acho que se você colocar em modo apresentação, ele

**Aurelio Saraiva:** É, mas deixa eu ver, tá? Deixa eu ver aqui.

  
  

### **00:08:12**

  

**Igor Oliveira:** eu consigo ver,

**Aurelio Saraiva:** É que aí eu não, aí eu não vejo vocês.

**Eduardo Maçan:** Eh,

**Igor Oliveira:** tá?

**Aurelio Saraiva:** Mas pera aí rapidinho, não. Tranquilo. Eh, bom, que que o agente tá? Eh, se for nomenclatura que eu tenho para a gente, tá? Eu acredito e ia e a gente aqui, mas verdade que tá pensando um nome mais legal, nomes são bem ruins assim. Eh, mas vamos lá, tá? O que que o que que se agente faz aqui, tá? ele, a ideia é que ele consiga resolver problemas de backlog de manutenção, tá? Então, o que que o agente tá focado em trabalhar? resolver problema de segurança, resolver ausência de testes automatizados,

**Igor Oliveira:** Так.

**Aurelio Saraiva:** dependência desatualizadas ou dependências críticas que também envolvam segurança. S. e fazer pequenos refors na nas aplicações, tá? Então, tá focando nesses quatro iniciais aqui, tá?

**Igor Oliveira:** Dependências. Aurélio,

**Aurelio Saraiva:** Eh,

**Igor Oliveira:** dá uma voltada ali. Dependências.

  
  

### **00:09:12**

  

**Igor Oliveira:** Você que que quer dizer

**Aurelio Saraiva:** eh, ah,

**Igor Oliveira:** isso?

**Aurelio Saraiva:** é dependência são bibliotecas, né? Ou seja, a gente depende de uma biblioteca da comunidade que tá numa versão por versão 1.5, né? foi liberada uma versão 1.6 com correção e melhorias de desempenho e segurança, só que o time precisa atualizar, né? Ou seja, eh, a gente sempre tá com os pacotes desatualizados.

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** Quanto mais a gente mantém istualizado, isso reduz manutenção do tipo, tem que reescrever uma aplicação daqui a do anos, porque tá tudo tão desatualizado que é mais rápido,

**Igor Oliveira:** Obrigatório.

**Aurelio Saraiva:** é, é melhor às vezes reescrever a aplicação do que do que dar manutenção nela, né? Ou às vezes a gente nem consegue nem fazer a atualização da aplicação porque mudou tanto o ecossistema que ficou desatualizado.

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** Tipo, exemplo, é o core, né, cara, a gente não consegue atualizar o core porque a gente não fez manutenção ao longo do tempo,

**Igor Oliveira:** É, esse é o clássico,

**Aurelio Saraiva:** né,

**Igor Oliveira:** né? O negócio vai evoluindo, a gente larga fedendo até até ser

  
  

### **00:10:13**

  

**Aurelio Saraiva:** até até se depreciar.

**Igor Oliveira:** depreciado.

**Aurelio Saraiva:** Enquanto isso, tá lá ferrando nossas vidas,

**Igor Oliveira:** Tá boa.

**Aurelio Saraiva:** tá?

**Igor Oliveira:** Perd.

**Aurelio Saraiva:** como que o agente funciona, tá? Eh, ele mesmo cria seu próprio backlog, tá? Então, ele analisa o próprio repositório, analisa alguma algumas informações, né, eh, que ele coleta, eh, e ele vai abrindo iss no próprio no próprio Gate Hub, tá? Eh, com tudo que ele descobriu de análise, tá? um outro agente, né, pega o que foi descoberto e vai refinar, ou seja, em cima daquela tarefa, qual que é a estratégia de execução, critério de aceite, passo a passo para resolver, né? E ele refina a estrutura todo o processo, tá? Aí um outro agente é o que vai fazer o processo de então ele pega aquela tarefa refinada eh começa a executar ela, trabalhar, rodar teste, fazer tudo que precisa, até abrir um PR. né? Eh, que vai ser revisado aí por humano e também por um bosque também, tá? Então, também OPR também revisada por um por um agente também.

  
  

### **00:11:25**

  

**Aurelio Saraiva:** E basicamente eu entrego a tarefa inteira,

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** né? Eh, até o final, de forma automatizada, sem nenhuma intervenção humana até até esse ponto aqui, tá?

**Igor Oliveira:** Essa era meu minha dúvida.

**Aurelio Saraiva:** De entrega,

**Igor Oliveira:** O único gate de validação humana é na entrega,

**Aurelio Saraiva:** é na entrega, tá? E assim,

**Igor Oliveira:** tá?

**Aurelio Saraiva:** e só tá na entrega por causa que a gente tem uma limitação ainda de saber exatamente eh quais aplicações a gente consegue liberar com que a a IA consiga fazer o merge automaticamente do PR, né? Eh, e quais são um pouco mais crítica e a gente precisa de revisão, né? Ah, aqui tá muito mais no nosso nível de de confiança e apetite ainda que a gente tá aprendendo do que do que uma limitação,

**Igor Oliveira:** O, e aí,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** você comentou no momento que ele descobre ali, ele abre um ticket, sei lá o quê, noit hub, certo?

**Aurelio Saraiva:** Isso, isso é tudo, é tudo baseado no GitHub, tá? Labels,

**Igor Oliveira:** Não leva nada pro

**Aurelio Saraiva:** no GitHub, nada, nada,

  
  

### **00:12:23**

  

**Igor Oliveira:** gira.

**Aurelio Saraiva:** não tem nenhuma integração com giro aqui, tá?

**Igor Oliveira:** Beleza.

**Aurelio Saraiva:** Eh, tá tudo tudo dentro do próprio ecossistema do do GitHub, né, localmente.

**Igor Oliveira:** Não, perfil.

**Aurelio Saraiva:** Eh, aqui é um pouco do de como funciona, né? A gente usa o GitHub App, né? Uso uma eh uma solução operado operands, né? Que cria um contêiner, né, que roda a IA eh livremente, sem nenhum tipo de trava, né? Eh, a WS Badhrock, a gente usa os modelos.

**Igor Oliveira:** Que que isso quer dizer,

**Aurelio Saraiva:** Olhe falar.

**Igor Oliveira:** Aurélio? Roda livremente sem trava. Que que dá um pouco

**Aurelio Saraiva:** Eh, eh, quando eu rodo o Cloud Code na máquina do usuário,

**Igor Oliveira:** contexto.

**Aurelio Saraiva:** né? Eh, ela tem um monte de travas, de limitações, por exemplo, precisa que o usuário confirme alguma edição,

**Igor Oliveira:** Hum. Tá bom.

**Aurelio Saraiva:** o usuário precisa digitar alguma coisa para poder aí a seguir.

**Igor Oliveira:** Aí fica autônomo mesmo.

**Aurelio Saraiva:** Eh, eh, aqui é 100%omo,

  
  

### **00:13:26**

  

**Igor Oliveira:** Ela segue.

**Aurelio Saraiva:** não tem nenhuma intervenção humana, né? E é um ambiente que, eh, digamos assim, a I tem permissão total, tá?

**Igor Oliveira:** Ela

**Aurelio Saraiva:** Eh, e como é um ambiente seguro, né, assim, ela pode ter permissão total. Se ela quiser deletar o próprio ecossistema que ela tá trabalhando, ela pode deletar e e tá e tá tudo bem, tá? Porque não vai impactar nada, simplesmente vai parar, a tarefa vai quebrar, mas não nada nada de crítico vai acontecer,

**Igor Oliveira:** vai fazer uma branch, vai acabar com a branch dela.

**Aurelio Saraiva:** vai acabar com a branche dela e e o e o o alcance dela é é ter que rodar novamente e começar o processo do zero,

**Igor Oliveira:** Sim, perfeito.

**Aurelio Saraiva:** tá? A a WS Bad Rock, tá? A gente tá usando os modelos lá eh da WS, a gente não tá usando o cloud aqui, tá? Eh, script Python e best, né, que basicamente para fazer todo o processo e os workflow do próprio Git Hub mesmo, que é é o workflow do Git H aqui, tá? É como r dos testes, outros processos a gente acredita já, tá?

  
  

### **00:14:30**

  

**Aurelio Saraiva:** Então não precisa de nenhuma infraestrutura adicional para rodar o os agentes, né?

**Igor Oliveira:** Так.

**Aurelio Saraiva:** A gente já tem tudo que em casa,

**Igor Oliveira:** Tá bom.

**Aurelio Saraiva:** né?

**Igor Oliveira:** E curiosidade, quem escolhe o agente a ser acionado na WS Bed Rock? É, é um,

**Eduardo Maçan:** e

**Igor Oliveira:** é você pré-configurando por tarefa? É um outro agente que seta a configuração que vai

**Aurelio Saraiva:** Não,

**Igor Oliveira:** funcionar,

**Aurelio Saraiva:** não é o agente que seta, tá? É determinístico, tá?

**Igor Oliveira:** tá bom?

**Aurelio Saraiva:** Então, eh, existe o padrão, tá? Então,

**Eduardo Maçan:** Yeah.

**Aurelio Saraiva:** ou seja,

**Igor Oliveira:** Você

**Aurelio Saraiva:** até Um agente de discovery, eu posso ter um modelo diferente para discovery, um modelo diferente para refilhamento.

**Igor Oliveira:** escolhe,

**Aurelio Saraiva:** Isso,

**Igor Oliveira:** você fala discover é o gemino,

**Aurelio Saraiva:** isso,

**Igor Oliveira:** não sei que é o Cludo, não sei Aqui

**Aurelio Saraiva:** isso, isso. Eu posso escolher um modelo para cada tipo de tarefa,

**Igor Oliveira:** está.

**Aurelio Saraiva:** tá? E aí d isso a gente tem um padrão, tá?

  
  

### **00:15:17**

  

**Aurelio Saraiva:** Eh, porém, eh, dentro de um repositório específico, né? Eh, o time pode fazer teste com outros modelos, tá? Então eu disse o seguinte: "Olha, para fazer desenvolvimento de de software vai usar o GLM, tá? Só que o time quer fazer um teste, que acha que talvez o Giminai e XPTO eh possa ter um desempenho melhor para aquele tipo de aplicação. Então o time consegue lá definir que ele quer usar um modelo diferente para aquela para aquele repositório, né? porque talvez tenha um resultado

**Igor Oliveira:** Entendi. E e o essa é curiosidade pura,

**Aurelio Saraiva:** melhor.

**Igor Oliveira:** porque eu tô estudando um pouco de como fazer isso pr para mim, pra turma. Como é que funciona a base de conhecimento nesse caso? É basicamente do projeto ali o que tá instalado no no na pasta do Kit Hub ou tem alguma coisa acessória que ele acessa para ter mais contexto?

**Eduardo Maçan:** É

**Aurelio Saraiva:** Não é 100% repositório.

**Eduardo Maçan:** basicamente

**Igor Oliveira:** 100% repositório,

**Aurelio Saraiva:** Sim.

**Igor Oliveira:** por favor.

**Eduardo Maçan:** não falei que geralmente agentes de código são sempre 100% do do repositório.

  
  

### **00:16:18**

  

**Aurelio Saraiva:** Mas

**Eduardo Maçan:** Eles até,

**Igor Oliveira:** É,

**Eduardo Maçan:** eles

**Igor Oliveira:** como o escopo dele é mais segurança,

**Eduardo Maçan:** até,

**Igor Oliveira:** mais técnico, ele ele necessita menos de contexto de negócio, imagino, né? É mais uma coisa técnica,

**Eduardo Maçan:** até até,

**Aurelio Saraiva:** isso.

**Igor Oliveira:** né?

**Eduardo Maçan:** mas ele pega de arquivos MD que estejam especificados ali para ele, né? Eu não sei como é. Uma curiosidade, Aurélio, que eu que eu ainda não consegui resolver é como é que quando a gente tá usando mais de um agente, como é que a gente compartilha o que fica no ponto cloud, por exemplo, para para um outro agente da o eh como chamou? codex, por exemplo, assumida dali fazer uma tarefa com base no conhecimento que o outro gerou, mas eh em geral eles derivam tudo a partir do repositório mesmo,

**Aurelio Saraiva:** É, então isso a gente tem um problema na CRD, tá? Assim, hoje todo nosso todos nossos arquivos de memória, tá assim, tá tudo baseado no cloud, né? Então assim, cara, eh, se eu mudar para outra ferramenta,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** eu não vou ter o mesmo desempenho.

  
  

### **00:17:23**

  

**Aurelio Saraiva:** Eh, eu até trouxe esse um, essa preocupação uma vez aí, né, que, tipo, a gente tem um monte de processo amarrado em cima do cloud, né, só que a hora que o cloud deixar de ser o melhor do mercado e vir uma terceira ferramenta, cara, é, talvez a gente vai ter que escrever muita coisa de volta aqui e até reduzir velocidade de de entrega, né, novamente, né?

**Eduardo Maçan:** É, é até é um ponto que que tá na minha listinha de estudar como como resolver,

**Igor Oliveira:** О.

**Eduardo Maçan:** não é uma dor ainda pra gente porque todo mundo foi full throttle com o Cloud.

**Aurelio Saraiva:** Uhum. É, mas assim, por isso que Eu a solução aqui eu fiz ela com operand que é uma solução open source multimodelo e badhoock, né? Então se surgir um modelo diferente do cloud ali assim, né? Eu troco na bedrock por pelo outro modelo, né? E eu não mudo nada da minha implantação, né?

**Eduardo Maçan:** Química

**Aurelio Saraiva:** Né? Consigo consigo fazer bastante coisa aqui.

**Igor Oliveira:** G

**Aurelio Saraiva:** Ah, nada de importante aqui. Aqui é um pouco do mais ou menos do workflow, tá?

  
  

### **00:18:31**

  

**Aurelio Saraiva:** Os workflow, tá? Eles são gerenciados por label dentro do próprio eh do próprio GitHub, né? Então eu tenho o label que classifica que ele foi feito um discovery, foi refinado, que tá pronto para desenvolvimento, né? Tá executando e aí eu tenho um DAN em si, tá?

**Igor Oliveira:** E outra curiosidade aqui, eh, nos estágios, então tô lá na em cada uma dessas fases, cover, afilamento, blá blá blá blá blá, o agente que faz passa direto ou tem um outro julgando aquele aquele aquela ação daquele

**Aurelio Saraiva:** Não são vários agentes separados,

**Igor Oliveira:** agente?

**Aurelio Saraiva:** tá? Eu tenho um agente exclusivamente de discover, tá? e ele é separado. Eh, ele finaliza a tarefa dele e entrega isso. Outro faz o refilhamento, finaliza a tarefa dele e e termina,

**Igor Oliveira:** Não, isso eu entendi. Mas tipo, de ao final de um agente ter terminado a sua tarefa,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** existe um master julgando aquilo ou ele simplesmente entrega assumo como

**Aurelio Saraiva:** Não,

**Igor Oliveira:** correto?

**Aurelio Saraiva:** eu entrego a sumo como correto, tá?

  
  

### **00:19:35**

  

**Aurelio Saraiva:** E uma vez que eu abro o pé, roda um um outro agente que ele verifica se eh se o que foi colocado na tarefa eh corresponde ao que tá sendo pedido na ISO, tá?

**Igor Oliveira:** Entendi.

**Aurelio Saraiva:** Eh, tem um tem um review, tá? Mas ele é depois é depois que finalizou a entrega, tá?

**Igor Oliveira:** É um review,

**Aurelio Saraiva:** Talvez faça uma uma etapa aqui.

**Igor Oliveira:** é um review no final e ele compara ao que foi o

**Aurelio Saraiva:** Isso. Isso.

**Igor Oliveira:** discovery.

**Aurelio Saraiva:** Ele compara com o que tá no discovery e versus o que foi entregado no PR se o agente não delirou ali, né, e criou coisas aleatórias.

**Igor Oliveira:** Você tem alguma métrica de assertividade em relação a

**Aurelio Saraiva:** Tá.

**Igor Oliveira:** isso?

**Aurelio Saraiva:** Olha, não tenho eh eu diria que tá em 70% de assertividade, tá? uns 30% eu acabo cancelando, fechando PR e mandando reprocessar

**Igor Oliveira:** Na hora que você tá fazendo aquele gate final ali,

**Aurelio Saraiva:** novamente.

**Igor Oliveira:** você acha que uns 30% tá

**Aurelio Saraiva:** Isso. Eu acho que uns 30% tá errado aqui, tá?

  
  

### **00:20:32**

  

**Igor Oliveira:** errado.

**Aurelio Saraiva:** Ele acaba eh só que isso tá tá diminuindo, tá? Eh, eu tenho ajustado os prompt aqui, né? E e eu tenho fechado aquela vez menos PR, né?

**Igor Oliveira:** Так.

**Aurelio Saraiva:** Tá, aqui é um pouco do workflow. Aqui é o workflow que eu comentei, tá? Eu abro por request, tá? Se o C estiver verde, né? Eh, ele vai pro por review, tá? Eh, esse review aqui ele adiciona, se tiver revisão, por exemplo, do Copaliot humano, qualquer coisa do gênero, um outro agente também responde e aplica as correções também, tá? Então, o agente, o o humano pode dizer: "Ah, não, eu não gostei da nomenclatura que você colocou nesse método, substitui por outra", né? Então, eh, o próprio agente vai escutar essas modificações, aplicar as modificações e rodar novamente o processo aqui, tá? Até tá liberada pro merge. Se o Cai ficar eh falhar, né, falhar algum teste ali, né, um outro agente de fix, né, que também roda o CI aqui para poder resolver, tá?

  
  

### **00:21:43**

  

**Igor Oliveira:** Boa.

**Aurelio Saraiva:** Mas esse esse fluxo aqui tem rodado muito pouco, tá? Eh, geralmente eu já tenho review direto pro merge, tá? Eu geralmente quando chego aqui eh eh o perro já tá praticamente tá pronto já, né? Eh, dificilmente um per tá sendo aberto com problema de teste, né? Então eu tô meio que refinando o os prompt, né, para garantir que durante o desenvolvimento, né, a gente só abra pers que eh que todos os testes estejam passando, né?

**Igor Oliveira:** Perfeito. E existe algum fluxo pós subida de validação do que foi entregue ou o teste que acontece em staging, provavelmente é 100% seguro ali. Eu não preciso me preocupar com com a

**Aurelio Saraiva:** Eh,

**Igor Oliveira:** subida.

**Aurelio Saraiva:** assim, não tem não tem nenhum agente que verifica o que foi que subiu depois do merge, tá? Eh, isso depende do do humano ainda fazer esse processo ainda,

**Igor Oliveira:** passar ali,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** fazer um quezinho rápido para ver se não quebrou

**Aurelio Saraiva:** Isso. Vamos ver que quebrou uma máquina. Mas como os perrs geralmente são pequenos,

**Igor Oliveira:** nada.

**Aurelio Saraiva:** são tarefas muito muito menores, né?

  
  

### **00:22:50**

  

**Aurelio Saraiva:** Eh, geralmente a gente faz o merge e não tem uma necessidade tão grande de acompanhamento, tá? Às vezes, por exemplo, atualizei uma biblioteca, eu atualizei biblioteca, passou os testes, a probabilidade de quebrar isso aqui é muito baixa, em merger mais paraa frente. Ou às vezes o a gente tá fazendo eh aumentando a cobertura de teste, cara. tá, aumentou o cobertor de teste, passou todo, merg eu não preciso me preocupar com o ambiente de produção porque ele só criou mais teste na aplicação, né? Eh, a não ser quando entra um,

**Igor Oliveira:** No.

**Aurelio Saraiva:** por exemplo, de um processo de de refactor, refactor, aí eu preciso acompanhar um pouquinho mais, né?

**Igor Oliveira:** Mas aí é você mesmo que acompanha a pós-produção,

**Aurelio Saraiva:** Isso, isso. O Dev vai ter que acompanhar pós de produção também,

**Igor Oliveira:** tá

**Aurelio Saraiva:** tá?

**Igor Oliveira:** bom?

**Aurelio Saraiva:** Hã, aqui algumas fontes de dados que eu tô utilizando, tá? Então eu olho o próprio repositório para analisar segurança, testes ausentes, né, refect dependências, tá? Mas tem algumas fontes de dados que eu externas,

  
  

### **00:23:49**

  

**Eduardo Maçan:** Да.

**Aurelio Saraiva:** né? Eu tô usando o DP da BOT para analisar a vulnerabilidade da aplicação, tá? para abrir eixos. Eh, o Srap aqui, eh, eu vou integrar ainda, tá? Eh, a ideia consultar o SRAP, pegar a lista de problemas de segurança, padrões de código proibidos, né? Eh, e abrir issos para correção nos projetos. E devo conectar também o dat dog também para eh buscar anomalias de logs, de erros, né, e monitoramento em produção e abrir eixos automaticamente paraa correção, tá? Aqui nesse ponto aqui é que começa a ficar mais interessante o processo, né? Porque eu começo monitorar a produção, tá? para poder melhorar o código da minha aplicação. Então, por exemplo, se der um erro 500, uma num point XPTO lá, porque tá usando MDO, né, cara, esse erro que entra automaticamente já trigaria já uma que o agente já ia investigar, investigaria, né, e já iniciaria a correção,

**Igor Oliveira:** É,

**Aurelio Saraiva:** né?

**Igor Oliveira:** e esse ponto acho que é onde a gente começa a convergir mais com o programa e com os times ali que estão tentando fazer assim.

  
  

### **00:25:05**

  

**Igor Oliveira:** Você deve ter visto o material lá que eu te mudei. A gente ainda tá longe da do estágio de obserabilidade, como você tá fazendo aqui. A gente tá muito mais reativo ainda com os tickets. Mas a provocação que eu, maçã, a Lua estamos fazendo com a turma é chegar nesse momento de observabilidade. Então, acho que talvez possa ser saudável você participar dos fóruns ali de discussão que a gente tá fazendo com de arquitetura desses agentes e tal, para meio que tentar conectar os mundos,

**Aurelio Saraiva:** Угу.

**Igor Oliveira:** porque talvez a gente ganhe tempo com essa tua iniciativa aqui e consiga acelerar da observabilidade do do desolvento resolução dos problemas, mais débitos técnicos aqui, né? Eu acho que é o teu escopo, né? você tá menos preocupado com a sustentação ali do dia a dia, mais com o o que tá errado, né? Ou que tá vulnerável, vamos dizer assim,

**Aurelio Saraiva:** É, no final, no final do dia, é assim, é,

**Igor Oliveira:** né?

**Aurelio Saraiva:** é, eu não tô tão preocupado com o processo do KLO, a sustentação como você, deixa eu tirar a minha tela aqui. Eh, tipo, ah, reduzir a sustentação, reduzir tic e tudo mais. Eu tô muito mais focado, cara, em eh como é que eu tenho processo autônomo de manutenção da aplicação para manter a aplicação sempre eh sempre na melhor saúde possível, tá claro?

  
  

### **00:26:25**

  

**Aurelio Saraiva:** Isso acaba esbarrando em cateló,

**Igor Oliveira:** M.

**Aurelio Saraiva:** sustentação, né? Tem reflexo ali, né? Eh, entendo mais, né? Então da acaba coisando, mas eu não tô olhando para custo nem redução de pessoas, nem redução de de ticket, nem nada disso aí, né? Eh, e eu acho que dá para dá para juntar, tá? O o agente aqui, tá, ele ele funciona praticamente 100% via GitHub, tá? E assim, por mais que eu esteja utilizando o próprio agente para descobrir backlogers, né, nada impede que eu entre no próprio Gate Hub, crie uma ISO, né, e fale por a gente executar, tá?

**Igor Oliveira:** Perfeito.

**Aurelio Saraiva:** Ele não precisa descobrir, eu posso dar a tarefa para ele, tá? E aí, nesse ponto, ô, ô, Igor,

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** eh, dá para trabalhar diversas formas de como é que vocês geram insumos, tá? Vocês poderiam, por exemplo, criar uma aplicação, tá, que de observarilidade,

**Igor Oliveira:** Você

**Aurelio Saraiva:** que tá monitorando alguma algumas aplicações críticas, coletando métricas importante.

  
  

### **00:27:30**

  

**Aurelio Saraiva:** Em vez dela resolver o problema de ticket, né, tentar investigar o problema, né, vocês podem só eh monitorar, identificar o problema e e criar uma iso e delega e delega pra gente.

**Igor Oliveira:** se vira aí.

**Aurelio Saraiva:** Mesma coisa do gira, sabe? Ah, caiu alguma coisa no gira, no gira, no via ticket ali assim que identificou um bug. p\*\*\*, você sabe qual que é o repositório? A, é o core, é o MDO, é coisas assim. Eh, vocês podem ter um processo que pega aquela ISA, tá, e, eh, leve para pro copie uma abre uma ISO do GitHub, né, eh, com todas as informações pertinentes ali e ele mesmo vai fazer o descover e ele mesmo vai começar a executar. Então assim, dá para eu consigo agregar e diferentes fonte de informação aqui, tá? Eh, sem nenhum tipo de dependência aqui,

**Igor Oliveira:** Ó,

**Aurelio Saraiva:** tá?

**Igor Oliveira:** eu acho que você acabou escrevendo o que eu tinha eh desenhado. Até o maçã tinha passado comigo aqui antes da da reunião, mas é esse. Você viu esse deseninho aqui, né, que que eu passei ali no material?

**Aurelio Saraiva:** Eu vi sim.

  
  

### **00:28:34**

  

**Igor Oliveira:** Eh, me parece isso, né? Você tá falando assim, ó, cara, você tem os triggers aqui, você vai lá, você abre o teu ticket, mas de alguma maneira você traz isso também para um backlog paralelo, onde eu posso aqui eu tinha pensado no harness engineering com alguém comandando, mas a mesma coisa. Você vai lá e roda um fluxo inteiro automatizado e aí passa no final para uma um gate humano ali de

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** validação, que aí eu não sei que você não vai ser escalável se olhar tudo, né? Mas de alguma maneira vai ter que ter os seus responsáveis por domínio e aí as pessoas vão vão acabar

**Aurelio Saraiva:** Sim. Sim.

**Igor Oliveira:** fazendo. Agora conceitualmente que eu fiquei pensando aqui me ajuda a a pensar. Até eu maçana lu discutimos isso. Eu tinha um posicionamento, agora eu comecei a mudar de ideia. Esse teu fluxo, apesar de ser 100% no Git Huber, faria sentido a gente centralizar ou pelo menos duplicar a abertura desses chamados nome ajuda também para eu ter um tracking dos problemas encontrados.

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** Eh, tô tô tô em cima do muro aqui nessa história, tá? Do mesmo jeito que eu acho que faz sentido ficar separado, você falando, eu falei:

  
  

### **00:29:43**

  

**Aurelio Saraiva:** Угу.

**Igor Oliveira:** "Cara, mas p\*\*\*, parece uma coisa que é um bug ou é um problema e que que deveria ter sido encontrado por um pela gente.

**Aurelio Saraiva:** Ага.

**Igor Oliveira:** Que que você acha assim, Marcel? Depois eu quero te ouvir também nessa se

**Eduardo Maçan:** Desculpa. Qual que foi a pergunta? Dis de teri isso aqui só porque eu perguntei

**Igor Oliveira:** o deveria duplicar a marcação dele também na

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** Judatec para eu ter o registro desses problemas que eu tô encontrando, sabe?

**Aurelio Saraiva:** É o que o tá falando é é eh eh sincronizar, né? Tudo que tá tudo que o agente descobrir de criar de backlog, né? Eh, enviar isso pro Gira também, né?

**Igor Oliveira:** É isso.

**Aurelio Saraiva:** É.

**Igor Oliveira:** Eu tinha pensado que não que não no começo, mas agora ouvindo eu fiquei com uma puguinha atrás da orelha. Assim, não é um problema mesmo que eu deveria estar metrificando porque senão eu fico com duas bases de dados diferentes de

**Aurelio Saraiva:** É, eh,

**Igor Oliveira:** problema.

**Aurelio Saraiva:** assim, você pode fazer isso aí, tá, Igor? Mas eu não sei o quão saudável vai ser você conseguir gerenciar isso, tá?

  
  

### **00:30:43**

  

**Aurelio Saraiva:** Por exemplo, eu tenho rodando aqui em 10 repositórios aqui, tá? E e eu configuro o número máximo de back do de backlog que ele tem,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** tá? tá configurado para 10 eh backlog no máximo de 10 itens, tá? Eh, senão ele fica a abrindo muito aqui, tá?

**Igor Oliveira:** Tá,

**Aurelio Saraiva:** Então, só nesse processo aqui já ia cadastrar sem is para você,

**Igor Oliveira:** entendi.

**Aurelio Saraiva:** sabe?

**Igor Oliveira:** Em uma rodada.

**Aurelio Saraiva:** Em uma rodada só, tá? Eh, então assim,

**Eduardo Maçan:** M.

**Aurelio Saraiva:** eh, e todo dia ele vai,

**Igor Oliveira:** Alo.

**Aurelio Saraiva:** ele vai tá aumentando, tá aumentando para caramba esse processo. Então, eh, eu não se e eu não sei o quanto que como que vocês vão gerenciar, porque no final do dia vocês vão, ter, se eu tiver uma base de dados, tá, com 100 repositórios acreditas, eh, com esse agente, tá, sem principais aplicações, rodando esse agente de manutenção, eh, a volumetria que vai ter no Gira vai ser altíssima, tá?

  
  

### **00:31:37**

  

**Eduardo Maçan:** Так.

**Aurelio Saraiva:** Eu não sei,

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** daria, tá? Mas assim, você pode replicar, você não precisa de nada do lado de cá, tá? Você pode criar uma aplicação, né, que tá escutando os eventos, né, de criação dessa dessas is com um usuário específico, que é sempre cria com usuário, né, eh, e sincronizar tudo que acontece no dia a dia ali, tá?

**Igor Oliveira:** É, não, volumelo. Se fosse fazer uma coisa dessa, talvez eu deveria fazer uma um acompanhamento meio que apartado para não perder o controle. Acho que eu concordo com você na questão do volume.

**Aurelio Saraiva:** É o que dá, o que o que a gente tá fazendo, Igor, é via por request analyzer, tá? Via por request analyzer, eh, eu consigo acompanhar tudo que o agente tá resolvendo de problema, tá? Tudo que ele tá resolvendo o problema, eu acompanho via request analiz, que é aquele dashboard que eu te mandei ali, que o último link, tá? Eh, ali eu sei eh qual que é o lead time do do agente, que horas que ele tá trabalhando, quantos repositórios tá trabalhando, quem que tá aprovando, eh, qual é o tipo de de isso, né?

  
  

### **00:32:47**

  

**Aurelio Saraiva:** Se é refecto, se é bug, né? Ele tá, eu tô acompanhando e monitorando ali, tá?

**Igor Oliveira:** Esse aqui, né? Ah, Mas é esse, né? E qual dos dois que

**Aurelio Saraiva:** Eh, qualquer um funciona aí. B, tenta o novo

**Igor Oliveira:** é?

**Aurelio Saraiva:** aí. Eh, esse aí, tá?

**Igor Oliveira:** Vocês são chiqu, vocês podem subir num lugar bonito. Se as de vocês, eu fico naquele bendito Google. Ah, legal. Tá.

**Aurelio Saraiva:** Eh, então assim, aí eu eu tô criando, tá? Eh, eh, tem pouco perg aí, na verdade, tá? Porque depois de um tempo eu descobri que o nosso por request online tava com bug, não tava registrando a não tava registrando por request de botes, né, de de agentes autônomos. Aí depois que eu resolvi é que começou a registrar ali os erros, né? Mas era para ter aí pelo menos uns 200 uns 200 per aí aberto, né?

**Igor Oliveira:** Nossa, pô, o merge de humanos aumenta. Que que quer dizer isso?

  
  

### **00:34:00**

  

**Aurelio Saraiva:** Oi.

**Igor Oliveira:** Por que que o merge dos humanos eles ultrapassa do robô?

**Aurelio Saraiva:** Deixa eu ver aqui que eh

**Igor Oliveira:** É volume absoluto?

**Aurelio Saraiva:** em é tempo.

**Igor Oliveira:** Ah, é tempo. É tempo,

**Aurelio Saraiva:** É verdade, desculpa aí.

**Igor Oliveira:** desculpa. É tempo.

**Aurelio Saraiva:** é tempo,

**Igor Oliveira:** Como é?

**Aurelio Saraiva:** eh, teoricamente é mais rápido no no bote,

**Igor Oliveira:** Sim, sim, sim. Achei que era era valor absoluto.

**Aurelio Saraiva:** tá? É. E aí é o que eu tô olhando aí, tá? É para assim, eh, tem umas métricas um pouco mais abaixo aí de eh peres final de semana, criar final de semana, peres fora do horário, né? É, é isso que eu tô tentando focar um pouquinho mais, tá? Fazer com que o agente trabalhe mais 24 por7, né? E o deve chegue de manhã, eh, chegue de manhã e apenas faço review e faço merge, tá? Então, por exemplo, tem uma mais métricas ali, ó, um pouquinho mais acima que sobe um pouquinho.

  
  

### **00:34:55**

  

**Aurelio Saraiva:** Essa aí tá vendo, ó, 45% dos peso fora do horário, no caso, né? São assim, são três vezes mais do que os humanos já, né? Isso com eh isso que a amostragem é pouca ainda, né? Final de semana, né? É, são sete vezes mais perto do que um do que os devum fariam no final de semana, madrugada e amanhecer, horas do dia, né? Então dá para dá para aumentar bastante aí, né?

**Igor Oliveira:** Ah, legal. Ah, muito legal, cara. Eu acho que de acionável aqui,

**Aurelio Saraiva:** Met

**Igor Oliveira:** acho que fica isso mesmo. Não sei se vocês concordam. Tipo, a gente tem essas discussões dos agentes que a gente tá criando para serem autônomos. Eu acho que você poderia ser eh um recurso bem valioso para est na mesa ali com a turma. Eh, e até pela sua experiência já aqui, né, que você já você já deve ter quebrado umas pedras aí que que eles vão precisar quebrar. Eh, enquanto a a unir as métricas,

**Eduardo Maçan:** M.

**Igor Oliveira:** Eu acho que por enquanto a gente pode deixar apartado e eu consigo acho, talvez depois pensar em um jeito de conciliar isso sem deturbar o que eu tô vendo do outro lado, senão também eu eu começo a sujar muito a minha base,

  
  

### **00:36:10**

  

**Aurelio Saraiva:** Aham.

**Igor Oliveira:** eu fico meio cego em algumas coisas aqui.

**Aurelio Saraiva:** É assim, se você sincronizar, eu acho que vai começar a dar subir uns picos ali que e vai eh vai diluir o que você tá fazendo em outras frentes, que vai parecer que você não tá andando saindo do

**Igor Oliveira:** Да,

**Eduardo Maçan:** Eu acho,

**Aurelio Saraiva:** lugar.

**Eduardo Maçan:** eu acho que assim que são as métricas são as mesmas pros dois casos.

**Igor Oliveira:** зак.

**Eduardo Maçan:** A gente mantém separado, é só que as mesmas métricas. E aí você pode ter até um parâmetro de comparação, de análise, mas não botar tudo no mesmo bolo.

**Aurelio Saraiva:** Eh

**Igor Oliveira:** E e a outra turma ali, sabendo que você tá com essa com esse trabalho em expansão,

**Eduardo Maçan:** No.

**Igor Oliveira:** a gente pode focar mais na manutenção operacional, talvez, eh, em reduzir a carga de manutenção daquela do da demanda que aparece e tudo mais e deixar esse lado aqui correndo no débito técnico, né, ou no ou na vulnerabilidade ade sistêmica e que que acho que são duas coisas de escopo um pouco diferentes até de atuação,

**Aurelio Saraiva:** Sim.

**Igor Oliveira:** né?

**Aurelio Saraiva:** E e aí assim, eh,

**Eduardo Maçan:** Ho.

**Aurelio Saraiva:** o time também aí junto com de catelió, né, eles conseguem estar otimizando também outras coisas também no projeto, tá?

  
  

### **00:37:23**

  

**Aurelio Saraiva:** Tipo prompt eh dá pra gente especificar prompt por projeto, olha, eh, o projeto do core é um prom diferente do projeto de person do projeto de asset, né? Porque eu tenho um contexto diferente, né? Eu tenho que otimizar. Então, tem otimizações aqui, né? Significa que a gente pluga o agente no repositório hoje, né? Significa que ele pode est perfeito e funcional assim, ah, já vai sair corrigindo, não. Eh, no geral, os projetos cotle estão padronizados, é a mesma estrutura, mas pode ser que tenha projeto que eu precise fazer alguns pequenos ajustes no prompt, né, por causa daquele projeto, né? Eh, Rob, por exemplo, eu não testei nada ainda, né? Eu testei em TypeScript, eh, Python e Cotlin, mas eu não testei nada de Ruben. Então, por exemplo, se a gente quiser colocar o core no processo, né, talvez precise de um de uma pequena evolução ali no processo de agente, né, para ele suportar rou também,

**Eduardo Maçan:** E eu tenho até medo de ver o que sai do desse negócio falando corração

**Aurelio Saraiva:** né?

**Eduardo Maçan:** para pr pra última versão do como é que chama lá?

  
  

### **00:38:35**

  

**Eduardo Maçan:** Anami aí, porque o negócio tá 12 anos desatualizado.

**Aurelio Saraiva:** Não, é, eu ti eu tenho algumas instruções que eu coloco do tipo, cara, eh, o agente começou a pegar vários problemas, tá, de falha de autenticação em end points, né, mas por quê? Porque é um padrão padrão dentro da nossa estrutura de de aplicação, né? Quem já inicia? A autenticação é o Cong, né? Eh, só que o agente não tem esse contexto que existe o Cong,

**Eduardo Maçan:** А

**Aurelio Saraiva:** né? Então, para ele é uma falha de segurança dentro da aplicação. Aí eu tive que instruir. Olha, qualquer coisa relacionada à autenticação, autorização, blá blá blá, não considere como uma falha. Ignore e busque outra outros problemas. Por quê? Porque senão ele ele fica tentando gerar backlog em cima daquilo que ele tem pouco pouco contexto, né? Ele não conhece crít inteiro, ele conhece aquele repositório.

**Igor Oliveira:** Aí tem um monte de lixo ali que não tem nenhum sentido do de

**Aurelio Saraiva:** É, não, assim faz sentido,

  
  

### **00:39:33**

  

**Igor Oliveira:** abrindo.

**Aurelio Saraiva:** mas eh a questão é que eh paraa gente nesse momento não vale a pena

**Igor Oliveira:** Entendi. Tá muito legal.

**Aurelio Saraiva:** mexer.

**Igor Oliveira:** Acho que a gente poderia, Aurélio, também aqui, não sei se faz, se você tá levando, dando visibilidade disso em algum lugar, senão a gente poderia abrir uma janela na MFL aqui para você mostrar um pouco dos dados, do que você tem feito. Tá levando para algum fórum senior essa

**Aurelio Saraiva:** Cara,

**Igor Oliveira:** história?

**Aurelio Saraiva:** eu só levei isso pro fórum do comitê de engenharia com o Ricardo, tá? Mas eu assim, eu comentei, né? Eh, comentei e saí de férias e fazer, tá? Eh, provavelmente, eh,

**Igor Oliveira:** Você

**Aurelio Saraiva:** amanhã, amanhã o Ricardo não tá também, né? Mas eu devo levar no,

**Eduardo Maçan:** Não,

**Aurelio Saraiva:** hã,

**Eduardo Maçan:** ele tá de

**Aurelio Saraiva:** tá de férias, né? Mas é, mas eu devo levar alguma coisa lá também já para explorar ali com Ana Lu,

**Eduardo Maçan:** férias.

**Aurelio Saraiva:** você também pessoal, né?

  
  

### **00:40:27**

  

**Aurelio Saraiva:** Eh, e conversar um pouquinho mais aí, tá? Mas assim, Igor, não tem nada destrutorado,

**Igor Oliveira:** você acha que faz sentido a gente abrir uma janelinha?

**Aurelio Saraiva:** tá?

**Igor Oliveira:** quer levar um slide na monfol de catelhó dessa história big numbers próximos passos ou que

**Aurelio Saraiva:** Cara, eu eu acho que vale assim como uma uma tipo um slide,

**Igor Oliveira:** você

**Aurelio Saraiva:** cara, de uma oportunidade que a gente tá tá explorando aí, né, e com bons resultados até o momento, tá?

**Igor Oliveira:** explode

**Aurelio Saraiva:** Eh, até lá eu vou ter bem mais repositório. Por exemplo, eu tô com, nesse momento, eu tô com 30 PRs abertos aqui para revisar.

**Igor Oliveira:** é o gargalo.

**Aurelio Saraiva:** É, eu assim, eu eu tô convocando alguns embaixadores aí para ajudar, né? Eh, tipo, conversei com o Marcelinho, conversei com para ajudar ali o Renato, eh, ou Luís ali em na parte de trusth, que ele tá bem engajado, o Manuel também. para distribuir alguns repositórios aí assim para dizer: "Olha, gente, dá uma olhada nesses repositórios, eu dou uma olhada nesses, né? Porque tem que chegar de manhã e dar uma revisada,

  
  

### **00:41:36**

  

**Aurelio Saraiva:** né? Tipo, o agente ele tá configurado para abrir três peres por dia, tá? Esse é o IP dele, tá? Então ele não fica abrindo peres e eternamente, tá, Igor? Então se tiver três PR aberto durante uma semana, ele vai ficar só com três PR aberto uma semana. Agora, se todo dia eu fizer merge desses três PR, todo dia ele vai abrir três PRs.

**Eduardo Maçan:** Agora, Aurélio, uma curiosidade, eh, nas experiências que Okay.

**Aurelio Saraiva:** Что?

**Eduardo Maçan:** tô que eu tô fazendo desse parecidas com isso, eu tô esbarrando sempre no viés de confirmação do agente. Se o trabalho dele é encontrar um uma coisa para melhorar, eh ele a tendência vai ser ele achar, por mais trivial que ela seja, né? Eh, então assim, tem uma grande relevância.

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** É aquela coisa do você está absolutamente correto, aqui está um item de melhoria.

**Aurelio Saraiva:** Ага.

**Eduardo Maçan:** Como é como é que tem sido na sua avaliação desse esse problema ou essa questão tem

**Aurelio Saraiva:** Ah, ele se ele sempre vai buscar coisa para melhorar.

**Eduardo Maçan:** aparecido?

  
  

### **00:42:34**

  

**Aurelio Saraiva:** É assim,

**Igor Oliveira:** tem que vender.

**Aurelio Saraiva:** até até agora assim até eh tem coisa que ele ele ele quer melhorar ali assim, cara, você tá viajando aqui, né? Eh, não não que não faça sentido, mas você tá fazendo uma otimização desnecessária.

**Eduardo Maçan:** É, pois é.

**Aurelio Saraiva:** Eh, e aí acontece, tá? e tem que fazer uma triagem ali do do noss, né? Porque às vezes eu olho cara, esse per que ele abriu aqui não faz nenhum sentido. Preciso preciso fechar. Aí eu tenho que marcar aquela is, né, como ignor, tá? Aí o que que acontece? Na próxima vez que o agente passar para fazer descoberta, né, ele vai ignorar aquele tipo de item. Por quê? Porque se eu só fechar iso, né, na próxima vez ele assim, ele abre outra iso com o mesmo problema e fica eternamente ali.

**Eduardo Maçan:** É, pois é.

**Aurelio Saraiva:** Aí eu tive que criar um mecanismo, cara, como é que eu como é que eu marco uma algo que o agente deveria ignorar, né? Eh, para ele não ficar abrindo internamente,

  
  

### **00:43:29**

  

**Eduardo Maçan:** Porque a gente tem esse esse critério,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** né, de de qual que é o o ganho pelo custo de implementar aquilo lá. Se o ganho, mesmo que o custo for baixo, se o ganho for negligível, nem compensa ir adiante, né? E a gente leva esse esse naturalmente esse tipo deinho na

**Igor Oliveira:** Esse esse ponto é bom.

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** frente.

**Igor Oliveira:** a gente tem algum tipo de frame de priorização, eh,

**Aurelio Saraiva:** Não é filinho.

**Igor Oliveira:** vai passando e vai marcando.

**Eduardo Maçan:** Em outros lugares onde eu já trabalhei,

**Aurelio Saraiva:** É.

**Eduardo Maçan:** a os bugs identificados eram priorizados junto dos issos do sprint. Eh, é assim, e e bugs, não bugs no código sendo desenvolvido necessariamente, mas bugs identificados em produção. Eh, tinha o que não era crítico entrava para priorização. Aqui a gente acho que não tem esse esse tipo de prática.

**Aurelio Saraiva:** É, mas no geral assim, cara, pelo que eu tenho aqui, ó, olhando minha tela aqui, pelo menos 70% é fixo de segurança, né? Tá? É tipo, é SQL injection, é falta de validação em PEFs,

  
  

### **00:44:31**

  

**Igor Oliveira:** É

**Aurelio Saraiva:** eh tem tem várias dessas estruturas assim, né? Eh, exposição de dados sensíveis em logs, né? Eh, isso tá como prioridade ali do do propty, né? De segurança, encontrar vazamento de dados, né, em logs e remover eles, né?

**Igor Oliveira:** Tô dando pitaco aqui até no terreno que é meu, mas talvez com esses achados além de consertar, a gente poderia fazer um retorno pros desenvolvedores para que eles eh tivessem ciência desses problemas que estão sendo gerados, né, para para virar boas práticas. Não, não, não faz

**Aurelio Saraiva:** É, eu diria que,

**Igor Oliveira:** sentido.

**Aurelio Saraiva:** cara, assim, a gente vai passar por o vedor, ele vai ignorar e ele não não é que ele não vai fazer Ele até pode se assustar no

**Igor Oliveira:** Vai fazer nada.

**Aurelio Saraiva:** primeiro dia, mas no segundo dia tá lá fazendo de novo.

**Igor Oliveira:** Ele vai normalizar e

**Aurelio Saraiva:** É, é assim, é por isso que a gente estava querendo criar guard reios,

**Igor Oliveira:** acabou.

**Aurelio Saraiva:** né, para poder evitar isso aí no dia a dia, né, que é eh tinha pilde, que é usar o agente aqui, né, para monitorar os logs do data doog, né, que eles têm ali, eh, para ficar criando novas regras de mascaramento de dados, porque assim, todo dia um desenvolvedor cria uma forma nova de vazar dados e aí é todo dia alguém tem que ficar lá monitorando.

  
  

### **00:45:57**

  

**Igor Oliveira:** H

**Aurelio Saraiva:** p\*\*\*, vazou o CPF num formato diferente aqui. Aí tem que ir lá, né, analisar o log e criar uma nova máscara de configuração, né? Eh, então a gente tá meio que desistindo já do negócio de conscienização e indo pro processo de vamos automatizar e criar guarda de rios porque a gente consegue conscientizar duas, três pessoas, mas o restante passa despercebido.

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** E quanto mais a pessoa usear, cara, mais ela vai desperceber, passar a desperceber,

**Igor Oliveira:** Eu

**Aurelio Saraiva:** porque gera tanto código que ela nem ela sabe, ela nem ela revisa mais do código que ela ia tá gerando.

**Igor Oliveira:** imagino.

**Eduardo Maçan:** É, esse esse é um problema que preocupa, na verdade. É assim, eu acho que a gente tem, a gente vai ter que criar alguma maneira de de garantir que as pessoas se mantenham em contato com aquilo que elas produziram, que é hoje quando você faz manualmente você tem isso, você sabe, ah, tal coisa funciona porque existe aquela feature que foi feita daquele jeito, com aquela característica. Eh, se você não sabe como a feature foi feita, com que características é isso passou despercebido, você só falou: "Não, funciona legal, segue adiante".

  
  

### **00:47:10**

  

**Eduardo Maçan:** Eh, eu eu fiquei com um pelinho ali na assim no último AI Factory lá que que eles fazem ali a um weekly que eu participei, eles falaram: "A gente tá percebendo aqui um aumento de bugs, não sabemos se é por conta de não sei o quê". Falei: "Hum,

**Igor Oliveira:** Ah, é com certeza a viu

**Eduardo Maçan:** entendeu?"

**Aurelio Saraiva:** Não tem uma tem umas classificações erradas lá que tá sendo feita, tá?

**Eduardo Maçan:** Mas assim, será que eu acho que é uma coisa que a gente tem que ficar atento, que o uso continuado não vai levar a interações espúrias ali que a gente não previu e nem o agente previu e isso vai estourar a introdução e a gente vai classificar isso como bug. Isso é uma coisa que assim não me preocupa agora,

**Igor Oliveira:** Ne.

**Aurelio Saraiva:** M.

**Eduardo Maçan:** mas me preocupa na ao longo do tempo,

**Aurelio Saraiva:** M. Sim, ao longo do tempo,

**Eduardo Maçan:** sabe?

**Aurelio Saraiva:** né? Aí aí a gente coloca um outro aí um agente gera problemas, né? E a gente coloca outra agente para resolver, né?

**Eduardo Maçan:** adquire um agente de contextos para todos os contextos sejam mapeados

  
  

### **00:48:10**

  

**Igor Oliveira:** Ja.

**Aurelio Saraiva:** Ah, é isso. É, mas o negócio do do dos bugs, o que acontece, né? É que a gente vai corrigir um texto no botão, tá? tem uma tarefa alterar um texto do botão. Aí o agente ele cria um PR chamado fix. Aí fix já é classificado como bug, sabe? Eh, tem uma questão de nomenclaturas aí que ele de classificação, nem tudo é bug, mas tá sendo classificado como bug porque entra como fix. Ah, coloquei o item a mais, coloquei o item a mais numa IPI lá que precisa para pro negócio. Aí a gente classifica. Não, vamos um fix aqui de botar um campo a mais.

**Igor Oliveira:** que na verdade é um débito técnico e foi classificado como como

**Aurelio Saraiva:** É, é, na, na verdade, deveria ser uma feature, né?

**Igor Oliveira:** Bag.

**Aurelio Saraiva:** Porque um campo a mais é uma feature, não é uma não eh não é um fix,

**Igor Oliveira:** Ô, ô, então, só para ficar combinado aqui,

**Aurelio Saraiva:** né?

**Igor Oliveira:** então vamos fazer um slide eh para para só que é na semana que vem já, porque o Sérgio tá meio apressado por causa do offsite, eu acho.

  
  

### **00:49:15**

  

**Igor Oliveira:** Então, nossa MF vai ser quinta que vem. É, você acha que dá tempo de montar um slidezinho? Eu depois

**Aurelio Saraiva:** Quinta que vem. Deixa eu ver. Quinta que vem não.

**Igor Oliveira:** montar.

**Aurelio Saraiva:** Quinta que vem para mim tá melhor ainda, tá? Porque sexta eu não

**Igor Oliveira:** Ah,

**Aurelio Saraiva:** tô.

**Igor Oliveira:** então aí vamos me manda alguma coisa até terça assim que aí eu pacoto e jogo no na apresentação para tá.

**Aurelio Saraiva:** Tá bom.

**Igor Oliveira:** Eh, acho que é só para dar visibilidade mesmo.

**Aurelio Saraiva:** Não, acho que é acho que é legal nesse momento,

**Igor Oliveira:** Eu te coloco

**Aurelio Saraiva:** acho que é da visibilidade dessa oportunidade, né,

**Igor Oliveira:** eh

**Aurelio Saraiva:** dos resultados e aí depois a gente vê como é que a gente começa a encaixar aí nos outros backlogs

**Igor Oliveira:** acompanhar não.

**Aurelio Saraiva:** até por a gente, né?

**Igor Oliveira:** Legal. Vamos ficar assim. Monta o que você tiver. A hora que você tiver, você me manda, eu já vou encaixando na apresentação e aí eu te ponho no no papo na quinta, se você puder participar. Se não, você brifa algum nossos queridos engenheiros, quem sabe esse aqui, para me ajudar na hora. Eh, na hora de apresentar lá também, mas eu acho que eu peguei o contexto, eu eu consigo passar menos o overview.

**Aurelio Saraiva:** Tá bom.

**Igor Oliveira:** Muito bom, Aurélio. Vai ser legal isso aí.

**Aurelio Saraiva:** Ah, fechou. Agora tô eu aqui,

**Igor Oliveira:** Bacana.

**Aurelio Saraiva:** ó. Vamos lá terminar de revisar isso aqui e mandar um pra frente.

**Igor Oliveira:** Isso aí.

**Eduardo Maçan:** Boa,

**Igor Oliveira:** Valeu, turma.

**Eduardo Maçan:** gente.

**Igor Oliveira:** Até mais.

**Aurelio Saraiva:** Falou time. Tchau.

**Igor Oliveira:** M.

  
  

### **A transcrição foi encerrada após 00:50:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr