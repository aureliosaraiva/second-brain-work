---
title: "MR-Programs: Architecture Modernization ‣"
date: 2026-11-27
datetime_madrid: "2026-11-27 15:02"
datetime_brt: "2026-11-27 11:02"
source: notion-meeting-notes
notion_page_id: 425ed3be185b81fab094dcd6296d9448
notion_url: "https://app.notion.com/p/425ed3be185b81fab094dcd6296d9448"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 9085
raw: _raw/reunioes/2026-11-27_mr-programs-architecture-modernization/notion-296d9448.md
raw_id: reu-2026-11-27-mr-programs-architecture-modernization
---

# MR-Programs: Architecture Modernization ‣

## Resumo

### Tarefas

- [ ] Marcar reunião na próxima semana com time de engenharia para mapear componentes estruturais não definidos de Home Equity (composição de renda familiar, gestão de portfólio/assets, etc.)
- [ ] Entregar feature de <b>edição de perfil</b> no portal de operações de Auto Equity (previsto para início da semana seguinte)
- [ ] Resolver expiração do boleto do <b>IK Externo</b> (já no backlog do time)
- [ ] Habilitar <b>agentes de IA de back office</b> na esteira de Auto Equity (comprovante de residência como primeiro caso, meados de dezembro)
- [ ] Iniciar <b>teste controlado de B2B</b> com volume mínimo a partir da semana seguinte
- [ ] Incluir <b>Garantidor e B2B</b> na esteira nova a partir de \~15 de dezembro
- [ ] Treinamentos intensos do time de Seguros no portal de operações a partir da semana seguinte
- [ ] Investigar com Michelle e time de negócios a causa raiz da <b>queda de 70% na taxa de atendimento</b> em Seguros
- [ ] Entregar iniciativas de conversão venda bruta → emissão em Seguros (parceria com BP, maioria até início de dezembro)
- [ ] Concluir <b>migração das apólices</b> de Seguros para a nova esteira (75% concluído, prazo: hoje/segunda-feira)
- [ ] Migrar histórico de 5 anos de leads e apólices de Seguros até final de dezembro
- [ ] Entregar primeiro case de <b>negociação no Auto Equity</b> (extensão de prazo com redução de parcela) até final de dezembro
- [ ] Discutir no <b>comitê de engenharia</b> da semana seguinte o trade-off entre componentes de plataforma vs. agentes de IA de back office para resolver temas de formalização

---

### Progresso

<b>KPIs Gerais</b>

- Share da nova arquitetura congelado em \~5% para todos os produtos (foco atual é conversão, não rollout)
- Auto Equity: de 1,7% no Q3 → <b>7,6%</b> de contratos end-to-end na nova arquitetura
- Seguros: dobrou em relação ao Q3
- Home Equity: em <b>pausa</b>, recalculando rota — trabalho será mais fundacional
- Consignado: desprioritizado temporariamente; retomada prevista

<b>Auto Equity</b>

- 440 contratos processados em novembro (meta: 500 até fim do mês; outubro teve 179)
- Perfis elegíveis na nova esteira: Ouro/Não Isentos, IK Externo e Top-up
- Conversão nova esteira (mesmos perfis): <b>9,5%</b> vs. 8,9% da esteira legada — aparentemente melhor, mas efeito mix (mais top-up) infla o número; linha a linha ainda abaixo
- Top-up: conversão de 29,2% (nova) vs. 33,6% (atual) — problemas de outubro resolvidos, números melhorando
- Ouro: impacto de documentoscopia semana passada (\~10 contratos enviados ao fallback); já corrigido
- IK Externo: problema identificado (expiração de boleto com prazo curto); correção no backlog
- Treinamentos com times de crédito, formalização e comercial realizados nesta semana
- Plano de rollout: aumentar Ouro/Top-up para <b>30% até metade de dezembro</b>, condicionado à conversão
- Agente de sales já entrou em produção para renda e residência

<b>Seguros</b>

- Meta novembro: <b>60 apólices</b> na nova arquitetura (outubro: 57); share estável em 5%
- Conversão end-to-end nova arquitetura: <b>1,80%</b> (nov. parcial) vs. 3,99% da legada sem OGM direto
- Projeção dezembro para nova arquitetura: <b>\~3,80%</b> (ainda abaixo dos 5–8% da legada)
- Edição de perfil: <b>entregue 100%</b> na semana passada — consultor já consegue editar veículo, usuário e customização de ofertas
- Workaround disponível para criação de lead manual (via jornada online)
- 2º consultor adicionado ao portal de operações (início nesta semana)

<b>LAS / Plataforma de Funding</b>

- Todos os fundos tombados com Canastra; foco agora em criar Alto 13 com Polígono
- Gestão de portfólio: top-up de Auto Equity em acompanhamento; primeiro case de negociação (extensão de prazo) a ser entregue até fim de dezembro
- Decision Hub: evoluindo com motor interno, primeiras entregas de políticas de elegibilidade
- LAS abrange SCD para funding/servicing em todos os bancarizadores

---

### Bloqueios

- <b>Taxa de atendimento em Seguros \~70% menor</b> que na esteira legada: múltiplas entregas já realizadas (roteamento, cadência, recebimento de mensagem resolvido), mas número não sobe — causa raiz ainda não identificada; hipótese de diferença no conteúdo/engajamento das mensagens SMS levantada
- <b>Componentes estruturais não definidos em Home Equity</b>: composição de renda familiar, gestão de portfólio/assets com gaps — arquitetura sendo construída sem esses componentes isolados; reunião específica necessária
- <b>Trade-off plataforma vs. agentes de IA</b> para resolver mesa de formalização em Auto Equity — decisão pendente para o comitê de engenharia
- <b>Coordenação com B1</b> com Lucas ausente: alinhamento de que Fábio está cobrindo e acompanhando de perto
- Baixo engajamento de leads em Seguros (segundo Michelle): "alguma coisa acontece no disparo que os leads não encaixam" — investigação necessária

## Transcrição

<line speaker="A">
É o mesmo que acontece na vida real, não? O arquiteto, o construtor, as casas, não? Sempre estão criticando um ao outro, não?
</line>

<line speaker="B">
A diferença é que em engenharia de software, ao contrário da engenharia civil, o terreno muda o tempo todo, né?
</line>

<line speaker="A">
É o quê?
</line>

<line speaker="B">
Ao contrário da engenharia civil, na engenharia de software, o terreno muda o tempo todo. Ah, sim, sim. As engenharia civil está mudando agora também.
</line>

<line speaker="A">
Estão começando a fazer cada vez mais... Aqui na Espanha temos um problema de falta de vivenda enorme, falta um...
</line>

<line speaker="A">
Precisamos construir um milhão de vivendas, né? Respeito à demanda hoje. Então esse tipo de construção modular que você já coloca diretamente, precisam muito menos operários, etc., vai virar bem importante.
</line>

<line speaker="C">
Sim, inclusive, Ricardo, tem aqui em Roçafa, né?
</line>

<line speaker="C">
Subiram um prédio, praticamente, em...
</line>

<line speaker="C">
Seis meses de seis andares inteiro e ficou pronto De vivendas.
</line>

<line speaker="A">
Você se enalte.
</line>

<line speaker="C">
Assim, em seis meses, assim, subo encaixando, encaixo o negócio na outra, aí vem umas placas, coloca na frente, um monte de draviola ali assim no meio, e em seis meses estava pronto.
</line>

<line speaker="A">
Sim, ganha muita velocidade, mas sobretudo ganha muita menos necessidade de mão de obra, que é o problema que tem hoje, que não tem pessoas que querem trabalhar na construção.
</line>

<line speaker="D">
E agora com os robôs humanoides que estão já sendo testados, Isso aí é a ideia. Vai ficar mais rápido ainda.
</line>

<line speaker="C">
Eu não sei se vocês viram, mas...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Esqueci o nome do CEO da...
</line>

<line speaker="C">
Da Amazon, esqueci o nome dele.
</line>

<line speaker="D">
Jaf, beijos.
</line>

<line speaker="A">
E aí E aí Todo mundo está aqui.
</line>

<line speaker="C">
Mas ele estava abrindo uma nova empresa de startup que era como levar IA para o mundo físico, para a construção de fábricas automatizadas com IA e robótica, construir uma planta de uma fábrica instantaneamente, muito rápido.
</line>

<line speaker="C">
Então...
</line>

<line speaker="A">
Mas, como sempre, Elon está mais avançado que eu. Mesmo que não é passo.
</line>

<line speaker="A">
Os robôs humanoides de Tesla, ou Optimus, são os melhores.
</line>

<line speaker="D">
Tem uma outra também, chama Figure.
</line>

<line speaker="A">
Figure também. Os Estados Unidos, Optimus de Tesla e Figure. As lojas, os chineses também tem. Sim. CapTronic, tem várias aí. Hum...
</line>

<line speaker="A">
Bom, vamos...
</line>

<line speaker="B">
Então, vamos dar início aqui ao nosso manteiga de modernização de arquitetura.
</line>

<line speaker="B">
A agenda a gente vai falar de Auto Action Insurance, LAS.
</line>

<line speaker="B">
Iniciando pelos...
</line>

<line speaker="B">
KPIs A gente continua, obviamente, congelados aqui em termos de fatia, de share das iniciativas, a gente vem trabalhando na conversão, E esse trabalho da conversão também se reflete aqui, em Auto Equity, a gente no Q3, a gente tinha 1,7 dessa métrica de contratos que foram feitos end-to-end na nova arquitetura e a gente progrediu mês a mês e está em 7,6%, isso é um resultado do aumento de conversão, a gente vai falar Mas em seguida...
</line>

<line speaker="B">
O mesmo em seguros, apesar do número ser menor, a gente dobrou aqui em relação ao Q3 e o que a gente está vendo aqui. E a gente vai olhar para essa conversão desdobrada nos próximos slides. Home equity, a gente está em pausa, recalculando rota, então provavelmente o nosso trabalho vai ser mais fundacional nesse momento. E não deve ter impactos aqui nesse número. Não sei, Nalu, se você gostaria de falar um pouquinho ali sobre...
</line>

<line speaker="B">
Contratos que aumentam um pouquinho?
</line>

<line speaker="D">
É, consignado aquilo que a gente... Desculpa. Vai, vai, vai. Acaba, acaba.
</line>

<line speaker="E">
Consignado é o que a gente tinha falado no último mês, isso aqui a gente despriorizou por enquanto por conta das banguelas, A gente vê de retomar no que vem, aqui a gente tá falando esse 80% pra 90% é adotar a parte do orquestrador, que foi feita em auto-lecce também no conto-signado, e contratos reestruturados, a evolução que a gente teve aqui é que a gente começou, de fato, a ter algum volume...
</line>

<line speaker="E">
de geração de topap principalmente ali de quem já vem do fluxo de CCB mãe pela nova jornada, e aí eu acho que ali mais dentro da visão de auto-equity a gente vai aprofundar, E isso representa 1,63%.
</line>

<line speaker="E">
de todas as reestruturações na Creditas. O maior volume de reestruturação na Creditas, e por que essa diferença tão grande de 1% para 90%, É que quase 80% das reestruturações...
</line>

<line speaker="E">
são fluxos de refinanciamento ou repetition ali do consignado. Nem estou falando das reestruturações das banguelas e afins, tá?
</line>

<line speaker="E">
Aí volume vem bastante de consignado.
</line>

<line speaker="E">
e que a gente já tinha declarado que também a gente não ia passar por isso esse ano. Depois disso, a gente tem os top-ups de auto-equity.
</line>

<line speaker="E">
E alteração de data de vencimento. Também a gente tem um volume muito representativo, principalmente em round-up.
</line>

<line speaker="B">
Que já são tratados pela nova jornada.
</line>

<line speaker="E">
Tchau.
</line>

<line speaker="E">
Alteração de data de vencimento não, tá? Alteração de data de vencimento a gente ainda vai puxar.
</line>

<line speaker="B">
Perfeito.
</line>

<line speaker="B">
Mas o Sérgio já chegou a fazer o contrário.
</line>

<line speaker="F">
Sim, acho que, bom, efetivamente, o negócio de home equity e correção de rota, mas mais do que o tema de home equity como uma correção de rota, acho que a pergunta que eu queria fazer para vocês é E...
</line>

<line speaker="F">
Quanto temos desses componentes estruturais que não estão claramente definidos.
</line>

<line speaker="F">
Sabe, porque posso ir fazendo o meu que atacar outro, é?
</line>

<line speaker="F">
E depois de atacar tudo isso, eu mudei... Mas me faltam algumas coisas estruturais que ainda não estão. Então estou construindo uma arquitetura sem ter isolado esses componentes. Então queria meio que validar com vocês a sua percepção.
</line>

<line speaker="A">
...
</line>

<line speaker="C">
Esse é o.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="A">
Queremos marcar uma reunião para isso na próxima semana, não?
</line>

<line speaker="C">
É isso aí.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="C">
A gente se vê na próxima semana.
</line>

<line speaker="C">
Eu consigo mandar um invite hoje para a gente falar sobre algumas ideias aí, tá? Mas assim, até para dar um pouco de visão para o Sérgio aqui, a gente tem algumas coisas assim, Sérgio, por exemplo.
</line>

<line speaker="C">
A gente não tem claro como é que a gente resolve composição de renda familiar, né, Acreditas?
</line>

<line speaker="C">
Isso é um negócio fundamental para a Home. E a gente é um exemplo de coisa que eles não têm. A gente tem toda a parte de asset, que é gestão de portfólio em asset. Tem uma série de coisas para resolver, sabe?
</line>

<line speaker="C">
Funciona hoje, funciona, mas é preciso evoluir, né? Mas a gente deve aprofundar isso na próxima semana também, né?
</line>

<line speaker="B">
E aí o próprio componente de ácidos que a gente tem para evoluir para atender essa nova arquitetura de Home também a gente já já sabe que precisa Tem alguns gaps a evoluir ali.
</line>

<line speaker="F">
Mas aí o que vão fazer? Estou meio que tentando aqui entender como ajuda vocês.
</line>

<line speaker="F">
O problema não, o problema é fazer tempo e tal, beleza, conversa semana próxima, mas...
</line>

<line speaker="F">
Como...
</line>

<line speaker="F">
Como ajudo vocês.
</line>

<line speaker="A">
Sim, eu acho...
</line>

<line speaker="A">
Podemos ter primeiro time de engenharia a conversar na próxima semana para entender o ponto de situação histórico atual pendente e com isso identificar quais são as perguntas ainda abertas desde o ponto de vista do negócio e com isso ter um monográfico com você para conversar sobre essas perguntas em concreto.
</line>

<line speaker="F">
Tá bom, tá bom. Se consigo entrar aí para essa conversa, ter ela no in-person, acho que com uma alocinha acaba sendo mais fácil. Eu sei que você vai estar em remoto. Não, mas podem ter, eu me conecto, eu sei. Exatamente, acho que...
</line>

<line speaker="F">
que pode ajudar, tá?
</line>

<line speaker="F">
Porque sempre que a gente fala de negócio, ou por aquele negócio comumente, meio que estranho.
</line>

<line speaker="F">
que é uma combinação de VUs, funções e acaba meio que ninguém tendo um contexto suficiente na minha visão. E isso é uma dificuldade que a gente sempre tem. Então por isso não é um tema de vou perguntar ao negócio qual a carência que ele tem.
</line>

<line speaker="F">
Eu não vou, eu não vou. Então, por isso que eu queria não demorar muito, sabendo que vocês têm que fazer um monte de trabalho aí depois, posterior, etc. Mas, beleza, então, seguro aí e eu sugiro, se vocês querem uma agenda para o in-person e depois reconfirmamos, tá bom?
</line>

<line speaker="A">
Fede, amor, fede.
</line>

<line speaker="B">
Estão seguindo?
</line>

<line speaker="B">
Começar a auto-equity.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
Gabi, você quer? Vamos lá.
</line>

<line speaker="G">
Ok, a gente vai batendo bola aqui. Bom, esse slide aqui, ele mostra um pouquinho da evolução do rollout. Na verdade, a gente trouxe mais para, acho que manter o padrãozinho aqui da apresentação, porque estamos menos preocupados com rollout. A nossa preocupação agora é atingir a conversão. Então, só para a gente ter uma ideia, agora no mês de novembro, a esteira já passaram 440 contratos. A gente espera que até o final do mês, que seria hoje, Segunda-feira a gente atinge 500 contratos, mês passado a gente estava com 179, então acho que a mensagem aqui é, por mais que a gente não esteja aumentando o share, que são aqueles 5%, que passam pela arquitetura nova, a gente está conseguindo lidar com mais casos de uso. Então é por isso que a gente está vendo mais contratos sendo convertidos dentro da arquitetura nova.
</line>

<line speaker="G">
Mas, de novo, a gente só vai aumentar esse share de contratos quando a gente estiver mais próximo ali da conversão, que a gente vai falar no próximo slide. Pode passar, Nazar.
</line>

<line speaker="A">
Ah, peraí.
</line>

<line speaker="A">
E é isso.
</line>

<line speaker="G">
Isso, esse aí. Bom, vamos lá. O que a gente tem aqui?
</line>

<line speaker="G">
Hoje, dentro da esteira, me parem se ficar confuso, tá? Porque a mensagem aqui, ela tem algumas coisas que são importantes todo mundo entender. Quais são os públicos que estão passando hoje dentro da nova arquitetura de auto-equity? A gente tem o perfil...
</line>

<line speaker="D">
Gabi, desculpa aí te atrapalhar. A gente tinha combinado começar da tabela, que ficava mais fácil, não é isso? Ou você mudou a estratégia, só para saber? Não, pode ser. Eu acho que vai ficar mais simples. Pode ser.
</line>

<line speaker="G">
Tá bom, pode passar para o próximo, Maçã. Aí. Quem passa hoje dentro da arquitetura nova é o Ouro e o Não Isentos, o IKEA Externo e o Topap. Esses três perfis, eles estão elegíveis para passar dentro da arquitetura nova, que são as tabelas do meio, que é a visão de outubro, e a tabela da direita, que é o parcial de novembro. Quando a gente olha a esteira atual, obviamente ela lida com todos os perfis de clientes.
</line>

<line speaker="G">
Então a gente tem também Garantidor e tem Bitboni. Obrigado.
</line>

<line speaker="G">
Se a gente olha a conversão da esteira atual com todos os perfis que passam nela, a gente tem 5,24%, que é a conversão da esteira toda, que a gente chama aqui de credit to end. Olhando todos os perfis que passam dentro da arquitetura nova, que não tem garantidor e nem B2B, a gente tem 9,49% de conversão. Por quê? O garantidor e o B2B são perfis que convertem menos. Então, quando a gente coloca eles na conta, a gente puxa, essa métrica de conversão para baixo.
</line>

<line speaker="G">
E aí, o que a gente fez? A gente tirou o garantidor e B2B para poder comparar exatamente os três perfis que passam nas duas esteiras, que é o ouro e não isentos, o IK externo e o topap. Então, quando a gente olha para esse recorte, só desses três perfis, a gente tem 9,49, parcial na esteira de novembro, versus 8, aí está lá no outro slide, eu não lembro de cabeça, eu acho que é 8,9, 8,5 da arquitetura atual.
</line>

<line speaker="G">
Isso, 8.9, exatamente, que é essa primeira linha pontilhada. Então, comparando banana com banana, digamos assim, os mesmos perfis, a gente tem uma conversão de 9.50 na esteira atual versus 8.9 na... Perdão, 9.50 na esteira nova versus 8.9 da esteira atual. Qual que é uma informação importante aqui? O Topap é o nosso perfil que converte melhor.
</line>

<line speaker="G">
Então quando a gente olha linha a linha, pegando o top-up aqui, ele na esteira atual está convertendo 33,6%, E na esteira nova, 29.2. Então, ele é um perfil que tem uma conversão mais alta. E por que a conversão dele está tão diferente na esteira nova, de novembro para outubro? Porque a gente teve muito problema com o topato em outubro. Não sei se vocês lembram, a gente trouxe aqui, a gente pausou, a gente não estava conseguindo converter, estava dando fallback toda hora. Topato na esteira nova ou também na...
</line>

<line speaker="G">
Na esteira nova. Na nova. A gente teve muito problema com esse perfil em outubro e a gente atacou esses problemas e agora a gente consegue ver que o top-up está convertendo bem. A gente está quase igual. Dica.
</line>

<line speaker="A">
No agregado, nova estela, novembro, 9,5%.
</line>

<line speaker="G">
Isso.
</line>

<line speaker="A">
Nova... O que?
</line>

<line speaker="A">
Não pode ser menor.
</line>

<line speaker="D">
É o efeito mix que ela vai explicar agora.
</line>

<line speaker="F">
Isso, era isso que eu ia comentar. Então...
</line>

<line speaker="F">
Dá para ver aqui, é comparar a cinza com a verde.
</line>

<line speaker="A">
Exato, estamos por debaixo, estamos por abaixo.
</line>

<line speaker="F">
6% versus 5%, 2% versus 0,32%.
</line>

<line speaker="D">
Muito topato.
</line>

<line speaker="G">
É isso.
</line>

<line speaker="G">
E aí o que eu ia comentar é, na nova está entrando mais top-up, do que foi mais baixa. Então é o mix, Ricardo. Quando a gente pega esse mix, por isso que a conversão parece estar melhor.
</line>

<line speaker="A">
O importante é pera com pera. Estamos ainda a baixo. E não estamos perto, e não estamos longe ainda.
</line>

<line speaker="G">
E aí...
</line>

<line speaker="G">
Só rapidinho, Marcelo. E aí, o ouro 900, a gente teve problema com documentoscopia semana passada. É por isso que vocês estão vendo que a conversão de novembro, ela está abaixo da conversão de outubro, comparando a esteira nova. Então, teve um impacto de documentoscopia, a gente já ajustou e a gente já está vendo os números voltarem ao longo dessa semana. Então, provavelmente, até o final de novembro, esse número vai aumentar.
</line>

<line speaker="G">
E o IK externo, ele é o que está puxando mais para baixo a conversão aqui, A gente também já identificou o que está errado nele. A gente está com problema de...
</line>

<line speaker="G">
da expiração do boleto, o prazo que a gente está colocando para quitar o boleto do IK externo, parece que está pouco, então o cliente está perdendo essa janela, aí a operação acaba expirando, então a gente também vai atacar isso, já está no backlog do time, e o top-up está indo bem, acho que o top-up aqui é a gente continuar monitorando para esses 29 a gente ter cada vez um percentual mais alto. Mas acho que qual que é a mensagem aqui?
</line>

<line speaker="G">
A esteira, quando você olha o agregado, parece, melhor, mas na verdade não está. Quando a gente olha linha a linha aqui, a gente ainda consegue perceber que a conversão da nova esteira, ela continua mais baixa do que a esteira atual. Pode falar, Marçal.
</line>

<line speaker="B">
Não, você acabou comentando, eu falo dessa questão que a gente teve ali em documentoscopia, e a gente acabou para um grupo em números absolutos, não tão grande, acho que foram 10, alguma coisa assim dessa ordem de grandeza, descartando essas pessoas lá para o fallback, levando para o fallback direto, mas que em números aqui relativos eles acabam contando bastante, porque a gente tem um share não tão grande, então era mais esse ponto que você já fez.
</line>

<line speaker="H">
Acho que aqui o impacto é em contratos, tá? Essa estimativa de algo aproximadamente 10. Tá. Então foi um pouquinho mais, mas para o volume da esteira é expressivo.
</line>

<line speaker="A">
Pode falar, Mara. Só para adicionar que a gente...
</line>

<line speaker="E">
Desbarrou numa questão ali em Topap, que era mesmo o cliente vindo da CCB Mãe, A gente fazendo atualização, solicitando atualização de DUT e a correção para isentar isso entrou dia 17. E os números aqui de novembro é até o dia 17. Então, talvez se a gente agora fizer um recorte de 17 para cá, a Topap deveria estar um pouquinho melhor do que esses 29, tá?
</line>

<line speaker="G">
E aí, acho que a mensagem final é, quando a gente olha a conversão da esteira atual, e aí pegando o mês de outubro, a gente tem 6,3% de conversão. E é o que a gente espera atingir até o mês de dezembro, com a entrada também de garantidor e B2B. Então, garantidor e B2B, eles já estão mapeados para eles entrarem dentro da esteira nova a partir de dezembro, não agora no início, A Imaçã me corrija se eu falo besteira.
</line>

<line speaker="G">
Eu acho que a partir do dia 15, mais ou menos, a gente tem garantidor e B2B. E a ideia é que essas...
</line>

<line speaker="F">
É parceria.
</line>

<line speaker="H">
A gente está habilitando o B2B para um percentual muito pequenininho já, para ir aprendendo desse público um pouco mais, mas a ideia seria...
</line>

<line speaker="F">
Por governança dá a sensação de que cada bloco é um bloco, cada bloco tem a sua própria curva de maturação. Se eu olhar um número agregado, como vocês estão vendo, não faz nenhum sentido nem olhar. Então os grafiquinhos que a gente vê sempre de semana aumenta, como vai evoluindo, são cinco. E efetivamente, o B2B tem risco por vários motivos. Primeiro porque é muito grande e depois segundo porque tem o impacto que tem nos nossos parceiros.
</line>

<line speaker="F">
Tenso com a gente e a gente tem concorrência no produto da Auto Equity. Então não é algo para que a gente seja tão...
</line>

<line speaker="F">
tão ok arriscar, sabe? Se a gente arrisca em Google, é ok. Se a gente arrisca com a PicPay, a PicPay fica tensa e fala, pô, vou pegar o BB que já me pode cobrir sem estes problemas, sabe? Então seria importante a gente ver isso bem, né?
</line>

<line speaker="A">
Como são cinco casos, temos que ter uma metodologia definida de quando e como escalamos.
</line>

<line speaker="A">
Estamos aí tentando atingir a taxa de performance, quando já atingimos quanto tempo precisamos para validar, se é uma semana, duas semanas ou o que seja, e depois já como fazemos o escalado de 5% a 100% desse caso, porque vamos ter que fazer caso após caso, então temos um pouco de metodologia estándar para isso.
</line>

<line speaker="B">
Bom, seguindo...
</line>

<line speaker="E">
Vamos, pode levar.
</line>

<line speaker="G">
E aqui quando a gente olha, aí Ronaldo, você me ajuda aqui se eu falar alguma besteira, quando a gente olha aqui a esteira de First Lowen, a gente trouxe aqui esse waterfall que ele mostra onde estão os principais ofensores, né, e aqui a gente tem a parte de mesa de renda, vistoria e residência e a mesa de formalização. Basicamente aqui a gente já está atacando esses dois pontos, eles já estão direcionados time. Aqui a gente tem uma feature de edição de perfil.
</line>

<line speaker="G">
que ela é a principal que vai impactar aqui, também já está com o time, a gente deve ter isso pronto, se eu não me engano, né, Ronaldo, no início da próxima semana, acho que ela estava prevista agora para o final de novembro, início de dezembro.
</line>

<line speaker="G">
É claro. Isso, eu soube concordar.
</line>

<line speaker="G">
Boa. E aí aqui a gente também tem a entrada dos agentes de IA de back office, de refluxo, que eles também já vão atuar aqui na esteira para começarem a ajudar mais a gente, ter mais volume aqui para a gente ver como vai ser a atuação dele. Então são esses dois números aqui que a gente está perseguindo, esses 23% de renda, residência e vistoria e a parte de mesa de formalização, que já estão direcionados tanto com o time de tech quanto com os agentes de IA, para a gente acompanhar esses números na próxima semana.
</line>

<line speaker="G">
nas próximas semanas.
</line>

<line speaker="G">
Se não tiverem dúvida, pode passar.
</line>

<line speaker="G">
E aqui a gente fez essa mesma abertura para o top-up, para a gente entender um pouquinho o que estava acontecendo. O top-up principal, professor, é a mesa de formalização, que é uma política que a gente chama política de contrato, A gente também está atacando essa parte de política de contrato, mas a conversão do top-up ainda está legal. Então, a gente vê que a mesa de formalização tem um peso grande aqui, mas mesmo assim a gente está conseguindo converter bem. Então, também é um ponto, essa política de contrato também está direcionada aqui com o time para a gente conseguir atuar com o time de formalização, dentro ali, primeiro, do portal de operações, para a gente conseguir converter mais top-ups aqui.
</line>

<line speaker="G">
E, basicamente, edição de perfil aqui também, né, e aqui quando a gente olha para a Topap, a gente está falando mais de UF, UF divergente, o cliente entrou na esteira com UF, quando chega na mesa de formalização ele está com outro, então é o time de formalização conseguir fazer essas alterações, e também tem um pouco, é, é mais UF aqui, exatamente, eu ia falar do licenciamento, mas não, é mais a parte de UF que também esbarra na feature de edição de perfil que a gente está trabalhando nela dentro do portal.
</line>

<line speaker="G">
Então a gente acredita que atacando tanto a parte de First Law quanto do Topap, aqueles três públicos que estão elegíveis, a gente vai conseguir ver uma taxa de conversão maior, né, para o ouro e não isentos, tanto para o IK externo e também para o Topap.
</line>

<line speaker="A">
Estes temas de formalização, tanto em First Loan como em Top Up, pareceriam ser os mesmos que trabalhamos no AI Factory de Back Office para AutoFin. Temos um overlap importante. Em AutoEquity ainda não temos todo o desenvolvimento, porque tem algum requerimento adicional, mas entendo que com isso deveríamos resolver esses sinhos.
</line>

<line speaker="A">
grande parte destes temas com os agentes de back office.
</line>

<line speaker="A">
em ambos os casos, Faz o nome do papi.
</line>

<line speaker="B">
Eu vejo mais os agentes ali ajudando, nesse momento pelo menos, a gente a resolver aqueles loops em que o cliente entra para mandar os documentos e etc., que sejam adequados e etc. Eu acho que esse é um low-hanging fruit que essa entrada agora do trabalho da EA Factory, que a gente vai habilitar acho que essa semana, né, Ronaldo? É isso?
</line>

<line speaker="H">
O agente de sales já entrou essa semana para a renda e residência, mas acho que o Forcano está trazendo aqui a mais até o da análise, que substituiria o papel da mesa.
</line>

<line speaker="H">
Mas eu concordo com você, acho que ele tem o impacto até de uma resposta mais real-time para o cliente, que facilita a gente aproveitar a janela que ele já está fazendo, acaba que a gente consegue uma...
</line>

<line speaker="H">
possivelmente uma conversão melhor até pela recença de retorno caso ele tenha mandado algum documento impreciso.
</line>

<line speaker="B">
Aqui, essa política de documentos é aquela final que valida todo o...
</line>

<line speaker="B">
todo o fluxo do cliente. E, eventualmente, essas edições jogam o cliente para, sei lá, se a gente tiver uma mudança... Isso foi o que automatizamos para a Autofinance.
</line>

<line speaker="A">
Esse processo é ser revisado de todos os documentos, ver se tem algum refluxo, e o que os clientes de aí estão fazendo na formalização de autofainas.
</line>

<line speaker="H">
Por isso é...
</line>

<line speaker="I">
Eu só ia complementar que eu concordo com a visão do Ricardo, que dá para utilizar o que está começando a ser desenvolvido agora para auto especificamente aqui para apoiar na minha percepção, a gente só não consegue reaproveitar muito, Ricardo, o que a gente já tem em back-office nesse momento, a não ser o conhecimento Porque, primeiro, a forma que a gente fez não é escalável para o volume de alto.
</line>

<line speaker="I">
E, além disso, a gente fez ele acoplado muito ao produto específico de alto fim. Agora, o que a gente está fazendo para alto equity, não. Ele já vai ser bem mais genérico, que a gente vai conseguir reaproveitar de uma maneira bem melhor e maior aqui. E aí, o primeiro que vai entrar em produção agora vai ser no meados de dezembro. Eu só não lembro qual. A gente daria já para a gente tentar integrar e fazer algum teste.
</line>

<line speaker="I">
É comprovante de residência.
</line>

<line speaker="I">
Eu não lembro se é o de comprovante mesmo. Eu acho que sim. É esse mesmo.
</line>

<line speaker="A">
Exato. Tem alguns desenvolvimentos pendentes. No final do dia, o que estou falando é esse trade-off que sempre temos entre esses temas de formalização, se resolvemos com os componentes da plataforma ou se resolvemos com os agentes de IA de back-office. É voltar a conversar sobre isso, para o caso de auto-equity. Talvez possamos olhar isso na semana que vem, no comitê de engenharia, como estamos fechando essas decisões. Que fase nos... que temos que desenvolver para que a nova arquitetura que ainda não está resolvendo hoje, por isso temos essa parte vermelha de mesa de formalização, resolver ou se isso vamos resolver com os salientes de back office.
</line>

<line speaker="B">
Tinha mais uma pergunta?
</line>

<line speaker="E">
Eu levantei e baixei.
</line>

<line speaker="E">
Eu acho que em Topap tá até mais simples e mais rápido da gente resolver algumas coisas, porque são poucos motivos pra chegar...
</line>

<line speaker="E">
numa recusa na mesa de formalização, e talvez seja até uma questão da gente revisitar se deveria ter mais alguma coisa ali na lista de pré-aprovação, para evitar até de a gente ter um volume grande de clientes que a gente oferta o produto e a gente acaba barrando depois.
</line>

<line speaker="E">
Mas são poucos motivos ali. Eu acho que é um pouco mais simplificado o caso. Mas aí acho que forçou um cenário um pouco mais abrangente. Hum.
</line>

<line speaker="E">
Turma, agora que o Lucas está fora, a coordenação com a B1, fiquem aí pertinho.
</line>

<line speaker="F">
Não sei se o Fábio, que tem que estar envolvido e demais, está que me preocupa aí um pouco.
</line>

<line speaker="F">
essas coisas que vem por aqui.
</line>

<line speaker="G">
É o Fábio e o Lucas, tá, Sérgio? Os dois estão bem envolvidos.
</line>

<line speaker="F">
Um abraço.
</line>

<line speaker="F">
Casa Jogo, anteontem.
</line>

<line speaker="F">
Vai estar dois meses fora, um mês fora, um mês e meio. Mas o Fábio acompanha os GPs que a gente tem. A gente tem conversa com eles toda semana. Inclusive, a gente estava falando com ele antes de entrar aqui, vendo esse material bem parecido com esse. Então, ele está acompanhando de perto.
</line>

<line speaker="F">
Isso garante que tomem ownership do negócio. O que não quero é que a gente tenha aqui um time de tecnologia implantando coisas e depois a Beu fala: "Não, o time de tecnologia implantou".
</line>

<line speaker="F">
Então, façamos que o time de negócios seja uma parte integrante do processo de decisão.
</line>

<line speaker="F">
Estejamos bem pertinho das métricas que se sintam donos.
</line>

<line speaker="G">
Sim, sim, sim. Nós estamos bem próximos deles ali.
</line>

<line speaker="G">
Pode passar, Marcelo.
</line>

<line speaker="G">
Aqui a gente trouxe uma ideia de rollout e para contar para vocês também que os treinamentos em relação ao portal de operações, aqui Ricardo, acho que é uma preocupação que a gente tem, a gente conseguiu fazer treinamento com time de crédito, formalização e comercial. Então os três times tiveram treinamentos intensos ao longo dessa semana e na semana que vem a gente tem também ainda um pouquinho a ser feito.
</line>

<line speaker="G">
colocado mais para os agentes de IA e a outra metade é que eles estão olhando mais a esteira, então a gente está trabalhando com esses 50%, que eles ficam ali dentro da esteira, que estão atuando em ações manuais, e aqui a gente trouxe uma ideia de rollout, porque a princípio, a gente atingindo o percentual de conversão, a ideia é que a gente consiga expandir mais o público dentro da esteira nova, então os perfis que estão convertendo bem, que seria o ouro não top-up, a gente gostaria de aumentar o percentual até 30%, até metade de dezembro, e aí a gente vai depender de como vai ser o fechamento de novembro, para a gente ver se todas as iniciativas que a gente colocou no ar, os agentes de IA trabalhando agora nas esteiras, se realmente está trazendo um resultado bom para a gente, e isso sendo uma verdade, acho que a gente pode aumentar aqui o percentual, claro, alinhado com todos vocês e com o time de Auto Equity também, a gente falou disso hoje com o Sveibel, inclusive, E a gente evoluindo para os outros perfis, que seria a gente arrumar a conversão do IK externo, incluir garantidor e B2B aqui com mais cuidado, a ideia seria a gente tentar chegar nesse percentual mais alto que a gente conseguir, não sei se 100%, mas até o final de novembro.
</line>

<line speaker="G">
E aí, Sérgio, tomando o cuidado aqui, principalmente com o B2B, é por isso que a gente vai começar a partir da semana que vem o teste controlado, pouquíssimas pessoas de B2B passando para a gente entender comportamento da esteira. E, claro, tudo isso aqui condicionado à conversão. Eventualmente, no meio do caminho, a gente vê que a conversão não está chegando nos níveis que a gente gostaria, e isso aqui não é uma verdade.
</line>

<line speaker="G">
Então, a gente vai olhar bem no detalhe aqui para poder fazer um rollout seguro e alinhado com todo mundo.
</line>

<line speaker="G">
Aqui é um pouquinho do nosso cronograma de AutoEcute, mas basicamente o principal a gente já comentou aqui com vocês. A gente está falando de edição de perfil, que é o que está faltando entregar no portal, os agentes de IA, tanto o back-office quanto a parte de comercial, e a gente tem algumas iniciativas ainda a serem feitas de comunicação, tanto relacional quanto transacional.
</line>

<line speaker="G">
E aqui é a parte de garantidor e o top-up, né? E a repetição, que é o que está no cronograma do time.
</line>

<line speaker="G">
Mas nenhuma novidade do que já foi falado. Aqui é mais uma foto para ficar visual.
</line>

<line speaker="G">
De auto equity foi isso que a gente trouxe. Se não tiverem dúvidas, a gente passa agora para seguros. Quer falar, Maçã?
</line>

<line speaker="B">
Não, eu ia reforçar que a gente, assim, dos pontos que a gente tinha mapeados ali, né, que...
</line>

<line speaker="B">
Então, todos os pontos de melhoria que a gente ainda tem ali na conversão já estão mapeados e estão sendo tratados aqui, alguns deles estão sendo entregues as we speak, então estamos em dia com o nosso roadmap. Tchau.
</line>

<line speaker="J">
Vamos lá, seguros.
</line>

<line speaker="G">
Bora amassar, pode passar.
</line>

<line speaker="G">
É o mesmo slide de auto equity, tá? E aqui a mensagem é a mesma, a gente não está preocupado em número de apólices que estão passando dentro da arquitetura, o nosso objetivo é É conversão, então é o mesmo approach de auto equity. A gente trouxe o slide aqui mais para mostrar para vocês como que a gente está na projeção de novembro. A ideia é que até final do mês a gente consiga atingir 60 apólices, então está muito parecido com outubro, a gente teve 57, é um aumento...
</line>

<line speaker="G">
bem marginal aqui, 60 policies dentro da arquitetura nova, e de novo não estamos aumentando o share, tá? A gente continua com 5%, que está, se eu não me engano, desde setembro.
</line>

<line speaker="G">
Pode passar, Maçã.
</line>

<line speaker="G">
Aí aqui, quando a gente olha para seguros, tem uma mensagem importante que é, a gente vinha olhando aqui com vocês uma métrica de conversão bruta.
</line>

<line speaker="G">
O que é a conversão bruta? É quando o cliente dá o que ele quer seguir.
</line>

<line speaker="J">
A princípio, o que foi acordado, 250, né?
</line>

<line speaker="G">
A gente tem toda uma parte com a seguradora, que é de posição, tem vistoria, tem eventuais financiamentos, e aí depois a gente olha para uma conversão, que é a conversão da esteira toda, que aqui em seguros a gente chama de end-to-end. Então, a gente trouxe aqui para essa monthly a conversão da esteira toda. E aí Então, esse gráfico aqui, ele não é um gráfico de conversão bruta, ele é um gráfico de conversão end-to-end da esteira. E o que a gente enxerga aqui em seguros? Em outubro, a gente fechou com 1,52. Em novembro, o nosso parcial...
</line>

<line speaker="G">
que é o nosso projetado, ele está em 1,80%.
</line>

<line speaker="G">
Se a gente compara com a esteira atual, pode passar um slide, Maçã, rapidinho.
</line>

<line speaker="G">
Se a gente compara com a esteira atual, olhando a meta toda, em outubro a gente tem o legado total, considerando com e sem OGM, 7,22, e o legado sem direto OGM a gente tem 4,70.
</line>

<line speaker="G">
Então a gente está falando de 1,70 da arquitetura nova em novembro versus, aí quando a gente olha o novembro parcial da arquitetura legada, 3,99%.
</line>

<line speaker="G">
Então aqui o número que a gente começa a perseguir, não, a gente já estava perseguindo, mas olhando mais de perto é essa conversão da esteira toda, não só a conversão bruta. Então a gente está olhando essa conversão end to end. A gente está projetando de novo a arquitetura nova 1,80 para novembro e a arquitetura legada, o número ainda está maturando, mas está em 3,99 sem o direto OGM e 6,14 considerando a parte de diretos do OGM.
</line>

<line speaker="G">
Legenda Adriana Zanotto Então é esse número que a gente está perseguindo. Aí volta lá, Maçã, rapidinho.
</line>

<line speaker="G">
E aí, para dezembro, a gente fez uma projeção baseada nas entregas que a gente ainda tem para fazer dentro de seguros, e a gente, enfim, pelas contas que a gente fez aqui, pelo movimento que a gente está vendo, a gente está aumentando a conversão, mas é um aumento que ainda é pouco, a gente acredita que vai ser difícil atingir aquele percentual da arquitetura legada até o final de dezembro. Então, até o final de dezembro, a gente fez uma projeção aqui São de 3,80 mais ou menos para a esteira nova, que ainda é abaixo da esteira legada. A esteira legada, a gente olhou ali, está em torno de 5% sem os diretos OGM e quase 8% com os diretos OGM. Então a gente ainda ficaria abaixo. O que está pesando mais nisso tudo aqui, quando a gente fala em seguros? É taxa de atendimento.
</line>

<line speaker="G">
que a gente pode entrar um pouquinho mais no detalhe na próxima tabela, e a conversão comercial. Esses dois pontos, eles já estão direcionados dentro do time, né? A gente está trabalhando ali no portal de operações também, da mesma forma como o Auto Equity. Tem duas features que são importantes, que elas ainda não foram 100% entregues. A gente tem a parte de criação de lead e edição de perfil. Os times estão trabalhando nisso para entregar e a gente está apostando bastante nessas duas features, porque quando a gente olha...
</line>

<line speaker="G">
E...
</line>

<line speaker="G">
o sistema que o time trabalha hoje versus a arquitetura nova, em termos de features, a gente está praticamente igual. Estamos 90%, 95% foram entregues. Então, aqui vai ser a questão de criação do lead, a parte de edição de perfil e também a questão do treinamento. Da mesma forma como a AutoEct, aqui em Seguros, a partir da próxima semana, a gente tem treinamentos intensos com o time que está trabalhando no portal.
</line>

<line speaker="G">
Vou te falar, Sérgio.
</line>

<line speaker="F">
Não, falei de novo esse negócio, não entendi. O que é a criação de lead? Porque isso não é uma feature? Ou isso é uma feature que está no... que não é 95%? Não entendi isso bem.
</line>

<line speaker="G">
Essa feature, ela existe hoje dentro da arquitetura legada, tá? Que é o quê? É o consultor, ele vai lá e ele cria o perfil do cliente, manualmente. Isso, manualmente. A gente não tem isso dentro do portal de operações hoje. Então, a gente acaba perdendo conversão porque o consultor, ele não consegue criar o perfil e não consegue dar a oferta para ele.
</line>

<line speaker="F">
Essa criação do perfil é uma feature ou um par disso?
</line>

<line speaker="F">
Se não estou errado, aí tinha uma história de que eu...
</line>

<line speaker="F">
fazer mudança num lead não era possível na plataforma antiga. Então, cada vez que você queria fazer uma cotação um pouco diferente, ou o que seja, você tinha que criar um lead novo. Não sei se isso é assim ou não.
</line>

<line speaker="G">
Já está na sessão.
</line>

<line speaker="K">
Bom, posso complementar. Essa questão de edição de perfil, a gente fez entrega 100% na semana passada.
</line>

<line speaker="K">
E eu acho que foi...
</line>

<line speaker="K">
Foi na semana passada que a gente já começou a colher o resultado nessa próxima semana. Acho que transbordou alguma coisa em apoio dessa semana. Então, hoje o consultor consegue editar 100% do perfil, todas as partes que a gente faseou. tanto em questão de veículo, questão de usuário e tudo mais, e customização de ofertas também.
</line>

<line speaker="K">
A parte da criação do lead manual pelo consultor, que...
</line>

<line speaker="K">
normalmente acontece quando ele recebe ligação e tudo mais, ele cria tudo na mão ali, ele não usa nada do sistema, isso a gente ainda não fez, ou a gente tem um workaround para isso, né? Então, o consultor, ele consegue...
</line>

<line speaker="K">
criar o usuário através da jornada online. Então, ele consegue acessar o link da jornada online, o que a gente acessa mesmo, fazer uma cotação, e ele cria ali mesmo com o cliente em linha, ele faz todo o preenchimento do lead form, ele cria uma cotação e depois, se ele precisar fazer algum tipo de customização, ele utiliza o portal de operações. Então, a gente tem esse workaround ali para a criação do lead manual, tá?
</line>

<line speaker="K">
Então, assim, essas... Não está em tag 100%, mas tem o workaround e a edição do perfil a gente já pode começar a coletar os dados já na próxima semana.
</line>

<line speaker="F">
Ah, mas vai na página seguinte, Gabi.
</line>

<line speaker="F">
Oh...
</line>

<line speaker="F">
Então, a...
</line>

<line speaker="F">
A queda principal acaba sendo aí em taxa de atendimento, atendidos sobre leads.
</line>

<line speaker="F">
O que tem isso a ver com a plataforma?
</line>

<line speaker="F">
Quando você diz plataforma, você está falando do portal de operações? A nova arquitetura. Porque a nova arquitetura tem...
</line>

<line speaker="F">
70% a menos de atendimento.
</line>

<line speaker="F">
Estou meio que tentando entender o que está acontecendo, porque tem uma delta tão grande. Como a gente falou, não dá para fazer migração se tem fechos estruturais que sabe que não está pronto. Então estou meio que tentando entender onde estão as quedas relevantes, qual é o motivo, o que está faltando. Então tem esta aqui a principal, me parece, que é 70% a menos. E a...
</line>

<line speaker="F">
E a taxa de atendimento, o que acontece aqui?
</line>

<line speaker="G">
Aqui na taxa de atendimento, o que a gente tinha? O nosso principal problema antes era a questão de recebimento de mensagem.
</line>

<line speaker="G">
Os clientes não estavam recebendo as mensagens que a gente mandava, as comunicações. Isso a gente resolveu.
</line>

<line speaker="G">
Só que a taxa de atendimento ainda continuou baixa. Então, assim, a gente tem algumas hipóteses aqui, mas na semana que vem, a gente falou disso essa semana com a Michelle, principalmente. Aqui a gente vai precisar sentar, Sérgio, para poder entender Enfim, dar uma garimpada nesse número aqui e entender bem no detalhe o que está acontecendo, porque a gente fez... Gabi, é que isso não é uma vírgula.
</line>

<line speaker="G">
É que não é uma vírgula. É que são um 70% a menos e não é hoje, mas também no mês passado. É...
</line>

<line speaker="F">
A gente tem que falar muito de um monte de coisas, o que tal, o que falta. E aí a coisa mais core, a gente tem que sentar na semana que vem.
</line>

<line speaker="G">
Porque a gente fez várias entregas relacionadas a atendimento e a gente não viu esse número crescendo. As mensagens estão sendo recebidas, a gente fez o roteamento, a gente criou regra de cadência, a gente colocou muita coisa de atendimento em toda a arquitetura nova e a gente não está vendo esse percentual subir. Então não é que a gente não está olhando, entendeu? A gente entregou muita coisa de atendimento.
</line>

<line speaker="F">
Não é normal, 70%, não é que seja um 10%, é um 70%.
</line>

<line speaker="F">
Tem algo muito óbvio que tem que estar acontecendo. Pode ser que aqui em tecnologia a gente não saiba, mas o negócio não pode ser que não saibam nisso.
</line>

<line speaker="F">
Se eles estão oleando, não pode ser que não saibam. É impossível. Sentar na frente de 60 operações que se fecham e ver o que está. 60... Não são nem 60 operações, são 60 leads.
</line>

<line speaker="G">
60 pólices emitidas.
</line>

<line speaker="G">
Bom, senta a operação fechada, senta. Isso. Jonathan, tem algo aí? Alguma reflexão?
</line>

<line speaker="F">
Vamos ver o que está aí no liagem, né?
</line>

<line speaker="K">
Essa da taxa de atendimento, uma das coisas que a gente vai começar a mexer agora é até a questão dos consultores, né? Então, porque a gente só tem uma pessoa hoje atuando.
</line>

<line speaker="K">
Então a ideia é colocar também mais pessoas para conseguir puxar mais leads, para conseguir melhorar um pouco essa taxa.
</line>

<line speaker="K">
Então, assim...
</line>

<line speaker="K">
Uma das outras hipóteses...
</line>

<line speaker="F">
Hipótese não, né? Atendidos quer dizer que eu atendo. Então, portanto, o resto é que eu não atendi ou é que o cliente não atendeu.
</line>

<line speaker="K">
Então, eu ia comentar agora nesse segundo ponto, porque uma das coisas que eu estava verificando junto com o time no início da semana é que as mensagens que estavam saindo da nova arquitetura elas eram diferentes, quando eu falo a mensagem é o GSM mesmo, é diferente do produto antigo.
</line>

<line speaker="K">
Então assim, tem algum ponto ali de engajamento e a gente não está compreendo as mesmas coisas.
</line>

<line speaker="K">
Então, nível de mensagem e informação que a gente está passando. Isso é uma das hipóteses também que está gerando pouco engajamento ali para o cliente responder e cair na mão do consultor.
</line>

<line speaker="K">
Eu só preciso saber se a gente já mexeu isso ou não, mas essa foi uma análise que a gente pegou no meio aqui dessa semana.
</line>

<line speaker="A">
Entendo que temos os dois problemas. Tínhamos primeiro um problema que a comunicação que a gente fazia aos clientes não era ruim. Estávamos comunicando menos, menos mensagens, pior. Isso, em teoria, já resolvimos. Agora estamos com a mesma cadência, mensagens, etc. Logo temos quando o cliente responde ao mensagem ou atendimento do consultor. E o problema, que já falamos isso em persona, era que tínhamos um único consultor.
</line>

<line speaker="A">
Para poder comparar bem, pera com pera, a capacidade de resposta tem que ser a mesma em este era nova, este era legal. Com um consultor é difícil, era quase...
</line>

<line speaker="A">
Vamos apoiar outro consultor para ter dois.
</line>

<line speaker="G">
A gente já colocou, tá, Ricardo? Já tem duas pessoas trabalhando no portal de operações, só que começou, se eu não me engano, foi terça ou quarta dessa semana. Então, é super recente. A gente espera agora que com dois consultores a gente consiga também ver essa métrica subindo ao longo dos próximos dias. Mas a gente já está... Gabi, pelo amor de Deus, a gente falou faz um mês disso.
</line>

<line speaker="F">
O consultor entrando novo agora, é a quarta coisa mais barata que temos, não sobram pelas orelhas. Por isso fico um pouco preocupado na dinâmica. É como... Dá a sensação que a gente tem que entrar para votar. Já estou mandando aqui uma mensagem a Michelle, não sabia disso, mas... Não sei, me falem durante... Seguro no TPP.
</line>

<line speaker="F">
Tá bom? Só eu e o BP. Eu não escutei nada de vocês durante um mês. Nada.
</line>

<line speaker="F">
Aqui para isso, gente. Não pode ser que vos deixem aí, que vos estén sofrendo porque a operação não coloca um consultor E aí que vocês não estão deploando a plataforma, que temos um baita de investimento e uma baita de dupla custo porque não estamos fazendo a migração e que ninguém me avisa.
</line>

<line speaker="F">
Faz nem isso. Agora...
</line>

<line speaker="F">
Não sei se... Sabe, tipo, esse senso de urgência que é preciso e às vezes, Como estamos todos meio que 5% aqui, 5% aqui, nos perdemos, mas quem esteja sem que me coloque lá no WhatsApp e que me mande uma mensagem para que a gente ajude vocês a priorizarem.
</line>

<line speaker="F">
Pode ser que a gente esteja aí três meses com um consultor e a gente pensando que o problema está em que um consultor sozinho não dá bastante para...
</line>

<line speaker="F">
para 300 litros.
</line>

<line speaker="G">
Beleza.
</line>

<line speaker="G">
Entendido.
</line>

<line speaker="G">
Podemos passar para o próximo aqui?
</line>

<line speaker="G">
Bom, aqui a gente trouxe um pouquinho, uma cascata da conversão...
</line>

<line speaker="G">
end-to-end, e a gente está comparando aqui o legado sem direto OGM versus a nova arquitetura. Acho que é um pouco do que a gente viu no outro slide, aqui é só um pouquinho da abertura, e aí estamos olhando mais para a conversão toda e não só a conversão bruta, e aqui acho que é a mesma mensagem do slide anterior, o nosso principal ofensor segue sendo a taxa de atendimento, e a conversão comercial também aparece aqui, E é um pouco do reflexo do que a gente viu na tabela do lado, né? Acho que aqui é só uma abertura considerando a conversão toda e não só a conversão bruta, né?
</line>

<line speaker="G">
E aqui é o trabalho que a gente tem a ser feito e continuar fazendo, que é descobrir o que está acontecendo aqui.
</line>

<line speaker="K">
Um abraço.
</line>

<line speaker="G">
Aqui é o roadmap de seguros. A gente já falou um pouquinho também, mas acho que aqui o que vale comentar é que da venda bruta até emissão...
</line>

<line speaker="F">
A Michelle me está falando por aqui que não é um tema de falta de consultor, mas que é engajamento dos leads. Alguma coisa acontece no disparo que os leads não encaixam. A gente tem que descobrir aí, mas só para matar o tema do consultor. Tá bom. Beleza.
</line>

<line speaker="G">
Aí aqui, acho que o principal para a gente olhar aqui é essa parte da conversão da venda bruta até a emissão, que a gente está fazendo um trabalho em conjunto aqui com o time de BP, para poder atacar essa parte de transmissão da pólice, qualquer tipo de pendenciamento e de vistoria. Então, antes a gente estava olhando mais para essas iniciativas só do lado esquerdo, e agora a gente trouxe uma visão end-to-end da esteira, para mostrar aqui que a gente também tem iniciativas que vão da venda bruta até a emissão, que a gente está fazendo com o BP, a maior parte desses tickets, dessas iniciativas aqui, elas vão ser entregues no início de dezembro, tá? Entre a semana que vem e a próxima.
</line>

<line speaker="G">
O único ponto aqui é em relação à coleta de ENF, que a gente deixou mais para o final de dezembro, porque tem uma atuação mais profunda do time de tecnologia, mas também são pontos que estão todos endereçados para a gente ver essa conversão da esteira toda subindo. E...
</line>

<line speaker="G">
Vai lá, nossa.
</line>

<line speaker="B">
E, bom, super rápido aqui. A gente tem essa entrega prioritária da migração das apólices, né, para esteira antiga para nova, para...
</line>

<line speaker="B">
Os fluxos de renovação, a gente está em dia com essa...
</line>

<line speaker="B">
Com essa entrega, o pessoal já colocou 75% das apólices na carga na esteira nova e a gente deve terminar isso...
</line>

<line speaker="B">
entre hoje e mais tardar na segunda-feira, então em dia para isso e a gente já estaria pronto já a partir de dezembro de começar as renovações dentro da arquitetura nova e já liberando funcionalidade para os agentes.
</line>

<line speaker="B">
Mais o nosso cronograma e depois a gente, dentro desse projeto, tem a...
</line>

<line speaker="B">
também a levar todo o histórico e os leads e a gente...
</line>

<line speaker="B">
Vai até o finalzinho de dezembro para concluir essa parte, os cinco anos de histórico que a gente precisa ter na esteira nova.
</line>

<line speaker="B">
Agora é isso de seguros.
</line>

<line speaker="F">
Oi!
</line>

<line speaker="F">
54\.
</line>

<line speaker="E">
A gente tem um minutinho, eu vou passar muito rápido sobre lá, depois tem o material.
</line>

<line speaker="E">
Os minutinhos, por isso.
</line>

<line speaker="E">
Tá bom. Plataforma de funding, a gente tombou todos os fundos com a Canastra. A gente vem pegando alguns ajustezinhos no dia a dia, mas a gente segue endereçando. O foco agora do time é a gente criar o Alto 13 com a Polígono. Ano que vem a gente tem planos ali, alinhado com a Erika, da gente seguir fazendo a evolução dessa plataforma. Aí depois a gente pode entrar mais nisso. A gente tem três frentes trabalhando juntas para que a gente faça as entregas de gestão de portfólio. Aí pode passar para o próximo.
</line>

<line speaker="E">
Legenda Adriana Zanotto Pode passar, pode passar. Depois fica aí quem quiser. A gente vai lançar esse ano o primeiro use case dentro da nova arquitetura.
</line>

<line speaker="F">
Uma pergunta muito rápida aí, Nalu, da plataforma de LAS. Só foca na SCD ou foca também a plataforma em Oxy ou no banco ou alguma coisa? Só SCD, né? Depende do que a gente está falando. Quando a gente fala da parte de banking...
</line>

<line speaker="E">
Sim, é SCD, mas aí quando a gente fala tanto a parte de funding quanto a parte de servicing, etc., aí é abrangente para todos os bancarizadores.
</line>

<line speaker="E">
Tchau.
</line>

<line speaker="E">
então nessa frente de gestão de portfólio a gente entregou e segue fazendo acompanhamentos e evoluções obviamente no top-up de auto-equity como a gente passou ali E a gente, até o final de dezembro, entrega o primeiro case de negociação no alto serviço.
</line>

<line speaker="E">
que é a extensão de paraso com redução de parcela para o cliente. Isso tem toda aquela questão de criação da entidade de negociação que a gente vem falando, a gente ter uma experiência no aplicativo que hoje não existe, a única coisa que hoje o cliente consegue fazer no app é alterar a data de vencimento. A gente também em estruturação e reestruturação está trabalhando para a gente fazer a execução dessa reestruturação usando todos os componentes da estruturação. Alinhado com a E-Factory também, porque assim que a gente entregar isso dentro do aplicativo, também a gente entrega a PUMCP para a E-Factory integrar e poder ofertar ali na E-Factory de Collections.
</line>

<line speaker="E">
E a parte de Decision Hub está evoluindo aqui com aquele motor interno, a gente vai começar as primeiras entregas com as políticas que definem a elegibilidade para esse use case dentro desse motor interno, alinhado ali com o time do Zandunak que vai operar.
</line>

<line speaker="E">
Num pitch bem rápido, resumido é isso. Também tem nos anexos ali as evoluções de benefícios no que tange a migração de admin para servicing, os componentes que a gente já matou, o que a gente vai matar e o que a gente só mata quando a gente reescrever e evoluir os produtos de cartão de benefícios e antecipo.
</line>

<line speaker="E">
É isso.
</line>

<line speaker="F">
Até, tchau. Obrigadão.
</line>

<line speaker="A">
É isso aí.
</line>

<line speaker="A">
Obrigado, pessoal.
</line>
