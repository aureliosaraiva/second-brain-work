# ð Observações  

 2 de mar. de 2026

## Alinhamento nova estrutura de dados AE

Convidados [Felipe Garcia De Oliveira](mailto:felipe.garcia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ana Peres](mailto:ana.peres@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com)

Anexos [Alinhamento nova estrutura de dados AE](https://www.google.com/calendar/event?eid=MTY3cTgxZTNxbW9pMDY3cGlrZ2JiMTRsbXMgYW5hLnBlcmVzQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.bghj0g7l067h) 

  

### Resumo

Marina Prevot descreveu a migração de autoatendimento, que exigirá a refatoração da tabela "leads returning" e dos ETLs reversos devido à descontinuação das tabelas "core" do Redshift, e Aurelio Saraiva confirmou o cronograma com a meta de desligamento da plataforma atual em janeiro do próximo ano. Vinicius Gomes Felipe e Aurelio Saraiva discutiram a necessidade de envolver a equipe de CDP para a reconstrução dos ETLs reversos, enquanto Marina Prevot e Ana Peres manifestaram preocupação com o impacto negativo na mídia paga e no CRM devido à possível queda de eventos de lead durante a transição. Aurelio Saraiva concordou em reduzir o percentual do teste inicial de 6 de abril para 1% dos leads, e Renan Santos, Aurelio Saraiva e Tatiana Nogueira destacaram a necessidade urgente de mapeamento técnico dos sinais de marketing e eventos de descarte para mitigar riscos financeiros e operacionais.

### Detalhes

  - **Visão Geral da Migração do Auto-Serviço**: Marina Prevot descreveu o ecossistema atual, que utiliza tabelas "core" do Redshift para alimentar a tabela de "leads returning" (ou "tempest and leads returning"), usada para relatórios oficiais de marketing e ETLs reversos para o Braze. Esta tabela é crucial para a segmentação de leads, a criação de réguas de conversão e para determinar a permissão de contato com pessoas descartadas ([00:00:00](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.5kk0fmqr8yhx)).
  - **Impacto da Migração na Estrutura de Dados e Eventos**: A migração de longo prazo exigirá a refacção da tabela de "leads returning", já que as tabelas "core" não existirão mais na nova estrutura. Além disso, a Marina Prevot mencionou que, em um cenário de migração não 100%, seria necessário manter duas estruturas funcionando simultaneamente, exigindo a refacção dos ETLs reversos. O segundo ponto de impacto seria a substituição da Event Track pela User Track, o que exigiria o refacção de todo o envio de eventos, impactando diretamente a mídia paga ([00:03:00](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.2zcw5f79dbts)).
  - **Envolvimento de Outros Times e Conversão de Eventos**: Vinicius Gomes Felipe complementou que a reconstrução dos ETLs reversos exigirá o envolvimento do time de CDP, inserindo o trabalho em outros backlogs além do escopo atual. Aurelio Saraiva afirmou que, para reduzir a complexidade e manter o fluxo atual, é aceitável continuar usando a Event Track em vez da User Track, já que a User Track não está 100% estável ([00:04:21](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.c3mctm8abzef)). Marina Prevot explicou que a conversão dos eventos de lead otimiza o algoritmo de mídia, e uma queda no número desses eventos faria a ferramenta mudar sua estratégia de entrega ([00:01:35](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.w62431z4v0zf)).
  - **Cronograma e Preocupações com a Performance do Marketing**: Aurelio Saraiva esclareceu que a transição não é tão longa quanto parece, visando que 90% da nova esteira de originação esteja pronta até o final do ano, e a plataforma atual de Auto-serviço seja desligada em janeiro do próximo ano ([00:05:34](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.wtvics6wvth9)). Ana Peres expressou a preocupação do time de marketing em encontrar uma forma de realizar a transição sem causar prejuízo nas ativações de marketing de mídia paga e CRM, que seriam significativamente impactadas sem ajustes prévios ([00:06:35](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.caj4jk2v1r5x)).
  - **Detalhamento do Teste Inicial e Riscos Financeiros**: O teste inicial, previsto para 6 de abril, envolverá 5% dos leads. Marina Prevot alertou que se nada for feito, esses 5% não chegarão às plataformas de mídia, o que faria o algoritmo "alucinar", encarecendo as campanhas ([00:07:46](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.jf62quhew454)). Além disso, a falta de estímulo via CRM para esses leads poderia gerar um risco financeiro, pois eles poderiam sair do auto-serviço e não voltar ([00:08:44](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.pm2t6zkvmutu)).
  - **Ajustes no Teste Inicial e Retorno de Leads (Lead Return)**: Aurelio Saraiva concordou em negociar o percentual do teste inicial, priorizando ter uma ou duas originações ponta a ponta na esteira, mesmo que com apenas 1% dos leads, para validar o processo até a data de 6 de abril ([00:08:44](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.pm2t6zkvmutu)). Sobre o retorno de leads ("lead return"), ele explicou que, no momento inicial da nova esteira, ela não estará preparada para essa funcionalidade, o que significa que os leads descartados na esteira antiga não conseguirão retornar pela nova esteira ([00:09:51](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.ny5ji26p3h2s)).
  - **Necessidade de Mapeamento Técnico de Sinais**: Aurelio Saraiva enfatizou a necessidade de um trabalho conjunto com o time de dados para mapear os sinais exatos que o marketing recebe e envia para as plataformas, pois hoje é uma "caixa preta" para a engenharia. Esse mapeamento é crucial para garantir que os sinais sejam reencaminhados e que as campanhas de mídia paga não percam informações ([00:10:57](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.3v8uteo0xu3o)). Tatiana Nogueira complementou, perguntando em qual momento o marketing captura esses dados para o disparo das campanhas, pois mesmo com um pequeno volume de leads no teste, os leads descartados poderiam ser perdidos para ações de marketing ([00:12:12](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.dnob39kdkzpz)).
  - **Detalhamento dos Eventos para o Teste e Dependência do CRM**: Renan Santos esclareceu que, na primeira entrega, o evento de lead PQ (pré-qualificação) e o de descarte seguirão o mesmo formato, apenas com uma fonte diferente ([00:13:17](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.tsy0bjs2y1pj)). Contudo, o CRM depende da tabela core para puxar informações de descarte e aprovação, um problema distinto que não é resolvido apenas com a manutenção da Event Track para a mídia ([00:14:12](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.olta9l14shrz)). Renan Santos perguntou se o envio de eventos em tempo real poderia substituir o ETL reverso para o Braze, e Marina Prevot afirmou que, a longo prazo, sim, mas para o curto prazo (abril) isso não seria possível ([00:15:08](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.arji6yljl3af)).
  - **Comunicações Transacionais e Relacionais no Braze**: Vinicius Gomes Felipe reforçou que, a curto prazo, o Braze ainda depende da informação em alguma tabela, embora o objetivo seja substituir os ETLs reversos por eventos ([00:16:10](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.8rkp4oq5ck2c)). Renan Santos questionou se a comunicação transacional dependeria de eventos específicos. Vinicius Gomes Felipe respondeu que as comunicações na Braze são relacionais e dependem da informação de descarte como ponto de partida, combinando diversas informações da esteira ([00:17:13](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.g3j6wcxa0c7j)). Aurelio Saraiva informou que a nova esteira já nascerá preparada para usar o Braze no transacional, visando evitar a necessidade de conexão com o CustomerIO ([00:18:09](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.p4pv5yp2kbkz)).
  - **O Papel da Tabela "Lead Return" e a Visão de Resultados**: Aurelio Saraiva esclareceu que, embora a tabela "lead return" não seja funcional para o retorno de leads na nova esteira, ela deve ser atualizada em algum momento ([00:19:02](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.s5u9lnggcta)). Matheus Andrade (Mat) explicou que essa tabela se tornou um consolidado de todos os leads de todas as BUs, sendo utilizada para acompanhar os KPIs e relatórios oficiais de marketing. Matheus Andrade considerou que a atualização dessa tabela é o menor dos problemas, pois é fácil ajustar a fonte para fazer uma união (UNION) de dados ([00:20:08](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.a91eda2imgjt)).
  - **Próximos Passos e Definição de Reunião Técnica**: Ana Peres propôs a realização de uma reunião de trabalho mais técnica, envolvendo Vinicius Gomes Felipe, Marina Prevot, Matheus Andrade, e outros, para planejar a transição da melhor maneira, evitando a perda de dados e problemas na virada ([00:21:48](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.u7nfutrmzc65)). Aurelio Saraiva solicitou a inclusão de alguém do time de CDP ou de dados na conversa, pois eles disponibilizarão as tabelas para a união e farão os ETLs ([00:22:50](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.9zpakcv0s3x)). Ana Peres se responsabilizou por organizar a reunião, buscando realizá-la ainda na mesma semana ([00:23:50](https://docs.google.com/document/d/1Y75K1QUBv8wP5zYGGMEsYPPtGaSePGdJVGZKMV348Ms/edit?ouid=108913238464406425154#heading=h.7roz4du324ds)).

### Próximas etapas sugeridas

  - Aurelio Saraiva precisa entender com o time de CDP o impacto do 'select union' na tabela de leads nos ETLs reversos.
  - Ana Peres organizará uma reunião de trabalho técnica com Vinicius Gomes Felipe, Marina Prevot, Matheus Andrade e outros participantes para planejar a virada e evitar a perda de dados.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eEUMHt6R4_UxzJSwrzAzDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 2 de mar. de 2026

## Alinhamento nova estrutura de dados AE - Transcrição

### 00:00:00

   
**Marina Prevot:** a gente tem uma série de tabelas do headshift que a gente consome, em especial as tabelas core, né, que vão ser o principal impacto aqui da mudança em autoequity.  
**Aurelio Saraiva:** S  
**Marina Prevot:** Eu vou explicar eh como que é esse ecossistema, o que que isso impacta pensando numa migração 100% e o que que isso impacta pensando nesse primeiro teste, né, com 5% dos leades ouro ali em alto serviço. Então a gente usa essas tabelas core hoje para alimentar a nossa fonte da verdade que é essa tabela aqui que é o time do mat que cuida, que é a tempestes e leads returning. O que que a gente traz de informação aqui? principalmente informações de lead, de esteira, aprovação, descarte, esse tipo de coisa. Isso aqui é usado principalmente, né, nos nossos eh nossa, sumiu aqui, nossos reportes oficiais de marketing. Então, tudo que a gente reporta para diretoria vem dessa tabela aqui. A gente também usa essa tabela para fazer ETLS versus aqui para Brazy, né? Para que que serve isso? basicamente em primeiro lugar pra gente dizer se a gente pode falar com essa pessoa. Então a gente tem uma regra hoje que a pessoa precisa estar descartada pra gente poder conversar com ela.  
   
 

### 00:01:35

   
**Marina Prevot:** Então isso que sinaliza aqui pro nosso se a gente pode falar com a pessoa e vai passar todas as informações da esteira para que a gente possa segmentar e criar réguas ali que, por exemplo, né, consigam fazer com que uma pessoa que abandone o fluxo volte e converta. Além disso, a gente usa todas essas tabelas aqui. Eh, quando chega alguns tipos de registro dentro dessas tabelas, a gente envia eventos para segment eventrack API. E a gente usa esses eventos tanto para alimentar nosso CRM também aqui para enriquecer nossas réguas, como a gente usa esses eventos como conversões aqui nas ferramentas de mídia. E o que que é essa conversão? é literalmente o sinal que otimiza o algoritmo. Então, se esses eventos de lead PQAC eles aumentam, a ferramenta entende que ela tá entregando certo e ela vai continuar entregando para essas pessoas. Agora, se esse número cai, ela vai entender que tá entregando paraas pessoas errado e ela pode mudar a estratégia de entrega dela. Além desse ponto de mídia paga, a gente também via aqui para mix panel, né, que tem pessoal de design usa bastante para product analytics. A gente também tem uma parte aqui de aplicações de fronte que também são consumidas aqui na segment para essas plataformas. E também tem um G4 aqui que tá com uma estrutura um pouco apartada, mas que a gente também usa eh para algumas análises.  
   
 

### 00:03:00

   
**Marina Prevot:** Quando a gente fala dessa migração, né, e a gente pensa nessa migração a longo prazo, ela é muito importante, tem uma série de aplicações aqui que realmente precisam ser mexidas, mas é um impacto muito grande aqui para marketing pra gente mudar por dois pontos, principalmente. Primeiro ponto é que a gente entende que nessa estrutura nova não vão mais existir as tabelas core. Então a gente precisaria refazer essa tabela aqui que hoje é a fonte de tudo que a gente faz, principalmente quando a gente pensa num cenário onde essa migração não é 100% e a gente precisaria manter duas estruturas funcionando ao mesmo tempo. A gente teria que fazer outra tabela dessa, refazer todos esses reties reversos que foi basicamente o projeto, boa parte do projeto Braze. É, então a gente tem ficar de olho aqui nesses reportes oficiais para garantir que esses dados estão fazendo sentido. E o segundo ponto que ficou TBD, porque inclusive a a Dani ia conversar com você, Aurélio, era que a ideia do projeto de auto é que a gente não subisse com nada legado. Então essa event track, ela seria substituída pela user track. Então, a gente também teria que refazer todo o envio desses eventos aqui. Isso impactaria também direto aqui em media paga. Eh, você quer complementar alguma coisa, Vini?  
   
 

### 00:04:21

   
**Vinicius Gomes Felipe:** Só complementar o ponto que você falou ali em questão a braze e receber essas informações ali das tabelas core, né? Aqui a gente tá falando que não é só a atuação do time de marketing e aí a gente precisa também colocar isso dentro do backlog, por exemplo, do time de CDP para eles reconstruírem todos esses ETLs reversos depois que essa tabela, possivelmente que a gente recebe aqui tiver sido reconstruída. Então a gente já vai plugando outros times, envolvendo outros backlogs que acabam fugindo do nosso escopo aqui.  
**Marina Prevot:** Fala Aurélio.  
**Aurelio Saraiva:** Não, boa. Eh, acho que assim, boa parte desse trabalho aí de ZTL, a gente tem que envolver o time de marketing aí no time de marketing, o time de dados, né, na hora de construção dos dados para vocês, né, e alimentar do mesma da mesma forma que que tá rolando, tá? Eh, sobre usar, por exemplo, eventracking ou usar user tracking. Eh, assim, se a gente se se entenderem que a gente usar event track vai ser melhor pra gente manter o fluxo ali atual, a gente usa o event, a gente reduz a complexidade do esforço e mantém reduz uma parte para mudar depois, tá?  
   
 

### 00:05:34

   
**Aurelio Saraiva:** Eh, até porque pelo que eu sei, user track ainda não tá funcionando corretamente ainda, né? 100%, então seria um risco pra gente migrar para algo que não tá estável, tá? Então até aí eu também não ve não vejo o problema, tá?  
**Marina Prevot:** Boa.  
**Aurelio Saraiva:** Só que um ponto que eu acho que é legal comentar aqui é eh essa transição, ela não é tão longa quanto se imagina se não, tá? A gente tá falando dessa transição aí que até o final do ano a gente tem que estar 90% dessa nova esteira eh da originação sendo feito pela nova esteira. Ou seja, quando chegar em janeiro do ano que vem, por exemplo, a gente deveria ter 10% da de ed cases. Daí talvez que a gente não deveria avaliar que ainda se a gente deveria otimizar eles ou não, tá? E aí é uma decisão do time do negócio que vai analisar isso depois, né? Se a gente vai manter a esteira atual ou não. Ou seja, teoricamente em janeiro do ano que vem a gente deveria desligar a plataforma de autoecit atual, tá? Então assim, pode parecer longo ao longo do ano assim, né?  
   
 

### 00:06:35

   
**Aurelio Saraiva:** Mas não é algo tão tão longo assim, não, né? É muito curto prazo, né? Se for analisar. Então assim, tem um percentual que a gente deve começar eh pequeno, né? Para poder evitar que que assim, a gente não quer perder a originação, até porque a esteira não tá 100% eh atendendo todas as capacidades, né? Mas eh o o KPI dela, né? Até o final do ano tá em 90% da orientação de alta, tá?  
**Ana Peres:** Só um ponto aqui, Aurélio, é a gente tá super dispostos a fazer isso em conjunto e a gente entende que tem que mudar e em relação a  
**Aurelio Saraiva:** Угуm.  
**Ana Peres:** isso, estamos super alinhados. Acho que o nosso único ponto aqui de preocupação mesmo é a gente tem que encontrar uma forma de fazer essa virada sem que a gente tenha prejuízo aqui nas nossas ativações de marketing. E hoje, com o que foi apresentado, se a gente realizar mudança assim, teremos um impacto bastante expressivo em marketing, não só aqui em campanha de mídia paga, mas também de CRM. Então aqui eu acho que o ponto de preocupação é como que a gente contribui com essa virada, mas sem ter grandes prejuízos de dados, que é o que a gente identificou que vai acontecer se a gente não tiver esses ajustes agora.  
   
 

### 00:07:46

   
**Ana Peres:** Yeah.  
**Marina Prevot:** Comprementando aqui para finalizar a explicação,  
**Aurelio Saraiva:** Não,  
**Marina Prevot:** falando do teste de agora, tá? Que a gente entendeu que já vai rodar um teste agora em março, né? Para 5% dos leads.  
**Aurelio Saraiva:** massa. Não abriu, tá?  
**Marina Prevot:** Se a gente abriu,  
**Aurelio Saraiva:** Isso.  
**Marina Prevot:** qual que é a data certinha do projeto? Só pra  
**Renan Santos:** 6 de abril, tá?  
**Marina Prevot:** gente  
**Renan Santos:** A gente vai trabalhar até tentar finalizar até final de março o desenvolvimento, mas a data mesmo que tá fechada é para 6 de abril.  
**Marina Prevot:** boa. Que que preocupa a gente só desse teste específico, tá? Porque até o fim do ano a gente consegue se programar para mudar tudo que a gente precisa mudar. Mas para esse teste 5% parece pouca coisa, mas se a gente não fizer nada, esses 5% eles não chegam aqui nas plataformas de mídia. E aí o algoritmo ele alucina e ele vai, isso vai encarecer as nossas campanhas. E se a gente não fala com essas pessoas em CRM, elas podem sair do alto serviço e elas não vão ter esse estímulo de voltar, né?  
   
 

### 00:08:44

   
**Marina Prevot:** Então isso pode gerar um risco financeiro muito grande. Então o que que a gente tinha que pensar para esse primeiro teste? É, primeiro Aurélio, legal que a gente poderia manter a eventra para esse para para esse teste, para que a gente conseguisse manter aqui a performance das campanhas. Só que a gente ainda aqui teria que fazer, entender se dá tempo, né, com essa data que a gente tem de refazer aqui a a Tempi e refazer esses ETLs reversos ou se a gente pensa em como a gente pode negociar esse prazo, tal. E eu acho que agora sim finaliza a minha explicação e a gente pode conversar.  
**Aurelio Saraiva:** Tá legal? Eh, sobre os 5% ali, tá? A gente pode eh negociar e ver aí, tá? Assim, eu acho que o ponto importante aí do do data do dia 6 de abril, tá? Eh, aí o Renan e a Tátic me cumprimento aqui, tá? Ele não tá muito no percentual, mas tá na na gente conseguir ter uma ou duas originações, assim, coisa muito baixa assim, originação de ponta a ponta na esteira, tá? Pode ser com 1%, não tem problema, sabe?  
   
 

### 00:09:51

   
**Aurelio Saraiva:** a gente pode combinar depois ali como é que a gente vai fazer essa essa essa subida de percentual junto com o time de marketing pra gente alinhar bem, né, e não ter prejuízo de em nada, tá? Eh, é mais é assim, é uma data que a gente definiu ali por quando que a gente quer ter a primeira originação. Eu preciso ter um contrato pago, né, eh, ali na dia 6, dia 7 de de janeiro, ou seja, isso vai validar a misteira como um todo, né, de ponto a ponto, tá? Eh, aí a gente a gente negocia e conversa melhor esse ponto aí, tá? Eh, sobre lead return, tá? Eh, o que na lead return nessa nova esteira a gente tá entendendo que não vai funcionar, tá? Ou seja, leads que foram descartados na ou interromper o processo na esteira antiga, tá? Na esteira nova, eles não vão conseguir fazer return ainda. Por quê? porque a gente precisa eh atribuir essa capacidade à esteira, né, para conseguir fazer retâo. Ou seja, então teoricamente no primeiro momento, tá, pelo menos inicial ali, a gente não precisaria fazer lead return.  
   
 

### 00:10:57

   
**Aurelio Saraiva:** Por quê? Porque esse lead vai cair aqui na esteira e assim ele não tem como ele ele voltar, porque assim, a esteira não tá preparada para fazer returno desse tipo de lead ainda, né? E e são as as capability que que a gente precisa liberar na na esteira. Aí acho que a Tati pode liberar depois um uma listone das entregas aí, né, pra gente pra gente explicar mais ou menos esse esse fluxo aí, tá? E aí um ponto que que aí eu preciso de um trabalho em conjunto com vocês mais legitime de dados, é a gente precisar entender quais são esses sinais que vocês recebem, tá? que para mandar aí para as plataformas, eh, pra gente ver como é que a gente reenvia esse mesmo sinal para ponto aí, porque hoje, né, hoje é uma é uma caixa preta para engenharia, né, como que esses sinais são recebidos, né, são enviados, porque às vezes vocês pegam informação de um lugar, dados disponibilizou uma informação, né, eh, que é uma combinação de vários locais e a gente acaba não tendo essa visibilidade. Então a gente precisa mapear isso aí, o que que é importante, né, pra gente conseguir mapear e garantir que a gente tá enviando esses sinais aí, né, e a gente não perca essas informações lá na na hora de fazer as campanhas de mídia pagas aí, né?  
   
 

### 00:12:12

   
**Aurelio Saraiva:** Acho que a gente precisa fazer um trabalhinho aí quatro mãos aí,  
**Tatiana Nogueira:** Yeah.  
**Aurelio Saraiva:** né? pode organizar uma agenda para fazer isso.  
**Tatiana Nogueira:** Boa. Só reforçar um pouquinho do que o Aurélio falou. Então, a primeira entrega é testar arquitetura mesmo para um lead dois, três. É, aí até o pessoal de analíticos tá analisando ali qual o percentual que tem que ser pra gente conseguir que essa quantidade de leites passem pela nova esteira. Eh, e aí outro ponto que a gente precisa, que daí eu acho que eu preciso entender melhor, é em qual momento que vocês fazem, captura esses dados para fazer essa, esse disparo ali da das campanhas, etc. Porque a gente vai, tudo bem que a gente tá falando de um,  
**Aurelio Saraiva:** Ja.  
**Tatiana Nogueira:** dois leads passando ness nessa experiência, mas a gente vai ter leads descartados que daí realmente a gente vai perder. Então, a depender do momento que vocês façam essa consulta, eu preciso avaliar se eles seriam perdidos também da eh para uma ação de marketing depois eh qualquer campanha, tá? Yeah.  
**Renan Santos:** Boa. Não sei se a Ana quer falar antes, tá? Mas eu listei aqui algumas coisas.  
   
 

### 00:13:17

   
**Renan Santos:** Então, eh, cinco itens aqui. Um pouco Aurélio já falou, um pouco a Tade falou também, tá? Eh, eu tava anotando enquanto vocês iam conversando ali, mas só para passar aqui, evento de lead PQ, ele segue o mesmo na primeira entrega, tá? Vai ser o mesmo evento que enviado na esteira, porque o lead vai est na mesma esteira ali. A gente não vai pra nova ainda. O dia C, a etapa de AC, que é análise de crédito, esse sim vai ser vai acontecer na esteira nova. Mas o evento a gente pode usar o mesmo. O se for o evento que já é enviado pro segment, é um evento back end, ele deve chamar a credit analisis performed, alguma coisa assim, a gente pode emitir esse mesmo evento. A única diferença é que ele vai vir de uma fonte diferente. Hoje não sei exatamente qual fonte ele, para qual fonte ele vai lá. Se bem que ele passa por eventrack, não sei se tem o sece lá, tá? Mas eu lembro que na estrutura a gente tinha qual que é o projeto, qual que é BU, esse tipo de coisa. Talvez o projeto seria diferente, mas enfim. Eh, eu falo isso porque eu não sei se vocês precisam precisam especificamente saber se  
   
 

### 00:14:12

   
**Aurelio Saraiva:** M.  
**Renan Santos:** é da esteira nova ou não paraa mídia. Acho acho que talvez não, tá? Para nós aqui é importante a marcação, a gente consegue ver de outra forma.  
**Aurelio Saraiva:** й  
**Renan Santos:** O Boa, descarte, mesma coisa, tá? O evento descarte é só passar pra gente qual é o evento.  
**Marina Prevot:** É, só para esclarecer,  
**Renan Santos:** Pode falar.  
**Marina Prevot:** né? Temos dois problemas distintos, tá? Mídia e CRM. Pra mídia, se mantiver a evento, traqueados, né? Se a gente mandar esse IAC e e isso for para segment, beleza, isso resolve pra mídia. paraa CRM já é outro problema porque aí vem da tabela, ele puxa da tabela coro descarte, aprovação,  
**Renan Santos:** Boa.  
**Marina Prevot:** ele puxa tudo,  
**Renan Santos:** Aí,  
**Marina Prevot:** entendeu? Aí é o outro problema.  
**Renan Santos:** aí o item dois ali,  
**Marina Prevot:** M.  
**Renan Santos:** tá? A tabela core, se a gente tá falando do core serviço core que a gente tem, aquela tabela que a gente tem, que é uma réplica dele, ele não existe mais para noira, não passa por lá, não vai ter informação nenhuma desses víos lá, tá?  
   
 

### 00:15:08

   
**Renan Santos:** Eh, e eu lembro que a gente conversou sobre TL reverso, que o envio em tempo real substituiria esse ETL reverso. Aí o ponto é, se eu mandar esses eventos em tempo real, eh, eu precisaria ainda desse esquema tabela core, temp bi returning para dar para braz ou o próprio evento já resolveria?  
**Marina Prevot:** Eh, a long a longo prazo, tá? A gente tava com esse projeto em CRM, acho que o Vin vai até complementar aí, a longo prazo, a gente quer puxar em eventos, a gente não quer mesmo depender de tel reverso, mas para abril não dá tempo, porque aí todas as BU, não, todas as não, falando só de alta, né? Tem muito evento aí que são que é puxado essas tabelas. Então tem coisa que a gente entende que demora, não é uma coisa tão simples. A gente já vinha falando com o pessoal de fazer esses eventos, mas para agora não ia resolver. M.  
**Renan Santos:** Boa  
**Vinicius Gomes Felipe:** Só complementar esse ponto da Mari. Acho que a gente até passou uma lista de eventos pra TAT,  
**Renan Santos:** A  
**Vinicius Gomes Felipe:** fez um pré-alinhamento ali, eh, justamente pra gente começar já essa leva de substituir esses reversos, que a gente entende que não é o melhor cenário pra CRM, né?  
   
 

### 00:16:10

   
**Vinicius Gomes Felipe:** A gente usou o Etel Reverso nesse momento de migração, até pra gente não parar ali as comunicações e tudo mais, e porque a gente não tinha esses eventos que CRM usa chegando aqui dentro da Sent. Uma vez que a gente tiver os eventos, a gente substituir. Esse é nosso objetivo, igual a Mari falou,  
**Aurelio Saraiva:** H  
**Vinicius Gomes Felipe:** mas pro curto prazo aqui, a gente ainda depende de ter essa informação em alguma tabela pra gente mandar para Braz, tá?  
**Renan Santos:** Boa. É, até é um dos itens ali, tá? Quais eventos a gente envia para Brace? Que que é necessário de trade evento? Porque eh não sei se essa lista é aquela que o Max trouxe, vocês trouxeram lá pra gente. Só aqueles que eram cinco ou seis ali.  
**Vinicius Gomes Felipe:** Esses são os mais urgentes, assim, ainda temos vários outros. Esses são, tipo, quais são os mais urgentes que a gente conseguiria manter ainda réguas principais? A gente ainda vai ter dependência de atele reverso, porque a gente usa outras fontes de dados ali, outros dados que chegam na braze, tá? Então a gente vou parar em pensar em todos os eventos que a gente usaria para montar todas as que a gente hoje seriam mais, tá?  
   
 

### 00:17:13

   
**Renan Santos:** É o uma dúvida aí, a questão de CRM, brace e tal, ela depende das comunicações que eu vou fazer transacionais ali. Tipo, se na nova esteira eu quiser fazer uma comunicação transacional só quando é aprovado o crédito, em teoria da evento de aprovação de crédito, mais algum dado que você precisa enviar, né? Se eu não quiser enviar mensagem, descarta, esse tipo de coisa ou não é assim que funciona.  
**Vinicius Gomes Felipe:** Não, na verdade na Braise hoje a gente tá fazendo comunicações relacionais, então a gente precisa do descarte porque ali é o nosso principal ponto de partida. Descartou e a gente começa a validar. Teve aprovação de crédito, parou na PQ, eh, qualquer outra ação ali da esteira pra gente conseguir comunicar. EPVS foi descartado por X motivo e aquele motivo de descarte a gente pode comunicar depois de quanto tempo. Então a gente vai fazendo uma um combinado de várias informações ali da esteira, mas só depois do descarte que a gente comunica, tá?  
**Renan Santos:** Boa. Mas daí acho que é bom fazer,  
**Vinicius Gomes Felipe:** Yeah.  
**Renan Santos:** acho que eu não sei se o Aurélio vai falar, tá? Fazer essa divisão do que que é transacional,  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:18:09

   
**Renan Santos:** o que que é, mas pode complementar,  
**Aurelio Saraiva:** É,  
**Renan Santos:** né?  
**Vinicius Gomes Felipe:** Yeah.  
**Aurelio Saraiva:** o ponto é que eh a nova seria Alex já vai nascer com a BRZE no transacional, tá? Eu tô conversando com o time de comunicação, né? Eu acho que eu tive uma conversa com o Felipe eh aqui o Garcia. Eh, e assim, a ideia é que a gente já prepare o transacional para não usar o CMIO, tá? Vou usar a braze para fazer as transações. Então eu tô eh tô tendo algumas reuniões aí com com g de comunicação, ver o que que tá faltando, o que que não tá, se é viável ou não, né? Porque a ideia não é se conectar com a customo, sendo que eu vou ter que sair para migrar para Brazy no curto prazo também, tá? Então não é não é 100% de certeza, mas tudo indica que que a gente vai fazer o transnacional pela base também, tá?  
**Vinicius Gomes Felipe:** Aí,  
**Marina Prevot:** Sì.  
**Aurelio Saraiva:** E aí o outro ponto rapidinho sobre Vai  
**Vinicius Gomes Felipe:** deixa eu só só reagir Aurélio, só para para pro Renan também tá por dentro.  
   
 

### 00:19:02

   
**Vinicius Gomes Felipe:** Tudo que é transacional acontece lá no customero,  
**Aurelio Saraiva:** fala  
**Vinicius Gomes Felipe:** relacional acontece na Brazy. Então o Relacional Score ele comentou, o transacional Score ele comentou, tem o projeto para migrar tudo aqui pr para dentro da braz.  
**Aurelio Saraiva:** Boa. E aí eu completar sobre eh novamente aí sobre a tabela do do lead return, tá? Esse é um ponto que aí que tá. Não que a tabela não vai ter que existir, tá? Eu acho que ela precisa ter atualizada em algum momento, tá? Mas se a gente for analisar a capacidade da nova esteira de autoecity no momento que eu tô entregando em abril ou talvez até em maio ali, né, ela não consegue atender lei de returno. Então eu não adianta eu criar uma campanha de de CRM fazendo que pedindo para essas pessoas voltarem paraa esteira de return, né, porque elas não vão conseguir avançar, tá? Por quê? Porque a esteira, a esteira nova e a esteira antiga, elas não se conversam. Então eu não consigo mandar um return paraa esteira antiga, né? ela tem que se voltar uma esteira para esteira nova, só que a esteira nova a gente precisa desenvolver alguns outros recursos ainda ali para poder suportar o retâe.  
   
 

### 00:20:08

   
**Aurelio Saraiva:** Então talvez a gente tem uma janela aí, tá? Mesmo depois do lançamento, talvez de de um mês ou dois, né? Até que realmente a gente consiga realmente eh agora fazer o return aí dessa dessas pessoas aí, tá? Que é um percentual ainda bem baixo, tá? Deveria  
**Marina Prevot:** Eh, eu acho que inclusive tá bom que o Mat levantou a mão, porque acho que o principal ponto aqui,  
**Aurelio Saraiva:** ser.  
**Marina Prevot:** eu acho que returning é só o nome da tabela, tá? Eu acho que tem leads novos também nessa tabela. A gente também acompanha eh resultados de marketing por essa tabela, né? Nossos KPI, nossos reports oficiais dentro dessa tabela. Então, acho que era importante o Mate falar eh o que que ele consome dessas tabelas aí,  
**Aurelio Saraiva:** Ah.  
**Marina Prevot:** de quais tabelas que ele consome, se vai sumir, porque isso impacta mais, tá? Ele ele tá impactando a nossa visão também de resultado.  
**Aurelio Saraiva:** Não, tranquilo. É que para mim tá como nome lead return ali, para mim só tô lidando só com o lead return, né? Ou seja, é só lead que eu quero fazer umação de CRM return.  
   
 

### 00:21:05

   
**Aurelio Saraiva:** Mas beleza,  
**Matheus Andrade:** É, não,  
**Aurelio Saraiva:** eu vou deixar o mat explicar  
**Matheus Andrade:** só complementando isso. É, não,  
**Aurelio Saraiva:** aí.  
**Matheus Andrade:** só complementando isso. Essa tabela nasceu como sendo um foco no return, mas acabou que a gente foi colocando outras coisas e hoje ela traz todos os leades de todas as BUUS. Então é só um consolidado de toda a nossa captação cross credita, digamos assim, que a gente usa para acompanhar esse resultado de marketing. Mas assim, em termos da atualização dessa tabela, eu acho que é o menor de todos os problemas. Isso aqui é a coisa fácil da gente ajustar, é só a gente reapontar ali pras novas fontes, entender como que elas funcionam, a gente traz esse leads também que vierem da nova experiência. Eu acho que essa aqui a a leite return em si não deveria ser uma preocupação muito grande, que é ajuste de qu do nosso lado  
**Aurelio Saraiva:** É isso.  
**Matheus Andrade:** aqui.  
**Aurelio Saraiva:** A gente consegue fazer uma union, né? A gente consegue fazer um celé union que agrega adicional,  
**Matheus Andrade:** Exato.  
**Aurelio Saraiva:** dado adicional que vem de outra fonte de dados,  
**Matheus Andrade:** Exatamente.  
**Aurelio Saraiva:** né?  
   
 

### 00:21:48

   
**Matheus Andrade:** Então isso que a criação,  
**Marina Prevot:** Ah. Aí,  
**Matheus Andrade:** a alimentação dessa tabela aqui acho que não sei uma preocupação grande que é só a gente conhecer as fontes e fazer essa junção.  
**Marina Prevot:** Aurélia, só importante que o time de CDP se esse union altera alguma coisa nos detalhes reversos, tá? Se a gente o que que tem de impacto ali, a gente precisava entender com o time de CDP se existe um retrabalho ali dessa parte. Ups.  
**Aurelio Saraiva:** Não, perfeito. Eu acho que vale ser ali, tá? E ele vale depois a gente levar para essa tabela também. Eu acho que é importante vocês ter essa informação que é qualquer esteira que tá rodando aquele lado, tá? Porque a gente vai ter que, se vocês têm eh eh métricas de marketing eh reportes oficiais aí, né? Eh, a gente vai precisar ter reportes separados, né? O que que é o o qual é o desempenho da nova esteira e qual é o desempenho da esteira antiga. Então, é importante que a gente consiga diferenciar esses resultados aí na hora de gerar médica, né? Então, eh, acho que é importante levar essa informação, mas eu acho que tô só levantando um ponto aqui, mas depois a gente poste uma uma frente de trabalho para ver isso aí, tá?  
   
 

### 00:22:50

   
**Ana Peres:** Então eu acho que aqui o principal ponto era só trazer esses alinhamentos aqui, eu acho que paraas principais lideranças, eu acho que aqui de próximos passos a gente fazer uma reunião então aqui de trabalho mais técnica aqui com Vini Gomes, Marina Mates, enfim, eh, e aí a gente planejar melhor, como fazer isso da melhor maneira pra gente tentar evitar o máximo problemas, né, na virada e pra gente não perder dados, enfim, conseguir contribuir para que essa nova arquitetura entre, mas dentro dos formatos ideais, pra gente não perder ali dados de originação e continuar fazendo as campanhas. Tá bom, pessoal?  
**Vinicius Goromar:** E chama tu também, Ana,  
**Ana Peres:** Ah,  
**Vinicius Goromar:** porque acho que tudo que envolve returning é bastante sensível,  
**Ana Peres:** é verdade,  
**Vinicius Goromar:** assim,  
**Ana Peres:** sim.  
**Vinicius Goromar:** a gente tem que garantir que as coisas não vão não vão quebrar em nenhuma esfera aqui.  
**Ana Peres:** Eu vou puxar então o papo de trabalho agora, quem vocês acharem que deve participar também. Vou colocar aqui basicamente as lideranças que estão aqui e aí vocês podem ficar à vontade para incluir outras pessoas e aí a gente conversa mais tecnicamente pra gente tentar alinhar todos os pontos. Pode ser?  
**Aurelio Saraiva:** Pode ser. Eu acho que tem que ter alguém de CDP, tá?  
   
 

### 00:23:50

   
**Aurelio Saraiva:** Ou de dados aí na na conversa, tá?  
**Ana Peres:** Tá abrindo  
**Aurelio Saraiva:** É importante ele estar ali porque assim, eles que vão disponibilizar as tabelas para vocês do lead return,  
**Ana Peres:** sim.  
**Aurelio Saraiva:** tá? Por exemplo, para fazer a junção,  
**Ana Peres:** Tá,  
**Aurelio Saraiva:** fazer os ETL e tudo mais, tá?  
**Ana Peres:** tá bom, gente. Provavelmente eu vou ter que dar uma atropelada nas agendas, mas aí se ficar muito difícil vocês vão me dando um toque, tá bom? Pra gente tentar falar ainda essa semana.  
**Renan Santos:** Boa. Você vai precisar da gente aqui também, Aurélio? Tá, eu ou é mais interno isso? Discussões de trabalho?  
**Marina Prevot:** Gente, TRX vai precisar falar com a gente também,  
**Aurelio Saraiva:** Não pode me colocar em todas.  
**Marina Prevot:** tá?  
**Aurelio Saraiva:** E aí, aí eu se dependendo do tema, se eu achar que não preciso tá, eu me inclui aí que aí eu participo com vocês pra gente tentar destravar isso o mais rápido  
**Renan Santos:** Bom, eu perguntei porque na quinta a gente tem uma recorrente,  
**Aurelio Saraiva:** possível.  
**Renan Santos:** tá? Toda quinta com todo esse pessoal. Acho que eu concluí a Ana agora e alguém mais que vocês tinham pedido proclist, que foi o Mateus ou Vinícius, não lembro.  
   
 

### 00:24:43

   
**Renan Santos:** Ah, o Vinícius já tava. Acho que foi Mateus.  
**Ana Peres:** É o Mateus.  
**Renan Santos:** Eu coloquei.  
**Ana Peres:** Uhum. Tuane também daqui paraa frente.  
**Renan Santos:** Boa. É, depois a gente pode incrementar lá, tá? Mas ela é mais focada para alinhamento. Acho que ali seria legal a gente já chegar na quinta,  
**Ana Peres:** Угу.  
**Renan Santos:** talvez, com alguma coisa mais planejada, vamos dizer assim, né? Do que que seria, o que que precisaria de esforço de vocês para fazer as mudanças, o que que dependeria da gente, tudo mais.  
**Aurelio Saraiva:** Eh, eu acho que tem outro outra outro Sim que a gente tem que é o GT GT estratégico, tá? que a gente tem aí de auto novo Autoe, né? Talvez eh eu acho que não precisa estar todo mundo aqui, né? Que acontece na sexta-feira, mas tem alguém representando lá essa questão de marketing aí, tá? Então esse daí tá o tá o Fábio, né? Tem tem o Fábio, tem o Vitinho, tem uma pessoal de lideranças ali representando várias áreas em si, sobre todo o ponto estratégico dessa frente aí. Então seria legal ter alguém de marketing aí representando esses pontos aí, tá?  
   
 

### A transcrição foi encerrada após 00:26:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr