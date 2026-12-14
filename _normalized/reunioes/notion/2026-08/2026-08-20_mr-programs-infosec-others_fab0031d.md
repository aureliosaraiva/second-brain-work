---
title: "MR-Programs: Infosec & Others"
date: 2026-08-20
datetime_madrid: "2026-08-20 17:05"
datetime_brt: "2026-08-20 12:05"
source: notion-meeting-notes
notion_page_id: 3c2ed3be185b816b9d16c388fab0031d
notion_url: "https://app.notion.com/p/3c2ed3be185b816b9d16c388fab0031d"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5237
raw: _raw/reunioes/2026-08-20_mr-programs-infosec-others/notion-fab0031d.md
raw_id: reu-2026-08-20-mr-programs-infosec-others
---

# MR-Programs: Infosec & Others

## Resumo

### Tarefas
- [ ] Pesquisar soluções multi-cloud emergentes (AI-native) que facilitem migração entre fornecedores
- [ ] Revisar números de aplicações para separar aplicações reais (núcleo) dos repositórios gerais
- [ ] Trazer breakdown detalhado dos quatro pilares de maturidade InfoSec na próxima reunião
- [ ] Trazer temas técnicos de InfoSec solicitados por Ricardo na próxima reunião
- [ ] Apresentar resultados do piloto de observabilidade com a tribe de Risk Banking na próxima reunião
### Progresso
**Infraestrutura e Multi-Region**
- Atualmente não há multi-region ou multi-cloud: workloads de data em Oregon, workloads SCD em São Paulo, mas nenhuma aplicação distribuída em múltiplas regiões simultaneamente
- Multi-cloud apresenta complexidade técnica elevada devido a incompatibilidades de APIs entre fornecedores
**Classificação de Aplicações**
- Sistema de classificação em 4 tiers (Tier 0 = infraestrutura base crítica até Tier 3 = experimental)
- 42% das aplicações já classificadas (aproximadamente 350 aplicações do total de 400-500 aplicações reais)
- Classificação permite estratégias diferenciadas de backup, replicação e métricas por criticidade
**Observabilidade**
- Time de observabilidade (2 pessoas em Foundation) está puxando guilda de observabilidade
- Foco primário é técnico: entender comportamento de aplicações em produção, detectar erros, latência e problemas de features
- Estratégia de engajamento próximo com cada tribe para instrumentação customizada por contexto de negócio
- Piloto iniciado com tribe de Risk Banking
- Uso de Datadog para compartilhar funcionalidades e boas práticas
- Instrumentação bem feita facilita detecção automática de problemas por agentes
**Estratégia de Backup**
- Não será implementado multi-region ativo devido a custo e falta de justificativa de negócio
- Backups diários replicados para outras regiões (Oregon) para cenários de desastre
- Já existem backups hoje com point-in-time recovery (até 1h antes), mas ficam na própria conta
- Uso de AWS Backup e Vault Lock para proteção contra deleção, inclusive em ataques cibernéticos
- Estratégia de testes de restauração será implementada (requisito regulatório)
- Capacidades construídas poderão ser reutilizadas para multi-region futuro se necessário
**DBRE**
- Time de DBRE (Database Reliability Engineering) migrou de Data para Foundation
- Responsável por performance de bancos transacionais, apoio em incidentes e otimização de esquemas
**InfoSec - Governança, Risco e Compliance (GRC)**
- Maturidade evoluiu de 2.02 para 2.09 (escala não linear - quanto maior, mais difícil avançar)
- Time de GRC cresceu de 1 para 3 pessoas
- Áreas com mais oportunidade de melhoria: Identity Security e Governança/Riscos/Compliance
- Product Security e Defensive Security evoluíram mais (temas técnicos)
- Uso atual de IA como copiloto para review de políticas e assessment de fornecedores
- Visão futura: agentes contínuos na plataforma HSM para avaliação de risco de fornecedores, inteligência de ameaças e automação de documentação de business continuity
- Documentação de business continuity será gerada por agentes varrendo Slack, Jira e Confluence, com humanos focando em manutenção e refinamento
### Bloqueios
**Backup Real-Time para Aplicações Críticas**
- Backup diário pode não ser adequado para aplicações com transações financeiras que não podem perder 24h de dados
- Possíveis soluções discutidas: backups mais frequentes, replicação ativa para outra região/conta, ou uso de eventos no Kafka
- Classificação por tiers permitirá estratégias diferenciadas
**Multi-Cloud**
- Preocupação com lock-in de fornecedores grandes (AWS)
- Migração automática entre clouds parece não existir de forma seamless
- Funcionalidades específicas de cada cloud (ex: mensageria) não são 100% intercambiáveis
**Maturidade InfoSec**
- Ritmo de evolução diminuiu - escala não linear dificulta avanços
- Processos de identidade ainda são manuais, aguardando plataforma
- Necessidade de breakdown mais detalhado dos pilares para melhor visibilidade
**Governança de Identidades e Permissões**
- Caso do World Model (documento compartilhado com pessoas erradas) não seria detectado por ferramentas atuais de postura de cloud
- Ferramentas atuais focam em configurações técnicas, não em contexto de negócio
- Discussão sobre agente distribuído vs. centralizado para avaliação contínua de riscos
**Formato das Reuniões**
- Muitos tópicos sendo cobertos superficialmente
- Sugestão de novo formato: overview rápido de indicadores (15 min, 4 páginas) seguido de deep dive em 2-3 tópicos específicos
- Comparação com programa de IA: mapear todos os processos e penetração da solução

## Transcrição

Então, por exemplo, a gente tem os nossos workloads de data em Oregon e alguns workloads da SCD em São Paulo. Essas são outras regiões. A gente não tem casos de um mesmo workload, ou seja, uma mesma aplicação. que está distribuindo em mais de uma região ao mesmo tempo. Por exemplo, o Banquinho roda em São Paulo, o Retici está em Oregon e não em mais de uma região ao mesmo tempo.
Quando a gente fala de multi-cloud, a completidade é maior porque além dessa questão de latência entre as regiões, eu preciso me preocupar com as dependências. que a gente tenha dentro daquele fornecedor. Então, eu tenho que me preocupar que determinadas APIs da AWS eu preciso suportar também as APIs do Google.
para que a minha aplicação rode ao mesmo tempo nos dois fornecedores. É uma capacidade técnica bem maior e, em alguns casos, pode acabar levando a gente a... se limitar as funcionalidades que a gente consegue usar, porque nem tudo tem uma compatibilidade direta entre um e outro. Então hoje a gente não tem multi-region, não tem multi-cloud, tem nenhuma outra coisa de...
Beleza, tá claro, com o surgimento das novas clouds, ficou um pouco estranhado que este processo de ter multi-cloud não seja mais simples, então gostaria que você desse uma mergulhada. para ver que a gente não se tenha perdido e que tenha algumas soluções novas, AI native, multi-cloud, que permitam ter qualquer padrão, qualquer imagem. Este é um problema que me parece que tem em todo o mundo, não é?
Então, sei lá, de repente tem alguém que tem que levar alguma solução. Então, por favor, mergulhe aí, tá? Tá ótimo. Aqui sua preocupação é mais no sentido de lock-in e custo, Sérgio? Acho que me dá a sensação que ter esse tipo de fornecedores de infraestrutura tão grandes, com tanta dependência, nunca é bom. E aí me parece que estão surgindo...
novos players que estão ganhando market share de forma acelerada e em outro domínio, no domínio de dados, por exemplo, o surgimento de Databricks ao final acaba trazendo um paradigma completamente diferente da existência. e que está tendo uma adopção muito forte. Tem novas cláusulas que estão tendo uma adopção muito forte por motivos semelhantes. Mas eu acho que ninguém vai...
deixar de trabalhar com a Amazon. E isso me dá a sensação de que alguém está pensando nesse tipo de problema, de evitar dependência, mas não como multi-region, mas como multi-cloud. de uma forma que seja seamless. E se eu for um cara tocando um New Cloud, eu imagino que estaria pensando nesse problema e criando uma solução que permita fazer esse processo de migração.
De novo, estou falando aqui como leigo, depois de ter lido aí um pouco sobre o tópico. Mas dá aí uma pesquisada, por favor. No mínimo, fiquemos aí perto disso. Perfeito. Esse cenário de, por exemplo, ter funcionalidades específicas em outras clouds é algo que é mais próximo do que a gente consegue imaginar.
É a migração automática entre clouds que parece não existente. Ele vai muito do núcleo comum de funcionalidade de todos, por exemplo, subir uma máquina para rodar um aplicativozinho dentro dessa máquina. é uma funcionalidade que existe meio que similar em várias Clouds. Mas, por exemplo, se essa aplicação que roda nessa máquina usa um serviço de mensageria da Amazon, por exemplo.
A mensageria da Oracle vai ser diferente e a aplicação vai acabar precisando de adaptações Então, não é 100% intercambiável Eu entendo, e ao mesmo tempo me dá a sensação de que esse é um problema que não é único gente sempre é um pouco mais geral eu sou pessoa para ficar aí a antenadas não vai seguir o jeito é comentando rapidinho sobre a classificação de aplicações a gente já comentou
um pouco sobre isso, mas historicamente a gente tem quatrocentas e tantas aplicações rodando nos recursos da Creditas que a gente trata da mesma forma. Então, as regras que a gente tem para todas elas são as mesmas, as funcionalidades da plataforma são as mesmas, a disponibilidade que a gente considera como target para elas são as mesmas.
E a gente percebeu no começo desse programa que era importante ter muito claro quais eram as mais críticas. E aqui crítica a gente quer dizer que aquela aplicação que sozinha se ela cair derruba, por exemplo, um produto inteiro. ou aquela aplicação que é crítica para créditos como um todo. Então a gente tem uma classificação em quatro tiers diferentes. Zero tier zero, plataforma...
de infraestrutura base, que caiu a prejuízo inteiro, até o Tier 2, o Tier 3, que são aplicações mais experimentais ou para fluxo de desenvolvimento, enfim. E a gente precisa de algum nível de classificação, já que a gente não tinha acesso histórico, a gente precisava disso ser classificado por quem entende que são os times de engenharia. Então a gente tem um processo...
que fiquem já no saco do desenvolvedor, na Pull Request, enfim. E a gente está hoje com quase metade, 42% das aplicações classificadas para a gente saber quais são as nossas aplicações mais críticas.
Renato, eu acho que o além de rever os números que estão aí, tá, a gente não tem 820 aplicações, tá? A gente tem mais ou menos umas 400, 500 no máximo, tá? o 820 são repositórios em si, tá? Eu acho que talvez a gente possa separar aqui quanto das aplicações realmente que estão no núcleo, que são aplicações de verdade.
classificado versus os repositórios em si, tá? É, perfeito. Pode estar contando o libraries, pode estar contando outras coisas, é fixo. Isso, porque no geral as aplicações já deveriam estar muito mais... As 350 deveriam ser praticamente todas as aplicações da Credit Digital, né?
E aqui a gente entende também que tem uma cauda longa de aplicações que por muito tempo não são mexidas, mas isso vai correlacionar também com aplicações menos críticas. Então, a tendência é que as críticas já estejam assim. Isso aqui é importante por quê? Porque toda discussão sobre backup, sobre replicação, sobre métricas da plataforma, ela começa de prioridade pelas aplicações mais críticas.
bacana aí passando por as evoluções de observabilidade é isso é um tema mega importante para o programa em si é que é um tema menos automatizável e mais mano a mano A gente tem bastante coisa que dá para fazer no nível da plataforma diretamente, resolver os temas diretamente de forma automática.
mas a gente precisa de conhecimento de negócio embebido também nessa observabilidade. Então, além de medir taxa de erro e se a aplicação está online ou não... Eu preciso saber se estão sendo introduzidos novos erros ou se o comportamento que aquela aplicação deveria estar em produção não está sendo seguido.
para isso a gente precisa de instrumentação, eu preciso que aquela aplicação emita métricas, emita logs, emita instrumentos que eu consiga medir no nível da plataforma. se aquela aplicação está se comportando como deveria e aí eu posso tomar outras medidas automáticas desde alertar até iniciar, por exemplo, um rollback de um deploy ou...
pensar em algum tipo de, inclusive ligando com o tema que o Aurelio levantou na outra, de correção automática, um request automático para algum tipo de erro que tenha aparecido só em produção. Mas para fechar esse ciclo aqui, a gente precisa disso instrumentado. E isso depende de alteração em cada aplicação, que não é uma alteração mecânica. Ela depende do contexto daquela aplicação.
Para isso, a estratégia do time tem sido esse time de observabilidade, que tem duas pessoas dentro de Foundation focadas nisso, e estão puxando essa guilda de observabilidade. A gente tem um tema, um fórum um pouco maior voltado para a consensuação para compartilhar com as práticas e com os times de engenharia.
e também esse engajamento mais próximo time a time, a ideia é juntar com cada com cada tribe fazer um acompanhamento a nível de entender contexto de negócio daquelas aplicações, dá sugestões de como a gente poderia metrificar e instrumentar aquela aplicação melhor, dá mais visibilidade lá no deitador da plataforma.
de como aquela aplicação está performando e aí, a partir dali, o time passa a ser a owner daquilo. Então, a ideia não é que o time de infraestrutura seja a owner da instrumentação, das métricas, a ideia é que o próprio time de engenharia seja a owner.
mas a gente usa o time de infraestrutura para conseguir guiá-los nisso.
E aí a gente tem começado isso agora com um piloto com atributo de Risk Banking, que é algo mais recente, mas que o time já está começando a... fazer esses engajamentos mais próximos para a gente ter um resultado mais legal imagino que na próxima almoça a gente já consegue trazer.
eu acabei inventando um pouco mas enfim é outra outra coisa aqui é a guilda que aí é uma comunidade mais horizontal é mais compartilhamento de conhecimento A gente também está trazendo talks do Vendor, no caso do Datadog, para compartilhar as funcionalidades que estão disponíveis. Às vezes a gente ainda não faz uso. Boas práticas aqui para o nosso stack.
do Spring, ver como que a gente consegue implementar essa instrumentação de forma mais fácil e também olhando para coisas do tipo skills de implementação para facilitar essa instrumentação com menos trabalho E compartilhar boas práticas de times que tenham isso dando certo.
Boa. E aí, passando rapidinho... Desculpa, Renato, bem rápido. Esse tema da observabilidade é para que tipo de uso? São usos unicamente técnicos ou usos também de negócio? O uso primário aqui é técnico, mas tem casos em que a gente entra em uma zona cinza, por exemplo
Eu consigo medir se determinado deploy teve um impacto numa taxa de conversão, por exemplo, para tentar detectar se aquilo causou algum problema. esse tipo de instrumentação pode ser útil também para um time de negócio só que o tooling que a gente usa é mais voltado para engenharia
mais diretamente e não necessariamente a gente está preocupado com números hiper fidedignos como um reporte que a gente iria querer para uma visão de negócio. Mas define qual é o objetivo, qual é a missão de observabilidade.
observabilidade tem a intenção de garantir que a gente consegue entender como as nossas aplicações estão se comportando em produção. Então, por exemplo, hoje a gente tem um percentual grande de incidentes que acontecem porque alguém avisou para a gente que está com problema.
Eu estava aqui confundindo o termo com traçabilidade, que é um termo que se usa também em engenharia, mas tem a ver também mais com negócio também. Mas aqui não é isso que estou tentando buscar, estou observando o comportamento das aplicações, identificando quando tem aumento de latência, quebra de uma solução.
uma feature que não está rolando, etc, diferente de traçabilidade, onde estou tentando buscar de onde vem algo que acontece, qual é o caminho, a rota que me levou até esse ponto específico. Isso também tem aqui no sentido mais técnico, por exemplo, eu dependo de uma aplicação de plataforma, eu sou um time de auto.
dependendo da aplicação de plataforma. De repente, minha taxa de aprovação foi para o chão. Eu deveria facilmente perceber que foi uma mudança na plataforma que... correlaciona com essa minha mudança aqui, com essa minha queda na taxa, isso também tem relação com a observabilidade. Eu quero comentar que essa ideia que a gente está desenvolvendo com o Aurélio ali de ter um olhar para a produção e tentar se antecipar, a Banks depende muito dessa observabilidade.
da gente ter isso instrumentalizado para que não só um humano também possa avaliar as aplicações, mas que esses sinais sirvam para guiar um agente, como esse de... Esse tipo foi o nome que a gente deu a Janitor do...
Enfim, esqueci o nome que a gente deu lá na última reunião. É, dar visibilidade do que está acontecendo em produção ajuda os agentes também. É, inclusive... Por experiência própria, quando a aplicação está bem instrumentada, é inclusive mais fácil que um agente consiga encontrar o programa por conta própria.
Enquanto que uma aplicação que não está instrumentada depende muito mais da expertise do humano Porque ele vai lembrar que três meses atrás teve um incidente parecido, que foi assim, assim, assado E aí a gente depende menos desse contexto quando a aplicação está bem instrumentada.
Passando rapidinho por estratégia de backup, a gente já passou em algumas notícias passadas que não estamos indo para um modelo de multi-region. em que a gente replica de forma ativa para outra região. Então a ideia não é que isso por conta de custo, enfim, porque não teria uma justificativa de negócio para isso.
Então, a estratégia que a gente está pensando aqui em cenários de desastre, por exemplo, a Virginia cair, é a gente ter um backup que seja replicado para outras regiões de forma automática. isso a gente consegue fazer de forma usando os serviços gerenciados ali enfim é só que a gente compra com isso um
uma frequência desses backups menor e um tempo para restauração maior, certo? Então, o nosso backup é diário, então a gente roda um backup de madrugada, de todos os bancos. a gente replicaria esse backup para outras regiões para conseguir reagir em caso de desastre e caso aconteça um desastre no meio do dia seguinte, por exemplo, a gente teria a possibilidade de restaurar
só que isso usando o backup do dia anterior. Então, parece que realmente a gente só chegaria nisso em cenários extremos, em que tem uma perspectiva de, sei lá, Virgínia ficar uma semana ou qualquer coisa assim fora do ar. o que nunca aconteceu, mas isso também acaba sendo útil por outros motivos. A gente pode pensar em cenários aqui de desastre cibernético, né, por exemplo, Hansel e Gretchen.
na conta, a gente ter a capacidade de ter esse backup em outras contas, mesmo que na mesma região, permite a gente subir o ambiente novamente e não ter uma perda de dados tão significativa. E também cria capacidades que o time pode, vai reusar caso no futuro a gente queira chegar numa estratégia de multi-region mais agressiva.
Então, se daqui a um ano, dois anos, a gente chegar à conclusão que, inclusive por motivos de percepção de resiliência, não acredita, enfim... que a gente quer ter uma estratégia de multivídeo a gente vai reusar boa parte das capacidades que a gente precisa construir para isso agora de todo jeito que é a plataforma poder rodar em vários ambientes a gente ter
um mínimo de infraestrutura rodando em outra região, tudo isso a gente consegue reusar no futuro também.
Rapidinho só sobre o ponto do backup ali, tá? A gente consegue ter alguma solução um pouco mais próximo do real-time para aplicações mais críticas? Por exemplo, a gente tem aplicações que têm transações financeiras. Eu não posso perder, talvez, 24 horas de registro, de informação, por conta de um backup que foi feito no dia anterior.
mais crítico coisa que envolve passeio né então talvez a gente pense em criar uma estratégia realtime para aplicações mais complexas de dados, né? Pô, a gente pode, assim, acho que a questão lá dos tiros de criticidade ajudam nisso, inclusive, para a gente poder ter regras diferentes.
Aqui vai depender um pouco da estratégia que a gente quer, porque o backup impacta um pouquinho a performance enquanto ele tá rodando, então por isso que a gente roda de madrugada A gente poderia, sim, fazer com mais frequência para outras aplicações, ou até, em casos específicos, pensar numa replicação ativa para outra região ou outra conta.
mesmo que aquele banco não esteja sendo usado. Aí é um custo maior, porque a gente vai ter que ter uma infra rodando que não vai servir para nada transacionalmente, mas aí você teria um tempo de replicação de segundos. É, sim, porque são informações menos críticas, né, mas que são... registram informações de transação de depósitos na conta do cliente, por exemplo, coisas assim, cara, que talvez a gente precise de registro...
é quase que real-time, né? Sim. A gente também pode ir para a outra linha de falar, por exemplo, que esse tipo de transação teria que ter um evento no Kafka. que a gente já replica pra caramba, tá nesse 3, enfim aí é uma questão de arquitetura mas é possível sim, e a ideia da classificação é em parte pra gente poder ter estratégias diferentes dependendo da criatividade
é boa e aí só para comentar sobre essa estratégia a gente inclusive acho que um ponto que eu não mencionei a gente já tem backups hoje talvez a forma que eu coloquei tenha passado a impressão que não Só que esses backups eles ficam na própria conta, tá? Então, hoje a gente tem o point-in-time recovery, ou seja, se o Aurélio subir um bug agora, a gente consegue restaurar o banco.
com até uma hora antes do estado, então a gente consegue fazer isso e também tem backups diários que fazem full do estado do banco. Só que isso fica no próprio ambiente que o banco roda, então se por algum motivo aquele ambiente estiver indisponível, seja por um ataque, seja por um problema na região, a gente não tem acesso.
Então, toda essa estratégia aqui é para a gente poder replicar esses backups para outros ambientes. Aí o AWS Backup, o Vault Lock, etc, são para isso. são serviços que impedem a gente de deletar esses backups. Então, mesmo que a conta seja tomada, por exemplo, não é possível que faça uma sobrescrita desses dados.
Bom, enfim, tem detalhes do segmento aqui, mas a ideia é a gente ter isso entregue ainda dentro da iniciativa, com esses backups sendo replicados para a região de Oregon. que é uma região que a gente já usa por conta de data e a gente tem uma colocalização ali, enfim, evitava da gente ter muito espalhamento também e não é tão distante assim de Virgínia.
Vai cuidando o tempo aí, Renato, só seja ciente. Como continuidade, a gente tem também uma estratégia de testes de restauração, que é algo, inclusive, regulatório que a gente precisa fazer. é garantir que esses testes eles são sendo feitos periodicamente para garantir que os pecados funcionam coisa que a gente não faz hoje então a gente como parte da iniciativa também tem que garantir isso aqui inclusive do nível de política, procedimento, enfim, toda essa parte
mais burocrática. E isso aqui garante que os backups estão sendo não só feitos, como também funcionam. Acho que vale comentar uma anedota aqui bem rapidinho de um caso no passado que a gente precisou restaurar um backup, mas a gente tinha deletado a chave de criptografia do banco.
Então a gente tinha um backup, mas não conseguiu restaurá-lo e precisou ir por outros meios. Então esse tipo de teste é importante para pegar esse tipo de caso. Isso faz uns dois, três anos.
Perfeito. E aí, passando bem rapidinho aqui, acho que só um update que a gente ficou de dar no último e acabou não dando tempo. O time de DBRE, que era a parte de data. e é responsável pelos bancos transacionais da Creditas Ele agora faz parte de Foundation em grande parte porque está muito relacionado ali com a disponibilidade das aplicações
Hoje, esse time, ele é responsável por ajudar a garantir que os bancos estão com boa performance e que... Ajudar em incidentes, caso alguém faça alguma query, alguma migração que tenha problema. Ajudar na otimização dos esquemas junto com os times de engenharia.
Isso, enfim, no passado era estruturado dentro de data, mas Foundation está mais próximo desse tipo de trabalho, então a gente juntou isso.
Boa, partindo para a InfoSec, aqui acho que vai ser mais rapidinho, a gente trouxe só alguns detalhes sobre o tema de governança risk compliance. Foi o único tema que a gente não conseguiu trabalhar em mais profundidade aqui ainda Tem alguns temas técnicos que o Ricardo tinha pedido pra gente trazer, mas a gente traz no próximo
Aqui um GIF da maturidade, a gente teve uma mudança no snapshot bem recente, então a diferença não foi tão grande, aqui a gente partiu de 2.02 para 2.09. Aqui acho que só destacar um ponto, tem sido, tem que ter precisado mais energia para subir a maturidade a partir daqui, então...
Por mais que seja uma escala de 1 a 5 ela não é linear. Quanto mais a gente avança mais difícil fica avançar é algo bem. Os players também comentam. Então a gente tem. percebido aqui que alguns temas de... principalmente de identity, security, parte de gestão de identidades, que devem sair nos próximos meses, vão ajudar bastante.
Mas o ritmo de evolução tem diminuído um pouquinho, em parte por conta disso. Renato, tem algum jeito de mostrar quais são as áreas onde estamos mais aquém? e que são os que nos colocam nessa pontuação. Algo que a gente consiga entender e monitorar para hoje.
Sim, a gente tem esse número e só não trouxe aqui, mas a gente pode trazer quebradinho, sim. Esse número aqui é uma média de várias outras coisas, essas que a gente quebra nesses quatro pilares.
Desculpe, desculpe, mas senta, os quatro, pode voltar aí aos quatro pilares? Estes quatro pilares são os que compõem esse 209. Sim. Beleza. E aí, estes quatro pilares estão em base 100 ou como que...? Não, não. Aqui são, na verdade, informações diferentes. Este de cima é a informação da maturidade. Aqui, estes números são as quantidades de atividades diferentes de cada um destes pilares.
Desses quatro pilares, tem algum que é onde a gente é o mais ofensor? Ok, estou mal, eu quero melhorar. Onde que eu tenho que melhorar? Acho que esse tipo de reflexão, provavelmente, se você conseguir melhor que mostrar aqui a pontuação, esses verticais, esses pilares.
e identificar onde é que a gente está pior, onde é que a gente vai focar mais, etc, pode nos ajudar. Perfeito. É, a gente pode trazer mais, acho que melhor quebrado para a próxima. Aqui, a gente tem bastante, falando de cabeça aqui, a gente tem bastante coisa para melhorar na parte de identidade.
Então, hoje, nosso processo ainda é bastante manual, enfim, a gente está na discussão de uma plataforma que vai ajudar a gente nisso. E na parte de governança, o Riscos Compliance é um tipo de... que a gente tem que evoluir bastante, de atualização de política, essa parte mais, um pouco mais burocrática, mais contato ali com legal. São os dois temas que a gente evoluiu menos durante esse ano, tá? Os temas de...
Product Security, que é a segurança de aplicações da Creditas e de Defensive, que é a parte de proteção da infraestrutura, a gente conseguiu evoluir mais, sistemas mais diretamente técnicos. Os menos técnicos a gente evoluiu. menos, evoluímos, mas menos, e aí acho que a gente pode trazer esse breakdown melhor até para dar uma noção de onde a gente está melhor.
Boa!
Aqui acho que dando só um mapa bem rapidinho das interações do time de GRC, Governance, Riscos e Compliance, é um tema que tem... Bastante interação com várias áreas diferentes da Creditas, é bem ombra a ombra ali, acompanhamento com os outros times do ponto de vista mais corporativo.
seja para reportar updates, seja para responder a entes externos, responder basseiros, responder auditorias, como também dar apoio em áreas menos técnicas, com aspectos mais técnicos. Então, por exemplo, apoiar o time de legal com visões de governança de risco de tecnologia. Ajudar na avaliação de fornecedores, compras.
é ajudar com o treinamento de segurança junto com o people então esse time ele tem esse papel é até mais difícil de definir assim por ser tão expansível e não tão entregável, tão direto, tirando coisas como políticas e tal, mas a gente tentou trazer esse mapa aqui para dar uma noção do tipo de áreas de contato que existem.
E aqui acho que, passando bem rápido, tem um pouco uma visão de como a gente trata de cada um desses assuntos hoje. dentro de GRC e como a gente tem usado e pretende usar agentes para acelerar cada um desses. Não vou passar no detalhe cada um, mas acho que o ponto principal é a gente...
O time de GRCNC, que até pouco tempo tinha uma pessoa, agora tem três, vem usando... e as mais como copiloto até o momento mais como formas de acelerar por exemplo review de uma política ou avaliar ajudar no um assessment de um fornecedor, a visão daqui pra frente é dentro da plataforma de infosec ali que o time construiu, o HSM.
a gente ter agentes que servem o time de GRC de forma contínua, então dando um exemplo, ajudando na avaliação contínua do risco de determinados fornecedores nosso podendo monitorar as atualizações, inclusive de inteligência de ameaças que a gente tenha relacionado àquele fornecedor e a gente podendo tomar ações de forma um pouco mais proativa ao invés de reativa, como é hoje.
Outro tema é, por exemplo, a parte de business continuity, em que a gente tem um processo mega amoroso para construção de documentos, detalhando os processos, etc. E a visão do time aqui, que a gente está construindo agora, é ter esse processo sendo feito primariamente por agentes.
que vão varrer slack, varrer gira, varrer confluence pra trazer uma documentação, pelo menos v0, rascunho, que a gente consiga começar E que isso possa ser atualizado continuamente, de acordo com que essas documentações dos próprios times sejam atualizadas. Então, é tentar acelerar um pouco esse processo de construção e de atualização dessas...
um monte de documentação que o time de REC precisa manter por um motivo regulatório e entrar com as pessoas especializadas mais na manutenção desses agentes criação de fluxos de automação, por exemplo, com o N8n e para fazer entrevistas com as áreas quando for necessário, quando a documentação que a gente conseguiu detectar, que a gente não conseguiu perceber...
de forma automática, a gente precisa refinar isso para poder fazer algum tipo de double-check. Aqui tem um pouco mais detalhado cada uma das frentes, mas eu acho que esse é o gist. Renato, na conversa anterior, eu trouxe esse comentário sobre a gente que tinha o Fábio que detectou...
a história do World Model que estava em aberto, etc. Então, isso trouxe essa reflexão de como pode ser que um agente de uma pessoa esteja olhando para isso e a gente não ter isso como uma solução. Um, mais transversal para acreditas como um todo e dois, inclusive distribuída, para que todo mundo, qual é o agente de acreditas, qual deveria ser o pronto que vai interrogar-se constantemente para avaliar os riscos individuais que cada um de nós tem.
Não sei se tem algo de reflexão sobre isso. sei que não é exatamente o que estamos falando mas tem uma relação boa é o que a gente tem hoje é mais o sentido de é o chamado de casa né que é cláudio Fugiu o termo do significado do termo aqui, mas é mais sobre postura de configurações na cloud, tá? A gente usa uma ferramenta da cloud para isso, que ajuda a gente a detectar erros de configuração.
Então, para dar um exemplo, ajuda a gente a perceber se determinado documento está público para a gente ou se tem alguma permissão excessiva. Aquele caso do WorldModel era um pouco diferente e não foi detectado assim porque era... Um documento, um drive que estava compartilhado com pessoas, inclusive uma lista fechada de pessoas
mas que não deveria estar compartilhada com aquelas pessoas Então, tinha uma questão de negócio, de interpretação que o agente, pelo menos de mercado, não iria pegar Eu entendo que essa pergunta entra mais no tema aqui de postura de identidades Que entra aí na Identity Security Que é sobre quanta permissão a gente dá para cada um dos tripulantes, você acredita?
e também como a gente configura a compartilhamento de informações em plataformas como o Google Drive. Tem plataformas que dão isso de forma contínua pra gente, acho que também dá pra explorar isso de forma mais... descentralizada, como esse foi o caso, como foi esse caso do Fábio, mas o caminho que a gente tem imaginado é mais centralizando essa governança e usando uma ferramenta que ajuda a gente a detectar essas possíveis erros de configuração.
O Zanon, só dar uma sugestão aqui até para a gente pegar o feedback do Ricardo, do Sérgio de formato, mas a gente tem bastante tópicos para falar de InfoSec, né? Lá na Monfla de Iá, a gente tinha um cenário muito parecido, tinha um monte de assuntos rolando.
E aí a gente sempre passava muito superficial em cada um deles e não conseguia aprofundar talvez em algumas discussões. Não sei se faria sentido aqui também a gente dar uma repensada no formato, trazer assim uma sessão mais de indicadores e afins. Depois, talvez, escolher dois, três tópicos para aprofundar para a gente conseguir ter mais discussões. Não sei se faz sentido ter o Sérgio aqui, ou se é muito diferente de lá.
e depois aprofundizar em alguns tópicos específicos. Isso que é sempre o padrão, que normalmente não funciona bem. Normalmente o perímetro é algo que demora, às vezes 15 minutos, você abre quatro blocos, cada um deles uma página. Dedica 4 minutos por página para falar sobre aqueles 4 tópicos que incorporam tudo. Isso é 100% do problema. Em 4 páginas você revisa tudo.
E, obviamente, se conseguir entrar em um grau de profundidade e a partir daí você vai mergulhando, enfunsando tempo, do interesse, do que muda, se tem uma decisão específica para ser tomada, etc, vai entrando em algumas coisas específicas nas secções seguintes.
Acho que faz sentido. Normalmente também, aqui quando falamos, por exemplo, de maturidade, que eu estava pensando sobre isso, no final acaba sendo parecido com o que estamos falando no programa de IA. que, Renato, não sei se você estava lá ou não, mas que, ao final, qual é o mapa de todos os processos da Creguitas e como ela está penetrando dentro desses processos, né? Então, eu tenho...
4.500 processos mapeados na Acreditas, a IA está presente em 250, com um grau de desenvolvimento de um 35%, obviamente cada um tem um diferente. sendo geral e depois indo para o específico, acho que é ir evoluindo. Perfeito, a gente até trouxe aqui, só que bem escondidinho.
É que esse item aqui, que a gente até detalhou em outras, mais essa questão do breakdown do que que é mais envolvendo AI ou não, mas talvez a gente possa ter uma visão de diagnóstico que a gente traga em todas, né? que aí dá pra ser mais contínua e mostrar a evolução do negócio da edição.
Boa, depois eu puxo você aí pra uns 15 minutinhos, aí eu mostro ali algumas ideias do que a gente foi evoluindo também lá e pode ser que ajude aqui também. Boa! Valeu! Bom, e é isso! Essa daqui foi Minhas Cortinas!
São as próximas perguntas.
fechou então brigadão não sei se tem algum tópico aí que queiram que queiram tocar alguma coisa aí que De preocupación, se non está óptimo. Ficamos aquí con 15 minutiños de folga. Un abrazo aí, pessoal.
