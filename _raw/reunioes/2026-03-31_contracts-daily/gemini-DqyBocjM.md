# ð Observações  

 31 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMzFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.80we9iz0lu6w) 

  

### Resumo

A equipe revisou o progresso do projeto e a refatoração do código, debatendo preocupações com a entrega de 6 dias e a importância de ajustar o ponto de score.  
  
**Satisfação e Preocupações de Entrega**  
Natan Rodrigues De Oliveira expressou satisfação com o código wrapper, embora Henrique Luiz Sousa alertou que a preocupação com a entrega de 6 dias pode exigir trabalho em dias atípicos, como sexta ou sábado. O tempo de trabalho será compensado com banco de horas, mas a preocupação com problemas de última hora permanece.  
  
**Avanço na Refatoração do Código**  
Natan Rodrigues De Oliveira relatou a subida de uma refatoração de state tests para contracts, tornando o código mais extensível para receber outros perfis e produtos como topup e garantidor, o que auxilia no auto equity. Maicon Barbosa Fiuza atualizou o arquivo catalog.info e foi incluído no signature manager.  
  
**Definido Tratamento do Ponto Score**  
O consenso foi de que o score deve vir via wrapper, seguindo o padrão de objetos já estabelecidos, o que prepara a equipe para o avanço do projeto. Para acelerar a entrega, Natan Rodrigues De Oliveira propôs a Maicon Barbosa Fiuza que assuma a parte de cancelamento, permitindo paralelizar o trabalho nos 3 itens restantes.

### Detalhes

  - **Apreciação pelo Código e Preocupações de Entrega**: Natan Rodrigues De Oliveira expressou satisfação com o código \*wrapper\* de Maicon Barbosa Fiuza, que facilitou a entrada V1 e tornou o processo mais encaminhado do que esperavam ([00:00:00](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.xfmwhm8ue7d2)). Natan Rodrigues De Oliveira compartilhou uma preocupação com a entrega prevista para o dia 6, pois o MFE deles ainda não recebeu requisições, levantando a possibilidade de problemas de última hora. Henrique Luiz Sousa alertou que, devido ao prazo definido, pode haver necessidade de atuação em dias como sexta ou sábado, e que o tempo de trabalho será marcado e combinado com banco de horas ([00:02:01](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.2qebntyen07n)).
  - **Discussão sobre o Ponto de Score**: Natan Rodrigues De Oliveira levantou a necessidade de tratar o ponto de \*score\*, que estava mais interno ao \*draft state\*, para determinar como será acessado. Maicon Barbosa Fiuza sugeriu que, se o \*score\* vier via \*wrapper\* (LAP), ele já deve vir montado, seguindo o padrão de objetos já estabelecidos. O consenso foi de que, ao resolver a parte do \*score\*, a equipe estará mais preparada para o avanço do projeto ([00:01:10](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.nmjnrgmlwlow)).
  - **Atualizações e Refatoração de Código**: Natan Rodrigues De Oliveira relatou a subida de uma refatoração de \*state tests\* para os \*contracts\*, visando preparar o código para receber outros perfis e produtos, como \*topup\* e \*garantidor\*. Essa refatoração tornou o código mais extensível, permitindo estender funcionalidades sem alterar o fluxo principal, o que também auxilia nas questões de \*auto equity\* ([00:04:04](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.dzozuzp3x6pe)). Maicon Barbosa Fiuza mencionou ter atualizado o arquivo \`catalog.info\` com novas informações para \*contracts\* e agradeceu Natan Rodrigues De Oliveira por incluí-lo no \`signature manager\` ([00:05:08](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.hewl5hbz68cp)).
  - **Progresso e Agendamento de Tarefas**: Natan Rodrigues De Oliveira informou que abriu uma solicitação para incluir os \*endpoints\* no \*toolkit\* e está aguardando aprovação da liderança (Edu ou Aurélio) para dar seguimento a esse \*card\* ([00:05:08](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.hewl5hbz68cp)). Renata Dias Batista criou tarefas relacionadas ao \*endpoint\* de cancelamento de contrato, detalhando a concorrência e as necessidades de desenvolvimento em \*contracts\* e \`SGM\` (onde uma rota era usada apenas em testes). Renata Dias Batista planeja agendar uma reunião para refinar a tarefa de documentação, que será auxiliada por Natan Rodrigues De Oliveira, para liberar o cronograma de tarefas ainda hoje ([00:06:10](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.f1gpdgppbcm8)).
  - **Revisão de Prioridades e Paralelização de Tarefas**: Natan Rodrigues De Oliveira compartilhou que a parte de orquestração foi despriorizada, mas muito trabalho já foi feito para tornar o código extensível. O trabalho realizado por Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira será aproveitado para outras finalidades, além da orquestração ([00:07:23](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.yxu0u6jo2y36)). Natan Rodrigues De Oliveira propôs que Maicon Barbosa Fiuza assuma a parte de cancelamento, o que permitiria paralelizar o trabalho e avançar na entrega dos três itens restantes ([00:08:26](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.ioec3wcib5hx)).
  - **Garantia de Contexto e Suporte para Testes**: Henrique Luiz Sousa enfatizou a importância de garantir que todas as pessoas tenham o contexto de todas as iniciativas em andamento, confirmando que Maicon Barbosa Fiuza já estava a par do contexto do \*endpoint\* de cancelamento. Natan Rodrigues De Oliveira se ofereceu para ficar em contato com Renato e auxiliar nos casos de teste de \*auto equity\*, incluindo a correção de \*bugs\* no \*back\* ou \*front\*, visando maior paralelização ([00:09:19](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.ltc1unoqrsli)). Guilherme Malinski informou que vai atualizar o registro no \*board\*, contabilizando as tarefas no Q2 e ajustando o tempo de trabalho conforme as tarefas forem sendo puxadas ([00:08:26](https://docs.google.com/document/d/1Dxx0i-3XyR6tG5Ur24TyyUKYUG_QSN_59YMDqyBocjM/edit?ouid=108913238464406425154#heading=h.ioec3wcib5hx)).

### Próximas etapas sugeridas

  - \[Renata Dias Batista\] Refinar Tarefa: Revisar documentação do Alcova/Mateus. Refinar tarefa para liberar previsão de trabalho.
  - \[Maicon Barbosa Fiuza\] Assumir Cancelamento: Puxar a tarefa referente à parte de cancelamento.
  - \[Guilherme Malinski\] Atualizar Quadro: Ajustar tarefas no quadro conforme forem puxadas. Atualizar contabilidade de tempo e entrega.
  - \[Natan Rodrigues De Oliveira\] Suporte Auto Equity: Contatar Renato para casos de teste de auto equity. Ficar à frente de arrumar bugs no back ou front.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1KRTU4Anik4Mz12rrZ6jDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 31 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** Alô,  
**Maicon Barbosa Fiuza:** E beleza.  
**Natan Rodrigues De Oliveira:** você tá bom?  
**Maicon Barbosa Fiuza:** Tô bem, bicho. Meio gripado, mas estamos aí.  
**Natan Rodrigues De Oliveira:** Hum. Tadinho, pô. Eu eu tava todo preocupado com com autoe equity nova esteira passando por aqui, mas cara, aquele código que tu fez do lapper,  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** né, que você bate lá na lap para meio que fazer como se fosse a entrada da V1, ficou sensacional,  
**Maicon Barbosa Fiuza:** É o nosso queridaço com o pilot ali.  
**Natan Rodrigues De Oliveira:** bichão.  
**Maicon Barbosa Fiuza:** Eu falei para ele, amigo, eu sei o que tenho que fazer. tu farairia por mim? Aí ele falou: "Sim, faço, meu amigo". Aí ele foi lá e  
**Natan Rodrigues De Oliveira:** Assim senhor, pô. Mas ficou muito bom, mano. E aí assim,  
**Maicon Barbosa Fiuza:** fez.  
**Natan Rodrigues De Oliveira:** eh, eu, eu tava cheio de preocupação, nossa, como é que eu vou receber aquilo? Como é que eu vou receber aquilo ali?  
   
 

### 00:01:10

   
**Natan Rodrigues De Oliveira:** E parece que as coisas estão bem mais encaminhadas do que eu achava que tava, muito por conta desse massa.  
**Maicon Barbosa Fiuza:** De boa, pô. Tamo junto.  
**Natan Rodrigues De Oliveira:** E aí eu só eu só preciso só bater um ponto numas coisinhas  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** aqui,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** eh, como score, porque o score tava e tava um pouco mais para dentro ali do do draft state, né? Aí eu só preciso ver como é que a gente vai pegar.  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Mas eu acho que matando essa parte de score, a gente já estaria um pouco mais preparado.  
**Maicon Barbosa Fiuza:** É o se o score vier na lap mesmo, acho que ele já vem montado, né? Se eu que eu tinha olhado aí nem precisa nem tipo uma chamada externa,  
**Natan Rodrigues De Oliveira:** É, é, a ideia era  
**Maicon Barbosa Fiuza:** já pega da lap ali e só utiliza o objeto ali que é é igual o nosso cruer.  
**Natan Rodrigues De Oliveira:** ver.  
**Maicon Barbosa Fiuza:** Acho que o pessoal até seguiu o mesmo padrão.  
**Natan Rodrigues De Oliveira:** É fácil. É fácil.  
   
 

### 00:02:01

   
**Natan Rodrigues De Oliveira:** Mas aí eu só tô mesmo pensando assim,  
**Maicon Barbosa Fiuza:** É bom morrer de  
**Natan Rodrigues De Oliveira:** é, não, porque, cara,  
**Maicon Barbosa Fiuza:** certeza.  
**Natan Rodrigues De Oliveira:** eu tô eu tô um pouquinho incomodado, vou até compartilhar com você. Eh, porque assim, a ideia era entregar dia se, né? Dia 6,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** em teoria tem que tá tudo certinho, mas tipo ele eles não tão usando o nosso MFE, não chegou nenhuma requisição aqui ainda.  
**Maicon Barbosa Fiuza:** É, não tá coração  
**Natan Rodrigues De Oliveira:** Aí eu fico pensando e eu fico pensando sexta-feira Aurélio e Maçã falando pra  
**Maicon Barbosa Fiuza:** chega  
**Natan Rodrigues De Oliveira:** gente: "Bichão, tá dando um erro aqui, encontra que vocês t que resolver". Meu Deus do  
**Henrique Luiz Sousa:** sexta. E se for no sábado?  
**Natan Rodrigues De Oliveira:** céu.  
**Guilherme Malinski:** Что?  
**Maicon Barbosa Fiuza:** pesadelo atualizado.  
**Henrique Luiz Sousa:** É, eh, ó, eu eh falando de experiências passadas, gente, pode acontecer,  
**Guilherme Malinski:** Yeah.  
**Henrique Luiz Sousa:** tá? De de chegar ali.  
   
 

### 00:02:47

   
**Natan Rodrigues De Oliveira:** Sim.  
**Henrique Luiz Sousa:** E aí vamos eh não não foi cogitado isso ainda, né?  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** Mas vale a gente já deixar alinhado assim, se se for necessário a gente atuar, né? Vamos marcar o tempo e a gente combina o banco de horas também depois no na no na semana seguinte ali ou no momento que que a pessoa que precisar atuar ficar ficar por ali, tá? Mas eh não vou dizer que não pode acontecer porque eh é uma entrega que a gente tem ali esse prazo já definido, né? E e eles podem sim seguir quarum na na na quinta, na na sexta, no sábado e e ter alguma necessidade, tá? Eu espero que não. Eh, tá bem organizado a condução, né, do projeto, tem caminhado muito bem, mas só o alerta assim.  
**Natan Rodrigues De Oliveira:** Não fechou. A gente já tá bem calejado com BSP. BSP era era movido a isso, né? Mike e Renata podem me falar aí. BP era assim também.  
**Henrique Luiz Sousa:** Nossa, é, faz, às vezes faz parte,  
**Natan Rodrigues De Oliveira:** Sim.  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** Então tá.  
   
 

### 00:04:04

   
**Natan Rodrigues De Oliveira:** Bora lá.  
**Maicon Barbosa Fiuza:** Bora.  
**Natan Rodrigues De Oliveira:** Acho que tá para começar.  
**Henrique Luiz Sousa:** Bora.  
**Maicon Barbosa Fiuza:** Posso puxar aqui hoje? Deixa eu lançar na delita aqui. Gente, minha internet tá um pouquinho ruinzinha, mas tá aparecendo aí para vocês.  
**Renata Dias Batista:** Sim.  
**Natan Rodrigues De Oliveira:** Tá  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** sim.  
**Henrique Luiz Sousa:** Tá.  
**Maicon Barbosa Fiuza:** Alguém quer comentar algum de don aqui?  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** Podemos pô.  
**Natan Rodrigues De Oliveira:** só para só para repassar aí,  
**Maicon Barbosa Fiuza:** Eh  
**Natan Rodrigues De Oliveira:** eh,  
**Maicon Barbosa Fiuza:** Ah.  
**Natan Rodrigues De Oliveira:** eu subi pro contracts hoje hoje de manhã. eh aquela aquela refaturação das state tes né? Então agora a gente tá muito mais preparado para receber outros perfis, outros produtos, seja topup, garantidor, outros clientes ali, tá? Porque agora a gente vai poder estender eh o que a gente precisa fazer para cada tipo de produto e não precisar alterar a esteira principal, então ficou muito mais extensível o código, tá, digamos assim.  
   
 

### 00:05:08

   
**Natan Rodrigues De Oliveira:** Então, foi uma baita refaturação, tá bem interessante. E aí em cima dela, eu tô repassando ali as questões de autoe equity que eu comentei agora com vocês.  
**Maicon Barbosa Fiuza:** Boa, mano. Tem esse de colocar os end points no tu kit. Eu vi que tu já abriu, né, pessoal?  
**Natan Rodrigues De Oliveira:** É, eu eu abri,  
**Maicon Barbosa Fiuza:** Tá.  
**Natan Rodrigues De Oliveira:** eu só tô esperando o approve de alguém ali da liderança, né? Então,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** o próprio o próprio Edu ou o próprio Aurélio, eles dando um aprovecho esse card, tá?  
**Maicon Barbosa Fiuza:** Show demais, mano. Esse daqui eu atualizei o catalogo. Info com as novas infos estão pedindo no contrats aí já subiu até mandar pra don. Aí eu vi que tu colocou no signature manager que eu acabei esquecendo lá. Valeu demais. para don e eu acho que alguém quer comentar alguma dessas aqui? Eu vi que tem algumas novas aqui. Acho que a remapeou, né?  
   
 

### 00:06:10

   
**Renata Dias Batista:** Isso é, essas aí eu criei eh com relação ao eco de cancelamento de contrato. Então eu dei mais uma olhada, conversei com Natânia a questão do da concorrência, como que a gente, né, como que eu pensei ali em tratar. Eh, e aí descrevi mais ou menos ali o que que eh deveria ser ser feito. Então, no contrat tem bastante coisa ali para fazer e no SGM eu notei que eh o a rota lá ela só era usada nos testes. Então, tem que colocar ali no controller eh e fazer eh e analisar ali certinho se é isso mesmo que eu que eu vi ou se tem mais coisa ali para poder mexer. Eh, então fica essas duas aí. E eu queria puxar hoje uma reunião pra gente dar uma olhadinha no na documentação. Eh, nossa, eu sempre esqueço o nome dele que o Natã vai ajudar, ó, que o Isso é o Cova passou pra gente.  
**Maicon Barbosa Fiuza:** É o Alcova lá,  
**Renata Dias Batista:** Então,  
**Maicon Barbosa Fiuza:** Mateus.  
**Renata Dias Batista:** hoje agora eu vou conseguir mesmo dar uma olhadinha e a gente refinar essa tarefa hoje mais pro final do dia paraa gente poder liberar toda essa previsão ali de tarefas e já começar a fazer ela também.  
   
 

### 00:07:23

   
**Maicon Barbosa Fiuza:** Show demais, mano. Vamos sim.  
**Natan Rodrigues De Oliveira:** Tá aí. Ô, gente, só para aproveitar e compartilhar com vocês aqui. Eh, eu até pedi acesso ao Guia ali, ele me passou hoje pela manhã. Eh, era mais ou menos isso que a gente planejou, né, na semana passada e levou ali para para PIP Plane, né, que a gente apresentou pro pessoal. E aí eu queria ver com vocês assim, porque essa parte de orquestração, ela como ela foi ela foi um pouco desperiorizada, só que a gente fez bastante coisa aqui do nosso lado. Eh, o que o Maon fez, o que eu fiz também para deixar a esteira extensível ali para outros produtos, pô, foi de uma super ajuda. E a gente vai aproveitar esse código para depois também, né? Não, só para para orquestração. Mas aí a gente meio que matou esse cara e aí a gente fica com esses três caras aqui. Eu até queria ver, eu eu tava conversando com a Rei ali, eu queria ver se ela pudesse voltar para cá, porque ela que meio que tava puxando, né? ela já fez todo o refinamento, ela vai puxar também uma agenda hoje à tarde.  
   
 

### 00:08:26

   
**Natan Rodrigues De Oliveira:** E aí a gente conversa sobre esses três, esses dois pontos aqui e aí se alguém pudesse puxar esse cara, eh, queria ver eh, Maicon, se você se você conseguir puxar o essa parte do cancelamento.  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Aí a gente consegue a gente consegue, eh,  
**Maicon Barbosa Fiuza:** Dale  
**Natan Rodrigues De Oliveira:** dar uma uma paralelizada aqui também e já ver de entregar esses três caras aqui. Que que vocês acham? Pode ser.  
**Maicon Barbosa Fiuza:** fechadão.  
**Renata Dias Batista:** Boa.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Fechou.  
**Natan Rodrigues De Oliveira:** Так.  
**Guilherme Malinski:** Aí eu vou atualizando ali, tá? Ali ele tá contabilizando só a partir de Q2. Aí conforme a gente for puxando no board ali essas tarefas, eu vou ajustando para trás, né? Porque ali nem começou a primeira semana ainda, tá? Só para avisar também que daí vai contabilizando quanto tempo a gente tá, quando a gente entregou também. Fechou,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** mano.  
**Natan Rodrigues De Oliveira:** E aí eu vou ficar ali.  
   
 

### 00:09:19

   
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** Manda aí, Henrique. Perdão.  
**Henrique Luiz Sousa:** rapidinho, rapidinho. Eh, aí só é importante a gente tentar garantir que todo mundo tem contexto, né, de todas as as iniciativas que a gente tá tocando. Eh, a a rei puxou a a quebra ali, né, das tarefas do end point de cancelamento. Eu imagino que o o Natan já tá meio por dentro. Só Maon, você também tá, já tá por dentro desse contexto.  
**Maicon Barbosa Fiuza:** Sim, sim. Eu tava  
**Henrique Luiz Sousa:** Ah, de boa, boa, boa, maravilha. Então, tranquilo. Aí é só a gente bater um papo das outras duas mesmo no refinamento. Então, era só essa a minha preocupação.  
**Natan Rodrigues De Oliveira:** Boa.  
**Henrique Luiz Sousa:** Beleza, gente?  
**Natan Rodrigues De Oliveira:** Fechou. Aí a gente pode aproveitar nessa agenda que a que a R vai puxar hoje à tarde. Eh, aí só um ponto também, eh, eu posso ficar ali em contato com o Renato para casos de teste ali de auto equity, tá? Se a gente precisar de arrumar um bug aqui no back, arrumar um bug no front, no front, eu posso ficar um pouco à frente disso também, até pra gente poder paralelizar um pouco mais aí. Fechou? M.  
   
 

### A transcrição foi encerrada após 00:10:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr