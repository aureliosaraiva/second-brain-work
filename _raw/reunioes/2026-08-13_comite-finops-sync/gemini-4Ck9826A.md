# **ð Observações**  

 ago. 13, 2026

## **Comitê FinOps - Sync**

convidado <pedro.correia@creditas.com> <augusto.ikuta@creditas.com> [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) <rodrigo.fidelles@creditas.com> [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) <daniela.borges@creditas.com> [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) <fabio.sonehara@creditas.com> [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [~~Alexandre Keller Albalustro~~](mailto:alexandre.keller@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Carlos Henrique Esquinelato~~](mailto:carlos.esquinelato@creditas.com) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com) [~~Leandro Varella Tocachelis~~](mailto:leandro.tocachelis@creditas.com) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=dWNzZjluNnRyYjlmMG1lcmZwaGFiYmpvNjRfMjAyNjA4MTJUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) [Anotações do Gemini](https://docs.google.com/document/d/1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg/edit?usp=meet_tnfm_calendar)

Registros da reunião [Gravação](https://drive.google.com/file/d/1tvqLh5wp32O6KpDlAeJaWgpN1uNM_6xZ/view?usp=drive_web) 

  
  

### **Resumo**

Reunião definiu nova cadência mensal para o comitê com apresentação de metas financeiras superadas com sucesso.  
  
**Mudança na cadência mensal**  
A frequência das reuniões de FinOps foi alterada para mensal, visando centralizar o planejamento estratégico e a visibilidade de ações.  
  
**Resultados financeiros de julho**  
O faturamento da Amazon Web Services totalizou 557.000 dólares, superando a meta estabelecida com uma economia total de 63.000 dólares.  
  
**Otimizações de infraestrutura técnica**  
Ações de limpeza em instâncias, bancos de dados e repositórios órfãos resultaram em reduções significativas nos gastos operacionais.

  
  

### **Próximas etapas**

  - \[Time de DBRE\] Atualizar Redis: Executar atualizações de versão do Redis em ambientes de produção. Comunicar os times antes do rollout automático e revisar as solicitações de pull abertas para garantir a compatibilidade.
  - \[Adriano Goncalves Da Silva\] Investigar SageMaker: Investigar a troca de instâncias no SageMaker que causou o aumento de custos. Validar se o novo tamanho de instância é necessário para o workload.
  - \[The group\] Compartilhar Ações: Compartilhar ações de redução de custos realizadas na planilha de ações de FinOps. Adicionar a etiqueta finops action item nos cards do Jira relacionados a otimizações.
  - \[Giovanna Almeida Sousa\] Atualizar Economias: Verificar tickets de desativação de recursos como Redis e Postgres em PSD para atualizar a lista de economias potenciais. Realizar o cleanup dos recursos identificados.

  
  

### **Detalhes**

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