# ð Observações  

 jun. 1, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MDFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?usp=drive_web&tab=t.volmuy2ic1r5) 

  
  

### Resumo

Revisão técnica de falhas de contrato e alinhamento de prioridades para entregas de junho e trimestrais.  
  
**Falhas e Integrações Técnicas**  
Análise de erro no carregamento da tela após validação de token e liberação de integração ClickSign.  
  
**Migração Document ID**  
Definição do Document ID para o produto mínimo viável de junho e fluxo de eventos.  
  
**Priorização de Projetos**  
Assinatura automática definida como prioridade máxima com adiamento do desenvolvimento do backoffice para o terceiro trimestre.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Renata Dias Batista\] Abrir Chamado: Abrir chamado para viabilizar a liberaçao do web hook.
  - \[Renata Dias Batista\] Avaliar Spike: Avaliar o plano da funcionalidade apos configurar os ambientes de execuçao na maquina local.
  - \[Renata Dias Batista\] Revisar Plano: Marcar call com Natan para revisar o plano da Spike.
  - \[Natan Rodrigues De Oliveira\] Revisar Implementaçao: Revisar a implementaçao do ajuste do fluxo aditivo e do topico de eventos.
  - \[Natan Rodrigues De Oliveira\] Alinhar Integraçao: Conversar com o time do banquinho para definir os detalhes da integraçao do document ID.
  - \[Guilherme Malinski\] Marcar Reunião: Agendar reuniao com o time de cartoes para alinhar o desenvolvimento do fluxo de pagamentos.
  - \[Guilherme Malinski\] Refinar Assinatura: Organizar reuniao de refinamento para a funcionalidade de assinatura automatica.

  
  

### Detalhes

  - **Bug na Validação de Contrato**: Natan Rodrigues De Oliveira e Renato Filippelli discutem um problema técnico no processo de assinatura de contrato, onde a tela não carrega após a validação do token (OTP) enviado por e-mail. Natan Rodrigues De Oliveira relata que tentou atualizar a página e utilizar uma janela anônima sem sucesso, observando que o front-end não carrega apesar do sistema retornar o código de status 200 ([00:00:00](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.7n9677wwl0ez)).
  - **Integração ClickSign em Produção**: Renata Dias Batista está trabalhando na liberação do ClickSign em ambiente de produção. Ela está em contato com outras pessoas para criar um web hook e abrirá um chamado para obter as informações necessárias para concluir essa liberação ([00:05:35](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.pm4rie7yymjc)).
  - **Planejamento de Criação de Telas**: Renata Dias Batista ainda está avaliando o plano para a criação de telas, executando os ambientes em sua máquina para validar a viabilidade. Foi acordado que ela chamará Natan Rodrigues De Oliveira para uma reunião de revisão assim que tiver uma conclusão sobre o plano ([00:05:35](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.pm4rie7yymjc)).
  - **Migração de Document ID e MVP de Junho**: Natan Rodrigues De Oliveira está testando o upload de documentos em staging e revisando ajustes no fluxo aditivo e no tópico de eventos. Guilherme Malinski esclarece que o time de cartões ficará responsável pela migração da esteira legada para contratos externos, utilizando o Document ID para o MVP previsto para o final de junho ([00:06:34](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.zar10rqq0rq6)). A integração com o novo sistema será implementada apenas no terceiro trimestre ([00:07:47](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.qhlmojj7piiv)).
  - **Fluxo de Tópicos de Eventos**: Natan Rodrigues De Oliveira explica que criará um tópico separado para enviar eventos, similar aos enviados para a LAP, para garantir que o pagamento seja processado via endpoint ([00:07:47](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.qhlmojj7piiv)). O processo envolverá a busca do Document ID na LP no momento da solicitação de pagamento para referenciá-lo ao sistema bancário ([00:08:45](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.mjk0ureglz3a)). Guilherme Malinski agendará uma reunião com o time de cartões para alinhar essa implementação técnica ([00:07:47](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.qhlmojj7piiv)).
  - **Priorização de Assinatura Automática e Backoffice**: Guilherme Malinski define a assinatura automática como a prioridade principal em relação ao backoffice. O desenvolvimento do backoffice foi adiado, pois não é necessário para o segundo trimestre, dado que o contato direto com o cliente ocorrerá apenas no terceiro trimestre. Guilherme Malinski marcará o card do backoffice como "blocked" no backlog, e o colaborador Maicon retomará essa tarefa ao retornar na semana seguinte ([00:09:27](https://docs.google.com/document/d/1ehfMEvGGL67adO6Z84eyZx_kZ3cwsWuyn0h_wBQv7vI/edit?ouid=108913238464406425154#heading=h.k52ai6tmt0vw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BUtILqrehfyASic60qPBDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 1 de jun. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Beleza.  
**Natan Rodrigues De Oliveira:** Er bom, ó, vou te passar, tem um contrato que eu tentei passar e aí eu consegui consegui confirmar no e-mail o o token do e-mail, né, OTP, mas eu não consegui pra frente, ficou sem tela. Acho que o próximo passo era documento.  
**Renato Filippelli:** Tem algum bug nessa tela, mano. Você deu um refresh já.  
**Natan Rodrigues De Oliveira:** Tentei dar refresh, tentei abrir um outro, um uma janela do navegador anônima para tentar passar um outro contrato, só que aí eu não consegui nenhum OATP.  
**Renato Filippelli:** Tá, eu acho que tem algo rolando que eu peguei isso final de semana. Fazer um teste também. Qual que é o e-mail que  
**Natan Rodrigues De Oliveira:** Tá. Natan. Oliveira mais CBF embora.  
**Renato Filippelli:** Vou chegar o token aí.  
**Natan Rodrigues De Oliveira:** Chegou.  
**Renato Filippelli:** Manda aí para nós.  
**Natan Rodrigues De Oliveira:** Não dá. tinha dado esses mesmos 200 aí também, mas o front em si não carregou.  
**Renato Filippelli:** Hum. É algum problema na jornada mesmo, mano,  
**Natan Rodrigues De Oliveira:** Não, fechou.  
   
 

### 00:02:54

   
**Natan Rodrigues De Oliveira:** Vou mandar lá no grupo então.  
**Renato Filippelli:** do techtec.  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** Boa. Ia  
**Natan Rodrigues De Oliveira:** Boa.  
**Renato Filippelli:** sugerissimo.  
**Natan Rodrigues De Oliveira:** Eh, quem que é o time mesmo? É trush.  
**Guilherme Malinski:** Bom dia. Bom  
**Renato Filippelli:** É,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** dia.  
**Renato Filippelli:** bom dia,  
**Guilherme Malinski:** E aí, Belê? Tá de  
**Natan Rodrigues De Oliveira:** aqui.  
**Guilherme Malinski:** boa.  
**Renata Dias Batista:** Bom dia,  
**Guilherme Malinski:** Renata.  
**Renata Dias Batista:** pessoal.  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** Ja.  
**Renato Filippelli:** Ja.  
**Guilherme Malinski:** Beleza.  
**Renato Filippelli:** Так.  
**Erika Miwa Takahama:** Bom dia,  
**Renato Filippelli:** Bom dia.  
**Natan Rodrigues De Oliveira:** Bom dia. Bora lá,  
**Guilherme Malinski:** Bora  
**Natan Rodrigues De Oliveira:** gente. Vou vou compartilhar  
**Guilherme Malinski:** Ja.  
**Natan Rodrigues De Oliveira:** aqui. Beleza. Eh, pequenas evoluções, não temos atualizações. Ifame, click sign, Renata.  
   
 

### 00:05:35

   
**Renata Dias Batista:** É, esse aí eu fui conversar com o Manel, que falou para eu conversar com algumas outras pessoas e aí eu cheguei ali no fim da lista eh para uma pessoa que vai criar ali o web pra gente. Eu tô abrindo o chamado e aí ela vai passar pra gente as informações que a gente precisa para poder liberar isso aí.  
**Natan Rodrigues De Oliveira:** Beleza. Eh, só uma pergunta, esse esse ponto aqui ainda é da questão do click em produção, né?  
**Renata Dias Batista:** Isso de prod.  
**Natan Rodrigues De Oliveira:** Cadastrar o web hook e tal. Beleza,  
**Renata Dias Batista:** Isso.  
**Natan Rodrigues De Oliveira:** fechou. Eh, criação de telas. Tem alguma atualização do  
**Renata Dias Batista:** Eh,  
**Natan Rodrigues De Oliveira:** Spike?  
**Renata Dias Batista:** ainda não. Eu vou tô colocando os ambientes para rodar na minha máquina e aí eu consigo avaliar melhor o que que o o plano, né, que foi para ver se eu consigo entender ali e validar.  
**Natan Rodrigues De Oliveira:** Beleza. Aí, eh, quando você for gerar o plano, revisar, você chama uma uma cal com a gente,  
**Renata Dias Batista:** Uhum. Sim.  
**Natan Rodrigues De Oliveira:** beleza?  
**Renata Dias Batista:** Chamo sim.  
   
 

### 00:06:34

   
**Natan Rodrigues De Oliveira:** A gente repassa. Outros segmentos. Eh, eu tô tentando testar esse cara em staging, tá? Para fazer o upload dos documentos. Finalizando ele, eu já vou revisar a implementação desses dois aqui, tá? tanto do ajuste do fluxo aditivo e também do tópico de eventos lá que a gente discutiu sexta-feira passada, tá? Eh, em que eu voltei esse card das variáveis de contrato, ele é uma coisa bem secundária assim. Eh, eu vou lidar com os outros primeiro, depois eu volto nele. Esse daqui do Esse aqui é o quê? Ah, document ID. Acho que eu não fiz nada nele, não. É, eu fiz não. Ô, gente, só para confirmar, a gente vai nesse MVP de final de junho, final do mês, a gente vai trafegar o document, né? E externos.  
**Guilherme Malinski:** Vou precisar trafegar a galera lá de alto que vai, na verdade, o time de cartões que vai desenvolver a migração da esteira alegada para contracts externos para documente ID lá.  
**Natan Rodrigues De Oliveira:** Tá,  
   
 

### 00:07:47

   
**Guilherme Malinski:** E a nova é que vai entrar em Q3, mas daí vai ser assim também na nova.  
**Natan Rodrigues De Oliveira:** beleza. Então, antes de gerar um plano para esse cara, eu vou ter que falar com o pessoal do banquinho para ver como é que vai ficar essa integração. Fechou?  
**Guilherme Malinski:** Tá,  
**Natan Rodrigues De Oliveira:** Então quando eu tiver um tempinho, eu consigo ver esse cara no no mais tardar amanhã,  
**Guilherme Malinski:** tá, eu tenho uma dúvida rapidinho, ainda decido criar tópicos de eventos contracts.  
**Natan Rodrigues De Oliveira:** tá?  
**Guilherme Malinski:** Eh, você consegue fazer um resumo bem rápido de como que vai ser isso daí? Porque daí eu preciso marcar uma agenda lá com o time de cartões para alinhar. Como que eles vão ter que fazer, se eles vão acionar end point, mandar step, como que vai  
**Natan Rodrigues De Oliveira:** Tá. Ah, não, esse cara aqui eu só vou criar,  
**Guilherme Malinski:** ser?  
**Natan Rodrigues De Oliveira:** eu só vou criar um tópico à parte, tá? Pra gente enviar os mesmos eventos que a gente envia pra LAP, eh, dentro desse tópico, tá? Aí eu entendi que a gente vai receber via end point, então a solicitação de pagamento no caso.  
   
 

### 00:08:45

   
**Guilherme Malinski:** Tá.  
**Natan Rodrigues De Oliveira:** E aí recebendo viend point já tá codificado aqui do nosso lado. A gente tá pronto para fazer o pagamento, né? fazer solicitação de  
**Guilherme Malinski:** Tá? Eh,  
**Natan Rodrigues De Oliveira:** pagamento.  
**Guilherme Malinski:** aí a única coisa que a gente vai fazer é no momento que solicitou o pagamento, aí é aquela última atividade ali, a gente vai buscar lá na LP, o document ID para poder referenciá-la pro banquinho para que tá esse Q externo,  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** Perfeito. Isso  
**Guilherme Malinski:** Boa. Beleza. Obrigado aí por refrescar.  
**Natan Rodrigues De Oliveira:** aí  
**Guilherme Malinski:** Eu vou marcar uma agenda lá com o time de cartões que vai desenvolver esse fluxo, só para alinhar como que eles vão ter que fazer, tá?  
**Natan Rodrigues De Oliveira:** fechou. Fechou.  
**Guilherme Malinski:** Marcar já.  
**Natan Rodrigues De Oliveira:** Beleza. Eh,  
**Guilherme Malinski:** Boa.  
**Natan Rodrigues De Oliveira:** tenho aqui validação. Ah, isso aqui é do Michael.  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** A gente tá  
   
 

### 00:09:27

   
**Guilherme Malinski:** pode ser certo. É, eu vou marcar uma agenda essa semana de refinamento para fazer aquele pra gente poder só deixar mapeado  
**Natan Rodrigues De Oliveira:** deixando,  
**Guilherme Malinski:** a spike para puxar depois da da assinatura automática do cartão, tá? Eu consegui os dados comigo lá da pessoa que vai ser a representante comercial e aí eu já consigo  
**Natan Rodrigues De Oliveira:** desculpa. Uhum.  
**Guilherme Malinski:** abrir um card aqui pra gente, daí eu repasso  
**Natan Rodrigues De Oliveira:** Beleza. Ô Gui,  
**Guilherme Malinski:** depois.  
**Natan Rodrigues De Oliveira:** a gente tem que o O que que é mais prioritário? Assinatura automática ou backoffice?  
**Guilherme Malinski:** Ah, assinatura automática, o backoffice pode ficar para depois,  
**Natan Rodrigues De Oliveira:** Beleza?  
**Guilherme Malinski:** não tem problema.  
**Natan Rodrigues De Oliveira:** Então é essa semana o que eu ia sugerir é da gente só falar de assinatura, porque Maicon vai retornar semana que vem. Aí você pode puxar esse cara semana que vem ele já tá junto e já implementa, tá ligado?  
**Guilherme Malinski:** O do Becov você se fala.  
**Natan Rodrigues De Oliveira:** É  
**Guilherme Malinski:** É, pode deixar ele aí se quiser, mano.  
**Natan Rodrigues De Oliveira:** isso.  
   
 

### 00:10:13

   
**Guilherme Malinski:** Eu eu depois eu boto uma flag aí de blocked, tá? Porque para essa primeira entrega de auto não tem problema não ter o backof, você sabe porque por mais que tenha lá as funções de cancelar o contrato, visualizar os contratos atuais, os anteriores, eh o não vai ter como fazer nada,  
**Natan Rodrigues De Oliveira:** Ah,  
**Guilherme Malinski:** tá ligado? Porque o input para realizar alguma ação vai vir do cliente. Só que ninguém vai estar falando com o cliente em Q2 ainda, sabe? Nessa nessa entrega de agora. Vai ser só a partir de Q3, que daí vai ter o contato com o cliente, vai ver o que ele quer fazer, se ele quer cancelar, gerar um novo com outra proposta. Então não tem problema a nossa parte de contrato ainda não ter, tá? Só para deixar bem alinhado,  
**Natan Rodrigues De Oliveira:** Tá, fechou,  
**Guilherme Malinski:** tranquilão mesmo. Não ter.  
**Natan Rodrigues De Oliveira:** fechou.  
**Guilherme Malinski:** Daí assim que o Maon voltar na semana que vem ele pode retomar tocando esse cara aí. Tranquilo,  
**Natan Rodrigues De Oliveira:** Beleza, beleza.  
**Guilherme Malinski:** show.  
**Natan Rodrigues De Oliveira:** Fechou debard. É isso,  
**Guilherme Malinski:** E aí eu boa aí essa semana eu puxo.  
**Natan Rodrigues De Oliveira:** gente.  
**Guilherme Malinski:** Acho que amanhã já dá para puxar já o refinamentinho de da tarefa.  
**Natan Rodrigues De Oliveira:** Tranquilo.  
**Guilherme Malinski:** Belê  
**Natan Rodrigues De Oliveira:** Algum comentário, alguma coisa.  
**Guilherme Malinski:** somente.  
**Natan Rodrigues De Oliveira:** Beleza, gente. Bom almoço para vocês.  
**Guilherme Malinski:** Pô, valeu, galera.  
**Natan Rodrigues De Oliveira:** Valeu.  
**Guilherme Malinski:** Bom aí.  
**Natan Rodrigues De Oliveira:** Falou.  
   
 

### A transcrição foi encerrada após 00:11:27

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr