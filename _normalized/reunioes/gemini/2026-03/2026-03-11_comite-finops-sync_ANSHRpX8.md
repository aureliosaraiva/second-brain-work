---
title: Comitê FinOps - Sync
date: 2026-03-11
datetime_madrid: "2026-03-11 15:56"
datetime_brt: "2026-03-11 11:56"
source: gemini-meet-notes
drive_id: 1L8NF3jj_uVwxjcP4x_3dZy9iQsNkkDsOSqWANSHRpX8
drive_url: "https://docs.google.com/document/d/1L8NF3jj_uVwxjcP4x_3dZy9iQsNkkDsOSqWANSHRpX8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Aurelio Saraiva, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniela Borges, Daniely Luz Santos, Douglas Oliveira Apolinario, Foundation Tribe, Idamar Bochnia, Igor Oliveira, Ivan Domingos Francisco, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Mendes Ferreira, Leandro Varella Tocachelis, Leandro Zacarias, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Matheus Albarello, Paulo Henrique Amorim, Pedro Correia, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Rodrigo Chinaglia, Renato Zannon, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sergio Orugian Scudelari Telles, Victor Valar]
absent: [Augusto Ikuta, Felipe Dias, Fernanda Romano Teixo, Mirella Rodrigues, Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-11_comite-finops-sync/gemini-ANSHRpX8.md
raw_id: reu-2026-03-11-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Reunião do comitê Finops analisou faturamento AWS de fevereiro com redução de $13.000, detalhando variações de custo por organizações e *tribes* com foco em Data, Foundation, e Credit Experience.

**Faturamento AWS Fevereiro e Estrutura**
O faturamento da AWS em fevereiro foi de $40.000, representando uma diminuição de $13.000 em relação a janeiro, impulsionada pela menor quantidade de dias no mês. As organizações Creditas e Credditas SCD apresentaram variações de custo para menos, de -1.98% e -4%, respectivamente.

**Análise Custos Data e Foundation**
As *tribes* Data e Foundation são responsáveis por 64% do custo total das contas; Data tem maiores custos em Redshift e Foundation apresentou aumento de 121% no S3 devido ao arquivamento de logs do Data Dog. A meta de redução de custos é de $55.000, com $8.000 (14%) já reduzidos por ações finalizadas.

**Investigação Credit Experience e GuardDuty**
A *tribe* Credit Experience teve um aumento de custo de 95% devido a picos de uso de EC2 a partir de 4 de fevereiro, com suspeita de uma mudança no formato de execução de políticas. Foi discutido que o custo do GuardDuty aumentou $700, e a equipe de Infosec está ajustando a configuração para otimizar as proteções.

## Detalhes

- **Apresentação Inicial e Estrutura do Finops**: A reunião do comitê de Finops teve como objetivo apresentar o faturamento do mês anterior, o progresso das reduções de custos e discutir ações finalizadas e orientações gerais. Foi reforçada a existência de um canal no Slack (\*Tech Cloud Finops Releases\*), o uso da \*label\* \`FINOPS action item\` no Jira para rastreamento de cartões relacionados a Finops e uma planilha de sumarização para ações de redução.
  - **Faturamento da AWS em Fevereiro**: O faturamento atual da AWS em fevereiro foi de $540.000, o que representou uma diminuição de -$13.000 em comparação com janeiro. Essa redução foi notada, mas foi atribuída à menor quantidade de dias em fevereiro e não necessariamente a uma ação específica de Finops.
  - **Análise de Custos por Organizações e Contas Membro**: A análise dos custos por contas mostrou que as duas organizações principais (Creditas e Credditas SCD) tiveram variações de custo para menos, com a Creditas Organization variando -1.98% e a Credditas SCD com -4%. As contas com maior contribuição de custo foram Bank Fácil ($212.000), Credit Organization ($84.000) e Prod ($98.000).
  - **Distribuição de Custos por Tribes e Destaques de Variação**: Foi introduzida uma nova visualização para as \*tribes\*, separando os custos de Data e Foundation, que juntas contribuem com aproximadamente 64% do custo total das contas. Foi dado destaque para a \*tribe\* Credit Experience, que apresentou um aumento de custo de 95% referente, possivelmente, ao suporte estendido, cuja validação ficou pendente para o final da reunião.
  - **Análise Detalhada dos Custos das Tribes Data e Foundation**: Em Data, os maiores custos estão em Redshift ($157.000), S3 ($50.000) e RDS ($31.000), com a diminuição no Redshift possivelmente ligada à menor quantidade de dias em fevereiro. Em Foundation, houve um grande aumento de 121% no S3 devido ao arquivo de logs do Data Dog após a mudança para o OpenTelemetry Collector.
  - **Custos por Serviços AWS e Ações de Otimização**: Redshift lidera os custos por serviço, seguido por EC2 ($112.000) e RDS ($77.000). Foi observada uma redução no Quicksite, confirmada como resultado de ações para otimizar licenças, incluindo a atualização para licenças de leitor e exclusão de usuários.
  - **Aumento de Custos em Elastic Cache e S3**: O aumento de 34% no custo do Elastic Cache é devido ao início do pagamento por suporte estendido desde o começo de fevereiro. O aumento de 11% no custo do S3 foi causado por um \*bucket\* que armazena logs do Data Dog, onde a mudança para \*Open Telemetry\* aumentou o custo da operação \`put object\`.
  - **Status da Meta de Redução e Ações Finalizadas**: A meta de redução é de 10% mensal, equivalente a $55.000, com $8.000 (14% da meta) já reduzidos, faltando $47.000 para atingir a meta. Cinco ações foram finalizadas em fevereiro, resultando em uma economia parcial de $90, com uma expectativa de $1.000 de redução mensal a partir de março.
  - **Discussão sobre o Custo do GuardDuty**: Foi discutido que o custo do GuardDuty aumentou $700, refletindo-se na porcentagem de 6%. A equipe de Infosec está realizando um levantamento para configurar o GuardDuty corretamente e verificar quais proteções valem a pena para cada conta, especialmente no que diz respeito aos \*S3 Data Events\*.
  - **Esclarecimento sobre a Captura de Valores de Redução**: A captura de valores exatos de economia para algumas ações, como a desativação de métricas do CloudWatch e a migração de volumes de EBS para GP3, requer mais tempo devido à variação dos custos e à dificuldade de isolar o impacto da ação. Foi notado que a redução do custo do CloudWatch observada em meados do mês é um padrão recorrente de desconto por uso, e não apenas um reflexo das ações de redução.
  - **Importância do Engajamento e Sugestões para o Fórum**: Foi reforçada a importância da participação e do uso das ferramentas de rastreamento (tags, planilha). Foi sugerida a inclusão de uma seção na reunião para análise detalhada (\*drill down\*) dos custos por aplicação nas \*tribes\* que não são de plataforma, visando debater e identificar oportunidades de otimização.
  - **Investigação do Aumento de Custo da Tribe Credit Experience**: Em um exercício prático no CCM, foi analisado o aumento de 95% no custo da \*tribe\* Credit Experience, identificando picos de uso de EC2 a partir de 4 de fevereiro. Suspeita-se que o aumento possa estar ligado a uma mudança no formato de execução de políticas, que agora cria novos \*pods\* para consumir as filas, ou a uma reclassificação de custos do EMR e EC2 que anteriormente estavam em Data.

## Próximos passos

- Adriano Goncalves Da Silva deverá colocar a label FINOPS action item nas tasks referentes (1) à atualização de licença do Quicksite e exclusão de usuários e (2) às ações sobre o Redshift, para que a equipe de Finops consiga acompanhar o status e rastrear o saving de custo.
  - Leandro Varella Tocachelis dará uma olhada com o time de data para ver quem deve estar olhando o Elastic Cache e o suporte estendido.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I8Vu9UPzY7tvA7V_-E-kDxIXOAIIigIgABgFCA&detailid=standa
