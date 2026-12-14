# **ð Observações**  

 ago. 26, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA4MjZUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

O encontro alinhou melhorias nos débitos, formalização de processos e definições cruciais para a exibição de dados.  
  
**Ajustes em processos operacionais**  
Foi decidido manter a estrutura unificada entre os times de liberação e emissão. Além disso, as filas no Zoho serão configuradas para separar tarefas de IQ e liberação.  
  
**Padronização da interface de débitos**  
Definiu-se que a inclusão de boletos será obrigatória para salvar débitos. Alterações no layout permitirão exibir apenas descrições simplificadas para multas, mantendo detalhes completos no backoffice.

  
  

### **Decisões**

## **Alinhada**

  - **Grupos de formalização mantidos unificados** A estrutura dos grupos de formalização será mantida unificada, sem separação entre atividades de emissão e liberação no momento.
  - **Tarefas separadas no sistema Zoho** A separação das tarefas de emissão e liberação será implementada no sistema Zoho através de filas ou filtros distintos.
  - **Obrigatoriedade de boleto em débitos** O cadastro manual de débitos terá como requisito obrigatório a anexação de um boleto para viabilizar o salvamento da tarefa.
  - **Permissão para edição de débitos** A edição de débitos gerados automaticamente será permitida, desde que mantida a obrigatoriedade de anexar um boleto.
  - **Remoção de débitos liberada** A funcionalidade de exclusão será implementada para todos os tipos de débitos, incluindo os gerados automaticamente, permitindo que analistas removam registros pagos ou indevidos.
  - **Campo de tipo de débito estruturado** O cadastro de débitos passará a utilizar um campo fixo de seleção de tipo (Multa, IPVA, Licenciamento, IQ) em vez de depender de texto livre na descrição.
  - **Descrição de multas padronizada** A descrição visual de débitos do tipo "Multa" será gerada automaticamente pelo sistema com formato padronizado, evitando a exibição de dados técnicos irrelevantes para o cliente.
  - **Integração de LLM para resumos de débitos** O time decidiu integrar uma LLM para gerar resumos amigáveis das descrições de débitos exibidas aos clientes, visando resolver as limitações de layout na interface de visualização.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=vtA_l2GwOy4IIO5fKk5IDxIVOBEQAjIGCIoCIAAYBQg&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=vtA_l2GwOy4IIO5fKk5IDxIVOBEQAjIGCIoCIAAYBQg&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Estudar endpoint: Avaliar a viabilidade de configurar o bot para consultar um endpoint específico e identificar a origem das laps.
  - \[Renan Santos\] Configurar filas: Encaminhar para o sistema o parâmetro necessário para criar a fila de priorização de liberação.
  - \[Renan Santos, Erika Miwa Takahama\] Revisar layout: Revisar a atualização da interface referente à exibição de débitos.
  - \[O grupo\] Implementar remoção: Desenvolver a funcionalidade para remover débitos manualmente no sistema.
  - \[Renan Santos\] Enviar arquivos: Encaminhar para Erika três exemplos de arquivos em formato PDF contendo dados reais de clientes.
  - \[Erika Miwa Takahama\] Validar débitos: Validar com o design e a área de formalização a necessidade e a motivação para a exibição dos detalhes de débitos na tela de revisão.
  - \[Renan Santos\] Criar tipos de débito: Identificar se é possível criar tipos específicos de débitos no backoffice para permitir uma categorização mais precisa e segura do que a análise de texto.
  - \[Renan Santos\] Agendar reunião: Agendar uma nova reunião para segunda-feira para consolidar as respostas das dúvidas levantadas e avançar com o tema de débitos.

  
  

### **Detalhes**

  - **Alertas no Ambiente de Staging**: Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram o excesso de poluição visual e alertas desnecessários no ambiente de stage, causados por dados de teste. Eles concordaram que o monitoramento do "Sniper" não deveria focar nesses alertas, sendo que a responsabilidade de gerenciar testes e evitar "barulho" deve ser dos usuários que realizam as validações.
  - **Gestão de Chamados e Grupos**: Vinicius Rodrigues e Renan Santos abordaram as dificuldades com o sistema de abertura de chamados, relatando a falta de informações centralizadas e a necessidade de interações repetitivas com a equipe de suporte. A comunicação foi descrita como ineficiente, exigindo mensagens adicionais via Slack para esclarecimentos sobre a criação de grupos.
  - **Estrutura de Formalização e Liberação**: Vinicius Rodrigues e Renan Santos discutiram a divisão de tarefas entre os times de liberação e emissão. Foi decidido manter a estrutura atual, sem separação imediata por atividade, visando reduzir as divisões rígidas entre os times, conforme o entendimento de que a formalização pode atuar de forma unificada.
  - **Configuração de Filas no Zoho**: Renan Santos explicou que, embora o sistema já possua implementações como o botão "Nova Tarefa" para formalização, é necessário configurar filas no Zoho para separar tarefas de IQ e de liberação. A criação dessas filas exige que o time de formalização configure os parâmetros corretos para restringir o acesso apenas aos usuários responsáveis pela liberação.
  - **Layout de Visualização de Débitos**: Erika Miwa Takahama, Renan Santos e o grupo discutiram a atualização do layout para a revisão de débitos. Foi definido que as alterações devem ocorrer na tela de "Decisões Assistidas" e não no "Visualizador de LAP", incluindo a adição de um campo de tipo de débito para diferenciar débitos veiculares de débitos de IQ.
  - **Regras de Edição e Obrigatoriedade de Boleto**: Erika Miwa Takahama e o time definiram que, para qualquer débito cadastrado (seja manual ou automático), a inclusão de um boleto será obrigatória para habilitar o botão de salvar. Foi acordado que será possível editar ou remover débitos manualmente cadastrados, inclusive aqueles que vieram de forma automática, para lidar com casos em que o pagamento já foi realizado.
  - **Descrição e Truncamento de Descrições**: Mateus Alcova levantou preocupações sobre a exibição de descrições longas de multas para os clientes. Renan Santos sugeriu que não se deve alterar a string bruta no front-end sem um padrão, mas reconheceu que o texto atual pode prejudicar a experiência do usuário, contendo informações desnecessárias como guias e códigos internos.
  - **Categorização de Tipos de Débitos**: O grupo debateu a necessidade de definir tipos específicos de débitos (ex: IPVA, Licenciamento, Multa) para melhorar a clareza. Vinicius Rodrigues e Renan Santos concordaram que o sistema atual, que utiliza apenas "débito", é insuficiente para diferenciar as necessidades de exibição, como a obrigatoriedade de incluir ano ou parcela para IPVA.
  - **Lógica de Exibição Baseada em Tipos**: Foi sugerido criar tipos específicos no back-end (Backoffice LAP) para que o front-end possa aplicar regras de exibição adequadas. Para multas, por exemplo, o sistema poderia gerar uma descrição genérica, como "Infração de Trânsito" seguida da data, evitando a exposição de códigos internos que não possuem valor informativo para o cliente.
  - **Motivação para Exibição Detalhada**: O grupo questionou a necessidade de mostrar todos os detalhes dos débitos ao cliente. Erika Miwa Takahama pontuou, após consulta com Dalton, que o detalhamento é fundamental para permitir que o cliente conteste débitos com os quais não concorda, reduzindo dúvidas futuras e a necessidade de contato direto.
  - **Origem e Contexto da Funcionalidade de Débitos**: Renan Santos esclareceu que a funcionalidade de débitos originou-se com o time de reestruturação e que a responsabilidade técnica foi centralizada por Edu Costa. O grupo reconheceu que, embora a demanda tenha surgido externamente, agora faz parte das responsabilidades do time atualizar e evoluir essa solução.
  - **Cenários para Cadastro Manual de Débitos**: Renan Santos explicou que o cadastro manual é necessário em cenários de indisponibilidade de fornecedores (API) ou em estados como Mato Grosso do Sul (MS) e Rio Grande do Norte (RN), onde os fornecedores não retornam dados de multas, obrigando a consulta direta ao DETRAN.
  - **Automatização e Integração com BSP**: Foi discutido que, embora o cadastro atual de débitos na LAP tenha como foco a visibilidade e a formalização, o objetivo futuro é permitir que esses dados alimentem processos de pagamento automático pela BSP (Banco), eliminando a necessidade de intervenção manual.
  - **Exclusão de Débitos Pagos**: O grupo confirmou com o time de formalização que analistas devem ter permissão para remover débitos, especialmente se o cliente comprovar pagamento. Isso é necessário para evitar que o valor seja considerado incorretamente no momento do desembolso pela BSP.
  - **Exibição de multas e infrações na interface do cliente**: O grupo discute a apresentação de multas e débitos para o cliente, com foco na preocupação de que descrições longas possam comprometer o layout ou criar uma interface confusa. Renan Santos argumenta que seria ideal exibir apenas categorias simplificadas, como "multa" ou "infração de trânsito", em vez da descrição completa que pode quebrar o visual da página. Erika Miwa Takahama questiona a possibilidade de utilizar filtros ou máscaras para gerenciar essa exibição. Como consenso, Renan Santos sugere implementar uma verificação condicional no front-end: caso o item seja identificado como multa, o sistema exibirá uma descrição resumida, enquanto descrições completas seriam mantidas apenas no backoffice para registro, sendo exibidas integralmente apenas para outros tipos de débitos.
  - **Experiência do usuário e visualização de detalhes de débitos**: A equipe avalia o risco de criar interfaces excessivamente complexas ao tentar exibir muitos detalhes de uma só vez. Vinicius Rodrigues sugere a utilização de links para visualizar mais detalhes, mas a equipe debate as desvantagens dessa abordagem, incluindo o risco de criar uma navegação profunda ("detalhe do detalhe") e a má experiência de ter textos cortados dentro de janelas modais. Mateus Alcova sugere, em tom descontraído, o uso de um modelo de linguagem (LLM) para gerar resumos amigáveis ao cliente, mas o ponto não se transforma em uma decisão técnica imediata. A equipe reconhece que exibir muita informação de uma vez resultaria em modais gigantescos e problemas de rolagem, mas não finaliza uma decisão definitiva sobre a interface além do mascaramento de multas já discutido.
  - **Atualização sobre o "Spike de Discovery" e gestão de prioridades**: Renan Santos informa que criou o "Spike de Discovery" para centralizar informações essenciais, como contextos sobre a busca de débitos e itens definidos como fora de escopo. Renan Santos aborda a pressão de outros setores sobre o atraso de certas funcionalidades, como os "motivos", explicando que esses itens não estão prontos porque a equipe está priorizando outras demandas e possui capacidade limitada, referindo-se especificamente ao volume de trabalho de Erika Miwa Takahama. O grupo decide, por sugestão de Renan Santos, adiar a análise detalhada desse documento e a resolução das dúvidas pendentes para uma nova sessão a ser realizada na segunda-feira seguinte, encerrando a reunião com esse entendimento.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vtA_l2GwOy4IIO5fKk5IDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis