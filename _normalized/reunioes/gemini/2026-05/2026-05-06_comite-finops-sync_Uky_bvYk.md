---
title: Comitê FinOps - Sync
date: 2026-05-06
datetime_madrid: "2026-05-06 17:08"
datetime_brt: "2026-05-06 12:08"
source: gemini-meet-notes
drive_id: 1r2DRKsyjY0jBID8SAMXzcFco5CatnIOmzPFUky_bvYk
drive_url: "https://docs.google.com/document/d/1r2DRKsyjY0jBID8SAMXzcFco5CatnIOmzPFUky_bvYk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: marina.vital@creditas.com.br
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Aurelio Saraiva, Carlos Henrique Esquinelato, Chinnon Santos, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Foundation Tribe, Hithalo Da Silva Borges, Igor Oliveira, Jefferson Schwantes, Jessica Bazilio, Jonattas Pedroso, Julia Chiba, Julia Franco Grimaldi, Lucas Oliveira Bispo, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Matheus Albarello, Paulo Henrique Amorim, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Filippelli, Renato Rodrigo Chinaglia, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sathya Quatrina, Sergio Orugian Scudelari Telles, Thyago Ranzula Nemeth, Victor De Macedo Leme, Victor Valar, Willian Dos Reis]
absent: [Felipe Dias, Fernanda Romano Teixo, Idamar Bochnia, Ivan Domingos Francisco, Leandro Varella Tocachelis, Leandro Zacarias, Renato Zannon, augusto.ikuta@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-06_comite-finops-sync/gemini-Uky_bvYk.md
raw_id: reu-2026-05-06-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

O comitê revisou métricas de faturamento AWS, otimizou recursos de instâncias spot e planejou reduções no DataDog.

**Análise de faturamento AWS**
O faturamento bruto da AWS teve redução de 4 por cento devido ao calendário. A equipe identificou Redshift e EC2 como os principais custos atuais.

**Otimização de custos técnicos**
Decidiu-se que a equipe Foundation governará a adoção de instâncias spot para ambientes não produtivos. O objetivo é alcançar economia de 25 mil dólares mensais.

**Eficiência em ferramentas DataDog**
O custo do DataDog foi reduzido para 51 mil dólares através de novas amostragens. A prioridade é otimizar logs e APM para atingir a meta orçamentária.

## Detalhes

- **Orientações Gerais e Canais de Comunicação**: O comitê iniciou com orientações gerais, incluindo a menção de que o canal de Slack \*Techcloud Fopsis Releases\* é usado para avisos, gravações e recomendações. Além disso, foi reforçado o uso de uma \*label\* específica no JIRA para rastrear tarefas de redução e a necessidade de atualizar a planilha de sumarização, que é a fonte da verdade para acompanhar a meta de redução. Os participantes podem acompanhar todas as tarefas por meio do dashboard de eficiência de custos, e os dados apresentados são oriundos do Datadog Cloud Cost Management, ao qual todos têm acesso.
  - **Análise do Faturamento da AWS em Abril**: O faturamento bruto da AWS em abril fechou em 577 mil, sem considerar o \*marketplace\*. Houve uma redução de $23 mil em comparação com março, o que representa uma variação percentual de aproximadamente 4%. Essa redução é atribuída principalmente à diferença no calendário (abril teve 30 dias, março teve 31) e não necessariamente a ações de redução executadas.
  - **Visão de Custos por Organization e Conta**: A \*organization\* Fintec teve um custo de $523 mil (redução de 4% em relação a março), e a SCD teve um custo de $53 mil, também com redução. As três contas com maior custo foram: \*Facil\* ($227K), \*Creditas Prod\* ($105K) e \*Organization\* ($90K), e todas apresentaram redução, embora influenciada pela variação do calendário.
  - **Análise de Custos por Serviço da AWS**: Em relação aos serviços, o Redshift lidera os custos ($161 mil), seguido pelo EC2. O custo do Redshift envolve reservas de instâncias e uso de escalabilidade de concorrência (\*ondemand\*). Um ponto de atenção no EC2 é que 87% do custo (cerca de $107 mil) é de instâncias \*on demand\*, enquanto apenas 13% é \*spot\*.
  - **Otimização do Uso de Instâncias Spot no EC2**: Foi identificado que apenas 21% do ambiente \*staging\* utiliza instâncias \*spot\*, o que sugere um ponto de atenção para otimização. O alvo ideal para ambientes não produtivos é próximo de 100% \*spot\*, e para ambientes transacionais em produção, a busca é por uma proporção de 50/50. Foi discutida a transição para um modelo em que o Foundation governe o uso de \*spot\*.
  - **Discussão sobre Governança e Engajamento em Otimização de Custos**: Foi levantado que a baixa adoção de instâncias \*spot\* pela engenharia se deve à falta de tempo e à complexidade das configurações existentes. A proposta de tornar o Foundation mais opinativo e simplificar a interface está alinhada com a necessidade de aliviar essa carga operacional das pessoas desenvolvedoras. O objetivo de ter 100% \*spot\* em ambientes não produtivos e 50% em produção pode gerar uma economia efetiva de $25.000 por mês, o que representa 50% da meta de custo anual.
  - **Revisão de Serviços Específicos da AWS (EKS e ElastiCache)**: Foi mencionado o custo de suporte estendido do EKS, adquirido no final de março, com trabalho em andamento para a atualização dos \*clusters\*. Há 147 \*clusters\* de ElastiCache que precisam ser atualizados para evitar o custo de suporte estendido, que hoje representa $4.000 por mês. O Foundation irá reforçar a comunicação e planeja criar \*Pull Requests\* (PRs) para auxiliar as pessoas desenvolvedoras nos \*upgrades\* do ElastiCache.
  - **Visão de Custos por Tribe e Rateio**: Data e Foundation são as tribos com os maiores custos ($308 mil e $82 mil, respectivamente). A tribo \*Insurance\* é a maior entre as outras dez, com $71 mil, sendo que esse custo inclui processamento de dados devido a um \*datalake\* próprio. Foundation está estruturando um rateio de custos de serviços como EC2 e S3 entre as outras tribos.
  - **Foco no Custo da Tribe Data**: Os três serviços de maior custo em Data são Redshift ($161K), S3 e RDS. O Redshift ainda tem $65K em uso de \*concurrency scaling\* (\*cluster on demand\*), e há potencial para aumentar as instâncias reservadas para reduzir esse custo. Foi confirmada uma redução no custo do Redshift relacionada a uma ação no Quicksight, alterando agendamentos de \*direct query\* para uso do SPICE.
  - **Foco no Custo da Tribe Foundation e Otimização de Logs**: O custo de Foundation está concentrado no EKS ($57K), incluindo $3.2K de suporte estendido. Houve uma redução significativa de 40% no custo do S3 em relação a março, economizando $8.2K em \*requests\* \*put object\* para o \*bucket\* que armazena os \*logs\* do Datadog, por meio da otimização do tamanho dos arquivos enviados.
  - **Análise de Desperdício em Microsserviços (Kubernetes)**: Foi apresentada uma nova visão sobre microsserviços no \*cluster\* de produção Fintec Pro, indicando um total de $22 mil em gastos com Kubernetes. Quase metade do custo total é desperdício (\*idle cost\*) em \*workloads\* que reservam CPU e memória, mas não utilizam esses recursos, totalizando $10 mil em desperdício. Os top 10 microsserviços com maior desperdício não estão usando automação de escala (\*perfect scale\*), mas sim HPA, o que leva à reserva de recursos não utilizados.
  - **Progresso da Meta de Redução de Custos**: Foram registradas ações finalizadas, como a desativação de instâncias RDS e a otimização de logs do Open Telemetry (DataDog), que gerou um \*saving\* parcial de $4.000 em abril e deve gerar $9.000 mensais em maio. O faturamento reduzido total mensal é de $13 mil, faltando $42 mil para atingir a meta de 10% de redução ($55 mil).
  - **Insights sobre Custos do DataDog**: O DataDog é a segunda ferramenta mais cara da empresa, ficando atrás apenas da AWS. O custo está acima do \*baseline\* contratado de $48 mil, tendo chegado a cerca de $70 mil mensais. Medidas tomadas por Foundation, como a aplicação de \*samplings\*, reduziram o consumo de $60 mil para $51 mil em abril.
  - **Identificação dos Principais Consumos do DataDog**: Os principais consumos são Logs, APM Span e Custom APM Host. Os logs do API Gateway são o item principal de custo em \*logs\*, sendo um serviço de Foundation. As principais aplicações em APM são \*Whatsapp border\* e \*Conversations\*.
  - **Ações Prioritárias para Redução de Custos no DataDog**: As ações prioritárias incluem melhorar filtros de logs no API Gateway e otimizar \*sampling\* em APM para \*Whatsapp border\* e \*Conversations\*. O objetivo é reduzir o consumo de \*logs\* em 16% e de APM em 31%, visando atingir e, idealmente, ficar abaixo do \*baseline\* de $48 mil. Foi reiterado que o risco de ineficiência é o aumento do orçamento para o próximo ciclo, enquanto a eficiência pode gerar um \*baseline\* menor na renovação, prevista para novembro.
  - **Reforço de Pedidos e Acompanhamento de Ações**: Foi solicitado que os times continuem adicionando as ações de otimização na planilha de \*tracking\* e que usem a \*label\* correta nos cards do JIRA para acompanhamento de status. Foi destacado que o custo de \*Insurance\* é alto devido à arquitetura de aplicações com muito EC2 e SQL Server. O Foundation se colocou à disposição para realizar \*drill downs\* em tribos específicas, como Infosec, para ajudar a encontrar oportunidades e capacitar os times na gestão de custos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kyJmrqUlaCQG-R2w7lorDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
