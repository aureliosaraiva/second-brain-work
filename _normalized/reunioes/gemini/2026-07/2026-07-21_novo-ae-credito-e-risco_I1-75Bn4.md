---
title: Novo AE - crédito e risco
date: 2026-07-21
datetime_madrid: "2026-07-21 21:13"
datetime_brt: "2026-07-21 16:13"
source: gemini-meet-notes
drive_id: 1dQclBZGE85dznwS1WH7NA8bgBFzLHruBmcCI1-75Bn4
drive_url: "https://docs.google.com/document/d/1dQclBZGE85dznwS1WH7NA8bgBFzLHruBmcCI1-75Bn4/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Luccas Speranzini, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Renato Filippelli, Silvio Luiz Gualberto Junior, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-21_novo-ae-credito-e-risco/gemini-I1-75Bn4.md
raw_id: reu-2026-07-21-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

A reunião alinhou prioridades de sprint e investigou falhas críticas em processamento de dados e esteiras operacionais.

**Otimização política e nomenclatura**
A reconfiguração das nomenclaturas reduzirá significativamente casos ambíguos. O time priorizará ajustes em regras de crédito e filtros.

**Priorização da sprint atual**
A prioridade imediata focará em atualizações de perfis de renda e correções de nomenclaturas. O desenvolvimento de funcionalidades adicionais foi adiado.

**Investigação instabilidade sistemas dados**
Análises técnicas identificaram instabilidades causadas por reprocessamento massivo de dados. A equipe migrou a investigação para o ambiente de Business Operations.

## Detalhes

- **Pauta e Definição da Agenda**: Tatiana Nogueira, Fernando Guimaraes De Andrade Ferreira Dos Santos e Bruna Iosimura alinharam os temas centrais da reunião, incluindo a definição das prioridades da sprint atual, o tratamento de erros que resultam em "Greyzone" na política de contratos e a discussão sobre a política de restrições.
  - **Política de Contrato - Tratamento de Restrições**: Tatiana Nogueira explicou que, ao identificar "Greyzone" por restrição, o time de formalização criará uma tarefa no portal de operações decisões assistidas para orientar o time comercial, que contatará o cliente e devolverá a tratativa para a formalização finalizar. Embora a automação seja possível, a entrega está prevista para a próxima sexta-feira utilizando um fluxo manual, considerado mais eficiente para o momento.
  - **Avaliação de Política Exclusiva para Restrições**: Tatiana Nogueira questionou a viabilidade de criar uma política dedicada exclusivamente a restrições. Bruna Iosimura sugeriu, com base em um estudo profundo dos últimos meses, que não é necessário separar a política, pois ajustes na regra atual podem reduzir significativamente os casos de "Greyzone".
  - **Impacto da Reconfiguração de Nomenclaturas**: Bruna Iosimura apresentou um estudo demonstrando que a reconfiguração de nomenclaturas (como casos de alienação fiduciária, que atualmente não são reconhecidos pelo sistema) permitiria reduzir de 56% para 11% os casos de "Greyzone", permitindo a aprovação automática de cerca de 90% dos clientes.
  - **Automação de Processos de Restrição**: Bruna Iosimura argumentou que a leitura de restrições feita pela formalização pode ser automatizada posteriormente, eliminando a necessidade de intervenção humana para casos recorrentes, como bloqueios diversos ou administrativos, independentemente da localização do cliente.
  - **Entendimento do Cenário de Greyzone**: Tatiana Nogueira e Bruna Iosimura esclareceram que muitos dos casos classificados como "Greyzone" (cerca de 46%) não representam restrições reais de crédito, mas sim falhas na leitura de novas nomenclaturas enviadas pela Enfocar, que devem ser corrigidas na política de motores.
  - **Priorização da Correção de Nomenclaturas**: Bruna Iosimura informou que já mapeou os casos de nomenclatura e repassou para o time de formalização abrir um chamado para Fernando Guimaraes De Andrade Ferreira Dos Santos priorizar, sendo esta uma alavanca crítica para reduzir os casos de "Greyzone" enviados à mesa.
  - **Tratamento de Erros na Política**: Ronaldo Dias propôs que, ao invés de retornar "Greyzone" quando houver falhas em consultas (como documentoscopia), a política deveria retornar um "erro" para permitir que o sistema realize novas tentativas automáticas. Fernando Guimaraes De Andrade Ferreira Dos Santos considerou a solução teoricamente viável, desde que configurada com um limite de tentativas.
  - **Resolução de Erros em Documentoscopia**: Ronaldo Dias explicou que os erros na documentoscopia eram causados por uma condição de disputa ("race condition") na chamada mockada, que foi atenuada com a implementação de um atraso no retorno, visando mitigar o problema.
  - **Fluxo de Formalização e Uso de Crio**: Bruna Iosimura sugeriu que, ao tratar restrições, o time de formalização utilize consultas externas da Infocar ou APIs, em vez de reexecutar o Crio, para evitar tempo excessivo de preenchimento e custos adicionais, orientação que será incluída no fluxo de trabalho.
  - **Revisão do Backlog da Sprint**: Fernando Guimaraes De Andrade Ferreira Dos Santos apresentou o backlog atual, destacando que, para a sprint com data limite em 31, estão incluídas correções da Enfocar, erros de política, validações de esteira B2B e ajustes de biometria.
  - **Priorização de Tarefas Técnicas**: Ficou definido que a prioridade imediata será a atualização de perfis de renda instável e filtros B2B, seguidos pelas correções de nomenclaturas solicitadas por Bruna Iosimura e, posteriormente, a implementação de novas tentativas para tratamento de erros.
  - **Adiamento do Top-up**: O desenvolvimento do "top-up" foi adiado para a próxima sprint. Até que o fluxo seja automatizado, a estratégia será derivar esses casos para "Greyzone" na mesa, seguindo o fluxo de formalização, aguardando definições de aprovação de fluxo com o Rômulo.
  - **Investigação de Baixo Volume de Produção**: Renato Filippelli levantou um problema de baixo volume de leads na esteira nova. O grupo discutiu se a queda no volume de 3% na terça-feira anterior para 0,4% hoje reflete um problema técnico, uma mudança de mix de entrada (B2B) ou sazonalidade.
  - **Análise dos Dados da Esteira**: Marcelo Rodrigues (Marcelinho) e Renan Santos analisaram o volume de leads, notando que, embora o volume absoluto total pareça estável, a distribuição na esteira nova apresenta discrepâncias, possivelmente infladas por reprocessamentos manuais de leads B2B que distorcem a análise de conversão.
  - **Próximos Passos na Investigação de Leads**: Ronaldo Dias e o grupo concluíram que, como o volume aparente de leads não caiu drasticamente em termos absolutos, mas a conversão na esteira nova sim, é necessário investigar a origem dos dados (Acquisition) e verificar se houve mudanças na captação ou no mix de entrada que impactaram os números.
  - **Problemas com Reprocessamento de Dados no Sistema de Aquisição**: Ronaldo Dias e Marcelo Rodrigues discutiram a instabilidade observada em sistemas de aquisição durante períodos de reprocessamento massivo, nos quais um alto volume de dados em um curto intervalo de tempo causa falhas, deixando os sistemas inoperantes ou em estado de "zumbi". Fernando Guimaraes De Andrade Ferreira Dos Santos reportou a extração de dados atualizados, observando que casos aprovados na PQ retornaram com classificações de B2B e MDO, sendo que os casos B2B (totalizando 2423 registros) não seguiram o fluxo de saída esperado. Ronaldo Dias pontuou que o volume de processamento, exemplificado por um pico de 271 clientes, pode sobrecarregar a capacidade de escalonamento do sistema, recomendando maior controle na dosagem desses reprocessamentos.
  - **Monitoramento de Volume de Leads**: A equipe analisou a volumetria de leads através do monitoramento de eventos de "lead completed" no sistema de aquisição, utilizando ferramentas como Datadog para comparar os dados atuais com os da semana anterior. Marcelo Rodrigues confirmou que os sistemas estão recebendo o sinal de entrada dos leads e que a discrepância observada é mínima, com uma diferença de apenas 300 leads em relação à semana passada. Renan Santos reiterou que o gráfico monitorado reflete precisamente a métrica de leads criados a partir do evento de aquisição.
  - **Anomalias nas Taxas de Aprovação na PQ**: Foi identificada uma inconsistência nas taxas de aprovação na PQ, que apresentaram flutuações atípicas, incluindo picos de 100% que os participantes concordaram ser dados incorretos. Marcelo Rodrigues e Ronaldo Dias notaram que as taxas atuais, em torno de 55%, também divergem do histórico esperado de 40%. A equipe discutiu se esses picos poderiam ser atribuídos ao baixo volume de processamento durante a madrugada, que distorce a amostragem, e Marcelo Rodrigues comprometeu-se a investigar melhor os filtros de tempo utilizados na métrica.
  - **Transição da Investigação para a Sala de BOP**: A equipe decidiu transferir a discussão técnica para a sala de Business Operations (BOP) para envolver Reginaldo e outros especialistas da equipe B2B na resolução do problema. Fernando Guimaraes De Andrade Ferreira Dos Santos continuou realizando a extração de dados comparativos do mesmo horário do dia anterior para auxiliar na análise que será conduzida nesse novo ambiente. A equipe providenciou o link da agenda para migrar a reunião e prosseguir com a investigação coletiva.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gFuaQoVwAxHlbushuAfjDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
