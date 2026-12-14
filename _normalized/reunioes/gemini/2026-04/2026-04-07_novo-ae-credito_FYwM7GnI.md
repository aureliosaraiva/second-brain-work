---
title: Novo AE - crédito
date: 2026-04-07
datetime_madrid: "2026-04-07 20:31"
datetime_brt: "2026-04-07 15:31"
source: gemini-meet-notes
drive_id: 1WAQPWz43g9JbvYanO_zrl6bNnPIlMlmU-t0FYwM7GnI
drive_url: "https://docs.google.com/document/d/1WAQPWz43g9JbvYanO_zrl6bNnPIlMlmU-t0FYwM7GnI/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Gabriela Marques, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Lurian Vicente Da Costa, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Tega, Vinicius Rodrigues, Vitor Ribeiro]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-07_novo-ae-credito/gemini-FYwM7GnI.md
raw_id: reu-2026-04-07-novo-ae-credito
---

# Novo AE - crédito

## Resumo

Atualização dos drivers e renditas atrasou, adiando a entrega para o dia 9, enquanto a dependência de parâmetros CRT e CRO exige revisão de cálculos e agendamento de reunião para análise do código antigo.

**Drivers e Renditas Atualizados**
Os drivers e renditas foram atualizados hoje, adiando o prazo de entrega da homologação do Bassen para o dia 9, para garantir que a política de isenção de renda esteja rodando com sucesso. O escopo da entrega para o dia 9 incluirá drivers e a política de isenção de renda atualizada.

**Cálculo de CRT/CRO Revisado**
A equipe depende dos parâmetros CRT e CRO para a política de renditas, mas não possui visibilidade das regras de construção ou cálculo. Foi sugerido que a revisão do cálculo de comprometimento de renda é necessária para evitar regressões na migração, e uma reunião será agendada para revisar o código Core antigo para entender o cálculo atual.

**Portal de Operações Antecipado**
O Portal de Operações para formalização e crédito, focado na comprovação de renda, será antecipado para o Q2 para suportar novos perfis de clientes. Foi decidido integrar agentes de análise de extratos e holerites já existentes nos times de mesa para automatizar parte do processo de crédito e formalização.

## Detalhes

- **Atualização e Andamento dos Drivers e Renditas**: Gustavo De Paschoa Nolasco De Castro relatou que os \*drivers\* e o \*renditas\* foram atualizados hoje pela manhã, após apresentarem erros na noite anterior. A equipe já está focada na totalização, com Silvio Luiz Gualberto Junior e Fernando Guimaraes De Andrade Ferreira Dos Santos envolvidos, e eles continuam a homologação do \*Bassen\*. O prazo de entrega, inicialmente esperado para amanhã, foi adiado para o dia 9 devido à atualização dos \*drivers\* ter ocorrido apenas hoje.
  - **Dependência dos Parâmetros CRT e CRO para a Política de Renditas**: O andamento da política de \*renditas\* depende da obtenção de informações sobre como os parâmetros CRT (Comprometimento de Renda Total) e CRO são construídos e quais variáveis são utilizadas, pois a equipe não tem visibilidade dessas regras no momento. Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que a documentação de isenção de renda no \*backend\* menciona regras que olham o comprometimento de renda (com e sem débitos no \*bassen\*), mas não especifica como coletar ou calcular esses dados.
  - **Origem e Revisão dos Cálculos de Comprometimento de Renda (CR)**: Foi sugerido que a informação de CR é calculada e deve ser consultada na política de limites. Andre Sanches Baliulevicius apontou que a última revisão dos cálculos de comprometimento de renda (CR Total) do \*Bassen\* no ano passado indicou erros, com a ordenação sendo contraintuitiva (maior comprometimento resultava em menor inadimplência). Existe a necessidade de o time de políticas revisar o cálculo, embora, para fins de homologação atual, a prioridade seja replicar o cálculo existente, mesmo que imperfeito, para garantir que a migração para a nova arquitetura não cause regressões.
  - **Plano de Ação para Obter o Cálculo Atual de CRT/CRO**: A equipe precisa levantar como o cálculo de CRT/CRO é feito no código atual. Renan Santos mencionou que existe uma documentação de indícios em um \*Confluence\*, gerada parcialmente por inteligência artificial a partir da leitura do código \*Ruby\* antigo (\*Core\*), mas que não é 100% confiável. Gustavo De Paschoa Nolasco De Castro se ofereceu para participar de uma reunião para revisar o código junto com a equipe.
  - **Agendamento da Reunião de Revisão do Código Antigo**: Tatiana Nogueira e Renan Santos concordaram em agendar uma reunião para a tarde de amanhã para revisar o código e entender o cálculo do CRT/CRO. Os participantes sugeridos para esta reunião incluem Marcelinho, Gustavo De Paschoa Nolasco De Castro e Silvio Luiz Gualberto Junior, com a participação de alguém com contexto em \*Core\* de alto. O adiamento do prazo de entrega para o dia 9, conforme ajustado, permite que essa reunião seja realizada sem comprometer o \*sprint\*.
  - **Escopo da Entrega para o Dia 9 e Status Atual**: A entrega para o dia 9 deverá incluir os \*drivers\* atualizados e a política de isenção de renda rodando. Gustavo De Paschoa Nolasco De Castro esclareceu que, embora o desenvolvimento esteja em andamento, os testes integrados ainda não foram concluídos. Houve uma confusão sobre o status dos \*drivers\*, que foram entregues, mas precisaram de ajustes, confirmando que ainda não estavam na fase de "concluído".
  - **Próximas Entregas de Valor e Estrutura do Q2**: Tatiana Nogueira compartilhou planos para as próximas entregas, focando no fechamento do Perfil Ouro no primeiro \*milestone\* e, no Q2, na criação de um fluxo interno de \*failover\* para a esteira atual, que antes descartaria os \*leads\* (aproximadamente 1%) em caso de problemas. O foco do Q2 será a inclusão de novos perfis (clientes que exigem vistoria, comprovação de renda e residência) e o desenvolvimento do Portal de Operações para o time de formalização, além da criação de um \*Hub\* para o cliente.
  - **Necessidade de Antecipar o Portal de Operações de Crédito para o Q2**: Flávio Costa Schechter levantou a preocupação de que a comprovação de renda é tipicamente uma tarefa de crédito e questionou o momento ideal para o Portal de Operações de Crédito, que estava inicialmente planejado para o Q3. Discutiu-se que o tratamento de refluxo por autoatendimento, como a alteração de prazos que exige nova análise de crédito, pode demandar a existência do Portal de Operações para o time de crédito já no Q2. Foi ressaltado que a análise do \*holerite\* para comprovação de renda, atualmente realizada pela formalização, também é uma tarefa de crédito, e que a ideia era que essa análise já estivesse na alçada do crédito. Tatiana Nogueira concordou em contemplar o Portal de Operações para formalização e crédito no Q2.
  - **Integração de Agentes de Análise de Extratos/Holerites**: Andre Sanches Baliulevicius sugeriu que, aproveitando a oportunidade da criação dos portais de operações, seria valioso integrar os agentes desenvolvidos pelos times de mesa da Lilian Celeguim e Home, que se especializaram na análise de extratos e \*holerites\*, para automatizar parte desse processo. Tatiana Nogueira planeja puxar um fórum separado para levantar as necessidades específicas de crédito e formalização.
  - **Status da Integração de Documentoscopia**: Vitor Ribeiro levantou uma dúvida sobre a integração de documentoscopia, que atualmente está chamando incorretamente duas documentoscopias: a digital e a \*manager\*. Tatiana Nogueira confirmou que a equipe de Gui Malinsk já está ciente e priorizou a correção para implantar a solução correta ainda em abril. A decisão é não travar a implantação nesta semana devido a isso, mas corrigir na sequência.

## Próximos passos

- \[Ronaldo Dias\] Levantar Cálculo: Perguntar à equipe sobre documentação Confluence para regra CRT/CRO. Se inexistente, analisar código fonte para levantar cálculo utilizado.
  - \[Tatiana Nogueira\] Agendar Revisão: Puxar agenda para amanhã à tarde com Marcelinho, Renan, Gustavo e Silvio. O objetivo é revisar código antigo, entendendo os cálculos CRT/CRO.
  - \[Tatiana Nogueira\] Alinhar Necessidades: Puxar reunião separada com Lilian. Levantar necessidades de crédito, verificando requisitos do portal de operações.
  - \[Tatiana Nogueira\] Atualizar Pauta: Incluir na pauta da reunião Core Components de sexta-feira o problema da documentoscopia. Discutir a integração incorreta (chamando duas vezes).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KB2Wq5CLt_rkbcK8_y48DxIWOAIIigIgABgFCA&detailid=standa
