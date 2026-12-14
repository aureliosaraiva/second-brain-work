# ð Observações  

 31 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMzFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.z6b6wnjnd6ed) 

  

### Resumo

A equipe de tecnologia discutiu a necessidade de automação na identificação de documentos e debateu a complexidade da integração de um novo produto com o sistema existente, enquanto revisava o progresso das atividades individuais para a nova esteira do Autoequity.  
  
**Automação e Identificação de Documentos**  
A equipe identificou que o sistema atual só verifica a autenticidade do documento, exigindo um produto adicional para a identificação do tipo (renda ou residência) para evitar a análise manual. Foi decidido que a automação completa da identificação do documento é crucial a longo prazo, mas pode ser implementada via uma etapa "back to back" para minimizar mudanças imediatas no front-end.  
  
**Formalização e Zona Cinzenta**  
Discutiu-se que, apesar de ir contra o foco em autoatendimento, a "Gray Zone" (análise manual) na formalização será mantida inicialmente devido ao baixo volume de usuários, replicando um modelo anterior. O time de Formalização esperava apenas um componente para anexar comprovantes para análise manual no início.  
  
**Progresso Técnico e Estrutura Épica**  
O progresso técnico incluiu a finalização do campo LAP ID e a movimentação da atividade de monitores da CAF para code review, enquanto foi levantada a questão do uso de webview pela equipe de Reestruturação. A equipe concordou em criar um novo épico/iniciativa para ajustes e evoluções de produtos, em vez de usar o épico genérico “Suporte para Tudo”.

### Detalhes

  - **Verificação de Autenticidade de Documentos e Desafios de Identificação**: Gustavo Akira Uekita observou que o sistema da Caixa só verifica a autenticidade de um documento, e não se é comprovante de renda ou residência, um processo que é feito via API. A identificação do tipo de documento exigiria a contratação de um produto adicional da fornecedora, cuja validação deve ser feita em conjunto com a área de fraude e risco, incluindo testes para garantir o atendimento aos requisitos de segurança ([00:00:00](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.w7egzro6yzk7)) ([00:04:13](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.4gh1tsbl5ct8)). A equipe concorda que não é viável confiar no cliente para enviar o documento correto, pois isso não se alinha com a necessidade de automação de uma "startup" e aumentaria os custos e a necessidade de verificação manual ([00:05:27](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.g3rgfdmhgtcf)).
  - **Necessidade de Identificação Específica de Documentos**: Guilherme Malinski confirmou, após conversar com Aurélio, que a equipe não precisa identificar o tipo exato de documento (ex: conta de luz ou extrato bancário), bastando identificar se é um comprovante de renda ou de residência ([00:03:17](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.grjxp6g3obz)). A identificação precisa é importante para a esteira e para garantir que o cliente está enviando o documento correto, evitando derivar a análise para a "Gray Zone" (zona de análise manual) ([00:07:58](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.66hv55gmbroe)). A automação completa da identificação do documento (tipo de documento) dependeria da contratação e integração de um novo produto ([00:08:57](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.doxf8bxjtttq)).
  - **Análise Manual ("Gray Zone") na Formalização**: Erika Miwa Takahama e outros membros discutiram que, embora a análise manual (Gray Zone) em formalização vá contra o objetivo de focar em autoatendimento, ela ainda ocorre em diversos produtos ([00:06:25](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.ewrx69epnhma)). Guilherme Malinski explicou que, na nova arquitetura, o volume inicial de usuários será baixo e haverá uma "Gray Zone" para formalização, onde pessoas farão a validação dos documentos até que a automação seja plena, replicando um modelo usado anteriormente em Autoequity ([00:07:04](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.rzu3udxa7qve)). O Guilherme Malinski mencionou que a área de formalização nem esperava uma automação avançada inicialmente, apenas um componente para anexar o comprovante para análise da mesa ([00:07:58](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.66hv55gmbroe)).
  - **Proposta para Integração do Novo Produto de Identificação**: A equipe considerou que, embora a integração do novo produto para identificação do tipo de documento implique uma grande mudança (troca de \*end point\* e um novo formato de integração), ela é necessária a longo prazo ([00:08:57](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.doxf8bxjtttq)). Uma alternativa discutida por Luiz Morais é adicionar um passo "back to back" para confirmação do tipo de documento, aproveitando a estrutura de hoje, o que causaria uma mudança mínima nas integrações da equipe e nenhuma alteração no \*front\* ou na experiência do usuário ([00:09:59](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.nbhopdg8374a)). O Gustavo Akira Uekita concordou que isso seria feito no \*back to back\* e não impactaria a BU ([00:10:59](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.26w6alu0fd8u)).
  - **Atualização de Progresso de Thiago Lobo Da Silva (Monitores da CAF e Metadados)**: Thiago Lobo Da Silva informou que a atividade de monitores da CAF está em \*staging\* e \*code review\*, e eles já criaram um JSON para o \*dashboard\* com as métricas. No entanto, a tarefa de implementar a chamada para salvar \*metadata content document\* (OCR) foi identificada como sendo do time de Componentes, e Gabriel já subiu um \*Pull Request\* sobre isso, levando ao cancelamento do cartão de Thiago Lobo Da Silva e à busca por uma nova atividade ([00:12:07](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.e50vb8rb26wk)).
  - **Atualização de Progresso de Luiz Morais (LAP ID e Microservice Toolkit)**: Luiz Morais finalizou a atividade de adicionar o campo do LAP ID em documentoscopia, que já está aprovada, e eles providenciarão o \*deploy\*. Eles também pegaram a atividade do \*Microservice Toolkit\* para atualizar as chamadas, gastando tempo com a configuração do ambiente, mas esperam finalizá-la até o final do dia, sem impedimentos atuais ([00:14:26](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.xxnutm24coqp)).
  - **Progresso de Guilherme Malinski (Primeira Versão) e de Gustavo Akira Uekita (Configurações)**: Guilherme Malinski conseguiu iniciar a atividade da primeira versão e está aguardando o feedback de Vitinho sobre a viabilidade e custo da contratação do novo produto, que é visto como a provável V1 ([00:15:54](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.olkfwk2w7s9g)). Gustavo Akira Uekita atualizou as anotações de tipo de produto no \*catalog infra\* e finalizou os PRs de \*Autoequity\* na nova esteira, mas falta a configuração final de biometria no Flexmi, após o qual eles liberarão para o time de Orquestração ([00:17:11](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.637a22xg4lcb)).
  - **Questões de Interface do Usuário (Ícone de Fluxo) e Tela de Introdução**: Erika Miwa Takahama criou uma \*task\* para abordar a remoção do ícone do fluxo de biometria na nova esteira de \*Autoequity\*, levantando a questão de se o time deveria puxar essa mudança, pois a remoção do ícone pode impactar o Orquestrador ([00:18:36](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.q1yinwg541t6)) ([00:20:32](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.ti5z1x188tnz)). Gustavo Akira Uekita e Erika Miwa Takahama discutiram que a tela de introdução pode ser da equipe de Trust ou da BU, dependendo de cada BU, e é necessário confirmar se a nova esteira de Orquestração puxará a tela de Trust ([00:19:41](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.o7r165n9fs2d)).
  - **Discussão sobre o Uso do Épico "Suporte para Tudo"**: Gustavo Akira Uekita questionou o uso do épico "Suporte para Tudo" para atividades que são melhorias ou adição de novas funcionalidades, como a melhoria do LAP ou a \*task\* de Erika Miwa Takahama, e não suporte direto ([00:21:29](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.ui0hwlf6d4ps)). Henrique Luiz Sousa sugeriu abrir uma iniciativa ou "Quick Win" para os ajustes e evoluções dos produtos de Trust para as V1 e V2 do \*Autoequity\*, que são necessários para a nova esteira, em vez de categorizá-los como suporte ([00:22:40](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.f4sxr98ilx6w)). Guilherme Malinski se comprometeu a verificar com o pessoal de PPMA como criar o novo épico/iniciativa ([00:23:47](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.i3q8j6nnyjml)).
  - **Integração com Reestruturação e o Problema da Webview**: Gustavo Akira Uekita mencionou que a equipe de Reestruturação da TOP fará uma integração com Trust (biometria e documentoscopia) via \*webview\* ([00:24:44](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.nofrb0jnr17e)). Gustavo Akira Uekita alertou que o \*webview\* é o maior índice de erros, mesmo após o \*upgrade\* para a V2 do Serasa, e é altamente desencorajado pelo time de Trust e pelo time de App. A sugestão é apresentar a ideia de usar \*Custom Tabs\* como alternativa, o que performaria melhor no aplicativo ([00:25:56](https://docs.google.com/document/d/1O_mf-PkPAgsrcJtY2ZE5CojILWKO-MG4m-zM9lBXAvg/edit?ouid=108913238464406425154#heading=h.gfy566nj2yhh)).

### Próximas etapas sugeridas

  - \[Gustavo Akira Uekita\] Avaliar Identificação: Coordenar com time de Fraude para definir próximos passos do produto de identificação de documento.
  - \[Vitinho\] Analisar Produto: Verificar viabilidade, custo, funcionamento do novo produto de identificação de documento.
  - \[Guilherme Malinski\] Criar Iniciativa: Consultar equipe de PPMA sobre o processo correto para criar nova iniciativa ou épico para ajustes V1 e V2.
  - \[Luiz Morais\] Aplicar PR: Realizar o merge da pull request aprovada para acionar campo LAP ID em documentoscopia.
  - \[Gustavo Akira Uekita\] Confirmar Tela: Perguntar a Renan ou Mateus Alcuba se nova esteira de orquestrador usará tela de introdução interna.
  - \[Henrique Luiz Sousa\] Discutir Integração: Falar com equipe de reestruturação (Valéria) para entender nova esteira e sugerir uso de custom tabs para melhor performance.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1PFKUBy-xIf5j3ZDWSIzDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 31 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Pá, bom dia, Thaago.  
**Thiago Lobo Da Silva:** Bom dia. Tudo bem?  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** Já vi seu per. Provei lá.  
**Thiago Lobo Da Silva:** show. Obrigado.  
**Gustavo Akira Uekita:** Al.  
**Thiago Lobo Da Silva:** Bom dia, Luiz.  
**Luiz Morais:** За  
**Gustavo Akira Uekita:** Nossa, eu tava ontem, eu tava vendo as coisas da Caixa. Ela não identifica se é comprovante de renda ou residência. Ela só verifica autenticidade.  
**Luiz Morais:** Isso até API.  
**Gustavo Akira Uekita:** Isso  
**Luiz Morais:** Hum. Só se é válido, se é se é fraudado, se é essas coisas,  
**Gustavo Akira Uekita:** é, ele só vem verifica a autenticidade,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** né? que é a verificação se aquilo é um documento autêntico, se não tem fraude em cima daquele documento.  
**Luiz Morais:** E aí como é que faz? Dá para não vai dar para fazer automaticamente? Não. A Sim.  
**Gustavo Akira Uekita:** A identificação, eu conversei com eles ontem, eles têm um produto para isso, mas eu mandei pra fralte, falei assim, ó, falei com o Henrique, falei com o Guilherme, aí eu aí vamos ver com fraude lá como a gente vai  
   
 

### 00:02:19

   
**Guilherme Malinski:** M.  
**Erika Miwa Takahama:** Bom  
**Gustavo Akira Uekita:** seguir. Bom dia, Érica. Bom dia, Guilherme.  
**Erika Miwa Takahama:** dia,  
**Gustavo Akira Uekita:** Tô só te dando problema, né, Guilherme?  
**Guilherme Malinski:** Mais um.  
**Gustavo Akira Uekita:** Não, relaxa.  
**Guilherme Malinski:** Surgiu mais um ou não?  
**Gustavo Akira Uekita:** Não, não, relaxa,  
**Guilherme Malinski:** Ainda não.  
**Gustavo Akira Uekita:** relaxa. É só o de ontem  
**Guilherme Malinski:** Ah, não.  
**Gustavo Akira Uekita:** mesmo.  
**Guilherme Malinski:** Então de boa. Se for esses daí tá de  
**Gustavo Akira Uekita:** Tá tranquilo.  
**Guilherme Malinski:** boa.  
**Luiz Morais:** falar em Guilherme.  
**Gustavo Akira Uekita:** conversaram com conseguiu conversar com  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** fraude  
**Guilherme Malinski:** Do quê? Eu falei tanta coisa ontem,  
**Gustavo Akira Uekita:** sobre sobre a  
**Guilherme Malinski:** agora não lembro.  
**Gustavo Akira Uekita:** certa calo mais  
**Guilherme Malinski:** Do quê? Dá certo.  
**Gustavo Akira Uekita:** do da questão de identificação se é um comprovante rencia  
**Luiz Morais:** M.  
**Guilherme Malinski:** Eu não mandei lá no canal lá.  
   
 

### 00:03:17

   
**Thiago Lobo Da Silva:** Ah.  
**Guilherme Malinski:** Acho que não. Ver.  
**Gustavo Akira Uekita:** Cara, tem tanta até aconteceu tanta coisa ontem que também não sei  
**Luiz Morais:** E Guilherme trabalha em quantas squads? C. Lá no PL só ouvi falar de Guilherme aqui. Ai, Guilherme vai ali. Guilherme aqui.  
**Guilherme Malinski:** Pior que é, mano. Eu tô, eu tô na de alto ainda, né? Tô fazendo algumas coisas lá ainda. Eu tô em três só por enquanto. Quer ver, ó? Ah, não, mano, eu não enviei, galera. Foi mal. Faltou enviar agora. Já que eu vou falar, não vou precisar enviar. Eh, não precisa,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** tá? A gente não precisa identificar se é conta de luz, se é conta de TV, se é conta de internet, se é um olerite, um extrato bancário. A gente não precisa fazer isso, tá? Eu falei com Aurélio lá também na agenda depois dessa daí de risco e ele confirmou,  
**Gustavo Akira Uekita:** M.  
   
 

### 00:04:13

   
**Guilherme Malinski:** né, que pra gente só se a gente identificar se é renda ou uma residência pra gente serve, tá ali para salvar em documents, porque nenhuma outra BU vai usar tipo tão específico assim a a tabulação do documento ali,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** Beleza. Eh, então só fica a questão de que a gente vai ter como a gente vai identificar o documento, né?  
**Guilherme Malinski:** Isso que acerta não tem, né,  
**Gustavo Akira Uekita:** Porque eh pelo pelo produto que a gente tem contratado  
**Guilherme Malinski:** essa coisa aí.  
**Gustavo Akira Uekita:** hoje, a gente só faz a questão de verificação de autenticidade, né? A gente verifica se o documento é autêntico ou não.  
**Guilherme Malinski:** Uhum.  
**Gustavo Akira Uekita:** Se é um comprovante de renda, se é um comprovante de residência, tanto faz. a gente verifica sua autenticidade. Aí o pessoal da certa falou que tem outro produto, produto novo, que faz essa identificação. Porém, isso é uma conversa com fraude, por causa que eles têm que validar o produto, fazer a parte de verificação, se atende as nossas requisitos de segurança, além do que a gente também teria que testar.  
**Luiz Morais:** Eu  
   
 

### 00:05:27

   
**Gustavo Akira Uekita:** Mas uma uma dúvida minha é se não tiver como fazer a identificação do do documento, né? Se a gente tiver que confiar que o cliente não nos sacaneou,  
**Luiz Morais:** eu eu acho que não dá para confiar não, né? Porque não dá.  
**Gustavo Akira Uekita:** não dá. Isso realmente não dá.  
**Luiz Morais:** Nós somos startup.  
**Gustavo Akira Uekita:** teria que passar por  
**Luiz Morais:** É, aqui é startup, tem que fazer coisa automática, né? Não dá para mandar pra mesa também individualmente.  
**Gustavo Akira Uekita:** mesa,  
**Luiz Morais:** Ali, não tem como confiar no cliente,  
**Thiago Lobo Da Silva:** Ne.  
**Luiz Morais:** é outra coisa no enviado.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** gente,  
**Guilherme Malinski:** O f\*\*\* é tipo assim, eh, é, é o que o Luiz falou, sabe? O problema da gente confiar é que a gente vai agora com um novo portal de operações, esse monte de coisa que a gente vai tá fazendo, dá daria pra gente ver lá no portal de operações, sabe? se o cliente tá enviando outra coisa no lugar da renda, no lugar da residência, porque tá visível lá em algum momento, sabe? nas caixinhas que a gente vai ter que fazer depois lá para ele visualizar o  
   
 

### 00:06:25

   
**Luiz Morais:** Mas esse seria um cheque humano, eh,  
**Guilherme Malinski:** documento.  
**Luiz Morais:** Guilherme, eh,  
**Guilherme Malinski:** É mais ou menos  
**Luiz Morais:** agora um cheque humano não combina muito com startup, né? Pode aumentar o custo,  
**Guilherme Malinski:** isso.  
**Luiz Morais:** aumenta o custo,  
**Gustavo Akira Uekita:** Na verdade a mãe tá C também.  
**Luiz Morais:** tudo. É, aumentou ele aumenta o custo, aumenta tudo.  
**Erika Miwa Takahama:** Mas esse é um ponto que acontece hoje assim manual, né,  
**Luiz Morais:** Mas só Grezone,  
**Erika Miwa Takahama:** Gu?  
**Luiz Morais:** só Grezone,  
**Erika Miwa Takahama:** O formalização,  
**Luiz Morais:** né?  
**Erika Miwa Takahama:** não, acho que todo mundo,  
**Guilherme Malinski:** Não,  
**Thiago Lobo Da Silva:** Todo mundo passa pela  
**Luiz Morais:** Todo mundo.  
**Guilherme Malinski:** rende residência todo mundo hoje.  
**Erika Miwa Takahama:** todo mundo é é f\*\*\*  
**Thiago Lobo Da Silva:** manual.  
**Guilherme Malinski:** E  
**Erika Miwa Takahama:** que desalinha com acho que com o nosso objetivo futuro de focar sempre em alto serviço,  
**Luiz Morais:** É.  
**Guilherme Malinski:** aí,  
**Erika Miwa Takahama:** né? É esse que é f\*\*\*, mas acontece hoje assim,  
**Luiz Morais:** É.  
**Erika Miwa Takahama:** vai ser vai ficar o mesmo.  
   
 

### 00:07:04

   
**Thiago Lobo Da Silva:** Mas, mas todo o produto passa pela manual,  
**Guilherme Malinski:** hoje em Autocit,  
**Thiago Lobo Da Silva:** todo.  
**Guilherme Malinski:** quando o cara não é isento de renda, residência e até vistoria, tem que passar por alguém manual, hein? Para validar, sabe? Aí eles batem lá.  
**Luiz Morais:** até benefícios, até o consignado do trabalhador.  
**Thiago Lobo Da Silva:** Não, esse não.  
**Gustavo Akira Uekita:** Não,  
**Thiago Lobo Da Silva:** Esse  
**Gustavo Akira Uekita:** esse é automático.  
**Guilherme Malinski:** Açou.  
**Thiago Lobo Da Silva:** automático.  
**Gustavo Akira Uekita:** Esse é 100% automático.  
**Erika Miwa Takahama:** Mas eu nem sei se eles pedem comprovante de residência,  
**Gustavo Akira Uekita:** Não.  
**Erika Miwa Takahama:** não, né?  
**Guilherme Malinski:** Só que é assim, tipo, o ponto que eu trouxe é que eh como vai passar pouca gente  
**Thiago Lobo Da Silva:** Да.  
**Guilherme Malinski:** no primeiro momento na nova arquitetura, porque é um volume bem baixo para começar a testar, testar as novas features, para começar a pensar em ligar, nesse meio período vai ter sim uma gorizone lá para formalização, que é para eles meio que baterem o olho, ver se tá tudo certo.  
**Gustavo Akira Uekita:** Угу.  
   
 

### 00:07:58

   
**Guilherme Malinski:** é meio que um validador, né? O goleiro. Eles vão ser o goleiro lá do portal de operações em algum momento, tá? Até que em algum momento não exista mais um goleiro precisar ficar validando isso, sabe? Tipo, isso a gente fez lá em Autoecity por anos, aí chegou o perfil ouro lá, acabou, sabe? Não precisa mais. Então meio que a gente vai ter sim a o fornecedor validando esse documento, só que se não tiver como a gente identificar o documento, é bem problemático pra nossa esteira, sabe? E aí a forma da gente garantir se o cliente tá enviando a coisa certa ou não é por lá, sabe? Só que é f\*\*\*, né? Imagina, eu vou ter que derivar tudo até quando, né? Até eu contratar o novo forne, o novo produto, porque daí seria essa diretiva, né? A gente faria isso de gray zone até contratar o primeiro produto. E o Renan até comentou, tá? Até para trazer mais o contexto aí pra gentiva dele, que eles nem estavam esperando, tá? uma coisa muito automatizada para renda de residência.  
   
 

### 00:08:57

   
**Guilherme Malinski:** Eles esperaram só um componente para você poder anexar esse esse comprovante e deixar pra Gorzone analisar, pra mesa analisar de formalização, sabe? A gente já tá dois pulos pra frente aí.  
**Thiago Lobo Da Silva:** Ой.  
**Guilherme Malinski:** Então, se a gente vier com automação de renda e residência, mas precisar derivar pra mesa, validar se o cliente ainda tá enviando o correto, acho que tudo bem, mas eu já falei lá pro Vitinho dar uma olhada nesse novo produto, tá? Porque pra gente vai ser, tem que fazer, eu acho, sabe? É que eu vi lá que vocês falaram que tem que trocar todo o end point que a gente vai usar.  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** É outra, é, é outra outro formato de integração. A gente tem que testar, tem que fazer relatório para ver se tá dando certo. Então é maior rolê, né, de integração e aí vai demorar um  
**Gustavo Akira Uekita:** É, mudaria o tipo de resposta da PID,  
**Guilherme Malinski:** tempinho.  
**Gustavo Akira Uekita:** mudaria também algumas questões lá que eu tava falando com o Richard de ontem. Então é, até mudaria um pouquinho a nossa integração que a gente tem hoje com a CAF, né, planejado.  
   
 

### 00:09:59

   
**Guilherme Malinski:** Aham. E aí, tipo, dá para fazer assim, sabe? a gente faz do jeito que tem qualquer coisa e depois a gente pensa em integrar esse novo produto para ter esse ganho, sabe? Que vai ter que ter mesmo, senão ficou muito  
**Luiz Morais:** Eh, ou então a gente pode fazer pra gente não mudar muito o que já fizemos,  
**Guilherme Malinski:** difícil.  
**Luiz Morais:** que já tem hoje, a gente pode tentar essa outra aí confirmação do tipo, algo mais back to back, né? Já aproveitando a estrutura de hoje, por exemplo, hoje já que a gente tá implantando, né? captura, manda, faz análise de validação e aí a gente no injeta no meio desse fluxo aí mais algum tipo de comunicação back to back para essa detecção de tipo aí também se é residência ou se é rend para evitar adicionar mais pontos no  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** fluxo, né, o fluxo da BU na e até na nossa integração no  
**Gustavo Akira Uekita:** ah não, sim. Seria realmente da nossa parte,  
**Luiz Morais:** front, etc. Algumas back to back pra gente ter uma mudança mínima.  
**Gustavo Akira Uekita:** não seria mesmo da nossa parte no back to back, mas eh seria uma integração mudando mais partes de CAF e nosso,  
   
 

### 00:10:59

   
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** né? Não não tem nenhuma relação com a BU. ABU se conectou uma vez com a gente, seja Vzer como a gente tá planejando, sem ter a parte de identificação do documento, seja no futuro que com essa identificação, eh, não vai ter mudança paraa BU,  
**Luiz Morais:** até mesmo no front para não adicionar mais nada na experiência do usuário,  
**Gustavo Akira Uekita:** não. Sim,  
**Luiz Morais:** aproveitar o que o arquivo que já vem e adicionar mais um step back to  
**Gustavo Akira Uekita:** isso seria basicamente isso.  
**Luiz Morais:** back.  
**Gustavo Akira Uekita:** Mas é é por isso mesmo. Você teria mais uma integração, mais um passo. Seria aqui, por exemplo, salvar em document como no ou algo nesse sentido ou salvar com o tipo de documento que o cliente afirmou que é e a gente bate se é realmente aquele documento  
**Luiz Morais:** Depois só uma confirmação,  
**Gustavo Akira Uekita:** exato.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Então seria nesse sentido, mas realmente não teria nenhuma mudança de fronte, nenhuma mudança para as BU, seria mais com a nossa porte. Beleza, pessoal? Bora começar,  
**Guilherme Malinski:** Bora.  
**Gustavo Akira Uekita:** da  
   
 

### 00:12:07

   
**Guilherme Malinski:** Ah.  
**Luiz Morais:** Ja. Yeah.  
**Gustavo Akira Uekita:** então bora lá, pessoal. Da direita pra esquerda. Tiago.  
**Thiago Lobo Da Silva:** Boa. Eh, esse está em staging e code review, né, que é basicamente os monitores da CAF. Eh, já criei até um Jason do do dash, né, para implementar lá com as métricas que o que já que tá no código. E o que tá em con review aí é o PR aberto com as métricas, né? Então, subiu os documentos lá,  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** aquilo já deu um review e assim que for para stage pro ali, já dá para visualizar o dashboard. Aí, como isso estava pronto desde ontem, eu eh fui pegar o contexto dessa de implementar a chamada para salvar metadata content document. Aí pegando o contexto desse cara para iniciar o trabalho dele hoje também depois de confirmar o dash lá com as métricas e os monitores da CAF.  
**Gustavo Akira Uekita:** Thaago, essa atividade aqui, deixa ela em standby por enquanto, que tecnicamente isso é do time de component. Time de component tá fazendo essa atividade atualmente que é a parte de  
   
 

### 00:13:23

   
**Thiago Lobo Da Silva:** É,  
**Gustavo Akira Uekita:** OCR.  
**Thiago Lobo Da Silva:** inclusive eu acho que eu acabei de ver um PR do Gabriel sobre isso. até ia perguntar agora,  
**Henrique Luiz Sousa:** Essa tarefa era para salvar o OCR em document,  
**Thiago Lobo Da Silva:** mas  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** tá? É, é,  
**Gustavo Akira Uekita:** S  
**Henrique Luiz Sousa:** o time de componente já tá fechando ela lá. Eh,  
**Thiago Lobo Da Silva:** é beleza.  
**Henrique Luiz Sousa:** a ideia no end point que tem um um parâmetro que eh ativa para salvar em document esses metadados extraídos. Acho que a gente pode cancelar esse card aí.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Beleza. Eh, inclusive acho que eu, deixa eu só confirmar aqui. É isso mesmo. Po to sav data content. O Gabriel acabou de subir esse cara também. Eh, então beleza. Obrigado, pessoal. É,  
**Henrique Luiz Sousa:** Boa.  
**Thiago Lobo Da Silva:** aí eu pego uma próxima aí.  
**Gustavo Akira Uekita:** Eh, pessoal, pessoal, depois eu tenho uma pergunta sobre propósito dele. Vai, Luiz.  
   
 

### 00:14:26

   
**Gustavo Akira Uekita:** Luí, você tá mutado.  
**Luiz Morais:** Sorry. Ontem eu finalizei essa encode review de acionar o campo do Lap ID em documentoscopia. Ah, acabei demorando um pouco nela, é uma tarefa eh que envolve os o post, o get, o collections, migration, envolve bastante coisa, mas eu vi que ela já está aprovada. depois da dele aqui já vou providenciar por baixo. Eh, ontem eu peguei também essa do Microsoft do Kit, que é para atualizar chamadas para alinhar com essas mudanças. Gastei também um tempinho nela porque o primeiro primeiro card que eu puxo do desse repositório Microsoft do Kit. Aí gastei um tempo fazendo a configuração de ambiente ainda. Eh, mas ele já está implementado. Tô na fase de revisão aqui. Até a próxima dele, até o final do dia eu fecho essa daí, puxo outro. Minha parte foi isso, sem voz deles, sem impedimentos, só tive umas umas situaçõezinhas aí de de conexão com J, mas eu resolvi ontem mesmo, tá? 100 impedimentos de sem dele também.  
**Gustavo Akira Uekita:** Boa. É de frog das dessas também de desconectar. É, é bem chatinho às vezes.  
   
 

### 00:15:54

   
**Luiz Morais:** É chato que só primeira vez que ter que configurar muita coisa.  
**Gustavo Akira Uekita:** É isso. É verdade. M.  
**Guilherme Malinski:** Galera, comecei, tá? Graças a Deus, ontem eu comecei a fazer ela, tá? Só que daí eu tava esperando a gente passar pelas reuniões lá de a gente teve com Risk com Aurélio pra gente ver como que vai ser a saída da primeira versão, tá? E aí eu ainda vou esperar o Vitinho só pra gente ver se vai ser viável a gente contratar aquele produto ou não, tá? Mas eu acho que vai ser sim. Aí eu só pedi para ele dar uma olhada lá com o pessoal no valor que vai ser, no quanto que vai custar mais ali no nosso contrato e como que vai funcionar, sabe? Porque senão, se não tiver outra saída, vai ter que ser essa a V1. E aí a gente estrutura um pouco melhor lá como que vai ser depois no portal de operação para formalização olhar, tá? Mas eu consegui começar ela já.  
**Gustavo Akira Uekita:** По Obrigado, Guilherme. Eh, da minha parte acho que eu não teve nem ah, foi adicionar novos, já foi adicionado o as novas anotações de ti produto no catalog infrash apps.  
   
 

### 00:17:11

   
**Gustavo Akira Uekita:** Faltou só agora faltou, só faltou do serviço de document. Eh, testage estavam esperando algumas definições também, algumas respostas da CAF, esperando eles responderem sobre em questão de tokening de stage da parte de adicionar novo produto para auto equity. Já tá todos os PRs passados, ou seja, já tá cadastrado dentro de Trust. Só faltou a última configuração de biometria lá no Flexmi, mas já tá tudo certinho. Aí eu já vou deberar pro time de orquestration. Eu acho que era o time de orquestration que tava precisando para fazer para esses produtos novos são relacionados à nova esteira, tá, pessoal? Então, eh, todo que for auto equity, autoe equity é da nova esteira de que a gente tá fazendo em relação ao orquestrador. E também puxei a atividade de adicionar a chamada de relation de lap para document, que vai ser a parte de a gente mandar a nova relação de de que pertence à aquela lap dentro de Doc. Sem impedimentos. Posso dele, pessoal.  
**Erika Miwa Takahama:** muito rápido. Eu criei uma tesque e que eu tinha falado no canal uns dias atrás. Exato.  
   
 

### 00:18:36

   
**Erika Miwa Takahama:** Que é esse do ícone do fluxo de biometria, nova esteira de autoequit. Eles tiraram esse ícone de que a gente tem no topo da página. E aí eu não sei se seria interessante a gente puxar, se for fácil de fazer, né, para já avisar a galera lá de que acho que provavelmente eles vão ter que puxar de alguma forma diferente para tirar esse ícone, né?  
**Gustavo Akira Uekita:** Uhum. Beleza. A única coisa que eu fiquei na dúvida nessa tarefa é que tem um parece que tem um step aqui em cima.  
**Erika Miwa Takahama:** É esse. Esse podemos dar um double check, mas esse, se não me engano, é o pessoal de orquestrator que que que vai fazer.  
**Gustavo Akira Uekita:** Beleza.  
**Erika Miwa Takahama:** Acho que é isso.  
**Gustavo Akira Uekita:** Beleza. Eh, também tá sem épico.  
**Erika Miwa Takahama:** É, eu não coloquei, não sabia onde colocar, na verdade.  
**Gustavo Akira Uekita:** Esse é um ponto do meu pós dele. É isso. Não, beleza. Eh, não é difícil não. seria o a gente tem uma compage lá, pessoal, lá dentro de biometria.  
   
 

### 00:19:41

   
**Gustavo Akira Uekita:** É só para biometria,  
**Erika Miwa Takahama:** para biometria, porque eh documentoscopia também eles tiraram o ícone,  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** mas se não me engano documentoscopia a tela lá é do próprio da BU, né? Aquela de  
**Gustavo Akira Uekita:** Sim, mas a gente também tem a nossa tela de introdução de documentoscopia.  
**Erika Miwa Takahama:** intro.  
**Gustavo Akira Uekita:** é um pouquinho diferente. A gente tem um documentozinho em cima ali.  
**Erika Miwa Takahama:** Mas não é da BU essa tela.  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** Eu pensei que porque no Figma tá falando que é da eh da própria equipe, da própria PU.  
**Gustavo Akira Uekita:** é, é, é que assim, a gente tem essas duas características,  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** né? A gente tem puus que querem que a gente tenha a nossa tela de introdução. Então elas utilizam a nossa tela de introdução.  
**Erika Miwa Takahama:** Aham.  
**Gustavo Akira Uekita:** E tem as beus que utilizam a própria tela de introdução deles. Por exemplo,  
**Erika Miwa Takahama:** Meu Deus.  
**Gustavo Akira Uekita:** benefícios utiliza a própria deles.  
   
 

### 00:20:32

   
**Erika Miwa Takahama:** Ah, tá. Por isso, então,  
**Gustavo Akira Uekita:** a nossa a nossa tela de a gente tem uma tela de introdução nossa que é a parte  
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** de que é a parte que a gente mostra lá e quando a gente tem biometria via, documentoscopia via, seria para documentoscopia via, né? E não tá repentado ainda,  
**Erika Miwa Takahama:** Vocês vocês  
**Gustavo Akira Uekita:** mas também não é o fim do mundo, não. Dá pra gente fazer pros dois.  
**Erika Miwa Takahama:** sabem se o do orquestrator novo aí, o nova esteira vai puxar a nossa tela?  
**Gustavo Akira Uekita:** Uma boa  
**Erika Miwa Takahama:** Porque eles também tiraram o micro de lá,  
**Gustavo Akira Uekita:** pergunta.  
**Erika Miwa Takahama:** mas como tava ownership aí eu nem coloquei aqui que eu pensei que era  
**Gustavo Akira Uekita:** Acho que eles vão puxar então. Mas a gente pode confirmar sim.  
**Erika Miwa Takahama:** deles.  
**Gustavo Akira Uekita:** Pergunto lá pro Renançan. A gente pode perguntar pro Renançã. Pode ver pra gente ter. Quem tá cuidando disso também é o Mateus Alcuba, se eu não me engano, sobre as coisas do  
   
 

### 00:21:29

   
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** front.  
**Erika Miwa Takahama:** Tá beleza? Então pode ser que aí qualquer coisa a gente te adiciona nessa tesca também.  
**Gustavo Akira Uekita:** Hum. Sem problemas. Ã, pessoal, o meu p dele é bem rapidinho também. É só para falar que a gente tá usando suporte para tudo, o épico de suporte para tudo. Então, tipo, qualquer coisa que não tem um épico muito atrelado, eu coloco como suporte. Não sei se isso é devido, tá? Por isso que eu vim perguntar. Vocês acham que eu posso continuar, a gente pode continuar colocando como suporte mesmo, porque querendo ou não, é esforço que a gente tá mandando como suporte, mas não é exatamente suporte. Por exemplo, se atualizar o Microservice to kit é suporte, beleza?  
**Luiz Morais:** É melhor,  
**Gustavo Akira Uekita:** Eh, mas a melhoria do LAP,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** por exemplo, a melhoria da LAP, ah, temos melhorias também que a gente colocou como suporte. Essa mesmo da Érica também não é uma, não é suporte, é uma melhoria, é uma adição de uma funcionalidade nova, então não gostaria também que fosse suporte, mas eh se for de eletriz também a gente pode seguir, não vejo problema.  
   
 

### 00:22:40

   
**Luiz Morais:** Esse época de tá sendo é o mesmo que é usado por square de compon diferente  
**Gustavo Akira Uekita:** Eh, não, o Squad Cupones, na verdade, eles tm os épicos deles. É uma squad realmente à parte.  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** A gente utiliza os nossos épicos. Pode falar, Henrique. Ja.  
**Henrique Luiz Sousa:** Eh, eu acho que a gente não tinha previsto isso, mas vale abrir uma iniciativa para para algum pros ajustes que a gente tá fazendo agora. Que que você acha, G?  
**Guilherme Malinski:** Quick win se fala.  
**Henrique Luiz Sousa:** É, é, pode ser quick win, né?  
**Guilherme Malinski:** Eu só acho que não  
**Henrique Luiz Sousa:** Mas alguma coisa relacionada a aos ajustes que a gente tem feito para atender a  
**Guilherme Malinski:** dá.  
**Henrique Luiz Sousa:** V1 da de auto equity, né? talvez possa ter alguma coisa para V2 também, mas ele ele não entra a nível, por exemplo, de de componente, né, que nem a gente vai fazer lá no de residência e renda, mas ainda são acabam poderiam até ser quick wins, mesmo que a gente tá melhorando aqui, que tá evoluindo para atender a a esteira nova, né?  
**Guilherme Malinski:** É o que eu ia comentar.  
   
 

### 00:23:47

   
**Guilherme Malinski:** Eu acho só que a gente não pode criar lá dentro daquele core components lá, naquele board core components. Eu vou ter que criar em outro board, eu acho. Não sei.  
**Henrique Luiz Sousa:** por ali não deveria representar todas as iniciativas do do das squads da tribo.  
**Guilherme Malinski:** Então eu não vi nenhum quick win lá, nem da Tat, nem de ninguém, sabe?  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Nem da Miriam,  
**Henrique Luiz Sousa:** Então, eh,  
**Guilherme Malinski:** não vi de ninguém lá.  
**Henrique Luiz Sousa:** talvez ao invés de chamar de quick win, a gente pode ir, sei lá, eh, evoluções nos produtos de trust para V1 e V2, sabe, de da de alto, não sei.  
**Guilherme Malinski:** Tá,  
**Henrique Luiz Sousa:** Tá  
**Guilherme Malinski:** eu vou ver lá com o pessoal de PPMA como que faz lá e aí eu eu crio,  
**Henrique Luiz Sousa:** boa.  
**Guilherme Malinski:** tá? Mas daí eu vejo com eles aonde que é para criar  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** certinho.  
**Henrique Luiz Sousa:** Aí a gente pode dentro deles dele ir criando vários épicos, né? Eh, aí sim a gente chama de quick win, né? No épico ou não, né?  
   
 

### 00:24:44

   
**Guilherme Malinski:** Uhum.  
**Henrique Luiz Sousa:** Ou a gente especifica um pouco melhor, mas aí a gente pode separar pra documentoscopia e pra  
**Guilherme Malinski:** Não,  
**Henrique Luiz Sousa:** biometria.  
**Guilherme Malinski:** beleza, combinado. Vou chamar a Carol aqui para dar uma uma luz.  
**Henrique Luiz Sousa:** Beleza?  
**Gustavo Akira Uekita:** Boa. Era mais por causa que a gente tava colocando tudo no épico sol,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** tava ficando um épico gigante já. E não necessariamente é o que a gente tá realmente fazendo. Eh, mais algum poo, pessoal? Eh,  
**Guilherme Malinski:** Ah.  
**Gustavo Akira Uekita:** pessoal da de reestruturação, lembrei agora, pessoal de reestruturação tá fazendo uma integração, vai fazer uma integração com Trust também, eh, tanto em biometria quanto documentoscopia, eles vão usar web viw,  
**Henrique Luiz Sousa:** Quem? Quem  
**Gustavo Akira Uekita:** pessoal de reestruturação,  
**Henrique Luiz Sousa:** é reestruturação de top?  
**Gustavo Akira Uekita:** top, Mais especificamente,  
**Henrique Luiz Sousa:** Eles te procuraram.  
**Gustavo Akira Uekita:** é, a Valéria veio, na verdade só vieram fazer perguntas, né?  
**Henrique Luiz Sousa:** Hum.  
   
 

### 00:25:56

   
**Gustavo Akira Uekita:** Eles se perguntaram sobre a questão da web viw,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** se a web viw ainda tá com se ainda tá com problema. Eu falei que tá ainda com problema, ainda é o nosso maior índice de erros.  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** Deu uma diminuída depois que a gente deu o upgrade para V2, mas a V2 do Serasa, mas mesmo assim ainda tá com maior índice de erros. Só que como ela falou que tem que ser app, né, tem que ter documentoscopia,  
**Henrique Luiz Sousa:** Mum.  
**Gustavo Akira Uekita:** aí eu falei para ela, ó, temos esse spike aqui falando sobre o custom tabs.  
**Guilherme Malinski:** Custom  
**Gustavo Akira Uekita:** A gente também tem essas esse spike,  
**Guilherme Malinski:** TS.  
**Henrique Luiz Sousa:** Qual é o qual é o nome da pessoa que te procurou?  
**Gustavo Akira Uekita:** verifica isso.  
**Henrique Luiz Sousa:** Desculpa. Aquira vale,  
**Gustavo Akira Uekita:** É a eu te mando o arro no Slack. É a  
**Henrique Luiz Sousa:** por favor. Aham.  
**Gustavo Akira Uekita:** Valéria.  
**Henrique Luiz Sousa:** Tá. Eu acho que vale muito a gente puxar essa questão da custom tabs com eles,  
   
 

### 00:26:47

   
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** né? Eh,  
**Gustavo Akira Uekita:** É  
**Henrique Luiz Sousa:** mas o problema o problema é que eu não, a gente não tem certeza de como que o Serasa se comportaria,  
**Gustavo Akira Uekita:** sim. eh, provavelmente de uma forma melhor,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** mas a gente não tem nenhuma garantia que o Seirasa na versão nova não tenha feito alguma coisa,  
**Henrique Luiz Sousa:** Mhm.  
**Gustavo Akira Uekita:** mas seria mesmo hum na teoria e provavelmente na prática, seria o mesmo comportamento que a gente tem no web normal,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** que seria como se a gente tivesse abrito no Google Ch. Eh, eu falei que é altamente desencorajado fazer viiew. Tanto pelo time de Trush, né? A nossa recomendação nunca é fazer porw e pelo time de app também.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** é altamente desencorajado por defend por tecnologia, por questões de limitações, por aí eu exemplifiquei, mas como fizeram perguntas rápidas eu respondi sem para pedir para abrir chamada, porque eh não demorei nem 1 minuto e meio para responder também no chamado para 1 minuto e meio é meio estranho,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** mas eu vou te passar o arroba dela para ficar tudo certinho. alinhado.  
**Henrique Luiz Sousa:** Tá bom. É, eu acho que vale a gente puxar um papo com eles, eh, e entender um pouquinho como é que vai ser essa esteira que eles estão, que eles vão desenhar lá e e trazer essa, essa ideia da custom tab que vai performar muito melhor, né? Eles vão eh vão ter mais recursos ali dentro do do app. Então, acho que vale considerar.  
**Guilherme Malinski:** Fechou.  
   
 

### A transcrição foi encerrada após 00:29:10

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr