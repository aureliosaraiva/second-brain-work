# ð Observações  

 4 de mar. de 2026

## Contract Overview Tecnico

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com)

Anexos [Contract Overview Tecnico](https://www.google.com/calendar/event?eid=NTZmdTBmNHZpaHBsMWVpdTVlMDJvaGxmZjRfMjAyNjAzMDRUMTcwMDAwWiBhdXJlbGlvLnNhcmFpdmFAY3JlZGl0YXMuY29tLmJy) 

Registros da reunião [Transcrição](?tab=t.f245fxmh45b8) 

  

### Resumo

Aurelio Saraiva e Natan Rodrigues De Oliveira revisaram a integração de contratos, com Aurelio Saraiva solicitando que a criação de novos contratos utilize predominantemente dados da \`L application\` (\`LAAP\`) para garantir a padronização e segurança, evitando o recebimento de dados sensíveis diretamente no *payload* do \`POST contracts\`. Eles também identificaram a necessidade de automatizar a geração da documentação Open API, e Natan Rodrigues De Oliveira apresentou o desafio de remodelar o domínio para suportar o conceito de CCB mãe para múltiplos produtos, sobre o qual Aurelio Saraiva sugeriu que a vigência fosse gerenciada via banco de dados e prazo. Aurelio Saraiva insistiu que o *endpoint* do contrato deve ser construído para a nova arquitetura baseada na \`LAAP\` e não pode ser ligado em produção no formato atual, e se comprometeu a enviar links de referência para automação de Open API.

### Detalhes

  - **Visão Geral da Integração de Contratos**: Aurelio Saraiva solicitou uma revisão da integração para criação de novos contratos usando apenas o \`L application\` no modelo. Natan Rodrigues De Oliveira compartilhou a tela para revisar o \*endpoint\* \`POST contracts\`, que atualmente recebe parâmetros como canal, produto, origem (incluindo \`LAAP\` e versão) e \`Finances Terms\` ([00:00:00](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.v34d0zv0gqii)).
  - **Ajuste na Documentação da API (Open API)**: Foi identificado que a documentação Open API não estava atualizada, o que causava um descasamento com a implementação atual. Aurelio Saraiva sugeriu que Natan Rodrigues De Oliveira considerasse a automatização da geração da documentação Open API para evitar desatualizações futuras e se comprometeu a enviar um link de uma aplicação que já realiza essa automação como referência ([00:02:35](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.u8t56gnmval0)).
  - **Revisão da Estrutura do Payload para Criação de Contratos**: Aurelio Saraiva solicitou a visualização do payload completo do \`POST contracts\` para examinar os campos e a estrutura ([00:02:35](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.u8t56gnmval0)). O payload atual incluía a seção \`Origin\` (com \`LAAP\` e versão), \`Finition Terms\` (com informações de \*pricing\*), informações de produto e desembolso (incluindo conta bancária), \`Underwriting\` (com IDs de plataforma, \`docs ids\` e políticas aplicadas) e \`Evidences\` (com \`biid\` e \*consents\*) ([00:03:24](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.k45a152aqczb)).
  - **\*\*Necessidade de Centralização de Dados na \`L application\`\*\***: Aurelio Saraiva argumentou que a maioria dos dados no payload, como condições da proposta, produto, data de requisição, tipo de operação e informações de desembolso (incluindo conta bancária), já deveriam vir da \`LAAP\`. Eles enfatizaram que a recepção de dados sensíveis, como conta bancária, diretamente no payload do contrato pode ser um risco de segurança, uma vez que a \`LAAP\` já contém essas informações validadas com políticas e participantes ([00:05:15](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.ddijljoxonsu)).
  - **\*\*Padronização da Arquitetura e Uso da \`L application\`\*\***: Aurelio Saraiva instruiu que o \*endpoint\* do contrato deve ser construído para funcionar com a nova arquitetura, usando a \`LAAP\` como fonte primária de dados, para evitar a criação de múltiplas variações e customizações por produto ([00:07:02](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.tck06xhvb3u6)). A responsabilidade de garantir que todos os dados (Pessoa, Ativo, \`L application\`) estejam atualizados antes de chamar o serviço de contrato será da esteira que o invoca, não do serviço de contrato em si ([00:08:01](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.p9wo402c1tlr)).
  - **\*\*A \`L application\` como Fonte de Dados para Serviços Secundários\*\***: Ficou decidido que a \`LAAP\` deve ser suficiente para obter informações como biometria, documentos, e políticas. Ao receber apenas a \`LAAP\`, o serviço de contrato deve usar o \`Laped\` e o \`Person ID\` para acessar documentos e todas as políticas executadas ([00:09:02](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.3mm7pgdgtrwg)). Natan Rodrigues De Oliveira deve garantir que o máximo de informações possível seja obtido a partir da \`L application\`, tratando o recebimento via \`POST\` como último recurso para campos muito específicos (como consentimento ou template) ([00:10:06](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.3p23frhyhfre)) ([00:18:23](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.lninvj3amwno)).
  - **Modelagem de Domínio para Múltiplos Produtos (CCB Mãe)**: Natan Rodrigues De Oliveira apresentou a necessidade de remodelar o domínio para dar suporte ao conceito de CCB mãe para múltiplos produtos (como cartão e SCD), a fim de determinar se uma nova requisição deve gerar uma CCB mãe ou uma CCB filha de uma já existente ([00:18:23](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.lninvj3amwno)). Aurelio Saraiva discordou que a determinação de CCB mãe/filha devesse ser feita magicamente e sugeriu que a existência da CCB mãe deveria ser gerenciada e consultada no banco de dados, usando o prazo como critério de vigência ([00:19:42](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.sxbb2u7iv2ba)).
  - **CCB Mãe e a Preocupação com Garantia**: Aurelio Saraiva expressou preocupação com a utilização da garantia como critério para identificação de uma CCB mãe, especialmente devido ao comportamento da esteira legada de \*auto equity\*, onde o mesmo veículo pode gerar múltiplos \`asset IDs\` diferentes ([00:20:44](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.50gkz2ejr3xt)). Eles sugeriram que, para a esteira nova, a combinação de \`Person ID\` e \`Asset ID\` é mais confiável, mas para a transição do \*auto equity\* antigo, a verificação temporária pode precisar usar a placa ou chassi do carro ([00:23:34](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.tiuieljy2ye4)).
  - **Compromisso com a Nova Arquitetura na Produção**: Aurelio Saraiva insistiu que o \*endpoint\* não pode ser ligado em produção no formato atual, pois isso perpetuaria o problema de criar customizações para cada produto, impedindo que a equipe funcione como plataforma e transformando-os em resolvedores de pedidos ([00:25:28](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.vnvvn1vttkxf)). Natan Rodrigues De Oliveira concordou com a necessidade de realizar as alterações necessárias antes da implementação em produção ([00:26:09](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.90uxa1adqp96)).
  - **Próximos Passos e Compartilhamento de Informações**: Aurelio Saraiva se comprometeu a enviar os repositórios que demonstram a geração automática do Open API e o \`L application ID\` atualizado de consignado para referência. Eles reforçaram que, se algum campo estiver faltando na \`LAAP\`, deve-se abrir uma discussão no \*core component\* para decidir o armazenamento adequado, em vez de recebê-lo livremente via \*endpoint\* ([00:26:58](https://docs.google.com/document/d/1ZrSYWM-gjPr3XdLWPdoywTA4EokRzryJzLXA8uCtWcM/edit?ouid=108913238464406425154#heading=h.ctb72j1kajpr)).

### Próximas etapas sugeridas

  - Aurelio Saraiva enviará a Natan Rodrigues De Oliveira o repositório que contém o Open API automático, junto com o LAP ID atualizado de consignado para uso como referência.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1ndmj_06SJk7XINNN1wlDxIQOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## Contract Overview Tecnico - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, boa tarde,  
**Aurelio Saraiva:** Ei, boa tarde,  
**Natan Rodrigues De Oliveira:** Bom, aqui Aurélio, você comentou que queria ver a questão dos IDs, né?  
**Aurelio Saraiva:** É, eu queria eu queria primeiro dar uma uma passada na como é que tá a integração, tá? Do como que eu faço uma nova um novo contrato no modelo ali usando usando só application, né? Então queria dar uma passada no IPI, a gente entra nos IDs pelouros ali, né?  
**Natan Rodrigues De Oliveira:** Perfeito. Você prefere que a gente compartilhe a tela?  
**Aurelio Saraiva:** Pode ser sim, pode ser.  
**Natan Rodrigues De Oliveira:** Beleza. Vou mandar aqui então. Atualizar aqui. Todo o nosso código já tá em produção, então dá para usar am. Beleza, a gente começa. Bora ali pelo point contracts. Deixa eu só achar ele aqui. Contracts controller. Esse cara aqui. Vamos ter o post. Beleza. Eh, você quer ver contrato ou podemos seguir?  
   
 

### 00:01:39

   
**Aurelio Saraiva:** Isso. Eu queria eu queria ver o contrato ali quando a gente para receber a a L application,  
**Natan Rodrigues De Oliveira:** Beleza? Ó,  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** aqui aqui a gente recebe o canal que a gente que seria basicamente a BU, tá? O produto. Beleza? Aqui a gente tem um origem, tá? No origem a gente recebe tanto o aplication de que seria Lap quanto a versão. Esse cara aqui,  
**Aurelio Saraiva:** Tá, pode. Deixa eu ver.  
**Natan Rodrigues De Oliveira:** pera aí, voltar lá.  
**Aurelio Saraiva:** Fation term ali. Deixa eu ver. Volta, volta para entendeu?  
**Natan Rodrigues De Oliveira:** Tá,  
**Aurelio Saraiva:** Esse aí é,  
**Natan Rodrigues De Oliveira:** a gente isso  
**Aurelio Saraiva:** esse aí é o de criação.  
**Natan Rodrigues De Oliveira:** criação  
**Aurelio Saraiva:** Criação finition termin evidência.  
**Natan Rodrigues De Oliveira:** que entrar no financial  
**Aurelio Saraiva:** Eh, point que é esse aqui? Na deixa eu ver na é que o que tem  
**Natan Rodrigues De Oliveira:** é o post contracts.  
   
 

### 00:02:35

   
**Aurelio Saraiva:** na é o que o que tá no open pi não tá assim.  
**Natan Rodrigues De Oliveira:** Hum. É, a gente inclusive tem que atualizar, tá? É um, é um, é um  
**Aurelio Saraiva:** Tá. É,  
**Natan Rodrigues De Oliveira:** ponto  
**Aurelio Saraiva:** eu acho que já pode eh é importante colocar isso como uma uma atividade aí para ser automático, tá? Assim, eh assim, tem a gente tem vários serviços aí automático,  
**Natan Rodrigues De Oliveira:** boa.  
**Aurelio Saraiva:** tá? E é bom já eu posso depois mandar o link ali de uma aplicação que tá gerando automático, tá? Só pra gente não ficar descasado aqui,  
**Natan Rodrigues De Oliveira:** Tá,  
**Aurelio Saraiva:** porque é complicado aí, né? Tá bom.  
**Natan Rodrigues De Oliveira:** fechou. Ah, não, tá aqui.  
**Aurelio Saraiva:** Tá?  
**Natan Rodrigues De Oliveira:** Beleza.  
**Aurelio Saraiva:** Eh,  
**Natan Rodrigues De Oliveira:** Você quer entrar em mais algum detalhe do do  
**Aurelio Saraiva:** eh,  
**Natan Rodrigues De Oliveira:** contrato?  
**Aurelio Saraiva:** a gente consegue abrir o o payload dele? Você tem um payload completo? Se aí a gente precisa entrar o payload completo do  
   
 

### 00:03:24

   
**Natan Rodrigues De Oliveira:** Tem esse esse cara do poster?  
**Aurelio Saraiva:** post.  
**Natan Rodrigues De Oliveira:** Não, esse esse cara aqui mesmo. Não sei se Ah,  
**Maicon Barbosa Fiuza:** Oxe, mas será, mano?  
**Aurelio Saraiva:** É,  
**Natan Rodrigues De Oliveira:** perdão,  
**Aurelio Saraiva:** do é porque isso porque fica mais fácil pra gente olhar o campo e tal,  
**Natan Rodrigues De Oliveira:** perdão. Não tenho. Tenho sim.  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** Do Postman tá aqui. Tô abrindo aqui rapidão. Ah, eu vou ter aqui contracts create 2. Estamos aqui. Então, deixa eu aumentar a tela. Você vocês conseguem ver assim? Precisa de um zoom?  
**Maicon Barbosa Fiuza:** conseguisse deixar preto.  
**Aurelio Saraiva:** Ah, sim. Não consigo. Eu consigo ver  
**Natan Rodrigues De Oliveira:** Tá, fechou? Beleza. Então, eh, a gente tem mais ou menos essa estrutura,  
**Aurelio Saraiva:** aqui.  
**Natan Rodrigues De Oliveira:** a origem com a LAAP versão Finition terms aqui com informações de pricing, tá?  
   
 

### 00:04:17

   
**Natan Rodrigues De Oliveira:** Pricing ID, algumas outras coisas como data de requisição, informações do produto e informações do desembolso, né, conta, tal. Beleza? Nesse consolidation a gente coloca os IQs, né? Nesse caso a gente não vai ter IQ nessa primeira versão.  
**Aurelio Saraiva:** Mhm.  
**Natan Rodrigues De Oliveira:** No underwriting, a gente tá colocando ali basicamente IDs de plataformas pra gente bater. Então o CR a gente recebe uma lista de documentos. Então os docs ids vem aqui nesse momento, tá? E também a gente tem uma rede applied policies para quando a gente precisa de um ID de política para poder buscar alguma coisa nas evidências.  
**Aurelio Saraiva:** Tá. OK. Não, não.  
**Natan Rodrigues De Oliveira:** manda aí.  
**Aurelio Saraiva:** Po, pode terminar. Pode terminar.  
**Natan Rodrigues De Oliveira:** Nas evidências a gente só tem o biid, né, do biometrix e uns concentes aqui mandando IP e tudo mais.  
**Aurelio Saraiva:** Tá beleza. Eh, bom, eu acho que aqui eu acho que a gente tem algumas coisas que a gente teria que que ajudar. A gente não tem ninguém usando isso aqui ainda, né?  
   
 

### 00:05:15

   
**Natan Rodrigues De Oliveira:** Não, ainda  
**Aurelio Saraiva:** Tá? Eh, porque o que acontece, tá? Tudo a gente tudo deveria vir da LAP,  
**Natan Rodrigues De Oliveira:** não.  
**Aurelio Saraiva:** tá? Inclusive, quer ver? Sobe um pouquinho ali, OK? Condições da proposta. Isso tá na Lap. Lap tem o PR CDI, tem a data de request, a LAP tem o produto já. E qual que é o tipo de operação? Ela deveria ter essa informação.  
**Natan Rodrigues De Oliveira:** Mhm.  
**Aurelio Saraiva:** Ela tem informação do desembolso, qual que é a data e outras informações e ela tem o número da conta bancária. Então assim, aqui a gente eh a ideia é que a gente não receba os dados, inclusive de conta bancária nesse pelot. Por quê? porque eu posso interceptar no caminho durante o trânsito. Só que dentro da Lapa eu tenho a conta a conta bancária validada com a política,  
**Natan Rodrigues De Oliveira:** Так.  
**Aurelio Saraiva:** né? E e que o CPF bate com os participantes da operação, ou seja, eu tenho um uma série de controles.  
   
 

### 00:06:11

   
**Aurelio Saraiva:** Então, essas informações estão na LAP, a gente iria pegar da Lap ali, tá? Então assim,  
**Natan Rodrigues De Oliveira:** Угу.  
**Aurelio Saraiva:** e também não precisa saber o produto porque a LAP já sabe o produto e todas as derivações. Então isso inclusive eh torna também desnecessário o header lá do canal que vocês criaram ali.  
**Natan Rodrigues De Oliveira:** Sim,  
**Aurelio Saraiva:** Por quê?  
**Natan Rodrigues De Oliveira:** o chino,  
**Aurelio Saraiva:** Porque a porque a Lápis já sabe pro produto,  
**Natan Rodrigues De Oliveira:** né?  
**Aurelio Saraiva:** você já tem essa informação dentro ali,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** tá? Eh, deixa  
**Natan Rodrigues De Oliveira:** Deixa eu ver se eu tenho eh se eu tenho uma  
**Aurelio Saraiva:** eu  
**Natan Rodrigues De Oliveira:** um ID aqui, só pra gente ver essas informações. Ã aqui eh acabei de chamar lapin staging. Eh aqui de fato eu tenho um produto type.  
**Aurelio Saraiva:** Uhum.  
**Natan Rodrigues De Oliveira:** Consigo ver produto por aqui e essas informações de coláter. Beleza? as conditions que você comentou,  
**Aurelio Saraiva:** Uhum.  
**Natan Rodrigues De Oliveira:** né, de pricing.  
   
 

### 00:07:02

   
**Aurelio Saraiva:** Isso, as con estão aí, mas também eh é que essa essa lap aí que vocês pegaram é antiga, tá? Eu vou pegar uma lap, cara, é bom você pegar uma láp de benefícios, tá? É porque assim,  
**Natan Rodrigues De Oliveira:** benefícios,  
**Aurelio Saraiva:** se vocês pegar de autocket hoje,  
**Natan Rodrigues De Oliveira:** tá?  
**Aurelio Saraiva:** a de auto de de refim, né, ela tá, cara, eles não estão usando a LAP como deveria estar utilizando,  
**Natan Rodrigues De Oliveira:** Ah, então ah,  
**Aurelio Saraiva:** tá?  
**Natan Rodrigues De Oliveira:** então esse esse ind point que a gente tá tá tratando, então ele seria meio que uma uma V z0 para passar a esteira antiga  
**Aurelio Saraiva:** Isso. Mas aí eh o que eu o que eu tinha combinado com o pessoal é,  
**Natan Rodrigues De Oliveira:** aí.  
**Aurelio Saraiva:** cara, eh quando eles for, porque assim, vocês tem que fazer a a o end point, ele tem que funcionar para pela maneira correta da da nova arquitetura, tá? Como deveria ser.  
**Natan Rodrigues De Oliveira:** Aham.  
**Aurelio Saraiva:** E aí, eh, antes da nova esteira de autocet chamar o end point, eles vão ali e vão garantir que todos os dados da lapão, correto e manda para vocês, entendeu?  
   
 

### 00:08:01

   
**Natan Rodrigues De Oliveira:** mesmo. Eh,  
**Aurelio Saraiva:** Então assim,  
**Natan Rodrigues De Oliveira:** mesmo  
**Aurelio Saraiva:** no no último no último momento no último momento ele no último momento lá de mandar o contrato,  
**Natan Rodrigues De Oliveira:** tu  
**Aurelio Saraiva:** eles vão garantir que Person tá atualizado, asset tá atualizado, eh a e a low application tem todos os dados, né, antes de chamar o o contract,  
**Natan Rodrigues De Oliveira:** Mhm.  
**Aurelio Saraiva:** né, a responsabilidade é deles garantir isso aí, tá? Não a gente adaptar porque eles não estão fazendo eh eh a atualização dos dados, entendeu? para justamente porque senão a gente vai ter o seguinte, eu vou ter uma integração, eu já tenho um modelo de end pointado eh freestyle dentro do de contract, tá? Eu tenho um modelo que tá lá no payor,  
**Natan Rodrigues De Oliveira:** Sim.  
**Aurelio Saraiva:** que é outra customização. Aí eu criei um modelo baseado no autoect antigo e aí eu vou criar um outro modelo baseado no no autoec novo. Ou seja, né, a gente começou a criar variação pro produto, cara, em em alguns meses vocês não vão conseguir mais trabalhar se fazer customização para produto, tá?  
**Natan Rodrigues De Oliveira:** Perfeito.  
   
 

### 00:09:02

   
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** Então assim, acho que é isso. A gente precisa dar uma corrigida já aqui, cara, e comunicar as pessoas que precisam mudar na nas integrações, tá? que a gente precisa garantir que a que o contrato esteja realmente o contrato da API, né? Um contract de eh tem que tá do jeito que a gente espera que tem que tá, tá?  
**Natan Rodrigues De Oliveira:** Nesse caso, se a gente receber só lápis, já seria suficiente. Senti.  
**Aurelio Saraiva:** Só a lápis já seria suficiente, inclusive para pegar a biometria. Por quê? Porque eh pers da biometria validado, então vocês validam por lá.  
**Natan Rodrigues De Oliveira:** M.  
**Aurelio Saraiva:** A mesma coisa é document. Como é que vocês pegam o document da daquela operação? Vocês vão usar o laped, vocês vão bater na em document pelo LAPED, né? E e mais a person ID. Então vocês trazem lá todos os documentos daquela pessoa, tá? Políticas, todas as políticas eh deveriam ter o você deveriam  
**Natan Rodrigues De Oliveira:** Entendi.  
**Aurelio Saraiva:** conseguir carregar todas as políticas executadas, né?  
   
 

### 00:10:06

   
**Aurelio Saraiva:** né? Se vocês quiserem fazer o rastreamento só pelo pelo pelo longe adm. Então, pelo longation de vocês deveriam acessar todos os dados da plataforma, tudo que vocês precisam para consumir e validar tudo que precisam, tá claro? Eh, significa que tem tudo ali, cara. Não, nem tudo vai ter. Por exemplo, consentimento, cara. Consentimento a gente vai ter que coletar de alguma outra forma, não tá na na L application, né? Talvez tem alguma outra coisa que a gente precisa que é muito específico, né? Eh, de algum ponto,  
**Natan Rodrigues De Oliveira:** Угуm.  
**Aurelio Saraiva:** né? Ou por exemplo, ah, qual que é o template talvez, né, da da do contrato ou alguma variável extra específica do contrato, né? Mas eh o importante é que eh cara, o máximo de coisa que a gente puder, a gente deveria pegar a partir da longation. A partir da longation, eu tenho link para outras estruturas que eu deveria ser capaz de pegar pros dados, né? exceto aquisi tá como eu comentei hoje na na dele,  
**Natan Rodrigues De Oliveira:** Não,  
   
 

### 00:11:08

   
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** de boa. Eh, eh, tu tem alguma alguma lápid de benefícios pra gente dar uma olhada?  
**Aurelio Saraiva:** Eh, cara, deixa eu pegar aqui  
**Natan Rodrigues De Oliveira:** Beleza? E aí assim, eh, nessa, nessa lapos, onde as BU alimentar, né, com todas as informações necessárias, a gente também teria acesso a a a pessoas participantes daquele contrato, seja seja isser, seja beneficiário, eh, garantidor,  
**Aurelio Saraiva:** Sim, sim. Tá tudo lá assim dentro.  
**Natan Rodrigues De Oliveira:** tudo, tudo isso.  
**Aurelio Saraiva:** Eu posso ter várias ali e eu tenho a discriminação de quem que é o quem que é o principal, quem que é tá entrando só para comporrenda, quem que é também é coproprietário daquele bem, né? Isso daria lá dentro da da Lap também,  
**Natan Rodrigues De Oliveira:** Beleza,  
**Aurelio Saraiva:** tá? Isso. O que o que a LAAP não tem,  
**Natan Rodrigues De Oliveira:** fechou.  
**Aurelio Saraiva:** tá? Eh, eh, é a estrutura de consignado, por exemplo, qual que é a empresa da pessoa, qual que é o salário dela ali,  
   
 

### 00:12:10

   
**Natan Rodrigues De Oliveira:** Sim. Tá.  
**Aurelio Saraiva:** assim,  
**Natan Rodrigues De Oliveira:** Isso aí Eh  
**Aurelio Saraiva:** envolvendo data prévia, que aí a gente vai ter que resolver outro ponto, né? Eh, a gente vai resolver e vai e vai resolver esse ponto também, tá? Então, conseguado a gente deveria matar também aquele empo de salário antigo lá, sabe,  
**Natan Rodrigues De Oliveira:** Aham.  
**Aurelio Saraiva:** que tem customizado e passar via longe também,  
**Natan Rodrigues De Oliveira:** Aham.  
**Aurelio Saraiva:** tá?  
**Natan Rodrigues De Oliveira:** Beleza. Eu só não tô achando aqui qual que é a operação. Por exemplo, aqui tá falando que é auto refim, mas eu não sei se é first low. Bom, claro que iso é só tem um principal, então sei que é first low,  
**Aurelio Saraiva:** Isso, o first low não,  
**Natan Rodrigues De Oliveira:** né?  
**Aurelio Saraiva:** não tem, tá? Eu vou, a gente vai precisar criar. Então, por isso que a gente tem que pegar alguns pontos aqui que a gente precisa eh talvez evoluir com alguns campos que vocês  
**Natan Rodrigues De Oliveira:** Tá  
**Aurelio Saraiva:** precisam, sabe?  
**Natan Rodrigues De Oliveira:** bem.  
   
 

### 00:12:51

   
**Aurelio Saraiva:** E não às vezes receber essa informação via pelo né? O produto deveria informar isso na L application,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Aurelio Saraiva:** tá? Deixa eu ver aqui só. Ah.  
**Natan Rodrigues De Oliveira:** E aí, Marco e Renato, se vocês tiverem sentindo falta de alguma informação, que pra gente também é importante,  
**Maicon Barbosa Fiuza:** Beleza.  
**Renata Dias Batista:** Beleza.  
**Natan Rodrigues De Oliveira:** É o que que eu tinha falado? A a operação se é first low, se é top, se é top, refinitivo, eh, políticas, né?  
**Aurelio Saraiva:** M.  
**Natan Rodrigues De Oliveira:** Para autoecut e fertilor, a gente não bate em uma política, mas para benefícios a gente bate em duas, que é a política de contrato e proposta para pegar informações do PJ, informações de seguros  
**Maicon Barbosa Fiuza:** Так.  
**Natan Rodrigues De Oliveira:** também.  
**Aurelio Saraiva:** Bom, tem lá que eu ver aqui só, só um pouquinho. Eu tô pedindo para alguém aqui.  
**Natan Rodrigues De Oliveira:** Não, tipo,  
**Aurelio Saraiva:** Vamos lá.  
**Natan Rodrigues De Oliveira:** você pode passar depois também, tá, Aurélio? A gente pode ver isso assim.  
   
 

### 00:14:40

   
**Aurelio Saraiva:** Não, beleza. Já mandei a mensagem aqui. Aí eu recebendo já já mand tá eh aí que tá,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Aurelio Saraiva:** provavelmente a gente tem que identificar eh por exemplo, a operação, tá? O tipo de operação que tá sendo feito, se é first law ou se é outro outra informação, tá? Eh,  
**Natan Rodrigues De Oliveira:** Угуm.  
**Aurelio Saraiva:** isso provavelmente isso vai tá dentro das condições do da proposta, tá? Porque a gente vai vai tá é não tem não tem ainda, tá? A gente vai ter que criar ali,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** tá sendo feito na outra frente lá de reestruturação,  
**Natan Rodrigues De Oliveira:** Perfecto.  
**Aurelio Saraiva:** porque vocês vão ter que receber qual é o tipo de operação para saber o que que vocês vão fazer, né? Se é desembolso, tipo, é um top, se é uma alteração de data de vencimento, uma assinatura de contrato, né? Se eu tô quitando o contrato anterior e criando o novo eh do cliente, né? Porque nem sempre nem sempre porque eu tô quitando um contrato novo, né?  
   
 

### 00:15:31

   
**Aurelio Saraiva:** e não tem eh gêno contrato, é um first law, né? Então eu posso só tá tipo uma um modelo baseado em Q interno, né?  
**Natan Rodrigues De Oliveira:** Sim,  
**Aurelio Saraiva:** Então vocês precisam dessa dessas informações aí,  
**Natan Rodrigues De Oliveira:** boa.  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** E informações tanto tanto de políticas, né? Por exemplo, em em consignado, a gente bate um monte de política. Informações de seguro. No caso de consignado, a gente pega o seguro pela política, mas eu não sei como é que seria o seguro de auto equity, se se existir, né?  
**Aurelio Saraiva:** Se existir,  
**Natan Rodrigues De Oliveira:** Seguro de cartão,  
**Aurelio Saraiva:** provavmente vai ser via Se existir,  
**Natan Rodrigues De Oliveira:** home equity.  
**Aurelio Saraiva:** eu acho que vai ser via política também, tá?  
**Natan Rodrigues De Oliveira:** política,  
**Aurelio Saraiva:** Eh,  
**Natan Rodrigues De Oliveira:** tá?  
**Aurelio Saraiva:** vai ser via política também, tá?  
**Natan Rodrigues De Oliveira:** E aí, eh, vocês estão pensando em colocar essas políticas lá na Lap?  
**Aurelio Saraiva:** Então, eh, teoricamente a gente não precisa executar, pegar, botar na láp, né? porque eu consigo bater na decisão, né,  
   
 

### 00:16:24

   
**Natan Rodrigues De Oliveira:** Ah,  
**Aurelio Saraiva:** pelo alá pedir e retornar o à política, né? Então, o que vocês só vão ter que fazer do lado de vocês, né? É fazer um depar às vezes, né? Eh,  
**Natan Rodrigues De Oliveira:** então  
**Aurelio Saraiva:** ou a gente vê uma forma de padronizar isso depois também, que é a nomenclatura, né? Como é que vocês analisam ali, porque lá vai tá aprovado já, né? Tá,  
**Natan Rodrigues De Oliveira:** Porque porque tem uma outra política que a gente executa, a gente não só consulta como executa. Deixa eu lembrar aqui. Eh, update aqui. Eh, depois de pegar as informações nas plataformas, eu envio, a gente tem que tirar esse cara aqui, esses domain event aqui. Aqui a gente a gente executa uma política aqui que é a política de consignado paraa assinatura.  
**Aurelio Saraiva:** Isso aqui é uma antes da para poder garantir a estatura assinado, né? Por exemplo, se da biometria, a biometria foi finalizada,  
**Natan Rodrigues De Oliveira:** É,  
**Aurelio Saraiva:** todas as validações foram feitas,  
**Natan Rodrigues De Oliveira:** é.  
   
 

### 00:17:25

   
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** Aí a gente monta um request. Deixa eu ver o que que a gente precisa nesse request. Esse external ID é lap. Policy. Policy ID eu pegaria pela lap. Contract to metadata. Esse aqui é o contrato mesmo, não? Beleza. Beleza.  
**Aurelio Saraiva:** É, mas aí que tá o eu acho que a gente tem que eh eh, por exemplo, a gente tem que trazer trazer, por exemplo, que a LAP é a premissa para todos os dados, tá? Então, primeira coisa,  
**Natan Rodrigues De Oliveira:** Aham.  
**Aurelio Saraiva:** essa é a premissa, tá?  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** Aí é com base na Lap eu vou montar meus processos internos dentro de contract,  
**Maicon Barbosa Fiuza:** Так.  
**Aurelio Saraiva:** tá? Quear contrato, processoatura, rodar política e o que mais for necessário aí, tá? Ah, identifiquei que alguma coisa eu não consigo pegar via LAP, tá? Por exemplo, ah, tá faltando um campo na LAP, tá faltando um campo lá em tal local, né?  
   
 

### 00:18:23

   
**Aurelio Saraiva:** Que que a gente faz? Então, a gente tem que discutir esse campo que que tá faltando aqui. Vamos criar na LAAP ou vamos receber isso externamente? ele é possível ser eh parametrizável, né? Eh, ou é algo muito específico daquele daquele contexto? Não, que é melhor eu receber isso via post mesmo com ali, né? Eh, como vocês estão tão propondo, tá? Então, assim, a o primeiro o primeiro mindset tem que ser,  
**Natan Rodrigues De Oliveira:** Tá first.  
**Maicon Barbosa Fiuza:** Всё.  
**Aurelio Saraiva:** cara, eu tenho que pegar tudo isso a partir da lap first, tá?  
**Natan Rodrigues De Oliveira:** Tá.  
**Aurelio Saraiva:** E aí eu gostei de ser eh e aí o último recurso eu receber isso via via post,  
**Natan Rodrigues De Oliveira:** Beleza?  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** E aí só tem um outro ponto que eu queria colocar aqui rapidão, que é a questão desse eh de uma de uma nova modelagem do nosso domínio por conta de multiprodutos. Rapidinho, vou abrir aqui contela atual.  
**Aurelio Saraiva:** Claro. Ja.  
**Natan Rodrigues De Oliveira:** É o seguinte, por conta do cartão, ô Aurélio, e principalmente paraa BSP, né, tanto a parte de contratos que é fintec quanto a parte da SCD, a gente vai ter uma remodelagem do nosso domínio para conseguir abarcar a CCB mãe,  
   
 

### 00:19:42

   
**Natan Rodrigues De Oliveira:** né, o conceito de CCB mãe. E aí essa CCB mãe, a gente tá conversando ali com produtos, com a Gabi, com Marguiles. Eh, aparentemente a gente chegou numa primeira hipótese que parece funcionar pra gente. Então, a gente conseguiria identificar a CCB mãe pela person, pela garantia e pelo prazo que ela tem. A gente ainda tá discutindo eh o que que vai ser esse prazo, né? Mas aí só pensando assim no no futuro, eu recebo uma, se eu receber só uma láp e uma versão, eh, beleza, eu consigo pegar a pessoa e o asset, eu consigo ver se ela já tem uma CCB mãe para criar uma CCB filha, né? Porque o o que qual que é o ponto aqui? a gente decidir se essa requisição que tá entrando tem que virar uma CCB mãe ou se ela tem que ser uma CCB filha de uma CCB mãe já existente.  
**Aurelio Saraiva:** É, eu acho que eh o ponto É, eh, não, não, minha visão, tá? Não pode ser magicamente assim, não, tá? Eh, para mim, eh, deveria tá sendo salvo no banco de dados aí, cara.  
   
 

### 00:20:44

   
**Aurelio Saraiva:** Olha só, existe uma CCB mãe para esse para essa para essa pessoa aqui, né?  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** E aí usar a informação que vocês têm dentro de contract para gerenciar isso, né? Claro.  
**Natan Rodrigues De Oliveira:** Entendi.  
**Aurelio Saraiva:** E aí sim, olhar o prazo para saber se eh se o prazo tá vencido ou não, né? Tá, mas eu acho que eu eu não olharia pela pela garantia,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** tá? Aí beleza. Aí depois a gente pode conversar com Marguiles, né? E e a Gabi, né? Pela garantia.  
**Natan Rodrigues De Oliveira:** M.  
**Aurelio Saraiva:** Por quê? Eh, porque a a CCB mãe ela é eh eu entendo que eu poderia ter vários produtos. Se eu quiser ter conernado, eu vou ter um novo contrato aí.  
**Natan Rodrigues De Oliveira:** Sim.  
**Aurelio Saraiva:** Eu eu não deveria ter uma CCB filha só eh em cima da CCB mãe  
**Natan Rodrigues De Oliveira:** É,  
**Aurelio Saraiva:** ali?  
**Natan Rodrigues De Oliveira:** se for se for consignado, por exemplo, eh se eu tenho um carro, eu não,  
   
 

### 00:21:37

   
**Aurelio Saraiva:** É.  
**Natan Rodrigues De Oliveira:** então eh eh aí nesse caso, como como a garantia de féri que é o salário, aí seria mãe  
**Aurelio Saraiva:** Uhum. Então, eh, e aí que que eu tenho essa dúvida, porque eu imaginava que a CCB mãe fosse por pessoa, né? Eh, ou seja, eu tenho uma CCB de propósito geral, né? E aí eu poderia estar ali,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Aurelio Saraiva:** mas aí é uma é uma questão de negócio mesmo, tá? Ali a galera tem que decidir.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** Mas assim, para mim parece faz sentido, tá? O único ponto aqui é a garantia, tá? Eh, person, a gente tem o ID de person, então você consegue vincular e associar e ter essa certeza. Agora, a garantia, eh,  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** a garantia ela é duvidosa, duvidosa, principalmente como a gente tá falando do autoet antigo, tá?  
**Natan Rodrigues De Oliveira:** Eita, como  
**Aurelio Saraiva:** O auto antigo,  
**Natan Rodrigues De Oliveira:** assim?  
**Aurelio Saraiva:** eh, se o mesmo veículo entrar dentro da esteira e 10 vezes, ele vai criar 10 ass diferente.  
   
 

### 00:22:44

   
**Aurelio Saraiva:** Ou seja, eu vou ter 10 de asset diferente,  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** Так.  
**Aurelio Saraiva:** mesmo que seja o mesmo carro com a mesma placa, com cara tudo igual. Se ele fizer 10 simulações, vai ser o mesmo assets. Então, quando você chegar ali, por exemplo, na no processo para gerar o contrato, o primeiro contrato, ele vai gerar, beleza? Pon as aí dois meses depois a pessoa fez um topup e você tem que saber se faz uma CCB filha ou uma CCB mãe. Vai chegar um asset diferente e aí eu vou aí ele vai olhar, p\*\*\*,  
**Natan Rodrigues De Oliveira:** Aham,  
**Aurelio Saraiva:** não tenho peça, é outro asset, é outra CCBM,  
**Natan Rodrigues De Oliveira:** entendi,  
**Aurelio Saraiva:** tá?  
**Natan Rodrigues De Oliveira:** entendi.  
**Aurelio Saraiva:** Eh, então tem esse esse ponto de complicômetro aqui, tá? O novo autoecto ali tem uma tem um fixo,  
**Natan Rodrigues De Oliveira:** Так.  
**Aurelio Saraiva:** tá? Ou seja, é o mesmo ass independente da quantas vezes ele entrou na esteira, tá? Então, funcionaria pro novo, paraa nova esteira,  
   
 

### 00:23:34

   
**Natan Rodrigues De Oliveira:** Угуm.  
**Aurelio Saraiva:** mas não funcionaria para pra esteira atual de autoect, tá? é um problema, eh, cara, eh, mais ou menos, tá? Também eh porque o produto de cartão ele tá sendo criado eh na esteira antiga, né? Porque eles estão eles estão validando, mas não é onde ele vai evoluir, tá? O produto novo de cartão, ele vai evoluir na esteira nova de autoec,  
**Natan Rodrigues De Oliveira:** Sim,  
**Aurelio Saraiva:** que é essa que a gente tá trabalhando. Então,  
**Natan Rodrigues De Oliveira:** perfeito.  
**Aurelio Saraiva:** se eu usar isso como premissa, funciona na esteira, na esteira nova. Então, talvez é durante o processo de transição da esteira antiga que eles estão fazendo esses testes de cartão, eh, essa verificação de pers com a garantia tenha que ser eh um pouco customizada, talvez, pela placa do carro, fazer a combinação da placa do carro ou uma ou o número do renovando do veículo  
**Natan Rodrigues De Oliveira:** e chassi. É chassi Renato lá.  
**Aurelio Saraiva:** ou eh alguma coisa do do gênero aí, tá? Eh, isso, mas aí que tá,  
   
 

### 00:24:34

   
**Natan Rodrigues De Oliveira:** Tá  
**Aurelio Saraiva:** isso deveria ser temporário só para pra esteira atual.  
**Natan Rodrigues De Oliveira:** antigo.  
**Aurelio Saraiva:** Se vocês forem analisar para esteira nova,  
**Natan Rodrigues De Oliveira:** Sim,  
**Aurelio Saraiva:** então o ideal é vocês analisar personal ID e as cad, porque aí sim, aí vocês conseguem garantir essa esse prazo aí.  
**Natan Rodrigues De Oliveira:** perfeito.  
**Aurelio Saraiva:** Claro, aí depois vocês olham o prazo, né, para ver se o contrato ainda tá vigente, né?  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** Tá, o prazo ali, tá? Eh, o ideal era seria eh vocês consultar o prazo talvez lá em no long, né? Vê se não tem dívida ainda, né? Mas não sei. Aí tem que dar uma olhada. Não tem muita informação sobre  
**Natan Rodrigues De Oliveira:** Não, beleza.  
**Aurelio Saraiva:** isso,  
**Natan Rodrigues De Oliveira:** Isso aqui eu vou eu vou levar para pra galera de produtos ali. É um é um ponto  
**Aurelio Saraiva:** né? Talvez tenha que pensar numa uma estrutura de verificação de se tem CCB mãe diferente,  
**Natan Rodrigues De Oliveira:** importante.  
**Aurelio Saraiva:** né?  
   
 

### 00:25:28

   
**Aurelio Saraiva:** Se for esteira antiga um jeito, se for esteira nova outro. Eh, e assim vai,  
**Natan Rodrigues De Oliveira:** Beleza. Ah,  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** aí, Aurélio, só uma última pergunta. é esperado que a gente já suba nessa nova arquitetura para agora. A gente não pode subir,  
**Aurelio Saraiva:** Sim,  
**Natan Rodrigues De Oliveira:** não pode ligar esse ponto de produção eh desse jeito.  
**Aurelio Saraiva:** sim. Não, não pode, tá? Por quê? Porque senão é aquilo que eu comentei com vocês,  
**Natan Rodrigues De Oliveira:** Beleza?  
**Aurelio Saraiva:** tá? A gente tem o point freestyle lá. Aí a gente tem o point de salário.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Aurelio Saraiva:** Aí a gente tem o criou esse point aí para pro autoect legado, né? Eh,  
**Maicon Barbosa Fiuza:** Так.  
**Aurelio Saraiva:** e aí a gente vai ter que criar um quarto pro pro Auto novo. Então assim, eh, aí que tá, vai chegar no momento que vocês não vão conseguir dar mais manutenção das coisas,  
   
 

### 00:26:09

   
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** porque é só fazendo eh pastel aí de ajuste de esteira para cada produto,  
**Natan Rodrigues De Oliveira:** Fechou,  
**Aurelio Saraiva:** tá? Aí vocês não vão ser plataforma,  
**Natan Rodrigues De Oliveira:** cara.  
**Aurelio Saraiva:** né? Vocês vão ser um tirador de pedidos,  
**Natan Rodrigues De Oliveira:** Exatamente. Fechou. Fechou. Beleza. Gente, vocês têm alguma pergunta?  
**Aurelio Saraiva:** tá?  
**Natan Rodrigues De Oliveira:** Michael Renato?  
**Maicon Barbosa Fiuza:** Ah. Não, tranquilo. Acho que a dúvida que tava também é essa daí que tu perguntou se já alterava agora, então ia ter que esperar a alteração para subir, mas tá tudo certo.  
**Aurelio Saraiva:** Eu  
**Natan Rodrigues De Oliveira:** Fechou. E aí, Aurélio? A Renata, perdão.  
**Renata Dias Batista:** Não é que sai falar por enquanto não.  
**Natan Rodrigues De Oliveira:** Beleza, Aurélio. Só um uma pergunta. Eh, você colocou você colocou essa agenda recorrente? É isso mesmo?  
   
 

### 00:26:58

   
**Aurelio Saraiva:** coloquei recorrente.  
**Natan Rodrigues De Oliveira:** É.  
**Aurelio Saraiva:** Ah, não, é que eu copiei o invite do da, né, que já tinha todo mundo ali.  
**Natan Rodrigues De Oliveira:** Ah,  
**Aurelio Saraiva:** E aí deve ter ido automático,  
**Natan Rodrigues De Oliveira:** não,  
**Aurelio Saraiva:** não é? Era só hoje, tá? Vou cancelar  
**Natan Rodrigues De Oliveira:** tá, fechou. Fechou. Beleza. Acho que é isso. Então, gente.  
**Aurelio Saraiva:** ali.  
**Natan Rodrigues De Oliveira:** Eh, anotei os pontos aqui que a gente precisa alterar. E aí, eh, se você conseguir me mandar os repositórios que tem o open API automático, seria massa.  
**Aurelio Saraiva:** Tá, eu vou,  
**Natan Rodrigues De Oliveira:** A gente replica aqui do nosso lado também.  
**Aurelio Saraiva:** beleza, eu vou mandar o repositório que tem um open OpenPi automático e vou mandar também o do o Slap ID ali de consignado. Então, atualizado,  
**Natan Rodrigues De Oliveira:** Ja.  
**Aurelio Saraiva:** tá? Aí vocês usam ele como referência,  
**Natan Rodrigues De Oliveira:** F.  
**Aurelio Saraiva:** tá? Mas é aquele ponto, tá? Primeira coisa, vocês vão tentar eh ver se tem as coisas em LAAP. Se não tiver, cara, abre uma trad lá no core component lá que a gente tem ali, né? E aí vamos discutir onde que a gente deveria armazenar esse campo aí, né? Antes de receber ele livre livre no no end point, né? Porque talvez ele já esteja sendo mapeado para ser colocado. Só não foi colocado porque a gente tá evoluindo ainda, tá bom?  
   
 

### A transcrição foi encerrada após 00:28:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr