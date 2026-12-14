# **ð Observações**  

 out. 20, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjEwMjBUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Reunião de alinhamento estratégico com foco em melhorias e gestão de filas de crédito e formalização.  
  
**Melhorias de Formalização**  
Discussão de solicitações de melhorias e priorização do roadmap principal de crédito.  
  
**Regras de Filas**  
Definição de filas específicas e critérios de SLA para a carteira de crédito.  
  
**Alçadas de Crédito**  
Análise de requisitos regulatórios e planejamento de discovery para aprovação de valores altos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adiamento da tratativa de filas por alçadas de crédito** A discussão sobre como lidar com as filas de atendimento por faixas de alçadas de crédito foi postergada aguardando um alinhamento de discovery com o time de crédito.
  - **Adiamento da prioridade de edição de chave Pix** A priorização para o desenvolvimento da funcionalidade de edição de chave Pix foi postergada para ser reavaliada em discussões futuras sobre edição de dados.

  

## **Alinhada**

  - **Priorização da carteira de crédito** A equipe alinhou que a carteira de crédito será a prioridade principal para o início do desenvolvimento.
  - **Gestão de filas pelos líderes** Ficou acordado que os líderes poderão alterar as ordens de prioridade e os SLAs diretamente na tabela do sistema, sem necessidade de alteração de código.
  - **Simplificação das regras de alçada** A implementação inicial de crédito não contemplará alçadas complexas, mantendo todos os analistas participando de todas as filas.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar filas: Criar as filas de análise de crédito e realizar a associação dos colaboradores no Zorro.
  - \[Naionara Ramos De Maceda\] Configurar permissões: Definir restrições de acesso para impedir que líderes de equipe criem ou excluam filas.
  - \[Renan Santos\] Orientar líderes: Explicar aos líderes de equipe como gerenciar as regras de priorização e a configuração das filas.
  - \[Renan Santos\] Definir regras: Estabelecer as regras de priorização para a carteira de crédito conforme as informações recebidas da Lilia.
  - \[Naionara Ramos De Maceda, Kauan Takeda\] Realizar Discovery de Filas: Mapear funcionalidades do Zorro e requisitos das filas de crédito. Levantar dúvidas técnicas e funcionais para o time de crédito.
  - \[Naionara Ramos De Maceda, Kauan Takeda\] Agendar Reunião com Lilian: Marcar reunião com Lilian para definir necessidade de alçadas e regras de priorização de crédito. Confirmar a necessidade da presença do Flavio.
  - \[Renan Santos\] Gerar Artefato de Melhorias: Criar documento em HTML ou PDF com as melhorias mapeadas. Disponibilizar o arquivo para a revisão da Erika.
  - \[Erika Miwa Takahama\] Revisar Artefato: Validar funcionalidades e melhorias descritas no artefato gerado. Confirmar se os pontos fazem sentido para o projeto antes de entrar em férias.

  
  

### **Detalhes**

**Melhorias na Esteira de Formalização e Priorização do Roadmap**: Tatiana Nogueira informou que uma reunião com o time de formalização gerou diversas solicitações de melhorias, incluindo restringir o cadastro externo de IQ para um único boleto e linha por cadastro, manter múltiplos boletos liberados para multas e licenciamento, marcar o CNPJ como opcional no cadastro de débitos e permitir datas de vencimento no passado. Ronaldo Dias relatou que as telas estavam paradas em validação de renda. Renan Santos e Ronaldo Dias argumentaram que, a menos que esses itens sejam bloqueantes, devem ser deixados em segundo plano para priorizar o roadmap principal de crédito, entendimento apoiado por Tatiana Nogueira.

-----

**Gestão de Casos de IQ e Planilhas de Acompanhamento**: Tatiana Nogueira mencionou dificuldades na gestão de planilhas para o acompanhamento de IQ. Naionara Ramos De Maceda explicou que as solicitações recebidas já constavam em planilhas anteriores por terem sido abandonadas, gerando dúvidas sobre a necessidade de duplicá-las ou marcá-las com tags específicas. Renan Santos interveio para direcionar a equipe para os itens pendentes da pauta.

-----

**Priorização da Carteira de Crédito e Regras de Filas**: Renan Santos definiu que a prioridade atual é a carteira de crédito e compartilhou a tela para discutir a definição de filas específicas com base em regras fornecidas por Lilia. A implementação exige criar filas, associar pessoas específicas no Zorro e derivar propostas por subtimes de acordo com o ticket do crédito, embora Renan Santos tenha ressaltado dúvidas quanto à aplicação prática do conceito de ticket em crédito.

-----

**Alçadas de Aprovação de Crédito e Escalonamento para Diretoria**: Renan Santos e Ronaldo Dias discutiram os cenários em que créditos de valores muito altos exigem aprovação de diretores e vice-presidências de risco (como Rômulo e Flávio), que não acessam diretamente a aplicação ou o backoffice. Atualmente, o processo de escalonamento ocorre por e-mail, com anexação de prints no MDO para comprovar a autorização. Renan Santos pontuou que, como o sistema não possui uma solução nativa para essa alçada fora das tarefas regulares, o tratamento dessas aprovações hierárquicas deve ser postergado para o futuro.

-----

**Reflexão sobre Priorização de Tarefas de Liberação na Formalização**: Renan Santos propôs uma reflexão sobre a priorização de tarefas de liberação na formalização, que chegam ao final da esteira. Naionara Ramos De Maceda relatou um caso em que uma tarefa de liberação chegou às 17h30 e só foi pega às 11h e pouco do dia seguinte, mesmo sendo a única na fila. Renan Santos concluiu que o tempo de espera decorreu de limitação de pessoal e falta de agilidade no atendimento, e não de falha na priorização.

-----

**Mecanismos de Fura-Fila e Notificações no Backoffice**: Erika Miwa Takahama questionou se existe um sistema de fura-fila para tarefas mais prioritárias. Renan Santos explicou que líderes de time (TLs) podem transferir e associar tarefas manualmente no Zorro ou visualizar tarefas abertas no backoffice, embora analistas não possam assumir tarefas diretamente sem intervenção da liderança. Renan Santos e Naionara Ramos De Maceda apontaram que a falta de notificações visíveis e específicas no backoffice prejudica a identificação imediata de novas tarefas pendentes.

-----

**Regras Comuns para as Filas de Crédito e Renda**: Renan Santos revisou as regras comuns para as filas de crédito e renda contidas em um documento PDF, determinando que análises em refluxo retornam primeiro, independentemente de horário ou ticket. Em seguida, aplica-se o critério de tempo de espera na fila (SLA dividido em faixas, como 24 horas ou mais atrasado, e 16 a 24 horas), seguido pela faixa de ticket mais alta, e por fim, o item mais antigo primeiro. Kauan Takeda colaborou na validação dos critérios de desempate e da ordem hierárquica das regras na função.

-----

**Prioridade Manual e Controle de SLA em Períodos de Alto Volume**: Renan Santos e Kauan Takeda analisaram a prioridade manual, recurso em que líderes de time podem marcar um CPF no buscador para passá-lo à frente de todas as análises, competindo com a prioridade zero. Adicionalmente, Naionara Ramos De Maceda e Renan Santos discutiram a trava de SLA para dias de volume alto, onde análises de tickets baixos poderiam ficar paradas indefinidamente devido à priorização exclusiva de valores altos, levantando dúvidas sobre a real necessidade técnica de inverter temporariamente as regras de SLA.

-----

**Configuração de Filas e Permissões de Líderes de Time no Zorro**: Naionara Ramos De Maceda explicou que a priorização das filas é lida por uma função no Zorro com base em valores numéricos associados a cada entidade de fila. Renan Santos confirmou que os líderes de time (TLs) devem ter acesso para modificar ordens, SLAs e parâmetros diretamente nas tabelas de filas sem necessidade de alterações de código. Naionara Ramos De Maceda sugeriu configurar permissões para que líderes de time possam editar parâmetros, mas fiquem bloqueados de criar ou apagar filas estruturais.

-----

**Estruturação de Filas por Faixas de Ticket em Crédito**: Renan Santos e Naionara Ramos De Maceda debateram se as faixas de ticket de crédito devem ser separadas em filas físicas distintas ou centralizadas em uma única fila com priorização lógica no código. Renan Santos levantou a opção de usar variáveis de ambiente para facilitar alterações futuras sem depender de alterações complexas de código, enquanto Naionara Ramos De Maceda pontuou o uso do CRM Bridge para enviar contextos específicos para o Zorro.

-----

**Análise de Critérios de Desempate e Subregras nas Filas**: Kauan Takeda, Renan Santos e Naionara Ramos De Maceda discutiram como o sistema trata subregras de desempate, como quando um lead em refluxo pertence a uma faixa específica de ticket. Renan Santos ponderou que começar com uma versão zero sem divisões complexas de subfilas simplifica a implementação, mantendo todos os analistas em todas as filas inicialmente, enquanto a equipe avalia se há necessidade real de especialização por faixa ou tipo de tarefa.

-----

**Requisitos Regulatórios e Dupla Checagem na Análise de Crédito**: Renan Santos e Ronaldo Dias discutiram os requisitos regulatórios e operacionais da análise de crédito, mencionando que exigem uma dupla checagem humana ou validações automatizadas por motor. Ronaldo Dias citou que gerentes de crédito como Amanda aprovam valores elevados (de até 1.000.000 de reais em home equity), e o grupo alinhou que revisará os detalhes de alçadas em checkpoints específicos com a área de risco.

-----

**Alçadas de Aprovação de Crédito e Planejamento de Discovery**: Ronaldo Dias explicou que analistas seniores aprovam valores de até 500.000, enquanto valores acima de 1 milhão exigem encaminhamento para Rômulo, havendo segmentações por ticket. Renan Santos apontou a ausência de uma agenda de crédito específica na semana e sugeriu realizar um discovery com a equipe correspondente para confirmar se a obrigatoriedade das alçadas de aprovação é absoluta ou se a operação consegue contornar essa exigência temporariamente. Caso o cumprimento seja obrigatório, Renan Santos destacou a necessidade de rediscutir a gestão de filas por faixa de atendimento, enquanto a postergação da discussão foi aventada caso a flexibilização seja aceita. Ronaldo Dias avaliou que Júlia pode atuar sem restrições de alçada por possuir maior senioridade, e Renan Santos sugeriu o direcionamento do discovery inicial para mapear os passos necessários antes de formalizar o alinhamento com a equipe de crédito.

-----

**Execução Conjunta de Refinamento e Análise de Ferramentas**: Renan Santos propôs que a execução do refinamento ocorra em dupla entre Kauan Takeda e Naionara Ramos De Maceda, retomando uma prática já utilizada com outras equipes no passado. Kauan Takeda relatou estar engajado em um discovery do backoffice para o Ser Bridge e consultou sobre a disponibilidade de Naionara Ramos De Maceda, que estimou concluir as demandas atuais no mesmo dia. Naionara Ramos De Maceda sugeriu paralelizar as atividades ou realizar o refinamento em conjunto para verificar as capacidades de Zorru e analisar as sugestões de Clode em relação à gestão de filas. Kauan Takeda comentou possuir familiaridade limitada com as funcionalidades internas de Zorru além do escopo recente, e Renan Santos orientou que a dupla decida o formato de colaboração para levar os insumos consolidados para a reunião diária do dia seguinte.

-----

**Agendamento com a Liderança e Organização de Prioridades**: Renan Santos indicou que a decisão estrutural sobre as alçadas deve ser tratada diretamente com Lilian ou eventualmente com Flávio, recomendando priorizar o contato inicial com Lilian para que a pessoa gestora defina os participantes adequados para a agenda. Renan Santos mencionou a dificuldade de explicar certas dinâmicas por canais escritos e encerrou momentaneamente a discussão sobre priorização geral para focar no refinamento e nas melhorias pendentes em threads. Devido a restrições severas de agenda relatadas por Renan Santos, que afirmou não possuir disponibilidade imediata nem na quarta-feira e apenas horários restritos na quinta-feira, Erika Miwa Takahama buscou esclarecimentos rápidos por mensagem sobre a proposta de edição de chave Pix.

-----

**Avaliação da Funcionalidade de Chave Pix e Encerramento de Atividades**: Erika Miwa Takahama questionou o direcionamento da edição de chave Pix para o Figma antes de sair de férias na semana seguinte. Renan Santos esclareceu que a demanda havia sido trazida por Tati para suprir um momento sem tarefas, mas que atualmente possui zero prioridade devido à existência de outras melhorias no backlog. Erika Miwa Takahama ponderou sobre a restrição de segurança que impede consultores de realizarem alterações diretamente pelo cliente, ao que Renan Santos confirmou que a inclusão de chave Pix trata-se de inserção de dados e não de edição em workstation. Diante da postergação do tema para futuras discussões de edição de dados, Renan Santos combinou de gerar o artefato em formato HTML ou PDF para permitir a revisão e aprovação por parte de Erika Miwa Takahama antes das férias na próxima semana.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Qe9HNQ_gFgC9qXn6puP3DxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis