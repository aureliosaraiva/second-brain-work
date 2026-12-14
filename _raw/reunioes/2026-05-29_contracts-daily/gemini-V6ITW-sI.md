# ð Observações  

 mai. 29, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MjlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?usp=drive_web&tab=t.64nvdzexlpez) 

  
  

### Resumo

Reunião de alinhamento técnico definiu responsabilidades na orquestração de fluxos e integração de sistemas legados.  
  
**Responsabilidades e fluxos técnicos**  
Definiu-se que a orquestração do CTC ID é responsabilidade da equipe de orquestração. Estabeleceu-se que a Unidade de Negócios gerencia passos em esteiras antigas sem orquestrador.  
  
**Desenvolvimento e integrações**  
Atualizações em backend, Click Sign e pull requests de contratos seguem em fase de conclusão. Estudos na tela de assinatura visam validar processos em ambiente local.  
  
**Validação de pagamentos**  
Decidiu-se que a esteira antiga acionará o endpoint de pagamento para buscar débitos na LAP. O grupo focará em integrar corretamente a Cédula de Crédito Bancário.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Cadastrar Webhook: Cadastrar webhook na Click Sign producao e copiar o ID do Webhook para as configuracoes do projeto.
  - \[Natan Rodrigues De Oliveira\] Testar Contrato: Realizar testes do contrato apos a conclusao do processo de limpeza e atualizacao da branch.
  - \[Renata Dias Batista\] Validar Assinatura: Validar passo a passo da tela de assinatura executando as funcoes localmente para confirmar se o fluxo desenhado esta correto.
  - \[Renata Dias Batista\] Refinar Assinatura: Convocar o time para fazer o refinamento e o estudo sobre a tela de assinatura apos a validacao local.
  - \[The group\] Validar Gravame: Garantir nos testes que a CCB Filhote nao precise vincular novamente o gravame durante os processos de reestruturacao e quitacao.
  - \[Natan Rodrigues De Oliveira\] Agendar Reuniao: Agendar uma reuniao com o time para aprofundar a discussao sobre os cenarios de steps da LAP e do contrato.

  
  

### Detalhes

  - **Desenvolvimento de CTC ID na LAP**: Natan Rodrigues De Oliveira questionou se a responsabilidade pelo desenvolvimento para incluir o CTC ID na LAP seria de sua equipe. Renato Filippelli esclareceu que essa tarefa é de responsabilidade do time de orquestração ([00:00:00](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.we6p65801zh6)).
  - **Steps de desembolso e fluxo de orquestração**: Renato Filippelli indagou sobre a complementação dos passos de desembolso, que ainda não foi realizada por Natan Rodrigues De Oliveira ([00:00:00](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.we6p65801zh6)). Discutiu-se a diferença entre a esteira antiga, que não utiliza orquestrador e depende da Unidade de Negócios (BU) para criar os passos, e a nova esteira, que utiliza o orquestrador. Ficou estabelecido que, na esteira antiga, a responsabilidade de criar os passos é da Unidade de Negócios, e o orquestrador é apenas um componente fora desse fluxo específico ([00:04:46](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.elhr7292ksup)).
  - **Fluxo de contratos e endpoints de pagamento**: Guilherme Malinski explicou que na esteira antiga, os passos de contratos são utilizados para indicar as ações desejadas. Natan Rodrigues De Oliveira pontuou que os eventos de contratos são controlados pelo time de contratos e não pela Unidade de Negócios, embora o acionamento do desembolso possa ocorrer pelo mesmo endpoint ([00:05:54](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.8z8uk0ujas63)).
  - **Atualizações de backend e Click Sign**: Renata Dias Batista solicitou informações sobre o cadastro do webhook na Click Sign em produção, especificamente o ID do Webhook, para concluir as configurações necessárias ([00:05:54](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.8z8uk0ujas63)).
  - **Pull Request de contratos**: Renata Dias Batista informou que o pull request de contratos, que passou por uma limpeza devido a conflitos anteriores, está quase finalizado e será liberado para Natan Rodrigues De Oliveira após a atualização da branch ([00:07:17](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.j4waukdtz03n)).
  - **Estudo da tela de assinatura**: Renata Dias Batista realizou um estudo sobre o passo a passo para a tela de assinatura, incorporando o contexto do Figma. A intenção é validar esse processo em ambiente local e, posteriormente, convocar o time para um refinamento técnico ([00:08:12](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.e74mrbehgzx2)).
  - **Ajustes na LAP e documentação**: Natan Rodrigues De Oliveira informou que a atualização de débitos na LAP para débito pago foi concluída e enviada para produção, aguardando apenas a liberação para testes. Adicionalmente, Natan Rodrigues De Oliveira está trabalhando na documentação e pretende tratar dos ajustes no fluxo de objetivos e na busca de documentos ([00:08:12](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.e74mrbehgzx2)).
  - **Regra de vinculação de gravame da Cédula de Crédito Bancário**: Guilherme Malinski comunicou, após consulta com Gabi, que não é necessário realizar novamente o vínculo do gravame da Cédula de Crédito Bancário Filhote durante a reestruturação e quitação do I\_K interno. Foi ressaltada a importância de validar nos testes que a Cédula de Crédito Bancário mãe e as filhotes compartilhem corretamente as garantias ([00:09:17](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.7q823rsjwgff)).
  - **Validação do fluxo de formalização e pagamento**: Guilherme Malinski e Natan Rodrigues De Oliveira alinharam que, na esteira de orquestrador, a esteira antiga deve acionar o endpoint de pagamento para buscar débitos externos na LAP. Natan Rodrigues De Oliveira confirmou que emitirá o status de contrato assinado (contract signature) para a LAP e aguardará o retorno pelo endpoint, em vez de escutar eventos, devido à natureza do fluxo legado ([00:10:27](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.fdkgjraw1rjl)). Renato Filippelli e o grupo discutiram a distinção entre os passos da LAP e os passos de BSP (Business Process/Payment) Contracts, reconhecendo a necessidade de estressar e esclarecer melhor esses cenários de integração ([00:12:38](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.pxaaml40md5m)).
  - **Agendamento de reunião de alinhamento**: Devido às dúvidas remanescentes sobre os conflitos entre os passos da LAP e os passos de contratos, Natan Rodrigues De Oliveira, Renato Filippelli e Guilherme Malinski concordaram em agendar uma reunião no final do dia para aprofundar a discussão ([00:14:17](https://docs.google.com/document/d/1CEMKwB9J3kwmyDcd4sAFkFKDtjMDeMAAiYJV6ITW-sI/edit?ouid=108913238464406425154#heading=h.ysiakjz9rym)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iu5LnLH8EdWT05O_ckwUDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** E Renato, beleza? Mano,  
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** pergunta, eh, é esperado que a gente faça o desenvolvimento para colocar o CTC ID lá na lá na LAP.  
**Renato Filippelli:** Não,  
**Natan Rodrigues De Oliveira:** Quem que vai fazer isso?  
**Renato Filippelli:** no time de  
**Natan Rodrigues De Oliveira:** Orquestração.  
**Renato Filippelli:** orquestração.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** E aí, galera? Bom dia.  
**Natan Rodrigues De Oliveira:** E G  
**Guilherme Malinski:** Que frio, hein, galera? Você é louco, mano. Tá muito gelado. Tá doido.  
**Natan Rodrigues De Oliveira:** demais.  
**Erika Miwa Takahama:** Bom dia,  
**Guilherme Malinski:** E aí, Erica,  
**Renato Filippelli:** Bom dia,  
**Guilherme Malinski:** bele?  
**Renato Filippelli:** M. tava vendo a documentação, Natã, que na dúvida dos steps ali de desembolso, a gente chegou a complementar ali também ou não?  
**Natan Rodrigues De Oliveira:** Step de desembolso. Não, ainda não cheguei a complementar  
**Renato Filippelli:** tá?  
**Natan Rodrigues De Oliveira:** não.  
**Renato Filippelli:** Que é justamente o ponto que eu onde vai afetar o que a gente estava conversando ontem,  
   
 

### 00:04:46

   
**Natan Rodrigues De Oliveira:** Uhum. Sim.  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** Mas eu, ô Renato, ainda não ficou claro para mim, cara, como é que ficaria de fato essa essa questão do dos dos eventos, né? Porque pela esteira antiga a gente não usa o orquestrador, mas a a esteira nova usa o orquestrador. Então a esteira antiga a gente vai receber pelo IND point. É só nisso que eu fiquei com  
**Renato Filippelli:** Não,  
**Natan Rodrigues De Oliveira:** dúvida.  
**Renato Filippelli:** acho que o pelo step da lap mesmo, só que não é o orquestrador que vai fazer, é o abu, sabe?  
**Natan Rodrigues De Oliveira:** Ah, tá.  
**Renato Filippelli:** Mas o a base é a mesma, né? Tipo mesmo. O orquestrador é só um passo fora da caixinha. Se não tem orquestrador na esteira atual,  
**Natan Rodrigues De Oliveira:** Tá bom.  
**Renato Filippelli:** o pessoal da BU que vai criar os steps ali. Faz  
**Guilherme Malinski:** Hoje a gente já tem uns steps de contract,  
**Renato Filippelli:** sentido?  
**Guilherme Malinski:** certo, Natã?  
**Natan Rodrigues De Oliveira:** Sim.  
**Guilherme Malinski:** Eh, lá na esteira antiga, a galera vai usar os os steps que a gente tem de contracts para indicar o que que eles querem fazer, certo?  
   
 

### 00:05:54

   
**Guilherme Malinski:** Então, por exemplo, a hora que chamar o pagamento lá, eles vão indicar o step de disbement para poder realizar aqui em cont.  
**Natan Rodrigues De Oliveira:** Então é que aquele aqueles eventos de contracts quem manda é contracts e não abu.  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** Cadê?  
**Guilherme Malinski:** eles poderiam acionar o o dispment lá também, disburcement da mesma forma pelo pant.  
**Renato Filippelli:** Sim,  
**Guilherme Malinski:** Não,  
**Renato Filippelli:** entendo que  
**Natan Rodrigues De Oliveira:** Sim, pelo end point. Sim.  
**Renato Filippelli:** sim.  
**Natan Rodrigues De Oliveira:** Bom, a gente pode aprofundar depois.  
**Guilherme Malinski:** não,  
**Natan Rodrigues De Oliveira:** Eh, bora de daily aqui. Vou compartilhar  
**Guilherme Malinski:** bora.  
**Natan Rodrigues De Oliveira:** o Eu posso abrir ali uma trad no nosso grupo, aí a gente debate certinho.  
**Guilherme Malinski:** Beleza.  
**Natan Rodrigues De Oliveira:** Eh, pequenas evoluções. Tem um card aqui parado, ainda não. E frame, essa esse ponto aqui é do back end, né, Renata? Quer comentar?  
**Renata Dias Batista:** Isso. Eh, eu só preciso agora de duas informações que são, né, para pegar lá no na Click Sign produção. consegue pegar eh Nathan cadastrar o webhook lá e pegar o ID do Webhook para colocar lá nas nas configurações.  
   
 

### 00:07:17

   
**Natan Rodrigues De Oliveira:** Uhum.  
**Renata Dias Batista:** Só falta isso para Prod.  
**Natan Rodrigues De Oliveira:** Fechou. Posso te ajudar nisso? Sim. Tá. A só uma pergunta. Ontem,  
**Renata Dias Batista:** Beleza?  
**Natan Rodrigues De Oliveira:** ontem você me mandou um PR que era um PR de contracts. Eh, contract já tá  
**Renata Dias Batista:** Cont. Tá.  
**Natan Rodrigues De Oliveira:** 100%.  
**Renata Dias Batista:** Tá sim. Eh, era aquele mesmo PR, só que como o Igor tinha mexido lá e tinha dado aquela confusão lá de de 140 e quantos arquivos, a gente só fez uma limpeza lá. E aí ele já tô quase subindo aqui, só tá faltando eh eu já tô, como é que fala? Fiz um updente daqui da da Brand e aí liberando, eu já consigo liberar para  
**Natan Rodrigues De Oliveira:** Ah, fechou.  
**Renata Dias Batista:** você.  
**Natan Rodrigues De Oliveira:** Quando for para mim, você me dá um toque que aí eu já faço os testes aqui fazer.  
**Renata Dias Batista:** Tá.  
**Natan Rodrigues De Oliveira:** Valeu. Beleza. Eh, tela de assinatura. Tem um spike aqui.  
   
 

### 00:08:12

   
**Natan Rodrigues De Oliveira:** Consigo avançar em alguma coisa?  
**Renata Dias Batista:** Sim. Eh, eu já fiz um estudo ali do passo a passo. Eh, acrescentei a nossa conversa ontem também com o contexto ali do Figma e tudo mais. Eh, e aí eu tenho quejar rodar aqui as coisas no meu na minha máquina hoje para eu poder validar esse passo a passo que que fez eh que a IA fez, né, para poder eh ver se é isso mesmo, se tá faltando alguma coisa. E aí eu chamo o time pra gente poder fazer um um refinamento aqui e um estudo em  
**Natan Rodrigues De Oliveira:** Fechou.  
**Renata Dias Batista:** cima.  
**Natan Rodrigues De Oliveira:** Fechou. Eh, outros segmentos, o ajuste, a atualização de débitos na Lap para débito pago, ele foi feito, subiu paraa produção. Eh, esse daqui eu tô só esperando a reliberar ali para mim e eu posso testar. Esse cara aqui eu deixei em segundo plano porque apareceram outras coisas, ele não é tão importante assim, né? Aí eu vou hoje de manhã eu tava fazendo a documentação, né, que eu mandei para vocês e aí eu já vou puxar esses ajustes aqui do fluxo adjetivo e também a busca de document.  
   
 

### 00:09:17

   
**Natan Rodrigues De Oliveira:** Beleza? É isso, gente. Aí tem o speck aqui do Michael de board. É isso. Algum comentário?  
**Guilherme Malinski:** Tenho dois, eh, É sobre essa do contrix, outros segmentos. Eu tava falando com a Gabi, ela falou só pra gente garantir uma coisa,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** que a gente não vai precisar eh vincular novamente o Gravame da CCB Filhote. A gente não precisa mais fazer isso, tá? Então,  
**Natan Rodrigues De Oliveira:** Угу.  
**Guilherme Malinski:** quando a gente tiver falando de top, reestruturação, onde a gente quita o IK interno para poder gerar um novo, a gente não precisa se preocupar com o Gravam. Então, só garantir nos testes ali depois que isso tá tá certinho. O único vínculo de gravame é da CCB mãe que compartilha a mesma filha. Elas têm que ter esse esse direcional, né, da filhote com a mãe, da mãe com a filhote ali, quantas filhotes ela tem e compartilhando sempre a mesma garantia da mãe, só para garantir isso tudo, tá?  
**Natan Rodrigues De Oliveira:** Tá. Tá aqui.  
   
 

### 00:10:27

   
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Eh, o outro  
**Natan Rodrigues De Oliveira:** Hã.  
**Guilherme Malinski:** esqueci p\*\*\*\*. É f\*\*\*. Mas é, acho que só para entrar mais no detalhe do que a gente tava falando na dele rapidão lá, eu acho que daí não vai impactar mesmo, tá? A gente pode seguir da seguinte forma, né? A gente tem os steps aqui de contracts e como  
**Natan Rodrigues De Oliveira:** Ah.  
**Guilherme Malinski:** hoje é o orquestrador que chama os steps do lado deles, do lado do produto de contra, que seria mais ou menos assim na na esteira de orquestrador, o que a esteira antiga teria que fazer era acionar nosso indipante de pagamento e aí a gente em pagamento buscaria o que tem de débito e que é externo lá na LAF, que é o a outra tarefa que você já anotou ali. É isso. Não tem muito impacto não.  
**Natan Rodrigues De Oliveira:** Tá, só para para ver se eu f se ficou claro.  
**Guilherme Malinski:** Bora.  
**Natan Rodrigues De Oliveira:** Quando quando o cliente assinar,  
**Guilherme Malinski:** Tá  
**Natan Rodrigues De Oliveira:** a gente emite esse cara aqui com status completed lá paraa lá, que é o contract signature,  
   
 

### 00:11:27

   
**Guilherme Malinski:** isso.  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** Aham.  
**Natan Rodrigues De Oliveira:** Aí eu vou esperar então pelo end point e não por  
**Guilherme Malinski:** Isso aí você vai esperar. Isso eu acho que é porque daí hoje como você falou que a gente não escuta eventos,  
**Natan Rodrigues De Oliveira:** evento.  
**Guilherme Malinski:** aí a Cor  
**Renato Filippelli:** Contract generation é a eh é a primeira chamada ali no no ecossistema, né? Boa.  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** Ah, isso é gerenciado por pelo BR contract.  
**Natan Rodrigues De Oliveira:** Contas.  
**Renato Filippelli:** Beleza. Contract signature e é o cliente clicando na  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Renato Filippelli:** tela. É isso.  
**Natan Rodrigues De Oliveira:** É a é a BU solicitando solicitando  
**Guilherme Malinski:** E aí chega pro cliente isso.  
**Renato Filippelli:** Tá.  
**Natan Rodrigues De Oliveira:** assinatura  
**Renato Filippelli:** Eu abriu  
**Natan Rodrigues De Oliveira:** porque assim,  
**Renato Filippelli:** solicitando.  
**Natan Rodrigues De Oliveira:** hoje o ô eh Renato, hoje o componente componente legado de fato é o cliente clicando lá na tela, mas pro novo widget vai ser a, né?  
**Renato Filippelli:** Tá.  
**Natan Rodrigues De Oliveira:** A gente vai dar o o callback, a BU que vai chamar  
   
 

### 00:12:38

   
**Renato Filippelli:** Hum. Tá aí. Formalization análisis. da chamaria um end point para isso.  
**Natan Rodrigues De Oliveira:** bom ponto esse Esse cara aqui, ele só starta quando a gente solicita pagamento,  
**Guilherme Malinski:** E tem o de aí também,  
**Natan Rodrigues De Oliveira:** quando vai para É,  
**Guilherme Malinski:** ó.  
**Natan Rodrigues De Oliveira:** então ele a BU solicitaria pagamento, ele vai paraa ISUD, a gente manda pro banquinho e aí começa esse esse passo aqui, né, de análise de formalização.  
**Renato Filippelli:** Eu  
**Natan Rodrigues De Oliveira:** Aí depois tem a questão dos débitos e o disburcement em si.  
**Renato Filippelli:** tô, eu acho que a gente tá confundindo step da LAAP e step do de BSP contract.  
**Natan Rodrigues De Oliveira:** Perfeito. Porque esses steps aqui eles foram feitos quando a gente ainda tava lá em BSP e aí foi feito meio que tentando fazer com que Contracts avise as BUUS do que tá acontecendo, entendeu? E aí, só depois que houve essa mudança aí do que que de fato seria os steps da Lap, de fato, é, existe essa esse conflito hoje, né?  
**Renato Filippelli:** É, a gente precisa estressar um pouco mais esse cenário.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** Eu  
**Renato Filippelli:** Deixa eu ver se eu tenho mais agenda.  
   
 

### 00:14:17

   
**Natan Rodrigues De Oliveira:** Eu  
**Renato Filippelli:** A gente consegue falar hoje no final do dia. Vamos puxar  
**Guilherme Malinski:** consigo também.  
**Natan Rodrigues De Oliveira:** consigo.  
**Guilherme Malinski:** Pode marcar aí. Se tiver outro eu tento remanejar aqui.  
**Renato Filippelli:** isso.  
**Guilherme Malinski:** Nossa,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** que sonho essa agenda, hein? p\*\*\*\*, que sonho.  
**Natan Rodrigues De Oliveira:** É, não, pera aí, pô.  
**Guilherme Malinski:** Nossa, que sonho,  
**Natan Rodrigues De Oliveira:** Pera aí,  
**Guilherme Malinski:** hein, mano? Vou encher essa agenda aí,  
**Natan Rodrigues De Oliveira:** fique na tua.  
**Guilherme Malinski:** mano.  
**Natan Rodrigues De Oliveira:** Eu vou eu vou fazer aqui pelo pelo coiso aqui.  
**Renato Filippelli:** Ah.  
**Natan Rodrigues De Oliveira:** Tem um find time, né? Eu faço aqui com todo mundo, com a com a equipe.  
**Guilherme Malinski:** Beleza. Se não achar comigo, não tem problema,  
**Natan Rodrigues De Oliveira:** Beleza,  
**Guilherme Malinski:** tá? Mas daí eu eu entro de qualquer forma.  
**Natan Rodrigues De Oliveira:** fechou.  
**Guilherme Malinski:** Eu tento sair.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Boa.  
**Natan Rodrigues De Oliveira:** É isso.  
**Guilherme Malinski:** É isso.  
**Natan Rodrigues De Oliveira:** Valeu,  
**Guilherme Malinski:** Quer ficar aí,  
**Natan Rodrigues De Oliveira:** gente.  
**Guilherme Malinski:** Henrique? Rapidão.  
**Henrique Luiz Sousa:** Opa. Sim. Valeu,  
**Guilherme Malinski:** Boa.  
**Henrique Luiz Sousa:** gente.  
**Natan Rodrigues De Oliveira:** Vale,  
**Erika Miwa Takahama:** Valeu, pessoal.  
**Henrique Luiz Sousa:** Boa sexta.  
**Guilherme Malinski:** Valeu, galera.  
**Renata Dias Batista:** Valeu, gente.  
**Renato Filippelli:** Vai ficar gravado que vocês vão falar aí, hein? Sóz.  
   
 

### A transcrição foi encerrada após 00:15:08

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr