---
title: Reunião de Alinhamento - Milestone 2 e 3 ‣
date: 2026-07-03
datetime_madrid: "2026-07-03 16:18"
datetime_brt: "2026-07-03 11:18"
source: notion-meeting-notes
notion_page_id: 392ed3be185b80648d15c4f40ae5e8f4
notion_url: "https://app.notion.com/p/392ed3be185b80648d15c4f40ae5e8f4"
series: Checkpoint Modernização
type: Alinhamento
language: PT
topics: [Data & CRM, Nova esteira, AutoEquity]
people: []
has_summary: true
has_transcript: true
transcript_words: 3754
raw: _raw/reunioes/2026-07-03_reuniao-de-alinhamento-milestone-2-e-3/notion-0ae5e8f4.md
raw_id: reu-2026-07-03-reuniao-de-alinhamento-milestone-2-e-3
---

# Reunião de Alinhamento - Milestone 2 e 3 ‣

## Resumo

### Tarefas
- [ ] Marcar Tega para validar pontos relacionados ao tabelão e listas
- [ ] Marina: finalizar validação dos Computed Traits do CDP e confirmar chegada na Braze com Max (prazo: fim da semana que vem)
- [ ] Vinicius: conversar sobre produto de dados faltante e itens pendentes
- [ ] Trazer no produto de dados o que faltou (prazo: segunda-feira)
- [ ] Rafa: definir dados de front-end a serem enviados para eventos de tela
- [ ] Produto de dados: finalizar entrega (prazo: 17 de setembro, com tentativa de antecipar para final da semana que vem)
- [ ] Tati: fechar experiência de top-up (prazo: semana que vem, expectativa dia 13)
- [ ] Marina: fazer relação do que tem vs. o que falta e dependências para configurações
- [ ] Verificar se todos os eventos estão mapeados e aprovados no Mixpanel/Segment - passar lista de eventos para Rafa
- [ ] Puxar reunião com time de dados para validar escopo completo do Milestone 3 e priorização
- [ ] Incluir Vini Gomes e Felipe nas conversas sobre transacional e relacional para decidir réguas com aumento de share
- [ ] Incluir responsável de top-up nas conversas sobre produto de dados
- [ ] Validar com Vini e Felipe se transacional fica sem alguns steps que não estão na LAP
### Progresso
- **CDP/MarTech**: Três Computed Traits foram criados e estão funcionando em staging e produção, aguardando confirmação de chegada na Braze
- **Mapeamento transacional**: finalizado, com réguas desenhadas e gatilhos definidos
- **Eventos e dashboards**: Novos eventos já estão chegando no Mixpanel; dashboards da jornada anterior serão descontinuados, equipe está criando novos dashboards
- **Arquitetura de dados**: Migração para nova arquitetura planejada até o final do ano
- **Top-up**: Duas frentes distintas identificadas - experiência de top-up (a ser fechada por Tati) e lista de top-up para campanhas de marketing (gerida pelo Tega)
- **Nova arquitetura**: Base de pré-análise substituirá tabelão e lista customizada, com consulta disponível no driver
### Bloqueios
- **Débitos veiculares**: Time não passou data de conclusão ainda
- **Eventos de tela do Segment**: Dani bloqueada aguardando definição do time de Projetec e B.U. sobre quais dados analisar; item pode ser movido para Q3 pois dados já estão disponíveis no Mixpanel
- **Evento de PQ antigo**: Correção necessária para enviar valor de rejeição (atualmente só envia aprovada)
- **Steps faltantes no transacional**: Alguns steps ficarão de fora por não estarem na LAP; precisa validar se isso é aceitável
- **Investimento em esteira atual**: Dúvida sobre continuar investindo em correções da esteira atual considerando migração para nova arquitetura em 6 meses; decisão de avaliar caso a caso, priorizando apenas o que será transportado para nova arquitetura
- **Configurações de CRM**: Dependem de todos os eventos, traços e produtos de dados estarem prontos; provavelmente vão para Milestone 3
- **Escopo Milestone 3**: Falta clareza sobre o que precisa estar rolando de transacional e relacional com aumento de componentes e volumetria

## Transcrição

A gente não sabe das tabelas que a gente manda por e-mail para a Brazil, né? Isso, exatamente. Exatamente. Isso é do tag, o tag é que gera, e aí atualiza lá para a gente. Foi grego aqui para mim, desculpa pessoal. Rodrigo, se você estiver entendendo, me ajuda, tá? É, mas aí... Eu tô... Eu acho que a gente não falou sobre isso ainda. Não, é sério. Você é outra coisa. Você é pedir uma outra coisa que é aquilo mesmo. Sim, mas são, de fato, dois momentos. Um é esse tabelão que é gerido lá pelo time de pricing, que é pra gerar lista customizada no Crivo, entre outras coisas.
Isso de fato precisa falar com o Teg ali também para ver se alguma coisa ficou de fora E aí tem os eventos que a gente tinha enviado antes A gente falou só com motores É, a gente criou a estratégia de matar o tabelão, mas aquele tabelão ia para mais algum lugar?
Essa é a minha dúvida e eu acho que era bom trazê-lo aqui né para esse fórum o próximo e eu cobrei ele essa semana de entrar tá gente Eu comprei ele na reunião de Fim e Risk e falei, ó, precisamos de você aqui. Tá. Ô, Rodrigo, tem algum canal que a gente tá falando disso? Acho que você puxou algum material de alguma coisa, né? Vamos marcar o Tega e, tipo, vou pedir pra ele validar se tem algum ponto do lado dele, então.
Pode ser. Tá bom, obrigada.
Bom vamos seguindo aqui então tem a Itátia com você mesmo na verdade só para a gente fechar essa questão dos débitos veiculares está para dia 13 mesmo. O time tem a expectativa de fechar esse item mesmo. Vamos passar só nos de dados, se quiser passar nos outros, não tá, é por isso. Eu tô olhando tudo que tá em andamento. Eles não passaram data pra gente ainda, tá?
é o que eu tô cobrando em alguma crede aqui então deixa eu filtrar aqui no sol que tá concluído já e olhar para o CDP A Marina está aqui também, a Matana, então dá para a gente colocar.
Boa beleza então a gente tem esses itens aqui. Desculpa gente eu tô meio zoado da garganta hoje. Marina tem esse ticket aqui que Martec abriu para CDP e a gente queria também um status nesse tipo. Deu certo ou não? Ele estava para se concluir dia 30. Bom, a gente fez os Computed Traits, eu coloquei em validação o que a gente fez. Funcionou em staging e em produção. A gente estava testando se estava funcionando porque a gente teve alguns problemas em produção.
O Max está de me confirmar se chegou na Braze certinho. mas os traços a gente criou, tá criado. Mara, então eu posso só levar aqueles trampos mesmo, posso fazer um produto com você com quatro colunas. Não, o que eu consegui fazer foram três Computer Streets, eram três que eu consegui fazer, era o...
a gente deixa eu pegar aqui o nosso controle o vinícius pode falar com você ele chegou a conversar com você Não, não tive a vontade. Ah, peraí.
Beleza, acho que a gente pode tratar isso, que daí eu trago esse que tiver de produto de dados. eu acho que a gente precisava de coisa que acabou ficando faltando aí tinha o topo de topap que de fato não ficam com você mas eu acho que tem mais coisa que ficou faltando quando a gente revisou
Mas aí era bom conversar, eu vou sair o Vini, tá? Porque ele precisa estar nesses assuntos. Sim, sim.
mas eu fiz isso eu tinha pedido para o Valar a gente conseguiu fazer teve um que a gente não conseguiu fazer mas eu acho que a gente não precisa dele mesmo E aí, mas a gente faz o check e aí segunda-feira eu passo para o time trazer isso no produto de dados, o que faltou.
Se puder postar uma thread para a gente ser mais rápido, beleza. Boa. Marina, você tem uma ideia de data que eu posso colocar aqui só para depois te mandar mensagem para ver se fechou?
Coloca na semana que vem, no fim da semana que vem a gente fecha isso. Tá bom, beleza.
Ai Dani eu não lembro se ontem a gente chegou a falar sobre esse tema aqui dos eventos de tela do segment só para a gente confirmar a data ou eu ia fazer uma piada porque esse evento de tela eu estou toda hora repetindo a mesma coisa sobre isso aqui que é.
não passaram para mim a lista, aguardando a definição do time de Projetec e B.U., quais são os dados que queremos analisar. É, pode até botar como bloque ali o status, eu tô bloqueada, e eu não sei se eu vou conseguir priorizar porque como já foi o fechamento do quarto, eu não vou ter a chance. Mas eles não conseguem consumir esses dados na saída, por que precisa disso? Eles estão consumindo no Mixpanel, tá lá.
É no Mixpanel isso. eles estão consumindo aí deixa eu perguntar rafa raul eu acho que isso é mais com vocês e com zé não é eu quero que vocês estavam se reunindo para Pra fazer.
E que ontem a gente teve uma conversa, a gente falou com a Dani, daí eu fiquei de ver os dados de fronte. do que que a gente quer mandar, porque eu falei que eu entendo 10% da conversa com o time de dados, eu não tinha entendido menos, porque eu nem tinha entendido que eu tinha que fazer isso, mas eu vou fazer.
Tamo junto, Rafa, eu também tenho dificuldade aqui, mas aí... Obrigada pelo feedback, meninas, vou melhorar a comunicação. Não, mas acho que não é nem isso, assim, é que é um mundo desconhecido mesmo. É, não é problema seu, é nosso. Mas aí, assim, Dani, você tá falando que não vai conseguir priorizar também e tal, é... Por enquanto, por enquanto tem priorização, mas não é bloqueio, né? Eu entendo que tem como ver pela Mixpanel hoje. É.
Então, é isso que eu queria entender com a Rafa aqui, assim, tipo, daria pra conviver sem isso, né? É porque eu não acho que vai ser mais preciso, tá, dentro da tabela, porque se a coleta estiver errada, vai estar errada no Mixpanel e vai estar errada na tabela também.
Só muda pra Q3 ou, Léo? É, foi um pouco do que a Rafa falou ontem também quanto a essa... a qualidade dos dados, né, que tipo, não dá pra tomar tanta decisão assim, tipo, a certividade não tá abaixo. Então, eu vou deixar pra o meu Sony 3... Eu tava conversando com o Lucas, e assim, eu tava vendo hoje de manhã, os dados estão próximos, eles estão...
tão melhores do que a gente pega o passado, mas é também porque a gente não tem influência do comercial, né? Então, o que a gente tá vendo de dado... É o que a galera tá trabalhando mesmo. Parece ser, tá mais próximo com o que o Zé vê. a experiência. Uma coisa que eu quero sugerir, a gente tem um tema, é que a nossa reunião com data é na quinta, é bem no feriado, né?
Mas seria legal, Tati, a gente puxar uma reunião para olhar o escopo inteiro do terceiro Milestone ali com essa galera de dados e validar direitinho o que a gente tem para o escopo Milestone 3. E o que que conseguiu ser priorizado, o que não tá priorizado e também o que ainda é nebuloso pra gente descobrir o que precisa fazer, o que precisa fazer pra destravar. E a gente já fecha esse escopo do terceiro milestone, pra não acontecer igual a esse milestone.
Então, a hora é agora, as meninas estão aqui, não sei se tem mais gente faltando, mas... pode puxar aqui da gente a pé com elas bom então fechar esse depois a gente olha para o terceiro que a gente tem desculpa e até ver se está faltando alguma coisa não fechou aí Marina os três os três últimos
Eu não sei se os três vão ficar com você mas são relacionados a Marteck, CRM e CDP. Isso, peraí a gente tá faltando alguma coisa, tinha mais um que tava... nessa planilha para mim tem um tem o meu aí que tá faltando é o produto de dados que eu que a marina tava falando mas eu acho que a gente jogou para q3 é
É que a gente queria até validar com vocês se é ok Q3 ou se é tipo, não, não, tem que ser... Eu atualizei mais um outro hoje. Você lembra qualquer que aí eu eu tô filtrado aqui. Só CRM, o CRM também. CRM. Ih, não tá aparecendo. Ah, será que tá no Milestone? Tá sem Milestone, será?
Deve estar no... não sei, deixa eu ver. Se você conseguir, é show, né?
Não, era 2, era My Stone 2, era só CRM Não tem só CRM aqui não Gente, eu tô com a poeira aberta aqui E tá aparecendo pra mim. Deixa eu dar um F5 aqui, peraí.
Estranho, né? Não, realmente não tá aparecendo não. Ah, será que é o status? Ele tá em? Tem um tem um filtro lá também na coluna A.
Ah, é o fruto do Milestone, foi o Milestone 2. Ah, porque eu concluí. Ah, ele está como concluído. É que aí concluiu tem vários itens, né? Entendi, mas aí o mapeamento transacional a gente finalizou. é porque já da régua já foi desenhada então a gente tem os gatilhos que a gente precisa tem tem algumas coisas que a gente tá alterar nos eventos aí o Renan já tinha comentado que hoje
ele subiu o valor, aí ficaria faltando só a questão do traço de top-up que vocês vão fazer quando for a inclusão do top-up E tem também uma um ajuste que ficou lá para o malvar porque como a gente não tem ainda a pequena lápis a gente para fazer o transacional a gente precisa
mandar o valor de rejeição no evento de PQ antigo que hoje ele deu um pau no fim do ano na virada do ano e ele só tá mandando aprovada não tá mandando rejeitado então eu tinha solicitado essa correção para ele, e aí eu acredito que alguns steps vão ficar de fora do translacional e aí precisava validar com, porque não estão nem da LAP, aí teria que validar com o Vini, com o Felipe se o translacional fica sem esses steps mesmo.
se eles foram atrás dos responsáveis para ver o que que acontece e aí eu é o trânsito as relacionais nacionais na vez elas também estão para o escopo do mais um três né As relacionais estavam no 2, mas a gente acabou, eu estava conversando com a Tati, acabou ficando para o 3 mesmo. Então acho que esse item também dessa configuração, pensando no tempo que tem desenvolvimento aqui, que vocês colocaram estimado 30 dias após a data de início.
Acho que também vai ficar para o 3, né? Cara, provavelmente, porque para a gente fazer essas configurações eu preciso de todos os eventos, todos os traços, todos os produtos de dados, tudo pronto para fazer essa parte. Depois, Marina, se a gente conseguir fazer uma relação do que a gente tem contra o que a gente não tem e de quem a gente depende, porque aí a gente consegue ir vendo o que falta ainda para a gente andar.
E aí tem mais esses dois itens também, acredito que vão ficar para o... É, esses eu não sei, na verdade, porque aqui é mais listado... Dá para adiantar, tá? Eu não consigo absorver, mas isso dá para adiantar. Mas a gente estava falando ontem, isso aí não vai precisar, porque...
porque a gente não precisa ajustar isso aqui os dashboards da mixpanel né que você colocou é o pessoal eu tava falando com a Rafa ontem eles têm os dashboards da jornada anterior e eles estão criando os novos, eles não vão reajustar os anteriores, sabe? Então eles meio que em algum momento vão morrer os antigos.
Porque as duas jornadas continuam acontecendo ao mesmo tempo, elas não vão ser olhadas fumadas. Exato, exato. Então isso cai e aí os novos eventos a Rafa já está olhando os dados na... A gente tem que aprovar os eventos, não se todos foram aprovados, eles não entram por default, a gente tem que colocar no map e aprovar.
Ah, então acho que tem que dar uma olhada lá, porque já tá chegando tudo dentro do Mixpanel. Só se alguém foi lá e adicionou no mapping e aprovou. Não foi eu. E aí já tá pronto. É, talvez o Fabrício tenha feito, não sei, a gente pode perguntar, mas assim, tem que fazer isso no caso, tem que adicionar no mapping dentro da segment e desbloquear dentro do admin do Mixpanel.
Então basicamente é listar os dashboards da experiência antiga e adicionar essas novos eventos para eles estarem mapeados também, né? Exato. Se ainda precisa criar dashboard já é mais fácil, a gente pode matar esse item do dashboard, é só verificar se todos os eventos estão chegando lá.
Se você conseguir confirmar para mim, a gente já depois fecha esses pontos, beleza? A gente tem uma lista de todos os eventos, como eles ficaram no final? Tem.
se puderem me passar aí eu verifico eu te passo uma boa obrigado Rafa aí eu acho que a gente já pode tá de olhar para o meu sonho 3 aqui justamente para as áreas de dados aqui né olha só para falar uma coisa que a gente tá dando ali dos destes a gente vai migrar todo mundo para a nova arquitetura até o final do ano. Então a gente sabe que em algum momento os eventos que a gente ficou olhando na esteira atual, a gente não vai mais olhar esses eventos. A gente tem N questões.
Com a esteira atual, né, Marina? Que a gente sabe todas as questões do MixPanel. Aí eu só não sei se a gente vai... Como a gente sabe que a gente vai? migrar toda a esteira, se a gente ainda continua investindo em arrumar a esteira atual. A gente ainda tem seis meses, enfim, isso é uma decisão que a gente precisa...
Eu acho que tem coisas que precisam ser arrumadas, principalmente o que mexe com o perfil de usuário, porque senão a gente suja a nossa base de perfis, tem algumas coisas que valem a pena. Mas realmente, assim, não vale ficar investindo muito tempo em consertar coisa antiga. É que tem algumas coisas, por exemplo, componente de PQ, e a gente não sabe quando que ele vai entrar. Então, aqui pra marketing eu preciso consertar o antigo porque é uma coisa muito importante aqui pra gente.
Então a gente vai avaliando caso a caso. Mas assim, Rafa, tem problemas no Mixpanel que vão acontecer na esfera nova também, tá? Que a gente precisa investigar. Tá, entendi. Adeus. Minha regra de ouro seria... só se isso for uma implementação que vai para a nova arquitetura também a gente não deveria investir em nada que não vai ficar para
que não vai ser transportado, que não vai ficar perene depois, não vai ser definitivo. Então se falar assim, ah não, vamos fazer uma melhoria, mas isso já tá resolvido, não dá esteira nova. Vamos avaliar se vale fazer essa melhoria, mas ah, vamos fazer uma melhoria e isso também vai se aplicar na esteira nova, aí acho que já tem outra, tem mais força.
Não combinando.
Ai gente só uma dúvida, o Myosone 3 ele aumenta o número de componentes, ele aumenta o share, o que que muda do Myosone 2 para o 3? Ambas as coisas. A gente vai ter mais componentes e vamos ter naturalmente no Q3 aqui um aumento de volumetria também, tá?
E aí a gente só precisa ter aqui na conversa também alguém sair só para entender se com esse aumento de chefe precisa ter mais alguma coisa de transacional porque isso não tá claro para mim assim tipo dessa parte deles de o que que exatamente dentro desses milestones precisa estar rolando de transacional e relacional. Marina quem a gente pode puxar de CRM?
é o vini gomes e o felipe beleza vou deixar aqui
E aí precisa falar claramente para eles, ó, vai ter um chertal para eles decidirem dessas regras. Porque aí se a gente tem algumas coisas, outras a gente não tem, então é entender o que que dá para... em cada milestone a gente subir de régua.
Boa, beleza. Vocês querem, tem mais um ponto que vocês querem puxar sobre isso? Posso seguir? O produto de dados ficou pronto, Dani? Então, é isso que eu queria ver. Eu tava procurando ele em Milestone 3, que é o que a gente tava conversando aqui, mas ele tá no 2 aqui, tá como concluído.
Não, vai ser o próximo ano, 17 de setembro, gente. Que concluído. A não ser que a gente se emocione ao tempo. Ainda não está concluído, Marina. Até porque eu vou ter que incluir os que você acabou de passar. Então, ele não está concluído e talvez seja impactado.
Graças a sua preocupação, a gente tirado tudo concluído, sendo que a gente tem coisa ainda para fazer. Não, não. Mas eu vou fazer um produto de dados, como a gente apresentou para o pessoal a estrutura de dados ontem, eu vou fazer um puxadinho para ele, vou fazer um produto só para ele, para depois eu provavelmente...
reapontar ele, só o produto mesmo, só os campos bem simples, os campos que vocês estão utilizando aqui. A gente até reajustou lá, porque a gente vai ter uma arquitetura toda de dados que foi apresentada ontem, depois até posso te mostrar, Marília. A gente tem toda uma arquitetura de dados para AutoEquity bem estruturada, então como esse produto vai sujar meio que o ambiente, a gente só vai entregar para esse caso e ninguém pode usá-lo.
só se arre. Combinado. Boa, perfeito. E a gente segue com essa data do dia 17 mesmo? Então, Dani, pode manter? Só pode ter algum impacto se a Maria não pedir muitos campos ali, mas eu acredito que não tem nem como ser muitos campos, então acredito que sim, dia 17.
A gente vai trabalhar, na verdade, para... Tentando antecipar para ser até o final da semana que vem, mas se der um problema, a gente entrega dia 17 E eu acho que a gente vai ter que incluir a linha da questão de top-up só para o produto de tapapu porque é um outro responsável e aí precisa incluir ele aqui nas conversas para a gente entender como vai ser feito
E aí Topap e Milestone, dois ou três, gente? Topap. É dois, mas é atrasado, entendeu? Dá pra fechar dia 13 ali. eu espero fechar durante a semana que vem tá mas a confusão há confusões existe experiência de top-up a gente tem que dar nomes novos tá gente se você gostar gera muito problema
Existe a experiência de Topap, que é o que a Tati vai fechar na semana que vem. E existe a lista de Topap, que são pessoas elegíveis que vão receber campanha de marketing. Um é as pessoas que passam, é, que vão receber a campanha de merch. A lista de Topap é contida do Tega, ele já consegue fazer os ajustes lá pelas...
pelas tabelas que eles estão, mas é outra coisa. A gente está olhando para os dois para entrar junto, porque as duas experiências vão ter que conviver juntas, então se a gente não faz o ajuste... a gente pode acabar impactando, tá? E aí, eu não sei se passou por tudo, mas o meu lasco tá aqui, então dá pra gente passar também na parte...
Só adiciono a linha de atualização das tabelas de listas de top-up aí, porque senão a gente vai esquecer desse ponto de novo. Eu acho que já tem aí, não sei se é outra coisa, mas eu coloquei aí em relação ao Tega tem aí, só que eu acho que tá no nome de motores, eu coloquei.
Deixa eu limpar e mostrar os motores. Motores no Myerson 3 tem só esse e tem aqui. Não, no Myerson 2. Ah, no Myerson 2. Tchau!
Isto é uma outra simbase de coisa, peraí, mas acho que ele não tá filtrado, né? É isso aí.
Ah, deixa eu ver. Ah, tem os destapos. Política, contratos, verbos, ajuste política topal para o atual, é essa aí.
Esse aqui é o que? Eu tô na liberdade de colocar, tá? No lasco, desculpa. É, aí no lasco desse item, a gente ficou na dúvida se tem alguma coisa que não pega também, entendeu? Porque a gente tava olhando só com você. E aí a gente não sabe se tem que fazer alguma coisa do lado do Tegra.
Entendo que não, teria somente se ele fosse ter que alterar a lista, né? Mas como a gente participou de um papo ontem, e aparentemente a gente tem essas informações diretamente do driver, então basicamente vai ser um output para apoiar a discriminação de jornada, tá, Tati?
não vai pegar mais regras de política em si, tá? É, e é isso só pra complementar aqui, aquele aquele fluxo que a gente falou que derruba o antigo do tabelão, lista customizada e tudo mais. tudo estará na base de pré-análise, que vai ser consumida lá no novo driver.
Então, alterar, só pra eu entender pra ele. Então, mesmo na arquitetura antiga, a gente consumir também do driver.
A campanha tá toda dentro da base de pré-análise. Todo mundo que é vendido a top-up vai estar dentro dessa base e aí a consulta tá disponível no drive. Tá bom, aí a gente teria que alterar toda a jornada, desculpa, todo o processo da arquitetura antiga né, pra consumir também do driver e parar de utilizar a lista.
E aí a gente mata dois problemas, um era o tabelão e os dois trabalhos que precisavam ser feitos, que eram manuais, e para análise você tem a marcação de quem está no arranjo de CCB mãe e quem não está. Aí você já consegue direcionar o futuro também.
