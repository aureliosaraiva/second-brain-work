Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3d7ed3be185b8145a5ace5a542865e2f as of 2026-09-10T17:06:04.719Z:
<page url="https://app.notion.com/p/3d7ed3be185b8145a5ace5a542865e2f">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e" title="<Touch point> AI Factory Software Development ‣"/>
</ancestor-path>
<properties>
{"title":"\\<Touch point\\> AI Factory Software Development"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Passar mensagem no próximo all-hands de setembro sobre intensificação do uso do Harness como forma padrão de trabalho da Creditas [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80f0b000cd514d21e758][^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80dbb7f3d1ab46a5ff3d]
	### Progresso
	- Estratégia implementada com Ana Lu: reduzir tamanho de PRs, quebrando-os em vários PRs menores [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b806a989bd6b67c389cd5]
	- Discussão anterior na terça-feira sobre o tema do Harness já ocorreu [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80f0b000cd514d21e758]
	### Bloqueios
	- **Efeito colateral da estratégia de PRs menores**: quanto mais PRs, mais tempo de acompanhamento de deploy é necessário (exemplo: 10 PRs × 15 minutos vs 1 PR × 15 minutos de acompanhamento em produção) [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80ce991cfa0890b20c4d][^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b8067802dc92f75868b5d]
	- **Classificação incorreta de PRs pelo agente**: o agente às vezes interpreta PRs erroneamente (exemplo: correção de texto sendo classificada como bug ao detectar palavra "fix"), e desenvolvedores dificilmente revisam a classificação [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b809aa560eb48afb4456e][^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80b0bc07ff08b8845b23]
	- **Baixa adoção do Harness**: ferramenta foi lançada como opcional, mas precisa ser comunicada como forma de trabalhar padrão, não opcional [^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80f0b000cd514d21e758][^https://app.notion.com/p/3d7ed3be185b8164b308d393c352325e#3d7ed3be185b80dbb7f3d1ab46a5ff3d]
<empty-block/>
	<empty-block/>
<empty-block/>
	É isso aí pessoal, até a próxima!
	Projeto, projeto.
	pra vocês aí, né? não tem o que conversar pra dentro, né? é isso aí, né?
	E é isso, eu vou passar.
	Só estou me comprometendo com a Ana Lu aí, nesse ponto do orbito de estejo, né? A gente seguiu com uma estratégia ali, vamos tentar reduzir o número de PRs, ou seja, reduzir não, reduzir o tamanho de PRs e vamos quebrar o PRs em vários PRs menores, né?
	Isso também acabou gerando na minha percepção outro efeito aí que é muito similar ao que a Ana Lu comentou, né? Que é, se eu tenho mais PRs, né? Se eu tenho que fazer deploy, eu tenho que acompanhar isso durante 15 minutos ou no tempo médio. Então, se eu tenho 10 PR, que são 10 vezes 15 minutos. Quando, na verdade, às vezes eu poderia ter 1 PR e 15 minutos que é o acompanhamento de produção. Estou dando um exemplo aqui.
	Então, quanto mais PRs, mais eu aumento o tempo de processo síncrono que um dev faz.
	Tem mais um fator, Daniel, que é a classificação errada pelo agente, o agente às vezes interpreta o PR ou a lixo com outra coisa, por exemplo... corrigiu um texto que estava errado, sabe? Isso normalmente não entra como bug, muitas vezes, né? Entra como um ajuste de tarefa, né? E aí, quando ele vê a palavra fixo, coisa muito sujeira desse tipo assim, ele classifica o PR como bug, né? E o dev não vai revisar se o título do PR está ok, se a classificação está ok, muito dificilmente, né?
	Então tem o erro de classificação automática também aqui, que ocorre também em alguns cenários, né?
	Bom, não deu pra trazer pra você, mas na terça a gente já falou sobre esse tema aí, tá? É do Arnas, né? E a gente vai intensificar mais o uso do Harness, não como opção, não como opcional, mas sim como forma de trabalhar de acredito. Então, a ideia é a gente, talvez, levar agora já o Orhan, de pegar o espacinho ali, tá? Do próximo aparelho de setembro, e já passar essa mensagem aí que, tipo, é... Cara, não dizendo que é ser obrigatório de cara, assim, mas ele não é op... Mas dando a mensagem que ele não é opcional, né?
	Ele é a forma de trabalhar da Creditas. Então... Eu acho que isso vai ajudar também. A gente tem o reforço todo dia, né? A cobra lá em cima de ali, ó.
</content>
</page>