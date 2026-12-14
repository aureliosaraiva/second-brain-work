# ð Observações  

 4 de mar. de 2026

## Communication \<\> LoanApplication

Convidados [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br)

Anexos [Communication \<\> LoanApplication](https://www.google.com/calendar/event?eid=MGxoNjJtbG43dnJxNzBiZDVhbWRxcjNjbXIgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.u372wg1nictd) 

  

### Resumo

Aurelio Saraiva levantou preocupações sobre o mapeamento de cenários de comunicação pós-originação, especialmente como a plataforma lida com a diferenciação de produtos e atributos de proposta, enquanto Renato Zannon e Washington Da Silva Florentino esclareceram que a lógica de segmentação e os atributos detalhados de comunicação residem principalmente na Segment e na Braze, e não diretamente na plataforma IS. A discussão se concentrou no modelo de comunicação orientado a eventos via Segment, onde eventos de estado da *Loan application* são enviados para enriquecer o perfil do cliente e acionar campanhas automatizadas, com Aurelio Saraiva solicitando documentação a Washington Da Silva Florentino para esclarecer o novo fluxo de comunicação e agendando uma reunião com Fabrício de Morgon (CDP) para desenhar os esquemas de eventos.

### Detalhes

  - **Mapeamento de Cenários de Comunicação Pós-Originação**: Aurelio Saraiva levantou a necessidade de mapear cenários de comunicação pós-originação, especialmente em casos de múltiplas propostas simultâneas ou produtos ativos. A preocupação principal é como a plataforma lida com a diferenciação de produtos e atribuições de comunicação (e.g., e-mail de contrato aprovado para \*autoecity\* vs. \*home\*) ([00:00:00](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.m004uvis9apv)). Também não está claro como os atributos de proposta (valor, juros) são armazenados e separados entre cenários para serem usados em bifocações de fluxo, o que gera confusão sobre a divisão de atributos ([00:01:46](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.tt30l6u8i7y)).
  - **Atributos de Comunicação e a Plataforma IS**: Renato Zannon esclareceu que atributos detalhados como tipo de produto ou segmento do cliente (e.g., cliente \*premium\* recebendo e-mail \*dourado\*) não estão diretamente na plataforma IS, que apenas armazena metadados básicos como IDs externas para relação com provedores ou IDs internos ([00:02:54](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.b0qxntjex54r)). A informação necessária para segmentação de comunicação reside na Segment, onde o perfil do cliente pode ser enriquecido arbitrariamente por meio do envio de eventos ([00:04:03](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.d3eph6ujqibe)).
  - **Mecanismos de Integração e o Uso da Segment**: Aurelio Saraiva questionou o nível de integração necessário com as plataformas de comunicação (Iris e Hermes) se toda a lógica de regras está na Segment. Washington Da Silva Florentino confirmou que, para criação de segmentação e rotinas de comunicação transacional que usam atributos do cliente, a integração direta com as plataformas de comunicação não é tipicamente necessária ([00:05:42](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.ajoxf9aifjhq)). A Segment funciona como um \*data warehouse\* que coleta fontes de informação de contato e atributos, repassando-os para a Braze para a construção do perfil do cliente, onde a lógica de campanha e a segmentação são definidas pela BU responsável ([00:08:27](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.hkkpo9459dny)).
  - **Processo de Integração para Novas Jornadas**: Aurelio Saraiva perguntou sobre o ponto de partida e a estrutura para integrar uma nova jornada de produto, notando que o modelo atual, onde a Braze faz o \*workflow\* e os dados não passam pela Iris, estava nebuloso. Washington Da Silva Florentino sugeriu que a integração direta com \*communication\* é reservada para fluxos transacionais que exigem notificação em tempo real após uma ação do usuário (e.g., compra no cartão), como acontece com o uso direto do \*conversations\* ([00:09:45](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.bbvbtj49im4g)). Para outras comunicações não urgentes, a abordagem recomendada é enriquecer o perfil do cliente com atributos via Segment para que possam cair em uma campanha automatizada ([00:11:00](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.k4dqj0271fee)).
  - **Modelo de Comunicação Orientado a Eventos via Segment**: Renato Zannon confirmou que o modelo que se aproxima do que Aurelio Saraiva espera (sem controle fino de envio na \*loan application\*) é o uso de eventos via Segment ([00:12:18](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.1enruoxes7f9)). O processo envolve duas etapas principais: a criação e atualização do contato (que hoje funciona integrando com a API pública da Hermes/Communication, mas pode ser reconsiderado para sincronização via \*persons\*) e o disparo de comunicação ([00:13:25](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.8smsix5pv17d)) ([00:16:56](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.5imkno485rka)).
  - **Sincronização de Contato e Disparo de Comunicações**: A criação de um contato não precisa ocorrer para cada \*loan application\*, bastando que a pessoa tenha sido criada uma vez, e os contatos são unificados por CPF ([00:13:25](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.8smsix5pv17d)). No caso de múltiplos e-mails, Washington Da Silva Florentino explicou que o sistema envia para todos os e-mails disponíveis (broadcast) ou pode-se usar a integração \*by identification\* para passar um identificador específico (e-mail ou telefone) para notificar somente ele ([00:14:47](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.4run9eh54ma7)). O disparo de comunicação é feito pelo envio de um evento através do \*event track\* para a Segment, onde a equipe de marketing/CRM usa o evento para disponibilizar a informação na Braze e enviar a comunicação desejada ([00:16:56](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.5imkno485rka)).
  - **Envio de Eventos e Atributos de Proposta**: Os eventos de estado da \*Loan application\* (e.g., biometria aprovada) devem ser enviados via \*event track\* para o time de CDP, que gerencia a padronização e o esquema desses eventos ([00:18:10](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.ih0lt7jc6gg4)). Sobre dados da proposta (como o valor) que não estão diretamente relacionados a todos os eventos, Renato Zannon explicou que um evento de criação de proposta pode salvar o valor no perfil do cliente na Segment ([00:19:16](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.1394vbj1xqrv)). Eventos subsequentes (e.g., dados bancários aprovados) podem referenciar esse dado já salvo, evitando que cada evento precise ter todos os campos. Uma alternativa é o ETL reverso, onde a Segment acessa o \*data warehouse\* (Redshift) para enriquecer o perfil com dados que nunca foram enviados via evento, embora isso envolva maior latência ([00:21:31](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.mbrico62p36)).
  - **Próximos Passos e Documentação Necessária**: Aurelio Saraiva resumiu que a integração, no momento, se resume a integrar com a Hermes para criação/atualização de contato e enviar eventos para a Segment ([00:22:36](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.1br4inyrtc55)). Ele expressou que o novo modelo é confuso, especialmente para quem conhecia as integrações antigas, pois a comunicação se tornou um \*hub\* efêmero, e a lógica de orquestração foi para o CDP/Braze ([00:23:42](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.jedd7m7uoorv)). Washington Da Silva Florentino reconheceu a confusão e se comprometeu a gerar uma documentação, pois novos produtos como seguros e consignado precisarão passar pela mesma jornada de integração, o que demonstra a necessidade de mapear o fluxo de campanhas ([00:24:58](https://docs.google.com/document/d/1QGNQFeUvcAHmmZHxL3CCY03ot0cTMwm2ki9kFW-RZxk/edit?ouid=108913238464406425154#heading=h.578fe8mgmom4)). Aurelio Saraiva marcará uma reunião com Fabrício de Morgon (CDP) para desenhar os esquemas e fluxos de eventos .

### Próximas etapas sugeridas

  - Washington Da Silva Florentino vai gerar uma documentação explicando o universo de integração para novos produtos e campanhas, endereçando as dúvidas levantadas.
  - Aurelio Saraiva vai chamar Fabrício de Morgon para conversar e desenhar os esquemas e fluxos de eventos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0imdfEdyBMWj_zsdy_X0DxIUOAIIigIgABgDCA&detailid=standard)

# ð Transcrição  

 4 de mar. de 2026

## Communication \<\> LoanApplication - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** é um é um cenário não é tão não é tão comum, tá?  
**Washington Da Silva Florentino:** Так.  
**Aurelio Saraiva:** Mas isso mas é um cenário importante a se a ser mapeado, tá? Principalmente cenários onde eh às vezes eu tenho talvez um contrato já feito e eu tenho uma uma lista de de comunicações que é sendo feita lá no processo de pós originação, né? E a pessoa acaba entrando no fluxo também de top, tá? Isso aí acontece. Aí eu tenho também dois cenários. Po, eu posso ter duas propostas de andamento ou eu posso ter um contrato eh no pós de originação mandando comunicação internacional e uma uma nova proposta de top ou um outro produto sendo ativo ao mesmo tempo, né? E aí eh o que não ficou claro para mim na nas estruturas ali, né? Eh como que os dados utilizados para fazer as bifcações, né, de eh são trabalhados ali dentro, sabe? Porque é o seguinte, se eu tenho duas propostas em andamento, eh, cada proposta tem um produto diferente,  
**Washington Da Silva Florentino:** Isso.  
**Aurelio Saraiva:** sabe? Onde que eu tô salvando que o a essa informação que olha, eu tenho que receber um e-mail, eu tenho que enviar um e-mail de contrato aprovado e ela pertence ao produto de autoecity e não de home, né?  
   
 

### 00:01:46

   
**Aurelio Saraiva:** Onde que eu vou saber? Por quê? Porque eu tenho dois produtos sendo enviado ao mesmo tempo, né? Ou seja, eu vou receber um um evento ali, beleza? Eu posso mandar essa informação no evento, sabe? Eh, para ter ali, mas não me parece muito inteligente a toda vez eu tenho que mandar todos os atributos para todos os eventos, né, para conseguir identificar isso aí, né, eu deveria talvez ter um conjunto de atributos, né, já pré-persistido na na plataforma para ser usado como como variáveis e bifocações que são independentes de evento, né? E aí, eh, eu trouxe esse exemplo aí do do tipo de produto, mas eu posso ter valor da proposta, eu posso ter juro da proposta, sei lá, eu posso ter alguma outra condição específica lá que seria na proposta geral, né, para ser usada em etapas mais adiantes e e não tá claro onde que tá essa divisão de esses atributos, tá? como que isso se separa entre esses diferentes cenários aqui.  
**Washington Da Silva Florentino:** เ  
**Aurelio Saraiva:** Aí eu tenho também o outro cenário que é eh pós-ordenação, né? Ou seja, eu tenho atributo de pós-originação que pode conflitar com os atributos de uma originação, como que isso se separa, né?  
   
 

### 00:02:54

   
**Aurelio Saraiva:** Então eu fiquei confuso nessa nesse nessa estrutura, tá? E como que isso chega na plataforma,  
**Washington Da Silva Florentino:** Boa.  
**Aurelio Saraiva:** tá?  
**Washington Da Silva Florentino:** Eh, quer quer que eu falar isso ou não? Senão eu tento dar um uma visão,  
**Renato Zannon:** É, eu eu vou eu vou dar uma resposta rasa,  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** depois você aprofunda. Eh,  
**Washington Da Silva Florentino:** tá?  
**Renato Zannon:** resumo da história, Aurélio, é que isso não está na plataforma, ou pelo menos não na IS. Eh, a gente não precisa ter esse nível de atributo do tipo, não tem um equivalente direto daquele data do dentro da A gente tem sim metadados que são associados tanto ao indivíduo quanto à conversa, que são o quê? Que são chaos de externals, que são essencialmente ids externas que a gente usa para relacionar com, sei lá, ID do provider ou IDs internos, né, como de person.  
**Washington Da Silva Florentino:** He.  
**Renato Zannon:** Eh, então isso sim, mas se você quer colocar, sei lá, eu quero dizer qual que é o produto, eu quero dizer qual que é o segmento do cara, porque o cara premium ele recebe o eBay dourado, isso não tá na plataforma. Eh, isso tá na segment, tá nesse desenho.  
   
 

### 00:04:03

   
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** Então, lá dentro da segment estrutura arbitrariamente alinhada no perfil do cliente, que a gente consegue relacionar toda a informação que a gente quer colocar através do envio de eventos para lá. Então, vou lá, enriqueço o perfil desse cliente, levando mais informação que ele em algum momento eu vou lá e mando uma chamada dizendo que olha, esse cara aqui é o perfil gold. Aí eu posso colocar isso no nível do próprio cliente ou então eu anino isso dentro do cliente numa chave para cada proposta falando que essa proposta é gold, essa é silver, sem problema nenhum. Eh,  
**Aurelio Saraiva:** M.  
**Renato Zannon:** ou então eu pego isso ao invés de enviar da de uma aplicação back, eu consigo inclusive ingerir do headshift via query, se não é possível. E aí eu enriqueço esse mesmo perfil lá dentro, que é um perfil por cliente. E aí a partir daí eu essa informação vai para braze, que pode ser usada para segmentar comunicação lá. Então, resumo da história é que não passa pela  
**Aurelio Saraiva:** Tá beleza. Eh, não, OK, não passa, mas ainda tá eh só que ainda fica nebuloso como que isso funciona, inclusive dentro do segment, tá? eh como que a gente estrutura esse nível de comunicação aí, né, de de envio de dados, né, e de eventos, porque isso também nebuloso, né, porque eh me pareceu que eh tipo, eu tô integrando eh tecnicamente eu não tô integrando com comunicação,  
   
 

### 00:05:42

   
**Aurelio Saraiva:** eu tô integrando só com o segment, né? Então, em que nível que eu vou integrar com comunicação? só para só para criar o indivíduo. Então, teoricamente, ele não precisa fazer nenhuma integração com a Iris e com a Hermes. Eu deveria mandar só via segment todos os eventos, né? E deveria eh eh quem vai se virar com a com a Iris é Segmit Braz, né? Então eu fiquei na dúvida, o que que eu tenho que integrar realmente com comunicação, então, né? Se se toda a a regra tá na na segment, né? Por que que sobrou em comunicação, né? E aí? E aí, beleza? Esse é, essa é uma dúvida. E aí depois vem o outro ponto que é, eh, eh, como que isso se organiza dentro do do segment pra gente mandar e receber esses dados dessa dessas estruturas, sabe?  
**Washington Da Silva Florentino:** Boa. Eh, essa visão aí que você tá tendo que, tipo, eh, em nível de aplicação mesmo, você não deveria, eh, conectar com com a plataforma nesse fluxo eh de criação de segmentação, eh criar rotinas ali eh de comunicação transacional ali utilizando alguns atributos do cliente, realmente ali você não precisa fazer uma integração direta.  
   
 

### 00:06:58

   
**Washington Da Silva Florentino:** Hoje já não é assim nem com Armes. Eh, basicamente, eh, tanto no Armes quanto na Iris, o pessoal eles vão enviando os eventos que que são necessários ali para poder fazer os fluxos transnacionais. Eh, um exemplo que eu uso direto é o fluxo de Collections ali para poder fazer a atualização de de notificação de data de vencimento do do boleto. Eh, diariamente eles mandam uma rotina de eventos pro Hermes ou paraa Iris, eh, indicando qual é o os clientes que eles vão querer fazer essa notificação e informando qual é o atributo de quantos dias de vencimento falta pro boleto. É, essas informações vão ficar dentro do das plataformas de CRM, pode ser a Customer aí ou a Brace. E a aí nesse caso o a BU que fica responsável por criar o workflow de campanha. Aí no workfow de campanha eles criam essa segmentação e filtram ali a lógica mesmo de de envio. Eh, eles definem, tipo, a pessoa eh tem cinco dias de vencimento, mas eh se não tiver o evento de eh se tiver um evento de pagamento, eu eu excluo ela da campanha e não faço uma notificação. ou então mando um evento de agradecimento pelo pagamento do boleto.  
   
 

### 00:08:27

   
**Washington Da Silva Florentino:** Eh, se ela não tem esse evento, aí eu vou mando uma notificação. Mas essa pessoa fez o não de WhatsApp, então eu posso escolher o canal e por aí vai. E essa lógica toda fica dentro da plataforma de CRM. Aí por isso que eh a gente não armazena esses atributos, né? A gente acaba só eh enviando ali pras plataformas. No caso da Customer IO, hoje a gente faz o traqueamento, aí teria essa integração se fosse pela Customer IO, mas no caso da Braze e tá tendo eh o uso da segment ali como data warehous. Eh, então todas as fontes de informação de contato e atributos ali a a Segamente vai coletando e vai repassando paraa construção do perfil do cliente ali na Brace. Aí os times hoje tá bem focado para marketing, né? os times conseguem eh coletar esses dados que vão estar armazenados lá na plataforma e fazer a segmentação dessa forma que eu expliquei.  
**Aurelio Saraiva:** Tá? Eh, OK. Eh, mas eh ainda eu ainda ainda tô na dúvida de o que onde que eu tenho que integrar e qual que é a estrutura de integração para para isso funcionar, sabe?  
   
 

### 00:09:45

   
**Aurelio Saraiva:** Isso para mim,  
**Washington Da Silva Florentino:** Boa.  
**Aurelio Saraiva:** esse ponto, esse ponto é assim, eh, eu entendi que a a braze vai fez o workflow e tá tudo lá dentro, que não passa pela pela íis, eh, não armazena os dados, né? Mas eh o o o que o que que eu preciso fazer para integrar uma uma nova jornada? Percebendo produto novo do zero, sabe? Eh, o que que eu preciso fazer? Qual que é o ponto de partida e como é que eu notifico as coisas e qual é a estrutura? Isso que tá muito nebuloso para mim, sabe? Tá?  
**Washington Da Silva Florentino:** Boa. Eh, que que eu imagino que você vai integrar aí? Pode até me corrigir, só não se não for a mesma visão, mas eh fluxos transacionais onde o usuário vai ter uma ação. Eh, por exemplo, eh o aí eu uso o exemplo do verdinho do do cartão. Eh, hoje o cliente no fluxo transacional de cartão de benefícios, ele quando ele passa uma compra ali no cartão, eh, essa é uma ação ali é a reação do do cliente. ele ele eh tomou uma ação de fazer a compra, aí a gente registrou essa ação e a gente quer notificar esse cliente no momento que ele fez essa ação.  
   
 

### 00:11:00

   
**Washington Da Silva Florentino:** Aí a aplicação de benefícios, ela tá se integrando diretamente com a plataforma de communication para poder fazer o disparo dessa notificação. É, aí a gente não passa nem pelo automet de campanhas, como é comunicação interna com e comunicação entre aplicações internas, a gente tá conectando direto com a conversations. Eh, no caso do, eh, desses fluxos que você tá comentando, eu imagino que poderia ser algum tipo de etapa do do processo de aquisição ali da originação do cliente, que ele deva ser notificado eh em tempo real. Aí, nessa etapa, você poderia fazer uma integração direta com com communication, mas outras eh outras comunicações ali que não precisam ser em tempo real, aí poderiam passar para para esse fluxo de eh a enriquecer o o cliente com atributos eh e ele cair uma campanha automatizada que vai ser respondida depois.  
**Aurelio Saraiva:** Tá? É que assim, eu não quero que na minha integração eu tenha a chamada de e-mail ali de SMS e WhatsApp. Cara, eu não quero, eu não quero que o produto conheça eh comunicação e qual que é o a régua de comunicação tá sendo feito,  
**Washington Da Silva Florentino:** Eh,  
**Aurelio Saraiva:** né? Então, para eu fazer isso aí, eu tô fazendo uma integração muito forte ali.  
   
 

### 00:12:18

   
**Aurelio Saraiva:** Toda vez que eu precisar eh e eh tá muito acoplado, toda vez que eu precisar mudar alguma coisa, eu vou depender do time de engenharia para mudar o e-mail. Agora eu quero mudar um WhatsApp, agora não quero mandar mais um e-mail. Então assim, tá, esse modelo é é bem engessado, né, pra gente, então pra gente a gente precisa, porque assim, quando a gente fala eh real time, né,  
**Washington Da Silva Florentino:** Ja.  
**Aurelio Saraiva:** eh eh não é que eh eh precisa ser e enviado exatamente no mesmo segundo que eu preciso. Se foi enviado 5 segundos, 10 segundos depois, tá dentro do do padrão. Não é um problema o esse delay de comunicação com todas as plataformas,  
**Washington Da Silva Florentino:** Uhum.  
**Aurelio Saraiva:** trigger, tudo mais, né? Eh, porque eu não posso ter eh comunicação no dia seguinte, por exemplo, né?  
**Washington Da Silva Florentino:** Sì.  
**Aurelio Saraiva:** Exemplo, né?  
**Renato Zannon:** Eh, acho que só para voltar pra sua pergunta original, Aurélio,  
**Aurelio Saraiva:** Vale,  
**Renato Zannon:** eh pensando nesse modelo usando eventos, né, que pelo que eu tô entendendo é o que se aproxima mais do que você espera, né, que você não quer ter o controle fino do que que que vai ser enviado quando a partir da low application.  
   
 

### 00:13:25

   
**Renato Zannon:** Não faz sentido. Você só quer, cara, habilitar que outros times da Creditas consigam iniciar comunicação com o usuário a partir dos eventos de negócio que estão acontecendo ali. Então aí eu acho que tem muito mais a ver com esse modelo da via segment. E aí tem essencialmente dois momentos, tem a criação do criação e atualização do contato, né, que hoje o modelo que funciona hoje é integrar com a P do ES, tá? porque ele é sincronizado a partir do momento que tem uma alteração no ERNS. Eu acho que a gente pode reconsiderar isso e talvez inverter essa lógica e na íris a gente fazer uma sincronização a partir da persons. Então fazer a indivíduo consumir ativamente persono invés de passivamente, como é hoje.  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** Mas modelo que funciona hoje é na prática a criação,  
**Aurelio Saraiva:** Certo.  
**Renato Zannon:** a a p de criação de contato pública de communication a webs.  
**Aurelio Saraiva:** Tá. Então eu ainda eu ainda tenho que criar um contato lá no Hermes para cada L application.  
**Renato Zannon:** indiferente.  
**Washington Da Silva Florentino:** diferente.  
**Renato Zannon:** Basta que a pessoa tenha sido criada alguma vez dentro do eh dentro dois, porque a gente vai identificar com base no CPF. No fim do dia, todos os contatos vão ser unificados com base no CPF, virando um indivíduo só.  
   
 

### 00:14:47

   
**Aurelio Saraiva:** Tá? E como é que ele vai fazer a distinção de e-mails diferentes? Por exemplo, se eu mandar o mesmo CPF aqui em alto e eu tenho uma outra integração lá no canto escondido da Creditas mandando membro CPF com outro e-mail.  
**Renato Zannon:** Os dois e-mailos vão ser associados ao mesmo  
**Aurelio Saraiva:** Como é que ele os dois e-mails?  
**Renato Zannon:** indivíduo.  
**Aurelio Saraiva:** Aí como que a gente sabe na hora de enviar a campanha a o  
**Washington Da Silva Florentino:** Eh,  
**Aurelio Saraiva:** e-mail de aprovação de crédito, por exemplo.  
**Washington Da Silva Florentino:** aí tem dois caminhos, né? Se a gente faz fizer uma comunicação, por exemplo, eh, no caso, você tá vai querer utilizar mais como chave o Lapid, eh o Lapid, ele vai ser um external que vai estar atribuído ao e-mail do, eh, aos contatos do Aurélio. Então, tipo, se você mandar utilizando isso, esse dado somente como como informação, a gente envia para todos os e-mails disponíveis. Eh, porém a gente tem uma integração também que a gente chama de by identification, onde a gente pode passar o identificador específico. Então, aí a gente pode passar o número de telefone específico caso a pessoa tenha mais de um, ou passar mais de um eh o e-mail específico, caso a pessoa tenha mais de um.  
   
 

### 00:15:56

   
**Washington Da Silva Florentino:** E ele vai notificar somente esse.  
**Aurelio Saraiva:** Tá. Eh, manual, então.  
**Renato Zannon:** Na prática,  
**Washington Da Silva Florentino:** É.  
**Renato Zannon:** sim. Na prática tem duas opções ruins, tá?  
**Washington Da Silva Florentino:** Uhum.  
**Renato Zannon:** Um é manual, você diz para qual,  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** o outro é um broadcast, ou seja,  
**Washington Da Silva Florentino:** Угуm.  
**Renato Zannon:** a gente notifica todos que estão registrados para quem divide.  
**Aurelio Saraiva:** Tá beleza.  
**Renato Zannon:** Eh, aqui eu acho que tem,  
**Aurelio Saraiva:** OK.  
**Renato Zannon:** de novo, acho que tem um ótimo espaço para sincronizar isso de Pons. Então, cara, a gente puxa o que tiver lá e o que tiver lá é o que vai ser usado. A gente tem que definir uma questão de prioridade só. Eh, mas eu acho que tem bastante espaço aqui de só sincronizar e acabou. Mas, né, descrevendo como funciona hoje. Eh,  
**Aurelio Saraiva:** Legal.  
**Renato Zannon:** aí o o que que dispara a comunicação na prática tem aquele modelo que o TAV tava descrevendo, que você consegue integrar direto na PI da conversation e ts control. Nós já estabelecemos que não é isso que você quer.  
   
 

### 00:16:56

   
**Renato Zannon:** Na prática, você dispara um evento através do event track, que tem lá os esquemas de eventos que vão pro para segment. E aí, do seu ponto de vista de integração, acabou aí. Cara, parei um evento, f\*\*\*-se. Lá dentro da segment, time de negócio, time de de marketing CRM na prática, né? é quem tá fazendo isso hoje consegue pegar esse evento, escolher aqui, cara, eu quero capturar esse evento que tá chegando aqui na segment e tornar isso uma informação disponível na braze. E aí na braze ele manda a comunicação que ele quiser. Hoje, inclusive, eh, paraa e-mail, para e para SMS, a Grace dispara sozinha. Ela mesma dispara, nem passa pela Iris. Eh,  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** no caso de WhatsApp post notification, vem um que é isso  
**Aurelio Saraiva:** Usa o mesmo modelo lá do Cash Morel, né?  
**Washington Da Silva Florentino:** Isso.  
**Renato Zannon:** mesma  
**Aurelio Saraiva:** Tá.  
**Renato Zannon:** ideia.  
**Aurelio Saraiva:** Ã, OK. Eh, você falou do evento via track, mas aí, por exemplo, os eventos, por exemplo, eu tenho os estados dentro da Long application, tá? Que vai me falando todos os momentos ali.  
   
 

### 00:18:10

   
**Aurelio Saraiva:** Olha, biometria aprovada, documentação aprovada, creo aprovado, tem várias etapas em si. Esse eh na hora de eu mandar esses eventos aí eu mando, beleza? Eu sei que tudo vai par vai parar na segment, mas eu vou mandar isso pro end point lá do do tracking event tracking ou eu vou mandar direto paraa segmt via a integração com a segment diretamente. Ч.  
**Renato Zannon:** Idealmente tr perdão.  
**Washington Da Silva Florentino:** Hoje é,  
**Renato Zannon:** Vai lá.  
**Washington Da Silva Florentino:** eu ia comentar hoje o pessoal, o time de CDP que tá tá na gerência ali do da segment e tudo, eles pedem para fazer o envio via track porque eles têm um modelo ali de padronização desses eventos aí tem que criar eh um esquema específico dentro lei do CDP esquema  
**Aurelio Saraiva:** Uhum.  
**Washington Da Silva Florentino:** e por aí vai.  
**Aurelio Saraiva:** Ah, tá. Não é o event de comunicação, é event de data.  
**Washington Da Silva Florentino:** Isso.  
**Renato Zannon:** Isso,  
**Aurelio Saraiva:** Ah, tá.  
**Renato Zannon:** exato. Time de data que gerencia.  
**Aurelio Saraiva:** OK.  
**Renato Zannon:** Eh, tem uma exceção aí só eh nisso de envio do evento que são eventos do  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:19:16

   
**Renato Zannon:** frontend de comportamento, eventos de comportamento. A própria segment tem o SDK que coleta. Então, por exemplo, no mesmo jeito, você tá enviando um evento de crédito aprovado, a gente consegue enviar um evento a partir do frontend de apertei o botão. Isso vai pro mesmo lugar e pode ser usado como fonte de dado para trigar a comunicação da mesma  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** forma.  
**Aurelio Saraiva:** OK. Eh, e os dados? E e aí que tá e aí os dados da proposta que não tem relação com o evento diretamente, a gente manda manda como  
**Renato Zannon:** do tipo, você quer saber um dado  
**Aurelio Saraiva:** dados são dados que são eh eh não tá associado diretamente a a um evento, assim, até poderia estar associado a algum evento, dependendo do momento da criação, mas eh eles são são dados que estão disponível eh globalmente e a qualquer momento. de de do independente do evento que eu tô que tá chegando, né?  
**Renato Zannon:** Tá,  
**Aurelio Saraiva:** Por exemplo,  
**Renato Zannon:** você você tá preocupada que  
**Aurelio Saraiva:** valor da valor da proposta, valor da proposta. Beleza?  
**Renato Zannon:** M.  
**Aurelio Saraiva:** Eu tenho uma oferta, né, que mandou o evento, oferta, oferta criada lá, né?  
   
 

### 00:20:29

   
**Aurelio Saraiva:** Eu posso mandar o evento com o valor da proposta, mas o valor da proposta precisa estar disponível no evento lá de eh sei lá, eh, dados bancários aprovados, né? Só que nos dados bancários aprovados não vou mandar o valor da oferta novamente.  
**Renato Zannon:** Uhum.  
**Aurelio Saraiva:** Por quê? Porque não é faz não faz parte do evento dados bancários,  
**Renato Zannon:** Pô, eh,  
**Aurelio Saraiva:** né?  
**Renato Zannon:** aqui eu tenho menos profundidade, então vou deixar o Torro também me complementar. Mas o que eu entendo, tá, uma base no evento que foi enviado,  
**Aurelio Saraiva:** Uhum.  
**Renato Zannon:** então imagina que você tem um evento de proposta criada, tá? Eh, com base nesse evento, o dado que vem desse evento, eu consigo salvar no perfil do cliente,  
**Aurelio Saraiva:** Certo.  
**Renato Zannon:** tá?  
**Washington Da Silva Florentino:** He.  
**Renato Zannon:** E aí numa estrutura que eu defino,  
**Aurelio Saraiva:** Так.  
**Renato Zannon:** eu consigo, cara, consigo ter uma chave propostas lá dentro que eu vou salvar todas as propostas que o cara já recebeu com base no ID, etc. Depois eu consegui enviar outros eventos e esses outros eventos que vão trigar ações podem referenciar esse dado que eu já deixei salvo lá, tá?  
   
 

### 00:21:31

   
**Renato Zannon:** Então eu não preciso fazer com que cada evento tenha 200 campos só porque potencialmente eu quero usar eles em algum momento. Você consegue referenciar esse dado que já tá salvo lá. Outra opção é o chamado ETL reverso, que é quando a gente a partir da segment acessa o nosso data warehouse. Então a gente consegue enriquecer o que tem na segment a partir do que foi replicado por headshift. Então, possivelmente você consegue usar dados inclusive que nunca foram enviados de evento por esse caminho, tá? Só tem uma latência maior,  
**Aurelio Saraiva:** Tá?  
**Renato Zannon:** mas sim.  
**Aurelio Saraiva:** Então, nesse caso, se eu quiser, por exemplo, garantir que eu tô sempre com os dados atualizados lá na estrutura, eu poderia mandar sempre dois eventos. Um evento de, sei lá, long criada com todos os dados que eu tenho disponível e a cada atualização eu poderia mandar um evento de longication atualizada para segment com os dados. Poderia estruturar dessa forma.  
**Renato Zannon:** Sim,  
**Washington Da Silva Florentino:** Sim,  
**Renato Zannon:** poderia, poderia. E,  
**Washington Da Silva Florentino:** sim.  
**Renato Zannon:** e aí eu acho que é só questão de sentar ali com o time de CDP para desenhar a semântica do evento.  
   
 

### 00:22:36

   
**Renato Zannon:** Exatamente.  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** Porque eh tem diferenças se do tipo, é um evento mais genérico com uma chave dizendo o que que aconteceu ou se o nome do evento é mais específico, do tipo crédito aprovado. Aí implica na facilidade que é para usar isso para comunicação depois.  
**Aurelio Saraiva:** Tá bom.  
**Renato Zannon:** Mas a princípio eu entendo que o que você diz  
**Aurelio Saraiva:** OK. Ah,  
**Renato Zannon:** funciona.  
**Aurelio Saraiva:** então dentro desse dessa ótica, eu só tenho que entregar integrar com com a hermate e um pdate lá, basicamente nesse momento.  
**Renato Zannon:** Uhum. Isso.  
**Washington Da Silva Florentino:** Isso,  
**Aurelio Saraiva:** E aí é o que é o que dá para melhorar depois ali,  
**Renato Zannon:** Nesse momento.  
**Aurelio Saraiva:** que é escutar diretamente de persona,  
**Washington Da Silva Florentino:** isso  
**Aurelio Saraiva:** né?  
**Washington Da Silva Florentino:** aí  
**Aurelio Saraiva:** OK. Integração com communication vai ser um único point.  
**Washington Da Silva Florentino:** é basicamente essa.  
**Aurelio Saraiva:** Tá? Eh, beleza. Eu acho que vale depois essas conversas que a gente teve aqui, gente, eu acho que vale uma uma página do Confundice explicando algumas coisas assim, como é que a gente cria novos produtos.  
   
 

### 00:23:42

   
**Aurelio Saraiva:** Assim, eu eu assim, eu confesso que eu ainda tenho várias dúvidas de de ainda de funcionamento,  
**Washington Da Silva Florentino:** Boa.  
**Aurelio Saraiva:** mas é dentro da braze e outra estrutura lá, sabe como é que isso vai funcionando. Mas eh ficou ficou bem confuso, principalmente para quem já conhece as integrações de plataforma como tava antes. E aí de repente a gente vê o negócio completamente diferente e aí fica meio, sei lá, perdido aqui onde que as coisas Sim,  
**Renato Zannon:** como uma peia uma coisa para outra, né? Concordo.  
**Washington Da Silva Florentino:** Ja.  
**Renato Zannon:** Essas coisas foram mudando organicamente.  
**Aurelio Saraiva:** porque tem porque tem dois mundos diferentes. Porque tem dois mundos diferentes, sabe? comunicação ficou eh eh tecnicamente só um grande hub de efêero ali, né, ao que tá acontecendo, né, né, enquanto tudo ficou com CDP,  
**Renato Zannon:** Sì.  
**Aurelio Saraiva:** a a lógica inteira de de orquestração de e de brazer e eventos,  
**Washington Da Silva Florentino:** Isso  
**Aurelio Saraiva:** né?  
**Washington Da Silva Florentino:** aí,  
**Renato Zannon:** เฮ  
**Washington Da Silva Florentino:** mas eh posso posso tentar gerar uma documentação referente a isso, realmente, tá? Eh, como é um universo ali que talvez não seja muito próximo ali da maioria dos desenvolvedores, é, pode gerar essa confusão mesmo.  
   
 

### 00:24:58

   
**Washington Da Silva Florentino:** Hoje a gente tá tendo muita integração ali, eh, muito contacto com os times de beo mais para um fluxo de criação de fluxo de atendimento, eh, eh, geração ali de filas de atendimento e por aí vai. Aí não tá eh a gente não tá tão acostumado ali de mapear a todo momento o fluxo ali de campanhas ali. Esse fluxo aí é é um fluxo que não tá tendo tendo tanto problema assim de manutenção. Aí a gente acaba não documentando tanto. Mas isso é um bom ponto.  
**Renato Zannon:** É,  
**Aurelio Saraiva:** É porque a gente não queria produto novo do toda hora,  
**Renato Zannon:** eu acho que dá  
**Aurelio Saraiva:** né? É meio que os produtos já estão integrados,  
**Renato Zannon:** para  
**Washington Da Silva Florentino:** É.  
**Aurelio Saraiva:** né? Aí como a gente tá querendo produto novo aqui, né?  
**Washington Da Silva Florentino:** Uhum.  
**Aurelio Saraiva:** Tem começar do zero, né? E aí é gera essas  
**Renato Zannon:** É,  
**Aurelio Saraiva:** dúvidas.  
**Renato Zannon:** o que eu ia comentar é que eh eu acho que a gente tem precisa assim  
**Washington Da Silva Florentino:** Sì,  
**Renato Zannon:** documentar porque além do do caso do Aurélio, que muito em breve vai ter o de seguros, eh, que vai ter que passar pela mesma jornada,  
   
 

### 00:26:01

   
**Washington Da Silva Florentino:** sim.  
**Renato Zannon:** então acho que vale vai pegar essas dúvidas de já tentar endereçar,  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** mas queria comentar também é que essa estratégia de plataforma do lado do produto vai facilitar, porque a gente integrando com o low application, a a tendência é que o produto precisa integrar cada vez menos com communication, que os próprios eventos eh importantes pro negócio surjam da própria Lua Application,  
**Washington Da Silva Florentino:** Ah.  
**Renato Zannon:** conforme o produto usa a Lua Application. Então, o produto usa low application porque ele precisa e Low application automaticamente tá disparando eventos que podem ser usados para comunicação. Daqui a pouco o produto não precisa nem saber que comunication existe, sabe? Eh, e e a comunicação tá indo,  
**Washington Da Silva Florentino:** Угуm.  
**Renato Zannon:** vai acabar sendo para casos mais lixados, né? Do tipo, ô, recarreguei a carga do cartão de benefícios. Aí, beleza, cara. você vai ter que colocar lá porque é um negócio muito específico, mas de modo mais global assim para esteira padrão do empréstimo, a tendência é não precisar  
**Aurelio Saraiva:** Essa é essa é a ideia. Por isso que eu tô tentando tentando integrar aí com a L application e deixar algumas coisas já tipo pelo menos 70% pavimentado já, né?  
   
 

### 00:27:17

   
**Aurelio Saraiva:** E aí a gente vai ter consignado também, né? Consegnado até integrando na estrutura antiga, né? Mas como eles estão usando 100% lá um aplication, muit provavelmente muito do eh a estrutura antiga deles deve deixar de funcionar. A gente deve fazer uma migração em algum momento, né? Não agora, né? Mas a gente deve fazer uma migração. Então não vai ser só seguros nesse momento também, não. Tá?  
**Washington Da Silva Florentino:** Boa. Então vai ter mais.  
**Renato Zannon:** O bom é que consignado já usa bastante a segment.  
**Aurelio Saraiva:** Sim.  
**Washington Da Silva Florentino:** Uhum.  
**Aurelio Saraiva:** É só que tem que talvez vão ter que ajustar algumas coisas lá, né? Que eu acho que eles estão mandando BPL e não application.  
**Renato Zannon:** Ah,  
**Aurelio Saraiva:** Deixa eu ver, eu acho que é isso por enquanto, tá? Eu vou vou ver ali.  
**Washington Da Silva Florentino:** Sem problema.  
**Aurelio Saraiva:** Eh, aí qual quando eu mando uma mensagem novamente aí eu vou trocar quem que eu falo na CDP para ver os eventos?  
**Washington Da Silva Florentino:** Eh, hoje eu falo bastante ali com o Fabrício. Fabrício de Morgon.  
**Aurelio Saraiva:** Tá bom. Eu vou chamar ele para para um papo então para ver se a gente consegue desenhar o os esquemas aí e os fluxos.  
**Washington Da Silva Florentino:** Beleza. Uhum.  
   
 

### A transcrição foi encerrada após 00:28:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr