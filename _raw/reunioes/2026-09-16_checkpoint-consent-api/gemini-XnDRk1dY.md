# **ð Observações**  

 set. 16, 2026

## **Checkpoint - Consent API**

convidado [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Aline Pacheco Ferreira](mailto:aline.pacheco1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Vitor Marliere](mailto:vitor.marliere@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Jota~~](mailto:joao.galvao@creditas.com) [~~Tuane Westphal~~](mailto:tuane.westphal@creditas.com) [~~Carlos Gabriel Sluzala~~](mailto:carlos.sluzala@creditas.com) [~~Felipe Garcia De Oliveira~~](mailto:felipe.garcia@creditas.com) [~~Olívia Gabardo~~](mailto:olivia.cruz@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com)

Anexos [Checkpoint - Consent API](https://calendar.google.com/calendar/event?eid=MmlvbnJjbGxjb2VudTFwYzNkdm80djhiZWRfMjAyNjA5MTZUMTMwMDAwWiBsZW9uYXJkby5jcnV6QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?usp=drive_web&tab=t.slmfugv2u87j) 

  
  

### **Resumo**

Reunião definiu padronização de campanhas via CRM e abordou riscos regulatórios com parceiros estratégicos.  
  
**Bloqueio de comunicações promocionais**  
Riscos regulatórios impulsionaram a criação de soluções para interromper comunicações promocionais não autorizadas. A base de consentimento foi consolidada para viabilizar bloqueios imediatos.  
  
**Integração Braze e CRM**  
A integração com Braze já está operacional através de flags. Ficou decidido que o sistema rejeitará campanhas de CRM que não seguirem rigorosamente os novos padrões de especificação.  
  
**Riscos regulatórios com parceiros**  
Conflitos entre vendas automáticas de cartões por parceiros e diretrizes de consentimento exigem revisão contratual urgente. A liderança avalia impactos financeiros e legais associados a esses modelos de cross-selling.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Revisão de contratos de parceria e oferta de produtos** O grupo deliberou que os conflitos entre as regras internas de oferta de produtos e os contratos de parceria vigentes exigem revisão jurídica e alinhamento com a liderança.

  

## **Alinhada**

  - **Documentação e diagrama de fluxo de consentimento** O time estabeleceu que será criada uma documentação com o diagrama de fluxo detalhando como as informações de parceria alimentam o sistema de consentimento, a Braze e o Transparency.
  - **Padronização e prazos para campanhas de marketing** A equipe alinhou que Tom definirá um padrão e um prazo para que as campanhas especifiquem os produtos, após o qual o sistema passará a rejeitar campanhas fora do padrão.

  
  

### **Próximas etapas**

  - \[Communication\] Implementar bloqueio Customer: Implementar travas para impedir o envio de comunicações promocionais na base de clientes.
  - \[Chinnon Santos\] Criar diagrama de fluxo: Desenvolver um diagrama técnico que detalhe a integração das parcerias no sistema.
  - \[Chinnon Santos\] Documentar fluxo de dados: Documentar o caminho dos dados desde a entrada até o consumo pelo Braze e outros sistemas.
  - \[Tom\] Padronizar campanhas CRM: Metrificar as campanhas mais volumosas e definir um cronograma para que os times se adequem ao novo padrão de comunicação.
  - \[Chinnon Santos\] Revisar contratos de parceria: Submeter a discussão sobre conflitos em contratos de parcerias e oferta de produtos aos líderes Daniel, Lucas e ao jurídico.

  
  

### **Detalhes**

  - **Implementação da Solução de Bloqueio para Parceiros**: Chinnon Santos discute a criação de uma solução para evitar o envio de comunicações promocionais de marketing para parceiros, motivada por riscos regulatórios e multas recentes como a aplicada à Uber, conforme apontado pela NPD ([00:00:01](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.y6ejlvdztmn7)) ([00:01:22](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.d547ylh8xjlh)). A base de consentimento foi salva para que a área de Communication realize os bloqueios necessários, embora os canais de atendimento ao cliente ainda exijam ajustes ([00:00:41](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.qrfcmvyboiws)). Chinnon Santos aponta que Charlie, Tom e Carlos estão focados em desenvolver uma solução abrangente para resolver todos os problemas estruturais ([00:02:01](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.1c2sknh5qnha)).
  - **Ajustes no Aplicativo e Aprovação de Pull Request**: Chinnon Santos aborda o contexto de desenvolvimento liderado por Charlie, Tom e Carlos para encontrar caminhos e apresentar soluções aos envolvidos ([00:02:31](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.nnuoa3pf4gje)). A aplicação de aplicativo é destacada por ser o único local onde clientes podem atualizar dados como telefone e e-mail, seguindo o fluxo desenhado por Zanon. Carlos deixou o pull request pronto na nova aplicação, restando apenas a aprovação final para subida ([00:03:34](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.o3holvy2hnd8)).
  - **Integração com Braze e Documentação de Fluxos**: Chinnon Santos relata que a integração com a Braze já está operacional por meio de flags, enquanto a área de Communication ainda precisa implementar as regras nos canais de customer ([00:05:30](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.h8a4c1casr83)). É solicitada a criação de uma documentação com um diagrama de fluxo detalhando como as informações chegam à base de consentimento, alimentam a Braze e a transparência, além de prever versionamentos V1 e V2 para as alterações na Braze ([00:06:02](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.nbdu80votfd8)).
  - **Padronização de Campanhas e Prazos pelo CRM**: Chinnon Santos aponta que muitas campanhas do CRM carecem de especificações de produto, dificultando o bloqueio adequado. Tom assume a responsabilidade de metrificar as campanhas mais volumosas, realizar ajustes para adequá-las ao novo padrão e estabelecer um prazo para que as demais equipes se adaptem ([00:07:52](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.8nh84fkgqcnh)). Após esse período, o sistema passará a rejeitar campanhas sem padronização ([00:08:19](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.jw6f1mv67g9s)).
  - **Conflito entre Vendas de Cartões por Parceiros e Regras de Consentimento**: Chinnon Santos discute o conflito regulatório gerado quando parceiros oferecem e emitem cartões de crédito automaticamente para clientes, colidindo com as diretrizes de consentimento e comunicação ([00:09:00](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.q7qaw04vtdxt)). O tema envolve cenários onde limites, como os valores de 30.000, 25 ou 5, são liberados compulsoriamente na jornada ([00:10:29](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.k9as0h7jket2)). O assunto foi levado a Forcan, Sérgio, Mazuta, J, Daniel e Lucas para reavaliação de contratos e alinhamento de estratégias ([00:10:00](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.4nuauyewmctq)) ([00:11:38](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.eitosayh9pyx)).
  - **Análise de Riscos, Multas e Regras para Clientes na CCB Mãe**: Chinnon Santos aborda a necessidade de avaliar perdas e cobranças de multas associadas a parceiros como o PicPay ([00:12:39](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.6xzb7tn62hk4)). A discussão analisa se as restrições de cross-selling aplicam-se apenas a leads sem contratos fechados ou também a clientes novos convertidos por meio da CCB mãe ([00:13:35](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.2dxn3kycf3mx)). Chinnon Santos enfatiza que a liderança, composta por J, Forcan e Sérgio, deve ser mantida informada sobre essas decisões estratégicas ([00:11:38](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.eitosayh9pyx)) ([00:15:34](https://docs.google.com/document/d/1EEehQOf94dUB6HQqy42dA_0U_zWarZoL8AuXnDRk1dY/edit?ouid=108913238464406425154#heading=h.htasg8cffirw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1xdviXm6Ti3lq4VYLOKhDxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 16, 2026

## **Checkpoint - Consent API - Transcrição**

### **00:00:01**

  

**Chinnon Santos:** Ah, não. Só soltar. Ah, é, acabei de entrar. É, entra aí só para transcrever. Você a gente queria fazer status. É isso. E tem tempo que pode seguir trabalho. Eh, a gente conseguiu chegar numa solução que resolve aqueles específico de não mandar comunicação promocional de marketing e a BR para parceiros que chegou um caminho e a gente fez parte da solução para isso.

  
  

### **00:00:41**

  

**Chinnon Santos:** Uhum. A gente tem agora a base aqui, a base de consentimento salva e que Comunication pode consumir para bloquear. Comunication tá fazendo trabalho para para fazer essa trava e um centro e já funcionou. que a gente precisaria atuar ainda é para o que que chega pela customer chega pela customer aí hoje trabalhar ali que ainda para fazer esses bloqueios. Aí depende do Só isso. E já definiu até desenhou qual é a solução, mas qual tá eh pensar?

  
  

### **00:01:22**

  

**Chinnon Santos:** Sim. Então acho que esse é a coisa que ficar mais latente de dor assim porque já aconteceu dois problemas na três a gente não pode ter um pai. É um negócio que a gente queria queria aí te dá clareza que isso não resolve todos os problemas, isso é só pequenas cas que uma dor que a gente precisa resolver no momento que tá que tem um problema maior do mesmo jeito que exclusão de compra a gente vai trabalhar na mesma dinâmica de vamos resolver agora tentar entender mesmo que a gente bater trabalho lá na frente a gente precisa travar esse agor porque a gente tá perto de de ter problemas.

  
  

### **00:02:01**

  

**Chinnon Santos:** Então a NPD pode trouxeram pra gente, teve a primeira, o Uber tomou a primeira multa, então a gente tá na parte do final de contas. Então a gente tá tentando mapear esses que são mais críticos, mas nenhum dos dois resolve todos os problemas. Para resolver todos os problemas a gente colocou Sherley eh staff de app para começar a pensar na solução completa e conseguiria resolver todos os problemas de todas as que se trou, tá?

  
  

### **00:02:31**

  

**Chinnon Santos:** Eh, então beleza. Acho queou. Vamos começar então aí. Eh, eu acho que aí precisa não ter recorrência ainda das discussões aqui. Eh, Charlie, eu acho que não é uma pessoa ideal, tá? Charlie tá lá no contexto de tá falando no contexto crias inteiro. É, na realidade ali é um grupo que tá o Charli Tom e o Carlos.

  
  

### **00:02:57**

  

**Chinnon Santos:** Ah, tá. Tá? E aí eles estão responsáveis por eh encontrar entre eles ali uma solução e eh conversando com as pessoas fazem sentido. Então vai est participando da discussão também junto com eles para eles tentarem encontrar o caminho para ir apresentando para para todos os envolvidos. Assim seu seus alunos seu aluno tá pensar com ele, né? Eh, você nem me vou ver tanto aqui. Não, eh, cheia envolvido os anos, mas é, eh, acaba essa parte do discoteiro.

  
  

### **00:03:34**

  

**Chinnon Santos:** Agora essa parte específica do falando de parceiros, acho que falta só uma aprovação sua para subir profissão, não é? Você tinha pedido alguns ajustes, não. Acho que o time já fez, né? É, o Carlos já fez. nas na aplicação nova, a parte de app, Aurélio, é mais é porque vai ser o não tem consar, então ele não subiu o PR, só deixou pronto, tá?

  
  

### **00:04:14**

  

**Chinnon Santos:** Então pede pro Carlos para a gente consegue resolver do pior. Outros parceiros a gente já tem uma tranquilidade maior e aí e conforme a gente avançar na solução geral, a gente fecha ali com algum a gente chama assim para você conhecer a solão, porque deve ter algum pouco de passar. É, é essa parte do app é porque é o único local que o o cliente hoje tem a capacidade de atualizar os dados dele. Então assim, telefone, e-mail, hoje qualquer outro lugar não não permite lá, permite que ele já tá logado, que o foi até um fluxo que o o o Zanon passou.

  
  

### **00:04:55**

  

**Chinnon Santos:** Por isso que estamos envolvendo app, porque questão de habilitar, desabilitar pro produto, vai ficar tudo lá onde tá numa parte, já que tem só uma flag. Tá, é, tem um outro ponto que depois que a gente definir a solução, talvez seja necessário fazer para para desenvolver, sabe? Qual que fazer o time que vai ter capaz de para desenvolver? Então a gente eh tá deixando bem próximo já para ele acompanhar, mas a gente envolveu todos os uma dúvida.

  
  

### **00:05:30**

  

**Chinnon Santos:** Eh, OK, coloca a aplicação ali, né? e começar a limitar com dados, tá? OK. Eh, integrado com a com a brazer para poder se manter isso essa então essa parte já tá falando, como agora já funciona sai lá, a gente já começa aar esses dados da fegue fazer um bloqueio na communications, mas não precisa Yeah. precisa fazer mais nenhuma alteração, isso já tá funcionando, tá?

  
  

### **00:06:02**

  

**Chinnon Santos:** Isso vai valer também para customer para customer ainda não está não está implementada. Aí eu preciso implementar para funcionar na quem vai fazer isso? Comunication. Tá. Eh, OK. Aí só falta aqui na na ali, tá? Abri o o criar a profissão. Eu acho que vai só um ter um diagrama dele, como é que que vai tá ali, só para ficar documentado ali, tá?

  
  

### **00:06:27**

  

**Chinnon Santos:** Mas é aí é só o documento. Aí a gente é só finaliza esse detalhe, né? E aí a gente já cria os mesm dessa dessação. Uhum. O só falta o item de quem vai tá conectado com a brace, né? No diagrama de fluxo que você quer? É, eu acho que vale entender como é que funciona essação. Ou seja, a gente já sabe que existe a consciência e que vai ter os dados.

  
  

### **00:06:53**

  

**Chinnon Santos:** Uhum. Mas eu acho que eh vale trazer uma documentação, como que as informações chegam na na consiais? Uhum. Pelo menos essa de parceria, tá? Não sei o personagem, tá? Eh, como que isso alimenta braze e alimenta transpar? Perfeito. Acho que detalho, tá? Vamos conferir se tá sim.

  
  

### **00:07:17**

  

**Chinnon Santos:** E pode marcar também, né? V1 ali que tá vai mudar a brace. V2 coloca. Acho que o principal ponto é isso, a gente fechar essa parte de parcer conforme a gente for evolu e hoje um risco para são promocionais de marketing. Eh, eu a comunicação profional, então também provavelmente o problema a não ser que tem alguma régua fora do mapeado que o time do CRM disse que eles já conseguiram todos.

  
  

### **00:07:52**

  

**Chinnon Santos:** É, e o Tom também ia colocar um prazo, porque tem muitas campanhas que não especificam o produto. Aí a ele ia metrificar as mais volumosas e ele mesmo ia fazer essa esse ajuste, adequar o padrão novo, porque aí eles precisam saber também, né, se como é que eles vai barrar de um cliente que só precisa saber auto e de insurance. hoje não só vai a campanha. Aí ele ia padronizar isso, ia dar um tempo para pros demais times se adequarem.

  
  

### **00:08:19**

  

**Chinnon Santos:** Depois desse tempo ele não ia o sistema não ia aceitar mais essa falta de padrão, porque sem o padrão não tem como barrar. Aí isso já ser uma segunda etapa ali já depois que o Ja consente es tiver rodando, tiver todos os dados, aí vem essa segunda fase ali de adequação, prazo aí é communication. Eu acho que ainda tem um outro ainda que avançar, tá? que é certe parceiros comar vend cartão para todos Понятно.

  
  

### **00:09:00**

  

**Chinnon Santos:** Todos é regra mandou liga para todo mundo. E aí, cara, se alguém não eh alguém tem que assumir a frente desse negócio aí como jurídico e tá no negócio, porque eh a cidade é cá para todo mundo, eh procé para todo mundo. Ou seja, eh a essa questão de parcerias aqui, ela tá entrando em choque com o que a gente tá recebendo com Mas aí é quando só quando a pessoa já é cliente, não é só no lead.

  
  

### **00:09:29**

  

**Chinnon Santos:** Hã, é só quando ela já virou cliente, não quando ela ainda é um lead sem fechar o leader. Se a pessoa vem e vira lá, eh, o é assim, o cartão eh já é potado, já é liberado automaticamente. A pessoa tem que trazer exclusivamente out na na jornada, por exemplo, não quer ou padrão, todo mundo nasce com Então por isso que é por isso que eu dixa frente aí porque isso isso é a gente não da parrada, conselho, tá ligado?

  
  

### **00:10:00**

  

**Chinnon Santos:** vai continuar ligado, né? Porque isso a gente não pode, eu não posso ir lá e dizer não, eh, eu vou bloquear isso aqui porque a a direita que tá recebendo é de que levares conversou parceiros. Eu já eh eh eu já levei esse tema pro pro Forcan, tá? Forcando tá por dentro. Eu expliquei a situação também tem uma uma lá e açúc também, tá?

  
  

### **00:10:29**

  

**Chinnon Santos:** Só para para se você quiser se resguardar aí, a gente já levou esse tema aí porque entre conflito com toda a estratégia que é o sistema de Então o que sobra ali ele tem 30.000 pegou só 25, sobrou cinco, automaticamente ele pega um cartãozinho com cinco de limite direto olha só mesmo que mesmo que não sobra nada você ah já chega na casa da pessoa é que a medida que vai pagando a parcela, vai liberando o limite para ele bota ah limite é acho que esse daqui vai amigão mesmo que fechou contrato parceiro que tá Claro.

  
  

### **00:11:10**

  

**Chinnon Santos:** Lá cartão de crédito aí é tem que ou e até entender os contratos tem que rever os contratos. É porque o pique isso porque ele tiou justamente por isso, né? A gente tava oferecendo seguro de alto que é alto também pro produto de alta. Eles não, a gente só tem só auto só auto não quero seguro não. Aí cartão também é meio que um agregado, né? Ali, né?

  
  

### **00:11:38**

  

**Chinnon Santos:** Aí é isso. E é um produto que eles têm, né? cartão, diferente, mas é diferente, acho que vale, acho que essa coisa mais a gente já levar ainda aqui, já levar pro J, Daniel, Lucas, galera, essa questão a gente precisa de mas a gente tem Yeah. aqui que é o o Sérgiocano e Mazuta ciência de acordo. Então a gente tem tá resguardado que essa é a decisão da Credintas agora entender como pra gente é que eu acho que assim é é uma lição na cabeça, tá?

  
  

### **00:12:13**

  

**Chinnon Santos:** Mas talvez as informações não estão chegando de forma clara, por exemplo, o Sérgio, os conflitos e interessem os parceiros, tá? Eh, talvez ele que tenha entre na cabeça dele, mas tá lá perdido lá enquanto alguém puxasse a memória de que existe o problema. É falar assim:"Ah, não tá todo mundo, ó, a gente tem contratamente a queb a gente ofereceu outro produto nosso para um pass para um cliente que chegou vir a parceira".

  
  

### **00:12:39**

  

**Chinnon Santos:** Eh, e o que que que tem, o que acontece se a gente fazer isso? É, eh, recente de contrato para dar multa? Sim. O que que acontece? Aí você pega os aí você pega os números do Pick Pay, o Pckpace vai contando com a gente qual que é a perda que a gente tem. E ele cobrando multa, qual o valor da multa? Tem que levar esse processo para ele falar:"Ah, beleza, vou poder risco".

  
  

### **00:13:02**

  

**Chinnon Santos:** Uhum. Ou ele fala:"Não, não, pera aí. É, é, eh, assim, hoje na esteira da nova da não existe uma parceria, não existe. A hora que ele falar, vamos liberar 100% mundo vai para 100% da da orelha do do líder. pessoal que já tem. Pronto. É pedi ali.

  
  

### **00:13:35**

  

**Chinnon Santos:** Tá pagando. Vai receber o cartão. Só cliente novo. Cliente novo. Ah, tá. Porque isso tá em volta de até frio naqu isso tá em volta com a questão de CCB mãe, tá? Tá em volta da CCB mãeão, né? que eh possa ser mãe eh possam oferecer os produtos eh sem fazer um novo psicop, né? É porque eu fiquei pensando a tem que faz do bem tem professor de casa.

  
  

### **00:14:12**

  

**Chinnon Santos:** Isso é uma dúvida, porque é é um é umação muito ruim. Se a gente cliente tá na nossa base, é os clientes, tipo, se a gente não pode oferecer outros produtos, fazer cross procel, não é o o problema do PPAY não, né, não é os clientes nossos, não, é os que são vem pela primeira vez pra gente através deles, mas depois que fecho, é uma regra se não posso pessoas.

  
  

### **00:14:35**

  

**Chinnon Santos:** É, a a é assim, mas eu acho que o problema não foi nem depois que fechou, porque a alta liderança foi fazer um teste lá e tudo e pá, já recebeu o e-mail. Aí, pô, mas eu não fechei nada, eu não contratei nada já. Então, é, então tem que entender se é cliente depois que fechou a gente pode oferecer produtos nossos diretamente ou é só se foi um lead que que chegou e que ainda não contratou.

  
  

### **00:14:59**

  

**Chinnon Santos:** Yeah. que a gente já tá querendo oferecer outra coisa, é separado também. É, e se se eu não me engano, tá posso eh tá lembrando corretamente, mas o provavelmente a nova teria um top, mas a pessoa que dá o topup a gente vai que tal e vai criar essa CB já com não tenho certeza se ele já vai liberar o cartão no processo de top junto, tá? Então, eh, é clientes noblos, mas talvez a gente pegue clientes antigos, inclusive, porque à medida que eles vêm fazendo pago, então volume porque a ideia é converter todos os clientes para essa ceremunha.

  
  

### **00:15:34**

  

**Chinnon Santos:** É, você vai levar pro J e ainda conversam focando tá entendendo chama de liga para acho que é uma decisão nossa, mas a gente nosso trabalho manter os informados questão. Mas beleza, esse foi esse é importante, né? Você você avisou que era diferentem eu avisei um colocando já, sabe? Então já tá simples, tá? As coisas vão passando perdidas por isso. É como trata de muito tema, né? Então é melhor deixar alguém que tá focada nisso. Beleza. Conseguimos os principais pontos que a gente tinha. É isso, né? Perf. Obrigado pela ajuda. A gente vai mantendo você aí você abaixou. Valeu,

  
  

### **A transcrição foi encerrada após 00:16:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr