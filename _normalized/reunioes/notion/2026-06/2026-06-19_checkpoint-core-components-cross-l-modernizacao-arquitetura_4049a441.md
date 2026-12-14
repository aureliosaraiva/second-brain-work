---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-06-19
datetime_madrid: "2026-06-19 16:02"
datetime_brt: "2026-06-19 11:02"
source: notion-meeting-notes
notion_page_id: 384ed3be185b8197b42fdfdd4049a441
notion_url: "https://app.notion.com/p/384ed3be185b8197b42fdfdd4049a441"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 3488
raw: _raw/reunioes/2026-06-19_checkpoint-core-components-cross-l-modernizacao-arquitetura/notion-4049a441.md
raw_id: reu-2026-06-19-checkpoint-core-components-cross-l-moder
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

### Tarefas
- [ ] Concluir todas as frentes até o final da próxima semana (26/06) para permitir semana de testes até 6 de julho
- [ ] Renan ajudar com atualização da planilha de acompanhamento
- [ ] Iniciar testes em staging na próxima quinta-feira para clientes B2B na nova esteira
- [ ] Modificar flag ou PQ para habilitar parceiro específico (PicPay ou Serasa) com percentual controlado
- [ ] Gustavo incluir no canal sobre configuração de parceiros
- [ ] Tati alinhar com Rodrigo sobre data de vencimento para contratos no final do dia
- [ ] Abrir thread com Eduardo sobre débitos veiculares e fluxo de quitação automática
- [ ] Vincular item de débitos com PR criado
- [ ] Gui alinhar sobre público de segmentação
- [ ] Avaliar quais dados a LAP vai fornecer e como
- [ ] Abrir pedido para TransUnion até segunda-feira no máximo
- [ ] Vini verificar se já é possível fazer testes com componente de orquestração
- [ ] Agendar papo sobre componente de renda com detalhes técnicos
- [ ] Marcar agenda para alinhar API planning com Carol e Helder no começo da próxima semana
- [ ] Puxar conversa dedicada sobre fluxo de returns mesmo não sendo prioridade atual
### Progresso
- **Consumo de eventos no application**: Desenvolvimento iniciado após atraso no início, expectativa de iniciar testes em staging quinta-feira próxima
- **Testes B2B**: Planejamento para testar em parceiro único primeiro, com controle via flag
- **Componente de residência**: Pronto e testado localmente, aguarda orquestração utilizar o componente para testes completos
- **Widgets de documentoscopia e biometria**: Documentoscopia em etapa final de teste em staging, biometria em teste de produção
- **Componente de renda**: Spike concluído, tarefas mapeadas para início em 29/06 com entrega prevista para 13/07
- **Política única para documentos**: Thread iniciada no canal envolvendo times para solicitar à TransUnion
- **Data de vencimento para contratos**: Item marcado como concluído
- **Vistoria e portal de operações**: Comprometimento com data de 6 de julho, avançado mas com dependências
- **Modificação de squads**: Reorganização realizada para facilitar divisão de escopo
### Bloqueios
- **Risco de cronograma**: Sem datas claras, risco alto de chegar ao final do ano com apenas 50% do tráfego de auto equity na nova esteira, quando deveria estar com 30-40-50% mínimo
- **Política de fraude para documentos**: Pedido ainda não foi feito para TransUnion, bloqueando expansão de públicos - prioridade máxima resolver até segunda
- **Teste de OCR com time de fraude**: Depara inicial não foi bom, dependente de liberação do ambiente de produção para fazer novo benchmark e decidir se segue com fornecedor atual
- **Componente de renda**: Não será possível puxar essa semana, peculiaridades de renda fixa/variável precisam ser discutidas
- **Renda instável**: Não está sendo passado atualmente, precisa discussão separada
- **Débitos veiculares**: Necessário confirmar com Eduardo sobre processo de automatização e questões de escritório externo
- **Fluxo de returns**: Experiência precisa ser revisada pois revisão de dados é baseada no core, diferente da abordagem atual
- **Componentes de trust**: Deram mais alarme, precisam recalcular rota para atingir data de 6 de julho

## Transcrição

Bom dia pessoal.
Acho que tem bastante gente. De repente a gente vai começando, eu estava aqui. Conforme as outras pessoas forem entrando, a gente vai dando contexto. Vou ficar com a câmera desligada, mas tá tudo bem. São coisas de Q3, mas o que eu tinha colocado de pauta para hoje é um pouco da revisão de PI.
Acho que a gente pode tentar num async depois esse. mas vai ter agenda para isso, então acho que tudo bem a gente deixar para depois. O outro tema que eu queria trazer aqui era da jornada do garantidor, então essa é uma iniciativa para a Q3, então vou deixar também para a semana que vem.
Era mais para a gente definir como vai ser essa jornada. Qualquer coisa eu gravo um vídeo na segunda apresentando. Outro tema é a parte de edição de dados. O que o time interno também pode e não pode editar? Ou se ficar um pouquinho pra cada squad fazer alguma edição de dados.
A gente pode deixar para a semana que vem? Porque daí a gente vai complementar ela no Customer.io mesmo, trazendo os novos componentes que vão entrar agora em junho. Então a parte de comprovação de renda, residência. está contemplando ali todos os eventos necessários para a regra de comunicação.
Para gente olhar se a gente está contemplando os eventos para o Customer IO. Então, o horário agora, gente, eu queria focar muito nas entregas que a gente tem agora para junho, né? Junho tá acabando. Então eu queria ver o quanto estamos em dia aqui, se tem algum risco de atraso.
Já se antecipar a trazer datas mais firmes para a gente atingir elas, mas falando agora de junho, o que eu combinei com a Aurélia? E aí eu queria ver se todo mundo vai conseguir se preparar para isso. Até o final da semana que vem a gente ter cada frente aqui concluída e aí a gente pode falar um pouquinho delas, cada uma.
Renan, você puder me ajudar com a planilha. porque daí na semana seguinte ali do dia 29, a gente focaria em testes para dia 6 de julho ser a data firme para implantação. A partir disso, a gente consegue se planejar para começar a pensar em expansão dos públicos elegíveis. Aurelio, você quer trazer algum ponto aqui?
Sim, o que eu comentei com o Fantástico. A gente precisa começar a trabalhar com algumas datas aqui, tá. A gente precisa definir datas muito claras. Para a gente conseguir definir quando que a gente vai começar a fazer a expansão? dentro do rollout. E sem essas datas aqui, a gente está com um risco muito alto de chegar ao final do ano.
conseguindo entregar 50% do tráfego de alto ego. um público mais agressivo. Eu deveria estar com no mínimo 30%, 40% ou talvez 50% do tráfego da esteira atual. já em cima da nova esteira, sabe? Esse é o ponto, porque senão a gente não chega até o final do ano com tráfego para desligar esteira antiga.
Vou filtrar aqui então por time, tá? Se estiver faltando alguma coisa, a gente inclui. A gente aproveita para atualizar o status.
Isso fica mais fácil.
O consumo de eventos no application, acho que aqui já não foi... O desenvolvimento é mais pra frente.
Oxi não pode dar um contexto mais técnico? A parte de pontos de dúvidas já foi tudo matado, já foi tudo resolvido. Só houve um atraso no início mesmo do desenvolvimento, a gente já sabia. Já foi iniciado o desenvolvimento, e a gente tem expectativas de iniciar os testes em staging na próxima quinta-feira. A gente já consegue rodar aqui, já suportar os novos status, validar quando ele andar na esteira, testando lá acima de 60 anos para ele cair na esteira nova, que é a regra em staging.
E vai estar até final do mês todas as tarefas relacionadas a essas implementações. Até quinta-feira a gente consegue iniciar os testes. Isso, iniciar os testes em staging, rodando bonitinho aqui. Clientes em B2B já na nova esteira. Aí a gente tem mais demandas de observabilidade, métricas, testes automatizados, mas isso aí não impede...
Já vinha em cinco, né? E dia 2 a gente conseguiria? Porque mesmo que sem esse ponto, só para a gente testar a validação inteira? A gente está aqui com a expectativa de testar em um parceiro só. Foi até marcado isso, é isso mesmo, né? Deixa eu só pegar o nome dele aqui.
É um único parceiro?
Isso, vai depender de vocês mudarem a flag. Mas esse é o alinhamento que a gente tem aqui.
Essa dúvida que eu ia ter mesmo. Na verdade isso tá em motores, né? A gente já tem a informação ali, só tem que ter o campo lá, acho que é o campo que a gente já tem lá. É só bater com qualquer um desse parceiro. Pode incluir o Gustavo, que ele está aqui nesse canal.
Aí no máximo seria só modificar a PQ para em vez de ignorar todos os sources B2B. Considerar todos menos tal parceiro ali. O assunto rolando, mas o objetivo qualquer é habilitar parceiros pela nova arquitetura, é isso? Acho que dá pra fazer percentual também lá.
Vocês me avisam aí o que vocês precisam, depois a gente marca um papo para bater. Corrigindo: "parceiro" que está aqui eu quero financiar, mas se vocês quiserem outro também, Serasa, que tem um volume maior de leads, podemos também fazer. Precisa de um perfil específico ainda, né?
Pode ser só o PicPay, né? Mas é autaectic, né? Não pode ter mais produtos. Não querendo entrar na caixinha de outras pessoas aqui, mas acho que é importante a gente pegar um com volume relativamente bom, tanto na quantidade de leads quanto também na frente de originação, porque a gente consegue usar os dois como balizador ali de como que tá indo a captura.
Mas tanto o PicPay e o Serasa geram mais lead e basicamente o grosso da originação. Se a gente deixasse o PPA com um percentual mais baixo? Gosto mais dessa ideia, porque qualquer coisinha que der errado lá é um estresse muito grande. A gente tem um item de analytics aqui, analisando o impacto.
Analisar impacto de originação da nova esteira. O próximo item aqui, implementação de traits, relacionados com computer traits function. Vamos priorizar os times que a gente tá preocupada. Aí eu falei com o Renan ontem também, aqui o esforço que o time de orquestração teria que fazer para implementar esse componente, se adequar à nova API que a gente desenvolveu, que é o item de cima.
A gente colocou datas para conseguir ter as entregas. A gente terminar na sexta-feira que vem e aí a semana seguinte ser de teste pro dia 6. Então só você equilibrar esses pratinhos para priorizar. Só uma dúvida na assinatura em tela. O cliente continua recebendo o tokenzinho da Clixsign normal? Ele vai receber pelo celular? Tudo certinho, né? Sim, ele só vira o contrato em tela. Seria o equivalente ao link que ele recebe para ver o contrato.
Obrigado.
Top-up: refinanciamento e estruturação, contratos SSPs são liquidados. Esse tá pro dia 13 do sete aqui, acho que com você né Tati?
Se estiver falando, está no mudo.
Vocês me chamaram? Desculpa. Vou alinhar no final do dia com o Rodrigo. Essa data morre, mas a gente ainda não tem clareza. Data de vencimento para todos os contratos. Pode por concluído.
Tem outra Ticket Discovery também de débitos veiculares. Ele está marcado como Q3 aqui, tá? Débitos veiculares. Na descrição tá quitação automática de débitos veiculares durante a jornada de top-up. Talvez já seja agora. Esse que eu estou puxando é entender como funciona esse fluxo.
É até bom você saber, Aurélio, para entender se a gente consegue se plugar. Daí abre uma thread com Edu. Estava puxando essa frente aí, mas a princípio a gente estava desenhando o processo para ser automático. Você quer deixar isso aqui para Milestone três?
Na escrituração, a gente está trazendo débitos. Eu vou tirar o Q3 só aqui então. A gente consegue automatizar praticamente tudo, mas tem uma parte que tinha, pelo menos antigamente, de um escritório. Eu acho que alguém tinha que resolver uma coisa que a gente pagava por fora, uma pessoa que... agora não lembro exatamente...
Foi uma dificuldade quando a gente fez um estudo para automatizar 100%. Então é melhor confirmar com o Eduardo mesmo, como o pessoal falou, só para tirar essa dúvida. Renan, posso só comentar? Esse daí, Tati, tem relação com aquele card que a gente abriu.
Aí é o início do processo. Aproveitando, eu tenho item aqui de motores. Sim, esse daí... Tem dois, a de top-up e tem o outro. Já foi iniciado, então? Já foi iniciado, sim. E aí tentar se ajustar para a gente cumprir a data, mas se não der, já levantar a mão.
Esse daí dos débitos eu vou vincular com o PR que a gente criou ontem. Aí não tá atualizado por conta disso, tá, Tati? E tem outro que eu preciso alinhar com o Gui também, referente ao público de segmentação. Então por enquanto não coloquei aí, parece que a iniciativa foi despriorizada. Só isso que eu tenho pendência também para colocar aí.
O resto são todos atualizados.
Não sei bem o que é esse item. A gente tem uma divisão. A gente tem a questão do relacional lá em alguns campos. Na verdade é só isso, tá? Podem interagir também desses mesmos campos relacionais. Agora não lembro exatamente o que a gente ficou do papo de ontem, mas a gente tem que avaliar ainda quais dados a LAP vai fornecer e como.
Ainda estou um pouco na dúvida do que traria nesse item. Boa. A gente tem três itens aqui que é do orquestrador para integrar cada um dos componentes, tá? Para entregar de fato essa integração, a gente depende da criação de cada um dos componentes ali.
Esses dois provavelmente para baixo. Apesar de a gente ter uma dependência. O nosso lado já tem que estar pronto. Está meio duplicado aqui de cima. Débitos top-up dá pra deixar aqui, esses três aqui não tem. Topup eu não sei se tem que incluir novos perfis.
Não exclui ainda, pois vermelhinho.
Nova componente da experiência do cliente.
Vai colocando verde.
Mas esse primeiro foi concluído, vou duplicar aqui. Let's do it.
É que eu ordenei aqui por questão.
Esse aqui não é bem blocker para o Q2. Jeg skal ikke man tænke en juridisk cirkling.
A data, não sei se a gente mantém, mas eu colocaria no dia 6.
سچ سے.
Aqui tem mais alguns dados CRM que tá com o nosso time. isso aqui a gente já resolveu, falta só essa questão da aprovação de crédito mesmo. Era alguma dúvida. Depois a gente pode retomar. Mas daqueles campos todos, a maioria já consegue pegar os dados que a gente precisa?
Essa aqui é tudo aqui?
É obrigatório ter esse evento para Q2 agora? O evento não, naquela informação lá do valor máximo que a pessoa tem disponível lá pro relacional. Não sei. Vai com a Mar.
Outro item aqui, vou adicionar os campos transacionais entregados pelo time de CR. A gente tem que revisar depois como ficou. Ele não é blocker pro milestone aí em seguida.
Trust concluído. Aqui os componentes de residências e rendas.
A residência tá pronto. A gente testou local, mas a gente não consegue testar. porque a gente precisa que a orquestração utilize o componente. Esse daí é a política que vai ter, política única para documentos não estruturados de renda e residência. A gente já começou a thread no canal ali, a gente já envolveu os times.
para solicitar para a Transunion e aí enquanto isso a gente já está antecipando. E aí, cara. Vocês falaram dia 6, eu não sei se até dia 6 a gente finaliza. Mas aí os dois? Tanto renda quanto residente?
A validação é a mesma, né, para os dois ali de fraude que é o que a gente vai ter no primeiro momento.
A gente pode conversar depois uma outra ali para ver como é que a gente resolve isso.
Precisa de alguma coisa do nosso lado, alguma ajuda? Se vocês precisarem de alguém aqui do time... Vocês avisam que a gente entra lá para apoiar vocês, tá? Pede pro pessoal chamar o Vini, só pra ver com ele se já é possível fazer os testes. Mas pelo que eu entendi, para diferenciar uma versão de pre-staging, onde o componente já passa a ser considerado pelo orchestrator.
Mas já daria pra gente puxar aqui, tá? Foi mal, apertei um negocinho de festa. Eu quero entender melhor o que falta, o que vai existir. A plataforma depende do resultado da certa. Enfim, a gente quer entender se tem alguma redundância no agente e como a gente eliminaria.
Vamos marcar uma agenda se possível. Eu queria entrar mais nos detalhes desse negócio de renda aí. Eu falei bastante com a...
Eu falei com o pessoal de crédito lá que você me indicou, eles aprovaram. Flávio, aproveitando uma dúvida, quando você fala renda, é renda fixa e variável? Aí pode até compartilhar com você a documentação. concordo com sua mãe.
Na linha 72, o componente de renda, a gente não vai conseguir puxar ele ainda essa semana. No formato de widgets, a gente está na etapa final de teste em staging aqui de documentoscopia e o de biometria a gente está no teste de produção ali. A de residência a gente tem agora essa dependência para testar em stage.
Deu tempo de puxar spike e mapear as tarefas para início no dia 29/06, com uma entrega de duas semanas de desenvolvimento para o dia 13. A tela de renda tem suas peculiaridades ali porque a renda fixa também pode enviar uma renda variável. Através da profissão desse lead que vai vir da Pearson.
me chama depois pra falar disso aí, cara. E outro ponto é que a gente não tá passando renda instável. Vamos puxar um outro papo com o Trustee? Consegue puxar aí um outro papo? Até porque o reamistável tem outras coisas que a gente precisaria solicitar.
A gente fez tudo isso, eu acho. Tem renda proveniente de aluguel. A gente tem agenda segunda, mas pro horário da Aurélio tá muito tarde. Mas a gente pode antecipar qualquer coisa. Tem um item aqui embaixo. Quando a gente fez o depara com o nosso time de fraude validando as informações não foi muito bom, então a gente está dependente deles liberarem o ambiente de prod pra gente subir pelo endpoint nosso aqui uma requisição sobre os erros dos documentos pra fazer um novo benchmark aqui pra ver se a gente segue com eles ou se a gente pensa em outra solução.
Eu não sei se ele é um blocker para a segunda entrega, porque uma vez que eu coleto o documento e ele consegue cair para uma tomada de decisão lá no backoffice, Até porque hoje a gente não sabe muito bem aonde que vai salvar a extração desses dados do OCR.
E a gente tá aproveitando esse tempo pra isso também. Fazendo esse teste, a gente só vai fazer um novo benchmark com o time de fraude, pra galera conseguir se organizar pra isso. Pra ver se é realmente eficaz e faz sentido contratar. Beleza, acho que dá para incluir no papo lá também se vale a pena a gente postergar para o Q3. E tem o último item aqui, portólio de operações. Não sei se é uma separação dos outros ou é outra coisa. Esse daí é justamente o backups para visualização do time de formalização e tomadas de decisão ali no Decisões Assistidas.
Aí como eu comentei, como a gente tem essas tarefas ali que tomou mais tempo do que a gente esperava, que foi essa migração da biometria e da documentoscopia. A gente pode ver aqui também. A renda é crédito.
A gente fala melhor, tá. Ainda acho que nem todo mundo sabe, a gente fez a modificação de squads aqui. Eu vou manter separado aqui só para facilitar a divisão do escopo. o componente de vistoria parte do portal de operações e o item de baixo é parte do front para o cliente final.
A gente está se comprometendo com dia 6 aqui. A gente já está meio avançado, é mais porque a gente está com algumas dependências mesmo ali de outra vigília, pode mudar a interface, fazer uma operação. Aqui para baixo começa o Q3. Vamos focar em o que é pra agora mesmo, e aí gente se alguém tá fazendo alguma coisa que não tá na planilha acho que vale a gente comentar aqui e depois incluir.
E aí, Gui? Acho que os pontos mais críticos foram esses. um percentual baixo ainda de cada um, pensando em começar a expansão dos públicos. Eu marquei a de segunda já, Tata. Mas não, só para deixar claro, liberou residência, dá para usar para quem precisa mandar residência? Liberou renda pizza, dá para passar o público de renda pizza?
De qualquer forma gradual a gente consegue abrir sim para novos perfis ali. Aí não sei o que falta para a política para destravar, porque pelo que entendi nem o pedido foi feito para a TransUnion, né? Ah, era importante a gente até segunda no máximo abrir o pedido.
se isso tá sendo bloqueado, para mim isso é prioridade máxima. Desculpa o atraso, gente. Concordo, se a gente tem quatro horas ainda, a gente devia usar. Gui, o Fer saiu para compensar horas hoje. Vários drivers rolando junto com a TransUnion. Minha despedida tá meio enrolada hoje, mas vê um horário aí que eu dou um jeito da gente conversar, tento apoiar vocês aí.
Eu remarquei ele de novo, Tagu, para você ver qual que é a thread ali, a gente encaminhou ali também. Tá bom, beleza. Valeu, obrigado. E de API planning, acho que dá para alinhar ali com a Carol, com o Helder, você fazer, sei lá, no começo da semana que vem, de repente, tá?
Eu já pedi segundas. Se eu começar hoje, corre o risco de eu atrasar.
Se a gente quiser passar pelos que a gente pulou? Tem representante aqui? Se vocês quiserem trazer um update.
Dando uma olhada rápida aqui, não tem. Na verdade esse a gente nem estudou. A princípio return a gente está tratando como um first loan. vamos puxar uma conversa sobre retorno então. É um lead que volta e não sabe se autenticar novamente. Mas como a nossa fonte de entrada é o uniform, tem algumas soluções que a gente já fez lá para a esteira antiga que daria para reaproveitar para a nova.
Não é pra todos os returns, a gente consulta aquela API ativa inicial do Active e aí quando ela responde pra gente revive, a gente revive direto em auto-left e não cria o lead de novo. Eu não sei se vocês internamente recria ele, mas em acquisition não é recriado. Aí quando vocês informam pra gente recriar, a gente de fato recria, mesmo ele sendo return. Então tem essa diferença.
Ora a gente revive direto em Auto-Activity, ora a gente revive ele criando lead aqui.
Para nova a gente não teria questão de reviver porque em teoria a gente não descartaria. O lead descartado vai pro fallback, então a gente não deveria reviver leads da esteira nova enquanto tiver fallback. Aí seria o cenário que eu tô considerando return mesmo ali, que criaria um lead novo, que a gente poderia reaproveitar os dados. Só que até isso muda, né, porque o revisão de dados que vocês têm lá são com base no core, dados que estão no core ali.
Então teria que revisar essa experiência também. Acho que a gente podia fazer uma sync dedicada a isso. Mesmo que a gente não está priorizando agora para a data que a gente está planejando, a gente precisa já iniciar as conversas um pouco mais aprofundadas nesse item.
A gente não tem regra de bar.
Fechado, gente. Então acho que é todo mundo se dedicar aqui pra sexta-feira que vem, ter as coisas prontas, para na seguinte focar em testes, mas tem alguns temas aqui que a gente vai puxar separado. Tentar rever o escopo para simplificar e conseguir cumprir essa data.
Correndo risco e a parte aqui dos componentes de trust, que acho que são os que deram mais alarme aqui, mas vamos tentar recalcular a rota para atingir essa data. E aí, para Q3 a gente já traz desde o começo ali essa data que a gente vai ter como target.
E aí a gente já começa a se organizando melhor. Não deu muito certo ali, a gente acabou acumulando as coisas, né? Bishal.
Tá bom, gente. Obrigada aí, boa sexta-feira.
