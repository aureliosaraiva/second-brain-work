---
title: Comitê Engineering Leadership
date: 2026-09-22
datetime_madrid: "2026-09-22 18:58"
datetime_brt: "2026-09-22 13:58"
source: notion-meeting-notes
notion_page_id: 3e3ed3be185b81ebb8d8cd1c40d560a6
notion_url: "https://app.notion.com/p/3e3ed3be185b81ebb8d8cd1c40d560a6"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 7936
raw: _raw/reunioes/2026-09-22_comite-engineering-leadership/notion-40d560a6.md
raw_id: reu-2026-09-22-comite-engineering-leadership
---

# Comitê Engineering Leadership

## Resumo

### Tarefas
**Portal de Operações - Seguros Novos**
- [ ] Entregar desconto comercial na negociação até última semana de outubro
- [ ] Entregar criação manual do lead em novembro (pode ser despriorizado)
**Comunicações e Integrações**
- [ ] Adriano conectar time de CDP (Tiago, Jônatas) com produto (Nath, Rafael Borges) para mapeamento Segment-Braze
- [ ] Concluir aquecimento de IP para e-mail transacional até meados/final de outubro
- [ ] Implementar evento de carterização na Twilio
- [ ] Aproveitar dois meses restantes da consultoria Turbine para migração Twilio
- [ ] Verificar se há customizações específicas de seguros na Twilio antes de migrar
**Discador e Olos**
- [ ] Nath decidir sobre fornecedor Olos até dia 25
- [ ] Conectar time de seguros com time de cobrança para obter feedback sobre Olos
- [ ] Acelerar processo de compras e jurídico após validação do Olos
**Migração de Dados (Compass)**
- [ ] Nubia fechar assinatura do contrato com Compass esta semana
- [ ] Começar trabalho com Compass na próxima semana
- [ ] Negociar com Compass redução de prazo de 3 para 2 meses
- [ ] Tiago verificar se há obrigações contratuais para encerramento de licenças SQL Server
- [ ] Pressionar Compass para enviar minuta de contrato ao jurídico rapidamente
**Business Intelligence**
- [ ] Concluir validação final da entrega da Queiroz até sexta-feira desta semana
- [ ] Resolver questões pendentes da migração BI esta semana
**Autosserviço**
- [ ] Nath levantar volumetria de clientes afetados por upload de documentos
- [ ] Entregar tela de upload de documentos (apólice anterior e nota fiscal) em novembro
**URA**
- [ ] Verificar se há dependências extras com time de comunicação para habilitar URA na Twilio
**Planejamento**
- [ ] Nath levantar iniciativas adicionais para fechar gap de 2,5% na conversão (de 5,5% para 8%)
- [ ] Ian fazer update de fechamento Q3 e andamento antes de Q4
**Próximas Reuniões**
- [ ] Incluir Lucas e Fábio (autos) ou Rebeca (home equity) conforme temas da próxima AMR de arquitetura
- [ ] Decidir se leva retro e plano de home equity para Monthly de sexta ou aguarda in-person
### Progresso
**Portal de Operações**
- Customização da oferta entregue na semana passada (quinta-feira em produção), já com aumento em fechamento de contratos
- Desconto comercial em desenvolvimento, previsto para última semana de outubro
- Criação manual de lead no backlog para novembro (baixa prioridade)
**Comunicações**
- Réguas de WhatsApp sendo implementadas (primeira entrega)
- E-mail transacional em processo de aquecimento de IP na Braze
- Segmento para Braze aguarda mapeamento de eventos do CDP
**Conversão**
- Arquitetura nova está em 7% vs 30% do modelo antigo
- Meta de 8% de conversão (baseline do legado)
- Com iniciativas mapeadas, projeção de chegar a 5,5% (faltam 2,5%)
**Migração de Dados**
- Banco BI em fase final de validação com Queiroz
- Compass terá contrato de migração de dados transacionais (apólices, leads, histórico)
- Migração de apólices dividida em 4 fases: 5 anos de apólices, 1 ano para renovação, 6 meses de leads, dados históricos no S3
**Contratos Reestruturados**
- Top-up de Auto Equity entregue, teve cliente se auto-servindo em 7 minutos
- Atraso por questões de CCB-Mãe impactou negociações
- Refinanciamento de consignado provavelmente será postergado para 2027
### Bloqueios
**Dependências entre Times**
- Aquecimento de IP depende do time de CRM e tem prazo natural que não pode ser acelerado
- Mapeamento Segment-Braze depende de alinhamento entre CDP (Tiago) e produto
- Carterização e discador dependem do time de comunicação
**Custo de Infraestrutura**
- SQL Server transacional custa aproximadamente R\$ 500 mil/mês
- Não pode ser encerrado até concluir migração de apólices
- Trabalho da Compass custa menos de R\$ 300 mil total
- Cada mês de antecipação no fechamento do SQL Server economiza aproximadamente R\$ 300 mil
**Migração de Dados é Gargalo Crítico**
- Migração de dados é o principal gargalo para toda arquitetura de seguros
- Renovação está parada aguardando conclusão da migração de dados
- Urgência em acelerar este processo pois impacta cronograma de outubro/novembro
**Decisão Olos Pendente**
- Testes do Olos até dia 25, mas já há uso em cobrança que pode fornecer input
- Risco de não ter discador se Olos não for validado
**Processo de Contratação**
- Compass tem processo jurídico demorado (contato lento)
- Nubia e Marília já envolvidas, mas precisa pressão para acelerar
**Risco de Atraso**
- Questionado risco de não ter tudo completo até final de novembro
- Risco de desenvolvimento considerado baixo, escopo bem mapeado
- Principais riscos estão nas dependências entre times, não no desenvolvimento
**Auto Equity - Portal de Operações**
- Decisão de desenvolver todas capacidades no portal mesmo sendo uso temporário
- Círculo vicioso: sem funcionalidades não migra arquitetura, sem arquitetura não migra agentes conversacionais
- Desenvolvimento estimado em 3-4 semanas

## Transcrição

Alô? Alô?
Valeu, tchau.
Boa tarde. Boa tarde. Boa tarde.
O Tiago, esse tijolinho aí atrás é de verdade? É de verdade. Tá. Quando eu tava reformando a casa lá, né, eu coloquei esse tijolinho aí, né, pro... Eu vou perder de colocar, mas o cara queria me matar, horrível.
Pernil, eu queria embalar no nível, é um absurdo assim, porque além disso, o cachorrinho tem várias falhas, então tem que ficar encaixando. não é tão preciso não, é... dá um trabalhinho, mas esse daqui é tranquilo eu tenho um que é bem pior porque aqui é onde a gente comprou
Tinha uma casa antes, né? A gente demoleu a casa, só que era uma casa bem antiga. E aí ela é feita com uns tijolão desse tamanho, assim, bem antigo e tal. E a gente quis se aproveitar, então a gente pôr a parede no corredor da casa inteira é com esse tijolo que é completamente imperfeito, cheio de...
Ele vai selecionando, tijolo por tijolo, por exemplo. Então, eles querem me matar, mas eu também quero matar eles, porque atrasou demais. Você quis montar um Databricks aí atrás, hein? É no Peru que tem uma parede famosa lá que tem umas pedras perfeitamente encaixadas assim milimetricamente.
recortadas? eu não sei onde é, mas eu sei onde você está falando é muito doido acho que é do Peru é do Peru, né?
Mas que cidade que é Maçã? Oi? Você sabe qual cidade que é do Peru que tem esse negócio aí? Não, eu preciso dar uma pesquisa procurada aqui no Google, mas a parede é impressionante assim, porque os caras sabem se lá... Quantos séculos atrás recortaram pedra a pedra milimetricamente e encaixaram? Só isso aqui, quero entregar uma coisa.
Boa tarde! Boa tarde! Boa tarde! Boa tarde! Tudo bem?
Tudo bem. Tudo bem. Às uvas, no São Paulo, vocês não estão, quem está em São Paulo agora mesmo? Somassan? Ah, Masuki também. Ah, certo. Certo. Segue a sua, São Paulo, o resto do Brasil.
Agora, agora não tá chovendo, mas no sul ali tá chovendo, né, Fá? De madrugada as janelas da minha casa estavam todas batendo, assim. Meus cachorros apavorados arrombaram a porta do meu quarto, subiram isso na cama Eu tive que dormir no sofá porque as minhas cachorras não conseguiam parar de chorar
O vento aqui em Porto Alegre foi 140 km por hora, então foi bem forte assim. Só para encerrar o assunto, é isso aqui que a gente estava falando ali, que é em Cusco. Essa parede. Essas pedras são gigantescas, assim.
Boa, boa. Aqui seguimos com o Noberau, hein, Aurelion?
Aqui na Espanha seguimos com o verão, que está bem quente. Sim, é verão e não chove nunca. a fazer um monográfico sobre o tema da arquitetura de seguros. Também podemos ter dez minutos para comentar algum outro tema, se terem algum outro tema oriente, aproveitamos os últimos dez minutos.
O tema foi que, falando com o Sérgio, ele estava um pouco preocupado com os atrasos que venhamos tendo na parte da migração de seguros. Eu combinei com ele a aprofundizar um pouco em entender a situação, como podemos acelerar o processo de emigração, etc. Eu tenho, estive olhando um pouco ontem, hoje, alguns pontos.
comentar, mas gostaria primeiro de escutar a vocês, Massana, Aurelio. E aí, com base no resumo, eu montei aqui os slides só pra gente seguir aqueles seis pontos que você colocou com a ajuda do nosso... Amigo Clodes Deixa eu colocar aqui
Então, você tinha colocado aqueles seis pontos, né, discutindo aqui em ordem, as funcionalidades do portal de operações. A gente tinha elencado quatro grandes blocos de funcionalidade que a gente precisaria ter para substituir o... O primeiro deles era a customização da oferta, que é quando o construtor abre a cobertura e pode pedir um recálculo para negociar.
essa oferta com o cliente. Ela foi entregue na semana passada, então na quinta-feira entrou em produção. A gente já viu alguns tics a mais ali de fechamento de contratos. Mas a gente ainda precisa acompanhar pra ver se foi uma coincidência ou se realmente a gente tá chegando num outro patamar que é o que a gente espera que aconteça Porque isso daqui é grande parte da funcionalidade que eles usam ali
Oh, mas desculpa, pessoal, só só dá um input.
tópico. Depois a gente tem o desconto comercial na negociação, porque outra coisa que eles fazem muito é... para cada segurador a gente tem uma margem que a gente pode dar de descontos. e eles aplicam esses descontos durante a negociação. Essa entrega é uma das próximas em desenvolvimento, está prevista para a última semana de outubro ali.
Bem na sequência. E, por último, e menos importante, a gente está colocando, a gente colocou no backlog, mas isso é uma coisa que pode ser despriorizado eventualmente, que é a criação manual do lead. Isso é muito útil quando você está convencendo uma pessoa pelo telefone e ela não criou o lead ainda, o operador pode criar esse lead e manualmente começar a partir dali.
sem ter que preencher o uniforme, né? Como isso é uma coisa que a gente espera que caia, seja pela adoção dos agentes, seja pelo próprio... pela própria migração ali para outras formas de negociação esse é um que está para novembro, mas eventualmente a gente pode desfriarilizar
Não é tão crítico, sim. Ok, entendi perfeito. Só uma pergunta, porque, no final do dia, aqui temos um pouco o mesmo desafio que comentávamos, não é, em pessoa, para a parte da autoequidade, com essas dependências. o portal de operação é, porque ainda temos operação humana, não alientica, então precisamos desenvolver para poder migrar a operação lá, não é? Então, o portal de operação está claro, mas entendo
Porque o problema é que no modelo antigo, como 30% do fluxo vai para o consultor, na arquitetura nova, em lugar de um 30, é com um 7%. Então isso está provocando parte dessa queda de conversão. Mas entendo que essa diferença entre 30% do antigo e 7% da nova arquitetura tem a ver com o Portal da Cura Suez, mas também tem a ver com outros temas, como a carteira Isassau.
as comunicações, quais seriam esses outros temas que temos que destravar para poder elevar esse 7% a 30%? Bom, das regras do WhatsApp, né, que a gente tem ali, a gente tá subindo já...
Está subindo, já eu me perdi aqui, das regras básicas que eles chamam dos itens de pós-vendas e o que está faltando. A gente tem o e-mail transacional que tá sendo, passando pelo processo ali de aquecimento do IP na Braze e etc. Então a gente tem ali uma...
Um processo que está mais... E aí, Aurélio, se eu puder me cumprimentar aqui, que está mais ligado ao setup, que tem um tempo ali natural que a gente precisa ter. O segmento para a Braze, a gente tem uma dependência de mapeamento de alguns eventos, ainda que a gente precisa...
que a gente precisa colocar, né, do segmento Fabrace. E o evento de carterização é principalmente porque a gente não usa um Zorro ou alguma coisa assim em seguros. A carterização, ela acontece dentro da Twilio. Então a gente precisa fazer ainda uma integração e um evento que dispara lá para Tuílio essa informação de quem, que consultor, que conversa.
está atrelada, está fixada com o consultor. Então, eu entendi os pontos do portal de operações que já falamos, eu entendi também o tema da carterização, precisamos carterizar os clientes para poder... enviar cada cliente a consultor correspondente. Os dois pontos eu não entendi bem.
É, qual? Aquecimento... Aquecimento e mapeamento. É, o ponto é que... As comunicações transnacionais, né, de rede... de comunicação, elas passam a ser configuradas diretamente na Brazy, e até então a gente não tinha esquema de envio transacional via Brazy.
Quando a gente vai fazer esse processo, a gente precisa criar um pool de IPs, IPs que vão ser dedicados a envio de comunicação internacional. A gente não envia comunicação de marketing no mesmo canal de que a gente comunica internacional. E aí então esses IPs juntinhos serão configurados.
para fazer tradicional. Então a gente fez o cadastro, o time que está cuidando da Brazier, fez esse cadastro, só que leva um tempo, precisa de uma janela de espaçamento, mandando pouco a pouco esses e-mails, para conseguir aquecer esse e-mail, então eu realmente consegui fazer o disparo.
Se eu disparar a comunicação hoje com IP não aquecido, a chance dele cair na caixa de spawn é altíssima. Então, é isso que acontece aqui. Então, a gente tem um prazo aí, uma estimativa aí, mais ou menos, parece que é até meados de outubro, final de outubro, para que esteja ok, para a gente começar a disparar com mais velocidade. Ok, entendido.
Posso fazer um comentário rápido? O mapeamento de segment brace, é isso mesmo? Segment brace aqui tem uma dependência com os times de CDP, Tiago inclusive, que é reencaminhar eventos de segment para brace para conseguir construir as regras transnacionais.
Parece que nem tudo está disponível na Breeze para que o time de CRM consiga configurar todas as campanhas em si, tá? A segunda é segmentação, tá, Ricardo? Falhou o depara dos efeitos do segmenting para ser enviado para a verdezinha. Só precisa, quem tá liderando ali do lado de produto, fazer um alinhamento com a TL pra gente conseguir priorizar. Ok. Deixa eu só fazer um complemento a esse ponto das regras do WhatsApp. É regra de e-mail e WhatsApp, né? Porque eu entendi que a primeira entrega que a gente vai fazer de régua ali é entregar o WhatsApp, que a gente não tá entregando hoje.
Aí a segunda é e-mail e a terceira é esse ponto da carterização que garante cadência, que vai garantir que a gente consiga ali atribuir para os consultores, gerar uma cadência, isso vai ter um ganho grande ali no processo de vendas ali também. Ok, então todos estes temas, ao final do dia, são críticos para poder avançar em melhorar a tasa de conversão, são um pouco os bargalos que temos hoje.
Porque depois o resto de temas, também, temos o tema do discador, o tema do autosserviço, e depois os outros temas têm a ver mais com o renovação que com o seguro novo. Mas estes que temos nesta página primeira são críticos. Temos algum andeito de acelerar o desenvolvimento? Outra pergunta, que risco temos de não ter todo...
completo a final de novembro, não é?
Eu acho o risco de desenvolvimento mais baixo, acho que é uma coisa mais assim, a gente tem o que precisa ser feito, o S&S mapeado E acho que assim, tem pouca chance de surpresas. E aí, óbvio, a gente tem que iterar um pouquinho em cima do desenvolvimento que eles vão fazer agora, pegar ali algumas...
Vou fazer algumas provocações para garantir que a gente antecipe problemas, mas essa parte do desenvolver as features me parece bastante confiável o que eles ofereceram ali pra gente de prazo, tá? Então, não temos nenhuma questão de ter dado negócio a algum ponto de como entregar a experiência do cliente ou do consultor mesmo.
que ainda precise ser cessado ou ser decidido.
não que tenha surgido algum questionamento a respeito das funcionalidades que a gente já está entregando. Isto está tudo sendo construído em conjunto com o negócio? Durante um tempo de produto, bem trabalhando nisso há um tempo, também não vejo muita chance de surpresas em relação à experiência
um tema que não tínhamos identificado, ou se abre de novo uma cuesta do negócio, ou desperdiçado cliente, ou do consultor, ou de portando pedaços. que pensávamos que já tínhamos fechada, mas de repente tem que ser valorada de novo, etc. Que comentemos, vale? Comentemos para...
tomar a decisão rápido, evitar atrasos por reabrir postos, eficar dias sem tomar a decisão e também por ver o impacto que isso pode ter de atraso sobre o programa que temos agora. Se isso acontecer em algum momento, levantamos a bandeira e comentamos.
Eu acho que, assim, dependência com o negócio eu acho que não tem, tá, Ricardo? Mas a gente tem aqui uma dependência com outros times para poder avançar. Por exemplo, a BRF de IP está relacionada, por exemplo, com o time de CRM ali, né? Aí a gente tem CDP aqui, né? Tá com Tiago, a gente precisa destravar esse ponto. Em vez de carterização e discador, a gente vai depender muito do time de comunicação para fazer, talvez, alguns ajustes necessários.
Então, assim, a gente tem um certo nível de dependência dentro de Produtec, né? Então aqui a gente precisa ver como é que a gente acelera e evita surpresa dentro da nossa área mesmo. Perfeito, andau. Se surge qualquer tema, aproveitemos o comitê semanal, porque aqui estamos as pessoas para resolver qualquer problema e tomar a decisão que tenhamos que tomar.
Se surgir qualquer tema, qualquer surpresa ou qualquer decisão, não há o que tomar. Traigamos a este comitê semanal, comentamos e decidimos. Desbloqueamos na mesma semana, ok? Beleza, aproveitando o Tiago com a mão levantada ali, acho que daqui, obviamente, o aquecimento do IP é um processo que toma tempo, etc. Mas eu acho que a gente pode conversar sobre esse mapeamento do segment e esse evento de fertilização, né Tiago?
É, eu acho que dois pontos aqui, né? Eu acho que um primeiro ponto que eu ia perguntar, trazer aqui com lições aprendidas, é o ponto que o Ricardo trouxe. Sobre alinhamento com o negócio, olhando para a caracterização lá na Twilio, tá? Olhando para as migrações que a gente já fez lá na Twilio, sempre essas definições de regra...
de negócio de controle da cicatrização não é o que dava mais trabalho. Então, eu fiquei só com uma dúvida, se essa parte de cicatrização dentro da Tuílio ela está... bem definida junto com o negócio eu acredito que sim porque ela já acontece na Twilio numa conta separada né o pessoal custa o pessoal costuma dizer que a gente poderia copiar tudo que tem da conta antiga para conta nova só que a gente provavelmente levaria um monte de
de coisa velha junto. Então, eu acho que, sim, a gente tem uma base de onde partir. Isso é algo que me dá bastante conforto. Tá. Sobre a Brand, eu vou falar aqui com o Adriano pra puxar... Puxar vocês ali, quem que eu indico, Jônatas, e de produto, quem que é lá? É a Nath. É a Nath e o...
Acho que pode ser o Rafael Borges, não precisa ser o Dionato Zanchi não, acho que ele se coordenou lá. Beleza, esse contemporâneo aqui, peço para o pessoal procurar vocês para ver como a gente encaixa aqui e eles se sinalizam se tiver algum problema. Só uma dúvida que eu estou em relação a Tuílio, porque nos alinhamentos ali do Instituto de Engenharia, quando a gente estava mapeando dependências com essa migração da Minuto...
O pessoal falou que eles que fariam esse desenvolvimento, até pelo seu contexto e afins, a gente iria acompanhar aqui, o time de seguros mesmo, tá? Só para entender se isso mudou é bom a gente realinhar isso porque senão necessariamente estava considerado lá no planejamento. A gente tem mais dois meses da consultoria lá da...
Eu tô com queiros na cabeça, mas não é queiros, é... Turbine. Enfim, fugiu o nome dela aqui. A gente vai cancelar e a gente tem dois meses ainda, a gente pode usar essa consultoria para fazer essa migração, só que a gente precisa... Aproveitar esses dois meses.
E no ano passado tinha uma questão de que a tuílho que a gente usava em insurance, se tuílho acredita, tinha algumas diferenças de uso. algumas customizações aí por alguns segundos não caiu no passado bem passado tá pode ser que já não seja mais uma verdade eu lembro que tinha algumas customizações na tuíla e algumas coisas mais específicas inseguros
um pouco diferente do que a gente tinha para o resto da Creditas, talvez os anãos lembrem desse histórico, assim, né? E aí quando a gente falou que seria a mesma coisa e tal... É só um alerta, assim, se não vale um double-check pra ver se é realmente isso ou temos alguma coisa ainda pra mapeagem diferente.
Acho que é um pouco desse ponto que eu trouxe, né, a gente tem muita coisa lá que nem é usada mais na Twilio, e pra... a gente poderia simplesmente transferir tudo Como plano B isso pode ser feito, eu acho, mas idealmente a gente deveria levar só o que depende da nova arquitetura, que é esse mapeamento menor, né?
Ok, então, resumo destes dois pontos, vamos tratar de acelerar, qualquer tema que requer uma decisão ou qualquer alerta, traemos a este comitê semanal, já seja de dependências dentro dos times de engenharia, produto mesmo, ou se é um tema do negócio também.
Mas continuamos, se vocês querem mais pontos. E as campanhas, elas passam a ser manuais no futuro. Hoje, a gente tem um discador automático dentro do AGM que seleciona os leads, prioriza, faz discagem em massa e distribui para os operadores. com o propósito de mudar para o modelo, mudar para o Whatsapp e sem abandonar, sem necessariamente abandonar esse canal de voz.
A ideia é que essas campanhas sejam selecionadas, a priorização dos leads já acontece na nova arquitetura e manualmente subidas para que a operação aconteça na ONU. Então a gente deixa de ter um sistema fazendo isso e a gente passa a ter algumas cargas de campanhas periódicas feitas pra lá pra eles poderem trabalhar no pescador. Tem que fazer isso?
São agentes de desenvolvimento, mas são algumas consultas que a gente já consegue executar na nova arquitetura. E a exportação depois, o upload aí teria que ser combinado com... o time da operação mesmo. Com que frequência seriam? O payload, só um ponto aqui, o payload aqui e preparação dessa campanha é feita pelo time de BP, tá?
Então o time de BP, conjunto de negócios, faz uma consulta SQL no nosso Data Lake, estrutura uma lista para quem quer ligar, sobe isso na ferramenta e a ferramenta prioriza com base em alguns critérios e começa a fazer chamadas no telefone para as pessoas.
E como sequência tem que fazer esse upload? Isso depende do time de PP. Eles que vão decidir com que frequência, se vão fazer várias vezes por dia, se uma vez por dia. Isso está mais no controle deles. No final do dia a tecnologia vai ser a mesma, mas para operar bem vamos ter que definir bem como vai acontecer isso.
Isso é uma coisa que a própria Michelle também tá envolvida e tá puxando, tá? Então, porque acontece mais mesmo fora de Projetec Então, qual é o processo para tomar a decisão, porque entendo que ainda não temos tomada a decisão de Olos, mas estamos testando esta semana, quais são os próximos passos para isso?
Bom, não vou ter uma resposta agora, eu terei que voltar para o time e puxar o que está... Mas o que eu entendi, eu estava conversando com a Nath, é que vai testar o Holos até o dia 25 E aí para se decidir se a gente segue com esse fornecedor ou não E aí a partir do momento que a gente decidir, aí vai se aprofundar em como que a gente vai implantar Mas eles estão testando para ver se decide pelo Wallace Sim, mas temos alguma alternativa ou não?
Eu entendi que eles estão olhando só para essa ferramenta. E já começar a trabalhar com eles, não? Sim. Ok. Só para dar visibilidade? Sim, porque se não validamos, temos um problema. Mas se validarmos, trataremos também de avançar rápido com isso. Quer dizer, não demoremos horas, semanas para festar o contrato.
passar por jurídico, passar por compras, vamos tentar realizar... Uma vez que a gente já tenha validado, realmente o fornecedor que realmente... poder dar esse serviço que precisamos para a parte de discador. Guardo o tempo que seja, porque provavelmente não vai ser um tema estrutural de longo prazo, mas tratemos de acelerar um pouco esse processo de compras, etc.
É, só um ponto sobre o discador aqui, tá? Eu vou ser bem chato ali, tá? Em a gente não buscar outra alternativa com o Alves, tá? Porque é muito comum, né? A gente... Não consigo fazer tal coisinha aqui. Aí, não, eu preciso contratar um outro fornecedor.
E aí, o que acontece? No final do dia, a gente começa a contratar um monte de fornecedor de discagem, tá? De ferramenta, porque a gente não quer mudar uma vírgula no processo, tá? É isso aí. Esse problema aqui, eu invitaria o Máximo a gente ter que contratar outra ferramenta. Sim, mas o meu ponto não era de contratar duas ferramentas, era de se de repente os testes ficarem ruins.
a conclusão de que a Olos não pode ser o fornecedor de discados, precisamos ter outra alternativa, se não, não temos discados. Mas vamos confiar que a Olos vai dar certo e que podemos começar pronto a trabalhar com eles.
e da sobrecaptura de documentos, né? O processo no legado, a gente não solicita hoje documento nenhum, upload nenhum para o cliente, a gente solicita dados. número de RG e coisas desse tipo. Quando existia a necessidade do upload em documento em dois cenários, que são em algumas situações que a pólice anterior precisa ser enviada
E a nota fiscal do veículo quando é um veículo novo, aí a gente precisa fazer o upload da nota fiscal. Pra isso a gente vai, a solução vai ser fazer, criar uma tela de upload ali pro cliente fazer isso e isso também tá previsto em novembro. A volumetria ainda estava sendo levantada, de quantos clientes são afetados por isso? Então a Nath está trabalhando lá, acho que não deu tempo ainda de ter um update antes daqui da nossa reunião.
Mas é um volume bem menor do que os seguros novos, que é o 90% do nosso tempo. Antes disso, se já estamos usando óleos, o que fazemos fazendo testes, né? É o meu cachorramento. Não sei, já testamos durante tempo, na cobrança, então não sei, imagino que são times diferentes que
Vamos conectar, por favor. Estamos onde estamos, já está, mas não perdamos mais tempo fazendo testes o resto dos dias da semana, se já temos outro time dentro da casa. que está trabalhando com o espaço de tempo e pode dar input direto de como estão funcionando, que serviços estão dando, se tem algum problema técnico de funcionalidades, etc. Vamos conectar as pontas aí rápido para...
começar essa décisa quanto antes, porque seria curioso que a conclusão fora que não, quando já estamos trabalhando com eles. Mas, indo até os documentos de autosserviço, concordo, o tema de autosserviço é um porcentagem muito pequena ainda, não é crítico para poder avançar nessa migração de volumetria.
Mas, ao mesmo tempo, é uma estratégia de futuro clara, queremos crescer em autosserviço. Então, se temos que priorizar, eu concordo que não é um tema crítico urgente e que podemos deixar para novembro. Mas, ao mesmo tempo, não sei se é um tema que podemos paralelizar com alguma pessoa para poder ir trabalhando em paralelo já, não ter que esperar a final de novembro.
Porque, de novo, não é urgente desde o ponto de vista de porcentagem de migração, mas quanto antes podermos ter um bom processo de autosserviço. Antes vamos poder crescer também nesse âmbito que vai ser, deveria ser nossa primeira aposta, que o cliente possa se autosservir, como primeiro ação de todas e que se aposenta e cresça continuamente, e depois já teremos os salientes conversacionais.
de transbordo humano, etc. Simplesmente oiemos vocês e poderíamos... Eu entendo também que isso é um desenvolvimento com um escopo bastante delimitado. capacidades de captura de documentos, podemos ter um desenvolvedor trabalhando duas ou três semanas sem isso, em paralelo, desde já, e fechar isso em outubro também.
Deixa eu só fazer uma pergunta aqui, Marcelo. Eu estava conversando também com a Nath com relação a esse ponto e a gente tem hoje um paliativo para isso, certo? para documento como que funciona hoje é hoje você diz na arquitetura atual na que a gente está na no gene
É o consultor que faz o upload. Ele faz o upload? Então, porque eu estava conversando com ela e a impressão é que isso não vai trazer tanto ganho de conversão. Não, não sei se... É mais nesse sentido mesmo da gente caminhar no passo futuro aqui. É que se tivesse que, por exemplo, né Ricardo, trazer um desenvolvedor para trabalhar paralelo...
Esse desenvolvedor vai deixar de fazer alguma coisa que talvez seja mais relevante para a gente migrar agora, só para a gente ponderar. Sim, concordo. Enquanto a priorização do desenvolvimento, concordo que este é um tema do final de novembro, do final do backlog.
Então, se pudermos trazer alguma pessoa a mais, talvez temos outros temas que seriam prioritários a este. Mas, não sei se... O meu comentário era... Porque não sei se esse é um tema mais separado, que é mais fácil de paralelizar, que os temas que estamos falando de portais de operações, comunicações, estão mais interconectados, tem mais dependências, não sei.
Valoremos, afinal, o único input que eu posso dar aqui é que concordo em deixar para o final do backlog, porque não vai ter impacto na migração. Mas que também, como é um tema bastante independente do resto, podemos paralelizar para acelerar o desenvolvimento desse canal de autosserviço, também estaria bem.
Mas não é tão crítico, concordo que não é tão crítico.
E aí, os dois últimos tópicos que você tinha levantado ali, tá como 5 e 6, mas eu acho que... Ô, Maçã, desculpa aí, cara, te interromper. Só um ponto anterior que eu também tava conversando, que é URA. Que a gente precisa também habilitar a URA no nosso telefone ali, né? Que hoje a gente não tem o telefone do legado na nova arquitetura.
Eu entendo que isso era uma funcionalidade da própria Twilio, que a gente ia utilizar por lá as próprias ligações e não uma URA... Então, mas tem uma atividade, pelo que eu entendi aqui, que é habilitar a nossa aura do legado na arquitetura nova, que é, no fundo, expor para o cliente o telefone que a gente tem hoje ali para o cliente, se ele quiser ligar.
E como tem um percentual de conversão razoável associado a isso, eu acho que vale a pena a gente dar uma... fazer um double-check aí, se tem esse tema pra mergulhar também. Eu tô tentando resgatar aqui, junto com o time de Communication Arts. uma discussão sobre o Ura, discadores, a Fins que a gente já teve no passado aqui, tá? E aí... só tenho dúvidas se... hoje a gente não tem Ura lá na...
A tuíla é por padrão, não sei se você lembra aí, se você não tá no sistema, né? Eu acho que é...
é pelo que eu lembro não é tão assim uma úria programável que a gente tem lá na Twilio até onde eu lembro faz um tempo já mas até onde eu lembro o fato de a gente estar usando ainda o Zenview era só por uma questão de priorização mas que não tinha nenhum impeditivo de a gente usar o da Twilio para isso.
Eu vou só resgatar aqui pra garantir que a gente consegue fazer lá, que a gente não tem nenhuma dependência extra com communication pra essa parte de Uber. Boa. Se tiver eu sinalizo para vocês. Ok. E aí Marcelo, só para fechar essa parte de Seguro Novo, a gente fez um compilado de todas essas iniciativas de Seguro Novo, a gente chegando a uma conversão de 5.5.
Então, falta 2,5% para o 8%. O que eu pedi para a Nath é levantar temas adicionais, enfim, iniciativas novas aí para a gente chegar no 8%. Sim, o ponto é... Como objetivo final de todo este trabalho, além de ter a nova arquitetura, que é um objetivo em si mesmo, é que temos que chegar ao baseline de 8% de conversado que temos no sistema legado.
Então, é um pouco que mapeemos como todo backlog de trabalho, desenvolvimento que temos daqui para a frente, outubro, novembro, nos ajuda a dar saltos nessa tasa de conversado para tratar de estar perto de 8%. E, se não, que coisas estão faltando, para antecepar se vamos ter alguma falta de casa de conversado, inclusive quando já estemos.
a final do novembro, havendo feito todos os toques por então, estão andando do barco Vamos analisar isso, vamos analisar isso para ver o que ficaria pendente ou porque ainda estamos vendo esse gap de dois pontos e meio.
Ok, passamos à renovação, não é? E uma cópia desse banco transnacional que é o de Business Intelligence, que é de onde saem os relatórios, etc. Esse de Business Intelligence já tinha um projeto desde o ano passado para fazer a migração para... para dentro do S3, para a gente poder consumir com Redshift ou com Databricks na sequência, usando o S3 como fonte. Esse projeto atrasou-se, teve ali uma série de percalços ali, o Tiago...
está acompanhando mais de perto, mas a gente está no momento agora de encerrar esse projeto com a Queiroz, que é a empresa que fez... essa migração. Em que ponto a gente está? Na semana passada eles fizeram uma entrega que acabou faltando um campo importante lá para alguns relatórios eles pediram para revisar
E agora eles estão fazendo a validação dessa entrega corrigida da Cables, a expectativa é que nessa semana isso acabe. A meta sempre foi... encerrar isso em setembro para a gente já poder fazer o desligamento desse SQL Server, desse banco de dados. Então isso, a expectativa é sexta-feira isso tá concluído.
Vamos manter um pouco apressado para que as questões que podem ficar pendentes sejam resolvidas esta semana para verdadeiramente fechar esta semana, ok? Tô só validando aqui com... Desculpa, mas se é só pra complementar você. Tô só validando com até mesmo se eles já fizeram um ajuste. A Mi, como ela saiu de férias, ela... Eu não sei quem que tá tocando do lado dela, eu tô tendo dúvida, meu tio.
O Arthur, eu fiquei com ele ontem, ele me deu esse update de que até o final da semana isso teria acontecido. Eu perguntei pra Thamires agora há pouco, ela deu mais ou menos essa mesma... De ontem pra hoje não teve novidade ainda, mas... Eu vou dar uma pressionada aqui no evento, me dá peração. É só o ValidEye. Agora eu acho que é a validação e torcer para que não tenha sobrado nenhum item de...
de ajuste, depois desse último.
E aí o quinto que eu acho que é um pouquinho mais, tem mais detalhes aqui né, que é pra esse banco transacional que a gente tem suportando o OGM e a produção do legado né. A gente dividiu esse projeto em quatro fases, por assim dizer. Uma delas, a quarta nem tá listada aqui, tá condensada no último ali, no último ponto, né? Que uma é as apólises que a gente emitiu, a gente precisa ter cinco anos de apólises.
Então a gente vai fazer a migração, e essa migração não é um ETL simples, não é de banco para banco, é de extrair as informações do banco, de transformar e de fazer um processo de upload por chamadas de API. nas nossas APIs internas, o recorte de 5 anos seria aquelas que a gente precisa por razões legais.
de ter carregadas, mesmo que elas não sejam mais válidas. Para renovação, o recorte é de um ano. E esse é um dos pontos que a gente tem que tratar ali, porque essas apólices de renovação são o que a gente precisa priorizar para destravar os agentes. renovação. Mas assim, isso é um recorte temporal dentro do trabalho mapeado ali de cinco anos.
Os leads, em algum momento a gente vai precisar dos seis meses no momento do desligamento da plataforma antiga porque durante seis meses esses leads são tratados pelo time, pelos consultores, eles são reaquecidos, eles têm contatos ali para... Então, a gente precisa levar isso no dia final, ali, esses seis meses. E o último bloco, grande bloco de trabalho, é a gente ter todos esses dados históricos.
carregados no S3 e convertidos, de uma maneira que a gente possa usar as nossas ferramentas, seja o Databricks, seja o Redshift, para consultar, porque a gente não vai ter mais SQL Servers na empresa. O último das fases que eu mencionei ali, que seria uma quarta, é um backup físico da SQL Server para a gente manter guardado como última alternativa, mas toda e qualquer informação que a gente precisar do histórico por conta de auditoria...
ou qualquer assunto legal, esse projeto contempla deixar esses dados no S3. Então, este tema, para mim, é o mais urgente de tudo. Mas sobretudo porque vai ficar o gargalo dentro de dois ou três meses. O resto de temas, já temos um cronograma, outubro, novembro, podemos ter algum atraso, esperemos que não.
Vamos avançar bem, eu acho que, com seguro, não vou mais renovação, estamos parados, não parados, porque estamos fazendo alguns desenvolvimentos em dados reais, etc. Realmente, temos o cronograma pendente de concluir essa migração de dados para realmente poder fazer a migração de renovação. Então, para mim, o principal gargalo de todo o plano de migração a nova arquitetura de seguro é este, a migração das ações.
Então, desse ponto de vista, temos que acelerar. Eu já pedi à Núbia que temos que fechar a assinatura esta semana. Esta semana tem que fechar, tem que fazer um esforço com o jurídico, com compras, vocês, na parte técnica. Fizemos já a assinatura do contrato com eles, e fechando esta semana, tratemos de começar já na próxima semana o trabalho da Compass, isso por um lado.
Logo, em quanto ao esforço, entendo que o cronograma era um trabalho de três meses para fazer toda a minha graça. O meu ponto é tratar de forçar. acortar isso a dois meses, ou o que possa ser, por dois motivos. Primeiro, porque entendo que, no final, é um trabalho de emigração de dados, que, no final, é um trabalho que, normalmente, se você tem mais pessoas trabalhando, pode correr mais.
Não é como um tema de desenvolvimento de um sistema que tem dependências e que tem certa sequência, linearidade, não, normalmente está migrando dados de um banco de dados a outro banco de dados. Quantas mais pessoas trabalham em paralelo, mais rápido deveria poder ir. Isso por um lado. E por outro. Porque, como eu disse no último bullet,
não podemos fechar o SQL Server transacional até fechar a migração das apólices. Mas o tema é que o custo que temos de SQL Server... Mas também VI, o que eu entendi é que está perto de R\$ 500 mil ao mês Então, todo o trabalho de compasso são menos de R\$ 300 mil
Então, se podemos reduzir de 3 meses a 2 meses, inclusive aumentando o custo do Compass em R\$ 100 mil, é muito rentável. Porque se podemos anticipar o fechamento de SQL Server um mês, vamos ahorrar, não sei se todos os R\$ 500 mil, porque partes também o banco de BI, mas talvez R\$ 300 mil ou...
Então, desde esse ponto de vista, tanto porque entendo que podemos paralelizar, como por ahorro de custo que vamos ter em quanto ofecemos, esse pode ser... Deveríamos falar com a Compass para ver em que medida podemos acortar o prazo de 3 meses a 2 meses Inclusive se isso pode ter algum custo adicional para a gente Uma dúvida a mais para o Thiago, a gente consegue encerrar isso aí a qualquer mês? A gente não tem como?
estabelecido? Não sei, me acostumei, porque se eu tenho um contrato no ano e não dá, não faz sentido a gente acelerar também, sabe? Porque, de qualquer jeito, eu vou ter que pagar, né? Mas você está falando da encerramento do SQL Server com o BI? Sim, se a gente consegue encerrar...
Conseguimos encerrar hoje. E eu posso encerrar sem nenhum tipo de cláusula contratual. Ah, você está falando do projeto com aqueles? Foi um pacote que tem projeto fechado. A gente está negociando agora com eles o valor final. Inclusive, a gente está pedindo uma redução do valor que a gente teria que pagar para eles.
A gente está negociando isso. Mas, Thiago, acho que a pergunta foi mais no sentido das licenças de SQL Server e etc. Ah, tá. Tá, tá, entendi. Então, na verdade, a gente, eu acho que a única questão que tem que dar uma verificada, mas eu tenho quase certeza que não tem, é se a reserva.
na AWS dessas máquinas, mas a gente, quando a gente migrou pra, quando a gente teve um problema do SQL Server e a gente migrou... para a AWS, ali, e o licenciamento com a AWS, a gente paga PSGO, então na hora que a gente encerrar... A gente não tem que ter nenhuma obrigação contratual com a Microsoft ou coisa do tipo, né?
Mas sim, para fechar o loop temos que fazer isso. Primeiro, assinemos o contrato esta semana. Segundo, tratemos de começar o trabalho na próxima semana. Terceiro, no contrato, tratamos de acortar a dois meses, se pode ser, inclusive pagando um custo adicional. Com isso, vejamos, Tiago, como temos que fechar também essas licenças, qualquer derivada que poda ter, se anticipamos um mês.
e o fechamento não é sequele. Eu tenho quase 99% de certeza que não tem problema aqui, tá? Já estardei aqui, eu trago o retorno para vocês.
E só para dar um último update, eu já cobrei o pessoal da Compass porque eu acho que eles não tinham mandado ainda a minuta de contrato para o nosso jurídico, a Nubia e a Marília já estão na thread. Agora, eu vou apertar lá a compas pra gente andar rápido com isso, viu, Ricardo? Só um ponto de compas, tá? Contato com eles é muito demorado.
A gente demorou um tempão para conseguir fazer um contrato com eles, então vão ficar em cima da reservação. Os retornos são bem... Hora que fecha eles trabalham muito bem, mas até deixar o contrato é muito demorado. E a Nubia também elogiou muito a proposta que eles enviaram, comparando com a que a Queiroz tinha. Puts, eles levaram um nível muito mais profissional, tanto que a gente...
se sentiu bastante confortável em seguir com eles e contratar. Mas aí sempre tem um más, né? É o jurídico eleto. Então, jurídico deles, jurídico nosso, tem que combinar um redação do contrato que possa funcionar para ambas partes e fechamos.
Ok, pronto. Vamos continuar seguindo um pouco isto de perto para tentar acelerar, como falamos. Logo, por completar um pouco avisado do programa de arquitetura... A Auto Equity já falamos, em pessoa, um pouco sobre a problemática do Portal de Operações, a decisão foi que queremos desenvolver todas as capacidades necessárias no Portal de Operações, porque não temos outra forma de avançar.
Inclusive sabendo que vamos fazer uso delas durante pouco tempo, desse ponto de vista vamos tratar de fazer da forma mais sencilha, barata possível. Mas se não estamos atrapados em um círculo vicioso, se não temos funcionalidades de portal de operações, não podemos migrar a nova arquitetura. Se não podemos migrar a nova arquitetura, não podemos migrar os salientes comercializantes de vendas.
Então, temos que destravar isso. E então, como o Aurelio comentava, que talvez em três, quatro semanas poderíamos ter esse desenvolvimento pendente de portado para ser feito, e já destravar isso. poder acelerar a migração, que é o que está frenando agora a taxa de comersal, o mesmo jeito que seguros, e como consequência disso poder também avançar com a migração.
E o outro tema era de que também falamos no in-person, de Home Equity, então eu convoquei para... próximo em pessoa fazer seguimento disso, e o que falamos, que era começar fazendo um pouco de retrospectiva do programa de arquitetura da Auto Equity, que aprendizados tivemos, que coisas poderíamos haver feito melhor.
que faríamos diferente se começássemos hoje a migraçar a nova arquitetura da Auto Equity, e partindo desses aprendizados, definir um pouco os princípios básicos de como fazer o processo com o home equity, antes de entrar já nos detalhes da esteira, da jornada de clientes, etc, que isso ainda vai ter certas dificuldades nas próximas semanas, meses, habrá que ir vendo mais.
Esses princípios de partida devem ser claros, ou vemos isso na próxima impressão dentro de duas semanas, não é? Ricardo, a gente na modernização de arquitetura de sexta, na Manfleet, a gente tem um capítulo para falar disso, né? Retro, está na pauta. Retro, auto-equity e plano de...
princípios e plano de home equity. Ok, ok. A gente tá preparando um material prévio disso, hoje a gente já fez uma reunião, a gente vai fazer uma outra amanhã, e aí a gente chega no material e circula com você, se você achar que faz sentido a gente mantém na pauta, senão a gente joga pra depois do imposto.
Sim, não sei se será um pouco prematuro porque é um tema que eu acho que requer um pouco de discussão, mas podemos ver, podemos ver. Por que está na pauta? Tá na pauta que a gente fechou essa semana, eu e você, a gente fechou, na pauta da Monthly, nas sugestões, você colocou como uma sugestão de falada retro... Eu coloquei, pode ser, pode ser.
Sim, sim, estou tendo agora sequência, mas vamos ver que temos, em função disso decidimos se levamos ou esperamos a ter essa conversa no in-person e levamos a próximo in-person. a próxima AMR. Nalu? É super rápido, vou tentar fazer um pitch de até 5 minutos, mas falando de todos os outros temas de modernização que a gente também tem lá...
Não vou entrar em todos os temas, mas tem uma parte que tem me preocupado mais que tem a ver com os nossos OAS, que são os contratos reestruturados, que eu acho que é importante trazer visibilidade. reestruturação de contratos, a gente tinha uma meta para que neste momento do ano, fechando o Q3, nós teríamos topato e auto-equity na nova arquitetura e nós teríamos as negociações.
as features que já temos de negociação para AutoEquity também, a gente tá atrasado, a gente terminou os desenvolvimentos de top-up, mas por conta das questões de CCBMAN e tal, a gente teve muita alteração relacionada ali a como ia funcionar o top-up, então isso acabou impactando.
Eu tenho uma agenda hoje com o time pra eu entender se entrou algum lead na esteira já, no novo fluxo de topap. Pelo que eu entendi, teve um cliente já que conseguiu se auto-servir em sete minutos na esteira de topap até o dinheiro cair na conta dele.
Então, acho que é promissor, mas com a questão da CCB-Mãe, a gente acabou tendo muitos percalços mesmo. E aí, a gente não conseguiu avançar na parte da negociação. Então, a gente carrega uma dívida para a Q4, tanto modernização de collections quanto estruturação, reestruturação.
em termos de refazer a base arquitetural das negociações das discussões que a gente tá tendo da nova gestão de portfólio é aquela questão que A gente vai criar uma barreira ali. Provavelmente a gente entra esse ano com uma solução de inteligência, muito ainda mais parecida com o motor, alguma coisa mais caseira.
mas que depois, para o ano que vem, possa evoluir para algumas discussões que a gente está tendo ali e vai começar a puxar com o Sérgio, tá? Mas é só trazer. A gente também tem um atraso ali e a gente está tentando correr atrás. Existe uma grande probabilidade da última coisa dos contratos reestruturados para esse ano acabar por conta desses atrasos escorregando, que é a parte de refinanciamento de consignado.
Até porque agora, com tanta coisa ali no portfólio de consignado, mexer ali está difícil, questão de banguelas e tal. Então, acho que a gente vai focar nas negociações e topar pedir autoéquity. E essa parte de conseguir nada, eu acho que a gente vai acabar postergando para o ano que vem. Que tem impacto nos nossos laços.
Mas, estamos onde estamos, eu acho que o importante é os aprendizados, para pela frente. E, logo, eu ia pedir a Ian... fazer um update de avanço com o fechamento de Q3 para também anticipar onde estamos antes de chegar a Q4 final do ano. Claro, provavelmente Ian contactará com vocês nas próximas semanas para fazer esse atleta.
Eu vou só passar uma última coisa, então assim, não tem nada a ver com o papo aqui, se alguém quiser comentar alguma outra coisa antes, por favor. Não, temos que fechar já, mas comentamos aí se quiser. Eu acho que talvez o Lucas, pra falar de autos, se a gente for falar de Rômeo e a Rebeca seria uma coisa que a gente ficou de trazer pra você também avaliar pra gente incluir.
Sim, sim, eu acho que boa ideia em função da agenda, dos temas que vamos falar. Se vamos falar de autos, devemos ter Lucas, talvez Fábio também, se vamos falar de jogos, Rebeca, sim. Como a gente não tem muita certeza de quem está controlando essa agenda, se é o próprio Sérgio, se é você, então a gente...
Eu acho que você pode... Marcos, como você estava coordenando um pouco a agenda, colhemos isso, não? É, o que eu tô... Cortou um pouco, aí eu não vi o resto, mas o que eu entendo é, se não for o home equity e aí se o foco da discussão ficar muito em insurance, eu acho que a Michelle, ela tá de férias, então nesse...
Talvez não faça sentido trazer ninguém, porque vai ser pouco de auto e a discussão vai ser maior na insurance. Sim, é que eu não lembro agora ainda para modernizar, estivemos vendo a EI. Eu lembro que estivemos vendo a AI, sei que FAS, Anon estavam vendo para a parte de Infosec, a Telo temos uma agenda mais fixa, mas eu não lembro, comentamos isso? Eu não lembro o que comentávamos.
Aí é nada.
Foi na graça que eu estava de férias, então... Não, não, eu estou falando o que eu comentei com o Ricardo no Slack. Estes dias? Está seguro, você? Vou te copiar aqui.
6 e 37? Sim, pode ser, pode ser. 6 e 37. Sim, sim, sim, estou lembrando agora.
Sim, certo, certo. Não, então, efetivamente, seguros, bom, vamos apresentar, sim, de facto eu comentei a Ossério, que levaríamos também para a AMR de arquitetura, sim. Vamos chegar a seguros, mas, efetivamente, o Michel está de férias, não temos muito o que fazer aí.
Logo, retro, autoequity, modernização, home equity. Eu acho que não precisamos, Lucas e Fábio, para retro porque a retro é mais aprendizado desde o ponto de vista do time de produto, engenharia, etc. Modernização de Home Equity, talvez sim, poderia ser interessante que estivera a Rebeca, mas isso provavelmente vão ser os últimos 15 minutos da Modly, talvez podemos comentar que...
Se ela quer unir-se nas últimas minutos, não?
Ok, perfeito. Obrigado. Tchau pessoal. Obrigada pessoal.
