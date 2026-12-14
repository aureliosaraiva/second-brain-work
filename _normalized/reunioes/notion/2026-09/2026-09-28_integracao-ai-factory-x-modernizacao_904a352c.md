---
title: Integração AI Factory x Modernização
date: 2026-09-28
datetime_madrid: "2026-09-28 18:58"
datetime_brt: "2026-09-28 13:58"
source: notion-meeting-notes
notion_page_id: 3e9ed3be185b81bc85f9ccbe904a352c
notion_url: "https://app.notion.com/p/3e9ed3be185b81bc85f9ccbe904a352c"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2850
raw: _raw/reunioes/2026-09-28_integracao-ai-factory-x-modernizacao/notion-904a352c.md
raw_id: reu-2026-09-28-integracao-ai-factory-x-modernizacao
---

# Integração AI Factory x Modernização

## Resumo

### Tarefas
- [ ] Avaliar internamente como adaptar edição de proposta no agente (processo diferente do fluxo web)
- [ ] Adicionar aviso na tela de revisão sobre desconto de financiamento ativo e solicitação de boleto na sequência
- [ ] Entender melhor o processo com time técnico na reunião de hoje à tarde sobre atualização de campo de IQ no back-office
- [ ] Fazer desenho da solução para quando cliente declarar IQ no início da jornada
- [ ] Validar etapa adicional de débitos antes de concluir (Vitor mencionado no contexto)
### Progresso
**Entregas da semana passada finalizadas:**
- Transbordo automático concluído, agora depende de caracterizações do outro time
- Renda e residência: desde sexta-feira cliente pode enviar comprovantes via WhatsApp
- Possibilidade do cliente editar proposta na tela de resumo antes da assinatura
**Pendências conhecidas:**
- Vistoria como requisito para fechar pasta - ainda entendendo como implementar na IA
- Tela de revisão - avaliando implementação
**Fluxo de débitos e IQ esclarecido:**
- Débitos veiculares (multa, IPVA, licenciamento) aparecem na tela de revisão após análise de formalização
- Consulta de pricing não traz todos os dados de débitos, precisa de processamento adicional no BFF
- Política de contrato busca débitos em bureau externo (B3)
- IQ tem processo diferente: boleto solicitado após assinatura por questão de prazo de vencimento
- Contrato atual não informa débito nem IQ, processo mantido assim por enquanto
### Bloqueios
**Confiabilidade da informação de IQ:**
- Cliente declara IQ no Uniforme mas valor não é confiável (pode arredondar, colocar valor da parcela ao invés do total)
- Informação declarada não é propagada para LAP atualmente
- Na IA conseguem contornar orientando cliente a verificar valor exato no aplicativo
- Para valor final confiável, necessário extração automática do boleto ou cadastro manual
**Complexidade do processo de gravame:**
- B3 indica gravame ativo mas nem sempre significa IQ (pode ser outro financiamento ou intenção de gravame)
- Quando cliente não informa IQ mas tem gravame ativo, requer transbordo para comercial confirmar manualmente
- Cenário de intenção de gravame requer que empresa remova a intenção antes de prosseguir
**Desafio de clareza para o cliente:**
- No fluxo novo, cliente pode ser pego de surpresa sobre IQ se não ler informações com atenção (diferente do fluxo legado onde comercial explica pessoalmente)
- Planejando melhorias futuras para este fluxo
**Questão de atualização de dados:**
- Existe campo no back-office para confirmação de IQ que precisa ser atualizado
- Política de contrato sempre roda e toma decisão, então marcar antecipadamente pode evitar transbordo desnecessário para comercial
- Necessário deixar claro para formalização que informação veio do cliente via chat

## Transcrição

E aí, mais alguém?
Oi! Oi! Oi!
Agora tá com a esposa já, né, Marcelinho? Finalmente, mas aqui tem que pegar gripe na roupa. Puta merda!
Ai, tá embaçada. Ela devia estar sentindo sua falta. Pois é, continua sentindo, né? Tô meio longe agora, se eu não pegar... É que ela não pode tomar remédio, né? É, então... Se gripar. Tô dormindo até nesse... aqui no escritório aqui, tem uma cama aqui. Eu fiquei gripada grávida também. É bem chato que você não pode tomar nada, né?
E aí
O pessoal lá de Foundation, o Aurelio, então, compartilhou lá... Eles compartilharam aquela Infinity Metric, do Infinity... É isso, então.
As métricas da cardinalidade infinita do Datadog pra gente testar. Lembra que as tags são... a gente precisa evitar a cardinalidade das tags, né? No decadog. Com essa opção aí... Elas são infinitas, eu curto acho que é só por quantidade.
Então você consegue ter, tipo, uma custom metric infinita, tipo... Nossa, esses dias eu tinha que fazer um cálculo... Esses dias não, faz assim, tipo, 2 semanas, sabe? Tive que fazer o cálculo de qual seria a cardenalidade de uma médica lá do zelador, do agente lá que, para mandar a médica do...
do Orclon, né. E aí tinha dado lá um incremento de 5 mil dólares por mês, pela capitalidade. Eu vou ativar esse negócio aí e não precisa me preocupar. É, então, vê com eles aqui, ó, que tem até um grupo que eles acionaram aqui, e eles só precisam do nome lá dessa métrica pra colocar lá cadastrada, parece que a gente tá em um teste até o fim do ano, sabe?
Ah, tá. Vou deixar de fora, então. Eu vou esquecer ali e vai vir um custo de... Vai vir um custo de 5 mil dólares por mês só de carnilividade.
É que eu não acredito...
Oi, pessoal. Boa tarde.
Boa tarde pessoal, desculpa o atraso. Valeu. Boa tarde.
Falta mais alguém ou posso começar?
Pode passar.
Boa, seguinte, falando primeiramente das entregas da semana passada, então na semana passada o que tem de transbordo automático do nosso lado A gente finalizou, aí fica mais do lado de vocês agora a questão das carterizações e afins. E a gente também entregou renda e residência.
Então desde a sexta-feira, a partir da sexta-feira, o cliente consegue mandar o comprovante de renda e residência direto pelo WhatsApp e a gente faz a comunicação. A ideia lixinha que a gente tinha ficado aqui como pendente, é a questão da vistoria. A gente fazendo a vistoria é um dos requisitos para a gente fechar a pasta.
E tem a tela de revisão, mas aí a gente tá entendendo aqui do nosso lado como que a gente vai colocar isso na IAD, como a gente vai fazer, então... Talvez a gente dê algum update ali no canal de modernização em paralelo a isso subiu e que na semana passada certo Tati
e aí o sexta-feira também boa muita coisa e aí o vídeo como disse o Renan fomos ousados subimos muitas coisas na sexta Além do IKEA, a gente também subiu a possibilidade do cliente editar a proposta quando ele estiver na tela de resumo, já no final, antes da assinatura. Legal. Tem que adaptar alguma coisa no agente também.
É isso que a gente vai avaliar aqui internamente, como que a gente vai fazer, porque o processo no agente é um pouco diferente. Tipo que a gente fala que era 18 vezes de 100 reais. E a gente fala, ah, então só confirmando, é isso mesmo? Aí ele meio que já dá um aceite ali naquela proposta, então a gente vai entender como que a gente encaixa isso. Porque fica meio redundante já ter essa confirmação e no final trazer de novo.
Só um ponto, Bia, a do final traz débitos também, essa é a diferença da oferta, na tela de oferta a pessoa não vê os débitos, no final sim. Falar de débito é I.Q. ou débito veicular? Débito veicular a princípio, porque I.Q. tem um processo um pouco diferente. I.Q. está na mesma estrutura, mas...
Hoje a gente não traz ali junto, não tem essa informação ainda, a gente precisa do cliente passar o boleto pra gente, pra gente saber o valor completo. Mas é de débito vehicular, multa, IPVA, licenciamento. Só que a consulta de pricing não traz todos esses dados. É uma coisa que a gente faz em tela, a divisão do que é... Não é bem em tela, eu tô falando em tela, mas é BFF e tal. Mas, enfim, é uma coisa que a IA teria que deduzir lá também. Não é o retorno direto de pricing.
E eu acho que, por mais que a gente use o endpoint intermediário ali, que é o... a identificar os débitos e descontar o valor dos débitos. Mas isso que muda na tela de revisão. Se a gente já tivesse o valor do Iqê, que a gente não tem nessa etapa, também daria já pra desconsiderar ali, tá?
tirar esse valor do valor da oferta e o cliente ter certeza do valor total, mas hoje a gente não tem, a gente não tem essa informação gravada em lugar nenhum, não tem de onde buscar externamente, o cliente tem que passar pra gente o valor real. Um ponto, a questão do débito só é tratada na tela de revisão porque é quando tem análise feita ou quando o cliente já cai e já está aprovado a gente já tem esses dados.
Não, é só por causa da análise mesmo. A análise de formalização é quem vai ter essa informação aí, que é quando a gente fala da política de contrato. É a política de contrato que busca os débitos em imóvel externo. Aí a gente só tem essa informação para o cliente na tela de revisão que é de sequência. Então é aprovado em análise de formalização, na sequência o cliente vê a tela e dá o ok dele ali naquela tela.
E isso geralmente só acontece no final, que já está todo o processo de análise. É a última etapa antes de gerar o contrato. A gente gera o contrato logo que ele clica em continuar. Ele dá o OK, o submit ali. O único processo que muda é o de quê, porque o de quê a gente pede o boleto depois da assinatura, por causa do prazo do boleto. Então nesse caso, nesse caso o que a gente vai fazer na tela de revisão?
A gente subiu sem isso, mas o que a gente vai fazer essa semana é avisar na tela de revisão que, em caso de financiamento ativo... A gente vai mostrar só para o cliente que a gente sabe que tem que ter, né? Mas em caso de financiamento ativo, o valor é descontado e a gente vai solicitar o boleto na sequência.
Então a gente vai ter esse aviso na tela de revisão. Vai gerar o contrato normal. No contrato hoje, pelo menos, não informa nem débito nem I.Q. Vai seguir assim por enquanto, a gente não atualizou isso. Depois que a pessoa assinar, aí alguém entra em contato pra solicitar o boleto do I.Q.
Esse é o processo do IKI hoje. E aí o boleto do IKI é basicamente o comercial solicita, a formalização só confirma se está certo, cadastra os dados e aí segue para pagamento direto. É similar com o legado, no legado a gente faz isso depois que o contrato é emitido, aí a gente pede boleto e também... É, a gente queria pedir antes, mas o pessoal bateu muito no pé da questão de... Vem, vem, vem.
prazos de vencimento. Aí a gente fez esse esforço que, pra nós, parece muito ruim e a gente ainda não, enfim, é ruim porque o cliente não tem essa clareza como ele tem na sede antiga. Se a gente chega e alguém do comercial tá falando com aquela pessoa o tempo inteiro, principalmente nos casos de quê? Ele já explica o processo antes, uma forma um pouco mais clara. Pra nós, depende do usuário ler as informações que a gente tá passando pra ele, pra ele ter clareza disso, sabe?
que no contrato não vai ter, e é onde ele normalmente foca mais pra leitura, de olho lado, não é todo mundo que lida também, o ponto é que talvez ele possa ser pego de surpresa se ele não prestar muita atenção, ele tinha um usuário que foi sozinho. E essa que é o único receio. Mas enfim, a gente está adaptando, já planejando algumas melhorias para esse fluxo já para o futuro.
Não, boa. E foi uma bosta trazer essa questão do débito, porque eu achei que era só a questão do IK e de alterar a proposta, e aí isso entra uma etapa a mais, né, Vitor? para a gente validar antes de concluir, mas beleza, a gente vai colocar aqui no nosso radar. Foi, Rô. Não, só aproveitar que trouxe uma dúvida, talvez até o Renan e o Marcelinho tenham ali.
A gente tem um cenário, a gente só sabe do IKê, com certeza, no fim da jornada Mas uma parte dos clientes declaram o IKê lá no Uniforme é que a gente não propaga isso para a LAP, né? Isso, a gente hoje não propaga para a LAP, mas ele é uma informação não tão confiável. Não é confiável, pode mentir, geralmente ele vai mentir.
Nem por questão de mentir, né? Mas porque pode arredondar, não vai ser o valor exato, sabe? É muito pouco provável que ele coloque o valor exato. O pessoal falou que às vezes a pessoa nem sabe quanto falta exato. É, porque é só quando ele solicita que você sabe, né?
Às vezes ele coloca o valor da parcela, tipo, ah, falta mil reais, mas na verdade é 18 vezes de mil reais. E na IA a gente consegue contornar isso, mas na tela de vocês é mais complicado, né? Porque na IA a gente orienta ele a entrar no aplicativo, ver qual é o valor líquido e aí sim trazer pra gente o valor.
É, mas só de saber que tem, talvez seja uma informação mais relevante Saber que tem, a gente sabe É, a gente usa essa informação para a política de contrato Então, o cliente de contrato que ela faz hoje, ela cruza o dado do... Não é BACIN, você lembra do BACIN que era? B3, né? B3. Ele cruza o dado da B3 com esse de quê que a pessoa informa.
Então, o da B3 é o que vai me dizer se tem gravame ativo, esse gravame sempre que tem gravame ativo, sempre não, ao contrário, nem sempre quando tem gravame ativo a pessoa tem EQ, então tem um cenário que a gente fala que é o financiamento, pode ser outra coisa lá.
ou outro financiamento, alguma coisa assim, acho que ele não especifica ali. Então a gente pede a confirmação do cliente, a gente usa o fato dele informar que tem I.Q. lá no início, como confirmação de que é um I.Q. Então se ele informou que tem financiamento, ele importa o valor.
Se ele colocou a parcela, se ele colocou o valor... total para nós faz diferença aqui a gente usa essa informação como boleano se ele não informou a gente tem um processo de se eu tiver gravamento ativo e não tiver confirmação que seria o cliente falar lá no início do informe lá que ele tem que
A gente tem que perguntar para o cliente se ele tem que ir naquele veículo, se ele sabe que falta para pagar, e aí tem que ser a confirmação manual. Passa para o comercial, falar com o cliente, o cliente confirmar para o comercial, o comercial confirmar a formalização.
A gente tem que gravar essa informação no backups ali, tá? Então, hoje não tem isso em tela, né? Hoje não tem em tela, não. A gente só tem o do Uniform e a pessoa não edita. A gente não usa aquela informação, não copia pra... para a nossa base, e a gente não abre hoje para o cliente informar. Tem algumas ideias que a gente discutiu sobre a melhoria do processo de QA ali, de talvez pedir na tela de revisão mesmo, que é o Movetrix e tal.
abrir ali pra ele poder digitar, só que aí, de novo, se ele digita um valor que não é o valor do boleto do IK, vamos dizer que eu quero levar pro contrato, que ele digita lá que é 20 mil, e o IK depois que ele vê o boleto é 25. E eu colocar isso no contrato, o contrato tá errado também, sabe? Então, a informação que ele passar digitando pra gente, dificilmente a gente pode considerar...
como informação final. A gente precisa ter essa extração ou automática do boleto de FIA que a pessoa mandar, um sisteminha a pegar automático, ou alguém manualmente olhar lá e cadastrar, pra ter essa confiança. Hoje, como vocês estão fazendo, tipo, vocês estão transbordando basicamente quase todos casos para o comercial, confirmar isso, de quê?
Se o cliente não informou, sempre é transbordo. Se o cliente não informou, é que é no início. E tem, né? Tem quem não informou. E aí tem um campo lá no back-office que o... A gente deixou pra formalização, mas o pessoal já falou que podia ser comercial, mas enfim... O time de operação ali confirma... Será que vai estar ou não, não sabemos, não sei como é o contexto lá. E o nome do Cassini...
E quando não tem EQ, que é um pouquinho mais problemático, porque se a pessoa tem um gravamento ativo e não informou o EQ, e ela não tem mesmo, aí... Não, se bem que acho que a gente segue com o não, se for, sei lá, ele não tem de fato É que eu não sei como a gente confirma, sabe? Porque se o cliente falar que não é a IKEA e o nosso bureau falou que ele tem Isso eu não sei bem como a formalização lida lá, tá?
Mas tem o cenário da pessoa, possivelmente, querer quitar por conta própria Aí eles deixam aberto lá pra pessoa quitar ou regularizar, porque às vezes não é... Não é que a pessoa teve o quê, é que ela fez alguma simulação em alguma empresa E essa empresa fez uma... esqueci o termo que eles chamavam Uma intenção? Isso, intenção de gravame Aí quando tem intenção de gravame, ele tem que pedir pra essa empresa tirar a intenção, alguma coisa assim
Antes da gente seguir. Aqui, Vitor, entre aquele ponto que a gente conversou na semana passada de se o cliente declarar ou o que, a gente tem que conduzir e atualizar a informação do back-office. Então, agora a gente sabe que existe um campo que a gente precisa atualizar basicamente.
Mas a gente vai entender melhor ainda com o time técnico de vocês. É, por enquanto não precisa porque a gente sempre vai fazer isso na análise de crédito, na análise na política de contrato. desinformarização. A gente sempre vai levar pra política, política que toma a decisão. Porque tem o caso da pessoa informar e que e a gente não pega gravame também. Aí é um outro pra entender com o cliente. Tipo, a gente não viu que ele tem gravame, mas ele falou que tem de lançamento a tiro.
Mas agora que a gente vai desenhar o processo já no agente, se o cliente fala no começo que tem que, daria para a gente fazer isso, ao invés de esperar a política de crédito. é que na prática não faz diferença, porque eu preciso levar isso como input, só pra... Mas é se o agente atualizar esse input, é isso que eu tô falando, é tipo...
Hoje a gente tem um input que vai pra política e tem o input de retorno depois, só que a política usa só o que vai pra ela, que é o que a gente informou. Então eu sempre vou rodar a política do cliente formal, mesmo que você já tenha marcado sim, por exemplo, o que o cliente falou Vai cair pra formalização e pra eles vai ficar sem sentido, entendeu? Dá pra fazer, desde que a gente coloque, tipo, salamanota, alguma coisa, deixando claro, tipo, ó, o cliente informou que tem que ir Porque a formalização não vai olhar o chat do cliente pra ver se o cliente falou alguma coisa
Então tem que ter, acho que essa é a clareza, assim, só para o processo deles ali. Mas funcionaria, você evita eu ter que pedir para o comercial falar com o cliente de novo só para comprovar, sabe? Exato, mas aí a gente vai entender. É amanhã a reunião, Victor?
Não é hoje mesmo hoje de tarde. Hoje de tarde. Então hoje de tarde a gente vai ter uma reunião com o time para entender melhor. Aí a gente faz o desenho da solução e a gente vai.
