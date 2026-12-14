# ð Observações  

 mai. 29, 2026

## Discussão sobre solicitação de pagamento

convidado [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Discussão sobre solicitação de pagamento](https://calendar.google.com/calendar/event?eid=MTZudmd0aGs3dXIwbWR0dDJhZ3Y1Z2F2ZTMgbmF0YW4ub2xpdmVpcmFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?usp=drive_web&tab=t.rly90ba8bunj) 

  
  

### Resumo

Reunião de alinhamento sobre orquestração de pagamentos e padronização de eventos assíncronos via Kafka.  
  
**Orquestração de Pagamentos Q**  
Definiu-se que o orquestrador reterá pagamentos até a assinatura do contrato. Isso reduz riscos de vencimento de boletos externos.  
  
**Autonomia das Unidades**  
Unidades de negócio assumirão a execução de tarefas via APIs. O componente emitirá eventos de conclusão para processamento assíncrono.  
  
**Padronização de Eventos**  
Decidiu-se renomear eventos da nova estrutura para evitar conflitos. Isso garante a compatibilidade durante a migração entre sistemas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Marcelo Rodrigues (Marcelinho)\] Validar Dependência Pipeline: Verificar com Malv se a esteira antiga depende do passo de assinatura de contrato para prosseguir. Esta validação é necessária para garantir a compatibilidade entre os fluxos.
  - \[O grupo\] Definir Nomes Eventos: Estabelecer os nomes dos novos eventos de resposta do componente BSP Contracts que serão utilizados pelo orquestrador. Esta nomenclatura deve ser padronizada para facilitar a integração.
  - \[Natan Rodrigues De Oliveira\] Analisar Migração Fluxo: Analisar o impacto e os requisitos para a migração do fluxo de geração e assinatura de contrato. A análise deve determinar a viabilidade de descontinuar o envio desses eventos para o antigo ambiente.
  - \[O grupo\] Adotar prefixo premis: Incluir a nomenclatura sugerida para evitar conflitos de nomes durante a migracao para o orquestrador.
  - \[Marcelo Rodrigues (Marcelinho)\] Centralizar validacao estrutura: Implementar o parametro na LAP para verificar se o produto esta na nova esteira.

  
  

### Detalhes

  - **Abertura e Definição da Agenda**: Os participantes iniciaram a reunião discutindo a agenda, que teve como foco principal a discussão sobre a solicitação de pagamento dentro do sistema de orquestração. Foi esclarecido que o objetivo era alinhar como o orquestrador deve solicitar o pagamento, dada a complexidade dos fluxos atuais ([00:01:27](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.irx8swilubjn)).
  - **Necessidade de Fluxo para Q Externo**: Foi identificado um novo cenário onde é necessário realizar o pagamento de Q externo (boleto) apenas após a assinatura do contrato pelo cliente, visando diminuir a chance de o boleto vencer. Isso exige a criação de um fluxo específico entre o retorno da assinatura e a solicitação do pagamento ([00:04:03](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.bp1gle977y06)).
  - **Orquestração e Processamento de Pagamentos**: Marcelo Rodrigues (Marcelinho) pontuou que o orquestrador atualmente atua de forma passiva, aguardando o término do \*longboarding\* para finalizar a LAP ([00:08:02](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.cb4wzaa15hpk)). Discutiu-se a diferença entre \*debits payment\* (pagamentos via API) e \*IQ payment\* (financiamentos), sendo que, em teoria, o evento de pagamento deve ocorrer quando todas as pendências forem quitadas, independentemente da origem ([00:06:20](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.m5c9v5462ftm)). A equipe avaliou que o orquestrador poderia reter o \*debits payment\* para garantir que o fluxo ocorra na ordem correta, aguardando a finalização da assinatura ([00:04:54](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.bnb4n0xqzr8r)).
  - **Arquitetura das Versões de Contratos**: Renato Filippelli e Natan Rodrigues De Oliveira esclareceram a existência de três versões do componente BSP Contracts: a versão de \*auto-refin\* (legada), a versão do novo \*auto-exec\* (nova esteira) e uma nova versão que padronizará o BSP Contracts para todos os créditos ([00:10:55](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.toghslxsx0zl)). Foi destacado que a migração para esta nova estrutura de APIs é necessária, mas que a coexistência com as esteiras antigas ainda requer atenção ([00:10:08](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.9dew3wt7uair)).
  - **Responsabilidades da Unidade de Negócio (BU)**: Ficou estabelecido que a BU passará a ter maior autonomia e responsabilidade na execução das tarefas que o BSP Contracts realizava anteriormente. O orquestrador gerará a atividade, mas caberá à BU ler o cenário, entender a necessidade e invocar as APIs de BSP Contracts para prosseguir ([00:11:39](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.syom7fr8ffro)).
  - **Gestão de Eventos Assíncronos**: Houve um consenso de que, ao invés de o BSP Contracts atualizar a LAP diretamente (como ocorria anteriormente), o componente deve emitir um evento de conclusão (sucesso ou falha) ([00:12:48](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.38n7mbvpjso)) ([00:18:34](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.28x5dpfbpelj)). Dessa forma, o orquestrador ou o componente responsável pode consumir esse evento e prosseguir com o fluxo de forma assíncrona, mantendo a flexibilidade para customizações ([00:14:05](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.km7nmrm6axa6)) ([00:17:29](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.l571edb57abe)).
  - **Definição de Tópicos Kafka**: Em relação à comunicação via Kafka, o grupo decidiu não criar um tópico para cada ação específica para evitar a proliferação excessiva de tópicos. A estratégia será utilizar uma abordagem mais genérica ou com tipagem específica, simplificando a integração e garantindo que o orquestrador possa distribuir os eventos corretamente ([00:23:13](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.ih3pz8hmluvr)).
  - **Estratégia de Rollout e Compatibilidade**: Foi discutido como realizar a transição sem quebrar a esteira antiga ([00:25:25](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.ecoxjcfec51z)). Enquanto a nova estrutura utiliza chamadas via API e eventos, a estrutura antiga continuará operando conforme o padrão vigente (emitindo eventos na LAP) ([00:28:03](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.df1rsqwduhje)) ([00:29:51](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.n2khfue8t6or)). A equipe confirmou que o sistema será capaz de diferenciar os fluxos para garantir a compatibilidade durante o período de transição ([00:29:02](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.nz68ramfklkl)) ([00:30:44](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.j2iu2whtamse)).
  - **Centralização da Estrutura do Produto**: Para evitar a dispersão de condicionais (\*if\*) pelo código, Henrique Luiz Sousa e Marcelo Rodrigues (Marcelinho) sugeriram a possibilidade de centralizar na LAP a informação sobre se um produto está na estrutura nova ou antiga. Isso permitiria que os componentes da plataforma identifiquem automaticamente o fluxo a ser seguido sem a necessidade de lógicas repetitivas espalhadas pelo sistema ([00:31:40](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.rx8l96g45e6w)) ([00:33:19](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.7i5tjw122pzs)).
  - **Resolução sobre Nomenclatura de Eventos**: Para evitar conflitos de nomes entre os fluxos antigos e novos, a equipe decidiu renomear os eventos associados à nova estrutura de orquestração. Essa decisão garante que o novo fluxo seja tratado de forma isolada e correta, enquanto os processos antigos permanecem inalterados até que sejam descontinuados ([00:35:16](https://docs.google.com/document/d/1gZJNE9MolnYnzIKu6Vlscd6Krs5fnDdrRx836gZxykE/edit?ouid=108913238464406425154#heading=h.pldxtsb12bf1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lHauREfp9SQYWwZ55RY6DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de mai. de 2026

## Discussão sobre solicitação de pagamento - Transcrição

### 00:00:00

   
**Renato Filippelli:** E  
**Natan Rodrigues De Oliveira:** Alô.  
**Renato Filippelli:** aí?  
**Natan Rodrigues De Oliveira:** E  
**Marcelo Rodrigues (Marcelinho):** E aí,  
**Renato Filippelli:** E aí?  
**Natan Rodrigues De Oliveira:** aí?  
**Marcelo Rodrigues (Marcelinho):** fao uma pausa rápida aqui para comer?  
**Renato Filippelli:** conseguiu.  
**Marcelo Rodrigues (Marcelinho):** Conversa. Consegui engolir um pedaço de pão aí.  
**Natan Rodrigues De Oliveira:** A gente tá muito cheia hoje. Ô  
**Marcelo Rodrigues (Marcelinho):** É,  
**Natan Rodrigues De Oliveira:** Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** acabou muito assunto, né? Voltei de férias ontem.  
**Natan Rodrigues De Oliveira:** Ah, caramba, cara.  
**Marcelo Rodrigues (Marcelinho):** Impressionante,  
**Natan Rodrigues De Oliveira:** Nossa.  
**Marcelo Rodrigues (Marcelinho):** cara. Fiquei 10 dias fora. Parece que tá dois meses, cara. Muita coisa.  
**Henrique Luiz Sousa:** E aí, pessoal?  
**Renato Filippelli:** Hallo  
**Natan Rodrigues De Oliveira:** E aí,  
**Henrique Luiz Sousa:** Boa tarde de novo. Boa tarde de novo pro Marcelinho, pro  
**Marcelo Rodrigues (Marcelinho):** E aí, estamos em todos aí?  
**Henrique Luiz Sousa:** Renato.  
**Marcelo Rodrigues (Marcelinho):** É muita definição ao mesmo tempo, né?  
   
 

### 00:01:27

   
**Marcelo Rodrigues (Marcelinho):** Deixa pegar.  
**Renata Dias Batista:** Boa tarde, gente.  
**Renato Filippelli:** Boa tarde,  
**Natan Rodrigues De Oliveira:** Eu acho que estamos todos aqui, né? O Gui tinha comentado que talvez ele ele não iria entrar. Eu tô  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** enganado.  
**Renato Filippelli:** Não  
**Renata Dias Batista:** Acho que ele falou que queria entrar de qualquer jeito. Não era não.  
**Natan Rodrigues De Oliveira:** Ah, perdão. Então,  
**Renato Filippelli:** lembro.  
**Natan Rodrigues De Oliveira:** tô confundindo as coisas.  
**Renata Dias Batista:** Mas dá um toque nele lá que eu acho que aí ele deve aparecer.  
**Erika Miwa Takahama:** Boa tarde,  
**Natan Rodrigues De Oliveira:** E aí, Erica?  
**Renata Dias Batista:** Boa tarde,  
**Henrique Luiz Sousa:** Boa tarde,  
**Renato Filippelli:** Que que a gente veio falar aqui mesmo? de  
**Marcelo Rodrigues (Marcelinho):** sobre a solicitação de pagamento. É isso que eu  
**Renato Filippelli:** discussão sobre a sol.  
**Henrique Luiz Sousa:** Nós viemos discutir sobre a solicitação de pagamento.  
**Marcelo Rodrigues (Marcelinho):** sei.  
**Renato Filippelli:** E aí, Marcelinho? o orquestrador que vai solicitar pagamento.  
**Marcelo Rodrigues (Marcelinho):** É, então hoje na verdade já meio que acontece isso,  
   
 

### 00:03:04

   
**Henrique Luiz Sousa:** M.  
**Marcelo Rodrigues (Marcelinho):** né? A gente faz o longboarding, né?  
**Renato Filippelli:** Não, hoje ainda tá em BSP  
**Marcelo Rodrigues (Marcelinho):** Ah, sim,  
**Renato Filippelli:** contract.  
**Marcelo Rodrigues (Marcelinho):** sim. É,  
**Natan Rodrigues De Oliveira:** Tá.  
**Marcelo Rodrigues (Marcelinho):** é, mas assim, tipo, a indução do negócio começa ali, que a IBSP contract que vai desencadeando aquilo, né? Mas a ideia que a gente já discutiu aquele ponto de refatorar os componentes lá que a gente vai precisar fazer, porque a princípio na minha cabeça solta o fim e a precisar fazer aquela inversão, né, da gente quebrar os componentezinhos lá de dentro. Eu não sei se é esse assunto exatamente, porque para pra BSP ficar seguindo o orquestrador, né? O que orquestrador fala, eu acho que Autofim tem essa coisa mais latente, né? De, por exemplo, gera o contrato, mas não paga agora, porque agora eu vou rodar primeiro eu gero o contrato, agora rodo toda a esteira valida e no fim eu te libero o pagamento porque é invertido o fluxo lá. em autor que a gente não tem essa necessidade.  
   
 

### 00:04:03

   
**Marcelo Rodrigues (Marcelinho):** Acho que não é empecílio, né, pra gente ter que fazer agora isso.  
**Natan Rodrigues De Oliveira:** Então, eh, parece que chegou um outro cenário aqui hoje,  
**Marcelo Rodrigues (Marcelinho):** Hum.  
**Natan Rodrigues De Oliveira:** né, pelo que o que comentou, que é quando a gente precisa fazer pagamento de Q externo. Então, parece que a gente vai a gente vai pedir pro cliente o boleto depois que ele  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Natan Rodrigues De Oliveira:** assinou. Então a gente também vai precisar ter um fluxo assim que entre o retorno da assinatura e a solicitação de pagamento para  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Putz,  
**Natan Rodrigues De Oliveira:** aut.  
**Marcelo Rodrigues (Marcelinho):** a gente só consegue depois que assinou que a gente consegue pedir o boleto. Só  
**Natan Rodrigues De Oliveira:** Parece que eles querem fazer dessa forma o boleto,  
**Renato Filippelli:** Acho que por questão de diminuir chance de tá vencido o boleto.  
**Marcelo Rodrigues (Marcelinho):** entendi,  
**Natan Rodrigues De Oliveira:** né?  
**Marcelo Rodrigues (Marcelinho):** entendi. Boa. É, então nesse cenário não é só alto fim. Agora a gente tá na cidade autoex. Entendi.  
   
 

### 00:04:54

   
**Marcelo Rodrigues (Marcelinho):** É, então vamos, deixa eu abrir aqui. Sempre me viu por aquela planilha lá, essa planilha lá de etapas. Deixa eu abrir aqui. Bom, só pra gente recapitular, né? Então hoje a aqui do nosso lado do na parte do orquestrador a gente tem o contracting. Quando a gente joga ele para pending, auto lance, aqui também tá na no produto ainda, ele reage a isso e bate no end point solicitando a geração de contrato, né? Aí, eh, esses steps aqui são iniciados hoje lá aí dentro, né, de BSP. Então,  
**Natan Rodrigues De Oliveira:** Sim.  
**Marcelo Rodrigues (Marcelinho):** eu acho que aqui a gente vai precisar começar eh então a gente vai ter que gerar o contrato e a gente vai ter que segurar o debits payment, né? Eu acho que assim, como entrega mínima, a gente teria que segurar o debits payment. Então, se for muito trampo para vocês aqui, imagino que tá pegando bastante. Aí eu acho que se a gente fizesse o debits payment ser tratado no orquestrador, acho que daria certo.  
   
 

### 00:06:20

   
**Marcelo Rodrigues (Marcelinho):** Então, por exemplo, quando o contract signature terminar, vocês viram para completed, ao invés de fazerem já o debits payment, a gente segura o aqui do nosso lado. É que aqui não tem o IQ também, né? tem um equipayment, né, que a gente nem chegou a falar aqui, né?  
**Renato Filippelli:** Qual que é a diferença?  
**Marcelo Rodrigues (Marcelinho):** O debit payment é pag é boa pergunta. Como que  
**Natan Rodrigues De Oliveira:** Em teoria,  
**Marcelo Rodrigues (Marcelinho):** gera?  
**Natan Rodrigues De Oliveira:** em teoria débitos é tudo e que interno, externo ou API.  
**Marcelo Rodrigues (Marcelinho):** Boa zapi, né? É  
**Erika Miwa Takahama:** Não é isso que falar o o débitos é onde vem pelas API.  
**Marcelo Rodrigues (Marcelinho):** mais  
**Erika Miwa Takahama:** Na verdade, os API ele puxa e débitos, né? Mas débitos é quando é débitos veiculares e IQ é quando tem um financiamento rolando.  
**Marcelo Rodrigues (Marcelinho):** boa.  
**Natan Rodrigues De Oliveira:** Ah,  
**Marcelo Rodrigues (Marcelinho):** É isso  
**Natan Rodrigues De Oliveira:** não. Sim, mas eh esse esse evento específico que eh que a gente recebe do banquinho é quando todos os  
   
 

### 00:07:07

   
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Natan Rodrigues De Oliveira:** débitos, ou seja, todas as pendências de pagamento estão pagas. Então, independe se aí que é interno, externo ou usar API.  
**Marcelo Rodrigues (Marcelinho):** Hum,  
**Natan Rodrigues De Oliveira:** Entendesse?  
**Marcelo Rodrigues (Marcelinho):** entendi. Então tem que fazer antes dele, então.  
**Natan Rodrigues De Oliveira:** Isso aí. O aí o que eu tô o que eu tava comentando hoje, ô Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Natan Rodrigues De Oliveira:** é que a gente vai mandar o Contact signature com completed e aí eu quero esperar  
**Marcelo Rodrigues (Marcelinho):** Certo.  
**Natan Rodrigues De Oliveira:** um evento ou alguma coisa para chamarem o point que a gente tem aqui dentro de casa, que é para solicitar pagamento.  
**Marcelo Rodrigues (Marcelinho):** B o debit payment, no caso,  
**Natan Rodrigues De Oliveira:** Não,  
**Marcelo Rodrigues (Marcelinho):** será que funcionaria?  
**Natan Rodrigues De Oliveira:** aí pode ser um outro,  
**Marcelo Rodrigues (Marcelinho):** Que  
**Natan Rodrigues De Oliveira:** pode ser um outro.  
**Marcelo Rodrigues (Marcelinho):** ser  
**Natan Rodrigues De Oliveira:** Porque esse cara, eu acho que alguém tá esperando escutar ele agora. Não tá  
**Marcelo Rodrigues (Marcelinho):** hoje, tá?  
**Natan Rodrigues De Oliveira:** não.  
   
 

### 00:08:02

   
**Marcelo Rodrigues (Marcelinho):** O orquestrador hoje ele fica em modo passivo aqui, só escutando esses caras aqui para ver se avança ou se tem algum rejected aqui. Mas ele na prática ele aguarda só terminar o low on boarding.  
**Natan Rodrigues De Oliveira:** Aham.  
**Marcelo Rodrigues (Marcelinho):** Ele só fica escutando, acompanhando até quando chega o long boarding para aí finalizar a lápicar como  
**Natan Rodrigues De Oliveira:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** completo. Mas se desse para me organizar aqui é que aí que tá, né? A gente já vai começar a conflitar com a esteira antiga, né? A gente vai ter que fazer um fluxo exclusivo para autoect aqui,  
**Natan Rodrigues De Oliveira:** É,  
**Marcelo Rodrigues (Marcelinho):** né? Na verdade,  
**Natan Rodrigues De Oliveira:** mas eu não sei se alguém eu não sei se eh se alguém espera escutar esse esse  
**Marcelo Rodrigues (Marcelinho):** pode falar.  
**Natan Rodrigues De Oliveira:** evento hoje,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Natan Rodrigues De Oliveira:** né?  
**Marcelo Rodrigues (Marcelinho):** eu acho que não. Acho que na esteira antiga ele não me espera realmente.  
**Natan Rodrigues De Oliveira:** Uhum. Acho que não também.  
   
 

### 00:08:50

   
**Marcelo Rodrigues (Marcelinho):** Pode ver como é que meu receio aqui, como eu não tô mais lá no time, aí eu não tô acompanhando se teve alguma evolução. Aí p que, né? Aí seria legal só a gente validar. Eu posso ver com malv lá também.  
**Natan Rodrigues De Oliveira:** Faz sentido.  
**Marcelo Rodrigues (Marcelinho):** Mas eu acho que realmente não teve nada. E aí eles não deviam escutar realmente porque o que que ele tem lá parametrizado? Eles ficam esperando a questão, se eu não me engano era de do contract signature, né? E aí como vocês propagam rejected em todos, eles escutam o sign e rejeita. Então, o importante para eles acho que é contact na antiga. Na nova a gente escuta na verdade qualquer um deles, assim, qualquer um que você emitir rejected aqui, a gente só fica escutando esse monte aqui só para descartar se algum deles é rejected,  
**Natan Rodrigues De Oliveira:** Ага.  
**Marcelo Rodrigues (Marcelinho):** mas é modelagem que a gente pode mudar aqui do nosso lado.  
**Renato Filippelli:** Eh, te dando um pouco da das últimas notícias, a questão da CCB mãe e Topap, lembra que eu comentei com você da esteira atual precisar eh deixa eu pensar first lona, este atual precisa se integrar com o novo, as novas APIs de BSP Contracts para  
   
 

### 00:10:08

   
**Marcelo Rodrigues (Marcelinho):** Isto certo.  
**Renato Filippelli:** se Então, a gente tá desenhando aqui de fato um componente BSP Contracts que vai trabalhar no formato do orquestrador na nova esteira e também na esteira antiga.  
**Marcelo Rodrigues (Marcelinho):** Isso é que assim na esteira antiga já tá ativo, eles já t alguns perfis fluindo já nessa estrutura de best contacts.  
**Renato Filippelli:** Nessa nova acho que não,  
**Marcelo Rodrigues (Marcelinho):** É na antiga, na atual, na,  
**Renato Filippelli:** não,  
**Marcelo Rodrigues (Marcelinho):** na esteira atual,  
**Renato Filippelli:** nesse era atual, mas o BSP Contra tinha é uma versão nova de APIs,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** né? Ô, ô,  
**Natan Rodrigues De Oliveira:** Sim.  
**Renato Filippelli:** Natã que Mas eles não estão usando essa  
**Natan Rodrigues De Oliveira:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Isso. Mas isso então ah,  
**Renato Filippelli:** nova.  
**Natan Rodrigues De Oliveira:** Ainda não é novo da  
**Renato Filippelli:** É uma nova da nova.  
**Marcelo Rodrigues (Marcelinho):** a nova da nova. Ah, tá. Tem uma versão dois. Ah,  
**Natan Rodrigues De Oliveira:** nova e o novo.  
**Marcelo Rodrigues (Marcelinho):** entendi. Putz,  
   
 

### 00:10:55

   
**Renato Filippelli:** É new  
**Marcelo Rodrigues (Marcelinho):** entendi. New new new.  
**Renato Filippelli:** novo.  
**Marcelo Rodrigues (Marcelinho):** Entendi. Então é uma nova. Entendi.  
**Renato Filippelli:** Mas que que  
**Marcelo Rodrigues (Marcelinho):** É que eu achei que aqui a gente tava chamando ela direto antiga. Então a gente não tá nesse onboarding aqui,  
**Renato Filippelli:** que  
**Marcelo Rodrigues (Marcelinho):** a gente não tá chamando antiga, né? Esse contract onboarding aqui a gente chama igual a de  
**Renato Filippelli:** a gente chama a meio do caminho,  
**Marcelo Rodrigues (Marcelinho):** benefit.  
**Renato Filippelli:** tem a legada dois. Ada um e tem a nova,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renato Filippelli:** né? Eu sou eu, eu sou bom de dar nome, tá?  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Renato Filippelli:** Mas eu não lembro nada que eu tô falando aqui. Vocês se não tiverem entendendo o raciocínio, me ajudem,  
**Natan Rodrigues De Oliveira:** Угу.  
**Renato Filippelli:** por favor. A gente tem três versões. Tem a versão que eu entendo que é de autorefin hoje,  
   
 

### 00:11:39

   
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** tem a do novo consignado autoecut, nova esteira, né? E tem uma nova que a gente vai padronizar BSP Contas para acreditas  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** todo.  
**Marcelo Rodrigues (Marcelinho):** Ah, boa.  
**Renato Filippelli:** Me corrige se eu tiver falando bobeira aí,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** Natã, por favor. Aí, qual que é a ideia? O a gente já trabalhar num conceito de orquestrador nessa nova.  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Renato Filippelli:** E aí, que que eu entendo?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** Eh, na verdade a BU vai precisar chamar esses steps. Eh, desculpa, a BU vai precisar, a BU que vai ficar responsável em executar o executar as tarefas que hoje BSP Contra faz.  
**Marcelo Rodrigues (Marcelinho):** Perfeito.  
**Renato Filippelli:** Para isso, a, o orquestrador precisa gerar essa atividade,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Natan Rodrigues De Oliveira:** Ok.  
**Renato Filippelli:** o Auto Lons, por exemplo, ler e entender o que faz sentido fazer e chamar a API de de BSP contracts para dar segmento. Então, se for um pagamento de débito, a BU fica responsável em fazer tudo que precisa fazer e só chamar a BSP Contrax, quando de fato tem todas as informações necessárias.  
   
 

### 00:12:48

   
**Marcelo Rodrigues (Marcelinho):** Entendi. Então a gente vai full naquele formato que a gente conversou lá atrás de ter a BU participando, na verdade, para dar mais autonomia, né? Se quiser colocar alguma regra no meio do caminho, né?  
**Renato Filippelli:** atividades macro no orquestrador e a DU entra no detalhe ali se precisa de alguma coisa.  
**Marcelo Rodrigues (Marcelinho):** Perfeito, entendi.  
**Renato Filippelli:** E aí, desculpa. Eh, e aí nesse formato aí o ponto que a gente ficou muito amarrado com os steps  
**Marcelo Rodrigues (Marcelinho):** Ness  
**Renato Filippelli:** da de BSP, né, que hoje são steps deles, esses aqui a gente quer usar no orquestrador e a gente tá falando pr pra BSP cont não fazer mais nada com step. Eu acho que a gente só precisa combinar o jogo aqui. O que que eu entendo? os entry points das ações BSP contracts não precisa gerar o pending, mas ele tem que dar a resposta do step que foi executado, que foi solicitado ali. Então, se a BU chamou o pagamento de débito, eh, BSP vai rodar os processos e se finalizar, ele precisa atualizar a LAP com o status sucesso ou falha. Isso ainda vai precisar acontecer.  
**Marcelo Rodrigues (Marcelinho):** Então, só que é quebrar aquela premissa, né?  
   
 

### 00:14:05

   
**Marcelo Rodrigues (Marcelinho):** A gente precisa estudar melhor isso, porque a premissa é se a lance colocou pendolo pend não, o pesador sempre que vai colocar pend autoect iniciou o processamento daquela atividade, ele que completa, né? A gente tava seguindo nessa linha.  
**Renato Filippelli:** M.  
**Marcelo Rodrigues (Marcelinho):** Aí a gente precisaria de algum evento de saída de BSP para sinalizar o TECT Luan que nem acontece com política,  
**Renato Filippelli:** precisa,  
**Marcelo Rodrigues (Marcelinho):** né? Se a gente for seguir naquela linha purista que a gente tá falando, né? Porque senão o BSP contra,  
**Renato Filippelli:** precisaria.  
**Marcelo Rodrigues (Marcelinho):** alguém vai ter que dar complicaded. Quem que vai dar complicare? E se não é eh Auto L escuta ela como pending, faz alguma coisa e chama end point. Aí BSP vai rodar sincronamente, eu entendo, né? Então esse ind point devolveu, falou: "Olha, terminei o trabalho, mas ele vai rodar assíncrono alguma coisa lá. Terminei aí BSP conta que você vai completar a tarefa. Aí um começa e outro termina.  
   
 

### 00:15:09

   
**Marcelo Rodrigues (Marcelinho):** Fica meio esquisito, né?  
**Renato Filippelli:** Fica  
**Marcelo Rodrigues (Marcelinho):** que é aquele ponto que a gente falou da premissa de tipo ter ele inteiro ou a gente faz tudo autoactil que ele recebe e ele termina e aí ele teria que receber esse sinal ali e ele terminar, ele completar, porque aí se dá alguma falha, hora pode ser eh autoactance mandando erro ou BSP Contrax mandando erro no ST. step. Tem dois reagindo ao mesmo step, aí fica meio esquisito, né?  
**Renato Filippelli:** Entendi.  
**Henrique Luiz Sousa:** na c na linha que a gente tinha eh iniciado. acho que mais pro começo de Q2 ali o desenho em contract para reagir às steps da Lap. Aí a gente optou por seguir por enquanto no orquestrador, né, tratando,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Henrique Luiz Sousa:** né? Aí, eh, é bem aquela conversa que que teve com Aurélio também, que ele trouxe pra gente seguir eh dessa forma por enquanto. E aí a hora que for fazer a virada para reagir, para saber lidar com os status da Lápia, aí a gente ajusta o processo como um todo, né?  
**Renato Filippelli:** que é agora.  
   
 

### 00:16:28

   
**Henrique Luiz Sousa:** Nós não estamos trabalhando nisso agora, né?  
**Renato Filippelli:** Então, é a nova versão do da plataforma.  
**Henrique Luiz Sousa:** Contract contracts não tá reagindo aos status da Lap, né?  
**Renato Filippelli:** Ah, não, mas tem APIs para isso.  
**Henrique Luiz Sousa:** É,  
**Renato Filippelli:** Abu que tá chamando  
**Henrique Luiz Sousa:** é através de APIs. Aí ainda a PU a BU ou alguém manteria a LAP atualizada com o resultado  
**Renato Filippelli:** isso.  
**Henrique Luiz Sousa:** da execução,  
**Renato Filippelli:** Não faz sentido.  
**Henrique Luiz Sousa:** né?  
**Renato Filippelli:** Mas aí como a gente soluciona esse passo? Como que a BU consegue ter acesso a essas informações? Eh, é assíncrono, né, que acontece isso, liberação de pagamento. Esses steps possivelmente são maioria assíncronos, né? depende de n  
**Marcelo Rodrigues (Marcelinho):** É assim,  
**Henrique Luiz Sousa:** Ja.  
**Marcelo Rodrigues (Marcelinho):** olhando para trás aqui, né, que acho que tá mais consolidado do que a gente já rodou,  
**Renato Filippelli:** fatores.  
**Marcelo Rodrigues (Marcelinho):** por exemplo, ah, credit análises, todas essas políticas que a gente chama crio, quando a gente tem credit análisis spending, auto escuta, vai lá, chama o crio, ô política, roda política X aí no crio, aí ele roda a política e é assíncrono, ele morre.  
   
 

### 00:17:29

   
**Renato Filippelli:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** Aí autoilose escuta o análise decision made esqueci o nome do novo, escuta esse evento e aí qualquer análise vai chamar o mesmo evento. Olha, teve uma decisão de análise concluída. Aí autoect,  
**Renato Filippelli:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** verifica se é o produto dele. Ah, é autoect, é comigo. Então vai lá e olha qual política que é. Ah, essa aqui, essa política, ela é da tarefa credit análise. Ele vai lá e manda completed em credit análise. Se a gente seguisse essa estrutura, a gente deveria então colocar eh algum evento que identificasse isso a nível de plataforma, como se fosse eh BSP e se eu não sei, de repente status, porque a gente vai ficar intercalando, né? Aí não sei se é interessante a gente colocar como status change ou processamento change para não ficar um evento para cada, por exemplo. M.  
**Renato Filippelli:** Eu concordo. Eu concordo que tem que talvez BSP contra te devolver isso de evento. A gente não preveu isso, né, Anata?  
   
 

### 00:18:34

   
**Renato Filippelli:** É muito  
**Natan Rodrigues De Oliveira:** Perdão,  
**Renato Filippelli:** complexo.  
**Natan Rodrigues De Oliveira:** tava no mudo aqui. Eh, vocês estão falando para devolver o completed quando pera aí. Vocês estão falando pra gente escutar um evento e devolver o competited desse evento,  
**Renato Filippelli:** Não, a entrada seria viapi mesmo,  
**Natan Rodrigues De Oliveira:** tá?  
**Renato Filippelli:** só que a gente precisa de uma resposta dessa de cada ação que a gente tá chamando VPI.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** para eu ler isso e interpretar e seguir o fluxo. Então, a entrada foi via API. O seu processo é síncrono, poderia terminar aqui. Beleza? não response, mas se ele for assíncrono,  
**Natan Rodrigues De Oliveira:** Sim,  
**Renato Filippelli:** a gente precisa ter um evento com a resposta, com a decisão, com o resultado.  
**Natan Rodrigues De Oliveira:** tá. E aí hoje a gente faz mais ou menos isso, só que os eventos estão aí. Aí a gente teria que fazer outros eventos, porque esses vão ser eventos do orquestrador. É isso.  
**Marcelo Rodrigues (Marcelinho):** É, é que na verdade é assim, a, é que a gente tava indo na, na assim na, na premissa de que quando a gente fala de step e aí aquele evento de step created,  
   
 

### 00:19:43

   
**Natan Rodrigues De Oliveira:** Hum.  
**Marcelo Rodrigues (Marcelinho):** eh, quem escuta o evento e inicia, então, por exemplo, o orquestrador jogou com um pending aqui, ó, contract action boarding.  
**Natan Rodrigues De Oliveira:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Quem escuta isso é AutoC. Auto Lones vai chamar IPI. A partir da hora que ele respondeu a isso, ele vai ter que levar até o fim. Ele que vai ter completar.  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** Fica meio perigoso. Um escuta e o outro componente completa. Que aí quebra aquela premissa que a gente tinha da unicidade da da coisa, né? Tipo, eu só tenho um componente que vai fazer essa tarefa. Ou é autoetic e aí ele pode chamar algum componente externo para fazer ou o BSP. a gente tava indo na linha inicial de, ah, vamos deixar tudo automático porque é só pro lugar. E aí como que ficaria? O componente reagiria, que é o que a gente tava falando, ah, o componente já reage no step. O problema disso é que a gente perde a customização.  
   
 

### 00:20:39

   
**Marcelo Rodrigues (Marcelinho):** Ah, eu queria fazer um tratamento especial aqui, ó. Eu queria fazer um novo parâmetro enviado ali na que reconfigure essa coisa, né, essa ação.  
**Renato Filippelli:** É, eu queria subir um IQ externo,  
**Marcelo Rodrigues (Marcelinho):** Eu não tenho isso.  
**Renato Filippelli:** já ia  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Natan Rodrigues De Oliveira:** Sì.  
**Renato Filippelli:** quebrar.  
**Marcelo Rodrigues (Marcelinho):** E aí perde, por perder essa flexibilidade, a gente deu um passo atrás, então, do que a gente tava esperando. Putz, acho que não é um caminho tão bom. Acho que a gente tem uma flexibilidade maior se a gente fizer um negócio um pouquinho mais complicado,  
**Natan Rodrigues De Oliveira:** Угу.  
**Marcelo Rodrigues (Marcelinho):** que é a gente jogar a responsabilidade de volta para quem iniciou. E para fazer essa inversão, a gente teria aqui, pegando o exemplo daqui, ó, credit análisis, né? A gente faria parecero com credit análisis. Você manda o evento, hoje credit análisis, colocou pending, lance, escuta, opa, é comigo, vai lá e chama credit análise. Só que ele é assíncrono, ele vai lá e morre, acabou.  
   
 

### 00:21:30

   
**Marcelo Rodrigues (Marcelinho):** Beleza, ó, tô fazendo, morreu. Aí quando ele terminar, ele lança um evento, análise de decisionade. Quando ele recebe esse evento no Cafka, AutoC L escuta de forma global esse cara, ele fala:  
**Natan Rodrigues De Oliveira:** Entendi.  
**Marcelo Rodrigues (Marcelinho):** "Pera aí, é um autoeit?" É esse, essa LAP é um autoecit.  
**Natan Rodrigues De Oliveira:** M.  
**Marcelo Rodrigues (Marcelinho):** Ah, beleza. Então é comigo, vamos lá. Qual que é o a política que veio? Ah, é credit análisis. a política cred análise. Então eu sei que é o step credit analis ele vai lá completo.  
**Natan Rodrigues De Oliveira:** Угу.  
**Marcelo Rodrigues (Marcelinho):** Então a regra de start e finish continua em autance. Ó, o credit análise, por exemplo, nem sabe que existe esse cara. Com isso, a gente ganha a flexibilidade de chamar com qualquer payload que seja na hora de mandar lá. A gente consegue colocar vários inputs lá, por exemplo, diferentes lá na hora de chamar a análise de crédito.  
   
 

### 00:22:16

   
**Marcelo Rodrigues (Marcelinho):** O o tradeoff, é claro, né? a gente engrossa mais ali o a quantidade de código dentro da BU, mas acho que isso a gente consegue resolver depois lá fazendo algum kit específico, né, de para facilitar esses negócios para lista de caf e tudo mais. O que que a gente já tá fazendo, né? Microsoft to kit lá tá facilitando isso.  
**Natan Rodrigues De Oliveira:** Uhum. Pô, beleza. Então, mas mas assim, o que o que eu fiquei confuso é que esses que estão aí na planilha, eles iriam eles iriam para debaixo do orquestrador.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Natan Rodrigues De Oliveira:** Eh, contracts não mais iria gerenciar e aí contracts teria tópicos para tópicos cáfica para cada para cada fluxo. Então, eu tenho um fluxo de assinatura, vou ter um tópico cáfica. É contra que você vai postar ali que a assinatura foi completada, por exemplo, passando as informações de qual produto, de qual contrato e tudo mais. Quem é o dono desse contrato vai reagir e voltar ali na lap para dar o completed. É  
**Marcelo Rodrigues (Marcelinho):** isso,  
**Natan Rodrigues De Oliveira:** isso.  
   
 

### 00:23:13

   
**Marcelo Rodrigues (Marcelinho):** mas não necessariamente um tópico para cada ação. De repente a gente poderia ter um tópico mais genérico falando: "Olha, eu tive uma evolução de workflow de BSP,  
**Natan Rodrigues De Oliveira:** Hum. Tá, tá, entendi.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** Poderia ser um com tipagem específica de cada processo,  
**Marcelo Rodrigues (Marcelinho):** Aí a gente simplifica isso.  
**Natan Rodrigues De Oliveira:** Aham.  
**Renato Filippelli:** né?  
**Marcelo Rodrigues (Marcelinho):** Exato. Porque vai ter que intercalar muito e aí cada um que você colocar novo vai ter que criar mais um tópico KFCA pra mesma continuidade no fim,  
**Natan Rodrigues De Oliveira:** Sim,  
**Renato Filippelli:** A gente tá causando,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** mas nem tanto.  
**Marcelo Rodrigues (Marcelinho):** É tipo um causal.  
**Natan Rodrigues De Oliveira:** entendi.  
**Marcelo Rodrigues (Marcelinho):** Vamos segurar um pouco, né?  
**Natan Rodrigues De Oliveira:** Não, beleza, beleza.  
**Marcelo Rodrigues (Marcelinho):** É parecido com que rola lá na análise de decision made é o que ele rola.  
**Natan Rodrigues De Oliveira:** Aham.  
**Marcelo Rodrigues (Marcelinho):** você também joga tudo contra análise lá. Aí você tem um ponto único para você distribuir.  
   
 

### 00:23:51

   
**Natan Rodrigues De Oliveira:** Ah, tranquilo. Acho que é tranquilo.  
**Marcelo Rodrigues (Marcelinho):** Aí os nomes a gente pode definir aqui como é que ia ia ser. A gente tá muito apegado nesse daqui porque lá atrás a gente já discutiu, ah, qual o nome melhor de acordo com o fluxo, mas não tem problema. Acho que aqui tanto faz o nome que a gente for seguir aqui para cada etapa.  
**Natan Rodrigues De Oliveira:** Aham.  
**Marcelo Rodrigues (Marcelinho):** Mas pensando, é bom, como a gente já vai criar, eu entendi que a gente vai trocar até o end point que a gente vai chamar, né? A gente já vai migrar para essa nova versão, certo? Então acho que já vale realmente de repente a gente fazer essa reestruturação aí e já pensar nos nomes,  
**Natan Rodrigues De Oliveira:** Certo.  
**Marcelo Rodrigues (Marcelinho):** né, de forma completa, não precisa fazer pedacinho, né?  
**Renato Filippelli:** É, aí o nome seria mais do lado do orquestrador. O BSP Contra nem precisa saber disso, né?  
**Marcelo Rodrigues (Marcelinho):** É verdade.  
**Renato Filippelli:** Talvez para não mudar tanto BSP Contracts,  
**Natan Rodrigues De Oliveira:** Verdade.  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
   
 

### 00:24:40

   
**Renato Filippelli:** eles podem até continuar fazendo eh usando esses nomes aqui e a gente deixa um mais genérico,  
**Natan Rodrigues De Oliveira:** Tem outros, né?  
**Renato Filippelli:** tipo, não sei se faz sentido também o que eu falei e fica mais eh aderente ao orquestrador, sabe,  
**Natan Rodrigues De Oliveira:** Eu  
**Renato Filippelli:** Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** Entendi. um nome mais a cara do orquestrador que a gente tava colocando, né?  
**Renato Filippelli:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Pior que eu eu acho que esse eu acho que já tá meio na cara,  
**Natan Rodrigues De Oliveira:** acho que faz sentido. Manda  
**Marcelo Rodrigues (Marcelinho):** não? Acho que já tá meio na cara do orquestrador esse nome. Acho que daria conflito que a gente seguisse,  
**Natan Rodrigues De Oliveira:** aí.  
**Marcelo Rodrigues (Marcelinho):** né? Mas beleza, mas é detalhe mesmo. Acho que aí tanto faz porque o que você falou para vocês, tanto faz porque você não vai ter mais esse comportamento de reação, vai tá em autoacte acteira  
**Renato Filippelli:** E aí para este terira atual, se eles precisarem alguma coisa, vai ter um evento para eles lerem lá.  
   
 

### 00:25:25

   
**Natan Rodrigues De Oliveira:** Eu  
**Renato Filippelli:** Então se vira a  
**Marcelo Rodrigues (Marcelinho):** atual, eu acho que eles escutam,  
**Renato Filippelli:** gente.  
**Marcelo Rodrigues (Marcelinho):** pelo menos eu acho que só escuta o, se eu não me engano, esses primeiros,  
**Natan Rodrigues De Oliveira:** acho que são os dois, viu?  
**Marcelo Rodrigues (Marcelinho):** acho que esses dois,  
**Natan Rodrigues De Oliveira:** Acho que são esses dois aí,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Natan Rodrigues De Oliveira:** ó.  
**Marcelo Rodrigues (Marcelinho):** É esses dois e o onboarding  
**Natan Rodrigues De Oliveira:** E onbard também,  
**Renato Filippelli:** Então,  
**Natan Rodrigues De Oliveira:** verdade.  
**Renato Filippelli:** mas eles escutam da onde? Da lap.  
**Marcelo Rodrigues (Marcelinho):** do step.  
**Renato Filippelli:** Vão ter que mudar para esse novo tópico que a gente for criar,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** porque não vai ter mais lap.  
**Natan Rodrigues De Oliveira:** Yeah.  
**Marcelo Rodrigues (Marcelinho):** Ah, não, mas autoect é um é uma lap e a outra auto refim, né, da antigo. O  
**Renato Filippelli:** Então a gente vai mudar também o autorfim para usar a nova estrutura de BSP  
**Marcelo Rodrigues (Marcelinho):** producte.  
**Renato Filippelli:** contrats.  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi.  
   
 

### 00:26:14

   
**Marcelo Rodrigues (Marcelinho):** A este antiga toda vai mudar também. Tá complendo isso.  
**Renato Filippelli:** Ó, first first low, só first low por conta da CCB.  
**Marcelo Rodrigues (Marcelinho):** Artilou na esteira antiga. Sim. Ah,  
**Renato Filippelli:** Mãe,  
**Marcelo Rodrigues (Marcelinho):** entendi agora. Ponto. Caramba, tudo tá encaixando agora.  
**Renato Filippelli:** tá encaixando.  
**Marcelo Rodrigues (Marcelinho):** Desculpa que tá tudo encaixando mais ou menos.  
**Renato Filippelli:** Me explica  
**Marcelo Rodrigues (Marcelinho):** Olha aí.  
**Renato Filippelli:** então.  
**Marcelo Rodrigues (Marcelinho):** É o que eu tava muito perdido. Eu fui bombardeado. Eu voltei ontem de férias. Eu tô meio perdido. Enchurrada de coisa que rolou.  
**Renato Filippelli:** Cara, mas eu entendo que funciona para ambas as esteiras isso e resolve de fato o BSP como uma plataforma. E aí ela é invocada via API e o  
**Marcelo Rodrigues (Marcelinho):** Sì.  
**Renato Filippelli:** orquestrador, a esteira que tiver linkcada comquestrador que vai conseguir direcionar esse fluxo  
**Marcelo Rodrigues (Marcelinho):** Sim.  
   
 

### 00:27:02

   
**Renato Filippelli:** aí.  
**Marcelo Rodrigues (Marcelinho):** Uhum. Concordo. Isso aqui também é super de boa,  
**Natan Rodrigues De Oliveira:** Ка.  
**Marcelo Rodrigues (Marcelinho):** porque como é final de esteira, porque esse trador não vai nem ter aquele problema que a gente falou dautabilidade, que quando chega aqui é tão rápido que ele vai pra frente, então nem o líder fica parado aqui, precisa fazer migração nem nada.  
**Renato Filippelli:** Mas aí então em na prática não muda a arquitetura hoje do BSP Contra. Na verdade, os ajustes são responder não mais a LAAP, mas em um evento que as BEs vão ter que consumir para ter a resposta do de cada recurso,  
**Natan Rodrigues De Oliveira:** É isso que eu entendi.  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renato Filippelli:** né?  
**Marcelo Rodrigues (Marcelinho):** Vocês têm um point pode  
**Natan Rodrigues De Oliveira:** Mas só um, a gente a gente tem s points,  
**Marcelo Rodrigues (Marcelinho):** falar.  
**Natan Rodrigues De Oliveira:** mas só um ponto, Marcelinho, é tem algum impacto da gente simplesmente não mandar o contract generation, contract signature, por exemplo,  
**Marcelo Rodrigues (Marcelinho):** Deixa eu pensar.  
**Natan Rodrigues De Oliveira:** lá para alto?  
**Marcelo Rodrigues (Marcelinho):** Hoje tem na esteira antiga,  
**Natan Rodrigues De Oliveira:** Então, a gente teria que fazer essa mudança.  
   
 

### 00:28:03

   
**Marcelo Rodrigues (Marcelinho):** né?  
**Natan Rodrigues De Oliveira:** É, é porque eu não entendi se esses eventos com esses nomes aí vão pro orquestrador ou vocês vão criar outros nomes.  
**Marcelo Rodrigues (Marcelinho):** É, então eu também não sei. A gente não definiu realmente.  
**Natan Rodrigues De Oliveira:** Ah, não entendi. Então,  
**Marcelo Rodrigues (Marcelinho):** É, a gente precisa definir esses nomes.  
**Natan Rodrigues De Oliveira:** tá aberto.  
**Marcelo Rodrigues (Marcelinho):** É, mas esse é um bom ponto,  
**Natan Rodrigues De Oliveira:** OK.  
**Marcelo Rodrigues (Marcelinho):** a questão do da colisão lá.  
**Renato Filippelli:** Mas assim, qual preocupação é isso de fato tem que só funcionar paraa nova a nova forma de  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Renato Filippelli:** BSP, né, que é através de API. Aqui tá as duas versões anteriores continuam como estão,  
**Marcelo Rodrigues (Marcelinho):** isso. Bom,  
**Renato Filippelli:** que é mandando evento na LAP.  
**Marcelo Rodrigues (Marcelinho):** bom ponto. Eh, tem como desvincular isso notando no código, tipo, o que é antigo continua emitindo e essas novas a gente não mexe ou não. Já tá acoplado, né?  
**Natan Rodrigues De Oliveira:** Não é, já já tá complado porque aqui Contex, a gente não diferencia nova eh esteira atual e nova esteira.  
   
 

### 00:29:02

   
**Natan Rodrigues De Oliveira:** A gente tá tudo juntando em uma coisa só e a gente consegue abstrair pela Lap. Mas, por exemplo, eu entendo que auto autorefin, autorefinim é esteira atual e autoecot é esteira nova. daria para diferenciar por isso, por exemplo.  
**Marcelo Rodrigues (Marcelinho):** Sim, sim, de fato, verdade. Daria para o if auto maroto lá até trocar,  
**Natan Rodrigues De Oliveira:** É, por  
**Marcelo Rodrigues (Marcelinho):** né? Então, mas é que aí são os É isso.  
**Natan Rodrigues De Oliveira:** enquanto.  
**Marcelo Rodrigues (Marcelinho):** É que aí nossa, muita coisinha.  
**Renato Filippelli:** É que eu acho que a gente não pode voltar a confundir step de orquestrador  
**Marcelo Rodrigues (Marcelinho):** É.  
**Renato Filippelli:** com o resultado de dos entry points de BSP. Agora são duas coisas que a gente separou agora. Antes tava muito amarradinho, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** Agora quem já vai gerenciar os steps de orquestrador é a BU,  
**Natan Rodrigues De Oliveira:** Perfecto.  
**Renato Filippelli:** chamando APIs do BSP Compr, aguardando um retorno de o evento informando se deu certo ou não  
   
 

### 00:29:51

   
**Marcelo Rodrigues (Marcelinho):** Isso. Mas o problema é a colisão de nomes.  
**Renato Filippelli:** deu.  
**Marcelo Rodrigues (Marcelinho):** Acho que essa preocupação aí do Nathan.  
**Renato Filippelli:** Mas por que teria colisão de nomes se nesse novo formato não é para ser enviado mais na Lap é a B que gerencia.  
**Marcelo Rodrigues (Marcelinho):** Então, se ele fizesse ifuto act e falar: "Não vou mais mexer no steps". Tranquilo, perfeito. Acho que aí realmente se se for tranquilo de você fazerem isso daí, Natan, acho que de boa. Acho que funciona melhor mesmo. Então, tipo, se for auto, para de emitir aqui e aí emite lá  
**Natan Rodrigues De Oliveira:** Aha.  
**Marcelo Rodrigues (Marcelinho):** pelo pelo evento de saída novo,  
**Renato Filippelli:** Para mim não é nem de produto,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** é se está usando as APIs novas de BSP contract, se ele cair na na nessa Essa  
**Marcelo Rodrigues (Marcelinho):** Então, mas eu entendi que ele não consegue diferenciar, né, Natã?  
**Natan Rodrigues De Oliveira:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Você quer  
**Renato Filippelli:** V3.  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** a gente consegue diferenciar na lápis se ele tá passando pela esteira nova vindo pelo orquestrador,  
   
 

### 00:30:44

   
**Marcelo Rodrigues (Marcelinho):** falar?  
**Henrique Luiz Sousa:** que eu acho que o ideal seria se se tá passando pela esteira nova,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Henrique Luiz Sousa:** né?  
**Marcelo Rodrigues (Marcelinho):** If auto type da LAP da nova é autoacte da antiga é  
**Natan Rodrigues De Oliveira:** Isso.  
**Henrique Luiz Sousa:** Hum.  
**Marcelo Rodrigues (Marcelinho):** autorefin.  
**Henrique Luiz Sousa:** Tá.  
**Renato Filippelli:** Não,  
**Henrique Luiz Sousa:** A gente não tem  
**Renato Filippelli:** mas a esteira antiga vai, a esteira autorrefim vai ser chamado novo a estrutura de BSP controle também.  
**Henrique Luiz Sousa:** um  
**Renato Filippelli:** Esse é o ponto.  
**Marcelo Rodrigues (Marcelinho):** Isso ele também vai acabar chamando lá mesmo estrutura,  
**Henrique Luiz Sousa:** Mas a gente não tem um identificador eh mais global da estrutura nova,  
**Renato Filippelli:** Então,  
**Henrique Luiz Sousa:** porque tipo depois vai entrar home,  
**Marcelo Rodrigues (Marcelinho):** Vai.  
**Henrique Luiz Sousa:** aí eu vou ter que ficar adicionando if home também aqui, entendeu? Uma forma da gente identificar, que a gente saiba que passou pela esteira nova e que seja agnóstico aos próximos, né?  
**Renato Filippelli:** acho que isso é BSP que tem que gerenciar se entrou na nova estrutura ou não, sabe? Uma marcação interna.  
**Marcelo Rodrigues (Marcelinho):** É porque esse é um ótimo ponto, Henrique, porque que que acontece?  
   
 

### 00:31:40

   
**Henrique Luiz Sousa:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** A gente tá espalhando esse if ao redor de do mundo aqui,  
**Henrique Luiz Sousa:** Mas seria bom ter um um parâmetro na na lapaliza isso.  
**Marcelo Rodrigues (Marcelinho):** porque é o  
**Natan Rodrigues De Oliveira:** Дай.  
**Henrique Luiz Sousa:** Eh,  
**Marcelo Rodrigues (Marcelinho):** fluxo novo ou não,  
**Henrique Luiz Sousa:** e o É é que o end point novo,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Henrique Luiz Sousa:** Renato, de aqui de contracts, eu entendo que ele é para todo mundo usar, entendeu? Não vai ser, ele não é exclusivo da esteira.  
**Renato Filippelli:** Então, todo mundo que for usar ele ter que estar  
**Henrique Luiz Sousa:** Mas aí a a gente tá falando pro pessoal da, não sei se eu tô confundindo,  
**Renato Filippelli:** orquestrador.  
**Henrique Luiz Sousa:** tá? Natã, me corrige aí, Natã, Renata, mas que eu entendi, esse o pessoal, por exemplo, da esteira velha que eles vão passar a usar esse end point também para poder pra gente poder para poder passar pelo pelos perfis no alvos ali, né? É isso que eu entendi. Não sei se se eu tô confundindo os end points.  
**Renato Filippelli:** Sim,  
**Henrique Luiz Sousa:** É.  
   
 

### 00:32:27

   
**Renato Filippelli:** eles vão precisar alterar o desenvolvimento do lado deles para começar a ouvir esses eventos novos que a gente tá  
**Marcelo Rodrigues (Marcelinho):** Então aí eles vão deixar de usar  
**Renato Filippelli:** criando.  
**Marcelo Rodrigues (Marcelinho):** também esses essas nomenclaturas aí, esses eventos. Eles vão parar também de ler step.  
**Renato Filippelli:** Bom,  
**Henrique Luiz Sousa:** Eh,  
**Renato Filippelli:** eles t que mudar o consumer do lado deles.  
**Marcelo Rodrigues (Marcelinho):** Isso é que é que meu ponto é mais na questão do rollout, porque essas coisas não vão acontecer ao mesmo tempo.  
**Henrique Luiz Sousa:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** A gente não consegue casar o deploy de todo mundo junto, né? Então vai ter um momento primeiro que vai novo autoect ou auto antigo vai entrar primeiro e a gente vai ter que conviver de forma separada. E acho que por isso é esse IF. Mas o ponto de Rick é muito bom também no outra questão da,  
**Henrique Luiz Sousa:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** pô, como é que a gente evita de ficar espalhando esse negócio? Vai que a gente esquece em algum ponto de colocar esse IF maroto lá dentro do produto. Aí ele comporta com um jeito antigo e não com jeito novo na nova estrutura.  
   
 

### 00:33:19

   
**Marcelo Rodrigues (Marcelinho):** Eu acho que é um bom ponto aqui, vou até anotar aqui pra gente levar nessa discussão aí também de cara é paliativo, beleza? E a gente leva esse paliativo paraa Láp. Eu acho que fica menos pior, que aí eu quero um produto novo, a gente cadastra de repente lá na LAP, que esse Autoe o cadastro fica centralizado na LAP, se ele já tá na estrutura nova ou não, sabe? De forma centralizada, tipo, já é já é já tá certificado que esse produto está na esteira nova, sim ou não? Basicamente isso. E aí fica centralizado na LAP. E aí os componentes de plataforma só olham esse parâmetro aí, se ele tá numa nova estrutura ou não. E acho que já resolve a outra conta aí de do if maroto aí de  
**Renato Filippelli:** Acho que a nova estrutura é tendo o contract ID,  
**Marcelo Rodrigues (Marcelinho):** produto.  
**Renato Filippelli:** né, o que a gente tá criando lá na lap.  
**Marcelo Rodrigues (Marcelinho):** Então, mas a gente só sabe no final, né? A gente não sabe no meio do caminho. Imagina que eu criei a LAP.  
   
 

### 00:34:13

   
**Marcelo Rodrigues (Marcelinho):** Eu quero saber já desde a criação da LAP. se esse cara tá na estrutura nova ou não, o orquestrador precisa se intrometer ou não. Ó, esse é um exemplo. O orquestrador tem um if lá também dentro dele. Tudo bem que o orquestrador tem um caso à parte, porque ele vai ter workflow dele, não vai ter como, né?  
**Renato Filippelli:** É, acho difícil ter saber isso antes. Aí a gente vai cair no mesmo cenário de rollout em algum  
**Natan Rodrigues De Oliveira:** Gente,  
**Renato Filippelli:** momento.  
**Natan Rodrigues De Oliveira:** só só um um questionamento aqui. Eh,  
**Marcelo Rodrigues (Marcelinho):** eh  
**Natan Rodrigues De Oliveira:** toda essa discussão é por conta do conflito de nome ou não?  
**Renato Filippelli:** Não,  
**Natan Rodrigues De Oliveira:** Não é só  
**Renato Filippelli:** não é. Um não precisa mais emitir evento na  
**Natan Rodrigues De Oliveira:** isso.  
**Renato Filippelli:** lapar emitindo evento na lap porque é o fluxo ativo ainda.  
**Natan Rodrigues De Oliveira:** Mas esse esse esse não precisa ele ele é obrigatório, porque uma coisa que eu pensei aqui foi a gente faz os dois para para todo mundo e quando ninguém mais tiver ouvindo os steps na lap a gente só remove do código.  
   
 

### 00:35:16

   
**Marcelo Rodrigues (Marcelinho):** Desde que não conflita o nome,  
**Natan Rodrigues De Oliveira:** Funciona desde que não confir o  
**Marcelo Rodrigues (Marcelinho):** né? É, é o caminho mais simples mesmo.  
**Natan Rodrigues De Oliveira:** nome.  
**Renato Filippelli:** É, tem que mudar o  
**Marcelo Rodrigues (Marcelinho):** É verdade.  
**Natan Rodrigues De Oliveira:** É. Ah,  
**Renato Filippelli:** nome.  
**Natan Rodrigues De Oliveira:** é de fato. Teria que mudar o nome quando for lá para pro orquestrador,  
**Marcelo Rodrigues (Marcelinho):** A gente coloca como premis.  
**Natan Rodrigues De Oliveira:** né?  
**Renato Filippelli:** Uhum. Ah, é uma boa  
**Marcelo Rodrigues (Marcelinho):** Sim,  
**Natan Rodrigues De Oliveira:** Podemos seguir assim  
**Renato Filippelli:** abordagem.  
**Marcelo Rodrigues (Marcelinho):** acho que sem prefito, combinado. Acho que fica melhor  
**Natan Rodrigues De Oliveira:** então?  
**Henrique Luiz Sousa:** Não quer, gente, porque ela quer quer.  
**Renato Filippelli:** Generation contact.  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Renato Filippelli:** Só inverter a ordem. Boa.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Renato Filippelli:** Muito bom. Passamos um pouco do horário. Que horas são? Sim, né?  
   
 

### 00:35:54

   
**Natan Rodrigues De Oliveira:** Não tinha.  
**Marcelo Rodrigues (Marcelinho):** Так,  
**Natan Rodrigues De Oliveira:** Fechou. Então,  
**Renato Filippelli:** Muito bom.  
**Natan Rodrigues De Oliveira:** gente,  
**Henrique Luiz Sousa:** Ô,  
**Renato Filippelli:** Você estou.  
**Henrique Luiz Sousa:** galera,  
**Renato Filippelli:** Vamos esquecer. Segunda-feira a gente volta, conversa tudo de novo.  
**Henrique Luiz Sousa:** valeu.  
**Natan Rodrigues De Oliveira:** valeu,  
**Henrique Luiz Sousa:** Tem um bopzinho para brincar ainda agora.  
**Natan Rodrigues De Oliveira:** gente.  
**Renato Filippelli:** Ah, boa sorte. Eu tô com saudade,  
**Natan Rodrigues De Oliveira:** Nossa,  
**Henrique Luiz Sousa:** Valeu, gente.  
**Renato Filippelli:** BOP. A última vez que eu falei isso sobrou pro  
**Henrique Luiz Sousa:** Tá,  
**Marcelo Rodrigues (Marcelinho):** ла.  
**Natan Rodrigues De Oliveira:** nossa,  
**Henrique Luiz Sousa:** tá com saudade. Tem,  
**Renato Filippelli:** Marcelinho.  
**Henrique Luiz Sousa:** é, é sobre contracts, cara. Cola lá na sala lá que você já mata  
**Natan Rodrigues De Oliveira:** put, não acredito.  
**Renato Filippelli:** Ó o galá.  
**Henrique Luiz Sousa:** agora.  
**Marcelo Rodrigues (Marcelinho):** Cara, cuidado com essa live do Renato aí que é complicada, cara. Só lasca a gente.  
   
 

### 00:36:24

   
**Henrique Luiz Sousa:** Tá  
**Marcelo Rodrigues (Marcelinho):** Ó, agora você já instalou aí,  
**Henrique Luiz Sousa:** doido.  
**Marcelo Rodrigues (Marcelinho):** ô Henrique, ó, o negócio lá do cloud lá, né? Ó, do AI Factory. Só rodar os comando agora aí,  
**Henrique Luiz Sousa:** Ah, cara,  
**Marcelo Rodrigues (Marcelinho):** Cloud.  
**Henrique Luiz Sousa:** aquilo lá tirou,  
**Marcelo Rodrigues (Marcelinho):** Fala  
**Henrique Luiz Sousa:** deletou tod todas as minhas configurações aqui do cloud MD,  
**Marcelo Rodrigues (Marcelinho):** p\*\*\*.  
**Henrique Luiz Sousa:** cara. Af,  
**Marcelo Rodrigues (Marcelinho):** Ai,  
**Henrique Luiz Sousa:** velho.  
**Marcelo Rodrigues (Marcelinho):** caramba.  
**Henrique Luiz Sousa:** Ah,  
**Renato Filippelli:** O cara falou aquilo ali depois  
**Henrique Luiz Sousa:** o o foi, ele só falou do backup depois, né?  
**Marcelo Rodrigues (Marcelinho):** É, então  
**Henrique Luiz Sousa:** A gente tava tava no step 3 já.  
**Natan Rodrigues De Oliveira:** falou depois.  
**Marcelo Rodrigues (Marcelinho):** também  
**Henrique Luiz Sousa:** O cara, você pode fazer backup também das suas configurações.  
**Marcelo Rodrigues (Marcelinho):** então mas que rodar isso antes. Foi assim  
**Henrique Luiz Sousa:** Errou o time,  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Henrique Luiz Sousa:** cara.  
**Renato Filippelli:** Valeu,  
**Henrique Luiz Sousa:** Então,  
**Renato Filippelli:** gente.  
**Henrique Luiz Sousa:** beleza, gente.  
**Renato Filippelli:** Ok.  
**Natan Rodrigues De Oliveira:** Pessoal,  
**Erika Miwa Takahama:** Valeu,  
**Marcelo Rodrigues (Marcelinho):** Valeu,  
**Erika Miwa Takahama:** pessoal. Yeah.  
**Marcelo Rodrigues (Marcelinho):** pessoal.  
**Natan Rodrigues De Oliveira:** tchau.  
**Renata Dias Batista:** É, gente.  
   
 

### A transcrição foi encerrada após 00:37:07

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr