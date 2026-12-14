# ð Observações  

 jun. 24, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MjRUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?usp=drive_web&tab=t.85x4ttnssu3c) 

  
  

### Resumo

A reunião abordou atualizações técnicas de desenvolvimento, fluxos de armazenamento de documentos e integrações críticas pendentes.  
  
**Atualizações de desenvolvimento técnico**  
Tarefas de gerenciamento de documentos foram atualizadas com correções em revisões de código. A equipe moveu spikes de dados mestres para conclusão.  
  
**Arquitetura e armazenamento documental**  
Confirmou-se o armazenamento documental na plataforma Documents. Discutiu-se a persistência de dados no back office para otimizar requisições.  
  
**Pendências e integrações externas**  
Bloqueios na tarefa Tokit e a dependência de respostas da Serasa e TransUnion foram identificados como críticos. Decidiu-se buscar aprovações técnicas urgentes.

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva\] Atualizar Brand: Atualizar a brand e solicitar review dos colegas.
  - \[Gustavo Akira Uekita\] Aprovar PR: Solicitar a aprovação do PR ao Zanon.
  - \[Gustavo Akira Uekita\] Localizar Tech Lead: Identificar o responsável pela liderança técnica digital para validar as alterações enquanto o Aurélio estiver de férias.
  - \[Gustavo Akira Uekita\] Consultar Valéria: Conversar com Valéria para entender a prioridade e expectativa de uso das tarefas de topup.
  - \[Luiz Morais\] Propor Abordagem Mock: Definir a estratégia de mocks e compartilhar o objeto com Mateus para evitar bloqueios no desenvolvimento.
  - \[Luiz Morais\] Analisar Integração Vistoria: Verificar se a vistoria persiste dados na plataforma para evitar requisições desnecessárias.

  
  

### Detalhes

  - **Revisão de Código e Atualizações de Tarefas**: Thiago Lobo Da Silva informa que o "pull request" referente ao gerenciador de documentos e aos logs do "Personal" está em revisão. Foi identificado que um detalhe sobre o "product name center" não havia sido selecionado corretamente, e Thiago Lobo Da Silva está realizando a correção necessária para solicitar uma nova revisão ([00:00:19](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.drb6mn5w0f0k)) ([00:10:34](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.b1ooxdf9a4ea)).
  - **Discussão sobre a Copa do Mundo e Contexto da Equipe**: A equipe dedica parte da reunião para discutir o desempenho e a classificação das seleções na Copa do Mundo, incluindo os cenários de classificação para o Brasil, o próximo jogo contra a Escócia e o impacto potencial de cartões amarelos no elenco para as fases de mata-mata ([00:02:48](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.ec3jroenhzoh)).
  - **Armazenamento de Documentos**: Mateus Alcova questiona onde os documentos de residência e renda são armazenados após o upload. Gustavo Akira Uekita e Thiago Lobo Da Silva esclarecem que todos esses documentos são direcionados para a plataforma "Documents", e não para o sistema "Trust" ([00:11:37](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.3k7ndryovx2i)).
  - **Atualizações de Tarefas e "Spikes"**: Gustavo Akira Uekita relata que moveu algumas tarefas para a coluna "Done", incluindo os dois "spikes" de MD (Master Data) e a inclusão de "salary slip" no "enum" de tipo de documento, além de confirmar que a implementação do provedor está concluída ([00:12:39](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.xghw77shdt2o)).
  - **Implementação de Portal de Operações**: Luiz Morais informa a conclusão do "spike" para decisões assistidas no portal de operações e a implementação de um interceptor para forçar o status "grayone" no gerenciador de documentoscopia, que atualmente está em fase de validação ([00:13:44](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.t03n4c8zl6h6)).
  - **Arquitetura de Back Office e Integração**: Luiz Morais está revisando o plano para a tarefa de análise no "back office" e discutindo com Mateus Alcova sobre a referência aos IDs de documentos. Luiz Morais investiga como o processo de vistoria persiste esses dados na plataforma para evitar requisições desnecessárias ao "Trust", sugerindo o uso de cache caso sigam os padrões existentes ([00:13:44](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.t03n4c8zl6h6)).
  - **Desenvolvimento de Componentes e Simulação de Dados**: Mateus Alcova confirma que está trabalhando na geração de componentes e, para evitar bloqueios, planeja definir "endpoints" no lado do BFF (Backend for Frontend) para utilizar dados simulados ("mocks"). Luiz Morais se coloca à disposição para fornecer esses objetos de teste para auxiliar no desenvolvimento ([00:16:32](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.g69cy5zpen4)) ([00:23:18](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.5a01qb7nlgwi)).
  - **Bloqueio na Tarefa "Tokit"**: Gustavo Akira Uekita e a equipe discutem uma tarefa bloqueada no "Tokit" que aguarda definições sobre o recurso de "additional top up". Como Eduardo Costa e Aurélio estão ausentes, o time avalia buscar aprovação técnica com Zanon ou contatar Valéria para entender a prioridade e a expectativa de entrega, a fim de evitar que a tarefa permaneça parada ([00:12:39](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.xghw77shdt2o)) ([00:17:33](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.m1oqt5farxa2)).
  - **Integração com a TransUnion**: Gustavo Akira Uekita explica que o time aguarda respostas da Serasa sobre os campos necessários para criar um novo "driver" da política de recuperação de documentos não estruturados. Essa etapa é fundamental para a definição do "policy ID". O time monitora o prazo de entrega estipulado para o dia 6 e a janela de resposta da TransUnion, que pode levar até 10 dias úteis ([00:21:01](https://docs.google.com/document/d/1Oq4_EIiQb46QOaLewV2v8l-e3XRJb6701FZDn17unG0/edit?ouid=108913238464406425154#heading=h.chjzah3wqudm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0x0XxKL1s8HvWElILhx2DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 24, 2026

## \[Trust\] Daily - Transcrição

### 00:00:19

  

**Thiago Lobo Da Silva:** Bom dia.

**Gustavo Akira Uekita:** Oi. Tchau. Tchau.

**Thiago Lobo Da Silva:** Belezinha.

**Gustavo Akira Uekita:** Beleza. É, cara, eu vi seu PR lá, eu só coloquei um

**Thiago Lobo Da Silva:** Não, boa. Perfeito. Tá certo mesmo.

**Gustavo Akira Uekita:** comentário.

**Thiago Lobo Da Silva:** Mandei o áudio de revisar aqui. Ele achou o um produto name center aqui. Perfeito.

**Gustavo Akira Uekita:** Tranquilo. Aá, às vezes se perde um pouco mesmo.

**Thiago Lobo Da Silva:** É, se perdeu no meio. Não, perfeito.

**Gustavo Akira Uekita:** É.

**Thiago Lobo Da Silva:** Vou dar um update na brand aqui já.

**Gustavo Akira Uekita:** Hum.

**Thiago Lobo Da Silva:** Tá aí eu já corrijo e peço seu

**Gustavo Akira Uekita:** Boa.

**Thiago Lobo Da Silva:** review.

**Gustavo Akira Uekita:** Nossa. Ah, não. E se perde às vezes, tipo, quando eu fui, eu pedi para ela criar as atividades, né, do no Gira,

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** ela criou duplicado às vezes.

  
  

### 00:01:15

  

**Gustavo Akira Uekita:** Aí eu tô verificando o que que é duplicado, o que que não é, enquanto eu tô fazendo, né, tipo, para não ficar gastando token à toa também.

**Thiago Lobo Da Silva:** Total meu. Não, às vezes eu tô indo pro meu pessoal aqui porque eu tenho Max, né, que minha noiva tá usando agora que é um agente ajudando nada no trabalho, a gente divide. Cara, tem um canal muito bom. Eu eu já tinha visto alguns vídeos desse canal, mas eu não sabia que ele postava tanto conteúdo.

**Gustavo Akira Uekita:** Sério?

**Thiago Lobo Da Silva:** Você deve conhecer Renato

**Gustavo Akira Uekita:** Posto

**Thiago Lobo Da Silva:** Augusto.

**Gustavo Akira Uekita:** car. Eu não vou lembrar de nome não,

**Thiago Lobo Da Silva:** Deixa eu te mandar ele.

**Gustavo Akira Uekita:** cara. Eu eu eu eu só lembro de cara praticamente.

**Thiago Lobo Da Silva:** É também. Renato Augusto nome muito comum, né? Tipo,

**Gustavo Akira Uekita:** Cara, se você falar Renato Augusto para mim,

**Thiago Lobo Da Silva:** mas ele é Corinthians,

**Gustavo Akira Uekita:** eu vou pensar que é o é Corinthians.

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** É o jogo, é o camisa oito.

  
  

### 00:02:06

  

**Thiago Lobo Da Silva:** Brabo. Ah, esse cara aqui, ele fala de system design,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo Da Silva:** de livros, pô. É muito bom o canal dele. Tudo bem que meio que ele faz um conteúdo igual ao ao canal lá que é o, cadê? Que é o Hello Interview,

**Gustavo Akira Uekita:** sim,

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** sim, sim. Esse esse eu lembro de de cabeça,

**Thiago Lobo Da Silva:** É.

**Gustavo Akira Uekita:** porque eu lembro que tem uma época que eu tava estudando para fazer entrevista na antiga empresa. Nossa senhora, o que eu via de de coisa.

**Thiago Lobo Da Silva:** Mas é muito bom.

**Gustavo Akira Uekita:** Nossa.

**Thiago Lobo Da Silva:** É, é português, né? Então ajuda algumas coisinhas, ajudou bastante. Mas é bem legal o canal dele,

**Gustavo Akira Uekita:** Hum.

**Thiago Lobo Da Silva:** cara. Bem.

**Gustavo Akira Uekita:** Interessante.

**Mateus Alcova:** Fala aí,

**Gustavo Akira Uekita:** É, Mateus.

**Mateus Alcova:** galera.

**Thiago Lobo Da Silva:** E aí, Mateus?

**Gustavo Akira Uekita:** Fala, Mateus.

  
  

### 00:02:48

  

**Thiago Lobo Da Silva:** Bom dia,

**Gustavo Akira Uekita:** Bom dia.

**Thiago Lobo Da Silva:** grande mat.

**Mateus Alcova:** É hoje, hein? Bora para

**Gustavo Akira Uekita:** É o Bora Brasil que nós tem que ganhar esse

**Mateus Alcova:** azul.

**Gustavo Akira Uekita:** jogo, hein? Quantos grilos dá para passar em terceiro, não.

**Thiago Lobo Da Silva:** Não vai ganhar, vai ganhar, eu acho.

**Gustavo Akira Uekita:** Assim, vai ser um joguinho meio chato, né? Por causa que Escócia gosta de se

**Thiago Lobo Da Silva:** Apesar que eu é, eu não assisti nenhum jogo da Escócia,

**Gustavo Akira Uekita:** defender.

**Thiago Lobo Da Silva:** então tô falando besteira aqui também.

**Gustavo Akira Uekita:** O único cara que eu tenho mais medo na Escócia é Mctomany. É que ele é um bom volante. Eu eu vejo futebol italiano. Às vezes o cara joga bem, é um bom volante, só que ele é um volante recuado, então ele não o a temporada com mais gols dele foi 13 gols, o que é impressionante para um volante recuado, mas é é volante

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** ainda.

**Thiago Lobo Da Silva:** Não vai ser bom porque na Escócia até classificar também, né?

  
  

### 00:04:00

  

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Bom dia,

**Gustavo Akira Uekita:** bom

**Thiago Lobo Da Silva:** Bom dia.

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** dia,

**Thiago Lobo Da Silva:** Hoje tem SX e Canadá e Bosna e Cataras 4, né? Aí tem o grupo C e tem um grupo. O seis jogos hoje.

**Gustavo Akira Uekita:** é praticamente seis jogos hoje por causa que vai rolar Marrocos. É o jogo do Marrocos e o nosso vai ser ao mesmo

**Thiago Lobo Da Silva:** Isso aí.

**Gustavo Akira Uekita:** tempo

**Thiago Lobo Da Silva:** 10 horas tem África do Sul e Coreia do Sul, República Teca e

**Gustavo Akira Uekita:** e México.

**Thiago Lobo Da Silva:** México.

**Gustavo Akira Uekita:** Então eles estão fechando todos os grupos juntos, né? Tipo a grupo A e B,

**Thiago Lobo Da Silva:** É grupo A,

**Gustavo Akira Uekita:** grupo C e

**Thiago Lobo Da Silva:** grupo A, B e C fecha hoje. Aí amanhã o D, o E o F.

**Gustavo Akira Uekita:** F. Aí depois vai ser o GH e o J.

**Thiago Lobo Da Silva:** Não,

**Gustavo Akira Uekita:** É o GH.

**Thiago Lobo Da Silva:** bravo.

**Gustavo Akira Uekita:** E eu não lembro até que letra vai.

  
  

### 00:04:48

  

**Thiago Lobo Da Silva:** Boa. Aí tem classificados, tem Alemanha, Estados Unidos, México e Argentina.

**Gustavo Akira Uekita:** Sì.

**Thiago Lobo Da Silva:** Legal.

**Luiz Morais:** Próximo jogo do Brasil que vai decidir,

**Thiago Lobo Da Silva:** Hoje tem é hoje às 7

**Luiz Morais:** né, classificação.

**Gustavo Akira Uekita:** Isso a gente,

**Thiago Lobo Da Silva:** horas do grupo

**Gustavo Akira Uekita:** na verdade,

**Luiz Morais:** hoje,

**Gustavo Akira Uekita:** hoje a gente define a classificação do time inteiro e do do grupo inteiro.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Então, tipo, vai definir se o Brasil vai estar em primeiro,

**Thiago Lobo Da Silva:** inteiro.

**Gustavo Akira Uekita:** segundo ou terceiro. Então, tipo, os jogos de hoje definem o a chave que o Brasil vai tá,

**Thiago Lobo Da Silva:** Pô, mas acho que o Brasil passa em segundo, hein, mano?

**Gustavo Akira Uekita:** pô. Passar em segundo é osso, cara.

**Thiago Lobo Da Silva:** Porque o Marrocos vai, mano, deve meter uns três no Haiti também, velho.

**Luiz Morais:** A ro vai subir com

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** certeza.

**Thiago Lobo Da Silva:** Ó,

**Gustavo Akira Uekita:** Ma cocco

**Thiago Lobo Da Silva:** se o se o Marrocos meter três no Haiti e o Brasil fazer 1 zer na

  
  

### 00:05:33

  

**Gustavo Akira Uekita:** por

**Thiago Lobo Da Silva:** Escócia, a gente empata isso.

**Gustavo Akira Uekita:** é, é, a gente empata em saldo de gols e a gente vai pro aí a gente vai para gols,

**Thiago Lobo Da Silva:** E aí que vale

**Gustavo Akira Uekita:** gols feitos, né, que é os gols marcados.

**Thiago Lobo Da Silva:** pro

**Gustavo Akira Uekita:** H, mas aí a gente vai tá empatado também praticamente.

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** A gente aí a gente vai para gols, gol sofrido também vai tá igual, né? Saldo de gol.

**Thiago Lobo Da Silva:** Aí vai para confronto direto. Empate.

**Gustavo Akira Uekita:** E a gente vai para cartões, que é cartões amarelos.

**Thiago Lobo Da Silva:** E aí você sabe como que tá.

**Gustavo Akira Uekita:** Eh, a gente tá com mais três do que

**Thiago Lobo Da Silva:** Ah, mano, a gente tem passar em

**Gustavo Akira Uekita:** o Marrocos tem que levar três cartão lá contra o Haiti pra gente

**Thiago Lobo Da Silva:** segundo.

**Mateus Alcova:** Ja.

**Gustavo Akira Uekita:** ficar cair em primeiro, tá galera?

**Thiago Lobo Da Silva:** Putz,

**Gustavo Akira Uekita:** Não, eu eu fiz essas contas semana inteira,

**Thiago Lobo Da Silva:** eu acho que é notícia.

  
  

### 00:06:26

  

**Gustavo Akira Uekita:** eu tava assim, não é primeiro é saldo de gols, beleza, vamos ver saldo de gols. Aí acho que a gente vai empatar, vai ser um 3 a 0 do Marrocos contra Então, empate, empate, empate, empate, empate, empate. Vai para cartões. Aí a gente teve o Casemiro e o Casemiro era era um dos nossos laterais que tinha levado também. Não lembro quem era, se era o Douglas, Alexandro ou o Danilo que que tinha levado.

**Thiago Lobo Da Silva:** Não é, mano.

**Gustavo Akira Uekita:** Eu lembro que tem uns três amarelados no Brasil praticamente. E o Marroc,

**Mateus Alcova:** Так.

**Gustavo Akira Uekita:** eu acho que só tinha o Brian Dias que foi amarelado.

**Mateus Alcova:** Yeah.

**Gustavo Akira Uekita:** Nossa,

**Thiago Lobo Da Silva:** A gente pega o primeiro F, né? Se passar em segundo,

**Gustavo Akira Uekita:** a gente pegou Holando. Pera

**Thiago Lobo Da Silva:** Holanda aí, primeiro F.

**Gustavo Akira Uekita:** aí.

**Thiago Lobo Da Silva:** E aí a gente pega o segundo A, segundo B, na outra chave que deve ser tipo México e Suíça, né?

  
  

### 00:07:27

  

**Gustavo Akira Uekita:** Não é um caminho muito fácil

**Thiago Lobo Da Silva:** Não, não,

**Gustavo Akira Uekita:** não.

**Thiago Lobo Da Silva:** mas eu acho que é, depende. Vamos ver se o Marrocos faz mais de dois, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Próximo é as oitavas,

**Gustavo Akira Uekita:** Não, 16 ovos.

**Thiago Lobo Da Silva:** 16 mudou.

**Luiz Morais:** né?

**Thiago Lobo Da Silva:** Só se pensar que o Brasil fez três gols contra o Haití e se não fosse milimetricamente o impedimento era cinco,

**Gustavo Akira Uekita:** Ros três pelo

**Thiago Lobo Da Silva:** Marc Marroc faz uns três também.

**Luiz Morais:** Marrocar.

**Henrique Luiz Sousa:** E aí, gente?

**Luiz Morais:** Opa, Henrique.

**Thiago Lobo Da Silva:** E aí,

**Henrique Luiz Sousa:** É,

**Thiago Lobo Da Silva:** bom

**Henrique Luiz Sousa:** mas sabe que Marrocos fez só um contra a Escócia,

**Thiago Lobo Da Silva:** dia,

**Henrique Luiz Sousa:** né? E quase tomou o empate.

**Mateus Alcova:** Опа.

**Henrique Luiz Sousa:** Então isso me me faz pensar que eles são melhores defensivamente do que do que ofensivamente.

**Luiz Morais:** Eh

**Henrique Luiz Sousa:** Então tem uma esperança aí.

**Thiago Lobo Da Silva:** é, é, ofensivamente eles não são tão, tão bons e não fazem muitos gols,

  
  

### 00:08:19

  

**Gustavo Akira Uekita:** tão bom Sim,

**Thiago Lobo Da Silva:** mas é,

**Gustavo Akira Uekita:** graças a

**Thiago Lobo Da Silva:** vamos ver se for 2 a 0,

**Gustavo Akira Uekita:** Deus.

**Thiago Lobo Da Silva:** a A gente meter dois também por ótimo, né? Ou até três e dois, né?

**Henrique Luiz Sousa:** Uhum. É,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** mas tem que ver, né, que o Haiti é uma seleção,

**Thiago Lobo Da Silva:** Ela é bem

**Henrique Luiz Sousa:** você vê que é uma seleção bem abaixo do nível, né, da das outras ali, comparado com o jogo de Marrocos. Tem a chance de de ter uma goleada também.

**Thiago Lobo Da Silva:** fraco.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** A, e, para mim, o meu foco hoje é só pensar,

**Henrique Luiz Sousa:** Uma

**Gustavo Akira Uekita:** vamos ganhar da Escosta primeiro. Vamos ganhar da Escosta,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** aí depois eu penso em saldo, cartões amarelos. Aí a gente pensa,

**Thiago Lobo Da Silva:** É porque o Brasil, tipo assim, se for ver friamente,

**Gustavo Akira Uekita:** a

**Thiago Lobo Da Silva:** Brasil não tá mal,

  
  

### 00:09:02

  

**Henrique Luiz Sousa:** boa.

**Thiago Lobo Da Silva:** né? Empatou com Marrocos, com uma boa seleção.

**Luiz Morais:** Na verdade não dá para saber muito,

**Gustavo Akira Uekita:** o não dá para saber muito,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** tem que ver como a gente vai chegar pro mata-mata. Mata-mata muda muito.

**Luiz Morais:** Eh

**Thiago Lobo Da Silva:** É.

**Gustavo Akira Uekita:** E e também por causa que a gente pode tomar um cartão amarelo hoje e ter gente fora do próximo jogo,

**Henrique Luiz Sousa:** Yeah.

**Gustavo Akira Uekita:** porque os cartões só resetam no jogo. Então é, cada três jogos reset. Então, hoje é o dia de reset. Se alguém tomar um segundo amarelo ou terceiro, é segundo amarelo e eh fica como desfalque pro próximo jogo. Por exemplo, Casimiro, se levar mais um amarelo, fica desfalque para mata-mata. Primeiro primeiro jogo do mata-mata.

**Henrique Luiz Sousa:** Parece uma vantagem aí,

**Gustavo Akira Uekita:** Eu também acho.

**Thiago Lobo Da Silva:** Ja.

**Gustavo Akira Uekita:** Mas aí,

**Henrique Luiz Sousa:** hein?

**Gustavo Akira Uekita:** mas aí, né, vai de cada um naquela hora.

**Thiago Lobo Da Silva:** Não, mas o o Akira tava falando aí que a gente pega.

  
  

### 00:09:58

  

**Thiago Lobo Da Silva:** Ô, pode ser que o Japão passe em primeiro também,

**Gustavo Akira Uekita:** Não. Sim,

**Thiago Lobo Da Silva:** cara.

**Gustavo Akira Uekita:** mas aí, mas aí é só tipo especulando ainda.

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** A gente tem que ver se o, a gente tem que ver se o Japão vai,

**Thiago Lobo Da Silva:** não,

**Gustavo Akira Uekita:** o Japão vai ganhar. Mas, tipo, tem que ver de quanto vai ganhar, porque o, a Holanda vai pegar a babinha do da Tunisia.

**Thiago Lobo Da Silva:** da Tunísia, né? Não, muito legal,

**Gustavo Akira Uekita:** A, se a se se a Holanda não meter centro na Tunísia,

**Thiago Lobo Da Silva:** muito legal.

**Gustavo Akira Uekita:** eu vou ficar impressionado.

**Thiago Lobo Da Silva:** Nossa, a Suécia meteu cinco na Tun. Na Tunísia é muito ruim,

**Gustavo Akira Uekita:** Não, o Japão meteu quatro na Tunisia.

**Thiago Lobo Da Silva:** velho.

**Gustavo Akira Uekita:** O a Suécia bateu cinco na Tunísia e as e a própria Suécia levou quatro ou

**Thiago Lobo Da Silva:** Cinco,

**Gustavo Akira Uekita:** cinco do da

**Thiago Lobo Da Silva:** cinco da Holanda, né?

**Gustavo Akira Uekita:** Holanda.

  
  

### 00:10:34

  

**Thiago Lobo Da Silva:** O saldo de gols da Tunis é menos oito. Caraca, a Copa do Mundo é legal, cara.

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo Da Silva:** Copa do Mundo, ainda mais com tantas seleções assim, é bom demais.

**Gustavo Akira Uekita:** é muito

**Henrique Luiz Sousa:** É bacana.

**Gustavo Akira Uekita:** bom.

**Henrique Luiz Sousa:** Boa.

**Thiago Lobo Da Silva:** Podemos começar.

**Henrique Luiz Sousa:** Bora lá.

**Gustavo Akira Uekita:** Bora lá.

**Mateus Alcova:** Bora.

**Thiago Lobo Da Silva:** Deixa eu começar aqui da esquerda pra direita. Bom, essa T3 tá em code review, né, que é a pegar o o document manager ali, né, e fazer o log mais pro Personal, mais guard potente. O aqui ela comentou uma coisa muito importante que a IA não tinha se atentado, que é o product name center. Ele tinha feito, não tinha selecionado um, né? E tava vindo dar request ali para pra seleção do do que vinha. a gente entender o que era, mas tem, a gente já tô corrigindo aqui, ele realmente achou lá no Call Center e depois que subir eu peço o review de vocês novamente. Essas aqui, né, estão paradas por conta da nossa prioridade.

  
  

### 00:11:37

  

**Thiago Lobo Da Silva:** Eu já tô conduzindo paralelamente no stack do PR ali a P4 também. Eh, hum, sem impedimentos por hora. Tá bom. tá seguindo bem a política aqui. Vai complicar um pouquinho mais na parte de fazer um teste ali no Arimo Mas aí é um outro processo que também a gente deve conseguir criar rapidamente com apoio do A aqui pra gente conseguir testar ou simular, né, pelo menos a chegada do do

**Mateus Alcova:** Boa. Uma dúvida.

**Thiago Lobo Da Silva:** evento.

**Mateus Alcova:** as os docs ali de residência e tal, eles vão pr para documents daí quando faz o upload.

**Gustavo Akira Uekita:** Se todos os documentos,

**Mateus Alcova:** Vai para

**Thiago Lobo Da Silva:** Sim.

**Gustavo Akira Uekita:** todos os documentos estão em document,

**Mateus Alcova:** doc

**Gustavo Akira Uekita:** tanto de residência, quanto renda, quanto futuros documentos vão tudo para docum

**Luiz Morais:** Ups.

**Thiago Lobo Da Silva:** Trust não guarda nenhum nenhum documento

**Mateus Alcova:** nemum doc, né?

**Gustavo Akira Uekita:** nenhum.

**Mateus Alcova:** Muito legal.

**Thiago Lobo Da Silva:** lá.

**Mateus Alcova:** Ah, entendi.

**Thiago Lobo Da Silva:** Chão. Hum. Aquele acho que passou para Don, né?

  
  

### 00:12:39

  

**Gustavo Akira Uekita:** Aham.

**Thiago Lobo Da Silva:** Manda bala aí.

**Gustavo Akira Uekita:** Eh, ontem eu passei algumas tarefas para Dun. Eh, foi o spike, é o spike das mudanças. Eu já coloquei todos os dois spikes de MD tão dentro da tarefa, tá? Daí se você quiser pegar para fazer aquele o index que você tá fazendo, tá lá dentro os dois spikes.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Ã, eu já adicionei saler slip no enum document type, já tá criado o novo provider, tanto o Enum quanto a implementação do provider de tr já tá pronta. Passei hoje de manhã para Doni. Eh, eu vou abrir, eu vou começar outras tarefas agora que eu acabei de passar pra Donia, eu tava conversando com o Thiago, Thiago aprovou o PR. Essas duas que estão em blocket, não sei que porque eu vou ver porque 82 822 tá em blocket, mas tudo bem. E eu vou ver. E esse de adicionário do pap aditive tá em blocket porque eu tô esperando redor do costo voltar de férias. Beleza?

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Sem impedimentos.

  
  

### 00:13:44

  

**Gustavo Akira Uekita:** Se a parte tá certa, eu tô esperando eles responderem sobre os os campos

**Luiz Morais:** Boa. Ontem ouvi paraa Don aí essa do spike de decisões assistidas do portal de operações, né? Fez ele bem pouquinho fazer rápido, ficou meio mal passado, mas eu acho que ficou o suficiente pra gente acelerar a demanda. Já puxei essa de implementar um interceptor de temporário para forçar o grayone em residência o a no status da documentoscopia manager. Coloquei ela em stage validation porque eh enquanto ela processa aí eu já puxei essa outra do na verdade ela já processou, né? enquanto processa os builds, volta. Olhei, eu tive que fazer um um ajuste aqui, até conversei um o ponto com Akira. Ah, mas já puxei essa outra também do de criar a tesque de análise no backfice. Ah, já tô com o plano dela aqui já em um MD, tô fazendo a revisão já partindo paraa implementação também.

**Mateus Alcova:** Boa, Luiz. Uma dúvida também, eh, Luiz, eh, assim que você criar a tesque, eh, eu fiquei na dúvida,

**Luiz Morais:** Am

**Mateus Alcova:** tipo assim, beleza, a gente tem a tesca ali na L, na na lap, né?

  
  

### 00:15:16

  

**Mateus Alcova:** E eu fiquei na dúvida de qual campo a gente teria uma referência ao doc mesmo, sabe? Tipo, você vai ter que ter em algum lugar ali, você vai ter que colocar o como se fosse o doc ID ali, né, da plataforma, né?

**Luiz Morais:** iso.

**Mateus Alcova:** E a gente vai ter que selecionar daí lá em documents, né, a imagem para Tá

**Luiz Morais:** Isso. Essa é uma das partes que eu tô verificando aqui no plano.

**Mateus Alcova:** beleza.

**Luiz Morais:** Eh, como ficou com escopo um pouco maior, tô verificando esses pontos. Eh,

**Mateus Alcova:** Uhum.

**Luiz Morais:** inclusive eu já tava preparando para falar contigo tanto essa parte aí quanto também a questão de da forma de consultar, né?

**Mateus Alcova:** Mhm.

**Luiz Morais:** independendo ainda eu tô conferindo como é que vistoria tá fazendo. Tava já pensando em propor, caso vistoria já persista isso na LAP, a gente seguir porque já evita requests trustes. E além de seguir o padrão, obviamente como é uma informação que ela não vai ficar sendo alterada, pode fazer sentido lá até mesmo para ficar usando o cash do da do láp no privado, no director.

**Mateus Alcova:** Perfeito.

**Luiz Morais:** Mas eu tô conferindo essa parte aí do plano. Assim que tiver um uma conclusão, já vinho o nome

  
  

### 00:16:32

  

**Mateus Alcova:** Boa.

**Luiz Morais:** J.

**Mateus Alcova:** Beleza.

**Thiago Lobo Da Silva:** Beleza. Deixa eu passar por isso aqui.

**Mateus Alcova:** Acho que o o meu tá sem impedimentos ali mesmo. Já tô girando aqui os componentes de acordo com a DOC. Ontem além da spike do Luiz, né? deu para entender melhor o que precisa ser feito. E aí eu só também joguei ali no no cloud, só para ter uma noção maior também de passo a passo assim, só para relembrar o que o Luiz apresentou. E é isso, pessoal. Acho que sem hoje eu vouar o dia inteiro nisso aí daí.

**Thiago Lobo Da Silva:** Show

**Luiz Morais:** Boa. Rapidinho.

**Henrique Luiz Sousa:** Så

**Mateus Alcova:** Beleza.

**Luiz Morais:** Assim que eu tiver essa conclusão aqui é a Covê se no se é o caso da gente fazer algum moque

**Thiago Lobo Da Silva:** Па

**Luiz Morais:** enquanto eu fico criando as implementações aqui, já te passar algum objeto para você trabalhar com ele para não te impedir daqui a pouco você começar fazer os trobo locais,

**Mateus Alcova:** Fechado, cara. Beleza. Aham.

**Luiz Morais:** viu?

  
  

### 00:17:33

  

**Mateus Alcova:** Eu posso até já definir a points no lado do BFF ali e trazer algum MOC, sabe? Eh, e aí depois tem integração, né? Mas

**Luiz Morais:** Bom,

**Henrique Luiz Sousa:** Boa. Eu queria dar uma passada rapidinho só na na que o Akira comentou que tá bloqueada,

**Mateus Alcova:** tranquilo.

**Henrique Luiz Sousa:** esperando pelo Eduardo Costa, só pra gente tentar entender se a gente consegue desbloquear com outra pessoa,

**Thiago Lobo Da Silva:** Ко

**Henrique Luiz Sousa:** que o ideal é não depender da do retorno dele pra gente fechar esse essa tarefa, né? A a bloqueada a hora que você tava falando, deu uma cortada para mim. É, é a do tokit.

**Gustavo Akira Uekita:** 2 É,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** então o kit e o que que acontece?

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Eu tava, a gente tava falando, até parei de acompanhar, na verdade, por um tempo, porque eu tava concentrado nas nas outras tarefas. Eh, o Eduardo, da última vez que eu tava vendo, o Eduardo Costa tava conversando com a Valéria sobre adicional topativo,

**Mateus Alcova:** Tira

**Gustavo Akira Uekita:** né,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** também.

  
  

### 00:18:32

  

**Gustavo Akira Uekita:** Eh, então eu acho que essa tarefa vai ficar em blocket até eles falarem pra gente

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** adicionar que táativo também, a gente adicionar os dois de uma vez dentro de doc, dentro do Microsoft to kit,

**Henrique Luiz Sousa:** Tá

**Gustavo Akira Uekita:** mas eu vou dar uma checada se se não dá para eu pedir pro Aurélio aprovar.

**Henrique Luiz Sousa:** bom.

**Gustavo Akira Uekita:** Só para já passar esse PR e depois adicionar o que tá ativo já.

**Henrique Luiz Sousa:** Boa. Eu acho, eu acho legal eh não deixar bloqueado. Já já fala com o Aurélio e depois, se for necessário, a gente coloca é o topup que tá ativo, né? A gente coloca em outro card depois,

**Gustavo Akira Uekita:** É trop não,

**Henrique Luiz Sousa:** só pra gente já avançar com Ah,

**Gustavo Akira Uekita:** a gente vai

**Mateus Alcova:** O Aurélio, o Aurélio tá de férias,

**Gustavo Akira Uekita:** ter

**Mateus Alcova:** eu acho, pessoal,

**Henrique Luiz Sousa:** pode crer.

**Gustavo Akira Uekita:** outro.

**Mateus Alcova:** Ja.

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** Eu vou eu vou procurar quem é o tecnológico digital para eu saber.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** O Eduardo também ainda não chegou.

  
  

### 00:19:28

  

**Henrique Luiz Sousa:** Estão os dois, né? Tá.

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** Mas aí nesse caso a gente tem um bloqueio relacionado a aprovador de PR.

**Gustavo Akira Uekita:** é tecnicamente sim, que é o technological leadership,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** que o PR em si já tá certo.

**Henrique Luiz Sousa:** Tá bom.

**Gustavo Akira Uekita:** Tipo, não tem. Eu adicionei um enum,

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** eu acho que Zan é verdade,

**Mateus Alcova:** É usan cara,

**Luiz Morais:** за

**Mateus Alcova:** uma boa não.

**Gustavo Akira Uekita:** Zanon, vou pedir pro Zanon a prova.

**Mateus Alcova:** Ou será que entra no mesma pegada do Kong de precisar abrir um ticket? Acho que não, né? Acho que não.

**Gustavo Akira Uekita:** Acho que não.

**Mateus Alcova:** Daí é uma acima,

**Gustavo Akira Uekita:** Eh, acho que eu vou eu vou chamar o Slanom para

**Mateus Alcova:** né?

**Gustavo Akira Uekita:** provar

**Henrique Luiz Sousa:** Uhum. Tá. O que, o que tá bloqueando na PR é que a gente adicionou, o quê? Adicionou evento.

  
  

### 00:20:13

  

**Gustavo Akira Uekita:** aí. Ah, ah, não,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** a gente adicionou só um enum a mais pro pessoal chamar

**Henrique Luiz Sousa:** Ah, no microservit.

**Gustavo Akira Uekita:** no É,

**Luiz Morais:** que o tu kit precisa do sprint,

**Henrique Luiz Sousa:** Tá, tá bom, tá bom. Pode crer,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** pode crer, né?

**Gustavo Akira Uekita:** a gente acionou adicionou uma coisa lá no enum de eh de fluxo, né,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** de de documento.

**Henrique Luiz Sousa:** Tá, tá bom. Não. Beleza, beleza.

**Gustavo Akira Uekita:** É.

**Henrique Luiz Sousa:** Bom, é, talvez se eu dar um ping na Valéria para ver qual é a expectativa deles de utilizar isso, né? Se eles não tiverem a expectativa tão próxima também,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** a gente pode esperar. Agora, se isso for bloquear o lado deles, aí é bom a gente já realmente procurar alguém, né?

**Gustavo Akira Uekita:** Bom, eu vou conversar com a Valéria,

**Henrique Luiz Sousa:** Mas beleza.

**Gustavo Akira Uekita:** então eu vou chamar a Valeria para ver se qual é a expectativa do time de puxar

  
  

### 00:21:01

  

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** essas tarefas do top.

**Henrique Luiz Sousa:** Boa. Fechado. Então, alguém tem mais algum

**Gustavo Akira Uekita:** Tá? Eh,

**Henrique Luiz Sousa:** ponto?

**Gustavo Akira Uekita:** ah, só para dar um um overview pro pessoal, só para falar que a gente eh a gente tá esperando uma resposta dar certo sobre os campos pra gente pedir, pra gente continuar no chamado paraa política do com a Transúnion, tá, pessoal? Eh, só para deixar um pouquinho mais de contexto, eh, a gente tem que criar uma nova, um novo driver pro, paraa política para buscar os, os dados de documentoscopia de documentos não estruturados, que seria comprovante de renda, residência. E aí eles precisam de todos os valores dos campos. E eu pedi pro Richard ontem, que é o cara que eu tenho contato na certa. Eh, o Henrique já repassou também pro time de fraude, eles já acionaram CX, então a gente espera que seja o mais rápido possível pra gente abrir o chamado e a gente tá no prazo com a com a entrega do dia 6, acho que é dia 6 a entrega, então a gente espera que esteja tudo nos confortos.

  
  

### 00:22:13

  

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** Lembrando que o prazo da Transunion são de 6 a 10 dias úteis, né, Lu? Né, Henrique? Era até 10.

**Henrique Luiz Sousa:** Uhum. Acho que era até 10, não era? Falaram, é, falaram que eles estão atendendo em menos tempo,

**Gustavo Akira Uekita:** Jesus.

**Henrique Luiz Sousa:** mas eu acho que é 10 no prazo deles,

**Luiz Morais:** na época da Único,

**Henrique Luiz Sousa:** lá.

**Luiz Morais:** lá na CAL com com Lúria, eles falaram que era até 10.

**Henrique Luiz Sousa:** É boa.

**Gustavo Akira Uekita:** É que aí é o é o time de motores

**Henrique Luiz Sousa:** Mas vamos ver, né?

**Gustavo Akira Uekita:** que é até confuso quem abre o chamado para transmitores, se é Decision. É meio confuso, mas aí eh detalhes. Ã, então a gente tá esperando essas respostas. A gente tem uma planilha que a gente tá construindo para saber todos os os nomes, mas isso é impactante pra tarefa do Thiago, porque se não tiver driver, não tem política, se não tem política, não tem Paul ID. Se não tem P ID não tem o que chamar.

  
  

### 00:23:18

  

**Luiz Morais:** E nós vamos precisar continuar trabalhando com esses moques. Eh, Mateus,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** mas o MO a gente pode fazer aqui em trust ainda na resposta de documentoscopia manager, continuar forçando o GRZON. Só temos que se atentar porque se alguém mandar um um para master,

**Mateus Alcova:** Beleza.

**Luiz Morais:** ele vai lá e apaga. Aí nós temos que fazer o o M novamente.

**Mateus Alcova:** Ah, tá.

**Luiz Morais:** Faz isso aí.

**Mateus Alcova:** Entendi. Vai ter que ficar sempre

**Luiz Morais:** Se tiver fazendo algum teste, ele sumir, tiver fazendo algum teste, ele sumir já é isso.

**Mateus Alcova:** sumido.

**Gustavo Akira Uekita:** Aí faz um mex com a master

**Luiz Morais:** Eh, de novo, isso tem uma brand, eu vou vou deixar aqui no chat também para ficar mais claro, tá? Como draft PR a brand lá para ficar fácil de lembrar.

**Mateus Alcova:** Beleza, ficou claro

**Luiz Morais:** colocar.

**Mateus Alcova:** aqui?

**Henrique Luiz Sousa:** Boa. Beleza, então, galera, fechado. Valeu, gente.

**Gustavo Akira Uekita:** Fechado.

**Henrique Luiz Sousa:** Bom dia para todos.

**Mateus Alcova:** Bom dia aí,

**Thiago Lobo Da Silva:** Valeu,

**Luiz Morais:** Cadê?

**Thiago Lobo Da Silva:** pessoal.

**Mateus Alcova:** pessoal.

**Luiz Morais:** Bom dia,

**Mateus Alcova:** Vai Brasil,

**Luiz Morais:** pessoal.

**Thiago Lobo Da Silva:** Bom dia.

**Mateus Alcova:** hein? Vai Brasil.

**Gustavo Akira Uekita:** Vai Brasil.

**Henrique Luiz Sousa:** É, Brasil.

**Luiz Morais:** É,

**Henrique Luiz Sousa:** Isso aí.

**Luiz Morais:** vai Brasil.

**Mateus Alcova:** Bora, bora, bora.

**Gustavo Akira Uekita:** Bora, bora, bora.

**Thiago Lobo Da Silva:** Valeu.

**Henrique Luiz Sousa:** Falou,

**Mateus Alcova:** Valeu,

**Henrique Luiz Sousa:** gente.

**Mateus Alcova:** valeu.

**Gustavo Akira Uekita:** Valeu, pessoal.

  
  

### A transcrição foi encerrada após 00:24:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr