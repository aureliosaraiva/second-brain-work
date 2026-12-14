# ð Anotações  

 30 de set. de 2025

## Planejamento Q4 

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com)

Anexos [Planejamento Q4 ](https://www.google.com/calendar/event?eid=M3VrNTh2Z2Rzc2x2ODkza3B2MDBsc29qbWwgZGFuaWVseS5zYW50b3NAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.xt7hhugvw0r3) 

  

### Resumo

Daniely Luz Santos e Rudolfo Borges Oliveira discutiram as prioridades para o Q4, que incluem a recuperação de contas e as migrações de Collections e Finops, além da descontinuação do Greencar e a centralização de dados. Eles também abordaram a descontinuação do Mongo DB e a importância de testes de carga, observabilidade e monitoramento para garantir a confiança na nova versão da Person. As principais discussões giraram em torno da centralização de dados de Auto Equity para o Q1 e a necessidade de melhorias técnicas e operacionais, como a gestão de acesso e a edição de dados.

### Detalhes

  - **Recuperação de Contas e Migrações para o Q4** Daniely Luz Santos e Rudolfo Borges Oliveira discutiram as prioridades para o Q4, incluindo a recuperação de contas (Account Recovery) e as migrações de Collections e Finops. Eles ponderaram se Account Recovery seria um "quick win" para o Q4 ou se deveria ser adiado para o Q1 do próximo ano, decidindo que não era uma prioridade imediata e poderia ser deixado para mais tarde ([00:00:00](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.sambgyo3hzir)).
  - **Evoluções de Backoffice e Edição de Dados** Daniely Luz Santos mencionou que as evoluções de backoffice são constantes e consistem em pequenos "quick wins" para melhorar a experiência, como gestão de acesso e edição de dados ([00:01:22](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.ml33edyix0w0)). Daniely também destacou a necessidade de refinar a edição de dados em lote, tratando-a como um épico dentro das evoluções de backoffice, e enfatizou a importância de separar permissões para alteração de dados de clientes, especialmente para dados de cobrança, que deveriam ser de responsabilidade exclusiva de Finops e Collections ([00:02:48](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.1kjn3kblf666)).
  - **Descontinuação do Greencar e Desafios de Anonimização** Rudolfo Borges Oliveira questionou sobre a descontinuação do Greencar após a migração do service e a necessidade de puxar funcionalidades existentes para o backoffice ([00:03:51](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.wnm4tmrkd08f)). Daniely Luz Santos confirmou a descontinuação e sugeriu uma atividade de descoberta para identificar funcionalidades a serem migradas. Além disso, Daniely levantou preocupações sobre a anonimização de dados, explicando que a área de segurança não recomenda a anonimização devido a mecanismos legais que exigem a retenção de dados por anos, mesmo para não-clientes ([00:05:00](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.fv8sh8dp288x)). A dificuldade de anonimizar dados também se agrava pela dispersão de informações e múltiplas entradas para o mesmo cliente ([00:07:00](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.q7rackli8vmr)).
  - **Dados de Comunicação e o Papel do Communication Team** Daniely Luz Santos abordou a questão dos dados de contato, com o time de Communication expressando o desejo de não ser mais o "dono" desses dados ([00:10:13](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.xa3w1a464855)). Eles são responsáveis pelo envio da comunicação, mas não pela exatidão das informações, sugerindo que a gestão desses dados seja transferida para a equipe de Person. Daniely propôs que, se a migração dos dados de comunicação para Person ocorrer, isso se tornaria a prioridade mais importante ([00:16:19](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.x62entyjq7p4)).
  - **Estratégias de Migração para Person V1 e V2** Daniely Luz Santos discutiu a complexidade da migração de dados para a Person V2, especialmente para o sistema de Home Equity ([00:25:45](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.rpdxo9lb9uyj)). Ela explicou que a estratégia inicial poderia ser focar na migração para a Person V1, que é menos disruptiva para a experiência do consultor, pois não exige validações rigorosas de token e dados ([00:27:10](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.mlmtqgytalqo)) ([00:29:21](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.pvd8e47lsjqk)). Daniely enfatizou que a V2 possui restrições de validação que causariam "breaking changes" na V1, por isso, a V2 é separada para conter essas validações e permitir que a V1 continue operando sem afetar quem ainda está nela ([00:24:44](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.6gj7g9yo5ksm)).
  - **Centralização de Dados e Premissas para Migração** Daniely Luz Santos propôs a centralização dos dados de Auto Equity como um foco para o Q1, inicialmente para a Person V1 ([00:31:41](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.yd0fu3oo9yad)). Ela ressaltou que a centralização para a V1 não exige premissas rigorosas, mas a migração para a V2 demandaria que o Auto Equity ajustasse sua experiência, como a validação de token ([00:32:41](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.6ffy6562hf84)). Daniely mencionou que o maior trabalho será ajustar as visões em planilhas paralelas que monitoram funis e dados para investidores ([00:33:59](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.f53xtpo5wrdm)).
  - **Impacto nas Planilhas e Relatórios Financeiros** Daniely Luz Santos discutiu o impacto da descontinuação do serviço nas planilhas e relatórios financeiros, especialmente para a área financeira da Creditas que opera com planilhas. No entanto, ela previu que o impacto maior seria no serviço, já que o processo de originação tem equipes de análise que já estão cientes das mudanças ([00:35:05](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.6xlzs5vzgfq)). Daniely também mencionou a tentativa de criar uma réplica com a mesma estrutura do Debtor para reduzir o atrito durante a transição ([00:37:33](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.sukio7wrjx0b)).
  - **Discussões sobre Nome Social e Centralização de Dados em Q1** Daniely Luz Santos e Rudolfo Borges Oliveira discutiram se o nome social deveria ser priorizado para o Q1, concluindo que sua implementação seria mais automática uma vez que os dados estivessem centralizados. Eles reafirmaram que a centralização dos dados de Auto Equity seria o principal foco para o Q1, o que incluiria a centralização de Acquisition e Home Equity, com esses dois últimos sendo iniciativas mais de apoio do que de atuação direta ([00:38:44](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.gweyhioul5x2)) ([00:42:19](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.vllmffu8dpq4)).
  - **Descontinuação do Mongo DB e Melhorias Técnicas** Daniely Luz Santos e Rudolfo Borges Oliveira discutiram a descontinuação do Mongo DB, com Daniely expressando a necessidade de migrar devido à falta de controle e suporte do time de dados ([00:43:30](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.ju2cghh56adr)). Rudolfo sugeriu que testes de carga poderiam ajudar a determinar o tempo de folga para essa migração, mas Daniely enfatizou que o Mongo DB precisa ser desativado eventualmente, pois não há controle sobre ele ([00:44:36](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.l5lqf0qeg046)).
  - **Monitoramento de Filas e Observabilidade** Rudolfo Borges Oliveira destacou a importância de ter monitoramento das filas no nível mais básico possível ([00:57:08](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.3ekybpbh53mk)). Daniely Luz Santos concordou e ressaltou que a observabilidade é crucial para monitorar incidentes e antecipar problemas, sendo uma iniciativa fundamental para qualquer desenvolvimento ([00:55:52](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.v0avuqa92k6x)). Ela enfatizou a necessidade de monitorar latência e erros na aplicação para garantir a confiança das outras áreas na Person ([00:57:08](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.3ekybpbh53mk)).
  - **Testes de Carga e Recorrência** Daniely Luz Santos e Rudolfo Borges Oliveira discutiram a importância dos testes de carga para a nova volumetria, embora Daniely não considerasse um impedimento imediato, já que o sistema pode escalar verticalmente ([00:51:12](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.5twz5lpd605w)). Eles concordaram em trazer as hipóteses e um plano de ação para os testes de carga, com Rudolfo sugerindo a manutenção de uma recorrência, como em "war games", para verificar o comportamento do sistema sob estresse e garantir a confiança ([00:52:29](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.z7qm7arsqhbg)) ([00:54:46](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.8a24ceh9lwgo)).
  - **Reputação e Lançamento da Nova Versão** Daniely Luz Santos enfatizou a importância da reputação para o sucesso da nova versão da Person, especialmente com os primeiros clientes. Ela expressou a preocupação de que incidentes no lançamento possam levar à migração para outras plataformas, impactando negativamente a reputação da Person. Daniely também mencionou a descontinuação do MongoDB e a necessidade de comunicar a equipe sobre isso ([00:59:16](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.rxs5j17hs6ns)).
  - **Melhorias Técnicas e Migrações** Daniely Luz Santos discutiu as melhorias técnicas para a recuperação de contas e a possível entrada delas no Q2. Ela também abordou a desativação da Alexandria e a migração de Finopsy Collections, que inclui a migração de dados e evoluções de backoffice ligadas à edição e alteração de dados de clientes ([01:00:20](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.mvtzslidi5ry)).
  - **Acesso, Observabilidade e Backlog** Daniely Luz Santos destacou a construção de perfis de acesso para dados de clientes e leads. Ela mencionou a necessidade de mover o MongoDB para um novo cluster e a importância da observabilidade, teste de carga e monitoramento para o dia a dia. Daniely concluiu que o backlog está equilibrado entre a evolução na visão do cliente e a evolução da arquitetura, com o básico bem feito ([01:02:04](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.jdscny9di6d4)).
  - **Integração BSP e Dados de Clientes** Daniely Luz Santos discutiu a relação com o BSP, explicando que eles consomem dados da Person, mas também copiam dados para a própria estrutura. Ela mencionou que o fluxo atual pode ser descontinuado uma vez que a plataforma de contratação da DSP for adotada, mas ressaltou a falta de um recebimento de dados do BSP pela Person ([01:03:21](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.rh6cep6uw45p)). Daniely também expressou preocupação com a complexidade de mexer em relatórios para o banco ([01:04:41](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.2y6ees8blrzh)).
  - **Unificação de Origem e Próximos Passos Pós-Originação** Daniely Luz Santos sugeriu a unificação da origem dos dados no próximo trimestre, após a originação, e a realização de um "discovery" para isso. Ela indicou que o próximo trimestre envolverá o entendimento das priorizações da equipe, especialmente se a Person for apenas apoiar e não migrar as iniciativas. Daniely também mencionou que a equipe terá mais duas pessoas a partir de novembro, totalizando três, para lidar com o backlog, incluindo a migração de coleções e o monitoramento, que pode ser uma iniciativa paralela ([01:06:27](https://docs.google.com/document/d/1v-1zwxXylk4XuoaN9vJxbNhn9xMLIsL35zqnx9pAiNs/edit?ouid=108913238464406425154#heading=h.27ycu3x1trqt)).

### Próximas etapas sugeridas

  - Daniely Luz Santos irá conversar com V para entender a estratégia de evolução da arquitetura.
  - Daniely Luz Santos irá isolar a base de Fon em um local separado para compartilhar.
  - Daniely Luz Santos vai mandar uma mensagem para o pessoal perguntando quem tem contato com a ATL.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xd740cfDPfIl3sjrEUvWDxIWOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 30 de set. de 2025

## Planejamento Q4  - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** já trazendo as quebras e essas questões nossas boa.  
**Rudolfo Borges Oliveira:** Ô Dani, em Q4 não teria nada de account recover?  
**Daniely Luz Santos:** Desculpa, eu não eu não vi.  
**Rudolfo Borges Oliveira:** Seria alguma coisa de account recovery agora em Q4?  
**Daniely Luz Santos:** Eh, eu não sei ainda só dava na experiência, né? De conta. Eu acho que só se for um quick win, sabe? Para que um É, eu acho que em Q1 sim, mas eu acho que Q4 talvez só se foi um quick win. Áogada. Gente, eu só passou para cá depois área logada. Vocês acham que eu não acho que seja tão importante fazer aqui ou não é? A gente deixa aqui meio que mapeado que é uma coisa que tá nas demandas, né? Eu já coloquei migração Finops, o Henrique Puxou Collections e migração de dados. Uhum. Que a gente tem para Q4. Eh, aí então account recovery, mas eu não acho que é prioridade, né? Acho que a gente pode deixando ele mais pro finalzinho aqui. Eh, migra, olhando pras migrações, seria para Q4, seria essas duas, né?  
   
 

### 00:01:22

   
**Daniely Luz Santos:** Collections e Finopls, né? Não teria mais nenhuma migração. Eu acho que não. Não, não evoluções para back de backoffice. Eu acho que esse daí ele é constante, sabia? Cada em cada em cada momento a gente vai ter que ter alguma evolução. É tipo sustentação hoje já, né? Tipo no nível, eu não sei se entreção, mas tipo, eh, a gente vai ter ali vão ser pequenos quick winds, assim, sabe? A gente melhorar a experiência de alguma forma. Ah, agora a gente precisa melhorar, sei lá, a a parte de gestão de acesso. Ah, a gente agora a gente precisa melhorar a parte de eh edição dos dados. São todos quick wins, não são a gente pode conferir tudo isso dentro de um único época iniciativa mesmo. É, eu acho que pode ser. É, são pequenas melhorias assim, sabe? Melhoria que a gente vai descobrir como necessidade de algum indicado. É. Aham. É, eu eu acho que pro próximo quarter a gente deve ficar com essa questão de alteração de de cadastro, porque todos os eles mandaram dois Excel, nos dois só tinha isso relacionado a nós, assim, porque a maior parte que eles têm dores, até compartilhei com o Henrique porque tá mais lá em biometria, na própria B, BU, principalmente na BU.  
   
 

### 00:02:48

   
**Daniely Luz Santos:** Uhum. não tá muito ligado assim nesse momento quando sai da seleção de dados mais bem estruturada para final, né? Assim a gente vai ter estruturado qualquer jeito vai vir para alguma coisa. O que o que depois a gente pode mudar ali é só quebrar e adicionar talvez em Q4. Isso daí eu acho que a gente consegue talvez colocar que é edição de dados em Bolf. É que é o que eu tô refinando ainda. Tem que melhorar um pouquinho que eu posso deixar como um épico dentro de evoluções backof. É, aí tá aquele outro tá com controle de predição de dados de eh acho que pode ser esses dois, mas aí ele entra junto no na estrutura de de edição. De edição. Eu vou tirar aqui. Ah, não. A gente acho que pode botar como épico esses dois aqui, só para não perder, tá? Porque isso é isso é um ponto importante, né? a gente vai migrar collection, né, e finofice e e eu preciso, a gente vai precisar dar um pouco mais de segurança para eles para que outras áreas não editem dados de cobrança. Então assim, dados de cobrança é responsável de quem?  
   
 

### 00:03:51

   
**Daniely Luz Santos:** Final Collection, eles queeditam, a gente vira um pouco de prevenção para eles, né? Sim. Sim. E aí, beleza. E as outras unidades de negócio, né? Estão evitando outro tipo de contato livremente conforme a sua necessidade. Sim. É, tem uma questão até edição de nome que eles tiveram já vários problemas, né? As áreas mexer em nome da pessoa, altera a pessoa que tem contrato, mexe no nome dela. A gente precisa olhar até até mesmo acho que dá para olhar pra edição como um todo, né? São essenciais de colocar algumas pessoas só com permissão acreditar. Bora. Dá para verificar também, porque dentro de verso a gente tem informação se cliente não é cliente. Então a gente consegue atribuir uma bificação na na na permissão, sabe? Vou deixar já aproveitar só para não perder aqui. Eh, edição separação de permissão para alteração de dados de cliente, né? Pode falar, Rodolfo.  
**Rudolfo Borges Oliveira:** Pessoal, com a migração ali do do service, eh, o Greencar será descontinuado ou a gente continua editando dados também no Greencar?  
**Daniely Luz Santos:** Não é continuado.  
   
 

### 00:05:00

   
**Rudolfo Borges Oliveira:** Descontinuado, né? Seria interessante colocar isso junto também porque talvez tenha alguma funcionalidade no no greenquare que a gente tenha que puxar pro backofice, né?  
**Daniely Luz Santos:** Não sei. Eu vou colocar aqui Discovery como atividade que a gente já sabe que minimamente sai um documento falando que não tem nada ou tem, né? Desculpa.  
**Rudolfo Borges Oliveira:** Tá beleza.  
**Daniely Luz Santos:** Boa. Eh, aí eh, aqui já sabe cancelamento de conta. Eu acho que o account ficou passando de conta e também o outro ali tudo junto aqui e anonização são são mesmo meio que a mesma coisa que seria de anonização cara revudo o fluxo que a gente tem não ser que tentar nãoadar mas éização Hã, ou não é, a gente discutiu algumas vezes aí, mas eh não sei, ela tá muito em aberto o que que a gente deveria fazer, tá? Porque a eh a FE, né, ela trouxe muito que assim a Fe lá de segurança. Uhum. Foi não foi a foi a pessoa defeito de segurança. Fedor, nossa, falece f direto aí. Eh, e que a gente não deveria est fazendoização, a gente não deveria, a gente não deveria estar fazendo o fluxo de anonomização, porque a gente tem um monte de mecanismo legal para dizer pro cliente, a gente não pode.  
   
 

### 00:07:00

   
**Daniely Luz Santos:** Então, eh, o quanto que vale a pena fazer o rever o fluxo de plá? Rever, mas mesmo quem não é cliente, hã, mesmo que não é cliente, a gente não obrigava mesmo que não é cliente, porque se a gente consultou o bacente, consultou informações de crédito, instituição financeira, a deveria ter o dado guardado durante muitos anos. Tá bom? O, então, eh, eu acho que vale a gente discutir alguma coisa. Não sei se vai avançar alguma coisa nesse sentido, não, tá? Não, mas eu então eu tenho eu tenho uma eu tô fazendo um documento para falar sobre isso. Eu que bom que ela, você falou sobre ela, daí eu bate papo com ela. Mas esse documento ele envolve esses três pontos anização, account de cop eamento de ponto. E aí eu bato para ficar. Eh, uma das maiores complicidades hoje é o fato do dado tá espalhado em monte de lugar. Aham. Aí tem todo um fluxo de sair propagando. Eh, uma vez que a gente diminua sistemas com estão dados civis ficaria mais simples também. Ah, acho que não vai ficar tão mais simples não, porque da mesma forma a gente vai ficar consultando algumas regras.  
   
 

### 00:08:01

   
**Daniely Luz Santos:** Ah, mas essa parte é simples. Mas o mais difícil é garantir que todo mundo que tenha dado hoje sensível táizando. Não, a gente não garante. Isso eu concordo. Difícil é parar de comunicação, gente. Mas difícil é parar de comunicação com o cliente. Essa é a maior dor de cabeça. É, na verdade é onde ele realmente sente, né? Que é porque assim é esquecer de anonimizar um serviço lá. OK, só vai gerar problem auditoria. Agora, enquanto eu falo pro cliente, olha, eu nãoi e eu continuo mandando comunicação para ele, eu continuo ele como tratando como um cliente ativo, né? Essa é a parte treta. Não, a parte treta é o fato de que o tem clientes que t o e-mail dele repetido 25 vezes em 20 cadastros diferentes. Então ele pede pra gente deletar o dado dele, só que ele pediu pra gente deletar o dado dele, só que ele não avisou que tinha 25 cadastros diferentes com o nome dele. E aí a gente vai lá e manda para ele. A gente tá fazendo marcação agora porque exatamente esse caso que a gente tem.  
   
 

### 00:09:01

   
**Daniely Luz Santos:** Tipo, eh, tem uma pessoa que tem 200 cadastros com e-mail dela, não acreditas? E aí ela teve um problema porque agora com a mudança da braze a gente disparou várias campanhas novas e ela recebeu 50 e-mails, acredito, no mesmo dia. Mas o problema é que ela recebeu 50 e-mails com nomes diferentes. O que que acontece? a pessoa vai, a pessoa acha que ela coloca o e-mail dela, um CPF de gerador de CPF, e ela vai conseguir fazer uma simulação na Creditas e ela vai testando, vai se cadastrando, né? E vai se cadastrando e aí ela reclama. Em algo a cada solicitação contato é, mas a gente tem, é, não sei, não sei onde que não sei de onde que tá vindo, tá? É, não, cada nosso, é, vai ser um cadastro. Isso mesmo. Se a gente for prioriza ações de return, pode ser um risco, né? Tipo, a gente começar a desenvolver vários cursos de reaproveitamento de dados e alguém tá anonimizando. É, aqui tem um ponto, a norma social, uma pauta importante também tem um ponto que eu não sei se o lá não procurou alguém, não me procurou, mas communication tá tendo problemas.  
   
 

### 00:10:13

   
**Daniely Luz Santos:** E essa semana eles até falaram com a gente, falaram comigo que é eles gostariam deles não serem mais os donos dos dados de contato ali em comunication. Eh, basicamente, calma, deixa calma, não ser os dados contato, tá certo? Eles são responsáveis por enviar a comunicação pro e-mail e pro SMS. Agora se tá correto, se informação do C ou não, não é ele. O a gente é foi o os anos, mas é eu já discuti esse po, então tá a gente tá meio alinhado que deveria vir para cá, sabe? Deveria sair de lá. Eles deveria estar construindo dados de preço e confindo dados que tá dentro. É porque a o fez uma um grande grupo de replicação ali dentro, né? E na teoria, o passado de communication tentou criar o que a gente chama o do individuals lá, que era uma nova person, não sei se vocês conheceram individuals, que era uma cópia que não faz sentido. E aí eu acho que talvez pensando numa visão, migrar communication em algum momento também seria super legal assim, porque daí a gente realmente já tá começando. É, e você não gostou não? Mas é que eu pensei que era para migrar no individos também.  
   
 

### 00:11:34

   
**Daniely Luz Santos:** É, então é, vai tipo seria eles eles não são donos de dados de contato, eles não deveriam estar tomando conta dos dados de contato. Dado de contato, né? E daí o OP vai ficar onde? Vai ficar aqui também? Sim. Perguntar agora. Invece a gente, isso é super importante, inclusive que fique com a gente, porque a gente tem um rouba rouba de optim aqui, não acreditas, uma loucura no ambiente opin acho que é super importante, Pedro aqui agora. Vamos lá, Pedro, pra briga. Eu mandei aí se você quiser compartilhar com o pessoal aí o a tela direção do Só para você saber que não tem nada menti assim uma tela rápida de morri. Qual a aqui? Deve ficar junto com contato, né? Porque ó, não tem nada. Quer ver? Nativo. Que que é isso aí? Aquela sabe como que é? Ah, já pode matar. Ah, é só de pessoa endereço. Tem nada de de out só tem essa. Só só dá permissão para eles.  
**Apresentação de Daniely Luz Santos:** Ora  
   
 

### 00:12:36

   
**Daniely Luz Santos:** E hoje quando eles salvam esse dado eles vai salva em person diretamente. Aí quando salva person. service para atualizar a versão e aí atualiza service também. Verdade. Ó, então a atualização do pelo Green Care já atualiza? Já salva em person. Salva em Person e salva no Mas salva em person na V1. Salv na V2. Entendi. Poderia salvar na V2. Ah, não é V2 é só usar o backf. É, acho que o problema é que o edição de dados na na V2 não não avisa serviço. Aham. Para atualizar os dados. Tem que remover os car de lá que aí Aham. Tem agora até preocupado, hein? Fez uma caixa preocupada de contato. Deixou ele. Você não gostou, Pedro? Eu não, não achei que tinha interno. Mas hoje, mas hoje a gente não é por tô pensando outras coisas. Comunicação, Team contato, isso é que assim é que faz parte de preferência, sabe?  
   
 

### 00:13:40

   
**Daniely Luz Santos:** Preferência usuária, preferência de contato, sabe? Então assim, a gente deveria saber, olha, eh, para mandar boleto, por onde que você quer que mande cobranças? Por onde que você quer romance de comunicação? E aí, que tipo de comunicação? Ah, eu queria que uma comunicação de alto, de rom de, sei lá. A gente deveria abrir um leque de opções pra pessoa, ah, push of cas ou não. Push of cas é um tipo eu posso desmarcar, eu não posso não querer ser receber. Uhum. Então aí que tá, eu tenho um leque de opções de de op. Isso vai tá na área deveria tá poderia estar comunicação. Preferências de comunicação. Agora assim, pode ser pode ser que a gente chega a uma discussão que talvez não faça sentido dentro dentro de peso. Pode ser um serviço satélite ali do lado conectado, né? Mas eu acho que ainda tá dentro do serviço um serviço satélite chamado communication. É igual que não, mas aí eles eles vão ver eles vão coletar. Eu prefiro ter 50 do que que tá querendo você não falou no monolit mais monolitos.  
   
 

### 00:14:49

   
**Daniely Luz Santos:** Ai que delícia. Nossa, não chega de micervisto. Ah, por favor. Área de dados agradece. É banular. Ai mas eu acho que mas eu acho que talvez a gente olhando assim pensa nos planos de migração, vamos pegar migração agora, as coisas que a gente tem que fazer. Uma dúvida é tal, o que que a gente poderia trazer para que um de migração, porque daí a gente já começa a discutir esse quarter, né? Eh, e a eu não, tipo, hoje, por exemplo, communication, agora fiquei chateada de falar comunication que o Petra ainda não tá comprado, tá arrasado, destruído. Mas assim, a dúvida é, a gente a gente vai investigar, né? Vai ser o responsável por migrar, não é? Então, por isso que por isso que eu queria pegar essa brecha, porque eles estão com problemas lá em dados e aí eh eles vieram questionar escreve, coloca um herm 3. Hermes íris para matar í, colocais dois. Que que vai acontecer? Se não for a gente, vai ser MDM, porque MDM tem até enriquecido, só que não deveria ser o MDM, porque o MDM é um birô que toda vez que uma área deles precisar vai chamar para enriquecer alguma coisa lá em cobrança e tal.  
   
 

### 00:16:19

   
**Daniely Luz Santos:** Mas você tá falando optim, né? Não, no caso é o MDM temtinha hoje. É porque é que assim e aí eu vou vou talvez ajudar o Pedro aqui. Eu acho que faz sentido a gente trazer para cá. É, sabe? Só que eu não sei se é o momento pra gente trazer. Eu acho que a gente não tá preparado para trazer essa essa estrutura para Cinda. Eu acho que eh a gente precisava organizar melhor, pensar um pouquinho melhor como que a gente vai redistribuir. Por quê? Porque não communication falar: "Olha, eu vou migrar aqui, um V2, vai usar lá o as informações, tá? E só que para outro restante da empresa você vai ter que fazer um bif no código assim e continuar salvando essa coisa. Então tem que pensar uma como funciona essa é acho que assim se a gente esse ponto de colocar de comunicação, eu passaria na frente de qualquer coisa. Aí se se a gente for falar de mover os dados de communication para cá, para mim é mais importante que qualquer coisa se Mas é eles são as hoje com a person, né? É, tem cópia de tem dados independentes. Tem, é, tanto tem enviado, enviado pela BU.  
   
 

### 00:17:32

   
**Daniely Luz Santos:** A BU manda pro Ers lá e acabou, fica lá. Nem o Verson nem tá sabendo. E tem várias buus que ainda usams, né? Tipo al É, eles estão migrando agora com com alto, né? É por isso que eu digo, se a gente for falar que como dados de contato tem que estar aqui também, eu acho que isso daí tem que ser mais importante qualquer coisa. Não, mas daí agora vocês dois confundir porque os os dois eram Não, mas é é que é que eu acho que não adianta a gente resolver esse negócio quanto então assim, no mínimo pra gente puxar isso aí, eh, os produtos deveriam eh eu deveria estar confiando pelo menos na na peça V1 que os produtos estão salvando azulando. Uhum. Sim, sim. Pelo menos isso. É, faz sentido. Faz sentido. E aí eu acho que talvez é meio que vai ser natural, não vai ter uma migração se se eu tiver aqui todas as aplicações migrando para, vamos dizer, né, que acquisition auto home, todo mundo tiver conectado na person, vai ser um desativar da da do Hermes e migrar eles do Hermes indivíduo ou sei lá o quê, íris e conectar aqui, porque aqui a gente já vai estar replicando tudo deles nesse cenário, né?  
   
 

### 00:18:49

   
**Daniely Luz Santos:** Eu acho que talvez faltando aí uma migração de CRM também, porque eu não me lembro se CRM também salva os dados do lado deles. CRM é MDM. É, é tudo bem. E eu acho que Comunication não vai querer fazer ajuste do ERES para essa migração de dados. Então, será que não vai ser um pré-requisito usarem eles para É, não, eles eles acho que eles iriam desativar, né? Tipo bigr desafou é Q7 Q7 é só que c da vem cara não a gente eu acho que é Q4 agora já é não, eles estão pedindo pra gente no Q5 do ano que vem porque a plataforma por exemplo vai ser eles continuar olha cara em em dois três meses é obrigado a matar porque a gente vai tá des continuando a zí então assim automaticamente todo mundo vai deixar de utilizar o o o a plataforma de atendimento lá. Será que home tá mudando? Eu acho que eu ouvi falar de home alguma coisa de utilizar, não me lembro quando, não lembro ser rom comeu alto, mas voltandoção alias, né? Eh, pr eh eu olharia talvez aí pr pra estrutura de de autoecidos, tá? Por quê?  
   
 

### 00:20:07

   
**Daniely Luz Santos:** Porque a gente tem algumas iniciativas que o também tá tocando aí junto, né? que é algumas coisas voltaram para para alto, não tá 100% ainda alinhado por exemplo de execução, né? Mas parte das coisas a gente já consegue avançar e talvez a gente consiga acelerar essa parte aí em auto daí precisa colocar aquision primeiro. Precisa fazer aition primeiro, daí depois, ó, para ver, desculpa, ficou meia hora aí com a mão levantada.  
**Rudolfo Borges Oliveira:** Ô Dani, tem um ponto que a gente acabou esquecendo, acho.  
**Daniely Luz Santos:** Nossa, abre o microfone.  
**Rudolfo Borges Oliveira:** Não, não era era sobre comunication, mas acho que eh tem uma coisa, liga outra. É um ponto que a gente acabou esquecendo que nós colocamos no monográfico, que foi estruturar base para possibilitar a validação unitária de dados. Lembra que acho que esse é um ponto mais importante e liga com communication porque acho que se a gente conseguir estruturar a base para comportar esse tipo de de informação, né, informação unitária ali, talvez até comporte melhor depois a base de communication, mas acho que talvez colocar esse ponto também, não sei se Q4, Q4 não, né? Q1 também faz sentido também.  
   
 

### 00:21:19

   
**Daniely Luz Santos:** É, eu acho que na questão, né, de campo a campo, tipo, conforme a gente a jornada vai trazendo, ah, esse telefone foi verificado, a gente marcar o telefone que foi que passou por OTP, todas as verificações que acontecem,  
**Rudolfo Borges Oliveira:** Isso.  
**Daniely Luz Santos:** né, que eu acho que essas não são ainda aquelas que a gente teria custo, né? Mas daí para para que que a gente vai usar isso? pra gente conseguir passar pro pessoal qual que é o dado se é V1 ou V2 na experiência do produto. Pediência na faz experiência. Sim. E aí ela gera uma fricção ali que não é nem uma experiência, na verdade mexe na estrutura do do serviço.  
**Rudolfo Borges Oliveira:** bastante Ч.  
**Daniely Luz Santos:** Acho não acho que mexe tanto na estrutura do serviço não, porque assim, a partir do momento que um certo ponto ali, eu eu tô logado já. A partir do momento que eu tô logado, tá OK. O ponto é só eu chegar na parte logada, é só pedacinho. Eu acho, eu acho que a quebra experiência que vai ter não que quebra experiência. Tô dizendo que não é é quero ver tu convenção não é assim, acho que não é uma mudança tão grande nos serviços, né, da da aplicação que tá consumindo por baixo ali.  
   
 

### 00:22:37

   
**Daniely Luz Santos:** O problema maior é quebra na experiência. Isso. A parte de sistemas eu acho que é mais fácil. Eu acho é tá colocado. Já tá até colocado. Mudo de uma direção para outra. Você vai ter que reconstruir toda a experiência, não é que nem benefício, você só colocou um bloquinho lá, você tem que construir toda a experiência em alto e caí no romo. É só isso. Gerar mais pode, né? Pode ser. Eu também quero ver vocês convencerem a Tati e Lucas fazer isso. Não, para mim esse é o mais difícil e eu sinceramente não sei se faz sentido. É porque no consignado o cliente ele já tem um interesse ali. Agora por isso que eu digo, não vees o cliente de home, ele vê ali uma calculadora, ele só quer saber uma taxa, alguma coisa assim. Se a gente pedir para ele validar e-mail e telefone logo de cara, já vai desistir. Mas a gente tem alguma etapa que fazer isso. É, então, talvez não é no começo, mas mas eu acho que aqui é a ideia até lá no que tava no monográfico não era alterar a jornada nesse momento.  
   
 

### 00:23:33

   
**Daniely Luz Santos:** Sim. Se a pessoa em algum momento fez isso durante a jornada, a gente marcar, ó, esse é um contato que ela validou. Então a gente seria um sistema correto é escutar esses eventos de verificação, né? Eu venho ali só para escrever informação.  
**Rudolfo Borges Oliveira:** tinha a questão também do score, né, que é score por informação e não por conjunto de dados.  
**Daniely Luz Santos:** É.  
**Rudolfo Borges Oliveira:** Aí tem um ponto técnico que me preocupa também, que é a manutenção dessa base no futuro, porque a gente replica não só uma informação unitária, a gente aplica todo todos os dados do usuário para sei lá, mudou o e-mail, replica tudo. Então, algum momento essa base vai a gente vai ter que pensar uma estratégia dispurgar informações porque ela vai crescer muito, né? Então, sei lá, eh, acho que tem esse ponto técnico também. Não é uma preocupação por momento, mas talvez no futuro.  
**Daniely Luz Santos:** Acho que o scorte seria para edição, mas também para para para consumo de dados, né? Porque eu posso pensar numa visão onde eu vou manter a V1 e a V2 existindo. A V1 é adorei, é o lugar para as pessoas testar a simulação, uma calculadora, né?  
   
 

### 00:24:44

   
**Daniely Luz Santos:** Eu vou ter lá calculadora, mas vou ter pessoas que foram até um período, mas só não viraram cliente em alto, por exemplo. Mas ela teve biometria, a gente não poderia lá na V1 trazer uma camada de segurança para alguns dados que tinham uma marcação ou não é nossa estratégia? Acho que é um ótimo ponto pra gente discutir. Eu acho que não seria nossa estratégia, porque eu acho que a gente vai eh qualquer mudança na V1, a gente tá causando change em plástico a gente pode afetar de produto. Por isso que eu aponto, por isso que a gente que por isso que foi feita a vetora, né? colocar essas restrições, eh sem que eu quebre quem tá ainda trabalhando. Podia continuar trabalhando na V1 ainda tranquilamente, não precisaria da V2, mas aí eu coloco validação de nome, não aceito mais qualquer nome, não aceito mais qualquer e-mail, eu não aceito mais qualquer data de nascimento, eu tenho validação mínimo de data de nascimento, né? Então tem uma série de de validações que foram colocadas, né? Que que que que causa break, né? Forte. Sim. E que é só para V2, né?  
   
 

### 00:25:45

   
**Daniely Luz Santos:** Não vai ter na V1 essa alteração. Poderia ser muito complexo é mudar o conceito de conta lá que criado jornada. Mas eu acho que isso daí vaiamente a gente vai ter que fazer. É isso vai dar trabalho. Mas isso daí eu acho que a gente não precisa nem colocar aqui porque não, a gente vai fazer isso. É, vai virar. Mas olha, olha só, mas uma coisa que assim, se a gente tirar eh vamos olhar a migração para um para um outro ângulo inicialmente, tá? que é a a V2, ela é nesse momento é extremamente complexa, tá? Em algum em algum cenário, por exemplo, pô, como é que vou migrar auto ex migrireiquisition ainda, né? Eh, só que eu também não consigo migrar aquisition do por causa que o teu clube login eu ten que mexer na experiência. Eh, só que a migração de out para eh para para person, ela por si só já é complexa para além de 1/4 base. Uhum. Ab. Então, eh, o, se a gente focar, vamos tirar os dados PI de auto e focar ele, cara, eu vou escrever no V1 só, eu vou usar, eu vou usar com V1, ou seja, não vou mudar nada na estrutura assim, não vou mudar nada do produto, eu vou centralizar porque aí aí beleza, agora que eu tenho centralizado, né, como é que agora eu transformo isso numa vez do Mas eu entendo que era essa estratégia nossa desse começo,  
   
 

### 00:27:10

   
**Daniely Luz Santos:** não é assim, mas é o que eu tô falando é que eh Ah, Por que que a gente não prioriza auto e us question? Ah, eu tenho que migrar que existe antes. Uhum. Tá. Ah, agora se eu tô, se eu tiver focando na V1, né, inicialmente eu não preciso migrar que existe. É você, eu preciso, eu preciso que auto só use como fonte da verdade person. E aí eu consigo colocar lá no final pelo de formalização, né, eh, uma estrutura que olha, a partir do momento que a pessoa foi foi formalizada, né, corretamente, eu transformo aqueles dados de autoec para V2, porque eu tenho um nível de confiança maior, porque já passou uma etapa da esteira. Entend aí eu uso de imigração, por exemplo, olha, transforma essa pessoa na V1 porque agora vai para vai paraa final do Colé. Mas Aurélio, se a gente tá, a gente já tá analisando o fluxo deles, né? Aí, pô, a gente vai ter que entrar a fundo ali, entender as aplicações e e os pontos ali de contato. E aí em a gente consegue identificar que em determinado ponto a gente já tem o dado que poderia ser V2.  
   
 

### 00:28:18

   
**Daniely Luz Santos:** Eh, aí é uma coisa que não fica muito claro para mim, assim, eu ainda tenho dificuldade com isso, mas por que que eu vou pôr ela na V1 se aqui eu já sei que ela é V2 e que ela poderia est lá sem problemas e de repente daqui pra frente do fluxo, eu já poderia est me beneficiando de consumir dessa versão eh mais experiência, vou explicar. acontece e existe vários fluxos assíncronos que acontece em autoecity para salvar dados, processar e tudo mais, né? Eh, próprio a V2, ela já tem uma restrição que obrigatoriamente eu preciso de um token, né? Um token de eh de humano, tá? Seja cliente ou um consultor. E hoje na estrutura não é uma obrigação. Entendi. Tá. Então, eh, eu posso até identificar al aqui. Eu poderia ser uma V2, mas eu tenho que verificar como é que aquela informação chegou ali. Se ela chegou via MDO, significa que eu vou, talvez, eu vou ter que mexer no MDO, eu vou ter que às vezes colocar uma validação com o MDO, eh, dos dados que não tá preparado. Entendi.  
   
 

### 00:29:21

   
**Daniely Luz Santos:** Eu vou ter que pensar em como que eu propago o token do consultor pro P. Uhum. Né? E como é que esse token da tua vez tá tá tá sendo propagado internamente. Uhum. Agora, se for um fluxo assim, eu já não consigo propagar o token. Entendi. Entendi. Então, eh, eu acabo modificando muito a o a experiência do consultor, né? Ou talvez eu ten que fazer um reflex muito grande na publicação, tá? Quando eu tiver só para V1, a V1 ela eh a qualquer coisa, qualquer token eu consigo escrever, tá? Então eh eu eu causo menos distúrbios no sistema. Assim, eu consigo migrar para para V1 sem afetar um consultor. Cara, não muda experiência de nada. Entendi. É o o que bloqueia bastante a gente ainda são esses fluxos assíncronos e assíncrono, a restrições que a gente colocou, tem as avalizações, né? uma série de coisa que a gente colocou para poder melhorar os dados também é o que impede a gente, né, de ir pro step.  
   
 

### 00:30:24

   
**Daniely Luz Santos:** A gente tem alguma step, algum que hoje, né, na em auto eles vão criando pra gente as versões, né? Hoje tem alguma versão logada na jornada? Tipo, não é, é que assim que termina o form ele já ele já não se tivesse logo. A gente não tem um Ah, ele não vai ter isso nem a necessidade de ter login no de auto assim. Esquece customer, tá? Mas auto para que que o cliente vai entrar num aplicativo de novo? Nada. Você diz depois que contrata é o problema de return, né? Ah, é no no na web não tem nenhuma experiência. É, vomit também, mas ele ele poderia entrar na web para fazer a parte de autos serviços, mas hoje não existe a serviço em alto tem. Você bota subir documento, você preenche informações, mas se você enviar pro WhatsApp também funciona que é todo mundo faz. Mas o pessoal tem uma estratégia bem forte de aumentar o auterviço. É, eu tô ligado disso. Mas eh só que eu eu disse o ponto, hoje a gente não usa para nada depois que o cliente fez o login. É porque eu acho que o seu do pessoal lá é pelo menos para uma parcela dos clientes tem uma jornada igual consignado que ele ele faça iso por conta, não vai cair para nenhum consultor e vai ser tudo tela pós tela póstela assim.  
   
 

### 00:31:41

   
**Daniely Luz Santos:** É para para você or para ele tá tá certo, né? A gente deveria pegar talvez na experiência de auto que logro, tá? E quantas pessoas voltaram e fizeram o login para voltar pra experiência? Aí a gente consegue tirar um percentual. É, mas porque assim, aí esse percepal é que acaba de para poder voltar algum ponto. Eu concordo, mas assim eh a maioria deles querem, eu lembro, lembro de ter feito essa discussão em Romo, a maioria era para ver qual foi o status do pedido.  
**Apresentação de Daniely Luz Santos:** O que é  
**Daniely Luz Santos:** Ah, tá beleza. Aí eu ten uma distinção aí de E a gente tinha algumas coisas lá também, mas era 90% era caro ver qual status. E daí poderia ser uma mensagem de WhatsApp. É. Não, daí a galera começou a usar WhatsApp. Foi isso. Só uma sugestão, a gente já tá na metade. Vamos passar um por um antes Ah, mas aí então assim, eh, nessa visão onde a gente vai migrar os acho que é centralizar os dados de autoecity, né? Acho que o foco aqui vai ser a centralização dos dados de autoecid.  
   
 

### 00:32:41

   
**Daniely Luz Santos:** A gente precisaria trazer acquisition antes? Não, eu acho que são duas formas, duas partes. A primeira é o que o argumentou de adução da V1, depois eh acquisition e depois adução de V2. Então é, é que é a centralização dos dados de autoecot. É, aí é V1. Exato. V1. A gente tem um nome e a gente nem chegou e destruiu o nome. Não destruiu. Eu tava usando reunião, tá? Pera aí. tal. Quando eu tô na quando eu tá na reunião lá com eh com outros, eu tô falando lá peça perto, pronto. Aqui brincadeira. Mas, ó, só um ponto que eu acho que depois a gente precisa discutir agora, Alen, mas eu acho que a gente precisa colocar algumas premissas são bem importante, porque assim, ó, para você centralizar, beleza, você não precisa de nenhuma premissa, mas para vocêar você precisa de uma premissa muito forte, que é a premissa da de você não ter mais cans ou de alguma forma dentro do do core. Mas aí aqui a gente vai deixar tipo a migração para verified para ser Mas é que eu acho que uma gente vai ter que ter a experiência do consultor a gente aí a gente deixa aqui dois plus.  
   
 

### 00:33:59

   
**Daniely Luz Santos:** Essa premissa eu tô falando no sentido de a gente precisa que auto também ajuste a experiência deles. É, eu acho que assim, só migração pro pro R, ó, vale R, eh, por exemplo, já tem muito trabalho ali pro filme da Dani, né? É, vai mudar toda a forma ou ele vai consultar os dados que estão espalhados em todo lugar. Nossa, todo óralizar os dados em alto fazer um funil de alo. Então só ai se não sou eu gerando essa frase, ó. Mas eu posso falar, por isso que eu falei, cara, é um negócio muito além de um pórter. Eu acho que não é não é ser nem o maior trabalho, né? Eu acho que o maior trabalho vai ser ajustar todas as visões que tem nas nas planilhas paralelas. Eu tenho certeza que vai ser muito mais chato de fazer fal que a galera de pode isso aí pode não é é não. Mas sabe o que que sabe o que é isso aí? É os dados que a gente leva essa planilha e um exemplo. É os dados que a gente reporta pros investidores. É cara. Ah, não vem do funil, cara.  
   
 

### 00:35:05

   
**Daniely Luz Santos:** Tem gente que faz monitoramento pela pela planilha, cara. assim várias não, a área de financeiro da Creditas é em planilha hoje que é a nossa iniciativa com roda empresa como falou rodes não vem uma abstração que tipo já é o funil eles vão direto na base do do cor é é que eu acho que assim ó a grande o grande ponto acho que é na verdade oi não não tem blus friozinho agora muita gente nem sabe onde é que tá vindo você pegou uma quer  
**Apresentação de Daniely Luz Santos:** Er  
**Daniely Luz Santos:** que alguém copiou lá uma antigo mas eu acho que o impacto não vai ser muito não, tá? Eu vou contradizer aqui e eu posso me arrepender porque sou eu que tô lá do outro lado também. Tem uma grande chance de me arrepender. Mas originação aqui a gente tá falando de auto equity originação, né? É, eu acho que o impacto maior a hora que a gente mata service. Aí tem um impacto nas planilhas. Tipo, se a gente tirar os dados de pessoas de servicing, aí realmente impacta. Por quê? A área financeira da Creditas hoje tá trabalhada toda em planilha, mas quando a gente vai paraa originação, eh, é mais aos times de analíticos originação que não estão, que não tão ali.  
   
 

### 00:36:19

   
**Daniely Luz Santos:** É esses, ah, é, se vai quebrar alguma coisa de BP, você vai ver que vai acontecer. Mas BP, BP tá em planilha, mas BP tem um mapeamento muito bom. A gente fez um mapeamento com eles agora, eles têm um mapeamento muito bom das tabelas que eles usam. Então a gente consegue é é que são menos áreas, eu acho. É BP, Analytics, todas as áreas funcionais tem home. Todas as áreas funcionais têm planha. Não tem, não tô falando que não tem, mas é que são menos áreas e o impacto menor do que a eles eles dividemas, headsft, eh, que daí é data grip, inteligj lá, que o que é um reapontar, vai quebrar, eles reapontam, isso não é tão grande. E as planilhas são construídas todo mês normalmente quando acontece, então eles vão ter um trabalho no primeiro mês. Mas eu não acho que é tipo assim, eu acho que ali pode ser impacto formalização, porque formalização é na mão muitas coisas. Uhum. Eu tenho até vocês tem que colocar ali, ó, que é d wifi e d gira gira. Não, cara, eu tô falando tô falando, não.  
   
 

### 00:37:33

   
**Daniely Luz Santos:** Tô falando que assim existe lá se a gente vai querer. Não, mas aí a gente nem é que é dois plus, é 2027 plus. Pedro, o que tá o que tá fora do do nosso ecossistema tá em terceiro ou fim? Não, a gente vai. Esse aí é aí vai ter seus force. Aí tem n fer tudo der certo, eu quero matar ele até o final do ano, tá? Olha aí. Bom saber. Mas isso que você tá falando das planilhas de services, isso é coisa de K4 já, né? Então aí vai dar B, ó. Ali tá, mas a gente vai, a gente vai tirar aquela tabela de service de dados lá, como chama? Ah, débitor. Debitor. Ah, mas a gente tá olhando uma alternativa que é que a gente uma réplica com a mesma estrutura que é a parte que o Leandro estaria ali junto atuando. É, não, tá tentando criar uma visão baseada na person. baseado na PR. É, é, a gente tá tentando de reduzir a fricção, né, de assim, não é que não vai ter uma vai ter ficção, vai ter uma fricção, mas não vai quebrar tudo e vai ficar tipo dois meses para resolver, tá?  
   
 

### 00:38:44

   
**Daniely Luz Santos:** Eu acho que só olhando ali o que a gente tem que ter em Q1, nome social, não sei se faz sentido a gente colocar em Q1. É, também acho que ainda não, mas eu nome social uma vez que sempre ali os dados de ele é meio automático, né? Tanto quanto ver resolver isso? Pode ser. O mais complexo social é ter na experiência dos produtos, né? A gente não vai fazer só receber o dato. É, na verdade a hora que tiver todo mundo lá, é, a hora que tiver todo mundo lá, a gente adapta, por exemplo, talvez o PCOs para trabalhar na Não, viu? Aham. É, acho que é mais sustentação, né, no social. Tá. seria talvez seria centralização de dados de autó que para tu fazer isso do migração de acquisition você precisa também fazer o de home que ser só central de seria seria aqui, né? É, não seria também tem que ter duas duas dois cars. Éaria na centralização de fal são dois cards. Centralização que existe é fácil de fazer. Toca aí então que vai tocar toca aí então.  
**Apresentação de Daniely Luz Santos:** Er  
   
 

### 00:39:58

   
**Daniely Luz Santos:** Não, o que você tá falando é o de o de B, né? Aqui existe o não salvar mais o dado e apontar para os dois. O de BB também. Bit não salva dados, ele sobe aquisition da mesma perí. Bom, aí aí seria acquisition, autoe equity, home equity. É, é anonização. É, eu só fiquei na dúvida esses três primeiros ali, tipo, mais pra frente. Eu não acho que se discutir agora, não. É, eu acho que sim, vamos ter que conversar com eles para entender como tá a estratégia lá, né, de evolução do anos. Qual estratégia? de respeito lá na arquitetura eles começaram a fazer alguma coisa. Eu vou conversar com o V fala alguma coisa sobre isso, mas e amanhã nãoou alguma coisa bem pouquinho, né? Andou bem pouquinho. É porque tinham uma duas pessoas e uma dela saiu. Eh, uma dúvida. Olhando para tudo que ficou aqui embaixo, eh, a gente tem coisas que deveriam entrar em Q4, porque assim, pensando no em Q4, nosso grande gol é a gente migrar pós originação, né?  
   
 

### 00:41:18

   
**Daniely Luz Santos:** É, eu acho que tá ali certinho já. Então tem vocês sentem falta de alguma coisa, porque aí a gente vem para cá pro esses aqui. Não, tu quer fazer olhar jáqu um ou não precisa? Ah, eu acho que vale pegar o que que é mais prioritário para que a gente tem esses três aqui, tá? Eu não sei se a gente consegue trazer muito mais coisas. É, eu acho que, ó, dados pode ser que seja importante. Eu só colocaria ali para cima. PJ tá crescendo, né, na cover. Eu acho que tem uma coisa B2B da talvez a gente já contemplou ali, então Aham. Bitb tem assim, ó, tem são dois, eh, a centralização e depois a experiência, porque a experiência é o negócio. E aun recovery não tá rolando uma trad ao fluxo. É, então tá rolando justamente isso que a gente falou, assim, ele tá rolando tanto isso, tanto cancelamento de conta e quanto anonização do conjunto. Sim. Só que isso ainda tá muito no início, assim, eu pode colocar em Q1 ali, mas a gente não eu eu acho que a gente não tem capaz para atacar, sabe?  
   
 

### 00:42:19

   
**Apresentação de Daniely Luz Santos:** Ora  
**Daniely Luz Santos:** É muito assunto paralelo e não tem, mas o ponto do Henrique é com relação ao Q1 ali se faz com relação à recuperação de conta tem sido uma dor grande, o volume de chamados que chegam pra formalization para tratar a esse esse processo porque não conseguiu avançar de forma automática, né? É, acho que essa é uma dor. Então, por isso que eu colocaria em Q1 ali para pelo menos a gestão à vista assim, sabe? Porque a gente vai discutir algumas coisas agora já em Q4 Q1. Tô vendo se posso entrar, mas aí é eu sou eh eh home tá home tá ali, mas eu eu tirei a liga, tá? Eu assim, eu acho que existe uma oportunidade, se o Rome conseguir avançar, eu acho que a gente só vai apoiar. Uhum. Tá. Não seramente a gente talvez atue tão forte, assim como também talvez autoec, tá? Não, não tenho certeza se a gente vai atuar talvez em P1. A gente vai talvez uma vou deixar numa cor diferente que é tipo mais apoio do que deixa pô. É, eu eu acho que não tem talvez um um tido nosso mesmo.  
   
 

### 00:43:30

   
**Daniely Luz Santos:** É, eu acho que e e algumas outras iniciativas a gente vai fazer um push de autorização, sabe? Cti. Aham. Fazer um push, cara, já vai direto no lugar certo. Rent que eles estão lá começando aurar alguma coisa, cara. Já vai direto pro lugar certo. Uhum. Sim. Talvez venha algum kick wing de adaptação para poder funcionar, mas é, eu expliquei. Aham. Eh, olhando para Q4, eh, ai, ainda a gente tem algumas melhorias que estão mapeadas aqui do lado, que é teste de carga para nova volumetria. Acho que a C recovery tá ali também já contemplado, né? Deixa para cá. Descontinuar. Mongo DP. DBR agradece. É que o PB acho que tem melhorias só técnicas mesmo que não impacto usar um serviço, deixar de usar um serviço que já tá iniciado, coisas. Aquela migração da política também, né? Ah, dá para fazer Что?  
**Rudolfo Borges Oliveira:** Tem aí, tem o consumo do evento direto, né? Porque a gente meio que vai para autenticação e de autenticação a gente consome o evento, né?  
   
 

### 00:44:36

   
**Rudolfo Borges Oliveira:** Que vai para personia para consumir diretamente do account recover dos claims lá que ele quando quando faz a validação. E tem também a migração do Spring, né? Acho que é um Spring 2.7. Quanto mais a gente demora ali de fazer essa migração, mais difícil fica depois.  
**Daniely Luz Santos:** Dá para chamaras técnicas. Oi. Precisa descontinar o mongo mesmo. Dá para só migrar para para uma instância separada? Ah, eu não confio não. Migrar, migrar a gente tem que migrar agora. Se a gente precisa fazer isso agora, é outra história. Pode, por exemplo, deixar talvez para Q2, né? E é uma questão de de estratégia. Em algum momento a gente vai ter que fazer, sabe? Não, a pergunta dele se dá para continuar usando o bombo para sempre. Então, não, isso que eu digo, não. Eh, usado não, a gente vai ter que vai ter que sair de qualquer jeito, sabe? Porque assim, é um negócio totalmente fora das técnicas. A gente não tem controle. Time de o time de dados, de engenharia de dados, não tem gente para ajudar a gente a debugar, otimizar, fazer vários eh recursos em cima disso cara, não dá problema, tá vindo.  
   
 

### 00:45:49

   
**Daniely Luz Santos:** É pelo mesmo motivo que persona, se a gente parar, várias coisas que eles constrói de monitoramento duas práticas, eles sempre pro RS. O bombo ali é um negócio. É, e a gente vai ficar sempre por pode que dar um problema ali.  
**Apresentação de Daniely Luz Santos:** Ora  
**Daniely Luz Santos:** Quem que vai resolver, cara? A nossa fala, vocês são da empresa usando. É que nem, por exemplo, quando lá lá em seguro, acha que o time de W resolve o problema quando dá problema no SQL serve? Cara, vocês estão usando Microsoft, vira aí. Eu não tenho skill para isso. Exatamente. Consegue apoiar, não é que você v te vira aí, mas não é meio que te vira aí, né? Tipo, porque a gente não consegue mesmo, nem os acessos a gente tem lá. Mas é te vira aí. É, te vira aí mesmo. É, te vira aí. Não tem como mesmo. É porque não tem como, né? No caso aqui ainda tem um pouquinho. Tem mais coisa lá. Tem documado tem docum, mas acho que separar a estância pelo menos agora tem um impacto menor e poderia ter um resultado bom, né?  
   
 

### 00:46:53

   
**Daniely Luz Santos:** Qual que é o problema pergunta aí? Distância só por conta que impacta um impacta todos. É por isso é esses dias não sei se deixaram usar, tem um processo de um metabase que o pessoal deu uma quer lá que quase deu o bombom e eu sei qual que é o processo a é um né? Então assim, eu tô com pass tem réplica na réplica. O quê? Mortadão tem réplica. É, tem réplica. Mas eu tenho eu tenho quando o par tá escrevendo, ele precisa escrever na réplica também. Ou às vezes ele ele inverte, sabe? Não necessariamente uma uma réplica, ela é réplica permanente, ela vai mudando, ela é dinâmica. Tá ligado? Mas no caso, por que essa essa cor aí de database não usa? Ah, eu te conto o problema que a gente tem em data. Graças da Base não é de de data. Não sei quem é dono proprietário. Se dá um problema lá nós não tem nada com nada a ver. Mas o problema é que a gente não sabe quem tá usando hoje. Ah, tira, tira da tomada.  
   
 

### 00:47:52

   
**Daniely Luz Santos:** Ah, a gente tem 600 não, mentira. Tem 300 usuários ativos hoje no Metabase. A gente não, né, acredit? Tem 300 usuários ativos. Quase todos estão vinculados a um processo ativo. Um exemplo, eh, time de formalização, a fila é gerada no metabis. Ah, tá. Então, mas o é tipo, é, tem só coisa importante, não é? Talvez hoje só não é query, é só coisa importante mesmo assim. Mas assim, eh, migrar, a gente vou ter que migrar, a gente pode mitigar. É, eu posso chegar, por exemplo, eu posso criar um, eu posso isolar o a base de Fon no, num separado para m compartilhar.  
**Rudolfo Borges Oliveira:** Pessoal, só só colocar um ponto rapidão, eh eu acho que sim.  
**Daniely Luz Santos:** Beleza? Eu isolei, né? Eu meiguei temporariamente, mas eu vou ter quear. Ô Rodolfo quer falar legal.  
**Rudolfo Borges Oliveira:** Acho que realmente dá pra gente segurar. Só me preocupa ali porque, por exemplo, ali em collection a gente tem um um processo que roda em background que vai começar a bater em persona.  
   
 

### 00:49:01

   
**Rudolfo Borges Oliveira:** Então, provavelmente teremos em outros serviços também a mesma situação. Começa a aumentar a carga. Acho que Dua tinha comentado que eu tenho uma concorrência ali que tá meio impactando já o o a saúde do mongolo, né? E impactando também. Talvez faça sentido a gente o não necessariamente fazer agora, mas deixar isso aí no radar e talvez o teste de carga possa até habilitar pra gente ali o tempo que a gente teria de folga para poder olhar para isso, sabe?  
**Daniely Luz Santos:** fazer esse quarto é fazer o teste de carga e aí a gente consegue é eu eu que eu tenho mais medo de usos externos no mones do metabase do que pers fazer um uso que otimizado, né?  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Daniely Luz Santos:** Isso. É, eu também acho que eu quando eu por exemplo básico de person tá tá super otimizado, é pontual, não tô fazendo uma agregação de dados de 1 milhão de linhas, né? Não, esse episódio do metabase foi alguém do time de dado. Se ele não tivesse atuado lá e limpado, ia cair. Ah, de E aí sinal de alerta assim, mas eu eu assim a gente pode a gente pode miticar, tá? A gente pode olhar lá com a atlas que organiz e tentar e mover o database pro outro clim, né?  
   
 

### 00:50:17

   
**Apresentação de Daniely Luz Santos:** Tú eres  
**Daniely Luz Santos:** Para chegar e beleza. Isso dá uma volta pra gente talvez se meses pra gente planejar um pouquinho mais com mais calma. A gente faria sem Q4 conversas agora com eles. As conversa concordo. Eu acho que a gente poderia aproveitar que a mulher mandou uma mensagem para mim no link. Nossa, tá todo mundo. Nossa, ela mandou. Nossa, ela mandou para mim também. Nossa, mand. Preciso que você me ajude a a postergar a migração do blo e tal. Você me ajuda, pô. Manda no WhatsApp. Sério? Eles mandam assim. Não, eu podia mandar essa mensagem que ela tá querendo aqui. Cara, pior que a galera achou meu WhatsApp de converta. p\*\*\*\*, você me ajudou. Alguém deve ter mandado, viu? Esses dias uma pessoa compartilhou meu WhatsApp no LinkedIn para pô. Sério? Nossa, nossa, pior que agora tanto mandando WhatsApp para falar sobre ó tem uma novidade porque o banco não sei o que tá fazendo agora.  
   
 

### 00:51:12

   
**Daniely Luz Santos:** Então a gente a gente deixa o mongo DB para mover eh pro novo cluster. Mas não faz sentido, cara, você ficar fazendo cortez, cara. Que que é? Não faz não faz sentido metabase existir de diretamente. p\*\*\*\*, caramba. É um motivo que eu tenho que falar com Aurélio hoje ainda. Não, essa galera aqui usa com pesado. Brincadeira. De carga não vai para P4. o teste de carga, volumetria paraa nova volumetria, porque a gente vai começar a ter um aumento com a volumetria dos serviços paralelos, né, que o Rodolfo trouxe. Pode ser, acho que a gente pode colocar ali, mas eu também não acho que é tipo um super impeditivo agora, porque assim, sinto muito sincero, no atual momento que a gente tá, a gente pode escalar eh verticalmente.  
**Rudolfo Borges Oliveira:** Acho que caberia também.  
**Daniely Luz Santos:** A gente não precisa se importar nesse momento de de ter um teste de carga tão assim, mas o teste de carga de P, cara, é muito simples, cara. Eu pego um qualquer software aí que faça requisições de get, tá? E CPS aleatória, que tá fazendo uma edição de dados básicos ali assim, só do nome, não precisa editar mais nada, só o nome, sabe?  
   
 

### 00:52:29

   
**Daniely Luz Santos:** e simula essa linha 1 milhão de vezes num intervalo de minuto, é suficiente assim, não é assim, não é uma atividade para ficar mais de uma semana, tá? É, não é que o meu ponto é no sentido de, putz, a gente vai dedicar um tempo para fazer test de carga, mas o meu ponto é, a gente vai ter que ter melhorias posteriores. Não faz sentido a gente fazer o teste de carga e fala: "Ah, legal, tá bom". É, mas a gente pode a gente pode trazer as hipóteses, mas a gente pode chegar à conclusão que a estrutura que tá aguenta um volume muito maior. É, eu eu só ele traz só um pouco mais de de segurança pra gente na hora que for respiração. Não, eu concordo. Não pra gente não fazer, eu concordo. E só um ponto, a gente tem que colocar dentro do CI também de carga, tá? De alguma forma do quê? Do CI também. Do C do CD. de e esse é um dos pontos que a gente tá tá preocupação lá em pron. A gente não tem esses testes, tem uma recorrência automática. É, hoje acho que nenhum sistema tem acho que em ML eles são puxando automático.  
   
 

### 00:53:35

   
**Daniely Luz Santos:** Aham. É o que a gente eh o que eu normalmente fazia para teste de carga, a gente cria cenários e as hipóteses que a gente quer validar. E aí com ele os testes a gente meio que joga, né? Vai ficar um documento, né? Que prova que a gente fez um um anual validation lá. E aí a gente joga os resultados de cada hipótese e sai com o plano de ação para onde não impactou. E aí eu acho que a gente tem que ter o plano de ação. Pode ser assim, ó, Q2 Plus, nós vamos ter que trazer isso, mas acho que daí a gente sai com o plano de ação. Não pode fazer o teste de car que a gente faz, né, do que depois cai o serviço pres. Nossa, Deus. A gente fez um teste de carga, validou, deu tudo certinho, daí foi lá, fez um, houve uma chamada, sei lá, metade do teste que a gente fez e caiu do serviço. Price quebrado, por exemplo. Não tá mesmo. Eu sei que eles geram um resultado duas vezes. Eu isso aí você vai falar Rudolf.  
**Rudolfo Borges Oliveira:** É, não, eu acho que é só comentar que vale realmente a gente manter uma recorrência, né?  
   
 

### 00:54:46

   
**Daniely Luz Santos:** Não confia em mim, cara.  
**Rudolfo Borges Oliveira:** É lá no na F uma coisa chamada war game que todo time tinha que fazer. Então eles colocavam o ritmos ali acoplado com o Cubnets e desligava, por exemplo, integração com uma PI específica para ver o comportamento do sistema quando a PI caía, né? Tinha possibilidade de ter um fall, qual é a estratégia? Então não é o caso. Acho que perção tá muito na ponta, acho que tem mais gente conectado a preço do que conectado a outros serviços, mas manter uma recorrência acho que que faz sentido sim.  
**Daniely Luz Santos:** É, eu acho que acho que ajuda aí também pra gente até mesmo para ser uma prova, a gente tá validando e tal, que é bem na lida do Exato.  
**Rudolfo Borges Oliveira:** Sim, sim. Passar confiança também, né?  
**Daniely Luz Santos:** Exato. Todos os resultados a gente compartilha aí com o pessoal até naquele user account. É, eu também acho que a gente possa não ter plano de ação acho que é importante a gente mapear que a gente conhece o nosso limite. É exato. Perfeito, perfeito. Boa, boa. Eh, aí tem esse primeiro, eu não sei o que é, gente.  
   
 

### 00:55:52

   
**Daniely Luz Santos:** É observabilidade. Observability. Olha que legal. Mas então aí observability eu acho que entraria até antes do teste de carga, hein? a gente conseguir monitorar incidentes, monitorar, antecipar coisas que possam acontecer, inclusive acompanhar, ter onde visualizar, né, o teste de car que a gente fez. Isso aí é aqui, tá? É que para mim, tá, esse item aí é uma iniciativa, né? Fazer parte do qualquer coisa que a gente vai fazer. Sim, sim. A gente fala nisso, eu confesso que eu também falei nesse conceito, é que ele acaba que a gente tem que tratar o retroativo, né? olhar pro que a gente tem hoje e criar uma iniciativa para poder e resolver o que a gente não fez. Uhum.  
**Rudolfo Borges Oliveira:** Eu acho que partiu daquele acidente aconteceu lá da reprocessamento da fila, eh, e que depois até olhando o código, Edu, eu entendi que a gente não persistiu ali o dado duplicado porque no código já tem ali a da  
**Daniely Luz Santos:** E que que vocês acham?  
**Rudolfo Borges Oliveira:** potência, né? Ele verifica a diferença entre as versões. Só persiste se tiver de fato uma uma diferença.  
   
 

### 00:57:08

   
**Daniely Luz Santos:** Eita\!  
**Rudolfo Borges Oliveira:** Foi acho que salvou a gente ali.  
**Daniely Luz Santos:** Falar, eu abro aqui já. Não, a gente consegui pausar pelo É que acho que vai bloquear, cara.  
**Rudolfo Borges Oliveira:** Mas eh eu acho que vale pelo menos ter monitoramento das filas. Assim, no nível mais básico que a gente puder, a gente poder ter monitoramento das filas.  
**Daniely Luz Santos:** Será que a gente tem que trazer até mesmo pra gente avançar cada vez mais? Me preocupa muito a essa etapa onde a gente vai estar aqui com service e com eh a gente é reputação, né? Depois que a gente se eles se eles confiam, as outras áreas vê mais rápido e as coisas funcionam mais fluida. Se as pessoas não confiam na na person, a gente fica naquele pessoal vai enrolar porque não vai confiar, né? Então qualquer incidente ali talvez trazer então a ol a gente tá eu falei que a gente não tem, né? Eu só digo que a gente podia trazer talvez esses dois juntos aqui, né? Tipo, pode fazer eh isso trazer isso aí, né? e trazer trazer algum elemento básico que a gente não tem, né? É, pelo menos um um datogg é via data do Dog, né?  
   
 

### 00:58:24

   
**Daniely Luz Santos:** Que é básico que é p\*\*\*, será que aumentou que o post de erro ali assim na aplicação mágica normal? Tem uma ali, a gente não tem isso aí.  
**Rudolfo Borges Oliveira:** até mesmo latência, né, que é o básico ali.  
**Daniely Luz Santos:** Eh, boa.  
**Rudolfo Borges Oliveira:** Teria que ter uma noção, né, se tá aumentando latência depois de entrega, coisa assim.  
**Daniely Luz Santos:** Porque tem eh verificar se o serviço tá necessário. Então, a hora que cair a gente assim todo mundo perrado é monamento.  
**Rudolfo Borges Oliveira:** A gente vai saber, né? Saberemos, né?  
**Daniely Luz Santos:** É o monamento é muito ativo. Aí é muito ativo. Então não dá nem para ser mais ativo do que ele, não é?  
**Rudolfo Borges Oliveira:** É tipo aquele meme, né? Não direi nada, mas haverá indícios.  
**Daniely Luz Santos:** Esseamento aí a gente tem que fazer para ontem. Não acho que tem que ser tipo a priorizar e tudo mais. Ah, não, tá priorizado já. Tá Q1 aqui. Tá Q1 tem que ser Q4. Q4. Desculpa, Pedro.  
   
 

### 00:59:16

   
**Daniely Luz Santos:** É Q4. Tava. É que você falou tanto de Q1 que é junto porque senão já vai ter que ter pelo menos alguns alertas porque a história que a gente tava falando aqui, eu vou até subir para eu não ficar a sensação de que ele não tá aqui, tá? Mas é é que foi juntando muitos postits, mas é a questão de reputação, vai ser os nossos primeiros clientes da nossa, por mais que da nossa nova versão e aí se eles, se eles tiverem incidentes e a gente começar a surgir vários, vários BPMs, as pessoas falando: "Ah, é person". Aí todo mundo vai começar a empurrar pela barriga, tipo, ai não, não vou migrar pra person porque a persona, né? Então é reputação importante pra gente conseguir ter sucesso, né? Então acho que acaba aqui. Eu vou deixar esses dois aqui. Descinuar. Nossa, olha eu eu descendo isso aqui toca aparecendo no meu ombro aqui pensando você vai vai descer para que dois plus descontinuar mongo db. Vou deixar por enquanto, tá gente? Eu vou mandar mensagem agora, pro pessoal perguntando quem tem contato com da da ATL.  
   
 

### 01:00:20

   
**Daniely Luz Santos:** Eh, aí tem as melhorias técnicas do account recovery. Essas melhorias talvez possam entrar para Q2 também. Não sei quando que tá no plano de desligar a Alexandria. Alexandria é put desse desse próximo quarto, né? Não vai ser. É que a gente tem não, o plano é, mas que a gente vai fazer não. Exato. Que aí entra Alexandrina, eu tô usando Alexandria no PayPal ser consignado também, tá? Você tá criando coisa na Alexandria. Tem coisa lá, por exemplo, que é para visualizar o PDF da crio. A minha tá criando. Não tô essa parte do PDF, inclusive a gente nem tem uma solução para assim, ele tá lá o time de time verifica o PDF por não ter que acessar. Lembrar desse negócio para demorar um tempo. É, é que quatro. A gente não falou para o ano, né? Aí quiser, eu queria mais, mas consumidor quer então a gente deixa aqui dois plus por enquanto, só uma piada que tem. Bom, então assim, olhando, mas que nem o time de motores cria cria direto incrível. Eh, pensando aqui, olhando para próximos passos, a gente tem a migração de Finopsy Collections, é a migração dos dados, as evoluções de backoffice que estão ligadas à edição, alteração dos dados de cliente.  
   
 

### 01:02:04

   
**Daniely Luz Santos:** A gente construi as roles de acesso, né? Então, vou ter para dados de cliente, para leades e a gente, eu deixei aqui o descover do Greenc, apesar de que já sei que não, mas só a gente documentar que não precisa. Acho que na dúvida a gente também ter isso. Uhum. eh mover mongo db pro para um novo cluster e a parte aqui de observabilidade, teste carga e monitoramento, que é super importante pra gente conseguir. Então a gente meio que tem um backlog meio que meio que equilibrado entre evoluir eh em na visão de clientes, mas também ao mesmo tempo evoluir nas na arquitetura e tendo o básico bem feito, né, que é a gente ter uma um monitoramento que ajude a gente no dia a dia. Eu tô confortável com o plano Q4, principalmente Q1 é sempre um sonho, né? Vislumbramos. É, provavelmente alguma coisa aí transbordar para que é assim como esse aqui já é um transbordo de Q Q Q Q3, né, por exemplo, isso aqui, mas a gente chega num no ponto que a gente tá planejado, né, após originação migrando backoffice com todos os pendências, OK? PSP e acompanhando PSP.  
   
 

### 01:03:21

   
**Daniely Luz Santos:** É, eh, tem sim, tem dados de pessoais também lá, mas não, eu sei que eles já consomem de de perso, mas tem alguma coisa fora isso. Eles copiam os dados para estudadora deles. Ah, então fal falta, tipo, a gente não recebe perd, ele recebe um pelo de dados. Então, quando conseguinar vai criar um contato lá, certeza não recebe, abre um grande pelad de de dados paraação tem anos. Certeza que eles não recebem parça aqui porque eu não tenho recebe recebe aqui, mas eles não usam, usa como referência para passar para pr depois. Eu lembro que ele tive quando eu fiz uns bording na mão ali, precisou ter um person, será que era para isso? Isso aí não é onboard, não é onboard essa chamada que tá falando isso a gente quase percebe para usar para usar mais quando gera cont curso de application lá em DSP e tem uma conversa que tá começando agora em alto que é sobre a adoção da plataforma de contrada SP não é uma plataforma hoje né isso. Mas uma vez que isso vai ser feito, esse fluxo aí que você comentou aí pode ser descontinuado. Hum. né? Mas eu acho que falta o o de BSP aqui um pouquinho recebeu de de fazer essa chamada pro banquinho lá que você passa os dados aber centralização ou migração em si vai deixar de fazer vai fazer centralizaçãoando compras é porque ele é contrato, né?  
   
 

### 01:04:41

   
**Daniely Luz Santos:** pelo dia inteiro. Isso daí é pósordinação, mas não passa na frente dia, passa como referência lá, mas assim só só como referência, mas você tem que mandar todo o conjunto de dado lá e não só isso, tá? É, você tem que repetir, por exemplo, da pessoa em dois campos BSP da pessoa não sei por que não tô dando exemplo do R. Você faz assim duas vezes mesma mesma para mudar o nome esse negócio aqui também, né? É business solution bing bingção. Fechamos com BSP aqui também como migração para que um e aí a gente já começa então pensando numa visão de priorização, a gente começa esse quarter discovery de do de Auto equity e de BSP. já obrigatoriamente tem que tá na verdade minimamente é porque a minha dúvida é assim: será que faz sentido migrar esse esse end point aí do banquinho que fica os dados sendo que a estrutura do da BSP contract é diferente ou ou será que eles estão usando banquinho internamente? Eles estão usando banquinho internamente um próximo pro banquinho. Ah, então faz sentido se a gente não quiser mais que ele faça uma cópia dos dados. É, então se a gente quiser que mais faça uma cópia de dados, eh, é assim, eu não envolveria na PSP ainda porque a gente tem a geração de relatório e reporte pro banco, banco, aquele pode criar uma uma seara de complexidade porque assim, p\*\*\*, eu de verdade eu acho que é é complexo tá mexendo repórter que é aqueles que eles fazem reporte até vai começar a fazer diário, né?  
   
 

### 01:06:27

   
**Daniely Luz Santos:** 40. Então assim, eu deix eu deixaria desculp os dados por enquanto lá, tá? O ponto é no máximo é corrigir, vamos deixar aqui tipo como que é dois plus mapeado. Então assim, o máximo eu corrigiria era ali no PSP era de receber só person e personal e a versão e eles internamente bateram os dados. É, até para pós originação, tá certo? Então a gente poderia chamar de eh unificação de origem lá dentro, né? Tipo versão verified. Podia ser só verified. Porque a hora que é auto passa para gerar o contrato já passou formalização. Já poderia mais alto ah sim. Mas a gente vai me ligando aos poucos, né? Então etapa. Tá. Então a gente deixa a unificação da origem nesse próximo outro quarter a gente já começa a fazer uma discovery e aí aqui a gente fecha 100% do pós originação e aí começa aqui olhando já fazendo discovery. Então esse próximo quarto a gente tem que entender com o pessoal as priorizações deles, principalmente se for algo que a gente vai só apoiar e eles vão migrar, né? Então a partir de novembro a gente vai ter mais uma ou duas pessoas? Duas. Duas. Duas. Duas. E aí aí vai manter isso. É a ideia ter um ter três pessoas. Isso. Pensando, a gente tem o backlog já adminração, de collections. Esses três aqui, na verdade, esse a gente pode começar a fazer esses fechamento do monitoramento, porque o monitoramento poderia ser uma iniciativa, poderia quebrar melhor os requisitos do monitoramento, porque ele poderia ser uma iniciativa que vai andando em paralelo, porque daí a gente vai monitorando, pode ser que a gente descobre algumas coisas, mas ela ela é sempre boa trazer essa técnica em Uhum.  
   
 

### A transcrição foi encerrada após 01:08:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr