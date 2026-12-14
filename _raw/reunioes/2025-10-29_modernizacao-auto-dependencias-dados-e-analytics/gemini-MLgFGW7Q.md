# ð Anotações  

 29 de out. de 2025

## Modernização Auto - Dependências Dados e Analytics

Convidados [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com)

Anexos [Modernização Auto - Dependências Dados e Analytics](https://www.google.com/calendar/event?eid=NDZlMGExdGNncTZqajFyOXB0cnU4NHFlZzYgdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.8zm9krh5br2n) 

  

### Resumo

Thiago Goncalves iniciou o debate sobre a desidratação do "core", destacando o desafio de reduzir a dependência de dados, especialmente devido às inúmeras *queries* no Redshift que referenciam o core e à complexidade das mais de 10 tabelas de dados pessoais (PI) no core, como apontado por Eduardo Costa. Ronaldo Dias explicou que a estratégia de migração focará em remover dados pessoais (cadastrais), usando 'persons' como fonte da verdade, mas ressaltou que a manutenção da escrita na base antiga minimiza o impacto imediato em dados, enquanto Aurelio Saraiva e Eduardo Maçan levantaram preocupações com a divergência de dados e a falta de histórico de versões de 'person' no Redshift. Thiago Goncalves e Leandro Mendes Ferreira sugeriram que a solução ideal para o universo analítico é adotar uma modelagem por domínios (como MDM de 'People') para abstrair o consumo de dados, o que exige um alinhamento estrutural, e Ronaldo Dias informou que foi decidido não migrar dados históricos do core e se comprometeu a documentar os *deparas* e regras de tradução para a estimativa de esforço.

### Detalhes

  - **Desafio da Desidratação do Core** Thiago Goncalves introduziu o objetivo de desidratar o "core", migrando para plataformas padrão e ferramentas utilizadas em desafios, visando reduzir a dependência do core em relação a dados. O principal desafio de dados é que o core, além de ser fundamental para produtos, tem problemas com *queries* e o restante do ambiente não gerenciado, com quase todas as *queries* no Redshift referenciando o core. A intenção é entender a estratégia de engenharia, como a migração de tabelas, para que o lado de dados comece a lidar com o acoplamento e priorizar essa frente sem travar a engenharia ([00:01:29](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.npu4wschfdti)).
  - **Estratégia de Migração de Dados Pessoais** Ronaldo Dias complementou que a estratégia de migração não tem impacto imediato de curtíssimo prazo em dados, pois a escrita na base antiga ainda está sendo mantida. O foco do time de migração do core é remover dados pessoais (cadastrais) das tabelas do core, usando 'persons' como fonte da verdade, para evoluir para outros componentes em seguida. Embora a mudança seja transparente para dados no momento, é crucial planejar o futuro para evitar manter a estrutura do core apenas para dados analíticos ([00:02:50](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.mrcmcv342ap6)).
  - **Complexidades da Migração de Pessoas** Eduardo Costa destacou que o core não possui uma única tabela para dados de pessoas, mas sim mais de 10, o que complica a migração e a descontinuidade, pois as *queries* podem usar essas tabelas separadamente ([00:04:05](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.qh04jq6ogdvj)). Aurelio Saraiva alertou que manter a estrutura transparente aumenta a complexidade para o time de desenvolvimento no curto e médio prazo, exigindo a manutenção de duas estruturas e o risco de des sincronização de novos campos PI (Informação de Identificação Pessoal) com 'persons' ([00:05:33](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.wm2dm4u2d8wm)). Eduardo Maçan também apontou para a inevitável divergência de dados entre o core e os dados analíticos devido a falhas como mensagens não lidas ([00:08:02](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.yhb0zv2slevr)).
  - **Desafio Histórico e de Versões em Persons** Aurelio Saraiva levantou um ponto crucial sobre a resolução de dados em 'person' para consumo analítico: o Redshift salva apenas a última versão de 'person', sem o histórico completo. O problema é que a última versão de 'person' pode não ser a versão presente no core, o que exige vincular a versão específica de 'person' para análises, adicionando complexidade ([00:06:54](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.2c0pl5y6i7cb)). Ronaldo Dias explicou que a questão das múltiplas versões é relevante, pois a pessoa pode ter versões divergentes em diferentes produtos (exemplo: empréstimo em "auto" e "home"), e o core precisa saber qual versão está sendo utilizada ([00:09:09](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.n6udw5h8428x)).
  - **Preocupações com Divergência de Dados Analíticos** Thiago Goncalves expressou que sua maior preocupação do lado de dados não é a manutenção das estruturas, mas sim a divergência de dados que inevitavelmente ocorrerá, tornando o universo analítico uma "bagunça gigantesca" onde ninguém saberá qual é o dado correto. Por isso, é importante começar a planejar a migração completa o mais cedo possível ([00:10:36](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.1rb2lu3seho8)). Além das múltiplas tabelas, a questão das versões e o consumo de dados de 'people' a partir de múltiplos lugares tornam a informação divergente ([00:11:43](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.241j2b74p5uz)).
  - **Estratégia de Modelagem por Domínios em Dados** Thiago Goncalves mencionou que uma das estratégias de dados é mapear e modelar por domínios (ex: 'lead', 'pessoa', 'finance'), onde a informação de 'people' seria consumida de um único lugar, como o MDM de 'People' (MD People) ([00:12:50](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.63tdtbkf2ca1)). Leandro Mendes Ferreira concordou que a solução ideal é criar uma modelagem intermediária de abstração (multidimensional ou por domínio), atuando como uma interface para o consumo de dados, o que minimizaria o impacto de futuras mudanças, considerando que atualmente existem 5.000 *queries* consumindo tabelas do core ([00:14:09](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.jvayj4id29v9)).
  - **Migração de Dados Futuros e Casamento de Estratégias** O foco imediato é migrar tudo relacionado a 'person' para 'person', mas outros tipos de dados como 'documents', 'assets' e 'loan application' (LAP) precisam ser migrados em seguida, o que é um desafio ([00:16:57](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.ij7hltih2xbg)). Thiago Goncalves sugeriu que, devido à dificuldade, seria ideal casar os *backlogs* de mapeamento de domínios com a migração do core ([00:18:29](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.aaqxrzp4z991)). A dificuldade reside no fato de que a estratégia de domínios de dados (visão de negócio) não está casada com os domínios de serviços e aplicação, o que exigiria um trabalho estrutural grande ([00:23:32](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.ov0d1bo8yo8q)).
  - **LAP e Funis Analíticos** Aurelio Saraiva sugeriu que seria benéfico trabalhar em um domínio ou camada específica para "loan" (empréstimos), focada na *Loan Application* (LAP), para construir funis ([00:20:38](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.5w9wop1vwadd)). Eles argumentaram que a LAP centraliza informações cruciais sobre as condições, valor, cliente e *lead time* das propostas, facilitando a construção de funis analíticos e evitando a coleta de informações de múltiplos eventos. Eduardo Maçan questionou o valor de ter dados de LAP, que parecem voláteis, no *data lake*, sugerindo que o valor estaria nas transições (eventos) ([00:21:43](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.1nfa64plfye3)).
  - **Desafios no Reapontamento e Reconstrução de Queries** Leandro Mendes Ferreira explicou que a solução ideal exige refazer a modelagem em *data engineer*, o que pode exigir a alteração da lógica de muitas das 5.000 *queries* existentes, e não apenas o reapontamento, devido a mudanças de granularidade, agregação e colunas ([00:25:56](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.7f7r7m2zbb27)). Eduardo Costa acrescentou que muitas tabelas do core são desnormalizadas, e a migração para estruturas normalizadas exigirá readequação e *joins* adicionais nas *queries* ([00:27:10](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.rlcayltogtiv)).
  - **Escopo da Migração e Próximos Passos** Ronaldo Dias informou que foi acordado não migrar dados antigos/históricos do core (anteriores ao Person em auto), devido ao esforço e à incompatibilidade estrutural ([00:29:44](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.lhvftnp3hqor)). Aurelio Saraiva mencionou a migração do *service V2* (*user account*) para Conclusive como um cenário potencialmente mais simples, com apenas uma tabela, para validar hipóteses de migração ([00:31:04](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.g07xs4pn0njl)). Como próximos passos, Thiago Goncalves propôs uma conversa técnica aprofundada com Ronaldo Dias e Eduardo Costa para levantar o esforço de migração e planejar a negociação com as áreas ([00:32:48](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.qyq6oa98ncn7)).
  - **Planejamento da Migração Analítica e Documentação** Thiago Goncalves reiterou a necessidade de descontinuar a manutenção de sistemas em paralelo e começar a planejar as migrações, buscando casá-las com a estratégia de domínios ([00:34:04](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.e8t5k2bri1qi)). Leandro Mendes Ferreira solicitou o cronograma e os próximos passos da engenharia para alinhar o trabalho em dados ([00:35:15](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.9l45iua7592l)). Ronaldo Dias se comprometeu a documentar os *deparas* dos dados (de X para Y) e as regras de tradução (agrupamento ou quebra de campos) para facilitar o *estimation* e a automação de algumas tarefas ([00:37:25](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.dadjskae8ptu)) ([00:41:13](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.f9n9a9u7karf)). Adriano Goncalves Da Silva ficou responsável por coordenar as conversas com Ronaldo Dias para iniciar o processo de descoberta ([00:42:26](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.aehandjwpnvw)).
  - **Verificação de Evento no Amplitude** No final, Ronaldo Dias pediu a Adriano Goncalves Da Silva para verificar um alerta do Amplitude, que indicava que o evento de *lead\\\_pré-qualified* (BU=home) estava zerado desde o dia 24 ([00:42:26](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.aehandjwpnvw)) ([00:44:40](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.qliw3zd1rta2)). Ronaldo Dias estava preocupado se o evento havia parado de ser emitido (problema de aplicação) ou se tinha sido desativado, o que seria tranquilo, pois o evento é usado apenas pelo Marketing ([00:42:26](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.aehandjwpnvw)). Adriano Goncalves Da Silva confirmou que a Dani provavelmente havia bloqueado o evento como parte de uma limpeza, pois ele apareceu como bloqueado ([00:43:48](https://docs.google.com/document/d/1JnwWtbTUK_yXSYCV99dRo7xbvVTlCxODD0KMLgFGW7Q/edit?ouid=108913238464406425154#heading=h.luc76hr788g0)).

### Próximas etapas sugeridas

  - Ronaldo Dias documentará o de-para dos dados, incluindo regras de tradução, para facilitar o processo de migração.
  - Adriano Goncalves Da Silva coordenará as conversas com Ronaldo Dias sobre o processo de descoberta e levantamento de informações.
  - Adriano Goncalves Da Silva verificará o status do evento "lead\_ underline pré-qualified" no Amplitude e confirmará se foi desligado ou se há algum problema de emissão.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pVTsCU0Hh-qzt_080uGQDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 29 de out. de 2025

## Modernização Auto - Dependências Dados e Analytics - Transcrição

### 00:00:00

   
**Thiago Goncalves:** E um dos objetivos aí depois Marcé, Aurélio Ronaldo, por favor, vocês me complementem corretamente ali, é começar a fazer uma desidratação agora do core, né? sair do coreigrando para as outras plataformas padrões, adotei aqui eh outras ferramentas, padrões utilizadas dentro de desafio. Além de desafio do lado de dados é de uma desafio do lado de dados.  
**Eduardo Maçan:** Eu não vi nada.  
**Ronaldo Dias:** Ah, voltou.  
**Aurelio Saraiva:** Да.  
**Thiago Goncalves:** Na minha visão, o grande desafio do lado de dados, além dos desafios aí da engenharia, gente, o vento lá fora, deixou meu cabelo aqui igual doido, eh, é que a core, não tem esse nome à toa, é a core. Além de todos os produtos que a gente cria e consome, que tem uma dependência grande com a gente aqui dentro, principalmente com data products, existe um grande problema que são as carries e todo o resto do ambiente que não é exatamente gerenciado pra gente, né? Eh, e basicamente se a gente for parar para pensar, eu acho que quase toda a carry que tem hoje dentro do RIDESH tem alguma referência core eh, de alguma maneira, eh, por n motivos eh já conhecidos.  
   
 

### 00:01:29

   
**Thiago Goncalves:** Então, existe uma dependência muito grande desse projeto para, de fato num processo depois a gente conseguir desligar a core que tem e essa dependência com dados. E aí, esso daqui é a primeira conversa com a intenção aqui de conhecer um pouco melhor do lado da engenharia, de qual que tá sendo uma estratégia, eh, do que que a gente tá pensando em migrar primeiro, se a gente já tem assim quais são as tabelas que vão ser migradas, se a gente já tem esse tipo de informação. E aqui do lado de dados a gente começar a pensar e nem tô envolvendo data products aqui ainda, que vai ser para mim a grande impactada do lado de dados, né, além da dos outros times, pra gente começar a pensar como que a gente lida com isso, né? como que a gente vai conseguir eh trazer até para discussão priorização dessa frente como um todo. Eh, e como que a gente também não trava a engenharia de um uma certa maneira aqui, né, que a gente consegue também apoiar a engenharia a acelerar o processo de modernização a de um lado, com a gente também conseguindo fazer essas migrações, enfim, seduzindo um acoplamento aí dos times como um todo. A ideia é essa aqui.  
   
 

### 00:02:50

   
**Thiago Goncalves:** Hoje eu diria que o principal objetivo é a gente tá um pouco mais a par do que já tem mapeado, de qual que é o plano e o que a gente já tá executando.  
**Ronaldo Dias:** Boa.  
**Thiago Goncalves:** M.  
**Ronaldo Dias:** E acho que esse é um desafio legal até, Thaago, até para pra gente já começar a pensar. Não não tem um impacto de curtíssimo prazo a a estratégia que a gente tá adotando aqui do ponto de vista de dados, porque a gente tá mantendo ainda escrita na base antiga, tá? Mas é um ponto super relevante esse esse tema, não só pela sei lá desafio do do acoplamento que a gente tem com a base do core em dados, mas se a gente for ver na no como um todo se a estratégia sair do core, a gente deveria sair tanto do ponto de vista de aplicação de uso, mas também do ponto de vista de dados, né? Seria bem ruim a gente ter que manter no futuro essa estrutura só porque a gente tá ali tendo dado analítico ainda sendo consultado nessas bases. Então só um resumão rápido, depois se o Aurélio, o Eduan quiserem complementar, né? O hoje a gente tá 100% focado no time de core migration em tirar tudo que é dado pessoal, então todos os dados cadastrais da pessoa, tudo que relacionado à pessoa, eh, das tabelas do core para ter como fonte da verdade persons, tá?  
   
 

### 00:04:05

   
**Ronaldo Dias:** a gente quer evoluir para os próximos componentes, mas nesse momento o time tá atuando 100% focado nesse tema, tá? Então, em teoria, todas as tabelas onde a gente tem uma referência a algum dado pessoal, a gente vai reapontar a escrita pra plataforma e a leitura pra plataforma, mas vai manter ainda escrita no primeiro momento, pelo menos esse momento, né, ainda ocorrendo na tabela original do core, tá? Por isso que eu comentei que eh em teoria é transparente aqui a mudança que a gente tá fazendo para dados, porque o dado vai continuar ainda existindo nas tabelas como como é hoje, tá? Mas eh com certeza é importante a gente olhar pro futuro, pensar em talvez parar de usar dado analítico de pessoas eh do core e passar a usar alguma referência que não esteja ali. Questão a gente continua com esse acoplamento ainda nessa parte, né? Você podem reagir, pessoal.  
**Eduardo Costa:** Eh, só um complemento rápido, né? Hoje uma coisa que dificulta, né? Tanto no processo de migração, descontinuidade, eh, desses dados no core, é que hoje o core ele não tem uma única tabela onde estão os dados de pessoas. Existem algumas tabelas, talvez um pouco mais de 10, por exemplo. E dessas 10 tabelas, por exemplo, a gente pode ter query que usa elas de forma separada, né?  
   
 

### 00:05:33

   
**Eduardo Costa:** Então, se a gente tivesse uma única tabela no clórum, onde os dados tivessem centralizados, seria até mais fácil a gente fazer mapeamento e tudo mais. Então, existem algumas tabelas, então isso gera um esforço adicional engenharia, né, no que a gente tá trabalhando agora. Mas quando a gente projeitar de fato eh mudar as referências aí no lado de data, nas queries e nos processos, a gente vai ter que se preocupar com isso também, né? eh de listar ali algumas tabelas de contextos diferentes para fazer essa essa mudança.  
**Aurelio Saraiva:** Eh, eu ia complementar que assim, beleza, por mais que seja transparente, o Ronaldo comentou ali, né? Eh, manter essa estrutura de manter transparente, tá? Eh, isso, eh, aumenta no curto ou em médio prazo, tá, a complexidade pro time de desenvolvimento, tá? Ou seja, porque o time de desenvolvimento tem que manter duas estruturas, né? Eh, tem que garantir que eu tô eh eu tô escrevendo corretamente na na IPI, né? Porque assim, passou dois meses, por exemplo, o time já meio que esquece e vai lá cria um campo novo em alguma alguma estrutura, né? E beleza, criou mais um dado Pia aí fora do contexto que ele não lembrou de sincronizar com pressa, por exemplo.  
   
 

### 00:06:54

   
**Aurelio Saraiva:** Por quê? Porque precisa de ajuste manual, tá? A cada momento. Então é um ponto importante aí em termos de de manutenção, tá? eh eh como é que a gente eh acelera, né, e cria um plano pra gente descontinuar essa esses dados em si, tá? E aí eu ia trazer um outro ponto, tá? Ô, ô, Thago, eh tem algo que a gente precisa resolver a nível de dados em person, tá? Para conseguir consumir os dados corretamente do core, tá? O que que eu quero dizer com isso, tá? Eh, dentro do headshift a gente salva apenas a última versão de Pers, tá? Se eu não me engano, a gente não salva o histórico inteiro de P, ou seja, a gente manda evento a cada edição, né, e vai meio que sobrescrevendo sempre a a última linha, tá? O problema é que a última versão de não necessariamente é a versão que tá no corpo. Então, pensa que o cor, né, ele vai estar apontando para várias eh várias versores do tempo, né, de registro diferente, tá? Então eu preciso, quando eu precisar fazer isso a nível analítico, tá?  
   
 

### 00:08:02

   
**Aurelio Saraiva:** Eh, além de eu vincular person, eu tenho que saber qual que é a pensão de persa, tá? Que pode ser a 15, pode ser a 20, pode ser a última, sabe? Então, eh, tem um ponto a mais aí de complexidade que eu eh eu tava mapeando esses dias, tá? Não tava no radar. Eu me liguei nesse detalhe esse esses dias aí, quando eu fui consultar algumas coisas no Rift e me deparei com esse problema.  
**Eduardo Maçan:** E eu, basicamente, Aurélio falou que eu ia falar, eu ia colocar um pouquinho mais de ênfase na no fato de que os dados inevitavelmente também vão divergir eh por outros fatores, não porque alguém adicionou um campo novo, mas porque, sei lá, uma mensagem pode ser pulada ali, não ser lida e não ser não ter sofrido uma atualização, tal. Então, a partir do momento que a gente coloca isso no ar, a gente meio que além da complexidade que aumenta com o tempo, a gente também vai ter divergência de dados entre o core e o e o e os dados analíticos também com o tempo. Então a gente acaba tendo que ter uma janela ali que a gente tem que focar para resolver o problema.  
   
 

### 00:09:09

   
**Eduardo Maçan:** Fim.  
**Ronaldo Dias:** É, acho que só até trazer minha visão aqui complementando rapidinho, né? Acho que até o ponto da gente adicionar alguma informação no futuro tem o risco maior de isso existir em persone. Se a gente adicionar algum pii novo, né? Porque como person dados, o dev vai ser muito vai ser mais direcionado a incluir lá e talvez esquecer de complementar isso no core. E se a gente tem a base do core como a base analítica, a gente pode ficar com gap de informação, tá? E só trazendo um ponto aqui também rápido, né? Essa questão das múltiplas versões que o Aurélio e o Maçã comentaram, ela é relevante porque a person ela pode existir no produto de auto. O cliente pode estar pedindo um pedido de empréstimo em alto e ele pode estar em paralelo fazendo um pedido de empréstimo em home. Então a versão da pessoa que tá em home e em alto, elas vão naturalmente divergir e é natural, é esperado. Eh, mas o o core ele sabe qual versão, né? auto está utilizando isso deveria ser acessível e ambiente analítico também.  
**Thiago Goncalves:** Ah, o o o Mar comentou uma das coisas que eu ia comentar aqui para mim, acho que só para para deixar claro também pro pro pessoal aqui de dados, na minha visão, tá?  
   
 

### 00:10:36

   
**Thiago Goncalves:** De tipo qual é a minha preocupação do lado de dados? Eh, é menos no ponto que o Aurério trouxe como pessoa de dados, tipo, sei lá, ah, vou ter que ter mais cinco deves aqui, sei lá, é o problema do maçã, ele vai virar se virar para ter mais cinco devs para dar manutenção nas duas coisas. né? Tô eh só que a minha maior preocupação, na verdade, é o que o que o Maçã comentou, é que mesmo mantendo essa replicação, em algum momento isso aqui vai dar m\*\*\*\*, porque vai ter evolução do outro lado, vai ter divergência e aí o universo analítico vai virar uma bagunça eh gigantesca, porque ninguém vai saber o qual é o dato. E a gente já tem vários casos assim, né? Então, por isso que eu acho que é um ponto importante da gente começar a conversar já agora no começo do projeto e aí ter esse lead time de, tipo assim, putz, vamos ter um desafio aqui que vai ser migrar tudo isso, eh ter uma data eh de sei lá, três, seis, sei lá quantos meses para que tudo seja migrado e não tenha ninguém eh consumindo esse dado do core.  
   
 

### 00:11:43

   
**Thiago Goncalves:** E aí, só para entender um pouco da complexidade, além de ser 10 tabelas ali que usam dados, tem as nersões, né? Eh, aqui é só que aí tem uma coisa aqui que eu tava pensando que eu vou pedir ajuda do Leandro, Cléo e Adriana pra gente pensar.  
**Ronaldo Dias:** São mais de 10, tá? 10 aí chute baixo, tá? É bem mais de 10, tá?  
**Thiago Goncalves:** Eh, só uma dúvida aqui que eu fiquei, eh, Ronaldo, você colocou ali CCB, employments, address, people. O que que o que que significa isso? você colocou como exemplo e o  
**Ronaldo Dias:** Eh, exemplos de tabelas, tá? Eu só citei algumas aqui, mas eh, por exemplo, dado de emprego fica numa tabela que é aqui, eu coloquei até não é nem o nome exato da tabela, tá? Que é referente a employments, tem a BKF People que tem o dado da pessoa, mas a gente tem fotos dessas pessoas na CRT análisis ou na CCB. Então, são exemplos de tabelas aqui, tá? Mas a lista é grande.  
**Thiago Goncalves:** Tá, entendi. É, eu eu uma das coisas que eu tô pensando é que dependendo de começar a acho que só para contextualizar também o pessoal de engenharia que talvez não tá tão contextualizado com uma das estratégias que a gente tá tocando em dados também.  
   
 

### 00:12:50

   
**Thiago Goncalves:** Uma das estratégias que a gente tá tocando em dados agora é começar um mapeamento de domínios e modelagens por domínios de dados. sei lá, vou ter o domínio de lead, domínio de pessoa. Tô trazendo um exemplo qualquer aqui, mas a gente tem o domínio de finance, que é uma das coisas que a gente tá fazendo. E aí, a partir dessas tabelas que vão ser modeladas eh do lado analítico por domínios, eu não vou ter tipo eh vamos supor dados de people da person. Eu tenho um único lugar que todos os outros produtos e a área analítica deveria consumir essa informação só de um único lugar para evitar, tipo, os problemas que a gente tem hoje de todo mundo consumir informação de people, por exemplo, de n lugares diferentes, a gente tem informações divergentes, né? um exemplo aqui eh de como que a gente tá fazendo. Só que dependendo da da informação de como que isso é consumido hoje, esse dado, eu acho que para Person, eh, eu fico na dúvida se do lado analítico aqui, o a Le Adriane Clá, vocês sabem, acho que a gente vai ter que envolver a Mi também ali para ela entender isso, porque a gente já tem o plano lá em Data Products, que seria eh referenciar sempre o MDM de People, né, o MD people.  
   
 

### 00:14:09

   
**Thiago Goncalves:** Então, tudo que é dado de MD people, eu pego de people. Eu não vou pegar de outras bases, eh, ali, por exemplo, porque people, em tese, consome da person, consome de todos os outros lugares, eh, e traz a visão daquela pessoa, né? Então, em tese para para se é o dado para saber quem que é aquela pessoa, o contato e afins, a gente já tem até alguns produtos que acabam consumindo só do MD People. Eh, mas eu não sei se atende todos os casos de uso específico, provavelmente não, porque eu devo ter um monte de outras necessidades, mas seria um facilitador aí na minha visão, pelo menos para essa primeira fase do do do projeto. لا  
**Leandro Mendes Ferreira:** É o que eu ia dizer, você já disse pedaços. Eh, a solução ótima pra gente resolver aqui em em dados é a gente criar modelagem multidimensional, por domínio, o que for, mas a gente criar uma modelagem que é uma camada intermediária de abstração da do consumo dessas tabelas, né? Meu levantamento aqui, eu acho que tem coisa duplicada, mas assim, hoje a gente tem 5.000 queries que consomem alguma tabela de alguma tabela de core e mais de 228 por tabelas que tá algum algum produto ligado que consome dados de core.  
   
 

### 00:15:41

   
**Leandro Mendes Ferreira:** Isso é enorme, esse é basicamente quase o datale, então a gente precisaria fazer esse domínio, essa modelagem, dimensionar alguma coisa que a gente colocasse como interface, porque quando a gente tivesse novas eh novas mudanças ou evoluções ou qualquer outra coisa, a gente não eh atingiria granular dessa forma, a gente atingiria só as interfaces que a gente tem, que são essas tabelas de meio ali modeladas. Eh, a estratégia que a gente pode fazer é seguir pelo domínio, né? A estratégia ótima seria seguir também uma modelagem multidimensional, só que isso é bem custos e demorado. E por fim, eu acredito que o domínio de pessoa, isso já existe no no MDM, né? Eh, então a gente deveria todos os dados que vem de algum tipo de pessoa, tanto física quanto jurídica, vim de algum MD. E aí a gente, só que a gente tem que fazer alteração de tudo, toda essa galera aí que tá granular dessa forma.  
**Thiago Goncalves:** Por exemplo, se a gente agora o foco é esse, né? Eu tava vendo o documento aqui que o Isso é Q3, Q1, Q1.  
**Leandro Mendes Ferreira:** Оп.  
**Thiago Goncalves:** Vocês vão tipo Q1 não, agora, né?  
   
 

### 00:16:57

   
**Thiago Goncalves:** O que vocês estão fazendo, personar tudo pr pra person. Esse quarter, vocês tm mais alguma coisa que vocês vão migrar, algum tipo de dado? Alguma coisa? Eh,  
**Eduardo Costa:** É porque no documento, eh, o documento tem outros contextos, né? Tem ali participantes, são as pessoas, tem veículo. A o o primeiro objetivo ali é é pessoas, né? Mas eh eu eu não sei se a gente tá considerando um segundo ali tipo de dados ainda em Q4.  
**Eduardo Maçan:** A a expectativa é que a gente ataque todas, mas a gente sabe da dificuldade disso e a gente tá refinando.  
**Eduardo Costa:** Vocês sabem dizer o Ronaldo?  
**Eduardo Maçan:** Eh, mas assim, a gente tem eh documents, eh persons, assets e lo é o todo que a gente precisa migrar.  
**Ronaldo Dias:** Так.  
**Eduardo Maçan:** E é uma coisa bastante desafiadora, a gente sabe disso, né? O o primeiro, a primeira dor vai ser sentida em persons, isso com certeza.  
**Thiago Goncalves:** Esse person também a gente por causa do MD People talvez seja o que a gente tenha um caminho mais pavimentado. Porque o que eu tô pensando, pelo que o Leandro falou, eh, quando vocês migrarem, ou a gente deveria talvez casar eh um pouco os backlogs do mapeamento dos domínios da das entregas de domínios com a migração.  
   
 

### 00:18:29

   
**Thiago Goncalves:** Que que eu tô pensando, né? Tipo, putz, vou migrar. Você acha que não faz nenhum sentido? L, você tá é não muda, muda, muda.  
**Leandro Mendes Ferreira:** Acho que faz todo sentido, mas tá muito longe do que a gente tá fazendo aqui, né? Porque as a estratégia tá casada com o negócio, os relatórios lá, vai muda completamente toda estratégia que a M tá fazendo.  
**Thiago Goncalves:** É o que eu tô falando.  
**Leandro Mendes Ferreira:** Assim, é começa do zero, né?  
**Thiago Goncalves:** Como que a gente consegue ligar? Aí é um desafio de tipo, porque aqui na verdade, né, não é a gente que manda no nosso backlog. Eh, a gente tá fazendo o que tá sendo bem direcionado com o Sérgio e assim, você vai ter que ter uma discussão de tipo, porque agora o que eu tô pensando é, pô, person, eu acho que é um negócio que tá um, tô um pouco mais confiante, mas bem entre aspas aqui, porque tem que aprofundar que o MD poderia poderia apoiar, só que quando tá falando de asset ou quando tá falando de outro documents, é algo que nem tá na na visão lá dos domínios documents, por exemplo, né?  
   
 

### 00:19:28

   
**Thiago Goncalves:** Tá, essa parte de document tá tá bem distante disso. E também não sei se exatamente document seria um domínio, né? Mas o que eu concordo é porque mais é não é um domínio de dados, é tipo uma entidade, é um um atributo, mais do que não sei o quanto a gente extrai de metadados esses documentos. de É, então não é que documents foi um exemplo ruim, talvez porque talvez eu nem queira ter tanta informação de documents no processo. Quero saber só se o documento foi validado ou não, sabe?  
**Ronaldo Dias:** Acho que é documents é mais o tipo de documento e o arquivo basicamente que ele que ele armazena, né?  
**Thiago Goncalves:** num  
**Ronaldo Dias:** Então, talvez é muito mais se foi enviado, se a gente tem esse documento ou não.  
**Eduardo Maçan:** Exato.  
**Ronaldo Dias:** Acho que é muito mais.  
**Eduardo Maçan:** Exato.  
**Ronaldo Dias:** É, mas acho que quando a gente fala da LAP e de asset, aí eu acho que talvez sejam exemplos melhores, talvez até desse cenário que talvez aplication isso.  
**Eduardo Maçan:** né?  
**Thiago Goncalves:** acho que é um bom exemplo, mas a lap a  
**Eduardo Maçan:** Tem alguma coisa que vai lá, porque ela me parece uma coisa tão transitória. Eh, que é lan application é meu agregador estado do do do pedido de prest enquanto ele tá avançando.  
   
 

### 00:20:38

   
**Thiago Goncalves:** É o que são os funis, né? Eh, a funil é cada etapa eh desse processo, muito provavelmente.  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** Eh, até pegando só esse gancho aí, ô Thago, assim, eh, eu acho que a gente deveria trabalhar num domínio ou alguma camada específica para longe, tá? Eh, para construir os funis, tá? A partir da Long application, tá?  
**Thiago Goncalves:** É.  
**Aurelio Saraiva:** eh, e não a partir dos das tabelas da dos dados, né? Ou seja, idealmente, né, todo mundo deveria estar conectado no upate, por exemplo, se eu pegar benefícios hoje, tá, ó consignado, vocês teriam hoje capacidade suficiente ali de estrutura didática para começar a funil somente a partir da application e  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** a partir da application coletar dados dos demais sistemas que precisem, tá? Então, eh, construindo, por exemplo, o funil, uma estrutura que consiga ali para para benefício, se deveria beneficiar para para todos os outros produtos também, tá? À medida que eles vão migrando, se integrando para um application, tá? Então a gente tem um benefício aí, é, é para construir funil,  
   
 

### 00:21:43

   
**Eduardo Maçan:** Porque a Low Application me parece ter um caráter tão volátil assim, né? Tipo, assim, eu não sei o qual o valor, valor certamente tem, mas qual que é assim a validade da gente ter isso num dataal que consultar as coisas de lá, né?  
**Aurelio Saraiva:** maçã. É para construir funil, por exemplo, quando a gente precisa de relatórios, né?  
**Eduardo Maçan:** Você dev deveria ser um Mas parece muito mais Então, mas parece ser muito mais alguma coisa que a gente tiraria dos eventos  
**Aurelio Saraiva:** Quantas propostas estão abertas? Quantas propostas estão em análise de crédito? Quantas propostas pararam? deu refluxo, foi pago, não foi pago. Isso tá tudo na L application, essas informações, né? Então, mas quem manda esses evento transmissão é L application.  
**Eduardo Maçan:** das transições do que do da estrutura de dados de low applications, não? Mas eu eu quando eu penso assim, eu penso em pegar assim a as tabelas, né, a estrutura de dados de long e levar isso pro data lake.  
**Aurelio Saraiva:** É, é sim, mas só se for pensar, ó, eh, a Lication é que tem as condições da proposta.  
   
 

### 00:22:39

   
**Eduardo Maçan:** Eh, o valor tá nas justamente nas transições, né? Esse que o meu ponto  
**Aurelio Saraiva:** Ela que é lá que eu sei, por exemplo, eh, se é top, não é top, eh, qual que é o valor que o cliente solicitou, quem que é o cliente, qual que é a garantia, qual que é a etapa que tá, quanto, qual o lead time de uma etapa para outra? levou, né? Tudo tá tá dentro da L Play. É esse que é o ponto, sabe? A gente não precisa sair coletando, né?  
**Eduardo Maçan:** M. No. ficou mundo aqui de repente.  
**Aurelio Saraiva:** Informações de 1 milhão de de eventos diferentes no ecossistema, sendo que tá tudo centralizado já, sabe? Eh, a gente consegue trabalhar de forma centralizada ali, né? E simplificar muito a a vida do time de dados para construir as funil, né? E ter que reconstruir de várias formas diferentes. Então, por isso que é um ponto extremamente importante, né? Eh, não para agora, mas pra gente rever depois, tá?  
**Leandro Mendes Ferreira:** Па.  
   
 

### 00:23:32

   
**Thiago Goncalves:** Olê rapidinho, desculpa.  
**Leandro Mendes Ferreira:** Se acho que eu vou falar um negócio meio polêmico aqui também, mas é assim, é independente do  
**Thiago Goncalves:** A gente só vai ter que sair aqui. Conseguimos antes, mas a gente tá ouvindo, tá bom? Tá todo mundo ouvindo aqui. A gente só vai pegar um cantinho aqui do do lado. Pode, pode continuar. Quer quer dividir?  
**Leandro Mendes Ferreira:** do conteúdo, independente do conteúdo do valor que a gente tem ali, dos dados e qual tabela vai ser.  
**Thiago Goncalves:** Tá ouvindo você?  
**Leandro Mendes Ferreira:** No final das contas, a gente tem que criar umas tabelas modeladas na área de engenharia de dados ali em data engirer, que a modelagem que a gente usar não importa, pode ser modelagem multidimensional, pode ser tabela chave, tabelão, não importa, mas a gente teria que ter algumas tabelas específicas que respondessem para aquele domínio. E eu acho que seria muito interessante a gente casar os domínios de dados com os domínios de serviço e aplicação, sabe? ter todo eles muito próximos, inclusive no mapeamento. Só que a gente tá fazendo isso separado.  
   
 

### 00:24:36

   
**Leandro Mendes Ferreira:** A gente tá trabalhando nos domínios de dados, uma visão para negócio que não estão casando com os domínios que de serviços e aplicação. Então essa pode ser uma oportunidade da gente casar esse trabalho, tá? Mas só acho que dá muito trabalho.  
**Aurelio Saraiva:** Por isso  
**Thiago Goncalves:** É, é, é trabalho é  
**Leandro Mendes Ferreira:** Dá muito trabalho. Uma coisa muito estrutural. Tem que mapear, tem que ficar seis meses só escrevendo. E eu sei como isso é problemática.  
**Ronaldo Dias:** Principalmente a parte que a gente tá falando da Lap aqui, né? Acho que person menos, mas a lap para essa característica dela é bem mais complexo.  
**Aurelio Saraiva:** Beleza. Vamos focar.  
**Thiago Goncalves:** fala.  
**Aurelio Saraiva:** Não, não. Vamos focar na Acho que já faz tempo. Trabalho para caramba já.  
**Thiago Goncalves:** É, então eu acho, eu acho que a gente deveria focar na person aqui até pra gente aprender como que vai ser o processo. Eh, e eu acho que a gente vai depender de priorizações que são até muito menos nossa, muito menos entre aspas, né? vai ter todo lado ali em Getap Products que vai ter bastante impacto, eles vão ter que arrepontar, mas já era uma missão ali da MI começar a utilizar mais o MDM, por exemplo, e já tem alguns produtos que utilizam, só que muito mais um impacto muito grande no stakeholder final.  
   
 

### 00:25:56

   
**Thiago Goncalves:** Eh, que aí eu acho, Lady que tem aquela provocação de tipo como que a gente consegue também facilitar esse processo de imigração lá, eh, usando IA, alguma coisa assim, trazer alguém para para apoiar esse tipo de cenário. Só que para mim a dificuldade não vai estar nem no reapontamento da K. apontar ainda quer você reapontar uma tabela, mas muito mais nas validações dos dados e de tudo que pode dar volumetria e afins, que é um trabalho grande do lado do time analítico, né?  
**Leandro Mendes Ferreira:** M. É, eu acho que a gente vai, a gente vai poder ter alguns facilitadores com IA, etc e tal, mas ele não é tão simples assim, porque a gente vai remodelar e a remodelar a gente muda a granularidade,  
**Thiago Goncalves:** assim negócio.  
**Leandro Mendes Ferreira:** a gente muda a agregação, a gente muda a coluna, muda muita coisa. Então a lógica às vezes das queres tem que ser alteradas, não só reapontadas, entendeu?  
**Thiago Goncalves:** Ah, tá.  
**Leandro Mendes Ferreira:** E como a gente tem 5K de querer apontando, talvez dessa 5K de querer hoje seja usado 500, mas ainda assim a gente tem pelo menos umas 500 queres de usuários de rides essas coisas que deve estar escrito daquele  
   
 

### 00:27:10

   
**Thiago Goncalves:** He.  
**Leandro Mendes Ferreira:** jeitinho gostoso, bonito, sabe que o usuário sempre faz. Vai ser bem bem complexo, tá?  
**Eduardo Costa:** M.  
**Leandro Mendes Ferreira:** Porque a solução ideal é a gente fazer essa modelagem e aí o pessoal vai ter que mudar a a provavelmente alguns casos vai ter que mudar a lógica que não vai estar no mesmo grão, não vai estar no mesmo no mesmo formato, não vai estar nas mesmas colunas, entendeu? Então não é um negócio. A gente pode, a gente pode não, a gente tem que ter os facilitadores, mas eu acho que não vai ter impacto baixo de jeito nenhum.  
**Eduardo Costa:** É, só reagindo rapidinho a isso, tem várias tabelas do core onde os dados são desnormalizados. Então eu tenho uma tabela e às vezes ele tem 40, 50 campos. Já na estrutura de plataforma, você tem a normalização para agrupar dados de contato, dados de eh de renda, de endereço, etc. Aí que acontece esse cenário mesmo de precisar readequar a querer fazer alguns joys adicionais.  
**Thiago Goncalves:** Aí  
**Eduardo Costa:** Realmente acho que seria preciso.  
**Aurelio Saraiva:** Eh, até  
**Thiago Goncalves:** Bom, é um ótimo cenário para reduzir custo, né? Fala pra galão rodar, vocês só vão refaz e roda só o que for extremamente necessário, né?  
   
 

### 00:28:29

   
**Thiago Goncalves:** Ninguém vai querer rodar aquilo que não.  
**Aurelio Saraiva:** Sim. Eh, eu ia comentar que a gente tem estrutura, por exemplo, que o cor, né, ele tá lá salvando, por exemplo, o e-mail e telefone da pessoa diretamente como uma coluna, tá beleza? Uma tabela, né? Só que quando eu vou para eu tenho múltiplos e-mails de múltiplos telefone, né? Eh, então a o consumo disso aí, uma query é é diferente, né? Não é só mudar uma tabela de um ponto para outro e consumir coluna, né? Né? Eu tenho que varrer, né? Talvez criar uma uma estrutura temporária, encontrar qual é o registro de contato que eu quero e aí então fazer uma um uma associação. Então, eh é um trabalho manual aí, né?  
**Thiago Goncalves:** É.  
**Ronaldo Dias:** p\*\*\*\*. E gente, só dividindo com vocês um ponto que acho que pode ser relevante aí também, tá? A gente conversou um pouco sobre isso no no início da iniciativa, eh, que é sobre o histórico, sobre os dados antigos, né? Acho que a gente tem personado em alta há bastante tempo, mas com certeza não é o mesmo tempo que a gente tem as bases do core sendo atualizadas, né?  
   
 

### 00:29:44

   
**Ronaldo Dias:** Então, eh, e a gente convencionou até pelo esforço, tempo, impacto que teria de não migrar dados, né? Então, a gente não vai alimentar, até porque acho que não seria nem possível, né? A gente talvez tenha dado que não tá numa estrutura nem que seria compatível com perso, tá? Então a teria um desafio ali, se a gente for olhar para uma foto muito antiga de dados, o auto, de 2016, 2017 facilmente, imagino eu, a gente não deve ter esses mesmos dados em person, deve ter um pouco mais recente que isso. Então, acho que esse é um ponto importante para deixar no radar de vocês também, tá?  
**Leandro Mendes Ferreira:** É uma modelagem bem feita na parte de analíticia isso. Daí a gente fazendo, por exemplo, um modelagem star esquema com dimensão de modificação lenta, a gente resolveria, não importa para quem tá apontando para aqueles para aquelas fatas e dimensões, a gente só migra quem tá apontando. O problema é fazer isso, porque isso não é um projeto que se faz em em em duas semanas e tal. É um quarter, dois quarter, três quarters, é um projeto muito estruturante, mas resolve esse problema aí de histórico, de todo. E aí quando houver novas migrações, não tem problema.  
   
 

### 00:31:04

   
**Leandro Mendes Ferreira:** Pode migrar o que tiver. Eu tenho essa tabela aqui que é a fonte da verdade de todas as outras queres analíticas. Aí eu posso ter 25.000 queres lugares nessas. Não posso mexer nunca mais nessa tabela, mas tudo para trás eu posso mexer, não importa, entendeu? ela fica realmente como uma interface. Aí a gente pode criar depois versionamentos. Isso. Só que que realmente é um trabalho muito estuturente, muito grande.  
**Aurelio Saraiva:** Tá. Eh, a gente, eu queria entender os próximos passos, gente, é que eh como é que a gente avança, né?  
**Thiago Goncalves:** Tá.  
**Aurelio Saraiva:** E assim, e eu acho que a gente tem uma uma outra estrutura, tá, que talvez seja um pouco mais simples da gente começar e validar algumas hipóteses, que é o a estrutura do serv, tá? A service tá sendo migrada agora, vai migrar agora é a estrutura de dados lá para para conclusive, né? Eh, tem a migração, tá? Não tem a independência com alto aqui, né? Mas o problema é o mesmo, tá?  
   
 

### 00:32:02

   
**Aurelio Saraiva:** A diferença é que lá eu tenho uma tabela só, tá? Ou seja, dá pra gente simplificar e validar alguns modelos, né, e testar alguma algumas hipóteses aí.  
**Thiago Goncalves:** Tá. Ô, ô, eu nem tava sabendo dessa do service V2. Ah, foi bom que você trouxe aqui.  
**Aurelio Saraiva:** Então como você Thaago tá aí o projeto lá de de lá lá de deão.  
**Thiago Goncalves:** Ah, qual que é, qual que é essa do service? Ah, user account.  
**Aurelio Saraiva:** É o nome da aplicação lá que tem os dados e esse tá é 1 milhão de nomenclatura que a gente tem para paraa mesma coisa.  
**Thiago Goncalves:** Ah, tá. Ah, tá bom. Não, não. Achei que era outra coisa. Como é que que Ah, tá.  
**Ronaldo Dias:** Eu vinculei com service área de service mesmo. Finops ou não é user.  
**Thiago Goncalves:** É, eu tava achando, eu tava achando car tava achando.  
**Aurelio Saraiva:** É a aplicação de service.  
**Thiago Goncalves:** Eh, não. Beleza.  
   
 

### 00:32:48

   
**Thiago Goncalves:** Eu acho que aqui como próximo passo seria o o ter um papo talvez um pouco mais aí, não sei ler, que que você acha, faria sentido. Tem um papo um pouco mais técnico, só para dar uma validada. Eh, já era, já tinha uns caminhos que você tava pensando, né, do do como solucionar, mas talvez possa dar uma profundada com com Ronaldo, com com o Edu, eh, pra gente começar a levantar esforço para entender como que seria esse processo de imigração. eh para ter uma ideia de impacto para começar a negociar com as áreas também, acho que começar a tentar colocar alguma coisa Q1, Q2, sabe?  
**Leandro Mendes Ferreira:** M. Só só lembrando que as primeiras conversas que eu tive com Aurélio sobre isso era para criar uma solução paliativa que não desse tanto impacto nesses quarters aqui, que é basicamente a solução que ele tomou, vocês tomaram ali  
**Thiago Goncalves:** pro plano que um Q2 que a gente tá fechando.  
**Leandro Mendes Ferreira:** do do lado desenvolvedor. São tabelas que continuam sendo preenchidas. Aí a gente só não sabia de que lado ia fazer. Se a gente ia fazer aqui em data vocês iam fazer aí pelo veito foram feitos aí.  
   
 

### 00:34:04

   
**Thiago Goncalves:** Okay.  
**Leandro Mendes Ferreira:** Mas isso era o que a gente estava conversando como solução paliativa temporária para não ter um impacto enorme nesse quarter no próximo quarto. Eh, todas as outras coisas a gente tem que voltar a conversar, sabe? E aí eu acho que uma lição de casa bem grande da gente aqui.  
**Thiago Goncalves:** É, então eu acho que eu acho que esse para mim já endereçou, engenharia conseguiu endereçar do lado dele, tá da mantend e acho que para mim é olhar, cara, tá beleza, não vai dar por risco de dados em consistência de informação, por complexidade em manter três, quatro sistemas rodando em paralelo, isso vai precisar ser descontinuado.  
**Leandro Mendes Ferreira:** Pera aí.  
**Thiago Goncalves:** Então, para mim, o próximo passo aqui já é pensar em como que a gente deveria fazer essas migrações, sabe?  
**Leandro Mendes Ferreira:** Aí ligar para ela vai com ela  
**Thiago Goncalves:** E o que que, tipo, a gente consegue casar também com a estratégia de domínios, com as coisas que a gente já vem discutindo o melhor cenário possível, mas eu acho que dá pra gente dar uma aprofundada nisso para começar a levantar esforço e pensar também como que seria o processo lá de analytics para reapontar e reconstruir no final das contas, né?  
   
 

### 00:35:15

   
**Thiago Goncalves:** Basicamente vai ser até reconstruir.  
**Leandro Mendes Ferreira:** É, seria bem interessante a gente ter o cronograma ou pelo menos a ideia de qual como serão os próximos passos de lá de engenharia pra gente ver o que a gente pode casar logo em seguida depois em paralelo, porque pelo visto vai ser um um projeto grande também lá de engenharia, né? E aí a gente consegue ver como que a gente vai casando junto. Eles migram lá, a gente migra aqui, migra lá, migra aqui para ficar o menor tempo possível com coisas rodando em alimentando duas bases em paralelo.  
**Thiago Goncalves:** entidade  
**Leandro Mendes Ferreira:** Aí vale a pena a gente ter, não sei se tem algum cronogramas, iniciativas, algum planejamento aí.  
**Ronaldo Dias:** É o do nosso lado Eh,  
**Aurelio Saraiva:** É, a gente deve levar o quarter ainda para fazer isso, tá?  
**Leandro Mendes Ferreira:** Yeah.  
**Aurelio Saraiva:** Ô, é, ele é assim, a gente tem um quarto para para fazer isso ainda, tá? Mas eu acho que a gente poderia começar a trabalhar em paralelo com algumas coisas, né? você criar as estruturas, né, a partir dos dados de Pel já tão já tem informação lá dentro de cor lá para vocês vincularem, por exemplo, qual que é a a versão e a pensa específica, tá?  
   
 

### 00:36:22

   
**Aurelio Saraiva:** Já tem esses dados, pode estar desatualizado, tá? Porque a gente precisa garantir o o trabalho do time tá garantindo que esteja todos os pontos sincronizados, certo? Mas assim, já dá para construir a estrutura aí que vocês estão imaginando e pegar algum relatório e apontar. Vai gerar inconsistência. Vai gerar inconsistência. Beleza. Validou, fez funcionar, fez a querer, reverte, né? Espera a gente finalizar o processo pra gente eh trocar a chave de vez ali, tá? Mas eu acho que dá pra gente trabalhar em paralelo aí em alguma, algumas ações desse tipo aí, tá? Tá, mudou.  
**Thiago Goncalves:** Pois no modo  
**Ronaldo Dias:** M.  
**Leandro Mendes Ferreira:** as modelagens como vão ficar essas novas bases já tem pra gente poder trabalhar em paralelo ou vocês vão construindo junto com as aplicações modelagem do banco de dados diagrama entidade de relacionamento essas coisas 290.  
**Aurelio Saraiva:** Qual modelagem é que é perto, né? Já tá no R shift, né?  
**Ronaldo Dias:** É, a gente já tá apontando para uma base que já existe, que é de personínculo de relacionamento, o que às vezes a gente tá adicionando aqui nas tabelas que já existe do core.  
   
 

### 00:37:25

   
**Thiago Goncalves:** Essa essa de person já acho que todas vão já vão existir, correto? Ou tem coisa que que vocês vão construir novas, você sabe  
**Ronaldo Dias:** Eh, às vezes é o ID de person. A gente tá fazendo algumas modificações desse tipo, só para poder amarrar as coisas, mas onde vai tá os onde vão estar os dados realmente é a base de person.  
**Leandro Mendes Ferreira:** Tem um depara uma piada.  
**Ronaldo Dias:** Eh, depara de dados XY.  
**Leandro Mendes Ferreira:** É, é X. Aí aqui tava em no cor vai ficar no e assim só.  
**Ronaldo Dias:** Não, não, não é, a gente tá documentando os pontos onde a gente vai mexer. Podemos já gerar isso com output também, tá?  
**Leandro Mendes Ferreira:** É porque is aí a gente sabe o que que a gente aí a gente consegue fazer um esquimeting aqui. Tudo bem?  
**Ronaldo Dias:** Isso dá pra gente gerar aqui isso.  
**Leandro Mendes Ferreira:** Da onde vai? Para onde? Aonde era? Como que vai o mapeamento, né? O maping da vida. Isso seria bom ter também.  
**Thiago Goncalves:** Beleza. Ah, como o próximo passo, então aqui a gente fica de dar essa aprofundada. junto com o Ronaldo.  
   
 

### 00:38:32

   
**Thiago Goncalves:** Aí, ô Adrian, acho que seria legal a gente ter, tipo, levantar junto com o Cl e com o Lê, eh, tipo, putz, o que que a gente precisa de informação aqui? Eh, por exemplo, para conseguir refinar a tesquec ali e colocar, né, tipo igual esse depara dos dados que comentou, o banco, o que que dá, porque aí, tipo, enquanto o pessoal de engenharia já vai documentando, eles já vão gerindo isso para facilitar o os processos depois. E aí a gente tenta fazer uma, escolhe um caso de uso, uma V0 para ver como que funcionaria o processo ali, eh, de ponto a ponta, tentar priorizar uma V z0. Quer dizer, vamos ver o que que a gente consegue, né? discutir prioridade. E aí eu acho que depois também levantar esforço, que aí é a segunda, mas acho que primeiro a gente precisa pensar em qual que seria essa solução e os caminhos pra gente levantar esforço geral de migração, tanto do lado de data products, que aí a gente envolve a minim, mas depois também quantidade de care e que vai precisar migrar e essas coisas e acionar stakeholder, né, quando começar a ter o aparência, mas acho que aí é mais pra gente construir um plano de migração analítica, né?  
   
 

### 00:39:56

   
**Thiago Goncalves:** Tipo, qual que vai ser o plano da migração analítica depois?  
**Leandro Mendes Ferreira:** Depois eu queria falar com você eh sobre uma estratégia de um facilitador com a para isso daí, só que assim seria muito experimental, tá? E isso que a gente tá discutindo aqui é basicamente o que eu tô discutindo no meu doutorado, que é o esquema de esquema mé automatizado. Só que cara, isso é uma tese acadêmica. A gente ia ter que fazer uns experimentos aqui para ver se automatiza. Ah, que bom. poderia ser um caminho para ter menos impacto em de gente e trabalho manual.  
**Thiago Goncalves:** Beleza, a gente troca uma ideia para ver o que que o que que funciona, mas com certeza vai ter que ter um plano de migração analítica, né?  
**Leandro Mendes Ferreira:** A gente conversa disso.  
**Thiago Goncalves:** Tipo, igual engenharia tá fazendo o plano de migração do lado da aplicação, vai precisar ser construído um plano de migração do lado analítico para começar ter os reapontamentos e afins. E a gente gerenciar igual ali Adrian, a gente gerenciou as migrações do do Kicksite. Afins, vamos ser um negócio grande aqui, mas acho que um sofrimento por dia.  
   
 

### 00:41:13

   
**Thiago Goncalves:** pensar no no que a gente já tem aí que dá pra gente começar a estruturar um pouquinho melhor para mim solução. Beleza? Aí acho que do lado do de engenharia, o Ronaldo, como ele é ele tá manager, tá liderando, né, Ronaldo? Tem bastante contexto.  
**Ronaldo Dias:** Isso.  
**Thiago Goncalves:** e o Aurélio e o Edu como distinguish principles.  
**Leandro Mendes Ferreira:** Aí como próximo passo a gente vai fazer sessões aqui. Ronaldo vai ver a questão dos depças.  
**Ronaldo Dias:** Eu já pego o deparo, eu já coloco como critério pra gente. pego já o que a gente já reapontou, já gera essa documentação e os próximos que a gente tá reapontando, eu já coloco como critério a gente gerar essa doc aí de foi de X para Y e a gente eventualmente vai ter algum tipo de tradução, né?  
**Leandro Mendes Ferreira:** Mas você começar se tiver regra, se puder mapear regra, tipo, esse X virou 2 Y, a gente quebrou assim ou esses 2 X viraram um Y, a gente agrupou.  
**Ronaldo Dias:** Às vezes um enum alguma coisa do acaba traduzindo, já coloca essa esse transit aí.  
**Leandro Mendes Ferreira:** seria se se não for um depara direto, seria legal mapear assim mesmo alto nível que seria a regrinha ali, que isso pode facilitar a gente tentar automatizar algumas coisas.  
   
 

### 00:42:26

   
**Ronaldo Dias:** Exato, né?  
**Thiago Goncalves:** vai fazer Beleza.  
**Leandro Mendes Ferreira:** carrega a solicitação para que se certo você  
**Ronaldo Dias:** Fechou.  
**Thiago Goncalves:** Aí, Adrian, você me ajuda a coordenar aí esses esses papos junto com Ronaldo, por gentileza, para começar o processo de discover aí de de levantamento?  
**Adriano Goncalves Da Silva:** Sim, perfeito.  
**Ronaldo Dias:** Nesse início acho que era legal uma recorrência até. É, vaiando melhor o jogo depois.  
**Leandro Mendes Ferreira:** que aoria pediu que nós façamos isso.  
**Ronaldo Dias:** Adriano que ficar um pouquinho. Precisava ver com você um ponto segment. Se tiver um minuto aí, eu agradeço. Não, o Adriano. Adriano, valeu. Opa, mano, eu mandei mensagem ali, mas você quer no impurre. Vou aproveitar para tirar aqui só para eu desencargo de consciência para ver se eu não tenho nenhum xabu para me preocupar mais.  
**Adriano Goncalves Da Silva:** Tá, obrigada.  
**Ronaldo Dias:** Mas que que acontece? Eh, chegou em mim um alerta do amplitude de que o evento de PQ de home tá zerado, tá?  
**Adriano Goncalves Da Silva:** Tá bom.  
**Ronaldo Dias:** E aí, qual que é a minha preocupação? Eu não sei se a gente, a gente não mexeu em nada em teoria, mas vai que, né?  
   
 

### 00:43:48

   
**Ronaldo Dias:** Algo quebrou. Eu só queria garantir que, sei lá, a gente só desligou o evento, por isso que não tá chegando no amplitude, mas a minha preocupação é se eu não tô mandando pro segment por alguma razão e eu tenho um problema de aplicação para eu correr atrás, que eu sei que marketing usa bastante essa essa marcação.  
**Adriano Goncalves Da Silva:** Tá.  
**Ronaldo Dias:** Por isso que eu tô um pouco mais aflito aqui em saber se tá certo ou não tá.  
**Adriano Goncalves Da Silva:** Boa.  
**Ronaldo Dias:** Como eu sei que tava rolando uma limpeza do amplitude, aí eu falei: "Putz, será que a gente limpou esse porque não tinha nenhuma quer pendurada? Eh, ou alguma coisa do tipo. O evento zerou na sexta-feira, dia 24. Eh, e de lá para cá não teve mais nenhum amplitude, você sabe de algo?  
**Adriano Goncalves Da Silva:** Muita coincidência, né? Muita coincidência, né?  
**Ronaldo Dias:** É.  
**Adriano Goncalves Da Silva:** Não, mas eh a eh eu sei que a Dani fez a limpeza em um evento e possivelmente é esse. E aí para mim poder validar, cara, vou precisar que você me mande o painel, link do painel para mim conseguir ver que evento que tá atrelado lá para ver se foi esse mesmo.  
   
 

### 00:44:40

   
**Adriano Goncalves Da Silva:** Mas eu tenho quase certeza que sim, porque pensando aqui, dia 24 foi dia que ela saiu de férias, o dia que ela me avisou assim: "Ah, eu eu acho que eu desliguei um evento, tá beleza". Então eu acho que tem tudo a ver. Mas aí outro ponto, eh, você precisa dele só para só para você validar que tá tudo OK ou você precisa que seja religado. Aí a gente precisa, tá bom?  
**Ronaldo Dias:** Não, não, eu nem preciso que seja religado, tá? que é até um ponto, a gente não usa efetivamente esse evento, tá, no amplitude, tá? Eu só uso ele para marketing. Então esse evento é só para marketing.  
**Adriano Goncalves Da Silva:** Tá.  
**Ronaldo Dias:** Eh, o ponto é como chegou o alerta e é um negócio que usa como sinal de marketing, gerou um certo rebuliço ali nos stakeholders. No sistema para mim parece tá tudo normal, eu testei experiência tudo normal no site, eu só precisava ter esse desencargo de não me emitir no evento, realmente tá chegando no segment e se se a gente simplesmente desligou o evento, aí é tranquilo, deve tá tudo certo no segment. Então não precisaria religar ele, é só confirmar que a gente desligou mesmo e não eu parei de emitir por alguma razão, tá?  
   
 

### 00:45:42

   
**Adriano Goncalves Da Silva:** Tá bom. Se você tiver o evento, o nome do nome do evento é até melhor para mim, mas se tiver só o painel também eu consigo eu consigo validade para você do alerta.  
**Ronaldo Dias:** Tá, eu não tenho o evento em si, mas eu tenho o link do alerta, tá? Acho que a partir dele deve dar para pegar.  
**Adriano Goncalves Da Silva:** Tá bom, tá boa.  
**Ronaldo Dias:** É, achei eu tenho evento assim, é lead\_ underline pré-qualified. Aí a BU é igual home, mas o link do alerta é esse aqui, tá?  
**Adriano Goncalves Da Silva:** Eu eu dou uma olhada. Deixa eu deixa ver se abrindo aqui eu já consigo criação de cá onde piorou que você falou 4 milhões é feito volume para cá TR é o é o lead pré-qualifier, né?  
**Ronaldo Dias:** Isso.  
**Adriano Goncalves Da Silva:** É, ele ele aparece para mim com bloqueado aqui. Sim. Deixa eu ver.  
**Ronaldo Dias:** Ah, então provavelmente foi isso. Provavelmente ela bloqueou na quinta.  
**Adriano Goncalves Da Silva:** Eh, eh, é isso mesmo, porque aqui no, deixa, deixa eu ver se eu consigo compartilhar com você para você ver.  
**Ronaldo Dias:** Eu acho que na quinta já começou a ter uma queda e na sexta zerou.  
**Adriano Goncalves Da Silva:** A gente tá gravando essa parte aqui da conversa também, mano. Deixa eu ver se eu  
   
 

### A transcrição foi encerrada após 00:47:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr