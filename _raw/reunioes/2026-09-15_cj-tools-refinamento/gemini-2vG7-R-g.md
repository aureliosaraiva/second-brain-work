# **ð Observações**  

 set. 15, 2026

## **\[CJ Tools\] Refinamento**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjA5MTVUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Reunião abordou planejamento e histórico e código e automação de pull requests.  
  
**Planejamento e Investigação de Fluxos**  
Discussão sobre encontros presenciais e orçamento. Investigação do identificador de aplicação para chamadas no MDO.  
  
**Revisão de Código e Backend**  
Testes de ramificações e regras condicionais. Ajustes no backend for frontend para filtrar leads descartados.  
  
**Automação de Pull Requests**  
Debate sobre o uso de ferramentas de IA para pull requests. Decisão operacional de solicitar explicitamente a atualização da descrição ao modificar o código.

  
  

### **Próximas etapas**

  - \[Kauan Takeda\] Planejar Encontro: Consultar Renan e Edu sobre a viabilidade de um encontro presencial e a possibilidade de solicitação de orçamento.
  - \[Kauan Takeda\] Investigar Fluxo: Investigar o fluxo de comunicações existente em conjunto com o colaborador Claudio.
  - \[Kauan Takeda\] Preparar Teste: Preparar o teste técnico de chamada utilizando o Postman.
  - \[Kauan Takeda\] Validar Ligação: Realizar uma chamada com Lucas para validar o funcionamento da ligação.
  - \[Naionara Ramos De Maceda\] Estudar Harness: Assistir ao vídeo de instalação e uso da ferramenta.
  - \[Kauan Takeda\] Ler Spike: Realizar a leitura do documento de spike.
  - \[A equipe\] Atualizar PR: Solicitar a alteração da descrição do Pull Request sempre que o código for modificado.

  
  

### **Detalhes**

  - **Planejamento de Encontros Presenciais e Investigação do Fluxo Oneclick**: Kauan Takeda e Naionara Ramos De Maceda discutiram a participação da equipe em encontros presenciais, observando respostas divergentes entre os colegas. Kauan Takeda sugeriu solicitar orçamento para um dia de escritório presencial no final do ano ou em janeiro, alinhando a proposta com Renan e Edu. Além disso, Kauan Takeda mencionou que investigará o fluxo legado Oneclick junto a Cláudio, visto que a equipe de comunicação não possui domínio completo sobre esse fluxo.
  - **Investigação do Identificador de Aplicação para Chamadas no MDO**: Kauan Takeda relatou que Lucas solicitou a replicação do comportamento do botão do MDO, onde o acionamento inicia uma ligação diretamente. O problema central envolve o uso de um identificador de aplicação do núcleo (core) que o back office não possui nem deseja manter. Após investigação, Kauan Takeda concluiu que o identificador não é utilizado para realizar a chamada em si, mas sim publicado em um evento no Celery para registro posterior em sistemas de auditoria ou linhas do tempo, bastando apenas o número de telefone para efetuar a discagem. Kauan Takeda planejou realizar um teste via Postman com Lucas no dia seguinte.
  - **Localização de Telefones no NBO e Histórico de Testes em Ambiente de Stage**: Naionara Ramos De Maceda relatou dificuldades para localizar números de telefone no NBO, e Kauan Takeda esclareceu que eles ficam posicionados na linha do tempo, na mensagem de criação do lead. Durante a análise, Naionara Ramos De Maceda identificou um erro ao tentar realizar chamadas para o Flex ("erro ao ligar para Flex"). Kauan Takeda lembrou que, nos primórdios da Creditas, o envio de mensagens via WhatsApp e SMS em ambientes de stage consumia créditos de produção por falta de um ambiente isolado, contando na época com o envolvimento de Zanon.
  - **Revisão de Pull Requests e Regras Condicionais de Formalização**: Kauan Takeda e Naionara Ramos De Maceda testaram pré-visualizações de ramificações (as ramificações 858 e 01, além da ramificação de Bertolino) relacionadas a tags de tarefas pendentes e estados de formalização. Naionara Ramos De Maceda investigou a lógica de aplicações de empréstimo (LAP) para cancelar análises quando o processo for encerrado. Kauan Takeda detalhou a implementação de regras condicionais complexas baseadas em tarefas pendentes e etapas finais de revisão, resultando em um bloco expressivo de código, enquanto Naionara Ramos De Maceda apontou modificações acidentais em arquivos geradas durante o processo.
  - **Contexto Histórico de Arquitetura e Antiguidade da Equipe**: Kauan Takeda e Naionara Ramos De Maceda examinaram componentes legados desenvolvidos anteriormente por profissionais como Aurélio (há 8 anos), Thaí (há 10 meses), Danilo (há 3 meses) e Zanon. Eles constataram que Zanon integra a empresa desde 27 de julho de 2015, possuindo mais antiguidade que Aurélio. Naionara Ramos De Maceda compartilhou registros históricos, incluindo um e-mail de 2017 enviado por Sérgio que explicava a metodologia de desenvolvimento "Go Horse" e originou a equipe homônima, precursora da atual equipe de aquisição. Também rememoraram a fundação da Creditas em 2012 sob o nome Bank Fácil, a mudança de nome entre 2016 e 2017, o recebimento de um aporte de 60 milhões na época, e o volume atual de originação que alcança cerca de 100 milhões mensais apenas em produtos de Home.
  - **Ajustes no Backend for Frontend e Filtros de Leads Descartados**: Kauan Takeda avaliou alterações de código em que o serviço passou a filtrar leads descartados durante buscas por CPF e placa de veículo, garantindo que analistas visualizem apenas leads ativos, enquanto buscas por identificador de aplicação continuam exibindo registros descartados. Naionara Ramos De Maceda confirmou que as alterações abrangeram três endpoints distintos no serviço de aplicação e no backend for frontend. Adicionalmente, Kauan Takeda questionou a localização dos rótulos de status de aplicações de empréstimo em arquivos utilitários, motivando uma revisão estrutural.
  - **Organização de Componentes e Envio Simultâneo de Pull Requests**: Naionara Ramos De Maceda esclareceu que os rótulos de status de revisão de decisão são mantidos em arquivos separados dos rótulos de etapas porque os domínios de empréstimo e de etapas gerenciam status distintos (como descartado, concluído e em andamento versus etapas aprovadas, canceladas, criadas e executadas). Após debater a reutilização e a localização dos componentes, Kauan Takeda e Naionara Ramos De Maceda decidiram enviar seus respectivos pull requests simultaneamente, pontuando que a edição de arquivos diferentes evita conflitos de mesclagem.
  - **Uso de Ferramentas de Automação Harness e Métricas de Desenvolvimento**: Kauan Takeda descreveu o uso da ferramenta de linha de comando do Harness (comando \`harness cmd 2 plan\`) para gerar architectural spikes, incluindo diagramas Mermaid de estados atuais e futuros. Kauan Takeda destacou dois recursos específicos: o \`review autofix\`, que automatiza a interação com o GitHub e robôs de revisão do Copilot e Rabbit para alcançar consenso em comentários de pull requests, e o \`babysit PR\`, que monitora verificações de integração contínua e falhas de testes até a aprovação. Naionara Ramos De Maceda mencionou conversas anteriores com Renan a respeito de métricas de pull requests, manifestando preferência por abrir pull requests manualmente em vez de delegar integralmente o processo às ferramentas de automação.
  - **Adoção de Ferramenta de Automação para Pull Requests**: Naionara Ramos De Maceda e Kauan Takeda discutiram a obrigatoriedade de começar a utilizar uma ferramenta de IA que passará a ser cobrada. Kauan Takeda relatou preferir utilizar a ferramenta para abrir e escrever pull requests por preguiça de redigi-las manualmente, confiando nos textos gerados sem leitura prévia. Em contrapartida, Naionara Ramos De Maceda prefere inserir seu próprio entendimento nas pull requests para evitar a verbosidade gerada, além de expressar preocupação sobre a revisão de código pela equipe, o que levou Kauan Takeda a esclarecer que faz a leitura do código.
  - **Finalidade das Descrições de Pull Requests e Uso de Links do Jira**: A utilidade das descrições de pull requests foi debatida, com Kauan Takeda argumentando que descrições bem documentadas são cruciais para consultas e auditorias futuras quando surgirem problemas, servindo como registro histórico para o pós-incidente. Naionara Ramos De Maceda afirmou preferir o rastreamento por meio de links do Jira, enquanto Kauan Takeda apontou que também utiliza os links do Jira, mas mantém a preferência por descrições detalhadas diretamente no GitHub.
  - **Inconsistências entre Código e Descrição de Pull Requests**: Naionara Ramos De Maceda levantou o problema de que a ferramenta de IA altera o código, mas não atualiza a descrição correspondente, gerando divergências que geralmente só são percebidas por meio de avisos do compilador. Kauan Takeda concordou, destacando que a ferramenta executa a tarefa uma única vez e não atualiza as descrições autonomamente após novas alterações. Como consenso operacional, Naionara Ramos De Maceda determinou que, ao solicitar modificações no código, será necessário pedir explicitamente para a ferramenta atualizar a descrição para evitar divergências.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=EMKGAxfbx29nrmXQZSEIDxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis