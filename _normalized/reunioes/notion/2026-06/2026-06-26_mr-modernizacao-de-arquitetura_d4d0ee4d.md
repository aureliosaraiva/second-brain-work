---
title: MR Modernização de Arquitetura
date: 2026-06-26
datetime_madrid: "2026-06-26 13:01"
datetime_brt: "2026-06-26 08:01"
source: notion-meeting-notes
notion_page_id: 38bed3be185b81478412caf6d4d0ee4d
notion_url: "https://app.notion.com/p/38bed3be185b81478412caf6d4d0ee4d"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4734
raw: _raw/reunioes/2026-06-26_mr-modernizacao-de-arquitetura/notion-d4d0ee4d.md
raw_id: reu-2026-06-26-mr-modernizacao-de-arquitetura
---

# MR Modernização de Arquitetura

## Resumo

### Tarefas
- [ ] Ajustar slides da apresentação para explicar estratégia de percentual dentro do 1% antes de escalar
- [ ] Considerar mover quadro resumo de componentes para o final da apresentação
- [ ] Avaliar se deve incluir ou remover bloco sobre suporte a múltiplos produtos
- [ ] Complementar detalhes técnicos nos slides conforme necessário durante a apresentação
- [ ] Renan, Ronaldo e Tati precisam acelerar entregas e acompanhamento de dependências (Trust, Contract, Biometria, Mark)
- [ ] Entregar componente Trust até terça-feira
- [ ] Subir regras de comunicação para Seguros que estão pendentes
- [ ] Comunicar resultado da apresentação para o time na reunião do final do dia
### Progresso
- **Apresentação preparada:** Pressure test da arquitetura estruturado com ajuda do Claude, validado com Ronaldo, mapeando iterações dos casos do Sérgio nos componentes (Proposal, Decision Engine, Pricing)
- **AutoEquity:** Ainda não atingiu 1% dos contratos totais - trabalhando com percentual dentro do 1% do tráfego desviado
- **Seguros:** 0,3% das cotações (meta: 5%), com 1% do tráfego e projeção de subir para 5%
- **Design de experiência agêntica:** Carol criou mockup inspirado em agente de viagens com dois painéis (conversa + resumo de simulação)
- **PMO:** Tati organizou planilha de PMO que facilita acompanhamento de todos os tópicos e status
- **Refluxos de formalização:** Priorizados e sintetizados, mas Mazumka sugeriu não incluir na apresentação para evitar confusão
### Bloqueios
- **Meta não atingida:** AutoEquity e Seguros não chegaram aos percentuais comprometidos (1% e 5%), o que deve gerar questionamentos na apresentação
- **Etapa de consideração inexistente:** Para iterar propostas sem CPF/cadastro, seria necessário criar etapa anterior à criação de LAP ou permitir iteração na LAP sem consequências
- **Decision Engine requer dados cadastrais:** Regras atuais precisam de muita informação do cliente; seria necessário desenvolver regras mais simples e menos precisas para suportar iteração na fase de consideração
- **Múltiplos produtos simultâneos:** Arquitetura atual não suporta múltiplos produtos no mesmo momento - componentes não compartilham informação de comprometimento de renda entre propostas paralelas
- **Desorganização e atrasos:** Projeto atrasado por falta de datas definidas, times (Renan, Ronaldo, Tati) esperando por dependências sem pressionar entregas
- **Redução de capacidade:** Execução simultânea de mudança de produto, mudança de arquitetura e redução de equipe dificulta paralelização de trabalho
- **Regras de comunicação de Seguros:** Emperradas porque time só trabalhava quando sinais chegavam em produção, não em staging
- **Falta de comunicação de status:** Roadmap e GTs não sinalizam claramente que projeto está atrasado

## Transcrição

Tudo bem, eu vi que tinha um buraquinho aqui na sua agenda, se é verdade o que a gente falava, eu tive que colocar a par do que rolou ali para uma preview de hoje. a minha semana que eu olhei muito pouco para os projetos por causa das basicamente duas coisas principais aqui nas últimas duas semanas o projeto novo lá de
BNDES e depois começar a arredondar essa apresentação.
arrumando as coisas aqui, fechando a porta e pegando o gato que está me enchendo o saco. Vamos lá, deixa eu pegar aqui a apresentação. A gente convergiu para falar da dita arquitetura de...
E aí, basicamente, a maior parte da apresentação aqui é o pressure test, entre aspas, que o Sérgio queria com aquela... com aquele exemplo lá que ele compartilhou no canal.
E aí, o que que a gente... o que que saiu daquilo, né?
Eu acho que aqui tem uma notícia ruim, que a AutoEco ainda não conseguiu chegar em 1%, a gente vai ter que falar dos contratos lá. Aqui a gente vai ter que reforçar, se o assunto surgir, a nossa estratégia de primeiro fazer mais dentro da porcentagem que a gente está dizendo.
desviando para a autoéquita, para a nova arquitetura, para depois crescer. Acho que é um bom ponto a reforçar, porque assim a gente... Um outro ponto aqui é 1% já está, tá? O ponto é que a gente está trabalhando com uma porcentagem dentro do 1%.
Então, tem que ajustar esses pontos para compreender, porque a gente tem um percentual dentro de 1% do total. Então, só que assim, a métrica que a gente combinou era o número de contratos, então assim, teoricamente isso deveria ser por cento do todo. Então aí a gente vai ter que explicar que a nossa estratégia está sendo primeiro garantir que dentro do 1% que a gente já desviou, que a gente está sendo capaz de atender uma
a porcentagem grande, para depois aumentar essa porcentagem, a porcentagem total. E seguros, mesma coisa, a gente se comprometido a chegar em 5% das cotações. Hoje está 0,3%. A gente está também com 1% do tráfego e brigando para subir para 5% do tráfego lá.
Falta subir regras de comunicação lá, que emperraram porque o time que tá fazendo as regras lá, eles só começavam a trabalhar quando os sinais estivessem chegando em produção, não era uma coisa que eles trabalhavam em staging ou alguma coisa assim. Então, tá pra subir lá e a gente deve, tendo isso, já começar a subir a porcentagem. Mas também tem essa mesma questão do porcento dentro do porcento.
O time de seguros tá seguro, com a projeção que eles fizeram, e ela foi alinhada com o Sérgio e tal, mas ainda assim eu acho que eu vou ter que tomar pancada aqui. Se ele se comprometeu com o número e ele não chegou, aí é jornada de consideração. A Gabi vai retomar aqui a discussão que a gente teve lá no Imperson, que é o 151 do Sérgio.
depois a gente já entra com esse pressure test. O que eu fiz? Eu pedi para o Claude... olhar o diálogo dele, os dois exemplos, os dois cases que ele colocou, dei ali o diagrama de arquitetura que a gente tem e um... e algum contexto extra que tinha nas minhas discussões lá e falei para ele me ajuda a estruturar aqui onde cada uma dessas iterações aqui deveria bater
nesses componentes. E aí depois peguei o Ronaldo para me ajudar e validei cada um deles. Esse aqui é um quadro resumo. Talvez eu movo isso daqui para o final, não sei, vamos ver. Que diz que basicamente a maior parte dos cenários que ele estava falando batem em propósito do decision pricing.
E aqui isso ficou um pouco confuso, mas assim, para cada iteração que bateria no back-end lá, né? A inicial, eu quero um empréstimo usando o RodaCivic, tal, tal, tal, tal. Hoje, para a gente mostrar uma proposta, a gente tem que ter um aluno, uma LAP criada. Então, assim, nesse caso, para começar a fazer uma proposta, hoje...
a gente mexeria nesses três componentes aqui, tocaria nesses três. E aí eu coloquei evolução a considerar. Hoje a gente precisa de uma lápide do orquestrador para apresentar uma proposta. Talvez, nesse cenário de experimentação, a gente devesse fazer, sem criar uma LAP ainda, para a pessoa ficar iterando, iterando, iterando, e só quando tiver uma proposta mais estruturada entrar ali na LAP e etc.
Tá. Vocês chegaram a ouvir a minha resposta pro Sérgio?
Eu vi que você tinha falado que a interação aconteceria antes, etc, etc. É, então, porque, assim, aquilo que eu mandei a resposta... é o cenário para todos os use cases, e eu vi que aqui a gente não está trabalhando eles, porque são momentos diferentes, etapas diferentes. E aí a minha visão é que eu acho que o Sérgio vai bater na gente porque vai falar que a gente precisa de uma boa application, um orquestrador para poder começar a brincar com o cliente de proposta de citação, que é a primeira etapa, a fase 1, que é o que a gente não tem.
Então, eu acho que a gente faltou trazer, por exemplo, talvez aqueles... Existem quatro momentos que isso acontece dentro do fluxo. Mas assim, eu acho que para ok, para funcionar, mas eu acho que ele vai questionar, por exemplo, por que está batendo todos os componentes ao que a gente propôs.
e então porque hoje hoje tá hoje pra gente porque o único lugar hoje que a gente tem para mostrar uma proposta e editar essa proposta e interagir com essa proposta é o componente de propósito e ele depende de uma lápis para exibir ali e a gente vai... Talvez a resposta aqui nem seria, será que a gente precisa ter uma lápis? Talvez seria se a gente consegue ficar editando essa proposta o tempo todo na lápis sem maiores...
consequência, né, se a gente tem essa flexibilidade na lápide.
Mas enfim, aí você pode entrar e dar essa questão, que eventualmente nem seria o propósito atual, seria um... Eu faço antes É que eu acho que a gente tem que... Porque se a gente trouxer tudo pra amarrar com a lápis Aí a gente vai ter um problema, né? Porque, assim Porque naquela etapa inicial ali, tá? Pensa que eu não tenho CPF Se eu não tenho CPF, eu não tenho uma lápis
Pois é. Então, eu não tenho lado, eu não tenho cadastro de cliente, né? Eu tô brincando ali com as propostas, então... Por isso que a gente tem que analisar com calma aí, né? É, então assim, talvez colocar aqui dentro do teu tipo de evolução eu considerar, fala assim, é...
ou criar uma etapa anterior, ou fazer isso na LAP, ou criar uma etapa anterior onde a gente faz essa brincadeira, que a gente não tem. De repente a gente pode colocar isso como, eu já mandei, mas o próprio Mazumka falou que tudo bem, pode mudar hoje antes da apresentação, por isso que eu quis falar com você cedinho também pra pegar um pouco da sua...
tá então assim e aí é aí para os demais né e a minha onda civic 2021 vale bem né isso aqui é um resumo não é o que exatamente está lá na no texto A gente, Civic 2021, 115 da FIPE, LTV, não sei o que, não sei o que. Óbvio que a gente também não expõe esse tipo de coisa pro cliente, mas...
Vamos dar uma licença poética aqui para o diálogo. Isso basicamente é propôsito para exibir uma proposta. E consulta PIs internas aqui pra ter a FIP, etc. E aí uma consulta ao Decision Engine pra ter a política de risco e crédito total. Só que eu botei em cinza, por quê?
Decision Engine, as regras hoje, a gente precisa de muito mais informação cadastral do cliente para poder chamar. Então, assim, um dos pontos de evolução a considerar, a gente vai ter que desenvolver regras mais simples, menos precisas, para a gente poder iterar.
nessa proposta, para poder atender a isso. E aí, sobre a geração da proposta inicial, que é essa terceira iteração, eu quero que tá 25% do cartão, proposta inicial 80 mil, 60 meses. Propôs o Decision Pricing, para a gente saber ali qual é o limite de crédito, quais são as possibilidades, o número de parcelas, a taxa de juros, etc.
E isso acaba valendo para todas as outras interações, praticamente. Sempre mudando os parâmetros da proposta ali. Proposal exibindo o resultado e as opções de Gini Price, atuando para...
Depois eu deixei aqui, mas marquei que é o cenário inexistente, que é quando ele pediu para avaliar se dava para incluir a renda da esposa dele. Pelo que eu peguei lá com o pessoal, isso só existe em home equity, você compor renda. Em auto equity você não consegue compor renda da esposa, você consegue usar o carro dela.
como garantia do seu empréstimo, mas não na comprovação de renda. É, isso não dá porque não está implementado, tá? Não existe nenhum. tem uma explicação para isso. Então, isso não deveria ser um impeditivo, ou seja, se a gente quer fazer, a gente só fala e apelida.
Então, tá. É que eu acho que esse cenário inexistente aqui... Hoje. É, hoje, mas assim, hoje não é estrutura atual. Aí o Sérgio fala, não, mas eu não quero olhar hoje, eu quero olhar amanhã. Cara, amanhã pode? Não existe nada que impeça a gente legalmente de fazer isso, cara. É, então, eu não tinha esse nível de detalhes ali, eu só achei interessante de colocar...
Colocar essa, é...
é só no café mesmo, em auto, por causa que desenvolver é só no core, no core, né, e no MDA é complexo, né. Então a gente pode dizer que esse é um cenário inexistente em autoact hoje, mas a gente está preparado para fazer isso se assim definido for. Sim, é assim, claro, não é a gente tentando, mas hoje é tranquilamente você colocar uma nova pessoa na LAP e aí sim, tem que alterar as políticas de risco, tem que ter mais uma pessoa assinando o contrato, tem algumas coisinhas a mais aí, mas assim, não é algo complexo que a gente, a arquitetura não suportaria, tá?
É... deixa eu ver, acho que eu vou colocar aqui, então eu vou mudar de novo esse... cadê? Vou colocar cenário nesse TNT Autoact hoje. Suportado.
Viva a arquitetura!
Assim é que é.
Enfim, depois, aumento de valor e quitação de dívidas. Ah, se eu aumentar 85 mil e quitar também a moto que a pessoa tem, aqui entraram algumas coisas... O Ronaldo estava falando de algum... algumas consequências disso. Quando a gente tem, sabe que tem uma dívida para quitar, não sei o que, a quitação da dívida aumenta a disponibilidade de recursos da pessoa.
Então, muitas vezes a gente inclui isso e tem algumas chamadas a APIs internas para fazer isso. Tipo, a verificação da dívida junto, eu não sei se vocês acham, do Bacen. se não me engano. Só que tem uma série hoje, para fazer esse tipo de avaliação, tem uma série de requisitos cadastrais a mais.
Aqui seria só, de novo, um cálculo simples que precisaria ser implementado em regras de price indecision.
E aí essa a pessoa falando eu tenho um bom score de crédito acho que foi essa daqui não essa daqui acho que é o mesmo comentário né A gente não fala assim, né? Tipo, confia no score de crédito que a pessoa disse, não sei o que, mas pra gente validar o score de crédito de alguém, a gente também.
vai lá para o Decídio Engenho para consultar os birôs, etc, e a gente faz a nossa análise de crédito. Então, uma validação de análise de crédito de uma pessoa também acaba batendo e influenciando nesses três elementos aqui. A editora testificada precisa de CPF
É, isso é um bom ponto. A gente tem algumas informações de core da base da BVS? que a gente tem internamente, mas ela não é uma decisão final, ela é só uma estimativa pra gente...
e aí assim sinta-se à vontade para complementar esses detalhes tá porque eu não tinha nível de detalhes para poder e aí também a gente teve que achar um meio termo entre a entre a visão do que o mas o que queria levar lá o que ele achava que era legal a gente apresentar o que tem hoje
versus o que a gente precisa construir. Foi muito difícil capturar tudo isso nesses slides. Então, acho que essa é uma conversa aberta.
mais uma linha ainda muito conceitual, produto, experiência, fluxo assim, do que componente. É claro, a gente tem os componentes macro que a gente vai citando aqui, mas eles pouco importam nessa estrutura. Uma vez que a gente desenha como deveria ser, aí beleza, aí a gente testa os componentes com mais detalhes e vai trabalhando, mas até o momento, por mais que a gente esteja citando os componentes aqui, a gente não sabe, no detalhe, outras implicações, em termos de fluxo, que podem impactar também.
Sim. Bom, aí aqui, né, etapa de consideração, né, o que ela, tá vendo? Ela acontece antes da criação da Lua Application. Isso aqui todo mundo entendeu que antes da gente se comprometer cadastralmente com o cliente e começar a pedir coisas, mas a gente deveria...
construir essa etapa mas de toda forma ela é uma ela é uma coisa que não impacta nos outros componentes da arquitetura Essa etapa de consideração não tem nada a ver com vistoria de veículo, sabe? É anterior a tudo isso. Sim, sim. Então, essas quatro etapas que estão aí, elas são baseadas...
no que eu tinha escrito lá para o sétimo tá perfeito isso daqui foi uma coisa que a gente ficou na dúvida se entrava antes entrava depois não sei o que então mas estava aqui também a E aí o Mazzucchi falou, existe o bis, coloca um exis como é hoje a Proposals e como deveria ser nesse cenário, né?
Hoje a gente requer dados cadastrais, suportam um produto por simulação, lá nos cenários dele ele fazia uma composição de dois produtos. Aí a gente se a pessoa, se a gente apresentar uma coisa dessas, a gente teria que criar duas loan applications, uma para cada produto. Aí a gente tem até, eu não coloquei aqui, mas a gente tem até alguns questionamentos sobre o...
a nossa divisão de um orquestrador para o produto versus eventualmente ter um, sabe, aí a gente vai ter que revisar uma série de premissas ali que... É, isso aí, cara, a gente... A gente pode até citar, tá? Mas não vale nem a pena a gente...
esforço, tá? E encerrar com múltiplos produtos, tá? Porque assim, se eu tô colocando o home, entrando no processo de home, tá? A entrada do meu carro é irrelevante. Além de ela comprometer a renda, ela vai ser só relevante perto do valor do imóvel, tá?
Fora que, assim, o outro ponto é que, sem nada de compostos, né, a gente não tem nenhum tipo de, cara, nenhum tipo de use case da Creditas. Nenhum, sabe? Então, assim, o nosso motor de crédito não funciona, price não funciona, componentes de plataforma não funcionam, contratos não funcionam, desembolso não funciona, cara, pós-originação não funciona, assim, nem processo de sessão funciona, então, a gente não tem cenário que vai pra esse caminho, tá?
— Então, mas funcionaria se a gente abrisse duas lápis, por exemplo, porque no exemplo que ele colocou ali, a pessoa... Mesmo assim, entendeu? Não funciona porque a gente... tem política rodando separada, sabe? E aí a proposta de alto, né, ela tá considerando como se não existisse proposta de Gomi. Proposta de Gomi tá considerando que não existe. Então aí isso muda o LTV e muda os cálculos de risco das plataformas.
O exemplo que ele colocou no case 2, que a gente não incluiu aqui para não ficar extenso demais, mas eu quis colocar um pouco das observações do case 2, que o case 2 ele esperava uma consideração de diferentes produtos. Tipo, eu acho que a intenção dele era muito mais você começar achando que queria pegar uma autoéquipe.
e terminar com o homenage. Acho que esse era o cenário na cabeça dele. O que o diálogo da LLM lá criou foi um cenário em que a pessoa optava por... Pegar um consignado para pagar o cartão de crédito, porque o consignado saía rápido e ele precisava fazer uma reforma na casa, não sei o que, e aí colocar o imóvel num home equity para pegar o dinheiro da reforma.
Então ele contratou dois produtos, com dois objetivos meio diferentes ali, então o total que ele precisava, sei lá, era 120 mil na simulação. E aí ele pegou R\$ 15 mil com o consignado e R\$ 85 mil normieca. Isso funcionaria, teoricamente, se a gente abrisse duas lápis.
Sim, sim. Não, abriria. Dois lados eu consideraria. O bom é se elas rodam simultaneamente ao mesmo tempo, sabe? Não, acho que não. Nesse cenário, cada uma delas seguiria o ciclo de vida do seu produto. Eu digo o seguinte, teria que ser waterfall Como assim waterfall no... Tipo, tem que fazer um, depois fazer o outro? Tem que fazer um, depois o outro, por quê? Porque senão, é esse que é o ponto
senão os motores de risco, eles não sabem que a pessoa tem um comprometimento de renda que está sendo congelado numa etapa, numa outra proposta. É como se eu tivesse fazendo um empréstimo com garantia de automóvel em dois bancos ao mesmo tempo. Os dois bancos não se conversam.
Então, os dois bancos sabem lá que o meu salário é R\$10.000,00 e que eu posso comprometer, digamos assim, R\$3.000,00 do meu salário. Só que nenhum deles está vendo que a pessoa está pegando empréstimo em dois bancos ao mesmo tempo, comprometendo a margem ali.
Entendi. E esse mesmo processo, por mais que a gente esteja dentro de casa, isso acontece internamente, então o nosso processo não é compartilhado entre produtos. Pra poder saber que eu estou no meio do processo de home, mas eu estou fazendo consignada ao mesmo tempo.
Entendi. Então assim, o que você está dizendo é, a gente até poderia fazer, porque a gente, a arquitetura permitiria isso? mas a gente cai em um outro problema que é a gente uma vez que um é uma coisa meio quântica né uma vez que você observa você muda o estado é você você entregou um
o empréstimo você mudou o estado complemento de renda da pessoa e você deveria depois de fazer o primeiro aí sim usar o que sobrou ali de trabalhar o segundo Na conversa, ele meio que fazia essa indicação de que daria nas simulações.
ok tá ali né mas é só que são cenários cara que é para ter uma ideia cara é tão rara é assim a gente não tem que acredita os dois produtos rolando no mesmo tempo assim 100% dos nossos workflows são um único produto, a pessoa até pode ter dois produtos, mas são dois momentos diferentes. Ela pegou auto hoje, e no ano que vem ela vai pegar home.
Ou seja, ela tem dois contratos de auto de home, mas são em etapas completamente diferentes do momento que vive a pessoa. Eu acho que aqui a mensagem é mais dizer, a gente não tem hoje, mas se a gente seguisse nessa direção, a arquitetura não seria um...
o impedimento é que essa é uma provocação dele ela seria o impedimento em todas as camadas que seria impedimento daqui até, pelo menos, a etapa de on-board. Os nossos componentes estão construídos para ser... uma transação por vez.
Pode ter duas transações? Pode, mas elas não vão se conversar para que uma proposta conheça a outra, ou comprometimento de renda, ou risco, né?
Por isso que eu acho que assim, é legal, a gente pode citar aqui assim, sabe, mas eu não adivaria tantos detalhes nesse ponto, tá? Achando que esse negócio aí pra frente, cara, de múltiplos produtos nesse nível aí, é baixo, tá? Porque homem é um produto com um aparelho muito diferente Também Tá, então você acha que a gente deveria tirar esse bloco aqui, porque o 2B suportar múltiplos produtos
Não, pele, não, é um tchupi, pode ser, né? Pode ser, né?
significa que amanhã, né? Significa que no futuro pode suportar e a gente teria que rever algumas mudanças, né? Claro, não significa que a gente tem que refazer, significa que a gente tem que aumentar a capacidade da arquitetura, né? Pois é, acho que essa é a intenção, de mostrar o que hoje ela já suporta e para que direção a gente precisaria levar ela para suportar esses cenários aqui.
mas e aí eu acho que só fica isso no radar tá esse é o cenário o único que a gente teria problema na arquitetura tá e aqui é ter um gif aqui que eu incluí não sei se vai que mais incluir porque enfim O pessoal estava fazendo, a Carol fez um design do que seria uma experiência agêntica de simulação dessa conversa.
em que ela ela se inspirou no no agente de viagens que ela viu em algum lugar em que você tinha dois painéis um painel com a conversa e um painel de resumo com a o resumo daquilo que estava sendo montado e discutido com a pessoa, inclusive com a possibilidade da pessoa alterar alguns parâmetros aqui de simulação.
ela fez ontem. Então eu já incluí aqui, não sei quanto a gente vai comentar ali, acredito que sim. E depois entra a modernização em LAS e a gente só colocou o cronograma e o roadmap de AutoEquity. Aí eu botei aqui os refluxos de formalização que a gente tá... eu botei o Claudio também para sintetizar aqueles que estavam priorizados, porque pra mim a questão do Pressure Test era muito mais a gente bater na... fazer o teste automatizado com produto do Dami, de todos os cenários.
E se falhar tal coisa, como é que o orquestrador vai se comportar? E no final das contas, a discussão foi muito menos pra esse lado. do que para essa simulação e para o pressure test da arquitetura segundo aqueles cases que o Sérgio colocou. Então, o Masuki achou que se a gente fosse falar de refluxo ia confundir a cabeça da galera ali. Ah, mas não é refluxo, refluxo é coisa antiga, não sei o quê, não sei o quê.
Mas eu deixei dentro do bloco de autos aqui, porque se a gente precisar falar um pouquinho mais eu tenho aqui os principais refluxos e como eles estão priorizados na implementação aqui da... dentro da nova arquitetura, né? Como é que a gente vai tratar. E é isso. Tá bom. E aí, Edu, de modernização a gente não tem o roadmap ali?
Então...
Esse blueprint de arquitetura aqui de... é do roadmap de insurance e o roadmap de AutoEco, de taquinho.
E foi atualizado pela Tati. Eu nem olhei, cara, eu fiquei... Cara, esse é um ponto que eu acho que a gente precisa resolver...
Eu conversei contigo no Ultrapersonal, a gente continua não tendo data para as coisas, a gente está atrasado, a gente não entregou, não saiu de 1%. por desorganização, a gente tá desorganizado e a gente não tá cobrando ali, eu tenho cobrado um monte de cigara, mas assim, o Renan, o Ronaldo e a Tati que tem que correr atrás pra fazer as coisas andar, e assim, eles tão cruzando os braços esperando, aí se não é problema meu, eu tô esperando o contract terminar, e se não é problema meu, eu tô esperando o Biometria terminar, e se não é problema meu, eu tô esperando o Mark terminar, sabe?
Eu puxei, eu ontem fiz uma reunião com eles e por conta daquele negócio da métrica ali eu puxei forte ali a orelha da galera e falei assim, a gente tem que... mexer uma série de coisas aqui. O Ronaldo me chegou e falou que acho que Trust estava com uma entrega. Falei lá, eles estão otimistas e a gente vai entregar na terça-feira.
Esse foi o último dia, né? Do trimestre. Ele estava otimista há dois meses atrás dizendo que ia entregar um mês antes.
Então, eu falei para eles, cara, se a data otimista é terça, segunda-feira você já devia estar pronto, não tem essa de... E assim, isso só para falar de hoje para terça, se o negócio é de hoje até terça, a gente devia estar fazendo esforço para estar pronto na segunda.
É... não esperar acontecer a terça. Então, e aí, cara, e aí eles estão...
Recomeçou romindo, né? E aí comprometeu lá com 5%. Bom, de toda forma, eu antecipei pra eles que muito provavelmente eu vou tomar uma bela de uma porrada hoje. e na reunião que a gente tem a ceia no final do dia lá do grupo eu vou trazer para eles como foi eu vou dar uma
se eu não tomar porrada eu vou dar a tonalidade se eu não tomar uma pancada eu vou ter certeza de dizer pra eles que eu tomei a pancada e a gente vai colocar essa pressão eu vou continuar colocando essa pressão lá Agora, uma coisa que está ajudando um pouco é como a Tati colocou agora, organizado ali num...
naquela planilha de PMO, ficou mais fácil de acompanhar, agora eu tô olhando por aquilo. E aí eu tô conseguindo puxar agora todos os tópicos e entrar. em cada um deles ali, antes estava muito difícil ter um contexto de tudo o que estava acontecendo então até botei um agente para me...
Também para me informar de mudanças ou de não mudanças nos status ali. O próprio agente falou que a gente está no status amarelo em praticamente tudo. Então, isso é outra coisa também que tá mudando agora, mas é fogo, cara, a gente... A gente tem...
A gente está fazendo ao mesmo tempo mudança de produto, mudança de arquitetura e redução de capacite.
Eu tô sendo cobrado de, assim, ao mesmo tempo entregar coisas em Catelio, no time de Catelio, eu reduzi o time de Catelio. E a gente já tá, já tem, já tá, teoricamente, a gente tá com três pessoas a mais em Core Components do que devia ter na régua ali na...
da curva. Como é que eu vou tirar essas três pessoas de Core Components, sabendo que a gente tem que paralelizar coisas? A gente tem que... Então, mas aí é que tá.
tá atrasado e comunicar que tá atrasado que a gente tá é não tá conseguindo executar né você também não consegue defender que consegue porque porque na visão que é passada por exemplo no GT ali né de sexta-feira ou até mesmo por exemplo aqui no próprio roadmap né parece que tá tudo bem pois é a gente não tá sinalizando que tá que tá atrasado ou seja a gente até
tem lá na frente os números dizendo que estão atrasados, mas assim cara, eles estão modestos ali, a gente tá finalizando em vermelho que a gente falhou nesse ponto aqui, ou seja, e a gente não tem dados, não tem compromisso aqui. no Slack, sabe? Se não tem data, você não tem compromisso. É, bom, tamo mexendo nisso. Eu acho que esse aí, só...
tá terminando aí e aí é se a gente tem esse negócio mais estruturado fica até mais fácil para você defender porque que a gente não pode tirar pessoas sabe pois é pois é mas é agora que é finalmente a gente tem essa Essa é a gestão de PMO, acho que isso vai ser o que vai fazer a gente conseguir ter essa... Primeiro, uma gestão e pressão mais direcionada nos pontos de dor ali.
E nos outros times, o pessoal lá de seguros, eu dei uma bronca neles, eles falaram que a gente precisa da língua de... Nossa, eu preciso ir pra uma outra, tem uma reunião com o Sérgio agora. Valeu. Valeu. Valeu.
