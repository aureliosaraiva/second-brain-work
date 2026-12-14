# ð Observações  

 mai. 6, 2026

## Luccas / Tatiana

convidado [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com)

Anexos [Luccas / Tatiana](https://calendar.google.com/calendar/event?eid=MGJjZmlqbzJjZWRwcmRrOWc3OTg3N3JhcXEgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?usp=drive_web&tab=t.v67ous6pwrx7) 

  
  

### Resumo

Reunião discutiu modernização da arquitetura, multicanalidade e otimização do orquestrador para fluxos de atendimento automáticos.  
  
**Arquitetura e multicanalidade estratégica**  
Definiu-se o atendimento como um fluxo dinâmico multicanal onde o sistema deve gerenciar automaticamente o retorno à experiência automatizada. Esta visão exige que o produto suporte transições fluídas entre agentes humanos e inteligência artificial.  
  
**Orquestração e motor decisório**  
Decidiu-se que o orquestrador adotará regras de negócio baseadas em parâmetros flexíveis em vez de fluxos sequenciais rígidos. O motor de decisão precisa ser otimizado para reutilizar dados de clientes e suportar cenários complexos de paralelismo.  
  
**Planejamento de propostas técnicas**  
Equipe estruturará uma proposta de arquitetura para validar a viabilidade da nova escrita inteligente de regras. O foco será garantir que a orquestração suporte a execução paralela de tarefas humanas e digitais.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Documentação Orquestrador: Buscar documentação Confluence sobre regras orquestrador. Verificar com Renan existência material adicional.
  - \[Tatiana Nogueira\] Preparação Agente: Confirmar com Decker se agente conversacional está preparado para ler orquestração de fluxos.
  - \[Tatiana Nogueira\] Estruturar Estratégia: Puxar conversa com Aurélia para apoio na escrita inteligente de orquestração. Estruturar proposta para apresentar a Sérgio sobre visão futura.

  
  

### Detalhes

  - **Apresentação de Iniciativas Estruturais e Periféricas**: Luccas Speranzini apresentou um resumo das iniciativas em curso, categorizando-as em estruturais (agente de vendas, modernização da arquitetura e novo arranjo de CCBS) e periféricas (autoatendimento, automação de formalização e \*pricing\* dinâmico). Eles mencionaram que o status de cada iniciativa e a previsão para o próximo trimestre foram apresentados, e que as iniciativas incluem aspectos de tecnologia, produto e \*Business Process\* (BP).
  - **Visão de Multicanalidade e Atendimento ao Cliente**: Luccas Speranzini e Tatiana Nogueira discutiram a visão de atendimento ao cliente, que é vista como um espiral multicanal, não uma sequência linear de etapas. Eles concordaram que o cliente pode transitar entre a tela, consultores e agentes de \*Artificial Intelligence\* (AI), permitindo que a interação vá e volte entre canais, o que é uma capacidade que precisa ser construída no produto ([00:02:36](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.w1w91qhlsjw1)).
  - **Fluxo de Retorno ao Agente Não Humano**: A visão de produto exige que, uma vez que uma tarefa humana (como a do consultor) seja concluída, o fluxo retorne automaticamente para uma experiência sem a intervenção humana, como a tela ou o agente conversacional ([00:05:17](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.kf58zkyqc2n0)). O objetivo é que o agente humano não precise ser o responsável por redirecionar o cliente, mas que o sistema gerencie esse ciclo de ida e volta ([00:04:00](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.i9pm56ftf3vq)).
  - **O Desafio da Arquitetura e Visão de Negócio**: Luccas Speranzini destacou que a provocação de Sérgio é entender a visão de negócio para o produto de \*autoequity\* em termos de atendimento ao cliente do futuro, o que moldará a construção da arquitetura. Eles notaram que o desenvolvimento atual foca na ida do cliente para o atendimento humano, e é necessário construir a capacidade de retorno do fluxo, que deve ser natural do produto ([00:06:35](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.cgfi4og55uy1)).
  - **\*\*Exemplo de \*Use Case\* de Troca de Garantia\*\***: Eles utilizaram o cenário de um cliente solicitando a troca de garantia como um \*use case\* complexo, no qual o agente conversacional inicialmente não conseguiria executar a tarefa, exigindo a intervenção humana ([00:08:35](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.m2zr6aejhe5k)). Essa tarefa humana, como a troca de garantia no sistema, precisa ser concluída e comunicada como um evento ao orquestrador para que o fluxo possa ser retomado ([00:10:12](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.jc03ancelsr6)) ([00:17:31](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.r8g157ehzc6o)).
  - **Orquestração da Volta do Fluxo e Comunicação**: A discussão focou em como o orquestrador deve gerenciar o retorno do cliente após a conclusão da tarefa humana, entendendo o evento da tarefa resolvida e acionando a próxima etapa, como, por exemplo, iniciar uma nova vistoria ([00:10:12](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.jc03ancelsr6)). Eles determinaram que o orquestrador precisa de um \*stress testing\* para lidar com cenários e fluxos variados ([00:12:05](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.r81nty6as7pv)).
  - **Gargalo no Motor de Decisão (CRIO) e Reutilização de Dados**: Luccas Speranzini expressou preocupação de que a fragilidade do produto reside nas políticas e no motor de decisão (CRIO), que não possui flexibilidade para reaproveitar informações em caso de mudanças, como a troca de garantia ([00:12:05](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.r81nty6as7pv)). Foi sugerido que precisam pegar \*use cases\* e definir o nível de flexibilidade necessário no CRIO para que ele possa reutilizar informações do mesmo \*lead\* ([00:13:03](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.yn9u5d49xidd)).
  - **Necessidade de Escrita Inteligente das Regras de Negócio na Orquestração**: Eles identificaram que o orquestrador atual descreve o fluxo de forma sequencial, o que é problemático para a visão de multicanalidade e múltiplos \*use cases\* ([00:21:28](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.8kxew3x5rxal)). Luccas Speranzini argumentou que, em vez de escrever 10.000 jornadas sequenciais, o ideal é definir um conjunto de parâmetros e condições (variáveis) para que o orquestrador combine esses fatores e crie a jornada específica para a realidade daquele cliente ([00:22:31](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.sx5amalzqxlx)) ([00:26:28](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.asjnsepnrx7r)).
  - **Dimensões de Inteligência do Orquestrador**: O orquestrador deve ser capaz de gerar ações em duas dimensões: "o que fazer" e "para qual fluxo se adaptar". Eles concordaram que a orquestração deve se concentrar na escrita inteligente das regras de negócio, e o agente conversacional deve ser a prioridade de canal, lendo a orquestração para determinar os próximos passos ([00:30:27](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.tkh7ypvvm1pq)).
  - **Ação Humana e Agente Conversacional em Paralelo**: Luccas Speranzini utilizou um exemplo de um agente de AI que pode, simultaneamente, continuar a conversa com o cliente e delegar uma tarefa humana, como a troca de garantia, para ser resolvida em segundo plano ([00:31:51](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.kw9nd3vfl0q0)). Essa capacidade de paralelismo demonstra que as atividades não precisam ser sequenciais e é uma visão a ser alcançada ([00:32:58](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.qoto0ojd13hl)).
  - **Próximos Passos para Discussão de Arquitetura**: Tatiana Nogueira e Luccas Speranzini concordaram em levar a discussão sobre como escrever as regras de negócio na orquestração e como a arquitetura está preparada para receber os \*outputs\* dessa orquestração para Sérgio ([00:27:08](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.lurb6bpbtys6)). Eles planejaram envolver o time técnico e possivelmente Aurélia para estruturar uma proposta ([00:28:17](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.s4zu3fdiak32)) ([00:33:51](https://docs.google.com/document/d/18IYSP9LWdt5T-SuZG4U3-VSjIcDwjXi9_jAHsX8uBoA/edit?ouid=108913238464406425154#heading=h.38nw0xqk25d2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Ku5HelkwR7-qQnrBin_2DxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 6 de mai. de 2026

## Luccas / Tatiana - Transcrição

### 00:00:00

   
**Luccas Speranzini:** Inclusive, eu vou começar pelo que foi a transcrição para não viajar aqui. Quer ver? Eu apresentei, eu vou te mostrar o que eu apresentei ontem. Eu acho que eu te mostrei isso ou não? Não deu  
**Tatiana Nogueira:** Não, não sei.  
**Luccas Speranzini:** tempo.  
**Tatiana Nogueira:** Não, não vi não.  
**Luccas Speranzini:** É isso. Pera aí. tá muito ruim. Eh, eu nada mais fiz do que colocar todas as iniciativas que a gente tá fazendo no slide, né? Então, primeiro eu chamei de estruturais e periféricas. E aí dentro das estruturais tem a do sales agent, a modernização da arquitetura, o novo arranjo de CCBS e dentro das periféricas autos serviços, automação de formalização e pring dinâmico. É meio que tem coisa de tecnologia, tem coisa de produto, tem coisa de BP, tem aqui estão os owners de cada uma dessas coisas. Eh, e aí aqui é um pouco do que vocês vêm passando. Coloquei o status onde a gente tá agora quando esse negócio começou e para onde a gente vai no próximo quarter.  
   
 

### 00:01:43

   
**Luccas Speranzini:** Beleza? Bem macro, tá? Só para mais ou menos a gente saber. O que esperar? Acho para você não ter nenhuma novidade aqui.  
**Tatiana Nogueira:** Boa.  
**Luccas Speranzini:** Eh, bom, você tá bem por dentro desse negócio do novo arranjo de CCBS?  
**Tatiana Nogueira:** Sim,  
**Luccas Speranzini:** Sabe o que é isso?  
**Tatiana Nogueira:** porque acho que saiu para mim isso.  
**Luccas Speranzini:** Ah, bom.  
**Tatiana Nogueira:** precisou até fazer um monográfico pro  
**Luccas Speranzini:** Isso.  
**Tatiana Nogueira:** Sérgio.  
**Luccas Speranzini:** E a outra coisa é o pricing dinâmico também. Acho que não sei se você sabe o que é, mas vai entrar também aqui nos próximos meses.  
**Tatiana Nogueira:** Sei tá com a Milan, né?  
**Luccas Speranzini:** Aí até usei um outro um outro desenho que a gente já tinha aqui e tentei colocar essas iniciativas no no esteira, né? Então o pring dinâmico oferta aqui a oferta, o a iniciativa de automação de formalização em vídeo, documento e assinatura e checkout. Tem ainda o AI factory da da Maria que impacta aqui nessa nessa análise desses caras. Auto serviço no final ele ele ataca tudo isso, né?  
   
 

### 00:02:36

   
**Luccas Speranzini:** tanto a as a jornada em tela quanto o transbordo. E aí quando a gente integrar a nova a nova arquitetura, a gente vai identificar a necessidade de comunicação e a gente vai já integrar com agente conversacional e se ele não conseguir eh falar com ninguém vai pro agente humano. Então aqui tá a iniciativa de de arquitetura que é meio que a base de tudo para ser flexível que a gente consiga fazer isso. E e a enable, né? Até aqui acho que nem uma novidade. É,  
**Tatiana Nogueira:** Boa.  
**Luccas Speranzini:** mostrei isso, mostrei esse negócio aqui que é a criação de valor do da automação de formalização. Aí o Sérgio perguntou eh qual que era a nossa visão. Ele tem perguntado nas últimas conversas sobre o vai e volta da comunicação de atendimento com o cliente. Então, cada vez mais a gente tem falado que a nossa relação de atendimento com o cliente, ela é sempre foi um espiral e não uma sequência de de etapas. Ela é um espiral, vai e volta. E ela também ela é multicanal. Então ela pode começar numa tela, vai para um consultor, vai para um agente, volta pra tela, volta pro agente, volta pro consultor.  
   
 

### 00:04:00

   
**Luccas Speranzini:** Então pode acontecer essa multicanalidade eh paraa frente, para trás, assim, né? Então isso isso isso deveria acontecer. Hoje, se você for olhar hoje, a gente meio que define uma ida e e não e não deixa ele voltar, tirando a tirando a tela, né? Mas eh normalmente, né, se  
**Tatiana Nogueira:** Na verdade não é que não deixa,  
**Luccas Speranzini:** eu  
**Tatiana Nogueira:** a gente deixa. Só que como ele já tá com consultor, ele segue com consultor.  
**Luccas Speranzini:** isso, mas se você coloca o agente nessa jogada, a gente não vai ter uma funcionalidade para deixar ele voltar. Então, imagina que eu teve um transbordo do agente para um consultor, eh, não tem uma funcionalidade que entende que eu posso voltar pro agente e sair do consultor, né?  
**Tatiana Nogueira:** Sim, a não ser que o consultor incentivasse, né? a não ser que o consultor incentivasse, né?  
**Luccas Speranzini:** Então,  
**Tatiana Nogueira:** Tipo, ó, clica, acessa esse link aqui que eu tô te mandando e manda os documentos por lá ou me manda aqui no WhatsApp, né? e tem integração.  
**Luccas Speranzini:** é, mas acho que a visão aqui, e é isso que a gente precisa construir, é que como visão de produto, a gente acha que não é o consultor que tem que mandar ele de volta.  
   
 

### 00:05:17

   
**Luccas Speranzini:** o o humano ele executa tarefas, atividades. E uma vez executada essa tarefa, ele deveria voltar para algum outro lugar. E esse outro lugar deveria ser sem humano inicialmente, até que esse outro lugar falasse de novo, opa, não consigo resolver isso sozinho, preciso do humano então essa essa ida e volta, ela deveria ser natural do nosso produto. Entendeu  
**Tatiana Nogueira:** Sim, entendi.  
**Luccas Speranzini:** isso?  
**Apresentação de Luccas Speranzini:** M.  
**Tatiana Nogueira:** E e eu espero que isso seja a minoria de precisar ir pro consultor, né? Porque assim, o meu plano é o primeiro passo, cliente conseguir fazer tudo sozinho, porque eu vou possibilitar eh vou tentar evitar refluxo e vou possibilitar ele tratar refluxo via al serviço, que é o que eu vou testar agora em Q2. E pode ser que eu tenha que mudar alguma rota no meio do caminho. Eh, segundo passo é agentes de A. Então, vou ter os agentes de Ajudando também ali o cliente no convencimento, no tratamento de refluxo e podendo, se ele quiser, seguir via WhatsApp ali com a gente. Não deu certo isso, aí eu vou ter o transbordo, né? E aí acho que é isso que você tá falando, quando transbordar pro consultor, o consultor retornar ele para essa experiência.  
   
 

### 00:06:35

   
**Luccas Speranzini:** Isso.  
**Tatiana Nogueira:** E aí eu não vejo outra forma do consultor não orientar,  
**Luccas Speranzini:** Esse trans. É isso aí.  
**Tatiana Nogueira:** sabe?  
**Luccas Speranzini:** Não, você tá certo, tá?  
**Tatiana Nogueira:** uma régua de comunicação.  
**Luccas Speranzini:** Se isso vai ser 10, 20 ou 50%, ninguém sabe. Mas o que a gente quer ter a capacidade de fazer, e isso tem que tá na nossa visão.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Acho que é isso que é a provocação do Sérgio. A a provocação do Sérgio no final é: qual é a visão de negócio? sobre o nosso produto de autoecity em termos de atendimento ao cliente do futuro.  
**Tatiana Nogueira:** Mhm.  
**Luccas Speranzini:** E é isso que o time de arquitetura tem que tem que tem que saber para depois construir. E aí o que eu falei é quando eu respondi lá,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** eu falei: "p\*\*\*, no nosso desenvolvimento atual a gente não tá pensando nessa volta, a gente tá pensando na ida, porque primeiro a gente tem que validar que esse negócio vai".  
**Tatiana Nogueira:** Угуm.  
**Luccas Speranzini:** E aí acho que isso gerou um E aí o Marcos concordou comigo e acho isso aqui que gerou p\*\*\*.  
   
 

### 00:07:26

   
**Luccas Speranzini:** Então eu quero que vocês me falem como é que vocês estão pensando antes de ter uma discussão de arquitetura. Por isso que é uma pergunta mais, essa é minha interpretação, mais para mim como dono do produto do produto de autoecity,  
**Tatiana Nogueira:** Угу.  
**Luccas Speranzini:** para pra gente falar o que que a gente quer. E aí o que que eu tô tentando construir é isso. O que que a gente quer é isso. Eh, o nosso produto, ele tem capacidade de eh identificar que uma tarefa foi concluída e ele deveria voltar pro fluxo natural. Esse fluxo natural,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** ele é ou em tela ou em agêntico.  
**Tatiana Nogueira:** Uhum. Isso  
**Luccas Speranzini:** Então,  
**Tatiana Nogueira:** aí.  
**Luccas Speranzini:** o que a gente precisa explicar para ele é como é que nossa arquitetura ela tá sendo construída em termos de  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** solução para que a atividade humana seja concluída por tarefas, inclusive atividades comerciais.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Então, vamos supor lá, então um pouco, acho que o que vem na minha cabeça é imagina que aconteceu aquele fluxo,  
**Tatiana Nogueira:** Tá.  
**Luccas Speranzini:** você falou, eu sou um cliente, eu tentei me autoresolver na tela por algum motivo eu fiquei com dúvida sobre a condição recebida.  
   
 

### 00:08:35

   
**Luccas Speranzini:** Eu fui falar no WhatsApp ou conversacional,  
**Tatiana Nogueira:** Mhm.  
**Luccas Speranzini:** posso falar no chat do negócio. Falei com o agente.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** O agente ele conseguiu resolver 95% das minhas dúvidas, mas tem alguns 5% que eu nem sei o que que poderia ser, para ser bem sincero,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** que eu não consigo. Vamos pegar,  
**Tatiana Nogueira:** Sim.  
**Luccas Speranzini:** pensa numa coisa muito estranha aí, vai que o nosso prompt não vai est pronto ainda para resolver.  
**Tatiana Nogueira:** É, hum, tem que ser alguma coisa mais pessoal ali, né? Eu acho tipo, eh, não, deixa eu perguntar, acho que poderia tá no âmbito do convencimento, tipo, a gente não conseguiu convencer, o cliente fez alguma proposta mirabolante lá e o a gente vai falar: "Ah, isso eu não sei se pode,  
**Luccas Speranzini:** É,  
**Tatiana Nogueira:** vou ter que deservar para um consultor."  
**Luccas Speranzini:** v vamos, eu acho que isso depois a gente resolve, mas vamos pensar no garantidor. Então o cara fala assim:  
**Tatiana Nogueira:** Sim.  
**Luccas Speranzini:** "p\*\*\*, na verdade não, vamos pensar diferente. Eu quero trocar de garantia.  
   
 

### 00:09:34

   
**Luccas Speranzini:** Acho que essa é uma boa.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** No meio do caminho, ele fala assim: "p\*\*\*, na verdade eu tenho um outro carro, eu quero trocar de garantia".  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Ele vai falar isso pro agente. O agente não vai saber fazer.  
**Tatiana Nogueira:** Mas não vai conseguir trocar.  
**Luccas Speranzini:** Boa. Essa aqui é boa.  
**Tatiana Nogueira:** Gostei.  
**Luccas Speranzini:** Quero trocar de garantia.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Eh,  
**Tatiana Nogueira:** É porque vai ter que executar, né,  
**Luccas Speranzini:** qual um dia ele vai  
**Tatiana Nogueira:** lá no sistema a troca. Ele pode antecipar, ele pode falar: "Ó,  
**Luccas Speranzini:** conseguir?  
**Tatiana Nogueira:** então eu preciso você me mande tal informação. Isso ele pode antecipar, né?" É,  
**Luccas Speranzini:** É, mas acho que um dia ele vai conseguir, tá?  
**Tatiana Nogueira:** vai, vai.  
**Luccas Speranzini:** Mas mas vamos supor que no começo ele não vai,  
**Tatiana Nogueira:** É.  
**Luccas Speranzini:** tá? No próximo um ano ele não vai conseguir fazer esse negócio. Eh, troca de garantia ele não consegue fazer.  
   
 

### 00:10:12

   
**Luccas Speranzini:** Então,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** existe uma tarefa que é trocar de garantia no sistema,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** que é uma tarefa humana.  
**Tatiana Nogueira:** Tá bom.  
**Luccas Speranzini:** O produto ele deveria entender tem uma tesque resolvida por um humano.  
**Tatiana Nogueira:** Isso aí vai subir lá no decisões assistidas para algum  
**Luccas Speranzini:** Isso. Isso aí.  
**Tatiana Nogueira:** consultor.  
**Luccas Speranzini:** Aí ele resolve isso. O que acontece depois dessa resolução de de decisão de de ação?  
**Tatiana Nogueira:** Entendi. A gente não tinha decidido isso ainda porque agora a gente tá muito focado em auterviço. Autos serviços, mas pensando em Q3, acho que seria isso. Chegaria no decisões assistidas a uma tarefa pro consultora, o consultor pegaria para atuar ali na troca de garantia e aí a gente tem que ter essa construção. concluiu para onde que eu mando, né? Aí eu não sei, acho que a gente tem que pensar aqui eh se é alguma comunicação que daí a gente mandaria pro cliente para ele continuar, né? Acho que eh poderia ser isso,  
**Luccas Speranzini:** É, eu acho que tem o o acho que a gente tem que entender o o front,  
   
 

### 00:11:05

   
**Tatiana Nogueira:** mas não sei se é através do  
**Luccas Speranzini:** mas principalmente o back aqui.  
**Tatiana Nogueira:** agente.  
**Luccas Speranzini:** aqui que é aonde que tão essas essas regras, né? Tá tá no orquestrador.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Então o o orquestrador ele vai entender que existe uma tarefa a ser concluída por um humano. Enquanto isso, não faço nada.  
**Tatiana Nogueira:** Isso.  
**Luccas Speranzini:** O saiu do agente, saiu a tela, tá tá tá estática lá.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Tarefa concluída, o que fazer, né? O que que o orquestrador vai fazer?  
**Tatiana Nogueira:** É, aí eu acho que vai entrar na régua de comunicação, vai emitir o evento da tarefa concluída e aí que tem que puxar a próxima tarefa de acordo com a ordem lá da BU, né? Porque tem que ser para todas as BU. Então, ah, se depois da troca de garantia é voltar paraa vistoria, aí ele vai eh, sei lá, vai ter o evento de eh troca de garantia concluído e vai acionar o evento de iniciar vistoria. E aí eu entendo que a gente enviaria alguma comunicação pro cliente cair na experiência e fazer a vistoria, entendeu?  
   
 

### 00:12:05

   
**Luccas Speranzini:** Tá.  
**Tatiana Nogueira:** E aí, se ele quiser,  
**Luccas Speranzini:** Então tá tudo,  
**Tatiana Nogueira:** ele fala com a gente de A lá também e volta é sim.  
**Luccas Speranzini:** a gente precisa fazer um stress testing se o nosso orquestrador ele tá preparado para esses diferentes  
**Tatiana Nogueira:** Não,  
**Luccas Speranzini:** cenários,  
**Tatiana Nogueira:** ainda não tá. A gente tem que tem que pensar qual que é a solução ideal,  
**Luccas Speranzini:** né?  
**Tatiana Nogueira:** se é essa que eu falei ou alguma outra. E acho que criar os uses ali, né, do que que pode acontecer. Eh, mas eu acho que daria para ir pro orquestrador, sim. Uma coisa que a gente  
**Luccas Speranzini:** Agora tem um negócio aí que eu acho que quando eu penso nisso,  
**Tatiana Nogueira:** não  
**Luccas Speranzini:** eu acho que a nossa fragilidade enquanto produto, mesmo nessa nova arquitetura, tá nas políticas,  
**Tatiana Nogueira:** dizemão. Você disse.  
**Luccas Speranzini:** não, políticas em geral,  
**Tatiana Nogueira:** Hum.  
**Luccas Speranzini:** política de contrato e política de crédito.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Vamos pensar ainda nesse cenário da troca de garantia. Eh, pensa que eu já fiz praticamente tudo. Eu já rodei e é,  
   
 

### 00:13:03

   
**Tatiana Nogueira:** É, vamos supor que ele trocar a garantia na hora da assinatura, né? Sei lá.  
**Luccas Speranzini:** eu já tenho,  
**Tatiana Nogueira:** M.  
**Luccas Speranzini:** eu já pedi todos os documentos necessários, eu já fiz tudo. O que que essa orquestração de regras de negócio precisava traduzir? Eu rodo, eu precisaria ter uma série de coisas que eu deveria reaproveitar e uma série de coisas que eu deveria revalidar. E aí eu sinto,  
**Tatiana Nogueira:** Por isso que eu falei de ter de cases para ele saber o que fazer.  
**Luccas Speranzini:** é, aí eu sinto que a nossa, o nosso gargalo vai ser na, na, no crio, é isso que tô, no, no, no, no motor de decision, porque ele é meio que uma caixa que depende de várias  
**Tatiana Nogueira:** Sì. M.  
**Luccas Speranzini:** coisas não flexíveis e ele não tem essas inteligências de reaproveitamento desenhadas. Então eu acho que talvez um jeito bom aqui da gente testar isso é pegar vários desses exemplos desses us cases e aí juntar com um o que que precisa ser desenhado no de regras de negócio no orquestrador para ele entender o que tem que ser feito e dois. Qual é o nível de flexibilidade que eu deveria ter no crio para que ele consiga reaproveitar informações do mesmo lead para eventuais mudanças que acontecem no meio do caminho.  
   
 

### 00:14:41

   
**Tatiana Nogueira:** Sim, mas acho que deve ter us que não vai precisar bater de novo no crigo, né?  
**Luccas Speranzini:** Então precisa, a gente precisa estressar esses use case.  
**Tatiana Nogueira:** É.  
**Luccas Speranzini:** Mas da segunda garantia acho que é muito bom, mas tem vários aí que a gente precisa pensar,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** porque o da segunda garantia provavelmente a gente não consegue resolver, ele volta lá pro início,  
**Tatiana Nogueira:** Sim. É,  
**Luccas Speranzini:** então ele tem que rodar o pricing de novo,  
**Tatiana Nogueira:** então é isso que é nesse caso.  
**Luccas Speranzini:** ele tem que rodar política de crédito de novo, ele tem que rodar um monte de coisa de novo.  
**Tatiana Nogueira:** Sim. Nesse caso, sim. E aí acho que a gente tem que ver eh esse esquema de reaproveitar como é que ele, tipo, vai ser pular etapas. Eu, na minha cabeça, assim, ele vai meio que passar por trás, eh, por trás vai passar por tudo, só que a gente vai pulando. Então, tipo, ah, esse case de eh de troca da garantia, ele vai ver, beleza, só preciso trocar a garantia, só que isso mexe no na proposta, no valor que eu posso posso dar para ele. Então, vai rodar crédito de novo.  
   
 

### 00:15:31

   
**Tatiana Nogueira:** Agora, ah, preciso fazer documentoscopia de novo? Não, então eu pulo, eh, preciso fazer biometria,  
**Luccas Speranzini:** Isso.  
**Tatiana Nogueira:** não pula porque tá dentro da validade, né? Tipo de X tem. Então acho que é criar alguma regra disso,  
**Luccas Speranzini:** Isso.  
**Tatiana Nogueira:** mas pr os cas e os casos que a gente provavelmente vai ter algum caso que a gente vai esquecer e aí a gente sempre deixa um guard rail de tipo, ah, daí esse eu transbordo, né? Sei lá.  
**Luccas Speranzini:** Porque acho que a graça é essa. Então, porque quando você começa a pensar nesses uses diferentes, antes a gente se travava porque você ia pensar assim: "p\*\*\*, preciso criar uma telinha ou a minha tela vai ter que ser adaptável para esse novo negócio, né?" Eh, não precisa mais, né? Acho que esse é o negócio. E aí volta na na conversa anterior da multicanalidade. O que deveria acontecer é volta pro agente e aí o agente ele vai saber o que fazer. Porque ele vai ler a orquestração, vai dizer para ele o que tem que ser feito nesse nesse use case especificamente.  
**Tatiana Nogueira:** É, se der pelo a gente aí eu não tenho muito conhecimento, mas tipo, se ele tava lá na conversa com o a gente falando que ele quer trocar a garantia, aí o a gente teria que responder de tipo, ó, beleza, a gente vai fazer o processo aqui e a gente entra em contato novamente quando concluir, sabe?  
   
 

### 00:16:45

   
**Tatiana Nogueira:** Aí seria o agente falando ou se a ouia falar: "Ó, você receberá um WhatsApp do nosso número eh que daí seria a régua de comunicação,  
**Luccas Speranzini:** Isso, isso pra ida do do humano.  
**Tatiana Nogueira:** direcionando ele pro próximo passo."  
**Luccas Speranzini:** Isso é o human que eu tô falando. Aí depois tem que ter a volta.  
**Tatiana Nogueira:** É. Ah, tá bom.  
**Luccas Speranzini:** Entendeu?  
**Tatiana Nogueira:** É, então,  
**Luccas Speranzini:** Aí a  
**Tatiana Nogueira:** mas aí isso que eu tô falando, é já preparando ele paraa volta. Então, tipo, ó, fica atento que você vai ter o retorno ou por eh por WhatsApp,  
**Luccas Speranzini:** volta  
**Tatiana Nogueira:** não sou eu, que não sou eu agente que vou falar com você, tipo, é uma régua de comunicação ou a gente vai querer que o agente, eu não sei se o agente tem esse poder de startar uma conversa ali com o cliente, sabe?  
**Luccas Speranzini:** é mas que acho que isso isso isso para mim ele é menos importante.  
**Tatiana Nogueira:** É detalhe.  
**Luccas Speranzini:** Eu acho que o mais importante é a gente estar preparado para entender que tem que ter uma volta.  
**Tatiana Nogueira:** Uhum. Tá bom.  
**Luccas Speranzini:** Entendeu?  
   
 

### 00:17:31

   
**Luccas Speranzini:** Então é,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** e esse humano, ele pode até não ter que falar com o cliente, né? Então assim, ah, p\*\*\*, segunda garantia,  
**Tatiana Nogueira:** Ah.  
**Luccas Speranzini:** então o agente sabe o que tem que ser pedido, ele só não consegue adaptar o produto ainda,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** mas aí tem que ter alguém lá que cria um novo lead, sei lá o que que ele vai fazer para para conseguir ajustar essa informação.  
**Tatiana Nogueira:** Tá  
**Luccas Speranzini:** Então, tem essa tarefa lá do do humano,  
**Tatiana Nogueira:** bom.  
**Luccas Speranzini:** mas aí depois ele volta, beleza, resolvi essa tarefa, ele volta direto pra gente como um evento, ó, tarefa resolvida agora.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Só que o agente tem todo o backlog do que agora ele precisa, ele já meio que tipo atualizou os próximos passos dele,  
**Tatiana Nogueira:** Угуm.  
**Luccas Speranzini:** porque ele tava tipo na assinatura, ele tem que voltar. Só que aí os próximos passos dele são bem personalizados, né? Porque na verdade ele já tem várias informações, já vai reaproveitar várias coisas, mas talvez ele tenha que pedir outras coisas. Ah, tipo, me passa a placa do teu carro desse dessa nova garantia,  
   
 

### 00:18:30

   
**Tatiana Nogueira:** Угу.  
**Luccas Speranzini:** eh, sei lá. Que mais ele tem? Tem que pedir o garantidor dessa nova  
**Tatiana Nogueira:** É, acho que tem que preparar os promptes também do agente de tipo,  
**Luccas Speranzini:** garantia.  
**Tatiana Nogueira:** ah, quero trocar a garantia, ao invés de já de mandar paraa troca, já pergunta o que precisa, sabe?  
**Luccas Speranzini:** Isso.  
**Tatiana Nogueira:** Eh,  
**Luccas Speranzini:** Na ida e na  
**Tatiana Nogueira:** e aí eu acho que tem que ter na volta. Eu acho que tem que ter a questão da multicanalidade.  
**Luccas Speranzini:** volta.  
**Tatiana Nogueira:** Então, tipo, eu posso dar uma resposta para ele, o retorno de tipo, ó, eh, você precisa clicar aqui e terminar e concluir o que precisa, ou aí seja, sei lá, vamos supor que você já refazer a vistoria, daí vai ter o link lá para pro componente de vistoria para ele refazer a vistoria. Ou você pode continuar a conversa aqui comigo,  
**Luccas Speranzini:** É,  
**Tatiana Nogueira:** aí ele fala com a gente, eu te ajudo, né? É, acho que dá essas  
**Luccas Speranzini:** então tudo se resume ao orquestrador.  
**Tatiana Nogueira:** opções.  
**Luccas Speranzini:** Acho que o ponto é  
   
 

### 00:19:18

   
**Tatiana Nogueira:** E ao agente e ao agente.  
**Luccas Speranzini:** Oi.  
**Tatiana Nogueira:** Acho que o agente também vai direcionar  
**Luccas Speranzini:** Mas o agente ele se se o se a se as regras de negócio estão bem  
**Tatiana Nogueira:** ali.  
**Luccas Speranzini:** estruturadas na orquestração, é como se o orquestrador ele falasse assim: "Identifiquei dentro das 7500 possibilidades,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** qual que é o use case e quais são todas as etapas a partir de  
**Tatiana Nogueira:** Entendi. Daí a gente manda pro agente.  
**Luccas Speranzini:** agora." E aí o agente consegue ler isso,  
**Tatiana Nogueira:** Tá bom. Pode ser.  
**Luccas Speranzini:** mas tudo se resume a que esse essas regras de negócio estejam bem escritas na orquestração. Aí a pergunta que eu ia te fazer é: o que que tem hoje nesse nesse orquestrador? Quais regras estão escritas ali? E e como é que a gente consegue ver isso melhor e o que falta, o que precisa ser  
**Tatiana Nogueira:** Tá, eu acho que tem uma documentação no confluência,  
**Luccas Speranzini:** desenhado?  
**Tatiana Nogueira:** eu vou pegar de passo, mas assim, basicamente como a gente tá focado em alto serviço, o orquestrador ele fala fala a próxima etapa que ele tem que fazer.  
   
 

### 00:20:22

   
**Tatiana Nogueira:** Então, tipo, ah, ele vê que ele concluiu uma etapa e fala: "Ó, agora você tem que fazer biometria". Ah, conclu biometria, agora você tem que fazer dados do Pix, né? Então, basicamente é isso. Ele não tá preparado ainda para multicanalidade, entendeu?  
**Luccas Speranzini:** É que aqui acho que ele não tá preparado, não é para multicanalidade, ele não tá preparado para news cases muito  
**Tatiana Nogueira:** Também, né?  
**Luccas Speranzini:** diferentes.  
**Tatiana Nogueira:** Deixa eu ver se eu acho aqui.  
**Luccas Speranzini:** Então eu acho que essa é a conversa que a gente precisa ter.  
**Tatiana Nogueira:** Tá, vou pegar, vou ver se eu ten a documentação.  
**Luccas Speranzini:** é a é o como escrever a  
**Tatiana Nogueira:** Aí eu peço por  
**Luccas Speranzini:** orquestração de fluxo. Acho que essa essa é a é a inteligência mais crítica aqui.  
**Tatiana Nogueira:** tá. Eh, tem aqui geral. É, vou te passar aqui, tá? Aí depois eu olho com calma também e te mando resumido. Não sei se tem tudo aqui. Daí tem definição de padrões de arquitetura e workflow de tarefas de autoe. É, é, é isso, ó.  
   
 

### 00:21:28

   
**Tatiana Nogueira:** Eu vou compartilhar a tela, mas é basicamente isso. Vou ver com o Renan se tem mais alguma coisa aqui. Esse link que eu te mandei, ele tem um resumão, né? Visão geral do que que é seu orquestrador, eh, os tipos de tarefa, né? taref de usuário automática, eh, do backoffice, tudo alto serviço. E aqui ele tem os o detalhamento. Então, tipo, ó, para etapa de tarefa, tem essa parte, ele vai saber quando tem bassem autorizado, a se concluiu a análise de crédito, a proposta, né? Então, é isso que eu te falei, é a jornada mesmo ali que ele que ele tem, tá?  
**Luccas Speranzini:** É, ele tem uma jornada, né?  
**Tatiana Nogueira:** uma  
**Luccas Speranzini:** Isso deveria, então isso tá mal escrito,  
**Tatiana Nogueira:** jornada.  
**Luccas Speranzini:** na minha opinião, porque ele não deveria ser escrito de forma sequencial,  
**Tatiana Nogueira:** Isso é que esse é de auto equity,  
**Luccas Speranzini:** ele deveria ser escrito de  
**Tatiana Nogueira:** né?  
**Luccas Speranzini:** forma.  
**Tatiana Nogueira:** Esse é de auto equity, porque hoje auto equity determinou essa  
**Luccas Speranzini:** Então,  
**Tatiana Nogueira:** ordem.  
**Luccas Speranzini:** é que é acho que esse é o ponto.  
   
 

### 00:22:31

   
**Luccas Speranzini:** A gente tá escrevendo o nosso fluxo com olhar para trás.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** O que a gente quer escrever é de uma forma diferente. Eh, quase que, tipo, eu dou os parâmetros para ele e ele cria a jornada que for. Eu não, eu não dou as jornadas, eu dou os parâmetros.  
**Tatiana Nogueira:** Mas com base no que o cliente quer fazer, tipo na ordem que ele quiser.  
**Luccas Speranzini:** Não, com base na realidade daquele cliente. Vocês pensa assim:  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** "Na minha cabeça existem literalmente mais de 10.000 possibilidades de jornadas que a gente quer dar para um cliente,  
**Tatiana Nogueira:** Sì.  
**Luccas Speranzini:** que a gente quer dar. Não que o cliente vai seguir, mas que a gente quer dar para ele. A gente deveria ter uma combinação de muitas jornadas.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Quando eu falo que tem uma inteligência para escrever isso, é o seguinte, se você quiser,  
**Tatiana Nogueira:** Угуm.  
**Luccas Speranzini:** você pode escrever 10.000 jornadas, 10.000 1000 fluxos igual você escreveu, escreveu ali,  
**Tatiana Nogueira:** Угу.  
   
 

### 00:23:43

   
**Luccas Speranzini:** acho que não é muito eficiente. Outra coisa é você entender quais são as 10 variáveis que combinadas geram 10.000 1000 jornadas e você escreveu os parâmetros e as condições desses parâmetros para que ele leia cada um desses parâmetros e combine os parâmetros e forme a jornada específica para aquele  
**Tatiana Nogueira:** Tá,  
**Luccas Speranzini:** cliente.  
**Tatiana Nogueira:** mas aí será que aqui não teria que entrar um modelo de 10 para saber qual que seria a  
**Luccas Speranzini:** Não,  
**Tatiana Nogueira:** jornada?  
**Luccas Speranzini:** não, não. É, é, a orquestração vai entender isso, ele vai ler isso.  
**Tatiana Nogueira:** Sim,  
**Luccas Speranzini:** Não tem nada de modelo de DS  
**Tatiana Nogueira:** mas como que o orquestrador vai dizer assim,  
**Luccas Speranzini:** aqui.  
**Tatiana Nogueira:** tipo, ó, para esse cliente eu não vou mandar ele paraa bibliometria agora, não. Vou mandar eh pics, dados  
**Luccas Speranzini:** Ele vai ler o parâmetro A,  
**Tatiana Nogueira:** pics.  
**Luccas Speranzini:** ele vai ler o parâmetro B, ele vai ler o parâmetro C, ele vai ler o parâmetro D, ele vai juntar isso e aí isso aqui vai se decompor  
**Tatiana Nogueira:** Uhum.  
   
 

### 00:24:44

   
**Luccas Speranzini:** numa próxima etapa para ele, entendeu?  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Não tem, não tem DS aqui.  
**Tatiana Nogueira:** Tá.  
**Luccas Speranzini:** É tipo,  
**Tatiana Nogueira:** Ah, não,  
**Luccas Speranzini:** é escrita de código isso que eu tô  
**Tatiana Nogueira:** mas entendi. Mas aí você tá pensando em ter uma jornada por perfil.  
**Luccas Speranzini:** falando,  
**Tatiana Nogueira:** Então, tipo, ó, para top eu vou mandar essa ordem, para first low manda essa ordem ou  
**Luccas Speranzini:** não é?  
**Tatiana Nogueira:** não?  
**Luccas Speranzini:** Pro pra realidade daquele momento daquele cliente de novo. Vamos voltar. Eh, eu tenho um parâmetro que fala mesma garantia ou não. Eu tenho um parâmetro que fala documentos recebidos. Eu tenho um parâmetro que fala eh first lutop.  
**Tatiana Nogueira:** Ah, entendi.  
**Luccas Speranzini:** Eu tenho, então assim, tenho 20 parâmetros com diferentes variáveis para cada um desses parâmetros.  
**Tatiana Nogueira:** Uhum. Uhum.  
**Luccas Speranzini:** Aí no primeiro parâmetro eu descobri que, bom, tava na mesma garantia, né? Porque ele tava a garantia um, aí do nada garantia mudou.  
**Tatiana Nogueira:** Uhum.  
   
 

### 00:25:49

   
**Luccas Speranzini:** Deveria ter um parâmetro que uma variável que é essa. Garantia mudou ou não mudou? Mudou.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Aí o orquestração vai ler isso.  
**Tatiana Nogueira:** Ah, não.  
**Luccas Speranzini:** Mudou.  
**Tatiana Nogueira:** Isso beleza.  
**Luccas Speranzini:** Aí ele vai combinar com todo o resto que ele já sabe que que documentos eu tenho  
**Tatiana Nogueira:** Sim. De pulo tal coisa.  
**Luccas Speranzini:** recebido.  
**Tatiana Nogueira:** É.  
**Luccas Speranzini:** O output dessa combinação.  
**Tatiana Nogueira:** É isso assim.  
**Luccas Speranzini:** É isso que eu tô te falando.  
**Tatiana Nogueira:** Sim.  
**Luccas Speranzini:** Mas é que isso é muito diferente do que tá escrito ali.  
**Tatiana Nogueira:** É que o que eu tava entendendo é que você não é porque a gente não construiu isso  
**Luccas Speranzini:** Tati.  
**Tatiana Nogueira:** ainda, entendeu? Eh, não tem refluxo ainda, não tem nada, né? Tipo, tem o cara no caminho  
**Luccas Speranzini:** Eu não tô dizendo que tá errado.  
**Tatiana Nogueira:** feliz.  
**Luccas Speranzini:** Eu tô dizendo que a gente precisa pensar muito bem como escrever isso,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** porque senão você vai escrever 10.000.  
   
 

### 00:26:28

   
**Tatiana Nogueira:** Assim.  
**Luccas Speranzini:** 1000 jornadas na orquestração e ninguém nunca vai conseguir fazer  
**Tatiana Nogueira:** Sim, entendi.  
**Luccas Speranzini:** essa gestão desse  
**Tatiana Nogueira:** É porque que porque daí foi aquele foi o que eu falei,  
**Luccas Speranzini:** orquestrador.  
**Tatiana Nogueira:** a gente vai ter que ter um guard rail porque algum cenário vai escapar e o orquestrador não vai saber tomar a decisão, né?  
**Luccas Speranzini:** Por isso que eu acho que tem formas mais inteligentes de escrever isso.  
**Tatiana Nogueira:** Então tem que saber se Uhum.  
**Luccas Speranzini:** Ao invés de fazer 10.000,  
**Tatiana Nogueira:** Tá.  
**Luccas Speranzini:** você entende quais são os 20,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** os 30 ou 50 parâmetros necessários para combinar nas 10.000 jornadas. E na verdade é uma leitura de código,  
**Tatiana Nogueira:** Sim.  
**Luccas Speranzini:** é um monte de if, né?  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** If a igual a if a if a if a.  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** E aí, beleza? No final você tem uma  
**Tatiana Nogueira:** Sim, nesse cenário, beleza. Dá pra gente pensar alguma escrita aí mais inteligente.  
   
 

### 00:27:08

   
**Tatiana Nogueira:** É que eu tava pensando que tipo do first lowan,  
**Luccas Speranzini:** combinação?  
**Tatiana Nogueira:** eu cheguei para fazer o primeiro, você também chegou. No meu caso, vai ser ordem A, B, C, D, E. Na sua ordem vai ser A, J, H, sabe? Tipo, eu tava entendendo que era o a primeira experiência seria diferente por usuário, mas eu tô entendendo que é o contorno ali, tipo, eh, entendi. Tá bom, faz sentido sim. E acho que dá para pensar assim, eu vou me juntar lá com o time de tec e aí a gente pode fazer uma proposta aí para levar pro Sérgio. Você tá pensando fazer como? Você quer que eu faça algum slide? Você vai fazer aí o complemento?  
**Luccas Speranzini:** Então, acho que a discussão é essa, tá? Eh, eu acho que aí a discussão é essa.  
**Tatiana Nogueira:** tá mostrar como a gente tá se preparando pro futuro ali e a estratégia  
**Luccas Speranzini:** Então, é, então a discussão é,  
**Tatiana Nogueira:** para  
**Luccas Speranzini:** eu acho que é como escrever as regras de negócio na orquestração e  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** como o resto da arquitetura tá preparada para receber todas essas essas esses outputs dessa orquestração.  
   
 

### 00:28:17

   
**Luccas Speranzini:** Então,  
**Tatiana Nogueira:** Tá bom.  
**Luccas Speranzini:** o um é uma discussão legal para ter com o Sérgio, porque ele é muito inteligente nisso. É, o como escrever isso é complexo para cacete. Eu acho que é simples. E o dois aí que eu preciso da ajuda técnica aqui. É, se a gente já tá preparado para em todos os os aspectos para reagir a uma determinada orquestração ou se precisa ou se tá faltando alguma coisa ainda. Então, por exemplo, a gente já sabe que não necessariamente eu tô preparado enquanto agente conversacional para conseguir eh ler a orquestração de fluxos.  
**Tatiana Nogueira:** É, eu acho que não. Eu tenho que confirmar com o Decker,  
**Luccas Speranzini:** Isso não tá.  
**Tatiana Nogueira:** tá? Acho que não.  
**Luccas Speranzini:** Isso,  
**Tatiana Nogueira:** De repente olha até pena colocar ele no papo, não sei. Mas eu falo com ele antes, tá? Eu acho que não,  
**Luccas Speranzini:** isso,  
**Tatiana Nogueira:** porque ele vai ter que criar agentes para nova jornada, né? Eh, então ele vai ter que se conectar ao nosso orquestrador.  
**Luccas Speranzini:** isso.  
   
 

### 00:29:25

   
**Tatiana Nogueira:** Ele só criar muito entre aspas, né?  
**Luccas Speranzini:** E acho que é meio que é um pairing aqui, né? Porque o orquestrador,  
**Tatiana Nogueira:** Mais  
**Luccas Speranzini:** essa mesma inteligência da escrita do Confluence lá, eh, no final é esse confluence que ele precisa ler, mas é esse esse confluence com 10.000 jornadas possíveis,  
**Tatiana Nogueira:** o que a gente tem hoje,  
**Luccas Speranzini:** né?  
**Tatiana Nogueira:** o orquestrador ele sabe jogar paraas etapas ou tipo descartar, entendeu? O sinal que tem que descartar e agora amanhã ele vai saber jogar pro consultor no fluxo de fallback. por enquanto. É isso que ele sabe fazer. Agora a gente vai ter que ensinar e eh o que a gente vai ensinar em Q2 é acenar os outros componentes lá que a gente vai trazer. Eh, ensinar a identificar que é um topup também para direcionar a jornada. Eh, e ensinar quando o cliente quer cartão de crédito. É basicamente isso aí. em Q3 entra toda essa estrutura que você tá falando que a gente realmente tem que estruturar de como que ele vai saber quando joga pro agente de volta, quando ele recebe, eh, para onde ele devolve o cliente, né, em qual etapa do processo.  
   
 

### 00:30:27

   
**Tatiana Nogueira:** Isso a gente não discutiu. E aí, beleza, vou puxar essa discussão pra gente levar com  
**Luccas Speranzini:** Tá? Então são duas dimensões de  
**Tatiana Nogueira:** Sérgio.  
**Luccas Speranzini:** inteligência que o orquestrador tem que ser capaz de gerar de ação. Uma dimensão é o que fazer e a outra  
**Tatiana Nogueira:** Uhum. Eu para onde jogar?  
**Luccas Speranzini:** e eu acho que para para qual canal ou para qual fluxo seguir,  
**Tatiana Nogueira:** Qual canal?  
**Luccas Speranzini:** né?  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** Ou para quais fluxos adaptar. Então, eh,  
**Tatiana Nogueira:** Угуm.  
**Luccas Speranzini:** ou na verdade é, ele só tem que fazer a primeira e o resto se adapta a ele, né? Eh, porque não é uma responsabilidade do orquestrador dizer o canal.  
**Tatiana Nogueira:** Então aí seria aquele assunto que a gente deixou morrer, que era o modelo de DS de convencimento, que diria o canal também.  
**Luccas Speranzini:** É, mas eu acho que do do jeito que o agente conversacional tá indo, provavelmente ele é o prioritário sempre, sabe?  
**Tatiana Nogueira:** Угуm.  
**Luccas Speranzini:** Eu tento falar com ele. Eu só preciso trigar aqui a aí volta lá naquele ponto que a gente tava falando no início, que é essa orquestração só precisa saber que na verdade se ele saiu do do conversacional, em que momento ele essa essa tarefa foi concluída.  
   
 

### 00:31:51

   
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** para que ele possa voltar. E e na verdade ele não precisa sair do conversacional,  
**Tatiana Nogueira:** É isso.  
**Luccas Speranzini:** né? Isso que eu tô falando tá errado. Ele pode continuar porque o conversacional pode ficar não,  
**Tatiana Nogueira:** É tipo, vou voltar aqui em breve,  
**Luccas Speranzini:** ele pode continuar. Na verdade, assim, tipo, eh, imagina assim,  
**Tatiana Nogueira:** né?  
**Luccas Speranzini:** eu sempre pego um exemplo para mim, o melhor de todos, que faz um tempão já de de atendimento ao cliente com IA, que eu vi que era de um, depois eu vou te mandar lá, que é de um de uma demo que fizeram no Gemini lá atrás.  
**Tatiana Nogueira:** Mhm.  
**Luccas Speranzini:** E basicamente ele fala assim: eh, em algum momento o o agente ele não sabe responder, só que ele tem 10 etapas que ele precisa concluir ainda. Tem uma que ele não sabe fazer. Ao invés de parar e falar assim: "Agora vou te mandar para um outro fluxo", humano, ele fala: "Beleza, vamos resolver as outras nove". Ao mesmo tempo, ele jogou pro back humano, back dele falando assim: "Ah, preciso de uma informação, eu preciso tomar uma decisão sobre desconto que ele não pode tomar sozinho".  
   
 

### 00:32:58

   
**Luccas Speranzini:** Aí o humano enquanto ele tá falando isso nisso ele tá falando lá e ele tá falando também com o humano. É muito f\*\*\*. E ele tá falando com o humano e ao mesmo tempo, porque ele é ele é capaz de fazer as duas coisas ao mesmo tempo que o humano não consegue.  
**Tatiana Nogueira:** Sim,  
**Luccas Speranzini:** Então ele  
**Tatiana Nogueira:** quando tiver automatizado, né, vai ser isso. Então, por exemplo, ah, precisa, eh, ele quer trocar a garantia. Eh, hoje a gente vai mandar por um consultor fazer isso,  
**Luccas Speranzini:** vai  
**Tatiana Nogueira:** mas quando a gente automatizar ali, eh, espera um instante que eu estou fazendo a troca da garantia. E aí ele continua na conversa e ele vai falar: "Ó, concluído, agora você precisa refazer a vistoria, clica aqui, né? Eh, ou me manda a foto dos veículos aqui do veículo aqui. Eh, acho que seria algo nessa linha.  
**Luccas Speranzini:** tô querendo dizer é enquanto quanto essa atividade tá acontecendo e ele tá falando de outras coisas lá,  
**Tatiana Nogueira:** Isso por trás tá trocando a garantia. Ah,  
**Luccas Speranzini:** entendeu?  
**Tatiana Nogueira:** pode ser, pode ser.  
**Luccas Speranzini:** É isso, tipo, ele tá tentando ainda convencer,  
   
 

### 00:33:51

   
**Tatiana Nogueira:** Tá bom.  
**Luccas Speranzini:** ele tá ele tá tentando fazer o pcel,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** ele tá fazendo n coisa. É que essas coisas não são sequenciais. Nossa cabeça tende a pensar de forma sequencial.  
**Tatiana Nogueira:** É, sim.  
**Luccas Speranzini:** É o humano pensa assim, mas quando você coloca o agente,  
**Tatiana Nogueira:** Uhum.  
**Luccas Speranzini:** ele não é sequencial. Ele pode fazer as coisas ao mesmo tempo.  
**Tatiana Nogueira:** Entendi.  
**Luccas Speranzini:** Ele pode paralisar 10.000 1 atividades ao mesmo tempo.  
**Tatiana Nogueira:** Uhum. Tá. Vou pensar nesses cenários aí.  
**Luccas Speranzini:** Eh,  
**Tatiana Nogueira:** E eu ainda não tô enxergando como que eu vou fazer essa escrita melhor, mas eu vou puxar um papo com a Auréliia que eu vi que ele tá na agenda. Aí eu peço uma ajuda para ele.  
**Luccas Speranzini:** eu vou eu vou puxar esse papo que ele também me mandou mensagem que ele viu a agenda.  
**Tatiana Nogueira:** Ah, beleza. Podear.  
**Luccas Speranzini:** Aí eu a gente falar nós nós três aí.  
**Tatiana Nogueira:** Acho que uma hora pelo menos aí uma horinha.  
**Luccas Speranzini:** É, acho que é por aí,  
**Tatiana Nogueira:** Tá bom. Aí a gente vai combinando ali de estruturar.  
**Luccas Speranzini:** mas eu só marquei pro imperson, acho, né? Então tem tempo ainda para pensar.  
**Tatiana Nogueira:** Ah, sim. Tem mais quase duas semanas.  
**Luccas Speranzini:** Tá bom,  
**Tatiana Nogueira:** Fechado.  
**Luccas Speranzini:** valeu.  
**Tatiana Nogueira:** Obrigada. Bom, moço.  
   
 

### A transcrição foi encerrada após 00:34:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr