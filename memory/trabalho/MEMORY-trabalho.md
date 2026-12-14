# MEMORY.md — trabalho

_Decisões, projetos e time do trabalho. Escrito só pela reflexão da conta T; lido pelas
duas contas. A parte comum está em [[memory/MEMORY|memory/MEMORY.md]]._

> Entra inteiro no contexto das sessões da conta T, e em resumo (só os títulos) nas da conta P.
> Mantenha abaixo de 300 linhas, consolidando em vez de acrescentar.

## Trabalho — Decisões

_(Decisões técnicas e de arquitetura, com o porquê. O porquê é a parte que se perde.)_

- **Sandbox do consignado fica: migrar o banco do Mr. Krabs não sai agora, porque staging ativo implica produção** — decidido por ele no group DM com Leandro Zacarias, Evandro Chimatti de Camargo e Renato Garcia; a NUCLEON-4316 foi cancelada com revisão em 31/03/2027. No mesmo dia: o Qi virou padrão habilitado nos repos tier 1 (Qi#362), a consulta ao dexter em Benefits pode ser descontinuada em favor do loans direto, sandbox de agente deve ficar apartada da infra comum dos clusters (senão o agente ganha acesso lateral a quase tudo), e transformar repo da fintech em regulado exige envolvê-lo desde o início. (2026-12-10)
- **ADR 0018 de decomposição de PRs reaberta como 0019, "para voltar à discussão"** — fechada por inatividade em 04/12 com o autor fora da Creditas; a PESD-14009 (delegações temporárias no catalog-resources) fica com o time da Giovanna Almeida Sousa, com ele revisando. (2026-12-10)
- **PR de baixo risco faz merge sem revisão humana do CODEOWNER** — ele anunciou em #product-technology, em 09/12, o Pull Request Risk Classification do pull-request-analyzer em modo enabled, em 130 repositórios: regra determinística por caminho (bloqueio sempre vence) e depois LLM que só pode mandar para revisão humana, nunca liberar; na dúvida, revisão humana. Ficam de fora InnerSource (autor que não é CODEOWNER) e repositório regulado (GMUD restrita / Bacen); o Zelador em correção de segurança entra. O porquê: semanas de dry-run com pouquíssimo falso positivo, e a contrapartida cobrada de cada time é monitoramento e alerta. (2026-12-10)
- **Reduzir a dependência do Crivo e trazer o dado externo para dentro de casa é decisão tomada** — ele escalou ao [[ricardo-forcano-garcia]] que toda consulta a birô, PH3A e base cadastral passa pelo Crivo, o que faz de um fornecedor o ponto único de falha e obriga dado simples a virar política; o Ricardo confirmou e leva ao Romulo Mendes. Premissas da [[ana-lucia]]: camada de abstração sobre os fornecedores (nenhuma área conecta direto na fonte) e o dado da Car Big Data consumível pelo Crivo, não restrito a ele. Por isso **CEP não vai para a cep-api agora**: entra como dado de bureau no hub de dados externos, e a renovação do FindCEP que o [[eduardo-macan]] levantou depende da data (tarefa #215). **Aceita pelo [[eduardo-costa]] em 07/12**: questionaram os benefícios, ele justificou pela redução da dependência do Crivo, e pediram para ficar próximos na definição dos use cases. (2026-12-07)
- **O catálogo de pessoas, tribes e squads no `catalog-resources` é a fonte única da estrutura organizacional** — GitHub teams, CODEOWNERS, Slack e Datadog passam a ser gerados dele a cada merge; anunciado por ele em `#product-technology`. Uma fonte só é o que impede as quatro superfícies de divergirem. (2026-12-04)
- **Agente de IA editando `person` não é blocker do Novo AE** — a tool só aceita patrimônio e descrição da atividade, a restrição sai da validação do request e passa a valer também na escrita, e lead na mesa de crédito não volta ao atendimento da IA; fechado pela Isabella Sakis com o [[gustavo-bertolino]], com trava na escolha de oferta olhando a cadeia inteira. A auditoria continua na tarefa #213. (2026-12-04)

- **Expansão da CCB mãe suspensa até resolver as falhas sistêmicas** — CCB sem gravame em edge cases, cobrança da filhote que não soma com o empréstimo e baixa indevida de gravame após rollback. Grupo de trabalho: ele e [[maria-moreira]] part-time, mais uma pessoa de produto indicada pela [[gabriela-marques]]; com ele, compilar a documentação existente da CCB mãe e ligá-la aos repositórios; [[leandro-zacarias]] levanta a documentação. Reunião `CCB mãe`, 27/11. (2026-11-27)
- **Codeowner: um repo, um dono** — outro time pode ter um path pequeno no `CODEOWNERS`, nunca dois donos do mesmo repo; posição dele ao Fernando Matheus (LMC) sobre `mobile-shared-flows` e `mobile-bff`, liberando a troca de `CODEOWNERS` e `spec.owner`. Dono compartilhado dilui a responsabilidade pelo review. (2026-12-01)
- **Loan continua porta única da remoção do gravame** — collaterals pode guardar a request, mas a orquestração da baixa é de loan; ele discordou por escrito em `#temp-rollout-baixa-de-gravame` da leitura de que a baixa "foi para collaterals". Na proposta da CCB mãe, loan é o gatilho único e o Portal BSP o fallback. (2026-12-01)
- **eventlib-kotlin deprecada: Kafka passa a viver no microservice-toolkit** — fechado pelo [[renato-filippelli]] em `#technology-principals-specialists`. (2026-12-01)
- **Comprovação de vínculo: o Trust mantém a integração com a PH3A e o Crivo só decide** — consultar dado externo pelo Crivo gera acoplamento, custo e cache não compartilhado entre motores (posição dele e do [[eduardo-costa]]); o Trust expõe o dado, o Crivo aplica a regra e a iFactory consome o resultado. Duplicidade aceita na primeira fase; data source centralizado fica para Q1. Síntese do [[guilherme-malinski]] no "Alinhamento do Fluxo de comprovação de vínculo", registrada pelo [[mateus-malvar]]; comunicar o direcionamento é a `#202`. (2026-12-02)
- **Relatórios do e-Guardian: o `payments_person` não volta; nasce um serviço único e dedicado, consumindo eventos do Kafka** — já no layout novo da auditoria de janeiro, em vez de restaurar o serviço antigo. Reunião "Arquivos e-guardian", 03/12, com Amanda Rieth Torbes e Maria Eduarda Neves Correia; ficou com ele explicar a decisão no canal do e-Guardian e alinhar requisitos e layout com o Alexandre Lopes (`#212`). Fecha a hipótese de 20/10 sobre o remetente das notificações. (2026-12-03)
- **Sem autenticação do usuário, agente de IA não edita `person` em hipótese alguma** — posição dele em `#core-components-prodtech`, 03/12, ao saber pela Isabella Sakis que o `ai-factory-sales-mcp` grava em persons v1 com token de serviço (GET e PUT do recurso inteiro), o que permitiria editar qualquer proposta iludindo o agente. O desenho de autorização do [[renato-zannon]] (contexto de segurança associado ao cliente) cobre isso, mas demora; ele cobra solução de curto prazo. Auditoria do código é a `#213`. (2026-12-03)
- **No Novo AE, conversão passa a ser a meta principal e volume vira secundária** — dezembro sacrifica eficiência de originação para estabilizar o rollout em janeiro; fallback desligado para funcionalidade faltante, mantido só para público não atendido. [[gt-estrategico-novo-ae]], 27/11. (2026-11-27)
- **Integração direta ao análise engine liberada só para o use case de endereço, com gate explícito
  para o resto** — fechado em 19/10 no `Alinhamento das fases: AE <> AI Backoffice` e comunicado por
  ele por escrito no mesmo dia. O `auto-equity-loans` chama o serviço **sem passar pelo
  `decision-engine`**, porque o DES só conecta a serviço síncrono e modelo de IA é assíncrono; em
  paralelo o DES evolui com RiskPlatform. **O gate é a parte que vale guardar: nenhum use case novo
  (CNH, por exemplo) começa antes de a integração com o DES estar pronta** — ele chamou a conexão
  direta de *"resíduo técnico"* e justificou o gate pelo que o DES concentra (toda BU pede análise
  por ele, e é nele que fica o histórico de auditoria). Mais quatro definições de contrato: a IA
  devolve **sucesso, rejeitado, greyzone e pendenciado** (nome final em aberto); tarefa designada a
  agente **fica bloqueada para humano** até retorno ou escalation; a análise ganha marca de
  humano × IA, e tarefa de residência nasce IA; e **só evento `update`**, sem evento específico,
  *"senão eu começo a fragmentar"* e o time de daqui a um ano não conhece a separação. (2026-10-19)
- **Padronizar a interface do decision engine em todas as BUs custa atraso, e ele escolheu o atraso**
  — dito à [[maria-moreira]] em 19/10: sem isso *"esse negócio vai ficar pendurado como puxadinho
  para sempre"*. A expectativa de prazo é do [[ricardo-forcano]], que pediu para ser acionado em
  qualquer postergação ou trade-off, e a aplicação está sendo renomeada para **análise engine**.
  Junto veio um achado cultural que ela trouxe da retro do time: **as pessoas têm medo de acionar
  ele cedo** e esperam ter todas as respostas antes de chamar — *"às vezes o que você precisa chamar
  de quem é mais especialista é levar perguntas e não respostas"*. É a mesma queixa que ele fez do
  outro lado na mesma call: times desenham solução isolada e chamam arquitetura quando a prioridade
  já virou crítica. (2026-10-19)
  **O [[ricardo-forcano]] endossou e reenquadrou em 21/10, por DM**: o problema *"não é tanto falta
  de planejamento, e sim falta de comunicação e coordenação com outras áreas"*, mais a regra de que
  **nenhuma decisão se justifica dizendo que Ricardo ou Sergio mandaram** — *"isso vai contra a
  cultura da Creditas"*, ao que ele respondeu que *"sempre bato de frente quando chega esse tipo de
  argumentação"*. Perguntado em que fórum reforçar, ele indicou o **Sozo**, com os líderes de cada
  área descendo a orientação, e assumiu um compromisso próprio: *"estou pensando em criar alguma
  forma de me aproximar mais dos times que não tem liderança tecnica ou principal"* — tarefa `#138`.
  A frase que ele levou ao comitê de 20/10 é a origem de tudo isto: **"falta de planejamento não é
  inovação"**, dita depois de ouvir *"não fiz todo o planejamento envolvendo as áreas porque me
  falaram para inovar"*. (2026-10-21)
- **O `ktlo-agents` resolve ticket e delega o fix ao Zelador — ele não é a fábrica**, dito ao
  [[manoel-neto]] em DM, 19/10: *"ktlo agents não é fabrica ele só resolve ticket, quando ele
  encontra algo ele deveria delegar ao zelador fazer o fix"*. E o gatilho não precisa ser o
  GitHub: *"qualquer processo que abra issue no github ja poderia ser usado"* — o que generaliza
  o acionamento para Slack, Datadog e Jira sem tocar no Zelador. O Manoel quer ir além, com
  agentes conversando por estado compartilhado durável (Durable Objects da Cloudflare) numa
  linha de produção triagem → plan → build → review; **essa parte é proposta dele, não decisão.**
  A conversa é de DM e não existe em ata nem em ADR. (2026-10-19)
- **Os "80 agentes em produção" da Creditas não se sustentam, e o critério que ele deu é autonomia**
  — dito ao [[marcos-masuchi]] no briefing da Estação IA em 20/10, véspera de o número ir ao ar para
  200–300 pessoas. *"Se eu tenho um agente que tá rodando só na minha máquina, ele não é um agente,
  ele é uma ferramenta pessoal"*; agente é o que roda por trigger sem humano apertar botão —
  backoffice do time da Maria, sales, collections, o Zelador. A consequência que ele anunciou é
  **enforcement de declaração no LiteLLM**: quem usar passa a ser obrigado a declarar o agente, que
  é o que dá observabilidade e rastreabilidade. Tarefa `#137`; encosta na ADR 0021, que já tornou o
  catálogo de agentes obrigatório. Na mesma call ele recusou a pergunta *"que decisão nunca
  deveríamos delegar a um agente"* — ***"a palavra nunca é forte (…) daqui a um ano vai ser outro
  mundo"*** —, trocando-a por o que não é delegável **no cenário atual**. (2026-10-20)
- **Langflow não se expande; o caminho é langgraph.** O Rodolfo Lima pediu nome para um quarto
  repositório de Langflow (já há `langflow-auto-equity`, `-autofin`, `-home-equity`) e ele
  **recusou a premissa em duas linhas de DM**: *"Eu não expandiria o uso do langflow, e sim com
  langgraph"*, seguido de *"Podemos falar mais disso"* — **sem data marcada**, e o time seguia
  criando o repo. Decisão de stack sem ADR, sem canal e sem mais ninguém na conversa. (2026-10-08)
- **Teste A/B de experimento vai no Mixpanel, não no Flagsmith** — *"vamos seguir com o mixpanel,
  flagsmith não tem sido muito amigavel com uso de API/MCP"*, dito ao [[raul-sobota]] em 13/10,
  mais o pedido de não pulverizar A/B numa ferramenta ainda em teste. O Raul acatou com escopo
  fechado: piloto só no Novo AE, só texto do loop com IA, cada teste com card e prazo (`OL-1165`).
  **Flag de negócio, rollout e A/B de outro time continuam no Flagsmith.** (2026-10-13)
- **Documentação gerada não entra como step obrigatória do harness** — *"Documentação é teste bem
  escrito de funcionamento, não documentação que só vai queimar token para ser produzida e nunca
  ser usada"*, com o Confluence como prova (*"um mar de documentação desatualizada"*). Nega a
  convergência que [[evandro-camargo]] e [[luiz-morais]] construíam no fio dele em
  `#tech-ia-code-assist`; o Evandro concede o corpo do PR e segura a doc com o **argumento de
  custo invertido** (*"melhor gastar token agora enquanto é barato"*). **Desacordo nomeado, sem
  critério de desempate.** (2026-10-09)
- **Qualquer dev conseguia disparar desembolso no `bsp-banquinho`, e ele tratou como incidente,
  não como priorização** — o reenquadramento foi *"o problema não é o plugin, é falta de
  segurança no serviço"* e *"esconder em outro repo não torna o problema menos ruim"*. Em duas
  horas virou algo maior: a credencial de serviço `creditasscd`, usada rotineiramente para KTLO,
  tem alcance quase irrestrito e **não deixa rastro de quem chamou** (11 aplicações numa amostra
  de um mês). São dois problemas de mesma origem e soluções diferentes — o endpoint se fecha no
  Kong com pouca config ([[renato-zannon]]), a credencial exige rotação e mudar o processo de um
  time. Escalado em dois group DMs numa sexta à noite, **sem BOPE, sem tarefa e sem dono formal**:
  o banquinho não é de Core Components. Detalhe técnico fica no daily log, não aqui. (2026-10-02)
- **Subir o rollout da nova esteira de Seguros está condicionado à recuperação do índice de conversão** — é critério, não status, e saiu da reunião `Modernização Insurance` de 21/09. É a decisão que tem forma de slide para o [[comite-engineering-leadership]]. Na mesma sala: **abortar o envio ao Segment** (relatório da operação passa a sair de select direto no banco transacional) e **contratar a Compasso** para migrar dados históricos e apólices. (2026-09-21)
- **O Zelador trava por três gargalos empilhados, e só o primeiro ele diagnosticou certo.**
  *(1) Revisão.* Rebaixado para só cobertura de teste *"pra ficar mais facil de revisar e aprovar
  sem problema"*, e expansão medida por squad, não por repositório (todo repo daria ~100 PRs/dia
  sem quem revise). **A mitigação não pegou:** o [[jose-costa]] em 15/10 relatou que os PRs
  automáticos não são revisados, e os parados são **justamente os simples, só de teste** —
  **baixar o nível tornou o PR fácil de revisar e não fez ninguém revisar**, porque o gargalo era
  atenção, não dificuldade. *(2) Vazão das ferramentas de apoio.* CodeRabbit fica fora do Zelador
  porque o rate limit por projeto é baixo para agente autônomo mesmo no enterprise — 500 repos ×
  1 PR/dia estoura o teto —, mesma classe de restrição do Bedrock que já serializa a execução:
  **o limite dessas ferramentas é dimensionado para gente, não para agente**, e decide o desenho
  antes da qualidade do produto. *(3) Mecânica de deploy, descoberta em 20/10 pelo Mateus Castro:*
  o environment `deploy-to-preview` só aceita pessoa ou time como aprovador, então a App do
  Zelador não aprova — em `collections-platform#775` a aprovação levou **~10h contra 1min28s de
  deploy** —, e o runner `runner-ai-agent` não alcança `*.stg.creditas.io` sem VPN. Reunião de
  refino hoje, 18:00 Madrid, com [[daniel-goncalves]], Aleff Porto, [[manoel-neto]] e Mateus.
  Escala: **68 repositórios** ligados na semana de 06/10, spike de ~US$ 1 mil na Bedrock em 07/10,
  custo de 2 a 14 USD por PR. **E duas frentes encostaram em `security`** — a categoria que ele
  desligou — sem saber uma da outra nem passar por ele: `PRODUCT-507` e o épico `TSDA-278`.
  [[igor-oliveira]] conduz o ritual pedido pelo [[ricardo-forcano]].
  (2026-09-21 → 2026-10-20, consolidado 2026-10-21)
- **Em Home Equity, reaproveitar o `AutoCT LAS` renomeado em vez de criar serviço específico** — dito a [[eduardo-macan]] em 22/09, com a meta de jornada Home de ponta a ponta, sem regra de negócio complexa, em duas semanas. Junto veio o ceticismo dele quanto ao **transbordo entre a esteira antiga e a nova**: a máquina de estado de Journey, Camunda e Pipefy perde as etapas anteriores, e políticas e documentoscopia teriam de rodar de novo. (2026-09-22)
- **Não existe ADR de feature toggle na Creditas, e a ausência foi confirmada, não suposta** — nenhuma menção a Flagsmith no `architecture-decision-record`, e `feature flag` só aparece de passagem no ADR 0013, no guia de arquitetura detalhada e em três PRRs. Nada normativo. [[renato-filippelli]] levantou em 22/09; **se isso vira ADR é posição dele**. (2026-09-22)
- **Ele está convergindo contra o harness da Creditas** — *"além de gastar mais token leva mais tempo"*, *"tem gerado mais ruido no fluxo que ajuda"*, dito a [[eduardo-costa]] e [[renato-zannon]] em 2026-09-21, apoiado no hot take do Akita. O argumento é que **modelo de fronteira torna o andaime caro em vez de útil**. Posição ainda de DM, não pública — *"evito comentar muito na direção contraria"*. (2026-09-21)
- **`Creditas/authorization` é o lugar central de regra de autorização, backend incluído** — contra a proposta inicial de [[eduardo-costa]], que o restringia ao backoffice. O argumento que fechou: **google group diz quem pertence a quê, não qual permissão existe**, e é a permissão que precisa de dono único. Falta oficializar, e depende do [[renato-zannon]]; Collections já tem implementação nova dependendo disso. (2026-09-19)
- **`partner` é o candidato a ponto central de dados de parceiro, e nunca foi oficializado como tal.** Hoje é usado em B2B; a dor é não haver lugar único para as regras de cada parceiro, de qualquer natureza. O paralelo que ele usa é `persons` — mesmo papel, mesma ambição de centralidade. Do lado de comunicações o caminho já existe e é o **Consent**. Dito em 2026-09-18, com "vamos organizar isso e endereçar na próxima semana". (2026-09-18)
- **Para ele, story é camada burocrática que a IA tornou dispensável** — *"não tem como discordar (…) vale repensarmos se nossa forma de trabalhar deveria ser adaptada"*, em `#comite-prodtech-leadership`, 2026-09-18. É posição sobre processo, não sobre ferramenta, e ele a colocou num comitê de liderança. (2026-09-18)
- **`loan-application` vai ser renomeado, porque o nome mente sobre o que ele é.** Não é o componente de empréstimo: é a **centralização de propostas em geral**, e já tem seguros integrado. Dito por ele em 2026-09-17, conversando com [[thyago-nemeth]] sobre Rentals — que é um produto bem diferente de empréstimo e ainda assim cabe ali. (2026-09-18)
- **Rentals deve obrigatoriamente usar o `Asset`, e o motivo é comercial, não técnico.** Asset vincula o catálogo à `person`, e é isso que **viabiliza cross-sell para HomeEquity** — reforçar o ecossistema de produto vale mais que a conveniência de cada squad modelar o seu. Os outros componentes agnósticos a loan (biometria, documento, persons) entram pelo mesmo princípio. (2026-09-18)
- **O self-healing centraliza em `Creditas/ktlo-agents`** — dito por ele em 2026-09-16, ao ser perguntado: *"devemos centralizar tudo no ktlo-agents"*, mas *"precisamos organizar algumas coisas antes"*. O porquê da cautela está na pergunta que ele fez antes de responder: **"temos várias iniciativas de centralização de repositórios"** — o risco não é escolher o repo errado, é ter três centralizações concorrentes. Hoje são 10 PRs abertos lá. (2026-09-17)
- **Em `Creditas/architecture-decision-record`, PR aberto = decisão em validação; `main` = decisão tomada.** Nada entra em validação fora de um PR. Por isso o PR aberto é a janela de ação e o merge é só registro — o inverso da prioridade que se assumiria por padrão. (2026-09-14)

- **Três ADRs em jogo** (numeração corrigida em 2026-10-19 — a de feature toggles é a 0020, não a
  0019). **0019, dele**, estrutura organizacional e ownership, PR #130 **mergeada em 09/10**,
  normatizando `staff` em mais de um squad **da mesma tribe**; deve a ADR de continuação
  (`tribe-leadership-*`/`tribe-manager-*`) de que a matriz da GMUD depende — tarefa `#94`.
  **0020, feature toggles**, do [[renato-filippelli]], PR #126, posição dele pedida nominalmente
  em 7 decisões — sobretudo avaliar a flag na camada dona da decisão com default no código
  ("desligado nunca é erro") e tratar mudança de estado em produção como Change Request —, mais
  confirmar **Foundation** como dona. Gatilho medido: BOPE-9153 tratou flag desligada como erro e
  custou **−35% de originação**. **0021, catálogo obrigatório de agentes de IA** + emenda R3/R13 à
  0015, PR #133: ele **aprovou em 13/10** e travou — `fcas` e [[charley-oliveira]] querem
  `tribe-foundation` e `tribe-infosec` no acesso direto sempre (*"fica mais fácil fugir do LiteLLM
  do que usar ele"*), contraproposta **break-glass**. **Ele é o aprovador Principal+ da exceção
  nominal do `qi`, com revisão em 2026-11-25** — e em 22/10 o mesmo precedente da §3.4 virou a
  **§3.5 para o WeKnora** (`creditas-wm`, RAG open source da Tencent em Go, da AI Factory), que ele
  aprovou no PR #140. **A exceção de stack passou e o PRR não**: no PR #139, do mesmo serviço e do
  mesmo dia, a revisão dele consta **`DISMISSED`** — novo commit derrubou a aprovação, e o GitHub
  não re-solicita review nesse caso, então o bloqueio de produção some da vista de todo mundo.
  Tarefa `#139`. (2026-09-30 → 2026-10-22)
- **CNPJ entra no `Person` como documento principal, e a razão social vai em `additionalProperties`** — combinado no 1:1 com o [[renato-filippelli]] em 25/11, para atender leads PJ de seguros sem criar entidade nova; a frente virou o stack `persons#1040–#1045`, `events#3285` (`legalName`) e `microservice-toolkit#725` (OL-1512 a OL-1516). (2026-11-25)
- **Nova arquitetura de Home Equity interrompida; prioridade passa a seguros > Auto Equity > AI Factory Sales de HE** — pausada pelo [[ricardo-forcano-garcia]] no [[arquitetura-steering-committee]] de 26/11 por falta de definição de negócio (no lugar, revisão do modelo de autorização com a Infosec), e interrompida de vez em 02/12 na "Evolução de componentes HomeEquity", com ele, [[eduardo-macan]] e [[ana-lucia]]: os três alocados estavam sem backlog. Componentes core seguem visão transversal a todos os produtos; renda familiar e accounts viram sessões com o negócio, e problema de negócio exige discovery antes. No 1:1 de 03/12 com o [[eduardo-macan]]: enquanto o negócio não der clareza, o time segue com entregas incrementais de melhoria técnica, e Home Equity cede gente para orchestration, portal de operações e auto. (2026-11-26 → 2026-12-03)
- **O segundo cérebro roda na cloud, com duas contas claude.ai no mesmo repositório** (plano em
  `.agent/plans/cloud-two-accounts-plan.md`, decisões D1–D6 de 31/10). F0–F6 estão na `main`; a
  conta T tem heartbeat, fechamento e reuniões agendados **ligados desde 22/11**; a conta P (F5)
  migrou a memória pessoal e tem as três tarefas criadas e **desligadas**, esperando conector e
  repositório na UI. O GitHub Projects foi aposentado e o board é [[tarefas]]. Falta a F8 (uma
  semana sem conflito) — e ela **não fechou**: 30 branches `conflito/trabalho/*` de 23/11 a 01/12
  foram curadas e apagadas em 02/12, quase todas do falso positivo de checkout raso.
  (2026-10-31 → 2026-11-23, recuperado de `conflito/trabalho/20261123-104228` em 02/12)

## Trabalho — Projetos ativos

_(Projeto, status atual, próximo passo, bloqueio.)_

- **INCSI012: o Kong do `payroll-bff` aceitava qualquer chamada** (o BFF atende admin, Portal RH, mobile-atwork e lead form). Ele conduziu em `#si-incidente-incsi012` e abriu os payroll-bff#810, #811 (JWT) e #812; o [[renato-zannon]] bloqueou 12 mutations no WAF e achou 8 `savePix` bem-sucedidos em três clientes sem antecipação posterior; desembolsos do Antecipo represados, segundo o [[eduardo-costa]]. Próximo passo: fechar o acesso público e deixar mobile-atwork e backoffice só por host interno; o #812 estava com conflito. **Cresceu no fim de semana:** 22.363 titulares com nome e CPF expostos (contagem final no banco do payroll-api), sinais da mesma atividade no home-bff e no mobile-bff, e em 06/12 uma conta de afiliado do portal de parceiros AutoFin foi invadida por teste de senha em massa; ele corrigiu um IDOR no autofin-commissions (#339) e o [[eduardo-macan]] passou a coordenação de AutoFin ao Andre Da Silva Cardoso. Tarefa #216. **Em 09/12, duas portas novas:** o ator voltou ao payroll-bff de staging porque validação de token e autorização estavam em report mode (paliativo: regras R161/R162 no WAF; correção é enforce), e a Roberta Samistraro Tomigian achou pelo Semgrep que o loan-application aceita `depositAccounts` já `APPROVED` sem validação PIX, o que deixa token de consultor trocar a conta de desembolso de qualquer LAP (tarefa #228). (2026-12-04, revisto 2026-12-09)
- **Novo AE, datas:** teste limitado de mandar o top-up que chega pelo Leadform direto ao app (35% do volume; sugestão dele no [[gt-estrategico-novo-ae]]), rollout do top-up até ~17/12 e shadow do agente de renda em 15/12. Kanastra: lastro e termos via API até 11/12. (2026-12-04)
- **Planejamento Q1'27 de orchestration (08/12):** unificar o time e as esteiras de orchestration, migrar a PQ em 11/01 e desligar o core e a criação de lead no MDO em fevereiro. A regra "já passou pela mesa, volta para a mesa" fica no orquestrador (histórico do step de backoffice). Desde 04/01 ele é contato técnico do N1 de fim de semana (Auto, Home, Orquestração/LAP e México, via BOPE), escalonando para o Toca ou o Ronaldo e depois o [[eduardo-macan]]. **Rollout da PQ nova:** 10% em 10/12, 60% em 28/12, 100% com B2B em 11/01; ele pediu unificar os workflows de first flow e topup e vetou a regra de grayzone por ticket no orquestrador, porque é decisão de risco (Check point Modernização, 09/12). (2026-12-10)

- **Ele está reconstruindo a estrutura de times do GitHub, com o Backstage como fonte da verdade
  de ProdTech** — alimentando automaticamente times e owners no GitHub, responsáveis por alerta no
  Datadog e criação de `@team` no Slack. A planilha que circula é **carga inicial de mão única,
  que morre depois** (correção dele, 15/10), e o risco que ele mesmo nomeou é *"se tiver algo fora,
  o time vai perder acesso ao repositorio"* — risco que **já se materializou** no incidente de
  prompt injection de 13/10. Prazo dele: *"o espelho no git vai levar umas 2 semanas"*, com
  confirmação repositório ↔ squad antes de refletir. **Quem decide a reorganização é o Toca e o
  [[eduardo-macan]]**. (2026-10-15)
  **E o alvo se move enquanto o espelho é construído:** a [[ana-lucia]] avisou em 19/10 que **a
  partir de 26/10 LaaS passa de 3 squads de KTLO para 2** (`Banking & Funding` e `Loan Management e
  Collections`, com o KTLO de Risk absorvido pelo Programa de Risco por volume baixo) — e *"não é
  ainda o time todo que sabe"*. A regra que ele fixou no Alinhamento Semanal de 20/10 é a que
  importa para não repetir 13/10: **mexer em time obriga a olhar as aplicações debaixo dele**,
  porque é isso que decide quem aprova PR e quem é acionado em alerta — *"por mais que eu possa ter
  um time dono de 20 aplicações, a galera não faz nem ideia do que está rolando por baixo"*. O
  ferramental vai sair por **MCP**, para a movimentação mostrar o impacto antes de acontecer.
  (2026-10-19 · 2026-10-20)
- **A análise crítica do Segment que o [[ricardo-forcano]] pediu em 06/10 ganhou resposta em 20/10, e
  a resposta é Kafka.** Na `Tracking cliente` com [[thiago-goncalves]] e [[ana-lucia]] ele tirou o
  Segment da camada central: **Kafka vira o agregador de eventos e o log da timeline do cliente**, e
  o Segment fica **só para evento comportamental de frontend e mobile**. O argumento não é
  performance, é vida útil — *"a chance de a gente sair do Segment e trocar por uma ferramenta é
  alta; sair do Kafka é quase zero"* —, e vem com a generalização que vale além deste caso:
  **prefere amarrar-se à AWS do que a fornecedor especializado**, o que descarta Databricks e Twilio
  como donos de memória (na Twilio *"fechado é o sistema deles, eu construí lá, já era"*). O defeito
  que ele nomeia no Kafka **não é do Kafka**: fila parada é aplicação sem monitoramento, então o
  trabalho é de time e de camada padronizada de consumo. Isso **resolve a tensão com a decisão de
  21/09** de abortar o envio ao Segment em Seguros: as duas vão na mesma direção. (2026-10-07,
  respondido 2026-10-20)
- **A conta SCD não vai ser incorporada à Fintech, e o motivo é uma VPN com o Banco Central** — a
  rede **RTM** é conexão direta entre a AWS dela e o BC, não passa pela internet, e é por ela que
  falam o **E-Guard** e o banquinho. A estratégia que ele fixou é **esvaziar a SCD** e deixar lá só
  o processo realmente crítico; o que motivou foi dor analítica (*"um monte de aplicação misturada
  que não deveria estar na SCD"*), e o mapeamento do esvaziamento já estava em curso **antes** da
  questão do contrato. (2026-10-20)
  **O levantamento deu número, e o número decepciona: só ~10 aplicações sairiam** — documento já
  enviado ao Thiago. O que prende é dependência de BTG, rede ARP, SR e RTM. No comitê de 20/10
  apareceu a opção mais radical, **usar o EndBank como SCD e desligar a SCD**, já que *"a gente só
  tem SCD por causa de que a gente não tinha um banco no passado"* e hoje duplica esforço; a pista
  que ele deu para reduzir mais é cortar pelo **consumo de dado**, não pela aplicação, porque há
  aplicação cujo dado ninguém consome. Em 21/10, mapeando as dependências Fintech↔SCD, achou que
  **o Autofin não usa o `bacen-auths`** e tem fluxo próprio por fora, ao contrário de AutoEquity,
  HomeEquity e e-consignado — divergência histórica e nunca decidida, segundo o [[eduardo-costa]].
  (2026-10-20 · 2026-10-21)
- **O E-Guard notifica o Banco Central por obrigação regulatória, e ninguém sabe o que o alimenta** —
  levantado por ele em 19 e 20/10. É software rodando dentro da VPC, alcançável só pela rede **RTM**,
  e *"poucas pessoas sabem que isso funciona"*; quem implementou provavelmente saiu. Os buracos que
  ele nomeou: **cliente PEP pode não estar sendo notificado** (*"eu duvido que o motor está
  notificando que bateu um cliente PEP"*), e os **cartões novos da Pomelo provavelmente estão fora**,
  porque até então ninguém sabia que o serviço existia. A hipótese dele é que o remetente seja o
  **payments-person** — o que liga direto à pergunta da Amanda Torbes sobre desligar esse serviço
  (tarefa `#130`): se for, o desligamento derruba uma notificação regulatória. Ele assumiu a
  investigação e pediu canal próprio, *"conversa se perde e não é rastreada tão fácil"*. (2026-10-20)
- **Não existe caminho para bloquear um CPF que já atravessou as políticas, nem para segurar o
  desembolso de uma proposta aprovada** — levantado pela Raquel Freitas em 12/10 com seis LAPs de
  consignado de um CPF em fraude (*"não sabia como segurar o desembolso porque não tenho ação
  aqui"*). Ele assumiu *"vou ver como já bloquear o CPF"*. É lacuna de capacidade da **plataforma
  de Trust, domínio dele**, e **o cofre tem zero cobertura sobre blocklist e antifraude**.
  (2026-10-12)
- **Ele é a voz de arquitetura no handover da plataforma de KTLO, e o relógio é de outra pessoa** —
  [[leandro-rasia]] responsável, [[gabriel-mocelin]] conduzindo tecnicamente, cadência 2×/semana em
  `#handover-plat-ktlo-supporttooling`. Support Tooling assume, Components ([[henrique-sousa]])
  auxilia no começo, e o prazo é de lá: *"o repo deveria estar pronto na semana que vem"*, porque
  quanto mais o projeto anda, mais coisa interna há para migrar. Ele entrou no canal **depois** da
  primeira reunião. Em 09/12, no checkpoint com o time de data, ele deixou claro que não libera namespace novo nem PRR para a plataforma deles ir a produção antes da homologação. (2026-09-29, estendido 2026-12-10)
- **O principal projeto dele é a arquitetura unificada de originação — "Product Loan"**: uma só
  plataforma para AutoEquity, HomeEquity e Consignado Trabalhador, os três em produção, com
  variação por produto só onde regra, integração ou política diferem. Ele é autor de toda a árvore
  no Confluence `PT`. O centro é a entidade `LoanApplication` (`LAP-UUID`); o Orquestrador que
  decide a próxima step é **event-driven e não expõe API** — canal e produto falam sempre com a
  LAP. **Em 29/09 o [[renato-filippelli]] fechou o desenho de como `HOME_EQUITY_2` e
  `PAYROLL_DATAPREV_2` entram sem fork da esteira:** produto novo = 6 pontos de extensão (LAP,
  orquestrador, proposal, serviço de produto, canal web, plataforma), entrada por
  `POST /by-acquisition` na LAP, e um `loan-application-products` multi-produto ao lado do
  `auto-equity-loans`, que segue em produção. Em aberto para ele: nome do productType, nome do
  serviço, dono da mudança na política PQ e tier do repo novo. **Em 13/10, no primeiro dia de
  volta das férias, o [[renato-filippelli]] reabriu o desenho:** *"acho que orquestrar AE no novo
  loan-products é uma boa"* — trazer o AE para dentro encosta em dois dos quatro pontos que seguem
  abertos com ele, nome do serviço e tier do repo. [[product-loan]].
  (2026-09-15, estendido 2026-10-13)
  **E o descarte de LAP não checa contrato ativo** — em 19/10 o [[renan-santos]] achou um lead
  **pago depois de a LAP ter sido descartada** (descarte 18/10, step de Issuance concluída 19/10 às
  11:44, contrato `AR00428222` na esteira nova), e o descarte ainda fez o lead avançar na esteira
  antiga. *"Precisamos evitar o descarte de LAPs com contrato ativo."* É defeito de corretude na
  entidade central do desenho dele; a dona nomeada é a [[tatiana-nogueira]]. (2026-10-19)
- **Zelador em novembro: 197 PRs de segurança mergeados em 76 repositórios, contra 3 em outubro** — balanço que ele publicou em `#ai-factory-sd` em 03/12. No mesmo dia veio a primeira quebra: o `pricing#2498` (imagem rodando como usuário 10001, não-root) derrubou o batch de simulação do pricing, porque o usuário não existia na imagem e o Hadoop precisa do nome dele para ler Parquet; correção no `pricing#2510`, e o aprendizado volta para o Zelador. (2026-12-03)
- **Payflow: ele conduziu o Tech Workshop de 23/11** e entrou na Weekly Creditas–Payflow; a [[ana-lucia]] puxou a conta de RHs por produto, que a Luiza Lazaro trouxe para novembro (259 só Cartão Benefícios, 271 só Antecipo, 67 com os dois), e o [[ricardo-forcano]] perguntou no group DM que ataques a Payflow sofreu nas últimas semanas, ainda sem parecer dele. (2026-11-23)
- **Intranet do Kzas congelada depois de SQL injection na madrugada de 23/11**: 10 aplicações no mesmo banco caíram, senhas em claro rotacionadas, sem exfiltração de dado pessoal segundo o [[renato-zannon]]; dezenas de PRs de correção (PPHS-1311), `assessoria.ai` volta na quinta e quem libera a volta é infosec. Ele se ofereceu para ajudar em `#temp-intranet-congelada`. (2026-11-23)
- **Consent API está bloqueada por questão jurídica, e o bloqueio foi escalado sem resposta.** Ele postou em `#comite-prodtech-leadership` em 10/09/2026; **cinco dias depois ninguém respondeu**. É o item mais parado que o cofre conhece, e a inércia é de outras pessoas, não dele. (2026-09-15)
- **A descontinuação de aplicações é obra dele e tem número: 145 marcadas, 45 já removidas, ~200 nos últimos três anos.** As 145 dependem de concluir as modernizações de Auto, Home e Seguros; as 45 saíram sem depender de ninguém. O histórico auditável dos 12 meses está com **Foundation**, que centraliza os tickets de remoção. **E o painel `creditas.dev/architecture` mente na legenda** — "produção" e "depreciado" aparecem como exclusivos, mas os 145 depreciados **estão em produção**; [[igor-oliveira]] tropeçou nisso ao vivo e não foi o primeiro. (2026-09-22)
- **O backoffice do Benefit tem 4 perfis exclusivos e nenhum meio-termo, e o menu não descreve a permissão real** — levantado por ele no código em 26/09, a pedido do time de operações. `FINANCIAL` mostra uma opção e libera o módulo de depósitos inteiro (lançar, destruir valor, zerar saldo); a tela de debug do parceiro, com dado de conta e cartão, está aberta a **qualquer perfil logado**. Não há troca de perfil (só revogar e recriar, e o e-mail não se reaproveita), não há reset de senha, e revogação não derruba sessão ativa. Ele ofereceu a visão tela-a-tela; **ninguém pediu ainda**. (2026-09-26)
- **O ADR 120 (precificação dinâmica de auto fin) virou time parado.** A precificação está mergeada em `precificacao-auto-fin#35` e pronta para stg, e **o deploy depende do ADR avançar** — Pedro Teodoro cobrou em `#tech-machine-learning-engineering` e abriu o `PESD-13676`. É o primeiro PR daquele repo que não é PRR, e a pergunta do review é **onde mora a regra de preço e quem é o dono dela**: fora do Decision Engine e do Pricing, cria um terceiro lugar para política de preço. (2026-09-22)
- **Ele ficou de montar a proposta de foco do time de plataforma para acelerar Home** (renda familiar, automação de laudo no Trust, asset transitório), saída do 1:1 com o [[renato-filippelli]]. (2026-11-25)

## Trabalho — Time e contexto

_(Quem decide o quê, quem prefere qual tipo de review, dinâmicas que valem lembrar. Detalhe por pessoa fica em `trabalho/time/`.)_

- **Fabricia Doria saiu em 02/10, e três áreas passaram a reportar direto ao [[ricardo-forcano]]** —
  InfoSec (Matheus Albarello), Foundation (Jefferson Schwantes e [[rafael-leonardo]]) e ITOps
  ([[leandro-rasia]]), temporariamente; o Forcano comunicou a saída por falta de encaixe cultural.
  Consequência imediata: o pedido de patrocínio dele sobre as ~7 contas AWS de dados citava
  Foundation, **e Foundation agora responde ao Forcano**. (2026-10-01)
  **Deixou de ser temporário em 21/10:** Albarello e Schwantes entraram nos dois comitês de
  liderança (`#comite-engineering-leadership` e `#comite-prodtech-leadership`), com boas-vindas do
  Forcano. O arranjo virou estrutura. (2026-10-21)
- **Ferramenta de IA está sendo adotada por fora, e ele soube depois** — o Marcos Masuchi pediu a
  instalação do **Cursor** na org GitHub três vezes em 26h e *"não envolveu ninguém"* (palavras
  dele); o [[daniel-goncalves]] trouxe a preocupação por DM — *"como podemos cercar essas coisas"* —
  e ficou sem resposta. A ADR 0018 (monorepo de plugins de IA, governança e regra de nascimento) é
  o artefato que já existe e provavelmente é onde isso cai. (2026-09-30)
- **Linha formal e linha técnica são pessoas diferentes.** [[eduardo-macan]] (Diretor de Engenharia) é o líder formal; tecnicamente ele responde a [[ricardo-forcano]] (CTO). Questão técnica e questão de carreira têm interlocutores distintos. (2026-09-14)
- **No 1:1 de 20/10 ele levantou duas coisas sobre si mesmo que não estavam no cofre.** Primeira:
  **frustração com a carga de projetos contra a vazão de entrega, cobrando períodos de descanso**.
  Segunda, e mais estrutural: **não está claro como a avaliação anual dele é conduzida**, já que as
  entregas estão espalhadas por várias áreas sob lideranças diferentes — o [[eduardo-macan]]
  respondeu que ela sai da percepção dele, complementada por feedback de lideranças como a Ana
  Lucia, e discutida em calibração. Ele também disse se incomodar de **ser quem cobra o time e
  carregar o peso operacional sozinho**, sem a cobrança distribuída. Na mesma sala, a movimentação:
  **Jonathan Lemos vai para pós-originação** (experiência prévia de banking) e **o Edu assume a BU
  de seguros**, com supervisão dele continuando nas duas frentes. (2026-10-20)
- [[renato-zannon]] é **par**, não subordinado nem líder — outro Distinguished Engineer. Divergência entre os dois não tem desempate hierárquico. (2026-09-14)
- **`#card-benefits-laas-eng-leadership` é onde ele é chamado de verdade**, e não estava na lista de canais do [[USER]]. As menções diretas do período vieram de lá; a lista de 13 canais nasceu por papel, não por evidência. (2026-09-15)
- **As reuniões dele estão em disco (Gemini desde jan/2026, Notion desde 13/05), e pergunta sobre o que foi decidido em reunião começa por [[indice]]**, não por busca no Drive ou no Notion; as duas fontes cobrem a mesma reunião com conteúdo que não coincide, e nada as cruza ainda. (2026-09-15, atual. 2026-10-20)
