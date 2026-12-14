# **ð Observações**  

 set. 1, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjA5MDFUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

Reunião focou na melhoria de sistemas, ajustes de interface e governança de dados no ambiente backoffice.  
  
**Paginação no Backoffice**  
A equipe definiu a implementação de paginação na listagem para melhorar a performance. O uso de um componente padrão do Material User Interface substitui o botão de carregamento anterior.  
  
**Interface e Experiência**  
Debates sobre a interface focaram na unificação de botões de ação e na edição de contatos. Analisou-se a viabilidade do reenvio de senhas de uso único e segurança.  
  
**Arquitetura e Dados**  
Discussões sobre arquitetura focaram na alocação de formulários e integridade de dados pessoais. Avaliou-se o acesso a contratos e a precisão da lógica de cálculos financeiros.

  
  

### **Decisões**

## **Alinhada**

  - **Paginação incluída na listagem LAAP** A funcionalidade de paginação será implementada na listagem de aplicações (LAAP) para resolver a limitação de exibição de registros e melhorar a performance.
  - **Dados de contato exibidos como leitura** A interface de backoffice exibirá as informações de contato (OTP) do usuário apenas para fins de conferência e consulta, sem permitir que o consultor edite os dados diretamente.
  - **Campos condicionais em dados adicionais** Os campos na etapa de "Dados adicionais" serão condicionalmente ocultados quando não forem pertinentes ao cenário do cliente, evitando confusão para o consultor.
  - **Botão único para concluir tarefas** A interface utilizará um botão único de "Concluir tarefa" que realiza a validação do formulário, em vez de manter botões separados para salvar e concluir.
  - **Exibição de informações de vistoria** A tela de vistoria será atualizada para exibir informações do fornecedor e a data de envio, visando auxiliar o time comercial na tomada de decisão.
  - **Arquitetura do componente de dados adicionais** O componente de dados adicionais foi definido para residir na arquitetura 'application', visto que sua existência está atrelada à conclusão de etapas.
  - **Padrão de atualização de dados 'person'** A edição de dados 'person' via backoffice deve, obrigatoriamente, atualizar a versão do registro na aplicação para assegurar a consistência dos dados.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar paginação: Implementar a funcionalidade de paginação na listagem de LAPs para resolver o limite de 10 resultados por busca.
  - \[Kauan Takeda\] Ajustar permissão crédito: Configurar a permissão de acesso para o grupo de crédito a fim de garantir que o usuário Lucas visualize a nova tela de tarefas.
  - \[Renan Santos\] Comunicar liderança comercial: Informar a liderança comercial sobre as mudanças de local das tarefas e a necessidade de inclusão dos usuários nos grupos corretos.
  - \[O grupo\] Padronizar botão Concluir: Implementar a validação do formulário no botão Concluir tarefa. Remover botões de salvamento individuais da interface.
  - \[Erika Miwa Takahama\] Ajustar tela Vistoria: Configurar a exibição do fornecedor e da data de envio na aba de vistoria. Utilizar o componente da experiência para centralizar as informações.
  - \[Renan Santos\] Revisar integração Netrin: Investigar a exibição do status da validação do Pix junto a Netrin. Verificar o tratamento de erros durante o processo de cadastro.
  - \[O grupo\] Validar cálculos financeiros: Conferir a procedência dos dados de valor líquido na tela de revisão da proposta. Verificar se o cálculo subtrai corretamente os débitos existentes.
  - \[Erika Miwa Takahama\] Verificar débitos: Consultar a operação sobre o funcionamento dos débitos na tela de pré emissão de contratos.
  - \[Kauan Takeda\] Validar formulário: Implementar a validação do formulário após a conclusão das tarefas dependentes.
  - \[O grupo\] Padronizar atualizações: Estabelecer um processo unificado para realizar atualizações de versões de entidades Person via backoffice.
  - \[Erika Miwa Takahama\] Verificar permissões: Confirmar com o time de risco se o comercial possui permissão para visualizar as informações de contratos na tela.

  
  

