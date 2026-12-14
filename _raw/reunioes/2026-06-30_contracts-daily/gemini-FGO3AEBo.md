# **ð Observações**  

 jun. 30, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MzBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?usp=drive_web&tab=t.hkbxmv1z3d3r) 

  
  

### **Resumo**

Reunião de alinhamento técnico focada na estabilidade da integração ClickSign e priorização urgente da CCB Mãe.  
  
**Status Integração ClickSign**  
Desenvolvedores avançaram na normalização de webhooks, correção da lógica de envelopes e na investigação de falhas de notificação. A equipe avalia adotar o padrão Outbox para aumentar a resiliência sistêmica.  
  
**Testes e Ajustes Técnicos**  
Testes de assinatura automática e refinanciamento consignado estão em andamento. Equipes discutem a separação de débitos no sistema para alinhar a política atual com a capacidade técnica da API.  
  
**Priorização CCB Mãe**  
A implementação da CCB Mãe foi definida como prioridade crítica para evitar multas contratuais. Equipe concentrará esforços nesta demanda, mantendo reuniões semanais para garantir o alinhamento de entregas.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Analisar Falha Notificação: Analisar problema onde o signatário não recebe a notificação na versão 3 durante testes com o garantidor.
  - \[Guilherme Malinski\] Solicitar Link Aplicativo: Solicitar a Erica o link do aplicativo que deve ser enviado após o sucesso do fluxo de assinatura.
  - \[Maicon Barbosa Fiuza\] Finalizar Testes Assinatura: Finalizar o teste da parte de tratamento de falhas na assinatura automática e enviar o pull request para revisão.
  - \[Guilherme Malinski\] Alinhar Estratégia Débitos: Alinhar com a Tati a estratégia para o suporte ao time do Zonato no ajuste dos débitos na API e definir o apoio do time.
  - \[Guilherme Malinski\] Agendar Reunião Semanal: Agendar reunião semanal para alinhar o status das entregas de migração de fluxo com os times envolvidos.

  
  

### **Detalhes**

  - **Normalização de Webhooks e Spikes**: Natan compartilhou o status do desenvolvimento de componentes e dos Pull Requests (PRs) para solucionar problemas nas assinaturas. Renato detalhou o estudo de uma "spike" para normalizar os webhooks, independentemente do canal, visando implementar um cache em nível de transação no ponto de entrada e garantir a execução correta das regras de negócio ([00:05:23](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.qxai5fa78vi1)) ([00:08:12](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.yngugsnp7vex)).
  - **Correção da Lógica de Envelopes na ClickSign V3**: Renata informou que corrigiu um erro na integração da ClickSign V3, onde o envelope era encerrado após o recebimento do primeiro evento de fechamento, sem verificar se todas as partes haviam assinado. A nova lógica garante que o status de todos os signatários seja validado antes de fechar o envelope ([00:06:20](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.nszwc2qhyf3w)).
  - **Análise de Duplicidade em Webhooks**: Renata e Renato discutiram a duplicidade de eventos chegando simultaneamente das versões V1 e V3. Renata está realizando uma conferência dos campos de ambos os webhooks para validar se contêm as mesmas informações, avaliando se é possível tratar ambos com um único endpoint, dado que o tratamento dos eventos difere entre as versões ([00:07:23](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.uvfelp16mcnu)) ([00:09:10](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.rp1igccc2kfi)).
  - **Falha de Notificação na ClickSign V3**: Natan relatou que, durante testes no módulo Garantidor, a versão V3 não enviou notificações para um dos signatários, apesar de o fluxo estar configurado para notificar todos. Natan criará um card para investigar este comportamento antes de finalizar o épico ([00:10:52](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.5kr49lwbfq3)).
  - **Resiliência com o Outbox Pattern**: Henrique sugeriu a adoção do "Outbox Pattern" para gerenciar a comunicação com o "banquinho" e melhorar a resiliência do sistema diante de falhas. Natan reconheceu a proposta, destacando que essa solução também auxiliaria a resolver desafios relacionados a transações distribuídas ([00:12:02](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.y853wkfmejfx)).
  - **Redirecionamento do Aplicativo**: O redirecionamento do aplicativo para o site da ClickSign está pendente de adaptações de conteúdo, que devem ser fornecidas por Erica. A equipe aguarda a liberação dessas atualizações para finalizar a tarefa ([00:13:09](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.5diwlqoegmxx)).
  - **Testes de Refinanciamento Consignado**: Natan aguarda a disponibilidade de massa de dados para realizar testes no pagamento automático de Q interno para refinanciamento de consignado. A entrega deste card é considerada o requisito final para concluir o épico, e Natan planeja intervir para criar a massa de dados caso a espera se prolongue ([00:14:07](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.483wr7p4jyby)).
  - **Testes de Assinatura Automática**: Maicon informou que está testando fluxos de assinatura automática no ambiente de staging. Um erro no mapeamento de um representante legal foi identificado e corrigido; Maicon está finalizando a última atividade de código e promoverá o card para validação em staging em breve ([00:16:03](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.ririvdzar8t3)).
  - **Ajustes de Débitos e Restruturação**: Guilherme abordou a necessidade da equipe de reestruturação de separar débitos (como multas, IPVA e licenciamento) no "banquinho". Embora a API (LAP) esteja tecnicamente preparada para receber os valores discriminados, a política atual do sistema ainda retorna apenas o valor total consolidado. A equipe alinhará com os responsáveis pela política para identificar como obter essa diferenciação ([00:18:03](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.h5yy7devgyga)) ([00:21:20](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.4pit0c7wf06y)).
  - **Priorização da CCB Mãe**: Renato enfatizou que a implementação da "CCB Mãe" é uma prioridade crítica para o negócio, visando evitar multas contratuais com a Master. O objetivo é começar a operar com esse fluxo no início de julho, exigindo foco e engajamento da equipe, independentemente das responsabilidades atuais, para garantir o cumprimento da meta estabelecida ([00:27:56](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.erqqmtv49f7b)).
  - **Estratégia de Priorização e Visibilidade**: A equipe discutiu o equilíbrio entre manter a estabilidade/resiliência do sistema (o que inclui apoiar a reestruturação e corrigir incidentes) e atender às prioridades de negócio como a CCB Mãe. Decidiu-se manter o foco nessas frentes prioritárias e evitar dispersar esforços em áreas menos críticas no momento. Para melhorar a visibilidade do progresso e alinhar as necessidades de suporte, Guilherme agendará uma reunião semanal de acompanhamento ([00:24:44](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.rnnlqish1r09)) ([00:30:13](https://docs.google.com/document/d/1lfmyLH_nAIkxgwPV3cZ46mKLL8PJzKS1yvBFGO3AEBo/edit?ouid=108913238464406425154#heading=h.m4yzqcs9xqyl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=bGXNB7XvuT8eMFAdt1LNDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 30, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:33**

  

**Renato Filippelli:** Hello.

**Maicon Barbosa Fiuza:** Hello. E aí, Renato?

**Renato Filippelli:** Belê,

**Maicon Barbosa Fiuza:** Beleza.

**Renato Filippelli:** mano. Eu marquei o an com você.

**Maicon Barbosa Fiuza:** Então ótimo que mandou mensagem aí eu falei assim:

**Renato Filippelli:** Não, não.

**Maicon Barbosa Fiuza:** "Ah, vou dar que tu puder eu posso

**Renato Filippelli:** Loucura. É, eu lembro de Eu falei correndo com o Natã, aí tá vindo a do Natã de novo. Eu falei: "Ué, cadê o do Mael?

**Renata Dias Batista:** Bom dia.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** bom dia.

**Natan Rodrigues De Oliveira:** Bom dia, gente.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Oh yeah.

**Renato Filippelli:** Precis

**Natan Rodrigues De Oliveira:** Ô gente, bora lá. 35 já.

**Renato Filippelli:** uma perra bomba, hein? Tô

**Natan Rodrigues De Oliveira:** Oi. Meu Deus.

**Maicon Barbosa Fiuza:** Vem aí, Так.

**Renato Filippelli:** brincando.

**Natan Rodrigues De Oliveira:** Ó, vou compartilhar a tela aqui. Tão vendo minha tela?

  
  

### **00:05:23**

  

**Renato Filippelli:** Sì.

**Maicon Barbosa Fiuza:** M. M.

**Renata Dias Batista:** Sim, sim.

**Natan Rodrigues De Oliveira:** Vamos lá. pequenas evoluções. Eh, tem um card aqui comigo. Esse aqui eu já abri há um tempo, né? Mas eu mandei pro pessoal de components. Acho que eles que vão eh continuar aí com um desenvolvimento de conflicts,

**Renato Filippelli:** Oh.

**Natan Rodrigues De Oliveira:** né, para solucionar o problema que a gente tá tendo com relação às assinaturas. Aí eu mandei o card e mandei o PR também, que eu tinha aberto ali, que faz um tempinho já. Eh, e aí, ô Renato, tem um contigo aqui e de potência click sign Hooks.

**Renato Filippelli:** Ah, eu tô dando uma olhada no nas documentações. A R me deu uma ajuda em alguns pontos. Ah, mas ainda eu tô fazendo o levantamento ali. Eu tô entendendo que a gente precisa normalizar ali, independente do canal que vem o web hook, ter um um e uns específico para executar a regra de negócio, mas ter o cash a nível de transação. É isso que eu tô estudando um pouquinho.

  
  

### **00:06:20**

  

**Natan Rodrigues De Oliveira:** Ja.

**Renato Filippelli:** É uma spike, tá? Isso aí faz sentido para vocês?

**Natan Rodrigues De Oliveira:** Verdade. Fechou, Renato.

**Renato Filippelli:** Desculpa.

**Natan Rodrigues De Oliveira:** Ah, sim. Para mim faz,

**Henrique Luiz Sousa:** Так.

**Renato Filippelli:** Beleza.

**Natan Rodrigues De Oliveira:** para mim faz. Eh, agora sobre Clix V3, Renata, tem um contigo em code review, mas acho que já subiu, né?

**Renata Dias Batista:** Uhum. já subiu. Eh, esse aí ele tava com com erro o jeito que a gente tava fechando o envelope.

**Natan Rodrigues De Oliveira:** Ой.

**Renata Dias Batista:** Então, a gente recebia um primeiro eh closet, né, do documento assinado e já fechava o envelope sem analisar se todo mundo já tinha assinado. Então, já corrigi aí, olha se todo mundo assinou para depois fechar o envelope.

**Natan Rodrigues De Oliveira:** Tá beleza. É, esse aqui eu posso arrastar, né,

**Renata Dias Batista:** Isso pode,

**Natan Rodrigues De Oliveira:** para Dan. Fechou.

**Renata Dias Batista:** pode ser.

**Natan Rodrigues De Oliveira:** E esse épico aqui podemos finalizar.

**Renata Dias Batista:** Eu tinha criado um card para olhar a questão de duplicação do do Hook, só que ele não tá aparecendo aí, não sei porquê.

  
  

### **00:07:23**

  

**Renata Dias Batista:** E aí eu não sei,

**Henrique Luiz Sousa:** Acho que ele deve estar em backlog,

**Renata Dias Batista:** eu acho que eu tinha movido ó para te para

**Henrique Luiz Sousa:** não? Ah, eita. É

**Renata Dias Batista:** duir.

**Natan Rodrigues De Oliveira:** Ah, não, esse aqui é que não aparece. Tem que ser development.

**Renata Dias Batista:** Hum.

**Henrique Luiz Sousa:** verdade.

**Natan Rodrigues De Oliveira:** Aí vai aparecer. Ah, tem um Não. Beleza. Comenta aí sobre o seu. Vou atualizar

**Renata Dias Batista:** Aí, eh, enquanto o Renato tá olhando a questão de de cash, eu tô olhando de novo o conteúdo do dos dois web hooks para poder morrer ali de certeza que são iguais mesmo,

**Natan Rodrigues De Oliveira:** aqui.

**Renata Dias Batista:** que tem só os campos que eu falei com ele. Então, é só mais uma conferência ali mesmo. E aí eu não sei se pode ficar lá em cima também como melhoria ou se fica com erro.

**Renato Filippelli:** Para mim é a mesma coisa que a gente tá

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** fazendo.

**Renata Dias Batista:** Então pode fechar esse, né? E aí eu atuo junto com você no outro.

  
  

### **00:08:12**

  

**Renata Dias Batista:** Coloca ali o que que eu as evidências que eu achar aqui.

**Renato Filippelli:** Ã, é, acho que sim. Ou continua só esse.

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** Mas e essa esse giro é novo ou já tava que eu não tinha visto

**Renata Dias Batista:** É, não,

**Renato Filippelli:** ele?

**Renata Dias Batista:** não foi

**Renato Filippelli:** Ah, tá.

**Renata Dias Batista:** novo.

**Renato Filippelli:** Mas aí é aí a gente faz, eu vou passando ali para você. Na verdade a Spike ainda não tem nada concreto, mas eh aí não sei se o Henrique pegou,

**Renata Dias Batista:** Uhum.

**Renato Filippelli:** mas eu eu tô puxando uma spike, Henrique, para entender ali a camada de web hooklix V1 V3. a gente criar uma camada de de indepotência no entry point direto antes de

**Renata Dias Batista:** Что?

**Renato Filippelli:** de trazer pra app e trazer processamentos

**Henrique Luiz Sousa:** Boa, boa. É,

**Renato Filippelli:** ali.

**Henrique Luiz Sousa:** a gente, como que a gente vai diferenciar o o que deveria estar no V1 e o que deveria estar no V3? Tem algum parâmetro, alguma coisa?

**Renato Filippelli:** A pergunta é

**Natan Rodrigues De Oliveira:** Угу.

**Renato Filippelli:** precisa?

  
  

### **00:09:10**

  

**Henrique Luiz Sousa:** Por que que a gente tem dois web hooks aí?

**Renato Filippelli:** A gente tem duas versões ativas,

**Henrique Luiz Sousa:** Aí é dúvida minha,

**Renato Filippelli:** né?

**Renata Dias Batista:** S.

**Henrique Luiz Sousa:** né? Isso.

**Renato Filippelli:** que a gente tem

**Henrique Luiz Sousa:** A gente tem duas versões ativas. É,

**Renato Filippelli:** ativas.

**Henrique Luiz Sousa:** aí no incidente a gente pegou que tá todos os eventos estava vindo nos dois. Então eu entendo que se a gente tem a necessidade dos dois web hooks é porque deveria direcionar um para um

**Renato Filippelli:** Uhum.

**Henrique Luiz Sousa:** fluxo e outro pro outro.

**Renata Dias Batista:** Então,

**Henrique Luiz Sousa:** E se hã fala aí para falar

**Renata Dias Batista:** eh eh é isso que eu tô olhando, porque como a gente tem, né, duas versões, o que ficou implícito ali e eu assumi que que fosse verdade,

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** seria o que eh a gente eh assinou na V1, vai na hook da V1 e o que a gente assinou na na V2, na na V3, enfim. Só que não é isso que acontece, tá chegando nos dois, os dois eventos, então por isso que tá duplicando. Então, nesse caso,

  
  

### **00:09:56**

  

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** olhando essa lógica, a gente precisaria só de um, porque um só já tá recebendo de todo mundo.

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** Só que o jeito de tratar o evento é diferente. Então, por exemplo, nessa questão de fechar o documento,

**Henrique Luiz Sousa:** Угуm.

**Renata Dias Batista:** na V1 a gente não tem envelope para fechar, na V3 a gente já tem. Então, a gente recebe um um evento só. Tem até alguns que mudaram de nome entre uma versão e outra, mas dá para usar ali, eh,

**Henrique Luiz Sousa:** Угу.

**Renata Dias Batista:** interceptar todo mundo junto. E, e aí, então é isso que eu tô olhando. Se a gente não precisaria mesmo só de um evento. E aí o que o Renato tá olhando, eu entendo que ficaria como, por exemplo, no caso de retry da Click, sabe? Mandar muito muitos casos, a gente estaria garantido nesse caso, mas não necessariamente porque tá duplicando os dois os dois eventos.

**Henrique Luiz Sousa:** É boa. É, é que eu eu misturei dois problemas e e perguntei, né, realmente o do Renato é aí da impotência para não ter pra gente não ter mais duplicidade.

  
  

### **00:10:52**

  

**Henrique Luiz Sousa:** Mas aí eu só tava com essa dúvida. A gente vai entendendo que precisa de um end point só. A gente vai precisar só entender para qual fluxo direcionar os eventos que chegam, né?

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** Boa.

**Renata Dias Batista:** Desculpa.

**Henrique Luiz Sousa:** Beleza.

**Natan Rodrigues De Oliveira:** Beleza. Tem um outro ponto aqui também,

**Henrique Luiz Sousa:** Legal.

**Natan Rodrigues De Oliveira:** ô Renata, quando eu tava testando o Garantidor com André Neri, a gente testou, a gente testou na em ambas as versões, né, V1 e V3. Na V1 tava dando tudo certo, mas na V3 eh, um signer não recebia a notificação, mesmo mandando para todos os signers ali. Acho que é importante a gente também passar por isso antes de fechar o épico. Eh, eu posso criar aqui um card para tu analisar depois.

**Renata Dias Batista:** Uhum. Pode, pode sim.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** Beleza.

**Renata Dias Batista:** Yeah.

**Natan Rodrigues De Oliveira:** Eu eu crio depois da dele aqui.

**Henrique Luiz Sousa:** Tem um tem um outro ponto que eu acho que é interessante também, pensando no incidente que aconteceu, eh a gente analisar se não valeria a pena a gente ter uma uma tabela de outbox, onde a gente gerencia o que tá acontecendo ali com os contratos na comunicação com o banquinho, né?

  
  

### **00:12:02**

  

**Henrique Luiz Sousa:** Tem um padrão de projeto Outbox pattern, né? que que exatamente para resolver esse tipo de de cenário. Acho que vale mais pra frente a gente pensar um pouquinho se seria aplicável e como que isso, se isso poderia nos ajudar com todas as os pontos que a gente tem de falha ali, né, na na comunicação. Kom.

**Natan Rodrigues De Oliveira:** Ô, legal. Se for seguir pelo Outbox, tem até um problema para resolver também, que é os comites, eh, transações distribuídas, né? A gente tem, a gente tem um problema com isso também. E aí o outbox resolveria, mas beleza, é um a gente pode discutir depois, né?

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Fechou.

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** Indo aqui para outras telas. Tá, tá, Dani.

**Renata Dias Batista:** Tá, esse aí tá finalizado. Eh, só que aí eu conversei com a Érica, ela ficou de me mandar um texto que vai precisar de adaptação e aí não vai est disponível por agora. Então, aí eu falei com ela que a gente fechava esse card porque, né, já foi entregue e aí a gente abre outro depois.

  
  

### **00:13:09**

  

**Renata Dias Batista:** Aí eu não sei se abrieria ali ou lá em cima lá em em ajustes.

**Henrique Luiz Sousa:** Acho que pode abrir aí dentro mesmo,

**Renata Dias Batista:** Então deixaria ela aberta,

**Henrique Luiz Sousa:** deixar agrupado no épico.

**Renata Dias Batista:** né?

**Henrique Luiz Sousa:** É,

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** mas aí já já vai ser

**Renata Dias Batista:** E aí eh, ela ficou de olhar semana passada e aí ele conversei com ela agora a pouco,

**Henrique Luiz Sousa:** aberto.

**Renata Dias Batista:** ela falou que vai tentar liberar o mais rápido possível pra gente poder finalizar isso aí, ajustar os última. E aí, Gui? Eh, fica faltando também acho que o link, né, do aplicativo que agora tá redirecionando direto pro site da da Clicks,

**Guilherme Malinski:** link do aplicativo.

**Renata Dias Batista:** é que na depois do sucesso lá a gente vai mandar para poder baixar, né, o aplicativo,

**Guilherme Malinski:** Ah, boa, verdade. Tá bom. Eu vou pedir paraa Erica aqui.

**Renata Dias Batista:** o redirecionamento é para ela também.

**Guilherme Malinski:** Legal. É, vou falar com ela.

**Renata Dias Batista:** Beleza.

**Natan Rodrigues De Oliveira:** Boa.

**Henrique Luiz Sousa:** Так.

**Renata Dias Batista:** E aí fica faltando só esses pontos aí que são é coisas a mais

  
  

### **00:14:07**

  

**Henrique Luiz Sousa:** Tá.

**Renata Dias Batista:** ali.

**Henrique Luiz Sousa:** E a e as telas então já já estão prontas. Poderiam começar, poderia a orquestração poderia ter já integração com elas.

**Renata Dias Batista:** Sim. Uhum. Pode sim.

**Henrique Luiz Sousa:** Boa boa.

**Natan Rodrigues De Oliveira:** Boa.

**Henrique Luiz Sousa:** Ah.

**Natan Rodrigues De Oliveira:** Vamos lá, então. Eh, outros segmentos. Eu tô fazendo, quer dizer, eu tô esperando uma massa aqui que eu pedi para consignado, eh, de um topup refim, de um refinanciamento de consignado, porque aí a gente vai conseguir testar a alteração que a gente fez pro pagamento automático de Q interno. Eh, mas tá demorando um pouquinho. Acho que eu vou acho que eu vou intervir ali e tentar criar o meu próprio. E aí, ô, ô, Renato, tu eu acho que tu tava lá, né, quando a gente construiu o refinanciamento. Como é que eu crio? Eh, eh,

**Henrique Luiz Sousa:** Так.

**Natan Rodrigues De Oliveira:** basta colocar o CPF de um contrato lá naquela ENV. Eh, só

**Renato Filippelli:** Cara, é bem chato você existir num consignado privado.

  
  

### **00:15:01**

  

**Natan Rodrigues De Oliveira:** isso.

**Renato Filippelli:** Ã, é bem manual, precisa acessar vários sistemas e na eu não sei se mudou esse fluxo. Eu iria com a ajuda de alguém de lá mesmo.

**Natan Rodrigues De Oliveira:** Tá, eu vou manter então. Beleza. Eh, mas assim, gente, depois que a gente testar o consignado, tudo isso tudo isso eh pode ser considerado como entregue, tá? eu vou colocar em produção, tal, e aí a gente garante que não vai afetar o fluxois. E aí a gente espera a galera do de auto equity fazer o teste deles, entendeu? E é isso, tá? Então assim, assim que o pessoal conseguir uma massa para mim, eu já consigo entregar isso aqui, tá? Aí eu tô na espera indo para um próximo épico aqui. Validação. Ah, não, esse aqui é backoffice. Deixa para depois. Q3. Assinatura automática,

**Maicon Barbosa Fiuza:** Boa, boa.

**Natan Rodrigues De Oliveira:** Michael.

**Maicon Barbosa Fiuza:** Tem dois ali em CL de review. Vou mandar ali no canal.

  
  

### **00:16:03**

  

**Maicon Barbosa Fiuza:** Per agora de manhã a Stagem. Peguei um errinho ali. Ontem tava testando com uma massa que o Igor fez. Aí voltou mapear um campo ali que mandava como representante legal para o SGM. Aí eu subir esse ajuste agora vou testar de novo em stagione. Aí enquanto isso eu tô deixando codando ali, que é a última atividade e mexe em código ali, né? Que é a parte de tratar as fá ali da sinfila automática. Aí a minha ideia é terminar esse teste agora ali dessa parte que tava dando erro ontem e consegui mandar esse que tá em stage validation ali em pré review, que é ele que tem a parte do contrat ali específica da cin

**Renato Filippelli:** Ja.

**Maicon Barbosa Fiuza:** automática.

**Natan Rodrigues De Oliveira:** Beleza. Só uma pergunta, esses que estão em code review, eles já tão eh com R aberto certinho pra gente revisar?

**Maicon Barbosa Fiuza:** Sim, eu vou mandar lá no É.

**Natan Rodrigues De Oliveira:** Ah, beleza. Você manda lá, a gente já fechou. Beleza,

**Maicon Barbosa Fiuza:** Uhum.

  
  

### **00:17:10**

  

**Natan Rodrigues De Oliveira:** gente, de board. É isso aí. Eu queria queria ver com vocês. Parece que vocês estão bem adiantados já, mas como eu tô esperando ali a massa de consignado, eh, talvez eu consiga dar alguma ajuda em algum lugar. Vocês estão precisando de de algum ponto, Renata? Michael, manda aí,

**Renato Filippelli:** quer falar primeiro, Gui.

**Guilherme Malinski:** Não,

**Natan Rodrigues De Oliveira:** Renato.

**Guilherme Malinski:** acho que pode falar aí. Era mais disso, sabe? Para ver o que que tá faltando ali ainda. O Natã, só para acho ficar um pouco mais claro aqui. Esse do cont outro segmento. Você tá esperando uma massa de consignado para testar esse fluxo de Q ali? Você tá falando?

**Natan Rodrigues De Oliveira:** Isso. de que inter em que é pagamento de Q

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** interno.

**Guilherme Malinski:** E o IK externo como que ele tá ali? Eu vi que tem um card aberto, se puder ir ali, ô Maicon, só para eu ver das tarefas que estão abertas

**Natan Rodrigues De Oliveira:** Não, eu eu que tô eh e que externo a gente não vai passar,

  
  

### **00:18:03**

  

**Guilherme Malinski:** ali.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** Tá te lembra aqui.

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** Tá beleza.

**Natan Rodrigues De Oliveira:** fechou.

**Guilherme Malinski:** E o de débitos lá a gente finalizou já também?

**Natan Rodrigues De Oliveira:** Sim,

**Guilherme Malinski:** Aquela parte que a gente precisava fazer,

**Natan Rodrigues De Oliveira:** tá tudo, tá tudo aqui dentro, tá?

**Guilherme Malinski:** tá? É a previsão da gente terminar o que tá aí é só é é de fato só a massa de consignado, testar e a gente libera esse cara aí,

**Natan Rodrigues De Oliveira:** Exatamente.

**Guilherme Malinski:** tá? Eh, tá bom. Eu Porque que que que tá acontecendo, tá? a Tát lá de reestruturação e reestruturação para Topap,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** ela tava pedindo uma ajuda pra gente sobre os débitos, porque eles vão ter que referenciar separados débitos na Lap mesmo, débito de multa e PVA e e o acho que é licenciamento do veículo, o que precisar quitar e vai precisar criar os campos lá no banquinho para poder receber esses débitos separados pros analistas conseguirem visualizar aquele paliativo que a gente tinha falado. falado de criar uma tarefa no backoffice pro analista olhar lá manual esse detalhamento não vai acontecer porque não dá para priorizar do lado deles, né?

  
  

### **00:19:16**

  

**Guilherme Malinski:** Só que a gente fez uma sugestão por conta que o acho que é o Zonato, Felipe Zonato, ele já era do banquinho, ele tem bastante contexto para mexer lá,

**Natan Rodrigues De Oliveira:** Ah.

**Guilherme Malinski:** né? E a gente fez essa sugestão para ver se eles conseguem fazer esse ajuste de esse inercurse lá no banquinho, né, para complementar esses novos campos pros débitos. E mas aí eu fiquei pensando, né, dado que a gente tá tá finalizando esse daqui, uma vez que a gente finaliza se a gente não consegue apoiar em alguma coisa lá. E queria até pedir uma ajuda pro Henrique para ver se ele acha que faz sentido também a gente meio que juntar força ali com o Zonato nesse ponto, porque eles ajudaram bastante a gente lá para outras coisas também, né, de orquestração, de crush que a gente tava fazendo aí, só pra gente fechar todo mundo junto essas esses empregáveis do Q2.

**Renato Filippelli:** Eu

**Henrique Luiz Sousa:** Boa. Eh, a gente ainda tem o a integração da nossa tela lá, né, no orquestrador inerce de e puxar. Qual qual que seria mais prioritário nesse momento?

**Guilherme Malinski:** até mesmo,

**Henrique Luiz Sousa:** Orquestrador ou no ou o banquinho?

  
  

### **00:20:23**

  

**Guilherme Malinski:** né? Eh,

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** acho que é banquinha,

**Guilherme Malinski:** tá.

**Renato Filippelli:** tá? Porque a do orquestrador entrega de fato pro cliente final não vai destravar nada, né? É só a migração da da arquitetura,

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** assinatura em tela,

**Guilherme Malinski:** vai ter assatura.

**Renato Filippelli:** certo?

**Guilherme Malinski:** É, vai ter assenatura em tela,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** mas ela não é um para pra quantidade de gente que vai chegar ali, é uma entrega não muito relevante mesmo, dado esses outros perfis. Aí dá para dar uma segurada nela pra gente migrar o controx ali pra primeira ou segunda

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** semana ali do próximo mês, né? Acho que é, eu concordo também, dá pra gente tentar ver ali, tá?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Eu falo com a com a Tati para ver se ela já falou com o Zonato e aí a gente vai vendo lá o que que dá para fazer para ajudar. Mas é é inercer-se mesmo lá no banquinho para esse fluxo. Aí teria um ajuste em contracts porque eles mandariam separado os débitos da LP e a gente teria que entender cada um separadamente para passar lá pros pros campos do banquinho, né?

  
  

### **00:21:20**

  

**Guilherme Malinski:** Então, teria esse esse ajustezinho, esse esse retrabalho ali pra gente fazer.

**Renato Filippelli:** Mas já tá sim, Gui.

**Guilherme Malinski:** É que hoje a gente só recebe o total lá,

**Renato Filippelli:** Tá,

**Guilherme Malinski:** a gente só repassa o total.

**Renato Filippelli:** não tem, tem o os tipos.

**Guilherme Malinski:** Total.

**Renato Filippelli:** O LAP eh débits, ele tem os tipos. Se é veículo, se é veículo, foi f\*\*\*, né? se é se é multas,

**Henrique Luiz Sousa:** muta,

**Guilherme Malinski:** Uma

**Renato Filippelli:** se é financiamento,

**Henrique Luiz Sousa:** tá? Então já tá preparado lá. Eles só precisam popular isso pra gente consumir e reenviar e repassar pro banquinho,

**Guilherme Malinski:** vez que,

**Henrique Luiz Sousa:** tá?

**Guilherme Malinski:** então, boa, uma dúvida, uma vez que eles populam separadamente lá multa e PVA, o licenciamento certinho na Lápia, a estrutura que a gente montou,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** Natã, uma vez que tem parâmetros lá no banquinho para receber esses valores, já vai funcionar?

**Natan Rodrigues De Oliveira:** Não, a gente teria porque assim, tudo que tudo que não é IQ, ou seja, os débitos veiculares, a gente manda como extra débits, né?

  
  

### **00:22:19**

  

**Natan Rodrigues De Oliveira:** A gente a gente faz a soma.

**Guilherme Malinski:** Certo.

**Natan Rodrigues De Oliveira:** E aí, como o banquinho vai receber separado, a gente teria que alterar aqui também.

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** É porque eles mandam total mesmo,

**Henrique Luiz Sousa:** o

**Guilherme Malinski:** Renato, hoje, entendeu? Eles estão mandando total de débitos. Eles não estão mandando separados lá na Lapi, porque a política não devolve eles separadamente hoje. Eles devolvem o valor total. Por isso que o Natã tá falando desse extra debits, né? Aí fica tudo nesse campo hoje.

**Henrique Luiz Sousa:** Вот.

**Renato Filippelli:** Eles, eu confundi esteira atual,

**Guilherme Malinski:** Restruturação e

**Renato Filippelli:** esteira nova, eles estão usando o conceito da lap de débitos quebrado.

**Guilherme Malinski:** estruturação.

**Renato Filippelli:** Já eles eles conseguem informar o tipo de débito. Não tem como eles informarem um total de débitos hoje. Hoje é separado já.

**Guilherme Malinski:** É estranho porque a gente teve a reunião com a TAT ontem, 5:30, e ela comentou que no momento a política não devolve o valor separado de débitos, apenas o total deles somados.

  
  

### **00:23:21**

  

**Guilherme Malinski:** Então a gente não sabe o que que é de multa, o que que é de IPVA, o que que é do licenciamento que tá vencido, a gente não sabe. Ela falou que hoje só retorna total. Eles têm, eles fizeram um ajuste lá para eh ter esses tipos separados e informar na Lap, mas hoje não tem não tem diferenciação lá pelo que ela falou com a gente, a gente eu sei também porque a política da Zi lá,

**Renato Filippelli:** Угу.

**Guilherme Malinski:** que é aonde eles estão puxando esse essa informação, ela não tem a regra para trazer separado mesmo. Aí não sei. Acho que eu preciso ver lá com o Zonato que que eles estão separando lá, só para não gerar confusão.

**Henrique Luiz Sousa:** né? Acho que a ide o ponto é a Lap está preparada para receber isso, mas a política ainda não retorna dessa forma. E aí eu lembro da Tati falar que elas estão investigando exatamente esse ponto, Gui,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** como que eles conseguem essa informação para trazer para lá?

**Guilherme Malinski:** Boa. É isso

**Henrique Luiz Sousa:** Boa. Eu tenho mais um ponto que que eu queria

**Guilherme Malinski:** mesmo.

**Henrique Luiz Sousa:** também falar antes da gente definir esse essa questão do inser, que é com relação à resiliência da de contracts, né, da de todos os pontos ali que a gente já comentou e o incidente que a gente teve.

  
  

### **00:24:44**

  

**Henrique Luiz Sousa:** O pessoal de componentes tá olhando para isso, mas eles, por exemplo, hoje já tiveram que parar para ir atender o o pessoal lá do banquinho. No dia 30, tem aquelas questões de fechamento deles lá e sempre tem algum problema. Então, hoje, por exemplo, Componentes não tá conseguindo olhar para nada disso. E aí eu queria trazer aqui para pr pro time também para ver que que vocês acham, se nós deveríamos priorizar do nosso lado, atuar em conjunto com eles já nessa nessa estabilização, né, da nossa aplicação, vamos chamar assim, né, ou se a gente prioriza os inerces, né, porque a gente tem tido bastante dor ali, né, bastante incid que tem acontecido. Acho que vale esse essa provocação

**Renato Filippelli:** Eh,

**Henrique Luiz Sousa:** também.

**Renato Filippelli:** eu acho que além desse no banquinho, a gente não tá no foco da CCB mãe na esteira antiga. Tem alguma coisa que a gente precisa ajudar o pessoal lá para eles usarem as nossas APIs?

**Guilherme Malinski:** Eh, o Natan, o da estrutura antiga, o Natã tá fazendo todos os testes junto com André Nell, tá? E aí é o que a gente falou para ele da última agenda,

**Renato Filippelli:** Isso.

  
  

### **00:26:04**

  

**Guilherme Malinski:** para ele direcionar os testes em staging pro fluxo de CCB mãe. Aí o Nat testa daqui, tá? Então, do lado, só para separar, do lado de antiga arquitetura, o André tá adaptando pros perpis novos chamarem as nossas APIs de contrax e começar a passar esses esses perfis para

**Renato Filippelli:** Eu acho que o foco deveria ser esse.

**Guilherme Malinski:** cá.

**Renato Filippelli:** Tá ali. Oi,

**Guilherme Malinski:** O Natan tá focando nisso, tá? Renato, ele tá e essas adaptações que ele tá fazendo,

**Renato Filippelli:** Henrique.

**Guilherme Malinski:** que ele fez já também serviu. E inclusive esse card que ele tá, que ele anotou agora de pouco do garantidor aí na tela, é justamente esse teste que ele tá fazendo com o André, tá? Ele adapta a superfície, o André tá testando, passar para cá, ele vai acompanhando ali para ver se precisa de ajuste, tá? O que ele tá mais dando problema é o garantidor ali que não tá chegando o a notificação pro signatário assinar, ele tá acompanhando, tá? Acho que é é o foco também.

**Henrique Luiz Sousa:** É que o nosso lado a gente concluiu, né?

  
  

### **00:27:01**

  

**Henrique Luiz Sousa:** Aí o André tá fazendo do lado de alto e agora a gente tá apoiando nas validações,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** mas pelo que eu entendi, a gente não tem ação de cá mais,

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** é isso que eu acho ruim. Eu acho que como Creditas a gente deveria estar focado nas entregas e o que que a gente puder ajudar de fato ser mais ativo,

**Henrique Luiz Sousa:** Угуm.

**Renato Filippelli:** sabe? E sentar do lado da mão mesmo, não quer testar, me dá aqui que eu testo minha visão, tá gente? Vai, a gente vai acabar sendo cobrado por isso. E como acreditas de novo, né? Então eu acho que é bom a gente ter o foco no que a gente precisa entregar de fato e e colocar à disposição e ser mais ativo nessas eh independente de time, sabe?

**Guilherme Malinski:** Não. Sim. Aí eu não sei, ô Renato, porque eu eu acho que tá a gente tá muito muito próximo do André, tá? Acho que o Natã pode até complementar, mas eu falo com o André quase todo dia, ele me manda alguma pergunta aqui e tal, eu vou alinhando como que vai ser o fluxo com ele.

  
  

### **00:27:56**

  

**Guilherme Malinski:** Ele tá desenvolvendo a parte dele, que é justamente chamar as nossas APIs e a gente apoia ele sempre que precisa aqui, tá? A gente tá extremamente focado nesse ponto da dele migrar lá para cá, tá? Não sei.

**Renato Filippelli:** Aí só tá só trazendo a necessidade eh da CCB CCB mãe, né? é uma coisa um pouco maior. A gente tem um um acordo com a Master por conta do do cartão de benefícios a gente não ter tido um histórico de conversão boa. A gente acredita pagar uma multa milionária para masters. Só que foi feito um acordo que se a gente começar a operar com CCB mãe, a gente consegue eleger o cliente a ser um contrato através de uma flag, né? Possibilita isso. Então a a meta, acreditas, é no começo de julho começar a operar com o percentual de CCB mães por conta desse dessa questão de negócio. Então acho que é é bom a gente ter isso em mente, né? que não é só CCB ban CCB bem, é alguma coisa, cara, vai vir de top down e por fez e porque não fez, o que poderia ter feito para ter acontecido, sabe? Eu sei que não é uma responsabilidade 100% de contracts, mas a gente tem que estar engajado nisso.

  
  

### **00:29:11**

  

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** A gente depende dos times.

**Henrique Luiz Sousa:** Acho que o engajamento tá rolando, não tá rolando a visibilidade, talvez, viu, ô Renato, mas eh acho que um bom ponto fazer um checkpoint com eles se a gente pode ajudar em alguma coisa do que eles estão fazendo. Eh, eu entendo que a gente tá tá sim acompanhando a entrega, talvez não esteja visível para todo

**Renato Filippelli:** Bom,

**Henrique Luiz Sousa:** mundo.

**Renato Filippelli:** aí tem essa questão do CCB mãe, aí tem a questão do eh enresso os nomes. é estruração e reestruturação,

**Henrique Luiz Sousa:** Estruturação e e reestrutação. É

**Renato Filippelli:** para mim seria prioridade também ajudá-los contracts nessa parte. E cara, incidente,

**Henrique Luiz Sousa:** boa.

**Renato Filippelli:** querendo ou não, eh, a gente sabe mais ou menos quando acontece. Então, a gente tem até a próxima jornada de competência lá que é dia 20 do mês que vem.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Eh, eu por enquanto eu não vejo a gente conseguir ajudar o, eu não colocaria esforço para ajudar a galera lá.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Ficaria um pouco mais de olho nas nos alertas que rolam no canal, né?

  
  

### **00:30:13**

  

**Renato Filippelli:** Mas eu não despriorizaria o nosso tema por conta disso, a não ser que aconteça alguma coisa. Espero que não. 1 2

**Henrique Luiz Sousa:** Boa. Concordo. Acho que a gente segue então dessa maneira. Vamos olhar pros pros dois temas aí, né? Estruturação e reestruturação, winerce no banquinho e seguir ajudando ali o pessoal da que tá migrando o fluxo antigo para cá.

**Guilherme Malinski:** Acho que para ajudar nessa visibilidade, eu tô marcando aqui agora um uma agenda semanal aqui, acho que acho que duas

**Renato Filippelli:** Cara, não, mas tipo, não é, não sou eu que preciso ficar sabendo, mas é uma coisa que eu sinto falta de visão,

**Henrique Luiz Sousa:** Угуm.

**Renato Filippelli:** mas se está claro para todos, está de acordo com que acreditas espera, né, de final do mês, tudo bem, tá, Gui e Henrique. Eh,

**Guilherme Malinski:** Ja.

**Renato Filippelli:** só que para mim essa visão não aí eu não sei o quanto eu posso ajudar ou quanto precisa de ajuda ou não, sabe? Talvez alguma coisa mais assim que dessa comunicação se já rola. Tudo bem, mas o que o que eu enxergo na maioria das casas é que chega perto a gente enxerga que o buraco é mais embaixo.

  
  

### **00:31:17**

  

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** É mais isso que eu queria evitar, sabe?

**Henrique Luiz Sousa:** boa.

**Renato Filippelli:** Não.

**Guilherme Malinski:** Sì.

**Henrique Luiz Sousa:** Eu eu acho que pros próximos casos vale sempre a gente pensar em ter um canal onde todo mundo pode acompanhar ali o que tá rolando, né? ao invés de usar DM, a gente ou ter um canal específico para isso ou usar definir um uma forma pública, né, para comunicação e alinhamento.

**Renato Filippelli:** E por exemplo, CCB mãe é uma coisa que interessa mais em teoria a gente,

**Henrique Luiz Sousa:** Что?

**Renato Filippelli:** né? Então talvez se a gente não tá conseguindo ter engajamento da galera é compartilhar isso, galera. Eh, esse fluxo ainda não foi. Vocês precisam de innerce, que é uma ajuda, pra gente conseguir ter esse entregável. Eh, a nível acreditos. Parei de causar.

**Guilherme Malinski:** Não, de boa. Mas de qualquer forma eu marquei amanhã, tá? Só para acho que tem um fórum ali para ficar salvo ali também o status que o André vai passar, que o Natan vai comentar, tá apoiando e se precisa de alguma coisa, tá? Mas eu, enfim, é só para ficar ali centralizado também na

  
  

### **00:32:27**

  

**Henrique Luiz Sousa:** Ô Gui,

**Guilherme Malinski:** tá que hora

**Henrique Luiz Sousa:** você consegue marcar um pouquinho mais tarde? Cara, das duas paraa frente para mim ficar,

**Guilherme Malinski:** se

**Henrique Luiz Sousa:** apesar que tá das duas às três, sei lá, entre as duas e três.

**Renato Filippelli:** E não me apega na minha agenda não, mano.

**Guilherme Malinski:** tem uma das duas as 12,50 aqui ainda.

**Henrique Luiz Sousa:** Hã,

**Guilherme Malinski:** Você vai entrar das duas às 2:50,

**Henrique Luiz Sousa:** não, não,

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** esse é um é um um tempinho que eu separei para foco,

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** mas pode jogar em cima dele aí que não tem problema não.

**Guilherme Malinski:** Boa. Deixa aqui beleza.

**Natan Rodrigues De Oliveira:** Beleza, gente,

**Guilherme Malinski:** Valeu,

**Renato Filippelli:** Vamos.

**Guilherme Malinski:** galera.

**Natan Rodrigues De Oliveira:** só para rapidão,

**Guilherme Malinski:** Fala

**Natan Rodrigues De Oliveira:** rapidão, só para entender.

**Guilherme Malinski:** aí,

**Natan Rodrigues De Oliveira:** Eh,

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** sobre a questão do innerce banquinho, eu falo então com o Zonato porque ele já tem histórias.

  
  

### **00:33:20**

  

**Guilherme Malinski:** não, eu falo,

**Natan Rodrigues De Oliveira:** Fala,

**Guilherme Malinski:** eu falo aqui para ver com a Tati lá o que que ela quer alinhar primeiro de estratégia para ver se a gente pode apoiar aqui,

**Natan Rodrigues De Oliveira:** beleza. Ah, tá, tá.

**Guilherme Malinski:** tá? Porque ela tava pensando em outro fluxo paliativo. Eu quero ver o que que ela quer fazer e se a gente pode apoiar aqui, tá? que você tá finalizando essas tarefas ali, uma vez que termina a gente consegue liberar um apoio lá pro Zonato, mas eu só vou alinhar com ela primeiro. Por enquanto você foca no que você tá fazendo mesmo e e aí eu vou vendo lá com o Felipe e com a Tati esse esse ponto aí, tá? Aí eu alinho com você até amanhã, certinho?

**Natan Rodrigues De Oliveira:** Fechou. Beleza, valeu gente.

**Henrique Luiz Sousa:** Valeu,

**Renato Filippelli:** Valeu.

**Henrique Luiz Sousa:** pessoal.

**Guilherme Malinski:** Valeu, valeu.

**Natan Rodrigues De Oliveira:** Vamos. Falou.

**Maicon Barbosa Fiuza:** Evo.

**Renato Filippelli:** Oi. Você ficou,

**Renata Dias Batista:** Oi. Demorei

**Renato Filippelli:** acho que o nosso card até é de fato diferente,

**Renata Dias Batista:** ali.

**Renato Filippelli:** né? N, você tá me focado ali no contrato e próximos fluxos. Aí a gente se junta nas ideias depois.

**Renata Dias Batista:** Tá beleza. Até mais. M.

  
  

### **A transcrição foi encerrada após 00:34:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr