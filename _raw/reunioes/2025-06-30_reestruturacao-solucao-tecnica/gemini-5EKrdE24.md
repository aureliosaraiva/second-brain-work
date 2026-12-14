# ð Anotações  

 30 de jun. de 2025

## Reestruturação / Solução Tecnica

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br)

Anexos [Reestruturação / Solução Tecnica](https://www.google.com/calendar/event?eid=MTdlYWFob2JmYmZuaTQ2NmtzYXBtNW91MzQgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.hnb24id9x3f3) [Gravação](https://drive.google.com/file/d/1GWyA09XuLwXpRCbUdDCyg2npgk7Khkng/view?usp=drive_web) 

  

### Resumo

Andrew Edberg iniciou a discussão sobre as reestruturações devido à falta de uma estrutura adequada para o produto de benefícios, levando à criação do programa transversal de reestruturações para toda a Creditas, impulsionado pela apresentação de Vitão. Ficou decidido que "reestruturações" englobaria "renegociações", com o MVP da nova regra da renegociação avançada buscando flexibilizar os percentuais de entrada. Discutiu-se as regras de elegibilidade e penalidades, com Renato Zannon e Aurelio Saraiva questionando a integração de campanhas, às quais Andrew Edberg concordou que era importante integrar a lógica das campanhas com as regras gerais para uma tomada de decisão mais automática.

### Detalhes

  - **Contexto Inicial das Reestruturações** Andrew Edberg iniciou explicando que a necessidade de reestruturações surgiu devido à falta de uma estrutura adequada para o produto de benefícios, onde múltiplas ações de renegociação ocorriam simultaneamente. Inicialmente, foi criada uma iniciativa de "combo de renegociação" em Finops para atender a essa demanda, focada no produto de alto, que já possuía uma renegociação avançada operando no "Recupera" ([00:00:00](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.ygod47e0s9kp)). A ideia era dar mais flexibilidade e poder de negociação para a operação, já que a renegociação avançada existente era muito restrita ([00:01:44](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.yv8escpqcz9a)).
  - **Escala do Programa de Reestruturações** A apresentação de Vitão sobre a relevância das renegociações no Nubank levou a uma escalada do assunto, transformando a iniciativa em um programa transversal de reestruturações para toda a Creditas, abrangendo desde a originação até clientes adimplentes e inadimplentes ([00:01:44](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.yv8escpqcz9a)). Essa expansão exigiu uma revisão de conceitos com diversas áreas, incluindo engenharia e negócio, para entender o cenário atual de renegociações e sua efetividade ([00:03:34](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.ypywn8v5xpiz)). Andrew Edberg destacou a dificuldade em determinar regras de recuperação baseadas em variáveis como perfil de cliente, devido à falta de dados estruturados ([00:05:13](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.bv3l98tn46ic)).
  - **Conceituação e Tipos de Reestruturações** Ficou estabelecido que "reestruturações" seria o termo abrangente, englobando "renegociações" como um dos seus tipos ([00:06:58](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.nx5e84td2mul)). Andrew Edberg explicou que dentro de renegociações existem várias categorias, como amortização parcial, portabilidade, vínculo e "top". A possibilidade de usar o "top" ainda está pendente de aprovação jurídica e alinhamento com os fundos. Foi apresentada a composição atual dos tipos de renegociação da Creditas, como a renegociação avançada, suas regras atuais (percentuais fixos de entrada) e limitações ([00:08:25](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.mpw7vv8j9d22)).
  - **Desafios e MVP da Nova Regra da Renegociação Avançada** Andrew Edberg mencionou as limitações existentes por BIU, como em Home, onde muitas reestruturações são feitas informalmente ([00:10:07](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.oyxztcig559o)). A resistência em formalizar esses processos ocorre devido à perda de autonomia por parte da operação ([00:11:48](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.ad34x2t96h0p)). O objetivo do "combo" é unificar as operações de renegociação em uma única requisição no sistema "Recupera", tornando o processo mais transparente para a operação ([00:13:07](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.upvmtenupsvp)). O time de LOA desenvolveu uma nova versão (V2) que permite passar diversos parâmetros para contemplar diferentes características de renegociação ([00:14:25](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.adj5bu2z4sjk)). O MVP da nova regra da renegociação avançada visa flexibilizar os percentuais de entrada (atualmente fixos), permitindo variações baseadas em regras gerais e específicas, como score, perfil de pagamento e histórico de renegociações ([00:17:35](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.2le8rlt5puia)).
  - **Regras de Elegibilidade e Penalidades** Foram discutidos os critérios de elegibilidade definidos pelos fundos, que estabelecem mínimos e máximos para a entrada. Dentro desses limites, serão aplicadas regras gerais de elegibilidade da cobrança, como permitir uma renegociação a cada 12 meses e exigir um mínimo de parcelas pagas ([00:19:04](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.hqxzaj4vbj6h)). Também foram apresentadas regras específicas por tentativa de renegociação, com penalidades de aumento da entrada mínima para renegociações subsequentes ([00:20:33](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.dkdq5ld28jwd)). Além disso, haverá regras baseadas no "collection score" e por tempo de atraso, com possibilidade de aplicação de descontos ([00:22:03](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.ai1y8lbeejvx)). Andrew Edberg ressaltou que o objetivo é testar essas regras para obter informações e entender melhor o perfil dos clientes ([00:20:33](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.dkdq5ld28jwd)) ([00:23:15](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.x26b5h1gu0e9)).
  - **Campanhas de Renegociação e Integração de Regras** Renato Zannon questionou se as campanhas de renegociação continuariam sendo exceções às novas regras. Andrew Edberg esclareceu que as campanhas atuais já são tratadas como exceções, com segmentações e ofertas específicas, muitas vezes envolvendo a tabela Serasa. Aurelio Saraiva levantou a questão de que a aplicação do desconto nas campanhas ainda recairia sobre o mesmo operador que aplica as regras padrão ([00:24:45](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.alx97em3ciip)). Andrew Edberg diferenciou as campanhas de contato das campanhas de boletos massivos, onde o cliente já recebe a comunicação com o desconto ([00:26:12](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.kpb4ae3zu61u)). Renato Zannon expressou a preocupação de criar regras muito rígidas que possam conflitar com a necessidade de campanhas mais flexíveis ([00:28:56](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.3lpj1ul4dmp2)). Andrew Edberg concordou com a importância de integrar a lógica das campanhas com as regras gerais para uma tomada de decisão mais automática ([00:27:48](https://docs.google.com/document/d/1fwzI3QeXbuV2uaqbR9lWMXjlOovAXXXJSPk5EKrdE24/edit?ouid=108913238464406425154#heading=h.xtu04lvjnolt)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ICftC6QqwZ1e1SQe9_TEDxIOOAIIigIgABgFCA)

# ð Transcrição  

 30 de jun. de 2025

## Reestruturação / Solução Tecnica - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Tá, se você puder depois compartilhar com a gente também. Valeu, Так.  
**Andrew Edberg:** Boa. Vamos lá. Vou vou começar pelo contexto inicial de como que surgiu, né, essa essa história das reestruturações e que acabou virando um programa. lá atrás a gente tinha um problema, né, principalmente olhando pro produto de benefícios, em que a gente não tinha uma estrutura que contemplasse a necessidade do produto lá, o legado naquela época, né? E aí porque as renegociações relacionadas ao produto de benefício, elas tinham algumas características que eram feitas simultaneamente, diferente do que existia na Creditas, em que as coisas eram apartadas. Então, ou você só fazia uma alteração de data de vencimento, ou você só fazia uma postergação, ou você só fazia uma renegia avançada. A característica do produto ali em benefícios, ele contemplava, dentre outras formas, duas ações simultâneas, né? Então, como não tinha  
**Aurelio Saraiva:** No.  
**Andrew Edberg:** estrutura para contemplar essa necessidade, foi criada lá em Finops uma iniciativa de combo de renegociação para contemplar o produto de benefícios. Como os contratos, né, de renegociação não estavam em servicício vai demorar um pouco ainda a entrar nesse circuito, né?  
   
 

### 00:01:44

   
**Andrew Edberg:** Então vamos focar ali as energias pro produto de alto, porque a gente já tem ele no recupera, a gente já tem uma RENEG avançada operando dentro do recupera, que integra já com nossos serviços internos aqui na Acreditas, que usa a primeira versão lá de lawestructuring, olhando para renegociações. E agora a gente tá chamando tudo de reestruturações, né, para não ter um termo e para ser um termo mais abrangente. E aí nós começamos uma iniciativa pequena, né, chamada de combo de renegociação em collections ali, justamente pra gente conseguir dar flexibilidade e poder de negociação paraa operação, que hoje dando um exemplo, a REN avançada, né, acho que posso até compartilhar o MIRO aqui, né, a REN avançada ou ela é ela é uma caixinha fechada, né, em que você ou dá 30% pro cliente ou dá 50. Você não tem um poder de negociação com o cliente. Se o cliente quiser fazer uma proposta ali um pouco menor ou o que cabe no bolso dele naquele momento, a gente não consegue, né? Então, daí surgiu a iniciativa do combo. Só que em uma dessas conversas aí com com a galera lá de cima, né, ali os líderes de comunidade e tal, o Vitão, que é o líder de comunidade do portfólio de alto, fez uma apresentação lá, levou uns números pro Sérgio, que 40% eh do que o nobank recupera é através de renegociações, né, ou reestruturações de contrato.  
   
 

### 00:03:34

   
**Andrew Edberg:** Aí escalou o assunto, mobilizou todas as biaram um programa de reestruturações, né, transversal em que visa atender a acreditos como um todo, né, desde desde Top lá na frente, né, que fica ali na nas mãos da turma da originação até o finalzinho ali, incluindo clientes adimplentes e inadimplentes. Então, tomou uma proporção maior do que a gente esperava. Isso fez com que até a gente desse um espaço para trás, porque como envolveu muito mais pessoas, teve que rediscutir vários temas e várias e várias e vários conceitos, né, ali com outras pessoas. Então, houve alguns tius do lado de engenharia e houve alguns tios ali do lado da área de negócio para que eles trouxessem pra gente, olha, hoje vocês não têm nada. E o que é se não tem nada, né? Se você pegar o comportamento do que nós temos hoje de renegociação de clientes de implente versus a efetivação do que ocorre hoje de ah, se você pega a proporcionalidade da quantidade de reestruturações que a gente faz, a maioria dos clientes quebram essa renda né? E o comportamento é muito parecido, ó, se você pega ao longo dos meses. Então você não tem muito insumo para dizer: "Ah, tal Reneg, ela é mais efetiva, tal tipo de estrutura sua é menos efetiva".  
   
 

### 00:05:13

   
**Andrew Edberg:** E quando você tem, você sempre vai ter fotografias muito parecidas ao longo dos meses. Então você não consegue comparar parâmetros, porque hoje você a operação, né, e a área de negócio, ela não consegue determinar regras. para recuperação baseado em diversas variáveis, né, como, por exemplo, perfil de cliente, perfil de pagamento, score. Então, ele não consegue hoje brincar com essas parametrizações para determinar, olha, determinado perfil está mais aderente a um determinado tipo de reestruturação, um determinado perfil a outro determinado tipo de reestruturação. Então, se você pegar as fotinhas aqui, você vai ver que comportamentos eles são muito parecidos, mês a mês. E essa é a dor. E essa foi a dor que surgiu e fez com que levantasse toda essa discussão, né? Então, poxa, hoje nós estamos num patamar de crescimento e eficiência operacional, né? Eh, e hoje a operação e a área de negócio tem uma dor muito grande. Eu não consigo eh determinar ou fazer ou ter uma barganha de negociação com o meu cliente, porque eu não tenho opções de configuração baseada em dados que me permita oferecer para ele algo que seja adequado ao seu perfil, né? Daí rolou um brainstorm aqui com todas as BIOS no Imperson de junho, no primeiro Imperson de junho lá no primeiro mês, rolou uma matriz SCD aqui de certezas e suposições e e dúvidas, né?  
   
 

### 00:06:58

   
**Andrew Edberg:** E aí a gente ficaram ali alguns tudos, né, para pra turma fazer. E do nosso lado, como a gente já tinha muita coisa ali discutida, escrita e vários materiais, porque a gente tava tocando a iniciativa de combo desde do comecího, desde do ano passado, né, do final do ano ali, a gente já tinha muita coisa. E aí a gente chegou lá na discussão, deu um overview pra galera, né, uma visão macro de como que as coisas se conversam, né, tipo, olha, você tem ali as BIOS, BSP, low, Lestructory, né, contexto de fiops, contexto de collectos, né, hoje você tem ali dois grandes serviços que integram aí os nossos canais, inclupi o recupere Gator, né? que a gente está matando esses caras agora com com surgimento do CP aqui, né, que hoje ele já tá 100% pro novo consignado. Enquanto Alt e Home, eles estão ainda passando pelo Reagator e pelo NPI, né? Então, basicamente é acima a visão macro. A gente discutiu ali tipos de reestruturações, eh, expandiu o que são renegociações, né? Porque dentro do guarda-chuva ou debaixo do guarda-chuva de reestruturações, você tem a tipificação das reneges, né?  
   
 

### 00:08:25

   
**Andrew Edberg:** E aí entendeu-se ali naquele momento que, olha, reestruturações a gente entende por renegociação. Dentro dela você tem várias vários tipos. A amortização parcial por si só é um tipo de estruturação, portabilidade e vínculo também e top também, que é o que acho que é a palavrinha que eu tenho mais escutado nos últimos 15 dias. Aí tudo é top, só se fala de top, né? Top para lá, vamos fazer top, a gente consegue resolver com top. Mas de maneira geral ainda não foi batido um martelo da possibilidade real do uso desse carinho, porque a gente empacou ali e fí ficou lá com legal, né,  
**Aurelio Saraiva:** H  
**Andrew Edberg:** em alguma questão jurídica e alinhamento com os fundos. Então, lá no canal do programa de reestruturações ainda não deram a resposta se para um determinado cenário será viável ou não. E aqui você tem, né, nesse quadrinho aqui, você vai ter toda a composição dos tipos de renegociação atual que acreditas possui. Renegociação avançada, o que é, o que que ela faz, quais são as regras atuais, né? Como eu falei, ela é bem travada, né? Ou é 30%, ou é 50, dependendo de cada contrato, dependendo muito mais de como que tá a fase avançada de retomada desse cliente, né?  
   
 

### 00:10:07

   
**Andrew Edberg:** E aí você tem aqui, depende de análise de crédito, não depende hoje, né? Você tem o status do contrato para quem? Hoje isso aqui é feito só para os inadimplentes. Então você vai ter aqui quais são essas características, ó. Extensão de prazo, flexibilização de parcela, postergação. Isso é feito para nadentes. Hoje atende a build e essa daqui auto e home. Flexibilização da parcela. Hoje eu falei não,  
**Renato Zannon:** Por que que a gente tem essas limitações por B1 eh dessas dessas operações?  
**Andrew Edberg:** porque eh paraa home, home é um home inclusive é a é uma das últimas bios que não possui algumas regras fechadas e o time de LAN lá em F está fechando agora. Porque tem muita coisa que é feita por fora, por fora dos serviços. tem diversas planilhas, porque tem uma empresa X, tem um cliente Y, né, que ele tem uma característica especial, que ele merece ser feito algumas coisas por fora ali. Então, é um pouquinho é um pouco mais travado. E a gente teve um impacto muito grande com o Rome quando a gente levou a operação pro recupero. Foi aí que a gente descobriu os diversos caminhos alternativos, né, dependendo do cliente para que ele sofre algum tipo de reestruturação ou ação.  
   
 

### 00:11:48

   
**Andrew Edberg:** E essas reestruturações de home, algumas elas são feitas totalmente por fora da Creditas, tá? Na planilha, no drive de alguém que tá acompanhando isso manualmente para determinados clientes. Então, por isso que tem essa essa separação, essa divisão por BIU.  
**Renato Zannon:** Então não é que a operação não existe, é que os nossos sistemas não enxergam o que ela aconteceu.  
**Andrew Edberg:** Exatamente. E a gente já tentou ali, vamos levar para dentro das plataformas o pessoal um pouco resistente, porque eles vão perder alguns privilégio, né, de ah, mas aqui eu mesmo posso alterar na planilha e e aí eu consigo resolver a vida do cliente, é muito mais fácil, porque eu eu mesmo tomo a decisão, né, e eu mesmo postergo e postergo por 7 meses o pagamento de custos, porque isso não existe, né, formalmente na Creditas, o cara tem que pagar na próxima parcela vencida. né? Terima parcela toda todos os encargos de custos. Isso é obrigatório. Home não, galera, não. Eu consigo postergar por 6 7 meses aqui para esse cliente para ele não pagar as custas ao longo dos meses e deixar ele a implente. Só que lá ele vai ter que pagar lá os 30.000 de custas, né, junto com a parcela dele do mês.  
   
 

### 00:13:07

   
**Andrew Edberg:** Então a galera fica brincando com isso. É, para eles é mais fácil.  
**Aurelio Saraiva:** É a marretada da marretada nisso, né, gente? Porque  
**Andrew Edberg:** E  
**Aurelio Saraiva:** o cara, o cara ali tá marretando os dados, né? Cara, marreta o processo.  
**Andrew Edberg:** exato. Então, o processo ali tá tá na planilha na mão dele. E é isso. Então, tipo, a gente já tentou tirar de lá, mas tá rolando, tá rolando uma resistência, né? Mas a gente já fala, olha, ou você entra aí no processo ou você vai sofrer um pouco aí, umas consequências vai ficar para trás, né? O pessoal sempre critica: "Ah, home." Ninguém pensa em home só porque o portfólio menor, ninguém olha para home. A gente tá tentando, mas tá difícil, né? Ali, galera. E aí é isso. Então, o contexto do que é cada tipo de Reneg, né? é o que tem hoje, é o que se pretende com o combo, é fazer com que todas essas operações aqui, né, elas ela elas deixem de existir na sua concepção de que eu estou fazendo uma RENEG avançada, estou fazendo uma extensão de prazo, estou fazendo uma flexibilização de parcela.  
   
 

### 00:14:25

   
**Andrew Edberg:** A ideia é que tudo isso vire uma operação de reestruturação ou de renegociação. Paraa operação, isso tem que ser transparente a partir de agora. Então, se ali na interface do recupera, por exemplo, o operador chega lá, olha, esse cliente, a partir dos critérios de elegibilidade, eu consigo alterar a data do contrato dele, fazer com que ele dê uma entrada em um range de mínimos e máximos estabelecidos. Mas isso não significa que é uma RENG avançada, isso é uma composição de negociação em que eu tô alterando a data e dando uma entrada para ele ou fazendo uma postergação da parcela. Então, por quê? Para que tudo isso aconteça junto numa requisição só. Então essa é a concepção do combo, porque hoje os caminhos eles são únicos, né? Hoje, se você for lá no Greencare, você tem ou você faz só uma renegociação avançada, fecha o contrato e vai pro próximo, ou você faz só uma extensão de prazo, ou você faz só uma flexibilização, né? Então, eh, e aí o desafio começou por aí, né? Então, o time de LOA conseguiu criar uma Lowa Restructuring V2, né? vou chamar assim, em que já existe essa possibilidade de você passar os parâmetros, né, os principais parâmetros aqui, né, ou as principais variáveis para que você contemple uma característica ou outra, né?  
   
 

### 00:16:06

   
**Andrew Edberg:** Então, data de vencimento, valor de entrada, tempo de tempo de postergação, prazo, taxa e parcelas ali, filhas, né? número de parcelas a serem quebradas. Então, o desafio foi como que a gente pensa numa estrutura e que contemple todos esses parâmetros aqui. O time de lon conseguiu resolver essa questão. O combo já está disponível. O desafio agora é como que a gente prover uma experiência paraa nossa operação e que consiga de maneira mais fluída e menos inessada conseguir trabalhar com essas parametrizações, sem ter em mente ali uma definição específica. Estou trabalhando com esse cliente uma RENG  
**Aurelio Saraiva:** M.  
**Andrew Edberg:** avançada, né? A ideia é tirar esse conceito ali da cabeça da galera e sim estou fazendo uma ação de negociação ou de renegociação com o cliente. Ponto, né? Essa que é a ideia.  
**Aurelio Saraiva:** เ  
**Andrew Edberg:** Aí surgiu a primeira regra, né? Então se você olhar aqui o que é uma RENG avançada, é isso aqui, né? É preciso pagar um valor de entrada que varia entre 30 a 50%, dependendo do contrato. Simples assim. Essa nega avançada hoje é uma caixinha fechada.  
   
 

### 00:17:35

   
**Andrew Edberg:** O Tudo, o MVP da nova regra da RENG avançada. Aí vocês est perguntando: "Pô, mas tu não falou que não vai ter mais reneg avançada? Vai ser lá uma composição de combos e tal e que o operador Sim. é que pro MVP, como a Reneg avançada, ela já existe fora do Greencare, né, ela passa pelo recupera, onde a operação tá operando 100%, a gente vai ligar no combo as características exclusivas paraa Reneg avançada. Por quê? Porque já vai quebrar essa questão do, ah, você só pode oferecer 30% ou você só pode oferecer 50%. A partir de agora, você vai ter ali definições estabelecidas em cima de regras gerais e específicas. Aí agora sim, baseado em score, baseado em perfil de pagamento, baseado em quantidade de renegas históricas feitas pelo cliente, né? Então você acaba tendo aqui uma espécie de matriz, né, de tomada de decisão. E aí isso aqui traz ali pro operador aquela barganha que eu falei mais na frente, né? O poder de negociação, flexibilização de entrada entre mínimos e máximos. E aí tem uma separação aqui, né, que a gente já tem uma, a gente tem os critérios de elegibilidade dos fundos.  
   
 

### 00:19:04

   
**Andrew Edberg:** né, que para determinado fundo, aquele contrato que tá naquele fundo, ele vai ter uma possibilidade de mínimos e máximos. Dentre essas possibilidades de mínimos e máximos, é que será varrida essas regras aqui, né? Então, a esse cliente aqui, a entrada para ele, o mínimo é de R$ 1 e máximo de 95% do contrato. Ele pode dar entrada do mínimo de R$ 1. Esse é o mínimos e máximos que o fundo tá permitindo. Aí agora aqui a gente vai varrer para esse cliente. Dentro desses mínimos e máximos, nós teremos as regras de de elegibilidade da cobrança, né? em que você vai ter aqui as regras gerais, né? Permitir uma vez a cada 12 meses é acumulativa com outros tipos de renegociação. É obrigatório ter pelo menos seis parcelas pagas no contrato. O contrato deve ter mais deve ter mais de seis parcelas gestrantes para o seu final, sem limite de atraso paraa solicitação. Ou seja, então percebe que aqui a gente já tá falando de cliente adimplente, né? se necessário ter no mínimo x meses de parcelas pagas, que isso vai ser configurável ali para MVP, né, desde a sua última renegociação, né, conta tanto para parcelas adiplentes quanto inadimplentes.  
   
 

### 00:20:33

   
**Andrew Edberg:** Então essa aqui é uma regra geral que já foi discutida ali com a área de negócio, em que eles entendem que hoje seria o ideal. Isso aqui já tá fechado 100%, vai ser assim paraa frente? Não, isso aqui é um teste porque como eu comentei, hoje você não tem insumos, né, informações suficientes para tentar estabelecer algo formal. Isso aqui foi discutido eh de maneira conjunta ali com eles, né? A gente rebateu todas essas regras aqui e eles entenderam que dá para começar assim e a partir disso, brincando ali e simulando e vendo todas essas questões relacionadas a perfil de cliente, etc., né? Pode se tirar dali aprendizados, né? Entender como que funciona o nosso perfil de cliente. E aqui começa um pouco da parte mais complicada, né? regras específicas por tentativa de renegociação. Então você vai ter uma primeira negociação em que no mínimo de entrada pode ser de 15%. Isso aqui varia por fundo também, né? Então tem fundo que vai aceitar 15% e tem fundo que não vai aceitar 15%, né? Então sobre o valor total em atraso, mas a próxima vincenda, que é como funciona hoje a a RENG avançada. Se esse cliente ele entrar numa segunda renegociação conosco, ele vai sendo penalizado, né?  
   
 

### 00:22:03

   
**Andrew Edberg:** Então ele vai sofrendo uns pênaltis ali até até ele honrar. Então olha, pô, você já fez uma primeira, eu fui bonzinho contigo, te dei 15%. Agora você tá fazendo a segunda, você não honrou o seu compromisso, agora a entrada é de 30%, né? E as demais negociações, porque hoje também tem um limite, né? Acreditas é uma regra creditas, não é nenhuma regra ao fundo, mas como a gente sempre fez assim, o fundo já tá acostumado, então vai ser difícil tirar. Hoje o cliente, ele só pode fazer uma renegociação a vida inteira dele aqui conosco. Ele fez uma, não pode fazer mais nenhuma. E aí a ideia é arrancar essa trava já na primeira entrega, né? Então ele pode fazer quantas ele quiser. Se se lá na 10ª, né, até o pessoal comentou, se lá na 10ª Reneg ele aparecer e ele estiver elegível dado aos critérios, agora é o seguinte, é 90% do seu saldo de atraso, mas a próxima vem sendo, então você escolhe, né? Então ele vai sendo penalizado ao longo do tempo. E aqui também as regras com base no collection score que a turma tá criando um novo lá, né?  
   
 

### 00:23:15

   
**Andrew Edberg:** O time de 10 tá criando um novo collection score ali, né? Uma junção do behavor com o col tá saindo novo, ainda não tá pronto, mas ele vai funcionar assim também, né? Então, com base em todas aquelas regras gerais que a gente comentou, você vai ter lá um score de categoria um que, ah, esse cliente aqui, ele é um ele é um ele é um ele é um pagador que, poxa, a gente vai ter que oferecer 10% para ele, senão ele não vai pagar, né? Categoria 2, mínima de 15, 3, 20. Então essa decisão vai influenciar no poder de pagamento do cliente. Então se todos esses critérios aí que estiverem por baixo, a gente entender que esse cliente ele consegue pagar uma entrada de 20 de 25%, será sugerido a ele uma entrada de 25%. Né? Mas o operador ali ele vai poder brincar com esse tipo de de situação. E além das regras por tempo de atraso, né? Então, acima de 180 dias ali, 40% aplicação de x% de desconto no salo devedor, se houver a necessidade. Então isso aqui parametrizável também. e atrás 360 dias, aumento, entrada mínima de 20%, complicação X% de desconto, que hoje é comum, a operação já faz isso daí, mas  
   
 

### 00:24:45

   
**Aurelio Saraiva:** Yes.  
**Andrew Edberg:** eh para as campanhas, né, em campanha isso aqui é mais flexível na operação, no dia a dia, isso aqui não existe, né? você não consegue dar aplicar um desconto em cima de faixa de atraso por tempo de faixa de atraso. E aí, olhando para essas regras aqui, é, esse é o desafio  
**Renato Zannon:** Você  
**Andrew Edberg:** que a gente tem hoje, que a gente vai começar a brincar com ele.  
**Renato Zannon:** me deixou com uma curiosidade agora, você mencionou a respondam a debater se no mundo em que a renegociação funciona desse jeito na tabela se a campanha continua sendo uma potencial exceção?  
**Andrew Edberg:** Não chegamos a discutir porque a campanha hoje ela já é a exceção, né, do Hoje ela já é a exceção de de tudo assim, né, pessoal? junta lá um bucket de atraso, consegue segmentar minimamente ali em grupos dentro da mesma faixa e oferece lá às vezes a tabela serasa se aprovado pelo fundo,  
**Aurelio Saraiva:** Mas no  
**Andrew Edberg:** né?  
**Aurelio Saraiva:** final, quem faz a quem vai aplicar esse desconto vai ser a mesma pessoa que tá aplicando desconto de cima, tá fazendo a operação de cima, né? Porque a campanha,  
**Andrew Edberg:** Isso  
**Aurelio Saraiva:** a campanha só o link, né, para eh alguém fazer uma chamada telefônica e  
   
 

### 00:26:12

   
**Andrew Edberg:** e  
**Aurelio Saraiva:** e entrar,  
**Andrew Edberg:** não  
**Aurelio Saraiva:** né?  
**Andrew Edberg:** acampanha.  
**Aurelio Saraiva:** Tipo, eu não não tô não tem nenhum botão pronto ali assim que a pessoa faz todo então, teoricamente é, eu vou chamar alguém no telefone, né? E o operador ele vai fazer tanto a regra de cima quanto o desconto de baixo também ao mesmo tempo.  
**Renato Zannon:** Não, mas a campanha Auré hoje ela já pode oferecer descontos que não existem de outros jeitos.  
**Aurelio Saraiva:** Isso não, mas ela tá  
**Renato Zannon:** Essa  
**Aurelio Saraiva:** oferecendo, mas vai cair, vai cair no mesmo processo, vai cair lá no operador, que é o mesmo operador que tá gerenciando recupera ou as ferramenta, que é o mesmo pessoa que tem acesso a essas regras aqui, ou seja, eh, dado uma uma pessoa, ela vai poder dar um bypass na na no desconto ou não, né?  
**Andrew Edberg:** É, é  
**Aurelio Saraiva:** Eh,  
**Andrew Edberg:** que essa campanha a gente tá falando a campanha de contato, né? Aqui a gente tá  
**Renato Zannon:** Eh,  
**Andrew Edberg:** falando essa e essa campanha aqui que eu falei é a campanha de boletagem, né? Que são aquelas campanhas massivas em que o cliente recebe uma comunicação.  
   
 

### 00:27:13

   
**Andrew Edberg:** Olha, estamos aqui com uma campanha especial de 80%. É nas campanha que tô falando.  
**Aurelio Saraiva:** mas ele vai receber aí. Aí ele vai chamar, acredita. Tu não acredita, vai chamar ele. Ele, ele vai falar o seguinte: "Olha, eh, me falaram que eu tenho um desconto de 40%  
**Apresentação de Andrew Edberg:** O que  
**Aurelio Saraiva:** aqui.  
**Renato Zannon:** Ele já recebe  
**Andrew Edberg:** Ah,  
**Renato Zannon:** o  
**Andrew Edberg:** tá.  
**Renato Zannon:** boleto.  
**Andrew Edberg:** Ele já  
**Apresentação de Andrew Edberg:** é  
**Andrew Edberg:** recebe  
**Aurelio Saraiva:** Ah,  
**Andrew Edberg:** o boleto, nesse  
**Aurelio Saraiva:** ah, ele  
**Andrew Edberg:** caso.  
**Aurelio Saraiva:** já recebe boleto já direto."  
**Andrew Edberg:** Isso, ele  
**Renato Zannon:** Uhum.  
**Andrew Edberg:** já recebe  
**Aurelio Saraiva:** Ah, tá.  
**Andrew Edberg:** o  
**Aurelio Saraiva:** Não,  
**Andrew Edberg:** boleto.  
**Aurelio Saraiva:** é isso, é isso que eu não tava entendendo, né? Como é que como é que era a gente aplicar essa regra?  
**Andrew Edberg:** Ah,  
**Aurelio Saraiva:** Para  
**Andrew Edberg:** tá.  
**Aurelio Saraiva:** mim, para mim ia cair no telefone com alguém e a mesma pessoa ia eh ter lidar com uma regra de exceção, tá?  
   
 

### 00:27:48

   
**Renato Zannon:** E até onde a gente conversou, Andre, não sei se isso mudou desde então, mas até a gente conversou,  
**Aurelio Saraiva:** Ne.  
**Renato Zannon:** isso saía como um pastel inclusive pro time de tec, certo?  
**Andrew Edberg:** Ah, saí não, mas agora tá tudo automatizado. A gente tem um componente de campanha, né? Então já tá tudo, já é tudo configurado lá na interface do recupere. Então já sai bonitinho. Customerou dispara, manda lembrete no WhatsApp. Então tá, tá  
**Renato Zannon:** Coisa  
**Andrew Edberg:** bonitinho.  
**Renato Zannon:** linda. Coisa linda. Boa. Mas então, eh, minha minha dúvida é se esse tipo vocês chegaram a conversar se esse tipo de campanha se ele teria a possibilidade de sair dessa caixinha aqui, dessas regras.  
**Andrew Edberg:** Não chegamos a conversar, mas eu acho interessante. Acho interessante também, né? Porque hoje tá muito ali no tá tá muito em cima do das informações que estão no recupera, que a gente manda diversos indicadores inclusive, né? A gente manda lá indicador de alto risco, inclusive, né? A gente manda o indicador de alto risco que a gente não conseguiu automatizar porque não tem um serviço que a gente consiga consumir informação direto, né?  
   
 

### 00:28:56

   
**Andrew Edberg:** E aí tem todo um trabalho manual em que a galera vai fazendo determinadas segmentações ali no recupera e seleciona um bucket X ali e dispara eh essa campanha ali pro cliente. Mas seria interessante acho que bater na mesma fonte para tomar uma decisão, né? Porque ficaria já automático, né? Sei lá, uma parametrização de campanha, alguma coisa, um tipo.  
**Aurelio Saraiva:** C  
**Renato Zannon:** Sim. É porque a minha dúvida é assim, eh, às vezes a gente conversa com a operação e eles trocam entre regras que são inerentes do do negócio. Inerentes, a gente não pode quebrar de jeito nenhum. E as regras que a gente quer dar na mão de um operador pode fazer isso ou aquilo, seria uma coisa mais de alçada barra comercial, sabe? E e são mais fluidas. Eh, e essa esse é meu receio assim do tipo da gente criar essa regra de um jeito muito hard, que o sistema não pode passar de jeito nenhum e aí depois vem um mês depois a galera fazer quer fazer uma campanha que caga para todo o resto.  
**Aurelio Saraiva:** Sim, gente, eu vou precisar e  
**Andrew Edberg:** Eh,  
**Aurelio Saraiva:** eu tenho que parar outra ali. Eh, mas se quiserem continuar aí, eu vou depois eu vejo finalzinho da gravação aqui, tá bom?  
**Renato Zannon:** p\*\*\*\*, não, você aqui também, cara. Eh, tava me empolgando nas perguntas aqui, mas que a gente vai ter que marcar outra. Continuar.  
**Aurelio Saraiva:** Bom, Pedro,  
**Andrew Edberg:** Não, quando  
**Aurelio Saraiva:** cara,  
**Andrew Edberg:** eu vi que foi  
**Aurelio Saraiva:** obrigado  
**Andrew Edberg:** meia hora, eu  
**Aurelio Saraiva:** pela  
**Andrew Edberg:** falei: "Meia hora  
**Aurelio Saraiva:** pelas  
**Andrew Edberg:** não dá,  
**Aurelio Saraiva:** informações  
**Andrew Edberg:** vai ter  
**Aurelio Saraiva:** aí,  
**Andrew Edberg:** que ter  
**Aurelio Saraiva:** tá?  
**Andrew Edberg:** outra".  
**Aurelio Saraiva:** Oi,  
**Andrew Edberg:** Mas tem muito mais coisas para falar, tá?  
**Aurelio Saraiva:** galera. Tranquilo, a gente vai falar mais aí, a gente tá meio que só se atualizando aí, tentando pegar um contexto do desse desse assunto ainda, né, gente? Vou lá para próximo, tá?  
   
 

### A transcrição foi encerrada após 00:31:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr