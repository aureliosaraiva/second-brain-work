# **ð Observações**  

 set. 24, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [Thais Matos](mailto:thais.matos@creditas.com.br) [Marcela Esteves Brito](mailto:marcela.brito@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Maria Moreira~~](mailto:maria.moreira@creditas.com.br) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Paula Carolina Silva~~](mailto:paula.silva1@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Dalton Concencio~~](mailto:dalton.concencio@creditas.com) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjA5MjRUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Atualização de shadow mode com debate sobre regras de descarte e integrações de contratos  
  
**Regras de descarte comercial**  
Debate sobre o limite para o descarte comercial livre até a assinatura do contrato. Decisão de que cancelamentos pós-assinatura exigem solicitação formal.  
  
**Validade e expiração de propostas**  
Discussão sobre o impacto da expiração de propostas e a necessidade de integração com ClickSign. Análise de prazos e métricas de analytics.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Regras de validade e reativação de LAPs** A definição de políticas para extensão de prazos de validade e reativação de LAPs expiradas foi deliberada mas deixada pendente para discussões futuras.
  - **Reaproveitamento de LAPs expiradas na esteira** A escolha entre reutilizar L applications expiradas ou recriá-las na esteira foi debatida, mas a definição de seus limites exatos e impacto em métricas ficou pendente.

  

## **Alinhada**

  - **Restrição de descarte comercial pós-assinatura** Ficou estabelecido que os consultores comerciais não terão mais autonomia ou permissão para descartar propostas após a assinatura do contrato.
  - **Cancelamento automático de contratos após descarte** Ficou alinhado que o sistema de contratos escutará o evento de descarte da LAP para realizar automaticamente o cancelamento junto ao fornecedor (ClickSign).

  
  

### **Próximas etapas**

  - \[O grupo\] Bloquear descarte pós-assinatura: Desativar a permissão de cancelamento de propostas pelo time comercial após a formalização do contrato para evitar erros no processo de desembolso.
  - \[Henrique Luiz Sousa\] Sincronizar cancelamento contratual: Configurar a integração para sinalizar o descarte da proposta ao serviço de contratos e cancelar a assinatura no fornecedor como Click Sign.
  - \[Henrique Luiz Sousa\] Validar análise Trush: Alinhar com o time a análise dos primeiros casos da nova ferramenta de documentoscopia pela manhã para validar a funcionalidade.
  - \[O grupo\] Discutir descarte automático: Realizar reunião para definir as regras e políticas de expiração e cancelamento automático de propostas na nova esteira.

  
  

### **Detalhes**

  - **Atualização sobre o Shadow Mode e Roteamento de Fornecedor**: Vitor Ribeiro e Fernando Guimaraes De Andrade Ferreira Dos Santos discutem o shadow mode e o envio inicial de cerca de 10% dos casos para outro fornecedor pelo time de TR. Vitor Ribeiro confirma que comunicou o time de TR para realizar a parametrização e habilitar o envio.
  - **Definição da Regra de Descarte pelo Time Comercial**: Tatiana Nogueira introduz a pauta sobre a regra que permite ao time comercial descartar propostas em qualquer etapa, apontando que isso pode gerar conflitos caso o cliente já esteja na fase de desembolso na BSP. Renan Santos e Tatiana Nogueira discutem que o limite adequado para o descarte comercial livre deveria ser até a assinatura do contrato.
  - **Tratamento de Descarte Pós-Assinatura**: Tatiana Nogueira e Renan Santos abordam cenários em que o cliente desiste após assinar o contrato. Renan Santos explica que, pós-assinatura, com o uso de pagamentos automáticos, o comercial não deve descartar via backoffice, mas sim solicitar o cancelamento à BSP. Felipe Lopes Cuore aponta que cancelamentos automáticos seguem o fluxo de arrependimento de 7 dias e que o descarte na BSP não reflete automaticamente no MPO ou backoffice. Walace Silva e Renan Santos confirmam que a falta de sincronização automática exige checagens manuais ou acionamento de lideranças e formalização.
  - **Implementação de Trava Sistêmica para Descarte Comercial**: Aurelio Saraiva argumenta que depender de decisões humanas para cancelamentos pós-assinatura gera falhas e defende uma trava sistêmica que bloqueie o cancelamento comercial após a assinatura, exigindo aprovação da liderança. Felipe Lopes Cuore corrobora que 90% dos casos não possuem assinatura e que o fluxo atual já requer o cancelamento prévio da CCB na formalização. Felipe Lopes Cuore e Walace Silva detalham as complexidades do fluxo de arrependimento e devolução de valores envolvendo o time de CX, B3 e bancos anteriores. Aurelio Saraiva reforça a necessidade de remover a autonomia de descarte do consultor a partir da assinatura.
  - **Tratamento de Exceções de Dados Bancários Pós-Assinatura**: Walace Silva expõe casos em que o cliente assina o contrato, mas desaparece ou altera dados bancários (como chave Pix para conta pessoa jurídica) no meio do processo, impedindo o desembolso. Eduardo Maçan e Marcelo Rodrigues (Marcelinho) comentam que os clientes podem alterar chaves Pix e recadastrá-las, gerando invalidações. Felipe Lopes Cuore e Renan Santos esclarecem que, se a BSP descartar a proposta devido a dados incorretos e realizar o refluxo, o contrato deixa de estar assinado e o comercial recupera a opção de descarte.
  - **Expiração de Propostas e Integração com Plataformas de Contrato**: Marcelo Rodrigues (Marcelinho) aponta que as propostas (loan applications / LAPs) possuem uma data de expiração (como 40 dias) que aciona o descarte automático independentemente da etapa. Renan Santos, Marcelo Rodrigues (Marcelinho) e Felipe Lopes Cuore discutem os impactos desse descarte automático em negociações prolongadas. Walace Silva, Marcelo Rodrigues (Marcelinho) e Renan Santos debatem que o descarte de uma LAP interrompe o fluxo sem possibilidade de reversão na nova esteira, motivando a necessidade de integração com a ClickSign (via Henrique Luiz Sousa e Renan Santos) para cancelar contratos nos fornecedores e evitar assinaturas posteriores.
  - **Validade da Loan Application e Exceções de Crédito**: Felipe Bergamin, Renan Santos e Felipe Lopes Cuore discutem a relação entre a validade da LAP e o descarte do lead. Felipe Lopes Cuore sugere criar um permissionamento para o time de crédito abrir exceções e estender prazos de validade da proposta, evitando prejuízos ao consultor e ao cliente. Renan Santos explica que o sistema opera com prazos definidos por política (como 7 ou 30 dias) e que prorrogações exigiriam novas análises de crédito e risco. Bruna Iosimura questiona o time de crédito sobre a necessidade de recriar uma nova LAP após o vencimento, similar à esteira antiga. Flávio Costa Schechter declara não ter uma posição definitiva, enquanto Marcelo Rodrigues (Marcelinho) e Renan Santos debatem se é preferível reutilizar a mesma LAP ou gerar uma nova mantendo o histórico. Aurelio Saraiva alerta que a reutilização infinita da LAP pode distorcer métricas de analytics, exigindo um limite de tempo estipulado.
  - **Atualizações de Projetos e Encerramento da Reunião**: Renan Santos abre espaço para outros tópicos, e Vitor Ribeiro informa que o time de TR planeja aplicar a documentoscopia para 10% dos casos. Henrique Luiz Sousa confirma alinhamento interno com o respectivo time. Ana Brun relata que o time comercial concluiu a mensuração dos pontos necessários para atuar de ponta a ponta no portal de operações junto com Tatiana Nogueira e Renan Santos, aguardando as entregas para iniciar os testes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=FW6oPbFzs7VC3ouCpj26DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis