Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3d6ed3be185b81b999cfdbf84d7a85af as of 2026-09-09T17:00:32.292Z:
<page url="https://app.notion.com/p/3d6ed3be185b81b999cfdbf84d7a85af">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8" title="Aurelio / Rodrigo ‣"/>
</ancestor-path>
<properties>
{"title":"Aurelio / Rodrigo"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Liberar a nova imagem Docker customizada com suporte a tags do catalog-info [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f0bac7eec3f2c9ffb1][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80e8b51dd15289aa04c9]
	- [ ] Validar a implementação com um time piloto antes de expandir para todos os projetos [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f3a585d72eab0841f2]
	- [ ] Atualizar todos os projetos LangFlow com a nova imagem (via mensagem para todos os times ou PRs automatizados) [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f3a585d72eab0841f2]
	- [ ] Implementar wrapping similar para LangGraph para injeção automática de tags [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80afbe97de8982ac0741]
	- [ ] Thiago para dar mais informações sobre a migração LangFlow → LangGraph discutida no off-site [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80e18b84d4830c99194b]
	- [ ] Agendar reunião futura para discutir Bad Rock [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f5a998f5324d56ac0d]
	### Progresso
	- **Solução de rastreabilidade via Docker**: Rodrigo demonstrou uma implementação que usa imagem Docker customizada para ler o catalog-info da aplicação e injetar tags automaticamente em todas as requisições para LangFlow [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f0bac7eec3f2c9ffb1][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80e8b51dd15289aa04c9][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80109ae7ed8e1582097d]
	- **Tags obrigatórias definidas**: As tags incluem audiência, ONU (já obrigatória), repositório e agente [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f6b8e7d77292a1e2bf][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80028801ed5e89092b76][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b805ca386ea8ab73cbed3][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80d3b3c9f1f700fb17a6]
	- **Validação no build**: A imagem pode ter script que verifica tags obrigatórias durante compilação - se ausentes, o build quebra [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80589126f4122d66acb8][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80dda295e10b521a8fbb]
	- **Estratégia de implementação clara**: Para LangFlow, a solução via imagem Docker já resolve; para LangGraph, será necessário criar wrapping na lib [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80afbe97de8982ac0741]
	### Bloqueios
	- **Dúvidas iniciais sobre injeção automática**: Não estava claro inicialmente como a informação do catalog-info seria consumida e enviada no header, mas foi esclarecido que a imagem Docker customizada faz isso automaticamente [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80f193c3e26eec71701f][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b8038bcc9dc15649e8d9b]
	- **Migração LangFlow → LangGraph pendente**: Toda engenharia usando LangFlow deveria migrar para LangGraph por questões de escalabilidade e versionamento de código [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b804689f7e31c21e0ff60][^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b80818417cfcc48c51968]
	- **Definição de tags para agente no LangFlow**: Ainda não está claro como usuários definiriam a tag de agente no LangFlow (mais simples no LangGraph) [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b802bacb1eb9f2bbbfc5f]
	- **Contexto sobre exclusividade OpenAI/AWS**: Mencionada uma questão de contrato de exclusividade entre AWS, AirDrop e OpenAI que pode estar causando bloqueios [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b8085afdace93d17a5a74]
	- **Juliana pode gastar tempo investigando**: Foi mencionado que Juliana também poderia ficar investigando o mesmo problema já explorado [^https://app.notion.com/p/3d6ed3be185b816b9953df2bd81220a8#3d6ed3be185b8024bd9eddb086f162ab]
<empty-block/>
	<empty-block/>
<empty-block/>
	É, já podemos falar agora aqui, né? Como é que falou?
	A elite precisa ser via marketplace.
	Parece que existe um contrato de exclusividade dos modelos da OpenAI com a AWS, ou não sei o que aconteceu ali. Existe uma treta entre a AWS, a AirDrop e a OpenAI com a exclusividade? E aí parece que há alguma coisa não tão automática no modelo, sabe?
	E a AirDrop é um delas, né? Vou pinhar o que é disponível, mas o drop que não libera é um contrato à partir.
	Não, é, cara, eu tentei aqui e passei só de mim, então, cara, não acessa. E assim, não tinha, tinha zero respostão.
	É, eu acho que é, eu falei naquela ideia ali porque senão a Juliana também vai ficar um tempão investigando, sabe, e cara, até chegar no mesmo conclusão que eu e... Aí eu cheguei a só ficar meio que patinando durante um bom tempo, né?
	Não, mas a gente vai precisar migrar todos os modelos para a Lame Graph, né? Assim, tipo, tudo que a engenharia está fazendo, o Langflow, deveria ser migrado para o Languagraph, né? É por causa da escalabilidade, do versilhamento do código, uma série de coisas, às vezes, assim, né?
	Então, a gente tava até discutindo um tempo aí. Cara, eu não sei, talvez existam algumas soluções aí, tipo, mais low volt pra alguém que não é muito técnico, né? Mas... aí a gente vai ter que ver cada caso, assim, né? Mas, no geral, o padrão deveria ser Lengraph, tá? É... o padrão, tá?
	Mas depois o Thiago talvez possa dar mais algumas conversas sobre isso, a gente estava falando sobre isso durante o off-site, né?
	Sim, sim. E aí é, aí no lang graph a gente consegue encapsular isso, né? E mandar hashtag, né? No lang flow a gente não tem como especificar hashtag lá.
	Mas isso pra... mas a gente vai pegar como essa informação? Isso vai vir automático? Eu não entendi...
	Mas quem que pegaria a informação do catálogo info e jogaria no header? A minha dúvida é essa, sabe? Ok, marcar é fácil, mas quem que vai consumir e enviar isso no header?
	É, mostrar como é que ele... como é que ele está fazendo aí.
	Ah, deixa eu ver aqui...
	Posso ver qual o projeto que consome?
	Ah, e o docker, né?
	Ah, tá. Agora que eu entendi aqui. Aí o Docker aqui, ele faz uma chamada direta para uma imagem interna nossa, não uma imagem pública.
	Aí você colocou na imagem base, na imagem base que a gente criou customizada, para ele ler o catálogo info da aplicação.
	Ah, tá. E aí você consegue definir que toda a request para o link flow ali, né? Ela vai injetar a tag automaticamente, né?
	Tá, entendi, entendi. Agora ficou mais claro, por exemplo, o que que tava rolando aqui no processo, né? Pra mim não tava claro como que ia pegar.
	Não, assim, vai descontinuar, mas eu acho que agora ficou mais claro aqui que, beleza, pra mim é que parece uma mudança bem simples, né, ou seja, coloca a linha e a gente já coloca rastreio em todo mundo, né. Claro, as pessoas têm que atualizar ainda as imagens, né, mas...
	e deveria conseguir ter visibilidade rápida sobre, assim, colocar no código porque a gente consegue falar pra todo mundo, gente, ó, todo mundo atualiza a imagem. e precisa ter essas propriedades no catálogo Info, tá? Aí, sobre as propriedades no catálogo Info, a gente não tem regra lá, assim, não existe uma... Tipo, dá pra criar o que quiser lá, tá?
	Não tem essa dependência, tá? O que eu recomendo, tá? É criar um grupo de... Um grupo novo ali, um annotation, tá? A gente poderia chamar de, tipo, acredita... Ah, jogo, né? Barra... chuveiro. Sei lá, like, ele lê? Não.
	Tá vendo ali? Porque aí... Ah tá, você colocou um de A, né? Ali, né? Tá, beleza. Podia ser, né? Eu não tinha visto essa parte de A antes, né? Então, você pode definir quais são essas tags que são obrigatórias, e o que acontece? Por padrão, a imagem pode ter um script ali na hora que ela está compilando e verificar se existem as tags obrigatórias.
	Se não existir tag obrigatória, o build da imagem deveria quebrar e deveria avisar que estão ausentes essas propriedades que são obrigatórias.
	Isso, porque aí o que acontece? Passa a ser obrigatório, a gente não tem que criar nenhum tipo de outro processo para garantir que está obrigatório, a própria imagem garante isso. E aí a única coisa que a gente garante é que todo mundo esteja utilizando a imagem mais recente, a partir da...
	a partir de um bíblio específico.
	Isso, porque aí o link flow já faz isso, tá? Aí o que acontece? Isso vai resolver o link flow, tá? Aí falta o link graph, aí o link graph entra naquele que eu comentei, sabe? Ou seja, a gente pega a lib do link graph, né, e vê uma forma de a gente criar um wrapping ali, né, que eu garanto que toda request, né, eu tô injetando essa mesma informação também.
	Quais são as tags que você botou ali mesmo? Tem essa audiência e as outras é...
	Ah tá, a ONU é obrigatória, já tá em todos, tá?
	Tá, pode ser, não, beleza, deixa eu ver se tem mais alguma coisa aqui, ah, repositório né, se vai pegar, né?
	Não, o repositório que está rodando a aplicação, né? Aí, nesse caso, você consegue, assim, você pode pegar via GitHub, mas você pode pegar do próprio catálogo Info, essa formação também, tá? Você pode pegar ali no catálogo info, que é bval, tá ali no... Você pode pegar ali... Cadê? Cadê? github.com.br
	Tá vendo? E isso, você pode pegar desse aí, porque esse aí vai trazer, por exemplo, se eu tiver um projeto em outra org, e eu conseguir rastrear, se você pegar só pelo name ali, provavelmente você vai perder esse tracking. Tchau.
	Eu acho que tinha outro ali que era o agente, eu acho, né, que a gente falou.
	Isso, esse agente, aí a gente vê uma forma de a gente... Quando eu fizer um graphing com a Biblioteca do Rap, eu consigo definir o agente ali também. No Lakeflow, eu não sei como é que o pessoal definiria isso aí, mas a ideia é a seguinte. A gente, vamos supor, vou pegar o meu cenário aqui que eu tenho lá do...
	Desenvolvimento Autônomo na Via GitHub, tá? Eu tenho vários agentes especializados, ou seja, eu tenho um agente que faz o discover, um agente que faz o refinamento, um agente que faz o desenvolvimento, outro que faz réplica de comentários, né? E outro que faz fixe.
	Ou seja, eu tenho um agente pra cada situação, né? Pra garantir que o loop inteiro flua, né? E a ideia é eu informar qual que é o agente que eu estou trabalhando ali, ou seja, é o agente de desenvolvimento, o agente de descobre, ou o agente de refinamento. Então, isso me permite, por exemplo, analisar, cara, o que está me gastando aqui mais, cara?
	Desculpe, está me gastando muito, o que eu posso fazer para otimizar? O que o refinamento...
	tá fazendo aqui, que tá me gastando demais aqui, tá gastando mais das vezes que o desenvolvimento. Tá dando um exemplo aqui, sabe? Então, seria uma forma de entender dentro da estrutura, de organização, até do próprio código, né? Porque no final, a gente, na verdade, é mais ético que um monte de estrutura de código.
	Todo tipo de agente, mas no final, é tudo... É pra um puxinho diferente, no final do dia. Na maioria das vezes é pra um puxinho diferente, tá? No meu caso é pra um puxinho diferente que rola de papelagem diferente, né? Então...
	Então, se desse pra vir automático essa ideia de flow por a gente, vocês poderiam injetar isso aí no link flow automaticamente, porque isso vai permitir também que vocês consigam rescrever. Olha, aquele flow ali tá chegando muito curto, quando a gente olha o workflow inteiro, né?
	Cara, o que é que tá deixando de problema, né?
	Tchau.
	Boa, beleza, cara, eu acho que é isso, tá? Acho que tá no caminho bom pra gente seguir.
	Isso, se quiser, cara, liberar essa imagem aí, tá? E aí a gente pede pra algum time aí já mudar, né? Pra ele validar se tá tudo certo, e depois a gente atualiza os outros projetos ali, né? Ou a gente manda uma mensagem pra todo mundo. Ou a gente faz o caminho inverso, que é pegar todos os projetos do Leanflow e já abrir o PR em todos eles para modificar.
	Fechou então, ou não, acho que é isso, depois a gente fala mais aí, eu ia, a gente poxa uma outra reunião depois a gente fala de Bad Rock.
	É isso aí, então. Valeu, Rodrigo.
</content>
</page>