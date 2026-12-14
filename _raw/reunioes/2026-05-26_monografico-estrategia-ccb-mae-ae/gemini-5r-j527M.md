# ð Observações  

 mai. 26, 2026

## \[Monografico\] Estratégia CCB mãe AE

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Sergio Furio](mailto:sergio@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [\[Monografico\] Estratégia CCB mãe AE](https://calendar.google.com/calendar/event?eid=NjliaHVqbG9xZTYwMTY3YThmbGphMmc3MjYgZ2FicmllbGEubWFycXVlczFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?usp=drive_web&tab=t.fwncdl4yl8yd) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1lxVVfN-JHwl5YB8dVsce90lmZoqc9gocEmKR3dZRCPY/edit?usp=meet_tnfm_email) 

  
  

### Resumo

Definição estratégica do rollout da CCB Mãe com foco em Auto Equity e integração da arquitetura.  
  
**Escopo da CCB Mãe**  
Implementação da estrutura de CCB Mãe será expandida para incluir todos os clientes de Auto Equity, incluindo aqueles sem cartão de crédito. Decisão permite testar escalabilidade na esteira atual.  
  
**Arquitetura e Migração**  
Arquiteturas atual e nova coexistirão até o fim do ano. Migração de contratos legados ocorrerá exclusivamente através da solicitação de top-up na nova arquitetura.  
  
**Aceleração e Conversão**  
Estratégia foca em utilizar alterações de vencimento para migrar contratos legados. Adoção da experiência one click visa aumentar a taxa de conversão de top-ups.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[O time jurídico\] Definir tarifa: Analisar se a taxa de avaliação de garantia deve ser cobrada em percentual ou valor fixo.
  - \[O grupo\] Estabelecer valor: Determinar o montante da tarifa de avaliação de garantia a ser cobrada no topup.
  - \[O grupo\] Avaliar migração: Analisar o uso da alteração de data de vencimento como oportunidade para acelerar a migração do legado para a CCB Mãe.

  
  

### Detalhes

  - **Início da Reunião e Contexto**: Sergio Furio deu início à discussão explicando brevemente o atraso e estabelecendo o contexto da pauta sobre a estratégia de rollout da CCB Mãe, ressaltando que o objetivo principal é focar nos clientes de Auto Equity, independentemente da utilização de cartão de crédito ([00:00:00](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.k9xnhb4ev2ut)).
  - **Objetivo Estratégico da CCB Mãe**: Gabriela Marques definiu que a meta para a base de Auto Equity — abrangendo clientes "first loan", top-up e legado — é a implementação da estrutura de CCB Mãe para todos os clientes, visando padronização e eficiência na gestão do crédito ([00:15:24](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.r27y0sikmjwu)).
  - **Segmentação de Clientes e Rollout Inicial**: Gabriela Marques e Ana Lucia detalharam que o rollout priorizará inicialmente o perfil "ouro" com cartão de crédito, expandindo posteriormente para perfis "não ouro". Sergio Furio questionou a restrição inicial de excluir clientes sem cartão de crédito, o que levou à decisão de expandir o escopo para permitir a abertura do modelo também para esses clientes, visando testar a escalabilidade e o funcionamento da CCB Mãe na esteira atual ([00:16:54](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.tzveey56ycnx)) ([00:19:49](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.zg7b2cikzhzw)).
  - **Convivência entre Arquiteturas Atual e Nova**: Foi definido que a arquitetura atual e a nova coexistirão até o final do ano. Na esteira atual, novas originações ocorrerão com CCB Mãe para todos os perfis. Paralelamente, a nova arquitetura, que já atende ao perfil "ouro", receberá progressivamente outros perfis de risco à medida que o time de modernização concluir as entregas, drenando gradualmente o volume da esteira atual ([00:18:23](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.o2xevmoe6mif)) ([00:24:33](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.46l824e6bx18)).
  - **Migração de Contratos Legados via Top-up**: Ficou estabelecido que contratos legados que não possuem CCB Mãe serão migrados para essa estrutura exclusivamente quando o cliente solicitar um "top-up". Independentemente de o contrato original ter sido originado na esteira atual ou nova, o pedido de top-up será processado na nova arquitetura ([00:25:57](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.la37h9vj5v18)) ([00:32:11](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.pctfkpv2w0ck)).
  - **Processo de Top-up Quitatório**: Sergio Furio e Gabriela Marques discutiram o fluxo do top-up, que envolverá a quitação do contrato anterior e a emissão de uma nova CCB Mãe com saldo remanescente e valor adicional, garantindo que o cliente ingresse na estrutura da CCB Mãe de forma eficiente ([00:33:32](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.5hfyef99bdm3)) ([00:38:21](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.p04nptdmbb62)).
  - **Flexibilidade e Estrutura dos Aditivos**: Fabio Zveibil explicou que a estrutura da CCB Mãe permite tanto a quitação quanto a realização de aditivos para futuros top-ups, evitando a necessidade constante de novas emissões de contrato. A equipe está validando como calcular a oferta mais atrativa para o cliente, seja via aditivo ou nova estruturação, para reduzir fricções ([00:36:25](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.laytd17bed6c)).
  - **Desafios Operacionais e Tarifação**: Fabio Zveibil e Gabriela Marques destacaram a necessidade de definir a tarifa de reavaliação de garantia, que atualmente carece de um valor fixo definido. A equipe discutiu a importância de analisar a viabilidade de cobrar um valor fixo ou percentual e como justificar essa tarifa para o Banco Central, mantendo o foco em aprender com os primeiros casos práticos ([00:39:30](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.b40gbhd66lrq)).
  - **Estratégias de Aceleração da Migração**: Fabio Zveibil propôs utilizar a mudança de data de vencimento, que é uma demanda frequente de reestruturação, como uma oportunidade estratégica para migrar contratos do legado para a nova estrutura de CCB Mãe, acelerando a adoção do modelo ([00:40:34](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.shcfcnpu1ywl)).
  - **Expectativas de Conversão de Top-up**: Luccas Speranzini, Fabio Zveibil e Sergio Furio analisaram a conversão atual de top-up, que gira em torno de 30% após filtragem inicial. A equipe espera que a nova arquitetura, ao permitir uma experiência "one click" e reduzir o ticket mínimo para top-ups (possibilitando valores menores, como R$ 300), aumente a recorrência e a atratividade da oferta para os clientes ([00:41:40](https://docs.google.com/document/d/1A92kj4dFVxQErFHvcshMfDGFRxZ7QzwmXxQ5r-j527M/edit?ouid=108913238464406425154#heading=h.99ra6n8rowou)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2poHp3YIrm7QLnHVV0YDDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 26 de mai. de 2026

## \[Monografico\] Estratégia CCB mãe AE - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Ô S avisou que vai atrasar 15 minutos aí, tá? Não sei se todo mundo tinha visto mensagem dele.  
**Marcos Masuchi:** Quantos minutos, Aurélio?  
**Aurelio Saraiva:** 15. Ele mandou no e-mail ver se eu não invite,  
**Marcos Masuchi:** 15. Ah, beleza.  
**Aurelio Saraiva:** tá?  
**Marcos Masuchi:** Boa. Vou voltar daqui a pouco, então.  
**Fabio Zveibil:** Quem usa e-mail hoje em dia, né?  
**Aurelio Saraiva:** O teu é o chefe, né?  
**Fabio Zveibil:** É, então tem que chamar atenção aí esse  
**Aurelio Saraiva:** É, eu só tenho,  
**Fabio Zveibil:** cara.  
**Aurelio Saraiva:** só tenho dúvidas se é ele ou se é o  
**Fabio Zveibil:** Ah, não é não, né?  
**Aurelio Saraiva:** Cloud.  
**Fabio Zveibil:** fechar a câmera aí, trabalhar. Então é isso.  
**Aurelio Saraiva:** É isso aí. fechar a câmera e botar o os agentes para trabalhar.  
**Sergio Furio:** Oi, pessoal, mil desculpas um pessoal aqui de PP está falando aqui com o CEO, com com Investor relations e demais. Depois explico para vocês  
**Gabriela Marques:** Beleza, bora lá. Vou abrir aqui. Pera aí,  
**Sergio Furio:** context of the meeting  
   
 

### 00:15:24

   
**Gabriela Marques:** Sérgio.  
**Sergio Furio:** M.  
**Gabriela Marques:** É falar da estratégia de rollout da CCB mãe. E aí vamos deixar um pouquinho de cartão de crédito do lado. vai ser inevitável a gente eh a gente vai ter que falar de cartão, porque o cartão ele acaba acelerando um pedaço da estratégia de CCB mãe, mas acho que o objetivo aqui é muito mais focar nos outros eh nos clientes de Autoe no geral, independente se vai ter um cartão ou se não vai ter um cartão, pra gente colocar essa bola no chão aqui de tempos e e movimentos dessas coisas, tá? A gente trouxe,  
**Sergio Furio:** Entendo que vai ter, entendo que a implantação da CSBM vai ter dois user cases,  
**Gabriela Marques:** diga  
**Sergio Furio:** não? com que o novo crédito ele vai sair com o CCM e o segundo user case é o cliente que pede um top que a gente vai levar a top para  
**Gabriela Marques:** perfeito.  
**Sergio Furio:** ele já para o novo contrato de de CCM.  
**Gabriela Marques:** É isso aí. Exatamente. Aí a gente trouxe um material bem chuto. Aqui, tem dois tópicos. Um, a gente vai falar um pouquinho de do nosso objetivo e casos de uso e depois a gente entra em qual vai ser a nossa estratégia de implementação, que aí a gente vai falar mais do rollout. Eh, bom, primeiro objetivo, acho que todos os leads de autoecity, eles devem ter uma CCB mãe, independente se ela é first lowan, se ele é cliente de legado, se tem cartão, se não tem cartão, o nosso objetivo é que toda a a base de autoequity,  
   
 

### 00:16:54

   
**Gabriela Marques:** first llowan, topup, legado, ela venha já com uma estrutura de CCB mãe. E aqui quando a gente fala em caso de uso, basicamente a gente tem first lowen e legal. É exatamente first low anilegado. E dentro de first low anilegado a gente separou um pouquinho por perfis, perfil ouro e perfil não ouro. Aí aqui, Sérgio, muito pela aquela justificativa que a gente deu na reunião de cartão de crédito, aquelas questões sistêmicas de uso de componente e tudo mais. Então, basicamente a gente tem, ó, daqui para cá são os clientes novos leads, tá? Daqui para cá, a gente tá falando do legado que vai migrar. Quando a gente fala de novos leads, a gente tem um público que vai ser inevitavelmente acelerado, que é quem tem cartão de crédito, porque o cartão de crédito ele ele vem junto com a estrutura de CCB mãe. E a gente tem um outro público que é quem não tem cartão de crédito, que também vai estar dentro da estrutura de CCB mãe, mas talvez numa velocidade mais controlada. Depois a gente fala um pouquinho disso quando a gente entrar em rollout. E a gente tem também o legado, que são os clientes que ele devem eles devem migrar para CCB mãe. Aí dentro do legado a gente tem o público que vai pedir top.  
   
 

### 00:18:23

   
**Gabriela Marques:** Então eu vou aproveitar o pedido de top e a gente pode fazer campanha e um monte de coisa pra gente já trocar toda a documentação dele. e eu tenho um outro público que ele não vai ter top, ou ele não vai pedir, ou ele não tem limite disponível. E aí tem outras estratégias que aqui a gente precisa aprofundar um pouquinho mais, que a gente pode adotar uma reestruturação de contrato, por exemplo, a gente poderia aproveitar para migrar essa toda essa documentação. Aqui a gente precisa dar um um double clique maior, tá? E aí quando a gente entra um pouquinho mais nesses casos de uso, eu acho que o que tem que ficar claro para todo mundo é que a arquitetura atual e a nova elas vão conviver. Então, pelo menos até o final do ano, me corrijam aqui, time, se eu falar besteira, mas pelo menos até o final do ano a gente vai ter CCB mãe na estrutura na jornada atual, CCB mãe na jornada nova, tá? E como que vai funcionar? A gente tentou representar aqui as duas as duas esteiras. Na esteira atual a gente vai ter somente novas originações com CCB mãe saindo dela. Então, só lead novo que venha pela esteira atual, esse lead ele já vai sair com uma CCB mãe. E como é que vai funcionar essa essa essa divisão de público aqui?  
   
 

### 00:19:49

   
**Gabriela Marques:** A gente tem o perfil ouro na esteira atual, que ele já está pronto para receber estrutura do CCB mãe por conta do produto cartão de crédito. Aqui é uma questão da gente ampliar o rollout desse público, que é o que a gente quer fazer ainda essa semana. Então, todo perfil ouro com cartão de crédito na esteira atual, ele já está habilitado para sair com uma CCB mãe. Se vocês não entenderem, vocês me interrompam porque é confuso,  
**Sergio Furio:** Eu não, eu não entendi. Quer dizer,  
**Gabriela Marques:** tá?  
**Sergio Furio:** todo e todo autoe equity com cartão de crédito terá CCB. E se o cartão e se o auto equity não tem cartão de crédito não pode ter CCB mais?  
**Gabriela Marques:** Hoje não, mas ele vai poder na esteira atual. Na esteira  
**Sergio Furio:** Mas por que não? Mas por não pode? Não entendi.  
**Gabriela Marques:** atual.  
**Sergio Furio:** Porque não faz o cartão, mas não faz o cartão. Aí essa essa parte me predica.  
**Ana Lucia:** Acho que é mais uma estratégia de rollout. Acho que a gente ainda tem que ter alguns casos reais passando pra gente avaliar impacto. Depois que isso acontecer,  
**Gabriela Marques:** Угу.  
**Ana Lucia:** que a gente tá fazendo com perfil ouro, a gente vai expandindo para perfil não ouro.  
   
 

### 00:21:02

   
**Ana Lucia:** E aí também tem a questão das alterações de contracts que a gente tá fazendo para conseguir abraçar esses outros perfis lá dentro.  
**Sergio Furio:** Não, mas mas é que eu não entendi o seguinte, tá? Eu não entendi o perfil o ouro versus no perfil ouro. Eu entendi, tá? Porque tem a complexidade, a formalização que seja. que não entendi é se o cliente decide ter o cartão de crédito ou se o cliente decide não ter o cartão de crédito porque isso muda a CSB  
**Gabriela Marques:** Vai lá,  
**Tatiana Nogueira:** É possível sim, tá? na arquitetura nova, inclusive,  
**Gabriela Marques:** Do.  
**Tatiana Nogueira:** a gente já habilitou cartão de crédito para perfil ouro e independente dele contratar o cartão ou não, ele vai nascer com CCB mãe.  
**Ana Lucia:** Ele vai, é que num primeiro momento a gente vai colocar só os clientes que tão saindo com cartão.  
**Tatiana Nogueira:** Yeah.  
**Ana Lucia:** pra gente validar. Depois a gente pode tirar essa trava e todos os clientes saírem com a CCB  
**Sergio Furio:** Mas na que estou tentando entender o motivo e non não estou conseguindo entender.  
**Gabriela Marques:** S  
**Ana Lucia:** mãe.  
**Sergio Furio:** É como falar todos os clientes que começam pela letra A,  
**Gabriela Marques:** a  
**Sergio Furio:** eu vou fazer e os que começam pela letra B, não poderia ser outro critério. Tem algum motivo pelo qual estou fazendo isso com esse critério de ter ou não ter o cartão ou ter algum  
   
 

### 00:22:11

   
**Gabriela Marques:** Eu  
**Sergio Furio:** outro?  
**Ana Lucia:** Não é mais por simpl mais simplicidade do nosso lado de fazer o controle mesmo da  
**Gabriela Marques:** acho,  
**Ana Lucia:** escola.  
**Gabriela Marques:** acho que é risco, Sérgio.  
**Ana Lucia:** อ  
**Gabriela Marques:** Eu acho que é risco porque a partir do momento que a gente abre para todo mundo com ou sem cartão, você aumenta a quantidade de clientes que vão ter acesso à CCB mãe. Isso é um risco, porque hoje a gente só tem duas, dois leads que passaram pela esteira. Então acho que o intuito aqui, principalmente dessa semana, é testar mais o que foi feito. E o segundo ponto é tarifa. Hoje a gente vai cobrar a TC de todos os first low ons, mas a partir do momento que esse cliente solicitar um top, a gente ainda tá estruturando aquela tarifa de reavaliação de garantia. Então, quanto mais clientes a gente tiver dentro da estrutura do CCB mãe, se eles pedirem top, hoje, dia 26 de maio, a gente ainda não tem a solução de tarifa de reavaliação de garantia implementada. Ela está em estudo para acompanhar todo esse rollout  
**Sergio Furio:** E sigo sen entender,  
**Gabriela Marques:** aqui.  
**Sergio Furio:** gente, me desculpem. Eu entendo que queramos cair na metade e por exemplo, a metade, imagine, tá? Metade dos clientes não quer um cartão, metade do cliente quer, tá?  
   
 

### 00:23:27

   
**Sergio Furio:** Me parece muito mais eficiente fazer cliente que começa o CPF por 1 2 3 4 5 que começa por  
**Gabriela Marques:** Uhum.  
**Sergio Furio:** 6 7 8 9 porque estou querendo meio que testar também se um cliente não quer o cartão de crédito se a CSB também funciona então não estou cons se vocês querem restringir o tamanho seama fá 80  
**Gabriela Marques:** Entendi.  
**Sergio Furio:** 20 faço um algoritmo que seja 80% de uma coisa,  
**Gabriela Marques:** Sim.  
**Sergio Furio:** 20% da outra e mas não estou vendo o valor de fazer para um cliente que não eh tem perfil eh que não eh tem o cartão de crédito. Fábio, fala também por aí você e que estou meio que tentando entender a lógica das decisões, tá? Mais do que tem uma strong opinion sobre que tem que ser feitos e com o cara com cartão ou sem  
**Fabio Zveibil:** Hum. Não,  
**Sergio Furio:** cartão.  
**Fabio Zveibil:** eu não, eu eu não tava com isso na cabeça, tá? Porque os timings estão tão são tão curtos aqui de um pro outro que eu não tava muito preocupado com isso, honestamente. Tá? Eh, tava falando, é essa semana que vai fazer o rollout.  
**Sergio Furio:** Hum.  
**Fabio Zveibil:** Então, putz, eu não tô no preocupação.  
**Gabriela Marques:** Mas aí na Luja se eu me corrija se eu falar besteira, isso é um parâmetro, nada impede da gente mudar esse parâmetro, Sérgio.  
   
 

### 00:24:33

   
**Gabriela Marques:** E aí a gente abre com cartão e sem cartão.  
**Sergio Furio:** Beleza,  
**Gabriela Marques:** Isso é fácil,  
**Sergio Furio:** tranquilo.  
**Ana Lucia:** Sim.  
**Sergio Furio:** Vai para  
**Gabriela Marques:** tá?  
**Ana Lucia:** M.  
**Gabriela Marques:** Beleza?  
**Sergio Furio:** cima.  
**Gabriela Marques:** Eh, então tá. Então, na arquitetura atual, a gente só vai ter novas solicitações de empréstimo saindo com CCB mãe. E aí essas novas solicitações é perfil ouro, perfil não ouro com ou sem cartão, tá? Aí na nova arquitetura, o que que a gente vai fazer? A gente também vai ter novas solicitações de empréstimo, da mesma forma como na arquitetura atual, só que aqui vai ser numa velocidade um pouco menor do que na arquitetura atual. Por quê? Porque a nova arquitetura ela ainda está sendo construída. Então, a gente entregou perfil ouro, a gente vai pegar agora outros perfis de risco. Então, à medida que o time de modernização de arquitetura for terminando a arquitetura nova, novos perfis vão ser considerados e a gente vai parar de originar aqui e essa galera vai começar a vir para cá. Então, é como se a gente fosse aos pouquinhos desidratando essa esteira e colocando as novas originações aqui n arquitetura. Então vai chegar um momento que a gente não vai ter mais nada de li novo sendo originado pela arquitetura atual, tá?  
   
 

### 00:25:57

   
**Gabriela Marques:** E aí em paralelo a tudo isso, a gente tem o top para clientes que já foram originados na estrutura de CCB mãe. Não estou falando do legado, tô falando daquele cliente que já tem uma CCB mãe e ele quer pedir um top. Isso aqui vai estar disponível. para todos os perfis de risco, só na arquitetura nova. Então, independente se o cliente foi originado na esteira atual ou na esteira nova, ele sempre vai pedir um top pela nova arquitetura. Então, o que que vai acontecer? Eu, a gente vai ter todos os clientes novos empréstimos com CCB mãe e eles vão migrando da arquitetura atual paraa nova medida que a gente for evoluindo com a com a entrega da arquitetura nova e todo o top desses clientes que já tcbãe, eles vão ser pedidos dentro da nova arquitetura. Ficou claro?  
**Marcos Masuchi:** Independente se ele tá na arquitetura nova como first low ou não, né? Ele pode nascer na arquitetura antiga e aí ele pediu top,  
**Gabriela Marques:** Exa,  
**Marcos Masuchi:** ele vai pra arquitetura  
**Gabriela Marques:** exatamente.  
**Ana Lucia:** É,  
**Marcos Masuchi:** nova.  
**Ana Lucia:** o ponto é, se ele veio de uma CCB mãe até o final de Q2,  
**Marcos Masuchi:** Enfim,  
**Ana Lucia:** ele já entra na nova esteira como top na nova esteira.  
**Marcos Masuchi:** sim.  
   
 

### 00:27:15

   
**Marcos Masuchi:** Yeah.  
**Sergio Furio:** É, mas isso isso que acaba de falar top, isso é o caso da caixa da direita à direita, não? Leads do legado ou isto são leads, tá aqui a palavra, não é leads ou contratos?  
**Ana Lucia:** São contratos legados aí.  
**Sergio Furio:** Ah, então se eu nego direita, troquei na palavra, tá? Lige outra coisa tá isto é contratos da arquitetura legada que devem  
**Gabriela Marques:** Verd  
**Sergio Furio:** migrar para CCBI. Quando eles migram quando tem topap, certo? É o único momento onde a gente vai fazer a migração.  
**Gabriela Marques:** Is  
**Sergio Furio:** Se um contrato nunca pele top ou nunca reestrutura e nunca vai ter o a CSB mais sempre vai estar com a CSB legada. É assim, né?  
**Gabriela Marques:** é assim,  
**Fabio Zveibil:** Se a gente quiser,  
**Gabriela Marques:** né?  
**Fabio Zveibil:** a gente pode incentivar, mas não sei se vai valer a pena.  
**Gabriela Marques:** É  
**Fabio Zveibil:** Vai ter algum custo de  
**Sergio Furio:** Não, mas mas beleza,  
**Fabio Zveibil:** transação.  
**Sergio Furio:** mas uma uma se você incentiva e você vai ter que reestruturar o contrato,  
**Gabriela Marques:** isso.  
**Sergio Furio:** embora seja simplesmente este é o contrato antigo, este é o contrato novo, vai ter que trocar o contrato.  
   
 

### 00:28:19

   
**Fabio Zveibil:** Sim. E provavelmente não faz  
**Sergio Furio:** troca de contrato e provavelmente não faz sentido,  
**Fabio Zveibil:** sentido,  
**Sergio Furio:** não tem valor e então está fazendo isso não me parece que seja um uso bom de nosso tempo, não provavelmente.  
**Fabio Zveibil:** a não ser que isso incentive topups no futuro. A gente pode fazer uma avaliação.  
**Sergio Furio:** E é mas aí o ponto é Sim,  
**Fabio Zveibil:** Vamos, vamos olhar no se,  
**Sergio Furio:** está  
**Fabio Zveibil:** sei lá,  
**Sergio Furio:** certo.  
**Fabio Zveibil:** reduzir o custo de topf no futuro, vale a pena, a gente pode decidir investir nisso, mas tá, como a Gabi falou, para olhar mais  
**Sergio Furio:** Acho que o ponto que está acho que mais o ponto e Fábio, é que ten que ter o corner case de cliente B, que não é um corner case, senão me parece que vai ser relativamente grande, vai ser clientes que nunca van a ter CSB e que daqui a 4 anos continuarán ter CSB. Poranto, foremos que dentro de arquitetura.  
**Gabriela Marques:** Perfeito. Aí, entrando um pouquinho ainda mais aqui no detalhe, só para ficar muito claro, eh, porque esse tema ele envolve esteira atual, esteira nova e tem e uso de componentes, né? Então, só para deixar todo mundo aqui na mesma parte, o que que a gente vai construir na esteira atual?  
   
 

### 00:29:25

   
**Gabriela Marques:** E aí, sempre falando de CCB mãe, tá? perfil ouro e todos os perfis não ouro, renda, vistoria, residência, garantidor. Isso aqui vai tá tudo pronto até final de Q2. Então, até final de Q2, as originações de autoe equity, elas vão ainda ser feitas, né, na esteira atual e vai todo mundo sair com uma CCB mãe, com ou sem cartão de crédito, tá?  
**Sergio Furio:** até 30 de junho.  
**Gabriela Marques:** na até 30 de julho, exatamente, na esteira nova, o time de modernização de arquitetura de business platform, que tá tocando a a entrega de auto, eles já trabalharam no perfil ouro, então isso aqui já foi entregue, a gente já poderia, inclus, a gente já tá testando, né? a gente já poderia até ampliar o rollout desse perfil ouro. Eles já vão sair também com uma CCB mãe. E aqui até o final do Q4, aí Tati me corrija se eu falar besteira, os outros perfis de riscos vão sendo incluídos dentro da esteira nova. Então é aquilo que a gente falou, a medida que a gente for colocando outros perfis de risco aqui, eu vou drenando originação daqui e passando para cá. Vai chegar um momento que eu não vou ter mais isso aqui, eu vou ter só a esteira nova.  
   
 

### 00:30:47

   
**Gabriela Marques:** E em paralelo a tudo isso, eu tenho um time que é um time de estruturação e reestruturação, que vai cuidar de tudo que é top e toda a migração do legado na esteira nova. Então, todo o top e toda a migração do legado vai ser feita já dentro da esteira nova e todo mundo vai ficar com a estrutura de CCB mãe. Então, vai chegar um momento e a gente espera que seja até o final do ano que a gente vai ter só essas duas linhas aqui operantes. Isso aqui a gente vai desidratando a esteira, eh, a esteira atual. E o time de contracts, que é quem vai fazer a emissão desses contratos, é o nosso componente de emissão de contrato. Ele atua aqui em todas as as esteiras, porque o que ele faz serve tanto paraa esteira atual quanto pra esteira nova.  
**Sergio Furio:** Eu  
**Gabriela Marques:** Então é um time que é um um componente. Então essas duas esteiras vão se acoplar a ele e a gente vai emitir CCB mãe eh pela esteira atual e pela esteira nova. Tá claro? É isso.  
**Sergio Furio:** acho,  
**Gabriela Marques:** Tem mais alguma coisa?  
**Sergio Furio:** eu acho que sim. Eu acho que sim. Se se você for uma assessora minha,  
**Gabriela Marques:** Bom,  
**Sergio Furio:** Gabi, tem alguma coisa que eu me precisaria de preocupar ou alguma coisa que você me recomendaria eu falar?  
   
 

### 00:32:11

   
**Gabriela Marques:** eu acho que o único ponto aqui, Sérgio, é em Opa, eita.  
**Sergio Furio:** Que legal isso.  
**Gabriela Marques:** Ele, ele, ele travou. Pronto, agora foi.  
**Sergio Furio:** Не.  
**Gabriela Marques:** Acho que ah, ele tá travando. Deixa eu tirar daqui. Acho que o único ponto é a migração do legado. Por mais que a migração do legado seja um top, é diferente o caso de uso de um cliente que já tem uma CCB mãe e vai pedir um top. Quando eu falo de legado, ele não tem uma CCB mãe. Então ele vai entrar dentro da jornada nova, ele vai pedir um top e a gente vai ter que migrar todos os contratos dele. Então, a migração do legado, ela muito provavelmente não vai acontecer no mesmo momento que o top disponível para quem já tem CCB mãe.  
**Sergio Furio:** Tá,  
**Gabriela Marques:** M.  
**Sergio Furio:** deixa-me aqui entender aqui o processo quental. Eh, e aí já passo aí para Ti, o Fav e a todo mundo aqui. Então, deixa-me fazer uma pergunta, então a ver se consigo e fazer uma pergunta que seja mais ou menos inteligente. Eh, eu sou um cliente que tem uma CSB antiga, normal. Portanto, no legado normal e demais, né?  
   
 

### 00:33:32

   
**Sergio Furio:** Aí e a o cliente quer um topup, a gente vai fazer um topup com a CSB nova.  
**Gabriela Marques:** Vamos.  
**Sergio Furio:** Esse é perfeito.  
**Eduardo Maçan:** Sim.  
**Sergio Furio:** Então esse top com a CCB nova acontece  
**Gabriela Marques:** Угуm.  
**Sergio Furio:** em dois momentos diferentes. Acontece em duas fases. Uma eu faço uma quitação do contrato original igual que faço hoje um top por eh a quitação, não por aditivo, senão que eu faço um top por quitação. Então, na verdade, o que vai acontecer em um top quitação o que faz? Você quita, emite uma nova CCBA, desembolsa internamente o saldo remanescente e libera um valor adicional na CCB fila. É assim que acontece ou não? Porque nós nos quando agora você falou, fique com a dúvida de se realmente é assim que estamos fazendo do outro  
**Gabriela Marques:** É, é assim que vai acontecer. Exatamente isso.  
**Sergio Furio:** jeito.  
**Gabriela Marques:** Ele vai ser um top equitativo. Eu vou matar o contrato que ele tem aqui e ele já vai nascer com uma CCB mãe e uma filha solta, uma filha única, né? Então ele já vai entrar dentro da estrutura do CCB mãe. É isso aí.  
**Sergio Furio:** O pedágio de entrar na nova CSBM é que tem que fazer um último top kitchivo.  
   
 

### 00:34:58

   
**Sergio Furio:** A partir desse momento já nunca mais fará topischivos porque sempre vai estar fazendo topapis por filhos. Sempre van a ser filhos e top por filho.  
**Ana Lucia:** Eu  
**Sergio Furio:** Não tem que cancelar contrato, senão que é o equivalente a colocar um aditivo. Você duvidou?  
**Ana Lucia:** acho que depende. Eu acho que a CCB mãe não, mas tem. Bom, pelo que eu sei, eh, as condições que a gente oferece pro cliente muitas vezes no formato que táativo pro cliente é melhor, porque a gente consegue dar mais prazo, as condições dessa desse top eles ele é melhor. Então eu tenho aí é dúvida, eu tenho dúvida se morre ou se ou se a gente ressignifica, porque no final a CCB mãe sim, ela sempre vai tá lá, mas talvez em algum momento, ao invés de só adicionar um aditivo, eu posso ter a filhote, que era o forchilon do cliente, ou algum alguma alguns aditivos que a gente vai juntar, quitar eles e gerar uma nova CCB,  
**Sergio Furio:** Ya,  
**Ana Lucia:** sabe?  
**Sergio Furio:** e se iso fora así, quase que seria como pega uma CCB mai 10 anos e aí faz a primeira filo é a cinco, a segunda que passou 2 anos Será 5 de novo eanto aumentou da inicial que alguém deve ter pensado no lado de negócio iso está resolvido porque se a gente  
   
 

### 00:36:25

   
**Fabio Zveibil:** resolvido. Não, mas estamos pensando nisso.  
**Sergio Furio:** restringido.  
**Fabio Zveibil:** Surgiu recentemente. Por isso que a Lu,  
**Sergio Furio:** están est  
**Fabio Zveibil:** por isso que a Lu sabiamente trouxe o ponto para cá, porque a gente falou disso semana passada.  
**Gabriela Marques:** É, e a CCB mãe ela consegue,  
**Sergio Furio:** bel  
**Gabriela Marques:** a CCB mãe, ela lida com os dois cenários, tá, Sérgio? Tanto topapitativo quanto top por aditivo.  
**Ana Lucia:** É,  
**Sergio Furio:** camina para onde  
**Ana Lucia:** a diferença é que hoje o que táativo a gente tem que realienar e etc, né?  
**Gabriela Marques:** O quê? caminha para Não entendi.  
**Sergio Furio:** Sì, é un bom Fábio, você falou que iso vocês perceberam agora. Então estou tentando entender nesse tempo desde o agora até agora e o que que vocês  
**Fabio Zveibil:** Isso aí tem Não,  
**Sergio Furio:** resolveram?  
**Fabio Zveibil:** não resolvemos ainda porque tem sempre que a gente pensa alguma coisa de negócio, depois a gente tem que voltar com os advogados, né? Porque o que eu gostaria de fazer, exalou, faço uma CCB mãe com 10 anos e vou fazer o filhote só e eu vou empurrar esse problema para daqui a  
   
 

### 00:37:21

   
**Sergio Furio:** Hum.  
**Fabio Zveibil:** cinco. Só que daqui a cinco eu teria que fazer. Aí quando você pergun eh mas talvez eu não precise nem fazer isso, porque o que a Camila fala é:  
**Sergio Furio:** Isso.  
**Fabio Zveibil:** "Eu consigo fazer no back, a cada aditivo de top, eu consigo também aditivar a CCB mãe para esticar o prazo dela. Então talvez isso seja um não problema.  
**Sergio Furio:** Tá bom.  
**Fabio Zveibil:** Eh, e aí o que a gente quer fazer no componente de proposals, esqueci como chama, eu vou querer calcular sempre a oferta mais atrativa possível pro cliente. Seja só botando no aditivo. Se ele me pediu R$ 1.000, não preciso fazer cambalhota, cabe. Mas se ele me pediu 20.000, 1000. Provavelmente eu tenho que mexer na filhote um e não fazer uma filhote dois, fazer só uma filhote 1 B que melhor. Isso a gente precisa pensar como fazer, tá? China.  
**Gabriela Marques:** Mas assim,  
**Fabio Zveibil:** Tá  
**Gabriela Marques:** isso não é um problema nem sistemicamente. E a gente já conversou com a Camila sobre isso,  
**Fabio Zveibil:** isso é resolvendo o  
   
 

### 00:38:21

   
**Gabriela Marques:** inclusive já isso já tá resolvido.  
**Fabio Zveibil:** back.  
**Gabriela Marques:** Inclusive os nossos contratos filhotes de CCB mãe, na finalidade do recurso, ele já prevê ou vai ser um aditivo ou vai quitar uma dívida anterior e vai dar o saldo pro cliente. Isso já está até dentro da minuta.  
**Fabio Zveibil:** é que o aditivo não quer dizer que eu preciso sempre empilhar aditivos, eu posso sempre aditivar as outras coisas que estão lá. Então essa esse detalhe que a gente ainda não não aprofundou, mas eu pelo menos estou confortável que dá para resolver sem muita dor com esse formato que foi criado. Então rapidinho, tá só antes de você falar, já que eu tô com o microfone aberto, eh você perguntou, Sérgio, para pra Gabi se tem que se preocupar com alguma coisa. na minha cabeça é em termos de processo e rollout, não. As dúvidas são mais essas de negócio. Então essa que a gente tá falando das de qual é o formato das PCBs filhotes, a gente precisa discutir e aprender fazendo. Outra questão da tarifa lá que a Gabi já trouxe, a tarifa de avaliação de garantia, inclusive perguntei ontem pro Flávio, a gente já tem ela registrada por causa de altofim, só que o valor dela é mais baixo, a gente precisa definir quanto que a gente quer cobrar.  
   
 

### 00:39:30

   
**Fabio Zveibil:** Eh, o time de liga ficou descobrir se a gente pode fazer percentual ou tem que ser um valor fixo. Eh, e depois qual que é o tipo de justificativa que a gente pode ter que apresentar pro Banco Central caso ele eh consulte. Então, são essas coisinhas que a gente vai, né, fazendo. E também se no começo eu tiver 200 contratos e não puder cobrar R$ 1.000 de taxa de garantia no topup, cobrar 500, OK, né? faz parte do do custo de aprendizado aqui da da transição. Então, os pontos de preocupação são mais esses de negócio mesmo que a gente vai aprendendo e cada vez que a gente tem uma discussão, a gente descobre um negócio novo.  
**Tatiana Nogueira:** É, o que eu ia trazer era ness nessa mesma dúvida do Sérgio, não sei se ficou claro para todo mundo, porque a gente poderia fazer tudo na esteira nova, mas a gente estaria assumindo o risco muito grande aqui de fazer tudo correndo para cumprir prazos aqui, eh, que a gente tem alinhado com cartões, enfim. Então, é muito arriscado. Então, a gente, por isso a gente decidiu fazer na esteira nova, eh, na esteira atual e na esteira nova.  
   
 

### 00:40:34

   
**Tatiana Nogueira:** No caso de top que a gente vai fazer na esteira nova, a gente tá assumindo um risco aqui de ter todo mundo eh de top na esteira nova, mas estamos confortáveis com esse risco. Acho que era só importante deixar bem claro para todo mundo esse ponto. Так.  
**Fabio Zveibil:** Ah, inclusive uma outra coisa que a gente discutiu semana passada, uma oportunidade que a gente vai ter para tentar migrar mais rápido é usar a mudança de data de vencimento, né, que é um motivo eh volumoso de reestruturação. que na verdade não tem a ver com negociação, não tem a ver com atraso, mas a gente usa essa desculpa. Eh, e também já incorpora ele na originação. A gente tá vendo como fazer isso, né, pro cliente já poder escolher a data de vencimento no momento da originação. Mas a gente tem um legado aí de 100.000 contratos, né, sei lá, 20.000 já trocaram a data, 80.000 não trocaram, que a gente pode eh usar essa oportunidade para também acelerar um pouco a a migração de formato de contrato.  
**Sergio Furio:** inclusive po sugerir mudan de datas que o cliente que pode querer facer e a e a e iso estimular aí un pouco mais, não?  
   
 

### 00:41:40

   
**Sergio Furio:** Mas está claro, si que está entendido, não?  
**Gabriela Marques:** Isso, Sérgio. A ideia era passar esse plano aqui com você.  
**Sergio Furio:** O qual é a expectativa de melhoria de conversão de top que temos por causa disto? Lucas era uma pregunta aberta  
**Luccas Speranzini:** Ah, a gente não fez não. A gente não,  
**Sergio Furio:** retórica  
**Luccas Speranzini:** a gente não fez. A gente não fez, a gente não sabe. A gente vai ter que começar a testar aqui e ver aqui. Poderia fazer qualquer exercício aqui, mas a gente não sabe qual que vai ser a reação do  
**Sergio Furio:** quando a gente compara aditivo com quem qualifica para aditivo versus quem faz por via de  
**Luccas Speranzini:** cliente.  
**Sergio Furio:** quitativo, como muda aí a conversão? Alguma informação a gente  
**Luccas Speranzini:** A conversão é meio era meio que parecida,  
**Fabio Zveibil:** Че?  
**Luccas Speranzini:** um pouco acima em aditivo, só que o percentual é muito pequeno. Assim,  
**Sergio Furio:** tem  
**Luccas Speranzini:** eles eles não optavam por seguir no aditivo justamente por essa restrição de prazo que normalmente tinha. Então não é tão grande.  
   
 

### 00:42:43

   
**Luccas Speranzini:** Eh, mas aqui tem uma diferença adicional, né? Aqui aqui tem a a redução de custo, né, para ele. Então deve ter alguma algum benefício aqui na conversão. Ele não vai ter que registrar, né?  
**Sergio Furio:** Ok.  
**Luccas Speranzini:** Ele não vai ter curso de registro. Então é em tese a oferta fica um pouco melhor. Eu acho que é isso.  
**Gabriela Marques:** Mas luca  
**Luccas Speranzini:** A a experiência vai ser bem mais fácil, né? Porque vai ser aquele negócio do ele só vai clicar e em tese já vai ter o dinheiro na conta e ele em tese não tem essa essa esse custo aqui  
**Sergio Furio:** Hoxe axo que a pregunta tal seria desde facer o click a un cara que está interesado no  
**Luccas Speranzini:** bonitinho.  
**Sergio Furio:** top até ele ter desembolsado, qual é a conversão?  
**Luccas Speranzini:** É de  
**Fabio Zveibil:** Click.  
**Sergio Furio:** Sim.  
**Luccas Speranzini:** cabeça.  
**Sergio Furio:** Lá no app tem aí quero mais dinheiro para que clica em fazer mais dinheiro.  
**Fabio Zveibil:** É,  
**Sergio Furio:** Isso gera um leitad,  
**Fabio Zveibil:** é, depende de qual que momento que gera o lead é 30%.  
   
 

### 00:43:44

   
**Sergio Furio:** tá?  
**Fabio Zveibil:** O end to end up,  
**Sergio Furio:** Então  
**Fabio Zveibil:** ele é 30%,  
**Luccas Speranzini:** Pa,  
**Fabio Zveibil:** mas já tá já tá filtrado pelo PA,  
**Luccas Speranzini:** né?  
**Sergio Furio:** bom  
**Fabio Zveibil:** já tá já tem uns filtros  
**Luccas Speranzini:** Mas é isso. É quem aparece para ele fazer o clique é isso.  
**Fabio Zveibil:** antes.  
**Luccas Speranzini:** É o PA. Então é mais ou menos isso, uns 30, 35% de de  
**Sergio Furio:** tá o potencial é 3x.  
**Fabio Zveibil:** É porque hoje a experiência é ruim.  
**Luccas Speranzini:** conversão.  
**Fabio Zveibil:** Então, na verdade, a gente não sei se vai dar para atribuir ao formato da CCB B ou a melhoria que a gente vai fazer na experiência com nova arquitetura, que vai ser finalmente one click,  
**Luccas Speranzini:** É porque eu vi as duas coisas hoje.  
**Fabio Zveibil:** né?  
**Luccas Speranzini:** essa  
**Sergio Furio:** Claro, claro. Que é que o One Click CSB my não existe.  
**Luccas Speranzini:** experiência  
**Sergio Furio:** CSBM é um dos componentes e a do one click. Se eu tenho que fazer uma quitação de um contrato, não é um one click.  
   
 

### 00:44:33

   
**Sergio Furio:** registr contrat  
**Luccas Speranzini:** poderia ser poderia ser porque agora ele não tem em alguns estados ele não precisa mais atualizar o DUT, né? Essa que era a a fricção da do IK, né? Ele precisava atualizar o D, lembra aquele negócio? Então, para fazer a reestrutação de um contrato, ele precisava atualizar o DUT. Aí depois disso, essa era a grande fricção, por isso que ele não poderia ser um one click. Agora,  
**Sergio Furio:** Tá claro  
**Luccas Speranzini:** mais de 60% dos clientes não precisam fazer atualização de DUT, porque isso não virou mais uma restrição dos estados. Então, sim, já daria o o a nossa experiência que que hoje na arquitetura atual não é boa. Eh, a gente manda ele em algumas em alguns casos para pro comercial falar com ele, principalmente porque ele fala que ele não eh não valida os dados bancários, é bem específico lá da da jornada. E aí quando ele fala que não valida os dados bancários, isso vai pro comercial e aí torna-se um one click. Então vai ter essas duas coisas. Eu concordo, Fábio, assim, vai ter tanto uma mudança de jornada quanto a o novo  
   
 

### 00:45:27

   
**Gabriela Marques:** Mas aí, Lucas,  
**Luccas Speranzini:** arranjo.  
**Gabriela Marques:** uma dúvida. Hoje, de tudo que vira popup, 90% é no formato que táativo, certo?  
**Luccas Speranzini:** Isso.  
**Gabriela Marques:** Tá? Então,  
**Fabio Zveibil:** por causa do por causa do ticket principalmente que você consegue fazer no prazo full da  
**Gabriela Marques:** a grande isso,  
**Luccas Speranzini:** Yes.  
**Fabio Zveibil:** operação.  
**Gabriela Marques:** do comprometimento de renda e tudo mais. E e essa regra não ela não ela não é influenciada pela CCB mãe, né? com ou sem CCB mãe, a gente continua tendo essa questão de se eu pego a dívida antiga, reestruturo ela e a longo prazo, eu consigo ainda dar mais dinheiro para aquele cliente. Ч.  
**Luccas Speranzini:** Yes.  
**Sergio Furio:** Boa. Alguma coisa mais? Ah,  
**Fabio Zveibil:** Ah, tem uma outra coisa aqui rapidinho na Lu,  
**Sergio Furio:** no.  
**Fabio Zveibil:** só para não perder o gancho aqui,  
**Ana Lucia:** Não,  
**Fabio Zveibil:** que eu acho que vai aumentar. tá a conversando também, a gente vai poder reduzir bastante o ticket mínimo do top com esse formato novo.  
**Ana Lucia:** era isso que eu fala. M.  
**Fabio Zveibil:** Eh, ah, pô, vai, então fala, né? Eh, é, lembrei, ó, olhei para você ver ali o pensamento, entendeu? Eh, então, putz, fazer um topup de R$ 300 a gente vai poder fazer, né? Eh, vai virar a mesma lógica que a gente tinha do consignado antes, que tinha uma recorrência maior. Vamos ver como que vai como que vai funcionar isso daí.  
**Sergio Furio:** Ah.  
**Gabriela Marques:** É isso.  
**Sergio Furio:** Boa feixón.  
**Gabriela Marques:** Fechou.  
**Fabio Zveibil:** Ja. Yeah.  
**Eduardo Maçan:** Valeu,  
**Gabriela Marques:** Valeu,  
**Ana Lucia:** Ciao.  
**Eduardo Maçan:** gente.  
**Ana Lucia:** Ah.  
   
 

### A transcrição foi encerrada após 00:47:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr