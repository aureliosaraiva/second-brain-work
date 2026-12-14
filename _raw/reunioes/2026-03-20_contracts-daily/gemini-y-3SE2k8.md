# ð Observações  

 20 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMjBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.4478ly8xzbim) 

  

### Resumo

O encontro focou em questões de orquestração de eventos, atualizações de documentação e planejamento para transição de conhecimento, via nova arquitetura de eventos.  
  
**Refinamento de Orquestração de Eventos**  
Foi discutida a mudança para um sistema de eventos para perfis não ouro, considerado uma abordagem mais segura do que endpoints. A reunião de refinamento de segunda-feira foi desmarcada, pois as informações poderiam ser repassadas de forma mais rápida.  
  
**Atualizações e Repasse de Documentação**  
Os *dons* para liberação da equipe de cartões foram mesclados à *master* e a documentação SGM foi atualizada. Será feito um repasse de conhecimento SGM e de benefícios para a equipe KTLO na próxima semana.  
  
**Novo Fluxo e Versão de Arquitetura**  
O épico do Auto Equity passará a usar eventos para acionar o fluxo de contrato, afetando geração, assinatura e desembolso. A decisão é aplicar o sistema de eventos apenas na nova arquitetura e perfis, mantendo a versão antiga, via endpoints, apenas para o perfil ouro.

### Detalhes

  - **Agenda de Refinamento de Orquestração de Eventos**: Natan Rodrigues De Oliveira questionou Maicon Barbosa Fiuza sobre a reunião de refinamento da orquestração de eventos agendada por Guilherme Malinski para segunda-feira às 14h, notando que isso se conecta à tese que Maicon Barbosa Fiuza está desenvolvendo ([00:00:00](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.3739k8j19bn)). Maicon Barbosa Fiuza mencionou que começou a trabalhar nisso na tarde anterior e que informará Guilherme Malinski se não conseguir terminar a tempo, enquanto Natan Rodrigues De Oliveira confirmou que os outros perfis (não ouro) usarão eventos e o orquestrador em vez de endpoints, o que consideram uma abordagem mais segura ([00:01:29](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.tbr32fwl7l6x)).
  - **Reavaliação da Reunião de Refinamento**: Guilherme Malinski se juntou à reunião e indicou que a agenda de refinamento que eles marcou para segunda-feira talvez não seja necessária, sugerindo que pode repassar as informações rapidamente se for o caso e desmarcar a reunião. Eles também observaram que o esquema de eventos parece bom para o Autofim, pois permite gerar o contrato no início do processo e o desembolso no final ([00:02:18](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.1sprq7ht4fkx)).
  - **\*\*Atualizações sobre \*Dons\* e Documentação\*\***: Maicon Barbosa Fiuza compartilhou que os \*dons\* desenvolvidos para liberar a equipe de cartões foram mesclados à \*master\* e que a documentação também foi atualizada ([00:03:14](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.90rdjtyjihwe)). Natan Rodrigues De Oliveira confirmou a atualização da documentação SGM e sugeriu que seria útil repassar tanto o SGM quanto o relacionado a benefícios para a equipe de KTLO, o que permitiria à equipe atual focar apenas em \*auto equity\* e na nova esteira ([00:04:30](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.qwq2pdmc702w)) ([00:07:24](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.7myi5yh9tvqh)).
  - **\*\*Resolução de \*Bugs\* e Implementação de Fila FIFO\*\***: Natan Rodrigues De Oliveira subiu um \*Pull Request\* para resolver um \*bug\* em que uma mensagem estava sendo processada simultaneamente por três instâncias ([00:04:30](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.qwq2pdmc702w)). Eles identificaram que o problema pode estar relacionado à fila SQS padrão e, para evitar recorrência, eles criaram uma fila FIFO específica para o \*contracts\*, esperando que isso resolva a questão ([00:05:26](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.apmohrg0sb2h)).
  - **\*\*Progresso em \*Spikes\* e Tarefas Futuras\*\***: Maicon Barbosa Fiuza está trabalhando em um \*Spike\* para mapear as mudanças nos eventos e planeja terminar essa análise hoje ([00:05:26](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.apmohrg0sb2h)). Natan Rodrigues De Oliveira mencionou que está elaborando um plano de execução para uma tarefa própria e o adicionará ao Jira para discussão na segunda-feira. Além disso, eles precisarão retornar a um \*card\* antigo, que trata de uma divergência de dados, assim que o \*Spike\* mais prioritário for concluído ([00:06:33](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.a65os41lyc9d)).
  - **Repasse de Conhecimento para KTLO**: Natan Rodrigues De Oliveira comunicou a Henrique Luiz Sousa que o \*card\* de documentação do SGM foi finalizado e que eles estão prontos para fazer o repasse para o KTLO, incluindo potencialmente informações de benefícios. Henrique Luiz Sousa concordou com a ideia e planejará uma agenda para a próxima semana para fornecer um contexto geral de \*contracts\* e das tarefas que serão divididas entre as equipes ([00:07:24](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.7myi5yh9tvqh)).
  - **Detalhes do Épico de Orquestração de Eventos**: Guilherme Malinski detalhou o épico que criaram, explicando que o \*Auto Equity\* passará a acionar a esteira de contrato por meio de eventos (\*contract generation pending\*) em vez de \*endpoints\*, o que afetará a geração, assinatura e desembolso do contrato ([00:08:28](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.uwenaphykovz)). Eles enfatizaram que o \*microfrontend\* também deve ser adaptado para refletir os status desse novo fluxo de trabalho ([00:09:29](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.vp1mhq63rn18)). Henrique Luiz Sousa sugeriu que a adaptação do \*microfrontend\* fosse incluída no \*Spike\* já em andamento, o que foi aceito por Guilherme Malinski ([00:10:35](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.hoym1k44a84w)).
  - **Arquitetura e Versionamento de Sistemas**: A equipe concordou que a alteração para o sistema de eventos será aplicada apenas à nova arquitetura do \*Auto Equity\* e aos novos perfis, como Topap e garantidor. Guilherme Malinski especificou que a versão antiga do \*Auto Equity\*, que usa \*endpoints\*, será mantida sem evolução, encerrando no perfil ouro, para evitar complexidade na manutenção ([00:11:19](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.b5c710wkrn5h)). Guilherme Malinski desmarcará a reunião de refinamento de segunda-feira e continuará a finalizar a criação de outros épicos necessários ([00:12:24](https://docs.google.com/document/d/15t7Oiu76GBdTzI8Xec8iIUp9gUbRzOHqUrRy-3SE2k8/edit?ouid=108913238464406425154#heading=h.oomeu23f4hsw)).

### Próximas etapas sugeridas

  - Natan Rodrigues De Oliveira revisará o plano para a execução do spike e o colocará no Gira para discussão na segunda-feira.
  - Natan Rodrigues De Oliveira voltará no card sobre a divergência reportada por Malu após finalizar o spike, que é mais prioritário.
  - Henrique Luiz Sousa puxará uma agenda na próxima semana para dar contexto ao pessoal do KTLO sobre Contracts, o que é um onboarding geral.
  - Guilherme Malinski desmarcará a reunião de refinamento agendada para segunda-feira e finalizará a criação dos outros épicos vinculados ao Spike.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BeExksMz_XFCIN_8K-GgDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã?  
**Natan Rodrigues De Oliveira:** Alô. E aí?  
**Maicon Barbosa Fiuza:** Tudo bom,  
**Natan Rodrigues De Oliveira:** Bom,  
**Maicon Barbosa Fiuza:** mano?  
**Natan Rodrigues De Oliveira:** pô, eu vi, eu vi que o Gui, até queria comentar isso contigo.  
**Maicon Barbosa Fiuza:** Testando, testando.  
**Natan Rodrigues De Oliveira:** Eu vi que o Guima,  
**Maicon Barbosa Fiuza:** Acho que agora foi.  
**Natan Rodrigues De Oliveira:** Alô,  
**Maicon Barbosa Fiuza:** Alô. E aí?  
**Natan Rodrigues De Oliveira:** você me ouve?  
**Maicon Barbosa Fiuza:** Agora mano. E aí?  
**Natan Rodrigues De Oliveira:** Tá. Não, eu tava tava comentando, eu vi que o Gui mandou uma reunião,  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** eu até ia comentar isso contigo, mandou uma reunião para segunda-feira, 2 horas pra gente pra gente fazer o refinamento ali da orquestração de eventos aí. A acho que isso tá ligado com a tese que você tá agora. Aí assim,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** se você não conseguir terminar até lá, só dá um toque  
   
 

### 00:01:29

   
**Maicon Barbosa Fiuza:** Boa, boa.  
**Natan Rodrigues De Oliveira:** nele.  
**Maicon Barbosa Fiuza:** Aí eu comecei o finalzinho ontem, ontem à tarde. Ficou ficar meio em cima falar com ele.  
**Natan Rodrigues De Oliveira:** Fechou. Ah, nice. Perguntei aqui para ele, eh, perguntei aqui para ele se os outros perfis,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né? É porque agora a gente só tá com perfil ouro, né?  
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** Eu perguntei se os outros perfis eles iriam entrar aqui via end point ou via eventos. Aí ele comentou que vai ser via eventos, via orquestrador ali. Menos mal, né,  
**Maicon Barbosa Fiuza:** Mas safe aí tudo  
**Natan Rodrigues De Oliveira:** mano? Porque aí esse esse end point esse end point ele fica muito específico de auto equity cliente  
**Maicon Barbosa Fiuza:** já.  
**Natan Rodrigues De Oliveira:** ouro legado, né?  
**Maicon Barbosa Fiuza:** Uhum.  
**Guilherme Malinski:** E aí, galera,  
**Maicon Barbosa Fiuza:** Vamos lá. E aí,  
**Guilherme Malinski:** bom dia.  
**Maicon Barbosa Fiuza:** G?  
   
 

### 00:02:18

   
**Natan Rodrigues De Oliveira:** E  
**Guilherme Malinski:** Eu marquei uma agenda segunda-feira justamente para falar desse orquestrador aí, mas não sei se vai precisar, mano. Qualquer coisa eu repasso aqui num puse dele rapidinho e aí eu posso desmarcar porque a gente já puxou aí só para dar mais visão aí também.  
**Maicon Barbosa Fiuza:** Beleza,  
**Natan Rodrigues De Oliveira:** não fechou.  
**Maicon Barbosa Fiuza:** mano.  
**Renato Filippelli:** Bom dia.  
**Guilherme Malinski:** E aí,  
**Natan Rodrigues De Oliveira:** Bom  
**Guilherme Malinski:** Renato?  
**Maicon Barbosa Fiuza:** Renato.  
**Guilherme Malinski:** Belê?  
**Renato Filippelli:** Tudo bem? Prazer.  
**Natan Rodrigues De Oliveira:** dia.  
**Renato Filippelli:** Na daily, né? Acho que a primeira dele.  
**Guilherme Malinski:** Vem sempre aí. Eu acho que vai ficar bom também o  
**Natan Rodrigues De Oliveira:** Como é que tá aqui?  
**Guilherme Malinski:** esquema de evento lá que a galera falou, mano. Eles mandou o evento e a gente faz as coisas aqui depois.  
**Natan Rodrigues De Oliveira:** Não vai, vai, vai ficar  
**Guilherme Malinski:** Até para Autofim vai funcionar daí, né?  
**Natan Rodrigues De Oliveira:** melhorzinho,  
**Guilherme Malinski:** Que a Autofim gera o contrato lá no início da esteira e só faz o desembolso lá no fim, né?  
   
 

### 00:03:14

   
**Guilherme Malinski:** Isso mais pra frente, né? Não, agora, mas isso funciona pra galera de lá também.  
**Natan Rodrigues De Oliveira:** não pode crer. É, quanto mais a gente conseguir reduzir regra de negócio aqui dos produtos também vai ser  
**Guilherme Malinski:** Ah,  
**Natan Rodrigues De Oliveira:** massa.  
**Renato Filippelli:** Essa é a ideia.  
**Natan Rodrigues De Oliveira:** Legal.  
**Renato Filippelli:** Estamos perto? Não, estamos longe também, não. Estamos no caminho, graças a Deus. Ah.  
**Natan Rodrigues De Oliveira:** Bom demais. Isso que importa. O gente, eu ia sugerir da gente começar já. Eu preciso sair um pouco mais cedo aí para o almoço.  
**Maicon Barbosa Fiuza:** Tranquilo. Quer que eu compartilhe? Eu tô tá nas máquinas.  
**Natan Rodrigues De Oliveira:** Anda aí.  
**Maicon Barbosa Fiuza:** Manda aqui. Oo tá aparecendo já, né?  
**Natan Rodrigues De Oliveira:** Tô vendo.  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** Comentar de don que a gente subiu ontem os pontos que a gente tinha desenvolvido ali para liberar o pessoal de cartão. Aí eu acho que eles até mergearam alguns pés deles já quees estavam contando com a nossa brint.  
   
 

### 00:04:30

   
**Maicon Barbosa Fiuza:** Já tá na na master. E eu subi também a dox aqui. Acho que tu sub, né, Nat?  
**Natan Rodrigues De Oliveira:** Cara, eu subi. Ah, tá. Eu subô, e eu eh coloquei para Dani ali a documentação do SGM. Aí com essa documentação a gente vai conseguir basicamente repassar o que a gente já tinha repassado em time pro  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** pessoal do KTLO. Aí, eh, a gente conversou da de repassar apenas o SGM, mas acho que também dá para passar as questões de benefícios ali. Aí a gente aproveita e já manda tudo para lá e fica focado só em auto equity e nova  
**Maicon Barbosa Fiuza:** Cara,  
**Natan Rodrigues De Oliveira:** esteira.  
**Maicon Barbosa Fiuza:** uma boa. Vou invalidir. Deixa um do cover que a gente tava tendo lá no Z. Você subir um PR agora também,  
**Natan Rodrigues De Oliveira:** Boa. Subi sim.  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** Eu tô acompanhando, ainda não passou nenhum cliente aqui.  
   
 

### 00:05:26

   
**Natan Rodrigues De Oliveira:** Eh, mas só para resumir, eh, eu tinha visto que eu tinha visto que a gente tinha processado uma mensagem eh ao mesmo tempo por três, por três instâncias ali, por três pods. Eh, eu vi que pode ser pode ter sido algo relacionado a a à fila SKS standard ali que a gente tem padrão no contracts pelo Assink Invoker. Então eu criei uma fila específica FIFO pra gente evitar, né, que isso aconteça. E aí como da última vez tinha dado certo, o contrato tinha ido para propôite, a gente tinha pegado todas as informações necessárias, eu entendo que é para dar certo, tá? Mas eu tô acompanhando ali com Malvar também. Assim que ele responder alguma coisa, eu já eu já analiso. E aí quando o bug realmente tiver resolvido eu coloco para Dani. Fechou?  
**Maicon Barbosa Fiuza:** Boa, mano. Perfeito. Pula prosim. Tem um comigo aqui que é o Spike. Eu tô dando uma olhada nos eventos ali que mudaria aqui do nosso lado. Aí a minha ideia é terminar de mapear esse cara hoje.  
   
 

### 00:06:33

   
**Maicon Barbosa Fiuza:** Aí tem um contigo também, né,  
**Natan Rodrigues De Oliveira:** Boa.  
**Maicon Barbosa Fiuza:** Nat?  
**Natan Rodrigues De Oliveira:** Puxei hoje pela manhã. Eh, eu tô fazendo um plano aqui para para execução, né? E assim que eu tiver assim que eu assim que eu revisar esse plano, eu vou colocar ali no Gira pra gente discutir segunda-feira, beleza?  
**Maicon Barbosa Fiuza:** Boa. Esse daqui a Malu respondeu, tá? Sim, precisa ainda tuar  
**Natan Rodrigues De Oliveira:** Sim, respondeu. Ela falou que seria bom porque tá dando uma divergência.  
**Henrique Luiz Sousa:** Ox.  
**Maicon Barbosa Fiuza:** não.  
**Natan Rodrigues De Oliveira:** Eh, esse card é tão antigo que eu nem lembro qual divergência é, mas assim que eu finalizar ali o car o spike, que eu acho um pouco mais prioritário, a gente volta nesse caso,  
**Maicon Barbosa Fiuza:** Não,  
**Natan Rodrigues De Oliveira:** tá?  
**Maicon Barbosa Fiuza:** perfeito. Gente, de quadro eu acho que é isto. Alguém tem um recadinho?  
**Natan Rodrigues De Oliveira:** Não,  
**Maicon Barbosa Fiuza:** Alguma coisa?  
**Natan Rodrigues De Oliveira:** só aproveitando que o Henrique entrou.  
   
 

### 00:07:24

   
**Natan Rodrigues De Oliveira:** Ô Henrique, eh, eu finalizei aquele card de documentação do SGM e aí a gente já tá preparado para fazer o repasse paraa KTLO. E aí um ponto que eu coloquei aqui é que a gente podia repassar tanto o SGM quanto as coisas de benefícios. Eu acho que seria interessante também a gente fica focado só em auto equity, nova esteira,  
**Henrique Luiz Sousa:** Maravilha. Acho que faz sentido sim. O o de benefícios precisaria de uma de documentação também ou já  
**Natan Rodrigues De Oliveira:** não acho que já tem documentado.  
**Henrique Luiz Sousa:** tá?  
**Natan Rodrigues De Oliveira:** Aí a gente pode aproveitar aquela aquele board lá que a gente fez para para fazer o repasse pro time aqui interno. A gente faz o repasse pro time de Cateló,  
**Henrique Luiz Sousa:** Uhum. Beleza.  
**Natan Rodrigues De Oliveira:** o mesmo esquema ali que eu acho que tá tá bem bom.  
**Henrique Luiz Sousa:** Beleza. É, aí é aí já entra dentro de de contracts também, né? Aí tá.  
**Natan Rodrigues De Oliveira:** Já.  
**Henrique Luiz Sousa:** Aí, nesse cenário, a gente nós vamos ficar vamos nos dividir entre tarefas de encontra que que vem para nós ou para eles, mas aí a gente pode ir me movendo de board para bord.  
   
 

### 00:08:28

   
**Henrique Luiz Sousa:** Beleza, acho que faz sentido. Só então o repasse de conhecimento, a gente precisa fazer uma uma agenda para dar contexto para eles do que é o do que é contracts, o que acontece, né? É um umbordinzão bem bem geral,  
**Natan Rodrigues De Oliveira:** Isso.  
**Henrique Luiz Sousa:** mas faz sentido. Eu vou puxar pra semana que vem uma agenda. Beleza.  
**Guilherme Malinski:** Aí, só para aproveitar que o o Maicon já puxou aí, Natan, se você quiser ir também, você vai sair mais cedo, pode ficar à vontade. É só para repassar aqui, tá? Ô, ô Michael, eu criei lá o épico, depois eu detalhei um pouquinho mais aqui do que que a gente vai ter que fazer, mas em resumo é o que tá lá no spike já, tá? Hoje a gente lá em alta eles eles acionam end points nossos para iniciar a esteira de contrato ali no back end, né? Tudo pelo backoffice lá de autoet, não tem a integração do microfrontend lá porque a gente não usava porque não tinha assinatura em tela e a seria um downgrade lá paraa alta. Enfim, aí a gente usou o esquema de end point aqui.  
   
 

### 00:09:29

   
**Guilherme Malinski:** Então além da gente adaptar para ser por evento, então autoec manda um evento lá de contract generation pending. Aí a gente vai lá e entende que tá pend completa salva na lap. Vai ser meio que esse o resuminho de todas as etapas, tá? de geração de contrato, assinatura e o desembolso. E tem mais um, mais um workflu lá que a gente tem que eu não lembro qual que é, mas é o contractation, os eh os signatures, o disurpment, eu acho que é assim que fala, que é o desembolso, e tem mais um aí, eu não sei qual que é o outro, não lembro se é um board, alguma coisa assim. Enfim, todos eles vão ter que ser orquestrados dessa forma ali dentro dos eventos, tá? E e aí outro ponto que eu coloquei aqui também que eu acho que é importante e já dá para aproveitar e fazer aqui também dentro desse mesmo é aí pode criar o trbike qualquer coisa, que é para adaptar o microfront para refletir cada status aqui também do desse workflow, né? Então, por exemplo, lá na nossa tela do microfrontend, quando a gente chama, ele tem um loading lá que era para ser o cont generation, mas ele ainda não tá vinculado a esse tipo de step ali, sabe?  
   
 

### 00:10:35

   
**Guilherme Malinski:** Então é só para garantir que os o microfrontend também esteja alinhado com os nossos workflows aqui,  
**Maicon Barbosa Fiuza:** Perfeito,  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** Ô, é, mas aí acho que isso deveria entrar nesse spike agora,  
**Maicon Barbosa Fiuza:** man.  
**Henrique Luiz Sousa:** não?  
**Guilherme Malinski:** É, pode ser  
**Henrique Luiz Sousa:** Porque a gente eh a gente precisa ajustar contracts para tá para reagir  
**Guilherme Malinski:** sim.  
**Henrique Luiz Sousa:** aos eventos, né, que que vem. E aí o microfrontend precisa est preparado para reagir também. Acho que a gente pode olhar  
**Guilherme Malinski:** Não,  
**Henrique Luiz Sousa:** junto.  
**Guilherme Malinski:** perfeito. Não precisa criar outra. Então, não, acho que só eu não sei como que tá detalhado a outra spike, eu tô detalhando aqui só no nível do épico,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** tá? Pra gente fechar o épico. Aí depois qualquer coisa o pessoal se divide se precisar criar mais um,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** enfim.  
**Maicon Barbosa Fiuza:** Tranquilo.  
**Guilherme Malinski:** Mas por mim pode ser  
**Henrique Luiz Sousa:** Uhum. Tá. É.  
   
 

### 00:11:19

   
**Henrique Luiz Sousa:** Aí a ideia desse spike é o micon que tá puxando, né? Aí já vale até a gente setar aqui,  
**Guilherme Malinski:** tranquilo.  
**Henrique Luiz Sousa:** mas é eh mapear a as mudanças ali. O resultado final é: eu preciso mudar tudo isso para que nada quebre e que contra esse componente continue funcionando, né?  
**Guilherme Malinski:** Boa. É, isso aí é um ponto bem importante. Eu coloquei aqui também que vai ter meio que três versões aqui, né? Então vai ter auto usando o esquema de acionar os end points, que é a versão antiga de alta. Tenho que consignar uso, eu não sei se é end point da forma que é, não faço ideia,  
**Maicon Barbosa Fiuza:** Mas é separado, põe aí tá tranquilo, consegu  
**Guilherme Malinski:** tá? E aí vai ter a nova arquitetura de auto que ela vai ser segmentada pelos eventos, tá? Então a gente só vai fazer alteração paraa nova arquitetura e as os novos perfis. Até o Nat perguntou no Slack, os outros perfis que vão passar contamente, que é Topap, garantidor, vai ser tudo pela nova arquitetura, pela pelo sistema de evento, não vai entrar nada lá por end point mais, sabe?  
   
 

### 00:12:24

   
**Guilherme Malinski:** Então o que a gente criou fica do jeito que tá,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** sem evolução, a gente só começa a evoluir a partir do que a gente já tá fazendo agora, tá?  
**Henrique Luiz Sousa:** Boa. Ô, ô, Gu, a esteira velha vai evoluir para esses outros perfis?  
**Guilherme Malinski:** Não,  
**Henrique Luiz Sousa:** Não, ela vai ficar,  
**Guilherme Malinski:** não, não.  
**Henrique Luiz Sousa:** ela vai encerrar no ouro.  
**Maicon Barbosa Fiuza:** Угу.  
**Guilherme Malinski:** Eh, não faz sentido, né? Porque vai ficar uma bagunça daí,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** né? Não vai funcionar.  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** Então não tá isso.  
**Henrique Luiz Sousa:** Simplifica então. Beleza.  
**Guilherme Malinski:** Fechou. É isso aí.  
**Henrique Luiz Sousa:** Deixado.  
**Guilherme Malinski:** Qualquer coisa mais você chama, não deu tempo de puxar o refinamento que vocês são muito rápidos, vocês já saem puxando as coisas, até porque a gente tá meio corrido também. Mas aí depois a gente começa a definir os citos certinho, tá? Eu vou desmarcar de segunda que eu marquei para refinar esse aqui, porque enfim, acho que já tá bem por dentro aqui da reunião que a gente puxou.  
**Henrique Luiz Sousa:** Beleza. Valeu, gente.  
   
 

### A transcrição foi encerrada após 00:13:51

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr