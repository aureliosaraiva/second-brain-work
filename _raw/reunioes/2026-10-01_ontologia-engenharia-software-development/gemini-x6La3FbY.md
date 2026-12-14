# **ð Observações**  

 out. 1, 2026

## **Ontologia Engenharia & Software Development**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Ontologia Engenharia & Software Development](https://calendar.google.com/calendar/event?eid=M2I4dDZqZ2FqZWV2azJ1bjc3cm8zdmRsNnIgZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?usp=drive_web&tab=t.iv3df23y66ag) [Gravação](https://drive.google.com/file/d/1TxnH2DDMHpb6Ppi7-IxiniA8yIAkagkk/view?usp=drive_web) 

  
  

### **Resumo**

Reunião de alinhamento com apresentação de rascunho de engenharia e definição de consolidação de documentos.  
  
**Estrutura inicial de engenharia**  
Apresentação do rascunho inicial detalhando divisões de produto e engenharia com alocação de papéis para arquitetura e desenvolvimento.  
  
**Integração com o Backstage**  
Definição de listar apenas componentes principais no documento principal e direcionar consultas detalhadas para o Backstage.  
  
**Fluxo de consolidação**  
Decisão de que múltiplos arquivos produzidos separadamente serão reunidos e processados para gerar dois documentos finais unificados.

  
  

### **Decisões**

## **Alinhada**

  - **Abordagem para listagem de catálogos** Ficou acordado listar apenas os principais blocos de catálogos no documento e direcionar o restante para o MCP do Backstage.
  - **Manutenção da desambiguação automática de termos** Decidiu-se manter a estrutura e a desambiguação automática de terminologias de engenharia geradas pelo plugin.
  - **Processo de outputs separados e consolidação** Acordou-se produzir saídas separadas por cada integrante e consolidá-las posteriormente por Aurélio utilizando um documento compartilhado.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan, Ana Lucia, Aurelio Saraiva\] Expandir tópicos: Expandir os blocos de arquitetura e desenvolvimento de software detalhando os níveis dentro de cada tópico no documento de referência.
  - \[Aurelio Saraiva\] Consolidar arquitetura: Consolidar os três outputs de arquitetura produzidos individualmente em um único documento final após a revisão do grupo.
  - \[Eduardo Maçan, Ana Lucia, Aurelio Saraiva\] Organizar outputs: Inserir os outputs brutos individuais no documento compartilhado para permitir a análise lado a lado.

  
  

### **Detalhes**

  - **Abertura da reunião e contexto de horário de trabalho**: Marcos Masuchi e Aurelio Saraiva iniciam a chamada conversando sobre o horário tardio da reunião, por volta de 20h30, com Aurelio Saraiva mencionando cansaço e dores de cabeça por estar trabalhando continuamente desde 13h00. Eduardo Maçan junta-se à chamada e pontua que o fuso horário de Aurelio Saraiva faria com que um trabalho noturno conjunto após o jantar de Marcos Masuchi equivalesse a 3h00 da manhã para Aurelio Saraiva. Aurelio Saraiva comenta também sobre a rotina de sono de sua filha, que passou a dormir às 22h00 em vez das 20h00 ([00:01:20](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.d0j0vq6u27p)).
  - **Alinhamento sobre a estrutura inicial e rascunho de engenharia**: Eduardo Maçan relata que enviou seu trabalho inicial para Marcos Masuchi após constatar que havia sobreposição de escopo em engenharia se trabalhassem em linhas separadas ([00:02:15](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.ayunsoysd359)). Marcos Masuchi compartilha a tela de um documento montado por ele e Ricardo, detalhando as divisões iniciais do rascunho: as áreas de Produto foram trabalhadas por Carol, Igor e Daniel (cobrindo Product Management, Portfolio Management, Tribos e Squads), enquanto a divisão de Engenharia envolve Engenharia, Arquitetura, Infosec, Foundation, Software, Dados, Plataforma e Factory. Marcos Masuchi também reitera o alinhamento de papéis acordado com Ricardo via chat: Eduardo Maçan, Ana Lucia e Aurelio Saraiva ficam responsáveis pelo bloco de Arquitetura, e Aurelio Saraiva assume centralmente o desenvolvimento de software ([00:03:56](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.yg3j5ilrmy0h)).
  - **Estratégia de detalhamento dos blocos e índices de documentação**: Aurelio Saraiva e Eduardo Maçan propõem que não se deve alterar a estrutura base existente, mas sim aprofundar e expandir os níveis hierárquicos inferiores (como criar subitens 2.1.3.1 e 2.1.2) a partir do índice de partida ([00:05:07](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.vqoo57ss2xq9)). Eduardo Maçan acrescenta que estava criando um índice próprio baseado na sua visão da organização de originação e que agora vai converter essa visão para a hierarquia do documento principal ([00:05:53](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.ea3ii76b0v7t)).
  - **Manejamento de catálogos e integração com o Backstage**: Aurelio Saraiva destaca que a Creditas possui mais de 800 projetos, cada um com especificações próprias, tornando inviável detalhar tudo no documento estático. Aurelio Saraiva sugere listar apenas os blocos e componentes principais no documento e direcionar as consultas detalhadas para o MCP do Backstage, onde informações sobre criticidade, propósito, times responsáveis e linguagens são mantidas atualizadas ([00:06:41](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.3s4nk7a14jdk)). Eduardo Maçan concorda, citando seu estudo inicial focado apenas no core de autos e ferramentas de orquestração como o Temporal, a fim de evitar a criação de um documento extenso que se tornaria rapidamente uma fotografia defasada ([00:07:47](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.hqxnehu4w2g0)).
  - **Formatos de saída do plugin e ruídos de marcação**: Marcos Masuchi orienta a equipe sobre o comportamento do plugin utilizado na documentação, explicando que o arquivo final apresenta ruídos iniciais no formato \`.yml\` (semelhantes a marcas de camada semântica e indexadores) e divide seções em subseções como "definição", "o que é", "o que não é" e "perímetro" ([00:07:47](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.hqxnehu4w2g0)). Marcos Masuchi informa que estes ruídos serão limpos na consolidação final, mas autoriza o time a fazer ajustes manuais prévios caso se sintam mais confortáveis ([00:08:57](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.2ab6zk267ca)).
  - **Tratamento de ambiguidades e terminologias de engenharia**: Aurelio Saraiva questiona como lidar com a ambiguidade de termos técnicos recorrentes em engenharia que possuem significados sobrepostos dependendo do contexto, tais como "componente", "aplicação", "contêiner" e "repositório" ([00:08:57](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.2ab6zk267ca)). Marcos Masuchi pontua que a estrutura do plugin atua justamente para desambiguar esses termos ao explicitar definições e perímetros, orientando Aurelio Saraiva a manter o padrão do plugin ([00:09:54](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.f5tga4bjomet)). Aurelio Saraiva confirma que abordará os termos mais críticos do dia a dia da equipe sem se aprofundar em terminologias secundárias, ao que Marcos Masuchi concorda, ressaltando que essa desambiguação também alimentará a camada semântica futuramente ([00:10:38](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.f4ve0yjjgnd2)).
  - **Estratégia de consolidação de documentos e fluxo de merge**: A equipe debate a dinâmica de trabalho, com Eduardo Maçan apontando que, como ele, Ana Lucia e Aurelio Saraiva usam agentes e clouds próprios, a produção resultará naturalmente em três arquivos de saída distintos. Aurelio Saraiva e Eduardo Maçan defendem que cada um trabalhe em seu próprio documento para refletir visões específicas do negócio (com Eduardo Maçan focado em originação, Ana Lucia cobrindo risco e banking, e Aurelio Saraiva atuando de forma transversal) ([00:11:23](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.y6edef2i4zp6)). Ficou acordado que Eduardo Maçan, Ana Lucia e Aurelio Saraiva colarão seus outputs brutos em abas separadas de um documento compartilhado já existente e, em seguida, Aurelio Saraiva processará os três textos em seu próprio Cloud para gerar a consolidação final unificada em dois documentos (um de Arquitetura e um de Desenvolvimento de Software) para revisão com Marcos Masuchi ([00:13:09](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.xtgop1tcfvkj)).
  - **Encerramento da reunião**: Eduardo Maçan confirma a gravação do trecho final da reunião e a disponibilidade da transcrição, enquanto Aurelio Saraiva confirma que possui suas anotações no Notion. Eduardo Maçan agradece os esclarecimentos trazidos por Marcos Masuchi e os participantes despedem-se encerando a sessão ([00:13:57](https://docs.google.com/document/d/19eJXQx0GBlBeB_w2yZOJym8c4FujOr8IJFYx6La3FbY/edit?ouid=108913238464406425154#heading=h.p0mp86r3vrfu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=L0Q8qIZBBRuNPc7V43SsDxIOOBEQAjIGCIoCIAAYAwg&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 1, 2026

## **Ontologia Engenharia & Software Development - Transcrição**

### **00:01:20**

  

**Marcos Masuchi:** Fala, Aurélio,

**Aurelio Saraiva:** E aí, Muk?

**Marcos Masuchi:** beleza?

**Aurelio Saraiva:** Bom,

**Marcos Masuchi:** E aí, batendo pino já essa hora, cara? 8:30 da noite aí.

**Aurelio Saraiva:** nossa, não,

**Marcos Masuchi:** Essa hora já é f\*\*\*

**Aurelio Saraiva:** já tô com Não,

**Marcos Masuchi:** para trabalhar, né?

**Aurelio Saraiva:** já tô com dor de cabeça já, cara. Para mim essa aqui é a última e já era. Só só amanhã.

**Marcos Masuchi:** É, cara, quando eu trabalho essa hora, eu eu preciso parar, jantar, fazer umas coisas e depois eu consigo voltar até. Mas só vou direto.

**Eduardo Maçan:** aqui.

**Aurelio Saraiva:** Não, eu tô aqui desde a uma já, né, trabalhando direto assim. E aí, Masu,tudo bom?

**Eduardo Maçan:** Tudo bem? Tá.

**Marcos Masuchi:** E aí,

**Eduardo Maçan:** O Aurélio quer continuar trabalhando mais à noite. É isso.

**Aurelio Saraiva:** Eh, não, na verdade essa aqui já era.

**Marcos Masuchi:** sua filha tá dormindo já, orando?

**Aurelio Saraiva:** Não, não tá dormindo. Ultimamente tá mudando o patrão no sono dela. Tá indo dormir 10 da noite.

  
  

### **00:02:15**

  

**Marcos Masuchi:** Ih, cara, é ruim, hein?

**Aurelio Saraiva:** É, ela ia dormir às 8,

**Eduardo Maçan:** Eu cheguei,

**Aurelio Saraiva:** agora tá tá dormindo às 10.

**Marcos Masuchi:** Tem que manter a rotina.

**Eduardo Maçan:** eu cheguei aqui, eu ouvi você falando de que, ah, eu tô trabalhando desde a uma e o Masufalando: "Eu posso voltar depois do jantar?" Falei: "Putz, se eles tivessem falando de trabalhar juntos depois do jantar do Masuchi,é provavelmente 3 da manhã do do Aurélio.

**Aurelio Saraiva:** Ah, e só, né? Aí não dá, né?

**Eduardo Maçan:** Mas então, ô, Mazu, eu tomei a liberdade de mandar lá para você o que eu tava fazendo. Eu não, eu não tinha visto aquela trad no Prodtech e o daí eu descobri que o Aurélio acho que era na luta também, não. Eh, e aí a gente tava vendo que tinha muita coisa ali e tinha muita coisa ali de de

**Marcos Masuchi:** Que bom, que legal.

**Eduardo Maçan:** engenharia que a gente, se a gente fosse fazer em linhas separadas, a gente ia acabar eh sobrepondo,

**Marcos Masuchi:** Tá bom. Vamos lá.

  
  

### **00:03:09**

  

**Eduardo Maçan:** né? Então, aí é só para ter certeza ali que a gente o que a gente acabou entendendo que aquele rascunho é o ponto de partida.

**Aurelio Saraiva:** Ab.

**Marcos Masuchi:** Eu vou abrir aqui.

**Aurelio Saraiva:** Quer abrir ele pra gente é mais fácil

**Marcos Masuchi:** Vou abrir. Vamos, vamos falar em cima do documento. É, deixa eu abrir aqui pra gente não ficar. Pera aí, deixa eu já, eu vou abrir aqui.

**Aurelio Saraiva:** que essa hora,

**Marcos Masuchi:** Já tô no canal.

**Aurelio Saraiva:** essa hora minha cabeça não já não funciona mais com imaginação mental.

**Marcos Masuchi:** É.

**Eduardo Maçan:** Eh, mas só o que eu descrevendo o que o que eu interpretei ali, que esse rascunho seria o ponto de partida, a gente tinha ali era aer de diferentes blocos, eh, eu,

**Marcos Masuchi:** Ó,

**Eduardo Maçan:** Ana Luciae o Aurélio no bloco de arquitetura e que a gente expandiria a partir daí.

**Marcos Masuchi:** isso é expandiria. Ah, eh, deixa eu voltar aqui, ó.

**Eduardo Maçan:** Tá bom.

**Marcos Masuchi:** Que o que que a gente que que a gente fez aqui?

  
  

### **00:03:56**

  

**Marcos Masuchi:** Montei isso aqui junto com junto com o Ricardo, tá? A gente montou essa essa versão inicial, então tem produto de vocês estão vendo aí, eu tô mexendo na tela, não tô vendo vocês,

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** Sì.

**Marcos Masuchi:** tá?

**Eduardo Maçan:** sim.

**Marcos Masuchi:** Produto. Aí a Carol tava montando esse produto. Productement, a Carol e o Igor. Portfolio management, o Daniel montou. Tribos e squads, o Igor montou. Aí, beleza. Aí a gente vinha com engenharia. Então, arquitetura, infosec, foundation, software, dados, plataforma, factory. Beleza? Aí, eh, deixa eu só, vocês têm esse documento ainda. Deixa eu só parar de compartilhar só para pegar o o os nomes aqui que eu tinha combinado com com o Ricardo,

**Eduardo Maçan:** Temos

**Marcos Masuchi:** que era isso aqui, ó. Eh, vou mandar no chat aí para cada para cada uma dessas áreas ficou combinado isso. Então, então você Maçanna Ana Luciae Aurélio, arquitetura era isso mesmo. E aí desenvolvimento de software o Aurélio. Então, eh, voltando aqui, então, a arquitetura seriam vocês três e aí vocês combinam, né, como que como que vocês acham melhor e a desenvolvimento do software concentrado no Aurélior.

  
  

### **00:05:07**

  

**Marcos Masuchi:** E aí eram esses tópicos que estavam aqui. Aí o próprio próprio Ricardo colocou lá que vocês têm liberdade para para mexer. Eu só acho estranho mexer completamente, não tem nenhum elemento do que tá aqui. Eh,

**Eduardo Maçan:** Não, pois é.

**Marcos Masuchi:** mas vocês têm liberdade para para fazer da forma que vocês acharam melhor.

**Aurelio Saraiva:** Não,

**Eduardo Maçan:** É,

**Aurelio Saraiva:** não. Ah,

**Eduardo Maçan:** é porque

**Aurelio Saraiva:** eu acho que não é nem de mexer na na diferença aqui, tá? Eu diria que é eh descer mais níveis dentro de cada um deles, sabe?

**Marcos Masuchi:** Hum,

**Aurelio Saraiva:** É isso que eu di,

**Eduardo Maçan:** isso eu também.

**Aurelio Saraiva:** por exemplo, arquitetura,

**Marcos Masuchi:** tranquilo.

**Aurelio Saraiva:** integração, orquestação, eu poderia ter um o item 2.1.3.1, arquitetura,

**Marcos Masuchi:** Deve,

**Aurelio Saraiva:** 2.1.2, por exemplo, coisas assim, sabe?

**Marcos Masuchi:** deve. Sim. Perfeito.

**Eduardo Maçan:** Então, e era isso que eu queria dizer também, a gente pegar cada a gente pegar esses blocos, então no bloco de arquitetura,

**Marcos Masuchi:** E mergulhar,

**Eduardo Maçan:** eu na lua eélio,

  
  

### **00:05:53**

  

**Marcos Masuchi:** expandir para baixo.

**Aurelio Saraiva:** M.

**Eduardo Maçan:** a gente expandiria a partir desse índice,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Perfect.

**Eduardo Maçan:** tá? Yeah. É,

**Marcos Masuchi:** Perfeito.

**Eduardo Maçan:** é porque a gente, o que você viu lá era eu fazendo o meu próprio índice a partir da minha visão da organização que tá

**Marcos Masuchi:** Sim. Vocês não tinham visto isso aqui.

**Eduardo Maçan:** comigo.

**Marcos Masuchi:** É,

**Eduardo Maçan:** Então assim, na verdade é o que eu ia até fazer é ver o que dali que eu tava fazendo que se converte nessa nessa hierarquia aqui.

**Marcos Masuchi:** sim. Aí, ó, Aurélio, software é isso aqui, tá? Mas óbvio, você expande aí da forma que você achar melhor também.

**Aurelio Saraiva:** Não, tranquilo. Eu acho que a gente vai meio que fazer. nós eh três vão fazer os dois blocos ali praticamente, tá? Mas aí o uma outra dúvida ali, por exemplo, tem a parte de catálogos ali, tá? Eh, catálogos, na minha visão, eu acho bem viável a gente colocar as informações ali, tá?

  
  

### **00:06:41**

  

**Aurelio Saraiva:** A gente tá falando que a gente tem mais de 800 projetos, né, na Creditas? Cada um com informação diferente, tá? Eu acho o que que eu eu sugeriria, tá? a gente talvez listar o o que que são os principais blocos assim que são cham mais atenção e o restante o ideal é a gente apontar pro MCP do backstage, tá? Que é, cara, se alguém quiser alguma coisa sobre o catálogo, né, isso tá no no backstage atualizado, sabe, lá. Eh, e não aqui, porque esse documento vai ficar sempre desatualizado, porque esse negócio tá sempre mexendo o tempo inteiro, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Aí lá tem a criticidade, tem o propósito, tem que é o time que é responsável pel aquela aplicação, né? Tem cara, tem todos os detalhes lá sobre estécinguagem, isso tá tudo no backstage. Eu acho que faz mais sentido a gente coletar essa informação lá, né, quando for preciso,

**Marcos Masuchi:** Beleza.

**Aurelio Saraiva:** no caso,

**Marcos Masuchi:** M.

**Aurelio Saraiva:** consultar do que a gente ter isso aqui que vai ficar desatualizado, né?

**Eduardo Maçan:** Tanto que para evitar cair nessa nessa documentação extensa que que vai ser uma fotografia só.

  
  

### **00:07:47**

  

**Eduardo Maçan:** Eu tava naquele meu primeiro estudo, eu tava colocando só os principais ali, uma descrição do que é o core em altos, do que é o o produto que a gente usa para orquestração ali, tipo temporal, colocando só as coisas que eu considerava grandes blocos, grande coisas que seriam interessantes que todo mundo soubesse que existe e que provavelmente não sofreriam grandes mudanças bruscas ali. É porque eu concordo com Aurélio, a gente tem coisa para caramba para se for pr colocar num documento com tudo.

**Marcos Masuchi:** Não, beleza, tranquilo, concordo. Funciona.

**Aurelio Saraiva:** Ja.

**Eduardo Maçan:** Aí eu falei pro que ia gravar,

**Marcos Masuchi:** Deixa eu só,

**Eduardo Maçan:** esqueci de gravar.

**Marcos Masuchi:** deixa eu só aproveitar só, só aproveitar e falar um negócio para vocês. O plugin final, ele ficou com um ruído que eu não eu não gostaria que ele saísse no produto

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** final, mas mesmo se eu não falasse isso para vocês, não tem problema, tá? Porque eu depois eu quando eu for juntar tudo, eu vou fazer uma uma limpeza no nos arquivos. Mas só para vocês saberem, ele vai aparecer uma parte, uns como se fosse uns indexadores, parecido com camada semântica, já uns iam.L no início.

  
  

### **00:08:57**

  

**Marcos Masuchi:** Eu não preciso disso, tá? vocês vão ver que ele vai começar a puxar esse esse esse negócio e cada uma das sessões ele vai começar a querer quebrar por subsessões,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** que é definição, o que é, o que não é, perímetro. Eh, eu também não preciso dessas aberturas, embora tem e embora é útil isso, porque definição é importante ter definição, é importante ter o perímetro. Então, só para vocês entenderem que no final das contas vocês podem deixar do jeito que ficar, tá? Não tem problema nenhum, porque depois eu limpo. Mas se vocês já se sentirem eh mais confortáveis, vocês mesmos irem mexendo nisso, fiquem à vontade, tá?

**Aurelio Saraiva:** Так. Aí nessa linha, uma dúvida. Eh, como é que a gente deveria tratar ambiguidade, tá? Em engenharia, tá? A gente tem várias ambiguidades de de terminologias que significam as mesmas coisas, né? E cada um vai usando isso em vários contextos, tá? por exemplo, componente,

**Marcos Masuchi:** Boa.

**Aurelio Saraiva:** componente, aplicação, contêiner, cara,

**Marcos Masuchi:** Catálogo,

  
  

### **00:09:54**

  

**Aurelio Saraiva:** é no final é é assim,

**Marcos Masuchi:** repositório.

**Aurelio Saraiva:** não necessariamente é a mesma coisa, só que no final do dia, quando todo mundo fala assim: "Ah, um componente, há uma aplicação, um repositório, todo mundo tá falando da mesma coisa".

**Marcos Masuchi:** Então, então, Aurélio, então você você acabou de fazer eu mudar a minha a minha visão. Na verdade, o plugin está perfeito, porque o que ele faz é exatamente isso. Ele desambígua.

**Eduardo Maçan:** Ja.

**Marcos Masuchi:** Então, cara, não mexa, deixa assim, porque você vai ver que tem uma hora que ele vai, ele vai desambiguar. Ele vai falar o que é, o que não é, ele vai falar do termo.

**Aurelio Saraiva:** Tá perfeito.

**Marcos Masuchi:** Então, deixa.

**Aurelio Saraiva:** Tá legal. Porque eu acho que eh aqui pelo menos em em tecnologia,

**Marcos Masuchi:** Eh,

**Aurelio Saraiva:** tá,

**Marcos Masuchi:** é,

**Aurelio Saraiva:** cara, a gente vai ter bastante termos,

**Marcos Masuchi:** é importante.

**Aurelio Saraiva:** né, que são bem às vezes são genéricos e mudam de de uma pessoa para outra, né?

**Marcos Masuchi:** É. E que e cara, só um debate assim, um minutinho sobre isso.

  
  

### **00:10:38**

  

**Marcos Masuchi:** Acho que não tem não temos gastar mais tempo.

**Eduardo Maçan:** Claro.

**Marcos Masuchi:** Concordo 100% com você. Vamos deixar assim. Sto até arrependido das pessoas que eu pedi para tirar das outras funções e BIOS, mas não tem problema porque lá é menos importante. Mas de alguma forma essa questão da desambiguação de termo, a gente tá, a gente vai colocar isso na camada semântica depois também, mas eu acho que não tem prejuízo nenhum deixar aqui.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Eu acho que fica até melhor.

**Aurelio Saraiva:** Tá. Então beleza.

**Marcos Masuchi:** Acho que fica melhor.

**Aurelio Saraiva:** Eu vou eu vou eu vou eu vou eu vou colocar o que o que eu acho que são, cara mais crítico tá no dia a dia de todo mundo aqui, tá? Eu não vou entrar tanto no detalhe de outros termos, eu vou pegar só o que é básico,

**Marcos Masuchi:** Ah,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** você vai ver que vai aparecer já o que essa desambiguação de termos.

**Aurelio Saraiva:** Sim, sim.

**Eduardo Maçan:** E então esse eu acho que mesmo assim a gente vai acabar tendo três documentos diferentes que depois vai você vai ter que dar uma um merge ali, porque eh a menos que a gente combine de fazer um documento só e entregar,

  
  

### **00:11:23**

  

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Eu, mas eu acho estranho vocês três fazerem três três documentos,

**Eduardo Maçan:** o que eu acho que vai ser mais difícil.

**Marcos Masuchi:** porque só se vocês simularem a forma como vocês estão distribuídos em funções, porque eu vejo que o Aurélio Orel é mais cross, né? Aurélio tem uma responsabilidade mais corosa. Então o documento do Aurélio ele devia conversar com Maçã e com Nalu. Agora você e Ana Lucia,não, como vocês têm estão separados em Vai,

**Eduardo Maçan:** Sim,

**Marcos Masuchi:** tô fal falar grosseiramente aqui originação e pós-ordiginação,

**Eduardo Maçan:** sim, sim, sim,

**Marcos Masuchi:** mas assim, se vocês mandarem três documentos, eu vou juntar depois.

**Eduardo Maçan:** tá. Não,

**Aurelio Saraiva:** Ja.

**Eduardo Maçan:** porque porque o no caso de arquitetura, o Aurélio tem uma visão muito cross da arquitetura da Acreditas como um todo. Eu tenho uma visão mais da parte da originação. Eu não sei o que acontece lá com Risk, com banking lá. Isso a Ana Luciatem. Mas no final das contas são três visões, né? E a gente não e e cada um de nós vai estar trabalhando com o seu próprio plugin no seu próprio cloud.

  
  

### **00:12:19**

  

**Eduardo Maçan:** Então, invariavelmente, a gente vai acabar produzindo três outputs. É isso que é o meu ponto.

**Aurelio Saraiva:** É, então minha minha minha opinião, tá? Eh, eu acho que deveria ser três output diferente, tá? Claro, a gente pode se conversar ali algumas coisas,

**Marcos Masuchi:** Угу.

**Aurelio Saraiva:** mas eu acho que deveria ser três outputs diferente, tá? Cada um com uma visão mesmo. A sua visão é essa, tá? A minha é essa, da Ana Luciaessa. Depois a gente converge isso aí e tenta e tenta fechar, sabe? Eu acho que a no primeiro exercício de construção do documento, eu acho que talvez faça jeito a gente construir três separados, tá? Eh,

**Eduardo Maçan:** Mhm.

**Aurelio Saraiva:** e depois a gente tentar convergir até pra gente pegar pegar até e eh cara,

**Eduardo Maçan:** Sì.

**Aurelio Saraiva:** qual que é a nossa terminologia sobre o papel do Principe do STP ali, por exemplo, que tava ali no documento, né, cara? Eh, a sua visão é diferente da Lua e é diferente da minha. Então, eu acho que é legal pegar uma visão separada,

  
  

### **00:13:09**

  

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** sem interferências, né, e depois juntar e a gente só visambiguar, né? Não sei.

**Eduardo Maçan:** É,

**Aurelio Saraiva:** Aí aí trabalho com açúc,

**Eduardo Maçan:** mas é é porque assim,

**Aurelio Saraiva:** né? Пош.

**Eduardo Maçan:** não, pois é, porque assim,

**Marcos Masuchi:** Ja.

**Eduardo Maçan:** a gente invariavelmente vai ter que vai acabar fazendo isso, porque como cada um vai usar seu próprio agente para preencher e fazer a iteração, eh, a gente não vai ter como compartilhar isso durante o desenvolvimento. Vai, a gente vai ter que pegar três outputs e dar um jeito de fazer o merde. Era só isso que eu tava apontando ali, porque a gente não tem um uma maneira de trabalhar na no mesmo output, os três ao mesmo tempo em paralelo.

**Aurelio Saraiva:** Tá. O que o que eu posso é o que eu posso fazer,

**Eduardo Maçan:** A gente tem que fazer o merge.

**Aurelio Saraiva:** tá? Assim, a gente pode trabalhar os três, tá separado. A gente pega o output dos três e eu coloco aqui no meu cloud aqui, ele faz um, ele faz um merge de tudo, né?

  
  

### **00:13:57**

  

**Aurelio Saraiva:** E aí,

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** eh, aí eu compartilho com você, comal pra gente revisar, se quiserem.

**Eduardo Maçan:** boa. Acho que a gente a gente já começou um documento com abas lá, né? Que eu pus aquele meu primeiro exercício na na aba maçã. Na Lu também colocou um começou escrever o dela ali. A gente pode pegar nosso output bruto, colocar nesse documento pra gente poder dar uma olhada lado a lado e aí você que faz essa consolidação pro seu Cloud.

**Aurelio Saraiva:** Fechou então.

**Eduardo Maçan:** Pode ser.

**Marcos Masuchi:** Você tá falando comigo?

**Eduardo Maçan:** Funciona, Masuchi.Acho que não,

**Marcos Masuchi:** Desculpa, cara. Eu tava respondendo um negócio aqui.

**Eduardo Maçan:** eu eu não é porque aí a gente a gente tem nós três ali um

**Marcos Masuchi:** Pode ser com a Orurélio consolidar.

**Eduardo Maçan:** documento compartilhado onde a gente tava já eh mostrando um pro outro o que a gente tava fazendo.

**Marcos Masuchi:** Tá bom.

**Eduardo Maçan:** Aí eu falei assim, vamos usar esse documento nós três, a gente coloca as três outputs separado e aí o Aurélio pode fazer a consolidação e aí sai um

**Marcos Masuchi:** Tá bom, fechou.

**Eduardo Maçan:** só para você

**Marcos Masuchi:** É, e no caso vão ser dois, né? Porque tem de arquitetura e tem de desenvolvimento de software.

**Eduardo Maçan:** assim.

**Marcos Masuchi:** Fechou? Tá, funciona.

**Eduardo Maçan:** Beleza, então eu consegui gravar o o finalzinho aqui.

**Marcos Masuchi:** Tomou.

**Eduardo Maçan:** Pode ver também, mas vai a transcrição para ela.

**Marcos Masuchi:** Beleza.

**Aurelio Saraiva:** Tá tranquilo. De qualquer coisa também tenho aqui o eu tenho o no aqui também.

**Marcos Masuchi:** Qualquer Valeu,

**Eduardo Maçan:** Valeu pelo esclarecimento aí,

**Marcos Masuchi:** pessoal.

**Eduardo Maçan:** Masuchi.

**Marcos Masuchi:** Imagina. Valeu. Falou.

**Eduardo Maçan:** Ciao.

**Aurelio Saraiva:** Valeu,

**Marcos Masuchi:** Co?

**Eduardo Maçan:** Ciao.

  
  

### **A transcrição foi encerrada após 00:15:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr