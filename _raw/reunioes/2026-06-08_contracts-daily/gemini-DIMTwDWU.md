# ð Observações  

 jun. 8, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MDhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?usp=drive_web&tab=t.baqmsz87waun) 

  
  

### Resumo

Reunião de alinhamento técnico abordando integração de design com IA, atualizações de produção e estratégia de contratos.  
  
**Integração e status operacional**  
A integração de inteligência artificial na criação de telas via design system está em fase de testes devido a incompatibilidades. Demandas de produção foram validadas e problemas em fluxos de eventos foram corrigidos.  
  
**Gestão de contratos e épicos**  
Foi estabelecida a lógica de manter relação um para um apenas para contratos ativos, exigindo cancelamento do anterior para novas emissões. Discutiu-se a criação de base analítica para monitoramento de contratos.  
  
**Fluxo e escopo contratual**  
Renegociações futuras serão integradas à esteira de contratos, exigindo nova assinatura do cliente. Cards de visualização de contratos foram temporariamente bloqueados por priorização de outras demandas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira\] Criar Guia Migração: Desenvolver documentação de uso e migração para o novo WID.
  - \[Renata Dias Batista\] Agendar Review: Marcar reuniao para apresentacao das novas telas de assinatura e sucesso com o time.
  - \[Guilherme Malinski\] Mapear Dados: Criar um epico para estruturar a base de monitoramento sobre contratos e vinculacoes de CCB mae e filhote.
  - \[Guilherme Malinski\] Validar Renegociacao: Conversar com Felipe Zonato para entender os requisitos de assinatura em renegociacoes de contrato.

  
  

### Detalhes

  - **Uso de IA no desenvolvimento de interfaces**: Natan Rodrigues De Oliveira questionou Erika Miwa Takahama sobre a utilização de inteligência artificial na \*pipeline\* de desenvolvimento para criar telas a partir do Figma. Erika Miwa Takahama explicou que, embora possível, a funcionalidade não está 100% operacional devido a uma incompatibilidade com o \*design system\* atual, mas mencionou que um novo \*design system\* foi lançado há duas semanas para testes, o que deverá permitir uma integração completa no futuro ([00:00:54](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.rsy7kv4d3zw1)).
  - **Status de produção**: Natan Rodrigues De Oliveira informou à equipe que um card específico foi concluído e colocado em produção, recebendo comentários positivos dos demais participantes ([00:02:03](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.mxakb2g5h3ds)).
  - **Retorno de Maicon Barbosa Fiuza**: Maicon Barbosa Fiuza retornou de férias e foi recebido pela equipe. Guilherme Malinski mencionou que preparou diversas tarefas para Maicon, assegurando que o trabalho acumulado estaria pronto para a retomada das atividades ([00:02:39](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.9w4klseda2qm)).
  - **Criação de guia de uso e migração**: Maicon Barbosa Fiuza apresentou pequenas evoluções, destacando a necessidade de criar um guia de uso e migração para o novo \*WID\* em conjunto com Natan Rodrigues De Oliveira. A equipe concordou em encerrar o card correspondente, pois consideraram a explicação clara, e Natan se prontificou a verificar se houve alguma sugestão corretiva pendente por parte de Renata Dias Batista ([00:03:26](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.x5kkorxhl71q)).
  - **Resolução de problemas em eventos de fluxo**: Renata Dias Batista reportou a correção de um problema detectado durante testes no fluxo de eventos. Ela explicou que estava enviando eventos para o mesmo local nos fluxos V1, V2 e V3, mas como o V3 não possuía a formação necessária, houve uma falha; Renata implementou uma correção e confirmou que o processo foi ajustado ([00:04:32](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.auzioje37ngv)).
  - **Criação de telas de assinatura e sucesso**: Maicon Barbosa Fiuza e Renata Dias Batista confirmaram que a criação das telas de assinatura e sucesso já está pronta. Renata mencionou que pretende executar novamente os comandos de \*Spike\* e compartilhar os resultados com Natan Rodrigues De Oliveira. Ficou decidido que será agendada uma revisão para amanhã, após o retorno de Renata de uma consulta médica, para que toda a equipe possa alinhar o contexto dessas funcionalidades ([00:05:33](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.4c4w1d67wa6j)).
  - **Status do card 150 e lógica de contratos**: Natan Rodrigues De Oliveira compartilhou que o card 150 está em validação de \*staging\* e em fase de implementação após passar pelo \*Spike\*. Foi definida a lógica de manter a relação de um para um apenas para contratos ativos; caso uma unidade de negócio deseje criar um novo contrato, será necessário cancelar o anterior antes da nova emissão. Natan também planeja iniciar o card 146 assim que resolver as questões de ajuste de variáveis ([00:06:26](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.thl3soahwojq)).
  - **Bloqueio do card de visualização e cancelamento de contratos**: Guilherme Malinski orientou que o card de visualização e cancelamento de contratos deve permanecer bloqueado temporariamente, pois existem prioridades maiores no momento. Guilherme se comprometeu a agendar uma reunião com Maicon Barbosa Fiuza e os demais membros como opcionais, para fornecer o contexto necessário e definir os próximos passos para o desenvolvimento ([00:07:42](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.h5ht9i3n5utq)).
  - **Monitoramento analítico de contratos**: Guilherme Malinski propôs a criação de um épico para estruturar uma base analítica de monitoramento sobre contratos, incluindo CCB mãe e contratos filhotes, para entender a vinculação entre eles. A equipe discutiu a importância de ter esses dados visíveis ([00:09:44](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.ua5wqwup6ib4)). Henrique Luiz Sousa sugeriu replicar os eventos gerados pela aplicação na plataforma de dados, e Natan Rodrigues De Oliveira sugeriu avaliar tanto a utilização do \*Metabase\* quanto a plataforma de dados, alinhando-se às práticas da Creditas para evitar dependência futura do \*Mongo\* ([00:10:47](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.1oaa4ed5bhhi)).
  - **Fluxo de renegociação e alteração de vencimento**: Guilherme Malinski esclareceu que a solicitação de mudança de vencimento de fatura atualmente não passa pela equipe de contratos, sendo tratada pelo time de pós-originação ([00:12:12](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.u3pecyk9in4d)). Contudo, Natan Rodrigues De Oliveira e Guilherme discutiram que, no futuro, o fluxo de renegociação passará pelo time de contratos ([00:13:14](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.dz732ii22wt8)). Foi confirmado que renegociações estruturadas exigem uma nova assinatura do cliente, integrando-se à esteira de contratos. Guilherme planeja validar os detalhes com Felipe Zonato para entender a experiência do usuário nesse processo ([00:14:23](https://docs.google.com/document/d/1gdc3vs2ejYOFSQvfzPFye6H7KZIF_06cmtADIMTwDWU/edit?ouid=108913238464406425154#heading=h.hza5ao5zw318)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XDrbfyc_sCmEG1QSVW3jDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 8, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:13

  

**Erika Miwa Takahama:** Bom dia.

**Natan Rodrigues De Oliveira:** E aí, Érica, tudo bem?

**Erika Miwa Takahama:** Tudo bom

**Natan Rodrigues De Oliveira:** Tudo certinho?

**Erika Miwa Takahama:** você?

**Natan Rodrigues De Oliveira:** Tudo certinho. Como é que tá aí essa segunda-feira no

**Erika Miwa Takahama:** Olha,

**Natan Rodrigues De Oliveira:** escritório?

**Erika Miwa Takahama:** tá fácil não, mas poderia estar pior. Poderia estar clima feio, nublado, que é o que vai estar o resto da semana,

**Natan Rodrigues De Oliveira:** Com sozinho.

**Erika Miwa Takahama:** eu acho. Tá um solzinho,

**Natan Rodrigues De Oliveira:** Ah,

**Erika Miwa Takahama:** hein? Tá frio,

**Natan Rodrigues De Oliveira:** sozinho. Legal,

**Erika Miwa Takahama:** mas tá sozinho.

**Natan Rodrigues De Oliveira:** legal. Menos mal.

**Erika Miwa Takahama:** Raro isso acontecer.

**Natan Rodrigues De Oliveira:** Menos

**Erika Miwa Takahama:** Pois é.

**Natan Rodrigues De Oliveira:** mal.

**Erika Miwa Takahama:** Não vou, não posso reclamar, né? Tá, podia, poderia estar

**Natan Rodrigues De Oliveira:** Eh, não, com certeza. Ei, Érica pergunta.

**Erika Miwa Takahama:** pior.

  
  

### 00:00:54

  

**Natan Rodrigues De Oliveira:** Eh, você usando IA aí na sua na sua pipeline de desenvolvimento, eh, o Cloud consegue criar telas ali pelo pelo Figma?

**Erika Miwa Takahama:** Consegue, mas não tá 100%. Porque o nosso design system, que é o que a gente tem usado mais agora,

**Natan Rodrigues De Oliveira:** Угу.

**Erika Miwa Takahama:** eh, ele não tá compatível com a a cloud, só que eles acabaram de lançar pra gente, acho que faz umas duas semanas, um novo design system pra gente ir testando que vai tá 100% conectado e aí a gente vai conseguir fazer realmente rodar assim direitinho. Eh, mas eu ainda não consegui testar. Confesso que eu quero testar também se vai funcionar desse jeito. Imagina que

**Natan Rodrigues De Oliveira:** tem que bom,

**Erika Miwa Takahama:** sonho.

**Natan Rodrigues De Oliveira:** que bom.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** E aí, gente?

**Renata Dias Batista:** Ja.

**Natan Rodrigues De Oliveira:** Bom

**Erika Miwa Takahama:** Bom dia. Mas tem umas ideias muito loucas assim, a galera pensa em tipo,

**Natan Rodrigues De Oliveira:** dia,

**Erika Miwa Takahama:** eh, coisas simples, né? Ajustes simples de tela, de fronte, assim, eh, designer mesmo poder ir lá e tentar fazer um alteração no código assim pela

  
  

### 00:02:03

  

**Natan Rodrigues De Oliveira:** legal,

**Erika Miwa Takahama:** cloud.

**Natan Rodrigues De Oliveira:** legal,

**Erika Miwa Takahama:** Isso vai ser

**Natan Rodrigues De Oliveira:** legal.

**Erika Miwa Takahama:** louco.

**Natan Rodrigues De Oliveira:** Entendi. Então, já teremos Érica passando aqui o status,

**Erika Miwa Takahama:** Codando aqui, ó,

**Natan Rodrigues De Oliveira:** né?

**Erika Miwa Takahama:** gente.

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** Ó, gente, esse card aqui já tá com sucesso.

**Erika Miwa Takahama:** Devolvedora.

**Natan Rodrigues De Oliveira:** Coloquei pra produção.

**Henrique Luiz Sousa:** Aí sim,

**Erika Miwa Takahama:** Eu falo isso,

**Henrique Luiz Sousa:** hein.

**Natan Rodrigues De Oliveira:** Legal.

**Erika Miwa Takahama:** mas não contem comigo, gente.

**Henrique Luiz Sousa:** Daqui a pouco a Érica apresenta o Figma e já mostra as telas que ela

**Natan Rodrigues De Oliveira:** É,

**Erika Miwa Takahama:** Já tá tudo pronto. Aprova o PR aí,

**Natan Rodrigues De Oliveira:** foi muito

**Henrique Luiz Sousa:** desenvolveu.

**Erika Miwa Takahama:** gente.

**Natan Rodrigues De Oliveira:** bom. Muito bom.

**Guilherme Malinski:** E aí,

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** E aí,

**Henrique Luiz Sousa:** E

**Natan Rodrigues De Oliveira:** Guiler?

  
  

### 00:02:39

  

**Maicon Barbosa Fiuza:** gente?

**Erika Miwa Takahama:** B

**Guilherme Malinski:** deu para dar uma descansada aí, Michel?

**Henrique Luiz Sousa:** aí?

**Maicon Barbosa Fiuza:** Total, total renovado, né?

**Guilherme Malinski:** Mano, tô cheio de presente para você aqui, viu, mano? Agora que você voltou, te passar bastante presente aí, comemoração que você voltou.

**Erika Miwa Takahama:** Várias bruxas.

**Henrique Luiz Sousa:** Tá aí sim.

**Erika Miwa Takahama:** Yeah.

**Maicon Barbosa Fiuza:** Ah.

**Natan Rodrigues De Oliveira:** Que bom que deu para descansar, né, Mael? Porque a partir de agora,

**Maicon Barbosa Fiuza:** Agora vai processo reverso, né?

**Natan Rodrigues De Oliveira:** cara, o cara se eh se a gente tivesse um contador do de quantas vezes o

**Maicon Barbosa Fiuza:** cansado.

**Natan Rodrigues De Oliveira:** Guilherme falou o teu nome semana passada, assim, é bizarro, tá? Bizarro,

**Henrique Luiz Sousa:** A orelha não queimou lá não.

**Natan Rodrigues De Oliveira:** tá?

**Maicon Barbosa Fiuza:** É pior que eu senti. tava falando

**Guilherme Malinski:** Falei assim, deixa tudo pro Michael semana que vem que ele tá voltando,

**Maicon Barbosa Fiuza:** agora.

**Guilherme Malinski:** mano.

  
  

### 00:03:26

  

**Henrique Luiz Sousa:** Vai chegar no gás,

**Guilherme Malinski:** Aqui é do Michael,

**Henrique Luiz Sousa:** né? Chegar todo

**Guilherme Malinski:** já tá tudo na mão dele aí.

**Henrique Luiz Sousa:** animado.

**Natan Rodrigues De Oliveira:** Bom demais. Manda aí a tela então, mano.

**Maicon Barbosa Fiuza:** Bora, bora, bora, bora.

**Henrique Luiz Sousa:** Cansou de praia já?

**Maicon Barbosa Fiuza:** Aí tô com nojo de farra, né? Tá aparecendo aí para vocês, gente?

**Natan Rodrigues De Oliveira:** Tô vendo.

**Maicon Barbosa Fiuza:** Deixa só dar um deixa só abrir aqui. Ah, pequenas evoluções. Tem um invalidation com Nathan que criar um guia de uso e migração para novo WID.

**Henrique Luiz Sousa:** aqui.

**Natan Rodrigues De Oliveira:** Boa. E gente, esse cara pode fechar já. Que que vocês acham?

**Henrique Luiz Sousa:** deixar

**Guilherme Malinski:** Acho que sim, tá? Eu vi lá o que você mandou,

**Natan Rodrigues De Oliveira:** Pode feliz.

**Guilherme Malinski:** eu também dei uma lida lá e acho que tá clara para mim também, tá? Mas eu não sei se o Renato tinha feito uma sugestão ali de alguma coisa depois, não sei se você já corrigiu.

  
  

### 00:04:32

  

**Natan Rodrigues De Oliveira:** Tá beleza. Não, mas acho que pode fechar. Qualquer coisa a gente vai se conversando ali no paralelo também.

**Guilherme Malinski:** Beleza.

**Natan Rodrigues De Oliveira:** Se alguma BU tiver alguma dúvida,

**Henrique Luiz Sousa:** lá.

**Natan Rodrigues De Oliveira:** eu também já subo alguma, né, algum ajuste e tal. M.

**Maicon Barbosa Fiuza:** Don bora para implementar o flame dar click sign dois em code viu?

**Renata Dias Batista:** Eh,

**Maicon Barbosa Fiuza:** Var

**Renata Dias Batista:** aí deu o problema enquanto a gente estava testando. Eh, eu tô subindo aqui agora. enquanto a gente tava testando. Eh, eu tô subindo aqui agora. Eh, era a questão do evento que o Natan achou lá em stage. Então, tentando resolver aqui essa parte, mas eu acho que agora foi. Eh, eu achei uma eu tava mandando evento no mesmo lugar dos do fluxo B1 e V2 e o V3, né? E o V3 ele não tinha essa formação ainda, então eu dei uma uma reparadinha aqui. E é isso.

**Maicon Barbosa Fiuza:** Boa.

**Henrique Luiz Sousa:** É.

**Maicon Barbosa Fiuza:** E tenho criação das telas de assinatura e sucesso.

  
  

### 00:05:33

  

**Maicon Barbosa Fiuza:** Tá em Duing com a R

**Renata Dias Batista:** Isso. Esse já tá pronto.

**Maicon Barbosa Fiuza:** também.

**Renata Dias Batista:** Eh, hoje, como a gente fez as configurações, eu vou dar uma rodadinha ali de novo no nos comandos ali de Spike pleno, mas eu já vou mandar ali pro Natã pra gente ir conversando. a porque s que tá tá meio difícil, mas aí a gente conversa só para dar uma analisada e aí a gente hoje à tarde eu vou sair para ir no médico, mas quando eu voltar a gente consegue fazer um eh é dá uma olhada junto

**Maicon Barbosa Fiuza:** He.

**Renata Dias Batista:** mesmo.

**Henrique Luiz Sousa:** Sim. Eh, você acha que já tá num ponto da gente marcar um review e todo mundo pegar contexto também ou ainda não?

**Renata Dias Batista:** Acho que sim.

**Henrique Luiz Sousa:** É,

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** acho que vale também,

**Renata Dias Batista:** Sim.

**Henrique Luiz Sousa:** né? Talvez puxar amanhã. Você vai tá fora hoje à tarde, né?

**Renata Dias Batista:** É, não, mas hoje já tá eu volto ali pelas 4,

**Henrique Luiz Sousa:** É.

**Renata Dias Batista:** acho que dá para marcar se todo mundo puder.

**Henrique Luiz Sousa:** Ah, boa.

**Renata Dias Batista:** A gente já faz um uma introdução ali.

  
  

### 00:06:26

  

**Henrique Luiz Sousa:** Uhum. Boa.

**Maicon Barbosa Fiuza:** Beleza. Hum. Contos segmentos em alguns com

**Natan Rodrigues De Oliveira:** Tá?

**Maicon Barbosa Fiuza:** Natã.

**Natan Rodrigues De Oliveira:** Eh, o 150 que tá em stage validation, vou testar em staging, já usando a ferramenta ali que eu compartilhei com vocês, né? O tooling local e do esse cara eu já passei pelo spike, agora tô implementando, tá? Então não teve um problema muito grande não, tá? A gente só vai ter que fazer um ajuste ali de sempre buscar LAAP pelo contrato que tá ativo e aí a gente condiciona o um para um. A gente mantém o um para um, só que para contrato ativo, né? Então se a a BU quiser criar um novo contrato, ela primeiro precisa cancelar e aí quando ela mandar um novo contrato, a gente consegue criar numa boa. Não tem maiores impactos. sobre o ajuste de variáveis, eu preciso também resolver isso quanto antes. E aí, assim que endereçar um pouco mais esses dois cards, eu já consigo paralelizar ali no 146, tá? Talvez hoje, não mais tardar amanhã.

  
  

### 00:07:42

  

**Natan Rodrigues De Oliveira:** E aí, em teoria faltaria só os testes. Beleza?

**Maicon Barbosa Fiuza:** Show demais, mano.

**Natan Rodrigues De Oliveira:** É isso.

**Maicon Barbosa Fiuza:** Beníssimo. E agora para fechar tem o visualização e cancelamento dos contratos. Esse daqui eu acho que é o que eu fiz, né, quando antes de sair de férias o Spike. Ahã. Pode falar,

**Guilherme Malinski:** Aí, Maicon,

**Maicon Barbosa Fiuza:** gente.

**Guilherme Malinski:** esse daí a gente conversou na semana passada. Eh, esse a gente deixa ele bloqueado ainda, tá? Porque tem prioridade maior do que ele agora e aí eu consigo te passar qual que seria a próxima,

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** tá? Para poder começar uma spike e iniciar o desenvolvimento ali depois. Beleza?

**Maicon Barbosa Fiuza:** Perfeito,

**Guilherme Malinski:** Eu acho que eu consigo marcar uma agendinha mais tarde aqui e aí eu incluo você e o pessoal

**Maicon Barbosa Fiuza:** Gui.

**Guilherme Malinski:** aqui como opcional, mas aí acho que é mais para passar para você o que que você precisaria fazer, as informações que estão comigo aqui também.

  
  

### 00:08:34

  

**Maicon Barbosa Fiuza:** Uhum.

**Guilherme Malinski:** E aí eu te dou todo o contexto que a galera já tem, tá?

**Maicon Barbosa Fiuza:** Ah,

**Guilherme Malinski:** Mas eu coloco eles opcional para eles focarem no que eles estão fazendo e aí eu te passo aqui,

**Maicon Barbosa Fiuza:** não.

**Guilherme Malinski:** tá? Hoje tard eu tô bem de boa. Eu marco ali

**Maicon Barbosa Fiuza:** Perfeito, mano. Não salvou demais. Ai, aqui da minha parte tava aproveitando para entrar em dias aqui no que rolou,

**Guilherme Malinski:** contigo,

**Maicon Barbosa Fiuza:** né? Aí teve um papo com Natan também que ele já deu uma boa resumida aqui desse novo método de desenvolvimento que a gente vai ter que começar a fazer, né? Eu tô me enterando mais sobre ele também. É de quadro. É isso, gente.

**Guilherme Malinski:** Eu tenho uma dúvida,

**Maicon Barbosa Fiuza:** Recadinhos.

**Guilherme Malinski:** tá? Eh, eu anotei aqui um negócio que é só para tirar uma dúvida para ver se a gente tá pensando nisso também, tá? Eh, dado que a gente tá tendo uma estrutura aonde vão passar vários perfis aqui dentro de cont em estrutura de CCB mãe e não CCB mãe, a gente tá construindo alguma base analítica de monitoramento sobre quais contratos estão entrando

  
  

### 00:09:44

  

**Guilherme Malinski:** com CCB mãe, quantas filhotes aquela CCB mãe tem, quantas estão vinculadas certinho ali uma na outra. A gente tem alguma coisa mapeada disso? Porque senão eu consigo mapear ali um épico para isso, tá? Porque eu acho que vai ser importante a gente ter o domínio para entender, sabe? Qual que é o nível de de CCBS mães que a gente tem, quantas filhotes aquela CCB mãe tem e o link entre cada uma para para ficar visível, sabe? Eu não sei como que a gente pode construir, tá? Daí eu preciso muito da ajuda para para pensar nisso, tá? Não sei se data do Dog a gente consegue, porque é pouco tempo, mas alguma coisa assim, sabe? Porque até para, enfim, daqui a pouco vai entrar muito, muito contrato de outras nessa estrutura também, porque pelo que eu entendi, em algum momento vai se expandir para todo mundo, é legal a gente já ter o monitoramento de tudo, tá? Beleza? Então eu crio um eco ali depois pra gente poder priorizar esse essa construção dessa base analítica, tá? Daí eu consigo dar uma visão aqui mais ou menos de como que seria os números que a gente precisaria olhar, tá?

  
  

### 00:10:47

  

**Guilherme Malinski:** Eu sei que a dos contratos assinados a gente já tem lá naquele metabase lá do da SCD que o Michael

**Natan Rodrigues De Oliveira:** F.

**Guilherme Malinski:** construiu. Não sei se faz sentido construir por lá também,

**Maicon Barbosa Fiuza:** M.

**Guilherme Malinski:** mas enfim. É legal ter bem visível qual que é o contrato, o número do contrato, quais são as filhotes, se tá sendo uma fertilã, se tá sendo um contrato de se tem um contrato de cartão envolvido, se teve uma fatura não paga que gerou uma CCD filhote, acho que precisa ter só essa visão, sabe? Falei,

**Henrique Luiz Sousa:** Eh, geralmente para construir a base analítica, a gente replica o evento, os eventos que a aplicação gera lá na plataforma de dados, né? Eh, como a gente usa a LAP, talvez já tenha alguma coisa lá que a gente possa tentar explorar. Eu só não sei se o os eventos dentro do nosso domínio mesmo se se são replicados também, né? Mas não,

**Natan Rodrigues De Oliveira:** Acho que não.

**Henrique Luiz Sousa:** né? Mas se tiver na se pela Lápis já for possível observar isso, a gente já tem alguma coisa.

**Natan Rodrigues De Oliveira:** Acho que vale pelo spike que o Gui vai abrir, a gente vê essas duas opções, tanto do Metabase, que é o nosso banco direto, a gente sabe quais são as informações que já estão lá, mas também pelos eventos e talvez até se adequar ali,

  
  

### 00:12:12

  

**Natan Rodrigues De Oliveira:** né, com com o que é feito hoje na Credditas, né?

**Henrique Luiz Sousa:** É, é, pensando que a gente quer sair do do mongo no futuro,

**Natan Rodrigues De Oliveira:** É isso.

**Henrique Luiz Sousa:** vale a gente usar a plataforma, né? Eh, é, vale considerar os dois, mas preferencialmente a gente seguir pela plataforma de dados. Yeah.

**Guilherme Malinski:** Bom, anotei tudo aqui, depois eu crio, daí a gente entende aqui quando que dá para priorizar, tá bom? Mas eu acho que é legal a gente ter esse isso tudo monitorado. E outra coisa,

**Natan Rodrigues De Oliveira:** Что?

**Guilherme Malinski:** só para tirar uma dúvida rapidinho para eu continuar um descover aqui. Eh, hoje, uma vez que eu quero solicitar uma mudança de vencimento do da minha fatura para pagar, isso não fica com a gente, certo? Isso fica lá com pós originação. É, fica depois, né? É portfólio que fica, acho que é isso, né? duas etapas,

**Maicon Barbosa Fiuza:** Угуm.

**Guilherme Malinski:** time de cobrança lá que troca e aí fica tudo manual, contrato não muda nada, certo?

**Natan Rodrigues De Oliveira:** Contrato não muda nada,

  
  

### 00:13:14

  

**Guilherme Malinski:** Uma dúvida,

**Natan Rodrigues De Oliveira:** não passa por aqui.

**Guilherme Malinski:** eu consigo atualizar alguma informação de um contrato já assinado sem precisar de uma nova assinatura? Não, né? Acho que não, né? Acho que obviamente não.

**Natan Rodrigues De Oliveira:** Eh, a gente não consegue

**Guilherme Malinski:** Ou não.

**Natan Rodrigues De Oliveira:** não.

**Maicon Barbosa Fiuza:** Ja.

**Guilherme Malinski:** Tá bom. Eu vou ver lá com Pode falar.

**Natan Rodrigues De Oliveira:** Mas assim, mas assim, pela nova esteira que o time de ER, né, tá construindo, em teoria renegociação vai começar a passar por aqui.

**Guilherme Malinski:** Mas aí é uma é uma reestruturação, né? Isso daí, se eu não me engano, eles dão esse mesmo nome, eles eles refazem um contrato novo com a nova data de vencimento, não reaproveitando a da antiga que ele já tem, entendeu? Então, por exemplo, eh,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** ele solicitou um firstilone aqui com a gente, tá? E a data de vencimento dele é dia 5. Se ele quiser fazer um top e ele quiser só trocar, na verdade, se ele entra lá em reestruturação, né, na esteira de top, e, ele quer mudar só a data de vencimento, aí ele vai passar aqui por contracts, né?

  
  

### 00:14:23

  

**Guilherme Malinski:** Então ele a gente, eu entendo que é uma reestruturação, sabe? a gente vai trocar alguma condição do contrato para ele assinar de novo. Agora se é um first lan e só quer trocar a data de vencimento, put, tem a mesma esteira, né, cara? Eu tô pensando aqui, acho que eu tô viajando. Vai ser a mesma coisa.

**Natan Rodrigues De Oliveira:** Então, pelo pelo que eu conversei com Felipe, eh eles eles comentaram que o fluxo de RENG vai começar a passar por contracts já no futuro, né? E aí eles têm um tipo, um subtipo de reestruturação, que é justamente o tipo renegociação. Aí começaria a passar por aqui, mas eu não sei como é que tá isso, né?

**Guilherme Malinski:** tá.

**Natan Rodrigues De Oliveira:** Claro que eu não perguntei mais ali.

**Guilherme Malinski:** É o Felipe, né? Eu acho que eu lembro dele, tá?

**Natan Rodrigues De Oliveira:** Isso,

**Guilherme Malinski:** Aí eu vou eu vou chamar ele boa.

**Natan Rodrigues De Oliveira:** Felipe Zonato.

**Guilherme Malinski:** Eu vou chamar ele aqui porque eu só vou entender se precisa de uma nova assinatura nessa renegociação ali. Se precisar daí acho que não muda nada pra

  
  

### 00:15:16

  

**Natan Rodrigues De Oliveira:** Então precisa porque Long já faz isso e passa pelo SGM.

**Guilherme Malinski:** gente,

**Natan Rodrigues De Oliveira:** Aí vai começar a passar por aqui. Então realmente precisa que o cliente

**Guilherme Malinski:** pô.

**Natan Rodrigues De Oliveira:** assine.

**Guilherme Malinski:** Então acho que show de bola. Só vou pensar na experiência ali como que vai ficar, mas uma vez que o cliente só quer trocar alguma condição do contrato ali,

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** data de validade, alguma outra coisa, não sei se dá para ele trocar parcela, não sei como que funciona, aí ele tem que assinar novamente. Acho que já resolve esse problema aí da galera que hoje fica por fora, né? O contrato fica desatualizado, aí acontece isso. Não, show de bola. Tá bom, eu vou fazer um discover aqui só para entender. Mas beleza. Valeu, obrigado aí.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** Show. Isso só tudo isso.

**Natan Rodrigues De Oliveira:** Beleza. Então, valeu, pessoal. Bom dia para vocês. Falou.

**Erika Miwa Takahama:** Valeu, pessoal.

**Natan Rodrigues De Oliveira:** Yeah.

**Henrique Luiz Sousa:** Valeu,

**Maicon Barbosa Fiuza:** Valeu,

**Henrique Luiz Sousa:** У.

**Maicon Barbosa Fiuza:** gente.

  
  

### A transcrição foi encerrada após 00:16:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr