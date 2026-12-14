---
title: Comitê FinOps - Sync
date: 2026-07-22
datetime_madrid: "2026-07-22 16:25"
datetime_brt: "2026-07-22 11:25"
source: gemini-meet-notes
drive_id: 1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg
drive_url: "https://docs.google.com/document/d/1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Aurelio Saraiva, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Felipe Streese Evangelista, Fernanda Romano Teixo, Foundation Tribe, Giovanna Almeida Sousa, Hithalo Da Silva Borges, Igor Oliveira, Ivan Domingos Francisco, Jefferson Schwantes, Jessica Bazilio, Jonattas Pedroso, Julia Chiba, Julia Franco Grimaldi, Leandro Varella Tocachelis, Maiara Silva De Oliveira, Marina Vital, Mateus Malvar, Matheus Albarello, Olívia Gabardo, Paulo Henrique Amorim, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sathya Quatrina, Thyago Ranzula Nemeth, Victor De Macedo Leme, Victor Valar, Vinicius Rodrigues, Willian Dos Reis]
absent: [Chinnon Santos, Felipe Dias, Idamar Bochnia, Leandro Zacarias, Lucas Oliveira Bispo, Manoel Jose De Freitas Neto, Rafael Leonardo, Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-22_comite-finops-sync/gemini-hqjljvKg.md
raw_id: reu-2026-07-22-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

O comitê revisou gastos com ferramentas e nuvem enquanto consolidou estratégias de otimização financeira e custos.

**Revisão e governança financeira**
O grupo questionou o custo do Pipefy e alterou a frequência das reuniões do comitê para mensal. A rastreabilidade de custos será reforçada via marcações específicas no sistema.

**Otimizações na nuvem**
Foram identificadas economias significativas através de políticas de ciclo de vida em armazenamento e migrações de bancos de dados. Instâncias ociosas e endpoints desnecessários foram removidos para reduzir gastos.

**Monitoramento e ferramentas**
O uso de amostragem de logs reduziu despesas no Datadog. A adoção da ferramenta Level 4 demonstrou eficácia ao proporcionar visibilidade direta e economia mensal.

## Detalhes

- **Discussão sobre o Pipefy**: Ingrid Rosselis questionou o custo de 300.000 relacionado ao uso do Pipefy, expressando incerteza sobre a finalidade da ferramenta e se ela atua como um CRM ou uma solução de workflow sem código. Evandro Chimatti de Camargo, Hudson Douglas Pereira e Jeferson Silva (Jef) também compartilharam a percepção inicial de que o Pipefy era uma ferramenta de CRM, mencionando que a empresa parece ter pivotado para IA. Ingrid Rosselis e Evandro Chimatti de Camargo destacaram que o custo de 300.000 é significativo, especialmente em comparação com a conta da AWS, que atingiu 800.000. Ingrid Rosselis comprometeu-se a investigar a finalidade da ferramenta para entender a necessidade de suporte.
  - **Início do Comitê de FINOPS e Alterações Logísticas**: Julia Franco Grimaldi iniciou o comitê, estabelecendo o objetivo de discutir o mês de julho, ações de redução de custos e oportunidades. Foi anunciado que a frequência das reuniões será alterada de quinzenal para mensal a partir de agosto, com o objetivo de melhorar a participação, sendo o canal do Slack o meio de comunicação para atualizações intermediárias. A importância do uso da label no Gira para rastreamento de ações de redução de custos e a utilização da planilha de sumarização como fonte da verdade foram reforçadas.
  - **Oportunidades de Redução de Custos na AWS**: Julia Franco Grimaldi detalhou oportunidades mapeadas, incluindo a implementação de uma política de ciclo de vida em 20 buckets da Bank Fácil para expirar versões antigas de objetos, gerando uma economia estimada de 5.000 mensais. Adicionalmente, será aplicada uma política de ciclo de vida no bucket do Data Lake, movimentando 85% dos objetos para um armazenamento mais frio, com economia estimada de 1.000 mensais. Também está em curso o upgrade de versão do ElastiCache, que gera um custo de 3.400 mensais por suporte estendido, e a migração de um banco de produção de volumes IO1 para GP3, resultando em uma economia prevista de 4.600 mensais.
  - **Ações de Redução de Custos Finalizadas em Julho**: Foram desativadas duas instâncias EC2 e 20 volumes EBS ociosos na Minuto, além de um endpoint do Glue nomeado "test spark", totalizando uma economia de 3.300 mensais. Adicionalmente, foi ajustada a política de varredura do Inspector no ECR para considerar imagens de até 30 dias, gerando uma economia de 944 mensais. Também foi identificada a necessidade de exclusão de 50 workspaces ociosos na Shared Services, sem uso há 48 dias ou mais, cuja economia total será apurada após o dia 1 de agosto devido ao modelo de cobrança.
  - **Relatório de Custos do Datadog**: Hudson Douglas Pereira apresentou os resultados do Datadog, indicando um custo de 36.700 até o dia 15 de julho, em comparação aos 39.500 do mês anterior, representando uma redução de aproximadamente 2.800. Essa economia foi impulsionada pelo amostragem (sampling) de logs, que resultou em uma redução de 2.000, apesar de um aumento de 480 no uso de APM relacionado a GSPAN e 800 em outros produtos. Para otimização contínua, foram implementadas reuniões semanais de custos às sextas-feiras, analisando oportunidades como a redução da amostragem em ambientes não produtivos e o redimensionamento de instâncias (infrahosts) em ambientes de laboratório e staging. O time também passará a adicionar tags automaticamente para melhor rastreamento de métricas customizadas.
  - **Encerramento e Uso da Ferramenta Level 4**: Julia Franco Grimaldi destacou a eficácia da ferramenta Level 4, que já proporcionou uma economia de 8.000 mensais em um período inferior a dois meses de uso. A ferramenta permite visibilidade direta das ações e dos valores economizados baseados na fatura. O comitê foi encerrado, com um apelo aos times para que continuem colaborando nas ações disparadas através do canal dedicado no Slack para viabilizar novas reduções de custo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AipAjJtBQudDBCMAiZHjDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
