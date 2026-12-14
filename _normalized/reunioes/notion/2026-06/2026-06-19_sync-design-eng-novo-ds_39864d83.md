---
title: "Sync: design <> eng novo DS"
date: 2026-06-19
datetime_madrid: "2026-06-19 13:30"
datetime_brt: "2026-06-19 08:30"
source: notion-meeting-notes
notion_page_id: 384ed3be185b81539e85f60b39864d83
notion_url: "https://app.notion.com/p/384ed3be185b81539e85f60b39864d83"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 1494
raw: _raw/reunioes/2026-06-19_sync-design-eng-novo-ds/notion-39864d83.md
raw_id: reu-2026-06-19-sync-design-eng-novo-ds
---

# Sync: design <> eng novo DS

## Resumo

### Tarefas
- [ ] Carol organizar com o time de modernização os casos de uso específicos e o que será testado
- [ ] Fazer post no canal Design Team sobre a iniciativa
- [ ] Agendar reunião de alinhamento com Tati (PM), Aurélio e principais lideranças
- [ ] Carol levantar processo para atualização do Design System em projetos existentes
### Progresso
- **Nova função da Carol**: Carol deixa o contexto de home equity e assume função full design ops, focando 100% na manutenção e evolução do Design System
- **Permissões de PR**: Carol tem permissão para aprovar PRs no Git, junto com Manoel, como parte do grupo Design System
- **Testes em andamento**: Carol está testando modelo de prototipação de designers dentro do Figma usando IA
- **Experimento do Raul**: Raul fez experiência alterando texto na jornada de auto equity, demonstrando viabilidade de alterações simples por designers
### Definições
- **Time escolhido para testes**: Tribo de modernização será o time piloto para testar os novos fluxos
- **Pacote de testes com três frentes**:
	- Designer prototipar dentro do Figma com IA
	- Desenvolvedor construir código usando Code Connect e MCP do Figma
	- Designer fazer alterações simples (tokens de cor, labels de botão, textos)
- **Caso de uso definido**: Criar novo widget de tela de resumo, separando conteúdo misturado de resumo e contrato, que atualmente inclui consignado, top-up e dívidas
- **Colaboração no caso**: Érika, Carol e Raul atuando juntos - Carol constrói template modular com Design System, times contextualizam depois
- **Limites para designers**: Alterações simples no que já existe (tokens de cor, labels de botão, títulos, textos) podem ser feitas por designers; alterações mais complexas seguem fluxo tradicional com developers
- **Processo de PR**: Pessoas podem abrir PRs de forma espontânea, mas decisão final de merge considera relevância para o Design System
- **Estratégia de rollout**: Começar com fluxo do developer criando código, depois expandir para designers, aprendendo com eventuais erros antes de escalar
### Bloqueios
- **Atualização de versões do Design System**: Processo para atualizar Design System em projetos que já utilizam versões anteriores ainda precisa ser definido (versão 1, 2, 2.1, etc.)
- **Escopo de prototipação**: Clarificação sobre níveis de prototipação - baixa fidelidade para alinhamento com stakeholders vs. solução final, com IA funcionando bem para jornadas simples mas não para casos complexos como hub de documentos

## Transcrição

Beleza, cara. Tranquilo. Nós vamos ter duas reuniões agora de quinze minutos. Cara, eu tenho cinco reuniões de 15 minutos em seguida. Cara, rapidinho, deixa eu falar um negócio, aproveitar que a Carol vai estar aqui também, muito rápido. Ele falou que a performance não está legal.
Só pra você saber também, tá? Carol, nós temos quinze minutos, eu já falei por Aurélio também com relação ao Túlio. Eu ia te mandar mensagem depois, Aurélio, mas que bom que você já tá por dentro. É rapidinho, Aurélio. A gente queria alinhar contigo duas coisas.
Quais times que a gente pode escolher para pegar cases e aplicar, como a gente fez com o C2C ali no Harness de engenharia? Eu tenho umas ideias aqui, mas queria a sua opinião também. Por exemplo, a Carol ganhou bastante confiança e liberdade ali com o Manu.
com o Ronaldo, ele entrou num esquema ali que ele abriu um PR para alteração de um texto. Então, eu queria entender contigo qual é o limite? Até onde a gente pode ir? Como que você vê isso acontecendo? Porque eu tô entendendo que dependendo... a relação que o designer tem com engenharia pode ser mais maleável e esse limite pode ser mais blurry?
Eu acho que a gente deveria permitir que as pessoas abram PR de forma espontânea, mas a decisão final, por exemplo, se vai ser mergeado, se isso é relevante para o design system, Por exemplo, o Ronaldo por exemplo abriu. ela justifica no PR e bloqueia.
Então, no geral, eu acho que o pessoal talvez deveria trocar uma ideia antes com o design. E como a gente faz? Porque a Carol hoje ela pode aprovar PR ali no Git? Ela tá com essa liberdade. Todo mundo que está no grupo Design System. Tá Carol ali e o Manoel.
Tá bom. Acho que a Carol, só também oficializando para você, a Carol deixa o contexto de home equity e ela assume a função aqui full design ops, tá? Então ela vai ficar 100% focada na manutenção do design system e na evolução dele. Talvez não full design system, mas com essa referência.
Tem uma questão que a gente está resolvendo, que é o designer conseguir prototipar dentro do Figma usando uma ferramenta de IA. O outro é o designer constrói o código. Depois ele coloca isso no Figma, para o Figma conseguir puxar o LemonPie. Existe outro bypass para construir o HTML.
Esse é um ponto aqui que a gente quer testar dentro desse pacote. Aí o segundo ponto, na verdade ele abre em dois, Não só relacionado ao design system, mas relacionado a alguma alteração em front, portanto o desenvolvedor construiu o código Usando o Code Connect e o MCP que a gente tem no Figma, então o desenvolvedor já captura o componente ali, constrói o código usando IA, como o designer também fazer isso. Que é uma experiência que o Raul fez, foi isso.
Então a gente queria pegar esse pacote desses três pontos. Construiu código com IA usando o CodeConnect e o MCP do Figma? Aí é isso que eu queria te ouvir também, cara, se você concorda com isso? Na verdade, o que a gente precisa ter pra que isso aconteça de maneira organizada e passo a passo aí?
É que eu não sei até que nível a gente quer prototipar, né? A gente está falando de protótipo de widget? São duas coisas aqui. Tem a prototipação para alinhamento com stakeholders, e isso é protótipo de baixa, e aqui eu imagino que não só designers, mas produto e engenharia também vão poder fazer aqui. Então essa é um viés, essa prototipação para alinhamento de baixa.
E ir para a prototipação final, que não é prototipação mais, né? E aí, em jornada simples, a I.A. atua super bem. Journeys mais complexas, por exemplo, a nova hub de documentos jamais poderia ter sido construída com uma I.A., porque ela tem muita complexidade, muita regra de negócio, muita coisa ali, e é muito mais rápido se o designer faz.
Então, a gente tem duas frentes. Tem a coisa do prototipar rápido, e isso independe, porque não vai para a PR, é uma coisa de solução. e o outro sim a solução final que muito provavelmente o designer vai ter uma parte ali na mão e uma parte com a IA. Esse é o bloco do designer, Aurélio. Aí tem outro bloco que é, uma vez que você tem um componente feito ali já no Figma, o developer ele vai construir o código usando IA e o Code Connect, ou o designer vai construir o código usando IA e o Code Connect.
A parte de a gente converter em código, né? Eu acho que a gente consegue fazer isso no time de modernização ali, tá? Inclusive, Carol, tem uma ponta ali que está chamando bastante atenção, é um caso simples, dá para a gente testar, que é criar um novo ídias de tela de resumo.
A gente quer separar lá, tá tudo misturado lá com a tela de resumo e contract, tá? E aí tem coisa de consignado, aí agora tem top-up, tem mostrar dívidas, né? E a gente quer extrair aquilo ali e transformar isso num componente único, né? Que possa abarcar vários sinéticos.
Não tem formulário, é assim, é simples, tá? Então, eu acho que é um caso bem interessante da gente pegar, construir um Figma, prototipar, e converter a navegação inteira em código. Aqui, na verdade, o que a gente pode fazer é uma atuação conjunto da Érika, da Carol e do Raul, porque a Carol pode construir um template modular para essa tela, porque essa tela de resumo vai precisar atender os diferentes contextos, incluindo o pop-up.
Então ela constrói um template modular com o Design System. E a partir do template modular os times contextualizam. Aí aqui eu acho que é um ótimo exemplo de caso. Qual que squad que estamos falando? Modernização? A gente pode pegar esse cenário, e a gente faz esse teste aí.
Mas aí, Aurélio, o designer vai converter em código. E aí eu queria também um case que o developer convertesse em código. Vamos fazer um primeiro do developer e depois a gente faz um do designer. É que eu estou com dificuldade de ver onde uma tarefa que o design vai converter diretamente em código...
Um exemplo do Raul, ele precisava alterar um texto na jornada de auto equity. Por exemplo simples, alteração de texto. Não tem layout nem nada. Alterações, melhorias que o design quer fazer e não depender do time. O que for alteração no que já existe, alteração simples no que já existe, um token de cor, um label de botão, um label de título, alteração simples no que já existe, a gente permite que designers...
A gente vai para o fluxo do Dev pegar o código e criar o código. Porque a gente entende o que vai acontecer, nós vamos aprender algumas coisas aqui, eventualmente cometer alguns erros, e aí depois a gente rola para os outros. É mais fácil criar o exemplo.
Até porque a maioria dos times não usa o novo Design System. Mas modernização usa? Esse time de modernização usa? A gente poderia experimentar design fazendo em outros projetos também. Tá bom. Então, fechando aqui, nós estamos pegando a tribo de modernização, aí nós vamos fazer, na verdade, um pacote de teste, que são três coisas. O designer vai prototipar dentro do Figma, certo?
Isso tá em teste com a Carol. Ela está testando o modelo. O que a tribo dá para fazer já é testar essa construção desse widget no modelo em que o desenvolvedor constrói o código usando o code connect. E aí a gente vai escolher alterações simples para que o designer faça. É o que a gente está combinando tudo nessa tribo. Beleza. Se organiza aí, Carol, exatamente com o time quais são os casos de uso, o que vai ser feito. Eu vou fazer um post lá no canal Design Team.
Acho que vale pontuar também para a Tati ali, que é a PM. Vale chamar um papo com eles todos para fazer um... A gente chama o Aurélio também, a Tati, os principais lideranças ali. Ok. Legal, e aí uma outra coisa rapidinho, uma coisa que a gente não resolveu ainda, não sei se o Manuel e a Carol pensaram nisso, mas é como que a gente vai atualizar o Design System em projetos que já estão utilizando. Porque o Design System gera versão, versão 1, 2, e assim vai por diante.
quando a gente construiu um widget de tela de resumo, ele vai ser construído na versão 2.1. Eu acho que isso está no harness deles, mas eu vou dar um global check, e se não está no harness com certeza está no radar da Carol. O Rainer não toca nos projetos então.
Tá, então vou falar para a Carol levantar um processo. Ciao.
