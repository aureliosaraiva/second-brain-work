---
title: "2025-10-09 Troca de contexto: Baixas - Notes by Gemini"
date: 2025-10-09
datetime_madrid: "2025-10-09 21:03"
datetime_brt: "2025-10-09 16:03"
source: gemini-meet-notes
drive_id: 1t_t2sr10lZvojmjihGdsyy_tNya5-v_dGbVTzvSt6l0
drive_url: null
owner: null
language: null
guests: [Adriano Takeshi Tanaka, Guilherme Ryu Kobori, Marcela Mele Lucato Siffert, Marcos Borba, Maria Eduarda Neves Correia, Sergio Orugian Scudelari Telles, Yom]
absent: [Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2025-10-09_2025-10-09-troca-de-contexto-baixas-notes-by-gemini/gemini-TzvSt6l0.md
raw_id: reu-2025-10-09-2025-10-09-troca-de-contexto-baixas-notes-by-gemini
---

# 2025-10-09 Troca de contexto: Baixas - Notes by Gemini

## Resumo

Guilherme Ryu Kobori apresentou as "baixas de pagamento", distinguindo "baixa na admin" de "baixa no fundo" e explicando os tipos de baixa (total e parcial) e seu processamento via arquivo KNAB. Ele detalhou cenários de baixa parcial, as entradas de baixa (Cobana, operações, Collections) e as implementações de baixa no Dexter, incluindo o fluxo legado e o \`Billing Installments\`, com Maria Eduarda Neves Correia e Yom questionando sobre a aplicação desses fluxos e Adriano Takeshi Tanaka sobre boletos consolidados. Marcos Borba sugeriu a necessidade de um fluxo de esteira e questionou a gestão da baixa em benefícios, com Guilherme Ryu Kobori e Adriano Takeshi Tanaka explicando as limitações da plataforma, e Marcos Borba sugeriu criar uma página no Confluence para consolidar as informações sobre baixas e acesso à documentação.

## Detalhes

- **Baixas de Pagamento** Guilherme Ryu Kobori apresentou o conceito de "baixas" como registro de pagamento, diferenciando "baixa na admin" (registro interno) de "baixa no fundo" (registro no fundo de investimento). Ele explicou que uma parcela é considerada quitada quando os campos \`payment amount\` e \`payment date\` na tabela \`installment\` estão preenchidos.
  - **Contexto de Baixas no Fundo** Guilherme Ryu Kobori detalhou que o fundo de investimento reconhece dois tipos de baixa: total (quitação) e parcial. A baixa de quitação marca a parcela como quitada no fundo, enquanto a baixa parcial indica um pagamento de parte da parcela, que permanece em aberto até uma baixa de quitação final. Ele também destacou que uma baixa de quitação pode ocorrer mesmo com um valor menor do que o total da parcela, geralmente devido a negociações ou descontos.
  - **Processamento de Baixas no Fundo** Guilherme Ryu Kobori explicou que o envio de baixas ao fundo utiliza um arquivo KNAB, que contém dados como valor, data, tipo (quitação ou parcial) e o \`custody ID\` da parcela. Ele também ressaltou que, mesmo que o valor pago em uma baixa parcial exceda o valor da parcela, esta só será considerada quitada pelo fundo após o envio de uma baixa de quitação.
  - **Exemplos de Cenários de Baixa Parcial** Guilherme Ryu Kobori descreveu situações em que a baixa parcial pode ultrapassar o valor da parcela, como em casos de multa e mora não consideradas pelo fundo, ou rescisões simbólicas. Ele também mencionou a necessidade de um ticket manual para quitar contratos que ficaram com um pequeno saldo devedor após o pagamento total. Maria Eduarda Neves Correia questionou se o contexto de baixa se aplica a todos os tipos de empréstimo (antecipo, consignado, cartão), e Guilherme Ryu Kobori confirmou que se aplica a antecipo e consignado, mas não a cartão, pois não há cobrança de parcelas para este último.
  - **Fluxo de Baixas e Contexto Anterior** Marcos Borba sugeriu a necessidade de clarear o processo que antecede uma baixa, desde a origem do contrato até o pagamento final, para nivelar o entendimento da equipe. Ele destacou que, no passado, a gestão de portfólio era toda em "benefícios", e que hoje, o fluxo de baixa é menos comum no "E consignado" devido à responsabilidade da BSP. Guilherme Ryu Kobori concordou em trazer uma linha do tempo ou fluxo de esteira em uma próxima reunião.
  - **Entradas de Baixa** Guilherme Ryu Kobori identificou os principais "players" que registram pagamentos: o Cobana (empresa terceirizada para gestão de boletos), o time de operações que realiza baixas manuais, e o time de *Collections* (recupera e cob mais) responsável pelas cobranças de Pessoa Física (PF). Ele explicou que a baixa manual ocorre quando o retorno automático do Cobana falha devido a problemas de integração ou quando a cobrança é feita "por fora do sistema", como no caso de boletos gerados manualmente devido a atrasos ou negociações.
  - **Negociação B2B e Inadimplência PJ** Guilherme Ryu Kobori explicou o cenário de negociação B2B (inadimplência PJ), onde empresas atrasam o pagamento por mais de 30 dias, inviabilizando o pagamento do boleto original. Nesses casos, o time de negociação gera um novo boleto manual com juros adicionais, e a baixa é lançada manualmente após o pagamento.
  - **Collections e Cobranças PF** Guilherme Ryu Kobori abordou as baixas via *Collections*, que lidam com cobranças de Pessoa Física, como em casos de afastamento do trabalho ou rescisão de contrato. O time de *Collections* assume a responsabilidade pela cobrança, e após o recebimento do pagamento (seja via boleto, Pix, etc.), registra a baixa no Dexter.
  - **Estrutura de Baixas no Dexter** Guilherme Ryu Kobori detalhou as duas implementações de baixa no Dexter: o fluxo legado (boleto associado ao fechamento) e o fluxo via \`Billing Installments\`. O fluxo legado associa parcelas a um \`closing\` (agrupamento de parcelas) e um \`billing\` (boleto), marcando todas as parcelas do fechamento como pagas ao quitar o boleto.
  - **\`Billing Installments\` para Baixas Parciais** Guilherme Ryu Kobori explicou que a tabela \`Billing Installments\` foi criada para resolver o problema de baixas parciais no fluxo legado. Ela permite associar um boleto diretamente a parcelas, sem a necessidade de um fechamento, e possui um marcador para indicar se a cobrança é parcial ou total, tornando-se a fonte da verdade para parcelas pagas nesse novo fluxo. Yom perguntou se um boleto se refere a uma parcela em casos parciais, e Guilherme Ryu Kobori respondeu que geralmente sim, mas que a estrutura não impede que ele se refira a várias.
  - **Boletos Consolidados (Boletagem)** Adriano Takeshi Tanaka perguntou sobre o fluxo de geração de boletos para empresas que consolidam todos os pagamentos em um único boleto. Guilherme Ryu Kobori confirmou que todas as empresas teoricamente utilizam o fluxo de "Boletagem" ou "Boleto Consolidado" gerado pelo time de Gestão Financeira (Jefin).
  - **Diferenças entre Fluxos Legado e \`Billing Installments\`** Maria Eduarda Neves Correia questionou qual produto usa cada fluxo (legado ou novo). Guilherme Ryu Kobori explicou que a escolha do fluxo depende da *feature* que gera a cobrança, não do produto em si. Ele mencionou que fechamentos PJ e rescisões usam o fluxo de \`Billing Installments\`, enquanto *features* legadas, como antecipação de parcelas via operação, usam o fluxo antigo. Ele também afirmou que o Dexter é responsável por selecionar o fluxo correto, verificando a existência de registros em \`Billing Installments\`.
  - **Split Installment (Quebra de Parcelas)** Guilherme Ryu Kobori introduziu a lógica de "Split Installment" (quebra de parcelas), que divide uma parcela em duplicatas (A1, A2) para melhorar a visualização de pagamentos parciais. Ele explicou que, para o fundo, as parcelas quebradas têm o mesmo \`custody ID\`, tornando o processo de pagamento invisível para eles.
  - **Lógica de Baixa Parcial e Quitação para o Fundo** Guilherme Ryu Kobori reforçou que, apesar da invisibilidade das parcelas quebradas para o fundo, é responsabilidade do Dexter informar se a baixa é parcial ou de quitação. Ele descreveu a lógica de *backtracking* no Dexter: se um pagamento recebido é parcial e não houve pagamentos anteriores para aquele \`custody ID\`, ele é enviado como baixa parcial; se já houve um pagamento anterior, o segundo pagamento é enviado como baixa de quitação, independentemente do valor total.
  - **Material Complementar e Dúvidas Frequentes** Guilherme Ryu Kobori compartilhou materiais complementares no Confluence, incluindo documentos sobre baixa integral, estrutura de tabelas, e classes orquestradoras de baixa no Dexter. Ele reiterou que os pontos de foco para o próximo encontro são o que é uma baixa, como o fundo processa pagamentos, a diferença entre baixa total e parcial, e a orquestração desses processos.
  - **Discussão sobre Futuro e Plataforma** Marcos Borba levantou questões sobre a conciliação, fechamento e baixa nos produtos consignado e antecipo, e por que a gestão da baixa ainda está em benefícios, sendo que a plataforma teoricamente poderia lidar com isso. Guilherme Ryu Kobori explicou que a plataforma não sabia cobrar B2B2C (empresas parceiras que descontam de clientes) e que a estrutura de "fechamento" para CNPJ era crucial, algo que a plataforma não possuía. Adriano Takeshi Tanaka confirmou que o "novo consignado" também não realiza isso diretamente, e Marcos Borba concluiu que a gestão de baixa e a geração de KNNAB permanecem em benefícios por essa razão.
  - **Acesso à Documentação e Consolidação de Informações** Maria Eduarda Neves Correia e Yom reportaram problemas de acesso a um documento no Confluence. Marcos Borba sugeriu criar ou reviver uma página estruturada para o time no Confluence, consolidando materiais atualizados e eliminando informações desatualizadas, para facilitar o acesso e o entendimento de todos.

## Próximos passos

- Guilherme Ryu Kobori irá trazer uma linha do tempo e compartilhar o documento do Confluence sobre o material complementar para ajudar a entender o que acontece antes de uma baixa, desde a origem do contrato até o final do processo.
  - Marcos Borba irá criar uma página para o time ou reviver uma existente para estruturar e consolidar materiais atualizados.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=j_oqGXE5gQQyu2e8Lw_ODxIYOAIIigIgABgFCA&detailid=unspecifi
