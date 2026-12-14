# **ð Observações**  

 ago. 10, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com.br) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MTBUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?usp=drive_web&tab=t.ujhl0u413tki) 

  
  

### **Resumo**

O encontro abordou melhorias operacionais, ajustes na liderança, desafios em métricas e o monitoramento de dados.  
  
**Atualizações operacionais e sistemas**  
O fluxo de refluxo foi habilitado enquanto a equipe tratou erros no serviço de precificação e corrigiu falhas em rotas da estrutura central.  
  
**Mudanças estratégicas e liderança**  
A liderança reestruturou times e definiu que o papel de Sniper deve priorizar a investigação de problemas técnicos sobre o desenvolvimento de funcionalidades planejadas.  
  
**Melhorias em métricas analíticas**  
Ficou decidido que campos booleanos indicarão processos de refluxo para aprimorar a comunicação, apesar dos desafios persistentes na replicação de dados entre sistemas.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Preparar Reunião: Preparar e mapear pontos técnicos para a reunião das 15 horas.
  - \[Marcelo Rodrigues (Marcelinho)\] Finalizar Testes: Finalizar os testes baseados em comportamento para o orquestrador até o final desta semana.
  - \[Mateus Alcova\] Revisar Código: Revisar o código da funcionalidade de refluxo antes da ativação.
  - \[Mateus Alcova\] Consultar Pricing: Acompanhar o chamado aberto com a equipe de Pricing sobre o erro de simulação de taxa de juros.
  - \[Ronaldo Dias\] Analisar Chaves Pix: Realizar uma consulta nos dados para identificar a distribuição das chaves Pix utilizadas pelos clientes.
  - \[Renan Santos\] Investigar Notas: Investigar se o problema na ausência de notas nas tarefas comerciais é um bug ou erro de preenchimento do usuário.
  - \[Tatiana Nogueira\] Avaliar Histórico: Avaliar e definir o formato ideal para a visualização do histórico de etapas no sistema.
  - \[Andre Da Silva Cardoso\] Alinhar com Nai: Realizar uma reunião com Nai onara para alinhamento sobre a gestão e funcionamento das tarefas.
  - \[Tatiana Nogueira\] Agendar reuniao Sniper: Organizar a reuniao semanal do grupo Sniper com a participacao de Renan, Ronaldo e um representante de design. Verificar a disponibilidade de horarios para nao conflitar com outras reunioes.
  - \[Renan Santos\] Contatar Yasmin: Entrar em contato com Yasmin para discutir o teste de comunicacao de refluxo e alinhar os proximos passos.
  - \[Renan Santos\] Atualizar User Tracker: Finalizar e descrever a historia referente ao rastreador de usuario para incluir o campo de refluxo nos eventos.
  - \[Erika Miwa Takahama\] Verificar pendencias: Cobrar a equipe de Rodrigo sobre a verificacao de outros motivos de pendencia e recusa para adicao ao campo de selecao.
  - \[Ronaldo Dias\] Ajustar dados Redshift: Solicitar ao Cloud que realize o ajuste no controle dos dados para garantir que a informacao de refluxo seja processada corretamente no sistema.
  - \[Vinicius Rodrigues\] Implementar campo: Implementar campo de reflow no evento e realizar sua propagacao para os sistemas de frontend.
  - \[Ronaldo Dias\] Simplificar analise: Conversar com o Ze visando a simplificacao da analise de dados bancarios e tipos de chaves Pix.
  - \[Ronaldo Dias\] Sugerir guardrails: Propor a implementacao de guardrails adicionais para o time de beneficios durante a reuniao diaria de contratos.
  - \[Vinicius Rodrigues\] Verificar data: Auxiliar Mateus Alcova na validacao da data de referencia utilizada nos processos de precificacao.
  - \[Mateus Alcova\] Investigar bug: Finalizar a investigacao sobre o erro de formalizacao identificado no canal de rollout.

  
  

### **Detalhes**

  - **Autopreenchimento e Busca por CPF**: Gustavo Bertolino confirmou que a funcionalidade de autopreenchimento e busca por CPF já foi mesclada e está em produção. O time agendou uma reunião para as 15:00 a fim de definir os escopos técnicos do projeto "ditar proposta" e alinhar os próximos passos baseados nas discussões de sexta-feira.
  - **Ajustes no Pressure Test**: Marcelo Rodrigues (Marcelinho) explicou que está simplificando a abordagem do \*pressure test\*, abandonando a técnica \*behavior driven\* devido à complexidade da parametrização exigida pelo teste do adversário, focando agora na finalização do relatório, que já contribuiu para a correção de um bug em produção ([00:01:13](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.z92n3o92vxfw)).
  - **Conclusão de Tarefas de Hub e Redirecionamento**: Mariana Munari Sampaio finalizou as tarefas de redirecionamento para oferta e eventos, e iniciou a correção de uma rota duplicada na \*hub\*, que se mostrou relacionada aos alertas recebidos via Datadog ([00:02:28](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.4jv3lta5ni8g)).
  - **Status da Hub Refluxos e Simulação**: Mateus Alcova reportou que o fluxo de refluxo está pronto para ser habilitado, com uma validação residual no BFF sendo revisada. O time investigou um erro 500 na simulação, que impedia o carregamento da tela de oferta, e abriu chamados para o time de \*Pricing\* para tratar falhas no cálculo de taxas ([00:03:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.2agye4g9t43e)).
  - **Análise de Métricas de Proposta**: Ronaldo Dias apresentou dados mostrando um aumento na taxa de escolha de propostas, que subiu de uma média histórica de 22-25% para patamares entre 30% e 37.7% nos últimos dias ([00:05:01](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.a5ypxsqbzp9i)). O time discutiu se essa melhora é reflexo de mudanças no mercado ou sazonalidade, com Renato Filippelli pontuando a necessidade de coletar métricas integradas para entender o impacto real das ações tomadas ([00:06:32](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.u5czciq6tz09)).
  - **Habilitação da Hub de Refluxos**: O time concordou em habilitar a \*flag\* da \*hub\* de refluxos, com Mateus Alcova destacando a necessidade de alertar os consultores sobre a gestão de decisões assistidas, garantindo que o histórico de documentos recusados seja preservado e visível quando um cliente refizer o processo ([00:08:09](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.kv9h93dn4e7)).
  - **Estruturação do Histórico e Notas**: Renan Santos sugeriu a alteração da visualização do histórico de "consolidado" para "histórico real" disponível na LAP para fornecer mais contexto aos usuários ([00:12:56](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.nhciw63e3wh3)). Houve também uma discussão sobre a importância de tornar as notas obrigatórias em certas tarefas, para evitar que formalizações cheguem ao comercial sem informações essenciais, prejudicando a comunicação entre times ([00:11:04](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.857dbbl7kxw7)) ([00:14:32](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.5bu4hq35qrss)).
  - **Proposta de Validação Automática de Pix**: Ronaldo Dias propôs a automatização da validação da chave Pix via CPF para reduzir o abandono de 29% observado no funil ([00:16:39](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.frnpsuammjig)). O time discutiu a viabilidade técnica e a necessidade de verificar se a estratégia não conflita com políticas de risco e regras de negócio pré-existentes, concordando em investigar os dados antes de prosseguir com a implementação ([00:19:35](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.h69jhu9zw965)) ([00:21:11](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.g91tqttm6cgg)).
  - **Mudanças na Liderança e Estrutura dos Times**: Ronaldo Dias comunicou a movimentação de profissionais na liderança, com a transição de Thiago para uma posição de \*staff\* e a transferência de André Da Silva Cardoso para novos temas, enquanto o time de CJT passará a integrar a estrutura tática sob a gestão de Renan Santos ([00:23:45](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.ty36oj3uyjbi)) ([00:28:08](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.cjwroqydpwy3)). Os participantes discutiram a importância dessa troca de contextos para o desenvolvimento técnico e a agilidade da empresa ([00:26:17](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.2ult00d8m5un)).
  - **Definição e Foco do Papel de Sniper**: Renato Filippelli reforçou que o papel de \*Sniper\* deve focar na investigação de problemas e identificação de melhorias no ambiente, em vez de se dedicar a tarefas de desenvolvimento planejadas ([00:30:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.6vypiwbtjv8q)). Ronaldo Dias e o grupo alinharam que o foco principal é a detecção de \*gaps\* e resolução de débitos técnicos relevantes ([00:32:10](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.baycjbttzovi)).
  - **Criação de Agenda para o Sniper**: Tatiana Nogueira sugeriu estabelecer uma reunião fixa, possivelmente às sextas-feiras, com design e liderança para organizar o \*backlog\* e os aprendizados do \*Sniper\*, garantindo uma gestão eficaz do tempo investido na investigação ([00:34:14](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.wrggz66splt4)).
  - **Desafios com Dados e Ferramentas de Observabilidade**: O time discutiu a dificuldade de obter métricas claras sobre a experiência do usuário devido a limitações de custo e implementação nas ferramentas atuais (Mixpanel, Redshift e Datadog) ([00:36:12](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.y0oqclwhq72j)) ([00:37:56](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.o7nx1o4oezjz)). Marcelo Rodrigues (Marcelinho) e outros participantes destacaram a necessidade de enriquecer os dados enviados para conseguir cruzar métricas de front-end com o comportamento de negócio, planejando retomar o diálogo com o time de dados para estruturar essa visibilidade ([00:40:50](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.s314c17rny0r)).
  - **Validação do Fluxo de Formalização**: Erika Miwa Takahama confirmou que o fluxo de formalização e as permissões de visualização de débitos pelo comercial foram validados após a apresentação de um vídeo explicativo para as áreas envolvidas, com o time concordando em seguir com os próximos passos operacionais ([00:43:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.zc9fr8l05oup)).
  - **Monitoramento e Implementação de Logs**: O grupo confirmou a necessidade de garantir que o campo \*reference source\* esteja sendo propagado nos eventos para permitir a identificação de refluxos ([00:49:08](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.8htil01lqfvh)) ([00:54:11](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.ijuup2x54nzi)). O time planeja validar a inclusão desse campo nos logs e no \*dashboard\* de acompanhamento para melhorar a capacidade de investigação de bugs e monitoramento da esteira ([00:51:01](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.qm9tqqb9eesl)) ([00:52:47](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.n0hh0g7m20d2)).
  - **Replicação de dados no S3 e Glue**: A equipe discutiu problemas relacionados à replicação de dados no S3 e Glue, onde campos específicos não estão sendo replicados conforme o esperado nos esquemas de eventos. Ronaldo Dias mencionou que, embora o S3 exista, a réplica automática pode estar falhando devido a um mapeamento incorreto ou erros na estrutura do espectro. Ficou acordado que pode haver uma estruturação inadequada na configuração atual e a equipe investigará a possibilidade de ajustar esse controle ([00:57:51](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.gtb37xv7gggr)).
  - **Medição de refluxo de processos**: O grupo debateu como identificar fluxos de trabalho que retornam, conhecidos como refluxo, utilizando o identificador de motivo (\*Reason ID\*) ([00:59:05](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.f12gddximudy)). Mateus Alcova questionou a necessidade de realizar o \*parse\* de arquivos JSON, sugerindo que verificar a presença de termos específicos em \*strings\* poderia ser suficiente e mais eficiente. Houve consenso de que a identificação indireta através da fonte de referência e a verificação de \*strings\* seriam abordagens viáveis para medir o volume de refluxo ([01:00:44](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.3orcxxfgrvs6)).
  - **Lógica de descarte versus refluxo**: Houve uma discussão sobre se a presença de um \*Reason ID\* indica necessariamente um refluxo ou se pode tratar-se de um descarte de tarefa ([01:00:44](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.3orcxxfgrvs6)). Renan Santos esclareceu que, ao descartar uma tarefa, o orquestrador não cria uma nova tarefa de cliente (\*Customer Task\*), portanto, a existência de uma tarefa de cliente com \*Reason ID\* confirma um caso de refluxo. Ficou estabelecido que o \*Reason ID\* é utilizado tanto por processos de \*backoffice\* quanto por fluxos de análise, sendo necessário filtrar por cliente para evitar confusões na interpretação dos dados ([01:01:25](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.r5zdhy2153ae)).
  - **Filtros para análise de fluxos**: A equipe concordou sobre a necessidade de aplicar filtros específicos por cliente ao analisar os \*Reason IDs\* para distinguir corretamente os cenários de refluxo ([01:02:17](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.yqefsp2dxmal)). Renan Santos argumentou que essa filtragem não prejudica a visualização dos dados, pois o objetivo principal é rastrear tarefas de cliente que geram novas instâncias após um retorno ([01:03:07](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.bwg9dvw4mcqh)). A discussão confirmou que, embora o \*backoffice\* também utilize essa estrutura, o foco na tarefa do cliente permite uma identificação clara do fluxo automático de resolução ([01:03:55](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.v4gricpi6b3t)).
  - **Fonte de dados para Analytics**: Vinicius Rodrigues sugeriu que, para fins analíticos, seria mais seguro utilizar a base de dados de análise (\*Análises\*) diretamente como fonte da verdade, visto que contém informações completas sobre todos os estados (\*refluxo, descartado, cliente\*) ([01:05:44](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.h1d2g3qi1kwg)). Marcelo Rodrigues (Marcelinho) ressaltou que a falta de replicação para \*Analytics\* é um desafio, mas concordou que amarrar a estrutura de eventos ao banco de dados principal causa dificuldades de manutenção e limita a capacidade de refatoração ([01:06:39](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.1l7hmt1v9lv)).
  - **Alertas de erros e monitoramento**: A equipe discutiu o aumento de alertas de erro relacionados a SKS e a necessidade de monitorar a fila de mensagens não processadas (\*Dead Letter Queue\* - DLQ). Renato Filippelli esclareceu que, atualmente, não há erros pendentes na DLQ, indicando que problemas anteriores de latência foram resolvidos, mas ressaltou a importância de o time do \*Sniper\* continuar monitorando para evitar recorrências ([01:08:28](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.qj0oqb5ewvou)). Adicionalmente, Mariana está atuando na resolução de problemas de rotas duplicadas, o que deve mitigar novos alertas ([01:09:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.pm19j7hd604u)).
  - **Erros no serviço de precificação**: Vinicius Rodrigues comentou sobre o tratamento de erros HTTP 500 no serviço de precificação (\*pricing\*) quando não são encontradas condições para o cliente, mencionando que códigos de erro 400 seriam mais apropriados ([01:09:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.pm19j7hd604u)). Houve um debate sobre a consistência entre \*proposal plan\* e \*proposal choice\* e como o sistema deve filtrar propostas válidas. Ficou esclarecido que, se nenhuma oferta for encontrada, o sistema deve retornar um estado de rejeição (\*rejected\*) em vez de gerar um erro inesperado ([01:11:37](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.kuc6dsxh8he3)).
  - **Data de referência na precificação**: A equipe analisou se a data de referência utilizada na precificação está correta, especificamente se o cálculo utiliza a data de criação da LAP (Processo de Aplicação) ([01:13:07](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.f33ocv2wwy4k)). Foi confirmado que a data de criação da LAP é a referência utilizada, o que garante estabilidade, já que esse valor é congelado (\*freeze\*) no momento da criação ([01:14:12](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.fhquqptn8nv)). Vinicius Rodrigues se comprometeu a auxiliar Mateus Alcova na verificação dos dados enviados para garantir que não haja inconsistências nas consultas ([01:14:57](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.62h4gc9q0mtb)).
  - **Riscos de reprocessamento e perfis de crédito**: Marcelo Rodrigues (Marcelinho) levantou a preocupação de que a reexecução da análise de crédito pode alterar o perfil de risco do cliente, caso novas políticas sejam aplicadas incorretamente de forma retroativa ([01:15:41](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.gnd41ljrl9n)). Foi discutido que, se o time de negócio alterar políticas sem configurar a precificação retroativa, resultados anteriores podem ser impactados negativamente ([01:17:02](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.39g9jav0xjy3)). A equipe reconheceu que é essencial garantir que o identificador externo e o perfil de risco permaneçam íntegros durante o ciclo de vida do \*lead\* ([01:18:08](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.tslcza68237y)).
  - **Visibilidade e estratégia de debug**: Marcelo Rodrigues (Marcelinho) enfatizou a dificuldade em depurar processos devido à falta de visibilidade nas políticas de precificação e aos efeitos colaterais de reprocessamentos ([01:19:43](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.qs9om06s274l)). A proposta estratégica é consolidar as informações diretamente na LAP, o que permitiria um histórico claro e facilitaria o rastreamento de eventos sem depender de múltiplos sistemas de consulta ([01:20:46](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.1g88fez8i27t)).
  - **Implementação de campo para refluxo**: Renan Santos confirmou a atualização da tarefa para incluir um campo booleano que indique se um processo é um refluxo, visando melhorar a comunicação com o cliente ([01:20:46](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.1g88fez8i27t)). A equipe decidiu que esse campo é suficiente para o momento e que o próximo passo envolve refinar a implementação com a equipe responsável, com Vinicius Rodrigues assumindo a tarefa de conduzir esse alinhamento ([01:21:53](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.ap23xh5wbhvh)).
  - **Dados de PIX e monitoramento**: Ronaldo Dias notou a ausência de mapeamento para dados bancários, especificamente sobre PIX, no esquema de eventos atual ([01:22:48](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.o9ar6d72oph7)). Vinicius Rodrigues e Gustavo Bertolino confirmaram que a informação ainda não está sendo replicada, e a equipe decidiu avaliar se é necessário incluir esses dados ou se métodos alternativos de análise podem ser utilizados para entender a concentração do uso de tipos de conta em transações PIX ([01:23:53](https://docs.google.com/document/d/1xT0Oxih7xEY0Xld6sl7bsScDT5wTl8N-8M6LeJS1NNU/edit?ouid=108913238464406425154#heading=h.l8r5l3ienzw6)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=m6sMacfyLpiZXVYRKa-hDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Vinicius Rodrigues:** enquanto isso posso apanhar alguém ou puxar outro débito aqui. Beleza, G.

**Gustavo Bertolino:** Boa. Eh, autobús autopreenchimento e busca lá por CPF já tá mergeada, tá em PROD. Avisei o pessoal lá no canal de rollout, também no canal de release, eh, paraa operação já passar a utilizar. Aí eu agora eu tô focado na no estudo técnico ali, né, do ditar proposta. a gente teve alguns, a gente levantou algumas questões na daily de sexta, então, eh, a gente vai até puxar uma reunião também hoje, né, por conta das indefinições ali do que que vai entrar junto, do que que não vai entrar, pra gente separar os escopos. E aí, enquanto isso, eu vou mapeando alguns pontos ali, eh, que já dá para adiantar e até que o Marcelinho, Vini, eh, compartilha na sexta ali algumas visões. Então, eu já vou pelo menos tentar deixar mapeado, estruturado e desenhado ali para pra gente chegar na na discussão ali das três, um pouco com um pouquinho mais de insumos ali e bater o martelo em alguns caminhos ali.

**Tatiana Nogueira:** a reunião das 15.

**Marcelo Rodrigues (Marcelinho):** É,

  
  

### **00:01:13**

  

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** é a Igas, a gente teve só ali uma conversa hoje também de manhã e aí eh, a gente vai conseguir cadenciar um pouquinho essa questão da edição ali, a gente pode conversar

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** melhor.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Boa. Fechou, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Bom, eh,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** eu já nem lembro o que que foi feito lá na sexta. Já teve alguma coisa que eu fiz aí na sexta aí já tá dando. Eh, mas aí eu voltei pro pressure test ali para simplificar. Eh, assim, a abordagem inicial, behavior driven não dá para ser do jeito que eu pensava, porque a gente tem o teste lá do adversário, que não casa bem com aquela abordagem beha driven, então tem que ter uma parametrização mais complexa para não ficar duplicado, né? Então tem que ser uma paralização mais complexa de modelo. Eh, mas eu tô vendo isso, pelo menos o relatório C behavior driven. Aí, só dando contexto, Tati, a ideia é a gente ter uma visão eh do que que que a gente tá testando do orquestrador, do ponto de vista de negócio, quais cenários a gente testou no orquestrador, porque isso é extremamente técnico e não tava vindo essa visão mais clara, tá?

  
  

### **00:02:28**

  

**Marcelo Rodrigues (Marcelinho):** e já pegou com isso daí já pegou um bug em produção e a gente já corrigiu. Então ele já se mostrou que tem valor,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** né? Apesar de não ter o impacto direto no negócio por nossa sorte, porque tem o a etapa de contratos, mas que segurando ali a onda, mas mesmo assim é ruim esse tipo de bug. E é isso. Então eu tô vendo ali, a ideia é essa semana a gente finalizar, tá? O prazo lá tinha passado até essa sexta.

**Ronaldo Dias:** Yeah.

**Mariana Munari Sampaio:** Bom dia. Na sexta eu finalizei as tarefas que estavam comigo de redirecionamento para oferta e a de eventos. Já subi todas estão finalizadas. E aí eu criei essa tarefa que tá em desenvolvimento, que tá tendo uma rota duplicada na parte da hub. Eh, acho que ela tá vinculada com esses alertas do data doog que tá chegando no canal. E aí eu puxei ela para corrigir também para já deixar mais OK a parte da hub.

**Mateus Alcova:** Ah, fala aí, pessoal. Bom dia. Eh, bom, sobre a o refluxo, eu acho que a gente subiu na sexta, né?

  
  

### **00:03:48**

  

**Mateus Alcova:** Eh, e estamos aptos a habilitar. Eh, só que aí aquela outra tarefinha ali é só um guarda que é uma validação que acabou faltando. Aí eu deixei o cloud trabalhando na sexta mesmo. Ele já até girou o código aqui. Eu só vou revisar rapidinho. Não tomou meu tempo não, mas é mais por segurança mesmo de de ser a análise do do cliente mesmo, sabe? A LAP dele mesmo. Eh, faltou ter essa essa parte no BFF. E aí eu fiquei mais de de sniper, né, um pouquinho. Eh, e aí eu peguei esse o erro 500, né, que tá dando na simulação. Eh, eu debuguei com o MCP do do DataD, tá? Com Clou. E foi muito legal. Eu ganhei muito contexto ali. Eh, e abri chamado para Pricing também. Eh, o que o da o que o Cloud notou é que ele pegou três lápis de exemplo, eh, no dia no o cliente ele viu a tela, os três clientes, eles viram a tela de oferta em um específico dia e no próximo dia, eh, ao entrar na tela de oferta já não tinha mais oferta para ele, dava o erro de interest rate.

  
  

### **00:05:01**

  

**Mateus Alcova:** Aí eu trouxe isso pro Marcelinho também no na que a gente tem na sexta, ele até deu umas ideias também. eh sobre a data de referência que a gente tá passando, né? Enfim, eu montei todo um um corpo ali, Marquivo Serra, eh, Marcelinho também no chamado até o Vini também, porque ele conversa lá com o pessoal de Price. Eh, e é isso, tô aguardando para ver o que eles respondem lá também. Eu vou ir atrás da dessa data de referência que a gente tá passando também. M.

**Ronaldo Dias:** Opa. Aqui não necessariamente é pro pro mate, tá? Pode ser pro time como todo. A gente subiu alguma melhoria na simulação, galera, a mais aqui, porque sexta-feira foi muito bom de escolha de proposta, no sábado foi incrível. Opa, travei. Voltou. Domingo baixou um pouquinho e hoje tá muito bom também,

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** assim, tipo, a gente vinha historicamente numa faixa de uns 20, pouquinho, 22, 25%, até trazendo números para vocês aqui,

**Marcelo Rodrigues (Marcelinho):** Eu eu acho que teve BOP lá.

**Ronaldo Dias:** ó, não sei, ó, a gente vinha de 22, 23%, aí na sexta-feira foi 30, no sábado foi 37.7 7 aí, opa, no domingo já foi 22.2, que já veio mais ou menos na média do que a gente via mesmo.

  
  

### **00:06:32**

  

**Ronaldo Dias:** E hoje, putz, bem parcial, tá? Aqui é, são dados de 9:15 da manhã, tá? Então tem pouco volume, mas tá 31%. Então assim, tá melhor.

**Gustavo Bertolino:** tá falando que teve um aumento,

**Ronaldo Dias:** Não todos os dias,

**Gustavo Bertolino:** teve

**Ronaldo Dias:** mas tá bem melhor do que a gente vinha. Tipo, antes tava bem recorrente ser 22, 23%, alguma coisa assim. Depois da subida da taxa do Renan. Brincando.

**Renan Santos:** Demorou pro cliente se acostumar com a minha taxa nova aí, mas agora se

**Ronaldo Dias:** Exato. Aí, ó, agora já cai no rápido.

**Renan Santos:** acostuma.

**Ronaldo Dias:** Se não tem explicação, acho que é só boa notícia, tá?

**Marcelo Rodrigues (Marcelinho):** Será que foi o mercado que aumentou a taxa?

**Ronaldo Dias:** Mas não sei se a gente reduziu taxa também,

**Marcelo Rodrigues (Marcelinho):** Eles estão vindo pra gente? M.

**Renan Santos:** Ah,

**Ronaldo Dias:** tá? Pode ser isso,

**Renan Santos:** tem teve redução da taxa Selicana ainda.

**Ronaldo Dias:** tá? Não sei como é em pring.

**Renan Santos:** Talvez seja reflexo,

**Andre Da Silva Cardoso:** Mas 0.25 é quase,

  
  

### **00:07:17**

  

**Renan Santos:** mas acho que ah,

**Andre Da Silva Cardoso:** é só para dizer que teve,

**Renan Santos:** mas a galera a galera comemora.

**Andre Da Silva Cardoso:** né, cara?

**Ronaldo Dias:** É,

**Renan Santos:** A galera comemora só porque baixou.

**Andre Da Silva Cardoso:** M.

**Mateus Alcova:** Cara,

**Renan Santos:** Mas não deve ser isso não.

**Mateus Alcova:** é verdade mesmo. M.

**Renan Santos:** Muito em cima,

**Ronaldo Dias:** então

**Renan Santos:** muito em cima ali para para ser reflexo disso.

**Gustavo Bertolino:** É, tem que pegar a sazonalidade da semana.

**Ronaldo Dias:** é,

**Gustavo Bertolino:** Às vezes é por conta da semana mesmo.

**Ronaldo Dias:** pode ser, pode ser. Vamos acompanhar melhor ali. Mas tava bem recorrente esse, esse patamar. Se for boa notícia, depois entendemos o que pode ser, tá?

**Tatiana Nogueira:** Bom, o meu é outro assunto.

**Renato Filippelli:** Posso só reagir do Ronaldo? Então a gente não consegue medir isso hoje, tá Ronaldo? Então a gente não tem visão de entrada e saída. Então talvez a gente precise focar ali em coletar métricas desde o da entrada até onde a gente passa as plataformas para ter uma visão se de fato tá fazendo alguma alteração,

**Gustavo Bertolino:** Вот

**Renato Filippelli:** tá fazendo sentido.

  
  

### **00:08:09**

  

**Renato Filippelli:** Cada um olha a sua ponta, né, e não tá conectado. É o que eu quero dizer assim,

**Ronaldo Dias:** É,

**Renato Filippelli:** talvez a gente não fez nada, mas os times fizeram. a gente não sabe o que eles fizeram e talvez eles não saibam que eles ajudaram a gente ou se eles vão atrapalhar a gente e

**Ronaldo Dias:** exato.

**Gustavo Bertolino:** так.

**Renato Filippelli:** algum ajuste que eles fizeram. Então, acho que é um pouco

**Ronaldo Dias:** Mas po mudante preço,

**Renato Filippelli:** mais,

**Ronaldo Dias:** potente mudança enfim risk, tem muita coisa no meio do caminho, né?

**Renato Filippelli:** mas acho importante se é necessária pra gente ter essa métrica. Acho que a gente precisa priorizar e discutir isso, sim. Tá. M.

**Ronaldo Dias:** Boa.

**Tatiana Nogueira:** Eu ia só perguntar da Hub Refluxos que eu entendi que tá pronta. Eh, só tem esse pontinho. Eh, depois só mandar no homeeles, então tá

**Mateus Alcova:** Eh,

**Tatiana Nogueira:** redondo.

**Mateus Alcova:** eu acho que a flag tá desligada em produção, né, Vini? É, precisa ligar daí a flag. A gente no,

  
  

### **00:08:57**

  

**Tatiana Nogueira:** Tá.

**Mateus Alcova:** eu até mandei no canal Qual na sexta,

**Tatiana Nogueira:** M.

**Mateus Alcova:** Tati? Quais quais seriam os próximos passos?

**Tatiana Nogueira:** Uhum.

**Mateus Alcova:** Assim, eh,

**Tatiana Nogueira:** Uhum.

**Mateus Alcova:** se já podemos ligar ou se tem alguma

**Tatiana Nogueira:** Eu acho que pode ligar,

**Mateus Alcova:** dependência,

**Tatiana Nogueira:** né? Tô tentando pensar que se tem algum ponto.

**Mateus Alcova:** tá?

**Tatiana Nogueira:** Acho que pode,

**Mateus Alcova:** Tem um ponto só que precisa alertar os os consultores que

**Tatiana Nogueira:** né?

**Mateus Alcova:** ahã na parte ali de decisões assistidas, o Vini que pegou isso, tá? Eh,

**Tatiana Nogueira:** Uhum.

**Mateus Alcova:** basicamente como o caso o cliente ele resolva o refluxo, ele mesmo,

**Vinicius Rodrigues:** M.

**Mateus Alcova:** eh, no decisões assistidas vai abrir o vai abrir uma nova decisão assistida, né? E aí nessa nova, quando um consultor entrar, vai ter o documento da antiga, entendeu, T? que ele que foi recusado.

**Tatiana Nogueira:** Uhum.

**Mateus Alcova:** Ah,

**Tatiana Nogueira:** Tá,

**Mateus Alcova:** é só nesse detalhe mesmo que a gente precisa.

  
  

### **00:09:46**

  

**Tatiana Nogueira:** entendi.

**Mateus Alcova:** É isso mesmo.

**Renan Santos:** Eh, sobre a dúvida ali, acho que não tem não tem nada mesmo que segure a gente para subir, tá? Eh, não precisa, a gente até conversou semana passada, eu ali, não precisa treinar o pessoal porque não envolve tanto eles. Eles só tem que saber que vai ter um fluxo,

**Tatiana Nogueira:** Comunicar. Yeah.

**Renan Santos:** é um comunicado ali que vai ter um fluxo adicional, eles vão pendenciar, vai pro cliente, eles não vão saber que foi pro cliente. Eles só vão descobrir isso quando surgir uma tesque nova. Eh, e o o problema que a gente tem hoje, que tá começando a ficar maior agora, é que a gente só tem uma tarefa genérica dessa etapa de de análise de se bem que aqui a gente tá falando dos outros lá, né? A gente tá falando do final. Nesse caso não é genérico porque vai ser tipo iniciei por vistoria, cliente refaz, eu vou criar uma tarefa nova de vistoria. Então eles vão, só que eles não têm uma identificação muito clara de que essa segunda tarefa é uma segunda tarefa, de que eh passou pelo cliente ou não. Não tem de forma clara, tá? Eles conseguem saber pelas notas que foi iniciado uma vez, eles conseguem saber pelo histórico que o cliente eh concluiu de novo, só que o histórico não não ajuda muito.

  
  

### **00:11:04**

  

**Renan Santos:** Então é é as notas que tem que funcionar bem ali, tá? Eh, eu falo isso porque a gente tá com algum problema das notas lá eh na tarefa final, tá? uma tarefa de formalização, porque tá tá chegando pro comercial sem a nota. E eu e eu tô achando que não é bug, eu tô achando que é usuário, tá? Mas o usuário é um só e ele falou para nós que ele não tá, que ele colocou a nota, então a gente tem que confirmar ali. É só ter esse cuidado com essas notas. Tem sempre que ter nota, talvez tornar obrigatório. E a gente não queria lá atrás, tá? A gente queria deixar opcional para ele poder editar, mas talvez tem que deixar obrigatório ter nota pra gente não ter esses probleminhas, tá? No no futuro. Não sei se é hoje, tá? Mas acho que a gente deixou opcional, preenche sozinho, mas a pessoa pode apagar, talvez deixar alguma coisa mais fixa ali, porque é o que a gente tem de opção, tá, de comunicação entre tarefas, entre times. E não é necessariamente mesma pessoa que pega a segunda tarefa, pode cair para outra. Yeah. Então tem que tá bem, tem que tá claro nas notas ali, tá?

  
  

### **00:12:00**

  

**Renan Santos:** Ou a gente no futuro começar a especificar bem. Eu tô falando isso até porque a Raquel já deu uma cobrada também lá por causa de quê? Que ela acha que tem que tá claro e quer não deveria deitar, mas é uma coisa pra gente conversar as duas daí no refim ali, tá?

**Tatiana Nogueira:** Perdi meu mouse, gente, foi mal. Eh, é, acho que é só importante, tipo, eles terem visibilidade, que é um refluxo. Daí eu só não ficou claro para mim se eles vão ter visibilidade disso, se não pra gente pingar a Érica

**Renan Santos:** Não, de forma clara,

**Tatiana Nogueira:** aqui.

**Ronaldo Dias:** Só pela linha do tempo,

**Renan Santos:** a gente não tem é só pela linha do tempo ou pelas notas.

**Ronaldo Dias:** né? Pela linha do tempo, não, desculpa.

**Gustavo Bertolino:** อ

**Ronaldo Dias:** Ou notas,

**Renan Santos:** É, a linha do tempo até ajuda.

**Tatiana Nogueira:** OK.

**Ronaldo Dias:** né?

**Tatiana Nogueira:** Assim.

**Renan Santos:** O problema do nosso histórico hoje, aquela tela de histórico, é que a gente tem duas visões de histórico. Tem o histórico consolidado e o histórico real, que são cada uma dos itens. O que a gente mostra em tela é o consolidado.

**Tatiana Nogueira:** Угу.

  
  

### **00:12:56**

  

**Renan Santos:** Se eu atualizo uma step de novo, ele só muda a data dela e joga ela para cima, mas eu não vejo mais a anterior dela. O a gente teria que talvez mudar essa estrutura de histórico pro histórico real. Aí ele passa a ajudar mais, porque ele vai conseguir saber, tipo, o horário que o usuário passou, enfim, vai ter um pouquinho mais de informação, tá? Vale discutir essa questão, mas daí acho que é até se jeitos uso ali estrutura de histórico e tal para alguma melhoria pro futuro.

**Ronaldo Dias:** É, eu não sabia desse comportamento.

**Renan Santos:** Não.

**Ronaldo Dias:** Achei que ele duplicava ali o registro.

**Tatiana Nogueira:** Isso é, ô, depois vamos só avaliar qual que é o melhor formato, se é tipo manter o histórico, se se tudo bem do jeito que tá e aí a gente direciona aqui pro time.

**Erika Miwa Takahama:** Mas a gente consegue fazer essa visualização com o histórico eh das duas formas.

**Tatiana Nogueira:** Boa pergunta.

**Renan Santos:** Ah, tem como? Não sei, Marcelinho,

**Mateus Alcova:** Tem como?

**Renan Santos:** lá no nosso nosso programinha de lápis lá tem as duas opções, né? Eu não sei se você teve que modificar alguma coisa ou a própria LAP retorna daquele jeito.

**Marcelo Rodrigues (Marcelinho):** De qual jeito?

**Renan Santos:** A gente tem aquelas duas visões lá no nosso modificador de lápis lá.

  
  

### **00:13:52**

  

**Marcelo Rodrigues (Marcelinho):** Desculpa.

**Renan Santos:** Tem a consolidada e a histórico mesmo. Eh, isso é original da Lap, né?

**Marcelo Rodrigues (Marcelinho):** Sim, sim. Uhum. É, sim. Ela tem essas duas

**Renan Santos:** Eu tenho tipo são dois. Ah, boa. A própria LAP tem. Então, acho que seria só mudar a visão ali.

**Marcelo Rodrigues (Marcelinho):** visões.

**Renan Santos:** Acho que mudar, porque a visão que a gente tem hoje não é histórico, tá? Ela tem steps ali, quantas steps tem? Mas ela não é histórico. Apesar da aba chamar histórico, talvez é só mudar mesmo para usar o que é histórico real. Aí fica um pouquinho melhor de fica mais útil, tá?

**Marcelo Rodrigues (Marcelinho):** É o mesmo end point, inclusive.

**Renan Santos:** forma aqui é

**Marcelo Rodrigues (Marcelinho):** É só você não passar o parâmetro lá. Tem lá um ponto interrogação, eu não lembro o nome, agrupar, alguma coisa assim.

**Renan Santos:** o latest by type que mandou aqui.

**Marcelo Rodrigues (Marcelinho):** Isso. Let

**Erika Miwa Takahama:** Boa.

  
  

### **00:14:32**

  

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** boa.

**Erika Miwa Takahama:** Então, acho válido.

**Renan Santos:** acho que vale o teste.

**Erika Miwa Takahama:** Sim. É. M.

**Marcelo Rodrigues (Marcelinho):** É que são duas visões importantes, né? Tipo, a pessoa quer saber o que que tá pendente agora ou ela quer olhar o histórico. Porque é ruim também se ela quiser saber o que tá pendente agora, ela ter que ficar lá computando de cabeça no histórico.

**Gustavo Bertolino:** e raspando ali o histórico, né?

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** É, poderia ser as duas, né? Acho que faz sentido.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Gustavo Bertolino:** Yes. sobre notas lá no na tarefa. Quando ele abre o modal, se ele aprovar ele realmente ele pode passar sem necessariamente passar uma nota, tá? Só para dar uma visão

**Renan Santos:** Boa. Então, beleza. Esse é um problema que tá numa tradam hoje cedo,

**Gustavo Bertolino:** aí.

**Renan Santos:** mas eu não consegui confirmar. Eh, o time de comercial recebeu três tarefas do comercial, as três estão sem nota.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** Aí o na semana passada o quem tinha feito as tarefas da semana passada era o esque ele falou que ele colocou a nota,

  
  

### **00:15:28**

  

**Gustavo Bertolino:** Leo Padla.

**Renan Santos:** só que quando eu cobrei ele, a nota surgiu, então ele colocou a nota na mão depois, sabe? Então não sei se se ele apagou na mão ou se tá com bug.

**Gustavo Bertolino:** Hum.

**Renan Santos:** Eu, pelo que eu testei no backofice, não tem bug, mas eu não consegui testar a tarefa de formalização, que eu não consegui gerar uma a tempo ali para testar, tá? Pode ser um bug específico de formalização, mas tem que confirmar, tá? E eu não sei como saber, talvez no lógica, se a se ele é que difícil saber se se ele salvou e o campo tava preenchido,

**Gustavo Bertolino:** Dá isso.

**Renan Santos:** obrigatoriamente teria que ir para notas. Não tem como saber se tava preenchido e não foi paraa nota para saber se é um bug mesmo. Mas enfim, coisa pra gente conversar assim que eu depois ali.

**Vinicius Rodrigues:** Fechou. Dando continuidade aqui. Renato quer falar. Não quer falar. Fechou. Então acho que deb é isso, gente. Mais algum ponto?

**Ronaldo Dias:** Eh, eu tenho uma dúvida e um recado, então acho que eu vou na dúvida porque talvez a minha dúvida seja mais rápido aqui, tá, gente?

  
  

### **00:16:39**

  

**Ronaldo Dias:** Eh, eu tô dando um deep dive de possíveis oportunidades ali que a gente poderia ter de melhorar a eficiência da nossa esteira e me veio uma ideia ali de talvez validar de forma mais automática pro, sem depender da ação do cliente, a chave Pix. Daí usado aqui, ó, nem só tem contei nada para para ninguém, tá? Veio da minha cabeça no final de semana. Eh, e aí eu queria saber quantos usuários usam o CPF como chave para ver se faria sentido a gente, ao invés de pedir pro usuário preenche a sua chave Pix, a gente valida a chave Pix como CPF. Se der OK, a gente pergunta se pode seguir com essa ou sugere para trocar, se a pessoa quiser, e se deu errado, procurar pedir outra pro cliente, né? Mas não depender dele ter uma ação necessariamente ali para seguir, tá? Eh,

**Tatiana Nogueira:** É, até os outros dados a gente tem.

**Ronaldo Dias:** porque hoje tem gente hoje hoje 29% dos clientes estão ficando parados lá.

**Tatiana Nogueira:** Uhum. A gente tem,

**Ronaldo Dias:** E aí veio essa ideia,

**Tatiana Nogueira:** se for e-mail, por exemplo, a gente tem também,

**Ronaldo Dias:** a gente poderia validar, é que a gente teria que ficar fazendo tentativa,

**Tatiana Nogueira:** é só perguntar.

**Ronaldo Dias:** ter o custo com o fornecedor, né?

  
  

### **00:17:45**

  

**Ronaldo Dias:** Mas o que eu queria tentar é fazer sem ter que ficar pedindo pro cliente,

**Tatiana Nogueira:** Uhum. É,

**Ronaldo Dias:** sabe?

**Tatiana Nogueira:** não, mas poderia ser mais simples. Poderia ser até no leitador, tipo, ele informou lá o CPF, formou o e-mail. Acho que é na mesma tela, se eu não me engano.

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** Ага.

**Tatiana Nogueira:** É tipo, ah, eh,

**Ronaldo Dias:** Uhum.

**Tatiana Nogueira:** qual deles é sua chave Pix? Tipo, ou deixar uma caixinha para marcar. Essa é minha chave Pix, não sei, sabe?

**Ronaldo Dias:** É. Ou hoje a gente tá pedindo pra pessoa digitar, será que não daria para trazer para preencher? Tô tentando trazer melhoria de usabilidade, tá? Não sei o por que us 29% dos usuários não preenchem ou se eles têm dificuldade com a netrin pode ser um cenário também, tá? Mas até nesse caso, se for uma dificuldade com a Netrin, se for um processo mais automático, essa pessoa falar que quer usar o CPF, a gente poderia ficar tentando aqui por debaixo dos planos. Mas o ponto é, hoje eu tenho 29% dos usuários não seguindo e eu queria saber, é na lap que fica a informação de qual chave que a pessoa usou ou é em person que eu ia fazer uma query ali e tentar lap.

  
  

### **00:18:42**

  

**Ronaldo Dias:** Boa, valeu. Então, debits account. Perfeito, muito obrigado, Renato. Então eu vou fazer uma query e ver tipo qual que é o share que a gente tem de cada chave para ver se faria sentido ou se tem muita gente usando coisas diferentes ali, porque esse putz, 99% dos usuários usam CPF, que eu acho que deve ser o mais comum. Vamos, posso estar en vezado pelo meu cenário. Eh, será que a gente não poderia já tentar validar automático e só perguntar se pode ser nessa conta mesmo? Inverter o processo, né? fazer a validação e só perguntar se é isso mesmo. Mas é provocação, tá? É mais a ideia. Eu vi mãozinhas levantadas da Érica do Renan. Vocês querem comentar algo? Eu só tô tentando levantar números antes,

**Renan Santos:** Você respondeu minha

**Ronaldo Dias:** tá? Não é nada que precisa entrar por agora pra gente.

**Erika Miwa Takahama:** Não, tranquilo.

**Renan Santos:** dúvida no meio ali, tá? Eh, eu ia perguntar o que que era a proposta exatamente.

**Ronaldo Dias:** Boa.

**Renan Santos:** Então você já já viria talvez nem preenchido, mas na tua ideia seria automatizar mesmo, já pegar o CPF,

**Ronaldo Dias:** Tem validado.

  
  

### **00:19:35**

  

**Renan Santos:** já mandar para Netrin e já pegar só a resposta da netrinha ali de pixel. Enfim,

**Ronaldo Dias:** É só perguntar.

**Renan Santos:** boa. Eu tenho uma dúvida só.

**Ronaldo Dias:** Pode ser nessa conta mesmo e vai.

**Marcelo Rodrigues (Marcelinho):** Mais

**Ronaldo Dias:** Alguma coisa do tipo, sabe?

**Renan Santos:** É, eu tenho uma dúvida só porque eu posso ter um CPF cadastrado em mais de um lugar ou algo do tipo. Eu não lembro bem que funciona isso,

**Ronaldo Dias:** Não,

**Renan Santos:** mas eu já tive que transferir para alguém.

**Ronaldo Dias:** a chave é por instituição. Você precisa transferir ela para uma outra. Eh,

**Renan Santos:** Eu já vi um cenário de transferência que me dá opção de Eu já

**Ronaldo Dias:** eu já p fazer isso. Oi.

**Renan Santos:** vi um cenário de transferência que me dá opção de duas duas eh dois bancos diferentes.

**Ronaldo Dias:** Ah,

**Renan Santos:** Aí eu tô um pouco na dúvida se Ah,

**Ronaldo Dias:** esse eu não conheço.

**Renan Santos:** eu não sei se se é real ou não.

**Ronaldo Dias:** Esse eu não conheço.

**Renan Santos:** É isso que eu perguntar se existe isso ali na na tela ou não. Não tem.

**Ronaldo Dias:** Eu acho que nem tem.

**Renan Santos:** Então é sempre um só.

**Ronaldo Dias:** Acho que só tem a opção de um ali na tela, viu?

  
  

### **00:20:18**

  

**Renan Santos:** Tá boa. Acho que a ideia é boa igual você falou, se for um volume muito muito muito alto, cara, só de CPF.

**Ronaldo Dias:** É, senão não faz sentido, né? Mas acho que essa é a hipótese que eu queria validar se é concentrado CPF ou

**Renan Santos:** Isso. Eu acho que o autopreenchido, é, o autopreenchido,

**Ronaldo Dias:** e-mail.

**Renan Santos:** acho que já é uma boa, já é uma boa ideia de trazer o CPF já autopreenchido, porque aí você, o problema de automático é que se a gente perde corner case, a pessoa que não quer o CPF, tem que pensar numa experiência para ela, tipo, ah,

**Ronaldo Dias:** teria que validar duas vezes,

**Renan Santos:** cancelar, é,

**Ronaldo Dias:** né?

**Renan Santos:** corre o risco da gente já ter mandado um Pix já, uma conta que ela nem queria, alguma coisa do tipo, sabe? Então acho que acho arriscado.

**Ronaldo Dias:** Amen.

**Renan Santos:** Eh, agora vir pré-preenchido acho que já é uma boa,

**Gustavo Bertolino:** M.

**Renan Santos:** porque é um dígito, uma coisa menos a prédigitar e ou alguém falou aí, né, ou checkbox. O problema do checkbox é que a pessoa pode não ter um Pix cadastrado no e-mail dela, por exemplo.

  
  

### **00:21:11**

  

**Renan Santos:** Aí se ela seleciona um e-mail não vai acontecer nada.

**Ronaldo Dias:** É, ela selecionar e vai validar e vai dar erro,

**Renan Santos:** Dar um erro.

**Ronaldo Dias:** ela teria que clicar no que alterar, alguma coisa assim,

**Renan Santos:** É, mas acho uma boa proposta.

**Ronaldo Dias:** tá?

**Renan Santos:** Desculpa, Eric, acho que você ia falar,

**Ronaldo Dias:** Mas só para trazer números para vocês,

**Renan Santos:** viu? M.

**Ronaldo Dias:** a gente teve do dia um até hoje exatamente 100 clientes chegando na validação de Pixs. Eh, 71 avançaram, 29 ficaram. E tipo, para mim não faz sentido 29 ficar dado que, putz, a pessoa já preencheu uma jornada gigante e é algo bem pontual ali que ela precisaria preencher, sabe? Então, daí que me veio essas essas ideias mirabolantes aí,

**Renato Filippelli:** É,

**Ronaldo Dias:** tá?

**Renato Filippelli:** eu acho que a gente só tem que tomar cuidado que roda uma política e uma avaliação de risco por trás que faz um um match ali. Não sei o que que eles avaliam, tal, Ronaldo, talvez vale trocar uma ideia com eles, porque não é só experiência,

**Ronaldo Dias:** Boa.

**Renato Filippelli:** né? Tem uma política fazendo alguma coisa e pode estar fazendo coisa mais, talvez.

  
  

### **00:22:04**

  

**Ronaldo Dias:** Tem política nesse caso, não é só a consulta da Netrin?

**Renato Filippelli:** É uma política que consulta netrinas do motor

**Marcelo Rodrigues (Marcelinho):** Ja.

**Ronaldo Dias:** Ah, tá boa.

**Renato Filippelli:** ali.

**Ronaldo Dias:** Perfeito.

**Renato Filippelli:** É uma decisão de é uma decision,

**Ronaldo Dias:** Mas aqui

**Renato Filippelli:** né? Basicamente a LAP incorporou isso para dentro, mas basicamente é uma política.

**Ronaldo Dias:** é

**Renato Filippelli:** Política tem N cenários lá dentro, né? Que a gente não sabe as regras e acaba devolvendo uma devolutiva com as informações já. M.

**Ronaldo Dias:** tô estudando,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** acho que

**Ronaldo Dias:** pelo menos a pode ser que a gente entenda que não tem,

**Tatiana Nogueira:** boa.

**Andre Da Silva Cardoso:** Так.

**Ronaldo Dias:** mas às vezes tem até alguma outra alavanca pra gente dar uma olhada aqui, tá? Que não seja essa que eu

**Tatiana Nogueira:** Esse aqui seria mais com Raul. Acho de repente a gente pensa que não,

**Ronaldo Dias:** pensei,

**Tatiana Nogueira:** a gente já consegue fazer teste teste AB de repente

**Ronaldo Dias:** que não tem nada estruturado lá,

**Tatiana Nogueira:** aqui.

**Ronaldo Dias:** mas dá para botar um flexif ali e experimentar,

**Tatiana Nogueira:** Uhum.

  
  

### **00:22:54**

  

**Ronaldo Dias:** né? É, o ruim é fim de funil,

**Tatiana Nogueira:** Tá.

**Ronaldo Dias:** né? O volume é baixo,

**Marcelo Rodrigues (Marcelinho):** Mas o o custo o custo da Netrin é

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** é só se paga, só se consegue.

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Угу.

**Ronaldo Dias:** e essa é uma das dúvidas que eu quero tirar também. Eh, eu marquei uma listinha aqui, tá? Eu tenho algumas outras hipóteses. Depois eu quero bater até com o Renan e com a Tati ali, com a Eric, com a Raul, para ver o que eles acham. Mas essa da chave Pix, eu quero saber qual é a concentração em cada tipo de chave, eh, e qual é o custo da gente eventualmente rodar essa política a mais aqui, sabe? rodar duas vezes, se fosse o caso, alguma coisa do tipo. O que eu consegui levantar até agora é volumetria. E qual que seria o impacto se a gente tivesse 100% de aprovação, a gente mandaria nesse período que a gente tá aqui quase 30% a mais de leads paraa etapa de

**Andre Da Silva Cardoso:** M.

**Ronaldo Dias:** formalização.

**Tatiana Nogueira:** Vamos avalhar assim. Vou puxar mais

**Ronaldo Dias:** Considerando essa etapa, né, de quem chegou nela,

  
  

### **00:23:45**

  

**Tatiana Nogueira:** você.

**Ronaldo Dias:** se todo mundo passasse, seria 30, quase 30 leades a mais, né, num cenário de 100. Então é isso. E turma, eh, e vale investigar o drop, pode ser que tá essa galera aí tem aquele caso da tela branca, né, que o Kido mapeou até pra gente, mas pode ser que tenha algo mais ali de dificuldade, tá? Netrinha até do que o ouvido histórico não era uma plataforma tão estável assim, né? Mas próximo recadinho, galera, eh, é uma notícia de, opa, quer comentar aqui, Renato? Não tá. Eh, é sobre o nosso amigo André, que foi roubado pelo Toca. O Toca tá sem sem Ls, tá?

**Tatiana Nogueira:** S

**Ronaldo Dias:** E em alto, em home. Ah, alto já tava sem um L, então tava respondendo direto pro Toca. E em home, o Thiago que tava com L, ele tá migrando para uma cadeira de stff, tá? tá fazendo mais sentido para ele uma vertente mais técnica, algo puramente técnico para ele poder focar melhor. E putz, para ele era novo essa posição de gestão e tudo mais. Então foi um movimento ali, só que aí jogou gerou uma carga grande no Toca eh para cuidar de a gente não tá falando só de um squad, na verdade, né?

  
  

### **00:25:10**

  

**Ronaldo Dias:** São praticamente seis squads ali, se a gente for considerar em temas, né? Tem autofinim C2C, Autofim B2B, Auto equity, Homecut, Homeifin e Rentals, né? Então, apesar de times pequenininhos, de duas pessoas ali, uma pessoa, eh, é bastante tema, tá? E aí, putz, o André mandando muito bem e com contexto de de alto fim, aí juntou-se o útil agradável e nos foi roubado aqui, tá? E aí, como que fica o movimento? Então, tá? Eh, acho que a gente já teve um início de aproximação aqui de CJ T com time, tá? Eh, CJ TS vai paraa estrutura da tática. Acho que tá sabendo isso aqui live também,

**Tatiana Nogueira:** É, não sabia também. Legal. No.

**Ronaldo Dias:** então já o filho é seu oficialmente agora, tá? Junto com o Renan, tá? Então, a gestão da galera vem para cá. Eh, de desenho de time, eu acho que por tá tudo mais próximo aqui, a, a gente deve ter um trocas, tá? Mas eu acho que a gente a gente não conversou no detalhe, mas eu acho que a gente vai manter um pouco apartado também, tá?

  
  

### **00:26:17**

  

**Ronaldo Dias:** Então Kauan e Nice seguem talvez mais focado em backoffice e se eventualmente, dado que a gente tem muito desafio de backofice, se a gente precisar movimentar alguém para apoiar ou fazer um trabalho mais em conjunto, eu acho que é possível da gente fazer para mirar o nosso objetivo, tá bom? Mas de início, talvez a gente continue trabalhando como squads apartados aqui, respondendo pro pra mesma duplinha, tá? E é isso. E aí o André fica um slack de distância da gente e vai cuidar,

**Andre Da Silva Cardoso:** Cara, e não é como

**Ronaldo Dias:** vai cuidar da galera lá de alta e vai cuidar dos meus filhos lá em Rome também, meus meus ex-filhos.

**Andre Da Silva Cardoso:** ser

**Ronaldo Dias:** Cuide bem das minhas, dos meus meus ex, das minhas ex-crianças, mas é um desafio bacana.

**Andre Da Silva Cardoso:** e não é como se a gente não fosse Sì.

**Ronaldo Dias:** M.

**Gustavo Bertolino:** Yeah.

**Andre Da Silva Cardoso:** o futuro, porque cara,

**Ronaldo Dias:** É, a gente vai encher o saco dele logo

**Andre Da Silva Cardoso:** eu contratei a Mari e tudo vo tudo anda aqui,

**Ronaldo Dias:** mais.

**Andre Da Silva Cardoso:** a gente todo mundo trabalha junto, cara. Daqui a pouco tá todo mundo mudando de time de novo e a gente quem sabe, cara. Eu acho e assim, honestamente, eu acho que isso é uma coisa legal todo mundo ter às vezes mais um contexto, entendeu?

  
  

### **00:27:19**

  

**Andre Da Silva Cardoso:** Você entender a empresa como um todo, sempre é bom para você ver como a empresa flui e a gente às vezes se torna uma peça mais útil pro momento, entendeu? Eu acho que é super legal isso também pra sua evolução como desenvolvedor, cara. Isso aí, porque eu sou mais velho, eu tenho, cara, 48 anos. A quantidade de gente que eu vejo que é da minha idade, que não quer fazer absolutamente nada diferente. Ah, não, cara. Pô, que isso, Cotley, não, eu sei programar em Java, cara, é a mesma coisa. Não, não é diferente no cara. Não, cara, você ser mais dinâmico assim, tá sempre trocando, não só de contexto, como tecnologia, é bom demais para você, entendeu? Eu acho bom para caramba.

**Ronaldo Dias:** você aprende sobre produtos novos, sobre tecnologias novas, jeitos novos de trabalhar,

**Andre Da Silva Cardoso:** Exato.

**Ronaldo Dias:** né? A gente pode sempre aprender algo novo quando a gente troca,

**Andre Da Silva Cardoso:** É um Java melhorado.

**Ronaldo Dias:** né? Eh, acho que todo mundo aqui talvez já transitou um pouquinho de temas,

**Andre Da Silva Cardoso:** Sim,

**Ronaldo Dias:** né, em algum nível.

  
  

### **00:28:08**

  

**Andre Da Silva Cardoso:** sim,

**Ronaldo Dias:** E se não transitou de tema,

**Andre Da Silva Cardoso:** sem dúvida.

**Ronaldo Dias:** vai transitar no Q4, porque a gente vai tocar em home, tá?

**Andre Da Silva Cardoso:** Provavelmente

**Ronaldo Dias:** Quem foi puramente alto aí a vida toda, vai olhar para home em algum nível já no Q4, tá?

**Andre Da Silva Cardoso:** sim.

**Ronaldo Dias:** Até discussões devemos trazer para vocês em breve, tá? Então assim, o André vai lá paraa home e a gente vai encher o saco dele daqui dois meses em algum liv.

**Andre Da Silva Cardoso:** Fica tranquilo, cara. Fica

**Ronaldo Dias:** Belê.

**Andre Da Silva Cardoso:** tranquilo.

**Ronaldo Dias:** Eu não sei se a galera de CJ T participou aqui com a dele hoje com a gente. O Kauan tá aqui.

**Andre Da Silva Cardoso:** Só tá o Kauan, mas a Nai não. Eu até busquei a Nai.

**Ronaldo Dias:** É,

**Andre Da Silva Cardoso:** A Nai tá fora do do tá a ofice até 10:45. Aí eu vou ver se eu entro na daily para conversar com ela também.

**Ronaldo Dias:** boa. Então depois a gente faz o a virada oficial aí e aí putan depois puxa aí um um papo aí com a Naionara para se se conhecerem melhor aí. Vocês já trocaram interações aqui, mas eh acho que é bacana essa aproximação, mais que aí a a virada de gestão aí passa a ser com Renan daqui paraa frente, tá?

  
  

### **00:29:13**

  

**Gustavo Bertolino:** Ô André, Autofink,

**Ronaldo Dias:** Então,

**Gustavo Bertolino:** você vai mesmo?

**Ronaldo Dias:** alto tudo.

**Andre Da Silva Cardoso:** Auto ponto auto fim e auto equity. Auto Equit tá mais limitado agora, se eu não me engano. Autoe equ tá mais com o KTO, mas o outro fim eu peguei também no final do ano passado e o início do ano a gente e peguei numa num caos total e absoluto que era a migração do Seos Force para um produto, pro portal de operação, cara, que foi explodindo. E aí o o Alcova trabalhou para caramba com a gente naquela época, né, cara? Foi, foi, foram, eu entrei em três semanas intensas e assim eu entrei, fiquei uma semana com a Dani, que era a M do time, ela entrou de férias, aí a gente ajeitou, colocou online e ela entrou de férias para avisar que ela tinha Yeah. saída para outra empresa. Então, tipo,

**Gustavo Bertolino:** Ne.

**Andre Da Silva Cardoso:** foi só explosão, entendeu? Então, mas foi ótimo,

**Gustavo Bertolino:** Ja.

**Andre Da Silva Cardoso:** foi funcionou muito bem, né, o Coro.

**Mateus Alcova:** Foi da hora.

  
  

### **00:30:07**

  

**Mateus Alcova:** Foi da hora,

**Ronaldo Dias:** Mas acho que e André,

**Andre Da Silva Cardoso:** Foi muito maneiro,

**Mateus Alcova:** André.

**Andre Da Silva Cardoso:** cara.

**Ronaldo Dias:** acho que agora você vai entrar no momento cirúrgico também,

**Andre Da Silva Cardoso:** Foi uma entrega muito maneira.

**Ronaldo Dias:** porque tem o Móvel Brasil lá em Altofim e tal,

**Andre Da Silva Cardoso:** Tô sabendo.

**Ronaldo Dias:** pega para capar,

**Andre Da Silva Cardoso:** É bom porque eu volto a trabalhar também.

**Ronaldo Dias:** porque a gente quer colocar no arquanto antes para aproveitar o enquanto tem orçamento lá do governo, porque daqui a pouco seca o seca o poço,

**Andre Da Silva Cardoso:** 100%.

**Ronaldo Dias:** se a gente demorar para entrar,

**Andre Da Silva Cardoso:** Sim,

**Ronaldo Dias:** perdeu a janela de oportunidade, né?

**Andre Da Silva Cardoso:** vender bid. Nossa.

**Ronaldo Dias:** Vai,

**Andre Da Silva Cardoso:** Tem o, como é que é o nome dele? O Lucas tá lá, né,

**Ronaldo Dias:** o Lucas tá lá

**Andre Da Silva Cardoso:** no Então é ótimo, cara.

**Ronaldo Dias:** também.

**Andre Da Silva Cardoso:** Já trabalhei com o Lucas também no user andava super bem. Vai ser

**Ronaldo Dias:** Boa, turma. Então é esse os recadinhos, tá galera? Só para vocês estarem informados aí,

**Andre Da Silva Cardoso:** ótimo.

  
  

### **00:30:48**

  

**Ronaldo Dias:** motivador eh do porque que estamos fazendo. Querendo ou não, juntamos agradável CJ T. O André tava fazendo às vezes de ELPM lá depois da saída do Túlio. E querendo ou não, eu sei que é mais um mais um tema para Tati olhar aqui que já já são muitos, mas eu acho que vai ser importante a gente ter um alguém de produto ajudando a gente também, né? André tava fazendo a boa ali, mas nada como ter alguém com com esse expertise, com esse foco, eh, especialidade para pra gente tocar com mais tranquilidade, né? E é isso, turminha. Meus recadinhos eram esses.

**Renato Filippelli:** Boa. Eh, eu queria falar de sniper. A gente comentou, né, ali a C que ia ter o o Mateus até puxou semana passada, mas eu queria talvez reforçar um tema que acho que é importante para ter sucesso no sniper. É ele focar de fato no no papel do sniper. Pode ter atividades de fato de desenvolv desenvolvimento ali, né? Mas eu acho que é o foco do sniper, ter que de fato ficar vindo do ambiente, procurar oportunidades, se não achar nesse período, deixar mapeado algumas possíveis eh débitos técnicos e atacar esses débitos técnicos. Eu só gostaria de sugerir de não tá com atividades eh paraa execução, né, de planejadas que a gente faz refrenamento.

  
  

### **00:32:10**

  

**Renato Filippelli:** O sniper tem que ter esse o foco específico de fato no no ambiente ali.

**Ronaldo Dias:** É, eu acho que enquanto a gente tiver temas pra gente olhar nessa linha,

**Renato Filippelli:** Oh.

**Ronaldo Dias:** eu acho que é válido, tá, Renato? Acho que acho que só o ponto é putz também não ficar caçando temas que às vezes aquele refector que tipo que é só para pelo ego, sabe? Aí acho que é melhor a gente investir em coisas também de do backlog como um todo. Mas eu acho que hoje com certeza a gente tem bastante coisa que a gente poderia atacar, tá? Acho que é só ter esse senso crítico ali. Pô, olhei dos temas que são relevantes, tá mais tranquilo, nada impede acho que de puxar algo ali. Mas vira um extra. Se surgiu um problema, se surgiu uma dúvida, vai para volta ali pro Tudo, deriva para uma outra pessoa. A prioridade do sniper deveria ser eh investigação, resolver problemas, esse tipo de coisa,

**Mateus Alcova:** M.

**Ronaldo Dias:** tá? Yeah. Mas vamos só ter um senso crítico legal aqui de ver se putz esse esse débito técnico que eu tô matando,

**Mateus Alcova:** Boa.

**Ronaldo Dias:** ele é ele é relevante suficiente para entrar agora ou eu deveria olhar para alguma outra coisa. Tá na dúvida questionem Tati e Renan que

  
  

### **00:33:10**

  

**Mateus Alcova:** Boa. E

**Ronaldo Dias:** eles podem apoiar também ou se precisarem eu tô aqui por aqui também,

**Mateus Alcova:** boa. E aproveitando,

**Ronaldo Dias:** tá?

**Mateus Alcova:** pessoal, visto que eu entrei como sniper bem no meio da semana assim que eu oficializamos mesmo, acho que daí eu até falar com você, Renan, se poderia ficar essa semana também mais fixo, daí aí seria mais focado daí também.

**Renan Santos:** Funciona. É,

**Mateus Alcova:** Beleza.

**Renan Santos:** eu até tinha conversado com o Ronaldo semana passada se ia ser algo,

**Mateus Alcova:** M.

**Renan Santos:** alguém bem focado, como o Renato falou, ou se a gente quer se dividir. Pela, pelo foco da semana passada, a gente precisa se dividir. A gente comentou de esperar eh a hub terminar, né, hubxo para daí começar a olhar para essas coisas e olhar só para temas já abertos, né, só temas que o pessoal tava trazendo mais de fronts. Então, eh, para essa semana a gente tem que revisar ali se acho que por enquanto não vai ser obrigatório que o MAT esteja puxando alguma demanda. A gente já se dividiu com outras pessoas ali, mas é legal você conseguir dar um apoio porque todas envolvem fronte de alguma forma, seja backf, seja cliente, né?

  
  

### **00:34:14**

  

**Renan Santos:** A legal se dar um apoio, mas funciona.

**Tatiana Nogueira:** Achei legal isso. Eu não tava sabendo que ia ter esse sniper, mas achei legal. dúvida, vocês acham que faz sentido, sei lá, mais pro, sei lá, sexta-feira, não sei, tem que pensar qual seria a o período melhor de se reunir esse sniper,

**Ronaldo Dias:** e

**Tatiana Nogueira:** tipo Renan, Ronaldo, eu e alguém de design pra gente discutir e já, tipo, já preparar alguma coisa pro próximo sniper, ter uma agenda fixa assim de meia hora, sei lá, coisa também para não tomar muito tempo.

**Ronaldo Dias:** Eu acho que é bom porque é uma gestão desse backlog desse sniper,

**Tatiana Nogueira:** Isso.

**Ronaldo Dias:** né?

**Tatiana Nogueira:** Exatamente.

**Ronaldo Dias:** Eh, e Itati, a ideia do sniper até te dando contexto, a gente puxou ela porque de vez em quando, sei lá, a Rafa levanta uma questão de experiência que ela viu numa gravação,

**Tatiana Nogueira:** É isso.

**Ronaldo Dias:** sei lá, eu vi alguma coisa e a gente não sabe se é um problema mais geral, se é algo mais pontual, não tem detalhe ali do que tá acontecendo, precisa de alguém investigar e a e a galera acaba meio que vai indo no meio que side quest nessa investigação,

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** sabe?

**Tatiana Nogueira:** Vou puxar essa sexta.

  
  

### **00:35:20**

  

**Ronaldo Dias:** Eh, aí aqui é mais para organizar e ter alguém oficializado para olhar,

**Tatiana Nogueira:** Acho que é uma boa, né? Que daí a pessoal já vai ter olhado a semana e aí fica meio que um output da semana,

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** sexta à tarde. Pode

**Ronaldo Dias:** Pode ser.

**Tatiana Nogueira:** ser.

**Ronaldo Dias:** Só toma cuidado que eu e o Renan temos uma reunião sexta à tarde com uma só não pode ser nesse horário,

**Tatiana Nogueira:** Tá,

**Gustavo Bertolino:** Não.

**Tatiana Nogueira:** eu vou olhar aqui a Tá bom. Eu vejo aqui. Pode deixar.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Yeah.

**Andre Da Silva Cardoso:** Só complementando bem rapidinho, o Alcova lembrar no Alto fim o pessoal, o Sniper tinha tarefas de sniper, tinha um backlog que eram tarefas pequenininhas, que eram super centradas, que não dependiam de muita coisa, não tinha grande design e era justamente para enquanto ficava esperando entre tickets, ele podia ficar atendendo essas St. tarefas, entendeu? E aí o PM aí, infelizmente é um trabalho extra para você, DAT, mas na hora que o PM definia, quando ele olhava a tarefa, quando tava preparando as tarefas, ele olhava: "Cara, essa aqui é uma boa de sniper". Aí ele puxava para sniper, entendeu?

  
  

### **00:36:12**

  

**Andre Da Silva Cardoso:** Geralmente débito técnico,

**Ronaldo Dias:** M.

**Andre Da Silva Cardoso:** débito técnico, esse tipo de coisa. M.

**Marcelo Rodrigues (Marcelinho):** É, inclusive acho que a maior dor que a gente tem, não sei a percepção de vocês, mas é a falta de visibilidade da experiência. A gente fica muito refém de gravação, eu sinto. E eu acho que não tem algo tão estruturado ali com o time de data. Eu não sei se uma boa atividade inicial seria a gente combinar esse jogo aí com o time de data que faz sentido

**Ronaldo Dias:** A gente tá numa dificuldade enorme.

**Marcelo Rodrigues (Marcelinho):** estruturando.

**Ronaldo Dias:** Você você participa,

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Marcelinho, daquela reunião com o pessoal de dados?

**Marcelo Rodrigues (Marcelinho):** não,

**Ronaldo Dias:** Não. Ah, é uma batalha enorme, cara.

**Marcelo Rodrigues (Marcelinho):** não.

**Ronaldo Dias:** levar dado de segment pro ambiente analítico. A gente tá brigando desde o de antes da gente lançar a primeira release, assim, tá uma batalha grande.

**Marcelo Rodrigues (Marcelinho):** Para que que a gente tem essa ferramenta?

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** Então eu não entendi muito bem o uso dela.

**Ronaldo Dias:** cortou. Eu não, acho que eu

  
  

### **00:37:05**

  

**Marcelo Rodrigues (Marcelinho):** Oi. Não,

**Ronaldo Dias:** travei

**Marcelo Rodrigues (Marcelinho):** eu não tô entendendo muito bem o uso dessa ferramenta. A proposta não era essa.

**Andre Da Silva Cardoso:** do segment segment

**Ronaldo Dias:** do segment no mix panel. Sim.

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** Eh, o que a gente tá tentando conseguir até para fazer cruzamentos melhores é levar pro headshift.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Ronaldo Dias:** Aí que tá o embrolho maior,

**Marcelo Rodrigues (Marcelinho):** Ah, no R shift.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** Entendi. Mas no mixpen não

**Ronaldo Dias:** Sim. E não,

**Andre Da Silva Cardoso:** atende um pessoal específico.

**Ronaldo Dias:** né?

**Erika Miwa Takahama:** É, o Raul tem um dash de fronte,

**Marcelo Rodrigues (Marcelinho):** atende.

**Erika Miwa Takahama:** eh, com alguns dados, só que tá só eventos de de pay. Eu acho que maior dificuldade que eu tava até falando com a Rafa sobre isso, que a gente tem, é quando dá erro, a gente não consegue ver isso nos números que estão ali no Mixperon, sabe? Não sei por assim, mas a gente não consegue.

**Marcelo Rodrigues (Marcelinho):** Então é, talvez esse seja o ponto. Será que a gente não precisa colocar mais métricas no nosso sistema para mandar para lá?

  
  

### **00:37:56**

  

**Marcelo Rodrigues (Marcelinho):** E aí meu ponto de dúvida, Ronaldo, era se isso ia encarecer de alguma forma a solução em viabilizar. Mas se não fosse, eu acho que faz todo sentido a gente adicionar essas métricas,

**Ronaldo Dias:** Ponto. ponto, não sei dizer, tá?

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Acho que essa questão de custo até uma das preocupações pro headshift é custo, tá?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Porque é caro levar uma volumetria grande de dados para lá.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** E é isso que o pessoal de dados tá tá sendo resistente.

**Ronaldo Dias:** não só isso, tá?

**Gustavo Bertolino:** Não,

**Ronaldo Dias:** Tem uma questão de implementação também que vira da parte deles, que a gente tá com dificuldade ali de fazer acontecer, tá?

**Gustavo Bertolino:** porque assim, eu imagino que as gravações também sejam uma coisa muito cara. Talvez essa vertente de usar o headshift seja até mais em conta, né?

**Marcelo Rodrigues (Marcelinho):** É, mas

**Ronaldo Dias:** É que hoje o que acontece é que como a gente olha para a gravação de fato é muito é mais caro, tá? Mas como a gente olha para uma amostra das gravações, por exemplo, o Hotger, eu acho que a gente deve estar num freeir do Hoger, porque a gente tem pouquíssimas gravações.

  
  

### **00:38:54**

  

**Ronaldo Dias:** É, no data doog a também tem uma amostra, não lembro, não sei quanto é o percentual, mas é meio que já tá num pacote creditas que a galera mencionou que é um é um custo

**Andre Da Silva Cardoso:** 10%

**Ronaldo Dias:** OK. Eh, se fosse pra gente ter 100% de gravação, até porque dificulta você consumir 100% de gravação, porque é muito, né?

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** Eh, aí o custo explode, tá? Aí já não daria. Hoje talvez não é uma dor porque, sei lá, o que a gente consume do Hot é custo zero, mas é vai ficando cada vez mais limitado,

**Gustavo Bertolino:** Hum. É,

**Ronaldo Dias:** né?

**Gustavo Bertolino:** mas não escala, né? Esse é o ponto,

**Ronaldo Dias:** Escala. Exato. É uma solução limitada no escala da gente conseguir consumir,

**Gustavo Bertolino:** né?

**Ronaldo Dias:** tirar insite e não escala eh de custo, porque vai ficando muito mais proibitivo conforme a gente aumenta o o tráfico,

**Andre Da Silva Cardoso:** Ja.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Mas o Mixpen eu vejo como promissor,

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** tá? Eu vejo ele mais promissor que o Red Shift, porque o Mixpen você consegue conectar MCP.

  
  

### **00:39:48**

  

**Marcelo Rodrigues (Marcelinho):** O cloud já conecta no MCP lá e você consegue, consegui tirar métrica aqui de coisa e tal,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** que já tinham, ele conseguiu levantar até as métricas que existem lá. Então, pelo fato do MCP, ele é muito mais poderoso.

**Ronaldo Dias:** É, então se a gente conseguir,

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** talvez é o ponto que tá faltando pra galera de analytics, talvez aqui, tá?

**Gustavo Bertolino:** É, fix

**Ronaldo Dias:** Eh, hoje eles têm dificuldade de cruzar o dado da experiência que tá no Mix Penion com o dado que a gente tem de funil, eh, que são os eventos de back endap e outras informações, outros dados associados daquele cliente, né? entender perfil, entender se ele é um carcterística X, é um return, é um first low, é um topup, tal, a gente não tem todos esses perfis, mas é cruzar com outras informações que não vão estar refletidas diretamente no mixpen então talvez o que pode não dá para fazer isso via query, por isso que o pessoal quer fazer no tudo no headshift,

**Gustavo Bertolino:** Rif.

**Ronaldo Dias:** mas talvez o cloud consiga dar essa liga pra gente,

**Gustavo Bertolino:** Sim.

**Ronaldo Dias:** cruzar essas fontes, processar e e dar um output num dash mais centralizado, sabe?

  
  

### **00:40:50**

  

**Gustavo Bertolino:** E o Mixpa não permite essa tradução em em dados relacionais como o Rihift permite,

**Ronaldo Dias:** É porque não tem tudo lá. Lá só vai ter evento de tela e clique,

**Gustavo Bertolino:** por porque eu entend

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** З

**Marcelo Rodrigues (Marcelinho):** mas é é que esse é o ponto. Será que não faz sentido colocar back endá? Essa é uma dúvida que eu fiquei, porque o fato ele, cara,

**Ronaldo Dias:** Pode ser

**Marcelo Rodrigues (Marcelinho):** ele é que nem um hard shift, cara, só que ele é mais preparado para esse tipo de alteração que a gente tá querendo

**Ronaldo Dias:** análise. Ponto.

**Marcelo Rodrigues (Marcelinho):** fazer.

**Mateus Alcova:** É,

**Ronaldo Dias:** Um

**Mateus Alcova:** e o pessoal de reestruturação, eles quiseram colocar também no lado do frontend o envio do atributo da LAP,

**Ronaldo Dias:** ponto.

**Mateus Alcova:** o o Lap ID, pro segment,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Mateus Alcova:** para também ter esse cruzamento de dados, entendeu? Então, você falou do do MCP, né, Marcelinho? Acho que eh com a LAP acho que ele talvez vai além também, né? consegue se linkar com boa,

  
  

### **00:41:40**

  

**Marcelo Rodrigues (Marcelinho):** О,

**Ronaldo Dias:** A gente tem um papo.

**Marcelo Rodrigues (Marcelinho):** так.

**Ronaldo Dias:** Pior que acho que tava semanal e não está mais. Não tem. quinta-feira eh com o pessoal de dados. Eh, Renan Tati, me ajuda a lembrar ou não lembro se a gente tem pauta dessa reunião paraa gente discutir esse ponto com eles.

**Tatiana Nogueira:** Eu voltei hoje.

**Renan Santos:** A gente falou um pouco disso na quinta passada,

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** tá? Eh, sobre essa questão dos dados, mas acho que não teve uma definição assim de levar pro backend de dados do front ou levar pro headshift dos

**Tatiana Nogueira:** Eh

**Renan Santos:** dados que tá no MPEN, que vai ali levantar esse ponto lá. a gente reclamou um pouco do big pen lá, time de analíticos, time de design, porque ele não atende alguns cenários mesmo, é difícil de identificar alguns fluxos lá, mas talvez não é o biger o problema, como falou, é o dados. A gente não tem os dados necessários lá para ter os que a gente quer.

**Ronaldo Dias:** É,

**Renan Santos:** Então acho que vale vale puxar essa conversa. A esque o nome dela lá, a guria de dados lá tinha sugerido de fechar quenal, tá?

  
  

### **00:42:40**

  

**Renan Santos:** Mas acho que como a agenda, como a agenda provavelmente é da TAT, ninguém modificou.

**Ronaldo Dias:** Danelus,

**Renan Santos:** Então, vale confirmar se eles tá OK para eles fazer essa semana de novo e deixar quinzenal a partir dessa ou se a gente pularia essa

**Ronaldo Dias:** tá cutuca ali.

**Tatiana Nogueira:** Tá, vamos organizar isso. Até porque eu queria passar ohip lá para aquele PM de dados, entendeu? Olá, amigo. O tema é seu.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Ronaldo Dias:** Boa.

**Marcelo Rodrigues (Marcelinho):** Se ficar abraçando tudo aqui, não vão sair do lugar, né?

**Ronaldo Dias:** É, vem.

**Vinicius Rodrigues:** Queria troca de assunto. Vamos, acho que foi por aqui, né? Eh, sobre a iniciativa de que acho que na sexta eu perguntei o Renan o que, qual era a pendência que ainda faltava resolver pra gente puxar. Aí parece que a Érica tinha alguma coisa a tratar com a os as áreas, né? Eh, aí acho que com comercial a gente tinha aquela pendência lá se eles podem ver débitos ou não.

**Erika Miwa Takahama:** Eu

**Vinicius Rodrigues:** Mas tem alguma outra coisa, Érica?

**Erika Miwa Takahama:** acho que agora foi, viu? Eu mandei na sexta-feira um vídeo paraa galera de formalização, crédito e comercial, eh, eh, validando o fluxo.

  
  

### **00:43:48**

  

**Erika Miwa Takahama:** Eles levantaram alguns pontos de preocupação. Eh, inclusive, foi o que o Renan comentou, que a Raquel comentou que seria interessante filtrar as tarefas que são de externo eh paraa formalização, né, para conseguir adiantar esses esses essas tarefas por causa da data de validade do boleto que pode expirar, né, passada a data, aí vai ter que pedir um novo. E acho que isso pode gera uma preocupação lá na galera de em questão de timing. Eh, e aí eh, o outro ponto era em questão da do time de comercial ter que preencher essas informações. A Raquel acho que deveria ser o time de formalização, mas aí eu expliquei pra gente, para ela o ponto que a gente eh discutiu na quarta-feira passada e aí ela concordou por hora ser dessa forma mesmo. e a gente pensar futuramente, né, quando tiver tarefa separada para IQ, a gente conseguir pensar em uma forma de só formalização, fazer a preenchimento no comercial. Eh, então acho que fechou isso. Eh, aquele ponto sobre que que era mesmo de débito, né? Ah, se comercial poderia ver débitos, pode sim, tá? Eh, ele é até importante para eles verem os os valores para conseguir alinhar com os os clientes.

  
  

### **00:44:57**

  

**Erika Miwa Takahama:** Então,

**Gustavo Bertolino:** Yeah.

**Erika Miwa Takahama:** eh, é permitido e aí eu acho que fechamos. Poderíamos começar o

**Vinicius Rodrigues:** Boa. É,

**Erika Miwa Takahama:** Spike.

**Vinicius Rodrigues:** até porque eh acho que se mudou alguma coisa vai ser mais em relação à permissão ou ordem da ordem de exibição,

**Erika Miwa Takahama:** Ah,

**Vinicius Rodrigues:** mas a base que a gente vai puxar ali mais backend e e do componente do backfice não se altera tanto,

**Erika Miwa Takahama:** acho que sim.

**Vinicius Rodrigues:** né?

**Erika Miwa Takahama:** Uma uma coisa que ficou pendente só é o eh eles verificarem se tem algum outro motivo de pendência e recusa para adicionar lá no no select, no no campozinho. Isso tá com Rodrigo. Eh, eu vou cobrar eles aqui para verificarem, mas eu acho que também isso é mais tranquilo da gente só adicionar depois.

**Vinicius Rodrigues:** Não. Perfeito.

**Erika Miwa Takahama:** Oh.

**Renan Santos:** A gente pode usar o horário das duas.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Eu acho que eu mantive lá o refinamento das duas, tá? para só para repassar ali o que teve de mudança que trouxe. A gente já falou bastante na S, tá? Mas é mais para bater certinho que vai ficar antes de você começar o descover e pra Tati acompanhar também que acho que a Tati não tinha não tinha visto ainda.

  
  

### **00:46:02**

  

**Erika Miwa Takahama:** Eh,

**Tatiana Nogueira:** Boa.

**Erika Miwa Takahama:** não sei se ajuda, Vini, mas eh eu tinha feito um vídeo que eu gravei pro pro pessoal de formalização comercial.

**Vinicius Rodrigues:** Boa.

**Erika Miwa Takahama:** Eh, se você quiser dar uma olhada antes do horário das duas para já adiantar alguma coisa, eu posso te mandar o vídeo.

**Vinicius Rodrigues:** Ah, por favor, acho que vai ajudar sim. É uma boa pergunta, Cavan. Tem a criação do componente lá, né,

**Kauan Takeda:** É.

**Vinicius Rodrigues:** do É porque a gente vai criar um novo componente de débitos.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** que inicialmente,

**Gustavo Bertolino:** acho que é isso daria para eles atuarem,

**Vinicius Rodrigues:** desculpa, é, mas a gente estrutura bem ali,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** né? Essa spike acho que vai fazer esse papel de de definir as tarefas e aí a gente pode eh resolver isso

**Kauan Takeda:** Beleza.

**Vinicius Rodrigues:** depois. OK.

**Tatiana Nogueira:** Fechamos, né? Com meia hora de atraso. Pessoal, se eu puder apoiar em alguma coisa, podem ir me pingando.

**Renato Filippelli:** Só

**Tatiana Nogueira:** Acho que principalmente Renan, Érica, mas todo mundo aqui que precisar de alguma coisa pode me chamar.

  
  

### **00:47:10**

  

**Renato Filippelli:** boa. Só compartilhando, a gente tem 20 pendências de backoffice que eu tô mandando num canal ali. Então, esse final de semana, como o Ronaldo falou, foi

**Ronaldo Dias:** acumulou bem

**Renato Filippelli:** excelente,

**Gustavo Bertolino:** É, quando quando eu vi ele, falei: "Nossa, teve bastante coisa, bastante proposta entrando aqui na na esteira,

**Ronaldo Dias:** Ла.

**Renato Filippelli:** mas eles estão atuando assim,

**Gustavo Bertolino:** né?"

**Renato Filippelli:** quando manda mensagem lá, geralmente na hora depois já não tá mais. É só pra gente ficar atento,

**Gustavo Bertolino:** Legal.

**Renato Filippelli:** porque o volume realmente foi foi

**Mateus Alcova:** Renato, por ter sido o volume alto,

**Renato Filippelli:** bom.

**Mateus Alcova:** faz sentido já ligar o refluxo, então, a gente testar alguma coisa do cliente?

**Renato Filippelli:** Acho que como a gente conversou é só ligar mesmo, né?

**Mateus Alcova:** É isso, né?

**Ronaldo Dias:** Bora lá. Vamos ver qu é que a galera pendência alguns que a gente pode salvar aí, né?

**Renato Filippelli:** Sim.

**Renan Santos:** Como que a gente tá de acompanhamento, M, pra produção pro evento? Ent. Tem tudo ali certinho?

**Mateus Alcova:** Sim. Eh, a a Mário puxou a tarefa dos eventos.

  
  

### **00:48:09**

  

**Mateus Alcova:** Acho estamos bem cercados ali de para enviar pro Mixpenner,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Mateus Alcova:** né? Tem uns page views na tela também. Acho que tem. Temos métrica assim para ficar de

**Renan Santos:** Boa. Será que na visualização do datadog lá,

**Mateus Alcova:** olho.

**Renan Santos:** Renato, tem como diferenciar se é se é um refluxo ou não a pessoa acessar de novo? Porque vaiar pend lá, né? Só pra gente ver. Eu tô pensando em saber se o cliente que não converteu se ele é um refluxo ou não é um refluxo, sabe? até para validar se a comunicação tá funcionando. Aliás, a gente tem depender da comunicação, tá? Que eu não sei se a gente a gente não chegou a testar, até seria uma boa para hoje, porque eu avisei a a Yasmin lá e a gente não fez um teste ainda, tá? Eu vou até retomar tua traduiu, mas porque o cliente para ele saber que ele tem um refluxo é só comunicação de

**Ronaldo Dias:** Hum.

**Renan Santos:** régua lá para WhatsApp ou sem necessári de novo a tela.

**Ronaldo Dias:** Eu acho que ele não vai receber a comunicação, hein, que você falou,

  
  

### **00:49:08**

  

**Mateus Alcova:** Ah, verdade.

**Ronaldo Dias:** porque o que acontece? Ele vai ter a abertura de um novo pending. A gente vai mandar o evento para lá. Só que o critério para suprimir a comunicação é ele já ter o completed. Eu acho que nesse processo ele vai suprimir.

**Renan Santos:** Ah, boa. Eu lembrei agora. A gente tinha combinado de mandar um campo adicional lá, né, que a gente tava vendo qual que seria o campo.

**Ronaldo Dias:** É.

**Renan Santos:** Só eh, a princípio falta isso ainda, tá? Acho que antes da gente subir, que é um campo isso, refluxo lá, é refluxo, tem que chegar um campo desse lá para pro pros eventos lá, né? Pros eventos de step. Ele tem que saber que o evento de step é um refruto. Com isso ela já conseguiria configurar a régua, tá? Só que precisa ter de campo. Vamos, vamos conversar. Eu tô, eu tô chegando em casa aqui. Eu ver se eu consigo um fato com o Yasmin. Aí a gente conversa rápido ali, Mat. Se bem que é mais spec, né, cara? Porque lá no aquilo que a gente conversou de mandar pro aqueles eventos da LP específicos que vão pro customer lá,

  
  

### **00:50:13**

  

**Renato Filippelli:** Pega.

**Renan Santos:** é pro segment, né,

**Renato Filippelli:** É, a gente a gente chegou a mapear isso em algum alguma história,

**Renan Santos:** que é o user tracker lá.

**Renato Filippelli:** né?

**Renan Santos:** É, acho que a história, ah, eu cheguei a criar história, mas eu não descrevi porque eu tava esperando para ver o escopo como é que ia ficar. Mas acho que a gente fechou o escopo lá. Eu vou puxar então isso aí. A gente, eu mando para vocês no canal lá qualquer tese,

**Renato Filippelli:** É,

**Renan Santos:** não é muito diferente da gente fazer,

**Renato Filippelli:** eu acho que a data do não é, acho que é de boa. Ã,

**Renan Santos:** tá?

**Renato Filippelli:** mas o datadog ele é logs do orquestrador, então orquestrador e step não tem essa, a gente não criou steps diferentes de refluxo, então não daria para ser no data do Dog, tá?

**Mateus Alcova:** Mas o

**Renan Santos:** Não, mas é a data, né?

**Renato Filippelli:** O data dog é orquestrador. Step de orquestrador.

**Renan Santos:** Isso.

**Gustavo Bertolino:** Mas não daria, não daria para pegar. Yeah. alguma coisa da Low application para embutir ali.

  
  

### **00:51:01**

  

**Renato Filippelli:** Datadog ép de orquestrador.

**Gustavo Bertolino:** M.

**Renato Filippelli:** Lap application orchestrator. O escopo dele tá dentro do orchestrator como tá hoje.

**Renan Santos:** Não, mas é que o datadog tem, ele vai ter acesso aos ao log. Ah, entendi. Ele pega log do arquetrador, não log da lápis. Quer dizer,

**Renato Filippelli:** Exato.

**Renan Santos:** tá, então ele não tem mesmo, mas acho que não tem tantos problemas. a gente conseguindo acompanhar pelo fronte ali, pelo ponto spena até que a gente falou, se tiver uma forma de acompanhar no spena e tal, é só para saber volume, enfim, começar a ter outras informações, tá? É volume que eu digo do nosso lado pra gente conseguir investigar,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renan Santos:** pegar bugs, esse tipo de coisa, não analítica, né? Analíticas a gente já conversou que tem como eles identificarem lá, mas acho que a gente precisa também ter uma forma da gente conseguir acompanhar para caso ter algum bug, alguma coisa.

**Mateus Alcova:** Sim, é uma boa.

**Renan Santos:** Vamos conversar daqui a pouco. Então eu vou chegando aqui, eu vou chamar,

**Mateus Alcova:** Acho,

**Renan Santos:** ver se ela consegue falar agora de manhã.

  
  

### **00:51:54**

  

**Mateus Alcova:** acho que o refluxo ele tem um fluxo, né? Tipo, é hub, tela de introdução, refluxo e a tela que ele vai se resolver. Então, acho que faz esse link lá no Mixpan daí também, ô Renan, a gente pode fazer isso também.

**Renan Santos:** Че? Yeah.

**Mateus Alcova:** Eh, e aí, Renato, só uma dúvida, eu fiquei confuso nessa parte que você trouxe, mas o a gente sabe que o step ele é refluxo pelo reference lá. tá retornando no Jason, sabe? Eh, isso teria que tá teria que ter uma flag no log, né?

**Renato Filippelli:** Isso aí tem que ter a regra lá no low

**Mateus Alcova:** Entendi. Aí ele consegue inter match ali no log e aí conta no datadog,

**Renato Filippelli:** applicationor.

**Mateus Alcova:** né? Desculpa, conta no Isso, conta na dashboard,

**Renato Filippelli:** Isso.

**Mateus Alcova:** né?

**Renato Filippelli:** Quem quem disparou os logs hoje é low application orquestrator. Então se precisar de mais algum ajuste seria lá. Aí dependendo do ajuste não faz sentido tá lá. Acho que é mais esse aí de novo, né?

  
  

### **00:52:47**

  

**Renato Filippelli:** A gente sempre cai no mesmo problema.

**Gustavo Bertolino:** Sì.

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** Métricas.

**Marcelo Rodrigues (Marcelinho):** mas cara, se é pra gente tirar métrica, eu acho que é válido. Bota lá, depois a gente tira. É algo simples de fazer, né?

**Renato Filippelli:** Concordo.

**Marcelo Rodrigues (Marcelinho):** A gente só precisa lembrar de colocar na planilha lá depois do remover técnico,

**Renato Filippelli:** Sim.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Mas a gente consegue no redes também, né, cara? Porque o o evento vai ter outra informação, né? O evento que vai pro Red Stat traded lá,

**Renato Filippelli:** Perfetto.

**Renan Santos:** eu conseguiria pegar que tem o campo, conseguiria diferenciar lá, né?

**Marcelo Rodrigues (Marcelinho):** Então você vai ver só o step created,

**Renan Santos:** até pegando exemplo.

**Marcelo Rodrigues (Marcelinho):** né? Mas ele tá propagando todos os dados,

**Renan Santos:** Acho que o Ah,

**Marcelo Rodrigues (Marcelinho):** eu não

**Renan Santos:** então isso que eu não sei se o evento,

**Marcelo Rodrigues (Marcelinho):** lembro.

**Renan Santos:** se a gente propagou no evento, talvez não. Ou a gente poderia já aproveitar agora a gente já vai mexer com evento para mandar pro pro user tracker.

  
  

### **00:53:30**

  

**Renan Santos:** De repente já manda

**Renato Filippelli:** É, a gente não vai, é, não vai mexer em evento.

**Marcelo Rodrigues (Marcelinho):** Вот

**Renato Filippelli:** Hoje a LAP, ela escuta todos os steps com producte equity,

**Renan Santos:** pro

**Mateus Alcova:** Вот.

**Renato Filippelli:** ele chama eh Tagment.

**Vinicius Rodrigues:** Че?

**Renato Filippelli:** Então a inteligência tá dentro da aplicação ali, ele não lê evento, sabe?

**Renan Santos:** mas esse que é o ponto,

**Marcelo Rodrigues (Marcelinho):** os dados do evento,

**Renan Santos:** ó. É o step creator que a gente é o step created que vai ter o campo novo lá,

**Marcelo Rodrigues (Marcelinho):** o dado do ST vai isso.

**Renan Santos:** certo? Eu consigo identificar que é um repro.

**Marcelo Rodrigues (Marcelinho):** Да.

**Ronaldo Dias:** M.

**Renan Santos:** Se o evento de step created tiver de campo pelo evento eu consigo identificar lá no RIDES. Mas só que eu acho que ele não tá hoje, né? Acho que ele não deve ter colocado algum campo que indica

**Marcelo Rodrigues (Marcelinho):** Então esse campo não é novo, tá?

**Renan Santos:** refluxo.

**Marcelo Rodrigues (Marcelinho):** Esse campo não é novo,

**Renan Santos:** Ah, ele já existe, certo? Entendido.

**Marcelo Rodrigues (Marcelinho):** já existe

  
  

### **00:54:11**

  

**Renan Santos:** Tem que só confirmar se ele tá no evento. E aí dá para filtrar tipo pelo valor dele ali,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** né? É, falta daquele som. complica um pouco, né? Enfim, é uma

**Marcelo Rodrigues (Marcelinho):** É, ele é Jon. Mas deixa eu ver se tem.

**Renan Santos:** forma

**Marcelo Rodrigues (Marcelinho):** Qual que era o campo mesmo? Não é operation, é qual que é referency source? Não é ele tá, ele tá fluindo no evento,

**Renan Santos:** isso.

**Marcelo Rodrigues (Marcelinho):** sim. O step V2 aqui tem creator de V2

**Renan Santos:** Ah, boa. Aí eu entendo para ver lá talvez aquela visualização que o Ronaldo tem ali,

**Marcelo Rodrigues (Marcelinho):** tem.

**Renan Santos:** que se eu não me engano a gente pega de lá, né, Ronaldo, dos dados do RIDF,

**Ronaldo Dias:** Oi, desculpa, gente, eu tava no foco de outro tema

**Renan Santos:** aquela aquela visualização que você tem lá de de

**Ronaldo Dias:** aqui.

**Renan Santos:** esteira que a gente tá usando para acompanhar é com dados do RDES,

**Ronaldo Dias:** Aham.

**Renan Santos:** né,

  
  

### **00:54:56**

  

**Ronaldo Dias:** É da do Ridest.

**Renan Santos:** da base dos eventos.

**Ronaldo Dias:** baseado no na estrutura de eventos do

**Renan Santos:** Boa.

**Ronaldo Dias:** Step.

**Renan Santos:** E passa pelo pelo pela IA ali, né, para dar uma ajustada, né?

**Ronaldo Dias:** Hoje não mais, tá? Eh,

**Renan Santos:** Ah,

**Ronaldo Dias:** de início sim,

**Renan Santos:** tá.

**Ronaldo Dias:** o Cloud processava o dado, mas aí eu pedi pro Clou fazer um script que fazia o que ele tava fazendo em JavaScript.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Ronaldo Dias:** Aí o AppScript já faz a magia toda hoje.

**Renan Santos:** Ah,

**Ronaldo Dias:** Hoje não precisa mais o cloud.

**Renan Santos:** então acho que funciona. Tendo manipulação, você consegue pegar o valor do campo, que é um jeito som e e ah,

**Ronaldo Dias:** Sim, se tiver informação no evento, dá para fazer de tudo,

**Renan Santos:** fechou. Então aqui acompanhamento a gente tem como ter ali pela aquele dashboard.

**Mateus Alcova:** Так.

**Ronaldo Dias:** tá?

**Renan Santos:** Front a gente também consegue visualizar com algumas informações. Só passar o evento. Então, o que falta agora é passar o evento pro

**Ronaldo Dias:** Eu só preciso garantir que essa versão,

**Renan Santos:** customer.

**Ronaldo Dias:** esse campo que a gente adiciona no na no evento, ele é novo. Eu não sei se ele tá replicado no headshift.

  
  

### **00:55:54**

  

**Renan Santos:** Não, ele é antigo. É,

**Ronaldo Dias:** Ele é antigo.

**Renan Santos:** não sei qual antigo.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Não sei qual o

**Marcelo Rodrigues (Marcelinho):** deixa eu ver quando é ele foi

**Ronaldo Dias:** Ah, então perfeito.

**Renato Filippelli:** Mas acho que vale verificar,

**Renan Santos:** antigo.

**Renato Filippelli:** porque se é antigo mesmo assim talvez não era

**Marcelo Rodrigues (Marcelinho):** criado isso.

**Ronaldo Dias:** Pode ser que não tenha, tá? Eu só preciso garantir que tenha no

**Renato Filippelli:** replicador.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Ronaldo Dias:** headshift.

**Marcelo Rodrigues (Marcelinho):** É o reference source.

**Renan Santos:** Obrigado.

**Renato Filippelli:** Obrigado.

**Marcelo Rodrigues (Marcelinho):** Eu acho que na verdade tem um mês, será? Não sei que eu que eu não

**Renato Filippelli:** O Renan chegou no estacionamento da casa dele,

**Marcelo Rodrigues (Marcelinho):** lembro.

**Renato Filippelli:** acho.

**Renan Santos:** Ouv.

**Marcelo Rodrigues (Marcelinho):** É o o Vini colocou um mês atrás.

**Renan Santos:** Obrigado.

**Ronaldo Dias:** É, então é antigo. Um mês não é tão antigo,

**Marcelo Rodrigues (Marcelinho):** É, não é antigo não.

**Renato Filippelli:** Eh

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Achei que era mais antigo no evento.

  
  

### **00:56:31**

  

**Marcelo Rodrigues (Marcelinho):** Ele não é antigo. É, é um campo antigo na Lapi, mas no evento é um campo

**Ronaldo Dias:** Pera aí, deixa eu ver live aqui.

**Marcelo Rodrigues (Marcelinho):** novo.

**Ronaldo Dias:** T

**Marcelo Rodrigues (Marcelinho):** Você quer adicionar aí no evento. Tem que tá salvando aí evento do

**Renato Filippelli:** É o evento do Vini.

**Marcelo Rodrigues (Marcelinho):** Vin

**Ronaldo Dias:** Vamos lá. É, qual que é o nome do campo mesmo, gente?

**Marcelo Rodrigues (Marcelinho):** reference source.

**Ronaldo Dias:** Ah, direto do payload,

**Marcelo Rodrigues (Marcelinho):** Mandei aqui direto do payload.

**Renato Filippelli:** Isso.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Isso falta uma vírgula.

**Ronaldo Dias:** Opa. Na verdade não.

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Ronaldo Dias:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** E agora, hein?

**Ronaldo Dias:** Não sei se eu preciso filtrar por autoecot. Fiquei pensando nisso, mas eu acho que não.

**Marcelo Rodrigues (Marcelinho):** Não, acho que diferente. Se tiver não tem nada.

**Ronaldo Dias:** Ah, não, eu preciso ordenar porque se ele tá há pouco tempo,

**Marcelo Rodrigues (Marcelinho):** Existe,

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** mas existe.

  
  

### **00:57:51**

  

**Ronaldo Dias:** Ele

**Marcelo Rodrigues (Marcelinho):** Então, se ele existe, então muito provavelmente tem.

**Ronaldo Dias:** existe.

**Marcelo Rodrigues (Marcelinho):** Ô, boas notícias, hein? Então ele é replicado. É porque na verdade essa réplica aí é automático, não tem réplica de campo porque esse daí é um S3, né? Não é o arquivo S3 que ele imputa aí dentro no red

**Ronaldo Dias:** Sim, mas cara,

**Marcelo Rodrigues (Marcelinho):** shift.

**Ronaldo Dias:** por alguma razão curiosa, eh, por exemplo, o evento da Low Application Updated, created lá, nunca lembro direito, não são todos os campos que estão no esquema do evento que replica aqui, não sei porquê.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Ronaldo Dias:** Ou o Clou fez um depara torto, tá? Porque eu subi o árvore para ele e pedi para ele mapear. E aí teve alguns campos que não existiam no no glue ali, dá um erro, alguma coisa do tipo ali,

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** Ah, deve ter alguma coisa no caminho para filtrar

**Ronaldo Dias:** É, mas pode ser que, sei lá, ele estruturou errado também,

**Marcelo Rodrigues (Marcelinho):** mesmo,

**Ronaldo Dias:** né? As IAS apoiam bastante dessa estrutura do do espectro do head

  
  

### **00:59:05**

  

**Marcelo Rodrigues (Marcelinho):** é, né?

**Ronaldo Dias:** shift.

**Marcelo Rodrigues (Marcelinho):** E ó, galera, a gente tá quase invertendo o número aqui. Ixe, não tem a que tá só top um,

**Ronaldo Dias:** Boa. É,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** todos vão estar nulo ou tem algum que pode? Não vai estar

**Marcelo Rodrigues (Marcelinho):** Hoje não vai ter,

**Ronaldo Dias:** nulo?

**Marcelo Rodrigues (Marcelinho):** pode ter step que venha referency source. Os steps de backofice acho que tem, né? Põe limite um. É, põe not new aí.

**Renato Filippelli:** benefícios já usa. Se tiver algum vai ter de benefício.

**Ronaldo Dias:** Ah, eu tô filtrando autoecot.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que acht tem também, porque o os de backoffice, né, usam para falar qual que é o step,

**Vinicius Rodrigues:** K

**Marcelo Rodrigues (Marcelinho):** não é?

**Mateus Alcova:** E tem um e tem

**Marcelo Rodrigues (Marcelinho):** Qual que é o análises?

**Gustavo Bertolino:** É, mas é para análises, né?

**Mateus Alcova:** M.

**Gustavo Bertolino:** Não tá referenciando o o reason ID ainda, né?

  
  

### **00:59:57**

  

**Marcelo Rodrigues (Marcelinho):** Isso não. Beleza. Mas é só para saber se ficou em, ó,

**Ronaldo Dias:** Tem tem.

**Marcelo Rodrigues (Marcelinho):** se vai, tá vendo?

**Ronaldo Dias:** Então dá para dá para pedir pro pro Cloud ajustar ali o controle. fazer

**Marcelo Rodrigues (Marcelinho):** Só que aí esse reference source tem que ler esse cara,

**Ronaldo Dias:** acontecer.

**Marcelo Rodrigues (Marcelinho):** tentar parciar como Jzon, né? Tipo um trys de Jon. E porque esse daí é outra coisa, né? Você reference sor preenchido assim.

**Mateus Alcova:** Será que precisa mesmo,

**Renato Filippelli:** Não é o ID da análise, gente.

**Gustavo Bertolino:** é o ID da análises,

**Renato Filippelli:** Yeah.

**Mateus Alcova:** Marceline?

**Vinicius Rodrigues:** Да.

**Gustavo Bertolino:** porque aí para cada para cada step que cria uma análise, ele já tem ali pendurado nele, no step o o análisis

**Marcelo Rodrigues (Marcelinho):** Então, mas para a gente quer medir o quê?

**Gustavo Bertolino:** de a gente é aí

**Marcelo Rodrigues (Marcelinho):** Refluxo ou análise?

**Mateus Alcova:** refluxo, eu

**Ronaldo Dias:** Fluxo,

**Gustavo Bertolino:** refluxo vai tá pendurado nele o reason ID.

  
  

### **01:00:44**

  

**Ronaldo Dias:** né?

**Mateus Alcova:** acho.

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** Aí acho que é um pouco

**Marcelo Rodrigues (Marcelinho):** isso é um Jzon. Aí você tem que parcial Jon.

**Gustavo Bertolino:** diferente.

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Mateus Alcova:** Mas precisa, precisa parciar mesmo ou só verificar se a string tem a palavra low application ou campo.

**Marcelo Rodrigues (Marcelinho):** Ah, pode ser também. É verdade.

**Mateus Alcova:** Acho que é, acho que é uma boa.

**Marcelo Rodrigues (Marcelinho):** Pode ser

**Mateus Alcova:** Boa.

**Vinicius Rodrigues:** A gente quer medir o volume de refluxo,

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** não dá. Mas aí para a gente sabe que é refluxo,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** se a tesque foi a quando a gente quando eh no ponto de vista de step, a gente só rejeita, né? E a única a única informação é,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** tá boa,

**Gustavo Bertolino:** a gente não tem uma marcação que individua de fato. A gente tem que de maneira indireta aí pelo reference

**Marcelo Rodrigues (Marcelinho):** Então, mas o fato de ter reason ID não significa que é refluxo,

  
  

### **01:01:25**

  

**Gustavo Bertolino:** source.

**Marcelo Rodrigues (Marcelinho):** pode ser discard, não é? O resonide vai ter instrução.

**Gustavo Bertolino:** Tem esse ponto também.

**Renan Santos:** Quando quando descarta não chega, que a Tes que a gente tá falando aqui é test customer, ela que vai ter o reason. Quando descarta não chega a criar a tesque de customer. Então se existe uma tesca de customer com iso ID, é porque foi refluto.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Essa é a lógica que a gente tá

**Marcelo Rodrigues (Marcelinho):** mas quem Não, mas quem descarta é o orquestrador.

**Gustavo Bertolino:** M.

**Renan Santos:** considerando.

**Marcelo Rodrigues (Marcelinho):** Se ele recebe um reason aí de do motivo discard, aí é a próxima que vai descartar, a próxima step.

**Renan Santos:** Mas ele não vai gerar uma ele não vai gerar uma tarefa de customer se ele descartar, entendeu?

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renan Santos:** Se ele descartar a láp descarta. Não tem teste

**Marcelo Rodrigues (Marcelinho):** mas é que é que o Long Application Reason ID não é exclusivo de customer.

**Renan Santos:** mais.

**Marcelo Rodrigues (Marcelinho):** O backofice também usa esse

**Ronaldo Dias:** Mas se eu tiver um pending,

**Marcelo Rodrigues (Marcelinho):** cara.

**Ronaldo Dias:** quando eu tô criando pending, eu não vou ter o reference source preenchido, no caso de um refluxo.

  
  

### **01:02:17**

  

**Ronaldo Dias:** Aqui foi um rejected,

**Marcelo Rodrigues (Marcelinho):** É que essa estrutura Long Application Reason ID é da análise assistida. Então ele funciona tanto pro backofice,

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** tanto paraa formalização,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** quanto eh indevidamente pelo fato da gente tá usando pro consultor, né? Então, se a gente fizer só um like long application id, a gente vai pegar steps da de análise

**Renato Filippelli:** Hum.

**Vinicius Rodrigues:** M.

**Renato Filippelli:** Não tá fazendo sentido.

**Marcelo Rodrigues (Marcelinho):** backofice.

**Renan Santos:** Teria que ter um filtro por customer É isso.

**Renato Filippelli:** Isso por customer.

**Renan Santos:** Não vejo problema porque o que o que que eu quero medir?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** Eu vou ter uma tarefa de vistoria.

**Marcelo Rodrigues (Marcelinho):** você vai filtrar o tabor.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Ah, desculpa.

**Renan Santos:** vou ter uma tarefa.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renan Santos:** Yeah. que é customer e depois eu vou ter uma dela de novo. Eu sei que ela teve um refluxo daquela de customer específica e faz diferença que a Decops também tem disso, né?

  
  

### **01:03:07**

  

**Renan Santos:** Até porque eu posso ver se a Decofs também tá rodando. É interessante também saber se rodou de novo, né? Eu posso saber que aquela de Becofs também é relacionada a um refluxo. O fato dela ter um ID, por exemplo,

**Marcelo Rodrigues (Marcelinho):** Então não,

**Renan Santos:** acho que não vai atrapalhar a

**Marcelo Rodrigues (Marcelinho):** mas o reason ID, mas o reason ID,

**Renan Santos:** visualização.

**Marcelo Rodrigues (Marcelinho):** lembra que a gente colocou lá? Ele vai apontar para uma razão, né? Aí na razão,

**Renan Santos:** Sim.

**Marcelo Rodrigues (Marcelinho):** lembra que vai tá o cadastro do que fazer? Se eu mando descartar o lead ou se eu mando abrir pendência pro pro comercial entrar em contato?

**Renan Santos:** Certo?

**Marcelo Rodrigues (Marcelinho):** Então a gente pode ser um descarte,

**Renan Santos:** OK.

**Marcelo Rodrigues (Marcelinho):** pode não ser o

**Renan Santos:** Mas é que não faz diferença, cara. Que eu falei, a gente tá olhando a tesque do customer que foi criada.

**Marcelo Rodrigues (Marcelinho):** coiso.

**Renan Santos:** É uma nova tesque customer pendera refluxo, a gente gera uma nova teste de customer.

  
  

### **01:03:55**

  

**Renan Santos:** Eh, se for descarte, descarte, que não vai gerar uma, não vai gerar um refluxo, essa step nunca vai existir. Eu nunca vou gerar uma stepper nova para aquele fluxo ali, né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Eu não, não, não teria,

**Marcelo Rodrigues (Marcelinho):** mas o L application ID vai est no na razão do

**Renan Santos:** ele tá na do custom.

**Vinicius Rodrigues:** Vai o vai tá no referen da tesque de custom.

**Renan Santos:** Isso,

**Marcelo Rodrigues (Marcelinho):** customer

**Renan Santos:** ela pode existir na técnica do backof também, porque hoje a gente tem rejeções que criam tarefas de bef também pode existir e faz sentido

**Vinicius Rodrigues:** Tá

**Renato Filippelli:** Угу.

**Renan Santos:** também.

**Vinicius Rodrigues:** bem.

**Marcelo Rodrigues (Marcelinho):** Ah, a gente quer medir as automáticas, então, refluxo automático que o cliente resolve sozinho.

**Renan Santos:** É o que o que for é não é que ele resolve sozinho. O o fluxo é formalização, vai pegar uma tarefa ali de renda, por exemplo. Aí formalização vai tendenciar a tarefa de renda.

**Marcelo Rodrigues (Marcelinho):** Certo.

**Renan Santos:** O que vai acontecer? A gente vai gerar uma tesque pro usuário,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** uma nova tesque de renda e essa tesque de renda do usuário vai ter um ID.

  
  

### **01:04:50**

  

**Renan Santos:** Aí eu sei que aqui ele é um refluxo porque ele tem um ID preenchido.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** Eh, o cliente conclui,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** ele vai pra formalização de novo. Fluxo normal. Esse aqui vai pra formalização, a gente não tem como identificar, vai ser constru uma nova tarefa a princípio. Aí se ele pode usar o restluxo de novo, esse esse cenário. E a gente tem o cenário de formalização, a análise de formalização, que é aquela tarefa do final da esteira.

**Marcelo Rodrigues (Marcelinho):** Entendido.

**Renan Santos:** Nesse eu posso ter um refluxo que vai pro comercial,

**Vinicius Rodrigues:** M.

**Renan Santos:** aí ele vai um refluxo pro e é o mesmo cenário. Ele vai gerar um rismo também pro comercial. Eu não sei hoje se gera essa mergita, mas ele poderia gerar também. E não deixa de ser um refluxo, só que reflo, refluxo externo. Acho que é isso que diferencia. Ainda não é o automático, tá? do automático. Daí a gente teria um cenário em que eu nem passo por por formalização. Eh, e eu gero reason ID automaticamente, né, por algum sistema, mas esse a gente não tem esse case ainda, tá?

  
  

### **01:05:44**

  

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** É só um ponto, né, que essa estrutura de botar a informação na step, a gente fez para ajudar mais ali a parte do frontend. que precisava dessa informação propagada. Mas quando a gente vai fazer análise, a gente já pode fazer análise em cima direto da do análises, da análise da análise feita, da base de dados análise, porque lá tem lá lá a gente tem informação de qualquer lápis, a gente tem informação de qualquer step, a gente sabe se é se é se é reflow, se é descarted, se é para se é custom, é perdão, se é reflow, se é descarted. Então essa já essa é a fonte mais segura, né? porque ela contém todas as informações.

**Marcelo Rodrigues (Marcelinho):** Então, mas mas não é exclusivo front.

**Vinicius Rodrigues:** E aí lá da Desculpa para te falar,

**Marcelo Rodrigues (Marcelinho):** O o orquestrador também lê, né,

**Vinicius Rodrigues:** não. Sim. É,

**Marcelo Rodrigues (Marcelinho):** para saber o que fazer.

**Vinicius Rodrigues:** mas essa essa propagação a gente fez eh também tem isso, né, para saber se abre ou não. Mas acho que para analítico não seria melhor ir direto na na na base de de de análises, já que ela contém tudo. Por que fazer ah,

  
  

### **01:06:39**

  

**Marcelo Rodrigues (Marcelinho):** É que acho que a gente não tem replicação, né? Se que a treta, não

**Vinicius Rodrigues:** não tem a replicação,

**Marcelo Rodrigues (Marcelinho):** é?

**Vinicius Rodrigues:** mas se tiver talvez seja melhor, tá? Porque lá é a fonte da lá é a fonte da verdade para para isso.

**Marcelo Rodrigues (Marcelinho):** Coleta os dados. Aí cai naquele ponto que eu já falei lá atrás que o ideal é não ter essas réplicas aí, porque senão a galera começa a plugar um monte de coisa. A gente tá fazendo select no banco de dados, tipo a mesma estrutura de banco de dados. Aí eu quero mudar uma tabela, um campo, eu quebro o analític, sabe? Mas enfim, é outra treta eterna aí que é o problema que a gente tem lá de não poder

**Vinicius Rodrigues:** É sim.

**Marcelo Rodrigues (Marcelinho):** refator, lembra o corte? Meleca que era? Você não podia mexer nada no cor, você não quebrava analítics, quebrava toda a visão de funil.

**Vinicius Rodrigues:** Exato. Exato. Eh, eles tinham que consumir uma versão já eh estruturada de outra.

  
  

### **01:07:26**

  

**Vinicius Rodrigues:** A a a tabela tem um formato, mas o que a gente manda para eles é um evento que já independente desse formato, né?

**Marcelo Rodrigues (Marcelinho):** É, o ideal seria isso que isola,

**Vinicius Rodrigues:** Esqueci.

**Marcelo Rodrigues (Marcelinho):** né? Porque se a gente amarra ali dentro,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** putz, tem que ficar depois corrigindo isso aí, costurando essas coisas. Lembra que a gente me fez? A gente gravava no banco de dados do core só porque tinha analítico pirurado e a fonte na verdade não

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** tava mais lá, tava em alto refim.

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** Enfim, aí é o online sendo impactado pelo pela deficiência de BI que a gente tem. Fechou? Mas acho que é isso aí, ó. Então, estamos quase virando aqui na métrica, hein? Ó, a quantidade de contratos pagos de assinatura completed, aliás, né? Assinatura completed. A soma de alertas aqui já tá um pouquinho acima. Só tem 16 aqui contra 14. A gente tá quase virando o jogo.

  
  

### **01:08:28**

  

**Marcelo Rodrigues (Marcelinho):** Mais alerta de contrato do que de bug.

**Ronaldo Dias:** Gente, alguém chegou dar uma olhadinha nesses casos desses alertas de erro de SKS ali que tá pipocando bastante, né? Eu eu tô zero contexto aqui do que é isso. É tema do sniper,

**Marcelo Rodrigues (Marcelinho):** É, tem que tem que olhar isso lá. Era mais de um caso,

**Gustavo Bertolino:** É,

**Ronaldo Dias:** mas acho que é um bom ponto.

**Marcelo Rodrigues (Marcelinho):** Renato. A gente já chegou a ver alguns,

**Gustavo Bertolino:** aí é mais backend, né?

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** olhar LQ ver o que tá acontecendo ali.

**Ronaldo Dias:** É.

**Renato Filippelli:** Ele se resolveu, né? Acho que o importante é isso. Deve ser alguma latência de alguma plataforma. Não temos DLQ no momento. Não tem alerta de DLQ.

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Hum.

**Renato Filippelli:** Mas o sniper tem que olhar.

**Marcelo Rodrigues (Marcelinho):** é consumate,

**Renato Filippelli:** Isso aí é papel do

**Marcelo Rodrigues (Marcelinho):** verdade. Ah, mas tem, tiveram alguns aqui, ó.

  
  

### **01:09:09**

  

**Marcelo Rodrigues (Marcelinho):** Tiveram

**Gustavo Bertolino:** É,

**Renato Filippelli:** sniper.

**Gustavo Bertolino:** mas é de qualquer forma é interessante ver o que caiu no DLQ ali,

**Marcelo Rodrigues (Marcelinho):** quatro.

**Renato Filippelli:** É isso.

**Gustavo Bertolino:** porque pode ser uma coisa.

**Renato Filippelli:** É histórico, né? Eh, o que eu tô dizendo agora não tem nenhuma na

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renato Filippelli:** DLQ.

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** sim. Isso é isso aqui a visão semana passada.

**Renato Filippelli:** Teve os problemas ali de A7 V1, V0. Fresh low top up.

**Marcelo Rodrigues (Marcelinho):** Já tá corrigido, né? É, o único que tá pendente é esse aqui,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ó. Rota duplicada. A gente precisa caçar. Aí acho que a gente só vai conseguir pegar quando a gente melhorar essas métricas aí de fronte, né?

**Vinicius Rodrigues:** Mas a Mariana já tá trabalhando nisso, inclusive, né? comentou na dele.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Verdade.

  
  

### **01:09:48**

  

**Marcelo Rodrigues (Marcelinho):** Ela conseguiu identificar já um um caso, né,

**Gustavo Bertolino:** É, ela tá cercando os casos para que esse esse alerta não pipoque mais,

**Marcelo Rodrigues (Marcelinho):** de

**Gustavo Bertolino:** né? Então ela tá atuando justamente num num cenário problemático que envolve rota complicada.

**Marcelo Rodrigues (Marcelinho):** é que eu achei que a gente não tinha identificado aí num lead de exemplo para ver para entender, mas ah, show de bola. Fechou. Acho que é isso aí. Os alertas aumentando é por causa dos contratos fechados. Notí.

**Vinicius Rodrigues:** Aí um ponto e na na dele o Mat tava comentou, né, que ele tá atuando ali para entender os erros 500 de pricing de que não encontra uma uma condição pro cliente, né, que é interest rate, cara. Eh, lembrando que isso é uma coisa que pode acontecer mesmo, tá? Isso eh quando a gente inverteu a ordem do que é da estra antiga, né, que é lá primeiro a gente verificava se tinha uma condição para depois rodar análise de crédito. Aqui a gente deu invertida, né? A gente roda análise de crédito e a gente já sabe que hoje pode ser que mesmo aprovado ele não tem uma oferta.

  
  

### **01:10:52**

  

**Vinicius Rodrigues:** Eh, era 400. Ah, tá.

**Renato Filippelli:** Não,

**Vinicius Rodrigues:** Achei que era Ah,

**Renato Filippelli:** isso que você tá falando é a price devolve 400 alguma coisa e não 500.

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** boa. É o que eu vi

**Renato Filippelli:** Talvez falta mapear no BFF ou no BFF ele ele solta no front

**Vinicius Rodrigues:** 500.

**Renato Filippelli:** ele solta 500,

**Vinicius Rodrigues:** É provável que seja,

**Mateus Alcova:** M.

**Vinicius Rodrigues:** mas como é? Tá, tá a mensagem lá de TR de Rate,

**Renato Filippelli:** mas

**Vinicius Rodrigues:** acredito que seja isso mesmo, tá? 400 pro back e 500 pro.

**Marcelo Rodrigues (Marcelinho):** É, mas é acho que a gente tinha que mudar então realmente.

**Vinicius Rodrigues:** Mas é algo

**Marcelo Rodrigues (Marcelinho):** Mas aí tem que olhar o error code para ter certeza, né?

**Renato Filippelli:** na prática,

**Vinicius Rodrigues:** sim.

**Renato Filippelli:** na tela, ele não deveria tomar esse erro porque ele passou pro parcing já. Então, se se tá diferente em proposal plan versus proposal choise,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** pode ter algum alguma consistência de fato.

  
  

### **01:11:37**

  

**Vinicius Rodrigues:** Propos garante que ele vai ter pelo menos alguma condição.

**Renato Filippelli:** Exato. É, esse é o propósito

**Vinicius Rodrigues:** Garante?

**Renato Filippelli:** dele.

**Vinicius Rodrigues:** É uma pergunta. É, é, é. Ele garante de que forma? Como é que que que a gente faz exatamente lá? Já até esqueci.

**Renato Filippelli:** ATI do front do propós

**Marcelo Rodrigues (Marcelinho):** a gente filtra, a gente filtra só as permitidas e a gente fala assim:

**Renato Filippelli:** Шайс.

**Renan Santos:** A

**Marcelo Rodrigues (Marcelinho):** "Deu vazio, deu vazio, então não tenho proposta K. para você e eu dou um

**Vinicius Rodrigues:** Ah, então se é se se é o mesmo,

**Marcelo Rodrigues (Marcelinho):** rejected.

**Vinicius Rodrigues:** inclusive entra até naquele naquele último ajuste que o que o Edu fez, né, para filtrar lá os brindadores. Se é a mesma pi Ah, tá

**Marcelo Rodrigues (Marcelinho):** Isso é o o na verdade o ajuste foi nessa etapa aí de para ver a

**Vinicius Rodrigues:** ótimo.

**Marcelo Rodrigues (Marcelinho):** oferta aí para ver o como é que chama o esqueci o nome o isso proposo para ver se ele tem

**Vinicius Rodrigues:** propos para

**Marcelo Rodrigues (Marcelinho):** um plano.

**Vinicius Rodrigues:** ele.

**Marcelo Rodrigues (Marcelinho):** Então ele ajustou esse filtro para ele parar de olhar só algumas e olhar tudo que mandar.

  
  

### **01:12:26**

  

**Marcelo Rodrigues (Marcelinho):** Ele só vai trazer as que são válidas mesmo. Ah, essas daqui são válidas. Se não tiver nenhuma, deu array vazio, ele dá um rejected de

**Vinicius Rodrigues:** Ah, tá interessante.

**Marcelo Rodrigues (Marcelinho):** descartado.

**Vinicius Rodrigues:** É,

**Renato Filippelli:** Mas o Edu não subiu nisso,

**Vinicius Rodrigues:** então.

**Renato Filippelli:** não. Tá pendente a PR dele ainda.

**Vinicius Rodrigues:** Ah, tá. Ainda

**Marcelo Rodrigues (Marcelinho):** Tá vendente. Ele tinha subido, pé.

**Vinicius Rodrigues:** tá.

**Renato Filippelli:** Não, essa aqui,

**Marcelo Rodrigues (Marcelinho):** Até corrigi o negócio em frud

**Renato Filippelli:** ó.

**Marcelo Rodrigues (Marcelinho):** agora.

**Renato Filippelli:** Mandei uma PR aqui. Não sei se é disso que vocês estão falando.

**Vinicius Rodrigues:** Ah, não. A, essa aqui já é outra.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** A dele eu lembro que ele meou que a dele ele passou,

**Marcelo Rodrigues (Marcelinho):** é.

**Vinicius Rodrigues:** ele só melhorou o filtro, né? Porque a a gente estava filtrando só dois limitadores com com o que ele fez, qualquer limitador que é que é ultrapassado ali, né?

  
  

### **01:13:07**

  

**Vinicius Rodrigues:** Eh, a proposta deixa de ser retornada, mas é bom é bom ponto. Se proposal play, então tá tá aceitando, deveria ter na tela de oferta,

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Um ponto que até tinha comentado com MAT é qual a data de referência que a gente tá usando. É a venda LAP. Isso que eu não lembrava

**Vinicius Rodrigues:** Mas é, mas eh mas é aqui é porque tem dois problemas aqui, né? É porque tem eh eh o problema é ele passa para proposal play e

**Marcelo Rodrigues (Marcelinho):** porque

**Vinicius Rodrigues:** logo em seguida já não tem nada na tela de oferta. Ou é um lead que passou pro proposal play, ficou lá ocioso e voltou um tempo depois e já não tinha mais oferta na tela de oferta.

**Marcelo Rodrigues (Marcelinho):** não, mas não existe isso,

**Vinicius Rodrigues:** Porque ex pode

**Marcelo Rodrigues (Marcelinho):** porque se ele não mudou o rating,

**Vinicius Rodrigues:** existir,

**Marcelo Rodrigues (Marcelinho):** a tabela, você não apaga a tabela histórica.

**Vinicius Rodrigues:** não digo assim e a gente o leit é criado, passa por propos oferta,

**Marcelo Rodrigues (Marcelinho):** Certo,

**Vinicius Rodrigues:** então vou deixar seguir eh o o ladit que já chega na tela de oferta e escolhe alguma coisa, é o eh a chance de ter de ter algum impacto aqui é muito pequena pela data de referência porque fez segundos

  
  

### **01:14:12**

  

**Marcelo Rodrigues (Marcelinho):** isso então,

**Vinicius Rodrigues:** depois.

**Marcelo Rodrigues (Marcelinho):** mas ele não deveria ser definido a data de escolha.

**Vinicius Rodrigues:** Agora pro Não,

**Marcelo Rodrigues (Marcelinho):** Aí tinha que ser a data de criação da LAP.

**Vinicius Rodrigues:** já hoje hoje já é a data de criação da Lap.

**Marcelo Rodrigues (Marcelinho):** Então se a data de criação da app então funciona, porque independe se ele selecionar agora ou amanhã ou depois,

**Vinicius Rodrigues:** Não.

**Marcelo Rodrigues (Marcelinho):** a data de referência é sempre aqui atrás. Ele não vai pegar a data atual, mesmo que se alguém trocar lá e ah, não tem mais taxa agora. Na tabela nova não tem mais taxa, mas ele tá olhando a tabela antiga da data de criação da LAP. É,

**Vinicius Rodrigues:** Tá certo.

**Marcelo Rodrigues (Marcelinho):** é um freeze, né? Ele faz um freeze.

**Vinicius Rodrigues:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** A data de referência existe para cinha do tempo a promessa que foi dada pro cliente.

**Vinicius Rodrigues:** E a gente consegue e Price consegue cumprir isso por quanto tempo? Ah,

**Marcelo Rodrigues (Marcelinho):** Eterno.

**Vinicius Rodrigues:** pela eterna.

**Marcelo Rodrigues (Marcelinho):** Acho que não tem um limite aí.

**Vinicius Rodrigues:** Quem quem é quem define o tempo,

  
  

### **01:14:57**

  

**Marcelo Rodrigues (Marcelinho):** Aleluja.

**Vinicius Rodrigues:** o ciclo de vida de um leídia é a, então que no nosso caso é 7 dias,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Mateus Alcova:** Por isso que será bom a gente ver o que data a gente tá enviando mesmo,

**Vinicius Rodrigues:** Entendi.

**Mateus Alcova:** né, como referência, né? Imagina.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Alguém consegue me ajudar com isso? Acho que é no Deixa eu ver.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** Posso te ajudar, ô Mateus?

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** D uma olhada.

**Marcelo Rodrigues (Marcelinho):** É assim, o único ponto plausível é esse. A não ser que de alguma forma alguém alterou lá na política ou rating. Será que alguma outra política foi lá e mexeu no rating? sobrecreveu, porque tem aquela treta também, né? Quando consulta, ele consulta via LAP ID. Todo mundo que tá com aquele end point lá, que eu acho super esquisito, você consulta lá via LAP ID me dá os outputs.

  
  

### **01:15:41**

  

**Marcelo Rodrigues (Marcelinho):** E aí se eu rodo uma política nova que dá o mesmo nome de output, ela sócreve.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Pode ser alguma treta aí também dele mudar o o perfil de risco. Alguma outra política rodou mais paraa frente, mudou o perfil de risco e aí pô não tenho mais na tabela porque esse perfil de risco não

**Ronaldo Dias:** Что?

**Marcelo Rodrigues (Marcelinho):** tinha para essa mesmo que a data de referência a mesma não tem o mesmo perfil de risco. Então é uma das duas coisas que aconteceu aí. E e bom ponto, eu não tinha lembrado isso. Como tem a outra, ele devia filtrar antes aí, ou pelo menos ia dar erro na nessa aí de de propos plano.

**Vinicius Rodrigues:** пропоз

**Marcelo Rodrigues (Marcelinho):** Isso pelo menos erro ia dar, entendeu? Se a gente não tratou esse 400 aí e não ia avançar.

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** Eh, assim, pode acontecer esse tipo de coisa, tá? A gente tem que ficar esperto isso também. E aí, se a gente coloca essa regra ali, rejeita o propos. Eh, cara, se alguém erra a mão lá e esquece de fazer retroativo, tinha um negócio desse, fazer o preço retroativo.

  
  

### **01:17:02**

  

**Marcelo Rodrigues (Marcelinho):** Se eles esquecem de fazer o preço retroativo, a gente vai ter um aumento no drop em propos plan.

**Vinicius Rodrigues:** retroativo seria exatamente o

**Marcelo Rodrigues (Marcelinho):** Porque imagina,

**Vinicius Rodrigues:** quê?

**Marcelo Rodrigues (Marcelinho):** eu cheguei aqui e coloquei um perfil novo. Toda vez que cada que a pessoa isso aí já é uma coisa interna que eu tô falando lá do time de pricing lá de versificação, não é nem pring exatamente, é o time ali de negócio, né? Eh, eles vão lá e cadastram uma, ó, criei um perfil novo, só que eles têm que lembrar de colocar precificação retroativa das datas lá para trás, porque se ele esquece eh e por algum motivo tem um recompute lá de alguma política, tal, que teve algum refluxo, ele recomputa e não vai ter a data lá, porque a data de criação No.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** lá para trás, entendeu?

**Gustavo Bertolino:** Porque ele sobrescreveu o perfil de risco,

**Marcelo Rodrigues (Marcelinho):** A data de referência.

**Gustavo Bertolino:** né? Ele colocou o novo e não deixou o que tava antigo para essas datas, esses recortes anteriores. É isso, né, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Exatamente.

  
  

### **01:18:08**

  

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** E pelo

**Gustavo Bertolino:** ele bate lá, ele bate lá o antigo, né? O lead antigo.

**Marcelo Rodrigues (Marcelinho):** menos

**Gustavo Bertolino:** Ah, ele ele vai fazer o cálculo. Poxa, o perfil de risco não tá aqui porque o recorte dele, a data prometida, ou a o a data de referência é essa aqui, né? Poxa, o perfil de risco mudou, então não vou calcular mais para você. Aí é basicamente esse o problema,

**Marcelo Rodrigues (Marcelinho):** exatamente. Era o que acontecia na esteira antiga.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Na nova talvez não aconteça, porque a gente não tem refluxo ainda, né? Tem reprocessamento de análise de crédito, por exemplo.

**Gustavo Bertolino:** É uma coisa que pode ocorrer mesmo.

**Vinicius Rodrigues:** Sim, mas acho que eh acredito que eles devem ter alguma marcação,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** né? Porque a primeira vez que você eh faz uma um uma simulação, qualquer coisa, se é o se é a primeira vez, tem que registrar, né, a aquele identificador externo usado, que hoje é a nossa hoje é a LAP e qual que foi a o perfil, né, naquele momento, que ele não ele não deve se alterar com o tempo, né, correto?

  
  

### **01:19:04**

  

**Vinicius Rodrigues:** Seria

**Marcelo Rodrigues (Marcelinho):** Então depende, né? Se você rodar de novo a análise de crédito, ó, deu alguma zica que eu tenho que mexer,

**Vinicius Rodrigues:** isso.

**Marcelo Rodrigues (Marcelinho):** eu rodo análise de crédito. Aí dependendo do lado de como tá, se ele vai rodar análise de crédito, ele pode reenquadrar o cliente, perfil de risco do cliente. Então ele vai mexer no output.

**Vinicius Rodrigues:** Você não tô entendendo. É, é para quando quando ele passa para análise de clash é para reenquadrar ou não ou não é para reenquadrar?

**Marcelo Rodrigues (Marcelinho):** Se eu reexecutar análise de crédito, deveria reenquadrar.

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** Essa é a regra, pelo menos na esteira antiga. Por isso que a gente tem que tomar cuidado com reanalisar o crédito, porque ele vai tomar como base a foto atual do cliente. Ele pode ser que agora, meu amigo, não tem mais oferta para você.

**Vinicius Rodrigues:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Mas é que na esteira atual a gente não tem isso, né? Então, eh, teoricamente, mas eu não tenho visão do de quem mais altera isso aí.

  
  

### **01:19:43**

  

**Vinicius Rodrigues:** Sì.

**Marcelo Rodrigues (Marcelinho):** Eu não sei se tem alguma política no meio do caminho que a gente vai lá e reclassifica. Isso que isso que dói, tá? É uma caixa preta. Quem tem é o time de motores, a gente fica no escuro aqui. A gente não sabe, não tem um mapeamento do que que altera essa política aqui. Quando eu rodo, o que que ela pode me alterar? Não sei.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aí fica difícil a gente analisar.

**Vinicius Rodrigues:** Do ponto de vista da comunicação entre entre a gente e Price não tem nenhuma flag, nenhum nenhuma informação adicional ali que reprocessou, né? Mas por baixo dos panos pode ter alguma coisa acontecendo ali que dê esse indicativo aí.

**Marcelo Rodrigues (Marcelinho):** É assim, ainda que a men do nosso lado é que eles não mexem na lap, né? Então a gente consegue olhar no código ali se o output tem o output plugando na lap de volta esse valor, mas a gente não tem a visão do outro que é automático, que é de pricing, que o output da política por si só, o output colocado lá, eu não preciso nem ter mapeado aqui para gravar em LAP em lugar nenhum, porque já vai naquela comunicação.

  
  

### **01:20:46**

  

**Marcelo Rodrigues (Marcelinho):** Por isso que eu falei, galera, vamos mudar a abordagem, vamos colocar no análises lá dentro da LAP, porque aí fica óbvio na Lap tudo que tá acontecendo fica registrado, não fica esse negócio subentendido que uma coisa Yeah.

**Vinicius Rodrigues:** Yeah.

**Marcelo Rodrigues (Marcelinho):** e matar outra, entendeu? A gente consegue ver no histórico da Lap até fazer debug disso.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Sen não tem que ficar caçando logo em 1000 sistemas diferentes ali.

**Vinicius Rodrigues:** Muito bom.

**Marcelo Rodrigues (Marcelinho):** Passou de uma semana já era também. Enfim, é tanta coisa pra gente ver, né? Vamos escolher um aí, né?

**Renan Santos:** Aproveitando que estamos aqui, pô, agora que eu tô OK, já tô em casa, tô no celular aqui no meu time. Eu vou vou para PC aqui se a gente for continuar, mas eh eu sobre aquele esquema que a gente falou do Campou, tá? Eu confirmei aqui, eu já tinha atualizado a tesc, então tá disponível a história lá, tá? Eu vou mandar o link no canal pra gente puxar eh para refinar aí, tá? Só pra gente fazer um refém junto ali, porque a minha sugestão lá para ela na trad is underg reflow, não sei se é o melhor nome pra gente enviar, tá, pro customer, apesar de ser o que ela precisa saber, se é um refluo, tá?

  
  

### **01:21:53**

  

**Renan Santos:** A gente valida ali certinho se o campo é um buleano mesmo que precisa mandar para lá por enquanto, não tem que mandar nenhuma informação adicional, só esse bulion já resolve e a gente já consegue tratar a comunicação lá, tá? Eh, em paralela, vou tentar chamar ela aqui para ver se ela consegue priorizar, porque como é só ela lá no time, não sei bem como é que tá os corpo dela para ver se a gente consegue fechar hoje esse ajuste da comunicação, eh, porque isso vai travar a gente aqui pro Detroide, né? Então, vou enviar o link da Tesc ali. Não sei quem que poderia puxar aí agora. Eh, apesar de ser na lap, acho que não é tão complexo lá, cara. Acho que até legal, considerando que você vai estar de sniper essa semana, por mais que você não seja uma técn ali, mas acho que é algo que você pode puxar ou o Vini, que o Vin ainda tá vai esperar reão das duas pra gente confirmar,

**Mateus Alcova:** Sì.

**Renan Santos:** tá? Também uma opção, tá? Acho que o Vin até melhor. Desculpa, Mateus, porque eu te mandei um arroba agora, já já tô te aproveitando como sniper, tá? Para investigar um bug lá.

  
  

### **01:22:48**

  

**Renan Santos:** Eu marquei você numa card ali de do canal do Rollout lá, tá? sobre aquele probleminha de formalização. Rolou de novo mesmo e a gente não conseguiu identificar ali, até mais para ver se é um bug, se não é. Acho que daí o Vini puxa essa do da lapata do

**Mateus Alcova:** Perfeito.

**Renan Santos:** evento.

**Vinicius Rodrigues:** Beleza.

**Mateus Alcova:** Já tô investigando aqui,

**Vinicius Rodrigues:** Yeah.

**Mateus Alcova:** cara. M.

**Renan Santos:** О.

**Marcelo Rodrigues (Marcelinho):** Deixa então. Acho que f Ah, fala aí.

**Ronaldo Dias:** Eu ia perguntar, mas acho que o o Renato tá aqui ainda.

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** Não.

**Gustavo Bertolino:** já dele.

**Ronaldo Dias:** Saiu, né? Eh, eu acho que o campo que ele passou não existe no evento, não tá mapeado no events, no último esquema, pelo menos eu tenho.

**Renan Santos:** Yeah.

**Ronaldo Dias:** O mais próximo disso é um, cadê? Opa, deposit account. É o mais próximo que eu tenho no evento relacionado a dados bancários. Alguém manja desse ponto aqui, galera? Senão eu vejo a depois aí

**Vinicius Rodrigues:** Ah, boa.

  
  

### **01:23:53**

  

**Marcelo Rodrigues (Marcelinho):** Позитив.

**Ronaldo Dias:** do Pix.

**Vinicius Rodrigues:** É que ah,

**Ronaldo Dias:** Eu joguei aqui sem falar o que que era. Tá, foi mal. Oh.

**Vinicius Rodrigues:** É, mas eu acho que ainda não foi replicado mesmo, tá? Pro evento não, tá?

**Gustavo Bertolino:** Pode ser,

**Ronaldo Dias:** Ah,

**Gustavo Bertolino:** pode ser a questão do doamento mesmo.

**Ronaldo Dias:** então eu não tenho como

**Vinicius Rodrigues:** Acho que não,

**Ronaldo Dias:** pegar.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** ainda não teve utilidade assim, né? essa informação tá chegando pelo pelo evento,

**Marcelo Rodrigues (Marcelinho):** É, cara, ó, isso que tá me preocupando, viu, Ronaldo, que cada vez que a gente fica engrossando o evento, é mais bytes para todos os backends, todas as nossas impras, só por causa da dessa deficiência que a gente tem,

**Ronaldo Dias:** Exato.

**Marcelo Rodrigues (Marcelinho):** cara. Sei lá, eu tô sentindo tá desamparado do ponto de vista de aqui, bi

**Ronaldo Dias:** Eh, talvez eu veja com o Zé, até para simplificar a análise aqui,

**Marcelo Rodrigues (Marcelinho):** assim.

**Ronaldo Dias:** na esteira antiga, ele provavelmente ele deve ter esse dado. É que lá não, sei lá, lá não vai ter validação de Pix, né? Mas eh qual que é a concentração de tipo de conta que a gente usa de Pix? Talvez ele consiga pegar isso.

**Marcelo Rodrigues (Marcelinho):** Percentual, né? Quem mais usa conta e quem usa

**Ronaldo Dias:** É de quem não é de quem usa Pix.

**Marcelo Rodrigues (Marcelinho):** Pix?

**Ronaldo Dias:** Qual é o tipo de chave Pix que usa?

**Marcelo Rodrigues (Marcelinho):** Ah, tipo de chave, né?

**Ronaldo Dias:** Porque no nosso só tem Pix,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Ronaldo Dias:** Esse é o ponto que eu queria bater, mas boa, turma, eu preciso fugir que eu tenho que participar da daily de contracts.

**Marcelo Rodrigues (Marcelinho):** Ver,

**Ronaldo Dias:** A gente teve um bop na sexta-feira ali em benefícios. Não foi culpa nossa, mas acho que a gente podia ter um guard reio a mais ali. Eu queria sugerir para eles lá. Falou aí, galera.

**Gustavo Bertolino:** Bom,

**Marcelo Rodrigues (Marcelinho):** valeu, pessoal.

**Renan Santos:** Valeu,

**Marcelo Rodrigues (Marcelinho):** É mais um.

**Gustavo Bertolino:** Valeu,

**Renan Santos:** mais

**Mateus Alcova:** Galera

  
  

### **A transcrição foi encerrada após 01:25:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr