# **ð Observações**  

 out. 1, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [Marcela Esteves Brito](mailto:marcela.brito@creditas.com) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Victor Barros Maciel~~](mailto:victor.maciel@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Dalton Concencio~~](mailto:dalton.concencio@creditas.com) [~~Thais Matos~~](mailto:thais.matos@creditas.com.br)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjEwMDFUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Atualizações operacionais via alinhamentos estratégicos e resoluções técnicas  
  
**Operação de Top-up**  
Liberação do top-up para 1 por cento dos casos sem CCB mãe com tratamento manual. Validações de renda e ajustes dependem de entregas futuras.  
  
**Calculadora de Preços**  
Impedimento técnico na simulação de limites pela mesa de crédito. Decisão sobre o impasse será tratada em reunião separada.  
  
**Experiência de Quitação**  
Implementação de tarefa comercial prévia para alinhar valores. Teste prático validará a execução automática pelo sistema.

  
  

### **Decisões**

## **Alinhada**

  - **Condicionamento de escala do Topup** A escalabilidade do produto Topup fica condicionada à entrega das validações de renda, tratamento de greyzone e tratamento de DUT.
  - **Antecipação de contato comercial pré-assinatura** Ficou definido o direcionamento da tarefa para o time comercial atuar antes da assinatura do contrato nos casos com IQ para alinhamento prévio de valores.

  
  

### **Próximas etapas**

  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Habilitar flag APQ: Habilitar a flag na APQ para os casos sem CCB mãe. Garantir que a configuração esteja correta para o fluxo de operação.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Validar leads Top: Realizar double check das validações de leads anteriores para casos de Top. Verificar se as validações foram concluídas para evitar tratamento manual pela formalização.
  - \[Tatiana Nogueira\] Liberar planilha acesso: Liberar o acesso de Valéria à planilha de acompanhamento. Permitir que os casos sejam carregados diretamente no arquivo compartilhado.
  - \[Tatiana Nogueira\] Agendar reunião precificação: Agendar uma reunião com os times de Pricing e Crédito para discutir a calculadora de limites. Encontrar um momento para viabilizar as análises manuais e resolver o problema de precificação.
  - \[O grupo\] Monitorar eventos Segment: Monitorar o impacto da mudança no Segment sobre os eventos do Mixpanel. Acionar as áreas de Aquisição e outras responsáveis caso ocorram erros de formatação.

  
  

### **Detalhes**

  - **Atualizações sobre a Operação de Top-up (TOP)**: Tatiana Nogueira abriu a pauta informando que o time conseguiu alinhar os pontos que faltavam para subir a operação de top-up (TOP), destacando a importância de não perder originação. Estão em desenvolvimento o fluxo de tratamento de \*grey zone\* em crédito, a validação de renda — onde Fernando Guimaraes De Andrade Ferreira Dos Santos priorizou a política de isenção de renda, determinando que casos não isentos passarão por autoserviço para o cliente comprovar renda —, e ajustes no fluxo de DUT para atualizar dados de clientes. Como os ajustes ainda estão sem data exata, com previsão para a próxima semana, a estratégia adotada no momento é liberar o top-up para 1% dos casos sem CCB (Cédula de Crédito Bancário) mãe, com tratamento 100% manual e direcionado para formalização, cuja orquestração será feita por Felipe Lopes Cuore com os times de crédito comercial. Para os casos com CCB mãe, o fluxo foi ligado para 100% da base devido ao seu pequeno volume, uma vez que em uma semana de teste nenhum cliente acionou, viabilizando o crédito na arquitetura atual.
  - **Ajustes de Flags e Parâmetros Técnicos na APQ**: Fernando Guimaraes De Andrade Ferreira Dos Santos levantou a necessidade de habilitar a flag específica de top-up na APQ para os casos sem CCB mãe. Tatiana Nogueira confirmou que a flag deve ser ligada para 100% no ambiente, permitindo que a filtragem de 1% ocorra no sistema correspondente, e assegurou que o parâmetro IQ já está passando corretamente. Renato Filippelli questionou se a flag em questão se tratava do \*first loan\*, ao que Tatiana Nogueira esclareceu ser uma flag exclusiva de top-up, autorizando Fernando Guimaraes De Andrade Ferreira Dos Santos a prosseguir com as alterações.
  - **Validações Automáticas e Checagem de Leed Anterior**: Tatiana Nogueira ressaltou que para alcançar aprovação automática de top-up, além da validação de renda, são necessárias validações adicionais apontadas anteriormente por Bruna, como o uso do ID do \*lead\* anterior (disponibilizado via LAEP ID e Transunion). Tatiana Nogueira indicou a Fernando Guimaraes De Andrade Ferreira Dos Santos que verifique se essas validações com o \*lead\* anterior estão funcionando, pois caso contrário os casos precisarão ser tratados manualmente pelo time de formalização. Felipe Lopes Cuore questionou quais dados englobavam essas validações, ao que Fernando Guimaraes De Andrade Ferreira Dos Santos e Tatiana Nogueira especificaram que incluem documentoscopia, dados de contato (telefone e e-mail) e dados de residência (CEP e logradouro), sem necessidade de verificação por Molicar. Felipe Lopes Cuore confirmou que os times de crédito comercial, BSP e formalização já estão com os acessos liberados para testar assim que o primeiro caso subir.
  - **Alinhamento da Planilha de Acompanhamento e Escalabilidade do TOP**: Tatiana Nogueira informou que pedirá a Valéria para utilizar o modelo de planilha criado por Felipe Lopes Cuore para o acompanhamento dos casos, providenciando as liberações de acesso necessárias. Ficou estabelecido que o top-up não será escalado enquanto as entregas de validação de renda, tratamento de \*grey zone\* e tratamento de DUT não forem concluídas, momento em que o limite de 1% para casos sem CCB mãe começará a ser aumentado.
  - **Incompatibilidade da Calculadora de Preços com Simulação de Limites**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou sobre uma reunião anterior envolvendo simulações da mesa de crédito com o time de \*pricing\*, apontando que a discussão estava em um fórum pequeno sem uma decisão tomada. Marcelo Rodrigues (Marcelinho) e Tatiana Nogueira esclareceram que o time de \*pricing\* não permite simulação ou manipulação de limites na calculadora atual, seguindo estritamente os limites definidos pelo motor. Marcelo Rodrigues (Marcelinho) explicou que a política é soberana e se sobrepõe, gerando um problema analítico quando se tenta sobrescrever valores manualmente via \*endpoint\* de \*pricing\*. Tatiana Nogueira decidiu que irá agendar uma reunião separada com Miriam, Tega e os demais envolvidos para resolver o impasse, permitindo que a mesa de crédito consiga realizar os tratamentos devidos.
  - **Antecipação de Tarefa para o Comercial na Experiência de Quitação**: Tatiana Nogueira relatou que o time conversou com a equipe comercial para implementar melhorias na experiência de quitação (Q), evitando que o cliente chegue ao pós-assinatura insatisfeito com valores divergentes na conta ou com um IQC superior ao solicitado. O fluxo automatizado enviará uma tarefa para o time comercial entrar em contato com o cliente antes da assinatura do contrato, explicando as condições e orientando-o a editar o valor da proposta no site se desejar. Ronaldo Dias e Felipe Lopes Cuore debateram os reflexos disso na execução da política de contrato de IQ e na emissão automática de documentos. Ficou acordado que, caso ocorra alteração nas condições pelo comercial e a política retorne aprovada, o sistema tentará seguir de forma automática, valendo um teste prático no primeiro caso real para verificar se há quedas desnecessárias para a mesa.
  - **Atualização Global no Segment e Impacto no Mixpanel**: Marcelo Rodrigues (Marcelinho) deu um aviso rápido sobre uma mudança global realizada pelo time de dados no Segment, que passou a recusar dados mal formatados. A alteração pode impactar o Mixpanel impedindo a entrada de determinados eventos. Marcelo Rodrigues (Marcelinho) informou que já resolveu os problemas nas aplicações principais e acionou os times de \*acquisition\* e da página inicial (\*home\*) para tratarem os pontos restantes. Aurelio Saraiva complementou que o impacto afeta toda a empresa e não apenas o setor automotivo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mF4MCXSLtAz24MfVtxT9DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis