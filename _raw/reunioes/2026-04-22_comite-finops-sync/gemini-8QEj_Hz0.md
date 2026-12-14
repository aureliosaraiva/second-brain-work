# ð Observações  

 abr. 22, 2026

## Comitê FinOps - Sync

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) <daniela.borges@creditas.com> [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [~~Augusto Ikuta~~](mailto:augusto.ikuta@creditas.com) [~~Lucas Oliveira Bispo~~](mailto:lucas.bispo@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Sergio Orugian Scudelari Telles~~](mailto:sergio.telles@creditas.com) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Douglas Oliveira Apolinario~~](mailto:douglas.apolinario@creditas.com) [~~Leandro Mendes Ferreira~~](mailto:leandro.ferreira@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Bel Reis~~](mailto:isabel.reis@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=a3N2cmpydmh1ODJ0a2EwbXJqaWxoNjhiNXJfMjAyNjA0MjJUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Gravação](https://drive.google.com/file/d/15NkzZWYkMXAdOwwIR06S-I6wcxTCh7FZ/view?usp=drive_web) 

  
  

### Resumo

Revisão de oportunidades de infraestrutura, atualizações de status de economia e consolidação de custos de plataforma.  
  
**Oportunidades de Otimização**  
Ajustes de CPU e memória em instâncias de produção oferecem economias significativas. Identificação de recursos ociosos permite redução de custos operacionais mensais.  
  
**Ações e Upgrades Técnicos**  
Atualizações de versões do ElastiCache e EKS estão em progresso. A otimização da configuração de logs reduziu custos operacionais em 9600 dólares.  
  
**Governança e Rateio**  
Adoção de planilha centralizada garante visibilidade das economias. Iniciativa de rateio de custos de plataforma aumentará transparência entre as áreas.

  
  

### Próximas etapas

  - \[Marina Vital\] Contatar Felipe Dias: Fazer contato com Felipe Dias. Discutir ajuste de requisição CPU e memória para deployment préq é consignado.
  - \[Julia Franco Grimaldi\] Comunicar Upgrade: Enviar comunicado no canal Finops. Reforçar necessidade de upgrade de versão do ElastiCache.

  
  

### Detalhes

  - **Introdução e Orientações Gerais**: Julia Franco Grimaldi iniciou o comitê FINOPS, delineando os tópicos a serem abordados, incluindo oportunidades mapeadas, insights de custos, ações em andamento e finalizadas. Foi reforçada a existência de um canal Slack para atualizações, a necessidade de usar a \*label\* FINOPS no Jira para acompanhamento, e a importância da planilha de sumarização como "fonte da verdade" para todas as ações e reduções de custo.
  - **Oportunidades Mapeadas na Infraestrutura**: Foram identificadas oportunidades de economia na infraestrutura com foco em ajustes de CPU e memória no \*namespace\* CUB System Fintech Prod, que está sob a responsabilidade da \*foundation\*. Outras oportunidades incluem a deleção de instâncias RDS e a remoção de volumes EBS não utilizados, com um \*saving\* total estimado de 7k por mês para essas iniciativas.
  - **\*\*Oportunidades de \*Deployment\* no Cluster de Produção (Tribe Data Engineering)\*\***: Marina Vital destacou um \*deployment\* específico da \*Tribe Data Engineering\* que está requisitando grandes quantidades de CPU e memória (três \*cores\* e 8.5 de memória), mas cujo uso real está significativamente abaixo do solicitado. Foi demonstrado, usando dados do CCM (Cloud Cost Management), que o uso real da API durante um mês não chega perto do que está sendo requisitado, indicando uma oportunidade de ajuste de recursos.
  - **\*\*Identificação do \*Owner\* do Deployment\*\***: Foi discutida a identificação do responsável pelo \*deployment\* 'préq é consignado', que estava inicialmente associado à \*Tribe Data Engineering\*, mas o \*owner\* não foi reconhecido por Leandro Varella Tocachelis. Após a verificação, foi confirmado que o \*deployment\* está classificado sob a \*squad\* de \*machine learning\* (MLE) e foi criado por Felipe Dias, o qual será contatado por Marina Vital para analisar o ajuste de recursos.
  - **Insights de Custo de ElastiCache Sem Uso**: Julia Franco Grimaldi e Marina Vital compartilharam um \*insight\* do CCM sobre instâncias de ElastiCache sem utilização, resultando em um possível \*saving\* de quase $500 por mês. Embora o CCM recomende a exclusão com base na métrica de \*requests\* zeradas, a necessidade de análise foi ressaltada, pois não significa que os caches estão, de fato, sem utilização.
  - **Alinhamento sobre o Upgrade de Versão do ElastiCache**: Marina Vital informou que foi lançado um comunicado e que a planilha de \*caches\* foi atualizada com as versões, visando impedir que novas versões do Creditas subam \*caches\* em versões inferiores a sete. Foi reforçada a necessidade de os times atualizarem o manifesto para a versão 7 ou 7.01, e Julia Franco Grimaldi emitirá um comunicado adicional no canal FINOPS para reforçar o \*upgrade\* de versão.
  - **Ações em Andamento - Upgrade de ElastiCache, Sky Zero e EKS**: Três iniciativas estão em andamento: o \*upgrade\* do ElastiCache, com acompanhamento de economia junto ao time de \*data engineering\*; a \*spike\* Sky Zero, que visa desligar \*workloads\* não críticos nos finais de semana e madrugadas no ambiente \*staging\* para validar economias; e o \*upgrade\* de versão do EKS, que tem o objetivo de eliminar o custo de $350 por mês por \*cluster\* de suporte estendido, com foco na atualização de componentes e pré-requisitos para subir da versão 132 para 134.
  - **Ações Finalizadas - OTel Collector Logs**: Uma ação concluída foi a atualização da configuração de \*logs\* do OTel Collector, que estava exportando lotes pequenos e gerando muitas chamadas PUT Object na API do S3. A atualização da configuração resultou em uma redução de custo mensal estimada em $9.600 a partir de maio, devido à queda do custo de operação de $400 para cerca de $150 por dia.
  - **Ações Finalizadas - Desativação de Serviços e Ajustes de Recursos**: Outras ações finalizadas incluíram a desativação do Security Hub e Inspector no ambiente \*staging\*. A exclusão de quatro das cinco instâncias RDS mais onerosas rendeu um \*saving\* mensal de $1.114. Além disso, o ajuste de recursos de CPU e memória no \*cubicista\* (ambiente \*staging\*) foi concluído, resultando em um \*saving\* mensal de $210.
  - **Projeção de Economia e Necessidade de Tracking**: A economia total mensal projetada, incluindo ações finalizadas e em andamento (excluindo o ElastiCache), é de, no mínimo, $10.000, com uma estimativa total de quase $200.000 anuais. Marina Vital reforçou a importância de todas as \*tribes\* adicionarem suas ações na planilha, pois o \*dashboard\* de acompanhamento baseado na \*label\* Finops Action Item não reflete as tarefas de outros times além de \*data\* e \*foundation\*.
  - **Proposta de Rateio de Custos de Plataforma**: Jefferson Schwantes compartilhou que está em andamento uma proposta de \*showback\* para ratear os custos de plataforma (data e foundation) entre as demais \*tribes\*. Esta iniciativa, que usa um recurso do Datadog, visa dar mais visibilidade ao rateio desses custos, sem impactar o orçamento ou centro de custo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BYw9zZ8COe1E5WGQc-2TDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis