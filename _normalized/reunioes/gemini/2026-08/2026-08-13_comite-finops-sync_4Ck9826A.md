---
title: Comitê FinOps - Sync
date: 2026-08-13
datetime_madrid: "2026-08-13 17:59"
datetime_brt: "2026-08-13 12:59"
source: gemini-meet-notes
drive_id: 1qWWh0c5chkHZ-teishpIxosTNSD-mDMvhIq4Ck9826A
drive_url: "https://docs.google.com/document/d/1qWWh0c5chkHZ-teishpIxosTNSD-mDMvhIq4Ck9826A/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Chinnon Santos, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Felipe Streese Evangelista, Foundation Tribe, Giovanna Almeida Sousa, Igor Oliveira, Jefferson Schwantes, Jessica Bazilio, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Zacarias, Manoel Jose De Freitas Neto, Marina Vital, Mateus Malvar, Matheus Albarello, Olívia Gabardo, Paulo Henrique Amorim, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Renato Zannon, Rodrigo Silva De Carvalho, Ronaldo Dias, Sathya Quatrina, Thyago Ranzula Nemeth, Victor De Macedo Leme, Victor Valar, Vinicius Rodrigues, Willian Dos Reis]
absent: [Alexandre Keller Albalustro, Aurelio Saraiva, Carlos Henrique Esquinelato, Felipe Dias, Fernanda Romano Teixo, Idamar Bochnia, Julia Chiba, Leandro Varella Tocachelis]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-13_comite-finops-sync/gemini-4Ck9826A.md
raw_id: reu-2026-08-13-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Reunião definiu nova cadência mensal para o comitê com apresentação de metas financeiras superadas com sucesso.

**Mudança na cadência mensal**
A frequência das reuniões de FinOps foi alterada para mensal, visando centralizar o planejamento estratégico e a visibilidade de ações.

**Resultados financeiros de julho**
O faturamento da Amazon Web Services totalizou 557.000 dólares, superando a meta estabelecida com uma economia total de 63.000 dólares.

**Otimizações de infraestrutura técnica**
Ações de limpeza em instâncias, bancos de dados e repositórios órfãos resultaram em reduções significativas nos gastos operacionais.

## Detalhes

- **Mudança na Cadência das Reuniões de FinOps**: Marina Vital comunicou a alteração do formato das reuniões de FinOps de quinzenal para mensal. Este novo modelo integra discussões sobre faturamento, variações de custos, status de ações realizadas no mês anterior e planejamento de metas para o mês subsequente, mantendo o objetivo de promover colaboração e visibilidade.
  - **Diretrizes de Comunicação e Ferramentas**: Marina Vital reforçou a importância da utilização do canal público no Slack para discussões e da aplicação da label "FinOps action item" em cards do Jira para rastreabilidade de custos. Todas as ações de otimização devem ser registradas na planilha de controle da equipe para fins de consolidação.
  - **Análise da Fatura da AWS em Julho**: O faturamento bruto de julho fechou em $557.000, representando uma redução de aproximadamente 4% em relação aos $581.000 de junho, apesar de julho possuir um dia a mais. As reduções foram atribuídas a ações específicas de otimização aplicadas no período.
  - **Desempenho por Organização**: A Creditas Organization totalizou $499.000, com uma redução de 5% na Fintech. A organização da SD apresentou um leve aumento, influenciado por uma anomalia de custos e pela compra de Savings Plans, enquanto a conta da Bank Fácil registrou uma redução de 1,35%.
  - **Análise de Custos por Tribes**: As tribes Data e Foundation permanecem como os maiores centros de custo. Destaca-se a redução de 20% na tribe de Insurance, enquanto a Credit Experience registrou um aumento de 24%, causado por um pico de workload no EMR que durou três dias e já foi corrigido.
  - **Otimização de Custos na Tribe de Data**: Houve uma diminuição consistente no uso de instâncias de Redshift cluster, enquanto o uso de Redshift Serverless aumentou. No S3, um aumento de 5% nas operações do bucket Data Lake ocorreu devido a uma recomendação de migração de arquivos para tiers mais frios, gerando custos de transição, mas o processo já foi ajustado. No RDS, houve economia devido à eliminação de snapshots manuais e à atualização de versões.
  - **Otimização de Custos na Tribe de Foundation**: Os custos de EC2 e EKS subiram 4% devido a variações em famílias de instâncias spot e volumes GP3. No S3, houve uma diminuição de 61% em comparação com junho, quando um evento de ciclo de vida gerou custos elevados de transição que não se repetiram em julho. A equipe continua estudando a otimização de tamanhos de instâncias e o uso de instâncias spot.
  - **Principais Drivers de Custo**: GuardDuty, ElastiCache, QuickSight e SageMaker apresentaram variações positivas nos custos. Especificamente no SageMaker, houve um aumento de 16% devido à duplicação do tamanho da instância, ponto que Adriano Goncalves Da Silva confirmou estar sob investigação pela equipe.
  - **Impacto da Infraestrutura na Minuto e Logs**: A implementação de um endpoint para o S3 na conta da Minuto eliminou o tráfego via NAT Gateway, resultando em uma redução de custos de aproximadamente $12.000. Adicionalmente, reduções no S3 foram obtidas ao desabilitar pipelines de logs em staging e ajustar políticas de expiração de dados.
  - **Ações Concluídas em Julho**: Com o suporte da ferramenta Level 4, foram finalizadas diversas ações, incluindo a exclusão de instâncias e volumes ociosos, remoção de endpoints do Glue, ajustes em políticas de scan do Inspector, deleção de snapshots manuais e atualizações de banco de dados. Essas ações geraram uma economia recorrente de $3.500 por mês.
  - **Iniciativas em Andamento**: A equipe está automatizando atualizações de versões de PostgreSQL e Redis para eliminar custos de suporte estendido. Marina Vital explicou que o processo envolve a criação automática de pull requests e snapshots preventivos, com prioridade para ambientes de staging antes de avançar para produção, visando reduzir a carga operacional da engenharia.
  - **Resultados da Meta de Redução**: A meta estabelecida era uma redução mensal de aproximadamente $56.000. Com as ações de otimização e limpeza de recursos executadas em julho, a equipe atingiu uma economia total de cerca de $63.000, alcançando 113% da meta prevista.
  - **Procedimentos de Registro de Ações**: Julia Franco Grimaldi enfatizou que a planilha de ações é a fonte central de dados para as reuniões do comitê. Todas as equipes devem garantir que ações realizadas ou em andamento estejam devidamente documentadas na planilha e vinculadas aos cards do Jira com a label apropriada.
  - **Identificação de Recursos Ociosos**: Ronaldo Dias informou a desativação de dois bancos RDS não utilizados, contribuindo para a redução de custos. Marina Vital e Giovanna Almeida Sousa destacaram a importância de revisar repositórios e recursos órfãos, mencionando que 18 repositórios de código que não estavam mais em uso já foram identificados e estão passando por processos de cleanup.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sA4U-wplXzCBIQ0UsWh9DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
