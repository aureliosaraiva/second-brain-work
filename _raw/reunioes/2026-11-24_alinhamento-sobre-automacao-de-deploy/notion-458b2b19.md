Here is the result of "fetch" for the Page with URL https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19 as of 2026-11-24T17:59:54.231Z:
<page url="https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Nome da reunião":"<b>Alinhamento sobre Automação de Deploy</b>","date:Date:is_datetime":0,"date:Date:start":"2026-11-24","url":"https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes view-url="https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19">
<b>Alinhamento sobre Automação de Deploy</b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Conversar com Ricardo sobre implementar teste de automação em C2C [^https://app.notion.com/p/422ed3be185b809cac33ceea5fa2a131#422ed3be185b802e80e2dbfa543c57b7]
- [ ] Abrir thread no Slack com André e Vinícius Fragale para alinhar implementação em C2C [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b801fbb2fda118c0be046][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b802e80e2dbfa543c57b7][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80c29242c815f99492e8]
- [ ] Rebaixar classificação de tier de um repositório C2C para permitir deploy automático [^https://app.notion.com/p/422ed3be185b809cac33ceea5fa2a131#422ed3be185b8037ac02f4b17f36bbaa][^https://app.notion.com/p/422ed3be185b809cac33ceea5fa2a131#422ed3be185b80329133d1858e5c26a5]
- [ ] Dar um toque em <mention url="user://4c27eed4-d5b8-40a9-9433-110a056b816a/pferreiracamila@gmail.com">Camila Ferreira</mention> sobre a aprovação do TypeSafe que está travada há mais de duas semanas [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80ffbdc9e4cf4bb61763][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8062a691d0e85e076f6b]

### Progresso

- <b>Sistema de classificação de risco de PRs:</b> Em desenvolvimento, deve estar disponível em 2-3 semanas [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8066b1bec2543c451dbb][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8060a9a2ec02afdb617b]
- <b>Contratação do TypeSafe:</b> Ferramenta para classificação de risco está em processo de contratação, mas travada no jurídico/compras [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8010a740c3063c24548d][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8068a414d8bfb1377db0]
- <b>Shadow Mode:</b> Sistema de classificação será rodado em Shadow Mode para validar assertividade antes de liberar [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b801190f0fb1896585dae]
- <b>Proposta de teste:</b> Decisão de testar deploy automático em C2C ao invés de portal logístico, por ser um negócio de menor relevância e menor risco [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8037ac02f4b17f36bbaa][^https://app.notion.com/p/422ed3be185b809cac33ceea5fa2a131#422ed3be185b8037ac02f4b17f36bbaa]

### Bloqueios

- <b>Classificação Tier limitando testes:</b> Aplicações que tocam o cliente são Tier 2, mas deploy automático só está liberado para Tier 3, impedindo testes em cenários reais [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80c5977fe0e5c215b8b8][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80169e2dcd32cc7aa4ec]
- <b>Repositórios não são parcialmente configuráveis:</b> Não é possível liberar deploy automático para apenas parte de um repositório - precisa ser o repositório inteiro [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b807f9241e735ea00af82][^https://app.notion.com/p/422ed3be185b809cac33ceea5fa2a131#422ed3be185b807f9241e735ea00af82]
- <b>TypeSafe travado há mais de 2 semanas:</b> Aprovação jurídica/compras está bloqueando a ferramenta essencial para classificação de risco de PRs. Processo está com Juliana Campos e Thiago lidera a liberação [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b808c8807dc93b0588563][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b8068a414d8bfb1377db0][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80649d46da7b3ebd29ec][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b805fbcf0ebac9b9f7cd8]
- <b>Aplicações críticas (Tier 1):</b> Leadform e outras aplicações de acquisition são muito críticas para liberar automação no curto prazo - podem gerar prejuízos milionários se quebrarem [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80898dd7cf4e5ea38bf7][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80f39b25c70bf01d55ea][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80fb8d49f217a6fa6eea]
- <b>Maturidade da solução:</b> Harness e processo de testes acabaram de nascer, precisam amadurecer antes de escalar para aplicações de maior risco [^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80ccbf0bf71179b58b1c][^https://app.notion.com/p/422ed3be185b80e2936dd952458b2b19#422ed3be185b80e6b334ecf1eb082c74]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Muito obrigado, Robis.
</line>

<line speaker="A">
Então, quero entender você, que eu perdi a sua janela, acho.
</line>

<line speaker="A">
Então, o ponto, cara, é que assim...
</line>

<line speaker="A">
O testador trabalha muito com a minha visão de interface com o cliente.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
Se não tiver nada a ver com o cliente, não tem o que testar.
</line>

<line speaker="A">
Não tem como gerar a testa B. As aplicações não usam o flag-smit e outras coisas assim.
</line>

<line speaker="B">
Mesmo aplicação interna, tipo portal, operações, esse tipo de coisa?
</line>

<line speaker="A">
Nenhuma delas usa flag-meet e elas não são tier 3, elas são tier...
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
Pelo contrário, elas são mais críticas do que algumas interfaces do cliente.
</line>

<line speaker="A">
Porque...
</line>

<line speaker="B">
Sim, sim, perfeito.
</line>

<line speaker="A">
Entendeu?
</line>

<line speaker="A">
Então, esse que é o ponto, esse que eu tô na dúvida, cara, que é que, assim, basicamente a gente não tem...
</line>

<line speaker="A">
aplicações nesse nível, sabe?
</line>

<line speaker="A">
É... Assim, o que dá pra fazer, sabe?
</line>

<line speaker="A">
Se o time de B2B ou de AutoFin, quer dizer, rebaixar o nível da aplicação que está com o cliente, É.
</line>

<line speaker="C">
Fazer um repo, tipo fazer um repo, rebaixa o nível de um repo só.
</line>

<line speaker="A">
Só fazendo isso aí...
</line>

<line speaker="A">
Eles podem pegar aquele reto alto fim Outro fim é, que você está até chegando ao espaço, né?
</line>

<line speaker="B">
Sim, que é no portal logístico.
</line>

<line speaker="A">
Eles podem rebaixar isso para um Tier 3, tá?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
E aí beleza, o time assume o risco se...
</line>

<line speaker="B">
É, mas aí o que seria melhor fazer em C2C, então.
</line>

<line speaker="A">
Se sujeita.
</line>

<line speaker="A">
Ou se tossir, aí eu só tenho que ver um cenário que tem menos impacto ainda.
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Pega um negócio, é, porque autofim não, né, cara, é um negócio grande, mas...
</line>

<line speaker="A">
É.
</line>

<line speaker="C">
É, então seria assim a ideia, a gente pegaria um repositório, ao invés de fazer importar o logista, faria em C2C, que é um business com pouca relevância pra gente, e podemos tomar um pouco mais de risco, aí teria que rebaixar o...
</line>

<line speaker="C">
e baixar a...
</line>

<line speaker="C">
Outro dia.
</line>

<line speaker="B">
Ele iria partir, certo?
</line>

<line speaker="A">
Não, é que o rebaixar na verdade é uma escala...
</line>

<line speaker="B">
Vai aumentar.
</line>

<line speaker="A">
É, é escala BCG.
</line>

<line speaker="B">
aumentar, é o contrário é o contrário Então, tá bom.
</line>

<line speaker="A">
É a escala BCG.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="A">
Você rebaixa e aumenta o número.
</line>

<line speaker="B">
Fechou.
</line>

<line speaker="A">
Porque assim...
</line>

<line speaker="A">
Porque tudo hoje que toca o cliente, nada disso aí é considerado Tier 3, né?
</line>

<line speaker="A">
Então tudo acaba sendo dia 2 e o que a gente tem liberando Liberando o método automático é só o Tier 3.
</line>

<line speaker="A">
Então assim, o cenário mais rápido para você conseguir testar e validar um negócio mais autônomo com o menu físico é o time rebaixando a classificação.
</line>

<line speaker="B">
Vai rebaixar.
</line>

<line speaker="A">
de uma aplicação de baixo risco para você conseguir testar essa autonomia.
</line>

<line speaker="C">
Vamos.
</line>

<line speaker="C">
Com quem eu falo? Coloco você na conversa?
</line>

<line speaker="A">
Ah cara, se quiser abrir uma thread ali em cima, acho que tá com o Wanda isso, né?
</line>

<line speaker="B">
O Anderson está de férias, aí é o André e o Vinícius Fragale.
</line>

<line speaker="A">
E se quiser abrir ali, o atletico hoje comigo também.
</line>

<line speaker="B">
Tá bom, mas só sync, né?
</line>

<line speaker="A">
Isso, isso.
</line>

<line speaker="A">
Acho que eu precisei...
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="A">
Até que assim que é melhor.
</line>

<line speaker="C">
A gente faz por Slack.
</line>

<line speaker="A">
Seja assim, né?
</line>

<line speaker="C">
E depois vai ter a questão de resolver para escalar no futuro, né? Que aí sim, que é o que você está estudando, como que liberaria isso. Aí tem a discussão, quando vai estar maduro, beleza.
</line>

<line speaker="C">
Imagina Não, eu queria te falar assim, tem um ponto que é estar maduro, que é o que você colocou, acabou de começar, concordo com você, acabou de nascer o negócio.
</line>

<line speaker="A">
Ah, deu uma travada e eu não escutei.
</line>

<line speaker="C">
Aí imagina quando ele estiver maduro e o harness funcionar.
</line>

<line speaker="C">
a gente decidir escalar. Aí precisa ter uma solução para mesmo nos repositórios que tem mais risco, você tirar essa validação humana pelo menos no...
</line>

<line speaker="C">
This is Harness de Testa B.
</line>

<line speaker="C">
que um das potências desse assunto é isso, né, você conseguir testar uma série de testes no mesmo dia, na mesma semana.
</line>

<line speaker="C">
Tem uma solução para isso, Aralê? Você está buscando isso?
</line>

<line speaker="A">
Sim, estou buscando uma solução para isso, para a gente liberar isso para o projeto tier 2 em si.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Só que a gente ainda tem riscos aí ainda, tá? Tem outros que, como por exemplo, tirem um, tá?
</line>

<line speaker="A">
Aplicações de um são altamente críticas para o negócio. Então, por exemplo, Lê de forma de auto.
</line>

<line speaker="A">
de acquisition.
</line>

<line speaker="B">
Sim?
</line>

<line speaker="A">
É uma aplicação que eu amo. Se o agente fizer alguma coisa de madrugada e o negócio quebrar ali, a gente só vai ver no dia seguinte muitas vezes, dependendo do montanamento. Por quê?
</line>

<line speaker="A">
Então, é...
</line>

<line speaker="A">
Dá para a gente liberar para alguns cenários ainda, mas ainda existem aplicações mais críticas que ainda vão precisar de mais maturação do processo.
</line>

<line speaker="A">
para a gente conseguir liberar mais coisas. Mas eu acho que dá para escalar em outras aplicações menores, sabe?
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
que tem relevância também bastante para a gente aprender.
</line>

<line speaker="B">
Uhum.
</line>

<line speaker="B">
Beleza, eu vou mandar mensagem para eles.
</line>

<line speaker="A">
É muito mais político, então a gente tem que ir escalando conforme aos poucos, né?
</line>

<line speaker="B">
Sim, sim.
</line>

<line speaker="A">
Tipo, cara, tem projetos que são...
</line>

<line speaker="A">
São realmente...
</line>

<line speaker="A">
pode gerar um prejuízo grande, principalmente no que toca marketing, o time de marketing, conversão.
</line>

<line speaker="B">
Não, posso alterar.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="B">
Uma concertada.
</line>

<line speaker="A">
Imagina só, injetar lá 2 milhões num dia e o Leadform quebrou no dia seguinte, eu perdi 2 milhões.
</line>

<line speaker="C">
Não, beleza.
</line>

<line speaker="C">
Eu vou trocar minha ideia com o Ricardo, que também vê se ele concorda, mas eu gostei da ideia, cara. A gente faz em C2C e aí eu abro aqui com o André e com o Vinícius.
</line>

<line speaker="A">
Isso, isso.
</line>

<line speaker="A">
A gente abre esse FUSI, cara. A gente pode aumentar a área logada, a gente aumenta, por exemplo, a área de B2B.
</line>

<line speaker="A">
é... a gente... sei lá Faz uma etapa específica do lead form em si.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
Dá para a gente trabalhar assim, para a gente ir aumentando as escalas.
</line>

<line speaker="A">
Mas eu acho que vamos testando dessa forma primeiro, liberando o Baixa Nutria, né?
</line>

<line speaker="A">
E depois a gente amadurece ali para ir aumentando. Mas acho que a alternativa tem, tá?
</line>

<line speaker="C">
Não, estou colocando.
</line>

<line speaker="C">
Beleza.
</line>

<line speaker="C">
Eu vou falar com ele aqui, ele topando, eu já abro a thread e a gente alinha pra fazer em C2C, então.
</line>

<line speaker="A">
Fechou então.
</line>

<line speaker="C">
Mas eu tenho uma dúvida, eu acho que esse é o caminho, mas só uma dúvida, daria para pegar um pedaço, por exemplo, do portologista e falar, eu só quero fazer um pedaço tal aqui no começo do portologista?
</line>

<line speaker="C">
É mais complexo. Eu acho que...
</line>

<line speaker="C">
O Mishir é mais complexo, porque você tem um repositório único Ah, então melhor não.
</line>

<line speaker="A">
Sim, dá.
</line>

<line speaker="A">
É que assim, ou eu libero o repositório inteiro ou eu não consigo liberar a última parte.
</line>

<line speaker="A">
É, isso.
</line>

<line speaker="C">
Então vamos pelo sítio C.
</line>

<line speaker="A">
A gente vai conseguir fazer isso aí, né? Eu estou trabalhando no sistema de classificação de risco de PRs, né?
</line>

<line speaker="A">
que eu vou conseguir fazer esse processo aí.
</line>

<line speaker="A">
Tá.
</line>

<line speaker="A">
Vai ter, mas provavelmente a gente só deve estar disponível em umas duas, três semanas, mais ou menos, né?
</line>

<line speaker="B">
Tá bom.
</line>

<line speaker="B">
Boa.
</line>

<line speaker="A">
Eu vou estar rodando Shadow Mode durante um tempo para ver o quão assertivo ele vai estar.
</line>

<line speaker="A">
E eu estou dependendo de...
</line>

<line speaker="A">
Uma aprovação de legal ali, com o time de compras, de uma ferramenta de um modelo para a gente conseguir fazer essas validações. E a gente está travado lá mais de duas semanas.
</line>

<line speaker="B">
Como chama?
</line>

<line speaker="B">
Como chama esse modelo?
</line>

<line speaker="A">
É o TimeSafe.
</line>

<line speaker="A">
Do Je... do Jeves?
</line>

<line speaker="B">
Não?
</line>

<line speaker="A">
Não?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
O modelo de classificação de...
</line>

<line speaker="A">
Deixa eu mandar o link.
</line>

<line speaker="B">
Você vai parar de nascer a resaura, eu não vejo.
</line>

<line speaker="A">
Eu viajei, eu estava no cruzeiro no Mediterrâneo.
</line>

<line speaker="B">
Boa!
</line>

<line speaker="B">
Caramba, legal, cara!
</line>

<line speaker="A">
É, não...
</line>

<line speaker="B">
Eu nunca fiz um cruzeiro também, cara.
</line>

<line speaker="A">
Primeiro eu acho que eu fiz um cruzeiro. Agora eu tô pensando só em viajar no cruzeiro.
</line>

<line speaker="A">
Hã?
</line>

<line speaker="A">
Cara, é muito bom porque, olha só, você não precisa mudar de hotel, você fica lá sete dias, cada dia numa cidade diferente.
</line>

<line speaker="B">
Nunca fiz um cruzeiro. Nunca fiz um cruzeiro.
</line>

<line speaker="A">
Você desce da cidade, conhece a cidade e depois volta para o seu conforto dentro do hotel com um monte de atividades, hidromassagem, um monte de espaço para a criança.
</line>

<line speaker="B">
A sua filha, tranquilo.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="A">
Fica só lá.
</line>

<line speaker="B">
É legal.
</line>

<line speaker="A">
Eu te mandei aí o link, se você quiser...
</line>

<line speaker="B">
Bom...
</line>

<line speaker="B">
Type Safe eu tinha visto já, Type Safe eu conhecia.
</line>

<line speaker="A">
Isso, isso.
</line>

<line speaker="A">
A gente está contratando eles, tá?
</line>

<line speaker="A">
E a gente está com um problema lá em legal, sobre contrato, sei lá...
</line>

<line speaker="A">
cláusulas, sei lá, coisas assim. Então, a gente está duas semanas bloqueado com isso aí. E a gente vai precisar disso aí para poder acelerar a questão de...
</line>

<line speaker="A">
E de classificar sobre risco de perda.
</line>

<line speaker="B">
Amor.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="A">
Só pra você saber, se quiser dar uma pingada lá às vezes, tá?
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Sim.
</line>

<line speaker="C">
Não, beleza? Porque nós vamos precisar disso pra... Tá com quem? Com a Camila?
</line>

<line speaker="C">
Marília? Nubia?
</line>

<line speaker="C">
Dá-lhe seu compras, meu filho.
</line>

<line speaker="A">
Caralho...
</line>

<line speaker="A">
Deixa eu ver... Tá...
</line>

<line speaker="A">
Deixa eu ver aqui o que está aqui.
</line>

<line speaker="A">
Cara, eu acho que tá com a...
</line>

<line speaker="A">
Juliana Campos, né? Olá, Juliana.
</line>

<line speaker="A">
Esse processo aí.
</line>

<line speaker="C">
Fechou.
</line>

<line speaker="A">
É isso aí.
</line>

<line speaker="C">
Eu vou dar um toque lá, cara.
</line>

<line speaker="C">
Deixa eu terminar esse fazer fim a fim aqui.
</line>

<line speaker="C">
Aí eu dou um toque neles e falo que a gente chegou numa etapa aqui de todos os harnests que a gente precisa...
</line>

<line speaker="C">
Eu vou lendo essa ferramenta aí.
</line>

<line speaker="A">
Não, fechou.
</line>

<line speaker="C">
Não, várias coisas, com certeza.
</line>

<line speaker="A">
Isso aqui vai ser essencial para a gente... Cara, não é só essa questão ali. Isso vai destravar a engenharia inteira.
</line>

<line speaker="C">
Mas quanto tempo está na mão deles isso aí, Aurélio?
</line>

<line speaker="C">
Faz tempo?
</line>

<line speaker="A">
Cara, tá mais de duas semanas e pouco aí.
</line>

<line speaker="C">
Porra Eu vou trocar uma ideia com a Camila esses dias Eu vou dar um toque, o time reporta pra ela, né?
</line>

<line speaker="A">
Eu acredito que sim, não tenho certeza.
</line>

<line speaker="B">
Fim, né? Amor.
</line>

<line speaker="B">
Eu vou dar um toque nela.
</line>

<line speaker="A">
O Thiago que está à frente dessa liberação aí, tá?
</line>

<line speaker="A">
Fechou a palavra, Alisson?
</line>

<line speaker="B">
Valeu.
</line>

<line speaker="B">
Obrigado, cara. Um abraço. Falou. Tchau.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>