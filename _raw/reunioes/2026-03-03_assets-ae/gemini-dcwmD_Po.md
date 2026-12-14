# ð Observações  

 3 de mar. de 2026

## Assets \<\> AE

Convidados [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Assets \<\> AE](https://www.google.com/calendar/event?eid=NDBqMmxkMGRiNDlyZjh0aWtjMWdpazhzNTUgbHVjYXMuc291emEyQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.ngqe4tk5rk10) 

  

### Resumo

A reunião entre Rudolfo Borges Oliveira, Marcelo Rodrigues (Marcelinho), Aurelio Saraiva, Ronaldo Dias e Lucas Souza discutiu o roadmap da nova esteira de Auto Equity e o componente \`Assets\` V1, focando na identificação de campos de dados ausentes e na necessidade de testes de comportamento de unicidade da API, conforme sugerido por Rudolfo Borges Oliveira. Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) levantaram a importância de evoluir o \`Assets\` para integrar validações de políticas de negócio via \`Decision\`, além de registrar a origem da validação e o valor do veículo, como FIPE ou Molicar. Foi acordado que o mapeamento e a marcação da origem do valor seriam implementados no primeiro marco (M1), com Marcelo Rodrigues (Marcelinho) se comprometendo a listar os campos adicionais necessários.

### Detalhes

  - **Roadmap da Nova Esteira de Auto Equity e Componente Assets**: A reunião foi agendada para discutir o roadmap da nova esteira de Auto Equity e identificar potenciais melhorias ou alterações necessárias no componente \`Assets\`. O objetivo inicial é entender as limitações percebidas no componente atual (V1 de \`Assets\`) e definir o que precisa ser ajustado ou incluído no primeiro marco (milestone) de Auto Equity. Foi esclarecido que, se uma melhoria não for crítica e não couber no cronograma do primeiro marco, ela poderá ser avaliada para um momento posterior ([00:00:00](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.h54zpm7nffny)).
  - **Análise da Versão V1 do Componente Assets**: A discussão se concentrou no componente V1 de \`Assets\`, que já eliminou diversas limitações da V0, especialmente aquelas relacionadas à estrutura, validação e duplicidade de dados. Foi sugerido que a avaliação de melhorias começasse pelos dados que a esteira de Auto Equity necessita e que atualmente não existem ou não estão configurados no V1 de \`Assets\` ([00:01:19](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.attiug8ok98e)). O problema de duplicidade, anteriormente uma dor crítica, foi confirmado como resolvido na V1, que possui um controle de unicidade usando chaves múltiplas como placa antiga, placa Mercosul ou Renavan ([00:02:44](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.ubqc75m6fdok)).
  - **Necessidade de Teste de Comportamento de Unicidade na V1**: Foi identificada a necessidade de testar o comportamento da API em cenários de atualização das chaves de unicidade, como a inserção sequencial de Renavan, placa e placa Mercosul. Essa investigação é crucial para garantir que a V1 se comporte conforme o esperado, especialmente em fluxos onde a placa pode mudar no meio da esteira, exigindo a inserção de uma nova placa. Rudolfo Borges Oliveira sugeriu que este teste pode ser um primeiro ponto de investigação ([00:05:18](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.ck836tldxa8g)).
  - **Validação de Dados e Políticas de Negócio**: Marcelo Rodrigues (Marcelinho) levantou a preocupação com a confiabilidade e validação dos dados dentro do \`Assets\` ([00:06:26](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.vvxve0umcowk)). Aurelio Saraiva explicou que, atualmente, o Bio Operation consulta a Infocar e copia os dados do veículo para dentro do processo sem realizar validações de fato. Eles sugeriram que o \`Assets\` deveria evoluir para se tornar mais inteligente, integrando-se ao \`Decision\` para executar políticas como titularidade ou débitos veiculares, e então persistir os resultados dessa política no próprio \`Assets\` ([00:07:34](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.l09xuv5zpqbs)).
  - **Implementação de Marcação de Dados Validados e Relacionamentos**: Em linha com a discussão sobre políticas, Ronaldo Dias sugeriu que o \`Assets\` deveria ter uma marcação para indicar se um dado foi validado, similar ao que existe em \`Person\` para tipos de renda ([00:08:58](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.nedtyvvrr3l)). Aurelio Saraiva afirmou que, por meio da estrutura de \`relation\` dentro do \`Assets\`, seria possível associar a titularidade à \`person\` proprietária, amarrando informações relevantes ([00:10:10](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.jnhgsiagyhty)). Eles notaram que seria necessário um tempo de expiração para essa verificação (sugerindo a cada três meses) devido à possibilidade de mudança de propriedade ([00:11:05](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.ce940nxt882p)).
  - **Visão Consolidada do Cliente e Relacionamento de Dados**: A ausência de uma visão consolidada de todos os ativos de um cliente foi identificada como um ponto de evolução. Aurelio Saraiva confirmou que essa visão pode ser construída explorando a funcionalidade de \`relation\` existente, que permite associar o ativo a diversos pontos, como propostas, apólices de seguro ou a uma pessoa como proprietária ou condutora ([00:11:56](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.r38zqjejibxg)).
  - **Origem da Validação e Valor do Veículo**: A ausência de informações sobre a origem da validação dos dados foi levantada, onde a preocupação se focou em saber a fonte da informação ([00:13:10](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.aegl4ame1m5h)). Aurelio Saraiva destacou a importância de registrar a fonte de informações, como Infocar, FIPE ou Molicar, especialmente para o valor do veículo, pois diferentes fontes (como Molicar e FIPE) retornam valores distintos ([00:14:03](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.rlcqv3dkb4ae)). Foi confirmado que atualmente a API não possui um campo para registrar a origem do birô consultado ([00:15:55](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.x3eszmvkl76f)).
  - **Implementação da Origem do Valor no M1 e Backlog**: Foi acordado que o mapeamento e a marcação da origem do valor (FIPE ou Molicar) são importantes e simples de implementar, pois os dados já estão disponíveis no Bio Operation ([00:17:46](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.re7v0k5bu3u0)). Lucas Souza e Rudolfo Borges Oliveira concluíram que isso não requer uma investigação mais aprofundada (spike) e pode ser incluído como uma tarefa direta para o primeiro marco (M1), priorizando as alterações simples ([00:18:52](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.ertkei6b4fah)) ([00:28:02](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.1avrd4jgyar0)).
  - **Pendências de Dados, Eventos e Side Effects**: Rudolfo Borges Oliveira questionou Marcelo Rodrigues (Marcelinho) sobre a lista completa de campos de dados necessários para a esteira de Auto Equity, visto que a V1 é mais limitada que a V0 ([00:20:57](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.y9dj53uc6obo)). A discussão também abordou a replicação de dados para a área de Análise via eventos ([00:23:34](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.kp8awkfjqb2k)). Foi observado que \`Assets\` (assim como \`Person\` e \`Loan Application\`) emitem apenas eventos de \`updated\` e não de \`created\` ([00:24:32](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.legtcpfb0w5u)). Por fim, Aurelio Saraiva alertou que a migração para a V1 pode gerar efeitos colaterais (\`side effects\`) em outros sistemas (como na geração de contratos e na BSP), o que deve ser mapeado futuramente, fora do contexto da nova arquitetura de Auto Equity ([00:28:50](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.ju5br8rnr1nq)).
  - **Próximos Passos e Atribuições**: Rudolfo Borges Oliveira sugeriu a criação de uma \`spike\` (investigação) para avaliar os campos faltantes e iniciar a atuação. Marcelo Rodrigues (Marcelinho) se comprometeu a testar a questão da chave primária (para evitar geração de IDs separados) e a levantar os campos adicionais necessários para a V1 ([00:27:02](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.l3dygls3jm1r)). Foi reforçado que a marcação da origem do valor deve ser implementada ([00:28:02](https://docs.google.com/document/d/1OxWKoIfaGVSqwsL-2lLY_IKiiS1wR2mTVsQdcwmD_Po/edit?ouid=108913238464406425154#heading=h.1avrd4jgyar0)).

### Próximas etapas sugeridas

  - O grupo investigará e testará o comportamento da API do Assets V1 em cenários de chaves únicas (placa, Renavan, placa Mercosul) e suas atualizações ao longo da esteira.
  - Marcelo Rodrigues (Marcelinho) levantará os campos adicionais que a V1 de assets precisa para Auto equity em comparação com a V0.
  - O grupo mapeará e implementará a funcionalidade para salvar a origem do valor do veículo (FIP, Molicar, etc.) no Assets V1.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1BammiiZBNk2k4q3TDgyDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 3 de mar. de 2026

## Assets \<\> AE - Transcrição

### 00:00:00

   
**Lucas Souza:** Eh, seguinte,  
**Ronaldo Dias:** O André chegou.  
**Lucas Souza:** gente,  
**Andre Da Silva Cardoso:** A de demorou,  
**Lucas Souza:** na sexta-feira a gente tranquilo,  
**Andre Da Silva Cardoso:** demorou muito.  
**Lucas Souza:** na sexta-feira a gente trocou uma ideia e para falar sobre o roadmap de do no da nova esteira de alto e pontuamos que potencialmente tem alguma melhoria, alguma alteração que precisa acontecer no componente de assets. E aí marcamos esse esse super encontro aqui pra gente entender primeiro o que que a gente enxerga de de limitação no componente atual que ele o que que ele tem hoje que não tá atendendo, o que tá faltando e o que a gente enxerga que precisa ser existir ali. Acredito que ess milestone, né? ou ou já é no primeiro milestone de alto.  
**Tatiana Nogueira:** É, já sei, é meu primeiro  
**Lucas Souza:** Então, falando de primeiro mileston aqui,  
**Tatiana Nogueira:** Só só uma correção.  
**Lucas Souza:** entender o que que a gente enxerga como necessidade de melhoria  
**Tatiana Nogueira:** Eu acho que assim tem que tinha uma questão de avaliar ali se tinha alguma coisa crítica para ser feita logo nesse primeiro, mas acho que se for alguma melhoria e tal, a gente pode avaliar de não ser no primeiro, caso não dê para encaixar na data, né? M.  
**Lucas Souza:** Uhum.  
   
 

### 00:01:19

   
**Lucas Souza:** Boa. E assim a gente tá assumindo assumindo não, o é importante a gente tá falando do componente V1, né? Não é V0 mais já atuando no V1, que é o que já limpou um bocado de limitação que existia relacionado a, deixa eu ver as minhas anotações aqui. Eh, dados principalmente, né? estrutura, validação de dados, origem da validação, duplicidade e etc. São são coisas que aconteciam na V0, que não acontecem mais na V1. E aí queria abrir para vocês agora pra gente começar a entender um pouquinho do que que a gente tá enxergando de necessidade de atuação de de melhorias, de ajustes ou correções críticas para V1 do Assets. Ah.  
**Rudolfo Borges Oliveira:** Só só colocando um ponto, Lucas. Talvez importante começar pelo pelos dados, né? O que que auto precisa que nós temos hoje em assex e o que vai o que daria para encaixar, né? Né? tiver algum alguma possibilidade ali de conferação do componente,  
**Marcelo Rodrigues (Marcelinho):** Bom, é que é falando de de auto, né? Eu acho que aquela página lá que o Edu trouxe já é bem completa, né? Até que compartilhou, né, Lucas?  
   
 

### 00:02:44

   
**Marcelo Rodrigues (Marcelinho):** Eh, o ponto principal que eu vejo, né, de dor é a questão da mais da parte de repetição, eh, porque a gente não tem uma chave primária hoje, eh, na verdade, eh, isso no geral, assim, o que tá mais pegando agora é top, por exemplo, para alto, eh, por causa desse problema. Mas o acho que o principal é a gente não tem uma chave primária forte que nem a gente tem em person. Em person a gente consegue ter uma unicidade por causa do CPF, mas isso lá dentro causa um problema de validação. Então, por exemplo, eu não consigo validar na hora que uma repetição, na hora que eu vou fazer um onboarding lá na servicing, eh, tem uma validação se é o mesmo identificador de asset da operação anterior. Isso é um ponto crítico. Acho que essa é a principal dor assim que eu vejo, tá? Yeah.  
**Rudolfo Borges Oliveira:** Mas acho que esse é um ponto da V0, né? Acho que a V1, a gente já resolve esse problema. Que acho que a proposta agora é seguir usando a V1 de assets e tentar ali identificar a possibilidades de de evolução do componente, né, principalmente a parte de dados, né, que é que tem ali que o que autoprecisa que não existe hoje ali na V1 de ASEX, mas acho que essa questão de duplicidade foi resolvida ali com a implementação da V1.  
   
 

### 00:04:01

   
**Aurelio Saraiva:** É, é isso mesmo, tá? Eh, a V1 já tem controle de unicidade ali, tá? Ele tem uma, não é uma chave composta, tá?  
**Lucas Souza:** Ja.  
**Aurelio Saraiva:** Mas ele é uma sistema de unicidade, onde eu posso ter três valores de diferentes de unicidade. A placa do carro patrão antigo, placa do do eh do Mercosul ou o Renavan. Ou eu posso ter os três ao mesmo tempo ali, tá? tem uma tem uma relação ali que eu vou inserindo chaves dentro do mesmo mesmo asset em si,  
**Ronaldo Dias:** Você  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** responderu o que eu ia perguntar, porque ouvido a gente falar desse ponto, mas eu não sabia se tava já implementado na V1. Então, AV1 já tem esse comportamento de olhar para essas três opções de chave ali.  
**Aurelio Saraiva:** Isso, isso tem esse controle aí, tá? eh tá sendo usado lá na no produto de adjacente de eh débitos veiculares, tá? No aplicativo, onde a pessoa vai lá, cadastra o veículo e ela consegue pagar e acompanhar os débitos dela pelo aplicativo da Credit, né? Eh, e lá aceita já placa do Mercosul e placa do e placa antiga, tá?  
   
 

### 00:05:18

   
**Aurelio Saraiva:** Eh, o que talvez a gente precisa explorar, mas aí é fazer um teste, tá? Eh, que eu não, assim, Edu falou que suporta as três lá, né? Mas a gente, a verdade que a gente nunca provou algumas algumas coisas ali, tá? Que é, cara, eu vou cadastrar o Renavan, né? E depois eu vou cadastrar a placa do carro, depois eu vouar cadastrar a placa do Mercos Sul, como é que é o comportamento da IPI nesse tipo de coisas aqui, tá? Porque isso pode acontecer na estrutura de autoec, que é pessoa começou com a placa normal, né, do carro e de repente no meio da esteira, não na V1 agora da não na V1, né, da da esteira de de Autoe, mas provavelmente em algum momento ele possa ele pode mudar a placa paraa placa do Mercos, né? E aí é eh não é que eu tô mudando a placa, eu tô inserindo uma placa no né?  
**Lucas Souza:** M.  
**Aurelio Saraiva:** Então eu acho que tem que testar só esses comportamentos aí, né, dessas chaves únicas, ver se ela faz o que a gente tá esperando que ela deveria fazer.  
**Rudolfo Borges Oliveira:** Acho que esse já poderia ser um um primeiro ponto ali, né, a gente investigar.  
   
 

### 00:06:26

   
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Rudolfo Borges Oliveira:** Acho que existe aquele o processo do do by operation, né? Então eu eu não cheguei a olhar, na verdade. Eu imagino ali que passando uma placa ele conseguiria bater no biro e lincar ali o Renavan com essa placa, né? Imagino que seja esse o comportamento, mas um bom ponto pra gente começar a investigar.  
**Marcelo Rodrigues (Marcelinho):** É, o meu ponto de preocupação lá quando a gente teve a conversa era justamente esse. Eu não tinha essa visão mesmo, tal, desatualizado com esse ponto. Acho que a V1 já t essa duplicidade. Realmente a gente não precisa de um componente a mais, né? Acho que ele já tá consolidado. Eu vi que tem alguns pontos também que levantou aqui da mais da parte assim de eh dos dos dados ali de eh confiabilidade de dados, né? Eh, esses dados tão validados ou não? eh se tem eh essa visão ali do é de é da da assertividade mesmo, né, do da confiança dos dados, né?  
**Aurelio Saraiva:** Tá? Eh, o Bio Operation ele recebe o a placa do carro, tá, em si.  
   
 

### 00:07:34

   
**Aurelio Saraiva:** E se eu não tiver enganado, a gente bate na na Infocar, tá, Marcelinho? baixa nem focar e traz todos os dados do veículo e copia para dentro de eu, se eu não me engano, também a gente não faz nenhuma validação de fato eh se os dados são verdadeiros ou não. A gente confia no que tá vindo de enfocar e copia lá para dentro do processo, tá? Eh, em algum momento a gente teria que fazer validação, execução de políticas, né? eh, titularidade, de outras de débit veiculares, tá? E esses são alguns pontos interessantes que eu acho que essas políticas a gente deveria executar elas a partir da deets, tá? E não executar ela de eh por amite isoladas, né? Passando por, né? Eh, se eu passo isso vias, eu consigo pegar o resultado da política, né, e começar a marcar aquele como verificado, né? Se eu executar uma validação de titularidade, né, de um veículo, né, eu não tô pegando, executando uma política isolada, copiando os dados, né, passando pra política e pedindo, ó, valida. Não, eu pego assets, né?  
   
 

### 00:08:58

   
**Aurelio Saraiva:** Chamo, posso chamar um end point específico? Olha só, preciso que valide a titularidade. E beleza. Aí ele vai lá, o Aster, ele se conecta com Decision, né? Executa a política, passa os dados, tem que passar, valida, devolve e ele persiste dentro do ACT, por exemplo, que aquele proprietário do da pessoa é ela mesmo e outras informações da política. Eh, eh, eu acho que isso é um ponto que é legal que a gente possa evoluir aí para em si, tá? Eh, deixar Ácidos um pouco mais inteligente e não só um grande eh, banco de dados, né, sem regra, tá? E aí,  
**Andre Da Silva Cardoso:** estrutura  
**Aurelio Saraiva:** sim, aí essas políticas que você citou, Marcelinho, a gente consegue reaproveitar em outros produtos, tá?  
**Ronaldo Dias:** Então, então teria desde a questão da das políticas checando, mas talvez acho que uma marcação no dado que acho que hoje não tem asset, né? Se aquele dado foi validado ou não. Por exemplo, em persona, a gente tem vários tipos de renda. Tem a renda que o cliente informou, a renda que foi validada. Acho que em asset a gente deveria ter algum pouco mais equivalente ali, né, para dizer que alguma aquela informação foi verificada, digamos assim, né?  
   
 

### 00:10:10

   
**Aurelio Saraiva:** Sim, sim. A gente pode verificar, né? E aí a gente tem o relation dentro do de asset também, né? Ou seja, se eu tô verificando a titularidade, né? Consulta a titularidade da pessoa, beleza? Consulta titularidade, a gente já associa automaticamente qual que é a persalf da pessoa, né? Então dentro de atas, eu já sei quem que é o proprietário. Então assim, aí eu meio que começo a amarrar algumas coisas aí, né? Eh, em si, né? Então, se eu sei que se eu sei que aquele veículo mudou de uma de uma proposta A para proposta B, porque a proposta anterior foi cancelada, né? Eh, mesmo que a pessoa que não que tá solicitando empréstimo para aquele não for o dono, eu vou saber pelo asset quem que é o dono. Já eu poderia poderia mudar o fluxo, né? Porque eu já sei quem que é o proprietário, né?  
**Andre Da Silva Cardoso:** Sim.  
**Aurelio Saraiva:** Claro,  
**Andre Da Silva Cardoso:** E se a pessoa já tivesse  
**Aurelio Saraiva:** tem um tempo de tem um tempo de de inspiração ali, né?  
   
 

### 00:11:05

   
**Aurelio Saraiva:** Talvez a gente tenha que executar a cada, sei lá, três meses é o prazo que a gente aceita, porque o dono pode mudar, né?  
**Andre Da Silva Cardoso:** Entendi.  
**Marcelo Rodrigues (Marcelinho):** Eu vou  
**Ronaldo Dias:** Tinha algumador que a gente tava mapando naquele outro papo.  
**Marcelo Rodrigues (Marcelinho):** compartilhar  
**Ronaldo Dias:** Eu não lembro mais os as dores que a gente tinha levantado em relação a asset ali. Você está na sua doc aí,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Ronaldo Dias:** Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** É, tá na doc aqui que o Edu levantou que achei que tá bem completa,  
**Aurelio Saraiva:** О.  
**Marcelo Rodrigues (Marcelinho):** né? Eu acho que aqui a gente já até tava discutindo em cima disso daqui, né? Então esse ponto da primeira da chave primária, acho que tá resolvido, né? Acho que V1 foi resolvido. A gente só precisa testar mais essa questão aí da atualização, né? Conforme vai evoluindo na esteira. Eh, esse aqui é o que a gente acabou de falar, né, da validação dos dados. Acho que é um ponto de evolução, né?  
   
 

### 00:11:56

   
**Marcelo Rodrigues (Marcelinho):** Acho que é um um ponto de evolução pra gente estudar, né? E o de cima aqui é visão incompleta do cliente. Então, hoje a gente não tem uma visão consolidada aí de todos os ativos de um determinado cliente. Isso aqui acho que é até mais simples, né? seria uma criação de uma funcionalidade lá que eh de repente eh tá associado ali ao CPF, por exemplo, a busca por  
**Aurelio Saraiva:** É,  
**Lucas Souza:** Essa verm,  
**Aurelio Saraiva:** tem dentro tem o  
**Marcelo Rodrigues (Marcelinho):** CPF.  
**Andre Da Silva Cardoso:** M.  
**Lucas Souza:** eu acho que é o que o Guar comentou,  
**Aurelio Saraiva:** relation.  
**Lucas Souza:** né?  
**Aurelio Saraiva:** Isso, isso é eu que complementar Lucas aí é tem um tem uma uma  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** parte de relation ali que a gente pode fazer associação de diverso diversos pontos, tá? Eu posso associar aquele a uma proposta eh de auto equity, eu posso associar a uma pólice de seguro, eu posso associar ele a uma cotação de seguro, né? Eu posso dizer na no se a pessoa é proprietária ou se a pessoa apenas é tipo condutor do veículo, né? Então tem a parte de relation que a gente pode explorar bastante para criar esse relacionamento aí da da visão, tá?  
   
 

### 00:13:10

   
**Aurelio Saraiva:** Eh, tem todos os tipos lá, não, não tem. Aí a gente teria que ver o se tem que criar novos types lá de de relacionamento, tá? Mas já existe essa estrutura assim, assim como tem nocument, Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** document relacionamento,  
**Marcelo Rodrigues (Marcelinho):** não.  
**Aurelio Saraiva:** né? Então a ideia que também tem  
**Marcelo Rodrigues (Marcelinho):** Ótimo.  
**Aurelio Saraiva:** M.  
**Marcelo Rodrigues (Marcelinho):** Boa. Fechado. Eh, aqui é ausência de informação sobre a origem da validação. Eh, é mais essa questão tracking de origem, sabe? Que nem a gente tem lá. é que aqui a gente não tem exatamente, acho que na na L application assim, a gente tem asset lá da plataforma hoje de autoecity que faz esse track. Ah, essa informação aqui, esse campo veio do crivo. Mas aqui eu acho que também se for nessa linha que você comentou, né, Aurélio, acho que a gente não teria muito problema porque ficaria centralizado na na política,  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** né?  
   
 

### 00:14:03

   
**Marcelo Rodrigues (Marcelinho):** Se a gente for por esse caminho da do ACET ter a política dentro dele e ele rodar,  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** a gente tem uma fonte mais unificada. Acho que aqui já não teria tanto esse problema, né? Da onde vem essa origem de  
**Aurelio Saraiva:** É, talvez a origem de validação,  
**Marcelo Rodrigues (Marcelinho):** validação?  
**Aurelio Saraiva:** porque vai estar lá em eh vai executar uma política, né? E eu vou retornar o ID, eu posso salvar o ID dessa decisão. Se eu quiser saber depois a os detalhes, né? Posso ir, poderia consultar a política para saber tudo que executou, né? Mas eu acho que talvez eh aquele BU operation ele retorna de uma fonte, tá? Eu acho que talvez tem um campo ali dentro que informe que é qual que foi a fonte da informação que foi a enfocar, por exemplo, né? Baseada na FIP ou baseada na Molicar, por exemplo, né? Eh, eu acho que são coisas importantes porque muda de pode mudar de um produto para outro, né?  
**Marcelo Rodrigues (Marcelinho):** E  
**Aurelio Saraiva:** Principalmente porque vai vir o valor do veículo.  
   
 

### 00:14:57

   
**Aurelio Saraiva:** E o valor do veículo é importante saber qual que é a fonte que me deu aquela a aquele valor,  
**Marcelo Rodrigues (Marcelinho):** esse  
**Aurelio Saraiva:** né? Porque a Molicar me dá um valor, a FIP me dá outra.  
**Andre Da Silva Cardoso:** M.  
**Marcelo Rodrigues (Marcelinho):** qual que é a funcionalidade? Acho que perdendo aqui. A gente pode ter esse ponto aqui seria no relation, né? Se a gente for falar, ah, o ID das decisões, tal, seria no  
**Aurelio Saraiva:** Não, o adir decisões a gente não sei,  
**Marcelo Rodrigues (Marcelinho):** relations.  
**Aurelio Saraiva:** eh, não sei se ficaria, eu acho que o teria que pensar se ficaria tudo ali ou se a gente queria uma estrutura só para as decisões, tá? Eh, mas ah, que que eu tava falando eh a origem,  
**Rudolfo Borges Oliveira:** A origem do o birô o birô consultado.  
**Aurelio Saraiva:** a origem do birô, né, a gente pode marcar dentro da onde é que veio aquela informação,  
**Marcelo Rodrigues (Marcelinho):** a  
**Aurelio Saraiva:** né? E aí é o, como eu tinha comentado, principalmente o valor. O valor é importante saber a origem, que o valor da molai é um, valor da FIP é outro.  
   
 

### 00:15:55

   
**Marcelo Rodrigues (Marcelinho):** mas aqui onde que é? E a gente tem um campo ali dentro. Esse daqui eu não eu não lembro dessa configuração.  
**Aurelio Saraiva:** Eh, não tem, a gente poderia ter aí que tá.  
**Marcelo Rodrigues (Marcelinho):** Ah, tá, entendi.  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** Não tem.  
**Marcelo Rodrigues (Marcelinho):** Criar uma marcação  
**Aurelio Saraiva:** Até, eu até Isso eu até verifiquei aqui na IPI aqui.  
**Ronaldo Dias:** eu  
**Aurelio Saraiva:** Eu verifiquei. Não, não tem essa afirmação, tá?  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Aurelio Saraiva:** Poderia ter.  
**Ronaldo Dias:** no caso do valor, ele ele a gente tá pensando muito em alto, né? Mas ele pode ter diferentes origens também se a gente pensar em outros produtos, né? Então o home vai ter o valor que o cliente informou, o valor que a gente pegou em vistoria, não tem uma FIP, né?  
**Marcelo Rodrigues (Marcelinho):** É verdade.  
**Ronaldo Dias:** Não tem um birô tão claro para pegar valor de de outros tipos de asset que nem a gente tem para veículo, né? Então é importante isso aí.  
**Aurelio Saraiva:** Isso como é como auto e home dentro de dentro do são esquimas diferentes, tá?  
   
 

### 00:16:38

   
**Aurelio Saraiva:** Eh, a gente não precisa muito se se preocupar com home, qual que seria o impacto em home nesse cenário, tá? Porque como eu sou em esquema diferente, eu posso criar tipos e dados completamente diferentes, tá? Ele na verdade eles apenas compartilham o mesmo serviço, mas poderia ser dois serviços diferentes. Poderia ser assets veículo, poderia ser assets home, por exemplo. E teoricamente não compartilh entre si,  
**Ronaldo Dias:** Ага.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** tá? Não sei o ID de  
**Ronaldo Dias:** Nossa\!  
**Marcelo Rodrigues (Marcelinho):** Ótimo. O último ponto foi integração completa, né? O componente ainda não integra as informações de todos os produtos da Creditas. Aqui acho que é mais a adoção, né? No caso de seguros que possui estrutura de dados independente. Aqui acho que é mais no ponto relacionado à adoção aqui. Acho que não entra muito mais na questão de estrutura.  
**Aurelio Saraiva:** Isso. Seguro já vai usar vai usar V1 já tá para na nova arquitetura deles, tá?  
**Marcelo Rodrigues (Marcelinho):** Ah,  
   
 

### 00:17:46

   
**Rudolfo Borges Oliveira:** Essa proposta de ter a origem já entraria agora na no M1? Seria ideia entrar no levaria para MT uma listão dessa.  
**Marcelo Rodrigues (Marcelinho):** assim,  
**Andre Da Silva Cardoso:** S  
**Marcelo Rodrigues (Marcelinho):** pensando no pensando, acho que na V1 talvez não, né? Porque assim, todas as nossas fontes vão ser eh bom vai ser crio ou cliente, né? Não, a gente não vai ter atuação de formalização, na verdade, né? Vai ser tudo automático. A nossa, o nosso processo inicial que a gente vai colocar na na nossa V1 ali do de Auto equity, ela não vai ter intervenção de de nenhum consultor na esteira. Então acho que essa informação não é tão necessária,  
**Andre Da Silva Cardoso:** อ  
**Marcelo Rodrigues (Marcelinho):** porque ah, se eu precisar saber da onde é a origem, a gente consegue ainda ter uma noção, né, da alteração ali pelo fluxo da esteira. Eu acho que  
**Aurelio Saraiva:** É, mas talvez a gente faça faça sentido a gente salvar o pelo menos a origem do valor, tá? Eu acho, porque assim a gente retorna ali,  
**Rudolfo Borges Oliveira:** Tak.  
**Aurelio Saraiva:** o valor que a gente pegou foi baseado na FIPA, baseado na Molicar, tá?  
   
 

### 00:18:52

   
**Aurelio Saraiva:** Eh, assim, se a gente tá batendo by operation, ele tá devolvendo as informações já, então ele já só não tá salvando, então deveria ser só uma marcação de um campo para pro mapeamento ali,  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** tá? Então, seria um kick queen,  
**Rudolfo Borges Oliveira:** É simples.  
**Aurelio Saraiva:** tá? na minha visão parecia  
**Ronaldo Dias:** Acho que se a gente conseguir focar no que são menores, acho que é é o ideal, porque querendo ou não,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Ronaldo Dias:** user asset já tá com bastante coisa de de backlog para R1, né? Então, acho que a gente vai ter que escolher com com parcimone aqui as batalhas.  
**Marcelo Rodrigues (Marcelinho):** Exato. É por isso que eu pensei nisso.  
**Aurelio Saraiva:** Sì.  
**Marcelo Rodrigues (Marcelinho):** Mas realmente se se é algo simples, né, que nem já tem na mão, acho que vale armazenar sim, porque hoje que acontece, olhando a esteira, né, como tá hoje lá de auto equity,  
**Rudolfo Borges Oliveira:** Ja.  
**Marcelo Rodrigues (Marcelinho):** o time de formalização tem esse tracking, ele só que ele não tem a granalidade perfeita, ele só fala assim: "É da veio do crio, mas é campo a campo. Esse campo foi alterado pelo crio,  
   
 

### 00:19:43

   
**Marcelo Rodrigues (Marcelinho):** esse aqui pelo consultor, mas ele só acho que a necessidade que eles têm lá hoje é mais essa para saber se foi do crio ou do consultor, mas não interessa exatamente a fonte, né, para eles elaborarem lá, pelo que eu entendi. Mas agora até na verdade é porque também a gente só usava uma, né? Agora que tá entrando outra, né? Então talvez isso surja na esteira depois. Eh, bom, acho que o mais crítico é essa questão aqui, né? A gente vê se essa parte da da chave primária aqui, eu não sei se a gente vai ter algum problema nisso agora, mas essa parte da alteração aqui, eu acho que é interessante a gente testar, viu? Porque se a gente gerar IDs separados, a gente pode ter problema depois com top, né? A gente fica gerando um monte de assete aí de diferente.  
**Ronaldo Dias:** E e parece ser um teste rápido de fazer também, né? Eh, não sei se você já tem deve ter as collections ali do Postman já fácil para fazer uma chamada, um post no um post, um test, sei lá, no no asset, não deveria ser um teste fícil da gente fazer.  
   
 

### 00:20:57

   
**Marcelo Rodrigues (Marcelinho):** Uhum. É, não, acho que é simples.  
**Andre Da Silva Cardoso:** embora  
**Marcelo Rodrigues (Marcelinho):** Tem que explorar mais esses cenários aí.  
**Rudolfo Borges Oliveira:** Acho que ficou simples ali.  
**Andre Da Silva Cardoso:** resolver  
**Rudolfo Borges Oliveira:** Acho que basicamente fazer esse essa validação. algum tipo de oportunidade de evolução, aí teria que puxar alguma coisa, mas tá bem simples do contexto de ass. E a parte de dados,  
**Marcelo Rodrigues (Marcelinho):** Certo.  
**Rudolfo Borges Oliveira:** a gente tem, Marcelino, em algum lugar os dados que são importantes ali paraa alto pra gente validar se de fato temos tudo ali  
**Marcelo Rodrigues (Marcelinho):** A gente fez,  
**Rudolfo Borges Oliveira:** na na base?  
**Marcelo Rodrigues (Marcelinho):** tá fazendo levantamento agora ali de todos os campos que precisam, né? A gente deu uma ênfase maior para LAN Application, mas a gente tá vendo de forma geral, né? Quais campos que precisa para esteira como um todo. Mas é uma coisa que já funcionava antes, assim, né? Tá? Então, a autó acho que já tinha eh esses dados, a gente já tinha a ideia de já tinha um mecanismo de sincronização para lá, né?  
   
 

### 00:21:51

   
**Marcelo Rodrigues (Marcelinho):** Então, a grande parte dos campos já existiam,  
**Rudolfo Borges Oliveira:** Sim.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Rudolfo Borges Oliveira:** É, mas eu tem um ponto que eu acho que a V1 é um pouco mais limitada ali, né?  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Rudolfo Borges Oliveira:** Comparado com a versão zero.  
**Marcelo Rodrigues (Marcelinho):** teve uma tem menos campos. Ah,  
**Rudolfo Borges Oliveira:** Isso, exatamente. Então,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Rudolfo Borges Oliveira:** a gente dá uma olhada e validar de fato se tem tudo lá. Se precisar alterar alguma  
**Marcelo Rodrigues (Marcelinho):** Boa. Obrigado. Vou vou levantar esse ponto  
**Rudolfo Borges Oliveira:** coisa.  
**Ronaldo Dias:** Isso é bom saber porque eu achei que era que nem a de person elas elas são semelhantes,  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Ronaldo Dias:** né? Ah, uma versão com a outra.  
**Rudolfo Borges Oliveira:** É, eu acho que o por conta da consulta do Birô, né, meio que talvez tenha limitado um pouco ali os dados, né, não sei, mas imagino que tenha sido isso.  
**Marcelo Rodrigues (Marcelinho):** A Lum application, como que ela funciona hoje? Ela consegue lidar com A7V0 e V1.  
   
 

### 00:22:31

   
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** É que é o ID, né? Ela só salva o ID. Então é irrelevante.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** O ID é o mesmo.  
**Marcelo Rodrigues (Marcelinho):** entendi. Ela não gerencia, né?  
**Aurelio Saraiva:** É. E aí ela tem o ID e tem a versão do assets, né?  
**Marcelo Rodrigues (Marcelinho):** Entendi. E aí o produto que lida com essa questão, né, de consultar  
**Ronaldo Dias:** E o asset V1 tem a mesma mecânica de personal, né? Se eu escrevo no V1, ele replica pro V0 ou não? Porque Person, né? Você escreve na versão na versão mais nova,  
**Rudolfo Borges Oliveira:** M.  
**Ronaldo Dias:** ele replica para mais antiga.  
**Aurelio Saraiva:** Isso não, mas AS não tem esse esse recurso, tá? Não tem porque porque a gente não existe chave única,  
**Ronaldo Dias:** Á.  
**Aurelio Saraiva:** né,  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** entre V1 entre V1 e Von tem porque eu sempre tenho um PID pro mesmo CPF, então eu consigo relacionar.  
**Ronaldo Dias:** Sì.  
**Aurelio Saraiva:** Aqui eu posso ter um ID em assentar 20 AD diferente na V1, na V0,  
   
 

### 00:23:34

   
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** né?  
**Rudolfo Borges Oliveira:** Acho que esse era um outro ponto que a gente tava conversando. A migração para V1 poderia impactar em serviços ali de bord, sei lá, que estariam consumindo, sei lá, dashboard backs que estaria sendo usado pelo pessoal de de alto, que talvez a gente não tenha condição de de atacar agora, mas seria interessante mapear, né, para ir atacando esses pontos.  
**Marcelo Rodrigues (Marcelinho):** Eh, como que fica a parte de replicação para analys. Vocês têm integração já com eles estruturada, alguma coisa  
**Rudolfo Borges Oliveira:** Eu não tenho certeza,  
**Marcelo Rodrigues (Marcelinho):** assim?  
**Rudolfo Borges Oliveira:** mas tenho que dar uma olhada para para te responder.  
**Aurelio Saraiva:** É, eu acho que eles usam via evento,  
**Marcelo Rodrigues (Marcelinho):** Vi evento.  
**Aurelio Saraiva:** tá, Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** Não certo.  
**Ronaldo Dias:** Tem que ver na se  
**Aurelio Saraiva:** Isso tá conectado via evento, via casca,  
**Marcelo Rodrigues (Marcelinho):** Entendi. É, esse acho que é o ponto ideal mesmo, né? evento por lá,  
**Aurelio Saraiva:** tá?  
**Lucas Souza:** M.  
**Marcelo Rodrigues (Marcelinho):** porque a gente tava numa discussão dessa, né, de como explorar, porque eles preferem sempre replicação de base.  
   
 

### 00:24:32

   
**Marcelo Rodrigues (Marcelinho):** Isso é péssimo, né?  
**Lucas Souza:** Ô Marcelinho, acho que se tu entrar na página na página filho ali na esquerda,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Lucas Souza:** ele tem um pouquinho do dos detalhes dos  
**Marcelo Rodrigues (Marcelinho):** Ah, ótimo.  
**Lucas Souza:** eventos.  
**Marcelo Rodrigues (Marcelinho):** Mas aí o pessoal, talvez ele monta essa visão lá, né, do lado deles, né?  
**Lucas Souza:** Imagino que sim.  
**Marcelo Rodrigues (Marcelinho):** É, vou vou validar esse ponto lá. Como é que o pessoal é?  
**Aurelio Saraiva:** Ó, tem até os itens pendentes ali que o já deixou pronto já.  
**Ronaldo Dias:** Ó, se for por evento, só tem asset updated,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Ronaldo Dias:** gente. Não tem o o created. Não sei se ele manda updated quando ele é created também,  
**Marcelo Rodrigues (Marcelinho):** Essa é uma boa questão,  
**Ronaldo Dias:** mas daí  
**Marcelo Rodrigues (Marcelinho):** né? Porque inclusive o a Lowan Application tá igualzinha pelo que a gente viu. Ele manda só tem update.  
**Aurelio Saraiva:** O person também tá, só tem update,  
**Ronaldo Dias:** Ah, então então deve ser o  
**Aurelio Saraiva:** não tem,  
**Marcelo Rodrigues (Marcelinho):** É  
**Aurelio Saraiva:** não tem o evento de created, né?  
   
 

### 00:25:30

   
**Ronaldo Dias:** mesmo.  
**Aurelio Saraiva:** Eh, a gente entende que create ele quando a gente recebe o de update e ele tá na  
**Marcelo Rodrigues (Marcelinho):** versão web. Então eu fiquei em dúvida até isso daí.  
**Aurelio Saraiva:** versão  
**Ronaldo Dias:** Вот.  
**Marcelo Rodrigues (Marcelinho):** Será que é uma coisa válida mesmo a gente manter ou valeria a gente ter um evento mesmo created?  
**Aurelio Saraiva:** e não sei da onde é que surg esse esse padrão, não lembro, mas a gente só for replicando e tá tudo bem até.  
**Ronaldo Dias:** Mas facilita o consumo de dados por D,  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Ronaldo Dias:** né? Senão eles iam ter que olhar duas tabelas, né? Ter que olhar para dois eventos diferentes, né? Para pegar a visão do todo.  
**Aurelio Saraiva:** Ah,  
**Ronaldo Dias:** Então,  
**Aurelio Saraiva:** mas é aí é o problema  
**Ronaldo Dias:** facilita o consumo nesse ponto.  
**Aurelio Saraiva:** deles.  
**Marcelo Rodrigues (Marcelinho):** sim. É, não é facilita.  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** A gente não deveria modelar,  
**Marcelo Rodrigues (Marcelinho):** fazer.  
**Aurelio Saraiva:** a gente não deveria modelar os nossos eventos aqui em função de do time de dados, né?  
**Marcelo Rodrigues (Marcelinho):** Exatamente.  
   
 

### 00:26:15

   
**Aurelio Saraiva:** A gente modelar emo de domínio,  
**Ronaldo Dias:** sim.  
**Aurelio Saraiva:** se fizer sentido, né?  
**Marcelo Rodrigues (Marcelinho):** É, é que esse é o ponto, né? Tem algumas reações que a gente quer na esteira no momento que for criada só. Aí a gente começa a carregar essas regrinhas,  
**Aurelio Saraiva:** Oh.  
**Marcelo Rodrigues (Marcelinho):** a if1, sabe? É uma regra que tá espalhada. Aí, por isso que eu sinto que talvez seria interessante ter também essa created aí, mesmo que a gente continue essa update aí no na V1 também. Mas é exato.  
**Aurelio Saraiva:** É, senão vai ter que escutar todos os eventos.  
**Marcelo Rodrigues (Marcelinho):** Ficar escutando todos os eventos de update também, overhead dessas coisas, sabe? Eu tava até pensando em criar isso na na application pra gente ter o created lá emitido só na criação. A gente pode adotar, acho que como padrão, né, na plataforma. Mas enfim, acho que são esses pontos mesmo. Eu vou levantar aqui então o o que que na V1 a gente precisa de campos  
   
 

### 00:27:02

   
**Andre Da Silva Cardoso:** M.  
**Marcelo Rodrigues (Marcelinho):** adicionais que não tinha essa visão mesmo. Aí esses outros pontos aqui, como que vocês conseguem tocar assim? Eu não sei se tem algum tem alguma coisa no time que vocês vão puxar para ver também.  
**Rudolfo Borges Oliveira:** É,  
**Lucas Souza:** M. Não.  
**Rudolfo Borges Oliveira:** eu acho que daí dá pra gente criar uma um spike ali, né? Eu tô puxando a parte de OTP. Acho que talvez o D possa começar já puxar essa parte. Não sei o que que o André e Lucas acham, mas dá pra gente já começar a puxar essa spike lá.  
**Marcelo Rodrigues (Marcelinho):** Ah, ótimo. Eu vou testar então esse ponto também da chave primária, tá? Eu vou ver essa questão da chave primária e esses campos que faltam.  
**Aurelio Saraiva:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Rudolfo Borges Oliveira:** É, dá pra gente também fazer pegar ali os campos, né, que estão hoje na V1 e tirar também pra gente fazer esse double check juntos.  
**Marcelo Rodrigues (Marcelinho):** show. Não, fechado. Acho  
**Lucas Souza:** Bom, e já deixamos também mapeado para salvar a origem do valor,  
   
 

### 00:28:02

   
**Marcelo Rodrigues (Marcelinho):** que  
**Lucas Souza:** né?  
**Marcelo Rodrigues (Marcelinho):** Ah, bom ponto.  
**Rudolfo Borges Oliveira:** Sim, sim,  
**Lucas Souza:** O aí fica  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Rudolfo Borges Oliveira:** sim. Acho que esse nem precisa de spike,  
**Lucas Souza:** com  
**Rudolfo Borges Oliveira:** né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Rudolfo Borges Oliveira:** Isso aí é já puxar o tesque mesmo.  
**Lucas Souza:** fechou. Acho que é isso então, turma.  
**Marcelo Rodrigues (Marcelinho):** Fechado. Combinado.  
**Ronaldo Dias:** Aparentemente menos cascudo do que a gente pensou no início ali.  
**Marcelo Rodrigues (Marcelinho):** Uf, bem menos. O susto que eu levei ali quando o Edu falou, falei: "Putz, eu achei que não tava resolvido ainda na V1". Por isso que eu falei: "Meu  
**Aurelio Saraiva:** É, eu acho que assim, pra gente usar aqui, tá gente?  
**Marcelo Rodrigues (Marcelinho):** Deus,  
**Aurelio Saraiva:** Aí eu não vou jogar água aqui, jogando água fria já, né? Mas eh paraa esteira de autoect, eu acho que não tá tão tão complexo assim, sabe? a gente tem bastante coisas estruturadas ali.  
   
 

### 00:28:50

   
**Marcelo Rodrigues (Marcelinho):** Mhm.  
**Aurelio Saraiva:** O ponto maior do Eduender side effects em outros locais fora do contexto  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Aurelio Saraiva:** de de autoec, tá? Claro, não é o side effect, tá? A gente pode ali mudar V1 tranquilamente, né? Eh, claro, desde que a gente não esteja quebrando o contrato do que já tem ali. Eu posso colocar coisas adicionais, né, e criar novo novas regras ali, tá? Eh,  
**Andre Da Silva Cardoso:** Угу.  
**Aurelio Saraiva:** mas o ponto é é é alguns outros locais que a gente vai precisar entender o que que a gente vai fazer aí, tá? Por exemplo, contract na hora de gerar contrato. Aí quando eu vou lá para BSP, como é que eles vão fazer? A gente tem que conectar na V1, na V, na na V0 para bater no ID,  
**Andre Da Silva Cardoso:** Угу.  
**Aurelio Saraiva:** para copiar os dados paraa estrutura de long. Então, tem outros contextos que estão fora da fora dessa desse universo aqui de nova arquitetura, tá? De side effect. E esse aí que a gente tem que mapear, certo? Mas aí eu acho que esse aí a gente pode puxar um papo corredor pra gente ver aí e entender eh o que que ele tem de visão  
**Andre Da Silva Cardoso:** Ne.  
**Aurelio Saraiva:** desses pontos.  
**Ronaldo Dias:** né? Porque talvez a gente vai ter que, sei lá, chegou em cont, a gente vai ter que passar qual version, não a versão daquele ID, mas a versão da PI que a gente tá usando, né? Porque vai ter as duas, né? É.  
   
 

### A transcrição foi encerrada após 00:30:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr