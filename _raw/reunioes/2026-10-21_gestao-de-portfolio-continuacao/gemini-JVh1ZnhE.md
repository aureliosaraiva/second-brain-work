# **ð Observações**  

 out. 21, 2026

## **Gestão de Portfolio - Continuação**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Andre Zandona](mailto:andre.zandona@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Camila Vilela](mailto:camila.vilela@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com)

Anexos [Gestão de Portfolio - Continuação](https://calendar.google.com/calendar/event?eid=NDJlNGRzY2dhMHZlZTM5ZGlwbG11MmpudDcgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?usp=drive_web&tab=t.2m0rezvn91h8) 

  
  

### **Resumo**

Migração de dados avançando com debates arquiteturais da plataforma de negociação e impasses no Decision Hub  
  
**Status da Migração de Dados**  
Quase 3000 itens migrados com 110 restantes. Conclusão prevista para segunda-feira.  
  
**Evolução da Plataforma de Negociação**  
Apresentado redesenho da arquitetura invertendo fluxo para canais. Decisão de concentrar opções via aplicativo.  
  
**Cronograma do Decision Hub**  
Preocupação expressada com prazo de entrega do MVP. Decisão de criar casos de uso práticos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Inclusão da retomada no domínio de negociação** A inclusão do processo de retomada no domínio de negociação permaneceu inconclusiva devido a divergências sobre a separação dos fluxos operacionais e sistêmicos.

  

## **Alinhada**

  - **Evolução da plataforma de cobrança para negociação** A criação de uma camada unificada para lidar com clientes adimplentes e inadimplentes foi estabelecida como a evolução da plataforma de collections.
  - **Utilização do motor de decisão com inteligência artificial** A adoção do motor de decisão da originação integrado a um motor interno com inteligência artificial foi definida para estruturar o Decision Hub.
  - **Criação de camada de memória contextual** O estabelecimento de uma camada de memória contextual para os agentes e canais com atualizações recentes do cliente foi alinhado pelo grupo.

  
  

### **Próximas etapas**

  - \[Andre Zandona, Camila Vilela, Ana Lucia, Eduardo Costa\] Mapear Processos: Agendar uma reunião com o time para mapear e documentar o processo atual de negociação e retomada.
  - \[Ana Lucia\] Estruturar Plataforma: Desenvolver e compartilhar propostas sobre a estruturação e a possível integração ou separação da frente de retomada na plataforma de negociação.
  - \[Andre Zandona\] Proposta MVP: Elaborar e compartilhar uma proposta referente ao MVP do Decision Hub no Slack. Avaliar a viabilidade da proposta com os membros da equipe.
  - \[Ana Lucia\] Compartilhar Desenho: Enviar o material refinado sobre o desenho do sistema no canal até o final da semana. Disponibilizar a documentação para análise do grupo.
  - \[Ana Lucia\] Agendar Reunião: Marcar uma reunião com Sérgio para dar continuidade às discussões. Convidar as pessoas relevantes para participar do encontro.

  
  

### **Detalhes**

**Status da Migração de Dados**: Ana Lucia relatou que quase 3.000 itens foram migrados, restando 110, com previsão de conclusão até segunda-feira. Aurélio Saraiva e Ana Lucia discutiram a necessidade de aumentar o tamanho dos lotes e utilizar o final de semana devido à janela curta de tempo durante os dias úteis ([00:01:27](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.sxclyfmctj79)).

-----

**Evolução da Plataforma de Negociação**: Ana Lucia apresentou o redesenho da arquitetura, invertendo o fluxo para começar pelos canais e colocando os modelos em segundo plano, conectando a iniciativa à modernização de negociação discutida com collections e os times de estruturação ([00:03:05](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.sjp2s4up3brj)). Eduardo Costa confirmou que o desenho técnico da evolução da collections platform para negotiation platform ainda não havia sido apresentado ao restante da equipe ([00:05:43](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.cyvbaagpsmmk)).

-----

**Conceito e Tratamento da Retomada**: Ana Lucia levantou dúvidas sobre se a retomada deve ser considerada uma etapa de negociação ou um fluxo separado, gerando debates com Camila Vilela, Andre Zandona, Luccas Speranzini e Gabriela Marques sobre a dependência entre os processos e o momento em que a decisão de reaver o bem é tomada ([00:06:55](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.np2untcil67l)) ([00:12:05](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.317mb6pzbjm5)). Andre Zandona e Luccas Speranzini pontuaram que, embora a retomada não seja uma oferta direta, ela impacta e deve constar no contexto das decisões de negociação ([00:09:19](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.79g3dafsl453)) ([00:14:52](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.vfd99druiqc3)).

-----

**Integração de Sistemas de Retomada**: Thiago Goncalves e Camila Vilela discutiram que os fluxos de retomada dependem de escritórios externos e de ferramentas como Pipefy para rastrear cartões e processos, apontando a dor atual de comunicação entre as áreas de cobrança e retomada ([00:20:08](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.qmts96t28g7u)). Gabriela Marques e Ana Lucia concordaram que, embora sistemicamente possam ser separados, deve haver uma visão consolidada de tudo o que acontece no pós-originação do contrato ([00:17:06](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.rimu6ij9hl5n)) ([00:23:44](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.6txvakgc8pk0)).

-----

**Entrega Amigável versus Retomada Judicial**: Luccas Speranzini diferenciou a entrega amigável como uma dação em pagamento e uma oferta real de quitação, enquanto o ajuizamento e a retomada funcionam como instrumentos coercitivos e o último recurso adotado quando a relação com a pessoa cliente é considerada perdida ([00:25:51](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.u7inht9dpzfh)) ([00:30:15](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.x1amv9wzw9g4)). Camila Vilela reforçou que a retomada não beneficia a instituição nem a pessoa cliente, pois resulta na perda definitiva da parceria comercial ([00:29:15](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.rzuzdcwce1qq)).

-----

**Arquitetura do Decision Hub**: Ana Lucia explicou que a plataforma de negociação concentrará todas as opções exibidas para a pessoa cliente via aplicativo ou canais como WhatsApp, integrando-se a uma camada de Decision Hub que determinará as ofertas e o gatilho para iniciar fluxos como a retomada ([00:24:54](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.2biekocuwmf4)) ([00:33:55](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.uequkuz45iju)). Eduardo Costa destacou a flexibilidade da plataforma para trabalhar com diferentes motores, incluindo o Crive, motores internos e soluções de inteligência artificial ([00:32:29](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.usi6kij8ek6l)) ([00:41:10](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.871p3u4q9gio)).

-----

**Uso de Agentes de Inteligência Artificial**: Eduardo Costa mencionou que o time de Inteligência Artificial (AI Factory) desenvolveu agentes voltados para a validação de residência e renda, e a intenção é acioná-los através da plataforma de decisão centralizada para gerenciar isenções, validações e solicitações de documentos ([00:43:31](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.914i56gcgnt4)).

-----

**Memória Contextual e Segment**: Ana Lucia compartilhou o consenso de que a Segment não será o repositório de toda a linha do tempo, servindo principalmente como fonte de interações web e em aplicativo, e que haverá uma camada de memória contextual para prover um snapshot de atualizações recentes e relevantes aos agentes e canais ([00:45:57](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.sry2db5xak06)).

-----

**Cronograma e Impasses do MVP do Decision Hub**: Andre Zandona expressou preocupação com o prazo de entrega do MVP, argumentando que a demora de um a dois meses afasta o objetivo inicial de testar opções práticas rapidamente, enquanto Ana Lucia ponderou sobre o risco de desviar capacidade de um projeto estruturante ([00:49:28](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.ngm8y2864088)). Felipe Dias e Luccas Speranzini enfatizaram a dificuldade em compreender as responsabilidades exatas entre o Decision Hub, a camada de execução e os canais, sugerindo a criação de casos de uso práticos para tangibilizar o desenho ([00:52:59](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.dnppvs2q3jlh)).

-----

**Próximos Passos e Alinhamentos**: Ana Lucia comprometeu-se a enviar uma versão refinada do desenho arquitetural até o final da semana e agendar uma nova reunião com Sérgio e Ricardo para alinhar as frentes com a liderança de Andre Zandona, concluindo os debates sobre a segmentação e a modernização ([00:56:06](https://docs.google.com/document/d/1F8Xc52cdqTjmQUVXPf6Du-n0jv2bWWPveXgJVh1ZnhE/edit?ouid=108913238464406425154#heading=h.oqookpi8thtc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lEgxg3zKRNxxOObq4wrDDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **Gestão de Portfolio - Continuação - Transcrição**

### **00:01:27**

  

**Aurelio Saraiva:** Bom dia,

**Luccas Speranzini:** Ja.

**Ana Lucia:** Bom dia.

**Aurelio Saraiva:** Лалу.

**Ana Lucia:** Tudo bom?

**Andre Zandona:** Bom dia, gente.

**Felipe Dias:** Yeah.

**Ana Lucia:** Migramos quase 3.000 ontem, Aurélio. Mas até hoje é 10,

**Aurelio Saraiva:** Ah, acho que 3.000. A gente tem 100 e pouco, você falou,

**Ana Lucia:** 110.

**Aurelio Saraiva:** mas essa a ah,

**Ana Lucia:** Eu tenho que migrar tudo até segunda-feira,

**Aurelio Saraiva:** mas nesse ritmo aí você vai até o final do ano,

**Ana Lucia:** não é? Vai ter que usar o final de semana.

**Aurelio Saraiva:** mas eh a gente vai aumentar o os lote porque esse quado de lote aí não é

**Ana Lucia:** Sim.

**Aurelio Saraiva:** suficiente, né?

**Ana Lucia:** Não, n é porque a gente tem uma janela para fazer essa migração curta durante a semana. Depois eu te explico.

**Aurelio Saraiva:** Beleza. Так.

**Ana Lucia:** Galera vai ter que galera e eu, porque eu tô acompanhando eles à noite. A gente vai ter que fazer final de semana. Bom, acho que estamos todos aqui ou estamos a maioria de nós aqui.

  
  

### **00:03:05**

  

**Ana Lucia:** Vou começando, tá gente? Eh, puxei essa agenda porque desde a agenda Colonard a gente não voltou. Eh, confesso que muitos temas eu não consegui voltar nessa frente em partes, tá? Por quê? Eu, Thiagoe Aurélio, a gente continuou a conversa sobre a perspectiva das provocações que o Sérgio trouxe na agenda de segment e a gente tava ali com o Ricardo fazendo alguns alinhamentos, tá? Eh, e assim, eu ainda não tenho um Oi, Camila, tudo bom? Eu não tenho aqui uma visão final. Eu tenho rascunho que eu comecei a juntar. as coisas que eu, Aurélio e o Thago, começamos a falar ali com o Ricardo sobre o que que vai ser essa solução que o agente acorda rápido e pega todo o contexto da linha do tempo do cliente. Isso é uma conversa que a gente tá tá fechando ali. Eh, e aí eu vou começando agora a amarrar essas coisas com aquela aquele nosso desenho. Então, eh, relembrando, né, o foco da outra agenda que acabou ficando muito grande ali nos modelos e etc e tal, até por isso eu comecei a inverter o desenho, começar pelos canais e aí vai descendo e eu fui colocando os modelos ali meio que segundo plano.

  
  

### **00:04:29**

  

**Ana Lucia:** Vou compartilhar aqui minha tela só para vocês irem vendo. Mas de novo, só para trazer que isso aqui não é um desenho fechado, tá longe disso, tem vários erros nesse desenho, tá? Mas é só para vocês irem acompanhando. Então, eu comecei a inverter o desenho para explicar um pouco pro pro Sérgio no foco que ele quer, que é a questão de como a gente tem um catálogo de algumas coisas que a gente quer distribuir multicanais, né? E que nesse momento pode não ter a inteligência mais rebuscada do universo, aquela coisa toda, tá? E aí uma coisa sobre isso é que isso conecta de alguma forma com aquela modernização de negociação que a gente tá discutindo com collections, que a gente tá discutindo com time de estruturação e reestruturação. Isso não é uma conversa do nada assim, né, de agora assim. Então, quando a gente fala de MVP, na verdade para mim MVP é a primeira entrega que a gente vai fazer ali nessa modernização da negociação, tá? Então, só para trazer visibilidade pro fórum, não sei se todos já tão a par, né, e etc.

  
  

### **00:05:43**

  

**Ana Lucia:** Talvez o donar Esperanzini. Sim. Não sei se a gente já mostrou esse desenho técnico e dou para eles que a gente tava vendo ontem da modernização de negociação.

**Eduardo Costa:** Ainda não, porque na última agenda que a gente teve em conjunto, né, que a gente dividiu os assuntos de produto e engenharia, eh,

**Ana Lucia:** Uhum.

**Eduardo Costa:** a gente chegou nessa evolução, né, do da plataforma de negociação, mas a gente ainda não trouxe o retorno do desenho. Ok.

**Ana Lucia:** Tá,

**Aurelio Saraiva:** Так.

**Ana Lucia:** mas o ponto é que a gente tá criando uma camada que é a evolução da que hoje a gente chama de collections platform para negociation platform. Então, uma camada de plataforma que consiga lidar tanto com opções de negociação para clientes adimplantes quanto clientes inadimplantes. Collections trataria só de inadimplantes e a gente sabe que o nosso objetivo ele é mais macro aqui, tá? Eh, e é essa essa plataforma que conecta com os nossos canais e tudo mais. E aqui me gera a primeira dúvida, que é o ponto que a Camila vem levantando ali na no nosso canal e que eu também tenho dúvida, que eu acho que é importante a gente no grupo socializar.

  
  

### **00:06:55**

  

**Ana Lucia:** A gente considera retomada uma negociação ou retomada é uma etapa onde eu tentei negociar com o cliente, não consegui e agora eu entro com um fluxo de retomada. queria um pouco da perspectiva de negócio de vocês sobre a retomada, especificamente.

**Camila Vilela:** Posso até apoiar aqui na Lu, eh, que é minha dúvida também. Exatamente isso, assim, porque para mim, a partir do momento que a gente decide retomar, a retomada em si, ela não é uma oferta pro cliente, ela é algo que a gente decide fazer. E aí o que eu preciso eh ter de inteligência é como eu faço isso de forma mais eficiente com os clientes certos, eh de uma perspectiva mais de execução. Eh, a partir do momento que eu decidi que esse é o caminho, né? O ajuizamento é o caminho. Eh, então, eh, essa aqui é a minha dúvida também, porque para mim não é uma oferta. M.

**Ana Lucia:** É, não tem, não tô nem falando de oferta, tá? Ainda não, não, ainda vou chegar na camada ali da decisão hub etc.

  
  

### **00:08:06**

  

**Ana Lucia:** Meu ponto é a retomada, ela ela faz parte de uma negociação. Eu posso interromper essa retomada no meio, ela pode ser uma estratégia de tentar negociar com esse cliente, etc. ou a partir do momento que eu tomo a decisão de retomar, decisão tá tomada e eu vou até o final.

**Camila Vilela:** Vou falar como é hoje, tá? Hoje, eh, o cliente a qualquer momento do ajuizamento e da retomada, ele pode negociar e ele faz isso. Inclusive, a gente tem uma parcela de carros que a gente retoma, que o cliente tem uma promessa de pagamento, a gente come bola e a gente precisa devolver o carro. Então, eh, a negociação ela não para no momento da retomada. Oje.

**Gabriela Marques:** Eu vou deixar as outras pessoas falarem primeiro.

**Andre Zandona:** Boa. É, o, eu tinha entendido aqui, primeiramente, que seria mais com relação à oferta, né? Então, vamos dizer assim, o cálculo das opções que eu tenho para sobre o que fazer com o cliente, ele tem que considerar retomada como uma opção, né? Eh, no fim do dia, eh, é o que traz lá o maior NPV, o RO positivo, enfim.

  
  

### **00:09:19**

  

**Andre Zandona:** Então, se a gente não tá falando aqui disso, aí entramos em outro ponto. Eh, o processo de retomada tem esse ponto que a Camila falou, que a partir de um determinado momento a gente toma a decisão, na verdade já decisão já tá tomada e não tem mais como voltar atrás, mas hoje eh entre o processo de pré-ajuizamento, daí tem o Púrga de Mora e etc, nesse meio do caminho, o cliente ele pode falar: "Não, beleza, vou pagar tudo". e interrompe o processo de retomada em si. Então, existe essa negociação ainda no meio do caminho. Eh, no meio do caminho vai nos primeiros 40% do caminho, né? não é bem meio, mas eh existe ainda. Então, enfim, respondendo tua dúvida diretamente, dentro desse processo mais macro, existe negociação. A partir de um determinado momento não existe mais. Foi o que a Camila trouxe. Eh, mas o que eu queria entender um pouco mais é o que que isso muda, estar aqui dentro ou não estar aqui dentro. Eh, porque eu vejo vantagem de estar tudo junto, mas eu queria entender desvantagem.

  
  

### **00:10:42**

  

**Andre Zandona:** Talvez seja isso.

**Ana Lucia:** É, eu acho que aqui nesse momento é mais uma questão semântica mesmo, tá Zandoná? de de e até se o o fluxo ele ele é um pouco diferente, né, de retomada e negociação aqui. Então, se a gente considera retomada uma etapa de negociação e tudo, acho que é mais depois um to aqui com o Edu e o time que a gente vai ter que pensar se faz sentido a retomada passar aqui por dentro ou se por ela ser muito diferente a gente deveria criar uma coisa apartada aqui. Isso aqui já é camada execução, tá? já decidimos que que vai ser retomado,

**Andre Zandona:** Ah, é,

**Ana Lucia:** por exemplo, S.

**Andre Zandona:** é que assim, durante esse processo de retomada, e a gente até comentou isso com o Sérgio, acho que vocês estavam juntos, eh, hoje o processo ele pode ter erros Porque são é um humano dentro de cobrança e é um humano dentro de retomada. eh cobrando e fazendo o processo de retomada e alimentando, recupera no meio disso tudo. Mas as coisas não são em tempo real e aí pode acontecer uma coisa de um lado ou de outro que não deveria acontecer.

  
  

### **00:12:05**

  

**Andre Zandona:** Quando eu coloco tudo isso daqui dentro da mesma caixa, pensando até no mundo agêntico, me parece que faz sentido, porque eu vou ter todas as atualizações num lugar só, independente do que tá acontecendo. Não vou precisar consultar um outro lugar. Eh, como a Camila falou, tem tem um determinado momento que a gente não pode mais voltar atrás, mas estar no mesmo lugar parece fazer bastante sentido em termos de eh daquilo que a gente falou lá sobre uma uma onde a comunicação é unificada. Eu tenho um um uma centralização de comunicação com o cliente. É só isso que enfim, fico na dúvida. Eu eu eu tô mais tentando entender assim se qual que é, eu sei que é semântico, mas que que vem depois disso, dessa decisão? Eh, pode influenciar aqui ou não, né? estar aqui dentro ou não.

**Ana Lucia:** É, mas a gente entender depois, lembra que a gente falou de criar aquele domínio de negociações? Aqui a gente tinha falado de alguns domínios, certo? que a gente já tem hoje, persons, a gente tem assets, a gente tem lowan, que aqui é a representação de dados da pessoa, dados da garantia, dados do empréstimo.

  
  

### **00:13:27**

  

**Ana Lucia:** Eh, é mais para depois a gente entender. Quando a gente quiser buscar negociações em aberto com o cliente, por exemplo, ou negociações que foram realizadas e afins, eh, o que deveria vir desse domínio de negociação? Eh, é essa são essas caixas de negociação para de impendência e cobrança. Ou quando eu for buscar uma negociação, eu também deveria puxar aqui o que tá vindo de retomada, entendeu?

**Andre Zandona:** Camila e Lucas, me complementei, mas eu acho que deveria buscar também o que vem de retomada, que é uma informação importante do cliente, enfim, e que eu posso ou não usar depois, né?

**Luccas Speranzini:** É, bom dia. Acho que sim, tá? Eh, deixa eu tentar dar um pouco de contexto aqui de como eu olho para esse negócio. A gente remete sempre retomada a um processo judicial, né? Lembrando que ele não necessariamente tem que ser judicial, né? Então, qualquer processo que tá cliente aqui no nosso no nosso portfólio, ele pode ser considerado um cliente passível de ser retomado, né? ou que a gente pode pegar aquele aquele aquela garantia, retomar aquela garantia, seja via judicial, seja via extrajudicial, seja via uma entrega amigável.

  
  

### **00:14:52**

  

**Luccas Speranzini:** Então todos esses processos eles estão passíveis de eh serem retomados.

**Aurelio Saraiva:** M.

**Luccas Speranzini:** né, adent qualquer qualquer posição ali que ele tá no nosso portfólio. Então acho que tô tentando dar esse contexto para dizer que eh não necessariamente essa é uma decisão que concorre contra outras eh decisões de renegociação, mas ela necessariamente tem que ser considerada nas minhas decisões sobre o que fazer com aquela naquela negociação, né? Então, eventualmente, se ele já tá num processo judicial avançado, tal, tal, eu vou tomar uma decisão diferente de como eu vou renegociar, como eu vou cobrar, como eu vou tratar aquele cliente. Então, sim, essa informação ela tem que ser tá presente nessa decisão de negociação. Acho que aqui seria bem pragmático assim, né? Se isso tá dentro do domínio de negociação ali que você tá mostrando ou dentro de outro domínio, não sei, na Lu, não sei exatamente aonde que ele tem que tá. E qual que é o dado que você tá esperando que venha desse dessa caixinha retomada? Se é simplesmente dados do processo judicial, por exemplo, ou dados do eh processo extrajudicial, pode ser que ele esteja aí, mas ele tem que tá.

  
  

### **00:16:08**

  

**Luccas Speranzini:** Eu não sei da onde ele tem, qual é o domínio, mas ele tem que tá, porque tem vários dados que na verdade passam pelo processo de decisão de retomada que estão em assets, provavelmente que vão estar em assets, que vão estar em outros lugares. Então, não sei que tá no no componente negociação ou não, mas sem dúvida alguma ele tem que tá ele faz parte de uma decisão de negociação no processo. Acho que um outro contexto rápido, normalmente o que que essas assessorias fazem no mercado, né? A assessoria em grande parte do mercado aqui de de autoecity, ela toma conta das duas coisas, tá? Ela toma conta da cobrança e da e da parte desse processo de de retomada judicial. O grande negócio que eles tentam criar ali é essa inteligência de como uma coisa conversa com a outra, assim, né? Então, tipo, o que fazer? Como é que um não não concorre com o outro? Eh, como um influencia o outro. Então é bem é bem isso daqui mesmo assim, ele tem que fazer parte da decisão de negociação.

  
  

### **00:17:06**

  

**Gabriela Marques:** Ô Nalu, eu acho que assim aí aí acho que concordando aqui com todos, né, e dando um pouco da minha visão, assim, uma retomada não é uma reestruturação, são coisas diferentes, mas tudo que acontece no contrato do cliente, na minha opinião, eu acho que vai servir como como não é contexto, mas vem como dado para a decisão. de retomada. Então, a gente precisa entender o que aconteceu no contrato dele, quantos dias de atraso, quantas vezes eu renegociei aquele contrato, se ele tá pagando, se ele não tá. Eu acho que tudo isso é dado pra gente tomar uma decisão de retomar ou não o contrato daquele cliente. Então assim, a retomada, apesar dela não ser uma reestrut estruturação, ela faz parte de todo o processo de negociação com o cliente. Ela é uma etapa mais avançada, né, para aqueles clientes que eles estão em situações mais complicadas, mas ela compõe todo o processo de negociação. Então, assim, essas duas informações, eu eu também não sei onde elas vão estar. Aí depois eu acho que a gente aqui, né, produto, tec, a gente pode conversar um pouquinho mais sobre isso, mas elas precisam conversar.

  
  

### **00:18:27**

  

**Gabriela Marques:** Eu preciso saber o que aconteceu no contrato do cliente, o que eu vou oferecer para aquele cliente em termos de de reestruturação para ele voltar a ficar adimplente. E isso vai servir também como base para essa decisão se eu vou retomar, se eu vou ir para uma entrega amigável. Então, essas coisas elas precisam elas precisam conversar. Então, na minha opinião, sim, faz parte do contexto de negociação do cliente. Então, tem que a gente precisa lidar também com toda essa parte de de retomada.

**Ana Lucia:** ouvindo vocês, eu tendo a discordar, desculpa. Eh, eu acho que tem uma dependência forte, mas acho que são coisas separadas, me parece. Eh, me parece que tem uma dependência forte de eu entender as negociações e os status e etc, para ter o fluxo de retomada. E também eu tenho que entender se tem uma retomada em andamentos no momento que eu vou fazer ali uma questão de uma negociação, mas por característica de o que cada coisa faz, o o que que é o fluxo, me parece que é isso. tem uma forte dependência, mas me parece que, por exemplo, em termos de execução de plataforma, eh, me parecem que seriam coisas diferentes, com uma forte dependência entre um e outro, assim como acho que foi o Lucas falou, cara, em todos os fluxos a gente tem que leres, por exemplo, nem por isso tá ali dentro.

  
  

### **00:20:08**

  

**Ana Lucia:** E é uma dependência, né? Então aqui e nesse fluxo aqui de negociação, eu tenho que consumir tudo isso aqui, né? Ass application, etc. Então no fluxo de retomada eu tenho que ler isso tudo, eu tenho que ler negociations, né? Me me parece que Mas eu acho que a gente pensa depois aqui também faz umas propostas e compartilha com vocês, tá? M.

**Thiago Goncalves:** É o que eu ia só trazer para complementar, todo esse fluxo de retomada, ele é externo, né, que depende de vários escritórios e afins, né? Né? Eu lembro que a gente até alguns meses atrás a gente criou um produto lá de dados para centralizar todo esse tipo de informação, né? Eh, então a gente pelo menos assim, temos uma base aqui interna hoje que tem todas as informações relacionadas a à retomada, ajuizamento e enfim, mas isso no universo analítico, eu não sei se tem aqui ações transacionais que a gente precisaria, que isso deveria ser internalizado via sistema depois, né? M.

**Ana Lucia:** tem é que na verdade vai acontecendo lá e vai atualizando sistemicamente aqui.

  
  

### **00:21:31**

  

**Ana Lucia:** É que hoje o que tem e a Camila, acho que podem falar melhor, atende mais ou menos, né? É aquele, é um fluxo no pipei que a galera vai arrastando os cards e a gente vai atualizando aqui. Acho que longe de ser um fluxo teal. Por mais que aconteça com as assessorias, a gente deveria ter uma linha do tempo do que tá acontecendo nessa retomada. E conforme o processo vai andando, a gente vai traqueando bem detalhadamente isso aí. E também tem o fluxo de retomada amigável, que hoje a bem da verdade eh é basicamente aquele banner lá no app, etc. a pessoa dá um start, mas a gente não tem um fluxo completo ali de retomada amigável. Eh, isso poderia evoluir no futuro, obviamente, na minha meu ponto de vista, né, para ser um fluxo mais serv que é hoje. retomada. Me dá

**Camila Vilela:** E isso inclusive é um grande ponto de dor hoje, né? Porque essa comunicação entre retomada e negociação, ela tem que tá clara para retomada, tem que tá clara pro meu time, tem que ser clara para assessoria.

  
  

### **00:22:36**

  

**Camila Vilela:** E hoje eu tenho duas pessoas eh que simplesmente estão focadas em passar recado de uma área para outra. Então o cara lá do Zandoná pergunta pro meu time e aí assessoria vai fazer o quê? Ele pergunta pra assessoria e assessoria vai fazer o quê? Aí ele fica fazendo isso. Então, eh, de fato existe muita dependência, mas eu concordo que para mim é isso. Acho que a palavra Dana Lua é perfeita, é dependência. Então, todo mundo tem que ter visibilidade no mesmo lugar para eu não precisar ficar passando o recado.

**Gabriela Marques:** Ô, Nalu, eu concordo com você. Não necessariamente isso precisa est junto, tá? tipo assim, no mesmo lugar, porque são são processos diferentes e são e são momentos diferentes na negociação do cliente. Eu acho que o que a gente tá tentando dizer aqui é que a retomada ela faz parte da negociação. Então não tem como a gente deixar a retomada do cliente, tipo assim eh eh apartado, mas não no sentido sistêmico. Acho que no sistêmico tudo bem, que é um pouco do que acontece hoje, né?

  
  

### **00:23:44**

  

**Gabriela Marques:** acha que não tem problema. É mais que a gente precisa ter uma visão consolidada de tudo que acontece com esse cliente no que diz respeito a ele no pósoriginação, tudo que a gente fez com contrato dele, Yeah. como que ele tá, se vai para uma retomada, se vai para uma entrega amigável. Acho tudo isso é uma visão centralizada do cliente, mas por trás aí eu acho que a gente tem liberdade para fazer o que a gente achar melhor aqui em termos de de sistemas e de arquitetura. Tipo, eu concordo com você.

**Ana Lucia:** Tá bom.

**Luccas Speranzini:** Mas eu desculpa, Ana Lu, eu ainda tô na que que é o conceito desse sobe um pouquinho, por favor, que acho que a pergunta inicial do dos Andoná assim, dos tradeoffs, né? O que que é o que é o conceito da plataforma de negociação?

**Ana Lucia:** é o lugar onde a gente vai começar agora já pra primeira entrega de modernização de negociação que a gente tá fazendo. A gente vai concentrar de onde parte todas as negociações. Sabe o que a gente tá chamando do lado central de negociação?

  
  

### **00:24:54**

  

**Luccas Speranzini:** M.

**Ana Lucia:** Que vai aparecer no app pro cliente e que tudo isso tem que aparecer também pro cliente no WhatsApp via ag gente de e etc, vai ser concentrado nessa plataforma. Então, tudo que o cliente vai ver de opção de negociação e o processo da negociação, eles partem dessa mesma plataforma, independente do produto, se é alto, se é home, se é consignado. Obviamente o que o cliente vai ver aí tem essa camada de decisão. Eu trouxe aqui a Decision Hub. Ele colocou um monte de coisa aqui nessa camada que não necessariamente é,

**Luccas Speranzini:** Sì.

**Ana Lucia:** ignorem, tá? Eu vou focar aqui na discussão mais na parte da Decision Hub. Eh, mas obviamente com base no que a Desigion Hub retornou, que para aquele perfil ali de cliente a gente vai ofertar, a gente oferta a partir da da plataforma de negociação em diferentes canais, né?

**Luccas Speranzini:** Tá.

**Ana Lucia:** E aí depois eu tenho o tracking de todas as negociações que foram abertas, que o cliente desistiu da negociação,

**Luccas Speranzini:** Uhum.

**Ana Lucia:** que o cliente quebrou a promessa,

  
  

### **00:25:51**

  

**Luccas Speranzini:** Então,

**Ana Lucia:** que foi pra frente, que não foi, entendeu? M.

**Luccas Speranzini:** e então aí vem um pouco da do conceito de oferta aí também na minha cabeça quando você fala isso. E aí quando você fala de conceito de oferta, pensando aqui agora, eu acho que vale separar o que que é entrega amigável do que que é uma retomada. A entrega amigável é uma dação em pagamento. Eu tô dando uma oferta ao cliente dele quitar aquele contrato normalmente que tá ativo, entregando o carro de forma amigavelmente. Tô dando uma oferta para ele. Me me corrijam aí, caiandonar. Mas no final do dia eu tô dando uma oportunidade de uma alternativa dele resolver aquela aquele contrato que ele tem que atraso ou não tem atraso de uma forma. Se e isso para mim é o conceito de uma oferta, né? tudo tudo numa oferta para ele. Essa oferta ela tá no mesmo hall oferecer uma um desconto que tá ativo. tá no mesmo rol de oferecer uma um uma postergação, uma extensão de prazo.

  
  

### **00:26:59**

  

**Luccas Speranzini:** Então, pensando em entrega amigável, acho que sim, ele entra exatamente no mesmo conceito de catálogo de opções que eu posso oferecer pro cliente, ofertas. Pensando na retomada aí, acho que se concordo é um pouco diferente. Eu não quero dar uma ofertar uma uma retomar o seu carro judicialmente, né? Eu vou fazer isso com os meus objetivos, seja para coersão, seja para de fato consolidar e retomar o carro. E aí isso passa a não ser mais uma oferta, isso passa a ser um instrumento. E esse instrumento, provavelmente não tem que tá nesse rall aqui de negociação, mas ele ele gera influência nas ofertas, né? se eu quero de fato reestruturar um contrato, se eu quero de fato quitar aquele contrato, se ele já, se eu quero dar o desconto. Isso influencia nas políticas, talvez, dos produtos de oferta que eu tenho para ele. Talvez essa separação seja boa. Fala aí, Zandra.

**Andre Zandona:** É essa confusão que tá na minha cabeça também não é uma oferta, eu concordo, mas pode ser uma melhor opção pra gente.

  
  

### **00:28:05**

  

**Andre Zandona:** Eh, isso que é meio complexo assim. Eh, pode ser que, vamos dizer no conceito antigo ali de Sion Hub, né? a vai lá e tal e calcula e entende quais são as melhores opções. Pode ser que a primeira opção seja, sei lá, entrega amigável, a segunda eh um desconto, mas se ele não aceitou nenhuma dessas, a terceira pode ser retomada. Eh, eh, porque é o melhor roy aqui, porque o carro tá num lugar que eu consigo recuperar, tá com uma flip boa, não tá batido, sei lá, alguma coisa nesse sentido. E ela fica ali em terceiro lugar nas minhas opções. Então, eu tento a primeira, eu tento a segunda e a terceira seria essa. Então, ele não é uma oferta, mas eh quando eu quando a gente pensa oferta me vem assim, o que que é o melhor para o cliente? Eh, e aí que eu tô sendo um pouco frio e calculista, mas a gente tem que pensar também o que que é o melhor para acreditas, né? Eh, e aí talvez a retomada seja um dessas opções, entende?

  
  

### **00:29:15**

  

**Andre Zandona:** Então não sei se oferta é a melhor palavra opções, talvez

**Camila Vilela:** Assim, olhando os números que eu tenho olhado aqui de retomada, eu acho que a retomada ela nunca é o melhor, nem pro cliente, nem para acreditas, não é pro cliente, porque eh a gente tá fazendo algo a revelia dele, né? Porque a gente já ofertou a entrega amiga, a gente já ofertou outras opções e aí a gente vai lá sem ele saber e toma o carro dele. Então pro cliente não é a melhor opção. E pra gente não é a melhor opção porque a gente perde esse cliente. Eu não consigo imaginar um cenário onde a gente faz uma retomada de um carro e o cliente volta a ser nosso cliente, né? que é diferente da entrega amigável, que de repente no momento de vida, o cara pode voltar e tal. Acho que o Sérgio falou isso, uma das reuniões que a gente participou, que eh a gente não quer perder o cliente, mas chegou no momento que a gente, porque para mim é isso, a retomada é a decisão de, cara, perdi esse cliente, então eu preciso ter de volta a garantia.

  
  

### **00:30:15**

  

**Camila Vilela:** Por isso que eu acho que são coisas diferentes assim, até porque mesmo que eu tenha uma passagem na car big data, que eu saiba onde tá o carro, mesmo que eu tenha o processo, eu ainda posso perder esse processo se ele entrar com uma abusividade contratual. o cliente ele pode ocultar o veículo dele. Então assim, ainda assim, mesmo que eu tenha um grau de certeza grande, muitas coisas podem acontecer que façam eu não conseguir retomar esse veículo. Então, para mim é o último recurso tênise.

**Andre Zandona:** Sim, eu concordo, como eu falei, né, neste exemplo que eu dei um trade, mas enfim, podia ser, mas o ponto que você falou, a partir do momento que eu decido retomar, ou seja, é uma decisão. E aqui a gente tá falando de inteligência, de decisão. Então eu eu não trato, e por isso que eu tá me confundindo, não é uma oferta, eu concordo com isso, mas é uma decisão. E aí ele precisa tá dentro dessas opções aqui, enfim, não vou chamar de oferta que a gente tem para fazer com aquele cliente, né?

  
  

### **00:31:15**

  

**Andre Zandona:** Se eu já fiz tudo e decidi, retomar porque eu decidi perder ele, ele tem que tá aqui, né?

**Ana Lucia:** É, então aí eu acho que eu posso ter gerado a confusão e peço desculpa, porque eu comecei pela ordem inversa, pela execução e etc. E aí acho que a discussão tá sendo mais sobre se a camada de decisão tem que decidir sobre a retomada, assim como ela decide uma oferta de negociação ou não, né? Então, eh,

**Felipe Dias:** M.

**Ana Lucia:** se vocês me permitirem, eu vou passar para essa camada de baixo e aí a gente estressa mais essa questão da da camada de decisão. E aí eu, para mim fica bem claro esse exemplo da entrega amigável como uma frente de negociação, particularmente pelo exemplo que o Lucas deu, assim, me parece que encaixa bem, me parece que faria sentido para um cliente que já tá numa faixa super avançada, etc., Por exemplo, ele abre o app e ele vê na central de negociação a opção de faça uma retomada amigável e ele tem uma experiência ali ou pelo WhatsApp a gente busca esse cliente e a IAtenta fazer essa negociação e tem um um fluxo de negociação ali, etc.

  
  

### **00:32:29**

  

**Ana Lucia:** Mas passando paraa camada de inteligência, só para trazer um pouco para vocês também o que que a gente tá fazendo. Eh, a ideia não é a gente com começar uma camada de decisão do zero, que eu quero dizer assim, de arquitetura, de infraestrutura e ao mesmo tempo a gente não vai para aquele desenho com vários modelos e afins. nesse momento para modernizar. ação de negociação que a gente tá discutindo e que a gente já desenhou e etc. A gente tem uma camada que hoje já é usada na originação, que é a Decisão Endine, é uma camada de plataforma Creditas, que hoje por baixo ali na originação a gente tem o cri motor, né? Eh, como aqui a gente entende que a gente ainda quer começar simples, a gente ainda vai entender quais são essas regras, a gente vai começar com algumas regras um pouco mais hardcoded, talvez por alguns perfis de cliente, etc. O Eduardo Costa,ele começou uma poque de um motor interno, tá? Usando IAe etc. E aí a nossa intenção é colocar no que a gente tá vendo aqui como decision hub, eh, essa camada que o Eduardo Costatá construindo aqui junto com o time de motores e afins.

  
  

### **00:33:55**

  

**Ana Lucia:** Eh, e de uma forma que a gente tenha flexibilidade para ir testando o que que a gente vai querer colocar aqui dentro, tá? Eh, então, por exemplo, ah, hoje a gente tem, não sei, quatro, cinco opções pro cliente negociar, mas a gente vai definir que pro cliente que tá atrasado de X a X e critérios façam sentido para pra gente aqui, a gente pode criar dentro dessa dessa desse motor uma lista pra gente levar pro cliente. e com uma ordem de prioridade também. Ah, a gente quer incentivar mais o cliente a fazer primeiro essa, depois essa, depois aquela. Se nessa camada a gente já coloca a questão da retomada, que eu acho que é a discussão aqui, né? a gente coloca uma lista com todas as opções, sendo no final, eh, se o cliente tá numa faixa X de atraso, que a gente já tentou negociar por Xes e etc, que a melhor opção para esse cliente é acionar um fluxo de retomada para esse cliente. Eu, particularmente não vejo como errado sair da decision uma decisão de vamos iniciar um fluxo de retomada para esse cliente.

  
  

### **00:35:15**

  

**Ana Lucia:** Poderia da decision hub sair, isso não tem problema.

**Luccas Speranzini:** Tá aí.

**Ana Lucia:** Mas de repente lá na execução eu quebro porque eu já não tô mais negociando. Eu tomei uma decisão de que eu vou começar um fluxo de retomada,

**Luccas Speranzini:** Isso.

**Ana Lucia:** entendeu?

**Luccas Speranzini:** É, eu acho que é bem isso aí. Eu tava tentando desenhar aqui na minha na minha cabeça, tentando fazer um um caso de uso aqui. Vamos tentar exercitar aqui juntos um caso de uso. Tem o seu Zé, ele tá lá. no portfólio, ele tá com x dias em atraso. Bom, vamos lá. Ele tá com 45 dias em atraso. o decision hub que ele precisa dizer. Ele vai falar pra gente o que que pode ser feito e ele vai falar como e quando como e quando eu tenho que fazer, né? Porque ele também tem aquela lógica do control desk lá, né? Mas ele ele em tese, ele vai ele vai me falar o que pode ser feito, esse envelope de de catálogo e envelope de condições.

  
  

### **00:36:17**

  

**Luccas Speranzini:** Então, pro seu Zé, o decision Hub vai entregar uma informação que é eu posso dar um desconto para aquele contrato que tá ativo de até 10%. Eu posso fazer uma extensão de prazo de até 10 meses adicionais e eu posso e eu deveria eu deveria ajuizar. Então mudou um pouco o verbo aqui, né? Não é se eu posso ou não, é se eu deveria ou ou não deveria ajuizar aquele processo. Então aqui já tem um ponto aqui de discussão, né? eh se eles estão na mesma camada ou se são camadas diferentes, né? Porque o catálogo ele ele fala o que pode ser considerado eh oferecido. O o ajuizamento ou não é uma decisão, né? Já é uma decisão. Eu tenho que fazer isso ou não tenho que fazer isso. Talvez tenha uma quebra aqui entre conceitos. Aí depois na camada de execução de de execução de negociação, eu vou olhar para aquele catálogo lá de de opções, nesse caso, desconto, extensão de prazo, eh desconto e e e extensão de prazo e ajuizamento nesse caso, né, que é o que eu devo fazer.

  
  

### **00:37:32**

  

**Luccas Speranzini:** Aí aqui tem essa bifurcação que você falou, né? Eh, os dois primeiros são ofertas. É isso que eu vou disponibilizar pro canal. É isso que eu vou falar assim. appareça essas duas ofertas aqui para esse para esse cliente. O ajuizamento ele tem um caminho diferente, né? O ajuizamento é é sistema de de retomada, gatilho para a juizar, né? Ele não tá falando com o cliente aqui, ele tá falando com o sistema de retomada que tem a sua sua forma diferente aqui de de atuar. Então eu não sei se isso bifurca lá no começo, no decision hub, ele bifurca, ó, o que que são as coisas que eu posso fazer e que que são as coisas que eu devo fazer ou se ele bifurca depois, né? Bifurca só lá no canal. O que que eu que eu traduzo isso pro cliente versus o que que eu não traduzo pro cliente? M.

**Andre Zandona:** É, e não achando solução, mas trazendo um pouco mais de complexidade, mas eh é o que é o processo de começar a retomada, né, o pré-ajuizamento, o ajuizamento e etc, com certeza vai impactando na vontade do cliente de pagar ou não, de negociar ou não, né?

  
  

### **00:38:48**

  

**Andre Zandona:** Então, decidir retomar é o que um pouco do que o Lucas trouxe, não é? mesma coisa de decidir começar o processo. de retomar e começar o processo de retomar, eu tenho todo um des operante ali de documentação, inclusive que eu preciso ter para abrir o processo de retomada com o juiz depois. E durante esse processo de documentação, às vezes o cliente se sente e ele paga. Então, eh, só para trazer que não é um processo como um todo, mas ele quebra, né? um pouco do que eu falei antes, ele existem partes aqui e de alguma forma esse motor, enfim, esse rub, enfim, precisa entender isso, né, que eh essa opção não é já retomar, mas sim começar um processo e no meio dele ele pode pagar. Então tem que quebrar, né, esse processo e ele não pode ser uma decisão única na minha cabeça.

**Camila Vilela:** Acho que é exatamente esse ponto do Andre Zandona,só colocando nas palavras que o Luccas Speranzinifalou, o gatilho para a juizar é diferente da decisão de que eu vou ajuizar. o gatilho e a negociação me falando: "Olha, já tentei de tudo, vai ter que ajuizar esse caso, porque eu já tentei de tudo." E aí,

  
  

### **00:40:06**

  

**Camila Vilela:** e aí é isso que eu acho que tem que tá eh no decision hub. Eh, e o que eu acho que tá na execução é esse caso realmente vai dar mesmo para a juizar, porque aí eu vou ver se ele é viável ou não, se eu consigo constituir mora ou não, eh, qual é o melhor caminho, se é o judicial mesmo, se é o extrajudicial, se é o protesto e aí que entra a inteligência de execução. Então eu acho que exatamente isso. O gatilho prejuizar vem da desse blocão, mas se realmente aquele caso é judicial ou extrajudicial, isso fica na execução, só que eu retroalimento. E aí eu falo: "Olha, negociação, esse caso não deu. Você falou que eu tinha que ajuizar, mas não deu, mas eu tô fazendo uma extrajudicial ou então eu fiz um protesto". Então eu acho que talvez a fronteira seja exatamente essa.

**Ana Lucia:** Edu tá quietinho, não participou da agenda que tava de férias, tá pescando. Edu, qual que é seu ponto de vista? Tem alguma consideração do que a gente tá discutindo ali para essa camada?

  
  

### **00:41:10**

  

**Ana Lucia:** Yeah.

**Eduardo Costa:** É, acho que a gente tem que aprofundar melhor esses casos, mas eu entendo que essa plataforma de decisão, ela vai ser bem flexível, tá? tanto sobre conseguir trabalhar com opções de motores diferentes, eh, quanto que pra gente ter integrações e tomada de decisão. Eh, mas eu acho que ela consegue eh atender esses outros cenários também que a gente tá dizendo até de eh algum processo de decisão de retomada e tudo mais. Eh, eu acho que é mais a gente colocar no papel mesmo os casos de uso, mas eu entendo que ela é bem flexível para conseguir atender isso. Co?

**Ana Lucia:** Sim, nem que sejam lá dentro políticas diferentes que no final, enfim, Okay.

**Eduardo Costa:** É porque assim,

**Ana Lucia:** Tem uma uma saída.

**Eduardo Costa:** a gente pode ter n políticas, uma política que chama outra, ter vários níveis de abstração, então é uma camada super flexível assim, então dá para dá para considerar vários cenários. E o importante é de tudo isso tá numa mesma plataforma, eh, ajuda bastante do ponto de vista analítico. Depois fica fácil de a gente ter acesso às decisões que foram tomadas, porque a gente vai consultar de um mesmo lugar.

  
  

### **00:42:22**

  

**Eduardo Costa:** Então tem tem esse benefício também.

**Ana Lucia:** Tá. O que a gente tá convergindo aqui, vejam se é isso mesmo aqui. Sim, da decisão hubir só ofertas. Acho que a decisão hub saem decisões sobre o portfólio, tanto daquilo que eu vou ofertar, quanto uma tomada de decisão, por exemplo, que é o momento de iniciar um fluxo de retomada, né? Alguma coisa nesse sentido, né? E aí a execução, talvez entrega amigável, faça sentido entrar numa camada ali de negociação de um público inadimplente, que num determinado momento aparece essa entrega amigável para esse cliente. Eu tento incentivar e tem um fluxo de retomada que ele é mais diferentão, né? ali não tem as mesmas características, talvez ali de uma negociação puramente, mas tem essa eh dependência super a implant também aparece. Não sabia, Zandona como é que é esse cenário? Só por curiosidade que eu não conheço.

**Andre Zandona:** Ah, o cara muito consciente da vida, que é raro,

**Ana Lucia:** Ele fala: "Eu não vou conseguir,

**Andre Zandona:** mas não vou conseguir me qual que é a

  
  

### **00:43:31**

  

**Ana Lucia:** eu tô adente, mas vai dar m\*\*\*\*". Não.

**Andre Zandona:** opção aí, o que que eu pego, o que que eu ganho, ele avalia, né? Ele ele traz o decision hub, né? Ele ele pensa nas ofertas que ele tem, vamos dizer assim. É, mas é é pouco, não é muito não. Posso levantar os números aqui, mas só para dizer que existe. Что?

**Eduardo Costa:** Ah, tem uma questão que eu lembrei também. Quando a gente fala de decisão, plataforma de decisão, uso do crio, a gente remete ao cenário atual, né, que é uma estrutura muito tradicional, que eu preciso mapear as regras e todas as condições, mas dentro de desse conjunto de dessa plataforma de decisão, a gente vai passar a a atender cenários com uso de agentes e modelos de a também. Inclusive o time de I Factory, ele desenvolveu alguns agentes de IArecentemente para processo de validação de de residência e renda. E a gente vai começar a colocar isso em outros produtos também para Autocit, além de autofim. E a ideia é que para acionar esse agente, a gente também passe por uma plataforma de decisão, porque imagine que eh a tomada de decisão se eu isento ou não, se eu valido ou não, se eu peço ou não documento também é uma decisão.

  
  

### **00:44:48**

  

**Eduardo Costa:** Então, uma vez que passa pela plataforma, a gente consegue deixar isso centralizado em relação ao acesso eh a à parte analítica e tudo mais. Então, E também eh, como a gente comentou, né, vai ser uma plataforma que além do crio, ela vai saber se integrar com motor interno e outros players de mercado. E o que a gente vem estudando tanto de motor interno quanto players de mercado, tem bastante uso de de a Então, só para trazer um pouco disso de que quando a gente traz a plataforma de decisão, não necessariamente é o modelo mais tradicional que a gente vem trabalhando até hoje. ele ele vai conseguir acompanhar essas ideias novas que a gente tá realizando, que vão ser mais flexíveis em relação ao processo de escolha ali de uma de um de um resultado. Ah.

**Ana Lucia:** Boa. Eh, gente, por hoje eu acho que era isso, porque eu tenho que agora passar um pouco do desenho todo limpo, que nem eu falei para vocês, a gente teve conversas aqui sobre a provocação referente a segment, daquela questão da linha do tempo e etc, que o Sérgio provocou bastante na agenda.

  
  

### **00:45:57**

  

**Ana Lucia:** A gente chegou num consenso, só para socializar com vocês, de que a segment não é o lugar onde a gente vai ter todo a linha do tempo do cliente. Ela é uma das fontes, principalmente das interações do cliente eh conosco na web, no aplicativo e afins. Mas a gente vai ter sim uma camada de de memória contextual pros agentes e eu acho que não só agentes, né, Ti? Eh, eu acho que a gente tem que pensar em como distribuir isso nos canais, eh, pegarem o que a gente tá chamando de um snapshot de atualizações mais recentes e mais relevantes sobre aquele cliente, aquela operação que ele tenha conosco, alguma coisa assim, para ele conseguir de forma rápida se inteirar do que precisa. E a Decision Hub, obviamente, ela vai ter que tá bem conectada com isso aqui, porque parte do que vai ter que tá nesse snapshot é melhores decisões que a gente tem já elencadas para esse cliente se dentro daquela conversa a gente começar a ir para um caminho, por exemplo, de fazer uma negociação, né? Então, se dentro da conversa com o cliente a gente começar a entrar no mérito de negociação, essa memória tem que carregar o que a gente já tem previsto na Decision Hub.

  
  

### **00:47:19**

  

**Ana Lucia:** Mas o desenho tá horrível, tá gente? Não tive muito tempo de passar. Dúvidas?

**Andre Zandona:** Eh,

**Ana Lucia:** Tem mais algum ponto que vocês acham relevante a gente dar uma alinhada?

**Thiago Goncalves:** Yeah.

**Ana Lucia:** Yeah.

**Andre Zandona:** é, ô Ana Lucia,eu não sei se é aqui, mas talvez eu e a Camila Vilela,você e o Eduardo Costa,a gente possa ter uma trocar uma ideia só para passar passo a passo mesmo de como que é ali bem certinho todo o processo de negociação e retomada, o que que acontece primeiro hoje, que acontece depois hoje. Não que isso vá ser o futuro, mas só para vocês terem uma ideia de quais são os processos. O que que eu quero dizer com esse negócio de quando eu decido iniciar o processo de retomada, ele o cliente ainda pode voltar e pagar? Então, até que momento, né, ele pode voltar e pagar? Até que momento, a partir do momento eu eu não tenho mais volta. Então, acho que essas essas anuas do processo, enfim, essas aonde que que pode não pode, acho que vale eh ter bem desenhado aqui para para vocês na hora de montar o motor, né?

  
  

### **00:48:27**

  

**Andre Zandona:** eh ter isso também, tá?

**Ana Lucia:** Tá bom. A Gabi acompanha a gente também.

**Andre Zandona:** Se você achar que faz sentido e se tiver o contexto, beleza, mas só tô, enfim, trazendo um pouco do que se preocupou aqui para mim acho que Ч.

**Ana Lucia:** Acho que sim, pra gente exercitar o desenho, né? Tá. Então isso aqui em cima do desenho, como é que funciona e tudo mais? Eu acho que sim. E aí, só um ponto, quando a gente fala, amanhã a gente tem uma agenda chamada MVP Decision Hub, tá? Eh, eu queria até aproveitar só para discutir se a gente precisa dessa agenda, porque para mim o MVP da Decision Hub é a modernização de negociação, tá, com os fluxos que a gente começa a colocar ali. Então, uma MVP de 15 dias, como o Ricardo trouxe, mas é ali que a gente vai começar. A gente vai usar eh esse motor que o Eduardo Costatá desenvolvendo com o IA.A gente vai ali junto com vocês e o time de risco também.

  
  

### **00:49:28**

  

**Ana Lucia:** entender que regras a gente vai colocar para esse motor decidir o que vai aparecer pro cliente. Então, para mim, meio que o MVP é isso. Não sei se tem muito mais para para falar sobre esse MVP. M.

**Andre Zandona:** A minha intenção, Ana Luciaera eh não precisar ou não depender de todo esse desenvolvimento pra gente começar a aprender, sabe? eh que colocar o que a gente tem na mesa, as opções que a gente tem na mesa. E, por exemplo, a própria calculadora hoje ela ela é incompleta, né? Vamos dizer assim. Será que um caminho poderia ser completar um pouco mais dela? Mas eu eu concordo que ela concorre com essa esse outro caminho que você falou, tá? Mas eh minha intenção era só começar na prática alguma coisa e sair do papel,

**Ana Lucia:** Eh,

**Andre Zandona:** sabe? Eh, começar a aprender mesmo. Enfim, me preocupa aqui o a gente, a última conversa, por exemplo, sobre esse assunto foi lá no impresso. A gente já tá aqui há duas, três semanas, não começou nada.

  
  

### **00:50:37**

  

**Andre Zandona:** A gente tá falando que não vai ser tão rápido, então não vai ser 15 dias. A gente vai começar a ser MVP daqui um, dois meses, aí não vai mais ser MVP, né? Enfim.

**Ana Lucia:** É, é que assim, no MDP de fato é a base do que a gente começa a fazer. Eu eu acho que tem aquela conversa que a gente teve, em person, que é o se a gente tem como um objetivo testar algumas coisas de parametrização das negociações como elas são hoje, que nem a gente tá fazendo ali na extensão de prazo, né, para entender público e etc e tal, eu entendo a gente usar o que existe hoje ali, né, eh, pra gente testar se as nossas premissas sobre produto de negociação tão fazendo sentido. Tudo bem? Agora, por exemplo, eu criar alguma coisa que vai dar uma autonomia para alguém mexer nessas regras, para testar e etc. O tempo que eu vou parar o time, pessoas aqui para fazer isso, eu já estaria fazendo a a nova versão da Decision Hub e as coisas começam a ficar meio concorrentes, entendeu?

  
  

### **00:51:53**

  

**Ana Lucia:** E aí eu começo a atrasar entregas grandes,

**Andre Zandona:** Concordo qu

**Ana Lucia:** mas eu acho que as, mas eu acho que nada impede da gente seguir com aquela questão, por exemplo, da extensão de prazo e outras coisas no paralelo para testar variações.

**Andre Zandona:** isso eu já tô fazendo aqui,

**Ana Lucia:** Yes.

**Andre Zandona:** tá? parte de extensão de prazo, enfim, já tô falando com Felipe Diasinclusive para liberar o que a gente conseguiu ali com vocês, né, com que a ele já já respondeu. Eh, mas eu acho que o MVP do R, ele seria um pouco maior que isso mesmo. E eu tô pensando aqui se ele não concorreria. Eu vou montar uma uma proposta aqui e eu mando no Slack e a gente bate se faz sentido a gente falar ou não.

**Ana Lucia:** Tá bom. Aí a gente vai falando. Tem alguma coisa, gente, que vocês lembram da agenda que ficou e que vocês acham que de tudo que a gente falou aqui, não passamos por isso e seria importante pra gente discutir pensando numa próxima agenda com Sérgio, com Ricardo.

  
  

### **00:52:59**

  

**Luccas Speranzini:** Eh, eu não lembro o que eu tô mais aqui tentando quebrar a cabeça é nos conceitos de cada componente. ente ali do desenho, assim, para mim ainda tá bem confuso. É o que que é a responsabilidade do decision hub, qual que é a responsabilidade da inteligência da camada ali de negociação, né, de execução e o que que é a responsabilidade do canal de fato, né? Se você colocass em três camadas, eu tô eu tô com dificuldade ainda de entender o que que é a responsabilidade de cada um, sabe? Tipo, que que é o critério que faz? Isso aqui fica aqui, isso aqui fica ali. Eu acho. E aí tentando voltar lá no no negócio que a gente tinha falado lá atrás, eu acho que o exercício que vai fazer a gente tangibilizar mais isso é o o caso de uso, é pegar o caso de uso, rodar uma experiência, uma jornada completa de um caso de uso, de todas as coisas que acontecem em cada um desses pontos da jornada. E aí para cada uma dessas coisas, o que que fica no decision hub?

  
  

### **00:53:57**

  

**Luccas Speranzini:** O que que f? fica na camada de execução, o que que fica no canal. Eu acho que isso aqui vai ajudar, pelo menos para mim aqui, eh, não sei se vocês estão com a mesma dúvida, mas para entender como é que é o critério que faz isso aqui é a responsabilidade de cada um. Aí depois, a partir disso saiam os conceitos mais claros, né, do que que cada componente é responsável. Não sei se a palavra é componente, mas enfim, cada cada bloquinho

**Felipe Dias:** Sei, eu ia comentar na mesma direção do Lucas. Eh, eu acho que eu só tô sentindo falta, não sei se a gente já tem isso, tá? E eu não vi, mas dos requisitos do decision hubos de uso que a gente já mapeou aqui. Eh, e eu também fico ansioso aqui. O Thiagosabe disso, tipo, quando que a gente vai começar a colocar a mão na massa, fazer uma sei lá, curta para começar a tangibilizar alguma coisa que é mais perto do que o Lucas comentou ali, tá? M.

  
  

### **00:54:51**

  

**Ana Lucia:** Tá bom. É, eu acho, tá, gente, minha visão que nesse item aqui não tem muito tiro curtíssimo, porque de novo é o que eu falei, aí a gente para uma frente importante que já tem um caminho e vai começar a entregar e que já tem algumas coisas definidas e que vai passar por essas discussões. Tipo, por exemplo, a gente tá falando lá de extensão de prazo e tudo mais dentro dessa nova arquitetura e a gente vai ter que sentar para definir essas regras que vão pro decision hub. Então, o cliente, qual que é o cliente que vai ver extensão de prazo, ele vai ver isso? E mais o quê? Tudo isso a gente vai acabar englobando, na minha visão, dentro desse projeto de modernização das negociações. E a gente se preocupar agora em sair correndo para testar alguma coisa. A minha preocupação só é a gente desviar o capacity de uma demanda bastante estruturante, né?

**Thiago Goncalves:** É, eu acho que só falando aqui também de de po quando a gente começa a colocar a mão na massa, tem um lado ali que você até já fez a poque ontem e agora a gente tá discutindo como fazer uma poque com agentes reais, que é aquela parte lateral que a colocou ali com a gente core e afins.

  
  

### **00:56:06**

  

**Thiago Goncalves:** Então aquela aquela parte também é uma parte fundamental que dá pra gente em paralelo.

**Ana Lucia:** É, mas eu concordo com a visão de vocês que tá confuso. Foi o que eu falei, meu desenho não ficou bom. Eu tive que fazer isso aqui super correndo, comecei a juntar várias coisas e tudo mais, mas eu queria principalmente ter essa conversa de retomada, que acho que foi um ponto que a Camila colocou, já tem umas duas semanas na traduir e aí eu fico, o tema é complexo e aí o tema já é complexo e deixar isso num desenho que fique simples de pessoas técnicas e não técnicas lerem e a gente conseguir ver todo o fluxo. Não é fácil.

**Luccas Speranzini:** Não,

**Ana Lucia:** É.

**Luccas Speranzini:** e só de começar com o desenho na tela já é a discussão fica 10 vezes melhor. Então não tem erro.

**Ana Lucia:** É.

**Luccas Speranzini:** Manda pra gente depois,

**Ana Lucia:** Então,

**Luccas Speranzini:** Maluda, o o desenho que você mandou pra gente dar uma também.

**Ana Lucia:** É,

**Luccas Speranzini:** Eu vou quebrar a cabeça aqui com os meus clots.

  
  

### **00:56:59**

  

**Ana Lucia:** sim. E eu vou fazer isso, então. Eh, mais pro final da semana eu mando o material já um pouquinho mais refinado para vocês ali no nosso canal e a gente vai debatendo em cima. O que eu acho que também eu já deveria ter feito e não fiz é puxar a próxima agenda com o Sérgio, tá? No próximo inerson. Aí, Zandona, como você tá liderando as conversas e etc. Ali você viu alguma sobreposição com alguma coisa que você tá puxando ou eu posso puxar aqui essa conversa?

**Andre Zandona:** Não, Lauro, tá muito bem alinhado, né? Eh, a coisa conversa com a outra aqui,

**Ana Lucia:** Uhum. Oh.

**Andre Zandona:** mas eu, enfim, você tá nos papos ali também das semanais e tal, então a gente vai se alinhando lá, mas a tua parte é justamente essa esse o como, né? Eh, como que isso vai refletir aí na arquitetura, na inteligência, enfim, no sistema. Mas mas tá tá complementar, não tá não tá conflitando não.

**Ana Lucia:** Tá bom, beleza. Então, vou fazer isso, tá? até sexta-feira, final do dia, mando para vocês um material rascunho ainda com um pouco do que a gente falou, já evoluindo um pouco desse desenho. Eh, vou puxar a agenda com Sérgio, coloco as pessoas aqui que fazem sentido estar nela junto com comigo e a gente vai se falando no assim que qualquer coisa lá paraa semana que vem e tal, a gente marca mais uma sessão se precisar, tá bom? Obrigada, viu, gente, pelo tempo de vocês. Beijo.

**Felipe Dias:** Não tô te ouvindo.

**Thiago Goncalves:** Vamos, vamos para outra lá. Eu criei uma salinha lá,

**Felipe Dias:** Ah, tá. Você criou umas parada.

**Thiago Goncalves:** mandei para você, falou.

  
  

### **A transcrição foi encerrada após 00:58:53**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr