# ð Observações  

 jun. 24, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MjRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?usp=drive_web&tab=t.ende47sai7t7) 

  
  

### Resumo

Revisão de integrações técnicas e ajustes operacionais priorizando o fluxo da versão 3 e soluções internas.  
  
**Correções e fluxos técnicos**  
Bug em estados de contrato foi corrigido e a assinatura automática no SGM está operacional. Ajustes no fluxo de garantidor na versão 3 foram implementados.  
  
**Integrações e bloqueios externos**  
O bloqueio do Banquinho será contornado via solução interna de download de documentos. O projeto de orquestração foi adiado para o trimestre 3.  
  
**Otimização de tarefas**  
A equipe redistribuiu cards da versão 3 para permitir trabalho paralelo em integrações externas. A personalização de links de assinatura foi validada.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Criar Web Secret: Criar um novo Web Secret para corrigir o erro 401 do webhook no Clicks V3.
  - \[Maicon Barbosa Fiuza\] Subir ajuste: Implementar a correção do fluxo de falha na assinatura automática e realizar o deploy.
  - \[Maicon Barbosa Fiuza\] Revisar código: Efetuar a revisão do código referente à tarefa 169.
  - \[Renata Dias Batista\] Trabalhar Clicks V3: Executar as tarefas pendentes do Clicks V3 para viabilizar a entrega da funcionalidade de assinatura em tela.
  - \[Guilherme Malinski\] Agendar reunião: Organizar uma reunião com Ivan, Gabriel e Natan para alinhar as etapas de suporte do Iners para o Banquinho.

  
  

### Detalhes

  - **Correção de bug em status de contrato**: Renato Filippelli e Renata Dias Batista discutiram um bug onde contratos em estado terminal não estavam sendo selecionados corretamente por estarem marcados como expirados. Renata Dias Batista corrigiu o problema adicionando novos estados à configuração e informou que a correção já foi submetida ([00:06:15](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.d2jt8moa549l)).
  - **Erros no Webhook do Clix V3**: Natan Rodrigues De Oliveira relatou a existência de um erro 401 no Webhook do Clix V3. Para resolver essa falha, Natan Rodrigues De Oliveira planeja criar um novo Web Secret para verificar se o problema é sanado ([00:07:39](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.boudjuvpmhg6)).
  - **Ajustes no fluxo de assinatura com garantidor**: Natan Rodrigues De Oliveira realizou ajustes no fluxo da versão V3 para permitir a inclusão de um garantidor, superando a limitação anterior que aceitava apenas o proponente. Após resolver um problema de comunicação com a Clix, a equipe aguarda testes com Neri, tanto na V1 quanto na V3, para finalizar a implementação ([00:08:43](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.u16y4crjr1v0)).
  - **Implementação de assinatura automática**: Maicon Barbosa Fiuza confirmou que a implementação da assinatura automática (tarefa 173) no SGM está operacional. Maicon Barbosa Fiuza identificou uma necessidade de ajuste no fluxo de falha para casos em que o assinante não esteja configurado, e planeja submeter a correção para revisão após a implementação ([00:09:52](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.7xbr02snw7v)). Paralelamente, Maicon Barbosa Fiuza está trabalhando na codificação da tarefa 169 ([00:10:49](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.ttpq9stvawjq)).
  - **Personalização de links de assinatura**: Guilherme Malinski questionou a capacidade de personalização dos links de assinatura para o fluxo externo. Renata Dias Batista esclareceu que a falta de configuração causava a aparência atípica e, após os ajustes, o link atende ao padrão esperado, sendo considerado adequado por Guilherme Malinski, dado que o fluxo não é parte da arquitetura frontend interna ([00:10:49](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.ttpq9stvawjq)).
  - **Bloqueio na integração do Banquinho e IQ Externo**: Guilherme Malinski informou que a equipe do Banquinho não conseguirá priorizar o desenvolvimento necessário para a consulta de documentos e exibição de PDFs, o que representa um impedimento crítico para o fluxo de IQ Externo. Para contornar esse bloqueio, a equipe optou por desenvolver uma solução interna ("Iners") para realizar o download e disponibilizar a visualização dos documentos até o rollout agendado para o dia 6 ([00:12:36](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.8rrcu5vpkeg7)) ([00:15:57](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.5t6iou2hvab3)). Henrique Luiz Sousa confirmou que a funcionalidade de download de documentos via BSP já existe, tornando a proposta técnica viável ([00:14:58](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.n7ne71a5mhc1)).
  - **Repriorização de tarefas e cronograma**: Devido à urgência em implementar a solução para o Banquinho, Guilherme Malinski decidiu adiar o projeto de "Iners em Orquestração" para o terceiro trimestre (Q3) ([00:16:47](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.rmwc3tmcvtob)).
  - **Funcionalidade de cancelamento de contrato**: Guilherme Malinski esclareceu que o botão de cancelamento de contrato pertence à visualização da LAP e não ao backoffice propriamente dito. Guilherme Malinski garantiu que essa funcionalidade não impactará a entrega prioritária, pois o sistema atual não permite que analistas alterem condições ou operações após a geração do contrato ([00:18:50](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.74vdwaokjkpb)).
  - **Redistribuição de tarefas para Clix V3**: Natan Rodrigues De Oliveira identificou que a experiência de assinatura na tela depende da finalização da V3. Para otimizar o fluxo de trabalho, Renata Dias Batista assumirá os cards restantes do Clix V3, permitindo que a equipe trabalhe em paralelo na assinatura na tela e nas pendências de integração externa ([00:22:01](https://docs.google.com/document/d/1pAbOiJbK38AvxemFUR2A4dg3ENi18y53LcJZFYj0IZw/edit?ouid=108913238464406425154#heading=h.i8pnryl0xxbv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1s6LZ4oAa-6dIrvC10X5DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 24, 2026

## \[Contracts\] Daily - Transcrição

### 00:01:42

  

**Renato Filippelli:** Ora Ah.

**Natan Rodrigues De Oliveira:** Alô. E aí, Renato?

**Renato Filippelli:** Beleza.

**Natan Rodrigues De Oliveira:** Beleza. E aí, M?

**Maicon Barbosa Fiuza:** E aí?

**Natan Rodrigues De Oliveira:** aqui,

**Maicon Barbosa Fiuza:** Hou

**Natan Rodrigues De Oliveira:** mano. Hoje tá gelado. Gelado.

**Renato Filippelli:** Ho.

**Maicon Barbosa Fiuza:** Choveu muito ontem aqui, pelo

**Natan Rodrigues De Oliveira:** É aqui à noite também.

**Maicon Barbosa Fiuza:** Så

**Guilherme Malinski:** E aí, galera? Bom

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** dia.

**Maicon Barbosa Fiuza:** G? Bom dia.

**Natan Rodrigues De Oliveira:** Bom

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** Só mudou o som de quando entra a gente no no MIT,

**Natan Rodrigues De Oliveira:** dia,

**Maicon Barbosa Fiuza:** cara.

**Guilherme Malinski:** O meu tá a mesma coisa, mano. Tem maior galera que falou que mudou. O meu não mudou ainda não,

**Natan Rodrigues De Oliveira:** pô.

**Guilherme Malinski:** mano. Não caí no teste AB

  
  

### 00:06:15

  

**Maicon Barbosa Fiuza:** Uma coisa bem fininha assim,

**Natan Rodrigues De Oliveira:** Aqui também.

**Guilherme Malinski:** ainda,

**Maicon Barbosa Fiuza:** bem aguda.

**Natan Rodrigues De Oliveira:** Aqui tá a mesma coisa

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** também.

**Guilherme Malinski:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia.

**Natan Rodrigues De Oliveira:** Ô, acho que é só nós, né? Henrique não vai participar. E aí, se a Érica chegar, ela acompanha aí. Eu vou compartilhar aqui já, tá?

**Maicon Barbosa Fiuza:** Beleza, mano.

**Natan Rodrigues De Oliveira:** Vamos lá. Eh, pequenas evoluções. Ô Renata, tem um bug aqui contigo?

**Renata Dias Batista:** É isso aí. Eu já subi ele. Eh, ontem o Gabriel surgiu lá com uma dúvida e aí quando a gente foi conferir o o status lá do do contrato, ele tava em estado terminal, só que tava em inspirado e aí ele não tava selecionado junto, então eu coloquei lá mais alguns outros estados para poder adicionar, mas já subi também onde tá doido.

**Natan Rodrigues De Oliveira:** Tá, vou arrastar aqui para do então. Eh, esse aqui, processamento de assinatura do contrário do envelope.

  
  

### 00:07:39

  

**Natan Rodrigues De Oliveira:** Eh, esse aqui já tá codificado, mas ele é segundo plano, tá? porque ele não afeta a produção. Mas de fato eu tenho que eu tenho que lidar com isso aqui. Eh, eu tô pegando outras coisas que são mais prioritárias, tá? Esse cara continue tudo. Eh,

**Renato Filippelli:** Sì.

**Natan Rodrigues De Oliveira:** a questão do Clicks V3, eh, a gente só tá com erro no 401 ali, 401 do Web Hook. Eu vou ver de criar um outro web secret para ver se isso se resolve, tá? Aparentemente deve ser isso. Se não for isso, aí eu levanto a mão para pedir ajuda. Eh, indo aqui paraas telas. Renata quer comentar?

**Renata Dias Batista:** Esses eu subi tudo que já tava ali, eh, não é dos perigindo, sofrendo ali com os robozinhos para poder eh corrigir as coisas lá dos códigos. Eh, e aí ele tá fazendo download, tá fazendo upload ainda lá em stage, tá bem demoradinho. E aí, então, já posso começar a testar esse aí com o bem stage direto.

  
  

### 00:08:43

  

**Renata Dias Batista:** E aí eu preciso só de uma ajudinha mesmo para ver como é que testa. Eu peguei ali a URL, mas eh só para conferir mesmo o passo a passo ali para poder testar.

**Natan Rodrigues De Oliveira:** Fechou. Beleza. Eh, outros segmentos. Esse aqui eu também subi hoje de manhã, que é a questão do dos que que o que que era isso? Ah, tá. Ah, com o garantidor a gente vai ter mais de um participante ali na assinatura. E aí o nosso fluxo V3 tava muito específico para uma pessoa só, que era pro proposer, né? Aí eu tive que fazer uns ajustes ali para adicionar o garantidor. Eu tava recebendo, eu como garantidor dos testes de ontem, eu já tava recebendo SMS, mas a gente tava com probleminha, a gente tava com probleminha ali de comunicação com a Clix. Eu já resolvi isso também. Eu tô esperando o Neri pra gente fazer testes agora, tanto na V1 quanto na V3 para liberar esse cara, tá? Eh, esse cara já foi para para mim e aí eu vou acompanhar por esse card aqui, Dani, não, não, pera aí, que aconteceu?

  
  

### 00:09:52

  

**Guilherme Malinski:** Você passou dos testes também

**Natan Rodrigues De Oliveira:** Ah, pode crer.

**Guilherme Malinski:** para

**Natan Rodrigues De Oliveira:** Como eh eh todos os filhos foram para Dani, né? Ó, então eu vou acompanhar os testes por esse cara aqui, tá?

**Guilherme Malinski:** tá bom.

**Natan Rodrigues De Oliveira:** Visualização e cancelamento de contratos.

**Guilherme Malinski:** Tá bloqueado ainda.

**Natan Rodrigues De Oliveira:** Ah, pera aí, perdão. P office, né?

**Maicon Barbosa Fiuza:** É boa.

**Natan Rodrigues De Oliveira:** My bad. Assinatura automática. Manda aí,

**Maicon Barbosa Fiuza:** Boa. O 173,

**Natan Rodrigues De Oliveira:** Mar.

**Maicon Barbosa Fiuza:** que é a implementação ali no SGM, ela já comecei a testar ontem. A parte do da assinatura automática já está funcionando. A único ajuste que eu peguei ali é no fluxo de falha, que é quando você tenta assinar ali com assinatura automática em algum signer que não esteja configurado, né? Aí eu ajustei este erro agora ali e vou subir. Aí a ideia é liberar esse cara para dar para review ali após esse ajuste.

  
  

### 00:10:49

  

**Maicon Barbosa Fiuza:** Aí em paralelo eu deixei ali o cloud codando a 169. Acho que ele terminou aqui, já vou revisar e tô começando a testar ali a parte do cont ali.

**Natan Rodrigues De Oliveira:** Fechou. Beleza, gente. É isso de bord. Querem comentar alguma

**Guilherme Malinski:** Boa. Eh,

**Natan Rodrigues De Oliveira:** coisa?

**Guilherme Malinski:** eu tenho dois pontos aqui. Um é ô Renato, o o Bájio, não sei se é esse o nome do rapaz lá, ele chegou a confirmar com você lá sobre aquele link se ele vem, se ele dá para personalizar também algumas coisas ou não.

**Renata Dias Batista:** H, a gente tava sem a configuração mesmo, então por isso que tava aparecendo estranho. Eh, e aí depois eu até não não comentei com o Natã, foi bem a tardinha que eu coloquei. Para mim, o link apareceu melhorzinho, eh, mas tem muita coisa ali que não vai dar mesmo para para configurar. Mas é o botão, aquelas coisas que a gente já tinha comentado antes, mas resolveu sim.

**Guilherme Malinski:** Tá. E aí ficou um pouco mais ali no padrão que a gente tinha desenhado, né?

  
  

### 00:11:50

  

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Ja.

**Guilherme Malinski:** Tá. Não, beleza. E aí, tranquilo, tá? Eu comentei ali na trader para todo mundo e não tem problema, tá? Porque como é um link paraa assinatura fora do nosso fluxo frontend de assinatura, que é o que a gente tá fazendo aqui dentro de casa, não tem problema, tá? E é e aí é autoecoter antigo, vai ser só eles por enquanto que vão estar passando nesse fluxo lá, né? E aí pra nova arquitetura, se for precisar mandar um link no WhatsApp, aí a gente vê lá se tem muita necessidade de tentar mexir em alguma outra coisa, mas no geral não afeta, tá?

**Renata Dias Batista:** Tá,

**Guilherme Malinski:** Aí,

**Renata Dias Batista:** eu vou deixar lá que aí vocês dão uma olhadinha,

**Guilherme Malinski:** tá bom,

**Renata Dias Batista:** consegu ver como ficou?

**Guilherme Malinski:** perfeito.

**Renata Dias Batista:** Yeah.

**Guilherme Malinski:** Beleza, muito obrigado. Eh, aí o outro, ô Natã, eu falei com o Ivan aqui daquele assunto que a gente tava conversando com ele ontem sobre o ajuste que teria lá no banquinho para IQ

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** externa.

  
  

### 00:12:36

  

**Guilherme Malinski:** Eles falaram que não vão conseguir priorizar, mano. E aí fodeu, né? Porque se não tem lá do se não tem desenvolvido o fluxo para eles pegarem o doc ID, consultarem documents, pegar esse PDF e anexar lá na plataforma do banquinho, todo esse fluxo de Q externo que a gente desenvolveu para do lado de contracts e LAP, a gente não vai se beneficiar de nada, né? E aí vai ser um p\*\*\* de um blocker ali pra entrega. E aí o o Ivan comentou aqui que eles conseguiriam apoiar a gente no iners. Você acha que tem como a gente fazer esse nerce lá até a data do dia 6 ali para finalizar isso? Pelo que eu vi são três tarefas, tá? Uma é pegar o doc ID da Lapenciada lá em eh tem o nome do parâmetro lá do IQ, né? Eu não lembro o parâmetro que tá na LAP, mas tem que pegar o doc ID referenciado naquele parâmetro na LAP, consultar documents com esse docid que a gente pegou. e fazer o e disponibilizar essa imagem, o download dessa imagem lá no na plataforma do banquinho para analista conseguir visualizar o PDF, pegar o código de barras e pagar.

  
  

### 00:13:52

  

**Guilherme Malinski:** O outro ajuste é

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** eh, deixa eu lembrar, eu acho que é o de débitos. Daí lá não lembro agora, não lembro do outro, mas são três tarefas. Eu acho que essas tem duas aí que eu comentei. Uma é pegar na lap do ID, consultar documents com esse Doced. A outra é fazer a o disponibilizar ali esse download vindo de documents lá na plataforma do banquinho. E aí a outro, o Gabriel lembra lá, eu não sei qual que é,

**Natan Rodrigues De Oliveira:** Cara, podemos tentar,

**Guilherme Malinski:** esqueci.

**Natan Rodrigues De Oliveira:** podemos tentar. Eu acho que o mais desafiador vai ser a questão do download ali, mas aí eu posso pedir ajuda pro pessoal de documents ali, né? Provavelmente a gente já deve ter um monte de exemplo,

**Guilherme Malinski:** Já tem a a gente uma vez que consulta em documents,

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** a gente consegue disponibilizar a visualização desse documento, tá? E aí, uma vez que ele vai ser visualizado, vai baixar ali na para para poder visualizar. Se eu não me engano, é assim o comportamento ali que o Keira tinha comentado, tá?

  
  

### 00:14:58

  

**Guilherme Malinski:** Mas aí a gente pode ver lá. Você tá tá quer

**Henrique Luiz Sousa:** É, ia comentar,

**Guilherme Malinski:** falar?

**Henrique Luiz Sousa:** é, é isso mesmo. A gente tem, uma vez que a gente tem o doc, o, a referência do documento, a gente consegue pôr um parâmetro na URL, acho que é é Doc type, alguma coisa assim, eu posso, eu recupero aqui depois e e compartilho, mas você coloca um eh PDF lá e ele já gera o download para já

**Natan Rodrigues De Oliveira:** Угуm.

**Henrique Luiz Sousa:** retorna o documento no formato PDF para você baixar.

**Guilherme Malinski:** Boa. Então, o desenvolvimento maior que teria é lá na, eu não sei, eu não sei se é MDO de servicing que eles chamam esse,

**Natan Rodrigues De Oliveira:** Não é na plataforma

**Guilherme Malinski:** esse Ah,

**Natan Rodrigues De Oliveira:** BSP.

**Guilherme Malinski:** boa. É, esse é o MDO dos analistas, né? É isso,

**Henrique Luiz Sousa:** Inclusive lá em BSP já tem uma chamada dessas para documents,

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** porque eh quando o parte de consignado precisa mandar para pro data prév, eles já fazem esse download. A gente desenvolveu essa funcionalidade para atender BSPado.

  
  

### 00:15:57

  

**Natan Rodrigues De Oliveira:** Ah,

**Guilherme Malinski:** Tá aí,

**Natan Rodrigues De Oliveira:** legal.

**Guilherme Malinski:** cara. Eh, eh,

**Henrique Luiz Sousa:** Ja.

**Guilherme Malinski:** essa essa seria o o Inercer ali, tá? O Ivan falou que dá para apoiar em em refinamento técnico ali, chamar o Gabriel para apoiar no refinamento, a gente mapear junto as tarefas, apoiar na revisão dos PRs ali. E aí falei para ele que o prazo está bem apertado, então a gente ia precisar de muito apoio do lado deles lá. Ele o Ivan falou que daria, tá? Eles só não conseguem direcionar alguém para pocar exclusivamente por conta das outras tarefas que eles estão tocando lá, tá?

**Natan Rodrigues De Oliveira:** Tá. Dia 6 é o rollout.

**Guilherme Malinski:** É o rollout. Exato. O ideal era entregar um pouquinho antes se desse.

**Natan Rodrigues De Oliveira:** Aham.

**Guilherme Malinski:** Sei que tá muito corrido, mas a gente pegou de última hora esse problema lá que banquinho não tá pronto porque externo ainda, tá?

**Natan Rodrigues De Oliveira:** Não.

**Guilherme Malinski:** E aí é legal. E aí, tipo, nesse fluxo é é legal a gente ver se para vai faltar algum.

  
  

### 00:16:47

  

**Guilherme Malinski:** Cara, eu tô achando, por isso que eu tava achando estranho, tava tudo muito certo. Daí depois eu chamei o IV e vi que não. A gente testa também o IK Eterno lá, vê o débito como que vai ficar, se vai ter alguma outra dependência pra gente já poder avisar a galera aqui, tá? Mas aí eu vou avisar o Ivan,

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** eu vou falar para ele aqui que a gente vai querer seguir com o Inerce. Eu marco uma agenda aqui só pra gente falar com o Gabriel ali para já começar a mapear alguma tarefa e aí a gente vincula no contou procedimentos ali, tá?

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Ô Gui, aí nesse caso,

**Guilherme Malinski:** Pode falar.

**Henrique Luiz Sousa:** o innerce que a gente ia fazer lá em Orquestration, ele fica para depois ele

**Guilherme Malinski:** É, ele vai, é que conforme a sua sugestão,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** eu deixei ele para Q3, eu empurrei ele mais uma semaninha paraa frente, tá? A gente a gente ia começar as discussões, né? tipo desse do iners lá para para começar a mapear essas coisas para começar ele na primeira semana ali, mas dado que vai ter esse essa correria aqui até o dia 6 ali dessa desse ner lá no banquinho, a gente deixa ele um pouquinho para pra frente.

  
  

### 00:17:54

  

**Henrique Luiz Sousa:** Uhum. Tá. Tá bom.

**Guilherme Malinski:** Aí Renato, você viu algum impedimento também? Isso alguma coisa da gente atrasar um pouquinho ner em orquestração lá? E uma vez que a Renata também termina talvez aqui o de assinatura, que tá, acho que tem mais uma tarefa ali só da assinatura em tela que ela tá tocando. É isso, né, Renato? Tem mais alguma coisa?

**Renata Dias Batista:** Essa já é a de teste, então já é a revisão total já.

**Guilherme Malinski:** É, ela já tá perfeito. Ela já tá com essa de revisão. E aí ela já,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** talvez ela pode apoiar no Inercer ali de na nas conversas de Inercer lá no em orquestração para poder migrar o contract enquanto o Maicha termina a dele ali de assinatura. automático. Aí acho que não bloqueia também. O único que vai bloquear, na verdade, que vai dá para trocar, dá para eu demorar um pouquinho mais para começar o backoffice de cont. Vi que você mandou algumas coisas ali, Renato. Eu vou responder daqui a pouco.

  
  

### 00:18:50

  

**Guilherme Malinski:** Sobre o botão de cancelar de contrato, você tinha perguntado, mas se eu não me engano aquela visão de conts do backoffice, ela era no visualizador de lap. Ela não era nem no backoffice em si ali, pelo que eu tava vendo com o Ronaldo, tá? Eu só vou garantir que eu tô certo para entender o calor ali, mas não teria impacto para essa primeira entrega de alta de qualquer forma. Então, não tem tanta correria para entregar ele logo agora, sabe? Então, tá tá tranquilo ali, sabe? Não vai ter ninguém para gerar, não vai ter ninguém para cancelar e gerar um novo, porque não vai ter o analista atuando ali, porque ele não consegue trocar nenhum tipo de operação ainda dentro do backofe. Não dá para trocar condição, não dá para trocar nada. Uma vez que gerou um contrato é aquele, ou assina ou não assino. Beleza? Tá. Eu vou falar com o Ivan, só para alinhar. Vou falar com o Ivan. Aí marca uma reunião com ele, o Gabriel e o Natã. Aí coloca o Renato, vocês aqui de opcionais também para caso vocês queiram participar.

**Henrique Luiz Sousa:** No.

  
  

### 00:19:44

  

**Guilherme Malinski:** senão pode focar nas tarefas de vocês ali. Eh, aí o outro vai ser o do inercer lá em orquestração, que daí eu vou vendo lá com os próximos passos pra gente começar essas conversas, tá? Aí eu vou depois que a Renata terminar o dela, eu já começo a marcar. Fala aí, ô Renato.

**Renato Filippelli:** Esse de que externo, interno é por conta de top.

**Guilherme Malinski:** É, o externo, ele é por conta de first low, na verdade. Só que o que que tá acontecendo? O fluxo antigo da esteira autoe equity antiga tá passando, vai passar logo menos o IK externo por contract e a gente tem que est pronto por esse fluxo. Eu sei que a nova arquitetura ainda não chegou lá, que é Q3 essa entrega, mas por conta da correria de CCB Manha, a antiga esteira vai precisar. Eles vão coletar o boleto anexado lá no MDO por um analista de forma manual, vão salvar o Doc ID na LAP e esse Doc ID vai ficar lá. E aí essa comunicação com o banquinho de passar esse doque edit para lá e ter uma uma visualização no portal deles não existe. E aí ficaria um fluxo totalmente sem terminar ali, super esquisito e ruim, sabe?

  
  

### 00:20:58

  

**Guilherme Malinski:** Então, não ia dar

**Henrique Luiz Sousa:** Tá. Ô Gui,

**Guilherme Malinski:** certo.

**Henrique Luiz Sousa:** mas aí eles, essa virada deles é é para que três ainda que eles estão com a expectativa de entrega do

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** IQ

**Guilherme Malinski:** é também,

**Henrique Luiz Sousa:** externo?

**Guilherme Malinski:** porque do lado deles no geral, é eles, o, o André falou para mim que tem mais umas tarefas lá para eles puxarem. Ele já tá testando o garantidor com o Natã, que é isso que o Natan comentou. Acho que você não tava na Delana antes, na verdade, mas o Anatá já tá testando com o André a migração de outros perfis aqui por contras. Eles estão no garantidor e o próximo é débitos e que já tá a o prazo final para todo mundo se adaptarse receber mãe era até final desse mês mesmo, sabe? Final até julho. E aí eu só vou confirmar com eles se vai cair alguma coisa do lado deles, mas eu imagino que eles estão na mesma correria que a gente, tá? Pelo que eu eu falei com o André ontem, já tinha perguntado para ele, ele falou que ia focar lá, mas eu só vou confirmar se eles têm uma data diferente da nossa lá por conta do escopo, mas se eu não me engano é isso mesmo, tá?

  
  

### 00:22:01

  

**Henrique Luiz Sousa:** Beleza.

**Natan Rodrigues De Oliveira:** Ô Renata,

**Henrique Luiz Sousa:** Да.

**Natan Rodrigues De Oliveira:** eh, você falou que só tem um um card para testes ali, né? O a nossa experiência de assinatura em tela, ela é exclusivamente depende da V3 ou ela consegue passar pela V1?

**Renata Dias Batista:** Pelo que eu vi, foi só pela V3, tem que conferir ali.

**Natan Rodrigues De Oliveira:** Só pela V3?

**Renata Dias Batista:** É,

**Natan Rodrigues De Oliveira:** Beleza?

**Renata Dias Batista:** mas por causa do do provider que que a gente pega lá.

**Natan Rodrigues De Oliveira:** Então, perfeito. Então,

**Renata Dias Batista:** Ча.

**Natan Rodrigues De Oliveira:** a gente tem uma dependência que é finalizar V3 para ir entregar a assinatura em tela, né? A gente tem que entregar esses dois. O V3, eh, eu t eu tô fazendo alguns testes aqui, né? tá dando super certo. Só tem um ponto ali do Web Secret, que é o aquele card 401 que eu mostrei aqui. Aí, se você puder então assumir, por favor, eh, esses últimos cards referente a Clix V3, porque aí a gente consegue a gente consegue dar essa eh paralelizada, né? Então, se a gente tem a V3 funcionando para todos os perfis, a gente já consegue entregar a assinatura em tela. E aí eu posso ver a questão do banquinho ali também em paralelo, entendeu? Se você puder assumir, por favor, então a questão da V3,

**Renata Dias Batista:** Sim. Beleza.

**Natan Rodrigues De Oliveira:** fechou?

**Henrique Luiz Sousa:** Aí a minha sugestão é fecha a parte de teste do front que você tá fazendo e e adiciona o outro em seguida.

**Renata Dias Batista:** Beleza.

**Henrique Luiz Sousa:** Beleza?

**Guilherme Malinski:** Boa. Fechou, galera. Acho que é isso tudo só.

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** Valeu, viu, Nat? Eu vou marcar a agenda que a gente fala mais tarde.

**Natan Rodrigues De Oliveira:** Tá beleza.

**Henrique Luiz Sousa:** Valeu,

**Renato Filippelli:** Valeu,

**Natan Rodrigues De Oliveira:** Valeu.

**Renato Filippelli:** Ups.

**Renata Dias Batista:** Valeu,

**Maicon Barbosa Fiuza:** Alô,

**Renata Dias Batista:** gente.

**Maicon Barbosa Fiuza:** gente.

**Renata Dias Batista:** Que mais?

  
  

### A transcrição foi encerrada após 00:24:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr