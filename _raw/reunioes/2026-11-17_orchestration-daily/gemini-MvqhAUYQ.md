# **ð Observações**  

 nov. 17, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMTdUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?usp=drive_web&tab=t.2bud5cynz7vq) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobrando regras de edição e prazos de entrega.  
  
**Limites e Soluções**  
Discussão sobre limites de CR e soluções para fluxo de renda.  
  
**Tarefas e Endereço**  
Alinhamento de tarefas pendentes e planejamento para fluxo de endereço.  
  
**Regras de Edição**  
Definição de travas para edição de dados e controle de refluxo.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratativa para descarteirização prematura no desembolso** A equipe debateu a necessidade de corrigir a descarteirização prematura do consultor antes do pagamento final ao cliente, deixando a definição de uma solução paliativa pendente de alinhamento técnico.
  - **Arquitetura de edição de dados e reabertura de steps** A equipe avaliou a adoção de um modelo de edição de dados baseado em tarefas (task-based) e reabertura de steps em comparação com a edição flexível, sem concluir o veredito devido à complexidade de backend e refluxo.

  

## **Alinhada**

  - **Evolução planejada de novos filtros de CR** Ficou acordado que novos filtros de CR serão evoluídos em dezembro, conforme o aumento do tráfego, sem necessidade de um if de produto imediato.
  - **Manutenção de workflow apartado para o first low** A equipe definiu que a solução do first low utilizará um workflow apartado, decidindo não modificar a esteira existente devido à complexidade de testes.
  - **Restrição da edição de dados por etapas** A equipe alinhou que a edição de dados será permitida livremente até a etapa Nor Customer, travada após esse ponto, e reaberta condicionalmente apenas durante o refluxo na etapa de contato comercial.
  - **Abordagem técnica baseada em chain para edições** A equipe decidiu implementar o tratamento de dados sujos e edições utilizando uma abstração de classe de chain com suporte a cancelamento, em vez de depender de um modelo estritamente baseado em tarefas.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Enviar Documentação: Enviar a documentação sobre o fluxo de orquestração para Tatiana.
  - \[O grupo\] Planejar Edição: Realizar reunião às 15 horas para estimar as tarefas de edição de dados de endereço.
  - \[Luiz Morais\] Escrever Comunicado: Redigir o texto da entrega de edição de dados para validação no canal do time.
  - \[Marcelo Rodrigues (Marcelinho)\] Marcar na Thread: Mencionar Tatiana na thread sobre o problema do pagamento no limbo.
  - \[Luiz Morais\] Criar Tarefas: Escrever e criar as tarefas de edição de endereço no Jira.
  - \[Erika Miwa Takahama\] Validar solução comercial: Validar com o time comercial a solução proposta de centralizar as edições e reaberturas de tarefas na tela de consultoria.
  - \[Erika Miwa Takahama\] Discutir métricas de descarte: Verificar com a equipe a viabilidade de criar um novo motivo de descarte para possibilitar a metrificação do fluxo.
  - \[Marcelo Rodrigues (Marcelinho)\] Documentar reunião: Compilar o resumo das decisões tomadas durante a reunião e criar a documentação no formato ADoc.
  - \[Vinicius Rodrigues\] Criar abstração de cadeia: Desenvolver uma classe de abstração para representar a cadeia de processamento de documentos.
  - \[O grupo\] Documentar processos: Elaborar diagramas detalhando o novo fluxo de trabalho e as abordagens negadas para a documentação técnica.

  
  

### **Detalhes**

**Limites de CR e Filtros da Paploa**: Ronaldo Dias explicou que os limites de CR são equivalentes aos do Paploa, dispensando a necessidade de um \*if\* de produto, estando esse tópico em revisão. Ronaldo Dias indicou que a equipe está começando com esse primeiro filtro, permitindo adicionar novos filtros em dezembro conforme o tráfego aumenta. Vinicius Rodrigues lembrou que, para o \*topup\*, a outra parte precisa implementar a orquestração do lado delus, consistindo em uma nova etapa antes da mesa ([00:00:00](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.2szxyclz0lbo)).

-----

**Jornada Apartada e Documentação do First Low/Ben**: Ronaldo Dias e Tatiana Nogueira discutiram que a solução para o \*first low\* possui um fluxo diferente, sendo uma jornada apartada que não deve ser misturada com outras estruturas. Tatiana Nogueira solicitou a Vinicius Rodrigues que gere documentação sobre esse fluxo para repassar aos parceiros ([00:01:01](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.xymezt8bvnrk)).

-----

**Início da Daily e Mudança de Squad de Tatiana Nogueira**: Ronaldo Dias iniciou a \*daily\* devido a restrições de horário, momento em que Tatiana Nogueira avisou que agora assumiu a \*squad\* de \*collections\*, gerando comentários dos participantes sobre a alta sobrecarga de trabalho de Tatiana Nogueira ([00:01:49](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.d9aw1xamqkb1)).

-----

**Revisão de Dados Profissionais e de Renda**: Marcelo Rodrigues iniciou a revisão de dados pessoais e profissionais, focando na renda. Ronaldo Dias sugeriu focar apenas na edição de renda em vez de todo o pacote profissional devido ao menor impacto dos demais dados. Marcelo Rodrigues mencionou que o setor comercial relatou frequência de valores abaixo da renda ([00:02:54](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.jrl2kwz3z74r)).

-----

**Proposta de Curto Prazo para Atualização de Renda**: Ronaldo Dias propôs uma solução de curto prazo baseada em decisões assistidas, onde a pessoa analista atualiza a renda no \*persona\* do \*lead\* para reenviar à análise de crédito e recalcular a oferta, abrindo novas etapas sem necessidade de isenções complexas. Marcelo Rodrigues decidiu seguir inicialmente a linha sugerida por Luiz Morais ([00:04:46](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.dmiwt5q7rzur)).

-----

**Múltiplos Motivos de Refluxo e Atualizações de Tarefas**: Marcelo Rodrigues conversou com Renato e verificou que há estrutura para múltiplos motivos de refluxo, restando confirmar com Cloud sobre volume e complexidade. Luiz Morais relatou a implementação da tarefa 1472 para bloquear a edição de e-mail e telefone se a tela estiver suja via consulta ao BFF, além da tarefa 1447 (em \*code review\*) para conclusão da coleta de documento de identidade ([00:05:52](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.1tb54rjtgdks)).

-----

**Validação Automática de Biometria e Coleta de Identidade**: Luiz Morais detalhou a tarefa 1446 sobre a validação automática da biometria do garantidor via \*execute policy\*, além de mencionar o progresso nas tarefas 1456 de intenção de coleta de identidade e documentoscopia ([00:07:30](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.b6qkjkntlan6)). Mariana Munari informou que subiu a tarefa da aba de documentos de identidade do garantidor (em \*done\*) e está testando correções em mensagens da \*hub\*. Vinicius Rodrigues relatou estar com tarefas em \*code review\* referentes ao CR BEN e à \*spike\* do fluxo de edição de endereço ([00:09:08](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.yo7gxj12pexl)).

-----

**Estimativa e Planejamento para o Fluxo de Endereço**: Ronaldo Dias, Vinicius Rodrigues e Marcelo Rodrigues debateram a estimativa para concluir o fluxo de endereço ainda na mesma semana, marcando uma reunião para a parte da tarde com o objetivo de estimar o esforço e planejar as tarefas no Jira com o auxílio de Luiz Morais ([00:10:23](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.sxfz2510tfgu)).

-----

**Problema de Desembolso e Encerramento Prematuro da Carteira do Consultor**: Marcelo Rodrigues relatou reclamação do time comercial sobre casos em que o pagamento ao cliente (desembolso) não era concluído, mas a tarefa era encerrada e retirada da carteira do consultor. Nathan (do Core Components Prodtec) explicou que a nova estrutura de contratos considera o primeiro pagamento (\*IQ\*) como conclusão da etapa de \*insurance payment\*, liberando o evento antes do pagamento integral ao cliente ([00:14:57](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.ent9ogy8cvlx)) ([00:16:35](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.osk3k1yem0ub)).

-----

**Discussão de Soluções para o Pagamento e Contratos**: Tatiana Nogueira exigiu prioridade máxima para resolver o problema de desembolso no primeiro trimestre ou antes, enquanto Marcelo Rodrigues sugeriu um paliativo ouvindo eventos do banquinho ou adicionando uma etapa no orquestrador ([00:15:51](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.pgbwoitzg2k5)). Ronaldo Dias ponderou sobre a mudança para \*DocuSign\* em vez de \*ClickSign\* no futuro, o que alteraria a criticidade do tema ([00:19:00](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.jxiftoiczzo)).

-----

**Alinhamento de Entregas e Organização de Tarefas de Crédito**: Vinicius Rodrigues e Marcelo Rodrigues alinharam o prosseguimento dos \*PRs\* de crédito, e Marcelo Rodrigues pediu a Luiz Morais que envie o texto de entrega da edição de dados para validação interna antes de publicar no canal de \*release\* de \*core components\* ([00:20:58](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.ypo1gptkurtr)).

-----

**Organização de Capacidade e Divisão de Tarefas de Endereço**: Marcelo Rodrigues explicou o uso de uma planilha de controle (amarelo para em andamento, verde para concluído, branco para pendente) ([00:21:41](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.1b29nkog0eey)). Vinicius Rodrigues assumirá o \*back-end\* da edição de endereço (com testes previstos para a metade da tarde), enquanto Luiz Morais despachará pendências de \*PRs\* antes de atuar no \*front-end\* ([00:22:42](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.9nuzx2j52xex)).

-----

**Alinhamento de Design para Edição de Dados e Endereço**: Erika Miwa Takahama solicitou alinhamento prévio sobre o design das telas de edição de dados e endereço, explicando o padrão de \*drawer\* lateral para adições ([00:24:39](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.a0fk674ejokw)) ([00:26:33](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.77pcnmnxgyh)). Marcelo Rodrigues expressou preocupação com telas abertas gerando complexidade de refluxo, enquanto Luiz Morais propôs refatorar e centralizar as regras de renderização por contexto ([00:27:17](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.6264dimtt0bo)) ([00:29:02](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.uw32misbui71)).

-----

**Restrições de Edição por Etapas e Papel Comercial**: Marcelo Rodrigues defendeu que as edições fiquem estritamente atreladas a atividades específicas (como formalização ou análise pendente) para evitar refluxos descontrolados, enquanto Vinicius Rodrigues argumentou que o comercial necessita de flexibilidade para alterar dados durante contatos sem tarefas formais de decisão ([00:30:58](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.tws1lx9laiw)) ([00:34:20](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.cz769dbu9d7m)).

-----

**Abordagem Baseada em Tarefas versus Edições Aleatórias**: Luiz Morais e Marcelo Rodrigues defenderam que o modelo baseado em tarefas (\*task-based\*) facilita o controle de regras e evita sinais aleatórios que quebram a fila do orquestrador ([00:36:14](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.tndxrteswjrh)) ([00:41:45](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.ukc54wbxi8dl)). Vinicius Rodrigues ponderou que edições arbitrárias dão flexibilidade, mas reconheceu que o modelo baseado em tarefas traz maior previsibilidade técnica ([00:42:52](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.41ks9n6k6h41)).

-----

**Proposta de Reabertura de Tarefas para Edição**: Erika Miwa Takahama propôs uma solução de interface onde a equipe comercial pode clicar em "reabrir tarefa" no visualizador para editar dados específicos, mantendo a estrutura baseada em tarefas no \*back-end\* ([00:51:18](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.h1epy49e1q65)). Marcelo Rodrigues ponderou que, embora ajude o \*front-end\*, o \*back-end\* continuará enfrentando alta complexidade para lidar com cenários de refluxo e contratos já gerados ([00:53:16](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.e27fwwkqd0g2)).

-----

**Padronização de Regras de Edição por Impacto de Negócio**: Vinicius Rodrigues e Marcelo Rodrigues concordaram que a abordagem de reabrir tarefas centraliza a lógica de permissão ([00:54:57](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.i9wvkhakhciv)), mas Marcelo Rodrigues destacou que a granularidade da edição deve refletir o impacto real no fluxo, pois alguns campos (como e-mail e telefone) exigem refluxo de \*KYC\* (\*No Your Customer\*), enquanto outros (como nome) não exigem essa validação adicional ([00:57:09](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.3fqtjkb2md71)).

-----

**Análise dos Dados e Complexidade de Negócio**: Marcelo Rodrigues (Marcelinho) iniciou a discussão apontando que a edição de campos sem um agrupamento claro de steps pode gerar problemas técnicos e de negócio relacionados a sinais de refluxo ([00:58:09](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.qctfkyt284ml)). Erika Miwa Takahama e Vinicius Rodrigues concordaram que a lógica é complexa, e Luiz Morais mencionou que o cancelamento ainda é a "bala de prata". Marcelo Rodrigues (Marcelinho) detalhou um exemplo prático com dados pessoais (telefone e e-mail), explicando que a alteração emite o evento \`personal data collecting completed\`, fazendo com que o orquestrador marque os dados posteriores como "sujos" ([00:58:56](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.d9agzs7rhnx)). O consenso alcançado foi que, embora para a área comercial pareça simples alterar campos isolados, na prática isso exige reprocessamentos e validações complexas que impactam toda a esteira ([00:59:57](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.jgmwdsbrrqzo)).

-----

**Limitação de Edição e Deadlines da Esteira**: Marcelo Rodrigues (Marcelinho) argumentou que, para diminuir a chance de bugs e evitar inconsistências contratuais, é necessário limitar a janela de edição ([01:00:46](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.cwnsrf15a25o)). Foi mencionado por Marcelo Rodrigues (Marcelinho) que, após a geração do contrato (\`contract generation\`), não é possível cancelar a tarefa atualmente, o que exige travar a edição para evitar que o contrato traga informações desatualizadas ou sujas ([01:01:27](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.1npa89q9dx5y)). Marcelo Rodrigues (Marcelinho) relatou que já subiu uma alteração no MDO (sistema atual) para travar qualquer alteração após a geração do contrato devido a problemas em auditorias ([01:04:04](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.u751a4expkyx)). O consenso foi estabelecer limites claros para quando a edição é permitida para evitar o caos operacional ([01:03:12](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.qcz10w6yktm1)).

-----

**Mecanismo de Refluxo e Cancelamento para Endereço**: A discussão aprofundou-se sobre a necessidade de cancelamento na etapa de coleta, especialmente para o comprovante de residência (\`Residence Proof Collecting Customer\`), conforme explicado por Marcelo Rodrigues (Marcelinho). Se o comercial editar o endereço, a tarefa de coleta precisa ser cancelada para que o analisador de isenção rode novamente com o novo endereço ([01:05:45](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.stblhfjv06sf)). Vinicius Rodrigues apresentou o desenho técnico acordado no dia anterior: o sistema abre um \*weight\* para monitorar dados sujos durante a coleta, e caso haja alteração, o step de coleta é cancelado e o fluxo retorna para a análise de isenção ([01:06:41](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.nihnd9tbz532)). O consenso é que, para endereços, essa lógica simplifica o processo, havendo três pontos de avaliação de dados sujos (durante a coleta, no final antes do \*KYC\*, e a cada refluxo para o cliente) ([01:07:35](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.upahi2wd1aig)).

-----

**Regras de Bloqueio de Edição e Etapa de Formalização**: Marcelo Rodrigues (Marcelinho) recapitulou que a edição será permitida livremente até a etapa de \*Noer Customer\*, que marca a entrada na formalização. Caso a formalização retorne com \*grey zone\* na análise de backoffice (\`formalization analysis backoffice\`), a tarefa de contato comercial (\`sales contact backoffice\`) é reaberta, permitindo novamente a edição através do visualizador de lápis ([01:09:37](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.6g9x57qclx1x)) ([01:12:54](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.ta4x2ij5l5j0)). Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) concordaram que a alteração de endereço ou dados após a aprovação inicial em formalização constitui um \*corner case\* raro (menos de 1% dos casos), sendo aceitável descartar esses cenários na entrega atual para focar nos 90% dos casos de conversão ([01:15:11](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.wbuzl977rxzz)).

-----

**Abordagem Técnica e Implementação de Chains**: Vinicius Rodrigues questionou se a abordagem adotada seria baseada em tarefas (\*task-based\*), ao que Marcelo Rodrigues (Marcelinho) esclareceu que, semanticamente, funciona como \*pending/completed\*, mas opera emitindo apenas o status \*completed\* para evitar complexidades desnecessárias no orquestrador atual ([01:18:20](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.wc97c1hulmnl)). Vinicius Rodrigues propôs criar uma classe/abstração específica para gerenciar as \*chains\* e seus métodos de cancelamento (\`cancel\`), permitindo reutilização por outros produtos como o \*Home\* ([01:19:02](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.5nc1corzhouq)). O consenso técnico foi documentar a solução e as abordagens negadas, utilizando a gravação da reunião para gerar um documento de design (\*ladoc\*) com o auxílio de ferramentas de IA ([01:20:33](https://docs.google.com/document/d/158wigKoakFP_NE3YbqHPuTK4KEzDqQ4j0I-MvqhAUYQ/edit?ouid=108913238464406425154#heading=h.ncpumj1qij0o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9AQl6jcoozttsdn9qeGnDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 17, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** Vai lá,

**Ronaldo Dias:** Boa. Só para bater o martelo. Então, eh, os limites de CR acho que em teoria são iguais ali para do paploa. Eh, então, nesse caso, não precisamos de um if de produto. Eh, essa essa parte tá em review. Eu acho que o que precisamos combinar o jogo é que estamos come com a galera que estamos começando com esse. Outros filtros podem ser adicionados ali, mas esse é o primeiro, tá? E acho que se eles já estão falando de pouco volume, se a gente liga isso, eles vão ter menos volume ainda nesse primeiro momento. Então acho que não é uma dor de volume curtíssimo prazo aqui,

**Vinicius Rodrigues:** Não,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** não é boa.

**Ronaldo Dias:** Dá pra gente evoluir em dezembro novos filtros conforme a gente vai aumentando o tráfico.

**Vinicius Rodrigues:** Perfeito.

**Ronaldo Dias:** Belê?

**Vinicius Rodrigues:** Ele aí, só lembrando que topup para eles aderirem a essa nova step, eles precisam puxar do lado deles a orquestração, tá? Mas bem simples,

**Ronaldo Dias:** Tá.

**Vinicius Rodrigues:** é só uma nova step antes da mesa.

  
  

### **00:01:01**

  

**Ronaldo Dias:** Então, Tati, acho que esse ponto é importante lá com o NR, porque o como o workflow é diferente, tá só pro first low a solução, tá?

**Tatiana Nogueira:** O do Ben,

**Ronaldo Dias:** Isso.

**Vinicius Rodrigues:** É isso.

**Tatiana Nogueira:** vou ver, né?

**Vinicius Rodrigues:** Eh, então a e hora ou outra até até eu penso, pô, puxo para top,

**Tatiana Nogueira:** Não, não.

**Vinicius Rodrigues:** mas o ruim de top é é o teste,

**Tatiana Nogueira:** Tá certo. Não tem que puxar não.

**Vinicius Rodrigues:** tá, Tati?

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** testar é eh que é chato.

**Marcelo Rodrigues (Marcelinho):** É o teste.

**Vinicius Rodrigues:** Se não fosse o teste,

**Marcelo Rodrigues (Marcelinho):** Ontem vist.

**Tatiana Nogueira:** Aham.

**Vinicius Rodrigues:** eu faria esse esforcinho aí hora ou outra.

**Tatiana Nogueira:** Não, fica tranquilo. É outro workflow. Não faz sentido a gente mexer não.

**Ronaldo Dias:** É, aqui foi a abordagem que foi adotada.

**Tatiana Nogueira:** Tá.

**Ronaldo Dias:** Se fosse mais uma coisa só,

**Tatiana Nogueira:** Você só

**Ronaldo Dias:** talvez até faz sentido, mas querendo não é uma jornada apartada.

**Tatiana Nogueira:** tá.

**Vinicius Rodrigues:** Uhum.

**Tatiana Nogueira:** Você só me faz mais gentileza, V. Não sei se você gerou alguma documentação disso para eu passar para eles.

  
  

### **00:01:49**

  

**Vinicius Rodrigues:** Posso mandar sim?

**Tatiana Nogueira:** Tá bom.

**Vinicius Rodrigues:** Uhum.

**Tatiana Nogueira:** Valeu.

**Ronaldo Dias:** Boa, gente, vamos paraa daily rapidinho que eu e a Tati temos um hard stop ali às 10:30.

**Tatiana Nogueira:** É,

**Ronaldo Dias:** Pode ser.

**Tatiana Nogueira:** mas eu preciso ir para daily da minha nova squad. Eu tenho uma nova squad, pessoal. Ver se vocês estão sabendo agora collections é comigo.

**Vinicius Rodrigues:** No tá pouco, hein?

**Ronaldo Dias:** Aqui é onde o sol toca. Tá tá.

**Vinicius Rodrigues:** Caramba.

**Ronaldo Dias:** É que nem Rei Leão.

**Vinicius Rodrigues:** Olha, tá, eu já eu já tava esperando o próximo, nossa próxima call ali de AE que a gente faz para falar o que o que tá bom, o que não tá. Já ia falar, a Tati tá sobrecarregada agora mais do que nunca.

**Ronaldo Dias:** Tá mais ainda. Да.

**Vinicius Rodrigues:** Tá mais ainda.

**Tatiana Nogueira:** Op\! PM virot. É, vai dar tudo certo. Entendeu umas coceiras, mas também uma alegra já passou, gente.

**Vinicius Rodrigues:** Boa. Começar pelo Marcelin, então.

**Marcelo Rodrigues (Marcelinho):** Bom, então estou de volta na na parte lá de rever os dados eh pessoais.

  
  

### **00:02:54**

  

**Marcelo Rodrigues (Marcelinho):** Então eu tô olhando agora, começando a ver, vou começar a ver dados profissionais de da parte de renda lá. Vou começar a ver esse esse tópico. A ele eu tô pint pode falar.

**Ronaldo Dias:** Eh, posso dar uma sugestão talvez de um outro que eu acho que esses dados profissionais, tirando renda, eles têm menos impacto. Eu acho.

**Marcelo Rodrigues (Marcelinho):** É que na conversa com o comercial ele falou que acontece com certa frequência a questão do valor abaixo da renda,

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** mas tem algum outro quer ver?

**Ronaldo Dias:** não. Renda, renda. Sim, mas é que eu tô eu entendendo que você tá falando do pacote todo ali de edição. De Se eu trocar uma descrição lá dos dados adicionais, seria editar isso aí também ou não?

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Ronaldo Dias:** Ou é só renda?

**Marcelo Rodrigues (Marcelinho):** É, é, é que eu não parei ainda para entender. A princípio, eu acho que só renda daria para isso, para deixar apartado,

**Ronaldo Dias:** Tá. Não, aí eu concordo,

  
  

### **00:03:42**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** tá? Eu acho que eu focaria só em renda. Esses textos de apoio dá para ser um nota, sabe?

**Marcelo Rodrigues (Marcelinho):** Boa. É, acho que acho que nesse ponto é ainda não comecei a ver. Tal justamente começar agora porque tem o time lá de Rome tava subindo também.

**Ronaldo Dias:** Boa.

**Marcelo Rodrigues (Marcelinho):** Fiz review nos PRs, então tem umas coisas rolando em paralelo.

**Ronaldo Dias:** E Marcelinho, até escrevi um negocinho aqui, ideia, talvez pensando em justamente no cenário de renda. Talvez seja um aqui a minha cabeça, tá?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Pode ser que não deveria ser isso, meu rascunhão.

**Marcelo Rodrigues (Marcelinho):** О.

**Ronaldo Dias:** Eu pensei num cenário de divisão porque tem a edição de renda pelo consultor, que eu acho que essa é a mais complexa, mas talvez tem uma edição mais menos complexa, que é a de crédito na tarefa de análise.

**Marcelo Rodrigues (Marcelinho):** análise de crédito lá na

**Ronaldo Dias:** Não, na não só análise de crédito, análise de documento de renda.

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Ronaldo Dias:** Porque ali eles já poderiam aferir a renda, já teoria eles têm peso de validação.

  
  

### **00:04:46**

  

**Ronaldo Dias:** Então não precisa rodar renda presumida, não precisa rodar nada disso, é só poder atualizar a renda. A única diferença é que teria que jogar, na minha opinião, para a análise de crédito depois para recalcular a oferta.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Ronaldo Dias:** Aí o que eu pensei é no decisões assistidas, o analista muda a renda normal, ele só faz uma atualização lá no em personencia o lead eh para passar de novo pro análise de crédito. Aí abre a tarefa de análise de crédito e acertando tudo, o lead poderia seguir normalmente com com a renda validada e a oferta recalculada. Talvez seja mais simples do que ficar lidando com isenção, com outras coisas, sabe? Aqui não tem cancelamento de nada em teoria,

**Marcelo Rodrigues (Marcelinho):** S.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Ronaldo Dias:** É só abertura de steps novos. sugestão aí de uma possibilidade de mais curto prazo.

**Marcelo Rodrigues (Marcelinho):** Boa. Eu vou seguir na linha que o Luiz tinha sugerido de fazer, explorar tudo, fechar esse refinamento, eh,

**Luiz Morais:** Что?

**Marcelo Rodrigues (Marcelinho):** e depois com esses detalhes aí eles dão continuidade, né?

  
  

### **00:05:52**

  

**Marcelo Rodrigues (Marcelinho):** Não sei se o Luiz ouvindo consegue pegar depois aí quando tiver livre, porque aí não trava, eu consigo olhar outros assuntos paralelos que estão rolando ali. Inclusive um que veio de a é aqueles múltiplos motivos de refluxo, sabe? Eh, eu tava até conversando com o Renato e a gente parece que tem estrutura para isso. Então em parada só ia confirmar aqui com Cloud se a gente tem estrutura para isso, mas aí só pra gente ter uma noção de volume, de tipo complexidade, pra gente ver se faz sentido encaixar em que momento.

**Ronaldo Dias:** Não, belê.

**Vinicius Rodrigues:** Beleza.

**Luiz Morais:** Opa, bom dia, pessoal. Eh, ontem eu peguei só uma de adição de dados para elas bloqueadas com essa última 14 72. E resumindo, é para quando o pessoal abrir a tela e a tela sujar, alguém fazer terminar em outra tela, eh ele não deixar mais fazer alteração, né? ele consulta pelo BFF e aí se a tela tiver suja ele cava a edição de e-mail e telefone. Depois dessa 1447, segunda do meio aí em code review, na última daily eu tinha implementado ela aberto PR, mas estava faltando o testend, né?

  
  

### **00:07:30**

  

**Luiz Morais:** Eu fiz o testend, mandei para review ela também é de concluir a coleta do documento de identidade. Quando o Trush mandou evento lá que terminou, ele encerrar o step, concluir o step. Eh, depois eu implementei, já mandei para review essa essa última aí, 1448 que tá em C de review. Eh, 148. Mostrei aqui de novo. Validação automática. Cadê isso aqui, ó? Desculpa, é 1446. Validação automática da biometria do garantidor. Ouvindo? Deixa eu aumentar um pouquinho que não tô enxergando nada aqui. Ah, boa.

**Vinicius Rodrigues:** Так.

**Luiz Morais:** 1446. Pronto. Que é validação automática da biometria do garantidor. É basicamente ela. Essa validação, na verdade, é a política. Ela vai bater lá no execute policy para fazer a validação da biometria.

**Ronaldo Dias:** Опа.

**Luiz Morais:** Indo para essas questão em progress, tem duas porque eu tô fazendo o teste de uma. Então o Claudinho vai acompanhando o teste. Enquanto isso, ele tá processando, implementando o PR da outra. E essa 1456, essa primeira aí é da intenção da coleta de identidade do garantidor.

  
  

### **00:09:08**

  

**Luiz Morais:** E essa outra de baixo, ela é da documentoscopia que manda para análise e pede a política. Em resumo, é isso, sem impedimentos. M.

**Vinicius Rodrigues:** Boa.

**Mariana Munari:** Bom dia. Eu acabei, eu acabei de subir a essa tarefa que tá em Donei, que é a parte de da aba de documentos de identidade do garantidor. E essa que tá em code review é a tarefa pai. Eu acho que só faltou eu finalizar ela também. E aí eu tô seguindo em desenvolvimento aquela da hub que eu comentei ontem que eu tinha acabado de puxar. Eu tô testando ela já. Tem alguns momentos que a mensagem aparece em alguns momentos que ela não aparece mesmo tendo a tag do garantidor. E aí eu tô analisando isso para poder passar lá paraa frente também para deixar ela redonda. Fora isso, não tenho mais nada.

**Vinicius Rodrigues:** Beleza, Mária. Bem, eh, o que tá comigo são as tarefas ali em code review referente a ao que a gente estava conversando, né, sobre eh não enviar pra mesa os leads que ultrapassam o CR total, que é o CR BEN.

  
  

### **00:10:23**

  

**Vinicius Rodrigues:** Eh, tinha um ah, entre elas tem a spike aqui também. Cadê aqui a spike do fluxo de edição de dados de endereço. Então, acho que com aquela conversa que a gente teve ontem, a gente fechou o escopo ali, tá? Vai atender bem o que que a gente precisa. Daí acho que os próximos passos agora é só eh transcrever aquele aquele desenho para um descrição da tarefa pra gente poder puxar. Beleza? Acho que do meu lado é isso. Acho que do boot foi, pessoal.

**Ronaldo Dias:** E galera, aqui tentando pegar um cheiro já, tá? Dado que a gente refinou ali, tudo, discutiu. Eh, vocês têm um chute? Vocês acham que a gente consegue fechar a parte de endereço essa semana ainda?

**Vinicius Rodrigues:** Acho que sim, né?

**Ronaldo Dias:** Ou muito ousado ou tô sendo até pessimista demais?

**Marcelo Rodrigues (Marcelinho):** Eu acho que aquele 80, sim. Inclusive a gente eh eu fiquei lá de combinar isso daí, né? Quanto tempo que a gente demora? Eh, vale.

  
  

### **00:11:25**

  

**Marcelo Rodrigues (Marcelinho):** Vamos fazer uma conversa agora aqui. Não sei se vocês podem, deixa eu ver como que tá a agenda aqui. Aqui tem bastante coisa hoje, né? Mas hoje à tarde,

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** vocês tiverem um tempinho, a gente conversar disso pra gente estimar, pra gente propor esse plano,

**Ronaldo Dias:** pode ser porque dependendo,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** sei lá, putz, pegou fogo, eu preciso devolver o Luiz, mas eu posso roubar alguém lá. de de cont.

**Tatiana Nogueira:** de collections.

**Ronaldo Dias:** Eu posso roubar a gente tudo quanto é canto aqui.

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** Não necessariamente resolve,

**Tatiana Nogueira:** Oh.

**Ronaldo Dias:** né? às vezes trazer mais gente sem contexto piora,

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** Mas eh a gente pode tentar se reorganizar, tá?

**Luiz Morais:** Vamos criar as tarefas de endereço ou ainda tem alguma pendência?

**Ronaldo Dias:** Eu acho que do que a gente discutiu ontem,

**Vinicius Rodrigues:** Acho que não dá para criar sim. É, é, é, é. Vale. Eh, eu tava tendo papo Marcelin na sexta que era só, a gente tava só discutindo como a melhor forma de no orquestrador, eh, fazer aquele fluxo que a gente desenhou ontem.

  
  

### **00:12:27**

  

**Vinicius Rodrigues:** Eh, acho que o Marcelinho já fez uma primeira parte no PR dele. É, dá para aproveitar algumas decisões que ele tomou ali, porque apesar de apesar de parecer simples assim em tela, pro orcestrador tem que fazer de com jeitinho mais bem pensado para não virar virar uma grande bola de lama, né? Daí, mas acho que dá para puxar sim. E vai, quem puxar a tarefa vai se ajustando,

**Luiz Morais:** Eu

**Vinicius Rodrigues:** se ajeitando ali, tem encontrar a melhor forma. Mas é para ser simples também, tá?

**Marcelo Rodrigues (Marcelinho):** Isso eu acho que depende muito assim dos detalhes do que que a gente consegue colocar dentro ou fora, mas pelo menos uma estimativa, né?

**Vinicius Rodrigues:** Uhum. Não tá, tá tranquilo.

**Ronaldo Dias:** tão boa, gente,

**Luiz Morais:** vou escrever, vou escrever.

**Ronaldo Dias:** Porque é porque

**Luiz Morais:** ver a quantidade de tarefas para melhor.

**Ronaldo Dias:** aí vocês vão me ajudar a dormir mais tranquilo ou mais preocupado. Então vamos se organizar para tarde. A gente então fazer esse exercício. Acho que já vai ter as tarefas dessa primeira quebrada.

  
  

### **00:13:29**

  

**Ronaldo Dias:** Acho que os outros deveriam surfar um pouco do das mesmas decisões que a gente tá tomando aqui,

**Vinicius Rodrigues:** Угуm.

**Ronaldo Dias:** né? Então acho que pelo menos essa parte mais estrutural destravada, a gente pode ter uma facilidade maior aí para para lidar com outros

**Marcelo Rodrigues (Marcelinho):** Eu achei

**Ronaldo Dias:** casos.

**Luiz Morais:** Qualquer coisa,

**Marcelo Rodrigues (Marcelinho):** um

**Luiz Morais:** fecha os contratos aí da da das tescas de fronte e tudo. E essa outra que ficar alguma pendência não impede que adiantar uma

**Ronaldo Dias:** Eu

**Luiz Morais:** partida. Yeah.

**Marcelo Rodrigues (Marcelinho):** Eu achei um espaço aqui, deixa eu ver, em às 3 horas. Será que daria certo?

**Ronaldo Dias:** consigo.

**Marcelo Rodrigues (Marcelinho):** Deixa começar.

**Luiz Morais:** 3 horas tem um ano a Mas eu falo como é que tá

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Eh, edição de dados, né? Eh, tem outros assuntos que estão rolando lá em paralelo. Eh, tem um detalhe só que surgiu ali, Tati, que o time do Comercial reclamou que teve um caso que a gente não terminou o pagamento pro cliente, o desembolso, né?

  
  

### **00:14:57**

  

**Marcelo Rodrigues (Marcelinho):** E lidí. foi finalizado, foi marcation foi encerrada e com isso ele tira da carteira do consultor esse atendimento, né? Aí eu fui conversei ali no no Core Components Prodtec, eu conversei com o Nathan ali, ele me explicou que na nova estrutura com contracts realmente não tem o primeiro pagamento é o que vale. Aí ele já retorna pra gente, ó, tá tudo certo aquele step de insurance payment, ele já manda completed no primeiro pagamento. Qual que era o primeiro pagamento de quê? Então, pagou o IQ,

**Vinicius Rodrigues:** Oh.

**Ronaldo Dias:** Izou.

**Marcelo Rodrigues (Marcelinho):** demorou para pagar o cliente e aí ficou nisso e aí ele encerrou e aí o que acontece? Tirou da carteira do consultor. Aí na hora que a pessoa falou: "Tá demorando aí ficou meio que sem vem,

**Tatiana Nogueira:** tava no limbo,

**Marcelo Rodrigues (Marcelinho):** tava meio que não limba isso." Só que aí o que que ele

**Tatiana Nogueira:** mas daí eu ach contracts vai

**Marcelo Rodrigues (Marcelinho):** falou?

**Tatiana Nogueira:** direcionar e isso tá

**Marcelo Rodrigues (Marcelinho):** Eh, que acho que só vai ajustar isso em Q1, tá?

  
  

### **00:15:51**

  

**Tatiana Nogueira:** doido não tem como não, isso é prioridade.

**Ronaldo Dias:** muito tempo com esse problema.

**Tatiana Nogueira:** Não tem que ser essa semana.

**Marcelo Rodrigues (Marcelinho):** Então aí é que tá, ó.

**Tatiana Nogueira:** A gente tem algum paliativo,

**Marcelo Rodrigues (Marcelinho):** É que ele falou que então

**Tatiana Nogueira:** tipo, para identificar que o cliente tá no limbo?

**Marcelo Rodrigues (Marcelinho):** o paliativo seria pra gente segurar talvez fazer o que ver como que o core faz, que raio de evento que ele escuta lá pra gente escutar também e colocar um step adicional no orquestrador para

**Tatiana Nogueira:** Tem uma trad,

**Marcelo Rodrigues (Marcelinho):** segurar.

**Tatiana Nogueira:** né? Me marca na trad,

**Marcelo Rodrigues (Marcelinho):** Tem.

**Tatiana Nogueira:** por favor.

**Marcelo Rodrigues (Marcelinho):** Vou vou te mandar aqui.

**Tatiana Nogueira:** Aí, aí a gente, eu alinho com o Gui também. Yeah.

**Vinicius Rodrigues:** Mas na esteira antiga a gente a gente só finaliza quando faz onard em service, sen não Marcelin?

**Marcelo Rodrigues (Marcelinho):** Então, mas fez onboard, a gente fez onbard search na esteira nova sem ter o desembolso.

**Vinicius Rodrigues:** Ah, chegou a fazer umbard.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Sentu des

  
  

### **00:16:35**

  

**Vinicius Rodrigues:** Mas en mas é é porque enchu a gente ainda não fez um board,

**Marcelo Rodrigues (Marcelinho):** ele liberou tudo.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Enchu a

**Marcelo Rodrigues (Marcelinho):** o sinal do insurance veio na hora que pagou IQ e não quando pagou tudo, pagou o cliente também.

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** Ele primeiro paga IQ e depois paga o cliente.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Só que o primeiro pagamento já mandou o evento e a gente já mandou paraa frente.

**Ronaldo Dias:** a gente tinha que ver se existe um evento, talvez nesse cenário do cliente ser pago, dado se dado que existe essa a sequência ouvir os dois,

**Marcelo Rodrigues (Marcelinho):** Então assim,

**Ronaldo Dias:** se é que existe.

**Marcelo Rodrigues (Marcelinho):** contaria uma gambiarra de escutar banquinho direto, entendeu? Essa seria o paliativo.

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** Seria um paliativo. A solução é dentro de cont, só que eles falaram que tá só em Q1, que acho que eles conseguem puxar. Esse é o ponto.

**Ronaldo Dias:** não,

**Vinicius Rodrigues:** Mas o pagar IQ já é o mesmo que fazer umbarding service.

  
  

### **00:17:18**

  

**Ronaldo Dias:** mas acho não, não é que pagar o IQ estrava a gente para chamar o service.

**Marcelo Rodrigues (Marcelinho):** O Pagarique tá concluindo enchuance.

**Vinicius Rodrigues:** Então, então, então essa é que você comentou, né? Bora ver como é feito na esteira antiga. Esteira antiga só conclui a a a application com o evento de onboarding. Então, a gente a gente tá se baseando,

**Marcelo Rodrigues (Marcelinho):** Não, mas o gente que controla na esteira nova,

**Vinicius Rodrigues:** então esse é o detalhe.

**Ronaldo Dias:** A gente tá controlando agora.

**Vinicius Rodrigues:** A gente a gente só a gente não deveria mudar parar de olhar para insurance e e olhar e só tirar da carteira quando fizer um boarding service. M.

**Marcelo Rodrigues (Marcelinho):** mas a gente que dispara o boarding service. É diferente a estira antiga. Ela é orquestrada. Quem orquestra é BSP. Na esteira nova,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** nós que orquestramos, eles já inverteram.

**Ronaldo Dias:** tá do nosso lado.

**Marcelo Rodrigues (Marcelinho):** É o orquestrador que fala qual a etapa.

**Ronaldo Dias:** Да.

  
  

### **00:18:07**

  

**Marcelo Rodrigues (Marcelinho):** Assim que terminou o insurance, automaticamente já vai disparar o onboarding. É, quem controla é o orquestrador do nosso lado, não é BSP que faz automático.

**Vinicius Rodrigues:** Não. Sim. Perfeito. Mas, mas não é, mas até o onboarding o tá, entendi. Entendi. Mas eu acho que independente disso, a gente deveria esperar todos os pagamentos acontecerem pra gente então tirar da carteira.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Então, no mesmo momento que for fazer um boarding,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** a gente tira esse cara, tira esse lead da carteira do consultor,

**Ronaldo Dias:** É,

**Vinicius Rodrigues:** porque significa que deu tudo certo e não precisa mais de mais auxílio, né?

**Ronaldo Dias:** é, o problema é que nesse caso só mudar o ponto de em que a gente descarteiriza não resolveria, porque como a gente tá acionando antes da hora o onboarding servicing, ele sairia da carteira no mesmo momento.

**Vinicius Rodrigues:** Ah, perfeito, entendi o ponto. Tudo é tudo tá tudo tá antes da hora.

**Ronaldo Dias:** Tá tudo sendo feito antes,

**Vinicius Rodrigues:** Nossa, é,

**Marcelo Rodrigues (Marcelinho):** M.

  
  

### **00:19:00**

  

**Ronaldo Dias:** não é só o Faltou fazer o pagamento do cliente de fato.

**Vinicius Rodrigues:** entendi, gente. Entendi. Entendi. Uhum. Puts, né?

**Ronaldo Dias:** Então, na verdade, a gente teria que ter algum sinal de que a etapa de pagamento foi concluída.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** Acho que isso ressignifica um pouco ali a conclusão do contractu eh

**Marcelo Rodrigues (Marcelinho):** É que é que o insance não era tudo. Eu tinha entendido que assim o step conceitual que a gente tinha era tudo, não era pagamento como um todo. Insurance.

**Vinicius Rodrigues:** Ja.

**Ronaldo Dias:** eu tinha essa leitura também. Eh, vamos debater e acho que dá para dar uma conversada melhor lá em Contrax,

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** assim, Contrax tem uma frente que tá para entrar, mas ainda não entrou, que aí eu concordo que se fosse isso,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Ronaldo Dias:** seria difícil a gente forar fila aqui com facilidade. Seria uma mudança para doc sign ao invés da click sign. Eh, isso aí eu não tenho tá bem quente e tudo mais, mas ainda não assinou contrato, não tem o que trabalhar, ainda não tem nem sistema liberado pra gente mexer.

  
  

### **00:20:02**

  

**Ronaldo Dias:** Então eu acho que nesse momento eles pod talvez esse tema seja mais crítico, sabe?

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Mas

**Marcelo Rodrigues (Marcelinho):** o que eles estão vendo lá de criticidade é por causa daquela estrutura de home, ox banquinho com a chegada de home na esteira.

**Ronaldo Dias:** ah, mas f\*\*\*-se, isso aí tem tempo, cara.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Isso aí não precisa tá Isso aí não precisa estar pronto em Q4.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Ninguém morre se não tiver pronto Q4. Então é mais esse alinhamento. Tanto que se entrar doxign esse tema perde de home e perde peso,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** Boa.

**Ronaldo Dias:** Eh, então qual coisa tem uma tem uma trad que estão discutindo isso, eu já dou meus pitacos lá.

**Marcelo Rodrigues (Marcelinho):** É, eu marquei você, Ronaldo.

**Ronaldo Dias:** Boa. Valeu. Valeu. Então, fechou. Gente,

**Vinicius Rodrigues:** Beleza,

**Ronaldo Dias:** eu preciso fugir pra outra ou pode falar

**Vinicius Rodrigues:** vamos seguir com, desculpa, vamos seguir com meus PRS, então, Marcelinho Ronaldo ali de de de crédito.

  
  

### **00:20:58**

  

**Vinicius Rodrigues:** Так. Vamos paraa frente,

**Marcelo Rodrigues (Marcelinho):** Bora.

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** Vamos pra frente.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** foi só dar um toque lá, galera. A gente vai entregar só isso aqui por enquanto. Aí depois a gente vai aos poucos adicionando, tá?

**Vinicius Rodrigues:** Tá. Não. Beleza. Sim.

**Marcelo Rodrigues (Marcelinho):** Baixo só desse toque lá.

**Vinicius Rodrigues:** Beleza. Fechou.

**Ronaldo Dias:** Boa. Falou, galera.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Valeu,

**Marcelo Rodrigues (Marcelinho):** e Luiz,

**Vinicius Rodrigues:** gente.

**Marcelo Rodrigues (Marcelinho):** eh, se você puder mandar o texto lá da entrega do de edição de dados, eh, a gente costuma mandar ali no nosso time mesmo estreito para validar o texto e depois a gente manda no release score componente. Mandei o canal por isso

**Luiz Morais:** Boa. Beleza.

**Marcelo Rodrigues (Marcelinho):** daqui, só pra gente fazer o texto lá explicando assim o que que foi entregue e tal, naquele padrãozinho que tem lá de beleza.

**Luiz Morais:** Tá bom.

**Vinicius Rodrigues:** Só um ponto aqui.

  
  

### **00:21:41**

  

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Vinicius Rodrigues:** Marcelinho, eh, como que a gente tá de tarefas aqui no time? Porque eh meio que agora vai ter tarefas de do orquestrador para endereço. Eu eu tô trocando essa parte de crédito, mas é só esperar o o approve dos PRs, só pra gente se se organizar quanto a quem vai tocar as próximas tarefas.

**Marcelo Rodrigues (Marcelinho):** Eh, eu tô centralizando na planilha,

**Vinicius Rodrigues:** Como é de capaz?

**Luiz Morais:** Пос.

**Marcelo Rodrigues (Marcelinho):** tá? Eu tô pintando ali, ó, que tá em amarelo, que já tá puxando. E aqui eu coloquei, ó, tá em descover pelo Vini, ó. E aí eu vou até colocar aqui o meu agora também em amarelo que eu tô olhando para esse. Eh, então não sei se vocês vem uma forma melhor de tocar, mas eu tava colocando aqui, só mudando aqui e colocando no comentário ali, ó,

**Vinicius Rodrigues:** S.

**Luiz Morais:** Amarelo está. Amarelo é para pegar. É.

**Marcelo Rodrigues (Marcelinho):** eh, que já tá em andamento. Aí o branco aqui é o verde é o que já terminou, amarelo que tá em andamento e branco que tá pendente ainda.

  
  

### **00:22:42**

  

**Marcelo Rodrigues (Marcelinho):** Ja.

**Luiz Morais:** Amar tem andamento. О.

**Vinicius Rodrigues:** Essa essa essa tesque do de endereço pro orquestrador não precisa ser mais de uma pessoa, né? Porque no fim a gente só tem que orquestrar e fazer eh levar aquele fluxo ali pro orquestrador. Temos capacity.

**Marcelo Rodrigues (Marcelinho):** É, eu só preciso ver se a gente divide um e outro, né? Mas eu tava pensando naquela linha de que o Luiz sugeriu de eu botar lá só o fazer o refinamento, tal, colocar o detalhe, gerar tesque no gig.

**Luiz Morais:** Test que colocar o conteúdo,

**Vinicius Rodrigues:** Perfeito. Uhum.

**Luiz Morais:** o contexto lá e jogando pra gente. Ó, eu tô em garantidor praticamente, já fiz uma tesque de edição de de dados. Aí eu posso pausar garantidor, não é prioridade, puxar endereço. Aí cabe quantas pessoas vocês acham? No back dis que já só cabe uma, né?

**Vinicius Rodrigues:** É, ah, tá. Tem a parte do fronte de endereço, né?

**Luiz Morais:** É o front já tem algumas coisas que está já em draft já.

  
  

### **00:23:49**

  

**Marcelo Rodrigues (Marcelinho):** É, eu acho que daria para ajudar nesse ponto, né, Vini? Ele tem algumas coisas em grafic, ele já tem o contexto. Ele trocar fonte back.

**Vinicius Rodrigues:** C'est Ela Ah,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** pode ser.

**Luiz Morais:** É,

**Vinicius Rodrigues:** Entendi.

**Luiz Morais:** o Vin tem o contexto do back, com certeza vai entregar muito mais rápido, né? Aí eu poderia, por exemplo, tentar despachar esses PF que estão na minha fila aqui enquanto Vin faz o back e aí não sei se à tarde V, como é que Vin estaria?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Pode ser até desligar também.

**Luiz Morais:** Você já teria feito esse PR aí?

**Marcelo Rodrigues (Marcelinho):** A gente liga depois, mas desculpa.

**Vinicius Rodrigues:** Opa,

**Luiz Morais:** Qual estimativa?

**Vinicius Rodrigues:** travou.

**Luiz Morais:** Tu acha que o qu Até o final do dia isso, esse back fica pronto ou seria amanhã? Desculpa chatear a partir do

**Vinicius Rodrigues:** Pois é, mas você fala, você fala o prazo seria falar para poder

**Luiz Morais:** back aí doção e endereço.

**Vinicius Rodrigues:** ligar o fronte.

  
  

### **00:24:39**

  

**Luiz Morais:** Isso para tá o back já liberado para o teste endro.

**Vinicius Rodrigues:** Ah, tá. Não, acho que até acho que até o fim do até o fim da no meio da tarde ali acho que já dá para testar alguma coisa,

**Luiz Morais:** Ah, boa.

**Vinicius Rodrigues:** entendesse?

**Luiz Morais:** Porque aí eu vou fal falha

**Vinicius Rodrigues:** Desculpa. É, é, daria pra gente já fazer alguns testes ali, né, de reação.

**Luiz Morais:** boa. Porque aí até por agora eu vou focar então despachar esses meus PR para ficar acumulando e aí quando tu liderar eu vou fazer o já puxar o draft que de fronte que tem aqui já fazer o teste para ver se resolve. Se resolver, a gente já sobe rapidinho.

**Vinicius Rodrigues:** Boa. Tranquilo.

**Erika Miwa Takahama:** Eh, só ia pedir para quem pegasse o front pra gente alinhar rapidinho como que foi pensado, tá? Porque eu peguei o que o Marcelinho postou de NPC, eh, tem alguns pontos ali sobre aquela aba de edição de dados pessoais, mas eu não sei como que foi pensada essa aqui de endereço.

  
  

### **00:25:35**

  

**Erika Miwa Takahama:** Então, se a gente conseguir já alinhar e já alguma coisa já precisar ajustar, é melhor fazer antes do que depois, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Esses de dados pessoais a gente precisou correr, por isso que eu entreguei naquela tela zoada mesmo.

**Erika Miwa Takahama:** Uhum. Sim, sim. Tranquilo.

**Marcelo Rodrigues (Marcelinho):** Mas esses de endereço realmente a gente tem mais folga.

**Luiz Morais:** Marcelin fez o ex aí.

**Marcelo Rodrigues (Marcelinho):** Eu já já foi o gol da como é que

**Erika Miwa Takahama:** Designer.

**Marcelo Rodrigues (Marcelinho):** é?

**Erika Miwa Takahama:** É designer.

**Marcelo Rodrigues (Marcelinho):** Lamano de Deus, né?

**Erika Miwa Takahama:** Beleza. Mas quem pegar então dá um toque, eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Erika Miwa Takahama:** e aí a gente conversa.

**Luiz Morais:** Tá aí são dois lugares. O o o na aba de formalização vai ter endereço lá também. Aquela aba que você criou edição de nome, telefone, Marcel na tesque de formalização, de análise de formalização, lá vai ter endereço também.

**Marcelo Rodrigues (Marcelinho):** Então, a essa de endereço, será que já não vale a gente revisar ali com a Érica?

  
  

### **00:26:33**

  

**Marcelo Rodrigues (Marcelinho):** Porque o ideal seria aquele botão editar, né? Tudo tá naquele botão editado,

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** imagino.

**Luiz Morais:** acho que leva para um canto só.

**Erika Miwa Takahama:** É, então,

**Luiz Morais:** Leva para um formulário só.

**Erika Miwa Takahama:** eh, até eu acho que é o visualizador de LAP, né, que tá com aquele botão editar e abre o drawer lateral.

**Luiz Morais:** É.

**Erika Miwa Takahama:** Eh,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Erika Miwa Takahama:** a ideia da da experiência que eu tinha alinhado com a Carol também era de tudo que for adição vai sempre ter o botão e aí abre na lateral e aí todos os campos vai est lá Yeah. dentro. Se a gente conseguir já até acho que para vocês fica mais fácil,

**Luiz Morais:** Boa.

**Erika Miwa Takahama:** né? Porque seria um componente só, entre aspas,

**Luiz Morais:** É, é,

**Erika Miwa Takahama:** que replica.

**Luiz Morais:** aproveita já.

**Erika Miwa Takahama:** É.

**Marcelo Rodrigues (Marcelinho):** Exato. M.

**Erika Miwa Takahama:** E aí a ideia é que qualquer tipo de eh de portal que seja, independente dele, tem essa mesma experiência.

  
  

### **00:27:17**

  

**Luiz Morais:** Boa.

**Erika Miwa Takahama:** Aí acho que o endereço serveria a mesma coisa.

**Luiz Morais:** Então já tirar

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** É, eu eu acho que a gente só precisa tomar cuidado que assim, eh, são dois comportamentos que a gente viu, tá? Tipo, uma a é problemático hoje pra gente uma tela aberta que nem o editor de lápis, sabe? Tipo, ah, o botão editar lá, qualquer um clica lá em editar. altera o dado como quer, porque isso gera muito refluxo, muita complexidade de refluxo, porque depende do da etapa, é um tipo de refluxo que vai rodar. Então o que que a gente fez,

**Erika Miwa Takahama:** Mas

**Marcelo Rodrigues (Marcelinho):** né? Geralmente a gente travou até no customer. Então aquela tela genérica, ela pode editar até onde rola uma análise já mais complexa ali. Então a gente deixa ele em aberto, por pegando o exemplo de nome telefone, depois daquilo só dentro da tarefa de formalização. E eu acho que vale a gente solta esse cuidado de manter essa esse comportamento.

  
  

### **00:28:10**

  

**Erika Miwa Takahama:** Uhum.

**Luiz Morais:** Vai

**Erika Miwa Takahama:** Mas o o a complexidade de ter essa regra para poder habilitar uma aba e ter a regra para habilitar o botão não seria a mesma?

**Marcelo Rodrigues (Marcelinho):** Mais ou menos,

**Luiz Morais:** О.

**Marcelo Rodrigues (Marcelinho):** porque hoje são componentes separados, né? Hoje tem um componente que aquele componente só é específico da atividade de, por exemplo, pegando de nome, aquela que tá zoadona lá,

**Erika Miwa Takahama:** Mhm.

**Marcelo Rodrigues (Marcelinho):** que é direto na tela que você põe salvar, que tá tudo errado. Aquela ali, aquele componente só aparece na edição da tarefa de formalization análise. Ele não aparece em outro lugar. Então, para mim é cômodo porque se eu colocar ali dentro, eu não vou estar com uma edição aberta. Por isso que eu fui rápido, eu coloquei ali dentro.

**Erika Miwa Takahama:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Masa, mas eu acho que vale a gente já ir paraa solução definitiva, sim, tá? Que é fazer o if. Aí o meu ponto é só que a gente tem que só elaborar esse if na tela ali certinho para ele só

  
  

### **00:29:02**

  

**Luiz Morais:** Eh, Você

**Marcelo Rodrigues (Marcelinho):** permitir se for dentro da análise,

**Erika Miwa Takahama:** Entendi,

**Marcelo Rodrigues (Marcelinho):** né?

**Erika Miwa Takahama:** entendi.

**Marcelo Rodrigues (Marcelinho):** Se ele tá dentro daquela análise de formalização e não na tela geral lá que a gente usou.

**Erika Miwa Takahama:** Uhum. Entendi.

**Luiz Morais:** tem regras diferentes, a renderização muda. Basicamente vai ter um conjunto de regras de dois contextos diferentes.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Luiz Morais:** Aí precisa criar talvez pegar uma refatoraçãozinha. O bom, a vantagem é que as regras ficam centralizadas. mais fácil da Iá inerir, mais fácil até de humano entender. Eh, o complexo, a gente precisa criar um um patterzinho para poder organizar essas regros separado, não misturar regra de formalização, por exemplo, com regra de edição lá no no visualizador da Lápis.

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** Mas acho que já pode aproveitar essa oportunidade para fazer essa refatoração aí. E eu vou pesquisar um padrãozinho que organiza direitinho essas regrinhas aí. Acho que no final de contas fica legal.

**Erika Miwa Takahama:** Beleza, fechado.

**Luiz Morais:** Só mais um ponto.

  
  

### **00:29:56**

  

**Marcelo Rodrigues (Marcelinho):** Porque assim, Ah,

**Luiz Morais:** é que no teu protótipo, Érica, tem uma aba lá de proponente e o garantidor. Aí a gente tá subindo sem essa aba antes porque só tem um. Aí quando o garantidor vier que a gente vai colocar aquelas abaz, viu?

**Erika Miwa Takahama:** Perfeito. Beleza, tranquilo.

**Marcelo Rodrigues (Marcelinho):** só o ponto que ia falar, Érica, que a gente tá tentando assim na qual que é o a minha linha de raciocínio, né? a gente tentar o máximo empurrar paraa edição ficar só no na atividade que precisa, que tem step aberto. Por exemplo, eu tenho uma atividade de formalização. Ah, então no step de formalização, enquanto ele tiver pending, você vai conseguir editar enquanto aquela análise tiver aberta. Encerrei aquela análise, você não consegue mais editar, porque aí fica de uma forma mais controlada pra gente orquestrar.

**Erika Miwa Takahama:** Entendi. E aí no de endereço, por exemplo, seria a da tarefa de comprovante de endereço.

**Marcelo Rodrigues (Marcelinho):** É assim, podem ter variações porque às vezes as necessidades mudam, né?

  
  

### **00:30:58**

  

**Marcelo Rodrigues (Marcelinho):** Eh, mas eu acho que a gente tentar ir por essa linha mesmo. Eh, é porque tem edição no comercial, né, Vini? Aqui.

**Erika Miwa Takahama:** Tem, mas aí acho que ele eh acho, não, certeza eles vão fazer no visualizador de lab.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Isso aí no visualizador de lab que acontece,

**Erika Miwa Takahama:** Угу.

**Marcelo Rodrigues (Marcelinho):** tá vendo que aqui depois a gente teria que abrir análise de formalização e outras coisas? Pra gente evitar tudo esse refluxo completo aqui, a gente, se a gente travar até antes de No Your Customer, não precisa disso. Então, você só pode editar no editor de lapor Customer. Começou no Youror Customer pending lá, já era, não pode mais editar. Aí qualquer outro, porque aí as tarefas paraa frente são todas de formalização, né? E o que tem de comercial já tem um step de comercial também ali,

**Erika Miwa Takahama:** É,

**Marcelo Rodrigues (Marcelinho):** então a gente conseguiria fazer algo mais controlado, né? Ah, você precisa editar em em formalização.

  
  

### **00:31:50**

  

**Marcelo Rodrigues (Marcelinho):** precisa coloca na só vigente naquela atividade de formalização.

**Erika Miwa Takahama:** né?

**Marcelo Rodrigues (Marcelinho):** M.

**Erika Miwa Takahama:** Entendi.

**Vinicius Rodrigues:** É.

**Erika Miwa Takahama:** Faz sentido sim.

**Vinicius Rodrigues:** Eum. Então, no caso endereço vai ter edição na no visualizador de LAP, porque onde comercial pode alterar sem tá na tarefa de atendimento comercial. Eh, vai tá também dentro da tarefa de comercial. Aí se a gente vai obrigar elas a ir lá pro visualizador para poder editar. Acho que não, né? Acho que hoje inclusive já permite a edição.

**Luiz Morais:** Não, ele o a modal fica por cima. A modal vai sempre abrir por cima. Yeah.

**Vinicius Rodrigues:** Não fala é porque tem são duas telas,

**Erika Miwa Takahama:** É.

**Vinicius Rodrigues:** né? Tem um visualizador de lap e lá tem um bloquinho de endereço. Dentro da tarefa de comercial também tem uma abinha de endereço. Essa aba no fim deveria ser a mesma coisa, né? De endereço de residência.

**Luiz Morais:** Mas aí é onde tá consultando. Tem a consulta a edição.

  
  

### **00:32:39**

  

**Luiz Morais:** Aí a normalmente próximo onde tem a consulta tem o botão editar.

**Vinicius Rodrigues:** Não.

**Luiz Morais:** Aí esse botão editar pode ficar em qualquer parte.

**Vinicius Rodrigues:** Sim. Aham.

**Luiz Morais:** Aí quando abre abre a modalzinha do lado por cima da tela.

**Erika Miwa Takahama:** É que é que acho que o Vini que tá falando é porque o comercial tem uma tarefa em

**Luiz Morais:** Hum.

**Erika Miwa Takahama:** específico de É,

**Vinicius Rodrigues:** Atendimento comercial.

**Erika Miwa Takahama:** esqueci. É contato comercial.

**Marcelo Rodrigues (Marcelinho):** Isso. Так.

**Erika Miwa Takahama:** Isso que fica dentro do decisões assistidas,

**Vinicius Rodrigues:** Uhum.

**Erika Miwa Takahama:** né?

**Vinicius Rodrigues:** Isso.

**Erika Miwa Takahama:** Agora, por enquanto,

**Vinicius Rodrigues:** F.

**Luiz Morais:** M.

**Erika Miwa Takahama:** eh, a aba de eh nossa, como que chama mesmo? Acho que era resumo da proposta, seria a mesma que tenha as dados pessoais e poderia ter o botão de editar.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Inclusive esse é um bom ponto,

**Erika Miwa Takahama:** Só que esse é um ponto.

**Marcelo Rodrigues (Marcelinho):** né?

**Erika Miwa Takahama:** Eh, esse é um ponto porque assim, gente, futuramente a gente pensa até em centralizar toda a carteira do comercial para ser tudo dentro do visualizador de LAEP lá com aquela aquele novo esquema.

  
  

### **00:33:28**

  

**Erika Miwa Takahama:** Então, esse decisões estidas, a ideia é morrer. Mas eh eu acho que já vale, né, fazer certinho pro pro comercial.

**Marcelo Rodrigues (Marcelinho):** decisões decididas morrer. Ah,

**Erika Miwa Takahama:** Pro comercial.

**Marcelo Rodrigues (Marcelinho):** comercial, né? Entendi.

**Erika Miwa Takahama:** É.

**Vinicius Rodrigues:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Mas, mas então eu fico em dúvida porque assim, o visualizador de lap é meio complicado porque ele é ele é super genérico, né? Qualquer um mexe, né? É, mas enfim. Dó.

**Erika Miwa Takahama:** Mas é que tem como eh fazer permissão por roll, por por esqueci o nome, por cargo, sei lá.

**Marcelo Rodrigues (Marcelinho):** Uhum. É que eu pensei assim, se não faria sentido essas edições ficarem sempre atreladas a uma atividade e não solta editando o que quer, né? Mas só que aí você perde flexibilidade do comercial, né?

**Vinicius Rodrigues:** É, o o chato é que comercial às vezes vai vai alterar sem ter uma atividade de comercial, né? É porque quando ele carteriza para um transbordo,

  
  

### **00:34:20**

  

**Erika Miwa Takahama:** É.

**Marcelo Rodrigues (Marcelinho):** É, então isso que tá doendo.

**Vinicius Rodrigues:** por exemplo, ele não tem uma tarefa, não tem uma decisão, né? Que acredito que é onde eles fazem as maior parte das alterações, né? que é nesse contato que ele tem com o cliente do do cliente que entrou em contato, que aí não envolve decisão assistida.

**Marcelo Rodrigues (Marcelinho):** Isso. Porque aí a treta é com em que momento eu faço o refluxo, eu tenho que rever todas as análises que precisam ser reabertas, né?

**Vinicius Rodrigues:** P aí, mas aí é mais uma questão de aí é alinhar mesmo, tá? E aí o outro campo, outro outro lugar que tem edição de endereço é na tarefa de análise de endereço, que aí quem faz é formalização. Nesse momento formalização pode editar, tá? Não necessariamente formalização vai poder alterar depois que ele passar lá na etapa de formalização, mas o analista de formalização na tarefa de residência, ele pode editar, porque geralmente ele faz correções ali de só para garantir de que o endereço tá o mesmo do do comprovante.

  
  

### **00:35:22**

  

**Vinicius Rodrigues:** Então tem que lembrar que tem esses três pontos.

**Marcelo Rodrigues (Marcelinho):** Fechou. Acho que é acho que é isso. É porque o comercial ele atua mais com impossoria mesmo. Isso que complica. Mas é, mas depois que fecha a pasta é com formalização. Aí ele tá na mão dele,

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Depois que fecha a pasta. Boa.

**Marcelo Rodrigues (Marcelinho):** Tipo, ele não pode ficar editando a hora que ele quer.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Enquanto depois que avançou,

**Vinicius Rodrigues:** Com certeza. Aham.

**Marcelo Rodrigues (Marcelinho):** aí lá o time de formalização precisa devolver para ele, né? Reabrir alguma coisa para editar.

**Vinicius Rodrigues:** Isso.

**Luiz Morais:** É, ainda tem algumas coisas meio misturadas. Eu acho que poderia deixar o visualizador de lápis só leitura para conferir. E aí dentro das tescas colocaria o que tem que editar. Já fica mais um objetivo ali. Pessoa chega já abre, tem que editar, já faz

**Erika Miwa Takahama:** Olha, essa ideia é o Vai e Volta já faz uns bons meses.

  
  

### **00:36:14**

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** É, mas é porque isso não resolve o ponto que eu comentei, né, que tem atendimento comercial sem tarefa de comercial,

**Marcelo Rodrigues (Marcelinho):** Então, mas não,

**Vinicius Rodrigues:** ele só consegue ver visualizador de láp.

**Marcelo Rodrigues (Marcelinho):** não,

**Luiz Morais:** aí só se criar essa tarefa para ele.

**Marcelo Rodrigues (Marcelinho):** mas tem a tarefa do usuário pendente,

**Luiz Morais:** Ele é tarefa task based mesmo.

**Marcelo Rodrigues (Marcelinho):** não tem.

**Vinicius Rodrigues:** Ah,

**Luiz Morais:** Tudo tesque bas.

**Vinicius Rodrigues:** tá. Вот.

**Marcelo Rodrigues (Marcelinho):** O ponto é que tem as tarefas do usuário pendente. Quando você abre lá no backoffice, o comercial tá vendo as tarefas collect, as tarefas customer pendentes. Se você tiver as edições de dado dentro do de customer, resolveria, por exemplo, ah, residência, comprovando de residência. Ah, o endereço tá errado. Lembra? Se se ele tiver no collecting, se no collecting da tela do comercial lá, no collecting, no backoffice, a tela do backoffice e do collecting, se ela tiver um campo para editar endereço, você poderia muito bem editar o endereço lá, salvar, ele refazer o fluxo e de repente encerrar automaticamente aquela tesc.

  
  

### **00:37:09**

  

**Vinicius Rodrigues:** Boa. Isso aí, isso aí ajuda,

**Luiz Morais:** Eh,

**Vinicius Rodrigues:** mas não, mas ainda não, a gente não permitiria a edição depois que ele foi aprovado. Então, era era um é um ponto ali que a gente onde ele não teria mais edição,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** uma vez que ele foi aprovado na Então,

**Marcelo Rodrigues (Marcelinho):** mas depois que foi aprovado,

**Vinicius Rodrigues:** mas foi esse foi o

**Marcelo Rodrigues (Marcelinho):** esse é o ponto.

**Luiz Morais:** e o para evitar isso aí, o você não personalizar não,

**Marcelo Rodrigues (Marcelinho):** Não,

**Luiz Morais:** já evita.

**Marcelo Rodrigues (Marcelinho):** mas assim, se ele for aprovado, já era. Por que que o comercial vai editar sendo que já foi lá paraa frente?

**Vinicius Rodrigues:** Então, mas é mas você lembra se você lembra que a gente a gente a gente tinha alinhado isso que realmente, pô, não faz não faz sentido, mas a gente queria garantir de que a edição pudesse acontecer em qualquer momento, inclusive a informalização.

**Marcelo Rodrigues (Marcelinho):** Então, mas é diferente. A edição e formalização é na tarefa de formalização.

  
  

### **00:37:48**

  

**Marcelo Rodrigues (Marcelinho):** Aí é só formalização que consegue editar, não é o comercial.

**Vinicius Rodrigues:** Tá. Então, então tá. Então é,

**Marcelo Rodrigues (Marcelinho):** Percebe que são áreas diferentes?

**Vinicius Rodrigues:** é bom ficar claro sim.

**Marcelo Rodrigues (Marcelinho):** É quem altera,

**Vinicius Rodrigues:** Não. Sim.

**Marcelo Rodrigues (Marcelinho):** ele já tá meio, já tá pressuposto que tá validado esse dado porque ele tem autoridade de formalização. É diferente do comercial editando. O comercial editando eu preciso validar. Ele pode ter colocado o endereço só para passar o lead. Aí formalização vai chegar aqui e falar:

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** "Não, pera aí, ó, tenho que validar". Mas se formalização faz esse preenchimento, não precisa da validação de formalização. No máximo eu vou só no custom.

**Vinicius Rodrigues:** Sim, mas aqui, Marcelinho, veja bem, se a gente for restringir pras alterações acontecer só dentro de determinadas steps, você não concorda que a gente tinha que revisitar aquele desenho de ontem, porque ele fica muito mais simples? Porque antes a gente estava imaginando uma edição a qualquer momento,

  
  

### **00:38:32**

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** agora a gente já tá imaginando edição em contextos específicos.

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** É, eu acho que a gente sempre tem que perceber isso, se é possível fazer nos contextos específicos,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** porque aquilo falou, cara, tem que tá dentro de uma atividade. Você não tem uma atividade lá, para que que você tá mexendo, né? Aí eu concordo outro ponto que é consultoria,

**Erika Miwa Takahama:** É que é é isso que eu ia falar,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Sim.

**Erika Miwa Takahama:** é que pro comercial é muito no dia a dia. Às vezes eu, putz, eu conversando com o cliente, o cliente falou, ah, mandei o endereço errado, você muda para mim. Aí ele vai lá e altera o endereço.

**Marcelo Rodrigues (Marcelinho):** É,

**Erika Miwa Takahama:** Eh, isso acontece acho que com bastante frequência. Não sei se o volume, né? Mas acontece.

**Marcelo Rodrigues (Marcelinho):** então, mas é que é se ele já mexeu ali,

**Luiz Morais:** que seja tested,

**Marcelo Rodrigues (Marcelinho):** velho.

  
  

### **00:39:13**

  

**Luiz Morais:** ele tem que criar uma tesque para poder editar o endereço.

**Erika Miwa Takahama:** É,

**Luiz Morais:** Mas aí abre tudo de novo, né, top,

**Erika Miwa Takahama:** se ele puder reabrir um step e aí,

**Luiz Morais:** né?

**Erika Miwa Takahama:** tipo, ah, não, mas

**Marcelo Rodrigues (Marcelinho):** É, faz sentido, tá? É abrir uma step.

**Luiz Morais:** Ele tem que criar o step,

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** aí vira tudo tesque na criação do step você coloca algumas regras. Yeah.

**Erika Miwa Takahama:** qual é esse step? É tipo, é preenchimento de dados isso, né? Então,

**Marcelo Rodrigues (Marcelinho):** é o collecting customer de novo.

**Erika Miwa Takahama:** descansi. Ah, tá.

**Marcelo Rodrigues (Marcelinho):** Só que aí assim, o problema é que ele vai é aí aqui, tá, né? Ele vai é, vamos voltar aqui, ó. A gente tem alguns steps que a gente criou, tá? Ó, que é esse aqui, ó. Caramba, cadê ele? O data, personal data.

**Luiz Morais:** Aí ficaria no tesque base ficaria mais fácil controlar.

  
  

### **00:40:04**

  

**Marcelo Rodrigues (Marcelinho):** Isso a proposta é sempre a gente dk based, porque é como o orquestrador vai funcionar. Cadê ele aqui? Cadê? Aqui, ó. Personal data collecting. Tá vendo, ó? Personal data collecting customer, que inclusive hoje a gente só tem o completed, é esse aqui é o que sinaliza quando você tem uma alteração nos dados pessoais,

**Luiz Morais:** Aí,

**Marcelo Rodrigues (Marcelinho):** você podia muito bem fazer o pending.

**Luiz Morais:** aí ele não editaria de vez, ele clicaria em alguma coisa para poder abrir esse step aí e a partir daí abrir a edição, né? né?

**Marcelo Rodrigues (Marcelinho):** Isso. Ah, eu quero alterar esse dado, editar. Pô, manda pending nesse cara. Quer por que que qual a vantagem de mandar pending aqui? você segura a pasta, o pador fala: "Não, eu não vou mandar para para formalização ainda".

**Luiz Morais:** Controle, né?

**Marcelo Rodrigues (Marcelinho):** É. E tipo, porque assim, uma coisa é com quem tá a atividade hoje. Que que acontece que ela me deu?

  
  

### **00:40:53**

  

**Luiz Morais:** É boa.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** É uma bagunça porque a galera consegue editar enquanto a formalização tá fazendo análise. Isso é um problema.

**Luiz Morais:** Aí fica tudo somente leitura.

**Marcelo Rodrigues (Marcelinho):** Se o comercial tá atendendo o cliente.

**Luiz Morais:** Aí quando ele é de T criar o step e aí o fica mais controlável, né?

**Marcelo Rodrigues (Marcelinho):** Isso, né? E assim, é tipo, a, o comercial tá lá atendendo, certo? Comercial tá atendendo. Como é que é? O comercial e a formalização tá ao mesmo tempo atendendo? Não pode. Ou ou você pega e fala: "Não, ó, manda de volta aí, ô comercial, ô formalização, me manda de volta esse lead aqui, porque tenho problema". Eu acho que a gente precisa só deixar mais claro isso, entendeu? é que na prática o que que vai acontecer, eu acho vai faltar algum dado e comercial só vai perceber que tá errado porque ele também falou desse negócio. Olha, ah, aproveitando, eu mandei o endereço errado, mas por quê?

  
  

### **00:41:45**

  

**Marcelo Rodrigues (Marcelinho):** Ele não foi ainda para formalização, ele tá com comercial por algum outro motivo. Tem alguma outra pendência que ele não conseguiu completar ainda. Então, por sorte, segurou o fluxo e não foi pra formalização.

**Luiz Morais:** E lembra que a gente estava falando ontem sobre o cancelamento e sobre aquelas aqueles desafios para descobrir que momento precisaria, como escutar isso, né? Se a gente deixar se se oador ficar mesmo sempre tesque base e ficar tudo travado naquele ponto ali, naquele step ali. E quando alguém for fazer alguma alteração desse tipo, não puder fazer eh aá a lá cart, não puder fazer na hora que quiser,

**Marcelo Rodrigues (Marcelinho):** Eu

**Luiz Morais:** mas quando for fazer e acionar alguma coisa, um botão, qualquer coisa que reabra, a partir dessa ação, seria o trigatilho para poder fazer cancelamento, reabrir novos steps, fazer, né, esse controle aí e assim podia manter o orquestrador travado naquele ponto. Eh, e a partir dessas outras ações criaria novas tesques.

**Marcelo Rodrigues (Marcelinho):** acho que é isso mesmo.

**Luiz Morais:** Tesque ficaria bem mais chuto, né? aquelas regras,

  
  

### **00:42:52**

  

**Vinicius Rodrigues:** M.

**Luiz Morais:** todas aquelas regras, misturando com regras, sem e o pior de tudo, sem saber se alguma coisa podia acontecer agora, não, agora tá tudo travado. E aí, se acontecer, você vai ter que e eh ele vai ter que acionar de novo o fluxo da organização.

**Vinicius Rodrigues:** Eh,

**Luiz Morais:** Да.

**Vinicius Rodrigues:** de fato, o Tesk based é é bem mais fácil, só que limita a gente de ter de ter edição a qualquer a qualquer momento dentro do dentro da janela de contato, dentro da janela antes de formalização, por exemplo, para endereço. Faz sentido porque endereço você define o endereço e comprova e é aprovado. Renda, por exemplo, já é um pouco diferente. Renda, chega um momento que o eh aparece lá pro cliente, pô, só tem acesso a 30, a 40.000. O cliente vai falar assim: "Ah, mas eu queria mais". O contato comercial fala: "Pô, você não consegue comprovar uma renda maior?" Eh, tipo, porque o pessoal consegue eh às vezes ir incrementando a renda. Aí nesse momento não tem tarefa de edição de renda.

  
  

### **00:43:55**

  

**Vinicius Rodrigues:** e o eh o analista, o comercial vai alterar na hora e isso já deve eh ativar todo o fluxo de refluxo. Então, pra residência funciona CESK base, mas agora tem que ver se para pros outros, né, que é o que o Marcelinho já fez e pra renda e dados profissionais, por exemplo, se isso vai se isso vai suprir essa essa necessidade.

**Luiz Morais:** Mas e se a edição a qualquer momento for uma tesque também? Mas só a edição não vai vir de vez, ó, tô editando. Ela vai vir tipo, ó, abre o step para editar. Ela pode ser a qualquer momento, mas ela teria que ser base. Tem que criar um step para poder editar.

**Vinicius Rodrigues:** Mas é isso,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** isso, isso na prática isso dá na mesma. Não, se você se você eh clica lá só para só para mandar um sinal de que você tá editando, é o mesmo de você editar e isso eh mandar um sinal

**Luiz Morais:** Não, quando você clicar lá em editar, por exemplo, nessa do do endereço aí, no endereço do no dados,

  
  

### **00:44:53**

  

**Vinicius Rodrigues:** Uhum. de renda, por exemplo.

**Luiz Morais:** quando clica em editar, quando clica em editar já seria Ja. o sinal para poder criar aquele step.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Luiz Morais:** Aí cria,

**Marcelo Rodrigues (Marcelinho):** mas é o que a gente já faz hoje também.

**Luiz Morais:** clica em editar, clica em editar.

**Vinicius Rodrigues:** Eh Ja.

**Luiz Morais:** Aí em vez de abrir de vez e deixar ele editar e salvar para poder fazer alguma coisa, na hora que ele clicar em editar, a intenção de editar já começa a processar, processo, processo, processo, já abre o step, já cancela o que tem que cancelar de Vamos cancelar, vamos, vamos mudar o o jogo aqui. E aí abre para ele editar. Poderia colocar algum confirme. Deseja realmente editar alguma coisa assim, né?

**Marcelo Rodrigues (Marcelinho):** É, mas é que na prática a gente já fez isso. Por que que a gente só fez o completed dele? Para não ecuar, porque a pessoa às vezes clica editar, já altera, salva rápido e aí ela dá conflito lá de chegar.

  
  

### **00:45:38**

  

**Marcelo Rodrigues (Marcelinho):** Mas na prática semanticamente é isso que a gente tá fazendo, tá?

**Luiz Morais:** Ah, é,

**Marcelo Rodrigues (Marcelinho):** Essa emissão de step do collecting customer,

**Luiz Morais:** só falta abrir o step para isso,

**Marcelo Rodrigues (Marcelinho):** a gente tá fazendo isso e mas na prática tudo

**Luiz Morais:** né?

**Vinicius Rodrigues:** Ah,

**Luiz Morais:** Só falta abrir mais step para isso.

**Vinicius Rodrigues:** é, é, é, é,

**Marcelo Rodrigues (Marcelinho):** faz.

**Vinicius Rodrigues:** é, é, porque na versão Tesk based, né? Na Tesque base, o orquestrador, você tá indo de etapa em etapa e a gente usa isso como critério de onde deve acontecer a alteração.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** Nessa outra versão é uma edição é é uma edição aleatória em que em que pingo em que pinga o

**Luiz Morais:** coisa que eles são interrompe a outra etapa,

**Vinicius Rodrigues:** sinal no Isso ele recebe intromissão no meio do fluxo.

**Luiz Morais:** né? Aí eles estão ele intromete o fluxo.

**Vinicius Rodrigues:** Aí ele isso,

**Luiz Morais:** Tem uma tesque, ele simplesmente fura a pila. Na verdade,

**Marcelo Rodrigues (Marcelinho):** É,

  
  

### **00:46:14**

  

**Vinicius Rodrigues:** isso,

**Luiz Morais:** ele quebra a fila,

**Marcelo Rodrigues (Marcelinho):** é que o problema é que assim,

**Vinicius Rodrigues:** né?

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** a ideia é a gente limitar em quais momentos ele pode, porque se a gente fala,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** em qualquer momento você pode, eu vou ter que analisar cada trecho da esteira o que que eu vou ter que fazer de refluxo diferente.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Se ele tiver aqui,

**Vinicius Rodrigues:** Uhum.

**Luiz Morais:** Aí a regra muito complexa,

**Marcelo Rodrigues (Marcelinho):** vai ser um jeito.

**Luiz Morais:** esse polencial aí,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Luiz Morais:** essa combinação.

**Marcelo Rodrigues (Marcelinho):** Por isso que a gente tá falando de, ó, vamos fazer em momentos específicos. De fato, acontece isso no processo. Ah, ele tá atendendo aqui. Então essa tarefa aqui, ela não poderia estar aqui no meio e você edita ali dentro dela.

**Luiz Morais:** Mas eu acho, eu acho que se tudo fosse teste, fosse tesque mesmo canone, seria mais fácil,

**Vinicius Rodrigues:** Sim.

**Luiz Morais:** porque eh eh você poderia amarrar essas regras a essa tesque.

  
  

### **00:46:54**

  

**Luiz Morais:** Tem coisa que acontece sem tesques, aí a regra fica voando.

**Marcelo Rodrigues (Marcelinho):** Não, mas hoje não tem hoje não, assim o fato o que acontece hoje no desenho, uma coisa, uma atividade que eu tô esperando a sequência dela. Ó, terma, eu só vou abrir essa de coleta depois que a skip rodou, certo? Então ela é bem marcadinha.

**Luiz Morais:** Mas é adição a qualquer momento. É adição a qualquer momento. Ela não tá amarrada.

**Marcelo Rodrigues (Marcelinho):** Então o problema, ela é feita em tesque, o problema é que ela atravessa o processo.

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** Aí dependendo da onde ela tiver,

**Luiz Morais:** as regras dela não estão não estão presas nela.

**Marcelo Rodrigues (Marcelinho):** ela vai fazer refl. Isso. Mas independente, o sinal já é feito por tesque. Mesmo que você manda um pending e um complete, você vai ter que lidar com refluxo. Então você vai ter que analisar quais tarefas estão abertas, que é aquele todo aquele fluxo de dirt que o Vini explicou. Pera aí.

  
  

### **00:47:43**

  

**Marcelo Rodrigues (Marcelinho):** O que isso aqui, ó, essa alteração de dado nesse momento da esteira, que que ele suja do que eu já validei? Ah, ele invalida esse e esse e essa análise. Então, eu tenho que reprocessar essa essa e essa análise. E aí você tem uma combinação gigantesca, porque como ele é móvel, qualquer momento você pode dar start e finish, entendeu? O problema não é a tesque, não é ter uma tesque para isso. O problema é o momento em que acontece isso.

**Vinicius Rodrigues:** Agora sobre sobre esse número de pontos que a gente tem que avaliar se o dado tá sujo. Ontem a gente passou ali pela eh pela cadeia de endereço e a gente viu que no

**Marcelo Rodrigues (Marcelinho):** Mhm. Угуm.

**Vinicius Rodrigues:** fim a gente vai ter três pontos onde a gente tem tem que avaliar se tá sujo para entender se avança com lead ou se reinicia a cadeia. Teoricamente ficou eh ficou mais complexo, lógico do que o caminho feliz, mas a gente conseguiu chegar em algum lugar.

  
  

### **00:48:37**

  

**Vinicius Rodrigues:** Além de endereço,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Vinicius Rodrigues:** a gente vai ter renda e e outros aqui que a gente vai vai tratar.

**Marcelo Rodrigues (Marcelinho):** sim.

**Vinicius Rodrigues:** A gente conseguiria fazer a mesma coisa, não? E aqui e aquilo é uma solução eh que funciona e que permite adição em qualquer momento, não necessariamente tralado uma tarefa. Vocês acharam muito complexo a ponto de repensar toda a solução e levar para uma abordagem?

**Luiz Morais:** Problema é escalar isso, né?

**Marcelo Rodrigues (Marcelinho):** É exato, porque ó, quanto tempo a gente tá demorando para cada assunto. Esse é o ponto.

**Luiz Morais:** E aí também as eles também ficam ficam um pouco espalhado. Aí começa a criar um o segundo padrão.

**Marcelo Rodrigues (Marcelinho):** Sujeito a bug.

**Vinicius Rodrigues:** É, acho que a a solu é acho que primeiro para pra gente entender qual que é a solução ideal, então a gente tem que entender qual que quais são as premícias. Eu quero edição a qualquer momento ou quero edição dentro do contexto da tarefa. Pô,

**Luiz Morais:** Eh,

**Vinicius Rodrigues:** se for cada um vai gerar um tipo de solução e a a abordagem dentro da tarefa é bem mais simples.

  
  

### **00:49:33**

  

**Luiz Morais:** eh.

**Vinicius Rodrigues:** Aqui no fim das contas eu não chamaria nem de edição, tá? a gente volta para uma orquestração de fluxo comum, porque eu tô eu tô num tô numa etapa,

**Luiz Morais:** Eh,

**Vinicius Rodrigues:** pô, editou, vou para outra. Bem mais simples do que a gente monitorar edições via um sinal

**Luiz Morais:** eh,

**Vinicius Rodrigues:** aleatório.

**Luiz Morais:** essa é a palavra aí, ó. Monitorar edições aleatórias é muito complicado.

**Marcelo Rodrigues (Marcelinho):** Mas isso assim,

**Luiz Morais:** É um quanto tem uma duas, beleza. Mas quando tiver 10,50

**Marcelo Rodrigues (Marcelinho):** isso. Então, o ponto que a gente tá falando é assim, o ideal é a gente fechar, entendeu? Para não ficar essa bagunça. Ah, edita a hora que quer. Tá, mas cara, que momento que você vai olhar?

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** É, é que consultoria é mais complicado porque ele tem esse dinamismo de qualquer momento ele alterar enquanto ele não fechar a

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** pasta, né? Só que depois que fechou a pasta, aí depois já era, né?

  
  

### **00:50:22**

  

**Marcelo Rodrigues (Marcelinho):** Foi pra frente. Se ele editar, que que eu faço com formalização? Eu vou invalidar lá, eu vou encerrar a tarefa de backofice, eu não sei se o pessoal já pegou.

**Luiz Morais:** Tem como combinar com ele momentos eh que ele pode esse pode fazer para você qualquer momento,

**Vinicius Rodrigues:** Угуm.

**Luiz Morais:** três momentos depois da pasta completa, momento a qual momento é complicado.

**Marcelo Rodrigues (Marcelinho):** É o que que a gente fez aqui, ó, em telefone, por isso que aquela solução,

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** a gente permite qualquer momento, até antes de Noar Customer. Depois que começou o Nar Customer, a gente não permite mais editar. E aí o que que acontece? Se você editar, só pode estar dentro de formalização. Então ficou bem mais simples.

**Vinicius Rodrigues:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Formalização. Se ele for fazer o refluxo,

**Luiz Morais:** Ja.

**Marcelo Rodrigues (Marcelinho):** se ele fizer um refluxo para comercial, o comercial não consegue mais editar nem telefone, nem e-mail. O único que consegue editar é dentro de formalização, enquanto ele tá fazendo a validação de telefone, então a gente limitou o fluxo, entendeu?

  
  

### **00:51:18**

  

**Marcelo Rodrigues (Marcelinho):** Pode falar.

**Erika Miwa Takahama:** Eh, só reagindo rapidinho, se pronto, eu acho que é difícil a gente eh limitar antes desse momento que o Marcelinho falou assim, porque não depende do consultor, né? Ah, eu quero mudar agora, ah, eu quero mudar naquela hora. Eh, o cliente que vem e fala tipo: "Ah, não, tá errado, muda aí para mim, você pode fazer isso por mim." Então, é meio é, não tem um momento certo. Eh, mas eu tinha levantado a mão para falar sobre outra coisa que eu tava pensando aqui sobre a questão do da beir step, né? eh reabrir step, na verdade, vou compartilhar a tela rapidão. Eh, porque o que que eu tava pensando hoje no de no na plataforma que o consultor usa dentro do visualizador de LAP, a gente tem uma aba de tarefas para eles, onde eles fazem a consultoria, né? Se a gente tivesse um step de dados pessoais aqui pro solicitante, assim como a gente também tem ali pro pro garantidor, né? Eh, a gente poderia colocar aqui um reabrir a tarefa para que ele conseguisse reabrir o step.

  
  

### **00:52:22**

  

**Marcelo Rodrigues (Marcelinho):** Eu

**Erika Miwa Takahama:** E aí ele não poderia fazer essa autoriação em qualquer outro momento aqui nas outras abas. Ele teria que fazer aqui. Eh, quando ele clicasse em reabrir tarefa, aí sim ele poderia retornar aqui para pros dados do cliente, clicar em editar e aí editar esses campos. Será que dessa forma ajudaria de alguma forma a

**Luiz Morais:** Fica t bas, né? M.

**Erika Miwa Takahama:** É, é,

**Vinicius Rodrigues:** M.

**Erika Miwa Takahama:** é que confesso que na parte técnica eu poie aí um pouco que você estava falando,

**Marcelo Rodrigues (Marcelinho):** acho que

**Erika Miwa Takahama:** mas

**Marcelo Rodrigues (Marcelinho):** é assim, eu acho que diminui a complexidade do front,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** né?

**Erika Miwa Takahama:** tá, mas o Beck ainda tem a mesma mesma complexidade.

**Marcelo Rodrigues (Marcelinho):** É assim, não é um problema, tá? A gente só precisa ver assim, tipo,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** tá OK essa complexidade pra gente lidar com o fluxo de negócio depois, porque assim, não é a questão técnica, é a questão de lidar com diferentes refluxos para ver se a gente não vai ter problema.

  
  

### **00:53:16**

  

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que tudo bem a gente lidar com back aí nessa se é uma necessidade,

**Erika Miwa Takahama:** Entendi.

**Marcelo Rodrigues (Marcelinho):** porque assim, o que que eu tava querendo, se a gente pudesse colocar na tarefa específica seria melhor, mas se realmente não tem jeito, vamos fazer, não tem o que fazer.

**Erika Miwa Takahama:** Entendi. Tá.

**Marcelo Rodrigues (Marcelinho):** Só que vai ficar mais caro porque você tem uma manutenção mais complexa, né? Por exemplo, no pressure test lá, quando a gente faz o teste completo, a gente vai ter que elaborar cenários de invariante e tentando vários pontos diferentes para ver se a gente não pega nenhum bug, até o teste lá ficar mais demorado, mas eu acho que daria. O ideal é fazer isso aí mesmo, tá? de tarefa, porque fica mais controlado, só que fica não fica tão ergonômico, né, ali pro Mas eu acho que ficaria mais clara essa questão aí, né? É, se você tem dados pessoais pendente, ele não pode mandar paraa formalização, ele segura.

**Erika Miwa Takahama:** É.

  
  

### **00:54:05**

  

**Erika Miwa Takahama:** E aí quando fizesse a pasta completa fechada, eh, bloquearia esse todos os outros botões de reabrir, reabrir telefone Eh,

**Marcelo Rodrigues (Marcelinho):** É, é, só que a gente não conversou assim, como que eu roubo o cliente de formalização. Ele tá lá em formalização sendo analisado. Eu vou roubar esse cliente de lá até onde ele pode editar. E se ele entrar em contato aqui com o contrato gerado, eu não consigo cancelar o contrato, entendeu?

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então são esses acordos que a gente precisa ter na esteira, ó. Não fala, sinto muito, cara. Já tá com contrato gerado, não dá mais. Porque hoje a gente não tem gastcelamento de contrato, por exemplo.

**Erika Miwa Takahama:** qual que

**Marcelo Rodrigues (Marcelinho):** Um puxa o outro.

**Vinicius Rodrigues:** Boa. Mas eh eu gostei dessa solução da Érica porque acho que o Marcelinho comentou, né? Facilita muito a vida do fronte porque a gente tira da a regra de posso editar e você leva para para a regra para posso reabrir essa tarefa.

  
  

### **00:54:57**

  

**Vinicius Rodrigues:** Então fica, a gente centraliza onde vai ter toda essa lógica que em que momento eu posso editar.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Vinicius Rodrigues:** Então, por exemplo, dados pessoais, a regra estaria: "Pô, se já tá em Q, se você tá em formalização, você não pode reabrir." E aí a gente usaria também quando a tarefa tá reaberta, a gente usa isso como critério para não deixar o lead avançar pra formalização. Então, facil de fato vai entregar uma facilidade,

**Marcelo Rodrigues (Marcelinho):** Mas,

**Vinicius Rodrigues:** não?

**Luiz Morais:** fica boa porque aquele a qualquer momento fica condicionado, né? E aí também fica tesque, porque aí ao reabrir vai abrir a tesque de novo, não tem mais controle.

**Marcelo Rodrigues (Marcelinho):** mas tanto faz.

**Vinicius Rodrigues:** É isso só do front é do back já não é é porque no

**Marcelo Rodrigues (Marcelinho):** É pro back tanto faz. Да.

**Vinicius Rodrigues:** é porque no fim das contas é um evento chegando no meio do fluxo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** O fluxo tá o fluxo ele é linear, né? né? De certa forma, ele tá indo pra frente.

  
  

### **00:55:45**

  

**Vinicius Rodrigues:** Esse vai ser um sinal que vai chegar no meio do fluxo. A gente vai ter que parar e entender como reagir a ele. Então, dependente se é um sinal depois que a gente atualiza, que é o caminho que a gente tá tomando agora,

**Luiz Morais:** Mas o, mas o hoje a edição ela já vai ao sinal de edição. Nesse caso aí ainda vai verificar se pode editar, né? Não tem essa condicional.

**Vinicius Rodrigues:** não é? Porque hoje a gente já tem a você pode editar, né? Você pode digitar, ficou no formulário de edição.

**Marcelo Rodrigues (Marcelinho):** Eu acho que desculpa,

**Vinicius Rodrigues:** E aqui a gente e aqui é não é que é só é a mesma coisa de vendo de a gente tá

**Luiz Morais:** Ah, não.

**Vinicius Rodrigues:** vendo de forma diferente,

**Luiz Morais:** Ele trava trava.

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Eu só acho que aumenta a complexidade do comercial, porque ele vai ter que ficar caçando em qual tarefa tá esse campo.

**Vinicius Rodrigues:** É isso aí.

**Luiz Morais:** É,

**Vinicius Rodrigues:** É verdade.

  
  

### **00:56:26**

  

**Luiz Morais:** não vai ter que ensinar ele ainda, fica menos intuitivo.

**Marcelo Rodrigues (Marcelinho):** Eu

**Luiz Morais:** Acaba que ele pode se bater em algum lugar que tem que explicar a regra, tem que conhecer isso.

**Marcelo Rodrigues (Marcelinho):** acho mais fácil.

**Luiz Morais:** Deixa ele fazer se puder aceita.

**Marcelo Rodrigues (Marcelinho):** É.

**Luiz Morais:** Não disse que não pode.

**Erika Miwa Takahama:** é que é que hoje essa tela que eu mostrei para vocês é onde o comercial

**Luiz Morais:** M.

**Erika Miwa Takahama:** mais atua. Eh,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Erika Miwa Takahama:** um dos pontos que até eles trouxeram pra gente eh eh era de se a gente conseguisse centralizar

**Marcelo Rodrigues (Marcelinho):** entendi.

**Erika Miwa Takahama:** tudo nessa tela para eles, seria até mais fácil para eles, né? Eh, ele estava pedindo para colocar outras informações do veículo lá em cima e tal.

**Marcelo Rodrigues (Marcelinho):** А

**Vinicius Rodrigues:** M. M.

**Erika Miwa Takahama:** Eh, então eu poderia validar com eles essa solução se fizesse sentido pra gente, sabe? Para ver se faz mesmo para sentido para eles também.

**Luiz Morais:** que não muda nada,

  
  

### **00:57:09**

  

**Erika Miwa Takahama:** Exato.

**Luiz Morais:** né?

**Erika Miwa Takahama:** Tarefador 2.0.

**Marcelo Rodrigues (Marcelinho):** É,

**Erika Miwa Takahama:** Ha.

**Marcelo Rodrigues (Marcelinho):** eu acho que só só dói esse negócio de dados, né? Porque dados pessoais ali, aí você a tarefa de editar, na verdade às vezes é mais granular de acordo com o que que isso impacta no fluxo. Ela pode mudar, depende, porque assim, o que que é complicado, tá? Eh, o refluxo, a a tarefa é quebrada conforme o refluxo, o tipo de refluxo que ela faz. Então, por exemplo, eu ten um dado, dados pessoais, por exemplo, e-mail, telefone. E-mail telefone gera refluxo. Então, se você editar lá ed clica em editar e-mail e telefone, se você editar e-mail ou telefone e salvar, eu vou ter que fazer refluxo de Nor Custom. Então isso aí, esses dois dados estão agrupados juntos numa step por baixo dos planos. Agora nome não, ele é um nome, ele é apesar de ser pessoal, mas o nome não precisa de refluxo de nor customer, então ele não precisa ser editado junto, senão a gente vai abrir refluxo de nor customer à toa.

  
  

### **00:58:09**

  

**Marcelo Rodrigues (Marcelinho):** Então percebe que começa a ficar picado e inclusive pode até gerar problema de a gente não ter essa

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** flexibilidade de qual campo vai em que então me parece ser algo um pouquinho mais técnico aqui assim, tipo do ponto de vista, não exatamente técnico, mas do ponto de vista de negócio. O que que impacta o negócio para grupar nesses steps aí para gerar esses sinais de

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** refluxo?

**Erika Miwa Takahama:** que é complexo. Não sei nem se eu entendi.

**Vinicius Rodrigues:** Complexo. É complexo.

**Marcelo Rodrigues (Marcelinho):** É complexo,

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** é muito pesado.

**Vinicius Rodrigues:** Ó, perceba que a gente a gente já a gente já tem umas três alternativas aqui,

**Luiz Morais:** eu acho que volta aqui o cancelamento ainda é a bala de prata atrás,

**Vinicius Rodrigues:** né?

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** É isso. A a parte do cancelamento acho que assim tá latente da gente ver. É que o ponto é aqui, por exemplo, ó, o nome completo aqui tá até errado, ó.

  
  

### **00:58:56**

  

**Marcelo Rodrigues (Marcelinho):** Ele não precisa de customer, ele precisaria teoricamente só da análise de formalização. Então, o que que na prática tá acontecendo? Tá vendo que são dados pessoais os três, só que só telefone e e-mail emite hoje aquele evento, aquele step aqui, ó. Só quando você edita um dos dois que ele emite aquele step de cadê o personal?

**Vinicius Rodrigues:** Pensa noite.

**Marcelo Rodrigues (Marcelinho):** Sempre per aqui personal data collecting customer.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Se você chegar na tela lá, clicar em e editar, alterar o telefone email e salvar, ele emite esse step aqui, ó, como completed, ó, personal data collecting completed. Então, o orquestrador fica sabendo que isso aqui teve uma alteração. Então, o que que ele faz? Ele só anota lá, opa, teve alteração. Ele marca lá que qualquer análise lá que esteja pra frente esteja suja. Hoje, na prática, que que tá acontecendo? Ele simplesmente deixa quieto quando ele não chega nessa parte de ele não chegou em customer ainda. Para ele tanto faz, ele fica recebendo o sinal, mas ele ignora.

  
  

### **00:59:57**

  

**Marcelo Rodrigues (Marcelinho):** chegou enor. customer, o único sinal que ele vai conseguir é quando tiver lá em formalização. Entrou na atividade de análise de formalização, entrou, ele vai lá e edita. Esse esse step ele é emitido toda vez que você edita essa informação lá dentro. Então, quando ele termina o step, ele faz a verificação. Ele terminou a sequência ali do da análise de formalização aqui, ó. Terminei a formalization, essa aqui, na verdade, né? Forization análise backofice, terminei. Antes de chamar o seos contact, eu vou lá e vejo se tá sujo. Ah, tá sujo. Volta lá para trás, roda de novo no customer, entendeu? É aquele disparo refluxo.

**Erika Miwa Takahama:** Meu Deus, por isso que vocês dividiram então nos grupos para atacar aos poucos.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Erika Miwa Takahama:** É muita regra,

**Marcelo Rodrigues (Marcelinho):** Porque cada um é um,

**Erika Miwa Takahama:** né?

**Marcelo Rodrigues (Marcelinho):** né? Você percebe que o negócio muda. A gente só foi saber quando foi falar com o time lá.

  
  

### **01:00:46**

  

**Erika Miwa Takahama:** Meu Deus.

**Luiz Morais:** Esse

**Marcelo Rodrigues (Marcelinho):** E aí? Mas aí ah, mas o youror customer ele valida essa informação. Então se valida essa informação,

**Erika Miwa Takahama:** É,

**Marcelo Rodrigues (Marcelinho):** você tem que reprocessar.

**Luiz Morais:** é um iceberg que aponta.

**Erika Miwa Takahama:** gente,

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** Nem se compara com que tem.

**Erika Miwa Takahama:** é tipo,

**Marcelo Rodrigues (Marcelinho):** para eles tudo é simples,

**Erika Miwa Takahama:** é só uns campos, né?

**Marcelo Rodrigues (Marcelinho):** né?

**Erika Miwa Takahama:** É só mais informações ali.

**Marcelo Rodrigues (Marcelinho):** É, para eles é tudo é simples, né? Mas quando você começa a cutucar e ver, fala: "Putz, ó, mas tem que reabrir isso se mexer lá".

**Erika Miwa Takahama:** Meu Deus.

**Luiz Morais:** É tipo mudar o CTF de uma pessoa na base do do golpe com a vida toda.

**Marcelo Rodrigues (Marcelinho):** Por isso que eu não tava querendo fazer algo tão amplo. Se a gente puder fechar um pouquinho a cerca ali, a gente diminui a a chance de bug, né? Porque são pontos mais localizados, né?

  
  

### **01:01:27**

  

**Erika Miwa Takahama:** Mas quando você fala desse limitar, você disse, tipo, eh, a janela mesmo,

**Marcelo Rodrigues (Marcelinho):** Eu

**Erika Miwa Takahama:** né, que você tinha falado das ter uma janela certinha da das tarefas, que seria o ideal, mas só que não dá, né, por causa de comercial, ou você fala de tipo limitar os campos que já eh que podem ser editados.

**Marcelo Rodrigues (Marcelinho):** acho que um misto dos dois, porque, por exemplo, eh, lembra que a gente quando chegar lá na frente, se a gente chegar aqui, ó, contract generation, que é tipo gerou o seu contrato, eu não consigo cancelar. Isso nos puxa a necessidade de impedir a edição. Gerou contrato, um abraço. Hoje a gente não consegue editar. Amanhã ou depois, se conseguir editar, beleza, eu posso mandar um sinal. Mas aí eu tenho que implementar um sinal de cancelamento para poder cancelar essa tesca aqui, cancelar o contrato e ele editar o dado de volta. Hoje não tem, então uma coisa puxar outra do ponto de vista de processo para ele não ficar solto.

  
  

### **01:02:26**

  

**Marcelo Rodrigues (Marcelinho):** Senão o que que vai acontecer na prática? a galera edita, o contrato não vai bater porque ele já tá gerado, ele tá com a informação suja gerada do contrato. A informação no contrato tá uma, mas ele editou aqui, entendeu? Isso é pior, eu acho que fica inconsistente. Então,

**Erika Miwa Takahama:** Entendi.

**Marcelo Rodrigues (Marcelinho):** por isso a gente tem que travar. Ó, cara, esse aqui já é o deadline total nosso, controlation automatic ninguém mais edita. Então, a gente tava indo por essa linha.

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** Só que aí, qual que é o problema? a gente ia ter que lidar com essa questão de até fazer refluxo de formalização, porque aí não seria só naor customer. Nor customer formalization analysis. Se ele jogar GRON, ele manda para análise backofice e se esse daqui responder que não, manda para se contact,

**Erika Miwa Takahama:** Meu Deus.

**Marcelo Rodrigues (Marcelinho):** entendeu? Se ele tendenciar, então começa a cadeia inteira a ser impactada.

  
  

### **01:03:12**

  

**Marcelo Rodrigues (Marcelinho):** Então pra gente simplificar, por isso que a gente jogou lá, falou: "Não, vamos entregar logo isso aqui e dá valor a edição em si, que hoje nem pode editar". Então a gente travou que só quando ele tiver aqui, ó, em formalization analis backofice, naquela telinha de formalization analis backofice, ele vai ter os campinhos lá para você editar. E aí é uma coisa mais controlada, por eu não preciso refazer tudo, porque aqui já é a validação de formalização, ele já contempla esses dois, entendeu? formalização já tem o o poder de falar pelos dois,

**Erika Miwa Takahama:** Угу.

**Marcelo Rodrigues (Marcelinho):** pela análise e por aqui. Então, já evita um monte de refluxo aqui, complexidade. É mais por esses aspectos de refluxo, sabe? Não é nem limitação técnica, não. Assim, só aquela questão limitação técnica que a gente tem de não ter implementado ainda o cancelamento aqui, né? Mas percebe que uma coisa puxa na outra, não dá pra gente sair solto editando que nem eles gostam de fazer, porque hoje é um risco que tem no MDO,

  
  

### **01:04:04**

  

**Erika Miwa Takahama:** Mas como é?

**Marcelo Rodrigues (Marcelinho):** né?

**Erika Miwa Takahama:** Então, mas por que que no MDO atual funciona?

**Marcelo Rodrigues (Marcelinho):** funciona aí da divergência e fica lá zoado.

**Erika Miwa Takahama:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** E na verdade eu subi uma alteração lá.

**Erika Miwa Takahama:** Então, não, de verdade.

**Marcelo Rodrigues (Marcelinho):** Eu subi uma alteração lá que quando você tá com contrato gerado, se essa tarefa aqui tá concluída, ele trava tudo. Você não consegue editar nada. Eu mesmo subi porque tava gerando um monte de problema de até de coisa, tava tendo auditoria,

**Erika Miwa Takahama:** Ixe.

**Marcelo Rodrigues (Marcelinho):** eu subi uma trava lá. Então, quando você gerou contrato, se você gerou o contrato no MDO, ninguém altera nada. Eh,

**Erika Miwa Takahama:** Nossa, que cal, gente. Pelo amor de Deus.

**Marcelo Rodrigues (Marcelinho):** entendeu? Então, acho que dá paraa gente fazer essa esses pontos, sim. Ali, eh, por isso que edição de dados soltas é esse caos, porque você começa a ter impactos aqui. Não é que não dá para fazer, tá?

  
  

### **01:04:55**

  

**Marcelo Rodrigues (Marcelinho):** E também não é tão complexo assim quanto parece. Dá pra gente contornar lá. Você precisa estabelecer estruturinha lá, aqueles de dirt lá que nem o Vini trouxe. Aquela técnica ali, eu acho que ajuda muito, porque você marca quais que tão precisam ser refeitas e aí você só chama aquela sequênciazinha que já é padrão, né? E aí ele olha, ah, eu preciso refazer ou não, né? Só os que tiverem sujos vão lá e refazem. Então você não precisa ter duplicação de código para cada coisa. É um código

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** Já, já que nunca teve edição de dados, não dá para nessa entrega limitar um pouco mais para evitar essa lidar com tudo isso. E aí quando der cria o cancelamento. Dá, dá para limitar o que mais aí?

**Marcelo Rodrigues (Marcelinho):** aqui na realidade não tem como. A gente vai ter que ter o cancelamento,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** tá? Pelo menos a tesque de collecting.

  
  

### **01:05:45**

  

**Marcelo Rodrigues (Marcelinho):** Só esse aqui não tem opção. Por qu? Como é que ela funciona? Imagina que eu iniciei aqui a tarefa, ele vai abrir o collecting, certo? que é do edição de é o Residence Proof, não, aqui, ó, Residence Proof Collecting Customer, ó, ele abre essa aqui. Quando ele abrir esse collecting customer, vai ficar pendente para ele fazer upload, certo? Só o que acontece, o comercial vai lá e edita. Se ele edita, eu tenho que cancelar isso aqui porque fala: "Meu, não, pera aí, pera aí, cliente, não sobe não, comprovante, eu primeiro preciso ver se você é isento ou não, entendeu? Então você precisa cancelar esse daqui porque pode ser que aquele skip que roda aqui antes para ver isenção, ó, o analisador de isenção, ele vai rodar com endereço novo, ele vai falar: "Não, ó, é isento". Entendeu? Então, se eu já cancelei aquela antes, esse aqui é isento, ele vai pular direto, ele não vai abrir essa, ele vai direto para cá.

  
  

### **01:06:41**

  

**Marcelo Rodrigues (Marcelinho):** Se eu não cancelar, vai est com essa tarefa suja que era do outro chain que rodou anteriormente, entendeu? Então, obrigatoriamente eu preciso cancelar. É como se eu tivesse cancelando naquela cadeia de processamento de residência. E voltando lá para trás. Mas dá para fazer isso. A gente vai ter que fazer, não tem jeito. Mas beleza.

**Vinicius Rodrigues:** que seria isso aqui.

**Marcelo Rodrigues (Marcelinho):** Acho que Opa, desculpa,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** falei.

**Vinicius Rodrigues:** desculpa só só ia mostrar como é que ficou o desenho de ontem, né? Então, basicamente nessa etapa aqui de coleta, a gente hoje a gente naturalmente, né, a gente faz o weight para esperar o resultado desse step. Só que aí o ponto que a gente conversou ontem é não faz o abre um outro weight também e eh monitorando se tem dado sujo. Se o dado sujo pingar antes da gente receber antes da gente receber a a que a tarefa de coleta foi concluída, pô, a gente reage, a gente vai e reabre.

  
  

### **01:07:35**

  

**Vinicius Rodrigues:** Então, primeiro a gente vem, cancela a step de coleta. e volta o fluxo lá pro início, né, que a análise de extensão, a análise de extensão vai rodar. Se ele for rejeitado, ele volta para cá de novo paraa coleta, mas se ele for aprovado, ele já corta caminho e já vem direto para cá. Então, nesse, então, por exemplo, para endereço, a gente tem três pontos de de avaliar se tá sujo. A gente olha na enquanto tá na coleta, enquanto o documento tá ali dependente de coleta, eh, depois lá no finalzinho antes de ir para que o IC e aqui toda vez que ele faz refluxo para pra cliente, porque no meio do refluxo a gente pode também ter uma edição. Então, para endereço ficou mais simples, né? Eh, agora a gente só não sabe se para pros outros pros outros documentos vai ser vai ser da mesma forma.

**Marcelo Rodrigues (Marcelinho):** Exato. Aí é análise documento documento. Só que aí, por exemplo, se você muda aí, o pior de tudo, né? Você muda um detalhezinho lá dentro, ah, uma política passa a analisar mais uma coisa, pronto, você já vai ter que mudar o fluxo, você vai ter que reanalisar aquela política também.

  
  

### **01:08:46**

  

**Marcelo Rodrigues (Marcelinho):** Mas é isso. Acho que é só só tudo isso aí, uma coisinha que é para ser simples, né? Bom, Mas fechou. Acho que é isso então,

**Luiz Morais:** Eh

**Marcelo Rodrigues (Marcelinho):** né, pessoal? Ó, a cadeira chique do Vini. V com a cadeira chique aí.

**Vinicius Rodrigues:** Tive que trocar o assen dessa cadeira, hein? Tava tava difícil. E aí,

**Marcelo Rodrigues (Marcelinho):** Mas acho que é isso,

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** né,

**Vinicius Rodrigues:** fechou?

**Marcelo Rodrigues (Marcelinho):** pessoal? Todo isso aí. É a solução. Acho que assim, a gente não vai ter muita opção. Acho que é mais ou menos aquilo que a gente já tinha conversado mesmo, né? Não tem como a gente limitar realmente, mas esse ponto que a Erica falou do comercial tá ali falando e o pode editar, a gente só precisa travar que olha, rodou no customer, já era, né?

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** Só que aí isso impacta em refluxo, tá?

  
  

### **01:09:37**

  

**Marcelo Rodrigues (Marcelinho):** Esse é um ponto de atenção só pra gente aqui pensar, porque se a gente trava em Nor Customer, a primeira vez passou, na hora que formalização manda para trás paraciar, se o tá em contato lá com o cliente, e aí como é que fica? Mas aí eu entendo que a gente tem que pendurar naquela step de, lembra que aquele or que a gente conversou, né, Vini?

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Que tem que pendurar nessa daqui, ó. Seios contact backoffice, tá vendo?

**Vinicius Rodrigues:** Uhum. Sim.

**Marcelo Rodrigues (Marcelinho):** Então, enquanto essa tiver pendente,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** sei os contacto a pessoa, a, o comercial vai conseguir editar lá na tela do que inclusive não tem problema a gente trazer, tá? Se for por aquele problema, acho que daria para colocar aquele componente que tem do visualizador de lápis lá dentro, né? Daí é para colocar um menu lá de visualizador de láp lá dentro e vai que vai para ele não ter que navegar pro outro lado. Eh, mas o fato é que o editar tem que estar disponível também com esses seos contact backoffice, senão quando fizer refluxo ele não vai conseguir tratar, né, por causa da regra do customer analis, lembra?

  
  

### **01:10:45**

  

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Então acho que de duas uma, você pode então recapitulando só resumindo no início da esteira até antes de no customer, você pode editar lá vontade. Foi para Noer Customer, quer dizer que ele já entrou na área de formalização,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** então você não pode mais editar livremente.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Que que acontece? Pô, formalização chegou aqui na análise backofice, pendenciou alguma coisa, ele semanticamente tá voltando pro comercial e ele volta como pro comercial através do

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** sales contact backofice. Então já é um step monitorado por a finalização do sal contact backofice ela já vai causar um refluxo para formalização,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** então é controlado, entendeu? Então, por isso que dentro desse step, então lá a gente pode colocar o o editar lá dentro e colocar essa informação lá dentro, tipo colocar o ele pode editar, entendeu? Mas ele precisa ter esse step aberto. Quando ele terminar esse step dele aberto aqui de sales contact, ele vai lá e fala: "Terminei tudo, encerrei com o cliente".

  
  

### **01:11:49**

  

**Marcelo Rodrigues (Marcelinho):** Ah, ele volta para formalização. Então, formalização vai fazer de novo a análise.

**Vinicius Rodrigues:** О. M. Угуm.

**Marcelo Rodrigues (Marcelinho):** E aí o que se você alterou alguma coisa aqui que é esses de person, esses steps aqui que são emitidos aqui, ó, personal data ou residence, por exemplo, se você emitiu esse step aqui dentro, a gente só precisa ver se precisa rodar mais alguma coisa além do que já tá funcionando aqui do formalization análisis. Eu eu não sei se no youror customer precisaria rodar de novo, por exemplo. Eu não sei, mas por exemplo, aí teria que ter esse monitoramento aqui, essa etapa aqui para ele reabrir também no our customer antes de dar o fluxo normal, que já é reabrir formalization e o resto, é aquele loop.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que é isso.

**Luiz Morais:** Marcelinho poderia fazer um um recap eliminando as hipóteses que vão

**Marcelo Rodrigues (Marcelinho):** Uhum. Boa.

**Luiz Morais:** cair,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Luiz Morais:** só para não ter ruído.

**Marcelo Rodrigues (Marcelinho):** Boa. Você você quer

  
  

### **01:12:54**

  

**Luiz Morais:** Como a como vai ficar? Como realmente vai ficar?

**Marcelo Rodrigues (Marcelinho):** Bom, era aquilo que a gente já tinha eh falado antes, né, Vini? Vai ser possível editar até antes de Nor Customer, certo?

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Essa edição vai acontecer lá na tela de visualização de visualizador de láp,

**Luiz Morais:** Dados pessoais já tá assim.

**Marcelo Rodrigues (Marcelinho):** que inclusive isso,

**Luiz Morais:** Vai ser assim também,

**Marcelo Rodrigues (Marcelinho):** o endereço vai ser assim também, certo?

**Vinicius Rodrigues:** Certo.

**Luiz Morais:** ó.

**Marcelo Rodrigues (Marcelinho):** Aí qual que é o ponto? Só até no customer. Por que só até no customer? No customer análisis marca justamente a entrada em formalização. De fato, tudo bem que tem umas tarefas que já rolam antes, tá? Tem umas aqui que já rolam, ó. Tá vendo? Análises, quando você vai subindo, ele já vai validando algumas coisas antes. Mas quando ele começa no aqui, aliás, aqui para trás, tá vendo? que ele já tem análise aqui, já tem um umas coisas automáticas aqui, algumas coisas rodando já de formalização, só que aqui já é a batida final de formalização, que aqui é o pente fino, que vai rodar todas as análises guarda-chuva.

  
  

### **01:14:10**

  

**Marcelo Rodrigues (Marcelinho):** Então, quando ele chegar nessa etapa crítica de formalização, não pode mais editar,

**Luiz Morais:** Eu

**Marcelo Rodrigues (Marcelinho):** porque senão a gente vai perder o controle. Entrou aqui, você só vai conseguir editar se formalização jogar de volta com o credenciamento, porque aqui no consultor não tem mais ação, entendeu? Aí quando chegar na etapa de formalização aqui, ó, chegou aqui ele, se ele formalization análisis backoffice retornar greay zone, aí ele volta e abre sales contacto certo? abrir seus contact backoffice. Aí a nossa tela lá do editor de lap tem que ter o war também que é até no youror customer ou se os contactof pendente por quer dizer que comercial tá atuando. Então aqui a gente cobre o refluxo.

**Vinicius Rodrigues:** Yeah. Mas a gente já cobriria o refluxo agora?

**Marcelo Rodrigues (Marcelinho):** Então, não sei, a gente pode cadenciar,

**Vinicius Rodrigues:** É, é, é,

**Marcelo Rodrigues (Marcelinho):** a gente pode fazer no segundo ponto.

**Vinicius Rodrigues:** dá para cadenciar porque naturalmente a gente viu que se ele já chegou em formalização a primeira vez, é porque ele já foi aprovado em residência.

  
  

### **01:15:11**

  

**Vinicius Rodrigues:** Eh, então assim,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** formalização pouquíssimas vezes vai invalidar aquele endereço.

**Marcelo Rodrigues (Marcelinho):** exato. A gente conversou lá que raramente troca o endereço depois,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** só se for um caso de pô o cliente assistir para trocar. É, acho que é, não sei, é bem corn case, né?

**Marcelo Rodrigues (Marcelinho):** Nesse caso a gente vai descartar como é corner case hoje a gente vai descartar.

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** E aí no segundo momento, é esse é o ponto importante para ele, é da gente, ah, assim, não é, ah, já atendemos tudo de dados pessoais, já atendemos tudo de endereço, não. Acho que vale algumas coisas ficarem de fora, porque isso aqui é 90% dos casos já vai atender desse jeito, sem ter uma edição depois.

**Vinicius Rodrigues:** na prática, a gente pode dizer que o que a gente vai fazer agora atende 90 para cada bloquinho, 99% do que gera Era conversão,

**Marcelo Rodrigues (Marcelinho):** É isso.

**Vinicius Rodrigues:** os outros um pulenta corn case bem aleatório

**Erika Miwa Takahama:** Tá,

  
  

### **01:16:02**

  

**Vinicius Rodrigues:** mesmo.

**Erika Miwa Takahama:** mas ah, a gente mapeou então quais são os esses outros porcentos.

**Vinicius Rodrigues:** Não, não vapeou porque hoje aí não tem nem não sei nem se dá para metrificar, né? Mas, por exemplo, eh, dado esse que a gente comentou, né, que é editar endereço lá em formalização depois que o endereço já foi aprovado. Eh, a, a Thaí disse que isso acontece raramente, é muito difícil de acontecer,

**Erika Miwa Takahama:** Uhum.

**Vinicius Rodrigues:** porque, pô, se você tá com o endereço aprovado, para que que você vai alterar?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Então,

**Erika Miwa Takahama:** Sim.

**Vinicius Rodrigues:** a gente vai chutar aí que é um caso a cada a cada x tempo,

**Erika Miwa Takahama:** Hum. Entendi.

**Vinicius Rodrigues:** sabe? Então,

**Erika Miwa Takahama:** É,

**Vinicius Rodrigues:** talvez não dê nem 1% desse volume de conversão.

**Erika Miwa Takahama:** mas é tudo dessas informações ali, né? do endereço e dados pessoais,

**Vinicius Rodrigues:** Te isso.

**Erika Miwa Takahama:** tá?

**Vinicius Rodrigues:** Qual que era o outro caso,

**Erika Miwa Takahama:** É, eu.

**Vinicius Rodrigues:** Marcelin? que por exemplo a a a Thaís comentou que nunca aconteceu com ela.

  
  

### **01:16:53**

  

**Vinicius Rodrigues:** alterar data de nascimento,

**Marcelo Rodrigues (Marcelinho):** Data de nascimento, não era? Ela falou que uma vez,

**Vinicius Rodrigues:** por exemplo. Ла.

**Erika Miwa Takahama:** Ah,

**Marcelo Rodrigues (Marcelinho):** só aconteceu uma vez com ela de todo o tempo que ela tá aqui e foi tipo dia 25 para dia 24, tipo isso.

**Erika Miwa Takahama:** entendi. Bom, mas tranquilo. Então,

**Marcelo Rodrigues (Marcelinho):** Por isso que a gente jogou para baixo,

**Erika Miwa Takahama:** acho que fo fo foca mais importante mesmo.

**Marcelo Rodrigues (Marcelinho):** por isso que é dados pessoais, a gente jogou aqui para baixo. Mas é o que que vale,

**Erika Miwa Takahama:** Uhum.

**Marcelo Rodrigues (Marcelinho):** tá? Se a gente quiser metrificar, a gente vai ter que criar um novo motivo de descarte e combinar com o pessoal para descartar por esse motivo. E aí acho que vai aparecer na métrica certinho, né?

**Vinicius Rodrigues:** Угу.

**Erika Miwa Takahama:** Entendi. É, eu posso conversar com o pessoal se eles acham que faz sentido ter isso.

**Marcelo Rodrigues (Marcelinho):** para metrificar, né?

  
  

### **01:17:31**

  

**Erika Miwa Takahama:** É.

**Marcelo Rodrigues (Marcelinho):** Boa. Mas a orientação seria essa. Não, editou lá, já era. Já foi. Chegou em aqui.

**Erika Miwa Takahama:** No.

**Marcelo Rodrigues (Marcelinho):** E outra, porque formalization análise, se ele passar batido aqui direto, ele nem vai abrir para backfice, não vai pendenciar, ele vai lá, vai embora, ele vai gerar o contrato já.

**Vinicius Rodrigues:** S

**Marcelo Rodrigues (Marcelinho):** E aí não tem o que a gente fazer, a gente não consegue cancelar, né? É isso, né?

**Vinicius Rodrigues:** p\*\*\*\*.

**Marcelo Rodrigues (Marcelinho):** Fazer coisas automáticas isso é a flecha.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** É a flecha.

**Vinicius Rodrigues:** Mas daí então segue a abordagem que a gente vai adotar é a abordagem que a gente combinou ontem de ter o dis de algo parecido com aquilo, não ser task based, correto? Porque a gente tá entendendo que o Tesk base não tá atendendo ali.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** E e se fosse Tes B, a gente teria que repensar e voltar a falar com o Ronaldo, né? Tipo assim, não volto falar só anunciados que a gente mudou mudou a

  
  

### **01:18:20**

  

**Marcelo Rodrigues (Marcelinho):** Ah, mas no fundo é tested.

**Vinicius Rodrigues:** rota.

**Marcelo Rodrigues (Marcelinho):** para pensar é que o step a gente colocou só o step de completed,

**Vinicius Rodrigues:** Se parar para pensar assim,

**Marcelo Rodrigues (Marcelinho):** mas no fundo é o o open close,

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** entendeu? É que ele acontece muito,

**Vinicius Rodrigues:** hã,

**Marcelo Rodrigues (Marcelinho):** ele pode acontecer muito rápido, então a gente optou por não criar o pending, mas semanticamente seria pending completed,

**Vinicius Rodrigues:** bom ponto. É,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Vinicius Rodrigues:** é bom ponto. Ele vai, ele, por exemplo, na coleta ele a gente vai ter, vai ter uma concorrência ali, né, que é enquanto, enquanto o cliente não coletar ou enquanto o dado não sujar. Pô, sujou, eu volto, completou, mando paraa formalização. Então, no fim,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** de fato,

**Marcelo Rodrigues (Marcelinho):** É como se fosse uma tesqu é como se fosse uma coisa não tem diferença.

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** Apesar da gente só a gente só tá emitindo ali o computer para evitar outros problemas,

  
  

### **01:19:02**

  

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** porque o orquestrador hoje ele não tá comparando dato, não tá fazendo as coisas mais complexas.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então ele recebeu esse sinal, ele pode ficar com um estado inválido, sei lá, de open lá, enfim.

**Vinicius Rodrigues:** Por isso, por isso que a aquela sugestão de separar a chain numa classe específica é legal, porque você define a regra daquela chain e no fim o que a gente tem antes de formalização é uma

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** é um conjunto de chas, né? Cada um com suas regras de como reagir à edição. Eu acho que com isso sim.

**Marcelo Rodrigues (Marcelinho):** E você pode ter o método cancelo cancel.

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Você tem uma chain ativa, por exemplo, a weight chain ativa e você tem um ponto cancel. Ela cancela lá dentro dela que ela tinha.

**Vinicius Rodrigues:** Eh, acho que inclusive eu vou criar uma abstração para representar esse essa chain, sabe? Porque todas as novas chains se baseiam nela e já tem esses métodos prontos. Cara, vai ser, eu acho que eu acho que é escala, tá?

  
  

### **01:19:50**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** Porque a gente não tem a gente não não tem planos de aumentar a complexidade do nosso, do da nossa esteira, né? A gente já coleta os documentos que tem que coletar. Eh, acho que a gente só vai só facilitaria, né? com mais análises automáticas e não e não com mais coleta.

**Luiz Morais:** tá quase completa, né, praticamente.

**Vinicius Rodrigues:** Sim, sim,

**Marcelo Rodrigues (Marcelinho):** E eu acho que vale estar lá no pacote de sherd, porque outro produto pode usar,

**Vinicius Rodrigues:** perfeito,

**Marcelo Rodrigues (Marcelinho):** né? Home pode usar depois.

**Vinicius Rodrigues:** perfeito. Uhum. Boa. Acho que a gente deu um, fez um loop aqui, né? Mas a discussão é boa. É, cara,

**Marcelo Rodrigues (Marcelinho):** É complexo,

**Vinicius Rodrigues:** a se se 30 minutos a gente voltar aqui,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** a gente discute tudo de novo. E masin ficou umas duas.

**Marcelo Rodrigues (Marcelinho):** Esquece um detalhezinho.

**Vinicius Rodrigues:** É, cara, se alguém fala uma coisa, pô, a gente pensa melhor e embarca.

**Marcelo Rodrigues (Marcelinho):** É, é bom para ter a certeza, porque aí você já sabe por e já fala, né?

  
  

### **01:20:33**

  

**Vinicius Rodrigues:** É, estressou bem essa solução.

**Marcelo Rodrigues (Marcelinho):** É plataforma,

**Vinicius Rodrigues:** Negócio a gente fez documentado, né, pro pro time do futuro entender porque que a gente fez veio pelo esse caminho, né?

**Marcelo Rodrigues (Marcelinho):** mas vamos documentar aqui, ó. Tá aqui gravando,

**Luiz Morais:** Acho que vai criar mais uns diagramazinhos lá na na documentação doador.

**Marcelo Rodrigues (Marcelinho):** ó. Isso é importante, tá? A gente gravou aqui, ó. Eu acho que dá para tirar essa gravação daqui para criar um ladoc. Pedir pro Cloud resumir isso, colocar nac.

**Vinicius Rodrigues:** Угу. e e abordagens que foram negadas, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** E por que que a gente não seguiu por elas?

**Marcelo Rodrigues (Marcelinho):** Uhum. Eu vou vou criar aqui,

**Luiz Morais:** 39. Yeah.

**Marcelo Rodrigues (Marcelinho):** vou puxar aqui o esse resumo.

**Vinicius Rodrigues:** Boa. Acho que é isso, hein, pessoal.

**Erika Miwa Takahama:** Só isso.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Então,

**Erika Miwa Takahama:** Pouca coisa.

**Vinicius Rodrigues:** só isso. E aí, Érica, a gente você voltou de férias e creches ainda não entregou, né? Para tu ver como que não,

**Erika Miwa Takahama:** Pois é, eu já tô em choque. Como pode?

**Vinicius Rodrigues:** a gente quis se esperar, pô. Não dá para É Qu que a gente é que é igual prefeitura tem que reunir todo mundo para entregar uma ponte de 2 m.

**Marcelo Rodrigues (Marcelinho):** a gente cuidou direitinho da dessa tarefa. A gente não deixou ninguém encostar. Eric,

**Erika Miwa Takahama:** Nossa,

**Marcelo Rodrigues (Marcelinho):** aí agora pode continuar.

**Erika Miwa Takahama:** que orgulho.

**Luiz Morais:** Так. Yeah.

**Erika Miwa Takahama:** Queria muito participar desse momento assim de lançamento.

**Vinicius Rodrigues:** Ai,

**Erika Miwa Takahama:** Ai,

**Vinicius Rodrigues:** ai.

**Erika Miwa Takahama:** mas vai dar certo.

**Vinicius Rodrigues:** Aí sim.

**Erika Miwa Takahama:** É isso.

**Vinicius Rodrigues:** Valeu, gente.

**Erika Miwa Takahama:** Valeu, pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Vinicius Rodrigues:** Mais tarde.

**Erika Miwa Takahama:** Ciao.

**Marcelo Rodrigues (Marcelinho):** pessoal,

**Erika Miwa Takahama:** Ciao.

**Luiz Morais:** Eu sol.

**Marcelo Rodrigues (Marcelinho):** pelo está.

**Luiz Morais:** M.

**Marcelo Rodrigues (Marcelinho):** Ah.

  
  

### **A transcrição foi encerrada após 01:22:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr