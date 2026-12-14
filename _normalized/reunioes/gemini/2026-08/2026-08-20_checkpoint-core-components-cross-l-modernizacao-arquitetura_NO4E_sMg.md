---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-08-20
datetime_madrid: "2026-08-20 16:04"
datetime_brt: "2026-08-20 11:04"
source: gemini-meet-notes
drive_id: 1ou0vG8Q4-CCpFIRjOYREgIoEyki7fB_f6MZNO4E_sMg
drive_url: "https://docs.google.com/document/d/1ou0vG8Q4-CCpFIRjOYREgIoEyki7fB_f6MZNO4E_sMg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Leonardo Sciola, Lucas Satiro, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Paula Carolina Silva, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro]
absent: [Carolina Gancev, Chinnon Santos, Eduardo Maçan, Guilherme Dekker, Gustavo De Paschoa Nolasco De Castro, Jovana Caetano, Leonardo Cruz, Lucas Souza, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Vinicius Gomes Felipe, Yasmin Alves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-20_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-NO4E_sMg.md
raw_id: reu-2026-08-20-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

O grupo reestruturou o fluxo operacional de leads com IQ externo via segmentação de tarefas automatizadas.

**Análise do fluxo atual**
A equipe debateu as ineficiências causadas pelo fluxo manual de leads com IQ externo e a necessidade de separar tarefas de emissão de contrato das etapas de liberação. O processo atual apresenta riscos operacionais relacionados ao vencimento de boletos antes da assinatura.

**Definição da nova arquitetura**
Foi decidido adotar a separação definitiva entre a etapa de emissão e a de liberação pós-assinatura para escalar o sistema. Essa abordagem elimina a necessidade de emitir novos contratos em casos de divergência de valores, utilizando a política de crédito existente.

**Implementação e ajustes técnicos**
O desenvolvimento da nova tarefa de liberação ocorrerá em paralelo com atualizações no orquestrador de contratos. A equipe pausará implementações imediatas para validar o novo fluxo estruturado e evitar interrupções operacionais.

## Detalhes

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
