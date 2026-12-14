# **ð Observações**  

 out. 19, 2026

## **PLD - Engineering**

convidado [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Janderson Martins](mailto:janderson.martins@creditas.com) [Joicy Santos](mailto:joicy.santos@creditas.com) [Vitor Gabriel Moura De Oliveira](mailto:vitor.oliveira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com)

Anexos [PLD - Engineering](https://calendar.google.com/calendar/event?eid=MG8ydDAwMWdvMWk3Z29zMWVkMHRjNW1kZGkgdml0b3Iub2xpdmVpcmFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?usp=drive_web&tab=t.4qlfuf7q8vz9) 

  
  

### **Resumo**

Reunião abordou monitoramento do sistema Guardia e mapeamento de dados.  
  
**Funcionamento do Sistema Guardia**  
Sistema Guardia monitora movimentações atípicas e riscos de lavagem de dinheiro na base.  
  
**Requisitos Regulatórios e Alertas**  
Falta de monitoramento em onboarding e PEP viola exigências regulatórias obrigatórias.  
  
**Investigação e Canal de Comunicação**  
Engenharia reversa rastreará origem dos dados enquanto canal dedicado centraliza discussões.

  
  

### **Decisões**

## **Alinhada**

  - **Estabelecimento de canal de comunicação dedicado** Os participantes alinharam a criação de um canal dedicado para centralizar o rastreamento das informações e discussões sobre o fluxo de dados do sistema Guardia.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Mapear Fluxo de Dados: Identificar a origem das informações enviadas para o Guardian e realizar engenharia reversa do serviço. Documentar o funcionamento do processo atual para garantir conformidade regulatória.
  - \[Joicy Santos\] Adicionar Alexandre Lopes: Incluir o colaborador no canal de comunicação para suporte técnico.
  - \[Joicy Santos\] Criar Canal: Formalizar a conversa atual sobre o Guardian em um canal dedicado. Isso facilitará o rastreamento e a colaboração entre os times.

  
  

### **Detalhes**

**Funcionamento e Objetivos do Sistema Guardia**: Vitor Gabriel Moura De Oliveira esclarece que o sistema Guardia opera junto ao time de compliance de prevenção à lavagem de dinheiro e ao financiamento do terrorismo (PLD), realizando o monitoramento contínuo de movimentações atípicas e riscos na base de clientes da Creditas, a exemplo de quitações antecipadas de contratos ([00:00:00](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.9y1ey09ku54t)). Vitor Gabriel Moura De Oliveira e Joicy Santos destacam que há dúvidas sobre quais dados são enviados ao Guardia e qual a origem exata dessas informações, após a constatação de que a equipe responsável anterior, vinculada ao Payments Person sob a gestão de Rodrigo, não existe mais ([00:00:56](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.ktfnw6hq26sj)).

-----

**Requisitos Regulatórios e Alertas de Onboarding**: Vitor Gabriel Moura De Oliveira aponta para Aurelio Saraiva que atualmente apenas alertas de quitação antecipada são recebidos, levantando preocupação quanto à ausência de monitoramento de clientes em processos de onboarding, especificamente sobre a identificação de pessoas politicamente expostas (PEP). Vitor Gabriel Moura De Oliveira enfatiza que tal acompanhamento é obrigatório por exigências regulatórias para produtos de autofinanciamento e autorfinanciamento (autofin e autorfim) vinculados à Sociedade de Crédito Direto (SCD), rechaçando a possibilidade de desativação do serviço mencionada por João Teron ([00:04:18](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.kvbz80c9hbfe)) ([00:09:53](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.nyyhiyglf3mn)).

-----

**Investigação Técnica e Mapeamento da Origem dos Dados**: Aurelio Saraiva relata desconhecer a autoria dos envios de dados ao Guardia e explica que o sistema requer o uso de uma rede privada virtual (VPN) específica da Creditas SCD e de uma rede de telecomunicações para o mercado (RTM) integrada ao Banco Central ([00:06:16](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.pqw5h4vyzgzj)) ([00:12:38](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.jbjl7rvv8vue)). Joicy Santos menciona que Alexandre Lopes auxilia quando o sistema trava e consegue visualizar as pastas em consumo, embora a origem das pastas também seja desconhecida por Alexandre Lopes ([00:08:00](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.kqcy876e808)). Aurelio Saraiva assume a responsabilidade de conduzir uma engenharia reversa para rastrear a origem das informações, observando que o processo não passa por revisões desde 2020 e que os criadores originais do fluxo já deixaram a Creditas ([00:08:53](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.4gwue6tqfgmp)) ([00:10:36](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.7bmjv1unlfcq)).

-----

**Formalização de Canal de Comunicação**: Aurelio Saraiva orienta a criação de um canal de comunicação dedicado e rastreável, em vez de manter apenas uma conversa isolada, para centralizar as discussões sobre o tema e evitar a perda de contexto ([00:12:01](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.e8legnflpwb3)). Joicy Santos e Vitor Gabriel Moura De Oliveira concordam com a diretriz, planejando formalizar o canal e incluir Alexandre Lopes para somar contexto técnico à frente de investigação ([00:11:16](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.j2sd6gdlw3db)).

-----

**Restrições de Acesso ao Sistema e Próximos Passos**: Aurelio Saraiva detalha que o acesso ao Guardia e à VPN restringe-se estritamente ao time de compliance, devido ao sigilo regulatório inerente às atividades de monitoramento de PLD ([00:12:38](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.jbjl7rvv8vue)). Aurelio Saraiva define como próximo passo realizar o mapeamento completo do processo, comprometendo-se a acionar Amanda Rieth Torbes e Maria caso o desdobramento exija o envolvimento de outras áreas corporativas ([00:13:24](https://docs.google.com/document/d/1GftsciCEDFQYgAijHLOums3tVQi1xacaAH0dzjZE-iQ/edit?ouid=108913238464406425154#heading=h.4l6tcsv1xjnc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=k3md5M_1DoARbH3oJ7-VDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 19, 2026

## **PLD - Engineering - Transcrição**

### **00:00:00**

  

**Amanda Rieth Torbes:** Bom, porque a gente ficou quem é guardia, o que faz, o que esse sistema. Então, acho que uma das grandes dúvidas era eram essas, né? Que casos de uso que ele atua e o que que aconteceu que parou de funcionar.

**Vitor Gabriel Moura De Oliveira:** Na verdade ele não parou de funcionar. O que que acontece? Eh, o guardian, vou até te dar um contexto. A gente é do time de compliance PLD e hoje todo tipo de movimentação atípica, cliente que é cadastrado, por exemplo, o cliente entrou na base de acreditas, ele faz o monitoramento contínuo desse cliente pra gente entender se esse cliente tem algum risco de lavagem de dinheiro. Então, por exemplo, se o cliente faz uma quitação antecipada de um contrato, ah, ele pegou um contrato esse mês, que tô antecipado daqui um mês, eh, e esse valor, seja um valor de um alerta, ele vai chegar um alerta pra gente para analisar esse cliente, entender porque que esse cliente pagou, eh, quais são os riscos daquele cliente, se ele tem alguma mídia vinculada a ele de lavagem de dinheiro.

  
  

### **00:00:56**

  

**Vitor Gabriel Moura De Oliveira:** E toda a nossa base de cliente é monitorada diariamente. Atualmente, eh, o Guardia recebe algumas informações nossas aqui decreditas. A gente tá desde o uns dois meses, Joy. A gente tá uns dois meses tentando falar, tá, mas o Eguardia recebe essas informações, ele recebe um compilado de dados, aí a gente tá assim, tá, mas quem que manda esses dados? Que dado que é mandado pro guardia, porque a gente não tem essa informação, a gente nem sabia.

**Amanda Rieth Torbes:** M.

**Vitor Gabriel Moura De Oliveira:** Aí a gente foi procurando. Aí a gente conversou com a Cátia, aí a Cátia falou: "Olha, existe esse time que eu acho que é um responsável que cuidava disso e foi quando o Rodrigo trouxe. Olha, o time não existe mais. Eh, ele ficava abaixo de mim, mas não existe mais. Que foi quando a gente começou a conversar lá no grupo que até o Janderson trouxe, que estamos descontinuando o serviço de Parma Person.

  
  

### **00:01:41**

  

**Amanda Rieth Torbes:** Ага.

**Vitor Gabriel Moura De Oliveira:** Eu falei: "Pera aí, antes de continuar qualquer coisa, eu preciso entender o que que é esse serviço que tá sendo descontinuado e quais informações que a gente vai perder." Porque nesse primeiro momento a gente queria entender da onde que saem essas informações que vai pro Guardia, essas bases de dados que enviam pro EG. O Euardia recebe isso diariamente, porque eles trazem alerta pra gente diariamente. Um dos alertas, um dos alertas principais que ele traz é a queitação antecipada.

**Amanda Rieth Torbes:** อ

**Vitor Gabriel Moura De Oliveira:** Então, todo pagamento antecipado é enviado uma base guardia. O que a gente quer saber mais, o que informações são enviadas, que necessariamente antes era a responsabilidade desse time. Aí o que a gente começou a perceber que só tá vendo muito caso de quitação antecipada.

**Amanda Rieth Torbes:** Pronto.

**Vitor Gabriel Moura De Oliveira:** Aí o Ijar começou a se perguntar, tá, a base de clientes que entram hoje, eh, a gente consegue olhar para esses clientes?

  
  

### **00:02:35**

  

**Vitor Gabriel Moura De Oliveira:** A gente sabe, tá, eles estão recebendo essa base de entrada desses clientes ou às vezes não tá vindo porque eles não estão recebendo. Ficou mais essas dúvidas.

**Amanda Rieth Torbes:** Entendi.

**Vitor Gabriel Moura De Oliveira:** Boa tarde,

**Amanda Rieth Torbes:** Ó, chegou.

**Vitor Gabriel Moura De Oliveira:** Auréliia.

**Aurelio Saraiva:** Gente, tudo bom?

**Amanda Rieth Torbes:** Tudo bem?

**Joicy Santos:** Tudo bem? Yeah.

**Aurelio Saraiva:** Tudo bem?

**Amanda Rieth Torbes:** Acho que chegou talvez quem consiga tirar essas dúvidas, porque Vitor do que eu sei ali do do do serviço que o Jan começou comentou do do payments person, ele tem muitas informações em relação às pessoas, né? Eu entendo cadastro das pessoas em cima, mas eu não sei se tem essas informações de quitação e tal, contrato. Então eu não sei se é pronto.

**Vitor Gabriel Moura De Oliveira:** É até para trazer uma das informações que a gente precisa também é o cadastro do cliente. esse cadastro atualizado, porque conforme políticas do Banco Central, a gente é obrigado a saber se esse cliente tem uma uma atualização de cadastro dele.

  
  

### **00:03:30**

  

**Vitor Gabriel Moura De Oliveira:** Então, essas questões de alteração de cadastros também tem essa informação.

**Aurelio Saraiva:** Qual que é a dúvida aí?

**Vitor Gabriel Moura De Oliveira:** Aí eu vou te trazer a nossa dúvida.

**Aurelio Saraiva:** Ja. Ja.

**Vitor Gabriel Moura De Oliveira:** A gente começou a conversa lá no grupo, Aurélio, porque hoje a gente recebe os alertas do Eguardia. O EGARD hoje é o nosso a empresa que monitora eh transações suspeitas dentro da Acredit, pagamento de boleto antecipado, eh caso o cliente mude de endereço para uma região de alto risco. Então a gente recebe todas essas informações hoje dentro do Deu que é a base onde que monitora o nosso nossas bases de clientes. Atualmente a gente tá procurando a área que é responsável por enviar essas informações. O que eu sei hoje, o EGAN recebe todos os dias bases de informações da Creditas. Então, por exemplo, todos os pagamentos antecipados da Creditas hoje, eles recebem uma base e eles fazem compilado do que que é alerta pra gente e o que que não,

  
  

### **00:04:18**

  

**Aurelio Saraiva:** Угуm.

**Vitor Gabriel Moura De Oliveira:** que eles fazem esse filtro. Eh, e a gente começou a conversar com o pessoal para entender o que que é as informações que a gente tá mandando para guardia. Foi até por isso que a gente falou com a Kátia, ela falou: "Olha, eu tenho time de final". Aí que a gente colocou o Rodrigo e o Rodrigo falou: "Olha, esse time nem existe mais. Estava abaixo da minha gerência, mas não existe mais esse time". Eh, o nosso objetivo principal é entender o que que tá sendo enviado pro Eguarde, porque a gente precisa entender as regras que estão sendo enviadas e quais informações eles estão tendo,

**Aurelio Saraiva:** Ка.

**Vitor Gabriel Moura De Oliveira:** porque hoje a gente tá com uma centralização muito grande de apenas um alerta, que é aquitação antecipada. Só que, por exemplo, clientes que entram em onboard, o deveria acompanhar também para ver se esse cliente é um PEP ou se ele tem um PEP correlacionado, porque a gente precisa desses monitoramentos na nossa base de clientes, principalmente dos produtos de autofim e autorfim, que hoje são os produtos vinculados da SCD.

  
  

### **00:05:09**

  

**Vitor Gabriel Moura De Oliveira:** Por uma questão regulatória a gente tem que fazer esses acompanhamentos. Aí foi até que enrolou aquela conversa no grupo. Aí o João Teron falou: "Olha, debate, pronto, eu que eu posso falar que tá desativando". Eu falei: "Não, gente, pera aí, não desativa nada. Não podemos desativar nada porque eu não sei o que que tá sendo enviado, até porque a gente precisa, é questão regulatória, não posso deixar de monitorar esse cliente.

**Aurelio Saraiva:** Eh, cara, não faço nem ideia de quem é que tá enviando coisas pro guard.

**Vitor Gabriel Moura De Oliveira:** Esse é o nosso maior limbo que a gente não sabe de onde vem essas informações.

**Joicy Santos:** Eh,

**Aurelio Saraiva:** Eh, passa o endereço do site aí, por favor.

**Vitor Gabriel Moura De Oliveira:** Fácil. Você consegue abrir? Joy tá no mudo, Joy. Continua, mudo. Não, tá mudando a chamada.

**Joicy Santos:** agora tá.

**Vitor Gabriel Moura De Oliveira:** Agora foi.

  
  

### **00:06:16**

  

**Joicy Santos:** Eh, então isso aqui não tá funcionando não.

**Aurelio Saraiva:** Tá. Ô, ô, passa,

**Joicy Santos:** Eh,

**Aurelio Saraiva:** passa o endereço do site para mim, do. O que que é o para mim?

**Joicy Santos:** tá. M.

**Aurelio Saraiva:** Só que ferramenta é essa? Rapidinho, já passo a palavra.

**Vitor Gabriel Moura De Oliveira:** Tá, tô pegando aqui. Às vezes eu não vai conseguir entrar no Guardian porque ele precisa est entrado numa VPN diferente.

**Aurelio Saraiva:** OK. Só para eu poder me situar, tá? rapidinho.

**Vitor Gabriel Moura De Oliveira:** Claro.

**Aurelio Saraiva:** Qual que é a VPN que ele precisa?

**Vitor Gabriel Moura De Oliveira:** Acreditas scdtm.

**Aurelio Saraiva:** Ah, via de RTM, tá?

**Vitor Gabriel Moura De Oliveira:** Isso.

**Aurelio Saraiva:** Ah, via RTM. Eu tô sem acesso aqui, tá? Eh, OK. Tá, deixa eu fazer outra coisa aqui. OK. Segue. Eu vou, fiz uma pesquisa aqui para ver se eu acho algumas coisas.

**Joicy Santos:** Tá, só para dar um contexto, o Alexandre Lopes, ele ele que verifica pra gente quando trava o sistema ali no guardian, né?

  
  

### **00:08:00**

  

**Joicy Santos:** O Alexandre ele consegue ver as pastas que estão indo para consumo. Então, talvez o Alexandre possa dar uma ajuda.

**Aurelio Saraiva:** Uhum.

**Joicy Santos:** Ele não sabe da onde as pastas vêm, mas ele ajuda a gente ali quando trava. Mas para ele também uma incógnita quem envia essas pastas.

**Aurelio Saraiva:** OK. Tá. Deixa eu mandar aproveitar. Po, pode falar que eu vou enquanto isso tô mandando mensagem aqui para

**Joicy Santos:** Bom, o nosso contexto que a gente tem por enquanto é isso.

**Vitor Gabriel Moura De Oliveira:** อ

**Joicy Santos:** A gente a gente a gente quer saber da onde vem as pastas. Eh, dá pra gente verificar o que tá sendo enviado, se tá faltando alguma coisa, paraa gente também monitorar para que não deixe de ser enviado nenhuma informação. Eu e o Vitor, nós somos analistas novos aqui em PLD também. Então, eh, a gente não tem um histórico

**Aurelio Saraiva:** tá. Eu também tenho pouco histórico nisso aqui, mas eu consigo descobrir isso aí, tá?

**Vitor Gabriel Moura De Oliveira:** Porque pelo que eu entendi,

  
  

### **00:08:53**

  

**Aurelio Saraiva:** Eh, assim, não é não é não é um um assunto que eu nunca ouvi,

**Vitor Gabriel Moura De Oliveira:** ป

**Aurelio Saraiva:** eu já ouvi algumas informações. A questão é só não eh não acompanhe tão de perto isso aí, tá? Provavelmente quem fez esse processo já nem tá mais no Acreditas, tá? Então eu vou tentar localizar aqui as informações, principalmente onde que esse onde que esse endereço do desse IP aí, né, ele vai, né, que que tá dando manutenção no serviço? Como é que se suporta? Com base nisso aí, eu consigo fazer engenharia reversa para descobrir de onde é que tá vindo as informações. Что?

**Vitor Gabriel Moura De Oliveira:** Excellent. Mas basicamente é isso que a gente precisa, é saber essas informações e assim que a gente tiver essas informações entender o que que tá enviando.

**Amanda Rieth Torbes:** Mas agora o o cenário é que ele já, digamos assim, ele não tá dando os alertas que ele deveria dar. Vocês já sabem que vocês não estão recebendo algumas informações.

**Vitor Gabriel Moura De Oliveira:** É porque assim, hoje em dia a gente recebe alertas todos os dias, igual hoje chegou os alertas e que eles trabalham numa pasta de mais um.

  
  

### **00:09:53**

  

**Vitor Gabriel Moura De Oliveira:** Então, tipo assim, os casos de ontem chegou hoje, só que de ontem, de fim de semana, enfim, só que a gente só tá recebendo de que tá antecipada. O nosso medo é as outras frentes, porque, por exemplo, hoje o ele é responsável por monitorar todos os clientes que entram na esteira em onbard, que eu preciso ver se algum desses clientes é PEP ou se em algum momento ele vira PEP. Eh, PEP é pessoa politicamente exposta. Eh,

**Amanda Rieth Torbes:** Угу.

**Vitor Gabriel Moura De Oliveira:** e atualmente a gente não tá recebendo muitos desses casos. Então assim, a nossa dúvida é: "Ah, OK, a base tá sendo enviada corretamente? Eles estão recebendo realmente não tem PEP ou não tá sendo enviado e por isso que a gente não tá sendo alertado?" Aí até por isso que a gente começou essa siga de tentar entender da onde que vem essas bases e o que que tá sendo enviado.

**Aurelio Saraiva:** É,

**Vitor Gabriel Moura De Oliveira:** A mensagem,

  
  

### **00:10:36**

  

**Aurelio Saraiva:** muito provavelmente não,

**Vitor Gabriel Moura De Oliveira:** a mensagem do

**Aurelio Saraiva:** muito provavelmente deve estar defasado esse processo aí, tá? Assim,

**Vitor Gabriel Moura De Oliveira:** possivelmente.

**Aurelio Saraiva:** deve ter assim, deve ter alguma coisa rodando e algum e algum fluxo muito pequeno, eh, mas não para 100% de acreditas assim.

**Vitor Gabriel Moura De Oliveira:** Sim. E até um ponto que a o Rodrigo falou que é um fluxo que não é revisto desde 2020. Eu falei se anos um fluxo que não é revisto. Possivelmente a gente tem alguma falha em relação a isso, porque foi mudando durante o período, acreditas até as bases de dados. Eh, e a gente não pode acontecer isso por questão regulatória, né? A gente não pode deixar de não olhar para esses clientes. Eh,

**Aurelio Saraiva:** Tá,

**Vitor Gabriel Moura De Oliveira:** então essa é a nossa preocupação. Por exemplo,

**Aurelio Saraiva:** tá.

**Vitor Gabriel Moura De Oliveira:** se a gente for considerar 2020, 2020 acho que não tinha nem BSP ainda, né?

  
  

### **00:11:16**

  

**Vitor Gabriel Moura De Oliveira:** O banquinho é,

**Aurelio Saraiva:** 2020. Ah, já tinha, já, já tinha,

**Vitor Gabriel Moura De Oliveira:** já tinha.

**Aurelio Saraiva:** sim. Eu, eu que criei o banquinho lá atrás, lá faz tempo já.

**Vitor Gabriel Moura De Oliveira:** Tá.

**Aurelio Saraiva:** E faz tempo já tem bastante,

**Vitor Gabriel Moura De Oliveira:** Achei que o banquinho tinha menos de 6 anos.

**Aurelio Saraiva:** né? Não. Eh, acho que 2018 ou 2019 a gente já tava já tinha ele já.

**Vitor Gabriel Moura De Oliveira:** Então, beleza, mas o nosso objetivo é mais eh trazer essas informações.

**Aurelio Saraiva:** Tá, eu acho que o cara se puder criar um canal aí só sobre isso aí. Não sei se tem algum canal já específico sobre o aí, só para esse tema não se perder. E aí?

**Vitor Gabriel Moura De Oliveira:** A,

**Joicy Santos:** Так.

**Vitor Gabriel Moura De Oliveira:** a gente tem um canal que você até tá que é com acho que todo o seu time de engenharia,

**Aurelio Saraiva:** Ah, tá.

**Vitor Gabriel Moura De Oliveira:** eu e a Joy. Se quiser colocar o Alexandre Lopes lá dentro, que às vezes ele pode ter mais contexto de não é

  
  

### **00:12:01**

  

**Aurelio Saraiva:** Qual que é o nome do canal?

**Joicy Santos:** Ele não é um canal,

**Vitor Gabriel Moura De Oliveira:** canal,

**Joicy Santos:** tá? Tá uma conversa só,

**Vitor Gabriel Moura De Oliveira:** é,

**Joicy Santos:** mas a gente pode,

**Vitor Gabriel Moura De Oliveira:** tá uma conversa.

**Joicy Santos:** tem existe um canal que chama, que ele é antigo, todo mundo acabou saindo desse canal. Eu vou adicionar vocês nesse canal que acho que é melhor.

**Vitor Gabriel Moura De Oliveira:** Não é melhor a gente seguir para essa conversa, Joy?

**Joicy Santos:** Pode ser para não perder, né, contexto,

**Aurelio Saraiva:** É,

**Vitor Gabriel Moura De Oliveira:** É para não perder essas informação.

**Aurelio Saraiva:** mas é,

**Joicy Santos:** tá?

**Aurelio Saraiva:** mas cria um canal novo, tá gente? Não deixa como conversa não. Conversa se perde e elas não são rastreáveis tão fácil com o canal, tá?

**Vitor Gabriel Moura De Oliveira:** Ah,

**Aurelio Saraiva:** Eh,

**Vitor Gabriel Moura De Oliveira:** tá boa.

**Joicy Santos:** Tá,

**Aurelio Saraiva:** pega a conversa ali e transforma ela no canal, fica mais fácil pra gente até adicionar outras pessoas que a gente for precisando também.

  
  

### **00:12:38**

  

**Vitor Gabriel Moura De Oliveira:** Não,

**Joicy Santos:** tá.

**Vitor Gabriel Moura De Oliveira:** combinado. Aí a gente fica pendente desse ti de vocês. Combinado?

**Amanda Rieth Torbes:** Tá. E quem tem acesso a esse sistema é ele é interno, né? É isso.

**Vitor Gabriel Moura De Oliveira:** Atualmente essa área de PLD.

**Aurelio Saraiva:** É,

**Amanda Rieth Torbes:** Ah, tá.

**Aurelio Saraiva:** o acesso ele é bem restrito, tá?

**Amanda Rieth Torbes:** Eu vou Aham.

**Aurelio Saraiva:** Porque assim, ele tá dentro de uma VPN específica e ele se conecta com uma rede RTM, que é uma rede privada que eh que existe entre a nossa WS e o Banco Central, não passa nem pela internet. Então é uma eh não

**Amanda Rieth Torbes:** Poucas pessoas têm acesso a essa VPN também, então?

**Aurelio Saraiva:** só acesso, mas poucas pessoas sabe que isso funciona.

**Vitor Gabriel Moura De Oliveira:** É atual é é até esse ponto que eu ia falar, essa questão do monitoramento em que ela são a PLD, muita coisa é sigilo. Então muita gente não sabe que acontece esses monitoramentos.

  
  

### **00:13:24**

  

**Amanda Rieth Torbes:** Uhum.

**Vitor Gabriel Moura De Oliveira:** Eh, mas essa rede é muito restrita. Atualmente eu acho que só o time de compliance tem alg poucas pessoas acreditas tem acesso até esta VPN.

**Amanda Rieth Torbes:** Entendi. Tá por aqui. Beleza.

**Aurelio Saraiva:** Tá, mas assim, de qualquer forma, eh eh não sei, Amanda Maria, se vocês quiserem ficar no canal para acompanhar, tá tranquilamente, mas eh esse tema eh extrapola bastante a área de cartão e tec, tá? Então só mas se se vocês quiser acompanhar,

**Amanda Rieth Torbes:** Tá,

**Aurelio Saraiva:** mas eh esse negócio pega a crítica inteira, tá? Eu eu vou puxar aqui.

**Amanda Rieth Torbes:** tá, tá. Porque no payments personaction tem uma referência ao STK DC Guardian.

**Vitor Gabriel Moura De Oliveira:** A gente aqui,

**Amanda Rieth Torbes:** Então eu tem outros que foi o que Anderson comentou e tal,

**Vitor Gabriel Moura De Oliveira:** ó.

**Amanda Rieth Torbes:** né? Tá.

**Aurelio Saraiva:** Uhum.

**Vitor Gabriel Moura De Oliveira:** Isso até que eu ia falar. Eu acho que a estruturação de cartão de crédito que até esse momento não chegou na gente, mas o acompanhamento também vai acontecer nesse mesmo fluxo.

  
  

### **00:14:23**

  

**Vitor Gabriel Moura De Oliveira:** A gente precisa acompanhar os clientes, mas acaba os mesmos clientes,

**Aurelio Saraiva:** Uhum.

**Vitor Gabriel Moura De Oliveira:** pelo que eu entendi da proposta.

**Aurelio Saraiva:** Não, mas mas tranquilo aí. É assim, eu vou fazer tudo no mapeamento.

**Amanda Rieth Torbes:** Ah.

**Aurelio Saraiva:** Se eu ver que tem alguma coisa que precisa acionar vocês, eu aciono, tá? Mas só,

**Vitor Gabriel Moura De Oliveira:** Não,

**Amanda Rieth Torbes:** Tá,

**Vitor Gabriel Moura De Oliveira:** combinado.

**Aurelio Saraiva:** só para não ficar no direito do da p\*\*\*

**Amanda Rieth Torbes:** tá,

**Aurelio Saraiva:** do da lista de vocês com tanta coisa para fazer aí também,

**Amanda Rieth Torbes:** tá, tá.

**Aurelio Saraiva:** né?

**Amanda Rieth Torbes:** Beleza, combinado.

**Vitor Gabriel Moura De Oliveira:** Mas gente, muito obrigado, Arelia.

**Joicy Santos:** Obrigada

**Vitor Gabriel Moura De Oliveira:** Eu vou guardar um retorno de vocês e qualquer coisa a gente vai conversando.

**Amanda Rieth Torbes:** Obrigada. Valeu,

**Aurelio Saraiva:** Valeu, gente.

**Amanda Rieth Torbes:** gente. Ciao.

**Vitor Gabriel Moura De Oliveira:** Obrigado,

**Amanda Rieth Torbes:** Ciao.

**Vitor Gabriel Moura De Oliveira:** gente. Ciao. Ciao.

**Joicy Santos:** Ô Sim.

  
  

### **A transcrição foi encerrada após 00:15:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr