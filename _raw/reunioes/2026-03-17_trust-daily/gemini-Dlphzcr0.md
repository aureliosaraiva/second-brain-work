# ð Observações  

 17 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMTdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.xogxiuboyvmk) 

  

### Resumo

O planejamento das atividades futuras foi conduzido pela atualização dos cartões 'Dash' e a implementação do cliente CAF, com coordenação de férias e planejamento focado no projeto CAF Verify Docs.  
  
**Experiências e Coordenação de Férias**  
A reunião começou com discussões sobre o café de baixa qualidade do escritório e a frustração com o trânsito e a logística de eventos presenciais. O período de férias da equipe foi coordenado, com Gustavo Akira Uekita, Henrique Luiz Sousa e Erika Miwa Takahama planejando folgas entre abril e maio, deixando 3 pessoas trabalhando em abril.  
  
**Atualizações Técnicas e Feature Flags**  
Luiz Morais concluiu o cartão Dash e resolveu um problema de fixação de valores de métricas, enquanto Gustavo Akira Uekita implementou o cliente CAF e corrigiu chamadas desatualizadas no Microsoft Tool Kit. Thiago Lobo Da Silva corrigiu o uso duplicado de 'fallou' no Copilot, e a equipe decidiu adicionar o Flagsmith para deploy mais seguro e prever a refatoração do design.  
  
**Foco no Projeto CAF Verify Docs**  
O foco das próximas atividades é o projeto CAF Verify Docs, que envolverá um segundo fornecedor de documentoscopia e a implementação da validação de renda e endereço usando a mesma SDK. Foi agendada uma reunião de UX com Erika Miwa Takahama para revisar as telas atuais e as possibilidades da SDK da Certa, e a equipe decidiu manter um feature switch simples para o orquestrador, ativado por produto.

### Detalhes

  - **Discussão sobre Café e Bem-Estar**: Os participantes iniciaram a reunião com uma conversa informal sobre café, com Gustavo Akira Uekita expressando uma preferência forte, enquanto Thiago Lobo Da Silva e Erika Miwa Takahama demonstraram menor apreço pelo café comum de escritório ([00:00:00](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.r87jzl1btru)). Erika Miwa Takahama descreveu o café do escritório como "horroroso" e comparável a "água", e Luiz Morais e Gustavo Akira Uekita concordaram que a qualidade era ruim, com Luiz Morais mencionando sentir o gosto de queimado ([00:01:01](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.wfx5ad1tfrl5)).
  - **Percepção da Passagem do Tempo e Viagens Presenciais**: A discussão mudou para a sensação de que o tempo passa rapidamente, o que Luiz Morais atribuiu à crescente ocupação devido à automação ([00:01:01](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.wfx5ad1tfrl5)). Erika Miwa Takahama expressou frustração com a frequência dos eventos presenciais (in-person), enquanto Gustavo Akira Uekita comentou que a equipe de trust passa muito tempo separada, tornando os encontros importantes ([00:02:11](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.ltrg6499hkfa)).
  - **Experiência em Eventos Presenciais e Férias**: Thiago Lobo Da Silva comentou que estar em casa o tempo todo também é estranho, mas Erika Miwa Takahama descreveu o último evento presencial como "terrível" devido ao trânsito, ao metrô e à chuva ([00:03:25](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.x38xyslohvt9)). As datas de férias foram coordenadas, com Gustavo Akira Uekita planejando férias de 6 a 24 de abril, e Henrique Luiz Sousa tendo semanas de folga em abril (13 a 17) e maio (4 a 8) ([00:04:17](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.dbgxzvxqtm3w)). Erika Miwa Takahama, por sua vez, anunciou que tiraria férias também, e Guilherme Malinski notou que isso deixaria apenas ele, Luiz Morais e Thiago Lobo Da Silva trabalhando em abril ([00:05:05](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.2r49k1ke30n5)).
  - **Atualizações do Luiz Morais sobre Tarefas e Código**: Luiz Morais forneceu uma atualização sobre suas tarefas, indicando que o card "Dash" foi concluído, mas o dashboard está em "stage validation" e à espera da métrica subir para produção para testes finais. Eles também identificaram um problema onde os valores de "processado, rate, error rate" estavam fixando neles mesmos, o que levou à abertura de um novo card para resolver a questão, e o PR relacionado ainda está em rascunho (draft) à espera de outro PR ([00:05:57](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.1biano8tf2q1)).
  - **Atualizações do Gustavo Akira Uekita sobre Implementações e Documentação**: Gustavo Akira Uekita relatou ter implementado o cliente CAF para criação e consulta de transações, o que já está em produção, e também adicionou o parâmetro \`geturl\` na busca de documentos. Ele também finalizou a atualização do Microsoft Tool Kit, corrigindo chamadas desatualizadas para a Trust, incluindo um erro de URL no \`get biometric analysis by id\`, e atualizou chamou para biometria e Link ([00:08:50](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.q94zb0y520yq)). Além disso, eles modificaram o \`error handler\` para processar corretamente os diferentes tipos de erros de transação e autenticação ([00:10:02](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.kumefjn8q9y5)).
  - **Atualizações do Thiago Lobo Da Silva e Discussão sobre Flagsmith**: Thiago Lobo Da Silva relatou ter implementado correções no Copilot, principalmente o uso duplicado de "fallou," e deixou a tarefa em "stage validation" para monitorar as métricas. Ele também mencionou a necessidade de criar a tarefa para a refatoração do design discutida anteriormente, e Gustavo Akira Uekita lembrou da importância de adicionar o Flagsmith (feature flag) para garantir um deploy mais previsível e seguro em produção, embora isso não bloqueie o código em si ([00:11:23](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.b7czbm0ky0p)). Luiz Morais confirmou que adicionou uma medida de segurança para o fluxo, garantindo que ele só seja acionado por meio do fluxo "trust peror data prepeste" ([00:12:41](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.ips8ysb40vyg)).
  - **Próximas Atividades: Projeto CAF e Verify Docs**: Henrique Luiz Sousa delineou as próximas atividades após o fechamento do orquestrador, focando no projeto CAF (Verify Docs), que tem duas frentes principais: o segundo fornecedor de documentoscopia e a implementação do Verify Docs para validação de renda e endereço. A recomendação é usar a mesma SDK e o processo de contratação será iniciado na próxima semana com o Vitinho, e como a SDK é a mesma, a implementação do Verify Docs será aproveitada para os dois produtos ([00:13:55](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.b60gqex3694q)).
  - **Planejamento para o Back-end e Experiência do Usuário (UX)**: A equipe planejará a parte de back-end e integração com o fornecedor, e uma reunião foi agendada com a Erika Miwa Takahama para discutir a experiência do usuário (UX). O objetivo da reunião é revisar as telas atuais e as possibilidades da SDK da Certa para aprimorar a ingestão de documentos em documentoscopia e desenvolver os componentes de validação de renda e endereço ([00:15:43](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.6ja1crt6xhl1)).
  - **Validação do Orquestrador e Cobertura de Casos de Borda**: Henrique Luiz Sousa questionou sobre a validação das alterações do orquestrador, e Luiz Morais explicou que criaram um conjunto de testes em stage que já reflete no dashboard. A equipe concordou que é necessário criar um card para validação da solução integrada e garantir a cobertura de casos de borda, forçando falhas nos fornecedores para observar o comportamento do orquestrador ([00:17:02](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.v6rbgfgsjvb)).
  - **Controle de Feature Switch e Configurações por Fluxo**: Discutiu-se se o controle da feature switch no orquestrador deve ser feito por fluxo, mas Luiz Morais e Gustavo Akira Uekita concluíram que as configurações por fluxo existentes (priorização de provedores) já tratam a ativação, o que evitaria a duplicação do controle ([00:18:24](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.lopr5rg06sfv)). Eles decidiram manter uma feature switch simples de liga e desliga para o orquestrador, permitindo a ativação por produto para testes em produção, começando pelo fluxo "Auto" ([00:19:52](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.o9djj58s7lsh)).
  - **Testes em Stage versus Produção para Fallback de Provedor**: Gustavo Akira Uekita observou que o fallback de provedor (único) ainda não está ativo em produção, pois não estão usando a solução nessas rotas ainda, tornando o teste mais complexo ([00:19:52](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.o9djj58s7lsh)). No entanto, a equipe concordou que os testes em stage são mais fáceis e menos arriscados, pois é possível forçar erros nos fornecedores nesse ambiente ([00:21:58](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.jl9bpstqvp50)).
  - **Revisão Final do Microsoft Tool Kit e Documentação de Fluxos Antigos**: Gustavo Akira Uekita mencionou a necessidade de adicionar uma tarefa para verificar se é preciso incluir outros fluxos da Trust no Microsoft Tool Kit, além dos já presentes (biometria, documentoscopia) ([00:21:58](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.jl9bpstqvp50)). Luiz Morais sugeriu que seria valioso obter ou criar documentação sobre fluxos mais antigos como Background Check e KYC (Know Your Customer) para que a equipe compreenda melhor esses processos ([00:21:58](https://docs.google.com/document/d/1ozrXz7iaBUC5UgvgJFmE4WOjQwjS0p8kfcjDlphzcr0/edit?ouid=108913238464406425154#heading=h.jl9bpstqvp50)).

### Próximas etapas sugeridas

  - Luiz Morais criará um card para resolver o problema do erro rate fixando nele, que está em andamento, e para pegar o novo PR.
  - Luiz Morais criará um card para fazer a validação da solução integrada do orquestrador, cobrindo casos de borda e forçando falhas nos fornecedores em stage.
  - Gustavo Akira Uekita adicionará uma tarefa no Trust para fazer a última verificação sobre a adição de outros fluxos de Trust no Microsoft Tool Kit.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iyu32aRf9z_4xhH4fpQWDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 17 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia, Thaago.  
**Thiago Lobo Da Silva:** Bom dia. Tudo bem?  
**Gustavo Akira Uekita:** Tudo e  
**Thiago Lobo Da Silva:** Tudo  
**Gustavo Akira Uekita:** você  
**Thiago Lobo Da Silva:** bem?  
**Gustavo Akira Uekita:** café.  
**Thiago Lobo Da Silva:** Cafezinho é bom, né?  
**Gustavo Akira Uekita:** Adoro café, cara.  
**Thiago Lobo Da Silva:** Putz, eu vou te falar que eu não gosto tanto ainda.  
**Erika Miwa Takahama:** Ok.  
**Thiago Lobo Da Silva:** Bom  
**Gustavo Akira Uekita:** É mal,  
**Erika Miwa Takahama:** Você  
**Gustavo Akira Uekita:** cara.  
**Thiago Lobo Da Silva:** dia.  
**Gustavo Akira Uekita:** Tem gente que gosta, tem gente que não gosta. É uma questão de gosto.  
**Erika Miwa Takahama:** não gosta de quê?  
**Thiago Lobo Da Silva:** Eu não gosto de, eu não gosto muito de  
**Erika Miwa Takahama:** Ah, tá.  
**Thiago Lobo Da Silva:** café.  
**Gustavo Akira Uekita:** Oi,  
**Erika Miwa Takahama:** Nem daqueles mais especiais, os chics.  
**Thiago Lobo Da Silva:** Ah, esse até vai, é menos amargo,  
**Erika Miwa Takahama:** Eu  
**Thiago Lobo Da Silva:** né? Ne.  
**Erika Miwa Takahama:** acho se eu comparar com do de do escritório  
**Thiago Lobo Da Silva:** Ja.  
**Gustavo Akira Uekita:** café bom.  
**Erika Miwa Takahama:** aí escritório é  
   
 

### 00:01:01

   
**Gustavo Akira Uekita:** É, não, ali também, né?  
**Erika Miwa Takahama:** horroroso.  
**Gustavo Akira Uekita:** Ali também é urso, né, pessoal?  
**Erika Miwa Takahama:** Você sente o gosto do queimado assim.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Você você sente na sua alma assim rasgando assim,  
**Erika Miwa Takahama:** Yeah.  
**Gustavo Akira Uekita:** ó,  
**Erika Miwa Takahama:** eh h alguns anos de vida saindo de você.  
**Gustavo Akira Uekita:** só para acordar. Você você pergunta assim, caraca, mas o que que será que fizeram com esse café?  
**Erika Miwa Takahama:** questionar toda a vida também assim O meu é  
**Thiago Lobo Da Silva:** Man  
**Erika Miwa Takahama:** água.  
**Gustavo Akira Uekita:** Nossa.  
**Thiago Lobo Da Silva:** Cha fé,  
**Gustavo Akira Uekita:** Justo é mais  
**Erika Miwa Takahama:** Chaferinda não tá no chafer.  
**Gustavo Akira Uekita:** justo.  
**Thiago Lobo Da Silva:** Ah.  
**Erika Miwa Takahama:** Eu  
**Gustavo Akira Uekita:** Nossa Senhora. Já chegamos na metade de março já. Caraca, como passa  
**Thiago Lobo Da Silva:** Pois é.  
**Luiz Morais:** Cada dia mais essa sensação,  
**Erika Miwa Takahama:** já tô  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** rápido,  
**Erika Miwa Takahama:** triste.  
**Luiz Morais:** Acho que a gente faz mais coisas agora, quanto mais automatiza o mundo, mais a gente fica ocupado.  
   
 

### 00:02:11

   
**Erika Miwa Takahama:** Pois  
**Luiz Morais:** Aí essa percepção de que o tempo passa mais rápido,  
**Erika Miwa Takahama:** é,  
**Luiz Morais:** acho que é porque a gente não tem tempo de fazer tudo que quer, né?  
**Thiago Lobo Da Silva:** É verdade.  
**Luiz Morais:** Aí cada vez mais isso aumenta.  
**Gustavo Akira Uekita:** cara.  
**Erika Miwa Takahama:** eu já tô triste que tem em person de novo daqui a pouco. Falei para, eu acabei de voltar de person que eu de novo.  
**Gustavo Akira Uekita:** Ah, eu sempre tô também, então, tipo,  
**Erika Miwa Takahama:** Não sei como você tem pique para ir por vontade própria.  
**Gustavo Akira Uekita:** ah, a gente passa muito tempo, tipo, se for ver a equipe, né, de trusth, a gente passa muito tempo fora, tipo, Eu eu nunca vi o Luiz, por exemplo.  
**Luiz Morais:** Pois é, tem queitar um dia para ir para conhecer  
**Gustavo Akira Uekita:** É, para em maio,  
**Luiz Morais:** pessoal.  
**Gustavo Akira Uekita:** gente. pessoal de acho que o pessoal lá de Deo. M.  
**Thiago Lobo Da Silva:** É, eu eu queria ter ido nesse último aí, mas Cara, porque se ficar em casa todo o tempo também, né? Porque aí acaba que vai todo mês, né?  
   
 

### 00:03:25

   
**Thiago Lobo Da Silva:** A gente, pô, fica meses em casa aí desde o de quando era obrigatório para todo mundo. Aí você é estranho,  
**Erika Miwa Takahama:** Estranho também, né?  
**Thiago Lobo Da Silva:** mas aí eu eu olhei o trânsito aqui, cara, e aquele e aquela garoa, eu falei, mano,  
**Erika Miwa Takahama:** Ah, nossa, esse person foi ainda bem que não foi,  
**Thiago Lobo Da Silva:** M.  
**Erika Miwa Takahama:** porque foi terrível assim,  
**Gustavo Akira Uekita:** Nossa\!  
**Erika Miwa Takahama:** tava, nossa, trânsito, metrô tava horroroso, almoçar na chuva, nossa, não dava nem vontade de sair.  
**Gustavo Akira Uekita:** Mostar na chuva. R hour na chuva. Tudo na chuva.  
**Erika Miwa Takahama:** Nossa,  
**Gustavo Akira Uekita:** Nossa  
**Erika Miwa Takahama:** vontade.  
**Gustavo Akira Uekita:** sen  
**Erika Miwa Takahama:** É melhor ter pulado. Gostaria de ter pulado isso aqui, mas poxa,  
**Gustavo Akira Uekita:** próxim o próximo eu não vouar votar de  
**Erika Miwa Takahama:** você vai tá de férias, poxa,  
**Gustavo Akira Uekita:** férias.  
**Erika Miwa Takahama:** aí f\*\*\*, né? Não tá combinando as agendas.  
**Thiago Lobo Da Silva:** Só para essa semana compartilha aqui.  
   
 

### 00:04:17

   
**Erika Miwa Takahama:** E aí é isso.  
**Gustavo Akira Uekita:** Mas Rodolfo vai estar no próximo.  
**Henrique Luiz Sousa:** E aí, gente,  
**Erika Miwa Takahama:** No outro a gente vai.  
**Henrique Luiz Sousa:** bom dia.  
**Thiago Lobo Da Silva:** Não é legal.  
**Henrique Luiz Sousa:** Tava sujo,  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** Henrique é  
**Henrique Luiz Sousa:** hein?  
**Thiago Lobo Da Silva:** Quando que é suas férias?  
**Gustavo Akira Uekita:** minhas férias são do dia 6 até o dia 24.  
**Thiago Lobo Da Silva:** K.  
**Henrique Luiz Sousa:** Quem que aprovou isso aqui?  
**Gustavo Akira Uekita:** Você é amigo tá provado desde desde fevereiro, eu  
**Henrique Luiz Sousa:** Vou mandar uma mensagem pro RH aqui.  
**Gustavo Akira Uekita:** acho.  
**Henrique Luiz Sousa:** Pera aí que eu vou já te falo. Nada. Brincadeira.  
**Luiz Morais:** É quando v aqui, né?  
**Gustavo Akira Uekita:** 6 a 24.  
**Luiz Morais:** que eu tenho de de qual mesmo?  
**Gustavo Akira Uekita:** Ah, se vocês quiserem, eu marquei lá no meu calendário 6 a 24 de  
**Thiago Lobo Da Silva:** Boa.  
**Luiz Morais:** Eu não escutei pro cara.  
**Gustavo Akira Uekita:** abril,  
**Luiz Morais:** Ah, tá  
**Gustavo Akira Uekita:** tá marcado lá no meu calendário.  
   
 

### 00:05:05

   
**Gustavo Akira Uekita:** Se vocês também tiverem dúvida,  
**Luiz Morais:** sim.  
**Gustavo Akira Uekita:** eu marco no, eu sempre marco no calendário quando eu botar fora.  
**Henrique Luiz Sousa:** Seis. Ah, abriu, né?  
**Gustavo Akira Uekita:** Abriu,  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** É iss que vem  
**Gustavo Akira Uekita:** abriu, abriu.  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** se a  
**Henrique Luiz Sousa:** é. Eu eu olhei rapidamente aqui em março,  
**Gustavo Akira Uekita:** segunda,  
**Henrique Luiz Sousa:** falei: "Ué, seis é sexta-feira, não pode não." Mas beleza.  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** realmente.  
**Henrique Luiz Sousa:** É, eu vou ter uma semaninha de férias também em abril e uma semana em maio. Aí eu marquei a minha em abril vai ser na do  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** dia do dia 13 a 17 e em maio vai ser do dia 4 a 8.  
**Erika Miwa Takahama:** Eu vou também tirar férias. Pronto, acabou. Equipe inteira tira férias.  
**Henrique Luiz Sousa:** Beleza, hein?  
**Guilherme Malinski:** Vai ficar só eu, Luís e o Thaago aí. Então nós em abril aí.  
   
 

### 00:05:57

   
**Erika Miwa Takahama:** Eu  
**Gustavo Akira Uekita:** A abril, abril vai ser assim, então, gente.  
**Luiz Morais:** vai fechar.  
**Gustavo Akira Uekita:** Metade da metade foi embora. Sobrou metade.  
**Erika Miwa Takahama:** eu topo uma férias coletivas assim,  
**Luiz Morais:** Eu  
**Erika Miwa Takahama:** eu gosto. Так.  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** Justo.  
**Henrique Luiz Sousa:** eu gosto também, mas tem que ser fora do meu das minhas férias  
**Gustavo Akira Uekita:** Eu gosto  
**Henrique Luiz Sousa:** oficiais.  
**Gustavo Akira Uekita:** também.  
**Thiago Lobo Da Silva:** É verdade. Não fechou pra gente começar aqui já começando pelo Luiz.  
**Luiz Morais:** morri Code review. Essa em blocked métricas. Eh, essa do dash eu já terminei, eu deixei em blocked porque eh tem um está em stage validation e tô esperando essa meta que subir pra produção.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** Aí eu testo o dash em produção também. E aí eu fecho o durante os testes do dashboard. Ah, eu observei que o processado, aquelas aqueles valorezinhos processado, rate, errou rate, ele só tava fixando em mim. Tava mandando vários posts emis, que é onde provoca o evento que começa o não saí de um.  
   
 

### 00:07:26

   
**Luiz Morais:** Aí abrir esse card em progress para resolver isso daí e até a próxima dele eu vou dar esse card aí pegar  
**Thiago Lobo Da Silva:** Show  
**Gustavo Akira Uekita:** Luiz,  
**Thiago Lobo Da Silva:** Oh.  
**Gustavo Akira Uekita:** uma perguntinha só para eu não me perder nos PR, é o um ou dois o seu PR que é para revisar que tá em codill,  
**Luiz Morais:** Ele tá em co de review,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** mas na verdade eu deixei ainda com status de draft porque tô esperando aquele outro PR lá do  
**Gustavo Akira Uekita:** tá?  
**Luiz Morais:** do já tá já o ideal é que seja  
**Gustavo Akira Uekita:** Ah, ah, beleza.  
**Luiz Morais:** feito depois Isso para tá retravado,  
**Gustavo Akira Uekita:** Ah, beleza.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** É, é só para eu não me perder e ver o PR errado.  
**Luiz Morais:** Isso não, mas tá tá em draft. Não caiu ainda no na revisão lá ainda  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** no  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Fechou.  
**Gustavo Akira Uekita:** Eh, beleza, pessoal.  
**Luiz Morais:** tem os dois lá em buraco só esperando aí.  
**Gustavo Akira Uekita:** Eh, das de Dun eu fiz eh, Thago, você consegue falar um quick filter nos recentemente quick filters recent updated?  
   
 

### 00:08:50

   
**Gustavo Akira Uekita:** Não me ajudou. É, ajudou bastante, na verdade. Eh, eu implementei o o client CAF para criação da transação ontem, foi paraa PR Produção já. H, implementar também para consulta da transação. Uma foi paraa criação, outra foi paraa consulta. Já tá pronto, já tá em produção também. Ah, eu adicionei o parâmetro da geturl na busca do documento para, ou seja, tr pegar os documentos junto com a base URL em nas chamadas para document. Tá pronto também. Eh, da parte de revisar e atualizar documentações também coloquei em Done, mas se vocês quiserem revisar ainda, etc, podem revisar. Eu vou passar o link lá no grupo pra gente, se vocês quiserem dar uma revisada mais também. Eh, desce um pouquinho, Thaago, só para ver se não faltou nenhum card. Ah, e eu também já terminei a atualização do Microsoft Tool Kit com as chamadas, eh, com as novas chamadas de Trust. Só faltava atualizar os produtos que Trush tem lá dentro, tipo do Microsoft Stit. Atualizei também as chamadas para Trust em relação a notificações, ou seja, a biometria e a Link.  
   
 

### 00:10:02

   
**Gustavo Akira Uekita:** H, também corrigia algumas coisas que estavam erradas, como por exemplo, tinha um link o get biometric analis by id, ou seja, o get de biometria por ID tava errado. A gente tava com um uma URL lá, biometric análise/docment injections. Isso era um erro que tava dentro do Microservice to Kit. Graças a Deus, a gente não teve nenhum impacto com esse com isso, mas aparentemente nossos consumidores não estão usando Microsoft Kitch Openas não estão atualizando. Eh, isso é preocupante também por causa que a gente precisa que eles atualizem para eles terem as novas chamadas, os novos produtos de forma mais fácil. E também eu criei e terminei uma atividade do de modificar o café handler para fazer a os erros de transactions, por causa que temos os eh eu modifiquei o error hander para fazer com que ele entendesse o tipo de erro de transaction e o tipo de erro de de autenticação, porque são dois tipos de erros diferentes com estruturas diferentes. Foi isso que eu fiz ontem pra don. Eu tô agora hoje de manhã, tô fazendo a parte do document, que é o que a gente chama de provedor em documentoscopia manager. da minha parte.  
**Thiago Lobo Da Silva:** Show.  
   
 

### 00:11:23

   
**Thiago Lobo Da Silva:** Hã, a minha só tem esse card aqui. Ontem eu implementei algumas correções ali do copilot e principalmente o uso duplicado do fallou. Ah, e deixei hoje em stage de manhã. Tô acompanhando as métricas aqui. E como pendente ainda vou criar a tarefa da nossa discussão lá de refaturação, né, do design melhor que a gente comentou. H, e aí vou implementar esse cara em abrir em uma outra branch, mas aí acho que daqui a pouco já consigo atualizar o PR e pedir o review de vocês novamente, tá? Aparentemente sem nenhum problema nos testes que eu realizei aqui e também em stage. Aí eu acabei de atualizar com a master também que faltava isso. E é isso aqui, né?  
**Gustavo Akira Uekita:** Ah, é só para falar que eu coloquei um comentário ali,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** só para lembrar da gente colocar o flexif para a gente não ter um a gente tem uma  
**Thiago Lobo Da Silva:** Flag smith. É.  
**Gustavo Akira Uekita:** previsibilidade maior no nosso rollout e também tem uma segurança maior, mas não é nada com o código em si, é só para colocar o flexipa ter esse essa possibilidade em produção de um  
   
 

### 00:12:41

   
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** deploy mais seguro, mas em relação a código tá tudo certo.  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** Так.  
**Thiago Lobo Da Silva:** Perfeito.  
**Luiz Morais:** Eu até respondi lá que acho que não deve ter chegado agorinha. Eh, a gente tinha um PS deles, foi antes, foi antes de ontem de criar, a gente começou sobre criar um card para isso daí. Vou ver se tiver uma card criada.  
**Thiago Lobo Da Silva:** О.  
**Henrique Luiz Sousa:** Eu ia comentar isso para abrir um card para pro Flagsmith para adicionar aí. Não não bloqueia essa essa PR.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Já chegou.  
**Gustavo Akira Uekita:** é só tomar cuidado para não ter, para não subir pra produção. Então, a parte que substituir mesmo a parte de capture providers lá em biometria, tá? Por causa que senão aí vai só usar o e não vai ter o Flex MIF para fazer esse gerenciamento.  
**Luiz Morais:** Isso, isso. Mas eu coloquei outra outra outra medida de segurança que a gente configurou aquele dia e tava atuando com Thago. Aí você tava em persa, a gente configurou para ele não eh ser acionado por nenhum fluxo, só no nosso fluxo trust peror data prepeste.  
   
 

### 00:13:55

   
**Luiz Morais:** Então ele não ele ainda que o Flagmith libere, ele não vai executar.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** É isso. Mais algum pós  
**Henrique Luiz Sousa:** É,  
**Thiago Lobo Da Silva:** dele?  
**Henrique Luiz Sousa:** eu tenho. Eh, primeiro eh pensando ali nas nossas próximas atividades, né? Eh, a gente tá fechando agora essa questão do orquestrador e aí o próximo item que entra é a aquele projeto da CAF, né, do Verify Docs. Então nós temos, na verdade, duas grandes frentes aí, né, que é a o segundo fornecedor de documentoscopia e a implementação do verify, né, pensando na construção ali dos eh dos componentes de validação de renda e de endereço. Ã, então eh a documentoscopia ela ainda não tá fechada, né? A nossa recomendação vai ser utilizar a certa ah de fraude também vai ser, então não vai ser tão demorado o processo, mas o Vitinho vai fazer, vai dar andamento nisso na a partir da semana que vem, quando ele volta de férias para fazer o processo de contratação e tudo mais. Então, eh, assim que a gente definir junto com eles que é esse o fornecedor mesmo, a gente volta a falar de documentoscopia. Mas como a SDK é a mesma, o que a gente vai começar a fazer agora do verify docs, eh, de implementação vai ser aproveitado pros dois pros dois produtos que a gente tá tá integrando.  
   
 

### 00:15:43

   
**Henrique Luiz Sousa:** Ã, e aí a gente começa a olhar pra parte de back end, né, de integração com o fornecedor, de ajustes. E a gente tem um papo amanhã que o Gui marcou para passar um pouco.  
**Luiz Morais:** Hoje, acho que é hoje, né?  
**Henrique Luiz Sousa:** Foi,  
**Luiz Morais:** Acho que é hoje, né?  
**Henrique Luiz Sousa:** foi hoje,  
**Luiz Morais:** Ah, não.  
**Henrique Luiz Sousa:** é amanhã, né? Me assustou. Eh, então a gente tem esse papo amanhã que é pra gente começar a conversar sobre a experiência em si. E aí a ideia é a gente passar com a Érica as telas que nós temos hoje, mostrar o que que é possível fazer com a com a SDK da lá da da Certa, né, pra gente começar a desenhar essa experiência como um todo. E aí dá pra gente olhar tanto pra melhoria na ingestão de documentos em documentoscopia, quanto pro componente, pros dois componentes em si que a gente vai fazer como próximos passos, né, que é o de validação de renda e de endereço também. E boa, esse é um o primeiro ponto. Eh, outro ponto, eu ia eh ia falar aqui, ia perguntar mais pro Luís, mas se alguém tiver informações também fiquem à vontade.  
   
 

### 00:17:02

   
**Henrique Luiz Sousa:** É, como que a gente vai, a gente tá pretendendo validar essas alterações do orquestrador para garantir que tá tudo certo.  
**Luiz Morais:** Tá? Eh, aqui eu criei um su de teste stage aqui e a gente até vê ele batendo no dashboard, que é uma coisa que já ajuda bastante a validar. Eh, em produção a gente não pode eh provocar isso, né? Eh, mas eu posso criar um card aqui pra gente fazer algum tipo de teste, seja mínimo produção, usar esses esses frutos que a gente tem de transperior data prév, criar algumas biometrias e aí ele vai bater no end point de análise. Batendo no end point de análise, ele vai gerar o evento que vai processar todo o fluxo e a gente vê isso no dashboard de produção também.  
**Henrique Luiz Sousa:** Boa. Tá bom. Eh,  
**Gustavo Akira Uekita:** Ah.  
**Henrique Luiz Sousa:** acho que vale abre um card pra gente fazer a validação da solução integrada, né, em fazer a validação em stage.  
**Luiz Morais:** Про  
**Henrique Luiz Sousa:** E acho que a gente precisa tentar ao máximo garantir que vá e que a gente consegue cobrir casos de borda também, né? Então vamos ver se a gente consegue forçar de alguma forma falhas no nos fornecedores, a gente observar o comportamento, né, do orquestrador que ele tá lidando com isso, que ele traz de volta o fornecedor depois e tentar cobrir  
   
 

### 00:18:24

   
**Luiz Morais:** Вот.  
**Henrique Luiz Sousa:** ao máximo antes da gente pensar em subir pr pra Prod, que isso aí é crítico. E é e aí e aí falando na feature suit, a gente consegue ter uma feature suitch relacionada ali por, sei lá, por fluxo ou não? Vai ter que ser para todo para toda a  
**Luiz Morais:** a gente consegue,  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** só que eh a gente já tem um controle por fluxos nas  
**Henrique Luiz Sousa:** biometria.  
**Luiz Morais:** configes e aí é uma decisão que a gente precisa tomar se a gente vai controlar a feature por fluxo também ou só um liga que desliga no orquestrador e a gente controlar o o comportamento dele pela config.  
**Gustavo Akira Uekita:** Epico.  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** que a gente controlar no no na feature também em tese, a gente vai estar duplicando todo esse controle, entendeu? Lembra daquelas configezinhas que cada fluxo decidiria quais são os provares prioritários? Se o fluxo não tiver aquela config, o fluxo não vai ter fallback. E aí, se não tendo Fback,  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** ele ignora fluxo.  
**Henrique Luiz Sousa:** é, mas é que eu queria fazer um eh eu queria não, né? Eu pensei agora aqui enquanto a gente tava conversando de, por exemplo, falar: "Ah, para alto eu ativei o orquestrador, mas pros outros tá tudo normal".  
   
 

### 00:19:52

   
**Luiz Morais:** Isso já faz naquela config.  
**Gustavo Akira Uekita:** É,  
**Henrique Luiz Sousa:** Mas tal  
**Luiz Morais:** É só ir batendo aquele point lá.  
**Gustavo Akira Uekita:** é, teoricamente já acontece por causa que do jeito que foi implementado o,  
**Henrique Luiz Sousa:** abre, já acontece.  
**Gustavo Akira Uekita:** se não tiver a configuração tecnicamente ele ignora, né?  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** Se não tiver a configuração de  
**Henrique Luiz Sousa:** beleza, boa,  
**Gustavo Akira Uekita:** fallback.  
**Henrique Luiz Sousa:** boa. Não, beleza. Era, a minha preocupação era mais a gente ter essa essa garantia aí. Então, a gente pode ter a feature só de liga e desliga para para ela mesmo e a gente consegue ir ativando por produto ali para testar,  
**Gustavo Akira Uekita:** Ah.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** Aí eh aí quando a gente for rodar em produção, a gente começa por alto, que auto tem como recuperar o o leado tenha algum  
**Luiz Morais:** Confia  
**Henrique Luiz Sousa:** problema, né? Benefícios,  
**Gustavo Akira Uekita:** É bem difícil,  
**Henrique Luiz Sousa:** o lead morre.  
**Gustavo Akira Uekita:** bem difícil é um pouquinho mais complicado.  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Mas em relação ao provider fall, por enquanto não existe muito um fallback em si, né?  
   
 

### 00:20:47

   
**Gustavo Akira Uekita:** Por causa que a único ainda não tá em ainda não, a gente não tá usando a único produção, tá?  
**Luiz Morais:** mais teste, seria Teste a gente habilitar o único no transfer o data prévio e a gente mesmo executar o único e  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** fazer um fallo  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** É porque se porque se for pensar,  
**Luiz Morais:** proasa  
**Gustavo Akira Uekita:** a gente ainda não usa o único em pródio. Então, tipo, eh, não assim nas buus, né?  
**Luiz Morais:** só  
**Gustavo Akira Uekita:** a gente testa em produção assim, mas eh a gente não tem nenhum tipo de a gente não deton para nenhum fluxo ainda único. Ah.  
**Henrique Luiz Sousa:** não é aí. E a gente só vai conseguir testar isso, fazer rollout disso quando a gente tiver já, né, o o contrato assinado a único já rodando em produção, aí que a gente vai poder subir, né? Mas para garantir a a feature, acho que são importantes esses pontos.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** A gente pode rodar alguma rodadinha, seja com K aqui, mandar um monte de requisições em produção no nosso fluxo de teste. Aí, eu vou botar um pouquinho.  
**Gustavo Akira Uekita:** É, é,  
   
 

### 00:21:58

   
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** a gente pode testar isso em stage também.  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** stage é bem mais fácil de testar por causa que a gente pode forçar os erros do fornecedor. Então a gente tem um monte de erro de forçar erro no fornecedor em stage, na verdade. Então fica bem fácil de a gente testar os fluxos. Eh,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** então acredito que os testes em stage peregando todos os casos de bord e menos arriscado.  
**Thiago Lobo Da Silva:** Boa.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Ah, eu só vou adicionar uma tarefa pessoal lá no trust que é para para fazer a última verificação  
**Thiago Lobo Da Silva:** No.  
**Gustavo Akira Uekita:** se a gente tem que adicionar outros outros fluxos de trash dentro da do Microsoft Tool Kit. Eu acho que não, porque já tem os principais, né? Biometria, documroscopia, document também já tá em no Microservice to Kit. Tá até atualizado, na verdade, por causa que outros times atualizaram as chamados para docum. Eh, mas alguém tem algum fluxo que acha que é bom  
**Henrique Luiz Sousa:** Да. Yeah.  
**Gustavo Akira Uekita:** utilizar?  
**Luiz Morais:** Não, número nenhum de cabeça.  
**Gustavo Akira Uekita:** é que os outros fluxos já são mais antigos, né? tipo background check ou propriamente com YC, até mesmo fraude atent também é mais antigo.  
**Luiz Morais:** Acho que a gente a gente aproveitando para isso bem rápido que acho que seria interessante se a gente conseguisse alguma documentação, caso exista, será e caso não exista, até pra gente ter mais essa noção desse fluxo, porque assim, eu admito que tem alguns desses fluxos que eu não conheço. A gente puder tirar um tempo depois para fazer alguma coisa na nessas documentações. Seria bacana.  
**Gustavo Akira Uekita:** Hum. Mais algum pit  
**Thiago Lobo Da Silva:** Acho que do meu lado é isso.  
**Henrique Luiz Sousa:** Boa. Fechamos então. Valeu pessoal. Bom dia a todos.  
**Gustavo Akira Uekita:** Ja.  
   
 

### A transcrição foi encerrada após 00:25:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr