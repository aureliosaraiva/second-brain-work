# **ð Observações**  

 out. 28, 2026

## **Technology Leadership Sync**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Technology Leadership Sync](https://calendar.google.com/calendar/event?eid=NHYyNWNtOTNzZ3VwcXBtcXBpMWRuMTBpamxfMjAyNjEwMjhUMTQwMDAwWiByYWZhZWwubGVvbmFyZG9AY3JlZGl0YXMuY29tLmJy) [Notes - Technology Leadership Sync](https://docs.google.com/document/d/1sJt3_rjYqY1e7Y396TM4A07i_NuQIbkisJ_h8yFr6HU/edit)

  
  

### **Resumo**

Reunião de liderança com debate sobre arquitetura de dados e autonomia técnica via plataformas.  
  
**Decisão de Esquema de Banco**  
Decisão de arquitetura prioriza a visibilidade estrutural obrigatória de bancos transacionais no Developer Hub para níveis 0 e 1.  
  
**Fluxo de Ingestão e Kafka**  
Discussão abordou gargalos operacionais no uso do Kafka e alternativas para otimizar o fluxo de ingestão de dados.  
  
**Cultura e Autonomia Técnica**  
Críticas à burocracia baseada em chamados resultaram no compromisso de criar uma planilha para gestão de responsabilidades.

  
  

### **Decisões**

## **Alinhada**

  - **Obrigatoriedade de publicação de esquemas transacionais** Ficou acordado que a publicação da estrutura de esquemas de bancos de dados transacionais no Backstage é obrigatória para aplicações tier 0 e tier 1, com foco inicial exclusivo em visibilidade sem impor governança restritiva de alteração.
  - **Exclusão temporária do ambiente analítico na ADR** Ficou alinhado que a camada analítica e a gestão de esquemas do Kafka serão mantidas intencionalmente fora do escopo desta ADR inicial para evitar complexidade excessiva e focar no transacional.
  - **Adoção de planilha para rastreio de problemas** Estabelecimento do uso de uma planilha de acompanhamento com atribuição de responsáveis para gerenciar problemas recorrentes.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Enviar PRs: Disponibilizar os 4 PRs de anexo no canal após o encerramento da reunião.
  - \[Eduardo Costa\] Revisar ADR: Analisar detalhadamente o documento de decisão de arquitetura sobre esquemas.
  - \[Jonattas Pedroso\] Criar planilha de acompanhamento: Criar um modelo de documento para elencar problemas, responsáveis e status de cada item discutido. O objetivo é evitar a recorrência de temas não resolvidos.
  - \[Rafael Leonardo\] Resumir ADR de esquema: Gerar um resumo sobre a ADR de esquema, esclarecendo os conceitos de tempo real próximo e uso de Kafka. Incluir os pontos de discussão para alinhar a equipe.
  - \[Rafael Leonardo\] Anunciar ADR: Realizar o anúncio da ADR no canal de liderança técnica. Integrar a discussão à planilha de acompanhamento dos temas.
  - \[Felipe Dias\] Definir conceito NRT: Formalizar a definição de tempo real próximo para a empresa. Colaborar com a equipe para garantir que todos utilizem o mesmo conceito.
  - \[Felipe Dias\] Liberar acessos: Conceder os acessos necessários para a equipe agora que atua diretamente na plataforma de dados. Executar esta tarefa dado o quórum reduzido e a necessidade técnica atual.

  
  

### **Detalhes**

**Frequência e Valor do Fórum de Liderança Técnica**: Felipe Dias questionou a consistência e a frequência das reuniões do fórum, levantando dúvidas sobre conflitos de agenda e a utilidade contínua do espaço. Rafael Leonardo e Aurélio Saraiva ponderaram que a baixa recorrência e a normalização da ausência ocorrem porque boa parte do valor é direcionada para conversas diretas via mensagens diretas com Aurélio Saraiva ou Zanon, sugerindo que o formato atual carece de tracionamento. O grupo debateu a possibilidade de alterar o horário ou reavaliar o propósito das reuniões.

-----

**Proposta de Decisão de Arquitetura para Publicação de Esquema de Banco de Dados**: Rafael Leonardo introduziu uma nova decisão de arquitetura discutida previamente de forma privada com Aurélio Saraiva, focada na obrigatoriedade de publicação de esquemas de banco de dados no Developer Hub. O problema central decorre de dificuldades enfrentadas pelos times de Informação e Segurança e de Bancos de Dados e Engenharia de Confiabilidade, que carecem de visibilidade sobre os esquemas relacionais das aplicações. Aurélio Saraiva e Rafael Leonardo concordaram que o foco inicial deve ser estritamente na visibilidade estrutural, sem impor governança restritiva sobre comandos de alteração de tabela (\*alter table\*) em um primeiro momento.

-----

**Fases e Aprendizados na Gestão de Esquemas**: Felipe Dias resgatou tentativas anteriores infrutíferas de impor um modelo rígido de controle de esquemas em aplicações e fluxos de dados, citando anomalias como o uso de campos de texto livre no Kafka para contornar validações. Aurélio Saraiva argumentou que o modelo anterior falhou por tentar forçar controle excessivo em vez de priorizar a transparência. Como consenso, Rafael Leonardo e Aurélio Saraiva estabeleceram que a primeira etapa consiste em estruturar os esquemas nos repositórios para consumo via \*Backstage\*, deixando análises de impacto e governança avançada para etapas posteriores.

-----

**Mecânica de Publicação e Integração no Developer Hub**: Rafael Leonardo detalhou que a decisão de arquitetura não impõe um mecanismo técnico fechado, exigindo apenas a publicação obrigatória para aplicações de nível de criticidade 0 e 1. Como exemplos de implementação não invasiva, Rafael Leonardo mencionou o uso de \*pipelines\* na experiência de desenvolvimento para aplicações em Kotlin utilizando Spring Boot e exemplos em Ruby na autenticação. Rafael Leonardo comprometeu-se a enviar quatro solicitações de alteração (\*pull requests\*) como anexo e demonstrar uma simulação de execução no Developer Hub.

-----

**Prevenção de Incidentes e Transparência de Transações**: Rafael Leonardo argumentou que a visibilidade dos esquemas fornecerá insumos vitais para o time de Bancos de Dados e Engenharia de Confiabilidade e de Plataforma de Dados investigarem incidentes com agilidade. Como exemplo prático, Rafael Leonardo citou um incidente recente de indisponibilidade no serviço de autenticação causado por uma transação aberta sem tempo limite (\*timeout\*) de bloqueio, cuja resolução teria sido acelerada caso houvesse visibilidade prévia do esquema e parâmetros de banco. A adoção da medida visa transferir para a plataforma a capacidade geradora de impacto por meio de ferramentas customizadas e agentes.

-----

**Integração de Contratos de Dados, Modelos de Inteligência Artificial e Metadados**: Felipe Dias destacou a existência do Open Metadata, ferramenta atualmente sob o contexto da plataforma de dados mas com risco de descontinuação em favor do Catálogo Unity da Databricks. Felipe Dias relatou testes realizados em modelos de aprendizado de máquina onde falhas em contratos de dados e falta de validações de limites em campos causaram falhas em modelos por inserções de valores nulos ou numéricos não tratados. Felipe Dias enfatizou a importância de padronizar contratos e bibliotecas de validação, além de registrar o histórico de incidentes de ingestão para gerar conscientização nas equipes sobre o impacto de alterações não comunicadas.

-----

**Escopo da Decisão de Arquitetura em Bancos Transacionais e Classificação de Dados**: Rafael Leonardo esclareceu que o escopo da decisão de arquitetura restringe-se exclusivamente a bancos relacionais transacionais (como RDS, Aurora e SQL Server), excluindo intencionalmente fluxos do Kafka e a camada analítica tratada no Databricks. Eduardo Costa indagou sobre mapeamentos semânticos e visibilidade centralizada de bases ativas com ingestão, ao que Rafael Leonardo respondeu que a ferramenta introduz uma mecânica de classificação de dados sensíveis (como informações de identificação pessoal ou PII) para atender a demandas de segurança da informação. A aplicação é recomendada para todos os níveis de criticidade, sendo obrigatória para níveis 0 e 1, altamente recomendada para nível 2, e dispensável para nível 3.

-----

**Otimização do Fluxo de Ingestão e Redução de Fricção Operacional**: Rafael Leonardo apresentou uma hipótese complementar para inverter o fluxo atual de ingestão gerenciado pelo time de Bancos de Dados e Engenharia de Confiabilidade e Plataforma de Dados, visando mitigar tarefas repetitivas e atrasos operacionais. O processo atual exige a abertura de chamados, criação manual de usuários administradores e revisões demoradas em Terraform. Rafael Leonardo propôs que o time de dados especifique na documentação de ciclo de vida as tabelas desejadas para ingestão, permitindo inferências automáticas em tempo de revisão de código para alertar sobre possíveis quebras de contratos sem suprimir a autonomia das pessoas desenvolvedoras. Aurélio Saraiva recomendou manter essa frente separada da decisão principal de esquemas para evitar complexidade excessiva no curto prazo.

-----

**Arquitetura Orientada a Eventos versus Ingestão Direta de Bancos Relacionais**: Jonattas Pedroso questionou se a empresa não deveria priorizar uma abordagem estritamente orientada a eventos via Kafka em vez de replicar tabelas inteiras diretamente para o ambiente analítico, citando vantagens de custo, redução de dados desnecessários e obtenção de dados em tempo quase real. Rafael Leonardo concordou no aspecto arquitetural, reconhecendo que a replicação via Kafka é mais barata que serviços dedicados, mas explicou que a adoção em massa de eventos ainda sofre com barreiras de fricção na plataforma atual. Rafael Leonardo destacou que a transição para clusters segregados para cargas transacionais e analíticas faz sentido organizacional, mas exige suporte estrutural e transferência de conhecimento.

-----

**Experiência de Desenvolvimento e Barreiras de Acesso ao Kafka**: Felipe Dias e Rafael Leonardo discutiram os gargalos operacionais no uso do Kafka, incluindo a dependência de chamados para o robô de infraestrutura, dificuldades na criação de tópicos, listas de controle de acesso restritas e a falta de visibilidade em tempo de execução. Felipe Dias apontou que a plataforma Confluent impunha restrições severas de granularidade de acesso, limitando o painel a permissões totais ou nulas. Rafael Leonardo acrescentou que a Confluent evoluiu em termos de gestão de acesso e que conceder permissões de apenas leitura a todas as pessoas desenvolvedoras para inspeção de partições e fluxo produtivo resolveria grande parte das fricções atuais sem comprometer a segurança.

-----

**Monitoramento em Tempo Quase Real e Utilização do Datadog**: Rafael Leonardo e Jonattas Pedroso debateram o uso do Datadog por equipes de negócio para acompanhamento de fluxos operacionais em tempo quase real com atraso de aproximadamente um minuto. Jonattas Pedroso criticou a proliferação desregulada de ferramentas de visualização de dados de negócio dentro de uma ferramenta de observabilidade e defendeu a normalização de conceitos e ferramentas oficiais como o QuickSight ou Databricks. Rafael Leonardo explicou que a equipe de fundação tentou restringir o uso, mas recuou devido à alta adoção orgânica pelas áreas de negócio, culminando na criação de regras restritas de permissão e retenção para dashboards específicos no Datadog.

-----

**Cultura Baseada em Chamados, Burocracia e Autonomia Técnica**: Jonattas Pedroso expressou forte frustração com o modelo excessivamente burocrático baseado em chamados, citando uma experiência recente onde chamados de dados foram sumariamente cancelados e reabertos por erros de esquema, gerando violações de prazos de atendimento. Jonattas Pedroso argumentou que a empresa possui um porte tecnológico pequeno e não deve mimetizar a burocracia de grandes instituições financeiras, defendendo a priorização de interações humanas, empatia e autonomia técnica. Jonattas Pedroso criticou a restrição de implantações em produção até mesmo para níveis seniores, defendendo o princípio de conferir autonomia atrelada à responsabilidade individual em vez de centralização excessiva.

-----

**Proposta de Planilha para Gestão de Problemas e Responsabilidades**: Jonattas Pedroso sugere a criação e o uso de uma planilha para elencar problemas recorrentes, definir responsáveis (\*ownership\*) e acompanhar o \*status\* das demandas, evitando que a equipe reexamine os mesmos assuntos a cada dois ou três meses sem evolução, conforme reclamação feita em um encontro presencial anterior. Jonattas Pedroso se dispõe a elaborar um modelo simples para iniciar esse acompanhamento e trazer pragmatismo para a resolução dos temas.

-----

**Resumo da Decisão de Arquitetura e Modelo de Autonomia**: Rafael Leonardo concorda integralmente com a sugestão e se compromete a elaborar um resumo sobre o escopo da Decisão de Arquitetura (ADR) de esquema, além de levantar pontos sobre o uso de \*near-real-time\* e Kafka. Rafael Leonardo cita como referência o modelo da área de \*foundation\* da Creditas, que possui uma função dedicada para profissionais \*principals\* com maior autonomia no Kubernetes, atrelada a logs de auditoria e \*accountability\*. Ficou acordado que Jonattas Pedroso puxará o modelo da planilha e fará o anúncio no \*Technology Leadership\*, enquanto Rafael Leonardo fará o anúncio da ADR.

-----

**Contexto de Acessos e Alinhamento sobre a Decisão de Arquitetura**: Felipe Dias esclarece seu contexto atual na plataforma de dados (\*data platform\*), apontando que anteriormente havia restrições de atuação devido a outras pessoas responsáveis e que o tema de acessos sempre foi delicado. Com a liberação por parte de Thiago, Felipe Dias indica que agora consegue liberar acessos para o grupo. Adicionalmente, Felipe Dias relata que já respondeu sobre a ADR, se compromete a adicionar mais pontos e ajudará a expressar os conceitos de \*near-real-time\*.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=tj38CSSjOqTmrzYZ0Z__DxIYOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis