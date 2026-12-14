# ð Observações  

 mai. 11, 2026

## \[User Account\] Refinamento Técnico

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MGlhYjhsMXJ1bWg2cWtkZTZzc205dG9xZGtfMjAyNjA1MDdUMTgwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Refinamento Técnico](https://docs.google.com/document/d/1lVXP_K843y5G5Izpssb21-Iky2CMRS6cUw7M2QXhzqo/edit)

  
  

### Resumo

O grupo alinhou o fluxo técnico da inspeção e definiu o uso de tarefas para organização.  
  
**Fluxo de inspeção definido**  
O sistema utilizará o mecanismo de pulling com Autovist como fornecedor único para inspeções. Foi decidido exibir uma tela de tentar novamente após o tempo limite do pulling.  
  
**Integração web e componentes**  
O acesso web incluirá QR Code e mensagens de status protegidas para o componente. O sistema evitará telas de loading desnecessárias com o uso de pulling contínuo.  
  
**Organização do desenvolvimento**  
A equipe manterá a estrutura de tarefas para o widget atual e a história de vistoria. A hierarquia de desenvolvimento seguirá com foco nas integrações de BFF e inspection.

  
  

### Próximas etapas

  - \[Erika Miwa Takahama\] Criar Tela: Desenvolver design no Figma da tela Tentar Novamente.
  - \[Erika Miwa Takahama\] Propor Tela: Elaborar proposta de design para tela única de erro genérico. Abranger todos os status inesperados de vistoria.
  - \[Lucas Souza\] Comunicar Decisões: Enviar mensagem marcando Renan e time Orquestração sobre uso exclusivo Autovist. Incluir questão definição do fluxo web.
  - \[Lucas Souza\] Pingar Autovist: Contatar fornecedor Autovist via WhatsApp se não responder email. Resolver criação de produtos e credenciais de ambiente.
  - \[Lucas Souza\] Revisar Jornada: Incluir sugestão de remover link de retorno da tela final. Enviar revisão para fornecedor Autovist.
  - \[Thiago Kido\] Criar Tarefas: Inserir tarefas no board utilizando Stories e Subtarefas. Garantir a estrutura definida na reunião.
  - \[Lucas Souza\] Testar Configuração: Criar história de teste para validar funcionamento do board. Excluir artefato após validação da estrutura.
  - \[O grupo\] Revisar Terminologia: Monitorar uso de tarefa e subtarefa na história de vistoria. Se gerar confusão, trocar a nomenclatura para história e subtarefa no próximo épico.

  
  

### Detalhes

  - **Discussão Inicial e Ferramentas de Anotação**: O grupo iniciou a reunião e discutiu o uso da ferramenta de anotação Fatom como preferencial em comparação com o Gemini. Lucas Souza afirmou confiar mais nas anotações do Fatom, destacando que o Gemini ocasionalmente "viaja" ou comete erros. O processo de inclusão do Fatom em reuniões específicas foi explicado, necessitando de uma escolha manual e início por meio de seu aplicativo.
  - **Definição de Fluxo e Preparação de Back-End**: Thiago Kido apresentou um fluxo de trabalho que integrava preparações anteriores feitas por Erika Miwa Takahama e as necessidades de BFF para inspeção. O escopo inicial de trabalho vai apenas até o ponto de término da captura, excluindo detalhes de visualização no backoffice e as "decisões assistidas" (o nome atual para o gerenciador de tarefas).
  - **Fluxos de Inspeção e Diferenciação de Veículos**: Foi notada a necessidade de endpoints distintos para veículos com mais de 10 anos e aqueles com até 10 anos. A inspeção começa após o clique em "começar" no front-end, exigindo que o BFF faça uma chamada ao \*inspection\*.
  - **Natureza Assíncrona da Inspeção e Pulling**: O fluxo de inspeção é assíncrono e requer um \*pulling\* no BFF, demandando uma tela de carregamento. O principal ponto de discussão foi o que fazer se o tempo definido para o retorno for excedido. O \*pulling\* deve continuar chamando o \*inspection\* até que a integração com o fornecedor seja concluída e o link seja retornado.
  - **Tratamento de Timeout no Pulling**: Discutiu-se o que fazer se o tempo limite do \*pulling\* for atingido. Erika Miwa Takahama sugeriu que, se o processo falhar, o cliente deve cair em uma tela de "tentar novamente" e rodar o processo de novo. David Alves Pereira e Thiago Kido levantaram a preocupação de um possível \*loop\* eterno se o cliente for redirecionado para a tela inicial para tentar novamente, pois ele receberia a mesma requisição e entraria no \*pulling\* mais uma vez.
  - **Tentativas e Falhas de Link de Inspeção**: O cenário considerado é o de não recebimento do link após a criação da inspeção. Lucas Souza observou uma taxa de erro muito baixa na criação da inspeção (0,01%), indicando que o problema está no recebimento do link. David Alves Pereira mencionou que falhas na integração com o fornecedor devem ser tratadas pelo SQS e \*DLQ\* para reprocessamento, o que reduz a necessidade de intervenção manual.
  - **Controle de Tentativas na Interface**: Foi discutida a necessidade de um controle de tentativas no front-end para evitar o loop. David Alves Pereira observou que o \*inspection\* não armazena o número de tentativas e que o front-end precisaria de algum mecanismo para saber se é uma retentativa. Foi sugerido que se o carregamento expirar, o botão "tentar novamente" deveria direcionar para uma tela diferente do \*pulling\*.
  - **Estratégia para Falhas Extremas e Descarte de Leads**: Lucas Souza propôs considerar o descarte do \*lead\* em um cenário extremo de falha na integração, tratando isso como um fallback para melhorias futuras. Erika Miwa Takahama sugeriu, como alternativa ao descarte, o uso do \*fallback\* para a esteira antiga. Thiago Kido expressou preocupação com a resiliência do sistema e o risco de sobrecarregar o \*inspection\* devido a múltiplas tentativas de \*pulling\*, sugerindo soluções de engenharia, como \*circuit breaker\*.
  - **Decisão sobre Tentativas de Inspeção**: O grupo concordou com a sugestão mais simples de Erika Miwa Takahama: exibir uma tela de "tentar novamente" após o timeout do \*pulling\*. Essa decisão foi baseada na baixa taxa diária de inspeções criadas (pico de 500). Erika Miwa Takahama se comprometeu a criar o design dessa tela no Figma.
  - **Escopo de Telas Novas e Funcionalidade Web**: Serão necessárias duas novas telas no front-end: a de "tentar novamente" e a de "aguardando" (loading). A discussão passou para o tratamento da funcionalidade via web, onde a vistoria não é possível.
  - **Alternativas para Vistoria Web (QR Code/Link)**: Para o acesso via web, David Alves Pereira mencionou que links da Autovist já direcionam o cliente para abrir pelo celular. Foi discutida a alternativa de exibir um QR Code ou um link simples. Erika Miwa Takahama sugeriu o uso do QR Code, como já feito em outros fluxos, com a opção de "copiar link".
  - **Fluxo de Login e Conclusão de Step (Web)**: Houve a preocupação de que o cliente que acessa via QR Code/link (no celular) precise logar novamente, pois a sessão web não é transferível. Lucas Souza sugeriu que o cliente passaria pelo OTP e cairia na vistoria. Thiago Kido alertou que, se o cliente finalizar a vistoria "por fora" do componente, o \*step\* não será concluído porque o componente não sinalizará o web, o que impede o avanço do fluxo.
  - **Status de Inspeção e Telas de Proteção**: Foi levantada a necessidade de definir o que fazer quando o cliente entra no componente com um \*status\* de inspeção diferente de \`created\` e \`retreated\`. A sugestão inicial era direcioná-lo de volta ao hub, mas foi notada a necessidade de proteção no componente para evitar que o cliente realize uma nova vistoria desnecessariamente. Foi decidido que o componente deve ter uma mensagem genérica para \*status\* diferentes de \`created\` e \`retreated\`, alertando o cliente de que não há mais nada a fazer.
  - **Definição de Fornecedor e Pulling (Final)**: O grupo decidiu seguir com a proposta de usar Autovist como fornecedor único inicialmente. Foi confirmada a decisão de usar o mecanismo de \*pulling\* em vez de um botão "continuar". A ideia do botão foi descartada porque a experiência da Autovist já possui um botão "finalizar", o que poderia confundir o usuário.
  - **Próximos Passos e Criação de Produtos**: A tela de "aguardando" (loading) não será mais necessária no fluxo de sucesso, pois a decisão de \*pulling\* significa que o processo continuará até receber a resposta. Lucas Souza confirmou ter enviado o e-mail para o Autovist solicitando a criação dos produtos necessários para o \*inspection\*.
  - **Planejamento de Desenvolvimento e Dependências**: As tarefas foram divididas entre front-end, BFF, e \*inspection\*, com as tarefas de BFF e \*inspection\* consideradas prontas para iniciar. As tarefas de front-end, que dependem das definições de web e das novas telas, podem esperar. As credenciais da Autovist são cruciais para testes e implantação, e Lucas Souza se comprometeu a garantir a resposta do fornecedor.
  - **Ajustes Finais na Experiência do Fornecedor**: Foi sugerido alinhar com a Autovist para remover o link de retorno ao final da vistoria em sua plataforma. A remoção é preferível para evitar problemas no fluxo de conclusão, já que o processo de \*pulling\* deve cuidar do retorno.
  - **Organização das Tarefas e Uso de "Histórias"**: O grupo discutiu a estrutura de organização das tarefas no \*board\*. Lucas Souza e Thiago Kido preferem usar "histórias" (features) como um artefato de agrupamento entre o épico e as tarefas/subtarefas, acreditando que isso facilita a compreensão do trabalho. A configuração do \*board\* será verificada para garantir que suporte essa estrutura.
  - **Definição de Tarefas e Subtarefas**: O grupo discutiu a estrutura das tarefas para a história do \*widget\*, concordando que a segunda opção apresentada por David Alves Pereira é a melhor. Eles identificaram três tarefas iniciais: \*front widget\*, \*BFF widget\* e \*inspection\*. David Alves Pereira mencionou que a tarefa de \*inspection\* pode gerar uma nova tarefa de \*inspection\* quando eles trabalharem no \*backoffice\*, pois provavelmente envolverá mais requisitos.
  - **Diferença entre História e Tarefa**: Thiago Kido tentou clarificar que o \*widget\* é uma história com suas subtarefas, enquanto o portal de operações seria outra história com suas próprias subtarefas (incluindo \*front\*, \*BFF\* e \*inspection\*). Lucas Souza e David Alves Pereira expressaram confusão sobre a sobreposição dos termos "história" e "tarefa", notando que eles pareciam ser a mesma coisa no contexto atual e que não era possível colocar uma história como apenas uma subtarefa. Eles debateram se deveriam começar a usar apenas "história" em vez de "tarefa", mas concluíram que daria no mesmo nível, embora o ideal fosse seguir uma hierarquia de iniciativa, épico, história, tarefa.
  - **Acordo sobre Nomenclatura e Próximos Passos**: Eles decidiram prosseguir com o uso de "tarefa" para a história de vistoria neste momento. Lucas Souza propôs que se o uso de "tarefa" e "subtarefa" se tornasse confuso, eles poderiam mudar para "história" e "subtarefa" no próximo épico, o que foi aceito por Thiago Kido. A reunião foi encerrada após o acordo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2sNVSCSO29LYgrIqgXj0DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis