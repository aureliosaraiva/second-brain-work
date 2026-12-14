# **ð Observações**  

 set. 30, 2026

## **Introdução ao produto de Home Equity**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Introdução ao produto de Home Equity](https://calendar.google.com/calendar/event?eid=NzliMGtoc2ZiZ2t2cnMwN3Fmc204a2VlcDUgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?usp=drive_web&tab=t.554i0m5eyjrk) [Gravação](https://drive.google.com/file/d/1g9vFFU5wQ63ybZL0Oqs-EJlY6GF9WjW9/view?usp=drive_web) 

  
  

### **Resumo**

Revisão da esteira e alinhamento estratégico com definição de escopo inicial para o quarto trimestre.  
  
**Esteira de Home Equity**  
Apresentação da visão macro da esteira, fluxo de pré-qualificação e etapas de processamento e vistoria.  
  
**Escopo do Trimestre**  
Discussão sobre a proposta de arquitetura e limitação do escopo inicial para o quarto trimestre.  
  
**Planejamento e Refinamento**  
Planejamento das atividades da próxima semana com foco na segmentação de público e infraestrutura base.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação pendente do escopo de entrega** A definição do escopo de entrega inicial cobrindo até a etapa de oferta requer validação com os stakeholders de produto.

  

## **Alinhada**

  - **Escopo de Q4 limitado até laudo** O escopo de entregas do Q4 foi definido para encerrar na etapa de laudo, realizando o transbordo para a esteira antiga nas fases seguintes.
  - **Priorização de necessidades de negócio** O desenvolvimento de novas arquiteturas deve priorizar as necessidades de negócio em vez de replicação estrita do legado.
  - **Foco inicial em infraestrutura e esteira base** O desenvolvimento inicial deve concentrar-se na estruturação da esteira base e infraestrutura em vez de telas.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Organizar Alinhamento de Equipe: Agendar uma sessão de alinhamento com o time para definir os combinados de trabalho, horários de reuniões diárias e a estrutura do board.
  - \[Ronaldo Dias\] Validar escopo: Validar com as partes interessadas o escopo de entrega do trimestre para o projeto de Home Equity.
  - \[Ronaldo Dias\] Agendar reunião técnica: Organizar uma sessão de alinhamento para detalhar o nível sistêmico da esteira, focando na criação de leads no Camunda.
  - \[Vinicius Rodrigues, Gustavo Akira Uekita\] Analisar código: Pesquisar e estudar a base de código para entender os fluxos atuais necessários para o desenvolvimento do novo projeto.
  - \[O grupo\] Mapear dados: Identificar quais informações e campos da esteira de Home Equity já estão representados na plataforma atual.

  
  

### **Detalhes**

  - **Organização Inicial da Equipe e Apresentações**: Ronaldo Dias orientou sobre a criação de canais no Slack e mencionou que Renan Santos realizará posteriormente um alinhamento de equipe (team build) para definir horários de daily e a estrutura do board ([00:04:21](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.nga0qdwk42gt)). Olívia Gabardo apresentou-se, destacando a atuação como gerente de produto (PM) na frente de KT de home desde maio do ano anterior ([00:01:20](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.bk04a9n9e43h)). Raul Sobota relatou possuir cerca de 8 anos de experiência no produto Home Equity desde 2018, enquanto Érica Miwa Takahama atua junto com Raul como product design, focando em componentes e backoffice, dividindo a arquitetura com Raul, que concentra o foco na experiência ([00:02:15](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.2uznu8552t57)).
  - **Visão Macro da Esteira de Home Equity**: Ronaldo Dias apresentou uma visão macro estruturada em três raias: experiência do cliente, sistêmica e backoffice ([00:05:28](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.5ns6gyhht5j6)). A criação de leads ocorre por múltiplos canais, como formulário de lead (lead form), portais e API de parceiros, MDO e aplicativo, convergindo para a área de acquisition que repassa a demanda para a unidade de negócios (BU) ([00:06:35](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.jjwkunh3ylsf)).
  - **Fluxo de Pré-Qualificação e Modelo de Probabilidade**: Na experiência do cliente, após o lead form e durante o carregamento de entretenimento, executa-se a pré-qualificação (PQ) por meio de critérios no crivo (criterience), sem utilizar a ferramenta decision na esteira antiga ([00:07:50](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.box70xwcbypy)). Em seguida, ocorre a verificação de autorização no Banco Central (Bassem/Bassem Alfs) e aciona-se um modelo de ciência de dados chamado OP (probabilidade de originação), que gera um escore de zero a um para determinar a chance de fechamento do contrato ([00:08:44](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.hhlq5rr183op)). Esse escore é altamente assertivo e utilizado prioritariamente para priorização de atendimentos, cortes de experiência ou direcionamento para refluxo ([00:09:39](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.snsz5vuzq7vs)).
  - **Processamento Automático e Métricas de Tempo**: O processamento prepara o cliente para a análise de crédito garantindo dados e autorizações, ocorrendo predominantemente de forma automática no lead form ([00:10:51](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.qfb44zwtpkbf)). O cálculo de renda presumida roda na BU consultando o renditas e a PH3A, alcançando cerca de 20% dos casos em home, enquanto o restante exige comprovação manual ([00:11:55](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.u9guyto9u27c)). O motor de crédito (credit experience) apresenta taxa de aprovação entre 80% e 85% com base nas informações fornecidas na criação do lead ([00:12:56](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.lrb8jf9kqdk9)). A tela de oferta exibe o valor máximo aprovado com base nos dados fornecidos, permitindo o uso de uma calculadora secundária ([00:13:55](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.eahdb451qy5k)). O tempo medido pelo P50 para visualizar a oferta é de 4 minutos (reduzido de 6 minutos anteriormente), gerando atrito e quedas na conversão, o que evidencia oportunidades de otimização para encurtar esse período ([00:14:56](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.xajcnfi23cpv)).
  - **Análise de Gargalos e Chamadas Externas**: Olívia Gabardo comentou sobre o estudo realizado no Confluence indicando que boa parte do tempo decorre de chamadas a serviços externos e validações duplicadas, a exemplo do perfilamento (profiling) executado múltiplas vezes ([00:17:49](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.ooiee937uu3d)). Ronaldo Dias destacou que o modelo OP consome cerca de 28 segundos, mas não precisa ser executado antes da oferta se não houver atuação humana prévia, permitindo economizar tempo ou rodar em paralelo ([00:20:15](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.w5v0nejd9fe8)).
  - **Etapa de Vistoria e Coleta de Documentos**: Os clientes que decidem avançar passam para a etapa de vistoria (laudo), exigindo documentos como RG, matrícula do imóvel, CND de condomínio e capa de IPTU, cujos três últimos podem ser obtidos internamente para acelerar o processo ([00:22:14](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.jzsk0mm74l9n)). O time de inteligência operacional atua nos casos em que o envio falha ou há confusão documental, sendo que a escolha da oferta serve como gatilho para a distribuição e atendimento por consultores comerciais ([00:23:18](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.7ru15fh2in8b)). Olívia Gabardo relatou um problema no CRM em que clientes sem interação prévia com a tela de oferta ficavam presos em um loop ao serem direcionados para a página de documentação ([00:25:46](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.6jojuzshw61v)).
  - **Tratamento de Cônjuges e Validação no Banco Central**: Para clientes casados, há a necessidade de preencher os dados do cônjuge, que pode opcionalmente compor renda na operação ([00:26:51](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.sfza2xl9x3ol)). O aceite do Banco Central (Bassem) para o cônjuge pode ocorrer por meio de ligação telefônica gravada (modelo fonado) ou por pré-execução da validação cadastral seguida pelo envio de um link via WhatsApp para autorização automática ([00:27:56](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.x36d4cocjzq)).
  - **Tipos de Vistoria e Funcionamento do AVM**: O processo de laudo possui três tipos de vistoria: AVM (vistoria automática para apartamentos utilizando o fornecedor SoftM e dados da matrícula e IPTU), vistoria remota (chamada de vídeo guiada com parceiro) e vistoria presencial (com representante da Creditas indo ao local) ([00:30:15](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.bjl7qqaldkqz)). O AVM funciona por meio de uma planilha Google App Script rodando React acoplada a uma API ([00:33:55](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.f4ndbx4uz46t)).
  - **Pós-Laudo, Análise de Crédito e Etapa Jurídica**: Após a vistoria, valida-se a renda e executa-se o motor de crédito pós-laudo, que representa cerca de 20% dos casos, enquanto o restante depende de análise manual realizada por uma aplicação desktop legada em Python chamada Analisador ([00:35:20](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.65p1ory6t0gt)). Em paralelo, roda o fluxo no Camunda e a etapa jurídica, que é complexa e engloba um motor de certidões em low code no Make, uma pasta jurídica com checklist de documentos gerenciada por backend, além de análises e confirmações de valores ([00:37:26](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.3mlv4a96qc0d)).
  - **Formalização, Bancarizador e Emissão de Contratos**: A formalização ocorre fora do Camunda utilizando o Pipefy (ferramenta baseada em Kanban/Trello) ([00:40:52](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.gwq8438sxmhz)). O time de formalização verifica documentos, insere dados sobre o regime de casamento e cartórios, e gera uma minuta rascunho enviada ao bancarizador Oxi (anteriormente chamado de CHP, empresa associada à Creditas) ([00:41:55](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.4phrnkkwnbbx)). Oxi emite o identificador de contrato (CCI), após o que se emite a minuta final para assinatura digital via provedores como Valide, seguida de registro em cartório (protocolo/alienação) e desembolso, incluindo a modalidade de pagamento em protocolo de 75% do valor financiado para uma parcela dos clientes ([00:43:04](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.hwp07dm8x798)). O contrato é gerado no sistema legado Minutador (desenvolvido em uma versão antiga de Electron JS), havendo integração posterior com o servicing e MDO ([00:45:18](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.htslxussyag)).
  - **Proposta de Escopo para a Nova Esteira no Quarto Trimestre**: Ronaldo Dias e o time discutiram a proposta de arquitetura para a nova esteira de Home Equity no quarto trimestre, sugerindo limitar o escopo inicial até a etapa de laudo e transbordar para a esteira antiga na parte de contratos devido à alta complexidade ([00:56:17](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.fddpzla5u4ym)). Erika Miwa Takahama e Raul Sobota debateram aspectos sobre a adição de múltiplos participantes, cônjuges, comprovação de renda e relações com Pessoas Jurídicas (PJ), que também passam por análise em home equity ([00:52:05](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.wlf0bh1e1fzm)). Por fim, avaliou-se a manipulação de instâncias no Camunda e a necessidade de rever o tarefador de home que contém uma lista extensa de tarefas ([00:57:36](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.3dxnnw9me3ga)).
  - **Tarefas Jurídicas e Abordagem Sistêmica Inicial**: Ronaldo Dias apontou que existem muitas tarefas jurídicas que podem representar um grande obstáculo para o avanço do projeto no próximo ano, sugerindo focar inicialmente na resolução até a etapa de laudo com o apoio das equipes de control, trust e C-Jus. Em resposta, Renan Santos comentou que o entendimento macro é difícil no início, mas que o aprendizado ocorre gradualmente ([00:59:50](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.f6vovtx82w4)). Para mitigar isso, Ronaldo Dias propôs agendar uma nova sessão entre os dias seguintes para aprofundar o nível sistêmico, focando especificamente no início do processo de criação de lead no Camunda ([01:01:01](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.nihjqodjnckp)).
  - **Engenharia Reversa versus Foco em Necessidades de Negócio**: Renato Filippelli questionou se a estratégia adotada seria de engenharia reversa ou de aplicação de necessidades de negócio na nova arquitetura. Ronaldo Dias defendeu priorizar as necessidades de negócio, embora tenha ressaltado a necessidade de realizar um mergulho profundo (\*deep dive\*) em motores para pontos complexos como política e análise de crédito, evitando prender-se estritamente a soluções passadas, mas podendo consultá-las como referência eventual ([01:01:59](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.r8a72nci470m)). Renan Santos concordou com a importância de definir um entregável claro para o trimestre, focando na parte específica da esteira que será abordada inicialmente ([01:02:55](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.ddiedhquof90)).
  - **Validação de Escopo com a Unidade de Negócio de Home**: Renan Santos levantou dúvidas sobre a viabilidade de fechar o escopo até a oferta como entregável ou se seria necessário consultar a unidade de negócio de Home. Ronaldo Dias esclareceu que a proposta inicial era uma visão de engenharia e reconheceu que precisa validar o alinhamento do escopo com Rebeca e Maçã. Renan Santos pontuou que, caso o perfil de lead exija seguir até o final da esteira com 5% de conversão, haverá impacto significativo no perfil e na necessidade de uma versão simplificada, optando por aguardar essa decisão definitiva ([01:03:53](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.rw24ac9ml87q)). Ronaldo Dias argumentou que prefere executar uma parte com excelência para construir uma base sólida em vez de avançar de forma superficial e prejudicar a conversão ([01:04:58](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.mmu6npq0p772)).
  - **Planejamento de Refinamento e Visão de Produto**: Renan Santos sugeriu realizar um evento de integração (\*team building\*) na semana para aproveitar que Renato Filippelli estava de férias, mas devido a agendas apertadas, propôs iniciar as atividades na segunda-feira. Ronaldo Dias estimou que o refinamento ocorreria na semana seguinte para colocar a mão na massa rapidamente, mencionando que Raul Sobota e Erika Miwa Takahama analisariam uma proposta de alto nível desenhada por Carol dividida em marcos ([01:05:52](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.6ptd6giiy9pe)). Raul Sobota ponderou que o material é excelente, mas precisa ser adaptado à realidade atual, filtrando itens que não fazem parte do escopo imediato ([01:07:49](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.y6hn462i6xhv)). Ronaldo Dias alertou sobre os riscos de introduzir mudanças não testadas que possam afetar a taxa de conversão sem isolar as causas, projetando que a próxima semana focará na segmentação de público e na infraestrutura base da esteira ([01:08:42](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.h6qfxa5c2bfy)).
  - **Arquitetura do Novo Sistema e Detalhes Técnicos**: Ronaldo Dias detalhou que a implementação inicial deve utilizar um orquestrador novo equivalente ao serviço anterior de autoatendimento ([01:08:42](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.h6qfxa5c2bfy)). Renan Santos acrescentou que Renato Filippelli já havia estruturado uma ideia de sistema unificado para evitar dependências, incluindo uma proposta futura de substituir a aplicação de código de baixo nível (\*low-code\*), com um repositório já configurado ([01:09:59](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.vl1hy9fsggj3)). Para o refinamento da semana seguinte, Renan Santos planejou detalhar as regras de cálculo de renda repassadas aos motores e analisar as métricas de tempo por etapa para planejar melhorias de desempenho ([01:10:48](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.ex8ifq3q5ne)). Adicionalmente, Ronaldo Dias apontou que a unidade de Home utiliza versões muito enxutas e atualização síncrona, o que pode gerar falta de representação de determinados campos na plataforma que precisarão ser mapeados ([01:11:31](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.ixhdss12pl28)).
  - **Participação Ativa do Time em Conversas de Negócio**: No encerramento da reunião, Renan Santos orientou que Vinicius Rodrigues e Gustavo Akira Uekita participem mais ativamente das discussões de negócio com as áreas nas próximas semanas. A mudança visa reduzir a dependência de intermediários para a busca de informações, alterando a rotina diária para uma postura mais participativa e autônoma ([01:12:20](https://docs.google.com/document/d/1FT2GVCrMiOQOyQSWr1yYUWVc35aC9L1-N13XZ2xq0WE/edit?ouid=108913238464406425154#heading=h.xeye11pc2jvg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=skZRqrXxoF310aSYhFBHDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 30, 2026

## **Introdução ao produto de Home Equity - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** da reunião ou se vai ficar em inglês ainda, não tá em português. Dá mais uns minutinhos aí o restante da galera chegar.

**Vinicius Rodrigues:** só, tem ter canal já, hein? No Slack.

**Ronaldo Dias:** canal cria um alhas aí para vocês. E o Vini vai se sentir em casa porque o Borg não está reaproveitando que era de implantação alter.

**Vinicius Rodrigues:** О.

**Ronaldo Dias:** Eu ia criar um novo, mas eu falei: "Pô, eu ia criar um inspirado no que a gente já tinha". Eu falei: "A gente não tá usando mais". Aí o Renan fez uma limpa no que precisava ali. A gente tá salvando uma árvore aí.

**Vinicius Rodrigues:** О.

**Ronaldo Dias:** P. E depois o Renan puxa com vocês aí uns um team build aí para ver o horário de daily definition of red os combinados tudo aí de seis aí o organiza os trem aí tá que é mais para vocês minimamente se conhecem talvez vocês não conheçam a Oli que acho que é a PM. O restante do time é meio que conhecido por todo mundo.

  
  

### **00:01:20**

  

**Ronaldo Dias:** Acho que o Ah,

**Olívia Gabardo:** Olá,

**Ronaldo Dias:** falando na Olha, olha chegou.

**Olívia Gabardo:** boa tarde pessoal.

**Ronaldo Dias:** Olá. Então,

**Renato Filippelli:** Boa tarde,

**Ronaldo Dias:** olha,

**Vinicius Rodrigues:** Так.

**Renato Filippelli:** Yeah.

**Ronaldo Dias:** eu tava comentando que esse aqui não vai ser um team build ainda. O team build eu deixo pro pro Renan apresentar todo mundo, vocês fazerem os combinados ali, o board, horário de daily, esse tipo de coisa.

**Olívia Gabardo:** Boa,

**Ronaldo Dias:** Aqui é mais para dar uma introdução no em como o home funciona, tá? Mas eu falei, pô,

**Olívia Gabardo:** boa.

**Ronaldo Dias:** a maioria todo mundo se conhece. Eu falei só acho que só olhe que vocês talvez não tenham tido contato ainda. Aí você apareceu na reunião.

**Olívia Gabardo:** Ai, é vida longa para Mas então. Acho que só apresentação geral em 10 segundos, né? Eu conheço bem o Home equity, eu já trabalhei principalmente como stakeholder de Prodadtec, né? Eu virei eh PM só ali no início do ano que vem. do ano que vem, não, do ano passado.

  
  

### **00:02:15**

  

**Olívia Gabardo:** Mas eh eu tô agora também na frente de KT de home desde maio, então eu tô também me aproximando cada vez mais da parte da estrutura ali sistêmica e arquitetural do produto que existe hoje. Eh, confesso que eu ainda não sei todos os detalhes, é uma estrutura muito grande, mas eu sei que tem uma dor de cabeça enorme no Cabunda. E é isso. Depois a gente fala mais e se conhece. Ok.

**Ronaldo Dias:** Boa. O Raul, acho que só o Gustavo que acho que teve menos contato, acho, porque em Trust quem tava mais próximo era a Érica, né? Mas aí é o o nosso product design aqui. O bom que o Raul eh tem mais tempo de de home do que do que algumas pessoas tm de vida. Quase. Quanto tempo que você trabalhou se somar eh bicédito com homem?

**Raul Sobota:** Caraca,

**Ronaldo Dias:** Você tá quanto tempo? Uns 10 anos aí.

**Raul Sobota:** é, eu acho que é mais fácil falar o tempo que eu fiquei fora, né, que foi só uma temporada fora ali, sabe aquele jogador que é de um único time assim?

  
  

### **00:03:18**

  

**Raul Sobota:** Daí ele eh, cara, eu tô em home desde 2018,

**Ronaldo Dias:** Caraca.

**Raul Sobota:** vai é 8 anos. Daí eu fiquei só um ano ali somente com autoecity e agora voltei, né? Agora eu tô com Auto e Home também, então tem uma certa experiência no produto, mas é aquela coisa, é muito complexo, muda muita coisa. Então ainda eu tô tô fazendo um onboarding de novo, sabe? Daí às vezes quando alguém fala: "Ah, tá, eu lembro desse processo". Então acontece um pouco disso, mas tem uma uma certa base já aí. Ok.

**Ronaldo Dias:** Boa. Uma certa base, né? Pessoa tem 8 anos, 8 anos rodando, tem uma certa base. Ai ai. Boa gente, vou dar só mais um minutinho. Se o Renan não chegar, a gente começa aqui. Aí eu deixo tomando nota. Depois vou botar até para gravar que aí se o pessoal precisar de alguma coisa mais visual, tem a gravação também. E já tá acessível. Ah, olha, acho que o talvez não você já teve contato com a Érica que acabou de chegar.

  
  

### **00:04:21**

  

**Ronaldo Dias:** A Érica eh também é produto design junto com o Raul. Aí meio que eu convidei os dois porque meio que hoje em na na nova arquitetura de alto é meio que uma bola dividida entre os dois. Quando a gente fala mais de experiência acaba que fica com Raul. Quando a gente fala mais de dos componentes e do backf acaba ficando mais com a Érica, então muito provavelmente, acho que aqui vai ser uma dinâmica parecida. Então é bom que os dois estão já por dentro aqui com a gente, tá? Aí já botei todo mundo no pacote aqui no fim. Nós estamos aproveitando um pouco desse tempo aqui para nos apresentar. Mas turma, vou dar start aqui. Eu vou botar para gravar eh por vídeo, depois quem quiser acompanhar. Ou o Renan chegou, deu time certinho. Eh, Renan, a gente tava fazendo apresentações aqui de início, mas aí depois eu deixo você fazer um team build com o geral, tá? Aí você monta em combinados, horário de daily tudo mais. Aí você estrutura certinho com a galera numa outra sessão.

  
  

### **00:05:28**

  

**Ronaldo Dias:** Aí aqui eu vou focar mais em explicar homeot e o que eu conheço de homecut, que é uma visão de fevereiro para trás. O que mudou de lá para cá, aí a OL talvez tenha contexto pode me atualizando também.

**Olívia Gabardo:** É,

**Ronaldo Dias:** Bom,

**Olívia Gabardo:** não mudou muita coisa. Acho que isso que foi o bom ali dos programas de KTLO, que começou a manutenção, se mudou algo,

**Ronaldo Dias:** é mais foi corrigindo problemas,

**Olívia Gabardo:** foi em prol da manutenção, tá? Não é nenhuma evolução.

**Ronaldo Dias:** né?

**Olívia Gabardo:** É nenhuma evolução, nenhum botão novo, nada, viu?

**Ronaldo Dias:** Boa. Perfeito. Então, gente, eu vou começar. Tem alguns desenhos aqui, não tem nada tão estruturado não, tá? Eu vim aproveitando algumas coisas que eu já tinha eh desenhado antes, depois eu posso entrar numa visão mais sistêmica e mostrar um pouco mais o detalhe, tá? Mas numa visão mais macro, acho que a gente vai conseguir entender um pouquinho como funciona a esteira de homecut hoje, tá? Eh, eu criei aqui um desenho que ele tem um três lanes, tá?

  
  

### **00:06:35**

  

**Ronaldo Dias:** uma visão mais a experiência do cliente, uma outra sistêmica e uma última backoffice, táal, que a gente tem de operação ali rodando, tá? Eh, home tem a criação de lead, eu acabei simplificando aqui, né, como lead form, mas entendo que pode ser lead form, eh, pode ser parceiro, então portal do parceiro, API de parceiros, tem um canal também de parcerias. Acho que aqui é bem equivalente ao que a gente tem eh em alto.

**Eduardo Maçan:** Yeah.

**Ronaldo Dias:** Tem o MDO, é, o volume é muito pequeno, mas tem um tem um canal de entrada que vem ali pelo MDO, tem uma tela de criação de lead e existe para TopAP uma criação de lead app. Eh, para first lowan acaba que é só uma experiência embedada, um viw do que a gente tem form, tá? Então no para fins práticos, lead form, tá? No app também. Então tem esses canais, mas todos eles passam por acquisition. Então tudo joga aquision e o acquisition eh repassa essa criação de lead para paraa BU, tá? Um formato, acho que aqui é bem semelhante com um de alto que acho que pro Vinie pro Renato pode ser mais comum, tá?

  
  

### **00:07:50**

  

**Ronaldo Dias:** Eh, então aqui no desenho, basicamente na experiência do cliente, né? O cliente ele um fluxo normal, ele vai geralmente vir, né? A grande maioria vem pelo lead form. Ele vai passar pelas pelos três steps ali de lead form. Pode ser que ele veja um login no meio do caminho ou não. Aqui é muito semelhante. E depois o onboarding, né? Enquanto a gente tá criando lead na na BU e tá eh rodando uma série de coisas, a gente tem um loading na tela eh para tentar entreter um pouco o usuário. Eh, e nesse meio tempo a gente tá rodando a PQ. PQ é pré-qualificação, então é uma pré-checagem que a gente faz pro cliente para ver se ele tem o mínimo para seguir na esteira, tá? É uma política eh roda eh no crivo. Hoje ela é acionada via criterience. Home na esteira antiga não tá usando decision ainda. Ele tá tudo em criterien, tá? Eh, depois eu mostro o sistema que aciona isso aqui, tá?

  
  

### **00:08:44**

  

**Ronaldo Dias:** né? Tem um sistema que ele orquestra e ele aciona vários outros para pegar informações para poder rodar essa política aqui. Eh, e acho que de início, talvez a gente não precise mexer aqui, a gente pode entender depois se a gente faz uma estratégia parecida com o que a gente fez de alto da gente colocar um fazer a distribuição aqui ou não. Acho que a gente pode falar um pouco depois eh se a gente usa esse mesmo modelo ou não, tá? Então, uma vez que o lead ele é aprovado na PQ, a gente roda o Bassem ALFS. Então, tem aquela checagem de autorização do Bassen, eh, para se a gente pode consultar as dívidas do Bassem desse cliente. E tem um, um cálculo do da probabilidade de originação. Isso aqui é bem importante em home, tá? é um modelo de data science que a gente aciona, o pessoal vai chamar de OP, eh, que ele dá um score de zero a um, que determina a chance que esse cliente tem de fechar contrato com a gente. E ele é bastante assertivo, tá?

  
  

### **00:09:39**

  

**Ronaldo Dias:** Os números que tendem mais para baixo praticamente não fecham, realmente. E aí isso acaba sendo utilizado de forma variada na esteira. No geral, o uso principal é priorização. Então, quem tem uma uma probabilidade maior de originar, geralmente é priorizado nos atendimentos. Mas tem alguns pontos que quando tem muito volume ou em alguns cenários que a gente também corta a experiência, né, ou forçam um alerviço ou literalmente se cai naquele cenário de onde poderia ser um refluxo ou por uma P mais alta a gente descarta. Tem alguns cenários que isso é feito aqui com base nesse score, tá? Na sequência a gente tem uma etapa que a gente chama de processamento. Que que é o processamento? é preparar um cliente para ir para uma análise de crédito, que é garantir que tem todos os dados, documentos e autorizações necessárias pra gente rodar uma análise de crédito. Isso aqui hoje é uma feature um pouco legada dentro de home. O passado a gente tinha preenchimento de dados e tudo mais ocorrendo pós leadforming, só que hoje tudo acontece no leitad formou, na criação do lead pra grande maioria dos leads, tá?

  
  

### **00:10:51**

  

**Ronaldo Dias:** Então, eh, a grande maioria dos clientes já sai com todos os dados necessários para uma análise de crédito já da criação do lead. O máximo que a gente precisa garantir é que ele foi autorizado no Bassem para poder seguir, tá? E aqui é um ponto que a gente já tem uma oportunidade, tá? Esse processo aqui ele tá demorando bastante pela análise que o pessoal fez e a gente vão ver que eu vou trazer uma questão aqui de tempo. Eu acho que esse é um ponto que a gente consegue trazer bastante valor num primeiro entregável aqui da nova esteira, tá? Tempo até uma oferta de crédito. Então esse é um conceito que roda. A maior parte dos clientes, a gente fala que é automático, né? Eles não precisam de nenhum preenchimento de dado ou ação de uma pessoa para poder seguir. Quando eu tava em home, acho que 98% era automático e tinha um residual muito pequeno que vinha de parcerias que ainda era manual eh por uma questão intencional. Mas eu não sei se isso mudou de lá para cá, se essa proporção mudou, mas imagino eu que até pela volumetria que a B tá seguindo deve tá num não mudou.

  
  

### **00:11:55**

  

**Ronaldo Dias:** Perfeito. Então acho que é um racional bacana pra gente também, tá? Na sequência, né, o lead completa essa etapa aqui geralmente automático, né, tem um o corte e um processo que checa que tudo foi concluído para avançar. Eh, a gente roda o renda presumida. O renda presumida ele tá rodando dentro da BU, batendo no renditas. Então ele bate no na PH3A, pega a renda da do cliente, consulta ali eh o o renditas, tem umas regras próprias, tá tudo rodando dentro da BU. Acho que esse aqui é um candidato bom pra gente migrar paraa política da mesma forma como a gente fez no novo Auto equity. Eh, não é necessariamente a mesma política, tá gente? É um, tem home tem umas regras um pouco diferentes paraa validação de renda, tá? E a validação de renda de home, a renda presumida de home, ela acaba sendo menos abrangente do que é em alto. Então, eu não vou lembrar de cabeça que números, mas eu acho que era uns 20% só que a gente conseguia eh ter renda presumida na esteira de homem.

  
  

### **00:12:56**

  

**Ronaldo Dias:** O restante precisava comprovar renda. É bem diferente de alta que a gente tem uma um alcance muito maior do renda presumida, tá? Na sequência, né, o cliente avança aqui pro motor de crédito, tá? o motor de crédito aí eh uma crítica credit experience também, né, como eu falei. Eh, e essa primeira execução do motor de crédito aqui, ela tem uma taxa de aprovação relativamente bem alta, uns 80%, eu acho que por aí deve tá nessa faixa, 80 85 na minha lembrança, tá? Eh, e ela é toda feita com base no que o usuário informou pra gente no lead ou na criação do lead. Então é o valor, a gente considera o valor da garantia que a pessoa comentou ali na hora que ela criou o lead, a gente usa a renda que ela informou, tá? Pode ser que ela tenha sido presumida e passou, né? A renda presumida valida a renda do cliente, pode ser que ela já esteja validada, mas pode ser que ela não esteja. Se ela não tiver, a gente vai usar essa renda não validada para essa primeira análise, tá?

  
  

### **00:13:55**

  

**Ronaldo Dias:** Então, a gente roda essa análise, tem a geração de proposta e aí ao final disso a gente libera a tela de oferta pro cliente. A tela de oferta de home, ela é um pouco diferente da tela de oferta de auto. Eh, em home, como a gente usa dado que ainda é muito pouco exato, né, principalmente do valor da garantia e de renda, provavelmente essas informações vão mudar, a gente acaba tirando o peso da escolha da oferta desse momento. mas a gente já entrega pro cliente o valor máximo que ele pode eh pegar com a gente baseado nas informações que ele passou. Então, a gente dá uma resposta de aprovação e mostra um valor máximo baseado no que ele forneceu pra gente. Se ele se ele quiser ver mais detalhes, calcular alguma coisa, ele consegue ali eh abrir uma calculadora. A gente não incentiva tanto, ela é um pouquinho escondida, mas o usuário consegue abrir uma calculadora e aí fazer um cálculo eh meio que aos moldes do que é o simulador de alta, tá? Mas não é algo que é um caminho crítico principal.

  
  

### **00:14:56**

  

**Ronaldo Dias:** A maior parte dos clientes, tem cliente que nem vê essa tela pelo próprio WhatsApp, ele clica que ele quer seguir para paraa etapa seguinte, que é a etapa de vistoria, tá? eh, a gente dá um peso menor para isso aqui. Eh, e o que eu falei que tem um ponto de ganho importante, a maior parte desses dos clientes que passam por esse processo aqui, eh, mesmo os que são aprovados automaticamente aqui no motor de crédito, acaba levando um tempo relativamente grande. Eu não lembro quanto tá na média ali, acho que é o ali, talvez 4 minutos. Perfeito. Olha, acho que vocês até conseguiram reduzir um pouco, né? Acho que tava até mais antes.

**Olívia Gabardo:** Isso era seis, o P50 agora tá em quatro. Reduziu, mas ainda não, né?

**Ronaldo Dias:** É o Exato.

**Olívia Gabardo:** não significar nada paraa experiência do usuário.

**Ronaldo Dias:** Ainda ainda isso que é o P50, né? Então é o P50,

**Olívia Gabardo:** Isso.

**Ronaldo Dias:** que é metade dos usuários, né? Eh, leva 4 minutos para ver para ver uma oferta.

  
  

### **00:15:52**

  

**Ronaldo Dias:** Na prática, o nosso loading espera uns 40 e poucos segundos, um minuto, e depois disso a gente coloca o cliente numa tela de espera em que a gente fala que vai precisar de mais tempo para analisar e depois a gente reengaja ele com a mensagem de WhatsApp. Só que nesse processo tem drop, né? Então, quanto mais você mantém o usuário em tela ali, ele segue a jornada, com certeza você tem uma menos atrito e uma conversão melhor. Então aqui a gente, eu acho que temos uma possibilidade até baseando no paralelo do que é a esteira de alto de curtar bem esse tempo, tá? Eu acho que aqui tem muito atual nesse processamento automático. Acho que esse esse conceito nem vai existir em alto e isso aqui leva uns bons minutos. Eh, renda presumida não precisa estar antes do motor de crédito, a gente pode olhar depois. E o próprio motor. Acho que a gente pode pensar em várias otimizações aqui para tentar tornar esse processo mais rápido. Pode fala aí, Reno.

**Renan Santos:** Bom, era de uma coisa que a gente tinha conversado até, né, que eu falei que era meio absurdo 4 minutos de política.

  
  

### **00:16:56**

  

**Renan Santos:** Você comentou, ah, não é necessariamente a política rodando tanto tempo. A política tem ali uma média de uns até 1 minuto, talvez, que você comentou agora, mas segundos a a um minuto. E esses outros 3 minutos são essas outras etapas que a gente tá rodando e tem alguma comunicação assim que e tal. Eh, mas a gente já sabe mais ou menos onde estão os gargalos. chegou a fazer alguma análise detalhada parecidao com que a gente fez em alta no ano passado lá ou ainda não foi feito algo desse

**Ronaldo Dias:** Eh, tem um estudo da BU, acho que eu a a Olha pode comentar um pouco melhor, mas existe um levantamento de alguns pontos onde esses tempos acabam engargalando. Por isso que eu eu comentei, né, que eu vi em um em algum caso que esse processamento automático aqui tava levando, eu não sei se era dois ou três minutos, era bastante tempo até aqui. No crio em si, acho que o pessoal até trouxe o tempo do motor, ele tá relativamente rápido, são poucos segundos. O tempo tá fora do crio, tá?

  
  

### **00:17:49**

  

**Olívia Gabardo:** Eh, a gente fez um estudo, deixa eu pegar aqui se eu acho no no confluência o material, mas É, a maioria, a boa parte do tempo é mais ali na chamada de serviços assim, e tem algumas validações que elas são feitas duas vezes, assim. Então, eh, como antes de entrar no core, passa por um serviço que eu esqueci o nome, daí faz uma validação de identidade, daí quando entra no core faz a validação de identidade de novo. Eh, e daí cada chamada ali a serviço externo eh demora muito. Mas deixa eu pegar aqui o o documento do estudo que a gente fez.

**Renan Santos:** Você comentou em chamada de eh a serviço externo. A gente faz algumas chamadas para serviço externo mesmo fora de políticas nesse caso.

**Ronaldo Dias:** Eh, serviço externo tem externo da BU, né? Então, sei lá, na TQ vai ter sensoritas, o AP OP é um modelo de datacience com serviço externo e tem dado de birô, então que aí é consultado por meio do crivo, mas é uma chamada externa também. Então vai consultar coisa no passei,

  
  

### **00:19:00**

  

**Renan Santos:** Tá.

**Ronaldo Dias:** vai consultar eh serasa para pegar

**Renan Santos:** É que eu eu imaginei

**Ronaldo Dias:** dívida, faz algumas loan para pegar que fechou, coisas do tipo.

**Renan Santos:** eh eu imaginei alguma chamada para algum fornecedor externo fora de política, sabe? poderia ser responsável pelo gargalo, alguma coisa do tipo,

**Ronaldo Dias:** Não,

**Renan Santos:** mas é mais essa visão.

**Ronaldo Dias:** não acho que não tem um caso como é a carbig data em alto, por exemplo. Acho que não não tem essa visão de algo que

**Olívia Gabardo:** Não. Eu passei aqui o material, ele não entra tanto no detalhe, acho que como a gente precisa, mas ele já dá uma boa base. E a etapa que eu tinha esquecido o nome que roda algumas vezes é esse profiling, assim, apesar de ser super rápido, né, 2 segundos, ele acaba sendo executado algumas vezes.

**Ronaldo Dias:** esse é esse profiling é o sistema que pegava o preenchimento dos dados do cliente na experiência. Então, eh, para completar o processamento automático, eu tinha que preencher o dados profissionais, por exemplo. Então, era preenchido nesse sistema, esse sistema marcava como concluído, o homecore ouvia esse esse evento e aí avançava, né?

  
  

### **00:20:15**

  

**Ronaldo Dias:** Esse é um exemplo. Ele tinha vários dados que eram preenchidos. Eh, só que isso tudo foi pro Lform. Então, hoje esse sistema ele roda aqui, mas meio figurativo, sabe? Eh, o OP, por exemplo, tá levando 28 segundos. Me surpreendeu até esse tempo. Achei que era menos. A gente não precisa do OP antes da oferta. O OP só é usado para pro momento de distribuição de lead, carterização. Se a gente não tem nenhuma atuação humana antes disso, não tem por tá rodando. A gente economiza 28 segundos ou pode rodar em paralelo, por exemplo, sabe? Então, ó, o processamento automático aproximadamente 3 minutos. Então, só aqui acho que a gente tem uma, não tem desse processo, acho que a gente já encurta um bom tanto de tempo,

**Olívia Gabardo:** Eh,

**Ronaldo Dias:** tá?

**Olívia Gabardo:** aí foi onde Yeah.

**Ronaldo Dias:** M.

**Olívia Gabardo:** a gente fez a melhoria, né?

**Ronaldo Dias:** Ah,

**Olívia Gabardo:** Porque ele tinha essa fila que ficava fazendo pulling. Daí a gente removeu esse pulling, mas ainda assim é é bastante tempo assim.

  
  

### **00:21:11**

  

**Ronaldo Dias:** boa. E acho que aí temos temos mato alto, tá? E o por que que eu tô trazendo um pouco dessa relação do tempo, tá? que acho que aqui é um aprendizado do que a gente teve de alto. Eh, eu tentaria não seguir, tipo, a aprofundar a esteira inteira, mas que a gente consiga uma conversão equivalente ou melhor conforme a gente for avançando. Então, acho que dado que a gente vai, na minha sugestão, a gente tá combinando um pouco desse escopo, se propondo aí até determinada etapa da esteira e depois derivar pra antiga, eu queria que essa etapa em que a gente tá fazendo na arquitetura nova, ela fosse igual ou, se possível, melhor do que a antiga. Eh, eu acho que aqui a gente tem um um gatilho bom de experiência para trazer ganhos, que é justamente essa relação de tempo, tá? Acho que aqui é um é um ponto bacana paraa gente tentar perseguir, tá? E é bom que já rolou um estudo. A Rebeca, que é a líder de comunidade, tá super interessada nesse tema, tava rolando várias discussões.

  
  

### **00:22:14**

  

**Ronaldo Dias:** A gente optou por, acho que provavelmente na BU não avançar tanto mais, porque viria a nova arquitetura e acho que aí teria um certo retrabalho, né? Então, a partir daqui, da onde eles chegaram, acho que o esforço passava a ser bastante grande e aí acho que fazia mais sentido da gente fazer na arquitetura nova do que eh gastar muito mais energia na antiga, tá? Mas só para eu tomar cuidado com o time box aqui, eu vou seguir um pouquinho, tá gente? Na sequência, o cliente que optou por avançar, né, ele ele gostou das condições ou decidiu seguir para uma para uma vistoria. A vistoria é o laudo, que vocês vão ver pessoal chamando bastante de laudo, tá? Eh, para ir para laudo, a gente precisa capturar algumas informações, tá? Eh, isso varia um pouco de perfil para perfil de cliente. Então, tem algumas regrinhas aqui que pede para um, não pede para outro. Tem um uma certa isenção aqui em alguns casos. Eu não vou lembrar a regra de cabeça, tá? Mas no geral acredito que a gente precisa do documento de identidade, tá?

  
  

### **00:23:18**

  

**Ronaldo Dias:** Eh, da matrícula do imóvel, CND de condomínio, capa de PTU. Eh, isso varia um pouco, né? Como eu falei, tem, sei lá, quem não quem não mora em condomínio não tem CND condomínio, tem algumas regiões que a gente não precisa, estados que a gente não precisa de CND, de capa de PTU e por aí vai, tá? E esses três documentos aqui, eh, RG não, né? Mas os outros três documentos a gente pode conseguir obter eles internamente, tá? Então a gente pede pro cliente, porque é um é uma forma de acelerar ou facilitar, né, e reduzir custo interno, que pra gente emitir, principalmente a matrícula ter um custo, tá? Yeah. E tem casos que a gente não consegue pegar realmente, porque esses documentos aqui eles vão vir, principalmente o PTU, pode vir de site de prefeitura, algumas liberam acesso forma mais pública, outros não, tá? Eh, por conta da LGPD, então a gente pede pro cliente, então tem hoje uma jornada que o cliente preenche isso aqui de acordo com o perfil dele, tá? E em paralelo, a gente vai tentando pegar aqui por dentro também via um time que é o time de inteligência operacional, que é uma área que ela lida com trabalhos que são mais operacionais aqui dentro da da de home.

  
  

### **00:24:32**

  

**Ronaldo Dias:** Eh, então tudo que é trabalho manualzão assim, eles eles que fazem, tá? Eh, mas pode ser via comercial também, se o cliente não enviar e o time de inteligência operacional não conseguir obter ou se o cliente enviou enviou alguma coisa errada, porque muito cliente confunde matrícula com eh contrato de compra e venda, com outras coisas que não são a matrícula, tá? Aí ele, o time de inteligência operacional pode penciar e o comercial entra em contato para atender, tá? Eh, um ponto importante, esse sinal de escolha de oferta, né, ou de seguir paraa frente, ele é um gatilho importante na esteira hoje por de do ponto de vista de engajamento do cliente. Eh, a partir daqui a gente começa a distribuir, a caracterizar e atender mais o cliente via consultor comercial. Antes disso, só algum público bem específico que ainda tem algum tipo de atendimento, eh, mais direcionado com comercial, o grosso mesmo do atendimento acaba vindo depois dessa etapa. Eu não sei se tá exatamente logo após a escolha da oferta ou se a gente evoluiu um para poder carterizar um pouco mais para frente.

  
  

### **00:25:46**

  

**Olívia Gabardo:** Eh,

**Ronaldo Dias:** Aí não sei se a Olíviatem detalhe.

**Olívia Gabardo:** ainda não, desculpa, esse ponto é bem importante, porque recentemente a gente pegou um problema ali que tava rolando em CRM por conta dessa regra, digamos ali da tela de oferta, né, que CRM tava fazendo uma ação para pros clientes que estavam com aprovação em crédito e não estavam seguindo para eles enviarem o documento e eles estavam eh redirecionando os clientes direto pra página de documentação. Só que como os caras não interagiram com a tela de oferta, ele ficava num loop que ele voltava pra tela de oferta e daí só se

**Ronaldo Dias:** ele avançasse Sim.

**Olívia Gabardo:** ele eh que daí sim ele iria conseguir evoluir. Então, eh, essa é uma ação, inclusive que querem fazer com alguns agentes conversacionais que eles estão criando lá, mas, eh, do jeito que tá hoje a nossa esteira, eles sempre vão ter que redirecionar antes para tela de oferta para depois o cliente clicar no botão sozinho e ir pra documentação.

**Ronaldo Dias:** Boa. Eh, eu tô adicionando um aqui que eu esqueci de colocar.

  
  

### **00:26:51**

  

**Ronaldo Dias:** Eu coloquei no de baixo na proposta, não coloquei aqui, tá? Eh, quem é casado, a gente pede nesse ponto, se eu não me engano, o dado do cônjuge. Eu não lembro a ordem exata se a gente tá pedindo cônjuge primeiro ou os documentos. Não sei se a Olíviae o Raul lembram ali. Acho que o Raul ajudou a desenhar essa experiência também. Pode ser que ele tenha essa lembrança, tá? Mas eh em home a informação do cônjuge ela precisa ele precisa estar preenchido na operação, tá? Ele pode compor renda junto com o participante principal ou não, mas ele precisa estar preenchido, tá? Ele vai pro contrato, ele assina também, tá? Eh, diferente de auto que o você individualmente consegue fazer. E em home, o perfil de público, ele é um pouco mais velho, então a tendência da pessoa ser casada é um pouco maior. Então, nosso público tem uma representatividade de casados grande. É um ponto importante, tá? Eh, então aqui a gente tem uma tela em que o solicitante principal ele preenche as informações que a gente precisa do cônjuge, caso o cônjuge exista.

  
  

### **00:27:56**

  

**Ronaldo Dias:** E se o cônjuge for compor renda na operação, o principal pode marcar isso, né, que ele quer adicionar a renda desse desse cônjuge na operação para poder pegar um valor maior. Eh, a gente precisa pegar o aceite do Bassem, do cônjuge, tá? E aí tem dois modelos para isso acontecer. Um é o modelo fonado, né? Então, o comercial liga e e pega esse aceite, grava na ligação essa esse aceite do Bassen. O a o outro modelo é um modelo em que a gente faz uma pré-execução da do Bassen Alfiss. A gente na prática roda a política de validação cadastral, que é a política que o Bassenfice usa. Vê se vai ser aprovado os dados, se os dados que foi foram fornecidos aqui são hot. Se for aprovado, a gente manda um WhatsApp pro cônjuge com um medic link, que quando ele clica, ele automaticamente autoriza a mensagem fala assim: "Ah, clicando aqui, você autoriza a consultar sobre a senha". Aí tem uns disclaimers legais ali, quando a pessoa clica, ela já autoriza automaticamente a gente efetiva a chamada pro Basen Alfs para gravar autorização, tá?

  
  

### **00:29:02**

  

**Ronaldo Dias:** Eh, na sequência tem a hub, que a gente não chama de hubing home, podemos chamar aqui, mas vocês talvez escutem como timeline, tá? É o nome mais que a gente costuma usar mais em home, mas eu eu já me acostumei com hub, então eu coloquei hub aqui. E a experiência hoje, como ela é em tela, pro usuário, acaba aqui. Ele não tem mais nenhum componente, nenhuma coisa que ele consegue fazer em tela. daqui para frente ele vai seguir atendimento comercial, tá? Eh, eu citei, eu citei bastante ali a trilha eh de usuário aqui, né? Tem alguns sistemas que rodam, né? Pumba para 100 alvase. Tem algumas coisas que dão suporte para isso. Mas falando um pouco de backofice, eh tem aqui a opção da criação do lead via via MDO, mas aí o fluxo no início é o mesmo. Yeah. uma parcela pequena de processamento manual. Então, acho que vale citar aqui. Eu acho que pro nosso primeiro recorte de entrega, eu excluiria esse público. Acho que esse é um público que a gente consegue segmentar mais de topo de funil aqui, porque é basicamente B2B.

  
  

### **00:30:15**

  

**Ronaldo Dias:** Então, a gente talvez possa começar não atacando o B2B e entregar uma experiência mais fluida para todos os demais, antes da gente se preocupar com esse lado manual aqui. Eh, e aí pós a tela tela de oferta, né, entra o ponto que eu que eu comentei ali, né? Então o cliente ele vai começar a enviar documentos, mas em paralelo a gente tem uma atividade que a gente chama de documentos de laudo, que é exatamente tentar pegar via inteligência operacional esses documentos que estão aqui ou validar caso o cliente ou o consultor tenham enviado, tá? O papel deles é tentar capturar ou tentar validar se já tiver sido enviado, tá? Caso isso tenha sido enviado, aí avança bastante aqui, né? né? Eu joguei até paraa frente, a gente tem a etapa de laudo, que é a vistoria em si, tá? Eh, em home existem três tipos de vistoria. A gente tem uma vistoria que o pessoal chama de AVM, que eu até citei aqui, que é uma vistoria automática, digamos assim, tá? Eh, como ela funciona pro para imóveis que a gente tem uma uma confiabilidade de consultar num fornecedor que é a SoftM, eh, passando um conjunt de informações e receber um valor bem assertivo, a gente usa ele.

  
  

### **00:31:42**

  

**Ronaldo Dias:** Geralmente apartamento, tá? Porque diferente de alto, aqui não tem com FIP para você precificar a casa. Isso varia muito. Na mesma rua você vai ter um imóvel que às vezes custa eh 200.000 e outro imóvel que pode custar 2 milhões. Isso muda muito. Então eh num apartamento você tem mais facilidade, porque se você já vendeu um apartamento num determinado prédio, um outro apartamento mais ou menos a mesma característica, você consegue precificar isso bem. Então a gente consegue usar. Legal isso aqui para geralmente apartamento, acho que casa de condomínio, não sei se entra também, mas apartamento, certeza. Para imóveis eh de bairro, né? Então que a gente tem mais dificuldade ou galpão ou alguma outra coisa. Eh, a gente tem outros modelos de vistoria que é a remota e a presencial. Eh, a remota, a gente contata, aciona um parceiro, o parceiro vai fazer uma chamada de vídeo com com o cliente e aí vai fazer uma visita guiada na casa do cliente, na lado de fora, lado de dentro, eh vai percorrer a casa toda da pessoa, fazer algumas perguntas e é isso.

  
  

### **00:32:49**

  

**Ronaldo Dias:** No fim, a pessoa faz uma análise com com imóveis da região, vê o padrão construtivo que tá ali e precifica aquela garantia, tá? a presencial. Eu não sei o percentual que ela representa hoje. Eu imagino que deve ser pequeno, tá? Eh, literalmente vai um representante da Acreditas lá no imóvel para fazer esse processo, tá? Eu nem sei se ainda tem volume de presencial, tá?

**Olívia Gabardo:** Ah, é uma boa parte ainda presencial com

**Ronaldo Dias:** É presencial, mas ou remota? Sério?

**Olívia Gabardo:** a empresa terceirizada que vai

**Ronaldo Dias:** Achei que é quando eu quando eu fiz um home equity,

**Olívia Gabardo:** lá.

**Ronaldo Dias:** a minha casa foi remota, ó, literalmente. Aí eu fui na esquina, mostrei a rua, mostrei minha casa, entrei na minha casa, fiz o rolê todo aqui, tá? Então é isso. Eh, é um parceiro que faz esse processo, é feito backoffice, eh, e é agendado um horário com cliente ali para acontecer, tá? Então não tem não tem experiência hoje. Acho que a gente pode até evoluir um pensando em autoserviço, tudo mais para ter algo do tipo, mas por enquanto aqui não tem.

  
  

### **00:33:55**

  

**Ronaldo Dias:** Eh, e o AVM ele depende de informações que estão na matrícula, na capa de PTU. Tem coisas que são metragem do imóvel, número de dormitórios, ano de construção do edifício, tem uma série de informações que é são mais complicadinhas de você pedir experiência, depende de alguém eh capturar a informação de documentação que a gente recebeu para poder calcular efetivamente, tá? Eh, então tem esses modelos, tem aqui, eu tô falando caminho feliz e abstraindo um pouco essas caixinhas, tá? Mas entendo que pode ter pendência, refluxo, pode vir documentação errada, pode vir informação faltando, eh pode vir, sei lá, um laudo com alguma característica errada aqui, a gente precise ajustar, tá? Eh, aqui eu coloquei só o caminho feliz, que é o do AVM, que deu tudo certo. O AVM hoje é uma planilha, tá? é um um é um Google App Script que roda um React, então tem um front end React dentro de uma planilha do Google e ele bate numa API. Eh, eu não sei como foi feito muito bem essa loucura aí, foi o time de product que fez, mas literalmente é isso, não tá no MDO, não tem nada do tipo, é literalmente um Google Sheets que tem um React, literalmente React, é um, é uma liv doida que consegue rodar React dentro do AppScript, tá?

  
  

### **00:35:20**

  

**Ronaldo Dias:** E é isso. Eh, uma vez que a gente tem o valor da garantia no fluxo atual, né, a gente roda ali a a verificação de renda. Aqui eu simplifiquei o fluxo um pouco, né, porque eu considerei o cenário que a gente foi ainda presumida, tá? Mas teria uma outra etapa logo na sequência de sequência não, em paralelo, né, com com a vistoria, a gente adiciona os participantes e a comprovação de renda. Então, a gente captura a renda aqui também, valida, pode ser presumida ou pode ser eh capturada por documento manual, tá? E dando tudo certo, aí sim a gente vai para uma etapa que é o análise de crédito pós laudo, tá? Então aí é um aí sim é com dado efetivo. Valor da garantia a gente sabe que é o valor que vem aqui da vistoria. A vistoria hoje de home tá escrevendo em você v, tá? Eh, e o valor da renda da pessoa tá em person, tá? Então ele ele grava lá bonitinho a renda da pessoa em person. Tem o motor crédito póslaudo, só que ele é pouquíssimo representativo, tá?

  
  

### **00:36:26**

  

**Ronaldo Dias:** Eh, não sei se mudou muito do tempo que eu tava em home, mas acho que era uns 20%, era pouco, tá? Que ele que ele representava. Uma gama importante ainda era decidido manualmente pela mesa num sistema bem legado que chama analisador, tá? É uma aplicação desse top em Python que era responsável por toda a análise de crédito, tá? Eh, pra gente no curto prazo, acho que a gente não precisa se preocupar tanto com o analisador, mas conforme a gente for avançando, se a gente crédito pós laudo, a gente vai ter que se preocupar com ele, tá? Porque ele é a fonte de dado que vai pro contrato depois relacionado às condições da da proposta, tá? Eh, em paralelo a tudo isso, tem muita coisa em paralelo aqui, tá? Vocês vão ver. Esse aqui é o camunda de home, tá? Acho que eu posso talvez mostrar por aqui esse paralelismo. Eh, o que eu falei é, por exemplo, PQ, né? Aí entra no camunda, processamento, validação é a etapa de motor de crédito.

  
  

### **00:37:26**

  

**Ronaldo Dias:** Crédito é análise manual de crédito, mais aquela parte que eu coloquei de documentação, ela roda aqui dentro dessa dessa caixinha. E aí na sequência bifurca, né, em vários caminhos aqui. Um deles é laudo, que é etapa de vistoria que eu citei ali. Eh, a outra inclusão de participante e renda e validação de renda. Aí junta esses dois e vem paraa análise de crédito pós laudo que eu comentei. Então, assim que a gente concluiu esses dois, que a gente tem todas as informações para dar uma proposta efetiva, a gente chega em póslaudo, tá? E aqui tem uma outra uma tarefa que aí é uma tarefa comercial em que eles conversam, apresentam pro cliente essa condição final para ele, tá? E aí dá para rever uma calculadora comercial consegue recalcular as condições e tudo mais dentro dos limites que já foram aprovados. Não existe experiência que mostra essa essa proposta, tá? Ela é uma conversa do consultor com com o cliente. Em paralelo a tudo isso, a gente roda a etapa de jurídico, tá? em home, eh, eh, a gente tem três áreas de risco, que é crédito, risco imobiliário, que faz a vistoria, né, o o laudo aqui, e jurídico, porque questões processuais podem colocar garantia em risco e diferente de alto, isso tem um impacto importante aqui, tá?

  
  

### **00:38:48**

  

**Ronaldo Dias:** Então, a etapa jurídica ela é bem complexa, apesar de estar representada aqui no Mônico, a caixinha é um mar de de atividades, tanto que o fugir dela aqui paraa nossa Так. primeira entrega, eu não queria entrar nesse nessa nessa batalha em Q4, tá? Basicamente o que a gente tem aqui pré-jurídico, tem um motor de certidões que ele bate uma série de fornecedores para pegar documentos que a gente precisa para análise jurídica. Isso tá rodando em low code no Make e tem uma integração ali com a parte de documentos do homecore. Eh, na sequência a gente tem a pasta jurídica, que é um checklist de documentos que variam um pouco de acordo com o perfil do cliente. Então, cliente com características X ou Y podem ter documentos diferentes e aí áreas diferentes correm atrás desses documentos. Então, alguns documentos comercial preenche, alguns documentos IO preenche, em alguns casos eles podem pedir exceção para jurídico. Então, eles abrem um pedido para jurídico para adicionar uma exceção em determinado documento. Então, tem um backend que gerencia o estado desse checklist de de documentos para para esse conjunto de tarefas aqui.

  
  

### **00:39:56**

  

**Ronaldo Dias:** E depois a gente tem efetivamente a análise jurídica, que aí é um um compilado aqui do de análise em cima do que foi feito anteriormente, tá? Eh, feito tudo isso, né, aqui é só para garantir que tá passando por jurídico mesmo. Essa etapa de confirmação de valores, sendo bem sincero, foi feita depois que eu saí de home. Eu não sei muito bem o que ela é, tá? Eh, pelo nome sugere que estão vale batendo valores aqui do que foi eh averiguado aqui. Eu não sei se a Olíviatem contexto disso aqui. Você tem, Oli, ou Raul,

**Raul Sobota:** Ela saiu.

**Ronaldo Dias:** a Oli saiu, tá? Eh, o Raul, você lembra disso aqui? Eu já não tava mais em home qu

**Raul Sobota:** Eu é, eu acho que é que é novo também, Rô. Mas eu suspeito que seja isso que você falou mesmo, uma última confirmação ali antes do do contrato.

**Ronaldo Dias:** seguir, tá? Que passou daqui, entrou no que a gente chama de formalização, tá? Eh, formalização de home é diferente da formalização de alta, tá?

  
  

### **00:40:52**

  

**Ronaldo Dias:** Formalização é quem cuida da emissão do contrato. Eh, então passou dessa etapa aqui, a gente sai do Camuda e entra no Pipefight. WiFi, quem não conhece, é esse trelo aqui gigante, tá? Dá para criar eh boards, cambansãs variados aqui. E parte da esteira de home é gerenciada por essa ferramenta, tá? Eh, ela foi sendo migrada ao longo do tempo, então você vai ver que as primeiras colunas não tem nada, porque de início rodava tudo aqui. E a gente foi com o tempo levando essas primeiras colunas pro Camunda. Só que aí chega um ponto, ah, isso aqui é um retardatário aqui, porque já tem 200 dias que ele tá aí, né? A partir de determinado ponto, a gente volta a ter cards que aí são literalmente o que tá rodando, tá? E esse primeiro card aqui é a primeira atividade feita pelo time de formalização, que é quem emite o contrato, tá? Em resumo, eu vou voltar aqui pro pro Miro de novo. Eh, em resumo, o que que eles formalização faz, né?

  
  

### **00:41:55**

  

**Ronaldo Dias:** Dá um cheque geral para ver se tá tudo certo de documentação e informação. compila isso, imputa alguns dados a mais. Tem tem algumas questões, por exemplo, que a gente não captura antes. Eh, regime de casamento, dependendo do ano que a pessoa casou e o regime de casamento que ela tem, isso muda um pouco as algumas cláusulas de contrato. Então, eles imputam algumas coisas aqui. Dependendo do cartório de imóveis onde o imóvel tá registrado, algumas informações e cláusulas precisam estar ou não estar presentes no contrato. Então, tem algumas variações de coisas que o sistema às vezes faz sozinho, às vezes eles têm que configurar, imputar ou fazer acontecer aqui, tá? Eh, e aí eles geram um contrato rascunho, o pessoal chama de minuta rascunho. Essa minuta, junto com toda a documentação da operação, ela é enviada pro bancarizador, eh, que é a Ox ou, tá? SH HP é um nome antigo, mudou faz um tempo, mas eh muita gente ainda chama de CHP, tá? O nome não não atualizou dentro da Creditas e vocês talvez encontrem código fazendo referência a CHP, tá?

  
  

### **00:43:04**

  

**Ronaldo Dias:** Eh, para quem não sabe, curiosidade aqui, tá? A Acreditas tem uma participação, ela é sócia da Oxi, tá? Então, de certa forma, é nosso interesse continuar usando ela, tá bom? Eh, a Oxi, que é o bancarizador valida, emite um número de CCI, né? Em alto a gente tem a CCB, que é a cédula de crédito. Eu não sei o que é o B. A de o I eu sei que é de imobiliário. O B eu não sei,

**Raul Sobota:** Deve ser bancai.

**Ronaldo Dias:** mas emite um identific deve ser bancário, tá? Bancário. Boa. Emite um identificador do contrato, tá? E feito isso, né, a gente, o time de formalização emite a minuta final, tá? Que aí vai pra assinatura do cliente. A assinatura ela precisa ser feita com certificado digital. Então o cliente que tem o certificado, ele assina com o certificado dele. Quem não tem, a gente faz o processo de emissão desse certificado na esteira. Então tem dois provedores ali de certificados que a gente usa atualmente.

  
  

### **00:44:03**

  

**Ronaldo Dias:** Um é a valide, o outro não lembro o nome, tá? Cliente que não tem ganha um certificado válido por um ano geralmente para assinar. Eh, feito isso, o cliente assina, o bancarizador assina e a gente vai para pro registro em cartório. O pessoal chama essa etapa de protocolo ou alienação, né? A gente faz o o que seria a súbida do Gravam eh num home, esse processo pode demorar um bocado, tá? Vale um pouco de cartório para cartório, mas pode ser bem demorado. E depois a gente tem efetivamente o desembolso. Eh, um dos diferenciais da Romeco de Creditas é que a gente tem um pagamento em protocolo. A gente consegue pagar 75 para alguns clientes, né, um um percentual de clientes, a gente consegue pagar 75% do valor financiado no momento da abertura do protocolo, tá? Eh Não são todos. Eh, o processo é todo manual. Você tem que conversar com com uma pessoa que d Acreditas e assinar uma procuração para eles fazerem os trâmites. Mas é um diferencial interessante porque como esse processo demora, eh, a pessoa consegue já antecipar um pouco desse desse valor, tá?

  
  

### **00:45:18**

  

**Ronaldo Dias:** Eh, em paralelo com essa alienação aqui e o desembolso, a gente já tem a integração com servicing e aí depois servicem funding e tudo mais, mas aí a gente já não tem muito muito contato, tá? Essa parte aqui, assinatura, registro de cartório, desembolso, é tudo gerenciada naquele pipe, tá? Não tem nada sistêmico muito robusto. O que a gente tem de sistema é no MDO, nessa aba de fechamento aqui, esse é o MDO de home, tá? Posso mostrar com mais calma numa outra sessão. Eh, o pessoal precisa preencher aqui que o contrato foi assinado, né? Então, talvez eu tenha deslogado que tava um tempo já aberto. Ele ele pega a data que ele assinou, como o cliente assinou o contrato, preenche aqui, salva. E aí como outras informações também tem essa diminuta aqui também que eles preenchem aqui qual foi o contrato que foi assinado, né, o identificador do contrato e o pessoal decomilhário preenche algumas informações sobre o laudo também. Esses são os gatilhos pra gente integrar com service, tá? Então, que é basicamente subir em low ali, né?

  
  

### **00:46:23**

  

**Ronaldo Dias:** Fazer um board em low. Então, aqui a gente fala qual foi a empresa que fez a avaliação, o uso do imóvel, metragem, algumas informações aqui que precisam ir para para ser, por isso elas são preenchidas aqui, tá? Eh, então, eh, de sistema, o que existe mais no fim de esteiro é isso. O restante é tudo eh tudo feito via eh Pipefi. E o contrato ele é emitido e gerenciado por um sistema que chama Minutador, tá? É um sistema feito por producting também, bem ruim. Ele é feito em Electron JS, numa versão muito antiga de Electron, tá? Eh, mal escrito para caramba, então, eh, não vejo a gente mexendo nele, tá? Acho que ali é passar a retroescavadeira em cima. Eu, no máximo, talvez pedir pro Claude entender o que acontece lá pra gente fazer algo diferente, tá? Eh, não vejo a gente se aventurando muito por ali. E de sistema é meio que isso, tá? Esse é o processo da jornada. A partir do momento que entrou em servicing, aí funding vai ceder esse contrato e aí cai para collections, vai fazer cobrança.

  
  

### **00:47:40**

  

**Ronaldo Dias:** É o fluxo normal, mas ele é transparente, já entra no escopo de las, tá? Via de regra é isso. Eh, aqui eu acabei focando muito em esteira de forma mais macro, né? tem um desenho depois, mas acho que não tem muito como mostrar sem explicar, que É isso aqui que aí tenta mostrar um pouquinho da relação de sistemas, quem fala com que, mas é um ninho de mafagafos aqui. Eu acho que vale pegar uma outra sessão e tentar falar um pouco do que é cada coisa aqui para vocês talvez entenderem se a gente precisar fazer uma engenéria reversa em alguma questão, tá? Acho que pros nossos 9 minutos restantes aqui seria muita aventura. Eh, deixa eu ver. Eu acho que é isso da do que seria da esteira antiga. E aí depois eu fiz aqui, mas vai ficar para um outro momento também. Eu tentei montar um desenho que é um esboço, uma visão meio que semelhante aqui da cliente, sistema, backoffice, do que a gente teria na esteira nova de Home Equity,que a gente poderia reaproveitar ou precisaria adaptar para pra esteira atual, tá?

  
  

### **00:48:52**

  

**Ronaldo Dias:** Eu tentei fazer um exercício desse tipo aqui. Então, por exemplo, de for segue igual, né? Não tem mudanças. Loading, já temos um load na experiência, não vejo porque a gente reinventar a roda, poderia ser o mesmo. A autorização do bassinho do solicitante principal, não vejo porque criar um outro, né? A gente poderia usar a mesma estrutura. Aí já renda presumida, motor de crédito, geração de propostas, tem alguma coisa para alto, mas eu acredito que tenham peculiaridades grandes aqui que a gente precisaria repensar. né? Então, a renda presumida de home não é exatamente igual a de alto. Tem algumas variações de regra, então acho que seria talvez até um trabalho maior com motores, mas tenha que ver se a gente tem que mandar algum dado a mais. Eh, motor de crédito, acho que um motor tem uma quantidade de inputs e parâmetros que são diferentes do que a gente eh tem para auto. Então, teria que ser revisto. Aqui geração de proposta. O cálculo de proposta de home é feito por pricing, mas tem variações e características próprias, né?

  
  

### **00:49:55**

  

**Ronaldo Dias:** Então, por exemplo, o home aceita, por exemplo, taxa pré-fixada e pós-fixada. Eh, o padrão é ser eh, pós-fixada, né? Então, é uma taxa, geralmente 1,40 e alguma coisa, 1,49, 1,50 mais IPCA. Esse é o o mais usual, mas tem um um share de clientes que tem eh taxa pré-fixada. Ela é um pouco mais alta, geralmente 1,80, 1,90, alguma coisa assim. Eh, mas também tem uma gama de clientes que passam nesse modelo, tá? Então eu considerei algumas mudanças. Tela de oferta, a mesma coisa, né? eu comentei da característica de priorizar o valor aprovado numa primeira tela antes de eh mostrar realmente a oferta em si. E mesmo na tela de oferta, se a gente fosse mostrar ela by the book aqui, eh tem essa questão de taxa pro pré pró e ícone, acho que deve ter alguma coisa de taxas que a и talvez deve falar aqui nessa tela de Detran, coisa do tipo que a gente teria que ajustar, né? Não vai ter taxa de Detran em home. Eh, OTP, biometria, documento de identidade.

  
  

### **00:51:08**

  

**Ronaldo Dias:** Acho que a gente poderia usar o mesmo que a gente tem, não tem por ser diferente. Documento de matrícula, CND de condomínio, capa de PTU. Se a gente for fazer via experiência, acho que aqui é um ponto que a gente tem que ver se a gente vai querer eh priorizar um atendimento mais com siérgou, se a gente vai jogar pro outro serviço. Eh, teria que criar alguma coisa, né? Hum. Trust a gente tem algo eh para criar, aceitar em víde de documentos mais genéricos, né, que não são um boleto ou um ou uma identidade, mas de qualquer forma tem um front específico para isso aqui, tá? Muito provavelmente isso aqui ficaria com trust, num numa uma priorização, tá? Comprovante de renda, eu acho que poderia usar o mesmo, não teria por fazer algo diferente. Dados adicionais, eu coloquei um amarelinho, não sei se a gente vai precisar de algum dado de person diferente, tá? Talvez seja igual. Pode falar.

**Erika Miwa Takahama:** É só sobre o componente de renda. Eh, eu tinha ficado com uma dúvida lá em cima, aproveitando que ele falou agora, eh,

  
  

### **00:52:05**

  

**Ronaldo Dias:** Uhum.

**Erika Miwa Takahama:** como que a gente adiciona pessoas para comprovar renda junto hoje em dia? É só pelo comercial?

**Ronaldo Dias:** Eh, no site hoje é possível fazer o cônjuge. A pessoa pode cadastrar o cônjuge e marcar que aquele cônjuge compõe renda, tá? Eh,

**Erika Miwa Takahama:** Ah,

**Ronaldo Dias:** só que esse documento de renda do Cong a gente só captura via comercial hoje, então não tem experiência para ele, tá? Nem pro cliente,

**Erika Miwa Takahama:** e aí seria

**Ronaldo Dias:** nem pro participante principal tem comprovante de renda. Na verdade, a gente também pega tudo via comercial quando precisa, tá?

**Erika Miwa Takahama:** boa. Tá, acho que é um ponto para se pensar isso. A gente pediria também o do cônjuge, né?

**Ronaldo Dias:** Exato. Eu eu acho que talvez se a gente aceitar mais de um documento aqui, talvez poderia ser pedido de uma vez só,

**Erika Miwa Takahama:** poderia estar junta.

**Ronaldo Dias:** sabe? Ah, envia o seu comprovante de renda das pessoas que que estão compondo renda nessa operação, porque pode ser um cônjuge, mas pode ser um parente de primeiro grau, tá?

  
  

### **00:53:00**

  

**Erika Miwa Takahama:** Uhum.

**Ronaldo Dias:** Pode ser um pai, mãe, irmão, pode ser alguém próximo também compondo renda, tá? E aqui em home, eu eu não citei aqui, mas tem outros complicadores, tá? que a gente não estaria prevendo aqui. Home pode ter mais participantes. Eu tô falando do cônjug de pessoas com pondo renda, mas eh home pode ter n pessoas participando de uma operação. Então a gente talvez poderia começar com perfil de um participante ou participante cônjuge, mas em algum momento a gente teria que evoluir também um cenário que a gente aceite vários diferentes, né? Um garantidor, o cônjuge desse garantidor, eh múltiplos garantidores, porque o imóvel pode pertencer a várias pessoas, né? Então, eh, compondo renda por política a gente só pode ter duas pessoas, mas outros participantes podem ter inúmeros, tá? E tem um outro complicador aqui que é quando tem PJ relacionado, tá? Isso é um ponto que, pelo que eu vi em alto, a gente não tem essa preocupação com PJ. M. em home as PJ também são analisadas, tá? Então, por exemplo, posso pegar até o exemplo do meu lead, tá?

  
  

### **00:54:09**

  

**Ronaldo Dias:** Eh, ó, documentos. Vocês vão ver que tem a minha esposa, eu, a minha casa e a empresa da minha esposa. A minha esposa nem tava compondo renda nessa operação, mas eh a a gente analisou documentos da empresa dela também, tá? Então tem uma relação com com as PJs aqui, ainda que fosse um empréstimo PF, tem um empréstimo PJ, que aí é um outro mundo, tá? Eu posso ser empresário e pegou empréstimo como pessoa física. Eu posso, não sei se tá rolando atualmente, tá? Mas em alguns momentos a gente fez, ser uma empresa e pegar como empresa, tá? Então, mas aí acho que é um outro outro rolê que a gente não precisa se preocupar por agora, tá? Eu nem sei se estão fazendo, tá? Eh, deixa eu voltar aqui. Então, tem múltiplos participantes, tela de revisão, acho que também tem suas mudanças, né? Então, remover custo de Detran. Eh, tem a parte da garantia lá que tá específica de de veículo, teria com certeza ser um imóvel. Aqui pensando em a gente e evoluindo num cenário de olhando os componentes que a gente tem criado, sabe?

  
  

### **00:55:22**

  

**Ronaldo Dias:** Não precisa estar não teria talvez na primeira entrega. Acho que eu nem chegaria nessa revisão aqui. Pode falar, Raul.

**Raul Sobota:** Ô Ronaldo, só pensando aqui alto, essa revisão, a revisão da proposta, né, da oferta em home equity, seria seria praticamente aquele o que a gente chamava de crédito pós laudo, né, que a gente sempre quis ter,

**Ronaldo Dias:** É exato.

**Raul Sobota:** né?

**Ronaldo Dias:** Eu acho que seria mais ou menos o equivalente a isso,

**Raul Sobota:** Tá boa.

**Ronaldo Dias:** porque daqui iria paraa emissão. Eh, aí eu coloquei a hub transversal, né, que é mais ou menos como a gente tem. E da parte aqui de backoffice, né? Então aqui tem muito amarelinho porque teoria tem muita decisão assistida para fazer, né? Eh, eu coloquei amarelo porque em teoria a base existe, mas a gente vai entender que tem muita tarefa aqui para ser feita. E algumas caixinhas dessa, que nem é do jurídico, eh, eu coloquei uma caixinha aqui para simplificar o desenho, porque na verdade isso aqui explode um monte de tarefas relacionadas à análise jurídica, tá?

  
  

### **00:56:17**

  

**Ronaldo Dias:** Aí a gente vai ter que rever processo, entender o que a gente agrupa, se a gente faz igual o que é, se a gente muda. Então, temos que, conforme a gente for avançando, a gente entende melhor, tá? Eh, já adiantando para vocês no último minuto aqui, eh, o Aurélio já sugeriu da gente não ir até contrato, tá? O contrato é uma parte super complexa, então essa etapa final eh, a gente já poderia considerar fora do do escopo do Q4. Eu tô puxando essa linha para antes, tá? Eh, eu fiz uma sugestão da gente mais ou tentar fazer o que seria o auto serviço de home hoje, né, e chegar até a etapa de laudo. Depois disso, a gente transborda na esteiraantiga, tá? O transbording home eu acredito que seja mais simples que o de auto, porque se a gente atualiza eh a ficha do home core, né, basicamente ali fazer um post em alguns end points do home core. Eh, avançar o cliente paraa frente no fluxo é muito simples no Camunda, tá? Eu poderia deixar a instância do Camunda ser criada aqui.

  
  

### **00:57:36**

  

**Ronaldo Dias:** Vamos dizer que a gente cria um lead, pensar um pouco em solução do que eu imaginei, tá? A gente pode criar um lead para todo mundo. Se o lead for da esteira nova, a gente pausa ele aqui em algum alguma caixinha aqui no no começo, tá? Eh, e depois a gente pode simplesmente puxa uma linha pro ponto onde a gente quer colocar ele depois, tá? Ou bota uma bolinha dessa aqui de go, sabe? eh, dá para você, você consegue manipular o ponto para onde ele vai. E acho que a gente tem pouca preocupação com retrocompatibilidade aqui, tá? Acho que o máximo que a gente teria que rodar, talvez por segurança, eu rodaria a caixinha que já tem aqui, que é basicamente copiar e colar ela e colocar no fluxo, que calcula o AP e propaga pros sistemas. Eu eu manter isso funcionando. E a caixinha da análise de crédito que é garante que vai est atualizados todos os sistemas. O resto, de resto, é transparente. Aqui eu imagino que quebraria zero coisas se a gente movimentar, sei lá, do começo aqui mais para frente, tá?

  
  

### **00:58:39**

  

**Ronaldo Dias:** Eh, o único ponto é que se a gente propagar documento, que é o que tá aqui, né, a gente provavelmente escreveria em documents e não usa documents hoje, então teria que replicar pro pra estrutura de documentos do core. Então, é um ponto pra gente pensar aqui se a gente eh levar com consideração na área do do esforço aqui também, tá? Mas me parece mais factível do que a gente tentar percorrer a linha inteira, tá? Porque é muita, muita tarefa. Deixa eu tentar abrir o tarifitas só para vocês terem uma ideia aqui. Esse é o tarefador de home. Eh, e essa é a lista de tarefas que existem em home hoje no Camunda. É só tudo isso aqui. Se a gente for replicar tudo, eu acho que é bastante decisão assistida. Tá? Algumas são muito simples, tá gente? Algumas não tem formulários, às vezes é só tipo concluir, tá? Mas tem tarefas que tem formulários, tem tarefas que são mais complexas, tem tarefas que não vão precisar existir, né? que tão, por exemplo, na minha leitura estão em processamento.

  
  

### **00:59:50**

  

**Ronaldo Dias:** São essas duas aqui, acho que não precisariam existir. Eh, prudo nem existe mais na BU hoje. Então, essas quatro aqui não existem mais pré laudo. Eh, mas aí, por exemplo, o que eu comentei aqui de jurídico, a gente tem muita tarefa de jurídico, tá? Então, aqui que eu falei que pode ser um embrolho bem grande pra gente avançar, tá? Mas aí eu tô vendendo pra gente olhar para isso no próximo ano. Vamos resolver pelo menos até laudo, que eu acho que é bem factível, tá? Eh, falou que eu conheço testeira, acho que eu conheço ali de velocidade que a gente desenvolve as coisas e a gente pode contar com o apoio de control, de trust, CJus. Eu acho que a gente tem tem tudo ali para para avançar legal. Beleza, turma, dúvidas? Todo mundo quietinho,

**Renan Santos:** muita dúvida aí,

**Ronaldo Dias:** muita dúvida. Boa. Mas acho que dá para fazer o seguinte,

**Renan Santos:** mas a gente vai aprendendo ao longo do tempo.

**Ronaldo Dias:** eu vou Pode falar, pode falar.

  
  

### **01:01:01**

  

**Renan Santos:** A gente vai aprendendo ao longo do tempo. mesmo pegar o macro assim de cara é é difícil,

**Ronaldo Dias:** Boa. É,

**Renan Santos:** mas aos poucos a gente vai entrando no micro de cada etapa ali para entender melhor. Ja.

**Ronaldo Dias:** boa. Eu vou fazer o seguinte, eu vou puxar uma outra sessão eh entre amanhã e sexta para tentar descer um pouco mais a nível sistêmico, mas aí a gente não vai tão até o fim desteira ali, até que o fim de esteira não tem sistema, né? a gente pode focar mais no início ali quando a gente que a gente vai ter um um ação inicial, sabe? Então, focar mais essa etapa de criação de lead pequício do processo ali no Camunda. Eu acho que dá para mais materializar um pouco mais essas partes, que acho que é o que vai agregar mais pra gente nos primeiros refinamentos, tá?

**Renan Santos:** Boa.

**Ronaldo Dias:** Mas aqui a ideia era mais dar uma visão do como o produto funciona, tá? user mais map aí geral porque tem diferenças em relação ao que é alto, né?

  
  

### **01:01:59**

  

**Renato Filippelli:** A gente vai por essa estratégia de engenharia reversa ou a gente vai tentar pensar em pegar o necessidade de negócio e aplicar nas arquitetura nova?

**Ronaldo Dias:** Eu acho que melhor a gente pela necessidade de negócio até pra gente pensar coisas, tá? Mas vai que a gente esbarra em um ponto que as pessoas não sabem como funcionam, a gente vai ter que entender um pouquinho. Então, por exemplo, eh, política de crédito, análise de crédito, eu acho que aqui a gente não vai ter muito como não fugir de um deep dive ali com motores. Acho que eles já têm esse trabalho feito até de qu o que precisa paraa política, redesenhar a política e talvez do nosso lado entender que valores que usam, como que é calculado isso. talvez você vai ter que dar um tip no código para entender, tá? Mas acho que o restante acho que a gente não deveria se amarrar tanto ao passado, tá? Porque não é porque tá lá feito o que é o ideal. Acho que a gente fez um pouco disso também em alto, né?

  
  

### **01:02:55**

  

**Ronaldo Dias:** a gente em alguns momentos eh a gente seguiu muito o que a a gente entendia que era a solução e em momentos pontuais a gente dava uma olhada como a bio antiga resolvia, porque às vezes parecia que um tinha uma luz que foi resolvida lá e a gente queria entender como foi feito.

**Renan Santos:** Boa. Essa linha da dúvida do Renato, acho que o quanto antes a gente conseguir fechar um entregável, que a gente pretende entregar no quarter ou como primeira entrega, que não seja até o final do quarto que seja uma primeira entrega, acho que é legal pra gente conseguir focando focando nisso, porque acho importante a gente conhecer a esteira inteira, mas se a gente for atacar uma parte da esteira, acho importante a gente estar no no aprofundar nessa parte específica que a gente vai tocar. Se for ali o início, como é a proposta, focar ali no início, né, que acho que é a tua ideia da próxima conversa ali, eh, mas fechar isso como entregável, se é isso que a gente vai conseguir entregar mesmo. A gente tava naquela discussão do percentual, 5% e tudo mais.

  
  

### **01:03:53**

  

**Renan Santos:** Acho que para mim isso que ainda não tá claro. a gente já consegue fechar agora um escopo de resolver até a oferta, por exemplo, e isso seria o nosso empregável, ou se a gente ainda tem essa discussão para ter com a PU de home, se a gente consegue ou não consegue seguir essa decisão.

**Ronaldo Dias:** Temos temos essa discussão, tá? Eu ia até esse esse recorte aqui foi muito recorte engenharia, tá? Eh, eu acho que a gente tem que garantir que tá ventilado e alinhado com todo mundo, tá? Eu cheguei a citar esse ponto numa conversa com a com a Rebeca, mas citar não significa que ela concordou. Acho que tem que tem que validar com ela, com Maçã. E acho que o Maçã já já ouviu minha proposta, né? Mas acho que a gente tem com trabalho também com com Ronaldo,com Sérgio, não sei quem, com quem exatamente a gente precisa alinhar esse escopo ou se é algo que a gente poderia fechar mais com a Rebeca ali. Então é algo que eu tenho lição de casa aqui para validar com a San, tá?

  
  

### **01:04:58**

  

**Renan Santos:** Perfeito. Vamos considerar isso por enquanto e se aprofundar nesse nesseira, né? Se chegar lá questão de 5% aí muda bastante. A gente tem que ver o perfil de lead, tem que ver uma versão simplificada de esteira para esse perfil de lead. Mas enfim, vamos esperar essa decisão para ter certeza.

**Ronaldo Dias:** Boa. É, eu eu prefiro fazer uma parte bem feita e que a gente vai ganhando do baseline ou empatando pelo menos, porque talvez a gente avançar muito de forma superficial e tem que lutar para essa conversão depois, sabe? E eu acho que a gente teria muita dificuldade.

**Renan Santos:** Boa. Perfeito.

**Ronaldo Dias:** Acho que se fosse um perfil para poder seguir até o final, teria que ser topar, porque aí pula muita coisa. Qualquer outro perfil a gente, vocês viram o tanto de tarefa que tem, né? Por mais que a gente automatize esse processo de criação de tarefa, eh, é, é bastante coisa, né? Até pra gente pensar em discovery, upstream, a gente não sair só reproduzindo o que tá lá, sabe?

  
  

### **01:05:52**

  

**Ronaldo Dias:** Porque não necessariamente o que tá lá é o melhor. a gente quiser refletir, parar para pensar, acho que vai seria muita coisa pra gente fazer.

**Renan Santos:** orientação

**Ronaldo Dias:** Mas é, temos que combinar com com os russos aí, como diz o ditado. Beleza, turma.

**Renan Santos:** beleza.

**Ronaldo Dias:** O que pensei para hoje é só tudo isso.

**Renan Santos:** Eh, acho que de próximo,

**Ronaldo Dias:** Vai ter bastante tempo vocês ganharam imersão.

**Renan Santos:** é, até você comentou da gente fazer um team building. Eu tava pensando se a gente conseguiria fazer essa semana ainda para aproveitar o Renato férias, né? Ele tá de férias,

**Ronaldo Dias:** É.

**Renan Santos:** né? Eh, mas a agenda vai ser muito difícil entre hoje e amanhã pra gente conseguir. E mas no pior do caso, a gente já inicia alguma coisa ali na segunda-feira mesmo, pega um horário na segunda, porque acho que a gente tá um tempo muito curto aqui para gerar alguma coisa pros debs, né?

**Ronaldo Dias:** Exato.

**Renan Santos:** Já na já no segundo.

**Ronaldo Dias:** Eu que eu imagino a gente refinando semana que vem ainda, sabe?

  
  

### **01:06:51**

  

**Ronaldo Dias:** Não, até a tarde que eu tava comentando com acho que foi com Akira,com a né? Eh, imagino vocês ganhando o mínimo de banho de loja aqui, entendendo um pouco do escopo e a gente no começo da semana que vem eh refinando e salameados da semana que vem a gente conseguindo pôr a mão na massa. A gente consegui fazer antes disso melhor, mas eh eu acho que o tempo tá, o time tá bem bem curto pra gente fechar algo desse tipo, tá?

**Renan Santos:** Boa.

**Ronaldo Dias:** Até tem um trabalho Raul e Érica aqui também a gente, eh, produto, né? A gente tem que, não sei se a gente vai querer mudar alguma coisa da experiência, a gente vai muito exis com que é a BU hoje, se a gente vai querer rever alguma coisa. Tem uma proposta bem mais alto nível, acho que isso é um ponto que eu queria passar depois com vocês, que a Carol desenhou dividindo em Marcos, algumas premissas. Eu queria passar isso, essa visão para vocês, mas tá muito numa linha de visão, não tem algo materializado, a tela é desse jeito, sabe?

  
  

### **01:07:49**

  

**Ronaldo Dias:** Eh, então tem coisas do tipo, ah, vamos vender melhor coisas que a gente faz aqui dentro. Então é que eu que eu falei que eu do serviço de concierge, coisa do tipo, mas tem um lado de materializar que é o que a gente precisa fazer. Não sei se existe, eu não vi, mas eu acho que não tem, a gente teria que trabalhar, tá? E vale a nível de produto também, história, backlog, esse tipo de coisa.

**Raul Sobota:** Eu eu acho que vale a gente se aprofundar lá, porque assim, é um super material, tem muita coisa lá, mas acho que a gente tem que trazer um pouco mais paraa realidade assim do que que a gente vai conseguir encaixar agora, porque lá acho que tem algumas coisas já de tela, não tava tudo fechado, mas já tem. Eh, só que mesmo nas telas tem muita coisa que era visão de produtoe também lá no discovery que ela fez tinha muita coisa tipo a para o motor lá de checklist, pra régua, eh, propostas interessantes assim, mas que eu acho que não é o escopo agora, sabe?

  
  

### **01:08:42**

  

**Raul Sobota:** Então é mais pra gente quebrar assim.

**Ronaldo Dias:** É,

**Raul Sobota:** Aleluia.

**Ronaldo Dias:** e aqui vale a gente ponderar também tem um aprendizado, né, de auto. Eh, a gente obviamente pode trazer mudanças, mas também a gente tem que tomar um pouco de cuidado porque mudanças que a gente não testou, às vezes é uma hipótese, a gente pode ser bom Não pode ser ruim, aí a gente não consegue isolar se é uma falta de feature, se é alguma coisa que não traz a mesma conversão. Então a gente também tem que ter ter esse olhar mais crítico ali. Então eu vejo a gente amadurecendo um pouco mais essas coisas aí eh durante essa semana. Eu acho que paraa semana que vem, muito provavelmente, eu vejo a gente mais numa linha de eh segmentação de público, estruturando a a esteira base. É um trabalho mais de infraestrutura aqui da nova esteira. do que em tela inicialmente. Eu acho que por a gente já no primeiro momento vai est conseguindo colocar um componente ali em tela. Eu imagino a gente subir no orquestrador novo, mais ou menos como fez o workflow ali para eh NR, o um fork do autoacte lo imagino eu, para para virar um, não sei se vai ser um fork, mas eu acho que não dá para manter um auto, mas um serviço equivalente a ele.

  
  

### **01:09:59**

  

**Ronaldo Dias:** Então teria que

**Renan Santos:** Já tem uma ideia ali já que o Renato trouxe de de sistema ali,

**Ronaldo Dias:** boa

**Renan Santos:** eh, para fazer já um sistema novo que vai unificar para ter essa dependência de grar um para cada um. Eu tem algo nessa linha. Eh, e ele colocou umas outras coisas lá que acho que é mais futuro, tá na trad ali de já trocar o low application para application. Muito complexo, mas enfim,

**Ronaldo Dias:** ó ousado,

**Renan Santos:** tá lá a ideia.

**Ronaldo Dias:** hein?

**Renan Santos:** É, e enfim, já tem uma ideia ali. Eu tinha pedido até para ele aproveitar antes das férias fazer esse processo já, né, pro time já ter o serviço pronto para começar a aplicar quando precisasse. Eh, já com essa estrutura decidida, tava estava na dúvida, a gente como ficaria. Então, parece que já decidiram, já tem DR, já tá tudo certinho ali, tá vazio aí no repositório, mas já tem ideia de como ele vai funcionar. Eh, então, desse nesse sentido, tá OK. Acho que o só só não sei o que a gente vai colocar lá.

  
  

### **01:10:48**

  

**Renan Santos:** Esse é o ponto. Não sei como é que a gente começa, que que vai ser esse workflow, acho que é mais discussão. Eu tô imaginando para semana que vem, que você comentou de refinamento, é talvez a gente entrar nos detalhes ali do que a gente tem que repassar para motores. Então, tipo, ah, como é hoje o cálculo de renda lá deles, que a gente tem que deir qual o sistema, ver quais são as regras para passar paraos motores entender isso. A questão dos tempos que eu perguntei, a gente já tem muito bom ali já até també separadinho por etapa, né? Quantos segundos a gente vai de cada um. Então,

**Ronaldo Dias:** Exato.

**Renan Santos:** se a gente quiser planejar uma melhoria de performance, a gente já tem ali uma base, né, para para onde partir. E no geral acho que é isso. Depende um pouco do escope que a gente vai pegar. Se for ponta a ponta, a gente foca algumas coisas. Se for a fit ali inicial, a gente foca em outras.

  
  

### **01:11:31**

  

**Renan Santos:** Tendo essa certeza, a gente já consegue direcionar o Vinie o e o Gustavo na na semana que vem para começar a entender código, olhar código, desde uma semana muito mais de pesquisa do que de de escrita mesmo.

**Ronaldo Dias:** implementação. É, tem outra coisa que a gente precisa ver também. Home usa lap, person, mas com exceção de asset usa versões muito magras. É, popula coisa, sabe? Popula de forma síncrona,

**Renan Santos:** Boa,

**Ronaldo Dias:** então sempre que muda Tual lá atualizado,

**Renan Santos:** maravilha.

**Ronaldo Dias:** Mas popula pouca coisa. Então, muito provavelmente vão faltar campos. E acho que vale também esse exercício da gente ver, tipo, o que que tá representado,

**Renan Santos:** Perfeito.

**Ronaldo Dias:** o que não tá. Pode ser que a gente esbarre em coisas que não tão não tão representadas em plataforma. Mas gente, estouramos bastante aqui. O Renan já tá até com a família aí. Nós já conhecemos até a imaginou que a sua filha

**Renan Santos:** É, eu tava eu tava com a tela do Slack aberta dela não ver que eu tenho reunião.

  
  

### **01:12:20**

  

**Ronaldo Dias:** e a não é bom que nós conhece a

**Renan Santos:** Aí ela veio só causa de vergonha.

**Ronaldo Dias:** família. E o o o Akiratava no escuro, acendeu até a luz aqui porque tava trevoso. Eles não dá nem mais para ver ele.

**Gustavo Akira Uekita:** É, já não tava vendo mais nada.

**Renan Santos:** anoitecendo. Boa, galera, mas é isso.

**Ronaldo Dias:** Boa.

**Renan Santos:** Acho que eh vamos vamos acho que principalmente Raul, Érica aqui que vão ter contestos muito divididos, né, cara, a gente conseguir ver o que que a gente consegue, como a gente consegue se dividir aqui. Perk Streeting tem coisas, imagino que os outros temas ali que a gente tem, sempre tem alguma coisinha chegando. Então é de se organizar e enfim, cuidado ali. Acho que eu conversei com o Vini querendo passar pro Gustavo também aqui vocês participarem mais desse stream para conseguirem conversar com as áreas, participar de conversa de negócio, para não ficar tão dependente da gente levar alguma coisa pr ones também conseguirem buscar essas informações, tá? Vocês vão participar mais de conversa do que vocês costumam participar, não sei se o Gustavo lá do time dele, né? Mas o Vin aqui a gente protege mais, a gente deixa mais livre o time para rodar, né? Agora vocês vão ter mais essa essa participação mais ativa, tá? Mais economia ali para vocês conversam com o negócio e tal. Acho que vai vai mudar um pouquinho o dia a dia.

**Ronaldo Dias:** Boa,

**Renan Santos:** Valeu, galera.

**Ronaldo Dias:** galinha.

**Renan Santos:** Vou obster mais que eu falo demais. Tem que desligar.

**Ronaldo Dias:** Tá lascou. Juntou e o Renan. Então,

**Renan Santos:** É,

**Ronaldo Dias:** ai valeu galera,

**Renan Santos:** valeu aí.

**Raul Sobota:** Valeu,

**Erika Miwa Takahama:** Valeu,

**Raul Sobota:** gente.

**Erika Miwa Takahama:** pessoal.

**Ronaldo Dias:** para vocês.

**Gustavo Akira Uekita:** Пос Yeah.

**Vinicius Rodrigues:** C

  
  

### **A transcrição foi encerrada após 01:13:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr