# ð Observações  

 mai. 14, 2026

## IMPORTANTE- Esforço Q2 CCB Mãe/TopUp AE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [IMPORTANTE- Esforço Q2 CCB Mãe/TopUp AE](https://calendar.google.com/calendar/event?eid=MnNudHVnYXRjbGFyZGJjZG1xNDVvZmszZWEgYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?usp=drive_web&tab=t.8laaet6ur8hj) 

  
  

### Resumo

Reunião definiu estratégia para implementação da CCB Mãe visando atingir todos os perfis no segundo trimestre.  
  
**Estratégia da CCB Mãe**  
A iniciativa visa garantir que leads possuam CCB Mãe para créditos recorrentes. O objetivo é adaptar cartões com foco inicial no perfil Ouro.  
  
**Desafios e arquitetura técnica**  
A arquitetura atual deve suportar todos os perfis para cumprir o prazo do segundo trimestre. A funcionalidade de topup exigirá novos contratos com CCB Mãe.  
  
**Delimitação do escopo**  
A migração ocorrerá apenas em novas operações, dispensando leads inativos. Ficou decidido o Cenário 2 para viabilizar a entrega técnica.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Ajustar Slide: Realizar ajustes no slide da apresentação.
  - \[Tatiana Nogueira\] Validar Legado: Validar com Gabi a necessidade de atuação no perfil legado.
  - \[Tatiana Nogueira\] Envolver Times: Chamar Sony e Igor para conversas. Envolver times de Cartões e KTLO.

  
  

### Detalhes

  - **Contextualização e objetivo da CCB Mãe**: Tatiana Nogueira iniciou a reunião introduzindo a iniciativa de Cédula de Crédito Bancário (CCB) Mãe, com o objetivo de garantir que todos os leads possuam essa estrutura até o final do segundo trimestre. O modelo visa permitir que o cliente tenha um contrato com crédito aprovado sem precisar tomar todo o valor de uma vez, utilizando CCBs filhas para créditos recorrentes ([00:01:33](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.154libwbjwv8)). O escopo inclui a adaptação de leads com cartão de crédito, com foco atual no perfil Ouro, e a expansão para outros perfis conforme discutido por Amanda Martins Castanheira ([00:02:47](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.3wndl32vlj4z)).
  - **Desafios arquiteturais**: Foi discutida a necessidade de operar simultaneamente na arquitetura atual e na nova, visto que a nova arquitetura não terá capacidade para cobrir todos os perfis de clientes até o prazo estipulado ([00:03:56](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.v52nwb20yub0)). Eduardo Costa levantou a dúvida se a expansão para novos públicos na esteira atual seria uma limitação da área de Contracts ou um esforço de desenvolvimento do time de Alto ([00:05:08](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.7ys7j427t0il)). Henrique Luiz Sousa explicou que, embora existam iniciativas para flexibilizar templates, a parte de Alto exige ajustes específicos que não dependem exclusivamente da área de Contracts ([00:06:32](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.6u0shv27nrjr)).
  - **Esforço de desenvolvimento técnico**: Mateus Malvar e Aurelio Saraiva esclareceram que expandir a CCB Mãe para perfis não Ouro na esteira atual exigirá um esforço de desenvolvimento para sincronizar dados adicionais com a Application (LAP) e habilitar o sistema de Contracts a processar essas informações ([00:07:35](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.hl079jj5urci)). Aurelio Saraiva pontuou que o processo não se resume a uma mudança de flag, mas exige ajustes no fluxo de dados para permitir a geração automática de contratos em diversos cenários ([00:08:48](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.h6jyvs97zgv)).
  - **Definição dos cenários de entrega**: Tatiana Nogueira apresentou o "Cenário 2" como a estratégia necessária para cumprir o prazo de Q2, que consiste em atuar tanto na esteira atual quanto na nova, descartando a tentativa de realizar o rollout completo de todos os perfis apenas na nova arquitetura, o que foi considerado inviável ([00:10:55](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.7zbckh6oawkv)). Aurelio Saraiva reforçou que, independentemente da modernização, a esteira atual precisa ser preparada para suportar 100% dos contratos com CCB Mãe para garantir a operação ([00:14:10](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.xivpzfp4ylf8)).
  - **Importância do suporte ao topup**: Eduardo Costa e Aurelio Saraiva destacaram que a funcionalidade de topup é crítica, pois a impossibilidade de realizar novas operações em contratos legados após a transição criaria um passivo indesejado para a empresa ([00:15:21](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.fpj6gij368ig)). Foi estabelecido que todo processo de topup ou reestruturação deve resultar na criação de um novo contrato com CCB Mãe, visando evitar falhas na jornada do cliente ([00:16:44](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.j7ox0f6n60u5)) ([00:22:42](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.nrlljuakz1p7)).
  - **Divisão de responsabilidades**: A equipe discutiu a alocação de tarefas para os diferentes perfis, como vistoria, renda, residência e garantidor ([00:18:00](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.j5qwdccb1g0r)). Renan Santos observou que, embora a divisão seja útil, a complexidade técnica não é tão elevada, concentrando-se principalmente na integração de dados adicionais no sistema de BSP Contracts ([00:19:15](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.jk19q0dv5k8d)). Ficou acordado que serão necessárias conversas futuras para confirmar a capacidade de desenvolvimento dos times de Cartões e Cateló ([00:21:21](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.wmrt85pgptaw)) ([00:30:57](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.rx48n9d2gc7k)).
  - **Delimitação do escopo de clientes**: Aurelio Saraiva esclareceu que não há necessidade de migrar leads legados que estão inativos ou que não solicitaram renegociações, eliminando essa carga de trabalho ([00:22:42](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.nrlljuakz1p7)) ([00:32:31](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.ilnsindvh27q)). A atuação ocorrerá apenas quando o cliente entrar em contato para realizar novas operações, momento em que o novo contrato será gerado já com a CCB Mãe, evitando a necessidade de convocar toda a base para assinar novos documentos ([00:23:28](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.8us555tvgcml)) ([00:32:31](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.ilnsindvh27q)).
  - **Próximos passos**: Tatiana Nogueira encerrou a reunião reforçando a necessidade de validar as decisões com Gabi e Nalu, além de envolver o time de Cartões e o colaborador Sony para alinhar a execução. O foco principal permanece na preparação da esteira atual para suportar todos os perfis durante o segundo trimestre, garantindo que o cronograma seja cumprido com segurança operacional ([00:30:57](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.rx48n9d2gc7k)) ([00:33:14](https://docs.google.com/document/d/11L1aU_3x1F_J5Ek5LK-bXH8tGYOIW5f6kBUthjMi1bk/edit?ouid=108913238464406425154#heading=h.f8p8gm1hgykb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g1doFc8RrdJ866JVtm5iDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## IMPORTANTE- Esforço Q2 CCB Mãe/TopUp AE - Transcrição

### 00:00:00

   
**Renan Santos:** Acho que o Sony é legal já deixar meio de sobre aviso da que pode chegar lá para  
**Tatiana Nogueira:** Tá. Eh, eu eu mandei mensagem pros  
**Renan Santos:** eles.  
**Tatiana Nogueira:** dois.  
**Amanda Martins Castanheira:** Isso é que tudo ainda vai ser batido martelo, né? assim, não é tudo semana que vem que vai ter conversa com o Sérgio e tudo mais, mas o que a gente tá pensando em já levantar algumas ideias de time, de esforço para levar algo mais preparado. Eu mandei pro Gui também. Deixa eu ver se ele vai conseguir. Sì.  
**Tatiana Nogueira:** M.  
**Aurelio Saraiva:** O  
**Amanda Martins Castanheira:** Bom dia.  
**Tatiana Nogueira:** Olá.  
**Amanda Martins Castanheira:** Tarde, né?  
**Tatiana Nogueira:** Quase boa noite.  
**Aurelio Saraiva:** tarde.  
**Tatiana Nogueira:** Não,  
**Aurelio Saraiva:** Ah,  
**Tatiana Nogueira:** boa tarde.  
**Aurelio Saraiva:** também não,  
**Tatiana Nogueira:** Não exagera, né?  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** Eh, putz, queria tentar fazer slide correndo aqui, mas não vai dar. Depois eu faço. Eh, ah, talvez seja Oxe, não, vou ter que fazer com calma. Depois eu faço.  
   
 

### 00:01:33

   
**Tatiana Nogueira:** Vamos atualizar. A, você quer que eu passe o slide aqui, Amanda? Que que você quer fazer?  
**Amanda Martins Castanheira:** Acho que a gente pode talvez pode ser pelo slide, depois a gente vai no case  
**Tatiana Nogueira:** Tá,  
**Amanda Martins Castanheira:** precisar.  
**Tatiana Nogueira:** tá bom. Então, deixa eu compartilhar minha tela e aí vai ser a mesma coisa que eu vou mostrar mais tarde numa outra reunião,  
**Henrique Luiz Sousa:** Так.  
**Tatiana Nogueira:** não sei se tá todo mundo, então talvez fique um pouco repetitivo, tá? E aqui tem um contexto até que eu preciso melhorar um pouco, tá? Mas eh é só em relação à questão dessa iniciativa de CCB mãe, né? Então, até questionei se tinha alguma questão mais de negócio, de concorrência por trás, eh, para esse, esse assunto ter ficado tão relevante agora nas últimas semanas. Eh, mas aparentemente não tem, tá? É mais uma vontade aqui do de negócio da gente eh possibilitar que todos os nossos clientes tenham eh a CCB mãe. Então, o que que seria isso, né? O cliente tem um contrato ali que vai ter todo o crédito aprovado para ele, mas ele não precisa tomar todo aquele valor de uma vez só. ele pode ir tendo a CCBS filho, filhote, né, e tendo esses créditos recorrentes.  
   
 

### 00:02:47

   
**Tatiana Nogueira:** Então ficar uma forma mais simples ali para ele ir tomando novos créditos com a gente. Eh, e aí quando a gente vai pro nosso objetivo, a gente tem o objetivo de até o final de Q2, eh, todos os leads, eh, e aí de aut, acho que vale a pena colocar aqui, terem CCB mãe. Eh, e aí tem alguns grupos aqui que a gente eh precisa fazer essa eh essa mudança. Então, o primeiro grupo que já tá rolando é lead com cartão de crédito. Então, todo lead com cartão de crédito ele vai ter CCB mãe. Eh, então tem o a gente quebrou aqui em leads que são perfil ouro, que é o que a gente tá focando agora, mas a gente também tem que trazer isso para outros perfis que daí entram os cases aqui que a Amanda comentou. eh junto com eles, que daí eles podem coexistir, os novos leades, independente se ele não tiver carta, se ele não aceitar cartão de crédito, a contratação, ele já nascer com CCB mãe também. E aí eu coloquei eles coexistentes porque seria uma alteração de uma flag ali para mesmo se ele não aceitar a oferta de cartão, ele nasce com CCB mãe. E tem um grupo aqui que é mais complicado que são leades do legado,  
   
 

### 00:03:56

   
**Aurelio Saraiva:** Sì.  
**Tatiana Nogueira:** então que já são clientes, nem nem leades, né, clientes nossos, eh, que eles não têm CCB mãe hoje a gente vai querer migrar. Então o top é mais fácil, porque se ele vier aqui fazer um top com a gente, a gente já faz essa migração para CCB mãe, eh, e o CCB filhote desse novo empréstimo, mas os não topups fica um pouquinho mais complicado aqui, porque daí entra um cliente que não quer fazer nada com a gente e eu vou querer eh induzir que ele mude para uma CCB mães. Então, a estratégia aqui a gente teria que pensar. E aí aqui junto com isso tem um fator aqui muito importante que é estamos com trabalhando numa arquitetura nova, mas a gente tem a arquitetura atual. Então eh como é que a gente atinge esse objetivo de todo mundo ter CCB mãe até o final de Q2, sendo que a gente tá trabalhando na arquitetura atual e na na arquitetura nova, né? Se a gente der um zoom naquela, naquele slide anterior da arquitetura atual, a gente só tá atacando esse público por enquanto. Os demais não não temos nem definido quando, quem. Eh, só o não perfil ouro, que já tava aqui no radar do time de cartões de começar a puxar outros perfis.  
   
 

### 00:05:08

   
**Tatiana Nogueira:** Quando a gente olha paraa nova arquitetura, a gente também tá atacando esse mesmo grupo aqui, a gente tá desenvolvendo, então vai entrar em Q2 e aí pode ter alguma eh a gente tá avaliando aqui com o time se a gente já muda a flag para mesmo se ele não aceitar cartão, ele já nascer, mas os demais perfis não estariam aqui. E o time da Amanda aqui de reestruturação tá atacando os leades de top eh do legado. É, e aqui tanto para receber mãe quanto receber filho. Eh, então assim, tem muita coisa que não tem dono, não tem nada e a gente precisa de o ponto da discussão aqui é quem vai fazer quando  
**Aurelio Saraiva:** อ  
**Tatiana Nogueira:** para atender esse prazo, né? É um pouco disso. Pode falar.  
**Eduardo Costa:** Eh, queria levantar uma dúvida, talvez o Malvar ele possa ajudar. Hoje, como você mostrou na arquitetura atual, a gente tá usando a estrutura de CCB Mã, BSP Contracts mais focados ali no perfil Ouro, né, para first low, eh, pra gente expandir pros demais públicos na esteira atual, é uma limitação do lado de contracts que eles já estão trabalhando ali para flexibilizar os templates, né, coisas nesse sentido, ou a gente também teria que fazer mudanças e se é um esforço do lado de alto mesmo, né, para para conseguir migrar os demais perfis.  
   
 

### 00:06:32

   
**Mateus Malvar:** M.  
**Tatiana Nogueira:** Acho que o Henrique vai saber responder melhor, talvez, né? Não sei.  
**Eduardo Costa:** é que tem o lado de contra,  
**Tatiana Nogueira:** Henrique tá em cont não. Tá em cont,  
**Eduardo Costa:** tem também a parte de alta,  
**Tatiana Nogueira:** né, Henrique?  
**Eduardo Costa:** né?  
**Henrique Luiz Sousa:** Eh, a parte de contracts a gente tá tá olhando para ela, né? Tem tem iniciativas ali, por exemplo, da flexibilização dos templates, mas tem a parte de alto que não passa por contracts, né? Se eu não me engano, na esteira atual, só o perfil ouro tá passando por contracts. Todos os outros perfis não não estão ainda,  
**Tatiana Nogueira:** Entendi.  
**Henrique Luiz Sousa:** né?  
**Tatiana Nogueira:** Eu ter o esforço de do time do Malbar, talvez de fazer isso, né, Eduardo, de não só perfil ouro ir paraa BSP Conts.  
**Eduardo Costa:** É, aí assim, digamos que contract está pronto, você pode cadastrar o template que quiser, vai dar para ter garantidor, topup e tudo lá. Na esteira de alto é mais um rollout do tipo, ah, eu não vou fazer a parte de contrato no core, click sign direto, eu vou chamar BSP Contracts. É só a questão de adaptar o fluxo. Ou talvez a gente, putz, talvez isso vai ter que mudar mais coisas na esteira.  
   
 

### 00:07:35

   
**Eduardo Costa:** Ou até talvez a gente nem sabe responder, sabe? A gente tem que parar para analisar. Sabe dizer, Malvarin, qual que seria o caminho?  
**Mateus Malvar:** Então,  
**Eduardo Costa:** Yeah.  
**Mateus Malvar:** eh, o time deixou muito bem preparado a integração com BSP Contracts. Eh, vai precisar de fazer alguns ajustes para considerar os que não são perfil ouro, como se fosse um rollout, mas não é basicamente uma future flag, sabe? tem um um pequeno desenvolvimento para ir na no fluxo normal, diria. Eh, mas tá, não é um desenvolvimento longo, sabe?  
**Tatiana Nogueira:** Mas tá no radar. Desculpa, Auréli. Mas tá priorizado isso. Você sabe me dizer, Marvar ou não?  
**Mateus Malvar:** Não, não tá priorizado.  
**Aurelio Saraiva:** Ô, se eu não eh a se não me falha a memória, tá? Que a gente tava fazendo o processo rollout ali do do contrato, tá? Eh, tem um único ponto de basicamente de integração na esteira antiga, né, que seria lá no no na última etapa da esteira, né, que basicamente a gente tá sincronizando todos os dados na LAP, né, e chamando o contract, ou seja, com a LAP atualizada corretamente.  
   
 

### 00:08:48

   
**Aurelio Saraiva:** Então se eu se eu tô adicionando novos uses aqui, né, de tipo de contrato, né, vamos supor, diferente de perfil ouro, né, garantidor e que e tudo mais, basicamente o o esforço que eu vou ter na na esteira atual é sincronizar mais dados com a L application, né? Ou seja, para mandar mais dados, né, também para para contract, né? E aí, claro, consequentemente, né, tirar as travas que existe para para mandar, tá? Não sei, me corrigem se se é isso, tá?  
**Mateus Malvar:** É, visão macro é isso mesmo, tá? Eh, fazer colocar mais dados ali, eh, e fazer os ajustes necessários ali no MDO para esse fluxo que a gente vai contemplar. E aí, só dando um overview rápido, o perfil ouro, como ele é automatizado, o próprio sistema já faz a ativação dele. E aí, nesse cenário, a gente vai ter que habilitar para o consultor fazer, sabe?  
**Tatiana Nogueira:** Ah, aqui nós Tam.  
**Aurelio Saraiva:** Mas a mas rapidinho, mas assim, mas eu gostou fazer fazer, ele ainda vai salvar os dados no core, né? E eu vou ter que atualizar a LAP com as informações, tipo, tá?  
   
 

### 00:09:56

   
**Aurelio Saraiva:** Não, só só para ter certeza,  
**Mateus Malvar:** Isso.  
**Aurelio Saraiva:** porque eh não é ump style, né? Eu vou mandar lá o nome aberto na na tipo como não sei se o time de formalização ainda preenche um  
**Mateus Malvar:** Não, não, não vai ser aberto não,  
**Aurelio Saraiva:** monte de dados e manda os dados para contrat.  
**Mateus Malvar:** não vai ser aberto assim, não. É,  
**Aurelio Saraiva:** Não, não.  
**Mateus Malvar:** é só para, igual você mencionou, né,  
**Aurelio Saraiva:** Beleza.  
**Mateus Malvar:** quais dados a mais ali tiver que fazer, a gente vai adaptar e habilitar para que sejam gerar contrato e meio que ser automico ali.  
**Tatiana Nogueira:** Boa. Aí, só para dar tempo da gente discutir o ponto. Então, aqui trouxe o contexto para vocês e aí a gente precisa achar os donos.  
**Aurelio Saraiva:** Beleza.  
**Tatiana Nogueira:** E aí eu coloquei alguns cenários de entrega porque eu acho que a gente tem alguns caminhos para atingir esse objetivo. Eh, e eu coloquei o cenário que a gente tá atuando hoje, que não atingiria o objetivo, né? Eh, então que a gente teria que renegociar a data com Sérgio, que eu não sei se é viável, mas o que o plano que a gente tá seguindo é aos poucos irem trazer irmos trazendo os novos perfis na nova arquitetura e pro final do ano fazer o rollout ali de todo mundo e aí poderia ter  
   
 

### 00:10:55

   
**Tatiana Nogueira:** sim todo mundo com CCB mãe, mas a gente eh não cumpriria Q3 eh não cumpri Q2, talvez nem Q3, acho que até Q4, vou até mudar aqui, tá? Eh, e aí a gente tem dois caminhos aqui para atender Q2, mas na minha, eu tinha colocado esse, vou até mudar aqui, eh, eu entendo que não tem como a gente fugir desse cenário dois. Eu acho que a gente vai ter que, eh, vai ter que seguir esse cenário. Depois eu mudo, tá? Depois eu eh não tem como a gente não fazer o cenário dois, tá? Porque de forma resumida, o cenário dois é: a gente vai fazer na esteira nova e na atual para conseguir cumprir o prazo de ter todo mundo com CCB mãe. E aqui teriam algumas alterações de rota pra gente eh chegar nisso, tá? Eh, o outro seria a gente fazer tudo na nova arquitetura, mas aí a gente teria que aí eh Auréliia teria que mudar a nossa estratégia de fazer rollout para todo mundo, subir todos os perfis, que é um pouco é meio loucura. é legal a gente fazer tudo na nova arquitetura, porém é meio é muito arriscado a gente fazer isso, né? Então eu vou dar uma ajustada nesse nesse slide, tá?  
   
 

### 00:11:59

   
**Tatiana Nogueira:** Mas o cenário dois, então, gente, seria a gente se dividir aqui e aí talvez acho que vai valer a pena abrir os cases, Amanda, eh para quem que vai fazer cada coisa na esteira nova e quem vai fazer na esteira atual, né? E aí acho que aqui a esteira, a esteira nova tá, não tem a preocupação ali do prazo, a gente vai fazendo conforme a gente for, mas a gente pode se dividir aqui para ficar menos coisas na esteira atual. Eh, e aí a gente consegue concluir incluir o o Q2, tá? De forma resumida. Deixa eu ver se vai. Eu vou abrir a Não, eu queria pôr no slide, gente, não deu tempo, desculpa. Deixa eu tentar representar aqui. Eh, então aqui a gente tá falando, hã, nesse slide acho que vai ficar melhor. Então,  
**Amanda Martins Castanheira:** Tinha um tinha um dos times,  
**Tatiana Nogueira:** olhando para esse aqui,  
**Amanda Martins Castanheira:** Tati. É esse que você tava pensando?  
**Tatiana Nogueira:** mas eu fiz eh com a proposta fazendo tudo no Esse é a proposta do cenário três, eu preciso fazer do cenário dois, que é o que a gente que eu mudei hoje de manhã de ideia e não deu tempo de eu refletir na apresentação.  
   
 

### 00:13:01

   
**Tatiana Nogueira:** Então, talvez a bom, eu posso fazer, acho que vai ficar mais fácil por aqui, gente. Eh, então assim, eh, do de quem tem tem cartão de crédito, tá? A gente tá trabalhando na esteira atual. Eh, então a minha sugestão é o time de cartões continuar evoluindo paraas pros outros perfis aqui, né? Vistoria, renda, residência, que é o que a gente vem mapeando. E pode ser que tenha até outro us case aqui que a gente não mapeou, né? Eu coloquei aqui embaixo quais seriam eh na parte de de legado, talvez o time de catelió. E aí eh teria que, né, ver se o time de catelhor pode trazer isso, porque eu entendo que pro time de cartões puxar os novos perfis, o time de catelhal precisa habilitar, né? Eh, e aqui o que a gente pode amenizar para reduzir esse esse grupo? Não, não tem como. Vai ter que ser tudo na nova arquitetura. Porque a gente, por mais que a gente faça na nova, na arquitetura, eh, vai ter que ser tudo na arquitetura atual, porque por mais que eu faça na nova arquitetura, eu não vou rolar o tapo, né?  
   
 

### 00:14:10

   
**Tatiana Nogueira:** Mas fala aí, Aurélio, enquanto isso eu vou ajustando aqui.  
**Aurelio Saraiva:** É, eu eu ia comentar justamente isso, tá? Sim. Eh, anyway, assim, a a esteira a esteira atual tem que migrar 100% dos contratos para CCB mãe, tá? Independente de cenário um, dois ou três ali, tá? Eles têm que migrar para 100%. A única coisa que a gente tem que definir aqui talvez seja o prazo, tá? eh em si a priorização, mas assim isso vai ter que ocorrer. Então, a gente vai ter que preparar lá a LAP para receber todos os dados, contract para receber todos os cenários ali de Autoc, como se não existisse esteira nova, tá? Perceba que assim, não existe esteira nova, tem que fazer de qualquer jeito, tá? Eh, eu acho que isso a gente pode dividir essa frente, tá? Eh, do lado da de modernização, a gente a gente já vai usar eh CCB mãe pro perfil OR, tá ali com ã CCB mãe no perfil Ouro, né, que é o que tem, porque esse esse é o perfil que tem na esteira, é disponível e a gente vai habilitando as outras ali conforme a gente vai habilitando novos e case na na esteira na esteira antiga.  
   
 

### 00:15:21

   
**Aurelio Saraiva:** Então, na esteira, quer dizer, na esteira nova, né, a gente a gente segue o o a gente segue a estratégia igual, não muda nada pra gente, sabe? Não muda nada em termos de da modernização. Eu não tenho que acelerar nada com do nosso lado aqui, né? O maior ponto que a gente aqui tá na esteira atual, que assim lá sim a gente tem que migrar 100% da da originação, né?  
**Eduardo Costa:** Eh, só para confirmar, quando a gente tá falando aí de CCB mãe, são duas coisas, né? que é garantir que todo mundo gerecbonap, mas também eh digamos que o cliente já está na CCB mãe e ele quer fazer um top, eh a gente corre o risco de chegar ali em julho e e ele não ter essa opção, né? Seja porque na na esteira nova de modernização, eh, ele pode entrar no case que ele não é coberto, ou porque na esteira atual ele não teria esse suporte também. A gente tá falando disso também, que é conseguir fazer um top a partir de uma CCB Mães ou é um outro assunto?  
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** M.  
**Aurelio Saraiva:** não mesmo mesmo assunto, tá Ed? Assim, tem que suportar todos os cas, tá?  
   
 

### 00:16:44

   
**Aurelio Saraiva:** incluindo o top, porque eh eu lembro que eu não lembro exatamente qual foi a reunião que eu participei, tá? Mas a gente tava eh falando justamente esse ponto, cara, não dá para eu v fazer uma assinatura num contrato hoje e daqui a dois meses, né, eh o cliente quer fazer um top e eu simplesmente falar pro cliente: "Olha, eu não consigo fazer o top porque eu não consigo fazer nenhum tipo de mudança no teu contrato porque eu não preparei o sistema, sabe? Então, eh, para aí também entra o ponto para evoluir, paraa gente conseguir expandir na esteira atual a CCB mãe, a gente precisa que top ande junto também. Por quê? Porque eu só consigo aumentar o percentual de rollout lá para começar todo mundo com foco na CCB mãe. A partir do momento que eu que eu também consigo fazer o top com relação a esses clientes que assinaram o contrato também, tá? Eu gero um passivo, tá? Eu vou gerar um passivo ali na frente que eu não vou que eu não vou conseguir atender o cliente.  
**Eduardo Costa:** Uhum. Sim. M.  
**Tatiana Nogueira:** Sim, eu tava indo numa linha da gente se dividir, mas como a gente não tem pretensão de fazer rollout na nova esteira de nenhum perfil em Q2, então teria que fazer tudo na atual.  
   
 

### 00:18:00

   
**Tatiana Nogueira:** E aí o ponto aqui eh de discussão que a gente chamou vocês é cabe em Q2, né? Porque daí é um pouquinho que eu tô colocando aqui dos usates que a gente que a gente lembrou, tá? Então eu vou acrescentar o que que a gente vai fazer na nova também. Acrescentei alguns, mas eh aqui teria, ó, teria que aqui também teria que fazer do legado, né, Amanda? Ou você tá fazendo popup, você não tá fazendo pro na você tá tudo fazendo na arquitetura nova, né?  
**Amanda Martins Castanheira:** Nova  
**Tatiana Nogueira:** É. Então assim, eh, esse aqui eu teria que duplicar. Então, quem que vai fazer a parte de leit stop na estira antiga? Eh, entendo que assim, os times que tem aqui é cateló e cartões que poderiam se dividir, né? Então, eh, acho que chamei o Malvar de última hora, mas acho que a gente tem que fazer uma conversa com outras pessoas, né? O Sony tem que tá também. Eh, não sei quem que é de cartões ali que daria para colocar. Eh, mas, ó, então tem tem essa parte de stop. tem essa parte de líderes de parceria, eh, vistoria, renda, residência, eh, IQ, débitos e garantidor.  
   
 

### 00:19:15

   
**Tatiana Nogueira:** Eh, esse aqui eu mantive no seu nome, Gui, você falou que você faria também a parte de fatura cartão vencida, né? Eh, do legado, né? Quem que vai fazer do legado? Eh, reestruturação, seria cartões. Eu coloquei aqui um chute, tá? Então, seria um pouco disso. Quem faria o que e se cabe em Q2, né?  
**Renan Santos:** Boa. Acho que uma var explicar melhor. Já tá até acabando ele ver na sequência, tá? Até o final do ano passado, que eu me lembro, tá? A gente tinha lá três templates de contrato que que é basicamente tem campos opcionais, né, que a gente preenche eventualmente ali. Eh, e aqui eu tô vendo que tem bastante coisa mais diluída, tipo lei de parceria, eh, vistoria, renda, residência, tipo, a gente não, a CCD mãe vai ter que ser diferente para cada um desses cenários ou não? Porque na prática, como o Aurélio falou,  
**Tatiana Nogueira:** Acho que não.  
**Renan Santos:** tá? A alteração, alteração lá do lado de Cateló é salvar na lap. Então, vem uma pressão de top, eu tenho que salvar dados adicionais que talvez o contrato de top precisa exibir, precisa usar para tomar uma decisão que eu ainda não tenho.  
   
 

### 00:20:22

   
**Renan Santos:** Seria só essa essa infusão de de dados ali, tá? Mas a gente não tem tantas variáveis assim, tipo a gente parceria, no máximo que vai vir é um campo a mais parceiro, que eu nem sei se a gente chega até o contrato, chega exibindo contrato, por exemplo. Então, talvez não seja tão complexo quanto essa divisão toda. Acho que é legal para guiar, né, que a gente confirmar que todos os cenários funcionam, mas acho que é menos complexo do que a gente tá vendo aqui, tá?  
**Tatiana Nogueira:** Tipo, fez para um,  
**Renan Santos:** Aí eu tenho interesse é você vai você vai ter um template de contrato que é first  
**Tatiana Nogueira:** faz para todo mundo. aqui.  
**Renan Santos:** low, reestruturação, inclui parceria, inclui qualquer outra coisa ali. Eh, mas para fazer esse cálculo que é o ponto, tá? Tipo, renda, a questão do IQ débito, eu sei que depende de uma ação a mais quando tem que débito para gerar o contrato, para gerar CCB. Aí eu aí aí é que a questão talvez seja que tudo isso vai ter que ser integrado lá em BSP Complex, né? Então não é só a CCB mã em si. esses cálculos teriam que ser feitos lá, né? Ou ou a gente teria que fazer isso antes, já deixar tudo pronto no KTLO, daí é mais complexo, tá?  
   
 

### 00:21:21

   
**Renan Santos:** Daí não é só subir dados na lap. Você teria que eh esperar algumas etapas acontecerem antes de gerar o contrato para enviar esses arquivos, né?  
**Mateus Malvar:** Boa. Eh, assim, acho que até antes da gente decidir para qual time que deve ser, talvez seja legal a gente mapear bem tudo que precisa ser feito, tá? Eh, aí vou trazer um uma visão aqui de catelió. Eh, a gente basicamente tem um deve só. Então, manter o core, não só o core, né, mais alto, eh, talvez não seja tão simples assim, porque ele tá bem chuto, só esse mesmo panorama assim. Yeah.  
**Tatiana Nogueira:** Em cartões são quantos deves? Alguém sabe?  
**Aurelio Saraiva:** Ah, é uns três,  
**Tatiana Nogueira:** Não.  
**Aurelio Saraiva:** quatro,  
**Renan Santos:** ou quatro  
**Eduardo Costa:** É, eu ia comentar isso do Malvar que o meu rece que hoje a Trió tá com dificuldades de conseguir manter o  
**Aurelio Saraiva:** tá?  
**Eduardo Costa:** produto e parece uma demanda meio grande. Não sei se eles conseguiriam absorver todas essas mudanças, mas a gente confirma isso nas conversas. Yeah.  
**Aurelio Saraiva:** Tá? Eh, eu ia comentar também aqui é que a gente não precisa migrar os líderes legados, tá, Tati?  
   
 

### 00:22:42

   
**Aurelio Saraiva:** Isso não é uma etapa do do processo de migração no CCB, tá? Até o final a a gente tá todos os contratos novos saindo com o CCB Mãe,  
**Tatiana Nogueira:** Sério?  
**Aurelio Saraiva:** não é legado,  
**Tatiana Nogueira:** Hum. Yeah.  
**Aurelio Saraiva:** tá? Então é todos os contratos novos. E aí é por que que entra o top aqui no processo aqui aí a gente tá olhando com o contrato antigo, né? Porque uma vez que a pessoa faz o topup, a gente vai quitar o contrato dela antigo e vai criar um novo com a CCB mãe, né? Ou seja, então todo novo contrato nasce com CCB mãe nesse nesse sentido, tá? Então, a gente precisa fazer retroativo, tá? Até porque a gente não tem como acionar toda a base de dados de cliente e pedir para todo mundo assinar o contrato.  
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** É assim,  
**Tatiana Nogueira:** não foi o que chegou para mim, tá?  
**Aurelio Saraiva:** é é complexo,  
**Tatiana Nogueira:** Com a hoje à tarde tem um papo com a Gabi, daí a gente valida.  
**Aurelio Saraiva:** tá? É porque assim, a gente tem que acionar todos os clientes que a gente tem na base idade,  
   
 

### 00:23:28

   
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** não.  
**Aurelio Saraiva:** Assim, a gente não conseguiu fazer nem conseguir nada,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** né, para fazer a migração. Imagina pega toda a base de dados.  
**Tatiana Nogueira:** É, e um esforço das vezes de um cliente que não vai seguir com a gente, né, né?  
**Amanda Martins Castanheira:** E aí, nesse sentido, o topup entraria,  
**Aurelio Saraiva:** Topup novo,  
**Amanda Martins Castanheira:** certo?  
**Aurelio Saraiva:** tá? Aí que tá. Eh, quando eu faço um topup, né, eu quito o contrato e cria uma CCB nova. Ou seja, porque o cliente veio até a gente fazer alguma ação e nessa ação a gente já vai substituir o contrato dele, né? Agora, se o cliente tá lá passivo lá só pagando a parcela dele, deixa ele pagar a parcela dele num contrato antigo, porque não tem nenhum problema com relação a isso, né? Quando ele quiser fizer autopar, fizer alguma reestruturação, aí sim, né? A gente vai fazer a operação já fazendo CSB mãe.  
**Amanda Martins Castanheira:** Aí cairiam todos oss de reestruturações, tá?  
   
 

### 00:24:20

   
**Amanda Martins Castanheira:** Acho que não precisaria entrar nessa nesse  
**Tatiana Nogueira:** Tá, que são aqueles três lá. Ah,  
**Amanda Martins Castanheira:** mapa.  
**Tatiana Nogueira:** não peguei aqui. Que são aqueles três de reestruturação,  
**Amanda Martins Castanheira:** É,  
**Tatiana Nogueira:** né? Tu tem a única,  
**Amanda Martins Castanheira:** é que aí realmente é o legado.  
**Tatiana Nogueira:** filho e mãe, né?  
**Amanda Martins Castanheira:** É.  
**Tatiana Nogueira:** Tá.  
**Amanda Martins Castanheira:** E aí eu só fiquei em dúvida que a Auréliia mencionou da gente não fazer nada na antiga, na em que nada na nova, desculpa, nada na esteira nova. A gente só mexer na antiga na Q2. Seria isso ou  
**Tatiana Nogueira:** É, assim, acho que não tem como fugir.  
**Amanda Martins Castanheira:** entendia?  
**Tatiana Nogueira:** Daí foi que eu voltei um pouco para esse slide, né? Eh,  
**Aurelio Saraiva:** O que é  
**Tatiana Nogueira:** se a gente quisesse fazer na nova esteira e aí teria todo o time aqui de core components que poderia apoiar, que é um ponto positivo, eh, a gente teria que alinhar para alinhar, não, assumir risco de fazer rollout de alguns perfis na na esteira nova. Então, por exemplo, eu combinaria que o time de core components faria lá IQ, débitos no donos, vistoria e que o time de só faria a parte de top e que cartões faria a parte de sei lá o quê,  
   
 

### 00:25:26

   
**Tatiana Nogueira:** entendeu? Eh, então a gente conseguiria se dividir melhor, mas a gente teria que se comprometer em já ter na nova esteira o rollout de algum perfil, que aí eu acho que o que a gente estaria mais próximo seria o perfil ouro, que a gente já começou, mas por exemplo, eu poderia já colocar vistoria e fazer rollout dele, que daí eu não precisaria fazer na arquitetura nova, na na arquitetura atual.  
**Aurelio Saraiva:** Mas esse cenário não não funciona,  
**Tatiana Nogueira:** Eh,  
**Aurelio Saraiva:** Tati, assim, eh,  
**Tatiana Nogueira:** por quê?  
**Aurelio Saraiva:** porque assim, vamos supor que eu coloco vistoria, tá?  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** Vamos supor que agora eu suporto vistoria, só que aí agora eu tenho vistoria com renda. Aí eu tenho que fazer fallback para estira antiga,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** sabe?  
**Tatiana Nogueira:** Isso.  
**Aurelio Saraiva:** Aí eu começo a fazer a análise combinatória. Não, agora eu tenho,  
**Tatiana Nogueira:** Entendi. E aí na renda?  
**Aurelio Saraiva:** agora eu tenho vistoria e quí eu tenho que mandar para cheira antiga,  
**Tatiana Nogueira:** Entendi. Aí na combinação, tipo,  
   
 

### 00:26:08

   
**Aurelio Saraiva:** sabe?  
**Tatiana Nogueira:** não vou ter na terira a eh antiga vistoria e aí ferrou. Não vai ter CCB mãe.  
**Aurelio Saraiva:** Sim, sim. Então assim,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** não eh não não funciona,  
**Tatiana Nogueira:** Entendi. É,  
**Aurelio Saraiva:** não funciona rollout pra gente.  
**Tatiana Nogueira:** mas daria pra gente pensar nas Mas a gente poderia pensar em combinações que não cairiam nesse  
**Aurelio Saraiva:** Oi.  
**Tatiana Nogueira:** cenário, sabe? Então, tipo, sei lá, eh, o pessoal da nova faz top e o da antiga faz todos os outros que podem conviver aos cenários, né?  
**Aurelio Saraiva:** Sim. É o o mais próximo do que a gente pode fazer é o topup,  
**Tatiana Nogueira:** Pensar isso.  
**Aurelio Saraiva:** tá? O topup é o mais viável pra gente, até porque tem um time de reestruturação,  
**Tatiana Nogueira:** É isso.  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** Eh, tem o time de reestruturação e como é o contrato já existente, eu não vou precisar consumir dado no corre, eu vou, eu conseguiria fazer, tá?  
**Tatiana Nogueira:** Isso em parceria não,  
**Aurelio Saraiva:** Mas eh agora quando a gente tá falando de first law ou contratos novos,  
   
 

### 00:26:52

   
**Tatiana Nogueira:** parceria não.  
**Aurelio Saraiva:** tá?  
**Tatiana Nogueira:** Também não ser o  
**Aurelio Saraiva:** Não dá pra gente dividir aqui na nova esteira, tá? A gente não não a gente não conseguiria fazer rollout de desses perfis,  
**Tatiana Nogueira:** único.  
**Aurelio Saraiva:** tá?  
**Tatiana Nogueira:** Tá. Essa aqui também pontilhada, né,  
**Renan Santos:** É,  
**Tatiana Nogueira:** Amanda?  
**Renan Santos:** eu ia eu ia comentar até isso, né? Tipo mesmo perfil ouro, tá? A gente não tá com 100% na esteira nova, ainda cai prantilha, então não dá para fugir disso. E e o topup funciona desde que a gente assuma que até o final do quê?  
**Tatiana Nogueira:** Ja.  
**Renan Santos:** Todo topup obrigatoriamente vai ser feito na nova. Então, todo lead que solicitar um top cairia para nova. Eh, a gente tem certeza que até o final de junho a gente vai ter essa garantia de tá 100%, né? Porque se não for 100% a gente já vai ter que prever isso na na antiga de qualquer forma, né?  
**Tatiana Nogueira:** É, tá. Então assim, a gente poderia colocar aqui, eu tô chamando BP, tá? Eh, a Amanda Faria, cadê?  
   
 

### 00:27:43

   
**Tatiana Nogueira:** Qual que a Amanda tá fazendo? Esses aqui de Stop. Ah, ficou. Não, não é antiga não. Aí é, daí você conseguiria absorver, né, Amanda? Não precisaria existir essa caixinha.  
**Amanda Martins Castanheira:** Mas aí não precisaria da antiga, é,  
**Tatiana Nogueira:** Isso.  
**Amanda Martins Castanheira:** ficaria só nova.  
**Tatiana Nogueira:** Tá. Eu vou deixar aqui. E aí deixo esse pontilhado também. E aí os demais a gente teria que achar o owner, então para fazer ali eh nessa parte de parceria, vistoria, renda e residência e que débitos, né? E aí não sei se caberia tudo pro time de, quer dizer, não caberia tudo pro time de catelhó. Aí o único time que poderia atuar seria de cartões. Tem algum outro time que poderia? Seria isso assim, Catel, eu conseguiria absorver um perfil aqui. Deixa eu ver, talvez parcerias, né, no Malvar, não sei o que que seria mais fácil. E aí todos esses aqui seria  
**Aurelio Saraiva:** Mas, mas é que tá eh é que assim não existe essa segregação de lead de parceria,  
   
 

### 00:28:44

   
**Tatiana Nogueira:** cartel.  
**Aurelio Saraiva:** tá? Tati, é assim, é todos os leaders, sabe? Esse que é o ponto. A única diferença pra gente aqui é se é um lead, se é um garantidor, eh,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** se é um perfil ouro, assim, agora qual o canal que ele chegou para é é indiferente, né? Eh, então não, a gente não tem essa essa segregação aí, né?  
**Tatiana Nogueira:** Tá. Quer que atire  
**Aurelio Saraiva:** E nem mesmo se nem mesmo se é cartão, tá?  
**Tatiana Nogueira:** seu  
**Aurelio Saraiva:** Nem mesmo se é cartão. Tipo, pra gente é é indiferente se ter cartão ou não tem cartão, né?  
**Tatiana Nogueira:** Sim. Daí a gente faz a flag. Então, tipo, time de cartões faria esses aqui, mas com a fle que mesmo se ele não contratar cartão, ele nasce com CCB mãe mais ter antiga,  
**Eduardo Costa:** É que é que assim,  
**Tatiana Nogueira:** que é única.  
**Eduardo Costa:** hoje hoje na esteira atual a gente tá atrelando a usar BSP Contra, esse CBM é a uma experiência de alto serviço e a gente não é isso que vai mudar, não precisa. A gente pode ter uma experiência que não é toda auterviço, que vai passar por um consultor,  
   
 

### 00:29:42

   
**Aurelio Saraiva:** L  
**Eduardo Costa:** que vai ter validação manual. A diferença é que na hora que o consultor, mesmo que manualmente, clicar ali para gerar um contrato, alguma coisa assim, ele vai para um fluxo diferente. Eh, eu só fico pensando porque no fluxo antigo, né, as etapas eram todas separadas, né, primeiro gerava o contrato, aí depois fazia o pagamento, depois fazia o board e isso ia atualizando ali. Aí eu não sei se na nova já vai tudo de uma vez, mas é isso, né? Eh, é mais quebrar essa barreira que não, a gente vai começar a usar o BSP contrat CB Mã também para clientes que não vão ter auto serviço aí que vão entrar todos os casos de uso, né?  
**Tatiana Nogueira:** Uma dúvida, deveria ter uma caixinha de returning aqui? Não, acho que não, né?  
**Eduardo Costa:** Acho que não, não muda,  
**Tatiana Nogueira:** É,  
**Eduardo Costa:** né?  
**Tatiana Nogueira:** é como se fosse um long, né, digamos assim.  
**Eduardo Costa:** É.  
**Tatiana Nogueira:** Tá bom? Então, assim, pessoal, vamos lá. Eh, a gente tem que ver quem que é do time de cartões que poderia responder se cabe ou não. Eh, Catel, com certeza. vai teria que priorizar ali para estar em BSP Contracts, né, para poder viabilizar tudo isso.  
   
 

### 00:30:57

   
**Tatiana Nogueira:** Eh, e então resumo é, a gente seguiria o plano na modernização aqui, né, de trazendo os superfis de acordo com o nosso planejamento. Então aqui o IQ débitos não dona, eu nem coloquei aqui porque é Q3 que a gente tá priorizando, mas a gente tem que ter tudo na esteira atual. E aí seriam esses perfis de vistoria, renda, residência, eh, ladq, débito e garantidor, que eu tô colocando aqui pro time de cartões. E aqui, Gui, acho que não muda nada. E eu só vou validar com a Gabi se realmente leegada que não precisa atuar, porque daí se precisar também teria que ver algum er para isso.  
**Guilherme Malinski:** Ô Amanda, e só uma dúvida aqui você fala que reestruturação é tudo que é do antigo. É por isso que ficou e da nova.  
**Amanda Martins Castanheira:** Eh,  
**Guilherme Malinski:** Como que você chama essa esse produto de que eu quito um contrato e faço um novo para  
**Tatiana Nogueira:** A stop, né?  
**Guilherme Malinski:** topar?  
**Tatiana Nogueira:** Esses dois estão duplicados.  
**Amanda Martins Castanheira:** tá Isso é que é porque tem um legado que não é  
**Tatiana Nogueira:** Então, Amanda,  
**Amanda Martins Castanheira:** reestruturação, né? Pode ser ainda um perfil que não faça nada.  
   
 

### 00:31:57

   
**Tatiana Nogueira:** que é? Ah, tá bom.  
**Amanda Martins Castanheira:** Oi.  
**Tatiana Nogueira:** Acho que a gente pode renomear aqui o rest.  
**Amanda Martins Castanheira:** Então ele não fez top,  
**Tatiana Nogueira:** Tá bom.  
**Aurelio Saraiva:** Que que é um perfil?  
**Tatiana Nogueira:** reestruturação é aquele tempo de alguma coisa ou  
**Aurelio Saraiva:** Que que é um perfil que não faça  
**Amanda Martins Castanheira:** então ele não fez nenhuma renegociação e não fez nenhum top.  
**Aurelio Saraiva:** nada?  
**Tatiana Nogueira:** legado.  
**Guilherme Malinski:** Per  
**Amanda Martins Castanheira:** É um legado legado passivo.  
**Aurelio Saraiva:** Não, é um contrato,  
**Amanda Martins Castanheira:** Igual é,  
**Tatiana Nogueira:** Eu vou trocar.  
**Aurelio Saraiva:** é um contrato ativo que tá em dia.  
**Amanda Martins Castanheira:** mas a  
**Aurelio Saraiva:** Ah, tá. Não,  
**Tatiana Nogueira:** Os dois são contratos ativos,  
**Aurelio Saraiva:** então é esse.  
**Amanda Martins Castanheira:** gente  
**Tatiana Nogueira:** só que assim, esse aqui ele falou que quer renegociar alguma coisa,  
**Aurelio Saraiva:** É,  
**Tatiana Nogueira:** quer mudar alguma condição. Esse aqui ele não falou nada.  
**Amanda Martins Castanheira:** é, tá lá parado, não pediu top,  
**Aurelio Saraiva:** tá,  
**Tatiana Nogueira:** Да.  
   
 

### 00:32:31

   
**Aurelio Saraiva:** tá lá apagado, tá pagando. Mantém igual.  
**Amanda Martins Castanheira:** não pediu.  
**Aurelio Saraiva:** Não, não tem  
**Amanda Martins Castanheira:** É,  
**Aurelio Saraiva:** alteração.  
**Amanda Martins Castanheira:** mas aí é um perfil que a gente vai ter que atuar em algum momento,  
**Eduardo Costa:** É porque é  
**Amanda Martins Castanheira:** sabe?  
**Aurelio Saraiva:** N que tá. Não, não precisa, Amanda, assim, a gente só precisa atuar nesse perfil a partir do momento que ele entre em contato com a gente, né? Eh, aí sim vai ter campanhas do tipo, ah, eh, pegue mais R$ 500, pegue mais R$ 1.000, coisas assim. Mas assim, é sempre no momento que o que esse cliente volta para fazer um top, uma restauração. A gente não vai mandar assim: "Olha, gente, ó, migre todos os contratos aí de os 500.000 contratos que a gente tem guardado aí, sei lá quantos, e vamos migrar pro processo." Por quê?  
**Tatiana Nogueira:** Não faz sentido. Mas eu  
**Aurelio Saraiva:** Porque a gente tem que acionar todos esses clientes para fazer uma click nova.  
   
 

### 00:33:14

   
**Eduardo Costa:** É,  
**Amanda Martins Castanheira:** Tem.  
**Tatiana Nogueira:** Exatamente  
**Eduardo Costa:** e pro cliente tem que ter algum atrativo, porque nesse processo de ele criar o contrato e gerar um novo,  
**Tatiana Nogueira:** nada não vai,  
**Eduardo Costa:** vai ter custo,  
**Tatiana Nogueira:** né?  
**Eduardo Costa:** tem custo, aí por mais que acreditas, faça, mas tem um processo de atualização do documento, né? Porque ele ainda não tá na CCD. Eh, é, é isso aí. Acho que tem algumas conversas, né, que tem alguns casos que não precisa, mas enfim, ele não vai não vai ser só um clique, ele atualiza, né? Ele vai ser prejudicado ou vai ter algum ônus de alguma forma. Então, teria que ser alguma campanha com algum atrativo mesmo.  
**Tatiana Nogueira:** Exatamente.  
**Aurelio Saraiva:** É, e tem fund, tem que comprar contrato novamente,  
**Eduardo Costa:** Ah, é,  
**Aurelio Saraiva:** tem que recomprar,  
**Eduardo Costa:** é.  
**Aurelio Saraiva:** tem que refazer. Contr, gente. É, é, é extremamente complexo fazer isso aí.  
**Tatiana Nogueira:** Tá fechado,  
**Amanda Martins Castanheira:** É não,  
**Tatiana Nogueira:** gente.  
**Amanda Martins Castanheira:** Q2 nem entra.  
**Tatiana Nogueira:** Gente, estouramos bastante, mas acho que deu pra gente evoluir aqui nas propostas.  
**Aurelio Saraiva:** Вот  
**Tatiana Nogueira:** Mais tarde a gente vai passar com a Nalu, com a Gabi, e aí a gente eh compartilha com vocês. Nós vamos ter que envolver o time de cartões ali também e de KLO. Daí eu chamo o Sony, tá, Ma? Pra gente se preparar. chamou o Igor também. Enfim, Jou.  
**Amanda Martins Castanheira:** Obrigada,  
**Guilherme Malinski:** Jo. M.  
**Eduardo Costa:** Valeu, até mais. Sure.  
   
 

### A transcrição foi encerrada após 00:34:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr