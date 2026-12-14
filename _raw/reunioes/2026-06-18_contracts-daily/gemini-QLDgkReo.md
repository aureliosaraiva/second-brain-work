# ð Observações  

 jun. 18, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MThUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?usp=drive_web&tab=t.p5pv7gmdzu21) 

  
  

### Resumo

Reunião alinhou fluxos de integração para Click Sign e aprovou uso de canal para revisões técnicas.  
  
**Atualizações técnicas e métricas**  
Discussões abordaram limitações de hardware recentes e ajustes necessários nas métricas de monitoramento de contratos em limbo.  
  
**Integração e telas assinatura**  
A implementação da integração com Click Sign avançou para produção após ajustes de configuração. Telas de assinatura estão em fase final de revisão para garantir estabilidade.  
  
**Fluxo de revisões código**  
A equipe decidiu centralizar publicações de pull requests no canal Core Components Code Review para melhorar a visibilidade entre grupos. Melhorias de resiliência e dashboards foram iniciadas.

  
  

### Próximas etapas

  - \[The group\] Ajustar Métricas Contratos: Observar e melhorar as métricas enviadas referentes aos contratos que estão no limbo.
  - \[Natan Rodrigues De Oliveira\] Testar Nova URL: Testar a esteira atual de auto equity com a nova URL e implementar a busca ou leitura dessa URL.
  - \[Renata Dias Batista\] Ajustar PRs: Ajustar os pull requests pendentes para finalizar as duas últimas tarefas de desenvolvimento.
  - \[Maicon Barbosa Fiuza\] Verificar Acesso Click Sign: Verificar se Gabri Macedo possui acesso ao Click Sign e comunicar o status ao Henrique.
  - \[Henrique Luiz Sousa\] Obter Acesso: Buscar outros meios de acesso ao Click Sign caso Gabri Macedo não possua permissão.
  - \[Maicon Barbosa Fiuza\] Enviar PR Resiliência: Finalizar e enviar o pull request de resiliência e comunicação com o Click Sign para revisão.
  - \[Maicon Barbosa Fiuza\] Criar Painel: Iniciar o desenvolvimento do painel de controle conforme planejado.
  - \[The group\] Usar Canal Review: Publicar os pull requests no canal Core Components Code Review e marcar o time para garantir a visibilidade.

  
  

### Detalhes

  - **Discussão inicial e atualizações de tecnologia**: Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira e Renata Dias Batista conversaram sobre o recente anúncio da Rockstar Games relacionado ao jogo GTA 6 e as possíveis limitações de hardware para executá-lo em computadores ([00:00:21](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.xa726o5u3q7i)). Maicon Barbosa Fiuza, Natan Rodrigues De Oliveira e Renata Dias Batista também comentaram sobre uma atualização recente na interface do Gemini, que passou a ser exibida ao lado do microfone ([00:01:19](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.819k1xk3jx8i)). Adicionalmente, Natan Rodrigues De Oliveira compartilhou que está organizando suas refeições com marmitas durante a semana devido à rotina de trabalho ([00:02:18](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.1wegii59zasi)).
  - **Ajuste de métricas de contratos**: Natan Rodrigues De Oliveira abriu um card focado no ajuste das métricas de contratos para melhor monitorar aqueles que estão "no limbo". Foi solicitado que, quem tiver disponibilidade, auxilie na observação desses contratos em paralelo para otimizar as métricas enviadas ([00:04:45](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.x4sb9tfa8ljc)).
  - **Implementação de assinatura e configuração de Click Sign**: Natan Rodrigues De Oliveira informou que o pull request para a integração com Click Sign será movido para o ambiente de produção, após a conclusão dos ajustes de cancelamento e configuração de segredos ([00:04:45](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.x4sb9tfa8ljc)). Devido a uma mudança na URL, o time precisa realizar testes com o fluxo de auto equity para garantir a estabilidade, com o objetivo de ativar a flag de produção na segunda-feira ([00:05:50](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.qhfxu5jmw0g0)). Maicon Barbosa Fiuza está buscando confirmação de acesso com Gabri Macedo e, caso não obtenha sucesso, Henrique Luiz Sousa se prontificou a buscar outros meios ([00:07:06](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.qgk1oky7m61h)).
  - **Desenvolvimento de telas de assinatura**: Renata Dias Batista está revisando dois pull requests de telas de assinatura, com o apoio de Natan Rodrigues De Oliveira, e trabalhando para concluir as duas últimas tarefas pendentes. Apesar de enfrentar desafios pontuais com robôs e pipelines, o objetivo é finalizar esses ajustes durante o dia ([00:05:50](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.qhfxu5jmw0g0)).
  - **Melhorias de resiliência e painéis de controle**: Maicon Barbosa Fiuza está trabalhando na implementação de um mecanismo de resiliência, incluindo um circuito de repetição para a comunicação com o Click Sign. Enquanto aguarda a resolução de dependências de outros itens, Maicon Barbosa Fiuza também iniciou a criação de um painel de controle (dashboard) para acompanhar o status e o progresso das atividades ([00:08:12](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.a5p0ndfm2o2j)).
  - **Proposta de utilização do canal de Code Review**: Renato Filippelli propôs que a equipe passe a utilizar o canal do Slack "Core Components Code Review" para publicar seus pull requests, visando aumentar a visibilidade e o engajamento entre as diferentes equipes ([00:09:05](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.biwsb5kursv6)). Natan Rodrigues De Oliveira sugeriu que, ao postar nesse canal, a equipe mencione a squad, pois o canal possui um alto volume de publicações e costuma ser mantido silenciado pelos participantes ([00:10:26](https://docs.google.com/document/d/18N4QAT8Upg9eJplkJNsWGjnBFIYFqlqSzGPQLDgkReo/edit?ouid=108913238464406425154#heading=h.o2d0rl26jvc8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OfN0l9Xo4Imi6YC2vUO4DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## \[Contracts\] Daily - Transcrição

### 00:00:21

  

**Maicon Barbosa Fiuza:** E aí, Nathan? Belezinha. Alô.

**Natan Rodrigues De Oliveira:** Alô.

**Maicon Barbosa Fiuza:** Eu saindo da tela aqui agora que eu vi fechar a

**Natan Rodrigues De Oliveira:** Você dá um oi, vai sair de mansinho assim.

**Maicon Barbosa Fiuza:** porta.

**Natan Rodrigues De Oliveira:** Falei: "c\*\*\*\*\*\*, que que tá acontecendo?" Ei,

**Maicon Barbosa Fiuza:** Ai hum.

**Natan Rodrigues De Oliveira:** Rockstar Games lançou a braba aqui,

**Maicon Barbosa Fiuza:** Ah, não.

**Natan Rodrigues De Oliveira:** hein?

**Maicon Barbosa Fiuza:** Vai diar.

**Natan Rodrigues De Oliveira:** Pré-orders começa semana que vem, dia 25.

**Maicon Barbosa Fiuza:** Ih. Ih, esse aqui é de o GTA. Vai já tá até que tem um precinho já dessa brincadeira.

**Natan Rodrigues De Oliveira:** Ah, pergunta não,

**Maicon Barbosa Fiuza:** Não tem jeito,

**Natan Rodrigues De Oliveira:** meu amigo.

**Maicon Barbosa Fiuza:** né? Vamos ter que trabalhar, né?

**Natan Rodrigues De Oliveira:** Pena que aqui não tem hora extra, né?

**Maicon Barbosa Fiuza:** Não, rapaz. Era 24 horas por dia só para GTA 6.

  
  

### 00:01:19

  

**Natan Rodrigues De Oliveira:** Putz, pior que eu não consigo. Não sei nem se eu consigo jogar, mano, porque meu PC, eu tenho, eu tenho uma quinta, uma 40 60 aqui, né?

**Maicon Barbosa Fiuza:** Nem.

**Natan Rodrigues De Oliveira:** Mas eu não sei se ela tanca.

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** talvez colocar no

**Maicon Barbosa Fiuza:** botar ela para botar a b\*\*\*\*\*\*\*

**Natan Rodrigues De Oliveira:** mínimo.

**Maicon Barbosa Fiuza:** para para tancar GTA. Ela vai ter que dar o jeito

**Natan Rodrigues De Oliveira:** Então eu eu acho que eu vou ter que colocar no mínimo e upscale,

**Maicon Barbosa Fiuza:** dela.

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** Ser obrigado a lançar um console.

**Natan Rodrigues De Oliveira:** E aí, R?

**Maicon Barbosa Fiuza:** E aí,

**Renata Dias Batista:** Ei, gente, bom dia.

**Maicon Barbosa Fiuza:** bom

**Renata Dias Batista:** Ja.

**Maicon Barbosa Fiuza:** dia. O MIT de vocês atualizou também, ó. Tem um negócio do ES Gemini que ele fica agora do lado do microfone, do lado esquerdo.

**Natan Rodrigues De Oliveira:** Tem aqui,

**Maicon Barbosa Fiuza:** Doideira, bicho.

  
  

### 00:02:18

  

**Maicon Barbosa Fiuza:** Tá fazer pergunta pro Gemin no meio da reunião agora aqui.

**Renata Dias Batista:** Agora as entrevistas de emprego vão ficar difíceis, hein? Estou aqui te mandando o chat.

**Natan Rodrigues De Oliveira:** Ne.

**Renata Dias Batista:** Você vai pesquisando enquanto,

**Maicon Barbosa Fiuza:** Uhum.

**Renata Dias Batista:** enfim. Mas o meu não atualizou ainda não. M.

**Maicon Barbosa Fiuza:** É o meu apareceu hoje agora.

**Natan Rodrigues De Oliveira:** O meu apareceu hoje também. Ontem não tava não.

**Maicon Barbosa Fiuza:** E o Gui falou que não vai conseguir.

**Natan Rodrigues De Oliveira:** Pronto, pedi minha marmita. Cara, essa semana eu não consegui cozinhar, mano. Vai ser a semana inteira de

**Maicon Barbosa Fiuza:** Poxa,

**Natan Rodrigues De Oliveira:** marmita.

**Maicon Barbosa Fiuza:** mas tipo, nem à noite tu tá conseguindo comer uma comidinha caseira.

**Natan Rodrigues De Oliveira:** Não, aí à noite, sim. Aí à noite eu faço, mas assim, é aquela comida caseira de janta nordestina, né? Eu faço cuscuz. Batata doce, banana, banana da terra, aquele queijo, tá ligado?

  
  

### 00:03:49

  

**Maicon Barbosa Fiuza:** Poxa

**Henrique Luiz Sousa:** Bom demais,

**Natan Rodrigues De Oliveira:** Tô sobrevivendo assim.

**Henrique Luiz Sousa:** hein?

**Renata Dias Batista:** Banana da terra.

**Natan Rodrigues De Oliveira:** Essa semana eu coloco

**Renata Dias Batista:** Você faz como?

**Natan Rodrigues De Oliveira:** eh coloco na água para cozer.

**Renata Dias Batista:** Hum. Deve ser bom.

**Natan Rodrigues De Oliveira:** É bom,

**Renata Dias Batista:** Só com frita.

**Natan Rodrigues De Oliveira:** é bom, é muito bom. E aí, Henrique? Bom

**Henrique Luiz Sousa:** E aí, gente,

**Natan Rodrigues De Oliveira:** dia.

**Henrique Luiz Sousa:** bom

**Maicon Barbosa Fiuza:** Bom dia,

**Henrique Luiz Sousa:** dia.

**Natan Rodrigues De Oliveira:** Ô, bora lá. Alguém manda a tela

**Maicon Barbosa Fiuza:** Ora suan tá braba aqui

**Natan Rodrigues De Oliveira:** aí.

**Henrique Luiz Sousa:** Bora lá,

**Maicon Barbosa Fiuza:** gente

**Henrique Luiz Sousa:** que falar de coisa gostosa na hora do almoço é difícil,

**Natan Rodrigues De Oliveira:** É complicado, né?

**Henrique Luiz Sousa:** hein?

**Maicon Barbosa Fiuza:** criminoso. Deixa eu puxar aqui o pequenas evoluções. Tem um invalidation com o Natã. E pode falar Natã.

  
  

### 00:04:45

  

**Natan Rodrigues De Oliveira:** Ah, tá. Não, beleza. Isso aí já já passou.

**Maicon Barbosa Fiuza:** Já foi,

**Natan Rodrigues De Oliveira:** Pode pode ir para Danar.

**Maicon Barbosa Fiuza:** vou te donar.

**Natan Rodrigues De Oliveira:** Aí eu abri, só abri um card ali, ajuste de métrica de contratos e tal, pra gente ir observando aí, quem puder pegar, né, em paralelo ali, só pra gente poder observar um pouco melhor os contratos que estão no limbo e talvez melhorar ali as métricas que a gente manda sobre os contratos ali,

**Maicon Barbosa Fiuza:** Boa,

**Natan Rodrigues De Oliveira:** beleza?

**Maicon Barbosa Fiuza:** mano. Ah, implementar frame da click. Tem alguns reviews aqui com re e com latan.

**Renata Dias Batista:** Eh, esse aí o Nathan se disponibilizou ontem a me ajudar e aí tá faltando eh bastante coisinha ali para poder finalizar. E aí então estão com ele se aí.

**Natan Rodrigues De Oliveira:** Beleza, posso falar? Eh, não, esse cara, o PR eu já vou colocar paraa produção, tá? o PR que a gente tinha aberto, porque aí eu já fiz alguns ajustes para cancelamento, já fiz eh a configuração da Secrets também, então a gente pode colocar, eu só preciso ver aquele último card ali,

  
  

### 00:05:50

  

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** vou colocar, vou vou mover para doing ali, porque a gente não, a gente mudou, quer dizer, a gente teve uma mudança na URL e aí eu preciso testar com Neri, principalmente para esteira atual de auto equity, para ver se não vai quebrar, né? Então tem que implementar também a busca dessa URL ou leitura e testar com autoecut. E aí, finalizando isso, a gente já consegue segunda-feira ali, pelo pelo menos segunda-feira a gente já consegue ligar a flag de produção, ver de passar alguns contratos ali, ver como é que fica e é isso.

**Maicon Barbosa Fiuza:** Show demais, gente. Ah, telas de assinatura em tela. Tem alguns com aqui.

**Renata Dias Batista:** Eh, tem dois en review, acho que o Natan acabou de aprovar um e aí eu já vou eh conferir ali e passar para Don os outros. Eh, eu ainda tô apanhando um pouquinho dos robozinho ali de pé. Parece que eu fiquei uns uns meses sem abrir pé. E aí tá tá tá tensa pegar todos os robôs ali de uma vez. Eh, eu tenho uma pipelinezinha ali que eu vou conferindo antes, mas sempre parece uma coisa nova ali.

  
  

### 00:07:06

  

**Renata Dias Batista:** Mas aí então eu tô ajustando esses PRs. Faltando mesmo para para desenvolver. Tô faltando as duas últimas tarefas, então eu tô só ajeitando porque uma precisa da outra. Eh, então só ajeitando ali os PRs mesmo para finalizar com as outras duas que eu acredito que deve dar para finalizar hoje.

**Maicon Barbosa Fiuza:** Boa. Esse acho que já foi, né? Os outros segmentos.

**Natan Rodrigues De Oliveira:** Eh, estamos só esperando ali uns testes, né?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** E por enquanto podemos deixar em developi.

**Maicon Barbosa Fiuza:** Não, perfeito, mano. Esse daqui ficou para Q3, né? Assinatura automática boa. Esse daqui eu falei com o Bajo ontem, ele também tá sem assinatura. E o Vini lá de Lowan, ele acabou saindo da Creditos. Aí eu tinha falado acho que com a Dani, acho que é a pessoa que tinha ajudado a a parte lá da CRICK e ela me recomendou uma Gabri Macedo, que ela falou que provavelmente tem acesso. Aí eu mandei mensagem para ela agora de manhã, ela tá dando uma olhada se ela realmente tem.

  
  

### 00:08:12

  

**Maicon Barbosa Fiuza:** Aí eu deixei plegada essas duas que é implementação em si, né, para testar em stage. Tá desenvolvido, mas tem que testar, né? Ah, eu deixei flegado. Essa daqui é a da configuração, né? Tá fegado. E para aproveitar esse tempinho, eu tô puxando o que eu puxaria mais no final. Então, a gente tinha conversado de melhorar a resiliência, né? Deixar um secret break, um retry nessa comunicação com a click sign. Então, esse daqui já tá quase aberto, PR. Deixa eu ver se o cloud terminou ali já. Aí eu já mando lá para review.

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** Esse não tem dependência das outras, então vai dar para seguir. E também a gente falou muito de ter um dash, né? Então eu já vou aproveitar e puxar do dash aqui enquanto essas daqui estão bloqueadas.

**Henrique Luiz Sousa:** Ô, ô, Maicon, eh, assim que ela te responder, você me avisa, por favor.

  
  

### 00:09:05

  

**Henrique Luiz Sousa:** Se ela falar que não consegue também você me fala que eu já vou tentar

**Maicon Barbosa Fiuza:** Perfeito.

**Henrique Luiz Sousa:** outros meios aqui.

**Maicon Barbosa Fiuza:** Boa,

**Henrique Luiz Sousa:** M.

**Maicon Barbosa Fiuza:** gente. de quadro. É isto Vai

**Renato Filippelli:** Oi.

**Maicon Barbosa Fiuza:** Ja.

**Renato Filippelli:** Eh, eu queria propor um uma coisa aqui com vocês. Veja se faz sentido. Hoje a gente tem um canal Core Components Code Review. Então a gente coloca todos as PRs relacionadas a core components.

**Maicon Barbosa Fiuza:** Угуm.

**Renato Filippelli:** Ali tem a visão cross produto, cross time. Eu acho interessante a gente começar a utilizar aquele canal também para para as nossas PRs. Ã, por quê? dá visibilidade do que a gente tá fazendo e até engajamento da galera quando a gente lançar alguma feature ou não, ou analisar código, ficar mais eh interessado ali no no que tá acontecendo em em contracts. Faz sentido para vocês? Eu acho que vai ser legal a experiência ali e até a gente começar a usar aquele canal, vocês vão ver que outras pessoas também publicam bastante ali e dá para ter uma visão do que que tá rolando na esteira como um todo, independente do produto.

  
  

### 00:10:26

  

**Renato Filippelli:** Eu vou marcar vocês, não sei se estão todos lá e o Slack vai dedourar aqui, não tá?

**Natan Rodrigues De Oliveira:** Beleza.

**Renato Filippelli:** Eson.

**Maicon Barbosa Fiuza:** О.

**Renato Filippelli:** É isso. Ah, só o Gui não tá não precisa. parte é

**Natan Rodrigues De Oliveira:** Beleza. Ah, e quando postarem o o PR de vocês lá,

**Renato Filippelli:** isso.

**Natan Rodrigues De Oliveira:** por favor, marca a squad lá, porque aquele canal eu deixo deixo e eh desabilitado, porque realmente é muito muito PR que aparece lá, tá? Senão a gente se perde ali

**Maicon Barbosa Fiuza:** Bo

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** também.

**Henrique Luiz Sousa:** Acho que vale sempre marcar o arroba lá do time, né?

**Renato Filippelli:** Boa.

**Natan Rodrigues De Oliveira:** Fechou.

**Henrique Luiz Sousa:** Fechado. Então galera,

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Renato Filippelli:** Valeu,

**Maicon Barbosa Fiuza:** É isso, gente.

**Henrique Luiz Sousa:** bom bom trabalho.

**Maicon Barbosa Fiuza:** Valeu,

**Renata Dias Batista:** Valeu, gente. Até mais. Yeah.

**Henrique Luiz Sousa:** Mais

  
  

### A transcrição foi encerrada após 00:11:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr