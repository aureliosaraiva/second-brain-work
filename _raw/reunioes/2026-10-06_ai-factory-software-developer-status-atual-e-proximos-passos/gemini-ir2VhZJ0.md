# **ð Observações**  

 out. 6, 2026

## **AI Factory Software Developer - Status Atual e Próximos passos**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com)

Anexos [AI Factory Software Developer - Status Atual e Próximos passos](https://calendar.google.com/calendar/event?eid=NGhoNDlwYnMyOTlhc281azljdWdnaGJucTggdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/16Q2tF1lB94YMyBjIxoLC906YR9DjDdqcymvir2VhZJ0/edit?usp=drive_web&tab=t.560ftr1e7v3w) 

  
  

### **Resumo**

Planejamento estratégico de Q4 e automação com Inteligência Artificial e métricas.  
  
**Planejamento e Métricas Atuais**  
Apresentação da agenda de Q4 com foco em automação e métricas do ciclo de vida. Discussão sobre a estabilização de Pull Requests e baixo percentual de refatoração.  
  
**Visão e Automação de Processos**  
Detalhamento da visão macro do ciclo de desenvolvimento e automação de upstream e downstream. Análise de resultados de pilotos em squads.  
  
**Homologação e Fluxo Autônomo**  
Planejamento de homologação, aceite operacional e adoção de fluxo autônomo para sistemas de menor criticidade. Implementação de correções automáticas em code reviews.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação de ferramenta para code review** A definição entre utilizar a solução de mercado Code Rabbit ou a ferramenta interna CH para code review permanece em análise pendente.

  

## **Alinhada**

  - **Cronograma de entrega de experimento de teste A/B** O grupo alinhou entregar um experimento de teste A/B em outubro para posterior avaliação de expansão aos demais times.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves\] Executar Rollout de IA: Realizar o rollout do fluxo de desenvolvimento baseado em IA para as squads no final de outubro.
  - \[Daniel Gonçalves\] Entregar Design System V2: Finalizar a versão 2 do design system para estabelecer fundamentos arquitetônicos e métricas de uso em outubro.
  - \[Daniel Gonçalves\] Integrar Ferramenta MA: Aprofundar a integração da ferramenta MA para automatizar testes de usabilidade em novembro.
  - \[Daniel Gonçalves\] Implementar Aceite Técnico: Trabalhar na validação do processo de aceite técnico para otimizar revisões de código em outubro.
  - \[Daniel Gonçalves\] Validar Runtimes do Harness: Validar o plugin Harness em diferentes runtimes para garantir funcionalidade em diversos ambientes.
  - \[Daniel Gonçalves\] Implementar Aceite de Homologação: Desenvolver o processo de aceite de homologação para validações agênticas ou humanas em novembro.
  - \[Daniel Gonçalves\] Implementar Aceite Operacional: Estabelecer o fluxo de aceite operacional e estratégias de rollback para entregas em dezembro.

  
  

### **Detalhes**

  - **Planejamento de Q4 para a Fábrica de Desenvolvimento de Software**: Daniel Gonçalves iniciou a reunião apresentando a agenda de planejamento de Q4 para a fábrica de desenvolvimento de software da Acredit, destacando a convergência entre temas de produto, design e desenvolvimento de software para abranger métricas de todo o ciclo de vida do produto, superando o foco anterior restrito apenas à escrita de código.
  - **Métricas de Automação e Ciclo de Desenvolvimento**: Daniel Gonçalves apresentou que, entre maio e setembro, foram mapeados cerca de 30 processos automatizados com Inteligência Artificial no ciclo de desenvolvimento, atingindo aproximadamente 67% de automação no fluxo por meio de implementações no Harness. Daniel Gonçalves ressaltou que esse percentual representa a capacidade de automação e não o uso obrigatório simultâneo em todas as frentes.
  - **Platô de Produtividade e Tamanho de Pull Requests**: Daniel Gonçalves e Aurelio Saraiva discutiram a aparente estabilização na produtividade de Pull Requests por desenvolvedor nos meses de agosto e setembro. Foi apontado que o uso de Inteligência Artificial facilitou a codificação de funcionalidades inteiras em bloco único, gerando Pull Requests maiores e resultando na perda da prática de quebrar atividades em entregas menores.
  - **Baixo Percentual de Refatoração no Código**: Daniel Gonçalves e Aurelio Saraiva analisaram o percentual de refatoração, que registrou 4% em agosto e 8% em outros períodos, sendo avaliado como insuficiente em relação ao desenvolvimento de novas funcionalidades. A discussão indicou que a base de código existente nem sempre é revisada ou repensada adequadamente antes da implementação de novas características.
  - **Classificação Automática de Bugs por Inteligência Artificial**: Aurelio Saraiva e Daniel Gonçalves discutiram a métrica de bugs, apontando que o modelo de linguagem classifica automaticamente pequenos ajustes de texto como bugs, elevando o patamar aparente de bugs para cerca de 30%. O grupo concluiu que essa classificação automática estabelece uma nova linha de base (baseline) que precisa ser tratada localmente pelas tribos.
  - **Nível Real de Intervenção Humana na Automação**: Aurelio Saraiva questionou qual é o percentual real da automação de 67% que ocorre sem intervenção humana desde a criação do épico até o Pull Request final. Daniel Gonçalves esclareceu que etapas como revisões de código e merges ainda dependem de validação humana, havendo pontos no fluxo onde humanos são acionados caso ocorram desvios do caminho padrão.
  - **Padronização na Criação de Cards no Jira**: Daniel Gonçalves explicou que a engenharia disponibilizou uma habilidade (skill) de criação para padronizar a elaboração de cards pelo time de produto, garantindo especificações técnicas detalhadas que evitam ambiguidades e falhas durante a execução automatizada pelas ferramentas de Inteligência Artificial.
  - **Desafios na Mensuração de Valor para o Negócio**: Daniel Gonçalves e Aurelio Saraiva debateram a complexidade de medir o valor gerado para a empresa utilizando métricas isoladas como linhas de código ou volume de Pull Requests. A conclusão foi de que o uso de épicos de negócios e a combinação de múltiplas métricas parciais são abordagens mais adequadas para avaliar o impacto real das entregas.
  - **Visão Geral do Ciclo de Desenvolvimento na Era Agêntica**: Daniel Gonçalves apresentou a visão macro do ciclo de desenvolvimento de produtos, estruturada nas fases de definição de Indicadores-Chave de Desempenho (KPI), Discovery, Prototipagem, Desenvolvimento, Hypercare, Experimentos (testes A/B) e Outcome Review, detalhando como os sinais de produto realimentam o fluxo contínuo.
  - **Planejamento de Testes A/B e Ferramentas**: Daniel Gonçalves, Aurelio Saraiva e Ricardo discutiram a necessidade de incorporar o desenho de testes A/B nas etapas iniciais de prototipagem, avaliando a utilização de ferramentas como Mixpanel e Apple (integrada ao Datadog) para automatizar a criação de experimentos por meio de agentes de Inteligência Artificial.
  - **Automação de Upstream e Sinais de Produto em Outubro**: Daniel Gonçalves detalhou o planejamento de outubro para a automação de upstream, utilizando rotinas locais para ler sinais quantitativos e qualitativos de produtos a partir de fontes como Datadog, Mixpanel e análises de avaliações, cujos resultados alimentam oportunidades de negócio e correções automatizadas.
  - **Lançamento da Versão 2.0 do Design System**: Daniel Gonçalves anunciou que a versão 2.0 do Design System será entregue em outubro, estabelecendo a fundação arquitetônica necessária para escalar de maneira sustentável e implementando métricas para monitorar o uso dos repositórios e evitar que cada equipe crie componentes isolados.
  - **Automação de Discovery e Ferramentas de Usabilidade em Novembro**: Daniel Gonçalves apresentou o foco de novembro para aprofundar a automação no Discovery, integrando a versão beta do Protocolo de Contexto de Modelo (MCP) da ferramenta MA para testes de usabilidade e utilizando a ferramenta Bird para consolidar o histórico de reclamações e comentários de clientes sobre funcionalidades.
  - **Resultados do Piloto nas Squads de Orquestração e Aquisição**: Daniel Gonçalves compartilhou os resultados de um piloto executado nas squads de Orquestração e Aquisição, onde 90% a 100% da escrita de cards, criação de componentes, handoffs, código e Pull Requests foram realizados com Inteligência Artificial, com planejamento de rollout para as demais squads entre outubro e novembro.
  - **Aplicabilidade do Fluxo Agêntico em Squads de Backend**: Thiago Goncalves questionou se o fluxo se aplicava a equipes focadas em backend, e Daniel Gonçalves esclareceu que o processo é o mesmo, exceto pela ausência de interfaces visuais e do Harness, que emprega uma triagem com sete critérios para decidir entre rotas automáticas e humanas quando a modificação afeta múltiplos repositórios.
  - **Automação de Downstream e Aceite Técnico em Outubro**: Daniel Gonçalves explicou que, para outubro no downstream, a equipe buscará superar o gargalo de code review validando uma prova de conceito com o fornecedor CodeRabbit ou com a ferramenta interna CH, além de garantir suporte para execução em runtimes como Codex e OpenHands.
  - **Homologação e Aceite Operacional em Novembro e Dezembro**: Daniel Gonçalves detalhou as entregas de novembro e dezembro, incluindo a validação do aceite de homologação em ambientes de stage ou review para definir o nível de validação por agentes ou humanos, a integração do ecossistema Kateló, e o aceite operacional em dezembro com foco em produção e reversões automáticas (rollback) para mitigar incidentes.
  - **Automação Autônoma para Sistemas de Menor Criticidade**: Aurelio Saraiva e Daniel Gonçalves discutiram a aplicação de um fluxo 100% autônomo, sem intervenção humana para aprovar ou mesclar Pull Requests, em projetos de menor criticidade classificados como nível 3 (tier 3), com planos de estender essa prática progressivamente para outras aplicações conforme ganhem maturidade.
  - **Correções Automáticas em Code Reviews com Self-Healer**: Daniel Gonçalves e Aurelio Saraiva discutiram a implementação de correções automáticas (autofix) baseadas em apontamentos da ferramenta Self-Healer durante o code review, visando reduzir as iterações manuais entre revisões antes de encaminhar a demanda para validação humana.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-04dTDhLJ2i0to-8P5kXDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 6, 2026

## **AI Factory Software Developer - Status Atual e Próximos passos - Transcrição**

### **00:02:49**

  

**Daniel Gonçalves:** E aí, ti? Aí você vai ter rodar aí.

**Thiago Goncalves:** E aí, Dani? Obrigado, cara, por ter conectado. Ah.

**Daniel Gonçalves:** ensai do zero para conseguir encaixar ele. Fala alguma coisa aí para ver se a gente tá escutando você

**Thiago Goncalves:** Tá me ouvindo? Tá me ouvindo? Tá meio barulho aqui, cara.

**Daniel Gonçalves:** fala de novo aí.

**Thiago Goncalves:** Tá ouvindo? Escutou aí?

**Daniel Gonçalves:** Sim, tá escutando a gente,

**Thiago Goncalves:** Tô, tô escutando sim.

**Daniel Gonçalves:** deixa eu só compartilhar a tela para você ver. Bom dia,

**Thiago Goncalves:** Bom dia, Ricardo. Tudo bem? Bom dia, pessoal. M.

**Daniel Gonçalves:** estamos todos começar. Bom, aqui a ideia da gente conversar é para falar um pouco do planejamento de P4 para factory de software development. Eh, só uma agenda, né? falar um pouco das métricas que a gente tava perseguindo até então. Eh, falar uma visão de praia que a gente vê do ciclo de desenvolvimento de produtos aqui na acredit. Eh, e até então a nossa factory, ela tava muito focada no ciclo de desenvolvimento de software mesmo, da parte de código.

  
  

### **00:04:32**

  

**Daniel Gonçalves:** Mas em Q4 acho que é a gente começa a convergir alguns temas de produto e design em desenvolvimento software. Acho que a gente começa a lincar vários pontos, né? A gente tem feito bastante alinhamento sobre isso e oportunidade fica mais alta e a gente começa a pegar métricas do ciclo inteiro, né? Não somente da do desenvolvimento de software. Ali acho que ficou pequeno nessa tela, bem pequena. Mas eh o que que são métricas que a gente estava perseguindo até então, né? Se a gente olha esse gráfico superior esquerdo, você tá falando não,

**Thiago Goncalves:** Não,

**Daniel Gonçalves:** acho que só o que entrou.

**Thiago Goncalves:** não, eu não tava falando não. O Denin.

**Daniel Gonçalves:** Não, beleza. É,

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** se a gente olha de eh momentos que a gente conseguiu automatizar,

**Aurelio Saraiva:** eh.

**Daniel Gonçalves:** né, desde que a gente começou a desenvolver software ali com IA, eh foi a partir de maio,

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** né, desse ano, eh de maio até setembro,

**Aurelio Saraiva:** eh.

**Daniel Gonçalves:** a gente no ciclo, na parte de desenvolvimento de software, a gente conseguiu mapear cerca de 30 processos que depende de um ano ou tem

  
  

### **00:05:49**

  

**Aurelio Saraiva:** processo que depende

**Daniel Gonçalves:** nenhum de luta ali no eh no ciclo todo, né? desde o da revisão do PR, da esquerda de corte, de código, escrita de testes, validação. Eh,

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** e no momento para quando a gente olha para pro desenvolvimento do software,

**Aurelio Saraiva:** Ah.

**Daniel Gonçalves:** tá com cerca de 67% desse fluxo automatizado de alguma forma, né? Tipo, a gente fez diversas implementações ali no harness eh essas automações. Esse porcentagem quer dizer que já temos a capacidade de automatizar esses mas não necessariamente que todos os está fazendo uso daí. Isso que aí entra essa luta sim. E a parte upstam que seria a parte de upstream? a parte de discovery, de hipotipação e afins, que a gente já automações, só que aí a gente ainda precisa mapeá-las completamente para conseguir isso. Só que idealmente eh até por isso que tá o perímetro aqui, mas a gente quer marcar tudo para eventualmente conseguir mapear todos os sí. Eh, aqui na perda a com versus o harness, isso aqui só vale um disclaimer que é uma meta que é uma média de 70. Quando a gente olha a semana passada e essa a gente já tá batendo 60, 50% de 12 dopo da obrigatoriedade, né?

  
  

### **00:07:15**

  

**Daniel Gonçalves:** já tem bastante pessoas utilizando eh uma métrica que a gente tava perseguindo também eh acompanhando para ver a produtividade, né, da do nosso desenvolvimento de software, aparentemente a gente atingiu um platô, a gente tava mesa a mesa ali crescendo o número de PS por dev. Eh, e agosto, em setembro, ali, a gente atingiu mais ou menos um patamar bem parecido do nada indica também que a gente vai manter esse patamar em outubro, em novembro, mas vale acompanhar para ver se realmente atingiu o maior número de código novo em produção pro por pessoa. tem uma, não sei se vocês já tem, que é aquela probabilidade dos berres começarem a ficar maiores. Então não necessariamente a gente tá num platô de berres, quer dizer que a gente tá produzindo a mesma quantidade. Talvez a gente trazer uma visão de de linha, de código, de produtos pra gente ter uma noção. Eu ia fazer exatamente esse comentário, eu tava vendo um talking de um cara da Taia, ele tava mostrando um gráfico que no mercado os perres ficaram muito maiores. Por que que é isso?

  
  

### **00:08:24**

  

**Daniel Gonçalves:** que o per fica maioridade

**Aurelio Saraiva:** Ja.

**Daniel Gonçalves:** algumas práticas também, tipo, com o uso da EA ficou muito mais fácil de escrever código e uma prática antiga que os bons de tinham de conseguir quebrar as atividades em atividades menores, entregáveis menores, ela se perdeu um pouco. Então a pessoa pega um éco inteiro e coda ele sozinho. É porque um PR pequeno você faz code o de vídeo mais rápido, sem contra banho de tudo num pedacinho mais rápido. menores, mais interativos, mais rápido. Fazer isso. Bora. Exato. E aquilo, às vezes é mais fácil você pensar no na feature como um todo e você implementar a a feature numa patelada só. Eh, enquanto que e aí você dificulta depois review, entendeu para deploy, etc. Pon também. Eh, enquanto que antes era meio que necessário você fazer per menores com entregáveis menores, porque senão você ia ficar duas semana sem entrega nenhuma. Esse inclusive eu acho que é um desafio de gestão de conhecimento depois porque uma fit inteira fica pela cabeça de uma pessoa que comandou aquele agente em equipe, né?

  
  

### **00:09:44**

  

**Daniel Gonçalves:** Verdade, na verdade vai ficar no código. Sim, sim, sim, sim. Qu ser que cada vez va ser máis difícil como as persoas non están escribendo código van a ter tanta eh clareza na sua cabe todo o código contexto un comentario aquí algunas métricas un poco diferentes sentido a métrica de PR con una métrica que queremos incentivar no queremos conosemos que todo do faso do ja porqueamos que a melhor forma de fase do monitor versus a métrica de developer no queremos incentivar o risco de que importante producir código mayor y no un risco ahí no ent una métrica que queremos queremos monitorear no queremos incentivar en base métricos queir un po e punto falaban agora eu que estamos en o que eu falaba no no breakfast na segunda etapa de ramp de de harness quando estemos ya no escalado vamos a ter que focar en esas métricas por exemplo de calidad agora non temos temos algo de focos foco principal en calidade non porque agora queremos escalar aumentar transformar a forma de traballar de todos os quatro cando ya digamos iso e o xa que un pouco no transmigas enocadas em qualidade do código, não sei qual é o tamanho certo de dentro das aulas.

  
  

### **00:11:23**

  

**Daniel Gonçalves:** É, tipo, ela não tá aqui, mas eh eu já tenho acompanhado aqui o work rate e o change rate também para entender ali quanto tempo lá código é acho que até nesse conteúo do do Ricardo acho que me chama atenção negativamente o percentual pequeno de refactor é muito pouco versus percentual de desenvolvimento de fechado isso indica que a gente tá jogando coisa nova não tá repensando, olhando Basicamente é para isso. Depois assim, eh, como developer, ele vai olhar uma funcionalidade que ele precisa construir e vai olhar na base existente, vai ver como aquilo se encaixa na base existente e repensar a base existente antes de implementar feiture nova para que fique algo harmônico. Mas será que não é porque a gente não tá eventualmente metrificando isso? Porque assim, eventualmente o pra gente para aquela PR grande, ele acabou fazendo coisas fora da especificação original que a gente chamaria de refactor em outra. Toda monização de tem como feature, é porque é um código novo que tá sendo criado e não tá matando o não, mas é diferente. Isso não é refactory, isso é nova arquitetura.

  
  

### **00:12:38**

  

**Daniel Gonçalves:** Refactor é algo mais micro, né? Minha experiência em que é difícil a gente fazer refactor por conta própria. É algo que é direcionado necessariamente pelo dev, porque a tendência dele é construir novo. Sim. Um agente direcionaria para isso? Por exemplo, se a gente colocasse um eh o self noelador, por exemplo, ele dire poderia direcionar poder pedir a trabalhar vendo a oportunidade de melhoria refino que já existe.

**Aurelio Saraiva:** eh duplicadas de coisa, por exemplo, coisas duplicadas, refatória, melhora estrutura de log, melhora uma série de de padrões dentro do projeto, né? Só que ele tem uma limitação, sabe? Ele não consegue fazer um grande refecto na aplicação, né? Ele faz coisas menores, né? para simplificar. Daí aumentou eh febr He.

**Daniel Gonçalves:** era 4% agosto foi 86 relativo importante aa pequeño ese problema podía asistir no pasado se continúa asistendo, mas está mellorando que é un pouco o contrario de os BS non os BS está 20 22 agora temos 30 e 29 aí temosamento a calidade do código é que tem uma questão Yeah.

  
  

### **00:14:00**

  

**Aurelio Saraiva:** classificação, tá? A gente olhou, por exemplo, alguns perg do eh, corrigir texto no site, corrigir um texto, né? Ele cl como um bug e sabe, só que não necessariamente é um bug, às vezes é um ajuste de texto. Então isso vai como a é que é que a classificação é que uma classificação ela é automática. A própria LM decide o no caso, né? Ela que vai decidir o que que ela tá colocando ali, se ela bug fixa. Então, depende da capacidade LM extinguir isso. E ela tá classificando como bug, por exemplo.

**Daniel Gonçalves:** está acontecendo que tal vez o que temos é un novo baseline que é 30% e a partir deí temos que ir tratando de reducir iso. Aí dá para ir mais localmente nas nas tribes. Você ia comentar alguma coisa ou posso passar? Na verdade, sou

**Aurelio Saraiva:** Sobre a parte de automatização ali, tá? É 67. % automatizado, né? Mas eh eu queria saber se a gente consegue eh medir o quanto realmente é automatizado, ou seja, quanto não teve intervenção humana a partir desse momento, né?

  
  

### **00:15:13**

  

**Aurelio Saraiva:** Ou seja, criei o épico, aí eu a gente tem um comando lá que faz a faz o spike, faz o plano, faz a execução e abre o PR e vai até o final pro PR deve revisar, né? o quanto que a gente, digamos assim, aperta o botão para fazer, para começar o processo e o quanto que o dev só tem que ir ao tal final e apertar o M, né? O quanto que a gente tá tá realmente automatizado aqui, o quanto que a gente tem de eh ação do devia, né, para corrigir o fluxo, para garantir que o automatizado funcione, porque isso é o que vai fazer diferença pra gente, sabe? Porque eh se a gente tá falando que 67% é realmente automatizado, não temos intervenção humana, significa que uma vez que eu movi o card no borde do gira, eu poderia startar uma I automaticamente para executar e só avisar o dev a hora que tivesse execut o PR pronto. Então entende que isso é uma coisa diferente aqui. Isso daria oportunidade para eu fazer esse tipo de coisa.

  
  

### **00:16:15**

  

**Aurelio Saraiva:** Mas então, que interess

**Daniel Gonçalves:** automatizado. mapeamento de 30 processos. Sim, tal quais são esses 10 processos que ainda não estão algum exemplo? Tipo, o merge é uma coisa que nunca é certeza. Um outro exemplo também é a revisão do PR. A gente já tem alguns casos que a gente tá conseguindo fazer uma revisão a com COD, mas a maioria deles ainda passa por uma revisão má. Sim. punto de Aurelio, o que está, se quitamos o que está comenzo, e o que está a final do todo entre medio, temos ainda processos automatizar ou é porque dependendo do caso a gente invoca um humano se sair do caminho feliz, por exemplo. E E é isso.

**Aurelio Saraiva:** Isso que eu queria saber o quanto que a gente tá saindo do fluxo, né? Porque assim, eu posso ter lá o comando lá, vá lá e faz, né? Pega, executa, executa tudo, né? Eh, OK. Mas o quanto que o Dev ainda precisou, né, eh, intervir para resolver o que aí a eh não falhou no caminho, sabe?

  
  

### **00:17:27**

  

**Aurelio Saraiva:** E o quanto que eu estaria pronto para pegar um card e executar automaticamente. E acho que esse é o ponto, sabe? Como é que eu faço para executar um card automaticamente sem depender que o dev vai lá,

**Daniel Gonçalves:** Mostrar

**Aurelio Saraiva:** pega iso e lá no code, no cloud code, aperta o enter, né? E e ele tem que aguardar o processo, né? Eu acho que essa visão tem

**Daniel Gonçalves:** casos que a gente tá conseguindo automatizar 100% que acaba tocar

**Aurelio Saraiva:** alguma transpos Cos? Eu acho que esse que é importante pra gente,

**Daniel Gonçalves:** isso. No. talbó.

**Aurelio Saraiva:** sabe? Qual que esse percentual, sabe? Quanto de steing tem durante Sim, sim.

**Daniel Gonçalves:** Eu acho que isso aí vai depender muito mais

**Aurelio Saraiva:** Do card, né? Porque você pode ter um car

**Daniel Gonçalves:** abstrato, que vai depender de muito na direção técnica sobre como vai ser implementação e aí na prática o trabalho que você teria feito no refinamento card durante a sessão com Code. Uhum. Aí vai até um pouco de estilo do né, de como isso varia técnico.

  
  

### **00:18:29**

  

**Daniel Gonçalves:** Lance do car a gente tá padronizando. Não, a gente tem hoje é uma skill que creator que a gente tem pessoas de engenharia é porque a gente entende que tem alguns SPEDs, é o time de engenharia que cria os cards, né? Pos. Então, e isso, a ideia é que essa skill ela consiga a trabalhar com mais e ela padronize a criação dos cards. Então, esse problema de car escrito não deveria é 100% do time de produto já tá usando ger eu não vi tá vi no percentual de produto. É, eu não vem dizer mal escrito, quer dizer específico, é porque às vezes é algo maior, o que tá mais do ponto de vista da funcionalidade final, mas tem detalhe da execução pr não foi feito spike ainda, por exemplo. É, mas é mas aí que tá.

**Aurelio Saraiva:** Spike também a gente tem o comando do Spike e aí que tá. Não, eu eu sei que tem a gente tem um dev lá entender e tudo mais, né? Eh, a execução, né? Mas e a gente já tem uma série de processos para isso.

  
  

### **00:19:29**

  

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Mas aí é qual que é o percepório do transbordo? Porque assim, se eu sei que o pessoal transbordo é um 30%, significa que 70% uma vez que o card foi movido automaticamente na interface, eu poderia executar automaticamente, sabe?

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Eu já podia ter tirar essa carga do dev ter que láar essa tarefa, né, e e abrir o próprio Code só para copiar um texto, um link, né,

**Daniel Gonçalves:** Simante

**Aurelio Saraiva:** e aí delegar a carga cognitiva só para aquilo que é realmente eh só trasboras, sabe?

**Daniel Gonçalves:** complementar e deu todo o código que estamos que foi sin intervenante que agora no con estas métricas alguma cois a gente já tem, acho que outros talvez a gente tem que instrumentar a métrica. Posso trazer uma provocação? Se não sentido agora unicórnio

**Aurelio Saraiva:** fal

**Daniel Gonçalves:** medos de produtividade historicamente é sempre foi uma dor em engenharia, né? Uhum. Eh, como a gente mata produtividade de desenvolvimento, a gente tá entendendo que talvez a gente tem entrado no platô, aí tem questão de número de linhas, mas número de linhas não quer dizer que eu tô fazendo mais coisas, talvez eu tô gerando código menos eficiente.

  
  

### **00:20:53**

  

**Daniel Gonçalves:** Eu tenho a impressão de que no final do dia o que a gente quer é aumentar a quantidade de coisas que a gente entrega para ele. empresa, valor, valor gerado paraa empresa. Eh, óbvio que a gente pode continuar acompanhando os pernas, a gente pode acompanhar número de linhas, etc., Mas seria o nosso objetivo aqui é uma dúvida, aumentar o volume de features, reduzindo aquela aquela parte do bug, porque o bug tá acontecendo quando a gente vê ali features tá caindo, eu tô atuando mais em bug, não necessariamente tô criando mais bug, talvez esteja resolvendo mais bugs, que agora eu consigo dar mais das outros bugs, não sei. Mas onde a gente quer chegar? A gente quer uma linha que pode ser um J curve aqui, pode ser primeiro abaixo para depois subir, mas a gente quer entregar mais feature, aí é esse o nosso objetivo? Não, não necessariamente não, porque se consideramos todo o ciclo e o que você pagou certo e que queremos entregar mais valor valor para o negócio. Isso está certo. Mas como você mede o valor e aí é o desafio, então alguns veces ter máis feitos pode ser entregar e peorar o valor do nexo, non?

  
  

### **00:22:03**

  

**Daniel Gonçalves:** Eh, se de repente non é un tema só de software en xenería, é un tema tamén por produto con un negocio mesmo que de repente vos está lanzando con cásos que o que están facendo é empeorar a experiencia do cliente e que a tasa de comers vai caer,

**Aurelio Saraiva:** Ora

**Daniel Gonçalves:** non? Então é é ben complexo, não? Esse desafio de valor como medida que é certa, como traducir todo o traballo dentro de todo o ciclo e iso é ben difícil, não é? Não ter una medida única. este é um debate eterno, non? Eu evitaria un pouco entrar e tratar de criar essas maquinas porque traballo resultado no tanido visões pares que cada una espacial a concursivas van dando información por ver é unha como se va a tendencia van terras de calidade van ter outras de eh percepão dos negocios, das entregas do trimestre precisar de o impacto nos negocios temos queogar aí por varias métricas parciais para ir tratando de entender un pouco o impacto. per una metrica unica, ben difficile. Acho que eu

  
  

### **00:23:24**

  

**Aurelio Saraiva:** Eh, eu ia comentar é que assim, OK, a gente tem médicas de PRS por débito, tá? Só que e ela não é muito interessante porque se a gente for olhar o próprio Harners, ele tá abrindo 5 se perg para uma única ficha, tá? porque ele faz isso automaticamente. Talvez o interessante aqui é a gente olhar eh eh quantos cards do gira a gente entregou ao longo do tempo, sabe? Porque isso a gente tem a médica de pessoas, né? Ou seja, a gente tem a métrica de head count, tá? A gente tem a quantidade de cards que a gente entregou no tempo. né? Eu consigo condensar todos os PRs aí em uma única card, porque cada PR tem a tem o link do card, tá? E a gente consegue ver se a nossa vazão de de do gira, no caso assim, do car do gira, ela aumentou em relação ao número de head count, porque no final do dia eu eu vou entregar 20, né, para com metade de red count do né M.

  
  

### **00:24:23**

  

**Daniel Gonçalves:** E a gente já teve essa discussão no passado, a gente chegou a conclusão que épicos de negócio seriam a uma boa medida, porque eh eles estão distantes suficientes da implementação para para capturar um pouco dessa percepção de valor entregue pro negócio, né? Sim. Mas épicos de maior complexidade, menor complexidade que pode fazer un modelo de te small. Si, eu podemos dedicar un pouco de tempo e a tratar de mellorar metodologia, mas também não ficaria loco con iso porque un esforço enorme e melhoria sempre definitiva, não eventualmente o que a gente poderia fazerizar algum framework com face pra gente conseguir comparar sim um pouco de tempo a pensar um pouco melhor isso

**Aurelio Saraiva:** O

**Daniel Gonçalves:** avançada que estamos eh aí que que a gente enxerga ali do que que é o ciclo de desenvolvimento de produtos nessa era agêntica, né, na um fluxo agêntico ali. Eh, não sei se ficou pequeno para todo mundo, mas eh separando um pouco, né, o que que eu seria essa fase mais da defensão do CPI que a gente quer mover, eh, etapa de discover que aí envolve negócio de engenharia também.

  
  

### **00:25:52**

  

**Daniel Gonçalves:** Engenharia fazamento sobre etapa de discover quando são produtos mais userface, customer facing, que afins tem etapa de prototipação, construção da interface. Aí aqui que é esse cara quando o card do gir tá pronto para ser implementado com qual comentou seria o momento que eu ia mover esse pad e trigar o ciclo de desenvolvimento. Eh, vamos pro development do que atualmente é onde o Har está hoje, né? Eh, primordariamente, eh, a gente quer entregar esse artefato, né, esse esse novo código ali no ambiente de PVW para conseguir ser validado eh se a PI tá funcionando, se o botão tá funcionando, se a tela tá funcionando. Tem uma etapa de hyper care que é tipo, beleza, entregamos aquele código novo em produção e nada quebrou, né? Tipo, a gente quer trabalhar ali eventualmente num callback automático, se alguma coisa quebrar. Eh, tem uma separação aqui entre o delivery e experimentos saber que apesar de experimentar B ser uma entrega, conceitualmente ele é um pouco diferente do que ele vai tá eh em um grupo bem pequeno. E o que que entra aqui, né, quando a gente fala fala dos loops.

  
  

### **00:27:00**

  

**Daniel Gonçalves:** Cada uma dessas entregas, seja experimental um deliv, ela vai gerar sinais de produto ali, né? Tipo em B do Dog, Muxen Bird, qualquer outro que seja um gerador de efenso ali em produção. Aí a depender do cenário,

**Aurelio Saraiva:** Tut

**Daniel Gonçalves:** né? quando é, sei lá, dependendo do cenário que for bug, que é uma pequena melhoria, fins, ele vai voltar pro paraa etapa de descobre ali. Por que que ele não cai direto quando, sei lá, se é um uma pequena correção, um pequeno bug, por que que ele não cai direto no development do? Porque aqui neste momento, apesar da gente conseguir identificar o erro, né, tipo a uma métrica abaixo ou acima de um baseline ali definido, eh, o agente, né, o fluxo agente, que ele ainda precisa entender em qual repositório ele vai precisar fazer modificações, o que que vai afetar, né, por mais que pode ser uma pequena linha de código ali, a gente precisa garantir que aquilo não vai quebrar. Então ele volta para essa etapa de discovery quando for a um feedback, um discovery contínuo.

  
  

### **00:28:01**

  

**Daniel Gonçalves:** E tem uma etapa de que é o outcome review, que é aí pega os sinais de produto, mas também pega pessoas, pega eh sei lá, decisões de mercado e afins, que aí sim a gente volta pro ciclo inteiro que é definição do KPI ali, que é de fato evoluções mais subrutivas, maiores e afins. Isso aqui é uma visão de praia do que que a gente entende como um ciclo de desenvolvimento. São dous comentarios sobre AB testing, non? E o primeiro o que é a definição do test de desenvolvimento debería estar na etapa mais temprana prototyping quando estar fazendo prototype fazendo um prototype vai já a desenhar qual tipo dez eu preciso fazer para testar a a validez da hipótese que eh o input deste prototype tipo a definição do do teste aqui em cima é eu acho que na verdade faltou essa etapa aqui porque quando a gente fal fala de prototyping no ciclo de produto e design tem teste de usabilidade que acho que é isso que você tá comentando, que é como nós saber, ele é definido na hipótese de solução do problema que ele identificou.

  
  

### **00:29:09**

  

**Daniel Gonçalves:** do do KPI definition aquí xa aquí eu quero atingir un KPI objetivo non não é só un KPI una mis forma de traducir na KPI non con descover eu eh vou a facer unha hipótese que con este prototip eh vou a impactar neste KPI non então para medir iso eh eu vou a desenhar aquí ya un test non é o basis qual é o grupo de controle como vai a desenvolver o prototype como a fazer fazer a comparação, é importante e este desenho fazer aqui já no a final do processo porque execução pode ele tá em dois momentos tem execução e aí você tem a definição de qual teste que o agente mesmo faz isso no início. porque é importante pensar no começo do país e esse punto de do O primeiro de todo entender o beel. Se você não entende o baseline todo o que faz moitos sentidos, tem que ser máis temprano, não? E logo o que é executado do ITES, eh, por que não está en verde aquí? Porque não está dentro do ciclo daente, não? Uhum.

  
  

### **00:30:15**

  

**Daniel Gonçalves:** Então iso é algo que venimos falando que temos que tratar também de automatizar o intestino. Estamos fazendo algumas alguns testes. Você vai falar bom outra um conceito um negócio não terminou? Sim. Não, porque estava remarcando isso porque se vai ser o gargalo, não? E realmente o que está facendo devagar a gente hoje é imito. bastante automatizado, tal vez 67% 100% o que sea maso vai acontecer rápido, mas o ciclo de vites o moito de bagar mo de bagar traer as datas e gasar ver os resultados e mo manual está tomando semanas non então temos que atacar esse problema como podemos crear nosas raios para fazer testing de forma mais automatizada não vai ser 100% automatizada de forma mais automatizada con ferramentas específicas para iso e para Sear c sim. Eh, aí beleza. Eh, vou fazer um ajuste aqui. Falar aqui que a mão dele não parou. É, eu ia pegar esse esse ponto do Ricardo e até acho que diferenciar um conceito que é às vezes eu vejo os times se confundindo, mas são tem propostos distintos.

  
  

### **00:31:30**

  

**Daniel Gonçalves:** Uma coisa é o WB test, outra coisa é o feature tok. Eh, eu eu acho que nessa posição aí a gente tá mais falando de feature, eh, e aí que é essencialmente uma estratégia de delivery, que eu solto o código em produção, mas ele tá desativado. Eh, ao invés de falar necessariamente de eh acho que não, eh, ao invés de falar de de testing, porque eu concordo que testing é uma uma definição que vem tem tem que vir antes porque tá embebido numa eh numa hipótese de produto junto. Mas aquele biteste e eu acho que pode ser os dois na verdade porque lá no início, imagina que o agente ele ele tá lendo sinais, ele vê no data do Dog que tem um problema, um botão que tá tendo range click. Aí ele vai dar duas hipóteses de solução. Uma eu vou mudar o botão de lugar e duas eu vou mudar o cop do botão. Uhum. É o A e o B. E aí ele fala, aí a ferramenta ali, o trilho vai definir que o experimento A vai entrar para 5%, o experimento B vai entrar para 5% e 95% eu vou ficar com grupo de controle.

  
  

### **00:32:31**

  

**Daniel Gonçalves:** Uhum. E aí ele vai entrar e em um bom momento ele vai executar isso. E aí eu acho que na execução pode ser que entre a questão do fature tograf. Sim. Certo. Então por isso que por isso que eles esses dois conceitos eles convivem que hoje a gente usa feiture t para falar assim terminei o desenvolvimento, mas eu não vou liberar isso para todo mundo. 5% da bar. Isso. Mas aí no data lá eu vou vou fixar que 5% é pro A,

**Aurelio Saraiva:** R.

**Daniel Gonçalves:** 5% é pro B e 95% e 90% é de controle. Aí tem que ver se a gente aí o conto do Ricardo, né? A gente tem que ter esse trilho construído para que a gente consiga executar isso. Mas aí tá no no

**Aurelio Saraiva:** no dia a dia do time, tá? Eh, esse tipo de teste B assim e não não tá isso da frente do time de acquisition normalmente o Acquisition que tá ali na ponta comente plataforma não tem esse mesmo porque realmente

  
  

### **00:33:22**

  

**Daniel Gonçalves:** está facendo noites outra capacidade temos que focar mais iso crear como capacidade não sei se todos os outros que temos automatizado. Eu só ia acho que só fechar o ponto que é para mim, confesso que tá incomodando um pouco esse essa sendo que se eu penso na estratégia de continuous delivery e penso em fiting etc, eu fazer um release em produção, por exemplo, para 1% do tráfego é parte do fluxo de desenvolvimento. Hum. Tá? Porque eh eu quero garantir que, por exemplo, essa release não cause nenhum problema em produção. Ah, ele vai com o car você vai ver os sinais. É isso que tá falando. É exato. Uma coisa mais ou menos assim, né? Tipo, passa por dentro do desenvolvimento e alimenta o topo da da cadeia de novo. É, talvez esteja com dificuldade de enxergar mais são diferentes diferentes tipos de sinais. et que impact a ferramenta que a gente usa hoje essencialmente é flexo, né? Será que é a melhor ferramenta desse desenho que a gente tá precisando?

  
  

### **00:34:45**

  

**Daniel Gonçalves:** A gente tá começando a experimentar com Apple e é o Apple na verdade é o datadogrado. E a gente tá experimentando outros para para a nossa continuar, né? Porque nós estamos aí. Beleza. Eh, isso aqui é uma visão de praia que a gente enxerga e que que em Q4 a gente vai perseguir para tentar deixar isso aqui o máximo agente possível. Eh, primeiro tem a parte de upstam. preciser falar um pouco, fal é, eu eu expliquei um pouco lá no no offsite, mas trazendo para cá, a gente tá automatizando toda a parte de upstream, então hoje a gente já tem automatizado a parte de product signals, a gente já consegue rodar rotinas, ainda não tá online, a gente roda local, mas a gente já consegue rodar rotinas para ler os sinais do produto, tanto do ponto de vista eh quantitativo, datado, quanto do ponto de vista qualitativo com word, review, etc. E essas duas coisas elas cospem dois outputs. Um que alimenta eh problemas e oportunidades que a gente vai ter que terar com negócio, entender se faz sentido.

  
  

### **00:35:45**

  

**Daniel Gonçalves:** E o outro que são implementações mais mais direto no código, tanto para bug de técnico, quanto para novas features ou correção, correções rápidas que a gente precisa subir para um teste. Bem, então, signals tá já eh feito. Experiments a gente vai começar a fazer agora. Então, a gente tá testando Mixfel, que tem uma ferramenta de AB teste, e a gente tá testando o Apple também. Eh, a gente já conseguiu criar um teste ali dentro via gente, a gente já conseguiu criar um teste dentro dessas duas ferramentas. A próxima parte é a gente entender como a gente automatiza a prototipação disso. Então a gente lá no piloto, quando a gente falou de prototype interface building com o Lemonp Design System, a gente já tá conseguindo construir interfaces assim 90% fiéis ao design system. Então isso entra no loop. Uma vez que a gente identificou que precisa ir para um AB, o próprio agente prototipa, joga no Figma, do Figma vai pro código via Harness e a gente sobe o AB eh configurado via gente. Então o fluxo, a ideia é essa, né?

  
  

### **00:36:45**

  

**Daniel Gonçalves:** Então, agora em outubro, é isso, o sinal eh a gente já tá fazendo, a ideia é entender como a gente deixa isso online. O loop do AB, a gente já tá testando essas duas ferramentas e a gente quer entender como conectar com o desenho da interface no Figma. E a gente vai entregar agora em outubro o que a gente tá chamando de V2 do Design System. O Design System que tem o ciclo de maturidade. A gente vai, a gente graduou ele numa versão 1.0 em agosto, agora a gente graduou numa versão 2.0. O que que essa B2 vai permitir? Ela vai construir todo o fundacional paraa gente poder escalar de maneira sustentável. O que que isso quer dizer? Ou se eu começar a escalar agora, cada time vai construir seu componente no código. A ideia é que a gente evite que isso aconteça. Então, a V2 traz esse fundacional arquitetônico e ela também traz a base pra gente começar a falar de métricas de uso do design, então como que tá sendo usado o repostório, quantos repositórios estão dentro, quantos estão fora e etc.

  
  

### **00:37:37**

  

**Daniel Gonçalves:** Eh, em novembro a gente faz essa fundação do discover, né? Então, o que que eu tô estudando? Tanto a Burn quanto o MA, eh, dá para o MAS, a gente já tá, o MAS é a nossa ferramenta de toilidade. Hoje a gente já tá conectado na versão beta do MCP do MA que eles criaram e a gente só consegue ler o mês, a gente não consegue inscrever no mes, mas o próximo entrega do time de produto do mês é inscrever. Então, que que eu tô imaginando? Quando eu identifico que eu preciso fazer um teste de usabilidade e não um AB, porque eu preciso testar uma hipótese mais abstrata, isso já inscreve lá, desenha o protótipo no Figma, joga o o teste no mês e o mês e mês coloca no ar. E a gente também tá estudando ter ferramentas de moderação para automatizar e ninguém no time de design precisar entrar e fazer a pesquisa. Então, a em novembro a gente quer aprofundar isso no MA e a Bird também. Eles estão com um produto novo que não entrega só ali o que a gente vê na ferramenta, ele dá todo um relatório com base no histórico sobre essa feature.

  
  

### **00:38:32**

  

**Daniel Gonçalves:** Então, se no product signals a gente ouvir que tem uma funcionalidade de antecipação de parcelas, tá com bug, a B consegue entregar todo um histórico de 2 3 anos de reclamações e comentários dos clientes sobre essa fitma. Então é um produto novo que eles estão lançando, que a gente vai começar uma foto também para entender como a gente integra para melhorar o outcom review ali, isso em novembro, né? E aí esse refinamento para converter a pesquisa no Figma, né? Como que eu crio um protótipo no Figma e já jogo isso no mês automaticamente. E aí em dezembro a ideia que é que a gente estando com essas essas duas bases prontas entenda como que a gente deixa tudo isso online fora da máquina local. Fecha quer ir até o final depois eu real. Então é isso. A ideia é que aí a gente entendendo como deixa online, a gente vai pr para 2027 já com esse problem. Acho que é só para para organizar uma um ponto aqui, né? A gente fez um piloto agora para deixar concreto também o que o que o time tá trabalhando.

  
  

### **00:39:26**

  

**Daniel Gonçalves:** A gente fez um piloto na squad orquestration e acquisition aonde a gente garantiu que 100% da escrita do card foi já usando IA. Quase que 100% 90% criando 90% criando componente com IA ainda como no loop. 100% do handoff do documento com IA, 100% do código e do PR com IA, tanto para design system e telas novas com design system novo, tanto para migração do design system antigo pro novo e com redução de cycle time tanto na frenteou isso aí cycle time foi bom tal legal isso mudou durante dois meses aí agora nós estamos organizando como que a gente vai fazer o rollout disso. para fazer o rollout disso depende de um trabalho de de construir templates no design cen. E aí a nossa ideia que é isso que não tá slide aí, né? Fazer seu rollout entre outubro e novembro, no finalzinho de desafio que a gente tá no final no final de outubro a gente faz o rol para as squads. Aí o que acontece com um pedaço da da esteira que não estava automatizado com Ira vai passar a a estar.

  
  

### **00:40:24**

  

**Daniel Gonçalves:** Esse era esse era o primeiro ponto. Você que levantou foi o mesmo. Tá bom. Bom dessa vez. Pera aí, Thago, que eu já eu só vou terminar aqui o a fala e eu já já te passo aí. Aí, esse é o primeiro ponto. Aí, o segundo ponto que que nós estamos fazendo agora, que o Raul tá testando e a gente tá fazendo outros experimentos, é como é que a gente monta esse loop, né, que é o que o Carol Carol trouxe desde o sinal do produto até a implementação com o teste AB, que no fundo é a materialização daquele slide que você fez anteriormente. É isso. E nesse na no primeiro que eu descrevi, a gente já tá na fase de boltar avançado, no segundo a gente tá testando ainda, entendendo como é que coloca essa produção, ferramentas ferramenta a gente tá sobre como é que a gente cria um orquestrador. Mas mas aí eu achei longo esse esse ciclo em dezembro. Acho que a gente deveria ter uma meta de em novembro já ter um loop rodando, não?

  
  

### **00:41:14**

  

**Daniel Gonçalves:** Então a gente entende que final de outubro a gente já tem um loop de taxa B rodando. Ah, boa. Todos ah, todos os loops e despersão online de tudo a gente é porque tá tudo local, né? Tudo roda na máquina do Raul. Mas a gente por que que não em outubro a gente já coloca alguma coisa rodando, tipo, no orquestrador, tipo open hands, um grande. É porque assim, depende de como a gente vai entregar as coisas em outubro. Eu acho que ainda vai ter muito aprendizado. Beleza, vamos, vamos, vamos viver um dia de cada vez. Então, a gente entrega um experimento youtuber e depois a gente vê que para todos os times. Então, acho que ainda vai ter um desafio. Quer falar?

**Thiago Goncalves:** Ah, o meu ponto é rápido, assim, quando a gente tá falando aqui, principalmente a dependência com o Design System,

**Aurelio Saraiva:** Eu não.

**Thiago Goncalves:** afins, e a gente tá falando muito sobre telas, sobre essas mudanças que a gente faz ali mais na interface e experiência do cliente final.

  
  

### **00:42:06**

  

**Thiago Goncalves:** Mas aí o time pode me corrigir aqui. Minha visão é que a gente tem, sei lá, talvez 80, 70% do time esteja trabalhando mais em de engenharia, esteja trabalhando mais no backend das coisas do que necessariamente na tela. Eh,

**Daniel Gonçalves:** Sì.

**Thiago Goncalves:** o fluxo aqui para para as frentes que são mais backends e afins é o mesmo. O que que muda aqui? O que a gente conseguiria experimentar mais rápido e aprender mais rápido com esse outro foco

**Daniel Gonçalves:** É o mesmo é a mesma coisa.

**Thiago Goncalves:** também?

**Daniel Gonçalves:** Eh, a diferença é que não vai ter essa parte do harness, nem firma, nem nada. Então, quando a gente lê no nos sinais de produto que existe um problema de de back end ou um problema de de consistência da funcionalidade ou de bug, isso já é copo. Isso já é tratado automaticamente via Harnes. E o harness ele tá ele foi criado e ele tem uma bifurcação que ele faz um refinamento, uma triagem e ele entende a partir de alguns são sete critérios, se faz sentido seguir automático ou se faz sentido ir para uma rota humana, porque às vezes esses problemas de back end vão tocar quatro, cinco repositórios.

  
  

### **00:43:11**

  

**Daniel Gonçalves:** E aí nes, nessa triagem a gente entende que não faz sentido ir para uma rota automática quando é muito complexo de resolver, mas tá previsto no Harness essa essa essa esse tratamento também de coisas de back end, não é só front, tá? Não sei se ficou claro. Sim, sim. Temos um minutão.

**Thiago Goncalves:** Beleza. Yeah.

**Daniel Gonçalves:** C. Deixa eu tentar fazer em um minuto a parte do downstam aqui. Essa é a última não? Ou tem mais? É a última. É a última. Ok. Perfeito. Eh, aí conectando, né? O que stream estão fazendo é que em DSAM a gente tem alguns aceites para algumas barreiras pra gente conter, né? Quando a gente fala do code review ainda é um gargalo muito grande eh do ciclo de desenvolvimento. Então, em outubro agora a gente quer trabalhar, a gente tá chamando de aceite técnico, beleza? E a escrever o código, vamos garantir que aquilo ali tá funcional e OK. Eh, a gente tá validando ainda uma poque com fornecedor, que é o COD Rabbit, mas a gente também tem uma ferramenta construída internamente chamada CH, que é eficialmente é o COD Rapt da Credit.

  
  

### **00:44:17**

  

**Daniel Gonçalves:** A gente ainda tá decidindo se a gente vai por esse caminho ou a gente vai para uma solução de mercado. Eh, mas estamos validando esses pontos para a gente romper essa barreira, porque construir código ficou fácil, mas até chegar ele em produção é difícil. Eh, um outro ponto é a gente validar o nosso pluginho harness ali em outros round times, né? Atualmente rodando somente no Code, mas nesse processo de deixar o fluxo inteiro online, quando a gente falou para 2027 ali, eh, a gente quer garantir que ele esteja funcional num Codex, no openhend, o que quer que seja ali. Eh, então a gente já tá validando alguns pontos para tornar ele possível de ser rodado em outros ambientes. Em novembro, a gente quer trabalhar no aceite de homologação. É tipo, ó, beleza, o code review passou, a gente entregou aquele código no ambiente eh de stage ou no ambiente review e a gente quer validar se aquela implementação eh seja de forma humana ou agêntica, se aquele aquela implementação ela tá fazendo sentido. Aqui é um ponto que a gente ainda tá descobrindo como que a gente faz um nerd do r the loop ou não, né?

  
  

### **00:45:25**

  

**Daniel Gonçalves:** dependendo da funcionalidade, dependendo do tia do repositório e afins que a gente eh vai ter um pouco mais de certeza ou não se a gente libera para um agente validar ou para um humano necessariamente vai ter que validar aquele aquela implementação. Em novembro a gente vai receber um reforço, o Mateus eh Castro, ele tá vindo aqui. Aí a gente vai começar a integrar o fluxo de cateló aqui também no nesse ciclo de desenvolvimento agênico. Eh, e em dezembro a gente tá mirando essa questão do aceite operacional, né? Tipo, vamos entregar aquele esse código novo em produção, porque uma vez que a gente resolve esse problema do aceite técnico e homologação, a gente vai entregar muito mais código em produção ao mesmo tempo. E a gente quer resolver esse ponto do hyperc do tipo, quebrou alguma coisa, vamos garantir que a gente faz um rollback para uma versão mais estável para não ficar loucura. Tipo, senão esse incidente um atrás do outro aí defendendo de quando a gente sobe com qualidade código agente em produção. rápido nesse punto de como temos un modelo para tomar a decisão de se o merge automatizado e ainda marin de loop, eu acho que deberíamos conectar con traballo que estamos facendo de criticidade de sistemas e aplicativos que ese vai ser un factor e vamos a querer comar conquistas aplicativos menos críticos para resumir un risco maior en comar a prestar ciclo de automátic con ganando matur conoirendo sistemas

  
  

### **00:47:07**

  

**Daniel Gonçalves:** conectar alguns projetos

**Aurelio Saraiva:** O zelador, por exemplo, projetos que são tier 3, né, que são menos crítico, ele já tem um fluxo eh que a gente tá validando já que é 100% autônomo, né? Não tem humano em nenhum momento do fluxo, nem para provar a PR, nem para fazer o merge dele de produção. Ele faz aí começando a curtir três, começando a validar, né, o fluxo. A ideia esse processo pro R também, aplicações mais mais baixas, né? E testamos. Eu senti falta de uma, acho

**Daniel Gonçalves:** um caminho intermediário, esse ponto de review ao invés de ser 100% automatizado,

**Aurelio Saraiva:** Yeah.

**Daniel Gonçalves:** pensar em caminho em que o review automatizado ajuda a PR a ficar mais pronta para o momento em que o humano vá para lá. M. Eh, então tem esse loop entre reviewer e e harness implementando. É algo que hoje ainda é do tipo você avisando lá pro pro CL COD, olha, tem uns comentários na APR, dá uma olhada, mano. Às vezes, se a gente conseguir deixar isso mais pronto para momento, a aplicação tira um, mas, pô, eu já tive três rodadas de review aqui, eu tenho tá mais pronto, eu acelero o review também.

  
  

### **00:48:22**

  

**Daniel Gonçalves:** É, isso é um ponto que a gente já tá trabalhando em outubro, que é o Xi, ele faz apontamentos, ó. Isso aqui precisa ser corrigido. A gente tá começando a experimentar esse fluxo de autofix eh de correções automáticas baseadas no emplocamentos usando elador. Então, pelo menos a os primeiros reviews até chegar num ponto de humano, pá lidando, né? Tipo, se ficar um bate-volto entre IAS ali, não vale a pena. Tipo, aí invoca aí faz o transbot. Sim. Eh, mas a gente já tava lidando esses pontos para, tipo, se chegou para um ano, tipo, a gente revisa só o que que de fato deu problema. É, a limitação do zerador é que ele não vai ter pro contexto da sessão que gerou a BR, né? Então pode ser que ele vai eh redescobrir problemas que o agente original já evitou, mas acho que vai ver bem. E e é isso. O objetivo é que uno todo online espalhados ficar na praia foram agente nosso para trabalhar. Aí só pegar uma notificação do WhatsApp aqui cai tudo. Quando você fala caiu tudo, você fala vai lá e corri. Exatamente. Resum. Pronto. Não cometa erros, né? Você coloca a cometer erros. Cometa erros. Thaago, valeu aí, viu?

**Thiago Goncalves:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:50:07**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr