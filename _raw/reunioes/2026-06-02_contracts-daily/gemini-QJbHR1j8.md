# ð Observações  

 jun. 2, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MDJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?usp=drive_web&tab=t.8s0cvnwmrwi0) 

  
  

### Resumo

Reunião de alinhamento sobre integrações, melhorias no fluxo de assinaturas e desafios estruturais de contratos.  
  
**Status integrações e WhatsApp**  
Novas integrações BSP Contract V2 aguardam revisão final. O grupo validou o uso nativo da funcionalidade de WhatsApp da ClickSign para assinaturas.  
  
**Desafios em múltiplos contratos**  
Decidiu-se manter o fluxo atual de contratos enquanto se avalia a necessidade de múltiplos contratos por LAP. O tema será priorizado em alinhamento futuro.  
  
**Experiência de assinatura**  
Discutiu-se a expansão dos widgets de assinatura para outras unidades de negócio. A viabilidade técnica aguarda orientações sobre a compatibilidade da arquitetura.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Verificar WhatsApp: Perguntar para Iana sobre o custo adicional e a viabilidade de habilitar o canal do WhatsApp para envio de assinaturas.
  - \[Renata Dias Batista\] Enviar Regras: Localizar e enviar a tabela de regras do canal de WhatsApp para Guilherme.
  - \[Natan Rodrigues De Oliveira\] Criar Card: Criar um card no board para mapear a necessidade de múltiplos contratos por LAP.
  - \[Guilherme Malinski\] Alinhar Cenários: Validar com André a urgência e os casos de uso para a implementação de múltiplos contratos por LAP.
  - \[Guilherme Malinski\] Compartilhar Detalhes: Enviar para Aurélio os detalhes do cenário da Malu sobre a integração da assinatura em tela.

  
  

### Detalhes

  - **Status das integrações BSP Contract**: Natan Rodrigues De Oliveira e Renato Filippelli confirmam que as novas integrações estão sendo chamadas de "BSP Contract V2". Natan Rodrigues De Oliveira menciona que as alterações solicitadas por Renato Filippelli foram realizadas por Claudinho, mas aguardam revisão final antes de prosseguir com as próximas etapas ([00:00:00](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.wuuaxu5oxcfw)).
  - **Implementação do canal WhatsApp para assinaturas**: Natan Rodrigues De Oliveira questiona a disponibilidade do canal WhatsApp para envio de assinaturas, com Guilherme Malinski prevendo a disponibilidade para o terceiro trimestre (Q3) ([00:03:31](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.57amrrnb5zs3)). Guilherme Malinski inicialmente sugere o uso da ferramenta Iris, mas Renata Dias Batista esclarece que a ClickSign possui funcionalidade própria de WhatsApp, dispensando o uso da infraestrutura interna da Iris ([00:04:24](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.26nqod4vcs6m)). O grupo concorda que esta funcionalidade facilita o processo, e Guilherme Malinski se compromete a verificar com Iana a existência de custos adicionais ou restrições contratuais para habilitar o canal ([00:05:17](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.srxkodmdsd0z)). Guilherme Malinski ressalta a relevância desta implementação para o fluxo do "garantidor", que frequentemente necessita assinar via WhatsApp ([00:07:08](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.loke6vcmdt8o)).
  - **Atualização do quadro de tarefas**: Renata Dias Batista e Natan Rodrigues De Oliveira organizam o quadro de tarefas, removendo filtros desnecessários e agrupando por épicos. Eles revisam o status de implementações específicas, incluindo o guia de integração para a tela de experiência de assinatura, que Natan Rodrigues De Oliveira já está desenvolvendo e que deve ser movido para a etapa de revisão de código ([00:07:08](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.loke6vcmdt8o)).
  - **Desenvolvimento e testes de eventos de assinatura**: Renata Dias Batista relata progresso na implementação do frame da ClickSign e ajustes em migrações, com suporte de Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira destaca desafios em testes de validação no ambiente de homologação, especificamente devido à falta de recebimento do evento de "wait signature", impossibilitando a finalização dos testes ([00:08:29](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.hqm8owmv3p1i)). Natan Rodrigues De Oliveira confirma que já está trabalhando em Pull Requests para os eventos no Kafka e para o serviço de contratos, visando emitir esses eventos via CFC ([00:09:50](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.gvh2ta667w2r)).
  - **Desafio de múltiplos contratos por LAP**: Henrique Luiz Sousa levanta uma preocupação baseada em uma thread aberta por André sobre a necessidade de ter mais de um contrato por LAP para novos perfis, a fim de evitar bloqueios no time de formalização ([00:09:50](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.gvh2ta667w2r)). Natan Rodrigues De Oliveira esclarece que o sistema atual opera com um mapeamento um para um e discute a ausência de mecanismos de fallback para os novos perfis, ao contrário da esteira antiga ([00:11:22](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.28eji4ix8r5d)). Renato Filippelli questiona se a limitação é estrutural ou apenas uma validação da API, e o grupo concorda que o tema requer revisão técnica urgente para evitar quebra de contrato para usuários atuais ([00:13:51](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.67kyh2xefvw9)).
  - **Estratégia de correção para múltiplos contratos**: Guilherme Malinski sugere a possibilidade de implementar a edição de contratos já gerados como alternativa à criação de múltiplos contratos para a mesma LAP, visando resolver casos em que o cliente precisa alterar condições antes da assinatura. Natan Rodrigues De Oliveira argumenta que, embora a edição seja uma opção, o cancelamento e a criação de um novo contrato simplificam o histórico de auditoria e evitam confusões, especialmente quando o documento já foi enviado ao cliente ([00:17:34](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.r6uee2jk023c)). Ficou decidido que a equipe manterá o fluxo atual enquanto Guilherme Malinski e Henrique Luiz Sousa alinham os cenários de negócio com André, com o compromisso de tratar o assunto de forma prioritária em uma agenda de alinhamento ([00:19:43](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.bn0cvz14rkbd)).
  - **Integração da experiência de assinatura com outras unidades de negócio**: Guilherme Malinski levanta a necessidade de disponibilizar a experiência de assinatura em tela (widgets) para outras unidades de negócio, visando substituir o envio por e-mail ([00:21:35](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.da30v4l599b9)) ([00:24:03](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.ye5oe1jtrj7y)). Renato Filippelli e Henrique Luiz Sousa explicam que existem dificuldades técnicas, pois a nova arquitetura (CJ web e widgets) exige uma estrutura específica que não é compatível com o formato de outras unidades ([00:22:41](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.se5adouxknv6)) ([00:26:16](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.a6vp1pjm4i15)). Guilherme Malinski reforça que o ganho de eficiência seria alto para estas áreas, e o grupo discute alternativas, como a criação de uma estrutura leve no CJ web ou o compartilhamento de componentes, aguardando orientações técnicas de Aurélio e Mateus Alcoba para definir a estratégia de viabilidade ([00:25:01](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.rmcqj1pdix0p)) ([00:27:10](https://docs.google.com/document/d/1Txd34rwMq67-iu-xurN2KB3NwNvXe7jAGK8QJbHR1j8/edit?ouid=108913238464406425154#heading=h.5kge1dkj9lql)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=F2MtL6AG3C_g2NFIcYezDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 2 de jun. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** E Renato  
**Renato Filippelli:** ب  
**Natan Rodrigues De Oliveira:** beleza?  
**Renato Filippelli:** A gente tá chamando a nova a nova as novas integrações de BSP Contract como V2.  
**Natan Rodrigues De Oliveira:** Sim, tudo. Putz, tirou sim, tudo V2. Inclusive,  
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** eu eu pedi pro Claudinho aqui fazer as alterações que você comentou. Ele já fez lá, só que eu ainda não revisei,  
**Renato Filippelli:** Mhm.  
**Natan Rodrigues De Oliveira:** tá? Por isso que eu não avisei. Ah, Renata precisou de um per ali. Aí eu fiquei focado a manhã toda nisso. Depois que eu revisar o D um  
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** toque.  
**Renato Filippelli:** Так.  
**Natan Rodrigues De Oliveira:** Ter algumas coisinhas também.  
**Guilherme Malinski:** E aí, galera, beleza? Bom  
**Natan Rodrigues De Oliveira:** Opa. E aí, Gui? Ô,  
**Guilherme Malinski:** dia.  
**Natan Rodrigues De Oliveira:** eu tava pensando em te perguntar uma coisa,  
**Renato Filippelli:** Ка.  
**Natan Rodrigues De Oliveira:** mano.  
   
 

### 00:03:31

   
**Natan Rodrigues De Oliveira:** Eh, você sabe, você sabe se a gente vai se a gente vai habilitar o canal WhatsApp para envio de assinatura?  
**Guilherme Malinski:** Q3.  
**Natan Rodrigues De Oliveira:** Que triste.  
**Guilherme Malinski:** Vamos.  
**Natan Rodrigues De Oliveira:** Tá.  
**Guilherme Malinski:** Por quê? Te perguntaram alguma coisa?  
**Natan Rodrigues De Oliveira:** Não, não, só para saber mesmo  
**Guilherme Malinski:** Aí, só para entender,  
**Natan Rodrigues De Oliveira:** aqui.  
**Guilherme Malinski:** seria do nosso lado, né? A gente teria que usar íris lá para poder fazer o disparo tudo, né?  
**Natan Rodrigues De Oliveira:** Ah,  
**Guilherme Malinski:** O canal de WhatsApp.  
**Natan Rodrigues De Oliveira:** tem esse negócio da Iris ainda não. O que eu tinha,  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** o que eu tinha pensado era o WhatsApp via ClickSign,  
**Guilherme Malinski:** não pode ser. Será?  
**Natan Rodrigues De Oliveira:** perdão.  
**Guilherme Malinski:** Não pode ser isso daí pela da click mesmo. É, é uma é um próprio negócio que eles têm lá para WhatsApp.  
**Natan Rodrigues De Oliveira:** Ah, então ele ele eles têm, só que eu não sei se o nosso contrato permite,  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** Uhum.  
   
 

### 00:04:24

   
**Natan Rodrigues De Oliveira:** Tem que ver isso.  
**Guilherme Malinski:** Eu posso perguntar lá pra Iana também?  
**Renata Dias Batista:** Okay.  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** Pergunto para ela.  
**Natan Rodrigues De Oliveira:** mas tem tem esse negócio da Iris que documentou mesmo, né?  
**Guilherme Malinski:** É, ela é o mecanismo que faz o disparo, mas se se a Clips já fizer o disparo no WhatsApp lá para eles, a gente não precisa se preocupar com isso, entendeu?  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renata Dias Batista:** Eh M.  
**Guilherme Malinski:** Seria caso a gente tivesse o domínio do link e a gente precisasse enviar até o WhatsApp do  
**Renata Dias Batista:** M.  
**Guilherme Malinski:** cliente.  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** Aí a gente cria criaria o mecanismo lá com a Iris.  
**Natan Rodrigues De Oliveira:** Iris é serviço interno. Acreditas.  
**Guilherme Malinski:** é de mercado, mas é,  
**Renato Filippelli:** Isso é não é uma é uma arquitetura interna.  
**Guilherme Malinski:** a gente  
**Natan Rodrigues De Oliveira:** Ah, é, entendi.  
**Guilherme Malinski:** usa  
**Renato Filippelli:** Mas eu não eu não sei o quantoir está disponível. Tem hermes no meio, acho que Mas enfim, é communication.  
**Renata Dias Batista:** para receber o link de assinatura pelo WhatsApp. Perdão, eu peguei a conversa no meio.  
   
 

### 00:05:17

   
**Guilherme Malinski:** isso para mandar pro cliente.  
**Renata Dias Batista:** Eh, tá para só igual o SMS, a gente consegue enviar, mas aí abre para para assinar e tudo no navegador, certo? Isso já funciona agora na sua próxima versão com WhatsApp. Então, se você quiser colocar o canalzinho WhatsApp, ele já envia pro seu WhatsApp.  
**Guilherme Malinski:** sem configurar nada com a Iris lá.  
**Renata Dias Batista:** Não, porque aí é só da Click direto lá dentro.  
**Natan Rodrigues De Oliveira:** Isso diferente.  
**Renata Dias Batista:** interno. E aí, então, essa opção eu coloquei porque já tava listada, né? Eu só não coloquei os eventos paraa gente mostrar que leu e tudo mais, mas eh dá para fazer, então já tá meio caminho d'água. Só mesmo habilitar as outras partes.  
**Guilherme Malinski:** Pô, legal. Então  
**Natan Rodrigues De Oliveira:** Então, eh eh tecnicamente funciona.  
**Guilherme Malinski:** vamos,  
**Natan Rodrigues De Oliveira:** Só a gente só precisa ver como é que tá o nosso contrato, porque eu não sei se o WhatsApp é uma coisa  
**Guilherme Malinski:** eu dou uma perguntada pra Iana aqui.  
**Natan Rodrigues De Oliveira:** mais  
**Guilherme Malinski:** Tranquilão. Pergunto para ela para ver se tem algum custo adicional. Colocar o canal do WhatsApp também.  
   
 

### 00:06:18

   
**Natan Rodrigues De Oliveira:** de boa.  
**Guilherme Malinski:** Vou perguntar.  
**Natan Rodrigues De Oliveira:** Era só uma pergunta a mais  
**Guilherme Malinski:** É, mas é bom,  
**Natan Rodrigues De Oliveira:** ali.  
**Guilherme Malinski:** viu? É até bom a gente saber disso agora que a Renato comentou,  
**Natan Rodrigues De Oliveira:** Total,  
**Guilherme Malinski:** porque daí a gente não precisa usar nada da íris,  
**Natan Rodrigues De Oliveira:** total.  
**Guilherme Malinski:** né? Porque era só se a gente fosse fazer o disparo do nosso lado. Mas se a própria cli já,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** pô, facilita muito mesmo.  
**Natan Rodrigues De Oliveira:** Sì.  
**Guilherme Malinski:** Não demorou. Eu vou perguntar pra Iana aqui só para ter certeza que senão a gente já adianta alguma coisa aqui.  
**Renata Dias Batista:** Eh, existe uma tabelinha de de regra aqui.  
**Natan Rodrigues De Oliveira:** Bora.  
**Renata Dias Batista:** Eu vou achar aqui onde que eu que eu salvei ela e aí eu te  
**Guilherme Malinski:** Beleza, obrigado, viu? Pode mandar,  
**Renata Dias Batista:** mando.  
**Guilherme Malinski:** por favor.  
**Natan Rodrigues De Oliveira:** Boa. Você você manda a tela aí hoje, ô Renato.  
**Renata Dias Batista:** Uhum.  
   
 

### 00:07:08

   
**Renata Dias Batista:** Sim.  
**Guilherme Malinski:** É que o só para dar o contexto rapidão, é que pro WhatsApp vai ser importante, principalmente lá pro garantidor, tá ligado? Que como ele não tem acesso à experiência do do solicitante de do crédito, ele vai ter que assinar de algum lugar. E aí, normalmente a galera envia no WhatsApp do garantidor lá também, né? Sei como que é hoje lá, mas enfim, a gente vê depois.  
**Natan Rodrigues De Oliveira:** Vou  
**Guilherme Malinski:** Não.  
**Natan Rodrigues De Oliveira:** entender.  
**Renata Dias Batista:** Acho que só tem eu aqui. Que que tá diferente esse filtro?  
**Natan Rodrigues De Oliveira:** Eh, acho, acho que tu pode remover os filtros ali e aí lá do outro lado agrupar por  
**Renata Dias Batista:** Agora ficou então eh pequenas evoluções.  
**Natan Rodrigues De Oliveira:** épico.  
**Renata Dias Batista:** Eh tem o Kill e só mesmo, que é o guia, né, que que Natão ficou de fazer ou depois eu posso fazer também. Então esse não começou, né?  
**Natan Rodrigues De Oliveira:** Não, assim, eu eu já tô fazendo, eu até esqueci desse card. Pode colocar subir meu nome aí. Aí depois a gente cria um cardio para fazer um guia paraa integração da tela de experiência assinatura ali.  
   
 

### 00:08:29

   
**Renata Dias Batista:** Hum.  
**Natan Rodrigues De Oliveira:** E aí pode mover para code review ali mais ou menos porque já já tá sendo revisado pelo pessoal.  
**Renata Dias Batista:** É que eu acho que eu eu já dei uma lida, eu acho. Mas enfim. Eh, aqui para implementar o o frame da Clickim, eh, eu fiz ali uma baguncinha ali com a Migration, que eu falei que é baguncinha, Natã falou que é bagunçona e aí ele tá aqui me ajudando a a corrigir pra gente poder eh liberar essa nessa parte aqui eh da criação das telas. Eu consegui colocar o projeto para rodar na minha máquina. Eh, o Cloud já fez eh uma avaliação ali inicial, um script e aí é só eu mesmo eh liberar de cima para eu poder dar uma olhada e conversar ali com Natã pra gente revisar o que que é para fazer. Mas essa aqui já tá em andamento também. Eh, complex e os outros segmentos. Em stage validation tem update nos documentos e assinados na plataforma de docs com  
**Natan Rodrigues De Oliveira:** Bom, isso daí eu tô só esperando os ajustes ali do SGM para fazer os testes,  
**Renata Dias Batista:** Natã.  
**Natan Rodrigues De Oliveira:** porque a gente não tá recebendo o evento de weits signature, aí não consigo ass, quer dizer, eu consigo assinar, mas não daria certo,  
   
 

### 00:09:50

   
**Renata Dias Batista:** Угу.  
**Natan Rodrigues De Oliveira:** né? Eh, ali em tem esses dois caras já estão implementados. O último ali eu já tô abrindo PRs, tá? Tanto nos eventos ali do CAFCA para depois criar o tópico e também eu vou abrir o PR já já pro contracts pra gente começar a emitir esses eventos via CFC, tá? O ajuste fluxo aditivo eu ainda preciso revisar inteiramente, beleza?  
**Renata Dias Batista:** Beleza. Esse aqui é não tem nada aqui do bord. E aí bo mais alguma coisa? Uma tarefa que não tá aqui?  
**Guilherme Malinski:** Acho que não. Eu tenho, eu vou passar uma tarefa hoje mais tarde. Eu vou marcar uma agenda aqui para vocês. Ou senão eu deixo para amanhã na plan que já tem o nosso horário reservado, que é da assinatura do contrato, tá? Po is fala aí, Henrique.  
**Henrique Luiz Sousa:** E aí, gente, bom dia.  
**Guilherme Malinski:** Bom  
**Henrique Luiz Sousa:** Eh, eu vi uma, eu tava acompanhando a trad aqui que o André abriu, onde eles cancelaram o contrato e depois tentaram criar outro,  
**Guilherme Malinski:** dia,  
**Henrique Luiz Sousa:** né? E aí vi a resposta do Natã que um para que é um para um com a LAAP e vi a resposta do André que ele fala que para novos perfis eh pode ser necessário ter mais de um contrato na Lap, né, para não travar o time de formalização.  
   
 

### 00:11:22

   
**Henrique Luiz Sousa:** E aí esse ponto me preocupou um pouquinho. Acho que a gente precisa, não sei se já se o Nat já tinha visão disso, se vocês já t visão desse ponto, mas acho que a gente vai precisar olhar para ele também, né? Eu vou  
**Guilherme Malinski:** Pode repetir, por favor.  
**Henrique Luiz Sousa:** vou compartilhar com você a trada, mas eh o André fala na trad lá que precisa ter mais de um contrato por lap, né? Porque no no flux no no ha rollout dos novos perfis aí eu tô imaginando que ele tá  
**Renato Filippelli:** M.  
**Henrique Luiz Sousa:** pensando no no que ele mapeou lá de do dos perfis que eles estão trabalhando, né? Mas eh o time de formalização deve ter alguma necessidade de cancelar e criar um novo contrato. Fala aí, Natã.  
**Natan Rodrigues De Oliveira:** Não. Boa. Eh, isso aí, ô, ô, Henrique, era um ponto que a gente entrou em discussão, né, como é que ficaria esse mapeamento de lápis para contrato.  
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** Hoje tá um para um. Eh, mas eu achei que isso viria um pouco mais no futuro. Eh, porque eu eu tava eu tava na minha cabeça que os novos perfis entrariam pela esteira antiga, né?  
   
 

### 00:12:42

   
**Natan Rodrigues De Oliveira:** Então eles eles ainda se aproveitariam daquele fallback que existe hoje para autoequity ST antiga, que é se dá câncer de aqui em contesam pro banquinho. Eh, você sabe disso, Gui? Se se esse fallback vai existir paraos outros perfícies, pelo menos para Q2.  
**Guilherme Malinski:** Mano, eu tô pensando aqui, cara. Não sei, viu? ver lá com com a Tati  
**Renato Filippelli:** Mas esa eh, o que o André comentou é da esteira perfil ouro  
**Guilherme Malinski:** é antiga aqui,  
**Renato Filippelli:** antiga.  
**Henrique Luiz Sousa:** O comentário dele é sobre novos perfis.  
**Guilherme Malinski:** mas é da esteira antiga aqui.  
**Henrique Luiz Sousa:** Boa. É.  
**Renato Filippelli:** Então, o fallo que não não se enquadra nisso, né? Ou tem fallback lá também?  
**Guilherme Malinski:** Não, na esteira antiga não. Mas eu acho que o Nato perguntou da esteira nova se vai ter alguma coisa, entendeu?  
**Natan Rodrigues De Oliveira:** Não, não foi, foi estant mesmo,  
**Guilherme Malinski:** Foi da antiga mesmo? Ah, não, da antiga não vai ter.  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** Não tem qual backback.  
   
 

### 00:13:51

   
**Natan Rodrigues De Oliveira:** Não vai ter fallback.  
**Guilherme Malinski:** Não pode, não pode gerar o contrato fora de contract daí, né? antiga, mais tem que ser todo mundo passando por  
**Natan Rodrigues De Oliveira:** Ah, tá. É, então acho que se torna um tema mais urgente,  
**Guilherme Malinski:** compras.  
**Natan Rodrigues De Oliveira:** né?  
**Renato Filippelli:** Mas hoje essa limitação É validação só do lado da API ou é estrutural? e relacionamento de de banco  
**Natan Rodrigues De Oliveira:** Não, relacionamento não é porque a gente usa mongo,  
**Renato Filippelli:** ali.  
**Natan Rodrigues De Oliveira:** então tá de boa. Tem a questão da validação que é o mais claro. Agora eu tô pensando se existe alguma outra, algum outro  
**Renato Filippelli:** Eu lembro disso, mas não é consignado que acho que a B chamava mais de uma vez e foi uma trava para  
**Natan Rodrigues De Oliveira:** ponto  
**Renato Filippelli:** não duplicar contrato, sabe?  
**Natan Rodrigues De Oliveira:** não duplicar contrato. Pode crer. Não, mas eh assim, se for se for só is, eu posso rever, tá? Se fosse só isso, beleza, porque o fluxo do consignato tá apartado do novo fluxo de alta, então daria para manter mais ou menos os dois,  
   
 

### 00:15:00

   
**Henrique Luiz Sousa:** Hum.  
**Renato Filippelli:** E o que eu acho é  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** Vai ter que revisar as APIs também, né, de get ali do de contrato.  
**Renato Filippelli:** K.  
**Henrique Luiz Sousa:** Não sei se a gente tem get por lap, por exemplo.  
**Natan Rodrigues De Oliveira:** Tem get por external ID,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** aí retornaria lista, né?  
**Henrique Luiz Sousa:** é. Ou retornaria a lista ou a gente vai ter que ter que bolar uma estratégia, né? Precisa retornaria o eh retornando lista, a gente quebra o contrato de quem tá consumindo já.  
**Natan Rodrigues De Oliveira:** É, é que eu acho que não tem ninguém com meu, mas é sim,  
**Henrique Luiz Sousa:** Ah, boa.  
**Natan Rodrigues De Oliveira:** de fato.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Mas eu posso rever, eu posso rever.  
**Henrique Luiz Sousa:** Tá boa.  
**Natan Rodrigues De Oliveira:** Verdade. Quebra o contrato, né?  
**Renato Filippelli:** Porque em teoria, como se ele cancelou o contrato,  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** que foi o que aconteceu,  
**Natan Rodrigues De Oliveira:** Aham.  
**Renato Filippelli:** essa trava de lap não nesse cenário não não teria mais de uma LAP pro mesmo contrato, né, que ele foi cancelado.  
   
 

### 00:15:46

   
**Henrique Luiz Sousa:** Ja.  
**Renato Filippelli:** Aí nesse passo pelo menos,  
**Natan Rodrigues De Oliveira:** É.  
**Renato Filippelli:** acho que tem um ajuste para fazer, né? Aí entender com com o André quais são os cenários de ter mais de de um contrato pós antes, depois. Aí não sei se o pessoal pensa em ofertar cartão com uma lap específica lá na frente. Pode ser isso. E não é na sequência, né?  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** Não é não é na BU. Eles podem entrar em contato por fora e ofertar um cartão também. Acho que é essa a ideia do do cartão.  
**Natan Rodrigues De Oliveira:** Entendi. Eh,  
**Renato Filippelli:** Ка.  
**Natan Rodrigues De Oliveira:** mas acho acho que eu vou precisar revisar, pessoal. Acho que não vai ser uma coisa tão simples  
**Guilherme Malinski:** É. Aí,  
**Natan Rodrigues De Oliveira:** não.  
**Guilherme Malinski:** ô Natã, só para lembrar aqui, só para eu friscar a memória. Eu lembro que a gente já falou disso, esse cenário ele acontece porque hoje a gente só consegue gerar um um mesmo número de contrato para uma mesma lap. É isso, né?  
   
 

### 00:16:40

   
**Natan Rodrigues De Oliveira:** Isso. Mas foi foi uma definição interna,  
**Guilherme Malinski:** Tá.  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** Tá. Você sabe por que a gente tomou essa decisão no passado? Aí não consigo  
**Natan Rodrigues De Oliveira:** É muito por conta do histórico que o Renato comentou. A gente eh historicamente a gente sempre cria um contrato atrelado a um  
**Guilherme Malinski:** nada.  
**Natan Rodrigues De Oliveira:** único external ID. A gente só manteve, sabe? Não teve tanto debate, tá?  
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** É, acho que eu vou ter que revisar, pessoal. Mas aí, Gui, eu só preciso só preciso de tua junta para ver o quão urgente isso é,  
**Guilherme Malinski:** Tá, eu vou entender ali com o André,  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** mas pelo que eu tô vendo, cara, ele vai ser junto dentro desse da CCB mãe que a gente tem que entregar até junho para poder seguir a esteira lá de eh de incluir todo mundo nessa CCB mãe  
**Natan Rodrigues De Oliveira:** De alto, né? Outro prej.  
**Guilherme Malinski:** aí, porque é mais por isso, sabe? Mas aí, ô Natão, uma dúvida, tá?  
   
 

### 00:17:34

   
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** Hum.  
**Guilherme Malinski:** Será que será que não faz mais sentido a gente pensar em implementar aquela opção de editar um contrato já gerado? do que eu pensar em ter mais de um contrato paraa mesma LP, porque o o cenário que acontece em alto é o contrato foi gerado, o cliente quer trocar alguma condição, quer colocar outra garantia e não aquela que já foi gerado o contrato antes dele assinar, ele quer trocar alguma coisa do contrato. Por isso que é cancelado e gerado um novo com outras informações, sabe? Eh, é mais para trocar informação ali, trocar quantas vezes ele quer seguir, se ele quer pedir mais um pouco, que a nossa esteira ali de alta antiga é meio crítica, a galera tende a deixar muito para depois para ver se é aquilo que realmente o cliente quer, para confirmar realmente se é aquilo e aí tem que cancelar e gerar um novo, sabe? É só por isso que cancelado.  
**Natan Rodrigues De Oliveira:** Ja.  
**Guilherme Malinski:** Mas se pudesse editar um contrato já gerado, colocar outras condições, não sei, é só uma provocação para ver se faz mais sentido, né? Mas não  
**Renato Filippelli:** M.  
**Natan Rodrigues De Oliveira:** assim, eh,  
**Guilherme Malinski:** sei.  
**Natan Rodrigues De Oliveira:** minha minha opinião de, por exemplo, com cabeça de, poxa, chamaram para uma war room, a gente precisa entender o histórico, tudo mais, eu prefiro cancelar e gerar um novo,  
   
 

### 00:18:54

   
**Guilherme Malinski:** Perfeito.  
**Natan Rodrigues De Oliveira:** minha opinião.  
**Guilherme Malinski:** É.  
**Natan Rodrigues De Oliveira:** Eu acho que fica até um pouco mais fácil ali pro código, né? A gente não tem que lidar com histórico de cancelamento e reativação e não sei o  
**Guilherme Malinski:** Pode ser. E a gente até poderia ter problema ali na hora de test problema não,  
**Natan Rodrigues De Oliveira:** quê.  
**Guilherme Malinski:** né? Mas acho que o maior problema seria em testar, né? Porque uma vez que eu troco um contrato que já passei as informações lá pro banquinho para vincular gravando e tudo, é que acompanhando toda essa esteira aí, né?  
**Natan Rodrigues De Oliveira:** É.  
**Guilherme Malinski:** E cancelar não,  
**Natan Rodrigues De Oliveira:** Ã,  
**Guilherme Malinski:** não, nada.  
**Natan Rodrigues De Oliveira:** ah, tá, perdão. Eh, e uma outra coisa também, eh, hoje a gente tá permitindo cancelar o contrato enquanto ele ainda está pendente de assinatura. Então, por exemplo, a gente manda o PDF pro cliente com o número de contrato X,  
**Guilherme Malinski:** Certo.  
**Natan Rodrigues De Oliveira:** né? Aí se a gente cancela, edita e manda com o mesmo número de contrato X, pode gerar ali uma confusão.  
   
 

### 00:19:43

   
**Natan Rodrigues De Oliveira:** Então se a gente colocar um novo número de contrato, realmente talvez faça faça mais sentido ali pro cliente também nessa questão de comunicação,  
**Guilherme Malinski:** Tá bom. Uhum.  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** Tá. Não,  
**Renato Filippelli:** Что?  
**Henrique Luiz Sousa:** О.  
**Guilherme Malinski:** beleza. Eu vou eu vou falar só ali com o André, só para entender mais ou menos o momento que eles estão ali, mas acho que é para é bem prioritário junto com esse de outros segmentos,  
**Natan Rodrigues De Oliveira:** Aqui dois.  
**Guilherme Malinski:** tá? É,  
**Natan Rodrigues De Oliveira:** Eu vou criar, eu vou criar um card para deixar mapeado ali,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** tá? Só para não  
**Guilherme Malinski:** beleza.  
**Natan Rodrigues De Oliveira:** esquecer.  
**Henrique Luiz Sousa:** minha sugestão é, a gente segue, tá, com a entrega dos perfis que que tá sendo feita agora. E em paralelo, o Gui, eh, e eu também vamos tentando mapear com o André essa esses casos. às vezes é um caso de borda só, que precisa desse tratamento e a gente consegue fechar toda essa entrega do perfil antes.  
**Natan Rodrigues De Oliveira:** Sim.  
**Henrique Luiz Sousa:** Então, eh, a gente depois de ter mapeado quais são os cenários que precisa de mais de um contrato para Lap, a gente reavalia como que que faz aí.  
   
 

### 00:20:43

   
**Henrique Luiz Sousa:** Mas vamos seguir. Segue focado no nos nessa questão na parte de superfície.  
**Guilherme Malinski:** Isso você pode puxar igual você tava puxando ali mesmo, tá Nat? Acho que não precisa parar o que você tava fazendo para tá bom.  
**Natan Rodrigues De Oliveira:** Sì,  
**Henrique Luiz Sousa:** Buon  
**Guilherme Malinski:** Deixa do jeito que tá ali mesmo da sua,  
**Natan Rodrigues De Oliveira:** sim.  
**Guilherme Malinski:** do que a gente já pensou, já tinha mapeado para fazer. E aí esse daí entra como mais um depois daquele de K externo que tá ali no board, tá?  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Vai ter que vir, mas se a gente de qualquer forma tem que terminar todo esse restante aí para galera conseguir se adequar aqui, né? entrar aqui em cont. Então todos são importantes aí disso.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Eu vou já vou criar uma atleta em eh eu já abri um, na verdade eu já marquei até um papo hoje à tarde sobre o retorno de alinhamento de por contract, tá? Então acho que dá para usar essa agendinha aí. inclui o Henrique já o Renato também. Dá pra gente usar esse tempo para falar disso,  
   
 

### 00:21:35

   
**Henrique Luiz Sousa:** Ah, beleza.  
**Guilherme Malinski:** que é mais para alar como que eles vão acionar nossos end points lá para pagamento,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** para solicitar o a geração aqui em contou ali, tá? Que eles vão ter que salvar o IQ externo, o documento de IK externo lá na LAP passando daqui certinho, só para ficar claro ali o que que eles precisam fazer. Bel,  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** mais algum ponto?  
**Henrique Luiz Sousa:** Ja.  
**Guilherme Malinski:** Eu tenho uma dúvida. A Renata me respondeu ali no canal de contracts sobre se outros produtos conseguem utilizar a nossa experiência de assinatura em tela. Só que uma vez que eu migro essa experiência de assinatura em tela pro mono para ele ficar lá no formato de widgets consignado, ainda não utiliza esse esse repositório para utilizar alguma coisa, né? teria algum problema, algum impacto? Eu lembro que eu perguntei isso lá no canal junto com o, acho que é Mateus Alcoba,  
**Renato Filippelli:** M.  
**Guilherme Malinski:** que eu acho que é ele que mexeu nesse repositório. Ele falou que não seria possível a gente criar, a gente utilizar em outra BU que não tá no formato ali ainda, sabe?  
   
 

### 00:22:41

   
**Guilherme Malinski:** E com esse medo aí  
**Renato Filippelli:** Medo do quê? De fato não vai ser possível.  
**Guilherme Malinski:** não consegui utilizar, não dá para utilizar em outra BU.  
**Renato Filippelli:** É, ele precisa estar na nova estrutura de CJ web e widgets.  
**Guilherme Malinski:** p\*\*\*, aí é f\*\*\*. Eh, eu não consigo, tô pensando aqui, eu não consigo disponibilizar essa experiência de assinatura, mesmo que seja fora do mano rap ali para eles utilizarem.  
**Renato Filippelli:** Dá para duplicar o código na experiência atual,  
**Guilherme Malinski:** E é ruim,  
**Renato Filippelli:** mas aí é um uma duplicação de código aí.  
**Guilherme Malinski:** mas é ruim. É que para eles lá a conversão é que para eles  
**Renato Filippelli:** duplicação é depende da necessidade de da BU,  
**Guilherme Malinski:** eh hoje lá eles usam a nossa PI super antiga, eles que a gente que gera o contr o template do contrato para eles hoje é tudo do nosso lado  
**Renato Filippelli:** Mais  
**Guilherme Malinski:** quase lá para conseguir nada. Eu tava falando com a Malu para em Q3 ela, eu ia criar essa iniciativa de dependência ali para ela, paraa galera prever tudo igual aconteceu na no começo do ano com a PI Planning para ela entender que a necessidade que ela teria que fazer era se adaptar lá pro novo end point, utilizar esse nosso novo end point, ela geraria o próprio template de contrato lá também, o time dela e eles conseguiriam utilizar a assinatura em tela, né?  
   
 

### 00:24:03

   
**Guilherme Malinski:** Então seria meio que essa necessidade lá porque hoje é só por e-mail, né? Eu tenho que tirar o cliente da experiência e mandar ele lá pro e-mail. E a experiência deles lá hoje, ela é toda a auto serviço, né? Não tem consultor envolvido. Para eles, o ganho seria muito, muito alto, sabe? Fala aí, Nat.  
**Natan Rodrigues De Oliveira:** Opa. Não, então não é não é nem só duplicar eh os fronts ali, mas como eles não vão usar os novos end points, a gente também teria que adaptar o fluxo de consignado em contracts. E aí, cara, realmente seria bem ruim pra gente,  
**Guilherme Malinski:** Não,  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** eles usariam, tá? Eles teriam que migrar para usar o novo.  
**Natan Rodrigues De Oliveira:** Então, mas aí eles, se eles foriam usar os novos end points,  
**Guilherme Malinski:** Beleza.  
**Natan Rodrigues De Oliveira:** eles teriam que usar a tela que tá no widget também, porque a tela de revisão de contrato, aquela primeira do componente, ele solicita assinatura,  
**Guilherme Malinski:** Já tá emit e ela já tá em widget.  
**Natan Rodrigues De Oliveira:** já tá em widget. Então eles teriam que migrar de qualquer  
   
 

### 00:25:01

   
**Guilherme Malinski:** Entendi.  
**Natan Rodrigues De Oliveira:** forma.  
**Renato Filippelli:** Daria pra gente no MFE plugar o widget por fora também não, né?  
**Natan Rodrigues De Oliveira:** Não faço ideia.  
**Renato Filippelli:** Acho que dá para pensar em algumas alternativas aí,  
**Henrique Luiz Sousa:** Eu  
**Renato Filippelli:** mas tem que estudar certinho,  
**Guilherme Malinski:** Cara, porque o ganho é porque o ganho  
**Renato Filippelli:** tem que priorizar certinho aí se cabe, né?  
**Henrique Luiz Sousa:** abri uma trad perguntando exatamente isso pro Aurélio. Ô, Renato. Eh,  
**Guilherme Malinski:** é  
**Henrique Luiz Sousa:** lá em biometria a gente tem um problema também com relação à biometria via link, né? Mas uma das propostas que eu fiz era a gente colocar no nosso MFE a o edit que tá lá. Aí vamos ver. Dependendo do que ele responder, eu compartilho com vocês também.  
**Renato Filippelli:** Boa.  
**Guilherme Malinski:** tá Porque é f\*\*\*, porque seria muito bom para conseguir nada lá. Mas daí depois depois que o horário te responder que você me dá um toque, senão a gente tem que pensar em uma  
**Renato Filippelli:** Acho, acho que até vale compartilhar outra,  
**Guilherme Malinski:** estratégia.  
**Renato Filippelli:** mais uma, né, outra necessidade disso aí, o Henrique, mais, mais um pro aí de tentar fazer isso, que não é um caso isolado, né?  
   
 

### 00:26:16

   
**Guilherme Malinski:** Senão a Malu vai me bater aqui,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** tropa. A gente tem que tentar. Tô prometendo isso para ela desde o começo de abril lá. p\*\*\* que pariu, não sabia disso.  
**Renato Filippelli:** Tá pronto. Eles só precisam migrar tudo paraa nova  
**Guilherme Malinski:** Nossa, é super fácil.  
**Renato Filippelli:** arquitetura.  
**Guilherme Malinski:** Do dia para noite tá  
**Henrique Luiz Sousa:** É, não é,  
**Guilherme Malinski:** pronto.  
**Henrique Luiz Sousa:** não faz sentido, né, o que tá no editado só pela nova arquitetura,  
**Guilherme Malinski:** É,  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** cara.  
**Henrique Luiz Sousa:** A gente tem outros que que dependem do nosso componente, né?  
**Guilherme Malinski:** Mas por que,  
**Henrique Luiz Sousa:** Oh.  
**Guilherme Malinski:** tipo, nossa, desculpa atrapalhar aí mais um tempo aí da dele, mas cara, por que que eu não dá, tipo, qual que é a qual que é a limitação técnica de só porque  
**Renato Filippelli:** Acho  
**Guilherme Malinski:** eu troquei um repositório para salvar essas telas, por que que a outra galera não consegue usar? Eu não faço ideia, cara.  
**Renato Filippelli:** é que ele abstrai muito a funcionalidade de que é que assim O componente foi criado em arquitetura macro, que é o CJ web, que tem é uma camada superior e tem os quadradinhos,  
   
 

### 00:27:10

   
**Guilherme Malinski:** Tá.  
**Renato Filippelli:** que são coisas específicas que são os widgets.  
**Guilherme Malinski:** Tak.  
**Renato Filippelli:** O ponto é na no MF que a gente tem hoje, ele é isso tudo junto. Aqui a gente fragmentou. Eu acho que a dificuldade técnica é justamente em lincar direto para cá e fazer funcionar, sabe? Sem estragar o que for proposto aqui na nova arquitetura.  
**Guilherme Malinski:** Entendi. E se abster do do CJ Tools ali, do da da arquitetura do CJ Tool, porque não necessariamente eles precisariam usar alguma coisa deles, né? Só o o microcomponente ali do quadradinho, que é o que você falou.  
**Renato Filippelli:** Mas acho que tem algumas abordagens que pode fazer. Pode criar uma casquinha só no CJ web. Acho que tem que conversar mais. Acho que o AG vai conseguir direcionar bem aí.  
**Guilherme Malinski:** Tá,  
**Renato Filippelli:** E qualquer coisa a gente envolve o Mateus também,  
**Guilherme Malinski:** depois,  
**Renato Filippelli:** o Alcov.  
**Guilherme Malinski:** tá, depois você me avisa aí, tá? Tem que sair ali com a Aurélio que daí senão a gente tenta puxar uma agendinha ali só para ver se dá para  
**Henrique Luiz Sousa:** Boa.  
**Renato Filippelli:** بس  
**Guilherme Malinski:** quanto estratégia,  
**Henrique Luiz Sousa:** Beleza. Eu vou compartilhar com você a mensagem aqui, ô Gui,  
**Guilherme Malinski:** tá? Beleza,  
**Henrique Luiz Sousa:** que é que ela é relacionada com trust também.  
**Guilherme Malinski:** vou  
**Henrique Luiz Sousa:** E aí, se você já puder, por favor, já eh compartilhar um pouco mais de detalhe desse outro cenário da Malu lá também.  
**Guilherme Malinski:** boa. Pode me marcar ali, por  
**Henrique Luiz Sousa:** Bo,  
**Guilherme Malinski:** favor?  
**Henrique Luiz Sousa:** acabei de encaminhar para você aqui, ó, essa última te  
**Guilherme Malinski:** Boa. O show.  
**Henrique Luiz Sousa:** boa.  
**Guilherme Malinski:** Beleza.  
**Henrique Luiz Sousa:** Fechamos,  
**Guilherme Malinski:** Vou dar um toque ali com fechou.  
**Henrique Luiz Sousa:** galera.  
**Guilherme Malinski:** Valeu então,  
**Henrique Luiz Sousa:** Valeu,  
**Guilherme Malinski:** galera.  
**Henrique Luiz Sousa:** pessoal.  
**Renata Dias Batista:** Valeu.  
**Renato Filippelli:** Valeu,  
**Erika Miwa Takahama:** Valeu,  
**Renata Dias Batista:** Tem mais.  
**Erika Miwa Takahama:** gente.  
**Natan Rodrigues De Oliveira:** Valeu, pessoal. M.  
   
 

### A transcrição foi encerrada após 00:30:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr