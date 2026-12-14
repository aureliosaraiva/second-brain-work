---
title: Alinhamento Fluxo de Pagamento de Débitos Veiculares ‣
date: 2026-07-02
datetime_madrid: "2026-07-02 14:32"
datetime_brt: "2026-07-02 09:32"
source: notion-meeting-notes
notion_page_id: 391ed3be185b8094956cee1e428ed5fe
notion_url: "https://app.notion.com/p/391ed3be185b8094956cee1e428ed5fe"
series: Avulsa
type: Alinhamento
language: PT
topics: [Débitos veiculares, AutoEquity, Nova esteira]
people: []
has_summary: true
has_transcript: true
transcript_words: 1833
raw: _raw/reunioes/2026-07-02_alinhamento-fluxo-de-pagamento-de-debitos-veiculares/notion-428ed5fe.md
raw_id: reu-2026-07-02-alinhamento-fluxo-de-pagamento-de-debito
---

# Alinhamento Fluxo de Pagamento de Débitos Veiculares ‣

## Resumo

### Tarefas
- [ ] Aurélia: analisar tecnicamente a solução proposta e definir especificamente o que precisa ser feito em cada serviço (Asset, LAP, banquinho, orquestrador) até o final do dia
- [ ] Aurélia: coordenar com os times (motores, estruturação e reestruturação, formalização, BSP) para definir responsabilidades técnicas
- [ ] Time de motores: ajustar a política de débitos para consultar regras específicas por estado (ex: Rio Grande do Norte, Mato Grosso do Sul)
- [ ] Disponibilizar na LAP os dados detalhados dos débitos (atualmente em Decision)
- [ ] Criar novos campos no banquinho para débitos detalhados - Gui mencionou possibilidade de Inner Source com Zonato
- [ ] Ajustar orquestrador para casos Grey Zone de débitos não serem enviados para fallback
- [ ] Cuore: avaliar fluxo manual paliativo entre formalização e BSP para passar débitos detalhados (solução temporária de 15 dias)
- [ ] Passar nomes específicos das pessoas-chave no Slack para Aurélia
- [ ] Dar update no canal temporário sobre próximos passos
### Progresso
- Experiência do cliente para débitos já está alinhada - política de débitos identificará e apresentará débitos na aba de resumo para aprovação do cliente
- Realizadas aproximadamente quatro reuniões sobre o tema com diferentes stakeholders (motores, estruturação e reestruturação, formalização, BSP)
- Solução técnica foi desenhada e está em discussão
- Top-up débitos será lançado na segunda-feira, com margem de aproximadamente uma semana até chegada de casos reais
- Arquitetura definida: Asset consultará APIs de débitos diretamente (não via política) e salvará detalhes linha a linha; LAP receberá dados consolidados
- Canal temporário de comunicação criado com stakeholders relevantes
- Claudio fez sugestão de solução paliativa (avaliada como não viável)
### Bloqueios
- **Falta de alinhamento entre times**: Após quatro reuniões com todos os stakeholders, não houve consenso sobre a solução técnica - cada pessoa propôs abordagens diferentes
- **Informações de débito incompletas para BSP**: Time de formalização identifica débitos e informa BSP, mas BSP recebe apenas valores somados via banquinho (não os débitos individualizados necessários para gerar boletos)
- **Processo manual atual**: Time de formalização consulta débitos no MDO e linha do tempo; BSP precisa acessar MDO manualmente para obter detalhamento antes de gerar boletos
- **Dados em Decision**: Detalhamento de débitos está em Decision e precisa ser transferido para LAP - dúvida se essa abordagem é adequada arquiteturalmente
- **Capacidade limitada**: Gui não consegue fazer ajustes no banquinho agora, sugeriu Inner Source com Zonato
- **Definição de responsabilidades**: Necessidade de refinamento técnico para determinar exatamente quem faz o quê em cada serviço
- **Débitos são do veículo, não da pessoa**: Informações estão no serviço de Asset; política retornará se há débito mas detalhes da dívida estarão em Decision (até 89 campos possíveis de IPVA, multas, etc.)
- **Urgência vs. complexidade técnica**: Solução deveria estar pronta segunda-feira, mas falta definição técnica clara

## Transcrição

Eu fiz acho que umas quatro reuniões já desse tema com algumas pessoas e não consegui sair do lugar, então estou pedindo ajuda. Em relação ao fluxo de pagamento de débitos veiculares. Então, tipo, para a experiência do cliente tá tranquilo assim. A gente já alinhou com o time de motores de ter a política de débitos.
Ela vai falar para a gente quais são esses débitos, a gente vai apresentar para o cliente. na aba de resumo, ele vai dar o ok. A questão é quando a gente for fazer o pagamento, porque hoje, daí foi que eu coloquei aqui, hoje o time de formalização ele fica responsável por identificar e informar o time de BSP esses débitos, e o time de formalização ele recebe a tarefa na MDO, ele consulta os débitos nas APs.
Na linha do tempo, ele já fazendo essas consultas de regras específicas, ele fala que tá esse, esse, esse. O time de BSP já recebe uma tarefa no banquinho. Só que essa tarefa, ela vem, tipo, somados os débitos Não vem, tipo, ah, esse, esse, esse E o time de BSP precisa saber certinho Então, o time de BSP acessa o MDO, pega o que ele colocou na linha do tempo E aí sim, ele gera o boleto pra ir lá e quitar E aí a gente começou a discutir soluções para resolver isso.
Acho que eu prefiro mostrar esse slide. Então assim, o que que... Não vou falar de coisas que a gente já discutiu antes, vou falar da solução para mim, do agora. E eu queria entender com vocês se, tecnicamente, faz sentido essa solução, tá? A solução seria a política de débitos, ali, que já está sendo criada, ela também faz sentido.
fazer essas consultas de regras específicas. Só que daí eu não sei se, do ponto de vista de arquitetura, é legal, mas eu sei que a gente faz muito isso no Cripo, que é consultar se for Rio Grande do Norte, faz tal coisa. Se for Mato Grosso do Sul... Eu posso te passar as regras, não são muitas, mas são regras nesse nível, tá?
E aí a política teria a resposta disso tudo, a gente faria um ajuste aqui pra LAP ter todas essas informações pra poder aparecer já ali no banquinho. débito adepto e o time de BSP conseguir obter os boletos desses débitos e quitar. Pra mim é isso. E aí aqui eu coloquei o que precisaria fazer pra isso. O time de motores precisa fazer um ajuste na política que eles estão fazendo hoje pra consultar essas regras adicionais.
que eu já vi com eles é viável, a gente tem que disponibilizar na LAP esses dados detalhados dos débitos e aí só abre um parênteses, porque pelo que eu entendi com o time de motores isso tá indecisioning, então... teria que pegar de Decision para jogar na Latte, não sei se isso é legal. Precisa criar os novos campos lá no banquinho dos débitos detalhados e aí o Gui falou, putz, não consigo fazer agora, mas posso fazer o Inner Source com vocês porque o Zonato tem conhecimento de banquinho.
E eu acho que precisa ajustar o orquestrador também, porque a política ela vai cuspir Grey Zone desses casos que tiveram indébitos. E aí acho que hoje... Tudo que é Greyzone a gente tá derivando pra fallback, né? Então temporariamente acho que a gente teria que fazer algum ajuste pra quando for débito e da Greyzone a gente não jogar pra fallback, manter.
ele na esteira atual. Eu acho que a gente tem algumas alterações...
é eu posso eu se você tiver o nome de alguém vou puxar que eu queria entender exatamente o que que eles estão fazendo um pouquinho quero que me mostre a tela existe uma tela existe alguma coisa existe e a tela de hoje tá a gente não acho que o único ajuste que fez no banquinho que o gui fez ali encontro é que daí talvez uma
não sei lá, poderia ajudar, para IKEA interno, para aparecer uma linha digitável do boleto do IKEA, para eles já pegarem e conseguirem quitar, porque hoje também tem o processo manual do time de formalização, de gerar o boleto, disponibilizar e tal. Então, em relação ao banquinho, acho que é isso que está sendo feito agora. Para débitos ainda não está sendo feito nada, tá? Não, legal, porque aí é um negócio que a gente tem que ver, por exemplo, o quanto que a gente vai manter isso no banquinho.
quanto a gente vai tirar do banquinho. Matar o banquinho. Então, eu concordo. Porque a gente queria ter esse processo lá, né? E assim, a maior alteração aqui é quem tem o detalhe... débito, tá? Porque o débito é do veículo, né? Isso. Tipo, a gente não tá olhando aqui que tá sendo de débito a pessoa, tá? Exato, exceto se o débito é vinculado ao veículo, né? É isso. Então, é...
Essas informações de teto, elas estão no serviço de Asset. Isso mesmo. Então, lá em Asset, a política vai retornar os dados, ou seja, se tem teto ou não. mas ela não vai retornar para a gente os detalhes da dívida do cliente, né? Isso, mas tipo, tem dois... aí o Fernando que é lá de motores pode te falar direitinho e o Zonato também está mais à frente disso aqui em estruturação e reestruturação, tá?
Mas vai ter, tipo, somado, então tem quatro linhas de débitos veiculares, IPVA, multa, não lembro todos de cabeça, mas para ter o detalhamento que é necessário para o time de BSP que está, isso vai estar indecívio, né? Então, tipo, ah, tem o IPVA de 2024, parcela tal, tem o IPVA, e aí que eu entendi, a política pode cuspir até 89 campos.
Então, por isso que a gente falou, não, vamos na política ter o resultado somado, mas precisa do detalhamento e a gente deixa isso em decílio.
serviço de Asset, tá? Não entendi, não tem nada a ver com LAP Não tem nada a ver com LAP, né? Lá em Asset, né? Eu tenho um veículo salvo eu vou chamar um endpoint lá que ele, assim consulta débito desse veículo e ele vai consultar as APIs Tipo, o próprio serviço de Asset vai consertar as API diretamente, não vai passar por político. Então vamos lá. Ele vai pegar todos os débitos, todos os detalhes que são importantes e vai salvar isso linha a linha de registro dentro de Asset para os débitos.
O que a gente vai aplicar para a LAPI? né um consolidado ou simplificado tá tá bom aí assim então eu eu tava precisando dessa pessoa para determinar tipo é isso que tem que acontecer então assim eu tive as reuniões que tinha pessoal de motores de O pessoal técnico ali de motores, o pessoal de estruturação e reestruturação, o pessoal de formalização, o BSP, eu coloquei todo mundo na mesma sala. Pelo menos duas com esse grupo eu fiz e não consegui sair, porque cada um falava uma coisa.
Então, assim, eu até falo, beleza, você quer falar com essas pessoas também, Aurélia? Mas acho que, cuidado, tipo, vai determinando, sabe? Tipo, ó, é isso que tem que acontecer, porque senão vai virar o caos de novo.
E aí, talvez seja na segunda-feira, né? É, aí assim, em paralelo o que eu fiz também, porque assim, isso aqui deveria estar pronto segunda-feira, porque a gente vai subir top-up débitos, mas tipo, não vai chegar ninguém logo querendo fazer top-up, então beleza, tem uma margenzinha ali de uma semana.
Aí eu deixei a lição de casa com o Cuore, e disse tipo, Cuore, vê se não tem nenhum fluxo manual aí pra gente fazer paliativamente por 15 dias, sei lá, entre vocês e BSP pra conseguir passar esses débitos. Daí ele tá com essa lição de casa de quebrar a cabeça lá do lado dele.
É, até pedi ajuda para o Claudio ali, ele fez uma sugestão, mas acho que não é viável, enfim. E, enfim, tem esse em paralelo, porque daí se a gente conseguir algum paliativo ótimo a gente ganha, não que ganhe um tempo, né, mas pelo menos... vai ter um paliativo para dia sexta, se chegar algum caso, a gente já consegue resolver. Mas eu já queria partir para essa solução, entendeu, Aurélia? Só que daí falta pôr os pingos nos irdes, tipo...
Ó, BSP, Contra, você teria que fazer realmente isso. Que é esse slide que eu fiz, só que mais refinado tecnicamente. E aí eu preciso da sua ajuda mesmo.
para pagar boleto. Para a BSP? Eu deixei no backlog, eu deixei no backlog tipo portal de operações ali para essa parte de débitos né. Seja... envolvendo o time de formalização, o time de BSP, tá no backlog que eu acho que vai ser importantíssimo, mas não para o time de estruturação e reestruturação, que não é deles, eles estão fazendo a parte de débitos para viabilizar os perfis de top-up.
Eu quero colocar isso com o User and Assets ali em orquestração. E aí a gente estrutura com mais calma, tipo, como que deve ser isso. Mas daí então... Aí, Aurélia, eu vou te passar os nomes no Slack. Eu até gostaria de participar das conversas para eu entender a parte técnica, porque eu tive que entrar na parte técnica para esse negócio sair e eu não estava conseguindo. Que bom que você chegou aqui para me ajudar.
E aí eu vou te pedir essa ajuda, assim, não sei se até hoje, até o final do dia, você consegue me ajudar falando ó, então fulano tem que fazer isso, não fulano ciclano, mas tipo, em tal lugar precisa fazer isso porque daí eu organizo com chimes quem faz o quê.
Tá, eu vou focar aqui pra dar uma olhada.
é o time do titão a na verdade ó eu criei um pouquinho mas tá um pouquinho a gente não
Eu vou te adicionar aqui, Aurelio. Eu criei esse canal temporário, tá? São essas pessoas, mas eu vou te passar no seu... pensar as específicas tá tipo mas assim esse Guilherme Santos ele é o gerente de formalização então ele tem tanta visão da formalização quanto de BSP
Mas se você quiser, tipo, detalhe de BSP, é o Titor aqui, cadê ele? Mas eu te passo no... Esse aqui é o André Titor, mas eu te passo, isso. E aí se você puder, se for mais rápido não me envolver, vai indo, tá?
tá bom e eu vou dar um update aqui no canal para todo mundo e eu te marco fechado
é eu vou ver se o time de formalização consegue eu vou mandar no canal agora ver se o couro conseguiu pensar alguma coisa junto com titol de algum paliativo manual E é isso, mas eu queria já endereçar a solução técnica também aqui. Tá bom, fechamos. Tá bom? Valeu. Te mando agora. Obrigadão.
