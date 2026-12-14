# ð Observações  

 11 de mar. de 2026

## Comitê FinOps - Sync

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Daniela Borges](mailto:daniela.borges@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [~~Augusto Ikuta~~](mailto:augusto.ikuta@creditas.com) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br)

Anexos [Comitê FinOps - Sync](https://www.google.com/calendar/event?eid=NmIxdDBsbW5jNmtlcDl0ZmcwZTlkaXN0bjlfMjAyNjAzMTJUMTcwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) 

Registros da reunião [Gravação](https://drive.google.com/file/d/1X_UUN-n560JuLXZWEPx_A3uzMNb2L5pK/view?usp=drive_web) 

  

### Resumo

Reunião do comitê Finops analisou faturamento AWS de fevereiro com redução de $13.000, detalhando variações de custo por organizações e *tribes* com foco em Data, Foundation, e Credit Experience.  
  
**Faturamento AWS Fevereiro e Estrutura**  
O faturamento da AWS em fevereiro foi de $40.000, representando uma diminuição de $13.000 em relação a janeiro, impulsionada pela menor quantidade de dias no mês. As organizações Creditas e Credditas SCD apresentaram variações de custo para menos, de -1.98% e -4%, respectivamente.  
  
**Análise Custos Data e Foundation**  
As *tribes* Data e Foundation são responsáveis por 64% do custo total das contas; Data tem maiores custos em Redshift e Foundation apresentou aumento de 121% no S3 devido ao arquivamento de logs do Data Dog. A meta de redução de custos é de $55.000, com $8.000 (14%) já reduzidos por ações finalizadas.  
  
**Investigação Credit Experience e GuardDuty**  
A *tribe* Credit Experience teve um aumento de custo de 95% devido a picos de uso de EC2 a partir de 4 de fevereiro, com suspeita de uma mudança no formato de execução de políticas. Foi discutido que o custo do GuardDuty aumentou $700, e a equipe de Infosec está ajustando a configuração para otimizar as proteções.

### Detalhes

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

### Próximas etapas sugeridas

  - Adriano Goncalves Da Silva deverá colocar a label FINOPS action item nas tasks referentes (1) à atualização de licença do Quicksite e exclusão de usuários e (2) às ações sobre o Redshift, para que a equipe de Finops consiga acompanhar o status e rastrear o saving de custo.
  - Leandro Varella Tocachelis dará uma olhada com o time de data para ver quem deve estar olhando o Elastic Cache e o suporte estendido.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I8Vu9UPzY7tvA7V_-E-kDxIXOAIIigIgABgFCA&detailid=standa