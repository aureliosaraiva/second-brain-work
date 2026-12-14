# ð Observações  

 jun. 3, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MDNUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?usp=drive_web&tab=t.l1h8op5bjb1a) 

  
  

### Resumo

Revisão de status técnico e progresso operacional culminando na definição estratégica para arquitetura de novos sistemas.  
  
**Progresso de entregas técnicas**  
Finalizaram-se as atualizações de APIs e componentes de resiliência. Analisou-se o mercado de Inteligência Artificial visando o alinhamento com a realidade financeira do setor.  
  
**Fluxo de trabalho definido**  
Integraram-se os processos de testes aos critérios de conclusão das tarefas vigentes. Concluiu-se a migração de micro frontends para documentoscopia e biometria.  
  
**Arquitetura de biometria escolhida**  
Criar um novo Application Root foi a decisão para garantir escalabilidade e padronização técnica na biometria via link.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva\] Mapear documentos: Mapear campos de documentos não estruturados para o orquestrador de vendors e alinhar os detalhes com o time de fraude.
  - \[Thiago Lobo Da Silva\] Criar cards de teste: Criar dois cards para realizar testes gerais de validação das mudanças recentes e do comportamento do sistema em produção.
  - \[Guilherme Malinski\] Fechar iniciativa: Finalizar e encerrar a iniciativa no board principal após a conclusão de todos os testes pendentes.
  - \[Luiz Morais\] Finalizar testes: Concluir os testes locais e em ambiente de stage para o layout e dashboard de biometria.
  - \[Guilherme Malinski\] Refinar backoffice: Conduzir o refinamento das tarefas do backoffice na segunda-feira para organizar as próximas implementações.
  - \[Luiz Morais\] Verificar merge: Investigar se o merge do customer journal web foi realizado para evitar bloqueios nos testes dos outros times.

  
  

### Detalhes

  - **Presença no Escritório e Planejamento de Feriado**: A equipe discutiu o planejamento para o trabalho presencial na próxima semana. A maioria dos participantes expressou a intenção de comparecer pouco ou evitar a ida ao escritório devido ao clima frio. Adicionalmente, houve uma breve troca sobre as políticas de compensação de feriados, com a orientação de consultar Henrique caso haja dúvidas sobre as regras de compensação de horas ([00:00:00](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.azhsh3ksgmsm)).
  - **Análise do Mercado de Inteligência Artificial e Valuation**: Os participantes debateram o cenário atual das empresas de Inteligência Artificial, observando a alta especulação de mercado e avaliações que chegam a quase um trilhão de dólares, apesar da ausência de modelos de negócios comprovadamente lucrativos. Foi discutido que, embora exista muito otimismo e "hype" no setor, as empresas ainda enfrentam desafios de sustentabilidade financeira a longo prazo, sendo a Inteligência Artificial uma ferramenta útil quando aplicada com o equilíbrio correto ([00:01:57](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.it8oaol7cskp)).
  - **Atualizações de Trabalho - Thiago Lobo Da Silva**: Thiago informou que a "collection" do Postman foi atualizada e integrada à Open API. Foi submetida uma tarefa sobre cobertura de erros nos provedores do orquestrador de vendors, que aguarda revisão. O foco para o dia é o mapeamento de documentos não estruturados para alinhamento com o time de fraude, baseando-se na descrição da tarefa fornecida por Henrique ([00:08:22](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.xec4768bsd15)).
  - **Controle de Biometria e Estratégia de Testes**: Guilherme Malinski perguntou sobre a conclusão dos controles de provedores para a biometria. Thiago confirmou a conclusão. Luiz Morais sugeriu a criação de dois novos cartões para testes gerais: um para validar as mudanças e o comportamento da aplicação, e outro para testes em produção. Gustavo Akira Uekita ponderou que esses testes poderiam ser incorporados à definição de "done" das tarefas atuais, evitando a criação de cartões extras, ao que o grupo concordou ([00:09:44](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.666xax3smjlr)).
  - **Atualizações de Trabalho - Gustavo Akira Uekita**: Gustavo relatou a conclusão das tarefas relacionadas ao componente de resiliência, com todas as atividades já registradas no Jira. Foi confirmado que o evento de "Trust" (metadados dos provedores) está em processo de deploy para produção. Além disso, Gustavo submeteu para revisão a documentação dos Objetos de Transferência de Dados (DTOs) para chamadas do Gerenciador de Documentos e destacou que as tarefas pendentes para o Widget, Document Service e Trust podem ser iniciadas ([00:10:42](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.b41lvg6y1sk6)).
  - **Atualizações de Trabalho - Luiz Morais**: Luiz moveu quatro cartões do Widget de Gestão de Documentos para a coluna de "done". Em relação ao widget de biometria, Luiz está realizando testes locais e ajustando o rodapé, que apresenta avisos de segurança e copyright. Luiz planeja finalizar os testes do ambiente local antes de realizar o deploy para o ambiente de \*staging\* para garantir que todas as visualizações estejam corretas ([00:12:12](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.47d833vo693a)).
  - **Configuração de Layout e Rodapé**: Durante a atualização de Luiz, Erika Miwa Takahama esclareceu que o comportamento esperado para o rodapé segue o padrão do \*base layout\*, sendo fixo na parte inferior da tela no \*desktop\* e seguindo o \*scroll\* no \*mobile\* ([00:13:38](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.2y8hdve7wze4)).
  - **Agendamento de Refinamento de Backoffice**: Guilherme Malinski propôs uma reunião de refinamento para o \*backoffice\*. Devido ao feriado próximo e ao andamento das tarefas, Luiz sugeriu postergar a reunião para a segunda-feira seguinte. Guilherme aceitou a sugestão e planejou coordenar o horário com a equipe que estará presencialmente no escritório ([00:14:56](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.1ac4ahmcnar7)).
  - **Status da Migração de Micro Frontends**: Guilherme questionou sobre o progresso da migração de micro \*frontends\* para documentoscopia e biometria. Luiz informou que a implementação de código está concluída e integrada, restando apenas finalizar o \*dashboard\*, a documentação e a tela de sucesso. A equipe celebrou a rapidez e a padronização do processo de migração ([00:15:59](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.9jldl1f6gpfo)).
  - **Estratégia para Biometria via Link**: A equipe discutiu uma proposta de implementação para "biometria via link", analisando um documento de \*Request for Comments\* (RFC) com quatro soluções. Luiz apresentou o dilema entre um \*deploy\* duplo (mais simples, porém com desafios de autenticação e observabilidade) e a criação de um novo \*Application Root\* (mais trabalhoso, porém mais escalável e alinhado aos padrões do repositório). A equipe decidiu pela criação de um novo \*Application Root\* para garantir maior escalabilidade e melhor suporte futuro ([00:17:07](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.dwpmlu4cyw1q)).
  - **Resolução de Problemas no Ambiente de Staging**: Gustavo e Luiz discutiram uma reclamação de Natan sobre falhas na biometria no ambiente de \*staging\*. Luiz esclareceu que os testes estão sendo realizados apenas localmente e que as alterações do \*Customer Journal Web\* ainda não foram integradas, sugerindo que o problema possa ter outra origem. A equipe acordou em investigar a questão para evitar bloqueios no fluxo de testes dos demais times ([00:22:36](https://docs.google.com/document/d/13MZ4e5DCs_LaKjJGVgZYuT_y2vrOJ9PbJJz3BazuZmw/edit?ouid=108913238464406425154#heading=h.6m86yaai9s7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Rb8hD7XeVtrFqNhkUOf2DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 3 de jun. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Pá, bom dia,  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Tiago.  
**Erika Miwa Takahama:** Bom dia.  
**Thiago Lobo Da Silva:** Beleza.  
**Erika Miwa Takahama:** E aí, galera, vocês vão no em person semana que vem e  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** já  
**Gustavo Akira Uekita:** eu vou um dia, um ou dois dias no  
**Thiago Lobo Da Silva:** Ah, não sei. Eu acho que eu dessa vez eu vou  
**Gustavo Akira Uekita:** máximo.  
**Thiago Lobo Da Silva:** pular.  
**Erika Miwa Takahama:** preguicinha de frio, né? Eu também queria pular. Ai, tristeza.  
**Gustavo Akira Uekita:** Ah, pelo menos tem feriado essa semana, né?  
**Erika Miwa Takahama:** Pelo menos  
**Gustavo Akira Uekita:** Graças a Deus, amanhã é  
**Erika Miwa Takahama:** vocês vão emendar no final,  
**Gustavo Akira Uekita:** feriado.  
**Erika Miwa Takahama:** eh, final de semana não, eh, sexta-feira.  
**Thiago Lobo Da Silva:** Não sei.  
**Erika Miwa Takahama:** Eu nunca sei também como que é as emendas  
**Gustavo Akira Uekita:** Eh, não sei.  
**Erika Miwa Takahama:** aqui. Pera aí.  
**Thiago Lobo Da Silva:** He.  
**Gustavo Akira Uekita:** as emendas, eh pelo menos como a gente fazia antigamente, eh a gente ou compensava ou a gente tinha que ser compensado porque uma a gente já tinha horas.  
   
 

### 00:01:57

   
**Gustavo Akira Uekita:** Eh, maioria das emendas que eu fiz de feriado ano passado, por exemplo, foi porque eu tinha horas de do projeto consignado. Aí eu pegava as emendas.  
**Erika Miwa Takahama:** É, todo mundo trabalha,  
**Gustavo Akira Uekita:** Hum.  
**Erika Miwa Takahama:** né? Quando o projeto tá pegando, falou, todo mundo trabalha mais. Verdade.  
**Gustavo Akira Uekita:** Tem que ver com o Henrique.  
**Erika Miwa Takahama:** É isso.  
**Guilherme Malinski:** Bom dia. Bom dia.  
**Erika Miwa Takahama:** Bom dia, Yeah.  
**Guilherme Malinski:** Bom ou não?  
**Luiz Morais:** Bom dia, pessoal.  
**Erika Miwa Takahama:** Bom dia, Yeah.  
**Guilherme Malinski:** Лоз. Beleza.  
**Luiz Morais:** Beleza.  
**Thiago Lobo Da Silva:** Bom dia, Ja.  
**Gustavo Akira Uekita:** А  
**Luiz Morais:** Да. A mais nova da IAS, as empresas reclamando do c\*\*\*\*.  
**Gustavo Akira Uekita:** Mas é claro, tem preço aí que tá gastando uma nota. A Uber já falou que não compensa, né? Tipo, do jeito que eles estavam fazendo, não tava compensando. Ô, é que também eles deixam meio livre, né?  
   
 

### 00:04:40

   
**Gustavo Akira Uekita:** Você for ver como o pessoal tava implantando, parecia meio vai gastando aí, a gente vê depois.  
**Luiz Morais:** É, tem muito hype, muita gente. Só brincando e nada de funcionar igual na época da pandemia, cara, era tantas ideias que o pessoal inventava e aportava não sei quantos. Eu lembro na empresa que eu tava lá tinha um setorzinho que o pessoal queria fazer algumas iniciativas. Aí o senhor chegou lá que ele ele entrou na sala, falou: "Tá vendo? Olha, ah, 28 milhões esse aqui. Aí como se tivesse achando que faturou 28 milhões. Aí a gente lêu direito, não, olha aporte de 28 milhões. Aí agora, 5, 6, 7 anos depois, eu olhei lá, a empresa não tinha dado lucro ainda. Então, o pessoal investiram milhões em ideias, cara. Ideias,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** puras ideias que não foram para frente a maioria.  
**Gustavo Akira Uekita:** cara, querendo não é um pouquinho, é um pouquinho as empresas de A também. Vocês viram lá no Trop que tá valendo quase 1 trilhão de dólares, era 908 bilhões de de dólares agora.  
   
 

### 00:05:47

   
**Luiz Morais:** É muito, tem muito mais especulação, né? Porque essas empresas que começaram agora, ninguém sabe se elas vão monopolizar ou se vai surgir outras melhores, né? que a Open tava lá monopolizando, aí de repente surgiu outras que passaram à frente.  
**Gustavo Akira Uekita:** E ainda por cima, tipo, nenhum dos modelos de negócio ainda se provou, sabe? É, ninguém deu lucro ainda. E  
**Luiz Morais:** É de negócio sim, modelos de A mesmo. Então é assim,  
**Gustavo Akira Uekita:** tipo,  
**Luiz Morais:** veio para ficar. Agora negócio ainda não tá funcionando bem porque ele automatiz ele traz vantagem de um lado e desvantagem de outro, né?  
**Gustavo Akira Uekita:** exato. E tipo, quando você vai ver, cara, eles têm um prejuízo muito grande se você for analisar as empresas de A, tipo, quando você tá lendo a DR deles, por exemplo, quando você vai analisar os números, eles parece que a Uber é uma empresa, eles fazem parecer que a Uber é uma empresa muito lucrativa. Até o prejuízo da Uber até que é OK. Então é um modelo que não se sustenta por enquanto, pelo menos pelo modo de precificação atual, eu acho que não é um modelo viável.  
   
 

### 00:07:04

   
**Luiz Morais:** para para essas empresas mesmo. Agora as empresas que souberem  
**Gustavo Akira Uekita:** Ah, não. Sim, para as empresas que souberem utilizar,  
**Luiz Morais:** utilizar  
**Gustavo Akira Uekita:** saberem fazer o tradeoff certinho, é uma ferramenta muito boa. Eh, é só saber fazer. É que o pessoal sempre que tem alguma coisa muito nova,  
**Luiz Morais:** a  
**Gustavo Akira Uekita:** é, fica maluco. Tudo é i tudo é tudo é para  
**Luiz Morais:** Olha,  
**Gustavo Akira Uekita:** cima.  
**Luiz Morais:** que acaba desperdiçando muito, né? Mas vai passar também, como todos passam, né?  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Vai ficar os aprendizados e no final das contas eu acredito que vai ser a mudança maior que a humanidade já teve mesmo.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Henrique não falou nada, né? Já passaram 7 minutos.  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** Vocês acham da gente começar?  
**Gustavo Akira Uekita:** a gente pode começar qualquer coisa,  
**Luiz Morais:** Bur aí.  
**Gustavo Akira Uekita:** tem a transcrição também, né?  
**Thiago Lobo Da Silva:** Beleza, vamos começar. Pode ser comigo aqui. Ã, ontem eu subi o a collection do Postman lá no document, assim como foi feito em Trust, a gente ele lê, né, integrado ali com o Open Pia e atualiza as collections.  
   
 

### 00:08:22

   
**Thiago Lobo Da Silva:** E ah, peguei essa tarefa também do do Luiz, tava muito bem escrita, sobre o a cobertura de erros nos providers ã do orquestrador de vendors, eh, subiss ontem. Aí aguardando o review de vocês também. E esse cara aqui, eh, o Henrique explicou lá, é mais uma um mapeamento eh de documento de documento não estruturado, não estruturado mesmo da resposta, né, pra gente fazer um acho que um depara para cá. e alinhar com o time de fraude também. Aí eu vou me concentrar nesse cara hoje, eh, pesquisar se foi feito algo anteriormente para outros vendors aí, mas acho que também já ficou mais claro. Eu vou mandando na trad lá pro Henrique se corresponde ao que ele espera quando escreveu a tesc. Ã, no mais, revisamos alguns PRs ontem, eh, sem impedimentos. Vamos da esquerda pra direita aqui. Aqui  
**Guilherme Malinski:** Cara, eu tenho só uma dúvida rapidinho.  
**Thiago Lobo Da Silva:** é  
**Guilherme Malinski:** Aquele de biometria a gente fechou todos, né, de provider lá que a gente tava fazendo com orquestrador para poder controlar a cota de biometria. Esse já foi todos,  
   
 

### 00:09:44

   
**Thiago Lobo Da Silva:** isso já.  
**Guilherme Malinski:** tá? Aí, outra dúvida, a gente não tem mais nada, então, para mexer aqui com solução adicional de biometria, né? Acho que aqui a gente travou, não tem mais nada, né?  
**Thiago Lobo Da Silva:** p\*\*\*\*  
**Luiz Morais:** Tem esse esse só ver esse card aí,  
**Thiago Lobo Da Silva:** não.  
**Luiz Morais:** testar ele, rodar e aí quando subir vale um teste geral nele, né? Olhar o dashboard também porque teve essas mudanças. Não lembro se teve um card de teste geral,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** teve  
**Thiago Lobo Da Silva:** Não é depois de ligar ligar a flag via a última lá, né? controlador  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** só acho que vale criar dois card, um de teste geral este para validar essas novas mudanças todas,  
**Thiago Lobo Da Silva:** não.  
**Luiz Morais:** o comportamento todo e produção também. Vocês dois car zerar  
**Gustavo Akira Uekita:** acho que na verdade eu col eu deixaria dentro dessa própria tarefa, né,  
**Luiz Morais:** essa pro  
**Gustavo Akira Uekita:** como definição de done,  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** porque se você for pensar é as mudanças específicas desse quickens. Então, tecnicamente tá dentro dessa  
   
 

### 00:10:42

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** tarefa.  
**Luiz Morais:** faz sentido também.  
**Thiago Lobo Da Silva:** É, mas preciso mesmo. Beleza, a gente revisa e leva esse cara também para pros  
**Luiz Morais:** Boa.  
**Guilherme Malinski:** Boa.  
**Thiago Lobo Da Silva:** testes.  
**Guilherme Malinski:** Aí depois que depois disso daí eu já vou fechar a iniciativa lá no no board principal também pr a galera tá de uma perguntada aqui.  
**Gustavo Akira Uekita:** Eh, da minha parte você pode dar um você pode eh dar um relot na página que  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** assim eh esse cara ontem eu entreguei algumas tarefas em relação ao componente de residência, né? A gente terminou já de fazer o próprio spike, já tem as tarefas todas escritas no Gira. Eu já tô puxando as tarefas, já entrei algumas em Trust. Ã, também temos a questão do Trust Events, né, que a gente tava adicionando metadados dos provedores, ele já tá indo pra produção. Eujei ele agora a pouco, então ainda tá rodando a action para ir para product. Hã, eu também fiz as, tem uma tarefa em code review que é de documenta as os DTOs para chamada de document manager, além de fazer o própria, a própria chamada com o create document manager no Trash Gateway, mas a gente já pode puxando as tarefas, é paralelizável, sim.  
   
 

### 00:12:12

   
**Gustavo Akira Uekita:** Tá, temos as quatro repositórios, só um que não dá para puxar ainda que é do web, do customer jour web, mas do tanto do widget como document service como trust tarefas podem ser puxadas no momento, ok? Todas as tarefas já estão em to.  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** Beleza?  
**Thiago Lobo Da Silva:** valeu.  
**Gustavo Akira Uekita:** Вот.  
**Thiago Lobo Da Silva:** Só com o Luís  
**Luiz Morais:** Boa. Eu sigo com os testes em stages em stage, eh, na verdade local, né?  
**Thiago Lobo Da Silva:** aqui.  
**Luiz Morais:** local bar. Eh, em paralelo, movi para don ontem do widtit de documentos eh de de gestão de documentos, esses quatro cards que estão em don. Ah, ainda falta se de documento de gestor de documentos. Voltando para o teste de do edit de biometria, já renderizo ele aqui localmente. Tranquilo. Está aparecendo aquelas aqueles putter com o copyright e aquele aviso de segurança. Éca, eh, não postei lá ainda porque ainda falta fazer algumas coisas para verificar o telas que tem alguns bloqueios local host. Vou ter que finalizar alguma coisa do local host, mandar para stage para poder ver todas. E aí eu coloco lá de uma vez para não mandar parcelada.  
   
 

### 00:13:38

   
**Luiz Morais:** Mas tá indo bem legal. Eh,  
**Thiago Lobo Da Silva:** Oi,  
**Luiz Morais:** até a próxima day. Vou finalizar esse local.  
**Erika Miwa Takahama:** Eh,  
**Luiz Morais:** Eh, já iniciar a questão stage, especialmente a questão já do leado, que é onde o nosso edit eh fica no meio do da esteira com os outros. No final tem um eh só para registrar um tradeoff. Ontem na trad a gente discutiu sobre uma solução de biometria via, mas tem outras soluções também que inclusive algumas parecem por algum aspecto até melhor, mas tem um tradeof também. Então só para ficar todo mundo alinhado pós deles faz sentido a gente conversar sobre isso. A minha parte é isso.  
**Erika Miwa Takahama:** É só uma dúvida sobre o footer que você falou.  
**Luiz Morais:** Sem impedimentos.  
**Erika Miwa Takahama:** Eh, o padrão que tá aparecendo, então, é que nem o do base layout, né, que é no desktop tá fixo lá embaixo e no mobile tá solto no scroll.  
**Luiz Morais:** Exatamente. Tô testando aqui no, na verdade no web fica no scroll. Você não consegue visualizar,  
**Erika Miwa Takahama:** Perfecto.  
**Luiz Morais:** você tem que eh fazer scroll. Tem até umas coisas aqui que talvez a gente precisa ajustar porque isso deixa um espaço em branco enorme.  
   
 

### 00:14:56

   
**Luiz Morais:** Ele poderia já aparecer, mas enfim, isso aí eu coloco no final dos testes para não ficar parcelando, mas é dessa forma mesmo,  
**Erika Miwa Takahama:** Beleza, fechado. Obrigada,  
**Luiz Morais:** viu?  
**Thiago Lobo Da Silva:** Poss daily.  
**Guilherme Malinski:** Vou marcar hoje à tarde um refinamento só pra gente poder passar ali sobre o que a gente precisa fazer  
**Luiz Morais:** Bom,  
**Guilherme Malinski:** no backoffice, tá? Aí conforme a gente for liberando as tarefas ali, vai ter mais uma pra gente puxar uma spike, tá?  
**Luiz Morais:** ô, ô, Gui,  
**Guilherme Malinski:** Pode  
**Luiz Morais:** eh, não sei se vai atrapalhar seus planos,  
**Guilherme Malinski:** falar.  
**Luiz Morais:** mas como essa semana é curta, tem um feriado amanhã e a gente tá no finalzinho de alguma algumas coisas. Seria possível você relocar esse aí para segunda, porque a gente tá, eu tô terminando, o pessoal tá terminando as coisas também,  
**Guilherme Malinski:** Claro que é possível.  
**Luiz Morais:** mas você que entendeu?  
**Guilherme Malinski:** Claro que é possível,  
**Luiz Morais:** É uma sugestão, porque eu acho que a semana entraria mais,  
**Guilherme Malinski:** meu querido.  
**Luiz Morais:** tipo assim, uma virada de chave mesmo,  
**Guilherme Malinski:** Não, pode ser.  
   
 

### 00:15:59

   
**Luiz Morais:** mas  
**Guilherme Malinski:** Vamos sim, pode ser sim. Segunda-feira eu apresento.  
**Luiz Morais:** olha.  
**Guilherme Malinski:** Então eu já vou deixar marcado aqui, a gente vai tá no inerson lá, mas aí eu já tento pegar um horariozinho aqui na segunda-feira ali no pega uma salinha também com o Henrique aqui, a Érica que vai tá lá, daí a gente passa ali. Então tranquilão.  
**Luiz Morais:** Ja.  
**Guilherme Malinski:** Eu tenho só uma dúvida rapidinho também, não sei se vocês tm mais posse dele. Eh, aquele do migrar MFE ali de documentoscopia e biometria, tem mais algumas tes ali no backlog. E aí são só mais aquelas que a gente tem para poder finalizar todo esse essa migração.  
**Luiz Morais:** Na verdade, o backlog é só documentação, dashboard,  
**Guilherme Malinski:** Não.  
**Luiz Morais:** tudo que é de código já está implementado, biometria já está tudo mergiado, eu já estou testando e documentoscopia já está implementado. Só tem CP que faltam fazer mecha, mas o resto é só eh dashboard, documentação e a tela de sucesso,  
**Guilherme Malinski:** Pô,  
**Luiz Morais:** viu?  
**Guilherme Malinski:** show de bola. Até assustei porque eu olhei aqui no nosso board, eu falei: "Pô, não é possível que é só isso aqui, já tá quase pronto, né?" Mas parabéns aí,  
   
 

### 00:17:07

   
**Guilherme Malinski:** mano. Muito rápido mesmo.  
**Luiz Morais:** É, foi rápido,  
**Guilherme Malinski:** Toda migração foi muito rápido.  
**Luiz Morais:** foi  
**Guilherme Malinski:** É,  
**Luiz Morais:** surpreendente.  
**Guilherme Malinski:** com certeza não foi fácil, mas foi muito rápido. Aí é louco. Muito bom, mano. Fechou. Pera aí.  
**Luiz Morais:** O pessoal tem o mérito também, o pessoal lá do do que fizeram os repositórios, eles criaram geradores, o negócio tá muito bem padronizado, tem umas 40 documentações, 40 páginas, né, literalmente. Então, tá bem legal também. Aí junta muita coisa, junta as coisas, tá? Ai o nosso aprensado. Então é muita coisa boa. Aí sobre ele terminou. Pronto. Sobre que eu falei biometria via Link.  
**Thiago Lobo Da Silva:** M. Yeah.  
**Luiz Morais:** É aquela créd pessoal. Mateus trouxe ontem que foi aplicado algo em contou o assunto e levou no afinal de contas um RFC que ele trouxe com quatro sugestões, soluções e a segunda lá pareceu mais viável. Eh, mas eu preciso falar para você até mesmo porque depois pode parecer que poderia ter sido melhor a opção, se eu não me engano, a um, que é de deploy duplicado.  
   
 

### 00:18:18

   
**Luiz Morais:** É dois deploys. Em tese, nós não faríamos nada. ele simplesmente adicionaria algumas linhas no no na CD e pegaria o nosso mini app, colocaria é no servidor web, porque hoje ele não faz deploy em servidor web, ele faz deploy no arctory em que o orquestrador importa como libro não tem acesso, mas até poderia porque nosso app é como application shell, ele pode ser acessado via navegador. Então deploy que ele fala é não só no artifact, mas também no servidor web. Isso daí em tese nós não precisaríamos fazer nada, seria um caminho muito mais curto, mais simples, né? Aí, por outro lado, eh, antes de falar do outro lado, só para contexto rápido, hoje o nosso mini app ele é pel, então ele não é acessado direto pelo navegador. Nós testamos direto porque existe outro application que é o Trust Appsy que ele vai lá e injeta o biomet app e o documento app. Então, a solução dois lá que foi discutida seria a gente criar um outro outro application root. eh para que faça isso que o Trust Epsy faz hoje, a gente teria que manter esse outro componente, esse seria o custo e o tradeoff entre a opção de dois deployes e que o segundo deploy não teria isso daí não precisaria ficar criando e mantendo outro componente para fazer isso daí.  
   
 

### 00:19:50

   
**Luiz Morais:** Só que a para essa desvantagem, eu ainda tenho que conferir, mas achei melhor falar logo com vocês para ver o que é que vocês acham, porque senão haveria perda de trabalho e tudo. A desvantagem seria que a gente só replicando o deploy, eh, não teria, a gente teria que fazer lidar com questões futuras que hoje não tem de autenticação. A questão de observabilidade não ficou claro ainda, mas eu acredito que pode ter desafios. a gente pode não aproveitar algumas coisas, algumas lips que já vem no repositório, porque a gente meio que teria que criar um servidor web eh separado e a gente teria que lidar com algumas coisas com ele. Então, pra gente aproveitar o suporte do repositório, costuma de web, eh, nesse caso web, eh, a melhor opção seria a gente criar esse outro app root, como é o Trust Apps hoje. Ele é um que dá um pouco mais de trabalho, mas é algo mais escalável, que vai aproveitar mais o suporte do repositório. E aí, o que que vocês acham? Eu, na minha opinião, eu acho melhor a gente eh investir um pouco mais de tempo e aproveitar o suporte repositório, ficar mais alinhado, tem a questão se precisar futuramente autenticação, observabilidade, outras lees, outras dependências, vai facilitar muito no futuro.  
   
 

### 00:21:05

   
**Luiz Morais:** E a criação hoje com tantos recursos de Saple não é tão demorada. Vocês acham o quê?  
**Gustavo Akira Uekita:** H, em relação a criar o date de form, eu concordo, eh, fica melhor, principalmente pelos notas possíveis futuras evoluções também, que se tinha a ideia de criar um link que podia fazer a esteira inteira, né, tipo tanto biometria quanto cometroscopia. Então faz sentido. Eu acho que também fica melhor pro nosso próprio gerenciamento de como funciona. Então eu concordo. Para mim tem que fazer um lead formar ele como a gente faz com trust appsy. Não vejo problemas em a gente se colocar um pouco mais de esforço, mas a gente ter essas essas vantagens.  
**Luiz Morais:** vocês outros alguma objeção, não, né? Boa. É melhor. Eh, além disso, me parece, eu vou ter que conferir porque tudo muito novo. Me parece que não vai nem ser necessário le, vai ser necessário a gente criar um app no, porque quando a gente cria esse outro app dessa outra forma, ele faz o deploy no servidor e fica relacionado lá ao repositório. Ele fica gerenciado com suporte do repositório. E por isso, por ele ser um approot lá, ele consegue receber eh requisições diretamente.  
   
 

### 00:22:36

   
**Luiz Morais:** Hoje só não consegue porque ele não fica no servidor web, ele fica só no appactor, é VIIP. Então, possivelmente a gente só tem que criar mais esse apportar o outro como pensar com deforme, nada disso quando for via link, só quando for via esteira mesmo. E a esteira também já tá rodando aqui. Eu só fazendo o teste, mas aparentemente já tá fluindo muito bem. Então fechou, né? Boa. Só abrir esse card aí. Mas eu vou priorizar o teste atual pra gente já encerrar e aí se não terminar qualquer coisa a gente no começo da semana que vem a gente vai ver essa via link. Então fi  
**Gustavo Akira Uekita:** Ô Luiz, só um pontinho. Ã, você tava fazendo os testes em stage ou local?  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** Porque o pessoal tava reclamando que o Natan tava falando que biometria no deform.  
**Luiz Morais:** Não, eu tô fazendo só o local ainda. E não meiei aquele do customer journal web, que é o que faz o o lead for usar.  
**Gustavo Akira Uekita:** Vê,  
**Luiz Morais:** Então acho que não tem relação.  
**Gustavo Akira Uekita:** vê se não action.  
**Luiz Morais:** Vou dar uma olhadinha, a não ser que tenha meiado de novo sem querer, mas tá lá na  
   
 

### 00:23:52

   
**Gustavo Akira Uekita:** Vê se vê se a per já aconteceu antes. Vê se o draft não mergiou.  
**Luiz Morais:** frente.  
**Gustavo Akira Uekita:** Se o draft mergiou, pede pro pessoal fazer um rollback só pro Natan poder testar, que eles estão bastante e testando bastante. Eu acho que o o fluxo, né? E para passar no fluxo é dependente da  
**Luiz Morais:** É, eu vou olhar,  
**Gustavo Akira Uekita:** biometria.  
**Luiz Morais:** vou olhar, mas talvez não tenha relação não, porque não tá meiado de novo não. Eu ainda tô no teste local, testando edit, rodando edit aí, ajeitando algumas coisinhas que eu ele jogou com quad pers tem que ser como pf verbles,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** fazendo alguns ajustezinhos assim.  
**Gustavo Akira Uekita:** É só para ter certeza, tá? Tipo,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** porque o, eu tô vendo aqui em stagion,  
**Luiz Morais:** Já  
**Gustavo Akira Uekita:** então provavelmente é alguma coisa com customer jour mesmo.  
**Luiz Morais:** tá. Ou então o nosso próprio wid atual que ele pode ele tá com aquele comportamento de ontem lá que o pessoal de Benet chamou, né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** É toda molhadinha aqui  
**Gustavo Akira Uekita:** Mas bo é só para não  
**Luiz Morais:** para  
**Gustavo Akira Uekita:** paralisar o teste dos outros times mesmo. E é isso.  
**Guilherme Malinski:** Fechou então galera.  
**Gustavo Akira Uekita:** Deixa eu ver.  
**Guilherme Malinski:** Valeu então galera, bom dia aí.  
**Gustavo Akira Uekita:** Pessoal,  
**Guilherme Malinski:** Bom feriado,  
**Gustavo Akira Uekita:** bom dia.  
**Guilherme Malinski:** né?  
**Henrique Luiz Sousa:** Valeu. Bom dia.  
**Luiz Morais:** bom dia, pessoal. M.  
   
 

### A transcrição foi encerrada após 00:25:28

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr