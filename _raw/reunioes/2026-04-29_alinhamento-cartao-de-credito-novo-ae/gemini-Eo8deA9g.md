# ð Observações  

 abr. 29, 2026

## Alinhamento Cartão de Crédito \<\> Novo AE

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com) [~~Sergio Orugian Scudelari Telles~~](mailto:sergio.telles@creditas.com) [~~André Nery~~](mailto:andre.nery@creditas.com)

Anexos [Alinhamento Cartão de Crédito \<\> Novo AE](https://calendar.google.com/calendar/event?eid=MTJmaWRsN2ZrYTl1aWp2MTNjbGJ1ajhuY2YgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?usp=drive_web&tab=t.u3rmvb4s2cau) 

  
  

### Resumo

Revisão da estratégia de cartões e alinhamento da infraestrutura técnica com a nova arquitetura para o Q2.  
  
**Antecipação do cronograma**  
Equipes anteciparam a feature de cartões para o Q2 visando cobertura total do perfil ouro. A mudança exige redefinição de responsabilidades técnicas.  
  
**Arquitetura e políticas**  
A implementação será via feature de empréstimo com suporte a múltiplas esteiras. Motores consultarão dados diretamente do Person e do LAP.  
  
**Padronização da CCB**  
Implementação da estrutura da CCB mãe abrange todos os clientes de Auto Equity. A estratégia visa garantir conformidade total até o final do Q2.

  
  

### Próximas etapas

  - \[Gui\] Alterar Contrato: Fazer a inclusão de cartões na parte de contratos. Garantir alteração no contrato para registrar adesão ou opt-out do cliente.
  - \[Tatiana Nogueira\] Alinhar Repasse: Alinhar data e detalhes para futura transferência de responsabilidade do componente de oferta para Miriam.
  - \[Aurelio Saraiva\] Revisar Fluxo: Realizar verificação técnica de todo o fluxo. Garantir que a referência de pessoa e ID nas estruturas esteja correta para evitar problemas nas emissões.
  - \[Aurelio Saraiva\] Registrar Opt-out: Inserir informação de opt-out do cartão no backoffice da Nova Esteira. Prover visibilidade ao CX em caso de dúvidas sobre a proposta.
  - \[Aurelio Saraiva\] Estrutura LAP: Realizar exercício para verificar necessidade de criação de estrutura adicional em LAP. Armazenar informações de cartões de forma correta e definitiva.
  - \[Tatiana Nogueira\] Verificar CCB: Confirmar com Gui se o estudo da estrutura CCB mãe está em seu radar de atividades.

  
  

### Detalhes

  - **Antecipação da Feature de Cartões e Conflito de Cronogramas**: A equipe planeja antecipar a inclusão da feature de cartões na nova arquitetura para o Q2, embora o cronograma original previsse o Q3. Essa antecipação é necessária porque o time de cartões visa que 100% do público com perfil ouro tenha acesso à oferta de cartões até o final do Q2, o que entraria em conflito com a entrega incompleta do perfil ouro na nova arquitetura no mesmo período. Para realizar a antecipação, a equipe precisa definir responsabilidades, especialmente em relação à alteração na tela de oferta e ao contrato ([00:01:06](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.vzgy4mczrxys)).
  - **Detalhamento da Implementação da Oferta de Cartões**: A alteração na tela de oferta de cartão é essencialmente de \*front-end\* e considerada simples, focada em registrar se o cliente optou por receber ou não a oferta de cartão (\*opt-in\* ou \*opt-out\*). O cartão de crédito será tratado como uma \*feature\* do empréstimo (\*prestamista\*), não sendo uma jornada de contratação separada, e o cliente não verá limite ou detalhes na tela de oferta ([00:02:22](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.sojl1dlg76v)) ([00:06:20](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.pveaqeq8sv2l)). A infraestrutura necessária já foi construída pelo time de cartão de crédito, e a feature será adotada pela \*Auto Equity\* ([00:04:57](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.tji60gyyw094)).
  - **Responsabilidade pelo Componente de Oferta (Proposal)**: Inicialmente, o componente de oferta (Proposal) havia sido temporariamente assumido pelo time de Tatiana Nogueira, mas a intenção era que ficasse com o Pricing ([00:01:06](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.vzgy4mczrxys)). Entretanto, foi esclarecido que o componente será evoluído pelo time de estruturação e reestruturação, que cuidará da parte de "Top", antes de passar para o domínio de Pricing, sendo que a transição para a Mira/Pricing só deverá ocorrer no final deste ano ou no início do próximo. O time de Tatiana Nogueira fará a inclusão de cartões com apoio do time de cartões, e o Renan Santos e o Aurelio Saraiva precisam validar as alterações técnicas ([00:03:37](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.ua794efjdzmr)) ([00:07:37](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.kbbp25puwqxw)).
  - **Requisito Crítico: Estrutura da CCB Mãe**: A Gabriela Marques destacou que a estrutura da CCB mãe (Cédula de Crédito Bancário) é o ponto mais crítico, sendo uma estratégia de adoção que deve abranger todos os clientes de \*Auto Equity\*, com ou sem cartão e independentemente do perfil ouro. A ideia é que, ao entrar na jornada, o cliente saia com uma CCB mãe e uma CCB de \*first loan\*, sendo que o cartão foi o "empurrãozinho" para iniciar a discussão e testes dessa estrutura ([00:06:20](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.pveaqeq8sv2l)). A estrutura da CCB mãe para todos os clientes também está prevista para o final do Q2 ([00:18:58](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.eflmkxda5vam)).
  - **Revisão Técnica e Suporte ao Cliente (CX)**: O Aurelio Saraiva sugeriu um \*double check\* em todo o fluxo técnico para garantir a correta informação e referência das estruturas do cartão, especialmente no que diz respeito à garantia ([00:08:47](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.mc5e9l3j9lms)). Sobre o atendimento ao cliente (CX), não foi desenvolvido um suporte interno devido à falta de tempo e braços para o lançamento, utilizando-se o \*backoffice\* da Pomelo, mas a informação de \*opt-out\* do cartão deve ser registrada no \*backoffice\* da Nova Esteira para visibilidade do CX ([00:10:00](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.14kis98aabhm)). A Ana Lucia reforçou que a régua de comunicação do cartão só ocorre após o cliente assinar o contrato ([00:26:15](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.v691g1omenn8)).
  - **Fluxo de Políticas e Elegibilidade de Cartão**: O Renan Santos e a Ana Lucia discutiram as políticas de elegibilidade de cartão. Hoje, uma política (AC) anterior à tela de oferta valida se o veículo tem até 15 anos, e, se o veículo tiver mais de 15 anos, a oferta de cartão não é mostrada na tela. Uma política de elegibilidade de cartão mais abrangente roda após a pasta completa, determinando se o cliente (perfil ouro) recebe o termo de adesão do cartão ([00:14:06](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.a5wi2m5y7og4)). Foi confirmado que o time de \*Motores\* está consultando dados diretamente do Person e do LAP (Loan Application) para essas políticas, em vez de exigir um \*payload\* gigante, conforme solicitado pelo time de Ana Lucia ([00:16:29](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.fauuu0c7d18b)).
  - **Estratégia de Rollout e Coexistência de Esteiras**: A expectativa é que até o final do Q2 (30 de junho), 100% do público de \*Auto Equity\* veja uma oferta de cartão de crédito, incluindo outros perfis de risco além do ouro ([00:17:13](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.8rfxsh83szry)) ([00:27:15](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.ndq9s11my5j)). Para alcançar esse objetivo, a \*feature\* de cartão precisará rodar simultaneamente nas esteiras antiga e nova, uma vez que a esteira nova só atingirá uma grande parcela do público mais tarde ([00:20:15](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.en1nnh6jrhme)). Essa coexistência é viável, pois o fluxo atual do cartão é simples, e as políticas na esteira nova usarão a mesma estrutura do LAP ([00:21:25](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.6lz0ilwbis3c)). O ponto mais crítico é a ampliação do público que tem acesso ao Contracts, não se restringindo apenas ao perfil ouro, o que é necessário tanto para a CCB mãe quanto para o cartão ([00:22:30](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.r1d9m57oakuj)) ([00:27:15](https://docs.google.com/document/d/1E_3fWs8Zhkqca-zujGFGXNVoDem0IV5Ec1TEo8deA9g/edit?ouid=108913238464406425154#heading=h.ndq9s11my5j)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7IvlS9VzEnJTi63kHxuhDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de abr. de 2026

## Alinhamento Cartão de Crédito \<\> Novo AE - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** Bom, a gente tava prevendo entrar com a ficha de cartão de crédito na nova arquitetura só em Q3, mas tir, mas como a gente viu que o plano de cartões é até o final. Ah, na lua entrou boa.  
**Ana Lucia:** Oi, gente, tá bom.  
**Tatiana Nogueira:** Tudo bem, vou começar de novo porque eu acabei de começar,  
**Ana Lucia:** Tá bom.  
**Tatiana Nogueira:** tá?  
**Ana Lucia:** E eu combinei com o time de cartão, que eles estão focado lá em testes e tal,  
**Tatiana Nogueira:** Ah, tá bom. É,  
**Ana Lucia:** e eu vou representar o time,  
**Tatiana Nogueira:** eu pus para gravar. Boa.  
**Ana Lucia:** tá?  
**Tatiana Nogueira:** Ela pôs para gravar. Eh, então, eh, acho que a Lu já tá mais a par, a, talvez a Mir não esteja tão a par, que a gente tava prevendo entrar com a fit de cartões em Q3, mas eh o time de cartões tá prevendo até o final de Q2 ter 100% do público com perfil ouro já na eh já com a oferta de cartões. E a gente tá prevendo perfil ouro não completo agora em Q2, então entrou em conflito. É, quer dizer, a gente tá prevendo uma parte de perfil ouro, mas a questão é, a gente não tem a feiture de cartões, então como é que cartões vai cumprir o plano deles, né, se a gente não colocar feature de cartões na nova arquitetura.  
   
 

### 00:01:06

   
**Tatiana Nogueira:** Então, a gente vai antecipar, a gente eh a gente agora em Q2, a gente vai incluir a feature de cartões na nova arquitetura, mas para isso a gente precisa eh ver quem faz o quê. E aí, de forma bem resumida, Aurélio Renan, me ajudem aqui complementando. A gente precisa alterar a tela de oferta e até onde eu sei, já existe essa tela de oferta com cartão, então não seria nada de esforço de outro mundo. E também tem uma alteração no contrato para vir ali que o cliente eh aderiu ou não o esse esse cartão em contracts. Beleza, o Gui acho que não entrou ainda aqui, mas eh já tá bem tranquilo que do lado lá de de contracts eles vão fazer a parte deles.  
**Aurelio Saraiva:** Eu  
**Tatiana Nogueira:** Só que o componente de oferta, Miriam, é um componente que nós assumimos aqui, né, temporariamente, mas que ficaria com price. É, e aí eu não sei quando que tá previsto isso para vocês assumirem esse componente de oferta, porque daí ou a gente ou faz do lado de vocês essa inclusão de cartões ou a gente faria de novo alguma coisa em parceria com vocês, né? Eh, então isso que eu queria entender. Eh, essa essa parte de cartões já ficaria com vocês? Não, enfim.  
   
 

### 00:02:22

   
**Ana Lucia:** Você falou mutada,  
**Tatiana Nogueira:** Pode falar.  
**Ana Lucia:** você fez é para eu falar. Tá, tá bom. É mímica. Eh, vamos lá, gente. A alteração na tela de oferta de cartão, ela é basicamente front end, tá? Ela é muito simples. Eh, a gente não tá fazendo uma oferta de cartão. A gente na tela de oferta fala pro cliente que ele pode receber o dinheiro dele que a gente vai aprovar no cartão e em grana. E ele tem a opção de dar o optout falar assim: "Eu não quero receber nada de cartão". Tá? Então, eh, só pra gente repassar que a experiência ficou bastante simples. Na tela de oferta é basicamente fronte e salvar se o cliente ficou no optim ou deu um opt out de cartão, porque a gente precisa trafegar isso. E depois lá no momento da gente montar o set de documentos do cliente, a gente precisa saber se ele tá com optin do cartão pra gente saber lá se a gente coloca o termo de adesão do cartão. Ele não vê nada. Ele não vê o limite, nada. Eh, é, é como quando a gente tá fechando uma questão com o nosso banco, que a gente brota lá um cartão pra gente desbloquear, vai ser mais ou menos isso, tá?  
   
 

### 00:03:37

   
**Ana Lucia:** Ah, brota lá um cartão para você desbloquear. Eh, eu só queria dar esse contexto porque assim, realmente em termos de jornada de empréstimo, tá? A ideia é que cartão de crédito ele vai ser como se fosse um prestamista. é uma feature do empréstimo que sai junto do empréstimo, né? Então não é uma jornada, nada diferente que a gente tá colocando ali. Eh, acho que esse é o primeiro ponto, que time vai executar. A gente, eu também cuido ali de pring, etc., né? Tira um chapéu outro. Eh,  
**Tatiana Nogueira:** Eh, No.  
**Ana Lucia:** eu acho que a gente não tinha previsto ainda nesse nesse momento ter puxar ali alguma coisa. O que a gente tava falando é que esse componente novo que é o proposal, né, que tá sendo criado pela por autoequity, que a gente vai evoluir para Top, etc., antes até de ser assumido por pricing, vai passar pelo time de estruturação, reestruturação, que eles que vão evoluir esse componente, etc., para depois a gente colocar no domínio. Então, eu não sei, gente, de verdade, assim, eu acho que é uma alteração bastante simples no final do dia, tá? M.  
**Gabriela Marques:** Eu deixei a Anal falar primeiro porque ela ia conseguir explicar melhor do que eu toda essa parte de integrações e quem chama o quê.  
   
 

### 00:04:57

   
**Gabriela Marques:** Mas aqui, Tati, assim, eu não acho que seja complexo. Eu acho que assim, o pior já passou, entendeu? Eu acho que toda a parte de infraestrutura e tudo mais, ela já foi construída pelo time de cartão de crédito. Então, acho que aqui vai ser mais uma conversa de auto com time de cartão e de repente com algumas áreas ali de core components, eh, para poder entender qual vai ser a responsabilidade de de cada um. Mas basicamente o cartão ele tá pronto. A gente tem obviamente e evoluções a serem feitas no produto de cartão, mas ele é uma feature de autoe equity. Então vocês vão adotar essa feature de cartão dentro da esteira de vocês. Acho que o conceito ele é ele é esse. E aí quer falar?  
**Ana Lucia:** Não, e é só para compartilhar que esse é um post que o Sérgio vem fazendo muito pra gente,  
**Gabriela Marques:** Угу.  
**Ana Lucia:** que assim, cartão é um subproduto que precisa ser adotado pelas BIOS, né? Aí,  
**Tatiana Nogueira:** Tipo,  
**Ana Lucia:** obviamente,  
**Tatiana Nogueira:** não vai existir a estrutura de cartões depois,  
**Ana Lucia:** para  
**Tatiana Nogueira:** né?  
**Ana Lucia:** existir cuidar da parte das transações do cartão e etc, mas em termos de contratação, onboarding, né, do cartão, na verdade é o onboarding do empréstimo.  
   
 

### 00:06:20

   
**Ana Lucia:** É que durante a jornada do empréstimo, o cliente pode sair com seguro prestamista, ele pode sair com cartão, ele pode sair com várias coisas,  
**Gabriela Marques:** É isso.  
**Ana Lucia:** tá? M.  
**Gabriela Marques:** Exatamente.  
**Tatiana Nogueira:** Tá.  
**Gabriela Marques:** E aí no meio de tudo isso,  
**Tatiana Nogueira:** M.  
**Gabriela Marques:** Tati, rapidinho, eu acho que tem um ponto super importante que é a estrutura de CCB mãe. Eu acho que a estrutura do CCB manha talvez seja o ponto mais crítico do que a feature do cartão de crédito, porque assim, a gente quer que todo mundo de autoequity, perfil ouro, não com cartão, sem cartão, em algum momento tenha acesso à estrutura de CCB mãe. Então, o que que tem que que acontecer? Quando o cliente entrar dentro da jornada, ele com ou sem cartão, sendo ou não perfil ouro, ele tem que sair com uma CCB mãe e uma CCB de first llowan dele. Então a gente também precisa tá preparado. Aí vai além do cartão, né? Aí é uma estratégia de adoção de um arranjo de CCBs que a gente quer que independente do cartão, todo mundo tem acesso. O cartão foi o empurrãozinho pra gente começar a falar de estrutura de CCB mãe e o primeiro público que vai testar é o público de cartão.  
   
 

### 00:07:37

   
**Gabriela Marques:** Então a gente tá tomando cuidado. Então estamos testando, estamos emitindo, vamos ver como é que vai ser sessão e tudo mais. P p pã. Mas isso também tem que ser levado em consideração. Nada adianta se a gente tiver cartão de crédito na esteira e não tiver a estrutura de CCB mãe pros outros clientes que tirarem o OPT inim do cartão.  
**Tatiana Nogueira:** Tá? Porque a gente vai precisar também ajustar o orquestrador. Daí o ponto que eu acabei nem falando é a nossa dúvida é se era pricing, que já assumia ali o componente, faria isso ou até se seria o time de cartões com com a gente apoiando. Mas então, entendi, a gente mesmo faz aqui com o apoio do time de cartões. Eh, beleza. Aí só quero ver se o Renan tem algum ponto contra isso. Mas aí em algum momento, Miranda, depois a gente tem que alinhar quando que a gente faria essa passagem de bastão, tá? Só para você ter no radar, se preparar, eh, para você ficar responsável pelo componente de oferta.  
**Ana Lucia:** E só reforçando, desculpa passar na frente, mas antes até de PR Pricing, um time que é o time de estruturação e reestruturação, que é o time que vai seguir com a parte de top, já vai assumir esse componente, as evoluções que vão precisar, tá?  
   
 

### 00:08:47

   
**Tatiana Nogueira:** Então,  
**Ana Lucia:** Então vai depois do programa estruturação,  
**Tatiana Nogueira:** então não vai passar para Mira em nenhum momento.  
**Ana Lucia:** reestruturação. Para mim, eu acho que é assim,  
**Tatiana Nogueira:** Tá bom.  
**Ana Lucia:** final desse ano, começo do ano que vem volta, sabe? Esse componente para lá.  
**Tatiana Nogueira:** Tá bom.  
**Ana Lucia:** Yeah.  
**Tatiana Nogueira:** M.  
**Renan Santos:** Sim. Yeah.  
**Aurelio Saraiva:** Eh, é, pelo que eu vi ali na estrutura, não tem muita coisa com eh que impacta mesmo, tá? Eh, tá, tem mais esse ponto no final, no começo, na verdade, só do propósito ali, marcar esse optout lá, eh, e ter que fazer isso lá no proposal, né? Eh, e talvez a gente tenha alguma mudança na na forma como a gente chama BSP contract para informar eh alguma coisa adicional. Eu acredito que não deveria precisar, tá? Mas a gente só faz um double check nisso. Eh, e eu acho que de atividade a gente só tem que repassar tecnicamente, só dar uma conferida em todo o fluxo, né? Ver se não tem, vê se tá tudo certo ali, tá? principalmente com com relação à aquele ponto ali na sobre garantia que tá chegando o personage correto, como é que o cartão recebe o qual que é o perso, qual que é o ID, né, das estruturas, né, para referenciar corretamente, não dá problema na hora de fazer as emissões, né?  
   
 

### 00:10:00

   
**Aurelio Saraiva:** Então assim, eu acho que mais é só um double check, né, que foi feito. E aí uma outra dúvida e a gente não tem nenhum tipo de atendimento relacionado a cartão ou tem alguma coisa do tipo eh dentro do Mendol foi criado alguma coisa dentro do CX, eh coisas  
**Ana Lucia:** É um backpice do próprio fornecedor.  
**Aurelio Saraiva:** assim.  
**Ana Lucia:** O que a gente combinou é que para o lançamento do cartão a gente não ia ter tempo hábil e braços para  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** fazer nenhum desenvolvimento interno. Então nesse momento, o que a gente tem é o backfice da Pomelo,  
**Aurelio Saraiva:** Угуm.  
**Ana Lucia:** tá? que é atende em linhas gerais. Eh,  
**Tatiana Nogueira:** Mas depois tem o plano para pôr no portão.  
**Ana Lucia:** depois a gente vai ter que pensar em evoluir e talvez ter coisas que o backoffice não nos atenda. Mas o cartão de crédito, gente, nesse momento eh é uma PET, é uma aposta, né?  
**Aurelio Saraiva:** Угу.  
**Ana Lucia:** Então também é um produto que a gente tá vendo como a gente acelera ele, coloca logo no ar, avalia público, adesão e etc, sem ter um custo muito alto. Então a gente tá tentando evitar coisas que nesse momento não precisa.  
   
 

### 00:11:08

   
**Ana Lucia:** Então a gente foi por essa estratégia, mas se o produto se comprovar e a coisa conseguir começar a escalar, talvez a gente volte nessa ideia, tá? M.  
**Aurelio Saraiva:** Tá legal. Eh, eu acho que talvez eh só como um item para fazer também aqui, tá? É pelo menos a gente colocar informação lá no backofice da Nova Esteira, eh, que a pessoa deu opt out no cartão, né? Porque quando a gente for mandar para CX,  
**Tatiana Nogueira:** Tem  
**Aurelio Saraiva:** né, e pode chegar alguma dúvida, pelo menos alguém tem uma visibilidade, eh,  
**Tatiana Nogueira:** concordo. M.  
**Aurelio Saraiva:** quem que é essa proposta? Essa proposta tem um cartão também vinculado a alguma coisa, tá? Não é um custo alto ali, é uma leca e só para dar visibilidade mesmo. M.  
**Renan Santos:** Boa. Eh, eu ia, acho que, acho que eu entendi agora, acho que o ponto principal era quem tinha cuidado do componente mesmo, tá? A gente já tava por dentro dessa questão que a BU tem que implementar, enfim, a integração com cartões. A gente já esperava. É mais pela nossa divisão interna mesmo, tá?  
   
 

### 00:12:06

   
**Renan Santos:** que a gente tá fazendo responsabilidade por componente, cada time é responsável por um dos componentes e a gente olha o todo, tá? Era por isso que a gente sabia. Realmente a alteração é simples, eh não é muito complexo de fazer. A parte do front é exatamente igual ao layout que tá lá, é copiar o layout pro pro fronto, então é tranquilo. Parte do back endi. Aí, Aurélio, hoje tá sendo usado na LP aquela estrutura que você falou que deveria ser temporária para gravar cartões. Talvez quando a gente integrar aqui tenha que fazer uma definitiva, tá? Eh, e aí meio que entra no que você comentou.  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** Uma vez que esteja na Lap como campo definitivo, é fácil de mostrar no backof se se teve  
**Aurelio Saraiva:** Isso é a gente tem essa essa essa estrutura temporária aí,  
**Renan Santos:** opino.  
**Aurelio Saraiva:** né? Mas eu acho que assim é é muito mais é só pra gente só fazer um exercício rápido, tá? a gente chama ali só para ver se a gente não deveria criar uma estrutura adicional em na Lap para armazenar corretamente essas informações, tá? Eh, pode ser que a gente talvez chega conclusão que é é muito prematuro ainda, né?  
   
 

### 00:13:01

   
**Aurelio Saraiva:** E deixa assim até a gente ter uma decisão, tá? É só pra gente refletir um pouco antes de se não precisa fazer nenhum ajuste de início,  
**Renan Santos:** Tá? E beleza.  
**Aurelio Saraiva:** tá?  
**Renan Santos:** Daí o restante é quase todo nosso. Uma parte fica com guia ali em contrato, então toda parte contrata com ele. O restante da integração é com a gente mesmo, tá?  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** a gente vai ter que integrar a política de cartões. Eh, isso passa pro nosso orquestrador e aí como não vai ter nada além desse optout do backoffice, acho que é só partir pro contrato. Só tô na dúvida daí para bom,  
**Aurelio Saraiva:** Tá.  
**Renan Santos:** enfim, a dúvida técnica a que não precisa tirar  
**Ana Lucia:** tem uma chamada de crítica,  
**Renan Santos:** agora.  
**Ana Lucia:** tá? Eh, antes da parte de cartão de crédito, eu vou falar hoje como tá, tá? Porque eu não sei como é que tá a esteira nova. Hoje, depois da pasta completa, a gente tá rodando uma política de elegibilidade de cartão. Tem uma política no começo da esteira que é AC. dentro da AC, ele tá validando só a idade do veículo, porque tem uma questão de que para cartão o veículo tem que ter até 15 anos e eu acho que a esteira de empréstimo de autoequity vai até 17, mas tá dentro da  
   
 

### 00:14:06

   
**Renan Santos:** Só uma dúvida sobre esse sobre esse ponto dessa primeira política na Não,  
**Ana Lucia:** C.  
**Renan Santos:** eh, muda a experiência ou só não estão a política no  
**Ana Lucia:** Não, não,  
**Renan Santos:** final.  
**Ana Lucia:** não. Eh, vamos lá. Que que tem de alterações de política? Hoje, antes da tela de oferta, tem três políticas que rodam, né? A PQ,  
**Renan Santos:** Isso.  
**Ana Lucia:** mesa e AC, certo? Dentro da política de AC, o time de motores fez uma alteração que sai um output de elegibilidade de cartão lá de dentro  
**Renan Santos:** Isso.  
**Ana Lucia:** também. Só que hoje, como nessa etapa passou poucas informações, a única coisa que a política tá validando é se o veículo tem até 15 anos, porque parece que AutoET aceita até 17, mas cartão só vai aceitar 15, tá? O outro momento que roda política, etc. Aí é uma política de cada cartão que roda depois da pasta, pasta completa, fechou, o cliente passou naquela política que cosp é o perfil ouro ou não. Aí como hoje a gente só tá trabalhando com perfil ouro, que não é ideia, ideia a gente rolar o tando em algum momento para todo mundo, mas hoje a gente depois quem sabe se o cliente é perfil ouro, roda uma política de elegibilidade de cartão, que aí o time lá de risco, tem coisas que estão alinhadas lá com o Sérgio, com o Rômulo, que é critérios de risco para cartão.  
   
 

### 00:15:23

   
**Ana Lucia:** O cliente em nenhum momento vê nada disso, tá rodando ali por baixo. Só que e isso aqui é pré-requisito para lá depois você saber se o set de documentos do cliente vai com o termo de adesão do cartão ou não. Se o cliente não tava legível a cartão nessa política, ele sai só com a CCD mãe e a filhote de fortil, né? Se ele passou na política, ele sai com CCD mãe, filhote de first low em termo de adesão do  
**Renan Santos:** Boa. Só a minha dúvida ali,  
**Ana Lucia:** cartão.  
**Renan Santos:** só complementar. Esse é o da Cas faz o que com ele? Hoje a dúvida é o seguinte,  
**Ana Lucia:** Na verdade,  
**Renan Santos:** a na tela de oferta a gente vai mostrar para todo mundo hoje ou você olha esse output para escolher aqui para quem  
**Ana Lucia:** é, é, a gente olha na tela,  
**Renan Santos:** mostrar?  
**Ana Lucia:** para usar na tela de oferta. Se, se o veículo já tem mais de 15 anos, a gente não mostra.  
**Renan Santos:** Ah, tá. Porque daí é um adicional também, tá? teria que fazer porque a política C da esteira Nova era diferente.  
**Ana Lucia:** Tá bom.  
**Aurelio Saraiva:** Tá? Eh, eh, não só a política, mas essa política final de elegibilidade, ela vai ter que ser refeita também, tá?  
   
 

### 00:16:29

   
**Aurelio Saraiva:** Eh, porque hoje eh as novas políticas, o time de motores tá consultando diretamente Person e diretamente LAP, a Alan Application, ou seja, a gente não passa mais os dados, né? Então a gente passa só o ID.  
**Ana Lucia:** Mas a gente também. E é por isso que vocês estão fazendo assim,  
**Aurelio Saraiva:** Ah,  
**Ana Lucia:** porque a gente pediu para construir a lápis.  
**Aurelio Saraiva:** ah, tá, já tá foi. Ah,  
**Ana Lucia:** É  
**Aurelio Saraiva:** tá. Então não fecha  
**Renan Santos:** Partiu, partiu.  
**Ana Lucia:** isso.  
**Renan Santos:** Não, para nós, eles falaram que não,  
**Aurelio Saraiva:** aí.  
**Renan Santos:** muito trabalho fazer driver. Daí para cartões, ele não vamos fazer driver sim.  
**Ana Lucia:** N a gente convenceu. Falei porque eles estavam pedindo um payload gigante enorme. Falei: "Gente,  
**Renan Santos:** Sim.  
**Ana Lucia:** vocês têm que enxergar a lap".  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** Aí a gente chamou o Edu. Aí o Edu ajudou a gente a criar o person lap colateral, porque lá a gente precisa de informação também de coláeral. Então agora também lá dentro do crio tem o driver de colateral,  
   
 

### 00:17:13

   
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** mas já tá assim, tá, Aurélio?  
**Aurelio Saraiva:** Ah, fechou então.  
**Gabriela Marques:** Deixa eu só aproveitar esses oito minutinhos aqui. Eu acho que vale aí, na Lu, me ajuda aqui a gente falar um pouquinho de rollout. Eh, a nossa expectativa é que até dia 30 de junho, eh, ou seja, final de de Q2, a gente consiga ter 100% do público de autoequity vendo uma oferta de cartão de crédito. E aí a gente tá falando aqui não só de público ouro, mas outros perfis de risco. E aí, Tati? Acho que o ponto aqui é aquilo que a gente falou na semana passada, é, a gente tá muito bem, todo mundo alinhado aqui, porque a gente vai ter uma galera na esteira antiga e a gente quer um percentual de 100% passando e vendo uma oferta de cartão. Só que a gente também vai ter uma galera passando na esteira nova de autoequity. Então assim, são duas esteiras que elas concorrem, né, com o mesmo público. Até o final de Q2, eu acho que o impacto da esteira nova no rollout vai ser pequeno. Pelo que a gente conversou, que a gente vai conversar, começar com perfil ouro, é um percentual pequenininho e tudo mais, mas eu acho que aqui a ideia é assim, é difícil essa esse raciocínio, né?  
   
 

### 00:18:58

   
**Gabriela Marques:** Eu acho que assim, tem duas coisas aqui, é a gente ampliar a oferta do cartão para outros perfis de risco. E aí tem também um trabalho de política aqui, não é só rollout, porque hoje a nossa política, a elegibilidade dela, ela está para perfil ouro. Então a gente também tem que fazer isso aqui do lado de cartão de crédito. E independente de com cartão ou sem cartão, é a estrutura da CCB mãe. Então ele é um rollout que ele vai acabar abarcando duas coisas, né? Ele vai ter a feature do cartão e ele vai ter o arranjo de CCBs. E em paralelo tem uma esteira nova de autoequity sendo construída, que vai ter um perfil ouro passando por ela. Deu para entender? Então assim, essas coisas eu acho que até final de Q2 elas vão coexistir.  
**Tatiana Nogueira:** Mas a estrutura de CCB mãe para todo mundo também é final de Q2.  
**Gabriela Marques:** Aham.  
**Tatiana Nogueira:** Não, só não só para cartões.  
**Gabriela Marques:** também  
**Ana Lucia:** Não,  
**Aurelio Saraiva:** Mais uma mais uma dúvida nisso aí.  
**Gabriela Marques:** é  
**Aurelio Saraiva:** Eh,  
**Ana Lucia:** isso que nem vamos falar de topar porque o Sérgio tá querendo tudo.  
**Aurelio Saraiva:** a gente prevê alguma evolução,  
**Gabriela Marques:** o que  
**Aurelio Saraiva:** tá?  
   
 

### 00:20:15

   
**Ana Lucia:** Что?  
**Aurelio Saraiva:** Eh, a gente prevê alguma evolução nessa experiência de cartão aí nesse período?  
**Gabriela Marques:** Olha,  
**Aurelio Saraiva:** Porque assim, do jeito que tá, ele ela pode continuar rodando na esteira antiga e na esteira nova ao mesmo tempo. Tô pegando pros dois, né? Porque assim, se eu quero ter 100% do clientes de Autoe passando pela eh pelo fluxo de cartão, essa é a única opção, porque a previsão é que é só eh lá para setembro que talvez a gente teria uma um  
**Ana Lucia:** Sì.  
**Gabriela Marques:** Olha,  
**Aurelio Saraiva:** share de talvez uns 80% do público passando pela pela esteira nova,  
**Ana Lucia:** Ups.  
**Aurelio Saraiva:** né? Ou não seja, não vou ter 100%,  
**Gabriela Marques:** é,  
**Aurelio Saraiva:** né?  
**Gabriela Marques:** eu deixaria a esteira do jeito, a experiência do jeito que ela tá.  
**Aurelio Saraiva:** Uhum.  
**Gabriela Marques:** Eu acho que se ela se provar funcional, eu acho que vai, eu deixaria ela dessa forma. E eu também não vejo problema se a gente tiver a oferta da feature do cartão nas duas esteiras. Eu acho que não tem problema. O que que vai acontecer? Vai chegar um momento que a esteira de autoe equity vai tá 100% pronta.  
   
 

### 00:21:25

   
**Gabriela Marques:** A gente vai ter mais gente passando aqui do que aqui. E a gente vai fazer isso aqui, ó. A gente vai desligar essa aqui e a gente vai começar a ter só todo mundo passando pela nova esteira. Enquanto isso, a eu não vejo problema da oferta ser feita pelos dois, com tanto que os dois estejam dentro da estrutura do CCB mãe, não tem diferença de documento entre os dois públicos, entendeu? Mas se isso acontecer,  
**Aurelio Saraiva:** Uhum.  
**Gabriela Marques:** eu acho que tá, eu acho que tá tudo  
**Aurelio Saraiva:** É,  
**Gabriela Marques:** bem.  
**Aurelio Saraiva:** é que olhando o fluxo atual de de cartão me parece bastante viável, tá? Porque o que muda o a complexidade tá no depois da assinatura do contrato, executar a política, né? Talvez a gente teria uma uma duplicação aqui, né? Tem as duas telas de experiência, né? Que teria que dar manutenção se tiver que mudar alguma coisa. Eu teria que ter talvez eh alguma mudança na política, talvez duas políticas ou não, né? Mas pelo que aalu falou, já tá usando a mesma estrutura de lápis, então usa a mesma mesmo padrão. Eh, me parece viável manter rodando as duas ao mesmo tempo, tá?  
   
 

### 00:22:30

   
**Aurelio Saraiva:** Para pelo menos para conseguir atingir esse público. A gente só precisa garantir que a parte de contrato tá OK.  
**Ana Lucia:** É, o que mais me preocupa aqui, Aurélio, de fato, é isso. Assim, para mim, é claro que as duas esteiras vão ter que ter cartão para 100% dos casos, porque até tudo ser rolaado. V. E aí o que me preocupa mais é que na atual,  
**Aurelio Saraiva:** Sì.  
**Ana Lucia:** pelo que eu entendi, a conexão com BSP contract só acontece pro perfil ouro e a gente vai precisar  
**Gabriela Marques:** É isso.  
**Ana Lucia:** ampliar a adesão ter contracts pro perfil não ouro dentro do  
**Gabriela Marques:** Exatamente.  
**Ana Lucia:** corpo. E eu confesso que nesse momento a gente ainda não sentou para conversar, etc, detalhadamente sobre isso, mas é onde mais eu tenho preocupações e não sei exatamente o que vai acontecer. Até pelo que o André Neri compartilhou hoje numa agenda com a gente, que eu queria confirmar se de fato, né, tá dessa forma, ele até falou que só 50% do perfil ouro está passando por PSP Contra. A gente ainda nem está com 100% do perfil ouro em BSP Compras.  
**Aurelio Saraiva:** Tá, eu acho que nesse ponto aí assim eh a limitação que tem na esteira atual é a mesma que esteira na esteira nova, tá?  
   
 

### 00:23:41

   
**Aurelio Saraiva:** Assim, se se tá aceitando só, eh, ouro lá, a gente também só consegue o ouro aqui também. Por quê?  
**Gabriela Marques:** Pronto.  
**Aurelio Saraiva:** Porque o problema ali é é fazer com que o fluxo da BSP atenda e outros e us queiram, por exemplo, eh cliente não dono, eh uma um participante extra, eh coisas assim, né? Dívidas, né? Então a esteira de BSP cont que vai ter que suportar esse esses cenários aqui. Então a limitação não tá na esteira nesse caso aqui, tá? A limitação tá na pós assinatura do contrato e ali  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** que a gente vai ter que acelerar,  
**Renan Santos:** Não sei se é,  
**Aurelio Saraiva:** tá?  
**Renan Santos:** não sei se bem foi bem a ideia do Aurélio. Talvez nem vale a pena vocês fazerem integração para esteira atual cor tudo mais, né, pros novas perfis. Uma vez que você já tenha cartões na nova atendendo o perfil ouro, eh você vai estar limitado ao nosso percentual, né? A gente vai ter um percentual mais baixo do que a este antigo, obviamente, por um período maior, né? Então, talvez atrase um pouquinho a adoção de cartões, mas você teria muito menos  
   
 

### 00:24:36

   
**Ana Lucia:** É,  
**Aurelio Saraiva:** É,  
**Ana Lucia:** mas o ponto é que a ideia é que todo mundo,  
**Aurelio Saraiva:** mas é se libera, se libera um,  
**Renan Santos:** atrabalho,  
**Aurelio Saraiva:** libera os dois.  
**Ana Lucia:** eh, na verdade é, a gente não vai oferecer cartão só para perfil ouro. Nós estamos começando com perfil ouro até final de junho.  
**Renan Santos:** certo?  
**Ana Lucia:** Todos os clientes de Auto equit, se passarem na política de eligibilidade, eles têm que sair com cartão de pelo menos R$ 300,  
**Renan Santos:** Ah,  
**Ana Lucia:** entendeu?  
**Renan Santos:** mas a  
**Ana Lucia:** Existe até esse limite que o pessoal colocou. Então,  
**Renan Santos:** mudança  
**Ana Lucia:** por exemplo, se a gente aprovar R$ 5.000 para alguém e a pessoa falar: "Vou pegar R$ 5.000", ela pega R$ 5.000 E a gente dá R$ 300 de limite num cartão para ela.  
**Renan Santos:** boa. Mas a mudança então não vai ser no core, né? Vocês não precisam mexer em mais nada de integração com core ali. Seria só o cont passar a aceitar ali,  
**Ana Lucia:** M.  
**Renan Santos:** né? Integração com cont.  
**Aurelio Saraiva:** É, é só contra e o cor tem que fazer o rollout, né?  
   
 

### 00:25:21

   
**Aurelio Saraiva:** O cor tá tá ele tá filtrando lá quem, qual é o tipo de cliente que eu mando para BSP,  
**Renan Santos:** Entendi.  
**Aurelio Saraiva:** qual é o tipo de cliente que eu mando para contract ali. Então eles têm que controlar esse rollout ali. Eh, eventualmente não é só controlar o rollout, tá? Talvez el eh eles tenham que mandar algumas configurações acionais, coisas assim, mas deveria ser um ajuste eh pequeno. Mas assim, o esforço grande tá em no time de contract, né, com BSP, tá? O esforço tá ali. Ou seja, liberando para liberando um usate, por exemplo, clientes não donos, isso vai liberar tanto para nova quanto para antiga. Então é  
**Renan Santos:** Eh, já deu tempo aqui, mas eu queria aproveitar para tirar duas dúvidas que eu acho que vão ser rápidas, tá?  
**Aurelio Saraiva:** indiferente.  
**Renan Santos:** Aquela questão dos campos PEP e naturalidade que a pessoa tem que formar, isso foi pra frente na atual, na atual ou não?  
**Ana Lucia:** Gente,  
**Renan Santos:** Não precisou?  
**Ana Lucia:** tá pegando da  
**Gabriela Marques:** mesma  
**Renan Santos:** Boa, então não precisa adicionar.  
**Gabriela Marques:** coisa.  
**Ana Lucia:** política.  
**Renan Santos:** E tem régua de comunicação específica para cartões.  
   
 

### 00:26:15

   
**Renan Santos:** A pessoa recebe algo específico?  
**Gabriela Marques:** Uhum. Tem,  
**Ana Lucia:** Sim.  
**Gabriela Marques:** tem, mas a gente tem um tildo de cruzar melhor a régua de cartão com a regra de auto equity,  
**Renan Santos:** Вот  
**Gabriela Marques:** porque tem coisas que são comuns e não deveriam ter comunicações separadas, mas o cliente recebe uma regra de comunicação sim, só de cartão. Tem ações que são específicas do  
**Aurelio Saraiva:** Tá.  
**Ana Lucia:** Mas eu acho que recebes, mas eu acho que a régua de comunicação de aut,  
**Gabriela Marques:** cartão.  
**Ana Lucia:** se eu não tiver enganado, posso estar perdendo alguma coisa aqui.  
**Aurelio Saraiva:** Eh,  
**Ana Lucia:** Só acontece depois que o cliente assina o contrato, porque até ele assinar o contrato, a gente não fala de nada de cartão para ele.  
**Renan Santos:** Não, tranquilo.  
**Gabriela Marques:** Mhm.  
**Renan Santos:** É mais para saber porque a a as régua que a gente tá criando para cena nova é separada da antiga. Então, se for implementar cartões, tem que implementar uma régua adicional ali.  
**Aurelio Saraiva:** é separado.  
**Renan Santos:** Mais preço.  
**Aurelio Saraiva:** É outra estrutura de eventos para ser emitido,  
**Gabriela Marques:** Hum.  
**Aurelio Saraiva:** tá?  
**Gabriela Marques:** Então, só pra gente fazer um um recap aqui, eh, a gente vai ter cartão na esteira nova em Q2, né?  
   
 

### 00:27:15

   
**Gabriela Marques:** Então, esse alinhamento já foi feito. Aí eu acho que é mais uma questão vocês aí, Tati, Renan, com o Time e Aurélio também para entender no dia a dia como vai ser e quem vai fazer o que e quando a gente vai entregar.  
**Tatiana Nogueira:** É, somos nós e a esc do Gui,  
**Gabriela Marques:** E acho que tá bom.  
**Tatiana Nogueira:** tá?  
**Gabriela Marques:** E acho que aí tem dois pontos aqui. O primeiro é contrato mãe. Esses clientes com ou sem cartão, eles precisam estar dentro da estrutura de CCB mãe. Segunda coisa, tem que ampliar o público que tem acesso a contracts, não só perfil ouro, mas outros perfis de risco pra gente conseguir emitir essas CCBs mães. Então eu acho que isso tá dentro da entrega de CCB mãe. E o outro ponto é que muito provavelmente nós vamos ter duas esteas rodando e as duas com cartão pra gente conseguir atingir 100% do público novo de autoe equity com acesso a feature do cartão.  
**Tatiana Nogueira:** Isso.  
**Gabriela Marques:** E aí isso até final de junho,  
**Tatiana Nogueira:** Só queria atrasar isso. E aí,  
**Gabriela Marques:** né?  
**Tatiana Nogueira:** como a gente já vai começar o desenvolvimento do fluxo de fallback para estera atual, então eh e ele cai de novo na tela de oferta. Então, eh, para quem não der certo na esteira nova, ele vai e vamos supor que ele não seja depois não seja perfil ouro, que a gente entre com novos perfis, ele vai cair para esteira atual e ele vai poder ter a oferta também.  
   
 

### 00:28:39

   
**Tatiana Nogueira:** Então, deixa eu pensar melhor aqui. Ah, a gente vai colocar a oferta, ele vai ver.  
**Aurelio Saraiva:** É, tem que ter que revisar só,  
**Tatiana Nogueira:** É, não é, acho que não vai ter problema não. Eu tava preocupada de algum perfil, não vê na atual. Ah, é isso mesmo.  
**Aurelio Saraiva:** Mais  
**Tatiana Nogueira:** Se ele é isso mesmo, lembrei, gente. Se ele não for perfil ouro, eh, a gente vai jogar ele paraa esteira atual. Então, ele vai receber a oferta de cartões. Aí, conforme a gente for expandindo o público, a gente já vai ter a oferta de cartões também. Então, a gente não vai ficar com público sem receber a oferta de cartões pela nova arquitetura, entendeu?  
**Ana Lucia:** Como é que vocês sabem qual que é o perfil ouro hoje?  
**Tatiana Nogueira:** Porque  
**Ana Lucia:** Se o perfil ouro rola na no fechamento da pasta.  
**Tatiana Nogueira:** a gente faz um préfiltro para que tipo,  
**Ana Lucia:** Ah, tá. Ok.  
**Tatiana Nogueira:** ah, não tem que não tem eh com base no que ele informou, tá? Então,  
**Aurelio Saraiva:** É a probabilidade.  
**Tatiana Nogueira:** ah, a probabilidade,  
**Aurelio Saraiva:** A gente tem um filtro que aumenta a probabilidade dele  
   
 

### 00:29:31

   
**Tatiana Nogueira:** obrigada, aumenta a probabilidade, mas realmente a gente não tem 100% de certeza que ele é perfil ouro, não.  
**Aurelio Saraiva:** ser.  
**Ana Lucia:** Entendi.  
**Tatiana Nogueira:** A gente tem altas probabilidades,  
**Ana Lucia:** Tá bom. E aí, se vocês tiverem mais dúvida,  
**Tatiana Nogueira:** mas tá bom.  
**Ana Lucia:** algumas questões, Aurélio, pode me chamar. E também a gente tem ali o Sérgio e o André N pode ajudar no detalhe,  
**Tatiana Nogueira:** É, a gente vai precisar de ajuda,  
**Aurelio Saraiva:** Não, tranquilo.  
**Ana Lucia:** tá bom?  
**Aurelio Saraiva:** Eu tô no canal também de cartões lá. Qualquer coisa eu eu dou um ping no  
**Tatiana Nogueira:** tá? Eu só vou ver com o Gu se tava no radar dele estudar CCB mãe,  
**Aurelio Saraiva:** time.  
**Tatiana Nogueira:** porque é ele, né, Aurélio? Acho que fica.  
**Aurelio Saraiva:** Eh, sim. Eh, assim, o maior gargalo tá ali, tá? Eh,  
**Tatiana Nogueira:** Tá bom,  
**Aurelio Saraiva:** em qualquer em qualquer uma das  
**Ana Lucia:** É assim,  
**Aurelio Saraiva:** esteiras.  
**Tatiana Nogueira:** tá bom,  
**Ana Lucia:** o lance da CCB mãe a gente já colocou lá, tá?  
**Tatiana Nogueira:** né?  
**Ana Lucia:** Já  
**Tatiana Nogueira:** deve saber. Tá  
**Aurelio Saraiva:** É, mas não é a CCB mãe que é o o talvez o gargalo aí,  
**Ana Lucia:** tá  
**Tatiana Nogueira:** bom.  
**Aurelio Saraiva:** tá? O gargalo aí é atender IQ, atender não dono, atender uma série de outras questões aí.  
**Ana Lucia:** atender o perfil não ouro.  
**Aurelio Saraiva:** Não,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** ouro,  
**Tatiana Nogueira:** Yeah.  
**Tatiana's Fathom Notetaker:** M.  
**Ana Lucia:** É porque o lance de CCB mãe a gente já tem lá cadastrado,  
**Aurelio Saraiva:** né?  
**Ana Lucia:** tá? Completos, tudo certinho. Beleza.  
**Aurelio Saraiva:** Tá bom.  
**Ana Lucia:** Valeu, gente. Obrigada. Até tchau.  
**Aurelio Saraiva:** Tchau. Tchau,  
**Ana Lucia:** Chap.  
**Tatiana Nogueira:** Obrigada,  
**Aurelio Saraiva:** gente.  
**Ana Lucia:** Yeah.  
**Tatiana Nogueira:** falou. Yeah.  
   
 

### A transcrição foi encerrada após 00:30:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr