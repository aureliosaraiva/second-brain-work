# **ð Observações**  

 dez. 9, 2026

## **KTLO Platform Data - Checkpoint**

convidado [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com)

Anexos [KTLO Platform Data - Checkpoint](https://calendar.google.com/calendar/event?eid=NTE5NG5iMTl1b2hnMDJyNnJqcGZyNHJoNzEgaWdvci5vbGl2ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?usp=drive_web&tab=t.5dwkuz3ptfiz) 

  
  

### **Resumo**

Revisão de backlog alinhou demandas cruciais com otimizações operacionais e arquiteturais.  
  
**Alinhamento inicial de demandas**  
Rotinas agendadas substituem filas complexas para recuperar chamados perdidos. Verificações prévias evitam custos desnecessários com o uso de inteligência artificial.  
  
**Otimização de processos operacionais**  
Armazenamento de estado utiliza apenas a tabela de auditoria do Postgres no momento. Contagem de prazos considera dias úteis conforme a parametrização de cada squad.  
  
**Arquitetura e monitoramento**  
Benchmark mensal otimiza custos com modelos de inteligência artificial. Operação conta com monitoramento completo e medição lado a lado por squad.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Abertura automática de pull requests** A funcionalidade da plataforma de abrir pull requests automaticamente em outros repositórios ficou pendente de validação e alinhamento com o Felipe.

  

## **Alinhada**

  - **Postergação do armazenamento de estado** O armazenamento estruturado de estado foi postergado para um momento posterior, sendo mantido provisoriamente apenas nos logs de auditoria.
  - **Tratamento de chamados duplicados** A sinalização e o agrupamento de chamados duplicados foram deixados para depois devido ao baixo custo de reprocessamento.
  - **Parametrização de regras de inatividade** Ficou decidido que o módulo de notificação e cancelamento por inatividade será parametrizável para atender às regras específicas de cada squad.
  - **Salvamento de metadados nos cards** A plataforma passará a gravar prioridade, label, responsável, sprint e épico diretamente nos cards para viabilizar os relatórios.
  - **Bloqueio de deploy em produção** Ficou estabelecido o bloqueio de novos namespaces e subidas para produção da plataforma externa até que passem pelas devidas validações técnicas.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin\] Gerar o desenho de arquitetura: mostrando como o projeto e a estrutura da plataforma serão organizados para dar autonomia ao time de data na reunião de alinhamento com o Felipe.
  - \[Gabriel Mocelin\] Estudar a otimização do tempo de deploy: analisando o paralelismo e o uso da nova máquina de CBC com maior poder de processamento para evitar gargalos quando múltiplos times utilizarem a plataforma.
  - \[Gabriel Mocelin\] Realizar benchmarks mensais de modelos: para avaliar opções mais eficientes e baratas para geração de código, validando as descobertas trazidas por Aurelio Saraiva.
  - \[Aurelio Saraiva\] Compartilhar as descobertas sobre custos de modelos: com Gabriel Mocelin para apoiar a validação e os benchmarks de assertividade e eficiência na geração de código.
  - \[Unassigned\] Alinhar o backlog da plataforma com o Felipe: utilizando a matriz comparativa das 87 funcionalidades identificadas para definir o que é crucial para a entrada do time de data e o que será priorizado em um segundo momento.
  - \[Unassigned\] Evoluir a leitura de anexos na plataforma: para suportar imagens e prints além das planilhas, atendendo a uma demanda geral dos times sem necessidade de aprofundamento prévio com o Felipe.
  - \[Unassigned\] Coletar a taxonomia de chamados das squads: junto ao time de data para mapear os tipos de chamados e os campos obrigatórios que cada squad exige na triagem.
  - \[Unassigned\] Incluir a integração com o Databricks no backlog: para ser implementada futuramente pelo próprio time de data ao longo dos próximos meses.
  - \[Unassigned\] Debater a persistência de estado no Jira com o Felipe: para verificar se os agentes do time de data já estão programados para depender desse rastreamento ou se o controle pode permanecer apenas na auditoria inicialmente.

  
  

### **Detalhes**

**Contexto Inicial e Metodologia de Alinhamento de Backlog**: Gabriel Mocelin e Igor Oliveira discutem a análise de uma lista detalhada de demandas apresentada por Gabriel Mocelin no dia anterior. Gabriel Mocelin sintetiza as demandas em grandes linhas para confrontar o que já existe na plataforma versus o que é crucial, com o objetivo de alinhar o backlog junto a Felipe ([00:00:01](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.vnx47h6joxjg)).

-----

**Entrada e Entrega de Chamados**: A recepção de chamados por evento carece de uma rotina para recuperar itens perdidos, motivando a criação de uma rotina agendada cuja base já está pronta. Gabriel Mocelin pontua que esta rotina substitui o puller e a fila, considerados excessivos para o escopo atual ([00:01:24](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.nmd3fno1b35t)).

-----

**Fronteira entre Squads e Otimização de Deploy**: O tempo de deploy entre múltiplos times gera lentidão e incomoda Gabriel Mocelin, embora a questão seja tratada futuramente. Igor Oliveira aponta a disponibilidade de uma nova máquina CBC com maior poder de processamento e paralelismo para mitigar gargalos operacionais ([00:02:25](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.brmprcdltdxw)).

-----

**Verificações Prévias antes do Acionamento de LLM**: Para evitar custos desnecessários com LLM, existem verificações prévias para barrar chamados já fechados ou enviados em canais incorretos. Gabriel Mocelin aponta que falta respeitar o status elegível e o responsável humano, garantindo que cada squad declare seus tipos de chamado ([00:03:25](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.u6pwytp1b4q5)).

-----

**Armazenamento de Estado e Auditoria**: Gabriel Mocelin propõe deixar o estado armazenado apenas na tabela de auditoria do Postgres em um primeiro momento, adiando a integração com o Jira. Durante o debate com Igor Oliveira sobre possíveis desvantagens, Gabriel Mocelin argumenta que a ausência inicial não agrega prejuízos significativos se a informação já consta em outro local ([00:04:24](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.33bcap829a3t)).

-----

**Triagem e Tratamento de Chamados Duplicados**: A triagem roteia chamados para especialistas, mas ainda falta uma taxonomia unificada por squad, exigindo alinhamento de informações ([00:05:22](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.iamhvu9fyj8u)). Gabriel Mocelin e Igor Oliveira concordam que a sinalização e o agrupamento de chamados duplicados podem ser adiados, pois o reprocessamento gera um custo ínfimo ([00:06:17](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.j0g0mzfdxz8g)).

-----

**Leitura de Chamados e Processamento de Anexos**: Atualmente a plataforma lê comentários, mas o time de Long puxou uma tarefa para implementar a leitura de anexos do tipo planilhas via biblioteca trazida para o JFrog. Gabriel Mocelin destaca que a leitura de imagens e prints é uma evolução crucial necessária para todas as squads, indo além das planilhas ([00:07:12](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.rhv0lfxwphf1)).

-----

**Interação com Solicitante e Controle de Inatividade**: O fluxo atual pede informações e marca o chamado como aguardando, mas falta retomar o atendimento quando há resposta do solicitante. Gabriel Mocelin propõe utilizar um cron job executado de hora em hora para varrer chamados em aberto, além de implementar rotinas parametrizadas de notificação e cancelamento por inatividade ([00:08:13](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.w2mpuxz2en78)). Igor Oliveira expressa agradecimento pela implementação do aviso no Slack anunciada anteriormente ([00:09:15](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.7aeg0kaadnsg)).

-----

**Parametrização de Prazos e Dias Úteis**: Gabriel Mocelin aponta divergências sobre o funcionamento de lembretes em dias úteis versus dias corridos, ponderando que a plataforma atual ignora essa distinção ([00:10:06](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.usis81ygnp6e)). Igor Oliveira argumenta que a contagem deve considerar dias úteis devido à ausência de plantão ou escala fora do horário comercial, enquanto Gabriel Mocelin defende a parametrização por squad para acomodar exceções ([00:11:05](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.hau6l3g5cqj6)).

-----

**Registro de Metadados em Cards**: Falta gravar automaticamente nos cards informações como prioridade, label do time, responsável, sprint e épico, insumos necessários para os relatórios apresentados por Paula ([00:13:03](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.ga7rkizar1gh)). Gabriel Mocelin avalia que a implementação não é custosa e deve ser incorporada ao escopo ([00:14:01](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.k6z7urawsrql)).

-----

**Pipelines de Dados e Integração com Redshift, Datadog e Databricks**: A ausência de um pipeline principal nos grafos demanda o uso de Redshift e Datadog, embora ocorram conflitos de acesso com instâncias separadas de AWS como em Core Components ([00:14:01](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.k6z7urawsrql)). Evando recomenda o uso de microsserviços se necessário, sem expor parameter stores diretamente ([00:15:07](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.f7id0omd43zk)). Igor Oliveira confirma que o Databricks já está sendo implementado e deve entrar no backlog do time de dados ([00:16:10](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.5u0m4907xrn)).

-----

**Abertura Automática de PRs por Agentes em TypeScript**: Gabriel Mocelin apresenta um exemplo em que agentes escritos em TypeScript abrem PRs automaticamente para adicionar modelos no light LLM, levantando dúvidas sobre a segurança e governança de permitir alterações de código automatizadas ([00:17:26](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.dbeup6vr0pbf)) ([00:19:25](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.lvs36o3ervtt)). Igor Oliveira pondera que a plataforma deveria delegar essa função ao zelador, enquanto Gabriel Mocelin questiona a granularidade e a revisão humana dessas alterações ([00:19:25](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.lvs36o3ervtt)) ([00:21:26](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.uvwa8s76vqu9)).

-----

**Modelos de IA, Tags de Custo e Benchmarks**: Mantém-se a tag de custo única por agente, enquanto os modelos de IA podem variar conforme a necessidade, utilizando o GPT-6 como padrão ou outras alternativas mais rápidas e baratas ([00:22:25](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.q7lgvjn9of63)). Aurélio relata dificuldades ao utilizar o DeepSeek para código devido a limitações de ADR, e Gabriel Mocelin planeja realizar benchmarks periódicos mensais para otimizar custos ([00:23:28](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.aj01yp34nkgg)).

-----

**Monitoramento Operacional e Comparativo de Features**: A operação já conta com dry run, logs, monitores e SLO em produção, restando realizar uma medição lado a lado por squad ([00:23:28](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.aj01yp34nkgg)). Gabriel Mocelin aponta que de oitenta e sete features mapeadas em comparativo, vinte e cinco já existem na plataforma e quarenta e nove são cruciais ([00:24:29](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.4uqvfp4xletm)).

-----

**Próximos Passos e Desenho de Arquitetura**: Gabriel Mocelin e Igor Oliveira definem como próximos passos a elaboração de um desenho de arquitetura, o alinhamento com Felipe sobre o backlog e a definição de cronogramas ([00:25:28](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.71zo4jrazsj)). Gabriel Mocelin alerta que novas aplicações em ambiente legado sem produção oficial recebem bloqueio de Aurélio até passarem pelos devidos processos de homologação ([00:26:32](https://docs.google.com/document/d/15XOsbmkZwYOrzazrI1bzOshZc_s8qcjsZAziY6R9XvY/edit?ouid=108913238464406425154#heading=h.380jv48xe2hf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=iyZW0M_-GB9xd_R37k62DxIQOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 9, 2026

## **KTLO Platform Data - Checkpoint - Transcrição**

### **00:00:01**

  

**Gabriel Mocelin:** Yep. Entra aí então, Xarofe. Tá, eu tenho. Eu só vou mudar como a imagem porque eu tenho uma colinha aqui de algumas coisas.

**Igor Oliveira:** M.

**Gabriel Mocelin:** Stop mirror. Deixa eu verificar. de segurança. Transcription já tá rodando, né? Per, deixa eu jogar esse cara. Qual que é, qual que é a história para você ter contexto? O Gabriel ontem me mostrou uma lista de demandas bem detalhada. Falei: "Comma, parabéns, mas depois eu vou ler isso 80". Aí a gente falou, Claudinho, dá uma sintetizada em grandes linhas pra gente poder discutir no formato assim, o que temos na plataforma, o que não temos, o que a gente tente que é crucial para entrar dentro, o que a gente tem que apoderecer num segundo momento da depois da entrada. E a gente vai conversar com o Felipe para tentar chegar num num acordo sobre esse backlog usando essa matriz aqui que a gente montou. Exatamente. E aí a ideia aqui passar com você linha linha para ver se tá coerente, se não tá, se você fazer alguma coisa.

  
  

### **00:01:24**

  

**Gabriel Mocelin:** Tá boa. Acho que tem o primeiro ponto aqui que é entrada e entrega, né? Eh, o que que posso dar um zoom aí? Ah, com certeza dá para ler, mas é um pouco mais fácil. Dica, vai ali no no no zoom do Mas. Ah, tudo bem. Ah, calma que agora eu perdi minha cola aqui. Tinha uma porrada de coisaada em relação a isso, tá? Eh, o primeiro ponto acho que é entrada entrega. A gente já a gente recebe o chamado por evento, né? Eh, a qualquer momento. Acho que a única diferença é que falta recuperar o que se perde. Então, aqui viraria uma rotina agendada e a base dessa rotina também já tá eh relativamente pronta. Isso substitui o puller e a fila esquece deles, que isso a princípio não deveria vir paraa plataforma. Pelo menos não agora não faz muito sentido. Acho que é criar um um uma bazuca para matar uma formiga. Não, não faz muito sentido, né? Eh, segundo ponto, eh, fronteira entre squads, um deploy já tem de vários times.

  
  

### **00:02:25**

  

**Gabriel Mocelin:** Eh, e isso é uma coisa que eu tô me incomodando. Tem muito unitário, aplicação e tal, o deploy tá demorando, mas é algo que eu vou estudar lá na frente, é outro papo. Eh, falta ligar o projeto do me ajuda data e separar as três squads. Eh, então a gente já faz tudo, então isso não, a gente a gente puxa isso não vai ficar de fora para tá, mas ô beleza. The boy teve vários times. OK, isso já acontece hoje, né? Uhum. Tá. Eh, a questão do do tempo de deploy, isso aí pode olhar, por exemplo, backfet e falar: "Cara, esse é o Mas a gente tem, eu vou dar a gente dezenas dezenas test. É, eu acho que já tem uns isso. É, a gente consegue aumentar a máquina, a gente tem uma máquina nova de CBC com mais poder de processamento, tá? Se começar a aumentar o começar a engargar o ideal a gente colocar ela também, tá? E a gente aumenta paralismo esos. É, eu já coloquei um card aqui para estudar com a melhor maneira ali para Mas olha o back, tá?

  
  

### **00:03:25**

  

**Gabriel Mocelin:** Pode deixar. Eh, era outro papo, mas é algo que eventualmente é virar um um problema na plataforma, né? Super virada. Eh, boa. Acho que tem a trava antes do modelo, né? Não rodamos chamado fechado, né? repetir uma pergunta e tudo mais. Então isso é uma coisa que eles não não eh antes de rodar os modelos, antes de fazer a chamada pro pro light ll fazer o acionamento da LLM em si, a gente tem uma série de verificações, por exemplo, verificar se o chamado tá fechado, não vou processar uma coisa, vai gerar custo. É, então tem esse tipo, tem algum algumas regrinhas ali que que rodam, ah, se o chamado foi mandado num canal errado, ah, um alguém fez a menção no bote de um chamado de collections no canal de core components, ele não vai processar, não é relativo a esse time. Então tem algumas travinhas ali que isso tá vai funcionar coisa, é evoluções, é uso uso comum já funciona dessa forma. Enfim, eh, falta respeitar o status, eh, e o status elegível e o responsável humano.

  
  

### **00:04:24**

  

**Gabriel Mocelin:** É uma coisa que a gente não tem aqui. Eu isso é eh cada squad declara seus tipos de chamado e a propriedade a propriedade que o que precisa estar preenchido é o coração da triagem deles. Então, basicamente tem algum campo ali que identifica qual que é o caminho que tem que ser tomado. Ele não vai aceitar um ticket que não tá completo. É. É basicamente isso. Eh, acho que tem também aqui que eu anotei que desse ponto que guarda o estado. Eh, e também no Gira fica fica fica para depois isso, esse esse ponto, sabe? Não não é uma coisa que a gente deve puxar nesse nesse momento. Eh, deixar o estado, por exemplo, só por enquanto dentro do post auditoria ali de de qualquer forma. Isso você me falou ontem, eu não consigo entender as consequências disso. Existe algum downside da gente não incorporar isso num primeiro momento? Acho que é só uma coisa que não vai agregar tanto se a gente já tem em outro lugar. Então isso pode ser feito depois, entendeu?

  
  

### **00:05:22**

  

**Gabriel Mocelin:** Acho que é será que os agentes deles já estavam programados para o jeito para ter esse esse esse track? E aí eles vão teria isso? Pode ser, pode ser. Eu acho que esse é um que a gente pode debater depois com com o Felipe que ele vai conhecer um pouco mais no detalhe. Mas mas é factível usar o o factível o outro canal aí, né, que é o coach, professor. Fível. Sim. Não tem leitura. Acesso a leitura. Eh, deixa eu ver. É o ponto de leitura de chamado. Deixa eu puxar mais para baixo aqui. Bom, eh, leitura de chamado. Triagem. Você pulou? Pulei. Verdade. Sim, sim, sim. Eu acho que aqui tem uma questão importante. Eh, aqui vamos lá. Treagem a gente já roteia para os especialistas e escalamos o motivo, né? Falta taxonomia de quad squad. Então isso é uma coisa que a gente vai ter que pegar de qualquer forma a a informação ali com eles, né?

  
  

### **00:06:17**

  

**Gabriel Mocelin:** Tem até um um aspa aqui que eu coloquei e que é efetivamente que cada squad declara os seus tipos de chamados. É a mesma ideia do do anterior, né? O que que ele, qual, qual efetivamente ele, ele deveria atuar? Então, teria uma taxonomia para todo mundo ou cada um vai ter sua armomia. Exatamente. Isso não existe. Parcialmente, parcialmente. Mas é positivo. É, sim, sim, sim. Tem coisas que que de novo, a plataforma deles tem muita coisa que nossa não tem e que de fato vai fazer sentido trazer. Não, não, não é nós contra eles não. Eh, duplicato, sinalização do lado pessoal ficam ficam para depois. Ah, dois tickets iguais, tudo mais. É uma coisa que a gente pode resolver depois, não é crucial nesse momento. Isso aqui eles falaram, né? Tipo, ah, tem dois chamados iguais, a gente agrupa que detalhe é de qualquer forma vai mencionar de novo e ele vai processar de novo e é um custo ínfimil. A gente vai ver qual que é a relevância dele.

  
  

### **00:07:12**

  

**Gabriel Mocelin:** Assim, cara, tá tá vindo um chamado d triuplicando por quê, cara? Eu Tudo bem. OK. O bote de alguém que criou chamado duplicou. Sei lá, ele vai processar duas vezes. Isso é boa. Aí tem leitura do do chamado. Eh, hoje a gente lê lê os comentários, né? Eh, falta o formulário, tem um bug já cadastrado aqui para ele ler. Os anexos é uma coisa que a gente já tem parcialmente, tá implementando parcialmente. Inclusive a gente abriu, isso foi o time de long acabou puxando essa tarefa que é para ler os anexos de de planilhas, sheets. E daí tem a gente abriu um chamado ali para trazer uma biblioteca pro J Frog que que vai resolver esse problema também. Eh, ainda não lê imagem print não. Isso é legal. Imagem de print. Eh, para mim é crucial. Isso aqui é uma coisa que efetivamente não vai ser só deita que vai precisar. Isso que é uma coisa que acontece para todos e é uma evolução natural que a gente já tava prevendo, que anexos para além de planilhas, né?

  
  

### **00:08:13**

  

**Gabriel Mocelin:** O caso de long é só planilhas que eles puxam XL XLS, mas eh prints e e outros tipos de anexo é uma coisa que a gente vai ter que evoluir. Então é uma coisa que não precisa nem a gente se aprofundar muito com o Felipe. A gente vai precisar evoluir a plataforma nesse sentido. Eh, deixa eu puxar aqui. Boa. Conversa com o solicitante, a gente já pede informação. Eh, e marcamos o aguardando. Então isso fica exatamente e o que o que o deles faz, falta retomar quando ele responde. E aqui acho que eles usavam o puller para também retomar isso. Então, qual a solução que propõe no P? Ah, remencionar, remenciona por enquanto funciona, porque ele vai ler os comentários efetivamente. Se ele respondeu, é, então dá para fazer isso agora. O quão custoso é isso, ele varrer todos que é, pode ser, ele pode varrer todos que estão em aberto, que já estão sendo atendidos, ver se tem algum ou que estão aguardando, né? Dá para filtrar de hora em hora e ele executar um cron job ali.

  
  

### **00:09:15**

  

**Gabriel Mocelin:** Não, não é uma coisa, meu Deus, que que problemão para resolver. Eh, tem a questão de cobrar ou cancelar por inatividade. Então também acho que é uma rotina que ele deve deve deve também atribuir ali. Cada um com suas regras aqui, né? que mais quente pode querer cancelar com três dias ou com um mês. Isso. Mas mas é importante que eh esse, por exemplo, esse módulozinho de eh ficar notificando e cancelado seja eh parametrizado em cada em cada um, que não seja cada um implementando a sua o seu código de Hoje tem 24 horas de 24 horas, eu acho, se não me falha a memória, eu implementei. Ele dá um lembrate marcando. E daí eu te agradeço muito por ter colocado no canal, no slack, todos os grupos do Slack, que é muito mais fácil para mencionar. Eu usei já isso no dia que você anunciou, eu já implementei. Então ele já notifica e marca o time que como já tem o grupo no slack, já notifica ali para alguém atender aquilo ali.

  
  

### **00:10:06**

  

**Gabriel Mocelin:** Então isso já tá funcionando. Não é pro canal só eu tô falando do do chamado que não tá sendo dentro do canal pra gente, pro time pros times de engenharia dar atenção, porque às vezes ele mencionou lá, abriu o canal e o bot fez o que deveria fazer e tá lá rejeitaram, aprovaram e ninguém aperta. Tipo, tem diversos casos desse desse que o pessoal ou tá fazendo outras coisas, etc. Não deu atenção. Daí passa a ter a menção também depois de de x horas. E não me falha, eu coloquei 24 horas. Eh, boa. Então, tem essa conversa solicitante e tal. Aqui tem um ponto de de decisão e que que eu acho que que eu deixei anotado aqui. Lembrete de dias úteis lá. Funciona a plataforma dele funciona com dias úteis. a nossa ignora qualquer tipo de coisa nesse sentido. Eu não sei se isso é mega relevante para isso. Eh, Jesus, é o deles é lembrete no segundo dia e se não responder, se o o solicitante não responder, ele cancela automaticamente.

  
  

### **00:11:05**

  

**Gabriel Mocelin:** Não sei se a gente quer ter esse comportamento. Cada um que eu ponto, entendeu? Porque vai ter time que vai ter um de 5 dias, você não pode, né? Não, mas ela não deveria ser só de out, né? Porque assim, porque final semana conta dois dias e assim o SL é cinco dias solteiro, né? Não é dinheiro corrido, é corrido. Hã, corrido, não deveria, porque a gente não tem plantão, a gente não tem, a gente não tem escala para, para, para, para para trabalhar fora do horário. Então, mas se a gente não tem, a gente não pode ser corrido. Por isso que eu acho que tinha que ser parametrizado, porque eventualmente benefícios pode querer ser 24%, por exemplo. Não tem ou assim, eh, hoje a a CR não tem esporte para para não, mas eu digo preparar a gente para esse cenário porque tá sem, mas eu acho que é corner case da Igor, tipo, se precisar a a gente implementa, mas não acho que a gente deveria investir tanto tempo para isso.

  
  

### **00:12:03**

  

**Gabriel Mocelin:** É que se for, por exemplo, 24x7, o 24x7 ele vai ser para incidente, não vai ser para ticket de catóol, sabe? Eu acho que a gente tem separar, sabe? Pop é 24%. E e e e outra, você que é o senhor das métricas, aí as métricas de demora de SLA vai aumentar porque ninguém atendeu no final de semana e daí vai só manchar o negócio. Mas já dá sim, mas dá para melhorar, né, se a gente excluir isso. Então, mas se a gente mas se a gente paramizar, por exemplo, que a a catalhó, ela só atende dentro de eh são dias úteris, né? Eh, as médicas começam a ser comparáveis, né? Agora se cada um começar a trabalhar com mérito é diferente, eh, o time de D não vai atender um chamado no final de semana, assim como o time também petel também não vai atender, sabe? E cobrar também não adianta uma mensagem de cobrança não não sabe eu tenho que mandar mensagem de cobrança na segunda-feira que só voltou eu não vejo problema aí segue desse jeito.

  
  

### **00:13:03**

  

**Gabriel Mocelin:** O meu ponto era só deixar parametrizado para que se um dia mudar a gente poder com Beleza. Pode pode ser o custo para é o mesmo na hora de implementar. É porque evento, sei lá, tá maluquí aí na turma, p\*\*\*, a gente vai trabalhar de segundo a segundo. Mas enfim, é assim, de novo, é um corner case muito específico ali, né? Mas eu concordo muito com a muito difícil que um time só vá fazer isso, sabe? É muito complexo, mano. Sei que tem alguma coisa muito específica. Boa, eh, próximo escrito em card, eh, a gente já comentamos os labels de desfecho e tudo mais, falta gravar, salvar as prioridades, né? Lebra do time, responsável, sprint, épico, esse tipo de coisa já não já não acontece. Eh, também tem uma anotação em relação a isso. Isso é específico deles ou todo mundo usar? Eles têm relatórios em relação a isso. Foi um algo que veio no estudo que a Paula trouxe, tá? Eh, pode ser uma coisa legal para todos.

  
  

### **00:14:01**

  

**Gabriel Mocelin:** Exato. Exato, né? B6. Aqui o a gente grava no card, prioridade, label responsável, print épico. E os relatórios deles dependem disso. Eh, assim, não é custoso implementar, não é algo que que que eu que eu não que eu descartaria assim para pra gente puxar. Eh, fala de pipeline na DEAG, né, que é no nos grafos, é o agente principal deles e a gente não tem. Eh, precisa aqui headshift, que é algo que a gente tá estudando, Data Dog. Eh, aqui data doog a gente já tem bem encaminhado, só ontem a gente bateu no corne case porque tem times, por exemplo, core components, que acessa o datadog de SD e daí não tem como ele puxar o parâmetro store da SCD, mas o pessoal tá falando lá, o Henrique falou, o L falou que eles estão migrando, né, o algumas coisas relacionadas ali, mas é para components. Você tá falando da questão do É agora se deita bate também naquele datadog, eu não faço a menor ideia. Não tem não tem ninguém naquele naquelaquela conta, então não há algo para se preocupar.

  
  

### **00:15:07**

  

**Gabriel Mocelin:** Tá enxugando, a gente tá enxugando isso ali. Eh, provavelmente tem, a gente vai ter cató relacionado a desbolso, relacionado a gravame. Eita e ok, vai ficar por fora por enquanto. Acho que a plataforma seria só o que tá na fecato, não sei qu outro. que é separado. É, não é só outro conta, é outra WS completamente diferente. Eh, existe infra completamente separada. Então assim, eu acho que aqui é pode concentrar aqui por enquanto no catelol de da F de F mais CD time o time de observabilidade. Eu e o Evando recomendou que a gente se precisar assim for imprescindível a gente sobre o micro serviço só para fazer o meio-coampo ali. Eh, entre isso de API ou aí a gente escolhe como a gente quer fazer. Mas não dentro não trazer parâmetro stor de jeito nenhum. Sem chance. Agora tem um pouco aqui que cabeça agora. Então acho que shift não tem discussão porque é o que tem, mas o datab chegou e já tá sendo implementado.

  
  

### **00:16:10**

  

**Gabriel Mocelin:** Então no backlog já tem que entrar data bricks também, né? Isso vai entrar, mas é o time precisa implementar é durante os meses futuro. Mas aí a aí o pró time de data é interessado, vai conectar. Boa. Eh, tem um mapa de de das degs também. Acho que isso é importante efetivamente, né? Qual de alimenta cada tabela? Mais a escala de de plantão, se existir efetivamente, né? Para saber onde olhar e e e quem avisar. Aparentemente eles já têm isso. Então deita tem um plantão, mas isso na plataforma na plataforma. Que mais? Que mais? Que mais? H que eu não entendo assim, eh, quanto tempo estava construindo tudo tudo isso, né? dava producção é car trabalhando no page para é o Thago, aí quando que vai começar a producing aí é agora tá só parcial a posção del é a Paula falou ah mas tá marcando essa HFU não sei o que e daí você puxou um lá não tinha enfim não quero, não vou entrar nesse mérito, né?

  
  

### **00:17:26**

  

**Gabriel Mocelin:** Acho que finalizando aqui o o fal de pipeline é do agente escrito em TPScript. Isso algo que a gente já previa e já é algo passado. Só deixei uma uma pequena anotação em relação a isso. Ah, e eu acho que desse item é isto. Deixa eu passar a questão tá pro ponto fic depois. assim, não conheço. E e e há um assunto que, de novo, eu vou trazer aqui agora pro pro Aurélio, a gente trouxe ontem para ti. Eu ou eu foco em evoluir a plataforma para ajudar eles ou eu foco em trazer as métricas. E daí eles t, é, eles têm que fazer um winner sece aqui para puxar essas coisas, cerza? Porque sozinho eu não não vou não vai rolar. Isso. Essa da coluna B não é só sua, não. Não tem algumas coisas que sim, mas a grande maioria é relativo a eles. Você tem contexto desse arco, não sei do que se trata. É um problema deixar uma segunda segunda. Não dá para deixar uma segunda pelo menos que é isso.

  
  

### **00:18:25**

  

**Gabriel Mocelin:** Mas flow é a plataforma que faz o as inestões. Uhum. Mas eh assim eh não, mas daqui assim, cara, tá em producção, cara. Você não tá em produção, público, o que que eles vão, tipo, e esse que é o ponto, tá? Confira uma plataforma pão durante seis meses perfeita para colocar em propção de uma vez só. É, tá aí. Tá bom. Se eles quiserem puxar para momento não tá em produção. É ou eles estão usando o ambiente légê com dados de produção, sabe? Também é mais loucura. Não. E tudo bem. Tá na coluna. Querem adiantar? Adianta, né? É, é isso. É isso. Aí o o Felipe vai ter talvez os argumentos dele ali depois, né? Eh, ponto 9 e especialistas de e a plataforma a gente já tem skill, escrito, aprovação, isso faz tudo que ele não faz hoje. Falta abrir prs em outros repositórios, ler o light llck. É uma coisa, pera aí, repete.

  
  

### **00:19:25**

  

**Gabriel Mocelin:** Abr, então, aparentemente a aplicação deles abr em outros tripositórios. Eh, e é uma coisa que o nosso não faz e não tinha intenção de fazer. É, cara, não, isso tá fora do do prequo, tá? Por quê? Hã, precisa entender melhor o que que o que abrir RQ, sabe? Eh, tem um zelador para isso. Tem um zelador, eu sei. Mas assim, o que o que que o que que eu tô alterando nesse assim, uma configuração é eh eu tô implementando feature, eu tô corrigindo feature e você começa a ter o com outras coisas, sabe? Então esse por enquanto a gente deveria tá por fora, sabe? Porque eu acho que aqui é uma grande diferença mesmo do que eles desenharem. Ao que ao que eu entendi, eu tenho zeroidade técnica, mas alguns chamados deles requerem escrita, eh requerem alterações de código mesmo. E aí a plataforma deles, a a central diferença que eu tinha percebido era essa, ela fazia essa função também. Uhum. Eu sinceramente eu não tenho como opinar tecnicamente, né?

  
  

### **00:20:26**

  

**Gabriel Mocelin:** Mas me parece que se é um cató deles deveria ser alguma coisa pra gente pensar em como implementar. Não, não. Eu também acho. Só que eu acho que a gente tem plataforma específicas para isso, sabe? É tipo a plataforma aqui, cara, eh vai começar a fazer eh vou vou fazer o quê? Vou vou vou colonar uma vou colonar um projeto num cluster. É isso aí. É, eu acho, eu achei um exemplo compartilhar do Hub para poder e acho que essa discussão boa pra gente ter. Eu achei um Então assim, eu acho esse a gente precisa conversar. Eu vou puxar o clip da Eu achei um exemplo, tá? Eh, eu abri o chamado antes para adicionar o modelo do o para na para aqui do do light ll para adicionar a disponibilidade e ele abriu automaticamente esse PR aqui. Atelió Din que que ele faz? Ele adiciona os modelos. Isso foi um PR automático, foi um bote que fez potencialmente veio dessa aplicação, tá? É, esse é um exemplo.

  
  

### **00:21:26**

  

**Gabriel Mocelin:** de mais mais modelos aí assim porque não não é que aqui não é para mim aqui efetivamente é mais exemplo também porque eh esse é o simples porque assim cara esse é por que que eu automático eu abro o pack e sério o modelo e não vai nem conversar sabe sei lá não entendi é assim eu abri e eu acho que ele dá um OK lá deve ter uma revisão humana para abrir o chamado, deve ter uma revisão humana para ele puxar e abrir esse pé. Agora, como isso funciona na prática e qual a profundidade, granularidade desses pés que abre isso aqui? Eu não faço a menor ideia, assim, não, não tenho nem ideia. Esse foi só um exemplo que eu peguei ontem, por acaso, porque eu tava olhando para isso. De qualquer forma, me parece que ainda devia consegue delegar pro pro zelador, que ia ter um ponto para fazer isso. É, isso pode ser legal, né? A gente tá aqui jogar no zelador e o zelador fazer delega o legal. Sim, eu acho que é benéfico totalmente.

  
  

### **00:22:25**

  

**Gabriel Mocelin:** Ah, beleza. Eh, ponto, tá acabando, tá modelo 11 e custo. Eh, hoje é um modelo para todos com tag de custo por a gente, né, que é aquela questão da K única. Eu acho que isso é batido já. aqui é única e tem que perder eh falta um aceite do lado deles porque o Felipe criou algumas ADRs lá, eu revisei também e tá em aberto até hoje, mas ele já ajustou e parece que tá tudo certo. Só isso não, eu falei com ele, mas as as tá OK, só falta dar um OK lá e beleza. Mas assim, a única continua, mas o modelo por por agente vai sempre da mesma tempo. Isso. Exato. Que é aquilo que a gente debateu ontem. Isso daí cada gente pode ter o seu próprio modelo. Isso. O defult hoje seis o GPT se luna se precisar nessa alteração no assertividade aí esse modelinho. Tudo bem. Ele foi muito mais rápido, muito mais barato assim sem eu falei que os cursos que você estão divulgando é diferente.

  
  

### **00:23:28**

  

**Gabriel Mocelin:** Ô Aurélio e traz para cá essas suas descobertas porque acho que o Gabriel vai ter um trabalho assim interessante de ficar validando essas questões dos modelos aí. É, vou ter que fazer benchmark a cada tanto tempo assim para entender se tem algum que já tá mais eficiente, mais barato, assim, a gente vai reduzindo o custo, dá para colocar uma tarefa uma vez por mês para fazer isso. Não é mega custos. É que eu tô fazendo via pr código, né? Uhum. Então assim, tem outros modelos talvez mais barato que esse aí, mas não funcionava muito para código, né? Por exemplo, deepsic, cara. C tá bem barato, mas eu não consegui usar porque tinha problema para pra COD. É, vamos tava uma limitação da BR. Boa. Ponto 12 de operação. A gente já tem dry run, logs, monitores, SLO em produção. Então falta uma medição lado a lado para virar squad por squad. Eh, assim, aqui tem questão do Python e tudo mais, e eles têm alguns monitores extras, mas não é nada que que a gente precise se se preocupar, tá?

  
  

### **00:24:29**

  

**Gabriel Mocelin:** Eh, eu fiz uma anotação, acho que mediram a nossa plataforma contra deles ali e a diferença, tempo, eficiência e tudo mais, mas não deve não deve ser uma coisa dele não tá em conção, não sei, aparentemente tá rodou agora ali, abriu o PR, isso é um mistério, enfim. Eh, e o que que tem só nossa, acho que só para fechar, né? Aprovação no slack, eh, verificação depois de escrita, base de conhecimento por time, produção, eh, produção de verdade. A dele só roda, é, até tem aqui, a dele só tá rodando de fato em stage. Eh, e assim, isso já é um argumento. Uma automação à parte. Exato. De tem uma outra tabela ali do lado que tem ele. Eu pedi para ir no Fable Max Plus aí e comparar lado a lado todas as features. De 87 coisas que ele identificou, 25 a gente já tem. 49 são mais cruciais assim e algumas dá para deixar para depois. Eh, muita coisa já tá sendo atendida e daí é alinhar com eles backlog quem puxa.

  
  

### **00:25:28**

  

**Gabriel Mocelin:** OK. Para mim, esse é o próximo passo. Dúvida. Com isso aqui, vocês acreditam que a gente tem uma discussão com data já eh afunilando para uma para uma montagem de cronograma ou faltaria faltaria insumo para para discutir? Não, eu acho que é isso. Eh, eu acho que assim, uma coisa que eu acho que vai pedir é alguma algum desenho de arquitetura, como é que vai organizar o projeto e arquitetura disso aí, tá? a gente deve entrar no porto porque se a gente vai entregar a autonomia para ele, a gente precisa ter o mínimo de de estrutura para poder entender a a dinâmica do projeto. Você tem posso gerar qualquer coisa, não é gerar. É porque eu já gerei alguns, só que vai mudando muito. Daí deram te levar hoje, acho importante. Pode deixar na sequência que eu já puxo isso. Boa. Acho que é isso de maneira geral. que acho que vai chegar também na reunião ali com ele, que é um play tão timeo, parece que eles estão com a PR aberta para subir algumas coisas nessa plataforma.

  
  

### **00:26:32**

  

**Gabriel Mocelin:** Eh, e aí a minha visão, tá? Eu queria ouvir a opinião de vocês. Se isso aqui vai demorar um mês, sei lá, dois meses, não sei quanto tempo vai demorar, mas vai, não vai ser dois dias, depende da capacity. Sim. E então eu não vejo problema em eles seguirem rodando nesse meio tempo paralelo se eles não evoluírem mais. E aí eles agora com o negócio no ar, já que tá pronto, eles vão trabalhar aqui e deixam o tr rodando lá para aprender, para evoluir a gente fazendo s de bola. Okay. Tá o deles, mas não tem produção, então. Mas parece que tem uma P empacada para ir pra produção. Eu não entendi bem, tá? Não, eu liberar porque vai passar por mim para poder ver a produção. É, então não vou liberar, não vou liberar o novo namespace para subir uma aplicação novação. Não, tudo bem. técnica de vocês. Se o patrão decidiu aí, tá tudo certo. Mas isso vai chegar a hora que colocar a hora que colocar isso opção, eh, isso vai perder vai perder prioridade e eles não vão avançar. O pedido da PRR vai tomar um negado do Aurélio na hora que agora porque é possível colocar em produção, mas é a hora que eu colocar o profissão. Ah, cara, acabou as discussões aí. Não, perfeito. Então aí você se prepara que vai ter esse argumento também. Pode deixar ponto para vocês ir pensando. Eh, cara, eu tem coisa não confluindo

  
  

### **A transcrição foi encerrada após 00:28:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr