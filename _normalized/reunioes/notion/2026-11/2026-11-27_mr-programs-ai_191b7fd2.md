---
title: "MR-Programs: AI"
date: 2026-11-27
datetime_madrid: "2026-11-27 13:08"
datetime_brt: "2026-11-27 09:08"
source: notion-meeting-notes
notion_page_id: 425ed3be185b80eab277c5f2191b7fd2
notion_url: "https://app.notion.com/p/425ed3be185b80eab277c5f2191b7fd2"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 8092
raw: _raw/reunioes/2026-11-27_mr-programs-ai/notion-191b7fd2.md
raw_id: reu-2026-11-27-mr-programs-ai
---

# MR-Programs: AI

## Resumo

### Tarefas

- [ ] Incluir métricas de ticket/transação no modelo de gestão e trazer gráficos detalhados
- [ ] Agendar reunião na próxima semana com Ricardo para revisar as \~30 atividades ainda em Human in the Loop e entender quais são
- [ ] Na próxima MR, incluir slide do Harness de Design junto com software development num slide único
- [ ] Definir meta clara de adoção do Harness (proposta: 80%) e atingi-la em dezembro
- [ ] Incluir o agente de preenchimento de Lead nas próximas MRs de AI (antes de Sales)
- [ ] Mover o agente de Lead para a MR de Marketing ou definir onde ele será apresentado
- [ ] Fazer análise de dependências de sistemas em Collections, especialmente em relação ao Recupera
- [ ] Definir e documentar o modelo operacional para gestão de incidentes (incluindo partes manuais, responsabilidades, camada N1)
- [ ] Realizar stress test na infraestrutura como um todo para identificar gaps de escalabilidade
- [ ] Alinhar com Nalu prazo para o novo rollout da política de desconto para o agente de 31 a 60 dias
- [ ] Fechar contratação das duas pessoas adicionais para o time de CX (técnica + negócio)
- [ ] Dedicar uma semana para planejar como agentar/automatizar o processo de deploy de agentes no CX
- [ ] Enviar vídeo de demo da ligação com agente de voz (Eleven Labs) para Thiago
- [ ] Agendar conversa sobre memória transversal no InPerson (quarta ou quinta)
- [ ] Continuar exploração com OMI sobre treinamento de Small Language Models para tarefas específicas — reunião já agendada para a próxima semana
- [ ] Conversar com empresas especializadas em governança/monitoramento de agentes para contrastar modelo interno

---

### Progresso

<b>Auto Equity</b>

- Time em força-tarefa para corrigir débitos técnicos e evoluir com estrutura mais eficiente
- Stack de teste A/B montada — discussões em andamento sobre como expandir
- Reestruturação para agente único em andamento (melhora retomada de conversa com cliente)
- Nova arquitetura já permite pagamentos ponta a ponta via EI; refluxos como renda já sendo resolvidos via EITAMEN

<b>Software Development (novembro)</b>

- 32 PRs por dev ativo — maior valor histórico, \~3x vs. janeiro (e tamanho dos PRs também aumentou)
- Cards concluídos no Jira: de 4,5 (janeiro) para 13,5 (novembro)
- 97,6% dos PRs e código gerado com auxílio de AI
- Adoção do Harness: 63% em novembro
- Lead time de desenvolvimento caiu pelo 3º mês seguido: de pico de 4,5h (agosto) para 2,7h
- 47% dos PRs passam por revisão automática (primeira revisão em 15 min vs. 1h sem); fechamento em 2,2h vs. 3,4h
- <b>Nova feature:</b> rollback automático implementado pelo time de foundation — monitora produção e decide se reverte versão

<b>Back-Office</b>

- 82% de decisões automáticas nos melhores dias; 72% no mês — melhor valor histórico
- Acurácia CB: 98,3%; outro agente: 88,3%
- Taxa de transbordo: caiu de 29% para 18%
- Custo médio por LAP em queda contínua (analista e AI)
- R\$ 1,8 milhão por dia útil originado pago via EA
- <b>AutoEquity:</b> agentes de endereço e vistoria em Shadow Mode; produção prevista até dia 17 do próximo mês; vistoria v1 com Car Big Data prevista para início de janeiro
- Redução de custos via substituição de chamadas LLM por algoritmos Python/ML

<b>AgentOps</b>

- Infraestrutura da primeira onda concluída — linguagem comum entre agentes, emissão de métricas padronizadas via OpenTelemetry
- Foco de dezembro: dashboards no Command Center, começando pelos agentes de Sales
- Segunda onda: governança (pausar, limitar gastos, transbordo, promoção de versão), conformidade e conexão via MCP
- Arquitetura modular — facilita troca para ferramenta de fornecedor externo no futuro
- <b>Agente de BI</b> construído pelo time durante férias: monitora variáveis e alerta no Slack; objetivo futuro: abrir tickets e corrigir problemas automaticamente

<b>Collection — Factory Initiative</b>

- 100% dos contatos Alto 1-30 passando pelo agente no WhatsApp; taxa de transbordo estável em \~15%
- Novembro fortemente impactado por instabilidades: agentes fora do ar (\~1h), falha de Twilio, rollout de política de desconto revertido, lentidão com mediana de 10 min para resposta
- 2 TRs subidas para reduzir lentidão para \~2 min
- Negociação em andamento com PNI para resolver problema de saldo; fallback para Bedrock sendo investigado
- Agente 31-60: ainda sem política de desconto (consultor oferece desconto; agente, apenas isenção de juros/multa)

<b>CX — Texto</b>

- Retenção no chat subiu para 66% (antecipação de parcela + carta de quitação entregues)
- WhatsApp ativo desde dia 9 com retenção de 39% — público diferente do chat (pode não ser cliente)
- Retenção total texto: 59%
- Meta: 80% de retenção até final de fevereiro (\~1 feature/semana; plano pode acelerar com reforço de time)
- Volume do WhatsApp aumentou após decisão de remover telefone de alguns canais

<b>CX — Voz</b>

- Decisão: seguir com <b>Eleven Labs</b> (melhor em latência, aderência ao roteiro e alucinação vs. Twilio)
- Desenvolvimento com Twilio pausado; foco 100% na Eleven Labs
- Testes semanais em produção com clientes reais; meta: escala forte em voz até meados de janeiro
- Agente de voz atual: apenas tira dúvidas (sem tools); previsão de retenção de 20% — transbordo para o restante

<b>Modelos proprietários / Custos</b>

- Exploração de Small Language Models para tarefas específicas em andamento (conversa com OMI)
- Visão: LLMs próprios de linguagem não fazem sentido (mercado terá SLMs baratos); modelos baseados em transações podem ser interessantes no futuro, mas não é foco agora

---

### Bloqueios

- <b>Lentidão no Intelligence Porter:</b> chamadas síncronas acumulam fila; problema de escalabilidade ainda em investigação
- <b>Política de desconto (31-60 dias):</b> rollout revertido em 16/11 — agente ainda não consegue oferecer desconto, diferente do consultor humano; prazo de novo rollout indefinido
- <b>Dependência do Recupera em Collections:</b> ferramenta adotada de forma inadequada há 2 anos; migração para APIs/MCPs planejada, mas análise formal de dependências ainda não feita
- <b>Modelo operacional para incidentes:</b> modelo atual (abrir BOP → fila) não escala para operação dependente de agentes; modelo novo ainda não definido
- <b>Monitoramento da Twilio:</b> falta visibilidade em tempo real sobre saúde da plataforma de comunicação; painel não acessível para todos
- <b>Capacidade de time em CX:</b> plano de 80% de retenção até fevereiro depende da contratação de 2 pessoas ainda não fechadas
- <b>AgentOps vs. mercado:</b> debate em aberto sobre build vs. buy — avaliar fornecedores especializados antes de consolidar estratégia
- <b>Slide do agente único:</b> não houve tempo para apresentar na reunião

## Transcrição

<line speaker="A">
É isso, tá?
</line>

<line speaker="B">
O foco do time nesse momento está sendo em fazer uma força tarefa.
</line>

<line speaker="B">
para continuar evoluindo o Auto Equity com uma estrutura de time mais eficiente. Então, a gente está corrigindo alguns débitos técnicos. Inclusive, o time montou uma stack de teste AB, que ficou bem interessante, que a gente está até discutindo como expandir isso. Eu e o Ridek, principalmente, como expandir isso depois. E essa stack de teste AB também vai ser fundamental para dar mais autonomia para o time e um passo importante para o self-building do próprio agente.
</line>

<line speaker="B">
Também o time está focado em trabalhar a reestruturação para dentro do agente único, que visa melhorar um pouco da experiência de retomada da conversa com o cliente.
</line>

<line speaker="B">
Em relação à nova arquitetura, a gente já pode fazer...
</line>

<line speaker="B">
Já pode ter clientes aí ser pago de ponta a ponta via EI.
</line>

<line speaker="B">
e também a gente já está resolvendo alguns refluxos, como renda, por exemplo, via EITAMEN.
</line>

<line speaker="B">
Falando de AI Factory Software Development... Tiago, o Sérgio tinha levantado a mão.
</line>

<line speaker="C">
Tinha uma pergunta verdadeira aí. Esta conversão é conversão de onde a onde?
</line>

<line speaker="A">
Aprovado, apago. Sérgio.
</line>

<line speaker="C">
Fala de novo.
</line>

<line speaker="A">
Aprovados, apagos.
</line>

<line speaker="C">
Perfeito. Coloquem aí, por favor. Coloquem aí conversão aprovada, pago. Mais uma pergunta que eu ia fazer aqui. A gente está monitorando o ticket, a transação.
</line>

<line speaker="A">
A gente está...
</line>

<line speaker="A">
Está mais próximo agora. Antigamente a gente tinha um gap de ticket, agora está mais próximo, de modo que esse aumento de conversão que a gente tem de 10%, 20%, compensa a perda do ticket.
</line>

<line speaker="A">
Mas a gente pode trazer gráficos.
</line>

<line speaker="B">
É, a gente traz um detalhe disso, né?
</line>

<line speaker="D">
mas temos uma linha de trabalho nisso também.
</line>

<line speaker="C">
Isso, acho que definitivamente coloquem no modelo de gestão. Não me preocupa muito sempre que vocês estejam controlando. Ao final, o relevante acaba sendo o real. Eu ando ao extremo, inclusive, tenho aqui um tema de preço, mas só para simplificar, só para garantir que a originação esteja tendo a conversão adequada.
</line>

<line speaker="D">
Sim, o mesmo está acontecendo com o agente para preencher o LEED.
</line>

<line speaker="D">
que temos já uma conversa maior de lead, mais o ticket meio e um pouco menor. Por certo, talvez para as próximas MRs de AI, podemos começar a incluir aqui antes de sales, esse agente, porque já está aumentando 5%, de fato já está conectando esse agente com o agente de vendas.
</line>

<line speaker="B">
É, perfeito. A gente tinha alinhado que seria na MR, convine que seria lá na MR de marketing, mas a gente pode trazer para cá.
</line>

<line speaker="D">
Temos que ter a mesma mecânica aqui, não?
</line>

<line speaker="C">
Se for assim, isto não deveria estar aqui, deveria estar na imagem das redes.
</line>

<line speaker="B">
Beleza, beleza, a gente realiza isso sem problemas.
</line>

<line speaker="B">
Falando de software development, nesse mês agora de novembro, nós atingimos 32 PRs por dev ativo. Esse é o maior valor histórico que nós temos aqui. Então, praticamente um crescimento de três vezes comparado com janeiro. Quando a gente olha para cards concluídos no Gira também, uma expansão também significativa, saindo lá de janeiro de 4,5 para 13,5 agora em novembro. Olhando para a adoção de A dentro do fluxo de desenvolvimento, nós temos aqui hoje 97,6% de todos os PRs e código gerado sendo feito por AI dentro da Creditas.
</line>

<line speaker="B">
A adoção do Harness atingiu agora em novembro 63%, e aproximar essas duas curvas o mais rápido possível, mas uma boa expansão, mas contra...
</line>

<line speaker="B">
Mês contra mês, tá? Acho que a notícia mais interessante aqui, que a gente começa a ter uma consistência, é em relação ao lead time de desenvolvimento. Então, pelo terceiro mês seguido, nós tivemos uma queda desse lead time, saindo do pico de 4,5% em agosto e atingindo agora 2,7... 4,5% não, perdão.
</line>

<line speaker="B">
2,7 horas. Boa parte dessa redução vem principalmente das frentes relacionadas a review de código automático, então 47% dos PRs de novembro passam pela revisão VAI, que recebe a primeira revisão de código em 15 minutos frente os demais que recebe a revisão em 1 hora, 1,70 de horas.
</line>

<line speaker="B">
E fecham ali em 2.2 contra 3.4 sem a expansão.
</line>

<line speaker="B">
Um ponto importante para essa expansão da revisão automática, mas também para a construção de código totalmente automático.
</line>

<line speaker="B">
É a nova feature que o time de foundation implementou, que é o rollback automático. Então, agora a gente consegue ter um monitoramento automático quando um código vai para a produção e entra uma nova funcionalidade. E depois desse período ali com determinado dado, com uma coleta de dados, ele decide se ele precisa fazer um rollback para a versão anterior, para corrigir algum bug ou alguma coisa do tipo.
</line>

<line speaker="B">
Isso vai dar mais segurança para a gente, ...review automático, mas também para o fluxo de desenvolvimento automático. Fala, Ricardo.
</line>

<line speaker="D">
Três comentários muito rápidos. Primeiro, a métrica de PRs por developer, na verdade, na realidade é maior, porque o tamanho do PR aumentou. Não é que aumentamos de 9, 10 a 32, mas o tamanho dos 32 é maior que o tamanho que tínhamos com os 9, 10. É mais que por 3. No tema do harness, eu acho que deveríamos pensar melhor a meta, Não sei se a meta deveria ser 90% ou 80%, porque vamos ter alguns casos que, por boas razões, queremos deixar essa flexibilidade e liberdade de não fazer uso do Harness em tuen. Mas eu trabalho em pensar bem qual é a meta, imaginemos que 80%.
</line>

<line speaker="D">
E com essa meta clara, então, já em dezembro, temos que atingir a meta. Porque este é um processo que pode tomar meses, podemos estar em fevereiro ainda olhando. Repensemos a meta, que tentemos em dezembro chegar lá. E o último, este último gráfico de...
</line>

<line speaker="D">
Entendo que é Human in the Loop, atividades que são Human in the Loop. Seria interessante entender essas 30 que ainda temos como Human in the Loop ativos, entender quais são e falar sobre elas. Podemos fazer, não digo agora, podemos marcar-me já agora na próxima semana, eu gostaria de entender que ainda temos lá.
</line>

<line speaker="B">
Perfeito, combinado. Dani, algum comentário que gostaria de fazer?
</line>

<line speaker="E">
Elas já estão mapeadas, aí a gente pode entrar no detalhe nessa agenda para entender. A maioria delas estão no fluxo do upstream ali, antes do desenvolvimento. Mas aí a gente pode detalhar.
</line>

<line speaker="D">
Perfeito.
</line>

<line speaker="F">
Vou fazer um comentário rápido aqui, Thiago. Na próxima, a gente trazer também o Harness de Design e juntar aqui num slide único. Dado que a gente lançou dia 3 de novembro, a gente tem também o desafio aqui de acompanhar a métrica de adoção também dos times.
</line>

<line speaker="B">
Beleza.
</line>

<line speaker="C">
E temos que falar sobre o harnest de negócio para alinhar as três coisas. Acho que agora cada um tem que avançar na sua vertical e a gente em paralelo ir pensando em como se junta tudo.
</line>

<line speaker="D">
Sim, talvez deveríamos começar a falar de Product Development, a Sajol.
</line>

<line speaker="D">
em vez de estar aqui com o software development, né? É todo ciclo.
</line>

<line speaker="B">
Eu e o Daniel, a gente tem conversado um pouco sobre isso e a gente pensa aqui em como trazer isso, até com o Marcos ali, como a gente traz isso tudo Tudo encaixado.
</line>

<line speaker="B">
Entrando em back-office, a gente atingiu também o maior valor aqui, principalmente para os melhores quartiers, melhores dias, de 82% de todas as decisões automáticas, sem intervenção do analista, no mês, 72%, então continuamos aqui uma Uma boa evolução. Olhando para a curaça dos nossos principais agentes, atualmente estamos em 98,3% para a CB. Oi, confirmado, bom dia.
</line>

<line speaker="B">
Confirmado então nossa visita lá na casa.
</line>

<line speaker="B">
Está falando do arquiteto Valmir. Estou me preparando para ir para lá. Também com bom avanço, agora em 88,3% de acurácia.
</line>

<line speaker="B">
Taxa de transbordos, motivos de transbordos, a gente teve um bom avanço mês contra mês, saímos de 29% para 18% aqui. E o principal motivo de transbordo acaba sendo a orquestração e capacidade mesmo nesse momento que o time continua evoluindo, tá bom? Em relação ao custo médio por LAP, a gente continua tendo uma redução significativa, tanto quanto no custo com analista, quanto também no custo com AI.
</line>

<line speaker="B">
Então, esse daqui é um time que vem focando bastante em trazer eficiência de custo de tokens no processo de avaliação. E a gente atingiu aqui 1,8 milhões por dia útil de limpo originado pagos via LAP. via EA. Esse daqui é o foco principalmente em AutoFin, mas acho que é importante também trazer uma atualização, ainda não temos um slide, mas a partir do próximo a gente vai trazer um slide dedicado a AutoEquity, então o time já começou o desenvolvimento em AutoEquity, a gente já tem ali os agentes de endereço e vistorias em Shadow Mode, de ir para a produção prevista até dia 17 do próximo mês e o Vistoria, a gente tem o shadow do 1v0 e a gente pretende aí evoluir essa v0 para uma v1 integrando com o Car Big Data e a produção é prevista para começo de janeiro, né?
</line>

<line speaker="B">
E renda, a gente está nesse momento em refinamento ainda. Cântico.
</line>

<line speaker="B">
Agora, entrei um pouco em AgentOps, mais uma atualização geral aqui, como a gente está nessa frente. Então, o AgentOps vai ser o nosso command center, onde a gente vai ter métricas em comum, conseguir operar alguns agentes e afins, estamos discutindo transbordo. Então, nesse momento, a gente teve um marco importante que é a construção de toda a infraestrutura para a nossa primeira onda.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="H">
Obrigado.
</line>

<line speaker="H">
Obrigado.
</line>

<line speaker="H">
Obrigado.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="G">
Não pode ninguém, o problema é que está lá chorando para descer.
</line>

<line speaker="B">
Então, o foco dessa primeira fase é numa criação de uma linguagem comum entre os agentes, independente de onde ele é construindo, emitindo métricas padrões para a gente fazer o acompanhamento dentro do Common Center. Então, agora a gente já consegue criar esses eventos, e processar esses eventos, nós já temos um primeiro agente emitindo esses eventos, de maneira padronizada.
</line>

<line speaker="G">
Não, não, não, é que eu não entendi, amor. Calma, calma, eu vou descer, calma. Pode descer.
</line>

<line speaker="B">
Então, a primeira onda e foco aqui agora de dezembro é em conseguir fazer todo o acompanhamento nesses dashboards, o único dentro do Common Center. A primeira onda vai focar principalmente nos agentes de sales.
</line>

<line speaker="B">
Então a gente já tem o primeiro agente, depois gestão de portfólio e por último em back-office. A próxima onda aqui vai ter um foco mais em governar, conseguir entender faixas assinadas pelo dono, permissão por operação e a segunda onda com foco na atuação, conseguir pausar, limitar gastos, fornecer transbordo, promover versão. Depois garantia de conformidade, que é uma parte mais de auditoria, e conexão via MCP.
</line>

<line speaker="B">
Então, um bom avanço do time em relação a agent ops no último mês. Arias, você gostaria de me complementar aqui?
</line>

<line speaker="I">
Não, tchê.
</line>

<line speaker="B">
Fala, Sérgio.
</line>

<line speaker="C">
Esqueci o nome, mas outro dia estava vendo alguma coisa e vi uma ferramenta que alguém tinha lançado que fazia basicamente isto. Então, o quanto do que a gente está desenvolvendo in-house não vira obsoleto à medida que as empresas vão implantando sistemas multiagênticos e demais que vai ter camadas que que vão estar fazendo isso potencialmente melhor do que a gente. Tchau.
</line>

<line speaker="I">
Acho que mesmo quando a gente olha para a visão de concorrente, Sérgio, o principal desafio era essa fase zero, que é a fundamentação.
</line>

<line speaker="I">
Que é conseguir ter a Open Telemetria e captar a coleta de dados dos eventos dos agentes e ter uma padronização. Então, acho que até se a gente fosse pivotar, por exemplo, para um fornecedor, esse passo zero teria que ter sido feito, sabe? Foi por onde a gente começou. Mas é possível sim avaliar outras formas, mas quando a gente olha o custo de desenvolvimento, ele não está tão complexo. Mas acho que esse é o principal ponto.
</line>

<line speaker="I">
O passo zero ia ser independente, sendo feito em casa ou não.
</line>

<line speaker="D">
O trabalho principal é ter a observabilidade da governança, ou criar a ferramenta, a plataforma, é mais fácil, podemos fazer internamente. Mas nessa mesma linha, porque temos docenas de companhias de startups fazendo isso agora, recebendo todas as semanas companhias que querem apresentar o modelo de governança, monitoramento, etc. Não sei se vocês tiveram algumas conversas com esse tipo de companhias, mas seria bom que vocês tivessem algumas para contrastar o modelo, que tipo de métricas eles estão seguindo, como estão gerenciando, porque tem muito talento trabalhando nisso porque vai ser um tema bem crítico no futuro.
</line>

<line speaker="D">
Eu acredito que podemos fazer internamente, mas investiria um tempo em captar input das companhias que estão aparecendo agora, especializando-se nisso.
</line>

<line speaker="J">
eu acho que na minha visão tem ficado também mais simples cada vez de fazer isso, porque, vou dar o exemplo do Breno, né, Maria, que tem falado com você, todos os agentes hoje que não estão na Factory, a gente conseguiu que um coordenador nosso, que está lá em CX, fizesse um painel para olhar a saúde dos agentes, tá? Não é a avaliação. Então, assim, acho que também as ferramentas que a gente vai encontrando cada vez vão ficando mais simples para a gente poder medir a saúde do agente. Então, mas o que importa, Ricardo? Tem que olhar também o que está acontecendo no mercado.
</line>

<line speaker="J">
Mas eu queria dar esse depoimento que a gente já tem gente aqui também dentro de casa que não está aqui nesse grupo, que não está com um time técnico que está conseguindo construir esse tipo de ferramenta, sabe? Por isso que o Breno está ali super alinhado com a Maria, inclusive, tá? Sim.
</line>

<line speaker="B">
Acho que só complementando aqui um pouco da Maria sobre o ponto da arquitetura. A forma que o time construiu essa arquitetura é muito modularizada. Então, essa base fundacional é importante, independente de um ferramental que vai agregar tudo isso numa visão de futuro. Então, se a gente daqui a pouco decide que é melhor ir para uma ferramenta X ou Y, ela vai ser facilmente integrada no ecossistema.
</line>

<line speaker="B">
Então dá para a gente fazer essa avaliação e o time tem se atentado a isso.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
Qual é o tipo, as plataformas que a gente já usa, os o que estamos falando, o Langfius, ou...
</line>

<line speaker="C">
ou alguma coisa do estilo...
</line>

<line speaker="C">
Até quando isso não é uma "feature" dessas plataformas que vão desenvolver ou que já tem mas que ainda não aprofundaram porque é uma extensão natural?
</line>

<line speaker="C">
E isso é um pouco... Acho que a preocupação está no...
</line>

<line speaker="C">
na criação de estándares, como todos, se vão criando estándares e a gente desenvolver coisas de algo que vai ter um estándar e que todo mundo vai fazer igual.
</line>

<line speaker="C">
Temos que ter algo, porque a gente tem agentes em produção, mas aí estou tentando me alinhar um pouco com o Renato. Às vezes a gente tenta criar algo muito escalável, E, um...
</line>

<line speaker="C">
não necessariamente a melhor solução no momento como atuava. Acho que isso era...
</line>

<line speaker="D">
Sim, aqui o abordagem é bem prática. Não queremos ter algo rodando porque a partir de janeiro ou fevereiro vamos ter operando a escala vários sistemas aí, então precisamos ter algo.
</line>

<line speaker="D">
Mas sim, é um tema que está aberto, podemos ir vendo nos próximos meses, mas também, talvez, a outra parte que é importante, a parte do modelo operacional, porque aqui estamos falando só da plataforma, mas depois temos que definir, seja com esta plataforma e sua evolução a futuro, seja com um fornecedor externo, qual é o modelo operacional. Então, isso que vimos falando da camada N1, pessoas especializadas em monitoramento em tempo real, que perfil de pessoa precisamos ter, dentro da casa ou não, como vamos movimentando o time de modelo antigo ao modelo novo para esse novo papel de N1, como queda o papel do transbordo, isso temos que ir definindo também, porque vamos precisar operar desse jeito nos próximos meses.
</line>

<line speaker="D">
O Renato, isso é mais da sua área, não?
</line>

<line speaker="B">
Sim, e acho que só pegando um gancho final para fazer um comentário bem rápido, eu acho que quando a gente olha para a observabilidade, a tendência é que essas plataformas, seja o Datadog ou seja o LinkFuse, elas consigam ter uma observabilidade mais ampla no mercado de futuro, mas a diferença do agent ops para mim está na operação. Conseguir operar esses agentes, eu acho que não vai ser o foco dessas plataformas, que é uma das coisas que a gente pretende fazer nas próximas ondas.
</line>

<line speaker="B">
Que tem relação...
</line>

<line speaker="C">
Por exemplo, Databricks. Databricks, afinal, é ferramenta de consumo e é um jeito de estruturar o mundo.
</line>

<line speaker="C">
Sim.
</line>

<line speaker="D">
É uma conversa que nos vai permitir entender bem o que queremos fazer. Em qualquer caso, trabalhar bem o modelo de governança, o modelo operacional, métricas, como se tomam as decisões, etc. Mas, eventualmente, no próximo ano, podemos decidir mudar ou não para uma ferramenta de um fornecedor, se tiver sentido.
</line>

<line speaker="B">
Sim.
</line>

<line speaker="B">
Bom, eu acho que aqui a gente acabou fazendo já as discussões, não sei se tem mais algum ponto e podemos passar aqui para o Zandana.
</line>

<line speaker="C">
Acho que é mais um tema estrutural que você falou no começo, o aumento de custos, e a gente ir fazendo o scaling down dos modelos. Tem o scaling down para modelos não de fronteiras, mas modelos um pouco anteriores e também para modelos open source. E depois está o mundo da criação de modelo próprio. Alguém está olhando para isso? Especialmente para tarefas simples, onde é basicamente fazer um atendimento, fazer um trabalho de back-office, algo que é específico nosso.
</line>

<line speaker="C">
que não precisa de muita coisa. A gente chegou a fazer algum análise das realizações que estão fazendo com o projeto.
</line>

<line speaker="B">
Eu não vi aí, mas acho que o Masuki vai falar a mesma coisa que eu. Eu e o Masuki estamos conversando com a OMI, por exemplo. A gente teve um papo até na próxima semana com eles. A gente teve um papo essa semana. Temos um papo na próxima semana com foco justamente em treinamento de modelos, Small Language Models, para tarefas bem específicas. Então a gente vai explorar um pouco melhor a plataforma deles, entender o que seria possível da gente fazer ou não.
</line>

<line speaker="B">
Mas a gente está começando a abrir uma frente para investigar essas possibilidades de ter modelos dos proprietários com funções muito específicas.
</line>

<line speaker="D">
Mas nesse tema, se estamos falando de modelos fundacionais, temos modelos de Lenguagem e modelos de outro tipo, modelos baseados em Transaxóis.
</line>

<line speaker="D">
Modelos de Lenguagem, a minha hipótese é que não vai ter sentido, porque Qualquer coisa que possamos fazer, um Small Language Model, vamos ter no mercado Small Language Model que vão ser tão baratos que fazer, desenvolver internamente não vai ter sentido.
</line>

<line speaker="D">
O mesmo jeito que os modelos de FAS1 são muito baratos para o performance que eles têm. Outra coisa é modelos baseados em transações, que não existe um estándar no mercado, como nos modelos de Lenguagem, e que podemos aproveitar o histórico de transações, que é o que estão fazendo o Nubank, o Revolut, os grandes bancos, etc. Essa sim é uma linha que podemos explorar ou não. O problema é que o histórico transacional que temos é muito menor novos bancos, mas ainda com isso temos também um volume que em um momento dado pode ser interessante.
</line>

<line speaker="D">
Agora mesmo não é o foco, é isso ou não é?
</line>

<line speaker="D">
Podemos pensar sobre isso.
</line>

<line speaker="I">
Para ser breve aqui, a gente vem reduzindo os custos do nosso agente back-office, muito repensando o que dá para ir para algoritmos em Python, numa visão de machine learning. Então, nem sempre precisa estar dentro de um LLM, porque a inteligência artificial, hoje, a LLM é uma das caixinhas do que ela tem dentro, e a gente vem tentando fazer essas simplificações para consumir menos tokens, porque simplifica o prompt e o que pode ir para código via Python está ficando em anexo dentro do agente.
</line>

<line speaker="I">
A gente divide vários componentes e vai fazendo essas quebras. Isso vem ajudando bastante. Todas as vezes que a gente refatora o agente, conseguem encontrar as oportunidades e lançam com esse viés de o que dá para simplificar sem perder performance.
</line>

<line speaker="K">
O apóstolo Diqui?
</line>

<line speaker="K">
Deixou.
</line>

<line speaker="L">
Vocês estão vendo minha tela, não? Está pra...
</line>

<line speaker="L">
Boa.
</line>

<line speaker="L">
Bom, vamos lá, gente. Bom dia. Volta de ferro animada por aqui.
</line>

<line speaker="L">
Vou apresentar aqui a Factory Initiative Collection, Começando aqui por alto 1 a 30. Então, a gente já está há um bom tempo com 100% do que passa ali pelo WhatsApp em alto 1 a 30 no agente.
</line>

<line speaker="L">
Nossa taxa de transbordo tem rodado na casa dos 15%, para esse mês é a mesma coisa. O grande ponto de atenção e problema mesmo desse mês foi justamente a conversão. E aqui, quando eu trago conversão, eu trago conversão de contato para pagamento. Então, o quanto o cliente entra em contato, ou enfim, a gente entra em contato com ele, ele responde. para um pagamento. Então vocês podem ver que teve uma queda aqui, uma projeção de queda para novembro.
</line>

<line speaker="L">
embora a gente tenha começado o mês 10% acima da nossa meta, mas a gente foi fortemente impactado aqui por instabilidade no uso do agente, que eu vou detalhar aqui nesse slide aqui para ficar um pouquinho mais claro. Então, aqui a linha verde é a nossa conversão diária por dia útil aqui no mês de novembro e a linha tracejadinha aqui é a conversão de outubro, só para a gente ter uma referência do quanto que caiu, diferente ao mês passado. Então, essas caixinhas pretas e laranjas aqui são os problemas que a gente teve e, tentando resumir aqui, eles se concentram em infraestrutura e na parte do Recupera barra Square de Collection.
</line>

<line speaker="L">
Então, como vocês podem ver aqui já no sétimo dia último, a gente teve um problema ali de saldo de saldo PNA gerado, aproximadamente uma hora, a gente ficou com os agentes fora do ar, teve um impacto de conversão, mas o grande impacto, ou os grandes impactos, vieram na segunda-feira aqui do dia 16 do 11, na semana do dia 16 do 11, a gente teve alguns problemas. Então a gente teve aqui, falha de tubo, a gente teve o rollout de política de desconto que não deu certo, aí a gente teve erro na infraestrutura do Congre, na chamada do Tuílio, da Tuílio, perdão, e tivemos também ...de renegociação em flex lento e sem conclusão por duas horas, além de erro no cálculo e falha com o invoice na data prévia que é inconsignado.
</line>

<line speaker="L">
que foi um erro que eu quis trazer, embora não afete aqui os conversão de hábito.
</line>

<line speaker="L">
Esses problemas foram todos concentrados aqui nessa semana e aí depois a gente voltou para uma conversão mais normal, porém, a gente ainda enfrentou novos problemas que foram esses três aqui embaixo principalmente.
</line>

<line speaker="L">
e todos relacionados à lentidão, que causaram, melhor dizendo, lentidão na resposta do cliente. Esse daqui é o mais crítico, ainda estava ativo ontem, quando eu cheguei de férias, eu mesmo abri um bop para ele, para que a gente conseguisse escalar e resolver mais rápido. E, basicamente, ontem, no fim do dia, estava eu, o Léo, o time de communication, conversando e tentando resolver o problema.
</line>

<line speaker="L">
Com uma mediana de 10 minutos para responder ao cliente no WhatsApp. Então, estava bem crítico. E, enfim, hoje de manhã, no fim do dia de ontem, na verdade, a gente já subiu...
</line>

<line speaker="L">
duas TRs que deveriam diminuir essa lentidão para em torno de dois minutos, ainda não é o ideal, mas já melhora bastante, e aí voltar às conversões que a gente estava tendo antes. E aí, só para reforçar, a gente começou o mês muito bem, a gente começou até 10% acima da meta que a gente tinha no mês, mas com esses problemas que a gente enfrentou, acabou caindo aqui a conversão. Tio, quer trazer alguma coisa?
</line>

<line speaker="D">
O desafio é que temos que trabalhar no modelo operacional, porque por um lado temos que tratar de minimizar este tipo de inestabilidades, falhas das ferramentas, etc. Mas sempre vamos ter algumas. Então o desafio é como temos um modelo operacional que não seja o modelo tradicional de que André, você viu problema, abriu um bope, se oficou em uma fila. Não podemos ter esse mesmo processo quando toda a operação vai estar dependendo disso nos próximos meses.
</line>

<line speaker="D">
em todas as áreas, em vendas, em cheques, em coleções, etc. Então, em paralelo a ter a plataforma, o que Maria e o Tim estão trabalhando mais como capacidade de plataforma para monitorar, etc., temos que pensar como temos um modelo operacional de resolver este tipo de alertas, quedas, etc., de outra forma, muito mais rápida, muito mais automatizada, com observabilidade direta, etc., né?
</line>

<line speaker="B">
Acho que só complementando aqui alguns pontos bem rápidos, específicos, mas sobre o incidente, os incidentes de modo geral, acho que sobre o primeiro, a gente está em conversa com o PNI para fechar uma negociação e não ter mais esse problema na questão do saldo, embora dê para a gente implementar aqui também um desvio automático para os modelos que estão disponíveis no Bedrock, mas quando a gente testou no Bedrock, Tivemos alguns problemas específicos, por isso que a gente reverteu tudo, mas esse a gente deve solucionar.
</line>

<line speaker="B">
Alguns deles estão mais relacionados com os incidentes de segurança e as mudanças que a gente teve que fazer mais aceleradas nesse processo, que gerou algum side effect, acho que dentro do normal e da medida do possível do que se dava para se fazer.
</line>

<line speaker="B">
Já esse de performance do tempo médio esperado para uma resposta, esse é um problema interno mesmo, é um problema de escalabilidade que a gente está tendo no Intelligence Porter, principalmente, a qual a gente está investigando junto com os times.
</line>

<line speaker="C">
Basicamente, o que acontece é que toda a nossa chamada acaba sendo síncrona, então a nossa fila começa a acumular muitas chamadas ali, ela não está escalando da maneira que ela deveria, Até se perdendo.
</line>

<line speaker="C">
clássica, e aí garantir que temos o que pede em mesuramento. E a outra que ia falar aí é analisar as dependências. Este negócio de recuperar como dependência me dá uma angústia danada, porque me parece que é uma ferramenta que a gente adotou de forma errada faz dois anos e provavelmente em algum momento a gente vai ter que desplugar ou recuperar daquelas dicas, aquela coisa meio que bizarra, Esse análise de dependências, especificamente em collections, seria bacana que vocês fizeram, sabe?
</line>

<line speaker="C">
Mapa de sistemas, dependências, quanto posso simplificar tudo isso que eu tenho?
</line>

<line speaker="C">
É...
</line>

<line speaker="C">
Sempre que mudamos para a gíngua de gestão e relacionamento com clientes, temos que repensar o mapa de sistemas porque pode ser que esteja ultrapassado. Recuperar era nosso centro.
</line>

<line speaker="C">
Eu imagino que o Recuperar deixará de ser nosso centro. Era um monolito lá.
</line>

<line speaker="L">
Eu tenho conversado com ela e basicamente é isso que estão planejando mesmo, sair do Recupera, deixar de ter o Recupera como centro e ter ali as nossas APIs, MCPs, enfim, direto para a Collection.
</line>

<line speaker="L">
onde a gente não vai ter tanta dependência da superfície.
</line>

<line speaker="C">
Mas façamos aí a análise, sabe? Tentar que o novo paradigma nos dure 3, 4 anos, sabe? É fazer o pensamento, sabe? Não é só vou desplugar e vou plugar em outra coisa que é a coisa que eu tenho e às vezes não sei se eu pensei direito ou não, né?
</line>

<line speaker="C">
Ele é bom, enfim.
</line>

<line speaker="C">
A primeira cotação do dólar hoje é 5,53. Vamos, gente!
</line>

<line speaker="J">
Vamos, Trabuco! Deixa eu só acrescentar uma coisa aqui.
</line>

<line speaker="C">
É louco, é louco. Este negócio, Trabuco que é o cara que quebrou o Bradesco praticamente. A gente está feliz que ele tome a facenda. Tudo bem.
</line>

<line speaker="J">
Isso é Brasil. Mas deixa eu só, eu acho que tem um ponto que eu recupero aqui, mas acho que tem um ponto aqui, Tiago, que afeta sales e CX e collections, que é a plataforma de comunicação. Então, assim, a gente tem constantemente alguns problemas ali na plataforma, a gente teve um segunda-feira lá, de atraso lá das mensagens. Não estou querendo apontar aqui o problema que eu acho que é normal de acontecer, eu acho que o ponto é, a plataforma de comunicação precisa ser monitorada muito de perto.
</line>

<line speaker="J">
enquanto a gente não encontra o que a gente está falando, porque isso impacta diretamente.
</line>

<line speaker="J">
como a gente está funcionando ali na Twilio e as mensagens, cara. Assim, a gente está agora vendo lá aquele caso lá das mensagens com o reader que tem que ter, do nome da gente, e a gente está com a Twilio. O meu ponto é, como é que a gente consegue estar mais perto disso, tá? Em termos de previsibilidade de gestão. Eu sei que você está ali com a Jéssica, mas eu acho que isso, não sei se a gente tem que ter um painel que a gente consiga acompanhar.
</line>

<line speaker="J">
Eu não tenho acesso a esse painel, por exemplo, entendeu? Da Twilio, como é que está o envio de mensagens, se isso está acontecendo. Eu até marquei uma reunião com a Jéssica para poder entender um pouco disso melhor. Ela me mandou ali um HTML do que está acontecendo, mas deve ter um relatório de saúde ali da Twilio, da forma de comunicação, para a gente poder olhar isso no dia a dia, entendeu? Então, estou tentando trazer porque acho que tem a ver com esse ponto.
</line>

<line speaker="B">
Sim, o time construiu, algumas monitorias não tinham mesmo, aí depois do incidente a gente acabou construindo essas monitorias e alertas, e a gente está evoluindo nessa parte de telemetria para fazer todo o acompanhamento necessário. Alguns monitoramentos acabam não sendo tão simples de construir ali de bate-pronto, que a gente vai evoluindo a cada problema que a gente vai pegando. E outra coisa também que a gente priorizou agora para fazer nas próximas semanas é um...
</line>

<line speaker="B">
stress-trust ali na infraestrutura como um todo para pegar gaps e o que precisa ser evoluído do ponto de vista de escalabilidade do produto também.
</line>

<line speaker="L">
Boa. Só um comentário rápido sobre essa questão do modelo de gestão, Sérgio Forcano. Aí, Léo, se quiser me complementar aqui, o time, até durante minhas férias, construiu um agente de BI Se você puder falar um pouquinho aí, Léo, acho que vale a pena.
</line>

<line speaker="M">
Beleza, ele é muito inspirado no que a gente conduziu no processo de self-healing quando eu estava...
</line>

<line speaker="D">
Estou na BR, aqui na...
</line>

<line speaker="M">
Ele é um agente que monitora diversos locais, ele está fazendo um acidente aqui parado, mas estou indo para lá. Falou? Obrigado. E assim que ele nota uma inconformidade, então alguma variável que mudou, nessa fase ele está avisando dentro do Slack.
</line>

<line speaker="M">
Então, ele manda uma mensagem no canal, onde está todo o time, e o time já começa a investigar. A ideia é que, no longo prazo, ele já consiga abrir o ticket, ele consiga fazer a correção do problema, seja para onde caber ou no GitHub, e a gente consiga ter um pouco mais de agilidade na solução desses problemas, se elas funcionarem.
</line>

<line speaker="M">
O único que eu acho que o que estamos pedindo é ter quanto antes o modelo de gestão, inclusive sendo manual, ter mais claridade sobre quais são as responsabilidades das pessoas, como o processo de automaíses, etc.
</line>

<line speaker="D">
para começar com esse modelo quanto antes. Depois podemos ir automatizando. Tudo que alguém possa automatizar desse modelo ou fazer com alguém é perfeito. Inclusive com partes manuais vamos precisar de pronto esse modelo operando.
</line>

<line speaker="L">
Sim, perfeito. Uma coisa não exclui a outra, pelo contrário.
</line>

<line speaker="L">
Boa, beleza. Então, esse aqui foi o que aconteceu aqui, enfim, está acontecendo ainda, que esse daqui ainda está ativo, aqui no meio de 1 a 30 e indo para 31 a 60, os problemas de 1 a 30 também impactaram aqui no 31 a 60, então a gente estava numa crescente legal aqui com relação à conversão e dentro do mesmo novembro também, no início de novembro, a gente chegou até a colar na conversão aqui do consultor, Acabou caindo aqui a conversão.
</line>

<line speaker="L">
Enfim, acho que não preciso chover no morado aqui, estou fazendo duas discussões.
</line>

<line speaker="L">
Mas, por exemplo, já estão endereçados e se tudo der certo hoje a gente resolve 100% deles. Uma coisa que falta ainda é que no dia 16 a gente teve esse rollout aqui da nova política de desconto que ajudaria bastante na conversão aqui do agente de 31 a 60 e ela rolloutou, mas como deu problema, pivotou, voltou para trás e aí não estava... ainda, e é impossível que isso seja feito, então estou falando ali com a Nalu também para entender prazos e quando isso vai acontecer.
</line>

<line speaker="L">
Porque esse é um diferencial aqui na faixa do 31 a 60, que o consultor consegue oferecer desconto e o agente de aula hoje não oferta desconto, ele oferta praticamente isenção só de juros de multa. Então, essa é a diferença aqui dos...
</line>

<line speaker="C">
das duas pessoas, vamos dizer assim. Agora, passando para o Xuxa.
</line>

<line speaker="C">
sobre isto. Tá bom?
</line>

<line speaker="L">
Tá bom, é isso.
</line>

<line speaker="L">
Passando aqui para CX, então, agora olhando para texto, depois eu vou entrar em voz. Então, onde que a gente estava aqui? Em julho e agosto a gente estava com 100% do atendimento, 56% da retenção. E agora para novembro, a novidade é que a gente entrou no WhatsApp e aí tem alguns outros pontos aqui. Mas no chat a gente subiu a retenção para 66%, com a entrega de duas novas features aqui, que é a antecipação de parcela, gravou a minha carta de dictação.
</line>

<line speaker="L">
E o WhatsApp que entrou no dia 9 entrou com uma retenção menor, entrou com uma retenção de 39%, e eu já vou mostrar mais para frente, mas basicamente os motivos de contato que vem pelo WhatsApp são diferentes do motivo de contato que vem pelo chat.
</line>

<line speaker="L">
Eu estava conversando com o Léo ontem no fim do dia sobre isso e basicamente o cliente que entra pelo chat, ele está no aplicativo. Então ele já resolve algumas coisas ali pelo aplicativo mesmo. O cliente que vem pelo WhatsApp, não. Ele pode inclusive nem ser um cliente. Então muda aqui o público e aí muda também a retenção e possivelmente vai mudar inclusive o nosso foco. A gente vai aprender aqui, a gente tem um plano, mas a gente vai aprender aqui durante a escala do WhatsApp A gente não antecipa alguma feature que a gente queria fazer depois, enfim, por questão de volume no WhatsApp. Então, hoje, nossa retenção total está em 59% no texto, por causa desse ponto do WhatsApp que eu comentei.
</line>

<line speaker="L">
Então, aqui, não vou passar tão no detalhe, mas, basicamente, estão todas as entregas que a gente quer fazer no texto para chegar a aproximadamente 80% de retenção no final de fevereiro. Isso aqui tem uma demanda aproximadamente uma feature por semana, uma semana e meia mais ou menos de entrega e aqui estão os pesos dessas entregas e de novo com a vinda do WhatsApp talvez mude uma coisa que aconteça antes da outra mas o plano não muda.
</line>

<line speaker="L">
Lembrando que esse plano aqui conta com as duas pessoas a mais que a gente ainda não conseguiu fechar a gente tem conversa hoje para fechar isso inclusive é tanto a pessoa técnica quanto a pessoa mas bp negócio ali para tocar esse plano e nos ajudar a chegar mais rápido nesse nesse 80 porcento tá Fala, Leandro.
</line>

<line speaker="M">
Só comentar que o WhatsApp também escalou em volume, porque a gente precisou remover o telefone de alguns canais, então a gente priorizou o atendimento por WhatsApp. Então aumentou bastante o volume por lá, e daí tem essa questão que a retenção ainda é um pouco mais baixa do que o chat.
</line>

<line speaker="L">
Perfeito.
</line>

<line speaker="N">
Só um na peruca. Rapidinho, Ricardo, só corrigindo. Não é que a gente precisou. A gente decidiu fazer isso por causa do aumento do acúmulo que a gente teve na semana retrasada e...
</line>

<line speaker="N">
Deu certo também.
</line>

<line speaker="M">
Perfeito, correto. Eu me expressei mal, mas é exatamente esse ponto. Foi uma decisão pensada para melhorar a qualidade da forma como a gente estava atendendo. Só uma pergunta. Por que estamos planejando uma future por semana?
</line>

<line speaker="M">
Aqui tem muito a ver, Furcano, com também o que a gente combinou com o CX. Aqui também, primeiro ponto, a gente precisa desse tempo para conseguir fazer a implementação e os testes, e a gente tentou levar o mínimo de tempo possível, porque isso impacta o plano também de CX. Então, aqui está muito casado com aquela escala de headcounts que a Elo traz nas reuniões CX. Então, a gente precisa entregar com esse tempo para a gente conseguir diminuir o transbordo, E a gente conseguir combinar a quantidade de headcounts que a gente tem em CX.
</line>

<line speaker="D">
Minha pergunta é em senso contrário.
</line>

<line speaker="D">
Por que não podemos fazer dois fitos por semana?
</line>

<line speaker="M">
Perfeito. Aqui foi um tempo que é... Esse é o nosso tempo histórico para construir features com o tempo que é...
</line>

<line speaker="M">
que com a estrutura de time que a gente tem. Se a gente conseguir, como o Zandana comentou, conseguir o reforço para o time, aqui a gente pode repriorizar esse plano.
</line>

<line speaker="D">
Mas se unimos isso com as métricas de software development, estamos aumentando a produtividade de RRs por developer cada semana, então, isso também deveria melhorar semana a semana, então, em janeiro, três fitos por semana ou algo assim, não é? Leo Cruz.
</line>

<line speaker="C">
Bruno, a gente está escutando aqui uma conversa como se fosse de 2014.
</line>

<line speaker="C">
Uau, 2024!
</line>

<line speaker="C">
A gente na Agenda de Arquitetas não pede recursos. Pedimos tokens, pedimos grana, mas não pedimos recursos. Então eu não entendo porque a gente não agenteza o processo de deploy de agentes. Não estou conseguindo entender. Só os que estão melhores posicionados para automatizar o seu próprio trabalho fazem isso. Não nos dediquemos a automatizar o trabalho de outros e não o nosso próprio trabalho. É o primeiro que temos que automatizar.
</line>

<line speaker="C">
Faz todo sentido, a gente vai trabalhar então para pensar em como a gente consegue estruturar esse novo cenário.
</line>

<line speaker="D">
Eu acho que não estamos tanto questionando o tempo do planeta, mas dediquemos uma semana a pensar qual é a melhor forma de trabalhar para tratar da maior produtividade e desenvolvimento de classes escritas. De novo, é o Plex versus CapEx, tá? É um bom tempo dedicado. É tempo dedicado que depois vocês vão poder redirigir ao resto do programa, etc.
</line>

<line speaker="D">
Pessoal, temos que ir fechando, um minuto e fechamos.
</line>

<line speaker="L">
É, exato. Bom, aqui super rápido, vou passar os slides aqui de texto ainda, né? Então, só para vocês verem que realmente a gente subiu aqui com as entregas, com a retenção de chat, mas o WhatsApp entrou aqui nos 39%, mais ou menos. Aqui eu ia explicar, mas vou passar rápido também, a diferença entre o chat e o WhatsApp. Então, basicamente, mesmo os motivos de contato, qual que é o percentual em cada um deles, né?
</line>

<line speaker="L">
Então, é só para reforçar o que eu já trouxe antes, de que os motivos estão mudando no WhatsApp, não são os mesmos, e, de novo, isso pode mudar o nosso plano, inclusive, de lançamento de features. Aqui, falando de voz, vou pular aqui para esse slide, a gente decidiu seguir com Eleven Labs, comparando com a Twilio. A gente teve aqui três pontos principais que nos levaram a decidir pela Eleven Labs, que basicamente foram latência, aderência ao roteiro e alucinação.
</line>

<line speaker="L">
Então, como vocês podem ver, a barrinha verde aqui ficou melhor que a Twilio nos três indicadores e a gente vai fazer, vou pular aqui, a gente vai fazer testes semanais com a Twilio, desculpa, com a Eleven Labs, então seguindo esse cronograma, para que em meados de janeiro a gente já tenha aí uma forte escala em voz dentro do CX.
</line>

<line speaker="D">
Então, isso significa que agora paramos o desenvolvimento do modelo interno com a Twilio.
</line>

<line speaker="D">
Ok? Focamos no modelo com a plataforma de 11 Labs. E quando já alcançamos o performance, podemos abrir de novo essa conversa.
</line>

<line speaker="L">
sempre feito um parecido assim parecido com o que a Maria trouxe a gente não teve que ter um trabalho jogado fora vamos dizer assim né porque a gente desenvolver com a trilha foi necessário com ela velho então foi chegou o tempo igual aqui eu não vou passar mas é um exemplo de ligação de dois minutos com o cliente real já da própria velhete quando eu falo testes é testes já em produção já com os clientes então não vai dar tempo aqui mas seria legal se você pudesse ouvir a obrigação boa André, está a ligação e depois...
</line>

<line speaker="C">
As empresas que gostam de se vender assim mesmo, eles mostram a ligação e o que a máquina está pensando ao mesmo tempo que a ligação está acontecendo. O racional da máquina. E podemos mandar um vídeo? Beleza.
</line>

<line speaker="L">
A gente tem na Lever Labs. A gente manda para você. Aqui só um pequeno adendo de que hoje o agente de voz basicamente tira dúvidas. Então ele não está conectado com nenhuma ferramenta, com nenhuma tool, assim como o agente de texto está. Então hoje a previsão aqui é que esse agente consiga reter 20% das ligações e os demais contatos ele teria que transbordar. Mas tudo bem, é normal, a gente fez isso com texto, evoluindo, já estamos chegando na casa dos 60, 70% de retenção, mas só para explicar que voz tem esse desafio de conectar as ferramentas e manter a latência abaixo de um segundo.
</line>

<line speaker="C">
Ah, uma...
</line>

<line speaker="C">
Bom, então...
</line>

<line speaker="C">
Cara, que a gente tem que fechar.
</line>

<line speaker="C">
Os desafios da latência, eu entendo eles quando um cliente... isso é reativo, não é proativo. O cliente liga para a gente ou a gente liga para o cliente?
</line>

<line speaker="L">
A gente liga para a gente.
</line>

<line speaker="C">
A gente identifica o nome da pessoa, por um tema de segurança, etc.
</line>

<line speaker="L">
Pelo telefone a gente identifica quem é a pessoa. Se a gente não consegue fazer essa identificação, não tem o cadastro, daí a gente pergunta.
</line>

<line speaker="C">
Perfeito. Não, mas exatamente, se toda a gente faz a validação, que igual se não telefone com o agente agora mesmo ou não?
</line>

<line speaker="C">
Apesar de não entregar informações conectadas ao sistema, sim que fazemos essa conexão para validar a identidade.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="L">
Se o cliente quer mais informação sobre o processo dele, ele te vai trazer.
</line>

<line speaker="C">
Então, quando eu faço a validação da pessoa, o normal seria que a gente conseguisse, de alguma forma, predecer, de alguma forma, o que a pessoa vai querer.
</line>

<line speaker="C">
Ou até que eu poderia bater todas as informações daquele cliente que a gente tem e repassar para um sistema para evitar esses problemas de latência, ter que ir fazendo consultas. Faz sentido? Podem explorar um pouco isso para tentar não ficar aqui focado em algo que capaz que já tenha solução, tá bom?
</line>

<line speaker="L">
A gente não tinha nunca falado.
</line>

<line speaker="M">
Eu só ia comentar, a gente está discutindo como fazer isso em texto, mas faz todo sentido a gente levar para voz. É como a gente recebe mais contexto e entendimento sobre a pessoa para não precisar perguntar coisas que ele mesmo consegue entender sem precisar. Então, a gente já está fazendo essa exploração, primeiro em texto, e voz é mais ou menos o agente de texto que faz a tradução para voz.
</line>

<line speaker="C">
O texto não precisa tanto, porque tem menos desagradável.
</line>

<line speaker="D">
O tema de latência, isso que comentam tem a ver com o trabalho de memória compartilhada, que estamos avançando aí também, de que a gente pode ter a memória não só das conversas dele, mas do resto da gente, do resto da companhia, etc. E, logo, o tema de latência tem algumas mecânicas próprias que já falamos no canal do Slack, como de trabalhar token a token, em vez de trabalhar com cada mensagem, tratar de antecipar, Eu acho que estamos já em um segundo, mas com as novas ferramentas a conectar, temos que continuar melhorando.
</line>

<line speaker="D">
Vamos correr por aqui, nesse tema, que estamos super atrasados com vós. A sensação é que a gente ainda está uma década atrás. Um abraço. Eu diria a sério que em performance estamos praticamente lá.
</line>

<line speaker="D">
Se você escuta os exemplos, pode ver que temos praticamente resolvido o problema de performance pendente dessas ferramentas, etc. Temos que conectar e temos que escalar mais. Eu acho que temos um bom avanço lá.
</line>

<line speaker="B">
É, só conectando o ponto do Ricardo sobre memória transversal, tem uma atualização no documento ali de como está o andamento disso, mas estava para leitura síncrona mesmo, só recomendo a leitura para quem tiver curiosidade.
</line>

<line speaker="L">
Boa, não deu tempo de passar aqui o slide do agente único.
</line>

<line speaker="C">
Será que a gente bota aí no InPerson uma conversinha sobre memória transversal?
</line>

<line speaker="C">
Eu mando para você, Thiago, e você convida as pessoas que você considere. Pode ser na quarta para poder conectar, ou seja, quarta ou quinta melhor. Beleza.
</line>

<line speaker="B">
Obrigado, gente.
</line>

<line speaker="L">
Tchau, tchau.
</line>
