---
title: Novo AE - crédito
date: 2026-03-10
datetime_madrid: "2026-03-10 20:05"
datetime_brt: "2026-03-10 16:05"
source: gemini-meet-notes
drive_id: 1Dq81zt-3o6jXYwwlpRUq0Im3rFzPeT4ETQc9BsH-Y5A
drive_url: "https://docs.google.com/document/d/1Dq81zt-3o6jXYwwlpRUq0Im3rFzPeT4ETQc9BsH-Y5A/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Aurelio Saraiva, Bruna Iosimura, Eduardo Costa, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Gabriel Gomes Zaghetto, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Lucas Satiro, Marcelo Rodrigues, Rafael Lima Batista, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Tega, Vinicius Rodrigues]
absent: [Gabriela Marques, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-10_novo-ae-credito/gemini-9BsH-Y5A.md
raw_id: reu-2026-03-10-novo-ae-credito
---

# Novo AE - crédito

## Resumo

O projeto Auto Equity discutiu o MVP com foco na política de elegibilidade para a esteira nova via teste A/B, otimizando o Cribo e incorporando regras de pré-filtro na Política de Qualificação, além de planejar a nova Política de Análise de Crédito.

**Estratégia MVP e Teste A/B**
A equipe focou no desenvolvimento do MVP do Auto Equity, com a decisão de rodar um teste A/B limitado a 1% do tráfego através do Cribo para direcionar clientes, mitigando riscos de instabilidade. O objetivo é distinguir entre as experiências A (atual) e B (nova), que inicialmente não terá mesa de crédito.

**Política de Qualificação de Pré-Filtro**
As regras de pré-filtro, como não ser B2B ou conta nova, foram movidas para a Política de Qualificação (PQ) e o escopo fechado. Concordou-se em gerar uma nova variável booleana de output, 'esteira nova', somente para os leads aprovados pela PQ, que representam 17% do volume.

**Estratégia da Análise de Crédito**
A equipe planejou a criação de uma nova Política de Análise de Crédito (AC) que deve ser duplicada, focando em ter o mínimo de inputs, como o Lap ID. Foi confirmado que esta política continuará consultando o Bacen no primeiro momento, e a ordem de execução com a validação cadastral será mantida.

## Detalhes

- **Introdução e Visão Geral do Auto Equity**: A equipe está trabalhando no novo projeto "auto equity", que está sendo construído do zero, e há bastante coisa para desenvolver. Existe um prazo apertado para a primeira versão e entrega, prevista para abril, com o objetivo de começar a originar operações na nova esteira no próximo mês. Gabriel Gomes Zaghetto se apresentou como sendo do time de Risk Bank Operation, após ter sido da área de Decision, e foi informado que a agenda se concentraria em tópicos de política e motores, com convite para contribuir.
  - **Situação do Clima e Desastres Naturais**: Gabriel e Vinicius Rodrigues conversaram sobre a situação em Juiz de Fora e no Bar, que foram afetados por desastres naturais. Gabriel observou que, embora Juiz de Fora tenha tido mais vítimas, proporcionalmente, o Bar foi mais atingido. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues lamentaram a situação, notando que esse tipo de evento não é comum em Minas Gerais.
  - **Problemas Técnicos de Áudio e Compartilhamento de Tela**: Renan Santos relatou estar sem adaptador para conectar seu PC à tela, sugerindo que acompanhassem o áudio e que ele compartilharia a tela, se necessário. Marcelo Rodrigues (Marcelinho) enfrentou problemas com um Mac que estava conectando e desconectando do áudio da TV. A equipe confirmou que o áudio e a comunicação estavam funcionando após alguns ajustes.
  - **Contexto e Estratégia Inicial do MVP**: Foi fornecido um contexto sobre as entregas anteriores, e a discussão atual estava focada no MVP (Produto Mínimo Viável), que representa a primeira entrega. A equipe estava revisando a ideia de utilizar um teste A/B para tentar otimizar a seleção de clientes, buscando distinguir entre as experiências A (atual) e B (nova). A preocupação inicial era evitar o descarte de potenciais clientes que seriam aprovados na esteira atual, mas não na nova, que inicialmente não teria a mesa de crédito.
  - **Proposta Inicial de Teste A/B e Regras de Risco (Cribo)**: Marcelo Rodrigues (Marcelinho) sugeriu incorporar regras de risco no sistema Cribo para direcionar melhor os clientes para o teste A/B, visando prever perfis "ouro" e "mesa" e evitar descartes. A ideia era rodar este teste A/B dentro do Cribo e usar a saída para discriminar entre a esteira atual e a nova. Contudo, a preocupação imediata era que qualquer instabilidade no Cribo afetaria ambas as esteiras se 100% do tráfego passasse por lá.
  - **Otimização do Uso do Cribo e Escopo da Política de Previsão**: A equipe concordou que rodar o Cribo apenas em 1% do tráfego inicial, que já foi segregado, seria mais seguro para evitar afetar 100% das esteiras em caso de instabilidade. A discussão evoluiu para a criação de uma política de elegibilidade (ou política de "cliente ouro") que anteciparia a previsão desses perfis, ajudando a evitar descartes na nova esteira.
  - **Implementação da Política de Previsibilidade Dentro da PQ (Política de Qualificação)**: Foi sugerido que, em vez de criar uma nova política, as regras de previsibilidade poderiam ser incorporadas à Política de Qualificação (PQ) existente, fornecendo um output adicional para indicar se o cliente é "apto" ou "não apto" para a esteira nova. Essa abordagem seria mais eficiente, pois os dados já estariam em memória da PQ, evitando a necessidade de consultar o sistema Acquisition e de criar uma nova política.
  - **Revisão dos Inputs e Critérios de Regras Gratuitas**: A equipe discutiu os dados de entrada necessários (inputs) para as regras gratuitas da política, como CPF, e-mail, e se o cliente é CLT ou proprietário de veículo. Concordou-se que não seria vantajoso usar endereço ou valor a receber como critério, pois essas informações podem não estar validadas na etapa da PQ. A decisão foi focar em regras baseadas em dados internos e que não exigem consultas externas, como as de Bureau (birô).
  - **Volumetria de Reprovação da PQ e Escopo do Output Adicional**: Gabriel Gomes Zaghetto apresentou dados mostrando que 107.000 leads foram rejeitados pela PQ de Auto Equity na última semana, o que indica um alto índice de reprovação. Para evitar gastos desnecessários, a equipe concordou que o output adicional (a variável de previsibilidade) seria gerado somente para os leads aprovados pela PQ (aproximadamente 17%).
  - **Finalização da Política de Pré-Filtro (PQ)**: A equipe fechou o escopo de que as regras de pré-filtro (não B2B, não conta nova, dono do veículo, e IQ) seriam movidas para a política de PQ. Vinicius Rodrigues confirmou que esta abordagem faz mais sentido, mantendo a "Future Flag" para atuar somente no universo de leads que já passaram pelo pré-filtro da PQ. Eles definiram que a nova variável de output para os leads aprovados deve ser booleana, com um nome como "esteira nova", para facilitar o roteamento.
  - **Discussão sobre a Política de Análise de Crédito (AC)**: A equipe iniciou a discussão sobre a Análise de Crédito (AC), concordando que seria necessária a criação de uma nova política. A prioridade é ter o mínimo de inputs possível, preferencialmente apenas o ID da aplicação (Lap ID), mas reconhecendo que podem precisar passar os dados. Foi levantada a necessidade de analisar a viabilidade de não mais enviar dados antigos, como informações de renda e simulação de preço, para a política de AC.
  - **Estratégia de Criação da Nova Política de AC e Dados do Bacen**: O consenso foi que, para garantir a consistência dos dados, a política de AC deve ser duplicada (espalhada) e os campos utilizados devem ser homologados, pois as lógicas atuais têm cerca de seis anos e podem ter inconsistências. A equipe confirmou que a política continuará consultando o Bacen no primeiro momento.
  - **Integração com Aceite e Validação Cadastral**: Foi discutido o desafio de integrar a política de Autorização Cadastral/Aceite, que hoje roda após a PQ, mas antes da política de crédito. A regra é que o registro do aceite só pode ser feito se o cliente for aprovado. A equipe confirmou que a ordem de execução deve ser mantida, e a validação cadastral não pode ocorrer antes da aprovação para evitar problemas.
  - **Critérios de Entrada e Segurança Cadastral**: Renan Santos discutiu que o texto de autorização na tela pode ser um critério de entrada, mas há casos, como no "Bentofonado" ou cadastro via MDO, onde o usuário não vê ou não fornece a autorização explícita. O texto não é o principal elemento de segurança obrigatório por regulação; a segurança é fornecida pela validação cadastral, que verifica se o indivíduo é quem afirma ser, utilizando critérios como telefone. Eles notaram que, se não houver um filtro adequado, esses casos podem resultar em novas entradas.
  - **Próximos Passos e Agendamento**: Renan Santos interrompeu a discussão para evitar a perda da sala e solicitou que a questão da "entendorização" fosse tratada posteriormente. Em relação aos inputs, eles precisam verificar quais drivers podem ser buscados e discutir o impacto do envio de todos os campos de \*pricing\* e a caixa de isenção. Foi sugerido que a parte de isenção parecia a mais complexa, e eles consideraram agendar outra reunião para o dia seguinte, embora Renan Santos pudesse verificar a disponibilidade de uma sala às 17h para uma sessão mais restrita.

## Próximos passos

- Vinicius Rodrigues e a equipe devem acertar o contratinho do campo 'account' com os motores para definir o nome do campo.
  - Vinicius Rodrigues deve mapear a tarefa de enviar o 'new account' para o PQ e adaptar o que foi feito para a parte da flag.
  - Renan Santos tentará marcar uma reunião mais restrita para hoje e uma mais abrangente para amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kQfR82Hh1eX3yHPG4fIsDxIUOAIIigIgABgFCA&detailid=standa
