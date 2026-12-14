---
title: Alinhamento de Frentes de Funding ‣
date: 2026-07-13
datetime_madrid: "2026-07-13 14:59"
datetime_brt: "2026-07-13 09:59"
source: notion-meeting-notes
notion_page_id: 39ced3be185b80dfae14d517739d7d6f
notion_url: "https://app.notion.com/p/39ced3be185b80dfae14d517739d7d6f"
series: Avulsa
type: Alinhamento
language: PT
topics: [Funding & Fundos, Kanastra, People & Times]
people: []
has_summary: true
has_transcript: true
transcript_words: 5273
raw: _raw/reunioes/2026-07-13_alinhamento-de-frentes-de-funding/notion-739d7d6f.md
raw_id: reu-2026-07-13-alinhamento-de-frentes-de-funding
---

# Alinhamento de Frentes de Funding ‣

## Resumo

### Tarefas
- [ ] Aurélio socializar com a equipe o material sobre Canastra e os pontos que precisam ser resolvidos antes da migração de API
- [ ] Unificar roadmap de otimização de sessão com automação da Canastra, aproximando Rodrigo, Elisa e Aurélio na discussão
- [ ] Revisar roadmap de otimização de sessão para priorizar evoluções com Canastra identificadas por Aurélio
- [ ] Abrir nova frente de trabalho para correções do EndBank (Fincor) com headcount adicional dedicado
- [ ] Definir staff dedicado e liderança técnica para as frentes de otimização de sessão e correções (não compartilhado com collections)
- [ ] Sentar com Igor para entender questão de capacidade/headcount
- [ ] Avaliar colocar frente de contingência Cobana como iniciativa dentro de Catelió entre Q3 e Q4
- [ ] Iniciar movimento de redução de bancos, começando com saída do Bradesco - conversa com Erika
- [ ] Implementar checkpoints mensais sobre temas de funding e loan com Erika, Margulis e equipe
- [ ] Realizar discovery no segundo semestre de 2026 sobre exportar plataforma de servicing e funding como SaaS para EndBank
### Progresso
**Catelió**
- Time tem 3 desenvolvedores trabalhando em entregas de OPEX e CAPEX até final do ano
- Entregas estratégicas em andamento incluem self-healing e outras features
- Time atende manutenção de LOA, carteira, billing e funding
- Decisão: não mexer no time no curtíssimo prazo, manter foco em entregas atuais
**Otimização de Sessão**
- Projeto focado em melhorar fluxo de cessão do caminho do dinheiro desde CD até fundos finais
- Já entregue: melhoria de gravame para CD
- Em andamento: conciliação de estoques entre Creditas e fundos em tempo real
- Identificada sinergia com frente da Canastra levantada por Aurélio
**Integração com Canastra**
- Aurélio mapeou pontos que precisam ser resolvidos: ajustes na calculadora, visibilidade de motivos de pagamentos divergentes
- Canastra migrará fundos para nova plataforma com integração 100% via API (sem arquivos KNAB)
- Nova plataforma permite cessão e baixa de parcelas individuais com retorno em tempo real
- Necessário sincronização entre Canastra, Creditas e CERC antes de processos de cessão
- 60-70% da originação passa pelos fundos da Canastra
**Melhorias EndBank (Fincor)**
- Escopo inclui: IOF complementar, calculadora, inclusão de motivos de baixa nos KNABs
- Impactos esperados: redução de headcount, redução de retrabalho manual, melhoria em fechamentos mensais
- EndBank ainda não fechou 2025 devido a divergências de informação
- Iniciativa é enabler para savings de até 120 mil por mês
- Trará dados corretos de saldo devedor para controladoria
**SaaS para EndBank**
- Visão de exportar plataforma de servicing e funding como SaaS para EndBank
- Decisão: ainda distante da realidade atual (services é sistema legado)
- Plano: discovery no segundo semestre 2026, execução como meta para 2027
- EndBank começará migração para Função em breve com contrato de um ano
### Bloqueios
**Dependência de Fornecedores**
- Risco de depender de fornecedor único (Cobana) para emitir todos os boletos e Pix
- Tema não priorizado há tempo, mas representa risco significativo
- Necessário avaliar integração direta com bancos ou contingência
**Confiança na Canastra**
- Preocupação sobre continuar tendo problemas com Canastra mesmo após melhorias
- Aventada possibilidade futura de ter administradora própria
**Capacidade de Recursos**
- Staff atual compartilhado com collections não será suficiente
- Necessário staff dedicado e liderança técnica exclusiva
- Catelió precisa completar entregas estratégicas antes de liberar recursos
**Processos Manuais e Retrabalho**
- Muitos ajustes de KNAB feitos manualmente
- Baixas que não funcionam geram investigação manual via e-mail
- Problemas grandes de fechamento mensal com EndBank por divergências de valores
- Calculadora incorreta causa divergências em fechamentos e auditorias

## Transcrição

Tá quente aqui. E vai começar a descer a onda de calor agora. Onda de calor. E essa semana vai fazer frio.
o calor do inferno aqui e de repente acho que foi no sábado ou na sexta, choveu gelo
Caraca, ah, do granizo mesmo? Puxa, o meu granizo, assim, cara, durou 10 minutos, né? Mas, assim, cara, eu ando do inferno e eu não sei como é que caiu o gelo. choveu gelo, não sei como como que é possível isso?
A reentrada na atmosfera é praticamente... Calma.
Aqui é free color, free color.
Bom dia pessoal bom dia bom dia e lembram de quando praticamente nevou em São Paulo uns anos atrás Ah, vira e mexe tem um, assim, que cai muito, né? Fica tudo branco. Parecia que tava nevando.
Eu lembro de acordar em São José com tipo 2, 3 graus, isso eu lembro, isso foi... E meu apartamento, ele não tinha nada, ele era um gelo, parecia uma geladeira. Acho que eu nunca passei tanto frio na minha vida.
Acho que sim, né? Quer puxar na luz, Igor?
Eu acho que é só para socializar, porque estamos aqui vendo esse momento lindo. A gente estava analisando várias frentes, Margulhos, Aurélio, nos times ali de portfólio, mais especificamente dentro da estrutura de funding. embora não só dentro da estrutura de fãs, a Elisa e o Rodrigo trabalharam no material e aí depois dá para eles acho que enviar compartilhar com o pessoal aqui
com todas essas frentes que a gente tem, e aí na semana passada a gente começou a conversar para entender qual é o tamanho dessas frentes, essas frentes têm alguma sinergia, não tem sinergia? E aí a gente entendeu que pra gente conseguir fixar uma conclusão de todos esses temas era importante a participação do Margulis e do Aurélio.
Pra gente validar, se o que a gente tem em mente depois da análise que a gente fez tá fazendo sentido, né? Eu acho que vale a Elisa e o Rodrigo compartilharem aqui na tela e também mandar o link do material. E a gente dá uma passada por ele aqui com gosto Só para complementar aqui, fazer o link Ele tem bastante a ver, Margulhos, com a história do...
do Fincor ali, o Service Hub que a gente tava conversando, então começou ali, né, a thread, e aí depois a gente foi puxando e foi vendo que tinha muito mais coisas interligadas A gente ficou, como a Manolo disse, achou por bem colocar todos na mesma mesa e discutir juntos, porque no final são quase que as mesmas pessoas trabalhando nos temas.
a gente precisava colocar ordem, acho que a gente tem uma proposta boa para mostrar aqui, mas é bom todo mundo estar ciente e aí conecta também com o nosso querido Aurélio aqui e o assunto da canastra. Mas vamos lá. Vocês querem apresentar o que a gente lê aqui? Não entendi. Vamos compartilhar, a gente passa rápido, aí fica depois o material, quem quiser passar detalhadamente o material fica de consulta.
é porque são nove páginas eu vou passar pelas nove é eu não sei se faz sentido passar por catalhau eu acho que eu acho que o catalhau é só para trazer aqui A gente ainda tem bastante coisa, tanto de OPEX quanto de CAPEX, até o final do ano. E que hoje a gente tem uma estrutura de três desenvolvedores nessa frente.
e que, provavelmente, a gente tirar a capacidade de algum desses três DEVs aqui de Cateleó para ir para outra frente, vai ser bastante difícil, quase impossível. Então, qualquer outra frente que a gente falha aqui, que a gente vai ter que rampar, vai ser difícil a gente conseguir mexer nesse time de Cataleão específico para rampar outro tema. A gente teria que ser um pouco mais criativo, talvez.
E aqui só para deixar bem claro, a gente vai mexer no catelió, mas não no curtíssimo prazo, esse que é o ponto. A gente precisa de um tempo, e eu acho que é esquarta basicamente, ou boa parte dele. Para terminar, algumas entregas estratégicas, entre elas o self-healing e algumas outras features que a gente está no forno aqui para sair. Com elas...
a gente entende que teria segurança de movimentação, então o pedido aqui é vamos segurar um pouco o capacete do cataleão aqui, porque faz sentido no curto prazo aí depois no médio prazo a gente redescute Pode até fazer parte do plano, contar com esses recursos daqui a um tempo. Mas, nesse momento, a gente prefere alocar os recursos aqui para terminar o que a gente está fazendo e aí sim.
ter segurança, porque é, vocês sabem muito melhor do que a gente, é uma etapa em um contexto crítico, então é importante que a gente consiga atender bem a manutenção aqui, e aí... a gente tem que preparar essas coisas para conseguir fazer isso. É, e esse time ali não dá manutenção só de funding, né, só para lembrar, a gente tem um time que é o time de LOA. Tudo relacionado a LOA servicing...
A questão da carteira, billing, funding, está nesse time desses três desenvolvedores. É uma última missão cuidando de tudo isso.
Bom, mas acho que pode passar para os temas agora. Aí otimização de sessão, aí hoje todo mundo já tem um pouco com o texto horário, não sei se tem tanto. É um projeto focado em como a gente melhora todo o fluxo da seção do caminho do dinheiro, né? Então, desde que ele nasce nesse CD, passa ali pelos fundos intermediários até chegar no fundo final.
E o nosso objetivo é ter menos capital parado por algum problema operacional no processo. Então, conciliação de estoque, algum problema ali. de sistema também, que impede que aquilo ali seja cedido. E aí é aqui que a gente começou a ver que tem coisas em comum com o que estava ali no que se trouxe da canastra.
Hoje a gente está já num pedaço, chegando ali, a gente começou no começo da esteira, então a gente já entregou uma melhora de gravame, que dava problemas para CD, os contratos, porque eles não estavam com gravame. Já melhoramos, já conseguimos entregar isso e agora a gente está começando uma parte de conciliação de estoques entre acreditas e os fundos. Então, eu falo que é mais ou menos um microgerenciamento ali dos fundos, mas para a gente garantir.
de o que a gente mandou pra eles, de arquivo de KNAB, que a gente mandou de informação, eles refletiram lá e a gente conseguiu ter esse acompanhamento pra gente conseguir, cada vez mais, ter os contratos. cada vez mais parecidos e não tem problema de seção. Aqui eu detalhei melhor um pouco o que são cada iniciativas, eu não sei se faz sentido entrar em cada uma, mas a gente está nessa parte aqui.
da conciliação em tempo real causa raiz visível para o contrato bloqueado Eu acho que aqui vale até, Aurélio, a gente pegar com você O pessoal acessou o material, aquele material que você compartilhou comigo Eu compartilhei com o Rodrigo, com a Elisa também
Mas acho que vale você socializar com a gente aqui em alto nível o que você levantou, porque quando a gente viu o seu material e a gente estava discutindo na semana passada... nos pareceu que tem uma sinergia otimização de sessão e essa frente que você tava trazendo da canastra e que na verdade aqueles pontos que você trouxe que antes da gente chegar na PI
teriam que ser resolvidos, são pontos que a gente já tinha levantado aqui, mas que talvez não tivessem no topo da priorização e que talvez essas frentes elas pudessem ser unificadas. a da canastra e a otimização de sessão, com uma visão de roadmap, mas para a gente afirmar isso, acho que seria legal ter a sua visão do tema canastra ali, o que você desbravou, como é que está o assunto.
está olhando para alguma coisa, algum fundo que não está na canasta, tá? É importante estar no radar dessa informação, tá? O processo da canasta, a gente está tentando otimizar. o processo de sessão de forma automatizada, sem precisar dos arquivos KINAS. Não só o processo de sessão, mas também o processo de conciliação, que é o destoque ali. E o que acontece também é tudo via API.
E aí sim, existem alguns pontos aqui que a gente precisa, que tem talvez sinergia, que são calculadora, existem alguns pontos de cálculos ali que parece que a gente não está... Eu não entrei a fondo nesse detalhe do porquê, tá? A nossa calculadora aqui está devolvendo informações em termos de composição, né?
da parcela, de forma diferente do que os fundos reconhecem, precisaria ser ajustado. E o outro era... visibilidade de por que uma parcela não foi paga, ou por que ela foi paga mas foi um valor diferente, se rolou negociação ou não rolou negociação, coisas que acontecem no nosso processo aqui, fica registrado lá em serviço, que beleza, a parcela custava 200, mas depois ela foi paga com 150, e essa informação está lá escondida dentro do Recupere.
ou escondido em algum processo, e isso não vai automaticamente pro processo de sessão, né? A gente tem que garimpar, né, automaticamente, manualmente, esse processo pra comunicar ao fundo de porquê que existe a divergência. Então ele estava nesse processo aí, dessa garantia que os fundos que estão na ganáxia conseguem fazer essa securização de forma automatizada, tá?
Provavelmente deve ter mais algum detalhezinho pequeno, mas os macros são esses aí, tá? É, acho que tem um detalhe importante aqui, talvez, que seja aquela questão... da ordem que as coisas acontecem, porque às vezes a gente vai baixar uma parcela e fazer uma sessão ao mesmo tempo e aí quando você vai fazer a sessão, a visão do contrato já não é mais a mesma, né? Porque a gente faz a sessão hoje com uma foto da visão que a gente tinha às oito da manhã.
Se no meio do caminho acontecer uma renegociação ou qualquer coisa dessa parcela, uma parcela do contrato, isso dá erro na sessão. Então, acho que tem que repensar um pouco essa forma como a gente faz isso. Mas imagino que fazendo por API a gente desater as conciliações e tudo isso, esses retornos em tempo real, provavelmente ajudaria.
Isso, deixa eu só comentar, faltou um ponto aí, me lembrando, tá?
Eu preciso fazer a conciliação, mas eu estou fazendo por essa exceção, que tem valores diferentes. Aí eu já girei o arquivo do KNAB em uma certa foto, mas aí meia hora depois eu já dei baixa uma parcela. Ou seja, já vai estar divergente do que eu estou comunicando.
Tem um trabalho da Canastro aqui, junto com a CERC. para garantir que a gente esteja sincronizado com tudo que está na Canastra e tudo que está na CERC. Então a gente vai ter algum tipo de processo, a gente vai desenvolver alguma aplicação interna nossa aqui que vai coletar essa sincronização da Canastra e isso meio que vai ser o gatilho para dizer se a gente pode fazer conciliação
daquele contrato, ou se a gente deveria esperar uma hora para fazer a conciliação, porque eu estou no processo de sessão ainda, ou se eu deveria fazer o processo ao contrário, ou seja, eu não posso fazer uma sessão porque eu acabei de comunicar abaixo de uma parcela.
Ou seja, eu preciso garantir que a CERC e a Canastra devolvam que está sincronizado antes de eu dar início no processo de sessão. Por quê? Porque se eu começo a sessão, aí vai estar divergente no valor que está lá. Então, tem uma etapa aqui de sincronização envolvendo canastas, crevitas e cerqui aqui, tá? Para garantir que a gente esteja...
se comunicando com tal mesma foto do contrato.
Essa é a parte mais crítica do processo, do projeto.
É aí um ponto aqui que uma coisa que a operação sempre traz é que a canastra às vezes fala assim a gente processou e aí quando a gente vai ver eles não processaram nada então a gente mandou lá uma parcela baixada e eles falaram que receberam e não receberam.
Eu não sei se isso também está nas coisas dessa API que resolveria, ou se eles ainda iam melhorar essa parte também do retorno da informação quando recebeu. É, porque aqui o que a gente estava olhando agora é mais para a gente conseguir entender o que eles estão fazendo lá do lado deles e a gente garantir que o que a gente enviou tenha sido recebido.
A gente viu de uma forma correta ou não, para garantir que as duas coisas estão iguais. Mas eu não sei se a API, eles falaram algo, ou se não tem isso em plano, de que vai ficar melhor ou não. A gente vai continuar tendo esses problemas, possivelmente.
É pra ficar melhor, tá? Assim, só pra...
a plataforma que a gente está conectado hoje, que é via arquivo KNAB, ela tem todo o processo ali de sincronização, de abaixo dos parcelos, mas acaba envolvendo muito processo manual interno deles. para garantir que ela funcione. Então, existe delay, existe falha de processo, existe uma série de problemas aí, né, que faz com que a gente não esteja securarizado, tá?
O projeto dentro da Cagnac vai envolver migrar os fundos que a gente tem para uma nova plataforma que eles já tem lá. A gente não é beta tester dessa plataforma, já é usado por outras. outras empresas, tá? Pior que eles comentaram. E essa outra plataforma, ela não usa arquivo Kinavi mais, tá? A integração é tudo via API. Então, nesse processo de API, a gente consegue fazer baixa de uma única parcela de uma vez, individualmente, uma sessão de um único contrato individualmente, eu posso fazer tudo individualmente, ele é sensável.
Então, a cada medida que eu vou fazendo o processo, eu já tenho retorno. Eu já tenho o retorno, se ela foi concluída, não foi concluída, se deu erro, se deu divergência, a própria IPA já vai retornar essas informações para a gente. Então por isso que nesse ponto aqui, se eu tiver com alguma iniciativa que envolva eu tentar resolver os problemas da canastra...
Na atual integração com eles, significa que tudo que eu tô fazendo tá aqui, provavelmente vai deixar de ser feito, ou seja, eu tô desperdiçando meu tempo aqui, né? Eu deveria talvez estar focando só em fazer o processo da API funcionar, porque qualquer processo que fizer aqui, ele vai ser descartado, né?
Porque são duas plataformas diferentes. É, aqui não é focando só na... É na canastra um pouco, porque ele é o principal, porque ele tá no meio, né? Ele é o que mais atrapalha o caixa ali. A gente vai olhar para todos os fundos, todos os estoques, todas as coisas.
Mas eu acho que como ganho, isso da canastra tem muito mais. Aí Margulies, vocês estão falando besteira aqui. Eu acho que para melhorar todo operacional, que hoje é o nosso principal ofensor, é a canastra. A API resolve muito mais a dor aqui do que talvez essa entrega aqui Porque a gente estava focando no Kinabizão que seria mandado e dando problema
O ideal é a gente eliminar a troca de arquivos no geral, seja com endbank, seja com canastra, seja com hangar, é esse caminho que a gente deveria seguir. E depender cada vez menos, inclusive porque a gente faz coisas na mão, a gente faz ajustes de KNAB na mão, a gente faz algumas coisas na mão que não deveria acontecer, retornos que a gente tem que trabalhar na mão.
E é o exemplo que o Aurélio colocou de colocar o motivo da baixa, então, enfim, são vários trabalhos que a gente está fazendo aqui que já iam ajudar a resolver. mas que levam ao caminho ali que a gente quer de não ter mais arquivos sendo trocados. É, mas só um detalhe, tá, Fábio?
todos os administradores juntos, né? Não, concordo, concordo. Só pra gente gravar, sabe, nesse ponto. Não, concordo, eu começarei com a Canassa, até porque o EndBank, provavelmente, vai, provavelmente não, vai migrar de singa pra função, sabe? Então, eu acho que a gente tem que ir com calma, um por um, um por vez.
Era isso que eu ia retomar até. O que eu lembro que a gente tinha falado desse programa que tá andando, que é a otimização de sessão, é que o nosso foco ia ser na canastra. que é o fundo intermediário, que esse é o ponto que o quanto mais rápido isso acontecer e o dinheiro voltar mais nos impacta, não que o resto não seja importante.
Mas eu lembro que a gente tinha como direcional primeiro tratar SCD e os tempos, né, a canastra. Pensando nisso, me parece fazer muito sentido a gente fazer essa unificação desse roadmap e revisitar as coisas. ao invés de abrir mais uma frente em paralelo, né, a gente também já vinha falando dessa questão de troca por API etc e que a troca por API é...
Ela é um ponto final de excelência ali, mas que ela por si só, se outras coisas no meio do caminho não forem ajustadas, só vamos trocar a tecnologia do problema. Então essas duas frentes para mim fariam muito sentido. a gente unificar e aí começar a aproximar Rodrigo, Elisa, o Aurélio nessa discussão com a Canastra pra gente ter um roadmap de produto, como vamos fazer, como a gente vai organizar o time.
para executar e com o apoio do inventorinho do Aurélio, do ponto de vista técnico. Posso fazer um parêntese aqui, mais do que antes? Eu não acho que a gente deveria focar, eu acho que a gente tem outros problemas além desse da canastra. da integração com canais que a gente precisa resolver. Por exemplo, inclusão dos motivos das baixas dos KNABs no EndBank é super importante, isso gera um retrabalho absurdo. Arrumar a calculadora, que hoje tá...
Eu acho que aí tem outro, eu acho que é assim, primeiro passo, a gente tinha quatro frentes em discussão, só pra trazer pra todo mundo, otimização de sessão que é o projeto que está em andamento, três ou quatro, já me perdi A gente tinha as melhorias na integração com a Indiebank, tanto de coisas regulatórias, bugs e afins e, na verdade, quatro, a gente tinha a questão...
da Canastra, que o Aurélio está andando, e a gente tem a visão futuro, S.A.S. para conectar serviço e funding nosso. com o endbank. A gente vai passar pelos quatro. A primeira proposta é otimização de sessão e automação com a canastra, a gente unificar no mesmo roadmap.
e na verdade a gente revisitar esse Roadmap de otimização de sessão para a gente priorizar essas evoluções com a canastra que o Aurélio já começou a endereçar. Aí a gente ainda tem outros dois temas para discutir. a resolver as coisas com o endbank e a evolução de servicing funding para um SAS do endbank também.
Só vou fazer um comentário rapidinho que faltam 9 minutos aí, eu concordo também com a direção, só uma dúvida, quantos por cento da nossa sessão é para canastra?
Hoje a gente deve fazer a maior parte para o canal, porque o que acontece? Tudo que é consignado vai para o End Bank, então estamos falando ali mais ou menos metade da nossa originação Vai para o Endbank, para ir para o Endbank tem que passar pelos tempos. Depois o nosso, o grosso do volume de alto vai para o Alto 12. Alto 12, na verdade, acho que é Angá com Baicoval.
não seria, mas um ponto importante é que a gente tem feito muitas movimentações de retirada do handbank. para enviar para outros fundos. Então, pelos tempos devem passar 60% a 70% da nossa originação passam pelos tempos. que são caráter. Beleza, valeu!
E é onde tem a maior dor, porque fica indo e voltando o contrato, é uma loucura, o que a gente faz é maluco, tá? Bom, aí a gente tem outros dois temas, um que rolou chamado Fincor, né? E o time já tinha levantado projetos, redcount, afins, todo o escopo que tem a ver com IOF complementar, questão de basento... Calculadora...
os ajustes, beleza, aí a nossa proposta é que esse a gente mantenha e a gente vai precisar de headcount adicional para colocar essa frente a gente... Diferente da dacanastra que a gente consegue colocar em algum lugar a gente não encontrou uma sinergia que precisaria abrir uma frente e que tem impacto direto para você né Margolis.
E aí até te ouvi um pouco, eu não lembro se eu vi em algum material, qual que é a tua expectativa com essa frente, é redução de SLA, redução de headcount? em funding ops, tem um impacto ali que você quer mensurar também? Tem redução de headcount, porque a gente começa a fazer sessões mais, não são sessões como baixas, mas corretas
sem retrabalho, porque hoje tem muito retrabalho mesmo, e o retrabalho é manual. Por exemplo, uma baixa que a gente faz e que ela não dá certo, a gente tem que tratar na mão. Como que isso volta? Volta via e-mail. Aí vem uma investigação para ver o que está acontecendo, então, tem um trabalho grande Temos muitos problemas de final de mês, de fechamento de mês lá no End Bank também?
por conta de valores que não batem, e eles não batem por quê? Porque a nossa calculadora está errada, a forma como a gente calculou os contratos está errada. Então, a gente chega no final de mês e tem muita divergência. entre o que a gente tem aqui, o que tem no EndBank, então fica um trabalho nosso aqui de controladoria, de funding com o EndBank para conseguir entender os números do que está acontecendo, principalmente em tempo de auditoria, fechamentos de semestre.
É o que a gente sofreu bastante agora, para vocês terem uma ideia, a Andy Bank ainda não fechou 2025, tá? Não fechou, dado essa divergência enorme que a gente tem de informação. Essa melhoria, inclusive, traria um impacto muito positivo para a controladoria, porque a gente teria dados corretos de saldo devedor.
com as quebras de amortização e juros, onde eles estão fazendo isso tudo na mão, tudo na raça. Enquanto que teve de amortização em um contrato, então tem acho que vários pontos ali, acho que redução de risco. melhoria de processos com redução de headcount e velocidade com que a gente trata as coisas No outro material, a gente fez um exercício lá, o Magulis tentando botar número também nisso Tem um aspecto regulatório aí que o Magulis trouxe, de ajustes mesmo
E é que a iniciativa seria um enabler para uns savings até de quase 120 mil por mês. A gente está falando de... Basicamente, nesse cidadão.
é bastante relevante. Não é ela por si só, mas ela é o primeiro passo para isso acontecer.
e aí aqui depois aqui a gente tem um tanto tem tem algumas lideranças né compartilhadas e tal acho que o ponto principal aqui é entender que a gente Dado essas duas frentes da otimização de sessão com a Canastra e essa de correção, a gente vai precisar de um staff dedicado, hoje o staff que a gente tem está compartilhado com collections, isso não vai funcionar.
tá pelo tamanho de coisas que a gente tem aqui a gente precisa de uma liderança técnica dedicada que aí a gente tá imaginando aqui o que vai fazer em termos de pessoas que tem dentro da estrutura Mas, minimamente, o staff dedicado e mais os devs ali, a gente vai ter que pensar para essa frente. Aí, depois, a gente senta com o Igor para entender essa questão do capacite.
E o último ponto que era a questão de como a gente exporta a nossa plataforma de serviço e de funding como um SaaS para o rendimento. Acho que esse é um desejo de todos nós, adoraríamos, mas a gente também acha que a gente está um pouco distante ainda dessa realidade. Tanto por services ser um sistema muito legado.
arquiteturalmente falando e afins é quanto questões de segurança envolvidas aqui e tudo mais então para esse tema a sugestão aqui que a gente traz é que a gente aproveite agora o segundo semestre de 2026 para se debruçar num plano de discovery, tanto com negócio, endbank, aqui não é só tecnologia, a gente tem que discutir uma série de coisas, governança dessa frente.
para, de fato, colocar energia em executar no ano que vem, como uma meta mais para 2027.
alinhado, não acho que é alguma coisa que é para hoje, de qualquer forma tudo que está nesse time que vai focar em melhorias de impacto para o End Bank, elas são mandatórias para a gente chegar onde a gente quer chegar. Lá no futuro, de repente, em 2028, a gente ter isso. O Hedge Bank vai começar uma migração, muito em breve, pro Função. Vou fechar um contrato ali de um ano.
E acho que vão ser algumas etapas, uma é ir corrigindo tudo que precisa ser corrigido, vai funcionar melhor, acho que a gente vai eliminar um monte de dores dos dois lados, tá? E aí eu acho que a gente consegue ganhar um fôlego para depois ir para esse segundo passo que é o sonho que a gente tem aqui, inclusive, acho que vale a gente inclusive...
entender uma outra possibilidade, vamos pensar aqui tudo que a gente está fazendo com a canastra e a gente continua tendo problema no futuro, que pode acontecer, eu colocando aqui, eu não confio 100%. Acho que na Canastra confiam na gente, mas não confiam lá 100%, mas de repente do sonho ainda a gente ter a nossa própria administradora, tá? E não depender mais de Canastra, a gente faz a nossa própria.
Então, também se iria um movimento, o que a gente faria com a Handback, que seria um tipo de administrador deles, a gente poderia ser o administrador dos pontos também.
É, eu acho que a gente tem que ter algumas agendas, entender um pouco o que seria isso. Mas com isso, se a gente chegar num consenso de tudo que a gente passou... A gente continua com o plano que é basicamente abrir mais uma frente de trabalho só Só entre aspas, né, tem bastante coisa nessa frente de trabalho Que é corrigir as questões com o End Bank, que já estavam levantadas aí
A gente absorve a questão da canastra como uma revisão de roadmap na otimização de sessão. O último de Cateliol, por enquanto, se mantém dessa forma e só lembrando aqui que a gente não passou por um tema que está me preocupando. que é a questão da contingência ou a gente integrar direto com os bancos no lugar do Cobana, tá? A gente já falou várias vezes dessa frente.
o quanto que a gente corre risco de depender hoje de um único fornecedor para emitir todos os nossos boletos e piques, e a gente ainda está com isso porque a gente não conseguiu priorizar. é diante de tudo que a gente tá falando ou a gente entende em algum momento que a gente usa cateleó para priorizar essa frente do cubana
Ou, de novo, a gente vai passar mais um ano escorregando esse tema e correndo risco.
é uma decisão que vamos ter que tomar eu confesso que me preocupa bastante esse tema tá porque é aquele tipo de assunto que só surge quando dá problema. E aí alguém falou pra gente que a gente ainda não resolveu isso. E quando o problema vem disso aí é que é grande. A minha sugestão nisso aqui era a gente avaliar...
colocar como uma iniciativa dentro de Catelio no próximo semestre, entre Q3 e Q4.
A gente pode discutir com calma, vocês sabem já a minha posição sobre isso, a gente tem um mandato de redução de Catedral, então eu não vejo problema em fazer, mas desde que seja um spin-off do Catedral. A gente, no momento adequado, retira os recursos necessários para fazer isso. E aí, a gente... Está tudo certo. A gente coloca os recursos alocados com clareza do objetivo.
um pouco e faz é mas vou voltar no ponto que a gente começou a reunião tem um e todo mundo que sabe né não vai tem um com os steps mandatórios que o ateliê precisa cumprir no curtíssimo prazo. E aí a gente pode entrar com esse foco depois disso, e aí é uma questão pragmática de alocação de recursos.
Aí a gente vê onde coloca, como é que nomeia e dá clareza. Mas eu queria voltar lá na cidade da gente, atuar ainda um, dois meses aí no Caterió. pra resolver umas pedras, quebrar umas pedras que tem ali e aí sim, a gente prioriza, aí a gente coloca os nomes certos e tá tudo tranquilo.
É, só lembrando que eu acho que tem que estar acontecendo paralelo aí, se a gente priorizar isso, é a história de talvez diminuir um banco. que aí eu acho que isso aí tem que ser ele tocar do time do Rafa, enfim, do pessoal, aí o Margot talvez falar com a Erika, porque aí também se a gente resolver integrar com o banco, o ideal é que não fosse os três, a gente pudesse diminuir esse volume.
Eu acho que dá para a gente diminuir pelo menos um, sabe, sair do Bradesco. Acho que sair do Bradesco é algo meio óbvio e a gente pode colocar esse esforço para isso. Acho difícil a gente... sair do Itaú também, só se a gente saísse do Santander, que Santander é só a extra onde eu consegui nada. O mundo ideal seria ir tudo para o Itaú, mas tinha uma questão lá...
da S-Tour de Consignat, que a gente não conseguiu fazer no Itaú, né? Eu não lembro agora o que que era. Mas isso aí a gente poderia começar a tocar no Paralelo, né? É, isso aí eu acho que eu já posso puxar com a Erika da gente começar esse movimento de...
de sair do Bradesco, porque o Bradesco eu acho que são uns cris, né? É, são umas 40 contas, é isso que eu tô falando, acho que tem que ir acontecendo se a gente vai ficar pendurado por um pneu dali. bem grande é só só os que diz mas é muito e a minha sugestão aqui se vocês concordarem bom além da gente seguir entender comigo aqui capaz de movimentos e afins para esta peça outra frente
naquela monthly que a gente, eu participei de uma com a Erika, Margulhos, etc. Eu acho legal a gente trazer um status dessa visão como um todo. A telhota assim, essa frente de Cobana vai ficar lá para frente, o que a gente já precisa de ajudar agora? Definir quais são os dois bancos, etc, para lá na frente a gente estar preparado.
Então, essa frente da canastra, etc, a gente juntou aqui. Então, ao invés da gente ter uma agenda, a minha sugestão, se vocês concordarem, claro é, ao invés da gente ter uma agenda que é o foco, otimização de sessão... Na verdade, a gente faz mensalmente um checkpoint dos temas de funding e loan com a Erika, Margulhos e afins. Pra gente se manter alinhado nessa visão geral.
Valeu pessoal.
