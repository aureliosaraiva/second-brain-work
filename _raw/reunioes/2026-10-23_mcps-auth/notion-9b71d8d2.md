Here is the result of "fetch" for the Page with URL https://app.notion.com/p/402ed3be185b810fa4eec5239b71d8d2 as of 2026-10-23T17:47:38.095Z:
<page url="https://app.notion.com/p/402ed3be185b810fa4eec5239b71d8d2">
<ancestor-path></ancestor-path>
<properties>
{"title":"MCPs & Auth"}
</properties>
<content>
<p>
### Tarefas

- [ ] Investigar viabilidade de gerar relatório de aplicações que não estão propagando o security context nas requisições [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80f2b96bc7ed51fce8f8]
- [ ] Estruturar plano gradual de enforcement de propagação do security context nas aplicações (troca de biblioteca HTTP ou atualização do toolkit) [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80c3bdb8f965a74907e9]
- [ ] Definir e implementar modelo de permissionamento para a camada MCP com padrão "nada tem permissão por padrão" [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80a48aaacdc34f7a28df]
- [ ] Preparar narrativa para apresentar ao Ricardo explicando a complexidade real do problema (não basta "colocar 15 agentes") [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80d7893ae54094106b45]
- [ ] Trocar ideia sobre o que pode ser estruturado no nível de engenharia junto ao time de security, de forma independente da execução imediata [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80e8916ce9ec33a081aa][^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80909f55d6cc5b15957c]

### Progresso

- <b>Propagação do security context:</b> Dois mecanismos já funcionando bem:[^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b801da733eda3205dfe32]
  - Toolkit Kotlin: propaga automaticamente o security context; a maioria dos componentes de plataforma (Oculus) já está usando
  - Biblioteca Node: mesma funcionalidade, usada na camada de BFF e outras
- <b>Proposta de separação de problemas:</b> Discutiu-se separar o passivo legado de APIs (grande e complexo) do problema imediato de liberar MCP de forma correta [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80898a24c843fbe54585][^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b802ba7b0df8a277cdf80]
- <b>Modelo proposto para MCP:</b> Liberar a camada MCP já com novo modelo de permissionamento granular, começando do zero com "nada tem permissão por padrão", forçando os times a configurar permissões conforme os agentes precisam agir [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80a48aaacdc34f7a28df]
- <b>APIs legadas:</b> O padrão atual é acesso liberado para tudo; aplicações novas deveriam nascer com permissionamento granular, mas as antigas ainda estão no padrão aberto [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b802bb9b4ca4524441005]

### Bloqueios

- <b>Passivo gigante nas APIs:</b> Cada aplicação precisaria remapear controles de permissão (ex: Spring Boot), o que representa esforço alto mesmo com uso de IA para acelerar [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b802887cffcafdacd87f8][^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b8014984deaad5ed59386]
- <b>Comunicação via API com acesso total:</b> Times estão usando API keys com acesso irrestrito para chamadas entre serviços, gerando problemas de representação/impersonation já existentes [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80f080c1ea40abfffa73]
- <b>Sobrecarga do time de security:</b> Cada time precisaria conversar com security para organizar permissões, gerando carga operacional significativa [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b80abba6bfbcde0f33e60]
- <b>Escopo de permissionamento por endpoint:</b> Configuração granular exige reescrita e parametrização por endpoint, processo trabalhoso [^https://app.notion.com/p/402ed3be185b81ba8f66c580c0add971#402ed3be185b802887cffcafdacd87f8]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Você queria comentar na edição do Secret Contacts para a gente começar a propagar essas informações na... requisições, com caminho obrigatório. A gente consegue gerar um relatório de quais são as aplicações que não estão propagando essa informação? Para mim, deve levar um trabalho grande para conseguir gerar um relatório disso aí. Mas, se a gente conseguir, seria interessante.

Porque, assim, a gente já tem dois formatos que estão funcionando muito bem, tá? O toolkit do Kotlin, propaga automaticamente tudo, ou seja, quase todos os componentes de plataforma ali no Oculus já estão com isso, e quando as pessoas estão atualizando o toolkit, já automaticamente já está propagando. E a gente tem uma biblioteca do Node também, que está sendo usada também na camada de BFF e outras assim, que tem o mesmo comportamento, um comportamento muito similar, para fazer propagação automática do security context também.

formas aí de fazer um certo enforcement aí nas aplicações, eu acho que se a gente conseguir gerar um relatório de como é que está isso aí, a gente talvez possa gerar um plano rápido de, muitas vezes é só trocar a biblioteca de HTTP e outras vezes é só atualizar a biblioteca do código e a gente já resolveria isso aí.

Então, já conseguiria, pelo menos, resolver a parte do problema que é uma garantia que todo mundo propague. O que eu vou fazer com isso depois é onde está.

Tá legal, porque aí a gente pode meio que tentar resolver isso nas aplicações, né? É trabalhoso, mas não é difícil.

Não vai resolver o problema do resto, porque a galera está se comunicando hoje de tudo via API. Estão colocando os avifs ali para fazer chamada de API, que tem acesso total, e aí fazendo representação. Já está com problema aí. Mas assim, eu entendo que tem esse ponto aí, ou seja, definir talvez a arquitetura, definir

não resolve o problema, porque cada aplicação vai ter que aplicar o seu escopo de permissionamento, né, e configuração e tudo mais, né, e aí, só que pedir pra todo mundo fazer isso aí, vai dar bastante trabalho, né, e aí, o que daria pra gente tentar fazer seria...

Liberar o MCP, a camada de MCP, pelo menos, com o novo modelo de permacionamento, E, por padrão, nada tem permissão, e aí força os times a ajustar à medida que os agentes vão precisando fazer alguma ação. Nesse modelo, a gente não precisa mexer, por exemplo, no que toca em internal client e custom e coisas assim inicialmente, sabe?

Estou pensando em uma maneira de simplificar, sabe, para que não tenha que gerar um side effect, porque se eu precisar colocar uma... atribuir uma camada de permissionamento extra na camada de internal client que bate o person, eu vou ter que lidar com os consumidores, ou seja, eu tenho uma porrada de consumidor que eu tenho que propagar corretamente a informação, né?

Agora, se eu estou olhando só para a camada de MCP inicialmente, né, em MCP a gente não tem nada. Então, em MCP a gente pode estabelecer o padrão de começar já com o permissionamento e a medida... a medida que o pessoal avança, vai criando as novas para misturamento, enquanto a gente avança com a parte de requisições diretas da EPI, né? Não sei, pensando que alguma forma da gente separar, assim, os problemas, né? Que é, eu tenho um passivo gigante com o EPI, que é assim, e esse vai dar muito trabalho de resolver, né?

Mas eu tenho outro problema agora, que é tentar liberar MCP de forma certa, digamos assim.

É, a outra pergunta que me preocupa é... parece que tem um monte de endpoints, né? Vou ter que colocar isso aí a nível de cada endpoint que eu estou trabalhando para saber o que eu posso fazer, o que eu não posso fazer, né? Então assim, existe um processo de reescrita, de parametrização da aplicação que vai ser alto, né?

E quando eu estou falando a nível de MCP, eu estou querendo uma outra camada que é diferente de API, ou seja, eu consigo sair do zero. mais fácil. Enquanto eu tenho um monte de controles no Spring Boot que eu tenho que remapear tudo isso. Mesmo que eu dê permissão pra todo mundo, o esforço ainda é alto. Claro, eu posso usar o AI pra gente acelerar bastante coisas, mas...

Ainda tem hoje para o asfalto, né?

Sim, só que a API também tem a parte de funcionamento, a diferença é o que o Zalão comentou. Por padrão, todas as aplicações têm acesso a tudo. Se eu criar uma aplicação nova hoje, ela deveria deixar nascer com os modelos de perfuncionamento granulares. Mas os modelos antigos, o padrão está liberado ainda.

Fora que a gente vai ter uma sobrecarga para o time de security, porque cada time que está fazendo a aplicação vai ter que conversar com o time de security para saber como que melhor organiza as permissões, então tem uma carga operacional.

Caralho, minha máquina tá lenta, assim, não sei como, cara, tem 48 GB de memória e tá aí apanhando. Não sei, eu tô com 15 agênias rodando.

Aí eu cheguei a alguns momentos aqui e dava uns conflitos de portas do docker. Ficaram só ver a sua versão do Postgre para botar os testes. Dava uns conflitos de portas. Mas, rola aí.

Não custa, realmente. Queria perguntar, eu entendo toda a sua parte aí, eu queria saber... O que que eu posso fazer, tá, junto com o time de security, independente da gente vai executar agora a parte da engenharia, o que que eu consigo deixar pronto a nível de engenharia

<p />

Não é para a gente olhar agora, mas não sei se a gente pode colocar uma ideia aí para ver o que a gente pode já meio que estruturar, né? Independente de ele dizer que tá aí, né?

Não, perfeito, porque assim, a gente ataca basicamente o volume todo, que é muito de aplicação, né? Então se a gente conseguir fazer isso gradativamente, que não gere resultado imediato, tá bom. Eu já estou preparando.

Tchau, tchau!

Beleza, a gente troca uma ideia depois então, mas eu acho que funciona.

Eu acho que só na hora de narrativa, o que a gente for levar para o Ricardo é um ponto para trazer o nível de complexidade que não é colocar 15 agentes que vai resolver o problema. Sabe, tem que falar o porquê da Copacabana, porquê senão a gente acha que é... Vamos botar uns agentes aí que ele resolve o problema de infraestrutura.

Falou, gente. Tchau, tchau.
</p>
</content>
</page>