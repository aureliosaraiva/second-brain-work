Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3d7ed3be185b8179887dda095b3aa5fa as of 2026-09-10T14:02:41.974Z:
<page url="https://app.notion.com/p/3d7ed3be185b8179887dda095b3aa5fa">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b" title="Agentes de IA para KTLO ‣"/>
</ancestor-path>
<properties>
{"title":"Agentes de IA para KTLO"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Liberar modelo da Bedrock para todos os repositórios [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80119eebc82240de9fdb][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80868aa9e2b6c9c457b7]
	- [ ] Resgatar e compartilhar comunicação sobre classificações de Tier feita no canal de tecnologia [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80029ccac11ff7ef5287]
	- [ ] Integrar agente com Semgrep para resolver vulnerabilidades automaticamente [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8028b270c7fd7ebc69e8]
	- [ ] Implementar monitoramento de logs e traces do Datadog para identificar erros em produção [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80a88da7d2be988c75b9]
	- [ ] Igor: alinhar catalogação de eventos do agente no Jira [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80368980d575962db9f2]
	- [ ] Rafa: remover restrição de repositórios e liberar acesso geral [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80868aa9e2b6c9c457b7]
	- [ ] Conectar agente [KTLO.io](http://KTLO.io) com Zelador para delegar correções automaticamente [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80fbac7cfbe56c639dba]
	### Progresso
	**Projeto Zelador - Agente Autônomo** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80179243cabdfc8a7e67][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8038abe3e413ea51da69]
	- **O que é**: Agente autônomo operando 24/7 via GitHub Workflows para resolver trabalho de KTLO não mapeado [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8047b7f5d8b5cff196f7][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80df8d6ae5e8058a4d90]
	- **Escopo atual**: Bugs, segurança, refactoring e cobertura de testes [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80ed91bcf26a712b2732]
	- **Fora do escopo**: Implementação de features [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80bf8a8ae3d837d663a9]
	**Arquitetura e funcionamento** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80529906c86ad70f1e6e]
	- 4 workflows: orquestrador, discovery, refinamento e desenvolvimento [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80798ab3f515075ea3fa][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80968990ed186208d89d][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80409983da3b07a8faec]
	- Gerenciamento 100% via GitHub Issues e Labels [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80b585e6f19f469bca12][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80808dadea7a8a91b656]
	- Budget de \$20 por tarefa [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8086b1f0f1006e178e9e]
	- Limite: máximo 3 PRs abertos por repositório, 1 PR executando por vez [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b806c8d6dd8e63b8b91d7][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8026a9ecfbca8317d09c]
	**Classificação por Tier** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80c4a4a6d43ef9d46bbc]
	- Tier 0-1: Aplicações críticas (ex: Nautler, Kong) - requerem aprovação humana [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80c4a4a6d43ef9d46bbc][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80ef8c20d1560dfa3721]
	- Tier 3+: Impacto reduzido - elegíveis para merge automático [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80d58263e6819856598d][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80dca14adc9ff32b01f3]
	- Mais da metade das aplicações já classificadas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80169081f2fa3d1469f1]
	- Aplicações não classificadas estão bloqueadas para merge automático [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80169081f2fa3d1469f1]
	**Resultados em 1 mês** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80b18ae3f19d177da1de]
	- 224 PRs mergeados [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80b18ae3f19d177da1de]
	- 9 falhas de segurança resolvidas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80b18ae3f19d177da1de]
	- 20 mil linhas de código de testes escritas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80b18ae3f19d177da1de]
	- Uma aplicação subiu de 62% para 96% de cobertura de forma autônoma [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80abbb2dc95b7f677831][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8031900fce993240729a]
	- Capacidade 20x maior que análise manual em 10 repositórios [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8031900fce993240729a]
	**Modelo e custos** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b801abd7bec72000f681c]
	- Padrão: Claude 3 Sonnet (Bedrock) [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b801abd7bec72000f681c]
	- Times têm autonomia para configurar outros modelos (GPT, etc.) [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b801abd7bec72000f681c]
	- Rateio de custos por repositório será implementado nos próximos dias [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8066af78f00c93f0d1b9]
	**Como adotar** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80698fccf61ab454c58a]
	- Instalação automatizada via SimpleAgentWorkflow [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80dfa946fbc98888aca1]
	- Especificar nome do repositório e executar - em 3 horas já tem backlog rodando [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b803c98afca8b4a716ff7][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80dfa946fbc98888aca1]
	- Configuração padrão: execução a cada 6 horas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8087b1f9e35b4376f3d6]
	- Recomendação: começar com repositórios e tarefas simples para entender a dinâmica [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8050b2efd3fbf33bd9b3][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80c882cbcca91b4e1829]
	**Próximos passos** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8028b270c7fd7ebc69e8]
	- Integração com Semgrep para vulnerabilidades [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8028b270c7fd7ebc69e8]
	- Monitoramento de logs do Datadog para correção proativa de erros [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80a88da7d2be988c75b9]
	- Conexão com agentes [KTLO.io](http://KTLO.io) para delegar correções via issues [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80fbac7cfbe56c639dba]
	**Guardas de segurança** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b808baf10cef3109327fa]
	- Não mexe em workflows do GitHub, arquivos de configuração ou segredos [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b808baf10cef3109327fa][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b807aa4b5cd22bb16036b]
	- Respeita caminhos protegidos [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b807aa4b5cd22bb16036b]
	- Não afrouxa gates de qualidade [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80d2b3f7ecb519c9b145][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80849f41d5a826ed826a]
	- Rastreabilidade completa via tags nos commits [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8093ba46f8a3503baf2d]
	**Integração com ferramentas existentes** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80388c78ef5d0062d19d]
	- Request Analyzer aceita GitHub Issues [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80388c78ef5d0062d19d]
	- Rastreabilidade 100% via PR, mesmo sem integração com Jira [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80faaa16c63ef810305f]
	- Agente interage com bots de code review (CodeRabbit) em loop até aprovação [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80369fe8cf10d303cd98]
	### Bloqueios
	**Limitações técnicas** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80728e83d8965e193b57]
	- Sem concorrência de execução (1 PR por vez por repositório) [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8026a9ecfbca8317d09c][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80728e83d8965e193b57]
	- Sem memória entre rodadas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80728e83d8965e193b57]
	- Qualidade dos descobrimentos é proporcional à qualidade do projeto [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80728e83d8965e193b57][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b802881bae2e5fdb9992f]
	**Capacidade de revisão** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80a2ae84d5a8aafd1849]
	- Agente pode gerar muitos PRs (até 3 por dia por repositório) [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80a2ae84d5a8aafd1849]
	- Times precisam ter capacidade de revisar - exemplo: 10 repositórios = 30 PRs/dia [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80a2ae84d5a8aafd1849]
	- Risco de PRs ficarem parados sem revisão [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80c0a032c0159b52f4ee][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8094a3b1e5b1f53e8e8b]
	**Gestão e acompanhamento** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8066a67fd51cc1168c8d]
	- Importante tratar o Zelador como membro do time [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8066a67fd51cc1168c8d][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80cfaf62f0887f49050e]
	- Alguém precisa representá-lo nas dailies para acompanhar pendências [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8066a67fd51cc1168c8d][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8094a3b1e5b1f53e8e8b]
	- Tarefas complexas podem falhar e precisar de intervenção manual [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80d79264c73ed71056b3][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80d193eed7690be7b031]
	**Revisão humana crítica** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8054a2c9f9f5299a2d40]
	- Exemplo: agente tentou remover CPF de logs mas quebraria consumidores [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b8054a2c9f9f5299a2d40][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80be8821c89c5b653782]
	- Revisão humana permanece essencial, especialmente para aplicações críticas [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b802881bae2e5fdb9992f][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b809d92dffd74eb3db0b2]
	**Cobertura de testes** [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80908cd6fc07a34098d2]
	- Segue padrão existente na aplicação (unitário vs integração) [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80908cd6fc07a34098d2][^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80339d62eb07b94b8b99]
	- Não cria infraestrutura de teste do zero [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80908cd6fc07a34098d2]
	- Não valida regras de negócio complexas ou comportamento de usuário [^https://app.notion.com/p/3d7ed3be185b811ba30fd8976c88c61b#3d7ed3be185b80aabef6ead7977edd8b]
<empty-block/>
	<empty-block/>
<empty-block/>
	E aí, Yago?
	Eu vou domingo, mas chego de manhã cedo. Pronto para a reunião.
	Já vou direto.
	Bom dia, professor Nicanor Vargas.
	Eu não vou dar o zoom aqui completamente tá, porque se não eu perco as duas telas aqui e eu não consigo acompanhar vocês também tá?
	Beleza. Então vamos lá. O que é o zelador? O zelador é só um pão de nome, uma película que a gente deu para o agente. É verdade a ideia, até o momento a gente estava só chamando de Meshclub autônomo, mas aí foi encorajado forçadamente a dar o nome para o projeto.
	E aí a gente chamou...
	é e aí a gente deu o nome de zelador tá e assim porque zelador zelador é aquele cara que tá lá no condomínio né é basicamente que fazer e mantendo o condomínio funcionando, né? Ele tá limpando o condomínio, ele tá arrumando a fichadura, ele tá...
	entendendo alguma coisa, ele está meio que, garante ele que tudo funciona ali, tá? O nome do projeto é um codigame só, não é o nome do projeto que eu estou fazendo. de fato, pra de fato o Crenítes e a gente. E o zelador é muito mais porque existe muita oportunidade de a gente promover o zelador ao cargo, além de um simples zelador ali, um dia-a-dia.
	Vamos lá, o que ele faz aqui, só para explicar aqui, eu vou falar um pouquinho sobre o porquê existe. Como funciona, os batimentos, os resultados que ele tem até aqui e basicamente como adotar ele, tá?
	O que o Zella Doce está se propondo a fazer? A ideia é fazer um trabalho hoje que não é registrado. Um trabalho hoje que não é mapeado. Que é bugs, muitas vezes por falta de priorização, por falta de capacity. Ou bugs que às vezes a gente nem identificou ainda.
	alerta de dependência desatualizada, file de segurança, ausência de testes, ou seja, a computadora de testes em algum ponto da aplicação está abaixo, ele meio que serve para mapear esses itens e começar a fazer o processo de organização. Então, o problema acontece muitas vezes, que a gente tem esse backlog, a gente muitas vezes sabe, só que a gente não cataloga isso, não gira nas ferramentas aí, e quando
	priorização, porque as iniciativas de produtos, de negócios, normalmente, elas têm muito mais peso e elas têm hard take muitas vezes. Então, aumentar a cobertura, resolver uma dependência sempre fica para segundo plano. E basicamente isso vai se acumulando. Mês a mês a gente postega um refactor, uma vulnerabilidade, e isso meio que vai se acumulando ao longo do tempo. E basicamente eu tenho uma grande atividade técnica para a gente tratar um futuro que muitas vezes a única solução é reescrever a aplicação.
	É tanta coisa para fazer que aí vem a famosa frase, vamos reescrever a aplicação porque é mais rápido. A ideia é a gente ter esse trabalho contínuo. Então o zelador basicamente saiu dessa ideia.
	O que ele é? Ele é um agente autônomo, a ideia é que ele opere 24 por 7, ele roda dentro dos próprios workload do GitHub, basicamente ele faz a descobrir das próprias atividades, ele cria o refinamento, ele implementa e conduz o PLC até a generalização do projeto.
	Em alguns casos, em alguns projetos, ele faz o próprio merge automaticamente, sendo uma interação humana. Isso só funciona para todos os projetos, depende do tier e da aplicação. E basicamente o escopo dele está focado em Bug, Segurança, Reflection e Cobertura de Testes. Isso nesse momento.
	O que é que ele não é, tá? Hoje ele não foi feito, tá? Para implementar o feature. Então eu não consigo pegar o feature. Crie um botão na tela que exporte o relatório. Ele não foi feito para esse tipo de atividade, ou seja, a atividade do BOV normalmente continua sendo feita pelos provedores, porque ele não está preparado para esse tipo de recurso. Ele tem um escopo um pouco mais limitado, até o Zampin tinha um que roda, é um pouco mais limitado em relação ao...
	que os desenvolvedores têm acesso. Ele não precisa de rodar a máquina de nenhum desenvolvedor, não tem setup local, ele não decide prioridade em órbita econômica. basicamente o time que vai decidir isso, apesar de ele ter uma ordem de prioridade aqui, e assim, na maioria dos casos, ele não vai substituir ainda a aprovação humana, ele vai precisar da aprovação humana do time, principalmente para projetos de T1, 2 e 3.
	O TIA serve para a gente classificar qual que é o nível de criticidade da aplicação. Todas as aplicações, acredita, tem um TIA cadastrado no catálogo. O tier mais de baixo significa que se aquela aplicação cair, ela derruba a empresa inteira. Um exemplo. O Noutrler. O Noutler é uma aplicação de tier 0.
	Porque se ela parar de funcionar, eu derrubo todas as aplicações. O Kong é uma aplicação que reserva também. Se ela cair, eu derrubo praticamente toda a... da empresa. Então, aplicações tier 2, tier 1, persons. Persons, se ele cair, eu não derrubo a empresa inteira, mas eu deixo uma boa parte do ecossistema fora do ar. E aí, assim, a gente vai descendo os níveis, no caso subindo os níveis, para conseguir classificar qual é o nível de importância daquela...
	ou qual é o nível de impacto daquela aplicação. Então, quando a gente está falando aqui de merges automáticos baseados em tier, a gente está falando que aplicações tier 3, que teoricamente têm um impacto reduzido, localizado, a gente consegue fazer com que o agente faça o próprio review e ele faça o próprio merge sem interação humana.
	Por quê? Mesmo se ele quebra alguma coisa, o impacto é reduzido dentro de um escopo muito delimitado da Credits. Tchau.
	O próprio time que classifica, a gente tem um pouco mais da metade das aplicações classificadas, nem todas estão classificadas. Ou seja, toda aplicação que não é classificada está bloqueada para a gerenciativa de autométricos.
	Então o time vai precisar classificar elas, e aí se precisar de classificação TI-0, TI-1, acaba tendo que passar por aprovação de Faltation ou Distinguished para determinar porque aquela aplicação é um TI-0, TI-1, para justificar.
	Eu vou, eu posso depois aqui resgatar a comunicação que foi feita no palco de tecnologia, tá? Sobre as classificações do TIR. E eu mando ali, ali lá tem todos os detalhes. qual são os critérios que a gente está adotando para uma aplicação e para a outra.
	dessa track aí como referência, que o Faltation modou um tempo atrás já.
	Beleza, como funciona aqui o projeto, basicamente, o agente hoje, ele tem 4 etapas de Ork-Fork. A gente tem uma figura, é como se fosse um Squadrick, tem uma figura que é um orquestrador aqui, que nesse caso poderia ser um... uma liderança técnica, o que ele faz? Ele gerencia o agendamento, ele garante que a cada ciclo eu estou fazendo o descobro, ele verifica o backlog, se o backlog está vazio, se o IP está preenchido, quantas tarefas estão sendo executadas, ele meio que controla o fluxo e toda a orquestração do...
	das tarefas que precisam ser feitas no Backlog. Aí eu tenho uma outra figura, que é um agente que faz a discovery, ou seja, esse aqui ele roda de vez em quando, se tiver o Backlog disponível, tem um limite de Backlog. ele procura novos itens e vai criando um lixo no próprio repositório para cada item que ele encontrar. Então, é basicamente só identificar o problema e registrar o problema com mais.
	Um outro agente, de tempos em tempos, ele vai passando, ele vai olhando essas lixas que foram criadas pela etapa de descoberto e ele vai fazer o refinamento, olha, com base nisso aqui, qual que é a estratégia agora de execução, qual que é a estratégia agora para eu concluir essa tarefa até o fim.
	Então ele vai lá e faz o refinamento. de arrefinamento, pega os conteúdos e também escreve na ICHI, então o DEV consegue acompanhar tudo o que o agente também está fazendo. E eu tenho outro agente de desenvolvimento, esse sim pega a ICHI já refinada e começa a executar o plano até a abertura do PR.
	Então, eu tenho esses 4 workflows aqui, todos eles são gerenciados 100% via GitHub e via issue. Não tem dependência com o Jira, não tem dependência com outras ferramentas externas.
	Aqui é só um pouco mais do mesmo, né, o Zulfonil, né, descobrir, especificar, implementar e conduzir, né, aí conduz até a parte do mergem.
	Basicamente, o workflow dele, como é tudo via Git, Git Issue, todo o estado é controlado via Label. Então, a gente tem as Labels específicas dentro das Issues e a gente vai meio que navegando com essas Labels, e elas vão ditando qual é a etapa que aquela Issue está.
	Se ela tem desenvolvimento, se ela foi finalizada, se ela foi refinada. O próprio agente vai gerenciando isso automaticamente, então dá pra acompanhar isso na própria tela do Gira. todo o reforço, tá?
	Como é que o Descobre aqui funciona? Se tiverem dúvidas, a gente pode interromper aí, tá? Não deixar para o final, não, tá? O Descobre, tá? Basicamente ele varra o código, ele busca evidências sobre problemas, ou seja, tem um prompt específico de acionáveis, né?
	Então ele começa a verificar cobertura de teste, falha de segurança, biblioteca desatualizada... que ele puder de informação e vai abrir uma isho para cada problema que ele encontrou. Se o mesmo problema for encontrado diversas vezes, ele só vai abrir uma isho para várias vezes para o mesmo problema.
	ele tem um certo nível de inteligência para não poluir demais o backlog, o que ele descarta? ele não faz... Não abre isco de problemas de estilos, nomenclaturas de método, formatação, porque isso é desnecessário muitas vezes. proteção de necessários, na verdade proteção de cenários de falha real e temos também excesso de cobertura, ou seja, retestar métodos que já foram testados.
	Ou seja, se não tiver exposições claras, ele acaba criando testes em cima de testes que já foram feitos também. Então, tem vários rios para que a gente não gere tarefas para isso.
	O refinamento é o que eu especifico ali, ou seja, para aquela tarefa ele vai começar a traçar a estratégia de execução para aquele item. E aí meio que ele define o passo a passo, a evidência do código, qual que é a linha que ele encontrou, qual que é a solução.
	Tudo isso fica registrado numa isca. E o desenvolvimento conclui o PR até o final. Executa, verifica, roda os testes, vai revisar, vai corrigir aqui. A revisão aqui é uma revisão inicial do que é por ele. é ele que revisa e aprova o PR. Quem revisa e aprova o PR ou é o Food Habit ou é o CHI.
	pela e a software deve é continuar trabalhando ali tá você então está meio que amarrado ali já no processo de pôr de vídeo autônomo também
	Não, é só... é só no guite reto, tá? É só no guite reto.
	Eu faço com todos os jogadores, eu sou jogador muito fácil, não tem vai e perda.
	O Request Analyzer tem algumas mudanças de workflow, se o PR foi aberto por esse agente aqui específico, tá? Então, em vez do GiraLink, ele aceita a issue do próprio Github. Então, para ficar registrado ali, esse PR veio dessa issue do Github. Então, eu vou levantar as mãos.
	Sim, a gente pode seguir uma outra na frente depois aqui, junto com o Igor, que talvez é... escutar todos os eventos, tudo que acontece do agente, e começar a catalogar isso no Gira automaticamente. Só que, como é muito difícil saber, às vezes, por exemplo, desse projeto, qual é o borde especificamente que deveria abrir, talvez faz sentido ter um borde específico só do agente autônomo, que cadastra lá e começa a catalogar.
	Não sei, tem que pensar como fazer essa restabilidade. Mas ela não foi resolvida nessa implementação inicial. E essa informação não chega no Gira hoje.
	E vale comentar que assim, independente se tá no gelo ou não, isso tá tudo por requesta na live. Se lá for, não vai ter. Então a gente tem rastabilidade 100% do que aconteceu. Eu só não tenho essa rastabilidade no Giri, mas eu tenho essa rastabilidade quem a promulgou, quem quer o time, quem quer o nome da aplicação, quem quer a drive, isso tá de certa forma registrado lá.
	Então dá pra tirar métrica por time, por repositório e tudo mais. E aí, a gente falou de custos ali também, RAT, aí abre espaço para esse outro tema aqui, orçamento por execução. Hoje, tem um budget controlado aqui no agente para aquela tarefa que ele configura aqui, ou seja, o budget é 20 dólares por tarefa.
	Ou seja, se ele não conseguir executar aquela tarefa em até 20 dólares de custo de toque, ele encerra aquela atividade e não consegue avançar. Ou seja, meio que a gente descarta aquela atividade e pula para a próxima. Por que? Porque talvez ele entenda que ou a tarefa não foi bem refinada, ou a tarefa é grande demais para o escopo do agente naquele momento, ou o modelo utilizado não foi mais adequado para aquele tipo de tarefa.
	Então, tem várias razões aqui, por isso que tem um budget aqui. E esse budget aqui, eu vou liberar uma atualização nos próximos dias, que vai permitir fazer rateio de custo por repositório. Então aí, o rateio inclusive do custo do agente, o repositório muito provavelmente vai ser repassado para os times.
	Estamos consumindo diversos tokens aqui, esses tokens não são baratos, e a gente precisa de otimização, a gente está gerando ruído, então o time precisa ajustar as vezes, fazer um ajuste fino, para garantir que o agente está fazendo as tarefas adequadas.
	basicamente vai ter que tratar o zelador como se fosse uma parte do time. Ou seja, ele tem um objetivo e ele tem que ser concluído também. Pode falar, Douglas.
	Então, por exemplo, o que precisa de uma atuação humana, e aí passa o time que precisa atuar nela manualmente. Aí o time tem que decidir, ou quer descartar ela. Ou ajustar alguma coisa no plano e reexecutar ela novamente, manualmente, ou executar por conta própria. Aí tem várias estratégias aí que o time pode estar atuando.
	ele verifica até as que estão falhando, ele mesmo revisa, e se, um ponto importante aqui, se o bot, o bot lá do XI ou do CodeRabbit faz comentário de apontamento, o próprio agente entra em loop com ele mesmo ali. Claro que tem um limite de interação. para resolver as rixas apontadas pelo CodeReview, até que o CIS fique verde, libere todos os merges e aí a gente consegue fazer o mesh de pé.
	Aqui algumas coisas só de limite. Isso é configurado para o projeto, a gente tem capacity, que é gerenciada por repositório, ou seja, no máximo 3 PRs abertos, isso pode ser configurado 1, 2, 3, depende do projeto. E qual que é a capacidade de execução?
	Hoje a capacidade de execução é 1 PR por vez. O agente não consegue fazer PRs paralelos no mesmo repositório, isso é uma limitação aí por causa da BadRock, senão a gente alcança o HashLimit deles e... A tarefa que deveria ser levantada em 20 minutos, ficam executando em 2 horas, até o CI dar timeout, por causa do retentativo.
	Aqui algumas coisas de ordem de prioridade, ele prioriza algumas coisas baseadas em uma lei que o time define. Se o time disser não isso é altamente prioritário, ele passa isso na frente. Depois eu tenho ordem de prioridade por segurança, bug, refactor e itens mais velhos no backlog.
	O projeto tem alguns regados de regras, principalmente porque ele consegue fazer merge automaticamente em alguns projetos. Ele não mexe no workflow do GitHub, Code.Aune, arquivo de contexto fora da aplicação, ou arquivo de segredo. Independente de se alguma aplicação tem caminhos que o bot não deveria...
	não deveria trabalhar, isso dá para ser especificado nas configurações, naquele repositório, para respeitar isso. Então, assim, ele tem algum guarda-rei, para ele não reescrever a árvore de histórico, ele respeita os caminhos protegidos e opera dentro do orçamento estabelecido também.
	E também ele não afrouxa o gator de qualidade, eu já tive alguns casos ali que eu coloquei o agente para rodar e nas primeiras tentativas ele começou a pular os gators para passar o gator. o código ruim que ele estava querendo.
	Aí a gente teve que colocar um quadra de reis aí assim pra ele não facilitar o campo.
	Temos rastreabilidade também, tá? Então, todos os commits estão lá identificados por essas tags aqui. Inclusive, tem mais tags do que o Harness utiliza, porque aqui a gente coloca qual que é a plataforma, qual que é o bedrock, qual que é o provedor, qual que é o modelo, né?
	E isso dá pra configurar inúmeros modelos aqui pra cada repositório, tá? O Steam tem autonomia pra configurar um modelo em cada repositório. O padrão, a gente usa o GLM aqui, 5, né? Esse é o padrão que tá sendo utilizado. e a Antropic 3, Cloud Zone 3, que é o que está disponível na Bedrock. É o que a gente está usando, mas o time pode utilizar outros modelos aqui, GPT e tudo mais. Tudo isso vai entrar na questão de custo depois, que o time vai ter que gerenciar por conta própria.
	Aqui são alguns números básicos que a gente trouxe aqui, em um mês ele rodando, a gente teve 224 peças já criados, no caso, mergeados, 9 falhas de segurança foram resolvidas, 20 mil linhas de código de testes escritas, e uma aplicação especificamente a gente conseguiu subir de forma autônoma.
	a cobertura de 62% para 96% de cobertura de testes de forma autônoma.
	E aqui uma análise, por exemplo, em 10 repositórios aqui, o agente tem um poder de capacidade de 20 vezes a capacidade de uma análise de uma pessoa ali. Então eu penso que a quantidade de ideia de técnico que a gente tem é muito grande e que o único que a gente consiga é trabalhar de forma contínua e fazer com que o time de engenharia foque somente naquilo que entrega valor para o negócio, feature ou alguma coisa O negócio é preciso, tá?
	E não resolver coisas de manutenção no dia a dia.
	Tchau, tchau, tchau, tchau.
	Como é que dá para fazer para adotar? Existe já o próprio projeto Workflow lá, que é esse projeto que tem
	gente aqui, que lá dá pra executar um workflow, especificando o repositório, ele faz a instalação automaticamente em todos os... em tudo que precisa, tá? De forma autônoma. Em três horas ele já tem backlog e já tá rodando já o agente de forma autônoma também, tá?
	O limite que eu comentei é que eu não consigo ter concorrência de execução, a gente não consegue ter memórias entre uma rodada e outra, eu não tenho memória de agente, isso precisa ser resolvido como que a gente faz. para ter memória. A qualidade dos descobres é diretamente proporcional à qualidade do projeto, ou seja, se o projeto tem contexto documentado, se está bem estruturado, um projeto muito bagunçado vai encontrar um monte de disco bagunçado também.
	Então, ele não faz os milagres no dia a dia, tá? E a revisão humana permanece na maioria dos fluxos, sabe?
	Não, não. Isso, não usa à toa com o pessoal de ninguém, tá? Ele está autenticado via GitHub Action, tá? e tem autenticação diretamente via AWS na Bedrock. Então, está automatizado já e configurado no próprio GitHub. Então, na prática, o time não precisa configurar nenhum tipo de credencial.
	Não, não, ele não vai concorrer com o token, com a janela de contexto que você tem disponível no CloudForge. São duas coisas distintas. Não comparto, tá?
	Olha, dificilmente, eu não consegui analisar, por exemplo, se ele fez uma cobertura e evitou algum problema. Até a gente ter o problema, a gente não vai descobrir se aquela cobertura realmente ocorreu.
	O ponto é que um projeto com mais cobertura de código facilita para a gente fazer alteração. Ou seja, se a gente faz uma alteração, eu sei que ele consegue rastrear o side effect disso. Então, não necessariamente pode ser a melhor cobertura de teste, a melhor solução para o teste. Mas a questão é, eu tenho a cobertura, mas isso facilita no caso para eu ter a gente autônomo para reduzir esse defeito.
	Eu diria que um pouco quase.
	Isso depende de como a aplicação está configurada, tá? Por exemplo assim, se a aplicação tiver só teste unitário, ele vai criar só teste unitário. Então ele não vai fazer teste de integração por conta própria, né? Porque ele precisa de uma infraestrutura dentro do repositório para isso.
	Então, é... É, ela tem que ter um mínimo de cobertura, ele tem que ter uma capacidade de conseguir criar estruturas de teste, tá? Se o projeto já tem teste de integração, ele vai talvez tentar fazer, né, olha, talvez eu tenha um edgepoint aqui que ele não tem cobertura de teste, então eu vou fazer uma requisição aqui de integração, né, e vejo o comportamento dele.
	Mas, se o projeto não tem esse tipo de estrutura, dificilmente a gente vai criar isso aí, tá? Acho que valeu!
	ele vai seguir o padrão que tem naquela aplicação e assim muitas vezes é teste mocado em quase todas as aplicações só que ele não vai conseguir testar assim ah não, o endpoint x precisava da requisição y depois, duas horas depois eu preciso de outro comportamento em outro endpoint ou seja, ele não vai conseguir validar essa regra de negócio
	É, só que a regra de negócio também ainda é subjetiva, né, porque, assim, eu posso ter um código que tem uma regra de negócio que me devolve um valor numérico, tipo FAB. Eu tenho um monte de cálculo lá, e cada cálculo é uma regra do negócio, e isso aí ele consegue criar testes para garantir que aquele código está fazendo a saída correta dada naquela especificação, e isso aumenta a cobertura, se outros testes virem ele garante que o resultado da saída é o mesmo da saída.
	Agora, coisas mais complexas, tipo regras de negócio a nível de comportamento de usuário, o que deveria esperar, se deveria ter permissão aqui, ou se o usuário X poderia fazer essas medidas. Não vai, porque isso hoje não está na aplicação. Isso é um contexto que está um pouco mais amplo.
	É isso aí, obrigado.
	Aqui eu peguei o projeto de Berkson para vocês verem a diferença. Esse aqui é basicamente só um monte de lixo que o próprio projeto abriu.
	E aí eu tenho ela especificada aqui, isso aqui é um matéria já refinada, que precisa ser detectada. aqui em baixo ele guarda o original, esse aqui foi o problema que ele encontrou
	E essa matéria aqui que está perdida, ou seja, está disponível para ser executada. Quando eu tiver slot no pipeline dele, ele vai executar. E aí o que eu comentei antes ali ó, essa aqui é uma tarefa que o agente não conseguiu concluir. Então ele delegou pra um mano, muito provavelmente porque ele identificou aqui, por exemplo,
	que o expost de person, aquele de pesquisa documento, a gente passa via QueryShrink o CPF do cliente que fica logado em todos os logs do sistema. É um WPII, ele tentou resolver esse problema, só que mesmo se ele conseguisse resolver esse problema, isso aqui não poderia ir para a produção porque quebraria todos os consumidores.
	Por isso que é importante uma revisão humana e algumas aplicações são críticas de fazer o deploy automático. Por exemplo, ele removeria o CPF da Clustering e quebraria praticamente boa parte da empresa.
	E aqui ele tentou executar dentro do projeto dele, é uma atividade complexa e ele não conseguiu finalizar. Então ele fica marcado aqui, e aí eu tenho duas alternativas, ou eu sigo com ela manualmente ou eu cancelo ela.
	Esse é o projeto aqui, tá, se vocês quiserem. E aí, pra instalar o coisa, tá, eu acabei...
	Não precisa de abrir um PR para instalar cada projeto aqui. Tem esse...
	SimpleAgentWorkflow, que vocês podem vir aqui e especificar o nome do repositório, e uma vez que você executar, ele vai copiar tudo que ele precisa para o repositório e... já vai rodar em seguida, não precisa abrir pé, não precisa fazer nada, já faz o comitê no projeto e já está, já tem as permissões necessárias.
	O jeito é configurado a cada 6 horas, tá? Então a cada 6 horas... Deixa eu abrir aqui pra eu mostrar...
	É um workflow, tá? Então, ele tem...
	cada uma hora, não é verdade, tá errado. É aquilo que eu sobrescrevia a configuração. Mas o padrão geralmente é seis horas, tá? E aí aqui eu tenho a configuração do agente, né? Eu configuro qual que é o budget, qual que é o WIP, o limite de isco que ele vai trabalhar por dia,
	qual que é a tarefa emitida, o que ele vai fazer de discovery, dependendo de algum projeto não tem maturidade ainda, cara, eu não quero que ele resolva, eu não quero que ele faça refect. Nesse momento eu quero só que ele resolva teste de problema de cobertura e falha de segurança.
	Dá para especificar aquilo. os arquivos que são protegidos, a informação do Docker Composer, isso é importante, se o Docker Composer não estiver subindo a aplicação corretamente, ele não vai conseguir executar os testes, se ela precisar. A questão do Auto Merge é habilitado, e dá para configurar também os modelos aqui.
	Por padrão, é o... o ZIGLM e todos os projetos, mas cada um pode configurar o seu próprio modelo aqui que achar necessário para aquele projeto, para aquele tipo de tarefa que está priorizando, tá?
	E aí ele vai copiar esses overflow aqui, tá? Então, tem esses overflow todos aqui e ele vai sincronizar automaticamente.
	Desculpa, eu não peguei a última parte aí.
	Não, parece que não encontrou um problema.
	É, isso aí tem a revisão humana ainda, né? Tem a revisão humana, então o humano precisa revisar, tá? É, por isso que assim, em quais projetos que a gente tá colocando a alta energia aqui pra testar, né? O projeto tinha R3, ou seja, um projeto que baixa o risco, mesmo que ele introduza um bug, são projetos ainda bem localizados.
	Mas assim, eu não vou ligar um automérgico de aprovação automática aqui para um person. Por exemplo, se ele tivesse passado aquele PR de mascaramento de CPF ali, eu teria quebrado uma série de consumidores. Então, a revisão humana é inessencial.
	Algumas outras coisas que devem sair nos próximos dias aqui com a gente, a gente deve conectar o agente no sem-grepe, tá? Então, ele deve começar a pegar a lixa de vulnerabilidade do screenwrapper e começar a resolver automaticamente. Então, no repositório que estiver configurado, ele vai começar a resolver isso também.
	E um outro teste que eu pretendo fazer logo logo, eu validei o local, funcionou muito bem, ainda falta implementar no agente, que é monitorar logs e traces do próprio Datadog de erros. Com base nisso, ele abre pernas de correção e produção antes mesmo do dev saber que tem um erro.
	e talvez, quem sabe, antes de abrir o copo.
	a parte dela está caminhando para uma linha de tentar identificar problemas de produção e tentar resolver com a gente.
	Pode já testar, tá? Eu vou só fazer um PR de libração...
	Hoje ainda, tá? O modelo da BadRock tá bloqueado pra alguns repositórios que eu tô testando. Então se tentar algum repositório fora dessa lista, vai dar com permissão denied ali, né? Então assim, eu vou liberar, mas teoricamente os times já podem instalar e começar a utilizar, tá?
	Devo liberar isso aí em pé hoje, mando pra faldeiros, pro Rafa ali, já tira esse bote da lixa e libera todos os répteis.
	Eu começaria pelos mais simples para vocês entenderem a dinâmica e o funcionamento. E eu colocaria tarefas simples para ele criar e fazer, para vocês conseguirem também acompanhar as revisões e entender a dinâmica também, tá? Por exemplo, tarefa de refactor, mais complexa, que vai envolver mais complexidade, vai envolver você entender o que ele fez de refactor na aplicação.
	vai envolver você ter que acompanhar muita coisa no Datadog pra ver se não quebrou e talvez o esforço um pouco mais alto. Então eu começaria com projetos e tarefas mais simples aí pra entender a dinâmica e aí vai expandindo pro restante. Eu não começaria com...
	Se você tem 10 repositórios, eu começaria com 10 repositórios. A dinâmica, o time entendeu mais ou menos como é que é a dinâmica e vai subindo o número de repositórios que você quer trabalhar. Porque ele vai gerando muitos PRs, ou seja, tem que ter capacidade do time de revisar PRs. Então não adianta colocar 10 PRs ali, porque o padrão ele tá pra abrir 3 PRs por dia. Eu só tenho 10, eu tenho 30 PRs por dia pra revisar.
	Então, eu acho que foi isso.
	E ninguém sabe o que aconteceu, né, porque...
	O que eu tenho, eu tenho alguns aprendizados aqui com relação aos diálogos que eu testei, é que é assim, é muita coisa acontecendo aqui. E eu pedi para algumas pessoas me ajudar revisando, só que no dia-a-dia, sempre disputa a atenção com outras coisas que estão rolando no esqueleto.
	Então assim, o mais importante aqui é que talvez o time tratasse o agente, o zelador ali, como se fosse integrante do time, né? Que pudesse, por exemplo, olhar na dele, né? Alguém representar ele na dele, do tipo, cara, o que que tem de coisa pendente?
	Tem alguma coisa pendente com ele? Precisa de alguma ação? Precisa de algum review? Porque senão ele vai cair no esquecimento e ele vai ficar parado lá nos três pés.
	Então é importante, como membro do time, e até acompanhamento pra dele mesmo, tá?
	E até, só pegando o canto do KTL.io aqui, até para dar contexto agora a todo esse ponto, existe uma ideia com esse projeto que é o seguinte, ou seja, a gente tem um projeto dos agentes KTL.io, a gente está fazendo triagem, identificação de tickets, de bugs, de problemas que precisam ser resolvidos, o que pode ser feito e é viável.
	O próprio agente KTL.io, ao invés de ele fazer as correções, ele pode automaticamente abrir uma lista no repositório com as informações. com a lei específica do agente e o agente vai executar, ou seja, eu posso delegar a correção daquela solução para o agente, simplesmente abrindo uma ista no repositório.
	Então dá para a gente conectar as várias iniciativas aqui, tá?
	O que que é? Eu acho que não é.
	Ah, tá, peraí. Eu já criei sim, tá? Vou atualizar lá.
	É isso aí.
</content>
</page>