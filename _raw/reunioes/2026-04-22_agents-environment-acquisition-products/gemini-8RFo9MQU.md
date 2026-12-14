# ð Observações  

 abr. 22, 2026

## Agents environment (acquisition/products)

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com)

Anexos [Agents environment (acquisition/products)](https://calendar.google.com/calendar/event?eid=M3V0N3ZndmM1Ym5hYzI4djk3ZDdmNzBlMXYgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?usp=drive_web&tab=t.44kpwi8ue3hu) 

  
  

### Resumo

Reunião definiu estratégia para agentes de IA integrados à plataforma Creditas e novos paradigmas de vendas.  
  
**Arquitetura de agentes autônomos**  
Discussão focou na transição para modelos de agentes que realizam aquisição e autenticação no ambiente Creditas. A necessidade de protocolos como OAuth foi destacada para garantir segurança e granularidade no acesso.  
  
**Integração de canais e segurança**  
A equipe enfatizou a necessidade de padronizar protocolos de segurança entre canais e explorar o potencial dos agentes B2B2C. Ficou definido o desenvolvimento de um agente interno para testes de plataforma.  
  
**Priorização de casos uso**  
O foco inicial será na captura de leads e pré-qualificação, evoluindo gradualmente para operações complexas. A estratégia prioriza o aprendizado acelerado sobre a adoção de tecnologias de linguagem.

  
  

### Próximas etapas

  - \[Marcos Masuchi\] Criar Documento: Montar uma página que explique o novo paradigma da intersecção entre marketing e vendas. Garantir clareza conceitual.
  - \[Aurelio Saraiva\] Definir Convenção: Gerar uma nova convenção interna para o conceito de lead. Lidar com a fluidez do relacionamento com o cliente.
  - \[Marcos Masuchi\] Definir Soluções: Definir os paradigmas de implementação e as soluções para abrir a plataforma para agentes terceiros. Assegurar a coerência dos protocolos de segurança entre os canais existentes e o novo canal agêntico.
  - \[O grupo\] Desenvolver Agente: Criar um agente cliente para realizar pedidos na plataforma. Este agente será usado para testar e entender o novo ecossistema.
  - \[O grupo\] Criar Agência: Desenvolver uma solução de agência para ser utilizada pelos parceiros.
  - \[Vinicius Goromar\] Fortalecer Parcerias: Liderar e fortalecer o relacionamento com plataformas externas de IA. Incluir OpenAI, Anthropic e Google.

  
  

### Detalhes

  - **Contexto da Distribuição de Produtos via Agentes**: Marcos Masuchi iniciou a discussão sobre a distribuição de produtos via agentes, que possui duas camadas: aquisição/marketing e a conexão/autenticação dos agentes com o ambiente da Creditas. A Creditas deve migrar de um modelo de aquisição por mídia tradicional para um modelo de consulta via algo parecido com o ChatGPT, que eventualmente migra para um modelo de agentes, onde eles buscam produtos. A segunda camada requer que o agente se conecte e se autentique no ambiente da Creditas, leia a superfície VMCP e adquira o produto com a permissão do cliente final.
  - **Integração de Pagamentos e Plataforma CLI**: Ricardo Forcano Garcia adicionou a camada de pagamentos à discussão, incluindo protocolos que permitem aos agentes realizar pagamentos em nome do cliente, o que é relevante para empréstimos e cobranças. Marcos Masuchi mencionou um artigo que Sérgio Furio havia compartilhado, que aborda a plataforma CLI (Command Line Interface), um tema que eles planejam aprofundar. Sérgio Furio utilizou o gancho dos pagamentos para discutir um \*user case\* diferente, como a liquidação de um empréstimo normal, com diferentes mecanismos de desembolso ao cliente ([00:01:16](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.63eoy8jpzchb)).
  - **Novo Paradigma de Marketing e Vendas e a Coleta de Leads**: Sérgio Furio ressaltou que o novo paradigma de agentes está criando uma intersecção mais confusa entre marketing e vendas, onde a função de \*lead form\* e a de vendas podem se fundir em um agente. Ele propôs que o time crie um documento para explicar este novo modelo, e Marcos Masuchi se comprometeu a trabalhar nisso com Vinicius Goromar e Renato ([00:02:38](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.y1t3rz4gd5wr)).
  - **Necessidade de Acelerar a Adoção de LLMs e a Captura de Leads**: Vinicius Goromar mencionou que os casos de uso de marketing observados são focados em plugins instalados dentro de LLMs, citando um case interessante da Master, mas notando a falta de exemplos relevantes no Brasil ([00:04:01](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.xw4vlzu8e3qz)). Sérgio Furio enfatizou que a Creditas deve acelerar o processo de adoção, pulando em todos os casos de uso, por mais irrelevantes ou pequenos que pareçam, pois o custo de não aprender e ficar para trás é enorme ([00:05:00](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.8dmu7j27wul5)). O processo de captura de leads também deve evoluir, quebrando o paradigma de que um \*lead\* nasce e morre em um formulário (lead form), e a arquitetura da Creditas precisa lidar com a fluidez do relacionamento com o cliente ([00:06:14](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.mij7pewq4xuz)).
  - **Discussão sobre as Camadas Técnicas e a Ferramenta CLI**: Marcos Masuchi apresentou as camadas técnicas sugeridas, que incluem: documentação para o agente ler o contexto da Creditas (via arquivos MarkD), e as camadas de CLI e MCP Server ([00:10:56](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.3c5ajo4mqzwj)). Aurelio Saraiva explicou que, no contexto da Creditas, o CLI (ferramenta de linha de comando para desenvolvedores) não é estritamente necessário para operações de empréstimo, pois a plataforma já usa MCPs para essa camada de comando e tradução ([00:12:58](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.kjimmxmrhvmw)). Thiago Goncalves complementou que o CLI e os MCPs podem se complementar, sendo o CLI mais fácil de ser operado por um agente, mas o caminho via MCP é mais adequado para o contexto da Creditas ([00:14:45](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.oln0r0dc99sv)).
  - **Comparação entre MCPs e CLI para Agentes**: Marcos Masuchi levantou a possibilidade de o CLI ser mais útil em um paradigma futuro onde um agente roda várias coisas em paralelo e talvez até monte um produto ([00:17:29](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.wpulog500i2h)). Aurelio Saraiva contrapôs que o MCP tem a capacidade de lidar com operações paralelas e comandos complexos, de forma que o agente pode operar o MCP de maneira semelhante ao que faria com um CLI, sendo o MCP apenas uma interface, e cabe à Creditas definir o que deseja expor ([00:18:41](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.3udcyadqks8h)).
  - **Status Atual, Lacunas e Próximos Passos de Arquitetura**: A Creditas possui alguns componentes técnicos como \*gateways\*, MCPs em construção, e agentes MD (arquivos de contexto), mas existem lacunas significativas ([00:19:27](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.po9vlzkk3gc3)). As lacunas incluem a falta de um MCP Server público externo, a necessidade de um fluxo de autenticação externo (OAuth) e uma tela de consentimento granular para que o cliente autorize a navegação do agente ([00:20:21](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.k3n406bou28r)). Thiago Goncalves reforçou que o OAuth é um passo fundamental para ter qualquer MCP público, aumentando a granularidade do permissionamento ([00:21:24](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.ovs3lor2y7pr)).
  - **Estado da Arte e Protocolos de Mercado**: Marcos Masuchi compartilhou \*benchmarks\* que demonstram o estado da arte, mencionando Stripe (com protocolo de e-commerce e OpenAI), Shopify, PayPal, Amazon (com agente proprietário) e empresas como Visa e Master desenvolvendo protocolos de pagamento para agentes ([00:22:45](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.9v6h9vipqkxc)). Sérgio Furio questionou qual é a base atual da Creditas para construir e abrir o MCP a agentes terceiros ([00:24:00](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.mvpxkznb8bll)). Thiago Goncalves sugeriu que o caminho mais simples é via MCPs e focando em uma etapa específica da jornada ([00:25:43](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.g9beny7eo6pu)).
  - **Priorização de Casos de Uso e o Novo Paradigma B2B2C**: Aurelio Saraiva e Sérgio Furio concordaram que a Creditas deve começar com um \*user case\* básico, como a captura de leads via agentes, e evoluir a exposição e a arquitetura gradualmente, em vez de se focar imediatamente no final da jornada (desembolso) ([00:25:43](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.g9beny7eo6pu)). Sérgio Furio sugeriu que um \*user case\* inicial poderia ser a captura de informações do cliente, cotação e pré-qualificação ([00:26:40](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.e3v85q7sdham)). Thiago Goncalves concordou que o modelo B2B (parcerias) pode ser um caminho de teste interessante ([00:27:44](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.nadmbp3yrh65)).
  - **Multicanalidade e Homogeneização de Segurança**: Sérgio Furio enfatizou que os agentes devem ser considerados um novo canal, e o \*framework\* de interação (autenticação, exposição de informações) deve ser integrado e coerente com os canais existentes (como o portal de parceiros) ([00:29:02](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.uv42jm1rtfl5)). Eles também devem explorar a criação de agentes para parceiros como forma de solução (\*produtizar o agente do parceiro\*), integrando-o à plataforma de parceiros ([00:30:37](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.9wemb5ef7qq7)). Aurelio Saraiva concordou que há uma falta de coerência nas soluções de segurança e permissionamento multicanal da Creditas, e que o ideal é que esses protocolos de segurança sejam homogêneos entre os diferentes canais ([00:35:15](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.4nhjm3z915ug)).
  - **Visualização do Futuro da Plataforma de Parcerias**: Sérgio Furio resumiu a necessidade de definir o novo paradigma (\*o que\* deve ser feito) antes de determinar o \*como\*, e que a Creditas deve atacar o projeto de plataforma de parcerias com um olhar diferente ([00:40:55](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.iv17ea1wgp1k)) ([00:44:42](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.it2w4o8gnr9v)). A futura plataforma de parcerias pode incluir \*dashboards\* personalizados, um sistema de \*chat\* e um agente cliente ativado pelo parceiro para ser entregue ao cliente final ([00:46:01](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.ieceawjbgqj1)). O escopo de trabalho é abrir a plataforma para agentes terceiros, garantindo a coerência com as jornadas existentes ([00:41:51](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.ctdf9t9d1riu)).
  - **Instruções Finais e Próximos Passos**: Sérgio Furio solicitou a criação de um agente cliente interno para testar a plataforma e que a Creditas deve construir um agente para seus parceiros ([00:43:09](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.qnvqeyezdd5i)). Ele também reforçou que Vinicius Goromar deve liderar o relacionamento com OpenA, Anthropic e Google para garantir a participação da Creditas nas iniciativas de mercado ([00:48:32](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.g8eij8hhy4o1)). Marcos Masuchi confirmou que criaria um canal aberto para discutir o "projeto agentes de sales" com os participantes ([00:47:24](https://docs.google.com/document/d/1YuT53SjJcFVJ-058oOIuj12e1PEZzj8b3ah8RFo9MQU/edit?ouid=108913238464406425154#heading=h.e7aij6scam8p)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mB0c87SSAVbaCh6_4lNKDxISOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 22 de abr. de 2026

## Agents environment (acquisition/products) - Transcrição

### 00:00:00

   
**Marcos Masuchi:** Nós estamos discutindo a numa trad a a distribuição de produto via agentes, tá?  
**Sergio Furio:** Sim.  
**Marcos Masuchi:** E essa discussão ela tem duas camadas. Uma camada é a gente a gente parte de um modelo onde o cliente ele chega até  
**Vinicius Goromar:** aberto.  
**Marcos Masuchi:** Acreditas por mídia tradicional, ele ele migra para um modelo de consulta num chat GPT like e isso migra para um modelo de agentes onde os agentes buscam, tá? Aí tem uma série de modelos que estão aparecendo no mercado. Tem um teste que o Quinto Andar tá fazendo com com o GPT, onde o GPT vincula um aplicativo do Quinto Andar, como se fosse uma uma app dentro da loja. E tem uma tem um mercado aí, eu já abro pro Vini falar sobre essa sobre essa essa camada. Então, tem a camada de aquisição, que é mais o mundo marketing. E tem uma outra camada que é essa que eu que eu também tô me aprofundando um pouco mais aqui e obviamente pra gente discutir é uma vez que o agente ele se conecta ao ambiente da Creditas, ele se autentica, ele precisa ler a nossa superfície e essa superfície eu entendo que ela é VMCP e ao mesmo tempo ele precisa eh adquirir o produto de alguma forma. ele vai ele vai ser ele vai ser eh eh permitido ali pelo vai receber a permissão do cliente final e ele precisa se conectar à nossa a nossa plataforma para adquirir o produto.  
   
 

### 00:01:16

   
**Marcos Masuchi:** Aí nesse nesse artigo que o Sérgio encaminhou fala sobre a plataforma de de CLI ou CLI, né, que que essa é uma parte que eu particularmente não tenho tanta tanta tanta profundidade nisso. E aí o que que eu fiz? Eu eu joguei tudo isso dentro do cowork e montei uma apresentação que ele mostra um pouco dessas dessas camadas, principalmente a camada de conexão com acreditas, autenticação e como que um agente ele navega na nossa superfície para poder adquirir o produto. Então, aí eu eu agendei essa.  
**Ricardo Forcano Garcia:** Marcos,  
**Marcos Masuchi:** Vai lá,  
**Ricardo Forcano Garcia:** só incorporar tambén a camada dos pagamentos,  
**Marcos Masuchi:** vai  
**Ricardo Forcano Garcia:** están protocolos para que os meses puedan facer pagamentos en medio do cliente, non? Então iso particularmente para empréstimos, coleccions, etc. eh tambén forma parte da parada  
**Marcos Masuchi:** perfeito. Perfeito. Tem tem essa camada também de de pagamento.  
**Sergio Furio:** que estamos falando pegando esse pegando esse gancho um user case diferente do que é  
**Marcos Masuchi:** Sim.  
**Sergio Furio:** a liquidação de um empréstimo normal que a gente discutiu dentro do projeto de cartão. A gente falou que tem diferentes mecanismos para disbers o para o cliente. Um é te liquido numa conta, outro é e eu te entrego um cartão, outro é eu te permito e fazer um pagamento diretamente no ponto de vento, no checkout.  
   
 

### 00:02:38

   
**Sergio Furio:** E aí eu só queria me matizar uma coisa, porque a gente falou aí marketing vini e lembremos que no paradigma novo que estamos criando tem uma interseção entre marketing e vendas que fica muito mais confusa do que anteriormente, tá? Anteriormente, basicamente, marketing era praticamente modelo de propensão, disparo HSM, lead form e a e então isso fazia entrar a um cliente numa fila de atendimento de vendas e aí se fazia o resto da transação. Agora estamos disparando um vendedor para que converse com o cliente diretamente. vendedor é um agente e então o lead formo de venda podem estar fusionados no mesmo lugar. Então isso faz com que a relação entre marketing e vendas fica mais crítica do que anteriormente. Só para garantir que falamos nesses termos. Isso tem que estar feito numa página. A gente a gente tem que criar uma página que explique isso fala fala e não aparece. Sabe? A ver si Marcos de repente vostede po liderar  
**Marcos Masuchi:** Beleza, tranquilo. Eu chamo o Vini e e o Renato e a gente monta isso.  
**Sergio Furio:** iso  
**Marcos Masuchi:** Eh, quer falar um pouco, Vini, sobre a primeira camada? Eu eu montei essa apresentação que assim,  
**Vinicius Goromar:** M.  
   
 

### 00:04:01

   
**Marcos Masuchi:** honestamente, ela ela ela está um rascunho. Eu acho que é legal pra gente seguir uma linha mestra, mas ela não tem ali, ela não tá um negócio  
**Sergio Furio:** iso.  
**Marcos Masuchi:** muito  
**Sergio Furio:** B para a xente porque aente precisamos gañar un pouco de contexto, un pouco de educación antes da gente mergulhar en no  
**Marcos Masuchi:** beleza. Eu vou vou achar ela aqui. Se quiser falar alguma coisa aí, Vin, enquanto eu acho.  
**Vinicius Goromar:** Tá bom. É,  
**Marcos Masuchi:** Вот  
**Vinicius Goromar:** acho que do lado de marketing, eh, as coisas que a gente ainda tem visto são muito isso na linha que o Marcos falou e que a gente conversou,  
**Marcos Masuchi:** так.  
**Vinicius Goromar:** Sérgio, na segunda, que são sobre esses plugins instalados dentro dos LLMs e e como isso eh gera alguma interface assim. Eh, a gente tem visto, acho que na apresentação mesmo do Massuk que tem alguns cases eh interessantes assim que acho que vale a pena a gente olhar, que é o da master. Eh, eu achei bastante interessante que aí realmente é é uma coisa totalmente autônoma. Mas é isso, assim, aqui no Brasil ainda não vi nada muito muito relevante assim nesse  
**Sergio Furio:** Tá bom.  
**Vinicius Goromar:** sentido, tá?  
   
 

### 00:05:00

   
**Vinicius Goromar:** Mas eu acho que a gente tem que começar a mirar nesses cases lá de fora  
**Sergio Furio:** Perfecto. Iso,  
**Vinicius Goromar:** mesmo.  
**Sergio Furio:** só para garantir aí que que vocês estn alineados com o que eu falei eh onte foi cono o na segunda-feira e a que é  
**Vinicius Goromar:** Segundo, tá?  
**Sergio Furio:** inaceitável que quantar faza algo e a gente não esteja por dentro e no sentido da gente poder ter feito. Inaceitável. Número um. Número dois. É indiferente que não seja user case que seja relevante para nós. Embora seja um case extremamente pequeno, reduzido, bisajo, que não faz sentido, a gente pula para dentro. Pulamos para dentro, turma, no excuses. Não sei se ficou claro, tá? A gente vi falava, não é que é um investimento de 1 milhão de reais no não. Então não é nada isto o custo da gente não aprender. O que Open está tentando fazer é enorme. Hoje em dia não temos p\*\*\* ideia do que está acontecendo lá dentro. Então, precisamos acelerar o processo de adoção, tesis, betas, alfas, eh, cases que est acontecendo, qualquer coisa, a gente pula para dentro.  
   
 

### 00:06:14

   
**Sergio Furio:** Falem comigo se temos um problema de custo, mas o custo de ficar atrás é enorme. Qualquer coisa que a gente este falando sobre isto vai ser só achismo agora mesmo, porque a gente não está executando. Precisamos executar. Sem execução não tem aprendizado, pero isto não serve para nada. Tá bom? Ficou claro essa mensagem para todo mundo. Então, qualquer coisa de canal, por remota que seja, não é que tem só 0.1%, 1% bem diferente é o futuro. A gente tem que entender isto, isto seria isto que a gente acabou de fazer nos últimos 6 meses de não estar investindo em distribuição via LLMs. Isto é equivalente a no ano 2013 a gente não ter feito um site responsiv na época era 97% do que a gente fazia. É equivalente, é mesmo na IP. Então precisamos a gente se autocriticar aqui de que não estamos fazendo o suficiente, tá bom? Então esse é o primeiro tópico e aí depois o segundo tópico ainda está fazendo mudança de paradigma de captura do leite também dentro desse processo. Então o processo de venda que sempre historicamente nasceu com um leite criado num form quebrando esse paradigma e desde o ponto de vista da arquitetura é importante que isso se capture, tá?  
   
 

### 00:07:29

   
**Sergio Furio:** que a gente meio que veja como a gente reaja dois eh exemplos de isto, tá? Já já te deixo aí, Marcos. É que iso quero assim meio que bato aí também assim dado que o Ricardo ainda está por aí só para garantir que temos alinhamento. E então dois dois tópicos aí sobre esse novo paradigma de de capturad, nãoé? Tá? Primeiro, o le pode ser capturado numa conversa, por pequeno que seja o le a quantidade de informação que a gente recebe. Portanto, a gente tem que quebrar a ideia de que o le só vem do leform. Sim, isso o primeiro. E depois segundo, ainda tem um conceito na critas que está muito preso de nossa arquitetura operacional, workflow operacional que é que um L nasce e morre. E se não tem L, não tem vida. Tá. Hoje não acreditas. Se não tem um lit não tem vida. É é um morto. Não se pode trabalhar na critaç hoje em dia. Não se pode entrar em contato com cliente se não tem um lado. Tá bom. E a o que acontece é que tem vezes onde o cliente passaram dois meses e e a e a gente consegui encontrar ele numa conversa.  
   
 

### 00:08:41

   
**Sergio Furio:** Precisamos encontrar aí um novo formato para nem necessariamente ter que criar outro lead, porque poderia ter conversas cada mês. Isso não quer dizer que cada mês tem um lead. Precisamos encontrar um formato para que eh a gente consiga meio que lidar com essa fluidez que tem a relação com o cliente, tá? fluidez falo porque não é naso faz um li morre aí depois um mês depois gente tá em contrato, ah como entra em contato cria um li para poder falar com ele e passar dentro da estera isso é somos vítimas do passado. Acho que isto é super relevante desde vista mod tecnologia arquitetura que a gente criou a arquitetura está presa mundo e então precisamos atacar porque isto é relevante porque na medida em que a gente usamos agentes para distribuição iso te aconte acontecer mais e mais e mais. Eu lanço um uma HSM para cliente, cliente me fala uma low, que faço? Isso é um lead ou não é um lead? Não é na boa, mas eu tenho toda a informação do lead anterior que foi criado faz dois meses, começo a coletar informações, sabe? Tipo, tem uma fluidez que a gente não sabe o que que é. Precisamos gerar uma nova convenção interna sobre o que que é isso. Tá bom? Ficou claro aí, Aurélio?  
   
 

### 00:10:00

   
**Aurelio Saraiva:** Sim,  
**Sergio Furio:** Acho que você para mim nesse nesse tema.  
**Aurelio Saraiva:** sim, sim. Tá, tá bem claro para mim,  
**Sergio Furio:** Tá bom. Vai, vai,  
**Marcos Masuchi:** Beleza,  
**Aurelio Saraiva:** tá?  
**Sergio Furio:** Marcos.  
**Marcos Masuchi:** vamos lá. Eu vou passando aqui e por favor mergulhem porque tem muita coisa que eu não tenho profundidade, tá? E eu vou e é legal aqui pra gente, como o Sérgio falou, ganhar contexto também e se educar no tema. Bom, eh, não tá passando aqui. Pera aí que eu tô descobrindo onde eu passo o slide nessa interface nova aqui.  
**Aurelio Saraiva:** setinha pro lado deveria resolver, tá?  
**Marcos Masuchi:** É,  
**Aurelio Saraiva:** Do do teclado,  
**Marcos Masuchi:** mas não tá aparecendo para mim.  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** 7.  
**Thiago Goncalves:** Enter. Põe em modo visualização e aperta enter para ver se ele  
**Marcos Masuchi:** Pera aí,  
**Aurelio Saraiva:** teclado  
**Marcos Masuchi:** é, agora não vejo vocês,  
**Thiago Goncalves:** passa.  
**Marcos Masuchi:** mas tudo bem. Vocês estão me ouvindo?  
**Vinicius Goromar:** Sì.  
**Marcos Masuchi:** Beleza.  
   
 

### 00:10:56

   
**Marcos Masuchi:** Então, ele trouxe aqui sete sete pontos, um pouco de contexto, eh, objetivos. o estado da arte, eu pedi para ele colocar um pouco de benchmark da das empresas, o que que que eles estão fazendo, a parte de arquitetura, ah, PRD, que eu não entendi muito bem porque que ele entrou essa parte aqui. E aí ele traz um pouco de próximos passos aqui, tá? Acho que o mais importante é até o quatro e aí a gente a gente vê se dá tempo de falar do cinco. Eh, então contexto é aquela aquela questão que a gente já viu, né, transicionando de web, mobile AI discovery pr para ent distribution. Então, acho que a gente tá nessa mudança aqui do do AI discovery que que é via chatt para distribuição via agentes, tá? Então aqui eu vou passar rápido. Eh, aí basicamente ele coloca a stack em três camadas e aí tem essa camada adicional que o Ricardo comentou. É, então a primeira camada é documentação. Então o agente ele vai ler acreditas baseado em contexto. Então basicamente toda a nossa documentação, ela precisa de alguma forma aparecer pro agente via arquivos MarkD e tem umas uns temas um pouco mais técnicos aqui. Aí o a outra camada é esse CLI aí. Aqui Auréli, eu queria que você falasse um pouco, tá?  
   
 

### 00:12:03

   
**Marcos Masuchi:** fala da camada de de CLI e ele fala do MCP Server,  
**Thiago Goncalves:** Eu  
**Marcos Masuchi:** que a gente tá falando mais sobre isso. E aí eu acredito que essa que que os protocolos de pagamento eles entrem também aqui como como uma camada ou paralelo ao MCP Server ou dentro do MCP Server também, tá? Os protocolos de pagamento. Mas fala aí, alguém levantou a mão aí?  
**Thiago Goncalves:** eu levantei a mão, mas eu ia falar também de Sialai, eh, aqui até para trazer um pouco mais de contexto até como ele posiciona dentro do artigo que foi  
**Marcos Masuchi:** Ja.  
**Thiago Goncalves:** compartilhado e trazer meu ponto de vista, mas vai lá você primeiro que eu não sei exatamente que você tava conversando  
**Aurelio Saraiva:** É, eu não eu não cheguei.  
**Thiago Goncalves:** comuk.  
**Aurelio Saraiva:** Eh, eu dei uma olhada, por exemplo, no artigo tudo mais ali, né? Mas eh, pelo que eu que eu entendo, o seai, pro nosso contexto, ele é relevante, né? Eh, porque a gente tá falando que o Calá aqui é um caso é por desenvolvedores, né? E e a nossa plataforma não necessariamente precisa de um CLI,  
**Thiago Goncalves:** Ja.  
   
 

### 00:12:58

   
**Aurelio Saraiva:** né? Então, tudo roda na web, tudo roda em servidores web, né? A gente até tem um CLI, mas é muito focado para deploy de aplicação e não necessariamente para fazer uma operação de empréstimo, coisas assim, tá? Eh, então só conceito diferente aqui que eh pro nosso mercado não precisa,  
**Sergio Furio:** que  
**Aurelio Saraiva:** né, pro nosso tipo de produto.  
**Sergio Furio:** expliqu que não quer live gente.  
**Aurelio Saraiva:** Se a são ferramentas de linha de comando, Sérgio, que assim, eu digito no terminal algum comando, né, e ele traduz isso em ações, né, para uma plataforma ou para alguma IPI,  
**Marcos Masuchi:** Ja.  
**Aurelio Saraiva:** né? Então, eh,  
**Sergio Furio:** Imagino que mas  
**Aurelio Saraiva:** ele tá ele tá como ferramenta desenvolver para muito para desenvolvedores, né?  
**Sergio Furio:** imagino que aqui están tentando fazer a metáfora de para que qualquer pessoa,  
**Thiago Goncalves:** Ja.  
**Sergio Furio:** qualquer cliente possa demandar um comando e não necessariamente formato terminal developer para receber aqui um input do da nossa plataforma,  
**Thiago Goncalves:** Вот.  
**Aurelio Saraiva:** Isso.  
**Sergio Furio:** Eu é o chat.  
**Vinicius Goromar:** M.  
**Aurelio Saraiva:** Se for se for como referência,  
   
 

### 00:13:55

   
**Sergio Furio:** É o  
**Aurelio Saraiva:** isso se for como referência,  
**Sergio Furio:** chat.  
**Aurelio Saraiva:** sim. Tá, mas é que hoje o que a gente tem aqui são os MCP, tá? Os MCP é que eles fazem esse eh essa camada,  
**Sergio Furio:** Eu  
**Aurelio Saraiva:** por exemplo, de traduzir paraa gente mandar comando 100% de comando,  
**Sergio Furio:** acho que não me entendeu,  
**Aurelio Saraiva:** tá?  
**Sergio Furio:** eu entendo que se eli no contexto daqui é simplesmente a caixinha que permite que o usuário passa uma pergunta pra gente e essa pergunta que vem da gente é mandada via os MCPs para receber informação e retornar para essa mesma caixinha. Ao que é o conceito do C que están explicando aqui,  
**Aurelio Saraiva:** Não,  
**Thiago Goncalves:** Ja.  
**Aurelio Saraiva:** beleza. É que o é que o texto tá falando ali,  
**Sergio Furio:** Marcos.  
**Aurelio Saraiva:** comando determinístico para para dev, né?  
**Thiago Goncalves:** É, mas deixa,  
**Sergio Furio:** Ah.  
**Thiago Goncalves:** deixa eu,  
**Aurelio Saraiva:** Tá.  
**Thiago Goncalves:** deixa eu só trazer, eu dei uma aprofundada nisso aqui para tentar entender um pouquinho melhor. Eh, acho que deixa eu trazer o contexto, né?  
   
 

### 00:14:45

   
**Thiago Goncalves:** C é só comod line interface, eh, o o significado. Eh, e o que que ele traz aqui é se e MCPs, eles não são concorrentes. Eh, eles podem se complementar em determinados contextos, eh, mas tem propósitos diferentes. O que que ele traz o artigo que foi um ponto lá do do CER é que a CLI, diferente de uma interface web, como é hoje a grande maioria, a Cai ela foi construída lá no início dos anos 70 sem a existência de agentes, mas ela já tá estruturada do ponto de vista de agentes. Então é muito mais fácil você integrar ela com agentes, por exemplo, porque eh o formato de linguagem dela é bem mais fácil de ser operada por um agente, igual o cloud code no final opera. Hoje, se a gente manda ali o cloud eh fazer um uma análise, alguma coisa do tipo, por trás dos panels lá, ele tá operando a Cal da máquina, ele faz as instalações. Você vai até acompanhando que ele vai falando, os comandos que ele tá fazendo.  
**Aurelio Saraiva:** Ora  
**Thiago Goncalves:** Eh, ele coloca isso como uma camada de quem já tem esse tipo de serviço exposto, eh, que para determinados negócios faz muito sentido, tipo a AWS Stripe, tem lá também alguma se disponível e afins, várias empresas têm.  
   
 

### 00:16:13

   
**Thiago Goncalves:** eh a comunicação e a primeira interface com esses agentes, ela fica simplificada, porque o agente ele pode operar a Calai de uma maneira muito mais simplificada do que ele operas APIs para esse tipo de operação. É, mas eu concordo com a visão do Aurélio aqui que na maioria dos casos, dos nossos casos, o MCP já vai ser suficiente, porque por baixo dos panos, tanto da Cali quanto do MCP, tão as aplicações, que é o a base fundamental mais importante nesses casos. Então, se a gente tem a a as nossas aplicações com o nível de autenticação bem estruturado, com e bem organizada, tanto a Cel quanto MCPs, vão ficar muito fáceis de operar eh aquela aplicação. Obviamente que aí para é um pouco diferente, tem que preparar para isso e afins. O caminho via MCP é um caminho muito mais no nosso  
**Marcos Masuchi:** Ô Thaago, mas desculpa te interromper,  
**Thiago Goncalves:** contexto,  
**Marcos Masuchi:** mas mas só mas só explorar uma ideia aqui e ver se faz sentido. Eu entendo que vou fazer um caminho aqui simplificado.  
**Thiago Goncalves:** tá?  
**Marcos Masuchi:** Se a gente a gente pensa, o cliente vai lá, ele procura no chat GPT, ele vai achar acreditas, ele criou um agente, na verdade o agente dele nos achou.  
   
 

### 00:17:29

   
**Marcos Masuchi:** Aí esse agente ele vai ele vai conversar com Acreditas via um protocolo MCP. É um tubo que ele entra na Creditas. E aí eu entendo que se a gente pensa no modelo atual, no paradigma atual de de ah, uma uma pessoa vem, preenche um campo do Ludiforme, preenche o outro campo, a gente pede um endereço, aí ela manda o comprovante de residência, aí esse comprovante de residência entra no MCP, puxa um componente que é documents e vai se conectando. Aí eu concordo, eu consigo ver que o C lá e talvez ele não faça sentido. Mas se você pensar num paradigma diferente entre onde vem um agente que roda um monte de coisa em paralelo e que no futuro talvez queira até montar um produto, ele vai receber um menu e ele vai montar um produto, eu já vejo se é lá talvez mais necessário, aonde o agente vai conseguir de alguma forma interagir com as nossas aplicações para poder dar os comandos que ele quer fazer. Então então em resumo que não sei se tá certo, tá? Tá, eu queria ouvir vocês no no paradigma atual onde é onde é em fases, né, que um ser humano ele vai preenchendo ali de forma em fases. Eu eu realmente concordo que o Celight talvez não fizesse sentido e só no MCP seja necessário, mas o modeloonde você tem um monte de coisa em paralelo, talvez você é lá e faça sentido, entendeu?  
   
 

### 00:18:41

   
**Marcos Masuchi:** que acho que esse é o ponto, esse é um dos pontos do artigo.  
**Aurelio Saraiva:** Uhum. Tá. Eh,  
**Sergio Furio:** Vamos para frente rapidinho, que a gente vai estourar tempo. Tá.  
**Aurelio Saraiva:** tá. Eh, vou responder rapidinho nesse ponto aí. Eh, a gente pode fazer a mesma coisa com o MCP, tá, Massou? Não é uma limitação, tá? Eh, a gente pode fazer várias coisas em paralelo, a gente pode fazer vários comandos. Eh, eh, a gente vai expor, né, comandos, né, pro MCP e ações, né, e aí é eh o agente ele vai operar o MCP de forma igual que operaria uma CLI, tá? Pensa no CLI como se fosse eh é como se fosse mais uma camada de interface pro cliente. Eu posso ter um backoffice, eu posso ter uma uma web, eu posso ter um mobile, eu posso ter uma IPI ou MCP, sabe? É apenas uma interface, né? Então, eh, é igual para todos eles, tá? Depende só o que a gente quer, a gente define o que quer expor.  
   
 

### 00:19:27

   
**Marcos Masuchi:** Você quer falar, Thago? Posso mover  
**Thiago Goncalves:** Acho que acho que o Aurélio falou bem assim,  
**Marcos Masuchi:** aqui?  
**Thiago Goncalves:** na minha visão é um pouco diferente mesmo, mas talvez tenha um caso de uso que eu consiga pensar, mas eu posso explorar ele um pouquinho melhor ali.  
**Marcos Masuchi:** Tá bom. Vou mandar então. Bom, o próximo ele ele passa onde a gente tá hoje. Então ele fala ele ele fala que a gente já tem aqui algumas algumas questões de gateway técnico que eu não não domino. Eh, os MCPs que a gente tá construindo aqui dentro da Air Factory, o agente MD, a gente já tem uns agentes MD aqui. E aí ele trouxe um negócio aqui fora de contexto que é a poque do recupera que a  
**Sergio Furio:** Desculpa aqui os agentes de iso é cada um dos arquivos de contexto dos dos agentes individuais  
**Marcos Masuchi:** gente  
**Sergio Furio:** está falando aqui,  
**Marcos Masuchi:** é,  
**Sergio Furio:** né?  
**Marcos Masuchi:** mas aí ele fez o que que eu fiz aqui, Sérgio? Eu conectei no Gil e no Confluência, falei: "Me traz tudo que a gente tem hoje". Então pode ser que ele esteja trazendo coisas muito granulares fora de contexto.  
**Sergio Furio:** B  
**Marcos Masuchi:** Por exemplo, ele trouxe poca e recupera.  
   
 

### 00:20:21

   
**Sergio Furio:** troch  
**Marcos Masuchi:** Isso é meio fora de contexto. A gente MD, eu acredito que a gente esteja construindo agora esses arquivos Mark. Fala, fala aí.  
**Thiago Goncalves:** É bem rápido. Os agentes MDS são os arquivos de contextos dentro dos nossos projetos lá no GitHub, por exemplo, dentro do nosso projeto de de aplicação, que eu quero dar contexto para esses agentes. Então, os agentes, eles leem esse esse contexto. Imagina que eu tenho um projeto que eu quero expor uma aplicação.  
**Sergio Furio:** Desculpa, vamos para frente. Conheço que um arquiv estava só perguntando se isso é um estándar que a gente tem para todos os agentes que todos están comendo de ou se tem aqui estamos falando de Mardown para cada um dos agentes entendo que é o segundo e aqui simplesmente pegou um exemplo específico, mas vamos  
**Marcos Masuchi:** Sim. Bom, indo paraa frente aqui, eh, diz que a gente não tem um MCP server público externo. Eu eu eu acho que a gente tá construindo isso aí. Uma camada que eu achei importante, é a camada de autenticação, que é um fluxo de autenticação, que é esse segundo bullet em preto aqui. Esse eu achei achei interessante também. Esse ponto não entendi muito bem.  
   
 

### 00:21:24

   
**Marcos Masuchi:** Tela de consentimento granular, acho que é para dar consentimento pro cliente, pro cliente consentir com o agente dele navegas. E um outro, uma camada de auditoria. Sei se vocês querem comentar rapidamente alguns aqui.  
**Thiago Goncalves:** Posso comentar só sobre o ALF, que é um ponto que a gente já tá discutindo, a gente vai entrar um pouquinho mais detalhe, muito provavelmente na na MFL na segunda-feira de AI. Eh, esse é um passo, um passo fundamental, principalmente se a gente quiser ter algum tipo de MCP público, eh, que vai conectar com com o externo. A gente precisa aumentar a nossa granularidade de permissionamento dentro de uma aplicação. Hoje, quando a gente dá uma permissão específica para uma aplicação, a gente dá permissão para que ela acesse tudo que a gente tem lá, todas as funcionalidades daquela aplicação. Eh, e na verdade a gente quer controlar isso de uma maneira muito mais granular. Aqui tem um passo, um passo importante também para cadar.  
**Sergio Furio:** sobre sobre o negócio de da tela de consenturarta, não sei se está referendo a a que acontece, não? alguma alguns dos agentes que están sendo feitos e a e está tomando controle de navegador, por exemplo, e a e aqui se aqui estava falado, ó, imagina que um cliente não tem autorização feita com Open Finance com a gente, como acontece, mas ele topa em fazer o login no banco dele através da gente.  
   
 

### 00:22:45

   
**Sergio Furio:** Então ele tem que dar aí um aceite no WhatsApp para você depois tomar controle. Então tem todo esse tipo de coisas que provavelmente eh ainda está começando,  
**Marcos Masuchi:** Sim,  
**Sergio Furio:** não  
**Marcos Masuchi:** sim. Posso mover aqui?  
**Sergio Furio:** sei.  
**Marcos Masuchi:** Eh, caramba, travou aqui. Aí ele traz uma página de objetivos, né? O que a gente a gente quer construir. Então, publicar no MCP Server P. Não tá aí não. Pera aí que tá ah,  
**Sergio Furio:** A gente não está vendo.  
**Thiago Goncalves:** saiu aqui.  
**Sergio Furio:** Yeah.  
**Marcos Masuchi:** tá enrolado esse negócio. Bom, o que queremos construir? Então, publicar MCP server público, aquisição de de ponta a ponta, esse lance da autorização e auditoria. Então, ele repetiu o slide anterior aqui. A, estado da arte. Acho que esse é interessante eh a gente dar uma dar uma passada aqui. Então, no fundo, ele ele falou sobre a Stripe, né, que tem que tem um protocolo de e-commerce aqui, Stripe mais open AI. Eles lançaram isso em setembro de 25. É, então é GPT, mas eu não sei o que é esse SPT aqui.  
   
 

### 00:24:00

   
**Marcos Masuchi:** Eh, aí falou da Shopify, um store front da Shopify, que tem o IPA MCP nativo. Falo do PayPal também com MCP, falo da Amazon que tem um agente proprietário, né? Amazon tá tá bloqueando agentes externos. Clarna também falando sobre sobre protocolo de de agentes, Visa, Visa e Master, né, com os protocolos de pagamento estão surgindo, griefing, que é banco, MCP e Booking Expedia com MCP também. Então, exemplos aqui de de empresas, tá? Alguém quer comentar alguma coisa? Senão eu passo pro próximo aí. Eh, aí ele diz sobre um padrão que que emergiu em 2026.  
**Sergio Furio:** Vou fazer uma pergunta aqui olhando para eh para este tema das melhores práticas. E qual é a situação que a gente tem hoje sobre a qual se pode  
**Marcos Masuchi:** Fala,  
**Sergio Furio:** construir para chegar aondde a gente queira chegar, independentemente onde seja o ponto de partida o MSP e e a partir de a gente tem que ir construindo para abrir esse MSP a agentes de terceiros ou ou qual é o jeito de de de pensar e que não queria meio que demorar muito em ter essa conversa para entender qual seria o Roma.  
**Thiago Goncalves:** É, eu posso trazer minha visão aqui, mas acho que o caminho mais simples eh é via MCPs e a gente entendendo qual etapa da jornada, por exemplo, a gente quer testar externamente com MCT externo, eh porque não necessariamente a gente quer abrir toda todas as nossas aplicações e afs para terem MCPs externos, né?  
   
 

### 00:25:43

   
**Thiago Goncalves:** Então eu acho que esse é o caminho mais fácil. o que a Master e essas grandes empresas estão fazendo, elas estão desenvolvendo protocolos específicos para aquele tipo de serviço. Eh, o que não faz sentido, na minha percepção aqui no nosso contexto, a não ser que a gente entenda que faria todo sentido ter um protocolo específico para financiamento, eh, ou algo do tipo. E aí seria a criação de um protocolo para isso. Então, o nosso seria a exposição do do das nossas aplicações via MCP.  
**Aurelio Saraiva:** É, e eu vejo que a gente tem que pegar um use case, tá, Sérgio? Assim, se a gente quer começar a captar lead via chat GPT, por exemplo, né? Eh, é colocar esse esse case e começar a trabalhar e expor, né? até um certo limite e começar a colocar na rua, né? Aí sim, aí a gente vai trabalhando nessas nessas dificuldades que a gente tá tendo aqui,  
**Thiago Goncalves:** Ah.  
**Aurelio Saraiva:** sabe? Autenticação, exposição, né? Aí meio que uma consequência,  
**Marcos Masuchi:** Então, eu ten eu tenho eu tenho uma dúvida que Aurélio, o que o o que a gente teria que fazer de ajuste,  
   
 

### 00:26:40

   
**Aurelio Saraiva:** né?  
**Marcos Masuchi:** por exemplo, para desembolsar o dinheiro pro cliente ou se com esses blocos que a gente mencionou agora, a gente vai est coberto com  
**Aurelio Saraiva:** É, é porque não, não, acho que assim,  
**Marcos Masuchi:** isso?  
**Aurelio Saraiva:** não é que a gente vai tá coberto com todo, né? Eu acho que a gente tem que começar e expor, sabe? E se a gente começar a olhar pro final da jornada, a gente tá aumentando muita complexidade, porque eu tenho muita coisa, sendo que eu não tô fazendo o básico no começo da jornada, então eu tenho que começar a pegar o us case básico, como ser comentou no começo, eu preciso começar a expor, né? Eu preciso começar a capturar lead, eu preciso começar a entrar lead no básico ali assim na na estrutura, né? Para depois eu pensar no desembolso. É uma é uma mascadinha, a gente vai evoluindo com o tempo, né? Mas a gente tá fazendo básico,  
**Sergio Furio:** Estou alinhado.  
**Aurelio Saraiva:** né?  
**Sergio Furio:** Estou alinhado. Porque se a pensa aí na complexidade de fazer todo o processo inteiro, ainda está só começando a jornada com autoequity e demais, então parece que o mais razoável seria eh a capturar informação de cliente, passar cotação, chegar a fazer uma pré-qualificação de um ní e a esse poderia ser um user case.  
   
 

### 00:27:44

   
**Sergio Furio:** E e e depois outro comentário que ia fazer é h al pensar nos grandes e parceiros potenciais, Open, Gemina e Cloud, etc. e a checar aí se no mercado tem alguém que esteja desenvolvendo agentes para montar os marketplaces 2.0. Imagine, não o conceito da Franky, não se Franky é um marketplace que se pluga em plataformas de crédito para que os assessores eh consigam gerar links, gerar negócio e receber aí um CAT, não? alguém que não seja a a própria eh Franklin, inclusive e h e a alguém pode ser que já esteja com essa pegada de p\*\*\*,  
**Thiago Goncalves:** Ja.  
**Sergio Furio:** vou montar agentes para ir a fazer simulações nos diferentes fornecedores de crédito, e a então deberíamos encontrar isso. Por isso aí o papel do Renato também é  
**Thiago Goncalves:** Ah,  
**Sergio Furio:** relevante.  
**Thiago Goncalves:** eu ia comentar que esse é um use case que eu acho interessante, que é um use case para parceiras VCC. Então aqui pode ter algum caminho interessante também de teste,  
**Sergio Furio:** Hum.  
**Thiago Goncalves:** que inclusive faz mais coisa talvez do que na etapa da captura, para fazer simulações e afins. Acho que B2B pode ser um BB não, parcerias pode ser um caminho interessante.  
   
 

### 00:29:02

   
**Sergio Furio:** Tem tem um tema aí que que que eu acho que a gente se tem que provocar, não? É a, de novo, multicanalidade, que senão parece que a gente está, OK? Vamos a falar de gente e a gente de repente fala só de gente que esquecemos que temos todo um resto de coisas acontecendo. E o ideal seria que a gente consideasse a gente com um novo canal que aparece por aqui, bem poderoso, porque permite permite personalização, customização, etc., mas é simplesmente mais um canal. Então, se hoje eu tenho um parceiro que eu crio um dashboard e esse dashboard ele loga, tem autenticação e exponho informações do cliente para ele ou permite que ele dentro de uma plataforma de parceiro ele logue e h registro um lead, mostra depois a préqualificação para ele. Esse mesmo framework tem que ser registrado dentro da gente. Não faz sentido ter dois processos diferentes. Deveria ser só um. Isso o que nos força é que a gente repense a metodologia de gestão desses parceiros. E de novo, quem são nossos parceiros?  
**Vinicius Goromar:** M.  
**Sergio Furio:** é um marketplace como Serasa é um parceiro direto, é um opin todo esse tipo de perfil de gente, ele tem podem ter acesso a uma plataforma de parceiros com autenticação trará ou a um agente e a onde ele simplesmente e a vai estar lançando perguntas para a gente, nãoé?  
   
 

### 00:30:37

   
**Sergio Furio:** Quase que também uma forma de pensar poderia ser produtizar o agente do parceiro até para meio que formar parte da solução. Ó, aqui tem o teu dashboard e aqui tem uma solução agêntica para você para criar nosso próprio cliente, não? Não só a gente abrir o MCP para que terceiros usem, senão a gente criar esse terceiro, essa solução para o terceiro para que seja usada e usar isso como user casase. Então imagina o legal, não? Aí o Renato ele vai para um parceiro e fala: "Oh, e aqui tem eh um agente que você vai usar. Obviamente esse agente que lhe vai usar vai usar como?" Provavelmente desde dentro da plataforma de parceiros. user case um você pluga o agente na plataforma de parceiros, abre uma chatinho e ele vai lançando e a pergunta como está a minha proposta e do CPF XPTO ele pode buscar essa informação por via dos dashboards ou ele pode fazer que o agente bata contra base e demis então o que acredito que a gente não deveria pensar isto é como algo que adicional não relacionado com o que a gente já tem, senão que se tem que integrar E direcionalmente aqui vem a conversa, Thago de de P e de como a gente mostra informação que se junta aqui também. Hoje em dia ten um parceiro, tenho que desenvolver um t para o parceiro.  
   
 

### 00:32:02

   
**Sergio Furio:** E o parceiro me pede, não, agora quero que me faça isto, preciso de um filtro, preciso de algumas coisas, não? E a isso, qual é a ferramenta que a gente usa, quanto que os agentes nos permitem também fazer uso de ferramenta, etc. Bom, fale muita coisa, mas de novo, isto tem que estar em uma página para que a gente garanta que que a gente martela este e a este conhecimento. A gente está falando em vários foros sobre isto e não e me parece que cada conversa tem que reinventar a roda e começar a falar não e como abro este MCP? Bom, como estou abrindo hoje para os parceiros essa informação interna? Como estou fazendo? Se hoje eu tenho unos protocolos de segurança e agora vou criar outros protocolos de segurança, o normal seria que tivesse uma coerência entre os dois protocolos de segurança, senão porque eu vou estar muito protegido com a gente e desprotegido e com a e com a ferramenta de parceiro. Vai bom, estão todos com a mão levantada, então vamos fazer rapidinho e um minuto cada  
**Vinicius Goromar:** Tá bom.  
**Sergio Furio:** um.  
**Vinicius Goromar:** Eh, eu queria e muito pegar um gancho assim do que você falou, Sérgio, e eu concordo bastante. Eu acho que aqui a gente tá querendo meio que uma terceira via.  
   
 

### 00:33:10

   
**Vinicius Goromar:** A gente tem um B2C, B2B e aqui a gente tá criando um way toa. E e pelo menos é o que eu tenho visto dentro do dos cases, sei lá, da Visa, da Master, etc., que é um fluxo, é uma coisa que é bastante diferente do do modelo tradicional ali de execução, só que ele coloca aquela complexidade que a gente falou no começo, que é car, o que que é venda, o que que é marketing, aquisição. E aí isso obriga realmente a gente repensar no fluxo dessa coisa toda e criar um modelo que seja mais mais híbrido, porque a zona sinzenta dele é é bastante grande assim e ele tem evoluído de uma maneira bastante rápida aqui.  
**Marcos Masuchi:** Vaiча.  
**Thiago Goncalves:** Ah, achei que era você primeiro. Você é eu ia pegar esse gancho do de parcerias ali, né? Porque eu e o J, a gente tava conversando semana passada que eu tô ajudando ele a construir um agente que ele que ele tá construindo lá. E a gente tava falando sobre casar essas frentes. Primeiro a gente tava indo numa linha, certo? Tipo, ah, se agora eu vou conseguir fazer isso via gente, eu não preciso ter isso no portal do parceiro.  
   
 

### 00:34:18

   
**Thiago Goncalves:** Aí a gente mudou acionar e falou: "Não, eu preciso conseguir fazer as mesmas coisas e reaproveitar isso dentro do portal de parceira. Essas coisas têm que tem que se casar". Eh, eu acho que que que você tem razão de que a gente precisa colocar isso dentro do documentar isso e colocar isso como uma prática de desenvolvimento de produto nosso mesmo, que é, eu preciso pensar isso do ponto de vista de multicanalidade, preciso pensar sempre com o agente e aproveitar o que a gente tá construindo e não eh construir do zero. Aqui acho que só trazendo o ponto do dessa experiência com o J aqui que a gente tava pensando num caminho bem diferente, depois a gente pivotou.  
**Aurelio Saraiva:** Eh, bom Eh,  
**Sergio Furio:** Ал.  
**Aurelio Saraiva:** e pegar esse gajo também do do B2B, tá? É assim, eh, você comentou da gente, ah, eh, é o mesmo sistema de permissionamento, mesmo modelo de escalonamento aí para para interno e para pros parceiros, né? Eh,  
**Sergio Furio:** Homéo.  
**Aurelio Saraiva:** hoje a gente tem um problema bem Oi,  
**Sergio Furio:** Aurélio, desculpa iso só o meu o meu ponto era homogeneizar o que não faz. Acho que o meu ponto era, eu não sei se é bom o que tenho hoje,  
   
 

### 00:35:15

   
**Aurelio Saraiva:** Угуm.  
**Sergio Furio:** se é bom o que a gente quer criar, se é um híbrido se tem que ser diferentes, mas a para mim o meu ponto é que deveria ser homogéneo, se podíamos estar falando a mesma tipo de língua, sabe? Non pode ser que não seja 43 camas de segurança, tá ta para a mesma coisa e para o outro não. Tudo aqui super tranquilo. Isto me acontece também, aliás no telefone, tá? Se um cliente liga para a gente os mecanismos de segurança de controle são extremadamente baixos. E lembremos que agora a ligação de telefone pode ser feita por agentes, portanto é escalável essas ligações de cliente. Então a gente deveria ter protocolos de segurança que sejam coerentes.  
**Aurelio Saraiva:** Uhum.  
**Sergio Furio:** Acho que coerente a palavra, sean coherentes entre os diferentes canais. Vai abra  
**Aurelio Saraiva:** Isso não, não. E na verdade eu eu pedi a palavra justamente para explicar esse ponto,  
**Sergio Furio:** ali.  
**Aurelio Saraiva:** tá? Que a gente não tem coerência hoje, tá, Sérgio? Hoje a gente tem soluções distintas, tá? A solução de B2B é distinta de da solução de originação interna nossa,  
   
 

### 00:36:11

   
**Sergio Furio:** Perfecto.  
**Aurelio Saraiva:** né? Então ela se ela se conecta e tudo depende do desenvolvimento, tá? Então assim, a gente precisa eh trabalhar num processo de segurança. Aí os alunos tá liderando essa frente aí de criar essa padronização aí multicanalidade aí com missionamento já, né? comentar esse ponto.  
**Marcos Masuchi:** Pode mover aqui. Eh,  
**Sergio Furio:** Po, pode, pode mais de aquí depois temos um toda,  
**Marcos Masuchi:** a  
**Sergio Furio:** que depois aí meio que facemos un pouco de resumo aí para para garantir que na descrição se capture aí a a lógica. Tá, mas vai  
**Marcos Masuchi:** não, beleza. O anterior eu passei porque a gente a gente discutiu aí.  
**Sergio Furio:** marcos.  
**Marcos Masuchi:** Esse ele faz um mapeamento sobre qual o nosso estado atual versus o estado da arte. aqui. Então, descoberta, nosso gap é alto, a gente tem o site HTML, o aplicativo landing pages e a gente não tem ainda hoje o MCP conectado para fora. Então, beleza, a gente sabia sobre isso. A autenticação, mesma coisa. Ele fala que a gente tem JWT password les humano, que eu não sei se tá se tá real ou não, e a gente deveria ter essa camada de autenticação para fora.  
   
 

### 00:37:18

   
**Marcos Masuchi:** Eh, consente granular a gente também não tem, concordamos com isso. A gente deveria ter um padrão tipo open finance para dar como exemplo. Superfície de Tools, a gente não tem MCP público. Eh, e aí deveria ter um MCP.  
**Sergio Furio:** Оп.  
**Marcos Masuchi:** Acho que se repetiu um pouco com o começo. Auditoria, mesma coisa, é médio. A gente tem logs de humanos. E sendo que a gente deveria ter logs de agentes. E aí tokens guardar rails, a gente tem e JWT. E a gente deveria ter agentic tokens. E esses últimos aqui eu não tenho mínima ideia aqui do que seja isso. Na gateway cong e a WS. A gente deveria ter rotas aqui também, mas o gap é baixo, pelo menos desses dois últimos aqui. E conta a identificação a gente a gente tem também aqui, segundo essa análise, tá? Então é é um pouco do que a gente já falou, eu vou vou passar pro próximo, tá bom? Acho que esse aqui não precisamos comentar. Eh, aí ele fala um pouco de de arquitetura. Acho que tá se repetindo um pouco sobre o que a gente falou. Ele só fala dessa multiroll session que que é o diferente aqui do que do que apareceu.  
   
 

### 00:38:29

   
**Marcos Masuchi:** O registro dos agentes também, um catálogo. Eh, mas acho que não acrescenta muito em relação ao que a gente falou nos anteriores. Eh, o fluxo fim a fim que a gente já falou. Então, a gente descobre, autentica, tem o consentimento do cliente, geração ali, que é aquisição e auditoria. Ah, e aí, como a gente compra um produto, né? Eu fiz essa pergunta específica. Eh, então ele descobre o produto num catálogo via MCP, aí ele simula e parametriza. Aí vai ter o consentimento. Então, antes de contratar, a pessoa tá, a pessoa tá autorizando o agente a contratar eh em na representando a pessoa e aí uma execução com auditoria. Acho que é é o ponto da da transação em si ali. Então ele deu um exemplo concreto. Então preciso de  
**Sergio Furio:** Marco, Marcos, acho que para nós de novo, voltando aí para o ponto,  
**Marcos Masuchi:** 80.6.  
**Sergio Furio:** eh hoje em dia, quando eu estou aqui meio que montando os meus agentes com con cloud ou com Perplexity, eu lanço, eles trabalham e eles pegam autorizações intermediárias. me deixa que eu faça isto,  
**Marcos Masuchi:** M.  
**Sergio Furio:** posso tomar o controle do seu navegador, eh, posso entrar aqui, posso escrever no seu notion?  
   
 

### 00:39:43

   
**Sergio Furio:** Tem um monte de pequenas tarefinhas que a gente ainda hoje preferimos ter controle, tá? E a quando eu estou fazendo uma transação em um e-commerce, você encontra o produto e faz uma avaliação e pronto, compre. No nosso caso é outra coisa. Aqui tem uma uma frase que fala o a gente não cria o produto e mais ou menos no nosso contexto o a gente passa a ser parte da criação do produto. Hoje em dia, a criação de produto, a manufatura, que eu chamai às vezes, é um processo e a que junta a nosso time com o cliente para juntos criar essa essa transação. Agora passa a ser uma gente que está dentro da processo de fabricação. Me parece que tenho vários consentimentos que vão acontecendo ao longo do processo e que está tudo bem. Me parece que é a que a gente deveria pirar, não?  
**Thiago Goncalves:** Não, não.  
**Sergio Furio:** Tchau.  
**Thiago Goncalves:** Mas o que você quiser, eu ia mudar de assunto e é mais são próximas Ok.  
**Marcos Masuchi:** Perfeito. Concordo. Eu só ia ler o exemplo que ele passa aqui. Então, preciso de 80.000.  
**Sergio Furio:** Temos 5 minutos e temos 5 minutos e preciso de três para fechar aí algunas  
   
 

### 00:40:55

   
**Marcos Masuchi:** Ah,  
**Sergio Furio:** coisas.  
**Marcos Masuchi:** vamos passar então no, eu acho que fechou basicamente. Então, ele fala das lacunas que a gente tem, que a gente já viu. E essa parte eu acho que não é muito,  
**Sergio Furio:** Boa maravilha.  
**Marcos Masuchi:** não é muito importante não. Vamos tirar  
**Sergio Furio:** Beleza, beleza. Marcos aí um pouco de sensação.  
**Marcos Masuchi:** aqui.  
**Sergio Furio:** A gente começou a casa pelo telhado e a que falar sobre o como antes de falar sobre o que, tá? Então sempre a gente melhor falar do que a bom, sempre é o porquê, porque se a gente não vai isto, a gente vai morrer. Daqui a 2 anos, isto vai ser como o mundo opera. E então, por tanto, nós temos que mexer rápido. É o porquê. O que que a gente tem que fazer e o que temos que definir un pouco melhor, que me parece que no mínimo para mim não está claro. Precisamos algumas páginas, um mini deck que explique qual é o novo paradigma e como qual é o nosso entendimento sobre ele. Mas paradigma de experiência para falar sobre o que qual é o output que a gente quer entregar, tá? E uma vez tenamos claro qual é o output, a gente já se preocupado como a gente vai viabilizar esse esse esse output.  
   
 

### 00:41:51

   
**Sergio Furio:** Tá bom? Então, se se tento aí resumir aí um pouco de tudos que ficaram para mim para eh que que ficaram por aqui, tá na minha na minha cabeça. Eh, primeiro escopo de trabalho, não? Eh, escopo de trabalho é abrir nossa plataforma para que agentes terceiros sejam capazes de operar ela com um determinado grau de permissionamento, autoridade, etc., autenticação, etc. Então, iso é o perímetro do que estamos tentando fazer. Estamos tentando abrir a plataforma para agentes terceiros. Aí tem um subll. Estou dando aqui instruções aqui para o para a transcrição, eh, para que garantamos que está tudos claros. Eh, e aí tem um subllet sobre isto que é e a tem que ter coerência entre essa nova jornada agêntica e as jornadas existentes que não van a ficar do jeito que estão, senão que tem que se adequar esse novo mundo, tá bom? Então, se hoje tenho uma plataforma de um parceiro terceiro que vai passar a usar agentes, tem que ter uma coerência entre essa experiência do agente e a experiência que ele tem hoje na plataforma de parceiro, não dá para ter duas coisas completamente diferentes. Tito isso, tem uma provocação que seria daqui a 3 anos, como seria essa relação que temos com parceiros e terceiros, tá?  
   
 

### 00:43:09

   
**Sergio Furio:** Esos terceiros, aliás, tem terceiros cadastrados, que chamamos parceiros, e tem terceiros não cadastrados, que aí obviamente tem graus de eh de h de permissionamento diferente. Eu posso liberar a minha plataforma para o mundo sem ter nenhum tipo de eh a de validação, mas obviamente ele vai poder fazer muito pouco. No momento em que quero que faça algo ou que quero permitir que faça algo, vou ter que fazer uma validação desse parceiro, cadastramento, todo esse tipo de todo esse tipo de coisas, não? E um subcase de isso é o cliente diretamente para poder testar tanto um quanto o outro, que basicamente os dois casos são um parceiro e a entrando na nossa plataforma em nome entre aspas, de uma agência ou um de em nome de um cliente e ou um cliente entrando em nome próprio para fazer essa coisa acontecer. e algumas coisas que a gente falou, não? Uma, tentar criar nós mesmos esse agente, um agente externo que vai falar com nós mesmos. A gente inclusive isto falamos sobre isto faz seis meses, ainda não vi esse agente criado, tá? Mas essa provocação a gente fez. Ao em vez de esperar a que o mundo crie agentes para falar com acreditas, criemos nossos agentes clientes para assim a gente poder entender como vai voar essa eh esse mundo, não?  
   
 

### 00:44:42

   
**Sergio Furio:** Então criemos nosso agente cliente, tá? E a que nos faça os pedidos contra a plataforma, que é um primeiro agente que vai ser nosso cliente. Beleza? Aí depois tem um segundo, uma segunda derivada que é criemos uma agência para nossos parceiros. Mesma lógica aí só que para os nossos parceiros para dar o permissionamento a essa gente, terceiro ponto, me parece que o normal seria que isso acontecesse dentro da própria plataforma de parceiro. Por quê? porque já tem autenticação feita. Então assim meio que já não me tenho que preocupar tanto de isso. E o que se que me que preocupar é desde o agente para a gente, mas não a entrada no agente. Se eu tenho controlado a entrada no agente, sei quem está operando ele, tá bom? Então só para e a gente meio que cogitar por aí, né? Aí depois o quarto ponto diria que a gente tem que realmente visualizar como vai evoluir essa plataforma para futuro la de parceiros. que não será como a que é hoje. Então isso nos pode levar a gente atacar o projeto de plataforma de parcerias com um olhar completamente diferente. Sim, essa plataforma de parcerias pode ser que tenha dentro exemplos. Vou dar exemplos de funcionalidades.  
   
 

### 00:46:01

   
**Sergio Furio:** Dashbors personalizados para o parceiro. Um, dois, um sistema de xchi que permita fazer preguntas por parte do parceiro para nós. Três, um agente de cliente que é ativado por parte do parceiro para ser entregue ao cliente. Sacaram isso? Eu sou um parceiro, encontro um cliente, entrego, mando um WhatsApp com uma agente para o cliente, para o cliente interagir com a gente diretamente. Entenderam? Então é importante que tudo isso a gente mape num documento para entender esse novo paradigma que estamos tentando criar. E aqui de novo estamos atacando dois coisas ao mesmo tempo, o B to B toc e o B to C. O Vin estava falando aqui de atuar. Para mim o atuar não é mais do que uma mudança do tipo de de forma de trabalho entre o B2C e o B2, desculpa, entre o nós contra o si e o B to B to C, tá? São dois formatos de eh relacionamento com eles. Alguma coisa que eu esqueci aquí de falar e isto é o que não? E então o como aí acho que é um traballo que o Marcos, Aurélio e Cho, vocês t que traballar aí juntos para ver qual são os paradigmas que queremos implementar, as soluções, etcétera.  
   
 

### 00:47:24

   
**Marcos Masuchi:** Fechado. Ô Sérgio, você encaminha pra gente esse essa transcrição do motion também?  
**Sergio Furio:** S mando por aqui para você, tá?  
**Marcos Masuchi:** Tá bom.  
**Sergio Furio:** Tem um tem um slim aberto entre nós ou não?  
**Marcos Masuchi:** Não abrir um Vamos abrir um canal sobre  
**Sergio Furio:** Cria, abra um canal. Eh, será que você testa criar um canal em aberto?  
**Marcos Masuchi:** isso.  
**Sergio Furio:** Está com medo? Está com medo. Eh, vamos a criar um canal em aberto. E então somos nós cinco, o Forcano e o Renato, tá?  
**Marcos Masuchi:** Perfeito. Vou criar um canal, a gente vai trocando lá.  
**Sergio Furio:** ag  
**Marcos Masuchi:** Perfeito.  
**Sergio Furio:** proeto agentes de sales project ages abra ไปชบ  
**Thiago Goncalves:** É,  
**Marcos Masuchi:** Abraço. Valeu, pessoal.  
**Thiago Goncalves:** tirar uma dúvida aqui se a gente tá indo para essa visão mesmo de a gente priorizar primeiro  
**Sergio Furio:** ไป  
**Thiago Goncalves:** agentes para para parceiros. Eh, e menos um foco de tentar alguma parceria com Open Aa e criar um agente para cliente final do  
**Sergio Furio:** no definitivamente temos que estar todos os dias batendo lá com negócio de opini para a gente  
**Thiago Goncalves:** tipo.  
   
 

### 00:48:32

   
**Sergio Furio:** fazer temos que estar todos os dias batendo lá com G para gente fazer que o que acontece com isso é que com processos longos que tem fila de espera que quando você cria solução já tá  
**Thiago Goncalves:** Mhm.  
**Sergio Furio:** todo mundo aí esperando e tá um processo de cadastramento e tá tá tá tá então meio que só a gente não tentar simplesmente ficar travados em não desenvolver nada porque estamos esperando a que aconteça alguma coisa em siliconale, entendeu? Mas eh a gente tem que ir atacando isso. Então quem é o dono de isso? E o meu entendimento que o dono é o Vini, tá? E que a gente tem que fortalecer esse relacionamento com Open A, com Antropic e com Google. para garantir que qualquer iniciativa que tenha por aí trará a gente esteja dentro, tá bom? Aí do nosso lado de todos os que estamos por aqui envolvidos em relações com PNA, com anelando para ajudar aí o Vini, tá? Mas o Vini é que tem que tem que liderar esse esse negócio aí porque geração de demanda, tá? Ficou claro  
**Thiago Goncalves:** Ficou claro  
**Sergio Furio:** maravilora.  
**Vinicius Goromar:** Beleza.  
**Aurelio Saraiva:** Ciao.  
**Marcos Masuchi:** Tchau. Ah.  
**Vinicius Goromar:** Co?  
   
 

### A transcrição foi encerrada após 00:49:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr