---
title: Novo AE - crédito e risco
date: 2026-09-01
datetime_madrid: "2026-09-01 21:04"
datetime_brt: "2026-09-01 16:04"
source: gemini-meet-notes
drive_id: 1mWBbe1G5eIqE283kVQyH7uQSQMepPuhh4jMytg7IJBI
drive_url: "https://docs.google.com/document/d/1mWBbe1G5eIqE283kVQyH7uQSQMepPuhh4jMytg7IJBI/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Aurelio Saraiva, Bruna Iosimura, Caio Quini, Carolina Panissa, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Julia Santos, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Marcelo Rodrigues (Marcelinho), Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vilka Beckler]
absent: [Andre Sanches Baliulevicius, Flávio Costa Schechter, Guilherme Mello Santos, Gustavo Bertolino, Luccas Speranzini, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Natasha Barros, Raquel Freitas, Silvio Luiz Gualberto Junior, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-01_novo-ae-credito-e-risco/gemini-ytg7IJBI.md
raw_id: reu-2026-09-01-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Discussão definiu limite de crédito operacional e priorizou ajustes técnicos no fluxo de esteira de propostas.

**Limites de crédito operacional**
Operações de crédito foram limitadas ao teto de 150.000 para atender questões de funding. O sistema requer ajustes técnicos imediatos para integrar esse novo parâmetro de valor máximo.

**Priorização de desenvolvimento**
A equipe definiu o Índice de Qualidade externo e ajustes no produto de crédito adicional como prioridades críticas. O planejamento segue critério de impacto versus capacidade operacional.

## Detalhes

- **Abertura da reunião**: Tatiana Nogueira organizou a pauta do encontro, que inclui a definição do teto de limites operacionais, o estabelecimento de prioridades para os motores de crédito e a discussão sobre a política do garantidor, esta última possivelmente tratada em reunião separada.
  - **Teto de limites operacionais**: Lilian Celeguim comunicou que, devido a uma decisão estratégica relacionada a questões de funding, as operações de crédito agora possuem um teto máximo de 150.000,00, valor que já contempla todos os custos incidentes.
  - **Implementação da trava no sistema**: Discutiu-se a necessidade de implementar travas sistêmicas no motor de cálculo e na calculadora de crédito, pois o sistema atual permite que propostas superiores a 150.000,00 avancem sem restrições, o que diverge da diretriz de funding.
  - **Jornada do cliente e contraproposta**: Tatiana Nogueira e Lilian Celeguim avaliaram a melhor forma de comunicar o teto ao cliente, considerando que exibir uma negativa imediata no formulário de leads (lead form) pode prejudicar a experiência, sugerindo que, em vez de um bloqueio, o sistema ofereça uma contraproposta de 150.000,00 quando o valor solicitado exceder o limite.
  - **Arquitetura atual versus nova**: Gustavo De Paschoa Nolasco De Castro pontuou a dificuldade de transição entre a arquitetura atual e a nova, destacando a necessidade de alinhar onde o cálculo do limite é realizado e como as informações são processadas para evitar erros na política de análise.
  - **Consideração de custos no cálculo**: Felipe Lopes Cuore e outros participantes enfatizaram que, no início da jornada, o sistema não possui todos os dados de custos (taxas, Detran, IOF) para calcular o valor final preciso, o que levanta a questão sobre se o cliente deveria seguir para uma "gray zone" onde a mesa comercial interviria para ajustar os valores.
  - **Regras de valor máximo no sistema**: Houve uma investigação sobre se o sistema já possui travas de valor. Foi observado que o formulário de leads talvez apresente um limite visual, mas que ele não está devidamente configurado ou parametrizado para impedir propostas que, somadas aos custos, excedam os 150.000,00.
  - **Inexistência de exceções**: Foi confirmado por Lilian Celeguim que não existem exceções para o limite de 150.000,00, reforçando que a regra é mandatória por questões de funding e deve ser respeitada em todos os fluxos.
  - **Fluxo de formalização e crédito**: Discutiu-se que, caso o valor exceda o teto, a proposta deve ser encaminhada para uma análise manual ou para que o comercial entre em contato com o cliente, evitando o cancelamento automático e tentando a retenção do lead.
  - **Cálculo do valor liberado**: Gustavo De Paschoa Nolasco De Castro, Ronaldo Dias e Eduardo Costa debateram que o valor a ser liberado depende de diversos fatores (Pricing, débitos, IQ), e a necessidade de que esses custos sejam integrados à calculadora de crédito para que o motor retorne um limite condizente com a realidade financeira.
  - **Análise de volume de contratos**: Felipe Lopes Cuore apresentou dados desde o dia 14/07, indicando que houve 9 contratos pagos acima de 150.000,00 e 93 entre 100.000,00 e 149.000,00, demonstrando que, embora o volume seja baixo, a regra é necessária para conformidade.
  - **Aprovação automática e limites**: Julia Santos esclareceu que, atualmente, a aprovação automática via crédito é restrita a 120.000,00 para renda fixa e 100.000,00 para renda instável, sendo que valores acima disso deveriam passar por análise manual, o que não tem ocorrido corretamente por falta de um "max ticket" na política de crédito.
  - **Solução técnica consensuada**: Chegou-se ao consenso de que a equipe de Pricing, representada por Eduardo Costa, deve ajustar o parâmetro de "max ticket" para atuar como limitador, integrando-o às regras de crédito e garantindo que o valor final respeite o teto de 150.000,00.
  - **Processos de implementação**: Fernando Guimaraes De Andrade Ferreira Dos Santos e Renan Santos destacaram que o Pricing precisa primeiro aceitar e processar o "max ticket" para evitar conflitos na implementação da nova política de crédito.
  - **Ajustes na esteira antiga**: Lilian Celeguim pontuou que o ajuste não deve ser limitado apenas à nova arquitetura, mas também aplicado à esteira antiga para evitar que operações acima do teto sejam aprovadas manualmente ou sistemicamente sem controle.
  - **Impacto no produto Topup**: Rodrigo Silva De Carvalho levantou a questão sobre como a trava de 150.000,00 afetará o produto Topup, ressaltando que a pré-análise precisa considerar os mesmos cálculos de limite para não oferecer valores incompatíveis aos clientes.
  - **Portal de Priorização**: Fernando Guimaraes De Andrade Ferreira Dos Santos apresentou o novo portal de priorização de chamados e sprints, onde itens como a regra de IQ e a captura de documentoscopia estão listados, explicando que a decisão segue o critério de impacto versus capacidade de execução.
  - **Prioridades para a Sprint**: Ficou definido que a regra do IQ externo é a maior prioridade. O item referente ao Topup (ajuste na pré-análise para buscar pré-aprovados do RDA) também foi priorizado para garantir que o lançamento ocorra conforme planejado, enquanto outros temas, como B2B, podem ser postergados se necessário.
  - **Testes de qualidade**: Tatiana Nogueira solicitou que, antes da subida em produção, seja realizado um teste completo na nova arquitetura, incluindo a validação da política de crédito e das informações de CCB, para evitar falhas no roll-out.
  - **Validação de política com Dumazuk**: Tatiana Nogueira planeja entrar em contato com Dumazuk para verificar se eles podem realizar um trabalho de validação da política, visando garantir que tudo esteja devidamente revisado.
  - **Definição do roteiro de prioridades**: Tatiana Nogueira resume a ordem das atividades, estabelecendo que o IQ externo será a primeira etapa, seguido pela PQ, dois passos de formalização — sendo um deles a vistoria — e, por fim, o B2B. Tatiana Nogueira indica que solicitará o auxílio de Felipe Lopes Cuore em um momento posterior para ajudar na organização dessas tarefas, pois o sistema de visualização ainda estava sendo ajustado.
  - **Fluxo de garantidor e motores**: Tatiana Nogueira programa uma agenda separada para tratar do assunto do garantidor, com o objetivo de verificar se existem demandas relacionadas a motores e analisar o fluxo de trabalho que já foi mapeado por Bruna.
  - **Encerramento e próximos passos**: Fernando Guimaraes De Andrade Ferreira Dos Santos confirma que deixará o trabalho preparado para o dia seguinte. Tatiana Nogueira se compromete a chamar Fernando Guimaraes De Andrade Ferreira Dos Santos em um momento breve para auxiliarem na priorização das atividades, após o que a reunião é encerrada pelos participantes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Yg8Z4CiJx3eb3fV6-G52DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
