# ð Observações  

 abr. 24, 2026

## Gestão de Dependências - Nova Arq Auto Equity

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gabriela Macedo](mailto:gabriela.macedo@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com)

Anexos [Gestão de Dependências - Nova Arq Auto Equity](https://calendar.google.com/calendar/event?eid=MWRnNjdhbWltbGU2bzBvMDl1MTlxbW1hdHJfMjAyNjA0MjRUMTIzMDAwWiBsZW9uYXJkby5zY2lvbGFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?usp=drive_web&tab=t.onuajrum096y) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1xrIfV8iSmmqtXn6JDuD8gn8xoV9-vs38OVwqNRIB5cc/edit?usp=meet_tnfm_email) 

  
  

### Resumo

Reunião focada na finalização da Versão 1 (V1), confirmando a entrega de componentes e drivers, e identificando o ajuste de eventos como a única pendência para o fechamento.  
  
**Entregas do Componente Offers**  
O desenvolvimento do componente Offers foi concluído e garantido como 100% funcional em testes de staging. Ajustes pós-implementação estão sendo feitos, mas não são débitos técnicos específicos do Offers, pois impactam outros componentes.  
  
**Regras de CRM e Eventos**  
As regras de CRM para a V1, focadas na comunicação básica 'no customer', estão em andamento com necessidade de verificação de parâmetros. A correção da nomenclatura incorreta do evento de mídia paga, que é a principal pendência da V1, será finalizada no dia da reunião.  
  
**Drivers e Arquitetura Confirmada**  
Os 3 drivers de políticas (Delance, Collections e Renditas) foram entregues e estão sendo usados pela nova arquitetura. Uma tela inicial de visualização somente leitura (low application) para as CJ Tools foi concluída na V1, e não na V2, como se pensava inicialmente.

  
  

### Próximas etapas

  - \[Leonardo Sciola, Renan Santos, Tatiana Nogueira\] Alinhar Dependências: Alinhar todas as dependências da próxima versão, continuando o acompanhamento.
  - \[Renan Santos\] Confirmar Parâmetros: Confirmar com Aurélio os parâmetros de variáveis usadas nas comunicações para regras transacionais.
  - \[Marina Prevot\] Enviar Nome: Enviar no chat privado o nome da demanda do evento relacionado à mídia paga para acompanhamento.
  - \[Leonardo Sciola\] Criar Item Evento: Destrinchar informações e criar item de demanda de evento para acompanhamento, alinhando expectativas de data de entrega.
  - \[Renan Santos\] Corrigir Evento: Finalizar ajuste de correção da nomenclatura incorreta do evento PQ hoje.
  - \[Leonardo Sciola\] Mapear Épicos: Reestruturar rastreamento de dependências para V2, mapeando épicos específicos das áreas de Prodtec.
  - \[Marina Prevot\] Enviar Link: Enviar link da thread de discussão sobre eventos para Renan realizar o ajuste necessário.

  
  

### Detalhes

  - **Abertura e Objetivo da Reunião**: Leonardo Sciola iniciou a reunião informando que estava testando o uso de 'cloud code' para ajudar a atualizar dependências de forma mais automática, e o objetivo principal do encontro era fechar a primeira versão em produção, verificando se todas as dependências estavam concluídas. Sciola também mencionou que eles planejavam alinhar todas as dependências da próxima versão, que incluirá o portal de operações, com Renan Santos e Tatiana Nogueira, em reuniões futuras ([00:00:00](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.dmz7pgyzb69o)).
  - **Componente de Ofertas (Offers)**: O grupo discutiu a entrega de 'core components' relacionada ao componente 'offers', que tinha Tatiana Nogueira como responsável e uma data prevista de 6 de abril. Renan Santos e Nogueira confirmaram que o desenvolvimento já estava concluído, embora houvesse ajustes sendo feitos em produção ([00:02:36](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.iqm5owvd6m14)). Foi esclarecido que os ajustes não eram "bugs" nem "débito técnico" no sentido estrito, mas sim equivalentes a bugs pós-implementação ou problemas identificados que não eram específicos apenas para o componente de ofertas ([00:03:32](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.irxv3kta0ro)).
  - **Ajustes no Componente de Ofertas e Funcionalidade**: Renan Santos esclareceu que os ajustes não eram específicos do componente de ofertas, pois outros componentes apresentavam o mesmo problema, e uma correção já havia sido aplicada, faltando apenas retestar. Apesar dos ajustes em curso, o componente de ofertas em si estava funcional e havia sido garantido 100% de funcionalidade com testes em 'staging' ([00:04:21](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.g9zbba9ojks9)).
  - **Regras de CRM e Eventos Transacionais (V1)**: A equipe discutiu as réguas de CRM, notando que Yasmin estava trabalhando nisso, mas ainda não havia concluído a entrega ([00:04:21](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.g9zbba9ojks9)). Marina Prevot levantou a questão sobre a separação entre as regras transacionais para a V1 (que usam o "no customer") e as regras Braze para a V2 ([00:05:05](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.12jicnbaicai)). Renan Santos confirmou que a V2 receberia o mapeamento completo, mas a V1 precisa das regras básicas de comunicação, como aprovação de crédito e contrato gerado, e eles precisavam verificar com Yasmin os parâmetros para essas comunicações ([00:05:57](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.sderluqyfg8f)).
  - **Débito e Correção de Evento para Mídia Paga**: Marina Prevot apontou que faltava corrigir o débito do evento para mídia paga, que estava com a nomenclatura incorreta ([00:06:56](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.v2uf91lh2j0n)). A equipe discutiu a necessidade de criar um novo item para essa demanda, separada do CRM, ou renomear o item existente para "Eventos" em geral, pois se aplica a vários times e necessidades, incluindo mídia paga e transacionais para a V1, e relacionais para a V2 ([00:08:59](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.8yse4gkh6bli)). Renan Santos informou que a correção do evento de PQ (que estava com a nomenclatura incorreta) seria finalizada no mesmo dia ([00:11:10](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.w1jjigz9bbpr)).
  - **Driver de Políticas e Arquitetura**: Gustavo De Paschoa Nolasco De Castro confirmou que os três \*drivers\* de políticas (Delance, Collections e Renditas) foram desenvolvidos e entregues por volta do dia 16, e a equipe já estava utilizando-os para a nova arquitetura. Ele não se lembrava de haver qualquer impedimento relacionado a isso ([00:13:04](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.euu2rh24gwlt)).
  - **CJ Tools e Portal de Operações**: Houve uma discussão sobre o item "CJ Tools" relacionado ao portal de operações, que se acreditava estar inteiramente na V2, mas Renan Santos confirmou que uma tela inicial de visualização somente leitura (a de \*low application\*) já havia sido concluída na V1 ([00:13:04](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.euu2rh24gwlt)). Leonardo Sciola planeja melhorar a visibilidade das entregas para a V2, mapeando os épicos das áreas dentro da Prodtec para facilitar o acompanhamento ([00:13:59](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.7lh2iaw5b59q)).
  - **Ajustes Finais e Continuidade (V2)**: O único ponto de dependência em aberto para fechar a V1 é a questão dos eventos (tanto transacional quanto mídia paga) ([00:14:51](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.lr1a52oco8di)). A equipe discutiu que a dinâmica para a próxima fase será de entregas mais incrementais, e não um bloco de dependências fixo como na V1, que foi mais estrutural, mas Sciola e Renan Santos concordaram que manter a gestão do programa para a nova arquitetura ainda faz sentido para ter uma visão geral e de visibilidade das melhorias ([00:15:46](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.7fqtg91pw4d)).
  - **Testes em Produção e Coordenação**: Renan Santos informou que eles ainda estão testando um \*lead\* específico em produção e, após a validação, testarão outros CPFs para cobrir a esteira completa ([00:19:35](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.hdzxwk7eqgnm)). Eles ainda não testaram um \*lead\* do zero para garantir que tudo está correto. Renan Santos e Gustavo De Paschoa Nolasco De Castro coordenarão com o time para avisar quando os testes puderem ser refeitos, especialmente para o Thiago, que precisa de apoio inicial na criação do \*lead\* ([00:20:34](https://docs.google.com/document/d/1qJcTFNrILk_96J8aJJmpOZSpgxBPl3GESrROOsj1FZo/edit?ouid=108913238464406425154#heading=h.fpiqeu32g147)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1hn_C_CMa8bxsi0KgdT-DxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 24 de abr. de 2026

## Gestão de Dependências - Nova Arq Auto Equity - Transcrição

### 00:00:00

   
**Leonardo Sciola:** Pessoal, eu vou deixar só transcrevendo aqui porque eu tô fazendo alguns testes com cloud code nas reuniões que eu tô tô inserido e eu queria principalmente nessa de dependências depois usar o cloud para ajudar a atualizar as dependências, tudo de uma forma mais automática. Tá bom?  
**Tatiana Nogueira:** Bom dia,  
**Leonardo Sciola:** Bom dia,  
**Gustavo De Paschoa Nolasco De Castro:** Bom dia,  
**Leonardo Sciola:** Tati. Tudo bem, gente? Vamos esperar dar uns uns 9:35, umas 9:35, aí a gente pode começar, beleza? Aproveitar a gente de quem já tá aqui. Bom, gente, vamos lá. Se mais alguém entrar durante a nossa conversa, a gente vai atualizando. Eh, acho que esse eu acho que vai ser o último papo falando sobre essa primeira versão agora que tá em produção, né? É só fechar, ver se todas as dependências estão estão concluídas, se tem alguma coisa em aberto. Acredito que nas próximas aí eu vou ver com você, Renan e Tati, pra gente ver se a gente eh alinha todas as dependências dessa próxima versão da continuação, né, que vai envolver portal de operações e tudo mais pra gente começar a acompanhar também.  
   
 

### 00:02:36

   
**Leonardo Sciola:** Beleza? É só só pra gente fechar. Acho que essa aqui talvez seja até um pouquinho mais rápida. Vocês estão vendo minha tela?  
**Tatiana Nogueira:** Sì. M.  
**Leonardo Sciola:** Boa. A gente tem alguns itens aqui com com as datas que eu acredito que já passou. Eu só preciso ver se tudo concluiu certinho. Eh, então vamos vamos lá, gente. Eh, tem uma entrega aqui de core componentes relacionado a a comprar desenvolvimento do componente offers. E aí tá com você como responsável mesmo, Tati. E tava com a data de 6 de abril.  
**Tatiana Nogueira:** Esse ainda tá rolando, né, Renan?  
**Renan Santos:** Eh,  
**Tatiana Nogueira:** Tela de oferta.  
**Renan Santos:** na verdade já fechou, né?  
**Tatiana Nogueira:** Dá para pôr concluído? Não, fechou,  
**Renan Santos:** É porque é,  
**Tatiana Nogueira:** mas a gente tá fazendo ajuste,  
**Renan Santos:** mas o ajuste é mais,  
**Tatiana Nogueira:** né?  
**Renan Santos:** não sei, agora tô tendo aquela dúvida se tem uma geral aí também eh ofertas, se tem uma de orquestração, alguma coisa do tipo, seria só essa ali.  
**Leonardo Sciola:** É,  
**Tatiana Nogueira:** Esse é só do componente de oferta mesmo,  
   
 

### 00:03:32

   
**Leonardo Sciola:** eu acho.  
**Renan Santos:** É, esse tá  
**Tatiana Nogueira:** tá? É que da última vez que a gente falou não tava concluído,  
**Renan Santos:** concluído.  
**Leonardo Sciola:** Boa,  
**Tatiana Nogueira:** então dá para pôr  
**Leonardo Sciola:** boa.  
**Tatiana Nogueira:** concluído.  
**Renan Santos:** É assim, tem ajustes,  
**Leonardo Sciola:** Perfeito.  
**Renan Santos:** tá? A gente tá fazendo teste em produção, eventualmente a gente pega algum ajuste eh em algum desses itens, mas em  
**Tatiana Nogueira:** Mas aí a gente tá abrindo separado, não  
**Renan Santos:** teor  
**Leonardo Sciola:** Esses vem como bugs,  
**Tatiana Nogueira:** gira?  
**Leonardo Sciola:** alguma coisa do tipo. Ou na verdade não são bugs, né? são problemas que vocês identificaram depois  
**Tatiana Nogueira:** Débito técnico,  
**Renan Santos:** é ainda não é bug porque a gente,  
**Tatiana Nogueira:** talvez. Não sei.  
**Leonardo Sciola:** da  
**Renan Santos:** como não tá tratando em produção, né? Não tá o código em produção, não tá cliente final, a gente não trata necessariamente como bug. Ainda é um ajuste ali, mas seria o equivalente, tá? A um bug ali pós implementação.  
**Leonardo Sciola:** É porque não é um debito técnico também, porque não é uma coisa que vocês deixaram propositalmente, vocês vão resolver depois também,  
   
 

### 00:04:21

   
**Renan Santos:** Isso não,  
**Leonardo Sciola:** né?  
**Renan Santos:** acho que tá mais pro bug mesmo, tá? Aí não sei se a gente mantém a dependência aberta por conta disso ou  
**Leonardo Sciola:** Boa. E,  
**Renan Santos:** se  
**Leonardo Sciola:** e aí uma alguma dessas coisas que a gente identificou nesse componente específico, ele ele tá impedindo alguma coisa ou tá funcional? É alguma coisa mais  
**Renan Santos:** é ele não é não é do componente específico.  
**Leonardo Sciola:** simples?  
**Renan Santos:** Ah, ele a gente descobriu depois que não era só e, né? Os outros componentes também estavam com o mesmo problema. Então a gente já aplicou uma correção agora e falta retestar. É, mas é mais por isso. O componente em si, ele tá funcional. Com testing stage a gente garantiu ponta a ponta 100%  
**Leonardo Sciola:** Boa. Legal. Não.  
**Renan Santos:** funcional.  
**Leonardo Sciola:** Beleza. Eh, fechou. Aí aqui a gente tem um item de CRM. Eu não sei. Acho que o Vinícius não não não conseguiu entrar, né?  
**Tatiana Nogueira:** É, mas a régua a Yasmin tá fazendo,  
   
 

### 00:05:05

   
**Leonardo Sciola:** Não tem ninguém para  
**Tatiana Nogueira:** mas ainda não concluiu.  
**Marina Prevot:** É,  
**Leonardo Sciola:** E as regras i vão ficar para depois também.  
**Marina Prevot:** eu tô,  
**Leonardo Sciola:** Pode falar,  
**Marina Prevot:** então eu tô com uma dúvida nesse ponto, né? Porque tem uma separação aí, tem as réguas para braze que vão ficar para V2,  
**Leonardo Sciola:** mano.  
**Marina Prevot:** mas tinha sim as réguas transacionais que foram montadas para V1.  
**Tatiana Nogueira:** Isso. A transacional pelo no customer.  
**Marina Prevot:** E aí o no customer e aí o Aurélio  
**Tatiana Nogueira:** Jo.  
**Marina Prevot:** tinha comentado ali no chat que ele tava esperando eu mandar os traços, mas eu tô levantando para V2. Eu não sei o que ele precisaria para V1. Quem fez isso no fim foi a Yasmin. Eu tinha compreensão de que a gente ia mandar para V1 os eventos que ela solicitasse ali.  
**Tatiana Nogueira:** Eu tenho o mesmo entendimento,  
**Marina Prevot:** Eu só não tô com visibilidade.  
**Tatiana Nogueira:** Marina. Eu tenho o mesmo entendimento.  
**Marina Prevot:** Oi.  
**Renan Santos:** É isso mesmo, tá? A gente, eu tava para responder a mensagem lá, mas eu queria, tava procurando uma informação aqui que não achei, tá?  
   
 

### 00:05:57

   
**Marina Prevot:** Eh  
**Renan Santos:** A gente deixou para B2 o completo lá, um mapeamento completo, mas a gente vai ter regra de comunicação da B1, que são as regras mais básicas ali, aprovação de crédito, contrato gerado, esse tipo de coisa. Eh, o que eu tava procurando, daí dá para ver com o Yasmin lá também, Tati, eh, para pra esteira antiga, a gente tinha um mapeamento lá com o texto que vai pro cliente e qual que é a variável que a gente usa ali, sabe? Alguma coisa desse tipo para para esse novo também. Não sei se ela fez, se tem ou se dá para fazer. que daí a gente consegue ver quais são os parâmetros. Na antiga, por exemplo, era o primeiro nome da pessoa, first name e o valor máximo aprovado. É o único, são os únicos campos que a gente usa para essas comunicações, tá? Esse first name tô deduzindo, que tá indo de alguma forma ali o nome, ela tá conseguindo pegar e só o valor máximo que não tava. Daí o Aurélio vai mandar lá, tá?  
**Tatiana Nogueira:** Ah, tá bom. Marquei você e o Aurélio, inclusive na Fredd que ela o valor.  
**Marina Prevot:** M.  
   
 

### 00:06:56

   
**Renan Santos:** É, então ela abriu uma trad nova.  
**Tatiana Nogueira:** Se não der, ela adapta, se ela não der,  
**Renan Santos:** É.  
**Tatiana Nogueira:** ela adapta a comunicação. É isso daí. Enfim,  
**Marina Prevot:** É,  
**Tatiana Nogueira:** mas é o valor,  
**Renan Santos:** Isso.  
**Marina Prevot:** então eu não tô devendo nada nesse sentido, né,  
**Tatiana Nogueira:** que eu saiba não.  
**Marina Prevot:** da Beleza,  
**Renan Santos:** Não,  
**Marina Prevot:** puder só responder ele lá,  
**Renan Santos:** não.  
**Marina Prevot:** só para dar sua possibilidade.  
**Renan Santos:** Vou confirmar lá daí.  
**Marina Prevot:** É,  
**Renan Santos:** M.  
**Marina Prevot:** um ponto que eu não tô vendo aí só é o o débito que falta do evento pra mídia, né, que é o o PQ a gente ficou de corrigir. Ele tava com a nomenclatura errada.  
**Leonardo Sciola:** É uma outra demanda que vocês estão corrigindo aí. A gente precisa ter uma visibilidade também.  
**Marina Prevot:** Talvez seja uma coisa antiga que já concluiu. Aí vai estar faltando um evento ainda.  
**Leonardo Sciola:** H,  
**Marina Prevot:** Deixa eu ver.  
**Leonardo Sciola:** eu não sei se tá  
**Marina Prevot:** ou acabou agrupando tudo no em CRM,  
**Leonardo Sciola:** aqui.  
**Marina Prevot:** não sei.  
   
 

### 00:07:54

   
**Renan Santos:** Acho que mantém esse de regra e agrupa por hora. Eh, fica os dois na mesma.  
**Leonardo Sciola:** Acho, tá boa. Beleza.  
**Renan Santos:** Não sei,  
**Leonardo Sciola:** E a gente  
**Renan Santos:** Léo, como é que você, desculpa sótar, mas como é que você nesses cenários agora que a gente tá olhando para uma dependência que tem especificidades ali,  
**Leonardo Sciola:** conta?  
**Renan Santos:** tipo, a gente entraria no detalhe da dependência, marcaria ali o que que tá faltando, algo do tipo, ou só mantém ela aberta e a  
**Leonardo Sciola:** É, eu uma coisa que eu quero tentar fazer mais, ô Renan, é tentar ter essa comunicação dentro da própria dependência, sabe? Ter um histórico, começar a atualizar ele, ele, esse item em si, sabe? pra gente poder saber o que que tá faltando dentro desse scopo. E aí, tipo, quando a gente precisar entrar no detalhe dessa dependência específica com CRM, numa reunião, talvez para fazer um deep dive nisso, a gente olhar para o que tá faltando mais especificamente, né? A ideia dessa daqui, como a gente tem 25 minutos, é mais pra gente dar um overview geral. E aí os pontos que a gente identificar que precisam de um alinhamento mais síncrono, mais próximo, a gente entrar nesse item e especificar o que que tem ali dentro, o que que falta e principalmente nos itens que podem podem impactar aí em prazos de entrega da área e tudo  
   
 

### 00:08:59

   
**Marina Prevot:** É que é que isso não é para CRM,  
**Leonardo Sciola:** mais.  
**Marina Prevot:** entendeu? Isso é paraa mídia paga, é outro responsável, mas envolve eventos também. É que talvez a gente tenha tratado tudo dentro desse mesmo card, mas só precisa apontar isso em algum lugar, tá? Falta esse evento a gente corrigir. Yeah.  
**Leonardo Sciola:** É, depois você conseguir me mandar no no privado aqui mesmo no chat o nome desse dessa dessa dessa demanda relacionada ao evento. É, e aí eu crio ele como mais um item, pelo menos pra gente ter um highlight dele ali e a gente conseguir lembrar que ele que é é que eu não sei se esse evento ele a gente não concluoria as regras transacionais sem ele, né?  
**Marina Prevot:** Então, eh,  
**Leonardo Sciola:** ou uma coisa são coisas.  
**Marina Prevot:** separa essas coisas separadas, a gente precisa fazer eventos para muitas coisas, tá? E aí a gente agrupou tudo numa tarefa só, só que ela não deveria chamar eh réguas transacionais, ela deveria chamar eventos, entendeu? essa tarefa, porque ela serve para várias pessoas e para vários times. E aí tem fases, eh, a gente tem o que é para mídia paga, que tem que subir agora no V1, a gente tem o que é transacional, que tem que subir agora no V1, e a gente tem o que é relacional, que vai subir no V2.  
   
 

### 00:10:08

   
**Marina Prevot:** Então, teria que separar melhor essas coisas ou ou mudar o nome dessa  
**Leonardo Sciola:** Então  
**Marina Prevot:** tarefa.  
**Leonardo Sciola:** beleza.  
**Marina Prevot:** se chama eventos de uma maneira geral e não réguas translacionais de CRM.  
**Leonardo Sciola:** Não  
**Marina Prevot:** E aí vale entrar na tarefa e ver se esse histórico tá lá dentro desses eventos que a gente levantou,  
**Leonardo Sciola:** tá  
**Marina Prevot:** porque sen não é uma demanda nova, entendeu? A gente já tá trabalhando nisso, só não sei onde ela ficou aí dentro. Yeah.  
**Leonardo Sciola:** sim. É, eu acho que não tem nenhuma info aqui dentro sobre os eventos, né? Eh, mas beleza. Eu acho que faz sentido, a gente pode trocar. É porque as relacionais vão ficar para V2, né? Aqui na vez a gente tem essa mídia, a questão dessa mídia paga e qual e aí essa tem essa transacional para V1 também, né?  
**Marina Prevot:** Tem que é o que a gente tava falando que aí foi feito uma outra solução. Não tem a ver com o mapeamento que a gente tá fazendo aqui.  
**Leonardo Sciola:** Que é no Costumer aí.  
**Marina Prevot:** Para esse mapeamento aqui. Para eu solicitei só dois eventos.  
   
 

### 00:11:10

   
**Leonardo Sciola:** Tá beleza. Eu vou destrinchar isso melhor pra gente poder ter a visão. Depois eu te mando no privado, mas pra gente alinhar talvez uma data que vocês conseguem, vocês tm de expectativa para fechar isso ou se vocês dependem de alguma outra informação. S pra gente ter essa  
**Marina Prevot:** É, esse não pode subir sem, tá?  
**Leonardo Sciola:** visão,  
**Marina Prevot:** Não pode testar, fazer grandes testes em produção sem. Esse é V1 mesmo.  
**Leonardo Sciola:** tem que entregar na V1.  
**Marina Prevot:** É. M.  
**Leonardo Sciola:** Ah, boa, Renan. Negócio para customer pagamente. Boa, Ren. Perfeito. E aí, essas essas que estão estão na V1, como a gente já tá até testando V1 em produção, tem alguma expectativa ou uma de fechar esses pontos?  
**Marina Prevot:** Eh, desses do quê? Calma. Desses eventos.  
**Leonardo Sciola:** É isso da esses que tem da V1 em específico.  
**Marina Prevot:** Bora,  
**Leonardo Sciola:** Tem mais algum ponto que tem aberto para para fechar ou tipo assim para porque ele tá em aberto  
**Marina Prevot:** não é? É isso. O evento, o evento tá aberto.  
   
 

### 00:12:08

   
**Leonardo Sciola:** ainda?  
**Marina Prevot:** O evento de crédito a gente já, já validei que chegou aqui em produção. O de PQ ainda precisa chegar corrigido, que a nomenclatura tava incorreta. O Aurélio só para corrigir esse  
**Leonardo Sciola:** Tá,  
**Marina Prevot:** ponto.  
**Leonardo Sciola:** mas não tem nenhuma expectativa de quando essa correção vai est pronta, né? Ainda hoje.  
**Renan Santos:** Vai hoje, cara.  
**Marina Prevot:** A com.  
**Renan Santos:** Hoje a gente finaliza.  
**Leonardo Sciola:** Ah, beleza,  
**Renan Santos:** Eu vou falar com ele aqui.  
**Leonardo Sciola:** fechou.  
**Renan Santos:** A gente tava tava centralizando nele essa questão dos eventos, mas isso é um ajusto que a gente consegue puxar aqui também, tá? dependir dele. Vanear com ele. Se ele já não for resolver agora com o outro ajuste de regras, a gente puxa aqui time também paralela.  
**Marina Prevot:** É bem simples, é só o nome do evento mesmo. Ok.  
**Renan Santos:** Isso, né? Yeah.  
**Leonardo Sciola:** Não. Beleza. Aí tem o ponto que eu acho que já tá tudo resolvido. Não sei também não vou falar que tá, acho que tá tudo resolvido, né?  
   
 

### 00:13:04

   
**Leonardo Sciola:** Mas tem a questão do drive e é com Nolasco, né? O Eduardo não tá aqui também, mas é quanto ao drive de políticas.  
**Gustavo De Paschoa Nolasco De Castro:** Sim, a gente tinha três drivers para desenvolver. Eh, tinha o Delance Collections e e do Renditas. Eles foram desenvolvidos entregues, se eu não me engano, aqui no dia 16. E aí o time já tá utilizando ele para fazer a nova nova toda a nova arquitetura. Não me lembro de ter algum impeditivo frente a isso, tá?  
**Leonardo Sciola:** Beleza, Gustavo. Perfeito. É, aí tem um último item aqui de CJ Tools que é relacionado ao portal de operações. Eu achei que o portal de operações tinha ficado tudo para V2.  
**Renan Santos:** Não ia ter uma tela inicial com visualização só leitura,  
**Leonardo Sciola:** Não,  
**Renan Santos:** né? E já foi concluída já.  
**Leonardo Sciola:** ah,  
**Renan Santos:** Tá.  
**Leonardo Sciola:** que é essa de low application,  
**Renan Santos:** É, o time do Túlio ali começou,  
**Leonardo Sciola:** né?  
**Renan Santos:** o Aurélio finalizou lá,  
   
 

### 00:13:59

   
**Tatiana Nogueira:** É,  
**Renan Santos:** colocou mais itens e já tava  
**Tatiana Nogueira:** tem,  
**Leonardo Sciola:** Beleza,  
**Renan Santos:** pronto.  
**Tatiana Nogueira:** é,  
**Leonardo Sciola:** fechou.  
**Tatiana Nogueira:** tem que confirmar com ele porque que deixa aberto, mas até onde eu sei, tá tudo OK.  
**Renan Santos:** É que as dependências aqui a gente nem olha muito, né? A gente olha mais com junto com Léo aqui.  
**Tatiana Nogueira:** Não,  
**Leonardo Sciola:** É,  
**Tatiana Nogueira:** mas eh ele que deveria,  
**Leonardo Sciola:** é, é que eu acho que o Tú tem um,  
**Tatiana Nogueira:** o Túlio que deveria ter encerrado lá, né? Yeah.  
**Leonardo Sciola:** deve ter um épico dessa dependência do time deles que tá, que ele que ele tá trabalhando, né? Eu vou depois eu vou tentar dar uma melhorada nessa visão porque eu acho que eh funciona muito bem para eh áreas fora de Prodtec, mas as áreas dentro de PREC normalmente eles já têm seus épicos e a gente pode dar visibilidade desses épic específicos,  
**Renan Santos:** Так.  
**Leonardo Sciola:** mas eu vou tentar pra V2 tentar ver o que que é não fora de Prodtech, o que for Prodtec eu vou tentar mapear com as áreas dos épicos deles, porque aí é mais fácil de de ver se eles atualizaram ou não e entenderem o que que é entrega de core companies principalmente, que acho que é a maior maioria das entregas e o que o que são dependências.  
   
 

### 00:14:51

   
**Leonardo Sciola:** de fato com motor, Smarttex, CRM. Fechou. Eh, e aí acho que eu acho que o único ponto para fechar dependência da avião é a questão das da dos eventos, então, tanto a regra transnacional quando a mídia paga. Eh, e aí eu acho que a gente tem mais, acho que daqui duas semanas a gente tem mais uma de dependências, né? Acredito que a gente já vai estar olhando pra nova versão, né? Acho que até lá acho que a gente vai tá olhando para nova versão. Aí a gente tem, ô Renan, aquele trabalho que você fez com o Aurélio de mapear as dependências, elas estão todas listadas aqui, tá? Aí eu acho que é é entender eh agora fazer um trabalho pra gente identificar quais das áreas dessa dependência, certinho, e e alinhar com as áreas responsáveis, né, das dependências da V2 em algumas focadas em port de operação, contrato. E eu vejo que muitas daqui são, na verdade,  
**Renan Santos:** Boa.  
**Leonardo Sciola:** entregas de core components já, né? Então é o que a gente tava falando, as dependências e as entregas de fato do time  
**Renan Santos:** Boa. Acho que vale a gente alinhar para essa V2,  
   
 

### 00:15:46

   
**Leonardo Sciola:** ali.  
**Renan Santos:** Léo, porque na prática não vai ter uma V2, tá? A gente, a gente tem uma super entrega agora, a primeira que envolveu vários times, pra gente ter uma base.  
**Leonardo Sciola:** Pois melhoria  
**Renan Santos:** Daqui para, daqui pra frente,  
**Leonardo Sciola:** contínua.  
**Renan Santos:** cada time vai ter o backlogado, vai ter uma entrega V2 específica. A gente pode tratar como miles, né, de tátic ali, tipo uma data, né, quando a gente combinar com área de negócio, mas as dependências vão ser bem separadas também, tipo, a gente não vai ter uma um bloco de dependências para uma OV2.  
**Leonardo Sciola:** Perfeito.  
**Renan Santos:** Eh, ou a gente pode fazer algo parecido, mas considerando que essas entregas vão ser feitas incrementais,  
**Leonardo Sciola:** Era  
**Renan Santos:** né? Tipo, para para entregar o que está previsto para todo Q2, que seria a nossa versão dois, segundo mar, segundo coisa assim. Eh, eu eu preciso de todas essas entregas, mas elas não vão ser não vão ser entregues no final, igual a gente fez aqui, né? Acho vai ser tudo mais interessante.  
**Leonardo Sciola:** mais incremental, né? Era a primeira versão que era mudar a arquitetura,  
**Renan Santos:** Então  
   
 

### 00:16:44

   
**Leonardo Sciola:** né? Perfeito. Aí acho que vale até a gente tentar acho entender, né?  
**Renan Santos:** isso  
**Leonardo Sciola:** Eu vou ver direitinho se talvez faça sentido a gente ter de fato essa ainda essa gestão do programa, né, de nova arquitetura, porque agora tá na nova arquitetura, é mais o incremental, né,  
**Renan Santos:** é faz sentido, faz sentido ainda. Até o Gustavo pode comentar porque dá um exemplo de motores mesmo, né? Tipo, a gente tem que ver o não só backlogs aqui das squads core components,  
**Leonardo Sciola:** Tipo,  
**Renan Santos:** né? Mas a gente tem ali a parte de melhorias queem marketing vai precisar puxar, vai ter motores que às vezes vai querer melhorar alguma performance de alguma política, agrupar políticas, enfim, eh esse tipo de coisa também vai ser aquela diferença inversa, né? A gente não vai depender deles, mas talvez eles dependam de algo nosso aqui para uma melhoria que eles querem trazer.  
**Leonardo Sciola:** boa. Legal. E aí, dá pra gente dar a visibilidade ainda do todo? Não. Perfeito. Beleza, Ran.  
**Gustavo De Paschoa Nolasco De Castro:** Deixa eu só complementar, mas cara,  
**Leonardo Sciola:** Show.  
   
 

### 00:17:36

   
**Gustavo De Paschoa Nolasco De Castro:** eu ia falar justamente isso. Eh, para esse para essa segunda entrega, né, de forma mais geral, eu acho que a gente vai ter dois perfis de de demandas e de iniciativas, que são algumas, vou falar mais aqui do meu lado, iniciativas que vão depender exclusivamente aqui da gente, né, seja de otimização, sintização e etc. E tem outras que, por exemplo, vou dar o exemplo aqui da mesa de crédito, né, que hoje a gente não vai, não tem uma GRE zone, não sei como que tá atolando, o como que o GRON tá retornando à política, mas que aí vão vai ter uma dependência ali do desenvolvimento do time de tecnologia. Então acho que mesmo para essa segunda entrega a gente vai ter dois escop dois dois escopos, né? Uma parte que ela fica relacionada a a ao BA aqui da da pelo menos da minha área, o B de entregas, de melhorias e etc. E um segundo que vai ser um pouco mais estruturante que a gente dependa, tipo alguma, alguma iniciativa que para sair dependa também de outros times.  
   
 

### 00:18:34

   
**Gustavo De Paschoa Nolasco De Castro:** Isso falando mais aqui do meu lado. Então acho que mesmo vai ser bem menor, logicamente, né? Mas acho que ainda assim vai a gente vai conviver com essas duas esses dois perfis.  
**Leonardo Sciola:** Boa. Legal. É, é, acho que vai, talvez a dinâmica mude um pouco, né? Mas acho que vai ser, acho que é importante dar essa visão geral, né? E a gente pode tentar manter esses fóruns aqui pra gente olhar para essas próximas dependentes vão surgindo. Até dependência que talvez Prodtec reporte para motores ali, a gente pode ir ir usando esses fóruns. Perfeito. Beleza. Legal, gente. Acho que é acho que é acho que é isso que eu tinha para pôr puxar aqui também. Se vocês tiverem algum ponto, vocês quiserem alinhar também, eu não sei eh no sobre os testes da V1, tem a gente tem mais 3 minutos dessa agenda em específico, senão a gente pode fechar aqui que acho que hoje tem bastante reunião, né? Hoje é um dia corrido,  
   
 

### 00:19:35

   
**Marina Prevot:** Eh,  
**Leonardo Sciola:** certo?  
**Gustavo De Paschoa Nolasco De Castro:** Boa.  
**Tatiana Nogueira:** Feado.  
**Gustavo De Paschoa Nolasco De Castro:** Valeu,  
**Marina Prevot:** quando vocês quiserem entender se tem alguma coisa chegando em produção na segment,  
**Gustavo De Paschoa Nolasco De Castro:** gente.  
**Marina Prevot:** é só me falar que faltavam os status ainda que vocês iam testar. É só me avisar que eu que eu dou uma olhada para vocês.  
**Renan Santos:** Boa. Beleza. Eh, vale esperar o ajuste do Aurélio ali também, né, para a gente criar um lead novo. A ideia hoje, tá, a gente ainda tá testando um lead específico em produção para confirmar algumas projeções ali. Uma vez que a gente tiver isso convido, a gente vai testar com outros CPFs para pegar a esteira completa, né? Como esse lead a gente modificou muito, pode ter trazer alguma alguma inconsistência ou alguma coisa que como a gente aou na mão, a gente não vai pegar como erro. Eh, principalmente a parte de políticas ali, né, no começo ali até chegar na tela de oferta, a gente teve um primeiro problema ali, aplicamos as correções lá e conseguimos passar esse lead específico, só que a gente ainda não testou um lead do zero.  
   
 

### 00:20:34

   
**Renan Santos:** De novo, passando ali para ver se tá tudo certinho. Seria essa a ideia. E aí, nesse teste, Mari, dá para pegar os dois eventos, tem PQ e AC. E daí a gente tá fazendo do zero, ele vai, ele deveria rodar os  
**Marina Prevot:** Não, combinado.  
**Renan Santos:** dois.  
**Marina Prevot:** Eu tava falando dos dos eventos novos já que tinha os steps. Faltou a gente confirmar alguns steps. Isso era mais para vocês mesmo, não era nem para  
**Renan Santos:** Ah, não,  
**Marina Prevot:** mim.  
**Renan Santos:** já se chegar a normalmente se chegar um lá deveriam chegar todos.  
**Marina Prevot:** Achou.  
**Renan Santos:** Então já tá  
**Marina Prevot:** Então, beleza.  
**Renan Santos:** resolvendo aí. Ah, Gustavo, a gente tá esperando lá porque em teoria o o Thiago lá, ele que vai ter um perfil que vai conseguir avançar melhor, né? Então, tá deixando deixando dele por último ali, mas vale já deixar ele meio que combinado um horário assim para para ele conseguir participar com a gente ou não precisa fazer junto, né? Mas para avisar ele, tipo, o processinho lá, como é que ele faz para criar o lead e avançar as etapas. É relativamente intuitivo,  
**Gustavo De Paschoa Nolasco De Castro:** Tá bom.  
   
 

### 00:21:31

   
**Renan Santos:** mas é bom. Se ele nunca criou um lead ali, é legal dar um apoio no início  
**Gustavo De Paschoa Nolasco De Castro:** Beleza, ele já tá na lista lá, não sei se os meninos comentaram, mas a gente já colocou ele na lista.  
**Renan Santos:** já.  
**Gustavo De Paschoa Nolasco De Castro:** Eh, aí o o meu também a gente tem aqui no Datadog, a gente deixou uma marcação de nova arquitetura, que aí a gente acompanha mais de perto os caras da esteira nova, compartilhar com vocês também. Aí a gente tá acompanhando por lá também, mas a gente deixou a a flag ligada, tá? Porque como são os CPFs controlados, né?  
**Renan Santos:** Mari, você consegue me mandar o link da tradu para ajustar? que eu não achei  
**Marina Prevot:** Eu pego sim.  
**Renan Santos:** que  
**Marina Prevot:** Deixa eu achar aqui.  
**Gustavo De Paschoa Nolasco De Castro:** Deixa eu ten uma dúvida. Eh, tem alguma sala que vai rolar hoje?  
**Renan Santos:** ainda não.  
**Gustavo De Paschoa Nolasco De Castro:** Não. Ah, tá bom. Beleza. É que eu não tava nenhum invite, era mais para saber mesmo.  
   
 

### 00:22:24

   
**Renan Santos:** Não, não, a gente não não agrupou. Eh, a gente ainda tá com um ajuste lá que eu comentei, tá? Não é na tela de oferta. A gente achou que era tela de oferta porque ela era a primeira que apareceu. Esse ajuste era necessário para todas as telas. Era uma configuração, na verdade é de infra. A gente tava com problema de autorização precisava de um zoário, enfim, tá ali mais técnico ali. Aí agora acho que respondendo chamado aqui que você viia a chamada. Respondendo chamada agora acho que a gente vai conseguir retestar daí. Então testando de manhã, garantindo que tá funcional a tela ali, pessoal, já dá para vocês, o CPF de vocês lá, motores, ali, eh, criar de novo o lead, ver como ver se vocês conseguem passar ali, ah, para chegar até a tela de oferta. chegar na tela de oferta, em teoria consegue avançar até o Pix, né, que é a dados bancários lá. E aí, aí depende da política de Casper e contrato para avançar, né? Mas conseguindo testar essa, isso já tá legal. Aí já daria para liberar lá pra Rafa. Acho que a Rafa tá com CPF, não testou ainda.  
   
 

### 00:23:20

   
**Renan Santos:** E pro Thaago, por  
**Gustavo De Paschoa Nolasco De Castro:** Bele, fechou. Eh,  
**Renan Santos:** exemplo,  
**Gustavo De Paschoa Nolasco De Castro:** quando for, me avisa que a gente já testa aqui de novo. Eu testei ontem, não, hoje é sexta, na quarta-feira eu testei até para passar pro Silvio um lead que eu tinha já tinha criado. Não sei se tem uma validade, porque a gente viu que ele não chegou no crio.  
**Renan Santos:** ele tava tava com problema, cara.  
**Gustavo De Paschoa Nolasco De Castro:** Ah, tá bom.  
**Renan Santos:** A gente a gente tinha uma flag no código também para deixar desativado os leads de irem paraa produção. E na sexta-feira a gente abriu, ligou, né, deixou disponível, mas na a gente esqueceu de voltar.  
**Gustavo De Paschoa Nolasco De Castro:** Uhum.  
**Renan Santos:** Acho que alguém marcou lá para ficar false de novo, né, para não passar e esqueceu de voltar. Aí o que acontecia é que vocês estavam marcando nova esteira, mas mesmo mesmo nova esteira tava indo pra antiga, não tava  
**Gustavo De Paschoa Nolasco De Castro:** Ah, não, mas não era isso não.  
   
 

### 00:24:12

   
**Renan Santos:** direcionando.  
**Gustavo De Paschoa Nolasco De Castro:** Não tava nem chegando. A gente não tava gerando código de operação.  
**Renan Santos:** Ah, da política  
**Gustavo De Paschoa Nolasco De Castro:** É estranho.  
**Renan Santos:** mesmo.  
**Gustavo De Paschoa Nolasco De Castro:** É estranho que ele não é como se a gente tivesse passado pelo crio, tava pegando algum cash alguma coisa assim.  
**Renan Santos:** Aí você é  
**Gustavo De Paschoa Nolasco De Castro:** É estranho, mas beleza,  
**Renan Santos:** estranho.  
**Gustavo De Paschoa Nolasco De Castro:** a gente testa de novo aqui. Eu vou a hora que vocês ligarem, eh, me avisa que a gente testa de novo.  
**Renan Santos:** Boa. Qualquer coisa eu chamo vocês lá também pra sala. A gente faz  
**Gustavo De Paschoa Nolasco De Castro:** Boa. Beleza. Então, hoje,  
**Renan Santos:** de  
**Gustavo De Paschoa Nolasco De Castro:** hoje pro meu time é um pouco mais tranquilo porque a gente não faz deploy, né? Então, se precisar da gente, é só, a gente só faz deploy em homologação na real. Então, vocês precisarem da gente, vocês me avisem que a gente entra lá.  
**Renan Santos:** beleza.  
**Gustavo De Paschoa Nolasco De Castro:** Belê. Valeu, gente.  
**Renan Santos:** Valeu, valeu, Lo.  
**Leonardo Sciola:** Valeu,  
**Marina Prevot:** Valeu.  
**Leonardo Sciola:** pessoal. Ciao.  
**Marina Prevot:** Tchau. Co?  
   
 

### A transcrição foi encerrada após 00:25:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr