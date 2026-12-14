Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c as of 2026-11-05T15:24:29.991Z:
<page url="https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Aurelio / Jonattas <b><date start=\"2026-11-05\" start-time=\"11:45\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-05T15:15:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-05T14:45:00.000Z","url":"https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c">
Aurelio / Jonattas <b><date start="2026-11-05" start-time="11:45" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Construir topologia/visão arquitetural da área de pós-originação [^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b8042b3dbf5f5b8a5cfb1]
- [ ] Enviar materiais (PPTs, documentação) sobre pós-originação para Jonattas ir absorvendo gradualmente [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80f7892ae71eed441472]
- [ ] Passar pente fino na infra legada (Minuto): revisitar Kong, repositórios, PEFs, aplicações intermediárias e liberações de porta após migração chegar a 100% [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80739eddd7dc0eca82a9][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80768365fb684ff92a79]
- [ ] Levantar ferramentas hospedadas na infra legada (Grafana, Octopus etc.) e verificar pagamentos vinculados — cancelar contratos desnecessários [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80bba128e2dab69308a0][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8039acc3e70e1cca0f03]
- [ ] Adicionar cache de 48h na consulta de CEP para reduzir consumo repetido [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8057a5aff2e797848dae][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80e2b1a1ff8a569bae0e]
- [ ] Gerar relatório de custos por aplicação via Datadog/Cloud (conectar MCP ao Backstage para inferir valores) [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80869263f32a45240172]
- [ ] Integrar times do OpsGenie (Jira/Gilek) com times do GitHub via Backstage, replicando para Datadog, grupos de e-mail e Slack [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80ceb786e834fa3f79d0][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80628f39eb766231587b]
- [ ] Implementar sistema de alertas/monitoramento de anomalias para a área de pós-originação (pagamentos fora do horário comercial) [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80dba2d2ef6ec040f3c4][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8068a0a2ede4c9f85c5d]
- [ ] Planejar migração do serviço de Servicing de Ruby/Rails para Kotlin, separando responsabilidades [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8084beb2e88a5f3d2acb]

---

### Progresso

<b>Migração legado → nova estrutura (Exis)</b>

- Migração de dados transacionais do legado já em andamento com apoio da Compass [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8016abfefd89115ae0db]
- Compass alimentará a nova estrutura via API (sem acesso direto ao banco) [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80ca8485ffcac2df0d5d]
- Prazo: renovações de janeiro já 100% na nova estrutura; migração completa do legado até final de dezembro [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b801db262ccd87d61cb44]
- Meta de escalar para 100% foi revisada: plano atual é subir para 50% primeiro e observar no Q1 antes de ir a 100% [^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b807e8810c2502d3ba581][^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b804d8ec8c81edfbc3a3d]
- Regra de avaliação mudou de <b>feature</b> para <b>taxa de conversão</b>, tornando a comparação com o produto de 12 anos injusta [^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b80978fbcf755a9ea24a7][^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b809c9473f29e607b973d]

<b>Banco de dados / custo</b>

- Redução significativa de custo: o banco de dados (incluindo BI e rotinas) custava \~\$25 mil/mês, representando \~35–40% do valor total [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b804cb724d808eced4a6b][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80e3a9c2c98884ba39b0]

<b>On-call / observabilidade</b>

- OpsGenie configurado com regras de escalonamento, rotação de plantão e integração com Jira e Datadog [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b801d94a3f82e9a110e8b][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80e29083e14499f81ad4]
- Sistema já evitou incidentes; HDI com SLO baixo monitorado e notificado esta semana [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80208dbde1790e9c7bad][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8078b2a3d0ce569ce71d]
- Restrição trabalhista: RH confirmou que não é permitido ligar para funcionários no fim de semana sem contrato de cargo de confiança [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80329e00d531816453d5]

<b>GitHub / Backstage</b>

- Na segunda-feira, quem não estiver mapeado corretamente nos squads no Backstage perderá acesso aos repositórios [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80d08f10ebfa15bdf3dd]
- Gestão de times no GitHub será centralizada via Backstage, eliminando times duplicados/desatualizados [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80e4aae9fffae2cdb4d9]
- Acidente prévio: acesso de todos foi removido acidentalmente por um DR executado sem revisão [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8025ba2dfa67d540ac79][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80929776db82ed780510]

<b>Pós-originação (contexto para onboarding de Jonattas)</b>

- Área nunca foi examinada a fundo; fluxos de banking têm falhas de segurança e problemas de processo [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8055ad84fe8005043309]
- Gestão de cartão feita por parceiros (Orbital e Fomelo); não há controle direto de crédito/débito [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8055ad84fe8005043309]
- Sessão de contratos com fundos era feita por troca de arquivos por e-mail/SFTP até duas semanas atrás; agora migrada para API [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80eaa3f0c63ffb8894bd]
- Falha de um único contrato cancelava sessões inteiras de R\$5M+, impactando o caixa da SCD [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8079bb10f9f7e75600eb][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8008a96df98e30a9c0b4]
- Servicing (Ruby/Rails, \~7–8 anos): monolito especializado em cobrança/billing com problemas de performance em batch noturno [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b800292e2d6b87655a70a][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b803ebfa4e9d43f700d93][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8043ad8ad71f10e75374]
- Engie Bank (licença nível 5, equivalente a Itaú/Caixa) faz parte do grupo, mas opera de forma totalmente independente — potencial alternativa à SCD no futuro [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8093a9d7de74b863e91a][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8047846edde09e415a64]

---

### Bloqueios

- <b>Conversão vs. feature</b>: meta mudou no meio do jogo para taxa de conversão, mas o produto novo (self-service) não é comparável ao produto legado de 12 anos [^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b809c9473f29e607b973d]
- <b>Visibilidade de custos</b>: não há visão consolidada do que é pago em ferramentas (além de AWS); acesso ao setor de compras é limitado [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8039acc3e70e1cca0f03][^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80fba444c8f51b258043]
- <b>Documentação de arquitetura de pós-originação inexistente</b>: repositório de Architecture Visualization não tem nada sobre o tema; será necessário construir do zero [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8015bc03d62f64d9b528][^https://app.notion.com/p/40fed3be185b80888d68e7c800924bc2#40fed3be185b8042b3dbf5f5b8a5cfb1]
- <b>Skill em Ruby/Sidekiq</b>: falta de expertise interna para otimizar o Servicing, gerando degradação de performance [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b8084beb2e88a5f3d2acb]
- <b>On-call em fins de semana</b>: restrição legal impede ligações obrigatórias fora do horário comercial [^https://app.notion.com/p/40fed3be185b81318b3ce2b5a87af69c#40fed3be185b80329e00d531816453d5]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
Fala aí, tudo bom? Beleza. E aí, menos o Baculdar Zé Hernandes? Oi? Menos o Baculdar? Menos um baita bunk de dados, né? Quanto que tava custando o banco de dados? Quanto? 50 mil por mês? Não, mas eu acho que só a parte de BI e Alimentar é mais ou menos uns 40%, 35% do nosso valor.

Estava em torno de uns 25 mil doletas, mais ou menos.

Ah, é? É. Um bar bem alto? É. Com todas as rotinas e tudo mais que tinha, além do banco, ele custava tudo isso.

Tá indo, tá indo. Agora só falta matar o resto. Vamos ver se o pessoal deixa a gente escalar logo para 5% E aí já mata, não falta mais. Até em 5 ainda né? O pessoal mudou a regra do jogo do meio tempo. Oi? Tá preso naquele percentual de conversão? Sim, é. Mudaram a regra do jogo, mas tudo bem, né?

Porque era feature, né? E como mudaram agora para conversão, só que o produto não é o mesmo, né? Então não tem como você comparar um produto novo com um produto de 12 anos atrás, né? A comparação é injusta, principalmente se a gente nasce self-service, mas aí tudo bem, né? Vamos ver se a gente estamos chegando lá.

É, vamos ver se a gente chega lá. Alteramos a regra do jogo no meio do jogo. É, só que vai ser uma subida de foguete, né? A gente já tá em novembro, lembra do meio? Ainda não, né? Mas tá começando novembro, vai ser uma subida de foguete se a gente conseguir fazer a subida até final de novembro.

Cara, a gente não precisa subir nem auto-hacking, nem seguro para 100% da fundação. Cara, não tem nada dizendo que a gente tem que fazer isso. Se eu subir para 50% só... G é suficiente, sabe? Significa que eu sair do 50% a 100% é uma questão de observação, ou seja, não preciso pular de 5% para 100% até o final do ano. Cara, eu posso subir até 50%. Se eu pulei para 50%, significa que a esteira está fazendo tudo o que eu não deveria estar fazendo.

E eu pular de 50 para 100 é uma questão só de a gente, cara, deixa só eu observar aqui um pouco mais no Q1, talvez em janeiro, para ir subindo gradativamente aos poucos da semana para ver se a aplicação suporta, se não vai dar mais algum problema, coisas assim.

Então assim, não necessariamente precisa subir para sempre uma vez só, né? É, não, uma vez só não, a gente vai observar, mas o meu plano era subir até dezembro, finalizar dezembro com 100%, né? Era o plano lá do ano passado. Vamos ver até onde a gente consegue. Enfim, a gente adicionou um monte de features no meio do caminho, o que impactou um pouquinho o meu plano ali para...

Deixar um pouco mais madura a parte de observabilidade de Dora Matrix também. Hoje tá funcionando, tá ok, tá legal, mas acho que tá aquém. Dora Matrix não temos, na verdade, mas tá na minha ideia a gente deixar isso no jeito A gente tava querendo fazer um negócio de Dora Matrix e...

é global não sei como tá se quiser contar comigo para isso aí se eu já implementei outros lugares Inclusive com o ferramental Aqui não tem, eu já cobrei isso quando eu cheguei e também não tinha Aí eu vi que aquela velha coisa, quando eu cheguei aqui eu perguntei o que tinha e tudo mais Eu vi que não tinha, eu vi que o buraco era mais embaixo Aí a gente tá resumindo o básico aqui em seguros

Mas Dogmatics é uma coisa que realmente é muito legal. Uma coisa que a gente implementou aqui que eu quero deixar um pouco mais maduro é a questão do on-call. Então, o One Call só não tá funcionando muito, quer dizer, não tá funcionando muito bem não. Só tá gargalando em meio final de semana, mas tudo bem, né?

Eu conversei com o Maçã e com a galera que faz a contratação e tudo mais, né, de people ali, falou que não dá pra... ligar no celular das pessoas no final de semana, não pode. A gente não tem contrato de, com o pessoal ali de, como é que é o nome, de cargo de confiança.

Mas tá funcionando, tá legal, cara. A gente configurou tudo ali pelo Ops Genie, fez regras de escalonamento... Eu acho que aqui ninguém usa, na verdade, eu acho que eu perguntei isso aqui já para algumas pessoas e ninguém usa isso, tá? Mas eu coloquei aqui regra de escalonamento, tipo de problema, liga até para o maçã.

se ninguém atender e... ah, tá, o celular tá pra você também, se você tiver o celular cadastrado, um dia pode te ligar ele tá pra onde? tá onde isso? O Ops Genie. Ah, pelo Ops Genie? Mas é o Ops Genie que a gente tinha desligado já, não tinha? É, que o Ops Genie é a mesma coisa que o Giga, né? Ele englobou, né? Mas é o Giga Ops lá. Então é, mas eu achei que a gente tinha...

tinha abandonado esse negócio porque não tem mais ninguém usando isso não, só vocês aí é só eu, como eu falei, ninguém usa isso aqui, mas ele funciona assim, é que aqui não aparece né pra mim aparecia só no celular International Caller, ele não aparecia o nome eu lembro que eu tinha essa capa ligando pra mim o tempo todo foi um fallback pra muita coisa

É, então, eu configurei aqui e funciona, liga pro pessoal, ele dá um toque, ele alerta pro canal, se ninguém dá o acknowledge e ele não resolver, ele liga, né? de vez em quando pinga aqui, é que a gente foi, ainda bem né, a gente foi maturando os negócios aí não acontece mais né, ou quando tiver se ligando toda hora né, mas é uma coisa que tá ok

E a gente está rotacionando entre o time, quem fica olhando para isso, mas eu queria dar uma aprimorada nesse negócio, eu ainda acho que a gente está muito reativa à questão de incidência. Eu tô falando toda essa papagaiada aí porque provavelmente no que vem eu já vou ver essa parte de lua exacérpice, né? Então eu queria deixar já a parte de seguros o mais acertado possível.

Não em termos de entrega, mas em termos de a galera conseguir acompanhar os problemas e principalmente estar conseguindo melhorar o processo que tem. Espero conseguir fazer isso até o final do ano. Hoje estou dedicadamente, não fazendo trampo só de Priest, estou fazendo trampo de Dev também para acelerar algumas entregas, mas faz parte do jogo, tá tudo bem.

Ah, não, mas aí tá tudo bem, né? Bota a IA pra resolver algumas coisas de dev... Sim, né? É o que eu tô fazendo. Bota a IA pra resolver algumas coisas de dev e vai ter aquela sua vida com algumas coisas. É, então, é isso que eu tô fazendo, tô ajudando em definição, vendo a parte de renovação, mas acho que vai ser só esse mês mesmo, quer dizer, foi meio de outubro até o final de novembro, terminar toda a parte de renovação que é o...

A última coisa para edificar 100% no Exis, já tive uma conversa também com a Nalu sobre a questão de lua e tudo mais. Vai ser divertido, vai ser legal, como eu já trabalhei com a parte de banco, crédito, quer dizer, naveguei em todas as partes ali de um banco, de uma fintech, vai ser divertido.

rever esse tema. É cara, essa área toda de pós-ordinação, ela é o mato alto.

fudido, a gente nunca olhou pra isso a fundo, tanto que aí a ideia é o Edu, né, vai olhar um pouco pra parte aqui de oriscação, né. E aí também sobra um pouco mais de tempo pra acompanhar essa parte de pós-originação Também devo dar uma mergulhada aí junto contigo nessa parte de pós Porque, cara, tem tanta coisa na originação ali, cargada, que sempre ficou por último essa parte de pós-originação Dá exemplos de coisas que eu posso me assustar

Ah, cara, eu acho que a parte de bank é bem zoada, pra você ter uma ideia, nossos fluxos são zoados pra caramba, tem várias falhas de segurança e problema de processo que permite fazer transferência de pagamentos. Pelo menos a gente não faz controle de crédito e débito, né? Eu pensei que a gente fazia, mas não faz, com arquivos diretamente das corredoras de cartão. Isso, não. A gente tem duas empresas, que é a Orbital Abismo, para a parte do benefício, e a Fomelo, para fazer toda a gestão do cartão ali.

Então, teoricamente, a gente não precisa lidar com nada de corbancário, né? diretamente, né? Por enquanto ainda não. Não sei se a gente vai querer, tá? Eu tô na dúvida se o quanto que a gente deve avançar com a S&D também, tá? Porque agora a gente também é dono da Engie Bank. Faz parte do grupo.

A SCD, cara, é um produto duplicado e inferior, sabe? E a Indiebank é um banco regulado e eu poderia estar originando, fazendo transferência, fazendo toda essa parte pela Indiebank e não pela SCD, sabe? Então, seria até mais fácil, porque aí sim eu tenho uma estrutura 100% independente, com o seu processo de auditoria, todos os esquemas, e eu sou apenas o consumidor, né?

Fintech, é um maranhado de informação que a gente não sabe nem onde começa e não termina, às vezes. Mas o do Engie Bank, eles continuam com a operação deles lá, né? Não vai rolar uma fusão de empresa. Faz parte do mesmo grupo, mas eles seguem totalmente independente, porque eles têm uma licença bancária nível 5.

Entendi. Que é a mesma, por exemplo, de um Itaú, de uma caixa, tudo mais, né? Sim. Eles... é acima de conta pagamento. que a maioria das fintechs são, né? Eles têm conta corrente, eles recebem transferências e tudo mais, né? Eles têm clientes, né? Uhum.

Ficou legal e tá, hoje o time lá ele é grandinho, pelo que a Nalu comentou. Três equipes, eu acho, trabalhando com isso. É, tem três equipes, mas são poucas pessoas, tá? É... Mas eu não sei como é que vai ficar a estrutura para o ano que vem, com a divisão do Catedral, mas o time de projetos, o time de plataforma, então deve dar uma reduzida, eu acho, ainda no próximo ano.

Mas assim, é uma parte que ainda, a outra parte que está bastante mato alto ali é toda a parte de cobrança, de cobrança de contrato, né? Depois é automatizado, tá? Nosso sistema não é ruim, tá? Quer dizer, mais da parte de integração com fundos, né, sessão, comunicação, baixa de parcela, não sei nem, ainda é meio precário, a gente tá dando uma modernizada agora.

Pela primeira vez a gente tá fazendo sessão via IPA, sabe? Entendi. Como era antes? Arquivo mesmo? Até antes... Até duas semanas atrás, a gente só fazia sessão por troca de arquivos que návega. Ou seja, mandava no... pegava lá, virava um loja de arquivos que návega, mandava por e-mail, via CTP, e aí ele validava, devolvia os erros ali pra gente, ficava nessa troca, vai e volta de troca de arquivos aí, né.

E aí, tinha uma sessão de, sei lá, 5 milhões, e aí o único contrato lá dentro tá com uma divergência e toda a sessão é cancelada. Olha que fantástico. É isso mesmo. E gera um problema fodido ali no caixa da SCD, né? Porque, eu não sei o quanto que você tá por dentro, mas é...

Tipo, a gente faz originação de consignado e alto, né, com caixa da SED, ou seja, a gente tem uma conta bancária com o dinheiro ali, sabe, e a gente faz o pagamento, e assim, só que a gente não tem dinheiro infinito ali. Então a gente paga o cliente, faz a transferência, e no dia seguinte a gente precisa vender esse contrato para o fundo, aí o fundo pega, devolve e reabastece o caixa da CD, ou seja, ele fica girando.

E precisa ter um salário saudável ali, ou seja, se eu não consigo fazer a sessão, eu não consigo ter caixa no fundo da ECD para fazer o pagamento dos contratos. Então, é um negócio bem crítico ali de rotação de dinheiro, né?

Boa. Lá é tudo o que? Kotlin já, ou não? Tá mais antigo ainda. É... Não, tá tudo Kotlin, exceto uma única aplicação, que ela tá em Ruby. Que é o servicing, que eu diria que hoje é uma das principais ferramentas ainda da parte de banking, que toda a parte de billing, de cobrança, baixa de parcelas, gestão de contrato, está tudo dentro desse serviço, é como se fosse um grande monolito.

Só que como se fosse um grande monolítico, mas a diferença é que ele é um monolítico especializado, especializado em pobreza, não é um monolítico especializado em muita coisa ao mesmo tempo. Sim, entendi. E não é por conta de performance nem nada, né? Não, porque em HUB versus Kotlin eu acho que não vai ter isso. Ah, não, cara. Ele tá em HUB porque... Ele tá em Rails ainda, tá?

Pelo menos sabe o Raze Ele tá em Raze, cara Porque ele foi criado há 7 ou 8 anos atrás Quando a gente nem falava em Kotlin Dentro da Credits Nessa época só existia o Core, para você ter uma ideia, só existia o Core e o Hermes. E aí, vamos criar em Rails, já que o Core é feito em Ruby, vamos manter em Ruby. Então ele se manteve desde essa época. O nome dele está lá há algum tempo e ele tem problema de performance.

Roda um processo em todas as parcelas que existem no contrato, em todos os contratos para fazer o cálculo do saldo do devedor, do valor presente, qual que é o valor presente daquele... Ele traz a dívida de valor presente, tá. O valor presente, ou seja, porque calcular isso aí toda hora é um saco.

Então, 2 da noite, a gente roda isso aí em batch e atualiza essa informação aí. E isso gera muito problema de performance pra gente, que tá em RUP, né? Tem mais QS no meio do processo, né? Mas a gente usa o Phobos lá, que é do RUP, cara, que é sidekick, na verdade, também.

Que é horrível. Suporta, ele suporta. A questão é que a gente não tem skill aqui pra ultimizar, então tá ficando uma merda lá. Então assim, a nossa opção é matar essa aplicação em Ruby e transformar isso em Kotlin, tá? E até separar alguma responsabilidade dentro dela ali, porque ela tem muita coisa que poderia...

Tá tudo dentro de cobrança, mas poderia estar em serviços separados. Justo, justo. Entendi. Tem algum tipo de topologia como dessa parte de pós-originação? Não, eu vou começar a construir alguma coisa de visão de como tá hoje na semana que vem. Que eu vou começar a me aprofundar na hora que eu conseguir me livrar um pouco aqui. Semana que vem não, né? Semana que vem tem impresso, né? Não dá pra fazer nada.

É... Na próxima. Verdade. Tá, entendi. Tem algo que é importante se compartilhar por já ir absorvendo, embora ainda tenha uns dois meses mais para eu ir amadurecendo na cabeça? É... cara, deixa eu ver, cara, se...

Se o repositório da Architecture Visualization tem alguma coisa.

Pensa que o pessoal acalajou alguma coisa na frente desse sente.

Não, pior que não tem nada.

Não, cara, eu vou ter que me aprofundar assim, cara. Não, tranquilo, tranquilo. Temos tempo ainda. É bem matoto esse negócio. Uhum. Não, a gente tem tempo ainda. É mais pra começar a absorver um pouquinho mais. da parte de Bing e outras aplicações do contexto de pós, né, que não eram mais usadas, mas estavam lá rodando ainda em si. Então, eu tô tentando dar uma esfogada ali pra começar a... É, eu vi. Sim. É, de seguro eu fico tranquilo. Quando a gente for matar as coisas, eu ainda não passei a faca, ainda a gente tá rodando, principalmente do legado.

E eu tenho definido muito isso naquelas, enfim, nos fóruns que a gente só vai matar isso quando tiver já a população do 100% porque os servidores não dá pra ficar redimensionando por ser tudo EC2 ali. Não, não vale prazer, não é um benefício nesse momento. Não. É, cara, o benefício de você diminuir a máquina e colocar um DEV ali pra fazer isso e...

e a suportar alguns problemas, ele é mínimo. É fácil, deixa quieto rolando, espera reduzir de antivé para 100% e aí sim a gente... derruba as máquinas que estão ali, dá um terminate nelas, dá um stop nelas primeiro para segurar e já começa a validar principalmente essa comunicação que tinha entre o legado e acreditas e vê o que está sobrando do outro lado, tem muita conexão de perto ainda.

Depois que a gente finalizar aí a migração e for derrubar a linha, teoricamente a gente não precisa mais nada da conta da PLS da Minuto. Não. Nada, não teve nenhuma dependência, né?

Não, não tem. Não vai, não terá. Não terá nenhuma dependência. Hoje existe comunicação entre eles, enfim, tem o instrumento de load balance que é autêntico, tem coisas cadastradas no nosso Congue aqui pra liberar, isso aí eu vou passar faca em tudo. Mas, mais ou menos, uma semana ali de pente fino. Tem que revisitar o Congue, tem que revisitar aplicações também que foram criadas só para fazer esse intermédio.

Então... Eu criei algumas aí Depositórios também Depositórios também Depositórios também Depositórios também Alguns PEFs que estão liberados também que não precisa, né? Algumas votas, enfim... Vai ser uma semana de frente fino, provavelmente, isso aí. E aí a gente vai realmente... Não vai precisar de nada que vai ter do outro lado e vai continuar funcionando da forma que tá aqui.

E matando tudo o que existia de penduritário para fazer comunicação, porque na época eu não sei porquê, não sei o que foi o impeditivo, não teve vínculo entre as duas contas. Então teve que fazer essa... Essa questão de aula... Havia uma razão pra isso. É, eu nem disse isso. A razão era que... Cara, o ambiente da Minuto era tão inseguro, mas tão legal.

seguro em termos de desatualização, de configuração, de tudo, que a gente falou que a gente não vai criar uma conexão entre as duas da AWS para se comunicarem, porque se a gente faz isso aí É, a pessoa entra pela minuto e invade a credite. Sim, e aceita os dinheiros. Então a gente reduziu essa superfície de ataque por causa dessa comunicação. Por isso que a gente tem algumas comunicações pontuais, né, com essa giganteta via Kong, né, porque aí é pontualmente nas aplicações, né, a pessoa não...

se ela entra na conta da minuto, ela não tem acesso à AWS da Fintech, né. Não, imaginei, mas enfim, mas o fato de não ter isso criou esse sistema enduritário, isso que eu quis dizer. Aí vai precisar matar as aplicações de enduritários e as liberações de portas também que estão no meio do caminho, os barras de risco da vida aí pra acessar tudo, então vai ter que dar uma cortada dessa parada também.

Enfim, tem várias coisas, tipo, tem coisas que estão... Eu acho que as aplicações são pagas, que a gente faz também, então... O Octopus, por exemplo, eu sei que tá hospedado na máquina. Aí tem óculos, tem grafana também, eu vou ter que olhar pra ver se a gente paga isso, eu acho que não paga. Cara, deve ter, não sei, Zendesk, Zendesk não, Zembia também pra enviar SMS, não sei se a gente curtou. Eu acho que e-mail a gente matou, o MailChimp que, MailChimp não, era o...

era cara era outra eu acho que era amiga não acho eu vou conhecer não lembro agora e teve algum dia em que a gente tinha que a gente matou que era o pancho Mas enfim, eu tenho uma lista de aplicações aqui que depois eu vou ter que passar o pente fino para saber se estão hospedadas do nosso lado, algumas eu sei que estão, como o Carafana e o Óculos que eu comentei.

E para ver se não tem nenhum tipo de pagamento vinculado, nenhum tipo de conta. Então vou ter que deletar essas contas e, se tiver algum tipo de pagamento, cortar também. Como a gente não tem acesso à parte de compras, é bem complicado ter acesso a isso, então eu não sei ainda de fato...

o que a gente paga e o que não paga, que essa é uma pergunta minha também e não acreditas, né? Então a gente precisa saber não em termos de AWS, mas em termos de ferramental também, o que a gente consome e não consome, que eu sei que isso tá bem imaturo ainda.

Ah não, isso vai para o Maceió aprovar o pagamento, não é pago aleatoriamente, então teoricamente, mesmo que a gente não faça nada, em algum momento chega a fatura e a gente chega no Maceió para aprovar. Sim, o problema é que a gente impede alguns tipos de melhoria de otimização de custo, né? Por exemplo, a questão de ter uma consulta de CEP, por exemplo.

E se busca CEP, a gente não sabe o quanto a gente consome e o quanto outros times consomem. O 5CEP, né? É. E a gente poderia, por exemplo, tacar uma camada de cash e... CEP é um negócio que não muda, é um negócio simples. Poderia... Resumir absurdamente o consumo. Coloca um cache ali de, sei lá, 48 horas. Já é o suficiente, porque consulta várias vezes no mesmo dia.

Exatamente, e principalmente no nosso cenário, porque no nosso cenário a pessoa quer trocar o veículo e ela pesquisa 30 veículos diferentes. saber o preço do seguro antes de poder comprar alguma coisa. Então eu tenho certeza que o nosso CEP é buscado indefinidamente várias vezes pelo mesmo leach.

Isso a gente economiza na questão da consulta também, entre outros exemplos também, né, mas essa gestão do curso seria interessante. E eu preciso também fazer a parte do compartilhamento do curso da infantil infranova. Realmente eu vou fazer tudo... Ah, cara, se fosse você, eu nem gastava esforço.

Nem gastava, você acha que nem vale a pena? Você pode trazer um montante ali, tipo, em termos de dimensão, sabe? mas, tipo, apenas para ter uma ordem de grandeza, mas eu não me atropelharia tanto com detalhes nisso aí não, tá? Porque... É, eu queria ver principalmente na nova, né? Na que não acredita, a gente não tem essa visão ainda, pela verdade. Tá guiado, mas não tem essa...

perspectiva do custo né? É, você pode pegar via Netadog, tá? Você pode pegar todas as aplicações e gerar um relatório lá, né? Você pode fazer isso pelo próprio... O próprio Cloud faz isso pra você, tá? Uhum. Manda ele conectar o MCP lá, passa a lista de aplicação, ou nem precisa ele passar a lista de aplicação, pede pra ele consultar no backstage.

Ele infere o valor pra você de tudo. Justo. Vou tentar. Eu vi que a gente só dava taggeando, mas enfim, vai ser o finalzinho ali de novembro pra dezembro que eu vou atuar pra conseguir passar a régua e garantir que a gente pode desligar depois a infra.

Tem que ter um de janeiro, pelo menos, né? Quer dizer, pelo menos na última semana de janeiro. Espero que até lá a gente já consiga escalar, porque feature não vai ter mais pra subir. Se não bater a conversão, ferrou. Aí volta pra prancheta. Não, cara, eu acho difícil, cara, pra ter... Viu o que tá faltando, né? Não, cara, vocês ainda compraram balena com laranja, como você disse, sabe? É a mesma coisa, a nós, experiential suecte ali, né?

Sim. É, eu comprei só uma compra, porque assim, na prática, todas as features de claridade, elas vão ser entregues agora no final do mês. De restante, não vai ter mais nada, né? Inclusive, eu tô acompanhando a migração, que a gente já tá fazendo os dados transacionais do legado para a estrutura nova também, tá? Então, já tá rolando, a Compass já tá ajudando a gente aqui, coloquei eles na B, tô dando...

Estou chorando junto com eles para entender como está o banco de dados lá, taçar as coisas e alimentar a gente via API, eles não vão ter acesso direto a banco. Não sei se chegou a comentar, mas eles não vão ter acessar a banca, quem não acredita. Isso tudo via API mesmo e melhor, mas fica seguro, tá tudo certo. Legal, ótimo.

Eles deram o prazo de quando terminar? Sim, está para o final de dezembro terminar tudo. Final de novembro agora, terminar os contratos atuais para a gente fazer já a renovação. Então, a renovação de janeiro já vai ser feita 100% na estrutura nova. Só que migrar todo o legado e todo o restante de outras coisas ali vai ser ao final de dezembro. Enfim, há uns dois meses e meio de projeto. O pessoal colocou...

Três deves ali pra atuar. Achou. Aproveito. É, tá ok assim.

É isso, pô, se tiver alguma coisa aí de... da parte de pós-originação, manda aí. Alô, também ia tentar achar algum PPT, alguma coisa. Já manda, mesmo sendo antecedente. Eu vejo umas três, quatro vezes, uma semana sim, uma semana não, e o negócio vai criando sinapse na cabeça, do que eu chegar em janeiro e já ter que atender tudo de uma vez e vou estar tudo perdido. Não, tranquilo. Eu vou começar a fazer algumas coisas e já vou te mandando.

Então é isso, Beto, tá? Deixou.

Fechou então. Beleza, o restante tudo mais? Tudo tranquilo? Tá tudo certo. Tô tentando não causar acidente novamente aí. Oi? Você está tentando fazer com que o meu cloud não cause incidente? Muito bom! Há duas, três semanas atrás eu tirei o acesso de todo mundo no GitHub.

Eu recebi o e-mail, eu te mandei no privado, falei caramba, removeu tudo. Removi tudo. Aí o Claudinho foi lá, olhou, ah não, é uma DR sobre normalização e sincronização de hit rap. Vou executar então. Aí começou. Faz parte, acontece. Tem acesso ao meu talk e o cara fala e fez muita coisa.

É o bom que foi o treinamento, olha só, pensa nisso. Porque vai rolar esse negócio de verdade agora na segunda-feira. Na segunda-feira a galera vai perder acesso de verdade. Quem não está mapeado corretamente nos quads que pertence, ou a aplicação, vai realmente perder o acesso.

que está no repositório. E aí, os usuários, que são alunos da aplicação, eles são governados via via backstage, acho que tudo é de arquivia. Então, meio que a gente vai tirar o acesso de todo mundo da parte de gerenciar times no GitHub, né? Sim. Porque meio que é uma bagunça, né? Cada vez que entra uma pessoa diferente, uma liderança nova, cria um time diferente, cria um time diferente e vai ficando lá.

E vira uma bagunça, né? Sim, já vi algumas bagunças. As pessoas saíram do squad, só que os membros estavam lá dentro do time ainda. Uhum. Eu vi umas bagunças dessas, assim. Sim, cara, parece um negócio muito simples, né? Do tipo, cara, só tá mexendo no coldown, né? Principalmente eu pego a aprovação de pull request, eu uso muito o GitHub, por exemplo.

Pô, fiz um merge, vou fazer um merge numa aplicação, eu vejo lá quem tá lá... Aí eu vou, acesso o Teams, eu falo com a pessoa, a pessoa fala Puta, não tô mais nesse time, ou eu não mexo nessa aplicação Já aconteceu isso umas duas vezes comigo já É, parece negócio simples, cara, mas não é

cara, ele é estruturante, ele é necessário, porque... Sim, justíssimo. Claro, eu não consigo dizer, cara, quais são as aplicações que esse SQUAD é responsável. Cara, eu não sei. E aí eu consigo replicar isso para o Datadog, por exemplo, para fazer alertas, cara, gerou um alerta lá de algum bug em produção 10 horas da noite, quem que eu notifico?

Eu não sei o que é a liderança superior, o que é o Head, o que é o diretor para poder escalar, toda essa parte de escalation que você está fazendo via Opt-in, tudo isso está mapeado agora dentro da estrutura do Backstage, daria para replicar com a Opt-in?

Então, tem que fazer isso no Opt-in também, porque... O que eu fiz, deixa eu te mostrar aqui um minuto, é esse cara aqui, e tinha vários times que eu não taquei a mão, eu criei um só.

Tá vendo o telefone? Não, não tô vendo. Agora sim. A gente vai criar agora os arropos também do Gilek, tá? Então o arropo do Gilek vai ser criado automaticamente com o mesmo do GitHub, né? Sim. Ó, tem nesse Operations aqui, que é igual pro Gene, esse Insurance, mas tinha outros aqui, ó.

Ah, eu nem mexi nesse negócio. Eu queria um geral, parece que não precisa ter um, ou um time ou um só. As subdivisões não interessam. Aí eu criei o módulo aqui de escalation, coloquei as pessoas, ao final de semana ficou só eu. Puta, e eu fiquei justamente no imperso, hein? Que lástima!

Eu vou ter que desligar o celular. Aí você queria um esquema de escalation e 10, 20, 30 minutos. Aí tem um negocinho também que você... Deixa eu ver, não é integrations... Ah, integração, eu fiz com o Gira e com o PapoDataDog também. E tem a paradinha também que você mexe, que é de... Ah, você edita aqui, né? Que é o edit.

E aqui que eu coloquei installation. Posso colocar você. Tá afim de estar aqui também? Não. Se 240 milhões não ligar, liga pro Maçã. Aí basta a pessoa só cadastrar o celular. Eu acho que isso é um mandatório que ninguém tinha, então você cadastra o celular e tá tudo certo. E o calendáriozinho, que você coloca, eu fiz um escalete no prédio de semana e final de semana.

Cara, acho que isso é o suficiente pra saber quem é a pessoa que vai atuar, quem resolve, aí pega diretamente aqui no... É isso, cara. Isso dá pra conferir automaticamente, sabe? Esse aqui ó, ele pega aqui, ele vai criando aqui, pois é, é só você dar o acknology e tá tudo certo. Se não der acknology ele vai lá e dispara o problema, né?

Fiz a galera colocar as descrições certinhas no negócio, é isso. Tão simples quanto isso, mas já salvou a gente de evitar alguns acidentes, ou principalmente com os cotadores nossos, a gente, por exemplo, essa semana a HDI tava dando muito problema, a gente teve que mandar o...

um e-mail lá para a HDI para explicar por que está dando problema do lado deles. O SLO deles está muito baixo. No caso, a gente monitora as requisições deles.

Mas é isso que eu tô falando do Opzini, que é importante também sincronizar a questão do time com esse daí também. Se tiver como sincronizar o time do Oshira com o time do Github, aí fica filé. Não, a gente vai fazer isso aí, tá? A primeira etapa agora é uma securização só com o KitHub, né, e o NC. Aí, em seguida, a gente vai conectar com o Julek, ou seja, para criar uma roupa de time automaticamente. Então, quando, por exemplo, você manda um alerta ali, né, eu consigo dar uma roupa de time, eu sei exatamente quem que é o time-out daquela aplicação.

É mais fácil, né? A gente vai criar o time no Datadog e replicar pra lá, ou seja, os alertas e os donos das aplicações estão devidamente classificados. E aí, vai classificar isso também para o grupo de e-mails também, tá? E aí, o Gira pode ser uma desses ítens também na casa do Optin, né? Nada mais é do que uma replicação adicional, né? Eu edito o local, edito tudo, né? Edito a GitHub, edito a Datalog, edito a Slack, né?

E vai replicar tudo.

Fechou, belezinha. Provavelmente quando a gente for falar de pós-ordinação, a gente implementa algo parecido com isso, porque acho que a coisa que é mais irritante é quando acontece algum problema, incidente e ninguém olha nada. Ou todo mundo olha tudo.

Acho que a gente precisa de ter um responsável. de madrugada. Ou seja, a gente não tem nenhum sistema de alerta, de monitoramento ali para anomalias. Anomalias de pagamento fora do horário comercial. Show. A gente implementa algo legal assim também. Fechou. Valeu. Valeu demais. Tchau, tchau.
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