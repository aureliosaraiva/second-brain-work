# ð Observações  

 9 de fev. de 2026

## Componente Estruturação/Reestruturação

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Vinicius Villar](mailto:vinicius.villar@creditas.com.br) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Cintia Soares Da Silva](mailto:cintia.soares@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com)

Anexos [Componente Estruturação/Reestruturação](https://www.google.com/calendar/event?eid=MGw1aWRrZHUzbTdjbDZpOGx0bXIyaGMyYW4gYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ) [Canais por tipo de reestruturações](https://docs.google.com/spreadsheets/d/1tEP3TpxGoAu8ToClLQ4Q5xe71rs9meutMC631rtE1wY/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.4bldfgvp5f5c) 

  

### Resumo

Aurelio Saraiva e André Paz detalharam a arquitetura de reestruturação com *frontend* e BFF, e debateram o escopo entre o *negotiation hub* (que lida com a negociação com o cliente, oferta e formalização) e o sistema de gestão de empréstimos (LOAN), sendo que LOAN entra em ação após a formalização. Aurelio Saraiva, André Paz, Rodrigo Silva De Carvalho e Alexandre Santos alinharam que o workflow de formalização (incluindo baixa de contratos e aditivos) seria escopo da plataforma BSP (*Bank System Platform*), exigindo ajustes no BSP Contracts e na funcionalidade de *onboarding* do LOAN para suportar o *create update loan*. Aurelio Saraiva e André Paz discutiram as implicações de *funding* e a recompra de contratos para evitar restrições, o que levou Aurelio Saraiva a enfatizar a necessidade de alinhamento com Sérgio e Érica sobre a decisão de recompra versus criação de nova CCB para evitar retrabalho, reforçado por Rodrigo Silva De Carvalho sobre a necessidade de sincronia com o desenvolvimento do *core component* do BSP. Alexandre Santos e Eduardo Costa abordaram a nova estrutura de times, onde o time de reestruturação atuará em um modelo de *inner source*, mexendo em vários contextos (LOAN, *funding*, *bank*). Amanda Martins Castanheira sugeriu focar no *Negotiation Hub*, cujo fluxo foi descrito por André Paz; Alexandre Santos, Eduardo Costa e o próprio André Paz debateram o processo de elegibilidade (*pré-qualificação*), que deve ser feito *offline* pelo time de *programa de risco*. Eduardo Costa, Alexandre Santos, André Paz e Vinicius Villar discutiram a nomenclatura e a provável reestruturação do componente *Loan Restructuring* existente. Por fim, Vinicius Villar e André Paz concluíram que fluxos de modificação contratual sem o cliente (como *revínculo* e *banguelas*) devem ser movidos para LOAN.

### Detalhes

  - **Componentes e Arquitetura de Reestruturação** Aurelio Saraiva descreveu a arquitetura de reestruturação, que inclui um *frontend* e um BFF (Backend for Frontend), e ressaltou que o componente de reestruturação é um microfrontend que encapsula regras e orquestra chamadas, mas as regras de negócio em si residem em um componente separado que lida com a renegociação e parâmetros. André Paz concordou com a estrutura, destacando que o escopo de um time pode englobar o componente do frontend no monorepo, o hub de negociação e o componente do agente de IA ([00:01:11](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.tm72v45s73l8)).
  - **Escopo da Negociação vs. Gestão de Empréstimos (LOAN)** André Paz e Aurelio Saraiva discutiram a divisão de escopo entre o hub de negociação e o sistema de gestão de empréstimos (LOAN), com André Paz defendendo que o fluxo de negociação com o cliente, incluindo oferta, formalização e conversão, é escopo do negotiation hub ([00:02:27](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.hm75j5c7iqyd)). Aurelio Saraiva argumentou que a reestruturação e a renegociação, após a assinatura do contrato e a aprovação, entram no contexto de *onboarding* de novos contratos ou alteração de planos de parcelas, o que considerava como um processo de onboarding, não de negociação ([00:03:40](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.wirnvqq769pg)). André Paz esclareceu que o escopo de LOAN começa uma vez que tudo está formalizado e pronto para ser considerado um contrato ativo, enquanto o workflow de negociação é um processo separado que precede a gestão do empréstimo ([00:04:47](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.aq6yihhjm043)).
  - **Formalização e Envolvimento do BSP (Bank System Platform)** Aurelio Saraiva levantou que o workflow de formalizar uma negociação, como dar baixa em um contrato anterior ou fazer um aditivo, talvez fosse escopo do time de BSP, e não do time de negociação, pois a concretização da operação e a criação de contratos de renegociação seriam responsabilidade deles ([00:05:51](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.3tclljqehpvw)). André Paz confirmou que, pelo desenho discutido, esses fluxos cairiam no BSP, que processaria a necessidade de desembolso e encaminharia para LOAN a formalização concluída, restando a LOAN apenas a tarefa de aplicar a alteração contratual ([00:06:49](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.1nm9tcaum2lr)). Rodrigo Silva De Carvalho perguntou se a formalização ocorreria dentro do futuro componente *contracts* do BSP, ao que Alexandre Santos e André Paz confirmaram ([00:14:00](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.imeziixyscl5)).
  - **Questões de Funding e Recompra de Contratos** Aurelio Saraiva mencionou que a parte de funding seria comum, citando a recompra de contrato e alterações no fundo. André Paz separou a recompra de contratos como exceções do mundo de funding pós-contrato ativo e o processamento do IQ (quitação) sendo feito pela BSP ([00:06:49](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.1nm9tcaum2lr)). Aurelio Saraiva destacou a necessidade de comprar o contrato (quitá-lo) para fazer aditivos, a fim de evitar regras restritivas de fundos ([00:08:03](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.rui62auc7vv2)). André Paz alertou que esse operacional de recompra para reestruturar em outro fundo aumentaria o *lead time* e que a solução anterior era gerar uma nova CCB (Cédula de Crédito Bancário) quitando a outra ([00:09:12](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.h8yvxexypjxm)). Aurelio Saraiva enfatizou que o fluxo de recompra precisa estar claro para evitar problemas com restrições de fundos e processos jurídicos envolvidos ([00:10:11](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.x3jy83lix02n)).
  - **Necessidade de Alinhamento e Evitar Reprojetos** Aurelio Saraiva expressou a necessidade de garantir que todos os participantes, incluindo o Sérgio e a Érica, estejam cientes da decisão sobre a recompra vs. criação de nova CCB, pois nas discussões iniciais havia um foco na recompra ([00:10:11](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.x3jy83lix02n)). Rodrigo Silva De Carvalho reforçou a necessidade de alinhar o que será iniciado com o que será desenvolvido no *core component* do BSP para evitar retrabalho ([00:15:12](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.kle4v6z8she6)).
  - **Desenho de Times e** ***Inner Source*** Alexandre Santos questionou como a reestruturação seria tocada *ponta a ponta* pelo time de reestruturação na nova estrutura de times, considerando dependências com BSP, funding e LOAN. Eduardo Costa explicou que o time de reestruturação precisará mexer em vários contextos (LOAN, funding, bank) para garantir o programa, indicando que a cultura será mais de *inner source*, onde os sistemas não têm donos fixos ([00:11:58](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.hpl685mu6gr)). Aurelio Saraiva concordou que o time de reestruturação deve ter a autonomia para realizar o necessário (*inner source*), focando em garantir que o desenvolvimento ocorra nos pontos corretos, e não na discussão de quem será o responsável pela manutenção futura ([00:13:03](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.lc19tqxwshjv)).
  - **Ajustes Necessários em BSP Contracts e LOAN** André Paz detalhou que o BSP Contracts precisa ser adaptado para lidar com renegociações que não envolvam desembolso, como uma simples alteração contratual ([00:15:12](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.kle4v6z8she6)). Além disso, o onboarding do LOAN, que hoje só suporta a criação de uma nova CCB (*create loan*), deve ser modificado para aceitar o *create update loan*, permitindo a formalização de alterações em CCBs existentes ([00:16:27](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.a1hdz14g4xd6)).
  - **Reestruturação Atual vs. Novo Programa** André Paz explicou que a reestruturação existente hoje no *loan restructuring* é limitada a alterações contratuais no próprio fundo/credor e lida com problemas de tecnologia do Bank ([00:17:36](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.byfyzeizv7d)). A renegociação atual, orquestrada pelo *Loan Restructuring*, exige a anuência do representante do fundo, enquanto a nova CCB só requer a assinatura do cliente, e o objetivo é unificar esses fluxos ([00:18:45](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.banbjldosxa)).
  - **Fluxo e Componente Central de Renegociação** Amanda Martins Castanheira sugeriu focar no *Negotiation Hub* ([00:18:45](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.banbjldosxa)). André Paz descreveu o fluxo do novo componente, que orquestra a obtenção do saldo devedor (de servicing) e a solicitação de simulação (para pricing), apresenta a oferta ao cliente (via microfrontend) e, após aceite, coordena a execução final e encaminha para o LAAP ([00:20:25](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.mp2ffnhzql0u)). O LAAP, por sua vez, coordenará o workflow, revalidando biometria e garantias, e encaminhará ao BSP Contracts ([00:22:02](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.v9jrbpkn5guh)). André Paz destacou que o processo culminará em um *create update* para LOAN ([00:23:22](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.kqei78kn6vc0)).
  - **Elegibilidade (*****Pré-Qualificação*****) e Decision Engine** A discussão abordou a origem e o processamento da pré-qualificação (PQ), com Alexandre Santos questionando o uso do Crivo e sugerindo evitar alta latência, já que a elegibilidade (se o cliente tem reestruturação disponível) será consultada com alto volume sempre que o cliente abrir o aplicativo ([00:27:34](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.sfynxnptel9z)). Eduardo Costa confirmou que o processo de pré-qualificação para *topup* já segue esse modelo de processamento *offline* que determina a elegibilidade para uma base de clientes, e o time de *programa de risco* está responsável por manter esse processamento ([00:28:36](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.nbibz6ttqpjf)).
  - **Nomeclatura e Evolução do Loan Restructuring** Eduardo Costa e Alexandre Santos levantaram a preocupação de que o nome *Negotiation Hub* poderia gerar confusão com a plataforma de negociação de *collections*, sugerindo um nome mais voltado para reestruturação, como *Loan Restructuring* ([00:35:55](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.jcp7rhyhayll)) ([00:41:30](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.nd34zmcysoed)). André Paz e Vinicius Villar discutiram a possibilidade de evoluir o componente *Loan Restructuring* existente, aproveitando partes do design do *combo de renegociações* de sua API, mas ponderando que a infraestrutura está viciada em aditivos e orquestração de assinaturas, o que passaria para o BSP Contracts ([00:37:16](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.civhvpv4baou)). Vinicius Villar reforçou que muito pouco do componente atual seria aproveitado e que o *Loan Restructuring* (o componente existente) provavelmente será refeito ([00:38:56](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.tkya16p3n63c)).
  - **Revínculo e Banguelas** Vinicius Villar levantou a questão do *revínculo* e das *banguelas* (operações sem anuência do cliente), que hoje usam o *Loan Restructuring* ([00:42:45](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.ezx0kfl3gnhd)). André Paz e Alexandre Santos concordaram que fluxos de modificação contratual sem envolvimento do cliente não estão no escopo do novo componente. André Paz afirmou que esses fluxos (sem o cliente) devem ser movidos para LOAN, com exceção de revínculo, que pode se integrar ao novo fluxo se for encarado como uma RENEG ([00:44:36](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.ov9d1flszu55)). Alexandre Santos reforçou que a portabilidade compulsória (*revínculo*) não envolve contato com o cliente e levanta a questão de quem assumirá a manutenção desses processos na nova estrutura de times ([00:47:32](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.zbbjgklcij9o)).
  - **Próximos Passos para o Desenho do Fluxo** Amanda Martins Castanheira indicou que os próximos passos são refinar o desenho, focando em esclarecer a rota do *Negotiation Hub* até as ofertas, a fim de justificar a bifurcação no fluxo (se é *first loan* ou *reestruturação*), e adicionar o pré-processamento de elegibilidade ([00:50:50](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.drjv7ump2n0w)). Alexandre Santos e Vinicius Villar sugeriram que a caixinha de *upsell* (campanhas) está deslocada, pois deve ocorrer sobre a base de elegíveis e não necessariamente dentro do *Negotiation Hub* ([00:53:08](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.mfc2jlaankmk)). Eduardo Costa sugeriu utilizar o canal de comunicação criado para tirar dúvidas e compartilhar as próximas versões do desenho ([00:55:41](https://docs.google.com/document/d/17eZPfM0ukE9e0fK6Rhw182N2UJbmDXN_uHWomxPQT4Q/edit?ouid=108913238464406425154#heading=h.hj19mfet98pt)).

### Próximas etapas sugeridas

  - Amanda Martins Castanheira e André Paz vão trabalhar em um novo desenho da versão mais completa do C4, que deve incluir a rota do negotiation hub para ofertas e a rota de pré-processamento de elegibilidade, para esclarecer as bifurcações no fluxo.
  - Amanda Martins Castanheira vai incluir os participantes da reunião no canal de comunicação "temp leadership reestruturação de empréstimos" para continuar as discussões sobre o desenho do fluxo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7F_mHwenoerC-33fUEdMDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de fev. de 2026

## Componente Estruturação/Reestruturação - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Então, eu tenho essa esses componentes aqui, frontend, tá? Eh, e tenho um BFF, tá? O componente de reestruturação, tá? É autocido. A gente tá falando desse carinha aqui, tá?  
**André Paz:** Isso.  
**Aurelio Saraiva:** Que isso aqui, ó, isso aqui é nada mais é do que um microfrontend, tá? Microfon que eu encapsulo com um monte de regras,  
**André Paz:** M.  
**Aurelio Saraiva:** ele sabe fazer todas as chamadas de orquestração ali, tá? Só que esse componente aqui ele não tem regra, ele tem regra de fluxo de tela chamada de piff, né? Quem tem as regras em si é esse componente aqui. E esse componente sabe a sabe fazer a renegociação, fazer os parâmetros, tá? Até porque é o seguinte, imagina que eu tenho aqui uma outra estrutura, tá? E a gente vai ter eh de agentes de IA, tá? A gente vai ter eh tô supondo aqui alguma coisa, tá gente? Não não sei se vai ser exatamente assim, tá? Eu posso ter agentes especializado em fazer cada outra coisa, ou seja, agente especializado em gerenciar Reneg, login, biometria, sabe?  
   
 

### 00:01:11

   
**Aurelio Saraiva:** fluxo de conversação, eu posso ter o WhatsApp plugado aqui, né, nessa nessa frente ou eu posso ter, sei lá, eh, Telegram, tá? Ou seja, porque a estrutura de chat, então eu vou ter um agente aqui e esse agente aqui ele vai estar conversando com essa estrutura, porque aqui tem a regra de negócio. Aqui eu tô orquestrando fluxo de de interação, tá? E quem vai se comunicar com os outros componentes, no caso de long, né, eh, long, sei lá, e também a eh Gonente de Hub aqui, tá? Então assim,  
**André Paz:** Exato.  
**Aurelio Saraiva:** essa essa é a estrutura, tá gente? Então assim,  
**André Paz:** Uhum.  
**Aurelio Saraiva:** não é que o componente ele vai ter tudo, tá? Então não é dentro  
**André Paz:** Sim. É, é porque quando a gente tá falando assim,  
**Aurelio Saraiva:** de  
**André Paz:** na verdade eu tô pensando no escopo do time. O componente do fronte lá no monorpo, ele vai est com o mesmo time que tá cuidando do hub de negociação. O componente do agente de IA também estaria no escopo desse mesmo time.  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:02:27

   
**André Paz:** O dia que a gente fosse  
**Aurelio Saraiva:** Isso a gente não sabe ainda, né?  
**André Paz:** desenvolver  
**Aurelio Saraiva:** Pode ser que seja ali a factory, pode ser a hora que tiver a gente, mas assim, eu imagino que no futuro deve ser escopo do mesmo time,  
**André Paz:** isso. E aí essa era a questão.  
**Aurelio Saraiva:** né?  
**André Paz:** E pensando nesse escopo para um time, o fluxo da negociação com o cliente é o que esse hub de negociação tá fazendo. Aí tem uma pontinha que é de fato a aplicação da proposta como foi negociada com o cliente, a materialização disso dentro do sistema, que é quando a gente entraria em loan. Essa era a proposta de quebra que a gente estava trabalhando e por isso que a gente estava dizendo que isso era um escopo de negociação. Eh,  
**Aurelio Saraiva:** Mhm.  
**André Paz:** basicamente o que a gente tá fazendo aí é todo o processo de oferta e formalização da oferta e conversão e uma mudança aplicável a a à estrutura da dívida do cliente do da da do empréstimo dele,  
**Aurelio Saraiva:** Угуm.  
**André Paz:** entendeu? A hora de aplicar o empréstimo aí a gente tinha tinha entendido que era escopo de LAN. Esse aí realmente ele não não tem dúvida. Agora, todo esse escopo de negociação, eh, foi o que a gente na última discussão tinha chegado à conclusão de que era mais negotiation do que, especificamente a gente colocar isso na gestão do empréstimo.  
   
 

### 00:03:40

   
**André Paz:** A gestão do empréstimo é o resultado, é o o output de negotiation vai mexer com gestão do empréstimo, não todo workflow.  
**Aurelio Saraiva:** Tá? É que eu tô pensando no por exemplo, se eu tenho, se eu tenho onbard de um contrato, tá? On board de um contrato novo. Hoje eu tenho assinatura, né? E eu tenho toda a parte de fluxo de de sessão logo em seguida, né? Ent acontece todo o processo. O que que eu imagino que a reestruturação aí ou reestruturação, né, para mim entraria na mesma no mesmo contexto, né? Ou seja, uma vez que eu faço a assinatura do contrato, tá lá na BSP, fazendo todas as estrutura, claro, aí tem que ver os fluxos de vai e volta de alguma coisa, tá? Mas o processo de onboard desse novo contrato, dando basta um contrato anterior, né, ou criando novo contrato em long ou mesmo fazendo uma alteração de do plano de parcelas, né, eh, para mim é um escopo do processo de onboarding de novos contratos, tá? Eu eu eu não eu não sei, eu não sei se a gente vai para negociação ou não, tá?  
   
 

### 00:04:47

   
**Aurelio Saraiva:** Eu tô dando um exemplo de de como é que eu que eu entendo, ou seja, para mim, né, quando eu entro o contrato, ou seja, ele já foi aprovado, já foi assinado, passou pro PSP todos os fluxos, né? É um processo de onard. O processo de onboard ele é eh ele só uma materialização, como você mesmo comentou,  
**André Paz:** Então,  
**Aurelio Saraiva:** né?  
**André Paz:** mas é foi nessa linha mesmo que a gente entendeu que o esse hubí ele tava em discussão sobre quem seria o dono dele, porque puxando pela analogia do primeiro contrato, como você mesmo puxou, não é um escopo de LOAN isso. O escopo de LOAN é uma vez que tá tudo formalizado e pronto para e eu considerar um contrato ativo aqui, me passo os dados e daqui paraa frente eu assumo, faço um onboarding e eu cuido. É assim que é é aí aonde começa o mundo de LAN. E da mesma forma isso tudo que a gente tá falando é um fluxo ali de negociação. Pode acontecer,  
**Rodrigo Silva De Carvalho:** Ка.  
**André Paz:** não pode, tô negociando. Se o cliente não assinar, não tem efetividade nenhuma, etc. Pá, pá, pá. Uma vez tudo isso coordenado, formalizado, pronto, aí você encaminha pra LOA e aí sim é gestão do empréstimo materializar essa alteração que foi negociada e foi formalizada, entendeu?  
   
 

### 00:05:51

   
**André Paz:** Então, de qualquer forma, o workflow todo, ele é um processo separado,  
**Aurelio Saraiva:** Uhum.  
**André Paz:** controlado, separado e que não necessariamente tá dentro da gestão do empréstimo. A gestão do empréstimo começa a partir do momento que foi formalizado, assinado e combinado, que é daí para aprend como é que aquilo vai  
**Aurelio Saraiva:** Tá.  
**André Paz:** funcionar.  
**Aurelio Saraiva:** É, eu tô eu tô pensando que eh, né, é que talvez o workflow, por exemplo, de formalizar uma negociação, tá? eh seja dando baixo no contrato anterior ou fazendo um aditivo, né, alteração. Eh, talvez e me parece que talvez seja escopo do time de BSP e não do time de negociação, porque assim, ele deveria funcionar, porque assim, se eu se eu tenho um fluxo ali que tá amarrado com o fluxo de de concretização da da operação, né, para mim é escolpo deles, né, ou seja, eh, do mesmo jeito que ele sabe fazer um contrato de IQ, eles vão saber fazer um contrato de renegociação. Então, responsabilidade deles,  
**André Paz:** Isso pelo desenho,  
**Aurelio Saraiva:** né?  
**André Paz:** como a gente tava discutindo, era isso mesmo. Iam cair todos esses fluxos em BSP.  
   
 

### 00:06:49

   
**Aurelio Saraiva:** Угуm.  
**André Paz:** BSP precisaria processar ou não a necessidade de desembolso e encaminharia paraa Aloan a formalização concluída dizendo essa CCB aqui morreu e virou essa outra ou essa CCB aqui nova nasceu põe ela aí para dentro. Eh, na sequência ali de passos daria isso aí mesmo, entendeu? Só que aí o escopo que fica em LAN é simplesmente me fala aqui se eu tenho que alterar condições de um contrato vigente, uma CCB vigente ou se eu preciso criar uma CCB nova. Isso é o que chega para lô. E não todo esse fluxo dia, mas eu tenho uma proposta que pode ser concluída, não pode ser concluída, tudo isso tá fora, tá antes.  
**Aurelio Saraiva:** OK. E a parte de fund ficaria comum,  
**André Paz:** A parte de funding,  
**Aurelio Saraiva:** porque eu tenho a parte de de recompra de contrato em alguns casos,  
**André Paz:** ela vai  
**Aurelio Saraiva:** né? ou se eu não tiver recompra, eu tenho eu tenho uma alteração no fundo,  
**André Paz:** não, calma, calma.  
**Aurelio Saraiva:** né?  
**André Paz:** recompra de contratos, na verdade já é exceções, já é o mundo de funding pós contrato ativo. Eh, o que a gente tem ali é o processamento do IQ, que de fato quem tá fazendo ainda é a BSP.  
   
 

### 00:08:03

   
**André Paz:** Então assim, no momento que BSP formalizou, seja um first loan, seja um topup, seja um uma alteração, BSP já processou ali a necessidade ou não de desembolso e BSP encaminharia paraa LOAN a o que que de fato precisa ser aplicado no empréstimo da pessoa com toda a documentação de formalização concluída.  
**Aurelio Saraiva:** Inclusive, eh, aí que tá, mas eu só tenho eu tenho uma necessidade talvez de de comprar o contrato antes de formalizar de V que  
**André Paz:** de comprar o contrato. Quando se chama comprar o contrato é quitar o contrato, não é? Quitar o contrato é o IQ,  
**Aurelio Saraiva:** é eh eh não não sempre,  
**André Paz:** é aquilo que é feito em 10.  
**Aurelio Saraiva:** tá? Eu posso eu posso comprar um contrato só para fazer o aditivo, tá? Porque o que o que acontece, tá? a gente não quer ficar preso, a gente não quer ficar preso à regra do fundo. Por exemplo, o fundo não permite alterar data de vencimento, vamos supor, tá? E aí é eh o que a gente quer fazer é a gente quer comprar esse contrato, levar ele para um fundo do tipo Tempos Vida, um fundo que a gente permite editar, eh faz o que quiser com esse contrato e depois revende esse negócio aí, tá?  
   
 

### 00:09:12

   
**Aurelio Saraiva:** Esse é o fluxo, tá? que tá sendo desenhado e imaginado.  
**André Paz:** Cara,  
**Aurelio Saraiva:** Ah.  
**André Paz:** é porque tem aí isso aí pega muitas outras vias ali de problemas de otimização e vai muito além de problema de otimização de caixa, que é o nome do programa que foi dado pra gente mexer, porque esse operacional que você tá falando aí, cara, ele vai aumentar o lead time para caramba pra gente conseguir pagar o contrato pro cliente. O o o a esteira, como eu tava imaginando pra gente materializar, a resolução desse problema que você trouxe era: "Cara, não dá para fazer no fundo atual, faz o quê?" Refim, nasce em BSP com tudo pronto, em SCD com tudo pronto e vende para outro fundo e acabou o problema. Esse seria, por exemplo, um dos critérios para se tornar um top quitativo, um topup refinim normal.  
**Aurelio Saraiva:** Uhum.  
**André Paz:** Eh, não dá para fazer no fundo onde tá, cara. Qual que é o melhor caminho para seguir agora? Refim, faz nascer de novo na scd e vende daí para frente.  
**Aurelio Saraiva:** Tá beleza. Eh,  
**André Paz:** Gente  
**Aurelio Saraiva:** é, eu acho que esses pontos tem que tá bem claro aí no fluxo, tá?  
   
 

### 00:10:11

   
**Aurelio Saraiva:** Eh, assim, isso assim não é só para esse fórum, tá? É pro fórum com o Sérgio e com a Érica e tudo mais, tá? Porque assim, nas discussões, o negócio tá sendo desenhado para recompra, tá? recompra, ou seja, a gente não quer ficar limitado. Ou seja, então se a gente tem alguma restrição e que a única opção seria o reifim, a gente tem que deixar claro isso aí, por quê? Porque tem processo jurídico que tem que ser envolvido com com os fundos aí, né, em todo o trâmite envolvido, tá? Então isso impacta diretamente nas soluções aqui. Então a gente tem que ter bem desenhado, né? Eh, o que que acontece nesses casos aí com o fundo, tá? O fundo é bem crítico aí. A gente não quer ficar limitado ao fundo restringindo a gente,  
**André Paz:** Cara,  
**Aurelio Saraiva:** né, com parâmetro, né?  
**André Paz:** então é porque é isso que eu tô te falando. De todas as conversas em que eu tinha participado até então, a resolução disso era gera uma CCB nova quitando a outra e bola paraa frente.  
   
 

### 00:11:01

   
**Aurelio Saraiva:** Não,  
**André Paz:** E não vamos fazer uma esteira de recompra tentar reestruturar em outro fundo.  
**Aurelio Saraiva:** beleza.  
**André Paz:** Operacionalmente, inclusive, fica muito, muito mais  
**Aurelio Saraiva:** L beleza.  
**André Paz:** complexo.  
**Aurelio Saraiva:** Eu acho que a gente só tem que garantir que tá todo mundo com conhecimento, dependente, tá? Porque assim, no fórum do monográfico não tava com comendimento,  
**André Paz:** Tá,  
**Aurelio Saraiva:** sabe?  
**André Paz:** entendi. Entendi.  
**Aurelio Saraiva:** A Amanda,  
**Amanda Martins Castanheira:** A Érca questionou,  
**André Paz:** M.  
**Aurelio Saraiva:** a Amanda tava lá, né?  
**Amanda Martins Castanheira:** tava, a Érica questionou, a gente até tem uma conversa com ela essa semana, tá, para falar disso que ela tá ficou em dúvida essa parte de fundos, como que ia funcionar.  
**Aurelio Saraiva:** Tá beleza. Vai lá ler. foi falando aqui.  
**Alexandre Santos:** Não, tr é só durante a discussão fiquei pensando aqui e entendendo uma coisa a que a gente tava ali na discussão, ah, é negociation ou é lan e tal para fazer o componente, acho que OK, mas pensando no ponta a ponta, né, tem todos os pontos que a gente falou, putra na BSP, depois faz onboarding, tem funding e tal.  
   
 

### 00:11:58

   
**Alexandre Santos:** na estrutura, como tá desenhada agora depois que a gente review os times, tipo, é o time de reestruturação que vai tocar isso ponta a ponta, né?  
**Aurelio Saraiva:** Yeah.  
**Alexandre Santos:** Não vai criar dependência, tipo, putz, precisa que BSP faça alguma coisa para que a gente consiga mandar, tipo, como é que isso vai funcionar na real?  
**Aurelio Saraiva:** Ah, não  
**André Paz:** Ninguém é de ninguém mais, cara. Os sistemas ali são de todo mundo.  
**Alexandre Santos:** Inner source. É, é isso  
**Eduardo Costa:** É porque o time que vai manter o bem funcionando, ele é um time para atender algumas demandas do dia a dia e não dá para contar com ele para  
**Alexandre Santos:** mesmo.  
**Eduardo Costa:** essas mexidas forem necessárias. Então é um pouco disso. Talvez esse time para garantir o programa de reestruturação, ele vai mexer em uns dois, três, quatro contextos diferentes aí que são essas coisas que a gente tá dizendo. Ah, impacta em lowa, impacta em fund, impacta em bank, né? Acho que é isso que vai acontecer mesmo.  
**Alexandre Santos:** Não, boa. Então beleza, estamos alinhado. E aí a tipo a discussão ali se é mais low ou negotiation, tipo, é indiferente. Vai ser esse time que vai criar essa aplicação nova que meia um paralelo do lan restructuring ali, né?  
   
 

### 00:13:03

   
**Alexandre Santos:** Que vai controlar todas essas regras e tal.  
**André Paz:** É, na verdade é quase que uma discussão para se um dia a gente voltar na estrutura anterior da coisa, né? Porque o plano para esse ano é esse,  
**Alexandre Santos:** Beleza,  
**André Paz:** mas a gente não tá não tá fechado ainda, que é como continua daqui pra frente. Acho que é mais nessa linha aí a preocupação de com quem fica depois,  
**Alexandre Santos:** beleza.  
**André Paz:** porque é isso, a gente vai ter vários times mexendo num monte de sistemas e os sistemas não vão ter donos. Uma hora a gente vai voltar na discussão de pera aí, mas quem que é o responsável por esse aqui?  
**Alexandre Santos:** Boa.  
**Aurelio Saraiva:** É,  
**Alexandre Santos:** Agora ficou mais fácil.  
**Aurelio Saraiva:** eu eu acho que eu acho que não eh nesse momento não é o problema, até eu acho que nesse momento é é ter um time só único que faça o inercia que tem que fazer. Eu acho que o mais importante é a gente garantir que o desenvolvimento não ocorra em coisas aleatórias, né? Que ocorra nos pontos corretos. Agora, quem vai ficar para manutenção nisso depois, gente? Eu acho que é aí é um outro problema, sabe? Eh, porque senão a gente vai ficar discutindo quem que é aer disso aqui, bola de eh vai e volta, né?  
   
 

### 00:14:00

   
**Aurelio Saraiva:** E aí a gente não sai do lugar, né? A gente só tem que descobrir qual o contexto certo, independente de  
**Alexandre Santos:** É, e eu acho que é isso.  
**Aurelio Saraiva:** M.  
**Alexandre Santos:** E aí acho que chegamos num consenso aqui que não é em nenhuma aplicação existente, né? Esse cara seria um um cara novo, esse hub de negociação.  
**André Paz:** O cara mais próximo do workflow de negociação que a gente tem é o Longan Restructuring, mas ele tem coisas que não precisavam estar ali e ele não tem um monte de outras coisas que a gente precisaria colocar para ser esse componente. Aí se vale a pena um reaproveitamento ou é um cenário que tá melhor a gente falar vamos enterrar esse componente e e redesenhar toda essa estrutura.  
**Rodrigo Silva De Carvalho:** Vocês  
**André Paz:** É uma coisa que a gente vai precisar avaliar tecnicamente mesmo ali, né? planejamento da da execução aí.  
**Rodrigo Silva De Carvalho:** foram falando aqui, eu fiquei com a com dúvida do seguinte sobre esse contexto ou responsabilidade de BSP. Essa parte da formalização,  
**André Paz:** M.  
**Rodrigo Silva De Carvalho:** ela vai lá para dentro de contracts, naquele componente que vai ser construído lá, o core component.  
**Alexandre Santos:** Entendo que sim, porque hoje é o BSP contracts,  
**Amanda Martins Castanheira:** OK.  
**Alexandre Santos:** que é o que vai virar contracts lá no no components.  
   
 

### 00:15:12

   
**André Paz:** É o BSP cont isso.  
**Alexandre Santos:** Então, entendo que  
**Amanda Martins Castanheira:** Quer que eu volto aqui pra  
**Alexandre Santos:** sim.  
**Rodrigo Silva De Carvalho:** Só só tem que alinhar isso aí, né,  
**Amanda Martins Castanheira:** gente?  
**Aurelio Saraiva:** Угуm.  
**Rodrigo Silva De Carvalho:** para que o que vai ser startado aqui case com o que vai ser desenvolvido lá também, certo? senão a gente em algum momento aí vai ter um retrabalho.  
**Alexandre Santos:** e não falar, eu não sei se o se a gente tem outras outras modernizações em outras plataformas, por exemplo, aonde o contrato entra lá, que é aí para mim é sempre uma bagunça, lowan service, onde o contrato fica, se a gente vai modernizar isso também, funding, na verdade, tudo que tiver fazendo de iniciativas de evolução vão ter que estar casadas aqui, porque a gente, essa frente depende de quase toda a estrutura do ecossistema.  
**André Paz:** Uhum. Na verdade tem mudanças em BSP Contracts. BSP Contracts precisa ser adaptado com todo esse conceito. BSP Contracts hoje ele não sabe lidar com nada que não seja uma CCB que vai pagar um algum valor. Então processar uma renegociação, por exemplo, que é uma simples alteração contratual, o saldo devedor não vai ser modificado, não vai ter troco, não vai ter nada.  
   
 

### 00:16:27

   
**André Paz:** é uma capacidade que ele não tem hoje, isso precisa ser construído. Então, todo esse fluxo que a gente falou vai chegar lá, BSP Contrax vai pegar, vai fazer, vai fazer ser aditivo, vai fazer nova CCB, vai fazer alteração contratual na mesma CCB. Ele não tá 100% preparado, ele precisa de ajustes. E hoje LOAN só conhece create loan. Então o onboarding de LOAN hoje ele é viciado no conceito de que você tá ativando uma CCB nova. Isso também precisa ser modificado para que contracts contracts é quem chama o create loan contracts saiba chamar um create update loan para que ele também consiga formalizar as alterações que nas próprias CCBs ali que foram feitas. Essas duas mudanças a gente já vinha mapeando, já vinha discutindo ali que elas precisariam ser feitas para este sistema funcionar. Uma parte disso, se eu não me engano, o Manuel inclusive deixou mais ou menos preparado ali e tal, a história dos tapumes, as coisas que eles estavam construindo ali, já tava indo na nessa direção.  
**Rodrigo Silva De Carvalho:** Mas a reestruturação ela acontece, não acontece? Porque até onde eu tinha entendido é que não existe o auto serviço,  
**André Paz:** Ah,  
**Rodrigo Silva De Carvalho:** beleza? Mas tem na operação e tem um escopo limitado.  
**André Paz:** não.  
   
 

### 00:17:36

   
**André Paz:** Então, a reestruturação hoje, a menos que é porque assim, a nomenclatura ela para mim até hoje ela ainda é um problema, né? com cada fórum que você fala, o pessoal usa um termo diferente com um significado diferente. A reestruturação que existe em low and restructuring, que é aquela que a gente tem hoje, que funciona hoje, ela é simplesmente alteração contratual no contrato dentro do próprio fundo, dentro do próprio cedor. E por isso que a gente tem todos esses problemas, porque quando a gente chega num determinado credor e ele não aceita que uma certa negociação seja feita com o cliente ou ele não processa ou a gente já teve muitos casos que oBank não tinha tecnologia para processar e enquanto ele não tinha tecnologia, a gente não conseguia formalizar de fato no sistema deles uma renegociação específica com o cliente. O que que acontecia? a gente simplesmente não dava opção nenhuma pro cliente e ele saia prejudicado porque a gente vendeu o contrato dele para um fundo que não tinha capacidade depois de aceitar a negociação. Então esse é um dos problemas que a gente pretende consertar, certo? Porque o que tem hoje é isso, são alterações no próprio credor. É até um fluxo diferente. Quando a gente tá falando da nova CCB, você pega a assinatura do cliente e vamos embora.  
   
 

### 00:18:45

   
**André Paz:** Quando a gente tá falando da das renegociações, como elas são feitas hoje, que são orquestradas por Long Restruturing, ali, a gente pega a nuência do representante do fundo. Ele é um termo aditivo que ele precisa ser assinado pelo cliente e pelo gestor lá, pelo representante do fundo, dando ciência, dando, né, confirmando ali, consolidando que aquela alteração ali, ela é válida. Então, até o workflow ali, o conjunto de assinaturas que tem que ser coletado para você formalizar é diferente. E é o que a gente tá tentando unificar.  
**Amanda Martins Castanheira:** Então, falamos de deixar mais um negciation hub aqui, né? Onde pegar o long st?  
**André Paz:** É, o Luan Restructuring nesse desenho ele não existe.  
**Amanda Martins Castanheira:** Não  
**André Paz:** É, Luan até tá junto de servicing ali por causa dessa confusão que o Alê mesmo trouxe ali, mas é assim, ona em lancificamente. Mas nesse fluxo aí, essa setinha que você tá vendo aí é a parte ainda de prepara a reestruturação, porque a gente tem um desenho ali de na hora de preparar a oferta que vai ser feita pro cliente. Como a gente tá falando de uma reestruturação, você tem que saber só do devedor do cliente. Então, é o fluxo de obtém saldo devedor e faz a nova simulação com os dados do  
   
 

### 00:20:25

   
**Amanda Martins Castanheira:** Угу.  
**André Paz:** saldo devedor, que é inclusive aquela quebra daquela discussão que a gente também teve no passado ali sobre as calculadoras e os escopos das calculadoras. calculadora de servicing, calculadora de pricing. A gente busca de servico, devedor, a gente transmite para pring o saldo devedor, pricing se mantém no no papel ali de fazer as simulações. Pricing não precisa conhecer regras, peculiaridades de saldo devedor, gestão de custa, nada do gênero. Pricing precisa saber quanto o cliente tá devendo, com com que saldo devedor ele faz a conta. E aí tem um problema que a gente tem que tem uma decomposição ali desse saldo devedor ali que eu já entendi que a gente tem que tem que fechar, né, Marcelo?  
**Marcelo Lucio Onofre Nogueira:** Sim,  
**André Paz:** É,  
**Marcelo Lucio Onofre Nogueira:** tava tava tava passando sobre isso hoje.  
**André Paz:** então, mas para todos os efeitos ficaria assim, eh, pega saldo dev, esse componente orquestra, né, o fluxo. Então ele pega saldo devedor numa ponta, manda para a outra ponta para pedir a simulação, mostra pro cliente a oferta, né? Então, com a integração do microfront lá, como a gente falou, uma vez que o cliente dá o aceite na oferta, ele ainda vai coordenar o a execução final ali da política e vai encaminhar paraa Lap, que aí a BIU vai pegar, vai dar sequência no workflow e vai encaminhar paraa BSP.  
   
 

### 00:22:02

   
**André Paz:** E aí o que que acontece? Eh, não importa ainda o tipo da renegociação, a BI vai receber todas as renegociações, sejam elas refinanciamento, sejam elas troca de de parcela que dava para ser feito com com alteração simples de de contrato ali. A BIU vai passar por todas e vai revisar todas e vai encaminhar todas para BSP Contrax. BSP Contracts é que depois vai ter que saber se é um aditivo, se é uma nova CCB inteira, etc. Aí já é o desenho bem mais lá para baixo. É, Bi recebeu, fez o workflow dela, revalidou se precisa de biometria nova, se a própria biometria que já tem, ela continua válida e tal, revalidou, se tem algum problema com o documento, problemas ali, questões relacionadas à garantia. Aquela história que a gente falou do DUT é uma coisa que me parece que dentro desse workflow aí, de alguma forma tem que ser marcado, eh, se precisa ou se não precisa. E tudo isso vai ser encaminhado para BSP Contracts que vai processar, vai, na verdade, pela última discussão que a gente teve, pegar os dados da Lap. A gente vai usar a LAAP como repositório central dessas informações todas. Não é a Bill que vai encaminhar as informações para lá pelo desenho que a gente tinha discutido o mais recente que eu me lembro.  
   
 

### 00:23:22

   
**André Paz:** vai processar o desembolso, que é esse número sete aí, a setinha direto para lá, caso exista, porque nem sempre vai existir e ela também vai ter recebido todos os fluxos que não vão existir, certo? Vai rodar, na verdade vai processar o desembolso, não, antes vai rodar a política de assinatura, depois vai processar desembolso e por último vai ativar a cobrança das novas condições em Lowan. Então é isso que o que que eu tava falando no final, vai virar um create update para lo lá no fim do fluxo. Depois passou por tudo. Esse era o desenho. M.  
**Amanda Martins Castanheira:** Para mim faz sentido, mas eu tenho a minha visão de  
**André Paz:** M.  
**Amanda Martins Castanheira:** produto. Ficava centralizado aqui, né? Discussão hoje ficará.  
**André Paz:** É, aí foi o que a gente falou, pelo desenho de estrutura nova, é do o time da do programa de reestruturações vai ter que mexer nesse negócio todo. Tem aí nesse desenho aí, na verdade, todos os sistemas que são impactados. Tem que mexer lá em Loan, tem que mexer, tem a parte ali com, eu nem sei se decisão ind, né? Eu fiz essa parte sem entender muito bem ali da foi aquela conversa que a gente teve de manhã.  
   
 

### 00:24:56

   
**André Paz:** Acho que puxa de decision mesmo, né? Pelo que o  
**Eduardo Costa:** O o que a política para  
**André Paz:** falou,  
**Amanda Martins Castanheira:** S.  
**Eduardo Costa:** análise?  
**André Paz:** a aqui na verdade a gente tá falando mais sobre a préq, mas depois a política também de qualquer forma vai bater em decisione. A dúvida foi mais se a préq vinha de decisão  
**Eduardo Costa:** Então,  
**Amanda Martins Castanheira:** Oi,  
**Eduardo Costa:** hoje a PRPQ foi feita por fora de decision,  
**Amanda Martins Castanheira:** M.  
**Eduardo Costa:** né? Foi uma estrutura que time de de tá lá, machine learning criou. Eh, a gente pode rediscutir assim, ter um como se fosse uma política, uma regra que não precise no crio, mas passe por outro lugar, porque componente de decision engine ele foi criado com essa capacidade, sabe, de conhecer motores diferentes. Então, se hoje a gente tá sempre pensando que a préqor interno, eu acho que faz sentido passar por ele. Vai que um dia a gente decida trocar para passar por um outro motor, né? E aí mantém essa integração. Acho que vale a gente discutir isso sim.  
**André Paz:** Então, essa é uma parte do desenho que de qualquer forma assim eu puxei da cabeça ali mais ou menos o que eu imaginava,  
**Eduardo Costa:** M.  
**André Paz:** mas eh você você tem muito mais contexto sobre isso do que eu, Edu.  
   
 

### 00:26:11

   
**André Paz:** Então assim, se não é decision de iniciar uma outra ponta ali, cara, eh sabe a questão é a os dados ali da préq eles vão ter que ser consultados por esse componente em algum lugar. Aí a gente só precisa fechar exatamente de onde vem as as informações.  
**Amanda Martins Castanheira:** É, hoje de manhã Dani falou um pouco disso aqui, tá? Hoje é viabet manual com S maker.  
**Alexandre Santos:** Então isso para processar, né?  
**Amanda Martins Castanheira:** Да.  
**Alexandre Santos:** Mas aí ele isso gera, até pelo que ela falou lá, gera uma tabela no esqueci o nome do serviço da WS e  
**André Paz:** Dam  
**Alexandre Santos:** Dynamo. Isso gera uma tabela no Dynamo que depois para decis consultar hoje tá passando pelo crio, né?  
**Eduardo Costa:** É esse processo aí do 6 de que ele imagine que é o processamento offline que vai acontecer de tempos em  
**Alexandre Santos:** Ja.  
**Eduardo Costa:** tempos e o objetivo é gerar um resultado já pré-calculado para uma base de clientes. Mas o resultado pré-calculado ele não é o suficiente para ter uma regra de pré-P, ele é só um uma variado, né? Então quando a gente fala pré-P é alguma estrutura ali onde vão ter algumas regras que ele vai consultar dados. Um deles é esse que foi processado offline maker e vai ter lá ali uma tabela de decisão, sabe?  
   
 

### 00:27:34

   
**Eduardo Costa:** Ah, se tem esse dado, se tem isso, se tem isso, aprova, etc, etc, reprova. Então, eh, esse input aí do do processamento em BET é só para gerar uma base, só que a lógica de preparar essa base e tomar decisão.  
**Alexandre Santos:** É, acho que aqui o o ponto do desse acesso é essa primeira chamada que que é para saber se a pessoa tá na base elegível, ela é uma chamada que vai ter maior volume. Tipo, todo mundo que logar no app tiver um contrato, tipo, todo mundo que logar no app, a gente vai bater para saber se ele tem um contrato elegível para mostrar o banner da de reestruturação.  
**Eduardo Costa:** Угуm.  
**Alexandre Santos:** Então aqui vai ter um maior volume, por isso tentar evitar o crivo. Se a gente passar pelo pela préq normal e a préq consultar essa base, tá tá tranquilo. Eh,  
**André Paz:** M.  
**Alexandre Santos:** a ideia é ter uma resposta falando, pode mostrar para esse cara que ele tem reestruturações disponíveis. Aí quando ele entrar na jornada, aí sim chama decision passando pelo crio, executando política mesmo, que vai ter mais informações ali para preparar a oferta dele. Já tinha entendido que era esse o  
**André Paz:** Na verdade,  
**Alexandre Santos:** fluxo,  
**André Paz:** eu tava imaginando que a gente ia ter pré-mastigado essas opções já também.  
   
 

### 00:28:36

   
**Amanda Martins Castanheira:** Tá.  
**Alexandre Santos:** não vai ter nessa nessa base tem.  
**Eduardo Costa:** Eu não.  
**Alexandre Santos:** Então quando a gente pergunta se o cara é elegível, é elegível a qualquer opção. Se falar que é elegível a uma opção, aparece o banner. Quando o cara clica no banner, ele vai pra primeira tela do componente que lista as opções que já estão pré-calculadas, ele escolhe algumas, aí a gente vai paraa oferta.  
**André Paz:** Isso é porque do jeito que você falou, na minha cabeça,  
**Alexandre Santos:** Não,  
**André Paz:** a gente ia no crio perguntar para mostrar a lista dos das opções,  
**Alexandre Santos:** não.  
**André Paz:** os cardzinhos lá, não. Beleza.  
**Amanda Martins Castanheira:** só para aprovar, né?  
**Alexandre Santos:** Vai lá, mando. Boa sorte.  
**Eduardo Costa:** Bom,  
**Amanda Martins Castanheira:** Obrigada.  
**Rodrigo Silva De Carvalho:** Oh.  
**Amanda Martins Castanheira:** Tá bom. Eu antecipei esse que o Alé tinha pedido, tá? diz que foi para as três. Aí eu deixei até 4:30, se vocês conseguirem.  
**André Paz:** Consigo. M.  
**Eduardo Costa:** É, mas o que o Alê falou é isso mesmo.  
**Amanda Martins Castanheira:** Amen.  
**Eduardo Costa:** O caso que tem hoje de top é exatamente desse jeito.  
   
 

### 00:29:48

   
**Eduardo Costa:** Tem um processo offline que ele roda, já decide ali se é ou não elegível, fica disponível ali numa base. Toda vez que o cliente abre o app, ele bate num API. Essa P consulta essa base, fala sim ou não. Então é uma consulta que tem alto volume, mas ela é bem rápida de responder porque já tá tudo calculado previamente. Então vai ser exatamente essa mesma ideia. E aí tem um outro time que é o de eh programa de risco, que ele tá ele vai trabalhar para ter esse processo de processamento em bet atualizado, né? Então já vai ter todo um padrão para acessar esse dado, etc. Eles que vão puxar isso. Então talvez para esse time de reestruturação, ele não tenha que fazer muitos desenvolvimentos para ter o acesso a essa pré-apq já disponível. Eh, é algo que já tá ali na como prioridade de um outro  
**Amanda Martins Castanheira:** Que tímido.  
**Rodrigo Silva De Carvalho:** Programa de risco.  
**Amanda Martins Castanheira:** Ah,  
**Eduardo Costa:** É.  
**Amanda Martins Castanheira:** o do programa eles já vão fazer já tá. Ã, querem fazer um desenho mais novo, atual? É. Acho que a gente ficou de mandar para Nalund. É uma versão  
**André Paz:** feito um outro desenho desse desse fluxo.  
   
 

### 00:31:34

   
**André Paz:** Deixa eu ver se eu acho aqui.  
**Amanda Martins Castanheira:** que ela tentou simplificar aqui, ó, essa versão, mas aí faltaram os alguns passos.  
**Rodrigo Silva De Carvalho:** Так.  
**Amanda Martins Castanheira:** O pass fez umas 10 versões,  
**André Paz:** Ah,  
**Amanda Martins Castanheira:** né?  
**André Paz:** tem um monte de desenho desse negócio já. Eu tenho um outro inclusive que não é esse que tá no miro aí que eu fiz. Deixa eu ver se eu acho aqui. Não, isso aqui é outra coisa.  
**Amanda Martins Castanheira:** Acho  
**André Paz:** esse aquilo que eu fiz quando a gente foi falar de se era collections ou era fin opt ali que eu acho que ele tá um pouco mais simples nessa sequência também. Não sei se vai vai ajudar muita coisa, né, esse desenho.  
**Alexandre Santos:** Então, mas mas meu ponto é esse, tipo, a gente tá fazendo um desenho para levar no detalhe. Eu tô entendendo que tirando o processamento da base, aquele segundo desenho ali que tem as setinhas mais arredondadas, tá? Esse não, esse é o simplificado da Lu. Acho que até em  
**Amanda Martins Castanheira:** Isso. Mas esse aqui era muito longo para  
**Alexandre Santos:** cima.  
**Amanda Martins Castanheira:** levar. Era para ser o mais simplificado possível, só que aí aqui acho que faltou mais para esse caminho aqui, sabe?  
   
 

### 00:33:47

   
**André Paz:** Mas aí nesse desenho, o que mais que de detalhe a gente quer acrescentar nele? Eu não.  
**Alexandre Santos:** É, é que eu acho que aqui esse desenho aqui a Nalu abstraiu para poder levar pra  
**André Paz:** M.  
**Amanda Martins Castanheira:** Угуm.  
**Alexandre Santos:** galera da mesa ali os silvos poder entender, né, para não ficar complexo. Acho que ele até tem uma ordem aqui chamando. Nesse aqui eu acho que não tem muito que a gente adicionar. Acho que aqui tem adicionar o processamento ali da base de elegíveis, né, aquele parte já com a base processada. E aí talvez ali onde a gente tem essa decisão se a first loan detalhar melhor essa escolha que a gente olha para base de elegíveis para entender se se o cara vai ficar elegível e colocar as políticas ali na frente, né? Ele já é o mais simplificado possível. M.  
**Amanda Martins Castanheira:** É, esses amarelos foi o que eu coloquei, tá? Seria mais ou menos isso.  
**Alexandre Santos:** É isso. Eu só não sei como colocar que o processo em bet prepara a base anteriormente,  
**Amanda Martins Castanheira:** V.  
**Alexandre Santos:** né? Já é uma base pré-preparada.  
**Amanda Martins Castanheira:** É, eu ten que colocar antes aqui.  
**Alexandre Santos:** Ele  
**Amanda Martins Castanheira:** Pode perguntar também.  
   
 

### 00:35:05

   
**Amanda Martins Castanheira:** M.  
**Vinicius Villar:** Foi mal, galera. Eu eu tinha uma consulta às três e eu não vi que tinha trocado o horário.  
**Alexandre Santos:** é  
**Ivan Domingos Francisco:** Foi,  
**Vinicius Villar:** Aí cheguei cheguei bem atrasado aqui.  
**Ivan Domingos Francisco:** eu também não tá  
**Vinicius Villar:** Desculpa. Eu só fiquei numa dúvida. A, essa vocês colocaram a aplicação de renegociação antes do first loan ali,  
**Amanda Martins Castanheira:** Eu  
**Vinicius Villar:** de alguma forma esse serviço novo, ele vai tá em comunicação com Negotiation Hub também?  
**Alexandre Santos:** o Negociation Hub.  
**Vinicius Villar:** O negotiation hub de collection não? Ou a gente voltou para Tô misturando as coisas aqui.  
**Alexandre Santos:** Não, não, não é o de collections, não. É uma É,  
**Vinicius Villar:** Ah, tá.  
**Alexandre Santos:** não é o de collections,  
**Vinicius Villar:** Ah,  
**Alexandre Santos:** não.  
**Vinicius Villar:** fou  
**Alexandre Santos:** É uma aplicação que aí a gente ainda não sabe se vai ser a loan restructuring ou se vai ser uma nova.  
**Vinicius Villar:** o collection tá sendo ali que ele recupera ali no início,  
**Alexandre Santos:** Exato.  
**Vinicius Villar:** né?  
**Alexandre Santos:** Col recupere o backoffice ali.  
**Vinicius Villar:** Ah, tá bom.  
**Alexandre Santos:** Os dois vão bater. Não, na verdade não.  
**Vinicius Villar:** Beleza.  
   
 

### 00:35:55

   
**Alexandre Santos:** Só recupera mesmo. se vai bater direto.  
**André Paz:** M.  
**Amanda Martins Castanheira:** tinha mudado o horário que o Aurélio pediu para antecipar, por isso que acabou sendo meio de última hora. Aí a gente conversou, ele teve que sair às 4 horas, ele até fez um  
**Ivan Domingos Francisco:** Ah, não, desculpa, eu só comentei tranquilo porque eu tava em outra também.  
**Amanda Martins Castanheira:** Oi,  
**André Paz:** M.  
**Ivan Domingos Francisco:** Eh, pois tô chegando agora. Mas de boa, tá, Manda?  
**Amanda Martins Castanheira:** né? Eu acabei mudando que ele pediu, ã, mas a gente tava falando das regras e realmente onde ficar. E aí, eh, como que a gente adapta esse e essa versão mais completa do C4, tá? Por isso que tá com esse nome aqui de aplicação. Se quiser a gente coloca barra negociation hub, que é o que seria aqui,  
**Vinicius Villar:** M.  
**Amanda Martins Castanheira:** tanto aqui e tanto aqui. E agora no fazer um desenho aí.  
**Eduardo Costa:** Olha,  
**Amanda Martins Castanheira:** É  
**Eduardo Costa:** esse Negociation Hub seria aquela mesma aplicação lá de da plataforma de negociação? São coisas diferentes,  
**Alexandre Santos:** são coisas diferentes.  
   
 

### 00:37:16

   
**Alexandre Santos:** É outro cara. A plataforma lá de negociação em algum momento vai usar o Negociation Hub.  
**Eduardo Costa:** tá?  
**Alexandre Santos:** Se a gente tiver numa negociação para regularizar, a gente fazer uma reestruturação, ela vai usar e não não orquestrando.  
**Eduardo Costa:** E acho que pelo menos esses nomes aí, acho que podem gerar confusão e questionamentos, né? Porque que um é um hubo é uma plataforma se se é tudo negociação?  
**Vinicius Villar:** Ah.  
**Amanda Martins Castanheira:** E ele tava aqui também,  
**Alexandre Santos:** Ele tinha que ter um,  
**Amanda Martins Castanheira:** né?  
**Alexandre Santos:** esse negotiation hub deveria ter um nome mais voltado para para reestruturação ou algo assim, né?  
**Eduardo Costa:** Então,  
**Alexandre Santos:** Ok.  
**Eduardo Costa:** uma, eu não conheço muito meu fluxo, mas eu já ouvi pessoas eh perguntarem de a gente não pode pegar lá o componente de long restructir ele para atender esse cenário de novo programa de estruturação. Isso é viável ou ou são coisas muito diferentes assim? M.  
**André Paz:** Então, foi aquilo que eu falei antes lá, eh, hoje ele é viciado em fazer aditivo de contrato. ele analisa uma série de regras dos fundos ali, inclusive para fazer esse processo. Ele tem uma parte que é aproveitável. Eh, quando você tá pensando ali, por exemplo, no desenho de uma API mais flex, em que se o cliente quer fazer três, ele tem acesso ali a posterga uma parcela, estende o contrato como um todo e faz mais tais modificações ali.  
   
 

### 00:38:56

   
**André Paz:** A API dele já é toda desenhada para você, por exemplo, ter esse suporte. Então assim, o design do combo de Reneg, ele é muito parecido com o que a gente vai precisar para esse hub, mas a infraestrutura que tem por baixo, ela tá bastante viciada só em aditivo, ela tá preocupada com controlar o workflow todo das assinaturas lá, que é um fluxo que a gente passaria para dentro de BSP Contracts. Então assim, tem coisas nele que dá para aproveitar, mas tem um conjunto de coisas nele ali que não também não não estaria mais no escopo desse componente. Aí, por isso que a gente tem que pesar se vale a pena o o reaproveitamento ou simplesmente faz o copy paste da parte boa dele lá e aproveitável e segue dali, por exemplo.  
**Vinicius Villar:** É, eu acho que de aproveitar mesmo ali muito, muito pouca coisa que a gente consegue. Até o próprio combo mesmo ali a gente já teria que mudar, né? Que ele ele entra,  
**Eduardo Costa:** SP  
**Vinicius Villar:** eu entendo um pouco ali nessa parte das offers ali de fato já trigar processo de chamar pricing para calcular as coisas e tudo mais. El tá todo construído em cima da calculadora de servicing ali ainda, né?  
**André Paz:** Ah,  
**Ivan Domingos Francisco:** Talvez,  
**André Paz:** então já não aproveito.  
   
 

### 00:40:09

   
**Ivan Domingos Francisco:** talvez o combo teria que bater na PQ  
**André Paz:** F.  
**Ivan Domingos Francisco:** ali.  
**Vinicius Villar:** Não, acho que o  
**Ivan Domingos Francisco:** Se fosse pensar, se fosse pensar em evoluir o combo assim para para  
**Vinicius Villar:** combo  
**Ivan Domingos Francisco:** atender, porque hoje ele tem as regras lá, né?  
**Vinicius Villar:** é o que a gente aproveitaria e mesmo assim eu acho que modifica ainda é é aquela parte dos limitantes ali, que que que são os limitadores de cada operação. Mas ainda assim, uma vez que a gente vai já pra criação de um combo passando as esses valores, né, ele já vai entrar nisso que o Pass comentou. ele vai estar preocupado ali com uma cadeia de transições e e toda uma orquestração ali que a gente já lida hoje dentro de long restructoring.  
**Ivan Domingos Francisco:** Mas aí, eh,  
**Eduardo Costa:** Mas assim, imagina no fim do ano,  
**Ivan Domingos Francisco:** Yeah.  
**Eduardo Costa:** quando todos esses programas forem implementados aí de programa restruturação, entre outros, esse componente de long restructe vai continuar existindo fazendo o que ele faz hoje? ele vai sumir. Então, tipo, se a gente fosse aproveitar ele, seria só aproveitar o o nome,  
**André Paz:** Não.  
**Eduardo Costa:** mas com o tempo ele a gente iria implementar um monte de coisa nele e o que tem hoje iria saindo e no final ele seria o mesmo componente, mas totalmente refeito.  
   
 

### 00:41:30

   
**Eduardo Costa:** Basicamente é isso.  
**Vinicius Villar:** Isso.  
**André Paz:** Sim.  
**Eduardo Costa:** É porque assim e eh a gente tá muito preocupado sobre o componente, a implementação de reaproveitar ou não, mas quando a gente compartilha externamente esses desenhos, né, para para uma área de negócio, nível acima, eh eu tava pensando se para esse desenho alto nível a gente mostrar isso, porque talvez faça mais sentido, sabe? é o componente que vai cuidar do processo de reestruturação. Eh, por mais que hoje o que tem nele ali são coisas diferentes, né? Que aí a forma de transitar do jeito que ele é hoje para um novo sistema e acho que é mais  
**André Paz:** M.  
**Eduardo Costa:** um problema mais baixo nível que a gente teria que resolver.  
**Ivan Domingos Francisco:** E aí, nesse desenho aqui, esse componente, independente se vai evoluir ou outro, essa aplicação de renegociação, negciation Hubxs queria trigar nele  
**Vinicius Villar:** Aí seria ele.  
**André Paz:** Go.  
**Vinicius Villar:** Acho que a discussão aqui é se a gente não vai construir tudo em long restructor,  
**Ivan Domingos Francisco:** ou seria ele?  
**Alexandre Santos:** Ele é,  
**Vinicius Villar:** hein?  
**Ivan Domingos Francisco:** Tá. É,  
**Alexandre Santos:** ele é o negócio,  
**Vinicius Villar:** Já.  
**Ivan Domingos Francisco:** tá.  
**Alexandre Santos:** ou seja, ele é ele é a parte do Negociation Hub que orquestra as regras.  
   
 

### 00:42:45

   
**Alexandre Santos:** Aí é igual o desenho que Aurélio tava fazendo.  
**Ivan Domingos Francisco:** О.  
**Alexandre Santos:** A gente vai ter outros componentes que é tipo frontend, um microfrontend para entrar no meio da jornada, um alguma coisa para disponibilizar atendimento ali via WhatsApp e afins. Então o a o canal que a pessoa vai usar vão ter outros componentes, mas as regras e a orquestração ali vai est nesse cara.  
**Eduardo Costa:** É, nem que a gente pegue o componente atual aí, chame de antigo e comece a fazer o novo, mas eu acho que o nome é bom para usar dentro desse contexto, porque acho que se usar esse hub de negociação aí vai gerar muita confusão com a plataforma lá que vai evoluir do contexto de collections, mas aí é mais a questão de nome para evitar confusões.  
**Amanda Martins Castanheira:** de restruting  
**Vinicius Villar:** Ai, eu eu acho que faz sentido. a gente nem que crie um módulo novo lá e vai brincando em cima dele.  
**Eduardo Costa:** Hoje é, esse é um, do jeito que tá hoje, ele é um sistema que tem muita mudança. Vocês jeito ele tá mais estável assim.  
**Vinicius Villar:** Ele é ele é complicado. Ele tem algumas versões dentro dele ali. Ele, por exemplo, home roda num fluxo antigo ainda em que o cliente assinava uma simulação, uma proposta de simulação e todo o fluxo ainda é manual lá dentro de geração do aditivo.  
   
 

### 00:44:36

   
**Vinicius Villar:** Auto já tá no fluxo de aditivo. E aí seria ainda tem o combo lá dentro que benefícios hoje paraas banguelas e para eh ai aquele negócio lá de refinanciamento lá de novo vínculo. É o novo vínculo utiliza o combo no processo. Então assim, você tem cada bu tá num pedaço do long restructuring lá, umas três versões diferentes rodando dentro  
**Alexandre Santos:** Nossa, mano,  
**Vinicius Villar:** dele.  
**Alexandre Santos:** mas agora você puxou um fio de cabelo debaixo do tapete e veio um urso. Porque se é a parada de de novo vínculo tá usando a reestruturação,  
**Vinicius Villar:** É.  
**Alexandre Santos:** como é que isso vai ficar nessa nova jornada? Porque a parada de novo vínculo é sem o cliente, né? um a um work around ali por baixo dos planos  
**Vinicius Villar:** Isso.  
**Alexandre Santos:** que a gente fala: "Ó, o cliente assinou isso aqui um ano atrás e bora empurrar para dentro uma reestruturação Não.  
**Vinicius Villar:** A mesma coisa da renegociação de Banguelas lá hoje também é um ticket que é aberto pro time de Low, com quais contratos tem banguela e a gente traz esses caras paraa implência.  
**Ivan Domingos Francisco:** Tudo sem anuência aí.  
**André Paz:** sem. É porque assim, se não é um fluxo, não é um workflow de reestruturação, de negociação com o cliente, novo desenho, a gente vai implementar o update lá em LOL.  
   
 

### 00:45:54

   
**Vinicius Villar:** Угуm.  
**André Paz:** Então, esses aí teoricamente são um outro fluxo de modificação contratual sem o envolvimento do cliente, que não estão no escopo do desse componente aí.  
**Alexandre Santos:** Beleza, entendi. Faz sentido,  
**Vinicius Villar:** Ja.  
**Alexandre Santos:** mas tá no escopo de quem?  
**André Paz:** de LAN. Loan tem a a É, não tá, você diz essa outra parte aí,  
**Alexandre Santos:** É porque na estrutura nova dos times que a gente fez,  
**André Paz:** né?  
**Alexandre Santos:** tipo, isso ficaria perdido em algum lugar, porque é uma feiture que hoje funciona ali de revínculo das banguelas e não tem nenhum programa para fazer isso acontecer. E os times de KTLO, até onde eu entendi, não vão tocar iniciativas desse tipo. Então esse é um uma ponta solta na da forma como a gente se organizou.  
**André Paz:** teoricamente vai continuar lá em long restructuring, nesse desenho aí, mantido pelo time de sustentação de de eh como é que é? Loan, eu esqueci o nome que usou, foi eh isso lá.  
**Vinicius Villar:** Ah, mas é  
**André Paz:** E aí é esse ponto ou a gente vai para um movimento em que o time de reestruturações vai  
**Vinicius Villar:** que  
**André Paz:** costurar um um módulo novo inteiro dentro de Luan Restructuring ou a gente vai construir um workflow apartado?  
**Vinicius Villar:** essa parte do revínculo, acho que daria para aproveitar esse fluxo.  
   
 

### 00:47:32

   
**Vinicius Villar:** a gente inverte a ordem porque hoje a BU tá identificando, né, o novo vínculo e dando sequência a partir de lá. Talvez esse componente deveria ser o cara que identifica e passa isso adiante paraa BU dar o seguir com o fluxo de onboarding dele normal, como a gente tá meio que desenhando aqui. Então, pro revínculo, beleza, a gente teria um probleminha que seria nas banguelas, mas aí eu entendo que banguela poderia cair em collection. talvez o fluxo partir de de de collection para poder fazer essas renex banguelas ali.  
**André Paz:** É, as modelas eu não sei, mas o o fluxo do do coisa você falou, você tem razão. Eh, o revínculo, na verdade, é uma renegociação,  
**Vinicius Villar:** Yeah.  
**André Paz:** né? você tá entrando em contato com o cliente ali para de certa forma fazer um refinanciamento da CCB dele. Você vai criar uma CCB nova que ele foi revincular, quando ele revinculou para quitar a CCB anterior dele. Para todos os efeitos ali, é um é um lead de uma RENEG do contrato dele, da CCB atual dele, que já perdeu o vínculo no  
**Alexandre Santos:** Mas não tem contato com o cliente,  
**Vinicius Villar:** Yeah.  
**André Paz:** revínculo.  
**Alexandre Santos:** é portabilidade compulsória.  
   
 

### 00:48:44

   
**André Paz:** Não tem nada.  
**Alexandre Santos:** Ele tem um novo link.  
**André Paz:** Tem na compulsória,  
**Alexandre Santos:** Hã,  
**André Paz:** mas a compulsória a gente vai, a compulsória não é não, não é um esquema temporada pra gente matar o legado.  
**Alexandre Santos:** não, a compulsória é para sempre.  
**Vinicius Villar:** É, a compulsória que é o da data prév mesmo, que é os que já nasceram com o termo lá adicionado na CCB,  
**Alexandre Santos:** É  
**Vinicius Villar:** no contrato e tudo mais.  
**Alexandre Santos:** a compulsória é a  
**Vinicius Villar:** Mas ainda assim,  
**André Paz:** Ja.  
**Alexandre Santos:** compulsora.  
**Vinicius Villar:** mas ainda sim a gente tinha falado de fluxos ali que talvez algum alguns parâmetros configuráveis de quais fases esses contratos poderiam ou não passar no processo de renegociação, uma vez que vai para BU, né? Por exemplo, ah, precisa de uma nova assinatura,  
**Alexandre Santos:** M.  
**Vinicius Villar:** precisa de alguma coisa. Eu lembro da gente discutir alguma coisa nesse sentido. Então, se a gente vai ter essa pré-configuração, ainda assim a gente tá num cenário em que a gente pode jogar pro BU. BU lida com as questões que precisam lidar, que já faz hoje e faz o envio para pra lowa. E a gente remove aquele penduricio que foi feito lá, que é o que usa o combo no pós, né, pós onboarding, é a hora que a gente chama o combo para fazer o shift lá da parcela.  
   
 

### 00:49:48

   
**Vinicius Villar:** Então a gente aproveita esse fluxo para remover isso lá de low.  
**Alexandre Santos:** Nossa, tem mais isso ainda, o shift da parcela.  
**Vinicius Villar:** О.  
**Alexandre Santos:** Se a gente for entrar nessa discussão com o bagulho que a Dani trouxe lá de Long account e cobrado,  
**André Paz:** Ah, esse aí,  
**Alexandre Santos:** isso aí,  
**André Paz:** esse aí é um enxabu lá com L.  
**Alexandre Santos:** esse aí He.  
**André Paz:** Mas inclusive eu tava precisando da memória, Al. O ponto mais sério que era o que o Caik tava trazendo não era bem esse, eram algumas renegociações que a gente fazia que tornavam o cliente ir na implant de implant de novo sem desembolsar um centavo.  
**Vinicius Villar:** Так.  
**André Paz:** Aí esses aí eles entram no no no caminho das fraudes ali fiscais ali. Isso é meio complicado, né? Você tem PDD que você tem que fazer porque o cara tá na adimplant, aí você faz uma mudança lá, não recebe um centavo do cara e converte ele em adimplant de novo, sendo que você não tem garantia nenhuma de que ele vai pagar, porque até então ele não pagou nada. Esses aí são os mais tensos de todos, assim, né, que a gente tem tem esse esses fluxos  
**Alexandre Santos:** E esse e esse é exatamente a portabilidade compulsória do econsignado,  
   
 

### 00:50:50

   
**André Paz:** acontecendo.  
**Alexandre Santos:** né? Que ele tá inad porque ele não pagou uma parcela, uma ou algumas parcelas, ele consegue um emprego novo e a gente fala: "Agora vamos reestruturar o contrato e meter para dentro.  
**André Paz:** Mas o argumento do consignado, ele pelo menos ele tem uma ponta, você não recebeu um centavo, mas você botou ele num fluxo que ele vai, ele vai ser cobrado compulsoriamente também. A data prév vai disponibilizar lá e vai vai cobrar da empresa. Então assim, essa pelo menos é uma mudança um pouco melhor de você justificar do que simplesmente, ah, eu fiz um combinado aqui com o cliente, ele não me mostrou nenhuma capacidade de pagamento, nada, e eu converti ele a implanté aqui da assinatura nova que ele me deu, entendeu?  
**Alexandre Santos:** Boa,  
**Amanda Martins Castanheira:** Só porque ele criou uma promessa.  
**Alexandre Santos:** boa,  
**Amanda Martins Castanheira:** Criou uma promessa e  
**André Paz:** Eh  
**Amanda Martins Castanheira:** vai  
**André Paz:** M.  
**Alexandre Santos:** boa, boa. Nosso timing tá acabando e já precisava ter ido paraa outra,  
**Amanda Martins Castanheira:** Sim.  
**Alexandre Santos:** mas que que a gente sai daqui de próximos passos?  
**Amanda Martins Castanheira:** Eu entendo que trabalhar num desenho aí pass você conseguir me ajudar  
**André Paz:** Eu  
**Amanda Martins Castanheira:** numa versão assim.  
   
 

### 00:52:02

   
**Amanda Martins Castanheira:** Acho que talvez pegar essa daqui e a gente tentar fazer uma versão com esses fáces aqui.  
**André Paz:** tô com dificuldade de entender o que que tá precisando enriquecer no desenho ainda, Amanda. Mas a gente pode bater um papo depois,  
**Amanda Martins Castanheira:** Eu acho que  
**André Paz:** se for o caso, você me ajuda a entender, eu te ajudo a desenhar. Так.  
**Amanda Martins Castanheira:** tá seria esse amarelo aqui. que causou bastante assim irritação é porque que tá meio dividido esses três, sendo que a gente tá falando que vai ser uma visão, estruturação, reestruturação única. Então, que que aqui a gente acabou dividindo? Acho que mexi talvez nessa parte. E aí o resto,  
**André Paz:** Так.  
**Amanda Martins Castanheira:** parte de política. Não sei se precisa tanto detalhe, mas pelo menos vai ter que puxar ainda desse de um dia.  
**Alexandre Santos:** É, eu acho que o problema desse desenho é que volta um pouquinho pra esquerda, mano. Ele não deixa claro que, tirando os cards amarelos que agora tão, né, o desenho original, ele não deixa claro que houve uma base pré-processada. né? Tem ali na decisão a gente pergunta se é um fortil.  
   
 

### 00:53:08

   
**Alexandre Santos:** Aí mudou aqui a visão, não sei se alguém sabe eh então acho que aqui tem um um uma coisa de deixar claro que houve um pré-processamento aqui, uma elegibilidade. E aqui no if first law, na verdade acho que a pergunta é o contrário, né? É se ele tá elegível para uma reestruturação, ele vai pra jornada de reestruturação. Se não, ele vai pra jornada de first low.  
**André Paz:** Agora, pelo que eu entendi, a crítica é por que tem essa bifurcação. Então, me parece que o que tá faltando é a gente colocar a rota de negotiation hub para chegar até offers e de upsell,  
**Amanda Martins Castanheira:** Eh,  
**André Paz:** banner, etc. Para chegar até offers, porque é o que justifica, porque se for first loan é a rota que vai por axition e chega em offers. Se for negotiation hub, negotiation hub teoricamente vai fazer coisas diferentes que justifica ser um caminho diferente até que chegue em offers. Talvez o que esteja faltando seja construir essa rota para deixar claro o por que existe essa bifurcação aí.  
**Amanda Martins Castanheira:** É, acho que é bem esse nessa etapa aqui, né? Para depois chegar até e esse PQ aqui também faltou alguma alguma caixinha aqui e mostra que tem um uma processamento de elegibilidade também. São esses dois principais.  
   
 

### 00:54:35

   
**Vinicius Villar:** Mas, mas essa essa parte do upsel,  
**Eduardo Costa:** Ag  
**Vinicius Villar:** desculpa, Eduel, ela ela não entra meio que numa coisa meio um fluxo automatizado, apartado assim, não sei, tipo campanhas e tudo mais. Uma vez que você tem a PQ Rodor e você sabe ali mais ou menos alguns clientes que estão em devidas condições, isso vai trigar um fluxo a partir dali que ele não necessariamente precisaria passar por esse esse negócio de esse negotiation hub o long restructuring, né, como a gente tá falando. é um cara, uma vez que a gente tem a base, em cima dessa base, as campanhas vão ser montadas, vai para uma área de comunicação e dali esse cara vai voltar pra gente num app e tudo mais, mas ele não é exatamente no, se ele não é um first low, ele cai em um ou outro. Se ele não é um first low, ele vai cair no negotiation hub. E existe um fluxo que a gente tem por fora, que são os upscell, que vão rodar com em cima da base que a gente tem.  
**André Paz:** M.  
**Vinicius Villar:** Então eu acho que esse cara é que ele tá deslocado aí. Ele é um ponto de entrada assim como um backof, se recupera e tudo mais ali,  
**Amanda Martins Castanheira:** É, ele,  
   
 

### 00:55:41

   
**Vinicius Villar:** ó.  
**Amanda Martins Castanheira:** eu concordo, ele estaria nessa mesma jornada aqui,  
**André Paz:** Че?  
**Amanda Martins Castanheira:** ó. Não tem porque ele tá separado. É um um topup estaria no mesmo fluxo, passaria para um negciation hub, depois ofertas e tudo mais, certo?  
**Vinicius Villar:** M.  
**Amanda Martins Castanheira:** E aí daria para tirar essa caixinha. Coloca um só seguindo aqui. E esse pré-processamento que o Alê comentou também, como que a gente identifica esse contrato, o que que ele tem, qual variável que é possível, elegibilidade, essas informações.  
**Eduardo Costa:** Só ia perguntar antes da gente terminar se se a gente tá se tem algum canal, alguma coisa assim pra gente falando a também. Eh,  
**Amanda Martins Castanheira:** Temos  
**Eduardo Costa:** algumas coisas a gente pode ir tirando dúvida, mas para, por exemplo, se vocês gerarem uma primeira, uma nova versão do desenho, aí dá para compartilhar e a gente vai conversando por lá.  
**Amanda Martins Castanheira:** Sim, eu criei. Eu vou incluir mais gente que eu acho que tava. Eu vou incluir tudo que tá aqui.  
**Alexandre Santos:** Acabei,  
**Amanda Martins Castanheira:** A gente fala.  
**Alexandre Santos:** acabei de acabei de te incluir aqui deixa eu ver quem mais tá aqui que talvez não  
**Amanda Martins Castanheira:** Eu acho que eu não tô nesse.  
**Alexandre Santos:** esteja.  
**Amanda Martins Castanheira:** Então qual eu tinha feito um programa estruturações.  
**Alexandre Santos:** Eu tenho um aqui que é temp leadership reestruturação de empréstimos.  
**Amanda Martins Castanheira:** Era com a Cíntia.  
**Alexandre Santos:** Será que esse é o antigo? É, tem a C aqui.  
**Amanda Martins Castanheira:** Pode ser nesse também.  
**Alexandre Santos:** É, acho que tem nós. A gente aqui tem bastante tá faltando dessa discussão aqui. Acho que Aurélio, o Rodrigo e o Marcelo.  
**Amanda Martins Castanheira:** Tá assim. Tá bom. Beleza. Неда.  
   
 

### A transcrição foi encerrada após 00:58:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr