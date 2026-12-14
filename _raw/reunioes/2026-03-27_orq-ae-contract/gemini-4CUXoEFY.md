# ð Observações  

 27 de mar. de 2026

## Orq \< \> AE \<\> Contract

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [Orq \< \> AE \<\> Contract](https://www.google.com/calendar/event?eid=NDVlbmZ2ZnM2cXFodmdxYjBhM2Q5Y3BhdjggcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.4qn11o2quojr) 

  

### Resumo

Fechamento do fluxo de Contratos BSP e a nova arquitetura para desacoplar a BSP Contracts foram discutidos, focando na responsabilidade do componente e na natureza assíncrona da geração de contratos.  
  
**Fechamento do Fluxo de Contratos**  
A migração para uma nova arquitetura, usando um orquestrador para substituir a lógica interna do Contrato BSP, foi abordada. Foi identificado que o *onboarding* precisa ser alterado para uma API para BUs informarem dados adicionais não presentes na plataforma.  
  
**Responsabilidade e Fluxo Assíncrono**  
Foi debatida a responsabilidade de iniciar a intenção do contrato, confirmando que o processo ocorre no *back-end* via uma rota de BFF. Uma diferença crítica foi a natureza assíncrona do *end point* de criação de contrato da BSP, exigindo que as etapas de *onboarding* e *generation* ocorram sob um *loading* genérico.  
  
**Definição de Etapas e Desacoplamento**  
Decidiu-se que a tela de assinatura do contrato só será habilitada na 3ª etapa, após o orquestrador escutar o evento de conclusão da BSP. O não acoplamento da BSP Contracts a eventos do orquestrador foi uma decisão para evitar complexidade e viabilizar um estudo de refatoração para desacoplar o sistema.

### Detalhes

  - **Fechamento do Fluxo de Contratos BSP e Nova Arquitetura**: A reunião focou no fechamento do fluxo do Contrato BSP e na migração para uma nova arquitetura, orquestrada via orquestrador, substituindo o que o contrato fazia internamente. Foi identificado que o \*onboarding\* pode ter dados variáveis não presentes na plataforma, o que exige que o \*onboard\* seja alterado para uma API para permitir que as BUs informem dados adicionais via API. A responsabilidade de cada etapa do processo foi levantada como um ponto crucial de discussão ([00:00:00](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.kgsbfgmnishm)).
  - **Responsabilidade de Componentes no Fluxo de Contratos**: Foi discutida a responsabilidade de iniciar a intenção do contrato, com Renato Filippelli inicialmente entendendo que o \*front-end\* precisaria chamar uma API, similar ao que acontece com biometria e documentoscopia. Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva argumentaram que a operação ocorre no \*back-end\* e que o \*front-end\* não é dependente para iniciar o componente, mas sim para orquestrar uma rota de BFF que executa a ação. O \*front-end\* precisa apenas de um valor, como o ID da intenção, para renderizar o componente e o processo inteiro acontece no \*back-end\* ([00:05:44](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.o7di4utalkpu)) ([00:08:58](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.phc0nnb1fttx)).
  - **Carregamento de Informações pelo Microfrontend**: Questionou-se como o microfrontend carregaria informações necessárias, como um \*Bill ID\*, se elas não estivessem materializadas. Aurelio Saraiva explicou que o \*front-end\* sempre consultará, pois precisa do ID para renderizar o componente, mas que a dependência para \*gerar\* a intenção não existe, sendo uma dependência apenas da forma como o fluxo está desenhado atualmente ([00:06:56](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.2h9wamd97dfg)). O processo no \*back-end\* pode ser iniciado anteriormente, sem depender do \*front-end\* para gerar a intenção ([00:08:00](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.hele9m3wonmk)).
  - **Natureza Assíncrona do End Point de Contrato da BSP**: Uma diferença crítica entre o microfrontend de contratos e os de biometria e documentoscopia foi identificada: a BSP criou o \*end point\* de forma assíncrona para a criação de contrato. Marcelo Rodrigues (Marcelinho) destacou que a tela de \*loading\* se estenderia por duas etapas, \*contract onboarding\* e \*contract generation\*, porque a intenção é gerada de forma assíncrona ([00:09:56](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.7i1qt1txwmqc)). Entretanto, Renato Filippelli esclareceu que a API de contrato retorna o ID de plataforma (CCN CCB) de forma síncrona, e o microfrontend de contratos já gerencia o \*loading\* assíncrono do status do processo ([00:11:02](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.ooffiiy7gs7n)).
  - **Revisão da Necessidade do Step de Contract Onboarding**: Com a confirmação de que o \*end point\* retorna o ID de forma síncrona e o componente de contrato lida com o assíncrono, Aurelio Saraiva questionou a necessidade de uma etapa separada chamada \*Contraction boarding\* ([00:11:02](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.ooffiiy7gs7n)). Contudo, Renato Filippelli lembrou que esses \*steps\* são definidos e gerenciados pela BSP, e a existência deles se deve ao fato de que o ecossistema de contrato está altamente acoplado ([00:11:54](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.wqblw9k97d2f)).
  - **Fluxo de Geração e Assinatura de Contrato**: Marcelo Rodrigues (Marcelinho) justificou a necessidade do \*step\* de \*Contract onboarding\* a partir da perspectiva do \*back-end\*, pois é necessário enviar informações adicionais para gerar o contrato, embora a BSP vá buscar os dados na \*LAP\* ([00:14:08](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.8so1c5xps1h4)). Foi confirmado que a intenção da criação do contrato deveria ser chamada pelo \*autoact longs\* ([00:14:56](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.wa87ifsye1vp)). Marcelo Rodrigues (Marcelinho) argumentou que a separação entre \*Contract Onboarding\* (iniciada pelo \*autoact longs\*) e \*Contract Generation\* (finalizada pela BSP de forma assíncrona) era necessária para evitar um cenário onde um componente inicia e outro completa a tarefa ([00:16:17](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.nayh1mn4mixr)).
  - **Definição da Etapa de Habilitação da Tela de Contrato**: Foi decidido que a tela de assinatura do contrato (\*Contract Signature\*) só será habilitada na terceira etapa do processo. As duas etapas anteriores (\*Contract Onboarding\* e \*Contract Generation\*) ocorrerão sob um \*loading\* genérico, com a BSP Contracts criando a pendência (\*pending\*) e trocando para aprovado (\*approved\*) ou rejeitado (\*rejected\*) de forma assíncrona ([00:18:27](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.quitfhsotfcy)). O orquestrador escutará o evento de conclusão (\*completed\*) para prosseguir, ignorando o estado pendente ([00:19:18](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.ieyn2gv00pmx)).
  - **Desacoplamento e Refatoração Futura da BSP Contract**: Aurelio Saraiva expressou a necessidade de, futuramente (depois do Q2), desenhar uma solução para desacoplar o sistema de contratos, especificamente em relação a \*Contrato\*, \*Gravame\*, \*Desembolso\* e \*Onboard\* ([00:22:26](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.muitvgsf1vzx)). A complexidade atual e o alto acoplamento impedem a flexibilidade, como a capacidade de mover a assinatura do contrato para o início e o desembolso para o final do processo ([00:23:15](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.ipw36oo0s6yc)) ([00:24:50](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.7zx0im488wqo)).
  - **Rejeição da Reação a Eventos para Evitar Acoplamento**: A equipe decidiu não implementar a regra para a BSP Contracts reagir a eventos do orquestrador (\*step events\* ou \*LAP events\*) para evitar maior acoplamento no sistema ([00:25:53](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.ohg0emfcm5rb)). A sugestão foi manter o controle de estado do lado da BSP, conforme trabalham hoje, mas que eles devem notificar o \*LAP step\* sobre as ações que estão realizando. Dessa forma, o orquestrador só orquestraria até o \*Contract onboarding\*, aguardando a finalização do processo pela BSP ([00:27:49](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.g5ibnb39fki)) ([00:29:31](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.fyjfn3slk4f)).
  - **Complexidade Atual da BSP Contract**: Aurelio Saraiva enfatizou que o serviço da BSP Contract já possui grande complexidade devido a múltiplas bifurcações (\*bifurcações\*), gerenciando produtos antigos e novos, e que a adição de novas lógicas de reação a eventos aumentaria a dificuldade de refatoração futura ([00:30:22](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.gk9f4jhvd42m)) ([00:32:40](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.i4o3ssbrsjkj)). O objetivo para esta primeira entrega é manter o orquestrador de fora do contexto interno da BSP e iniciar um estudo para um desacoplamento completo ([00:31:16](https://docs.google.com/document/d/13bWAJm7_KbRSqdUu9BA-c4e05lwnQhTtr784CUXoEFY/edit?ouid=108913238464406425154#heading=h.lrzi5d609zr)).

### Próximas etapas sugeridas

  - \[Renato Filippelli\] Verificar Desenvolvimento: Consultar Henrique sobre o status de desenvolvimento da lógica de orquestração do contract boarding.
  - \[Aurelio Saraiva\] Iniciar Discovery: Iniciar processo de discovery para definir a estratégia de desacoplamento do serviço BSP Contract.
  - \[Renato Filippelli\] Sintetizar Discussão: Sintetizar os pontos de discussão sobre a manipulação do BSP Contract e compartilhar no Slack.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TAwAA8nVJsJdOp9bizBTDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 27 de mar. de 2026

## Orq \< \> AE \<\> Contract - Transcrição

### 00:00:00

   
**Marcelo Rodrigues (Marcelinho):** Bom dia.  
**Renato Filippelli:** E aí, tudo bem?  
**Marcelo Rodrigues (Marcelinho):** Tranquilo, hein? Você  
**Renato Filippelli:** Seestou  
**Marcelo Rodrigues (Marcelinho):** estou  
**Renato Filippelli:** eh F contract BS.  
**Marcelo Rodrigues (Marcelinho):** bom dia.  
**Aurelio Saraiva:** Tudo bom?  
**Renato Filippelli:** Bom dia.  
**Marcelo Rodrigues (Marcelinho):** Tudo bem?  
**Renato Filippelli:** Boa. Aqui é mais a gente fechar o fluxo ali de do BSP Contract, né? Eh, então a gente tem esses steps que a gente acabou mapeando, que antes contract fazia do lado deles, mas a gente vai orquestrar via orquestrador, certo?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** Que que a gente identificou ali? Eh, o horário trouxe, né, que o onboarding pode ter diferentes dados e que ainda não esteja em plataforma. Isso acaba engessando o processo de migrar para essa nova arquitetura. E aí a gente mudando o Pokon board para ser uma API e caso a BU precise informar algum dado a mais ela passa via PI. Certo?  
**Aurelio Saraiva:** É isso  
**Renato Filippelli:** Beleza.  
**Aurelio Saraiva:** aí.  
**Renato Filippelli:** Aí um ponto que que o Renan trouxe até o Marcelinho complementou é a responsabilidade de cada step, né?  
   
 

### 00:05:44

   
**Renato Filippelli:** Então, vamos dizer assim, esse contrabarding, eu entendo que o front eh o front vai ter que chamar um API.  
**Marcelo Rodrigues (Marcelinho):** Ну, ну noка No caso do contrat, acho que não. Acho que é o back mesmo,  
**Renato Filippelli:** Então, mas aí aí é a intenção de de fazer a assinatura, né?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** Se a gente for levar em consideração do que acontece biometria e documentoscopia, o front que faz essa, ele que chama essa rota no backend, que o back end que executa essa etapa de criar  
**Aurelio Saraiva:** Sim, mas a mas a operação ocorre no backend,  
**Renato Filippelli:** o Isso  
**Aurelio Saraiva:** tá? Não,  
**Marcelo Rodrigues (Marcelinho):** É diferente,  
**Aurelio Saraiva:** mas mas aí que tá,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** eu acho que isso que a gente tem que separar, tá? Não é porque o front tá chamando uma rota de BFF que ele tá chamando a ação, sabe?  
**Marcelo Rodrigues (Marcelinho):** Iso.  
**Aurelio Saraiva:** É uma questão de de organização ali. Eu não preciso do frontend para iniciar a operação, sabe? Eh, sei lá, eu poderia eu poderia criar a intenção duas etapas antes, né, e o BFF só consultar o Bill ID lá da da intenção e carregar, ou seja, não preciso carregar, ou seja, não existe dependência eh de front end para iniciar o componente, sabe?  
   
 

### 00:06:56

   
**Aurelio Saraiva:** Então, é que assim, é da forma como a gente tá desenhando a jornada, a gente tá chamando o BFF no momento que eu que eu chego naquela etapa. Mas assim, mas eu poderia executar esse processo uma etapa antes.  
**Renato Filippelli:** Mas eh como que o microfrontend vai carregar a informação referente a esse BID, por exemplo?  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** Porque o o hoje a gente não tem materializado,  
**Aurelio Saraiva:** não, assim,  
**Renato Filippelli:** né? não consegue devolver pro BFF essa informação.  
**Aurelio Saraiva:** não, assim, eh, sempre, sempre vai ter, tá? Sempre vai ter o front end chamando, tá? Então, o front end ele vai ele vai consultar assim, o front end ele precisa pegar o bio ID, certo? para poder renderizar o componente de biometria, ele precisa eh consultar qual que é o dogmontoscopia. É o docedi não,  
**Renato Filippelli:** Dói.  
**Aurelio Saraiva:** do eh ele precisa para poder iniciar o componente, tá? Eh, mas assim, muito por causa que a gente não tem na no frontend, mas é assim, se eu tivesse ele no local storage, assim, eu poderia iniciar o componente, não me impede.  
   
 

### 00:08:00

   
**Aurelio Saraiva:** Eu poderia, inclusive, né, por exemplo, pensando em alguma, em outros cenários aqui, eu poderia pegar o BID, eh, e passar na URL e ele carregar, ele vai est normalmente. Eu poderia ter criado anteriormente e redirecionar o cliente já com uma uma query string lá, né, que passa o bio ID ou do ID e ele injeta no componente, ele carrega, sabe? Então assim, não existe uma dependência do front para gerar intenção, existe uma dependência da forma como a gente tá desenhando aqui. Então, se eu tiver uma outra experiência completamente diferente, né, eh não necessariamente significa que o front end vai gerar, tá?  
**Renato Filippelli:** Beleza? Isso muda um pouquinho como que a gente tava desenhando aqui a estrutura também do de biometria e documentoscopia. Querendo ou não, o fronte ele realiza essa ação em no backend,  
**Aurelio Saraiva:** Não, não, não, não. Tá,  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** e tá tudo bem. Tá, Renato. Tá tudo bem. O,  
**Renato Filippelli:** Uhum.  
**Aurelio Saraiva:** eh,  
**Renato Filippelli:** Você tá falando mais  
**Aurelio Saraiva:** tá tudo bem.  
   
 

### 00:08:58

   
**Aurelio Saraiva:** O front é assim, tá tudo bem o front carregar esse esse ponto,  
**Renato Filippelli:** evolução.  
**Aurelio Saraiva:** porque é necessário, sabe? Mas a o que eu quero dizer é que assim, tudo acontece no backend. Frontend só tá orquestrando uma rota de BFF que tá executando uma ação,  
**Renato Filippelli:** Uhum.  
**Aurelio Saraiva:** sabe? Por frontend tanto faz. Ele só precisa do valor, sabe? Não é o frontend que tá eh executando a intenção, ele só tá, na verdade, chamando uma rota que eh que vai delegar pro back end. O back end vai fazer isso aí, tá? E quando eu tô falando de contract, tá? O microfone de de contract é a mesma coisa, cara. Eu tô gerando a intenção no backend, que eu poderia tá eh eh antes de inicializar o componente de de contract, né? Eu poderia ter um loading ali, que é, cara, espera eu terminar de carregar o a intenção, né? eh antes de de mostrar o componente de contract, porque eu preciso do contract ID ali, né? Eh, então assim, o processo o processo é o mesmo, não mudou muito.  
   
 

### 00:09:56

   
**Aurelio Saraiva:** Que que complica aqui no caso do do microfront de contex, tá? É que a BSP criou o end point de forma assíncrona,  
**Marcelo Rodrigues (Marcelinho):** Зат  
**Aurelio Saraiva:** diferente de biometria e e documentoscopia que eu recebo de forma síncrona esse essa informação. E lá ele tá de forma síncrona. Tá? Então essa é é o ponto de de diferença aqui, tá? Que que ficou bem diferente do do dos demais, tá? Então agora o frontend ele vai ter que bater numa rota do autoet longs ali para criar uma intenção lá no digamos assim no no contract, né? Só que de certa forma ele vai ter que ficar fazendo um pull para verificar se já tá OK.  
**Marcelo Rodrigues (Marcelinho):** Isso é, inclusive até na planilha eu coloquei aqui, tá? Eu acho que essa tela de loading, ela vai perdurar por dois itens, né? Ó, porque aqui a gente tá falando, ó, de contract onboarding e contract generation, a gente deu esse nome de onboarding aí da intenção, né?  
**Renato Filippelli:** Eh, mas assim, eh, só deixa eu voltar um pouquinho, desculpa.  
**Marcelo Rodrigues (Marcelinho):** M.  
   
 

### 00:11:02

   
**Renato Filippelli:** Hoje quando a gente chama API de contract, ele gera um ID de plataforma que é o CCN CCB. E quem gerencia o loading do status assin do processo é o microfrontend de contracts. Ele já tem essa capacidade. Então, o que que eu quero dizer? Eh, a intenção, a geração da intenção do de contrato, a gente já tendo o retorno desse ID, a gente já pode chamar o microfront, ele já tem o loading preparado do lado  
**Aurelio Saraiva:** Ah, então, ah, então se eu carrego mes frontend mesmo com de forma síncrona com,  
**Renato Filippelli:** deles.  
**Aurelio Saraiva:** é, por exemplo, é, vamos, vamos lá. Quando eu chamo BSP contract, tá, para fazer intenção, o processo de criação de contrato é é assíncrono, mas o end point já retorna o ID,  
**Renato Filippelli:** Perfeito.  
**Aurelio Saraiva:** correto? Então,  
**Renato Filippelli:** Isso de forma  
**Aurelio Saraiva:** retorno o ID de forma síncrona, né? De qual forma?  
**Renato Filippelli:** síncrona.  
**Aurelio Saraiva:** Então, com esse ID eu já consigo distanciar o componente,  
**Renato Filippelli:** Exato.  
**Aurelio Saraiva:** tá?  
   
 

### 00:11:54

   
**Renato Filippelli:** E aí o componente já se trabalha esperando os processos da Sync.  
**Aurelio Saraiva:** ele já sabe, já sabe esperar o processo do assíncro dele, tá? Então assim, olhando por esse cenário aqui, tá? Eu não preciso de uma etapa chamada contraction boarding,  
**Renato Filippelli:** Isso.  
**Aurelio Saraiva:** porque para mim o princípio aqui é o mesmo de documentoscopia e biometria, porque assim, eu vou carregar o componente, o front aind ele deveria lá eh numa etapa antes de carregar o componente, né, chamar o BFF, né, com essa informação eh e renderizar o componente, assim como acontece biometria e documentoscopia. Então, teoricamente, para mim parece a mesma coisa até  
**Renato Filippelli:** Ponto é que o ponto é que esses steps são de  
**Aurelio Saraiva:** aqui.  
**Renato Filippelli:** BSP e eles que gerenciam esses steps.  
**Aurelio Saraiva:** Isso. Mas assim, ó, vamos lá. Por que que por que que BSP tá com esses steps aí, tá? Esses steps não deveriam ser deles, tá? Eles estão lá, tá lá dentro temporariamente por causa que todo o ecossistema de contract tá tudo amarrado. Ou seja, eu não consigo ir ali e dizer: "Olha, agora eu quero faço assinatura via eh eh via orquestrador, agora eu quero que faça o a o desembolso, agora eu quero que faça o gravame. Agora eu quero que faça o onboard".  
   
 

### 00:13:06

   
**Aurelio Saraiva:** Eu não consigo controlar isso dentro. eu não consigo controlar nem a política que roda lá dentro do do dessas etapas aqui. Então assim, esse esses stepes estão lá dentro por causa que o sistema tá altamente acoplado lá depois da da assinatura do contrato. Então é é só uma questão pra gente conseguir receber esses step do lado de cá, né, eles notificar a gente, né, do que acontece por conta desse processo, tá? Mas assim, não deveria ter essa amarração lá com um cenário que a hora que a gente for mexer em contras, né, eh, a gente deveria ter separado e esses step deveria estar sendo controlados de forma independente. Faz sentido?  
**Renato Filippelli:** não faz.  
**Aurelio Saraiva:** Compreendeu?  
**Renato Filippelli:** Eh, a minha dúvida é como que a gente vai conseguir identificar se a gente criou a intenção ou não. Por isso que precisa de um step, no meu ponto de vista,  
**Aurelio Saraiva:** Mas é e a mesma coisa com biometria, como é que você faz?  
**Renato Filippelli:** é a mesma coisa. Lá tem o step de biometria, não sei o quê. Eh,  
**Aurelio Saraiva:** Mas tem um mas tem um biometri on boarding  
**Renato Filippelli:** cadê?  
   
 

### 00:14:08

   
**Marcelo Rodrigues (Marcelinho):** Então,  
**Renato Filippelli:** Não,  
**Aurelio Saraiva:** também.  
**Renato Filippelli:** ele é o coleta de biometria já.  
**Aurelio Saraiva:** É a mesma coisa.  
**Renato Filippelli:** É isso.  
**Aurelio Saraiva:** coleta de de assinatura do contrato.  
**Renato Filippelli:** Mas é é que o ponto é que esse é do pessoal de Best Pay,  
**Aurelio Saraiva:** Ja.  
**Renato Filippelli:** entendeu? Eles que gerenciam esse estado. Ah.  
**Marcelo Rodrigues (Marcelinho):** Então, mas eh acho que assim, a gente tá misturando algumas coisas. Por que que eu tinha falado daquela daquela parte de criar mais um? Porque a gente tá olhando muito do aspecto do front, mas tem o aspecto do back end. Pra gente gerar o contrato, a gente precisa mandar informações do contrato lá,  
**Renato Filippelli:** M.  
**Marcelo Rodrigues (Marcelinho):** porque a gente não vai fazer ele buscar da Lumication. E aí, por isso que nasceu aquela necessidade de desse step contraction boarding,  
**Renato Filippelli:** Ah.  
**Marcelo Rodrigues (Marcelinho):** por  
**Aurelio Saraiva:** Não, pera aí.  
**Marcelo Rodrigues (Marcelinho):** exemplo.  
**Aurelio Saraiva:** Eh, a gente vai enviar os dados. Não, a gente eles vão buscar da L application os dados para gerar em  
   
 

### 00:14:56

   
**Marcelo Rodrigues (Marcelinho):** Mas isso era aquele que a gente tava falando ontem.  
**Aurelio Saraiva:** Autocet.  
**Marcelo Rodrigues (Marcelinho):** Você lembra que você levantou até aquele ponto, velho, do tipo, por causa das particularidades que a gente vai ter no produto, a gente não pode deixar isso automático no componente, porque pode ser que tenham dados a  
**Aurelio Saraiva:** Não, não.  
**Renato Filippelli:** M.  
**Aurelio Saraiva:** Correto.  
**Marcelo Rodrigues (Marcelinho):** mais.  
**Aurelio Saraiva:** Sim. Mas assim, BSP Contract tem que ter um end point para receber o LAPED, né? receber o láp ID e iniciar todo o processo. Ou seja, eles vão vir na LAP e pega tudo que precisar. Se eu precisar adicionar dados adicionais que eh são muito exclusivo daquele fluxo, daquele produto, eu vou mandar nesse ID point junto com láped mais os dados extras,  
**Renato Filippelli:** Não, perfeito.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** não é?  
**Marcelo Rodrigues (Marcelinho):** beleza.  
**Aurelio Saraiva:** É isso, isso que que deveria tá acontecendo,  
**Renato Filippelli:** É assim,  
**Aurelio Saraiva:** tá? E quem quem tinha que chamar isso aí é autoex  
**Renato Filippelli:** beleza.  
**Aurelio Saraiva:** longs.  
**Renato Filippelli:** A gente vai passar no nosso cenário aqui,  
   
 

### 00:15:41

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** vai ser só a LAP. Em teoria,  
**Marcelo Rodrigues (Marcelinho):** Ó  
**Renato Filippelli:** a gente não tem nenhum dado fora de plataforma.  
**Aurelio Saraiva:** Isso, isso não é isso. Boa,  
**Marcelo Rodrigues (Marcelinho):** lá.  
**Aurelio Saraiva:** boa. É que parece que vai que deu entendeu que a gente vai passar os dados porque pode e tá tudo bem.  
**Renato Filippelli:** podem ter produtos que não é o que a gente tá conversando  
**Marcelo Rodrigues (Marcelinho):** É, eu falei errado.  
**Renato Filippelli:** agora.  
**Aurelio Saraiva:** Vou passar dados extras nesse nesse  
**Marcelo Rodrigues (Marcelinho):** É que seria como additional data,  
**Aurelio Saraiva:** momento.  
**Marcelo Rodrigues (Marcelinho):** né? Seja uma uns dados adicionais que não vão na lap, né? Passo láp ID, mas eu falei errado mesmo,  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** tá certo. É, tinha confundido isso. Mas o fato é que a gente vai precisar de uma tesque para esse essa ação do back end lá e chamar send. Por isso que a gente falou do contr onboarding. É mais do aspecto do back end, não do front.  
   
 

### 00:16:17

   
**Aurelio Saraiva:** Então, mas não é a mesma coisa que biometria e documentos. Porque assim, eu tô chamando o end point especificamente que é, cara, iniciar contrato, né? para mim,  
**Marcelo Rodrigues (Marcelinho):** É Ok.  
**Aurelio Saraiva:** se ele se ele tá se ele eh se ele tá fazendo só a intenção de biometria ou se ele tá só pegando lá e passando para cont gerar ou se ele tá pegando eh lá pedir mais algum conjunto de dados, né? Eh, faz parte daquela daquela ação ali, daquele case do do auto gerenciar todo esse  
**Marcelo Rodrigues (Marcelinho):** Mas é porque eu acho que a diferença é a alternância da responsabilidade.  
**Aurelio Saraiva:** M.  
**Marcelo Rodrigues (Marcelinho):** Por exemplo, biometria, a gente tem quem que inicia e completa tesque, certo? O BFF ele vai lá, ah, pendinha comigo, eu vou lá, mostro, na verdade o orquestradorzinho ali, né? ele mostra ali o card e ele completa. Então tá ali naquele contexto ali, quem inicia e completa tesque componente, certo? Se a gente seguir para cá, eh, e fizer só cont generation, que que vai acontecer?  
   
 

### 00:17:23

   
**Marcelo Rodrigues (Marcelinho):** Quem inicia o componente é autoacte act, porque ele precisa bater no end point. Só que quem finaliza a tesque, que é o o approved ali, né, o contract generation approved, é o lá BSP, porque é assíncrono, ele tem um step assíncrono. Aí vai ficar uma tesque componente inicia e o outro completa, que era aquela premissa que a gente colocou lá atrás, lembra?  
**Aurelio Saraiva:** Ah, entendi.  
**Marcelo Rodrigues (Marcelinho):** Acho que é mais pra gente separar assim, porque é meio confuso mesmo assim, eh, não não ficou um para um, né? Aí se eu olhar ali na outra coluna responsável, ó, tá vendo que fica contract boarding? É autoactance, mas a de contract generation BSP contracts. E aí talvez a tela esteja iniciando na terceira, que é aquela ali, ó, contract signature. Então teoricamente só ia passar a bola pro componente de geração lá de contrato nessa etapa.  
**Aurelio Saraiva:** Então, mas quem quem que vai startar a assinatura? Vai ser o orquestrador?  
**Marcelo Rodrigues (Marcelinho):** Quem quem  
**Aurelio Saraiva:** Tipo, BSP BSP vai BSP vai aguardar o evento de signatura  
   
 

### 00:18:27

   
**Marcelo Rodrigues (Marcelinho):** está?  
**Aurelio Saraiva:** para poder iniciar a assinatura mesmo de cliente.  
**Marcelo Rodrigues (Marcelinho):** Então, assinatura é de cliente. Esse cont signature é do  
**Aurelio Saraiva:** Isso porque hoje hoje o que acontece com um componente,  
**Marcelo Rodrigues (Marcelinho):** cliente.  
**Aurelio Saraiva:** tá? O componente eu renderizo ele e ele tá pronto para assinatura.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Não existe assim assim,  
**Marcelo Rodrigues (Marcelinho):** Isso. Então, esse é o problema.  
**Aurelio Saraiva:** eu eu gerei o contrato, renderizei o componente,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** ele já tá pronto para  
**Marcelo Rodrigues (Marcelinho):** Exato. Então, por isso que eu acho que é na terceira.  
**Aurelio Saraiva:** assinatura.  
**Marcelo Rodrigues (Marcelinho):** Só na terceira a gente vai habilitar essa tela, que é contract signature. Nessas outras duas eu ainda tô lá num processo de loading genérico, entendeu? A, o componente não vai carregar por esse contract on boarding autoactive lance vai ter que ir lá e e bater no end point. Aí bateu no end point aí desce.  
   
 

### 00:19:18

   
**Marcelo Rodrigues (Marcelinho):** Aí isso aqui já tá fora do orquestrador, né? BSP Contracts vem e cria esse contract generation pending.  
**Aurelio Saraiva:** Ah, tá. Então,  
**Marcelo Rodrigues (Marcelinho):** Aí ele troca para approver.  
**Aurelio Saraiva:** quem quem vai criar o Ping vai ser contract BSP e não o  
**Marcelo Rodrigues (Marcelinho):** Isso. BSP cont.  
**Aurelio Saraiva:** orquestrador,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** OK?  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** Ele só vai criar um step lá que o orquestrador vai ignorar ou  
**Marcelo Rodrigues (Marcelinho):** Isso. Ele vai ignorar.  
**Aurelio Saraiva:** não?  
**Marcelo Rodrigues (Marcelinho):** Aí ele ele só que ele vai escutar o completed, né? Contract generation completed.  
**Aurelio Saraiva:** O orquestrador vai escutar o  
**Marcelo Rodrigues (Marcelinho):** Isso é que faltou ali,  
**Aurelio Saraiva:** compled.  
**Marcelo Rodrigues (Marcelinho):** inclusive, né? É complicaded, não é approved. É porque tem um um passo de aprovação que eles falaram nessa geração aí deles,  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:19:57

   
**Marcelo Rodrigues (Marcelinho):** tem um passo de aprovação. Então, por isso que tem esse intermediário e assíncrono. E aí eles se eles rejeitarem já era. Aí eles têm duas: reject ou cancelled. Canceled é na é futuro isso, né? Mas é,  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** ah, tem alguma coisa que você ou gera de novo aí que você rouba um negocinho e o reject de novo. Passou alguma validação, ela falou: "Você tem que descartar esse lead, não pode continuar que é fraude, alguma coisa hard,  
**Aurelio Saraiva:** Sim. É que passe pela formalização lá de que é antes do desembolso,  
**Marcelo Rodrigues (Marcelinho):** né?" Isso  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** é, então parece que tem uma outra parte ali, mas não tá representada ali. Mas essa é uma pré-validação, pelo que eu entendi lá. Aí para padronizar, para não ficar esse negócio quebrado, a gente sempre piou esses dois steps lá, rejected ou canceled, nessa etapa lá que vai ou é hard ou é soft stop para fazer refluxo.  
   
 

### 00:20:45

   
**Marcelo Rodrigues (Marcelinho):** Mas assim, foi o que a gente manteve da esteira anterior lá, esteira atual, né, do que a gente tava fazendo.  
**Aurelio Saraiva:** Tá. Eh,  
**Marcelo Rodrigues (Marcelinho):** Mas agora a gente só vai usar o o  
**Aurelio Saraiva:** o não, eu entendi,  
**Marcelo Rodrigues (Marcelinho):** approve.  
**Aurelio Saraiva:** entendi. Eh, eu acho que tá eh acho que para esse para esse modelo que tá jeito que tá BSP contract, esse acoplamento aí nessa nessa parte aí talvez OK, né?  
**Marcelo Rodrigues (Marcelinho):** Да.  
**Aurelio Saraiva:** A gente podes status aí é que a gente não tem a parte do Gravame, tá? Cadê onde tá o Gravame? Quando que o gravame o gravame não foi executado?  
**Marcelo Rodrigues (Marcelinho):** É um bom ponto. É automático lá por dentro. A gente não representou todas as etapas, né? Porque BSP conta que está fazendo algumas magias lá por dentro.  
**Aurelio Saraiva:** Угу.  
**Marcelo Rodrigues (Marcelinho):** Deixa eu pegar aqui. Tem uma lá em Loan Formalization Auto Refim, que é o nosso orquestrador da esteira antiga, a gente tinha definido com eles esses steps aí, como que ia ser e tal, né?  
   
 

### 00:21:40

   
**Marcelo Rodrigues (Marcelinho):** Aí aqui, ó, deixa eu compartilhar. Eh, aqui dentro, ó, da parte de step, a gente tinha combinado esses states aqui,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** ó. O vermelho é só o que a gente o só o que a gente ia implementar de fato. Opa, é isso. É o esses, na verdade, esses daqui, ó, esse que tá branco aqui. Eh, então tem contract generation, contract signature, ó. Aí tem formalization análisis, tá vendo? Tá tudo riscado. Isso aqui a princípio acontece lá dentro, mas a gente não vai pegar. Se tiver alguma rejeição, a gente só mexe no contract signature. Isso foi combinado na esteira anterior. Para simplificar esse processo, porque a gente nem ia usar. Pra gente, o que interessa é contract signature.  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** E o que você faz aí por dentro é meio que um micro  
**Aurelio Saraiva:** isso, isso. Eh, não, OK.  
   
 

### 00:22:26

   
**Aurelio Saraiva:** É assim, em termos de o que a gente vai usar,  
**Marcelo Rodrigues (Marcelinho):** processamento.  
**Aurelio Saraiva:** eh, faz sentido, né? Eh, o outros ali, eh, esses outros aí praticamente são todos, eh, de informação, praticamente, sabe?  
**Marcelo Rodrigues (Marcelinho):** Exato. Uhum.  
**Aurelio Saraiva:** de informação sobre status para dar feedback, né?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Não.  
**Marcelo Rodrigues (Marcelinho):** Pagamento de quê?  
**Aurelio Saraiva:** Tá, não. Beleza, depois a gente dá uma, a gente vai voltar nesse ponto aí.  
**Marcelo Rodrigues (Marcelinho):** Deve.  
**Aurelio Saraiva:** Contra que tá contigo, né, Renato?  
**Renato Filippelli:** Sì.  
**Aurelio Saraiva:** É, a gente vai precisar conversar aí, cara. A gente precisa desenhar uma solução para desacoplar contra, tá? Eh, não vamos focar agora, tá? Nem Q1 e Q2, tá? Mas só para ficar no radar aí, tá? a gente vai ter que, cara, eh, eh, destravar esse negócio aí, cara, principalmente essa essas quatro etapas aqui que eu citei, tá?  
   
 

### 00:23:15

   
**Aurelio Saraiva:** Contrato, tá? Eh, o contrato,  
**Renato Filippelli:** Угуm.  
**Aurelio Saraiva:** a o Gravame, o desembolso e a o onboard, tá? Eh, o onboard talvez não tá, eu tenho tenho dúvidas ainda, tá? Para mim, talvez o onbard nem cara, nem deveria ser uma etapa, só deveria ser ser comunicado na LAP que foi finalizado, né? Eh, não deveria dar opção por orquestrador gerenciar isso, né?  
**Marcelo Rodrigues (Marcelinho):** É, você fala: "Não quero,  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** não quero fazer um boarding agora".  
**Aurelio Saraiva:** eh, é, não quero fazer um bordel assim, você tem que fazer, sabe? Mas eu acho, mas os do mas o os dois aqui acoplar, né? Contract assinatura e não, contract desembolso e gravam,  
**Renato Filippelli:** Ho.  
**Aurelio Saraiva:** né? A gente tem que separar esse negócio, né? Que esse negócio tá tá gerando um acoplamento gigantesco aí em contract, né, cara? Tem um negócio ali assim que tá monstruoso, né,  
**Marcelo Rodrigues (Marcelinho):** para poder ficar gerenciando,  
   
 

### 00:24:06

   
**Aurelio Saraiva:** em termos de de compreensão.  
**Marcelo Rodrigues (Marcelinho):** né, fluxo de diferentes produtos seria  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Aí eles tem um monte de aí tem deve ter um monte de if no código com toda certeza,  
**Marcelo Rodrigues (Marcelinho):** é,  
**Aurelio Saraiva:** né, para gerenciar essas alternativas todas aí.  
**Marcelo Rodrigues (Marcelinho):** é, devia ter um de gravame pro uso de alto, né? Ah, precisa fazer gravando auto. Na verdade é só auto, né, na real, né?  
**Aurelio Saraiva:** É, mas tem, por exemplo,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** consignar tem a verbação, que é o conceito é o mesmo.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** Então, a verbação, por exemplo, eu deveria ser capaz de controlar a verbação,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** porque já tem se desconto, por exemplo, no momento que a pessoa gera oferta, já gerar a verbação. A verbação não, fazer o comprimentoimento da da margem do cliente, né? Ou seja,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** eh, eu vou trazer pro começo da esteira, que aí a mesma coisa é de alto fim, né?  
   
 

### 00:24:50

   
**Aurelio Saraiva:** Eu trago a assinatura do contrato pro começo da estérea e o desembolso pro final. Então eu preciso ter essa capacidade de flexibilização, né?  
**Marcelo Rodrigues (Marcelinho):** Да.  
**Renato Filippelli:** Cara, eu tô entendendo que o onboard, o próprio backend vai finalizar na hora que querar contrato, né?  
**Marcelo Rodrigues (Marcelinho):** É na hora que não exatamente criar, né? Só de bater no end point lá.  
**Renato Filippelli:** É, recebeu o retorno da PI de IBSP, ele  
**Marcelo Rodrigues (Marcelinho):** Isso, ele finaliza aí. BSP vai gerar o contract generation pending.  
**Renato Filippelli:** finaliza.  
**Aurelio Saraiva:** อึ  
**Marcelo Rodrigues (Marcelinho):** Isso aqui acho que vale até a gente deixar detalhado aqui porque é a única coisa que tá desto aqui da do formato, que esse aqui o responsável BSP contra. Eu vou até colocar o comentário aqui  
**Renato Filippelli:** Mas cara, poderia ser a gente, porque pensa assim,  
**Marcelo Rodrigues (Marcelinho):** que  
**Renato Filippelli:** a gente tá controlando esse step, a gente já passou as informações. BSP, eh, pode fazer um lister, né, no step created que o orquestrador vai gerar esse cara.  
**Marcelo Rodrigues (Marcelinho):** do contract generation, né?  
   
 

### 00:25:53

   
**Marcelo Rodrigues (Marcelinho):** Você fala é  
**Renato Filippelli:** É,  
**Marcelo Rodrigues (Marcelinho):** mesmo?  
**Renato Filippelli:** eu entendo que que daria para continuar dessa forma, ele sendo orquestrado pelo orquestrador essa parte. Eu não sei, eh, a API vai mandar para algum lugar, mas assim, eles têm que conseguir linkar a lap com o step que ele vai receber desse cara para ele conseguir gerar esse  
**Aurelio Saraiva:** Aham. É assim, eu não eu não faria cara, eu não faria nada em BP escutando evento de Láp para reagir alguma ação,  
**Marcelo Rodrigues (Marcelinho):** Ah, não.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Evento de step, né?  
**Aurelio Saraiva:** Isso. Evento de eu não faria nada desse tipo aí,  
**Renato Filippelli:** Да.  
**Aurelio Saraiva:** tá? Por qu, cara? BSP já tá altamente acoplado com um monte de fluxo aí, cara. A gente precisa eh colocar mais coisa lá dentro lá. Vai fazer com que a gente não consiga desacopular esse negócio depois. Aí eu prefiro que eles sigam lá eh recebendo estímulo de fora às vezes, né? Eh,  
   
 

### 00:26:45

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** do que do que a gente tentar fazer com que eles reajam a alguma ação eh via evento aí, tá?  
**Marcelo Rodrigues (Marcelinho):** Mas mesmo o de step do orquestrador,  
**Aurelio Saraiva:** Que eu acho que pode aumentar. Oi,  
**Marcelo Rodrigues (Marcelinho):** mas o de step do orquestrador  
**Aurelio Saraiva:** cara,  
**Marcelo Rodrigues (Marcelinho):** também.  
**Aurelio Saraiva:** mesmo de step o restador, tá? Eu acho que, cara, a gente eh porque assim, tá tudo tá tudo misturado, cara, de desembolso, eh, gravame, cara, todo esse processo lá dentro misturado, né? Aí eu vou aí acontece aí eles vão escutar um evento para para um step e os outros que é desembolso e gravandame eu não consigo gerenciar. Tipo, aí fica um misto, aí fica lá metade fica orquestrado pelo orquestrador e outra metade fica hardcode. Então assim, a minha preocupação é como que a gente vai eh organizar contract depois aqui, tá? Quanto mais coisa eu coloco lá dentro lá para acoplar esse negócio, cara, mais difícil a gente vai ser refaturar o BSP cont.  
**Marcelo Rodrigues (Marcelinho):** Mas é que acho que mistura um pouco que a gente tava combinando ali na trad.  
   
 

### 00:27:49

   
**Marcelo Rodrigues (Marcelinho):** Então, M.  
**Renato Filippelli:** É, pelo que eu tô entendendo, a gente não, acho que a sugestão do Aurélio é a gente dar um passo para trás e não fazer step via orquestrador no BBSP cont. É isso para V1 a gente manter como tá o novo consignado.  
**Aurelio Saraiva:** Sim, assim, não, isso é tipo isso assim, o contrast, cara, contrast ele tá assim, ele tá ele tá enviando os step lá, né, do que acontece dentro dele,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** tá? Tá tudo bem. E se ele pode, ele vai chamar a Lápis, ele vai criar as step dele e tá tudo bem, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Ele só não, a única coisa que eu acho que o contrax não deveria fazer é reagir a um evento de step para executar uma ação interna, tá,  
**Marcelo Rodrigues (Marcelinho):** Hum. Então,  
**Aurelio Saraiva:** nesse momento.  
**Marcelo Rodrigues (Marcelinho):** então isso aqui acho que a gente vai ter que revelar.  
**Aurelio Saraiva:** OK. OK. Esse esse foi o o que a gente iniciou, por exemplo, a a divergência lá quando eu comecei na na trad, né, que era eh BSP Contract, né, reagir ao evento de contract generation, né, para criar o contrato automaticamente do lado deles.  
   
 

### 00:28:54

   
**Aurelio Saraiva:** E aí isso gerava o quê? o alto acopulamento ali que eu tenho que enviar dados adicionais e eu não consegui gerenciar  
**Marcelo Rodrigues (Marcelinho):** Isso. Exato.  
**Aurelio Saraiva:** isso.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Então isso que isso que originou essa essa a continuação da trad,  
**Marcelo Rodrigues (Marcelinho):** Perfeito.  
**Aurelio Saraiva:** né? E essa reunião. Então assim,  
**Renato Filippelli:** Hm.  
**Aurelio Saraiva:** eu cara, eu não colocaria mais nada dentro de BSP contra, cara.  
**Marcelo Rodrigues (Marcelinho):** Então aquele ponto lá a gente vai ter que voltar atrás, né? Porque a gente tinha falado aos demais, a gente ia fazer automático. Então não vamos, a gente vai ter que puxar para dentro de autoecity,  
**Aurelio Saraiva:** É,  
**Renato Filippelli:** Na verdade não,  
**Marcelo Rodrigues (Marcelinho):** longas.  
**Aurelio Saraiva:** eu prefiro que é,  
**Renato Filippelli:** na verdade vai ficar em Besp, né?  
**Aurelio Saraiva:** eles só vão notificar a gente,  
**Renato Filippelli:** Eles só vão ele ele,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** né?  
   
 

### 00:29:31

   
**Renato Filippelli:** o controle de estado fica do lado deles,  
**Marcelo Rodrigues (Marcelinho):** eles continuam gravando. Ah,  
**Renato Filippelli:** mas eles não vão ser mais reagidos a eventos.  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Renato Filippelli:** Eles continuam da forma como eles trabalham hoje, só que eles atualizam a lap step com falando o que eles estão fazendo.  
**Marcelo Rodrigues (Marcelinho):** Ah, eles continuam comandando,  
**Renato Filippelli:** M.  
**Marcelo Rodrigues (Marcelinho):** né? Então a gente só precisa tirar do orquestrador aqui essa regra para mexer lá, pra gente não mexer no step de Deixa eu ver de contract boarding seria o último passo que o que o orquestrador gravaria, certo?  
**Renato Filippelli:** Orquestraria.  
**Marcelo Rodrigues (Marcelinho):** Isso que ele orquestraria o o último pending que ele criaria é contraction boarding. Aí depois disso é só BSP.  
**Aurelio Saraiva:** Isso pode  
**Marcelo Rodrigues (Marcelinho):** E aí ele só aguarda o Lboard completar para ele falar:  
**Aurelio Saraiva:** sair.  
**Marcelo Rodrigues (Marcelinho):** "Não, terminei o meu processo". Aí ele só fica em escuta, né? Esperando.  
   
 

### 00:30:22

   
**Renato Filippelli:** É, a gente, o pessoal tava começando o refinamento e desenvolver essa parte.  
**Aurelio Saraiva:** Sim,  
**Renato Filippelli:** Eu vou ver com o Henrique lá de a  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Aurelio Saraiva:** Porque ó, porque assim, quer ver, quer ver outro problema deles reagir a esses eventos, tá, cara?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Eh, tá lá em autoecut antigo, tá? Eles estão fazendo lá, vai ser mesmo mesmo end point. Aí o que que vai acontecer, né? Se for auto acto, reage a evento via cáfica do de step. Se for auto antigo, né? Deixa, faz o segue o fluxo manual. Aí se for consignado, segue o fluxo manual porque não tá no orquestrador. Ou seja, eu vou eu vou querer mais complexidade dentro de BSP contas, cara. que a galera, a galera já não tá dando conta lá da, da complexidade que tá o  
**Marcelo Rodrigues (Marcelinho):** É, na parte do desenvolvimento eu concordo.  
**Aurelio Saraiva:** serviço.  
**Marcelo Rodrigues (Marcelinho):** É que acho que assim, só o problema que a gente cria é que fica coisas para trás, né?  
   
 

### 00:31:16

   
**Marcelo Rodrigues (Marcelinho):** Porque esse daqui não é o futuro que a gente quer, que a gente tá conversando aqui,  
**Aurelio Saraiva:** Não, não, não, não é o futuro que a gente quer.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Por isso que é assim, cara, para essa primeira entrega a gente tem que orquestrado de fora, tá? Eh, e aí deixa lá dentro o que é o que é o contexto do BSCP Contras,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né? E aí é aí a gente tem que iniciar o um um discovery aí aqui que é cara como é que eu descopo esse negócio?  
**Marcelo Rodrigues (Marcelinho):** Isso. Como é que a gente faz,  
**Aurelio Saraiva:** Aí eu preciso aí eu preciso,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** cara focar só nisso. Como é que eu resolvo esse problema?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Como é que eu tiro essas dependências toda e transforma isso eh em peças orquestráveis, né? Eh, não dá pra gente ir fazer de pedacinho de pedacinho, sendo que eu tenho um monte de if no meio do código ali assim para lidar com bif várias  
   
 

### 00:31:52

   
**Marcelo Rodrigues (Marcelinho):** verdade, é,  
**Aurelio Saraiva:** bifocações.  
**Marcelo Rodrigues (Marcelinho):** a gente já tem algo funcionando, né? Então já é já é como assim, se eu não fizer nada, ele vai tá funcionando, né?  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** Então a gente só tá aproveitando isso.  
**Aurelio Saraiva:** se não fizer nada já tá funcionando.  
**Marcelo Rodrigues (Marcelinho):** É, eu concordo. Acho que assim,  
**Aurelio Saraiva:** Tipo,  
**Marcelo Rodrigues (Marcelinho):** se a gente consar de  
**Aurelio Saraiva:** a única coisa que o vai fazer, ele vai reagir os eventos de copit da provavelmente do ali,  
**Marcelo Rodrigues (Marcelinho):** médium,  
**Aurelio Saraiva:** né? Só para garantir que seguir o fluxo, né? E chega no momento e dá a a Láp como dano, né, ou descartado, né?  
**Marcelo Rodrigues (Marcelinho):** fechou. Não, beleza.  
**Renato Filippelli:** Boa. Eu sintetizo ali no, acho que eu vou precisar fazer um sy com o pessoal de Ah, tem a daily de contracts, mas aí eu sintetizo isso no  
**Aurelio Saraiva:** Tá, mas ô Renato,  
**Renato Filippelli:** slack,  
   
 

### 00:32:40

   
**Aurelio Saraiva:** tá tá tá bem claro, por exemplo, né, esse esse ponto, né, na hora de levar ali, né, cara, que assim essa 1 milhão de bifcação que já tem dentro de cont cara,  
**Renato Filippelli:** não é?  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** A gente tá  
**Aurelio Saraiva:** Ponte consignado. Aí dentro de ponte consignado tem mais um monte de bifurcação para vários tipos de lá. Aí tem o o end point de faça o que você  
**Renato Filippelli:** querendo  
**Aurelio Saraiva:** quiser. Aí tem o end point que a gente recebe a LAP, né? Aí eu tenho produto antigo, eu tenho produto novo, né? E assim no final o BSP Con não é uma plataforma, né? Ela é altamente customizada eh no produto, né?  
**Renato Filippelli:** perfetto.  
**Aurelio Saraiva:** Então eu acho que isso tem que deixar bem claro pro pessoal para para entender, cara, que eh existe muitas bifcações lá dentro que assim a gente vai perder o controle disso.  
**Renato Filippelli:** Boa. Fechou. Tem um papo de liderança. Não sei se você tem também, Marcelinho, mas eu vou entrar lá.  
**Aurelio Saraiva:** Bom, vou lá, gente.  
   
 

### A transcrição foi encerrada após 00:33:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr