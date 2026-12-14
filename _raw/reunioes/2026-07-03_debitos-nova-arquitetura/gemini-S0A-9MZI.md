# **ð Observações**  

 jul. 3, 2026

## **Débitos Nova Arquitetura**

convidado [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Débitos Nova Arquitetura](https://calendar.google.com/calendar/event?eid=NTByMmI4MzU3ZnNzZjM1aXY2b2szNGk5NDMgZmVsaXBlLmN1b3JlQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?usp=drive_web&tab=t.d4erqb5pni5w) 

  
  

### **Resumo**

Discussão sobre automação de débitos e estruturação de fluxos para estados restritivos na nova arquitetura.  
  
**Integração políticas de débito**  
A nova arquitetura visa incluir perfis com débitos veiculares sem a necessidade de análise manual. A automação exige diferenciar estados complexos que dificultam o processamento direto.  
  
**Limitações do Business Service Partner**  
O Business Service Partner possui limitações na geração de boletos por indisponibilidade de dados em estados específicos. A criação de outputs na política facilitará a identificação de casos.  
  
**Definição de fluxos decisão**  
A política de regras priorizará a verificação da unidade federativa para separar fluxos de formalização manual de fluxos automatizados de Gray Zone para clientes.

  
  

### **Próximas etapas**

  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Criar lógica API: Desenvolver lógica de output adicional na política de débitos para diferenciar zonas cinzentas de casos de fallback, garantindo que estados restritivos sejam sinalizados para a mesa de formalização.
  - \[Tatiana Nogueira\] Agendar reunião alinhamento: Marcar uma reunião de 15 a 20 minutos com Zonato, Renan e Aurélio para alinhar os nomes dos outputs da API e estruturar o tratamento de casos na nova esteira.

  
  

### **Detalhes**

  - **Integração das políticas de débito e fluxo de Gray Zone**: Fernando Guimaraes De Andrade Ferreira Dos Santos explica que a política de débitos atual já contempla tanto a esteira atual quanto a nova arquitetura. Tatiana Nogueira esclarece que, na nova arquitetura, o objetivo é incluir perfis com débitos veiculares que anteriormente não eram elegíveis, o que exige que a política identifique esses débitos sem a necessidade de um analista da equipe de formalização para verificar as regras específicas ([00:00:52](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.xz70xz2gdu2d)).
  - **Automação da verificação de débitos e diferenciação de estados**: Tatiana Nogueira e Felipe Lopes Cuore discutem a necessidade de configurar o sistema para lidar automaticamente com casos de "Gray Zone", em vez de depender de intervenção humana. Foi identificado que casos envolvendo estados como Mato Grosso do Sul e Rio Grande do Norte exigem um fluxo de processamento diferente daqueles com débitos genéricos, devido à complexidade da quitação desses débitos ([00:01:53](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.x9dcf76arhg6)).
  - **Limitações na geração de boletos pela BSP**: Guilherme Mello Santos e Dalton Concencio apontam que a BSP (Business Service Partner) não tem capacidade para gerar os boletos de pagamento, pois estes devem ser gerados internamente pela fintech na etapa de emissão ou liberação do contrato ([00:04:55](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.qpwy3fb91e7m)). Dalton Concencio observa que, para estados como Mato Grosso do Sul e Minas Gerais, as APIs não fornecem os dados necessários para o cálculo dos débitos, inviabilizando a geração de boletos antes da consulta à política ([00:05:45](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.s87raxl1hra0)).
  - **Implementação de fluxos de decisão baseados em estados**: Felipe Lopes Cuore propõe que a política de regras seja ordenada para verificar a Unidade Federativa (UF) primeiro ([00:06:42](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.qqoop347zlan)). Caso o cliente esteja em um estado restritivo, o sistema deve direcionar para um fluxo de "fallback" (recuperação), e caso o cliente apresente débitos em estados processáveis, o sistema deve retornar uma "aprovação parcial" que apresente os débitos vencidos na tela para o cliente ([00:07:37](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.yt3gg4nsb8kx)).
  - **Proposta técnica para outputs da política**: Fernando Guimaraes De Andrade Ferreira Dos Santos sugere a criação de um "output" específico na política que identifique se o caso deve ser tratado como "fallback" ou como "Gray Zone" ([00:07:37](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.yt3gg4nsb8kx)). Esse output incluiria lógica para verificar a UF da placa e, caso esta esteja dentro dos estados restritivos onde não é possível processar o pagamento, o sistema emitiria uma palavra-chave específica para disparar a ação de fallback ([00:08:34](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.cohwtmz634ek)) ([00:12:11](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.f4jq3xofe3g8)).
  - **Definição dos fluxos de Fallback e Mesa de Formalização**: Tatiana Nogueira destaca que a nova arquitetura carece de um fluxo de fallback estruturado, ao contrário da esteira atual ([00:09:35](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.whiq5glr1dkq)). O grupo concorda em utilizar o termo "mesa" para casos que exigem intervenção da formalização (como os estados restritivos, ex: Mato Grosso do Sul e Rio Grande do Norte) e "Gray Zone" para casos automatizados onde a visibilidade é oferecida diretamente ao cliente ([00:12:11](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.f4jq3xofe3g8)).
  - **Próximos passos para alinhamento de estrutura**: Para finalizar a configuração dos nomes e da estrutura dos outputs, Tatiana Nogueira planeja agendar uma reunião breve com Zonatto, Renan e Aurélio ([00:13:07](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.hqeu7ay9cjg8)). A equipe considera que a criação de outputs específicos é a solução mais simples para evitar alterações complexas na estrutura da política atual ([00:12:11](https://docs.google.com/document/d/1ryK8gjGnG_MCztxQNh57hCaQdj_zLYnbeBrS0A-9MZI/edit?ouid=108913238464406425154#heading=h.f4jq3xofe3g8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8pcJwbdSymeWBjg11g0lDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 3, 2026

## **Débitos Nova Arquitetura - Transcrição**

### **00:00:00**

  

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** das API. Ah, boa. Quando ele der a GRE zone, nesse critério das API, a política automaticamente ela vai dar como Greay Zone, só que aí não vai ser o cenário da estera atual, né, que de fato vai pra mesa. Então, na minha ideia que eu pensei, tá, Tati, eh, eu só soltar um output, aí a gente pode pensar específico, quando ele der o GRON nesse critério das AP, que é de débitos, eu informar, a Grezone foi por conta disso. Aí você quando tiver na esteira nova já sabe que de fato você vai tomar esse processo de coletar aqueles outputs todos lá que eu for criar e seguir em bespeito

**Tatiana Nogueira:** Tá,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** mais.

**Tatiana Nogueira:** mas estou com muitas dúvidas. Eh, essa política de débitos,

**Felipe Lopes Cuore:** Так.

**Tatiana Nogueira:** eh, quer dizer que é a de contratos, né, que a gente tá vai tá fazendo essa amarração da de débitos,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Ela

**Tatiana Nogueira:** ela vai funcionar para as duas esteiras, paraa atual e paraa nova ou vão ser separadas?

  
  

### **00:00:52**

  

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** já, ela já roda para as duas

**Tatiana Nogueira:** Ah, tá bom. Ah, não,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** hoje.

**Tatiana Nogueira:** a para nova você tá Ah, tá bom, entendi. É que você ainda não dá greay zone, né? Acho que esse é o fato.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** É porque ele volta,

**Felipe Lopes Cuore:** Não.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** né?

**Tatiana Nogueira:** Tipo, é porque assim, ó. Hoje um cliente que tem débito veicular, ele não está elegível a nova arquitetura.

**Felipe Lopes Cuore:** Eu

**Tatiana Nogueira:** Então a gente não pega esse perfil de líos, a gente vai passar a pegar. E aí pra gente passar a pegar esse perfil de débito veicular, eu preciso da política falando que ele tem um débito veicular, certo? Aí beleza, é a mesma política que vocês estão falando,

**Felipe Lopes Cuore:** isso.

**Tatiana Nogueira:** tá bom? Aí, eh, tem um, hoje na arquitetura atual tem um um fluxo de formalização para fazer a consulta quando dá GRE zone, né, que daí é que tem débitos, ou seja, que o cliente tem débitos. O time de formalização vai fazer um check ali eh desses débitos, consultando esses essas regras específicas,

  
  

### **00:01:53**

  

**Felipe Lopes Cuore:** Isso.

**Tatiana Nogueira:** tá bom?

**Felipe Lopes Cuore:** O resultado deu gray on. Aí o analista vai lá e faz isso.

**Tatiana Nogueira:** Uhum. Isso. Isso aí. Só que daí assim,

**Felipe Lopes Cuore:** Beleza.

**Tatiana Nogueira:** o que a gente tá avaliando é para não precisar dessa etapa de do time de formalização paraa política já fazer a consulta dessas regras também.

**Felipe Lopes Cuore:** Isso aí.

**Tatiana Nogueira:** Tá

**Felipe Lopes Cuore:** a dificuldade,

**Tatiana Nogueira:** bom?

**Felipe Lopes Cuore:** se você replicar essa política, ele vai dar great zone.

**Tatiana Nogueira:** Perfeito.

**Felipe Lopes Cuore:** Só que como você vai eh entendeu aí como que não vai ter um analista fazendo isso lá,

**Tatiana Nogueira:** Não tem.

**Felipe Lopes Cuore:** você vai ter a a automação fazendo isso.

**Tatiana Nogueira:** Não vai ter

**Felipe Lopes Cuore:** Eh,

**Tatiana Nogueira:** esse.

**Felipe Lopes Cuore:** aí você precisa configurar essa Grayzone para fazer isso e a outra Grayzone para fazer o callback.

**Tatiana Nogueira:** Uhum. Sim, eu entendi. Tipo, eh, tem a GR Zone de sei que tem débitos e sei é a GR Zone que tem Mato Grosso do Sul, Rio Grande do Norte. Para mim deveria ser uma gray zone só, Fernando.

  
  

### **00:02:46**

  

**Tatiana Nogueira:** Não sei porque assim, ambos os casos a gente vai derivar paraa BSP falando o que que tem que ser quitado. Então, tipo, para mim é uma gray zone só, não sei se deveria segregar. Então, tipo, a política vai falar: "Ó, tem uma GRON, tem uma GRON, o cliente tem débitos. Eh, esses são os débitos que precisam ser quitados. Eh, e aí vai aparecer isso no banquinho aí. Agora o que muda que aí é uma dúvida, tá? Guilherme Dalton,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eu

**Tatiana Nogueira:** Felipe, muda a forma de quitação quando são esses outros estados. É isso, né? Que daí gera boleta e tal. Acho que é instruir o time de BSP ali.

**Guilherme Mello Santos:** É, eh,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** eu tenho um caminho

**Guilherme Mello Santos:** eu fico pensando,

**Dalton Concencio:** O boleto hoje é gerado com a gente,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Oh.

**Dalton Concencio:** né?

**Guilherme Mello Santos:** eh, hoje é gerado na mesa de formalização da Ftec. Eu fico pensando se não tem como, tipo, eh, criar dois tipos de aprovação.

  
  

### **00:03:47**

  

**Guilherme Mello Santos:** F, a aprovação sem débitos,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eu

**Guilherme Mello Santos:** a aprovação com débitos, exceto esses estados, eh, MS, X, Y, Z. E aí a GRON fica só para esses quando tiver débitos nesses estádios.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** tenho uma solução que talvez possa ser mais rápido, mais fácil, na verdade. Eh, eu sempre a gente executa as APIs sempre, correto? a não ser que ela recuse antes. Eu vou sempre mandar os 80 e tantos outputs. Aí no caso, é só eles verificarem se a política saiu como Grezone, se tem os valores nos outputs. Não faz sentido, que aí seria dos débitos.

**Felipe Lopes Cuore:** E eu acho que essa ideia do guia funcionaria melhor. Você tem dois perfis de aprovação.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Porque é que eu

**Guilherme Mello Santos:** Acho que o ponto da sua proposta,

**Felipe Lopes Cuore:** M.

**Guilherme Mello Santos:** F, é que a gente não ia conseguir separar os estados que vão precisar ir pro fall que podem ir pela nova arquitetura.

  
  

### **00:04:55**

  

**Tatiana Nogueira:** O ponto de dor de vocês.

**Dalton Concencio:** a não ser que tenha uma outra regra complementar, né,

**Tatiana Nogueira:** A,

**Dalton Concencio:** para o fall dos estados, porque tem um filtro do estado também.

**Tatiana Nogueira:** então, o ponto de dor de vocês é chegar eh EBSP, saber eh, que é que é Mato Grosso do Sul ou Rio Grande do Norte para saber que tá corretamente, saber dar um bol.

**Guilherme Mello Santos:** Isso já chegar para eles com os boletos, Tati,

**Tatiana Nogueira:** Mas aí eu acho que vai chegar,

**Felipe Lopes Cuore:** Não.

**Tatiana Nogueira:** só não vai chegar o Ah,

**Guilherme Mello Santos:** porque os boletos eles são gerados aqui na fintech.

**Felipe Lopes Cuore:** M.

**Tatiana Nogueira:** sim. A gente teria que colocar para eles gerarem o boleto, né?

**Guilherme Mello Santos:** Isso, isso que eu quero

**Tatiana Nogueira:** Mas,

**Dalton Concencio:** Só que aí não tem como eles gerarem potenciantes do contrato,

**Tatiana Nogueira:** mas aí ficou lá.

**Dalton Concencio:** entendeu? Então, tipo, não,

**Guilherme Mello Santos:** evitar.

**Dalton Concencio:** o boleto não tem como ser gerado na BSP,

**Tatiana Nogueira:** Hum.

**Dalton Concencio:** ele tem que ser gerado aqui. Então, tipo assim, ou ele seria gerado na emissão ou ele seria gerado na liberação, que é essas duas situações que acontecem hoje.

  
  

### **00:05:45**

  

**Dalton Concencio:** E aí precisa chegar lá na BSP, pronto, entendeu?

**Guilherme Mello Santos:** Que isso é o ponto, né, D? É que tipo, é é na geração dos boletos que a gente tem o valor correto para poder preencher o campo, né,

**Dalton Concencio:** Exato.

**Guilherme Mello Santos:** do MDO, que depois vai informar na BSP o total de débito.

**Dalton Concencio:** Porque às vezes eles geram eh pode gerar

**Tatiana Nogueira:** Mas a política vai saber responder esse valor.

**Dalton Concencio:** valores diferentes, né?

**Felipe Lopes Cuore:** Não vai, Tat,

**Tatiana Nogueira:** A Ah,

**Felipe Lopes Cuore:** porque ele não traz. Eu não tenho

**Tatiana Nogueira:** tá bom.

**Dalton Concencio:** Eh, o que é boleto contrário?

**Tatiana Nogueira:** Esses estados não traz o valor.

**Dalton Concencio:** Eh, boleto pensa que, tipo assim,

**Tatiana Nogueira:** Verdade.

**Dalton Concencio:** a pessoa precisa entrar no Detran e lá e gerar o boleto, entendeu? Porque a mesma situação quando é divididativa para onde não gera NASAP

**Tatiana Nogueira:** É, então acho que teria que ser a solução do Guilherme mesmo. Tipo, é um esse, tipo, então acho que o Guilherme já até falou na última reunião, a gente nasce sem tratamento para para esses casos de Mato Grosso do Sul, Rio Grande do Norte, porque ele vai ser um greyzone diferenciado que precisa do atendimento do time de formalização.

  
  

### **00:06:42**

  

**Tatiana Nogueira:** Então, tipo, na política, a política eh o problema é que daí não, a política não vai saber pra gente se tem alguma coisa de, ah, não, vai consultar as regras, né? Consegue, a política consegue responder se pode ter algum débito desses estados ou também não consegue responder isso,

**Dalton Concencio:** É que o Rio Grande do Norte dá, né?

**Tatiana Nogueira:** né?

**Dalton Concencio:** Mas Mato Grosso do Sul não dá. Em Minas quando tem multa também não dá.

**Tatiana Nogueira:** A política não tem como responder isso.

**Dalton Concencio:** é que não vem nas APs.

**Tatiana Nogueira:** É porque daí deveria ter essa consulta na política, porque daí eu não vou saber nem dizer se eu derivo esse caso para GR.

**Felipe Lopes Cuore:** Não, não. Você sabe, você consulta o F, aí não tem problema. Você consulta o F.

**Tatiana Nogueira:** Ah, tá bom. Daí eu coloco como uma incógnita,

**Felipe Lopes Cuore:** A consulta da UEF é antes.

**Tatiana Nogueira:** né?

**Felipe Lopes Cuore:** É.

**Tatiana Nogueira:** Tudo que tem o F tal dúvida eu mando paraalização olhar,

**Felipe Lopes Cuore:** Você joga quando é o S. É isso que acontece hoje.

**Tatiana Nogueira:** tá bom?

**Felipe Lopes Cuore:** Olha o F, é desce o F e manda para GR hoje.

  
  

### **00:07:37**

  

**Felipe Lopes Cuore:** Ô F, você não conseguiria. Então, pensando como funciona o crio, você vai lá, coloca primeiro a regra de UF. Essas UEFs você gera o fall, beleza? Aí você vai e consulta. Se der sem débito, você dá o nome de aprovação completa. Não sei. Supondo aqui, beleza, deu débito, você dá aprovação parcial, porque aí você fala paraa Tati, pro Aurélio, para quem vai configurar, que quando o resultado for aprovação parcial, eles precisam pegar os débitos vencidos e apresentar na tela pro cliente e ir paraa BSP. Será que não funciona assim? Você não conseguiria?

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Consigo, mas eu acho que eu consigo, eu poderia criar um output só dizendo isso.

**Felipe Lopes Cuore:** Como? Mas como que você vai separar? Ah,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Dentro do dentro do output,

**Felipe Lopes Cuore:** se você

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** eu só verifico a placa a f da placa e verifico se lider zone ou não nas AP, que já são as regras configuradas. Aí sim.

  
  

### **00:08:34**

  

**Felipe Lopes Cuore:** Mas aí você vai ter que criar outra regra para para Então, mas como que, por exemplo,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Não.

**Felipe Lopes Cuore:** a para mostrar pro cliente? Eu acho que a Tati e o Aurélio eles não vão conseguirem separar o que que é débito vencido ou não.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Consegue no caso,

**Felipe Lopes Cuore:** Não

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** né? Porque aí seriam todos os outputs das AP e esse um adicional que eu fosse criar. Dentro desse adicional que eu fosse criar,

**Felipe Lopes Cuore:** sei.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** estaria eu criaria a seguinte lógica. a UF tá dentro dos estados aí restritivos que a gente não tem como pagar. Então eu mando uma resposta, uma palavrachave, falbaco, algo nesse sentido. Caso contrário, aí eu verifico se ele foi derivado lá na Zap, se ele foi não for desses estados, a gente sabe que que é essa greayone que ela precisa coletar todos esses outputs e aí sim fazer a o processo seguinte.

**Felipe Lopes Cuore:** É, teria que ver como que vai ficar na prática, mas se der para separar, beleza.

  
  

### **00:09:35**

  

**Felipe Lopes Cuore:** Aí tem dois tipos de aprovação, quem não tem débito e quem tem. E aí um ponto que eu acabei de lembrar, fonte disponível. Como a gente não vai ter uma tarefa para analisar isso, eh, o ideal seria também fazer fallback, certo?

**Tatiana Nogueira:** É,

**Dalton Concencio:** É que aí não tem resposta nenhuma,

**Felipe Lopes Cuore:** Então são dois tipos de É,

**Dalton Concencio:** né?

**Tatiana Nogueira:** a única coisa que resolver assim,

**Dalton Concencio:** Então,

**Felipe Lopes Cuore:** então são dois tipos de fallback e dois tipos de aprovação.

**Tatiana Nogueira:** é, é que assim, quando a gente fala de first low,

**Felipe Lopes Cuore:** M.

**Tatiana Nogueira:** a gente já tem estruturado o fluxo de fallback para cair na esteira atual, então eu consigo, não vou perder o lead, mas quando é top, eh, não foi estruturado um fluxo de fallback. Eu não vou saber explicar tecnicamente porquê, tá gente?

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Sì. Yeah.

**Tatiana Nogueira:** Só para vocês entender melhor,

**Guilherme Mello Santos:** No.

**Tatiana Nogueira:** Fernando, como é que o output da política para isso, entendeu? Tipo,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Uhum.

**Tatiana Nogueira:** que daí a gente alinha ali com o Zonato e até com Renan.

  
  

### **00:12:11**

  

**Tatiana Nogueira:** Acho importante.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** É, na minha cabeça, a política vai ser como ela é hoje. E aí quando ela for gray zone, isso na esteira nova, só vai precisar olhar para esse outp que eu fosse criar. Aí a gente vê a palavra-chave lá, específico fall, sei lá, débitos veiculares, algo nesse sentido. Quando forbec, aí você tá uma ação do fall, senão você segue pro processo. E aí eu sempre executaria os outputs, só que aí do Fback você não vai nem precisar dos outputs, né?

**Tatiana Nogueira:** O fallback que você tá falando são os casos específicos.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** É para ser antiga.

**Tatiana Nogueira:** Não, mas aí entendi. Eh, tá bom. Só mudaria o nome, talvez, porque tipo é um grayzone de é um possível grezone, tipo, quer dizer, não, eh, dúvida. Podem ter doisários.

**Guilherme Mello Santos:** usa mesa, usa a mesa formalização, que aí a gente sabe que é esses estados MS,

**Tatiana Nogueira:** Oi.

**Guilherme Mello Santos:** Rio Grande do Norte, X Y, Z que precisa ir pra mesa.

  
  

### **00:13:07**

  

**Guilherme Mello Santos:** Então gera um um output, gera tipo mesa, aí fica bem intuitivo paraa tática,

**Tatiana Nogueira:** Uhum.

**Guilherme Mello Santos:** tem que mandar esses casos paraa mesa e os outros fica Grayzone mesmo, que é essa grayone que tem que dar a visibilidade lá pro cliente. Че?

**Tatiana Nogueira:** Pode ser.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Aí, tá, se você quiser marcar uma segunda coisa de 20 minutos ali de 15 com os meninos,

**Tatiana Nogueira:** É comato e com E eu vou colocar o Aurélio também que

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** só para ajustar os nomes.

**Tatiana Nogueira:** daí a gente já assistiu algum ponto. Tá bom. Deixa eu já achar um

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eu acho que é mais simples até a gente criação outputs,

**Tatiana Nogueira:** espacinho,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** porque senão vai ter que mudar a estrutura da política

**Tatiana Nogueira:** tá? Vou colocar aqui já fechando. Hum. Ô cor, eu vou te colocar só por via das dúvidas, se tiver algum ponto de Vou colocar opcional, se não puder, não tem problema. Mas fechado, daí a gente alinha isso certinho.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Beleza.

**Felipe Lopes Cuore:** Beleza, gente,

**Tatiana Nogueira:** Obrigada.

**Felipe Lopes Cuore:** valeu.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Valeu,

**Tatiana Nogueira:** Valeu,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** pessoal.

**Dalton Concencio:** Tchau, gente.

  
  

### **A transcrição foi encerrada após 00:14:24**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr