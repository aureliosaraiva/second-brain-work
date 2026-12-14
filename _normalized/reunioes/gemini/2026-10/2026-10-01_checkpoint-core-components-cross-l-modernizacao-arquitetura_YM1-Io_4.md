---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-10-01
datetime_madrid: "2026-10-01 15:23"
datetime_brt: "2026-10-01 10:23"
source: gemini-meet-notes
drive_id: 1smuoGco5XG_FPdhHLrBdQM4v0JlNpU4wEE2YM1-Io_4
drive_url: null
owner: null
language: null
guests: [Ana Brun, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Daniel Gonçalves, Eduardo Maçan, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Lilian Celeguim, Lucas Satiro, Marcela Esteves Brito, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Miriam Komatsu, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Gomes Felipe, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Andre Da Silva Cardoso, Carolina Gancev, Chinnon Santos, Dalton Concencio, Daniely Luz Santos, Eduardo Costa, Guilherme Dekker, Leonardo Cruz, Leonardo Sciola, Lucas Souza, Marcelo Lucio Onofre Nogueira, Thais Matos, Victor Barros Maciel]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-01_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-YM1-Io_4.md
raw_id: reu-2026-10-01-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Atualizações operacionais via alinhamentos estratégicos e resoluções técnicas

**Operação de Top-up**
Liberação do top-up para 1 por cento dos casos sem CCB mãe com tratamento manual. Validações de renda e ajustes dependem de entregas futuras.

**Calculadora de Preços**
Impedimento técnico na simulação de limites pela mesa de crédito. Decisão sobre o impasse será tratada em reunião separada.

**Experiência de Quitação**
Implementação de tarefa comercial prévia para alinhar valores. Teste prático validará a execução automática pelo sistema.

## Detalhes

- **Atualizações sobre a Operação de Top-up (TOP)**: Tatiana Nogueira abriu a pauta informando que o time conseguiu alinhar os pontos que faltavam para subir a operação de top-up (TOP), destacando a importância de não perder originação. Estão em desenvolvimento o fluxo de tratamento de \*grey zone\* em crédito, a validação de renda — onde Fernando Guimaraes De Andrade Ferreira Dos Santos priorizou a política de isenção de renda, determinando que casos não isentos passarão por autoserviço para o cliente comprovar renda —, e ajustes no fluxo de DUT para atualizar dados de clientes. Como os ajustes ainda estão sem data exata, com previsão para a próxima semana, a estratégia adotada no momento é liberar o top-up para 1% dos casos sem CCB (Cédula de Crédito Bancário) mãe, com tratamento 100% manual e direcionado para formalização, cuja orquestração será feita por Felipe Lopes Cuore com os times de crédito comercial. Para os casos com CCB mãe, o fluxo foi ligado para 100% da base devido ao seu pequeno volume, uma vez que em uma semana de teste nenhum cliente acionou, viabilizando o crédito na arquitetura atual.
  - **Ajustes de Flags e Parâmetros Técnicos na APQ**: Fernando Guimaraes De Andrade Ferreira Dos Santos levantou a necessidade de habilitar a flag específica de top-up na APQ para os casos sem CCB mãe. Tatiana Nogueira confirmou que a flag deve ser ligada para 100% no ambiente, permitindo que a filtragem de 1% ocorra no sistema correspondente, e assegurou que o parâmetro IQ já está passando corretamente. Renato Filippelli questionou se a flag em questão se tratava do \*first loan\*, ao que Tatiana Nogueira esclareceu ser uma flag exclusiva de top-up, autorizando Fernando Guimaraes De Andrade Ferreira Dos Santos a prosseguir com as alterações.
  - **Validações Automáticas e Checagem de Leed Anterior**: Tatiana Nogueira ressaltou que para alcançar aprovação automática de top-up, além da validação de renda, são necessárias validações adicionais apontadas anteriormente por Bruna, como o uso do ID do \*lead\* anterior (disponibilizado via LAEP ID e Transunion). Tatiana Nogueira indicou a Fernando Guimaraes De Andrade Ferreira Dos Santos que verifique se essas validações com o \*lead\* anterior estão funcionando, pois caso contrário os casos precisarão ser tratados manualmente pelo time de formalização. Felipe Lopes Cuore questionou quais dados englobavam essas validações, ao que Fernando Guimaraes De Andrade Ferreira Dos Santos e Tatiana Nogueira especificaram que incluem documentoscopia, dados de contato (telefone e e-mail) e dados de residência (CEP e logradouro), sem necessidade de verificação por Molicar. Felipe Lopes Cuore confirmou que os times de crédito comercial, BSP e formalização já estão com os acessos liberados para testar assim que o primeiro caso subir.
  - **Alinhamento da Planilha de Acompanhamento e Escalabilidade do TOP**: Tatiana Nogueira informou que pedirá a Valéria para utilizar o modelo de planilha criado por Felipe Lopes Cuore para o acompanhamento dos casos, providenciando as liberações de acesso necessárias. Ficou estabelecido que o top-up não será escalado enquanto as entregas de validação de renda, tratamento de \*grey zone\* e tratamento de DUT não forem concluídas, momento em que o limite de 1% para casos sem CCB mãe começará a ser aumentado.
  - **Incompatibilidade da Calculadora de Preços com Simulação de Limites**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou sobre uma reunião anterior envolvendo simulações da mesa de crédito com o time de \*pricing\*, apontando que a discussão estava em um fórum pequeno sem uma decisão tomada. Marcelo Rodrigues (Marcelinho) e Tatiana Nogueira esclareceram que o time de \*pricing\* não permite simulação ou manipulação de limites na calculadora atual, seguindo estritamente os limites definidos pelo motor. Marcelo Rodrigues (Marcelinho) explicou que a política é soberana e se sobrepõe, gerando um problema analítico quando se tenta sobrescrever valores manualmente via \*endpoint\* de \*pricing\*. Tatiana Nogueira decidiu que irá agendar uma reunião separada com Miriam, Tega e os demais envolvidos para resolver o impasse, permitindo que a mesa de crédito consiga realizar os tratamentos devidos.
  - **Antecipação de Tarefa para o Comercial na Experiência de Quitação**: Tatiana Nogueira relatou que o time conversou com a equipe comercial para implementar melhorias na experiência de quitação (Q), evitando que o cliente chegue ao pós-assinatura insatisfeito com valores divergentes na conta ou com um IQC superior ao solicitado. O fluxo automatizado enviará uma tarefa para o time comercial entrar em contato com o cliente antes da assinatura do contrato, explicando as condições e orientando-o a editar o valor da proposta no site se desejar. Ronaldo Dias e Felipe Lopes Cuore debateram os reflexos disso na execução da política de contrato de IQ e na emissão automática de documentos. Ficou acordado que, caso ocorra alteração nas condições pelo comercial e a política retorne aprovada, o sistema tentará seguir de forma automática, valendo um teste prático no primeiro caso real para verificar se há quedas desnecessárias para a mesa.
  - **Atualização Global no Segment e Impacto no Mixpanel**: Marcelo Rodrigues (Marcelinho) deu um aviso rápido sobre uma mudança global realizada pelo time de dados no Segment, que passou a recusar dados mal formatados. A alteração pode impactar o Mixpanel impedindo a entrada de determinados eventos. Marcelo Rodrigues (Marcelinho) informou que já resolveu os problemas nas aplicações principais e acionou os times de \*acquisition\* e da página inicial (\*home\*) para tratarem os pontos restantes. Aurelio Saraiva complementou que o impacto afeta toda a empresa e não apenas o setor automotivo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=mF4MCXSLtAz24MfVtxT9DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
