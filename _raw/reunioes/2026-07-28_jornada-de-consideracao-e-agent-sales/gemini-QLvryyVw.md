# **ð Observações**  

 jul. 28, 2026

## **jornada de consideração e agent sales**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [jornada de consideração e agent sales](https://calendar.google.com/calendar/event?eid=MzJvamM1ZDF2YWZuYjdwN3Z1dm9lcXM2ZDUgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?usp=drive_web&tab=t.jc9kxbby8b4r) 

  
  

### **Resumo**

A reunião debateu a integração de agentes autônomos na jornada de clientes e a infraestrutura de rastreamento.  
  
**Definição de jornadas conversacionais**  
A discussão focou em diferenciar a fase de consideração da originação, buscando flexibilidade para atender usuários indecisos. A arquitetura de consideração deve guiar o cliente sem exigir preenchimento imediato de dados.  
  
**Integração técnica com agentes**  
Ficou decidido focar na criação de um agente genérico de preenchimento para canais externos. A prioridade será o desenvolvimento de uma infraestrutura de rastreamento para identificar acessos de robôs.  
  
**Análise de tráfego agêntico**  
Dados recentes mostraram baixo volume de agentes autônomos em comparação aos acessos humanos. A equipe continuará refinando métodos de detecção comportamental para entender melhor as interações ocultas antes de expandir canais.

  
  

### **Próximas etapas**

  - \[The group\] Definir Escopo Lab: Definir o escopo de atuação do laboratório de agentes focado na integração com modelos de linguagem e estratégias de presença em novos canais.
  - \[The group\] Criar Agente Conversacional: Desenvolver o protótipo de um agente conversacional para a jornada de consideração, testando a experiência dentro dos canais da Creditas ou em ambientes externos.
  - \[The group\] Desenhar Arquitetura Consideração: Investigar e desenhar a arquitetura técnica necessária para suportar a nova jornada de consideração, garantindo flexibilidade na oferta de produtos e taxas.
  - \[Leonardo Cruz\] Apresentar métricas: Apresentar os dados e a dinâmica de funcionamento do lead genérico durante a reunião agendada para o dia 10.
  - \[Leonardo Cruz\] Incluir histórico: Adicionar ao relatório as métricas históricas de 8 anos atrás sobre o desempenho do lead genérico para fins de comparação.
  - \[O grupo\] Revisar Auto Equity: Reavaliar a nova arquitetura de originação para o produto Auto Equity com o objetivo de garantir que ela cubra adequadamente a flexibilidade nos fluxos de atendimento.
  - \[O grupo\] Criar jornada Seguros: Desenvolver uma jornada de consideração para Seguros que seja independente da arquitetura de originação atual.
  - \[O grupo\] Construir agente captura: Criar um agente conversacional voltado para a coleta de leads que possa ser integrado ao site da empresa ou distribuído externamente via canais parceiros.
  - \[O grupo\] Implementar rastreamento: Desenvolver a infraestrutura mínima de monitoramento para mensurar o tráfego proveniente de agentes externos, como GPT e Claude, que acessam o site.
  - \[O grupo\] Definir processo leads: Estabelecer as etapas para o cadastro de interessados captados pelo site ou outros canais de distribuição.
  - \[O grupo\] Monitorar navegação agêntica: Mensurar continuamente o uso de infraestrutura para agentes autônomos conforme os dados evoluem.

  
  

### **Detalhes**

  - **Alinhamento Inicial e Mudança na Dinâmica do Mercado em Madrid**: No início da reunião, Marcos Masuchi, Eduardo Maçan, Carolina Gancev, Leonardo Cruz e Ricardo Forcano Garcia se cumprimentaram, com Eduardo Maçan fazendo um comentário logístico rápido sobre a busca pelos seus óculos. Em seguida, Sergio Furio entrou na chamada e Carolina Gancev questionou Ricardo Forcano Garcia sobre a situação dos incêndios e da fumaça em Madrid, tendo este confirmado que o cenário na cidade está bastante complexo e complicado. Marcos Masuchi constatou que o quórum da reunião estava completo, mencionando que havia convidado Aurélio, mas que este estava em período de férias, dando início formal à pauta técnica ([00:01:34](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.qjy6qzmf8ewd)).
  - **Apresentação da Pauta e Alinhamento Estratégico sobre Leads via Agentes**: Marcos Masuchi solicitou que Leonardo Cruz projetasse o material na tela e ressaltou a importância de passar a enviar os documentos com antecedência como uma prática padrão. Marcos Masuchi explicou que o encontro tinha como objetivo dar continuidade ao debate sobre a captura de leads por meio de agentes autônomos e o escopo de atuação do Agent Lab. Marcos Masuchi relembrou as conversas paralelas ocorridas com Sergio Furio e Ricardo Forcano Garcia a respeito da divisão de escopo entre o time de marketing e o Lab de Agentes, detalhando que a pauta da reunião seria dividida em três blocos principais: o conceito do agente de pré-consideração integrado à jornada de originação; o detalhamento do escopo deste agente externo para o Lab; e a apresentação de métricas sobre buscas da Creditas em formato de links versus interações com agentes autônomos ([00:03:33](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.8bm0kj7oh3ww)). Sergio Furio ponderou, como uma provocação estratégica inicial, que suas opiniões refletem sua visão de negócio, cabendo ao time definir a execução, e ressaltou ter buscado um ponto em comum em conversas anteriores com Ricardo Forcano Garcia ([00:04:35](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.kju4b7igbme)).
  - **Debate Conceitual sobre a Fase de Pré-Consideração e Arquitetura de Solução**: Sergio Furio argumentou que o conceito de pré-consideração é algo novo para o time e que a experiência atual da Creditas na web não atende a essa etapa. Utilizando o mercado de seguros como exemplo, Sergio Furio explicou que o modelo tradicional foca em um comparador de preços para rodar um multicálculo e entregar uma proposta imediata, enquanto o papel de um assessor exige uma dinâmica diferente para entender a real necessidade do cliente. Sergio Furio concluiu que a falha em não atuar na pré-consideração é um problema de arquitetura de solução global da jornada, e não uma questão exclusiva do uso de agentes ([00:05:55](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.6payhjxhsis1)). Ricardo Forcano Garcia concordou e complementou que o time de engenharia, incluindo Aurélio, já vinha desenhando essa jornada prévia de consideração. Ricardo Forcano Garcia detalhou que a jornada de originação atual é linear e focada na coleta de dados para o fechamento, enquanto o objetivo da fase de consideração é gerar engajamento e auxiliar o cliente que "precisa de dinheiro", mas ainda não sabe se a melhor opção é um crédito com garantia de veículo, imóvel ou seguro. O grande desafio técnico apontado por Ricardo Forcano Garcia é a criação de engines e competências (skills) conversacionais para fornecer faixas estimadas de preço (pricing) com base no contexto inicial capturado ([00:07:24](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.m3m1xff39uwm)).
  - **Divergências Semânticas e Definição de Consideração Interna versus Externa**: Sergio Furio questionou se a diferenciação entre pré-consideração e consideração não seria apenas um problema de semântica, reiterando que, mesmo no mercado de seguros, a venda consultiva exige guiar o cliente sem a necessidade imediata de preencher todos os 85 campos cadastrais do formulário tradicional. Ricardo Forcano Garcia esclareceu que o termo "consideração Creditas" refere-se ao que ocorre dentro dos canais próprios da empresa, enquanto "pré-consideração" envolve o cliente pesquisando externamente em marketplaces ou no Chat GPT ([00:09:08](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.np6z83a9fyua)). Marcos Masuchi interveio informando que o time havia discutido naquela manhã a alteração dos termos para "consideração externa" e "consideração interna" para melhor se adequar ao conceito. Marcos Masuchi descreveu o fluxo no qual o agente de consideração externa (ou pré-consideração) atuaria fora dos domínios da Creditas (como WhatsApp, botões em sites parceiros ou plugins no Chat GPT), iniciando uma conversa sem necessariamente expor a marca da Creditas para mapear o problema financeiro do usuário antes de recomendá-lo para os canais internos da companhia ([00:10:15](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.t32wkqfwqlkg)). Ricardo Forcano Garcia reiterou que ambos os fluxos convergem para o mesmo objetivo técnico de consultoria conversacional e estimativas de preço, diferenciando-se majoritariamente pelo uso ou não da marca e pelo canal de distribuição ([00:12:53](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.17yb9w4a1s01)).
  - **Viabilidade Técnica e Desafios de Privacidade em Canais de Terceiros**: Sergio Furio expressou ceticismo quanto à separação drástica das jornadas interna e externa, argumentando que a captura de leads e a educação do cliente ocorrem em plataformas variadas e que casos como o da empresa Quinto Andar no Chat GPT estão intrinsecamente referenciados ao ecossistema deles ([00:14:30](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.7os7oudjfs2t)). Marcos Masuchi explicou que, após estudar o caso do Quinto Andar, identificou que os plugins do Chat GPT permitem acionar ferramentas externas (tools) para rodar simulações completas, mas alertou que existem barreiras técnicas e restrições severas de política de privacidade sobre a coleta de dados sensíveis na plataforma da Open AI ([00:16:04](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.4wth1cj46p31)). Sergio Furio minimizou a relevância de criar jornadas distintas para grandes modelos de linguagem (LLMs), comparando as restrições técnicas às exigências específicas que a Creditas já enfrenta em canais como a Apple Store, a web tradicional ou o marketplace da Serasa ([00:17:04](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.88hx3vp5k3y)). Sergio Furio defendeu que a necessidade de educar e orientar o cliente é universal, independentemente de ele chegar sabendo que precisa de finanças gerais, de um refinanciamento ou especificamente de um crédito com garantia de automóvel (Car Equity). Ricardo Forcano Garcia concordou que os componentes básicos do agente conversacional são os mesmos, mas ponderou que a estratégia de distribuição em canais terceiros impõe restrições regulatórias e contratuais específicas sobre o tratamento de dados pessoais ([00:18:10](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.pgius33fuh51)).
  - **Estratégias de Handover e Segurança de Dados Confidenciais**: Eduardo Maçan sinalizou que o canal escolhido altera diretamente o nível de exposição permitido para as ferramentas internas da Creditas, sugerindo que uma atuação à esquerda da jornada assemelha-se a estratégias de SEO, nas quais não há exposição funcional ([00:19:20](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.iyvuijrold4l)). Sergio Furio discordou em parte dessa abordagem e questionou como seria feito o processo de transição (handover) entre o canal externo (como o Chat GPT) e o interno caso o usuário decida se identificar fornecendo dados como o CPF. Sergio Furio comparou esse cenário à antiga distinção interna da Creditas entre clientes logados e não logados, onde o nível de confiança e a profundidade dos dados aumentam progressivamente ([00:20:46](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.b46o2xsydwx3)). Leonardo Cruz relatou ter analisado múltiplos casos de mercado que enfrentam esse mesmo entrave e sugeriu como caminho promissor uma solução baseada em autenticação prévia: se o cliente já possuir uma conta na Creditas, ele realiza o login e traz todo o seu contexto histórico para dentro do ambiente do Chat GPT, evitando digitar informações confidenciais diretamente no prompt, dado que a Open AI avisa em seus termos de uso que não garante que tais dados deixem de ser utilizados no treinamento dos modelos. Sergio Furio argumentou que a base da Creditas conta com 20 milhões de usuários registrados e que a digitação de informações por parte de um usuário novo deveria disparar automaticamente a criação de uma conta na Creditas no momento do repasse (handover), enxergando o Chat GPT como um novo canal de relacionamento direto, equiparável ao telefone, WhatsApp ou aplicativo próprio ([00:22:17](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.5pumz9ucjiyr)). Em resposta a uma dúvida de Carolina Gancev sobre a possibilidade técnica, Leonardo Cruz confirmou ser viável manter uma experiência integrada (embedada) dentro do Chat GPT, semelhante ao que está sendo estruturado para o PicPay ([00:23:27](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.ybittv97z95z)).
  - **Definição de Escopo e Divisão de Trabalho entre Engenharia e o Agent Lab**: Marcos Masuchi sintetizou a dinâmica propondo que a jornada seja desenhada como um grafo multidimensional que cruza o momento do cliente (horizontal) com os canais de atendimento (vertical) ([00:24:31](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.kf6hz0mwo7gf)). Marcos Masuchi indicou que as equipes já trabalham nos componentes tecnológicos flexíveis para a consideração e que o passo seguinte seria alinhar os esforços do time de engenharia e do Agent Lab, que planejava rodar um MVP focado nessa frente ([00:25:22](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.obwk383ae6m2)). Ricardo Forcano Garcia propôs a fusão das iniciativas, defendendo que o time do Lab não deveria trabalhar isolado, mas sim atuar testando com agilidade o MVP conversacional em diferentes canais, valendo-se dos componentes de precificação flexível em desenvolvimento pela engenharia ([00:26:34](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.78vufjjqzbju)). Sergio Furio solicitou esclarecimentos adicionais, separando dois problemas distintos que demandam atenção: viabilizar a arquitetura da fase de consideração e viabilizar a integração técnica com LLMs. Ricardo Forcano Garcia defendeu que a engenharia cuide da arquitetura de consideração e sugeriu que a integração com LLMs ficasse sob a responsabilidade do time de marketing, argumentando que a equipe de marketing precisa aprender como será o marketing do futuro. Sergio Furio relatou que, em conversa com Ana PZ do marketing, foi informada que o foco da área está restrito a infraestrutura, conteúdo para LLMs e reputação de marca, e que eles não estão desenvolvendo agentes para preenchimento de leads ou plugins para o Chat GPT ([00:28:13](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.k0j9ajkbu5lw)). Diante disso, Marcos Masuchi sugeriu que o Agent Lab assumisse o caso de uso do plugin dentro do Chat GPT para embutir ali a camada de consideração desenvolvida pela engenharia ([00:30:40](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.d0ag77yenibu)).
  - **Diferenciação de Modelos de Negócio e Estratégia de Inventário (Caso Quinto Andar)**: Sergio Furio questionou a lógica de testar uma plataforma e um canal totalmente novos simultaneamente, levantando a dúvida de por que o agente do Lab não deveria apenas focar em coletar um lead tradicional ([00:30:40](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.d0ag77yenibu)). Marcos Masuchi argumentou que o preenchimento simples repetiria o modelo adotado pelo Quinto Andar. Sergio Furio rebateu essa comparação explicando que o Quinto Andar possui um diferencial competitivo claro para o Chat GPT: um estoque público e indexável de 300 mil propriedades que atrai a busca orgânica dos usuários por inventário. Sergio Furio enfatizou que a Creditas não possui esse tipo de inventário de produtos disponíveis, pois detém 25 milhões de usuários cadastrados que representam as garantias dos clientes, e não um catálogo público ([00:31:51](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.c1j9twr00ak7)). Para Sergio Furio, a solução financeira da Creditas é um produto customizado ("de um para um") e não um catálogo de prateleira ("de um para muitos"), inviabilizando o modelo de classificados do Quinto Andar, que migra o cliente para fora do chat apenas no momento de fechar a transação ([00:32:52](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.girhuksi02ww)). Marcos Masuchi sugeriu, alternativamente, uma estratégia de go-to-market focada em um comparador de taxas para atrair tráfego. Sergio Furio refutou a ideia, argumentando que a Creditas não possui reputação ou posicionamento neutro para atuar como comparador de mercado de outros bancos e que esse papel seria naturalmente assumido por marketplaces como a Serasa. Leonardo Cruz interveio trazendo o dado de que a Experian lançou em maio nos Estados Unidos um comparador de seguros e, no final do mês passado, o "Experian Lenders", um comparador de crédito funcional no Chat GPT (acessível no Brasil apenas via VPN), validando a tese de Sergio Furio de que marketplaces dominam esse nicho ([00:34:07](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.cqg5rwslzik6)).
  - **Priorização do MVP Conversacional e Testes nos Canais Proprietários**: Sergio Furio concluiu que a Open AI dificilmente aceitará uma integração direta e verticalizada de forma nativa com a Creditas por falta de inventário público, forçando a empresa a criar e distribuir seu próprio agente de forma independente até gerar tração. Carolina Gancev propôs que, em vez de focar em canais externos de terceiros, o primeiro caso de uso do agente de consideração do Lab substituísse o formulário de captação de leads (leadform) dentro dos canais próprios da Creditas, transformando a experiência de uma parte dos usuários em um chat interativo para mapear seus modelos mentais e amadurecer a jornada ([00:35:11](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.811m2k5p75pu)). Sergio Furio e Carolina Gancev concordaram em isolar os problemas, priorizando o entendimento da consideração antes de avançar na integração com LLMs. Ricardo Forcano Garcia referendou a eliminação do termo "pré-consideração" e determinou que o escopo do Lab deve focar em iniciativas rápidas para garantir presença em LLMs e agentes inteligentes (além do trabalho básico de infraestrutura do marketing), testando como levar a originação e a consideração para parceiros externos ([00:36:24](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.2c92onb92yrq)). Marcos Masuchi propôs criar uma landing page independente, sem a marca da Creditas, impulsionada por marketing digital, para testar a interação do cliente e avaliar o funcionamento técnico do repasse de dados ([00:37:54](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.amoc6nlyuwpw)). Sergio Furio ponderou que a Creditas já possui um volume massivo de testes disponíveis em seus canais (5 milhões de visitas mensais na web, interações no WhatsApp e campanhas de CRM), tornando desnecessária a criação de canais novos do zero. Diante disso, Marcos Masuchi aceitou focar o teste do Lab em um botão no próprio site da Creditas que aciona o agente conversacional integrado a uma estrutura de LLMs, reconhecendo que essa primeira solução não envolverá conexões nativas com plataformas externas de inteligência artificial. Ricardo Forcano Garcia reforçou que o time de engenharia já assumiu que a interface da nova jornada de consideração será focada no modelo conversacional ("conversational first") ([00:38:59](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.b0ps9zhp4qa6)).
  - **Questionamentos sobre Interfaces Conversacionais e o Histórico do Lead Genérico**: Sergio Furio manifestou uma dúvida crítica em relação à premissa de que a consideração deve ser puramente conversacional, ressaltando que 99% dos clientes atuais da Creditas chegam via tráfego tradicional não conversacional (como buscas no Google) e a empresa hoje não sabe identificar o momento exato de cada um ([00:41:19](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.v1p4z3tsuswf)). Sergio Furio alertou para o risco de desenhar uma arquitetura desconectada da realidade operacional atual e defendeu um modelo de design de software similar a APIs (como os componentes do MCP), permitindo que o mesmo agente seja implantado tanto na interface web da Creditas quanto em plugins ou em marketplaces parceiros. Sergio Furio sugeriu realizar um mapeamento ("banco") com parceiros comerciais atuais para integrar os serviços da Creditas diretamente nos agentes que eles já estão construindo, evitando que o parceiro tenha de instalar robôs redundantes de múltiplos bancos ([00:43:02](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.b2n347hsdjv6)). Ricardo Forcano Garcia argumentou que a escolha pela interface conversacional visa justamente dar a flexibilidade que o funil estático atual de telas não possui para guiar o cliente indeciso. Sergio Furio contrapôs afirmando que a mudança do funil para se adaptar ao momento do cliente deve ocorrer também no modelo visual de telas, evitando criar uma jornada conversacional perfeita para um público inexistente, enquanto os canais atuais perdem eficiência ([00:44:49](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.bmn818h08pdv)). Marcos Masuchi e Sergio Furio concordaram que a solução ideal reside em estratégias de experiência híbrida, combinando elementos conversacionais e telas gráficas ([00:46:13](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.fyib43gdoe78)).
  - **Histórico Operacional do Lead Form Genérico e Próximos Passos**: Marcos Masuchi realizou uma checagem de tempo ("time check") indicando que o prazo original era 11:50, e Ricardo Forcano Garcia confirmou a disponibilidade de mais 5 a 10 minutos para encerrar a discussão ([00:46:13](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.fyib43gdoe78)). Marcos Masuchi sumariou que o Maçan e o Aurélio lideram o desenho organizacional da nova arquitetura de consideração (híbrida ou em tela) e que o foco tático de curto prazo será testar o botão no site principal e preparar a infraestrutura para consumo via MCP/API por parceiros externos ([00:47:12](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.wk6qcuy7n8o1)). Sergio Furio contextualizou que, nos produtos de Auto Equity e Seguros, a perda de eficiência ocorre no final do funil, onde o sistema estático exibe uma única oferta inflexível ("pega ou larga") atada à arquitetura de originação antiga, exigindo flexibilidade simulatória imediata no motor de precificação e decisão ([00:48:04](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.lm2kidc99n05)). Sergio Furio levantou a dúvida se não seria mais prudente implantar a nova arquitetura de originação integralmente, mensurar seus resultados reais de conversão e apenas depois investir no desenho da fase de consideração prévia ([00:49:28](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.kf9m4oj3fsjc)). Marcos Masuchi e Ricardo Forcano Garcia esclareceram que a arquitetura de originação, mesmo a nova, exige a identificação prévia do usuário e a escolha de um produto específico na largada, impedindo o acolhimento do cliente anônimo que está em fase de descoberta, justificando o avanço paralelo das duas frentes ([00:52:07](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.kgi0y5sxefuc)). Sergio Furio solicitou informações sobre o histórico do "lead genérico" na Creditas, relembrando que a iniciativa começou há 8 anos e foi revisada há 6 meses ([00:53:26](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.u38qtzvmhtk9)). Sergio Furio recordou que os testes anteriores de marketing apontaram uma queda matemática na performance das campanhas quando direcionadas para o formulário genérico em comparação com o formulário direto de Auto Equity, o que gerou ceticismo na organização. Leonardo Cruz esclareceu que a nova abordagem é um processo automatizado: o formulário captura dados básicos (como a existência de veículo ou vínculo CLT), prioriza o direcionamento para Auto Equity e, em caso de reprovação nas perguntas de qualificação (PQ), redireciona o cliente de forma invisível para o produto de Consignado ([00:54:20](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.2tr5h69uyufh)). Sergio Furio solicitou que Leonardo Cruz resgatasse os dados analíticos históricos e as métricas completas dos testes de 8 anos atrás para subsidiar a reunião agendada para o dia 10 ([00:55:20](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.li3yupth6snb)). Ricardo Forcano Garcia apontou que a estratégia descrita por Leonardo Cruz é um fluxo de transição entre produtos específicos (cross-product) e não o conceito puro de jornada genérica. Por fim, Sergio Furio e Ricardo Forcano Garcia debateram se os refluxos e a flexibilidade da nova arquitetura reduziriam o volume de clientes que necessitariam de uma fase de consideração prévia ([00:56:21](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.gxunlfygiu8j)). Marcos Masuchi encerrou a reunião consolidando os dois caminhos estratégicos a serem avaliados: foco exclusivo na nova arquitetura de originação ou manutenção do desenvolvimento paralelo com a jornada de consideração corporativa e a implantação do agente de diálogo inicial ([00:58:40](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.deflc9smdlac)).
  - **Arquitetura de Jornadas em Seguros e Auto Equity**: Sergio Furio explicou que, no caso de seguros, a empresa optou por separar a jornada de consideração da jornada de originação. Ele justificou que a arquitetura original de seguros foi desenhada especificamente como um motor multicálculo, o que não comportava o modelo desejado para a fase de consideração, onde o foco inicial não é o multicálculo em si ([01:00:04](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.3xlv8l1prlr7)). Portanto, ficou decidido que seguros terá uma etapa de consideração prévia e separada da originação. Em contrapartida, para o produto de Auto Equity, Sergio Furio e Marcos Masuchi concordaram que essa separação não é necessária, pois a nova arquitetura já suporta um modelo flexível que resolve os problemas existentes, permitindo adaptações como o uso de faixas de preços em vez de exigir um preço totalmente assertivo de imediato ([01:01:09](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.wtoahfovf894)).
  - **Estratégia de Desenvolvimento de Agentes Conversacionais (O LAB)**: Marcos Masuchi propôs um cenário hipotético em que o LAB poderia construir um agente ou protocolo \*agent-to-agent\* conectado a LLMs (como GPT ou Serasa), que poderia residir no site da Creditas ou em aplicativos comparadores de terceiros ([01:01:09](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.wtoahfovf894)). Ricardo Forcano Garcia questionou qual seria a diferenciação desse novo agente em relação ao agente de vendas que já está sendo desenvolvido por Decker. Marcos Masuchi sugeriu que o agente do Decker atua em uma etapa mais avançada do funil (do convencimento ao fechamento), mas que poderia ser estendido para a consideração. Sergio Furio ponderou que o agente do Decker é interno e não pode ser entregue a terceiros no momento ([01:02:37](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.ko0q9naspllg)). Sergio Furio propôs, então, a criação de um agente mais genérico e simplificado, focado em coletar dados e preencher \*leads\* (seja para Auto, Home ou Consignado), que faria um \*handover\* para o agente de vendas do Decker ([01:04:35](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.smvm5usgb3g4)). Ao final, Ricardo Forcano Garcia sumarizou o consenso de que o LAB focará na criação deste agente de preenchimento de \*leads\* para funcionar como jornada conversacional no site ou para distribuição em outros canais ([01:05:29](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.74vgdtv5cutc)).
  - **Infraestrutura de Tracking de Acessos Agênticos**: Ricardo Forcano Garcia e Marcos Masuchi definiram que um dos focos de trabalho será a criação de uma infraestrutura mínima de rastreamento para medir o fluxo que chega ao site vindo de LLMs e GPT, dado que a empresa atualmente carece de dados precisos sobre isso ([01:05:29](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.74vgdtv5cutc)). Sergio Furio mencionou que Ana P. está preparando um material sobre o tema, apontando a falta de constância nas informações de interações de agentes ([01:07:09](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.3pdw2kdhdejg)). O objetivo validado por Ricardo Forcano Garcia é dedicar um tempo para quantificar os acessos agênticos via navegadores (como Chrome e ChatGPT) para que a empresa tenha embasamento estatístico antes de tomar decisões estratégicas de otimização de interface ([01:15:14](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.6e8vpnlsxiup)).
  - **Análise de Tráfego de Bots e Agentes Autônomos**: Leonardo Cruz apresentou dados coletados junto ao time de Foundation abrangendo um período de 30 dias. No total, foram registrados 13 milhões de acessos de robôs e 3,1 milhões de acessos de humanos ao site da Creditas ([01:07:09](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.3pdw2kdhdejg)). Desse volume, os agentes autônomos (que operam em nome do cliente) representaram apenas 2.436 acessos, equivalendo a 0,01% do total. O restante do tráfego foi dividido em: crawlers de treinamento de IA (maior parte), acessos humanos (19%), robôs de busca tradicional como Google e Bing (15%) e requisições feitas por IAs a pedido direto de humanos (3%). Leonardo Cruz também citou dados do relatório de 2025 da \*Human Security\*, apontando que o tráfego global de botes de IA na internet possui apenas 0,6% de agentes autônomos ([01:08:20](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.4z93d4mlobd6)).
  - **Desafios na Detecção de Agentes Ocultos e Próximos Passos**: Marcos Masuchi e Leonardo Cruz destacaram que a volumetria apresentada ainda não inclui agentes que se conectam via extensões do Chrome (como Claude e Comet), pois estes mascaram seu \*user agent\* e operam simulando um navegador tradicional. Para solucionar essa lacuna, Leonardo Cruz informou que a Creditas está adotando duas abordagens: uma análise comportamental em parceria com a agência DP6 (responsável por Martec no time de Growth), mapeando ações como mudança de página sem clique e rolagem de tela; e o uso de novas ferramentas do Cloud Flare lançadas no final do mês passado junto ao time de Foundation ([01:09:37](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.j1rvicm82d7)). Leonardo Cruz explicou que os 2.436 acessos identificados anteriormente eram do agente \*Manus\*, que é facilmente rastreável por declarar sua identidade no cabeçalho da requisição, diferentemente do \*Comet\*, que representa 47% do uso de infraestrutura agêntica de navegadores no mercado, seguido pelo \*Cloud no Chrome\* ([01:10:52](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.mrtkbk90a3ad)) ([01:14:08](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.h3imcsgulczi)). Ficou decidido que o time continuará o trabalho de tracking para mensurar esses acessos ocultos antes de definir novas ações regulatórias ou de produto ([01:15:14](https://docs.google.com/document/d/130sWQ6wYTW210M1frQK1XT8id2XubMlAUFUQLvryyVw/edit?ouid=108913238464406425154#heading=h.6e8vpnlsxiup)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=v9Q1uldl80i7d3BPzTZCDxIXOAIIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 28, 2026

## **jornada de consideração e agent sales - Transcrição**

### **00:01:34**

  

**Marcos Masuchi:** E aí, Marcel?

**Eduardo Maçan:** E, tudo bem?

**Marcos Masuchi:** Beleza? E você?

**Eduardo Maçan:** Já só percebi que eu esqueci meus óculos em algum lugar, eu vou buscá-los. M.

**Marcos Masuchi:** Vá lá.

**Eduardo Maçan:** Back.

**Carolina Gancev:** Bom dia, Ja.

**Eduardo Maçan:** О.

**Marcos Masuchi:** Bom

**Leonardo Cruz:** Bom dia, gente.

**Marcos Masuchi:** dia.

**Ricardo Forcano Garcia:** Bom dia,

**Marcos Masuchi:** B dia,

**Ricardo Forcano Garcia:** Está tudo bem?

**Carolina Gancev:** Tudo bem você?

**Ricardo Forcano Garcia:** Tudo bem?

**Marcos Masuchi:** Certo.

**Ricardo Forcano Garcia:** Tudo bem também?

**Carolina Gancev:** E os fogos, os fogareiros aí em Madrid, como que tá?

**Ricardo Forcano Garcia:** Está complicado. Está está bastante complicada a coisa.

**Carolina Gancev:** Muita fumaça, né?

**Ricardo Forcano Garcia:** Sì.

**Carolina Gancev:** É.

**Ricardo Forcano Garcia:** Vamos ver. Serio

**Sergio Furio:** Bom dia.

**Ricardo Forcano Garcia:** Não.

**Sergio Furio:** Bom dia,

**Carolina Gancev:** Bom dia,

**Marcos Masuchi:** Bom dia.

**Leonardo Cruz:** Bom

**Sergio Furio:** pessoal.

**Marcos Masuchi:** Eu acho que podemos começar que somos somos só nós aqui.

**Carolina Gancev:** Ja.

**Leonardo Cruz:** dia.

**Marcos Masuchi:** Eu tinha colocado o Aurélio também nessa nessa agenda, mas ele tá de férias.

  
  

### **00:03:33**

  

**Marcos Masuchi:** Coloca na projeta o material aí, por favor. Não,

**Leonardo Cruz:** vai

**Marcos Masuchi:** começando. Bom, a gente puxou essa essa discussão eh para continuar o eu acho que

**Leonardo Cruz:** deixar

**Marcos Masuchi:** tem tem duas dois debates aqui principais, né? Um deles é na verdade um debate a gente tem fala isso

**Sergio Furio:** enviar enviar o

**Marcos Masuchi:** aí.

**Sergio Furio:** documental consegue mandar,

**Marcos Masuchi:** A gente não enviou um documento.

**Sergio Furio:** please. Yeah.

**Marcos Masuchi:** Manda aí lá, por favor. Eh, boa. E a gente queria como prática para sempre mandar com com antecedência ao material. Eh, é a continuidade daquela discussão que a gente tava tendo sobre sobre eh captura de de leads via agentes, né? E aquela discussão que a gente teve do LAB de agentes, eh, sobre qual seria o o escopo aqui do do Lab. Aí, nesse interiming a gente teve algumas discussões em paralelo, né, Sérgio? você mandou pra gente aquela trad daquela discussão que você teve junto com o Ricardo também sobre eh o que seria escopo de marketing versus o que seria escopo aqui do LB sobre a criação do, por exemplo, do agente de pré-consideração. E aí a gente trouxe aqui três temas eh principais,

  
  

### **00:04:35**

  

**Leonardo Cruz:** Что?

**Marcos Masuchi:** tá? o primeiro bloco, mostrar essa esse conceito do agente de pré-consideração, como se conecta na jornada de consideração e no que a gente tem eh discutido também de esteira de originação. Então, só para trazer essa essa essa sistemática macro, que é o ponto um. Aí, o ponto dois, a gente tá aprofundando com com mais detalhe aqui sobre o que seria esse agente externo de pré-consideração para para delimitar bem o escopo aqui que seria do web. E o terceiro ponto, a gente trouxe uma continuidade da discussão anterior relativa a a gente trouxe as métricas aqui, o que a gente conseguiu levantar sobre quantos, qual a busca da acreditas que vem via eh agente no formato de link, o que vem no formato de agentes autônomos. Então, a gente trouxe um pouco dessa discussão aqui no final também, tá? Então, tem esses esses três blocos aqui. Eh,

**Leonardo Cruz:** F.

**Marcos Masuchi:** se ninguém quiser fazer nenhum, fala aí, certo?

**Sergio Furio:** e estou de repente o comentario, tá? O o primeiro e eu eu não estou en posición da verdade, tá? Eu paso provocações en função do que eu entendo, de visión estratégica e t ta. Final vocês ten que facer o que você t que facer, tá?

  
  

### **00:05:55**

  

**Sergio Furio:** Só para aí meo que garantir que que tal tí depois conver conversa com o Ricardo, passei aí un pouco aí o o que eu acho que onde encontramos é um ponto em común, mas só ten isso sempre em consideração, tá? E a o o ponto que ia falar aqui sobre a o agente de preconideração, o que eu estou aprendendo eh inclusive de vocês e vocês em geral como time não é que preconideração é algo que a gente não estava tendo em consideração. Eh, é algo que a gente não estava considerando eh independentemente se estamos falando de agentes ou não de agentes, tá? A experiência na tela que a gente tem hoje na web não é uma experiência de preconsideração. E as implicações que isso traz desde ponto de vista arquitetura e da solução às vezes pode ser que estejan erradas simplesmente e o exemp meu exemplo é seguros porque e seguros todo se faz

**Marcos Masuchi:** Sì.

**Sergio Furio:** para bater o multicálculo e entregar a solução. E na verdade que isso é algo que vem do passado de de de minutos ser um comparador de preços de seguros. Se a gente está migrando para ser um eh um um assessor do cliente de qual é a maior segur para ele, a dinâmica é diferente e demais, não? tal não não acho que seja este um problema única e exclusivamente de dos agentes e si que é um problema de arquitetura de solução de da fase de preconfideração ou consideração Yeah.

  
  

### **00:07:24**

  

**Marcos Masuchi:** A gente tá

**Ricardo Forcano Garcia:** Sì, depoant o que o que estás comentando serio o que llamamos

**Marcos Masuchi:** Так.

**Ricardo Forcano Garcia:** consideração, non? Porque varias conversas con incluído o time de engenería, con Aurélio, etcétera, para começar a desenhar o que seria essa jornada de consideração prévia a todo o processo de orientação. O que hoje temos bem desenhado, implementado con arquitetura no etc. Basicamente aornada de originas que aunque atende aunque é certoora é certo atende os refluxos etcera aínda eh lineal con una estrutura de orinas a certa etcétera. E o que estamos agora traballando na fase previa, a que chamamos consideração que aínda acontece nos canais de acréditas e parte do ecosistema de créditas precisamente queremos facer o que v comentou, não? E cliente que pode começar a conversa con preciso dinheiro e non teño ni idea de nada, non? De repente vemos que un carro logo muda un imóvel e luego de repente acaba contratando un segendo intero estamos avanzando en paralelo con varias reuniones para podemos aterrizar eso en unente conversacional porque a ide natural va a ser conversacional para parte de considera conectado con unos skills e con unos engines e o desafío maior vai ser esses para poder dar bandas de pricing, dependendo do contexto que Hemos capturado o cliente porque o processo a principal diferencia con originação objetivo originação é colecta de dados do cliente para poder avanar.

  
  

### **00:09:08**

  

**Ricardo Forcano Garcia:** Aquí no aquí objetivo no es colecta de dados de cliente. objetivo ese engallamento do cliente, non? una conversa para acompañar o cliente proceso de veces o mesmo cliente descubrir o que está buscando porque aa no clareza sobre iso e ao longo do proceso tambén tambén colectamos

**Sergio Furio:** Mas é o mesmo, não? Mas mas é o mesmo, não? Não sei se não sei se estamos meio que vendo as cousas deun for diferente ou se é simplemente o tema de semántica. No negócio do seguro o que a gente está falando é que non se ten que pedir as 85 campos do e a do seguro para eh para poder ter aí uma indicación de para onde a

**Marcos Masuchi:** Sim.

**Sergio Furio:** gente vai.

**Ricardo Forcano Garcia:** Ja.

**Sergio Furio:** Ao que iso é um un primer ponto, non? Um segundo ponto, inclusive, inclusive se você tivesse os 85 campos do seguro, o jeito de fazer o proceso de venda non é tampouco mostrar eh 43 ofertas, senón ten aí un tema de entender o que o cliente está querendo e garantir que ele entende como funciona aí ese proceso de contratação,

**Ricardo Forcano Garcia:** Si,

**Sergio Furio:** non? Yeah.

**Ricardo Forcano Garcia:** si é o mesmo. No, o punto é que a iso estamos chamando consideração ou ou consideração critas porque acontece nos canais de crditas, não?

  
  

### **00:10:15**

  

**Ricardo Forcano Garcia:** Agora estamos analizando este conceito de preconsideração ou consideração que acontece fora de acreditas, não? que pode ser eh en charpt en un marketplace o ser en una idea de que a gente crebu a través de diferentes canais etc o

**Leonardo Cruz:** У

**Ricardo Forcano Garcia:** cliente está pesquisando no direcionado aa para un site de créditas un canal de créditas eh un ativo de créditas no es un o conceito de consideração, mas talvez podemos a seguente slide para tratar a ver

**Marcos Masuchi:** É, podemos e até o a gente tava discutindo hoje de manhã, né, de não chamar de pré-consideração, mas sim de consideração externa e consideração interna. Então, tem ainda um pouco da nossa reflexão aqui sobre qual seria o nome que melhor encaixa no conceito, mas basicamente a gente a gente antecipou parte da discussão aqui desse slide que é justamente para mostrar esses três momentos aqui. Então, o primeiro momento é o que a gente tá chamando de consideração fora dos canais creditas ou que a gente chamou aqui no slide anterior de pré-consideração. Então, basicamente é criar essa interação do cliente,

**Ricardo Forcano Garcia:** M.

**Marcos Masuchi:** né, que pode vir um agente de de consideração. E esse agente, ele pode morar num marketplace, ele pode morar dentro de um WhatsApp, ele pode ser um botão em um site, ele pode morar dentro do aplicativo do GPT, enfim, aqui é aqui é a a discutir aonde ele mora.

  
  

### **00:11:46**

  

**Marcos Masuchi:** Eh, e aí esse a gente constrói esse esse agente e que que no fundo é é a construção do lado do cliente e a gente Pode

**Sergio Furio:** mas que tem um problema conceitual que não estou entendendo onde está a separação.

**Marcos Masuchi:** tipo,

**Sergio Furio:** Yeah. Porque se eu estou eh criando aí un bicho que o bicho que está facendo é o mesmo que o cliente estaría facendo dentro do

**Marcos Masuchi:** perfeito.

**Sergio Furio:** h de créditas

**Marcos Masuchi:** Passa, ô, Léo, vai no seu do dos do timelinezinho que eu acho que vai ficar mais fácil de explicar. É isso aqui. Então, basicamente, só por por um segundo, eh, não se apegue às palavras que estão aqui, porque eu vou chegar nesse ponto que você colocou. Vamos chamar de pré-consideração e se consideração externa. Esse esse agente, vamos materializar como um prompt que tá numa landing page. A gente inclusive trouxe um protótipo aqui navegável para dar uma olhada. O cliente entra e ele começa a interagir com a gente. E como o Ricardo comentou, ele simplesmente fala: "Cara, eu tô com problema financeiro". Aí a esse esse esse agente que nem precisa ter a marca Acreditas, ele vai entender o cliente e aí no final ele começa a a capturar qual é o contexto que o cliente tá, qual o tipo de problema que ele tem.

  
  

### **00:12:53**

  

**Marcos Masuchi:** E aí a partir dali ele pode recomendar um produto e vamos imaginar que seja um produto da Creditas, que é o item três ali. Aí a partir dali imagina que ele está num canal fora da Creditas. A partir dali, ele está passando para um para uma etapa quatro. E essa etapa, nesse desenho aqui, está dentro dos canais Creditas. Mas pegando um pouco da discussão que a gente teve ali sobre o chat GPT, existem já algumas empresas que estão dentro do chat GPT avançando nesse timeline. Então, mesmo num canal fora da da empresa ou fora da Creditas, você já poderia capturar algumas informações mais sensíveis e qualificar melhor o lead. Então, na prática ainda, essa parte que tá escrito pré-consideração e essa parte que tá escrito consideração é a definir e a discutir o que a gente quer, o que a gente quer construir. Mas paraa simplificação, a gente tá considerando essa parte de pré-consideração fora da Creditas e a consideração dentro da

**Ricardo Forcano Garcia:** Má,

**Marcos Masuchi:** Creditas.

**Ricardo Forcano Garcia:** Marcos, eh, na verdade eu teño a mesma dúbida que o Sergio e falamos en algún momento que final do día é o mesmo. Estamos convergendo,

**Marcos Masuchi:** Угуm.

**Ricardo Forcano Garcia:** dos conversas diferentes convergen no mesmo sitio, não tiñamos desde fas varias semanas a conversa sobre arquitectura, arquitectura de consideração no que descobrem que vamos descobrimos comentamos que a arquitectura de originas no arquitectura tecnológica para dar soporte a esa fase de considera aberta de discover cliente et estamos traballando avisado deente conversa con skills para consideração previa a originação é una

  
  

### **00:14:30**

  

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** conversa temos ra conversa que era como vamos a ir evoluindo para o mundo e a necesidade de conectar con mps

**Marcos Masuchi:** Perfecto.

**Ricardo Forcano Garcia:** de créditas etc. É o punto do serio de vamos a criar também oente do cliente, non só os MSPs, os conectores, sino vamos a criar eh para provocar esa demanda, non? Mas na verdade esse aente do cliente final do día é o mesmo de

**Eduardo Maçan:** M.

**Ricardo Forcano Garcia:** consideração e o único que pode mudar é se a gente ou não tem marca crédita, se a gente está no nosso site ou está enro recomendador de servos financieros externo, mas o traballo do aente que acompañar ao cliente en ese proceso de descuberta de qual é o produto que o cliente pode eh precisar ese momento e avanzar una estimativa de de pricing de prazo, etc. para eventualmente eh mudar a a jornada de orinação. É o mesmo é o mesmo ambos caixos. A única diferencia se marca o não.

**Sergio Furio:** é w é é wful thinking is sa final para mim é é é é um processo e dentro da jornada de de aquisição e às vezes está fora às vezes está dentro do mesmo jeito em que a captura do leit antes estava em alguns momentos fora em alguns momentos está dentro e sabe o quinto andar a história que faz no chat GPT está fora ou está

  
  

### **00:16:04**

  

**Marcos Masuchi:** Ele tá, ele tá fora porque ele

**Sergio Furio:** Entendi.

**Marcos Masuchi:** é,

**Sergio Furio:** Mas todo o que eles faz estáse referenciando ao ecosistema quinto andar. Ten lógica sem quinto andar.

**Marcos Masuchi:** mas eu mas aí,

**Sergio Furio:** Se quinto andar cai o negócio

**Marcos Masuchi:** Sérgio,

**Sergio Furio:** cai.

**Marcos Masuchi:** para para mim tá para mim tá essa essa é uma discussão boa. E aí, pegando o seu ponto, Ricardo, eu acho que, como a gente comentou aquele dia no ano ano, eu acho que a natureza da conversa é exatamente a mesma. É que podem existir aqui barreiras técnicas que que façam com que a gente tenha que ter mundos separados. Então, vou dar vou dar um exemplo. Esse ponto aí que a gente tava discutindo do quinto andar, eu dei uma estudada no tema mais específico ali. E basicamente o aplicativo que o o aplicativo barraplugin que hoje é construído dentro do GPT, ele tem a possibilidade técnica de chamar o tool que você quiser. Então, na prática, como o Ricardo comentou, sim, pode ser que a gente construa um agente de pré-consideração dentro do chat GPT, que no fundo ele vai rodar a jornada de consideração usando todos os componentes da Creditas e já dando simulação pro cliente.

  
  

### **00:17:04**

  

**Marcos Masuchi:** Só que ex

**Sergio Furio:** Mas olha só, nem desculpa só,

**Marcos Masuchi:** lá originação.

**Sergio Furio:** mas nem só a jornada de preconideração, jornada pronsidor de consideração de geração do Lig,

**Marcos Masuchi:** Originação, pode ir até o final.

**Sergio Furio:** de origção completa.

**Marcos Masuchi:** Perfeito. É que na prática,

**Sergio Furio:** Tá entend?

**Marcos Masuchi:** e aí esse é outro ponto que eu tava estudando também, existem questões de política de coleta de dado sensível. Isso é um ponto técnico, mas que no no final do dia vai esbarrar na solução que a gente vai poder desenhar, que nós estamos estudando ainda para ver o quão flexível é, que pode ser que crie uma barreira ali aonde a gente

**Sergio Furio:** Mas mas é o mesmo,

**Marcos Masuchi:** não Perfeito.

**Sergio Furio:** mas é o é o mesmo é é uma plataforma diferente que a gente coloca acreditas.

**Ricardo Forcano Garcia:** Mas

**Sergio Furio:** você ten o aplicativo de celular de de Creditas no Apple Store que tem as

**Marcos Masuchi:** Co?

**Sergio Furio:** suas pras eh requerimentos, a web que tem os seus propios requerimentos e o o o posicionamento de você no Serasa no Mark Serasa tem os seus propios requerimentos. cada un con diferentes tecnologías é o seu propio requerimento. Mas isto não não acho que merece a pena falar de uma jornada de preconideração para os LLMs diferente ao que seria o tratamento que a gente tem no marketplace de um terceiro.

  
  

### **00:18:10**

  

**Sergio Furio:** Eu tenho um terceiro e então eu me estou plugando lá dentro do terceiro. E e o o ponto que estão tentando meio que trazer é que educar, entender, recomendar é válido tanto para o Ll quanto para um marketplace terceiro,

**Marcos Masuchi:** Certo.

**Sergio Furio:** um PFM,

**Marcos Masuchi:** Да.

**Sergio Furio:** o Google ou a própria gente, nós mesmos.

**Eduardo Maçan:** Hå

**Sergio Furio:** O cliente chega de diferentes formas, por diferentes campañas de marketing. Tem clientes que chegan, não sabendo como melhorar as minhas finanças,

**Ricardo Forcano Garcia:** Sì.

**Sergio Furio:** por tanto educar e orientar. Tem clientes que e a eles já sabem que o que precisar é um refinançamento, passo dois, tem clientes que eles já sabem que querem um car equity, passo três. Então cada um chega de um jeito diferente, senão acho que desde o ponto de vista conceitual que separar fases diferentes para atacar este tipo de problema, não?

**Ricardo Forcano Garcia:** Si,

**Eduardo Maçan:** Ho.

**Ricardo Forcano Garcia:** eu acho que que de facto temos temos do jornadas que hemos diferenciado e que consideração e orientação originao porque ya é una jornada lineal estruturada para tratar de fesar e a contratas produtos, certo? consideração esta jornada previa. O tema é que o Inas sempre acontece eh até agora eh nos propios canais de créditas, não?

  
  

### **00:19:20**

  

**Ricardo Forcano Garcia:** Eh, então não temos eh muita dúvida agora mesmo. Consideras o que estamos falando que pode acontecer em diferentes em diferentes sitios e mas iso é a estrategia de distribução, não? como ese agente de consideração que temos que criar que o agente con skills o esos componentes que dan soporte etcera pode estar en un canal propio de acreditas ou pode estar num canal de terceiro no estrategia de distribução e quando está canal de terceiro pode ter implicações de dados persoais, de de condiões, de restrições que o terceiro está tendo con com conente para poder ter ese canal, não son as capacidades básicas do agente de a conversa con cliente, de acompañar na descubo certo, de começar a dar una banda de prico, parcela, ir acotando, ir encontrando produto, etcétera, antes de mudar ya para contratação no originação. É o mesmo, não é? O mesmo o que pode mudar é o canal de distribução e a estrategia de distribución

**Eduardo Maçan:** É, acho que assim muda o quanto a gente pode expor.

**Ricardo Forcano Garcia:** Ja.

**Eduardo Maçan:** das nossas ferramentas internas em cada um desses canais, né? No extremo do lado esquerdo aqui a gente estaria no numa estratégia de eh de e SEO, né, de de posicionamento nesses agentes, onde a gente não expõe, né, uma funcionalidade nossa, mas a gente expõe, é um trabalho, acho que o pessoal de marketing tá fazendo ali para acreditar presente as

  
  

### **00:20:46**

  

**Sergio Furio:** Não, mas mais mas eu é eu meio que discordo,

**Eduardo Maçan:** conversas.

**Sergio Furio:** tá? Eh, se o cliente é um cliente que se identifica, é preciso conectar con dados con dados confidencia e el na fase quatro

**Eduardo Maçan:** Aí ele Não, não,

**Sergio Furio:** el está querendo educar el se identificou Sergio Fúrio,

**Eduardo Maçan:** não.

**Sergio Furio:** este meu CPF me está dando un CPF ter requerimentos de segurança,

**Eduardo Maçan:** Sim, né?

**Sergio Furio:** etcétera. o que uma capa que está que un poco en un ambiente separado,

**Eduardo Maçan:** Sim,

**Sergio Furio:** no?

**Eduardo Maçan:** mas esse muito mais sobre controle de acreditas,

**Marcos Masuchi:** Tá.

**Eduardo Maçan:** né? Já quando ele já se identificou.

**Marcos Masuchi:** Mas, ó, então,

**Sergio Furio:** Sì, no, no

**Marcos Masuchi:** então

**Sergio Furio:** pala Sergio.

**Marcos Masuchi:** É que é

**Sergio Furio:** Como faço o handover, como faz o handover no canal chat GPT, como canal de relacionamento com cliente, como faz o handover entre o que você chama canal externo versus canal interno?

**Marcos Masuchi:** que

**Sergio Furio:** como se faz essa transición.

**Ricardo Forcano Garcia:** No, inclusive sì

**Sergio Furio:** isto equivalente, desculpe Ricardo, só para acabar aí, isto é equivalente a historia que a gente tinha aquelitas de ligo, cliente logado versus l completo, cliente cliente logado não logado versus logado e tem o mesmo tipo de transição, não tem uma conversa que vai crescendo, vai gañando em dados confidenciais, chega um momento, mas iso é independente, independe de se cliente está no nor no ambiente ou ambiente um terceiro,

  
  

### **00:22:17**

  

**Ricardo Forcano Garcia:** Sì,

**Leonardo Cruz:** Eh,

**Ricardo Forcano Garcia:** sì,

**Leonardo Cruz:** eu tinha visto um eh eu analisei algum vários cases,

**Ricardo Forcano Garcia:** Ja.

**Leonardo Cruz:** né, para paraa gente vir para essa conversa e e várias empresas estão esbarrando exatamente nesse ponto que a gente tá discutindo aqui. Uma solução que eu achei interessante, mas daí funcionaria só para quem já tem conta acreditas nesse caso, mas no chat de aptin, então você não transaciona CPF porque a partir do momento que você fala o CPF no chat, esse dado ele pode vazar. O o próprio chattos de uso fala que não consegue garantir que esse dado não vai ser usado no treinamento e que isso de alguma forma não vaze. Mas quando você faz o login, você traz todo o contexto creditas para dentro do chat GPT, mas sem que o usuário precise falar. E eu achei um caminho

**Sergio Furio:** Mas mas inclusive bom hoje hoje temos 20 milhões

**Leonardo Cruz:** interessante.

**Sergio Furio:** de usar registrados na acreditação, tá? Então o cliente vem está no chat pt fala o meu CPF este dentro de uma conversa, ele não está logado no ambiente creditor, mas ele me falou CPF, tá?

**Leonardo Cruz:** Mhm.

**Sergio Furio:** E agora pegar outro exemplo que é um cliente que não está registrado, mas me fala o seu CPF e me fala um monte de informações confidenciais.

  
  

### **00:23:27**

  

**Leonardo Cruz:** Угуm.

**Sergio Furio:** Isso normalmente na acreditas o fato dele me dar um CPF e uma informações confidenciais mínimas implica que eu estou criando uma conta. Eu crio uma conta também neste caso porque está tendo esse handover, traspaso de informação ou não?

**Eduardo Maçan:** Eu

**Sergio Furio:** Ao normal poderia ser que sim.

**Leonardo Cruz:** M.

**Sergio Furio:** uma mudança de paradima que o chat ptico vir um canal novo de de relacionamento con cliente do mesmo jeito que poda ser uma de telefone uma mensag de WhatsApp.

**Marcos Masuchi:** Sì. Yeah.

**Sergio Furio:** eh una aplicaci no celular, un site

**Carolina Gancev:** Eu tenho uma pergunta, na verdade, Léo, do que você olhou. Eh, quando a gente fala que ambiente critas, não quer dizer que a pessoa vai sair do GPT, né? É uma experiência ambiente crditas embedada no GPT. É isso.

**Leonardo Cruz:** É bem parecido com o que a gente quer fazer no PicPay.

**Carolina Gancev:** Isso é possível ser feito.

**Leonardo Cruz:** Sim,

**Carolina Gancev:** Ah, tá bom.

**Leonardo Cruz:** mas a partir do momento que você conecta via o exemplo que eu dei de autentificação,

**Carolina Gancev:** Beleza.

**Leonardo Cruz:** você traz tudo que acreditas para dentro do chat EPT e você consegue ter mais

**Carolina Gancev:** Tá.

  
  

### **00:24:31**

  

**Leonardo Cruz:** flexibilidade. Mas é, são caminhos, né? Acho que aqui é algo novo que a gente tá explorando, mas esse eu achei um caminho interessante.

**Marcos Masuchi:** Mas é que é que eu acho que assim, tentando dar uma simplificada no que a gente conversou agora, eu vejo então pegando que o ponto que o Ricardo e o Sérgio comentaram, tem uma tem uma questão de jorn canal aqui, tecnologia, tem uma questão de jornada do cliente que é um momento em que o cliente está considerando ainda se ele vai comprar ou não. E existe o momento que ele decidiu ele vai comprar. Então esse é um, imagine um eixo horizontal. Existe um outro eixo na vertical que são os canais aonde isto vai acontecer. Isto pode acontecer no site do Acreditas, pode acontecer no aplicativo e pode acontecer dentro do GPT. E aí a gente vai a a a e um grafo.

**Sergio Furio:** E é numa mistura e e é numa mistura de canais,

**Marcos Masuchi:** É,

**Sergio Furio:** não é?

**Marcos Masuchi:** é porque a gente pensa aqui muito,

**Sergio Furio:** Uhum. Yeah.

**Marcos Masuchi:** a gente tende a pensar em eixo cartesiano, mas no fundo isso aqui pode ser um grafo que vai vinculando

**Ricardo Forcano Garcia:** No, no extremo.

**Marcos Masuchi:** vários.

  
  

### **00:25:22**

  

**Ricardo Forcano Garcia:** extremo e a gente pode estar contactando un usuario registrado que temos todos os dados do usuario e ficar na jornada de consideração porque embora temos os

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** dados do cliente o cliente no sabe quer contratar e a conversa que ser una conversa de

**Marcos Masuchi:** Ele tá considerando isso.

**Ricardo Forcano Garcia:** consideração para acompañar ao cliente nesse proceso antes de direccionar a unaornada de

**Marcos Masuchi:** Isso.

**Ricardo Forcano Garcia:** origina un produto concreto.

**Marcos Masuchi:** Perfeito. Então, indo para para termos práticos aqui, a gente movimentar para as próximas etapas. Então a conclusão é,

**Ricardo Forcano Garcia:** No.

**Marcos Masuchi:** a gente já aí tô falando do como aqui, tá? um pouco de tático. A gente já está trabalhando na jornada de consideração no geral e aí a gente precisa entender o que tem de overlap com, na verdade, assim, deixa eu dar um passo para trás, a gente estava trabalhando já na jornada de consideração e nós estamos definindo quais são os componentes que a gente precisa adaptar/ barra construir ou reconstruir para poder suportar essa jornada de consideração. E aí a gente precisa entender como que a gente vincula isso ao canal de distribuição que nós vamos escolher aqui, se é dentro do GPT, se é uma landing page, se é dentro do aplicativo do Acreditas, aonde é isso.

  
  

### **00:26:34**

  

**Marcos Masuchi:** E aí a gente tem dois times trabalhando nisso hoje. Um é um time de engenharia, né, dois grupos eu vou, vou dizer, e o outro é o Agent Lab, que tá se propondo aqui a rodar um teste com isso. Então esse era a parte dois aqui da discussão, que era fechar o escopo desse desse trabalho, tá?

**Eduardo Maçan:** Ja.

**Ricardo Forcano Garcia:** Si, mas eu fusionaría,

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** non sentido teres traballando No. cosa entraando na arquitectura que precisamos ter

**Marcos Masuchi:** F.

**Ricardo Forcano Garcia:** para soportar esaornada de consideração que a conclusión foi que temos precisamos componentes adicionais que os componentes de orina no serven tal cual para esaornada de consideração porque precisamos ter más flexibilidad de poder dar bandas etcera ese team en ese espíritu de testar con agilidad de MVP et debería estar testando MVP poder ter en diferentes canais a disposiciente, no? final un po idea separar en dos una parte e outra

**Marcos Masuchi:** Perfeito.

**Sergio Furio:** Mas, mas só me ajudar aqui o seguinte, tá? E porque tem duas conversas que efectivamente se conectan nun ponto,

**Ricardo Forcano Garcia:** Não.

**Sergio Furio:** mas que parece como se estamos querendo meio que falar que CH GPT é principalmente fase de preconideração e h e ou de consideração e que portanto como tem uma comunalidade com isto quando chatt poderia ser simplesmente um lugar onde eu preencho um leite e então portanto não está em fase de de consideração.

  
  

### **00:28:13**

  

**Sergio Furio:** Me parece que tem dois problemas diferentes que os dois precisam ser atacados,

**Ricardo Forcano Garcia:** C.

**Sergio Furio:** não? Problema número um, viabilizar fase de consideração. Problema número dois, viabilizar integração com LMS.

**Marcos Masuchi:** Certo.

**Sergio Furio:** E os dois e os dois ser feitos. E não me parece que os dois tenham que ser feitos pelo mesmo

**Marcos Masuchi:** Ja.

**Ricardo Forcano Garcia:** No, no, no.

**Sergio Furio:** chim.

**Ricardo Forcano Garcia:** O sego o primero o time de inería que está traballando de considera. O segundo,

**Sergio Furio:** Perfeito.

**Ricardo Forcano Garcia:** o segundo a minha avisal deber o te de

**Sergio Furio:** Pode ser o lápis.

**Ricardo Forcano Garcia:** marketing, porque essencial esencial la fun marketing pela frente, no si no están traballando iso en que están traballando no aprender como va a fun marketing do futuro

**Sergio Furio:** Não, não. E e po, e pode ser que seja algo que se começa dentro do dentro do mundo de marketing

**Ricardo Forcano Garcia:** Não.

**Sergio Furio:** e se continua no outros mundos, não? Eh, porque ao final o marketing que empuxa o começo, esta história, você não quer começar no meio, você quer começar no começo, não? Eh, a medida em que você vai chegando a lugar aí pode ser que faça um handover, não?

  
  

### **00:29:18**

  

**Sergio Furio:** O chat ptit, tem que trazer aí aprobação de crédito. Aprovação de crédito já não é função de marketing, não? Então, tem que alguma forma tem que ser visto como algo que progresivamente ir evoluindo, não?

**Ricardo Forcano Garcia:** Claro. Sì, sì. A pergunta é que o que não está facendo o time de marketing e que gostaríamos de fazer e se alguna dessas cosas que não están sentido fazer con este conceito de la para poder testar iterar mais rápido, aprender máis rápido ter a responsabilidade do operação ou dos rmia, etc. dia a dia noãno

**Sergio Furio:** O time de marketing, pela conversa que eu tive com a Ana PZ, ele Tá pouco. o a historia de como é o nome o se para elems e a e a que iso perfecto que isso implica infraestruturas e h e e conteúdo e

**Ricardo Forcano Garcia:** اي

**Sergio Furio:** depois o negócio das e depois o negócio da da reputação e demais que te aumenta a história, non? E e já não estou traballando en máis nada, tá? Eles não estão trabalhando em penetração de um,

**Marcos Masuchi:** M.

**Sergio Furio:** sabe, tipo, em criação de uma gente que preencha leads. Eles não estão trabalhando nisso e eles não estão trabalhando no negócio da do aplicativo do plugin dentro de chatt.

  
  

### **00:30:40**

  

**Sergio Furio:** Nenhuma das duas coisas eles están están trabalhando. Se pode colocar lá no colo eh da turma, mas hoí por quê? porque ten pasos previos asociados con esta historia onde trabaja, costo da historia do do sal e gosto desa eh gosto

**Ricardo Forcano Garcia:** Угуm.

**Sergio Furio:** desa ideia

**Marcos Masuchi:** Aqui, Ricardo, eu ia surgir sugir o seguinte, que é na linha da discussão que a gente tava tendo hoje de manhã, né, Ricardo? Eh, dado que a gente já tem o lab funcionando, eu sugeriria que essa parte de conexão do agente de consideração que o time de engenharia quem tá construindo dentro do LLM, que o Lab tocasse isso. E um dos principais cases, casos de uso aqui que a gente poderia começar é esse do plugin dentro do GPT e como que a gente poderia fazer

**Sergio Furio:** Чи

**Marcos Masuchi:** com que a nossa consideração morasse lá dentro. Esse é um caso de uso possível.

**Ricardo Forcano Garcia:** No.

**Marcos Masuchi:** Existem

**Sergio Furio:** que a consideração é que a sabentar fazer algo que a gente n sabe o que é que nun plataforma nova a min me parece

**Marcos Masuchi:** outras.

**Sergio Furio:** como fazer triple cambota algo que ainda não sei muito bem o que que é e vou usar um novo canal que todo mundo está tentando descobrir para testar isso. Por que não preencho um leit?

  
  

### **00:31:51**

  

**Sergio Furio:** Qual é o motivo de não preencher um leit?

**Marcos Masuchi:** Pode ser perfeito. que no fundo é que no fundo é o é o modelo Quintonar levado ao segundo patamar porque eles não estão preenchendo lead, eles

**Sergio Furio:** E que então exatamente iso que ia falar é que quinto andar que acontece?

**Ricardo Forcano Garcia:** อ

**Marcos Masuchi:** estão

**Sergio Furio:** Quinto andar tem um estoque de 300.000 1000 propiedades. Então isso é o que atraense para chat GPT porque chat GPT o P está falando p\*\*\* eu quero indexação eu quero buscar aí páxinas indexadas quero que me den ese conteúdo.

**Marcos Masuchi:** a gente tem,

**Sergio Furio:** Então quero para a gente não tem isso.

**Marcos Masuchi:** mas a gente tem 25, a gente tem 25 milhões de usuários.

**Sergio Furio:** Não, mas iso outra coisa usuário outra coisa, isso não é conteúdo, iso é o que o chatpt tem aqui tem medio milhão de imóveis a Quintonar também tem 40 milhões de usuários registrados, mas não é isso o relevante. relevante son medio millón de imóbes por porque o cliente que entra dentro GPT está buscando no registrar usar registrados está buscando imóbisptó inventario. A gente não tem esse inventario para oferecer iso é um

**Marcos Masuchi:** Ja. O nosso o nosso inventário são as garantias dos clientes,

  
  

### **00:32:52**

  

**Sergio Furio:** fato.

**Marcos Masuchi:** né?

**Sergio Furio:** existe, no existe iso,

**Marcos Masuchi:** As garantias.

**Sergio Furio:** cara. Não, não se iso iso conentamente está que falar sobre isso, Marcos. Mas e ola chatt eh eu tenho isto, o que que é isso? Quando alguém vai para chatt o que é que está buscando? Está buscando um imóvel onde morar. Quem tem os imóveis onde morar? Quinto andar. Faz sentido. Quinto andar vai para lá e fala: "Aqui tenho imóveis". Por quê? Porque os seus clientes buscam imóveis onde morar. A gente que tem, a gente não tem um inventário, a gente tem uma potencial solução financeira, mas é uma solução de um, não é uma solução de n,

**Marcos Masuchi:** Sì.

**Sergio Furio:** é uma solução de um. Então, quando você tem uma solução de um, não uma solução de n, o inventário apresentar inventário não faz sentido. Você precisa é penetrar dentro da cadeia. Então, por isso me parece que a solução de quinto andar sirve como uma solução quase de classificado, onde você bota todo o inventario e quando ele já quer começar a entrar dentro da jornada, ele já pula fora de chat GPT e vai para quinto andar, isso faz sentido no caso de quinto andar porque tem inventario e é o que open no noso caro que caso que não ten inventario entrar dentro não tem

  
  

### **00:34:07**

  

**Marcos Masuchi:** É, mas Ô cara,

**Sergio Furio:** non teno Pronto.

**Marcos Masuchi:** eu posso posso desculpa que você levantou, posso fazer um comentário em cima disso que você falou, Sérgio. Talvez a nossa a nossa estratégia de go to market com GPT seja comparador de taxas, então que é a volta ao bem, ao bem que fácil, porque existem cero

**Sergio Furio:** Mas comprar de taxas de que de que de a gente vai fazer de comparação de taxas dos bancos? Não existe isso, cara. Mas não existe isso. Marcos, tipo, não, não, a gente não tem reputação, não tem posicionamento, é uma coisa que a gente não tem, não tem diferencial competitivo, não sei o que fazer com isso. Isso quem vai fazer vai ser Serasa que é um marketplace. Mas nós sabe tipo não não consigo ver não sabe tipo fácil seria iso acreditas estou já verticalizado

**Leonardo Cruz:** E só desculpa de novo, Carol. Foi exatamente isso que a Spean lançou no fim do mês passado, um comparador de, eles lançaram em maio um comparador de seguro, no fim do mês passado eles lançaram nos Estados Unidos o comparador de crédito, que é o Experian Lowance. Daí quem quiser testar, dá para testar no chat GPT,

**Sergio Furio:** Isso.

**Leonardo Cruz:** só que se tiver no Brasil precis usar o VPN.

  
  

### **00:35:11**

  

**Leonardo Cruz:** M.

**Ricardo Forcano Garcia:** Ja.

**Sergio Furio:** Então acho que aqui é o ponto ao final que que o motivo pelo qual estava trazendo a história do a gente se a gente se apresenta na frente de chat GPT de Openi e falamos: "Oi, eu tenho aqui para a gente fazer uma jornada verticalizada, você gostaria que a gente implementasse com você?" se ele fala: "Sim, estou adorando fazer isso com você". Perfeito, acabou o problema. A minha intuição é que eles não querem essa p\*\*\*\* e que a gente vai ter que estar criando uma agente para se integrar conosco e distribuir de algum jeito até potencialmente que GPT fale p\*\*\*\* esse negócio é legal eu quero que isso esteja integrado de uma forma nativa com a gente num plugin etc. Sabes aquele negócio de chicken? É que não tenho inventário Marcos, sabes? Tipo, não tenho, me parece que não tenho valor proporition para e

**Marcos Masuchi:** Так.

**Eduardo Maçan:** M.

**Marcos Masuchi:** Yeah.

**Carolina Gancev:** É, eh,

**Ricardo Forcano Garcia:** Ja.

**Carolina Gancev:** nessa linha que eu queria trazer, será que o primeiro case não pode ser na nossa na nossa jornada mesmo e substituir o lead forma, o esse agente de consideração e a gente vai aprendendo, então para uma parte dos usuários que entraram no leador, isso vai virar um grande chat e a gente vai aprendendo essa jornada de consideração ali até construir esse case e ganhar corpo e maturidade.

  
  

### **00:36:24**

  

**Carolina Gancev:** Acho que é é um veículo que a gente, né, sabe operar e a gente entende a jornada de consideração a partir disso. Talvez esse possa ser o primeiro

**Sergio Furio:** mas car só quero reforzar eh ten dois problemas que estamos atacar e não sei qual é a fixação de tentar fazer os dois

**Carolina Gancev:** case.

**Sergio Furio:** ao mesmo tempo, tá? E um problema é o que que é a consideração e outro problema é integração com Ll, tá? integração con eh são dentes.

**Carolina Gancev:** É isso. É essa minha a minha proposta. Ataca o primeiro, o que é a consideração e como a pessoa trabalha a consideração. Qual é o modelo mental das pessoas para essa consideração?

**Ricardo Forcano Garcia:** Si, euo que un pouco a conclusión a que estamosando é eh veníamos falando dese conceito de preconsideração e que já matamos porque é o mesmo que consideras a então esse não é o foco do LAP, não entendo que o foco de LAAB é mais e com o canal específico dos LLMs, não? Os agentes derivados dos LLMs, como podemos ganhar presencia nos LLMs ou aentes dos LLMs? más la de o que ya estáendo o time de marketing, que é simplemente preparar a infraestrutura, conteúdo, reputação para ter máis maior visibilidade, mas quitando iso que o que está facendo o marketing, a idea é usar o para pensar que ideas, que iniciativas podemos testar rápido para ganar presencia nos Lles, clientes que podan estar o para todo o que facemos.

  
  

### **00:37:54**

  

**Ricardo Forcano Garcia:** O que facemos hoy é basicamente orição, estamos agora também comando a deseñar e desenvolver la consideração, non? Pois eventualmente para ambas coisas como podemos do mesmo jeito que temos isso nos canais de parceiros, não eh serasa etc. E como podemos llevar a outro potencial parcero que o que temos que originação e o que queremos ter que consideração no quais son as ideas para testar iso no ser o escopo do

**Marcos Masuchi:** É que perfeito, cara.

**Ricardo Forcano Garcia:** lao

**Marcos Masuchi:** Que eu entendi que talvez a gente não tenha ainda, é que são dois são dois caminhos, né? Um caminho é bater na porta do do em paralelo, bater na porta do GPT e falar: "Ó, eu tenho uma solução verticalizada". E eles vão falar falar: "p\*\*\*\*,

**Ricardo Forcano Garcia:** no va a acontecer.

**Marcos Masuchi:** é, eles vão falar: "Não, pô, não curto, beleza, essa nossa hipótese, não quero". Aí, então,

**Ricardo Forcano Garcia:** Certo.

**Marcos Masuchi:** o que a gente vai buscar é algo fora do GPT. Por exemplo, a gente poderia desenhar uma landing page nossa, sem a marca Acreditas, que a gente turbina isso com marketing e coloca na mão de uma série de clientes. E esses clientes vão começar a interagir ali.

  
  

### **00:38:59**

  

**Marcos Masuchi:** E aí a gente vai descobrir por trás como que é o handoff com os nossos sistemas, se vai fazer ou não

**Sergio Furio:** Lembrando que a gente hoje tem eh 5 milhões de visitas de usuários e lá também se testa coloca lá um campo de tal e tem e tem n tem

**Marcos Masuchi:** botãozinho. Isso.

**Sergio Furio:** n interações que temos de WhatsApp, n reachouts que fazemos de CRM,

**Marcos Masuchi:** Perfeito.

**Sergio Furio:** etc. Tipo, ter ter lugares temos, não?

**Marcos Masuchi:** Que que é parecido com o que a com o que a Carol falou, que é um pouco que a Carol falou. Eu quero só é que o o foco é tem vai ter toda a discussão de consideração que é agnóstica canal que a gente tá discutindo com engenharia. E o que a gente vai fazer aqui no lab? Então é, nós vamos, por exemplo, colocar um botão no nossa no nosso site que vira o nosso agente de X PTO de consideração, que é o nosso que que pode ser o nosso teste com uma estrutura de LLMs do Só que só que tem um ponto aqui, né, que a gente não tá testando de fato nenhuma conexão com nenhum LLM externo nessa primeira solução.

**Ricardo Forcano Garcia:** Non,

**Sergio Furio:** Mas aí Nie.

**Ricardo Forcano Garcia:** ma iso che prime a jornada de consideração o mesmo que vai fazer o time e porque já concluímos que a jornada de consideração e vai ser conversacional first.

  
  

### **00:40:09**

  

**Ricardo Forcano Garcia:** Então o time da jornada de consideração vai criar uma agente conversacional que podemos ubicar en

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** seia para fazer esse trabalho, não? Então é o mesmo que você está falando, não ou não?

**Marcos Masuchi:** Eu eu não, eu honestamente não entendi assim, Ricardo. Eu eu entendo que no fundo o time o time de engenharia que tá construindo a jornada de consideração vai preparar os nossos componentes para que eles sejam consumidos por um

**Ricardo Forcano Garcia:** No, no, no, no, no, no, no, no.

**Marcos Masuchi:** agente.

**Ricardo Forcano Garcia:** O que o que o que combinamos? Eh, o que combinamos foi un agente conversacional con skills,

**Marcos Masuchi:** Isso vai ser uma capa agêntica.

**Ricardo Forcano Garcia:** con skills e con noer un MVP de agente conversacional de consideração que

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** llamar llamar a skills para facern e a poder dar esas bandas de pricing etc. tres cos skills engineso mesmo que

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** estava falando

**Marcos Masuchi:** Não, perfeito. Nós estamos alinhados. A minha única dúvida é aonde esse agente vai morar, porque se ele morar dentro do, eu vou falar de um jeito bem tático e raso aqui, se ele morar dentro do nosso WhatsApp, é como se ele tivesse dentro da Creditas, embora a gente, embora a gente consulte LLMs por trás paraa base de conhecimento do agente.

  
  

### **00:41:19**

  

**Ricardo Forcano Garcia:** H

**Marcos Masuchi:** O ponto que eu tô colocando é, talvez o Leb possa possa trabalhar para conectar esse agente em algum em algum LLM ou canal externo, que no fundo pode ser um outro site da Credita sem marca, ou pode ser o GPT, ou pode ser o Cloud, ou pode ser qualquer um deles.

**Ricardo Forcano Garcia:** Se é o caso, então eu estou con Sergio que como ainda não temos oente de consideração mas temos o aente de originação e tal de começar por aí, não?

**Sergio Furio:** Então, dois duas coisas que estava refletindo com esse bate-papo que estavam dentro entre vocês dois. Uma é e essa história de que a consideração nas como AI first e conversation first. me me dá um pouco de de ter um question mark que gostaria que vocês eh pensassem, que a consideração hoje acontece com 99% de nossos clientes que chegam na acredita, se não são clientes conversacionais, porque ten isso em consideração, clientes normais que chegan, eh, Google entra na acreditas e a gente não sabe distinguir entre um cara que está em fase de consideração e um cara que não. Então, quando a gente pensa na minuto e a nos seguros essa história de consideração, a gente não está pensando uma mudança radical da jornada ainda. Estamos pensando em que os sites se têm que adaptar para ter essa experiência, não necessariamente fazer uma troca de cana, porque senão estou estou meio que fazendo duas coisas ao mesmo tempo.

  
  

### **00:43:02**

  

**Sergio Furio:** Se você está tentando pensar em arquitetura de consideração, arquitetura hoje 100% tráfico e no conversacional. Então vamos de novo con cuidado com a gente está criando algo que esteja de costas a 100% dos problemas que teño hoxe que son eh de todo o que hoxe teño, tá? E e depois outro comentario que que ia a facer é eh a a construção deses agentes que estamos falando. Eh, bom, me está lembrando as conversas dos últimos 20 anos sobre IPI, non? que qualquer solução eh interna que estou criando, idealmente não é um monolito criado eh e atado aí a sua fe esqueleto, senón que é eh algo que pode ser usado por você mesmo ou por um terceiro. Então, se vocês crian ache de forma e a e a da forma certa, esse agenche deveria poder ser colocado num terceiro e sem senudar nada, não posso pegar um eh pegar um agente e colocar na cara dentro do site.com conversacional ou posso entregar esa agencia a un terceiro colocar um plugin en chat GPT e convencer a Serasa de que adicione iso a ao axente que probablemente l están construindo e etc. Aliás, a gente debería facer uma bachía con todos os parceiros que a gente tem para ver que tipo de agentes eles están criando, porque os parceiros também nos mandan tráfego e até que ponto a gente não deveria se plugar em eles, em uma agente que eles já están criando, porque eles não van a instalar uma uma um agente da Creditas e uma agente do Itaú e uma agente do Bradesco eará e van a ter o a gente deles e somos nós quem temos que eh nos integrar con ele.

  
  

### **00:44:49**

  

**Sergio Furio:** Non com funciona iso

**Ricardo Forcano Garcia:** sobre o primeiro punto que se fez e serio, eh, O que ho jornada de origen unaornada de consideração e unaornada de origina nas telas o que estamos pensando que gostar de ter unaornada de consideração cono tipo de flexibilidade pensado cliente etcera que hoje no temos eh o pensamento aí é que para criar essa novaornada de consideração eh o tipo de interfaz mellor é conversacial porque como cliente

**Sergio Furio:** É que eu não, eu eu entendo, mas é que eu não vejo assim, tá? Eu eu eu não acho que isso seja assim, tá? Eh,

**Ricardo Forcano Garcia:** M.

**Sergio Furio:** e a o cliente hoje chega 5 milhões de visitas, eu não sei qual é a fase do cliente. O que eu sei que eu boto ele dentro de um funil o que eu estou querendo é mudar esse funil para que esse funil se adapte em função do que eu detecte de qual é o momento do cliente em minuto. Para eu fazer a consideração, não estou e e até que pode ser que você gere derivadas que ah, vou criar também uma experiência conversacional, como a gente acha que vai acontecer. Vamos ir migrando a experiência conversacional, mas a experiência não conversacional também ter que ser de consideração. Que quer dizer que a experiência não conversacional seja de consideração?

  
  

### **00:46:13**

  

**Sergio Furio:** Que eu não esteja indo para fechamento do contrato, senão que esteja indo para e a levar ao cliente até a conclusão de qual é o melhor contrato para ele. Isso também te acontece no modelo não conversacional. Então, por isso estou meio que pedindo para vocês que que de uma dê uma pensada a isto, porque senão que vou ter vou ter uma jornada de consideração eh perfeita para un cliente que não teño. Então, vou ter que ir buscando clientes para levar para consideración, sendo que hoxe já teño toda uma série de funís, uma série de métricas, uma série un cakal, toda uma série de coisas que já están existindo na créditas como um todo,

**Marcos Masuchi:** É,

**Sergio Furio:** não?

**Marcos Masuchi:** e no fundo a gente pode pensar estratégias de experiência híbridas, né, de conversacional mais a tela, que inclusive a gente a própria a gente trouxe esse exemplo,

**Sergio Furio:** Exatamente.

**Marcos Masuchi:** a Carol trouxe esse exemplo numa outra reunião que a gente teve, que que junte os dois, né?

**Ricardo Forcano Garcia:** M.

**Marcos Masuchi:** Eh, mas a gente, vocês têm até meio-dia para falar só um time check aqui rápido ou não?

**Ricardo Forcano Garcia:** Sì, temo 5 10 minutos,

**Marcos Masuchi:** É que tava até 11:50,

**Sergio Furio:** Sì, sì.

  
  

### **00:47:12**

  

**Ricardo Forcano Garcia:** no?

**Sergio Furio:** É poso,

**Marcos Masuchi:** mas vocês tá bom.

**Sergio Furio:** é posso, é posso, é posso.

**Marcos Masuchi:** Então eu eu sugiria só a gente fazer mais 5 minutos para fechar essa discussão e aí tem mais 10 minutos sobre uma outra parte que a gente vai tocar no que a gente pretende também tocar no web aqui, que a gente queria apresentar para vocês também. Mas o que eu vou tentar resumir aqui e vocês me falam se é isso ou não. O que a gente tá falando é primeiro nós matamos o conceito de pré-consideração. Existe só um ponto que é jornada de consideração, que é o que a gente tá estudando. Essa jornada de consideração nós vamos trabalhar tanto para eh ajustar a barra construir os componentes que vão dar suporte a ela. E agora nós vamos discutir qual é a a melhor forma de experiência para isso, que pode ser uma experiência conversa, uma experiência em tela ou pode ser os dois. E ela precisa funcionar para para esses para esses dois, mundo. para esses mundos aqui. Então, esse é um trabalho que já estava sendo conduzido aqui. Aí eu vou ser bem tático e e falar de desenho organizacional, tá? tem um time que já tá conduzindo isso que é o Maçã junto com o Aurélio e outras equipes.

  
  

### **00:48:04**

  

**Ricardo Forcano Garcia:** Mm.

**Marcos Masuchi:** Aí o que a gente tá com dessa discussão do web que a gente tá falando é a gente vai pegar esse conceito e idealmente eu queria tentar definir um caso de uso principal aqui que a gente pode evoluindo depois que é nós vamos colocar isso na na cara do site da Creditas com um botão porque já tem 5 milhões de clientes que vão ali. Em paralelo, a gente vai entender como que a gente constrói isso com o MCP, por exemplo, para que seja consumível por parceiros creditas, GPT, qualquer um que consuma de fora no modelo eh entre aspas API, que no fundo é um modelo de MCP. É esse essa discussão, mas isso não é escopo necessariamente do LAB, tá? Porque a gente tá falando do LAB aqui. Isso não precisa ser do LAB.

**Sergio Furio:** Deixemme dar ao exemplo que que que pode ser que a gente estamos pensando de camións diferentes

**Marcos Masuchi:** Seguros.

**Sergio Furio:** e não ten problema porque estamos meio que nos entendendo e então non quero aquí meio que entrar como atrapalhando algum elefante mais a a a jornada de consideração a gente falou el do user cas bastante obvios que son uma grande parte do volume da críteras autoe equity e seguros tá

**Marcos Masuchi:** Sim.

**Sergio Furio:** Nos dois casos, a consideração é um problema onde a gente se atrapalha no final do leit, onde a gente apresenta uma oferta e é ou pega essa oferta ou não tem mais nada.

  
  

### **00:49:28**

  

**Sergio Furio:** Esse pega essa oferta ou não tem mais nada e tem que mudar. E isso é se adaptar à fase de consideração do cliente. que o cliente ainda está descobrindo essa experiência antela para que possa ser, como estamos falando, uma consideração flexível, não pode ser que esteja batendo exatamente contra a mesma arquitetura,

**Marcos Masuchi:** Sim,

**Sergio Furio:** porque senão vamos ter que estar batendo contra arquitetura originação aqui quando falo batendo batendo bate,

**Marcos Masuchi:** isso tá claro, Sérgio.

**Sergio Furio:** tá?

**Marcos Masuchi:** Nós nós precisamos reconstruir,

**Sergio Furio:** Tá beleza?

**Marcos Masuchi:** tem um um motor de simulação flexível que tá dentro do domínio de price and decisioning, mas tem ajuste barra reconstrução disso.

**Sergio Furio:** Tá bom. Tá bom.

**Marcos Masuchi:** Tá claro?

**Sergio Furio:** Se a conclusão de todo isto é que a experiência atual da Acreditas com 5 milhões de visitas que geran 400 milhões de originação por mês, tem que se mudar, beleza? será proceso de descoberta, mas o que estaria fazendo desde punto de vista de esforzo é repensar completamente esa experiencia porque senão a gente se va a perder e a gente vai entrar una experiência e p\*\*\* aí de repente a experiência o cliente no converteu. Então a gente perdeu o tempo e e pode ser que não seja um problema da fase de consideração, senão da experiência que a gente está criando.

  
  

### **00:50:44**

  

**Sergio Furio:** Então, me parece que o objetivo que a gente teria que estar pegindo primeiro na eh arquitetura de consideração é permitir flexibilidade no processo atual que a gente tem como um primeiro entregável.

**Ricardo Forcano Garcia:** Sì,

**Sergio Furio:** A mí me ha pararece.

**Ricardo Forcano Garcia:** unico Oh no.

**Sergio Furio:** Ja.

**Ricardo Forcano Garcia:** O único ahí Sergio, certa flexibilidade temos temos con arquitectura nova, non? Eh, que os refluxos, no fixemos o pressure testing, refluxos, etcétera. Eh, se o cliente continua o mesmo produto simplificando, podemos fazer refluxos e podemos mudar eh os prazos, parcelas, o que que aconteça, não? O que temos é a felicidade de se quer mudar de produto, não? comence pensando de facer un autoe equity, mas na verdade eu preciso máis grana e por tanto eu quero facer un home equity e non funciona temos que ou não funciona quando o cliente no sabe o que quere que basicamente o que estamos falando, non? un poco temos esos do mundos, no a flexibilidade que queremos ter y que temos con la nova arquitectura dentro da que temos flexibilidades dentro de unos límites e luego una flexibilidad mayor cuando cliente no sabe a lo que precisa o penso muda completamente do produto do garantía, etcétera, no então eh

  
  

### **00:52:07**

  

**Sergio Furio:** E e e se e se isso é assim, faz sentido em paralelo fazer consideração e implantação da nova arquitetura ou faz sentido uma um ou ou seria melhor eh implantar nova arquitetura, testar até onde nos leva a nova arquitetura e depois abrir a fase de consideração quando já sabamos de quais foron as limitações que a gente se encontrou.

**Marcos Masuchi:** É, é que a gente já teve essa discussão, Sérgio. A conclusão é que não, porque hoje, por mais que a nova arquitetura ela já ela já permita a flexibilização, aquela primeira parte da conversa que é o cliente chegou, não quer se identificar ainda, ele tá tentando entender que que produto ele tem, que produto ele precisa ou se ele precisa de um crédito, isso não é permissível hoje pela jornada pela arquitetura de originação, mesmo na nova arquitetura. A nossa a nossa conclusão ali foi que não seria esticar muitos componentes de originação para poder ter essa primeira parte

**Ricardo Forcano Garcia:** Sì,

**Marcos Masuchi:** da conversa.

**Ricardo Forcano Garcia:** sì. un pouco o conceito da consideração não é tanto a mudança eh no processo e mesmo que de novo os refluxos poden ser feitos, etc. E mais a fase previa do cliente quando o cliente ainda não sabe o que precisa, não? como como acompañar ao cliente porque agora já direcionamos directamente con autoequity e já está no caminho da autoequity

  
  

### **00:53:26**

  

**Sergio Furio:** E e mas iso já se fez e foi o que acho que vocês também iban a dar um update sobre

**Ricardo Forcano Garcia:** e

**Sergio Furio:** isso, não? Que é a o ligamente isso não? Tipo, no mundo preLM, a solução era lix genérico paraa solicitação e o terrencamino. M.

**Ricardo Forcano Garcia:** si eu non sei a historia o histórico do Lid en genérico, mas eu acho que o que estamos falando de xornada de consideração basicamente é o mesmo que o lidiérico, non?

**Eduardo Maçan:** É, hoje, hoje o lead não é atrelado a um produto único obrigatoriamente. Yeah. que o usuário pode depois mudar o o produto e voltar no início da jornada de originação

**Ricardo Forcano Garcia:** Euo

**Sergio Furio:** Ah, mas como assim?

**Eduardo Maçan:** e completar o que falta para produto.

**Leonardo Cruz:** Eh,

**Sergio Furio:** Mas como assim? Mas como assim? Onde onde está essa experiência?

**Eduardo Maçan:** Não, não, ainda não está.

**Sergio Furio:** Maçã não não lige genérico é algo que começou

**Eduardo Maçan:** Esse já tá, é o que a gente tá fazendo agora.

**Sergio Furio:** faz 8 anos e depois se repensou de novo faz eh se meses ou alguma coisa do estilo.

**Eduardo Maçan:** Ah, tá.

  
  

### **00:54:20**

  

**Sergio Furio:** Não se não sei se alguém tem algo máis

**Leonardo Cruz:** Sì, Eh

**Sergio Furio:** de no de anos

**Ricardo Forcano Garcia:** que no no hubo avano, conérico.

**Sergio Furio:** definitivamente si que teve só que a performance era ruim era pior.

**Ricardo Forcano Garcia:** que

**Sergio Furio:** Então por isso o chime de marketing acabou falando cara beleza para todos do mundo, mas está pior os resultados de campañas com que levan para al genérico que o e o resultado foi um tema matemático que ao final acabou adotando, não sei se tem algum update novo.

**Eduardo Maçan:** Ja.

**Ricardo Forcano Garcia:** no e marcos tal vez sabe mellor

**Marcos Masuchi:** Ah, o Léo tem bastante contexto sobre isso.

**Leonardo Cruz:** Eh

**Marcos Masuchi:** A gente agendou dia, a gente agendou dia 10 para mergulhar, mas se o Léo tiver um tweet aí sobre o tema, quiser

**Leonardo Cruz:** Boom, mas é bem parecido com que você falou,

**Marcos Masuchi:** falar.

**Leonardo Cruz:** só que ele é automatizado. Então é um leadform, a gente chama de genérico, porque ele não define o produto na entrada, ele indica o produto e conduz a jornada a partir da escolha de qual garantia a pessoa tem e se ela é CLT. A gente forçou auto equity e se ele for reprovado na desculpa,

**Sergio Furio:** Não, Leo,

**Leonardo Cruz:** Sérgio.

  
  

### **00:55:20**

  

**Sergio Furio:** a pergunta é o que está hoje implementado ou que se implementou que temos uma

**Leonardo Cruz:** Isso é é isso.

**Sergio Furio:** experiência e tem métricas de iso do que

**Leonardo Cruz:** Sim, eu vou levar no dia no dia 10 para vocês.

**Sergio Furio:** Ah, tá bom,

**Leonardo Cruz:** Mas é isso.

**Sergio Furio:** tá bom.

**Leonardo Cruz:** Se ele for reprovado na PQ de auto, automaticamente a gente já conduz ele para consignado. O cliente nem vê que ele foi reprovado em alto. A oferta de crédito que ele recebeu é de consignado. Então, é essa a dinâmica que eu vou apresentar para vocês, como funciona na no dia 10.

**Sergio Furio:** E pegue então pegue leo, mas pegue também então as métricas de fis 8 anos, tá? Para pegar o lige genérico de facto, que o lige genérico era eh o quantas grana você quer, qual é o seu salário, me dá o seu CPF? Me dá o seu e-mail e aí depois fazia duas, três perguntas de qualificação que basicamente era: você tem carro, qual é a placa? te móve onde vostede traballa, onde traballa. Entón aí o resultado de iso era buscar o lugar onde v máis tería probabilidade de de a de a de converter e entón presentaba unha oferta relacionada con iso ou inclusive varias ofertas para que o cliente escollese.

  
  

### **00:56:21**

  

**Sergio Furio:** Se poe pegar un pouco de contexto deo, ao que nos axuda também para para

**Ricardo Forcano Garcia:** Porque o que você falou, Leo,

**Sergio Furio:** avaliar

**Ricardo Forcano Garcia:** não é o genérico, é redirecionar o cliente autoequity que não aprovou para consignado, que é outra cosa mais estreita.

**Sergio Furio:** e mas é que probablemente isso, Ricardo, o ponto é que aqui a a a organização tem memória e então me parece que o Vini e a aplica memória do passado e fala p\*\*\* o L gen x genérico não acredito nele, o que eu sei que o que converte é o auto equity quando Non fao a reversão para o outro, tá? Eh,

**Ricardo Forcano Garcia:** Claro, no intento, o novo intento genérico E jorns.

**Sergio Furio:** Mas

**Ricardo Forcano Garcia:** que no le è unaornada diferente que cheica Eh, por dif

**Sergio Furio:** Ricardo, mas Ricardo, que esse era o ponto, tá? Quando a gente começou a falar sobre estas coisas, que foi uma provocação que eu trouxe em cima da mesa, que não estava tanto pensando nisto e estava pensando muito mais inclusive dentro de uma dentro de uma transação, os problemas que tinham em refluxo, inclusive os fatos de quando eu estou tentando fazer uma transação, por exemplo, de seguros, que eu tenho que preencher os 75 campos para poder dar um preço.

  
  

### **00:57:30**

  

**Sergio Furio:** Ou quando estou no autoe equity, o cara me tem que preencher todo sem poder dar um preço, sa meio que as eh as coisas meio que parciais. Acho que está um pouco mais pensando nisto que no no ligo, que também que o problema, tá? Que também é um problema que a gente queria atacar e e demais. Fala para a gente não se perder aí,

**Ricardo Forcano Garcia:** Sim,

**Sergio Furio:** tá?

**Ricardo Forcano Garcia:** sim, sim. Não, não, eu entendo. Eh, mas eu acho que iso isso já foi resolvido com a nova arquitectura, os refluxos e iso já foi resolvido e essa tipo de flexibilidade o que temos resolvido é o leitérico ou esa jornada cross producto. está resolvido e como se falou, podemos facer agora ou podemos esperar a ver qual é o resultado da nova arquitectura e quais son os casos que aa traban quando temos a nova arquitectura escalada e então tomar a decisão de si realmente merece a pena ter o una consideración previa porque verdal vez con estado dos refluxos en la nova arquitectura os casos que van a trabar e cross prod van a ser moito pequenos embora embora no estamos cobrendo

**Sergio Furio:** Bo

**Ricardo Forcano Garcia:** esa ese tipo de cliente que non sabe o que quer que está explorando crosspr etc

  
  

### **00:58:40**

  

**Eduardo Maçan:** Ja.

**Sergio Furio:** levantoo marcos pina gente non se perder e así poder priorizar para entender os diferentes componentes que medada un traballando dar unha linha e non nos entendamos. Está, mas tá.

**Eduardo Maçan:** Так.

**Marcos Masuchi:** Tá?

**Eduardo Maçan:** Aleluja.

**Marcos Masuchi:** Eh, eu, bom, a gente traz então esse esse contexto maior do leforme genérico até para para tomar a melhor decisão. Mas então aqui eu tô entendendo que nós nós estamos falando dois caminhos. Um caminho é foco total, um caminho possível, foco total na arquitetura nova de originação, entre aspas, e aí a gente vai entendendo se isso já captura de fato todos os cenários que a gente quer. Dessa forma, não seria necessário nesse momento trabalhar na jornada de consideração. Esse é um caminho possível. O segundo caminho possível é a gente continua trabalhando na jornada de consideração e na nova arquitetura da forma como a gente tá fazendo hoje, tá? Então essa esses são dois caminhos possíveis nesse nesse contexto da discussão. O outro caminho aí, se o nós estamos falando do caminho dois, que é ter de fato essa jornada de consigação, na verdade não, deixa só voltar, tem esses dois caminhos possíveis e aí ainda assim existe a nossa discussão sobre vamos colocar um agente C. que dialoga com o cliente numa fase muito prévia e aonde este agente vai morar.

  
  

### **01:00:04**

  

**Marcos Masuchi:** Esse agente pode morar na Creditas e estar conectado via em parceiros via MCPS, porque aí nós estamos falando muito mais de testar nossa conexão com LLMs e menos da discussão de jornada do cliente em si. Faz sentido que eu falei ou não?

**Sergio Furio:** sobre o primeiro, do segundo não não catei muito bem, não sei se que estava pensando no primeiro e então a minha cara clássico aquele negócio ser humano

**Marcos Masuchi:** Ah, deixa eu repetir o segundo aqui. O o Deixa eu repetir o

**Sergio Furio:** queixamexame falar do primeiro te falo do primeiro porque senão me

**Ricardo Forcano Garcia:** Primeiro, primeiro, gente.

**Marcos Masuchi:** seg.

**Sergio Furio:** vou perder e então do primeiro e cara eu no caso de seguro, esse segundo caso que conheço, a gente está optando pela via de que tem que ter consideração separado de originação.

**Marcos Masuchi:** Вот

**Sergio Furio:** É um fato isso. A arquitetura como estaba diseñada para o seguro, não comportava o que a gente queria fazer em consideração. Por quê? Porque a arquitetura está pensada para fazer engine multicálculo. Está está inerente, multicálculo e a gente em consideração está falando: "f\*\*\*-se, eu não quero fazer multicálculo, multicálculo vai bem depois". Então, portanto,

**Ricardo Forcano Garcia:** Угуm.

  
  

### **01:01:09**

  

**Sergio Furio:** em seguro si que tem e si que vai ter eh jornada de consideração prévia a jornada de originação. O que você falou aí de não não entanto, deixamos não não em seguro a gente está decidindo que vamos a ter que ter algo de consideração. Esse algo de consideração pode ser algo muito simples, mas está separado do que foi a definição da arquitetura de originação, porque é outra é outra dinámica, isto é na autoe equity. Estou entendendo que non se precisa porque se consideran fazer umas adaptações ou que seja o que já estaba pensado para ter esa flexibilidade, por exemplo, o negócio das faixas de preços a vez de ter que eh a de ter que dar un preo totalmente eh assertivo.

**Ricardo Forcano Garcia:** Sì,

**Marcos Masuchi:** Tá perfeito.

**Sergio Furio:** Vai próximo

**Marcos Masuchi:** Tá. E o segundo ponto é assim, vamos v imaginemos que por hipótese aqui, então a gente definiu que em seguro, sim,

**Sergio Furio:** mundo.

**Marcos Masuchi:** teremos a jornada de consideração e separada de originação. E em autoequity, não. Autoe equity, a nova arquitetura já eh suporta a a um modelo flexível que resolve os problemas. Então, então vamos imaginar que a gente tá nesse cenário. Ainda assim tem uma discussão que é, deveríamos construir algo que se conecta mais a aos LLMs, algum agente, por exemplo, que tá na cara do Gold Acreditas que que se conecta ao GPT ou que se conecta ao CERAS ou que na verdade mora dentro do Seras ou mora dentro do GPT ou que mora dentro de um outro aplicativo que é um comparador que tá usando um protocolo agent to agent, porque foi aí que surgiu a nossa discussão lá atrás.

  
  

### **01:02:37**

  

**Marcos Masuchi:** Então aí sim, talvez o LAB possa trabalhar em alguma coisa nesse sentido.

**Sergio Furio:** Sì, sì. Sí. Yeah.

**Ricardo Forcano Garcia:** Mas a minha dúvida aí se de novo,

**Marcos Masuchi:** sentido.

**Ricardo Forcano Garcia:** que não é o mesmo autoe equity que seguro, n? Se falamos autoequity, a minha dúvida é em que esse agente vai ser diferente do agente que estamos desenvolvendo em sales con Decker. Yeah.

**Marcos Masuchi:** Porque eu acho que perfeito, eu acho que o agente do deck,

**Ricardo Forcano Garcia:** Ah.

**Marcos Masuchi:** Ricardo, ele pegou uma etapa mais eh avançada já do funil. Ele tá pegando desde ali da do convencimento inicial e depois o fechamento da pasta. Eu acho que o Decker sim, ele poderia pegar o agente dele e falar: "Cara, agora eu vou esticar isso até até a etapa de

**Sergio Furio:** Bom, não, não, não, não, não, mas não, não, mas mas vamos aí na prática,

**Marcos Masuchi:** consideração".

**Sergio Furio:** tá? E o agente do Decker é uma gente que mora dentro da acreditas e que a gente hoje em dia não podemos entregar para um terceiro,

**Ricardo Forcano Garcia:** No,

**Sergio Furio:** tá?

**Ricardo Forcano Garcia:** ese es

**Sergio Furio:** No no mínimo se no mínimo seria iso, tá?

  
  

### **01:03:32**

  

**Sergio Furio:** No mínimo seria iso.

**Ricardo Forcano Garcia:** no ese era o meu punto se a diferencia é onde mora Porque primeiro é precisamos criar un agente novo ou não? Esa é un pouco a miña dúbida, non? Eh, porque é certo que a gente de começou conoensal, que é un caso moito concreto, específico estamos ampliando a outros casos que ten que facer todo que facer vistoria, documentos copí, etc. Então, o que é o aente? A, un pouco a minha dúvida é as capacidades deente van a ser as

**Sergio Furio:** Mas, mas Ricardo não,

**Ricardo Forcano Garcia:** mesmas.

**Sergio Furio:** mas o agente de Decker parte do L, ele já tem o L completo, o agente do Decker. Aqui estamos falando de um cara que é uma agente que coleta todos os dados de cliente, L, etc. Tipo, você não tem essa primeira fase que hoje te vem da web.

**Ricardo Forcano Garcia:** Sì.

**Sergio Furio:** Se eu, se afinal, se imagina o seguinte, não é as duas pontes,

**Ricardo Forcano Garcia:** Sì.

**Sergio Furio:** não? Hoje que tem tem uma ponte que é a web ou app gera um lead e cai no Decker. Então, o Deckard tem é um agente de venda em base um lead que gerou.

  
  

### **01:04:35**

  

**Sergio Furio:** Aqui estamos falando, não, não, tenho que construir outro agente que fale com o agente do Decker. Qual é o agente que tenho que construir? É uma gente que fala: "Olá, cliente, o que você está querendo?" Não, não, eu estou querendo um empréstimo.

**Ricardo Forcano Garcia:** Okay.

**Sergio Furio:** Ah, é? E tal, que tipo de empréstimo? Você tem casa, você tem carro? Pi pi pi pi pi pá. Aí pode ser que isso seja, inclusive aproveitando que um Lelm, podemos fazer algo um pouquinho mais genérico, que ao final mesmo agente está coletando um l que pode ser de auto de fome ou de consignado. Um mesmo agente não vai precisar tres agentes diferentes obviamente não? Então esse esse agente ao final chegou a um ponto onde inclusive esque esqueço por um segundo toda a história da consideração. O mínimo seria um agente que preenche um leite. Esse agente que preenche um leit faz um handover para o Deckup e aí entra a funcionar o agente de venda do Deckup.

**Marcos Masuchi:** Sì.

**Sergio Furio:** Sim. Beleza. Então se isso é assim, a pergunta acaba sendo esse agente que é o que faz preencher um lead, o que que o que que é?

  
  

### **01:05:29**

  

**Sergio Furio:** É, é um prch, é a que fala diretamente com nosso site. Imagina um pronch que simplemente consegue entrar no navegador de acreditas ou é um pronch que fala com um mcp da acreditas, provavelmente esse é segundo, tá? E a e então aí entramos dentro da discussão, OK? Beleza, uma vez que eu construí esse agente que preenche leads, esse agente que preenche le se pode entregar para Openi para que ele coloque um plugin e que seja mais fácil fazer ser iso como aor expericia noant son fala

**Ricardo Forcano Garcia:** Ok, perfecto. Então, então eh fechando como recap, vamos a ver se estamos todos eh de acordo.

**Sergio Furio:** não.

**Ricardo Forcano Garcia:** Temos por un lado eh autoequity vamos a focar en volver a revisar de novo para garantir que a nova arquitectura cubre ben esos refluxos, etcétera, e que por tanto agora mesmo no precisamos facer traballo de jornada de consideração de autoequity. Tal vez cuando ya temos o escalado de toda a jornada de autoequity de Ories con la nova arquitectura podemos ver si aa temos casos que traban e por tanto precisamos ou non mas agora non punto de seguros si que vamos a facer de consideração porque precisamos ter porque a nova arquitectura no resolvi iso ego tercero para OLAB vamos a focar específicamente uno en crear un agente para leads eh paracher leads que podemos ter dentro de nuestro site de LF como jornada conversacional o que podemos distribuir en diferentes sitios no priso crear ego definir una estrategia de distribuemos colocar no un tema ego o segundo tema

  
  

### **01:07:09**

  

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** menor mas que temos que facer tambén es criar esa infraestructura mínima de tracking para poder comenzar a a ter a med de que fluo está llegando a site y viniendo del lm GPT, etcétera, que agora non temos dados.

**Sergio Furio:** e ten eh fruto que llega LMS temos e temos o Prom que gerou esse negócio. Ana P está preparando algo sobre isto e o que ela falava é que ela não tem informação constância de agentes batendo e tendo interação,

**Leonardo Cruz:** M.

**Sergio Furio:** tá?

**Marcos Masuchi:** É, tem tem eu acho que tem um slide aqui,

**Sergio Furio:** Acho que esse é o isso é

**Marcos Masuchi:** o Léo que ele cobre em 2 minutos que vale a pena que só a gente fechar a discussão aqui.

**Sergio Furio:** vai mas todo que todo o que o Ricardo falou estou estou concordando.

**Marcos Masuchi:** Vai lá, Léo.

**Sergio Furio:** Acho que poderia ser uma boa uma boa conclusão.

**Leonardo Cruz:** Boa. A gente conseguiu junto com o time de Foundation eh todos aí considerando robôs

**Marcos Masuchi:** Perfetto

**Leonardo Cruz:** humanos que acessaram o site da Creditas durante um período de 30 dias, que é como a base é muito grande, a gente teve que fechar no num período específico. Nesse período, então foram 13 milhões de vezes que robôs acessaram o site da Acreditas.

  
  

### **01:08:20**

  

**Leonardo Cruz:** 3,1 milhões de vezes que humanos acessaram o site da Creditas. Esses agentes autônomos, eh, que eles tomam a a dianteira e fazem tudo pelo cliente, foram só 2436 acessos nesse período de 30 dias. Então, é 0,01% de todos os acessos à nossa infraestrutura web foram esse tipo de agente. A maior parte é crawler de treinos da das IAS, consumindo muitas páginas para construir as bases deles, né, os modelos fundacionais, acessos humanos 19%. M. acessos de robôs de busca tradicional, Google, Bing e Afins, 15%, e fets de a pedido do humano. Então, a pessoa tá no chat de apt, pede alguma coisa específica e aí o chat de aptem no site da Creditas para procurar aquela informação e retornar pro usuário 3%.

**Marcos Masuchi:** É, vai lá, Léo. Vai lá, vai lá.

**Leonardo Cruz:** E esse último de agentes autônomos,

**Sergio Furio:** M

**Leonardo Cruz:** eu acho que é legal a gente ter a visão aqui. A gente tá usando o report da Human Security, que é o é é o report que que eles atualizam todo mês e a gente tem um histórico bom.

**Ricardo Forcano Garcia:** M.

**Leonardo Cruz:** Então eles têm o reporte de 2025 e todo mês eles atualizam.

  
  

### **01:09:37**

  

**Leonardo Cruz:** O tráfico na internet de agentes de botes de a só 0,6% é esse agentes autônomos. Então

**Marcos Masuchi:** Mas perí, mas pera aí. É que faltou um aqui que a gente não consegue fazer o tracking,

**Leonardo Cruz:** a

**Marcos Masuchi:** que é esse que o Ricardo falou que a gente vai trabalhar, e é clouds conectado no Chrome. Então, por exemplo, foi lá no cloud,

**Leonardo Cruz:** Exato.

**Marcos Masuchi:** eu fui lá no Comet, ele vem via Chrome para pr para creditas.

**Leonardo Cruz:** Exato.

**Marcos Masuchi:** A gente não consegue mensurar isso ainda. Esse aqui a gente não mensura, não tá aqui na naquela

**Leonardo Cruz:** Eh, eles se mascaram como Chrome tradicional.

**Marcos Masuchi:** conta.

**Leonardo Cruz:** Então, a gente tá indo por duas abordagens. Eh, a gente tá tentando fazer a dectação deles pelo comportamento, eles mudam de página sem clicar. Então, tem alguns traços que a gente consegue reconhecer desde da forma como eles movimentam o

**Sergio Furio:** Sì.

**Leonardo Cruz:** mouse, scrollam a tela. Isso a gente tá trabalhando com a DP6, que é uma agência parceira da Creditas que assumiu Martec agora a no time de Grof. Eh, eles estão tentando encontrar uma forma da gente fazer essa medição. A gente tá trabalhando com foundation porque dentro do Cloud Flare tem algumas formas e ferramentas novas que eles lançaram no fim do mês passado para identificar exatamente essa audiência que mascara o o seu user agent.

  
  

### **01:10:52**

  

**Leonardo Cruz:** Exatamente. Também para não ser bloqueado, né? E o outro caminho é o nosso caminho, que a gente precisa juntar essas duas informações para chegar no num dado mais confiável. A gente não pode considerar só comportamento e nem só o servidor. Tem que ser os dois pra gente conseguir ter uma visão melhor desses acessos de via browser agênticos.

**Sergio Furio:** Так.

**Marcos Masuchi:** Mas acho que em resumo a visão é que realmente o que vem via ag gente autônomo é ainda é muito pequeno, né? A gente precisa ver esse esse esse via Chrome, mas é que realmente hoje ainda é muito pequeno, corroborando acho que é o que a gente falou nas outras nas outras também.

**Sergio Furio:** Só só se conseguen aí falar un pouco esses 2400. Eu não entendi bem o que que é a experiência, o que que é esses 246.

**Leonardo Cruz:** Boa.

**Sergio Furio:** Conseguem explicar-les um pouco

**Leonardo Cruz:** Sim,

**Sergio Furio:** mais?

**Leonardo Cruz:** a gente não consegue saber ainda o que eles fizeram. Eu tenho uma reunião com Foundation, exatamente hoje,

**Sergio Furio:** Hum.

**Leonardo Cruz:** exatamente para saber isso. Eu sei que eles acessaram o site da Acreditas e o principal aqui é o Manos.

**Sergio Furio:** M.

**Leonardo Cruz:** é o a principal ferramenta que assessou nesse período.

  
  

### **01:11:55**

  

**Leonardo Cruz:** Eh,

**Ricardo Forcano Garcia:** Manus Š.

**Leonardo Cruz:** perdão, manos. Sim. Então,

**Sergio Furio:** O que que é

**Leonardo Cruz:** ele é o principal, ele é uma, ele é um,

**Sergio Furio:** mano?

**Leonardo Cruz:** um é um agente. Ah, deixa eu, mas ele faz mais ou menos parecido com o que o cloud no Chrome faz. Então você consegue eh pedir para ele fazer algo, ele assume o ele assume o seu computador e realiza a interação. Mas aqui é importante eh é isso,

**Ricardo Forcano Garcia:** Chat GPT modo o que Cloud traballando

**Leonardo Cruz:** Cláudio no Chrome. Isso.

**Ricardo Forcano Garcia:** no no seu navegador.

**Leonardo Cruz:** E por que que a gente identifica esse?

**Sergio Furio:** E

**Leonardo Cruz:** Porque ele declara quando ele acessa o site da Creditas que ele é ele. Então é muito fácil da gente conseguir reconhecer ele porque no cabeçalho de quando ele requisita o site da CR fala: "Olha, eu sou humanos, esse é meu exerent, me forneça o que eu tô precisando". Os outros

**Ricardo Forcano Garcia:** Mas iso quer porque a penetração do manus é moito menor que a penetração

**Leonardo Cruz:** não.

**Ricardo Forcano Garcia:** deptos ter um número algo maior

**Leonardo Cruz:** Sim.

**Ricardo Forcano Garcia:** que e acontecendo a través de navegad

**Sergio Furio:** Claro, mas mas por iso por iso estaba exatamente, mas por iso estava tentando entender tipo eu que falamos o outro dia,

  
  

### **01:13:06**

  

**Ricardo Forcano Garcia:** aí.

**Sergio Furio:** tipo eu no Tenho aqui o assistente do com que ele toma control do meu navegador. Então isso também está aqui dentro ou isso não está aqui

**Leonardo Cruz:** Não, ainda. Ó,

**Sergio Furio:** dentro?

**Leonardo Cruz:** todos esses browsers que estão aqui, como cloud no Chrome, eh, Atlas, o chat GPT, como a gente, a gente não consegue ainda visualizar. É

**Sergio Furio:** Non, mais desculpo,

**Leonardo Cruz:** isso.

**Sergio Furio:** para garantir, tá? E o comet usar um navegador normal ou posso usar con assistente que aí o

**Leonardo Cruz:** Uhum.

**Sergio Furio:** comet toma controles. Estos son dois usos completamente diferentes. 99.9% da minha interação com Comet é uma interação normal,

**Leonardo Cruz:** Sim.

**Sergio Furio:** como um navegador normal. 0,01 é quando uso o Comet para fazer alguma automatização que eu quero fazer. Tipicamente isto para facer quase como facer un pouco de crowler é uma pina que eu me que acaba tomando

**Leonardo Cruz:** Sì.

**Sergio Furio:** ela, non?

**Leonardo Cruz:** Eu

**Sergio Furio:** Eu não uso para paracher formularios, mas que uso para para ese tipo de coisas, non? Então aí diferenciar entre,

**Leonardo Cruz:** fiz,

**Sergio Furio:** bender, ou seja, diferenciar entre o que uso do navegador versus o uso agéntico de um navegador.

  
  

### **01:14:08**

  

**Leonardo Cruz:** eh, eu ia comentar isso, eu fiz o teste. Quando você usa o com browser, o Cloud Flare consegue reconhecer. Daí aqui o que pode ter acontecido? O volume é tão pequeno hoje que dentro da base que Foundation exportou, ele não aparecia. Então, se ele entra como um browser fá, eu quero saber se acreditas, se faz auto equity, isso aparece no codefare nativo sem nenhuma configuração. Quando ele assume a máquina do usuário, isso é o é o passo que a gente tem que dar para tentar entender como a gente tem essa visão. Mas se ele entra como browser, dá para

**Ricardo Forcano Garcia:** Mas a miña a miña hipótese,

**Leonardo Cruz:** ver.

**Ricardo Forcano Garcia:** Leo, é que temos menos pessoas facendo uso do Manus que fazendo uso do Comet.

**Leonardo Cruz:** Sim, com certeza.

**Ricardo Forcano Garcia:** Seria un poco raro ter accoe tipo con manus

**Leonardo Cruz:** Ele nem entra no top 10 assim desses. desses browser que tem capacidade de assumir a máquina do usuário. Então, até deixei nesse gráfico é exatamente isso, 47% do uso são é o comet, é o comet. Então, e depois o cloud no Chrome que passou recentemente o Atlas.

**Marcos Masuchi:** Mas

**Sergio Furio:** Mas então quando falamos que quando falamos do uso do mano é um uso idéntico do manus ou é uso

  
  

### **01:15:14**

  

**Leonardo Cruz:** Então

**Marcos Masuchi:** aí

**Sergio Furio:** do manus como

**Ricardo Forcano Garcia:** identico

**Sergio Furio:** navegador?

**Leonardo Cruz:** é só gente. Exato. E e ele é o único que é das que a gente consegue no momento eh visualizar facilmente na color flir.

**Marcos Masuchi:** um pouco do que a gente tava falando nas outras discussões é a aposta que a gente poderia fazer uma aposta agora que é esse negócio agêntico vai

**Leonardo Cruz:** Ja.

**Marcos Masuchi:** ser muito muito alto num futuro muito próximo. Logo a gente deveria estar otimizando as nossos nossas interfaces para poder interagir com isso, interagir

**Ricardo Forcano Garcia:** Mas eh o que eu faria é como como não temos dados ainda,

**Marcos Masuchi:** com

**Ricardo Forcano Garcia:** porque está están faltando dados, non?

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** Eu dedicaría un pouco de tempo,

**Sergio Furio:** M.

**Marcos Masuchi:** Ah,

**Ricardo Forcano Garcia:** eu axo que non debería ser moito tempo eh para tratar de medir quantos accesos temos

**Leonardo Cruz:** Sim.

**Ricardo Forcano Garcia:** sempre modo auténtico,

**Marcos Masuchi:** entender.

**Ricardo Forcano Garcia:** modo auténtico do com, modo do cloud, modo auténtico de CHDPT, eh, Manus e tipo de aentes, todo que es aentes navegando no browser a través do site de acréditas, no? Tratar de facer un pouco de traballo para ver si podemos levantar os dados deo e con o resultado deo podemos seguir comentando que facer, non?

  
  

### **01:16:21**

  

**Marcos Masuchi:** Perfetto.

**Ricardo Forcano Garcia:** que agora realmente no sabemos no temos dados para tomar ninguna

**Leonardo Cruz:** Eh,

**Ricardo Forcano Garcia:** decisión.

**Leonardo Cruz:** e eu só queria fazer um último comentário aqui. Esse browser,

**Marcos Masuchi:** Perfecto.

**Leonardo Cruz:** ele é uma solução de infraestrutura para você criar esses agentes autônomos. E todo mês a Human Security eh compartilha eh a atualização desse relatório. Esse é o que mais cresce, assim, ele tá crescendo mais de 100% todo mês em em uso. Então tem muita gente já começando a usar essa infraestrutura para criar esses agentes autônomos para funções muito específicas. Então, acho que é bem isso que a gente tá falando, assim, eh, não é só o uso desses browsers maiores que a gente conhece, mas tá sendo criada infraestrutura para isso e muito rápido. Então é legal a gente mesmo tá tá acompanhando de muito perto isso.

**Marcos Masuchi:** Tá bom. Boa. Então, para para só para fechar aqui nessa começar pelo final, a gente vai continuar fazendo tracking, trabalhando para poder mensurar isso e depois a gente define o que fazer, principalmente o que for essa navegação agêntica. E da parte um, foi aquele resumo que o que o Ricardo fez já, que no nós vamos tratar como como que a gente faz um preenchimento de um lead eh que more ou no site da Acreditas ou more em outro em um outro canal de distribuição. Basicamente é isso.

**Ricardo Forcano Garcia:** Perfeito.

**Marcos Masuchi:** Beleza? Tá ótimo.

**Ricardo Forcano Garcia:** Obrigado.

**Marcos Masuchi:** Valeu, pessoal.

**Ricardo Forcano Garcia:** Conversar para clarificar.

**Eduardo Maçan:** Pera aí.

**Carolina Gancev:** Valeu, gente.

**Marcos Masuchi:** Valeu,

**Sergio Furio:** Abração,

**Marcos Masuchi:** pessoal.

**Sergio Furio:** pessoal.

**Ricardo Forcano Garcia:** Então,

**Sergio Furio:** Obrigado.

  
  

### **A transcrição foi encerrada após 01:17:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr