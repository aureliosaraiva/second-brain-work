# ð Observações  

 jun. 6, 2026

## Reunião em 6 de jun. de 2026 às 23:00 CEST

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?usp=drive_web&tab=t.qvlw3vaoxav4) 

  
  

### Resumo

Revisão de incidente de vazamento de dados e planejamento estratégico para mitigar vulnerabilidades sistêmicas em APIs.  
  
**Vazamento de dados críticos**  
Ataque cibernético explorou endpoint desprotegido, expondo mais de 1 milhão de contratos de clientes. A vulnerabilidade foi corrigida, cessando o acesso não autorizado.  
  
**Vulnerabilidades sistêmicas identificadas**  
Investigações revelaram falhas de autorização em diversos sistemas e endpoints. A equipe decidiu priorizar a reestruturação das permissões de acesso e segurança.  
  
**Mudança na política tecnológica**  
Decisão estratégica proíbe novas aplicações com GraphQL devido a riscos de exposição. Métricas do Kong nortearão a priorização de correções em sistemas legados.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Renato Zannon\] Notificar Sérgio Rômulo: Comunicar o Sérgio Rômulo sobre o incidente de segurança identificado.
  - \[O grupo\] Realizar força-tarefa: Investigar outros casos similares de APIs com exposição de dados. Executar uma revisão abrangente para identificar e corrigir vulnerabilidades.
  - \[Renato Zannon\] Analisar logs Kong: Identificar aplicações que aceitam múltiplos tipos de tokens de cliente por meio da análise de tráfego no Kong. Utilizar os dados para mapear pontos críticos de exposição.

  
  

### Detalhes

  - **Vazamento de dados na Dark Web**: A empresa KSUR identificou uma publicação em um fórum da Dark Web oferecendo uma base de dados com informações reais de 10.000 contratos de clientes, incluindo nomes, números de CPF, valores de contratos, saldos devedores e datas ([00:00:20](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.z9t7vuj1ig6h)). A investigação de Renato Zannon indicou que o vazamento ocorreu devido a um acesso fora do padrão a partir de endereços IP da Suíça em um endpoint de API que, incorretamente, aceitava solicitações sem filtros, permitindo a extração de toda a base de dados ([00:01:36](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.49tsxxgrudhm)). A vulnerabilidade foi corrigida, mas a equipe está trabalhando com a KSUR para gerenciar o incidente, uma vez que existe o risco de os dados serem vendidos a outros compradores, exigindo um processo de resposta a incidentes e notificações adequadas ([00:03:07](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.e8izmcukldfd)).
  - **Escopo e cronologia do incidente**: Embora o ataque tenha inicialmente exposto uma amostra de 10.000 contratos, Renato Zannon constatou que o endpoint em questão era paginado e continha um total de mais de 1 milhão de contratos de diversos produtos ([00:03:07](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.e8izmcukldfd)). As chamadas não autorizadas começaram em 30 de maio, e Renato Zannon confirmou que, após o fechamento da vulnerabilidade, não houve novas chamadas registradas no sistema ([00:04:17](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.iepmizp3v8sj)).
  - **Vulnerabilidade no endpoint de consignado**: Além do caso principal, foi identificado um problema similar em um endpoint utilizado para agendamento de salário (consignado), que recebia um CPF como entrada e retornava dados de qualquer cliente, apesar de ser um endpoint autenticado ([00:04:17](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.iepmizp3v8sj)). Renato Zannon solicitou ao Copilot uma correção para este caso e observou evidências de tráfego intenso nesse endpoint, embora não tenha sido incluído na amostra inicial fornecida pelo atacante ([00:05:24](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.96v7lait6ofc)).
  - **Força-tarefa e riscos de exposição em APIs**: Farcano solicitou a criação de uma força-tarefa para investigar outras APIs expostas, dado que a estrutura atual permite múltiplas exposições devido à gestão inadequada de contas e permissões ([00:05:24](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.96v7lait6ofc)). Aurelio Saraiva destacou que o problema é sistêmico, citando vulnerabilidades conhecidas nos sistemas "Mobo", "Lead Form" e backoffice, que compartilham endpoints e apresentam riscos de segurança, permitindo acesso a dados sem o devido controle de autorização ([00:06:33](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.g4chv55wwid4)).
  - **Necessidade de reestruturação de APIs**: Aurelio Saraiva e Renato Zannon concordaram que a equipe precisa ser mais agressiva na separação dos endpoints e na reestruturação das permissões, mesmo que isso cause quebras temporárias nos sistemas ([00:06:33](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.g4chv55wwid4)). A preocupação principal é evitar que, ao duplicar aplicações para resolver o problema, a equipe apenas replique as vulnerabilidades existentes, sendo necessário garantir que o desenho da autorização relacione corretamente o usuário autenticado com a informação acessada ([00:07:53](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.3mqfvhogay6o)).
  - **Análise de segurança via Kong**: Para identificar as aplicações mais críticas, Renato Zannon explicou que o Kong já coleta métricas que permitem mapear quais tipos de usuários e aplicações acessam dados específicos. A estratégia definida envolve utilizar esses dados para identificar quais aplicações aceitam múltiplos tipos de tokens de cliente, permitindo realizar testes de penetração e priorizar as correções necessárias, reconhecendo que alguns sistemas legados podem exigir uma reformulação completa ([00:09:59](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.pskgm9fwopjz)).
  - **Descontinuação do GraphQL**: Aurelio Saraiva informou que não serão aprovadas novas aplicações utilizando GraphQL, pois estas frequentemente levam à exposição indevida de dados. A equipe está comprometida em revisar as implementações existentes de GraphQL com o objetivo de descontinuá-las, garantindo que o desenvolvimento futuro não perpetue os riscos de segurança atuais ([00:11:20](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.k3r5nt064hg)).
  - **Próximos passos e alinhamento interno**: A equipe precisa informar Sérgio Rômulo sobre o incidente, com Farcano solicitando a participação de outros membros como ouvintes na reunião ([00:04:17](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.iepmizp3v8sj)). Renato Zannon e Aurelio Saraiva planejaram se encontrar em breve para se preparar para este alinhamento com Sérgio Rômulo, antes da viagem de Aurelio Saraiva para o Brasil no dia seguinte ([00:12:37](https://docs.google.com/document/d/1Js0seR_B1sOJF9T9cKmvhbg0ya4P7XiHyjPg313uugE/edit?ouid=108913238464406425154#heading=h.l5bsovoqrhl9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hY1vD4_WUi7WG6z42GGgDxIXOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 6, 2026

## Reunião em 6 de jun. de 2026 às 23:00 CEST - Transcrição

### 00:00:20

  

**Aurelio Saraiva:** E aí, Z?

**Renato Zannon:** E aí, coisa

**Aurelio Saraiva:** E aí? Coisa boa, cara. Me dá, me dá só um segundinho só.

**Renato Zannon:** boa?

**Aurelio Saraiva:** Pera aí que o meu fone tá com Só para não fazer barulho porque senão vai acordar Sofia. De tá de boa. Falou alguma coisa aí. Ah,

**Renato Zannon:** Oi.

**Aurelio Saraiva:** tá certo me escou também.

**Renato Zannon:** Sim, escuto. Um pouco abafado, mas dá para

**Aurelio Saraiva:** Ah, tá.

**Renato Zannon:** entender.

**Aurelio Saraiva:** Beleza. E aí, conta aí o que que

**Renato Zannon:** Então, coisa boa,

**Aurelio Saraiva:** rolou?

**Renato Zannon:** eh, eh, resumo da história, tá? A gente recebeu, eh, tem uma empresa KSUR, que faz eh inteligência de ameaça pra gente. Eh, aí eles identificaram um post eh em um fórum que da Dark Web oferecendo uma base de acreditos. Eh, aí o cara falava que tinha explorado vulnerabilidade, etc., tinha eh um sample com dados supostamente reais.

  
  

### 00:01:36

  

**Renato Zannon:** Avisaram a gente, a gente começou a investigar. Eh, e aí os dados são reais a princípio, tá? Dados de 10.000 contratos daquelitas, do tipo nome, CPF, etc. Mas também valor do contrato, quanto que a pessoa tá devendo, eh, data do contrato, esse tipo de coisa. Eh, a Dul também. Eh, aí olhando nas métricas, tentando encontrar por onde que poderia ter sido o vazamento, eh teve acesso bastante fora do padrão a partir de tes da Suíça, eh, para API de Londres e para uma API também do consignado, mas falo isso depois. consignato legado, eh, batendo em lançade lo, tá? Aí, olhando melhor, esse point, que é um end point provavelmente usado só internamente, ele também tava aceitando request de consulta, aliás, de account. Eh, ele não recebe filtro,

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** ele tem filtros opcionais por CPF, mas ele inclusive aceita sem filtro nenhum e ele retorna todos os donos da base, inclusive paginadinho.

**Aurelio Saraiva:** Ele não é usado no no mobo com ele pro

**Renato Zannon:** Oi. Então,

**Aurelio Saraiva:** mobo,

**Renato Zannon:** eu tava suspeitando que sim, mas olhando o tráfego, cara, não é compatível com isso não.

  
  

### 00:03:07

  

**Renato Zannon:** Olhando userens que batem e tal,

**Aurelio Saraiva:** tá?

**Renato Zannon:** é só é realmente só consultant. consulta antiao interno,

**Aurelio Saraiva:** Eh, m\*\*\*\*.

**Renato Zannon:** né? E aí, enfim, a gente tá tentando entrar em contato com o cara no grupo lá que a Fátima colocou.

**Aurelio Saraiva:** Eu

**Renato Zannon:** A gente tá eh tá com a galera da Xur que conseguiram contato com ele para ver que que quer, porque assim, uma coisa é corrigir a vulnerabilidade, beleza? corrige é fácil. Eh, mas eh assim, ele a princípio ele quer dinheiro porque tava vendendo a base, tá? Aí e a gente não tem garantia de que ele não vá vender para outros compradores. Aí tem todo um processo de resposta incidente que precisa começar agora, notificar bacin, esse tipo de coisa.

**Aurelio Saraiva:** Nossa, pior que f\*\*\* porque são nossa, 10.000 contratos.

**Renato Zannon:** Isso é o que ele mandou de prova, tá? Mas na verdade o mesmo ind point ele inclusive é paginado em mostra total no final que é mais de 1 milhão de contratos de todos os

**Aurelio Saraiva:** Que m\*\*\*\*. Deve ter feito download.

  
  

### 00:04:17

  

**Renato Zannon:** produtos.

**Aurelio Saraiva:** Deve ter feito download de muita coisa,

**Renato Zannon:** É,

**Aurelio Saraiva:** viu?

**Renato Zannon:** é o o a as chamadas começaram dia 30 de maio. Eh, até fechei já, porque óbvio, não vou deixar a vulnerabilidade aberta, mas hoje não teve chamada. Caro, já extrai tudo que tinha que extrair.

**Aurelio Saraiva:** Sim. OK. Eh, que que a gente vai fazer de próximo passos aí? Ah, fala com que vai ter uma reunião daqui a pouco com serve.

**Renato Zannon:** Sim. Eh, o porque a gente a gente falou só com Farcano até agora. Eh, a gente tem que avisar o Sérgio Rômulo. Eh, aí o Farcano pediu para desenvolver também. Eh, mas enfim, fica mais como ouvinte mesmo. Eh, aí além disso, eh, tem também um caso do consignado de, eh, agendamento de salário, que é similar, tá, que recebe eh só que lá no caso ele recebe um CPF, um end point graphic, que é autenticado, mas ele recebe o CPF como input. que você passa qualquer CPF, ele te retorna qualquer compado de qualquer cliente.

**Aurelio Saraiva:** Угуm.

  
  

### 00:05:24

  

**Renato Zannon:** Eh, isso aí eu pedi pro Copilot corrigir, vou ver se ele consegue. Eh, e dá para ver que teve bastante chamada nesse end point também, o payf, tá? Eh, isso aí eu não parei para olhar ainda que que teve de que que que tem de saída de informação lá, só que e porque também não tava incluso no sample que o cara mandou. os que o cara mandou de S era coisa do de Luan. Eh, mas além disso, além desses dois casos,

**Aurelio Saraiva:** Tá,

**Renato Zannon:** o FCAN pediu para fazer uma uma força tarefa, enfim, para olhar outros casos similares que possam ter a nossa apelid

**Aurelio Saraiva:** cara. Tem vários assim, cara. É um negócio que eu tô reportando já faz algum tempo já. Sabe o quanto que a gente tem um monte de exposição nas nossas IP

**Renato Zannon:** Угуm.

**Aurelio Saraiva:** aí, sabe, pelo account, porque a gente permite uma bagunça lá de vários múltiplos accounts, né? Eh, era uma questão de tipo, não era se vai para quando só. E e assim, a gente nunca priorizou atacar isso aí, nem mesmo grafit. Grapel tem um monte.

  
  

### 00:06:33

  

**Aurelio Saraiva:** O mobo, o mobo do o do BFS do mobo, cara, é um dos piores. Tá lá exposto. Em qualquer token eu consigo acessar qualquer dado, né? Ou seja, assim, eh, o impacto é grande, sabe? E assim, aí a gente também tem o o BFF do lead form, que é o mesmo do lead form, é o mesmo do MDO, do backoffice também. Mesma coisa assim, usa os mesmos points com guia GF, sabe? Aí a gente vai bloquear vai bloquear backofice também, sabe? Eh, é um problema em cascata aí, já que eh sei lá, força tarefa aí para

**Renato Zannon:** Vai.

**Aurelio Saraiva:** assistência.

**Renato Zannon:** É assim, eu já tenho meio que a resposta, mas eu tava tentando encontrar um jeito de não ter uma quebra, mas eu acho que não vai ter como não ter uma quebra nisso, tipo de, digo, de exigir os end points serem separados, porque mesmo no desenho de autorização que eu tava fazendo de permissionamento, eh permitia um um tempo, tipo permitia esse tipo de caso, sabe? permitia como legacy, mas permitia porque tava partindo da premissa que não ia querer quebrar as APIs. Mas eu acho que a gente vai ter que ser mais agressivo depois

  
  

### 00:07:53

  

**Aurelio Saraiva:** Uhum. Não vai ter que ser, cara.

**Renato Zannon:** dessa.

**Aurelio Saraiva:** Não tem como, porque a gente tá misturando ali, né? E aí é o que a gente tem que tomar cuidado é que o pessoal ele vai eles vão querer duplicar a aplicação, aí eles vão duplicar igual o jeito que tá,

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** né? Aí não vai servir de nada, né?

**Renato Zannon:** Sim.

**Aurelio Saraiva:** Eh, mas assim, eu acho que o impacto o link forma de home, cara, é de menos, mas o mobo, cara, é o mais crítico. Se a gente fechar ali, é que ali não tem como fechar, na verdade, né? O problema dali é que é conseguir associar o usuário autenticado com todas as requisições de relacionar aquele aquele o auler da

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** informação.

**Renato Zannon:** Mas você diz que ele recebe muito input como CPF, como input, é isso? Ao invés de pegar o

**Aurelio Saraiva:** Eh, cara, eu não lembro se ele recebe input via CP,

**Renato Zannon:** token,

**Aurelio Saraiva:** mas eh, por exemplo, se o cara, se o seu invoor, tá, pegou aí essa base inteira do de L aí, tá?

  
  

### 00:08:55

  

**Aurelio Saraiva:** Ele tem acesso ao longs, ele tem ali dentro provavelmente o ID de o ID de person, o ID de long e vários outros IDs de de dentro da plataforma.

**Renato Zannon:** sim, sim.

**Aurelio Saraiva:** Com esses 10 aí eles conseguem bater nos outros points que estão por m FF, coletar muito mais outros

**Renato Zannon:** É,

**Aurelio Saraiva:** datos.

**Renato Zannon:** não precisa nem do mob BF para isso. Você consegue bater nas aplicações direto, enfim,

**Aurelio Saraiva:** Sim. Ah,

**Renato Zannon:** pelo com base na ID.

**Aurelio Saraiva:** esse P não tá fechado, né?

**Renato Zannon:** Tem sim.

**Aurelio Saraiva:** Então,

**Renato Zannon:** OK.

**Aurelio Saraiva:** tá. Eh, sei lá. Não sei como é que a gente vai resolver isso aí, não, mas vai ter que ser, vai ter que causar incidente

**Renato Zannon:** Sim,

**Aurelio Saraiva:** interno.

**Renato Zannon:** é ser um pouco mais agressivo nisso, né, cara? Se tivesse sido, eu não teria tido esse problema.

**Aurelio Saraiva:** Tem, não tem como a gente fazer alguma análise no Kong ali do tipo para ver quais são as aplicações que fazer alguma coisa do tipo aplicações que estão aceitando múltiplos tipos de token token de de de cliente, né?

  
  

### 00:09:59

  

**Aurelio Saraiva:** Eh, e pelo menos para identificar elas, né? explicar quais são as possibilidades. Aí depois a gente faz um penteino delas para ver um a um para ver que que é

**Renato Zannon:** Sim, sim.

**Aurelio Saraiva:** crítico, que beleza essa descarpa essa encu essa de caixa porque a gente começa a fazer talvez uma análise aí nesse ponto começar por aí, né?

**Renato Zannon:** Sim. É, eh, inclusive eu coloquei uma métrica não faz muito tempo no Conk pensando para fazer isso. Eh, então a gente consegue sim, por aplicação, a gente sabe quais tipos de usuário acessam elas na prática pegando o tráfego.

**Aurelio Saraiva:** Так.

**Renato Zannon:** Mas assim, eh, é que tem dois casos, né? Tem o caso da aplicação mista, né? que nesse caso de Luan que é que é esse caso mais complexo que a gente tem que olhar no detalhe e esse outro que você comentou do do M BFF que é o Sopassa um ID, ele é mais complexo porque possivelmente tem que remodelar a PI para resolver ou enfim colocar restrições a mais. Eh, é um caso clássico, né? Chamo de de bola ou essa vulnerabilidade, né? Eh, quando é com ID ainda é menos crítico.

  
  

### 00:11:20

  

**Renato Zannon:** O problema é um CPF, porque CPF você pega em qualquer

**Aurelio Saraiva:** É, então é que eu por exemplo aqui no mobo eu não ten eu não tenho certeza do todos os casos a gente bate

**Renato Zannon:** lugar.

**Aurelio Saraiva:** com tá, mas assim com toda certeza deve ter algum ponto que expõe CP, sabe? Porque assim, se é gráfico el cara, dependendo do que tá lá, eu faço o que eu quiser,

**Renato Zannon:** Sim.

**Aurelio Saraiva:** né?

**Renato Zannon:** É, e as aplicações GRF estão super abandonadas, né? Então, eh, a gente não tem certeza do que tá sendo exposto por ali. Vamos ter que pegar elas e revisar completamente isso se não descontinuar mesmo.

**Aurelio Saraiva:** Não, não. Continuar com toda certeza. Eu já avisei todo os frontendes, todo o time de frontend, cara, que a gente não vai aprovar nenhuma aplicação e de de grafel, cara. Nenhuma assim, tanto é que K da Grap usa do do servidor eh do BFSF com as aplicações internas e aí põe depoint, mas você não vai usar grapel diretamente, né? Porque assim não não que limita, não que vai resolver o problema. O ponto é que a gente põe pelo menos a arante que vai expor três dados, né?

  
  

### 00:12:37

  

**Aurelio Saraiva:** Enquanto gráfico ela, eu posso fazer uma enriquecer os dados, porque acaba se tornando

**Renato Zannon:** Sim, sim. É, mas eu digo,

**Aurelio Saraiva:** ter

**Renato Zannon:** uma coisa é parar de desenvolver, outra coisa é descontinu que já existe, que aí é mais

**Aurelio Saraiva:** beleza. Eu que eu eu não sei nem que eu por onde começar.

**Renato Zannon:** complicado.

**Aurelio Saraiva:** Ver se tem aqui que eu fi surpresa agora. Ninguém ter me avisado me chamado antes já.

**Renato Zannon:** É, eu sabia que era de noite aí, cara. Não, não sabia que o o Ricardo ia pedir para te

**Aurelio Saraiva:** Que hora,

**Renato Zannon:** envolver.

**Aurelio Saraiva:** que hora que foi?

**Renato Zannon:** Não foi de tarde, foi, sei lá, 3 da tarde aqui do Brasil, já era 8 da noite.

**Aurelio Saraiva:** Ai,

**Renato Zannon:** Aí mas boa,

**Aurelio Saraiva:** foi.

**Renato Zannon:** daqui 15 minutinhos até até a reunião lá com o Sérgio. Então vou respirar um ar

**Aurelio Saraiva:** Tá beleza. De qualquer forma, eh, eu tenho,

**Renato Zannon:** aqui.

**Aurelio Saraiva:** eh, de qualquer forma, eu vou também vou para pro Brasil, né? Amanhã eu pego voo 8 da noite

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** aqui.

**Renato Zannon:** Beleza.

**Aurelio Saraiva:** Beleza, então até daqui a pouco.

**Renato Zannon:** Vai ser divertido.

**Aurelio Saraiva:** Vai.

**Renato Zannon:** Valeu,

**Aurelio Saraiva:** Valeu, não.

  
  

### A transcrição foi encerrada após 00:13:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr