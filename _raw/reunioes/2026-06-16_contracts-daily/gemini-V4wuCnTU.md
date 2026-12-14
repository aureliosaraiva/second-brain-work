# ð Observações  

 jun. 16, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MTZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?usp=drive_web&tab=t.69xgbx97if57) 

  
  

### Resumo

Reunião abordou atualizações de saúde e futebol com foco técnico no desenvolvimento de sistemas e assinaturas digitais.  
  
**Saúde e contexto esportivo**  
Relatada estabilidade nos exames médicos recentes. Discussão pontuou desempenhos das seleções de futebol e falhas no meio de campo brasileiro.  
  
**Desenvolvimento e Iframe**  
Ajustes de Iframe e Webhook foram liberados para prototipagem. Testes confirmaram estabilidade contratual enquanto a equipe verifica estruturas de URL de assinatura.  
  
**Correções e gestão técnica**  
Problemas nos Pull Requests foram solucionados e a interface do garantidor foi estabilizada. Correções em bugs de assinatura e mapeamento de campos seguem em andamento.

  
  

### Próximas etapas

  - \[Renata Dias Batista\] Ajustar URL assinatura: Finalizar a questao da URL de assinatura com a Click para garantir a geracao do link pela AutoEquity.
  - \[Renata Dias Batista\] Liberar PR: Abrir e liberar o pull request referente a funcionalidade de assinatura em tela.

  
  

### Detalhes

  - **Atualização sobre a Saúde de Henrique Luiz Sousa**: Henrique Luiz Sousa informou aos participantes que realizou exames médicos recentes, incluindo um eletrocardiograma e um exame de mapa de pressão, cujos resultados estão normais. O planejamento para o acompanhamento médico inclui a realização de um eletrodopler cardiograma e um teste de esteira para monitorar o comportamento do coração ([00:00:25](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.hrhcelcvtjon)).
  - **Análise do Desempenho da Seleção Brasileira e da Seleção do Marrocos**: Maicon Barbosa Fiuza, Henrique Luiz Sousa e Natan Rodrigues De Oliveira discutiram o desempenho da seleção brasileira e a recente partida contra o Marrocos ([00:01:40](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.qqkg2wlvl70k)). Henrique Luiz Sousa destacou que a seleção marroquina possui um desempenho consistente, mantendo 28 jogos de invencibilidade antes do confronto com o Brasil, além de ter eliminado seleções como a Espanha em 2022, e que Marrocos perdeu apenas dois jogos nos últimos 68 disputados ([00:02:45](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.ijj6vy7txcig)).
  - **Destaques da Copa do Mundo e Desempenho de Outras Seleções**: Guilherme Malinski, Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza comentaram sobre o desempenho do goleiro Vozinha, da seleção de Cabo Verde, observando que o número de seguidores do atleta no Instagram aumentou de 50 mil para 7 milhões após suas defesas ([00:03:48](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.95dmex310f9o)). Além disso, Natan Rodrigues De Oliveira mencionou que a seleção dos Estados Unidos apresentou um desempenho positivo, surpreendendo os participantes ([00:06:08](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.g8u09u7cwy3g)). Foi citado também que ocorreu um placar de 7 a 1 na Copa envolvendo a seleção de Curaçao ([00:04:14](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.6fkq2t176zcl)).
  - **Debate sobre o Meio de Campo da Seleção Brasileira**: Natan Rodrigues De Oliveira, Guilherme Malinski e Henrique Luiz Sousa discutiram a falta de qualidade no meio de campo da seleção brasileira, pontuando que jogadores como Bruno Guimarães não estão apresentando um bom desempenho ([00:04:14](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.6fkq2t176zcl)). Natan Rodrigues De Oliveira e Henrique Luiz Sousa comentaram que a entrada de jogadores como Endrick poderia ser necessária para melhorar a dinâmica da equipe. Igor Thaago foi mencionado como um centroavante que, embora atue na área, não tem recebido a bola adequadamente, tendo errado uma cabeçada crucial em lance recente, o que foi criticado por Henrique Luiz Sousa ([00:05:09](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.c2kqc8gdy7u5)).
  - **Desenvolvimento de Iframe e Webhook**: Renata Dias Batista explicou que o ajuste do Iframe para prototipagem estava pendente devido à ausência de informações sobre o Webhook, que foram liberadas por Dani no dia anterior. A equipe está focada na URL de assinatura, pois Natan Rodrigues De Oliveira notou uma diferença na estrutura e a equipe está verificando a questão com a Click para garantir a liberação e evitar problemas na geração do link de assinatura para a Auto Equity. Natan Rodrigues De Oliveira confirmou que testes de contratos realizados com Ner indicaram estabilidade ([00:06:56](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.eykyzzwhj9i1)).
  - **Atualização de Assinatura em Tela e Gestão de Pull Requests**: Renata Dias Batista testou com sucesso o primeiro item da assinatura em tela e está revisando o segundo. Renata Dias Batista mencionou que houve impedimentos na abertura do Pull Request devido a problemas na pipe que afetavam múltiplas pastas, mas que a situação foi resolvida e o Pull Request seria liberado em breve ([00:08:14](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.cnmt42wlwpp6)).
  - **Ajustes no Contracts, LAP e Garantidor**: Natan Rodrigues De Oliveira realizou ajustes na interface da LAP, atendendo aos feedbacks de Felipe sobre a nova interface e de André Nitor sobre os testes do garantidor ([00:08:14](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.cnmt42wlwpp6)). O problema relacionado ao não salvamento do garantidor no banco de dados foi corrigido, deixando o módulo de garantidor estável. Natan Rodrigues De Oliveira identificou um bug ao cancelar e recriar um contrato para a mesma proposta, no qual a assinatura não é gerada devido ao conflito com o processo anterior, e está trabalhando na correção deste item ([00:09:26](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.qllk01hh2zhe)).
  - **Configuração de Assinatura Automática e CXN**: Maicon Barbosa Fiuza informou ter consultado Dani sobre os ajustes na CXN, sendo orientado a tratar o chamado com Gabi Macedo, e aguarda uma resposta sobre a configuração. Além disso, Maicon Barbosa Fiuza está mapeando novos campos no Contracts e realizando ajustes no SGM com a colaboração de Claudinho ([00:09:26](https://docs.google.com/document/d/1BACgzo7HE8lwtEtisHQtVIeMAoyb15Ey-OAV4wuCnTU/edit?ouid=108913238464406425154#heading=h.qllk01hh2zhe)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ce497WsrCIl1bu7u_VgtDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 16, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:25

  

**Maicon Barbosa Fiuza:** E aí, Henrique? Bom dia.

**Henrique Luiz Sousa:** Fala, Maicel. Bom dia. E aí, tudo bem?

**Maicon Barbosa Fiuza:** Tudo bem? Você tu,

**Henrique Luiz Sousa:** Bom demais.

**Maicon Barbosa Fiuza:** cara, deu, tu foi do médico lá, deu algum resultado já as coisas?

**Henrique Luiz Sousa:** Eh, pô, por enquanto tá tudo normal e tem mais exames para

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** fazer. Eu já já passei, né, com com o médico, fiz um eletrocardiograma e olhei o resultado do mapa também de de pressão, tudo normal. Aí agora eu vou precisar fazer o eletrodopler cardiograma

**Maicon Barbosa Fiuza:** Ja.

**Henrique Luiz Sousa:** e um exame de esteira que eles colocam, eles te põe na esteira, vão te monitorar, vai fazer você correr, vai fazer você andar lá para acompanhar como que o seu coração se comporta, né? me sentindo quase um

**Maicon Barbosa Fiuza:** Caraca,

**Henrique Luiz Sousa:** atleta.

**Maicon Barbosa Fiuza:** já tá melhor que o Neymar já.

**Henrique Luiz Sousa:** Ai, e o Neymar vai jogar na no próximo jogo, será o

**Maicon Barbosa Fiuza:** Eu acho que no próximo ano só tá difícil, cara.

  
  

### 00:01:40

  

**Henrique Luiz Sousa:** próximo? Bom dia,

**Maicon Barbosa Fiuza:** E aí, Natal?

**Henrique Luiz Sousa:** Natã.

**Natan Rodrigues De Oliveira:** E aí, pessoal, bom dia.

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** Tão

**Maicon Barbosa Fiuza:** Estamos

**Henrique Luiz Sousa:** Bem,

**Natan Rodrigues De Oliveira:** bem?

**Henrique Luiz Sousa:** graças a Deus.

**Maicon Barbosa Fiuza:** bem?

**Henrique Luiz Sousa:** Você, ô Maicon, você é do time contra o Neymar, então?

**Maicon Barbosa Fiuza:** Ah, eu não tenho nada a favor, mas se ele se ele jogar, né? Tá bom. Mas o meu problema é que ele não joga aí.

**Henrique Luiz Sousa:** Eh, eu bom dia, Re.

**Renata Dias Batista:** B

**Maicon Barbosa Fiuza:** E aí?

**Henrique Luiz Sousa:** Eh, eu sem eu antes da da preparação da Copa para mim, eu já olhava para ele como um jogador aposentado, só ganhando dinheiro aqui no Santos, né? Mas comecei a analisar ali os números dele e e algumas coisas recente.

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** E, cara, eu acho que ele ainda é melhor do que muitos que estão na nossa seleção, né? Então, ainda tenho esperança que ele passe igual o Ronaldo lá em 2002, né?

  
  

### 00:02:45

  

**Maicon Barbosa Fiuza:** Pere.

**Henrique Luiz Sousa:** Chegue e se recupere.

**Maicon Barbosa Fiuza:** É, depois de Brasil Marrocos, todo mundo ficou desesperado, né? Aí a gente tá se apegando a qualquer coisa que puder.

**Henrique Luiz Sousa:** Eh,

**Maicon Barbosa Fiuza:** Tá

**Henrique Luiz Sousa:** eh, eh,

**Maicon Barbosa Fiuza:** difícil.

**Henrique Luiz Sousa:** mas eu tava vendo as estatísticas ali de Marrocos. Eh, acho que eu não lembro se eu não lembro desde quando, acho que nos últimos 68 jogos eles perderam só dois e eles chegaram para jogar com o Brasil com 28 jogos de invencibilidade e em 2022 eles eliminaram a Espanha e mais uma seleção grande na na nas eliminatórias, né? Então, apesar de falar: "Ah, Marrocos, tipo, eles são uma seleção boa, eles mantiveram o mesmo time que jogou lá em 2022 agora." Então tem tem uns

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** detalhes aí que o pessoal ignora, né? Fala: "Ah, o Brasil tem que ganhar todas".

**Maicon Barbosa Fiuza:** Vamos ver, né? Tá na

**Henrique Luiz Sousa:** É.

  
  

### 00:03:48

  

**Henrique Luiz Sousa:** É.

**Maicon Barbosa Fiuza:** torcida,

**Henrique Luiz Sousa:** E aí, e vocês, gente, vocês estão acompanhando a Copa? Estão torcendo pro Brasil?

**Guilherme Malinski:** E aquele goleirão lá do Cabo Verde,

**Henrique Luiz Sousa:** Goleiraço,

**Guilherme Malinski:** vocês viram na hora?

**Natan Rodrigues De Oliveira:** Vozinha,

**Maicon Barbosa Fiuza:** grande vozinha.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** vozinha grande.

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** Parou a

**Guilherme Malinski:** mano,

**Natan Rodrigues De Oliveira:** Tá

**Guilherme Malinski:** ele tinha 50.000 seguidor no Instagram tá com 7 milhões,

**Henrique Luiz Sousa:** Espanha.

**Maicon Barbosa Fiuza:** Caraca,

**Natan Rodrigues De Oliveira:** doideira.

**Guilherme Malinski:** mano. Cara, você é louco, mano. Da hora, hein, mano?

**Natan Rodrigues De Oliveira:** Sete.

**Guilherme Malinski:** Defendeu para cacete mesmo,

**Maicon Barbosa Fiuza:** 7 milhões de

**Guilherme Malinski:** mano. Foi só só defensiv caramba,

**Henrique Luiz Sousa:** É,

**Maicon Barbosa Fiuza:** netos.

**Natan Rodrigues De Oliveira:** Não, foi, foi doideira.

**Guilherme Malinski:** mano.

**Natan Rodrigues De Oliveira:** Foi doideira.

  
  

### 00:04:14

  

**Guilherme Malinski:** Do céu, da hora de ver,

**Henrique Luiz Sousa:** é.

**Guilherme Malinski:** viu? E ele tem 40 anos, o cara, mano. Da hora, hein?

**Natan Rodrigues De Oliveira:** Caramba.

**Guilherme Malinski:** Da hora para c\*\*\*\*\*\*.

**Natan Rodrigues De Oliveira:** Caramba.

**Henrique Luiz Sousa:** Eh, teve mais um 7 a 1 na Copa, né?

**Guilherme Malinski:** Teve do com curaçal,

**Henrique Luiz Sousa:** Graças a Deus não foi com com o Brasil.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Pô, mas complicado a gente, tipo,

**Guilherme Malinski:** Eu

**Natan Rodrigues De Oliveira:** a gente tá no mesmo patamar que curaçal, tá ligado? Vocês não,

**Henrique Luiz Sousa:** Eu

**Natan Rodrigues De Oliveira:** vocês não, vocês não sentem isso não, mano.

**Guilherme Malinski:** tô sentindo isso aí também, viu? О.

**Natan Rodrigues De Oliveira:** Boa.

**Henrique Luiz Sousa:** tô tentando ser um pouquinho mais otimista e acreditar Que que vai?

**Natan Rodrigues De Oliveira:** Bom dia.

**Henrique Luiz Sousa:** É só a gente ter meio campo, né? Não tem meio de

**Natan Rodrigues De Oliveira:** Não,

**Henrique Luiz Sousa:** campo.

**Natan Rodrigues De Oliveira:** então cara, eu não sou nemete, né, mas eu acho que ele é necessário justamente porque os nossos meio-ataque lá não tão

  
  

### 00:05:09

  

**Henrique Luiz Sousa:** Hum.

**Maicon Barbosa Fiuza:** Okay.

**Natan Rodrigues De Oliveira:** legal, cara.

**Guilherme Malinski:** Então,

**Natan Rodrigues De Oliveira:** Bruno Guimarães não tá legal,

**Guilherme Malinski:** mano,

**Natan Rodrigues De Oliveira:** tá ligado?

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Então, pô, às vezes vai que, né, se ele entra aí no futuro, vai que dá uma melhorada

**Henrique Luiz Sousa:** Uhum. Eh, e acho que você resumiu bem o que eu o que eu sinto.

**Natan Rodrigues De Oliveira:** ali.

**Henrique Luiz Sousa:** É, é isso. Eh, se tivessem jogadores um pouco melhores, eu falaria: "Pô, a gente não precisa de Neymar". Mas olhando pro que a gente tá tá vendo aí, olhando pro Igor, Igor Thaago, Bruno Guimarães, cara, Neymar joga com um pé só

**Natan Rodrigues De Oliveira:** Exat. Esse cara é outro, tá?

**Henrique Luiz Sousa:** ali.

**Natan Rodrigues De Oliveira:** Igor Thaago. Aí tem que tirar ele e botar o Hendrick aí para ver se dá uma se dá uma animada ali. Pô, o cara o cara é aquele centro centroavante clássico,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** né, de pô que fica só lá dentro da área, banheira mesmo, para tentar virar e acertar o gol, mas mesmo assim não tá dando certo, né?

  
  

### 00:06:08

  

**Natan Rodrigues De Oliveira:** A bola não tá chegando nele assim.

**Henrique Luiz Sousa:** É, não. E e quando chega ele erra a cabeçada.

**Natan Rodrigues De Oliveira:** É.

**Henrique Luiz Sousa:** Onde já se viu aquele aquele erro, cara? A bola cruzada era só ele encostar a cabeça na bola. É a é o ofício dele, a especialidade dele. Ele erra. Podia cabecear para fora,

**Natan Rodrigues De Oliveira:** Pode crer.

**Henrique Luiz Sousa:** podia cabecear na mão do goleiro, mas não podia errar, cara.

**Natan Rodrigues De Oliveira:** Pode crer,

**Henrique Luiz Sousa:** a bola daquele

**Natan Rodrigues De Oliveira:** pode crer.

**Henrique Luiz Sousa:** jeito.

**Natan Rodrigues De Oliveira:** Uma coisa que eu fiquei que eu fiquei bastante surpreso foi Estados Unidos. Estados Unidos jogou bola bonitinho,

**Henrique Luiz Sousa:** Jogou bem,

**Natan Rodrigues De Oliveira:** bonitinho.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Caramba, não esperava isso

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** não. Mas bora lá, gente.

**Guilherme Malinski:** Bora,

**Henrique Luiz Sousa:** Bora lá.

**Guilherme Malinski:** bora.

**Natan Rodrigues De Oliveira:** Trabalhar durante o copo é triste, mas é o jeito.

  
  

### 00:06:56

  

**Natan Rodrigues De Oliveira:** Vou compartilhar aqui a tela

**Maicon Barbosa Fiuza:** Да.

**Natan Rodrigues De Oliveira:** hoje.

**Henrique Luiz Sousa:** está nos planos em 2030 tirar férias e assistir a Copans.

**Maicon Barbosa Fiuza:** Bom demais.

**Natan Rodrigues De Oliveira:** Com certeza. Pequenas evoluções. Temos nada. Eh, ifame quer comentar?

**Renata Dias Batista:** Eh, esse aí a gente ainda não fez o M para prot tava faltando as as informações ali do do Webhook. Eh, a Dani liberou ontem, então já vou colocar aqui. E aí agora a gente tá com o último detalhe ali, que é a questão da URL de assinatura. Eh, o Nathan notou ali que tá diferente do que costuma tá. E aí a gente tá conversando ali com a Click para poder ver se é isso mesmo, eh, pra gente poder liberar para autoequit continuar e usando, né? Senão a gente não vai ter essa, essa esse problema aí deles não não conseguirem gerar o link de assinatura.

**Natan Rodrigues De Oliveira:** Beleza, beleza. Eh, só para dar um feedback aqui também, ontem a gente tava testando alguns contratos, eu com o Ner ali e aí todos passaram de boa, né?

  
  

### 00:08:14

  

**Natan Rodrigues De Oliveira:** Então, acho que tá ficando cada vez mais estável. Só falta mesmo essa questão do link para auto equity. Beleza? Eh, assinatura em tela. Manda

**Renata Dias Batista:** Eh, esse primeiro eu testei,

**Natan Rodrigues De Oliveira:** aí

**Renata Dias Batista:** funcionou aqui certinho. Eh, aliás, o de baixo que é o o Isso.

**Natan Rodrigues De Oliveira:** o F1 aqui,

**Renata Dias Batista:** É,

**Natan Rodrigues De Oliveira:** né?

**Renata Dias Batista:** só que aí eu não consegui abrir o PR porque tá dando problema na pipe e a pipe tá dando problema do de link e tudo mais em várias outras pastas. Aí agora eu já acabei de resolver, vou vou abrir o PR liberar esse. E aí o de cima eu só tô revisando mesmo para poder ver certinho e também já consigo liberar daqui a pouquinho.

**Natan Rodrigues De Oliveira:** Beleza, isso aqui já tá encaminhado, então. Massa.

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** É, outros outros segmentos aqui do contracts. Eu fiz um subisso, cara, já eu fiz ajuste na LAP, tanto pra questão que eu tava comentando ontem, né, que o Felipe trouxe sobre a nova interface ali da Lap, né, quanto também pra questão do que o André Nitor trouxe também dos testes do garantidor.

  
  

### 00:09:26

  

**Natan Rodrigues De Oliveira:** a gente não tava salvando o garantidor em banco e aí na hora da assinatura a gente não tava preenchendo as informações dele, mas isso aqui já foi ajustado, tá? Garantidor tá 100%. Aí, eh, só esse bug que eu abri, né, que testando ontem também, essa parte do garantidor, eu vi que quando você cancela um contrato e cria um outro contrato paraa mesma proposta, né, eh, você solicita a assinatura, parece que não tá gerando assinatura ali, parece que ele tá eh entendendo que já existe uma assinatura em processo, que é da assinatura do contrato anterior por conta da mesma Lap, né? Aí eu só tô ajustando esse cara pra gente não ter esse problema, tá? Outros segmentos é isso. Poofice não estamos fazendo agora. E assinatura automática manda aí,

**Maicon Barbosa Fiuza:** Boa, boa,

**Natan Rodrigues De Oliveira:** Mar.

**Maicon Barbosa Fiuza:** cara. Eu conversei ontem com a com a Dani, que é a pessoa que tava fazendo os ajustes lá para re na parte da CXN, para ver se seria com ela essa parte aí do chamado. Ela falou que não era, né? com acho que a Gabi Macedo, que é a pessoa que a Kate até indicou ali no próprio chamado. Aí eu deixei fregado esse cara porque a gente tá esperando a resposta ali ainda dessa configuração. Aí eu aproveitei e puxei os dois de baixo ali, que é o tanto o ajuste aqui pra gente mapear esse campo novo no contrads quanto na no SGM, né? Então, o do Conts já tá em draft ali e o do SGM eu tô fazendo agora aqui com o Claudinho.

**Natan Rodrigues De Oliveira:** Fechou, gente, de bard. É isso. Eh, vocês têm algum comentário, algum algum ponto?

**Guilherme Malinski:** Acho que nenhum. Boa.

**Natan Rodrigues De Oliveira:** Beleza, é isso então.

**Henrique Luiz Sousa:** Fechou.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Guilherme Malinski:** Valeu, galera.

**Renato Filippelli:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Eu bom

**Renata Dias Batista:** Vale

**Natan Rodrigues De Oliveira:** Ho.

**Henrique Luiz Sousa:** gente. Bom almoço.

  
  

### A transcrição foi encerrada após 00:11:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr