# **ð Observações**  

 out. 21, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjEwMjFUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião sobre fluxo do garantidor com modelagem de histórias e validações e definições técnicas  
  
**Fluxo e modelagem do garantidor**  
Tarefas iniciais do garantidor criadas. Divergência no CPF ramifica para o fluxo do garantidor com tag.  
  
**Arquitetura e validações técnicas**  
Criação de pessoa no banco síncrona. Interface do backoffice consulta etapas progressivamente.  
  
**Decisões de unidade federativa**  
Sistema baseia-se no valor retornado pela política. Responsabilidade de verificar gravação atribuída.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação da regra de UF divergente** A aplicação da regra de UF divergente considerando o dono do veículo e o garantidor permaneceu pendente de verificação técnica por Vinícius.
  - **Visualização de dados da política do garantidor** A inclusão de abas ou detalhes com dados da política do garantidor na tela de tarefa para formalização aguarda levantamento de Mateus.

  

## **Alinhada**

  - **Atribuição da coleta do garantidor ao comercial** Ficou estabelecido que a coleta de dados e áudio do garantidor será realizada exclusivamente pela equipe comercial.
  - **Tratamento para divergência de CPF do garantidor** Ficou acordado que, ao identificar divergência no CPF do garantidor na conclusão da tarefa, um pop-up será exibido para bloquear o avanço do step até que ocorra a confirmação manual ou salvamento posterior.

  
  

### **Próximas etapas**

  - \[Adriel, Dalton\] Criar política: Desenvolver a política do garantidor conforme discutido.
  - \[Mateus Alcova\] Definir parâmetros: Identificar o ID e os parâmetros necessários para o caso do garantidor.
  - \[Erika Miwa Takahama\] Validar CPF: Criar um layout com validação para o campo de CPF.
  - \[O time de motores\] Adicionar verificação: Implementar a verificação de CPF no retorno da política de veículo.
  - \[Vinicius Rodrigues\] Levantar divergências: Levantar a porcentagem de casos com divergência na política de titularidade comparando os leads da esteira antiga com confirmações manuais.
  - \[Mateus Alcova\] Validar prazos Enfocar: Validar com a equipe da Enfocar o tempo necessário para a atualização dos dados de transferência de veículos.
  - \[Mateus Alcova, Erika Miwa Takahama\] Implementar validação CPF: Implementar uma estrutura de before confirm no botão de concluir tarefa para realizar a validação do CPF antes de avançar o step.
  - \[The group\] Configurar endpoint validação: Configurar o endpoint para consultar o Decision Engine através do BFF do backoffice com o intuito de verificar se o CPF imputado corresponde ao proprietário do veículo.
  - \[Vinicius Rodrigues\] Verificar dados endereço: Investigar a origem dos dados do endereço do veículo e confirmar se o sistema utiliza a UF do dono do veículo ou do solicitante.
  - \[Mateus Alcova\] Levantar dados garantidor: Realizar levantamento sobre a necessidade de exibir informações adicionais sobre o garantidor na tarefa de análise de formalização.
  - \[Erika Miwa Takahama\] Compartilhar protótipo formalização: Compartilhar o link do Figma com as alterações visuais da tarefa de formalização.
  - \[Mateus Alcova\] Confirmar aceitação de arquivo: Verificar se o sistema Documents aceita o tipo de arquivo de áudio para o processo de gravação.

  
  

### **Detalhes**

**Tarefas iniciais do fluxo do garantidor e falhas no Jira**: Mateus Alcova relatou que as tarefas iniciais para o fluxo do garantidor já foram criadas, restando definir pontos em aberto como a gravação de voz e a aceitação de arquivos em documentos. Durante a reunião, Gustavo Bertolino e Mateus Alcova apontaram instabilidades e falhas de tempo limite (timeout) no Jira MCP na sessão em nuvem. Além disso, Adriel e Dalton estão encarregados de definir a política do garantidor para que Mateus Alcova possa entender os parâmetros necessários.

-----

**Investigação de clientes travados na escolha de oferta**: Tatiana Nogueira questionou sobre o problema relatado na reunião diária matinal referente a clientes que não evoluem na etapa de escolha de oferta. Gustavo Bertolino esclareceu que Ronaldo levantará números específicos de leads com e sem qualificação para verificar se esse fator é um ofensor real na jornada.

-----

**Modelagem das histórias e sub-tarefas do garantidor**: Mateus Alcova apresentou a estrutura de histórias divididas por temáticas, abrangendo o fluxo de trabalho, piloto de identidade, dados pessoais com experiência no backoffice, criação de pessoa, análises, formalização e hub. Ficou estabelecido que, quando houver divergência no CPF na validação de veículo, o lead não será rejeitado, mas ramificado para o fluxo do garantidor com uma etiqueta (tag) na ferramenta LAP.

-----

**Atuação do time comercial no contato com o garantidor**: Foi acordado que a equipe comercial será responsável por realizar o contato com o garantidor por meio de transbordo da ferramenta Twilio, visto que a formalização não realiza essa comunicação direta. Erika Miwa Takahama confirmou com a equipe comercial que esse procedimento de contato já faz parte da rotina atual.

-----

**Ordem de execução das etapas do garantidor no Backoffice**: Erika Miwa Takahama explicou que o primeiro passo obrigatório no backoffice é o preenchimento dos dados pessoais para a criação da pessoa, o que subsequentemente libera as demais etapas como identidade, comprovante de residência e vínculo. Tatiana Nogueira expressou receio de que etapas separadas façam a pessoa consultora postergar o contato com o garantidor para coleta de biometria e gravação de voz. Vinicius Rodrigues e Erika Miwa Takahama ponderaram que a equipe consultora comercial segue um roteiro próprio e coleta os insumos de forma otimizada independentemente do desbloqueio no backoffice.

-----

**Execução assíncrona e síncrona de políticas no cadastro de pessoa**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues esclareceram que a criação da pessoa no banco de dados é síncrona e instantânea para a pessoa usuária. Mateus Alcova, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino debateram a necessidade de carregar validações automáticas em segundo plano, como a verificação de isenção de residência e regras de vínculo, utilizando um mecanismo de carregamento na interface caso a execução demore alguns segundos.

-----

**Atualização dinâmica de etapas na interface do Backoffice**: Mateus Alcova, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino alinharam que a interface do backoffice deve consultar novas etapas progressivamente à medida que as validações automáticas de segundo plano forem concluídas, em vez de exigir uma atualização manual da página. Marcelo Rodrigues (Marcelinho) sugeriu a inclusão de um limite de tempo (timeout) para evitar bloqueios prolongados caso a política demore a responder.

-----

**Visualização de tarefas concluídas e modo de leitura**: Vinicius Rodrigues propôs que as tarefas concluídas permaneçam visíveis em formato de leitura na tela de tarefas do backoffice para facilitar consultas futuras sem a necessidade de navegar por outras telas. Erika Miwa Takahama ponderou que essa melhoria não foi priorizada anteriormente devido a regras complexas de reabertura, mas concordou que a direção adotada caminha nesse sentido.

-----

**Validação de CPF e tratamento de divergências cadastrais**: Erika Miwa Takahama e Mateus Alcova discutiram a implementação de validações no campo de CPF para verificar se o dado digitado confere com o retorno da política de veículo. Vinicius Rodrigues ponderou sobre casos de transferência recente de veículos onde a base demora a atualizar, citando o posicionamento de Dalton de que a divergência na fonte pode exigir aguardar a atualização ou a confirmação manual por parte da equipe comercial.

-----

**Mecanismo de resolução posterior para divergências de CPF**: Marcelo Rodrigues (Marcelinho) propôs que, ao tentar concluir uma tarefa com divergência de CPF, o sistema exiba um pop-up com opções para confirmar a informação imediatamente ou selecionar a opção de resolver mais tarde, salvando o cadastro da pessoa sem concluir a etapa atual. Gustavo Bertolino e Mateus Alcova avaliaram positivamente a proposta de condicionar o botão de conclusão à resolução da divergência.

-----

**Arquitetura e local da regra de negócio para verificação de CPF**: Vinicius Rodrigues, Mateus Alcova e Gustavo Bertolino discutiram a viabilidade técnica de o BFF do backoffice realizar uma consulta direta ao Decision Service para validar o CPF informado com o resultado da política. Marcelo Rodrigues (Marcelinho) e Mateus Alcova sugeriram implementar uma função \`beforeConfirm\` nos componentes diagnósticos para executar validações contextuais antes que o botão de conclusão da tarefa seja efetivado.

-----

**Regras de Unidade Federativa Divergente com Garantidor**: Vinicius Rodrigues levantou um problema sobre a regra atual de unidade federativa (UF) divergente, que baseia-se no solicitante, apontando que com a inclusão de um garantidor seria necessário comparar com a unidade federativa do garantidor ou do dono do veículo. Após debate com Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino sobre a origem do endereço e da unidade federativa, Gustavo Bertolino esclareceu que o sistema já se baseia no valor retornado pela política de contrato, desassociando do endereço inicial do cliente e gerando pendência para o backoffice apenas em caso de divergência. Como decisão, Vinicius Rodrigues assumiu a responsabilidade de verificar os detalhes da gravação do campo de unidade federativa e endereço no sistema para garantir que o fluxo funcione adequadamente com o garantidor.

-----

**Configuração da Tarefa de Formalização e Garantidor**: Erika Miwa Takahama questionou Mateus Alcova sobre a exibição de detalhes nas telas de decisão para a tarefa de formalização voltada a garantidores. Mateus Alcova respondeu que haverá tags na lap, mas admitiu não ter levantado os outputs da política do garantidor no momento. Erika Miwa Takahama informou que elaborou uma versão básica no Figma contendo apenas as tags e a alteração do nome da tarefa, sem abas adicionais para dados da política, e orientou que Mateus Alcova contate Raul caso sejam necessários ajustes durante o período de férias de Erika Miwa Takahama. Mateus Alcova registrou a necessidade de realizar esse levantamento.

-----

**Inclusão da Gravação de Voz e Processo de Anexo**: Mateus Alcova questionou se a gravação de voz exigirá um novo passo no fluxo e se o documents aceita o tipo de arquivo correspondente. Marcelo Rodrigues (Marcelinho) confirmou que o documents aceita os arquivos e detalhou o funcionamento técnico da gravação, que ocorre por meio de comunicação via socket do navegador, salvando no S3 e enviando um sinal para o sistema anexar o arquivo. Mateus Alcova mencionou que Renan respondeu que a automação completa seria complexa no momento, ficando o processo como manual temporariamente. A reunião foi finalizada após esses alinhamentos.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=F0RsILbEeYdyuiOueDhIDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis