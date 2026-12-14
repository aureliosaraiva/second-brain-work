# ð Anotações  

 23 de out. de 2025

## Troca de contexto: Fechamentos, conciliação, boletos e boletões

Convidados [Adriano Takeshi Tanaka](mailto:adriano.tanaka@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Yom](mailto:yom.souza@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Guilherme Ryu Kobori](mailto:guilherme.kobori@creditas.com.br) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcos Borba~~](mailto:marcos.borba@creditas.com.br)

Anexos [Troca de contexto: Fechamentos, conciliação, boletos e boletões](https://www.google.com/calendar/event?eid=NDkzcWU3ZHNnMWYydWg4bzZtNWhuZGFpdDVfMjAyNTEwMjNUMTgwMDAwWiBndWlsaGVybWUua29ib3JpQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Gravação](https://drive.google.com/file/d/1reU3VsYPICXbgwHKoMLUrfjPbopLjrb6/view?usp=drive_web) 

  

### Resumo

Guilherme Ryu Kobori detalhou o processo de fechamento e cobrança, explicando os termos essenciais, as rotinas de pré-fechamento e a geração de boletos. Maria Eduarda Neves Correia e Yom levantaram questões sobre a baixa de boletos e parcelas duplicadas, às quais Guilherme Ryu Kobori e Adriano Takeshi Tanaka sugeriram investigar a origem da baixa e alinhar com a equipe de portfólio. As discussões se concentraram na melhoria da conciliação e na resolução de problemas de pagamentos duplicados.

### Detalhes

  - **Visão Geral do Processo de Fechamento e Cobrança** Guilherme Ryu Kobori iniciou a reunião descrevendo o fluxo de fechamento, conciliação e cobrança, destacando o diagrama do ciclo de vida da simulação até a baixa. Ele mencionou que, embora o foco atual não seja o antecipo ou o desembolso, esses tópicos serão abordados em encontros futuros, e que o processo atual se concentra em fechamentos, que geram conciliações e resultam em cobranças via boleto.
  - **Definições de Termos Essenciais** Guilherme Ryu Kobori explicou os termos "mês de referência" e "mês de desconto em folha", esclarecendo que o mês de referência se alinha ao vencimento da parcela, enquanto o mês de desconto em folha geralmente se refere ao mês anterior ao vencimento, causando confusão comum com o RH. Ele também abordou o conceito de "fundo investidor" para fechamentos, explicando que, historicamente, as cobranças eram feitas por fundo, o que gerava múltiplos fechamentos para uma mesma empresa, e introduziu o termo "invoice" como um evento de criação de fechamento.
  - **Rotinas de Pré-Fechamento e Geração de Fechamentos** Guilherme Ryu Kobori detalhou as rotinas tecnológicas envolvidas no fechamento, incluindo uma rotina de pré-fechamento que expira contratos não desembolsados para evitar cobranças indevidas. Ele explicou que esta rotina é executada às 22h do dia 15, enquanto a rotina principal de geração de fechamentos roda às 2h do dia 16, agrupando parcelas por fundo e CNPJ e disparando um evento de "invoice created" para iniciar o processo de conciliação.
  - **Processo de Conciliação e Grupos de Acesso** Guilherme Ryu Kobori descreveu a conciliação como um processo de troca de informações com o RH, no qual as parcelas elegíveis são confirmadas para desconto. Ele explicou a existência de grupos de conciliação, que permitem agrupamentos de CNPJs configuráveis para o RH visualizar e contestar parcelas, e como o acesso é controlado para cada conciliador no sistema. As contestações, como a quebra de parcelas ou afastamento por NSS, ocorrem nesta etapa.
  - **Geração de Boletos e Boletos Consolidados** Guilherme Ryu Kobori abordou a fase de cobrança, destacando o uso do Cobana como parceiro para a geração de boletos. Ele explicou o conceito de "boletão" ou boleto consolidado, que agrupa múltiplos boletos menores (anteriormente por fundo) em um único boleto para melhorar a experiência da empresa. Ele também mencionou a flexibilidade dos grupos de boletagem, que podem ser configurados independentemente dos grupos comerciais ou de conciliação, permitindo, por exemplo, um boleto único para várias filiais.
  - **Problemas Comuns na Baixa e Soluções** Maria Eduarda Neves Correia questionou sobre o processo de baixa de boletos consolidados, e Guilherme Ryu Kobori explicou que o pagamento do boleto pai automaticamente distribui e dá baixa nos boletos filhos. Yom levantou um problema comum de parcelas já pagas aparecerem em novos fechamentos, o que impede a remoção. Guilherme Ryu Kobori sugeriu que a origem da baixa seja investigada (por exemplo, via recuperação de crédito ou atualização incorreta de parcelas) e que, se for um engano, a baixa deve ser desfeita e o fechamento regenerado. Adriano Takeshi Tanaka complementou que, nesses casos, o alinhamento com a equipe de portfólio é necessário para decidir qual pagamento estornar para liberar a parcela e permitir a baixa no fechamento.
  - **Desafios e Próximos Passos** Guilherme Ryu Kobori ressaltou que, embora o boletão seja mais robusto e menos propenso a erros, os principais problemas no fluxo geralmente estão relacionados à conciliação com CNPJs diferentes e ao entendimento de como as parcelas entram via o evento de "invoice created". Ele enfatizou a importância de investigar a origem dos pagamentos duplicados para evitar que o cliente pague duas vezes, uma vez que o processo de baixa dos fechamentos pode indicar um pagamento duplo, como via recuperação ou desconto em folha.

### Próximas etapas sugeridas

  - Maria Eduarda Neves Correia irá assistir novamente à gravação e ler os materiais de apoio para entender os pontos que ficaram confusos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=EkwXQoSdfFdWffDPOUAhDxIYOAIIigIgABgFCA&detailid=unspecifi