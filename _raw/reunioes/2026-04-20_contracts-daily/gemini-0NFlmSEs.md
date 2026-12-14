# ð Observações  

 abr. 20, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1gQ_J6YyePFGJPwM_3psilOvqugD5IxuiM1yM_c1y6z4/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?usp=drive_web&tab=t.rnuhxfanhkfe) 

  
  

### Resumo

O encontro abordou desafios técnicos na seção de pagamento ISPB e testes de PR em Staging, juntamente com a necessidade de mapear ajustes no fluxo de envio de Score, culminando na decisão de separar os arquivos de fluxos de envelopes para facilitar a revisão.  
  
**Campo ISPB e Teste Staging**  
Foi discutida a necessidade do campo ISPB, um código obrigatório para bancos sem número, mas seu impacto imediato é baixo. Houve dificuldade no teste de PR em Staging para corrigir o problema de sumiço de dados SMS ao atualizar a página.  
  
**Ajustes no Envio de Score**  
A tarefa de envio de Score acumulou vários ajustes, como informações persistentes do Pix e a correção da cor do veículo no template. O *spike* foi aberto para analisar APIs e separar *frontends* para simplificar o trabalho.  
  
**Fluxos de Envelopes e Migração**  
A equipe decidiu manter os arquivos de fluxos de envelopes separados e juntos no V3 para facilitar a revisão e organização do código. A migração está aguardando *code review* e *deployment* para permitir a construção de novos *widgets* e a assinatura em tela.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Mapear Tarefa: Criar nova tarefa para registrar dificuldade em testar o PR de correção do F5.
  - \[Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza\] Agendar Sessão: Realizar uma sessão pós-reunião para Natan mostrar a Maicon o procedimento correto de teste do frontend.
  - \[Maicon Barbosa Fiuza\] Documentar Ajustes: Escrever um registro completo sobre os pequenos ajustes realizados no envio do score/Pix e enviar a documentação para Dan.
  - \[Natan Rodrigues De Oliveira\] Revisar Spike: Chamar a equipe para uma reunião conjunta para criticar e acordar a solução do spike relacionado à questão das API.
  - \[Renata Dias Batista\] Testar Envelopes: Realizar testes no código mesclado do fluxo de envelopes e remover código redundante.
  - \[Mateus\] Revisão de Código: Realizar o code review do último PR de migração para que o deploy possa ser finalizado.
  - \[Maicon Barbosa Fiuza\] Notificar Dan: Entrar em contato com Dan sobre o ajuste de cancelamento de contrato para que ele possa testar a correção em staging.

  
  

### Detalhes

  - **Ajuste de Campo de Pagamento (ISPB)**: O Maicon Barbosa Fiuza levantou a questão de um ponto não mapeado na seção de pagamento, especificamente o campo ISPB, que é um código obrigatório para bancos que não possuem número ([00:00:00](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.izpwwnrpalyo)). Felipe mencionou a necessidade desse campo, mas o Natan Rodrigues De Oliveira observou que este problema provavelmente só impactará quando os bancos em questão começarem a entrar, minimizando o impacto imediato ([00:01:36](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.ulaohm4jey6n)). Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira discutiram a responsabilidade do ajuste, com Natan Rodrigues De Oliveira afirmando que, se o time de cartão estiver lidando com isso e a informação não estiver no "LAP" (Deposit Account), a responsabilidade não seria deles ([00:02:18](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.2zr4qivi3z2l)).
  - **Dificuldade no Teste de PR no Staging**: Maicon Barbosa Fiuza mencionou que abriu um Pull Request (PR) em Staging para resolver um problema onde os dados do fluxo de SMS sumiam ao atualizar a página (F5) ([00:03:18](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.6o771la5f49n)). Eles expressaram dificuldade em testar o front-end para este ajuste e Maicon Barbosa Fiuza se comprometeu a mapear uma \*task\* para que o trabalho ganhe visibilidade e possa ser medido. Natan Rodrigues De Oliveira se ofereceu para ajudar Maicon Barbosa Fiuza com um "pós-it" para mostrar como testar este cenário ([00:04:40](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.wljw9wzbxw96)).
  - **Ajustes no Envio de Score**: Maicon Barbosa Fiuza relatou que esta tarefa acumulou vários ajustes, incluindo informações persistentes do Pix (como a chave e o tipo) e a correção da cor do veículo que não estava sendo enviada no template. Ele planeja mapear e registrar todos esses ajustes adequadamente para manter a validação ([00:05:41](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.6m6s90fou3bj)).
  - **Spike e Separação de Frontends**: Natan Rodrigues De Oliveira comentou sobre um \*spike\* que abriu para analisar as API e separar os \*frontends\*, seguindo a sugestão do Aurélio de focar primeiro no back-end ([00:05:41](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.6m6s90fou3bj)). Eles planejam revisar o trabalho em conjunto após a conclusão e o abrandamento da poeira dos testes para acordar uma solução única ([00:06:51](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.9jga42s7mjgh)).
  - **Fluxos de Envelopes e Mudanças no Código**: Renata Dias Batista está trabalhando nos fluxos de envelopes, juntando as mudanças feitas por Manu com as delas, buscando organizar e implementar o que for mais adequado de ambos os códigos ([00:06:51](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.9jga42s7mjgh)). Eles decidiram manter os arquivos separados e juntos no V3 para facilitar a revisão, validando esta abordagem como a mais tranquila para visualização ([00:07:44](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.wxi0e6mww9cs)).
  - **Status da Migração**: Natan Rodrigues De Oliveira informou que a migração está aguardando o \*code review\*, com o último teste concluído e o status alterado para \*ready to deploy\* ([00:07:44](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.wxi0e6mww9cs)). A conclusão desta migração garantirá que todo o frontend esteja funcionando, removendo dependências excessivas de condicionais (\*IFs\*) e permitindo o início da construção da nova experiência nos \*widgets\*, incluindo a assinatura em tela liderada por Renata Dias Batista e os ajustes para a revisão de contrato ([00:08:44](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.furvcdcjty52)).
  - **Correção no Cancelamento de Contrato**: Maicon Barbosa Fiuza mencionou um problema no cancelamento de contrato onde um erro na CCK Science travava o \*endpoint\* e impedia a atualização na LAP. Eles planejam subir um ajuste e pedir ao Dan, que criou \*leads\* para teste, que valide a correção em \*stage\* ([00:08:44](https://docs.google.com/document/d/1hKarsfUv9vmWAqbtyWfLdZJ0x_N0nzl_Qpa0NFlmSEs/edit?ouid=108913238464406425154#heading=h.furvcdcjty52)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4lyn8huFsy6Om3lqxZYWDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 20 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã? Bom dia.  
**Natan Rodrigues De Oliveira:** Bom dia. Bom.  
**Maicon Barbosa Fiuza:** Tudo bom,  
**Natan Rodrigues De Oliveira:** Eita. Alô.  
**Maicon Barbosa Fiuza:** mano?  
**Natan Rodrigues De Oliveira:** Bom. Pô, que m\*\*\*\*. Não, eu tô eu tô te ouvindo também, só que não tá não tá pelo fone. Deixa eu ver aqui.  
**Maicon Barbosa Fiuza:** Ah.  
**Natan Rodrigues De Oliveira:** É que eu acho que tá conectado no meu celular.  
**Maicon Barbosa Fiuza:** V agora V é f\*\*\*, né? Tô falando para ouvir o negócio  
**Natan Rodrigues De Oliveira:** Michael agora pode escrever,  
**Maicon Barbosa Fiuza:** agora. Foi. Acho que foi que tu sua voz mudou.  
**Natan Rodrigues De Oliveira:** pode escrever. Ei,  
**Maicon Barbosa Fiuza:** Tô bem.  
**Natan Rodrigues De Oliveira:** tá bem?  
**Maicon Barbosa Fiuza:** Aí eu eu acho que surgiu uma um pontinho ali, mano, na parte de pagamento. Felipe veio me mandar mensagem agora de manhã.  
**Natan Rodrigues De Oliveira:** Não fala isso. Hã,  
   
 

### 00:01:36

   
**Maicon Barbosa Fiuza:** Eu acho que faltou a gente mapear um campo. Aham. Que é o ISPB.  
**Natan Rodrigues De Oliveira:** faltou.  
**Maicon Barbosa Fiuza:** Parece que é um código lá que se usa quando o banco não tem número. Parece que existe banco que não tem número, mas esse SPB é obrigatório. Aí o Felipe falou que vai precisar desse cara  
**Natan Rodrigues De Oliveira:** Ah, não. Ah, não. Tipo,  
**Maicon Barbosa Fiuza:** aí.  
**Natan Rodrigues De Oliveira:** menos mal, menos mal. Achei que, tipo, impactava agora, né?  
**Maicon Barbosa Fiuza:** Ah, não,  
**Natan Rodrigues De Oliveira:** Mas acho queis só quando eles começarem a entrar,  
**Maicon Barbosa Fiuza:** não. Uhum.  
**Natan Rodrigues De Oliveira:** né? Menos mal,  
**Maicon Barbosa Fiuza:** Isso.  
**Natan Rodrigues De Oliveira:** menos mal. Você vai fazer o o  
**Maicon Barbosa Fiuza:** Então,  
**Natan Rodrigues De Oliveira:** ajuste.  
**Maicon Barbosa Fiuza:** eu não sei se o pessoal teria que passar pra gente na lap, tá ligado?  
**Natan Rodrigues De Oliveira:** Ah, não tem na lap.  
   
 

### 00:02:18

   
**Maicon Barbosa Fiuza:** Eu acho que não tem,  
**Natan Rodrigues De Oliveira:** Ah, tá.  
**Maicon Barbosa Fiuza:** que é naquele depositos account lá,  
**Natan Rodrigues De Oliveira:** Ah, então com todo o  
**Maicon Barbosa Fiuza:** né? Eu não olhei também, né? Pera aí,  
**Natan Rodrigues De Oliveira:** respeito, essa bucha não é minha não.  
**Maicon Barbosa Fiuza:** deixa eu ver se tem.  
**Natan Rodrigues De Oliveira:** Se é o Se é o time de cartão que tá vendo isso, essa bucha não é minha não.  
**Maicon Barbosa Fiuza:** É verdade.  
**Natan Rodrigues De Oliveira:** E bom,  
**Renata Dias Batista:** E aí, gente? Bom dia. Tudo bem?  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** tudo joia.  
**Maicon Barbosa Fiuza:** Joha.  
**Natan Rodrigues De Oliveira:** Queria estar descansando hoje e emendando o feriado.  
**Maicon Barbosa Fiuza:** Tá hoje. Mas o bom que hoje é meio que uma sexta-feira, né? tem aquele sentimento  
**Natan Rodrigues De Oliveira:** É,  
**Maicon Barbosa Fiuza:** de  
**Natan Rodrigues De Oliveira:** você tem um ponto, é que, por exemplo, sexta-feira eu com certeza estaria mais feliz do que hoje.  
   
 

### 00:03:18

   
**Maicon Barbosa Fiuza:** justíssimo.  
**Natan Rodrigues De Oliveira:** Deixa eu abrir aqui o dat dog. Hoje não tem presencial, né? Ah, mas já é 35. Bora endereçar.  
**Maicon Barbosa Fiuza:** Aham. Bora. Não sei também se alguém emendou,  
**Renata Dias Batista:** É falar é presencial,  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** É verdade,  
**Renata Dias Batista:** mas também é préferiado. Tipo sexta  
**Natan Rodrigues De Oliveira:** é verdade, verdade. Não, então bora. Eh, vocês querem compartilhar a tela? Não sei se precisa.  
**Maicon Barbosa Fiuza:** aqui  
**Natan Rodrigues De Oliveira:** Manda aí, manda aí.  
**Maicon Barbosa Fiuza:** boa. Aqui vai ser depois, né? MF não, MFE tem um aqui, bicho. Eu não, péssimo hábito de esquecer de mapear as coisas, mas eu abri o PR lá em Stagem. Eu tô com uma dificuldade para testar esse cara. Assumo ali, não sei muito bem como rodar o front, que é aquele ponto lá que surgiu nos testes de quando tá dando F5, tava sumindo os dados ali de do fluxo de de SMS, né?  
   
 

### 00:04:40

   
**Maicon Barbosa Fiuza:** Porque a gente tem a tela lá que fala que tem que olhar neclix sign. Aí a gente fez uma versão nova ali na TAN, nas correrias ali na sexta para pro pessoal testar que já é com os textos para SMS e tem a versão normal, né, que é com os textos para e-mail. Aí quando tá dando F5 tava perdendo-se essa tela do as informações de SMS, né? Aí eu abri esse R ali na sexta mesmo, mas ainda não consegui testar. Mas eu vou mapear uma tesque para  
**Natan Rodrigues De Oliveira:** Boa. É, eu ia comentar,  
**Maicon Barbosa Fiuza:** ele.  
**Natan Rodrigues De Oliveira:** ô Michael, eh, seria bom a gente mapear porque aí a gente consegue medir e todo esse trabalho que a gente tá tendo aí, né, para não ficar sem visibilidade.  
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** E aí, se tu quiser, cara, a gente pode fazer um póstil para eu te mostrar como é que como é que testa.  
**Maicon Barbosa Fiuza:** Bora que bora, meu bom. Tá xira, né? Vamos lá. Esse daqui já foi. É o cr anis.  
   
 

### 00:05:41

   
**Maicon Barbosa Fiuza:** Esse do envio do score foi mais um que acabou entrando muita coisa nesse bolo aqui, né? Eu acho que foi um pequeno ajustes ali. Teve a questão, acho que da algumas informações do Pix, a gente só tava passando a chave e o tipo ali do Pix para front, né? Aí a gente ajustou para ter essas informações persistidas também. Aí eu acho que teve mais uma que o Nathan subiu que foi a cor do veículo, que no template lá não tava indo. Aí eu acho que teve mais umas dois pequenos ajustes pequenos assim que entraram nesse cara. Eu vou mapear aqui bonitinho para ficar registrado, mas uma porrada de coisa que subiu. Eu vou deixar ele e valido.  
**Natan Rodrigues De Oliveira:** Pode crer.  
**Maicon Barbosa Fiuza:** É só para mim escrever bonitinho aqui o que rolou. Aí eu mando para Don.  
**Natan Rodrigues De Oliveira:** Fechou do meu ali é uma spike que eu abri pra gente ver ali a questão das API, eh, e poder separar os frontends. O Aurélio comentou que primeiro a gente precisa ver a questão do back end, ajustar ali tudo que a gente precisa ajustar para depois ver a questão do front.  
   
 

### 00:06:51

   
**Natan Rodrigues De Oliveira:** Eh, esse isso que é o reflexo desse spike, tá? Aí, assim que eu terminar, que essa poeira também dos testes abaixar, eu chamo vocês pra gente rever juntos, tá? Para vocês criticarem ali o que precisa ser criticado e a gente acordar numa solução única aqui. Beleza?  
**Maicon Barbosa Fiuza:** Perfeito, mano. Ah\!  
**Natan Rodrigues De Oliveira:** Fechou?  
**Maicon Barbosa Fiuza:** Tem um carrinho  
**Renata Dias Batista:** É isso aí. Eu ainda tô no fluxos de envelopes. Eh,  
**Maicon Barbosa Fiuza:** aqui.  
**Renata Dias Batista:** o Manu tinha feito algumas mudanças lá, você até falou comigo e aí eu dei uma olhada. Eh, tô juntando os dois códigos. Então, tem algumas coisas que ele fez que ficou ficaram mais bem organizadas, algumas coisas que eu fiz que ficaram mais implementadas do que a dele. Aí eu tô juntando ali tudo e agora vou testar. Já juntei, né? Agora vou vou testar e aí sair apagando ali o que que é meu,  
**Maicon Barbosa Fiuza:** M.  
**Renata Dias Batista:** o que que é dele e deixar só o que a gente desmontou ali.  
   
 

### 00:07:44

   
**Renata Dias Batista:** É uma baguncinha boa, mas a Iá hoje salvou porque nossa, eu tentei fazer eh olhando assim, mas tava bem impossível. E eh a gente tinha conversado em colocar tudo no V3, só os arquivos, né? ele já colocou tudo separadinho. Foi um um bem difícil de olhar separadinho. Então a gente tomou uma uma decisão bem acertada aí de deixar tudo separado junto  
**Natan Rodrigues De Oliveira:** Ah, legal.  
**Maicon Barbosa Fiuza:** Aí,  
**Renata Dias Batista:** junto,  
**Maicon Barbosa Fiuza:** ó.  
**Renata Dias Batista:** porque na hora de olhar é bem mais tranquilo mesmo de de olhar.  
**Natan Rodrigues De Oliveira:** Não,  
**Renata Dias Batista:** Então validamos aí essa essa parte também.  
**Natan Rodrigues De Oliveira:** verdade.  
**Renata Dias Batista:** E então só isso por agora nessa tarefa. É isso.  
**Natan Rodrigues De Oliveira:** Só tudo isso, né?  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Beleza, fechou.  
**Maicon Barbosa Fiuza:** Esse cara vai vir depois, né?  
**Natan Rodrigues De Oliveira:** É,  
**Maicon Barbosa Fiuza:** Cara que tá to the Mas acho que até migrou já, né, bichão?  
**Natan Rodrigues De Oliveira:** então eu fiz os últimos testes, eu fiz os últimos testes. É só, na verdade tá esperando o code review.  
   
 

### 00:08:44

   
**Natan Rodrigues De Oliveira:** Eu coloquei red to deploy, não lembro por. se puder voltar aí, eu já mandei pro Mateus ali e e aí quando a gente terminar isso, acabou acabou toda a migração,  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** todo o frontend tá funcionando como existe, tirando as últimas modificações dos testes que a gente fez, porque também essas essas últimas modificações foi muito IF ali, né? Se é a R mostra tal coisa, se não mostra coisa de benefícios. Então, seria bom a gente deixar tudo certinho assim para não ficar dependendo de IFS, a gente ter um uma experiência melhor ali, né? mais genérica. Beleza? Então, fechando isso, a gente tem ois no widgets e aí em cima do widgets a gente começa a construir o a nova experiência que a gente quer aí tanto da assinatura em tela que a Renata tá liderando aí, quanto também esses novos ajustes que a gente vai ter para revisão do contrato,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** beleza?  
**Maicon Barbosa Fiuza:** Boa. Tido. Cancelamento de contrato. Deu um probleminha desse cara aqui que quando ele batia ali na na CCK Science, se rolasse algum erro, ele acabava travando ali o end point, né? Então a parte de atualização na LAP não rolava no cancelamento. Aí eu subi esse vou subir esse ajuste agora, né? Vou dar um toque no Dan, que foi que me indicou que tava dando ruim para ele testar em stage também. Ele criou uns leads lá pra gente conseguir testar esse cara. Aí eu acho que já resolve, finalmente. Vai paraa frente esse querido.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Maicon Barbosa Fiuza:** Gente, é  
**Natan Rodrigues De Oliveira:** É isso. Beleza,  
**Maicon Barbosa Fiuza:** istoado.  
**Natan Rodrigues De Oliveira:** gente. Qualquer coisa, estamos ali pelo canal e bom feriado aí para vocês.  
**Renata Dias Batista:** Valeu. Bom descanso para vocês também.  
**Natan Rodrigues De Oliveira:** Até quarto.  
**Renata Dias Batista:** Até mais.  
**Natan Rodrigues De Oliveira:** Ciao. Ciao.  
**Renata Dias Batista:** Yeah.  
**Maicon Barbosa Fiuza:** É.  
   
 

### A transcrição foi encerrada após 00:10:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr