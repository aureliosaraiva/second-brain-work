# **ð Observações**  

 jul. 2, 2026

## **Weekly - \[Change Management\]**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Ariel Kauan~~](mailto:ariel.souza@creditas.com)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA3MDJUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?usp=drive_web&tab=t.7mdy5sw0183q) 

  
  

### **Resumo**

Atualização sobre validação de repositórios, refinamento do fluxo de aprovação técnica e governança do processo de merge.  
  
**Estratégia de validação piloto**  
O repositório de pagamentos foi selecionado para validação inicial. O repositório de relatórios contábeis foi removido temporariamente para evitar interferências operacionais.  
  
**Requisitos da matriz aprovação**  
A matriz de aprovação exige obrigatoriamente 2 engenheiros e 1 líder para casos planejados e não planejados. A automação via grupos de desenvolvedores visa eliminar processos manuais.  
  
**Governança de merge rollback**  
Discutiu-se a restrição de merge na branch Master e a necessidade de estruturar processos de rollback seguros. A integridade do código deve ser garantida durante reversões.

  
  

### **Próximas etapas**

  - \[Rodrigo Silva De Carvalho\] Realizar Follow-up: Realizar uma conversa de acompanhamento na segunda-feira sobre problemas identificados nos repositórios. Compartilhar o status detalhado das validações.
  - \[Rodrigo Silva De Carvalho\] Confirmar Aprovações: Confirmar com Zagueto se o fluxo de aprovação nos pull requests é acionado de forma automática ou manual.
  - \[Rodrigo Silva De Carvalho\] Validar Rollback: Verificar com Zagueto a viabilidade técnica da implementação do rollback no plano de RBAC customizado.
  - \[Julia Campos Torres Lage\] Atualizar Rodrigo: Notificar Rodrigo caso haja alguma atualização sobre o tema vinda de Mateus até a segunda-feira.
  - \[O grupo\] Apresentar Status: Apresentar o status atualizado do projeto e as próximas etapas na reunião da próxima quinta-feira.

  
  

### **Detalhes**

  - **Atualização sobre Priorização da Liderança**: Julia Campos Torres Lage informou que Mateus não pôde comparecer à reunião para fornecer uma atualização detalhada, embora tenha levado o tópico da necessidade de prioridade para a reunião de liderança, conforme solicitado ([00:03:44](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.j1vtjxjdf0hx)). Maiara Silva De Oliveira esteve presente na reunião, sendo apresentada por Julia Campos Torres Lage como integrante de seu time de RC ([00:04:35](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.v3nvtg6etu0o)).
  - **Estratégia de Validação do Piloto**: Rodrigo Silva De Carvalho explicou que o repositório "payments" foi selecionado para o piloto de validação das GMoods por possuir volume de deploy suficiente sem impactar os "cadocs" (relatórios contábeis), que estão sendo gerados atualmente ([00:04:35](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.v3nvtg6etu0o)). O repositório "banquinho" foi removido temporariamente do piloto para evitar interferências nesses relatórios, com o objetivo de reintegrar todos os repositórios após a conclusão bem-sucedida da fase inicial ([00:05:35](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.luqgfuig8x5d)) ([00:16:31](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.x4ys8m2cph3l)).
  - **Problemas no Fluxo de Aprovação de Pull Request**: Julia Campos Torres Lage relatou problemas técnicos com um Pull Request (PR) de Gabriel, que não acionou automaticamente o grupo de aprovação mapeado na matriz, apesar de ter incluído os pares e o gestor necessários ([00:06:33](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.gih35tbqttn6)) ([00:14:28](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.ylrwb57ucz9h)). Rodrigo Silva De Carvalho e Julia Campos Torres Lage discutiram se o erro ocorreu pela ausência de um grupo definido no repositório ou por falha no sistema, sendo necessário confirmar com a equipe de IAM a inclusão correta dos grupos para evitar que o fluxo dependa de configurações manuais ([00:06:33](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.gih35tbqttn6)) ([00:13:21](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.ln20j9damkq6)).
  - **Requisitos da Matriz de Aprovação**: Foi confirmado que a matriz exige a aprovação de dois engenheiros (pares) e um líder de tribo (ou STF) para casos planejados e não planejados ([00:07:40](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.jnrtbf8x2zag)) ([00:09:35](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.q2p3svmahkpy)). Rodrigo Silva De Carvalho reconheceu ter se equivocado anteriormente sobre as exigências, validando, após revisão da documentação, que a configuração atual do PR de Gabriel seguia corretamente as diretrizes estabelecidas ([00:08:34](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.m4vli02m6ekn)).
  - **Automação na Atribuição de Revisores**: Julia Campos Torres Lage expressou preocupação com a dependência de processos manuais na atribuição de revisores para evitar riscos, como a escolha seletiva de pares que poderiam aprovar sem uma revisão crítica. Foi discutida a necessidade de utilizar grupos de desenvolvedores ("inner source") para que as aprovações sejam delegadas automaticamente aos grupos responsáveis, como ocorre em exemplos como o "long management", onde a aprovação de membros do grupo "Long Devs" é mandatória para o prosseguimento do PR ([00:12:01](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.qssz8qivx22r)).
  - **Bloqueio de Merge em Master**: Rodrigo Silva De Carvalho informou que resta validar a restrição de "merge" na branch "Master" quando todas as aprovações necessárias não foram obtidas. Este item está pendente de conclusão pelo colaborador Zagueto, que também está atuando em uma demanda de MTLS junto com o colaborador Zanon, o que tem impactado a velocidade de entrega destas atualizações ([00:17:16](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.1nqr9yfv6ti)).
  - **Desafios no Processo de Rollback**: A equipe discutiu a necessidade de estruturar um processo de "rollback" seguro ([00:18:19](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.da7z5sf8xbii)). Rodrigo Silva De Carvalho pontuou que é fundamental garantir que, ao realizar um "rollback", o engenheiro não introduza novo código inadvertidamente, ressaltando que o planejamento de um "RBAC customizado" exigirá soluções criativas para garantir a integridade do processo ([00:19:18](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.c5v0u0tij130)).
  - **Próximos Passos e Agendamento**: Rodrigo Silva De Carvalho comprometeu-se a fornecer atualizações na segunda-feira, após validar os testes pendentes com Zagueto. O plano envolve realizar uma reunião de 40 a 60 minutos para executar uma demonstração prática do fluxo, acompanhando os Pull Requests desde o início em um ambiente controlado, para validar as melhorias propostas e o processo como um todo ([00:17:16](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.1nqr9yfv6ti)) ([00:20:10](https://docs.google.com/document/d/162gnxf4t0Ts-TwActv8C8AQR4XytpZdtGMvTgWq1EOE/edit?ouid=108913238464406425154#heading=h.4h1a1n0u0z8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=YMAIaYXnf_lAX_yoz2yHDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Weekly - \[Change Management\] - Transcrição**

### **00:03:44**

  

**Rodrigo Silva De Carvalho:** Olá,

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** atraso aí tudo e

**Julia Campos Torres Lage:** tudo bom?

**Rodrigo Silva De Carvalho:** você?

**Julia Campos Torres Lage:** Bem, tranquilo. Acho que o falando,

**Rodrigo Silva De Carvalho:** Acho que seu fone, seu fone acho que tá para cima, porque eu não tô te ouvindo bem não.

**Julia Campos Torres Lage:** tá me ouvindo melhor agora?

**Rodrigo Silva De Carvalho:** Ah, melhorou um pouco. Uhum.

**Julia Campos Torres Lage:** Eh, o Mateus falou, né, que ele não consegui entrar aqui.

**Rodrigo Silva De Carvalho:** Ele ele me mandou uma mensagem aqui. Eh,

**Julia Campos Torres Lage:** Boa.

**Rodrigo Silva De Carvalho:** vocês conseguiram falar assim com a galera para entender se a gente vai ter um pouco mais de força,

**Julia Campos Torres Lage:** Então,

**Rodrigo Silva De Carvalho:** como ficou?

**Julia Campos Torres Lage:** ele acabou que ele não passou, ele só me avisou que ele não ia estar aqui e eu achei que ele fosse trazer o update aqui,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** mas enfim. Eh, eu sei que ele falou disso na reunião de liderança,

**Rodrigo Silva De Carvalho:** Olá,

**Julia Campos Torres Lage:** tá? Eh, ei, Mayara,

**Rodrigo Silva De Carvalho:** boa

**Julia Campos Torres Lage:** tudo bem?

**Maiara Silva De Oliveira:** Tudo.

  
  

### **00:04:35**

  

**Rodrigo Silva De Carvalho:** tarde.

**Julia Campos Torres Lage:** Eh, Rodrigo, você conhece a Mayara,

**Rodrigo Silva De Carvalho:** Hum, não,

**Julia Campos Torres Lage:** não?

**Rodrigo Silva De Carvalho:** primeira interação. Tudo

**Julia Campos Torres Lage:** A Mayara fica aqui no meu time de RC também.

**Rodrigo Silva De Carvalho:** bem?

**Julia Campos Torres Lage:** Ela tava, ela tava ausente, mas daí agora ela retornou. Aí a acredito que a Ida tenha incluído ela aqui no B também.

**Rodrigo Silva De Carvalho:** É, tá bom.

**Julia Campos Torres Lage:** Bom, eh, mas eu sei que ele levou, tá, pro pessoal de liderança, eh, pra reunião de liderança com o pessoal pedindo uma prioridade, uma atenção. Aí eu não sei se você viu, na verdade, você viu que você respondeu, né, que o Rafa mencionou um request lá que você pedia a correção dos repositórios que foram

**Rodrigo Silva De Carvalho:** Eh,

**Julia Campos Torres Lage:** listados.

**Rodrigo Silva De Carvalho:** eu tinha pedido porque a gente tinha incluído todos e a gente tá no momento de geração de cadooc e como esse negócio ainda não tá,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** né, 100% ajeitado do jeito que a gente gostaria, Eu pedi para ele deixar só um que é o de

**Julia Campos Torres Lage:** Угуm.

**Rodrigo Silva De Carvalho:** payments.

  
  

### **00:05:35**

  

**Rodrigo Silva De Carvalho:** Payments, não me lembro exatamente qual era o repositório. Se que a gente avaliou um que tivesse volume de deploy pra gente validar as GMoods, mas que não impactasse os cadocs. Por isso que a gente tinha tirado o banquinho, inclusive, porque o banquinho é o que mais a gente sobe. Isso ia impactar todas as tratativas em cima do relatório contábil que a gente tá gerando. Mas é, era transitório, né?

**Julia Campos Torres Lage:** Certo.

**Rodrigo Silva De Carvalho:** Era para fazer o piloto validar. Quando tivesse tudo funcionando, a gente voltava todos os

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** repos.

**Julia Campos Torres Lage:** Eh, eh, eu não tive um update porque o Mateus me mandou mensagem quase agora, na verdade, falando que ele não ia conseguir participar, que teve que seentar.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** Mas eu queria entender que é o seguinte, porque na verdade essa semana o Gabriel eh

**Rodrigo Silva De Carvalho:** O Zaguito te procurou, né? Eu pedi para ele te procurar.

**Julia Campos Torres Lage:** eh eu tava numa reunião de editoria,

**Rodrigo Silva De Carvalho:** Sim.

**Julia Campos Torres Lage:** mas acabou que eu até migrei pra reunião deles. Eles me mostraram, mas o caso lá é porque não eles não tinham ainda passado pela segunda etapa de aprovação que tá descrita na matriz.

  
  

### **00:06:33**

  

**Julia Campos Torres Lage:** Só que eu entendo que além disso a gente teve um outro problema. Ele me mandou por request, só que eu não tenho acesso, mas ele me mandou por request e eu queria, na verdade, confirmar, mas aí teria que ser com Rafa. é que eu achei estranho porque o PR dele não puxou o grupo de aprovação, apesar dele ter colocado, né, os dois pares mais o manager, eu entendi pela explicação do Rafa e pelo que a gente tem de exemplo que isso puxaria as aprovações do dos grupos, né, que foram mapeados lá com o nome da tribo e etc. No caso do PR, do Gabriel não puxou. E aí eu fiquei na dúvida se não puxou,

**Rodrigo Silva De Carvalho:** Yes.

**Julia Campos Torres Lage:** porque aquele repositório não tem o request, né, com o nome da tribo e aí seria o caso de pedir a M para incluir, por exemplo, ou se é porque a gente teve um erro. Mas enfim,

**Rodrigo Silva De Carvalho:** É, tem dois itens que ficaram confusos para mim.

**Julia Campos Torres Lage:** eh,

**Rodrigo Silva De Carvalho:** Um deles, talvez eu que tenha deixado passar nas nossas conversas. Um deles é que a aprovação do PR tá pedindo,

**Julia Campos Torres Lage:** tá

**Rodrigo Silva De Carvalho:** isso para normal, tá planejada e não planejada, tá pedindo a aprovação de um leadership,

  
  

### **00:07:40**

  

**Julia Campos Torres Lage:** sério.

**Rodrigo Silva De Carvalho:** que no caso é o EL que a gente tinha falado, né, ou o STF,

**Julia Campos Torres Lage:** E Aham.

**Rodrigo Silva De Carvalho:** mas tava pedindo de mais dois

**Julia Campos Torres Lage:** Não, tava pedindo de dois.

**Rodrigo Silva De Carvalho:** pares.

**Julia Campos Torres Lage:** No caso, quando eles me chamaram pro pro papo, pelo menos eh o que eu entendi foi quando eles me chamaram pro papo, eles tinham colocado, já tinha a sua provação e tinha uma aprovação de um eh de um par,

**Rodrigo Silva De Carvalho:** Mhm.

**Julia Campos Torres Lage:** né, que seria o stff ou o Lídia. Acho que até o Ivan que tinha aprovado, se eu não me engano. Então tinha um de cada, mas aí faltava o segundo, né, porque são dois pares mais um uma aprovação sua. Uma dois,

**Rodrigo Silva De Carvalho:** Hum.

**Julia Campos Torres Lage:** não é?

**Rodrigo Silva De Carvalho:** Não, então é, era isso, isso que ficou confuso quando tava falando com ele. Parecia que precisava de duas aprovações de pares, dois engenheiros, melhor dizendo, e mais uma do líder aí. Aí beleza.

**Julia Campos Torres Lage:** Hum.

**Rodrigo Silva De Carvalho:** A do líder tá tá certo. É a do Ivan mesmo ou a de um stff,

  
  

### **00:08:34**

  

**Julia Campos Torres Lage:** É

**Rodrigo Silva De Carvalho:** que foi o que a gente combinou.

**Julia Campos Torres Lage:** isso.

**Rodrigo Silva De Carvalho:** Agora de dois pares tem time que nem tem três engenheiros.

**Julia Campos Torres Lage:** Eu te mandei ela no chat porque eu não tenho acesso a ela pra gente constar

**Rodrigo Silva De Carvalho:** Deixa eu

**Julia Campos Torres Lage:** aqui que aí a gente já

**Rodrigo Silva De Carvalho:** ver.

**Julia Campos Torres Lage:** olha.

**Rodrigo Silva De Carvalho:** Vocês estão escutando um barulho aí? É meu cachorro, tá? Não sou eu não. Meu cachorro tá arrancando tão alto. Vocês estão escutando,

**Julia Campos Torres Lage:** Tá dando para ouvir, né?

**Rodrigo Silva De Carvalho:** né? É um bulldog, né? Então não tem jeito.

**Julia Campos Torres Lage:** Gra

**Rodrigo Silva De Carvalho:** Deixa eu colocar na tela aqui. Tá vendo, ó? Aqui tá pequeno ou dá para ver? Dá para ver, né?

**Julia Campos Torres Lage:** Dá para ver?

**Rodrigo Silva De Carvalho:** Tá vendo, ó? Tem tem dois tem dois pares aqui,

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** ó. A Xenia, que é uma engenheira, e o George.

**Julia Campos Torres Lage:** beleza.

  
  

### **00:09:35**

  

**Rodrigo Silva De Carvalho:** Então, precisou de duas aprovações de pares mais a do líder, que é o Ivan.

**Julia Campos Torres Lage:** Então, tá certo pela matriz, porque a matriz nossa fala assim, ó, planejada, não planejada, dois pares mais uma tribulad, tá certo? pela matriz.

**Rodrigo Silva De Carvalho:** Hum.

**Julia Campos Torres Lage:** O problema, na verdade,

**Rodrigo Silva De Carvalho:** Eu que então eu que devo ter deixado passar.

**Julia Campos Torres Lage:** hum, tá. É, não, pela matriz,

**Rodrigo Silva De Carvalho:** É que a minha aqui ignora.

**Julia Campos Torres Lage:** tá certo?

**Rodrigo Silva De Carvalho:** Eu só aprovei para para ver se passava,

**Julia Campos Torres Lage:** para seguindo.

**Rodrigo Silva De Carvalho:** mas o o que tá certinho é isso aqui.

**Julia Campos Torres Lage:** Aham.

**Rodrigo Silva De Carvalho:** Agora então foi eu que deixei passar dois pares.

**Julia Campos Torres Lage:** Só que aí o que é isso tá até na apresentação do Raf também, tá lá no no cataloguinho enfiamo. Eh, eu bati com eles no dia com o Gabriel e o Ivan, aí tava certo a quantidade.

**Rodrigo Silva De Carvalho:** M.

**Julia Campos Torres Lage:** O que eu achei estranho porque pela apresentação deveria ser os dois pares, mas ele deveria puxar o tribo lead, né? assim, o nome da o grupo, nome da tribo vai leadership.

  
  

### **00:10:36**

  

**Julia Campos Torres Lage:** Aí aí seria a aprovação do L e não aconteceu. Ele ele eles pediram aprovação a Vulsa, né?

**Rodrigo Silva De Carvalho:** É, pediu a

**Julia Campos Torres Lage:** É, foi isso que eu que eu vi com os meninos.

**Rodrigo Silva De Carvalho:** vos.

**Julia Campos Torres Lage:** Aí eu fiquei uma coisa que talvez você saiba me responder para eu juntar o que que a gente vai precisar ajustar com rau alguém lá de esconderj essas aprovações elas vão de forma automática ou eu tô entendendo errado?

**Rodrigo Silva De Carvalho:** Como

**Julia Campos Torres Lage:** Por exemplo, quando eu ele criou,

**Rodrigo Silva De Carvalho:** assim?

**Julia Campos Torres Lage:** Gabriel criou o criou o PE, ele passa lá pelo pelo eh pelas validações do Git Analy e ele ele busca quais aprovações tem que ter ou o Gabriel como criador do PR designa para esse tipo de aprovação. Dois pares

**Rodrigo Silva De Carvalho:** Não tenho certeza.

**Julia Campos Torres Lage:** emum

**Rodrigo Silva De Carvalho:** Talvez ele já atribua, mas eu não recebo nenhuma notificação. Por exemplo, eu acho que ninguém recebeu porque eu não recebi e aí os meninos que compartilharam, né? Deixa eu ver uma coisa aqui

**Julia Campos Torres Lage:** M.

**Rodrigo Silva De Carvalho:** rapidinho. É, eu só recebo o trad de e-mail de e-mail do PR a partir do momento que eu aprovo.

  
  

### **00:12:01**

  

**Rodrigo Silva De Carvalho:** Antes disso, eu não sou notificado,

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** mas eu posso confirmar, tá? se ao criar o PR ele já atribui as pessoas automaticamente ou se ele teve que endereçar o o reviewer

**Julia Campos Torres Lage:** Eh, por que que eu tô perguntando? Porque a ideia é a gente não ter eh trabalhos manuais. e além de trabalhos manuais, depender de que as pessoas sigam o processo. Então, eu entendo que se for manual, se o Gabriel tiver colocado manualmente essas pessoas, a gente tem um outro problema que é exemplo, né? O Gabriel poderia escolher uma pessoa que vai aprovar tudo para ele, tem um cargo que entra dentro desse conceito aí, sei lá, ele é muito amigo do Rodrigo e ele vai pedir sempre o Rodrigo para provar. Então isso não garante que o Rodrigo vai olhar de fato impato,

**Rodrigo Silva De Carvalho:** eh,

**Julia Campos Torres Lage:** etc.

**Rodrigo Silva De Carvalho:** deveriam serem grupos de develo. Eh, e aí, por exemplo, num caso de inner source,

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** nercem da vida, o grupo que aprova, por exemplo, de scd é o grupo X. Se alguém tiver fazendo iners forcing nesse repositório, quando ele submeter o PR, tem que cair paraa revisão desse grupo X, independente se foi ele que fez ou não.

  
  

### **00:13:21**

  

**Julia Campos Torres Lage:** é,

**Rodrigo Silva De Carvalho:** Assim como tem lá em, eu não sei se aqui tem, preciso confirmar, em long management, os repositórios de long tem,

**Julia Campos Torres Lage:** Eu

**Rodrigo Silva De Carvalho:** por exemplo, tem o grupo Dev, Long Devs, esse é o nome do grupo. Se não tiver aprovação de quem tá nesse grupo, o PR não passa. Eu, por exemplo, entrei e aprovei. Ficou a minha aprovação num PR no sábado que o Baj tava precisando. Mas como eu não fazia parte do grupo, meu PR ficou aprovado, mas ele não mudou em nada das rules do PR, entendeu?

**Julia Campos Torres Lage:** Tá? Eh, porque aí o que eu tava vendo é se a a o problema que a gente identificou com as perd Gabriel, o grupo não veio conforme a gente desenhou, então a gente tem que entender porque que ele não puxou o grupo. Aí eu tava vendo que pode ser porque o repositório não tem o grupo definido ali como como eh request, né? Ele não busca lá, não tem um o grupo definido como aprovador daquele repositório e que eu acho que entra no caso que o Rafa colocou na documentação, que é se não tiver tem que pedir o time de IAM para incluir.

**Rodrigo Silva De Carvalho:** Угуm.

  
  

### **00:14:28**

  

**Julia Campos Torres Lage:** Mas eu entendo eh que a gente tem que olhar para isso. É o primeiro ponto que a gente identificou é não tá puxando o grupo. Eh, segundo, se puxa o grupo, puxa automático ou depende da pessoa enviar ou como que é? Porque eu também fiquei na dúvida, acabou que na hora eu, como eu tava numa reunião da auditoria e pulei para dos meninos, eu realmente não perguntei pro Gabriel porque eu tava com duas reuniões simultâneas, mas eh confirmar isso e eu queria saber eh porque eu vi a movimentação lá no grupo SU com Rafa, eh do que que tinha surgido aquele PR e aí eu entendi que ele então já foi emergado e hoje a gente tá trabalhando só com o eh tá no fluxo só o o repos do do

**Rodrigo Silva De Carvalho:** É, deixa eu confirmar aqui qual que ele

**Julia Campos Torres Lage:** PS.

**Rodrigo Silva De Carvalho:** deixou que eu não lembro mais o PR. Pera aí. Eh,

**Julia Campos Torres Lage:** Tô abrindo também.

**Rodrigo Silva De Carvalho:** É só bem payments.

**Julia Campos Torres Lage:** Tá. E aí a o o Zanon, o Zanon não, o Aurélio Saraiva, não sei se você viu, mas ele respondeu essa mensagem do Rafa falando que colocaria o banquinho também.

  
  

### **00:16:31**

  

**Rodrigo Silva De Carvalho:** É,

**Julia Campos Torres Lage:** Eu não entendi essa verdade

**Rodrigo Silva De Carvalho:** a a gente vai colocar, mas o banquinho foi o que eu comentei,

**Julia Campos Torres Lage:** dele.

**Rodrigo Silva De Carvalho:** é o repositório que mais tem mudança agora e impactaria o cadooc.

**Julia Campos Torres Lage:** Ah, tá.

**Rodrigo Silva De Carvalho:** Então se a gente tivesse feito com mais antecedência,

**Julia Campos Torres Lage:** Ele tava se

**Rodrigo Silva De Carvalho:** legal,

**Julia Campos Torres Lage:** tava,

**Rodrigo Silva De Carvalho:** mas como já tá na semana da geração dos relatórios contábeis, isso vai parar o

**Julia Campos Torres Lage:** não entendi.

**Rodrigo Silva De Carvalho:** time

**Julia Campos Torres Lage:** Ele ele mencionou no sentido de colocar o banquinho para ter essas regras, né?

**Rodrigo Silva De Carvalho:** para ter isso.

**Julia Campos Torres Lage:** Ah, tá beleza.

**Rodrigo Silva De Carvalho:** Assim, a gente vai pôr todos os oitos,

**Julia Campos Torres Lage:** Não devia.

**Rodrigo Silva De Carvalho:** né? Mas é só pra gente validar primeiro.

**Julia Campos Torres Lage:** Tá. Eh, beleza.

**Rodrigo Silva De Carvalho:** E aí o o único item que tá em aberto ainda, que o Zagueto ainda não conseguiu fechar tudo e me dar um status final, é com relação a a não ser proibitivo o Merge no na Master,

**Julia Campos Torres Lage:** Ja.

**Rodrigo Silva De Carvalho:** mesmo sem todas as aprovações.

  
  

### **00:17:16**

  

**Rodrigo Silva De Carvalho:** Lembra que eu comentei? Então isso ele tá terminando de validar,

**Julia Campos Torres Lage:** Uh.

**Rodrigo Silva De Carvalho:** é porque ele ele tá em conjunto com uma outra demanda que é essa do BTG aí, do MTLS junto com os ANOM. Por isso que as coisas não estão andando tão rápido assim.

**Julia Campos Torres Lage:** Ah, tá.

**Rodrigo Silva De Carvalho:** Mas a nossa ideia é fechar tudo isso essa semana. Aí na segunda já consigo fazer um follow com você para te passar se realmente a gente tem

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** problemas pra gente atacar isso e na quarta-feira,

**Julia Campos Torres Lage:** tá,

**Rodrigo Silva De Carvalho:** quinta-feira que vem, a gente trazer um status aqui para todo mundo.

**Julia Campos Torres Lage:** tá. Eh, eu eh esse e tenho tão na dúvida porque, por exemplo, quando o Gabriel me puxou com o Ivan eh o problema é que ele tava ah não, mas esquece, ele tava enfrentando o problema do MG, só que era porque não tinha as pessoas de aprovação do filho da matriz, então são coisas diferentes.

**Rodrigo Silva De Carvalho:** É, aí na verdade ele tava tentando seguir o caminho correto. O que aconteceu na semana passada foi que ele caiu nesse estágio porque o repositório já tava lá na flag de regulatório e aí a orientação do Zanão foi: "Não, você ainda consegue fazer o merge".

  
  

### **00:18:19**

  

**Julia Campos Torres Lage:** Aha.

**Rodrigo Silva De Carvalho:** E aí ele foi só executou, aí passou pelos testes do CA e ele conseguiu mergar em

**Julia Campos Torres Lage:** Tá beleza. Eh, eu tô vai ter o resumo da reunião,

**Rodrigo Silva De Carvalho:** produção.

**Julia Campos Torres Lage:** mas de qualquer forma eu anotei os pontos que a gente precisa. Olha, você vai me dar um retorno sobre essa questão do MED. Eu já anotei sobre o fluxo de aprovação, no caso do grupo e se o envio da Aí você falou que vai olhar, né? Você consegue saber se o envio é manual ou automático?

**Rodrigo Silva De Carvalho:** É isso.

**Julia Campos Torres Lage:** Também

**Rodrigo Silva De Carvalho:** eu confirmo com o zagueto.

**Julia Campos Torres Lage:** fala

**Rodrigo Silva De Carvalho:** E aí seria muito importante se a gente conseguisse fazer um cenário de rback também, que eu vou tentar provocar o zagueiro aqui pra gente fazer se realmente ele vai conseguir fazer o roback

**Julia Campos Torres Lage:** tá em cima

**Rodrigo Silva De Carvalho:** só do só o comit revert.

**Julia Campos Torres Lage:** do É porque o que a gente o que o Rafa respondeu é

**Rodrigo Silva De Carvalho:** É.

**Julia Campos Torres Lage:** que está conforme a Fintec, né? Que é quando você tem o plano do Robecido lá. O plano do Robec não, né?

  
  

### **00:19:18**

  

**Julia Campos Torres Lage:** Quando você tem o a estrutura do que foi feito, ele volta para aquela última

**Rodrigo Silva De Carvalho:** E se você tiver marcadinho lá no plano de RBAC como def,

**Julia Campos Torres Lage:** versão.

**Rodrigo Silva De Carvalho:** aí ele vai fazer o revertão anterior. Simples assim. Agora o H black, o H black, o HBC customizado, é que a gente precisa pensar como é que a gente vai cercar esse cenário,

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** que isso a gente nem discutiu. Então, quando eu tiver um plano de rollback,

**Julia Campos Torres Lage:** tá.

**Rodrigo Silva De Carvalho:** né, como é que eu garanto que o engenheiro tá realmente fazendo rback só dos passos que ele colocou e que ele não tá colocando nada novo lá

**Julia Campos Torres Lage:** Tá. É,

**Rodrigo Silva De Carvalho:** dentro?

**Julia Campos Torres Lage:** nossa, isso aí um comitê de Gundo de complexo.

**Rodrigo Silva De Carvalho:** É.

**Julia Campos Torres Lage:** E aqui falar de comitê não vai É.

**Rodrigo Silva De Carvalho:** Vamos precisar ser criativos para isso.

**Julia Campos Torres Lage:** Tá. Não, eu tô te perguntando porque eu tô juntando os pontos e aí qual que é a minha ideia? Eh, claro que eu preciso, né,

**Rodrigo Silva De Carvalho:** Nice.

  
  

### **00:20:10**

  

**Julia Campos Torres Lage:** que você tenha conseguido fechar os testes aí com o Gabriel, mas a ideia é se tendo isso na segunda-feira, eh, a gente faz o fup, eh, aí você me passa certinho o detalhe que foi. Eu, eh, já perguntei aqui o Mateus se ele conseguiu fechar alguma renda. Sei lá que seja melhor pra gente ter o papo com o time de Fond ou com Rafa ou quem for designado para ajudar a gente. Mas a ideia é tendo isso segunda-feira eu já listar isso. a gente, eu, eu atualizo lá no canal,

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** né, os pontos que a gente tá tratando e passar com eh com deixa, porque a gente vai depender deles de dessa, né, nesse momento, para poder corrigir o que a gente entendeu que é um problema de fato, esclarecer o que foi uma dúvida que está em aberto para nós e também pra gente ter um espaço ali que é o que você falou de pelo menos 1 hora ou 40 minutos que seja para fazer um do zero, acompanhar os que estão sendo feitos naquele eh repositório e aí fazer o piloto, sabe?

**Rodrigo Silva De Carvalho:** Sim. E aí depois a gente começa já a discutir o que que vem de

**Julia Campos Torres Lage:** Mas aham de melhoria que aí entra essa

  
  

### **00:21:16**

  

**Rodrigo Silva De Carvalho:** V2.

**Julia Campos Torres Lage:** questão, por exemplo, do Robec eh como um todo, né? O processo como um todo e alguns outros pontos que eu anotei aqui que a gente já tinha discutido como V2

**Rodrigo Silva De Carvalho:** É esse score de time,

**Julia Campos Torres Lage:** também,

**Rodrigo Silva De Carvalho:** aprovação automática, tem algumas evoluções que podem ser feitas,

**Julia Campos Torres Lage:** tá? Beleza. Eh,

**Rodrigo Silva De Carvalho:** sim.

**Julia Campos Torres Lage:** beleza. Eu, eh, se eu tiver alguma atualização, eh, sobre esse tema até segunda, eu te falo, mas realmente nesse momento eu tô na mesma página que você.

**Rodrigo Silva De Carvalho:** Tá bom.

**Julia Campos Torres Lage:** Se o Mateus não me trouxe nada de novo, mas eu sei que ele já levou porque aí conversou comigo, explicou que ele tinha levantado esse ponto na reunião com a Fá e que tinha sido uma prioridade, assim, foi definido uma prioridade para esse assunto,

**Rodrigo Silva De Carvalho:** Tá bom,

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** combinado. Beleza.

**Julia Campos Torres Lage:** Mas beleza,

**Rodrigo Silva De Carvalho:** Assim que eu tiver novizados eu compartilho com

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** você.

**Julia Campos Torres Lage:** Tá beleza. Obrigada, viu, Rodrigo?

**Rodrigo Silva De Carvalho:** Imagina. Valeu, pessoal. Até mais. Ciao.

**Maiara Silva De Oliveira:** Beijo.

**Rodrigo Silva De Carvalho:** Ciao.

**Maiara Silva De Oliveira:** Tchau pessoal.

  
  

### **A transcrição foi encerrada após 00:22:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr