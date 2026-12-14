Here is the result of "fetch" for the Page with URL https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f as of 2026-11-27T13:57:40.043Z:
<page url="https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"MR-Programs: KTLO <b><date start=\"2026-11-27\" start-time=\"10:00\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-27T13:55:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-27T13:00:00.000Z","url":"https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f">
MR-Programs: KTLO <b><date start="2026-11-27" start-time="10:00" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Colocar no ar o classificador de risco de PRs (PR Risk Classifier) para permitir merge automático sem revisão humana nos \~80% de PRs de baixo risco[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80dd86ecca37aa740463][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b800991adc7a70392963a]
- [ ] Zerar backlog de problemas de segurança nas aplicações usando o Zelador[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b801b8a85da454268ee1e]
- [ ] Concluir entrega do fluxo final de contratos consignados no admin (este mês), migrando 100% para a nova service[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80fca7acd2fc98ebd9e2][^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b803881dbddb3e3da6568]
- [ ] Apresentar linhas de custo non-personal para todos os owners e confirmar ownership[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b8050bf2cd18a00bbb515][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b8050bf2cd18a00bbb515]
- [ ] Ter o planejamento bottom-up de custos não-personais pronto em dezembro[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80eab2d7c7f408994971][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80eab2d7c7f408994971]
- [ ] Replanejar com Jeff o próximo ciclo de atuação das iniciativas de foundation[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b8010aa2ac45c268f9017]

### Progresso

<b>Zelador (automação de PRs)</b>

- Volume de PRs mergeados praticamente dobrou; número de repositórios implantados também aumentou[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80d7b310cdab2352f682]
- Custo por PR caiu de \~R\$200 (agosto) para \~R\$50 com os novos modelos testados[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b8083ba4ee04692cd386e]
- Classificador de risco rodando há 3–4 semanas: 80% dos PRs poderiam ir direto para produção sem revisão humana; apenas 20% requerem supervisão[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b800991adc7a70392963a][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80e7bccec0f65ab9fa69]
- Meta: escalar de \~200 PRs/mês para \~200 PRs/dia nas próximas 2–3 semanas[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b8055af57cbdbb4c125ec]
- Testando Code Rabbit para code review automatizado; iniciando em aplicações Tier 3 com progressão planejada para Tier 2 e Tier 1[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80959686cb110b343e7f][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b8011ad26eeaf28910024]
- Uso da tecnologia Tab Safe para auxiliar na classificação de risco de PRs em andamento[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80959b73cf8965942ddc][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b807cba15c70e45374d7e]

<b>Sistemas Legados</b>

- Redução orgânica contínua: 393 aplicações ativas vs. 595 em janeiro[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80c094cad694ca09d2f7][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b8084959bdb8adc599efb]
- Migração do consignado para service irá desligar grande parte do ecossistema de benefícios, reduzindo superfície de ataque (inclusive dentro do Dexter)[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80d5b300f100c821fe93][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b807b81aad4cee91d2149]

<b>Custo Non-Personal</b>

- Novo indicador de corporate software por HC sendo acompanhado; crescimento esperado no próximo ano (\~20%)[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b809da1dfdc5db6ac96c6]
- Custo total por HC em novembro estimado em \~R\$22.400: maior parte salário, R\$2k em ferramentas não-IA, R\$600 em ferramentas com IA[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80b0ad4bff3144d023ef][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b802f99c3e1fd4fed0e37]
- 16 grandes grupos de custo mapeados com Núbia, FPN e controladoria; owners sendo confirmados[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80a8b93dc3080f1715e5][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80a8b93dc3080f1715e5]
- Responsabilização distribuída: Matheus, Jeff, Tiago, Léo Luciano (BP), Maçã Engenharia e outros receberão seus "bolsões" de custo[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80c3a3c9d4b3147c2c93]

<b>Redshift / Databricks</b>

- Redshift: teto máximo de custo implementado; reconfiguração do ambiente junto com time DBRE para maior eficiência (com impacto em latência de queries)[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80a4a32dc3af29b89b02][^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80e497edfca898081506]
- Queda de \~90% nos custos de Redshift explicada pelas ações tomadas e limitações após incidente analítico[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80d38f2ae7b267486602]
- Databricks: cronograma mantido — início das ondas de migração com áreas de negócio previsto para meados/final de janeiro; infraestrutura AWS criada[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80a9a1e9f81b7b88f726]

<b>Foundation / Savings</b>

- Objetivos do ano cumpridos; plataforma LevelFork apontada como principal responsável pelos savings[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b8010aa2ac45c268f9017]

### Bloqueios

- Gargalo atual do Zelador não é a execução das tarefas, mas a <b>aprovação dos PRs</b> — desbloqueio esperado com o classificador de risco[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b804ebdc7f3afb2faf585][^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b80bc83d9fff7deaeffac]
- Redução adicional de sistemas legados depende de <b>evoluções de arquitetura</b> para grandes tacadas[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b801ab91fc3386c002b8d]
- Metodologia de rateio de custos de dados por query no Redshift é imprecisa (distribui mais custo com proliferação de queries via IA); melhoria em andamento, com resolução esperada na migração para Databricks[^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80619b2cc3c626a47669][^https://app.notion.com/p/425ed3be185b81ee9c70eff95370bb8f#425ed3be185b80508d24e9e9ec7afdd1]
- Custo de dados pressionado pela IA — não pelo custo direto da IA, mas pelo volume de dados gerado; pricing continua sendo o principal ofensor[^https://app.notion.com/p/425ed3be185b8077878cea6cb5b8f1f4#425ed3be185b809d9759d7e5162d4a6a]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
É importante que eu concordo com você. Vou priorizar. E criar mais conhecimento, né? Que pode ter modelos que são melhores para tema conversacional, para temas de back office, para temas de software, para tareas mais complexas, para tareas mais sencillas. E, bom, ir criando aí um pouco de inteligência e ir evoluindo essa inteligência para ser disponível para todos os times. Perfeito.
</line>

<line speaker="B">
Boa. Bom, aqui é só para falar um pouco da plataforma. Eu convido vocês a depois consultar que fala um pouco dessas atividades. Então, de todos que entram, ainda estamos no 24% de resolução contra 67% do que ele atua, mas não termina, porque faz o transbordo. Então, a missão aqui é converter esse transbordo em pontapé. É isso que os times estão trabalhando, alguns já conseguiram, outros ainda estão...
</line>

<line speaker="B">
trabalhando para isso.
</line>

<line speaker="B">
Aí vou dar um duplo clique aqui no zelador, aí o Aurélio fica à vontade para entrar também, mas a mensagem principal...
</line>

<line speaker="B">
do mês, a gente escala o número de PRs mergeados, dobra praticamente, ou mais do que dobra, assim que a gente aumenta também o número de repositórios que a gente já está implantado. O custo, na outra mão, cai também drasticamente. Então, em agosto, a gente chegou a gastar quase 200 reais por PR.
</line>

<line speaker="B">
Hoje, com os testes que a gente vem fazendo nos modelos, a gente já consegue um patamar de 50 reais. Então é notícia boa dos dois lados.
</line>

<line speaker="B">
Estava falando com a Aurélia mais cedo, a tendência é que no mês que vem a escala seja ainda maior.
</line>

<line speaker="B">
Porque a gente começa a endereçar os principais problemas que o gargalo hoje não é nem a tarefa, é a aprovação da tarefa. Aurelio, se você quiser dar um...
</line>

<line speaker="B">
Um pouco mais de cor aqui para a gente sobre os desafios e os próximos passos. Mas...
</line>

<line speaker="C">
Eu acho que assim, a gente liberou ali junto com a parte de Software Development é a Bafi Robeck, tá?
</line>

<line speaker="C">
E a gente, a parte que eu peguei, ela tá...
</line>

<line speaker="C">
Pronto para a gente começar a fazer alguns testes. A gente tem algum classificador de risco também, de PR também, para dizer se ele pode ser mergido automaticamente sem supervisão humana também. A gente está rodando já faz umas três, quatro semanas e os resultados estão bons.
</line>

<line speaker="C">
Uma vez que a gente destravar isso aí, muito provavelmente a partir de...
</line>

<line speaker="C">
daqui umas duas ou três semanas no máximo, né?
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
A escala vai ser ao contrário, não vai ser mais 200 PR por mês, a gente está falando de 200 PR por dia. Valeu.
</line>

<line speaker="C">
Então o volume vai ser bem drástico aí, né? E aí a gente deve começar a atacar.
</line>

<line speaker="C">
principalmente o backlog de problemas de segurança que a gente tem nas aplicações. Então, a gente tenta zerar esses problemas de segurança com o uso do zelador nas próximas semanas também.
</line>

<line speaker="D">
Aurelio, tem uma provocação aqui que às vezes recebo aí da turma, né?
</line>

<line speaker="D">
Que tentou meio que falando aqui de pirando para outro mundo, mas só me ajuda aí. Sobre que a IA nos está ajudando a fazer um monte de tarefas, mais que a validação da tarefa.
</line>

<line speaker="D">
e continuar estando no humano e aí onde está a limitação, na revisão das coisas. Como vocês estão enxergando aqui o...
</line>

<line speaker="D">
Isto não é o selador que eu afinao.
</line>

<line speaker="D">
ele tem trabalho quase que infinito, como se fala, ele pode estar fazendo centenas de entregas por dia mas alguém potencialmente teria que validar ou não, então como pensais sobre isso?
</line>

<line speaker="C">
Então, a gente está rodando já...
</line>

<line speaker="C">
Hum...
</line>

<line speaker="C">
Uma análise em todos os PECs que estão rodando já há umas três semanas aí, Sérgio, e determina qual que é o risco daquele PER, se eu preciso de revisão humana ou se eu posso mandar automaticamente. A gente já tem aí uma assertividade de 80% dos PRs poderiam ter sido feitos em vivo para a produção, sem necessidade de uma...
</line>

<line speaker="C">
de um humano fazendo a aprovação, tá?
</line>

<line speaker="C">
Então assim, uma vez que a gente coloca esse processo no ar, o que vai sobrar? Vai sobrar os 20%, que são situações críticas, que a gente precisa de uma supervisão humana. Então a gente deve reduzir drasticamente a dependência aqui, inclusive o vegetal. Então por mais que a gente aumente a volumetria do zelador, não necessariamente eu preciso de pessoas olhando os pés.
</line>

<line speaker="A">
Sim, aí também começamos testando o Code Rabbit, ...a ferramenta para isso, estamos, agora temos o QI E um pouco o conceito é vamos avançar nesse automatizado de core review.
</line>

<line speaker="A">
Estamos já testando em aplicação STIER 3, as que são menos críticas para testar, rodar, aprender, etc. E conforme o modelo vai maturando, vamos ir migrando para aplicação STIER 2, STIER 1. Temos que ir vendo a que velocidade.
</line>

<line speaker="E">
Eu acho que só conectando com MR anterior esse teste ele já tá acontecendo né o zelador faz parte ali de um fluxo de review automático até junto com o key Então está em andamento o processo, agora é uma questão de escala, como o Aurélio comentou.
</line>

<line speaker="C">
E aí a gente ainda está trabalhando nesse classificador de risco, né?
</line>

<line speaker="C">
Inclusive a gente está para usar a tecnologia da tecnologia de risco, né?
</line>

<line speaker="C">
Tab Safe, né?
</line>

<line speaker="C">
É para a gente ajudar a classificar qual é o risco do PR também. Então, uma vez que a gente coloca esse processo no ar, a gente deve reduzir drasticamente a necessidade de uma supervisão humana.
</line>

<line speaker="F">
Bom, acho que comentário rápido é...
</line>

<line speaker="F">
O bacana desse tipo de...
</line>

<line speaker="F">
de iniciativa olhando do ponto de vista de fundar das descobertas digamos mais commodity né que são essas de dependência desatualizada e coisas que a gente consegue analisar estaticamente é que também libera espaço para o time poder focar em coisas que são mais de regra de negócio que aí tem coisas que dificilmente a gente vai conseguir resolver automaticamente via zelador, que por exemplo depende de uma mudança da API, depende de algo um pouco mais, às vezes envolve outros sistemas juntos.
</line>

<line speaker="F">
que aí a gente vai precisar de foco do time, mas enfim, deixa essas coisas mais comoditivas, até mais baixo nível, sendo resolvidas automaticamente. Então, isso acho que é um belo ganho para a segurança também.
</line>

<line speaker="G">
Perfeito, eu só ia comentar exatamente isso que o Zanon falou, acho que o mato alto a gente consegue pegar com o zelador, aquelas vulnerabilidades mais básicas, mais gritantes aos olhos, a gente já mata ali, né?
</line>

<line speaker="G">
Que é um volume bem expressivo hoje de vulnerabilidades que a gente tem.
</line>

<line speaker="F">
Bom...
</line>

<line speaker="B">
Passando rapidamente pelo tema dos sistemas legados, Sérgio, que você comentou no começo, então a gente tem trazido um acompanhamento aqui. O decréscimo está meio...
</line>

<line speaker="B">
orgânico, vem acontecendo... O arame também pode dar mais clareza.
</line>

<line speaker="B">
mas ele vem acontecendo nos últimos meses em ondas mais leves do que foi no meio do ano, e ele tem uma dependência agora do...
</line>

<line speaker="B">
das evoluções de arquitetura mesmo, para a gente fazer outras grandes tacadas aqui de redução. Porém, o esforço é contínuo, tem ainda coisa que a gente pode trabalhar em paralelo para reduzir. A gente hoje chega...
</line>

<line speaker="B">
393 aplicações ativas contra janeiro de 595. Se você quiser dar um tweet aqui, Aurélio, fica à vontade também.
</line>

<line speaker="C">
É, é...
</line>

<line speaker="C">
Independente da parte de modernização, a gente deve ainda fazer uma boa redução de aplicações com a migração do consignado 100% para a estrutura de service e long para permitir que a gente desligue uma boa parte do ecossistema de benefícios. Isso deve contribuir para a parte de segurança, porque a gente vai reduzir a superfície de ataque.
</line>

<line speaker="C">
E também a gente consegue reduzir, desabilitar alguns modos, inclusive dentro do Dexter, que é uma Uma fonte grande de problemas aí, né?
</line>

<line speaker="C">
como superfície de ataque também, que são direcionadas somente à consignada, ou seja, o que vai sobrar dentro do extra benefício é só antecipo e algumas operações pequenas ainda de cartão de benefícios.
</line>

<line speaker="B">
É, bem lembrado, isso vai numa malta rápida, a gente esse mês entrega...
</line>

<line speaker="B">
Final dos contratos no admin. Então, os contratos consignados agora...
</line>

<line speaker="B">
Vão todos para a service e acaba aquela loucura de evoluir dois sistemas, manter dois sistemas.
</line>

<line speaker="B">
complexos, fazendo features de baixo de um lado e de outro, a gente vai focar só no lugar, que nos vai ajudar muito daqui para frente, além de trazer uma economia de sistemas que estão no ar hoje.
</line>

<line speaker="B">
Entrando mais no custo não personal, Agora, no mês passado, a gente começou a trazer esse indicador de corporate softwares por HC. Então, ali em cima ele está...
</line>

<line speaker="B">
Mostrando para a gente.
</line>

<line speaker="B">
Qual que é a relação, né? Então...
</line>

<line speaker="B">
Como a gente comentou mais cedo na mão, eu falei que...
</line>

<line speaker="B">
É provável que a gente vê esse número crescendo e a gente vai acompanhando para ver qual é a proporção adequada.
</line>

<line speaker="B">
E aí embaixo aqui eu trouxe um estudo provocado na última Monfla, inclusive, para entender um racional de custo por UHC mais global, além da massa salarial.
</line>

<line speaker="B">
que mais a gente gasta com as pessoas na questão de produtividade, inclusive. Então, a gente estratificou aqui em três faixas. A faixa salarial, que é a maior, obviamente.
</line>

<line speaker="B">
A parte dos corporate softwares não, já.
</line>

<line speaker="B">
e a parte das ferramentas diárias. E aqui está basicamente os tokens que a gente usa para fazer o trabalho ali operacional, como também as licenças do Clóide, do Gemini, que a gente roda na máquina.
</line>

<line speaker="B">
Então, o pacote completo em novembro deve fechar na casa dos 22.400.
</line>

<line speaker="B">
tendo essa composição.
</line>

<line speaker="B">
Grande maioria salário, 2 mil de ferramentas não IA e 600 reais de ferramentas com IA ainda muito baixa.
</line>

<line speaker="B">
Então, a gente vai acompanhando.
</line>

<line speaker="D">
Entendo que é o que já é uma personalidade pessoal, isto tem dentro...
</line>

<line speaker="D">
é custo mesmo, é vende pipa direto esse número, mesmo que eles apresentam lá a gente está trazendo para cá E aqui está pegando a empresa inteira ou está pegando só...
</line>

<line speaker="B">
Empresa inteira.
</line>

<line speaker="D">
Até a próxima.
</line>

<line speaker="B">
Por exemplo, o parquê dividido pelo número de HCs dá acredito.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="A">
Então, a gente vai acompanhar, tá? Entendendo essa relação, como é que ela evolui e tomando as ações que estão sendo tomadas.
</line>

<line speaker="A">
6 a 2,0, que é um incremento de 20%, 20 e pico por cento, é um pouco que temos que controlar no próximo ano, como essa renovação é de software, estamos tratando de ter um equilíbrio entre o que precisamos, como não vai funcionar, temos que seguir de perto.
</line>

<line speaker="B">
Perfeito. E isso se conecta bastante com o próximo tema.
</line>

<line speaker="D">
Desculpa, e depois ia falar que às vezes está em mix também, o perfil de pessoa que está saindo é um pouco mais aquela que usa menos software e está em MDO.
</line>

<line speaker="D">
Mas estou super alinhado, acho que...
</line>

<line speaker="D">
O ponto é...
</line>

<line speaker="D">
humano que a gente tem, ou qual é o pacote que tem em volta. Pode ser que seja um pacote de 8 mil reais.
</line>

<line speaker="D">
ou humano daqui a três anos. Mas o que precisamos é gestão desse negócio, mais do que gerir o output unicamente, este 1.600 para 2.000, o que tem por detrás disso, por que está acontecendo, etc.
</line>

<line speaker="B">
Perfeito, e conecta exatamente com o próximo ponto de destaque aqui, que é aquela iniciativa de responsabilização das linhas de custo não personal. Então, no mês passado, com exercício árduo aqui, eu, Núbia, FPN e a controladoria, juntos para tentar desvendar os mistérios das linhas de custo ali, como é que elas estão organizadas, a gente conseguiu separar em grandes grupos. São 16 grandes grupos, uns mais volumosos, outros menos, obviamente, em franquias.
</line>

<line speaker="B">
é o maior, metade do custo, mas agora todas as linhas têm um owner ou vão ter um owner e a gente vai passar a controlar bottom-up e top-down. Então, a gente vai estar fazendo exercício com os owners de já apresentamos as linhas para alguns, vamos apresentar para todos, eles confirmaram o ownership, estão com as ferramentas para governar esse custo. Então, a gente gastou um bom tempo produzindo uma base de dados confiável, trazendo um método de visualização mais adequado que mostra a variação, mostra a tendência, mostra o momento de vencimento do contrato, qual são os contratuais para eles poderem ter as ferramentas necessárias para fazer essa governança bem feita. Então, as provocações, depois desse primeiro momento de confirmação de custo, vão ser, tá bom, como é que a gente olha para esse custo?
</line>

<line speaker="B">
Então, quando a gente partilha a responsabilidade, fica mais fácil do que um time de compras tentando controlar tudo. Então, o Matheus está aqui, o Jeff, o E, tem outros nomes, o Tiago, o Léo Luciano lá em BP, o Maçã Engenharia, várias pessoas vão ter suas bolsões de custo, vão ajudar a gente a olhar para o futuro também, muito no exercício que você pediu, Sérgio, de entender como é que é o próximo forecast do próximo período, para a gente saber o que a gente pode esperar de verdade e não ficar refém das renovações quando elas acontecem e a gente ficar lá reagindo e não planejando.
</line>

<line speaker="B">
Então, acho que é uma iniciativa em curso. Em dezembro, a gente quer ter esse bottom-up, Tchau.
</line>

<line speaker="B">
para trazer aqui, inclusive, para a gente olhar.
</line>

<line speaker="B">
e aí, no ano que vem, é acompanhar a realização dessa previsão, desse planejamento. Eu aposto bastante nessa linha, nessa conduta, porque eu acho que ela traz mais governança para os custos que realmente existe uma pressão e deve cada vez mais subir. A gente precisa só governar bem eles.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="B">
Bom...
</line>

<line speaker="B">
Aí, Cláudio...
</line>

<line speaker="B">
já citei no começo, não vou perder tanto tempo, continua alto e lateral, muito pressionado pela IA, mas não pelo custo da IA, pelo custo que a IA provoca nos dados. Então, ali, já passamos no mês passado aquela questão de pricing, é o grande ofensor aqui ainda do custo, e está tudo bem, a gente está entendendo como é que otimiza isso. Aqui é o rateio. Existe um aumento, podem ver depois com mais calma, mas existe um aumento dentro das BUs, mas não é aumento de consumo, é melhora no sistema de...
</line>

<line speaker="B">
Melhora não, mas...
</line>

<line speaker="B">
maior distribuição dos custos que a gente tem por conta da metodologia que a gente usa. A gente usa a metodologia de divisão de custos de data por query. As queries se proliferaram muito com o uso de A, então, em consequência, a gente distribui mais o custo, coisa que não acontecia antes. Esse é o efeito do nosso método, que não é muito bom. A gente está trabalhando para melhorar ele, para ele ser mais justo e distribuir melhor esse custo.
</line>

<line speaker="B">
Mas é uma proxy interessante para a gente entender. Quem tem mais query, tem mais custo alocado ali. Aí, Thiago, você quer pular e aproveitar o gancho? Quem levantou o nome?
</line>

<line speaker="E">
Foi eu mesmo. Só para falar que esse problema tem data de vencimento, porque de rateio...
</line>

<line speaker="E">
Porque no Databricks a metodologia de roteio é individual por time e tem níveis de granularidade que a gente não consegue ter no Redshift hoje, então isso vai estar muito mais consistente.
</line>

<line speaker="B">
Aproveitem e embalem aqui os slides de Redshift e do Databricks.
</line>

<line speaker="E">
Beleza, posso trazer aqui o contexto, acho que...
</line>

<line speaker="A">
Tem mais de dois minutos, Tiago.
</line>

<line speaker="E">
Bem rápido. Aqui, acho que o Igor até já abordou o principal desafio que a gente tem em custos relacionado ao Redshift, sendo o Service to Price, tem uma série de ações que a gente já tomou, principalmente agora nesse final, então a gente colocou um teto máximo de custo ali, mas além disso, a gente também, junto com o time de DBRE, A gente está mudando a configuração desse ambiente para ele ser um pouco mais eficiente do ponto de vista de custo.
</line>

<line speaker="E">
O pênalti disso é que algumas queries vão demorar um pouco mais de tempo para processar, mas super alinhado com a KM aqui em relação a isso. E aí em novembro a gente começa a ver um efeito positivo aqui, tanto de algumas dessas ações, mas também ações que a gente tomou devido ao incidente que a gente estava no ambiente analítico, de colocar algumas limitações no ambiente para as pessoas pararem de fazer tantas consultas com uma recência tão alta quanto estava acontecendo, a gente trabalhou também algumas otimizações ali para desafogar um pouco do ambiente.
</line>

<line speaker="E">
Então, acho que em um minuto, esses são os principais pontos que justificam a queda de 90%.
</line>

<line speaker="E">
E aqui em Databricks, a gente permanece com...
</line>

<line speaker="E">
Com o nosso cronograma original, que a gente discutiu, inclusive, no in-person, em meados de janeiro, para o final de janeiro, a gente inicia, de fato, as ondas de migração com as áreas de negócio. Nesse momento, agora, a gente já tem a infraestrutura criada do ponto de vista de AWS. A gente está trabalhando nas configurações e infraestruturas específicas do AWS, dentro dessas contas e nas criações de agentes que vão trabalhar no processo de migração.
</line>

<line speaker="E">
E também nas modelagens dos dados de alguns dados que vão estar disponíveis dentro da Brics, tá? Então, aqui, sem muita novidade do que a gente já discutiu recentemente.
</line>

<line speaker="B">
Aqui a gente chega no final e depois tem um slide só para detalhar as iniciativas de foundation que a gente cumpre o objetivo do ano que a gente tinha se proposto e agora a gente vai repensar com o Jeff aqui, eu tenho algumas conversas para repensar qual é o próximo ciclo de atuação nossa, onde a gente vai chegar e como a gente vai olhar para isso, mas hoje o principal responsável pelos savings é a plataforma que a gente implementou ali, LevelFork, que monitora VIA nossos sistemas e ajuda a gente a otimizar.
</line>

<line speaker="B">
E aí Mas era esse o conteúdo, se alguém tiver algum ponto de observação, senão a gente fecha aqui.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="D">
que revolucionou aquele anúncio Reimbombante, de uma queda de 90% nos custos de AI, fundacionais e tal. Estou esperando alguma notícia desse jeito. E de vocês para a preparação de 2020.
</line>

<line speaker="D">
27\.
</line>

<line speaker="D">
KPO 2.0. Abraço. Legal, valeu, gente. Valeu, pessoal.
</line>

<line speaker="F">
Obrigada.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>