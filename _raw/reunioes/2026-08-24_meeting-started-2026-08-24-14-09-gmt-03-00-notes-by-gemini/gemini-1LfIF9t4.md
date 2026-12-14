# **ð Observações**  

 ago. 24, 2026

## **Reunião em 24 de ago. de 2026 às 14:09 GMT-03:00**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?usp=drive_web&tab=t.75urxb88sks2) 

  
  

### **Resumo**

Reunião sobre custos do Amazon Bedrock e LightLLM com investigação técnica decidida para otimização de infraestrutura.  
  
**Análise de custos Bedrock**  
Discussão focou na dificuldade de segregar custos por modelo e função no Amazon Bedrock. A estrutura atual monitora uso por agente, mas limita a visibilidade detalhada.  
  
**Proposta de tagueamento**  
Sugestão de usar chave única com tagueamento por projeto foi apresentada como alternativa à gestão complexa de chaves. O time validou testes futuros em ambiente de homologação.  
  
**Estratégia de investigação**  
Decidida a investigação direta na Amazon Web Services para segregação de custos e performance, mantendo a estrutura atual enquanto os resultados não forem consolidados.

  
  

### **Decisões**

## **Alinhada**

  - **Criação de chaves por repositório descartada** A estratégia de criação de chaves virtuais individuais por repositório foi descartada devido à inviabilidade e complexidade de gestão operacional.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=5RRwZoX-M67xhjTPI7MpDxIYOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=5RRwZoX-M67xhjTPI7MpDxIYOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Investigar custos Bedrock: Analisar a possibilidade de segregar custos por tags diretamente na AWS Bedrock.
  - \[Nedenilson João Borges\] Comunicar Alê: Informar Alê sobre a conversa realizada com Aurelio Saraiva.

  
  

### **Detalhes**

  - **Determinação de Custos da Amazon Bedrock**: Aurelio Saraiva levantou a necessidade de determinar o custo real por modelo para as funções utilizadas na Amazon Bedrock. Atualmente, Aurelio Saraiva utiliza o AWS CloudTrail para gerar relatórios, mas não há clareza sobre como separar esses custos corretamente ou se é necessário criar tags específicas. Nedenilson João Borges explicou que a equipe monitora os custos do LightLLM por meio de um painel interno, mas que esse sistema não permite segregar os custos de funções específicas da Bedrock fora do uso total do LightLLM ([00:00:00](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?ouid=108913238464406425154#heading=h.8kid26jkbypl)).
  - **Estrutura de Custos por Time e Agente**: Nedenilson João Borges detalhou o método atual de organização de custos, que é realizado por tribo, time e agente. Cada agente possui uma chave de acesso única, permitindo que a equipe rastreie quanto cada chave consumiu dentro da estrutura do LightLLM. O sistema atual permite identificar o consumo por agente vinculado a uma unidade de negócio ([00:05:53](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?ouid=108913238464406425154#heading=h.bepuerdsymx2)).
  - **Proposta de Tagueamento para Segregação de Custos**: Aurelio Saraiva sugeriu a possibilidade de utilizar uma única chave de acesso para toda a empresa, separando os custos por repositório ou projeto através de tags adicionais, para evitar a complexidade de gerenciar centenas de chaves virtuais. Nedenilson João Borges observou que a equipe ainda não realizou testes com esse tipo de tagueamento, mas concordou que pode ser uma estratégia viável a ser testada em um ambiente de homologação para verificar se é possível gerar relatórios segregados dessa forma ([00:05:53](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?ouid=108913238464406425154#heading=h.bepuerdsymx2)).
  - **Status do Acesso Web do LightLLM**: Foi discutido o status da liberação do LightLLM para a web. Nedenilson João Borges informou que o processo ainda está em análise com Paulo, com a intenção de realizar a liberação via endereços IP do GitHub, mas ressaltou que nada foi implementado até o momento ([00:08:55](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?ouid=108913238464406425154#heading=h.xo9i3uxaowc0)).
  - **Estratégia de Investigação de Custos e Performance**: Aurelio Saraiva levantou preocupações sobre a capacidade do LightLLM em suportar múltiplos repositórios realizando desenvolvimento 100% autônomo simultaneamente. Para evitar aumentar a complexidade da infraestrutura de desenvolvimento, Aurelio Saraiva decidiu investigar se é possível realizar a segregação de custos diretamente na Amazon Web Services. A decisão final foi que Aurelio Saraiva conduzirá essa investigação e, posteriormente, informará a equipe sobre os resultados, mantendo a estrutura atual por enquanto ([00:10:58](https://docs.google.com/document/d/1akqk4blk_NeE6GfNkL7eyk0pCioI6mX9Y8o1LfIF9t4/edit?ouid=108913238464406425154#heading=h.xq1dv6938yjg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=5RRwZoX-M67xhjTPI7MpDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **Reunião em 24 de ago. de 2026 às 14:09 GMT-03:00 - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** M.

**Nedenilson João Borges:** Grande Aurélio.

**Aurelio Saraiva:** E aí, Nelson, tudo bom?

**Nedenilson João Borges:** Beleza, cara. Desculpa,

**Aurelio Saraiva:** E

**Nedenilson João Borges:** você tá tá junto com Fe, né? Aí na Espanha. Espanha.

**Aurelio Saraiva:** isso na Espanha

**Nedenilson João Borges:** Tá da Espanha mesmo. Caraca, hora.

**Aurelio Saraiva:** é o feia. Eu tô no Brasil agora, né? Fo tá lá passando calor, né?

**Nedenilson João Borges:** Ah, é verdade. Tá de férias. Já tá passando calor lá.

**Aurelio Saraiva:** Uhum. Sim, sim.

**Nedenilson João Borges:** Ai que show. Manda aí posso te

**Aurelio Saraiva:** Vamos lá, cara. Então, eh, eu precisava de uma ajuda ali.

**Nedenilson João Borges:** ajudar.

**Aurelio Saraiva:** O que acontece, né? Eu tenho uma uma rol lá da Bed Rock, tá? Lá na WS, né? E e eu precisava tentar eh determinar qual que é o custo real ali assim por por modelo que a Rolles eh eh utilizou, né?

  
  

### **00:01:20**

  

**Aurelio Saraiva:** E aí, eh,

**Nedenilson João Borges:** M.

**Aurelio Saraiva:** não tô muito seguro disso, né? Assim, beleza, eu consegui gerar alguns alguns relatórios aí via Cloud Traer, né? Eh, que ele vai ferindo algumas coisas ali assim,

**Nedenilson João Borges:** M.

**Aurelio Saraiva:** né? Até dá para puxar algumas coisas, mas não entendi ali se para eu conseguir o curso real ou deveria criar tags específica para cada para cada situação, né? Eu não sei como é que vocês estão separando hoje, né, com relação ao custo do Light LLM,

**Nedenilson João Borges:** M.

**Aurelio Saraiva:** do Lelm também tá usando bedrock, né? Eh, então, como é que vocês conseguem pegar os custos separados corretamente ali nessa nessa estrutura,

**Nedenilson João Borges:** Entendi,

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** entendi. Eh, como que a gente faz isso? A gente dentro do datadog, apesar que o DataD tá bed rock, né?

**Aurelio Saraiva:** Угуm.

**Nedenilson João Borges:** Tá principal, mas a gente tem uma a gente tem uma, olha, deixa eu pegar aqui, não vou conseguir. A gente tem um dash que a gente consegue pegar tudo que é do light lm, tá?

  
  

### **00:02:40**

  

**Nedenilson João Borges:** Então, se os modelos estão na bed rock, a gente consegue fazer isso pelo lightm, não fora dele. Tipo assim, você tá querendo, tipo, tentar separar a a RLE do Lighter LM, né?

**Aurelio Saraiva:** É, não,

**Nedenilson João Borges:** Ele tem uma que ele usa.

**Aurelio Saraiva:** não. D. não separar do Lim, né? Mas eu queria, na verdade, ver o custo da da holes que eu que eu tô usando do badrock, né?

**Nedenilson João Borges:** Entendi. É essa

**Aurelio Saraiva:** Aí o que eu digo, o que eu trouxe, falei do Light LM, né? Como é que vocês analisam o curso do Light LLM,

**Nedenilson João Borges:** daí.

**Aurelio Saraiva:** né, para ver o que que eu preciso fazer para analisar o curso correto do badrock também, né, do da minha rola.

**Nedenilson João Borges:** É porque tem várias, né? Várias assim. Tem outras pessoas que usam, porque a gente quando a gente faz a separação,

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** a gente só vê llm dentro do Light LM, o que ele chamou da bedrock. Eh, eu sei que tem um, eu vou abrir aqui que a gente tem, eu sei que tem um, uma parte de custo da, do data doog, acho que você já viu também, só que ele não consegue separar, eu acho, né?

  
  

### **00:03:53**

  

**Nedenilson João Borges:** Questão de roles, que é esse cara aqui, né? ele abrir aqui. Não sei se você já viu esse esse

**Aurelio Saraiva:** O do Não, eu para ele. Eu assim, eu tinha,

**Nedenilson João Borges:** dash.

**Aurelio Saraiva:** eu sabia o custo do dashboard do Data Dog aí, né? Eh, mas eu nunca pensei em olhar,

**Nedenilson João Borges:** É.

**Aurelio Saraiva:** nunca parou para olhar,

**Nedenilson João Borges:** Ah, tá. Não,

**Aurelio Saraiva:** verdade.

**Nedenilson João Borges:** sem problema. É porque aqui é porque aqui, para ser sincero, eu não consigo determinar se foi o light lm, tá?

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** Como que a gente consegue fazer isso? Eu tenho uma parte de custo do Light LM,

**Aurelio Saraiva:** Mhm.

**Nedenilson João Borges:** que isso aqui é um dash que tá dentro do próprio LM, tá? Então, por aqui eu tenho uma ideia de quanto foi gasta, ó, PNI,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** Gemini, Bed Rock, Mantler, que agora tem dois, né? E tenho esse Bad Rock,

**Aurelio Saraiva:** Sim.

**Nedenilson João Borges:** tá?

  
  

### **00:04:51**

  

**Nedenilson João Borges:** Eh, isso que o que o Lightname tá mandando pro data do isso que o Light tá gastando da Bed Rock, tá?

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** Mas pela pela WS eu não consiga

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** separar uma RLE do Light LM, uma RLE SU ou outra,

**Aurelio Saraiva:** Tá entendido.

**Nedenilson João Borges:** sabe? Isso aí eu não tenho, mas aqui eu consigo,

**Aurelio Saraiva:** Uma uma dúvida.

**Nedenilson João Borges:** aqui eu consigo ter a nossa visão, eh, a visão que a gente tem,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** tá?

**Aurelio Saraiva:** Uma dúvida.

**Nedenilson João Borges:** Eu pego 30 dias,

**Aurelio Saraiva:** Se,

**Nedenilson João Borges:** eu coloco data.

**Aurelio Saraiva:** por exemplo, eh, se eu conectar o o os meus modelos para usar o direto diretamente o Light LM, né, seu aí,

**Nedenilson João Borges:** Hum.

**Aurelio Saraiva:** eh, porque eu tô usando open, é open hands,

**Nedenilson João Borges:** Boa.

**Aurelio Saraiva:** né, e ele tem o modelo um lightm interno, né, e eu poderia usar um proxy pro lightm da Creditas, né, eu não sei o quanto que talvez consumiria do servidor de vocês,

**Nedenilson João Borges:** Так.

  
  

### **00:05:53**

  

**Aurelio Saraiva:** né, da aplicação, porque tem bastante bastante coisa lá, né? Mas Eh, aí assim, tem como eu criar um uma única virtual que e passar propriedades adicionais ali assim para separar custos, por exemplo, eh repositórios, eh eh tribos, né, para para segregar os custos aí,

**Nedenilson João Borges:** Entendi.

**Aurelio Saraiva:** assim, como é que funciona essa esse ponto

**Nedenilson João Borges:** O como que a gente faz?

**Aurelio Saraiva:** aí?

**Nedenilson João Borges:** a gente faz por tribo, pro time,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** tá? E e o time ele pode ter vários agentes que eu vou te dar um exemplo aqui, eh,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** Factory Collector. Cada agente dele tem uma chave, então a gente consegue separar por chave o custo,

**Aurelio Saraiva:** Ah, tá. É, seria,

**Nedenilson João Borges:** por chave.

**Aurelio Saraiva:** seria o contrário, né? Eu teria uma única chave paraa empresa inteira.

**Nedenilson João Borges:** É,

**Aurelio Saraiva:** É uma única chave paraa empresa inteira,

**Nedenilson João Borges:** aí não,

**Aurelio Saraiva:** né? E, e aí é vai mudando de acordo com o repositório que tá rodando,

  
  

### **00:06:52**

  

**Nedenilson João Borges:** aí você parar por,

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** né? É, aí eu já não sei como que você, eu teria que fazer outro gráfico, mas eu acho que dá para separar.

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** Eu teria que fazer outro, pensar em fazer outro gráfico, porque o que a gente consegue hoje é separar, a gente separa como se fosse assim, cada chave é um agente e esse agente, essa chave tá dentro de um de um time, de uma BU.

**Aurelio Saraiva:** Угу.

**Nedenilson João Borges:** Aí a gente consegue separar esse time tem cinco chave e cada chave que é um agente gastou tanto. Então isso a gente consegue saber. Agora uma única chave você passar tags. Eu não sei porque a gente não testou algo do tipo desse tipo,

**Aurelio Saraiva:** Aham.

**Nedenilson João Borges:** tá?

**Aurelio Saraiva:** Tá.

**Nedenilson João Borges:** Porque você quer,

**Aurelio Saraiva:** Porque seria mais ou menos isso aí,

**Nedenilson João Borges:** você quer só

**Aurelio Saraiva:** né? É porque eh porque na verdade é a única gente que pode rodar em múltiplos projetos que

**Nedenilson João Borges:** eh

**Aurelio Saraiva:** acredita eh eu ter que separar uma uma virtual aqui,

  
  

### **00:07:52**

  

**Nedenilson João Borges:** projeto

**Aurelio Saraiva:** né, para cada repositório, né,

**Nedenilson João Borges:** aí já tá

**Aurelio Saraiva:** a gente tá falando que quero ver vocês gerenciarem aí 500 virtual key

**Nedenilson João Borges:** muito

**Aurelio Saraiva:** diferente e ter que configurar isso em cada repositório, né? Aí é, vocês vão perder

**Nedenilson João Borges:** é não, aí não, aí não vai valer a pena. Eu posso pensar,

**Aurelio Saraiva:** o

**Nedenilson João Borges:** a gente pode teste, porque eu sei que ele aceita alguns. Se você jogar, deixa eu ver aqui, se eu vir para cá, deixa eu ver aqui. Tem uma parte aqui. Ai, ai, cadê? Aqui que tem tags. De repente a gente conseguir taguear isso.

**Aurelio Saraiva:** Mhm.

**Nedenilson João Borges:** Você tem uma única chave, tudo bem? Vou ter lá e depois vou tentar separar por tags. A gente pode tentar fazer um processo desse. Eu nunca fiz, tá? Eu tô falando assim porque eu nunca fiz,

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** mas eu sei que dá para fazer tipo um para guiar aqui e como que como que é

  
  

### **00:08:55**

  

**Aurelio Saraiva:** É, aí talvez criar um um relat relatório,

**Nedenilson João Borges:** passado?

**Aurelio Saraiva:** né? Criar o relatório por repositório, né? Quanto cada repositório consumiu,

**Nedenilson João Borges:** Sim,

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** porque aí o que que eu aí no caso no meu no meu relatório aqui eu adicionaria eh a chave e os tags, né? Cada tagia o seu repositório, no caso, né?

**Aurelio Saraiva:** M.

**Nedenilson João Borges:** Mais ou menos isso. Podemos pensar, cara, podemos fazer um teste aí. Pelo menos em algum local em stage, não sei, ou algo do tipo.

**Aurelio Saraiva:** É,

**Nedenilson João Borges:** É que o repositório vai dar na mesa,

**Aurelio Saraiva:** eu eu não tenho o o LM tá aberto paraa

**Nedenilson João Borges:** né?

**Aurelio Saraiva:** web.

**Nedenilson João Borges:** Não, ainda não.

**Aurelio Saraiva:** Não é, eu preciso dar aberto para web para se ele rodar no

**Nedenilson João Borges:** Ah, doit, isso que eu tava vendo,

**Aurelio Saraiva:** git.

**Nedenilson João Borges:** eu tô vendo até com o Paulo pra gente liberar, mas ele ia liberar por, eu acho que era, eu não, eu não conheço muito bem, lá na Crow deferir via IP.

  
  

### **00:09:59**

  

**Nedenilson João Borges:** Aí cada projeto,

**Aurelio Saraiva:** Mhm.

**Nedenilson João Borges:** cada, se eu tiver falando bem canto, tá? Mas, tipo assim, a gente estava tentando pro pro N8N, aí ele ia pegar o IP do N8N para ele fazer essa esse link. Então, e eu acho que era esse o processo. O GitHub não saberia como ia ser no sentido

**Aurelio Saraiva:** Uhum. É, não tem uma lista de IP também, né?

**Nedenilson João Borges:** de É isso aí.

**Aurelio Saraiva:** Dá para liberar, né?

**Nedenilson João Borges:** Provavelmente lá Paulo ia fazer essa liberação via os IPs do GitHub para bater no L. Aí você poder usar os modelos,

**Aurelio Saraiva:** Tá beleza. É,

**Nedenilson João Borges:** quer dizer,

**Aurelio Saraiva:** por enquanto não vai dar para É,

**Nedenilson João Borges:** é coisas que é coisa que não tem nada feito ainda.

**Aurelio Saraiva:** então tem várias coisas aqui para analisar ainda, né? Tem a liberação da Lim para testar, né? Tem a validação das tags aqui, como é que funcionaria o relatório. E o terceiro ponto é o quanto que o Lightel Lim aguentaria

**Nedenilson João Borges:** Sim.

  
  

### **00:10:58**

  

**Aurelio Saraiva:** sem repositórios codando ao mesmo tempo, simultaneamente.

**Nedenilson João Borges:** É,

**Aurelio Saraiva:** Porque assim,

**Nedenilson João Borges:** é uma boa.

**Aurelio Saraiva:** porque não porque não é não é chat, né? Eh,

**Nedenilson João Borges:** OK.

**Aurelio Saraiva:** eu tô falando de desenvolvimento automatizado 100% autônomo em repositórios,

**Nedenilson João Borges:** OK.

**Aurelio Saraiva:** né?

**Nedenilson João Borges:** É verdade. Eu eu tinha pensado nisso, mas meu Deus, é coisa para caraca.

**Aurelio Saraiva:** É por isso,

**Nedenilson João Borges:** É,

**Aurelio Saraiva:** por isso que eu me conectei diretamente a Brock,

**Nedenilson João Borges:** vamos a

**Aurelio Saraiva:** né? Porque a WS suporta, né?

**Nedenilson João Borges:** É tem

**Aurelio Saraiva:** Né? Assim.

**Nedenilson João Borges:** máquinas.

**Aurelio Saraiva:** É, mas eu vou eu vou também investigar um pouquinho na WS como é que eu faço também para segregar os custos lá de uma forma que eu consiga separar também. Às vezes se eu conseguir fazer lá, não vale a pena eu conectar isso no no L só pra gente agregar o custo.

**Nedenilson João Borges:** Hum.

**Aurelio Saraiva:** Eu vou aumentar a complexidade do time de dev para gerenciar algo que é

  
  

### **00:11:47**

  

**Nedenilson João Borges:** É,

**Aurelio Saraiva:** infraestrutura.

**Nedenilson João Borges:** é isso. É verdade. Entendi. É,

**Aurelio Saraiva:** M.

**Nedenilson João Borges:** agora lá dentro do Light do da bed rock. Só que eu não sei te dizer se é possível fazer isso, essa parte de tagar,

**Aurelio Saraiva:** Ah,

**Nedenilson João Borges:** separar pro tags.

**Aurelio Saraiva:** tranquilo. Eu vou,

**Nedenilson João Borges:** Eu acho que dá.

**Aurelio Saraiva:** eu vou, eu é, eu vou eu vou eu vou dar uma investigada aqui,

**Nedenilson João Borges:** Eu acho que dá.

**Aurelio Saraiva:** aí depois eu te aviso,

**Nedenilson João Borges:** Tá.

**Aurelio Saraiva:** então.

**Nedenilson João Borges:** Não. Beleza. Só vou avisar o Alê que eu que eu conversei com você.

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** Mas é que o FE tá de férias também, então, mas essa parte de custo é dessa forma que a gente eh organizou, né? Talvez tenha alguma coisa para melhorar, mas é dessa forma que a gente consegue ver os custos do Light

**Aurelio Saraiva:** Uhum.

**Nedenilson João Borges:** LRM,

**Aurelio Saraiva:** Tá bom. Não, fechou. Então eu vou investigar aqui.

**Nedenilson João Borges:** tá?

**Aurelio Saraiva:** A vida.

**Nedenilson João Borges:** Tá bom. Obrigado, hein, Valera. Valeu, tá.

  
  

### **A transcrição foi encerrada após 00:12:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr