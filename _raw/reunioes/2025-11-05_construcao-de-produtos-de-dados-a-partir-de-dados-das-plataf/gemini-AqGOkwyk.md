# ð Anotações  

 5 de nov. de 2025

## Construção de produtos de dados a partir de dados das plataformas (Loan Application, Person...)

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Kauann Henrique De Oliveira](mailto:kauann.oliveira@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Katia Nakamura](mailto:katia.nakamura@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Mirella Rodrigues](mailto:mirella.rodrigues@creditas.com)

Anexos [Construção de produtos de dados a partir de dados das plataformas (Loan Application, Person...)](https://www.google.com/calendar/event?eid=N2lvajFjOHBmdmg5YjhxbmRtZXBlcWE4NWEgdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.4meko46i63x3) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1rcMSug39H4OvTV2dXgnfTdgJGndHTTy2CS08g4t3fOo/edit?usp=meet_tnfm_email) 

  

### Resumo

Aurelio Saraiva, Mirella Rodrigues, Kauann Henrique De Oliveira, Leandro Mendes Ferreira, e Katia Nakamura discutiram a estrutura de dados de plataforma, focando na *Loan Application* (LA), *Asset*, e *Person* como entidades centrais, essenciais para padronizar e unificar o ecossistema de dados, eliminando o "caos" atual. Mirella Rodrigues expressou preocupações sobre a complexidade de rastrear mudanças de status e a necessidade de detalhamento analítico na LA, enquanto Aurelio Saraiva sugeriu vincular a LA a eventos como os de pré-qualificação (*PQ*) e mencionou a criação do componente *RDA* para consultas de dados externos, visando fornecer detalhes de variáveis de política. As conversas destacaram a necessidade de normalizar as referências e IDs entre os componentes da plataforma para permitir a construção de uma visão clara para a equipe de dados.

### Detalhes

  - **Estrutura de Dados de Solicitação de Empréstimo (Loan Application - LA)** Aurelio Saraiva descreveu a LA como a base de qualquer solicitação de empréstimo, uma entidade temporária que contém todas as condições da proposta, como o valor solicitado versus o valor ofertado, garantias e informações sobre a origem do lead (acquisition). Essa estrutura armazena dados cruciais, como a ordem cronológica e o *lead time* de cada etapa de execução do processo de empréstimo, sendo usada primariamente por Benefícios e, em uma versão anterior, por Autofim ([00:01:04](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.x3z6q827swfi)). Mirella Rodrigues notou a complexidade de rastrear mudanças de status em sistemas legados, e Aurélio afirmou que na estrutura da LA, tudo está centralizado ([00:19:34](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.3agnso78sw50)).
  - **Vinculação de Garantia e Serviços (Asset)** A estrutura de dados inclui a garantia (Asset) ou serviço vinculada à proposta, abrangendo veículos e imóveis, e todos os dados relacionados, como valor e proprietário, associados a um \`Person ID\` ([00:02:04](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.jsty74cfrjvc)). Aurélio explicou que, no caso de consignado, o salário não se enquadra no contexto de Asset, e eles têm documentação detalhando o porquê dessa separação ([00:04:07](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.4i6xt0kzjfq0)). Mirella Rodrigues sugeriu que a centralização de todos os Assets em um único lugar seria excelente e de aplicação imediata ([00:18:24](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.2jrg021neubh)).
  - **Estrutura de Pessoa (Person) e MDM** A entidade Person armazena dados de participantes da solicitação, que podem ser múltiplos, sendo a área Home uma grande usuária dessa estrutura. Aurélio confirmou que Person é parte da origem de dados para o MDM, e a meta é que os dados de pessoas estejam concentrados apenas dentro de P. O MDM irá, em algum momento, consultar dados espalhados, mas o objetivo é que se torne o *master data* de Person ([00:03:05](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.129g46g4eebn)). Kauann Henrique De Oliveira perguntou sobre o *Person ID*, e Aurélio esclareceu que o ID da pessoa é o mesmo para cada solicitação, mas são mantidas versões de dados diferentes, dependendo do momento no tempo ([00:11:32](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.72nh8fk00dq8)).
  - **Componentes de Plataforma e Uso por Produtos** Aurelio Saraiva listou outros componentes de plataforma, como Document, Decision Engine (DE) e Biometria, todos acessíveis através do \`LPID\` e/ou \`Person ID\`, o que permite saber todos os documentos ou políticas executadas para uma solicitação ou pessoa ([00:05:10](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.owwi654l1cb5)). Ele confirmou que os três componentes principais (LA, Asset e Person) estão sob sua responsabilidade, enquanto Document, DE e Biometria estão com Eduardo Costa ([00:10:34](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.qk4xyko9an28)). O uso dessas estruturas padronizadas se torna a referência para fortalecer um ecossistema de dados, buscando eliminar o "caos" atual ([00:27:19](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.12a54w9x5ygg)).
  - **Integração do Decision Engine com RDA** Mirella Rodrigues levantou a dor do time analítico sobre a falta de detalhe das variáveis de política utilizadas na DE. Aurélio mencionou que há um novo componente de plataforma sendo criado, o *RDA* (para consultas de dados externos), que estaria vinculado à DE por um ID. O RDA traria todos os dados usados na decisão ([00:06:13](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.4ywrg2aqnmu2)). Mirella Rodrigues planejou conversar com Pedro e Miram para entender o prognóstico da evolução do RDA e destacou a necessidade de o domínio da aplicação fornecer todos os dados para análise ([00:07:28](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.1vmkkba8ytmq)). Aurélio sugeriu envolver Eduardo Costa para discussões mais técnicas sobre a estrutura do DE e RDA ([00:09:39](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.97359bbzro1j)).
  - **Modelagem de Dados Analíticos e Visão de Plataforma** A ideia principal de Aurelio Saraiva é construir uma visão de dados da LA, independente do produto, e criar outros produtos de dados, como os específicos de Benefícios ou Home. A separação é feita para dados genéricos, que beneficiam todos os produtos (estruturas da plataforma), e dados específicos de BU. Aurélio sugeriu que, ao otimizar componentes na plataforma, isso beneficia automaticamente todos os produtos ([00:10:34](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.qk4xyko9an28)) ([00:13:49](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.8s1vqnz8kk9d)). Mirella Rodrigues concordou com a centralização do *core* (LA, Person, Asset) e vê potencial para simplificar o consumo de dados ([00:15:12](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.1g2ngjrdjsfn)) ([00:27:19](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.12a54w9x5ygg)).
  - **Desafios na Centralização e Detalhamento de Dados** Mirella Rodrigues expressou preocupações sobre a complexidade de reduzir as 30 a 40 tabelas de origem de funis de Alto para as poucas tabelas da LA, questionando se uma única tabela de LA e outras auxiliares seriam suficientes para contemplar o refluxo e variações de status entre produtos ([00:19:34](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.3agnso78sw50)). Ela enfatizou que o nível de detalhe analítico exigido, por exemplo, na pré-qualificação (PQ), não está no *core* da LA e exige informações adicionais que não são salvas na aplicação. Aurélio reconheceu a complexidade e sugeriu que a LA deveria ser vinculada a eventos, como os do PQ, para permitir que o time analítico chegasse às estruturas de dados necessárias ([00:24:01](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.5re64acflp0g)) ([00:28:40](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.a8sam3rkcwjk)).
  - **Perspectiva de Longo Prazo e Padronização** Aurelio Saraiva explicou que a estratégia é fortalecer o ecossistema de plataforma e de dados para reescrever produtos como Home e Auto, de forma padronizada, usando a nova estrutura de Benefícios como referência ([00:25:14](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.vwifdrr2c2od)). Ele enfatizou que, ao padronizar, a criação de funis de dados em outros produtos se torna muito mais rápida ([00:26:18](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.rue7l9s6baxi)). Leandro Mendes Ferreira elogiou a abordagem de ter fatos principais (LA, Person, Asset) e as outras informações como dimensões, o que ajudaria a resolver questões complexas como histórico com dimensões de modificação lenta ([00:32:03](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.w8xnanlrsx3d)).
  - **Aquisição (Acquisition) e Marketing** Os dados de aquisição (canais e aquisição) estão fora da estrutura central, mas o ID da Acquisition é salvo na LA, permitindo o rastreamento ([00:15:12](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.1g2ngjrdjsfn)). Aurelio Saraiva informou que Acquisition também faz parte da estrutura de plataforma, mas está sendo redesenhada para remover dados de PII (pessoas e veículos) e usar apenas vínculos de ID. Ele considera que dados de segmentação de clientes e campanhas de marketing são um "mundo à parte" ([00:16:15](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.o5djnupgw9ti)) ([00:35:21](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.cgc2g7ler74f)).
  - **Visão de Portfólio (Loan e Servicing)** Mirella Rodrigues perguntou sobre a aplicação de portfólio, e Aurélio explicou que o empréstimo em si fica dentro da estrutura de *Loan* (PLOM), que é criada quando o contrato é originado e pago ([00:38:54](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.3z6n003kwi1m)). *Servicing* é um serviço que ajuda a compor o *Loan* e contém o histórico de pagamento e fluxo de parcelas ([00:40:03](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.yrbhtssnl9w6)). Katia Nakamura levantou a questão do *timing* para a entrada em *Servicing* para Home (que pode ser antes do pagamento, logo após a assinatura do contrato), diferentemente de Consignado (que só entra após o pagamento via BSP) ([00:41:15](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.qe5p85w4d4eu)).
  - **Normalização de Referências e Próximos Passos** Aurelio Saraiva destacou a necessidade de normalizar as referências (\`ID's\`) usadas entre os componentes (ex: \`lead aquis\`, \`LPID\`, outros IDs aleatórios), pois a falta de padronização impede a construção de uma visão clara para a equipe de dados ([00:44:41](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.awgmmur98226)). Ele sugeriu que a equipe de dados e de produto trabalhem em conjunto para resolver a alimentação dos dados básicos ([00:45:45](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.98n8v53pfpww)). Mirella Rodrigues concordou com a importância de normalizar e pediu o link do Miro com o esboço apresentado para referência futura ([00:43:20](https://docs.google.com/document/d/1cS4agF1p7HTNfG29PEczajgVVVtJ-FUW8BKAqGOkwyk/edit?ouid=108913238464406425154#heading=h.7u7u3las35e)).

### Próximas etapas sugeridas

  - Aurelio Saraiva irá pegar o documento que detalha por que salário não faz parte do contexto de assets no caso de consignado e compartilhá-lo com o grupo.
  - Mirella Rodrigues irá conversar com Pedro e Miram para entender o prognóstico e a evolução do RDA.
  - Mirella Rodrigues deve convidar Eduardo Costa para uma conversa a fim de que ele explique tecnicamente o planejamento em relação à Decision.
  - Aurelio Saraiva irá enviar o link do Miro com o esboço da visão de dados e os desenhos de arquitetura de referência para Mirella Rodrigues e o grupo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lk0GbsnTrd0_2uUHykRmDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 5 de nov. de 2025

## Construção de produtos de dados a partir de dados das plataformas (Loan Application, Person...) - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** de documento para biometria, para assinatura de contrato, se ele foi cancelado, se ele passou por uma análise de crédito, eh, né, se ele passou por uma aprovação manual do consultor, né? Então, se tudo tá aqui dentro, tá? Aqui dentro eu tenho as condições da proposta, né? Eu tenho quanto o cliente pediu versus o valor que eu tô ofertando, né? Eh, eu sei qual que é a minha garantia, qual que é a pessoa, qual que é o leado, assim, qual que é acquisition, né, o lead aquis que gerou essa essa oportunidade, né? Eh, e é que tá, tem muito mais dados aqui dentro, tá? Então, ele é ele é a base, né, de qualquer solicitação de empréstimo, tá, em si. Eh, é uma entidade e ela é temporária, ela ela existe somente durante a transição. Uma vez que eu chego no final, a proposta ela pode ser inspirada ou finalizada. né? Ou eh cancelada, qualquer coisa do gênero, ou ela tá em aberto, tá? Então ela deveria nele. Então assim, se eu quisesse ter uma visão, por exemplo, qual que é o leit de cada cada step para cada produto?  
   
 

### 00:01:04

   
**Aurelio Saraiva:** Tá aqui dentro, sabe? Eu eu eu tenho a ordem cronológica, por exemplo, de execução de step, eu sei quanto tempo levou de uma etapa para outra, eu sei o le time que tá rolando de uma etapa para outra, tá? Então, só para exemplificar algumas coisas que dá para fazer aqui, tá?  
**Mirella Rodrigues:** Hoje ela existe só para benefícios ou existe para demais?  
**Aurelio Saraiva:** Ela, quem tá usando ela full hoje, é benefício, tá? Benefícios, né? E auto fim também utiliza, só que tá usando uma versão anterior, tá? Mas a gente já tá com plano para migrar e a gente vai migrar todos toda a estrutura de dados também de de uma de uma versão para outra, tá? Então ele vai replicar tudo. Então, eh, teoricamente, então eu diria que Autofim também tá utilizando essa essa mesma estrutura, né? É muito similar. Eh, auto usa parcialmente, home usa parcialmente. A gente não fortaleceu muito essa essa isso aí, tá? Então, a gente tá tentando eh ir para lá também, tá? Então, beleza. Aqui eu tenho todos os dados sobre proposta.  
   
 

### 00:02:04

   
**Aurelio Saraiva:** Eu tenho a a minha garantia, tá? Que é vinculada, eu tenho uma vinculação de garantia ou de serviço, tá? Ah, eu vou ter tanto veículos quanto imóveis, tá? Então, eu vou ter todos os dados do veículo, né? é valor e tudo mais, quem que é o proprietário? Eh, se o veículo às vezes em casa seguro, quem que é o segurado, quem que é o condutor, quem que é, sei lá, coisas assim, vai tá tudo dentro de também vinculado com o Person ID, que é o  
**Mirella Rodrigues:** Угу.  
**Aurelio Saraiva:** os proprietários em si, tá? E aí id, né, ele vai est tanto presente em asset, porque eu tenho o proprietário do veículo lá dentro, tá? Isso, por exemplo, que acontece já em alguns casos lá da eh do pagamento de PVA lá na no aplicativo, tá? Eh, já é salvo aqui dentro. A gente já tá salvando já quem que é o proprietário ou quem que é o o quem que é o motorista, quem que é o segurado, coisas assim, né? E a person, né, que é beleza. Vel application, qual que é a person que é responsável?  
   
 

### 00:03:05

   
**Aurelio Saraiva:** Que que é o participante? Eu posso ter uma person ou posso ter duas, três, quatro person, tá? Isso tá tudo dentro. Eh, quem usa muito estrutura acaba sendo home. Home usa muito eh vincular múltiplos participantes, tá? Aí eu posso ter um participante ou posso ter um contributor. Tem tipo diferente de de vínculo de pessoas ali, tá? Então, tá tudo alego.  
**Mirella Rodrigues:** Qual que é a ligação?  
**Aurelio Saraiva:** Então, oi.  
**Mirella Rodrigues:** Qual que a ligação desse componente da personal com MDM? Tem alguma ligação? Ou é ou ele é só origem de dados para MDM hoje?  
**Aurelio Saraiva:** E ele é parte da origem de dados do MDM, tá?  
**Mirella Rodrigues:** Bom, beleza, perfeito.  
**Aurelio Saraiva:** Ele é parte, tá? O MDM ele consulta dados de pens, mas também consulta dados que estão espalhados em outros lugares que a gente tá tentando resolver, tá? Tentando eliminar para que os dados de pessoa estejam somente dentro do P. Ou seja, eh, vai chegar um momento que MDM vai ser exatamente o membro de dados de preço em algum momento, tá?  
**Kauann Henrique De Oliveira:** Aurélio, e hoje benefícios ali, o novo consignado, o o salário, a empresa é tratado como asset também tá armazenado ali.  
   
 

### 00:04:07

   
**Aurelio Saraiva:** Isso não. No caso de consignado não tem, tá? Eh, eu tenho eu tenho um documento que eu detalho por que asset não eh porque que salário, tá, não faz parte do contexto contexto de de assets, tá? Eh, que a gente tentou colocar, teve várias discussões para querer colocar salário que garantia, essas coisas assim. Eu vou pegar o documento e vou compartilhar com vocês. Aí vocês vão entender a diferença de porque, eh, esse conceito não é o mesmo, tá? Eh, mas assim, no geral, eh, eu tenho essa estrutura básica aqui, tá? Sou olhando bem ciclista para qualquer produto, tá? Eh, exceto consignado que eu tenho aqui, não tenho tá? Aí eu tenho outras estruturas que é document, ver seis engineetria, tá? Que são outras coisas para coletar dados, tá? Documento, né?  
**Mirella Rodrigues:** Угуm.  
**Aurelio Saraiva:** Eu consigo hoje coletar todas as informações de documento, documento físico aqui, tá, gente? Eh, documento salvo como texto, tá de person, né? Mas documentos físicos, né, e tudo mais, tá tudo aqui dentro.  
   
 

### 00:05:10

   
**Leandro Mendes Ferreira:** Так.  
**Aurelio Saraiva:** E eu chego neles através da LPED e de person, ou seja, eu tenho um vínculo ali muito forte com essas duas chates. Então, eu consigo saber todos os documentos da pessoa, eh, ou eu consigo saber todos os documentos daquela solicitação de empréstimo, tá? Mesma coisa que o decision, ou seja, que ele vai me retornar todas as políticas que foram executados, né? eh, daquela solicitação de empréstimo, ou seja, eu tenho lá uma solicitação de empréstimo de de benefício, né? Eu sei que tem uma política no começo, no meio, no fim de, sei lá, de eh validação de dados bancária, validação de contrato, assim, ou seja, só pelo LPID, eu deveria conseguir retornar todas as políticas executadas e o resultado delas, tá? Eh, biometria, a mesma coisa, né? Eu eu sei quantas vezes a biometria foi feita para aquela solicitação de empréstimo, né? Ou eu posso olhar através, né? Beleza? E ver todas as solicitações de biometria daquela pessoa, tá? Beleza.  
   
 

### 00:06:13

   
**Aurelio Saraiva:** Dicho isso assim das partes componente básico de plataforma, tá? Eh, tem mais, tá? Eu trouxo só com isso aqui para exemplificar, tá?  
**Mirella Rodrigues:** Quando a gente fala da decisine ali, eh, eles mantém armazenados dentro da aplicação os dados necessários paraa tomada da decisão. Então, quando o time analítico quer analisar, por exemplo, no detalhe quais foram todas as variáveis da política usadas no momento da aprovação, não tem lá. Aí eles falam que ah, é por isso que a gente pega dado do crio, por isso que a gente vai e olha um pouco mais a fundo, porque a aplicação mantém guardado o que ela precisa para manter histórico a auditoria e para retornar paraa BU a resposta que precisa ser feita.  
**Aurelio Saraiva:** Ja.  
**Mirella Rodrigues:** Como que você como que você vê eh você vê o ambiente analítico conseguindo responder essas dores que as aplicações não respondem?  
**Aurelio Saraiva:** Eh, se eu não eh se eu não me engano, eu tive uma conversa com o time do Fisk, tá? E tem um novo componente de plataforma que eles estão criando lá na escadura de whisky, que é o RDA, tá?  
**Mirella Rodrigues:** Isso. Так.  
**Aurelio Saraiva:** E a a ideia é que todas as consultas de dados externos, tá, estejam vinculadas ao RDA também.  
   
 

### 00:07:28

   
**Aurelio Saraiva:** Então assim, a Decis em aqui, ela vai ter um ID, tá? E esse ID eu consigo acessar o RDA, tá? E o RDA ele vai me trazer todos os dados utilizados naquela naquela decisão, tá? Então, teoricamente eh tem o vínculo, tá? Na nova na nova estrutura que F tá tá criando, tá? Hoje eu diria que talvez só benefício, talvez a gente esteja utilizando parte dessa estrutura, tá? Mas eh ele o time tem planos aí para migrar todas as políticas para para essa estrutura e ter e ter os dados, tá? Então poderia construir essa essa visão aí que você tá citando, tá?  
**Mirella Rodrigues:** Eh, eu eu vou eu vou bater um papo com eles, com Pedro, com a Miram para entender qual que é o o prognóstico e da evolução da RDA, mas eu vou dar um exemplo. Hoje eles mantêm armazenados, eles eles trazem da do bacem tudo que é consultado, mas não estrutura amigável para consumo. Então deita, vai lá, pega data do bass do RDA, não olha para nenhumidade, mas trazmente analítico, parceia isso, deixa colunar bonitinho para quem quiser consumir, de uma analítica poder consumir.  
   
 

### 00:08:39

   
**Mirella Rodrigues:** Bac tá lá, tem dados do crio que não tão lá porque eles só armazenam os dados necessários para tomar da decisão.  
**Aurelio Saraiva:** Да.  
**Mirella Rodrigues:** Eh, e aí o time analítico queria muito crivo. A gente tá construindo uma injeção do crivo por fora da decisão inj. Esse tipo de coisa que a gente tem que eliminar em tese, numa modelagem orientada por domínio das aplicações também, né? A o domínio da aplicação tem que fornecer todos os dados necessários para análise daquele contexto.  
**Aurelio Saraiva:** Eh, sim. Eh, esse esse esse cenário, esse contexto aí vai ser um pouco é um pouco mais complicado, tá? Ali tem o crio envolvido ali. Eh, tem que tomar um tem que eh pensar um pouquinho melhor na como é que tá essa estrutura, tá? Mas eh concordo com você, tá?  
**Mirella Rodrigues:** Ah.  
**Aurelio Saraiva:** Tem uma série de de problemas ali, tá? Eh, uma das coisas que a gente tava discutindo é a gente conseguir tomar decisão somente passando eh a lapid e personal ID, tá? Eh, e não passar os dados, tá? Ou seja, eu vou passar o IT, né?  
   
 

### 00:09:39

   
**Aurelio Saraiva:** E aí na hora da decisão eu consulto componente, né? E pego os dados, né? Só que talvez eu ainda não responda a pergun o problema ali. Beleza, eu passei, mas qual dados eu utilizei? Usei er da pessoa, dato de nascimento, eh, o que, né? Então tem que dar uma, eu sugiro envolver o o Eduardo Costa, tá? Principal.  
**Mirella Rodrigues:** C. Beleza.  
**Aurelio Saraiva:** Isso.  
**Mirella Rodrigues:** Beleza.  
**Aurelio Saraiva:** Se quiser assim falar um pouco mais tecnicamente, tá? Porque assim, se falar talvez com a Miri e com Pedro, eh, você vai falar muito a nível de priorização, coisas de importância, tá? Mas, eh, eu sou, eu recomendaria chamar o Edu, tá, para conversar e ele explicar tecnicamente como é que tá planejando isso aí e aí vocês têm mais insumo, né, de como é que vocês avançam a conversa do depois com P e com a M, tá?  
**Mirella Rodrigues:** Perfeito. Maravilha. Hoje, hoje, tal qual o Edu Costa seria o o focal point ali na decision, quem que é o focal point de low application pra gente, tá bom?  
   
 

### 00:10:34

   
**Aurelio Saraiva:** Hoje sou eu, tá?  
**Mirella Rodrigues:** Asset person você.  
**Aurelio Saraiva:** Hoje eu sou eu, tá? Ah, sim, sim. Os três componentes estão comigo, tá? Eh, documento decision e biometria, tá tudo com o Edu, tá?  
**Mirella Rodrigues:** Tá bom. Ah, legal, legal.  
**Aurelio Saraiva:** Eh, beleza. Aí, tá OK. Eu tenho esses componentes básicos aqui, tá? Em si, que todo produto precisa ter.  
**Leandro Mendes Ferreira:** Так.  
**Aurelio Saraiva:** E aí, eh, qual que era a minha ideia? Eh, a ideia era construir, por exemplo, uma uma visão de dados da da Long application, tá? Ou seja, eu vou construir a visão de dado da Long application, independente de produto, eu vou construir com todos os dados que eu tenho disponível lá dentro, tá? E aí processado e tudo mais, né? Então, beleza, eu tenho uma estrutura de dados que é uma réplica daqui, a fonte da verdade, tá? Eh, tem uma outra estrutura de dados, né, que é de produt de dados que seria de home e veículo.  
   
 

### 00:11:32

   
**Aurelio Saraiva:** Eu separei em dois aqui porque são duas estruturas de dados completamente diferentes dentro de ácidos, né? Então, é, é meio difícil representar isso numa numa única numa única tabela, tá?  
**Mirella Rodrigues:** Não.  
**Aurelio Saraiva:** Ou seja, beleza? Aí eu tenho essa estrutura aqui, ela é genérica, tá? Aqui eu não tô falando de produto, tá? Não tô falando ainda de qual seria consignado, assim, eu tô criando essa estrutura aqui para para qualquer gente, para qualquer pessoa, tá? E aí eu tenho a de person, tá? Person aqui, tá? Eh, vai acabar tendo outro aqui, tá? Eh, até para vocês já saber PJ e PF, tá? P suporta os dois tipos, tá? Mas muito provavelmente a gente deve avançar muito com inserir dados de PJ ali como tomador de empréstimo também, certo?  
**Kauann Henrique De Oliveira:** Hoje para cada pessoa que entra fazer um uma nova solicitação, é criado um novo personag para ela.  
**Aurelio Saraiva:** Eh, não, o personagem é o mesmo, tá? Sempre, tá?  
**Kauann Henrique De Oliveira:** Ah, tá.  
**Aurelio Saraiva:** O personagem é o mesmo sempre, tá?  
   
 

### 00:12:37

   
**Aurelio Saraiva:** Eh, e aí, eh, a gente acaba mantendo versões de dados diferentes, tá? Depende do momento do tempo, né? Por exemplo, eu tenho uma LC que tá apontado para uma versão, né, de person de dois anos atrás, né, ou é aí que tá, eu tenho ordens, né, de cronológica, né, de quando que as propostas foram criadas, tá? Eh, aí eu tenho a visão de documento, tá, que é independente de produto também e uma visão que é de biometria, que é independente, ou seja, todos dados de biometria, todos os dados de documento, né? E aqui dentro eu tenho basicamente eh ou talvez eh ou vou escutar a palavra aqui embalvez os domínios, né, mais macros, né, representando o mesmo nível de plataforma, tá, da mesma estrutura, independente da independente do negócio. Assim, eu não tô me preocupado se tá sendo usado lá em collection, lá em auto consignado ou se a gente tá usando para fazer análise pro Sérgio, pros investidores, tá? Eh, e aí, né, a ideia é a seguinte, beleza? Construir essa estrutura, criar outros produtos de dados, né? Só que agora esses outros aqui, por exemplo, ah, de per, né?  
   
 

### 00:13:49

   
**Aurelio Saraiva:** Como que eu construo esses dados aqui? Somente com os dados que eu não tenho aqui dentro, sabe? Eu não eu não construiria ele somente com aquilo que é específico de de consignado, aquilo que é específico de home e aquilo que é específico de alção entre entre essa tabela aqui e e os demais, né, é sempre a long. Então assim, pela longation, né, eu sempre consigo chegar nos dados adicionais de per, né, pela Lication, sempre vou conseguir chegar nos dados adicionais de ROM, né? E aí é eh essa estrutura de dados aqui, de certa forma ela é menor, tá? Porque eu só tenho dados muito específicos da BU, enquanto eu tô investindo muito tempo naquelas estruturas ali em cima, ou seja, coisa que são parabanizadas. Então, quando a gente vem aqui, né, e otimiza alguma coisa em termos de long, em termos de componente, né, eu tô trazendo isso automaticamente para essas estruturas aqui, que eh beneficia todos os produtos, né? E aí aqui embaixo eu tenho o que é o que é específico, né? Aí sim. E aqui eu vou, por exemplo, no serviço, talvez eu vou lá no cor, eu vou pegar o dado que eu não tenho, né, na minha estrutura, eu vou lá em collection, pego dado lá em servicing, né, ou eu vou lá em benefício, pego dado em na estrutura do BPL, tá?  
   
 

### 00:15:12

   
**Aurelio Saraiva:** Então assim, minha visão é que se a gente conseguisse estruturar, né, uma algum tipo de algo muito parecido com isso aqui, tá, a gente simplificaria drasticamente a forma como a gente consome dados em si. E assim aqui eu não tô nem falando de funil nada disso, tá? Eh, eu acho que funil construiria a partir dessa dessas estruturas aqui, sabe? Eh, aí é isso, gente. Eu trouxe algumas ideias aqui. Eu queria ver que você faz sentido na file, né?  
**Mirella Rodrigues:** Eh, a parte dos dados de marketing ali, canais, aquisição, tá tudo fora dessa estrutura que você tá mostrando.  
**Aurelio Saraiva:** É aquisição. A aquisição, tá? aqui só a gente teria aqui um outro componente, tá? É que aí a gente tem aqui o é que a gente não trouxe aqui acquisition, tá?  
**Mirella Rodrigues:** Tá bom. Ah, tá.  
**Aurelio Saraiva:** Tá o serviço acquisition, tá? Só que a a dentro da application aqui, tá? A gente sempre salva o ID daquisition. Então, por exemplo, através da Long Application eu consigo chegar no Aquisition, tá?  
   
 

### 00:16:15

   
**Aurelio Saraiva:** Ou ou em relacionamento eh eh inverso, eu também conseguiria chegar aqui, né? Mas um pouquinho mais de trabalho, mas dá para chegar, tá? Mas assim, aquisi para mim ele faz parte do da estrutura quadrado ainda, né?  
**Mirella Rodrigues:** Tá bom.  
**Aurelio Saraiva:** Não não específica da PU, né? Porque aí aí acontece aí aquisition, né? A gente tem aqui dentro também eh a gente tá mudando algumas coisas lem, tá? A gente vai ter aqui o person, tá? Então os dados da solicitação de empréstimo, né? E do veículo, tá? Eh, não vamos ficar mais dentro de aquis. eles vão ficar, eles vão apontar, né, para um registro de pers um registro de asset. Então aqui existe vai ter alguma coisa muito mais básica que é talvez eh da onde que a pessoa vê se é do Google, Facebook e sei lá outras ids ali, né, e referência que a gente tem do do acquisition mesmo, tá? Então a gente eliminaria esses dados de lá e vai vir para cá, tá? Isso já acontece hoje, por exemplo, em em benefícios, tá?  
   
 

### 00:17:21

   
**Aurelio Saraiva:** A gente não usa nada ali da dessa estrutura quase.  
**Leandro Mendes Ferreira:** Isso daí é uma proposição que você tá fazendo. Não tá, não é o que que é hoje. É isso.  
**Apresentação de Aurelio Saraiva:** Ora  
**Leandro Mendes Ferreira:** Eu tava entendendo que já era dessa forma nova nova plataforma.  
**Aurelio Saraiva:** Não, não, já, já é, tá, já é assim, tá?  
**Leandro Mendes Ferreira:** Ah, já é, já é.  
**Aurelio Saraiva:** Já é, já é, já é assim, tá?  
**Leandro Mendes Ferreira:** Ah, então tá bom.  
**Aurelio Saraiva:** O ponto é hoje só que tá usando muito essa estrutura, fortemente, eh, eh, benefícios, tá? Eh, e parcialmente alto fim, que a gente tem que fazer uns ajustes ali, mas é muito rápido pra gente migrar isso aqui para autofim para essa estrutura, tá? Eh, então assim, o benefício já tá utilizando isso aqui e aí a gente tá agora com iniciativas lá em seguros, tá? Que eles vão reconstruir a esteira inteira utilizando outros componentes de plataformas também, tá? Eh, eh, auto a gente tá olhando ali como a gente requeria a esteira também do mesmo jeito que a gente fez com benefício, ou seja, né, eh tá olhando algumas outras possibilidades ali, né, M.  
   
 

### 00:18:24

   
**Mirella Rodrigues:** Hoje quando a gente olha para um retrato de como os dados estão organizados, Pcel não é o maior dos problemas, porque a gente consome ou de um produto bem legado que a gente tá matando ou do MDM mesmo propriamente dito e aí mudando qualquer coisa na estrutura de pur, o MDM refletiria. e os produtos, as modelagens poderiam consumir de lá, já que de lá já tá centralizado.  
**Aurelio Saraiva:** อ  
**Mirella Rodrigues:** A gente não tem hoje um lugar comet centralizado, né? Então assim, quando necessário para uma BU, a gente tem uma tabela de as garantias daquela BU e etc e tal. Seria excelente ter um lugar centralizado com os ácidos todos. Eh, esse é o primeiro que eu vejo que a gente conseguiria aplicar tipo de imediato e reapontar tudo que já consome para esse lugar centralizado de ácidos.  
**Aurelio Saraiva:** Угуm.  
**Mirella Rodrigues:** Mas quando eu olho para l o low application hoje, por exemplo, quando a gente vai construir uma funil de alto, eu tenho pelo menos umas 30 tabelas de origem. Eh, tenho dados do cor aí, tem dado que tá eventizado, tem dado que não tá eventizado e tudo isso para conseguir pegar a variação da mudança de status daquele lead que não tá num lugar só.  
   
 

### 00:19:34

   
**Aurelio Saraiva:** Mhm.  
**Mirella Rodrigues:** Então, ah, entrou paraa vistoria, não é um orientado a evento, então não vem, ah, o lead tal entrou pra vistoria. Em alguma outra tabela surge que tal lead tá em vistoria, tem que dar join com a tabela inicial para saber em que etapa tá aquele meu negócio. Isso torna o Jasfunis um grande produto de dados porque ele consegue fazer estraqueamento, né?  
**Aurelio Saraiva:** Aham.  
**Mirella Rodrigues:** Mas é 30, 40 origens, é um caos. na estrutura de low application, a gente teria tudo isso centralizado.  
**Aurelio Saraiva:** Tô descentralizado hoje em benefício já tá tudo centralizado lá dentro, tá?  
**Mirella Rodrigues:** Então, hoje, por exemplo, o que a gente poderia fazer é quando você fala de ter uma tabela aí low application, você é uma tabela mesmo que você imagina ou algumas tabelas low applications aqui no ambiente?  
**Aurelio Saraiva:** Eh, eu acho, eu, eu acho, é depende, tá? Aí depende, como é que a gente vai ver a modelagem, tá? Eh, tem, por exemplo, o application, eu posso ter mais de uma garantia, tá? E eu posso ter mais de um participante na operação. Então eu vejo que talvez tenha mais uma tabela auxiliar aí, né, só para para não ficar a coluna tipo Person um, Person 2, Person 3, personal 4, coisa do gênero, tá?  
   
 

### 00:20:44

   
**Mirella Rodrigues:** Так.  
**Aurelio Saraiva:** Eh, então talvez tenha algumas auxiliares e eh uma outra tabela que é de status, tá? O status é uma quantidade gigante. Então, eh como o status muda de um produto pro outro, tá? Então, eu teria um status, beleza? Ó, pelo Adida, para o Adid Application. retorno todo o status, né, e vocês conseguem ordenar pela ordem cronológica que tudo aconteceu, né, eh, de forma genérica por pro produto, tá?  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** Então, teria uma outra tabela ali, tá?  
**Mirella Rodrigues:** eh os problemas que existem de refluxo hoje na esteira seriam contemplados dessa forma.  
**Aurelio Saraiva:** Deveria, deveria estar no status também, tá? Eu deveria ser capaz de salvar o novo status, tá ali dentro, né? eh, salvar no status e continuar o fluxo novamente, tá? Ou seja, eh, eu tô fazendo repetec do negócio, tá? Eh, eu acho que no caso de consignado, eu acho que não vai ter porque acho que não tem refluxo, tá? Mas quando a gente olha para a, por exemplo, tem bastante refluxo, né?  
   
 

### 00:21:49

   
**Aurelio Saraiva:** Eh, isso deveria estar contemplado aqui dentro de uma application, tá? Угу.  
**Mirella Rodrigues:** Deixa eu tirar uma para você. Aí eu vou tomar, vou só compartilhar aqui um segundo a tela para tirar. Eu tô tentando casar o que eu tenho na minha mente de complexidade dos dados hoje para tentar simplificar para essas poucas tabelas, porque é um sonho isso, né? Eu consigo imaginar o quanto a gente estaria tr estaria eficiência no consumo de dados da empresa. Mas hoje, quando eu olho pra esteira de originação, eh, o que que o normalmente os times analíticos eh acompanham? Dados do lad um todo, a parte de pré-qualificação, processamento, análise de crédito. Aqui já começa a ter um monte de conversa. com a Decision, né? Então aqui análise de crédito tem uma, duas, 3, 4, 10 simulações, vai uma, duas, 3, 4 propostas e aí começa a ficar difícil fazer esses traqueamentos, né? Então aí tem entra na parte de vistoria, cada um aqui vindo de um canto, né?  
**Aurelio Saraiva:** Uhum.  
**Mirella Rodrigues:** A gente tudo isso contemplado num único lugar, até a parte de liberação e pagamento na L application.  
   
 

### 00:22:53

   
**Aurelio Saraiva:** Isso. A parteação do pagamento, a gente tem um status lá, por exemplo, ah, contrato emitido, contrato assinado, eh, liberação de pagamento, pago, contrato finalizado, sei lá, coisa deveria estar lá dentro, tá? Inclusive, ao ponto que, eh, ao final do processo, tá? Eh, quando o contrato é gerado, a Low Application tem o número do contrato para você, por exemplo, fazer um trackamento lá na em Ilon, né, lá naura de pós e venda, para saber qual que é o contrato originado por aquela aplication, tá?  
**Mirella Rodrigues:** É, daí a gente começa uma outra complexidade aqui na parte de portfólio, depois a gente Beleza.  
**Aurelio Saraiva:** Isso, eu nem eu nem entrei aqui, sabe? Mas é assim, tem um link, tem um link que hoje permite benefícios, tá? Aí, tá, a gente tá estruturando algumas coisas.  
**Mirella Rodrigues:** Aí aí quando, por exemplo, assim, ó, quando a gente fala de pré-qualificação, né? Eh, hoje na esteira ali de benefícios, pelo menos, eh, eles têm uma uma PI, acho que é a Lua Fqueade, eh, que busca informações de vários lugares da Acreditas para trazer o saldo devidor da pessoa, quantos contratos tem, o status dos contratos para fazer uma pré pré-qualificação para nem entrar na esteira.  
   
 

### 00:24:01

   
**Mirella Rodrigues:** ou eles usam essa aplicação, eles usam o produto de dados que a gente criou, que é uma tal de uma flat table lá. Eh, na low application a gente vai ter o output do que foi usado nessa pré- pré-qualificação, tá?  
**Aurelio Saraiva:** Não, tá tá o aplication não teria essa essa informação, tá? A gente não teria esse esse outo e assim eh e olhando para para futuro, eu não vejo isso sem o salvado dele, tá?  
**Mirella Rodrigues:** por exemplo.  
**Aurelio Saraiva:** Acho que não faz contexto ali.  
**Mirella Rodrigues:** Então, a gente teria o core da L application sendo salvo dentro da da da L application e eventuais dados fora da aplicação pra gente conseguir chegar num nível de detalhamento maior.  
**Aurelio Saraiva:** Que isso, por exemplo, ó, eh, PQ, tá?  
**Mirella Rodrigues:** Então,  
**Aurelio Saraiva:** por exemplo, dados de APQ, eu entendo que eh os dados que eu usei para executar a PQ e o resultado dela eh eles deveriam tá amarrado com qual que é o ID da L application, ou seja, eu tô eu posso emitir um evento lá que hora que eu executei, tá? Aí beleza, aí eu tenho que construir outra estrutura, ter que consumir outra estrutura, tá? Não não é que esses componentes aqui vai resolver todos os os problemas aí, tá?  
   
 

### 00:25:14

   
**Aurelio Saraiva:** Mas eh eu emiti um evento com todos os dados que eu executei no APQ, né? sempre vinculando a Low application, ou seja, né? Então, a partir da L application, eu deveria conseguir chegar nas outras estruturas de de eh de dados, né, que eu vou precisando ao longo do caminho, tá?  
**Mirella Rodrigues:** Tá bom. Deixa eu a Esse projeto é um projeto que me parece assim enorme, né? Hoje a gente tem benefícios funcionando mais ou menos esse formato até até a gente adequar ao home. A gente tá falando de alguns anos aí, eu diria, né?  
**Aurelio Saraiva:** Uhum.  
**Mirella Rodrigues:** projeto rápido.  
**Aurelio Saraiva:** É, a gente tá olhando, a gente tá olhando uma estrutura, talvez de reescrever esses produtos como a gente fez com benefício, tá? Então, assim, por isso que eu tô eh tentando eh fortalecer mais o ecossistema de plataforma junto com fortalecer o e sistema de dados, tá? Porque é o seguinte, olha, hoje vocês construíram um monte de estrutura de de dados que foram consignado para atender ali as datas e tudo mais, né? Então, só que ali dentro do consignado, eh, tá muito preparado, tá, para ver a gente repensar.  
   
 

### 00:26:18

   
**Mirella Rodrigues:** Угу.  
**Aurelio Saraiva:** Então, eu, por exemplo, eu posso pegar uma visão essa similar que eu que eu apresentei para vocês aqui, né, de como construir essa estrutura de dados, tá? a gente passar criar essas estruturas de dado a partir do componente plataforma e mudar o que existe hoje consignado novo, né? É, usando essa estrutura nova, ou seja, a gente padroniza ela em si. Ou seja, eu criei uma eu criei um, de certa forma um, um template de boas práticas e de padronização que a gente vai levar agora, beleza?  
**Mirella Rodrigues:** S  
**Aurelio Saraiva:** Levar isso agora para alto. Agora, quando eu vou fortalecer para para vamos reescrever alto, né? Eu não só tenho de benefício para de plataforma, como eu tenho todo o benefício do ecossistema analítico. Pré pronto já. Ou seja, o tempo para eu construir talvez a funil lá em alto, né, diferente de benefício, talvez seja 20%, né, eh, e não eh, sei lá, eh, um tempo gigantesco. Por quê? porque eu já tenho uma parte de de estrutura já criada, né, e padronizado, né, assim, eh, assim, teria teria alguns ajustes na plataforma de consegnado, tá?  
   
 

### 00:27:19

   
**Leandro Mendes Ferreira:** Así.  
**Aurelio Saraiva:** A gente tem pontos ali que eu tô ajustando, ajustando ali, né, pra gente amarrar todas essas pontas aqui, tá? Pra gente usar como referência e usar como como betark, né? e para fortalecer a gente cada vez mais com uma estrutura padronizada, né, e sair dessa caos que a gente tá aí de dados, né, e de serviços.  
**Mirella Rodrigues:** Aí eu eu vou compartilhar de novo aqui para tirar outra dúvida contigo que a cabeça tá explodindo aqui, né, com um monte de coisa assim. É genial se a gente conseguisse ter o core centralizado, né, o low application, person, asset, etc e tal.  
**Aurelio Saraiva:** Угу.  
**Mirella Rodrigues:** Hoje, quando a gente olha, por exemplo, aqui para originação, processo de de originação, a gente tá desenhando os dados de leads do ATC para ser independente das origens, né? Sabendo que auto home benefícios vão vir no mesmo lugar, é perfeito, né? que seria a tabela que você mostrou ali de low application, a LEP com a ID da simulação, da política do preço, e aí aqui dentro de crédito, eu teria uma outra grande que seria o ID do Birô, que  
**Aurelio Saraiva:** Угу.  
**Mirella Rodrigues:** foi consultado da proposta, a gente conseguiria fazer esses esses links.  
   
 

### 00:28:40

   
**Mirella Rodrigues:** Analiticamente é necessário às vezes analisar individualmente cada grupinho de dados assim, ó, para saber, por exemplo, a eficiência do processo de preço.  
**Aurelio Saraiva:** Угуm.  
**Mirella Rodrigues:** Então o preço eu vejo lead, não lead, eu vejo exatamente como você falou, uma low application, um tabelão daquele deveria resolver no máximo uma outra variação, mas para outros contextos como crédito e portó a gente não entrou, eu tô com dificuldade de de entender um uma estrutura única que tenha tudo, sabe?  
**Aurelio Saraiva:** Угуm.  
**Mirella Rodrigues:** Principalmente porque lead já me quebra saber que onde que eu vou pegar o detalhe da préq, porque isso precisam saber, não só o ID do préq, sabe? Ter o ter o o o que que foi, quais foram os segmentos que foram excluídos da primeira entrada no processo da de funil.  
**Aurelio Saraiva:** Угу.  
**Mirella Rodrigues:** Eh, por isso analisar exatamente quem não entrou, não só o que deu certo, o que virou leite, o que virou proposta, o que virou. Então eles olham pro nível de detalhe que aí eu eu queria que fossem uma, duas, três, 10 tabelas só, mas aí hoje o nível de complexidade que a galera analisa o dado exige que seja 60, porque tudo vira um nível de detalhe que não tá no sabe?  
   
 

### 00:29:59

   
**Mirella Rodrigues:** O préq foi o primeiro que eu pensei, mas quando a gente fala em ainda em originação, a gente não falou de acquisition, mas hoje dois grandes grupos aqui de dados é parcerias e canais, eles precisam de um nível de detalhe para entrar nisso daqui que eu não sei se uma tabela só de aquisição resolveria grandes fatos os grandes fatos acontecendo em uma só única tabela, né?  
**Aurelio Saraiva:** É, se acho que a gente pode também ter às vezes ter tabelas eh auxiliares com alguns contextos específicos, sabe? Mas ehum. Sim. Eu acho que assim eh acho acho que no geral no geral todos eh existe existe contextos macros, né, que são iguais para todos os produtos.  
**Mirella Rodrigues:** Legal.  
**Aurelio Saraiva:** Então, talvez assim, a gente foca nesses contextos macros, né, e depois a gente vai na especificação de cada detalhe, né, beleza? Se eu tenho que criar alguma coisa de parceria, né, com canal de marca separada, vou criar uma eh uma complementação ali, né, de específica, né, mas o mais importante é é trabalhar, né, qual que é eh qual que é o posto de partida, tá? Pode partida para chegar em qualquer proposta é Long Application. Só quero saber um lead, né?  
   
 

### 00:31:07

   
**Aurelio Saraiva:** A partir da Long Application, a partir da Long Application você chega em dados, né?  
**Mirella Rodrigues:** Você vai ter ali, você vai ter o vendedor, o consultor, o parceiro, canal, tudo ali vinculado.  
**Aurelio Saraiva:** Então a dá para Sim, sim. Hoje dentro a gente tem um parceiro, por exemplo, já tem o parceiro de auto fim, né?  
**Mirella Rodrigues:** Não.  
**Aurelio Saraiva:** Tá lá dentro, né? Ou já tem o parceiro BTB também, tá salvo lá dentro. Consultor não tem ainda, tá? Mas a gente tá olhando lá por tour para pra parte de carterização agora que autofim tá saindo se esforço. Então isso vai para dentro de longation também, qual que é o vendedor, né? E não só isso, né? A gente vai ter também na a step, né? Se aquela step foi finalizada por qual consultor, né? No caso da etapa da esteira, ou seja, então você que quem que é o consultor que atendeu aquela pessoa naquele momento ali, né?  
**Leandro Mendes Ferreira:** Cara, eu eu acho sensacional e eu acho que é uma ideia que a gente pode replicar essa ideia de persons e assets para tudo, qualquer coisa.  
   
 

### 00:32:03

   
**Leandro Mendes Ferreira:** E aí isso deriva, você meso falou assim, isso parece muito uma ideia no nível transnacional de uma grande fato. E aí você ter as fatas principais lá no nível mais detalhado, no grão mais granular possível. E aí a partir desses grãos mais granulares, a gente começa a construir uma constelação.  
**Mirella Rodrigues:** Ja.  
**Leandro Mendes Ferreira:** E aí se a gente fizesse esses fatos nesse jeito e aí posterior as outras informações como dimensões, a gente consegue resolver inclusive até histórico com diversão, dimensão de modificação lenta, umas coisas assim que a gente ficou hoje, eu  
**Aurelio Saraiva:** Eu  
**Leandro Mendes Ferreira:** e a Cátia meia hora discutindo. Então, cara, se se a gente conseguisse fazer pegar o impulso.  
**Aurelio Saraiva:** não sei o que que é modificação lenta, não, tá?  
**Mirella Rodrigues:** Oi,  
**Leandro Mendes Ferreira:** É, não, mas aí não, mas é uma uma ideia mais analítica, porque imagina assim, hoje você fez um empréstimo, Orell, você mora, o seu dado de de residência hoje é Espanha, mas por algum motivo você vai morar na  
**Aurelio Saraiva:** Eu não sei o que que é modificação lenta para mim. Modificação. Кака  
**Leandro Mendes Ferreira:** França daqui a do anos e fez um novo empréstimo, certo?  
   
 

### 00:33:14

   
**Leandro Mendes Ferreira:** Se eu tenho uma tabela só de específica com seu dado de residência e eu faço a modificação nela, eu perco o histórico.  
**Mirella Rodrigues:** Ok.  
**Leandro Mendes Ferreira:** Porque quando você fez o primeiro histórico lá em o primeiro empréstimo lá em 2000, você morava na Espanha, só que hoje em 2025 você mora na França.  
**Aurelio Saraiva:** Uhum.  
**Leandro Mendes Ferreira:** Então se eu se eu simplesmente alterar isso, eu não consigo ver.  
**Aurelio Saraiva:** Eh, então é isso, isso a gente tem rastreabilidade, tá lend assim, isso tá dentro de long, tá?  
**Leandro Mendes Ferreira:** Sim. E aí?  
**Aurelio Saraiva:** Isso tá, isso tá dentro da long. Então assim, a Long application tem versão, a cada alteração dela, tá? Eu tenho eu tenho versão sendo salva emitindo, emitindo evento ali, né? E salvando um banco de dados. Tá?  
**Leandro Mendes Ferreira:** Iso.  
**Aurelio Saraiva:** E aí, né, eh, eu também dentro da application, qual que é a versão da Personal daquele momento? Ou seja, né, olha, qual que é o status da person análise de crédito, qual que é o status da P no momento que eu fiz biometria, qual que é o status da P no momento que ass contrato, né?  
   
 

### 00:34:10

   
**Aurelio Saraiva:** Tá tudo e a gente tem ali a gente, eu não sei como é que vocês conseguiriam consumir isso aí e criar uma estrutura de dados, mas essas informações estão nesse serviço, inclusive, tá?  
**Leandro Mendes Ferreira:** Exato. Então, e a gente consegue ver isso que a gente grava o fato ali, ó. Ah, você fez tal coisa naquele momento, você tava nessa dimensão. Posteriormente a gente, se você alterar a gente grava também o próximo fato, mostrando qual de qual dimensão você tava. Isso é, isso daria um fôlego muito grande pra gente e daria assim uma estrutura muito forte para eh crescer futuramente e não só resolver o problema que a gente tem hoje das das eh melhorias e alterações do banco  
**Aurelio Saraiva:** Mhm.  
**Leandro Mendes Ferreira:** de dados, mas também dos produtos de dados que a gente tem aqui. Então assim, a você alteram, dado que tem tudo um asset e a estrutura muito próxima, impactaria muito menos as as alterações e as evoluções que tem no banco de dados.  
**Aurelio Saraiva:** Sì. Qual? Qual?  
**Mirella Rodrigues:** Hoje você hoje você vê canais, por exemplo, Aurélio, fazendo parte ali da aplicação deition, a parte toda de segmentação de cliente, campanha e etc e tal, é o mundo à parte ou dentro de Aition também?  
   
 

### 00:35:21

   
**Aurelio Saraiva:** Sim, cara. Ele faz parte de aquisition. Sim. Eh, eu acho que para mim é um mundo à parte, tá? Eu não sei, eu acho que a gente deve consumir essas informações, talvez, não sei, direto do Facebook, do Google Ads, não sei.  
**Mirella Rodrigues:** campanhas aqui eu acho que a gente teria de fato um domínio de dados  
**Aurelio Saraiva:** Eh, eu não não sei, né? Eu sei, eu sei a partir do momento que chega no nosso nosso leitad form, né, eu tenho a informação, né, agora como é que eu segmentei o público, um mar aberto para chegar ali, eh, eh, quase certeza que tá nas suas ferramentas de CRM, né? Aí não sei como é que tá.  
**Mirella Rodrigues:** de marketing mais apartado mesmo de que de fato é é mais apartado. Eh, essa aplicação de Acquisition, ela já existe assim, ela já ela existe, mas hoje ela já tá no estado da arte que ela vai, vocês estão redesenhando ela também.  
**Aurelio Saraiva:** Não, ela não está não está no estado da arte, tá? Eh, eu acho que assim, ela tem alguma algumas mudanças que a gente precisa fazer dentro, principalmente eh, que a gente tava falando de tirar os dados de PII, de pessoas e de veículo, né, e levar isso para person,  
   
 

### 00:36:27

   
**Mirella Rodrigues:** Угу.  
**Aurelio Saraiva:** tá? Para que eh eu reduzir esse overlap de informação, né, e eu fazer só vínculos de edit, tá? Aí eu me aproximo um pouco mais daquelas tabelas que eu comentei ali, tá, né? Ou seja, eu não tenho acquisition com o nome da pessoa, né? Eu tenho aquisí com adit personal e os dados de pessoa para matar outra.  
**Mirella Rodrigues:** Так. Hoje, de alguma forma a gente na sorte não tá tão diferente do que você trouxe na sorte mesmo, porque a gente não tinha essa visibilidade. Eh, talvez a parte L application, a gente a gente não fez nada ainda do domínio de originação, a gente chama de originação, né? Seria um application.  
**Aurelio Saraiva:** Mhm.  
**Mirella Rodrigues:** E aí agora com certeza a gente vai fazer na estrutura do que você trouxe usando L application como exemplo para já ter uma grande tabela centralizadora de todos os etapas, status e steps de um lead. Eh, exato.  
**Kauann Henrique De Oliveira:** E é legal, né, Mick? A gente tá com o caso de fazer a funil de benefícios lá pra galera. Eles já criaram, eles mesmos consumindo de várias tabelas, só que agora a gente tem que trazer para cá porque tem que deixar um padrão e ter tipo o local de leads de qualquer coisa, né, que a gente for consumir propostas.  
   
 

### 00:37:54

   
**Kauann Henrique De Oliveira:** Isso que você mostrou da L application é exatamente que a gente precisava com as etapinhas e tudo ali. O Comand Center de alto também que era um caso que não tinha as etapas. A L application resolveria isso no futuro, né?  
**Mirella Rodrigues:** Nossa, meu Deus, como resolveria Ja.  
**Aurelio Saraiva:** Uhum.  
**Kauann Henrique De Oliveira:** Так.  
**Aurelio Saraiva:** É. E aí, eh, e aí, B? Outro, eu acho que tem um time bom aí de no caso da funil de consignado, tá? Porque eh eu acho que esse redesenho de como estruturar dados, esse produtor de dados, assim, começando por consignado, é o melhor caminho que a gente tem hoje, tá? Porque assim, a gente não criou muita coisa ali ainda, tá? Não existe tanta coisa amarrada que nem existe auto home, né? Ou até no concei e já dá para construir nessa nova estrutura como referência. Claro, vai ter ajustes aí nesse feito, sabe? E tem coisas que talvez a gente descubra ali, olha, a gente não tá salvando a step XPTO de um application, tá? Mas aí beleza, a gente vai lá e eh resolve esse ponto aí, né?  
   
 

### 00:38:54

   
**Aurelio Saraiva:** E a gente vai azeitando esse esse comportamento e criando talvez esses componentes mais diagnósticos. Beleza? Olha aí quando auto começar a migrar, olha só, preciso que vocês eh estruture os dados ou estruture os eventos dessa forma aqui vinculada a Zis. você faz isso, automaticamente, tá na tá tá tá na tá no naquela mesma estrutura de dados, tá? Que vai ser consumindo, ou seja, não tem muito retrabalho ali de criar um produto de dado novo, né?  
**Leandro Mendes Ferreira:** M.  
**Aurelio Saraiva:** Então eu acho que tem algumas oportunidades interessantes aí de tains aí com consignadores que ele cresça, né?  
**Mirella Rodrigues:** Ai, feito.  
**Aurelio Saraiva:** consumindo dados, inclusive de locais que não precisam, estruturas de dados, eh, sabe, usando os malditos DMSD da  
**Mirella Rodrigues:** Me tira uma dúvida. É tal qual Long Application tá aqui pro step de originação. Servicing é a aplicação de lá de portfólio. É servção, sabe?  
**Aurelio Saraiva:** eh, long, tá? Plom. Plom é quando o contrato é originado, tá? E ele é pago, ah, a gente cria um registro na estrutura de Luon, tá?  
   
 

### 00:40:03

   
**Aurelio Saraiva:** É, isso só ela tá service, tá? Eh, service tem o histórico de pagamento, fluxo de parcelas, tem eh se foi pago, não foi pago, se foi exedido, não foi cedido o contrato, tá? Mas o contrato em si, a o empréstimo tá dentro de luta.  
**Mirella Rodrigues:** Tá bom.  
**Aurelio Saraiva:** Service é uma é um serviço eh que ajuda a compor glow, né?  
**Katia Nakamura:** Aproveitando que você falou um pouco disso, ele chega em service depois do pagamento, do pagamento pro cliente. Só que no caso de home, se eu não me engano, às vezes esse pagamento atrasa, né? Demora e aí já começa o o cliente já começa a ser cobrado. Sabe isso para home tem uma diferença?  
**Aurelio Saraiva:** Eh, home tem uma diferença porque eles não estão passando pela BSP ainda, né? Eles não pass ele vem automaticamente só a partir do momento que foi pago, tá?  
**Katia Nakamura:** Eh entendi.  
**Aurelio Saraiva:** Home, eh, se eu não me engano, eu acho que é a CHPA, não, 3PA, sei lá, tem um outro bancarizador lá que faz pagamento, tá? Não é a BSP, quer dizer, não é que paga, né?  
   
 

### 00:41:15

   
**Aurelio Saraiva:** Não é a gente, né?  
**Katia Nakamura:** Daí no caso de home, então ele aparece em service mesmo antes.  
**Aurelio Saraiva:** Aparece isso. A partir do momento que foi assinado o contrato já aparece em service, tá?  
**Katia Nakamura:** Ah, tá bom.  
**Aurelio Saraiva:** Tá. aparecem sempre ali que aí é que ali eu acho que home home é um pouco mais completo porque eh se eu não me engano pagamento só acontece depois que eu averi eh no cartório de imóveis que acreditas agora  
**Katia Nakamura:** Угуm.  
**Aurelio Saraiva:** é fundiária, sei lá eh sei lá eh lá, né? Então tem um time aí assim como acontece com financiamento, né? Então o imóvel primeiro passa ser de acreditas para depois ela pagar a pessoa, né? Então, talvez tenha um time diferente, tá? Mas assim, tem conversas, tá? Eh, tem conversas aí da gente começar enviar contratos para lá de pagamento, tá? Inclusive de consignado e outras estruturas, tá? É, é, tem conversas, tá?  
**Mirella Rodrigues:** pagamento.  
**Aurelio Saraiva:** Não tem nada definido, tá? Só para você saber.  
   
 

### 00:42:18

   
**Katia Nakamura:** Tá, mas aí então para consignado também passa por BSP, então vai ser só depois de pagamento.  
**Aurelio Saraiva:** Só depois de pagamento. Isso.  
**Katia Nakamura:** Só arrume aqui sessão. Obrigada. No.  
**Mirella Rodrigues:** Me tira uma dúvida, eh, para marketing eu entro no futuro. Acho que mais o Zanon vai me ajudar bastante, né, com esses dados mais de marketing, dados corporativos de comunicação, tá tá com Zanon, né? Não tá contigo, né?  
**Aurelio Saraiva:** Corporativo. Tá com os anúncios.  
**Mirella Rodrigues:** as plataformas de communication, tal, tá?  
**Aurelio Saraiva:** Isso.  
**Mirella Rodrigues:** Tá bom. Aqui vai ter porque eu entendo que o o que eu entendo é que talvez o que a gente tenha que refletir na nossa modelagem de dados é não ter de fato milhões de caixinhas, talvez menos caixinhas ou ter uma caixinha de menos caixinhas de fatos do que que acontece de fato e ter outras tabelas adjacentes de fato com de fato, ó, eh com as dimensões ou os detalhamentos do que a gente precisa. Então, eu tenho muito medo quando a gente fala de ter uma tabela centralizadora, porque a dor do negócio não analisa da mesma forma em todos os cantos.  
   
 

### 00:43:20

   
**Mirella Rodrigues:** Então, por exemplo, resolve o  
**Leandro Mendes Ferreira:** Mas mas meu eu eu concordo com você, mas a gente resolve o pareto, entendeu? a gente resolve 80%. E aí isso já já dá um gás e aí a gente começa a atacar o que é a exceção. Eu eu acho melhor do que a gente pensa hoje muito fragmentado para resolver problemas de cada um, sabe? Eu acho que a gente é aquela ideia da gente plataformizar e depois a gente faz o faz o artesanal ali para resolver dores específicos.  
**Mirella Rodrigues:** Ô, ô, Aurélio, eu sei que o seu desenho que você mostrou ele era só um, talvez um esboço para nossa reunião, mas você pode mandar ou um print dele ou compartilhar que ele tá isso?  
**Aurelio Saraiva:** Mas assim, eu vou mandar o link do Miro aqui, se vocês quiserem.  
**Mirella Rodrigues:** Daí eu dou uma um bizinho lá, porque eu acho que isso vai ser muito esclarecedor. Eh, a plataforma de Acquisition, ela tá não, perfeito.  
**Aurelio Saraiva:** Tem tem outras coisas nesse Miro aí, tá? Não se pega ali. Tem desenho de arquitetura de referência de de em si, tá? Mas tem olhar legal.  
**Mirella Rodrigues:** Eu eu vou atentar esse pedacinho que eu queria muito usar ali como como exemplo do que a gente tem que fazer aqui no futuro.  
   
 

### 00:44:41

   
**Aurelio Saraiva:** Eh, e aí, né, eh, eu acho que tem outras coisas que a gente pode se aproveitar cada vez mais aqui, tá? Eh, ver como é que a gente padroniza as referências que existem, tá, entre alguns componentes em si, tá? O que que eu quero dizer com isso, tá? Eh, eu acho que facilitaria muito para para vocês construir produtos de dados, né, se a gente normalizasse algumas coisas, tá? Vamos supor, política eh, política de pret, tá?  
**Mirella Rodrigues:** Sem dúvida.  
**Aurelio Saraiva:** Como é que eu chego na política de pruto mandando lead aquis mandal application quando eu vou lá em service eu mando, sei lá, o outro ID aleatório qualquer. Chega lá em home, eu mando uma outra ID. Aí se eu tô na mesma etapa da esteira, por exemplo, na mesma esteira de produto, no começo eu mando eh láped, no metade eu mando LD, no final eu mando, sei lá. Aí vira uma bagunça.  
**Mirella Rodrigues:** Vira.  
**Aurelio Saraiva:** Você aí como é que vocês vão construir uma visão clara para poder chegar na tela informação? Então, eh, eu acho que a gente pode, eh, trabalhar junto para tentar normalizar algumas coisas nesse sentido.  
   
 

### 00:45:45

   
**Aurelio Saraiva:** Então, se a gente vê aqui, olha, a gente precisa mudar a forma, talvez como os produtos estão alimentando esses dados aqui, tá? Esses dados básicos, estruturas compartilhadas, né? Então, p\*\*\*, vamos lá ver com o produto como é com com produto como é que a gente resolve esse problema para só usar o mesmo tipo de referenciador para eu conseguir fazer um link rápido entre as tabelas aqui e não ser um negócio diferente para cada produto. Então, a gente pode trocar algumas ideias com relação a isso, tá?  
**Mirella Rodrigues:** Ótimo. Ótimo. Eh, é uma plataforma só também, tal qual Loan e tem vários seres.  
**Aurelio Saraiva:** Sim, sim.  
**Mirella Rodrigues:** É.  
**Aurelio Saraiva:** é uma única plataforma. Eh, o mediator deve est no banado de vocês.  
**Mirella Rodrigues:** Ah, é o mediator aqui, tem razão. Tá bom. Tá bom. Nossa, a cabeça tá tá explodindo agora porque eu eu acho que a gente precisa fazer alguns exercícios aqui. Nossa, mas muito legal esse canal ter sido aberto, porque a gente vai te chamar muito, Aurélio, assim, eh, na medida da sua ajuda, possível, porque falou, falou.  
**Aurelio Saraiva:** Não, não. Vamos sim, a gente conversa aí, vai trocando mais ideias.  
   
 

### A transcrição foi encerrada após 00:47:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr