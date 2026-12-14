# ð Observações  

 mai. 27, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=azltMzVpaThzMzJyZzkycmtvNTk2djluMTZfMjAyNjA1MjdUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?usp=drive_web&tab=t.1zsqy6ke1amb) 

  
  

### Resumo

Reunião abordou melhorias em componentes de renda, orquestração de desembolsos, integrações de API e arquitetura de produtos.  
  
**Aprimoramento do componente renda**  
Necessária separação de renda fixa e variável para melhorar a experiência do usuário. Interface exibirá orientações específicas conforme a seleção de renda para garantir dados corretos.  
  
**Alinhamento arquitetural e técnico**  
Arquitetura unificada para produtos de Auto evita retrabalho e jornadas isoladas. Estrutura deve ser pensada por produto e não por subproduto para garantir consistência entre as equipes.  
  
**Automação e metas Q3**  
Implementação da assinatura automática de contratos CCB aumentará a eficiência operacional ao eliminar processos manuais. Metas de Q3 e Q4 focam na otimização do Orquestrador de Desembolso.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Guilherme Malinski, Erika Miwa Takahama\] Detalhar componentes renda: Construir em conjunto os detalhes dos componentes de renda fixa e variavel. Definir a logica de exibicao condicional baseada na ocupacao do cliente.
  - \[A equipe\] Revisar planejamento trimestral: Realizar uma reuniao de equipe para revisar o planejamento dos trimestres Q3 e Q4. Alinhar as entregas e garantir a integracao entre as unidades de negocio.
  - \[Guilherme Malinski\] Alinhar Core Components: Discutir a estrutura de componentes e requisitos de assinatura em agenda marcada com Tati na sexta feira.
  - \[Guilherme Malinski\] Refinar assinatura automatica: Organizar reuniao para refinar a implementacao da assinatura automatica de contratos apos a liberacao da tarefa pendente.
  - \[Renata Dias Batista\] Desenvolver telas assinatura: Finalizar a spike de mapeamento das telas de assinatura e sucesso.

  
  

### Detalhes

  - **Aprimoramento do componente de renda**: Guilherme Malinski e Erika Miwa Takahama discutiram a necessidade de detalhar melhor o componente de renda, separando as categorias de renda fixa e renda variável, pois a distinção atual é insuficiente para a experiência do usuário, especialmente para profissionais liberais ([00:00:00](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.5mi0oig71h9q)). Foi sugerido que, dependendo da seleção da pessoa usuária (CLT ou renda variável), a interface exiba orientações específicas ou botões de auxílio para identificar rendas adicionais, evitando erros de preenchimento e garantindo que o fluxo de formalização tenha as informações corretas ([00:02:48](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.82n0u54smily)).
  - **Planejamento de Q3 e Q4 e Orquestrador de Desembolso**: Guilherme Malinski está estruturando as metas para o terceiro e quarto trimestres, com foco no Orquestrador de Desembolso, prevendo o uso de contratos para a geração, mas com a possibilidade de solicitar o desembolso por outra via para melhorar a eficiência ([00:04:38](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.n4fg46iw3wh3)). A equipe está em processo de alinhar esses componentes com outras unidades de negócios para evitar soluções isoladas e garantir uma experiência otimizada para a pessoa cliente, com previsão de consolidar as tarefas até a primeira semana de junho ([00:05:32](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.9x25vwx7libj)).
  - **Integração de API e liberação para equipes**: Renata Dias Batista confirmou que a liberação da rota no Cong foi concluída e testada com sucesso. Guilherme Malinski instruiu que outras equipes não precisam aguardar a finalização total da nova API para se integrarem, podendo utilizar os endpoints existentes, desde que tenham ciência de que a experiência de assinatura em tela ainda está sendo desenvolvida e será migrada posteriormente ([00:06:40](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.ok8bvxuf225z)).
  - **Alinhamento da arquitetura para produtos de Auto**: Renato Filippelli e Guilherme Malinski discutiram a importância de manter uma arquitetura unificada para o produto de Auto, evitando a construção de jornadas separadas para subprodutos que possam gerar retrabalho ou inconsistências técnicas ([00:09:46](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.5yoiehebrmhn)). O consenso é que a nova estrutura deve ser reaproveitável, utilizando o mesmo backend para diferentes jornadas, para garantir que as integrações sejam consistentes entre a reestruturação, estruturação e a nova esteira de Auto ([00:11:51](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.93zakw9106wq)).
  - **Divergências na versão da API V2**: Natan Rodrigues De Oliveira, Renato Filippelli e Guilherme Malinski abordaram a complexidade envolvendo as diferentes versões da API V2 para o BSP Contracts ([00:12:52](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.8tx7fiwv9jj5)). Foi identificado que existem divergências sobre a interface da API e a necessidade de trafegar novos IDs, como Contract ID e CTC, e a equipe planeja listar detalhadamente esses requisitos em uma reunião futura para definir o que é viável a curto e longo prazo ([00:14:04](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.9tvgguvdkng9)).
  - **Sincronização com o time de Core Components**: Guilherme Malinski e Renato Filippelli discutiram a importância de alinhar com a Tati, da equipe de Core Components, para garantir que as novas funcionalidades de assinatura em tela e widgets estejam alinhadas à arquitetura do produto ([00:15:07](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.osxswrmdq5c5)). Ficou definido que a estrutura deve ser pensada por produto e não por subproduto, evitando que equipes criem soluções apartadas que precisariam de fusão no futuro ([00:15:54](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.rzrcpqkivjft)).
  - **Automação da assinatura de contratos CCB**: Guilherme Malinski apresentou a necessidade de implementar a assinatura automática de contratos CCB para casos em que clientes não quitam faturas de cartão. Atualmente, este processo é manual e depende de e-mails, o que não será sustentável à medida que o público de cartões se expande, sendo necessária a automação para garantir eficiência operacional sem a necessidade de intervenção humana ([00:16:56](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.9tiqwjua3q6z)).
  - **Priorização do Backoffice e Contratos**: Foi discutido que a atualização do Backoffice em Contracts não é uma prioridade imediata para Q2, a menos que haja tempo disponível, visto que não haverá contato direto do analista de formalização com a pessoa cliente neste fluxo ([00:18:05](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.p8fq98ta682b)). Caso a pessoa cliente não siga a esteira, haverá um retorno automático para a esteira antiga, minimizando impactos negativos ([00:19:05](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.kdme9pwvs2o6)).
  - **Gestão de Quitação (IQ) interna e externa**: Guilherme Malinski, Renato Filippelli e Erika Miwa Takahama alinharam como o IQ interno e externo será tratado na nova arquitetura ([00:20:01](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.xatlbz236dio)). O IQ interno será gerido pela equipe de reestruturação, enquanto o IQ externo envolverá a equipe de User Assets para coletar o ID do documento, que será posteriormente repassado ao sistema de pagamentos ([00:21:17](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.ays0a3xyb4jg)).
  - **Alinhamento final e próximos passos**: Guilherme Malinski confirmou a participação em agendas futuras para revisar a experiência de topup na nova esteira, com o objetivo de garantir que todas as equipes, incluindo as de reestruturação e User Assets, estejam alinhadas ([00:22:12](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.8a6vaw4o8f6)). A equipe planeja refinar os detalhes da assinatura automática de contratos em um momento oportuno, mantendo a operação fluida até o final de junho ([00:23:04](https://docs.google.com/document/d/1gKEAtkCtUMDmT-a2W3EmrMBBZZrcZxsgS65DXxZNf4k/edit?ouid=108913238464406425154#heading=h.fyithu5w20yn)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Q1PAD_72bqTw0g6rDQehDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 27 de mai. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E, Renaldo  
**Renato Filippelli:** Beleza.  
**Guilherme Malinski:** beleza?  
**Renato Filippelli:** Você tá baixo o seu. Não sei se é o meu mick.  
**Guilherme Malinski:** Ah, é o meu, certeza. Pera aí.  
**Erika Miwa Takahama:** Boa  
**Renato Filippelli:** Boa tarde,  
**Guilherme Malinski:** Melhorou?  
**Renato Filippelli:** garoto.  
**Erika Miwa Takahama:** tarde.  
**Guilherme Malinski:** É, toda vez abaixa aqui no Windows. Tem que aumentar o volume aqui. E aí, Érica? Belê, mano. Preciso marcar um tempo de novo contigo, hein? Envie a senha da.  
**Erika Miwa Takahama:** É, eu já eu vi os comentários lá no componente de renda,  
**Guilherme Malinski:** Pera. É, vou ter que te  
**Erika Miwa Takahama:** já vi que vai ter que separar,  
**Guilherme Malinski:** chamar.  
**Erika Miwa Takahama:** né? O de renda fixa está fixa e variável.  
**Guilherme Malinski:** É, é porque o que que eu falei com eles, né? Tipo, eles até me ajudaram aqui com a planilha e aí a gente teria que detalhar um pouco mais para renda variável, sabe?  
   
 

### 00:01:47

   
**Guilherme Malinski:** algumas coisas ali, por exemplo, a a gente sabe o que que é renda fixa, o que que é renda variável, a gente sabe, né, o que que é, mas às vezes o o cliente ali, o nosso vídeo bem o que que é profissional liberal, o que que compõe um profissional liberal. Então, ela falou que era legal detalhar um pouquinho mais ali. Eu peguei esses detalhes tudo, anotei aqui e aí eu te te chamo ali pra gente construir junto ali, tá? Mas aí ela ela deu vários exemplos aqui. Aí, por exemplo, o de renda fixa, normalmente ele vai colocar o olerite e uma renda extra dele lá. A gente pode detalhar isso dentro da renda fixa ali, sabe? Ele pode enviar  
**Erika Miwa Takahama:** Mas renda fixa é o eh tecnicamente ela não tem rede extra,  
**Guilherme Malinski:** CLT tem porque ele pode trabalhar de  
**Erika Miwa Takahama:** né?  
**Guilherme Malinski:** segunda a sexta como CLT normal e sábado e domingo ele faz o Uber lá para complementar renda.  
**Erika Miwa Takahama:** Tá.  
**Guilherme Malinski:** Pode  
**Erika Miwa Takahama:** É, com você falando,  
**Guilherme Malinski:** enviar.  
**Erika Miwa Takahama:** eu fiquei pensando que deveria ser sempre o que a pessoa selecionou, né?  
   
 

### 00:02:48

   
**Erika Miwa Takahama:** Então, se é SLT, a gente fala lá para ela as orientações e aí talvez colocar um botão tipo, ah, você tem uma renda extra? Aí a gente explica o que que a pessoa faz se tiver um renda extra. E aí o contrário é a mesma coisa.  
**Guilherme Malinski:** Isso,  
**Erika Miwa Takahama:** Se ela selecionarse então renda variável,  
**Guilherme Malinski:** isso  
**Erika Miwa Takahama:** ela tipo, ah, você também tem um trabalho fixo, sei lá, um botãozinho lá e a gente  
**Guilherme Malinski:** pode ser ou paraa renda fixa,  
**Erika Miwa Takahama:** explica.  
**Guilherme Malinski:** paraa renda variável, como ele já tem uma renda variável, ele pode informar n n rendas lá, entendeu? Não tem  
**Erika Miwa Takahama:** Eh, eles sabem se quando é renda variável eles acabam tendo,  
**Guilherme Malinski:** problema.  
**Erika Miwa Takahama:** tipo, quando eles colocam renda variável geralmente é errado essa informação e eles são assalariado.  
**Guilherme Malinski:** É que hoje não é assim, né? Hoje a gente não sabe. Hoje a gente não usa a profissão para exibir um componente específico.  
**Erika Miwa Takahama:** Mas mas o na hora que a gente faz  
**Guilherme Malinski:** Ele é um componente para os dois, entendeu?  
   
 

### 00:03:40

   
**Erika Miwa Takahama:** o a análise de formalização, eles acabam identificando isso, né? Lembra que tinha uma na planilha aquela pendência lá? alguma coisa, uma coisa  
**Guilherme Malinski:** Ah, não é que essa pendência é quando não pegamos, entendeu? A gente não pegou o comprovante de renda,  
**Erika Miwa Takahama:** assalariada.  
**Guilherme Malinski:** se faltou para chegar em formalização, entendeu? Eu acho que é esse caso aí. Eu perguntei pra Thaí também de formalização e ela falou que normalmente o refluxo refluxo que eles fazem sobre a renda é quando não atinge a renda, quando é uma renda que não comprova ou quando não chega a renda, a galera fecha a pasta e não chega a renda lá.  
**Erika Miwa Takahama:** Tá, pensei que era outra coisa.  
**Guilherme Malinski:** Mas você fala tipo assim, da renda variável ter lá a opção dele falar se ele tem uma renda fixel, pode ser também,  
**Erika Miwa Takahama:** É, a gente pode pensar no detalhe, mas se não fazer sentido,  
**Guilherme Malinski:** tá?  
**Erika Miwa Takahama:** talvez nem vale colocar. É que eu pensei que pode acontecer, sabe? Tipo, eu coloquei que eu sou freelancer, mas na verdade eu tenho outro trabalho aqui fixo ou tipo, eu sou aposentada, mas eu tenho frilo assim, sabe?  
   
 

### 00:04:38

   
**Guilherme Malinski:** Sim.  
**Erika Miwa Takahama:** Sei lá.  
**Guilherme Malinski:** Tá. Eu vou marcar aqui contigo mais tarde ali, então se puder aí a gente já vê,  
**Erika Miwa Takahama:** Tá bom. M. Yeah.  
**Guilherme Malinski:** tá? Marquei uma hora aqui, mas sei lá, vai que menos a gente resolve porque daí nós já tenta fazer junto ali, tá? para não ser não ficar com muita coisa para fazer sozinho. Boa. E aí, Natã Renato? Belê.  
**Natan Rodrigues De Oliveira:** E  
**Guilherme Malinski:** Boa, mano. Eu tô estruturando aqui, tá? O nosso Q3 e Q4.  
**Natan Rodrigues De Oliveira:** aí,  
**Guilherme Malinski:** Eu já comecei a ver algumas coisas. Tô marcando umas agendas aqui com a galera também de outros de outras BU. Eu sei que em Q4 aqui vai vir bastante coisa de home pra gente, pelo que eu tô vendo.  
**Henrique Luiz Sousa:** Yeah.  
**Guilherme Malinski:** Então, cai bastante aquela ideia que a gente tinha conversado da gente passar a geração de contratos por contracts, mas a gente solicitar o desembolso por outro lugar, né? Então, e a gente ter isso aqui dentro.  
   
 

### 00:05:32

   
**Guilherme Malinski:** Acho que era legal ter aqui dentro, porque se for uma solução de mercado, a gente nem sempre a solução de mercado vai ter. Eu nem sei. A SCD é nossa, né? É nossa aqui, né? É, se ela tiver outro desembolso lá, ela pode orquestrar por isso também. Mas enfim, tô só estruturando tudo aqui. Orquestrador de embulso, tá? Eu tô estruturando aqui e aí eu tô vendo umas agendas aqui com o restante da das outras BUUS para ver o que que eles esperam do nosso componente, o que que a gente pode colocar aqui a mais para melhorar a experiência. E tô construindo aqui Q3 e pretendo até o primeira semana de junho já ter até Q4 aqui bastante tarefa e aí bem alinhada aqui que a gente vai entregar, tá? Pro outro time lá tô fazendo a mesma coisa. Até falei com o Henrique ontem, eu tô montando aqui e aí depois a gente faz um team build tudo junto ali para ver se tem mais alguma coisa, alguma outra coisa que agregue bastante aqui pra gente, tá? Mas falando de Q2, que é o que tá pegando agora, a gente tá, eu coloquei que tá aqui, mas eu vou tirar por enquanto.  
   
 

### 00:06:40

   
**Guilherme Malinski:** Não sei se a gente ainda tá testando ali, né, a essa essa PI aqui que a Renata tava desenvolvendo, né, a gente não terminou ela definitivamente. Tem essa tarefinha ali que a gente tem que fazer, né, de testes em alguma coisa lá no Não é CAFCA, ela falou alguma outra coisa que a gente tem que fazer, né?  
**Renata Dias Batista:** Isso era para eh liberar a rota no Cong. A gente já fez isso, já testamos, já chegou os eventos certinhos. Eh, então já deu um erro,  
**Guilherme Malinski:** Tá  
**Renata Dias Batista:** já corrigi e aí já tá finalizando  
**Guilherme Malinski:** boa.  
**Renata Dias Batista:** já.  
**Guilherme Malinski:** Beleza. Então essa daqui que tá em andamento. Eu já falei lá na trad como que é o nome do rapaz? Felipe, eu acho, acho que é o Felipe, para que ele possa usar o nosso back end lá já, tá? Para ele esperar mais uns dois dias, que é pra gente finalizar essa PI aqui, tudo que precisar, no máximo, para que ele consiga usar já o que a gente espera que ele use, né? Porque se ele usar a versão antiga, a gente ainda vai estar cuidando da regra de negócio de todo o top ali, que é o que eles estão construindo em reestruturação e reestruturação, tá?  
   
 

### 00:07:42

   
**Guilherme Malinski:** Então, já pedi para eles tentarem esperar um pouquinho mais para já entrar nessa estrutura, usarem o nosso front end lá que a gente tem atualmente e depois eles só apontarem pro novo, que é quando a gente criar essas telas de assinatura e sucesso. Beleza? Já mandei a mensagem lá, coloquei vocês de como participantes ali, só para ver se tava certinho, mas em paralelo eu já marquei uma agenda também, tá? Marquei amanhã, só para poder alinhar um pouco melhor como que vai funcionar lá com a Amanda, o Edu reestruturação também. E aí eu coloquei vocês ali também. Acho que sou não coloquei a Renata, eu vou pôr a Renata aqui também e daí amanhã a gente só alinha com eles lá,  
**Natan Rodrigues De Oliveira:** Ô Gui,  
**Guilherme Malinski:** tudo certo?  
**Natan Rodrigues De Oliveira:** só um ponto. Eh,  
**Guilherme Malinski:** Fala aí.  
**Natan Rodrigues De Oliveira:** assim, eles eles não têm dependência da subida da Renata, não, tá? Eles podem já se integrar,  
**Guilherme Malinski:** Podem usar.  
**Natan Rodrigues De Oliveira:** eles podem já se integrar os novos end points, beleza?  
**Guilherme Malinski:** Show de bola. Então melhor ainda não,  
**Renato Filippelli:** Mas se liberar amanhã vai funcionar o edit?  
   
 

### 00:08:42

   
**Guilherme Malinski:** ainda não. O widget ele vem depois da criação das telas aqui.  
**Renato Filippelli:** Então, acho que esse é o ponto.  
**Guilherme Malinski:** M.  
**Natan Rodrigues De Oliveira:** Não, o que a gente conversou hoje mais cedo é que eles poderiam, por exemplo, usar o ID de revisão de assinatura que já tá pronto, né? Só que aí a experiência de assinatura não estaria e aí eles podem usar o nosso componente apontando lá pra rota do do componente, aquela última tela lá que aparece click sign, e-mail, SMS, essas coisas. E aí quando a gente conseguir entregar as telas de assinatura em tela, aí a gente já pode fazer a migração, porque  
**Renato Filippelli:** Hoje a nova esteira de auto equity tá usando essa estrutura que você comentou,  
**Natan Rodrigues De Oliveira:** aí  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** o o componente isso lá da PI  
**Renato Filippelli:** Mas do lado da API também.  
**Natan Rodrigues De Oliveira:** não lado da PI não. A PI a gente entregou depois, eu acho.  
**Guilherme Malinski:** Foi  
**Natan Rodrigues De Oliveira:** É,  
**Guilherme Malinski:** depois.  
**Natan Rodrigues De Oliveira:** mas aí Gui, só para só pra gente alinhar aqui, eles não precisam esperar os end points da Renata, não, tá?  
**Guilherme Malinski:** Perfeito.  
   
 

### 00:09:46

   
**Guilherme Malinski:** Maravilha. Eu nem falei isso também, então acho que eles já já sabem que não tem nenhum blocker, tá? Acho que eu deixei claro que eles podem usar lá só para não gerar nenhum tipo de dependência na mensagem lá. Mas show de bola.  
**Renato Filippelli:** Eu acho que talvez não tá claro para eles que vão precisar talvez a atuação do time deferação também que vai ter chamadas diferentes do lado da BU.  
**Guilherme Malinski:** em auto você tá falando. É, vai ter que ajustar depois,  
**Renato Filippelli:** Sim.  
**Guilherme Malinski:** mas a gente não não, eu eu vou falar, já falei com a Tati, mas ainda eles não podem chamar porque eu só quero que eles chamem essa esse novo essa nova API para coletar o benefício de ter assinatura em tela também em widgets lá. Então, se for fazer uma mudança já faz para tudo, entendeu?  
**Henrique Luiz Sousa:** Uma dúvida. Eh, se eles chamarem aquela PI que o perfil ouro lá na esteira antiga de alto tá chamando, eles não precisariam mexer. A gente não precisaria mexer em orquestração, né?  
**Renato Filippelli:** No, no, no estrutur ura nova, né? Autoe arquitetura  
   
 

### 00:10:51

   
**Henrique Luiz Sousa:** Não na estrutura nova, mas eh chamando a API ali que que a esteira antiga já tá  
**Renato Filippelli:** nova. Eles estão criando tudo na arquitetura nova,  
**Henrique Luiz Sousa:** chamando.  
**Renato Filippelli:** então a base deles é a é a forma como autoec perfil ouro tá fazendo hoje.  
**Henrique Luiz Sousa:** Ah, tá. Entendi, entendi, entendi. Então não faz sentido. Tá bom.  
**Renato Filippelli:** Então a premissa é assim, os dois vão caminhar juntos. a nova arquitetura vai chamar uma vez, uma forma só BSP Contacts. O que a gente precisa alinhar é essa passada, se eles já começam a alterar todos as integrações tanto para estruturação, reestruturação, autoecut nova esteira ou se eles continuam na que tá hoje, que é de benefícios e de autoe. É esse ponto que a gente precisa alinhar certinho as datas aí,  
**Guilherme Malinski:** Uma  
**Renato Filippelli:** que que faz mais sentido ou não.  
**Guilherme Malinski:** dúvida.  
**Renato Filippelli:** Não sei se se eu consegui atrapalhar ou ajudar  
**Guilherme Malinski:** Então, não, eu acho que ajudou, tá? Até para entender,  
**Renato Filippelli:** aqui.  
**Guilherme Malinski:** mas é só uma dúvida.  
   
 

### 00:11:51

   
**Guilherme Malinski:** Então, reestruturação e estruturação, eles estão usando a estrutura de orquestrador e lá também com evento.  
**Renato Filippelli:** Eles  
**Guilherme Malinski:** Então, eles se aproveitam, na verdade,  
**Renato Filippelli:** estão  
**Guilherme Malinski:** tudo que já tem lá pro para top, tudo que eles precisam usar eles vão reaproveitar. Inclusive a chamada para contrax é isso.  
**Renato Filippelli:** exatamente a a chamada é o mesmo back end autoe lo lance que a gente validou e a nova esteira já está rodando.  
**Guilherme Malinski:** E se eles quisessem usar uma outra esteira para contrax no orquestrador, não daria. Teria que adaptar também pra nova pra nova esteira de alta.  
**Renato Filippelli:** Sim,  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** Não dá para ter duas jornadas diferentes.  
**Renato Filippelli:** o ideal é que não, porque senão a gente tá construindo uma coisa que não é reproveitável.  
**Guilherme Malinski:** Tá, tá bom.  
**Renato Filippelli:** A premsa é que não,  
**Guilherme Malinski:** Tá,  
**Renato Filippelli:** a gente faça os dois pro uma coisa pensar em produto, não, mas em subproduto, né?  
**Guilherme Malinski:** tá,  
**Renato Filippelli:** Caminho feliz assim.  
**Guilherme Malinski:** tá.  
   
 

### 00:12:52

   
**Renato Filippelli:** Mas assim, no cenário do novo autoecut, eh, eles estão batendo na V2. É, é muita versão de EPI, né? Não, mas é que é click é uma coisa interna aqui,  
**Guilherme Malinski:** 1.9.  
**Renato Filippelli:** mas para pro cliente ele tá chamando a V2 de BSP contracts.  
**Natan Rodrigues De Oliveira:** contra  
**Renato Filippelli:** Essa V2 continua a mesma quando a gente tiver alteração aqui da 1.930 do Click.  
**Natan Rodrigues De Oliveira:** a V é que a gente  
**Renato Filippelli:** Umbard no com o contrato ali.  
**Natan Rodrigues De Oliveira:** a gente tem duas V2,  
**Guilherme Malinski:** Угу.  
**Natan Rodrigues De Oliveira:** se eu não tô enganado. E uma, a primeira V2 foi aquele tipo barra V2/ contracts que é a gente fez meio que nas pressas ali para Autoecity Nova Esteira. Só que aí a gente de acordo com os ADRs lá, né, que foram compartilhados com a gente, a gente fez um novo V2, eh, seguindo ali post/ contracts normal, que ali a gente vai começar a trafegar os contract ids, CTC. e o ID, né? Aí seria só essa mudança.  
   
 

### 00:14:04

   
**Natan Rodrigues De Oliveira:** Aí muda ali um pouco também a questão do da interface do contrato, né, de API, mas é mais para trafegar esse esse novo ID. Aí assim, se dá pra gente trafegar o novo ID pelo V2 que já tá usando, tudo bem, a gente só muda, né?  
**Renato Filippelli:** Para mim tá complexo essas divergências. Divergências não, diferenças, sabe?  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** Eu acho que é o ponto a gente tentar listar todos com eles, né, na agenda. Por favor, se você puder me incluir nessa que eu acho que eu não achei aqui pra gente ver certinho qual mé  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** Так.  
**Renato Filippelli:** curto prazo que que seria possível, a médio longo, o que que faz mais sentido também.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Renato Filippelli:** Yeah.  
**Guilherme Malinski:** Tá, então a gente vai ter que falar nela mesmo, porque provavelmente vai ter essa dependência com orquestrador e vai ser bom pra nova arquitetura, tá? Porque pra Tati conseguir usar lá na nova arquitetura a assinatura em tela, ela teria que chamar esse novo end point também. E aí o o contrato, o template do contrato também seria a responsabilidade da do produto.  
   
 

### 00:15:07

   
**Guilherme Malinski:** E aí teria que ajustar isso também, tá? Eu vou pegar eu vou pegar a agenda também de core components na sexta para falar disso lá com a Tati, tá? Só para garantir que a gente tá alinhado. Eu já falei com ela, mas precisar.  
**Renato Filippelli:** É, a gente não priorizou lá porque não tava pronto o iframe, que é o que eu tava,  
**Guilherme Malinski:** Certo.  
**Renato Filippelli:** eu tentei questionar justamente esse ponto de gente não puxar,  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** sabe?  
**Guilherme Malinski:** Certo. É, não tá pronto ainda, mas acho que isso, acho que é legal. Muito bom o seu ponto, Renato. A gente não sabia disso, cara, do orquestrador que ele tem essa dependência nas duas estruturas, porque daí se tu tiver a galera lá de reestruturação e reestruturação, vai usar dessa mesma que auto já usa. Mas eu achei estranho porque do jeito que o Felipe me perguntou,  
**Renato Filippelli:** Eu  
**Guilherme Malinski:** parecia que era uma coisa apartada. Por isso que eu fiquei muito confuso. Parecia que eles estavam construindo dele,  
**Renato Filippelli:** acho que tá caminhando para isso, mas não é o ideal.  
   
 

### 00:15:54

   
**Guilherme Malinski:** sabe?  
**Renato Filippelli:** O ideal é a gente não ter essas diferenças justamente. Acho que eles criaram dessa forma para não travar do lado deles, mas em algum momento a gente vai fazer o merge. Então a minha a minha sugestão principal aqui é a gente tentar deixar a mesma esteira por produto,  
**Guilherme Malinski:** Tá,  
**Renato Filippelli:** não por subproduto, entendeu?  
**Guilherme Malinski:** tá bom.  
**Renato Filippelli:** ao  
**Guilherme Malinski:** Tá.  
**Renato Filippelli:** máximo.  
**Guilherme Malinski:** Então, alto tem sempre uma estrutura independente do dos subprodutos ali que ele tem,  
**Renato Filippelli:** Isso.  
**Guilherme Malinski:** tá bom? Não, beleza. Amanhã a gente fala lá com o time de reestruturação, estruturação. Depois você vê se a agenda tá boa, senão você faz uma sugestão ali que eu troco, tá? Tá 4:30 amanhã.  
**Renato Filippelli:** Aceitei aqui.  
**Guilherme Malinski:** Boa. Beleza. Boa. Show. Então, seguindo disso, eh, finalizando essa essa 3.0, a gente tem a spike ali da criação da célula de assinatura e sucesso, que assim que destravar essa Renata já consegue puxar.  
   
 

### 00:16:56

   
**Guilherme Malinski:** E aí a gente vai ter também depois do mapeamento da Spike, as tarefas ali para fazer isso. Aí tem um outro que eu só tô escrevendo aqui a história já, que é da assinatura automática do contrato, tá? Isso daqui é pro cenário onde o cliente quando ele não paga uma fatura, a gente vai gerar uma CCB. p\*\*\*, eu sempre me confundo, mano. Eu tenho que ver o Miro lá que eu desenhei. Mas eu acho que é uma CCB aditivo de uma, eu não lembro agora se é uma filhote ou se é um aditivo da principal de cartão dele. Agora eu não lembro, vou ter que olhar o desenho. Mas toda vez que o cliente não quita essa fatura, a gente tem que fazer um aditivo do contrato dele que ele tem de perché e quem assina isso é acreditas. Vai ter uma pessoa responsável por essa assinatura. Eu já peguei o nome dela aqui certinho. E aí vai ser uma assinatura automática pela Clix, sem precisar de ninguém, ficar apertando o botão lá para aceitar essa esse aditivo de contrato, tá? Então aqui é hoje tá sendo manual, tá caindo tudo na caixa de e-mail lá dessa pessoa, ela tá clicando lá em um por um e assinando quando é que não teve nenhum caso ainda que a fatura não foi não foi paga, né?  
   
 

### 00:18:05

   
**Guilherme Malinski:** Mas só para trazer o contexto aqui de como que tá sendo já esse essa programação pro cartão. E aí conforme a gente tá expandindo o público, mais pessoas vão ter cartão. A gente já tem que ter isso automatizado, senão a gente não vai ter braço ali para essa assinatura manual ali. Beleza? Outro ponto, mas isso aqui já tá na backlog, já tá até mapeada a spike ali, que é do backoffice aqui que a gente tem que fazer ali a nossa partezinha de contrix. Se eu além com a tática, isso daqui provavelmente vai cair, tá? Eu deixei ele aqui ainda só por desencargo,  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** vai que a gente sobra um tempo e a gente puxa ainda em Q2, a gente consegue puxar, mas senão não tem problema. Dado que em contracts,  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** como não vai ter ação, não vai ter nenhuma tarefa que o analista de formalização possa fazer, porque ele não vai ter contato direto com o cliente, não tem impacto, porque a nossa aula encontra que seja justamente o quê? cancelar o contrato, gerar um novo, visualizar os contratos anteriores e isso não vai ter inputido um cliente pedindo para cancelar e gerar um novo.  
   
 

### 00:19:05

   
**Guilherme Malinski:** Se ele pedir para cancelar ou não seguir na esteira, vai ter um fallback paraa esteira antiga na qual ele vai seguir a esteira dele toda por lá. Então tem impacta, tá? Já falei com a Tati lá também. Belê, manos. Eu acho que é isso. E aqui em paralelo aqui o Nat tá puxando da CCB mãe aqui também de outra superfície. Isso daqui influencia, né, para débitos, pra IQ já tá quase tudo em produção ali. O Nat já tá puxando outros ajustes ali que a gente tem que fazer também, mas aqui acho que sem impedimento também para Q2, tá? E eu puxei uma outra agenda também. Vou pôr o Renato também. Renato não tá. Tô esquecendo de pro Renato. Renato é meio sumido. Eu não lembro do Renato. Foi mal Renato. Eu marquei aqui com a galera, com a Tati, o Aurélio, o Henrique. Tá. Eu coloquei o Renan. O Renan não vai vir, né? Que ele tá tá no pós-operatório lá.  
   
 

### 00:20:01

   
**Guilherme Malinski:** Cirúrgico, pós cirúrgico. Mas é para falar um pouco dessa, desse Q externo, tá? como que a nova arquitetura vai trafegar aí, se vai ser pelo orquestrador, se vai ter que passar aqui por contra, que só pra gente deixar bem alinhado, pra gente garantir que na nova arquitetura isso seja certinho aqui também, tá?  
**Renato Filippelli:** Eh, e que externo pensando no fluxo por conta do seu CB  
**Guilherme Malinski:** Não, não, não assim, mas por conta do ik interno,  
**Renato Filippelli:** mãe.  
**Guilherme Malinski:** porque hoje que que acontece quando tem um contrato de top e ele quer fazer uma reestruturação, a gente tem um IQ interno para quitar, ou seja, a operação anterior que ele tem para gerar uma nova com o valor a mais que ele quer me  
**Renato Filippelli:** Mhm.  
**Guilherme Malinski:** pedir, com novo plano de parcelas, tudo isso do título, tá? Quando ele faz isso,  
**Renato Filippelli:** Mhm.  
**Guilherme Malinski:** hoje contraxe interno. A gente já consegue identificar qual é o interno e passar isso lá pro banquinho, pro banquinho que tá o IQ interno e, por consequinte, ter um contrato só dessa operação ali após essa reestruturação.  
**Renato Filippelli:** Угуm.  
**Guilherme Malinski:** Pro IQ externo, hoje a gente não tem uma principal fonte de consulta desse dado para mandar pro banquinho, entendeu?  
   
 

### 00:21:17

   
**Guilherme Malinski:** Então a gente quer entender só como que seria a estrutura de hoje a coleta do débito, ela ficaria com o time de user assets lá que é o time do Lucas que vai construir esse componente para coletar.  
**Renato Filippelli:** Eu  
**Guilherme Malinski:** provavelmente ele vai salvar na lata lá esse doc ID de débitos, alguma coisa do tipo. E aí, só para entender com contra que se a gente pegaria esse doc ID e passaria pra banquinha ou se diretamente o orquestrador já faria alguma comunicação, é só para garantir  
**Renato Filippelli:** consigo responder isso.  
**Guilherme Malinski:** mesmo.  
**Renato Filippelli:** vai tá na LAP, novo subrecurso de débitos e ali vai ter um ID do documento.  
**Guilherme Malinski:** E aí a gente pegaria esse ID e passaria pro banquinho Q3.  
**Renato Filippelli:** Isso pensando no futuro, né, que hoje é por fora.  
**Guilherme Malinski:** É Q3.  
**Renato Filippelli:** Tá bom?  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** É isso  
**Guilherme Malinski:** E aí esse ponto é legal que você trouxe do por fora porque pra antiga esteira que tá na  
**Renato Filippelli:** mesmo.  
**Guilherme Malinski:** correria lá para incluir todo mundo em CCB banal ainda.  
**Renato Filippelli:** Isso. Beleza. É isso aí.  
**Guilherme Malinski:** Show.  
   
 

### 00:22:12

   
**Renato Filippelli:** Aí, desculpa,  
**Guilherme Malinski:** Tá bom.  
**Renato Filippelli:** eu cortei a Érica.  
**Erika Miwa Takahama:** Tranquilo. Quer terminar? Eu só ia comentari em Q interno, né, que acaba sendo o top, muito provavelmente já vai ficar com a o time da Amanda de reestruturação e topap, não sei o nome inteiro do time, e que externo vai ficar com Us andan assets,  
**Renato Filippelli:** Так.  
**Erika Miwa Takahama:** tá? Então não sei se você adicionou ela no papo que você ia marcar, mas eu acho importante ela participar. E hoje, eh, daqui a pouco, na verdade, vai rolar uma apresentação do time da Amanda para mostrar como que vai ficar a experiência de top na nova esteira. Eh, eu não sei se você tá, mas tá,  
**Guilherme Malinski:** Tô põe eu,  
**Erika Miwa Takahama:** eu posso colocar.  
**Guilherme Malinski:** por favor, Dio,  
**Erika Miwa Takahama:** É, na verdade, daqui a pouco  
**Guilherme Malinski:** inclusive, né? Tá, tá bom. Eu quero participar assim para ver como que tá. Beleza, boa. E aí, IQ interno? Tudo bem, tá?  
   
 

### 00:23:04

   
**Guilherme Malinski:** Porque eu acho que eles só vão mandar uma variável pra gente lá, que é um IC interna e a gente busca. Aí meio que eles não têm que fazer nada mesmo lá em estruturação. Eu não sabia que era o cliente que escolhia. Vocês sabiam disso que era é o cliente que escolhe se ele quer fazer uma reestruturação ou aditivo de contrato. Vocês sabiam disso? Ele que informa. Achei curioso só para Tem nada demais, mas achei engraçado. Mas a gente dá a oportunidade dele escolher, né? se ele quer uma reestruturação ou um aditivo. E aí tem até alguns problemas hoje, pelo que a Amanda me contou, às vezes ele aceita uma, acho que um aditivo, só que ele, a renda dele não, não é comportada para fazer mais um aditivo de operação e aí dá um bozinho lá, tem que reestruturar obrigatoriamente, sabe? É bem, tem esse probleminha hoje aí com rendo, então só para trazer, compartilhar aí, tem nada demais pra gente. Boa bom, galera, acho que é isso, tá? Acho que tem impedimentos aqui. A gente fecha junho assim por enquanto. Maicon tá de férias, ficou na Nat e a Renata aqui junto comigo e com o Henrique e o Renato também. Belê, vou tentar entrar nessa agenda agora 3:30 e aí qualquer coisa vocês me dão um toque ali no slide também, entendeu? Assim que eu liberar essa tarefa também da assinatura automática, eu puxo uma agendinha pra gente também,  
**Natan Rodrigues De Oliveira:** Ле.  
**Guilherme Malinski:** só para refinar como que vai ser. Beleza? Aí passo pelos detalhes dela e a gente deixa ela ali para standby para puxar depois mais parte. Bel,  
**Renato Filippelli:** No.  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** fechou. Então,  
**Natan Rodrigues De Oliveira:** Valeu,  
**Henrique Luiz Sousa:** Valeu,  
**Guilherme Malinski:** valeu galera.  
**Natan Rodrigues De Oliveira:** pessoal.  
**Henrique Luiz Sousa:** gente. Ciao. Ciao.  
**Renata Dias Batista:** Gente,  
**Guilherme Malinski:** Ho.  
   
 

### A transcrição foi encerrada após 00:25:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr