---
title: Guilherme / Aurelio ‣
date: 2026-12-01
datetime_madrid: "2026-12-01 17:06"
datetime_brt: "2026-12-01 13:06"
source: notion-meeting-notes
notion_page_id: 429ed3be185b81cd9feada59aef578bb
notion_url: "https://app.notion.com/p/429ed3be185b81cd9feada59aef578bb"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4167
raw: _raw/reunioes/2026-12-01_guilherme-aurelio/notion-aef578bb.md
raw_id: reu-2026-12-01-guilherme-aurelio-2
---

# Guilherme / Aurelio ‣

## Resumo

### Tarefas

- [ ] Priorizar e organizar a correção do fluxo de <b>gravame</b> (dar baixa sem contrato quitado) como primeiro ponto de ação
- [ ] Mover a regra de "pode ou não pode dar baixa com gravame" para o <b>Loan</b>, deixando o BSP Collateral como um serviço simples (adapter)
- [ ] Não adicionar novas funcionalidades ao serviço <b>Colateral</b> — planejar sua extinção e unificação com o <b>Asset</b>
- [ ] Avançar na reorganização do <b>BSP Contracts</b> para geração consistente de CCBs (aguardar migração do time para a Fintech)
- [ ] Transformar os itens discutidos em <b>backlog</b> para os times via canal
- [ ] Verificar com Edu o nome do serviço substituto do Loan Restructuring (possível "Collection Platform")
- [ ] Olhar o documento de mapeamento compilado enviado anteriormente

### Progresso

- <b>CCB Mãe / Fluxo de assinatura:</b> Foram identificadas falhas no gerenciamento do fluxo de assinatura da CCB Mãe — inclusive um caso de desembolso sem assinatura do garantidor
- <b>Gravame:</b> Problema crítico identificado — baixa do gravame sendo feita sem o contrato estar quitado e sem a CCB Mãe encerrada
- <b>Colateral:</b> Decisão tomada de matar o serviço BSP Colateral e unificá-lo com o Asset. O time de Loan Management assumiu o repositório por falta de dono, mas sem conhecimento profundo do domínio
- <b>BSP Collateral como adapter:</b> Consenso de que o serviço deve ser "burro" — apenas receber requisição, executar e devolver resultado, sem regras de negócio
- <b>Loan Restructuring:</b> Deixou de existir; ciclo de vida do empréstimo passa a ser gerenciado inteiramente pelo <b>Loan</b>
- <b>Servicing:</b> Visibilidade ainda baixa sobre o futuro do serviço; possível separação da gestão de installments; calculadora de subs saindo em breve; histórico de renegociações precisa ser migrado (citado por Rafa Macedo como importante para auditoria)
- <b>BSP Contracts:</b> Serviço em processo de migração de infra para a Fintech — código não mudou, apenas infraestrutura
- <b>Redução geral de serviços:</b> Meta de ir de \~400 para \~250 aplicações. Já em andamento com migração de auto-ECAD, seguros, consignado e benefícios (\~80 serviços)
- <b>Motivação principal:</b> Reduzir carga cognitiva, simplificar ecossistema e facilitar orquestração de tarefas de IA em múltiplos repositórios

### Bloqueios

- <b>Conhecimento de gravame escasso nos times:</b> Com a extinção do time original de Collaterals, nenhum remanescente tem domínio do processo — precisa-se definir quem dará suporte
- <b>Incerteza sobre o futuro do Servicing:</b> Ainda não está claro se será reescrito, fragmentado ou apenas enxugado
- <b>Dependência de fundos em Servicing e Loan:</b> Deve ser removida, mas ainda existe — dificulta separação limpa de responsabilidades
- <b>Horizonte de decisões nebuloso:</b> Muitas discussões sobre o futuro dos serviços ficaram em segundo plano devido a constantes reestruturações de times e mudanças de foco — dificultou tomada de decisão
- <b>BSP Contracts aguardando migração:</b> Time em transição para a Fintech — ações sobre o serviço dependem dessa conclusão

## Transcrição

<line speaker="A">
Opa!
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
O bom é que a gente cobrou a tarde.
</line>

<line speaker="A">
E aí, galera, tudo bom, cara?
</line>

<line speaker="B">
Eu vou abrir pra pegar minha filha no palácio.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="B">
E aí?
</line>

<line speaker="B">
Eu chamei pra gente trocar uma ideia já pra gente ver esse negócio da...
</line>

<line speaker="B">
Eu não sei até onde você já tinha avançado alguma coisa nesses problemas todos aí, na investigação.
</line>

<line speaker="C">
Não, não tive tempo, cara.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="C">
Eu estou acompanhando a iniciativa.
</line>

<line speaker="C">
Eu sei que vai rolar uma espécie de força-tarefa, de pente fina, toda a jornada de CCB, CCB Mãe.
</line>

<line speaker="C">
e aí eu estou encarando como parte desse trabalho até agora, mas mergulhar nesse tema a fundo eu comecei de fato hoje ali Porque também estou bem absorvido no contexto de reestruturações e de...
</line>

<line speaker="C">
Então eu estou equilibrando os pratos aí.
</line>

<line speaker="B">
Eu acho que a ideia é a gente dar uma olhada no pedifílico, Opletem tudo.
</line>

<line speaker="B">
Eu comecei o mapeamento ali, então se você quiser olhar o documento lá, não aquele último que eu mandei da...
</line>

<line speaker="B">
Do logo ali, mas existe um outro que eu mandei, que é um compilado de tudo que existe desde o começo da iniciativa, né?
</line>

<line speaker="B">
Vou dar uma olhada ali.
</line>

<line speaker="B">
Mas eu acho que o principal daqui é a gente tentar entender É...
</line>

<line speaker="B">
Hoje vi alguns erros, algumas falhas de arquitetura no meio do caminho, por vai e voltas aí, né?
</line>

<line speaker="A">
E aí Uhum.
</line>

<line speaker="B">
Então, gerando problemas aí, né?
</line>

<line speaker="B">
Eu acho que são dois pontos cruciais que eu tenho identificado.
</line>

<line speaker="B">
Um é basicamente contra a gente, né?
</line>

<line speaker="B">
O fluxo ali está meio...
</line>

<line speaker="B">
Mais ou menos, né?
</line>

<line speaker="B">
Deveria conseguir gerenciar melhor o CCB-Mãe por fluxo de assinatura e parece que não está funcionando tão bem.
</line>

<line speaker="B">
Inclusive tá girando até...
</line>

<line speaker="B">
Gerou até desembolso sem assinatura do garantidor?
</line>

<line speaker="B">
Muito bom.
</line>

<line speaker="A">
Eu soube.
</line>

<line speaker="A">
Soube.
</line>

<line speaker="B">
E aí a gente tem o outro ponto ali que é o gravame, que tem vários pontos sendo feitos também.
</line>

<line speaker="B">
Esse talvez seja o mais grave, que é...
</line>

<line speaker="B">
A gente está desenvolvendo, gravando.
</line>

<line speaker="B">
E tem um momento que a gente está dando baixo, não gravando e sem o contrato estar quitado.
</line>

<line speaker="C">
Sem o cartão, né?
</line>

<line speaker="B">
Isso aí, é que tá sem essa CBM, sabe?
</line>

<line speaker="C">
Sem a CCB mãe inteira, nada dela determinado.
</line>

<line speaker="B">
E aí por isso que...
</line>

<line speaker="B">
Por isso que eu aponto ali daquele leite, né?
</line>

<line speaker="B">
Eu acho que a gente tem que devolver para o longo a regra de pode ou não pode dar baixo com gravame, né?
</line>

<line speaker="B">
Colátero, até o interito ponto ali, né?
</line>

<line speaker="B">
Por mim, daria para deixar a Collateral batendo lá no banquinho para fazer a baixa.
</line>

<line speaker="B">
Mas só que assim, ele é um serviço burro que no máximo ele está orquestrando o reclamo.
</line>

<line speaker="B">
Sabe...
</line>

<line speaker="C">
Sim.
</line>

<line speaker="B">
tentativa de rodar um evento.
</line>

<line speaker="B">
Tipo, quem decide se pode ou não pode, deveria ser o Loan, né? Loan deveria ter a regra desse processo.
</line>

<line speaker="C">
Mas lembre que antes não existia isso nem em Loan, era a própria BSP quem...
</line>

<line speaker="C">
Quem se autogerenciava ali, até escutando eventos de Loan.
</line>

<line speaker="B">
Ok, o...
</line>

<line speaker="B">
O BFP colateral.
</line>

<line speaker="C">
Isso.
</line>

<line speaker="C">
Aí, a primeira iteração da correção desse problema foi isso nascer em coláteras.
</line>

<line speaker="C">
Agora a gente está indo para a lua, Andi.
</line>

<line speaker="C">
O que... Beleza.
</line>

<line speaker="B">
Eu acho que...
</line>

<line speaker="B">
Eu acho que ficaria melhor centralizar as regras ali, sabe? A regra sobre o contrato, né? O que deveria ser? Ele deveria dar baixa, não dar baixa, liberar...
</line>

<line speaker="B">
É mais fácil de a gente... Porque se ele não se receber, tem um monte de componente envolvido.
</line>

<line speaker="B">
E cada vez que a gente coloca uma regrinha espalhada em algum local, a gente perde visibilidade do que realmente está fazendo no negócio.
</line>

<line speaker="B">
E aí eu queria concentrar em dois componentes só, basicamente.
</line>

<line speaker="A">
Sim.
</line>

<line speaker="A">
Sim.
</line>

<line speaker="B">
Concentrado no BSP Contra, que tem um fluxo de assinatura, né?
</line>

<line speaker="B">
E concentrar no ONS, que é a representação do...
</line>

<line speaker="B">
do empréstimo, né?
</line>

<line speaker="B">
A BSP Collateral é um serviço burro que eu apenas deveria fazer a baixa e registrar o processo, seja da baixa ou registrar o gravando.
</line>

<line speaker="B">
E o banquinho lá com a parte burocrática do B3 que tem envolvido.
</line>

<line speaker="B">
De resto, cara...
</line>

<line speaker="B">
Deveria ser tudo gerenciado por ele.
</line>

<line speaker="A">
Tem que...
</line>

<line speaker="B">
Você vê algum ponto aí?
</line>

<line speaker="A">
É...
</line>

<line speaker="B">
E a sua experiência aí?
</line>

<line speaker="C">
Eu acho que o que me preocupa, ou o que eu tenho para considerar, é até fora de código e meio fora de arquitetura também, tá?
</line>

<line speaker="C">
Mas é o seguinte...
</line>

<line speaker="C">
Primeiro é o KT leal disso.
</line>

<line speaker="C">
É um problema que hoje eu vi que acabou acontecendo em coláteros. Coláteros é um serviço que estava sem aula, era assim.
</line>

<line speaker="C">
o time inteiro de...
</line>

<line speaker="C">
Acho que o nome do time era Collaterals também, ou era Repossession?
</line>

<line speaker="B">
A hipossexia.
</line>

<line speaker="C">
Algo assim.
</line>

<line speaker="C">
Teve um desband, a gente não tem acho que nenhum remanescente mais aqui das pessoas.
</line>

<line speaker="C">
Sou o Reginaldo.
</line>

<line speaker="C">
E aí, essa esteira nova de alto longe, ela estava dando muito problema.
</line>

<line speaker="C">
Na hora de atrelar o colato, ele é um empréstimo. Porque ele estava ficando atrelado, por exemplo, só a CCB mãe, ou só a Loan Group, e não estava ficando atrelado.
</line>

<line speaker="C">
Aí você recebe as filhas e isso causava muito refluxo na hora de fazer sessão.
</line>

<line speaker="C">
A gente ainda tem uns problemas assim, do contrato ele...
</line>

<line speaker="C">
De demorar para o gravame ficar no coláter ou para o coláter ficar em todos os contratos e ele ser cedido.
</line>

<line speaker="C">
Mas, aí, Como...
</line>

<line speaker="C">
consequência disso o time de long management assumir o rep de colaterals Então...
</line>

<line speaker="C">
São os maintainers ali do projeto.
</line>

<line speaker="C">
mas ninguém entende de fato aquele negócio Boa, aí chegando onde eu quero chegar.
</line>

<line speaker="B">
A gente vai matar o serviço colateral, tá?
</line>

<line speaker="B">
Tinha um outro fórum que a gente estava discutindo e a gente vai unificar ele com o Asset, né?
</line>

<line speaker="B">
Então vai ser só um único serviço de asset mesmo, e aí dentro eu tenho, de certa forma, um asset, que é um caso de colátero, que ele está amarrado a um contrato e eu não posso fazer nada com ele, dentro do processo.
</line>

<line speaker="B">
Mas eu acho que isso vai ficar para o segundo momento.
</line>

<line speaker="B">
É só para você saber que, porque no final, cara, o serviço é a mesma coisa, né? A gente dividiu e não faz muito sentido.
</line>

<line speaker="C">
Boa, acho que tirar coláteras dessa esteira vai reduzir um pouquinho desse problema, dessa barreira de entrada, mas o pessoal ainda não conhece muito de gravame ou de...
</line>

<line speaker="C">
o de baixa do próprio gravame também né E aí a gente vai precisar fazer um trabalho para eles conseguirem dar suporte nisso ou...
</line>

<line speaker="C">
dividir que essa parte vai ser trabalho num outro time, que eu não sei qual é.
</line>

<line speaker="B">
Então, mas é que tá...
</line>

<line speaker="B">
Não precisa conhecer o processo de gravame. Esse que é o ponto. Estou tentando tirar essa complexidade de colátero.
</line>

<line speaker="B">
Inclusive, tirar essa complexidade de longo. A pessoa só tem que saber que o contrato foi finalizado e eu preciso dar baixa no gravando.
</line>

<line speaker="B">
Como que é o processo de abafo e gravame? Não precisa saber isso, está uma regra lá em long que ele segue o fluxo, né? Quem?
</line>

<line speaker="B">
Quem faz o fluxo de baixa é o Bsp coláter.
</line>

<line speaker="B">
E aí deixar o serviço que o BSP colar um pouco mais cru em termos de regras.
</line>

<line speaker="B">
né É...
</line>

<line speaker="B">
que ele só recebe uma requisição, executa o processo e devolve o resultado.
</line>

<line speaker="B">
Claro, não é instantâneo, um síncrono, acaba sendo assíncrono.
</line>

<line speaker="A">
E aí E aí E aí Tem...
</line>

<line speaker="B">
Mas no final fica mais fácil para quem está gerenciando longs aí, né? E eu próprio escolho.
</line>

<line speaker="B">
O parênteses em si, né?
</line>

<line speaker="B">
E aí essa parte do gravame a gente vai deixar com quem está assumindo a parte de banking, ou seja...
</line>

<line speaker="B">
Deixar o serviço mais cru ali, né?
</line>

<line speaker="B">
Na verdade ele vai ser só um adapter, né?
</line>

<line speaker="C">
É o que colateras faz hoje, né?
</line>

<line speaker="C">
Plugar no momento da quitação e avaliar não só o contrato, mas todo...
</line>

<line speaker="C">
o arranjo em volta dele, né? Contrato, loan group...
</line>

<line speaker="C">
E o cartão de crédito.
</line>

<line speaker="C">
Tenho medo.
</line>

<line speaker="B">
E aí E aí E aí isso deve simplificar para quem está dando manutenção nesses contextos aí, né?
</line>

<line speaker="B">
Acho que não precisa se preocupar com...
</line>

<line speaker="B">
Como funciona o gravame é apenas que eu preciso dar baixa no gravame, né?
</line>

<line speaker="C">
É, só de estar em Lua, eu acho que já vai dar uma simplificada pra galera.
</line>

<line speaker="C">
Então...
</line>

<line speaker="C">
Boa.
</line>

<line speaker="C">
Hum...
</line>

<line speaker="B">
Outra coisa a mais aí que você vê?
</line>

<line speaker="C">
Aí, cara, é um ponto que eu mesmo estou tendo muita dificuldade quando tem conversas de fazer as coisas em pós-originação.
</line>

<line speaker="C">
Que é... Antigamente...
</line>

<line speaker="C">
ou antes pelo menos de 2026 existiam muitas conversas de assim qual que vai ser o futuro de service A gente vai matar e quebrar esse serviço.
</line>

<line speaker="C">
O Lohan vai morrer e aí vai para a Lohan restruturing esse contexto. Agora já se fala que Lohan restructuring é que vai morrer.
</line>

<line speaker="B">
E aí E aí E aí E aí Tchau.
</line>

<line speaker="C">
Tá entendendo onde eu quero chegar?
</line>

<line speaker="B">
Fui.
</line>

<line speaker="C">
E aí a gente está falando agora de que, por exemplo, esse negócio vai ser parte de LOA.
</line>

<line speaker="C">
Então, Está definido que, por exemplo, o roer vai continuar na cesteira, vai continuar sendo a porta de entrada para a pós-originação e vai...
</line>

<line speaker="B">
E aí E aí Sim.
</line>

<line speaker="B">
É a representação da entidade do empréstimo.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
Dentro da Credizis, todo o ciclo de vida do empréstimo está gerenciado pela Loan, tá? Loan Restrict deixa de existir, tá?
</line>

<line speaker="B">
Eu E passa a ser um serviço de...
</line>

<line speaker="B">
Não lembro agora o nome.
</line>

<line speaker="B">
Tem que ver lá o Edu, o que o Edu tinha visto lá, mas é um long restock Acho que seria Collection Platform ou alguma coisa assim, mas...
</line>

<line speaker="A">
Hum, tá.
</line>

<line speaker="B">
...recentralizado ali, não lembro agora exatamente, tá?
</line>

<line speaker="B">
Mas assim, long restruct deixou de existir, tá? A gente deve dar uma enxugada nesse processo.
</line>

<line speaker="B">
Service é o que a gente tem menos visibilidade ainda, tá? Esse É...
</line>

<line speaker="B">
Eu não tenho certeza se quebrar em vários serviços, tá?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Ou se a gente reescreve a aplicação, mas apenas enxugando uma parte. Eu não quebraria um monte de micro serviço.
</line>

<line speaker="B">
E sim...
</line>

<line speaker="B">
Talvez vá separar toda a parte de gestão de installment, separado de gestão do contrato, aí a gestão do contrato passa a ser só long, não tem mais esse service.
</line>

<line speaker="B">
E aí eu monto serviço só para ter a parte de installment mesmo, que é essa parte que no final do dia tem uma produção muito absurda de batch.
</line>

<line speaker="B">
Billing já está separado, teoricamente. Eu não vejo tanta coisa para separar em service não, em si. É que tem muita coisa misturada ali hoje por causa que tem o...
</line>

<line speaker="B">
O portal, o MDObservice, misturado junto com os rótulos, E...
</line>

<line speaker="A">
E isso é.
</line>

<line speaker="B">
E, sei lá, me parece que às vezes... Tem a calculadora de subs, que está saindo de lá para mim agora, logo, logo, né?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Então assim, não vai sobrar muita coisa lá, né? A gestão do contrato vai para longe, o que vai sobrar é o STALMAT, e aí STALMAT é uma outra aplicação só para STALMAT, eu acho.
</line>

<line speaker="B">
Não sei, eu não vejo tantas grandes mudanças ali. Claro, é uma mudança grande, deixa que é escrita, né?
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Pensa em alto nível, tá? Não é nem o foco principal aqui, mas reestruturação tem uns requisitos específicos ali.
</line>

<line speaker="C">
que hoje a gente guarda, por exemplo, um retrato do histórico de Renegues ali dentro de Servicing também.
</line>

<line speaker="C">
Isso nasceu primeiro lá, depois em Loan Restructure, a gente foi mantendo retrocompatibilidade.
</line>

<line speaker="C">
E o Rafa Macedo já falou da importância disso para fins de auditoria.
</line>

<line speaker="C">
Acho que parte do esforço vai ser desidratar esse histórico também para outro lugar.
</line>

<line speaker="C">
Além disso, tem uma perninha de fundos ali que ainda precisa, que ainda existe em servicing, que é uma espécie de dependência ali.
</line>

<line speaker="B">
E se a gente deveria ter removido a dependência tanto de long quanto de service e de qualquer coisa relacionada a fundo, né?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Eu acho que a gente pode ter ali quem que é o owner daquele contrato, né?
</line>

<line speaker="B">
Mas a gente deveria tentar tirar essa dependência o máximo possível. É só a gestão do contrato. Quem está gerenciando o fundo não interessa muito.
</line>

<line speaker="C">
Exato, exato.
</line>

<line speaker="C">
Mas era mais nesse ponto assim do...
</line>

<line speaker="C">
Todas essas conversas de mudança, de refacto, acho que Então, tendo um foco diferente, ficar um pouco em segundo plano ali com mudança de tanta gente e tanta maneira de desenvolver que...
</line>

<line speaker="C">
que aí ficou difícil ver o horizonte pra tomar essas decisões assim, sabe mas dado que Loa então vai ter um lugar ainda Eu acho que a gente pode seguir, sim.
</line>

<line speaker="C">
Dando esse contexto todo, eu estou falando isso porque, por exemplo, semana passada foi falado de essa parte de reestruturação começar em servicing.
</line>

<line speaker="C">
sabe, aí eu não sabia o futuro disso aí pra falar, ó, isso é uma boa ideia, isso é uma má ideia E logo o Low Application, acho que é um dos maiores aqui, né?
</line>

<line speaker="B">
É, então, o tempo é...
</line>

<line speaker="B">
Começar isso é meio complicado, mas...
</line>

<line speaker="B">
Eu vou dar uma olhada para ver o que você está falando nessa parte aí, tá?
</line>

<line speaker="B">
Mas assim, sobre o LoL, cara, LoL a gente deve manter, tá?
</line>

<line speaker="B">
Cara, o máximo que talvez pode acontecer...
</line>

<line speaker="B">
Mais para frente com o LOMS, é apenas ser renomeado ao serviço.
</line>

<line speaker="B">
Porque pode ser que ele abranja mais coisas como, por exemplo, seguros e outras coisas que não seja necessariamente só... Mas assim, isso é só uma ideia explicante, né?
</line>

<line speaker="B">
Mas...
</line>

<line speaker="B">
Que nem o Loapliquês, né? Loapliquês tem seguros também.
</line>

<line speaker="B">
Né?
</line>

<line speaker="B">
Só que está lá como longos. Era para renomear o serviço para application. Só que o esforço de renomear é alto e não vai trazer um ganho tão grande nesse momento para a gente.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
E aí Agora é o Dimash Kovács, porque até então ele não era tão core assim, até consignado e auto-act novo, né?
</line>

<line speaker="C">
Pelo menos é um dos mais gordos.
</line>

<line speaker="B">
Ele não era tão importante.
</line>

<line speaker="B">
Se dá qualquer espirro lá, já parou a operação.
</line>

<line speaker="B">
Mas tudo bem, faz parte do processo.
</line>

<line speaker="A">
É o Bekostanin.
</line>

<line speaker="B">
Ai, da...
</line>

<line speaker="B">
Mesmo com essa volumetria aí, ainda não considera serviço crítico pra gente. A volumetria ainda é extremamente baixa comparando baseline do mercado.
</line>

<line speaker="A">
Sim, sim.
</line>

<line speaker="B">
Então dá pra escalar a multiplicação ainda.
</line>

<line speaker="A">
Boa.
</line>

<line speaker="A">
E aí, caras, que...
</line>

<line speaker="C">
Beleza, acho que dá pra gente seguir na linha do que se desenhou ali. Aí é decidir se vai ser feito via Loan mesmo, dentro de Loan, ou se Loan vai orquestrar colaterals.
</line>

<line speaker="B">
Então...
</line>

<line speaker="C">
O dado que vai matar coláteros, se o plano é matar coláteros, Certo.
</line>

<line speaker="B">
Estou pensando em tirar o colátero daí já porque a gente vai matar ele. E aí a gente volta para esse tema quando a gente voltar para a Asset.
</line>

<line speaker="B">
Acho que tentar não colocar mais coisas dentro do colátero, porque esse sim...
</line>

<line speaker="B">
Esse com certeza a gente...
</line>

<line speaker="B">
vai unificar.
</line>

<line speaker="A">
Então, Tchau.
</line>

<line speaker="C">
última pergunta então essa toada de matar serviços e encerrar isso aí é mais pra gente Consegui consertar entre aspas, né? Muitas aspas aqui. Consegui equalizar um pouco mais A lei de Conway dos serviços, dado que mudou tanto a squad, mudou tanta gente, ou...
</line>

<line speaker="C">
É algo numa linha só de ter menos microserviços mesmo.
</line>

<line speaker="B">
Eu nunca passei a pensar na lei de conta.
</line>

<line speaker="A">
Isso sumiu, assim, tá?
</line>

<line speaker="B">
Da redução, é assim.
</line>

<line speaker="B">
Isso, acaba se relacionando um pouco, tá?
</line>

<line speaker="B">
Mas o meu mindset é de matar serviço, diminuir ecossistema e reduzir complexidade de carga cognitiva do desenvolvimento.
</line>

<line speaker="B">
A gente tem muitos serviços fragmentados, É...
</line>

<line speaker="B">
Cada um fazendo um pedacinho da mesma coisa. Né?
</line>

<line speaker="B">
E isso meio que está espalhando, né? Cara, a gente quer o MaxiGem, mas a gente não precisa de 500 aplicações.
</line>

<line speaker="B">
Ah...
</line>

<line speaker="B">
Não tem justificativa para isso. O time é cada vez menor porque a gente consegue entregar cada vez mais coisas com...
</line>

<line speaker="B">
Bom dia.
</line>

<line speaker="B">
Então, quanto mais microserviços eu tenho, mais complexo vai ser gerenciar isso.
</line>

<line speaker="B">
Tá?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
E não só isso, tá? Mais complexo é eu orquestrar uma tarefa de IA em múltiplos repositórios ao mesmo tempo.
</line>

<line speaker="A">
Seixas.
</line>

<line speaker="B">
Arly, então...
</line>

<line speaker="B">
Por exemplo, cara, tem uns casos muito bons de sucesso aí que eu tenho acompanhado, cara.
</line>

<line speaker="B">
Empresas que estão usando, não é o caso que a gente vai usar, múltiplos monoréporas de cotas, né?
</line>

<line speaker="B">
Vai ser caro.
</line>

<line speaker="B">
Projeto que são 4, né? E são múltiplos monorrepos e aí já consegue gerenciar tudo de uma vez só.
</line>

<line speaker="B">
Hoje a gente tem tantos repositórios aqui, tantos endpoints diferentes, configuração de lá, configuração para lá, SQS diferente, banco de dados diferente, cara, que no final do dia...
</line>

<line speaker="B">
Eeeeeee Nem a gente entendia. Imagina pedir para a IA entender.
</line>

<line speaker="A">
é originação mesmo, eu me perco ali Hum?
</line>

<line speaker="B">
E tal, a gente tá reduzido pra caramba, tá? Então, só pra ter uma ideia, a gente tem quase 100 pessoas de serviço que vão morrer aí, né?
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
com a migração de auto-ECAD que já está no finalzinho ali, e seguros.
</line>

<line speaker="B">
Né?
</line>

<line speaker="B">
Aí...
</line>

<line speaker="B">
Consignado, tombando muitos meus contratos para longo também, tá?
</line>

<line speaker="B">
A gente deve matar mais uns 30 serviços também que estão relacionados a...
</line>

<line speaker="B">
aconselhado do leque do sistema antigo.
</line>

<line speaker="B">
Tá?
</line>

<line speaker="B">
Aí a gente vai...
</line>

<line speaker="B">
É... reestruturar é ter se passando salário também.
</line>

<line speaker="B">
E isso aí vai fazer com que a gente mate o restante dos outros 80 serviços de benefícios.
</line>

<line speaker="B">
Ou seja, cara, a gente deve enxugar ali, né?
</line>

<line speaker="C">
E aí E aí E aí 80 serviços para rodar aquele antecipo de uma parcela juros zero é complicado Uhum.
</line>

<line speaker="B">
e ir para 250 aplicações, mais ou menos.
</line>

<line speaker="B">
É ridículo, é muita coisa.
</line>

<line speaker="B">
Então assim, a gente deve seguir aí para reduzir esse quarte serviço, tá?
</line>

<line speaker="B">
Dá para reduzir mais ainda, tá? Mas esse é o que a gente tem mapeado até o momento.
</line>

<line speaker="B">
Fora home, que tem que fazer migração, vai demorar, e autofim também, que daria para matar mais alguns também.
</line>

<line speaker="B">
Mas a gente vai deixar para depois também.
</line>

<line speaker="B">
Então, sim, essa questão de diminuir a quantidade de serviços está muito relacionada com a carga cognitiva e a complexidade que a gente criou.
</line>

<line speaker="A">
Beleza.
</line>

<line speaker="B">
E aí sim, uma vez que a gente faz isso, a gente consegue organizar os times melhor por contexto, né?
</line>

<line speaker="B">
Também.
</line>

<line speaker="C">
Eu vi que a minha alternativa para resolver os problemas em coláteros, quando acontecia, quando não achava lá o colátero, era o time assumir o repo de coláteros, porque não existia mais um time dono daquilo ali.
</line>

<line speaker="C">
Complicou aqui.
</line>

<line speaker="C">
É beleza então, né?
</line>

<line speaker="C">
Próximos passos então, a ideia é que isso vire um backlog ali para as pessoas, os staffs ali do canal, isso vai para os times.
</line>

<line speaker="B">
Eu acho que a gente vai executar de ponta a ponta, tá?
</line>

<line speaker="B">
Lógico que não vai pra time nenhum, tá?
</line>

<line speaker="A">
Bom, e não vai ser em quatro meses também.
</line>

<line speaker="B">
Tá, acho que a gente vai ver.
</line>

<line speaker="B">
Não, não vai ser quatro meses, né?
</line>

<line speaker="B">
Acho que a gente tem que colocar já pra processar ali, tá?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Eu acho que esse ponto do gravame é um ponto importante para sair de cara, tentar organizar isso.
</line>

<line speaker="B">
E ali depois ir para a parte de BSP Contracts, né?
</line>

<line speaker="B">
que é reorganizar o serviço para Para gerar os contratos de CBMAN de forma mais consistente.
</line>

<line speaker="B">
Ali dá um tempinho ali porque o time está migrando para a Fintech.
</line>

<line speaker="B">
Então a gente está descontinuando o serviço do PSP Contracts E ele foi migrado para a Fintech.
</line>

<line speaker="A">
Caramba!
</line>

<line speaker="B">
Até.
</line>

<line speaker="B">
O que ele está lá não faz sentido, né?
</line>

<line speaker="A">
Só infra.
</line>

<line speaker="B">
O serviço é o mesmo ainda, tá? Não mudou nada de código, tá? Só está mudando a infra de um ambiente para o outro, né?
</line>

<line speaker="A">
Tá certo.
</line>

<line speaker="B">
Tanchó?
</line>

<line speaker="B">
Acho que é isso. A gente vai se falando no canal ali, a gente meio que tenta quebrar as tarefas, a gente...
</line>

<line speaker="B">
Se organizando.
</line>

<line speaker="A">
Tá bom.
</line>

<line speaker="A">
Fechado então, valeu aí Aurélio Obrigado pelo tempo, cara Valeu.
</line>

<line speaker="B">
Deixa eu moler o chá, chá não.
</line>
