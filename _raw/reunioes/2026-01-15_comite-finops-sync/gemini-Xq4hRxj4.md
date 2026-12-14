# ð Observações  

 15 de jan. de 2026

## Comitê FinOps - Sync

Convidados [](mailto:pedro.correia@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Mirella Rodrigues](mailto:mirella.rodrigues@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [](mailto:rodrigo.fidelles@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fernanda Romano Teixo](mailto:fernanda.teixo@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [~~Augusto Ikuta~~](mailto:augusto.ikuta@creditas.com) [~~Daniela Borges~~](mailto:daniela.borges@creditas.com) [~~Leandro Mendes Ferreira~~](mailto:leandro.ferreira@creditas.com)

Anexos [Comitê FinOps - Sync](https://www.google.com/calendar/event?eid=NmIxdDBsbW5jNmtlcDl0ZmcwZTlkaXN0bjlfMjAyNjAxMTVUMTcwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) 

Registros da reunião [Transcrição](?tab=t.bbpv4r5eg9iv) [Gravação](https://drive.google.com/file/d/1Nur0saNtzJ1U1o7NaaJ-pmKb3yDpZVgF/view?usp=drive_web) 

  

### Resumo

Jefferson Schwantes iniciou a primeira reunião quinzenal de acompanhamento FINOPS, focada em gestão e redução de custos em cloud, com o objetivo de alcançar uma economia de 10% até 2026. Marina Vital e Julia Franco Grimaldi apresentaram uma variação consolidada de custos com aumento de 3,67% ($8.000), destacando as contas Bank Fácil, Creditas Prod e Minuto como as de maior custo, e os serviços S3, GuardDuty e Redshift como os que mais contribuíram para esse aumento. Foi solicitado que os times usem a *label* \\\`FOPS Action item\\\\\` no Jira e a planilha SFOPS 2026 para rastrear iniciativas, além de revisar *workloads* e *namespaces* ociosos, com Mirella Rodrigues se prontificando a verificar o Airflow People.  
  
As principais oportunidades de redução de custo identificadas por Marina Vital incluíram a limpeza de volumes EBS não anexados e a revisão de instâncias RDS não utilizadas, e Julia Franco Grimaldi detalhou ações em andamento, como a desativação da conta de Sandbox de Fenalion e a reserva de Redshift. Renato Zannon sugeriu a migração de GP2 para GP3, e ele e Renato Filippelli discutiram com Rafael Leonardo e Marina Vital a necessidade de normalização das tags e a visualização dos custos de contêineres por tribe no CCM. Aurelio Saraiva e Renato Zannon levantaram a importância de *taggeamento* para diferenciar custos de infraestrutura nova *versus* antiga e a propagação de tags do Backstage para alocação de custos.

### Detalhes

  - **Contexto e Estrutura da Reunião de FINOPS** Jefferson Schwantes apresentou o contexto da reunião, explicando que ela é o primeiro encontro recorrente (quinzenal) do acompanhamento FINOPS. Este acompanhamento visa a gestão de custos, o nivelamento de conhecimento e o compartilhamento de ações de redução de custo entre as tribos com consumo em cloud. O comitê tem como objetivo uma redução potencial de pelo menos 10% no custo de cloud até 2026 ([00:03:00](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.mriw2kdydzqa)).
  - **Orientações Gerais e Ferramentas para Acompanhamento de Custos** Marina Vital detalhou as orientações gerais para a colaboração, incluindo a existência de um canal no Slack para dúvidas e oportunidades. Para rastrear as iniciativas, foi solicitado que os times adicionem a *label* \`FOPS Action item\` aos cartões do Jira relacionados à redução de custos AWS ([00:06:19](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.91bvfdf76ktt)). Além disso, foi criada uma planilha chamada SFOPS 2026 para sumarizar as ações e os *savings* projetados ao longo do ano ([00:07:45](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.2bk0g9dhpao6)). Todos os dados de custos apresentados são baseados na ferramenta CCM (Cloud Cost Management) dentro do DataDog, no ambiente de produção ([00:09:17](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.4ldksfax7bxw)).
  - **Variações de Custos Consolidados e por Conta** Julia Franco Grimaldi apresentou a variação de custos consolidada, observando um aumento de 3,67% (cerca de $8.000) no custo geral das organizações (Fintec e SCD) no período de 28 de dezembro a 11 de janeiro, em comparação com as duas semanas anteriores. Marina Vital detalhou os custos divididos por contas, identificando as contas Bank Fácil, Creditas Prod e Minuto como as de maior custo, e Security como a conta com maior aumento percentual ($800) ([00:12:06](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.xmweb37jnpvv)).
  - **Análise de Custos por Serviço** A apresentação sobre custos por serviço detalhou os serviços que mais contribuíram para o aumento e a redução de custos no período ([00:13:30](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.79masbknke8r)). Os serviços que mais aumentaram o custo foram S3, GuardDuty e Redshift, com destaque para a conta Bank Fácil. As maiores reduções foram observadas em Lambda, EC2 e RDS, nas contas Bank Fácil e Creditas Prod ([00:14:58](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.lxh9d4p15kfr)).
  - **Variação de Custos por Tribe e Custos de Contêineres Ociosos** Marina Vital e Julia Franco Grimaldi apresentaram o top 5 das tribes com maior variação de custo, que incluíram Data, Foundation, Insurancy, Home Equity e Fosec ([00:16:16](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.hnipf95sv3lq)). O custo de contêineres ociosos (*idle cost*) foi destacado, totalizando quase $4.000, e a equipe foi solicitada a revisar *workloads* e *namespaces* que consomem recursos de computação (CPU e memória) sem serem utilizados. Mirella Rodrigues se prontificou a pedir ao time dela para verificar o problema de estouro de memória no Airflow People, que Marina Vital identificou como uma área de interesse ([00:17:56](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.bvfobytcsg5n)).
  - **Oportunidades de Redução de Custos Mapeadas** Marina Vital destacou três oportunidades iniciais de redução de custo baseadas em relatórios da AWS e do CCM. As oportunidades incluem a limpeza de volumes EBS não anexados, que custam quase $3.000 por mês, com grande concentração na conta Minuto ([00:20:39](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.zbq2dlbhoydd)). Outras oportunidades são a revisão de instâncias RDS não utilizadas ($3.000 por mês) e a migração de *engine* estendido, com um potencial de economia de $4.000 a $5.000 por mês ([00:22:01](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.3efthdeiqilz)).
  - **Ações de Redução de Custos em Andamento e** ***Savings*** Julia Franco Grimaldi detalhou as ações em andamento, incluindo a desativação da conta de Sandbox de Fenalion, que gerará um *saving* de $600 por mês. Outras ações em andamento são a reserva de Redshift, com um *saving* projetado de $33.000 por mês, e a atualização de bancos com suporte estendido, economizando $5.000 por mês ([00:23:26](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.7vak17ot7azj)). Marina Vital complementou com a estimativa de economia de $13.000 por mês ao otimizar o *concurrency scaling* no Redshift ([00:24:39](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.99zoq9klg31j)).
  - **Discussão sobre Migração de GP2 para GP3** Renato Zannon questionou se o *upgrade* de GP2 para GP3 era específico para RDS ou EC2, ressaltando que essa é uma migração fácil de fazer, que melhora a performance e pode sair mais barata, sendo um cenário *win-win-win* ([00:25:50](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.c33ud7v1pyb9)). Marina Vital e Rafael Leonardo concordaram que essa ação pode ser incluída nas ações a serem acompanhadas ([00:27:05](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.qroli09ox4ew)).
  - **Visibilidade dos Custos de Contêineres por Tribe** Rafael Leonardo sugeriu que a visualização dos custos de contêineres ociosos fosse agrupada por tribe para facilitar a identificação de oportunidades de otimização ([00:27:05](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.qroli09ox4ew)). Marina Vital comprometeu-se a verificar no CCM como estruturar essa visão para o próximo encontro ([00:28:47](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.xjxw601gohrn)).
  - **Navegação no CCM e Otimização de Tags** Renato Filippelli compartilhou sua dificuldade em filtrar custos por tribe no CCM ([00:33:34](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.3ysywba2ewb4)). Rafael Leonardo e Marina Vital forneceram dicas sobre o uso do Explorer e a necessidade de normalizar as tags, pois as tags \`benefits\` e \`tribe benefits\` estavam gerando resultados diferentes, indicando que a deduplicação de valores no CCM poderia ser otimizada ([00:35:15](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.ozjmal72p08b)). A discussão levou à identificação de custos significativos na conta consignado, que teoricamente não deveria ter mais *workloads*, com RDS sendo o maior custo, mas também incluindo LB e EC2 ([00:38:17](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.e0l6mdny8itc)) ([00:40:30](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.qnk9kmkmldbn)).
  - **Sugestão de Taggeamento para Infraestrutura Nova vs. Antiga** Aurelio Saraiva levantou a necessidade de separar os custos da infraestrutura nova versus a antiga para produtos como Benefícios, Auto e Home, pois a criação de novos produtos eleva temporariamente o custo ([00:43:06](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.n2mr9dlhamkm)). Rafael Leonardo concordou que é possível convencionar uma nova *cost allocation tag* para diferenciar esses custos ([00:44:13](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.kbf0vo3dub8f)). Jefferson Schwantes reforçou que essa visibilidade é crucial para medir a meta de redução de 10% em relação ao custo de referência de 2025, distinguindo o aumento de custo devido a novos projetos ([00:45:27](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.lm6i9ojjzgo2)).
  - **Uso de Tags do Backstage para Alocação de Custos** Renato Zannon sugeriu que seria útil propagar algumas tags do Backstage, que já possui uma noção de agrupamento de sistemas, para serem usadas como tags de alocação de custos ([00:46:28](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.7hz8d37mfxgi)). Ele também explicou que o uso do prefixo \`tribe\` no Backstage tem o objetivo de tipar a *tribe* e diferenciá-la de *squads* ([00:47:47](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.1mib196j4i4q)).
  - **Encerramento e Próximos Passos** Jefferson Schwantes agradeceu a Marina Vital e Julia Franco Grimaldi pela estruturação da primeira pauta, reforçando que a agenda é colaborativa e deve ser enriquecida com a contribuição de todos. Ele encorajou a equipe a sugerir tópicos, compartilhar ações de planejamento e convidar outros colegas relevantes. A próxima reunião foi agendada para o dia 29 ([00:30:21](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.xnon2l7rbt2p)) ([00:47:47](https://docs.google.com/document/d/1LH9U1CqOHd2k2_rQ1e5t3dydSfEq8bU12FGXq4hRxj4/edit?ouid=108913238464406425154#heading=h.1mib196j4i4q)).

### Próximas etapas sugeridas

  - Mirella Rodrigues vai pedir para a equipe verificar a questão do Airflow que está com estouro de memória, para garantir que não haja problemas ou que eles não estejam causando algum problema.
  - Mirella Rodrigues vai estender o convite da reunião para o Leandro Principal, pois ele tem mais detalhes sobre as medidas que estão sendo tomadas para redução de custo.
  - Rafael Leonardo vai verificar a possibilidade de normalizar a deduplicação de tags no CCM para que "team" e "tribe" sejam a mesma coisa e facilitar as consultas de custo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=CNw0fcAyCIBfpWlQzciYDxIVOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 15 de jan. de 2026

## Comitê FinOps - Sync - Transcrição

### 00:00:00

   
**Renato Filippelli:** Olá,  
**Marina Vital:** Boa tarde. Tudo bem, Felipe?  
**Renato Filippelli:** tudo bem com  
**Marina Vital:** Tudo  
**Renato Filippelli:** você?  
**Marina Vital:** certo?  
**Paulo Henrique Amorim:** Boa tarde,  
**Marina Vital:** Boa tarde,  
**Paulo Henrique Amorim:** pessoal.  
**Marina Vital:** Paula.  
**Renato Filippelli:** Boa tarde,  
**Julia Franco Grimaldi:** Boa tarde, gente.  
**Jefferson Schwantes:** pessoal.  
**Marina Vital:** Mas eu não.  
**Renato Zannon:** Olá,  
**Paulo Henrique Amorim:** E aí, Zan?  
**Jefferson Schwantes:** Tarde.  
**Julia Franco Grimaldi:** Tarde.  
**Manoel Jose De Freitas Neto:** Boa tarde,  
**Paulo Henrique Amorim:** M.  
**Marina Vital:** Olá,  
**Aurelio Saraiva:** Oi, pessoal.  
**Renato Filippelli:** Boa tarde,  
**Paulo Henrique Amorim:** tarde,  
**Aurelio Saraiva:** Enquanto não começa aí, alguém consegue me dar contexto dessa dessa CC aqui? É que ela deve ter surgido de novo aí tava de férias.  
**Marina Vital:** antes quer passar เพ  
**Jefferson Schwantes:** Posso? Aham. Vamos lá. Eh, bom, dá um dá um breve contexto aqui. Então, a gente eh no planejamento aqui do no final do ano, quando a gente estava planejando as iniciativas aqui para Q1, Q2, uma das que a gente procurou priorizar aqui foi eh a estruturação de um acompanhamento de FINOPS mais próximo e mais frequente aqui junto com todos os times, tá?  
   
 

### 00:03:00

   
**Jefferson Schwantes:** Que tem consumo em cloud. Então, a gente acabou fazendo o kickof ali na última semana de dezembro, tava em férias ainda. E hoje é a primeira agenda dessa recorrência que a gente pretende eh fazer de forma quinzenal, tá? Então, a ideia aqui que a gente possa reunir pontos focais de cada uma das eh das tribos aqui que tenham o consumo cloud e para que a gente possa olhar de forma mais intencional paraa gestão de custos, para que a gente eh possa nivelar, né, o conhecimento, compartilhar aquilo que tá sendo eh que cada um dos times está fazendo de ações de de redução de custo e para que a gente possa também promover uma troca entre a gente, né? E aí, lembrando que eh lá o ano passado ali por volta de outubro, novembro também foi colocado ali como um objetivo de eh mirarmos uma redução potencial aí de pelo menos uns 10% no custo de cloud para o ano de 26, tá? Então a ideia é que a gente possa aqui eh a cada 15 dias estar olhando pra questão dos custos, olhando para as anomalias e que a gente possa eh tá mais próximo do tema, tá?  
**Aurelio Saraiva:** Valeu, obrigado pela atualização, chef.  
**Jefferson Schwantes:** Imagina  
**Marina Vital:** Boa. Eh, vamos esperar só mais um minuto.  
   
 

### 00:04:21

   
**Marina Vital:** A gente começa 2:05 já tá virando já. Aí a gente já dá um start aqui. Fecha os dentes. Fecha os dentes. Fechent. Boa, pessoal, a gente pode começar. Eh, antes de uma introdução ali, eh, a ideia é que a gente faça essa reunião aí de forma recorrente, né? Então, a cada 15 dias paraa agenda de hoje, a nossa nossa primeira agenda. Então, eu vou trazer aqui algumas orientações eh sobre o que que a gente espera aqui também da dos encontros, nossa forma de comunicação e depois a gente vai seguir apresentando ali as variações de custo das duas últimas semanas. Então, vai pegar o finalzinho ali de dezembro e o começo, primeira semana ali de primeira o comecinho da semana de janeiro dessa semana. Eh, também o que a gente tem mapeado ali, a gente teve uma reunião com a AWS em dezembro também com o nosso broker, que cuida, faz a gestão dos nossos pagamentos da WS. Então, a gente fez um mapeamento ali de algumas eh possíveis possibilidades ali da gente eh poder atacar e e colocar ali com ações. E também a gente já tem algum algumas eh iniciativas ah eh correndo em algumas áreas, né, aqui em Foundation, eu sei que também tem data. A gente vai passar um pouquinho por isso e no final a gente tem um espaço aberto ali.  
   
 

### 00:06:19

   
**Marina Vital:** Eh, se alguém quiser trazer algum case e eh levantar alguma discussão, pode ser em cima do que a gente vai apresentar aqui. Eh, não precisa esperar pro final. Se tiver alguma dúvida, conforme a gente vai apresentando, pode levantar a mão também e e tirar ali a dúvida. Eh, bom, aqui sobre as orientações gerais, eh, a gente tem um canal no SLEC, então, ah, além da agenda aqui, a gente não precisa só esperar esse momento para tirar alguma dúvida ou trazer alguma oportunidade ou ação ali que queira comentar relacionado a custos AWS. A gente tem esse canal, é um canal aberto, então todo mundo pode entrar ali e convidar outras pessoas. Eh, pra gente conseguir fazer o tracking das iniciativas. Eu sei que cada time trabalha com board no Gira. Eh, inicialmente a gente vai pedir para vocês eh adicionarem uma label dentro do card do Gira que vocês estão trabalhando. Se for relacionado a custo AWS e for uma oportunidade ali que vai envolver alguma redução de custo. A gente tá vendo com o time de PVM como estruturar isso melhor. De repente a gente conseguir ter um board no Gira. eh um camban ali para acompanhamento, mas de início eh ali pode adicionar uma label e depois a gente consegue fazer um filtro e buscar e compartilhar aqui com vocês como que a gente vai trabalhar mais para frente.  
   
 

### 00:07:45

   
**Marina Vital:** Eh, acho que cada ticket ali tem já o campo de de label. É bem simples de adicionar. A label que a gente vai usar é essa FOPS Action item, só marcar o ticket. E também eh a gente para facilitar a sumarização das ações e o custo que a gente vai ter ali, o custo, não, desculpa, o saving que a gente vai ter ao longo do ano, a gente criou uma planilha também chamada SFOPS 2026. H, essa planilha eu vou, ela tá compartilhada ali dentro do canal do Sle, tem um, um canvas ali com algumas informações. Eh, posso encaminhar aqui também, Julinha? Se tiver fácil, pode mandar aqui no chat, por favor. Eh, mas a ideia dessa planilha, posso até mostrar aqui, que eu tenho ela fácil. Boa. Tá um pouco pequeno. Só dar um zoom. Mas a ideia basicamente é isso, a gente conseguir sumarizar aqui para spoiler, né? A gente já tem uma ação aqui em foundation e aqui a gente vai passar ali qual que é ação que a gente vai trabalhar aqui nessa primeira coluna, ação de eficiência. Depois a gente pode informar o card no gira que a gente tá trabalhando, qual que é a Tribe, quando que iniciou a implantação e aqui o custo, né, o saving que a gente vai ter com essa ação ao longo do ano, distribuído aqui em 12 meses.  
   
 

### 00:09:17

   
**Marina Vital:** Eh, então, eh, assim, em resumo, identificou uma oportunidade dentro do time. Vocês vão ter um card dentro do gira do board de vocês, isso não muda. É, só adiciona a label para depois a gente conseguir puxar e adicionar aqui dentro da planilha, eh, pra gente poder sumarizar e acompanhando aí ao longo do ano eh essa ação pra gente poder ir contabilizando também. Aí vai facilitar bastante. E voltando aqui, eh, então a gente falou sobre a planilha. Ah, esqueci um ponto. Dentro da planilha, a gente tem uma outra guia ali que tem as oportunidades que a gente vai passar que estão mapeadas. Eh, fiquem à vontade para dar uma olhada também. E a ferramenta, né? Eh, só recapitulando, a gente tem uma ferramenta aqui para para conseguir fazer um acompanhamento. Todos os dados que a gente tá trazendo estão baseados ali no CCM, eh, que tá dentro do data Dog, no ambiente de produção. Então, essa é a nossa ferramenta oficial e a gente vai reportar os custos aqui olhando para ela. A gente não tá olhando diretamente pro C Explorer, mas o CCM ele tá plugado ali dentro das nossas contas de faturamento, eh, para facilitar. e ele tem outras features aqui que a gente eh ao longo dos dos encontros a gente pode ir compartilhando também.  
   
 

### 00:10:37

   
**Marina Vital:** Eh, e novamente, né, a gente falou bastante ali no kickof, as expectativas sobre o comitê, ah, principalmente a participação de todos, ah, eh, tanto ali no canal do Slec de forma C aqui nos encontros. Acho que as coisas só vão acontecer em conjunto, bem importante. E a gente tá colaborando também algumas ações aqui, eh, vão ser possivelmente compartilhada entre tribes, vai envolver eh essa colaboração entre os times. Então, é bem importante que não pode participar, eh, convide outra pessoa do time para poder eh entrar aqui no no na reunião também para sempre est acompanhando. Eh, eu acho que essa é as principais expectativas que a gente tem. E aí eu vou passar pra Julinha pra gente já entrar aqui na parte de variações de custos e trazer o reporting aí de como que foram essas duas últimas semanas aí do final de dezembro e começo de janeiro.  
**Julia Franco Grimaldi:** Boa. Eh, então, como a Mari já disse, a gente tirou todos os dados lá do do CCM. Então, tudo que a gente apresentar aqui vocês conseguem ver lá. Eh, tanto no CCM quanto no dashboard que a gente tem também, que é o Cloud Cost. Então vocês conseguem fazer o os filtros e e pesquisarem por lá também. Eh, esse primeiro print é dos custos eh da organization, tanto fintec quanto scd no geral.  
   
 

### 00:12:06

   
**Julia Franco Grimaldi:** Então ele consolida todos os custos de todas as contas que estão embaixo delas. Então falando ali do dia 13 de dezembro ou dia 27, é isso, né, Mari?  
**Marina Vital:** é do 28 a 11 de janeiro.  
**Julia Franco Grimaldi:** Eh,  
**Marina Vital:** E aí ele faz um uma comparação com as duas semanas anteriores a esse essa esse período.  
**Julia Franco Grimaldi:** boa. E daí em comparação com esses esses dois períodos, a gente teve um aumento ali de 3.67%, eh, dá mais ou menos 8.000. E ali embaixo a gente consegue ver também eh o quanto por cada organization contribuiu para esse aumento. E é basicamente isso.  
**Marina Vital:** Boa. E aí a gente refinando um pouquinho mais para entender aqui, a gente também tem os custos eh dividido pelas contas, né? Tanto das issos, não, eh da quinzena. Quinzena. Eh, e aí eu peguei dos dados desde o começo da semana, então ele foi de 28 de dezembro a 11 de janeiro. Ã, e aí aqui a gente tem esses custos divididos por as contas, né, que estão ali dentro das duas organizations. Aqui a gente consegue ver da da direita paraa esquerda, começando ali com a conta de bank fácil, ã, ali são os custos, né, que teve aproximadamente 100k nesse período, seguido da conta de creditas Prod com 50. Depois tem a conta da Minuto com 31.000.  
   
 

### 00:13:30

   
**Marina Vital:** Aí a gente vai paraa stagem 16K e ali ele vai quebrando um pouquinho eh nas outras contas. Mas a gente também aqui do lado direito na tabela, a gente consegue ver o percentual relacionado ao custo. Eh, 3% ali bem fácil, stop 3, né? a a conta da Creditas Prod com 2% de aumento. A gente também tem ali a conta de security, eh, que teve o valor não é tão expressivo, foram $800, mas ah, acaba a porcentagem sendo um pouco maior por conta da do valor total da conta. E ali embaixo também a gente tem a Shered Service. Próximo slide a gente vai comentar um pouquinho ali dos custos por serviço, se eu não me engano. Aí a gente entra no detalhe, mas por conta foi isso nessas duas últimas semanas eh de distribuição aí entre elas. Ozan é, Rafa. Sim, a gente vai trazer aqui também essa parte do do das VMes. Eh, Julinha.  
**Julia Franco Grimaldi:** Boa. Então, filtrando um pouco mais ali nos custos, a gente trouxe agora custo por serviço. A gente trouxe essas duas visões do que aumentou e do que diminuiu durante esse período. Eh, então ali do lado esquerdo o que aumentou, a gente teve ali dos mais eh ofensores S3, Guarduri e Radhift.  
   
 

### 00:14:58

   
**Julia Franco Grimaldi:** Eh, e do lado de cada um a gente consegue ver também as contas que mais contribuíram para esse aumento. Então, eh, ali é tudo bem que fácil. E passando paraa parte de redução, eh, a gente também teve ali uma redução de 0,98% eh do total ali. E também passando pelos que mais eh os mais ofensores, né, os que mais diminuíram foi damo de BEC2 e RDS. em bank fácil e creditas prod.  
**Marina Vital:** Boa, pessoal. Não sei se tá muito pequeno. Para mim tá pequeno aqui. Eu joguei para outra tela. Eu não sei se se tá dando para enxergar. Eu posso tentar dar um zoom aqui. Tá pequeno.  
**Julia Franco Grimaldi:** Tá um pouquinho ali para ver os nomes.  
**Marina Vital:** É. Ver se eu consigo dar. Eu não sei se no modo apresentação dá para dar um zoom.  
**Mirella Rodrigues:** A gente consegue dar o zoom aqui da da tela de visualização,  
**Marina Vital:** Boa.  
**Mirella Rodrigues:** ó.  
**Marina Vital:** Fechou. Então, Mirela. Depois nos próximos a gente dá uma olhada. É porque eu joguei por uma outra tela. Eu acho que a resolução ficou muito grande, mas boa. Eh, passando aqui então aí fazendo mais uma um drill dall sobre os custos, a gente tem pro tribe eh top cinco tribes aqui.  
   
 

### 00:16:16

   
**Marina Vital:** Aqui a gente fez um filtro em cima das do mesmo período, mas focando nas tribes que mais eh tiveram alguma porcentagem de variação de custo. ali com data, né, a gente tem um a gente tem uma um valor ali de 4.000 ou 5% de variação. A gente tem foundation, insurancy, home equity e também fosec. Eh, eu acho que tá muito relacionado também quando a gente olha aqui paraa parte dos serviços, né? Ah, a Julinha tinha comentado ou Rafa tinha comentado, esqueci, mas, por exemplo, a gente teve eh ali dentro da conta de SH Service, a gente tem um serviço de IVM, que é a parte de workspace. Eh, e aí ele teve um aumento que tá, se eu não me engano, aqui de 900 e pouco em cima do custo, mas provavelmente alguma máquina, alguma outra coisa que acabou subindo eh nesse período que foi maior do que o outro também. E aí acaba entrando aqui dentro dos das da quando a gente olha para tribe acaba às vezes refletindo também um pouco aqui. H boa. Acho que nem se é isso.  
**Julia Franco Grimaldi:** Boa. Agora passando por custo de contêiners. Então essa visão a gente também tira lá do CCM. Eh, basicamente o que a gente consegue ver aqui de de mais expressivo eh o custo que a gente tem de eh de comput ali que não tá sendo utilizado, que tá parado.  
   
 

### 00:17:56

   
**Julia Franco Grimaldi:** Eh, ali no meio a gente consegue ver que o idol cost, né, o custo ali de coisas paradas é 3.000 quase 4. E embaixo a gente consegue ver todos os workloads e namespaces que consomem mais esse esse custo aí de computagem tanto de CPU quanto de memória que realmente não tá sendo utilizado e tá gastando ali. Então só pedir para realmente a gente conseguir eh ver todos esses esses workloads e entender realmente se eles estão precisando de tudo isso ou realmente tá parado ali. não precisa ser utilizado.  
**Marina Vital:** Boa. E principalmente de CPU, né? Eh, inclusive tem a tem a app ali do Airf Airflow People que a gente reparou que ela tá, eu sei que aqui a gente fez o filtro paraas duas últimas semanas, mas por curiosidade eu dei uma olhada no mês de de dezembro. Eh, boa, boa. Verdade. Não pode ser também. Eh, conforme a gente vai for trazendo aqui nas nos próximos encontros, a gente vai eh conseguir identificar se realmente é a questão do do período ali também. Mas esse da Airflow a gente viu que ele tá estourando memória ali, né? Eu acho que tá tá precisando de mais do que tá ali no no limite.  
**Mirella Rodrigues:** Eu  
**Marina Vital:** Acho que seria interessante dar uma olhada também para para não ter nenhum nenhum problema se aqui já não tá causando algum.  
   
 

### 00:19:24

   
**Mirella Rodrigues:** vou pedir pro time dar uma olhadinha, tá Marina? Esse fica com o meu time.  
**Marina Vital:** Boa. Beleza, Mirela. Se precisarem de alguma ajuda para filtrar lá no CCM também pode contar com a gente. Ã, é isso aqui a parte de contêiner. Ã, Julinha, era contigo esse? Não lembro. Era comigo ou eu cortei?  
**Julia Franco Grimaldi:** das oportunidades.  
**Marina Vital:** É, era comigo, né? Boa. Eh, pessoal, a gente passou pela parte de variação de custos ali das duas últimas semanas. Alguém tem alguma dúvida? Quer trazer algum ponto? Boa. Eh, vou continuar então. A, boa. Diga lá, Rafa.  
**Rafael Leonardo:** deixar para falar depois. Eu falo da parte de discussões que eu vi que vai ter na agenda.  
**Marina Vital:** Tá, então beleza. Eh, bom, aqui eu tinha comentado ali no início, né, a gente fez eh dezembro ali, a gente ficou preparando, fazendo um planejamento também para entender o que que a gente teria de oportunidade. Eu acho que não vai se limitar a isso. Aqui são eh dados que a gente tirou ali dos relatórios compartilhados pela WS, também do CCM, que tá conectado a WS.  
   
 

### 00:20:39

   
**Marina Vital:** Eh, mas eu queria destacar aqui três coisas. Eu acho que no próximo a gente vai falar ali do do que já tá em andamento, mas dentro dessas ações, lógico que a gente precisa entender o que que vai fazer sentido, eh, em que momento vai fazer sentido também a gente olhar para isso. Mas, eh, eu acho que inicialmente vai fazer muito sentido a gente olhar paraa questão de limpeza, né, senizar o que a gente não tá usando. Eh, a gente tem a questão de volumes EBSs que não tão ataxados. Eh, até esses dados são de nov de dezembro, mas quando a WS compartilhou com a gente já tava algum tempo com esses volumes eh sem tá em uso. É esse item aqui que tem um custo eh de quase $ 3.000 mês. Acho que seria interessante a gente olhar, principalmente dentro daquela planilha de ações. Ali tem os detalhes das contas, mas a o grande a eh quantidade ali na conta dá minuto eh de volumes. Então a gente precisa dar uma olhadinha também para ver se faz sentido manter ou fazer um snapshot ali e excluir esses discos. Ã, a gente tem também eh RDS, né? A gente tem RDS ali que não tá em uso. A gente tem um script que roda, eu acho que vocês já notaram ali no canal do Slack, que ele notifica, fala que vai desligar a instância, mas ele não exclui a instância.  
   
 

### 00:22:01

   
**Marina Vital:** ele só desliga e aí a WS depois de uma semana ela liga, aí o script vai desliga e fica nisso. Então, mas a gente tem um valor aí eh de 3.000 mês também que a gente pode dar uma olhada. Boa, boa, Jonatas. Eh, e aí a gente tem esses esses RDS aí que a gente pode dar uma olhada também, ver se faz sentido manter ou já eh direcionar para fazer a exclusão deles depois do backup, tá? Eh, um outro ponto também ali a gente tem parte de tem quase quatro tem 4 ou 5.000 por mês nesse ponto eh sobre migrar a engine estendido. Vou falar, a gente vai falar um pouco mais no próximo slide, eh, que eu sei que já tem ação aí de de data olhando para isso, mas destacar esses, eh, depois a gente pode comentar mais se alguém quiser trazer ali para pro último slot da agenda, pra gente falar sobre as discussões. Eh, e novamente aqui não eh é tudo, lógico que a gente vai ter mais oportunidade ao longo aí dos meses pra gente poder discutir. A gente conta muito também que vocês eh, como owners aí dos das aplicações também tragam pra gente esses inputs aqui pra gente poder eh discutir e ações em andamento.  
**Julia Franco Grimaldi:** Boa. Eh, a gente vai falar aqui de algumas ações que a gente tem mapeadas, então não necessariamente é todas.  
   
 

### 00:23:26

   
**Julia Franco Grimaldi:** Inclusive, se vocês quiserem compartilhar com a gente, a gente tá aberto para ouvir e a gente acompanhando. Mas falando do que a gente tem, a gente tem a desativação da conta de Sandbox que tá com a gente de Fenalion. a gente tinha um custo ali de 00 por mês, então a gente vai ter essa redução. A gente tem também a reserva de red shift que a gente vai fazer, que vai dar um saving pra gente de 33.000 1000 por mês. Eh, tinha alguns bancos também que tavam com suporte estendido, com a versão de suporte estendido, que a gente vai atualizar e vai ter um saving de 5.000 por mês. E também tem algumas ações de redução ali no S3, que vai trazer um saving de 14.000  
**Marina Vital:** Boa, Julinha. E se alguém de data quiser comentar sobre essas duas ações, eu acabei de pegar lá no nosso canal que a a Cléo compartilhou. Eh, mas se alguém quiser trazer mais algum detalhe aqui, eu ia pedir também para pro pessoal de DBRE e de data plataforma adicionar na nossa planilha de ações eh esses dois itens aqui. Eh eh seria legal a gente ter lá na planilha. E aí eu queria voltar muito rapidamente que eu vi que o Zanon perguntou sobre o concorrência scaling.  
   
 

### 00:24:39

   
**Marina Vital:** É só para confirmar que o Rafa respondeu, mas sim, é shift. Eh, esse valor aqui estimado, né, de economia por mês, foi uma conta que eu fiz, lógico que pode ser para mais ou para menos, mas a gente tinha um valor mais ou menos fixo, acho que até antes ali de agosto que a gente tava gastando mais ou menos uns 30.000 000 eh de concorrência scaling. E aí a gente veio esse valor veio aumentando eh ali ao longo dos meses. Eu vi que em dezembro a gente chegou a bater 57.000. Eh, sei lá, se a gente colocar um target aqui de tentar olhar para isso de sei lá, 20%, a gente vai chegar próximo desse valor aí de 13.000 1000 por mês. Eh, assim, eh, lógico, eu tô falando aqui, mas, eh, o pessoal de dato, eu sei que a gente subiu uma trad ali no canal também que a gente comentou sobre isso, eles já têm isso mapeado ali, mas também se quiserem eh trazer algum comentário, fiquem à vontade também pra gente poder ajustar depois eh esse saving aí, tá bom?  
**Mirella Rodrigues:** Boa. Para não parecer que eu não tô me posicionando, é que normalmente o time que cuida da plataforma tem um pouco mais de contexto sobre isso, né?  
   
 

### 00:25:50

   
**Mirella Rodrigues:** O time da Cléo mesmo e do Leandro Principal. Inclusive, acho que o Lê não tá nesse invite. Eu vou estender para ele. Eh, acho que vai ser importante ele participar também,  
**Marina Vital:** Não,  
**Mirella Rodrigues:** porque ele vai ter todos esses detalhes de das medidas que estão sendo tomadas para redução de curso do lado de cá, sabe?  
**Marina Vital:** perfeito,  
**Mirella Rodrigues:** M.  
**Marina Vital:** Mirela. Bom, aí a gente a gente consegue conversando sobre isso também, mas eu achei importante trazer aqui também pra gente ter isso mapeado. E aí eh eh esses foram os valores iniciais que a gente pegou ali nos relatórios, mas eh com certeza eles vão mudando aí ao longo do tempo. Beleza? Eh, aqui a gente passou pelas ações em andamento. Alguém quer trazer algum comentário? Eh, bo vai lá no  
**Renato Zannon:** Todo mundo. Eh, eu ia fazer uma pergunta, na verdade, eh, você pode voltar lá na lista de de recomendações, Marina, por favor.  
**Marina Vital:** volto  
**Renato Zannon:** Tem uma ali que é sobre upgrade de GP2 para GP3. Eh, vocês sabem se isso é sobre RDS especificamente, se é sobre C2 no geral, sobre todos os EBS?  
**Marina Vital:** Ô, a gente consegue puxar aqui, Zan.  
   
 

### 00:27:05

   
**Marina Vital:** Eh, ainda tem tempo. Hã, colocar aqui esse dois.  
**Renato Zannon:** C2 tá não ia comentar porque me chamou atenção porque essa é uma migração muito fácil de fazer. Eh, inclusive uma que dá para fazer sem down time nenhum. E é um dos poucos casos na WS que você faz uma migração, ganha melhor performance e ainda não gasta dinheiro. Pode inclusive sair mais barato. Então é win win win assim, realmente GP2 para GP3 não é nem pensar, é só fazer. E aí, por isso meia dúvida,  
**Marina Vital:** О.  
**Renato Zannon:** porque salvo engano, no caso de RDS, a gente tem que agendar pro pra janela de manutenção, mas CC2 dá para fazer online.  
**Marina Vital:** Boa, boa. Eu acho que é um ponto que a gente pode eh já colocar ali nas ações para dar uma olhada, né, Rafa?  
**Rafael Leonardo:** Total.  
**Marina Vital:** Você ia comentar sobre outra coisa,  
**Rafael Leonardo:** É, eu ia, na verdade,  
**Marina Vital:** Rafa?  
**Rafael Leonardo:** quando a gente tava vendo, se você puder voltar paraa sessão de contêiners ociosos aí, eh, uma coisa que me pegou é que tem e a gente tá olhando o top invertido, né, tipo aplicações com maior compute cost, mas se a gente conseguisse ter visualização disso por tribo, eh, seria muito mais fácil de entender o tamanho da oportunidade como um todo.  
   
 

### 00:28:47

   
**Rafael Leonardo:** que a gente tem de otimização aqui. Acho que eh, pô, olhando por cima de airflow, por exemplo, nesse screenshot, a gente tem uns 500, mas isso acaba ficando pulverizado em eh pequenas pequenas linhas  
**Marina Vital:** Uhum.  
**Rafael Leonardo:** de 50 aqui ou 60 ali. Yeah.  
**Marina Vital:** Boa, boa, Rafa. Eu vou dar uma olhada lá no CCM. Eu sei que a gente consegue adicionar eh dentro desse dessa future de contêiner, a gente consegue adicionar as labels. Eu só não lembro se ele agrupa nessa visão. Eu acho que ele vai deixar distribuído, tipo, é, preciso ver, preciso ver. Se a gente tirar o namespace, talvez ele agrupe ali, ele traga pelo menos junto a parte de por trib, mas eu dou uma olhada e no próximo a gente traz nesse formato. Bom, aqui a gente recados novamente, né? Tipo, eh, se tiver algum time tiver também, eh, com alguma ação em planejamento, eh, o que queira trazer aqui, seria importante, compartilha com com a gente, eh, adicionar na planilha e também pôr a label lá dentro do card. Boa. Eu acho que ele tava em Zanol. Bom, mas eh eu acabei só pegando do que tava no na no invite que tava no kickoff, mas eu acho que deve ter ficado de fora, mas eu adiciono ele aqui também pros próximos.  
   
 

### 00:30:21

   
**Marina Vital:** Boa, gente. Agora eu acho que a gente passou por tudo aqui. Eh, show. Eh, aí a gente tem um espaço aqui na agenda para, se alguém quiser, compartilhar, trazer algum case e comentar sobre algo que a gente conversou, eh, sei lá, tirar dúvida do CCM. Acho que pode ficar à vontade aí.  
**Jefferson Schwantes:** Bom, eu vou eu vou aproveitar o enquanto o pessoal pensa aí. Primeiro eu que eu eu queria, pô, dar os parabéns aqui pr pra Marina e pra Julinha, que construíram aqui a a primeira pauta dessa agenda, né, como a gente comentou,  
**Marina Vital:** Ok.  
**Jefferson Schwantes:** a gente tá tá começando. Eh, e essa aqui é uma é uma construção, né? Então, obviamente que essa agenda a gente tem expectativa que ela possa evoluir. Então, hoje formato inicial aqui que as meninas estruturaram e trouxeram, mas a gente conta muito também com a colaboração de vocês. Pô, tem algo que vocês da pouco sentiram falta aqui ou gostariam de ter visibilidade? Bom, mandem a sugestão aqui pra Marina, pra Júlia, podem mandar direto no canal lá de novo. Aqui é uma, a gente tá se propondo, obviamente, a puxar a iniciativa, o processo, essa cadência aqui, mas a a dinâmica da agenda é a proposta é que ela seja de fato muito colaborativa e que a gente possa ter esse espaço aqui para discutir as oportunidades.  
   
 

### 00:31:53

   
**Jefferson Schwantes:** Então, essas que a Marina eh trouxe ali são, obviamente, oportunidades que a gente mapeou eh junto com a WS. são aquelas muito padrões, digamos assim, de mercado, né? Mas a gente sabe que eventualmente uma ou outra área está da pouco pensando eh numa iniciativa que tem um grande potencial de fazer uma modificação e que pode ter um um impacto real aqui. Então, a proposta é que tragam isso, tragam essa visibilidade também para essa agenda. Eventualmente alguma outra squad para aqui, vai poder também ter um insight e poder também executar as suas ações, né? Eh, então o pedido é eh ajudem a a criar a pauta dessa agenda, ajudem a enriquecer as discussões. Ontem mesmo teve eh um desenvolvedor ali que mandou uma um questionamento lá no canal de Prodtec. A gente já procurou direcionar também pro canal de Finops para que a gente possa centralizar lá essas discussões, né, para que o encontro vai ser quinzenal, mas mas as discussões, a ideia é que elas aconteçam no dia a dia, né? a meta é bem desafiadora, então é importante a gente poder colaborar. O ponto da planilha também que a que a Marina eh passou ali é muito pra gente de forma muito fácil conseguir depois chegar ao final de cada mês e conseguir consolidar tanto de forma a demonstrar financeiramente quanto que a gente vai poder capturar de eficiência, mas principalmente a gente quer depois poder reportar e dar visibilidade de quais ações cada tribo está fazendo, né, de forma centralizada e não somente repor portes isolados, como a gente acaba eh fazendo hoje.  
   
 

### 00:33:34

   
**Jefferson Schwantes:** Então, óbvio que cada ação executada aqui, independente da área que seja, os créditos vão ser totalmente atribuídos a quem executou, a quem tá entregando, a quem tá ajudando a a consolidar esse número, tá? Então, só queria reforçar muito aqui, que é uma agenda de todos e colaborativamente a gente vai construir a evoluir ela, tá?  
**Marina Vital:** Boa, Jeff. Eh, Filipell, sim, a gente pode fazer eh filtrar tudo de benefícios. Aham.  
**Renato Filippelli:** Se você quiser, eu posso compartilhar aqui se fizer  
**Marina Vital:** Tá, pode,  
**Renato Filippelli:** sentido.  
**Marina Vital:** pode sim. A gente ainda tem um tempo, então fica à vontade.  
**Renato Filippelli:** Eu vou roubar a  
**Marina Vital:** Fechou.  
**Renato Filippelli:** apresentação.  
**Marina Vital:** Угуm.  
**Renato Filippelli:** Bom, ã, eu entrei no CCM de produção, né? E aí, basicamente, o que que eu vim fazer aqui? Eu vim filtrar que que é tribe benefíci benefíci para listar somente de  
**Carlos's Fathom Notetaker:** Yeah.  
**Renato Filippelli:** benefícios, né? Eh, e ele traz só o S2. Então, não sei se tem alguma parametrização que a gente não fez de configuração nucliditas núcleon ou se eu tô usando algum filtro errado para tentar chegar no no nos  
   
 

### 00:35:15

   
**Marina Vital:** Aham.  
**Renato Filippelli:** recursos,  
**Marina Vital:** Boa. Eh,  
**Renato Filippelli:** sabe?  
**Marina Vital:** e essa parte do do sumaria aí do início do CCM, eu confesso que eu não costumo utilizar por aí os filtros. Eh, eu acho que é como dica, você pode usar a parte de Explorer, ela tá dentro de analyzer ali. E aí ele vai direto na tag, porque ali eu vi que ele tá usando o team e você tá pondo a tribe. Eu acho que pode ter um um algum problema dele correlacionar, mas aí dentro do Explorer você consegue usar as tags, né, para para fazer o filtro e também para para agrupar.  
**Renato Filippelli:** Угуm.  
**Marina Vital:** Então, por exemplo, aí no search, nesse campo, você pode pôr a tribe, eh, ou pelos botões também, parece como team, né, também é tentar usar o campo sem usar os os campos prontos, usar a parte do search, pode colocar como tribe que vai ser ali o nome dois pontos e a e o valor da trade.  
**Renato Filippelli:** Hum, boa.  
**Marina Vital:** Acho que é isso.  
**Renato Filippelli:** Já já trouxe mais coisa.  
**Marina Vital:** Aham.  
**Rafael Leonardo:** Mas, pô, foi foi interessante ter visto isso porque tem um tem um eh os agrupamentos do CCM eles são parametrizáveis, então a gente consegue fazer deduplicação de tag e aí consequentemente fazer com que tinbe sejam a mesma coisa e tenham menos valores.  
   
 

### 00:36:54

   
**Rafael Leonardo:** Eu vi que tem um benefits e um tribe benefits. Eh, acho que se você incluir os dois valores, pô, é, na verdade, você pode dar um, você pode ir dando or aí e e aí a gente vai conseguir ir somando esses valores, mas pelas diferenças, tipo, é, team benefits deveria ser a mesma coisa que tribe benefit,  
**Renato Filippelli:** อื  
**Rafael Leonardo:** você deveria estar vendo custos com uma mesma query. Se isso não tá acontecendo agora, a gente tem margem para otimizar o nosso a nossa deduplicação de valores.  
**Renato Filippelli:** a gente tá  
**Rafael Leonardo:** Coloca team benefits também. Team é dos pontos tribe benefits. Vamos ver se o valor sobe aí. Por enquanto tem 5K.  
**Renato Filippelli:** Mais uma. Eu não entendi. Perdão.  
**Rafael Leonardo:** eh, na verdade é coloca tin ao invés de tribe.  
**Renato Filippelli:** Ah,  
**Rafael Leonardo:** Boa.  
**Renato Filippelli:** tá.  
**Rafael Leonardo:** Dois pontos tribe benefits, que acho que é o que você tinha colocado aí, cara. Subiu de cinco para 5300. Eh, dá pra gente duplicar isso daqui mais e aí consequentemente você vai tá ter que dar menos voltas para chegar nesse resultado. Não só você, mas, pô, todo o restante da galera também.  
**Marina Vital:** É, inclusive, é, ô, desculpa de cortar, Felipe, L, eu ele, eu acho que esse tinha é de uma tag do data Dog, né, Rafa?  
   
 

### 00:38:17

   
**Marina Vital:** É isso.  
**Rafael Leonardo:** Sim.  
**Marina Vital:** É, aí ele fazendo ali as a WS,  
**Rafael Leonardo:** Eh,  
**Marina Vital:** as provider WS e o Data Dog.  
**Rafael Leonardo:** e aí ali em dimensão a gente tá olhando para provider name e service name, mas, pô, você pode agrupar por outras dimensões. Se você mudar para name, por exemplo, eh, você vai conseguir ver, pode remover esses dois primeiros. Ah, pô,  
**Marina Vital:** Eu  
**Rafael Leonardo:** na me pegou, hein? Na é duro, cara. Será que não é account name o nome da tag? Deve tá como  
**Marina Vital:** uso a WS Member account name.  
**Rafael Leonardo:** sub.  
**Marina Vital:** Eu sei que é grande, mas eu sei que essa account name ela só funciona paraas contas que a gente tem conectado dentro do data Dog, tipo, senão e a essa ele traz  
**Rafael Leonardo:** OK. É,  
**Marina Vital:** todas.  
**Rafael Leonardo:** daí a gente consegue ver melhor o que que tá vindo de cada conta. Então, pô, tem workload de benefits em SCD Staging, SCD Prod. tem um custo vindo lá bem fácil. Eh, tem custos em ACD Pro, mas o maior custo de todos, não sei se é uma surpresa para vocês, mas tá na conta de consignado. aquela que em teoria não tem É,  
**Renato Zannon:** Aquela em teoria não tem mais workload, né?  
   
 

### 00:39:36

   
**Renato Zannon:** É isso mesmo.  
**Rafael Leonardo:** e você me pegou  
**Renato Filippelli:** É, na verdade a gente tem só o privado que acabou descontinuando,  
**Renato Zannon:** Agora  
**Rafael Leonardo:** agora.  
**Renato Filippelli:** né, o produto, mas todo o ecossistema ainda tá no ar por conta de antecipo.  
**Aurelio Saraiva:** É, mas a gente só tem RDS  
**Renato Filippelli:** Não sei se é  
**Aurelio Saraiva:** lá.  
**Renato Filippelli:** no consignado.  
**Aurelio Saraiva:** Sim,  
**Renato Zannon:** é porque as mesmas aplicações legadas foram ligadas pro  
**Aurelio Saraiva:** tem malhada.  
**Renato Zannon:** núcleo.  
**Aurelio Saraiva:** Sim.  
**Rafael Leonardo:** É,  
**Renato Zannon:** É,  
**Rafael Leonardo:** cara,  
**Renato Zannon:** cara, dá para tirar a prova do nove aqui.  
**Rafael Leonardo:** tirar dos nove aqui, se você quiser, se você puder, só se mutar. Não, obrigado. Eh, você pode fazer o drill down aí. É, clica no account ali no name account member name, o consignado. E aí dá para isso aí, filter by. Aí você consegue adicionar esse cara no filtro. E aí lá em cima você pode mudar o agrupamento para service, que é o que tava antes, service name. E aí a gente vê qual que é o service que tá sendo,  
**Renato Filippelli:** Eu  
   
 

### 00:40:30

   
**Rafael Leonardo:** acho que é service name sem\_. Pô, isso podia ser melhor, né?  
**Renato Filippelli:** não tô ajudando muito também, né?  
**Rafael Leonardo:** Cara, o problema do datadog dá tantas opções diferentes, é que são muitas opções diferentes. Eh, é aí. Eh, eh, é isso. Eh, o maior custo de todos os RDS, mas, pô, ainda tem uma quirela aí de LB, de EC2 e até de Cloud Watch que são significativos, cara. Talvez tenha uma low hang fruit aqui. Se ficou algum LB para trás que não deveria, mas estar no ar, dado que a gente só tem RDS lá.  
**Renato Filippelli:** De boa.  
**Aurelio Saraiva:** Eh, o SC2 ali, tá? Eh, não deveria ter mais nada, tá? Eh, talvez seja uma máquina, tá? Eu vou chutar aqui do time de dados que a gente criou para fazer a migração do Dexter, tá? Quando a gente fez a migração lá pro pro Creditas, tá? Pode ser uma máquina temporária lá e até do de deploy ali de J também. Muito provavelmente dá para desligar, tá? Não tá uso.  
**Renato Zannon:** Aí, Renato, já descolou 300 pilas para falar que você arrancou fora,  
   
 

### 00:41:52

   
**Renato Filippelli:** Só num dos itens aqui,  
**Renato Zannon:** cara.  
**Renato Filippelli:** né?  
**Marina Vital:** A gente Tem  
**Renato Filippelli:** Ganha brinde, ganha brinde. A B que economizar mais. Brincadeira,  
**Rafael Leonardo:** Pô,  
**Renato Filippelli:** gente.  
**Jefferson Schwantes:** sugestão boa,  
**Renato Filippelli:** A gente a gente vai fazer isso independente de brinde,  
**Rafael Leonardo:** poderíamos ter um não,  
**Jefferson Schwantes:** hein?  
**Renato Filippelli:** tá?  
**Rafael Leonardo:** mas tem um esquema de Fops Hero é legal, cara. Eu brigaria para ter esse moletom aí, hein? M.  
**Jefferson Schwantes:** Como é que é a Golden jacket que tem lá da WS? A gente pode criar uma uma personalizada pra gente aí.  
**Marina Vital:** a green  
**Renato Filippelli:** Beleza. Obrigado, pessoal. era mais ã navegar aqui mesmo. Acho que o o Rafa trouxe um ponto interessante, talvez a gente ter uma pensar melhor de como juntar, né, essas essas tags aqui e se precisar de algum ajuste também do nosso lado fazer via acreditas, a gente pode pode fazer, porque como é um ambiente que veio de assim, a gente tem diversos serviços, né? Tem novos agora do novo consignado, mas tem uns os do privado.  
**Marina Vital:** Boa. É, inclusive o CCM ele soltou uma fit, acho que até recente eu habilitei ela, eh, que ele faz essa normalização do valor das tags de forma automática.  
   
 

### 00:43:06

   
**Marina Vital:** Eu vi que ele fez algumas para data, que tinha várias variações ali no valor da tag de tribe. Eh, mas tem umas que ele não consegue fazer a fazer um match, tipo, de entender que só que é a mesma coisa. Então, eh, qualquer coisa a gente pode também olhar e fazer isso direto pela aplicação. Se a gente não conseguir fazer, mas ele tem uma parte também aqui de automação que dá pra gente dar uma olhada.  
**Aurelio Saraiva:** Eh, uma dúvida, a gente conseguiria de alguma forma colocar algum tipo de subtag, né, aí alguns recursos, né? Eh, por que isso, né, o ecossistema de benefício, né, a gente criou uma um produto novo, né, que é uma infraestrutura, ou seja, não reaproveita nada praticamente da estrutura antiga, tá? E a gente tem todo um ecossistema de aplicações e coisas que precisam ser desligadas, né, de certa forma, não tá priorizado 100% ainda, mas tá para ser desligada. E a gente pudesse separar o custo, né, o que que é a infraada que tá lá, que a gente precisa matar e o que que é o custo da infrava, tá? E e a mesma coisa, isso vai acontecer, tá, para auto e para home, tá?  
   
 

### 00:44:13

   
**Aurelio Saraiva:** A gente vai na mesma linha, a gente vai criar um produto novo de alta, um produto novo de home, totalmente novo, né? Ou seja, a gente vai elevar o custo dessas BO de certa forma, né? Enquanto mantém a estrutura antiga. Só que seria interessante a gente conseguisse ter uma uma separação ali assim, né? Eh, quanto que a infrava tá custando, quanto que a infraantiga tá lá ainda, que a gente precisa acelerar talvez para reduzir, tá? Eh, e não só isso, eu acho que tá, isso tá rolando para todos os produtos, tá, Marina? Eh, seguros, auto homeet e benefício, tá? Então não é o mesmo pontinho isolado que tá tá surgindo.  
**Marina Vital:** Boa. Ô, Rafa, se a gente subir eh essa tag, a gente precisa definir ela como eh coch location,  
**Rafael Leonardo:** Exatamente isso. É,  
**Marina Vital:** tá?  
**Rafael Leonardo:** a gente precisa convencionar uma nova costation tag, uma nova dimensão de de custos e aí ah entender como a gente vai propagar isso para pros recursos que eh não só pros novos recursos, mas principalmente pros que já existem. Sim, dá para dá para fazer. Eh, só tem essas colas entre clitas e recursos na WS.  
   
 

### 00:45:27

   
**Rafael Leonardo:** Não necessariamente a gente precisa aceitar guiditas, mas eh acho que minimamente normalizar como a gente quer e ver isso aqui no CCM e a gente vai precisar fazer em conjunto, mas dá para fazer, Aurélio. Ah.  
**Aurelio Saraiva:** Tá legal? É porque eu acho que é importante, né? Porque a gente vai elevar o custo de certa forma, tá, na nessas em todos os produtos, né? A gente vai subir o custo, né? Para depois em algum momento reduzir, né? Só que a gente precisa ter uma separação, né? O que que é o costo novo? O que que é o costo antigo?  
**Jefferson Schwantes:** Perfeito. Eu ia, eu ia só até comentar em cima do que o do que o Aurélio trouxe,  
**Renato Filippelli:** Ja.  
**Jefferson Schwantes:** né? De fato, a gente eh quando falou de ter uma meta de redução de 10% como alvo  
**Marina Vital:** M.  
**Jefferson Schwantes:** para 2026, a gente olhou pro custo dos últimos 3 meses do ano e setou um target, um objetivo, né? Obviamente a empresa tem novos projetos surgindo e vai ter esse momento que vai subir o custo. Então é importante a gente poder de fato ter essa visibilidade para depois poder comparar o que era ois lá versão dezembro de 25 com o que a gente tinha rodando hoje.  
   
 

### 00:46:28

   
**Jefferson Schwantes:** Eh, e a diferença dos novos projetos, tá? Porque senão vai dar uma impressão que a gente tá fazendo uma série de ações, mas o custo tá elevando. Mas tá elevando porque aí tem novos projetos que estão entrando, estão demandando infraestrutura. M.  
**Aurelio Saraiva:** Até para simplificar ver o comentário aí, ô Rafa, assim, eh, talvez não faça sentido a gente mapear a infra antiga, tá? Eh, como a infrava ela é muito recente ainda, né? Então faz mais sentido, talvez se a gente precisar eh taguear o que é novo e deixar o que não tem tag como infra antiga, talvez, sabe? Dá pra gente simplificar em termos de de processos aí, tá? Eh, tudo isso é muito novo, né? Então, dá para surgir novo já com essas tags, né? eh sem se preocupar com mapear o antigo, né?  
**Rafael Leonardo:** Total. É só não chamar de novo antigo porque daí depois vai ter o novo novo V2 final PPT.  
**Marina Vital:** M.  
**Renato Zannon:** que seja o versão 2026, pelo menos.  
**Rafael Leonardo:** Eh,  
**Renato Zannon:** Eh, o que eu ia comentar, eh, seria muito legal se a gente conseguisse extrapolar isso de alguma forma das tags do backstage, porque lá tem uma noção de tag, eh, que dá para usar para agrupar sistemas diferentes.  
   
 

### 00:47:47

   
**Renato Zannon:** E aí é útil por outros motivos, né, para você poder filtrar na interface do backstage e tal. Se a gente conseguisse propagar isso de alguma forma para usar como algumas, né, não todas, mas algumas como tag de alocação de curso, seria muito bacana.  
**Marina Vital:** Bom, até aproveitando, ô Zanão e Rafa, tirar uma dúvida, eh,  
**Renato Filippelli:** Ja.  
**Marina Vital:** por que que no backstage a gente usa aquele, eh, acho que isso fixo, a gente põe o tribe na frente ali. Eu vejo que isso quando sobe no CCM, eu acho que tem coisas que não sei se é na Apple ou na WS, tem coisas que vem de lá e aí dá essa parte de esse problema da gente ter tribes escritas de várias formas, né? Tipo, eh, foi algo que a gente entendeu que deveria ter esse sufixo de tribe traçatamente, porque meio redundante.  
**Renato Zannon:** É porque no backstage tem o conceito de eer ponto, né? você não tem vários níveis de ANER. A gente até tem uma notation tribe, só que não é a mesma coisa do ANER. E aí a gente tinha uma intenção de mapear também squads, tanto é tribes e squads. E aí a ideia de colocar um prefixo tribe é para deixar meio que tipar ali para você saber que aquilo é uma tribe e não uma squad. E aí a ideia inicial era que idealmente todo o sistema estaria associado a um squad diretamente, mas que alguns talvez não tivesse esse chip tão claro e ficaria no nível da tribe. Na prática, acho que a grande maioria tá só com tribe hoje, mas é meio que essa a origem do raciocínio.  
**Marina Vital:** Boa. É, é isso. Eu confundi. Não é prefixo, não é o sufixo, mas boa. Mais algum ponto, pessoal? Se não, acho que a gente finaliza hoje com uns 10 minutos. Eh, e aí a gente se encontra a próxima reunião já tá na agenda. No dia 29, o mesmo horário.  
**Jefferson Schwantes:** Boa. Só aproveitando o reforço, eu sei que alguns nomes ali já foram sugeridos, né, de pessoas que deveriam estar aqui ou poderiam estar aqui também para contribuir. Então, se eventualmente dentro da tribo de vocês lembrarem de algum colega, de uma outra Squad, que, pô, não tava aqui hoje, mas que faz total sentido tá aqui para colaborar, fiquem à vontade para compartilhar o convite, para adicionar o canal lá também para pras próximas, tá?  
   
 

### A transcrição foi encerrada após 00:52:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr