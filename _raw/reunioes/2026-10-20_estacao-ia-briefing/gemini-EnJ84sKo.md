# **ð Observações**  

 out. 20, 2026

## **Estação IA briefing**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Estação IA briefing](https://calendar.google.com/calendar/event?eid=Nmk1OWNuYm5lOWUxNzBpNm1iYnFmaHBrZmggbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?usp=drive_web&tab=t.f7ah561pvan9) 

  
  

### **Resumo**

Reunião geral planejada com foco em agentes autônomos e protótipos de desenvolvimento.  
  
**Alinhamento da Reunião Geral**  
Pauta detalhada para reunião geral abordando entregas de setembro e previsões de outubro.  
  
**Contexto e Protótipo de Agente**  
Discussão sobre o cenário de agentes autônomos e demonstração do protótipo desenvolvido localmente.  
  
**Recalibragem de Agentes**  
Necessidade de recalibrar a definição de agentes e implementar observabilidade adequada.

  
  

### **Decisões**

## **Alinhada**

  - **Reformulação de pergunta sobre delegação para agentes** A equipe alinhou que a pergunta sobre decisões que nunca devem ser delegadas a agentes será ajustada para refletir o cenário atual em vez de usar termos absolutos.
  - **Classificação estrutural de agentes e declaração obrigatória** Ficou acordado estabelecer uma classificação estrutural entre ferramentas de uso pessoal e agentes autônomos, exigindo a declaração obrigatória do agente para quem utilizar o LightLLM.

  
  

### **Próximas etapas**

  - \[Marcos Masuchi\] Ajustar Apresentação IA: Fazer ajustes na apresentação sobre IA com base no PDF enviado por Aurelio. Marcos precisa integrar os detalhes técnicos fornecidos por Aurelio no material que será apresentado.
  - \[Marcos Masuchi\] Verificar Custo de Tokens: Consultar Thiago e Alexandre sobre o custo de tokens no uso da API de agentes. O objetivo é verificar o consumo real de recursos para o agente em desenvolvimento.
  - \[The group\] Classificar Agentes: Criar um sistema de classificação para agentes Creditas. O objetivo é diferenciar agentes autônomos de ferramentas de uso pessoal e estabelecer métricas claras.

  
  

### **Detalhes**

**Alinhamento da Apresentação e Agenda da Reunião Geral**: Marcos Masuchi e Aurélio Saraiva alinham os detalhes da próxima reunião geral da Creditas, agendada para amanhã às 11 horas (horário do Brasil) ([00:00:06](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.pzvr5ry5nd2)). Marcos Masuchi destaca que o evento costuma atrair entre 200 e 300 participantes, com alta representatividade percentual do time de Prodtec. Marcos Masuchi atua como host do ritual e convida Aurélio Saraiva para atuar como co-host ([00:01:23](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.x96pa4bkx8x)). A pauta planejada inclui uma abertura rápida com o propósito da reunião, um panorama das entregas de setembro e previsões para outubro, o case mensal do "zelador" apresentado por Aurélio Saraiva, e uma sessão de Q\&A ([00:02:40](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.q87dn5a9y9ut)).

-----

**Contexto de Mercado e Quantidade de Agentes em Produção**: Marcos Masuchi propõe contextualizar a explosão de agentes pessoais no mercado externo (como Multi e Winston) para introduzir o cenário interno da Creditas ([00:03:38](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.wyqi9eu484hk)). É apontado que a Creditas possui atualmente cerca de 80 agentes em produção voltados para tarefas com clientes ou desenvolvimento de software interno ([00:04:44](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.dhkfqc57zokn)). A discussão aborda como a empresa e o mercado estão se preparando para um cenário onde os clientes delegam cada vez mais tarefas para agentes autônomos ([00:03:38](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.wyqi9eu484hk)).

-----

**Roteiro do Q\&A - Ceticismo Tecnológico e Decisões Delegáveis**: Marcos Masuchi e Aurélio Saraiva revisam as perguntas do Q\&A da apresentação, analisando o ceticismo em relação a novas tecnologias e comparando-o com a desconfiança inicial na compra online pela internet ([00:07:18](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.4ag40oxkjf3l)). Sobre a questão de quais decisões nunca devem ser delegadas a um agente, Aurélio Saraiva argumenta que a palavra "nunca" é muito forte devido à rápida evolução tecnológica em um horizonte de um ano, concordando em definir apenas o que não é delegável no cenário atual ([00:07:59](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.mqf2ice8qv2w)). Outros tópicos do Q\&A incluem a estratégia de "build or buy" (citando o uso da Eleven Labs para voz) e códigos gerados sem revisão humana ([00:09:31](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.in0ybj6xv2oz)).

-----

**Habilidades do Futuro e Taxas de Aprendizado**: Com base em uma pesquisa realizada pelo bot Grock, Marcos Masuchi e Aurélio Saraiva discutem as habilidades do futuro, destacando a velocidade de desaprender ("learning rates") como um fator crucial priorizado por empresas como Google e Nubank ([00:10:29](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.cot9djvwab6y)). Aurélio Saraiva aponta que as habilidades passadas moldam vieses e restrições de raciocínio, tornando o ato de desaprender a parte mais dolorosa e necessária para o desenvolvimento ([00:11:25](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.ocidyf7st0lr)).

-----

**Ajustes Finais e Compartilhamento de Material Técnico**: Aurélio Saraiva envia para Marcos Masuchi um PDF com sua apresentação técnica contendo cerca de 600 detalhes para servir de insumo. Marcos Masuchi compromete-se a pedir para Color ajustar os slides da apresentação principal com base no material fornecido por Aurélio Saraiva e enviar o resultado atualizado até o final do dia ([00:13:12](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.rqljk16kfba)).

-----

**Demonstração do Protótipo do Agente Desenvolvedor ("Filho do Zelador")**: Marcos Masuchi demonstra o seu protótipo em desenvolvimento, apelidado de "filho do zelador", construído via Open Hands na máquina local ([00:14:20](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.2m2zzem7qemk)). O agente conecta-se via API ao Datadog (utilizando RUM) para identificar problemas simples de experiência do usuário, consulta o repositório no GitHub, cria hipóteses de solução, aplica um teste A/B via Flagsmith e utiliza o Harness para abrir pull requests para aprovação de Vanderson e André ([00:15:07](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.xgadow658thk)).

-----

**Feedback Técnico sobre o Agente Desenvolvedor e Custos de Tokens**: Aurélio Saraiva avalia positivamente o protótipo de Marcos Masuchi, sugerindo que ele evolua para gerar issues de execução para o agente "zelador" principal ([00:18:55](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.3zmrk0hbm2cl)). Aurélio Saraiva aponta a necessidade de monitorar o consumo de tokens e custos associados por meio do LiteLLM e do time de dados (com Thiago e Alexandre), visto que o uso autônomo consome mais recursos do que contas de nuvem individuais ([00:19:46](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.cdgxjc7fxrsr)). A dupla também discute detalhes da integração técnica com o Harness e o GitHub ([00:22:12](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.9uxrw0ifszuw)).

-----

**Recalibragem e Classificação de Agentes na Creditas**: Aurélio Saraiva levanta a necessidade de recalibrar a definição do que é considerado um agente na Creditas, questionando se os 80 registros atuais correspondem realmente a agentes autônomos ou se incluem ferramentas locais de uso pessoal que cessam ao fechar a máquina ([00:24:20](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.lggbvdbyibdo)). Marcos Masuchi concorda com a ponderação. Aurélio Saraiva sugere criar classificações claras (como agentes online autônomos versus ferramentas locais ou de uso pessoal) e implementar o uso obrigatório de declaração de agentes via LiteLLM para garantir observabilidade e rastreabilidade adequadas ([00:26:13](https://docs.google.com/document/d/1eP30NeJ6Hiy4SC3rH4BlbGHY7sorrsLj7xNEnJ84sKo/edit?ouid=108913238464406425154#heading=h.6ddohtk7utsx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=6yTb_ljjz7iCs-cQFGN4DxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 20, 2026

## **Estação IA briefing - Transcrição**

### **00:00:06**

  

**Aurelio Saraiva:** E aí, mas?

**Marcos Masuchi:** tudo bem?

**Aurelio Saraiva:** Opa, tô ouvindo. Ah,

**Marcos Masuchi:** Tá me ouvindo aí agora?

**Aurelio Saraiva:** falei sim.

**Marcos Masuchi:** Foi. Beleza. Bora lá. Deixa eu te mostrar aqui, cara. O só retomar amanhã.

**Aurelio Saraiva:** Qu mesmo essa semana? Não.

**Marcos Masuchi:** Amanhã,

**Aurelio Saraiva:** Ah,

**Marcos Masuchi:** amanhã às 11 horas,

**Aurelio Saraiva:** é amanhã. É.

**Marcos Masuchi:** Brasil.

**Aurelio Saraiva:** Ah, tá. Tá aqui. Ah, já agora eu vi. Aceitei invite já.

**Marcos Masuchi:** Só retomar a apresentação aqui, cara. Ver se você consegue ver. Tá vendo minha tela aí?

**Aurelio Saraiva:** Eh, Eh

**Marcos Masuchi:** Bora lá. Deixa eu te mostrar, cara. o a agenda assim era era uma reunião para para toda creditas em tese, mas normalmente participam umas 250 a 300 pessoas.

**Aurelio Saraiva:** caramba Угуm.

**Marcos Masuchi:** Quando você é, então, um volume bom, eu fiz umas três já, as duas primeiras tiveram 300, a última teve um pouco menos, teve 250, mas fica em torno disso, tá?

  
  

### **00:01:23**

  

**Marcos Masuchi:** entre 200 e 300, o que é um número bom até porque eu acho que o o in person deve dar umas 400 500 aproximadamente isso.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Eh, e aí quando você pega o essas 250, quando você pega o percentual de cada uma, percentualmente e é maior do time de Prodtec quem vai. Só que como o time de ProT é menor, acaba que em volume absoluto é sempre CJ maior. Então ess cara você pode imaginar, sei lá, 60% CJ, 20% negócio, 20% Prodtec,

**Aurelio Saraiva:** Entendi.

**Marcos Masuchi:** mas percentualmente do time de Prodtec é uma é um percentual de pessoas grande quem quem vai. Então é um público que que público diferente do público do Wends majoritariamente. Aí cara, eu sou o host da da reunião a há umas três ou quatro reuniões do time de people. me me convidou, tal, achou que eu pelo fato de eu estar envolvido em com sistemas de ar de uma maneira eh ampla em várias frentes, eles quiseram que eu fosse o host, eu tô conduzindo desde então. E aí eu sempre trago duas, esse vai ser o que eu que a gente vai fazer diferente, porque eu trazia uma pessoa, um grupo para apresentar o case ou uma, duas pessoas no máximo e uma pessoa e um convidado também para me ajudar no começo.

  
  

### **00:02:40**

  

**Marcos Masuchi:** Como você é um cara que tem muita profundidade com IA e fez um baita case, a gente escolheu uma pessoa só nesse. vai ser, vai ser você aí que vai, no fundo, ser o meu cohost comigo. Aí, cara,

**Aurelio Saraiva:** А

**Marcos Masuchi:** eu faço uma abertura muito rápida, ressaltando o propósito do da reunião, que é da reunião, não, do do ritual, que no fundo é trocar práticas, eh democratizar o acesso a IA, porque você imagina, cara, que tem gente ali que mal tá mexendo e pessoas com bastante profundidade. Aí eu sempre aí na, então vem vem essa, eu sempre falo da agenda, então é uma abertura muito rápida. Aí eu sempre trago uma sessão para dizer o que aconteceu em setembro, que vem em outubro. Eh, vem o case do mês, que nesse caso vai ser o isolador, pass, a gente faz um Q\&A e aí encerra. Aí vou passar rápido aqui porque você não não precisa olhar no detalhe isso aqui, mas eu trago as principais entregas de setembro, muito focado na factory, mas não só. Eu trago as outras outras iniciativas também.

  
  

### **00:03:38**

  

**Marcos Masuchi:** Eh, na sequência, o que vem outubro. E aqui, cara, você já fica à vontade se você quiser me fazer algum complemento, principalmente na parte de engenharia, que você tem muita profundidade, que você tá mega envolvido, tá? Já,

**Aurelio Saraiva:** Ага.

**Marcos Masuchi:** você já fica à vontade. Aí, como que eu vou fazer o gancho para tua paraa tua participação? Eu quero trazer esse slide aqui que do do número de agentes que a gente tem em produção. Eu vou fazer eu vou fazer um comentário que nós, eu e você, inclusive, nós estamos mergulhando mais nisso aqui para entender se de fato são 80, se são 60. Eu vou trazer um número, um número macro aqui, porque eu quero transicionar para uma, para falar de agentes no geral. E aí, Aurélio, eu tô eu tô e até pensando um alto aqui junto com você. Quando você pega cenário mercado fora creditas, nos últimos meses a gente teve uma uma e eu posso inclusive falar isso na hora,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** a gente teve uma explosão dos agentes pessoais, né, com o lançamento do MUS nos Estados Unidos, o Winstin, que é um agente também que tem ganhado cada vez mais eh eh espaço e no fundo o consumidor em geral ele tá delegando cada vez mais paraa gente.

  
  

### **00:04:44**

  

**Marcos Masuchi:** Quando a gente pega o número de de consultas que a gente tem, por exemplo, nas nossas interfaces, ainda é pequeno, mas tem crescido, não só consulta de busca, mas mas alguém delegando para um agente, por exemplo, preencher um leadforme, tá? E aí, então,

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** eu queria trazer um pouco essa essa discussão de agentes fora Creditas. Aí trazendo para dentro da Creditas a funilar e falar assim, ó, a gente tem hoje na Creditas cerca de 80 agentes em produção que trabalham em em tarefas ali que tem relação com o cliente ou tarefas internas de desenvolvimento de software, por exemplo. E da mesma maneira nós estamos estudando aqui como que a gente se prepara para esse mundo onde o cliente delega para um agente. Aí eu vou chamar você falei aí é o Aurélio vai contar aqui pra gente como é que tem sido a jornada dele de construção. jornada dele primeiro com o IA e de construção de agentes majoritariamente. E aí eu trago um slide aqui e cara,

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** tô pensando alto aqui, tá?

  
  

### **00:05:37**

  

**Marcos Masuchi:** Você pode alterar tudo se você quiser.

**Aurelio Saraiva:** beleza.

**Marcos Masuchi:** Aí eu trago aqui um pouco de uma parte até para para a gente sempre procura nesses fóruns se conectar até mais pessoalmente com com a galera que tá assistindo, que é contar a tua jornada pessoal, tipo o que que você não sabia no início, qual foi o erro que mais te ensinou, como é que você começou. meio que para aquela pessoa que não começou ainda ou que tá numa jornada muito no início, ela se relacionar com você e falar: "p\*\*\* cara, que legal, meu Aurélio que é um cara que é uma uma um dos mestres aqui no assunto, ele teve também uns problemas ao longo do caminho, né? Como é que ele perseverou?" Então,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** é uma é uma é uma slide para você contar isso, para você falar o que o que você vai se sentir à vontade nesse ponto. E aí na sequência a gente engata no zelador. E aí eu montei uma apresentação aqui, Aurélio, basicamente com o teu com uma apresentação que eu já tinha da Manfle Review do KLO e com o teu link com o teu artigo do LinkedIn que eu achei muito legal, cara.

  
  

### **00:06:29**

  

**Marcos Masuchi:** Eu li lá e depois até até vou abrir no finalzinho aqui uns dois minutinhos te falar o que que eu tô montando aqui num agente looper que vai ser o filho do zelador, tá? construindo um filho do zelador aqui.

**Aurelio Saraiva:** Já tá produzindo filho já.

**Marcos Masuchi:** Já tá produzindo filho. Tô, tô produzindo um filho aqui, cara, que eu vou eu vou te vou te mostrar um pouco o que que eu tô montando.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Eh, e aí você fala do zelador o tanto que você quiser aqui. E aí no final a gente vai responder um Q\&A. Aí o que o Enne eh, ele não, eu não deixo as perguntas amostra, mas elas estão lá no roteiro. Você vai ver quais são. Deixa eu ver se eu consigo te mostrar aqui a a tela que eu que eu trouxe com as perguntas, que eu queria que você, obviamente, você me ajudasse a responder e algumas p\*\*\*, você tem muito mais profundidade do que eu para responder. Você consegue enxergar aí? Tá pequenininho, não consigo.

  
  

### **00:07:18**

  

**Marcos Masuchi:** Quando eu projeto ele,

**Aurelio Saraiva:** Eh, tá porque não,

**Marcos Masuchi:** como é que eu projeto assim?

**Aurelio Saraiva:** você pode arrastar, arrastar a tela pro lado ali,

**Marcos Masuchi:** Tu não vai mais.

**Aurelio Saraiva:** ele vai aumentar.

**Marcos Masuchi:** Não tá indo,

**Aurelio Saraiva:** É isso aí.

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** Ah,

**Marcos Masuchi:** Ah, não,

**Aurelio Saraiva:** não vai mais não.

**Marcos Masuchi:** não tá indo a minha. Não sei porquê.

**Aurelio Saraiva:** Tudo bem. Eu não consigo ler aqui.

**Marcos Masuchi:** Então, basicamente, cara, tem uma que fala assim, ó, o mercado confia em agentes sozinhos. Acreditas amplia autonomia. Como pensamos aqui, cara, tô até tô até buscando pesquisa de mercado para ver se realmente as pessoas confiam mais ou menos os agentes, mas eu tava pensando em seguir uma linha de p\*\*\*, legal, toda a tecnologia nova, ela gera medo e ceticismo de alguma maneira. Então isso é natural que até as pessoas se acostumarem com isso, a própria internet quando surgiu era muito não era simples para as pessoas fazerem uma compra online.

**Aurelio Saraiva:** M.

**Marcos Masuchi:** Você não sabia se ia chegar na tua casa,

  
  

### **00:07:59**

  

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** aquele lance de p\*\*\*, como é que eu vou escolher uma coisa, uma coisa online que eu não tô eu não tô vendo? Então, toda a tecnologia tem um pouco desse lado, mas ao mesmo tempo falar falar da experiência que a gente tem na Creditas, que sempre que a gente vai desenvolver um agente, é um processo aqui de teste, de colocar métrica, de colocar observabilidade. Então, seria legal a gente, eu pensei em responder nessa linha e e p\*\*\*, você que construiu uns agentes aí mais importantes, talvez trazer a tua experiência com isso também. Aí o dois, que decisão nunca deveríamos delegar a um agente? Cara, eu tenho muitas dúvidas com relação a isso, mas talvez trazer a tua visão aqui de temas de arquitetura muito importantes ou de infosc, por exemplo, que tem coisas que a gente não delega pra gente,

**Aurelio Saraiva:** É,

**Marcos Masuchi:** que sempre um ser humano.

**Aurelio Saraiva:** eu eu eh essa essa aí eu começaria como que decisão nunca deveria, moço, como uma palavra muito forte, eu acho.

**Marcos Masuchi:** Eu eu pensei a mesma coisa,

  
  

### **00:08:49**

  

**Aurelio Saraiva:** Dado,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** é isso da cara,

**Marcos Masuchi:** Dada dado como as coisas estão indo.

**Aurelio Saraiva:** dado cenária.

**Marcos Masuchi:** Exatamente.

**Aurelio Saraiva:** Assim, hoje hoje a a decisão que a gente não delegaria são X,

**Marcos Masuchi:** Exato.

**Aurelio Saraiva:** Y, Z, né? E eu concordo, faz sentido.

**Marcos Masuchi:** Mas daqui uma semana,

**Aurelio Saraiva:** Mas assim,

**Marcos Masuchi:** né, com o Fable 7.2

**Aurelio Saraiva:** é é daqui uma semana eu não sei, mas a cara daqui a um ano vai ser outro mundo. E assim,

**Marcos Masuchi:** tem

**Aurelio Saraiva:** eh, as premissas que a gente agora daqui a um ano, cara, elas vão ser quebradas, né? Né?

**Marcos Masuchi:** não total. Acho que a gente conseguir,

**Aurelio Saraiva:** Então,

**Marcos Masuchi:** a gente segue essa linha.

**Aurelio Saraiva:** é a palavra nunca é forte.

**Marcos Masuchi:** Não, total, cara. Aí o, eu pedi a ajuda pro Thiago para outra ali. Ele, você tá vendo minha tela também ou você tá vendo ainda a apresentação?

**Aurelio Saraiva:** Tô vendo a pretação.

**Marcos Masuchi:** Ah, tá bom que eu tô aqui aberto.

  
  

### **00:09:31**

  

**Marcos Masuchi:** Mas ele fala assim, ó, nossa estratégia é um mix que que é build or buy. A terceira pergunta é um mix. A gente sempre busca coisas modularizadas onde conecta a solução interna com solução externa. Então, o mercado evolui muito rápido, então a gente sempre temas em aberto que avalias dos dois lados. Então ele deu um exemplo aqui para voz a gente tá indo para Eleven Labs e usando tu. Então a gente não tá desenvolvendo tudo internamente. Então acho que é uma resposta para dizer que não tem uma regra nisso, que a gente vai estudando as as a as soluções e vai tomando decisões sobre o que o

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** que constrói, o que que fala faz internamente, enfim. Eh, aí, cara, as cinco e a seis, a cinco, a quatro eu vou deixar 100% para você, que é código sem revisão humana. E aí a gente pode expandir. Você vai ver que o filho do zelador aqui eu vou ter, eu tenho um desafio que é aprovar aprovar hipótese de alteração de experiência que eu tô colocando um gate humano, mas cara, em algum momento a gente também pode deixar isso.

  
  

### **00:10:29**

  

**Marcos Masuchi:** Tava até conversando com o Ricardo hoje de manhã, ele falou:

**Aurelio Saraiva:** Sì.

**Marcos Masuchi:** "Cara, a gente vamos começar assim, mas no futuro a gente vai deixar 100% com o IA para ver o que acontece até para aprender." Eh, e aí, cara, a habilidade do futuro que vocês ainda não dominam, essa pergunta foi muito boa, cara. Eu botei até meu grock bot aqui para pesquisar e eu confesso que eu não, essa vamos pensar aí, você pensa do seu lado. Eu achei muito boa essa pergunta, eh, reflexiva. E é isso, cara. E termina a apresentação.

**Aurelio Saraiva:** Cara, habilidade do futuro que você ainda não domina.

**Marcos Masuchi:** É, essa foi bem, eu até fiz uma pesquisa aqui com o Grock. Deixa eu ver o que que ele trouxe, cara.

**Aurelio Saraiva:** Eu diria que a a quais habilidades que eu tenho hoje que geraria problema para as habilidades do futuro?

**Marcos Masuchi:** É, pode crer.

**Aurelio Saraiva:** Porque a gente porque é porque no final a gente tem um monte de habilidade e elas geram e elas são vieses de de restrição de do nosso dia a dia, né?

  
  

### **00:11:25**

  

**Aurelio Saraiva:** Tipo, porque a gente tá moldado numa numa linha de raciocínio, né? E essas habilidades que a gente desenvolveu no passado, eh, elas também geram bloqueios de para avançar também.

**Marcos Masuchi:** Sim, é paradigmas,

**Aurelio Saraiva:** É quase,

**Marcos Masuchi:** né?

**Aurelio Saraiva:** é quase o, se quis habilidades eu deveria perder para as habilidades novas do futuro.

**Marcos Masuchi:** Não, total. Exato. É, você pode falar isso também.

**Aurelio Saraiva:** É.

**Marcos Masuchi:** Interessante, cara. O que eu vi aqui, ó, julgamento e o tal do texter, né? Gosto de produto. Quando todo mundo constrói rápido, fica mais fácil construir a coisa errada. Então você tem um julgamento aí, ser dono de resultado na execução. execução, eh, gerenciar agentes, context engineering, deixar processos de conhecimento da empresa no formato que um agente consiga usar. Isso a gente já tá fazendo. Evalus, verificação, saber revisar, entender o que é a devolve, velocidade de desaprender. Aí, Orélio, exatamente o que você falou, cara.

**Aurelio Saraiva:** Veloc aprendi,

**Marcos Masuchi:** O R do Google é top.

**Aurelio Saraiva:** cara.

  
  

### **00:12:17**

  

**Aurelio Saraiva:** Cara, essa essa é a é a mais dolorosa para para todo mundo.

**Marcos Masuchi:** Fala disso então você, cara. O R do Google Apps contrata por ear learning rates e o Nubank põe agilidade de aprender acima de qualquer técnica. E p\*\*\* para para para acreditas também. Isso é é absurdo. Eh, viver a fronteira em primeira mão. Isso é interessante. O Carpate diz que executivos costumam experimentar e de segunda mão. p\*\*\*, interessante isso também, cara. Put, tá legal, meu. Gostei. Ellarning rates. É isso. Quer mudar alguma coisa da apresentação, cara? fica à vontade aí para colocar seus slides do isolador.

**Aurelio Saraiva:** Claro. Não, não. Acho que ela tá eh quanto tempo tem para apresentação? 20 minutos.

**Marcos Masuchi:** Deixa eu ver aqui como é que a gente colocou no Eu vou mandar um PDF. Eu te mandei já um PDF. Depois você só dá uma olhada ali nos slides que que foram. Mas, ó, tens a o que a gente fez em setembro, que vem em outubro, eh, em teses seriam Ah, tá.

  
  

### **00:13:12**

  

**Marcos Masuchi:** Porque tem o teu slide ali também para você falar da tua jornada pessoal. Toda essa parte uns 15 minutos.

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** Eu devo fazer o slide de setembro e outubro em 5 minutos, cara.

**Aurelio Saraiva:** Tá, eu vou fazer o seguinte também,

**Marcos Masuchi:** Um pouquinho aí.

**Aurelio Saraiva:** eu vou compartilhar contigo onde é que tá aqui. Ah, deixa eu gerar um PDF aqui. Eh, a apresentação que eu tinha feito para para isso. Então, você pode ali, cara, se quiser fazer só uns ajustes ali, se você quiser pegar alguma coisa, mas a sua tá tá ótima já, tá?

**Marcos Masuchi:** Não, manda aí que eu peço para ele ajustar em em seguindo a sua. Eu peço aqui pro Color ajustar usando a sua e aí você eu te mando hoje no fim do dia. do dia ou qualquer hora que eu conseguir aqui.

**Aurelio Saraiva:** ver. Acho que foi agora, ó. Te mandei aí, tá? Eu fiz,

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** eu fiz essa apresentação aí com eh 600 detalhes técnicos, tá?

  
  

### **00:14:20**

  

**Aurelio Saraiva:** Para um público mais aberto e eu acho que ela pode servir de de insumo também, tá?

**Marcos Masuchi:** Beleza. Show. Fechamos então aqui. Beleza,

**Aurelio Saraiva:** Fechou? Então, e aí, cara,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** eu vou dar eu vou dar mais uma lida no PDF que você mandou ali, tá? E também se tiver algum ajusto ali,

**Marcos Masuchi:** Eu vou alterar ele, então.

**Aurelio Saraiva:** eu já te mando,

**Marcos Masuchi:** Eu vou alterar com a sua com a sua apresentação agora, tá? Aí eu já te mando.

**Aurelio Saraiva:** tá bom?

**Marcos Masuchi:** Cara, deixa eu mostrar um negócio. Você tem dois minutinhos que que eu tô montando aqui?

**Aurelio Saraiva:** Claro, car mandi.

**Marcos Masuchi:** O filho do zelador, tá? E aí depois você batiza ele também. Eh, ou Sérgio, na verdade batiza. Cara, que que eu tô que que eu montei aqui? Eu eu tô montando open hands, tá? Tá? Eh, então por por enquanto tá na minha máquina aqui, eu que tô rodando. Ele conecta via P no data Dog, então ele procura ali usando real user monitoring.

  
  

### **00:15:07**

  

**Marcos Masuchi:** Então ele pega qual, na verdade, qual que é o prompt que eu coloquei para ele? Procure oportunidades de evolução de experiência que sejam muito simples,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** que não envolvam redesenho de componente. Então, basicamente, eu coloquei essa restrição porque eu não quero agora lidar com desenhar componente no Figma e ao mesmo tempo eu quis tirar dali

**Aurelio Saraiva:** Ага.

**Marcos Masuchi:** bug, porque isso é é perímetro do zelador. E no fundo, Aurélio, o zelador 2.0, ele poderia, até falei com isso com o Ricardo hoje, ele sugeriu a gente tratar em em paralelos para não confundir as coisas, mas no futuro o próprio zelador poderia evoluir para ter para fazer tudo isso, tá? Mas vamos deixar isso, deixar isso de lado aqui.

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** Então ele procura de data do Dog e ele e ele ele checa ali onde tem problemas. Então qual foi a hipótese que ele me trouxe aqui que eu tô tratando lá com o Vanderson e com e com o André pra gente e com o Carlos pra gente colocar em produção.

  
  

### **00:15:52**

  

**Marcos Masuchi:** Ele identificou que tem muito raid click em um campo específico do portal logista. E tem uma questão ali que quando o cliente, sei lá, ele ele bota o valor, mas ele coloca o valor errado, ele não recebe um feedback bom nosso do ponto de vista de experiência. E aí ele fica clicando aí,

**Aurelio Saraiva:** А

**Marcos Masuchi:** beleza? Então que ele capturou isso pelo pelo data do Dog. Aí ele desenha uma hipótese de solução e ele vai lá via IPI no GitHub, lê o repositório do do portalogista e falar: "Beleza, eu vou mexer aqui, eu posso mexer aqui e te trago essa essa hipótese aqui, mudar a forma como aparece pro cliente final, etc." Aí eu tenho um gates aqui. Então ele vai também no na squad da no gira da squad, identifica se o time já buscou isso, já tá identificando. Não, ele fala: "p\*\*\*, não identificou". Legal. Então ele manda para mim um gate para provar a hipótese e eu construí um agente julgador também crítico que que bate essa essa hipótese e vai ajustando junto aqui com com ele.

  
  

### **00:16:49**

  

**Marcos Masuchi:** Aí eu aprovo a hipótese.

**Aurelio Saraiva:** Aha.

**Marcos Masuchi:** Aí o que que ele faz? Ele constrói uma um flag no flagsmith. Então eu tô com um sit flagsmith, uma P no flagsmit. Então ele já faz o teste AB. Então ele fala: "Ó, eu vou deixar o grupo de controle a 95% controle,

**Aurelio Saraiva:** Fly smit ou ou mix.

**Marcos Masuchi:** 5% tô com no flag smith.

**Aurelio Saraiva:** Mas o smit tem um monte de limitação de API, de MCP.

**Marcos Masuchi:** Ah, vou descobrir então,

**Aurelio Saraiva:** que tá fazendo.

**Marcos Masuchi:** cara. Não cheguei ainda,

**Aurelio Saraiva:** Hã?

**Marcos Masuchi:** não cheguei ainda no bloque.

**Aurelio Saraiva:** Ah, você Ah, tá. Não, beleza.

**Marcos Masuchi:** Segura. Pera aí,

**Aurelio Saraiva:** Só só para você ficar no radar.

**Marcos Masuchi:** pera aí. Segura aí, Orh\! Rapid.

**Aurelio Saraiva:** Так.

**Marcos Masuchi:** Or, desculpa,

**Aurelio Saraiva:** B é que tem limitações,

**Marcos Masuchi:** você tava falando do Flagm gente, que tem

**Aurelio Saraiva:** né? Aí eu fiquei mais curioso para saber como é que você tava eh rodando, né?

  
  

### **00:18:05**

  

**Aurelio Saraiva:** Mas só para ficar no teu radar aí.

**Marcos Masuchi:** Tá. Não, eu vou aí o que que que fase que eu tô agora? Eu combinei com o Vanderson e com o com o André que eu vou subir uma pull request porque ontem eu fiz um teste fictício, não foi real. Aí agora ele tá,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** inclusive nesse instante ele tá produzindo essa flag, usando flag smit e ele vai e eu já subi também o repositório do harness

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** oficial que acredita ficial plugin e ele vai abrir uma request já de acordo com o harness. Aí eu vou isso vai lá pro Vanderson como aprovador revisor. Eu bati também com o Carlos também, eles gostaram do do caso de uso ali da hipótese. E nós vamos colocar em produção. Aí o que que ele faz? Ele aí ele vai medir o data do Dog. Eu vou colocar para 5%, pouco público pequeno. Ele vai medir o data do Dog e aí ele vai, se funcionou, beleza, deixa rodando.

  
  

### **00:18:55**

  

**Marcos Masuchi:** Se não tá funcionando, ele volta e vai refazer a hipótese pra gente criar esse loop.

**Aurelio Saraiva:** Certo.

**Marcos Masuchi:** E e é isso, cara. Aí tava falando com o Ricardo hoje de manhã, ele falou: "Pô, tá legal, vamos evoluindo para para colocar ele na ele ele para rodar, pra gente aprendendo e no futuro a nossa ideia é que ele seja 100% sem supervisão também pra gente ver se ele faz recursivo, se a gente coloca um leadform, por exemplo, para ele ficar automaticamente melhorando com teste AB.

**Aurelio Saraiva:** Uhum. Não, legal, cara. Eu acho que, cara, sensacional isso aí. E eu acho que faz bastante sentido, né? inclusive depois é eh conectar isso com é que a gente chamou de zelador ali, cara, mas ele é um agente de desenvolvimento, é um devem, certo? A gente deu o apelido porque o o Sérgio queria dar um apelido lá para ele, né? Mas no final, eh, ele vai começar com manutenção, mas ele vai evoluir para fitness, tá?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** E isso aí nada mais é que fítico.

  
  

### **00:19:46**

  

**Aurelio Saraiva:** Então, eh, eu acho acho que esse agente aí ele deveria abrir a iso de execução, né, pro pro zelador executar, né, e seguir e seguir todo o fluxo, tá? Assim, por hora, cara, irrelevante tá conectado, entendeu? Ou não, acho que você tem que gerar aprendizado aí,

**Marcos Masuchi:** aparato fazer

**Aurelio Saraiva:** né, e fazer fazer ele funcionar do jeito que tá aí, tá? Eh, até depois pra gente entender eh como que a gente colocaria isso no ar, né? Porque eh tem mais conectividade que coisas que, por exemplo, zelador não tem ali, né? A gente tem o consumo de tokens, né? Que é muito mais alto, por exemplo, para esse tipo de coisa na com cloud code,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** né? Assim, com a sua conta do cloud, eh, sai praticamente de graça, né? Quando eu pego todo esse fluxo aqui e coloco ele para rodar de forma autônoma, eu já não uso mais a sua conta, eu já uso eh IPI Price, eu pago por token, né? Ou seja,

**Marcos Masuchi:** Mas esse aqui também,

  
  

### **00:20:42**

  

**Aurelio Saraiva:** o custo vai ficar

**Marcos Masuchi:** porque o open hands ele tá ele tá conectado no Demine Flash via um token.

**Aurelio Saraiva:** gerinar e

**Marcos Masuchi:** É, tá no Eu eu peguei um token via light ll. O open ele tá chamando Vlight.

**Aurelio Saraiva:** Ah, tá. What? Ah, tá.

**Marcos Masuchi:** Vite lm.

**Aurelio Saraiva:** Você você não tá usando sua conta da Cláudia.

**Marcos Masuchi:** Não,

**Aurelio Saraiva:** Ah, tá.

**Marcos Masuchi:** eu tô usando minha conta da cloud para montar o prompt.

**Aurelio Saraiva:** Ah, então ah, então e então então a gente consegue então a gente consegue monitorar o custo ali.

**Marcos Masuchi:** Sim, via lightm.

**Aurelio Saraiva:** Se a gente consegue monitorar o costo ali dos token para ver o como é que vai se comportar.

**Marcos Masuchi:** Aliás, cara, como que eu faço isso, Aurélio? Tipo, agora como que eu consigo ver que quanto ele tá gastando?

**Aurelio Saraiva:** Hum. Só o time de dados tem esse acesso.

**Marcos Masuchi:** Tá, eu vou falar com o Thiago e com o Alexandre.

**Aurelio Saraiva:** É, tem que falar com o Thiago, ele tem essa informação, tá?

  
  

### **00:21:25**

  

**Aurelio Saraiva:** Eh, cara, mas eu acho sensacional para mim, para mim é isso, cara. A gente se colocar mais uns agente para evoluir aí,

**Marcos Masuchi:** Sim, eu vou colocar,

**Aurelio Saraiva:** sabe?

**Marcos Masuchi:** não vou te deixando no vou te deixando no loop, a gente vê depois como que você conecta isso no. Vamos, sem dúvida.

**Aurelio Saraiva:** L. E mas assim, mas o R tá tá executando como aí?

**Marcos Masuchi:** Não executei ainda. O o que você quer dizer executando como?

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Como?

**Aurelio Saraiva:** isso você você não chegou aí até o final ainda abrindo per Ah,

**Marcos Masuchi:** Não, ainda não. Ainda não.

**Aurelio Saraiva:** tá. Então ainda você tá construindo ainda,

**Marcos Masuchi:** Eu tava tô na tô Ele tá na Não,

**Aurelio Saraiva:** né? Você tá construindo as hipóteses só nesse momento,

**Marcos Masuchi:** não,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** eu tô rodando agora. Quer ver? Deixa eu te mostrar aqui o o deixa mostrar até open hands aqui em que fase que eu

**Aurelio Saraiva:** Então, mas ele tá rodando até até onde?

  
  

### **00:22:12**

  

**Marcos Masuchi:** Ele roda até abrir o até abrir o PR.

**Aurelio Saraiva:** Então, por isso que eu perguntei,

**Marcos Masuchi:** Só que eu ainda não é com

**Aurelio Saraiva:** mas eh ele abriu o PR como com Harner, né?

**Marcos Masuchi:** harness. Eu tô no open hands, meu openh tá vinculado a API. Eu criei um token de escrita no GitHub, na na no Ro de Autofim, Autofim app com o usando o plugin

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** oficial que tá lá também, que eu coloquei também a chave no GitHub.

**Aurelio Saraiva:** Uhum. Então,

**Marcos Masuchi:** E eu tô nessa fase aqui.

**Aurelio Saraiva:** mas como que você instalou o Hardins aqui?

**Marcos Masuchi:** O o Vanderson mandou para mim o repositório do GitHub. Aí eu abri uma, eu abri o próprio GitHub, coloquei o, coloquei no settings, developer settings, subi, chamei o plugin e e aí a e aí aqui ele tá vinculado via API no GitHub.

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** Ele já tá enxergando ali para mim tanto o repo de autofim como o repole do do harness. Se eu fiz certo,

  
  

### **00:23:19**

  

**Aurelio Saraiva:** Aham. É, eu tô tá tá tá estranho esse fluxo ainda, tá? Não tô duvidando que funciona, não, tá? Eu tô achando estranho o fluxo, né?

**Marcos Masuchi:** sim. Deixa eu perguntar aqui como que ele garante que o Pera aí.

**Aurelio Saraiva:** Porque porque o Harnes hoje ele tá meio que amarrado a funcionar no no cloud code, né?

**Marcos Masuchi:** Ah, mas eu acho que o Daniel abriu para funcionar no Open Hands também. Quer ver?

**Aurelio Saraiva:** você.

**Marcos Masuchi:** Deixa comoante que o

**Aurelio Saraiva:** Ah, tá. Vou perguntar pro Dan, pro

**Marcos Masuchi:** open está usando o harness. Nice. Oficial da Acreditas. Qual o mecanismo? Deixa eu ver o que ele responde aqui. Ó, dois minutinhos já mata isso.

**Aurelio Saraiva:** Ah, show. Não, mas eh Não, não. Legal. Vamos acompanhando aí, cara. E vamos ver como é que a gente coloca depois, cara. Quando tiver um pouco mais eh eh alguns testes aí,

**Marcos Masuchi:** Robusto aí.

**Aurelio Saraiva:** cara.

  
  

### **00:24:20**

  

**Aurelio Saraiva:** Aí a gente que coloca ele no ar, tá?

**Marcos Masuchi:** Sim, sim. Não, vou fazendo não.

**Aurelio Saraiva:** Tá.

**Marcos Masuchi:** Tô testando em autofim junto com o Vanderson lá.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí vamos ver o que que funciona. O que eles o Vanderson falou: "p\*\*\* cara, isso aqui seria interessante testar em COC também no formulário de City C. O André falou: "Cara, eu acho que no México também, porque nosso formulário do México é muito ruim". Mas eu vou te deixando. Que que a gente vai fazer,

**Aurelio Saraiva:** Uhm.

**Marcos Masuchi:** cara? Na a gente vai fazer uma reunião no Inerson que o o Ricardo pediu, eu vou te colocar para falar do desse ponto específico.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Deixa eu achar aqui quando que vai ser.

**Aurelio Saraiva:** Bom, o outra coisa que eu queria ver contigo ali é que, cara, a gente vai precisar, tá, eh, recalibrar a o que que a gente tá chamando de agente, tá? Isso em geral não acredita, tá?

**Marcos Masuchi:** Sim, total. Uhum.

**Aurelio Saraiva:** Porque eh assim, a gente tem muita coisa que a gente tá chamando de agente, tá?

  
  

### **00:25:17**

  

**Aurelio Saraiva:** A gente tem falando aí 80 agentes que você comentou em produção, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Né? na minha visão, tá? Eh, para mim a gente não tem tudo isso aí de agente, tá? Porque eu acho que a gente precisa separar ou pelo menos classificar que tipo de agente a gente tá classificando como produção, né? Por exemplo, se eu tenho um agente que tá rodando só na minha máquina, ele não é um agente, ele é uma ferramenta pessoal,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** né? Sabe, para mim, eh, ele é um agente se ele for autônomo, né? E aí, eh, a gente tem alguns fluxos dentro da Credit que hoje são agentes de fato, tá? Por exemplo, os agentes de backoffice lá que o time da Maria tá tá trabalhando, ou seja, ele funciona sozinho baseado em triges, né? Ou seja, não depende de alguém humano ir ali apertar um botão, né? O agente de seios, né? Que o pessoal tá tá criando lá, ou seja, ele tá interagindo, o agente de collection,

  
  

### **00:26:13**

  

**Marcos Masuchi:** Угу.

**Aurelio Saraiva:** né? Eh, o zelador, né? É o ali, só que tudo que roda na máquina das pessoas, né? Se eu fechar minha máquina, ele pode funcionar. Ele para, ele não é ele não deveria ser considerado um agente ou a gente considera ele como agente, mas eu acho que a gente precisa classificar o que que é um agente talvez online, um agente onl eh eh offline,

**Marcos Masuchi:** Угуm.

**Aurelio Saraiva:** um agente de de como que é de uso pessoal, né? Pra gente classificar, né? para até ter compreensão clara do de quando o que que a gente tá falando de agente. Parece que a gente tá colocando um monte de agente de produção autônomo, mas na verdade não tá não é 100% autônomo os 80 gente que a gente tem ali,

**Marcos Masuchi:** Perfeito,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** concordo.

**Aurelio Saraiva:** É, mas talvez uma talvez uma classificação,

**Marcos Masuchi:** ครับ Não,

**Aurelio Saraiva:** cara, ajude bastante a gente a Isso, isso bem mapeado, sabe?

**Marcos Masuchi:** e pegar via light ll, que é o ponto que você colocou ali, tipo, pegar exatamente quem são os agentes ali que a gente tem observabilidade.

  
  

### **00:27:08**

  

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Isso é esse daí que a gente a gente vai começar a rastrear, tá? E vai começar, vou colocar alguns enforcement, né? Então, quem vai usar o Lightel LM vai ser obrigado a declarar um agente, né? E aí a gente vai ter a visibilidade com mais clareza do que passa por ali,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** né? Eh, só que aí só que existe um monte de outras agentes, como por exemplo, esse seu aí tá rodando a sua máquina, né?

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Só que ele não é online. Você fechar tua máquina e ele não funciona mais, né?

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** E aí eu tenho vários,

**Marcos Masuchi:** Tá no open hand.

**Aurelio Saraiva:** por exemplo,

**Marcos Masuchi:** Se eu tiver com a VPN,

**Aurelio Saraiva:** tem o agente do jurídico,

**Marcos Masuchi:** essa VPN aqui não funciona mais.

**Aurelio Saraiva:** se eu tenho agente do jurídico lá, né, que a galera usa.

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Tem o agente do, sei lá, contradoria que ela tá usando lá, roda na sua máquina, né? Se fechar a máquina não funciona.

**Marcos Masuchi:** Uhum.

**Aurelio Saraiva:** Mas como é que a gente, eu pego, declaro esse agente, né, e digo: "Olha, esse aqui é um agente de uso pessoal e esse aqui é um agente de uso eh autônomo da crita". Não sei, tem que pensar na nas classificações, né?

**Marcos Masuchi:** Sim, total. Não, beleza. Vamos, vamos fazendo junto aí.

**Aurelio Saraiva:** Fechou? Então,

**Marcos Masuchi:** Valeu. Obrigado, Aurélio. Eu vou, ó, então vou alterar a estação IA, já te mando aí, tá bom? O PDF lá no grupo.

**Aurelio Saraiva:** fechou.

**Marcos Masuchi:** Valeu, cara.

**Aurelio Saraiva:** Valeu,

**Marcos Masuchi:** Abraço. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:28:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr