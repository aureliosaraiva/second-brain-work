---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-09-24
datetime_madrid: "2026-09-24 15:40"
datetime_brt: "2026-09-24 10:40"
source: gemini-meet-notes
drive_id: 1xkqaAQLRBjBB5YDkdAmm_4vPfd8jJ0ihUGuy-WaQYiw
drive_url: null
owner: null
language: null
guests: [Ana Brun, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Lucas Souza, Marcela Esteves Brito, Marcelo Rodrigues (Marcelinho), Max Barroso, Miriam Komatsu, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Victor Barros Maciel, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Andre Da Silva Cardoso, Carolina Gancev, Chinnon Santos, Dalton Concencio, Guilherme Dekker, Guilherme Malinski, Leonardo Cruz, Marcelo Lucio Onofre Nogueira, Maria Moreira, Natasha Barros, Paula Carolina Silva, Renato Filippelli, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-24_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-y-WaQYiw.md
raw_id: reu-2026-09-24-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Atualização de shadow mode com debate sobre regras de descarte e integrações de contratos

**Regras de descarte comercial**
Debate sobre o limite para o descarte comercial livre até a assinatura do contrato. Decisão de que cancelamentos pós-assinatura exigem solicitação formal.

**Validade e expiração de propostas**
Discussão sobre o impacto da expiração de propostas e a necessidade de integração com ClickSign. Análise de prazos e métricas de analytics.

## Detalhes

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
