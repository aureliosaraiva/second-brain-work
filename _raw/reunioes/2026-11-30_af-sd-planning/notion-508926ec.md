Here is the result of "fetch" for the Page with URL https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec as of 2026-11-30T14:01:17.033Z:
<page url="https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"\\<AF-SD> Planning <b><date start=\"2026-11-30\" start-time=\"10:00\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-30T14:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-30T13:00:00.000Z","url":"https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec">
\<AF-SD> Planning <b><date start="2026-11-30" start-time="10:00" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> habilitar o X (revisão de código) no Tier 3 hoje, Tier 2 na quarta-feira e Tier 1 na segunda-feira da semana seguinte [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b804394dae60980c00362]
- [ ] <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> criar os grupos (@-mentions) de times no Slack automaticamente via catálogo de recursos, esta semana [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80be977bd21af44dd3b5]
- [ ] Fechar a M1 do rollback automático hoje: reconhecer as histórias e comentar o veredito no PR (sem ainda executar o rollback) [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80428ec0ced7e32cd861]
- [ ] Ligar o rollback em shadow mode em produção (sem comunicar os times) para coletar dados — sem necessidade de IA nesse processo [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8008b0e4d378f6c1ed45][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80e99812fca22a21f9c4]
- [ ] Revisão em camadas (Alia): concluir as 3 ondas até o final da semana, deixando testável [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b806486b0fe8db1fbf0b8][^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b806486b0fe8db1fbf0b8]
- [ ] Carol compartilhar lista de repositórios mapeados com priorização para Aurelio revisar [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8098a9ddd125ba2f39a6][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8092b500c53524849c77]
- [ ] Aguardar resposta do Raul para definir piloto de migração Lemon Pie (candidato: Rentals) [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80c29f76f3e3be120419]
- [ ] Carol testar migração Lemon Pie em uma única aplicação de forma independente, usando o Opus, antes de pensar em automatizar [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80198df5e3fcdf10412a][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80cb8e1ec0aa7f859a8c]
- [ ] Preparar apresentação do XI (revisão de código) para a comunidade de Project Tech na quarta-feira, incluindo use cases e relatos de times [^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b807b8a0ded442c66b1f2][^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b80d2b283e10700f95cc7]
- [ ] Desbloquear telemetria: aguardar rodada do script via MDM para salvar nas keychains (ponto parado, conversa iniciada com Victor Leme e William Reis) [^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b80bdaa26fac9559bd0bd][^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b808680c7fbec5585f596]

### Progresso

<b>Zelador (agente de manutenção de repositórios)</b>

- Rodando com todos os repositórios verdes; custo está ridiculamente baixo [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8041b230c56da1fd9f0a][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b805f90e4f351227333a3]
- Fluxo de feedback: Aurelio aumenta repositórios → identifica falhas com Opus → retroalimenta o zelador → roda tudo novamente [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80b8a07cd3d260c4dab7][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8059a2d3cf6f047fd503]
- Vazão aumentada para 3 PRs/dia por repositório [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80d28324ee1da0faebcd]
- Nova ordem de prioridade: segurança (itens do Semgrep primeiro) → falhas de segurança no código (ex: login com dados PII) → testes [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b807e9e04e5ded48b7758][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8038b6b1f0c3df5ca9ad]

<b>Security by Design</b>

- Após conversa com Will na sexta, o time vai incorporar Security by Design no fluxo de desenvolvimento, da mesma forma que já fez com Observabilidade por Design [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80889d49d05ef1f7769e][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80f2ab47f3624aa21c5b]

<b>Revisão em Camadas (XI)</b>

- Arquitetura criada semana passada; cards gerados [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8053a19bfa3d60e1a0b1]
- Ondas planejadas: <b>Onda 0</b> = setup do fluxo; <b>Onda 1</b> = segurança (motivador: Semgrep); <b>Onda 2</b> = arquitetura (ADRs); <b>Onda 3</b> = design (Lemon Pie) [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80529961d59f45e18acc]
- Semgrep e revisão de código do X não se sobrepõem; será adicionado prompt específico para segurança e avaliado em shadow mode [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b804d889ac37c0d840f2f][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b807ca8edfc027388a2da]

<b>Rollback Automático (Harness)</b>

- Matheus estudou o rollback automático do time do Corinthians com Faleon e está configurando no Harness [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8060b09ace542608a3e7][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80cc8fdac1aecc6b73c1]
- Fluxo: Harness verifica logs do Datadog → comenta veredito no PR → (futuramente) executa rollback [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80428ec0ced7e32cd861]
- Decisão: rodar em shadow mode diretamente em produção — processo é determinístico, não afeta ninguém, não precisa comunicar os times [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8008b0e4d378f6c1ed45][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80e99812fca22a21f9c4]
- Canal de notificação: um único canal Slack com @-mention do time responsável (via catálogo de recursos + CodeOwners), sem canal por time [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b809289fed8ae516970c5][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8084826dd6c233169512]

<b>Classificador de Risco de PRs</b>

- Primeira análise rodou \~2000 PRs; encontrados casos que deveriam ser bloqueantes mas não foram (ex: PRs alterando config do Kong) [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b801c875ce8d8c14babd4][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b800ba983dac0c2c01f70]
- Calibração em andamento; próximo passo é a camada não-determinística via TypeSafe (LLM) para análise de segurança dos PRs [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80dda8a5e3044fb8228b][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80fc87b3d1ed2d1e5412]
- Classificador de risco + rollback automático não equivalem a auto-merge irrestrito: PRs tocando em GitHub workflows, CodeAuth, permissões etc. sempre exigirão aprovação humana [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8073889fddd503bfe21f][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80bf98b7e57341439e28]

<b>Migração Lemon Pie</b>

- Mapeamento de repositórios feito por Carol (cliente direto, back-office, design system atual) com priorização inicial [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8003b33be979557b4a2d][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b801caa5de315f1d26bcb]
- Piloto candidato: Rentals (produto menos crítico, boa para aprendizado) [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b801b82afcb01b15b440e][^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b801b82afcb01b15b440e]
- Sugestão adicional: AutoFim/C2C como alternativa ao Rentals [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b808683e8d6eded04f76a]
- Resultado de teste em Acquisition: AB test Greenstone vs Lemon Pie → conversão ligeiramente maior no Lemon Pie → migraram tudo [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80bd8e8cdea2898318b5]
- Alerta: mudanças de design system não são só CSS — envolvem TypeScript, quebra de testes, regras de negócio acopladas aos componentes [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80a5b782e783108a7c50][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80af96c4f28eeeba76b0]

<b>Expansão do XI (revisão de código)</b>

- \~50% dos PRs de novembro já passaram pelo X; \~100 repositórios habilitados; 20% dos repositórios são responsáveis por 80% dos PRs [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b8053ba33f9b51fc85074][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80d08cc4d39faa1c8bd3]
- Decisão: habilitar por tiers de forma gradual para evitar sobrecarga de pods [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b804394dae60980c00362]

### Bloqueios

- <b>TypeSafe / LiteLLM</b>: liberado pelo Team Security, mas aguarda área de Compras finalizar contratação e depois o time de IA habilitar no Correio — estimativa: \~2 semanas [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b803eba95f4005dc1c992][^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80dd861ed91517f2cf5f]
- <b>Telemetria</b>: tudo pronto para subir, mas aguarda rodada de script via MDM para salvar nas keychains [^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b80bdaa26fac9559bd0bd]
- <b>Padronização de front-end (ADRs/guardrails)</b>: não existem ADRs de baixo nível para componentes front-end; seria necessário um fórum de front-end para definir padrões antes de escalar a migração Lemon Pie [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b804e9fb6e49bb22b6bab][^https://app.notion.com/p/428ed3be185b81c08b45ff62508926ec#428ed3be185b804e9fb6e49bb22b6bab]
- <b>Manu ausente</b>: questão de saúde (bem), não participou da planning de hoje [^https://app.notion.com/p/428ed3be185b805c9c4cd6c844f5caf1#428ed3be185b80fba627d7246f4592a3]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
E aí, Dani?
</line>

<line speaker="B">
Beleza?
</line>

<line speaker="A">
Ó, tudo ótimo.
</line>

<line speaker="A">
Oh!
</line>

<line speaker="A">
O nosso funcionário virtual aí abriu sem berres, tudo verde hoje à noite.
</line>

<line speaker="B">
Ele já está para todos os retos.
</line>

<line speaker="A">
Não, ainda está para uns...
</line>

<line speaker="A">
O dedo de boca é por... por aí assim.
</line>

<line speaker="A">
É que o problema é que à medida que aumenta a quantidade de répolis, aquela répolis tem um monte de particularidades de problemas que a gente fica revisando.
</line>

<line speaker="B">
E aí E aí Opa, bom dia.
</line>

<line speaker="A">
E aí, bom dia!
</line>

<line speaker="C">
Já.
</line>

<line speaker="C">
Até pra...
</line>

<line speaker="C">
sei lá, não corrigir algo que não é crítico e gastar rios de dinheiro com...
</line>

<line speaker="C">
com PRs mais baixos, assim, tipo, não geram tanto valor.
</line>

<line speaker="A">
Acho que o problema não é nem esse, né?
</line>

<line speaker="A">
Até porque o custo está ridiculamente baixo. Tá, a gente tá falando de CPT reais aí pro P.E.
</line>

<line speaker="A">
É baixíssimo.
</line>

<line speaker="A">
Mas existem problemas em cada repositório que precisa resolver. O Docker Compose não funciona bem, está mal configurado.
</line>

<line speaker="A">
A estrutura de teste lá no Gradle tem alguma coisa, alguma particularidade que Só faz funcionar na máquina local, mas quando tenta rodar, por exemplo, pelo lado da problema, aí tem que ajustar.
</line>

<line speaker="A">
Tem várias particularidades pequenas aí, né? Que...
</line>

<line speaker="A">
Precisa ajustar em cada repositório, né? Ou às vezes não é só o repositório, né? Às vezes dá pra fazer com que o...
</line>

<line speaker="A">
O zela-doce é adéquo a uma mudança, às vezes, de configuração, né?
</line>

<line speaker="A">
Então o que eu faço é aumentar o número de repositórios e aí ele começa a falhar alguns processos, tipo o discovery.
</line>

<line speaker="A">
ou às vezes falha de refinamento ou execução do código, né?
</line>

<line speaker="A">
Eu uso o Opus, analiso todos os répteis que coloquei aqui, tudo que está falhando, identifica a causa do problema e retroalimenta o zelador para ele se auto resolver sozinho na próxima vez.
</line>

<line speaker="A">
E aí eu mando rodar tudo novamente, né?
</line>

<line speaker="A">
E até que esteja rodando no processo, beleza, agora está passando tudo verde, né?
</line>

<line speaker="A">
Só que agora tá bom, né? Agora tô com 100...
</line>

<line speaker="A">
Sem PRD podia ver de... já, né?
</line>

<line speaker="B">
Boa demais.
</line>

<line speaker="A">
Eu dei um aumentado no...
</line>

<line speaker="A">
Na vazão do zelador também para...
</line>

<line speaker="A">
enviar três pernas por dia para o repositório.
</line>

<line speaker="A">
E priorizei agora...
</line>

<line speaker="A">
Segurança, os itens que estão no SEMIGRAPH são os itens com maior prioridade, depois eu vou poder pegar bote.
</line>

<line speaker="A">
E depois eu vou para a falha de segurança no código, como por exemplo o login com dados PII.
</line>

<line speaker="A">
E a última coisa é teste e reflete.
</line>

<line speaker="A">
Agora.
</line>

<line speaker="A">
Mudei um pouco da ordem de pranibela. Agora que a gente está um pouco mais maduro, já consigo dar mais vazão nisso aí.
</line>

<line speaker="C">
Boa noite.
</line>

<line speaker="A">
E aí, gente, a gente está paralelo aqui.
</line>

<line speaker="B">
Olha isso aí.
</line>

<line speaker="B">
Não, mas o zelador também é parte aqui.
</line>

<line speaker="C">
Falando em segurança, a gente teve um papo na sexta-feira, no dia com o Will, E...
</line>

<line speaker="C">
Aí a gente deve, da mesma forma que a gente colocou um...
</line>

<line speaker="C">
no fluxo observabilidade por design.
</line>

<line speaker="C">
na implementação de código com o Harness e tal.
</line>

<line speaker="C">
A gente também vai colocar isso...
</line>

<line speaker="C">
O Security by Design também, sabe? É...
</line>

<line speaker="C">
Vou começar a incorporar alguns pontos durante...
</line>

<line speaker="C">
dentro do fluxo, seja na parte de ação, seja na parte de desenvolvimento.
</line>

<line speaker="C">
a gente vai começar a incorporar ali também pra...
</line>

<line speaker="C">
Obrigado.
</line>

<line speaker="C">
Meio que obrigatório, né? Tipo, um aspecto de segurança quando vai implementar código ali.
</line>

<line speaker="A">
Isso é bom, até porque, cara...
</line>

<line speaker="A">
O caminho que a gente vai seguir é cada vez menos a gente vai revisar o código.
</line>

<line speaker="C">
Sim.
</line>

<line speaker="A">
Achar que alguém vai lá abrir teu PR e analisar se você fez cagada ou não, ou se esqueceu alguma coisa, cara, isso tá cada vez caindo por terra, cada vez mais, né?
</line>

<line speaker="A">
Pelo menos para 80% dos pés.
</line>

<line speaker="C">
Você pensa, né?
</line>

<line speaker="C">
Anos atrás, quando, sei lá, você baixava uma Lib ou alguma...
</line>

<line speaker="C">
Coisa meio suspeita, instalava na...
</line>

<line speaker="C">
nas dependências do repositório ali, tipo...
</line>

<line speaker="C">
Sempre tinha um risco de...
</line>

<line speaker="C">
Se tem algum...
</line>

<line speaker="C">
Alguma coisa, algum código ali nocivo e tal, mas agora com IA...
</line>

<line speaker="C">
Tem outros tipos de...
</line>

<line speaker="C">
...
</line>

<line speaker="B">
Aí, tem que ser por alguma mesma, né?
</line>

<line speaker="A">
É, eu tenho...
</line>

<line speaker="A">
Eu tenho que tirar a boca.
</line>

<line speaker="A">
É verdade.
</line>

<line speaker="A">
A gente revisava bem mal, porque colocava uma lib lá, mas assim, ninguém...
</line>

<line speaker="A">
Cara...
</line>

<line speaker="A">
Eu duvido, assim, me apresento a uma pessoa que na hora que eu vou adicionar uma libra, uma versão assim, entrou no site da biblioteca para ver se ela tinha vulnerabilidade crítica ao projeto. Cara, aposto que ninguém, mas ninguém faz isso.
</line>

<line speaker="A">
Por isso que agora com a IA, a gente usa a IA para fazer isso para a gente.
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="A">
Fazer o que a gente não fazia, inclusive.
</line>

<line speaker="C">
E revisa com mais qualidade, né?
</line>

<line speaker="C">
Tipo, que a gente, né, tipo, em caso de cá cognitivo É...
</line>

<line speaker="C">
Cansaço mental, né?
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="C">
Bom, pessoal, o Manu não vai poder entrar, porque ele...
</line>

<line speaker="C">
teve umas questões de saúde, ele está bem, mas ele...
</line>

<line speaker="C">
Hoje ele está...
</line>

<line speaker="C">
Dá de licença?
</line>

<line speaker="C">
Acho que a nossa planning aqui não vai ser tão...
</line>

<line speaker="C">
Se tem esse nó, acho que a gente não vai pegar esse tempo todo.
</line>

<line speaker="C">
Legal que você está aqui, olha, para a gente...
</line>

<line speaker="C">
falar um pouco do classificador de PRs lá, que eu acho que ele...
</line>

<line speaker="C">
conversa bem com parte das nossas iniciativas aqui que a gente tem trabalhado.
</line>

<line speaker="C">
Se a gente olha para o fluxo aqui...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
agêntico, desde a definição do QPI até...
</line>

<line speaker="C">
a entrega de uma feature, de um serviço ali.
</line>

<line speaker="C">
E a produção de sinais, né? Tipo, olhando pro Mixpanel...
</line>

<line speaker="C">
"Eita, dog!" Alguma outra ferramenta que produza eventos também em ambiente produtivo?
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
A gente tem evoluído basicamente na etapa de prototipação interface building com o design system.
</line>

<line speaker="C">
quando a gente olha para o card, para o requisito.
</line>

<line speaker="C">
A gente tem a Product History Creator ali com os critérios, eu acho que tem algum ponto eventualmente para a gente fazer evoluções ali.
</line>

<line speaker="C">
para esses critérios ficarem mais coerentes ali, acho que tempo atrás os A gente conversou aqui sobre evoluir, né? Tipo, esse cara ali, mas não é tanto foco agora, não é onde está a maior dor.
</line>

<line speaker="C">
Ah...
</line>

<line speaker="C">
Aí no development loop a gente tem um RAR em CMD que está em constante evolução. Agora a gente...
</line>

<line speaker="C">
Semana passada a gente estabilizou um fluxo ali de...
</line>

<line speaker="C">
de Next e de Main, que a gente vai experimentando algumas evoluções ali numa branch de Next, quando a gente entende que ela está elegível, pra gente...
</line>

<line speaker="C">
promove ela para...
</line>

<line speaker="C">
Para mim.
</line>

<line speaker="C">
A gente fez algumas evoluções no ambiente staging, ainda bem incipiente ali, aquele staging takeover, olha alguns no test, alguma coisa ali.
</line>

<line speaker="C">
E agora a gente tem trabalhado também no Hypercare, olhando para o o foco ali do roberto tomate outros pontos ali para garantir que a aplicação não quebrou depois que a gente sobe alguma coisa em produção Eu acabei de esquecer de falar que tem um XI também que está aqui na revisão de código.
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Aí, olhando até o nosso board também, Eu já até peguei. A gente tem...
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Aquele ponto que você iniciou semana passada, né, Alia, que é o revisão em camadas, aí eu vi que você está trabalhando na onda 1, Aí se...
</line>

<line speaker="C">
Se pudesse só comentar, tipo...
</line>

<line speaker="C">
Quando que finaliza as ondas? Quais são essas ondas? E o que a gente espera ao final delas? Nessa revisão em camadas.
</line>

<line speaker="D">
semana passada foi mais o criar arquitetura ali entender se era viável E aí a gente criou os cards. Aí meio que as ondas... Tipo, a onda zero ali é meio que... Criar meio que o setup pro fluxo ali ele entender.
</line>

<line speaker="D">
que ele vai ter que ler algumas outras etapas dentro do job. E aí a etapa 1 seria segurança, E a dois seria a arquitetura, meio que tentar olhar ali para as ADRs, tipo, no meio da revisão. E a três seria o design, que aí seria a parte ali de olhar para o Lemon Pie. Ele entender que, pô, é de...
</line>

<line speaker="D">
É um...
</line>

<line speaker="D">
É um PR ali de front-end, que está usando a Libra e coisas do tipo.
</line>

<line speaker="D">
Então...
</line>

<line speaker="D">
Essa primeira etapa seria de segurança, que foi até o motivador da gente criar aquela Calcumbiu.
</line>

<line speaker="D">
E aí a gente viu que meio que o sem gripe ali e as revisões de código do X meio que elas não se sobrepõem.
</line>

<line speaker="D">
Então a gente vai só separar ali, deixar algum prompt mais específico para segurança nessa parte.
</line>

<line speaker="D">
E começar a avaliar ali em modo shadow mesmo. Porque isso deve aumentar um pouco o custo.
</line>

<line speaker="D">
E aí a gente ir avaliando isso.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="B">
Não é amor.
</line>

<line speaker="C">
Então, para essa semana, você acha que cabe... São três ondas aqui que você colocou, né?
</line>

<line speaker="C">
É no época...
</line>

<line speaker="B">
Voltei mais.
</line>

<line speaker="D">
são três ondas, teve algumas tarefas por fora aí, mas teoricamente são três ondas E agora eu devo conseguir fazer isso tudo aí essa semana. Pelo menos deixar testável, sabe? Uhum.
</line>

<line speaker="C">
E aí nisso a gente resolve essa questão da revisão em camadas do chip para ele A ideia é sim, a ideia é que a gente já tem essa arquitetura.
</line>

<line speaker="D">
Tipo assim, vai rodar normal como tá rodando hoje.
</line>

<line speaker="D">
E vai ter meio que um outro fluxo rodando nessas camadas. E a gente vai comparar o que eles estão trazendo de finds. Esse faz sentido. E aí, colocando essa arquitetura, a gente pode ir adicionando mais coisas que a gente entenda que faz sentido também. Uhul.
</line>

<line speaker="B">
Beleza.
</line>

<line speaker="C">
Aí esse cara aqui, eu coloquei acho que é até bom a gente trocar uma ideia para entender se isso é viável também E...
</line>

<line speaker="C">
Qual que é o lance, né? Tipo, eu conversei com a Carol semana passada, Aí...
</line>

<line speaker="C">
A gente tem um desafio ali de tornar a adoção do Leman Pai...
</line>

<line speaker="C">
Na verdade, fomentado o som do Lemon Pie ali, como o Design System...
</line>

<line speaker="C">
das telas de aplicações da Creditas, né, tipo, dos produtos.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
Aí, tipo, é mais pra telas produtos web, né? Tipo, o aplicativo ainda não tá...
</line>

<line speaker="C">
apto para receber os componentes do LemonPy.
</line>

<line speaker="C">
Só que a gente está com um desafio grande, que é...
</line>

<line speaker="C">
Como que a gente...
</line>

<line speaker="C">
Os times da Creditas estão ocupados fazendo outras coisas. A gente...
</line>

<line speaker="C">
competir no backlog deles do tipo "ah, vamos fazer a migração do design do sistema antigo para o LemonPy Aí, tipo, isso competir com outras iniciativas lá das BU, dos produtos ali, Está bem difícil da gente conseguir fazer um...
</line>

<line speaker="C">
Conversei.
</line>

<line speaker="C">
Nenhum caso.
</line>

<line speaker="C">
Aí, conversando com a Carol, eu pensei, e eu acho que faz até sentido com os partners que a gente tem hoje, Que é...
</line>

<line speaker="C">
Por que não os designers poderem ser as pessoas que...
</line>

<line speaker="C">
façam essas migrações, né?
</line>

<line speaker="C">
Porque quando a gente muda para o...
</line>

<line speaker="C">
um design system, tipo, a gente muda uma tela, a ideia não é que mude...
</line>

<line speaker="C">
Beleza.
</line>

<line speaker="C">
A ideia não é que mude regra de negócio daquela tela, né? Tipo, não vai mudar o comportamento do cliente, não vai deixar de fazer alguma coisa, ele não vai poder fazer coisas diferentes.
</line>

<line speaker="C">
Me perguntaram o tema.
</line>

<line speaker="C">
Não é mudança de interface nesse sentido, é mais de...
</line>

<line speaker="C">
a exposição dos componentes, aí o Carl pode me corrigir também, se for diferente.
</line>

<line speaker="C">
Aí, como não é mudança de regra, não mexeria em código tipo TypeScript, React, alguma coisa desse tipo, é mais interface mesmo.
</line>

<line speaker="C">
Por que não os designers não possam ser as pessoas a abrir...
</line>

<line speaker="C">
Os PRs ali pra...
</line>

<line speaker="C">
para fazer essas migrações.
</line>

<line speaker="C">
Aí eu queria entender com vocês quais são esses riscos e pensar, tipo, No classificador de PRs, será que uma tela com PR que só mexe com...
</line>

<line speaker="C">
componente ali de tela que não mexe com regra, não muda estado das coisas ali, Será que a gente poderia ter uma classificação diferente? Que ele poderia ir para um fluxo autônomo também, com revisão do X, o X aprovando?
</line>

<line speaker="C">
e afins, sem precisar de engenharia necessariamente para É...
</line>

<line speaker="C">
Fazer essas mudanças de tela, sabe?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Mudança de tela nesse nível não necessariamente significa, não existe separação entre o que é regra de negócio, muito clara, e o que é tela. Isso é tudo uma coisa só. Independente se a pessoa está usando o Lime Mobile ou está usando uma O desaliciste antigo.
</line>

<line speaker="A">
Não existe. Por quê? Porque eu tenho tela. O botão só aparece se tal WIFI acionar, porque esse tal WIFI veio de tal local.
</line>

<line speaker="A">
Quando eu estou substituindo uma tela, por exemplo, que tem um formulário ou alguns botões ali, É...
</line>

<line speaker="A">
Ah...
</line>

<line speaker="A">
Como esses componentes funcionam na tela depende de uma regra de negócio, não é uma substituição só de CSS em si. Se fosse só CSS, Ok, muito simples, é só token, altera token, entrega com 100% de autonomia. O problema é que não é isso. O problema é que vai tocar em TypeScript, vai quebrar testes.
</line>

<line speaker="A">
Porque eu tenho teste de interfaces que estão testando aquele componente antigo e agora eu tenho o LemonPy com uma outra estrutura de HTML Então o teste que eu simulava clicando naquele botão para testar o resultado ali, ele não vai funcionar mais da mesma forma, ou seja, Claro, a gente resolve boa parte desses problemas aqui, tá?
</line>

<line speaker="A">
Só para dar um contexto aqui, que não necessariamente é só tela como se imagina.
</line>

<line speaker="A">
Existe uma mescla bem forte e ela é bem amarrada no final do dia. Entre o que é interface e o que é regra de negócio de interface.
</line>

<line speaker="A">
Tá?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
E assim, o classificador não consegue distinguir se a alteração é somente tela ou tem alguma coisa de regra de negócio. Ele vai saber, olha, eu mexi na camada de apresentação.
</line>

<line speaker="A">
Eu consegui distinguir ali, por exemplo, se foi só CSS.
</line>

<line speaker="A">
Se fosse só Tolkien, né?
</line>

<line speaker="A">
Mas eu não consigo saber, por exemplo, se o if foi modificado e ele tem uma regra de negócio em si. O classificador não consegue fazer isso, tá?
</line>

<line speaker="A">
Então assim, E...
</line>

<line speaker="A">
Dependendo da situação, eu preciso ter um review um pouco maior, em ambiente de staging, inclusive.
</line>

<line speaker="A">
para conseguir mandar isso para a produção. É...
</line>

<line speaker="A">
Assim, eu não acho, tá?
</line>

<line speaker="A">
Se a Carol abrir um PR ali, mudança de tela do design de ciência para o Leopoldo Paio, O desenvolvedor vai revisar e vai dizer, não, isso aqui quebrou a regra do negócio. Muitas vezes o desenvolvedor que está revisando, ele nem sabe que existe aquela regra.
</line>

<line speaker="A">
Fábio?
</line>

<line speaker="A">
Então, isso acho que não vai mudar muita coisa.
</line>

<line speaker="A">
Então é...
</line>

<line speaker="A">
O...
</line>

<line speaker="A">
Eu acho que o ponto mais crítico aqui é...
</line>

<line speaker="A">
Como que a gente entrega, talvez, autonomia para o time fazer as alterações?
</line>

<line speaker="A">
E eles conseguirem fazer os testes em ambiente de esteio e garantirem que está tudo ok.
</line>

<line speaker="A">
Depois, no final do dia, o Dev vai aprovar o PR e, gente...
</line>

<line speaker="A">
A não ser que a pessoa tenha muito contexto daquela tela ali, na maioria das vezes a pessoa não vai saber nem as telas, nem a regra de negócio que tinha.
</line>

<line speaker="A">
Na tela, tá? Então, só para trazer um ponto aqui, tá?
</line>

<line speaker="A">
para a gente pensar em soluções.
</line>

<line speaker="E">
E aí E aí Boa, eu fico com uma dúvida porque o Lemon Pie ele propõe ter uma estrutura ali de tela, né, que é baseado ali no base layout, então a gente fez ali o nosso layout customizado.
</line>

<line speaker="E">
Então, a ideia é que, a depender da regra de negócio de cada tela...
</line>

<line speaker="E">
A gente vai ligar ou a gente vai mostrar ou não mostrar determinadas coisas ali, né? Ah, vai mostrar ou não mostrar a navegação, ou o botão no footer, ou o componente que vai estar dentro do body ali e tal. Então, a ideia era mais...
</line>

<line speaker="E">
deixar as aplicações com essa estrutura já padronizada, mas com as regras de negócio definindo o que mostra, o que não mostra, dentro daquela estrutura, sabe? E aí, a minha dúvida é se, tipo, muda alguma coisa com essa...
</line>

<line speaker="E">
sabendo que as regras de negócio estão tudo meio misturado, ou fica meio separado? Ah, tá, tenho aqui essa estrutura, e aí, dependendo da regra que tenho, eu vou mostrar ou não mostrar esses componentes, e aí a gente pode seguir mais ou menos nessa linha para ir migrando, assim, sabe? É...
</line>

<line speaker="A">
Muda assim, Carol.
</line>

<line speaker="A">
Quando você muda mesmo com o mesmo pai, só que é mais de apresentação, muitas aplicações, aí depende de cada um estar num padrão diferente. Mas, por exemplo, quando eu clico no botão, ele chama uma chamada de API que recebe um dado e processa e apresenta uma nova ação na tela. Ou ele vai pular para uma próxima tela ou ele vai mostrar alguma coisa adicional. ... isso encapsulado num...
</line>

<line speaker="A">
Ponto específico, tem gente que liga ele diretamente no próprio componente, no onclick.
</line>

<line speaker="A">
Tem gente que clica, sei lá, faz uma série de regras diferentes. Então, assim, é esse pedacinho que conecta o componente com as regras de negócio que vai mudar o o comportamento. Isso É isso aqui, por exemplo, às vezes pode ser que você faça e não tem nenhum efeito, mas talvez em outro cenário ele vá lá e simula na tela para você, ou a gente vai lá e simula, cliquei no botão aqui, mostra outra tela, outro botão aqui, mas no final do dia não está chamando API, que deveria estar completando o evento, sabe?
</line>

<line speaker="F">
da migração.
</line>

<line speaker="F">
Neon.
</line>

<line speaker="E">
E então ele...
</line>

<line speaker="A">
Então...
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="E">
A gente deveria então fazer um por um, assim, e pegando aplicação por aplicação para entender como que a gente monta essa estrutura.
</line>

<line speaker="E">
Porque a ideia é a gente ter um padrão de montagem, né? Em vez de a regra de negócio ficar dentro do componente, por exemplo, vai ficar do lado de fora. Porque o componente só vai emitir o evento que ele já tem ali nativamente dele, ou coisas que a gente definiu ali com engenharia a respeito do segment, o que que emite, o que que não emite, sabe, o que vai chamar.
</line>

<line speaker="E">
E não deixar as regras de negócio dentro, porque eu acho que é isso que vai multiplicar os erros. A gente vai ter várias telas montadas de maneiras diferentes. E a ideia é a gente ter um padrão de montagem ali, para justamente ficar mais fácil da gente conseguir...
</line>

<line speaker="E">
fazer essas melhorias de design em si sem padronizar as telas.
</line>

<line speaker="E">
E aí é que mora a minha grande dúvida, assim, eu não sei como que a gente faria isso, sabe? Tipo, pegando na mão de cada squad, fazendo aos pouquinhos, ou fazendo algum template ali no monorrepo, sei lá, pra ter essa primeira estrutura e aí vai montando lá dentro, não sei como que seria a melhor forma, assim.
</line>

<line speaker="A">
É que depende da...
</line>

<line speaker="A">
Eu diria que ultimamente não está diferente só do DEC, a própria IA decide o que fazer, às vezes é uma operação tão simples, ela coloca dentro da própria instituição ali, olha, faz tal coisa, sabe? E dependendo da situação ela coloca até fora do processo. A gente contém meio que falta talvez um guia de...
</line>

<line speaker="A">
de...
</line>

<line speaker="A">
de como a IA deveria se comportar e com base nisso a gente observa como referência Mas no final do dia, eu tenho componentes React e dentro do React eu tenho vários componentes do LemonPy. Então é uma composição de composição de elementos.
</line>

<line speaker="A">
Então não dá pra fugir muito de uma grande separação. A gente consegue simplificar, mas não dá pra fugir de uma grande separação. O próprio react foi feito pra ser dessa forma caótica mesmo.
</line>

<line speaker="A">
Mas o que...
</line>

<line speaker="A">
O que eu faria, talvez, Carol, ela talvez pegasse uma única aplicação e você fazia um teste por conta própria.
</line>

<line speaker="A">
Sabe? Independente do fluxo automático, vocês têm que fazer esse teste por conta própria.
</line>

<line speaker="A">
Qual é o nível de complexidade que vocês sozinhos, usando o Opus, consegue fazer para fazer essa migração.
</line>

<line speaker="A">
Para depois a gente talvez pensar em automatizar o fluxo autônomo.
</line>

<line speaker="F">
É.
</line>

<line speaker="A">
Porque eu acho que vocês vão ter bastante dificuldade, dado o que eu conheço das nossas estruturas de aplicações front-end, tá?
</line>

<line speaker="A">
Não que o óculos não vá resolver, vai resolver, tá? Mas ela acha que seja o negócio que está todo mundo, como a gente imagina, assim, não, tá?
</line>

<line speaker="A">
E...
</line>

<line speaker="A">
E um outro ponto que eu ia sugerir Para mapearmos quais são as aplicações que temos usando o Design System T ou layout antigos, que precisariam estar no Lemon Pie E eu acho que a gente precisa descartar o que a gente está marcado para morrer.
</line>

<line speaker="A">
Isso deveria sair fora da lista de Leman Pai, sabe? Por exemplo, vou dar um aqui.
</line>

<line speaker="A">
Cara, qualquer coisa dentro do fluxo de alto X, ele iria morrer.
</line>

<line speaker="A">
Assim, eu não deveria gastar esforço para migrar ali, né?
</line>

<line speaker="A">
Então, estou dando um exemplo aí, mas qualquer coisa no fluxo de benefício.
</line>

<line speaker="A">
Cara, nada poderia morrer tudo, não deveria fazer nada.
</line>

<line speaker="A">
Né?
</line>

<line speaker="A">
O que sobra aqui, se for pensar? A gente tem aqui...
</line>

<line speaker="A">
Rome, que em certa forma uma parte deveria morrer, mas a migração de Rome não vai ser tão rápida quanto a gente imagina.
</line>

<line speaker="A">
B2B, Lead Form de Aquisys. Não sei, estou pensando nos grandes macros aqui, deve ter coisas menorzinhas aí.
</line>

<line speaker="A">
Então...
</line>

<line speaker="A">
Tem essas diferenças aí, tá?
</line>

<line speaker="F">
Sim.
</line>

<line speaker="A">
Não sei o quanto vocês ficaram nesse mapeamento, né, Carol?
</line>

<line speaker="E">
A gente fez um mapeamento aqui por repositório, né?
</line>

<line speaker="E">
Aí a gente conseguiu entender o que é cliente direto, o que é back-office, para ver o que está no Greenstone, o que vai para o Material, o que vai para o Lemon Pie, que pack está, e mais ou menos uma priorização ali que leva em consideração... Ah, você está instalado, você já está meio caminhão andado, sabe? Você está usando componente, esse tipo de coisa.
</line>

<line speaker="E">
mas ainda não batemos o martelo, assim, tipo...
</line>

<line speaker="E">
Por onde a gente começa, né? A gente tava pensando em pegar como piloto Rentals agora, né? Também conversa ali com o Raul também, por ser uma coisa menos prioritária, assim, um produto menos prioritário da Acreditas, que talvez tenha um fluxo que a gente consegue fazer com o Lemon Pie, pegar pequenas jornadas ali pra ir migrando, sabe? entender esse esforço. Mas talvez pode ser que seja outra squad o melhor caminho, assim, né?
</line>

<line speaker="E">
Não, mas o... Pra gente testar o fluxo, eu acho que pode ser essa, sabe? Se der zebra, vai ser uma zebra pequena. Menor, né? Vai ser um lugar pra aprendizado, sabe?
</line>

<line speaker="C">
responde a pergunta.
</line>

<line speaker="E">
Boa, eu tô dentro Sim.
</line>

<line speaker="A">
E aí Ah, que existe uma mudança de design em cesta antiga para o Lemon Pie, eu imagino que vai ter alteração de...
</line>

<line speaker="A">
visual de experiência, isso pode afetar drasticamente a conversão de marketing performance.
</line>

<line speaker="A">
Ali eu acho que é o caminho mais crítico, né?
</line>

<line speaker="A">
Ali qualquer milímetro que a gente altera o botão de lado, a pessoa já não clica mais.
</line>

<line speaker="E">
Mas o pessoal, rolou um piloto ali em Acquisition, não foi mudado para nova estrutura.
</line>

<line speaker="E">
A estrutura ainda, mas alguns componentes eles mudaram ali pro Lemon Pie e eles fizeram um AB, deixaram metade ali no Greenstone, metade no Lemon Pie e agora parece que eles já mudaram tudo pro Lemon Pie, porque teve uma conversão um pouquinho maior. Então a ideia é essa, né? Que seja um pouquinho só maior e já tá bom pra gente ir mudando, assim. Mas não foi pra estrutura toda, né? Foi só alguns elementos ali, então não sei como, que pé que tá.
</line>

<line speaker="A">
Outra sugestão que eu ia dar era alguma coisa voltada para autofim e C2C, né?
</line>

<line speaker="A">
Você também pode fazer, tá?
</line>

<line speaker="A">
Assim, não é tão crítico, Mas eu acho que talvez tenha um pouco mais de peso que Rental. Rental está até numa estrutura um pouco mais nova.
</line>

<line speaker="A">
Agora quando a gente pegar o Tufin e B2B, CXC, eu diria que você vai pegar um pouco mais de cenário de como é que está o real ou os componentes da Creditas.
</line>

<line speaker="A">
Porque são aplicações que já passaram por vários design systems.
</line>

<line speaker="F">
E lá é o pedido também, né?
</line>

<line speaker="C">
E aí E pensando nessa questão de padronização e tal, É...
</line>

<line speaker="C">
Tipo, as ODS que a gente tem...
</line>

<line speaker="C">
criadas até agora. A gente tem alguma de front-end? Alguma coisa, tipo...
</line>

<line speaker="C">
algum direcionamento para...
</line>

<line speaker="C">
A estrutura deve ser assim, ou deve seguir tais guardrails, alguma coisa desse tipo, Obrigado.
</line>

<line speaker="A">
Não.
</line>

<line speaker="A">
A gente tem coisas diferentes, mas está um pouco mais...
</line>

<line speaker="A">
alto nível, muito a nível de organização do projeto, em termos de estrutura de bibliotecas, o que pode e o que não pode fazer em termos de acessos.
</line>

<line speaker="A">
Mas a nível de componentes muito baixos assim, a gente não tem treinamento em si.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Eu nem sei...
</line>

<line speaker="A">
Por onde começar, meu medo é ser uma DR muito baixo nível, Não sei, tem que pensar de uma forma aí. Eu acho que teria que ter um fórum de front-end pra gente conseguir bater no martelo.
</line>

<line speaker="A">
A fronteira tende a ter bastante tretas de padronização.
</line>

<line speaker="F">
Não, beleza.
</line>

<line speaker="A">
Vai levar os palinhos para puxar, tá?
</line>

<line speaker="F">
É... Acho que nós...
</line>

<line speaker="C">
É, acho que não invalida o teste que a gente vai fazer com o Raul ali, talvez, mas para seguir essa...
</line>

<line speaker="C">
Essa migração talvez valha a pena, né? E acho que a gente pode até propor isso, Carol.
</line>

<line speaker="C">
Eu puxo isso contigo.
</line>

<line speaker="C">
o início né mas aí vai ter que ser a tribo de front-end para discutir junto ali.
</line>

<line speaker="E">
Boa. E o Raul que tá na frente de alto também, então de repente a gente troca uma ideia ali pra ver o que que fica mais fácil pra gente pegar de...
</line>

<line speaker="E">
De piloto?
</line>

<line speaker="E">
E, de repente, envolve alguém de front-end também para dar uma olhada em como que a gente vai fazer.
</line>

<line speaker="F">
Uhum.
</line>

<line speaker="A">
E aí, Carol, depois se você puder compartilhar comigo a lista que vocês têm mapeado com priorização no repositório.
</line>

<line speaker="E">
Eu mandei aqui um link do Confluence, aí você pode dar uma olhadinha aqui.
</line>

<line speaker="A">
Eu posso dar um chute.
</line>

<line speaker="E">
Aqui no chat.
</line>

<line speaker="A">
Ah tá, achei aqui.
</line>

<line speaker="A">
Depois eu dou uma olhada e dou uns pitacos aqui.
</line>

<line speaker="E">
Beleza.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
Aí seguindo no fluxo aqui...
</line>

<line speaker="C">
de abertura Aí, Matheus, em que pé que a gente está em relação à questão do...
</line>

<line speaker="C">
Vou back up a mic.
</line>

<line speaker="G">
Boa. Semana passada eu troquei a ideia com a Faleon, para entender como é que ele funciona, O rollback automático que está no Corinthians ali.
</line>

<line speaker="G">
para ver se a gente conseguia utilizar isso aqui no nosso lado.
</line>

<line speaker="G">
E aí ele me passou ali como é que é feito, então eu fiz uns testes com ele ali.
</line>

<line speaker="G">
E aí, até conversei com vocês ali pra saber qual reporte poderiam utilizar pra piloto, né?
</line>

<line speaker="G">
pra ver isso, e aí eles deram a ideia de usar o próprio Key Então, já comecei a configurar ele ali. Na sexta, eu subi uns PRs para ele.
</line>

<line speaker="G">
para configurar a questão do...
</line>

<line speaker="G">
De fazer o rollback mesmo, a configuração do rollback ali.
</line>

<line speaker="G">
E aí hoje eu estou trabalhando no Harness em si para fazer os posts. Então, como funciona o Harness? Ele vai verificar os logs do Datadog.
</line>

<line speaker="G">
O que validasse aquilo ali foi o PR que subiu, né?
</line>

<line speaker="G">
Que boa, não?
</line>

<line speaker="G">
E aí, caso tenha sido quebrado, ele vai fazer esse rollback.
</line>

<line speaker="G">
Então a ideia é fechar a M1 hoje, que é reconhecer as histórias, ver essas lexas avulsas, e aí começar já a parte do comentar o veredito no PR. Então, a ideia hoje é fechar essa parte de comentar o veredito no PR ali, para o rollback automático, então ele comenta sim. Ele não vai fazer ainda o rollback, mas ele já vai comentar a forma que vai ser feito, se não está para ser feito o rollback.
</line>

<line speaker="G">
Pode falar, Jánus.
</line>

<line speaker="D">
Não pode concluir, mano.
</line>

<line speaker="G">
Ah, boa. E aí é sugerir pelo opt-in do IHUNK. Então, ele vai sugerir mas não vai fazer o roberto direto no workflow. A ideia dessa semana é isso. Se tiver tempo já é adicionar na parte do bug fix e criar a main depois o reverte, então voltar ali para a main depois do reverte, fazer o premerge e as decisões nossas ali você cobrar e registrar isso. para os times atualizarem seus repositórios ali.
</line>

<line speaker="G">
Acho que para essa semana dá para fechar tudo aqui, essa parte do rollback.
</line>

<line speaker="D">
É o ponto que eu ia falar que é só do X, é porque o fluxo de deploy dele ali...
</line>

<line speaker="D">
A gente faz um merge na main E o automático é para staging.
</line>

<line speaker="F">
Uhum.
</line>

<line speaker="D">
Então, tipo assim, se ele ficar avaliando logs de produção, aquela fit específica não vai estar lá. Mas eu acho que, tipo assim, pra teste, você pode subir uma massa de PR lá, que aí você vai conseguir validar esse reverte.
</line>

<line speaker="G">
Então, eu até vi isso no Q, eu deixei mapeado aqui, e aí a gente vai testar a distante por enquanto. justamente pra não dar problema de prod direto, subir prod quebrado, a gente vai testar em stage, até porque o...
</line>

<line speaker="G">
A gente tem o passo antes ali do Hyper-V, que é o...
</line>

<line speaker="G">
Eu sei que você vai muito bom.
</line>

<line speaker="G">
Preview? Não, não o preview, aquele que... É, o preview, que é o ambiente preview que a gente mantém, que é o...
</line>

<line speaker="G">
o staging tem conta, ele sobe para o staging.
</line>

<line speaker="G">
Então dá para pegar por staging e testar por ali para fazer o rollback direto de staging. Então eu deixei essas duas opções, tanto de prod quanto de staging, para ele fazer essa validação antes no staging, caso seja quando for para o staging ele valiar o staging, quando for para o prod ele vai validar o prod também.
</line>

<line speaker="G">
Mas o disparo nunca é feito de forma sozinha, ele sempre vai aparecer igual aparece hoje, depois que o babysitter roda ele aparece ali o comando para rodar o Takeover, né? Stage em Takeover. Também, depois o Fiolio aparece ali pra rodar. Uma sugestão pra pessoa rodar ali o...
</line>

<line speaker="G">
o Hyper-Q Aralito.
</line>

<line speaker="A">
E aí E aí E aí E aí E aí E aí Eu disse aqui...
</line>

<line speaker="A">
Complexo.
</line>

<line speaker="A">
Então, a gente vai lá, pega o nosso repositório, liga o autoropec, tá? Só que...
</line>

<line speaker="A">
Acho que ele não precisa executar o comando auto-rollback, ele pode só ler diretamente em prod o resultado e...
</line>

<line speaker="A">
e salvar no próprio log do workflow Depois eu uso o Opus e vejo os dados de produção diretamente.
</line>

<line speaker="A">
Isso eu já disse, porque assim, a gente não está falando aqui que ele deu...
</line>

<line speaker="A">
fez o auto merge e foi feito o rollback No final do dia é um PR que o desenvolvedor já está mandando.
</line>

<line speaker="A">
Ele já iria para uma produção igual.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="A">
Então, se eu ligar o Auto Hold Back hoje, se eu ligar hoje para 100% dos repositórios, não afeta nada, né gente?
</line>

<line speaker="F">
Ah tá, então beleza.
</line>

<line speaker="A">
Eu só vou levar ele 100% reposicionado porque vai gerar bastante cuidado para a gente ter que consumir dados depois, tá?
</line>

<line speaker="A">
Mas daria para ligar tranquilamente para uns 10, 20 repositórios que tem bastante volumetria de PRNSTAR.
</line>

<line speaker="F">
Uhum.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
e já joga em outra opção.
</line>

<line speaker="H">
E aí Se eu fizer essa sugestão de rollback, tipo um shadow mode assim, tipo, vai pegar o log, só que não vai decidir dar o rollback.
</line>

<line speaker="A">
Tchau, Gui.
</line>

<line speaker="A">
Boa noite, gente.
</line>

<line speaker="A">
Isso, isso, não descreva o .robec porque a gente tem que calibrar as métricas ainda.
</line>

<line speaker="A">
E aí A gente está coletando e o próprio resultado pode ser salvo no próprio log do próprio workflow. Depois usa o O Opus, para ser solicitado, E ver as informações, né? A gente pode até pegar o próprio Opus para pegar essas 10 aplicações e olha.
</line>

<line speaker="A">
Acesse o Datadog dessas 10 aplicações aqui e crie métricas de anomalias ou de, sei lá, problemas que precisa dar rollback para ser consumido pelo processo.
</line>

<line speaker="G">
Aí um ponto, Aurélio.
</line>

<line speaker="G">
O disparo ficaria pelo lado do desenvolvedor?
</line>

<line speaker="G">
Ele dispararia.
</line>

<line speaker="G">
desse comando para ele validar isso, pegar os dados, porque sim, o fluxo seria após...
</line>

<line speaker="G">
o PR está apto a ser mediado, no caso, depois que for mediado, ele faz esse rollback.
</line>

<line speaker="G">
que é como funciona hoje o rollback ali do... Eu até testei com o Rafael ali do Clititas Demo.
</line>

<line speaker="G">
que é nas actions do GitHub que ele faz o rollback.
</line>

<line speaker="G">
Hoje teria que fazer o merge, fazer o deploy e aí nas actions, meio que o cloud ficaria em...
</line>

<line speaker="G">
como é que observam aquele evento.
</line>

<line speaker="G">
e se rodam o carro.
</line>

<line speaker="G">
Então nesse caso, você acha que seria válido já levar isso para uma action, para algum lugar?
</line>

<line speaker="G">
no repositório, não sei se seria um repositório certo, um projeto em si, mas como que a gente ia Deixar pra ele ficar rodando meio que em shadow ali Sem que a pessoa disparasse Porque esse é o problema que eu vejo hoje.
</line>

<line speaker="A">
É que assim, teoricamente a gente consegue, teoricamente não, na prática a gente consegue apresentar o rollback automático.
</line>

<line speaker="A">
E isso não afeta ninguém em nenhum time.
</line>

<line speaker="F">
Então, não precisamos usar o IA para isso também.
</line>

<line speaker="A">
Tá, perfeito.
</line>

<line speaker="A">
Não, não precisa, não tem A aqui nesse processo, sabe?
</line>

<line speaker="F">
Atenção.
</line>

<line speaker="F">
Determinismo.
</line>

<line speaker="A">
Ela tem a... O hallback aqui é puramente determinístico, tá?
</line>

<line speaker="A">
E aí é...
</line>

<line speaker="A">
A gente liga 10 repositórios nesse processo, É...
</line>

<line speaker="A">
A gente...
</line>

<line speaker="A">
Ajusta a action do clear data, que ela está fazendo ping no datadog.
</line>

<line speaker="F">
Sim.
</line>

<line speaker="A">
Ela está fazendo ping do Datadog e pegando metrics de problemas.
</line>

<line speaker="A">
Nessa que ele tá dando ping aí, né? Ele pega aí...
</line>

<line speaker="A">
cospe o resultado no próprio workflow mesmo, sabe?
</line>

<line speaker="A">
E deixa ele ali. Só que...
</line>

<line speaker="A">
Se ele detectar que tem alguma anomalia, alguma coisa, simplesmente ele só vai encerrar o fluxo do workflow com sucesso, como se tivesse deploy de sucesso.
</line>

<line speaker="A">
Ele não vai dar rouba aqui hoje.
</line>

<line speaker="F">
E aí E aí Entendi.
</line>

<line speaker="A">
Ele só está fazendo, segurando a sessão e monitorando, né?
</line>

<line speaker="A">
Isso a gente consegue liberar aí umas ideias que não vão afetar ninguém, não precisa comunicar a ninguém, porque teoricamente não muda nada na vida de cada um.
</line>

<line speaker="A">
E eu não preciso de uma IA acompanhando e monitorando isso aqui, tá? Você pode deixar rodando, por exemplo, uma semana.
</line>

<line speaker="A">
em 10, 20 repositórios, analisar o resultado e lá na sexta-feira, olha, Pega todos os workflows desses 10 repositórios aqui em produção e agora analisa o processo de rollback que foi executado ali. Você pode, da sua máquina, você só como o time que está gerenciando, Esse processo é analisar os logs e ver como melhorar o processo. Mas a gente não precisa comunicar ao time, o time não precisa fazer nada.
</line>

<line speaker="A">
E nesse aí você consegue ter autonomia para ir testando e validando o que faz sentido e o que não faz sentido, sem avisar o time.
</line>

<line speaker="F">
Ficou até mais simples. Eu estava fazendo...
</line>

<line speaker="A">
O que eu acho que precisa só, tá?
</line>

<line speaker="A">
É que eu acho que lá na...
</line>

<line speaker="A">
A ex do núcleo, que o...
</line>

<line speaker="A">
que o Rafa fez, tá? Eu acho que não tem um...
</line>

<line speaker="A">
uma propriedade para habilitar o rollback em Shadow Mode Não me lembro se tem uma, tá?
</line>

<line speaker="F">
Obrigado.
</line>

<line speaker="F">
Tem...
</line>

<line speaker="A">
Tá, se tiver melhor, mas se não tiver é só abrir o page lá para criar, sabe?
</line>

<line speaker="F">
Mas...
</line>

<line speaker="G">
Mas eu acho que...
</line>

<line speaker="G">
É, então, eu não vou saber de cabeça, mas eu acho que tem.
</line>

<line speaker="A">
E aí a gente ganha dinheiro.
</line>

<line speaker="G">
O único ponto que ele até me falou lá, que isso aí teria que ver...
</line>

<line speaker="G">
Ele até marcou você no hotread ali, no...
</line>

<line speaker="F">
Adeus.
</line>

<line speaker="F">
Ele tinha marcado numa dread.
</line>

<line speaker="G">
com você também, no canal Tempo e Rollback Automático.
</line>

<line speaker="G">
que era de criar...
</line>

<line speaker="G">
o canal no Slack para cada time. Porque hoje, como funciona? Hoje, quando você roda o comando aqui, você passa o comando, ele espera um canal que você configura ali no o arquivo, mas ele pede no Action ali para você configurar qual que é o canal que aquele bot vai, que o bot do Git, que ele vai disparar ali para...
</line>

<line speaker="G">
que é a questão ali do status do deployer.
</line>

<line speaker="G">
E aí tem até esse ponto que aí já foi também, como a gente faria isso? Porque foi até um ponto que eu até conversei com ele, que assim, Como isso vai ser de vários repositórios, a gente teria que ter um canal para vários times ou cada time, cada repositório ter o seu canal ali.
</line>

<line speaker="A">
Não, não.
</line>

<line speaker="A">
Eu vou responder a uma pergunta que eu abri o seu país.
</line>

<line speaker="A">
E eu comentei que a gente não vai colocar o canal por time, tá?
</line>

<line speaker="A">
Cara, vai ser caótico esse processo, né?
</line>

<line speaker="A">
O que a gente vai fazer é usar o catálogo resource ali que tem a estrutura de time tanto no GitHub já quanto nas aplicações.
</line>

<line speaker="A">
E a gente vai criar a roupa dos times do Slack automaticamente.
</line>

<line speaker="F">
Então, vai...
</line>

<line speaker="A">
É.
</line>

<line speaker="A">
Aí a gente vai ter um canal só, tá?
</line>

<line speaker="A">
A gente vai ter um canal só.
</line>

<line speaker="A">
E nesse canal a gente vai abrir, olha só, tal repositório de rollback e a gente vai marcar o arroba do time que precisa resolver isso ali, tá? Porque, assim, a gente imagina que esse negócio não deve acontecer com tanta frequência.
</line>

<line speaker="F">
Legenda por Sônia Ruberti Sim.
</line>

<line speaker="A">
Se criar 20 canais assim, a gente tem 500 aplicações aqui.
</line>

<line speaker="A">
tenho 20 e poucos times, ou seja, eu tenho 20 times de cadastro para gerenciar.
</line>

<line speaker="A">
O time usa um canal. Daqui a dois meses, criam um canal diferente porque mudou uma letra do nome do squad.
</line>

<line speaker="F">
Obrigado.
</line>

<line speaker="A">
Certo?
</line>

<line speaker="F">
Entendi.
</line>

<line speaker="A">
E tá rolando um rollback a cada dois meses. A galera nem vai lembrar que tem que mudar o nome do canal. Então sim, vai ser caótico em termos de governança.
</line>

<line speaker="F">
Perfeito.
</line>

<line speaker="F">
Tchau.
</line>

<line speaker="A">
esse canal, tá?
</line>

<line speaker="F">
É isso aí.
</line>

<line speaker="G">
Isso foi até um ponto que a gente estava conversando lá no dia, como é que a gente ia fazer isso.
</line>

<line speaker="A">
Eu vou fazer isso essa semana, tá? Pra deixar a criação dos arrobas, do Slack, tá?
</line>

<line speaker="G">
Que foi justamente onde surgiu esse ponto. A gente vai ter lá um grupo com todo mundo e aí tem o time de app que praticamente não tem rollback.
</line>

<line speaker="G">
Aí vai ter um time de...
</line>

<line speaker="G">
de outro squad que tem goleback.
</line>

<line speaker="G">
Não vou falar que tem roberto direto, mas com mais frequência.
</line>

<line speaker="G">
E aí a gente falou assim, pô, time de Apple, mas a gente não tinha pensado nisso ali, de marcar o nome do time.
</line>

<line speaker="G">
as pessoas ali com o nome do time.
</line>

<line speaker="A">
Isso, é o que a gente tem agora, com o SpecAwner e o catálogo tudo amarrado.
</line>

<line speaker="G">
Eu acho que é assim que fica.
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
Uhul.
</line>

<line speaker="G">
É aqui, fica mais fácil.
</line>

<line speaker="A">
Eu sei exatamente quem que eu deveria notificar, né?
</line>

<line speaker="G">
que a gente não precisa ter esse...
</line>

<line speaker="G">
quantidade grande de caralho e foi o que você falou também.
</line>

<line speaker="G">
E até o ponto que a gente teve que falar como é que a gente ia fazer, porque da manutenção nisso tudo, ficaria com cada time. E aí foi exatamente isso. Se amanhã muda uma parada no time, se o time desfaz e deixa de ser...
</line>

<line speaker="G">
Uma squad vira outra que separa esses times, as pessoas continuam sendo marcadas ali.
</line>

<line speaker="G">
E acho que agora fazendo assim com o designers fica mais fácil porque se mudar vai mudar ali na hora que for mudar as pessoas ali já muda as pessoas daquele time ali e eles já recebem a notificação.
</line>

<line speaker="G">
Mas perfeitamente.
</line>

<line speaker="A">
Tá?
</line>

<line speaker="A">
É, aí eu acho que essa é a questão, cara. O Roberto aqui a gente manda para a produção e eu rodo até aí, tá? A gente pode colocar mais uma ideia ali, tá? Mas é...
</line>

<line speaker="A">
Eu acho que a gente não precisa ficar rodando muito em Shadow Mode e em Stage. Colocamos isso em produção porque isso não vai mudar nada e a gente coleta resultados mais rápido sobre isso.
</line>

<line speaker="G">
Tá.
</line>

<line speaker="G">
Tá. Tá, perfeito.
</line>

<line speaker="A">
E não precisa envolver a gente em vida espontânea, não precisa de gente de espécie.
</line>

<line speaker="G">
É.
</line>

<line speaker="F">
que isso era um ponto que eu tinha também, porque assim, o Dani tinha até falado no passado ali, pra usar o GI Communication, acho que é o que você falou, né?
</line>

<line speaker="F">
Conversational Agents. É, Conversational Agents, quer dizer.
</line>

<line speaker="G">
E aí a gente tinha pensado, se for usar esse, só que aí tem que comunicar o time, tem que ficar com as pessoas, mas com esse modo aí a gente consegue rodar, sem precisar comunicar o time.
</line>

<line speaker="A">
Isso, é isso.
</line>

<line speaker="G">
A gente vai só colher isso.
</line>

<line speaker="A">
A gente comunica o time depois que a gente validar o processo inteiro, tá? E a gente fala, não, a partir desse momento, agora, esse repositório Ele realmente vai fazer o rollback se falhar Aí a gente pega isso ali Mas aí eu já tenho todo o fluxo azeitado aqui, né?
</line>

<line speaker="F">
Perfeito.
</line>

<line speaker="A">
Não precisa envolver o time no momento que é tão precoce ainda, né?
</line>

<line speaker="G">
Está perfeito.
</line>

<line speaker="F">
Boa. É, com isso aí a gente ganha um leque de possibilidades de repositórios. Tipo...
</line>

<line speaker="C">
A gente pode pegar répls que realmente trafegam muito dado, muita...
</line>

<line speaker="C">
Daqui a só, nisso.
</line>

<line speaker="G">
É até bom ter dados mais críticos, repositórios que dá para fazer um levantamento para ver quais repositórios precisaram fazer rollback e a gente conseguir colher esses dados ali que mais precisam ali.
</line>

<line speaker="A">
E aí...
</line>

<line speaker="G">
que alguém tinha que usar o QI para fazer esses testes, a gente sentia sobre o IPR quebrado.
</line>

<line speaker="G">
justamente para ver o que rodou ali.
</line>

<line speaker="G">
Mas com isso a gente não precisa subir PR quebrado de nada.
</line>

<line speaker="F">
Sim. Você quer falar aí, olha?
</line>

<line speaker="A">
Bom...
</line>

<line speaker="A">
O classificador de risco vai entrar aqui nesse processo do rollback, tá? Para vocês terem uma...
</line>

<line speaker="A">
Uma...
</line>

<line speaker="A">
No santo.
</line>

<line speaker="A">
Vê.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
O rollback automático não vai, por si só, liberar o merge automático de todos os pairs. E tipo, aí tem o classificador de risco antes, que ele vai determinar se o PR pode ser mergeado ou não.
</line>

<line speaker="A">
E aí é...
</line>

<line speaker="A">
E...
</line>

<line speaker="A">
Tipo, se o PR estiver tocando em workflow do GitHub, estiver tocando em CodeAuth, coisas que são propriedade do time, a gente sempre vai precisar de uma aprovação humana.
</line>

<line speaker="A">
E aí é...
</line>

<line speaker="A">
Tudo que for diferente disso, não só isso, mas algumas outras questões de segurança.
</line>

<line speaker="A">
a gente vai precisar da aprovação humana, tá?
</line>

<line speaker="A">
Só para a gente deixar claro aqui que não seriamente a gente vai botar o Auto Merge padrão a partir de agora, O rollback não, isso vai resolver 80% dos PRs que a gente tem, tá? Mas, por exemplo, eu não posso deixar um agente, né?
</line>

<line speaker="A">
É autônomo modificar as próprias regras de Bairro de Rio que ele tem.
</line>

<line speaker="A">
Então, se ele tentar fazer qualquer coisa nesse processo, eu preciso de aprovação humana.
</line>

<line speaker="A">
Se ele tentar liberar acesso ao endpoint, vou remover permissivamente o endpoint. F\*\*\*!
</line>

<line speaker="A">
Revisou, mano? Vai.
</line>

<line speaker="A">
Então tem algumas regrinhas aí que a gente precisa determinar que é...
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
que o agente não tem autonomia, né? Então por isso que a gente está colocando esse classificador de risco aí, tá?
</line>

<line speaker="F">
Boa.
</line>

<line speaker="C">
É uma dúvida de como está esse ponto, que eu vi lá até que você compartilhou um estudo preliminar e o Aleph também...
</line>

<line speaker="C">
Perguntou alguns pontos lá, se ele pode contribuir também.
</line>

<line speaker="C">
A gente ainda está...
</line>

<line speaker="C">
calibrando, eu estou entendendo, né? O classificador ali, né? Tipo, Teve uma leva de estudos, tipo, de...
</line>

<line speaker="C">
É tráxio e usolina e tal.
</line>

<line speaker="C">
Só que aí gerou alguns findings aí, tipo, agora...
</line>

<line speaker="C">
Está aí na parte de calibração mesmo, dessa classificação antes de...
</line>

<line speaker="C">
fazer uma nova leva de análise.
</line>

<line speaker="A">
Isso, eu deixei rodando com a primeira análise, nessa primeira análise girou uns 2000 PRs aí, tá com a análise.
</line>

<line speaker="A">
A volumetria de PR está bem alta, está faltando 6%.
</line>

<line speaker="A">
Eu encontrei alguns pés Que era para ser classificado como bloqueantes, mas eles não foram bloqueados. Tá?
</line>

<line speaker="A">
que era, por exemplo, o PERS que estava modificando a configuração do Clínicas, que estavam alterando a configuração do Kong, que era arquivo YEMO, de regra ele estava dizendo que ele podia emergir, mas na verdade ele não pode, porque Eu estou alterando o meu relacionamento com a produção, né?
</line>

<line speaker="A">
Então, aí eu calibrei os novos PEFs, porque nesse momento eu estou fazendo só a análise de quais são os tipos de PEFs que são proibidos, ou tipo de estruturas básicas.
</line>

<line speaker="A">
E aí com esse aí Eu estou gerando essa amostra, estou usando o próprio óculos para analisar se faz sentido ou não.
</line>

<line speaker="A">
Só que eu ainda estou dependendo da liberação do Type Safe Ali pela...
</line>

<line speaker="A">
Pela Jalim.
</line>

<line speaker="A">
Para eu conectar no Recoste Online, para quê? Aí eu vou para a parte agora não determinística.
</line>

<line speaker="A">
né Uma vez que ele fez a classificação, eu vou pegar todo o TIF do PR.
</line>

<line speaker="A">
Vou mandar para o typesafe com algumas instruções do tipo...
</line>

<line speaker="A">
Cara, esse PR altera alguma coisa relacionada à segurança da aplicação? Tipo, ele está alterando regras de permissoramento?
</line>

<line speaker="A">
Ele está alterando o tipo de autenticador ou autorizador? Se estiver fazendo isso, ele deveria rejeitar? O PR está alterando alguma coisa relacionada a...
</line>

<line speaker="A">
A esquima Ávora, puta da esquima Ávora, eu não posso permitir alto-médio.
</line>

<line speaker="A">
Ah, o cliente removeu um campo da API. Cara, não posso remover. Então eu vou pegar isso aí, mandar para o typesafe e ele vai gerar uma segunda classificação.
</line>

<line speaker="A">
Com base nisso aí, a gente consegue já começar a rodar os primeiros pilotos hoje.
</line>

<line speaker="A">
Não como Shadow Molder, mas como realmente liberação mesmo.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
O Type Safe já foi liberado pelo Team Security, agora está com compras, estou esperando compras finalizar a...
</line>

<line speaker="A">
Finalizar a contratação e depois eu dependo do time de Latia Lerim, do time de Iá.
</line>

<line speaker="A">
é liberar isso lá para habilitar isso no O correco é só um laser, tá?
</line>

<line speaker="A">
O request live já está pronto, já está esperando o resultado.
</line>

<line speaker="A">
Tá.
</line>

<line speaker="A">
Já está lá, com o LightLM conectado.
</line>

<line speaker="A">
Só que tá desligado e aí é...
</line>

<line speaker="A">
Para fazer o que eu te posto.
</line>

<line speaker="F">
Uhum.
</line>

<line speaker="A">
Eu diria que umas duas semanas ainda, tá?
</line>

<line speaker="A">
Completa pra gente ter isso.
</line>

<line speaker="F">
Não, beleza.
</line>

<line speaker="F">
Vou pegar como é que tá.
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Aí pra essa semana também, na quarta-feira a gente tem...
</line>

<line speaker="C">
aquela agenda com a comunidade, né? De project tech ali...
</line>

<line speaker="C">
falar do Harness, de outros...
</line>

<line speaker="C">
coisas aqui que a gente tem feito. Eu tinha conversado contigo, né, Aleph? Talvez a gente usar essa semana, a gente fez bastante evoluções no X.
</line>

<line speaker="C">
Acho que a gente pode fazer mais uma rodada.
</line>

<line speaker="C">
E não só de apresentação, mas de...
</line>

<line speaker="C">
trazer alguns exemplos, uns use cases.
</line>

<line speaker="C">
Talvez a gente pode até...
</line>

<line speaker="C">
Vê com...
</line>

<line speaker="C">
Algum Levit, algum time, tipo...
</line>

<line speaker="C">
que tá usando bastante, né, tipo os PS que tão, sei lá, tem time que tá todos os PS que tão passando pelo X já E...
</line>

<line speaker="C">
A gente pegar algum relato deles, alguma coisa desse tipo?
</line>

<line speaker="C">
Mas, enfim, o papo seria para falar do Chico, na quarta-feira.
</line>

<line speaker="D">
Não, boa, faz sentido.
</line>

<line speaker="D">
pensando em passar mais pelo...
</line>

<line speaker="D">
Como está lá, né? Que eu acho que tem...
</line>

<line speaker="D">
algumas pessoas que ainda não instalaram nos repos E talvez mostrar os comandos ali, o fluxo, e a gente pode adicionar isso aí também.
</line>

<line speaker="C">
Esse ponto de falar é tão...
</line>

<line speaker="C">
Ele está com a hora, ele está aqui.
</line>

<line speaker="C">
Foi até uma provocação do Thiago, assim, tipo, ah, por que a gente não força um opt-in das coisas, ao invés de, tipo, esperar...
</line>

<line speaker="C">
a galera adotar e tal. No caso do XI, por exemplo, que é a revisão de código, Não é o caso do Arnes, né? Tipo, a gente não tá... sei lá, moldando como deve trabalhar, né? No caso do XI, é uma revisão de código que a gente entende que deve ser o padrão, em vez de eu exacurando e tal. Seria muito problemático a gente forçar um...
</line>

<line speaker="C">
uma instalação do filme em todos os reposativos. E o que você não sabia do Sanchez? O Sinan, que é o nosso colega da UFAR.
</line>

<line speaker="A">
Não, eu só falei, inclusive eu já falei isso já no meu atleta, tá?
</line>

<line speaker="A">
Eu acho que a gente não tem que pedir opt-in do time não, tá?
</line>

<line speaker="I">
Obrigada.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Eu acho que, a gente já está falando uma trádia ali, por mim eu ligaria em tudo, de uma vez só.
</line>

<line speaker="I">
E aí Obrigada.
</line>

<line speaker="A">
O Evandro trouxe um ponto ali.
</line>

<line speaker="I">
E aí, tá?
</line>

<line speaker="I">
Não. Não.
</line>

<line speaker="A">
Vamos ligar por fase, gosto e até ruído, né?
</line>

<line speaker="A">
Obrigado.
</line>

<line speaker="C">
Olha o estágio, olha o áudio.
</line>

<line speaker="F">
A desculpa.
</line>

<line speaker="F">
Obrigado.
</line>

<line speaker="A">
Valeu.
</line>

<line speaker="A">
Mas assim, eu acho que é... Gente, gera uma lista e olha...
</line>

<line speaker="A">
Vamos ligar de todos os repositórios Tier 3, Tier 2 e Tier 1?
</line>

<line speaker="A">
Só para sair, eu habilito isso em todos os repositórios, de uma vez só.
</line>

<line speaker="F">
É, por mim, podia ser que eu...
</line>

<line speaker="A">
A gente não precisa comunicar, a gente pode mandar um aviso para o pessoal, mas não ficar comunicando individualmente e nem pedindo para as pessoas aceitarem ou não.
</line>

<line speaker="C">
É por mim ativava pra tudo, só Tier 0 que eu não sei se compensa ou não.
</line>

<line speaker="C">
Sim, também.
</line>

<line speaker="D">
Então...
</line>

<line speaker="D">
Eu acho que o X no começo ele tava comentando muito, eu acho que você já reduziu bem Ele ainda comenta, mas acho que a fricção está melhor.
</line>

<line speaker="D">
E o meu ponto seria mais por custo.
</line>

<line speaker="D">
Se a gente avaliar aqui...
</line>

<line speaker="D">
que é tranquilo, porque é mais simples do que eu acho que o Aurélio fazer o que ele tem que fazer, né? De atualizar todos. É só mudar Certo.
</line>

<line speaker="A">
Eu ia fazer um comitê em cada repositório.
</line>

<line speaker="D">
Para todo mundo a gente só muda o default do key ali para ativo. E aí todo mundo que já estiver instalado já começa a usar.
</line>

<line speaker="C">
É, questão de custo, com certeza vai ter um impacto ali. Provavelmente vai forçar a gente a ter que otimizar mais o X ali com...
</line>

<line speaker="C">
modelos mais baratos, mais otimizados, coisas desse tipo.
</line>

<line speaker="C">
Mas...
</line>

<line speaker="C">
Não acho que deveria ser algo a gente...
</line>

<line speaker="C">
Focar antes do problema acontecer.
</line>

<line speaker="A">
Quanto aos...
</line>

<line speaker="I">
Ficou?
</line>

<line speaker="A">
Quantos consertos repositórios estão habilitados hoje?
</line>

<line speaker="A">
Até mais.
</line>

<line speaker="C">
A nível de dispositórios...
</line>

<line speaker="C">
O Alisson pode pegar, mas cerca de 50% dos PRs de novembro passaram pelo X.
</line>

<line speaker="A">
Isso não significa repositórios.
</line>

<line speaker="I">
Isso.
</line>

<line speaker="I">
Obrigada.
</line>

<line speaker="C">
Obrigada.
</line>

<line speaker="A">
A gente tem uns 20% de repositório que é responsável por quase 80% dos packs.
</line>

<line speaker="C">
É.
</line>

<line speaker="D">
Lembrando assim de cabeça, me parece que é tipo 100 repositórios que estão habilitados.
</line>

<line speaker="D">
E...
</line>

<line speaker="A">
É, tudo que tá usando ela dó.
</line>

<line speaker="D">
ativos assim Boa, creio que seja isso.
</line>

<line speaker="A">
Porque toda vez que eu habilito ela dó, eu habilito o X junto.
</line>

<line speaker="D">
E eu acho que ativo pelo que eu pedi o Claudio para me mostrar, ali tem uns 600 repositórios que tiveram PRs no último mês.
</line>

<line speaker="A">
Se quiser a gente pode fazer o seguinte, até para não dar um boom de uma vez só, eu posso ligar todos os tiers 3.
</line>

<line speaker="A">
essa semana.
</line>

<line speaker="A">
Tá.
</line>

<line speaker="A">
Hoje na verdade, na quarta eu habilito todos os Tier 2.
</line>

<line speaker="A">
Tá?
</line>

<line speaker="A">
E aí, na segunda-feira que vem, durante o impresso, eu habilito todos os tiempos.
</line>

<line speaker="A">
Talvez não dá uma subida uma vez, aí a gente descobre que o "x" começa a travar.
</line>

<line speaker="I">
Isso, tem isso também.
</line>

<line speaker="A">
Os pods não estão aguentando e aí vocês tem que ficar correndo para resolver o problema.
</line>

<line speaker="I">
Show de bola.
</line>

<line speaker="A">
Sabe?
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
Só para precaução aí.
</line>

<line speaker="G">
Não, concordo com isso.
</line>

<line speaker="A">
O que você acha?
</line>

<line speaker="A">
Pode ser...
</line>

<line speaker="C">
Não pode ser.
</line>

<line speaker="I">
Minado.
</line>

<line speaker="C">
Aí é provável que surja bastante backlog pro Fiei.
</line>

<line speaker="I">
Com aprendizados.
</line>

<line speaker="A">
Tá, eu vou fazer isso então, tá?
</line>

<line speaker="A">
Então, eu habilito o Tier 3 hoje, aí quarta-feira eu habilito o Tier 2 e na segunda-feira eu habilito o Tier 1, tá? Aí o Tier 0 a gente conversa depois se fala a pergunta, tá?
</line>

<line speaker="C">
É porque é pouquíssimo PR que rola no T-Rezerv também aí.
</line>

<line speaker="C">
Eu acho que não...
</line>

<line speaker="C">
Onde vai gerar mais valor vai ser T2 e 1.
</line>

<line speaker="A">
É, é Kong e Tia Zero.
</line>

<line speaker="A">
Eu vou ver o que eu tenho que pegar.
</line>

<line speaker="I">
Boa.
</line>

<line speaker="I">
Beleza, acho que de planning é isso.
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Aí, Carol, eu vou...
</line>

<line speaker="C">
A gente vai trocando ideia sobre esse ponto do...
</line>

<line speaker="C">
Vamos esperar o Raul responder ali, né, que a gente mandou mensagem para ele na sexta.
</line>

<line speaker="C">
A gente experimenta ali com ele e a gente anda com esse tema aí também do...
</line>

<line speaker="C">
e começar a padronizar mais as aplicações anti-rending e usar a migração do LemonPipe como incentivos para isso também.
</line>

<line speaker="E">
Boa. E eu tenho um card de Spike aberto, que eu já fiz aqui também um levantamento, para justamente a gente padronizar esses templates. Aí eu vou mandar lá no canal interno para vocês darem uma avaliada, assim, para ver se está fazendo sentido. Qualquer coisa a gente pode conversar mais também sobre esse ponto.
</line>

<line speaker="I">
Uhum.
</line>

<line speaker="I">
Escrevi aqui o que eu lembrei, mas depois eu...
</line>

<line speaker="I">
O primeiro.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
Beleza, algum ponto aí para...
</line>

<line speaker="C">
Boa semana.
</line>

<line speaker="C">
ou algo que a gente não falou aqui.
</line>

<line speaker="G">
Eu tenho um ponto que é... Eu estava tocando há um tempo, mas está parado, que é a questão da telemetria.
</line>

<line speaker="G">
Assim, já tá tudo ok, já tá tudo pronto pra subir, já tá configurado ali. E a gente tá no sonho real esperando ali o pessoal rodar o script. Conversei semana passada com...
</line>

<line speaker="G">
o Woodson, o Victor Leme de Security e o William, acho que é o nome dele.
</line>

<line speaker="G">
É o William Reis.
</line>

<line speaker="G">
para a gente conseguir disparar ali via MDM esses scripts que vão salvar nas keychains.
</line>

<line speaker="G">
Tchau.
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