# **ð Observações**  

 ago. 20, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Jovana Caetano~~](mailto:jovana.peres@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Gustavo De Paschoa Nolasco De Castro~~](mailto:gustavo.castro@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Yasmin Alves~~](mailto:yasmin.alves@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjA4MjBUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

O grupo reestruturou o fluxo operacional de leads com IQ externo via segmentação de tarefas automatizadas.  
  
**Análise do fluxo atual**  
A equipe debateu as ineficiências causadas pelo fluxo manual de leads com IQ externo e a necessidade de separar tarefas de emissão de contrato das etapas de liberação. O processo atual apresenta riscos operacionais relacionados ao vencimento de boletos antes da assinatura.  
  
**Definição da nova arquitetura**  
Foi decidido adotar a separação definitiva entre a etapa de emissão e a de liberação pós-assinatura para escalar o sistema. Essa abordagem elimina a necessidade de emitir novos contratos em casos de divergência de valores, utilizando a política de crédito existente.  
  
**Implementação e ajustes técnicos**  
O desenvolvimento da nova tarefa de liberação ocorrerá em paralelo com atualizações no orquestrador de contratos. A equipe pausará implementações imediatas para validar o novo fluxo estruturado e evitar interrupções operacionais.

  
  

### **Próximas etapas**

  - \[Leonardo Sciola\] Definir filtro Jira: Definir o filtro correto no Jira para realizar o rastreamento dos temas do programa.
  - \[Renan Santos\] Mapear fluxo IQ: Conversar com os times de formalização e crédito para mapear o fluxo antigo. Ajustar as etapas da nova arquitetura com base nessa análise para tratar o IQ.
  - \[Tatiana Nogueira\] Organizar reunião alinhamento: Organizar uma reunião com os times de formalização e crédito para definir a solução definitiva do fluxo de IQ após a assinatura do contrato.
  - \[Renan Santos\] Finalizar Revisão Proposta: Finalizar a demanda de revisão de proposta incluindo a implementação do orquestrador.
  - \[Renan Santos\] Criar Etapa Liberação: Criar nova etapa de tarefa de liberação pós assinatura de contrato exclusiva para casos de quitação de IQ.
  - \[O grupo\] Desenhar Fluxo Operacional: Desenhar e revisar o fluxo operacional completo contendo a nova tarefa de backoffice.
  - \[Felipe Lopes Cuore\] Definir Regras IQ: Construir regras da política de contrato para identificar e lidar com diferentes tipos de quitação de IQ. Abrir chamado técnico para estruturar essa lógica no motor de políticas.
  - \[Renan Santos\] Remover Item IQ: Remover o item de IQ do ambiente de produção temporariamente.
  - \[Tatiana Nogueira\] Validar Fluxo: Enviar o fluxo desenhado para conferência dos participantes da reunião.

  
  

### **Detalhes**

  - **Atualização de Acompanhamento de Projetos**: Leonardo Sciola iniciou a conversa mencionando ter realizado um levantamento prévio de temas em atraso utilizando uma planilha, enquanto Tatiana Nogueira apontou que não estava mais atualizando este documento e sugeriu o uso do Gira para futuros acompanhamentos, desde que os filtros adequados fossem definidos.
  - **Contexto de Leads com IQ Externo**: Tatiana Nogueira explicou que o time entrou com leads que possuem IQ externo através de um fluxo manual envolvendo a equipe de formalização. O plano futuro é criar um componente de autoatendimento, mas, por ora, o processo envolve o time de formalização identificando o IQ, derivando para o comercial solicitar documentos e, após o retorno, a formalização aprova ou rejeita para envio ao time de BSP para pagamento.
  - **Desafios de Permissionamento e Fluxo**: Foi identificado um problema de permissão, onde tarefas de liberação não deveriam ser visíveis para todos os membros da equipe. Dalton Concencio ressaltou que a tarefa de validação de boleto deve ocorrer após o processo de emissão e ser restrita às pessoas que atuam na liberação, evitando cortes no fluxo de trabalho.
  - **Soluções Técnicas Discutidas**: Ronaldo Dias e Renan Santos discutiram alternativas para a separação das tarefas, cogitando a criação de uma tarefa específica para IQ ou uma tarefa dedicada apenas à liberação, separada da formalização, para tornar a distinção de times mais evidente no sistema.
  - **Limitações da Arquitetura Atual**: Felipe Lopes Cuore questionou se a política de contrato atual é a original e observou que a tarefa de liberação, na nova arquitetura, precisa ocorrer antes da emissão do contrato. Ele expressou preocupação sobre o travamento do fluxo se tarefas forem inseridas após a liberação do contrato.
  - **Necessidade de Verificação Manual**: Felipe Lopes Cuore enfatizou que o time de liberação precisa realizar um cheque adicional de restrições ou dívida ativa, pois o pagamento do boleto de IQ ocorre antes da inserção do gravame, o que exige uma atividade manual específica de liberação.
  - **Refinamento do Fluxo de Retorno**: Tatiana Nogueira, Dalton Concencio e Ronaldo Dias esclareceram que, no fluxo de retorno, a tarefa não deve voltar para a formalização (emissão), mas sim seguir diretamente para a liberação, uma vez que a documentação de IQ é analisada por este último time.
  - **Riscos Operacionais e Vencimento de Boletos**: Dalton Concencio e Ronaldo Dias discutiram o desafio do vencimento de boletos. Ficou claro que o fluxo atual, que ocorre antes da assinatura do contrato, assume o risco de expiração do boleto, e há uma necessidade de ajustar esse momento no fluxo para garantir a validade operacional.
  - **Atualizações no Orquestrador**: Renan Santos informou que uma entrega prevista para a próxima semana permitirá que o orquestrador gerencie as etapas do contrato. Isso possibilitará a criação de uma tarefa de formalização após a assinatura do contrato antes de seguir para a BSP.
  - **Consenso sobre Separação de Tarefas**: Tatiana Nogueira e o restante do grupo concordaram em adotar a solução de separar a tarefa em duas etapas: uma de "emissão" e outra de "liberação" (pós-assinatura), evitando criar uma tarefa específica apenas para IQ, o que tornaria a estrutura escalável para outros itens futuros.
  - **Riscos de Fluxo Antes da Assinatura**: Dalton Concencio reforçou que realizar a coleta de documentos antes da assinatura é arriscado operacionalmente devido à volatilidade das datas de vencimento dos boletos e à complexidade das financeiras.
  - **Filtros e Atuação Humana**: Renan Santos explicou que, embora existam filtros na plataforma para não trazer leads com IQ, alguns usuários não informam a existência do IQ no formulário (QForm). Nesses casos, o problema só é identificado na etapa de formalização, onde o analista realiza o refluxo.
  - **Dúvidas sobre o Processo de Crédito**: Renan Santos levantou dúvidas sobre como o valor total do contrato é impactado quando o valor do IQ é descoberto apenas após a emissão. Felipe Lopes Cuore explicou que o time de crédito geralmente aprova o valor máximo, evitando a necessidade de constantes refluxos.
  - **Papel do Time de Crédito**: Lilian Celeguim esclareceu que o time de crédito sempre aprova o valor máximo liberado para o cliente, considerando os limitantes. Portanto, não é necessário realizar um refluxo para crédito se o valor do IQ estiver dentro do teto já aprovado.
  - **Impacto Operacional do Fluxo**: Flávio Costa Schechter reforçou que, do ponto de vista do risco, não há diferença entre um pagamento via Pix ou boleto de IQ, tratando-se de uma questão 100% operacional.
  - **Tratamento de Discrepâncias de Valores**: Renan Santos expressou preocupação caso o valor informado pelo cliente no formulário divirja do valor real do boleto. Tatiana Nogueira sugeriu que, nesses casos, o comercial deve alinhar com o cliente antes de gerar um novo refluxo.
  - **Cenários Operacionais**: Felipe Lopes Cuore detalhou dois cenários principais: o cliente que não informa o IQ (descoberto na formalização com refluxo para crédito) e o cliente que já possui aprovação com IQ (seguindo o fluxo normal e descontando o valor no desembolso da BSP).
  - **Gestão de Valores em Contrato**: Felipe Lopes Cuore confirmou que não é necessário reemitir o contrato se houver diferença de valores, pois as cláusulas contratuais já resguardam a instituição e o desembolso é feito pela BSP, descontando o valor do IQ do total disponível.
  - **Desenvolvimento da Nova Tarefa**: Renan Santos e o grupo concluíram que, uma vez finalizada a demanda de revisão de proposta, será criada uma nova tarefa de liberação pós-assinatura. Esta tarefa será disparada apenas quando houver necessidade de lidar com IQ.
  - **Priorização e Identificação de IQ**: Dalton Concencio reforçou a necessidade de manter a priorização de IQ. Renan Santos indicou que a separação das tarefas permitirá essa priorização e que, se o cliente informar IQ mas a política indicar o contrário, o fluxo poderá ser ajustado.
  - **Tags e Marcações**: Discussão sobre o uso de "tags" (etiquetas) para identificar leads com IQ. Renan Santos sugeriu que o uso pode ser opcional ou definido após a confirmação pela política, já que a tarefa de liberação será criada dinamicamente.
  - **Testes e Implementação**: Renan Santos sugeriu que, embora não valha a pena testar o fluxo atual que será substituído, eles podem paralelizar o trabalho de criação da tarefa de liberação enquanto o orquestrador é atualizado.
  - **Política de Contrato e Atualizações**: Felipe Lopes Cuore mencionou que novas atualizações da B3 permitirão construir regras para que a política de contrato decida automaticamente sobre a emissão, evitando que casos complexos precisem passar por mesas de tarefa caso a política consiga validar os dados.
  - **Encerramento e Próximos Passos**: Tatiana Nogueira solicitou que a equipe de desenvolvimento, liderada por Renan Santos, pause a subida de qualquer alteração relacionada ao IQ até que o fluxo organizado seja revisado e validado. O time se comprometeu a realizar um double check do fluxo antes da implementação final.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fQSF6jMc8mBouZbTUQNPDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis