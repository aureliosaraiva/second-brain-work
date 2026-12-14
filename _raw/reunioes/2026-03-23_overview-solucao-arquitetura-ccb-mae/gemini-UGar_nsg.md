# ð Observações  

 23 de mar. de 2026

## Overview solução Arquitetura CCB mãe

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Coradini Santos](mailto:mateus.coradini@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com)

Anexos [Overview solução Arquitetura CCB mãe](https://www.google.com/calendar/event?eid=MG10dWdrcTB0ZXExZ2QxZDU3bTAwNGVwM2QgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.9uld083385ct) 

  

### Resumo

O fluxo de contratos BSP Contracts e a estrutura CCB foram apresentados, detalhando a CCB mãe sem IOF para controle e a CCB filhote para aditivos de crédito, com ênfase no desafio do desacoplamento do sistema Banquinho para formalização e desembolso.  
  
**Fluxo BSP Contracts CCB**  
O fluxo de contratos BSP Contracts inicia com o opt-in do cliente para o serviço, gerando 2 contratos CCB: a CCB mãe sem IOF para controle jurídico na SCD e a CCB filhote com aditivos e o primeiro empréstimo. O processo exige o uso do endpoint V2 de cartão de crédito para a criação das estruturas no sistema Contracts.  
  
**Desacoplamento de Geração CCB**  
Discutiu-se a impossibilidade atual de desacoplar a geração da CCB do sistema 'Banquinho', pois o Contracts ainda depende dele para formalização e desembolso, dada a acoplagem contábil da SCD. A CCB mãe, que contém a garantia, será armazenada no BSP Colateral para que o Banquinho possa referenciar a garantia nos desembolsos das CCBs filhotes.  
  
**Centralização de Visibilidade LOAN**  
Foi decidido que o componente LOAN será o centralizador da visibilidade de contratos ativos, sincronizando dados de outros sistemas, como o BSP Colaterals, para evitar consultas em múltiplos repositórios. A proposta é que o LOAN se torne o repositório principal para consultas pós-originação, incluindo a associação da CCB mãe ao Loan Group.

### Detalhes

  - **Introdução ao Fluxo de Contratos BSP e Estrutura CCB**: Igor F A Rodrigues iniciou o fluxo explicando que o processo se inicia via "auto" para o serviço BSP Contracts, onde, ao o cliente realizar o \*opt-in\*, um \*endpoint\* V2 para cartão de crédito é utilizado, gerando dois números de contratos CCB ([00:00:00](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.pml84l86secd)). A estrutura prevê a geração de uma CCB "mãe" sem taxa de IOF, usada para controle, e uma CCB "filhote" com todos os aditivos e o primeiro empréstimo (\*first loan\*), sendo que ambos os arquivos são enviados para o banco para assinatura e alienação via CCB mãe ([00:02:36](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.njesz8tlilii)). A CCB mãe fica na SCD para controle jurídico e não pode ser cedida, mantendo a linha de crédito zerada, e a CCB filhote contém os dados de crédito ([00:04:03](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.mc4nwem43rqr)).
  - **Desacoplamento de Geração de CCB e "Banquinho"**: Aurelio Saraiva levantou a questão sobre a impossibilidade de desassociar a geração da CBB do sistema "Banquinho", o que é necessário devido ao acoplamento existente entre Contracts e "Banquinho" e o fluxo anterior, onde o "auto" fazia o processo via "Banquinho" antes de gerar o contrato em BSP Contracts ([00:04:03](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.mc4nwem43rqr)). André Paz esclareceu que, embora deva ser possível a separação, o BSP Contracts ainda não suporta outro bancarizador e precisa usar o "Banquinho" para formalização e desembolso, pois é onde o contábil da SCD está acoplado. O desafio reside em ter que replicar a estrutura no "Banquinho" para que eles entendam os desembolsos e o processo, mesmo que a rota via BSP Contracts exista para desembolso fora da SCD ([00:06:50](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.v0u1lfg5bcrv)).
  - **Localização e Função da CCB Mãe**: Aurelio Saraiva questionou por que a CCB mãe estava sendo criada dentro do "Banquinho", já que ela não tem caráter de desembolso. André Paz explicou que a CCB mãe contém as informações de garantia e que ela estará no BSP Colateral, que é um sistema satélite da SCD/“Banquinho”. A CCB mãe é necessária para que o "Banquinho" saiba qual garantia está sendo atrelada ao realizar os desembolsos das CCBs filhotes ([00:08:00](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.ru1tezqvgahp)).
  - **Estrutura e Fases da Criação de Contratos (Draft e Proposed)**: Mateus Coradini Santos explicou que o ponto de entrada é o \*auto-refin\*, que chama um novo \*endpoint\* V2 Contracts no BSP Contracts para iniciar a construção da estrutura CCB ([00:09:08](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.xhrt0zwpkzxj)). O processo envolve salvar um certificado de crédito, gerar um número de CCB e deixar os contratos "filho" e "mãe" em \*draft\*, criando a entidade \*credit certificate\*. Em seguida, o contexto é executado para a próxima etapa (\*proposed\*), onde começam as integrações com LOAN e "Banquinho" ([00:10:15](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.h56v4lx4uak7)).
  - **Integração com LOAN e Assinatura de Contratos**: Mateus Coradini Santos detalhou que, na etapa \*proposed\*, eles criam o \*Loan Group\* associado à CCB para que o ecossistema "Banquinho" e LOAN possa usar essa estrutura. O objetivo é, após a criação dos contratos mãe e filha em \*draft\*, acionar os sistemas para gerar o contrato e o PDF, usando o esquema "prestamista", onde uma CCB contém dois contratos no ClickSign ([00:11:37](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.6oicz3dm45ff)). Igor F A Rodrigues complementou que a criação da estrutura é para referência futura do \*Loan Group\* e que a estrutura proposta pelo Natan para assinatura, que utiliza regras de \*templates\* dentro do BSP Contracts, será mantida no MVP ([00:12:40](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.9oetceg5di91)).
  - **\*\*Flexibilidade de \*Templates\* de Contrato para o Futuro\*\***: Eduardo Costa destacou que o fluxo inicial é para \*auto equity\* com cartão de crédito, que é uma combinação específica de \*templates\* ([00:13:40](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.dp6wmahqsmnt)). No futuro, outras combinações (sem cartão, garantidor, reestruturação) podem levar a quase 10 \*templates\*, e seria ineficiente adicionar todas essas regras ao componente de contrato. A ideia futura é permitir que os produtos tenham flexibilidade para informar qual \*template\* deve ser usado ao solicitar a criação do contrato, o que seria benéfico também para o \*Home Equity\* ([00:14:52](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.wrb5t2qaak5j)).
  - **Progresso do Desenvolvimento e Próximos Passos (Discover)**: Mateus Coradini Santos resumiu que o desenvolvimento está ocorrendo em paralelo com BSP, e a equipe está agora entrando em \*discover\* para mexer no "Banquinho" e no BSP Colaterals. A prioridade foi montar a estrutura, criar a entidade no MongoDB, lidar com o certificado de crédito em BSP, e adiantar a LOAN para que a integração do \*Loan Group\* possa ocorrer no final do \*onboarding\* ([00:16:13](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.53s3rp7b2p4t)).
  - **Centralização da Visibilidade da CCB Mãe**: Aurelio Saraiva perguntou onde ficaria a visibilidade de quem tem contrato/CCB mãe. Mateus Coradini Santos indicou que a representação-chave está dentro do BSP Contracts ([00:17:24](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.vu4h8jse1lte)). Eduardo Costa sugeriu que o componente LOAN poderia ser o centralizador para contratos ativos, coletando dados de outros sistemas (como BSP Colaterals para \*gravame\*) para evitar que os consumidores de informação tenham que consultar múltiplos sistemas ([00:18:37](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.z87z3o3rbgvh)).
  - **Visão sobre a Centralização de Dados no LOAN**: Aurelio Saraiva concordou com a necessidade de centralizar a informação, expressando preocupação com a visibilidade no BSP Contracts, que eles consideram que deveria ser específico para a estrutura contratual ([00:18:37](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.z87z3o3rbgvh)). Eles sugeriram que a consulta deveria ser no LOAN (\*pós-originação\*), pois essa informação será necessária para outras estruturas, como reestruturação. André Paz confirmou que a proposta é sincronizar as informações em LOAN e que a referência de qual CCB mãe está associada ao \*Loan Group\* estaria lá, tornando LOAN o repositório para consulta ([00:19:49](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.opfh4bw5a77p)).
  - **Geração de CCB para Inadimplência e Regras de Assinatura**: Aurelio Saraiva discutiu o fluxo de inadimplência, onde a CCB mãe não é cedida e uma CCB filhote é gerada com aditivo para a fatura não paga. Igor F A Rodrigues e Mateus Coradini Santos confirmaram que uma nova CCB é gerada para a fatura não paga ([00:26:51](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.lbbl1zxamp2q)). Mateus Coradini Santos e Aurelio Saraiva mencionaram que o cliente já assinou a cláusula que permite a geração de contratos adicionais no contrato de \*auto equity\* (CCB mãe) ([00:27:54](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.6ivdhclx6bx2)). André Paz esclareceu que o termo do cartão de crédito é que permite a assinatura automática das CCBs de fatura, e a responsabilidade de acionar a geração da CCB para fatura atrasada é da área de Cartões ([00:28:58](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.l8au7vscwlqv)).
  - **Processo de Autoassinatura e Separação de Responsabilidades**: A CCB de fatura atrasada é uma CCB filhote. André Paz esclareceu que o termo que autoriza a autoassinatura é o termo de cartão de crédito e que o BSP Contracts não tem conhecimento da cláusula, apenas recebe o pedido para emissão da CCB ([00:30:21](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.cpkqo78c21u3)). O signatário da CCB filhote gerada pelo atraso é a Pomelo, e o Contracts apenas segue o fluxo de assinatura com o signatário. Aurelio Saraiva levantou a preocupação de que a distribuição das regras de assinatura para fora do Contracts, como a validação de autoassinatura, transfere a responsabilidade para a Unidade de Negócio (BU), enquanto Contracts possui a cláusula contratual ([00:31:16](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.s1lzmkmfhf4l)). André Paz defendeu que o Contracts deve gerenciar a autoassinatura com base em quem é o signatário, com um módulo de integração específico para fluxos automatizados, mantendo o \*trigger\* de criação da CCB fora do Contracts ([00:32:17](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.b6yrvcfx05ou)).
  - **Próximos Passos e Documentação**: Mateus Coradini Santos reiterou que o fluxo pode sofrer mutações devido aos \*discovers\* em andamento. Eles concordaram que precisam começar a documentar os desenhos e o fluxo na \*wiki\* para garantir que todos na equipe compreendam o que está sendo desenvolvido ([00:35:28](https://docs.google.com/document/d/1wmI_bIxgH6fHhRfUagEwu2szWDGIPmg3LDhUGar_nsg/edit?ouid=108913238464406425154#heading=h.d4iuidphsfdr)).

### Próximas etapas sugeridas

  - Aurelio Saraiva conversará com Sergio Orugian Scudelari Telles sobre o fluxo de regeração do contrato das cobranças adicionais.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NJJW-ThHOIzrIqjY8e4oDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 23 de mar. de 2026

## Overview solução Arquitetura CCB mãe - Transcrição

### 00:00:00

   
**Mateus Coradini Santos:** Deixa eu pegar aqui.  
**Igor F A Rodrigues:** Ali a gente com base nele a gente consegue  
**Aurelio Saraiva:** M.  
**Igor F A Rodrigues:** M.  
**Mateus Coradini Santos:** Caliber não tá no mira, tá no Scaliber, né?  
**Sergio Orugian Scudelari Telles:** Não.  
**Mateus Coradini Santos:** Voltado miro. Deixa eu ver meus favoritos aqui. Só um minutinho, pessoal. Achei não, Igor. A tô com os boards aqui.  
**Igor F A Rodrigues:** Tá?  
**Mateus Coradini Santos:** Deixa eu dar uma olhada no nosso chat  
**Igor F A Rodrigues:** Ah, mas aí eu vou falando aqui,  
**Mateus Coradini Santos:** lá.  
**Igor F A Rodrigues:** eh, aí até a gente encontrar ali a parte da do diagrama. Bom, inicialmente a gente vai via a auto para o serviço de BSP Contracts. Então, a gente tem um um uma condição onde que ao ao cliente fazer o  
**Aurelio Saraiva:** Ô, ô, Igor,  
**Igor F A Rodrigues:** optim não porque o o ainda não  
**Aurelio Saraiva:** você tá compartilhando alguma coisa? Ah, tá.  
**Igor F A Rodrigues:** encontrou aí.  
**Mateus Coradini Santos:** Tô procurando aqui.  
**Aurelio Saraiva:** Ah, tá.  
   
 

### 00:02:36

   
**Aurelio Saraiva:** Não, beleza. Sai aqui.  
**Mateus Coradini Santos:** M.  
**Igor F A Rodrigues:** Então eu tô fazendo uma uma introdução ali do fluxo.  
**Aurelio Saraiva:** Não, não. Beleza.  
**Igor F A Rodrigues:** Então ele faz o optin da do assim nesse momento a gente tem um um end point da versão V2 próprio para eh cartão de crédito. Então toda a estrutura ali já tá modelada para para CCB mãe, para CCB filho. Então, nesse momento, a gente gera dois eh dois números de contratos ali. Um que vai ser paraa parte de CCB mãe, sem taxa de OF, toda só paraa questão mesmo de controle dessa CCB Filhote. Então, CCB Filhote vai ser um first low já com todos os aditivos que precisam eh ser inclusos e a gente manda paraa assinatura desse cliente, né? Nesse processo a gente eh encaminha para pro banquinho que é o hoje tá em Bank. E nesse momento ali a gente faz para CCB mãe, a gente vai mandar os dois arquivos, manda para pra aplicação do banquinho e nesse momento a gente faz a alienação via CCB mãe e a CCB filho é encaminhada para para FOPS para faz aplicação, faz um board and lawin servic ela para para o fundo Fidic, né?  
   
 

### 00:04:03

   
**Igor F A Rodrigues:** né? Então, a gente também deixa uma configuração eh no primeiro momento para deixar explícito eh quem vai ser o warner. Por exemplo, CCB mãe fica na scd, ele não pode ser cedido paraa questão de controle jurídico ali, né? E o ajuste também da linha de crédito dele fica zerado na CCB mãe. Quem tem esses dados é o C, é a é o filhote. Aí a gente consegue atualizar a CCB mãe em seguida. Esse é um um fluxo ali bem alto  
**Aurelio Saraiva:** Tá. Ô,  
**Igor F A Rodrigues:** nível.  
**Aurelio Saraiva:** uma uma dúvida. Eh, a gente ainda não consegue desassociar a geração da CCB com o banquinho, né? a gente ainda precisa dessa amarração aí com com banquinho, tá? Em si, porque eu entendo que nesse modelo com banquinho aí é é colocar home na no processo depois, né? Sabe, eu começo a ter alimentação, teria que começar a jogar contrato de home para dentro do banquinho, né? Sendo que eu o ban ele não passa pela scd, né? Aí é uma uma dúvida, tá gente?  
   
 

### 00:05:14

   
**Igor F A Rodrigues:** Bom ponto. E ainda não foi desenhada essa parte para deixar apartado esse fluxo da da CCB pro banquinho. Hoje a gente tem uma uma estrutura muito acoplada ainda entre contrats e banquinho, principalmente porque antes auto fazia via banquinho para depois gerar o contrato em BSP Contracts. Então tem essa ainda essa esse esse alto nível de acompano. Então respondendo direto pergunta,  
**Aurelio Saraiva:** У  
**Igor F A Rodrigues:** ainda não temos ainda essa solução ainda de separar essa parte. Eh, hoje hoje os fluxos eles ainda tão bem bem  
**Aurelio Saraiva:** Угу.  
**Igor F A Rodrigues:** bem bem complexo ali dentro do banquinho para separar e abstrair isso ainda. Não sei se alguém tem algum ponto aí. Andre  
**André Paz:** Cara, tá tá tá tendo um pouco de ruído aí na na colocação como você tá fazendo, cara. que eu assim, a gente tá desenhando uma esteira nova de alto, então o problema do legado lá para esse ponto específico, ele devia interferir pouco.  
**Igor F A Rodrigues:** M.  
**André Paz:** A gente tem a camada do BSP Contracts ali razoavelmente extraída pra nova esteira, o que significa que gerir a parte contratual deveria estar acontecendo no BSP Contracts. A questão com o banquinho realmente nesse desenho da nova esteira, ela aparece especificamente quando a gente segue pra linha de formalização e desembolso.  
   
 

### 00:06:50

   
**André Paz:** Então assim, deveria dar para ter uma separação sim, só que qual que é o problema hoje o BSP Contrax não tem preparação para lidar com outro bancarizador. Então ele tá viciado em manda para banquinho. a gente precisa passar pelo banquinho e fazer o processo dentro do banquinho, especificamente, porque é lá no banquinho onde a gente tem tudo que tá acopulado ao contábil da SCD, então tem que passar por lá quando a gente for fazer desembolso. Não tem, não tem como a gente, enfim, né, seguir por uma linha diferente. Mas o que eu entendi da pergunta do Aurélio, pelo menos assim, dá dá para desacoplar, só que qual que é o problema? A gente tem que desenhar toda a esteira de como é que a gente pluga na a, eu esqueci o nome novo dela lá agora. Certo? Mas deveria dar para desacopular, sim. Qual que é o problema? A gente tá tendo que replicar toda essa estrutura dentro do banquinho para poder fazer as coisas se  
**Aurelio Saraiva:** Угуm.  
**André Paz:** conversarem, pro banquinho entender os desembolsos, entender o processo inteiro, ele vai precisar conhecer a estrutura também. A gente não vai escapar de fazer isso. Mas a gente teria a rota pelo BSP Contract, sim, para poder fazer desembolso fora da SCD.  
   
 

### 00:08:00

   
**André Paz:** Só que isso  
**Aurelio Saraiva:** Não. Sim. É, mas a meu dúvida é assim, eh, por que que a gente tá criando a estrutura, né, de de CCB mãe, né, dentro do banquinho, né, tipo, eh, eu entendo que ela não funciona, ela ela, por exemplo, ela não tem caráter de desembolso, não tem nada, né? Eu já poderia estar nascendo fora, né? E eu poderia estar mandando só o banquinho, só aquilo que eu tenho amarração com fluxo de desembolso, né,  
**André Paz:** É porque quando a gente fala dentro do banquinho e a parte do contábil,  
**Aurelio Saraiva:** né?  
**André Paz:** a CCB mãe é aonde estão as informações de garantia. Não é que vai est dentro do banquinho a CCB mãe, provavelmente vai est dentro do BSP Colateral.  
**Aurelio Saraiva:** OK. Tá dentroado. Tá fora. Não tá dentro do banquinho.  
**André Paz:** É, não é o sistema do banquinho, mas tá dentro da SCD. É porque o colateral é um sistema satélite do banquinho ali, o controle das garantias especificamente ele tá ele tá fora. É mais por causa disso, assim, não é que a gente vai mandar a CCB mãe pro banquinho porque de fato não tem desembolso, mas pro banquinho saber fazer os desembolsos das CCBs filhas, filhotes, ele tem que saber qual garantia tá sendo atrelada.  
   
 

### 00:09:08

   
**André Paz:** Isso ele vai pegar do da informação da CCB mãe que vai estar em coláteros.  
**Aurelio Saraiva:** Uhum. Tá. Não, tranquilo. Segue aí, segue aí. Tem mais perguntas. Posso perguntar depois?  
**Mateus Coradini Santos:** Boa, consegui o desenho aqui. É, tá no nosso drau aí. Eu eu tava procurando no Miro. No Miro eu nunca ia achar. Vamos lá. Eh, quando a gente começou o desenvolvimento, todas as caixinhas vermelhas aqui explicando para vocês, pessoal, todas as caixinhas vermelhas foram pontos de dúvida ou pontos de que a gente precisaria atuar como um discover para entender como iria ser, né? Mas aqui a o ponto de entrada, voltando aquela primeira pergunta, ponto de entrada é auto refim, né? A refim vai chamar um novo end point BSP contracts, tá? Esse novo end point acho que foi um desenho até do Nathan, né, Natã, que é esse aqui, V2 contracts. E aí ele vai disparar o processo de construir todo o todo nova estrutura de CCB, né?  
   
 

### 00:10:15

   
**Mateus Coradini Santos:** Então eu vou ter um um certificado de crédito, vou salvar isso como um certificado de crédito, né? E dentro desse certificado de crédito eu gero um CCB number, né? Um credit credit CCB number e base de CC number,  
**Aurelio Saraiva:** О.  
**Mateus Coradini Santos:** né? Com isso, a gente começa a deixar o contrato eh filho e mãe em draft, né? Essa é a primeira, acho que etapa que a gente tava fazendo aqui, tá, Aurélio?  
**Aurelio Saraiva:** Угуm.  
**Mateus Coradini Santos:** Criando de fato a entidade eh crédito certificate, tá? Então, nesse momento, eu crio essa entidade, crio a estrutura relacional, né, desse crédito certificate, gero o número para ele e começo a executar o contexto, né, que é para fazer eh toda a geração do do próximo estado, né? Então, quando a gente coloca ela em proposed, que é a etapa que a gente vai chegar aí agora no final, a gente vai começar as integrações. A primeira é com lowa, né, e depois com o banquinho. Com lowa a gente até tô com PR depois para passar para você, André, que a gente criou aquela estrutura de utilizar a linha de crédito lá dentro, né?  
   
 

### 00:11:37

   
**Mateus Coradini Santos:** Então, a parte eu já crio a Loan Group associado àquela CCB, né? aquele certificado de crédito para que depois eu possa usar esse  
**Aurelio Saraiva:** M.  
**Mateus Coradini Santos:** ecossistema banquinho Luan, né, colaterals aqui para poder usar aquele cara, né? E aí a gente tava nessa, basicamente nessa etapa, tá? Depois que eu que eu criei o contrato, criei mãe e filha, deixei em draft, agora eu vou começar a acionar os caras para de fato gerar o contrato, gerar o PDF, né? E aí o que o pessoal comentou? Eles querem no esquema do prestamista. Então eu tenho uma CCB só que tem dois contratos lá dentro da Click Sign. E aí a gente tava parando nessa etapa.  
**Aurelio Saraiva:** Entendi.  
**Mateus Coradini Santos:** O último discover foi nessa etapa.  
**Aurelio Saraiva:** Mas aí uma dúvida. Eh, contrato contrato ainda tá em draft,  
**Mateus Coradini Santos:** Claro.  
**Aurelio Saraiva:** mas a gente tá criando lá na na long já. Não. Não,  
**Mateus Coradini Santos:** Hum.  
   
 

### 00:12:40

   
**Aurelio Saraiva:** a gente só tá querendo na lon quando eu vou fazer o processo de onboard,  
**Igor F A Rodrigues:** Não,  
**Mateus Coradini Santos:** Quando isso,  
**Aurelio Saraiva:** né?  
**Mateus Coradini Santos:** quando eu disparar o depois que ele assinar,  
**Aurelio Saraiva:** Ah,  
**Mateus Coradini Santos:** tá?  
**Aurelio Saraiva:** tá.  
**Mateus Coradini Santos:** Поско  
**Igor F A Rodrigues:** a gente só tá eh só tá criando a estrutura para quando a gente for criar a longo grupo para fazer a referência da CCB mãe para ela saber qual que vai ser cedido ali. Então a gente já tá preparando essa estrutura ali.  
**Mateus Coradini Santos:** Isso. Всё.  
**Igor F A Rodrigues:** A, a partir da assinatura, eu posso dar o o o complemento, porque a gente tava conversando hoje cedo ali junto com o Natan, né, como que vai ser mantida a estrutura ali. Eh, acho que o Natan pode comentar como que tá hoje, né, a versão, né, e a gente vai manter essa linha que ele propôs ali. Você quer comentar um pouquinho, Natã, sobre da questão é da assinatura e  
**Natan Rodrigues De Oliveira:** de assinatura,  
**Igor F A Rodrigues:** tal.  
**Natan Rodrigues De Oliveira:** não? Beleza. É o que a gente, o que a gente conversou há há um tempo atrás e algum refinamento em um cartão de crédito, é que hoje BSP Contracts tem a tem regras de templates dentro dele, né?  
   
 

### 00:13:40

   
**Natan Rodrigues De Oliveira:** Ou seja, a BU cria os templates lá do lado de PSP Contracts. E a partir desses templates, a gente que entende quais templates vão dentro de um, quais eh documentos vão dentro de um envelope para um determinado produto. E aí a ideia é que a gente faça uma V2 no futuro pra gente poder receber esses templates de acordo com Abu, né? Eu acho que foi o foi o Edu que trouxe ali algumas questões de autofim e também home, né? E por isso que a gente tinha que fazer esse desacoplamento. Mas nesse momento vai ser assim, né? Assim como consignado, a gente tem uns templates aqui dentro de casa.  
**Aurelio Saraiva:** Угу.  
**Natan Rodrigues De Oliveira:** Quando a gente receber a solicitação de criação de cartão de de eh CCB Auto equity com cartão de crédito, a gente vai juntar esses dois documentos e enviar o cliente, tá?  
**Eduardo Costa:** É porque assim, esse primeiro fluxo é auto equity, eh, com cartão de crédito. Aí tem um uma combinação de template, né? No futuro a gente pode ter alto sim cartão. Aí isso a gente tá falando de auto primeiro contrato. Aí a gente pode ter um segundo participante que é a figura do garantidor. Aí já muda o template de contrato.  
   
 

### 00:14:52

   
**Eduardo Costa:** Aí no futuro a gente vai ter processos de reestruturação, que são as operações de top que podem ter contratos diferentes de equitação,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** de editivo, ter garantidor ou não. Então, se a gente juntar todas essas combinações, sei lá, talvez a gente chegue a quase 10 templates de contrato. E a gente comentou que seria ruim a gente sempre ficar adicionando essas regras de produto dentro do componente de contrato. E até pensando no futuro, né, quando o home puder usar essa estrutura, home tem uma eh pode ter até seis participantes diferentes e aí também tem mudanças no contrato, tem top também. Então, eh, a ideia é que pro futuro os produtos tm a flexibilidade de fazer o cadastro ali, etc., dos templates de contrato e na hora que eles forem solicitar a criação do mesmo, eles possam informar qual que é eh o template que que vai ser usado.  
**Aurelio Saraiva:** Boa. Para mim também faz sentido também.  
**Mateus Coradini Santos:** Mas por enquanto no MVP eu entendo que a gente vai partir para estratégia que já existe hoje, né?  
**Aurelio Saraiva:** É isso. Não vai mudar muita coisa  
**Mateus Coradini Santos:** É,  
**Aurelio Saraiva:** aí.  
**Igor F A Rodrigues:** Exato.  
**Mateus Coradini Santos:** mas bom ponto do E aí, como a gente tá seguindo aqui, tá, pessoal?  
   
 

### 00:16:13

   
**Mateus Coradini Santos:** Eh, a gente tá construindo em paralelo com BSP. Acho que o Natan fez alguns comits semana passada. Acho que aí a gente entrou, fez alguns comits também. Ah, eu mexi um pouquinho na loa, tem que mandar para o André revisála para mim. Então, nesse meio aqui agora a gente vai começar a mexer no banquinho e no BSP coláteros, pelo que eu entendi essa semana, tá? Então, a ideia é ir construindo e vendo a necessidade de discover nesses outros módulos aqui que estão relacionados. Mas como ficou? Primeiro a gente tava montando a estrutura mesmo de criar o a entidade banco Mongo TB, recuperar, saber lidar com o certificado de base de crédito aqui em BSP, já adiantar, tentar adiantar a LOAN aqui para no final do onboarding a gente conseguir fazer essa integração, né, do LAN group e vai entrar em discover nesses caras aqui. Então esse é o resumo do que rolou semana passada. vai entrar nessa aí. Eu tô com a luz bem na minha cara aqui. Deixa eu fecher a janela.  
   
 

### 00:17:24

   
**Aurelio Saraiva:** Tá? E aí, eh, se a gente precisar, por exemplo, ter visibilidade aí de quem tem contrato, quem tem CCB manhã, onde é que isso vai tá? no banquinho, no BSP contract, onde que o onde que vai tá essa essa representação aí de quem tem CCB moinha?  
**Mateus Coradini Santos:** dentro de BSP contracts, pelo que eu entendo,  
**Aurelio Saraiva:** Eu  
**Mateus Coradini Santos:** né? Apresentação chave é dentro de BSP Contracts,  
**Aurelio Saraiva:** poderia então lá eu poderia vir com person e  
**Mateus Coradini Santos:** né?  
**Aurelio Saraiva:** descobrir que aquela person ou aquela e tem uma CCB mãe.  
**Mateus Coradini Santos:** Sim, sim.  
**Igor F A Rodrigues:** Isso.  
**Mateus Coradini Santos:** Foi  
**Eduardo Costa:** Então, uma dúvida, eh, a gente não poderia usar o componente de L para ser esse centralizador dos contratos ativos, porque hoje eu imag eu eu consigo imaginar que ele é o componente mais fácil  
**Aurelio Saraiva:** M.  
**Eduardo Costa:** de eu perguntar dado uma pessoa Quais são os contratos que estão ativos? A ver até o histórico do que foi cedido ou não. Tudo bem que aí hoje ele tem vários dados. A gente tava até comentando uma necessidade de cartão de crédito lá na frente que quando o necessário desbloquear o cartão, a gente vai ter que confirmar se o gravam foi feito.  
   
 

### 00:18:37

   
**Eduardo Costa:** A informação do gravam não tá em LOA, mas tá emos componentes ali, tipo SP coláteros. Mas a gente poderia fazer com que lowa continuasse sendo centralizador, ele coleta esse dado algum outro sistema e retorne. A dúvida é se o LOA não poderia ser de fato esse centralizador. Então, se eu quiser saber informações de receber mãe e filha, eh, eu obtenho isso a partir dele. Mesmo que ele não tenha eh esse dado persistido, ele possa constar outros sistemas, mas só para não ficar essa questão de quem for consumir as informações vai ter que saber consumir no sistema A, no sistema B, no sistema C. Mas pra gente ter uma figura assim centralizadora nesse contexto de de portfólio, sabe?  
**Aurelio Saraiva:** É, eu eu eu concordo assim, talvez a gente vê alguma alguma outra forma de centralizar isso, né? Me preocupa estar dentro de BSP Contract, né? Porque para mim BSP Contrack deveria ser um negócio muito eh muito específico para estatura de contrato, né? E hoje a gente tá com várias amarrações ali dentro, com fluxo de bolso de gravame, né? Eu deveria eh ser capaz de eh gerar um contrato aleatório e fazer uma uma uma assinatura sem dependência de produto, sabe? Para mim é isso que ele deveria fazer, né?  
   
 

### 00:19:49

   
**Aurelio Saraiva:** E claro,  
**Mateus Coradini Santos:** M.  
**Aurelio Saraiva:** eh eu entendo que ele tem toda uma amarração ali com outras coisas que a gente não consegue fazer agora, né? Mas talvez a gente tem que pensar nessa parte desse CB aí, né? Eh, onde é que eu consulto isso, né? E me parece mais razoável hoje em consultar isso no pós, né? Eh,  
**Mateus Coradini Santos:** Ja.  
**Aurelio Saraiva:** e não no encontros, porque é porque a gente vai precisar disso para outras estruturas, né? Como, por exemplo, reestruturação, né? Que vai precisar conhecer a estrutura contratual do contrato do do cliente para poder seguir com as propostas também,  
**Mateus Coradini Santos:** Certo.  
**Aurelio Saraiva:** né?  
**Mateus Coradini Santos:** Uhum.  
**André Paz:** Mas é por isso que a proposta é sincronizar essas informações em com os longs lá depois. Aurélio, a informação, eu ia comentar sobre isso, vai tá disponível lá,  
**Mateus Coradini Santos:** Isso.  
**André Paz:** só que a gente não estaria mandando absolutamente tudo para dentro do contexto de LAN.  
**Aurelio Saraiva:** M.  
**André Paz:** A gente teria em Lowan a referência de qual é a CCB mãe que tá associada ao Lowan Group.  
   
 

### 00:20:42

   
**André Paz:** E todos os loans então que foram gerados abaixo dela teriam que estar associados a esse LAN Group. A gente precisa fazer essa amarração lá em LAN. E lan pode ser perfeitamente o repositório aonde a gente consulta isso. Inclusive é o lugar mais fácil da gente detectar e fazer um levantamento, fazer um dashboard, por exemplo, de quantas CCBs falta a gente migrar pra gente ter uma estrutura completa de CCBs mães ali. É, o legado vai tá lá, é só a gente tomar o cuidado de cadastrar de uma forma que a gente sabe que o contrato tem CCB mã e não é a estrutura antiga de long que tava sendo usada para isso, que era de top com aditivo lá de alto funciona. Dá pra gente pensar ali nas amarras. A única questão é que a CCB mãe tem que continuar lá no Contrax, que é o o repositório que realmente tem o documento, né? a gente não vai transferir o documento para lá. E eu acho que a maior dificuldade aí tá exatamente em que de alguma forma contracts tem que saber casar qual é a CCB mãe da da filhote que tá sendo gerada, ou pelo menos é como eu tô entendendo que tá o desenho hoje. A gente precisaria desacoplar isso e delegar para o clientar as decisões e tá sujeito a possíveis erros de tentar gerar uma CCB filhote da CCB mãe errada, por exemplo.  
   
 

### 00:21:58

   
**André Paz:** Assim, o problema precisa ser transferido pra camada client. Aí a gente talvez consiga remover inteligência de cônics e não precisar lidar com isso.  
**Mateus Coradini Santos:** E respondendo um pouquinho mais também dando mais um pouquinho de contribuição, eh, a LONO, ela vai ficar associada a um a um um contrato PF, né? E dentro da loan, acho que o Laan Group vai representar isso também com Person ID, né? Então, eu vou criar um low group específico de linha de crédito com o o a chave daquela personal ID PF, né?  
**Aurelio Saraiva:** inclusive com múltiplos participantes. Não. Uhum. É, não é só home, tá? A gente tem o alto também.  
**Mateus Coradini Santos:** que inclui mais de um  
**Aurelio Saraiva:** Sim.  
**Mateus Coradini Santos:** participante.  
**Aurelio Saraiva:** Tá. alto também tem múltiplos participante aí,  
**Mateus Coradini Santos:** Tá, vou dar uma  
**Aurelio Saraiva:** então,  
**Mateus Coradini Santos:** olhada. Mas aí eu entendo que fica, a gente tem referência nas duas plataformas, tá, Aurélio? Tanto contou, tá?  
   
 

### 00:23:23

   
**Aurelio Saraiva:** não, não, tranquilo. Só para lembrar disso aí.  
**Mateus Coradini Santos:** Uhum. Que mais? Podem perguntar aí se vocês tiverem alguma. Deixa eu passar o desenho um pouquinho paraa frente aqui que a essa parte do serving ainda tá com uma interrogação ali do que a gente vai fazer lá, né?  
**Aurelio Saraiva:** M.  
**Mateus Coradini Santos:** Essa parte precisa saber identificar o produto, né? Se ele tá com com o cartão ou sem o cartão. A gente já gravou essa informação na LAP no application. A gente gravou essa informação no Lowan Group e também tem BSP, né?  
**Aurelio Saraiva:** Угуm.  
**Mateus Coradini Santos:** Então a ideia que serve se eu utilize pelo menos uma dessas plataformas para entender aonde tá. Eu acredito na low application, né? Para identificar produto com o cartão seria low application.  
**Aurelio Saraiva:** É, tem, é, tem isso lá, né?  
**Mateus Coradini Santos:** Mas  
**Aurelio Saraiva:** É, a gente tem que pensar numa forma depois aí de organizar melhor essa parte de cartão dentro do L application, né?  
   
 

### 00:24:48

   
**Aurelio Saraiva:** Porque a a estatura que foi criada lá, ela foi criada para ser temporária, né? Para poder informar,  
**Mateus Coradini Santos:** exato.  
**Aurelio Saraiva:** para poder informar eh BSP Contract, né? Eh, na geração na geração,  
**Mateus Coradini Santos:** Partes do processo.  
**Aurelio Saraiva:** na geração do contrato, né? Ele não foi feito para ser utilizado em outras camadas, como long service e tudo mais,  
**Mateus Coradini Santos:** Угу.  
**Aurelio Saraiva:** né? Até porque aquela a estrutura ali, ela pode simplesmente desaparecer daqui a pouco. Aí eu tenho que ficar caçando um monte de local para poder descobrir quem vai quebrar, né? Mas só um adendo aí,  
**Mateus Coradini Santos:** Uhum.  
**Aurelio Saraiva:** né? De a gente ter que pensar em como resolver isso depois, tá?  
**Mateus Coradini Santos:** Tá. Ficar esperto no que usar nesse servicinho aqui a gente não sabe ainda,  
**Aurelio Saraiva:** É,  
**Mateus Coradini Santos:** tá?  
**Aurelio Saraiva:** é, eu acho que assim, eh, a gente tem que pensar alguma estrutura, pelo menos em pós originação, como é que a gente registra corretamente a informação de cartão, né, L application que tá com a estrutura temporária ali, né?  
   
 

### 00:25:47

   
**Mateus Coradini Santos:** Uhum. Aí falando um pouco mais sobre Lon aqui, a gente tá mantendo o agrupamento do vencimento, né? A gente valida isso também, né? O cara não pode passar, se eu não me engano, eu passei pelo código do da LOA lá, né, André? Ele ele não deixa passar uma data diferente da mãe, né? Então, se eu se os próximos aí, o que a gente tá já tá falando de faturamento, né? Essa parte tá um pouco fechada no mapa aqui pra gente ainda, né? Eh, mas quando ele faturar tem que ser a mesma data de vencimento do contrato mãe, né? Então isso já garante pelo group aqui na loan. Ah, que mais? Acho que o tem de agrupamento e de desagrupamento a gente já tinha, né? quando em um contrato de top, ele já fazia isso.  
**Aurelio Saraiva:** Tá. Não,  
**Mateus Coradini Santos:** Pode falar,  
**Aurelio Saraiva:** legal.  
**Mateus Coradini Santos:** pode  
**Aurelio Saraiva:** Não, não.  
   
 

### 00:26:51

   
**Aurelio Saraiva:** Eh, eh,  
**Mateus Coradini Santos:** falar.  
**Aurelio Saraiva:** e aí eu tinha comentado ali, não, assim, a CCB mãe, ela não vai ser eh cedita, né? a gente vai ceder só as filhas, então ela vai ficar do nosso lado ali eternamente.  
**Igor F A Rodrigues:** Exato.  
**Aurelio Saraiva:** E aí quando a gente tiver, por exemplo, inadiplência no cartão, a gente vai gerar uma uma CCB um aditivo,  
**Igor F A Rodrigues:** Uma CCB com aditivo.  
**Aurelio Saraiva:** uma CB, uma CCB nova ou um aditivo CB nova,  
**Igor F A Rodrigues:** É uma CCB nova com eh referente a a aquele aquele pelo menos  
**Aurelio Saraiva:** né?  
**Igor F A Rodrigues:** é onde que eu tô lembrado, ele é atualizado. É sobre isso. É, vai ter uma CCB nova referente à aquele aquela fatura não paga. E aí a gente vai criar as parcelas ali para que esse cliente aí quem vai ser o assinante vai ser o o fornecedor. A gente pega e ele assina e a gente emite esse esse esse essa  
**Aurelio Saraiva:** Certo?  
**Igor F A Rodrigues:** CCB.  
**Aurelio Saraiva:** E aí essa CCB filhote, ela que vai ser gerada na a gerar uma CCB filhote,  
   
 

### 00:27:54

   
**Igor F A Rodrigues:** Uhum.  
**Aurelio Saraiva:** uma inadiplência e todo esse fluxo passa novamente pro BSP contract que verifica o processo e segue novamente.  
**Igor F A Rodrigues:** Exato.  
**Aurelio Saraiva:** Mas e aí? E a assinatura do cliente? Eh, você não tem assinatura do cliente nesse caso, né?  
**Mateus Coradini Santos:** pelo que a gente entendeu,  
**Igor F A Rodrigues:** Não  
**Mateus Coradini Santos:** não, ele ele já seou a cláusula que permite fazer isso no no  
**Igor F A Rodrigues:** é  
**Mateus Coradini Santos:** contrato do autoequity, né?  
**Igor F A Rodrigues:** confesso que eu não entrei nesses detalhes ainda, tá? Não desenhei esse mapa  
**Mateus Coradini Santos:** Ah, eu entendi isso, tá, Igor?  
**Igor F A Rodrigues:** ainda.  
**Mateus Coradini Santos:** Aí o Sérgio acho que tá pode me corrigir.  
**Aurelio Saraiva:** É, se eu não me engano, tem a cláusula realmente, né, da CCB mãe, tem a cláusula que eu posso gerar quantos contratos quiser por baixo,  
**Igor F A Rodrigues:** Eh, na na estrutura a gente já permitiu isso,  
**Aurelio Saraiva:** né?  
**Igor F A Rodrigues:** né, na hora da criar CCB filho para referenciar CCB mãe. Então, eh, a primeira com a ftilow com, eh, com todos os termos ali que ele aceitou e as seguintes seriam que conforme ele ficou gerando dívida ou querendo algo  
   
 

### 00:28:58

   
**Aurelio Saraiva:** Ô, eh,  
**Igor F A Rodrigues:** Mais  
**Aurelio Saraiva:** quem que vai ficar responsável por gerar esse contrato aí, essa CCB de dívida vai ser FINOPS ou vai ser o a parte de cartão? Sérgio, He.  
**André Paz:** Só comentar que na verdade é o termo do cartão que permite essa assinatura automática, tá? O caso do da CCB de auto que vem um empréstimo junto com cartão,  
**Aurelio Saraiva:** Угуm.  
**André Paz:** tem três documentos que o cliente tem que assinar. Ele tem que assinar a CCB mãe, ele tem que assinar a CCB filhote do empréstimo que ele pediu e ele tem que assinar o termo do cartão. Quem autoriza que depois a gente emita CCBs para faturas que não forem pagas é o termo do cartão. E aí é uma responsabilidade do escopo de cartões. Cartões tá gerindo a fatura. Uma vez que fartura tá atrasada, cartões precisa submeter para contracts ali o processo dessa assinatura de da CCB de fatura atrasada para seguir o fluxo.  
**Sergio Orugian Scudelari Telles:** É, eu concordo que é cartões que vai informar quando houver um atraso.  
**Aurelio Saraiva:** Mas assim, se se ali eh a o processo automatizado, né, assim, que o cliente tá assinando, dizendo que pode gerar uma fatura adicional, ela tá numa CCB filhote, teoricamente não tá na CCB, mãe,  
   
 

### 00:30:21

   
**André Paz:** É uma CCB filhote.  
**Aurelio Saraiva:** é uma CD filhote,  
**André Paz:** A gente emite uma CCB filhote com o saldo atrasado da fatura que converteu em  
**Aurelio Saraiva:** tá? E aí,  
**André Paz:** CCB.  
**Aurelio Saraiva:** eh, como é que BSP Conc vai gerenciar esse processo, né? Porque assim, eh eh a cláusula que autoriza a criar uma assinatura, um contrato sem assinatura, ela tá numa CCB filhote. Eh,  
**André Paz:** Não,  
**Aurelio Saraiva:** como é  
**André Paz:** a cláusula que autoriza é um termo de de cartão de crédito que cartão de crédito tá gerindo e foi assinado junto com os termos das CCBs.  
**Aurelio Saraiva:** M.  
**André Paz:** Por isso que eu tô falando que é escopo de cartão de crédito. Cartão de crédito vai gerir fatura. Uma vez que fatura atrasada, cartão de crédito vai emitir o pedido de CCB para Contrax. Contrax não sabe disso. O que Contrax vai saber é que ele tá emitindo uma fatura de CCB que tem que ser assinada pela Pomelo.  
**Aurelio Saraiva:** Угуm.  
**André Paz:** O signatário do do da CCB filhote que foi gerada pelo atraso da fatura é a Pomelo, entendeu?  
   
 

### 00:31:16

   
**André Paz:** para contract o fluxo tá normal. Aí o que a gente tem que ver ali é como é que fica possivelmente essa integração ali. Se for rolar uma autoassinatura da Pomelo, aí tem que entender como é que é esse fluxo com eles. Mas o o trigger é é gerido por cartões, que é um escopo deles. E dentro de contractos o que chega é um pedido de uma CCB.  
**Sergio Orugian Scudelari Telles:** Ah.  
**André Paz:** É uma CCB filhote como qualquer outra. Se foi o cliente que pediu, ela vai ter determinadas informações. Se foi a Pomelo que pediu, ela vai ter determinadas informações. Essa é a diferença.  
**Aurelio Saraiva:** Eh, não. Sim, sim. Eh, minha minha dúvida é que a gente acabou a gente acaba distribuindo as regras, né, de como é que os contratos são assinados, né, a as anucias aí assim para fora do escopo de contract, né? Eh, e por exemplo, saber se eu se eu posso fazer uma auto assinatura ou se eu tenho que forçar uma assinatura com o cliente, é uma acaba sendo transferida para para BO, né? Quando na verdade contra que tem eh que tem o contrato com a cláusula, né? E ele deveria de certa forma assim, não tô dizer que a gente precisa resolver agora, tá?  
   
 

### 00:32:17

   
**Aurelio Saraiva:** Mas assim, de certa forma contra que deveria ter as regras de compliance, né? De como é que eu deveria gerenciar um novo contrato filhote,  
**Sergio Orugian Scudelari Telles:** M.  
**Aurelio Saraiva:** né? Dado as condições daquele contrato, né?  
**André Paz:** Não. Então aí aí é que tá, eu acho que a a diferença. Eh, essa parte daí eu entendo como escopo de contratos. O que que o que que entra para contratos como um escopo razoável? É muito parecido com o fluxo ali que a gente tá discutindo sobre o endosso lá. Tem um processo de autoassinatura que tá sendo desenhado lá em sessões lá que tem a mesma pegada. Que que acontece? contracts, eventualmente tem registros ali tal, informações relevantes ali para pegar e atuar automátic automaticamente em nome de um signatário. Então o que que eu entendo que vai acontecer quando você submeter pra Contracts, que é uma CCB que tem que ser assinada pela Pomelo, a gente tem registradas as informações, tem cadastradas as coisas da Pomelo para fazer uma assinatura em nome dela ou para automaticamente ou para fazer uma coisa específica que tá atrelado a contratos que têm que ser assinados pela Pomelo, CCBs que tm que ser assinados pela Pomelo.  
   
 

### 00:33:19

   
**André Paz:** Então assim, o trigger de criar a CCB é de contratos.  
**Aurelio Saraiva:** Mhm.  
**André Paz:** O que que Contra conhece? Se veio uma CCB que tem que ser assin assinada pela Pomelo, eu tenho um módulo aqui de integração específico que segue por um fluxo automatizado de assinatura, entendeu? Mas tá atrelado a quem é o signatário. Se o signatário suporta assinatura automática, contract segue. Se o signatário não suporta, cara, clique sign com contratinho, com e-mail na caixa do cara para ele assinar manualmente. É assim que eu entendo a separação dos escopos.  
**Aurelio Saraiva:** Não, não, eu eu entendo, né? O que eu me refiro é que eh eu posso pegar e usar a  
**André Paz:** Ja.  
**Aurelio Saraiva:** assinatura da da Pomelo em qualquer contrato, né? E é inclusive sem que o contrato tenha regras de autoas assinatura. É isso que eu tô dizendo, sabe? Eh, o BSP contra não faz nenhuma validação, né? Ele só recebe as informações e ele faz a assinatura, né?  
**André Paz:** Ah, tá sim. Você diz assim,  
**Aurelio Saraiva:** Eh, tipo,  
**André Paz:** a possibilidade de permitir  
   
 

### 00:34:17

   
**Aurelio Saraiva:** ele não, tipo, ele nem eu nem verifico ali se eu posso gerar aquela CCB filhote ou não,  
**André Paz:** a  
**Aurelio Saraiva:** né?  
**André Paz:** É, não tá no escopo do contracts aí. Não sei, Eventualmente a gente tem que falar de política de assinatura automática, talvez, porque no processo de onboarding ali a gente tem aquela última política de de assinatura,  
**Aurelio Saraiva:** Uhum.  
**André Paz:** só que isso, se eu não me engano, tá dentro do banquinho, né?  
**Aurelio Saraiva:** Sim. Não, tranquilo. É mais pra gente pra gente ter que pensar aqui, porque a gente vai ter que eh a gente vai ter que criar uma outra demanda depois aqui para rever contract, né?  
**Sergio Orugian Scudelari Telles:** Yeah.  
**Aurelio Saraiva:** Toda essa parte de contractopular com o banquinho, a parte de cravame e a parte de desembolso, né? Eh, funcionar de forma mais fluida, né? e aí trazer outras regras de para dentro do banqu, né, para conseguir fazer essas validações eh mais automatizadas, né?  
**André Paz:** Concordo.  
**Aurelio Saraiva:** Beleza, gente, a gente estourou o tempo aqui. Eu vou estender mais aqui vocês. Eh, gente,  
   
 

### 00:35:28

   
**Sergio Orugian Scudelari Telles:** Ja.  
**Aurelio Saraiva:** valeu, obrigado pela pelo resumo aí. Eu vou eu vou trocar depois uma ideia aí depois com com o Sérte fluxo de regeração do contrato depois, né, das cobranças eleionais, mas deu para ter uma boa visão já.  
**Sergio Orugian Scudelari Telles:** Beleza,  
**Mateus Coradini Santos:** boa. Tá sofrendo umas motações durante as semanas, porque a gente tá fazendo bastante discover durante o desenvolvimento também, mas o pessoal tem ajudado bastante, né, Dr. PSP, pessoal de Luon aí, André, eh, para sair com esse desenho lá na frente, né, porque como o prazo tá muitíssimo apertado, a gente tá tentando adaptar essas demandas no contexto deles também, né? Então, algumas coisas a gente desenha,  
**Aurelio Saraiva:** M.  
**Mateus Coradini Santos:** tem uma noção aí chega para, né, pro pessoal tentar integrar. Pode ser que a na semana que vem você chega e a gente tá com um fluxo mais bem desenhado, vamos se dizer, Aurélio, mas esse é o o esqueleto por enquanto, né? Tá. E a ideia é a gente começar a concentrar na wik lá também agora, né?  
   
 

### A transcrição foi encerrada após 00:37:04

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr