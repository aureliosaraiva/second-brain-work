# **ð Observações**  

 jul. 24, 2026

## **Alinhamentos WebPeak: Carteirização Decisões Assistidas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Mônica De Paula](mailto:monica.depaula@webpeak.com.br) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ana Brun](mailto:ana.brun@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) <tulio.freitas@creditas.com> <marcos.custodio@webpeak.com.br> <thairinck.silva@webpeak.com.br> <max.barros@webpeak.com.br> [~~Natasha Barros~~](mailto:natasha.barros@creditas.com) [~~Paula Carolina Silva~~](mailto:paula.silva1@creditas.com)

Anexos [Alinhamentos WebPeak: Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=N2Y4YjdpbGJkbGJrMWxnY2VqbjZuZWhoYjJfMjAyNjA3MjRUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?usp=meet_tnfm_calendar) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Recording](https://drive.google.com/file/d/1nALkCdti1BkJ9CDJEFDUbEhWo_hSLrVL/view?usp=drive_web) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Chat](https://drive.google.com/file/d/1SErCBTEQXk1BYjmjd6S4LtAlHetPPv30/view?usp=drive_web)

  
  

### **Resumo**

A reunião abordou a estrutura do novo módulo de análises e definiu a abordagem técnica via SQL.  
  
**Estrutura do novo módulo**  
O novo espaço de trabalho foi configurado com filas de análise e registros. A nomenclatura padronizada utiliza a identificação de análise combinada ao identificador de busca Lap.  
  
**Regras de negócio validadas**  
A lógica de prioridade para processos de reprocessamento e recarga foi confirmada, priorizando o reprocessamento. Testes realizados validaram os fluxos operacionais e a integridade dos dados no sistema.  
  
**Definição da abordagem técnica**  
A abordagem de consulta por linguagem de consulta estruturada foi escolhida para processar altos volumes de dados. Essa solução elimina a necessidade de paginação manual e assegura maior eficiência sistêmica.

  
  

### **Próximas etapas**

  - \[Thairinck Silva\] Ajustar nomenclatura: Atualizar o padrão de nomes dos registros de análise para incluir o identificador da análise seguido pelo identificador da proposta.
  - \[Max Barros\] Enviar documentação: Compartilhar por e-mail o documento PDF e o cURL contendo o resumo dos fluxos e testes realizados.
  - \[Kauan Takeda\] Adicionar participante: Adicionar o desenvolvedor aos convites das próximas reuniões após confirmar a disponibilidade com o gestor da agenda.
  - \[Max Barros\] Atualizar script: Incluir o novo contexto solicitado nas variáveis de contextos válidos do script.
  - \[Thairinck Silva\] Liberar acesso: Configurar as permissões de acesso ao novo módulo na sandbox para o e-mail de integração utilizado.
  - \[Kauan Takeda\] Validar volumetria: Confirmar os dados de volumetria de tarefas e solicitações para orientar a escolha do método de pesquisa no CRM.
  - \[Max Barros\] Enviar documentacao: Encaminhar o arquivo PDF e o codigo cURL conforme discutido na reuniao.
  - \[Max Barros\] Ajustar retorno de API: Modificar a estrutura da API para que ela retorne sempre um array de analises.
  - \[Kauan Takeda\] Investigar volumetria: Verificar e buscar os dados sobre a quantidade de analises esperadas para o projeto.

  
  

### **Detalhes**

  - **Início da reunião e apresentação dos novos módulos**: Thairinck Silva, Naionara Ramos De Maceda, Max Barros e Kauan Takeda discutiram o início da reunião, decidindo proceder com a apresentação sem a presença de André. Thairinck Silva apresentou a criação do novo Team Space "Auto Equity" no CRM, que contempla dois módulos distintos: filas de análise e análises.
  - **Módulo de Filas de Análise**: Thairinck Silva detalhou a estrutura do módulo de filas, explicando que este inclui informações como tempo de SLA, prioridade, nome e um subformulário para os usuários alocados. Foi esclarecido que o acesso é restrito a administradores e que a inclusão de usuários será realizada após a regularização das licenças no CRM.
  - **Definição da nomenclatura das análises**: Durante a apresentação do módulo de análises, o grupo debateu o padrão de nomenclatura dos registros. Após considerarem sugestões de Naionara Ramos De Maceda e Dalton Concencio, definiu-se que o nome da análise seguirá o padrão "ID da Análise + ID da Lap", facilitando a identificação pelos usuários, visto que a "Lap" é um meio de busca comum.
  - **Visualização e regras de negócio no CRM**: Thairinck Silva demonstrou o módulo de análises, composto por dados como status, fila, proprietário, ID da análise e da Lap. Adicionalmente, foi incluída uma aba de regras de negócio com campos checkbox para "reflow" e "topup", além de metadados de criação e atualização necessários para a integração.
  - **Lógica de prioridade para Reflow e Topup**: A equipe esclareceu a regra de prioridade para os contextos "reflow" e "topup". Max Barros confirmou que, caso ambos os valores sejam recebidos como verdadeiros ("true"), o sistema priorizará o "reflow" por ser considerado uma ordem de grandeza maior na regra de negócio.
  - **Testes do script (Postman)**: Max Barros apresentou os testes realizados via Postman, totalizando 20 casos que cobrem fluxos normais e cenários de erro. Foi demonstrado o envio dos dados sem a necessidade de formatação manual complexa, bem como o processo de criação e conclusão de um registro, validando a atualização dos status no CRM.
  - **Convites de agenda**: Thairinck Silva solicitou que Max Barros fosse adicionado aos convites das futuras reuniões para garantir o alinhamento do time. Kauan Takeda confirmou a inclusão de Max Barros na agenda após verificar a disponibilidade.
  - **Adição de novo contexto**: Kauan Takeda solicitou a inclusão de um novo contexto para as filas de análise. Max Barros esclareceu que o processo é simples e pode ser realizado diretamente na variável de contextos válidos definida no início do script.
  - **Sandbox e permissões**: Houve uma discussão sobre a reconstrução da Sandbox, com Thairinck Silva alertando sobre a possibilidade de perda de alterações locais. Adicionalmente, Naionara Ramos De Maceda solicitou acesso ao novo módulo para um usuário específico utilizado na integração, o que foi prontamente providenciado por Thairinck Silva.
  - **Confirmação de acesso**: Thairinck Silva verificou o perfil do usuário solicitado por Naionara Ramos De Maceda e confirmou que este possui permissão de administrador, garantindo o acesso necessário ao novo módulo.
  - **Próximos passos (Script de consumo)**: A equipe discutiu o desenvolvimento do script de consumo, que utilizará o e-mail do usuário como parâmetro para atribuir o proprietário da análise. O objetivo é que o script defina a análise priorizada para o operador conforme as regras estabelecidas.
  - **Volumetria e abordagem técnica**: O grupo debateu a volumetria esperada para o sistema. Dalton Concencio estimou um cenário inicial reduzido, de 10 a 20 casos por dia, com potencial de chegar a 10.000 solicitações mensais a longo prazo. Thairinck Silva explicou as abordagens de consulta (API vs. SQL) e defendeu o uso da consulta SQL para lidar eficientemente com volumes maiores de dados.
  - **Análise de custo e eficiência**: Thairinck Silva esclareceu que, considerando o número esperado de usuários e os créditos diários do CRM, a diferença de custo entre as abordagens técnicas (API vs. SQL) é irrelevante. A equipe validou a escolha pela abordagem SQL por ser a mais eficiente e adequada para alta volumetria.
  - **Definição da abordagem técnica**: Após a análise dos prós e contras, a equipe confirmou que o script de consumo seguirá a abordagem de consulta SQL, por ser a solução mais adequada para grandes volumes de dados e evitar a necessidade de paginação manual complexa.
  - **Lógica de atribuição de múltiplas análises**: Kauan Takeda questionou a possibilidade de atribuir automaticamente todas as tarefas da mesma "Lap ID" ao mesmo usuário quando uma delas for selecionada. Dalton Concencio e Kauan Takeda discutiram a importância de manter a consistência no tratamento de tarefas do mesmo cliente.
  - **Implementação de retorno em array**: O grupo concordou que, futuramente, o script poderá retornar um conjunto (array) de análises para permitir a atribuição em lote de tarefas vinculadas à mesma "Lap ID". Para a entrega da próxima semana, Max Barros preparará a estrutura para que o retorno seja sempre um array, antecipando essa necessidade.
  - **Encerramento**: A equipe confirmou o alinhamento para a próxima sexta-feira e a eficácia dos ajustes na agenda. A reunião foi encerrada com o compromisso de envio dos documentos por parte de Max Barros.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ls21Yveby0GCkX8r9nEQDxIROAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis