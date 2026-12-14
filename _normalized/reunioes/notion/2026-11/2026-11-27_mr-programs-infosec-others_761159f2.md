---
title: "MR-Programs: Infosec & Others ‣"
date: 2026-11-27
datetime_madrid: "2026-11-27 16:08"
datetime_brt: "2026-11-27 12:08"
source: notion-meeting-notes
notion_page_id: 425ed3be185b81348c66d868761159f2
notion_url: "https://app.notion.com/p/425ed3be185b81348c66d868761159f2"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 8248
raw: _raw/reunioes/2026-11-27_mr-programs-infosec-others/notion-761159f2.md
raw_id: reu-2026-11-27-mr-programs-infosec-others
---

# MR-Programs: Infosec & Others ‣

## Resumo

### Tarefas

- [ ] Realizar testes de restore de banco de dados produtivo em dezembro, testando com aplicação real em stage e produção
- [ ] Fazer rollout da estratégia de backup para os bancos de dados da organização SCD
- [ ] Iniciar engajamento de observabilidade com o time de Cartão de Crédito no início de dezembro
- [ ] Comunicar à ANPD os dados expostos no incidente (98 titulares + 669 no consignado + 634 contas acessadas)
- [ ] Fazer análise inicial de mapeamento de ativos criptográficos e estimar esforço para migração para criptografia pós-quântica (Ricardo levantou; equipe concordou em aprofundar)
- [ ] Garantir visão única do inventário de IA entre Thiago, Mateus e Maria, unificando esforços paralelos
- [ ] Compartilhar acesso ao inventário de IA (SISP) com os participantes (Thiago solicitou)
- [ ] Continuar força-tarefa de duas semanas no contexto de banking para resolver apontamentos críticos no fluxo de desembolso
- [ ] Evoluir o "panic button" (red button) de desembolso — atualmente acionamento manual; avaliar trigger automático por horário
- [ ] Fechar fundação de Multi-Region até o fim do ano: backup em outra região + capacidade de virada via runbook

### Progresso

<b>Programa de Resiliência</b>

- <b>Classificação de aplicações:</b> 397 aplicações mapeadas, 244 classificadas; \~150 candidatas a decomissionamento — potencial de chegar quase à totalidade das apps produtivas classificadas
- <b>Observabilidade:</b>
  - Plugin com 3 skills lançado no portal do desenvolvedor: diagnóstico de logs/ruído, acessibilidade para deficiência visual (consulta por linguagem natural) e co-pilot para criação de monitores como código
  - Integração AI Factory + Squad de Observabilidade: observabilidade agora considerada <i>by design</i> no Harness — novas features já nascem com ADR de observabilidade
  - Hermes evoluindo além do time de AI Factory, padronizando práticas de desenvolvimento em outros times
  - POC com Datadog desde outubro: expansão do DBM para Tier 0 e Tier 1; agente [Bits.ai](http://Bits.ai) iniciando investigações autônomas em incidentes — caso de 23/10 identificou causa raiz (transação bloqueada em BD) que antes levaria horas
- <b>Estratégia de Backup:</b> Rollout produtivo realizado em 18/11 — 3 cópias por banco: local (mesma conta), segunda região e terceira conta separada com vault de segurança e proteção contra exclusão
- <b>EKS Automode:</b> Ativado — AWS assume maior responsabilidade de atualização; antes a plataforma ficava 11 meses desatualizada no ano
- <b>Multi-Region:</b> Infraestrutura e rede disponíveis; aguardando testes de restore em dezembro para conectar com virada de região

<b>Programa de Maturidade em Segurança (InfoSec)</b>

- <b>Maturidade global:</b> 2,46 (meta: 2,5 para dezembro de 2026); expectativa de superar a meta ainda esse ano
- <b>AI First:</b> 46,7% das atividades já com impacto de IA; meta é chegar a 92%
- <b>Argus (IA proprietária do CISP):</b> Em desenvolvimento — agrega postura de segurança em tempo real; atualmente só leitura; futuramente tomará ações autônomas. Demo ao vivo realizada na reunião
- <b>Inventário de IA:</b> 648 itens catalogados (agentes, modelos, plataformas, ferramentas, skills, plugins); 462 sem dono definido
- <b>Endpoints:</b> EDR instalado em 98% das máquinas; todo tráfego tunelado pela Cloudflare (ARP); cifragem de discos em andamento; \~35 mil vulnerabilidades corrigidas nas estações de trabalho
- <b>CIRA (detecção e resposta):</b> Tempo médio de detecção: 2 minutos; tempo de reação de analista: 11 minutos; 25% dos alertas resolvidos de forma autônoma; 75% com triagem por IA
- <b>Gestão de acessos (Okta):</b> 73% atendidos no prazo, processo ainda muito manual; Okta deve automatizar >90%, reduzindo \~2.000 chamados para \~150
- <b>Pentest:</b> 76 achados; 24 corrigidos (31%); pentesting agêntico acelerará descoberta de novas vulnerabilidades
- <b>Incidente encerrado formalmente (26/11):</b> Atacante fez reconhecimento — acessou 892 de 3,8M de cadastros no consignado e 100 de 867K no home fin; 634 contas acessadas via credencial vazada; sem perda financeira registrada; ANPD a ser notificada

### Bloqueios

- <b>Vulnerabilidades de autorização não detectáveis por SAST:</b> As exploradas no incidente só são identificadas via pentest manual — impossível cobrir centenas de aplicações 100% com pentest agêntico no curto prazo
- <b>Risco de autonomia excessiva dos agentes de IA:</b> Discussão em aberto sobre o equilíbrio entre abrangência e profundidade das ações autônomas — risco de bloqueios incorretos (ex: bloqueio acidental de empresa parceira ontem)
- <b>Criptografia pós-quântica:</b> Sem mapeamento de ativos criptográficos nem estimativa de esforço de migração; certificados (ex: Dataprev/HSM) são o ponto mais frágil; dependência do governo brasileiro definir algoritmos
- <b>Inventário de IA incompleto:</b> 462 dos 648 itens sem dono; risco de scripts/apps pararem se o responsável sair da empresa; esforços paralelos de inventário ainda não unificados
- <b>Argus — risco de segurança da própria ferramenta:</b> Acesso não autorizado ao Argus exporia informações estratégicas de infraestrutura mesmo sem escrita; pen tests do Argus ainda pendentes
- <b>Red button de desembolso:</b> Trigger automático ainda não maduro para produção; risco de falso positivo fora do horário comercial sem humano disponível para intervir

## Transcrição

<line speaker="A">
Boa, vai sim. A gente está tentando achar um meio termo também para não ser tão rígidos e não bloquear tudo, né? Essa ideia, encontrar um meio termo disso para que deixe a galera segura, mas não crie muitos controles, né? Se a gente começa a colocar controle, controle, controle... Também aquilo a gente não consegue nem usar mais, né?
</line>

<line speaker="A">
Mas é isso, a gente está pensando em umas ideias bem interessantes aqui.
</line>

<line speaker="B">
Vamos, vamos com a silência.
</line>

<line speaker="C">
Bora!
</line>

<line speaker="C">
Bom, então só passando aqui rapidinho o que a gente vai ver, evolução geral do programa, e aí passando sobre cada uma das iniciativas que compõem o programa de resiliência, tá?
</line>

<line speaker="C">
Aqui está uma visão geral, classificação de aplicações, observabilidade, estratégia de backup e multi-region. Então, falando de classificação de aplicações, aqui a gente vem crescendo mês a mês, mas é um trabalho muito mais orgânico agora, da própria engenharia fazendo a classificação das aplicações e também na iniciativa que a gente tem de observabilidade, onde a gente está repassando, olhando os monitores, a gente também é uma das etapas aqui que obrigatoriamente a gente faz.
</line>

<line speaker="C">
Tá?
</line>

<line speaker="C">
E aí, falando de observabilidade, acho que destaque agora No último mês, a gente disponibilizou um plugin com três skills de observabilidade já no portal do desenvolvedor. Então tem uma ali que permite aos desenvolvedores fazerem um diagnóstico do que tem de ingestão de logs, do que a aplicação está gerando de log, eliminar uma série de ruídos para garantir que aquilo que está sendo ingestado na plataforma seja realmente sinal e não ruído.
</line>

<line speaker="C">
e também redução de custo ou contenção de custo dentro do Datadog.
</line>

<line speaker="C">
Tem um outro que é de acessibilidade para deficiência visual, então permite consultar os monitores ali em linguagem natural. A gente tem alguns tripulantes com deficiência visual, também tem possibilidade de fazer consulta nos monitoramentos através de linguagem natural. E o terceiro skill, que é um co-pilot conectado com a nossa DR de observabilidade, que permite os desenvolvedores ali criarem os monitores como código, com os guardrails ali, as boas práticas.
</line>

<line speaker="C">
Acho que esse é um destaque.
</line>

<line speaker="C">
A gente já fez o engajamento...
</line>

<line speaker="C">
com o time de Risk Banking, está trabalhando aqui com a Squad da Analu de benefícios nesse momento, lembrando que a gente está falando do time de observabilidade, trabalhando a quatro mãos aqui com o time de engenharia, fazendo todo o mapeamento das aplicações, fazendo o diagnóstico, o que precisa eliminar, o que precisa melhorar em termos de observabilidade. Cartão de crédito, a gente começa esse engajamento agora no início de dezembro e na sequência do trabalho, no ano que vem, a gente entra ali nas estruturas do Maçã, pegando cada uma das squads e fazendo esse mesmo trabalho também.
</line>

<line speaker="C">
Obrigada. Falando aqui um pouquinho de estratégia de backup, então, destaque positivo agora, dia 18 de novembro, a gente fez o rollout produtivo da estratégia de backup, então a gente passa a ter, para cada banco de dados, uma cópia dentro da mesma conta, que aí permite, numa necessidade de fazer um restore no dia a dia, por uma disponibilidade, eu tenho a cópia local disponível, uma segunda cópia numa outra região, E aí, estou falando de eventual indisponibilidade de uma região, eu ter a capacidade de restaurar o backup de um banco de dados e subir essa aplicação em uma outra região.
</line>

<line speaker="D">
Olá.
</line>

<line speaker="D">
Oi, está escutando?
</line>

<line speaker="D">
Então, você queria para ligar?
</line>

<line speaker="C">
E uma terceira cópia, ainda na região local da aplicação, mas em uma conta totalmente separada e garantida por um vault de segurança aqui, com proteção contra exclusão. Então, aqui a gente está falando de subir também a maturidade de segurança das nossas cópias de backup.
</line>

<line speaker="C">
E aí Seguindo multi-region, então a gente já tem toda a camada disponível de infraestrutura, de rede...
</line>

<line speaker="B">
Só um ponto antes de...
</line>

<line speaker="B">
Esse tema dos testes de Restore, dos backups produtivos, é um tema importante, garantir que os backups que temos realmente são funcionais, são operativos quando acontece uma incidência grande.
</line>

<line speaker="D">
E aí, nesse novo corredor...
</line>

<line speaker="D">
Você consegue ver ali as colunas do meu teto, né?
</line>

<line speaker="D">
Não, eu vou sacar a gente.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="D">
Isso, tem três colunas.
</line>

<line speaker="D">
Isso.
</line>

<line speaker="C">
os backups disponíveis no ambiente produtivo.
</line>

<line speaker="D">
Mede também as três cobras aí, nessa lateral também.
</line>

<line speaker="D">
A distância de uma palavra. Distância de uma palavra.
</line>

<line speaker="D">
Isso, comprimento e distância, cada uma por cada um.
</line>

<line speaker="D">
Isso aí já dá para saber exatamente onde está cada polo da casa.
</line>

<line speaker="C">
Agora, em dezembro, sim, a gente vai fazer os testes de restore para o ambiente produtivo. E aí, conectando com multi-region, a gente tem a capacidade de subir uma aplicação já conectando em um banco de dados restaurado e validado em uma nova região. Então, aqui as coisas começam a se conectar. Ok?
</line>

<line speaker="D">
É porque a informação que eu tinha passado foi errada.
</line>

<line speaker="C">
Então, avançando aqui, já comentei antes, só dando uma visão, a gente baixou muito o número de aplicações desse ano, o trabalho de limpeza e sanitização que o Aurélio fez, então a gente está com uma visão agora de 397 aplicações, do qual 244 aqui classificadas.
</line>

<line speaker="D">
Porque...
</line>

<line speaker="D">
em maior forma.
</line>

<line speaker="D">
Sim, né?
</line>

<line speaker="D">
A noite é relativa, para mim a noite é daqui a pouco.
</line>

<line speaker="D">
A visão.
</line>

<line speaker="D">
Tá bom, tá.
</line>

<line speaker="C">
Mas sabendo que desse número total aqui ainda tem em torno de 150 aplicações aqui que são passíveis de serem decomissionadas, E aí ou depreciadas ou são candidatas para remoção.
</line>

<line speaker="D">
Está muito bem.
</line>

<line speaker="D">
Eu te chamo depois.
</line>

<line speaker="D">
Tá bom, não esquece, não, por favor.
</line>

<line speaker="C">
E aí a gente provavelmente já chega num número aqui muito próximo da totalidade do que a aplicação produtiva já classificada. Tá?
</line>

<line speaker="D">
Vou fazer a medida e deixo eles lá.
</line>

<line speaker="D">
Valeu.
</line>

<line speaker="C">
Ainda no tema de observabilidade, só conectando, né?
</line>

<line speaker="C">
Então, todo esse trabalho proativo, a quatro mãos de observabilidade, com cada uma das squads de engenharia, agora a gente fecha outra ponta. O que eu quero dizer com isso? Uma entrega recente aqui do time da AI Factory, junto com o time de observabilidade, garante que agora, dentro do Harness, a observabilidade seja considerada by design. Então, a gente, por um lado, está atacando todo o legado, Revisitando todas as aplicações e aqui a gente passa a garantir que novas features, novas implementações que nasçam através do Harness já usem ADR de observabilidade e passem a contar com os monitores, com alertas, tudo como código e conectado na esteira do Harness.
</line>

<line speaker="C">
Então, entrega também super recente agora, conectando aqui a AI Factory com a Square de Observabilidade.
</line>

<line speaker="E">
Deixa eu só pegar um beijo bem legal desse ponto para reforçar isso. Isso está sendo uma consequência muito bacana da evolução do Hermes dentro da Creditas. Então, a gente está padronizando várias práticas de desenvolvimento através do Hermes e o Hermes está saindo só do escopo de contribuição do time de AI Factor Software Development, mas indo também para outros times e evoluindo mais rápido. Então, isso daqui é super legal.
</line>

<line speaker="E">
nascido aqui. Tem uma discussão muito grande ali também com a MLE, de também criar toda a parte de criação de agentes via RERN, simplificada e afins. Então, é uma consequência que a gente não imaginava no começo do projeto, mas que está evoluindo de uma maneira acelerada e bem interessante.
</line>

<line speaker="C">
Boa, obrigado, Chargô.
</line>

<line speaker="C">
E aí, ainda falando do tema de observabilidade aqui, a gente está trazendo como uma proposta aqui novas capacidades de observabilidade, a gente vinha rodando algumas provas de conceito aqui com a Datadog desde outubro, e aí aqui tem a intenção da gente poder tanto expandir a parte de monitoramento de banco de dados, considerando os tiers mais críticos, então tiers 0 e tier 1, bancos de dados críticos, a gente expandiu o monitoramento de banco de dados, hoje a gente ainda é muito reativo no ponto de vista de infraestrutura de banco, então a ideia aqui também é dar esse próximo passo aqui.
</line>

<line speaker="C">
com o DBM da Datadog. E aqui tem também o Bit.ci, que esse aqui é um agente que é uma novidade também, foi entregue esse ano pela Datadog.
</line>

<line speaker="C">
que basicamente ele permite que a partir de um monitor, de um alerta, eu consiga iniciar uma investigação com o agente de ar de forma autônoma e ele fazer toda a investigação, cruzamento de informações entre aplicações, levantar as hipóteses e ajudar a direcionar o troubleshooting em momento de incidente. Então, a gente começou a usar em outubro, está num processo aqui de aprendizagem ainda, mas a gente já teve...
</line>

<line speaker="C">
Já teve um caso bem interessante aqui de um BOP que aconteceu no dia 23 do 10, aqui uma sexta-feira. É um BOP que teve relação com aplicação de autenticação, que é dependência basicamente de todas as aplicações da Creditas. E aí a gente teve lá um cenário em julho em que eu levei até duas horas para poder identificar, acionamos várias equipes até que descobri aonde que estava a causa raiz. E agora com esse agente a gente tem essa capacidade de mais rapidamente seguir direcionar e trazer as hipóteses possíveis aqui para resolução. Nesse caso aqui, ele acabou identificando que o problema que aparentemente parecia ser no gateway de APIs era numa transação bloqueada no banco de dados. Então, a gente está apostando bastante que esse cara aqui vai fazer total sentido para a gente poder reduzir tempo de resolução de incidente, reduzir o MTTR.
</line>

<line speaker="C">
Bom, estratégia de backup eu acabei já comentando um pouquinho antes ali. Oi?
</line>

<line speaker="F">
Só comentar rapidinho desse caso, acho que bem rápido. Eu participei dessa sala de crise aí, desse incidente do A gente teria levado horas para verificar essa causa.
</line>

<line speaker="F">
Era um edge case bem específico em que um host morreu com uma transação aberta e causou lock em outras, era bem complexa a resolução.
</line>

<line speaker="C">
Boa, vou voltar aqui aproveitar o gancho, né? O trabalho que está sendo feito lá de observabilidade, agora a gente tem a possibilidade também de abrir os BOPs de forma automática, esse cara aqui conseguindo entrar e fazer o início de uma investigação autônoma, de fato a gente começa a reduzir aí tanto o tempo de detecção quanto resolução, tá?
</line>

<line speaker="B">
Esse é um bom exemplo, conectando com a conversa do Cateleo, de funcionalidade nova que tem um custo adicional da Datadog, que queremos ter. Que tem sentido pagar por essa funcionalidade nova porque vamos melhorar nossa capacidade de resposta e, portanto, performance do negócio. Porque se não te quedas, porque quedas de sistema, etc. Alguns casos como esse, claro, mas em outros temos que questionar.
</line>

<line speaker="C">
Com certeza, com certeza. E aqui a ideia também é priorizar os tiers mais críticos, né? Tier 0 e Tier 1. Não, obviamente, acionar o agente para qualquer nível de criticidade, tá?
</line>

<line speaker="G">
Fazer essa agoradoria. A importância que isso tem para a evolução do nosso self-healing, né? Porque, end to end, corrigir algumas coisas, a gente precisa realmente de um upgrade de observabilidade.
</line>

<line speaker="C">
Boa. Então, falando de estratégia de backup, eu já comentei um pouco antes das cópias que a gente vai ter. E aí, agora em dezembro, ainda fazer o teste de restore, banco produtivo, testar com uma aplicação real de stage e produção, e aí depois também fazer o mesmo rollout para os bancos de dados da nossa organization da SCD. Tem duas entregas que não são relacionadas diretamente com backup, importante comentar, porque elas também apareceram lá na Monflete Cateleo, que é o EKS Automode, basicamente os nossos clusters de aplicação, a gente ativou uma feature onde a gente passa maior responsabilidade de atualização da plataforma para a AWS, reduzindo o nosso custo operacional de atualização e também reduzindo o tempo.
</line>

<line speaker="C">
E aí permite que a gente mantenha a nossa aplicação atualizada por mais tempo, só para vocês uma referência. Ano passado a gente chegava a ficar 11 meses do ano com a nossa plataforma desatualizada, pagando por suporte estendido, e aí perdendo tanto questão de atualizações de segurança. Então, essa iniciativa, tanto do AutoMode, quanto agora a gente ter capacidade de atualizar mais rapidamente, tirando esse catelio também do time de plataforma de Newing.
</line>

<line speaker="B">
Uma questão aqui, lateral, estava lendo "Chave de criptografia" e veio à minha cabeça esse tema de quantum, de computação quântica, que ainda não sabemos quando vai chegar, sempre são dois anos mais, mas não sei se em algum momento vocês fizeram uma análise Imaginem que hoje temos um anúncio de que já chegou alguém na China que já tem um computador quântico que pode realmente desencriptar as chaves criptográficas.
</line>

<line speaker="B">
Temos algum tipo de análise de todo o mapeamento de ativos criptográficos que temos dentro de nossa arquitetura de sistemas e quanto tempo levaria a gente mudar a uma criptografia pós-quantum. Porque isso, nos grandes bancos, esse processo é um processo que pode tomar três anos. A computação quântica chega em dois anos, não é menor. Se você precisa de três anos para resolver, começa a ser um problema.
</line>

<line speaker="B">
Entendo que no caso da gente não são três anos, mas não sei se temos alguma estimativa ou poderia ser útil fazer algum análise para entender onde estamos.
</line>

<line speaker="F">
Perfeito. Eu acho que vai me aprofundar sim, Ricardo.
</line>

<line speaker="F">
Mas uma coisa que a gente acaba ganhando pelo fato de estarmos 100% com a Cloud, Flare e AWS, é que a gente consegue terceirizar parte dessa responsabilidade, falando de tráfego público.
</line>

<line speaker="F">
Por exemplo, hoje, falando de troca de chaves, de conexão de clientes com as plataformas, já são usadas trocas de chaves pós-conta no Sage. no canal.
</line>

<line speaker="F">
Caso dá, caiu de fio.
</line>

<line speaker="F">
Onde eu acho que a gente pode ser empatado são principalmente certificados. Estava falando de certificado com a Dataprev, que a gente usou um HSM.
</line>

<line speaker="F">
E ali a gente ainda não tem suporte às assinaturas, aos quantos?
</line>

<line speaker="F">
Aí depende inclusive do governo brasileiro definir que algoritmo vai usar, etc.
</line>

<line speaker="F">
Então, eu diria que para tráfego público, que é o mais preocupante.
</line>

<line speaker="F">
A gente consegue carcerar a responsabilidade, mas temos que ficar de olho em outros casos também.
</line>

<line speaker="B">
Sim, por isso talvez seria interessante fazer uma análise, sem investir muito tempo agora mesmo, mas fazer uma primeira foto de que trabalho precisaríamos fazer para reduzir esse risco o máximo possível.
</line>

<line speaker="H">
Beito.
</line>

<line speaker="F">
E aí, por fim...
</line>

<line speaker="B">
Eu acho que isso vai acontecer. Não sei se em 2027, 2028...
</line>

<line speaker="I">
Quanto?
</line>

<line speaker="B">
Sim, que quando o Quantum verdadeiramente seja produtivo, a maioria do mundo não vai estar preparado.
</line>

<line speaker="B">
Tentava ser, de repente, uma urgência. Não, temos que mudar todos os certificados, credenciais, criptográficas...
</line>

<line speaker="B">
Isso é uma loucura. Mas, uau, isso é para outra conversa.
</line>

<line speaker="C">
Ok.
</line>

<line speaker="C">
E aí, só fechando, então, Multiregion, já comentei antes também, a gente, a expectativa é fechar o ano com toda essa parte do Multiregion, a fundação do Multiregion disponível, com as copas de backup já em outra região, capacidade de poder subir uma aplicação a partir de um backup restaurado e fazer uma virada, ainda não de forma automática, mas através de um playbook, de um runbook aqui, a gente ter condição de poder fazer isso.
</line>

<line speaker="C">
habilitar que a gente siga numa estratégia de multi-region a partir do próximo ano também, dependendo muito do nosso apetite de investimento que a gente vai querer ter e nível de disponibilidade.
</line>

<line speaker="C">
Aham.
</line>

<line speaker="C">
Bom, aí...
</line>

<line speaker="C">
Concluo a parte aqui de resiliência, aí passo para o Matheus. Não sei se tu quer projetar aí, Matheus, quer que eu siga para aqui?
</line>

<line speaker="C">
Posso projetar aqui, Jeff. Tá.
</line>

<line speaker="H">
Então, vamos lá.
</line>

<line speaker="H">
Aqui o desktop do Luiz.
</line>

<line speaker="J">
Estão vendo minha tela? Não?
</line>

<line speaker="F">
Sim, mas não te escutamos bem, hein?
</line>

<line speaker="F">
Alô? Está muito longe.
</line>

<line speaker="J">
Beijo.
</line>

<line speaker="J">
E agora? Escutam?
</line>

<line speaker="F">
Agora sim. Agora sim? Ah, era o microfone.
</line>

<line speaker="J">
Vamos de novo. Beleza. Gente, eu vou falar aqui pra vocês então. Bom dia novamente. É... Evolução é um programa de maturidade assim. Como que a gente evoluiu nossos indicadores. Focar aqui no incidente que a gente teve recentemente. Acho que...
</line>

<line speaker="J">
todos vocês aqui participaram e conhecem o do incidente.
</line>

<line speaker="J">
Vou falar um pouquinho do projeto do Octa, beleza? Eu vou começar aqui falando, trouxe um slide adicional, que são questões recorrentes que a gente tem em FOSEC, né?
</line>

<line speaker="J">
Qual que é a nossa maturidade de segurança hoje?
</line>

<line speaker="J">
Qual que é a nossa postura de segurança real-time? Como é que a gente está?
</line>

<line speaker="J">
E quantos achados críticos, por exemplo, a gente tem em aberto? Para responder isso, a gente está desenvolvendo dentro do CISP o Argus, que é uma inteligência artificial proprietária hoje aqui nossa.
</line>

<line speaker="J">
Essa é a carinha do Argos, tá? Só pra ilustrar, porque a gente fala tanto aqui, muitas vezes não iluda.
</line>

<line speaker="K">
Boa tarde, Matheus. Aqui é o Argos, da Central de Segurança. Indicadores sincronizados. A postura geral está em 23 de 100. Há 17 riscos críticos em tratativa e nenhum incidente aberto. A maturidade está em 2,46, contra a meta de 2,5 para dezembro. O que deseja saber?
</line>

<line speaker="J">
Vou parar aqui, mas a ideia do Argus é justamente essa, a gente ter dados... O Argus vai ter todos os contextos de segurança em breve, ele vai ter informações de todo quanto está a nossa infraestrutura, regras de segurança, controles, Cloudflare, tudo. Ele vai ter um mapeamento completo de todos os nossos contextos.
</line>

<line speaker="J">
e a ideia é que, num futuro breve, o Argus também possa tomar ações. Ele consiga detectar ataques que estão acontecendo real-time tenha, em algum momento, surgida uma correção para algum analista nosso, ou ele mesmo faça bloqueios e correções automaticamente. Então, é essa carinha do Argos.
</line>

<line speaker="J">
Ele está em desenvolvimento ainda, pelo nosso time, mas já queríamos compartilhar com vocês. O link está disponível, todos vocês conseguem já utilizar e acessar. Mas por que não faz uma prova de perguntar algo, para ver um pouco...
</line>

<line speaker="B">
Olha que começou!
</line>

<line speaker="J">
Boa.
</line>

<line speaker="J">
Argos, como que está a nossa maturidade de segurança hoje?
</line>

<line speaker="K">
A maturidade de segurança está em 2,46, nível 2, gerenciado, próximo da meta de 2,5 para dezembro de 2026. A função NIST com menor maturidade é Recover, com pontuação 2. Recomendo focar na melhoria desse domínio para avançar no plano de maturidade.
</line>

<line speaker="B">
Mas algo mais concreto, não? Isso é muito genérico.
</line>

<line speaker="K">
Se quiser, posso apresentar um indicador concreto como o número de riscos em tratativa ou os fornecedores de alto risco.
</line>

<line speaker="B">
Quanto de nossa operação de defesa frente a um ataque é gerenciada pelos agentes de IA de forma automatizada?
</line>

<line speaker="J">
Acho que ele não entendeu muito bem o sotaque. Não entendi a pergunta, mas posso oferecer um dado concreto. Temos 46 riscos em tratativa, dos quais 28 são altos ou críticos. Se preferir, podemos analisar os três riscos mais graves.
</line>

<line speaker="K">
Hum...
</line>

<line speaker="J">
É isso, dá pra gente ir embora conversando aqui com o Argus. Ele ainda não tem todos os contextos, tá, a gente de segurança, mas em breve ele vai ter os conectores, a gente tá fazendo isso de uma forma segura.
</line>

<line speaker="J">
para que a gente consiga interagir de uma forma real-time com ele do que está rolando no ambiente.
</line>

<line speaker="J">
eu vou voltar aqui só para tirar uma data do tempo da MR Mas é isso, então a gente tem maior interação e em algum momento o Argos também consiga tomar a posição de um analista e consiga ele mesmo tomar ações que um analista tomaria.
</line>

<line speaker="J">
Obviamente ele precisa de contexto e quanto mais contexto ele tiver, mais ele vai ser preciso na resposta às ações. Um exemplo disso foi um incidente agora, várias das tentativas do atacante já foram bloqueadas pelos nossos agentes de ar de forma autônoma. Quanto mais ele aprende como o ataque funciona, mais ele é capaz de tomar ações sozinho. Aurelio, você está levantado aí.
</line>

<line speaker="L">
É...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="L">
Eu ia fazer uma pergunta, uma pergunta complicada aqui, né?
</line>

<line speaker="F">
Gostei que estava almoçando.
</line>

<line speaker="L">
É...
</line>

<line speaker="M">
Obrigado.
</line>

<line speaker="L">
Quem que vai proteger o arco com tanta informação sobre segurança?
</line>

<line speaker="M">
Mesmo que a pergunta é o cara.
</line>

<line speaker="M">
Quem protege...
</line>

<line speaker="L">
Se ele vai ter tanta informação aí, o quão crítico essa ferramenta vai ser para a gente?
</line>

<line speaker="M">
Quem protege é ele.
</line>

<line speaker="M">
Perfeito.
</line>

<line speaker="J">
Excelente outra pergunta, Orel. O Argus só tem a capacidade de acessar aquilo que a gente também consegue, as nossas aplicações também já o fazem.
</line>

<line speaker="J">
não tem nada de Rocket Science aqui no Argus. Então a ideia é que ele vai estar atrás da Cloudflare e a gente crie, enfim, exercite ali o nosso poder de offensive security nele mesmo. A gente faça os pen tests e garanta que o Argus está seguro. Por isso eu comentei que ele ainda é experimental, ele ainda não está tomando ações, ele só tem capacidade de leitura. Mas sim, ele pode ser uma arma na mão de pessoas erradas.
</line>

<line speaker="L">
Mas eu não digo nem só de leitora, mesmo que eles tenham só de leitora, Se algum atacante consegue ter acesso ao Argus, ele tem informação sobre a rede, ou seja, ele não precisa do Argus para acessar e fazer uma escrita.
</line>

<line speaker="J">
Então...
</line>

<line speaker="J">
Uhum.
</line>

<line speaker="L">
Ele pode só conhecer a nossa infraestrutura, a nossa segurança, coletar essa informação e atacar em outro momento. Eu acho que é mais nesse ponto aí, o quanto de informação ele dá acesso a um atacante. Isso não é só o Argus, a gente está falando de Developer Hub também, que é outra ferramenta que tem. a gente tem que parar de se analisar esse ensaio aqui.
</line>

<line speaker="J">
Uhum.
</line>

<line speaker="F">
Aqui, eu acho que é o que você falou, você aplica para qualquer ferramenta interna que a gente usa para dar visibilidade à informação da população.
</line>

<line speaker="F">
E aqui, entre alguns pontos, por exemplo, vai... mais defensivo, por exemplo, a gente restringir acesso a dispositivos corporativos, a gente ter melhor visibilidade do tráfego, para saber se tem tráfego vindo de fora da rede, tem algumas coisas complementares aqui, mas assim, qualquer visibilidade adicional é um risco que a gente assume, versus o benefício de dar mais transparência para o cláusulo.
</line>

<line speaker="B">
Sim, tem um ponto...
</line>

<line speaker="B">
porque estamos tratando de consolidar tudo em um serviço aqui no Argos.
</line>

<line speaker="B">
mas tem um trade-off entre, em algum ponto, segregar capacidades, em vez de um único sistema fazendo tudo, tendo visibilidade de tudo, acionando tudo, por desenho, segredo em dois, três, para que se de repente um fica hackeado pelo menos não tenha acesso a tudo de golpe.
</line>

<line speaker="J">
Perfeito, Ricardo. Nessa linha a gente tem outros sistemas, a gente pode falar em outro momento, mas é isso. O Argus vai ser o cérebro, o centro de tudo no futuro. Assim como o Creditos World Models, a gente está tentando fazer algo com o IA. Até estava conversando com o Masuki e a gente já identificou várias melhorias de segurança ali. Isso é importante. Gente, aqui...
</line>

<line speaker="B">
É interessante, porque Não sei se nesse "tierizado" de sistemas, componentes, etc., deveríamos ter um super "tier zero", que são este tipo de coisas, credit as world model.
</line>

<line speaker="B">
árvores, que têm essa visibilidade muito abrangente de temas muito estratégicos.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
definir que nível de segurança precisamos ter para esse tipo de sistemas, que vão ser poucos, por definição, mais para garantir que temos uma camada extra de segurança. O Creditas World Model é outro bom exemplo. Porque aí temos toda a inteligência da companhia consolidada em um único sítio. Talvez temos cinco ou dez casos como esses Seria interessante ter essa lista, ter um extra de segurança definido por padrão.
</line>

<line speaker="J">
Total, total, é claro.
</line>

<line speaker="J">
Bom, seguindo, a gente tem a maturidade global de segurança está em 2.46, nossa meta para 26 era 2.5, a nossa expectativa é passar ela de 2.5 ainda esse ano. De novo, a gente está sendo super conservador aqui, não é um número que a gente queira ser deviano, pelo contrário, é um índice que reflita mesmo o que a gente está fazendo de segurança aqui. Então, Defensive, GRC, Identity, Product são cada um dos nossos pilares e como a gente avançou. Acho que um dado importante aqui nesse slide, 46.7% de todas as nossas atividades já estão impactadas por AI First. A nossa meta aqui é chegar em acima de 90%, tá? 92%.
</line>

<line speaker="J">
Isso dá 110, 112 atividades de...
</line>

<line speaker="J">
já utilizando, com AI Augmented ou AI Autonomous, né?
</line>

<line speaker="J">
Gente, acho que um ponto importante aqui desse slide é o inventário de A. Eu também vou abrir, ele está dentro do SISP. Acho que é importante para todo mundo aqui. A gente vem trabalhando um inventário de A há um bom tempo. E aqui a gente já traz dentro do SISP essa visão. O que a gente tem de A? Hoje não acreditas. No nosso inventário aqui a gente já está com 648 itens. Dentre eles agentes, modelos, plataformas, ferramentas, skill, plugin.
</line>

<line speaker="J">
Isso tudo daqui. ... de segurança de todas as máquinas, de todos vocês, então a gente tem visibilidade das skills de toda a tripulação.
</line>

<line speaker="J">
e não só isso, não só da tripulação, como de alguns dos nossos ambientes. A gente fez toda essa veredura, esse mapeamento inicial, olhando para nível de segurança, criticidade, risco, principalmente...
</line>

<line speaker="J">
do que a gente tem de cada uma dessas aplicações. Gente, qual é o risco que a Acreditas hoje está exposta com o IA?
</line>

<line speaker="J">
Alguém sabe responder?
</line>

<line speaker="J">
Não, a gente não sabe responder. Para isso a gente precisa do inventário, a gente precisa conhecer o que a gente tem e começar a criar alguns controles mínimos. Daquilo que a gente tem, ter certeza que isso está seguro. Ou se não está seguro, expor para ver o que a gente consegue fazer e deixar seguro. Então tem bastante coisa legal aqui, depois também vocês podem acessar e dar uma olhada com mais calma.
</line>

<line speaker="J">
Mas, por exemplo, um dado super legal aqui, 100 donos de negócio. Hoje, 462 desses itens, não tem um dono.
</line>

<line speaker="J">
A gente não sabe o que é o AL, né?
</line>

<line speaker="J">
Se a pessoa sair da Acreditas hoje...
</line>

<line speaker="J">
talvez algumas aplicações, algumas scripts parem de funcionar porque estavam atrelados a um único tripulante. Esse tipo de risco a gente também vai mapear aqui para ter essa visibilidade e começar a fazer as divisões e correções. Mas é um diagnóstico bem legal. Se vocês clicarem aqui... Ele vai...
</line>

<line speaker="J">
percorrer os itens individualmente, tá? Então, tem aqui vários filtros, vocês podem olhar tudo que a gente tem de agentes, tem classificação, tem as BUs que estão envolvidas em cada um deles, Então, está bem completo, está bem bacana. Palmas para o time de RC ali, a Aida e o time têm tocado isso. É uma entrega super bacana.
</line>

<line speaker="J">
Vai melhorar, vai ampliar a partir daqui.
</line>

<line speaker="J">
Ela já começa a trazer visibilidade para a gente. É aí, Teão.
</line>

<line speaker="E">
Depois você pode compartilhar como a gente consegue acessar essa ferramenta para a gente dar uma olhada. A gente está criando vários catálogos sobre AI, agentes e afins. Eu queria entender qual é a limitação dessa...
</line>

<line speaker="E">
desse catálogo específico, desse inventário, o que ele não captura, até para entender aqui se, pô, Agora a gente tem uma base centralizada que já monitora tudo, ou se tem coisas aqui que a gente vai ter que continuar evoluindo.
</line>

<line speaker="J">
Boa, perfeito, Thiago.
</line>

<line speaker="B">
Sim, fazemos alguns esforços paralelos para ter inventário.
</line>

<line speaker="B">
Então vamos garantir aí o Thiago, o Mateus, Maria para parte dela, que também está focando em todos os agentes que temos produzido, que temos uma visão única desse inventário de agentes e ferramentas que os agentes fazem uso, etc.
</line>

<line speaker="J">
Isso nasce, Tiago, com aquele teu pedido.
</line>

<line speaker="J">
lá atrás, que você tinha encomendado para a gente ter uma visão de inventário de aço. O Masuki também fez uma tabela, mas a gente notou uma série de fragilidades naquela tabela lá, de completude, de fazer sentido. A gente trouxe um pouco daquilo que o Masuki tinha mapeado e trabalhamos para evoluir aquilo que a gente já tinha. Mas é isso, Thiago. Vem muito na linha daquilo que eu e você conversamos lá atrás no imporço.
</line>

<line speaker="E">
Tá, a gente pode... Eu vou puxar um papo aqui entre a gente para a gente só aprofundar um pouquinho.
</line>

<line speaker="J">
Boa. Gente, aqui, chovendo o meu olhado, algumas das principais entregas, não vou focar nisso, está no material.
</line>

<line speaker="J">
Vou passar rapidinho aqui nos indicadores, alguns dos principais indicadores de proteção dos nossos endpoints. Matheus, nossas máquinas estão seguras? Não estão? Como é que está o nosso ambiente? A situação dos nossos tripulantes? Então, a gente conseguiu garantir aqui, definiu indicadores, né, para a gente começar a trabalhar nisso, garantiu o antivírus em todas as máquinas, nosso EDR, né, 98% das máquinas já estão ok, com o antivírus instalado, configurado e funcional.
</line>

<line speaker="J">
O ARP, que também sempre foi, um calcanhar de Achilles aqui desde a minha chegada. A gente conseguiu estabilizar isso. Hoje todas as máquinas estão passando pelo tonelamento na Cloudflare.
</line>

<line speaker="J">
A gente tem visibilidade do que o Zanon, do que o Aurélio, do que o Sérgio...
</line>

<line speaker="J">
Cada um dos nossos tripulantes acessa aqui e a gente começa a definir alguns controles em cima desses acessos. Eu digo o que dentro daquele portal o Ricardo, o Sérgio, a Naluva conseguia acessar ou não. Eu consigo fazer inferências em cima do tráfego. Até hoje, até o momento, a gente não conseguia fazer isso. Gestão dos Macs, Windows e Linux, todas as nossas máquinas, até então a gente tinha um gap bem expressivo.
</line>

<line speaker="J">
de visibilidade de gestão em cima das nossas estações de trabalho, está sendo corrigido. E por último, a cifragem de discos, boa parte dos discos não estavam cifrados. Como a Nalu falou, roubar o notebook, note furtado, o camarada pega esse note sem o disco cifrado e ele consegue analisar os dados, baixar todos os dados daquele disco rígido. Então é isso, alguns dos principais indicadores de proteção de endpoint.
</line>

<line speaker="J">
Passo aqui para vulnerabilidades dos endpoints, ponto de vista de vulnerabilidades. Nós não tínhamos, pessoal, gestão de vulnerabilidades das máquinas. Não tinha acompanhamento, não tinha processo, não tinha ferramenta. A gente também desenvolveu uma ferramenta agêntica para isso, o C.A.R. interno, uma ferramenta de gestão de vulnerabilidades que custa na casa de centenas de milhares de dólares. Então, a gente também trouxe isso como eficiência, desenvolvendo internamente e aproveitando que a gente já tinha dos nossos agentes nas máquinas.
</line>

<line speaker="J">
Então, é isso. Highlight aqui, a gente corrigiu quase 35 mil vulnerabilidades nas estações de trabalho.
</line>

<line speaker="J">
trazendo mais proteção aqui para os nossos endpoints, e ali o que a gente tem em tratamento, na coluna da direita, a gente ainda tem uma quantidade alta de vulnerabilidades críticas que a gente precisa tratar.
</line>

<line speaker="J">
Mas está um bom e a gente tem visibilidade, tem plano de ação e tem uma rotina agora para corrigir vulnerabilidades.
</line>

<line speaker="J">
Detecção e resposta a ameaças. Tem uma pergunta, Matheus. Por favor, porque essas métricas sempre são como muito elevadas, é um pouco difícil.
</line>

<line speaker="B">
Por exemplo, o que aconteceu no último incidente que nos deu visibilidade de vulnerabilidades que tínhamos, essas vulnerabilidades já estavam dentro deste inventário de vulnerabilidades críticas ou altas pendentes ou foi uma descoberta de novas vulnerabilidades como consequência do incidente?
</line>

<line speaker="J">
Essas que o atacante explorou, Ricardo, elas não estavam mapeadas porque elas não pegam nas nossas ferramentas de detecção automática, nosso SAST de vulnerabilidades. É uma vulnerabilidade de bola que explora a nossa capacidade de autorização. Então, ela não é mapeada, a não ser que a gente faça o pen-test. Algumas delas sim, tá, Ricardo? Algumas delas sim, porque a gente tinha visibilidade de que a nossa camada de autorização é frágil.
</line>

<line speaker="J">
Então, a gente sabe que o atacante pode, mas quando a gente fala disso, são centenas de aplicações. A gente não conseguiu testar 100% delas com o pendeste agente.
</line>

<line speaker="B">
que temos que tratar de outro jeito, com esse pentesting, com reptil, com...
</line>

<line speaker="B">
Não?
</line>

<line speaker="J">
Tem um slide que fala só dessas vulnerabilidades de pen-test. Aqui é mais focando em infra mesmo, em estações de trabalho.
</line>

<line speaker="F">
Ok, ok.
</line>

<line speaker="J">
Nós vamos ter que...
</line>

<line speaker="J">
Vamos lá.
</line>

<line speaker="F">
E essa diferença, acho que você falou aqui também, que a gente estava falando de vulnerabilidade do ponto de vista de estação de trabalho. É, é. Em particular, sim. Certo, certo.
</line>

<line speaker="J">
Perfeito. Detecção e resposta. A gente tem o Cira.
</line>

<line speaker="J">
Vivemos agora o incidente e acho que o CIRA aqui foi fundamental. Lá atrás a gente ter tomado a decisão de implementar o CIRA foi extremamente importante. Vimos agora que se não fosse ele a gente não tinha nem detectado o incidente.
</line>

<line speaker="J">
e muito das outras detecções que adviram dele.
</line>

<line speaker="J">
Então, hoje o tempo médio de detecção de um incidente, de um alerta de segurança, está em dois minutos aqui para a gente, o que é um tempo muito bom.
</line>

<line speaker="J">
Tempo para reagir, 11 minutos, é o tempo para até um analista fazer alguma coisa, olhar o alerta em si. E de IA autônomos, o que a IA já está fechando de forma autônoma desses alertas de segurança? Daquilo que viria para uma pessoa analisar, 25% já está totalmente autônomo. O próprio CIRA já toma as ações para contenção e resposta ao possível incidente, aqui o alerta de segurança.
</line>

<line speaker="J">
E essa outra capa ali dos outros 75%, que é esse número aqui, 2249%, Já está com o AI Augmented, então a triagem e a análise já é realizada por IA. A tendência é isso, como falei, quanto mais contexto, mais o CIRA consegue ser autônomo na tomada de decisão. Eu preciso entender que variáveis eu utilizo, nosso time utiliza, para tomar a decisão de bloqueio ou não.
</line>

<line speaker="J">
Obviamente, boa parte aqui vai invariavelmente depender de uma pessoa, um analista ir lá avaliar. E a gente tem uma curadoria também. Tudo que a IA executa, a gente tem uma curadoria para depois revisar. É...
</line>

<line speaker="J">
Desculpa, se não tem nenhum ponto aqui eu vou passar, tá?
</line>

<line speaker="J">
Ahn...
</line>

<line speaker="J">
Para a gestão de acessos aqui, esse slide, deixa eu ver numa olhada, a gente falou no catelio sobre o Okta, hoje 73% ali a gente conseguiu atender no prazo, mas super manual esse processo de gestão de acessos.
</line>

<line speaker="J">
E a gente tem toda uma expectativa aqui com o Octa de automatizar mais de 90% de todo esse processo aqui. Então, a gente vai ir a quase 2 mil chamados que eu tenho hoje, que eu vou reduzir para uns 150.
</line>

<line speaker="J">
Ou a tendência é ir melhorando, mais do que isso. Mas já vai ser uma diferença extremamente expressiva aqui.
</line>

<line speaker="J">
Então nesse fluxo de gestão, acho que o Ricardo falou muito bem, quando a gente fala de SOCs, fala de IPO, a gente está falando de segregação de funções. A SOCs fala na seção 404 que a gente precisa ter segregação de funções. O Sérgio não pode subir uma nota e o Sérgio aprovar a nota que ele subiu. Isso a gente também precisa garantir gestão de acesso.
</line>

<line speaker="J">
A segurança ofensiva...
</line>

<line speaker="J">
Parte de penteste, o Ricardo comentou, é que temos 76 achados, 76 vulnerabilidades, findings que nós encontramos com os pentestes. Desses fechados, a gente já teve 24 corrigidos, 31% deles.
</line>

<line speaker="J">
Óbvio, a gente está fazendo o penteste agêntico agora, então a velocidade que a gente encontra vulnerabilidades vai ser infinitamente maior do que a gente consegue responder a elas, em termos de correção.
</line>

<line speaker="J">
O zelador, de certa forma, ele não entra tão nesse contexto aqui, mas ele começa a pegar o mato alto das vulnerabilidades que o Ricardo falou. A gente tem uma quantidade de milhares de vulnerabilidades hoje estáticas, que são...
</line>

<line speaker="J">
identificadas em tempos de desenvolvimento, que o zelador vai apoiar, mas também em algum momento a gente acredita que o zelador também consiga influenciar ou atacar essas vulnerabilidades que a gente encontra em decorrência dos pentestes.
</line>

<line speaker="J">
É...
</line>

<line speaker="J">
É isso.
</line>

<line speaker="B">
Sobre o que?
</line>

<line speaker="B">
Uma pergunta só voltando a esse ponto de porcentagem de ações automatizadas pelos agentes, não é esse 25%? Se volta um momento a essa página.
</line>

<line speaker="J">
Este, não? Esse aqui.
</line>

<line speaker="B">
Aqui, sim. Fiquei pensando como decidimos quando dar autonomia aos agentes para tomar ação. Porque entendo que temos um tema de...
</line>

<line speaker="B">
de abrangência, que agora estamos fazendo 25%, isso pode ir aumentando 30, 40, 50%.
</line>

<line speaker="unknown">
Tá bom?
</line>

<line speaker="unknown">
Tá bom?
</line>

<line speaker="unknown">
Então, vamos lá.
</line>

<line speaker="unknown">
Vamos lá.
</line>

<line speaker="unknown">
Vamos lá.
</line>

<line speaker="unknown">
Vamos lá.
</line>

<line speaker="B">
Mas, depois, tem também um tema de profundidade de ação. Quer dizer, em um extremo, o agente pode identificar um ataque, fazer um bom diagnóstico, fazer um planejamento de ações, executar todas as ações em tuen, com autonomia total, etc. E isso, provavelmente, é difícil escalar rápido, porque é muita autonomia, etc.
</line>

<line speaker="B">
mas tem uma profundidade menor que o agente identificado no ataque e simplesmente fecha uma porta de entrada.
</line>

<line speaker="B">
Não faça mais, mas faça uma porta de entrada.
</line>

<line speaker="B">
Então, esse tipo de coisas talvez seja mais fácil aumentar a taxa de autonomia perto de 100%. Então, não sei, há um equilíbrio entre a abrangência, profundidade da autonomia do agente que pode ser interessante De novo, para tentar responder o mais rápido possível, em coisas muito básicas e que possam ter um rollback fácil também. Fechamos uma porta de entrada, identificamos com um erro, abrimos de novo. Não sei.
</line>

<line speaker="L">
E aí E aí E aí E aí E aí E aí E aí Vamos fazer o...
</line>

<line speaker="N">
Obrigada.
</line>

<line speaker="F">
É, até no caso do incidente, Ricardo, que a gente viu de mais efetivo, que é enxugar gelo por um lado, mas por outro é efetivo também, é simplesmente bloqueio do efeito de origem.
</line>

<line speaker="F">
Por exemplo, a gente tem sinais claros de que aquele impedidor está tentando fazer algum scan, procurando vulnerabilidade, e a gente consegue agora automaticamente ir lá e bloquear.
</line>

<line speaker="F">
Antes isso dependia da ação de alguém fazer uma análise e bloquear a posteriori.
</line>

<line speaker="F">
Dado o comportamento do atacante, que a gente viu milhares de IPs diferentes, isso acabou fazendo diferentes. E até hoje a gente vê alguns IPs pingando ainda que continuam bloqueados.
</line>

<line speaker="F">
Exato.
</line>

<line speaker="B">
Tratemos de acelerar e ir para os 100% em Asoes desse tipo. Asoes básicas que são um pouco no regret, não?
</line>

<line speaker="F">
Exato. Aí, o caso mais complexo é o de contenção, por exemplo, no caso do...
</line>

<line speaker="F">
do S-CAD Injection do CASAS, a gente precisou tirar o sistema do ar.
</line>

<line speaker="F">
Isso a gente não tem ainda nem a autonomia que a gente dá para a gente, nem a confiança de dar na mão da gente uma capacidade dessa.
</line>

<line speaker="J">
Acho que um exemplo legal também que ilustra o caso de uso, durante o ataque, os criminosos, o atacante estava usando IPs da Cloudflare, IPs do ARP para fazer o ataque.
</line>

<line speaker="J">
O nosso agente poderia identificar assim, né? Puts, esse bloco inteiro do ARP aqui eu vou bloquear, porque ele é uma ameaça.
</line>

<line speaker="J">
E aí eu paro a operação inteira, eu paro, enfim, todos os clientes. Então, tem uma tomada de decisão bem sensível do agente, dependendo do contexto. Nesse contexto, o ARP não poderia bloquear o bloco inteiro de IPs da Cloudflare, porque ele pararia a nossa operação.
</line>

<line speaker="F">
E para dar um exemplo, talvez para não parecer que tudo é sulfones aqui, ontem a gente teve um bloqueio automático de uma empresa da Transom, que chegou a colocar um incidente.
</line>

<line speaker="F">
enfim, detecção incorreta de comportamento malicioso. Então, é um perigo óbvio.
</line>

<line speaker="N">
Sim.
</line>

<line speaker="J">
Perfeito.
</line>

<line speaker="J">
Gente, falando do incidente aqui...
</line>

<line speaker="B">
Mateus, temos só dois minutos, não? Mais ou menos já conhecemos todos o incidente, talvez o mais recente para...
</line>

<line speaker="B">
para cessar, que já cessamos formalmente o incidente, não?
</line>

<line speaker="J">
Boa. A gente encerrou formalmente o incidente ontem, considerando a janela de exposição, a janela de impacto que a gente teve, que o atacante conseguiu, que está aqui, 98 titulares e 669 no consignado, que são dados de pessoas, clientes que ele conseguiu acessar, e a gente também teve aqui 634 contas de clientes que foram acessadas através de uma vazado.
</line>

<line speaker="J">
Então é isso, a gente não teve nenhum registro de perda financeira, por mais que a gente tenha detectado que o atacante tenha tentado, e provavelmente ia ser objetivo chegar nas nossas APIs de transferência de valores.
</line>

<line speaker="J">
Isso aconteceu em outros países e outros lugares do mundo.
</line>

<line speaker="J">
A gente viu o mercado Bitcoin agora, teve um caso recente, outras empresas também. A gente teve êxito aqui nesse incidente até o presente momento. E é isso, a gente vai fechar aqui formalmente, fechamos formalmente, vamos comunicar a NPD ali desses poucas credenciais que a gente teve expostas. E é isso, a gente segue com o plantão de FOSSEC aqui ativo, de qualquer maneira.
</line>

<line speaker="J">
É...
</line>

<line speaker="J">
Caso a gente tenha outra reincidência, a gente comunica para vocês novamente.
</line>

<line speaker="J">
Não sei se alguém tem alguma dúvida, acho que é melhor do que eu ficar falando aqui, né?
</line>

<line speaker="O">
Matheus, acho que vale a gente trazer visibilidade de que estamos trabalhando junto na questão do panic button ali no desembolso.
</line>

<line speaker="O">
com acesso restrito, aí é o time de InfoSec, a Raquel e algumas pessoas.
</line>

<line speaker="O">
Também a gente fez uma força-tarefa no contexto de banking, de duas semanas que a gente está dedicando esforços para tentar resolver os incidentes, os incidentes não, os apontamentos mais críticos ao redor desse fluxo de desembolso ali.
</line>

<line speaker="O">
E é isso, é só para dizer que a gente está evoluindo nessa frente, tá?
</line>

<line speaker="J">
Perfeito.
</line>

<line speaker="L">
Tchau.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="J">
É o red button, para quem não sabe, ele vai estancar o nosso fluxo de desembolsos total ou por produto. A gente consegue ser específico ali, algumas pessoas vão ter acesso a esse botão vermelho para ativar em uma situação de emergência. Está saindo dinheiro da Creditas? Alguém do time vai lá e consegue paralisar isso.
</line>

<line speaker="L">
E aí Próximo horário, sai, pega uma camiseta.
</line>

<line speaker="P">
A gente tinha falado de fazer com o mano acionando o botão.
</line>

<line speaker="O">
mas potencialmente também um trigger automático como ficou isso a princípio vai ser humano a gente acha que precisa ainda amadurecer um pouco pra que seja um trigger automático, tá Até para...
</line>

<line speaker="L">
A mão, beleza?
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
Uma fossa próxima ao chão. É o mesmo caráter.
</line>

<line speaker="L">
Foi sendo também, ou não?
</line>

<line speaker="O">
Até para a gente calibrar bem esse trigger, né?
</line>

<line speaker="L">
Obrigada.
</line>

<line speaker="L">
E aí E aí E aí E aí E aí Obrigada.
</line>

<line speaker="O">
Beleza, só lembrar que ter um falso positivo é tranquilo, neste caso. É um delay em um desembolso.
</line>

<line speaker="P">
Então, teremos isso aí em consideração. Especialmente em horários...
</line>

<line speaker="P">
fora da jornada de trabalho. Acho que aí é o perigo. De repente, entrará em um looping e Estar esperando um humano apertar um botão quando o humano está dormindo.
</line>

<line speaker="L">
O que você acha do novo ensaio?
</line>

<line speaker="P">
Isso tem isso em consideração. Se a gente deixa de fazer transferências entre as nove da noite e as oito da manhã do dia seguinte, a gente não morre.
</line>

<line speaker="P">
Mas, nesse período, tem um desembolso de 50 milhões de reais em mil transferências, a gente morre.
</line>

<line speaker="P">
Então, isso avalia os riscos retornos.
</line>

<line speaker="O">
Sim, faz sentido.
</line>

<line speaker="O">
O que a gente já está implementando também é a gente desligar a esteira de desembolso por data e horário, né, se for necessário a gente já deixar desligado porque estamos com algum caso, alguma suspeita, e a gente segue evoluindo nesse ponto que você trouxe.
</line>

<line speaker="J">
Perfeito.
</line>

<line speaker="B">
É, então...
</line>

<line speaker="F">
Eu acho que comentário rápido desse ponto que sobra na rua, rapidinho. O incidente não foi bem sucedido de certa forma, né? Se a gente for olhar do ponto de vista do atacante, mas deu um susto na gente e percebeu que a gente tem gaps para caso tivesse sido um caso bem sucedido.
</line>

<line speaker="F">
Então, essa iniciativa de modelos de ameaça no TSP, atacando vários pontos, melhorias de detecção, etc., estão vindo um pouco do speedrun agora, em grande parte, porque a gente percebeu que caso tivesse sido um atacante bem sucedido, a gente poderia estar ferrado. Acho que esse slide aqui ilustra bem isso, né, João? É o potencial...
</line>

<line speaker="J">
de dados que ele poderia ter acessado, levado, 3.8 milhões de cadastros aqui no caso consignado, e ele acessou 892. O que é isso, né gente? Ele estava fazendo reconhecimento do ambiente.
</line>

<line speaker="J">
Ele queria entender o que ele poderia vir buscar depois. E a gente conseguiu conter e corrigir.
</line>

<line speaker="J">
Mas, provavelmente, ele não...
</line>

<line speaker="J">
não pegou tudo porque ele estava só fazendo um reconhecimento do que ele poderia fazer. Então, aqui também, home fin, ele poderia ter levado 867 mil cadastros e ele só consultou 100, 0,01% da base, 0,02% da base.
</line>

<line speaker="J">
O estrago poderia ter sido bem grande, mas...
</line>

<line speaker="B">
É isso aí.
</line>

<line speaker="J">
Gente, é isso, tá? Eu finalizei aqui. Eu ia falar de octa, mas a gente não tem tempo.
</line>

<line speaker="F">
Já falamos.
</line>

<line speaker="J">
Obrigado, gente.
</line>

<line speaker="F">
Obrigado, tchau, tchau.
</line>
