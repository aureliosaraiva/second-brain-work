# ð Anotações  

 30 de jun. de 2025

## Reestruturação / Solução Técnica

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com)

Anexos [Reestruturação / Solução Técnica](https://www.google.com/calendar/event?eid=Nm9hcTA2a2FkMHZ1aTBsZDhjMTRiYzBmazkgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.idfx3zpy6uil) [Gravação](https://drive.google.com/file/d/1nU65oJsHHlrn2593iwYjbBHO2kll0n5F/view?usp=drive_web) 

  

### Resumo

Cezar Gabriel Heinen Zaleski apresentou uma solução de reestruturação de dívidas, destacando a fragmentação de canais e seu impacto negativo no NPS da gestão de empréstimos. Ele propôs uma arquitetura para centralizar operações em Collections e discutiu as regras de negócios, a necessidade de um motor de decisão inteligente e a integração do top-up. Renato Zannon e Aurelio Saraiva levantaram questões sobre a centralização em Collections para clientes adimplentes e a integração com Finops e validações de produtos, encerrando a discussão para continuidade posterior.

### Detalhes

  - **Visão Geral da Solução de Reestruturação** Aurelio Saraiva iniciou a discussão sobre a solução técnica para reestruturação de dívidas, negociação, top-up e troca de produtos. Renato Zannon complementou, questionando sobre os possíveis pontos problemáticos nesse programa ([00:00:00](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.nlo2kb5je8ha)). Cezar Gabriel Heinen Zaleski apresentou um Miro para embasar a discussão sobre a fragmentação de canais e experiências dos clientes ([00:01:09](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.ui10oqkzbusp)).
  - **Problema da Fragmentação e Impacto no NPS** Cezar Gabriel Heinen Zaleski destacou a fragmentação de canais como Recupera, app e Greencare, causando fricção e impactando negativamente o NPS ([00:01:09](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.ui10oqkzbusp)). Cezar mencionou que a gestão de empréstimos é um grande ofensor do NPS, apesar de a originação ter um NPS bom. O objetivo principal é melhorar a jornada de gestão de empréstimos para impactar positivamente o NPS ([00:02:12](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.13e2ipj3g8d5)).
  - **Conceitos de Renegociação e Reestruturação** Cezar Gabriel Heinen Zaleski diferenciou renegociação (tentativa de resolver inadimplência temporária) de reestruturação (alteração nas condições do contrato, como taxa ou vencimento) ([00:03:29](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.5sha5igrpuf3)). Ele também mencionou a mudança de paradigma para permitir múltiplas alterações contratuais de uma só vez. Cezar classificou o top-up como uma reestruturação, que atualmente exige que o cliente passe por toda a jornada de originação novamente ([00:04:25](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.6yrzbon0o16o)).
  - **Arquitetura Proposta e Componentes** Cezar Gabriel Heinen Zaleski apresentou a visão de que a tribe de Collections possui microsserviços que atualmente apenas refletem dados em ferramentas externas como o Recupera ([00:05:30](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.n4q45jgxbj8t)). Cezar propôs que o domínio de cobrança seja modelado de forma mais inteligente para melhorar a experiência do cliente e resolver a questão do Omnichannel ([00:07:38](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.4ydzcqm6bja5)). Ele desenhou uma arquitetura com opções de autoatendimento, operação e backoffice centralizadas em um componente, com uma possível camada de ACL ([00:09:00](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.t0dxiak2jecd)).
  - **Regras de Negócios e Motor de Decisão** Cezar Gabriel Heinen Zaleski abordou a questão das regras de negócios para disponibilizar operações de renegociação aos clientes ([00:10:08](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.qkd26fx5hwko)). Ele expressou reflexão sobre o uso do Decision Engine (crio), devido à necessidade de enviar muitos dados para uma ferramenta externa ([00:11:33](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.8q9ww8he16gq)). Cezar sugeriu que talvez um motor de decisão interno ou o uso de drivers específicos no crio, como faz o time de Top, fossem abordagens mais interessantes. A necessidade de calibrar parâmetros para diferentes cenários de atraso também foi levantada ([00:12:37](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.5mpn93jbxq3)).
  - **Centralização em Collections e Fluxo Atual vs. Futuro** Renato Zannon questionou se a centralização de alterações contratuais em Collections não seria estranha para clientes adimplentes querendo apenas mudar a data de pagamento. Cezar Gabriel Heinen Zaleski explicou que o time de Collections lida com cobrança de forma geral, não apenas inadimplência ([00:14:51](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.5wlzmui6efr5)). Cezar esclareceu que atualmente existe o "long restruct" dentro de Finops para operações de adimplentes e inadimplentes, mas a visão futura (to-be) é centralizar isso no componente de Collections ([00:16:54](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.7c89trvzimw8)). Aurelio Saraiva levantou a questão da integração com billing (Finops) e o local ideal para a lógica de geração de boletos ([00:17:48](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.abx0hnfsieo5)).
  - **Inteligência de Cobrança e Tomada de Decisão** Renato Zannon questionou quem toma decisões sobre campanhas para clientes adimplentes, como o envio antecipado de boletos ([00:19:24](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.cw7ghb9707fq)). Cezar Gabriel Heinen Zaleski respondeu que atualmente Finops dá o start no envio, mas a decisão sobre como cobrar é de Collections. Ele mencionou a Lei de Conway e como a estrutura dos sistemas reflete a comunicação da organização, explicando a separação gradual dos times ([00:20:21](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.67g5glz2u17d)).
  - **Integração do Top-up e Consignado no Processo** Aurelio Saraiva perguntou sobre onde o top-up se encaixa no processo e como lidar com operações de consignado para quitar outros empréstimos ([00:21:01](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.3cz2bq9qwuvm)). Cezar Gabriel Heinen Zaleski explicou que hoje o fluxo de top-up passa pelo "long restruct" e pelo SGM (para assinaturas), e a visão é que isso seja um output para o BSP (Backoffice Service Platform) ([00:22:08](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.20fs5isxt97e)). Cezar detalhou o fluxo para consignado com a Data Prev e a necessidade de um novo contrato ([00:23:01](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.djqh47uwot)). Ele apontou o impacto do top-up na forma como Finops opera hoje, com a quitação do contrato anterior em vez de adicionar saldo ao existente ([00:23:58](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.r0ytllh3aq6u)). A transformação de um produto em outro também seguiria esse fluxo ([00:24:57](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.kbh2oq8k6gb3)).
  - **Processos Adicionais e Validações de Produtos** Aurelio Saraiva questionou como Collection e Finops lidariam com processos adicionais de auto e consignado, como validações biométricas, coleta de documentos e políticas de crédito ([00:24:57](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.kbh2oq8k6gb3)). Cezar Gabriel Heinen Zaleski mencionou a validação de política de crédito via "fin whisky" para auto, mas reconheceu a inteligência da BU (Business Unit) em regras específicas de produtos ([00:26:04](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.rbn5j1d996yx)). Ele sugeriu a reutilização de microfrontends do consignado ou deep links para experiências complementares, evitando a necessidade de passar por todos os passos da BU ([00:27:47](https://docs.google.com/document/d/1DejqIY_o0tn-Jt256nlKLlo_CzmpyrqLV9aqq1QRA1Q/edit?ouid=108913238464406425154#heading=h.inv72qyojsbk)).
  - **Encerramento da Discussão** Com o tempo esgotado, Renato Zannon e Aurelio Saraiva agradeceram a Cezar Gabriel Heinen Zaleski pela apresentação, indicando que o assunto seria continuado em outro momento . Cezar agradeceu pela atenção e tempo dedicados à discussão .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=C4w6DnBYdzCWMFh5KwdxDxITOAIIigIgABgFCA)

# ð Transcrição  

 30 de jun. de 2025

## Reestruturação / Solução Técnica - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Eh, bom, eh, a gente puxou você para conversar aí, tá, César? E, na verdade, vári várias pessoas, tá? a gente quer quer trocar uma ideia sobre a solução de reestruturação, né, a solução técnica, né, que a gente tá pensando nessa parte de reesturação, né, serentura aquele cenário que a gente tem que prever, né, eh, reestruturação, negociação, topup, troca de produto, sei lá, uma série de  
**Renato Zannon:** Não,  
**Cezar Gabriel Heinen Zaleski:** Угуm.  
**Aurelio Saraiva:** eh de combinações aí necessários, né? E aí a gente queria olhar um pouco da da sua visão como é que tá a solução técnica para essa para essa frente aí, né? O que que foi desenhado, o que que já existe ou não existe, o que que você entende desse desse ponto também, né? Sei razão, se quiser complementar também.  
**Renato Zannon:** acho que é basicamente isso. E a única pergunta adicional eh que eu colocaria nisso aí, olha, tipo, quando você pensa nesse programa, Sérgio, você onde você fala, tipo, cara, é aqui que vai dar problema? Tipo, p\*\*\*, isso aqui vai ser muito treta, sabe?  
   
 

### 00:01:09

   
**Renato Zannon:** Tipo  
**Aurelio Saraiva:** M.  
**Renato Zannon:** pontos  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Renato Zannon:** que você vê aí que podem ser pedras no caminho.  
**Cezar Gabriel Heinen Zaleski:** Ah, boa. Bom, eu preparei um um miro aqui que eu acho que vai embasar melhor a nossa discussão aqui. Eu vou compartilhar com vocês aí. A gente vai trocando ideias. Pode ser? Deixa eu compartilhar. Fechar aqui. Deixa eu tirar vocês aqui do lado. Tô só com uma tela. Tá dando para ver aí?  
**Aurelio Saraiva:** Sì.  
**Cezar Gabriel Heinen Zaleski:** Tá bom. Eh, hoje pensando no problema, né, que a gente tem de eh barra reestruturação, né, eh a gente tem uma fragmentação de canais e de experiência com os nossos clientes, né? Então hoje a gente tem recupera, tem app, tem Greencare, né? E isso é um um uma grande fricção, né, com os nossos clientes, né?  
   
 

### 00:02:12

   
**Cezar Gabriel Heinen Zaleski:** Então, tanto é que isso foi identificado, né, pela, acho foi foi a Carol, né, que trouxe eh isso como um impacto significativo, a gestão de empréstimo como um todo, eh, sendo um grande ofensor do NPS, né, com os nossos clientes, né, ou seja, a gente até tem uma uma eh um NPS bom para originação, OK, né, vamos dizer assim, né? E depois que a gente eh traz ele para dentro aqui, né, no nosso ecossistema, ele eh começa a reclamar, né? Então, visando eh resolver esse problema, né, eu trouxe alguns pontos de atenção aqui e partir de algumas premissas, né? Esse aqui é o Miro, que inclusive a a Carol tava puxando, né, que a gente fez alguns insightes ali e tudo mais. E aí eu utilizei dele para poder eh refletir sobre, né? Bom, aqui tá o objetivo, né? Então, de melhorar a jornada de gestão de empréstimo, né, para ter impacto real no no NPS, né, os nossos clientes. E a partir dessas premissas aqui, né, hoje a gente tem um conceito de renegociação tudo junto, né, só que conversando com com os times de negociação, né, e refletindo, né, a gente entendeu que tem uma separação desse conceito,  
   
 

### 00:03:29

   
**Cezar Gabriel Heinen Zaleski:** né? Então, a gente tem renegociação e reestruturação, né? A negociação é a tentativa de resolver uma situação específica do cliente, né, em que ele tá inado, ele atrasa alguns dias e tudo mais, depois volta a pagar, né? Então dá um um  
**Renato Zannon:** อ  
**Cezar Gabriel Heinen Zaleski:** uma nova, vamos dizer assim, energia, né, para esse cliente, né? E a saturação significa quando ele quer alterar alguma condição de contrato. Por exemplo, eu fechei na taxa X, eu quero a taxa Y agora, eh, eu quero postergar esse contrato, eh, ou seja, jogar ele paraa frente, né? O que o famoso pula parcela, né? Então, você pula uma parcela e joga, shifta tudo o contrato pra frente, né? Em paralelo a isso também a gente eh vem refletindo bastante como uma mudança de paradigma, né, dos tipos de renegociação barra restruturação, né? Porque eh hoje, né, a experiência que a gente tem é que você pode fazer uma alteração por vez, né?  
   
 

### 00:04:25

   
**Cezar Gabriel Heinen Zaleski:** Que eu quero dizer com isso? Você faz uma alteração de taxa, beleza? Eu quero mexer na alteração de vencimento. Então eu tenho que fazer toda a fricção, né, de todo o processo, né, toda a jornada, que é entrar num canal de eh atendimento, assinar um termo e depois refletir isso no meu plano, né? Então a gente entende eh vem refletindo junto, né, que tipo, eu poderia fazer isso eh de uma vez só, até para poder eventualmente dar um maior fôlego ali pro cliente, né? Então, a gente tem mudado esse paradigma de tipo de renegociação para, vamos dizer assim, eh mudanças, eh, operações que mudam um contrato, a característica dele. E essas mudanças elas podem se caracterizar em renegociação, né, ou reestruturação. Eh, trazendo esse e ah, bom, bom ponto que eu vou ter até em vermelho aqui, junto nessa discussão, a gente eh foi eh refletido que o top ele é uma reestruturação, né? Então, hoje na dentro da empresa, né, esse essa operação gera com que o cliente tem que participar de toda a jornada de originação de novo, né?  
   
 

### 00:05:30

   
**Cezar Gabriel Heinen Zaleski:** Então ele vai toda a jornada e eh então ele passa pelas políticas, sobe documentos e tudo mais, sendo que ele já é um cliente nosso. Então, basicamente ele quer só eh pegar mais um dinheiro ali com base na garantia dele que  
**Aurelio Saraiva:** Bom,  
**Cezar Gabriel Heinen Zaleski:** foi avaliada, né? Hoje a gente só tem isso para produto de alto, né? Mas é bastante utilizado, né? Então a gente caracteriza esse cara como uma ressuturação também, né? Com base nessas premissas todas, né? Para potencializar, resolver esse problema, né? N vou pro desenho aqui para baixo. Qualquer dúvida só falar, viu, gente? Aqui, deixar para cá. E aí eu vou entrar nos pontos que vocês comentaram e eventualmente trazer os problemas ali que você chegou a comentar, né? Bom, eh hoje dentro lá do da tribe de de collections, eh eles tem microserviços, né? Trabalham com microsserviços ali, só que vamos dizer assim, eles fazem eh mais do mesmo, né?  
   
 

### 00:06:35

   
**Cezar Gabriel Heinen Zaleski:** O que que eu quero dizer com isso? Eles basicamente refletem os dados em op em ferramentas externas, né? Hoje a gente tá muito orientado ao recupera, né? No passado foi COB+, enfim, poderia ser a ferramenta Y X ali, né? Então, eh, ele não tem muita inteligência ali, né? Então eu arrisco a dizer, né, pensando ali no eh na parte estratégica do do main drip design ali, que foi eh pensando nesse domínio de cobrança, né, eu diria que a gente foi para uma estratégia de que esse domínio seria um domínio genérico, né, sendo que me parece que ele é um domínio um domínio eh não core, né, ele é de suporte, né, para nossas operações, porque eles têm ele tem impacto direto, né, na nossa relação com o cliente, impacto direto na eh recuperação de crédito que impacta nas nossas operações junto aos nossos fundos de investimentos, né? Pensando no ecossistema como um todo, né? Não só no meu quadradinho, né? Tô pensando dessa forma, né?  
   
 

### 00:07:38

   
**Cezar Gabriel Heinen Zaleski:** Então, eh, PDDs e tudo mais, isso impacta em investimentos, logo impacta, né, em fazer a roda girar, né, em  
**Aurelio Saraiva:** No.  
**Cezar Gabriel Heinen Zaleski:** captar mais, eh, grana para originar, né? Então, pensando nisso, eh, esse esse carinha aqui, esse Collection Splatform, esse esse componente até onde eu tenho um conhecimento, ele vem sendo desenvolvido lá pelo time justamente para eh abarcar eh todas essas fragmentações, né, e tentar dar uma inteligência, né, modelar esse domínio melhor, né, eh para poder trazer melhor experiências, né, eh, pros nossos clientes, né, pensando em resolver um dos pontos que aparece acceu nessas discussões que é o Omn channel, né? Então, ou seja, que eu consiga ter a uma uma experiência muito similar nos meus canais de comunicação, né, dos meus canais de interação, perdão, com os clientes, né, e que eu consiga começar em um e terminar em outro, né? Então eu começo ali no eh no WhatsApp e termino no app, eu começo no não recupera, eventualmente terminaria ali no backoffice. Enfim, teria que entender um pouco mais isso, mas para poder eh resolver eh esse problema, essa fricção ali, eu entendo que seria eh o ponto chave seria ter um domínio, né, de eh que modele tudo isso e que  
   
 

### 00:09:00

   
**Cezar Gabriel Heinen Zaleski:** tenha um ciclo de vida, né, para poder seguir de uma etapa para onde eu eh continuei, né? Então aqui eu eu desenhei, né, basicamente, né, eh opção de autoserviço, eh o de operação, eh coloquei aqui o backoffice, né, porque hoje a gente tem a gente tem o winare, né, que é um front end, né, que é até o time de Finops que cuida, mas tá naquela discussão isso é FOPS, isso é collections, né, a gente vem entendendo ali junto com com os times, né? E por quê? Porque a gente tem um time de CX dentro da empresa que atende, né, as as ligações dos clientes, né, e faz operações de Reneg ali. Além de que, né, operações de home pro produto home, elas são um pouco diferenciadas, né, porque tem um componente externo aqui que é o cartório. Então, dependendo da operação que eu tenho que fazer, eu tenho que voltar lá no cartório e fazer uma assinatura via eh certificado a um, né? Então tem essas peculiaridades. Então eu eu vejo que não teria muito como fugir de ter um um front end aqui em Houser para poder eh atender essas operações, né?  
   
 

### 00:10:08

   
**Cezar Gabriel Heinen Zaleski:** Mas tudo isso eh centralizado nesse componente aqui, né? Eu coloquei uma visão de BRF aqui eh para poder a interação desses componentes, né? Porque para não bater exatamente nas nossas AP scores aqui, poderia também ter uma camada aqui pensando eh assim estritamente aqui em hoje como a gente opera com recupera, né? Poderia ter uma camada de ACL, né, de corrup ley, porque aqui é o recupera, não vem bater aqui, né, tipo, a gente popula os dados no recupera pro recupera, aí sim tem a inteligência dele lá para eh fomentar pro os operadores atenderem, né? Além disso, né, pensei aqui uma possível que eu já vim e sei aventada, eh, a possibilidade, ah, eu quero terceirizar essa cobrança para uma empresa e ela ganha spread em cima, né? Então eu poderia eh plugar alguma ferramenta externa aqui, poderia ser uma ideia, ou talvez trabalhar com perfis de acesso dentro desse cara aqui. Eh, bom ponto. É, seguindo aqui, aqui eu coloquei um pouco de data prévio para falar de econsignado, mas eu eh primeiro eu vou puxar um outro ponto aqui da discussão que seria eh regra de negócios para mim disponibilizar determinada operação barra reneg, né, pro pro cliente, né?  
   
 

### 00:11:33

   
**Cezar Gabriel Heinen Zaleski:** Então vem se discutindo bastante, né, eh, usar a decision de, né, que basicamente é um é o crio lá, né, se vocês me corrigem se eu tiver errado, mas eu vou falar de acordo com o conhecimento que eu tenho junto aqui com com a empresa, né? Então, eh, é uma ferramenta no code, né, em que você configura as regras, né, recebe input de dados e toma decisão, né, troll ou false ali, né? Eu fiquei reflexivo nesse ponto por quê? Eh, com a experiência que eu tive, eh, eh, tive que eh teve uma experiência que eu tive que mandar todos os dados para lá, né? Então, tipo, ah, eu tenho que mandar eh eh sei lá, quantas renegas o cliente já fez, quanto di ele tá em atraso, enfim, n dados só para uma ferramenta externa tomar a decisão, né? me parece eh too much ali. Então, tipo, eu tô tendo problema, eu vou tá aumentando aqui eh a latência das minhas operações, o o demorando, né, para fazer o processamento, só para eh colocar isso dentro de decision, né?  
   
 

### 00:12:37

   
**Cezar Gabriel Heinen Zaleski:** Essa foi uma das reflexões que eu fiz. Então, eventualmente seria mais interessante ter esse motor dentro desse cara aqui. Mas de novo, né, quando fala em motor, todo mundo pensão, mas eu já tenho decisini, né, eu poderia jogar para lá, né? Então, refletindo nisso também, eu tive uma outra experiência que talvez faria sentido, né? Eh, eu vi a galera de Top, do time de Top lá, desenvolvendo drivers específicos dentro do crio, né? Então, eu não passo eh todos os dados para ele, né? ele busca esses dados de APIs internos aqui da empresa. Então, indo nessa abordagem, talvez faria sentido eh usar o o o crio, a decisine ali, mas de novo, né, teria que entender melhor qual que são os requisitos aqui, por dentro desses desses papos que a gente teve, levantou-se uma necessidade que eventualmente a operação quer ficar calibrando parâmetros. Ah, o cliente com 15 dias em atraso eu ofereço esse package de opções. Ah, com 60 dias eu eu diminuo eh esse package de de opções.  
   
 

### 00:13:41

   
**Cezar Gabriel Heinen Zaleski:** Enfim, tem essa fricção de determinar que tipos de operações esse cliente pode fazer, né? Então, ter que entender um pouco melhor. Então, aqui eu ainda fico meio eh reflexivo do que utilizar, né? ter que debater melhor, mas meu sentimento é que quando se fala, né, de motor, de decisão, talvez, né, poderia se pensar eventualmente numa biblioteca, né, que é um embarque aqui dentro, que é só para poder tomar essas decisões, né, levantar uma mão, pode falar. Eu não tô  
**Renato Zannon:** Opa.  
**Cezar Gabriel Heinen Zaleski:** vendo vocês, me desculpa.  
**Aurelio Saraiva:** M.  
**Renato Zannon:** Ah, boa. Não, tranquilo. Só não queria te interromper. Eh, cara, só para pegar a sua sua impressão numa parada aqui. Eh, eu vi que muito do que você parou para pensar aí, e confesso até pode para pensar mais tempo do que eu tava esperando aqui, acho que ficou bacana você já ter feito esse esse PU aqui para para compartilhar com a gente. Eh, eu eu tô com uma dúvida aqui, eh, que é sobre você mencionou ali sobre essa necessidade ou essa ideia de tratar a reestruturação e renegociação meio da mesma forma, certo?  
   
 

### 00:14:51

   
**Renato Zannon:** Para diminuir a flexão, diminuir a fragmentação, etc. Eh, e também mencionou coisas do tipo, cara, às vezes eu não tenho uma mudança simples do tipo mudança do da data do pagamento, sei lá, paga dia 5, quero pagar no dia 6. Isso eu ten que passar por todo um processo. Eh, mas eu vi que muito do que você pensou tá voltado eh centralizado em collections, certo?  
**Cezar Gabriel Heinen Zaleski:** Угу.  
**Renato Zannon:** você para para você soa estranho de alguma forma esse tipo de mudança. Então vamos pegar esse exemplo, cara. Eu quero mudar só a data do pagamento. Não tô não tô ainda de implente nem nada. Para você só estranha isso, passar por collections também,  
**Cezar Gabriel Heinen Zaleski:** Eu eu penso que não por ser uma eh alteração de de cobrança, né? O porque aqui  
**Renato Zannon:** tá?  
**Cezar Gabriel Heinen Zaleski:** eh hoje quando fala em cobrança eh hoje esse time esse essa trib tá muito focada em cobrança de nad implente, né? Então a gente tá  
**Renato Zannon:** Uhum.  
**Cezar Gabriel Heinen Zaleski:** entendendo que aqui é cobrança, né? Então não deixa de ser uma forma de fazer com que esse cliente fique consiga honrar com seus pagamentos.  
   
 

### 00:15:59

   
**Cezar Gabriel Heinen Zaleski:** Então não me não me mostraria estranho passar por aqui, não.  
**Renato Zannon:** Boa. Mas aí esse cenário que eu dei seria um cliente que está adquente e aí não seria um problema na sua visão  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Renato Zannon:** a gente passar esse cara por collections também.  
**Cezar Gabriel Heinen Zaleski:** Isso, exatamente. Desmistificando esse ponto de tipo collection só cuida de inadimplentes, né? Ele  
**Renato Zannon:** Tá  
**Cezar Gabriel Heinen Zaleski:** cuida de cobrança como um todo para garantir que o cliente consiga pagar, né?  
**Renato Zannon:** boa. E e aí, só para entender assim, eh, falando na implementação hoje, você falou que muito do da implementação é baseada no no recupera, isso não cobre mais e tal. Esse cara que ele está ad implant hoje, tô pagando todas as minhas parcelinhas. Ele já é algo que collections enxerga. também ou seria uma mudança ele começar a enxergar collections começar a enxergar todas as pessoas para poder fazer essas refruturações,  
**Cezar Gabriel Heinen Zaleski:** Boa. Bom ponto. Seria uma mudança  
   
 

### 00:16:54

   
**Aurelio Saraiva:** Угу.  
**Cezar Gabriel Heinen Zaleski:** hoje.  
**Renato Zannon:** tá?  
**Cezar Gabriel Heinen Zaleski:** Eh, levantando aqui, né? Tem esse carinha aqui que é long restruct. Então a gente tem um front end plugado nesse cara que faz essas operações. Ela faz, ele faz tanto operação adimplente como inadimplente, né? Ele tem lá dentro. E aí eh começou-se o movimento de levar as operações na implant do recupero. Mas nessas reflexões a gente ficou refletindo que tipo tudo é cobrança, né? Então pensando em alto serviço, né? Que seria uma alteração de vencimento ali, né? pensando em operações que ele pode fazer, eu queria amortizar também, né, minhas operações. Então, passaria por esse cara para eh esse cara ele já sabe saberia lidar com inadimplantes ou adimplantes.  
**Renato Zannon:** Pô, mas aí só para entender o seu diagrama, isso aí seria um um to be, certo?  
**Cezar Gabriel Heinen Zaleski:** Tube.  
   
 

### 00:17:48

   
**Renato Zannon:** Hoje  
**Cezar Gabriel Heinen Zaleski:** Ah, pronto.  
**Renato Zannon:** hoje  
**Cezar Gabriel Heinen Zaleski:** Isso.  
**Renato Zannon:** como é que funcionaria do tipo, cara, eu quero, entrei lá em contato no chat, quero fazer uma mudança de data de pagamento, por onde isso passa?  
**Cezar Gabriel Heinen Zaleski:** Isso entra  
**Renato Zannon:** Por  
**Cezar Gabriel Heinen Zaleski:** no  
**Renato Zannon:** quais  
**Cezar Gabriel Heinen Zaleski:** time  
**Renato Zannon:** serviços?  
**Cezar Gabriel Heinen Zaleski:** de Isso  
**Renato Zannon:** Вот.  
**Cezar Gabriel Heinen Zaleski:** entra no time de CX. E aí o time de CX acessa o Gen Care que bate nesse cara aqui dentro de Finops.  
**Aurelio Saraiva:** Então,  
**Cezar Gabriel Heinen Zaleski:** É bom.  
**Aurelio Saraiva:** só eh só que aí aí aí eu acho que entra um ponto, né? Porque assim, se você vê que faz sentido, por exemplo, o colég tem tudo em relação à cobrança, né? Mas aí a gente tem toda a parte de billing, né, tá dentro de Finops, cobrança recorrente, tá dentro de Finops, eh,  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** e até a long restructor, né, que é parte de uma reestruturação de negociação de cobrança, né, tá dentro do contexto, né, ou seja,  
   
 

### 00:18:38

   
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** eh, tá, eh, deveria tá tudo no outro contexto, né, em cima de coleta.  
**Cezar Gabriel Heinen Zaleski:** Isso, exatamente. Eh, a gente entende aqui que poderia ser Finops é meio que plataforma, né? Então, quando que eu vou mandar gerar um boleto, né? Então, se deveria collection deveria ter essa inteligência, né? Porque eu vou saber, ah, é melhor gerar um boleto com 7 dias antes, ah, melhor gerar um boleto com 10 dias antes, ah, melhor gerar um boleto com dois dias antes, né? Então, a gente entende que isso é eh inteligência de cobrança, né? Então deveria estar aqui. Aqui Finop seria como plataforma, né? Então, ah, eu beleza, eu vou lá e mando gerar os boletos, né? E tudo mais. Essa que foi a a ideia, né? E bom ponto que você pegou, Renato, eu acho que eu esqueci de mencionar que é um tubi, né?  
   
 

### 00:19:24

   
**Renato Zannon:** Pô, não, isso, isso, isso. Na verdade, você tinha deixado claro, fica tranquilo. Só  
**Cezar Gabriel Heinen Zaleski:** Ah,  
**Renato Zannon:** é  
**Cezar Gabriel Heinen Zaleski:** tá  
**Aurelio Saraiva:** M.  
**Renato Zannon:** só  
**Cezar Gabriel Heinen Zaleski:** bom.  
**Renato Zannon:** para confirmar se mudava muito esse ponto específico aí.  
**Cezar Gabriel Heinen Zaleski:** Ah, tá. Não, boa. Muda, muda bastante, né? Esse esse essa ideia.  
**Renato Zannon:** Pô, até para pegar um gancho que você comentou eh sobre essa inteligência de cobrança, Star Collections, né? e até pegar um pouco de visibilidade sobre na empresa, se você se você enxerga isso, eh, quem que toma essas decisões. Vou vou dar um exemplo, tá? Eh, eu quero fazer uma campanha paraa cliente adimplente agora, eh, quero mandar o boleto de forma adiantada porque, sei lá, vai vir quinto  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Renato Zannon:** dia útil aí, alguma coisa assim. Quero mandar para todo mundo antes. Hoje na empresa, quem decide fazer isso? Essa essa pessoa, ela tá em Fox ou ela tá em collection?  
   
 

### 00:20:21

   
**Cezar Gabriel Heinen Zaleski:** Bom, hoje isso eh vai para hoje quem toma essa decisão é é Finops, né? Quem dá o start, né? Que manda o boleto, né? Aí os stakeholder disso tá em cobrança, né? são eles que determinar, eu  
**Renato Zannon:** Ah.  
**Cezar Gabriel Heinen Zaleski:** vou cobrar desse jeito, daquele daquele jeito, né? Então,  
**Renato Zannon:** Угуm.  
**Cezar Gabriel Heinen Zaleski:** e eu vejo que tem um pouco disso, né? Penso você pegando até lá na na eh na lei de Conen, né? E eventualmente as nossos sistemas eles se organizam na forma que a nossa organização, né, se comunica, né? Então, eventualmente aqui, talvez no passado, eh, tinha muit é porque era muito focado em service, né? Então, era tudo service, tudo service e depois começou a separar, né? A gente entendeu que era muita  
**Aurelio Saraiva:** M.  
**Cezar Gabriel Heinen Zaleski:** coisa, né?  
   
 

### 00:21:01

   
**Cezar Gabriel Heinen Zaleski:** E aí  
**Renato Zannon:** Угу.  
**Cezar Gabriel Heinen Zaleski:** teve relax lá, teve collects e aí começou a separar isso e a gente tem todo esse ecossistema aí para lidar, né? Tá? Qualquer coisa é só falar,  
**Aurelio Saraiva:** Tá, eu tem eh que a gente tem pouco tempo aí, né, mas eu  
**Cezar Gabriel Heinen Zaleski:** tá?  
**Aurelio Saraiva:** queria entender eh onde que você enxerga aí na na  
**Cezar Gabriel Heinen Zaleski:** Угу.  
**Aurelio Saraiva:** estrutura casos de top, né, onde que entra ele dentro do processo aí, né? E até mesmo, por exemplo, eh, como que eu eu faço faço uma operação talvez de consignado, né, para quitar meu último empréstimo de auto e eu dar uma quitação num contrato anterior, né? Como é que eu faço essa essas operações? Porque no final eu tô lidando com uma cobrança, né? Eu quero liquitar aquele contrato, faz uma operação, né?  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** Eh, e é uma operação bem comum em em banco, né? Assim, eu faço uma, eu troco uma dívida por outra, né?  
   
 

### 00:22:08

   
**Cezar Gabriel Heinen Zaleski:** Uhum. Boa. Um bom ponto. Eu até trouxe aqui, vou começar pelo top, né? Eh, pensando, né, que eh cobrança, né? Então, tem todos esses canais e tudo mais. Ah, eu quero fazer um top, né? Então, pensando hoje como eh seria, né? Hoje tudo vem no componente aqui de long restructory, né? Barra a gente tem uma separa um um débito técnico de low com long restruct. A gente tá entendendo que foi feita uma quebra desnecessária, né? Os dois deveriam estar juntos, né? até coloquei aqui esse ponto de atenção, mas toda ind, né, de eh levantar a a as regras de eligibilidade ali para poder fazer uma uma renegociação com com os fundos de investimentos e depois startar o fluxo de assinaturas, né, que tá nesse cara aqui, ó, no SGM, né, eh vem para cá, né, que é basicamente controlar eh quem assina, quando que assina e depois aplicar essas enegs, né?  
   
 

### 00:23:01

   
**Cezar Gabriel Heinen Zaleski:** Então tá tudo aqui. Então eu enxergo que isso deveria ser um um output daqui para cair lá na BSP, né? Eu separei aqui BSP com SCD, né? Que hoje tá tudo junto lá, mas eu já tenho claro, né, que são coisas distintas, né? Então isso deveria eh startar um, até coloquei aqui, ó, solicitar desembolso para Top e geração de contrato paraações de consignado, né, eventualmente, né, pensando nas nas renegs ali de consignado, que foi o ponto que eu coloquei aqui, né, porque o que que acontece, né, agora com e consignado, eh, a gente vai bater na data prévia e vai descobrir que um cliente que foi rescindido, ou seja, ele tinha um contrato com a gente, foi desligado da empresa, agora ele tem um novo contr ele tem um um contrato de trabalho com outra empresa, né? Então, como ele tem um contrato de trabalho com outra empresa, eu posso ir eh ativamente lá e gerar um novo contrato para ele, né? Só que ele tem que assinar esse contrato.  
   
 

### 00:23:58

   
**Cezar Gabriel Heinen Zaleski:** A gente tá entendendo melhor como é que é esse fluxo ainda, né? Junto com a datapéf, que é coisa nova, mas no final vai ser um novo contrato em que eu vou ter que eh registrar ele na data prévia, né? Aí pensando aqui no topup, né, que é o ponto que você comentou, né? Então isso aqui seria um output paraa BSP para iniciar o topup, né, para basicamente eh fazer o desembolso. Hoje teria um grande impacto, né, eh porque eh Finops não trabalha dessa forma, né? Ou seja, o que eu quero dizer com isso? Eu pego um contrato e eh coloco mais grana nele e continuo seguindo com esse contrato, né? Hoje ele quita, que como é que funciona? Ele quita o contrato anterior e gera um novo contrato com o saldo acrescido, né? Ou seja, com a diferença que eu pedi, mais com quem eu estava devendo, né? Então, teria um grande impacto aqui, mas a gente entende que eh eu entendo, né, que esse impacto seria necessário eh ser importante, né, pra gente mudar esse paradigma ali, né?  
   
 

### 00:24:57

   
**Cezar Gabriel Heinen Zaleski:** E aí o outro ponto que você comentou, Orelha, é transformar um produto em outro, né? Basicamente isso, né? Eu tenho consignado e aí eu quero renegociar, eu quero quitar esse consignado, né? E vou dar minha casa aqui como garantia para pegar mais dinheiro, quito aquele e tudo mais. Eu entendo que seria nesse caminho também, né? Então eu teria que eh a partir dessa renegociação, eu teria um start aqui na na BSP. A o acho que home foi um exemplo ruim, né? Porque BSP até poderia, né? Mas SCD não desembolsa home, né? É SHP, né? Pode falar.  
**Aurelio Saraiva:** Eh, beleza. E dado isso, né, como que você tá e você imagina que Collection e Finops lidariam com eh processos adicionais da esteira de alto ou de consignado, né? Onde, por exemplo, eu preciso de validações de biométrica, no caso de de consignado, eu preciso de coleta de documento adicional, por mais que eu tenha ali, eu sou obrigatório, né?  
   
 

### 00:26:04

   
**Aurelio Saraiva:** Eh, ou no caso de auto, eu tenho que fazer outras validações lá, alguma execução de alguma política de crédito, porque eh como é que vocês imaginam lidar com todos esses cenários aí que de de produtos dentro desse fluxo aí, né? Eh, ou vocês  
**Cezar Gabriel Heinen Zaleski:** Ah,  
**Aurelio Saraiva:** tando replicar toda essa Ah.  
**Cezar Gabriel Heinen Zaleski:** ah, boa. É, pensando em em alto ali, né, eu até coloquei uma setinha aqui para bater lá em fin whisky para validar a política de crédito, mas pensando em, por exemplo, eu pensei no topap ali, né, ou naquelas naquelas reestruturações que eu comentei que eventualmente precisaria validar uma política de crédito, mas eu tô entendendo essa pergunta que é tipo, eu preciso eh passar pela experiência da da BU ali, né? Eu preciso  
**Aurelio Saraiva:** É,  
**Cezar Gabriel Heinen Zaleski:** validar mais  
**Aurelio Saraiva:** não  
**Cezar Gabriel Heinen Zaleski:** coisas,  
**Aurelio Saraiva:** é  
**Cezar Gabriel Heinen Zaleski:** né?  
**Aurelio Saraiva:** não não passar não passar perto do BU, tá? Mas eh assim  
   
 

### 00:26:53

   
**Cezar Gabriel Heinen Zaleski:** Угуm.  
**Aurelio Saraiva:** eh eh eu entendo que existe muita inteligência que a BU aporta, né? eh, de regras de se aquele carro eu posso aceitar ou não, né, por exemplo, ou se o consignado eu vou acessar. Eh, quais são os critérios para eu liberar um empréstimo consignado, eu tenho que ter biometria, eu tenho que ter documentoscopia obrigatórias, né? Ou seja, eu tenho, possivelmente eu tenha que executar aquela operação por alguma pequena parte da operação do produto, porque elas são especializadas nesse ponto, né? E não seramente só a gente risque, né? Talvez eu tenha que  
**Cezar Gabriel Heinen Zaleski:** Hum.  
**Aurelio Saraiva:** direcionar para uma experiência para complementar algo para ele validar dados bancários, porque talvez ele quer colocar dados bancários, né? E aí eu preciso de  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** uma avaliação de, ou seja, eu tenho um marenhado de possibilidades aí, né? Eh, nesse nesse caminho, né?  
**Cezar Gabriel Heinen Zaleski:** Ah, entendi. Tá. É, aí acho que eventualmente depende do canal aqui, né?  
   
 

### 00:27:47

   
**Cezar Gabriel Heinen Zaleski:** né? Então, por exemplo, pensando em recupera, eu vejo que não daria porque eu teria que ser uma uma experiência mais dentro de casa aqui, né? Então, pensando nisso, eu acho que dá para aproveitar eh do que foi feito ali no consignado, né, daqueles microfrontends, né, em que eu pego pequenos componentes e monto uma outra experiência. Poderia ser isso, né? Então, reaproveito o código ali ou eu posso eh gerar um link, um deep link, né, e a pessoa vai lá pr pra experiência, né, e segue lá. Só que pelo que a gente tá tô tô entendendo aqui, seria muito, né? Porque ele não precisa passar por todos os passos, né? Eu preciso só de pequenos pequenas etapas, né? Então eu poderia montar um uma outra experiência, né? Resumida  
**Renato Zannon:** Ou  
**Cezar Gabriel Heinen Zaleski:** ou reutilizando esses componentes, né?  
**Aurelio Saraiva:** Entendi.  
**Cezar Gabriel Heinen Zaleski:** Boa. Eh, o nosso tempo tá terminando. Posso continuar? O que que vocês preferem?  
**Renato Zannon:** acho que a gente vai ter que ir na real.  
**Aurelio Saraiva:** Pronto.  
**Cezar Gabriel Heinen Zaleski:** Tá. Ah, tá bom. Então, obrigado vocês aí pela pelo tempo me ouvir. Valeu, mano. Valeu você também.  
   
 

### A transcrição foi encerrada após 00:29:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr