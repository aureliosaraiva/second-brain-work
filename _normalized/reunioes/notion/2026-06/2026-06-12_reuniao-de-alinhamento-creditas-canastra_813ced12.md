---
title: Reunião de Alinhamento Creditas-Canastra ‣
date: 2026-06-12
datetime_madrid: "2026-06-12 18:59"
datetime_brt: "2026-06-12 13:59"
source: notion-meeting-notes
notion_page_id: 37ded3be185b8087b20dd156813ced12
notion_url: "https://app.notion.com/p/37ded3be185b8087b20dd156813ced12"
series: FUP Kanastra
type: Externa/Parceiro
language: PT
topics: [Kanastra, Funding & Fundos, Backoffice]
people: [Thiago, Fabio, Daniel Gonçalves]
has_summary: true
has_transcript: true
transcript_words: 6713
raw: _raw/reunioes/2026-06-12_reuniao-de-alinhamento-creditas-canastra/notion-813ced12.md
raw_id: reu-2026-06-12-reuniao-de-alinhamento-creditas-canastra
---

# Reunião de Alinhamento Creditas-Canastra ‣

## Resumo

### Tarefas
- [ ] Thiago e time interno enviar payloads e retornos de erros da API para análise e melhoria dos fluxos de comunicação
- [ ] Realizar sessão ao vivo na próxima semana entre as três partes sobre os quatro fluxos (renegociação, remédio de ativo, baixa de ativo e reabertura de parceiro)
- [ ] Daniel processar internamente os termos e condições do serviço Super Clients do Institui (aguardando envio do Lauro)
- [ ] Criar tabela de classificação contábil e garantir clareza com Everton e o time de contabilidade
- [ ] Jonathas incluir no próximo alinhamento para detalhar lançamentos contábeis
- [ ] Thiago concluir conciliação de 2 a 3 milhões de contratos pendentes no Tempos 2 até terça-feira
- [ ] Marcar reunião entre time operacional (Deu, Rafa, Marcos) e Thiago para mapear requisitos do dashboard
- [ ] Rafa agendar conversa com Thiago sobre dashboard (aguardando disponibilidade)
- [ ] Destravar extrato de cotista da CETIP para auditoria da Deloitte referente ao AndBank (31/12)
- [ ] <mention-user url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c"/> alinhar com Fábio na segunda-feira sobre desenvolvimento e integração
- [ ] Marcar reunião recorrente entre Aurelio, Fábio e times técnicos após alinhamento inicial
- [ ] Adicionar mais recursos ao time para reduzir dependência de Thiago em processos manuais nos próximos 30 dias
### Progresso
**Atendimento e Integrações CERC**
- Realizada reunião produtiva com time de produto, tecnologia, profissional e atendimento
- Institui ofereceu serviço Super Clients com SLA de 50 minutos, já em contato com Daniel
- Identificado que retornos da API são muito genéricos, planejada melhoria para incluir detalhes (contrato, motivo, seção)
- Problema com CEP persiste mesmo após remoção da obrigatoriedade no payload
**Pagamento de Despesas**
- Plataforma aberta para todos os times, testada com sucesso
- Times conseguem subir despesas, acompanhar trajetória até pagamento e exportar comprovantes
- Ganho de 2 a 3 dias úteis no processo de faturamento
- Fluxo ajustado: portfólio envia bases, faturamento processa, inconsistências ajustadas no mês subsequente
**Acesso à Plataforma**
- Acesso liberado ontem para Isa, Bruna, Flau e Ruba
- Objetivo de reduzir necessidade de reclassificações posteriores
**Crosscheck de Carteiras**
- Processo será mais automatizado no lado da Canastra usando banco de dados interno
- Alexandre e Lucas compartilharam detalhes do processo atual (semi-automático)
- Banco de dados é D-1, ideal seria ter check antes do envio
**Valide e Conciliação**
- Erros de fim de maio sendo resolvidos, correção aplicada, reflexo esperado para segunda-feira
- Meta estabelecida: manter valide em 1% do PL (atualmente oscilando entre 13 e 18 milhões)
- Tempos 4 ajustado, sem mais contratos de venda de ativo pendentes
**Dashboard de Acompanhamento**
- Desenvolvimento iniciado para acompanhamento em tempo real de contratos
- Será entrega parcial iterativa, começando com venda de ativo
- Criação de tabela para registrar retornos da CERC (logs atuais expiram em 15 dias)
- Prazo estimado: 20 dias para estruturação de base de dados
**Plano Estrutural 90 Dias**
- Times técnicos envolvidos em ajustes estruturais
- Preparação para migração de fundos para Orchestrator
- <mention-user url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c"/> mapeando internamente com materiais do Fábio e documentação de API
### Bloqueios
**Problemas de Conciliação Recorrentes**
- Valide em 13-18 milhões (10% do fundo e crescendo), muito acima da meta de 1%
- Tempos 2 e Tempos 4 com problemas de conciliação há vários dias
- Time fazendo sessões sem enxergar carteira completa
**Reclassificação Contábil**
- Problema recorrente de classificação incorreta de despesas
- Exemplo: lançamentos do Serasa entrando em "consultoria" em vez de conta específica
- Balancetes recebidos no 3º dia útil, mas reclassificações manuais necessárias até 5º-6º dia útil
- Proposta: times sugerirem classificação no módulo de despesa antes de enviar à contabilidade
**Sobrecarga de Processos Manuais**
- Alta dependência de Thiago para processos manuais
- Thiago respondendo às 23h devido ao volume de trabalho
- Necessidade urgente de mais recursos nos próximos 30 dias (além da solução estrutural de 90 dias)
**Problemas Técnicos de Estoque**
- Dashboard puxa do banco de dados interno, mas export do TechHub puxa de tabela analítica do BigQuery que apresentou problemas
- Descasamento entre bases causando dificuldade de visualização para analistas
**Auditoria AndBank**
- Trocas entre AndBank, PwC, Canastra e Deloitte se prolongando há 2 meses
- Deloitte precisa de extrato de cotista da CETIP referente a 31/12
- Auditoria do banco bloqueada até resolução

## Transcrição

Fala pessoal tudo bem? Tudo bom? Desculpa, estava em outra chamada. Oi pessoal, boa tarde, desculpa, boa tarde. Olá, Kaiken. Eu vou começar puxando aqui do nosso lado tá e a gente teve a gente fez um trabalho aí nessa semana de pegar todos aqueles pontos que a gente mapeou e começar a desenhar prazos pra eles, tá? Principalmente pro...
para os pontos de curto prazo, então o Thiago e o time interno aqui se debruçaram muito em cima disso. E a gente gostaria de passar que ponto a ponto é isso, né, Guerrão?
Boa, eu posso puxar aqui, eu não preparei nenhum material executivo, tá turma? Mais um Word aqui para os Bullet Points, para atualizar as notícias que a gente teve. ao longo dessa semana sobre cada tema, vou compartilhar meu tema aqui e ele passa a contar para todo mundo.
Se puder dar um zoom aí ajudaria. Bora! Toma! Eu acho que onde a gente vai mais gastar energia na discussão de hoje é nesse primeiro ponto. Então gostaria de deixar mais para o último, os respostas eu vou passar mais rapidamente aqui, tá? Começando sobre atendimento certo.
E a gente teve um folcástico certa essa semana, constituímos lá o time de produto, o time de tecnologia, o time profissional, o time de atendimento. O Pablo participou com a gente da escola. Um call bem produtivo, né? Ficou alguns shoo-doos do nosso lado, alguns shoo-doos do lado deles. Pontos principais aqui.
Eles estão em contato com o Daniel aqui, com o nosso time de comercial, que eles ofereceram um serviço lá de Super Clients, que eles chamam, para um atendimento especializado. diretamente com a diretoria, do instituiu, etc. Onde o SLA já tem 50 minutos, a gente já tá em contato com eles para completar esse serviço.
E, em paralelo, a gente ficou contigo de enviar os payloads e os retornos que a gente recebe deles via API, pra gente saber como melhorar esses fluxos de comunicação. para, na ponta final aqui, que vai impactar tanto o dashboard quanto as melhorias de longo prazo para ter aquela conciliação em tempo real dos ativos na sede.
Como é não, mas pelo que eu entendi lá sim, os retornos já são enviados, certo? Isso, a gente vai pegar todos os erros que a gente tem, Fábio, isso a gente já fez aqui do nosso lado, tá? Indireita já está bem em cima disso, para enviar para eles quais são os erros que a gente está recebendo E lembra de comentar, os retornos não são muito efetivos do lado deles
são erros bem genéricos e a gente quer mudar isso, a gente quer algo mais detalhado, qual que é o contrato, qual que é o motivo do erro, qual que é a seção que o contrato pertence, é um erro tipo, deu erro. Então, né, esse é um pote de melhoria que vai ter do lado deles lá no setor para a gente. Tá bom. Se você quiser complementar algo mais ali também.
Não, pode ir, é que de fato o erro a gente sabe que dá, mas tá bom, vai ter evolução, acho importante assim, mesmo sem evolução. Sabendo que deu erro, é já tentar ir atrás da correção, por mais que... Porque a gente não sabe quanto tempo vai demorar isso aqui dar certo, não dá pra esperar Sim, sim, perfeito
Eu vou entrar mais nesse detalhe, para não ser falado contundente, e a gente também marcou com eles, vão ter horários fechados, mas para a semana que vem. A gente vai fazer uma sessão entre as três partes aqui assistidas, dos quatro fluxos que a gente tem. De renegociação, de remédio de ativo, da baixa do ativo e de reabertura de parceiro.
Fazer uma sessão ao vivo ali pra eles, mostrar quais reclamam que a gente é sério. E aí a gente vai selecionar contratos que a gente sabe que vai dar erro. Vou mostrar pra eles pra eles conseguirem atuar. E a ideia é que eles mudem estruturalmente para a gente não continuar tomando esses erros.
Um ponto que eu esqueci de colocar aqui foi da questão do CEP, né, Fábio, que a gente comentou com eles, que mesmo que no payload não seja mais obrigatório e a gente não está enviando mais o CEP, a gente continua tomando esses erros. e se eles precisam ajustar o lado deles, para que a gente consiga atualizar esses contratos e conciliar eles.
Eu acho que o call de certo foi isso, Dani, não sei se você tem algo a comentar, se evoluiu a questão da contratação. Ainda não, eu ia puxar isso que eu estava falando, não quis te interromper. O Lauro está para me mandar os termos e condições, tá? É algo que vai ter custo e a gente vai absorver...
Vamos processar internamente qualquer uso que a gente não sabe ainda e a gente compartilha com vocês também para a gente fazer aqui a quatro mãos.
Boa. Próximo ponto aqui pessoal, uma das dores que a gente tinha comentado era timings e como está o processo do pagamento das despesas, né? A gente já abriu a plataforma para todos os times, o pessoal testou semana passada nessa e está funcionando bem, eles estão conseguindo subir as peses, estão conseguindo acompanhar.
toda a trajetória da despesa até o pagamento, também estão recebendo os comprovantes via e-mail e conseguem também exportar esses comprovantes via plataforma. Acho que foi bastante a conciliação dos pagamentos aqui para o setembro, mais de um dia de faturamento ali do lado de vocês.
em relação ao pagamento das despesas nesse fechamento de maio ainda não ainda aí eu não sei qual o fluxo tá Tiago se você tá falando especificamente da parte de gestão ou do impacto na contabilidade Na contabilidade a gente ainda não notou, inclusive a gente pediu algumas reclassificações nesse fechamento. Do que exatamente, Kaique? Desculpa.
Não, eu não entendi se foi no prazo do pagamento das despesas ou se foi em relação a... A minha dúvida é, o fluxo está funcionando, os times de faturamento estão alinhados utilizando a plataforma, beleza. Como isso tem impacto no contábio ou não é para ter impacto no contábio ou é um sistema, então vocês estavam tendo problema de pagamento das despesas por algum motivo?
Pô, no contrário, Kaique, a gente conversou, acho que foi carinho, se eu não me engano, tá? Uhum. O alinhamento foi, a gente não vai precisar mais passar por aqueles prazos de doce com Jesus e de aprovação que a gente tinha com vocês. Eles vão poder emitir as MFs, vai subir diretamente da plataforma e em algum momento na trajetória ela passa pela aprovação do registro, a gente ganha de 2 a 3 dias úteis nesse processo.
Entendi. Não, fechou. Eu tava na conversa e aí pra todo mundo ficar na mesma página. O fluxo anterior é o time de portfólio aqui da Creditas envia as bases referentes à cobrança do agente de cobrança. E aí, o gestor tem cinco dias para fazer a validação e a gente tinha algumas questões em relação ao direcionamento dos e-mails e até o timing para essa validação para que seja...
reconhecido dentro do mês o que alinhamos é como esse fluxo não tem tantas idas e vindas como as bases elas sempre estão consistentes. A gente decidiu em portfólio envia as bases a gente faz o faturamento. Se por acaso tiver alguma inconsistência, ele é ajustado no mês subsequente. Tá? Perfeito. Mas é algo que a gente precisa de fato acompanhar porque também não pode ter muitos, eu sei que não tem, tá? Mas não pode ter muitos erros porque aí a gente começa talvez a perder o controle tanto do portfólio quanto vocês.
Sempre. Em algum momento na trajetória da despesa, que ela passa por aprovação do gestor, que é onde eu entro na análise, vou levantar o braço, caso eu ache alguma inconsistência. Mas quando eu coloco aqui times de faturamento é porque não tem só despesas de agente de cobrança, né? Tem N despesas ali dos prestadores de serviço, que eu sei que atrasava muito o pagamento, começou a atrasar de subir.
E agora com a plataforma eles mesmos conseguem subir, eles conseguem acompanhar, o pagamento é automático. Então, não era só exatamente disputos de argentino-ibográfico que eu estava comentando.
Me lembra que eles estão no fluxo de pagamento do módulo de despesa do TH? Isso. Tá bom.
Vamos ver o que você tinha para agradecer. Beleza!
Boa, sobre acesso à plataforma do Sim, que a gente conseguiu liberar ontem para o pessoal, tá? Eu pedi todos os relatórios ali que o pessoal utiliza. Confirmei com a Isa, a Bruna, o Flau, o Ruba, eles já estão conseguindo utilizar a plataforma, eu acho que isso vai...
para deixar de gerar isolamento no prazo de muito que a gente tem de coerência, que eles possam se puxar diretamente ali para o centro. onde entra, para que não tenhamos que reclassificar depois. Sim, havia um nicho de reclassificação das despesas, que vinha... Não, na realidade não...
Me corrija se eu tiver errado, tá, Tiago? Mas não tá em nenhum desses itens ainda.
A classificação das despesas que você comentou, né, Mariana? Sim.
Eu acho que vale colocar alguém no próximo do nosso time de computabilidade, o Jonathas que tá bem em cima aqui do... nos lançamentos do contato, para entrar mais no detalhe, assim. Boa! Deixa eu entender, hoje, eu sei que a gente já teve, a gente continua tendo o problema de...
reclassificação, a gente tem que classificar novamente, Kaique. Cara, sim, a gente continua tendo problema. A gente recebeu os balancetes no terceiro dia útil, esse mês, conforme a gente combinou. E aí a gente começa as nossas análises e a gente levantou...
alguns pontos lá para o quinto, sexto dia útil. Tem pontos em aberto ainda que o Jonatas não conseguiu fazer todas as reclassificações. E aí, como o nosso reporte é na segunda-feira, a gente optou por reclassificar manualmente aqui e pedir pra ele parar. Então, são esses pontos que a gente precisa ajustar.
Porque o ideal seria que a gente fizesse a análise, incorporasse aqui no nosso consolidado, fizesse os trabalhos relacionados ao nosso negócio. E não... avaliar se tipo claro um erro ou outro não não tem o menor problema estamos aqui para te ajudar mas eu acho que precisa ser um pouco mais tempestivo O Gainon coloca aí, Kaique, talvez tem um jeito mais simples aqui cara do que ficar
né, Sirivinda, é na hora de subir a despesa, quem sobe a despesa são vocês ou é o seu time aí de faturamento?
Essa pergunta é pra mim? Sim. Na verdade, não. Me corrija se eu estiver errado sobre o fluxo, tá? Aqui tem, acredita-se, tem vários times que cuidam de vários processos relacionados a TCP. Daria para esse time sugerir a classificação? Daria, daria. A gente pode montar um fluxo com os times internos e aí criar alguma métrica para que a conta contábil já seja impactada de forma correta, não tem problema. Porque aí eu abro um pedido de desenvolvimento aqui.
Eu acho isso bem útil. Lá no módulo de despesa, que é o módulo novo agora, você já coloca a sugestão de classificação, aí fica para o time aqui... validar do ponto de vista fiduciário e contábil do fundo, se aquela classificação faz sentido. Mas pelo menos a gente já recebe imput seu do que o inverso.
Está bom? Ótimo. E o fluxo normal não deveria ser ao revés? Fluxo... Como, Maria? O fluxo normal não deveria ser ao revés? Que o fundo classificada corretamente as despesas e não recebíamos as despesas corretamente classificadas? Só para entender como é o fluxo...
normal de la cotidiana. Veja, é que precisa entrar para qual é cada um das classificações, tá? Muitas vezes, Maria, não é necessariamente uma classificação... Cara, você pode ter duas classificações diferentes. Muitas vezes você tem uma classificação ambígua.
Eu tô partindo do pressuposto que são classificações ambíguas com vocês pela natureza das despesas de vocês. O que a gente pode tentar fazer é colocar que o time lance a interpretação dele antes de ir para a contabilidade. Porque o problema é que vai para a contabilidade a interpretação do time e isso não necessariamente está errado.
Entendeu? Isso é a interpretação lá do time de comprobabilidade. Mas valeu, Kaique, para a gente entender, por exemplo, algum que teve reclassificação. Kaique, foi de longe para nós. Sim, fala Kaique, porque eu acho que usam other, porque não sabem, usam other e logo temos que classificar a conta naturista correta, não? Sim, por exemplo, um que aparece sempre é...
Por exemplo, taxas de consultoria ou consultoria, os fundos não têm consultoria alguma. Então, um exemplo desse mês foi referente à negativação do Serasa. Tem uma conta específica que a gente direcionou vocês para esse custo ser alocado lá. E aí, foi o que a gente identificou, tem lançamentos do Serasa com as nossas bases aqui entrando nessa conta. Ah, entendi. Não, aí não faz sentido. É que na minha cabeça, as despesas são mais ou menos as mesmas todos os meses, né? Sim. Então, deveriam saber a classificação certa, não ir a créditos, créditos propor, lá claro.
A classificação, voltar ao fundo, o fundo classificado. Para mim, é como ensinar, fazer uma tabela de quais são as esperas do fundo e que as pessoas classificem bem, de uma vez. Maria, aí é precipitação minha, eu não tenho visão granular desse fluxo, a minha interpretação aqui é que...
você tinha ambigüidade, que claramente não é esse caso, tá? Aqui acho que até uma coisa mais simples de, cara, uma tabela e assim... Sim, então, Gainol, mais fácil, só coloca aí para a gente pegar e listar essa tabela e garantir com Everton lá, o time de contabilidade, que...
que eles têm essa listagem e essa clareza.
Boa, Thiago, esses são os itens que a gente mandou no grupo Creditas Canastra, tá? Eles estão lá também, mas eu posso repassar para vocês.
Beleza!
Beleza. Boa, dando continuidade. Continuidade. É o último ponto que eu tenho anotado aqui. Hoje. é o crosscheck diário das carteiras que o time de MMO de vocês fazem, tá? Eu entrei ali com o Alexandre e com o Lucas. A gente falou mais de uma hora aqui, eles me mostravam bem o detalhe do processo, exatamente como o...
que eu tinha comentado, é um processo semi-automático, né? Eu acho que do nosso lado vai ser até um pouco mais automático, dado que a gente já tem essas carteiras no nosso banco de dados. A gente consegue fazer todas as consultas e cheques que vocês fazem em Excel diretamente do nosso banco de dados aqui que é o Valendo, mais automatizado.
E basta, eu até toquei nesse ponto com o Neto, foi claro, o nosso banco de dados ele é D-1, né? A gente tem o check da carteira do dia anterior. se a gente consegue voltar, mas eu acho que o ideal é a gente conseguir criar algum cheque pelo processamento da carteira antes do momento do envio, né, pra gente ter certeza de garantir.
não tá enviando nenhum. É uma carteira que eu trouxe somente errado. E aí, Neto, se você quiser me contornear, ele tá aqui na resposta.
E eu tenho aqui talvez um ponto um ponto não mas alguns comentários adicionais para gente entender onde entra nesses pontos aqui mas eu troquei entre vai desde ontem basicamente mas um follow up daqueles erros de valide que foram do fim de maio que a gente trocou a primeira vez no 3 de junho que era para estar resolvido o dia 4 e hoje você comentou Tiago que não vai estar ainda resolvido.
Então hoje a gente tá com o Vali pegando o Tempos 2 de 17 e o Tempos 4 com o problema de o time há alguns dias fazendo as sessões sem enxergar a carteira, com problema de conciliação que também até o momento eles não tinham tido resposta um pouco mais cedo aqui.
Logo antes do almoço a gente teve um call. isso tá bem aberto. São problemas de conciliações que continuam se acumulando aí e mesmo com essas nossas conversas ongoing e a gente convalide que basicamente é 10% do fundo e crescendo, né? Boa, sobre o ponto, já deveria ter sido ajustado no dia 4 mesmo, então é um caso muito específico aqui desse esquema de venda de ativo.
Eu posso enviar o detalhe se você quiser, mas resumidamente, eu tomei erro ao reenviar e o pessoal teve que subir um código, então o Datatrix, para consertar. o dado e reenviar no sistema de pistolagem, que estava sendo feito hoje, mas hoje a gente teve os problemas de estoque, você já sabe, é um cotidiano perigo no grupo.
E o pessoal estava preocupado nisso, inclusive, tem uns 30 minutos que eles me disseram que já ajustou. Então, imagino que hoje tem que usar. Ontem eu... Mas tem pros dois hoje, a prece tá finalizada, então segunda-feira cê vai ver o reflexo e o vale de volta ali, né, pro que tava...
A casa dos 13, que eles não se lembravam. Sobre isso, inclusive, entrou em contato com a gente no Maceio, do Lito, do Igor, de certos assuntos de consideração. Eles me enviaram ontem, numa base, todas as sessões que estão presentes E a maioria era do tempo os três, tá? Cara, eu acho que terça-feira eu já consigo terminar de conciliar
vai diminuir mais uns 2 a 3 milhões de contratos que estão pendentes de conciliação dentro do tempo dos dois, tá? Tem os quatro, tinha uma sessão específica, eu já ajustei, não tem mais nenhuma. contrato de venda de ativo pendente de conciliação em 24, mas eu sinalizei no nosso time de tecnologia sobre esses pontos, cara.
Conseguiu diariamente porque não era pra gente continuar pegando esses erros aqui E estão cientes e estão atuando com melhoreza no processo aqui pra não acontecer mais, sabe?
Margulho, você tem mais algum detalhe do que a Bia estava sofrendo ali de erro? Eu entendi que não era um motivo só não, e que já tinha alguns dias ali. É isso, do teu lado mesmo. Eu entendi, consertou ontem, hoje deve a correção, então, se foi do Tempos 2, não é isso? Falando do Tempos 4 agora, aquele que a Bia falou, ah, estou recebendo da SCD e tive que ceder para o Andbank sem enxergar os ativos, já tem alguns dias que a gente está pensando no 4.
É, esse... não sei como vão colocar o jeito lá de vocês, eu tenho que dizer, foi a primeira vez que a Bia falou disso e foi agora também. Eu sei o que aconteceu, Taira. Se eu não me engano, os contratos que a gente adquiriu num dia não estavam constando no estoque. Eu simplesmente reprocessei o estoque, invalidei e eles estavam lá, e eu avisei a turma, tá?
Então ontem eles deveriam ter tido essa visibilidade sim desses contratos, hoje também normalmente tanto que tá só só para te dar mais visibilidade. Se os contratos não estão dentro do estoque que eu adquiri, minha posição de estoque, a quantidade de contratos e o valor que eu adquiri naquele dia, não vai estar casado com o meu caixa.
Então o analista de processamento ele me fala, cara, saiu 4 milhões aqui do meu caixa e não entrou nada no estoque, não houve nenhuma movimentação de aquisição, então não vou processar a carteira, se o meu analista não levantou a mão... porque eu sei que o estoque está correto, entendeu? Mais ou menos, né? Porque se foi a Bia que pegou e avisou vocês, então é sinal de que não teve um batimento aí no forçamento do estoque, né?
Não, é porque é mais detalhes um pouco que isso, tá? É...
Quando, assim, eu vou entrar mais no detalhe da coisa, a gente tem um dashboard para os analistas de processamento, eles vão ter que ficar baixando o estoque e somando os valores ali das posições e baixando o relatório de liquidação, etc. Um dashboard resumido ali com a posição do stock, quem entrou e quem saiu. Esse dashboard puxa direto para o nosso banco de dados. Quando você exporta o stock do TechHub, ele puxa de uma outra tabela analítica, que é a que deu problema hoje.
que é uma tabela do Big Curve, que quando a gente exporta, então, minha tela, ele puxa os dados dessa tabela. Essa tabela, ontem e ontem, hoje, estava dando problema. Então, pode ser que sim né, esse stock esteja descasado no export ali, porque tá na nossa base, mas eu ajustei, eu validei.
Eles deveriam enxergar esse contexto, tanto que a Carol que estava colocando esse ponto do lado de vocês, é que depois que a gente deu ela não levantou a mão mais, tá? Só que quando chegou a atualizar a Bia sobre isso. É, tem que ver como que atualiza isso nas nossas bases também, não sei se tem delay de atualização, realmente não sei, tem uns detalhes aí do processo que...
eu não conheço, então não sei se tem algum delay disso, da informação, por isso que constava com essa informação hoje ainda na reunião que a gente fez de manhã. Mas assim, acho que trazendo aqui mais pontos de fricção e conciliação que continuam e que são dependentes de muita ação
e que, pelo que eu tô vendo, continua muito, assim, contigo, né, Thiago? E tudo bem ser contigo, mas eu vejo que tem bastante coisa ainda engargalando, porque depende da sua ação específica e você tem que pôr na fila de um monte de coisa. Então, aí, né, tu pensar como a gente resolve isso dentro desses...
30 dias que agora já são 20 e poucos, porque a gente não pode continuar tendo esse problema, a gente não pode continuar tendo, ele está na raiz de todos os outros. Isso, Erica, mas ele não está na solução dos 30 dias. ele tá na dos 90. Isso passa por migrar para o Orchestrator, lembra que a gente migrou vocês para a parte de novo módulo de ativo, mas tá lá no Monolith, a gente vai trazer aqui para o micro serviço.
e por integração, porque parte da coisa é troca de arquivo. O formato de inputar um KNAB, ele é muito suscetível a falha. Então, isso está no plano estrutural dos 90 dias e isso já estava, tá, na nossa visão. Não está no dificultíssimo prazo, de 30 dias a gente continua tendo que fazer esse trabalho.
mais um de 90 dias ele está mapeado, tá?
Bom, eu gostaria que a gente não tivesse pelo menos esses aumentos e que quando tivesse aumento ele seja resolvido rapidamente, não em duas semanas. tá bom isso é super importante 13 milhões de valide também não é aceitável a gente tem que migrar para aquele meio por cento estourando o centro do pl que a gente pode definir qual que é a métrica física rígida
mas a gente, né, em algum momento chegou nos 13 milhões, parou ali, ficou um tempo estável e aí agora que subiu para os 18, estou entendendo que hoje, amanhã vai voltar aí para os 13. Isso. Mas, assim... Vamos tentar evitar essa fricção dos processos manuais, e assim, Neto, honestamente, que eu continuo achando que falta gente, não dá pra gente deixar tudo com o Tiago, e nesses 30 dias eu esperaria que se colocasse mais alguém aí pra justamente fazer isso.
O Tiago me responde 11 da noite, coitado, porque não conseguiu dar conta. de processos que são manuais e que estão deixando o nosso valide no lugar errado, ou o sistema que não respondeu, ou tem que reprocessar base XYZ, e se existe um problema de tempo...
Então, a gente precisa, nesses 30 dias, ter mais mãos ali fazendo isso. E aí, depois, nos 90 dias, o problema estrutural estar resolvido. É o ponto aí. Isso eu acho que vale a pena pensar no plano final aí de vocês, tá bom? Beleza, aí coloca aí o galão pra gente puxar que é...
Mesmo olhando para o estrutural em 90 dias, a gente deveria baixar do... Cara, a gente ter baixado os 13, né? Acho que não adianta nada a gente ir para um fluxo melhor, que a Erika vai parar de ter esses picos de ir para o... para o dinoito e aí deu problema no banco de dados X, que é um banco separado, cara, a gente vai deixar esse tech-tech para trás. Então, o fluxo se ajusta.
Mas o estoque não. Aí, Guy, não. Acho que a gente vai gastar tempo de todo mundo aqui, mas uma coisa, a gente vem falando desse nível basal e a gente parou, a gente vinha falando, né? A gente parou de falar desse nível basal nas últimas três semanas pra focar aqui na reestruturação.
E eu não lembro dele estar lá, de fato, como uns pontos que é o nível do estoque de valide precisa baixar. E eu não sei se, cara, se a gente já tem visibilidade disso. Eu até pediria para vocês, assim, para a gente ter bem o objetivo entre nós, o target, né? Então, para mim, isso é o giro de um dia. Mas para a gente deixar um jeito mais objetivo e fácil de enxergar ainda, é meio por cento de pele.
É o limite que deveria ter a todo tempo de máximo valídeo. Idealmente menos, mas meio por cento de valídeo eu acho que é razoável. Vamos falar de meio a um por cento. É, eu concordo, Érika, de ter um... Acho que a gente pôr um target numeral. Eu não acho que é meio, tá? Eu acho que tá mais pra um.
Eu sei porque eu acompanho aqui a métrica, a base, a média de alguns grupos de fundos, fica em 0,55, 0,65 e fundos creditas têm muita alta frequência, eu colocaria um target de 1%.
Vamos começar com 1% depois a gente quer precisar.
Aí o crosscheck, a gente já pegou quais são as métricas, tá do nosso lado de implementar né, você falou que começou a implementar né. Não comecei, o Alexandre me mandou os planilhas deles lá, que tinham alguns dados sensíveis, acredita-se. Então ele tinha ficado de me enviar, ele me enviou um dia à noite, tá? Segunda-feira eu comecei a estudar bem rápido.
Tá bom. Beleza? Vou voltar... aqui... é... é... Bom, o U-Dashboard, eu não lembro se você lembra exatamente o que a gente combinou aqui, tá? Mas, ele é basicamente um acompanhamento em tempo real do que tá acontecendo. é sempre o contrato dentro dos fundos aqui, então você vai conseguir filtrar o contrato ou o dia ou o tipo de operação e ver o que a gente recebeu, o que conciliou, se conciliou certo, se não conciliou, se conciliou no nosso histórico, se não.
Então, ficou o Deu e o Rafa, na Rafa Macedo falar, pra gente começar a mapear exatamente. O que eles precisam enxergar é em cada função, tá? A gente já começou aqui, eu já fiz o dispor de tecnologia, a gente já sabe o que tem que ser desenvolvido do nosso lado.
Já tem pessoas né, já tem pessoas pra atuar especificamente nesses pontos e o que falta que é mais esse contato entre eu e o time operacional de vocês pra gente ir passando o contraponto. E é o que eu comentei hoje com a turma, eu acho que esse Dash vai ser algo que a gente vai entregar parcialmente e vai melhorar a liga ao longo do tempo. Então vai começar a cara, vamos para o ponto principal, é venda de ativo, então vamos focar em venda de ativo.
a gente monta o dash na parte de baixo, coloca tudo o que vocês precisam, e assim vai implementando os outros fluxos e outros dados que a gente for achando necessário ao longo do caminho aqui, tá?
É para eu perguntar se há algum ponto do Margulhas ali que os times de operação estão com ele. Não, acho que é só marcar, vão marcar e fazer. Pode até me colocar e eu vou participar para te garantir que vai olhar tudo o que precisa. Boa. Mas a ideia inicial aqui é, eu sei que uma dor de vocês é saber quais contratos estão sempre sendo conciliados. Eu acredito que esse canal está certo.
É a ideia que no Dash você tem um botão assim e você baixa já um Excel ou seja, não sei que tipo de dado que vocês vão precisar exatamente, mas eu imagino que seja um CSV, Excel. que já tem todos os contratos dos amigos 9 da manhã que estão conciliados no fundo. E agora basicamente é saber o que dá pra movimentar e o que não dá pra movimentar.
É isso, e aí você vai conseguir ver o que dá pra movimentar, o que não dá pra movimentar, você tem que saber o motivo também, porque você não consegue movimentar aquele carro. uma renegociação que está travada no público, que está travada no sistema de custódia, que não conseguiu dar certo, você vai conseguir ver isso também aqui, tá? E eu acho que quanto mais granular e detalhado for, mais tempo a gente vai precisar para desenvolver e por isso que eu falei que vai ser uma entrega parcial ao longo do caminho aqui.
Mas a ideia inicial é essa, tudo que entrou a gente mostra que entrou x, que naves, esse, esse, esse. processou, esse CEA se registrou na CERC, esse CEA está pendente, está pendente por causa disso, disso e disso, esse contrato barrou, etc., essa ideia aqui, então.
E se você usar conectores, não dá para fazer isso um pouco mais rápido usando um cloud? Usando o quê? Desculpa. Você não consegue fazer esse dashboard conectando as bases e usando o AI para te apoiar nisso ao invés de vocês terem que ir manualmente para não levar 20 dias?
Então, mas é isso mesmo que a gente vai fazer, vai fazer manual, acho que não. Um dos pontos principais que é, se o ponto já está conciliado na certa, né? a gente vai gastar mais energia aqui. Por quê? A gente não tem uma tabela hoje que tem um registro dos retornos da SERP. A gente tem ali os logs quando a gente tenta fazer uma requisição, mas esse log desaparece depois de 15 dias. Então a gente tá criando...
uma tabela para registrar todos os retornos que a gente tem na CERC, para essa tabela alimentar o DASH e a gente saber ou não qual que foi o retorno ali que a gente obteve, tá? E o que é esse retorno? Se o contrato foi atualizado, se ele foi registrado, se ele foi liderenciado?
É isso? Então... Pode falar. Não, Eric, só porque assim, os 20 dias... Cara, construir a visão no Cloud demora um dia. Dois dias. Você matou ele! Eu sei, minuto também e frusto. O problema é o seguinte, pra você criar, você precisa estruturar a base de dados na qual ele vai consumir, entendeu?
E aí é isso que toma mais tempo, pegar o data server, armazenar, criar um banco separado, a visão mesmo é rápida. Eu não pareci ganhoso, se eu falar que precisa de 20 dias pra fazer o negócio do Cláudio ele vai te julgar. 20 dias pra digitar uma frase ali.
Prompte de vício esse, hein? Longo esse prompte. Mas assim, eu acho que eu, o Rafa, o Marcos e o time operacional, a gente vai ter... Várias trocas aqui para entender exatamente o que funciona, o que não funciona, para a gente entender o trabalho aqui do nosso lado também. Às vezes eu estou pensando em algo super complexo aqui, nem precisa de tudo isso.
Pode ser algo mais simples ali, algo menos granular, no sentido de parcela, tipo de erva, etc. A gente consegue começar a fazer ele mais grosso aqui pra já ajudar vocês.
Beleza, mas você já chegou a buscar um papo com o time? Eu tentei falar com o Rafa várias vezes essa semana, mas eu acho que vocês estavam tendo cometer erros, né? O padre... Estava bem ocupado, eu não consegui nem uma janela com ele, aí se ele não conseguir eu te dou um empuxo aí pra ele, tá? Manda a sugestão de horário que eu já mato.
Acho que de curto prazo do meu lado é isso, se tiver mais algum comentário para fazer, quiser adicionar algum ponto.
Desculpa, Galão, você explicou a conversa com a CERC? Você deu as unidades como que foi, do Lauro? Tá bom. Eu queria trazer um ponto, não é específico do fechamento, mas é um ponto que é bastante relevante. Eu conversei com o Tiago ontem, mas eu queria dar visibilidade aqui do problema que a gente está tendo com auditoria.
do Andy Bank referente a 31 do 12, a Deloitte, que é o auditor do Andy Bank, ela precisa de um extrato de cotista referente a esse período. E aí, putz, trocas entre Endbank, PwC, que é o auditor do fundo, Canastra e Deloitte, elas vêm se prolongando há praticamente dois meses e isso não é resolvido e a auditoria do banco não sai.
Então, enfim, tivemos várias conversas para dizer de quem era a demanda, mas a gente precisa desse extrato o mais rápido possível para que a gente consiga ter o parecer do banco. Tá, tá muito atrasado já. Cara, assim, nós temos canal, você não espera uma coisa ficar dois meses pra gente falar aqui. Me fala uma coisa, isso tá, é o time de auditoria do lado de cá? É o extrato de cotista com a posição?
No final de dezembro do Endbank. Exato. Do Fidic Cronos. Fidic Cronos. Ô Kaique, não é o Strato da CETIC que eles precisam? mercado da B3 e o administrador ele aprova a solicitação, a gente como administrador a gente não consegue exportar esses produtos diretamente.
Chegou esse assunto aqui ontem para trás e eu não perguntei a bala, cheguei até te envolver lá atrás, mas acho que você não conseguiu olhar. Mas... Acho que a gente tem que ir falar com o computador, né? Eu posso te dar umas sugestões aqui, tá? Como a necessidade da Deloitte, o extrato...
Embora seja o da CETIP, eu tô entendendo que é o que mostra os cotistas, certo? Os tratos do CETIP que mostram os cotistas. Do Cronos, todos os cotistas do Cronos, na verdade, são... a Canastra através das figuras, da figura dos CIGS. Então vocês têm todo o poder de solicitar como cotista, eu entendo, como gestor, né, dos fundos que detêm esse ativo dentro do extrato.
Vocês são gestor tanto do próprio Cronos quanto do CIGS? Então, mas o que eu tinha... e por isso sim, mas a Auditoria deveria precisar do extrato nominal do cotista. que é a posição do banco no fundo X, não a posição indireta pelo SIG, não? Provavelmente, o que eles estão olhando? Eles estão olhando a quebra até os ativos finais que o banco detém, porque é assim que o banco faz a sua posição de ativos. Então, ele tem SIGs, mas ele explode.
Embaixo tem vários fundos, entre eles os crônios. embaixo ele olha e quais são os ativos finais. E o que que acontece? Para a Deloitte aceitar essa explosão ela precisa ver que o Cronos é detido pelos CIGXYZ e os CIGXYZ são detidos pelo Antiband. Então, provavelmente, ele já pediu os extratos de corte, eu imagino, que ele já tem a visibilidade de que o Andy Bank é cortista do CIGS. CIGS é do Underline.
do Cronos, exatamente, que é a escadinha. É isso, né, Caetano? Sim. Me surgiu uma dúvida aqui agora. Por que que o estático até hoje seria o síntia no funcionário? Porque eles precisam de uma confirmação externa.
Mas a pedido do gestor, vocês têm acesso ao CETIP sempre, todos os dias, a visão da CETIP dos cotistas é algo que eu sei que o gestor sempre é quem nos pede, normalmente quando a gente precisa. Sim, eu não sei se teria uma demanda de um tipo de relatório específico pela Auditoria, mas imagino que não também, acho que faz sentido.
Pessoal, vocês não entenderam, achou que era direto. Com quem que é o Gainon que tá aqui?
Tá bom, cara, a gente terminando aqui antes da saída, a gente pode falar, puxar isso aí pra destravar, parece ser um negócio... Um abraço, que Deus te abençoe.
O Dani, o Maiguti, vocês vão querer falar, eu te pergunto.
E eu acho que vai ter um update aí sim do longo prazo, é o último a gente teve um papo com o Fabio, eu acho que esse ainda caminhando... com um pouco menos de celeridade do que os de curto prazo, que são prioritários, mas pelo que eu entendi, primeiro aqui do nosso lado, na verdade.
A gente já envolveu os times técnicos e a gente tá mexendo nesses ajustes estruturais, principalmente que o Neto comentou, tá? E se respeito a nos preparando aqui internamente para fazer a migração desses fundos. orchestrator, desenhando todas as fotos que são necessárias, principalmente para o cerco e tudo mais. Tem um lado de vocês que falaram que eu estava comentando com o Margulis, que a gente também precisa acompanhar.
que é sobre o desenvolvimento, mas eu tinha entendido que ainda houve um...
alguma ocorrência inesperada e a gente não tinha conseguido conversar ainda com o Aurélio e etc. E avançar um pouco nisso, né? Essa semana a gente não falou, tá? Eu tenho um papo com o Aurélio na segunda-feira pra avançar em alguns pontos, mas acho que depois desse papo a gente já pode começar a conversar pra entender.
O que que vocês vão precisar aí do lado, o que que vocês vão precisar da gente pra evoluir nos passos de vocês Perfeito Quer falar, Aurélio? O que eu quero comentar é que eu já estou mapeando também aqui internamente, com alguns materiais que o Fábio tem passado para a gente. A gente tem essa conversa na segunda-feira aí e eu também recebi a documentação do API de vocês, tá?
que eu devo também incorporar aqui no meu estudo aqui para ver o que eu preciso fazer, tá? Eu devo mandar alguns e-mails aí de dúvidas, né? Mas ao longo da semana eu devo enviar para vocês aí. Claro, vamos trocando a síncrona, porque eu acho que a gente ganha celeridade também. Ô, Dani, a gente tinha falado de ter... precisava ter uma recorrente, eu acho, com Aurelio e Fábio nessa frente de vocês, né?
É, eu acho que ia ser ideal, mas como eles ainda não conseguiram se falar pra estruturar do lado deles, a gente não tinha... Tinha combinado até com o Margulis pra gente ver se a gente fala semana que vem, eu acho que faz sentido se a gente marcar um após isso.
Eventualmente já com os times técnicos nossos, tá? Também. Isso, seria bom, né? Deixa só a gente se organizar aqui nesse ponto, pegar o contexto, né? Só pra gente formar uma reunião ali técnica, onde... Eu não tenho todas as informações aqui para a gente ser produtivo, sabe? Então, a gente vai falar de documentação técnica e eu vou ficar sem compreender alguns temas, né? Então, eu vou alinhar tudo com o Fábio aqui e aí...
A gente marca na sequência. Tá bom.
Tem mais alguma coisa, Dan? Não, acho que do estrutural o 90 dias era isso.
a semana que vem a gente já tem um outro papo eu acho né a gente manter a recorrência se eu soubesse tá no mesmo horário então Todo mundo lá. Tem que comentar o Daniel no convite, se vocês puderem incluir. Eu encaminhei todos, você recebeu Daniel?
Cara, eu acho que eu tinha recebido o signo, deixa eu dar um double check. Eu tô. Tô. Mas pra mim não parece que ele está andando aí, tá bom. Fechou. Tá bom, Valeu. Obrigado.
