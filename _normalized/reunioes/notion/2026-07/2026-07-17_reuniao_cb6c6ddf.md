---
title: Reunião ‣
date: 2026-07-17
datetime_madrid: "2026-07-17 15:18"
datetime_brt: "2026-07-17 10:18"
source: notion-meeting-notes
notion_page_id: 3a0ed3be185b80958c99efdccb6c6ddf
notion_url: "https://app.notion.com/p/3a0ed3be185b80958c99efdccb6c6ddf"
series: Avulsa
type: Alinhamento
language: PT
topics: [Nova esteira, AutoEquity, Débitos veiculares, Backoffice]
people: []
has_summary: true
has_transcript: true
transcript_words: 5354
raw: _raw/reunioes/2026-07-17_reuniao/notion-cb6c6ddf.md
raw_id: reu-2026-07-17-reuniao
---

# Reunião ‣

## Resumo

### Tarefas
- [ ] <mention-user url="user://2bed872b-594c-81ae-9ce1-000271a367e5"/> e Zé: alinhar percentual de impacto de cada iniciativa nas metas de conversão
- [ ] <mention-user url="user://2bed872b-594c-81ae-9ce1-000271a367e5"/>: trazer percentual específico da nova esteira para os dados de grey zone
- [ ] <mention-user url="user://2bed872b-594c-81ae-9ce1-000271a367e5"/>: analisar conversão por tipo de grey zone (conversão pós-refluxo) para identificar quais casos vale priorizar
- [ ] Avaliar esforço de desenvolvimento para solução ideal vs. solução paliativa de restrições na próxima semana
- [ ] Puxar primeiro refinamento de negócio com o time para trabalhar soluções de grey zone
- [ ] Alinhar com time de Trust se podem priorizar visibilidade de renda mínima para formalização
- [ ] Time de motores: liberar elegibilidade B2B API com filtro de parceiro específico (Serasa) e percentual
- [ ] <mention-user url="user://2bed872b-594c-81ae-9ce1-000271a367e5"/>: atualizar planilha de grey zones separando em dois tipos - tratável por humano vs. tratável automaticamente
- [ ] <mention-user url="user://2bed872b-594c-81ae-9ce1-000271a367e5"/>: incluir alerta Bacen na lista de grey zones a atacar
- [ ] Enviar para <mention-user url="user://196d872b-594c-81ef-97d6-0002d162dd4b"/> os casos reprovados pela mesa de residência e renda para double check
- [ ] <mention-user url="user://d271345c-f1ab-460b-94e0-093d9f620e69"/> e equipe: verificar jornada de derivação do Serasa para Creditas para evitar quebra de tela de oferta
- [ ] Conversar com Lucas sobre causa raiz de edição de endereço ao invés de habilitar para formalização
### Progresso
### Mudança Estratégica
- Equipe mudou prioridades: além de trazer novos perfis elegíveis, agora foca também em melhorar conversão na esteira nova
- Estratégia de fallback alterada: ao invés de direcionar para esteira antiga, casos de grey zone serão tratados por consultores/análise humana na esteira nova
- Princípio reforçado: priorizar autosserviço e automação; fallback manual apenas quando esforço de desenvolvimento for muito alto
### Análise de Gargalos
- Política de contratos identificada como principal ofensor: apenas 17% dos leads são aprovados
- Principais motivos de grey zone mapeados:
	- 36% das análises: restrições em BacenJud (maior motivo)
	- Débitos veiculares (segundo maior)
	- UF divergente
	- Situação do gravame
	- Documentoscopia e alerta Bacen
- Drops no back-office também identificados como pontos de melhoria
### Metas de Conversão
- Julho: 5% dos leads na nova arquitetura
- Agosto: 15%
- Setembro: 30%
### Iniciativas Priorizadas para Julho
- Grey zone da política de contrato para reversão de restrições
- Três perfis de back-office:
	- Edição de endereço no portal de operações
	- Visibilidade de renda mínima para formalização
	- Renda instável (adaptação de experiência para captura de dados)
- B2B API pronta, aguardando liberação pelo time de motores com parceiro Serasa
### Iniciativas para Agosto
- IQ externo (resolverá casos de grey zone e permitirá remover filtro de elegibilidade)
- CCB-Mãe
### Iniciativas para Setembro
- Portal de operações para time de crédito atuar em grey zone
### Soluções para Grey Zone da Política de Contrato
### Restrições
- Solução paliativa: política identifica grey zone, comercial solicita regularização ao cliente, política roda novamente após regularização
- Solução ideal: política define automaticamente casos de refluxo, cliente recebe na HUB e resolve, política roda novamente
- Definido que não precisa passar por formalização - política pode reavaliar diretamente após resolução
### Débitos Veiculares
- Solução automatizada: cliente recebe lista de débitos na experiência, BSP efetua pagamento
### Gravame (IQ Externo)
- Solução automatizada: cliente orientado a resolver via autosserviço, após resolução política roda novamente
### UF Divergente
- Cliente tem duas opções: transferir veículo ou informar endereço da outra UF
- Solução paliativa: comercial questiona cliente e ajusta
- Solução ideal: cliente informa via autosserviço
- Nota: não precisa validar o endereço da UF divergente, apenas coletar para inserir no gravame
### Alerta Bacen
- Identificado como ofensor de 15-16% dos casos
- Não pode ser aprovado automaticamente, mas formalização consegue reverter via validação telefônica
- Conversão alta: normalmente 90% dos casos são aprovados após análise
- Decidido incluir na lista de grey zones a atacar
### Outras Iniciativas Paralelas
- Hub de refluxos em desenvolvimento para devolver documentos fora de política ao cliente
- Keytrust Contracts: assinatura em tela e solução de OCR
- Agentes de IA para backups e sales previstos para o quarter
### Controle de Volumetria
- B2B começará com Serasa (não PicPay) para evitar atrito com parceiros que tiveram problemas recentes
- Controle fino por perfil adicionado para evitar bocanhar parcela muito grande da esteira
- Próximos perfis (Garantidor e IQ) nascerão no mesmo modelo de controle
### Bloqueios
- Necessidade de alinhamento sobre esforço de desenvolvimento entre solução ideal e paliativa para restrições
- Aguardando time de motores liberar elegibilidade para B2B API
- Decisão pendente sobre jornada de derivação Serasa - precisa verificar se não haverá quebra de tela
- Falta de percentuais detalhados de conversão por tipo de grey zone para priorização adequada

## Transcrição

essa parte de o refluxo ser melhor no próprio autosserviço e a gente ter essa camada de agentes de I.A. e automações para esse transbordo no portal ser a última das últimas opções. Isso, e aí assim, a gente sempre vai fazer, tava até alinhando com o Renan agora há pouco, da gente sempre ter a provocação do time de a solução ideal é essa, automatizada, auto-service. Qual que é o esforço? Ah, um mês.
Se eu colocar para o humano é uma semana, é bom, vamos para o humano, mas tem o backlog e depois evoluir para essa automação. Então, a gente tem esse ajuste, mas sempre com o olhar de, em primeiro lugar, seguir nosso objetivo de autosserviço, automação ou agente.
Mas quando o esforço for muito alto... a gente deriva para o humano. E aí, só um ponto que eu não falei aqui, a gente continua também evoluindo os novos perfis na arquitetura em paralelo, mas também focando nessa parte da conversão na esteira nova.
É, acho que só um detalhe pra reforçar aqui, é... existem maneiras e maneiras de construir esse... estão chamando aqui de fallback da esteira nova. Acho que o que tem que dar a nossa cabeça aqui no desenho dessa solução é o mínimo. A gente vai tornar a vida de formalização comercial um pouquinho mais difícil nesse tempo aqui.
Mas, principalmente, porque a gente quer gastar energia em fazer a solução depois que é automática, automatizada. Então, fique com isso na cabeça. Quando for porque assim você pode ir para um caminho de ir no detalhe do detalhe para tornar a vida do humano nesse fluxo de folga que é mais fácil possível. Infelizmente a gente não vai por esse caminho. A gente vai para o caminho de vamos dar o mínimo necessário para que ele consiga resolver ajudar a gente nesse processo.
E aí, no objetivo futuro aqui é foco em automatizar esse processo aí. Perfeito.
Boa, aí vou seguir aqui, então assim, com base nessa mudança a gente começou a olhar os resultados do que que tá impactando o cliente converter na esteira nova. para a gente mudar aqui as prioridades, né? Porque a gente estava muito focado nas prioridades de trazer novos perfis, então aqui a gente paraleliza com outras iniciativas.
Aí, Rô, vou deixar você falar isso aqui. Boa. Aí, nós identificamos que a política de contratos, ela estava um drop bastante expressivo, né? É o nosso principal drop ali na esteira, e já muito próximo do final, né? E o cliente que tende a ser aprovado por ela tem uma tendência muito grande na esteira nova de assinar
Então a gente começou a se debruçar sobre por que que esses clientes estão tendo um grey zone ali naquela etapa, até para entender o que a gente poderia fazer para lidar com falbeck, né? Então a gente fez um levantamento específico aqui da esteira nova, ele pode variar um pouco em relação da esteira antiga, tá? Mas a gente identificou aqui o nosso principal, pode ter uma combinação deles, tá?
36% dos clientes que a gente analisou tinham apenas um motivo, os outros tinham motivos combinados, tá? Mas o motivo que mais apareceu foi esse de restrições em focar né, que tem alguns casos que são de difícil correção ali num tempo curto porque depende do cliente resolver alguma questão judicial ou tributária.
mas que tem casos que são, sim, contornáveis no curto prazo, né? Na sequência vem débitos, vinculares, então multa, IPVA, alguma coisa do tipo. que o cliente precisa... o cliente ou a nossa operação pode quitar, né? Seguido de UF divergente, situação do gravame e documentos copia e alerta dos pacientes.
Acho que a biometria vem, aí depois a gente entra numa gama de motivos que passa a ser bem pequena Então aqui já deu um bom noteador pra gente de quais seriam provavelmente as principais alavancas para a gente investir na política, no tratamento dos cruzones da política de contrato para ter uma taxa de aprovação maior. E aí foi um pouco do que...
mudou da nossa priorização e foi justamente elementos que vão atender os principais motivos que estão aqui para a gente tentar via operação. contornar esse fallback que teria sido derivado para a história antiga, somado com alguns outros pontos que a gente também identificou de necessidade.
que estavam rejeitando bastante cliente, como o Zé comentou ali, nas tarefas de back-office. Então a gente vê um conjunto de features que aumentariam a decisão de aprovação em back-office, ou seja, movimentando mais gente para essa etapa aqui da política de contrato.
E outras atividades que fariam mais gente ser aprovada na política de contrato Que hoje vem sendo um gargalo pra gente Bom, horror, achei que aqui tivesse aqueles outros casos que você levantou na sua planilha Não tem não, né? Então, daqueles outros lados que daí além da política de contratos tem os outros ofensores então, dos, de cada componente ali de renda, residência e vistoria, também a gente tá vendo
Ali o drop no back office de não aprovar, então esse foi outro item identificado. E tinha mais algum? Acho que era só esse, né? Não, só esses. Tá bom. Então, além da política de contrato, tinha esses drops da... do back-office que devem estar representados aqui no slide, gente, mas do back-office eu não aprendi. Esse slide é específico do contrato, aquele lá é um outro material, tá? Eu confundi então, desculpa. É, mas aí eu quis trazer isso também porque daí linka com esse slide, tá?
Então, a gente tem... Aí Zé, depois eu vou bater com você o percentual de cada iniciativa para casar com essas metas aqui, tá? Mas o que a gente está colocando para julho? para essa meta de 5% dos leads estarem na nova arquitetura. Então, a gente está priorizando essa iniciativa de grey zone da política de contrato para...
o cliente continuar, reverter ali a restrição que foi identificada e aí ele continuar, conseguir chegar até a assinatura. No back office a gente pegou esses três, esses três perfis aqui que daí também podem ajudar o cliente a seguir, então um da edição do endereço que é o cliente
chega sem o endereço ali preenchido ou tem alguma divergência do documento que ele mandou e o back-office não consegue ajustar, então esse aqui a gente vai estar permitindo o back-office fazer esse ajuste no portal de operações. mas aí você bate um papo com o Lucas, o Lucas falou vamos pensar na causa raiz né não de habilitar isso para a formalização, então vou dar uma olhada nisso também.
a renda mínima, então tem alguns casos que estão sendo recusados aqui porque o time de formalização tá sem visibilidade dessa renda mínima, então às vezes ele... bate o documento com a renda informada, e aí ele nega porque tá divergente, mas pela renda mínima, se ele tivesse essa informação, ele conseguiria aprovar. Então é outro que daí, esse aqui, não sei se o Gui tá aqui, mas a gente vai alinhar com...
com o time de trust ali, se eles podem priorizar esse daqui e de renda instável é para o cliente com esse perfil ele ser elegível, então a gente está adaptando a experiência para... ele informar os dados necessários para a gente validar essa renda e já alinhamos com o time de políticas também, de motores, para eles liberarem esse perfil também.
E a gente colocou aqui também B2B API, que já tá pronto né, o Léo Cruz tá aqui, então a gente só tá esperando o time de motores também. e liberar a elegibilidade lá com filtro de um parceiro específico e um percentual. Aqui eu só coloquei o tamanho aqui de PMG, tá pessoal, que a gente espera do impacto, mas aí é esse exercício que eu vou...
fazer com o Zé, depois da gente ver quantos por cento cada um traria aqui para essa conversão. Mas como a gente ainda traria isso mais para o final do mês, então ainda não impactaria ali. a mais na experiência. Então, refletiria aqui na elegibilidade, aqui na assinatura. Isso acabaria refletindo na meta para agosto, que daí a gente colocou 15%.
E aí estaria muito atrelado a novos perfis aqui, então trazer o IQ externo, que daí também foi um ofensor que a gente viu ali na parte de política de contratos. Então, o fato que o CCB-Mãe deve vir até antes, mas também começar a ter contratos, a entrega vai vir antes, quer dizer, mas até começarem a vir contratos, o reflexo seria aqui mais para agosto, que a gente colocou aqui também.
E de setembro a gente só colocou a parte do portal de operações ali pro time de crédito atuar em gray zone pra chegar nos 30%. Então seria uma escadinha de esses perfis começarem a... a irem convertendo mais. Pode falar.
Boa, isso aqui ficou bom. Uma dúvida, acho que a Bruna talvez consiga me ajudar. Você consegue voltar um slide? Essa situação do gravame aqui, é EQ ou é outra coisa? É, majoritariamente o que? Intenção de gravame... Ah, pode ser interna também, né? Mas é mais externa. Mas como a gente tem um filtro de... É externo, é externo, é verdade. Não, então, por isso que eu ia falar, se você tá atacando política de contrato, refluxo da política de contrato já agora, você deveria resolver esse também.
Então, não tem o que resolver do IK externo depois, entendeu? Isso, mas daí eu vou chegar nos slides da política do Waze, eu deixaria isso para depois. Tipo, eu vou focar nesse de restrições, o F de emergência. O que acontece é que a gente tenta filtrar antes quem tem IQ, eu acho que a gente faz isso, né?
pela próxima do bacém, a gente tá usando isso?
A gente filtra antes na PQ baseado na informação que o cliente forneceu no informe Ah, nem pelo bacenha, a gente não tá usando aquela informação A gente tem essa informação, a gente poderia usar Mas a gente está usando só a da informado. Isso, aí a gente vai verificar realmente em contrato, por isso que a gente identifica esses IQs aqui no final da esteira. É, porque aí você resolvendo isso aqui, você tira a legibilidade lá, né? Você não precisa mais ter o filtro, né?
É, parece importante, porque aí você libera duas numa só, né, você libera, você resolve o que passa, que é o erro da proxy, e você também pode tirar o filtro, então não sei se deixaria isso pra depois, não. É, não, tá aqui, né, como agosto. Então a gente já priorizaria esses casos em agosto.
Provavelmente seria um dos nossos primeiros temas já, porque eu acho que ele abre tanto um funil lá no começo Acho que 22% dos leads tem que é externo declarado no topo do funil Como também ele resolve uma parte do cliente que não declarou, mas que a gente descobriu mais pós-tomamente Esse Q ali, tá? Porque também tem um share desse ponto
É, que é o que tá caindo na grey zone ali da base de contanto É, aqui a gente acabou priorizando, é... Não vamos zerar ali os grey zones, né, nesse primeiro... esse primeiro momento aqui em julho, mas a gente tentou priorizar o que a gente já conseguia resolver, com o que a gente tem hoje de esteira, com o que tem maior impacto, tá? Então, foi um mix desse.
E essa ideia aqui representa da gente tanto atuar na conversão da esteira quanto em novos perfis. E aí só destaquei aqui que tem outras iniciativas que vão contribuir com conversão. Que é, por exemplo, o Keytrust Contracts está fazendo de assinatura em tela, vai trazer solução de OCR, a gente também vai ter os agentes ali que a gente já está tendo os papos com.
com o EI Factor de Backups e Sales, que está previsto para esse quarter também, tá? Então, devem ajudar na conversão. Aí, Ronaldo, o que eu falei ontem para a Tati é, nessas grey zones aqui, vamos tentar já derivar para o lugar certo, então tem coisa que não tem porque derivar para a formalização.
Porque exige uma tarefa do cliente, então isso deveria derivar já direto para comercial, na minha cabeça, então já deveria direto né, isso meio que tem que estar na regra da orquestração ali né. E aí, o que é de fato algo que eu tenho que fazer manualmente em formalização, deriva para a mesa de formalização. O que não é, deriva direto para a carteira do consultor, alguma coisa assim, sabe? Direcionar para o comercial.
A gente discutiu esse ponto, acho que faz sentido sim O único caso mais complexo, que às vezes vai acabar passando por formalização ainda Porque às vezes o cliente tem mais de um motivo Mas, se for um motivo de formalização, aí faria sentido, primeiro, passar por formalização antes de direcionar para o comercial Mas o caso que é puramente comercial, faz todo sentido
Boa, aí dando um zoom nesse Grayzone aqui que é a nossa próxima iniciativa até coloquei aqui na apresentação depois vocês quiserem tá tem o detalhamento das iniciativas aqui a gente colocou aqui para caso alguém queira ver tá mas não vou passar é nela falando do grey zone da política de contrato então que que a gente pegou é hoje só 17% dos leads são aprovados pela política de contrato
Então, tá sendo um grande ofensor aqui pra gente e a gente mapeou os principais ofensores e como a gente vai resolver eles. Então, a parte de restrições, que é o maior ali... E aí, Bruna, depois que você conseguir o percentual só da nova esteira, a gente traz aqui também. A gente tem uma solução que seria ideal, que daí não dependeria de...
formalização comercial, mas a gente vai avaliar ali o esforço de desenvolvimento sem depender deles, mas tem a solução paliativa que a princípio parece ser mais fácil pra gente. que é a gente, na política de contrato, vai identificar esse grey zone de restrições, a gente manda para o time de formalização avaliar se esse caso pode ser tratado ou não.
direciona para o comercial solicitar para o cliente essa regularização, o cliente regularizando, o comercial dá um ok nessa tarefa de que o cliente regularizou e aí o time de formalização valida e aprova. essa restrição. É bem manual esse fluxo, mas a gente sabe que a solução ideal seria ter só o cliente. A política já definiria quais seriam esses casos.
casos que podem gerar o refluxo ou não para o cliente, o cliente já receberia esse serviço ali na HUB, né, falando que ele tem esse restritivo para resolver e aí ele resolvendo ali na HUB já rodaria de novo a política. para aprovar esse cliente e seguir, sem já essa restrição. Então a gente vai avaliar esses dois cenários aqui, qual que é o esforço de desenvolvimento com cada um na semana que vem.
provavelmente a gente já consegue puxar um primeiro refinamento mais de negócio ali com o time, trabalhar essas soluções e aí a gente vai priorizar o que for mais rápido de desenvolvimento para a gente conseguir ter essas conversões na esteira tá. O segundo e o terceiro perfil que daí são de consulta de débitos e situação de piravame, esses aqui a gente já vai nascer com a solução ideal.
só dependendo do cliente. Então, na parte de débitos, a gente já vai disponibilizar para o cliente quais são esses débitos na experiência, os débitos veiculares, e aí isso já deriva para o time de BSP efetuar o pagamento. que ele faz o levantamento desses débitos nas AP. Então esse a gente já, time de estruturação e reestruturação, já está colocando de pé nesse formato automatizado.
E do Gravami, aqui que a gente falou do IKEA externo, a gente também quer seguir o mesmo caminho. Então a gente vai identificar essa restrição. e na experiência já vai orientar o cliente a resolver essa experiência via autosserviço. Então ele mesmo resolvendo, devolve pra gente o que tá resolvido, a gente roda a política de novo.
E da UF Divergente é outra que a gente vai avaliar se vai precisar depender do comercial para iniciar ou não. Então, nesse caso, quando é identificada a UF Divergente, o cliente tem duas opções. Ou ele pode fazer a transferência do veículo, ou se ele não tiver o endereço, ele tem que passar pra gente qualquer endereço dessa outra UF. E aí... Ops!
E aí aqui a gente pode... qual foi a solução mais simples ali, paliativa? O comercial receberia uma tarefa, né, dessa política que tá com o app divergente. Questiona o cliente se ele vai querer manter o endereço divergente ou se vai fazer a transferência do veículo. Ele faz esse ajuste ali junto ao cliente, seja de pegar o endereço ou...
validar essa transferência do veículo e aí a gente roda política de novo para poder aprovar ele. Mas a solução ideal seria... via autosserviço também, o cliente já sinalizar para a gente se ele vai transferir o veículo ou se vai manter o local, se ele mantiver ele passa para a gente o endereço, se não ele informa para a gente que ele fez a transferência e a gente roda a política.
Tati, eu ia só trazer um ponto sobre as restrições ali que tem aí na parte, né, por exemplo, a paliativa, se a gente for seguir com ela, não precisaria enviar para formalização, validar e aprovar no final, porque se a gente reexecutar a política e ela trazer sem restrições, a gente já pode seguir, porque daí a gente não vai ter problema para ir telegravando, então não precisaria de formalização naquele segundo, no último, na última validação.
E ali quando a gente fala de UF divergente, aquela etapa ali né, cliente enviou o endereço ou comprovante da transferência do veículo e rodamos a política novamente, é só um ponto que a gente não vai precisar validar o endereço da UF em si, né, se ele for por exemplo, ah eu vou seguir no endereço, eu moro em São Paulo mas eu vou seguir no Rio de Janeiro, a gente não precisa validar esse endereço, a gente só precisa coletar ele para inserir no gravame, então não precisa rodar
de política, de isenção de certeza, nada, é só pra registrar. É, não, de restrição... Desculpa. Hoje não faz mais certeza que não devia rodar política e validar automático? É que esse endereço, ele vai ser só para o Rio de Janeiro, é um endereço que teoricamente está no meu nome ou de algum familiar também, não é um endereço aleatório.
Isso, normalmente ele envia ou da residência que ele tinha quando ele estava com o veículo no Rio de Janeiro ou de algum familiar que ainda reside no Rio, mas ele faz mais isso mais por conta de taxas que é mais barato manter no estado de origem do veículo, né?
E a gente pode sim, por exemplo, rodar uma proximidade de residência normalmente acontece muito em Rio de Janeiro, São Paulo, Distrito Federal e Goiás a gente pode coletar aquele endereço, salvar, que a gente não faz isso, né? e rodar uma política por trás, mas hoje não precisaria rodar, por exemplo, intenção de residência, porque, de fato, ele não reside ali, mas vale a pena coletar esse endereço sim.
Do de restrições, só reagindo aqui, eu esqueci de falar mesmo, Bruna, obrigada. Até deixei o formalização aqui riscado, porque na solução paliativa a gente também vai avaliar... Se não dá para seguir com a solução ideal, na paliativa a gente também vai avaliar de não ter dependência do time de formalização, então a própria política poder responder ali se vai para o comercial, se o cliente pode resolver ou não, então daí no caso seria isso que você falou, Bruna.
Já chega direto uma tarefa para o comercial, avisar o cliente para regularizar essa restrição, e aí quando volta ali de estar resolvido, a gente roda a política também, não precisa passar por formalização. O Lucas falou só complementar esse ponto que a Tati falou, ali eu acho que a solução ideal é super viável e claro que eu não sei a parte técnica ali de tecnologia, mas porque hoje a gente tem a enfocar volta para a gente uma tabela com todos os eventos de restrições que pode existir.
Então, se a gente, por exemplo, basta que a formalização fala o que a gente pode ou não seguir, a gente manda para a formalização definir, igual eu estava falando com o Cori, eles passam para a gente o que pode seguir com o veículo, os fatos que a gente pode ajustar ou ter que trocar a garantia, a gente cadastra.
Então, não precisaria dessa solução paliativa de formalização avaliar, porque a política já faria isso. Então, a gente pode seguir dessa forma também. Vai dar um pouquinho mais de trabalho para parametrizar, mas dá.
É, eu acho esse ponto ótimo da Bruna, acho que isso aqui na verdade deveria ser premissa da solução paliativa, Tati, tipo, não faz nenhum sentido voltar para a formalização quando a gente tem a política de contrato lá para rodar, é só derivar para a política de novo.
Vamos tentar assumir isso como premissa, porque senão é mais um gargalhinho que a gente está colocando que depois a gente vai ter que atuar, e parece não ser muito complexo. Tá bom, então aqui a gente teria dependência só de comercial, que daí gera uma iniciativa para...
já estava prevista ali para ter o portal de operações para comercial e aí a gente antecipa junto com essa iniciativa de de Greyzone. Tá, outra coisa, ô Bruna, eu não sei se você tem isso, mas vale a pena olhar conversão por tipo de Greyzone? a conversão pós refluxo. Dá para fazer. É, tenta trazer isso para o pessoal aqui também porque eu sinto que o F Divergente, por exemplo, deve ter uma conversão mais baixa.
Algumas coisas a gente pode olhar aí, porque senão a gente fica gastando uma energia num negócio que, puta... Por exemplo, se o cliente tem que trocar de veículo, esquece isso aí, deve ser conversão... traço. Então se a gente conseguir identificar isso, putz, nem prioriza isso agora, tira isso da frente, sabe? Apesar dele ser um refluxo alto, a gente pode até assumir o descarte mesmo, não tem problema.
Só vamos olhar essas conversões aí no que der. Lucas, até para confirmar, aqui a gente acompanha por mais a conversão da política, se ele volta, se ele retorna, a conversão que vocês falam é de pago ou que de fato vira ou passa no final? De pago, é. que é de aprovado ou de aprovado depois na política lá depois de resolução da do refluxo do fluxo da grisona por exemplo como é divergente a primeira passagem da política ele foi pago no final. A gente é muito é isso aí deve ser muito baixo. Então acho que esse input é super importante aqui para o time para o Ronaldo para o time.
Porque é isso, senão a gente tá atacando coisa que resolve refluxo, mas não resolve nada na conversão e a gente tá gastando tempo.
Boa, você até me lembrou de um negócio que eu acabei não colocando aqui nesse slide então também tem a parte de hub refluxos que o time já tá atuando e também deve contribuir aqui para esses percentuais tá porque daí são coisas que o cliente não consegue resolver tá indo para o fallback daí você terá...
atual e aí ele vai continuar na esteira nova, tá? Então, sei lá, recebemos um documento fora da política, nesse momento a gente está descartando no becoffice, quando a gente tiver essa solução. já devolve para o cliente e enviar um documento aderente.
Boa, pessoal, essas eram as pautas de hoje, então acho que é só para a gente estar alinhado dessa mudança de prioridade aqui, de objetivo, né, mas que a gente ainda segue... com a questão de aumentar os perfis elegíveis, mas a gente acrescenta essa preocupação de conversão na esteira nova, tá?
O Tati, eu ia até trazer um ponto que eu estou revendo aquelas panilhas de Greyzone, né? Eu queria saber se para todo mundo funcionaria a gente ter dois motivos, que hoje a gente divide aqui em risco, dois motivos de Greyzone, né? Aquela que é tratável por um humano.
que eu preciso de um humano para analisar, e a que pode ser tratada de forma automática. Então, assim, eu queria saber se a gente colocar essa separação, fica mais fácil para vocês enxergarem o que tem que ser comercial e cliente, e o que tem que ser só formalização.
De repente, colocar naquela planilha, sabe, a gente fazer essas marcações, porque a gente vê duas formas a Greyzone aqui. Pode ser. Ajuda bastante, tá. Ah, então vou atualizar lá, porque, por exemplo, restrições, é uma Grisoni que é totalmente automatizável, é cliente comercial. Já a letra Zubacen, que tem ali 15%, 16% de Grisoni, não dá pra derivar e nem reprovar esse cliente, a conversão é alta, normalmente esses 16% a gente consegue reverter todo mundo pra aprovado, mas a gente não pode aprovar automaticamente, porque tem questões ali que tem que validar.
Telefone e tal. Bem lembrada. Esse do bocên é bom a gente falar, porque daí você tinha colocado lá que não daria pra contornar, mas eu entendi que tem alguns casos que dá pra contornar com o bocê. Marcel boa e quem tem a definição da grande formalização não consegue ajustar de forma automática a gente não consegue ter uma validação automática dessa grande direta do bacém mais formalização na mesa consegue reverter porque eles validam por telefone o cliente então eles ligam fazem algumas validações que não dá para a gente automatizar dentro da política e a gente consegue seguir a gente consegue aprovar então aquele 15 por cento que.
lá, que a gente falou, ah, não dá pra resolver, esse daí também, gente, era um ofensor que a gente levantou de clientes sendo barrados na esteira nova em relação à validação do Bacen, como é que era o nome? Alerta Bacen. Alerta Bacen. E aí, esses casos, pelo que a gente entendeu agora com a Bruna, dá para derivar para o time de formalização, analisar se dá para seguir ou não. Então é outro caso. Normalmente ele segue. Tá bom. Então eu vou incluir nessa listinha aqui, acho que é outro que a gente pode atacar também.
E esse é um sistemicamente... simples a gente implementar, porque é uma tarefa de decisão assistida de Greyzone que vai precisar para os outros, né? Então é meio que... É fácil entrar junto no pacote aqui para a gente fazer, tá? E eles não vão precisar do CRIVO, porque eles precisam saber da conjuntura do cliente, fazer a validação telefônica, o FaceMatch com documento de biometria. Feito isso, eles vão tomar a decisão ali, normalmente é de aprovação, a gente faz um filtro desses clientes, 90% eles conseguem aprovar, eles só não conseguem automatizar por conta da validação telefônica que tem que ter registrada.
né, então é um ponto que dá super para derivar para a mesa e dar prova. E até perguntar, gente, a gente não acabou não passando nos reprovados, depois vocês podem mandar para mim os que estão sendo reprovados pela mesa, residência e renda, porque eu dou um double check para saber se tá, tipo, a decisão tá...
indo pro caminho certo. Porra, perfeito.
É, Lucas, acho que é um ponto que você tinha provocado a gente de segmentar os novos perfis, né? A gente tem um controle de xero específico Para a B2B a gente já está nascendo com essa possibilidade, tá? A gente deve habilitar para um único parceiro, que é o...
Serasa... é Serasa, né, Leo? Eu posso estar com o de Serasa, perfeito Eu estava com o Piquepê, mas o Piquepê era o que a gente não ia querer começar no Codivis É o Serasa, e a ideia é que a gente pegue só um... Uma porção desses clientes do Serasa, tá?
Então vai ter esse controle mais fino ali pro perfil, pra esse perfil específico, tá? Porque é uma preocupação, porque conforme a gente for aumentando ali, né? Acho que os próximos perfis que a gente tá pra... para colocar, a gente já subiria a elegibilidade para uns 60% dos clientes E aí não daria para manter o percentual dos 35, porque senão a gente...
Bocanha é uma parcela muito grande da esteira, tá? Aí a gente faz esse controle mais fino por cada perfil adicionado Ou a gente diminui o share dos 35 para a gente poder manter esse subcontrole aqui A volumetria até a esteira tá com uma conversão bacana pra gente não impactar a originação. É, então a gente tem a capacidade só de fazer isso por canal, é isso?
A gente fez específico pra B2B, essa que a gente tá fazendo agora A gente fez aonde? O Tôres tá fazendo pra gente, tá? Mas acho que a gente pode nascer os próximos ali de... Garantidor e Q, já no formato semelhante, tá? Eu faria no mesmo modelo, tá bom?
E por que Serasa é deixar o meu responder que tem mais base do que até. Aqui foi mais uma decisão quase de negócio Lucas porque os outros parceiros a gente teve muitos problemas recentes então a gente ficou com medo de gerar mais qualquer impacto na esteira.
Isso gera mais atrito com os parceiros, principalmente o PicPay, né? A gente teve uma série de três problemas seguidos com eles, então a gente decidiu ir num parceiro que a gente estava menos atritado que... E que também não é 100% da originação, porque é um parceiro muito importante para a Alta. Mas é uma decisão que a gente pode tomar em conjunto, que a gente acabou considerando esses fatores para tomar.
Não, não, só pensando, porque na prática que isso aqui, esse fluxo aqui, ele só tem autoserviço por enquanto, né, então... A jornada de Serasa não é tão... Não sei se ela é óbvia pra isso hoje. Como é que ele tá derivando de Serasa pra Creditas hoje? Não me lembro das telinhas, você sabe?
Eu preciso ver, eu ainda não tô tão inteirado no Serasa, que a gente tava muito mergulhado no PicPay aqui e nos outros parceiros que estavam com problema, mas eu posso levantar isso pra você e a gente toma essa decisão. Acho que vale dar só uma olhadinha lá pra não ter uma quebra de tela de oferta muito alta, né? Senão não vai nem chegar ninguém lá na nossa tela.
Hoje a gente não tem esse problema porque o comercial pega mas dado que tem a fricção de ambiente ele começa na jornada do Serasa e depois ele vem para cá de duas uma. ver se está fazendo sentido o jeito que a gente está derivando ou ou vamos repensar se é realmente será que vale a pena. Mas tranquilo não é um gol aqui do meu lado é só dar uma olhada só nessa jornada de derivação.
Pode deixar, Lucas, a gente vai olhar assim Léo, o Wu-Shi não estressou bastante esse fluxo, tá? Então ele deve estar com isso aí bem afiado, tá? A gente está seguro que não ia ser um problema, mas eu acho que vale fazer um double-check, porque depois que a gente colocar para rodar, não é o melhor momento de a gente descobrir que não vai dar.
Mas a gente testou bastante, acho que não tá bem tranquilo o que daria certo pra fazer com o parceiro. Mas vou fazer um double check, pode deixar. Boa.
É isso pessoal, se alguém quiser aproveitar os últimos minutos, se não, terminamos.
Fechado então, pessoal. Bom final de semana. Tchau, tchau. Obrigado, gente.
