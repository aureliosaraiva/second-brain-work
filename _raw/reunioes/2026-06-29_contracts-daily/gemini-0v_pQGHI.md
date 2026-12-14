# **ð Observações**  

 jun. 29, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA2MjlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?usp=drive_web&tab=t.3ccjd359upoh) 

  
  

### **Resumo**

Revisão técnica de incidentes e definição do foco estratégico para entregas trimestrais de sistemas e pagamentos.  
  
**Análise de incidentes técnicos**  
A equipe revisou erros de web hook e falhas de sistema causadas pelo processamento de eventos no Kafka. Identificou-se a necessidade de maior resiliência e implementação de mecanismos de idempotência.  
  
**Otimização de processos sistêmicos**  
Propôs-se a transição de identificadores de documentos em vez de arquivos completos para reduzir erros. Também foram discutidas melhorias estruturais no uso de filas e índices de banco.  
  
**Decisão estratégica trimestral**  
Decidiu-se manter o foco nas entregas prioritárias do trimestre, enquanto a equipe responsável lidera a investigação da causa raiz dos problemas históricos de processamento.

  
  

### **Próximas etapas**

  - \[Henrique Luiz Sousa, Natan Rodrigues De Oliveira\] Agendar Reunião: Repassar o contexto dos incidentes de assinatura e discutir uma solução definitiva com o time de componentes.
  - \[Renata Dias Batista, Maicon Barbosa Fiuza\] Validar Flag V3: Verificar se a flag da V3 pode ser ligada e validar o fluxo de assinatura automática e em tela com a V1.
  - \[Maicon Barbosa Fiuza\] Ajustar Assinatura: Ajustar o template para incluir a variável de aniversário e finalizar o tratamento de falhas no recebimento da assinatura automática.

  
  

### **Detalhes**

  - **Abertura e Conversa Informal**: A reunião teve início com interações informais entre Guilherme Malinski, Renato Filippelli, Renata Dias Batista, Maicon Barbosa Fiuza, Ronaldo Dias e Henrique Luiz Sousa, abordando temas de trabalho e previsões para a Copa do Mundo ([00:01:05](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.i21noqnsac9r)).
  - **Agradecimentos pelo Suporte no Incidente**: Ronaldo Dias expressou gratidão a Natan Rodrigues De Oliveira pela assistência prestada durante um momento crítico relacionado aos benefícios no final de semana ([00:03:52](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.77eqzlcbk78y)). Ronaldo Dias enfatizou a importância do descanso de Natan Rodrigues De Oliveira, sugerindo o aproveitamento de folgas em feriados próximos, como o dia 10 ([00:04:57](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.myyqnb7ylyqv)).
  - **Planejamento de Pós-Mortem e Transição**: Renato Filippelli e Henrique Luiz Sousa destacaram a necessidade de realizar uma agenda de acompanhamento com a equipe de componentes para revisar o incidente ocorrido. Foi ressaltada a importância de compartilhar conhecimento técnico antes das férias de Natan Rodrigues De Oliveira, previstas para iniciar no dia 13 ([00:06:02](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.lhbyrmw5n6ht)).
  - **Atualização sobre Assinaturas e Erro 401**: Maicon Barbosa Fiuza e Renata Dias Batista atualizaram o status sobre o cartão de assinatura e a correção do erro 401 que ocorria no web hook ([00:07:02](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.ss7nv79h87bp)). Renata Dias Batista mencionou que o erro foi corrigido e o item está em fase de revisão com a equipe ([00:08:25](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.5a8emha8q3sy)).
  - **Gerenciamento de Eventos e Web Hooks**: Henrique Luiz Sousa abordou o problema de duplicação de eventos nos web hooks V1 e V3, informando que o V3 foi desativado para eliminar o impacto no sistema do banco. A equipe planeja discutir a reestruturação e a diferenciação desses eventos posteriormente ([00:08:25](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.5a8emha8q3sy)).
  - **Status de Implementação de Pagamentos e Assinaturas Automáticas**: Natan Rodrigues De Oliveira informou sobre o andamento das implementações para pagamento de IQ e a criação de novas validações para testes em staging ([00:09:45](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.jz8wknipbzqt)). Maicon Barbosa Fiuza complementou sobre o progresso na assinatura automática em contratos, mencionando ajustes em variáveis de data de nascimento e o tratamento de falhas ([00:10:54](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.fuxd20uug4tb)).
  - **Análise Técnica das Falhas de Sistema**: Natan Rodrigues De Oliveira apresentou uma análise técnica sobre as falhas, identificando a falta de Dead Letter Topics (DLT) ou SQS no Kafka, o que causa acúmulo de erros e abertura de circuit breaker ([00:13:34](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.60ridhdgdpfg)). A equipe discutiu a necessidade de separar o fluxo de processamento de assinatura para aumentar a resiliência ([00:14:39](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.z5rtcobgq3bd)).
  - **Proposta de Melhoria Estrutural e Eficiência de Banco de Dados**: Natan Rodrigues De Oliveira propôs, além de melhorias no SQS e índices de banco de dados, alterar a forma como os documentos assinados são processados ([00:14:39](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.z5rtcobgq3bd)). A sugestão envolve transitar apenas o identificador do documento (Doc ID) em vez de trafegar o arquivo completo via HTTP, visando reduzir erros e melhorar a eficiência ([00:15:43](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.s25zon3sn1f)).
  - **Necessidade de Idempotência e Investigação de Causa Raiz**: Henrique Luiz Sousa reforçou a necessidade de implementar um mecanismo de idempotência para tratar eventos duplicados, evitando requisições múltiplas ao banco ([00:16:49](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.er9epozgzmaw)). A equipe confirmou que Gabriel, da equipe de componentes, está conduzindo a análise de causa raiz ([00:18:46](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.x4ftsi5sulyk)) ([00:24:20](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.lqh1qbtxnu85)).
  - **Contexto Histórico e Impacto nos Negócios**: O grupo discutiu que o problema de contratos não processados é histórico e foi agravado pelo volume elevado decorrente da liberação de dados prévios ([00:19:44](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.hvo5diklq2p6)). Natan Rodrigues De Oliveira alertou para o risco de timeout e a perda de competitividade no crédito consignado, caso a resposta não seja ágil frente aos concorrentes ([00:23:06](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.jhkn6gv9c1sj)).
  - **Decisão Estratégica sobre o Caso**: Ronaldo Dias e a equipe decidiram manter o foco das entregas prioritárias do trimestre, enquanto a equipe de componentes lidera a análise de causa raiz do incidente. Natan Rodrigues De Oliveira e a equipe se comprometeram a oferecer apoio conforme necessário, ressaltando que o problema parece estar sob controle momentaneamente ([00:25:16](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.wq3ufptkna32)).
  - **Verificação de Flag V3**: Para finalizar, Natan Rodrigues De Oliveira solicitou que Renata Dias Batista e Maicon Barbosa Fiuza verifiquem o estado da flag V3, que estava desativada, para realizar testes no fluxo de assinatura ([00:26:21](https://docs.google.com/document/d/1goB_Gm646IpXV3LQxCKIZF2Sy33b1r7_p9b0v_pQGHI/edit?ouid=108913238464406425154#heading=h.597easq22kz8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-_Mip8-GmEu-UzNTyXnHDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 29, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:05**

  

**Guilherme Malinski:** Fala, Renato. Beleza,

**Renato Filippelli:** Beleza.

**Guilherme Malinski:** bom,

**Renato Filippelli:** Você

**Guilherme Malinski:** mano. Como que é o nome lá da do da lap lá que vocês dão? Vocês dão um nome diferente, vocês não falam lap, né? Vocês falam auto equity. Que como que é,

**Renato Filippelli:** não fez sentido que você falou não, mano. Desculpa, me explica mais.

**Guilherme Malinski:** mano? Vocês falam que precisa, por exemplo,

**Renata Dias Batista:** Ja.

**Guilherme Malinski:** quando a gente estava falando da renda confirmada, você me falou certinho o nome do da onde tinha que salvar a renda confirmada lá.

**Renata Dias Batista:** Sim.

**Guilherme Malinski:** Não,

**Renato Filippelli:** Perso na application para salvar a

**Guilherme Malinski:** person tem mais um outro lugar.

**Renato Filippelli:** versão, a versão de

**Guilherme Malinski:** Esse,

**Renato Filippelli:** perso.

**Guilherme Malinski:** tá? Era isso aí, só valeu.

**Maicon Barbosa Fiuza:** Bom dia,

**Ronaldo Dias:** Bom dia,

**Guilherme Malinski:** E aí,

**Maicon Barbosa Fiuza:** gente.

**Guilherme Malinski:** beleza?

**Ronaldo Dias:** turma.

**Renato Filippelli:** Boa.

  
  

### **00:01:59**

  

**Renata Dias Batista:** Bom dia, pessoal.

**Guilherme Malinski:** Vamos ou não?

**Renata Dias Batista:** M.

**Maicon Barbosa Fiuza:** Tudo bom?

**Ronaldo Dias:** B. Ja.

**Renato Filippelli:** по

**Henrique Luiz Sousa:** E aí, gente? Bom

**Renato Filippelli:** Bom

**Henrique Luiz Sousa:** dia.

**Maicon Barbosa Fiuza:** Bom dia,

**Guilherme Malinski:** Bom dia, Henrique.

**Renato Filippelli:** dia.

**Guilherme Malinski:** Beleza.

**Maicon Barbosa Fiuza:** Ja.

**Ronaldo Dias:** Bira.

**Guilherme Malinski:** Será que sai um 2 a 1 Brasil hoje?

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Tem que sair, né? Pelo amor de Deus.

**Renato Filippelli:** 2 a um.

**Ronaldo Dias:** Ah,

**Renato Filippelli:** Por que 2

**Guilherme Malinski:** Ô,

**Ronaldo Dias:** a 0, cara.

**Guilherme Malinski:** melhor.

**Ronaldo Dias:** Se é para sonhar,

**Renato Filippelli:** a?

**Guilherme Malinski:** Ô louco, melhor Japão da história.

**Ronaldo Dias:** é um sonhar direito.

**Guilherme Malinski:** Tem que ir com calma, tem que ir na humildade, né? para Deus abençoando,

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** senãoente.

**Ronaldo Dias:** mais dois.

**Henrique Luiz Sousa:** Eu tô apostando em 1 a 0 no fim do jogo,

**Guilherme Malinski:** Aí, ó,

  
  

### **00:03:14**

  

**Henrique Luiz Sousa:** hein.

**Ronaldo Dias:** Ó,

**Guilherme Malinski:** tá vendo?

**Ronaldo Dias:** Henrique quer fazer nós sofrer, mano.

**Guilherme Malinski:** Ah,

**Ronaldo Dias:** Quer ver quase nós ali no desespero do do pênalti,

**Guilherme Malinski:** esse Japão tá perigoso.

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** cara. Que terror.

**Henrique Luiz Sousa:** e ainda falo que vai ser o menino Nei que vai fazer o gol,

**Guilherme Malinski:** Esse Japão tá perigoso.

**Henrique Luiz Sousa:** hein?

**Guilherme Malinski:** Olha,

**Ronaldo Dias:** Olha.

**Guilherme Malinski:** pior que no dia que ele entrou, ele tava fazendo uns pass muito bonito, né, cara? No dia que o menino nem jogou aquele minutinho lá, tava jogando muito, né?

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Já muita visão de jogo. Ah, esse Japão tá complicado, hein, mano? Tô com medo, hein? Falar bem a verdade aí.

**Ronaldo Dias:** É,

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** no amistoso nós tomou uma,

**Guilherme Malinski:** Futebol que eles apresentaram é. E na Holanda lá eles jogaram muito,

**Ronaldo Dias:** né?

**Guilherme Malinski:** hein, mano. Contra Holando. Você é louco.

**Ronaldo Dias:** Ah,

  
  

### **00:03:52**

  

**Guilherme Malinski:** Perigosíssimo.

**Ronaldo Dias:** mas vamos ter fé aí, né, cara? Vamos torcer,

**Guilherme Malinski:** Então, 2 a um Brasil, pô.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Mas um para eles, dois para nós, né? Só para ficar meio equilibrado, pô.

**Ronaldo Dias:** Ai,

**Guilherme Malinski:** Boa noite,

**Ronaldo Dias:** ai. Bom dia, pô. Aproveitar Natã entrou aqui para fazer meu agradecimento, tá? Eu tô agradecendo todas as deles aqui. O Renato e o Henrique já não vou nem agradecer de novo porque ele já é terceira dele. Que que eu que eu entro agradecendo alguém? O Renato acho que já ouviu também. Então, só para agradecer, hein, mano. A gente teve um momento crítico aí na na sexta e no sábado aí e o Natan fez a boa aí com a gente, ajudou eh no no BOP aí que tem rolou benefícios. Eh, acho que rolou um monte de treta em benefícios aí com depois da volta do freeze. Não foi só nossa aqui, não. Teve mais coisas aí, então tinha uma galera atuando e foi importante ali para pra BU se restabelecer rápido, voltar ao normal com com pouco impacto, tá? Então, valeu aí pela força, mano.

  
  

### **00:04:57**

  

**Ronaldo Dias:** E não se esqueça de pegar o seu descansinho merecido aí em algum momento, tá? Eh, se quiser aproveitar esticar no jogo aqui ou então sei lá, dia 10 tem o feriado, dia 9 é feriado, né? Dia 10 tem a emenda do feriado. Se quiser folgar na emenda, se quiser outro dia, não deixa, não deixa a gente dar uma descansada aí, não. Belê?

**Natan Rodrigues De Oliveira:** Fechou. Valeu, Ronaldo. Valeu, pessoal.

**Ronaldo Dias:** E valeu pela força aí, tá? Acho que se os gente os demais, se alguém entrou, eu não, não, eu não tava no BOP, eu tava no aniversário no extremo da zona leste até eu chegar em casa. Então, se alguém mais entrou, eu fiquei sabendo de vocês, tá? Então, meus agradecimentos foi para que eu fiquei sabendo aí, mas a gente também não acionou o time todo porque não fazia sentido tirar todo mundo da cama ali, tá? Acho que tava sob controle com com quem tava atuando. Tá bom? Espero que não tenha oportunidades para chamar os outros,

**Henrique Luiz Sousa:** Ой.

**Ronaldo Dias:** mas se precisar a gente pede socorro também, tá? Espero não precisar.

  
  

### **00:06:02**

  

**Renato Filippelli:** Bom,

**Ronaldo Dias:** Boa.

**Renato Filippelli:** acho que não sei se vale a pena na pós dele, só dar um overview do que rolou também. Acho que pelo ou assim que mas fica uma dica aí para todos ficarem sabendo. Aí eu ia direcionar pro Nat porque ele que tem o contexto do problema aí o poo que foi feito.

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** Mas vamos deixar para

**Henrique Luiz Sousa:** eu eu acho importante,

**Natan Rodrigues De Oliveira:** Pode falar

**Renato Filippelli:** lá.

**Henrique Luiz Sousa:** acho importante a gente puxar uma uma agenda ali e dar uma repassada.

**Natan Rodrigues De Oliveira:** sim.

**Henrique Luiz Sousa:** Até porque o Natan vai sair de férias acho que daqui a duas semanas, né, da do dia 13. E e é importante a gente ter mais pessoas com com contexto aí,

**Natan Rodrigues De Oliveira:** Seleza.

**Henrique Luiz Sousa:** com conhecimento necessário para ajudar nas análises, né? A gente espera resolver tudo antes, mas eh é bom ficar sob alerta.

**Ronaldo Dias:** sempre pode acontecer, né? É que nem a gente tem seguro para não usar.

**Natan Rodrigues De Oliveira:** Podemos puxar sim.

**Ronaldo Dias:** M.

**Natan Rodrigues De Oliveira:** Sim. E assim, eh eh para além do repasse também, eu acho importante a gente falar sobre um fix mais definitivo ali, né?

  
  

### **00:07:02**

  

**Natan Rodrigues De Oliveira:** A gente pode usar essa agenda também com pessoal de components.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Beleza, fechou,

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** gente. Alguém pode compartilhar aí, por favor?

**Maicon Barbosa Fiuza:** Posso mandar aqui? Começar aqui no pequenas evoluções. Esse daqui acho que tá legado, né? Tá.

**Natan Rodrigues De Oliveira:** Boa. Inclusive, pessoal, esse é um card, é um dos cards eh que resolve ali o nosso problema de assinatura, tá? Eu tinha criado ele há muito tempo, tinha puxado aqui uma solução, tá? uma work tree aqui e aí eu posso repassar pro pessoal de components ali, caso eles eh realmente vão engajar aí numa solução mais definitiva, tá? Ah.

**Maicon Barbosa Fiuza:** Beleza, mano. Tem Wframe, tem um induin com a Renata.

**Renata Dias Batista:** Esse aí a gente resolveu o erro lá do 401 que tava dando no web hook e agora eu recebi ali outro e-mail. não deve ter recebido ali, que tá dando problema com aquele evento ali. E aí eu tô dando uma olhadinha de como corrigir ele.

  
  

### **00:08:25**

  

**Henrique Luiz Sousa:** O EB Hook, não sei se você já chegou a alinhar com a com a R ou Natan, mas a gente mexeu lá no Hook, né, do V3 por conta do incidente. A gente percebeu que tava duplicando os eventos. Então, tanto no web hook do V1 quanto do V3, esses eventos estavam chegando e aí nós desativamos o do V3, o os eventos que chegavam para eh tentar eliminar ali e sanar o problema que tava acontecendo do lado do banquinho. Aí acho que vale depois a gente bater um papo e entender melhor como que a gente reestrutura isso,

**Renata Dias Batista:** Угу.

**Henrique Luiz Sousa:** uma vez que os eventos já estão chegando duplicados. Será que a gente, como que a gente diferencia eles e trata do nosso lado, né?

**Maicon Barbosa Fiuza:** Beleza. A tela de assinator. Acho que tem um encode review com a R.

**Renata Dias Batista:** É isso aí. Eh, ele não tá querendo passar ali no no PR, ele tá bloqueado por causa dos testes. Aí eu já corrigi algumas vezes ainda tá tá dando problema lá, mas é só isso mesmo que tá faltando. Então, já conversei com a Érica, eh mostrei as telas, então esse aí já tá eh quase liberado mesmo.

  
  

### **00:09:45**

  

**Maicon Barbosa Fiuza:** Boa. Outros segmentos. Tem alguns cards para

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** Beleza?

**Maicon Barbosa Fiuza:** matar.

**Natan Rodrigues De Oliveira:** Esses daí são do dessa última implementação para pagamento de IQ lá no banquinho, tá? Eu tô com o último PR aberto que é o B3. E aí, junto com ele, eu vou fazer o V1 ali, que é a primeira validação, eh, para eu poder testar em staging, tá? A gente já liberou ali, eu preciso só testar se consignado continua funcionando do jeito que é para funcionar. E aí a gente sobe isso aí, quando o pessoal de alto conseguir fazer o teste, a gente valida também. Beleza? E aí assim, banquinho é aquela coisa, né? Muita gente usando stage e tal. Eu tô entrei na fila aqui para esperar a minha vez. Peguei o ticket aqui e tô esperando, tá?

**Maicon Barbosa Fiuza:** Boa, mano. Lá paraa assinatura automática. Esse daqui é a parte da assinatura automática ali em contrats, no signatur já está mergeada.

  
  

### **00:10:54**

  

**Maicon Barbosa Fiuza:** Aí a parte do cont, o Igor tá me ajudando ali gerar algumas massas de teste. Eu peguei um ajuste que eu acabei não atualizando o tempate ali, aí não tava sendo enviado a nova variável de birthday. Aí eu tô ajustando esse cara para testar de novamente. E tirando ele também eu acho que vai faltar só coordenar a assinatura,

**Renato Filippelli:** Что?

**Maicon Barbosa Fiuza:** que depois vai precisar fazer a assinatura do termo em prog. E tem mais essa daqui da tratamento de falhas ali que é pra gente logar quando falhar ali a questão do recebimento ali da assinatura automática. Aí a minha ideia é matar esses dois hoje e esse cara também aqui. Já abri para c review deb. É isso, gente. Alguém tem algum ponto? É, acho que o Natão vai comentar sobre o programa ou quer fazer assim

**Renato Filippelli:** Eu

**Maicon Barbosa Fiuza:** que Ah,

**Natan Rodrigues De Oliveira:** Não, eh eh pelo que eu entendi, a gente vai chamar aquela aquela agenda eh junto com componentes.

**Maicon Barbosa Fiuza:** cal, né? Uhhum.

  
  

### **00:12:01**

  

**Natan Rodrigues De Oliveira:** A gente fala tanto do problema quanto também começa a discutir ali sobre um fix definitivo. Pode ser?

**Maicon Barbosa Fiuza:** Perfeito.

**Natan Rodrigues De Oliveira:** Beleza, gente. Só um. Manda aí,

**Renato Filippelli:** eu só queria trazer um desse tema, ô Nat, eh cara, eh mais pra gente se blindar de possível O o que que a gente poderia fazer o quanto

**Natan Rodrigues De Oliveira:** Renato.

**Renato Filippelli:** antes, assim, eh, para ser blindar de possíveis, eh, quebras de contrato ou mudança de planos do Não, mudança de plano, né, mudança no na estrutura de BSP contra pode afetar outros produtos. Tem alguma coisa que você enxerga em mente,

**Natan Rodrigues De Oliveira:** Oh.

**Renato Filippelli:** alguma coisa pra gente fazer uma avaliar as PRs um pouco mais criteriosos, fazer algum teste em staging, não

**Natan Rodrigues De Oliveira:** Sim. Gente, eh, assim,

**Renato Filippelli:** sei.

**Natan Rodrigues De Oliveira:** ô, ô, Renata, eu tenho eu tenho algumas ideias aqui, mas eu só vou ver aqui no grupo do condomínio porque começou a tocar o alarme de incêndio, tá?

**Renato Filippelli:** Corre, não corre para fora.

**Natan Rodrigues De Oliveira:** Só vou ver se não é alguma coisa

**Renato Filippelli:** Aí depois você vê, depois você vê o grupo.

  
  

### **00:12:58**

  

**Natan Rodrigues De Oliveira:** rapidinho.

**Renato Filippelli:** Bom, espero que não seja nada,

**Ronaldo Dias:** Não é legal que ele espera,

**Renato Filippelli:** seja só um

**Ronaldo Dias:** ele espera, ele esperou você falar a frase do ponto tá pegando fogo no prédio.

**Natan Rodrigues De Oliveira:** Não, não, não, não.

**Renato Filippelli:** treinamento.

**Natan Rodrigues De Oliveira:** É que é que hoje hoje de manhã teve teste.

**Ronaldo Dias:** F senor falou falou valeu, fui

**Natan Rodrigues De Oliveira:** Nossa, gente, tocou 5:30 da manhã,

**Ronaldo Dias:** embora.

**Natan Rodrigues De Oliveira:** todo mundo acordou. Aí eu fui ver no grupo, né, se era um teste, porque aconteceu vários testes aí na última semana, mas aparentemente é só um teste mesmo. Eles continuam testando ali.

**Renato Filippelli:** Pô, falando de teste,

**Natan Rodrigues De Oliveira:** Parece que deu problema de madrugada.

**Ronaldo Dias:** Vou testar 5:30 da manhã.

**Renato Filippelli:** então,

**Ronaldo Dias:** sacanagem, né,

**Natan Rodrigues De Oliveira:** Sim.

**Ronaldo Dias:** mano?

**Natan Rodrigues De Oliveira:** Eh, cara,

**Ronaldo Dias:** na

**Natan Rodrigues De Oliveira:** nossa,

**Ronaldo Dias:** segunda-feira

**Renato Filippelli:** boa.

**Henrique Luiz Sousa:** sacanagem.

**Natan Rodrigues De Oliveira:** um monte de mãe reclamando aqui.

  
  

### **00:13:34**

  

**Renato Filippelli:** Falando de teste,

**Natan Rodrigues De Oliveira:** Nossa, eu tinha feito meu filho dormir,

**Renato Filippelli:** então,

**Natan Rodrigues De Oliveira:** agora ele acordou. Tadinha.

**Renato Filippelli:** falando de teste, então é o teste

**Natan Rodrigues De Oliveira:** Beleza. Eh, sobre o que você comentou, R, eu acho que a gente tem algumas mudanças, algumas alterações, sim. Tá. Eh, a gente apontou ali na no sábado umas coisas que a gente poderia fazer. Eu acho que o nosso fluxo ele não tá legal no sentido de resiliência ali, né? Eu acho que um dos pontos que deu foi por conta do CAFCA. O KFC a gente não tem uma DLT e a gente também não tem um SQS. A gente trafega domain events ali do Spring e sem o ANC. Então, tipo, tudo acontece numa tacada só. Se der erro, se der circuit breaker, se der retry, se cair no processo de retry que a gente tem ali configurado pro cliente do banquinho, eh, dá time outfica ele vai reprocessar e aí tava acumulando muitos erros, entrava em circuit breaker e a gente não mandava esses documentos, né?

  
  

### **00:14:39**

  

**Natan Rodrigues De Oliveira:** Acabava ficando no limbo eh depois de um de alguns retries ali do CFC, né? Eh, para além disso, eu acho que dá pra gente quebrar essa experiência, porque tem tem ali a leitura do CAFCA que a gente tem que fazer para atualizar o documento aqui aqui em aqui em Cont. Então, a gente tem que falar que aquele documento foi assinado. Beleza? Mas o segundo momento que é o momento do processamento da assinatura, aí sim eu acho que dá pra gente apartar, colocar ali num fluxo ANC com SQS, com resiliência e tudo mais, eh, pra gente poder melhorar esse cara. Eh, essa branch que eu subi também, ela tava até então, né? a gente processa documento a documento. Eu fiz uma alteração pra gente processar o envelope.

**Renato Filippelli:** Вот.

**Natan Rodrigues De Oliveira:** Então, a gente vai esperar todos os documentos chegarem, marcar como assinados e só depois mandar o processamento do envelope. Isso vai melhorar também a questão da volumetria. Tem um um terceiro ponto, só para finalizar aqui, tem um terceiro ponto que o que o próprio Gabriel mencionou, eh, que é as nossas buscas em banco, elas não tão tão eficientes porque falta índice.

  
  

### **00:15:43**

  

**Natan Rodrigues De Oliveira:** Então, a querer que a gente faz no banco demora bastante, o queera também o processo. E aí tem um quarto ponto, só para finalizar mesmo, que eu propus ali, que é assim, hoje a gente tá com um problema de eficiência operacional para esses documentos assinados, bem grave, assim, na minha opinião, a gente tem um documento assinado para um contrato, ele tá replicado três vezes aqui dentro da Creditas. Ele tá no SGM. Ele a partir de algumas semanas atrás, acho que já faz um mês que eu subi essa mudança, ele tá em documents também, a gente tá mandando para documents e ele também tá no banquinho. Então a gente tem essa replicação. Eu acho que a gente poderia, em vez de trafegar os bytes ali do documento assinado, que a gente faz o download do S3, manda o documento via http e o banquinho faz o upload. Muitos dos erros acontecem justamente nessa parte aqui, né? Então, em vez da gente trafegar o arquivo pro eh por completo, a gente poderia trafegar só o doc ID, só a a referência paraa plataforma de documentos e o banquinho usar,

**Henrique Luiz Sousa:** Eu

**Natan Rodrigues De Oliveira:** né, começar a usar essa referência em vez do S3 deles.

  
  

### **00:16:49**

  

**Natan Rodrigues De Oliveira:** Eh, mas isso é uma mudança um pouco mais estrutural e a gente pode falar depois, né? Acho que para agora mesmo essa alteração aí no SQS, índices do banco de dados e resiliência.

**Renato Filippelli:** mano,

**Henrique Luiz Sousa:** só acrescentaria uma coisa, Renato, só só para para completar, eh,

**Renato Filippelli:** Mais

**Henrique Luiz Sousa:** uma uma um mecanismo de impotência pros eventos que chegam. Se o evento chega duplicado, a gente não pode sofrer com essa duplicidade. A gente tem que achar um jeito de entender que que tá, né? e não não fazer requisições múltiplas ali no binho.

**Renato Filippelli:** tá, eu isso para mim não é o bop de ontem. A consequência foi outra, é só consequência. Qual que foi a origem do problema? Foi alguma mudança de fluxo? Porque isso sempre se assim,

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** cara.

**Renato Filippelli:** Porque começou bem na sexta-feira, deu tudo isso. Hoje já já vinha de um tempo para trás e a gente não deu a tensão necessária no tempo para trás, explodiu quando teve muito

**Natan Rodrigues De Oliveira:** É, é,

  
  

### **00:17:45**

  

**Renato Filippelli:** volume.

**Natan Rodrigues De Oliveira:** é esse segundo ponto. Já vinha acontecendo de um tempo para trás e explodiu com volume, tá?

**Renato Filippelli:** Mas não foi uma alteração do pessoal de cartões que meio que mudou um pouco ali.

**Natan Rodrigues De Oliveira:** Aí o que Sim, teve teve essa alteração,

**Renato Filippelli:** Sì.

**Natan Rodrigues De Oliveira:** a gente tava processando mais contratos do que a gente tinha que processar no processo de assinatura. A gente mandou alguns contratos com outros documentos lá pro banquinho em vez da CCB. Beleza, tem esse ponto. E aí tem um ponto também que eu acho que foi o a gota d'água, né, para poder transbordar, que foram os eventos duplicados do web hook da que eh que a gente tava com dois web hooks cadastrados em produção funcionando, né? Aí eu acho que esse que foi a ponta do do Sberg, mas eh eu acho que carece um pouco mais de investigação porque domingo também aconteceu, entendendo? Então assim, sábado a gente achou que tinha resolvido tudo, beleza, mas domingo voltou a acontecer. E aí?

**Henrique Luiz Sousa:** Isso que eu ia comentar, tem mais alguma coisa oculta ali que tá que que tá rolando?

  
  

### **00:18:46**

  

**Natan Rodrigues De Oliveira:** Ja.

**Henrique Luiz Sousa:** Porque a gente teve no domingo, foram acho que 48, não, 48 erros ali daquele aquele erro que a gente pegou na sexta, né, que a gente tava olhando. E a Miriam reportou que tinha 65 contratos que estavam naquele no estado lá aguardando pagamento que não que não tinha sido solicitado. E teoricamente e as ações que nós fizemos deveria ter resolvido, né? Então, a gente ainda tem esse problema acontecendo com o volume

**Natan Rodrigues De Oliveira:** Exato. Exato.

**Henrique Luiz Sousa:** menor.

**Natan Rodrigues De Oliveira:** Então, eu acho que um fix definitivo ele ainda não foi não foi pensado assim. Tem alguma coisa acontecendo ainda. Ô, ô, Henrique,

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** você sabe se o pessoal de componentes tá tá investigando?

**Henrique Luiz Sousa:** tá.

**Natan Rodrigues De Oliveira:** Confesso que eu fiquei mais focado aqui nas minhas tarefas,

**Henrique Luiz Sousa:** O o Gabriel é o Gabriel tá olhando a causa raiz. Ele tá tentando identificar o que que tá o que o que que ocasionou isso,

**Natan Rodrigues De Oliveira:** tá?

**Henrique Luiz Sousa:** né? Então, n tá tendo uma análise, sim.

  
  

### **00:19:44**

  

**Henrique Luiz Sousa:** Eh, e aí, só para com relação à pergunta ali do Renato, eh, esse esse cenário já vem acontecendo há algum tempo. Eh, em geral, a a mí abre chamado, componente trata e e resolve, né? Mas era um volume bem pequeno, assim, era assim 60, 50 contratos, coisas pequenas. E a gente tinha mapeado para olhar lá já do lado de contracts, mas ainda não tinha sobrado tempo para alguém parar e olhar para esses cenários, né? Então, já era já era meio que conhecido, só que a a como teve aquela liberação da data prévia ali,

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** a volumetria veio gigantesca, né? Então, acho que foi

**Renato Filippelli:** Boa.

**Henrique Luiz Sousa:** isso.

**Natan Rodrigues De Oliveira:** tô eu tô com receio de timeout ali, cara, porque bom, assim, eu vi eu só vi um contrato hoje para não falar que eu não fiz nada com relação a isso. Eu só vi um contrato lá do que você mandou, Henrique.

**Henrique Luiz Sousa:** Mhm.

**Natan Rodrigues De Oliveira:** E o erro do contrato era porque o circuito tava aberto, né? E aí ele não conseguiu reprocessar.

**Henrique Luiz Sousa:** Так.

**Natan Rodrigues De Oliveira:** Eh, aí eu tô com medo de de ser algum time out, porque essa questão de resiliência aí do Resilience 4J foi uma coisa que a gente colocou esse ano, tá?

  
  

### **00:20:56**

  

**Natan Rodrigues De Oliveira:** Foi uma coisa meio recente assim.

**Henrique Luiz Sousa:** Угу.

**Natan Rodrigues De Oliveira:** E aí, será que por conta dessa desse overhead, né, de fazer o download do S3, mandar o documento via HTTP e eles fazerem o upload lá do lado deles? Será que esse não tá sendo uma causa de time out isso que o circuito abre? Não

**Henrique Luiz Sousa:** É possível, né?

**Ronaldo Dias:** É,

**Henrique Luiz Sousa:** Precisaria analisar,

**Natan Rodrigues De Oliveira:** sei.

**Ronaldo Dias:** o padre arquivo é sempre meio problemático,

**Henrique Luiz Sousa:** mas é

**Ronaldo Dias:** né? Se reprocessar ele vai,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** né? Porque também pode ser o tamanho do do arquivo sendo transitado ali, né? Se reprocessar vai normal. É, então não,

**Natan Rodrigues De Oliveira:** Vai.

**Ronaldo Dias:** então não pode ser tempo, mas acho que não tamanho, porque tamanho costuma dar muito BO também, né? Você tem um tamanho máximo de post ou coisa do tipo,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** né?

**Natan Rodrigues De Oliveira:** Eh, não.

**Henrique Luiz Sousa:** É, mas durante o incidente eu senti falta de log de erro do nosso lado desses disso que aconteceu. Eu fiquei com a sensação de ou tá faltando algum log ou tem alguma coisa mascarando ali, o que tá acontecendo.

  
  

### **00:22:00**

  

**Henrique Luiz Sousa:** Acho que faltou visibilidade pra gente, né, do da falha ali. Eu eu não eh acho que do nosso lado nem tava aparecendo o erro que o banquinho dava, né? aquele do fined, né, que o banquinho ele gerava um erro que não conseguia assinar o contrato do

**Natan Rodrigues De Oliveira:** Nossa, não tava sim. Acho que acho que a gente vi aqui aqui do nosso

**Henrique Luiz Sousa:** nosso Tá.

**Natan Rodrigues De Oliveira:** lado.

**Henrique Luiz Sousa:** Tá. Não. Então

**Natan Rodrigues De Oliveira:** Gente,

**Renato Filippelli:** Não, beleza. Para mim era bom,

**Henrique Luiz Sousa:** beleza.

**Renato Filippelli:** pode ser n situações, né?

**Natan Rodrigues De Oliveira:** fã.

**Renato Filippelli:** Mas eh era mais uma mexida que que aconteceu, que originou isso, pelo menos a sensação que eu tive na sexta. Mas de fato eu não me adentrei na no sábado com vocês para entender o que que o que que foi feito ali.

**Henrique Luiz Sousa:** M.

**Natan Rodrigues De Oliveira:** E assim, esse esse negócio do limbo de contratos assinados que não vou pro banquinho já é uma coisa que existe assim desde quando, desde antes de eu entrar em BSP, na antiga BSP. Então assim, é uma é uma coisa realmente histórica, sabe?

  
  

### **00:23:06**

  

**Natan Rodrigues De Oliveira:** Bem e o o complicado é que é muito crítico, cara. Foi é aquilo que eu sempre falo, o contrato foi assinado, o dinheiro tá na mesa e a gente não vai lá recolher esse dinheiro, entendeu? É porque é muito complicado. E ainda mais consignado. Consignado ter uma concorrência online ali muito forte, né? Se a pessoa entrou pelo pelo pela carteira de trabalho, que é 70% dos nossos clientes, eh eles já tão com a proposta de outras instituições financeiras na mão. Então, se a gente não responde rápido, ele só vai para outras instituição financeira, entendeu? Não é à toa que a gente tem muitos erros de margem consignável excedida, né? Quando a gente tenta reprocessar, talvez o cliente já foi para outra instituição financeira, a gente perdeu esse cara. Então, na minha opinião, é uma falha bem grave.

**Renato Filippelli:** Bom, aí pelo que eu entendi, o time de Compon que tá fazendo avaliação ali do de ponto a ponto. É isso? Ou tem alguma tarefa pra gente aqui?

**Henrique Luiz Sousa:** Eh, eu pedi pro Gabriel conduzir a análise e de de causa raiz e também a o preenchimento do pós-morting do BOP, né?

  
  

### **00:24:20**

  

**Henrique Luiz Sousa:** Mas vale a gente dar um apoio.

**Renato Filippelli:** Tá, tá meio dividida essa bola,

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** né? Sensação que eu tenho.

**Henrique Luiz Sousa:** é,

**Ronaldo Dias:** que é que nesse caso certo certo certo é componentes des olhar,

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** é,

**Ronaldo Dias:** tá? Mas obviamente o conhecimento também tá

**Henrique Luiz Sousa:** depende, depende,

**Ronaldo Dias:** aqui.

**Henrique Luiz Sousa:** porque eh quando a gente começou, a gente combinou ali de fazer uma passagem de conhecimento, né, das coisas.

**Ronaldo Dias:** Aham.

**Henrique Luiz Sousa:** E aí eh você tá num tema ali relacionado a cartões, então tá tá dividido entre os três times,

**Ronaldo Dias:** Ah, tá na zona limilar.

**Henrique Luiz Sousa:** né? Eh, eu pedi pro pro Gabriel focar lá pra gente conseguir concluir as entregas que a gente tem aqui também do do final do quarter, mas eh ainda precisava tentar entender o quanto alto,

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** o quanto cartões tem a ver com isso para envolver eles também nesse na condução da solução, né?

**Ronaldo Dias:** Ah, é que pelo que o Natan comentou,

**Henrique Luiz Sousa:** Então,

**Ronaldo Dias:** pode ser que cartões foi só mais uma gota que encheu o

**Natan Rodrigues De Oliveira:** Eu

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:25:16**

  

**Ronaldo Dias:** balde, mas o problema já tava lá, me d me deu essa sensação. Sabe, acho que calhou de ter uma soma de eventos que piorou o problema,

**Henrique Luiz Sousa:** É.

**Ronaldo Dias:** mas o problema já tá lá faz um tempo.

**Natan Rodrigues De Oliveira:** concordo.

**Ronaldo Dias:** Eh,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** mas acho que vamos seguir dessa forma, vamos tentar manter em components e a gente dá o apoio do que for necessário,

**Renato Filippelli:** Vocês

**Ronaldo Dias:** como é um ponto crítico, né? Eh,

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** quarter já tá

**Renato Filippelli:** acham que eu que eu ajudo alguma coisa lá no Henrique e

**Ronaldo Dias:** acabando.

**Renato Filippelli:** Ronaldo? Um time de nesse

**Ronaldo Dias:** Ah, ó, eu mordendo a língua aqui,

**Renato Filippelli:** tema?

**Ronaldo Dias:** cara. Eu preferia que é só eu falar isso que vai zicar algo, né? Tentando ver onde tá doendo mais, tá? Eu tentaria garantir aí de alguma forma as entregas do quarter,

**Henrique Luiz Sousa:** M.

**Ronaldo Dias:** tá? de forma mais prioritária, considerando que esse problema está aparentemente sob controle. Obviamente que se isso voltar, eu retiro completamente o que eu disse, tá? Aí a gente muda o foco, mas vamos bater na mesa para não zicar e e considerar que vai ficar

  
  

### **00:26:21**

  

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** volume baixo, assim como já acontecia, tá? Aí eu manteria o foco nas entregas prioritárias do quarter, tá?

**Henrique Luiz Sousa:** Ô, eu concordo. É, o Gabriel vai vai tocando lá e se as coisas esquentarem a gente ajuda.

**Natan Rodrigues De Oliveira:** Вот.

**Ronaldo Dias:** É.

**Renato Filippelli:** Bom,

**Henrique Luiz Sousa:** Ja.

**Renato Filippelli:** é uma coisa que eu sempre encho o saco do Gui é a visão de que a gente tem, se a gente tá verdinho ou o que que tá faltando e quem precisa de ajuda. Aí não sei se se nesses 3 minutos que a gente tem dá para fazer isso. Não tem mais três, né? Porque a gente aí até passa um pouquinho, mas em resumo assim, tem alguém precisando de alguma coisa, eu tô disponível para ajudar, tá gente?

**Natan Rodrigues De Oliveira:** Gente, só para concluir aqui, eh, e aí é mais paraa Renata e pro Maichael. Eu tava vendo ali o Flagm e eu notei que já tem um tempinho que a flag da V3 tá desligada por conta de uns testes da semana passada. Aí eu só queria que vocês dessem esse esse double check, porque eu sei que vocês estão testando ali, né, o fluxo de assinatura em tela, assinatura automática e se tá dando certo ligado com a V1, talvez uma coisa não esteja atrelada a outra, né? Mas aí só para vocês se ligarem mesmo, tá? Aparentemente a Fag tava desligada há muito tempo. Eh, eu vou eu vou ligar agora, tá? Pra gente testar aí em cima da V3. Mas se vocês notarem que já tava dando certo há um tempo, a gente senta para discutir melhor, tá? Beleza.

**Maicon Barbosa Fiuza:** Beleza,

**Natan Rodrigues De Oliveira:** É isso.

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** mano.

**Natan Rodrigues De Oliveira:** Bom, mostra aí para vocês, gente.

**Henrique Luiz Sousa:** Valeu, gente.

**Renato Filippelli:** Vai Brasil.

**Henrique Luiz Sousa:** Bom,

**Guilherme Malinski:** Valeu,

**Natan Rodrigues De Oliveira:** Valeu,

**Ronaldo Dias:** Valeu,

**Guilherme Malinski:** galera. Так.

**Natan Rodrigues De Oliveira:** vai Brasil.

**Ronaldo Dias:** galera.

**Henrique Luiz Sousa:** valeu.

**Natan Rodrigues De Oliveira:** Okay.

**Renata Dias Batista:** Mais gente.

**Henrique Luiz Sousa:** Vai Brasil. M.

  
  

### **A transcrição foi encerrada após 00:28:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr