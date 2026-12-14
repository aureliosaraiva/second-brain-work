Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1 as of 2026-12-02T13:07:23.729Z:
<page url="https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Alinhamento do Fluxo de comprovação de vínculo <b><date start=\"2026-12-02\" start-time=\"09:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-12-02T13:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-02T12:30:00.000Z","url":"https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1">
Alinhamento do Fluxo de comprovação de vínculo <b><date start="2026-12-02" start-time="09:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Seguir com a integração direta da PH3A via Trust (sem passar pelo CRIVO) para o fluxo de comprovação de vínculo da iFactory [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80cd83acd245680576ad][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b8036885dff1e861a0d0f]
- [ ] Construir a primeira versão da entrega do comprovante de vínculo no Ops utilizando a PH3A, já integrada no Trust [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80db97f1d32489ac9284]
- [ ] Planejar antecipadamente a migração de fornecedor (ex: COD, Serasa) quando a PH3A for descontinuada — incluir no roadmap do Trust [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80db97f1d32489ac9284][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80db97f1d32489ac9284]
- [ ] Convocar alinhamento com o time de Motores (Flávio, André) sobre o direcionamento arquitetural de desacoplar coleta de dados do CRIVO [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80e2bdc7e222207cb6bb][^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80fcadc6e28b3bc61536]
- [ ] Edu fechar a solução de data source centralizado para consulta de fontes externas (previsão Q1) [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80a9a690e70093ff7a21][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b8009830be18491c4361e]
- [ ] <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> comunicar o direcionamento no chat e garantir alinhamento geral [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b8060b1d1d57d6515ed95]

---

### Progresso

- <b>Decisão tomada:</b> manter a integração direta da PH3A via Trust para o caso de uso de comprovação de vínculo, sem centralizar no CRIVO neste momento [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80cd83acd245680576ad][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80f19c77d6fc6278098b]
- <b>Visão arquitetural definida:</b> o CRIVO deve ser usado apenas como motor de regras/decisão, não como coletor de dados externos [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80bdafb7dd11705fb2a2][^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80f19c77d6fc6278098b]
- <b>Trust já expõe a PH3A</b> e a consulta já está duplicada em alguns processos; o time está ciente [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80fcadc6e28b3bc61536][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80fcadc6e28b3bc61536]
- <b>iFactory já integrada com o Decision Engine:</b> 100% dos dados de rastreabilidade (entrada, saída, processamento) estão sendo registrados [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80feb1a5db491456c046][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80289d9fc71ccca92ac6]
- <b>Fluxo atual:</b> Biú → Decision Engine (DES) → Agente (iFactory); todo o tráfego passa pelo Decision Engine, que concentra a auditoria [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b8068b7b7cd5bb8df3e63][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80368490efcd0a407424]
- <b>Visão de Q1:</b> criar estrutura de data source centralizado que servirá como proxy único para fornecedores externos (CRIVO, iFactory e outros consumirão desse ponto) — solução ainda não fechada [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b8009830be18491c4361e][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b804a8ff0d824e1ac35f4]
- <b>Consulta da PH3A via Trust</b> foi criada em 2021 como legado do antigo flex-residente; não é a solução de longo prazo [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80469edce4feaa33469f][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80e7aafbc2c99e855eb0]

---

### Bloqueios

- <b>Solução de data source centralizado ainda não está fechada</b> (Edu está finalizando); por isso não é possível adotar esse caminho agora [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80a9a690e70093ff7a21][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b8009830be18491c4361e]
- <b>Duplicidade de consulta no curto prazo:</b> a PH3A será consultada tanto pelo CRIVO quanto diretamente, sem cache compartilhado — problema a ser resolvido em Q1 [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b802c83e3e6c72f357428][^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b802c83e3e6c72f357428]
- <b>Alinhamento com time de Motores pendente:</b> decisão arquitetural de tirar coleta de dados do CRIVO pode impactar o time e precisa de validação com Flávio, André e outros [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80e2bdc7e222207cb6bb][^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b80fcadc6e28b3bc61536]
- <b>Preocupação com rastreabilidade e governança das regras:</b> dúvida levantada sobre como acompanhar métricas, disponibilidade e resultado de validações de vínculo (pai, mãe, cônjuge) fora do CRIVO — respondido que está tudo registrado no Decision Engine [^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80719c15eb260d4d6146][^https://app.notion.com/p/42aed3be185b809680daea31effcf52a#42aed3be185b80feb1a5db491456c046]
- <b>Risco de mudança de direcionamento recorrente:</b> participantes da área de prevenção expressaram preocupação com instabilidade nas decisões arquiteturais ao longo do ano, gerando retrabalho [^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b803097bed41921cfc7fe][^https://app.notion.com/p/42aed3be185b81cf8e55f7b4304bb6e1#42aed3be185b805180d4f13f3ab5be27]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Oi Maria Bom dia, galera.
</line>

<line speaker="A">
Bom dia, estou com a audiência de rádio para ele.
</line>

<line speaker="B">
Oi?
</line>

<line speaker="A">
Não, agora sim.
</line>

<line speaker="B">
Ah, agora.
</line>

<line speaker="A">
Melhorou uma hora.
</line>

<line speaker="B">
Bom dia, gente.
</line>

<line speaker="A">
E aí, Matheus?
</line>

<line speaker="C">
Bom dia, Mapa.
</line>

<line speaker="B">
É a nossa equipe de...
</line>

<line speaker="C">
Bom dia, tudo bem?
</line>

<line speaker="B">
Bom dia a todos.
</line>

<line speaker="B">
Bom dia.
</line>

<line speaker="C">
Bom dia, Larick.
</line>

<line speaker="B">
E aí E aí E aí E aí E aí E aí, pessoal, bom dia.
</line>

<line speaker="C">
Acho que você está falando no mudo, Malverde.
</line>

<line speaker="D">
Eu estou falando com o meu filho.
</line>

<line speaker="A">
Boa coragem.
</line>

<line speaker="E">
Opa!
</line>

<line speaker="E">
Eu olhei e falei: "ou ele tá falando no mudo ou meu fone de ouvido já era".
</line>

<line speaker="F">
Já está de férias, Malva?
</line>

<line speaker="D">
Tá tendo um surto de sarna e aí não tô levando ele pro...
</line>

<line speaker="D">
Obrigado, Cristiano.
</line>

<line speaker="A">
Sério, faz antes que eu não veja o negócio do Dias Sarney.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="B">
Exatamente.
</line>

<line speaker="A">
Eu diria que...
</line>

<line speaker="A">
Não vou falar a idade, porque foi muito tempo.
</line>

<line speaker="D">
Eu acho que dá para começar, né?
</line>

<line speaker="D">
O Tapa Candela no canal, o pessoal vai entrando aí.
</line>

<line speaker="D">
É só...
</line>

<line speaker="D">
trazer aqui em pauta e revisar, acho que teve um papo segunda-feira e aí acabamos tendo uma decisão que acho que estava um pouco diferente do que a gente estava convergindo ali na thread.
</line>

<line speaker="D">
que é jogar e centralizar os provedores ali todos no CRIVM, E aí, acabado aqui...
</line>

<line speaker="D">
iria tirar uma integração que aqui a iFactory tem, e aí...
</line>

<line speaker="D">
ia criar mais uma dependência ali com...
</line>

<line speaker="D">
com o fluxo e ia reduzir um pouco a flexibilidade.
</line>

<line speaker="D">
Aí eu trouxe mais um papo aqui para a gente discutir e entender por que esse cenário de redução de flexibilidade, que a ideia era centralizar no InTrush, E aí troca de provedor ou qualquer coisa do tipo, centralizaria ali e ficaria um ponto único.
</line>

<line speaker="D">
de alteração.
</line>

<line speaker="G">
Eu não entendi a parte da redução de flexibilidade, essa ideia de ficar em trust.
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
E aí eu posso estar um pouco por fora aqui, mas a ideia hoje é a gente ter tudo centralizado na política. A gente já tem a validação de interesse.
</line>

<line speaker="G">
A gente já tem o OCR.
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
E a gente também teria validação de vínculo familiar através do Biro atual PH3A, que a gente pretende no curto e médio prazo.
</line>

<line speaker="G">
descontinuar e colocar outro e até outras contingências.
</line>

<line speaker="F">
Ô Betinho, mas é porque isso é o caso de uso de fraude, né? Que é de correndo roda política. A gente estava falando que a gente usa esses dados também sem precisar executar o CRIVO.
</line>

<line speaker="F">
Então, sempre que coloca tudo dentro da política, a gente tem que ter uma camada de... A gente só precisa de uma informação. Aí, aciona o CRIVA, tem que executar uma política ou criar uma política só para um dado, para depois a gente ter acesso.
</line>

<line speaker="F">
O ponto de divergência que ficou é por que a gente tem que fazer isso? Se realmente é um direcional de arquitetura, aí beleza, a gente vai ter que criar uma política só para um dado. Mas tem que ter esse caminho alternativo, já que a gente já estava usando o dado direto de trust, a gente não está se conectando com o fornecedor. A gente estava consumindo uma informação que já vem de trust. Acho que aqui a discussão é principalmente sobre modelo de arquitetura.
</line>

<line speaker="F">
e menos, tipo, só um caso de uso aplicado, são múltiplos casos de uso, né? Pra gente não só tentar centralizar numa via.
</line>

<line speaker="G">
É que essa consulta de trust é uma consulta de jeito que é até ligada, porque trust, se não me engano, não está chamando, e aí a gente pode, vocês estão chamando direto a P&A da P&A 3A, né? Vocês não batem numa política do CRIVL para consumir os dados da P&A 3A.
</line>

<line speaker="G">
Que essa consulta foi criada... Exato.
</line>

<line speaker="F">
É isso mesmo, exato.
</line>

<line speaker="G">
Foi criada lá em 2021 para a solução do antigo flex-residente.
</line>

<line speaker="G">
É um legado, não é algo que a gente está pensando para fazer as regras dentro do motor.
</line>

<line speaker="A">
Bom, prazer um pouquinho do que a gente está conversando em outro fórum, tá?
</line>

<line speaker="A">
O Edu me complementa aqui, o Edu também pode estar por dentro disso, tá?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Assim, consulta a dados externos tem sido um problema em diversas frentes que a gente tem necreditas.
</line>

<line speaker="A">
Muita gente só quer consultar os dados, isso está conectado no CRIVO, depende da política do CRIVO. A gente tem o cash que a gente não reaproveita entre, por exemplo, quem está no CRIVO ou quem está em consulta direta.
</line>

<line speaker="A">
Se a gente quiser usar um segundo motor de decisão também, por exemplo, um concorrente do CRIVO, a gente entra no mesmo problema, ou seja, eu não tenho cash compartilhado também, tá?
</line>

<line speaker="A">
e gera um certo acoplamento com uma ferramenta. Ou seja, tem um custo atrelado ao crivo que Só para usar o CRI, inclusive, como...
</line>

<line speaker="A">
como proxy para fornecedor, sabe? Que é o que a gente está fazendo aqui e em várias situações a gente acaba criando uma política só para virar proxy, né? de fornecedor, tá?
</line>

<line speaker="A">
Então assim, a gente está olhando para uma solução, não está fechada ainda, o Edu está fechando esse ponto, que é...
</line>

<line speaker="A">
A gente vai criar uma estrutura de data source aqui dentro para consultar fontes externas que vai centralizar, vai ser fonte de entrada tanto para o Crivo, quanto para outro bureau, quanto para outra ferramenta, quanto para quem só quer consultar dados com recurso de... de cash, a solução não está fechada ainda, tá? Então assim, hoje eu não consigo dizer para vocês: "Vamos por essa solução porque isso não está fechado ainda".
</line>

<line speaker="A">
O que eu recomendo nesse momento? Para mim, não faz sentido a gente plugar no Crivo, tá?
</line>

<line speaker="A">
Essa consulta de birô, diretamente, ou seja, eu vou reduzir a flexibilidade realmente, porque eu vou depender de uma política, fora o custo atrelado ao processo de...
</line>

<line speaker="A">
De consulta da CRI a gente se...
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Assim, minha recomendação é, gente, Segue a integração diretamente via...
</line>

<line speaker="A">
Via...
</line>

<line speaker="A">
direto à consulta sem passar por arquivo, tá?
</line>

<line speaker="A">
Porque em Q1 a gente deve trazer uma solução de...
</line>

<line speaker="A">
Para a gente começar a centralizar os data source, um ponto único também, né, para a gente Ter isso um pouco mais organizado. Hoje eu não vou dizer assim, vai todo mundo para a CRIVO porque não é ali que a gente quer.
</line>

<line speaker="A">
O CRIVU deveria rodar política apenas, né?
</line>

<line speaker="A">
Eu...
</line>

<line speaker="A">
Em consulta só a dados, a gente deveria estar um pouco mais abstrato.
</line>

<line speaker="A">
Valeu, cumprimentado.
</line>

<line speaker="H">
Só complementando, o CRIVO não é uma ferramenta para consulta de dados externos.
</line>

<line speaker="H">
O objetivo principal do CRIVO é executar regras de negócio e decisão A gente sempre usou uma ferramenta também para constar dados externos por uma facilidade, uma comodidade, porque já tinha os drivers ali dentro.
</line>

<line speaker="H">
E também porque a gente nunca trouxe uma necessidade de...
</line>

<line speaker="H">
talvez tomarem decisões ou construir fluxos por fora do crivo.
</line>

<line speaker="H">
O que está acontecendo já agora em Quequastro, a gente tem um motor de regras interno que a gente vai utilizar em projetos no contexto de negociação e collections e cobrança.
</line>

<line speaker="H">
E a gente também está estudando outras ferramentas de motores que podem passar a ser uma alternativa ao crivo. Então...
</line>

<line speaker="H">
O que a Creditas enxerga é que a gente...
</line>

<line speaker="H">
possa ter várias opções de ferramentas para tomada de decisão e não fique atrelado a um único player.
</line>

<line speaker="H">
Inclusive essas soluções de agente de ar que o time de iFactory está construindo a gente poderia considerar que também seria mais uma opção.
</line>

<line speaker="H">
E aí eu concordo que do jeito que a gente está hoje, a gente tem um problema grande de dados, né?
</line>

<line speaker="H">
Tudo que o Crivo...
</line>

<line speaker="H">
Usa.
</line>

<line speaker="H">
Ele consegue ter um cache internamente. O CRIU hoje não consegue disponibilizar todos os dados que ele consulta no fornecedor de uma forma simples para que seja reutilizado por algum outro lugar. Então, realmente, hoje tudo que a gente está construindo que não passa no Crivo, a gente está meio que duplicando consulta, duplicando esforço e tudo mais. Só que continuar deixando tudo dentro do Crivo, talvez vai um pouco fora desse caminho que a gente quer de ter um pouco mais de flexibilidade, não ficar tão dependente de um único player.
</line>

<line speaker="H">
O time de risco, risco de crédito, que hoje é quem cuida da integração com o Crivo, inclusive, tem reservado para que um um tempo para evoluir e prover uma solução de compartilhamento de dados.
</line>

<line speaker="H">
O que isso significa? Se a gente tiver uma integração com a PH3A de forma direta, Isso poderia ser consumido pelo crime ou Ou se o crime acessasse um dado lá direto, ele poderia retornar para a gente...
</line>

<line speaker="H">
ficar disponível e ser acessado também internamente. Ou seja, a gente precisa ter uma solução que independente de onde o dado é coletado, a gente consiga reaproveitar depois. É...
</line>

<line speaker="H">
E, inclusive, se a gente continuar evoluindo e construindo integrações diretas com os players, isso traz para a gente uma flexibilidade para ser menos dependente do crivo em alguns cenários. Porque eu acho que uma das dificuldades hoje que a gente teria em deixar de usar o crivo em alguns contextos E aqui eu falo alguns contextos, tá? A gente não está dizendo que a gente em pouco tempo, nem no médio prazo, vai deixar de usar o CRIVIL.
</line>

<line speaker="H">
Estou dizendo casos mais isolados. Se a gente continuar evoluindo as integrações com parceiros, a gente...
</line>

<line speaker="H">
reduz a maior dificuldade que teria...
</line>

<line speaker="H">
ao deixar de usar o CRIVO, que é justamente o que ele disponibiliza ali dos drivers, das integrações, né?
</line>

<line speaker="H">
Então eu também vejo com bons olhos a gente ter uma opção de ir na PH3A, conseguir fazer uma integração sem passar por uma política.
</line>

<line speaker="H">
Porque se amanhã a gente quiser fazer alguma coisa diferente, a gente tem isso.
</line>

<line speaker="H">
Então no resumo é se a gente for por esse caminho de fato a gente vai pagar um preço no curto prazo de ter uma consulta em mais de um lugar talvez não ter um cash apropriado Mas a gente...
</line>

<line speaker="H">
Está querendo resolver esse problema logo em seguida para...
</line>

<line speaker="H">
Deixar de ter essas consultas duplicadas.
</line>

<line speaker="G">
E é isso.
</line>

<line speaker="G">
Eu discordo um pouco, Aurélio, em relação ao custo adicional, porque hoje no contrato com a Transúneo a gente tem o gap ali que a gente consegue reaproveitar a consulta dentro de determinado tempo, então acredito que custo de operação de clima a gente não teria adicional, tá?
</line>

<line speaker="G">
Existe também, eu acho que a Acreditas não chegou a, a gente não chegou a desenvolver essas outras Com essas outras APs da TransUnion, existem APs próprias para a gente recuperar só as variáveis de driver.
</line>

<line speaker="G">
Não lembre a gente ter construído isso aqui do nosso lado. Você passa logo o código de operação, ele retorna só as variáveis do driver. Tem diversos tipos de retorno. Retorna só os resultados de critério, variáveis de driver, variáveis de política, enfim. Tem essas funcionalidades. Em 2026 chega a ser um pouco engraçado, a gente está...
</line>

<line speaker="G">
Falando que o Clívio não é coletor de dados, pensando que lá em 2020, acredito, eu utilizava ele como coletor de dados apenas, porque ele não era bom o suficiente para um motor de regras. Até então, pra mim ele funciona muito bem como motor de decisão, de regras e coletor de dados também. Eu vou além, eu acho que o principal diferencial hoje da TransUnion que difere dos outros players é a rapidez em desenvolver drivers.
</line>

<line speaker="G">
A gente manda ali, pelo menos a experiência que eu tenho, particular, de desenvolvimento de driver, a gente manda pra eles, duas semanas depois tá pronto e a gente consegue progresso na política. É...
</line>

<line speaker="G">
Mas se a gente entende como creditas que ele não é um coletor de dados, aí eu acho que talvez deveria até chamar um time de motores, até compartilhar essa decisão depois também com crédito.
</line>

<line speaker="G">
Mas é isso, eu entendo que Ainda entendo que o melhor caminho seria por lá, para que a gente conseguisse todos esses benefícios para neutralizar regras do nosso lado, ou se precisasse fazer um ajuste de regra fina.
</line>

<line speaker="G">
entende que é mais fácil eu fazer lado que fica trouxe a justa isso Preciso trocar de Biro, não quero PH3 a mais, quero COD e Serasa. Enfim, já temos essas consultas desenvolvidas lá. Um Troisha ainda teria que desenvolver.
</line>

<line speaker="G">
e reaproveitamento de consulta. A gente já tem consultas tanto na política de PQ, crédito, política de contrato, que a gente consegue reutilizar dentro desse fluxo.
</line>

<line speaker="G">
Mas é isso, eu entendo, sei que tem um direcionamento que possivelmente a gente não vai continuar na TransUnion nos próximos anos, né, mas eu não sei o quanto que, como o Edu falou, eu não sei o quanto que isso está perto, né.
</line>

<line speaker="G">
Mas o direcionamento é esse, de a gente começar a tirar as consultas do CRI.
</line>

<line speaker="G">
Beleza.
</line>

<line speaker="G">
Vamos seguir essa linha.
</line>

<line speaker="G">
Eu acho que só precisa alinhar com o time de motores, tá? Tô sentindo falta aqui de alguém de motores.
</line>

<line speaker="G">
Se não quiser, vai ganhar com eles também.
</line>

<line speaker="I">
Eu vou até complementar o Vitinho, porque eu estou mais decente aqui em prevenção, né? O Vitinho tem mais experiência com essa parte de... Desde a época que o CRIBA entrou até onde a gente está hoje. E, assim, me preocupa bastante, pessoal, porque a gente veio discutindo o dano ao autoexpo, principalmente. A gente, uma hora, faz uma coisa, depois a gente faz outra. A gente gasta muito tempo, investe tempo ali, por exemplo, criando política apartada.
</line>

<line speaker="I">
Então, ali foi um pedido da Biu, foi um pedido do Titec, a gente criou várias políticas apartadas, foi uma trabalheira, assim, bem grande ali, ...autores, a gente tinha que se experimentar também, justamente para atender em componentes, que vocês tivessem essas respostas mais rápidas e tivessem as regras prontas para responder vocês também. E agora a gente está mudando a conversa, então ao invés de olhar para a política, a gente vai olhar para o resultado do fornecedor da política, que a política não precisa mais.
</line>

<line speaker="I">
Então me preocupa se vai bem o que a gente está tendo agora, afinal do ano a gente está voltando atrás de informações que a gente já tinha batido antes. E outro ponto é que, justamente em 2026 inteiro, eu falo aqui por mim e pelo Vitinho, ...focada aqui em criar regras dentro do CRIVO, justamente pela dificuldade que a gente tinha de ter elas parametrizadas em tecnologia e trust. Então, quando a gente olhava para a formalização ali dentro, por exemplo, uma regra de assente de garantidor, pô, passava por 40 pessoas, por comercial, por trust, voltava aí comercial, e a gente conseguiu trazer isso para a intrapolítica, teve que integrar CRIVO, teve que desenvolver driver, a gente teve um processo ali para criar as regras, e aí me preocupa a gente agora falar que talvez elas vão voltar, Para a parte de fora, não para fora de novo.
</line>

<line speaker="I">
Então, como que a gente faz esse acompanhamento, essa rastreabilidade da política também? Então, quando a gente fala de tirar das políticas, como que eu acompanho esse resultado? Por exemplo, a A Factory. Como que eu acompanho esse resultado em tempo real, em questão de disponibilidade, em questão de parentesco? Como que a gente vai construir, a gente vai participar dessa construção de regra? Então, uma mãe vai ser validada por onde? Qual que vai ser o retorno dessa validação da mãe, do pai, do irmão?
</line>

<line speaker="I">
Qual que é a contabilidade dessa validação? Vai ser por biro, vai ser por fonte online? Então, acho que a gente está voltando para a coisa que me preocupou um pouco, porque a gente está voltando para a definição do começo do ano, que a gente falou que não queria. E aí eu estou um pouco confusa com isso, sabe?
</line>

<line speaker="A">
Tá.
</line>

<line speaker="A">
Eu acho que a gente tem dois assuntos aqui, tá, Bruno? A gente não está falando que a gente está tirando o motor de regra do crivo e levando para fora. A gente está falando que...
</line>

<line speaker="A">
A gente não quer usar o CRIVU somente para coletar os dados.
</line>

<line speaker="A">
Eu sei, eu não estou tomando decisão. Eu estou criando uma política lá dentro, hoje. Eu não quero criar uma política de crédito crivo que somente vai pegar a P3D, pega os dados, sem nenhum tipo de tratamento e devolve para a gente. É isso que eu não quero.
</line>

<line speaker="A">
Eu não quero ter que fazer esse ponto. Eu não estou falando que as decisões vão voltar para código, as decisões vão voltar para...
</line>

<line speaker="A">
para fora aqui tá então são dois momentos diferentes tá é isso na minha opinião também não impacta motores não impacta outras coisas também tá porque no final do dia tá se a gente desenvolve um drive tá nosso interno acredita tá que consulta a PH3A, tá?
</line>

<line speaker="A">
Esse driver pode ser consultado por uma aplicação interna para coletar um dado E também pode ser usado pela CRI e FOA para coletar o dado, ou seja, os dois vão utilizar a mesma fonte de dados.
</line>

<line speaker="A">
A gente pode não precisar mais dos drivers de consulta de dados externos da CRIVO. Posso consultar isso diretamente num ponto único nosso, com a nossa própria camada de cash compartilhada entre os serviços aqui. Mas a gente não está tirando decisões do CRIVO. A decisão do CRIVO continua ali dentro do processo. Ou outra ferramenta similar ao CRIVO que a gente deve estar estudando, talvez no próximo, como fallback para a contingência também.
</line>

<line speaker="A">
Legenda por Sônia Ruberti até para não tirar essa dependência muito forte do CRIVO. Então, essa primeira etapa que a gente está querendo trazer, tirar essas condições de dados externos da CRIVO, Ela também corrobora com a nossa estratégia de tirar a dependência da crise.
</line>

<line speaker="A">
Ou seja, se eu coloco tudo em um teclivo, Quando aquele rocáil...
</line>

<line speaker="A">
Eu não tenho opção, eu não tenho alternativa.
</line>

<line speaker="A">
Sabe, eu não consigo contornar, não consigo distribuir isso para um segundo fornecedor. Eu não consigo dizer, olha, pós-originação vai usar um fornecedor de política e originação vai usar outro.
</line>

<line speaker="A">
É muito complicado porque cada um vai ter sua própria integração, não tem reaproveitamento de dados, então acaba gerando uma série de complicações para a gente. Então essa é uma primeira etapa para a gente tentar desvincular o CRIVO como coleta de dados, mas não de regra.
</line>

<line speaker="A">
a gente está bem alinhado aí nesse momento tá E...
</line>

<line speaker="A">
E aí?
</line>

<line speaker="A">
Então...
</line>

<line speaker="A">
Comentando com... discordando do Vitinho ali assim, né? No ponto, né? Duas semanas pra criar uma traje não é rápido, tá?
</line>

<line speaker="A">
Para mim, cara, toda vez que eu tenho que falar com aquele vizinho e ele fala que tem que duas semanas para alterar um parâmetro lá do retorno do API, eu vou fazer uma atualização, cara, eu tenho vontade de...
</line>

<line speaker="A">
Dá um estabelecimento no...
</line>

<line speaker="A">
No...
</line>

<line speaker="A">
nos consultores da CRIM que me falam isso.
</line>

<line speaker="G">
Eu estou falando, mas eu faço essa comparação, principalmente a outros players, eu acho que se internamente a gente estiver desenvolvendo uma integração de API aqui em uma semana, putz...
</line>

<line speaker="A">
E essa independência para mim é o que...
</line>

<line speaker="G">
bacana, mas principalmente comparando-se lá com o Parkurve da Serasa, Neotec da Trilha, FICO, enfim.
</line>

<line speaker="A">
Ah, é os outros que eu não sei, tá.
</line>

<line speaker="A">
Eu comparo só duas semanas para mim, o padrão de credito é muito alto.
</line>

<line speaker="I">
Gente, Maria, só posso responder uma coisa, que eu estou pensando, né?
</line>

<line speaker="I">
Essa questão de consultar, acho que até o Vitinho vai concordar comigo, para a gente, decisão de negócio mesmo, a gente sabe que tem algumas mudanças previstas para 2007 e tal, a minha preocupação é a gente criar duas fontes de decisão para usar a mesma coisa, só que de forma diferente.
</line>

<line speaker="I">
Por exemplo, se a factory vai decidir vínculo e a política está pronta para decidir vínculo, por que a gente vai ter dois lugares decidindo vínculo?
</line>

<line speaker="I">
É isso que eu fiquei confusa.
</line>

<line speaker="F">
Não, mas não é isso, Bruna. O ponto é que tem a PH3A, que tem a fonte de vínculos. Aí pode ter outro fornecedor, abacate, banano, o que for.
</line>

<line speaker="F">
alguém vai consultar.
</line>

<line speaker="F">
Aí a gente está falando que trust já tem essa conexão e trust conecta com o crivo.
</line>

<line speaker="F">
Se a gente só poder consultar via CRIVO, é ruim, porque são três camadas para acessar o mesmo dado. A gente também está consultando de trust. O ponto aqui é não ingerir um caminho de consumo. Então, o CRIVO hoje vai lá em trust, consome trust, puxa da PH3A, da fonte do fornecedor.
</line>

<line speaker="F">
O principal ponto que a gente estava falando aqui é não precisar ter que ser só um caminho único, porque daí você engessa e aí tem que, tipo, ter uma política sendo que a gente só precisa do dado. Assim como acontece ali no dia a dia também de vocês.
</line>

<line speaker="F">
O principal ponto é esse, é não colocar o caminho de ser só o Crivo para usar o dado, sendo que a gente está usando do mesmo lugar que o Crivo consome, que é do fornecedor que se integrou via Trust numa aplicação interna da Acreditas.
</line>

<line speaker="I">
Mas aí a gente me ajuda mesmo, porque eu estou com dúvida nessa parte. Você está falando de consumir o dado, mas você vai usar esse dado para quê? É isso que eu estou com dúvida. Por exemplo, você vai pegar aquele dado de que, por exemplo, Maria tem esse vínculo. Você vai usar ele para... Para confirmar o vínculo daquela conta.
</line>

<line speaker="F">
Daquela conta.
</line>

<line speaker="I">
Exato. A política também vai fazer isso. A gente vai ter dois lugares. Isso que eu estou um pouco confusa, de verdade.
</line>

<line speaker="F">
Não, se a política faz, beleza. O ponto é que quando é chamado o agente, eu preciso entender se aquele comprovante é de fulano ou de ciclano. Então, para entender se é de um grau de um parentesco.
</line>

<line speaker="I">
Você vai olhar para o comprovante em estrutura, para entender se tem algum grau de parentesco. E na hora do assédio, a gente pode, por exemplo, passar pela política para falar esse comprovante. veio de fulano, é do vínculo tal, a gente aceita, ou não?
</line>

<line speaker="F">
É que não precisa passar pela política porque já vem o resultado da consulta.
</line>

<line speaker="F">
Aí meio que eu tenho ali o comprovante é da Bruna e Osimura. A Bruna não é a pessoa que está pedindo crédito, mas ela tem o vínculo de cônjuge com a pessoa que está pedindo crédito. Como eu sei que tem esse vínculo, porque é o resultado, assim como sai lá no PDF, que sai um, dois, três, aí pai, mãe, tem os códigos, é a mesma coisa, só que no lugar da gente usar os códigos, a gente está usando aquela informação via API e fazendo essa correlação.
</line>

<line speaker="I">
Bom, e aí só mais uma dúvida, por exemplo, pra gente aqui que acompanha prevenção, a gente tem que acompanhar as métricas do mínimo detalhe. Onde eu consumiria essa informação de que a decisão foi tomada, que seguimos com aquele comprovante, que está em nome de uma mãe? Onde a gente conseguiria?
</line>

<line speaker="F">
Tudo está no banco de dados, tanto a entrada, quanto a saída, quanto o processamento. E tem 100% dos traces também em camadas de observabilidade.
</line>

<line speaker="A">
Bom, uma dúvida.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="F">
Já.
</line>

<line speaker="A">
A gente já integrou ali com o Decision Engine, já a parte de...
</line>

<line speaker="A">
Então está registrado o decisão, a gente as decisões, né?
</line>

<line speaker="F">
É...
</line>

<line speaker="F">
E ainda tem isso, eu estava tentando explicar, a gente tem a Biú chama Des, Des chama o agente.
</line>

<line speaker="A">
Até.
</line>

<line speaker="F">
E aí o agente devolve a resposta. E todo o tráfego das informações passa para o Decision Engine, que é a tribo de Financial Risk que está dentro ali, que o CRIVO está dentro, por exemplo, desse mesmo contexto.
</line>

<line speaker="F">
Então, 100% dos dados de rastreadibilidade estão sendo registrados.
</line>

<line speaker="I">
Tá, aí não, não senti, porque para mim agora ficou bem claro, são dois temas grandes de formas diferentes, de duas formas diferentes que a gente pode tratar, né? Isso, exato.
</line>

<line speaker="A">
Isso, de qualquer forma, se você precisar consultar o Judá, está tudo centralizado, o único serviço é a auditoria para você fazer.
</line>

<line speaker="B">
aqui dando...
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="A">
Não precisa acessar a auditoria da CRIVA aqui, a auditoria do AIA Factory é lá. É um local só e aí você sabe exatamente quem tomou a decisão, foi a CRIVA ou se foi um agente. Então, está centralizado.
</line>

<line speaker="J">
Muito bom.
</line>

<line speaker="J">
Ele...
</line>

<line speaker="J">
Aí eu não lembro muito bem o fluxo que o Magar me mostrou ontem, mas é depois, a gente vai resolver ali da parte do autosserviço e análise do consultor ali em formalização, né? Mas na prática, pessoal, só para ver se eu entendi, até anotei aqui e mandei para o Henrique também, Hoje, o Trush só tem integração com a PH3A. A ideia é que a gente mantenha essa integração enquanto ela funciona ali, enquanto a gente não descontinua essa aplicação.
</line>

<line speaker="J">
E se a gente for precisar de outra, COD, Zip Online, sei lá, Serasa, que eu anotei aqui também, que a gente pode tentar consultar alguma coisa de vínculo, a ideia é que Trush faça a integração, exponha as informações que os fornecedores devolvam, e aí vai ter os dois desafiantes. Vai ser o Crivo para tomar uma decisão, e a IA Factory também pode se beneficiar do resultado do fornecedor para poder incluir no fluxo de tomadas de decisão dentro da IA.
</line>

<line speaker="J">
É isso, né? Porque daí a gente já constrói uma primeira versão da entrega do comprovante de vínculo no Ops, Pensando em usar só a PH3A por enquanto, que é o que o Trush já tem integrado, no momento que a gente falar, a gente vai descontinuar daqui duas, três semanas a PH3A, ou o ideal é avisar antes, né? Que daí a gente tenta planejar para se integrar com outros fornecedores que podem fazer mais sentido para a gente testar e incluir nessa nova regra do CRIVO.
</line>

<line speaker="J">
O CRIVO só sendo o tomador de decisão de negócio ali, enquanto ele estiver funcionando para esse cenário, e o time de A também consegue se beneficiar, perfeito?
</line>

<line speaker="K">
Só uma palavrinha para ajustar, não são desafiantes, são soluções, são caminhos ali, soluções, são consumidores dessa informação. Então, o Crivo e políticas consomem a informação para a tomada de decisão e a iFactory consome a informação que eles precisam também para seguir com o fluxo a decisão pertinente a eles. Mas a princípio não é ideia de desafiante ou substituição, é só transtorno. sustentar essa integração e ser a fonte para N consumidores.
</line>

<line speaker="L">
Aí no caso, Aurélio... Opa, desculpe. Mas é bom que conecta nesse assunto. Aí no caso, Aurélio...
</line>

<line speaker="L">
Este seria um data source para esse tipo de...
</line>

<line speaker="L">
Dado aí.
</line>

<line speaker="B">
Como daria essa cultura com os caras?
</line>

<line speaker="A">
Como você não atende, Luís?
</line>

<line speaker="L">
Você falou que, se eu não me confundir...
</line>

<line speaker="L">
que no futuro, em vez dos drivers, teriam data sources internos.
</line>

<line speaker="L">
Aí no futuro o trust, como ele for necessidade, seria um data source para esse tipo de informação aí?
</line>

<line speaker="A">
E aí Não, a gente teria um serviço que se conectaria a todos os serviços, no caso fornecedores externos, E esse serviço faria o papel de proxy para qualquer fornecedor.
</line>

<line speaker="A">
Então o trust não teria mais conexão para coletar dados diretamente do fund store. Ele se conectaria diretamente a esse data source, que é o mesmo que estaria sendo usado em CRIV, o mesmo que estaria sendo usado em outras fontes também.
</line>

<line speaker="L">
E aí E aí E aí E aí Entendi.
</line>

<line speaker="A">
Então...
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Transparência e uso do data source também, não em uma conexão direta.
</line>

<line speaker="L">
De toda forma, seria interno, né? Então, manter internamente em trânsito facilita essa mudança no futuro, né?
</line>

<line speaker="A">
Sim.
</line>

<line speaker="A">
Mas tem que ser reescrita de qualquer jeito, né? Só que...
</line>

<line speaker="A">
independente do local, se eu me conectar diretamente, se eu me conectar via CRUST ou se eu me conectar via CRIVO, Qual é o nível de acoplamento e flexibilidade que eu quero dar nesse momento para o time seguir fazendo os testes?
</line>

<line speaker="L">
Só um último comentário.
</line>

<line speaker="L">
Eu até estava defendendo a outra opção de levar essa consulta para o Drive, porque no desenho atual, realmente parece que o drive está sendo usado para fazer a consulta. Ficar em tranche dessa consulta, só consulta e retorno, teria basicamente a responsabilidade do driver hoje. Só que como tem essa visão para o futuro, para ter essas mudanças, então realmente não faz mais sentido a gente ir aumentando a dependência lá, onde a gente vai no futuro.
</line>

<line speaker="L">
Descontinuar, mudar para...
</line>

<line speaker="L">
para ficar interno. Então, atualizando a minha sugestão aqui, eu sigo a recomendação do Aurélio.
</line>

<line speaker="L">
E a gente já ir alinhando essa nova arquitetura aí.
</line>

<line speaker="G">
Beleza, acho que estourou aqui já a agenda, então, nesse primeiro momento, a gente iria numa linha de duplicidade de consulta com a pega 3A, que hoje a gente já tem no CRIV e vai consultar por fora, mas... Está claro para todo mundo?
</line>

<line speaker="G">
Se mês que vem a gente quiser tirar a PH3A e colocar a COD ou a Serasa, vai ter que entrar no roadmap de trust, no backlog, concorrendo com as outras iniciativas que a gente tem ali, para fazer essa consulta externa. E o principal objetivo de ter essa consulta externa seria por conta da Factory, nesse primeiro momento aqui, desse case aqui, para vocês não terem que ficar chamando o CRIVO toda hora para fazer alguma validação. Seria isso, Maria?
</line>

<line speaker="G">
para você ter os dados ali para poder tomar decisão.
</line>

<line speaker="F">
Eu acho que se a gente for muito, se for pensamento simplista, sim, mas pensamento sistêmico, não, porque o principal ponto é a gente tem vários fornecedores. No passado, você ter um data collector universal, que é o CASA Transúneo, tudo bem, você vai ver vários sentidos, porque você não conseguia desenvolver. A gente fez integração com o ZAPEI, com o Infocar, com a Big Data, está fazendo em uma semana.
</line>

<line speaker="F">
Então, você não ter uma dependência Porque você consegue conectar direto, por exemplo, e você tem uma aplicação, acredita-se. O ponto não é, tipo, é você democratizar o acesso a esse dado. Eu posso ter acesso a esse dado e o cache existe. Não precisa cobrar dobrado, porque existem camadas nas aplicações que têm um cache próprio. Se eu vou lá na PH3A, lá em Trust e Bato, e eles já consumiram para o CPFX, eu posso, não necessariamente eu vou pagar de novo, porque se ele tiver uma camada de cache de resiliência aqui, nossa, de arquitetura...
</line>

<line speaker="F">
Agora, o ponto é que nem todo o cache deveria ser mantido, porque tem que ter um prazo, porque a pessoa pode perder o vínculo, ela pode ter deixado de ser cônjuge de alguém, ou então, enfim, o veículo pode ter tido uma multa X e hoje ele já não tem mais porque foi quitado. Então, tem dados que são cacheados ou não cacheados. Eu acho que é muito mais uma visão sistêmica, pensamento sistêmico, do que qualquer outra coisa, de não ter que criar uma solução única, sendo que outras pessoas podem acessar esse dado. Vou até um pouco mais.
</line>

<line speaker="F">
O time de collections, de portfólio, Precisando agora acessar os dados da Infocar.
</line>

<line speaker="F">
Tipo, eles teriam que acessar o Crivo para acessar o InfoCard e rodar uma política? Não, eles querem um dado bruto. Então, a gente tem o InfoCard Connector e Collector, que eu não sei qual é o dos dois, que dá para puxar e todo mundo acessa, porque o cache fica lá junto. E o Crivo também puxa de lá. Então, é muito mais sobre onde é a fonte e quem vai consumir pode ser diferente de pessoas. Beleza. Só para reagir rapidinho, uma hora.
</line>

<line speaker="G">
Aurélio, eu não sei se é você que está encabeçando, eu acho que vale... Eu acho que até invadi aqui a fronteira de motores. Acho que vale chamar uma conversa com ele só para a gente estar todo mundo alinhado. Se for esse mesmo a definição da empresa, beleza, vamos seguir isso para nós.
</line>

<line speaker="K">
mas acho que precisa estar alinhado com isso aí acho que vale puxar o Flávio ali, o André, enfim E só uma correção, a gente já está utilizando hoje, porque já estava exposto em trust e já está duplicado.
</line>

<line speaker="A">
Não, beleza.
</line>

<line speaker="K">
Mas está usando para qual processo? Eu não lembro de estar usando em algum processo de auto equity. Está usando hoje algumas semanas, né?
</line>

<line speaker="D">
Isso, é muito rápido mesmo aqui.
</line>

<line speaker="G">
Eu não estava sabendo, mas beleza.
</line>

<line speaker="D">
Mas é isso. E aí eu vou colocar lá no chat então e a gente vai com esse direcionamento.
</line>

<line speaker="D">
E aí os próximos passos, acho que o Aurélio já trouxe, né? Tipo, visão de Q1, a gente tenta tirar essa duplicidade, mas ir mais para o...
</line>

<line speaker="D">
flexibilidade, data source e aí tentar tirar esse desacoplamento dos provedores de dados externos a longo prazo.
</line>

<line speaker="G">
Eu puxo, posso puxar aqui mais gente, galera?
</line>

<line speaker="A">
Pode ser, inclui o Edu, o Edu que está aqui com a missão de você, tá?
</line>

<line speaker="G">
Ai, vai...
</line>

<line speaker="G">
Mas pode colocar você também.
</line>

<line speaker="A">
Vai, vai.
</line>

<line speaker="A">
E se pode me colocar a trinca?
</line>

<line speaker="G">
Tá bom.
</line>

<line speaker="G">
Fechou.
</line>

<line speaker="G">
Valeu, pessoal.
</line>

<line speaker="D">
Valeu, gente.
</line>

<line speaker="A">
Tchau, tchau.
</line>

<line speaker="L">
Valeu.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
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