# ð Observações  

 16 de mar. de 2026

## \[Contracts\] Daily

Convidados [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMTZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.51241vozxhb) 

  

### Resumo

Ajustes de código e revisões de Pull Requests dominaram a discussão, focando na refatoração para multiprodutos, com planos para migração da API Click Sign e o planejamento de iniciativas para os Q1 e Q2.  
  
**Revisão e Acompanhamento de PRs**  
Foi confirmado que todos os Pull Requests (PRs) subiram corretamente e foi solicitado o encaminhamento dos PRs de adequação para acompanhamento. Um ajuste foi subido na sexta-feira, faltando apenas a validação do correto funcionamento dos eventos.  
  
**Refatoração e Melhoria de Código**  
A refatoração rápida para adaptação de contratos para a jornada multiprodutos foi iniciada, sendo criado um V2 do código atual para garantir a segurança. O código do endpoint V2 está sendo melhorado para aplicar o princípio Dry e iniciar os testes unitários.  
  
**Planejamento e Migração de API**  
Foi levantada a questão da migração para a API Click Sign V3 para o iframe de assinatura, cujo tempo estimado de migração será apresentado. Épicos para iniciativas futuras, como o módulo multiproduto e a assinatura em tela, serão criados, divididos para o Q1 e Q2.

### Detalhes

  - **Status de saúde do colega e início da reunião**: Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira iniciaram a reunião e notaram uma comunicação sobre um colega que estava internado em CTI (Centro de Terapia Intensiva ou Terapia Intensiva), o que pode exigir observação. Erika Miwa Takahama também se juntou à reunião ([00:00:00](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.gtl1iohk930j)).
  - **Revisão e acompanhamento dos Pull Requests (PRs)**: Natan Rodrigues De Oliveira confirmou que todos os seus PRs subiram corretamente. Maicon Barbosa Fiuza solicitou que os PRs de adequação fossem passados para a Dani para acompanhamento. Guilherme Malinski também se juntou à reunião ([00:01:59](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.7dkti78lw3xp)).
  - **Atualizações sobre o desenvolvimento e Code Review**: Maicon Barbosa Fiuza mencionou um ajuste que a R subiu na sexta-feira, faltando apenas validar o correto funcionamento dos eventos. Ele também tem uma tarefa em Code Review para atualizar a documentação do endpoint de criação de contrato V2. Maicon Barbosa Fiuza também está trabalhando para melhorar o código do endpoint V2 para aplicar o princípio "Don't Repeat Yourself" (Dry) e planeja concluir essa parte e iniciar os testes unitários hoje ([00:04:02](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.rvze8nrxnf0p)).
  - **Refatoração para adequação de multiprodutos**: Natan Rodrigues De Oliveira está fazendo uma refatoração rápida para adaptar o processo de contratos para a nova jornada de multiprodutos, que também servirá de base para a equipe de cartão de crédito. Ele espera fechar a tarefa em breve e produzir a documentação necessária. Para garantir a segurança, Natan Rodrigues De Oliveira criou um V2 para o estado atual, pois não conseguiu evitar que o código antigo fosse afetado pela refatoração ([00:05:11](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.hty6psci55wk)).
  - **Status do Frame de Carregamento (Frame Carre)**: Maicon Barbosa Fiuza notou que a colega responsável por essa tarefa está doente, mas ela deixou o status da atividade e produziu uma documentação. Erika Miwa Takahama sugeriu que a tarefa fosse movida para o status "Work In Progress" (WIP), pois não havia retornado para o "To Do" (TD) ([00:06:06](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.4xqoj2gwyout)).
  - **Questões sobre a experiência do usuário na assinatura de contratos**: Natan Rodrigues De Oliveira comentou que a colega responsável pelo Frame Carre apresentou a tarefa e indicou que a experiência não seria igual à do alto, pois eles usam a versão V1 ([00:06:06](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.4xqoj2gwyout)). Natan Rodrigues De Oliveira notou que a equipe de alto também utiliza a V1, indicando que pode ser necessário adaptar como são exibidos os documentos e botões. A responsável pela tarefa deverá apresentar mais detalhes para o time ([00:06:59](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.11e7kyhnvm7)).
  - **Considerações sobre a migração de versão da API da Click Sign**: Guilherme Malinski levantou o ponto de que existe a V3 da API Click Sign e questionou se seria melhor atualizar para a versão mais recente para o iframe de assinatura. Natan Rodrigues De Oliveira havia solicitado um levantamento sobre o tempo necessário para essa migração, visto que ela afeta várias partes do código. O tempo estimado para a migração será provavelmente apresentado na reunião com a responsável ([00:06:59](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.11e7kyhnvm7)).
  - **Planejamento de iniciativas futuras**: Guilherme Malinski informou que criaria os épicos para as iniciativas, que serão divididas para o Q1 e Q2, focando em atividades como a assinatura em tela (para alto) e o módulo multiproduto. A iniciativa multiproduto, já sendo trabalhada por Natan Rodrigues De Oliveira, incluirá perfis como garantidor e quem tem débito. Guilherme Malinski conversou com o Henrique e eles podem discutir na planning a abordagem do time para detalhar épicos e puxar \*spikes\* e histórias técnicas ([00:07:53](https://docs.google.com/document/d/1wAJWsWVcVN-nCAc14Bb382cJMcH4hRcmffolQjznJfk/edit?ouid=108913238464406425154#heading=h.nh6z0mvthzvw)).

### Próximas etapas sugeridas

  - Natan Rodrigues De Oliveira deve fechar a refatoração de contratos a multiprodutos e produzir uma documentação.
  - Guilherme Malinski deve criar o épico, detalhar os perfis e iniciar as spikes de multiproduto, pensando em garantidor, débito e crédito.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Nk5N3WhQIkUt9xJTADWuDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 16 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natão? Beleza?  
**Natan Rodrigues De Oliveira:** Alô, alô,  
**Maicon Barbosa Fiuza:** Alô.  
**Natan Rodrigues De Oliveira:** me ouve?  
**Maicon Barbosa Fiuza:** Ah, agora te ouço.  
**Natan Rodrigues De Oliveira:** Ei, mano, tudo  
**Maicon Barbosa Fiuza:** Tudo bem,  
**Natan Rodrigues De Oliveira:** bem?  
**Maicon Barbosa Fiuza:** velho. Putz, errei, né, bicho? Agora que eu vi. Oi. c\*\*\*\*\*\*  
**Natan Rodrigues De Oliveira:** É, eu vi agora também.  
**Maicon Barbosa Fiuza:** que bosta,  
**Natan Rodrigues De Oliveira:** Eu fui ver se tinha se tinha alguma mensagem ali,  
**Maicon Barbosa Fiuza:** bicho.  
**Natan Rodrigues De Oliveira:** mas CTI é entendo que eh entendo que é o hospital, né? Ela tá tá  
**Maicon Barbosa Fiuza:** Eh, eu acho que é terapia intensiva, né?  
**Natan Rodrigues De Oliveira:** internada.  
**Maicon Barbosa Fiuza:** É sem terapia intensiva, não é tipo a UTI que tá tipo, mas tem que ficar ali para dar uma uma olhada.  
**Natan Rodrigues De Oliveira:** Aham.  
**Erika Miwa Takahama:** Bom dia.  
**Maicon Barbosa Fiuza:** Bom dia, Érica, tudo bem?  
   
 

### 00:01:59

   
**Erika Miwa Takahama:** Tudo bem,  
**Natan Rodrigues De Oliveira:** Hum. Temos alguns beross aí pra gente analisar, pedir pro pessoal mandar para cá. Ei, gente, bora, bora  
**Maicon Barbosa Fiuza:** Bora.  
**Natan Rodrigues De Oliveira:** começar.  
**Maicon Barbosa Fiuza:** Quer que eu compartilhe ou tu?  
**Natan Rodrigues De Oliveira:** Pode ser, pode ser.  
**Maicon Barbosa Fiuza:** Deixa eu mandar aqui que tá na mão já. Quer começar do de validation, mano? Da adequação. Acho que subiu, né? Já se liga.  
**Natan Rodrigues De Oliveira:** Adequação. Deixa eu ver aqui. Porque faltava um PR só. Eu não tô lembrando.  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** Rapidinho. Não, todos os meus PRs subiram certinho.  
**Maicon Barbosa Fiuza:** boa. Quer que eu passe paraa dona ou pode deixar aqui depois bem ver algum?  
**Natan Rodrigues De Oliveira:** Sim. Pode passar para Dani, por favor.  
**Maicon Barbosa Fiuza:** Beleza.  
**Guilherme Malinski:** Bom dia. Bom dia,  
**Maicon Barbosa Fiuza:** Bom dia,  
   
 

### 00:04:02

   
**Natan Rodrigues De Oliveira:** Bom dia,  
**Guilherme Malinski:** Ja.  
**Maicon Barbosa Fiuza:** Gu.  
**Natan Rodrigues De Oliveira:** Так.  
**Maicon Barbosa Fiuza:** Boa. Esse da R aqui ela comentou, né, que ela subiu já os ajustes desse cara, acho que na sexta. Aí tá faltando validar para ver se esteem tá rolando os eventos corretamente ali. Aí comigo tem esse aqui em Code Review, eu abri agora de manhã, ele atualiza a documentação do end point que a gente fez de criação de contrato e cria do da versão da V2 ali. Aí tá em code review. Aí aproveitar que eu já estou abrando aqui e eu tô fazendo o end point V2. Aí eu já terminei de montar ali o end point. Eu só tô dando uma melhora no código porque tem muito código repetido. Aí eu tô tentando colocar aquele dry lá don't repeat yourself e quebrar em funções ali para poder usar tanto no end point antigo e no novo. Aí eu tô minha ideia é terminar esse essa parte hoje e começar os testes unitários já desse caso. Aí tem um contigo aqui na TAN que é fatoração para adequar o processo de contratos a multiprodutos.  
   
 

### 00:05:11

   
**Natan Rodrigues De Oliveira:** Tá, esse cara eu tô fazendo uma refaturação rapidona pra gente poder adaptar a nova jornada para multiprodutos e também já servir como base pro pessoal do de cartão de crédito, tá? Eh, eu tô seguindo com ela, não tem muita coisa, acho que não vai demorar tanto mais, tá? Então, a ideia é que logo mais eu já consiga fechar e produzir uma documentação. Eh, eu só não consegui,  
**Maicon Barbosa Fiuza:** Top.  
**Natan Rodrigues De Oliveira:** ô Maicon, fazer fazer com que ois não seja não  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** seja não seja afetado ali,  
**Maicon Barbosa Fiuza:** Impactado ali.  
**Natan Rodrigues De Oliveira:** tá? Então eu criei, eu criei um V2 ali pro nosso state,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** só pra gente poder apartar e ficar mais seguro,  
**Maicon Barbosa Fiuza:** Não, show.  
**Natan Rodrigues De Oliveira:** tá?  
**Maicon Barbosa Fiuza:** Acho que é é meio mais seguro mesmo, velho. Acho. Tô show demais.  
**Natan Rodrigues De Oliveira:** Fechou? M.  
**Maicon Barbosa Fiuza:** E tem o do Frame Carre, ela comentou também ali no canal, ela tá meio doente assim esses dias, gente.  
   
 

### 00:06:06

   
**Maicon Barbosa Fiuza:** Aí ela, mas ela deixou comentado ali como que tá. Eu acho que ela produziu uma documentação desse cara aqui já, né? Um rolê assim. Aí eu acho que logo mais ela vai apresentar pra  
**Erika Miwa Takahama:** Ah,  
**Maicon Barbosa Fiuza:** gente.  
**Erika Miwa Takahama:** mas então tá em wip. Eu pensei que tinha voltado para TD.  
**Maicon Barbosa Fiuza:** Deixa eu ver se ela chegou.  
**Natan Rodrigues De Oliveira:** É, acho que vale, acho que vale a pena arrastar para whip, tá? Para, para, parain, né?  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** Ela já tava fazendo  
**Maicon Barbosa Fiuza:** deixa eu mandar para cá.  
**Natan Rodrigues De Oliveira:** sim.  
**Maicon Barbosa Fiuza:** Ué, fui para mim.  
**Natan Rodrigues De Oliveira:** Não, sobre esse ponto, ela tinha me apresentado ali, parece que tá tudo encaminhado.  
**Maicon Barbosa Fiuza:** А  
**Natan Rodrigues De Oliveira:** Só tem um ponto que ela comentou que como a gente usa V1, a experiência não seria igual a de alto. Só que pelo que a gente tá vendo, pelo que eu vi, né, das mensagens trocadas, auto também usa V1.  
   
 

### 00:06:59

   
**Natan Rodrigues De Oliveira:** Então, talvez ainda falte a gente ver ali como é que a gente consegue adaptar certinho, né, para ver os documentos, para ver os botões, tudo certinho. Mas isso aí acho que ela vai ela vai apresentar pra gente.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Ч.  
**Guilherme Malinski:** E tem um ponto, né? A tem até a V3 já lá do da API para usar, né? Será que a recomendação seria a gente puxar a mais atualizada  
**Maicon Barbosa Fiuza:** Да.  
**Natan Rodrigues De Oliveira:** Perdão, pode repetir aqui. Mandaram mensagem  
**Guilherme Malinski:** do da Click Sign? Lá a gente tem a V3 já do da do iframe de  
**Natan Rodrigues De Oliveira:** aqui.  
**Guilherme Malinski:** assinatura. Será que já não seria melhor a gente adaptar pra versão mais atualizada?  
**Maicon Barbosa Fiuza:** Вот  
**Natan Rodrigues De Oliveira:** É, eu pedi para ela fazer o levantamento de quanto demoraria essa migração, porque afeta afeta muita coisa aqui pra gente,  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** tá? Aí nessa nessa apresentação que ela vai fazer,  
**Guilherme Malinski:** tá,  
**Natan Rodrigues De Oliveira:** ela provavelmente vai trazer esse tempo aí.  
**Guilherme Malinski:** não fechou.  
   
 

### 00:07:53

   
**Guilherme Malinski:** Maravilha. Legal saber também, porque daí a gente pode deixar isso daí dependendo do esforço para outro momento também, porque o ideal é sempre atualizar quando der, né? Mas daí a gente cruza o esforço ali com o tempo.  
**Natan Rodrigues De Oliveira:** Fechou. Yeah.  
**Guilherme Malinski:** Boa. Bom, eh, hoje à tarde tem planning, aí eu eu vou trazer lá um pouco do criei as iniciativas correndo na sexta-feira ali. Deu tempo de passar todo pro time de PPMA lá. Eu vou começar a criar os épicos agora pra gente poder já ir dividindo como que a gente vai tratar as tarefas que a gente vai fazer em Q1, em Q2. Ali o mais fresco pra gente, principalmente é a assinatura em tela ali, que auto tá vai esperar essa iniciativa. E aí de segundo módulo ali a gente pode ir puxando também aquela de multiproduto, né, que é aqui o Nata já tá fazendo, mas é mais pensando em garantidor, top, quem tem débito, quem tem que e aí eu vou criar esse épico, detalhar um pouco mais ali como que vai ser esses perfis pra gente já ir fazendo as spikes, tal. E aí eu até conversei com o Henrique, a gente pode falar na plan, é mais um acordo do time também de como que vocês querem ir puxando. O Henrique comentou que normalmente a gente detalha muito bem o épico e do épico o time mesmo vai puxando as spikes de como chegar lá, puxa as histórias técnicas ali que a gente tem que fazer. Eu eu eu fiz assim pouco, eu fiz mais em seguros assim, mas em alto lá eu criava história no board, criava uma história do épico detalhando qual que era o esforço que a gente ia ter que fazer naquela história. Mas é porque a iniciativa do Perfuro foi gigantesca, né?  
   
 

### A transcrição foi encerrada após 00:09:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr