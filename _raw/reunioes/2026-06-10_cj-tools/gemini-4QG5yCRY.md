# ð Observações  

 jun. 10, 2026

## CJ Tools

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [CJ Tools](https://calendar.google.com/calendar/event?eid=Njd2ZmIwYm9lMmNrZGd0dnRmMHRvZjk1c3BfMjAyNjA2MTBUMTIxNTAwWiB0dWxpby5mcmVpdGFzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?usp=drive_web&tab=t.o8gr0u5gz8eu) 

  
  

### Resumo

Reunião discutiu limitações de recursos, definiu estratégia de atendimento e estabeleceu responsabilidades na arquitetura do sistema.  
  
**Capacidade e escopo operacional**  
A equipe avaliou desafios de recursos limitados, destacando a necessidade urgente de priorizar sequências de entregas para manter o escopo atual.  
  
**Jornada e estratégia operacional**  
Foi decidido priorizar agentes como primeiro nível de atendimento, mantendo o portal humano como fallback para casos de necessidade.  
  
**Monitoramento e arquitetura técnica**  
A equipe definiu que os criadores dos agentes determinarão os dados exibidos, focando em telemetria para permitir intervenções humanas qualificadas.

  
  

### Próximas etapas

  - \[O grupo\] Identificar personas de operação: Mapear os papéis que utilizarão o portal de operações. Definir as funcionalidades necessárias para cada um desses perfis.
  - \[O grupo\] Mapear triggers de alerta: Definir os gatilhos para os alertas da sala de telemetria. Coletar dados baseados nesses eventos para possibilitar a atuação.

  
  

### Detalhes

  - **Capacidade do time e desafios de escopo**: Tulio Coelho Lemos Freitas levanta preocupações sobre a capacidade atual da equipe, observando que Eduardo está temporariamente alocado em outro time, o que deixa apenas Kauan focado no desenvolvimento enquanto outra integrante prioriza as migrações de MDO. Com Érica mantendo a responsabilidade sobre múltiplos times, o desafio consiste em manter o escopo das entregas com recursos reduzidos, ressaltando a necessidade de analisar a sequência de entregas em conjunto com Tati ([00:00:24](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.np7z6zkhlsfk)).
  - **Estratégia de jornada do cliente e portal de operações**: Tulio Coelho Lemos Freitas relata discussões com Factor, Cos e Bxs para o desenho da jornada do cliente, identificando uma sobreposição significativa no back-office. Foi estabelecida a estratégia de priorizar agentes como o primeiro nível de atendimento, com o portal de operações humano atuando como o segundo nível de fallback, incorporando feedbacks recebidos em conversas anteriores com Ricardo e Sérgio ([00:01:25](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.9ymweokayafd)).
  - **Debate sobre a necessidade de interface para monitoramento de agentes**: Tulio Coelho Lemos Freitas traz à tona um embate de ideias referente ao posicionamento de Aurélio sobre a necessidade de um front-end dentro do portal de operações para controlar ou observar agentes. A equipe questiona o nível de funcionalidade necessário, avaliando se é mais eficiente confiar nos processos da nuvem ou implementar ferramentas de gerenciamento específicas no portal, visando evitar a construção de funcionalidades desnecessárias ([00:02:40](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.1m1qaynmd8l1)).
  - **Visão de telemetria e fluxos operacionais**: Tulio Coelho Lemos Freitas descreve a visão do portal de operações como uma sala de telemetria, projetada para fornecer indicadores que permitam intervenções humanas, como no exemplo de um cliente parado em um funil de alto valor por quatro dias. A implementação requer o mapeamento de gatilhos e alertas, permitindo que operadores consultem o portal para identificar problemas, corrigir informações caso um agente apresente alucinações ou conteúdo incorreto, e retomar o atendimento ([00:03:51](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.lwvo0zle37e2)).
  - **Complexidade e definição de personas para o portal**: Tulio Coelho Lemos Freitas argumenta que a construção do portal de operações pode ser menos complexa do que o previsto, visto que sua função central é a exibição de dados extraídos da base de conhecimento. A prioridade estratégica deve ser a definição das personas que utilizarão a ferramenta, como gestores de agentes e profissionais responsáveis pela evolução dos sistemas, para determinar quais funcionalidades são essenciais para cada perfil ([00:04:44](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.tu3n52su7lla)).
  - **Arquitetura e responsabilidades na gestão de agentes**: Tulio Coelho Lemos Freitas discute a necessidade de implementar uma arquitetura orientada a eventos para capturar dados como tempo de resposta e padrões de conversação. Chegou-se ao consenso de que a definição sobre quais informações devem ser exibidas no portal será responsabilidade de quem criou o agente, cabendo à equipe técnica apenas garantir que essas informações estejam disponíveis para consulta conforme as definições de quem evolui o agente ([00:05:38](https://docs.google.com/document/d/1KvKZpAJoabONi9u1gIbkUyWH2sJ36Mx-HA44QG5yCRY/edit?ouid=108913238464406425154#heading=h.vwm51kgg34i7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=bOFWHpJ86S7JsEJrKiHKDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## CJ Tools - Transcrição

### 00:00:24

  

**Tulio Coelho Lemos Freitas:** né? E a princípio eu deixei em orquestração. Será que não deveria ser CJ Tools? Acho que é uma coisa pra gente esse ponto. Desculpa te interromper, eu complementaria só com a gente pensar no capacity, porque a gente já tinha três pessoas, mas estavam funcionando muito bem. Só que agora o Eduardo tá trabalhando temporariamente no outro time, então eu tô com duas pessoas e comoai tá sa tentando fazer terminar todas as loucuras que foram das migrações de MDO, ela é a única que sabe de zorro. Então ela ficaria zorro e praticamente só sobraria o Kauan, que é fenomenal, mas é uma pessoa só a desenvolver isso, entendeu? Isso. E a e a Érica tá com quatro times, quer dizer, vai ficar com três, tá rindo isso, n? Não, que o time sai, mas o escopo continua, né? Essa é a questão que é o nosso desafio. É exatamente esse o ponto. Eu acho que a gente precisa sempre analisar e é o trabalho que o Tur faz, que a gente tem conversado muito da e também com a Tati, a sequência de entregas, entendeu?

  
  

### 00:01:25

  

**Tulio Coelho Lemos Freitas:** pouco que eu vou mostrar aqui. Exato. E aí se sobrar tempinho e a gente se ficar 10 minutos a mais, ver se eu mostro a slid. É, aí enquanto você vai colocando ali, eu tive um papo ontem com E Factor de Cos e Bxs pra gente desenhar desenhar a do cliente. Não tem sempre portal de operações, mas talvez sirva de insumo ali do que você tá construindo. principalmente a gente, eu já puxei a a Maria, eu eu falei para ela assim, especialmente backofice, eu acho que tem uma sobreposição muito grande, porque a gente mapeou em quais etapas da jornada a gente tem agente que pode atuar e aí vai tá no portal que é eu acho que a ideia mais saudável aqui é a gente colocar os agentes como primeiro fallback e o portal humano como segundo fallback. A gente colocou al servviço, agente e humano. Exato. Eh, antes de começar aqui, você falou do ponto lá que você falou com o Sérgio, com o Ricardo, ele te deu o feedback. Eh, quando o último papo que a gente teve, na verdade, no último em person, a gente sentou naquela salinha, né, Tati e André, a gente sentou na salinha na frente atrás que o Aurélio falou assim: "Cara, a gente tá falando de ter agentes de eh trabalhando,

  
  

### 00:02:40

  

**Tulio Coelho Lemos Freitas:** né, cada vez mais. Não faz sentido aspas do Aurélio, tá? Ele não tá aqui, mas aspas dele, não sei se faz, tipo, não faz sentido ter um front dentro do portal de operações para controlar barra observar esses agentes, que é totalmente oposto ao que o Ricardo provocou. Então aí surge um embate já de ideias, né, que acho que é é um questionamento necessário. a gente eu, eu fiz isso inclusive nessa, nessa nessas discussões falando, tá, a gente vê que o portal, mas eh dependendo do que for, sei lá, se o modelo de trabalho for para uma coisa em que você pede pro cloud, o cloud vai consulta uma moní e mostra mexe para você, o quanto de funcionalidade para gerenciar esses agentes a gente precisa implementar. Isso é uma discussão, um questionamento que a gente vai ter que fazer ao longo do caminho o tempo todo. Ó, de repente a gente descobre que vale ir até a página dois e o resto é todo pelo cloud. E isso a gente não tem resposta ainda. Uhum. Tá bom. Então, mas é é um questionamento válido e importante pra gente não ficar construindo coisas desnecessárias, né?

  
  

### 00:03:51

  

**Tulio Coelho Lemos Freitas:** Acho que o eficiência é o Exato. Mais com É aquele do fazer mais com menos, da acreditas a gente tem quantidade de pessoas que fazer o que é. O cara que eles estão falando é que eles precisam, cara, eh, de uma visão como se fosse uma sala de telemetria, entendeu? Onde você vai ter todos os indicadores que a gente combinou ali para você poder botar Rendup no momento que ele quer, que é o conceito do contador de voo. Então, vou dar um exemplo aqui, tá na minha cabeça. Ah, eu tenho aqui tantas pessoas, eu tenho, pô, eu tenho, eu veio um alerta que eu tenho um cliente há 4 dias parado no funil de alto valor. Vou dar um exemplo aqui qualquer, tá? Putz, tem que ter um alerta lá que alguém vai definir os parâmetros para ter esse alerta lá. Aí o que que vai acontecer? Pode pegar alguém que trabalha lá e tá olhando esse pai falar: "Pô, deixa eu entrar aqui". Esse cara vai puxar isso aqui e vai consultar esse cara no portal de operação. Fala: "Putz, esse cara tá parado, porque foi isso agora. Tô vendo aqui que a gente alucinou,

  
  

### 00:04:44

  

**Tulio Coelho Lemos Freitas:** tô vendo aqui que o agente falou um monte de coisa errada. Ih, caramba. Deixa, deixa, deixa eu atualizar isso aqui e continuar aqui o atendimento. Nando um pouco do exemplo do que que eu acho que tá todo mundo falando. Só não, eu entendo. Só que é pra gente chegar nesse, nesse ponto dessa telemetria que você deu o exemplo, existe um trabalho muito grande a ser feito por trás para conseguir ter esse alerta. Primeiro mapear quais vão ser os triggers dos alertas pra gente coletar esses dados. O é que assim, o portal de operações, eu não sei se é complexo, cara, hoje em dia não, cara. Sendo muito honesto contigo. Se eu tenho essa base de conhecimento ali toda lado do cara, é uma pergunta de funil. Sim. Quantas pessoas estão há tanto tempo fora do fil? Portal de operações é a etapa final que é só mostrar o dado. Tipo, dando spoiler, eh, dando um spoiler da da da discussão que eu comecei a levantar, é mais importante a gente definir e tentar identificar quais os papéis que vão ser usuários desse de operações e que funcionalidades a gente precisa entregar para esses papéis.

  
  

### 00:05:38

  

**Tulio Coelho Lemos Freitas:** a gente não sabe, vai ter o gestor de agentes, vai ter os, sabe, eh, vai a pessoa que vai evoluir o agente, é a mesma pessoa que vai gerir o agente. Essas coisas a gente ainda não sabe. E assim, eh, tem uma identificação de personas aí. Uhum. E a partir daí a gente desenha uma arquitetura, né? E os triggers, a pensar assim, arquitetura orientada eventos, a gente tem um monte de eventos que são vão ser, sei lá, o tempo de resposta. ou tempo de não resposta para um determinado conversa que tá rolando. E isso é uma E como é que a gente faz isso ser exibido no portal e alguém poder atuar em cima disso? Eu acho que é a parte mais fácil. Eu é o que eu tava pensando justamente isso. Quem vai decidir isso se tem que ser exibido no portal ou não é o agente, porque quem criou o agente vai definir isso, entendeu? E a gente só tem que consultar essa informação. Ele vai falar assim: "Cara, eu depois eu gosto".

  
  

### A transcrição foi encerrada após 00:06:34

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr