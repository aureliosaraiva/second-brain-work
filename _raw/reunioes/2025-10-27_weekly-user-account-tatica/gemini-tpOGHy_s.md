# ð Anotações  

 27 de out. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTEwMjdUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.ce80sqoc9vl9) 

  

### Resumo

Henrique Luiz Sousa e Rudolfo Borges Oliveira discutiram a ausência de membros da equipe e a necessidade de Val e sua equipe focarem nas entregas de consignado. Henrique Luiz Sousa explicou a transição do sistema Green Care para o backoffice de alimentação, com Aurelio Saraiva sugerindo a criação de um vídeo explicativo e a identificação de locais que usam o Green Care para substituição de links e redirecionamento de usuários. Rudolfo Borges Oliveira expressou preocupação com a sincronização de dados durante a migração, e Aurelio Saraiva se comprometeu a verificar um problema de redirecionamento do URL do backoffice.

### Detalhes

  - **Ausência de membros da equipe** Henrique Luiz Sousa e Rudolfo Borges Oliveira discutiram sobre a ausência de membros da equipe, como Dani e Pedro, que estão de férias ([00:06:36](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.vwcol8mipg63)). Henrique Luiz Sousa também mencionou que Val e a equipe dela estão com poucos recursos e precisam focar nas entregas de consignado, especificamente na portabilidade de consignado ([00:15:24](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.9k2dw9q9h5p2)).
  - **Transição do Green Care para o Backoffice** Henrique Luiz Sousa explicou que a substituição do sistema Green Care pelo backoffice de alimentação exigirá alinhamentos com as operações e a diretoria para combinar a migração ([00:06:36](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.vwcol8mipg63)). Aurelio Saraiva sugeriu criar um vídeo explicativo para as mais de 100 pessoas que utilizam o sistema, destacando que a nova tela do backoffice é simples e o processo de edição será direto ([00:07:57](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.vwppyst2b0wt)). Rudolfo Borges Oliveira expressou preocupação com a sincronização de dados durante a migração, pois o Green Care ainda estaria habilitado, o que exigiria uma ressincronização completa dos dados ([00:06:36](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.vwcol8mipg63)).
  - **Estratégias de Migração e Acesso** Aurelio Saraiva propôs identificar os locais que usam o Green Care para substituir os links e, para casos não visíveis, modificar o Green Care para redirecionar usuários automaticamente para o backoffice ([00:10:11](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.q315zrjuhuvk)). Eles também discutiram a questão de o URL do backoffice de "person" não redirecionar para a página correta após o login. Aurelio Saraiva se comprometeu a verificar este problema de redirecionamento no backoffice. Rudolfo Borges Oliveira se ofereceu para ajudar a resolver o problema de redirecionamento ([00:13:34](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.1trbsdu7j7p9)).
  - **Testes e Implementação** Aurelio Saraiva sugeriu antecipar a substituição do Green Care em ambiente de homologação (stage) para garantir que o ambiente esteja 100% no backoffice antes da produção ([00:14:28](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.d788s04mriwc)). Rudolfo Borges Oliveira confirmou que a habilitação em produção ocorrerá apenas após a migração completa. A equipe também mencionou o avanço nas revisões de PRs, com Guilherme auxiliando na tarefa ([00:15:24](https://docs.google.com/document/d/1HIc_X1uwnpibfJesZnQ2fUg7VKKPmQSgc2JtpOGHy_s/edit?ouid=108913238464406425154#heading=h.9k2dw9q9h5p2)).

### Próximas etapas sugeridas

  - Aurelio Saraiva vai tentar obter a lista de e-mail de todas as pessoas da operação que acessam o Green Care e criar o grupo de permissão para edição, minimizando impactos.
  - Aurelio Saraiva vai identificar os locais que usam o Ginker e fará uma modificação dentro do Green Care para redirecionar o usuário para o backoffice.
  - Aurelio Saraiva e Rudolfo Borges Oliveira irão antecipar a substituição do Ginker pelo backoffice no ambiente de stage, ligando as flags para V2.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jaBhK-y5Sfjku6TNxt9WDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 27 de out. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** Fala Henrique.  
**Henrique Luiz Sousa:** E aí, Rodolfo?  
**Rudolfo Borges Oliveira:** Beleza, velho. Tranquilo.  
**Henrique Luiz Sousa:** Beleza? E você?  
**Rudolfo Borges Oliveira:** Graças a Deus, cara.  
**Henrique Luiz Sousa:** Tá bom. Estamos aqui no Imperson já.  
**Rudolfo Borges Oliveira:** Tá no imp. Ah, essa semana tá em pé. No próximo, no próximo eu tô aí.  
**Henrique Luiz Sousa:** Hum. Próxima você vem.  
**Rudolfo Borges Oliveira:** Próximo.  
**Henrique Luiz Sousa:** Bora.  
**Rudolfo Borges Oliveira:** Acho que o o próximo vai, acho que tem orelho vai no próximo.  
**Henrique Luiz Sousa:** Eu não sei se ele vai est, eu acho que ele vai estar de férias, né?  
**Rudolfo Borges Oliveira:** Acho que não. Tá de férias, né? É isso que eu tô falando.  
**Henrique Luiz Sousa:** N ou não do mês.  
**Rudolfo Borges Oliveira:** É, também não lembro não.  
**Henrique Luiz Sousa:** Eu não, não lembro se é boa.  
**Rudolfo Borges Oliveira:** Eu que t falando queria em dezembro. É que ele save. Não, ele sai agora em novembro ou não, ele sai no final de novembro, né?  
**Henrique Luiz Sousa:** A Dani tá de férias.  
**Rudolfo Borges Oliveira:** Não lembro não, cara.  
   
 

### 00:01:51

   
**Henrique Luiz Sousa:** Hum. É.  
**Rudolfo Borges Oliveira:** Tô agora. A Dani tá de férias, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Já tá completando o ano, não, né? Você completou o ano quando? Março, tá pertinho.  
**Henrique Luiz Sousa:** Março. Março. Tá nada.  
**Rudolfo Borges Oliveira:** Nossa, muito rápido, né, cara? Eu confesso que eu tenho um tempinho sem tirar férias, porque eu eu saí do pago de seguro, aí tinha para tirar, não tirei.  
**Henrique Luiz Sousa:** Tá longe para caramba ainda. Hum. Uhum.  
**Rudolfo Borges Oliveira:** Aí fui pro Aí fud, tava com férias programadas para julho, final de julho, aí saí, vim para cá, aí tô acumulando essas saídas assim sem sem férias, mas eu não vou tirar por agora não, porque eu vou completar  
**Henrique Luiz Sousa:** Hum. Pode crer.  
**Rudolfo Borges Oliveira:** o ano e vou dar um tempo ainda aí.  
**Henrique Luiz Sousa:** Eh, eu eu tirei férias antes de sair da log e vim para cá. Mas eu tô precisando de férias de novo, cara.  
**Rudolfo Borges Oliveira:** He.  
**Henrique Luiz Sousa:** Eu normalmente distribuo as minhas férias para que eu tenha vou vou tirando intervalos ali, tipo, no começo do ano, no meio e tal, né?  
   
 

### 00:02:56

   
**Henrique Luiz Sousa:** Então, sempre fazia, tipo, fevereiro eu tirava 15 dias, aí depois, sei lá, tirava mais 10 dias ou cinco dias no meio do ano e mais 10 no fim, né?  
**Rudolfo Borges Oliveira:** vai descansando ao longo do ano, né, cara?  
**Henrique Luiz Sousa:** Então eu sempre tinha um tempinho, uma semaninha de de descanso, né?  
**Rudolfo Borges Oliveira:** Exato.  
**Henrique Luiz Sousa:** Aí com a mudança de trabalho reseta, né?  
**Rudolfo Borges Oliveira:** É começar a se organizar nesse sentido, né?  
**Henrique Luiz Sousa:** Você fica trabalhou o ano inteiro para depois poder começar organizar.  
**Rudolfo Borges Oliveira:** É para ir distribuindo, né?  
**Henrique Luiz Sousa:** Exatamente. Aí eu provavelmente em em março vai tirar, sei lá, 10 dias ou alguma coisa assim e depois deixa um um banquinho aí para para ir tirando depois, né?  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Henrique Luiz Sousa:** eh distribuindo durante o restante.  
**Rudolfo Borges Oliveira:** Boa mesmo. Ainda mais quem tem filho, né, cara? Tem filho, tem sempre que casar, né? as férias, sabia? Quer dizer, tentar pelo menos, né, casar com os filhos.  
**Henrique Luiz Sousa:** Eh, é, se for querer, se for pensar em viajar, tem que tem que ser nas férias escolares, né?  
   
 

### 00:03:44

   
**Rudolfo Borges Oliveira:** Tem esse ponto. Exato. Exatamente.  
**Henrique Luiz Sousa:** Que é na época que tudo é mais caro.  
**Rudolfo Borges Oliveira:** p\*\*\*\*, é o pior momento, né? Já é pensado nisso. Exatamente.  
**Henrique Luiz Sousa:** Pois é, exatamente, cara.  
**Rudolfo Borges Oliveira:** É, é verdade. É bom. Eu tenho feito ali muitas viagens também, não ficado por aqui mesmo. Esse final de semana até fui ali no teve a tardezinha do Thiaguinho esse sábado aqui.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Aí eu fui lá para Nunca tinha ido, cara.  
**Henrique Luiz Sousa:** Hum. É, é.  
**Rudolfo Borges Oliveira:** É muito legal, muito bacana mesmo.  
**Henrique Luiz Sousa:** É da hora.  
**Rudolfo Borges Oliveira:** Curti para caramba. Aí ontem fui na praia, foi um final de semana diferente.  
**Henrique Luiz Sousa:** É legal. Ô, aí sim. É, você você já tá no lugar aí que é quase é férias o ano inteiro, né, pô?  
**Rudolfo Borges Oliveira:** É que dá, é, é que investe, né? Quem tá no frio quer vir pro calor e quem tá no calor quer tirar férias no frio, né?  
   
 

### 00:04:42

   
**Rudolfo Borges Oliveira:** Então dá uma invertida, né?  
**Henrique Luiz Sousa:** É verdade. É, mas vai cansando, né?  
**Rudolfo Borges Oliveira:** Vai cansando, vai se acostumando, né?  
**Henrique Luiz Sousa:** Você é triste hoje, né?  
**Rudolfo Borges Oliveira:** Com mesma o mesmo mesmo a mesma coisa sempre, né?  
**Henrique Luiz Sousa:** Exatamente. Eu lembro quando eu tava em Maceió, no começo assim, tipo, sei lá, os os dois primeiros meses, a gente ia pra praia todo dia, né, cara? Já acordava cedo, fazia, caminhava na praia, às vezes no almoço ia dar um mergulho e tal.  
**Rudolfo Borges Oliveira:** Sì.  
**Henrique Luiz Sousa:** Aí começou assim, aí começou a ficar exigente, né? Pô, hoje o mar não tá tão bonito, né? Ah, hoje não tem sol. Putz, agora o mar tá de ressaca, tá com onda, tá com cheio de alga na na praia. Aí começamos aí uma vez por mês, né, na prática.  
**Rudolfo Borges Oliveira:** A areia tá muito quente, o o vento não tá tão gelado. É começa, né? Criar as a as as variáveis n que vai influenciar na É isso aí mesmo, cara.  
   
 

### 00:05:36

   
**Henrique Luiz Sousa:** Exatamente.  
**Rudolfo Borges Oliveira:** É bem isso aí mesmo.  
**Henrique Luiz Sousa:** Eh, fim de semana é ruim que tá muito cheio.  
**Rudolfo Borges Oliveira:** Exato.  
**Henrique Luiz Sousa:** Vamos, vamos na semana, vamos para outro lugar.  
**Rudolfo Borges Oliveira:** Agora fala que o mar de de Marcelo não tá bonito. É sacanagem.  
**Henrique Luiz Sousa:** Cara, é lindo.  
**Rudolfo Borges Oliveira:** Aí você tá tava assim.  
**Henrique Luiz Sousa:** Mas é que quando você tá lá, aí é você já viu o melhor dele, né?  
**Rudolfo Borges Oliveira:** OK. Exato.  
**Henrique Luiz Sousa:** Os outros já não fica tão eh eh é é bom demais, cara.  
**Rudolfo Borges Oliveira:** Exatamente. Acho que acho que é o Caribe aqui do Brasil, né? Água bem clarinha, né? As águas aqui não são tão claras como o de lá.  
**Henrique Luiz Sousa:** Gosto muito de lá. Meu lugar preferido.  
**Rudolfo Borges Oliveira:** Legal. Eu eu curto também.  
**Henrique Luiz Sousa:** E Aurélio, tudo bem?  
**Aurelio Saraiva:** Tudo bom?  
**Rudolfo Borges Oliveira:** Laurelio.  
**Aurelio Saraiva:** E aí, esse aqui vai entrar na gente ou galera?  
**Henrique Luiz Sousa:** Deixa eu ver. A Dani tá de férias, o Pedro também, né?  
   
 

### 00:06:36

   
**Henrique Luiz Sousa:** Só ver se o Edu vai entrar aqui, você vai conseguir entrar. Tô vendo, você vai em outro, tá? Não. Beleza. Então, somos nós. Eh, eu tenho um assunto que eu queria bater um papo com vocês, que é com relação a ao Green Care, né? Eh, a Val tava por aqui, eu peguei e comecei a bater um papo com ela sobre isso e ela trouxe que a gente para fazer aquela a substituição ali, né, pelo backoffice da alimentação, eh, a gente vai precisar  
**Aurelio Saraiva:** Угу.  
**Henrique Luiz Sousa:** puxar alguns papos de alinhamento com operações, a a diretoria da da área, pegar os os eles também e combinar bastante essa essa migração com eles, né? Então, eh, inclusive, eh, legal a gente tentar, eh, documentar como que vai ficar o processo e, se possível, gerar um vídeo, alguma coisa assim para ensinar o pessoal de operações. São mais de 100 pessoas, né, que que utilizam ali o esse caminho. Acho que é um é um tema importante pra gente atacar nas próximas entregas para pra gente conseguir ter tempo hábil, né, para para combinar essa migração com o pessoal.  
**Rudolfo Borges Oliveira:** Um ponto que me preocupa é se a gente fizer a migração dos dados e tiver ali o o greenc ainda habilitado, né, alterando os dados do service, a gente vai teria que vai ter que é o momento que  
   
 

### 00:07:57

   
**Henrique Luiz Sousa:** Fala aí, Rodolfo.  
**Rudolfo Borges Oliveira:** a gente vai ter que ressincronizar tudo novamente, né, principalmente porque a gente não fez aquele incremental. Então a gente pega a base toda, joga lá para daria para alterar ali o código, evidentemente, mas é um ponto pra gente ter ali de atenção, né?  
**Henrique Luiz Sousa:** Uhum. Uhum.  
**Rudolfo Borges Oliveira:** Quando a gente vai começar a migrar migrar os dados.  
**Henrique Luiz Sousa:** Tem que tá sincronizado, né?  
**Rudolfo Borges Oliveira:** Да.  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** É, não vejo muito muito problema aí não, tá?  
**Henrique Luiz Sousa:** É.  
**Aurelio Saraiva:** A gente, eu acho que é a gente eh a gente faz um vídeo ali, eu acho que a gente faz um vídeo explica porque assim, a tela do backofice, cara, é básica, não tem nada de de surpreender o pessoal. O pessoal vai cair direto na tela já, não tem que fazer o push, não tem que fazer nada, né?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Então, a pessoa vai ajeitar o nome, tem o botão que salvar e a vida segue, não muda nada, tá? Eh, o, e aí o ponto é a gente construir já a comunicação e avisar tal dia, né, vai passar a ser essa tela e não essa outra tela, tá?  
   
 

### 00:08:57

   
**Henrique Luiz Sousa:** Uhum. Tá. Uhum.  
**Aurelio Saraiva:** Então, eh, o que pode acontecer, tá, eh, é pessoas não terem acesso, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Aí nesse, nesse daí, tá? Eh, até aí eu não também não vejo problema, tá?  
**Henrique Luiz Sousa:** comentar.  
**Aurelio Saraiva:** O ponto é, a gente pode se antecipar, a gente pega, tenta pegar com a com a operação a lista de e-mail de todo mundo que hoje eh acessa alguém que nessa função aí, né? E já cria a já coloca essas pessoas nas no grupo de permissão lá para para editar, tá?  
**Henrique Luiz Sousa:** Uhum. Угуm.  
**Aurelio Saraiva:** Eh, fazendo isso, né? Eh, a gente já minimiza impacto, manda assim, ó, a partir de tal dia, você vai editar nessa tela aqui e não mais nessa outra, tá? Eh, pode ter alguém que que passou de percebido ali, pode, mas a impacto tá tudo bem. Se ficar alguém fora aí, não consegue digitar aqui, gente, eh, abre o ticket para IAM e, a gente vai lá e cria cria cria o acesso para você, tá?  
   
 

### 00:10:11

   
**Aurelio Saraiva:** Eh, eu acho que o ponto só é a gente trocar e identificar certinho os locais que usam o Ginker, tá?  
**Henrique Luiz Sousa:** Boa, boa.  
**Aurelio Saraiva:** Então, né, nesse ponto, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Eh, eu vejo que tem duas ações pra gente fazer, tá? Uma delas, eh, os locais que a gente conseguir identificar aqui, userc, por exemplo, que na verdade sempre vai ter um link, tá?  
**Henrique Luiz Sousa:** Não. Uhum.  
**Aurelio Saraiva:** Vai ter um link que vai abrir a tela de cap, tá? Externa, nunca é lá mesmo no mesmo local, tá? Então lá dentro se, por exemplo, tem um botão lá de tacnit, né? Quando clica lá, ele abre uma segunda tela com os dados com a de person na URL, tá? Eh, tem quase certeza que a de P, tá? Eh, beleza. A gente vai lá, vai a editar esse ponto, né? E ele vai agora, em vez de abrir o Winker, ele vai abrir o o backoffice, tá? Esse caso tá tudo bem. O ponto é os casos que a gente não tem visibilidade onde tá sendo utilizado, tá?  
   
 

### 00:11:14

   
**Aurelio Saraiva:** O que que eu quero dizer com isso? Por exemplo, pode ter link lá dentro do recupero, tá? Que acessa para alguém criar um botão automágico lá que abre o inqu. Eh, pode ter uma planilha Google Sheets que a galera fez lá e gera o link automaticamente para acessar mais rápido os dados, tá? Pode acontecer. Então, para esse segundo caso, o ideal seria a gente eh fazer uma pequena modificação dentro do inqu, tá? Que faz o seguinte, né? No começo do da execução de tudo, a execução tá eh toda vez que executar, pega o person ID que tá lá na URL e redireciona o usuário pro backoffice, entende? Ah, ou seja, então independente de onde vai vai abrir, né, assim, ele vai abrir, a pessoa vai clicar no link do GQ, só que por baixo eu tô rederecionando pro backs, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Isso que eu fiz aí para para várias estratégias aí com relacionadas a a benefício quando a gente migrou pro papel V2, tá?  
**Henrique Luiz Sousa:** Uh. Угуm.  
**Aurelio Saraiva:** Então, meio que foi transparente e existia 1 milhão de gente com planilhas de Excel que começou a quebrar, tá?  
   
 

### 00:12:27

   
**Aurelio Saraiva:** E aí, beleza, p\*\*\*, então vou lá, vou criar uma um reducionamento que era mais rápido do que eu tentar mapear todo mundo, tá? Então foi mais rápido. Depois de um tempo, todo mundo começou a salvar já o link correto porque era o link que elas tínhamos, né? E aí meio que eu desliguei a o direct e beleza, nunca mais precisou, né? Então acho que dá nessa vida algumas formas aí da gente gerenciar isso, tá?  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Вот.  
**Henrique Luiz Sousa:** E o o GreenCare é uma aplicação que tá que a gente tem o código fonte dela, ele tá deploado na nossa infra.  
**Aurelio Saraiva:** Sim, é sim. é uma aplicação nossa, um backoffice que foi criada por nós.  
**Henrique Luiz Sousa:** Ah, entendi, entendi.  
**Aurelio Saraiva:** É, só deram o nome ali, só deram o nome ali.  
**Henrique Luiz Sousa:** Então é de coléga.  
**Aurelio Saraiva:** poderia se chamar backofice de eh sei lá de collection, backoffice de fins.  
**Rudolfo Borges Oliveira:** Serv.  
**Henrique Luiz Sousa:** Entendi. Ah, beleza. Mais mais fácil. Então, e tem um um detalhezinho que eu tava até falando com o Edu agora aqui.  
   
 

### 00:13:34

   
**Henrique Luiz Sousa:** Ã, quando a gente tem o URL do backoffice de person, ele não tá fazendo redirect pra página, né, que a gente quer acessar. Então, no fluxo onde você ainda não está logado no backoffice, você vem com uma URL e ele aparece a telazinha de login, você faz a autenticação e depois ele não redireciona para pra página correta, não é?  
**Aurelio Saraiva:** Não. Ah, eu tenho certeza que eu tinha codado esse negócio. Sei lá, talvez deve ter perdido algum lugar. Eu vou dar uma vou dar uma revisada, tá? Mas tenho certeza que eu tinha colocado isso aí. Eu devo ter eh em algumas mudanças deve ter acabado, sei lá, perdi, sei lá, algum lugar, né?  
**Henrique Luiz Sousa:** Uhum. Deveria. Uhum.  
**Rudolfo Borges Oliveira:** Eu posso puxar, Aurélio.  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Rudolfo Borges Oliveira:** Acho que dá para puxar aqui porque aí eu como eu Porque eu vou começar a dar uma olhada nisso, né?  
**Henrique Luiz Sousa:** É, mas beleza. É, é, eu ia ia comentar, a gente levar pro time também. Você bota a card lá, o time faz também qualquer coisa.  
   
 

### 00:14:28

   
**Rudolfo Borges Oliveira:** Eu tô terminando ali uma o review daquele de service que é chamado point de migração. A gente vai subir já essa hoje ou amanhã, talvez. E aí eu vou eu queria começar a estudar realmente essa esse ponto de desabilitar continuar ali o green care, né? E eu acho que a dúvida que eu tinha até que eu tinha levantado a mãoente senti um cheiro ali de onde eu poderia identificar esses pontos de contato com com o green car, mas acho que essa ideia é boa foi redirecionamento, simplifica bastante. E aí eu já como vou já vou estar envolvido ali, eu já faço essa esse redirect também no backofice, tá perfeito.  
**Aurelio Saraiva:** Uhum. Bom. É, e aí é o que dá, o que dá para fazer também, tá? A gente já antecipa esse negócio e substitui em stage já, né?  
**Henrique Luiz Sousa:** Beleza. É.  
**Aurelio Saraiva:** Já deixa stage sempre no back já, tá? Então assim, não deixa para pr para testar sua em produção, tá?  
**Rudolfo Borges Oliveira:** Vai, beleza.  
**Aurelio Saraiva:** deixa o ambiente de stage já 100% backoffice, né, de personaje, cara, já liga todas as flag lá para V2, né, e onde tiver redirecionamento, a gente já substitui também ali,  
   
 

### 00:15:24

   
**Rudolfo Borges Oliveira:** É porque em produção vai eh depende da migração, né? A gente só habilita em produção depois da migração, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** tá?  
**Rudolfo Borges Oliveira:** Tá joia. Perfeito.  
**Henrique Luiz Sousa:** E as PRS conseguiu avançar com alguma? Rodolfo conseguim.  
**Rudolfo Borges Oliveira:** Conseguimos. Eh, o acho que Gabriel Guilherme, não vou lembrar o nome agora, ele deu um help pra gente ali. Ele tem uns comentários no Kido, tem uns comentários na minha, já tô ajustando. E acho que é isso que tinha ali de service. Já tá começando lua já, na verdade.  
**Henrique Luiz Sousa:** Hum. A a Val tava comentando que eles estão eh com poucas pessoas e tão precisando focar na nas entregas do consignado, né? Então, eh, tem agora tá portabilidade, né, de de consignado, então os esforços deles estão muito dedicados a isso, mas eu de qualquer forma pedir ajuda para tentar dar vazão, né, nessas prs.  
**Rudolfo Borges Oliveira:** Não foi feito. Eu acho que também a gente tava marcando ali a pessoa errada. Tava marcando o Vini, né? O Past de férias.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Na verdade, acho que a pessoa mais próxima do serviço, acho que é o Guilherme, né? E acho que ele deu um help bom ali pra gente.  
**Henrique Luiz Sousa:** Ah, bacana.  
**Rudolfo Borges Oliveira:** As próximas a gente acaba marcando ele também.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Acho que de service vai tá tá acabando. Tem essa que que eu tô vai subir, tem as do Green Car só.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** O resto a gente já puxou ali, já tá bem aberto.  
**Henrique Luiz Sousa:** Beleza.  
**Aurelio Saraiva:** Fechando. Então, acho que é isso.  
**Henrique Luiz Sousa:** Fechamos.  
**Aurelio Saraiva:** Esse redirecionamento do backof. Pode deixar comigo, tá? Eu dou uma olhada nesse, tá?  
   
 

### A transcrição foi encerrada após 00:17:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr