# **ð Observações**  

 nov. 19, 2026

## **\<Touch point\> AI Factory Software Development**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com)

Anexos [\<Touch point\> AI Factory Software Development](https://calendar.google.com/calendar/event?eid=MzVpcWM3M2Z2amJtbnZ1MGZtN2lscm5jbG9fMjAyNjExMTJUMTYxNTAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?usp=drive_web&tab=t.hn2wt4f51ai) 

  
  

### **Resumo**

Revisão da engenharia agêntica alinhou produtos com métricas de adoção e debateu migrações tecnológicas  
  
**Vulnerabilidades e fábrica agêntica**  
Debate sobre débitos técnicos evidenciou que análises automáticas expõem vulnerabilidades acumuladas ao longo dos anos. Apresentação detalhou iniciativas da fábrica de software e desafios de migração do design system.  
  
**Métricas e adoção de ferramentas**  
Análise do fluxo agêntico revelou disparidades na adesão das equipes e gargalos conceituais. Casos de sucesso demonstraram aumento de produtividade e maior volume de entregas com o uso de novas ferramentas.  
  
**Capacitação e riscos da automação**  
Lideranças discutiram a necessidade de redefinir habilidades profissionais e trilhas de aprendizado para a era da inteligência artificial. Especialistas alertaram sobre o risco de atrofiar o raciocínio crítico com automações excessivas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Grupo de trabalho para baseline de IA** A equipe debateu a proposta de criação de um grupo de trabalho multifuncional para definir uma linha de base de desenvolvimento eficiente utilizando agentes de IA.
  - **Piloto para job design e treinamento** A liderança avaliou a realização de um piloto para estruturar o novo design de cargos e os treinamentos práticos de letramento em IA.

  

## **Alinhada**

  - **Unificação de habilidades de dados no Harness** O ecossistema de engenharia alinhou a adoção do Harness principal incorporando as habilidades criadas pelo time de dados dentro do monorepo.

  
  

### **Próximas etapas**

  - \[Thiago Goncalves\] Levantar Métricas Design System: Falar com a Carol para obter métricas sobre a migração de telas para o novo design system e o estado atual dos repositórios.
  - \[Thiago Goncalves\] Acompanhar Adoção K: Acompanhar a adoção do K no processo de code review e discutir o uso dessa ferramenta com as outras áreas.
  - \[Eduardo Maçan\] Apresentar Case Reescrita: Estruturar uma apresentação sobre o case de reescrita de PHP para Kotlin usando ADRs para o grupo e para a empresa.
  - \[Daniel Gonçalves\] Disponibilizar Métricas Individuais: Disponibilizar a visão individual das métricas de uso do Harness na página da factory para que os colaboradores não precisem calcular manualmente.
  - \[Felipe Dias\] Apresentar Indicadores Semanais: Apresentar os indicadores de cada time e discutir a evolução do uso do Harness durante a reunião semanal de segunda-feira.
  - \[Felipe Dias\] Discutir análise: Anonimizar a análise realizada no contexto de engenharia de dados e compartilhá-la para discussão futura.
  - \[Thiago Goncalves\] Rodar piloto: Rodar um piloto para fechar o ciclo de design de cargos e integrar treinamentos que permitam aplicar conhecimentos na prática.
  - \[O grupo\] Identificar habilidades: Identificar no mapa de desenvolvimento dos profissionais habilidades fundamentais e gaps técnicos para incentivar o crescimento com IA.

  
  

### **Detalhes**

**Análise de Vulnerabilidades e Débito Técnico**: Durante a reunião, Eduardo Maçan e Ana Lucia discutiram novas vulnerabilidades de tecnologia, com Daniel Gonçalves refletindo que o aumento de vulnerabilidades aparentes decorre de análises automáticas e robôs que expõem anos de acúmulo de débito técnico que agora precisam ser pagas rapidamente ([00:00:12](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.la72vehyqvts)).

-----

**Visão Geral da Agenda e Ciclo de Desenvolvimento Agêntico**: Daniel Gonçalves apresentou a agenda do ponto de controle para alinhar o panorama geral das frentes de engenharia e produto agêntico, destacando o funil de desenvolvimento desde a definição de KPI até a entrega de produtos e a adoção de ferramentas pelas equipes ([00:03:40](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.q8ovgn8hhgc)).

-----

**Produtos da Fábrica de Software Agêntica**: Daniel Gonçalves detalhou as iniciativas da fábrica de software, incluindo o Testador para experimentação A/B (liderado por Mazuk, Raul e Carol), o Super PM em estágio inicial de discovery por Mazuk, e o Design Creator em produção desde 3 de novembro, que prototipa telas usando o design system Lemon Pie e gera cards para desenvolvedores ([00:06:00](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.mi0r5p21l81z)).

-----

**Desafios de Migração do Design System**: Thiago Goncalves relatou negociações com o Figma para atualizar o design system, enquanto Daniel Gonçalves e Thiago discutiram os desafios e métricas de migração para o novo Lemon Pie, ponderando se devem forçar a migração dos times ou instrumentar agentes para o design legado ([00:08:17](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.esrbrfe192eb)).

-----

**Evolução da Camada de Memória e Agentes de Automação**: Manoel Jose De Freitas Neto explicou a implementação de uma camada de memória compartilhada de repositório e aprendizado para ensinar agentes a usar o design system, enquanto o grupo debateu a acumulação de funções do agente "zelador" (OpenHands), que atua como testador e verificador de segurança ([00:10:38](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.41hy4urkpe9j)).

-----

**Evolução e Nomenclatura do Revisor de Código**: Daniel Gonçalves e Thiago Goncalves discutiram a evolução do revisor de código (inicialmente chamado de Xi, referência ao ki do Dragon Ball Z, e apelidado internamente de Quality Intelligence ou Open Code Review), reconhecendo que o nome original gerava ruído executivo e técnico ([00:13:49](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.pyvauuhm98ii)).

-----

**Critérios de Revisão de Código Humana versus Automatizada**: Ana Lucia e Eduardo Maçan debateram a necessidade de a cultura evoluir para superar o apego humano ao code review, concordando que cerca de 80% do código enviado para produção pode dispensar validação humana estrita com responsável por CPF, reservando critérios rigorosos apenas para itens críticos ([00:16:36](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.n032rtb1nxo2)).

-----

**Testes Automatizados e Práticas de Engenharia**: Felipe Dias discutiu a aplicação de testes orientados por comportamento (estilo TDD agêntico), enquanto Manoel Jose De Freitas Neto detalhou frentes em andamento como observabilidade by design, segurança by design, e camadas de memória de repositório e revisão integradas ao Harness ([00:19:00](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.4cmk8xbr7h1p)).

-----

**Prova de Conceito de Reescrita de PHP para Kotlin**: Eduardo Maçan apresentou o progresso de uma prova de conceito interna de reescrita de aplicações PHP (Laravel) para Kotlin (Spring) utilizando a base de ADRs como guia, com planos de formalizar a apresentação do caso de sucesso para a empresa ([00:20:00](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.ib9aipghdq17)).

-----

**Métricas de Adoção do Fluxo Agêntico e Funil por Card**: Daniel Gonçalves apresentou o histograma semanal do funil de fluxo por card do Jira, mostrando que cerca de 30% do trabalho não utiliza o fluxo agêntico completo, e destacando que equipes usuárias do Harness entregam mais unidades de trabalho por semana, embora isso varie conforme a granularidade de cada time ([00:22:46](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.vs72dhmramwl)).

-----

**Papel dos Embaixadores e Engajamento das Tribos**: Ana Lucia apontou que pessoas embaixadoras muitas vezes sentem falta de clareza sobre o que é esperado de suas funções, ao passo que Daniel Gonçalves e Felipe Dias reconheceram falhas de comunicação da fábrica e a necessidade de apoiar tribos com baixa adesão, como engenharia de dados ([00:25:14](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.clb052i10yja)).

-----

**Dificuldades de Adoção e Ambiguidade Conceitual**: Felipe Dias relatou que a baixa adoção em engenharia de dados decorria de falta de validações de instalação e confusões conceituais entre o Harness e plugins, gerando receio nas equipes, complementado por Daniel Gonçalves sobre o medo de fazer perguntas básicas em fóruns abertos ([00:27:29](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.tl0ipht5k8f6)).

-----

**Análise de Aderência por Squad e Oportunidades de Alinhamento**: Daniel Gonçalves revisou dados de adesão por squad em contratos, risco, observabilidade e SRE, identificando disparidades internas nas tribos, enquanto Eduardo Maçan ponderou sobre o uso de ferramentas como o Temporal na orquestração e a necessidade de unificar skills com a área de produtos de dados discutida por Thiago Goncalves e Felipe Dias ([00:30:24](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.ga5b05542ts1)).

-----

**Caso de Sucesso da Modernização de Collections**: Daniel Gonçalves apresentou as métricas do time de modernização de Collections, demonstrando que a adoção do Harness desde o início de setembro resultou em maior volume de PRs, produtividade superior à média da Creditas e menores taxas de refação de bugs ([00:35:01](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.vi3kzmhudr9o)).

-----

**Avaliação de Senioridade e Perfil Builder no Desenvolvimento Agêntico**: Daniel Gonçalves propôs a criação de um grupo de trabalho para definir uma linha de base (\*baseline\*) sobre o que constitui um desenvolvimento eficiente com inteligência artificial, avaliando saídas de prompts e métricas de consumo de tokens em vez de apenas focar no código gerado ([00:38:17](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.sr1iq2udadan)).

-----

**Capacitação, Trilhas de Aprendizado e Desenho de Cargos**: Ana Lucia, Manoel Jose De Freitas Neto e Thiago Goncalves discutiram a importância de as lideranças incentivarem o uso de conteúdos de builders e cursos no mapa de desenvolvimento profissional, abordando a necessidade de redefinir o \*job design\* e estabelecer habilidades inegociáveis para o futuro com inteligência artificial ([00:42:08](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.gf7jhv7rjmls)).

-----

**Análise de Habilidades de Dados e Riscos da Automação**: Felipe Dias compartilhou análises cruzando o manifesto builder com métricas DORA e indicadores de fábricas, enquanto Thiago Goncalves e Felipe alertaram sobre o risco de atrofiar o raciocínio crítico de desenvolvedoras e desenvolvedores caso a automação remova completamente o julgamento humano dos fluxos de aprovação ([00:47:29](https://docs.google.com/document/d/1YoCqIUDX0mCKpB7gpC85tR7WsxyecK0K-HKoBX0ZHxE/edit?ouid=108913238464406425154#heading=h.ec48jd9aacsh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=UbvSmYXO4YVPxUiX8o2eDxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 19, 2026

## **\<Touch point\> AI Factory Software Development - Transcrição**

### **00:00:12**

  

**Eduardo Maçan:** Oi, boa tarde.

**Manoel Jose De Freitas Neto:** Boa tarde, gente. Tudo bem?

**Ana Lucia:** Hello.

**Daniel Gonçalves:** Á,

**Ana Lucia:** Eu tava vendo agora para do technology, eh, vulnerabilidade nojável, eu já tava p\*\*\* m\*\*\*\*,

**Eduardo Maçan:** Ne. É, eu vi isso também no no horário do almoço. Nem vi aqui. Vi no uma notícia que me mandaram

**Ana Lucia:** mas parece que não é tão grave quanto as outras, né? Enfim.

**Eduardo Maçan:** Java for Shell lá.

**Ana Lucia:** A vida tá difícil, né? Yeah.

**Daniel Gonçalves:** É, fico pensando se essas vulnerabilidades elas estão ficando mais aparentes porque tem robôs olhando para elas ou da gente tá implementando com robôs, tá aparecendo essas vulnerabilidades.

**Eduardo Maçan:** Não, eu eu acho que assim tem mais vulnerabilidade porque tá tendo mais análise automática e etc, mas eu acho que bom isso do ponto de vista das vulnerabilidades do ponto de vista de ataques que a gente tá vendo por aí. Putz, todo mundo tem anos e anos de priorizações e ou, né, não priorizações de de débito técnico, de então essas coisas.

  
  

### **00:02:18**

  

**Eduardo Maçan:** Agora tá todo mundo, como diziam, conhecido, com o traseiro na janela, né? Então, essas dívidas vão ter que ser pagas rapidamente.

**Ana Lucia:** É, eu acho que essas vulnerabilidades sempre, minha é minha teoria, tá? Minha teoria que sempre existiram. Agora só a galera tá descobrindo mais rápido, entendeu?

**Eduardo Maçan:** S

**Ana Lucia:** Porque tem os mecanismos pra gente descobrir que tem vulnerabilidade agora são muito rápidos e meio que quase qualquer um consegue descobrir uma vulnerabilidade. Antes a pessoa tinha que ser um pouquinho mais ligeira, né?

**Manoel Jose De Freitas Neto:** É concordo

**Thiago Goncalves:** E aí, pessoal, tudo bem?

**Daniel Gonçalves:** Beleza. Ja.

**Manoel Jose De Freitas Neto:** gente. Sì.

**Thiago Goncalves:** Firmano,

**Ana Lucia:** Ti tá querendo me matar desde a semana passada. Você sabia?

**Thiago Goncalves:** por que eu tô querendo te matar?

**Ana Lucia:** Consegui nada.

**Thiago Goncalves:** de eu tô querendo matar negócio que não priorizou e não deixou a gente criar um produto de dados para eles quando essa

**Ana Lucia:** Ah,

**Thiago Goncalves:** m\*\*\*\*

**Ana Lucia:** só tem um zilhão de requestes por dia na data prévia e sendo armazenadas.

  
  

### **00:03:40**

  

**Ana Lucia:** Não é nada. Yeah.

**Thiago Goncalves:** e vai ser e ainda vou aumentar a volumetria e ninguém me fala eles não conseguem processar o que já tem lá. Eu fiquei sabendo pelo alê hoje por causa de MLE que o Caio foi pedir para aumentar a infraestrutura lá do da préq. Eu falei: "Vocês estão querendo fazer eu perder meus últimos cabelos aqui".

**Daniel Gonçalves:** Que isso, man? Eu ten muito cabelo aí, velho.

**Thiago Goncalves:** Rapaz, Thago de um ano atrás não diria a mesma coisa.

**Daniel Gonçalves:** Bom, pessoal, acho que eu vou começando aqui. É, a única pessoa que deu confirme e ainda não veio é o Felipe. Aí os demais que não puderam. Na verdade,

**Thiago Goncalves:** O incidente também ali.

**Daniel Gonçalves:** acho que paraas próximas,

**Thiago Goncalves:** Acho que ele não vai conseguir.

**Daniel Gonçalves:** paraas próximas, eu acho que eu vou olhar também um horário melhor, porque esse pósalmoço às vezes é ruim para algumas pessoas, mas eh a ideia que dessa desse tch point, né, trazer uma visão aqui de algumas eh um panorama geral do que que a gente vem trabalhando, porque às vezes na Mont Review e algumas outras agendas não dá para ir tanto no detalhe do que que a gente tem trabalhado.

  
  

### **00:04:54**

  

**Daniel Gonçalves:** Eu acho que é bom também pra gente ter essas trocas eh com as mudanças de engenharia para que rumo que a gente tá tomando, né? Pegar algumas percepções de cada frente ali também. Eh, aí trazendo uma visão de agenda, né? Tipo, é uma visão de onde que estamos, né? em relação ao ciclo de desenvolvimento de software de produto agêntico ali. É, vou trazer um case também que é do time da Lua até a gente não combinou, mas eu

**Ana Lucia:** É bom que eu nem tô sabendo do que do meu time, mas eu gosto assim, quando a galera vai, eu nem tenho que pedir. Yeah.

**Eduardo Maçan:** Eh,

**Daniel Gonçalves:** que é um time que tá com muita adoção do Harnes e tem várias métricas de engenharia que foram melhoradas ali depois que a galera adotou aí, tipo, é mais trazer uma motivação. E por último, eu quero aí é mais discussão, acho que é mais pra gente debater um pouco se der tempo. Eh, como que fica o elo, né, entre AI Factory e Prodtec. E aí pode ter que eu tô incluindo produto, design também, não somente engenharia, com esse novo perfil builder, né, que é eh tá nascendo,

  
  

### **00:06:00**

  

**Eduardo Maçan:** Угу.

**Daniel Gonçalves:** no acreditas, que é do tipo, a gente traz uma ferramenta, um fluxo que é obrigatório, mas como que a gente permite que o perfil builder também contribua e evolua o fluxo ali? Aí eu vou trazer um pouco dessa visão que a gente vem pensar dentro da factory. Eh, se a gente olha o fluxo de desenvolvimento, né, desde uma definição do KPI até o a entrega de em alguns produtos hoje. O mano gosta até de falar que a gente tá criando uma fábrica de software, que é a gente tem alguns produtos que estão contemplando eh esse fluxo agêntico aqui, né? Um deles é o testador, que é é uma iniciativa ali do produto e design, tá? O Mazuk, Raul, Carol, eh, para experimentação AB, né? Tipo, ele tá bem nessa etapa de discover e experiment design aqui. Na verdade,

**Manoel Jose De Freitas Neto:** Sh.

**Daniel Gonçalves:** em discover tem um outro produto que o Mazuk tá iniciando também que é o Super PM, eh, que aí é tipo, tá pegando outros elementos ali de discovery de produto e tal.

  
  

### **00:07:10**

  

**Daniel Gonçalves:** Tenho contribuído com ele em alguns pontos ali, mas ainda tá muito incipiente. Eh, não dá para eh escalar isso ainda, né? Tipo, ainda tá bem no início. Temos o Design Creator,

**Eduardo Maçan:** Ah.

**Daniel Gonçalves:** que esse sim já tá em produção,

**Eduardo Maçan:** Ah.

**Daniel Gonçalves:** já tá disponível para os fluxos que envolvem tela de usuário e que tenham eh utilizem a nova o novo design system, né, que é o Lemon Pie, idealizado pela Carol ali. Eh, já existe um fluxo agêntico para ele, né? Então, se existe uma atividade que é uma construção, uma edição de tela, o design creator, ele vai criar uma prototipação, eh, que é a carcaça ali da tela e também vai criar uma a interface em si, né, tipo de alto nível ali, de alta fidelidade e já cria o card pro dev apenas colocar os elementos de React, de JavaScript, Typescript, afins ali para para ela de fato funcionar no repositório ali, né? Ele já funciona desde o lançamento foi no início de novembro, dia 3 de novembro. Eh, já tem alguns times que estão experimentando.

  
  

### **00:08:17**

  

**Daniel Gonçalves:** Eh, a gente ainda tem uma fase que a gente tá precisa metrificar melhor o uso ali do design system e afins. Existe também um desafio eh para isso que gera valor, que os produtos que ainda não usam design system novo, né, utiliza o antigo, ainda não tem automações para telas. nessas nesse design system antigo aí eu tenho visto até com a Carol eh o que que vale a pena, né? Tipo, a gente força os times a migrarem para esse novo design system e depende de priorização de produto, outros pontos. Ou a gente faz uma forma também de instrumentar agentes ali para pro design legado, né? Eh, a gente ainda não chegou numa decisão sobre isso. Pode falar, tio.

**Thiago Goncalves:** Ô Dani, não sei se você sabe se que a Carol tá saindo da Creditas, não sei se chegou para Ah,

**Daniel Gonçalves:** Qual delas? A, com C ou com K?

**Thiago Goncalves:** conselho, aconselho.

**Daniel Gonçalves:** Eu não sabia.

**Thiago Goncalves:** Ah, não, tá bom.

**Ana Lucia:** M.

**Thiago Goncalves:** É porque eu tava discutindo bastante com ela sobre esse ponto, inclusive tava negociando com a Figma lá, um projeto que talvez eles ajudaria a gente a atualizar o o design system e afins, né?

  
  

### **00:09:29**

  

**Thiago Goncalves:** Você tava discutindo com a Carol, com você ou com K?

**Daniel Gonçalves:** Qu as duas

**Thiago Goncalves:** Com as duas. Ah, não. Beleza. A a visão que eu tinha ali com a Carol, com C, é que o cenário ideal, na verdade, seria a gente trabalhar na migração, assim, sabe? Não ter um projeto, tipo ir colocando no backlog da galera de de fazer todas as atualizações do design system. fz até para manter os mesmos padrões, reaproveitar os componentes e afins. Esse caminho me parece ser o mais interessante. A minha dúvida aqui que eu não sei se a gente teria como fazer seria a gente tentar fazer isso meio que de maneira agêntica também, sabe? O reduzir o máximo de esforço, tentar fazer uns uns bets ali, sabe? Pegar uns times e experimentar alguma coisa de fazer a atualização do Design System.

**Eduardo Maçan:** Vai,

**Thiago Goncalves:** Eh,

**Eduardo Maçan:** vai.

**Thiago Goncalves:** talvez um agente que seja especialista em fazer isso, sabe? Eu acho que aí tem pouco o o impacto dessa frente do design creator, por exemplo, ele só vai se concretizar quando todo mundo migrar o design system.

  
  

### **00:10:38**

  

**Thiago Goncalves:** Mas uma coisa que eu não tenho, é, não sei se a Carol com K consego levantar depois, eh, quão longe ou perto a gente tá nas migrações, sabe? Tipo assim, falta 90% das nossas telas hoje tá no design antigo. Eh, utiliza design antigo e tal.

**Daniel Gonçalves:** É,

**Thiago Goncalves:** Não sei se a gente informação.

**Daniel Gonçalves:** a gente tem a gente tem métricas disso. não trouxe aqui hoje, mas tipo de repositórios, de aplicações que são elegíveis para usar o lemonpie, as que não são, que aí precisaria de uma migração mais hard e tal, eh a gente tem essa visibilidade dali pra gente planejar a migração em cima desses números.

**Thiago Goncalves:** Acho que vale falar com a Carol para levantar um pouco essas informações e tal. Mano,

**Daniel Gonçalves:** No.

**Manoel Jose De Freitas Neto:** É sobre esse desenvolvimento, essa mudança agêntica. Eh, a gente tá subindo uma camada de memória compartilhada ali de repositório para eu acho que vai e além disso a gente tá ensinando o que

**Eduardo Maçan:** Eu

**Manoel Jose De Freitas Neto:** aos a usar os componentes do design system e também a usar o design creator.

  
  

### **00:11:49**

  

**Manoel Jose De Freitas Neto:** Então acho que passando essa fase a gente vai conseguir fazer essa parte agêntica bem bem fácil.

**Eduardo Maçan:** M.

**Daniel Gonçalves:** É, a gente pode até instrumentar isso de forma online, né, para não depender de, sei lá, token do dev para fazer essa migração,

**Manoel Jose De Freitas Neto:** É exato.

**Daniel Gonçalves:** né?

**Thiago Goncalves:** Sim,

**Manoel Jose De Freitas Neto:** Dá até para fazer para o zelador fazer isso daí. Tranquilo.

**Thiago Goncalves:** o zelador tá cada dia mais acumulando funções.

**Manoel Jose De Freitas Neto:** É, é que a gente põe a gente expõe uns nomes muito ruim nas coisas, cara. O zelador é é uma

**Eduardo Maçan:** Zelador, não dá para falar mal que foi o Sérgio que batizou.

**Thiago Goncalves:** Sério?

**Ana Lucia:** que ia falar.

**Manoel Jose De Freitas Neto:** é que o zelador não é mais ele não corrige só mais bug.

**Ana Lucia:** Ele tá ouvindo essa gravação aí.

**Manoel Jose De Freitas Neto:** Tem uma porrada de agente lá. O testador tá no zelador.

**Daniel Gonçalves:** Eh

**Ana Lucia:** O zelador ele virou o prédio inteiro,

  
  

### **00:12:38**

  

**Thiago Goncalves:** Deixa deixa a Iá começar a abrir processo

**Ana Lucia:** né?

**Thiago Goncalves:** trabalhista. Esse zelador ele é testador, ele é de segurança.

**Eduardo Maçan:** É,

**Thiago Goncalves:** Ele o que que ele acumula de função é uma sacanagem.

**Ana Lucia:** faz todas as funções para cuidar do prédio.

**Daniel Gonçalves:** Sim.

**Thiago Goncalves:** Ah.

**Eduardo Maçan:** é que no fundo vai falando aqui o osilador É, é o open hands, né? E aí, a gente colocou, basicamente o que a gente precisava é alguma coisa que gerenciasse um fluxo contínuo e tivesse uma especialidade ali, né? Então assim, eh eh existe o zelador dentro do zelador ainda, mas agora a gente tem mais coisas em cima desse mesmo harness ainda.

**Thiago Goncalves:** Sim,

**Daniel Gonçalves:** Sim,

**Thiago Goncalves:** é o síndico. Daqui a pouco ele vai ser promovendo.

**Eduardo Maçan:** É, é, né?

**Daniel Gonçalves:** mas boa. Tá? Aí a gente tem o harnessd, né, que é o que a gente chama de harness historicamente dentro da factory aqui, que é o plugin que tá atualmente no cloud code, eh, que é onde de fato ocorre a implementação, né, o build ali do código, eh, que também tá em PR, a gente tem feito diversas evoluções aí, eh, em cima dele em questão de otimização de seja de custo de token, seja de performance mesmo, de velocidade de trabalho.

  
  

### **00:13:49**

  

**Daniel Gonçalves:** Eh, Arnes. Arnes.

**Eduardo Maçan:** Não, não,

**Daniel Gonçalves:** Não.

**Eduardo Maçan:** eu mandei porque interromper, mas tem arnês, é equivalente a alguns dos sentidos de harness em português mesmo.

**Daniel Gonçalves:** Ah,

**Thiago Goncalves:** Mess

**Eduardo Maçan:** Arnes.

**Daniel Gonçalves:** ah, eh, temos o Xi, né, que é o revisor de código, que também tá sendo constante evolução. A gente tem diversos trabalhos que t sido feito ali para melhorar ele.

**Ana Lucia:** Desculpa minha ignorância.

**Daniel Gonçalves:** e osadores.

**Ana Lucia:** Xi, nomenclatura nossa. Mercado é o modelo X. Vem de onde esse nome?

**Daniel Gonçalves:** Então,

**Thiago Goncalves:** Essa é a mais maluca para mim.

**Manoel Jose De Freitas Neto:** da mesma forma que o zelador e o testador vieram. Acho que foi isso,

**Ana Lucia:** Alguém no universo falou:

**Manoel Jose De Freitas Neto:** mas a gente tava lidando de quality,

**Ana Lucia:** "Tem que chamar de X.

**Manoel Jose De Freitas Neto:** eh,

**Thiago Goncalves:** Mas a essa foi não foi?

**Ana Lucia:** E tem que ser que ser um X com um com Q na frente. Ã,

**Eduardo Maçan:** E isso é é o conceito oriental de energia, mais ou menos, né?

  
  

### **00:14:43**

  

**Thiago Goncalves:** É,

**Daniel Gonçalves:** é

**Eduardo Maçan:** Ah,

**Thiago Goncalves:** é o que do Dragon Ball Z. É o que do Dragon Ball Z. Só para É.

**Manoel Jose De Freitas Neto:** É, é o que do Dragon Ball Z,

**Ana Lucia:** é bem nerd,

**Daniel Gonçalves:** o Dragon Ball Z utilizamento

**Ana Lucia:** né? Tudo. Ainda bem que a coisa é para desenvolvedor,

**Eduardo Maçan:** dude.

**Ana Lucia:** né? É bem nerd isso aí, hein?

**Manoel Jose De Freitas Neto:** mas a gente tá reapelidando de quality e intelligence aí para facilitar a vida.

**Eduardo Maçan:** Ah,

**Thiago Goncalves:** Ah.

**Eduardo Maçan:** tá de retrofit.

**Manoel Jose De Freitas Neto:** É um retrofit.

**Ana Lucia:** É,

**Manoel Jose De Freitas Neto:** M.

**Ana Lucia:** não, porque até assim, será que algum modelo, alguma coisa específica de mercado que a gente tá usando? Eu saí pesquisando, eu não achava o raio do chá.

**Daniel Gonçalves:** inclusive, tipo, o conceito de AI code review, tipo, é de mercado, inclusive é a gente pega uma solução source para nos basearmos ali.

**Manoel Jose De Freitas Neto:** E

**Daniel Gonçalves:** Só que eu concordo que esse nome tá gerando muito ruído internamente aqui.

  
  

### **00:15:30**

  

**Daniel Gonçalves:** Talvez a gente tenha que renomear mesmo, colocar alguma outra coisa, porque sempre quando é mencionado, seja num fórum executivo, seja num fórum técnico ali, tipo, gera bagunça. Aí essa parte não tá legal.

**Thiago Goncalves:** É.

**Manoel Jose De Freitas Neto:** eu acho que até o nome, o nome original dele que era Open Code Review facilit seria melhor do que aqui. Mas daí a gente pode fazer outro retrofito.

**Thiago Goncalves:** Mas aqui pode ser o apelido carinhoso que vocês dão para ele, não tem problema. Eu acho que principalmente para fora, é bom a gente ter um nome mais escritivo do que do que ele faz.

**Daniel Gonçalves:** Sì.

**Thiago Goncalves:** Mas deixa só aproveitar o lance do K aqui que é uma boa, né? Eh, a gente tava conversando, né, essa semana e eu não sei se você já trouxe aqui, mas o além de dar pra gente utilizar ele no processo de code review automático, que é o nosso principal objetivo que a gente quer expandir, né, eh, eu uso, eh, as pessoas também conseguem utilizar ele para simplificar o processo de de revisão de código, parecendo com o Code Rabbit, que a gente testou, mas que a gente entendeu que não faria muito sentido.

  
  

### **00:16:36**

  

**Thiago Goncalves:** Eh, então acho que vale a gente acompanhar também o uso, a adoção do uso do Kino no processo que a gente já viu que tem algumas vantagens, inclusive talvez falar mais com as áreas sobre o uso deles no processo do Review. Eu falo bastante do Harnism, mas eu nunca tinha falado ainda com o time em relação ao uso do do K.

**Daniel Gonçalves:** Boa. Да.

**Ana Lucia:** Ô Ti, até acho que eu mandei pros meninos um um uma matéria da City Show da Totworks falando sobre o apego da galera no code review

**Thiago Goncalves:** Ah.

**Ana Lucia:** e por que a gente precisa se liberar desse apego aí do COVID review, né? a galera fica nessa ilusão de que eles estão realizando. A gente sabe que 95% das vezes a galera só tá aceitando aí tá validando muito mais coisa, né? Mas eu acho que é uma questão cultural que a gente tem que ir trabalhando com os times para ir perdendo mesmo.

**Thiago Goncalves:** Sim.

**Daniel Gonçalves:** em termos uma forma de validar, né, a implementação, mas não precisa ser necessariamente humano, sempre tendo que entrar também eh con

  
  

### **00:17:40**

  

**Eduardo Maçan:** ou pelo menos para 80% do que a gente sobe paraa produção. O que é muito crítico, OK? a gente tem uma mais critério e um e uma certificação ali de um responsável com CPF, mas eu acho que a maioria do nosso trabalho não precisa disso.

**Daniel Gonçalves:** quer comentar.

**Felipe Dias:** Ontem a gente bastante sobre teste eh automatizado ali quando a gente tava falando do Harner junto com a engenharia de dados. Eh, a gente falou que vai começar a aplicar métodos formados para tudo. Mentira, mas para garantir de que as coisas estão funcionando. E o que eu tava discutindo hoje com o Rodrigo é que a gente pode ter a mesma filosofia ali do TDD de forma gêntica também de a gente começar orientado a a teste para conseguir se calar assim porque ele tava falando ali no contexto do agent que eles tentaram paralelizar 300 agentes, mas depois o code review era com eles, né? Então, talvez a gente precise investir um pouco mais em teste agêntico, né, de construir ali os requisitos de funcionamento das aplicações para daí sim a gente tentar começar a tirar ali a revisão humana.

  
  

### **00:19:00**

  

**Felipe Dias:** Yeah.

**Manoel Jose De Freitas Neto:** Pô, sobre isso aí, Fer, a gente tá trabalhando em três frentes. Eh, a gente, eu acabei a frente com um time de foundation ali de observabilidade by design que vai entrar ali no harness. do Harness vai fazer todo, vai, vai codar já pensando em observabilidade. Uma outra frente que eu comecei com time de segurança que é guidelines de segurança, então security by design lá para ele cadar segurança e tal, e uma outra é relacionada à aquelas duas camadas, aquelas camadas de de memória que eu falei, uma memória de repo e uma memória de aprendizado ali de revivo. Então a ideia é que na hora que o Harness for desenvolver alguma coisa, ele vá nessas duas camadas para entender o que é que aconteceu com o repositório e e entender o que é que o já teve de revisões ali para que ele faça um um desenvolvimento mais agêntico nisso daí, certo? Yeah.

  
  

### **00:20:00**

  

**Daniel Gonçalves:** Boa. Beleza. Aí depois a gente pode te incluir também, F, caso queira trocar uma ideia sobre esse tema.

**Eduardo Maçan:** É uma coisa,

**Felipe Dias:** Vamos ver assim. M.

**Thiago Goncalves:** M. M.

**Eduardo Maçan:** aproveitando aqui o a deixa, mas uma coisa que a gente vinha fazendo, começou como um uma prova de conceito interna nossa de engenharia ali com os 1,5 desenvolvedores que a gente tinha lá em Home Fim, a recrita de do das nossas aplicações todas de PHP para Cotlin, né?

**Thiago Goncalves:** M.

**Eduardo Maçan:** E uma das coisas que a gente que ficou óbvia pra gente falando em testes automatizados, teste com agentes, é que assim tudo seria muito mais fácil se a gente tivesse uma cobertura de testes que permitisse a gente confiar mais na tradução feita do software para eh de Laravel para Cotlin Spring que a gente fez, né? O, mas o pessoal fez algumas coisas bem interessantes lá e depois a gente pode até eu, eu queria de repente juntar para trazer os aprendizados ali do que eles fizeram, inclusive usando o nossa base de ADRs como guia, como contexto para reescrita.

  
  

### **00:21:10**

  

**Eduardo Maçan:** a gente tava no eh no processo de subir essas novas versões. Agora teve um evento ali que eu acho que vai acelerar a nossa a nossa subida dessas versões reescritas e depois eu queria estruturar ali também um uma apresentação aqui pro nosso grupo e depois para pra empresa do case que eles estavam criando lá. E agora provavelmente vai ser oficializado pra gente fechar o a essa janela que tá em aberta heditas aqui do Cas.

**Felipe Dias:** Sim, é muito bom. Eh, tem algumas skills que eu tinha colocado ali no hardness para aumentar a cobertura de teste unitário das aplicações já linkando com o backstage, mas tem algumas aplicações aí é mais pra gente discutir depois que a gente vai precisar considerar o fluxo de dados também, não é só a cobertura de teste unitário, dependendo do dado que você coloca ali, você pode capotar a aplicação. Aí entra em discussão outras coisas relacionadas a estratégias de EVALs e de sample de teste também. Yeah.

**Daniel Gonçalves:** Boa. Beleza. Eh, dando continuidade aqui numa visão que eu gostaria de trazer também, eh, se a gente considera, né, aquele fluxo anterior ali, eh, agêntico, eh, essa métrica aqui, né, tipo esse, eh, esse gráfico, né, o fluxo, o funil do fluxo por card, é o quanto de trabalho que a Creditas faz, né, tipo aqui o a unidade de trabalho tá considerando um car de gira, né, tipo uma atividade ali, o quanto dela tá passando pelo fluxo agêntico ali que a a gente tá propondo enquanto factory,

  
  

### **00:22:46**

  

**Daniel Gonçalves:** enquanto companhia. Eh, esse aqui é um histograma semanal e o verde, o verde mais verde creditas, ele é o fluxo completo, né? Tipo, quanto do trabalho ele tá passando todo a gente, que é desde a etapa da criação do card na no formato ali, né, de constit de aceite, cenários ali propostos pela skill que a gente definiu, a implementação com os PRs do Harness e o code review com o SH, né? E aqui também tem um granular do que que é parcial e o que que não tá passando nada. o que não tá passando nada é cerca de 30% do trabalho. Eh, é onde a gente tá focando mais ali em cima da dos embaixadores, dos times ali que estão com baixa lesão, que é onde eu acho que a gente vê pega mais valor ali, né? Mas existe um trabalho também que é até esse ponto que o Ti trouxe ali, tipo, tem gente que conhece o Harness, que é o implementação de código, mas não conhece o chi, eh, ou não sabe como usar, né? Aí existe um trabalho nosso também educativo de divulgação.

  
  

### **00:23:53**

  

**Daniel Gonçalves:** A gente teve o Tech Rends essa semana que a gente falou um pouquinho do Chile também. Eh, a gente tá continuamente falando sobre releases da factory e afins, mas existe um trabalho nosso aqui da factory de o que a gente lança, né, os produtos, as funcionalidades ali que a gente lança desse fluxo agêntico, como que a gente faz para as pessoas aderirem de uma forma simplificada, sem terem que também dar um optin, né? Tipo, às vezes o optin é pro por default, só o optimos específicos, alguma coisa desse tipo, sabe? Eh, uma visibilidade dessa que eu acho que é legal de mostrar, tipo, beleza, dado fluxo agente, quão aderente a gente tá ali olhando para ele todo, né? Eh, existe bastante trabalho aqui, eh, muita muito papel ali de desse parte educacional, mas existe um lado também do da dos times, das tribes ali também, eh, experimentarem as soluções que a gente tem desenvolvido. Eh, se a gente olha também é um um truput de cards, né, que é usando a mesma unidade ali de trabalho, né, com CAD eh por dev, eh, quem tem utilizado o fluxo agêntico, né, o harness, ele tem entregado mais cards por semana.

  
  

### **00:25:14**

  

**Daniel Gonçalves:** E aqui de novo, né, eu gosto sempre de reforçar que não quer dizer que necessariamente mais cards está gerando mais valor, né? Tipo, às vezes a decomposição de atividades, ela é mais granular em um time. Em outros eles trabalham em um card só que entregam eh uma fitra ali por vez. Eh, isso varia muito da configuração de trabalho de cada time, mas historicamente, né, a gente tem visto que os times que têm optado por usar o fluxo agêntico ali tem entregado mais trabalho, né, mais unidades de trabalho ao longo do tempo.

**Ana Lucia:** Quando você fala card, você tá falando card do Gira,

**Daniel Gonçalves:** Sim.

**Ana Lucia:** tá? Eh, esse ponto dos embaixadores, acho que também a gente aqui como liderança tem um todo. Eu aproveitei o último em person na no papel dos embaixadores e no trabalho dessa galera, né? Porque eu acho, eu eu tenho a sensação de que para algumas pessoas é é o famoso, o óbvio, não é? óbvio para todo mundo, sabe? Não, você é o embaixador e etc. Mas eu percebi umas pessoas perdidas sobre, tá bom, sou embaixador, o que que é esperado de mim?

  
  

### **00:26:24**

  

**Ana Lucia:** E aí, tá tá tá tá tá tá tá. Sabe assim? É meio, né, de novo, é meio óbvio quando a gente fala, né, embaixador do tempo, mas às vezes o óbvio precisa ser dito, se a galera não tiver engajada, a gente engajar o time fica muito mais difícil. Ja.

**Daniel Gonçalves:** Boa. É, isso aí é um ponto que a gente tem olhado mais no detalhe também, igual F comentou, né? Ontem a gente teve uma agenda com data que a gente viu que é uma estrutura ali que tem utilizado pouco fluxo e tal e a gente tem do mais local também eh nos times ali.

**Thiago Goncalves:** M.

**Daniel Gonçalves:** Yeah. para entender algumas oportunidades, né? Tipo, o Manu tá muito próximo de Lasa ali também, a gente já viu algumas oportunidades ali, né, com playbook e tal. Eh, e eu acho que é uma meia culpa também que acho que dentro da factory, talvez eu não trouxe a importância pra galera eh dos embaixadores, sabe? trazer um pouco mais de responsabilidade para eles para disseminar de fato a palavra dessa dos trabalhos que a gente tem feito aqui.

  
  

### **00:27:29**

  

**Felipe Dias:** Além de disseminar a palavra, tem a questão de ver se tá funcionando, Solé, né? Então ali na quando a gente tá falando de adoção de Aar no fluxo de desenvolvimento, eh, ali engenharia de dados a adoção tava baixa. Aí eu peguei e fui testar e entendeu por que não tava, por que que tava baixo. É porque a galera tinha feito o setup do frendo, mas não tinha feito as validações de instalação e achava que tava tudo certo, achava, achava que tava usando. E aí agora de novo olhando pro harness, foi o mesmo problema. um monte de gente achando que tava usando, né? Ali tava abrindo PR e tudo mais, mas não tava usando. Tava usando outra forma de abrir PR que não passar pelo harners. Eh, e mesmo eu desenvolvendo localmente e forçando o uso do Harners, às vezes, independendo do contexto, ele não é utilizado também, né? Então, essas coisas que eu tô pegando e tô passando pro time. A gente tá discutindo ali junto com com Dani,

**Manoel Jose De Freitas Neto:** Ah.

  
  

### **00:28:25**

  

**Felipe Dias:** né, sobre esse assunto e tipo como que a gente garante de que a galera use de de fato assim, né? E aí tem até algumas tretas conceituais que eu já tinha passado ali feedback, tipo a galera achando que harness que plugin misturando centas as coisas, sabe? Então, eh, eu preciso dessa desambiguação também. Isso ajuda ali na na adoção, porque às vezes a galera fica com receio de utilizar, tipo, nossa, hardness, não sei o quê, tecnologia alienígena, sabe? E E aí fica com receio de utilizar.

**Daniel Gonçalves:** É, e às vezes ficam até com receio de perguntar também, né? Acho que tem um lado aí que eu acho que às vezes num fórum grande, né, tipo coisa assim, às vezes a pessoa fica com dúv com receio de levantar a mão, perguntar uma coisa e ser aquela coisa de pergunta besta, né? Acho que tem um lado também desses fóruns nossos de engenharia pra gente possibilitar que a pessoa levante a mão e pergunte mesmo também, né? Tipo nos canais também, tal. que eu acho que tem um pouco de receio.

  
  

### **00:29:26**

  

**Felipe Dias:** No.

**Daniel Gonçalves:** A galera tem eh tem um visto que a galera toca um pouco com medo de não saber. Aí isso gera um uma certa eh como é que eu falo ali a palavra aqui? Talvez um uma autossabotagem, alguma coisa desse tipo, sabe?

**Felipe Dias:** E aí o que eu tava falando pra galera, tem aquelas métricas mais gerais que a gente acompanha, eu falei: "Ó, gente, dá para vocês pegarem essa referência aqui, colocar como contexto e calcular a sua métrica para tipo ver como que tá seu uso do Harners, para você ter certeza de que, tipo assim, tá funcionando. Yeah. né? E aí o pessoal falou: "Nossa, é mesmo, dá para fazer, né?" Eu fiz o mesmo do meu que aí eu fui pegando esses erros, tipo, ah, por que que ele tá subindo? Sabe aí? É legal ali naquela visão geral, eh, fica muito magro assim, o pessoal ficar, tá? Mas e eu como é que eu tô? Tipo, eh, não sei. Depois, Dan, se a gente puder disponibilizar isso ali pelo pela própria página, as pessoas não terem que calcular isso ali individualmente.

  
  

### **00:30:24**

  

**Felipe Dias:** Acho que seria interessante também.

**Daniel Gonçalves:** Uhum. Com certeza. Aí essa visão aqui é mais trazendo eh uma visibilidade, né? Tipo, a gente tem alguns times que estão eh bastante aderentes, né? aqui a nível de squad, olhando contracts, programa de risco, communication, observabilidade. Eh, tem algumas uns casos aqui que aí eh acho que vale a gente trabalhar talvez junto com as lideranças. Dentro da mesma tribo tem times que estão muito aderentes e outros times que estão nada aderentes, que no caso aqui de L, por exemplo, programa de risco tá 94%, eh, bem que operação tá em 18, né? Tipo, em foundation, observabilidade tá em 81%. e DBRE tá 4%. Sabe? Acho que talvez dentro da mesma tribe, esses times que estão outliers, né, ão, eh, usando pouquíssimo, talvez pode existir um trabalho, talvez de alguma liderança desses outros times ensinarem ou estarem próximos ali também para o pessoal passar a utilizar, certo?

**Eduardo Maçan:** eh ali eh nesse último car components e contracts e orquestração. Em orquestração, talvez pelo fato deles estarem fazendo uma boa parte do trabalho deles no temporal, né?

  
  

### **00:31:45**

  

**Eduardo Maçan:** Eu não sei se de repente o Harness contemplaria esse tipo de trabalho. É uma coisa que vale olhar. Contracts me surpreendeu um pouquinho. Eh, acho que aí é um um outro um cenário mais que eu acho que vale a pena eu dar uma uma checada. Ah, e o time de orquestração meio que hoje é um time com vários times dentro, né? A gente tem user assets, hoje tá sobre responsabilidade de orquestração. Então ele também não é só tem uma salada mista de coisas ali que acho que vale a pena depois eu dar uma checada. Bom, bom saber. Obrigado pelo pelo ponto aqui.

**Daniel Gonçalves:** Vamos.

**Thiago Goncalves:** Ô, ô, Dani, só uma dúvida aqui no no time de data products, né, que tem baixa adesão e afins, você tá tendo aquela conversa de unificar os herners e afins e adaptar. Você sabe se vai ser possível fazer isso? contabilizar lá também como uso de RS e como que a gente vai ficar.

**Daniel Gonçalves:** É, a gente teve uma agenda ontem que foi um handone ali com todo mundo, não só de data products, eh, num geral.

  
  

### **00:32:56**

  

**Daniel Gonçalves:** Eh, a gente até chegou num consenso de que não é nem questão de unificar, é tipo passar a utilizar o harness nosso aqui e incorporar algumas skills, habilidades que eles criaram separadamente lá na estrutura dentro do eh do

**Thiago Goncalves:** Ah.

**Daniel Gonçalves:** monorp aqui do Harne, sabe? Então, eh tipo existe esse caminho, mas acho que existe um trabalho também, tipo, de priorizar isso do lado de lá. Aí acho que você pode até comentar também.

**Felipe Dias:** Uhum. É isso mesmo. Eh, tem a questão da galera começar a subir as skills ali paraas necessidades específicas, mas assim do Har não tem o que alterar. Eh, eu tinha até mexido ali no, tinha pegado um problema com uma DEG, né, que o pessoal tá falando assim: "Ah, acho que até o Mano comentou: "Ah, mas ali dentro do que a gente já tem desenvolvido meio que ele não sabe o que que é uma DEG e tudo mais. Aí eu peguei um bug e uma deg e utilizando hardness coloquei para resolver." Ele resolveu. A única coisa que eu tive que que fazer foi abrir a interface do Airflow para ele navegar ali e ler os logs e resolver o problema.

  
  

### **00:34:02**

  

**Felipe Dias:** Então, tem a questão muito comportamental também. Assim, por isso que eu tava falando de desembigulação, que é tipo assim, a galera nem bota o problema, nem tenta rodar o nem tento resolver aquele problema utilizando o harder, sabe? Tipo, e aí pressupõe que, tipo assim, ah, não funciona, sabe? Mas não é bem assim. Aí, por isso que o que a gente aliou ontem foi de tipo a galera pegar as skills que já estão fazendo individualmente e sobe lá no repositório de plugins da Acreditas, porque aí de fato você orienta o fluxo do a gênico de uma forma mais adequada, entende? Então, tipo, da mesma forma que eu subir a skill do neuron lá pro hardness, quando eu falo neuron, ele sabe que tem que usar essa skill aqui, sem eu ter que falar isso para ele,

**Thiago Goncalves:** Uhum.

**Felipe Dias:** entende? Então, é, é mais esse estilo.

**Thiago Goncalves:** Ô F, no nossa weekly de segunda-feira, fica você como responsável de apresentar os indicadores de cada time lá e trazer também o que tá ou não? Aí eu vou complementando.

  
  

### **00:35:01**

  

**Thiago Goncalves:** Você tem o dash lá do Dani. É mais a gente discutir em cima do dash pra gente ir cobrando a evolução da galera em uso do do HS.

**Daniel Gonçalves:** Boa. Beleza. Aí trazendo mais uma motivação, que é o case do eh do time de modernização de collections. Eh, se a gente pega um histograma, né, tipo início de setembro ali, né, isso aqui é um histograma semanal, eh no início de setembro tiveram 12 PRs e eh todos eles foram do Harness, né? e a gente começa a ver uma progressão dos P que passam eh dentro do fluxo ali. E ao mesmo tempo que a gente vê a progressão de percentual, né, que são que é via Harness, as métricas de produtividade, né, de entrega de atividades ali de desse time, ele aumenta também. Eh, aí de novo, né? Não dá para dizer que é o fluxo harness que faz o time entregar mais, abrir mais PRs, só que Isso é um caso também que acontece, né? Tipo, às vezes o time ele se estrutura de uma forma, né?

  
  

### **00:36:04**

  

**Daniel Gonçalves:** Tipo, ele trabalhava de um jeito ou passa a trabalhar de uma forma para se adequar ao harness. E as métricas ali de produtividade elas também se aprimoram, né? Se a gente olha o volume de PRS, PS por dev, ele é uma tá acima da média do Acreditas. Isso aqui é dos últimos 30 dias, né? Essa tabela aqui. Eh, o list time mediano do PR. Aí aqui ele tá um pouco maior do que o Acreditas, mas olhando, tipo, eles estão implementando via Harness, mas o Xia penetração muito grande ali para esse time, né? Então acho que tem até oportunidade para esse leite time ele tá mais ágil por conta da do tempo do PR. Se a gente olha outras métricas de qualidade, né, da da pipeline, do código, que o work rate ele tá abaixo da média de acreditas, eh, PR de correção, né, PR do tipo bug, ele tá consideravelmente mais abaixo do que a média do acreditas. Eh, percepal de revert eh se mantém a mesma coisa, né? Tipo a média do credit de collections e o cicle time do card.

  
  

### **00:37:03**

  

**Daniel Gonçalves:** Aí olhando a volumetria, né? Tipo, a unidade de trabalho do Card no Gira mesmo também tá um pouco maior, né? Tipo, em relação à média do Acreditas e o CAD por dev na semana também tá com uma média maior do que a o volume geral do Acredit. Eh, trazendo uma visão aqui de um time que adotou, né, esse fluxo com Harness recentemente e tem tido métricas muito interessantes aí de se a gente olha as métricas de engenharia, né?

**Ana Lucia:** Muito bom. E eles estão precisando mesmo, coitado. Eles têm que entregar o negócio ainda até o final desse ano.

**Thiago Goncalves:** Bom, mas est legal

**Ana Lucia:** Tudo que puder dar velocidade para eles vai ser bom. Yeah.

**Daniel Gonçalves:** Boa. Aí, eh, isso aqui é uma é um ponto, eu acho que a gente vai ficar até com pouco tempo para isso, mas, eh, que aí é uma discussão mais empírica que eu queria trazer, que é do tipo, a gente tem instrumentado ferramentas, né, tipo harness, como plugin ali para implementação de código, tem a o lado do stream n design system, tem o e fins.

  
  

### **00:38:17**

  

**Daniel Gonçalves:** Eh, e eu acho que existe um trabalho que é desse perfil builder do tipo, beleza, a gente tá guiando um caminho de como desenvolver software dentro da Creditas, mas como que a gente permite também que esse perfil builder contribua para evoluir o que eh o que a gente tem feito, né, que é a gente criou recentemente, né, um fluxo de contribuição pro Harness, pro chi para todos esses serviços que a gente tá implementando. a gente tá explorando ele ainda, experimentando. Eh, só que eu acho que existe um trabalho, né? A gente até falou um pouco disso nessa agenda aqui, que é além da pessoa ainda talvez não conhecer como trabalhar com IA, né? Acho que nesse fluxo de desenvolvimento agênico. Eh, mesmo se a pessoa conhecer, como é que a gente passa a avaliar, né, se a pessoa tá eh trabalhando bem, se ela não tá, né, em cima do desenvolvimento a gente, que é do tipo, eh, eu iniciei esse assunto, acho que foi no último inerson, eh, eu chamei a Bia, chamei o o Zanon, Aurélio, tipo preenching como é que a gente poderia avaliar a senioridade de um dev eh, nesse fluxo agêntico, né, se a gente tá tá cada vez criando mais toolings, né, tipo abstraindo complexidades ali pro dev, colocando outras coisas para ele prestar atenção e não necessariamente pro código.

  
  

### **00:39:41**

  

**Daniel Gonçalves:** Eh, como é que a gente poderia eh avaliar essa pessoa eh dentro do fluxo aqui? E a gente tem feito algumas iniciativas aí até com com observabilidade que a gente tá começando a a metrificar os outputs ali do do prompt de para entender o quanto de token que tá gastando, eh, o como é que tá a decomposição das atividades, como que tem ah, sei lá, como que o deve tem trabalhado, né, nesse fluxo agênico, comparado tipo uma pessoa que, sei lá, produz muito. é uma pessoa que não produz o que que tá acontecendo de errado, né? Tipo, o que que pode ser a situação? Eh, aí que eu queria discutir uma proposta, né? Tipo aqui da factory, a gente continuar nesse fluxo, né? Tipo, a gente desenvolvendo aquele fluxo agênico e os toolings, os agentes ali para essas etapas. Eh, mas a gente ter também um grupo de trabalho que aí não é só da factory, eh, talvez a gente ter algumas pessoas pra gente definir uma baseline, né, tipo do que que é desenvolver certo, não certo, mas eh que que é desenvolver eficiente com utilizando agentes ali, utilizando IA, eh, que aí, tipo, acho que a gente pode discutir quem poderiam ser essas pessoas, né?

  
  

### **00:41:01**

  

**Daniel Gonçalves:** Acho que também não é um trabalho tão simples de ser feito. E tem um lado também, né, pra gente permitir como liderança, que o que as pessoas, tipo, utilizem o harness, elas também tenham tempo e até possibilidade de explorar, né, tipo, ah, beleza, o Harness funciona dessa forma, mas eh eu gostaria de experimentar que ele funcionasse de uma forma além do que ele funcionou hoje e propor isso para dentro da do fluxo ali, né? Então, tipo, acho que um papel das lideranças também de proporem, né, tipo, eh, fomentarem essa curiosidade, essa, esse momento de contribuição ali, que eu acho que vai enriquecer muito esse fluxo agente que a factory aqui tá propondo, certo? Então, são três assuntos diferentes que não bem um slide só aqui, né? Mas a a ideia era mais ou menos essa que eu queria trazer.

**Manoel Jose De Freitas Neto:** Eu acho que eu tava, eu conversei bastante sobre isso.

**Thiago Goncalves:** Oh. Ло. Não, não.

**Manoel Jose De Freitas Neto:** Tá bem. É, é que eu tava conversando com Ana Luz sobre isso daí, de como é que a gente podia trazer os meninos aqui.

  
  

### **00:42:08**

  

**Manoel Jose De Freitas Neto:** E uma das coisas que a gente até tocou no assunto com dois impressos atrás, é que a gente tinha falado de fazer alguns cursos, algumas coisas assim para ensinar e mas não tocamos isso paraa frente. E agora eu fico pensando que a gente tem ali a Kon e às vezes seria algo interessante de usar, fazer aquele curso de builders que tem lá.

**Ana Lucia:** E eu acho que a gente como liderança tinha que incentivar a galera a link conteúdos no mapa de desenvolvimento, sabe?

**Daniel Gonçalves:** Mas é o conteúdo que a gente propor ou Вот.

**Ana Lucia:** Não, eu acho que assim, o conteúdo vocês jogam lá e etc. Aí cabe a cada liderança, né, no momento ali que tá trabalhando com o time, entender com a pessoa ali os conteúdos que para aquele profissional e etc. De repente é um gap, alguma coisa ali que a pessoa precisa desenvolver, evoluir e orienta falar. Inclusive a gente já tem, né, aqui dentro, o pessoal fez todo esse trabalho. Óbvio, acho que fica aberto para todo mundo, tá?

  
  

### **00:43:16**

  

**Ana Lucia:** Quem quiser fazer, faz. Mas acho que também tem um trabalho intencional das lideranças irem identificando no mapa de alguns profissionais para ajudar na no desenvolvimento deles.

**Daniel Gonçalves:** Eh, Eu eu acho legal essa linha porque acho que tem um lado que é até tá nesse discurso de builders, né, que é tipo a gente capacita a galera num baseline mínimo ou a gente espera que elas se virem e se capacitem para para essa nova modalidade de trabalho, né? Eu acho que o segundo lado tem um risco que é do tipo as pessoas demorarem muito para se capacitarem. Aí o primeiro lado, né, tipo que é esse do baseline, que aí dá pra gente avaliar o mínimo pelo menos e entender até se a pessoa tá aderente ou não para trabalhar dessa forma com que a gente precisa, sabe? Eh, só que aí eu, tipo, eu não sei se é algo factory a ser fomentado aqui ou tipo, a gente pode startar isso e a gente troca mais ideia em cima desse tema, sabe? É porque isso de fato é um gargalo que eu vejo para esse fluxo a gente funcionar na plenitude que a gente quer, sabe?

  
  

### **00:44:35**

  

**Daniel Gonçalves:** Tipo, a galera de fato conheceu o que que tá aconte

**Ana Lucia:** a galera entender melhor e não só sair executando. Eu acho que tem uma galera que tá adotando, mas que eles estão meio que no automático. Eh, e tudo bem, aí eles estão adotando, mas vai daqui a pouco vai começar a faltar bagagem para essa galera, sabe, para evoluir as coisas.

**Thiago Goncalves:** É, Jo. Acho que são duas coisas aqui para mim que são em paralelo, tá? Uma é qual deveria ser o nosso novo job design, né? Qual é o Quais são as habilidades que são relevantes pro futuro AI, vamos dizer assim? E quais são habilidades inclusive que são inegociáveis? Eh, nesse sentido, eu acho que esse ponto é um ponto bem relevante, é um ponto complexo também, sabe? Porque não necessariamente a gente tem todas as informações, a gente sabe e vai ser um trabalho evolutivo. E eu ia comentar, mas a Lu já falou ali, a Lu também tava fazendo um vero disso e eu tava até junto com ela comentando do trabalho que você fez e da dificuldade que a gente tava ali com o os Então, acho que tem um lado que é a gente tentar entender um pouco melhor quais são essas habilidades.

  
  

### **00:46:00**

  

**Thiago Goncalves:** Quais são as habilidades que não que são meio que negociáveis? No ponto de vista público? As pessoas precisam entender alguns fundamentos que se ela não entender aqueles fundamentos, não adianta ir a gerar código, ela vai ter um grande problema, sabe? Eh, e quais são também as habilidades que vão ajudar a pessoa a utilizar isso cada vez melhor? Eh, então é a parte de letramento com IA igual você tava trazendo IF esse ponto. Então eu acho que a gente teria que rodar um piloto na minha visão, tentar fechar esse ciclo do job design e de como a gente traz isso pro time também com pensar no nos treinamentos projetos que a galera vai colocar isso em prática, sabe? Eh, eu ia até, eu fui levantou a mão, mas eu ia até comentar, eu a gente vem discutindo um pouco sobre isso faz um tempo já, principalmente paraas carreiras mais siors, eh, de job design e tudo mais. Eh, eu acho que ele pode ser uma boa uma boa ponte para ajudar a pensar um pouco nessas habilidades fundamentais que que vão tanto ser base para as pessoas conseguirem desenvolver um bom trabalho com IA, mas as habilidades também de conhecimento mais específicos em engenharia de software tradicional mesmo e dados até que vão ajudar as pessoas a darem saltos maiores de de qualidade da profissão.

  
  

### **00:47:29**

  

**Daniel Gonçalves:** M.

**Felipe Dias:** Só comentar que eu fiz uma análise disso num no contexto da engenharia de de dados ali, específica, que eu compartilhei contigo. Acho que dá para anonimizar e discutir em cima do que tá ali depois. Eh, assim, já considerei ali algumas habilidades, eh, olhando pro manifesto builder também, eh, cruzando com Doramx, com eh comparando C. com indicadores das das factories. Então acho que dá pra gente tentar construir algo mais ou menos nessa linha assim. É, eu sei que, tipo assim, ali tem um perfil que tá muito mais aderente, a IA, que é o de FDE, que a gente tem discutido, que é um perfil novo e que a gente consegue fazer um MET direto com algumas áreas de de dados, mas paraa engenharia de software mesmo, eh, vai acabar sendo um pouco diferente, assim, eu acho que eh tem até uma ideia relacionada a isso que tá orientando, tipo assim, tá, eu vou usar um fluxo agêntico aqui de desenvolvimento de software, mas tipo, em qual linguagem que eu desenvolvo o agente? Ali na ADR tem alguns guidelines, mas assim, a princípio, na linguagem que o time domina, porque o time precisa conseguir ser capaz de jogar o que tá sendo construído ali, né?

  
  

### **00:48:51**

  

**Felipe Dias:** Ou se tiver um apagão geral, tipo, você precisa manter o bagulho de pé, né? Então, eh, ontem a gente tava até falando disso, ti que, tipo assim, a gente tá num ponto de, eh, discutindo a usabilidade do Harners até num nível de que, tipo assim, não me faça pensar que é aquele nível, aquele livro lá de produto que tem, saca?

**Thiago Goncalves:** M.

**Felipe Dias:** Mas a gente tá falando de tirar pessoas desenvolvedoras do fluxo de aprovação, né? Mas isso daí a gente tá comprometendo o raciocínio e as habilidades do nosso próprio time, assim, né? a gente vai deixar o músculo ali fraquinho, entendeu? Então, tipo, eh, a gente vai ter que pensar em como, acho que vale até expir people, assim, como que a gente mantém um fluxo agêntico sem, eh, deixar as pessoas menos capazes de julgar o que tá acontecendo, sabe?

**Thiago Goncalves:** Uhum. Concordo. Concordo. Acho que é um ponto legal. Acho que vale vale envolver um pouquinho no processo aí também para trazer algumas visões. Deixa Daniel. Vou precisar ir lá também, cara.

**Daniel Gonçalves:** Ah, beleza. É,

**Thiago Goncalves:** Mas foi bom.

**Daniel Gonçalves:** já estourando.

**Thiago Goncalves:** Foi bom.

**Felipe Dias:** Valeu. Tchau. นะ

**Daniel Gonçalves:** Valeu, pessoal. Yeah.

  
  

### **A transcrição foi encerrada após 00:50:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr