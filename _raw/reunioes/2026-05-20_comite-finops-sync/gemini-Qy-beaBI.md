# ð Observações  

 mai. 20, 2026

## Comitê FinOps - Sync

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) <daniela.borges@creditas.com> [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Sone \[Fabio Sonehara\]](mailto:fabio.sonehara@creditas.com) [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [~~augusto.ikuta@creditas.com~~](mailto:augusto.ikuta@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Carlos Henrique Esquinelato~~](mailto:carlos.esquinelato@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Douglas Oliveira Apolinario~~](mailto:douglas.apolinario@creditas.com) [~~Ivan Domingos Francisco~~](mailto:ivan.francisco@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com) [~~Olívia Gabardo~~](mailto:olivia.cruz@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=a3N2cmpydmh1ODJ0a2EwbXJqaWxoNjhiNXJfMjAyNjA1MjBUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?usp=drive_web&tab=t.w8uis1utol2n) [Gravação](https://drive.google.com/file/d/1cH58joJgp5lizmnDihXphoT40DIg4951/view?usp=drive_web) 

  
  

### Resumo

Reunião revisou otimização de custos trimestrais e estratégias para redução de gastos com infraestrutura e serviços.  
  
**Resultados de otimização trimestral**  
O primeiro trimestre gerou economia de 7.000 dólares mensais através de atualizações em bancos de dados e desativação de clusters. A equipe validou a necessidade de ajustes em recursos ociosos de microserviços.  
  
**Desafios em custos e serviços**  
Custos do Amazon Bedrock aumentaram para 270 dólares diários devido ao uso do modelo Claude 3.5 Sonnet. A equipe priorizará a migração de instâncias para Spot em ambientes de staging.  
  
**Estratégias de observabilidade e cultura**  
Custos do Data Dog atingiram 54.000 dólares e novas amostragens de logs serão implementadas para reduzir despesas. O comitê reforçou a integração entre FinOps e o programa KLO.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[O grupo\] Preencher Planilha FINOPS: Adicionar todas as ações de otimização na planilha de acompanhamento. Registrar os detalhes das iniciativas aplicadas para facilitar a sumarização.
  - \[O grupo\] Adicionar Label Gira: Incluir a etiqueta final section item nos cartões do Gira referentes a ações de redução ou otimização. Utilizar essa marcação para rastreamento e atualização de status no painel de controle.
  - \[O grupo\] Revisar Recursos Ociosos: Analisar a lista de volumes EBS e instâncias RDS sem uso enviada na planilha. Confirmar a viabilidade da exclusão para permitir a redução de custos na fatura.
  - \[Joseph Lopes\] Avaliar LLM Observability: Entrar em contato com o time de MLE para confirmar o uso da funcionalidade de observabilidade de modelos de linguagem. Decidir sobre a remoção do acesso ou a inclusão contratual baseada na necessidade atual.
  - \[Marina Vital\] Discutir Custos Bedrock: Levar a discussão sobre o aumento dos custos do serviço Bedrock para o time de AI Factory e MLE. Buscar oportunidades de otimização ou escolha de modelos mais eficientes para conter o avanço das despesas.
  - \[Adriano Goncalves Da Silva\] Atualizar Upgrade RDS: Fornecer detalhes sobre o plano de atualização para os bancos de dados RDS que estão em suporte estendido. Comunicar o cronograma para que a equipe tenha visibilidade.
  - \[O grupo\] Aplicar Atualizações Elasticache: Revisar e realizar o merge das pull requests abertas para a atualização dos clusters Redis. Garantir a aplicação das mudanças durante a janela de manutenção para evitar custos de suporte estendido.
  - \[O grupo\] Definir Estratégia Elasticache: Alinhar com o time de Data a estratégia de atualização para os clusters Elasticache que não são gerenciados pelo Creditas. Estabelecer o plano de ação para reduzir a dependência de suporte estendido nesses recursos.

  
  

### Detalhes

  - **Introdução e Ferramentas**: Marina Vital deu início à reunião, destacando o objetivo de revisar o primeiro trimestre e discutir atualizações e ações de otimização de custos. Participantes foram orientados a utilizar o canal no Slack para dúvidas, adicionar a etiqueta "FinOps Action Item" em cards no Gira para rastreamento, e acessar a plataforma de Cloud Cost Management para visibilidade detalhada dos custos.
  - **Recapitulação do Primeiro Trimestre**: A equipe revisou os resultados de janeiro a março de 2026, período no qual dez ações foram concluídas, resultando em uma economia parcial de quase $7.000 mensais e $78.000 ao ano, contribuindo para a meta de redução de 10% na fatura da Amazon Web Services ([00:02:54](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.a49v4wpudfzu)).
  - **Ações de Otimização Concluídas**: Diversas medidas foram implementadas para reduzir custos, incluindo a atualização de quatro bancos de dados para evitar taxas de suporte estendido (economia de $3.200 mensais), a desativação de um cluster de ambiente de sandbox ($1.000 mensais), a desativação do Security Hub em staging ($800 mensais), ajustes no tamanho de instâncias do Data Migration Service ($800 mensais) e otimização do workload da Confiar ($2.100 mensais) ([00:04:20](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.x72ya1xw4nwn)).
  - **Oportunidades Mapeadas em Infraestrutura**: Julia Franco Grimaldi apresentou três frentes principais de economia, com potencial de $4.300 mensais: a exclusão de instâncias do Relational Database Service sem utilização ($1.600 mensais), a remoção de volumes Elastic Block Store não utilizados ($2.700 mensais) e a expansão do uso de instâncias Spot em ambientes de staging ([00:08:49](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.5c4og9iydne4)).
  - **Recursos Ociosos**: Foi discutida a questão de recursos ociosos em aplicativos, onde a alocação de CPU e memória excede o uso real. A equipe destacou custos ociosos em Foundation ($896) e Data ($902), além de outras áreas como Communication ($600), FinOps ($566) e Auto Equity ($449) ([00:11:45](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.qfvwllnjbeuc)).
  - **Contexto de Recursos e Microserviços**: Jessica Bazilio questionou como identificar recursos ociosos para o seu time. Marina Vital e Julia Franco Grimaldi esclareceram que estes custos referem-se a microserviços em Kubernetes e ofereceram compartilhar filtros do Cloud Cost Management para auxiliar na identificação e ajuste de CPU e memória ([00:14:38](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.psfyrphki4oy)).
  - **Exemplo do Aplicativo Pré-Consignado**: A equipe destacou a redução significativa de custos do aplicativo Pré-Consignado, que anteriormente apresentava altos gastos com recursos ociosos e teve seus custos reduzidos após atualizações técnicas, embora detalhes específicos da ação não tenham sido documentados na planilha ([00:17:16](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.hd97842cdyhe)).
  - **Custos com Amazon Bedrock**: Marina Vital reportou um aumento nos custos do serviço Bedrock, passando de $41 diários em abril para $270 diários em maio, motivado pelo uso do modelo Claude 3.5 Sonnet. A projeção de custo para maio é de $8.000, e a equipe planeja dialogar com o time de Artificial Intelligence Factory para avaliar otimizações ([00:18:47](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.l61giw7qimq6)).
  - **Suporte Estendido em Serviços**: Foi abordada a preocupação com os custos de suporte estendido para Relational Database Service, ElastiCache e Elastic Kubernetes Service, que somam $3.000 mensais. Adriano Goncalves Da Silva comprometeu-se a verificar planos de atualização para os bancos de dados afetados ([00:21:28](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.6khxopv0mlxg)).
  - **Status de Atualização do ElastiCache**: Julia Franco Grimaldi informou que a equipe de Foundation abriu solicitações de alteração em 22 repositórios e 46 clusters para atualizar versões do Redis. Até o momento, nenhuma solicitação foi mesclada, sendo necessária a atenção dos responsáveis para aplicar as mudanças durante as janelas de manutenção ([00:24:10](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.5b7k2ob4z7xw)).
  - **Estratégia de Instâncias Spot vs. On-Demand**: A equipe analisou a distribuição de instâncias, observando que o ambiente produtivo opera com 88% em On-Demand, enquanto staging opera com 80%. O objetivo é migrar os ambientes de staging para 100% de instâncias Spot, utilizando ajustes na plataforma para simplificar a tomada de decisão da engenharia ([00:26:55](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.s1lbiofnkusq)).
  - **Ações em Andamento**: Estão em execução o upgrade de versão do ElastiCache (meta de $3.400 mensais), o desligamento do cluster de laboratório fora do horário comercial (meta de $125 mensais) e o upgrade de versão do Elastic Kubernetes Service (meta de $350 mensais) ([00:28:11](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.t7fpsegzxumo)).
  - **Ações Finalizadas em Maio**: Concluiu-se a exclusão do recurso Node Over Provisioning em staging (economia de $352 mensais) e do aplicativo B2B Partner (economia anual de $2.000). O total estimado de economia mensal com ações em andamento é de $4.300, com $52.000 anuais ([00:29:42](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.rgk6c5uywh5r)).
  - **Relatório de Custos do Data Dog**: Joseph Lopes apresentou os custos do Data Dog, que foram de $51.000 em abril e têm projeção de $54.000 para maio, devido a um pico de logs causado por um incidente com Redis no dia 13. O objetivo é reduzir a média para $47.000 mensais, e novos monitores foram criados para alertar sobre anomalias na geração de logs ([00:32:24](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.gg2tf2opjqju)).
  - **Planos de Otimização do Data Dog**: O foco atual inclui amostragem (sampling) de logs e otimização de Performance Monitoring para reduzir custos sem perder observabilidade. Também existe uma oportunidade de $230 mensais relacionada à observabilidade de Large Language Models, que será validada com o time de Artificial Intelligence Factory para decidir entre corte ou adição ao contrato ([00:35:23](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.kr269wsziu9e)).
  - **Cultura FinOps e Programa KLO**: Marina Vital reforçou a importância da participação contínua no comitê para integrar FinOps ao dia a dia. Jefferson Schwantes enfatizou que essas ações de redução de custos estão conectadas ao programa KLO e são reportadas a nível executivo, o que auxilia na priorização dessas iniciativas frente a outras demandas ([00:38:03](https://docs.google.com/document/d/1Yg0tTX4bw7mxj_ae3RufD8CtNxuVKeA14jPQy-beaBI/edit?ouid=108913238464406425154#heading=h.cdetopq61icq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=elQwEluV5NsNWgKJ412rDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 20 de mai. de 2026

## Comitê FinOps - Sync - Transcrição

### 00:00:00

   
**Jefferson Schwantes:** engajamento porque no inerson vai complicado.  
**Marina Vital:** Uhum.  
**Jefferson Schwantes:** Vamos lá.  
**Marina Vital:** Bora. Deixa eu começar a gravar aqui. Beleza, pessoal? Obrigada pela presença, quem pôde estar aqui hoje, eh, e quem for assistir a gravação também, obrigada por tá assistindo. A gente vai fazer essa SINC falando sobre atualizações, ações que a gente tem em andamento. Eh, a gente tem uma agenda aqui com bastante coisa hoje. Ã, a gente vai fazer um recap do primeiro quarter aqui. A gente acabou passando, correndo por ele. Foi muito, foi muitas coisas aconteceram, mas eu acho interessante a gente eh olhar um pouquinho do que a gente como que a gente começou ali em janeiro e como que a gente foi evoluindo até março. Eh, principalmente ali olhando para o que a gente teve de oportunidade, o que a gente conseguiu atacar. E aí depois também a gente já entra nas oportunidades que a gente tem mapeadas pra gente continuar trabalhando. Alguns insightes de custos ali que a gente tirou da plataforma, né, do CCM, que a gente tem em andamento, o que que foi finalizado agora em maio. E aí o Joseph traz também ali no final uma parte de reporte de custos do Data Dog. Eh, e a gente tá começando a trazer também para cá eh essas essa questão de custo do Data Dog também é importante, segundo a plataforma com maior custo que a gente tem aqui na Creditas.  
   
 

### 00:01:29

   
**Marina Vital:** E recados, eh, novamente a gente tem um canal no Slack, participem. Eh, tiver dúvida pode tirar por lá. Label no gira. A gente tá usando essa essa label aí para marcar os cards que tem alguma ação de redução ou otimização de custos. Então, importante adicionar, se tem uma tarefa dentro do board, é só adicionar esse campo que a gente consegue puxar no dashboard e depois trazer aqui para que pra gente poder eh trazer update, status de como que tá essa ação. E a gente sumariza todas essas ações também ali a partir da dessa informação que a gente tira do gira dentro de uma planilha ali chamada ação FINOPs, ações FINOPS. E por ela fica mais fácil a gente sumarizar e e somar ali o que que a gente fez e quando que foram aplicadas as as otimizações ali. Então, importante preencher essa planinha também. já tinha comentado que a gente, né, com essas eh ações aí de colocar label, a gente tem um dash no Gira para acompanhar e a gente usa o Cloud Coast Management, a o CCM ali no Data Dog para poder eh trazer essa visão aqui. Então fiquem à vontade também depois da CINC para acessar a ferramenta, eh chamar a gente ali pelo canal. Se tiver alguma dúvida, de repente quer entender o custo da Tribe, algo muito específico, a gente ajuda também.  
   
 

### 00:02:54

   
**Marina Vital:** E a gente conta aqui com a participação e colaboração de todos. É bem importante pra gente fazer isso rodar. Começando pelo recap, eh, a gente começou a rodar o comitê, na verdade, a reunião de de Kikof foi ali em dezembro e a gente fez uma primeira reunião para para pra gente passar ali qual que era a ideia, o que que a gente ia trabalhar em 2026. Já se passaram, a gente tá em maio 5 meses, né? E aqui a gente vai falar dos três primeiros meses, então tudo que foi feito ali até março, a gente trazendo alguns números, a gente teve 10 ações concluídas e um saving aí parcial até março de quase $7.000 por mês e eh 78.000 ao ano de otimização ali. Então foram custos que eh foram retirados da fatura. A gente sabe que a gente tem um custo bem variável de AWS, né? Mas esses custos foram ali eh evitados nos meses seguintes. Então são ações que foram feitas e que tiraram ou reduziram eh esse valor aí da nossa fatura WS. E lembrando que a gente tem uma meta em diminuir 10% ali da nossa fatura. Então, em janeiro a gente teve algumas ações,  
**Julia Franco Grimaldi:** Так.  
**Marina Vital:** a gente no próximo slide detalha ali algumas, mas a gente teve ali começando com 800 e aí vai acumulando, né, para para fevereiro e março.  
   
 

### 00:04:20

   
**Marina Vital:** Fevereiro a gente já conseguiu rodar mais algumas ações ali que somando com janeiro a gente bateu ah 2800, então teve mais 2.000 ali de ação de otimização de custo e para março a gente fechou ali um parcial eh de 6.5K 5K. Lembrando que como tem ações que a gente faz lá para metade do mês, pro final, então março a gente tá trazendo aqui o save parcial. Pode mudar, Julinha, por favor. Mas eh a partir de abril a gente teve um saving ali recorrente maior, né, que a gente já tem um mês cheio. Então, a gente eh de tudo que foi feito até até março ali, nos meses seguintes a gente teve quase 9.000 000 ali por mês. E aqui detalhando algumas ações que foram feitas ali no começo, acho que essa de otimização de banco foi feito entre janeiro e fevereiro pelo time de data junto com benefits. Então a gente teve quatro eh upgrades ali de banco, né, que a gente tava pagando por suporte estendido. E esses quatro bancos aí eles resultaram em um save de 3.2K por mês. A gente também teve desativação de recursos. A gente tinha um cluster aqui que a gente tinha liberado para engenharia, o cluster de sandbox, a gente eh removeu esse cluster porque a gente entendeu que ele não tinha naquele momento o uso que a gente esperava e não justificava o custo que a gente tava tendo ali, que era mais ou menos de 1.000.  
   
 

### 00:05:47

   
**Marina Vital:** E aí iria aumentar também porque a gente tá pagando por suporte estendido DKS. Então a gente descontinuou esse cluster. A gente também junto com Infosc ali, a gente desativou dois serviços em no ambiente de stagam foi o security hubor que deu mais ou menos uns $.800 mais ou menos, assim depois ali do saving eh total no mês, né, de abril. E aí teve também tickets que a gente recebe ali no PSD e a gente eh até pede, né, que que o pessoal eh eh informe a gente ali quando uma EP não for mais utilizada para que a gente consiga eh fazer a deleção de todos os recursos, não deixar nada para trás. Então, a gente teve aplicações também ali que foram removidas e também eh RDS sem uso. E para finalizar ali também, a gente fez alguns ajustes de infraestrutura. a gente teve uma uma ação ali também de mudar o tamanho dessas instâncias usadas pelo DMS. Foi uma ação junto com Data. eh, inclusive de uma plataforma que a gente acabou ali de contratar, né, que vai ajudar a gente bastante a identificar algumas oportunidades de custo. Nessa nessa época a gente estava olhando só pro Obient Stage e com esse do DMS a gente eu não vou lembrar aqui, mas eu acho que foram só desse caso foi quase $800 também assim.  
   
 

### 00:07:14

   
**Marina Vital:** Então foi bastante coisa e um ajuste bem simples ali aplicado por data, que foi mudar o tamanho da instância. E a gente aproveitou também, a gente tem workload rodando um stage. Eh, e aí a gente fez uma otimização também no tamanho da estância ali, que era esse workload da Confiar que deu ali em março foi de 2 pon 100, né? $2100, que é bem bem interessante. Mas aqui a visão é mais pra gente ver, tem bastante coisa ainda, né? Mas a gente já fez também muita coisa, eh, mesmo com toda a correria e ent a gente entende também que, eh, tem bastante prioridade para atacar, mas é importante a gente olhar também ali para pro que a gente já fez para dar um gás pra gente continuar também fazendo nos próximos meses. Aqui foi um saving eh que a gente conseguiu evitar. Novamente o custo da fatura é variável, mas tudo que a gente consegue fazer, principalmente olhando paraa otimização, coisas que estão rodando e a gente não precisa mais, eh, é bem importante a gente decidir descontinuar mesmo e e OK, eh, não faz mais sentido manter aquele recurso rodando.  
**Julia Franco Grimaldi:** Boa. Eh, falando sobre oportunidades mapeadas que a gente ainda não atacou, eh, trazendo uma visão aqui de infraestrutura, a gente tem três ações ali principais que tão no nosso radar aqui para poder atacar eh um saving ali mensal de 4.3 eh 1.000.  
   
 

### 00:08:49

   
**Julia Franco Grimaldi:** Então, a gente tem deleção de instâncias RDS sem utilização. Então, essas recomendações a gente pega do CCM, ele mostra pra gente ali pegando algumas métricas de leitura e tudo mais dos bancos e eles dão pra gente quais bancos ali eh, aparentemente não estão sendo utilizados. Eh, e recomenda a deleção. Então, a gente tem 1.6K ali de redução no mês, pensando nesses bancos. No mesmo esquema, a gente também tem remoção de volumes EBS que não estão sendo utilizados. O mesmo mesmo eh ponto de recomendação que o CCM dá pra gente do RDS serve pro EBS. Então, eh, se não tem acesso de leitura ou nada do tipo, ele entende que aquele volume não tá sendo utilizado. Eh, e de EBS a gente tem 2.7K por mês eh de redução. E pensando nesses dois, a gente com certeza vai mandar ali nos canais, eh, antes da gente excluir, obviamente a gente vai pedir a permissão de de cada responsável, eh, porque às vezes essas métricas podem realmente darem um um uma recomendação falsa ali de que não tá sendo utilizado, mas é uma recomendação bem grande eh de redução bem grande. Então, a gente pede eh quando a gente mandar essas mensagens, eh geralmente a gente manda uma planilha com todos os volumes ou instâncias, a gente pede, por favor, que vocês vejam e revisem ali se tá tudo certo e a gente pode excluir.  
   
 

### 00:10:20

   
**Julia Franco Grimaldi:** Eh, e por último, a gente tem estendeu o uso de instances spot em stage. É uma coisa que a gente tá falando a alguns comitês já do uso de instancias spot. Eh, é uma instância mais barata do que a instância um demand que a gente acaba utilizando mais. Eh, e a gente falou que Foundation tá tentando entrar mais nisso e ser um pouco mais eh, esqueci a palavra, mas a gente eh realmente enforçar o uso de instances spot, porque hoje em staging a gente ainda tem uma porcentagem um pouco desigual de instâncias onemend e spot e a gente poderia ter um saving bem legal se a gente pudesse mudar tudo para spot. Eh, e a gente tá trabalhando aqui em algumas tarefas para ver como a gente pode fazer isso da melhor forma possível para trazer um saving bem bom aí também. Eh, e pensando em oportunidades eh de e de apps, eh, a gente trouxe esses dois gráficos aqui. Isso, Rafa, mais opinativos. Eh, a gente trouxe dois gráficos aqui. Eh, do lado direito a gente separou foundation e data porque são os custos mais ofensores ali, então a gente não queria trazer junto com as outras apps. Eh, aqui a gente tá falando de eh custo de recursos ociosos.  
   
 

### 00:11:45

   
**Julia Franco Grimaldi:** Então, quando uma app sobe e ela pede CPU e memória, eh, e ela não usa esse CPU e memória, a gente ainda continua pagando para aqueles recursos reservados que a gente pediu. Eh, e é isso que a gente chama de recurso ocioso, né? E ele traz um custo bem grande ali na nossa fatura. é é algo bem eh realmente ofensora ali que a gente poderia atacar, que é algo fácil, que que a gente precisa de ajuda dos times, né, óbvio, mas eh a gente tá tentando olhar mais para isso agora. Então, como eu disse, na direita tem de foundation e data. Em Foundation a gente tem 896 de recurso ocioso, eh, dólares, né, no caso. Eh, isso muito porque a gente tem apps ali que gerenciam o cluster. Eh, a gente tem oportunidades de melhoria, mas algumas coisas realmente a gente não pode eh melhorar tanto. A gente tem, por exemplo, uma app que o intuito dela é ter recurso ocioso para caso uma outra app precisar desses recursos, ela doa esses recursos pra app que tá precisando. Então, eh, não tem como a gente excluir, mas como eu disse, tem alguns eh pontos ali que a gente pode melhorar. Em data também a gente tem ali 902 de recursos ociosos.  
   
 

### 00:13:11

   
**Julia Franco Grimaldi:** Eh, e pensando ali por Tribe, do lado esquerdo, a gente tem Communication com 600, PINOPs com 566 e auto equity com 449 eh dólares de recursos ociosos. por mês de saving. Eh, deixa eu só ver o comentário  
**Jefferson Schwantes:** Na verdade,  
**Julia Franco Grimaldi:** aqui.  
**Jefferson Schwantes:** o o verdinho é o é o idol, né? O que tem de potencial de save, né?  
**Julia Franco Grimaldi:** O idol é o cinza.  
**Jefferson Schwantes:** Então tá invertido no gráfico.  
**Marina Vital:** Não, na verdade é o verde mesmo, Julinha.  
**Julia Franco Grimaldi:** Ah,  
**Marina Vital:** O idol é é o maior,  
**Julia Franco Grimaldi:** tá.  
**Marina Vital:** a maior parte tá em idol ali basicamente. Acho que de quase todos.  
**Julia Franco Grimaldi:** Boa. Eh, o comentário aqui, eh, a gente vai ter um saving ali de emquisition de uma app que não tá mais sendo utilizada, né? Eh, bem legal. Inclusive, quando desligarem, a gente pede, por favor, coloquem no na planilha ali de redução, que a gente teve um caso, a Mari vai, acho que eu vou comentar no próximo slide, eh, e a gente não tem muita visibilidade do que que tá acontecendo.  
   
 

### 00:14:38

   
**Julia Franco Grimaldi:** Ah, boa, perfeito. Então, só a gente poder pegar esse custo aí. Pode falar, mal.  
**Marina Vital:** esse caso de Acquisition, a gente foi um ticket que o que o Shin inclusive abriu ali no PSD. a gente vai mostrar mais para frente ali. Eu acabei lançando sim também ali como eh o inclusive o Chin ele fez o ele abriu uma uma PR ali. Eu pedi para ele também descontinuar a parte do serviço no Cong. Ele fez um estudo, eh, trouxe ali qual era o saving. Eu acabei trazendo nos slides ali mais paraa frente de ações finalizadas. Eu acho que tá mais pro final, né, Julinha?  
**Julia Franco Grimaldi:** Uhum.  
**Marina Vital:** finalizadas em maio.  
**Julia Franco Grimaldi:** Boa. Não tinha pego o nome da app.  
**Jessica Bazilio:** Pessoal, é a minha primeira vez aqui participando desse desse comitê. Eh, eu só queria entender se a gente tem qual que é o curso eh idol. Eh, eu só eu eu fiz uma movimentação agora recente para communication e aí eu preciso entender qual é, se já a gente já tem mapeado, qual o recurso da WS, educação e tudo mais para eu direcionar aqui pro time, aonde que eu consigo verificar seja eu tenho esse levantamento ou eu olho na na AWS mesmo.  
   
 

### 00:15:55

   
**Julia Franco Grimaldi:** quer falar, Mari? Tem o o avio que você criou,  
**Marina Vital:** Isto aqui,  
**Julia Franco Grimaldi:** né?  
**Marina Vital:** Jéssica, basicamente a gente tá falando de workload, ou seja, são microserviços que a gente tá rodando dentro do cluster, tá? não é especificamente eh serviço AWS que tá sem uso, mas tem também ali a gente tem uma oportunidade, por exemplo, eh talvez seja mais direcionada para data, a gente tem RDS também, uma lista ali de RDS que estão sem uso, olhando pra parte de serviço, OWS. Esse aqui específico são, por exemplo, de data. Eu sei que tem bastante coisa do airflow e aí que lógico, precisa de um estudo, vê se tem como otimizar, mas aqui são aqueles microserviços que a gente tá rodando dentro do Cubernets. E a gente tem uma lista assim, eh, posso compartilhar contigo aqui. A gente tá tá filtrando ali para para namespace, né, quais são esses recursos. E aí você consegue fazer um filtro olhando paraa data para pegar ali o que que é. E aí você consegue fazer no driv além no CCM para entender se é CPU ou se é memória, que que pode ser ajustado.  
**Julia Franco Grimaldi:** Boa. Eh, quer falar, Rafa?  
**Rafael Leonardo:** Não, não.  
   
 

### 00:17:16

   
**Julia Franco Grimaldi:** Beleza. Eh, e falando desse caso aqui, eh, a gente trouxe no canal eh de FINOPS e a gente trouxe também em algum comitê, nesse caso do préq consignado. Eu não sei se tem alguém aqui que tem alguma algum contexto dessa EP ou trabalha nela. Eh, mas é uma app que tava com recursos socios muito muito grande. Eu não lembro exatamente quantos dólares ali tinha de de recurso ocioso, mas era algo bem grande assim, bem expressivo, era a maior app com esse custo. Eh, e foi feito alguma atualização ali nos recursos que ela tava pedindo, eh, que ela caiu demais. Então, eh, não tá mais nem nos top 10 assim de apps que estão gastando ali. Eh, e por isso que a gente trouxe aqui, não tem, pelo menos a gente não tem visibilidade do que foi feito, eh, não tem ação da planilha, nada do tipo. Eh, mas teve um uma diminuição ali, uma redução de custo grande. E por isso que a gente trouxe aqui, só para saber se alguém tem algum contexto eh sobre ela, até pra gente dar visibilidade nas ações que foram feitas também, mas é só um exemplo ali de uma época que ajustou os recursos e caiu bastante o o custo dela.  
   
 

### 00:18:47

   
**Marina Vital:** Bom, e trazendo alguns insightes, né? Então, a gente costuma trazer aqui também eh oportunidades que a gente tem ali em cima de alguns serviços que vai aparecendo eh algum custo parcial durante o mês corrente, né? Então, eh a gente já tinha falado sobre custo de bed rock eh e dos modelos que a gente tá usando ali na WS, né? Eu não sei se tem alguém aqui de AI Factory. Eu acho que talvez essa essa trija mais à frente o de MLE, tal, do uso desse serviço, mas eh a gente saiu de um custo médio diário ali de 41 em abril para maio 270 ao dia, né? Principalmente ali o outlier é o modelo do Cloudson 4. Eh, pelo que eu vi, esse modelo não tava sendo usado. A gente tava, acho que usando 3.5 e a gente deixou de usar. E é esse, eu não sei se também se o custo eh é maior ou a gente tá usando mais tokens, mas é importante deixar no radar aqui. A gente tá falando de um aumento aí de quase sete vezes maior. Eh, e continuando nesse ritmo ali, até maio, a gente deve fechar o custo desse serviço, eh, né, da dessa parte de de bed rock aí, mais ou menos com $8.000. E é um custo que a gente não tinha nos meses anteriores.  
   
 

### 00:20:11

   
**Marina Vital:** Eh, a gente entende que acredita está passando por um processo aí de de uso de A. Eh, e aqui é mais pra gente trazer e discutir também. Eh, e depois posso a gente pode levar lá no canal para continuar essa discussão de se a gente tem oportunidade de otimização. De repente esse modelo é o melhor, a gente deve seguir com ele eh para tudo ou usar modelos diferentes, dependendo do tipo eh, ali de de processo. Então é mais é uma provocação pra gente olhar e a gente já olhar desde o começo, né, ali e para não deixar isso virar acabar virando um ofensor aí dentro da fatura da WS e perdeu o controle.  
**Jefferson Schwantes:** Boa, Marri. Acho que é importante sim a gente abrir uma trad lá e depois marcar o time de MLE, as pessoas que estão trabalhando mais diretamente na EI Factory. E e para além disso, né, a gente precisa também eh dar essa visibilidade, né, porque quando a gente eh fala que tá reduzindo X.000 mês na fatura, mas a gente não vê a fatura reduzindo, é porque tem outras coisas que não existiam quando a gente começou a iniciativa e que agora fazem parte do consumo do ambiente, né? Então a gente precisa também dar essa visibilidade porque que a fatura não baixa, sendo que eu fiz x ações e reduzi tantos 1000, né?  
   
 

### 00:21:28

   
**Jefferson Schwantes:** Então,  
**Marina Vital:** Exato.  
**Jefferson Schwantes:** eh, é super importante a gente também ter mapeado isso para dar visibilidade também lá no no programa de Catelon.  
**Marina Vital:** Boa, boantes.  
**Jefferson Schwantes:** Opa, desculpa. Yeah.  
**Marina Vital:** Mas a gente leva lá pro canal e continua lá a discussão também, entende? Eu acho que o Felipe Dias voltou de de férias também e a gente troca ideia ali com ele para entender. Boa. Outro insite aqui falando de suporte estendido, né? Agora falando de a gente tá pagando por três produtos, três serviços ali, eh, pagando por suporte estendido. A gente tem RDS, então a gente tem dines ali com a versão do Push Greas 11, 12, 13, suporte estendido. 11 é uma quantidade menor, mas eh também ainda tem ali instância. H, e a gente tem o Lash Cash, que a gente já vem falando também nos últimos comitês, a gente passou a pagar por suporte estendido em março, final de fevereiro e EKS também no final de março para as ações de Elcash, a gente vai tem um slide seguinte que a gente vai, a Julinha ali vai comentar, eh, mas a gente reforça novamente o Elcash ali, ele depende da engenharia, né, das das pessoas ali da engenharia a atualizarem ali os manifestos.  
   
 

### 00:22:45

   
**Marina Vital:** Eh, a gente tentou ajudar nessa parte, criando PRs ali, então já fazendo a mudança da versão, mas precisa revisar, mergiar e aplicar pra gente conseguir eh liberar esse valor. E de Cash, a gente tá falando eh de quase $ 4.000 por mês, né? Abril ali deu 3,900. Então é um CV que a gente poderia estar evitando ali e não é uma ação eh que exija a complexidade, né? Como o RDS. O RDS a gente sabe eh que tem um cuidado maior porque a gente tá persistindo dados, então tem que ter todo um acompanhamento de data. Eh, mas a gente tem isso e para EKS também é uma responsabilidade ali de foundation, esse custo de suporte estendido. A gente já tem uma ação em andamento também trabalhando ali eh desde antes, na verdade, de entrar, né, em suporte estendido pra gente conseguir fazer o upgrade dos nossos clusters. Eh, é um pouco mais complexo porque a gente tem uma série de componentes, então a gente tem que atualizar os componentes e garantir ali que nada vai quebrar. E por fim a gente faz essa atualização de versão DKS, é algo que tá em andamento. E aí eu não sei se tem eh alguém de data que consegue comentar se tem algum plano de upgrade desses RDSs que a gente tá pagando por suporte estendido.  
   
 

### 00:24:10

   
**Marina Vital:** Alguém tem contexto?  
**Adriano Goncalves Da Silva:** Ô Marina, vou me atualizar, aí eu trago isso para você mais detalhado, tá?  
**Marina Vital:** Tá bom, Adriano, obrigada. Bom, aí é isso aí. A gente tá falando então desses três serviços aí, um total de $3.000 por mês que a gente passou a pagar esse ano. Eh, ali desde acho que janeiro, março, tem algumas coisas de RDS que acabaram entrando também no meio do caminho. Então, a gente tem essa oportunidade também de de tirar esse custo da fatura aí mais rápido possível.  
**Julia Franco Grimaldi:** Boa. Eh, e falando mais do que a Mali falou ali, comentou sobre a atualização do Elastic Cash, eh, aqui em Foundation a gente fez eh uma ação ali de abrir PRS automáticas no repositório do pessoal, atualizando os redis que são eh gerenciados pelo Cleditas. Então, a gente atualizou ali no total 22 repositórios, eh, 46 clusters, eh, pra gente tentar diminuir esse custo aí. Eh, a gente mandou uma planilha que tá com todos os os redis ali que precisam ser atualizados, que tão em suporte estendido. Eh, os que têm os que são gerenciados pelo CLIT tem o link da PR ali.  
   
 

### 00:25:33

   
**Julia Franco Grimaldi:** Eh, por enquanto a gente teve zero PRs mergeadas, então a gente entende que não teve nenhum redis que foi atualizado. Eh, a gente pede, por favor, olhem essa planilha, vejam ali para atualizar. a pern já tá feita, é só realmente merjar e aplicar. Eh, eh, essa atualização, ela vai ser feita provavelmente no horário ali de janela de manutenção. Então, por favor, nos ajudem aí para poder diminuir esse custo. Eh, e como a Mari disse, a gente tem alguns que são gerenciados pelo Creditas, que foram esses que a gente abriu a PR, mas também a gente tem os que não são gerenciados pelos liditas. E daí a gente precisa combinar ali com data como que vai ser feito a atualização desses outros desses outros clusters, porque a maioria não são gerenciados. Eh, então a gente vai diminuir um custo com essas PRs, mas também a gente precisa olhar pros outros que estão ali fora do clitas.  
**Marina Vital:** Boa. Eh, ainda falando de insightes, né, a gente também trouxe no último comitê ali sobre uso de instâncias spots eh versus on dem. A gente deveria ter aqui a ideia até, né, era, sei lá, em PRO de a gente ter pelo menos 50 dividido ali entre Spot e Onan.  
   
 

### 00:26:55

   
**Marina Vital:** A gente tá trazendo aqui só uma visão pra gente acompanhar como que tá isso aqui é de abril. Eh, mas, por exemplo, em um ambiente produtivo ali que a gente tem, a gente tá rodando basicamente 88% em on demen. Eh, e essas instâncias têm um custo ali de quase $1.000. e contra ali 11% spot, a gente entende eh que é um ambiente produtivo, existe um receio, né, de pô, não posso deixar a minha a minha o meu workload rodando ali no instance spot, mas a gente já deixou bem explicado aí que ah a plataforma gerencia isso muito bem, então não é porque você vai tá colocando um workload produtivo ali em spot, que ele vai correr o risco de de sofrer algum tipo de downtime e tal. Eh, a gente consegue garantir isso através da plataforma, o máximo ali de eh de segurança para que isso não aconteça, né? E aí, até quando a gente olha para ambientes de stage, né, que são os ambientes não produtivos ali do lado direito, a gente eh espera ver esse número maior para instâncias esporte, afinal são ambientes ali que a gente tá testando, não tem nada produtivo rodando. Eh, e a Julinha tinha comentado ali no começo, né, a gente até trouxe uma oportunidade mapeada ali de estender o uso de instâncias spot em staging.  
   
 

### 00:28:11

   
**Marina Vital:** A gente quer fazer isso através da plataforma até para tirar essa parte cognitiva da engenharia, de ter que eh decidir e às vezes tá usando um um um template ali de manifesto e acaba subindo eh tanto para prod quanto para stage a mesma configuração. Então, a gente tá trabalhando para tentar fazer, ajustar isso do nosso lado também e deixar esse eh o mínimo de decisão, principalmente ali no Bent de Stagem, para essa questão de de tipo de instância, né, do price. Então, eh a gente tá hoje em nos ambientes de stage rodando basicamente 80% em onem, eh, e 20% ali com instâncias spot. Então, a gente quer aumentar esse número aí para 100% de instâncias spot. né? Então, a gente deve trazer atualizações aí no futuro e compartilhar com todos.  
**Julia Franco Grimaldi:** Boa. E falando de ações em andamento que a gente tem eh que estão sendo feitas agora, a gente tem o upgrade de versão do Elic Cash, que foi o que a gente comentou. Eh, a gente tá pagando ali suporte estendido e a gente fez ali SPRs para poder eh atualizar esses clusters. A gente tem um saving mensal ali se for atualizado de 3.400 em um anual de eh 40.000.  
   
 

### 00:29:42

   
**Julia Franco Grimaldi:** Eh, com isso também a gente tem o desligamento do cluster de lab fora do horário comercial. Então, aqui em foundation a gente tem um cluster que a gente usa eh realmente para testar algumas coisas antes de mandar pros ambientes de staging e produtivos. Eh, e a gente entende que não precisa eh desse funcionamento fora do horário comercial, final de semana. Eh, e a gente tá trabalhando para poder desligar o cluster nesses momentos. vai trazer um saving ali de 125 e um saving anual de 1K. E também a gente tem a parte de upgrade de versão do EKS, que a gente também tá pagando por suporte estendido. Eh, a gente tem algumas ações para poder atualizar eh o EKS e parar de pagar esse suporte estendido. A gente teria um saving de 350 eh um saving anual de $4.000. E passando pelas ações finalizadas que a gente teve em maio, eh, a gente teve duas eh deleções de app. Então, a gente teve dele um do Node over provisioning de staging. Eh, o Node over Provisioning é uma app aqui de foundation que basicamente ela separavam o node eh só para ela eh caso algum outro recurso precisasse. Então, eu ficava ali com recursos ociosos, mas se alguma outra app precisasse desse node, ela sairia daia lugar para essa appar.  
   
 

### 00:31:09

   
**Julia Franco Grimaldi:** Só que a gente entende que não faz muito sentido manter isso num ambiente que não é produtivo. Então a gente acabou tirando de todos os ambientes de stagem. A gente teve um servim mensal de 352 e um servinho anual de 4.000. E a appinon também mandou aqui no no chat, a gente deletou a app B2B Partner, eh, que foi mandado ali, pelo PSD para poder deletar e a gente teve um saving ali anual de quase 2000. Eh, e redução estimada ali de custos, contando com as ações que a gente tem em andamento, a gente tem um saving eh mensal de 4.3.000 e um saving anual de 52.000, considerando aquelas ações que a gente falou anteriormente. E agora é o Joseph.  
**Joseph Lopes:** Boa. E aí, pessoal, bom dia. Eh, vou falar sobre os cursos do Data Dog, que é para esse mês de maio, apesar do mês não ter terminado, né? muito na linha do insight sobre eh o que a gente consumiu na plataforma esse mês. Como a Mari comentou no começo, Data Dog hoje é nosso segundo maior eh consumo, né, na pensando no na plataforma ali como um todo.  
   
 

### 00:32:24

   
**Joseph Lopes:** Eh, trazendo uma visão geral eh e fazendo uma comparação entre abril e esse mês. Em abril a gente teve eh o custo total do mês foi 51.000, 000, tendo 1708 por dia. Esse mês a gente tá em 1753, então tá bem alinhado com o que teve eh em abril. Eh, esse mês a gente teve eh um spike no custo dos logs, que eu vou comentar mais no slide seguinte. Eh, mas o a nossa eh o nosso maior custo hoje tá vindo dos logs de fato. É o projetado para esse mês é de 54.000, que vai ficar um pouco acima de abril, que é 51.000. Na verdade, esse valor ele é estimado e ele tá contando com spike, que eu vou comentar na sequência. Eh, então o valor não vai ser exatamente 54.000, né? É só uma projeção que provavelmente vai ser menor do que isso. Eh, eu deixei também a meta de redução, tá em 47.000 por mês, que é o que a gente quer chegar. Eh, hoje tá nessa média aí de 51. A gente antes estava em 60. Eh, o a baseline é 48.000, mas a gente quer abaixar, a gente tem oportunidade de abaixar desse valor.  
   
 

### 00:33:40

   
**Joseph Lopes:** Então, a nossa meta é chegar nesses 47 aí aproximadamente. Pode passar. Eh, eu coloquei ali o primeiro tópico, né, nesse nesse slide, o primeiro tópico ali é o spike de logs que teve no Erms foi semana passada, no dia 13, faz uma semana, né, teve um problema com redis ali, que a gente teve um alto consumo de logs por conta do desse incidente com redis. Nesse incidente, basicamente, o Hermes ele eh os logs não estavam sendo gerados ali do eh na interação entre o Hermes e o Redis. Quando o incidente foi resolvido, os logs eles estavam eh presos ali, entre aspas, e foram enviados. Então, a gente teve um consumo que foi eh maior do que é o consumo mensal de logs do Hermes. A gente teve aproximadamente $.000 000 eh gerados mais de 2.000, né? 2300, aproximadamente em um único dia, foi no dia do incidente. Eh, e aí pensando nisso, não tem muito o que fazer da parte da aplicação, porque teve relação com o incidente. Então, o que nós fizemos do nosso lado na plataforma foi de criar um monitor. Na verdade, foram dois monitores visando esse consumo, essa anomalia na geração de logs. É, o os monitores já estão ativos, eles estão hoje e dentro dos canais de foundation, mas se acontecer um cenário parecido com esse, a gente vai ter acesso a essa informação e vai conseguir atuar ali, seja eh impedindo que o, por exemplo, a aplicação gere os logs, seja eh impedindo que ela faça indexação ali.  
   
 

### 00:35:23

   
**Joseph Lopes:** A gente vai ter esse tempo ali, essa janela para tomar uma ação baseado no no incidente. Eh, e aí comentando mais dos planos de ação que nós estamos olhando para além desse problema que teve no Insps, eh, eu já comentei no último comitê, mas só trazendo aqui de novo, a gente tá focando em logs, eh, fazer os sampling de das mais ofensoras desses, eh, que geram mais logs e também de APM. Hoje a gente já tem essa lista, a gente tá trabalhando ativamente ali, montando plano de ação, eh montando sempre, a gente vai entrar em contato com os times para seja abrindo PR, seja eh, chamando ali para um papo para entender como a gente pode eh aplicar de forma que não traga disponibilidade, que não perca a observabilidade que o time já montou para essas aplicações. Então, esse é o nosso foco atual. E tem uma oportunidade de saving, que é o quarto tópico ali, que é o LLM Observability, que hoje eh time de não é exatamente o time de MLE, mas apps que usam o Lang Flow, eh, estão usando essa funcionalidade e tá sendo um demend. A gente não tem no contato, no contrato. Eh, eu entrei em contato com o time de MLE, mas essa semana eles estão no hackday.  
   
 

### 00:36:41

   
**Joseph Lopes:** Eu não sei eh quando exatamente eu vou conseguir falar com eles, mas eu tô em contato para entender se de fato tá eh tá em uso essa funcionalidade. Se não tiver, a gente vai eh simplesmente cortar o acesso. Se tiver em uso, se para eles for interessante, eh como não sei se foi a Júlio ou a Mari que comentou, a gente tá olhando mais para IA agora, é natural que funcionalidades envolvendo IA em observabilidade também vai ser mais usada, né? Então, se fizer sentido manter a gente ver se é possível adicionar isso no contrato, deixar isso eh fazer parte da nossa baseline e não eh pagar mais eh pelo consumo um demand, que é o que a gente tá fazendo hoje. Então é uma oportunidade ali de cerca de 230 por mês que a gente vai poder eh atuar ali, seja cortando ou seja adicionando no contrato. É, eu deixei embaixo ali o 100 speed de log e APM tem o potencial da gente chegar nesse nessa redução dos 4.000 ali por mês, que é o que a gente quer, chegando nos 47.000, eh, que é o a baseline, né? Isso a gente tá falando por mês, mas o contrato ele ele tem ali o eh o plano anual e a gente quer chegar nesse valor. Eh, e aí é o nosso objetivo é esse.  
   
 

### 00:38:03

   
**Joseph Lopes:** A gente não vai parar quando terminar eh o Simplend de log APM, mas tendo esse essas duas ferramentas ali que hoje são as maiores ofensoras, a gente tem esse potencial para chegar no nosso baseline. Pode passar. Eu acho que é isso.  
**Julia Franco Grimaldi:** Boa. Eh, então agora a gente pede se vocês tiverem realizando alguma ação ali que tá focando em redução, eh, compartilha com a gente até pra gente dar visibilidade aqui no no comitê. eh adiciona na planilha de ações pra gente também ter o tracking disso e a gente considerar isso depois na nossa meta de redução. Eh, e inclua a label de final section item dentro dos cards lá no Gira pra gente também poder acompanhar e ver quais as ações estão em andamento. E é isso. Se alguém quiser trazer alguma coisa, a gente tem ainda 15 minutos. Fiquem à vontade.  
**Marina Vital:** Só fazer um comentário. Eh, pessoal, eu sei que é bastante coisa, assim, a gente fala muito dos números, né? É muita ação, coisas para olhar. Eh, e é um trabalho que a gente tá fazendo aos poucos, assim, na verdade, a ideia até aqui do comitê é a gente começar eh e a gente faz até a reunião a cada 15 dias pra gente começar a trazer essa parte de fins pro dia a dia e isso ficar super natural.  
   
 

### 00:39:38

   
**Marina Vital:** Eh, eu sei que no começo a gente tá tá aqui, né, a gente fez o recap ali, a gente tá 5 meses falando a cada 15 dias sobre isso. E agora o Josep também tá tá participando com a gente, trazendo eh parte de cursos do Data Dog. Mas a ideia aqui é eh não fazer ninguém sair tipo super cansado ou pô não vou entrar na próxima vez porque tem um monte de coisa para fazer. É a gente ir trabalhando aos poucos mesmo, né? E a gente aqui de foundation vem reunindo as informações. Eh, e assim, tem muito mais coisa mapeada ali. A gente tem uma planilha com muita coisa. A gente não quer chegar aqui e só soltar eh várias ações, porque a gente sabe que até vocês mesmos entendem que dentro da das tribes tem oportunidade e e às vezes falta abraço mesmo ali para conseguir atacar tudo ao mesmo tempo. Mas eh só queria comentar que tipo a gente fica aberto aqui se quiser eh depois trocar ideia. Jéssica, você que tá participando agora, né, você comentou que a a sua primeira participação aqui no comitê, eh, cara, tipo, trocar ideia, a gente ver o que que dá para priorizar, o que que faz mais, às vezes alguma coisa que tem um esforço menor e dá para ter um save legal também, a gente consegue discutir ali, olhar juntas também.  
   
 

### 00:40:48

   
**Marina Vital:** Então, fica o convite para todo mundo e a gente vai fazendo aos poucos. Eu acho que o importante é a gente não deixar de fazer, né? a gente sempre tá trazendo aqui também, a gente vem mais com o papel aqui de provocar para que a gente coloquees no dia a dia e a gente olhe com cuidado, principalmente e com essas mudanças de estrutura. Eu sei que tem coisas novas ali que a gente tá reestruturando de de infraestrutura. Então, eh, é a gente colocar FINOPS desde o começo do processo pra gente começar, eh, a, a ter certeza ali que a gente tá otimizando o máximo que a gente pode. Então, acho que que o recado assim que fica é esse. Eh, e é isso aí. Agora se alguém quiser comentar alguma coisa, fica à vontade.  
**Jefferson Schwantes:** Bom, eu vou fazer só um comentário aqui, não querendo ser repetitivo, né? Mas a gente eh sempre reforça que eh eh o que a gente tá trazendo aqui tá totalmente conectado o programa de KLO, né? Redução de custos non personal. O nosso custo hoje AWS é o é o maior custo, né, dentro do dos contratos de tecnologia. Logo depois vem o de data do Dog. Então, por isso que a gente dá um uma prioridade para esses dois temas aqui. Então, se porventura dentro das áreas de vocês tiverem alguma dificuldade, eventualmente priorização, lembre-se que eh faz parte de um programa que tá sendo reportado a nível executivo. Então, acho que isso também ajuda a ganhar um pouco de força aí eh para conseguir também priorizar frente à outras iniciativas que que existem dentro dos times, tá? Так.  
**Julia Franco Grimaldi:** Boa. Se ninguém tiver nada, a gente finalizou por hoje.  
**Jefferson Schwantes:** Boa. Obrigado, time.  
**Marina Vital:** Valeu,  
**Jefferson Schwantes:** Até mais.  
**Marina Vital:** gente.  
**Jefferson Schwantes:** M.  
**Julia Franco Grimaldi:** Valeu,  
**Marina Vital:** Tchau.  
**Julia Franco Grimaldi:** gente.  
**Marina Vital:** Não.  
**Julia Franco Grimaldi:** Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:42:52

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr