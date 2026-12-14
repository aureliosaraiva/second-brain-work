# **ð Observações**  

 set. 1, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA5MDFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?usp=drive_web&tab=t.gz8d8pito3j3) 

  
  

### **Resumo**

Reunião abordou atualizações de infraestrutura e a otimização da jornada de assinatura digital com testes A/B.  
  
**Ajustes na experiência digital**  
Discutiu-se a implementação da assinatura em tela e a resolução de problemas com tokens de autenticação via SMS. A equipe validou a viabilidade de realizar testes A/B para mensurar a eficácia dessa nova jornada.  
  
**Infraestrutura e métricas SCD**  
Realizaram-se ajustes na infraestrutura da Sociedade de Crédito Direto e na orquestração da assinatura. Foi decidido que a equipe aguardará resultados dos testes A/B para avaliar a necessidade de ferramentas extras de monitoramento.  
  
**Análise de conversão consignado**  
Investigou-se a queda recente na originação de crédito, atribuindo parte do impacto a problemas técnicos e indisponibilidades de birôs externos. O foco principal permanece na otimização da métrica de contratos emitidos versus assinados.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de teste A/B definida** O teste A/B com a flag ativada em 50% foi estabelecido como a estratégia para validar a taxa de conversão e coletar dados de experiência do usuário antes da decisão final de manutenção da funcionalidade.
  - **Encerramento do épico SCD** O épico da SCD foi encerrado, procedendo-se com a exclusão de toda a lógica e processamento das filas de atualização de participantes e colaterais.

  
  

### **Próximas etapas**

  - \[Henrique Luiz Sousa\] Verificar token ClickSign: Entrar em contato com Iana da ClickSign para alinhar o recebimento do token na assinatura e o possível uso de assinatura em tela.
  - \[Erika Miwa Takahama\] Consultar Vitinho sobre assinatura: Questionar Vitinho sobre problemas relatados no uso da assinatura em tela para validar se há pendências técnicas.
  - \[Maicon Barbosa Fiuza\] Priorizar chamado de validação: Cobrar a equipe sobre o chamado de validação que está sem tag para obter um posicionamento.
  - \[Maicon Barbosa Fiuza\] Revisar eventos de infraestrutura: Testar o ajuste nos eventos de infraestrutura do sistema de crédito e enviar o código para revisão.
  - \[Natan Rodrigues De Oliveira\] Analisar conversão consignado: Validar com o Business Analytics o gráfico horário de conversão para entender o impacto da flag desligada no consignado.
  - \[Natan Rodrigues De Oliveira\] Apresentar resultados AB: Trazer os dados coletados no teste AB realizado hoje para avaliar a experiência do cliente e definir próximos passos.
  - \[Erika Miwa Takahama\] Pesquisar MixPanel replays: Verificar com a Carol sobre o status da implementação de session replays no MixPanel.

  
  

### **Detalhes**

  - **Estado de saúde de Guilherme**: Henrique Luiz Sousa informou à equipe que Guilherme está internado devido a uma inflamação na garganta. Guilherme comunicou que precisaria de internação para continuar a medicação e que a equipe médica aguardaria um período de 24 horas de tratamento antes de avaliar a possibilidade de alta ([00:00:35](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.qynlctv6o07j)).
  - **Período de férias de Ronaldo Dias**: Ronaldo Dias compartilhou que iniciará um período de duas semanas de férias a partir da próxima terça-feira, dia 8, e está aproveitando os dias anteriores para realizar exames de check-up de saúde ([00:02:04](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.8g9za1gk82mh)). Houve uma breve discussão sobre a gestão de férias e a importância de cuidar da saúde, com Ronaldo destacando que este é um momento planejado para descansar ([00:03:08](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.85tp8zebaeqs)).
  - **Políticas de crédito e comprovação de renda na Acreditas**: Ronaldo Dias mencionou que a Acreditas está revisando processos com as equipes de crédito e formalização, notando que a empresa não aceita rendimentos de investimentos como comprovação de renda, o que tem gerado recusas ([00:03:58](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.79upvrd03emz)). Além disso, observou-se que muitos clientes tentam utilizar movimentações de plataformas de apostas ("bet") como comprovação de renda, prática que também não é aceita pela instituição ([00:04:57](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.xdxi8y3jq8l3)).
  - **Discussão sobre apostas e sorteios**: A equipe conversou sobre a popularidade das apostas esportivas, com Henrique Luiz Sousa relatando que conhece pessoas que utilizam plataformas de análise de tendências de jogos para apostar ([00:06:10](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.m6sywk94tlwb)). Ronaldo Dias compartilhou experiências pessoais bem-sucedidas em rifas e sorteios de brindes, como uma moto ganha em uma promoção de Dia dos Pais em um shopping, além de comentar sobre promoções como a de uma BMW na Havan, destacando que, embora seja possível ganhar, é necessário cautela ([00:07:56](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.9bvl8ktzu0eg)).
  - **Implementação de assinatura em tela e problemas com tokens**: Renata Dias Batista trouxe para discussão um problema técnico onde o token enviado via SMS demora ou não chega, pois o link recebido contém o token embutido, o que causa confusão para o usuário ([00:10:45](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.zt17atqsg5b)). O token possui validade de 4 horas, impossibilitando uma nova solicitação imediata ([00:11:57](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.pxukbcsrn4rn)). Henrique Luiz Sousa comprometeu-se a verificar com Iara, da Click Sign, a viabilidade de receber o token diretamente, em vez de um link, e a equipe avaliará se a mudança para a assinatura em tela requer validação da equipe de fraude ([00:12:35](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.nk9qmw5p3vd8)).
  - **Testes A/B para nova experiência de assinatura**: Erika Miwa Takahama indagou sobre a possibilidade de realizar um teste A/B para a nova implementação de assinatura em tela, e Renata Dias Batista confirmou que isso é possível com o devido planejamento ([00:12:35](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.nk9qmw5p3vd8)).
  - **Atualizações de infraestrutura e tarefas internas**: Maicon Barbosa Fiuza atualizou a equipe sobre pendências, incluindo um evento de finalização que aguarda revisão de Natan Rodrigues De Oliveira ([00:13:40](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.nbv8dstx4e0v)). Maicon também realizou ajustes na infraestrutura da SCD (Sociedade de Crédito Direto), criando um novo status de evento, em vez de reutilizar o anterior, e implementou mudanças no "PSP account" e "BSP contracts" para consumir e publicar esses eventos, que seguirão para revisão ([00:14:43](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.wxhnpux9kdvv)).
  - **Conversão de empréstimo consignado e testes A/B**: Natan Rodrigues De Oliveira reportou que a queda na originação de crédito consignado na semana anterior ocorreu devido a erros de decisão (decisions). Com a flag ligada, a conversão atingiu 98% ontem. Natan está realizando um teste A/B com 50% da flag hoje para comparar os resultados e verificar se a queda na originação foi técnica ou relacionada à usabilidade da nova assinatura em tela, trazendo dados concretos para a equipe amanhã ([00:15:58](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.b97e5rfprjoc)) ([00:21:10](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.x0eulkhqp3hd)).
  - **Impacto de indisponibilidade de birô nas métricas**: Ronaldo Dias ressaltou que uma indisponibilidade no birô COD, consultado pela Acreditas para todos os produtos, pode ter afetado as métricas de conversão e causado "BOPs" (problemas operacionais) no fim de semana e início da semana, o que deve ser considerado ao analisar os dados. Natan Rodrigues De Oliveira confirmou que a equipe está focada especificamente na métrica de contratos emitidos versus assinados ([00:17:07](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.bqjgufxju71g)).
  - **Encerramento de Épico SCD**: Natan Rodrigues De Oliveira informou que o épico da SCD pode ser encerrado, pois subiu um PR removendo toda a lógica de processamento das filas de atualização de "participant" e "colateral", estando também em contato com o banco parceiro para a remoção do lado deles ([00:17:51](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.s6li8x7qnrh)).
  - **Monitoramento e provocação sobre usabilidade**: Renato Filippelli provocou a equipe sobre a necessidade de investigar se a conversão estagnada decorre de problemas de usabilidade ou técnicos, sugerindo o envolvimento de áreas como Design ou CX ([00:19:02](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.bh7epgctwcd)). A equipe concordou que, após garantir que não há erros técnicos ou bugs (o que será confirmado pelos testes A/B), deve-se avaliar o comportamento do usuário ([00:20:06](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.aik5mo2s32zg)).
  - **Viabilidade de ferramentas de observabilidade (Session Replay/Datadog)**: A equipe discutiu o custo e a viabilidade de ativar ferramentas de "Session Replay" (Run/Hotjar) para monitorar a jornada de assinatura ([00:22:21](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.tdyrcj7f36b5)). Ronaldo Dias alertou que ativar o monitoramento em toda a esteira de benefícios seria muito custoso e que, na esteira nova, o sistema já limita a captura para uma amostra de 25% ([00:24:29](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.p99bgg8bqwwd)). Ficou definido que amanhã, com base nos dados do teste A/B, a equipe decidirá se há necessidade de ativar ferramentas extras de monitoramento ([00:26:52](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.ghkuxyafhmm6)).
  - **Orquestração da assinatura na nova esteira**: Foi confirmado que a revisão de proposta e a assinatura em tela estão sendo orquestradas juntas na nova esteira, com o objetivo de observar a taxa de assinatura de forma consolidada ([00:27:48](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.wpdp8sazf5)).
  - **Pendências de threads e encaminhamentos**: Após verificação, os participantes concluíram que não há pendências imediatas nas threads em que estão atuando ([00:28:38](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.nmwlc62ofe4f)). Ronaldo Dias mencionou que podem surgir futuras demandas relacionadas à adição de novos débitos, que precisariam ser refletidos nos contratos, mas que, por ora, a equipe está com as atividades em dia ([00:29:34](https://docs.google.com/document/d/1VbNadbHKY1mZ3bD05ntgoKLxvXmWd98GQzmcvtozjzM/edit?ouid=108913238464406425154#heading=h.h61pzein6gdr)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=dGjZ2Y4SKLb7SC4kSn0zDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 1, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:35**

  

**Natan Rodrigues De Oliveira:** Ei,

**Renato Filippelli:** Beleza.

**Natan Rodrigues De Oliveira:** Renato

**Erika Miwa Takahama:** Bom dia,

**Renato Filippelli:** O

**Natan Rodrigues De Oliveira:** Bom dia.

**Henrique Luiz Sousa:** Bom

**Erika Miwa Takahama:** bom

**Henrique Luiz Sousa:** dia,

**Erika Miwa Takahama:** dia.

**Renata Dias Batista:** Bom dia, pessoal.

**Natan Rodrigues De Oliveira:** Bom dia.

**Erika Miwa Takahama:** Bom dia.

**Henrique Luiz Sousa:** vocês estão sabendo que o Gui tá internado?

**Renato Filippelli:** Não.

**Erika Miwa Takahama:** Nossa,

**Henrique Luiz Sousa:** Não,

**Erika Miwa Takahama:** não sabia.

**Henrique Luiz Sousa:** ele me mandou mensagem ontem à noite que ele ficou, precisou ficar internado,

**Ronaldo Dias:** Так.

**Henrique Luiz Sousa:** tá tomando medicação,

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** acho que uma inflamação na garganta,

**Maicon Barbosa Fiuza:** Yeah.

**Henrique Luiz Sousa:** pelo que ele comentou, né? Tá,

**Renato Filippelli:** Mhm.

**Henrique Luiz Sousa:** hoje ele tá tá no hospital ainda.

**Ronaldo Dias:** A Tati comentou comigo

**Natan Rodrigues De Oliveira:** Ele mandou lá no grupo.

**Ronaldo Dias:** ontem.

**Henrique Luiz Sousa:** É, é. Então, ele me mandou uma mensagem ontem pela manhã que ele tava no médico, que ele ia ficar meio off, né? E aí à noite, ele 8, 8, sei lá, 9 da noite, ele mandou que ele ia precisar ficar internado para continuar a medicação e que só depois de 24 horas de medicação que eles iam avaliar se se iriam liberá-lo,

  
  

### **00:02:04**

  

**Henrique Luiz Sousa:** né? E e hoje ele mandou que ele tá melhor, só que ainda tá tá lá tá esperando.

**Ronaldo Dias:** esperando a alta.

**Henrique Luiz Sousa:** É, mas ele não sabe ainda se vai sair, né?

**Ronaldo Dias:** Caramba,

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** é, dá para marcar bobeira com com as coisinhas que a gente acha que é simples o dia a dia, às vezes não é nada,

**Henrique Luiz Sousa:** acha que é que não é nada, né? Eh,

**Ronaldo Dias:** né?

**Henrique Luiz Sousa:** eh,

**Ronaldo Dias:** Eu já tô aproveitando meu pré-férias aqui, tô marcando meu checkapzão já para dar uma geral na saúde,

**Henrique Luiz Sousa:** aí sim.

**Ronaldo Dias:** ver se o motor ainda tá funcionando bem, né?

**Renato Filippelli:** Interess.

**Henrique Luiz Sousa:** É.

**Ronaldo Dias:** Férias,

**Renato Filippelli:** Como assim?

**Ronaldo Dias:** férias. Sexta-feira ainda estou aqui, mas sabão partiu férias oficialmente começa na terça, tá? de terça-feira, dia 8.

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** É oito. Quantas dias você vai vai pegar?

**Ronaldo Dias:** Duas semaninhas. Duas semaninhas.

**Henrique Luiz Sousa:** Duas. Eh,

**Ronaldo Dias:** É,

  
  

### **00:03:08**

  

**Henrique Luiz Sousa:** beleza, hein?

**Ronaldo Dias:** então minha vez de descansar aí porque tá a galera aqui que é as cinco férias no ano e eu não pego uma, cara. Não sei que contrato doido esse que essa galera

**Henrique Luiz Sousa:** É, pô,

**Ronaldo Dias:** tem.

**Henrique Luiz Sousa:** eu ia pedir umas aulas para você aí que quando a gente quando começamos a trabalhar junto, quando formou Cor Component, você tava de férias, né? Agora já tá saindo de novo.

**Ronaldo Dias:** Tô saindo de novo,

**Renato Filippelli:** Eu

**Henrique Luiz Sousa:** Depois ensina a gente aí,

**Ronaldo Dias:** cara.

**Henrique Luiz Sousa:** ó.

**Ronaldo Dias:** Não, mas tem gente que tem um contrato melhor que o meu ainda. Tem gente que eu não se Isso que eu vendi férias, hein. Não façam isso, gente. Mas eu faço sempre. Eu falo que eu não vou fazer, mas eu faço.

**Renato Filippelli:** nunca deixei de fazer.

**Ronaldo Dias:** É a meta.

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** Eu quero me aposentar cedo. Então, trabalho agora para não me aposentar depois.

**Henrique Luiz Sousa:** esse é o plano.

**Ronaldo Dias:** Esse é o plano. Pô, descobri uma coisa que eu não sabia,

**Henrique Luiz Sousa:** É isso aí.

**Ronaldo Dias:** hein. Eh,

  
  

### **00:03:58**

  

**Henrique Luiz Sousa:** Hum.

**Ronaldo Dias:** quem vive de renda, pelo menos na acreditas, não pode usar renda de investimento como comprovação de renda.

**Henrique Luiz Sousa:** Ah, é.

**Ronaldo Dias:** É,

**Henrique Luiz Sousa:** Ah,

**Ronaldo Dias:** não sei se é geral,

**Henrique Luiz Sousa:** não sabia dessa,

**Ronaldo Dias:** né, acreditas?

**Henrique Luiz Sousa:** não é?

**Ronaldo Dias:** a gente tá tendo um squear com o pessoal de crédito,

**Henrique Luiz Sousa:** Aham.

**Ronaldo Dias:** formalização e comercial para ver porque que a gente tá negando gente,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** né? Eh, e um dos motivos é investidor,

**Henrique Luiz Sousa:** Caramba, cara.

**Ronaldo Dias:** só

**Henrique Luiz Sousa:** Porque essas pessoas têm um patrimônio gigantesco,

**Ronaldo Dias:** que

**Henrique Luiz Sousa:** né? É mais do que garantido que que vai receber.

**Ronaldo Dias:** é só que aí vem a ressalva, né? Beleza,

**Henrique Luiz Sousa:** Hum.

**Ronaldo Dias:** que tem um fator de liquidez, mas olhando bem, né?

**Henrique Luiz Sousa:** Hum.

**Ronaldo Dias:** A menos que a pessoa esteja muito imobilizada e ela tenha muita urgência, não faz sentido ela pegar o empréstimo eh se ela tem

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** dinheiro, porque ela vai pagar mais de juros do que o que ela vai conseguir fazer no investimento seguro,

  
  

### **00:04:57**

  

**Henrique Luiz Sousa:** Depende, né? Eh,

**Ronaldo Dias:** né?

**Henrique Luiz Sousa:** é,

**Renata Dias Batista:** Depende.

**Henrique Luiz Sousa:** depende muito do que ela vai fazer,

**Renata Dias Batista:** É.

**Henrique Luiz Sousa:** né? Mas em teoria sim.

**Ronaldo Dias:** teoria é se ela for abrir um negócio e tudo mais, eu concordo, mas pro uso geral, principalmente auto equity,

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** que é onde a gente tá vendo ali, que o montante vai relativamente pequeno, não acho que realmente não faz tanto sentido.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** E o pessoal me trouxe um negócio que eu fiquei meio assustado também, muita gente comprovando renda com um bet,

**Henrique Luiz Sousa:** Com bet.

**Ronaldo Dias:** que obviamente a gente também não aceita.

**Henrique Luiz Sousa:** Caramba,

**Ronaldo Dias:** É, você me surpreendeu. Ela falou:"Não, muita gente comprou,

**Henrique Luiz Sousa:** cara.

**Ronaldo Dias:** tenta comprovar a renda com movimentação financeira de bet.

**Henrique Luiz Sousa:** Pior que eu tenho um colega que ele já vive de bet deve ter uns 5 anos mais ou menos.

**Ronaldo Dias:** Nossa\!

**Henrique Luiz Sousa:** e ele ele fez um fez um curso de investimento em

**Natan Rodrigues De Oliveira:** S

**Henrique Luiz Sousa:** bet e aí tem todas as técnicas ali. que que ele eh sabe o momento que que ele vai fazer a a aposta dele ali e e que tem grande chance de retorno.

  
  

### **00:06:10**

  

**Henrique Luiz Sousa:** E ele falou que ele assina inclusive uma plataforma que analisa ali em tempo real o jogo e diz as tendências, né? Então, tipo, ah, eh, em geral, o jogo de futebol, sei lá, no final do primeiro tempo e no final do segundo tempo, tem uma tendência muito grande a sair gol. Então, nessas horas ele aposta lá, ele ele fala que ele compra o tempo lá, sei lá o que que ele faz de técnico, mas nessas horas ele vai apostando e ele vai ganhando dinheiro, cara. Tem tem muita gente que ganha com com a perda dos

**Ronaldo Dias:** Caraca, você é louco. Eu não, eu não,

**Henrique Luiz Sousa:** outros.

**Ronaldo Dias:** não, não faço nem day trade em ação. Quem dirá em viver de tigrinho?

**Henrique Luiz Sousa:** Verdade. Pois é.

**Ronaldo Dias:** Eu sou,

**Henrique Luiz Sousa:** Ah, se for o Corinthians tem uma tendência muito forte. Como é que é?

**Ronaldo Dias:** eu perdi o resto aqui

**Henrique Luiz Sousa:** de tomar o gol. Pois é, o São Paulo,

**Ronaldo Dias:** também.

**Henrique Luiz Sousa:** o São Paulo também é assim, cara. Se o São Paulo tiver ganhando de 1 a zer,

**Renato Filippelli:** que você ficou nervoso.

  
  

### **00:07:04**

  

**Henrique Luiz Sousa:** com certeza o jogo vai terminar 2 a 1 pro outro time. Então,

**Natan Rodrigues De Oliveira:** Calma.

**Henrique Luiz Sousa:** eh, e as chances são muito grandes ali para se apostar e ganhar um dinheiro, um bom

**Ronaldo Dias:** Ó, mas na Copa tava um tal de virar que tava uma loucura,

**Henrique Luiz Sousa:** dinheiro.

**Ronaldo Dias:** hein? Não sei se vocês repararam esse padrão aí, hein? Não sei se teve bet da Copa. Deve ter tido, né?

**Henrique Luiz Sousa:** Ah, deve, com certeza.

**Ronaldo Dias:** Deve ter tido.

**Natan Rodrigues De Oliveira:** Que mais teve?

**Ronaldo Dias:** Quem apostou nas viradas aí ganhou. Porque porque o que deu do dos favoritos começarem perdendo e virar o jogo não foi

**Henrique Luiz Sousa:** É. Uhum.

**Ronaldo Dias:** brincadeira.

**Henrique Luiz Sousa:** Ô, teve teve teve sim, cara. E teve até uma polêmica do do Vini Júnior lá, né? e disse que no jogo do Brasil e Noruega, ah, tem uma empresa de bet que patrocina o Vinícius Júnior. E aí essa empresa falou que se o Vinícius Júnior fizesse um gol naquele jogo, eles iam pagar tipo três para um, um negócio assim. Então tem teve bet e ainda tem umas suspeitas aí

  
  

### **00:07:56**

  

**Ronaldo Dias:** Tendencioso, hein?

**Henrique Luiz Sousa:** de fraude, de coisas de manipulação, né? Porque como é que eles iam pagar três para um ali se o cara fizer o gol?

**Ronaldo Dias:** É, é, gente, só dá para comprar a rifa da do do pessoal do bairro mesmo. Não dá para confiar nesses bet aí, não.

**Henrique Luiz Sousa:** Aj

**Ronaldo Dias:** Tem que colocar minha esposa nas bets. Minha esposa ganha tudo de rifa, mano. E só uns bagulhos que a gente não quer.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** Eu já ganhei uma viagem de um passeio em onde fica a fábrica. Eu esqueci, camaçaria, alguma coisa do tipo. É lá na Bahia. Só que não tinha o translado daqui para lá, era só lá. Ela comprou porque era o bagulho da igreja do tio dela de lá e ela foi só para ajudar. Ganhou.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** Aí minha esposa é diabética, ela já ganhou duas vezes sexta de Páscoa. E tipo, putz, é um terror aqui em casa, né? que é é o álcool pro alcólatra rolando Subiu de casa aqui em nossos cavalares, né?

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** E putz, a gente já ganhou, ela ganhou também um almoço num restaurante legal em São Bernardo do Campo.

  
  

### **00:09:10**

  

**Ronaldo Dias:** É perto, mas não tão perto. Ela fica comprando uns bug. Por que não comprar a rifa de um carro pra gente ganhar um carro? Uma coisa legal, né? Já ganhou tapete, já ganhou uns bagulh muito aleatório. Ela compra, ela ganha, mas não ganha nada que a gente queira tanto assim, né? Vou botar ela na bet, quem

**Henrique Luiz Sousa:** Pô, vai, vai lá na Avan.

**Ronaldo Dias:** sabe.

**Henrique Luiz Sousa:** Ô Ronaldo, eu fui, passei, passei por lá ontem e aí tá, eles estão fazendo agora o sorteio de uma BMW.

**Ronaldo Dias:** Caraca.

**Henrique Luiz Sousa:** Cada R$ 40 em compra na Avan você ganha um cupom para concorrer aí,

**Ronaldo Dias:** Caraca. Aí sim,

**Henrique Luiz Sousa:** ó.

**Ronaldo Dias:** hein.

**Henrique Luiz Sousa:** Vai que você já ganhou um carro novo aí,

**Ronaldo Dias:** Ô, eu já ganhei uma moto no shopping.

**Henrique Luiz Sousa:** ó.

**Ronaldo Dias:** Eu falando da minha esposa,

**Henrique Luiz Sousa:** Que da hora.

**Ronaldo Dias:** mas quem ganhou. Eu já ganhei uma moto.

**Henrique Luiz Sousa:** Legal,

**Ronaldo Dias:** Dia dos pais. Promoção dia dos pais.

**Henrique Luiz Sousa:** cara.

**Ronaldo Dias:** Fui comprou o presente do meu pai e sair com uma moto.

  
  

### **00:09:56**

  

**Ronaldo Dias:** Eu e a minha irmã em sociedade, né? Detalhe, nenhum dos dois era habilitado para dirigir moto, para pilotar moto. A gente comprou no Shopping Canduva, na zona leste, lá tem o Auto Shopping. Então eu peguei a moto e já arrastei a moto até o Auto Shopping e vendi ela por lá mesmo.

**Henrique Luiz Sousa:** Ah, legal, cara. Legal.

**Ronaldo Dias:** Eu Mas dá dá para ganhar alguma coisa de verdade esses sorteios aí,

**Henrique Luiz Sousa:** Pegou a grana.

**Ronaldo Dias:** pelo menos era, sei lá,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** 15 anos atrás quando eu ganhei,

**Henrique Luiz Sousa:** Aham. Bacana.

**Ronaldo Dias:** mas já ganhei um desse. Mas boa, turma.

**Henrique Luiz Sousa:** Legal. Vamos bora para

**Ronaldo Dias:** quiserem para del off topics aí que senão eu vou

**Henrique Luiz Sousa:** da

**Ronaldo Dias:** longe,

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** Alguém manda aí hoje? Eu mandei ontem.

**Ronaldo Dias:** ó.

**Henrique Luiz Sousa:** uma,

**Ronaldo Dias:** Estamos tendo revesamento aqui também.

**Henrique Luiz Sousa:** doulhe duas.

**Ronaldo Dias:** Aí

**Maicon Barbosa Fiuza:** Eu não.

**Renata Dias Batista:** Tô indo,

**Ronaldo Dias:** sim.

**Renata Dias Batista:** tô indo, gente.

  
  

### **00:10:45**

  

**Renata Dias Batista:** Tô indo. Já que vocês estão

**Natan Rodrigues De Oliveira:** Mí.

**Renata Dias Batista:** tão

**Henrique Luiz Sousa:** Se esperasse o três, eu iria.

**Renato Filippelli:** já fui esse ano já.

**Renata Dias Batista:** só vou uma vez por mês, então aqui. Ã, aqui tá comigo, tem essa aqui do token. deixar ela flegada pra gente poder ver se decide se vai mudar alguma coisa ou se vai deixar a si mesmo. Eh, a outra eh, que a gente tava ali testando ontem e tudo mais, a gente subiu hoje. Eh, e aí essa aí já finalizou, então a assinatura em tela já tá completa já. Essa daqui da Flag, eh, Érica sabe alguma coisa dela ou mais alguém?

**Erika Miwa Takahama:** Perdão que eu não tava por dentro dessa tesque não que flag.

**Renata Dias Batista:** Essa é a aqui o token demora para poder chegar no no

**Erika Miwa Takahama:** Ah, tá.

**Renata Dias Batista:** SMS.

**Erika Miwa Takahama:** É que o o Gui ele tava entrando em contato com o Vitinho para ver se tinha algum tipo de eh problema de usar assinatura em tela. Ele não me mandou nada. Eu acho que não tivemos resposta ainda. E tá meio de fora,

  
  

### **00:11:57**

  

**Renata Dias Batista:** M.

**Erika Miwa Takahama:** né? Acho que fica um pouco difícil. Eu posso dar uma perguntada aqui pro Vitinho?

**Renata Dias Batista:** Tá

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** Se quiser,

**Renato Filippelli:** é só,

**Henrique Luiz Sousa:** quiser,

**Renato Filippelli:** só um,

**Henrique Luiz Sousa:** eu pergunto para ele aqui.

**Renata Dias Batista:** beleza.

**Renato Filippelli:** só um ponto, não é demora na recebimento do token, né? Precisa clicar para

**Renata Dias Batista:** Isso é porque a gente já recebe uma vez,

**Henrique Luiz Sousa:** Erik,

**Renato Filippelli:** receber.

**Renata Dias Batista:** então a demora, na hora que você tá lá na tela, você acaba não recebendo de novo. Então você tem que reenviar.

**Renato Filippelli:** É que não chega o token,

**Renata Dias Batista:** Então isso o primeiro,

**Renato Filippelli:** né? Chega um link.

**Renata Dias Batista:** né, que chega, chega só o o um link com o token junto.

**Renato Filippelli:** É, não fica

**Renata Dias Batista:** E aí esse token vale ele vale 4 horas. Então a gente só ia conseguir receber mesmo o SMS depois dessas 4 horas.

**Renato Filippelli:** claro.

**Henrique Luiz Sousa:** então o link que chega é um link pra assinatura.

  
  

### **00:12:35**

  

**Henrique Luiz Sousa:** né?

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** E aí o token vem já vem no link,

**Ronaldo Dias:** Eu vem como quer string.

**Renato Filippelli:** embutido isso.

**Henrique Luiz Sousa:** mas não não é um não é o token que deveria vir, né? E aí o Gui ficou também de falar com a Iara lá do acho que é Iara, Iana lá da Click Sign. E sobre sobre esse ponto, eu vou dar um ping nela aqui, vou ver se como que tá o andamento disso também. Eh, se a gente utiliza o token para assinar, a gente precisa receber o token e não o link, né? E se a gente vai mudar, né, do token paraa assinatura em tela e aí aí tem a dependência do time de fraude ali para ver para validar se está tudo bem do ponto de vista de fraude essa mudança.

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** Acho que são esses dois pontos.

**Renata Dias Batista:** Eh, aqui no no card tá tá mais detalhado. Qualquer coisa você quiser pegar, Henrique,

**Henrique Luiz Sousa:** Угуm.

**Renata Dias Batista:** acho que dá para explicar

**Erika Miwa Takahama:** Eh, R,

**Renata Dias Batista:** melhor.

**Erika Miwa Takahama:** você conseguiu eh ver se teria como fazer um teste AB com a nova implementação de assinatela?

  
  

### **00:13:40**

  

**Renata Dias Batista:** Sim. Eh, o Henrique comentou ali, né, que a gente conseguia fazer através do Flexmi também. Sim,

**Erika Miwa Takahama:** Ah, boa. Perfeito,

**Renata Dias Batista:** só a gente planejar direitinho.

**Erika Miwa Takahama:** então.

**Renata Dias Batista:** Dá para fazer. Michael, eh, tem uma aqui em

**Maicon Barbosa Fiuza:** Boa, boa,

**Renata Dias Batista:** validation.

**Maicon Barbosa Fiuza:** boa. Eu vou pingar o pessoal de novo. Eu vi que ontem que o chamado foi para atendimento, ele ainda tava sem tag, né? Aí eu vou pingar lá o pessoal para ver se a gente tem alguma resposta já desse cara.

**Renata Dias Batista:** Всё.

**Maicon Barbosa Fiuza:** Tem esse primeiro que é temclude review aí, né, que é do evento de finalização. Esse eu subi um ajuste agora, Nathan tinha deixado uns comentários nesse PR aí depois puder revisar novamente, Natan, agradeço muitíssimo. E aquele que tá em doing, eu tinha aberto ele ontem, o Renato até tinha comentado lá que seria interessante a gente já fazer esse evento

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** lá na parte da da Creditage, né?

  
  

### **00:14:43**

  

**Maicon Barbosa Fiuza:** Já na na infraestrutura ela acredita não scd. Aí eu terminei de analisar se daria pra gente reutilizar o status updated que a gente já tem. E eu achei que é mais seguro a gente criar um novo ali mesmo,

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** porque que é usado hoje em dia nesse SNS, né? Ele só manda alguns status antigos lá pro BSP account, ali. Ele não utiliza os status que a gente tem hoje em dia para conversar com lapo. E com esses pontos aí eu vou fiz as alterações já, né, do tópico ali para ser a partir do créditos na USCD e vou mandar novamente para review ali. Aí também aproveitei e já fiz os ajustes na implementação, tanto no PSP account que vai consumir esse evento, tanto no BSP Conts que vai publicar, né? Eu vou testar esse cara e mandar a review ali.

**Henrique Luiz Sousa:** Ah.

**Renata Dias Batista:** Beleza. Aqui com o Natã tem eh essa aqui em calma aí.

**Natan Rodrigues De Oliveira:** Eh, podemos falar de consign ali isso daí. Eh, consignado, gente, eu não tô eu não tô vendo erros, tá?

  
  

### **00:15:58**

  

**Natan Rodrigues De Oliveira:** O pessoal tá assinando tudo mais. Eh, como eu comentei para vocês, a queda de originação de consignado foi mais acentuada por conta dos erros indecision que a gente estava tendo semana passada. Ontem, por exemplo, a gente já, eu deixei a flag ligada até umas 9 da noite, a gente teve uma conversão de 98%, foi bem bem acima da média, né? Mas eu vou ver com o Henrique certinho, o Henrique de Business Analytics de consignado, tá? Eu vou ver com ele ali certinho qual que foi o gráfico de hora em hora para ver se realmente foi tudo pós eh flag desligada ou se foi antes da flag, tá? Hoje eu tô fazendo um teste AB, tô tô com a flag em 50% pra gente ver amanhã qual que foi a taxa de conversão para cada para cada cenário, porque a gente ainda não sabe se o pessoal tem assinado ou não com a assinatura em tela, se caiu ou não por conta dos erros da semana passada. Aí, beleza, eu vou ver os dados de ontem e os dados de hoje também pra gente confirmar com mais certeza, tá? Com mais calma também. Beleza.

  
  

### **00:17:07**

  

**Ronaldo Dias:** Natã, acho que só um ponto, eh, eu acho que afetou benefícios também, tá?

**Natan Rodrigues De Oliveira:** M.

**Ronaldo Dias:** A gente teve uma disponibilidade da COD,

**Renata Dias Batista:** Так.

**Ronaldo Dias:** que é um birô que é consultado ao longo desse para acreditou todos os produtos, que bagunçou bastante as coisas no final de semana, no início da manhã de ontem, eh, e ontem à noite até hoje de manhã, tanto que rolou uns BOPs. Então, dependendo do ponto de conversão que você tá olhando, você tá olhando conversão todo,

**Natan Rodrigues De Oliveira:** Ah, não, e a gente tá vendo.

**Ronaldo Dias:** aí poderia poderia ter impactado desse desses problemas surgar a métrica,

**Henrique Luiz Sousa:** Так.

**Natan Rodrigues De Oliveira:** Ah, não.

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** Aham. Não,

**Ronaldo Dias:** Mas você tá olhando o contrato já mais paraa etapa final aí não acho que não deveria ter problema,

**Natan Rodrigues De Oliveira:** tá tranquilo. Isso. Boa,

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** boa. A gente tá olhando o contrato emitido versus assinado.

**Renata Dias Batista:** Так.

**Ronaldo Dias:** Ah,

**Natan Rodrigues De Oliveira:** Então tá,

**Ronaldo Dias:** perfeito.

**Renato Filippelli:** Okay.

**Natan Rodrigues De Oliveira:** tá bem pro final mesmo.

  
  

### **00:17:51**

  

**Ronaldo Dias:** Então, boa. Então acho que não deve ter feito não.

**Natan Rodrigues De Oliveira:** Beleza, tranquilo. Aí ainda sobre isso, só pr finalizar, é amanhã eu trago pra vocês mais Tá, porque eu realmente não sei se se a gente tá com problema, se a gente não tá com problema. E aí amanhã talvez a gente consiga acertar um pouco mais se os clientes estão gostando nessa dessa nova experiência ou não com esse teste AB feito hoje. Beleza? O de baixo que é o épico da SCD, ã, eu acho que pode fechar tudo, tá? Eu subi o o eu subi o PR gente eh excluir toda a lógica, todo, todo o processamento das filas de atualização de participant e colateral. Eu tô com PR aberto ali no banquinho também para para remover lá do lado deles. E o de baixo é os alertas do datadog. Eu também já subi ali com provisionamento via CRD, tá? Manda aí,

**Renata Dias Batista:** ไป

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** era do anterior. Não sei se ele terminou os seus. É melhor eu falar depois.

**Natan Rodrigues De Oliveira:** Não, pode, pode falar.

  
  

### **00:19:02**

  

**Natan Rodrigues De Oliveira:** Já

**Renato Filippelli:** Eh,

**Natan Rodrigues De Oliveira:** terminei.

**Renato Filippelli:** tá falando direto com a Malu sobre a porcentagem ali de rollout e se tá aderente ou não,

**Natan Rodrigues De Oliveira:** Não, não. Eu tô tô olhando o Quicksite,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** tô falando com o Henrique de BPA para ir sim pegar as porcentagens que ele tem ali dentro do intraday. E também tô falando com o Jonatas, que é o líder de CX, para ver se tem aumentado casos de clientes, de clientes entrando em contato, falando sobre assinatura, não tá recebendo link, tá com problema e a gente não teve aumento.

**Renato Filippelli:** Ah, eu queria trazer só um uma provocação aqui, acho que para todos. Faz sentido? O Natã tá puxando essa frente, não deveria, não sei, uma ajuda da Érica ou do Gui, o Gu tá fora, mas enfim. é muito mais pós desenvolvimento, né? Eu acho que não

**Erika Miwa Takahama:** Acho

**Henrique Luiz Sousa:** a gente tá fazendo a validação do que a gente tá do que a gente subiu,

**Renato Filippelli:** sei.

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** que

**Henrique Luiz Sousa:** Eh, entendo que não não foi dona ainda essa entrega, que a gente tem que garantir que ela tenha pelo menos uma conversão igual ao ao anterior, né?

  
  

### **00:20:06**

  

**Natan Rodrigues De Oliveira:** Угуm.

**Renato Filippelli:** Mas aí pode ter usabilidade mesmo, né? alguma questão de usabilidade do do processo,

**Henrique Luiz Sousa:** É

**Renato Filippelli:** não um técnico de fato, sabe? Por isso que acho que talvez a gente talvez envolver até o João tá de férias,

**Henrique Luiz Sousa:** boa.

**Ronaldo Dias:** Так.

**Renato Filippelli:** né? Mas ele era o design de lá. Sei,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** eu tô só provocando essa. Eu não tenho resposta não,

**Henrique Luiz Sousa:** Boa.

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** Eu acho que vale só isolar, desculpa, Erika. Só isolar que realmente não temos nenhum bug.

**Henrique Luiz Sousa:** Nenhum problema do nosso lado,

**Ronaldo Dias:** tem um problema, porque se a gente joga tipo mais a nível produto,

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** design, eh, eles provavelmente podem cair num cenário de usabilidade, tentar mexer na usabilidade e às vezes é um problema técnico, né? Acho que a gente só tem que cercar isso antes. Caso a gente tenha total certeza de que tá funcionando conforme o esperado, que não tem erro, que estamos com log de tudo, não tem nenhum ponto cego, aí eu acho que é é pertinente esse ponto, sim, tá Renato?

  
  

### **00:21:10**

  

**Ronaldo Dias:** Mas eu eu garantiria que não tem nada com total certeza.

**Natan Rodrigues De Oliveira:** Boa. Só para comentar, o rei, esse teste que eu tô fazendo hoje, né, de 5050, teste AB, é justamente para levar insumos amanhã pra Érica, para pegar uma visão dela ali melhor sobre essa jornada, porque realmente bug assim a gente a gente não tem só semana passada a gente tava com erros, só que aí a gente confirmou que não era da assinatura em tela, era do problema aí de decision. Então, por exemplo, ontem a gente não não tem erros, tal, os clientes estão conseguindo trafegar pela jornada, estão conseguindo acessar, estão conseguindo assinar tudo certinho. Aí a minha preocupação agora é justamente isso que você comentou, se realmente é uma feature que não tá aumentando como como esperado a taxa de conversão. Aí o teste AB de hoje vai servir justamente para isso.

**Erika Miwa Takahama:** Boa. Eh, acho que eu vou chover um pouco uma olhada aqui, porque eu comentar um pouco parecido com o que vocês falaram, que eu acho que talvez deveria ser alguma coisa um pouco mais dividida, talvez, né, de engenharia lá verificar se não tá tendo algum problema de eh mais técnico mesmo, né, de bug e tal.

  
  

### **00:22:21**

  

**Erika Miwa Takahama:** Eh, e aí, eh, eu acho que não só a gente aqui, eu e o Gui, mas também como a Malu e o João lá de tá acompanhando essa questão de métricas assim, de conversão, de usabilidade. A única coisa que eu tenho acompanhado mesmo é as métricas do Mixpani, que eu tô até até devendo um pouco porque eu comecei, mas não terminei. Eh, mas de outras gravações assim, eu não não tenho observado assim. E aí até Natan, se você tiver outros acompanhamentos, não sei se o Dotad Dog Run tá funcionando no no de consignado, não, né? Porque o o que tá rolando lá em Trust, que tá sendo bem legal, o Luiz também, ele tá eh implementou a certa no de documentoscopia e ele tava acompanhando com os runs e ele pegou bastante coisa, eu e ele, né, a gente tava acompanhando, a gente pegou bastante coisas de usabilidade do componente que a gente já foi ajustando assim. Então isso é um trabalho legal de se acompanhar depois do lançamento, né? E aí acho que nos futuros também, se a gente conseguir fazer esse acompanhamento com gravações, acho que é ótimo pra gente pegar esse ponto de usabilidade, mas acho que é uma bola dividida assim, não tem não tem muito certo errado.

  
  

### **00:23:31**

  

**Erika Miwa Takahama:** Yeah.

**Henrique Luiz Sousa:** Boa. Aí pelo pro run a gente nós teremos que avaliar com o time de benefícios para ativar, né? Ou não tem outro caminho, né? Para a gente colocar só no nosso componente, né?

**Natan Rodrigues De Oliveira:** É, pelo que eu vi, não, a gente teria que ativar lá do lado deles, porque o nosso não instancia um agente do do datadog.

**Renato Filippelli:** Hum. Por quê? M.

**Natan Rodrigues De Oliveira:** É assim que foi feito.

**Renato Filippelli:** Não, mas eu não vejo problema,

**Natan Rodrigues De Oliveira:** Mas aí a gente Sim,

**Renato Filippelli:** talvez em em curto prazo a gente fazer isso, tá? Se é uma necessidade

**Henrique Luiz Sousa:** deixar deixar ligado por sei lá 24 horas,

**Ronaldo Dias:** Eh

**Renato Filippelli:** nossa.

**Natan Rodrigues De Oliveira:** sim.

**Henrique Luiz Sousa:** avaliar as amostras Vi

**Renato Filippelli:** Ah, não, de alguma forma obter se tem uma sessão ativa,

**Henrique Luiz Sousa:** nada.

**Renato Filippelli:** usa a sessão e se não tiver a gente cria no ID de contract, sabe?

**Ronaldo Dias:** Так.

**Renato Filippelli:** Porque é uma,

**Ronaldo Dias:** О.

**Renato Filippelli:** como eles não estão na nova esteira, né? complicou um pouco, né?

  
  

### **00:24:29**

  

**Renato Filippelli:** Mas eu, como essa visão de assinatura tá no ID, acho que de alguma forma a gente conseguiria fazer um uma inteligência ali de se não tem da jornada a gente abrir uma nova, sabe?

**Ronaldo Dias:** Eh,

**Renato Filippelli:** um run a parte.

**Ronaldo Dias:** dúvida. Quando a gente tá falando run aqui, a gente tá falando do da gravação ou run eh observabilidade toda do front ali.

**Renato Filippelli:** Uhum.

**Ronaldo Dias:** A gente tá falando do session replay mesmo, né? Do run.

**Renato Filippelli:** Isso.

**Ronaldo Dias:** Eh, acho que só um ponto que vale a gente ter uma atenção ali, talvez seja interessante colocar só no componente, porque benefícios tem uma volumetria muito alta e essa é uma feature bem cara. Eh, então assim, se a gente liga talvez na esteira de uma forma mais geral para ver a jornada, eu acho que o custo explode, tá? Ah, e acho que tem um outro ponto, na esteira nova, a gente não conseguiu ligar para mais do que 25% a amostra de session replay, mesmo colocando 100% no projeto, ele só pega 25%, tá?

**Renato Filippelli:** É um um

**Ronaldo Dias:** Parece que é um guardio maior,

**Renato Filippelli:** profile.

**Ronaldo Dias:** acreditas, que deve travar a gente, provavelmente, tá?

**Erika Miwa Takahama:** Eh, Ronaldo, você você ficou sabendo alguma coisa se a Mix Penel e a gente vai ter essa session replays também?

  
  

### **00:25:43**

  

**Ronaldo Dias:** Eu

**Erika Miwa Takahama:** Porque eu lembro que quando a Rafa tava aqui, ela tava discutindo alguma coisa sobre isso na no Mixper, mas eu não sei se deu andamento.

**Ronaldo Dias:** ouvi algo a respeito também, mas eu não sei em que pé parou, tá?

**Erika Miwa Takahama:** Vou dar uma perguntada aqui para Carol outra vez.

**Ronaldo Dias:** É, eu acho que dá para dar uma sondada, mas eu chutaria que é o tipo de coisa que é muito legal de ter, mas é muito caro, custa muito caro para você manter. Imagina volume de dado gerado de a quantidade de sessões que a gente tem, né? Eh, então eu acho que mesmo sendo no mixpen, talvez a gente vai ter um algum N ali para fazer, mas não vai dar para ser tão abrangente, sabe? Pegar no patamar que a gente tinha quando colocou o Data Dog, eu acho que não vai acontecer porque ali era um ralo de dinheiro finito porque tava ligado para todo mundo, né? Não sei se quem tava aqui nessa época pegou. Era muito bacana, mas custava uma Lamborghini Galardo por dia. Então não tô brincando,

**Natan Rodrigues De Oliveira:** Que isso por dia?

**Ronaldo Dias:** mas não tô chutando aqui. Mas era muito caro.

**Natan Rodrigues De Oliveira:** Tá.

**Ronaldo Dias:** Era muito caro.

  
  

### **00:26:52**

  

**Ronaldo Dias:** Aí reduziram para um valor mais racional, tá?

**Natan Rodrigues De Oliveira:** Fechou aí. Então, eu eu tenho uma proposta, eh, É, a gente pode avaliar isso amanhã com os dados do teste AB de ligar ou não. Acho que faz sentido, né? Beleza.

**Henrique Luiz Sousa:** Acho que

**Natan Rodrigues De Oliveira:** Aí amanhã,

**Erika Miwa Takahama:** Acho que sim.

**Natan Rodrigues De Oliveira:** amanhã eu trago os dados,

**Erika Miwa Takahama:** É

**Henrique Luiz Sousa:** sim.

**Natan Rodrigues De Oliveira:** a gente vê junto

**Renato Filippelli:** M.

**Ronaldo Dias:** Boa.

**Natan Rodrigues De Oliveira:** ali.

**Ronaldo Dias:** E acho que um lado que tá, talvez a gente possa se apoiar também é um pouco do que você, acho que você já tava tentando pingar ali também, né, Natã? pessoa de tem vários nomes, acredit eh,

**Natan Rodrigues De Oliveira:** Isso.

**Ronaldo Dias:** business plan, analytics, essa galera é muito boa de análise e consegue talvez cruzar com outros fatores, talvez possa estar escapando da gente. Acho que pode ser legal a nível,

**Natan Rodrigues De Oliveira:** Sim.

**Ronaldo Dias:** se a gente não encontrar nada ali muito conclusivo, talvez a nível de produto e design, a gente talvez tentar pedir uma ajuda para pra galera de analíticos ali de benefícios, que eu não sei quem é, tá?

  
  

### **00:27:48**

  

**Natan Rodrigues De Oliveira:** É o Henrique e a Isabela Machado.

**Ronaldo Dias:** É o Henrique.

**Natan Rodrigues De Oliveira:** Eu vendo com ele já.

**Ronaldo Dias:** Boa. Então, show.

**Natan Rodrigues De Oliveira:** Tô vendo já. Fechou.

**Ronaldo Dias:** Boa. E turma, só para eu morrer de certeza aqui, a assinatura em tela a gente ainda não ligou no nov, né? A gente ainda tá resolvendo essa questão do do token, correto? Ou já tá ligado? que eu fiquei na dúvida,

**Henrique Luiz Sousa:** Não, o Gustavo não tá ligando isso hoje.

**Ronaldo Dias:** eu vi, mas liga junto aqui.

**Henrique Luiz Sousa:** Eu

**Ronaldo Dias:** Ele tá ligando a revisão de de proposta. Vai ligando um, vai os dois juntos,

**Renato Filippelli:** Tá,

**Henrique Luiz Sousa:** entendi que vai junto,

**Renata Dias Batista:** Isso.

**Renato Filippelli:** tá orquestrada pelo orquestrador.

**Ronaldo Dias:** tá? Boa.

**Renata Dias Batista:** Uhum.

**Ronaldo Dias:** Perfeito.

**Renata Dias Batista:** Ah.

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** Então, só pra gente acompanhar ali como é que tá a taxa de assinatura também, se a gente tá melhorando, tá igual ou tá pior. Acho que é legal a gente só para confirmar que foi

**Erika Miwa Takahama:** E na na esteira nova a gente vai conseguir ter o os runs?

  
  

### **00:28:38**

  

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** junto,

**Erika Miwa Takahama:** Vai, né? Porque os outros componentes a gente tem essa visão.

**Ronaldo Dias:** tem, só que é um sample também, né? 25%.

**Erika Miwa Takahama:** Aham. Tá.

**Ronaldo Dias:** Tá?

**Erika Miwa Takahama:** Boa.

**Ronaldo Dias:** Esse já tem. E tem no Hotir também, tá? Dá para pegar alguma coisinha no hotar.

**Natan Rodrigues De Oliveira:** Ô, gente, só para perguntar um ponto aqui, eu tô vendo que tá eh tem muitos pings ali em trader e tal. Eh, como é que tá isso? Vocês estão vocês estão precisando de ajuda? Tem alguma coisa ainda que contra que vocês tem que fazer ou já tá tudo certinho e o pessoal só tá fazendo rollout mesmo?

**Renato Filippelli:** Qual das 23s?

**Natan Rodrigues De Oliveira:** Ah, então é isso que eu ia perguntar. Tem alguma trad, tipo, tem alguma tem alguma pendência da gente que a gente precisa atuar?

**Renata Dias Batista:** Aí vamos lá, né? Acho que eu consegui acompanhar.

**Henrique Luiz Sousa:** pelo teu top,

**Renata Dias Batista:** Eu não vi nada de de conto.

**Natan Rodrigues De Oliveira:** Ah, não.

  
  

### **00:29:34**

  

**Natan Rodrigues De Oliveira:** Fechou,

**Henrique Luiz Sousa:** é,

**Natan Rodrigues De Oliveira:** fechou.

**Henrique Luiz Sousa:** as que eu estou acompanhando também não tem nenhuma pendência nossa, não.

**Ronaldo Dias:** Eu acho que tinha uma que acho que a gente já esclareceu que era como

**Natan Rodrigues De Oliveira:** Beleza.

**Ronaldo Dias:** Contracts usa a informação de de UF para registrar o Gravame. Eu acho que isso já tá respondido. Eh,

**Renato Filippelli:** Кака

**Ronaldo Dias:** eu não sei se tem alguma outra. Surgiu uma pauta ontem que eu nem sei se vocês já ficaram sabendo, mas tem que ver como a a gente vai operacionalizar isso ainda, que é, talvez a gente até faça vinner se lá em orchestration, tá? Tem que ver certinho como que como tocar o barco,

**Natan Rodrigues De Oliveira:** Amen.

**Ronaldo Dias:** que é relacionado aos débitos. A gente vai adicionar alguns débitos novos ali no na lista de débitos e muito provavelmente isso tem que ser também refletido em contracts para poder aceitar, tá? Mas eu acho que imagino eu que deve ser uma mudança simples, é onde olhava pro débito X, Y Z, vai usar, vai olhar também o W, R e tudo mais, algumas outras letras aí.

**Henrique Luiz Sousa:** que é aquela aquela trad que o Renan puxou também que ele fala sobre o creditor lá no no tipo do débito e a obrigatoriedade dele é ah,

  
  

### **00:30:47**

  

**Ronaldo Dias:** Não sei que não sei que trad essa, Renato.

**Renato Filippelli:** S

**Ronaldo Dias:** p\*\*\*\*.

**Henrique Luiz Sousa:** beleza.

**Ronaldo Dias:** Então, dos que eu tenho no meu radar são esses, tá? De mais intersecção, tá? Mas pode ser que tem mais coisas e só não tá não tô acompanhando no

**Natan Rodrigues De Oliveira:** Não fechou. Fechou.

**Ronaldo Dias:** micro.

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** É

**Renato Filippelli:** aí dando dando só um contexto um pouco fora de trads, assim, tem bastante coisa de estruturação,

**Natan Rodrigues De Oliveira:** que

**Renato Filippelli:** reestruturação, bastante coisa de cartão de crédito, que conceitos não estão se encaixando na arquitetura. Então, essas trads muitas vezes podem cair nesses cenários, tá? Então, acho que a o desafio nosso é conseguir eh organizar a casa.

**Natan Rodrigues De Oliveira:** tá.

**Renato Filippelli:** Acho que um Twitch seria mais ou menos

**Henrique Luiz Sousa:** Вот.

**Natan Rodrigues De Oliveira:** Não, fechou. Era, e era mais pra gente saber se tem alguma pendência assim,

**Renato Filippelli:** isso.

**Natan Rodrigues De Oliveira:** porque hoje hoje de manhã realmente eu vi muita coisa me pingando aqui e eu não consegui acompanhar, mas fechou. Como a gente aparenta não estar com pendências aí do nosso lado, tá tranquilo. Valeu, gente.

**Henrique Luiz Sousa:** Valeu,

**Ronaldo Dias:** Boa galera,

**Renato Filippelli:** Да.

**Henrique Luiz Sousa:** pessoal.

**Erika Miwa Takahama:** Valeu,

**Ronaldo Dias:** bom almoço aí.

**Erika Miwa Takahama:** pessoal.

**Renata Dias Batista:** A gente tem

**Natan Rodrigues De Oliveira:** Bom música para vocês.

**Henrique Luiz Sousa:** Bom.

**Ronaldo Dias:** Falou.

**Natan Rodrigues De Oliveira:** Oh.

**Maicon Barbosa Fiuza:** Valeu, gente.

  
  

### **A transcrição foi encerrada após 00:32:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr