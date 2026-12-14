# ð Anotações  

 14 de out. de 2025

## Troca de contexto: Baixas

Convidados [Adriano Takeshi Tanaka](mailto:adriano.tanaka@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Yom](mailto:yom.souza@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Marcos Borba](mailto:marcos.borba@creditas.com.br) [Guilherme Ryu Kobori](mailto:guilherme.kobori@creditas.com.br) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [Troca de contexto: Baixas](https://www.google.com/calendar/event?eid=MDZyZTU2dGxmcm0yajY5ZjJwNGY4cDEyN2YgZ3VpbGhlcm1lLmtvYm9yaUBjcmVkaXRhcy5jb20uYnI) 

Registros da reunião [Gravação](https://drive.google.com/file/d/1YaPTcpB8quFdx_SxNQs35mD6OkFPXx9l/view?usp=drive_web) 

  

### Resumo

Guilherme Ryu Kobori apresentou os diversos tipos de baixas, incluindo fechamento PJ, fechamento PF (para cobrança individual e antecipação), baixa de rescisão e baixa COB+ Recupera. Ele detalhou o funcionamento do fechamento PJ, que permite a quebra de parcelas, e o fechamento PF, que só permite quitar parcelas completas, além de explicar as baixas de rescisão e o processo de cobrança do COB+ Recupera. Guilherme Ryu Kobori também esclareceu o vocabulário e fluxo de "kinabs" e "liquidation requests", e discutiu o processo de desfazimento de baixas e cenários comuns de problemas, enquanto Marcos Borba sugeriu a inclusão de tópicos sobre a originação e desembolso do Antecipa e uma linha do tempo geral do ciclo de vida de um empréstimo.

### Detalhes

  - **Tipos de Baixas** Guilherme Ryu Kobori apresentou os diferentes tipos de baixas existentes, incluindo o fechamento PJ, identificável pelo "origin do Cing" como 'D' de 'def', que agrupa várias parcelas por CNPJ e investidor. Também foram mencionados o fechamento PF para cobranças individuais e antecipação de parcelas, a baixa de rescisão, e as baixas de COB+ recupera, que não utilizam a estrutura de fechamento e têm suas próprias regras de validação de dados. Finalmente, foi introduzida a nova baixa via "billing", que atua diretamente na parcela e prevê a quebra para pagamentos parciais.
  - **Fechamento PJ e Quebra de Parcelas** O fechamento PJ agrupa múltiplas parcelas por CNPJ e por investidor, como a Bank, e é identificado pelo origin 'D' de 'def'. Guilherme Ryu Kobori explicou que, ao contrário do passado, os pagamentos agora caem em uma conta "escor" antes de serem redirecionados aos fundos, e que este tipo de baixa pode ter quebra de parcelas, visível pelo marcador de parcial, onde uma parcela pode ser dividida e cobrada em diferentes momentos. A estrutura utiliza "billing installments" para associar um ID de "billing" a todas as parcelas e registrar detalhes como valor pago e atrasos.
  - **Fechamento PF** O fechamento PF abrange duas origens: 'I' para cobrança individual, usada quando parcelas são quebradas ou há remoções da conciliação (como afastamento de funcionário), e 'E' para "early payment", que permite a antecipação de parcelas. Guilherme Ryu Kobori destacou que este tipo de fechamento não permite a quebra de valores, ou seja, só é possível quitar parcelas completas, e a antecipação sempre prioriza as últimas parcelas do contrato para abater mais juros. Além disso, os fechamentos PF não utilizam "billing installments", dependendo diretamente do registro do fechamento.
  - **Baixas de Rescisão** As baixas de rescisão são identificadas pelo "origin T" de "rescisão" e utilizam a estrutura de "billing installments", mas com uma cobrança parcial que não quebra as parcelas fisicamente. Guilherme Ryu Kobori detalhou que, nesses casos, o valor restante de uma parcela parcialmente cobrada é recalculado e fica pendente. Esse fluxo pode gerar "fechamentos zerados" que, embora incomuns, são previstos, e a visualização da cobrança parcial só é possível via "billing installments".
  - **Baixa COB+ Recupera** Após a rescisão, a cobrança é gerenciada pelo time de COB+ Recupera, que não utiliza a estrutura de fechamento da empresa, mas sim uma "billing" com a descrição "page partner", registrando as informações em uma tabela de auditoria via "webhook". Guilherme Ryu Kobori explicou que, nesse fluxo, a validação dos dados de baixa é mínima devido às negociações de dívida, e valores de quitação podem ser inferiores ao esperado, mas são aceitos pelo fundo para recuperar algo em vez de nada.
  - **Vocabulário e Fluxo de Kinabs** Guilherme Ryu Kobori esclareceu a terminologia de "kinabs", que são arquivos de registro de operações para fundos, equivalentes a um "input profundo de investimento". Existem dois tipos: "kinab de baixa", que registra o pagamento de parcelas, e "kinab de sessão", que registra contratos no fundo. Atualmente, há um layout único para todos os fundos, facilitando a manutenção.
  - **Rotina de Geração de Kinabs e Liquidation Requests** A rotina "generate remittance bates", que roda diariamente, busca "liquidation requests" criadas no dia anterior (D-1) para gerar os "kinabs". Guilherme Ryu Kobori explicou que cada "liquidation request" é um pedido de baixa com status (finalizado, cancelado, pendente) e informações sobre a parcela e o pagamento. As "liquidations" representam o que de fato entrou no arquivo "kinab", servindo como auditoria.
  - **Desfazimento de Baixas e Cenários Comuns de Problemas** Guilherme Ryu Kobori abordou o processo de desfazer uma baixa: quando isso ocorre, a "liquidation request" é sempre cancelada, mesmo que já estivesse finalizada, e o fundo precisa remover o registro manualmente, pois não há comunicação automática. No caso de problemas, "registros não encontrados" em baixas parciais ou inconsistências em "custódia IDs" (identificadores de fundo) são comuns e frequentemente exigem investigação no "billing installments" para entender o que aconteceu.
  - **Próximos Tópicos e Sugestões** Guilherme Ryu Kobori apresentou os próximos temas para discussão, incluindo fechamentos, boletos e boletagem consolidada, desembolso, e tickets focados em cartões. Marcos Borba sugeriu incluir a originação e os problemas conhecidos de desembolso do Antecipa, e também uma linha do tempo geral do ciclo de vida de um empréstimo para contextualizar onde as baixas se encaixam. Guilherme Ryu Kobori concordou em adicionar esses tópicos.

### Próximas etapas sugeridas

  - Guilherme Ryu Kobori vai incluir no próximo encontro uma linha do tempo para explicar onde os processos de baixa são aplicados no ciclo de vida de um empréstimo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=brnV_TotqpXGsRS6Z_5SDxISOAIIigIgABgFCA&detailid=unspecifi