### **Detalhes**

  - **Guilda de Observabilidade e Demanda de Paginação**: Renan Santos relatou sua participação na guilda de observabilidade, destacando o volume de conteúdo. Na sequência, apresentou uma demanda enviada por Renato, registrada como um problema no "Backoffice Platform", referente à falta de paginação na listagem de aplicações (identificada como LAAP). Atualmente, o sistema exibe apenas as 10 aplicações mais recentes, o que pode restringir o acesso a dados históricos.
  - **Implementação de Paginação**: Renan Santos, Erika Miwa Takahama e Kauan Takeda discutiram a necessidade de implementar um componente de paginação em vez de um botão de "carregar mais". Erika Miwa Takahama confirmou a disponibilidade de um componente pronto no MUI (Material User Interface), e Renan Santos observou que a mudança também pode mitigar problemas de performance e tempo limite (timeout) em consultas não filtradas.
  - **Escopo da Paginação**: O time debateu se a paginação deveria ser aplicada a outras telas, como a de "decisões assistidas". Renan Santos e Erika Miwa Takahama concordaram em priorizar inicialmente a listagem de LAAP, onde o problema de volume é mais crítico, e avaliar a aplicação nas demais telas futuramente, caso necessário.
  - **Atualização das Tarefas do Comercial**: Naionara Ramos De Maceda e Kauan Takeda atualizaram o status das tarefas em andamento. O grupo decidiu mover tarefas pequenas para o status de "concluído" para manter o fluxo organizado, acordando que novas demandas deverão ser abertas caso surjam problemas adicionais.
  - **Acesso e Permissões do Grupo de Crédito**: A equipe discutiu um bloqueio de acesso à nova funcionalidade da calculadora para membros do grupo de crédito. Kauan Takeda explicou que as permissões não são geridas por "grupo" de forma direta, mas por autorização específica. Foi decidido ajustar a configuração para permitir o acesso do grupo de crédito, e Renan Santos ficou responsável por alinhar as necessidades de acesso com a liderança responsável, Ana Brun.
  - **Status do Formulário da Calculadora**: Kauan Takeda confirmou que o formulário da calculadora para escolha de proposta já foi movido para produção e está disponível para uso.
  - **Melhorias na Interface do One Time Password (OTP)**: Erika Miwa Takahama sugeriu exibir dados de contato (e-mail e telefone) na tela de OTP para auxiliar consultores na verificação de informações. Ronaldo Dias e Renan Santos discutiram a viabilidade de permitir a edição desses dados, levantando preocupações de segurança e fraude, já que a alteração de login e e-mail exige protocolos rigorosos de verificação.
  - **Segurança e Integridade de Dados**: O grupo concluiu que, por questões de segurança e integridade histórica do sistema, não deve permitir que consultores editem dados de contato diretamente pelo backoffice. Renan Santos reforçou que alterar e-mails cadastrados pode gerar inconsistências em rastreamento e auditoria, devendo o usuário ser orientado a utilizar os fluxos oficiais de recuperação de conta.
  - **Funcionalidade de Reenvio de Token**: Erika Miwa Takahama questionou sobre a possibilidade de permitir que consultores reenviem o token de validação (OTP) para clientes. Após discussão sobre a existência de um temporizador de 5 minutos e a natureza do processo, o time decidiu não implementar o reenvio manual neste momento, focando em melhorar a clareza das informações exibidas na tela.
  - **Seção de Biometria**: Erika Miwa Takahama e os demais participantes analisaram a aba de biometria. Decidiram que, como não há dados para exibir antes da conclusão do processo, a tela deve permanecer como está. Concordaram que eventuais necessidades futuras para garantidores deverão ser tratadas em etapas específicas.
  - **Widget de Dados Adicionais e Estabilidade de Renda**: Kauan Takeda, Renan Santos e Ronaldo Dias revisaram a lógica de exibição dos campos de estabilidade de renda. Definiram que os campos devem ser exibidos de forma condicional, aparecendo apenas quando exigidos pelas regras de negócio, para evitar confusão desnecessária ao usuário.
  - **Simplificação dos Botões de Ação**: O time debateu o comportamento dos botões "Salvar" versus "Concluir Tarefa". Erika Miwa Takahama, Renan Santos e Ronaldo Dias concordaram que a interface estava confusa com múltiplas ações. Decidiram unificar a ação em um único botão de "Concluir Tarefa", que realizará a validação do formulário no momento do clique, alinhando a experiência do backoffice com a do site oficial.
  - **Comportamento de Validação no Formulário**: Ficou definido que, ao clicar em "Concluir Tarefa", o sistema validará o preenchimento dos campos obrigatórios. Caso estejam vazios, o sistema emitirá mensagens de erro padrão, sem a necessidade de manter botões de "salvar" separados, simplificando o fluxo para os consultores.
  - **Visualização de Dados de Vistoria**: Erika Miwa Takahama propôs incluir informações de fornecedor e data de envio na aba de vistoria. O grupo aprovou, ressaltando a necessidade de corrigir o mapeamento de status, que atualmente depende de tarefas, e não do status real do sistema.
  - **Links de Acesso à Vistoria**: Os participantes discutiram se deveriam fornecer um link direto para o fornecedor ou para o componente da empresa. Renan Santos e Ronaldo Dias decidiram manter o redirecionamento para o componente interno, focando em resolver os problemas de fluxo de redirecionamento (refluxo) existentes, em vez de criar alternativas externas.
  - **Exibição de Dados Bancários (Pix)**: O grupo analisou a exibição de dados bancários na tela. Renan Santos esclareceu que o sistema não armazena os dados completos da conta bancária, apenas a chave Pix. Portanto, a equipe decidiu não exibir campos de dados bancários na tela para evitar a apresentação de informações inexistentes ou incompletas.
  - **Validação do Pix via Netrin**: O time concluiu a discussão sobre a validação da chave Pix junto ao serviço Netrin. Foi acordado que o processo deve focar na validação para evitar erros de pagamento, mas que não há necessidade de adicionar elementos complexos na interface de backoffice para este processo, mantendo o foco na simplicidade operacional.
  - **Uso do componente Pix**: Renan Santos e Erika Miwa Takahama discutiram a possibilidade de integrar o componente de Pix para o fluxo de atendimento. Renan Santos esclareceu que, embora fosse possível implementar uma lógica que preenchesse automaticamente a conta do cliente, essa ideia ainda não está sendo seguida e trata-se de um recurso para o futuro.
  - **Exibição de revisão de proposta**: Erika Miwa Takahama sugeriu exibir as condições da proposta na tela de revisão para facilitar a finalização do processo pelo cliente. Renan Santos concordou com a ideia de apresentar uma revisão completa, incluindo débitos e dados do veículo, mas ressaltou que a implementação de valores líquidos na tela carece de uma definição clara sobre a lógica de subtração de débitos.
  - **Validação da lógica de cálculos financeiros**: Ronaldo Dias levantou a preocupação de que o valor líquido exibido na proposta possa não refletir o montante real que o cliente receberá, caso os débitos (multas, IPVA) não sejam subtraídos corretamente antes da exibição. Renan Santos e Ronaldo Dias concordaram na necessidade de verificar se a lógica atual de cálculo no sistema já realiza essa subtração ou se é necessário criar uma nova lógica, evitando frustrações do cliente caso o valor recebido seja menor que o esperado.
  - **Informações na aba de contrato**: Erika Miwa Takahama e Renan Santos discutiram a inclusão de informações sobre contratos na interface. Foi identificado que a aba de contratos já permite visualizar o status do documento, incluindo se foi assinado e a quantidade de contratos envolvidos, embora não permita a cópia de links.
  - **Arquitetura do formulário de dados adicionais**: Kauan Takeda consultou sobre onde alocar o formulário de "Dados Adicionais" dentro da arquitetura do sistema, questionando se deveria pertencer ao grupo de "Person" ou "Application". Renan Santos e Kauan Takeda decidiram que o componente deve ser alocado em "Application" como um painel de dados, visto que ele está atrelado ao botão de conclusão da tarefa e não teria utilidade isoladamente.
  - **Controle de versão de dados pessoais**: Ronaldo Dias e Renan Santos enfatizaram a importância de não editar a versão "latest" de uma pessoa diretamente ao realizar alterações no backoffice. Foi estabelecido que, para garantir a integridade dos dados, é necessário obter a versão da pessoa vinculada à aplicação (LAP) específica, modificar essa versão e atualizá-la, evitando desalinhamentos temporais caso existam múltiplas instâncias de produtos associadas à mesma pessoa.
  - **Permissões de acesso a contratos**: Renan Santos e Erika Miwa Takahama discutiram os riscos de permitir que usuários comerciais visualizem links de contratos originais e assinados, uma vez que o contrato original não deve ser um documento para assinatura. Foi acordado que Erika Miwa Takahama consultará o time de risco e formalização para confirmar se o perfil comercial possui permissão para acessar essas informações antes de proceder com a implementação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XZlZwNyPJSXkHOfwxvbNDxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis