# ð Observações  

 6 de abr. de 2026

## Integração com Pricing

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Vinicius Villar](mailto:vinicius.villar@creditas.com.br) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Valeria De Fatima Machado](mailto:valeria.machado@creditas.com) [~~Amanda Martins Castanheira~~](mailto:amanda.castanheira@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Integração com Pricing](https://www.google.com/calendar/event?eid=NXU4MTBucnV1dGNhdmIzOGQyYTVzOWxiY3AgdmluaWNpdXMudmlsbGFyQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.w4le4oo3jirl) 

  

### Resumo

O desenvolvimento do Low Application Proposal focado em componentes de core foi alinhado via estrutura back-end e discutiu-se a estratégia de abstração para fluxos futuros.  
  
**Estrutura e Funcionalidades LAP**  
O Low Application Proposal (LAP) foi estruturado como um novo back-end para gerenciar políticas de proposta, orquestrando etapas como análise de crédito via decisioning e gerenciando eventos de proposal plan. Dois endpoints serão criados no LAP para buscar e efetivar planos de parcela baseados no price ID, alinhando-se com o step de proposal plan.  
  
**Extensibilidade e UX Web**  
O componente proposal foi desenvolvido com handlers baseados no produto, garantindo extensibilidade para outros produtos além do autoequity na V1. A experiência de oferta será mantida no modelo web monorepo devido à falta de capacity e expertise no ecossistema nativo mobile.  
  
**Integração e Produto Pricing**  
A integração com Pricing foi mantida utilizando o produto existente Auto Refin e o Simple Result, evitando o esforço de criar um novo tabelão de Credit Strategy. Foi decidido manter o uso do produto Auto Refin para Pricing por enquanto, replicando a experiência atual na tela de oferta.

### Detalhes

  - **Contexto e Objetivo da Reunião**: Vinicius Villar convocou a reunião para alinhar o desenvolvimento de componentes de \*core components\* e \*low application proposal\*, buscando oportunidades de colaboração para ajudar a equipe que já estava avançando. Eles mencionaram a intenção de dividir o trabalho para liberar a outra equipe para se concentrar em outras prioridades, especialmente em áreas como integração com \*Pricing\* ([00:00:00](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.p0qgvyu2ffsb)).
  - **\*\*Estrutura do \*Low Application Proposal\*\*\***: Renato Filippelli explicou que o \*Low Application Proposal\* é um novo \*backend\* criado para gerenciar políticas de proposta, incluindo a política AC (\*autoequity\*), orquestrada via \*orquestrador\* da LAP. Este \*backend\* processará etapas de proposta, realizando análise de crédito via \*decisioning\* e atualizando o status da LAP para aprovado ou rejeitado ([00:01:32](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.af1juwn4z9d4)).
  - **\*\*Funcionalidades do \*Low Application Proposal\*\*\***: O \*Low Application Proposal\* será responsável por ouvir eventos do tipo \*proposal plan\* para verificar a existência de um plano de parcelas para o cliente, funcionalidade já pensada e em desenvolvimento ([00:03:13](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.oifwk595bfua)). Além disso, dois \*endpoints\* serão criados para buscar planos de parcela e para efetivar a escolha do cliente, com base no \*price ID\* ([00:04:37](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.aqcuypzx79h)).
  - **\*\*Alinhamento do \*Workflow\* e Etapas (Steps)\*\***: O \*step\* de \*proposal plan\* é onde a política de solicitação máxima (\*max requestable\*) será executada, alinhando-se com o desenho do time de Vinicius Villar que prevê o orquestrador criando \*steps\* com status \*pending\* ([00:05:50](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.x40vk0avc1at)). As etapas iniciais de desenvolvimento estão focadas no \*credit analysis\* e \*proposal plan\*, que envolvem a análise de crédito via \*decisioning\* e o plano de parcelas via \*Pricing\* ([00:07:04](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.8un70mdsch76)).
  - **Estratégia de Abstração e Extensibilidade do Componente**: Marcelo Lucio Onofre Nogueira questionou sobre a estratégia para lidar com fluxos distintos (como \*first low\*, renegociação e reestruturação) dentro da aplicação \*proposal\* ([00:07:04](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.8un70mdsch76)). Renato Filippelli esclareceu que o desenvolvimento atual foi focado no caso de uso \*autoequity\* para entrega da V1, mas eles criaram \*handlers\* baseados no produto, tornando o componente extensível para outros produtos, embora a regra de negócio de cada produto seja separada ([00:10:52](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.32u5cz3l4yg4)).
  - **\*\*Experiência do Usuário e Desenvolvimento \*Web\* vs. Nativo\*\***: O desenvolvimento da experiência de oferta foi focado no modelo nativo \*web\* (\*monorepo\*) ([00:12:15](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.kh3j0n1u10wd)). Aurelio Saraiva afirmou que, por enquanto, a abordagem \*web\* será mantida devido à complexidade do ecossistema nativo e à falta de \*capacity\* e \*expertise\* em dispositivos móveis, mas o componente \*long proposal\* em si não deve mudar, pois a lógica deve ser independente de canal ([00:13:30](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.49jzvz8bl7vw)).
  - **\*\*Dúvidas sobre o Ponto de Início da Jornada \*Top\*\*\***: Marcelo Lucio Onofre Nogueira explicou que a jornada do time deles (\*Top\*) começa quando o cliente tem algo pré-aprovado ([00:14:49](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.3mmuxyw2yfw1)). Essa informação de pré-aprovação seria obtida pelo BFF do \*mobile\* via RDA ([00:16:14](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.gqesaf4f6oc0)). Vinicius Villar mencionou que, para o cenário \*Top\*, a etapa de \*Bassen Authorization\* (que precede a análise de crédito para \*AutoEquity\*) não estaria prevista, permitindo que a LAP \*Top\* entrasse direto no fluxo a partir da análise de crédito ([00:17:13](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.6yoyazmwp096)).
  - **\*\*Integração com \*Pricing\* e Uso do Produto Atual (\*Auto Refin\*)\*\***: A equipe de Vinicius Villar esperava conseguir dividir o trabalho, especialmente na integração com \*Pricing\*, mas essa parte principal já foi finalizada pelo outro time ([00:19:35](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.c4nwg3o3evz9)). Renan Santos confirmou que a integração com \*Pricing\* estava em andamento, utilizando o produto existente da esteira atual, o \*Simple Result\* ([00:21:49](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.8r8lojuszn8d)). A decisão é manter o uso do produto \*Auto Refin\* para \*Pricing\* por enquanto, pois o esforço para criar um novo produto exige a criação de um novo tabelão pelo time de \*Credit Strategy\* ([00:24:38](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.ecpau9qvw0xy)) ([00:29:11](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.img62rik6obp)).
  - **Próximos Passos e Evolução da Oferta**: A equipe de Renan Santos decidiu replicar a experiência da esteira atual na tela de oferta, usando o produto \*Auto Refin\* ([00:21:49](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.8r8lojuszn8d)) ([00:27:26](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.lth5tovvebl7)). Renan Santos sugeriu que o time de Vinicius Villar comece a mapear a evolução da oferta, o que dependerá de \*Design\* para incluir funcionalidade de limitação e variedade de propostas, pois a implementação inicial é restritiva ([00:29:11](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.img62rik6obp)).
  - **Responsabilidade pelo Componente e Colaboração Futura**: O time de Renato Filippelli entende que seria muito custoso repassar o desenvolvimento já feito ([00:20:38](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.5g28piwrkbeq)). Eles reconheceram que o desenvolvimento do \*Low Application Proposal\* se tornará um componente com uma equipe dedicada à sua evolução. Eles reforçaram o compromisso de oferecer suporte, se necessário, e Tatiana Nogueira lembrou que o componente, embora focado em \*autoequity\* inicialmente, deve servir para outras BUs ([00:30:16](https://docs.google.com/document/d/1IgdsYmyzl2_qz0a6IhFeiXmUMmhTaAPbm3gvytg4Mi8/edit?ouid=108913238464406425154#heading=h.aopcwdhhqzkk)).

### Próximas etapas sugeridas

  - \[Vinicius Villar\] Mapear Oferta: Mapear evolução da tela de oferta. Considerar experiência atual restritiva; incluir validação de design.
  - \[Marcelo Lucio Onofre Nogueira\] Garantir Uso: Assegurar componente Low Application Proposal sirva outras BUs.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=O26_LQGkN8StvB781zNKDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 6 de abr. de 2026

## Integração com Pricing - Transcrição

### 00:00:00

   
**Vinicius Villar:** Boa, pessoal. Então, eh, chamei esse esse papo aqui porque meio que tá todo mundo mexendo mais ou menos a mesma coisa e Felon já entrou um pouco na frente, né, o pessoal de core components, ah, já mapeando algumas tescas, já desenvolvendo elas também. E aí algumas do das das tes que a gente tinha refinado aqui do lado, quando a gente foi ver também meio que recém assim tinha sido subido lá no no serviço novo de propostas lá de no application proposal. Aí a gente trocou uma ideia e putz, acho que seria legal talvez dar um ter um um uma visão assim de como é que tá o desenvolvimento lá de vocês e ver se a gente consegue ajudar de alguma forma, né? Acho que vocês comentaram que vocês estão com uma entrega já prevista agora para sexta-feira e e eu não sei se a gente poderia de alguma forma ajudar, seja com essa parte talvez com pricing ali, integração com Pricing, eh se outra coisa ali que tem um pouco de correlação com as demandas nossas aqui também, se a gente poderia de alguma forma auxiliar e e dividir, né, que aí libera vocês para dar atenção em mais alguma outra coisa que esteja precisando aí e a gente conseguiria puxar do nosso lado aqui algumas coisas também para que que tem correlação, né, com a parte de top quanto a parte de first law.  
   
 

### 00:01:32

   
**Renato Filippelli:** Boa. Deixa eu só compartilhar aqui. Cara, eh, da onde surgiu isso, né? a gente começou a criar os componentes do Auto equity e o tema de estruturação e reestruturação já estava sendo tocado. Se eu não me engano, o Edu e o Aurélio estavam trocando ideia sobre isso. E aí o Edu já deu a sugestão da gente começar eh a parte de de oferta pensando já em separar, né, responsabilidades e já possibilitar ali entrar com estruturação,  
**Vinicius Villar:** Ah.  
**Renato Filippelli:** reestruturação. Na prática, a gente criou um backend chamado low application proposal. Ela vai ser responsável por rodar política de proposta,  
**Vinicius Villar:** Угуm.  
**Renato Filippelli:** política AC, né, que o pessoal chama de autoepact. E com esse aí tudo orquestrado via orquestrador da Lap, tá? Então,  
**Vinicius Villar:** Угу.  
**Renato Filippelli:** e é um evento de step created com esse, com esse step name status pending. Esse back end ele vai processar mandando pra decisioning a através da policy, né, o análise de crédito, fazendo a escuta do evento de de decisão,  
**Marcelo Lucio Onofre Nogueira:** Так.  
**Renato Filippelli:** atualizando a LAP com status que de fato fora, né, ou aprovado, rejeitado e se aí a low application propôs eu criou o novo  
   
 

### 00:03:13

   
**Vinicius Villar:** Aí cria um novo step, né?  
**Renato Filippelli:** step e ela também vai ficar responsável em ouvir eventos do tipo proposal plan. que a ideia aqui é a gente verificar se existe algum plano de parcelas para esse cliente.  
**Vinicius Villar:** Mhm.  
**Renato Filippelli:** Isso foi pensado e já criado aqui no Lob application proposal. A gente tá terminando o desenvolvimento dele, na verdade.  
**Marcelo Lucio Onofre Nogueira:** M.  
**Renato Filippelli:** Eh, acho que esse final de semana a gente adiantou bastante coisa também para falar a verdade. E na fase um, o que que a gente tem além disso? A tela de oferta se eu não tô com link aqui. Deixa eu ver se eu pego. Você tem a tela de oferta fácil aí?  
**Tatiana Nogueira:** Tenho. Pera aí, deixa eu abrir aqui que eu tava tentando abrir minha outra tela. Deu problema, mas eu compartilho aqui.  
**Renato Filippelli:** quiser me mandar, posso compartilhar aqui sem sem  
**Tatiana Nogueira:** Ai, rapidinho aqui.  
**Renato Filippelli:** críe  
**Tatiana Nogueira:** Tá no slide, então tá meio pequeno, mas dá para ver. Nossa, meu computador tá travando. Essa primeira aqui, né?  
**Renato Filippelli:** esse componente também faz parte desse desse modelo que a gente tá pensando em em componentizar, né, a parte de estruturação e reestruturação.  
   
 

### 00:04:37

   
**Renato Filippelli:** A gente já criou também. E e qual que é a ideia? dentro do CJ Web tem um edit específico para para ofertas por produto. Então, quem for habilitando produtos iria utilizar o mono que o pessoal tá criando. E além disso, para trazer a simulação, os planos de parcela aí para efetivar, né, a a escolha do cliente, a gente vai criar dois end points no low application proposal para um buscar os planos de parcela para disponibilizar no do BFF no front e outro para com base na LAP e price ID efetivar na low application qual que foi a escolha do cliente.  
**Vinicius Villar:** Uhum.  
**Renato Filippelli:** A princípio isso já tá pronto, tá?  
**Vinicius Villar:** Ah, boa. A a consulta também tudo já lá do envolvendo pricing vocês já fizeram.  
**Renato Filippelli:** Sim,  
**Vinicius Villar:** Hum.  
**Renato Filippelli:** e isso foi muito pensado em auto equity, muito pensado na política, é bem direcionado, né? A gente não, a única forma, a gente só criou as aplicações para serem utilizadas por outros produtos, outras esteiras, mas o nosso desenvolvimento foi muito focado em first low autoacte act  
**Vinicius Villar:** Uhum. Mas é porque o usu vocês chamam um dos que a gente chamaria também,  
**Renato Filippelli:** perfil.  
   
 

### 00:05:50

   
**Vinicius Villar:** que é o max requestable lá.  
**Renato Filippelli:** Boa. E esse a gente tá consultando tanto, é, na verdade o step proposal plan, ele que vai executar essa política, sabe? Eh,  
**Vinicius Villar:** É, o o nosso também é o mesmo  
**Renato Filippelli:** desculpa essa parte.  
**Vinicius Villar:** step.  
**Renato Filippelli:** E vocês já tavam pensando em ser com base no  
**Vinicius Villar:** Isso. O desenho tá todo assim,  
**Renato Filippelli:** orquestrador?  
**Vinicius Villar:** né? Eh, os serviços aqui na base, chamando long colocando os steps ali de approved e rejected e o  
**Renato Filippelli:** Uhum.  
**Vinicius Villar:** orquestrador criando os próximos steps com pending. Então, no caso da proposta, a gente tá falando exclusivamente ali de análise de crédito e da criação do plano de parcela. Eh, mas aí mais para frente, sei lá,  
**Renato Filippelli:** Perfect.  
**Vinicius Villar:** documentoscopia, né, se precisar, eh, a parte de geração de documento, de assinatura, atualização dos dados cadastrais do cliente. Isso tudo também ficaria ali como steps sendo criados na low application e os outros  
**Renato Filippelli:** É, mas  
**Vinicius Villar:** serviços, né, um person da vida, alguma coisa, sei lá qual, eles iriam entrando eh no cenário e e e seguindo seus steps ali para aprovar ou rejeitar, né?  
   
 

### 00:07:04

   
**Vinicius Villar:** Mas a gente tava olhando exclusivamente nesse primeiro momento pro proposal, que aí ficaria com a parte da análise de crédito decision ali e a proposta ali o plano de parcelas a partir de price.  
**Renato Filippelli:** Boa.  
**Vinicius Villar:** E aí a gente até tem, acho que se subir um pouquinho, tem uma parte que eu não sei se tá bem aí, mas é um o os dois,  
**Renato Filippelli:** Isso.  
**Vinicius Villar:** né? Tanto o credit, análise o proposal plan, eles são tanto para para esteira de first low, mas eles também tão na esteira de renegociação e estruturação, eh, estruturação, reestruturação, né?  
**Marcelo Lucio Onofre Nogueira:** vocês pensarem alguma estrutura para para fluxos distintos assim dentro do dentro do desenvolvimento de propos eh o que eu falo falo em relação a ter várias estratégias, né? Por exemplo,  
**Vinicius Villar:** Угуm.  
**Marcelo Lucio Onofre Nogueira:** no first low vocês vão chamar a política de AC, eh, para provavelmente para estruturação, estruturação deve chamar outra política. Eh, para first low vocês vão chamar, sei lá, dois, três points de price, max, depois drive, enfim.  
**Renato Filippelli:** M.  
**Marcelo Lucio Onofre Nogueira:** Eh, pode ser que para reestruturação e reestruturação só chame um ou chame mais de um, mas são fluxos que são distintos dentro da própria aplicação de propósito.  
   
 

### 00:08:30

   
**Vinicius Villar:** M.  
**Marcelo Lucio Onofre Nogueira:** Vocês pensarem alguma abstração para isso ou a ideia é que a gente use esses mesmos steps e e tente fazer abstração,  
**Renato Filippelli:** Eu  
**Marcelo Lucio Onofre Nogueira:** sei lá, de outra forma.  
**Renato Filippelli:** só fiquei na dúvida quando você falou vocês a  
**Marcelo Lucio Onofre Nogueira:** É como vocês desenvolveram? Você já você disse que desenvolveu, né?  
**Renato Filippelli:** parte do autoecot. Sim,  
**Marcelo Lucio Onofre Nogueira:** Então ficou exclusivamente para auto é isso.  
**Renato Filippelli:** perfeito. Perfil ouro é bem é bem a gente a gente criou somente com esse us,  
**Vinicius Villar:** É no  
**Renato Filippelli:** mas a ideia é evoluir ele de acordo com a gente for habilitando os outros os outros perfis, né?  
**Marcelo Lucio Onofre Nogueira:** Então,  
**Vinicius Villar:** se a gente tiver as coisas melhor mapeadas,  
**Marcelo Lucio Onofre Nogueira:** mas é algo  
**Vinicius Villar:** a gente poderia quebrar ali em estratégias específicas, né?  
**Renato Filippelli:** É,  
**Vinicius Villar:** Teria que evoluir um pouco o conceito ali.  
**Renato Filippelli:** a gente é, a gente não desenhou isso, tá gente? A gente focou muito na entrega da V1 pra valiação da arquitetura, mas a gente já tem mapeado. Aí, Tati, me corrige se eu tiver falando besteira,  
   
 

### 00:09:37

   
**Vinicius Villar:** M.  
**Renato Filippelli:** mas nesse quarto era de de ter mais, eu não lembro quais são os próximos entregáveis a Linkson, não de componente, mas eh tipo de proposta  
**Tatiana Nogueira:** Ah, tá bom. Ou superfície você disse. É, então vai ser baseado nos componentes.  
**Renato Filippelli:** Ah.  
**Tatiana Nogueira:** Então, tipo, vai ser quem tem vai quem precisa de vistoria, quem precisa de comprovação de renda e residência. E aí também entra top. Так.  
**Renato Filippelli:** Bom, então a gente iria  
**Tatiana Nogueira:** Top, acho que é com o time de reestruturação, né?  
**Vinicius Villar:** É com a gente aqui.  
**Marcelo Lucio Onofre Nogueira:** o que o meu ponto é mais em cima do de como é que a gente poderia desenvolver em paralelo, que eu acho que a gente não sei se a gente vai conseguir reaproveitar o que foi implementado, entendeu? Eh, se se conseguir, ótimo, se não conseguir, a gente precisa desenvolver. E aí a minha a minha pergunta em cima de estrutura, de estratégias, é se a gente pensou em algo que fosse estendido, né? Amanhã vai tem home aqui ou amanhã vai ter benefícios nessa mesma linha de de raciocínio e arquitetura, né? Eh, como é que seria essa essa criação?  
   
 

### 00:10:52

   
**Marcelo Lucio Onofre Nogueira:** É um Casios novo, é uma estratégia ou não? É, tá, tá de fato hoje bem voltado para Auto First Low e depois a gente, quem for desenvolvendo vai fazendo outros tipos de abstração.  
**Renato Filippelli:** a gente desenvolveu em, a gente criou handlers, né, com base no produto, então daria para estender para outros produtos, sim. Então aí a regra de negócio específica de cada produto seria diferente num numer case apart, mas ele tá extensível nesse ponto. Por exemplo, autoecity vai sempre cair para um para um use case de autoecity na parte de pricing e análise de crédito. Mas se tudo com base no step created da Lap, né, o produto type ali. tiver um outro, nada impede da gente criar uma um render específico para esse processo, entendeu?  
**Marcelo Lucio Onofre Nogueira:** Entendi.  
**Renato Filippelli:** O que eu tenho dúvidas e não tenho a visão do todo, é como seria a mesma coisa deveria acontecer nos end points. Então, dependendo do produto, ele teria uma estratégia diferente de disponibilizar parcelas ou seguro, enfim, aí é de produto a produto. A parte do dos steps ali é um pouco mais tranquilo, mas entendo que daria para evoluir a parte dos end points também.  
   
 

### 00:12:15

   
**Renato Filippelli:** Mas assim, a gente foi muito focado em, a gente não não fez muita avaliação dos outros cenários, tá gente? Mas eu entendo que é escalável e sem sem precisar eh redesvolver. Acho que por produto a produto a gente consegue colocando as caixinhas ali. M.  
**Marcelo Lucio Onofre Nogueira:** Entendi. E o desenvolvimento de vocês foi mais em cima do do BFF e do low application proposal ou ou você desenvolverá um para app também?  
**Renato Filippelli:** Não, a gente só viu a experiência web. Na verdade tem o front,  
**Marcelo Lucio Onofre Nogueira:** Só,  
**Renato Filippelli:** tem o BFF.  
**Marcelo Lucio Onofre Nogueira:** né?  
**Renato Filippelli:** Eu só não sei dizer exatamente se ele tá em monorp ou se já tá no em widget na estrutura que a gente tá prevendo, mas a gente tá criando para essa jornada eh pro AutoT o modelo nativo web, no caso.  
**Aurelio Saraiva:** Isso. A web é tá no mundo rapp, né?  
**Renato Filippelli:** Так.  
**Aurelio Saraiva:** É o componente reaproveitado, tá? E assim é a mesma estrutura que vai ser usado por eh por reestruturação, tá?  
**Marcelo Lucio Onofre Nogueira:** Tinha tinha algumas premissas, Aurélio, não é premissas, né, mas tinha algumas orientações.  
   
 

### 00:13:30

   
**Marcelo Lucio Onofre Nogueira:** Acho que a Valéria ouvir e pode pode tirar depois essas dúvidas com o time de eh,  
**Aurelio Saraiva:** เ  
**Marcelo Lucio Onofre Nogueira:** quanto ao a orientação para desenvolver nativo paraa app e não ficar desenvolvendo eh o web, né? Eh, isso isso cai por terra. O web o nativo vai ser só para o dashboard ali de aparecer os apresentar os cards e e depois ele cai na experiência web mesmo. Isso.  
**Aurelio Saraiva:** Cara, eu não diria que cai por terra, tá? Eu acho que vai de caso a caso, né? E tem que ver onde que realmente faz sentido e e o que que a gente é de capacity, né? Eh, hoje a o ecossistema de nativo é eh é complexo, a gente não tem pessoas com conhecimento, tá? Eh, e, né, e acaba envolvendo uma centralização no time de mó fato de não ter pessoas com esse eh com essa expertise, né? Eh, então assim, por enquanto a gente vai pela vai pela web, né? Se isso eh surgir a necessidade, né, converter para coisar aí sim ter que ser criado, né, a experiência mob, tá? Mas a o componente em si ali, o long proposal, né, ele não deveria mudar, tá?  
   
 

### 00:14:49

   
**Aurelio Saraiva:** Ele é a lógica independente de canal, né, porque a gente tá falando que mudaria só a parte de interface mesmo, né?  
**Renato Filippelli:** Eu não sei qual que é a complexidade do dos próximos que vocês na verdade que vocês vão atacar, né? Como a gente vai pelo first low no caso de AutoCs entender se tem algum mais first low que ficaria de fora que precisaria vocês tocarem da parte de estruturação, reestruturação ou com base no de fato no roadmap que a gente tá prevendo teu top para autoec evoluir essa parte, sabe? já direto nesse componente.  
**Marcelo Lucio Onofre Nogueira:** É, é um ponto, acho que a gente precisa analisar, tá? Então, porque nossa jornada só começa quando o cliente tem algo pré-aprovado, né? Tem algum valor pré-aprovado. É bem no no cenário hoje top, né? Então, vai aparecer um um card no app e o cliente vai clicar e aí beleza, vai entrar na nossa jornada. Eu acho que a gente vai ter que construir telas, né, para para nossa jornada do web ali no no BFF que vai ser propôo aí, né, o Eu esqueci o nome do e usando o L application propôs para fazer toda essa orquestração e o temporal, né?  
   
 

### 00:16:14

   
**Marcelo Lucio Onofre Nogueira:** Mas aí a gente tem que analisar se a gente consegue reusar ou estender o que vocês já implementaram para também não tá  
**Renato Filippelli:** Mhm.  
**Marcelo Lucio Onofre Nogueira:** fazendo o macarrão aí dentro de proposo. Nós já começar ele virar um macarrão aí dentro,  
**Renato Filippelli:** É,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Renato Filippelli:** falou uma parte pré-aprovado. Para ter pré-aprovado, quem que vai ter essa informação, né? deveria ser o proposo ou ele vai ser acionado por algum  
**Marcelo Lucio Onofre Nogueira:** Então, a a ideia é que o BFF do mobile  
**Renato Filippelli:** lugar?  
**Marcelo Lucio Onofre Nogueira:** que tem a experiência de tem a expertise de abrir ou não os cards, né, para apresentar os cards ou não no app, naquele dashboard, eh ele iria no RDA e o RDA vai ter essa informação de pré-aprovação, não, para para um CP, um CPF, né?  
**Renato Filippelli:** Mhm.  
**Marcelo Lucio Onofre Nogueira:** E aí vai apresentar o carne. Então a o BFF do do M que teria essa responsabilidade para apresentar o carne. Aí a partir do momento que ele clicou o cliente, ele entra na experiência do top.  
   
 

### 00:17:13

   
**Renato Filippelli:** Mas aí tem que passar por dependendo da do produto, alguma coisa ainda fora do low application proposal, né? Como por exemplo aqui no AutoC, a gente precisa ter o a autorização do Bassen antes, que isso acontece numa etapa antes de chegar no proposo. Então o orquestrador ele tem algumas steps antes de de fato rodar análise de crédito, sabe?  
**Vinicius Villar:** É,  
**Marcelo Lucio Onofre Nogueira:** Ah, eu acho que a gente pode falar.  
**Vinicius Villar:** esse esse esse ponto Amando ficou de validar se o se as mesmas políticas, as mesmas dependências ali funcionavam tanto pro top quanto pro first low, né? Mas a princípio eu tinha entendido que o que a autorização do Bassem não tava previsto pro nosso cenário. Então a gente poderia começar já direto uma vez que o cliente eh selecionou ali, a gente criou a lap de top, esse cara já entraria no fluxo a partir da análise de crédito já. A ideia é que a préequ, pelo menos internamente ali, eh a gente consiga já cortar ali e o gargalo, né? dá uma reduzida no funil ali já na ponta e e só num segundo momento a gente entrar com a análise de crédito mesmo. Esse Bassen Autorization vocês implementaram também ou não?  
**Renato Filippelli:** já existe ner atual, a gente só plugou do no backend da BU.  
   
 

### 00:18:44

   
**Renato Filippelli:** Então a gente faz a chamada a esse a essa política.  
**Vinicius Villar:** Mas ele não teria um step lá na l Ah,  
**Renato Filippelli:** Tem tem é o orquestr tudo vi orquestrador,  
**Vinicius Villar:** tem boa.  
**Marcelo Lucio Onofre Nogueira:** Então é,  
**Vinicius Villar:** Aham.  
**Marcelo Lucio Onofre Nogueira:** eu acho que a gente vai ter que criar o nosso nosso flow também aí,  
**Renato Filippelli:** não?  
**Marcelo Lucio Onofre Nogueira:** né, dentro do tempo. Aí acho que a gente vai pode ser que steps que vocês mapearam aí,  
**Vinicius Villar:** Sim.  
**Marcelo Lucio Onofre Nogueira:** pode ser que na na nossa jornada não  
**Renato Filippelli:** É.  
**Marcelo Lucio Onofre Nogueira:** precise.  
**Renato Filippelli:** E é que assim, acho, eu vejo a jornada de vocês um pouco mais complexa, porque é cross produto, né? Eu não sei se vai ter uma específica por produto,  
**Marcelo Lucio Onofre Nogueira:** É, não tem  
**Renato Filippelli:** acho que é mais genérico de estruturação, né?  
**Marcelo Lucio Onofre Nogueira:** isso. A ideia é essa, mas a gente vai começar com um produto específico para depois a gente ir atacando os  
**Renato Filippelli:** É, acho que é a mesma ideia que a gente tá  
**Marcelo Lucio Onofre Nogueira:** outros.  
**Renato Filippelli:** fazendo.  
   
 

### 00:19:35

   
**Renato Filippelli:** Não sei se esse papo deu, saiu com boas respostas ou não para vocês.  
**Vinicius Villar:** É, não, a gente, eu acho que a expectativa inicial é que vocês trabalharam aí o, né, acho que final de semana, feriado, mas a expectativa era da gente conseguir dividir alguma bola ali, talvez um caso de uso específico, uma chamada ali que a gente pudesse eh dividir entre os times e liberar vocês para atacar outra frente, às vezes tivesse mais apertado aí. Mas aí como essa principal parte aí que é integração aí com com pricing já foi feito, não sei se vocês conseguem visualizar alguma coisa que talvez a gente poderia ajudar de alguma  
**Marcelo Lucio Onofre Nogueira:** Não,  
**Vinicius Villar:** forma. Acho que parece que não.  
**Marcelo Lucio Onofre Nogueira:** não,  
**Vinicius Villar:** Do do que a gente tinha de relação é  
**Marcelo Lucio Onofre Nogueira:** a gente é, eu acho que a gente vai precisar implementar,  
**Vinicius Villar:** isso.  
**Marcelo Lucio Onofre Nogueira:** como o Renato falou,  
**Renato Filippelli:** Eu  
**Marcelo Lucio Onofre Nogueira:** algum handle, mas vai, vai usar a estrutura dele lá de que já foi implementado,  
**Vinicius Villar:** Uhum.  
**Marcelo Lucio Onofre Nogueira:** acho que com Microsoft to kit, né, para chamar pricing e beleza, só reuso mesmo.  
**Vinicius Villar:** É isso aí. É, o papo papo foi marcado na quinta, né?  
   
 

### 00:20:38

   
**Vinicius Villar:** Então, teve uma evolução aí do nos últimos dias aí  
**Renato Filippelli:** trouxe aqui, Renan, que a gente já tá no finalmente tanto do desses steps aqui, né, na verdade do credit análisis e proposal plan dentro do low application proposal. Eu entendo que eh seria mais custoso a gente repassar esse desenvolvimento, né? Não sei qual sua  
**Renan Santos:** É, eu eu até tentei usar resumindo Geminai, pessoal. Foi mal chegar tarde aí,  
**Renato Filippelli:** visão.  
**Renan Santos:** mas ficou bem ruim o resumo do Gemini aqui, porque ele pega em inglês, esse aqui do M. Eh, o que eu lembro que tinha, tá, era a discussão lá na trad que a gente tava tendo sobre todo lado de price ter um novo produto. Eu não sei se vocês falaram sobre isso, mas era um ponto ali. Eh, e do nosso lado aqui, a gente até tem coisas, cara. A gente tem a análise de crédito que tá dentro do proposal hoje, que acho que não foi 100% finalizado ainda. Aí não sei o quanto que vocês têm contexto lá, mas eh basicamente uma política passar alguns inputs, buscar esses inputs. Daí eu não sei, Renato, se a gente já finalizou, falta alguma coisa, porque tinha pelo que a gente conversou de cedo tinha uma Tesc ali, né?  
   
 

### 00:21:49

   
**Renan Santos:** Ah, e na verdade é isso, né? Porque a o que que tem do contexto de offer de proposal ali é credit análise e proposal plano. Proposal pleno é basicamente a gente pegar essa primeira oferta, tá? Aí a segunda etapa que tem dependências de pricing que passam pelo propos é o que a gente tá desenvolvendo agora. Aí não sei se tem muito espaço ali para vocês entrarem junto porque já tá em andamento, tá? Mas é relacionado à tela de oferta. Então na tela de oferta o cliente pode simular. A gente tá fazendo essa integração com pricing agora, só que a gente tá fazendo nos moldes da esteira atual, usando o mesmo produto da da esteira atual lá do a gente já descobriu que não é o não é o adjusted, tá? É o simple result que a gente usa na estatu atual. A gente vaientar o simple result, tá? Mas é o que a  
**Marcelo Lucio Onofre Nogueira:** Mas o o simple não vai usar validador,  
**Renan Santos:** gente  
**Marcelo Lucio Onofre Nogueira:** não vai validar nada de de limitadores,  
**Renan Santos:** sim,  
**Marcelo Lucio Onofre Nogueira:** tá?  
**Renan Santos:** por hora é o que a estratual tem, tá?  
**Marcelo Lucio Onofre Nogueira:** Não, beleza.  
   
 

### 00:22:45

   
**Marcelo Lucio Onofre Nogueira:** Porque se vocês estourarem LTV comprometimento de renda, tudo isso aí vai passar, vai ter uma simulação de pring. OK.  
**Renan Santos:** Isso é que a gente tá replicando o que tem na atual, tá? Por conta da experiência e outros detalhes ali. Aí fica essa revisão até tática para para talvez a gente já prever com o design aí e crédito, tá? essa implementação, porque a tela de oferta provavelmente já teria que mudar, teria que ver a viabilidade de ter aquele layout que a gente tem com os produtos novos ali, enfim, para ter a questão da limitação dos limitadores lá funcionais, acho que entra na sequência, mas a princípio primeira entrega é as da atual, tá? Por isso que a gente tá usando simple e poderia já poderia já  
**Tatiana Nogueira:** com a gente, Renal ficaria com Price a gente é que a gente precisa  
**Renan Santos:** entrar ali com o time do Vilar, tá?  
**Tatiana Nogueira:** alinhar.  
**Renan Santos:** Porque é escopo de oferta.  
**Tatiana Nogueira:** Não sei o que faz mais sentido, né? Se não tiver braço, beleza, a gente se ajuda e tal, né? Mas dependendo de desculpa,  
**Renan Santos:** Isso concordo.  
**Tatiana Nogueira:** acho que lá faria mais sentido.  
   
 

### 00:23:41

   
**Renan Santos:** Acho que é mais prevê que precisa ser feito e e depende muito dessa visão de de crédito ali também, tá? De aplicação de limitadores, tudo mais. Mas é isso, tá? Eh, acho que o que tá pegando mais é essa integração com Price lá, que a gente estava na dúvida, que é a questão de criar um novo produto auto lá do lado de pricing ou usar o mesmo produto que a gente usa hoje, que é autofim. E na prática a dúvida era esforço, né? Quanto, quanto, qual o esforço pra gente criar um novo produto? O Marcelo falou que é simples, mas eh simples não, né? Não é tão tão tão demorado, tão complexo, mas que depende de alguma configuração lá, né, do time de de decision ali. Não se não sei exatamente qual que é o time lá.  
**Marcelo Lucio Onofre Nogueira:** S, eu tô lá no time também.  
**Renan Santos:** Então é comercial também. Eu até marquei o Danilo lá porque é o único com o nome do time que você falou que eu vi que tava no canal já.  
**Marcelo Lucio Onofre Nogueira:** Eh,  
**Renan Santos:** Falei: "Ah, só joguei. Eu nem sei se ele tá no projeto, não  
**Marcelo Lucio Onofre Nogueira:** não, porque tem um time de credit strategy que ele precisa ser,  
   
 

### 00:24:38

   
**Renan Santos:** tá.  
**Marcelo Lucio Onofre Nogueira:** se a gente criar um novo produto, ele precisa criar um novo tabelão, porque Price não tem, Price não tem um domínio de preço, né? Quem define as taxas é o time de Credit Strategy. Para assim, só usa o tabelão ali para pegar uma taxa e sair calculando as outras coisas. Então o problema é é se a gente criar um novo produto, esse novo produto ter ter que criar um tabelão novo e eles tirou tabelão também.  
**Renan Santos:** Boa. E se a gente se a gente mantiver  
**Marcelo Lucio Onofre Nogueira:** A imagem com ele. Ô tá no mudo aí. Mend Não, aqui.  
**Renan Santos:** Foi mal. Se a gente mantiver o mesmo produto lá, que é o auto refim, vai ser o mesmo da esteira atual pro novo, você enxerga algum problema possível, algum algum evento, sei lá, que a gente emite, a esteira atual tá ouvindo e não é da nova ou sei lá, se tiver alguma integração com a LAP no caminho, a LAP tá com um produto novo e não tá com o produto que Price tá usando.  
**Marcelo Lucio Onofre Nogueira:** Eu  
**Renan Santos:** Tipo, vocês acham que pode ter alguma interferência se a gente usar o atual?  
   
 

### 00:25:43

   
**Marcelo Lucio Onofre Nogueira:** creio que não. Eu vi lá tradu porque o esse aí esse nome auto refinim é usado só dentro de pronção interna de pron.  
**Renan Santos:** Entendi.  
**Marcelo Lucio Onofre Nogueira:** Eh, configuração do produto de alto refim. Agora se acha é Marcelo, bom os a forma de cálculo vai ser totalmente diferente para esse novo produto. O IOF vai ser calculado dessa maneira, a carência vai ser de outra, a taxa de juros vai ser de outra. Aí beleza, seria mais interessante a gente criar um novo produto e fazer configurações específicas em price, tá? Se não tem é a mesma configuração de cálculo pro pro para esse novo produto, eu sugiro usar o autorfin mesmo, sabe? É só de fato o o algo usado dentro de price, vocês vão ter o price ali, vocês vão ter a lap também como rastreabilidade e é o que a gente tá usando também, né? Então não teria impacto,  
**Renan Santos:** Boa.  
**Marcelo Lucio Onofre Nogueira:** sabe?  
**Renan Santos:** Aurélio e Tati, do ponto de vista de negócio, vocês acham que tem precificação diferente para no Esteira? Não deveria ter, né? Agora,  
   
 

### 00:26:45

   
**Aurelio Saraiva:** a precificação,  
**Renan Santos:** pelo menos,  
**Aurelio Saraiva:** cara, não não deveria eh a não a princípio  
**Renan Santos:** começando para agora. Tá  
**Tatiana Nogueira:** para um, vai ter para outro,  
**Aurelio Saraiva:** agora não sabe, mas assim,  
**Tatiana Nogueira:** né?  
**Aurelio Saraiva:** mas poderia poderia poderia existir porque a gente poderia tá querendo otimizar alguma coisa em termos de cálculo que a gente não conseguiria fazer  
**Renan Santos:** v  
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** na história antiga por causa de alguma dependência,  
**Tatiana Nogueira:** você me lembro do negócio.  
**Aurelio Saraiva:** coisas assim, sabe? Mas assim,  
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** no momento eu acho que não tem nada.  
**Tatiana Nogueira:** acho que é a única coisa que tem, mas daí eu acho que não altera em cálculo é data de vencimento.  
**Marcelo Lucio Onofre Nogueira:** Так.  
**Tatiana Nogueira:** Eu lembro de algum fórum, já discuti isso de eh carência,  
**Renan Santos:** carência lá, né?  
**Tatiana Nogueira:** duas coisas. Não era nem carência que eu tava falando.  
**Renan Santos:** É que data,  
**Tatiana Nogueira:** Tem esse da carência e é a mesma coisa.  
**Renan Santos:** data de vencimento da primeira parcela não é coisa é o  
**Tatiana Nogueira:** Tá bom.  
   
 

### 00:27:26

   
**Tatiana Nogueira:** É, não é não, mentira. Não é só da primeira parcela. É tipo, ó,  
**Renan Santos:** car  
**Tatiana Nogueira:** o cliente quer mudar a data do vencimento do boleto, entendeu? da parcela, porque a gente só tem algumas datas fixas, se eu não me engano, né?  
**Renan Santos:** é considerando que a gente tá começando com a tela is da esteira atual, com o mesmo produto e tudo mais, não vai nem ter muito espaço para mudar muita coisa. Agora tá de regra,  
**Tatiana Nogueira:** Isso. E se mudar em um, vai mudar no outro,  
**Renan Santos:** né?  
**Tatiana Nogueira:** sim, né? Se tiver alguma coisa extra, acho que seria isso de carência, de data de vencimento, mas acho que a gente poderia fazer no segundo momento, não teria problema. Amen.  
**Marcelo Lucio Onofre Nogueira:** pelo menos que vocês falaram aí,  
**Renan Santos:** Boa.  
**Marcelo Lucio Onofre Nogueira:** a esteira atual vai ser ois, né? Só vai mudar de fato aqui por baixo aqui a arquitetura como vai ser usada.  
**Renan Santos:** Para pra oferta,  
**Tatiana Nogueira:** É.  
**Renan Santos:** assim, só para oferta que é isso,  
**Tatiana Nogueira:** Sim,  
**Renan Santos:** tá? Oferta a gente decidiu seguir com a mesma tela que tem lá,  
   
 

### 00:28:15

   
**Tatiana Nogueira:** eu quero,  
**Renan Santos:** mesma experiência e tudo  
**Tatiana Nogueira:** é, eu ainda tô estruturando os ganhos de negócio e tal.  
**Renan Santos:** mais.  
**Tatiana Nogueira:** Uma coisa que eu eu vou focar mais em nessa questão de evitar refluxo e  
**Aurelio Saraiva:** Что?  
**Tatiana Nogueira:** poder tratar o refluxo via autoserviço, né? Então, na tela de ofertas, eh, que eu me lembro, não tem nenhum, acho que tem um refluxo só, não sei, mas aí vai ser alguma coisa de usabilidade ali que a gente vai mexer futuramente. Daí eu acho que a gente pode pensar em evoluções de, tipo, o cliente poder simular não só não só pelo o formatinho que a gente tem, mas pelo que for mais conveniente por para ele, o valor da parcela, eh, prazo, eh, o que, né, fizer mais sentido para ele. Mas aí pode ser depois também isso, porque senão a gente nem vai conseguir mensurar, tipo, se deu certo, se tá melhor, se tá pior, né? Então acho que é melhor ir fazendo com calma.  
**Marcelo Lucio Onofre Nogueira:** Bom,  
**Renan Santos:** Boa. Então, acho que fica, ficamos assim. Então, segue com auto refim agora para Pricing. Eh, mas já deixa mapeado.  
   
 

### 00:29:11

   
**Renan Santos:** E aí, Vinícius, acho que fica, acho que já é legal mapear ali com o time de vocês lá essa evolução da oferta, tá? Considerando que a gente vai ter uma oferta bem restritiva, vamos dizer assim, né? que é muito relacionado a inter atual,  
**Vinicius Villar:** Угуm.  
**Renan Santos:** que a gente não tem muito uso de limitadores, data de variedade de primeira proposta e tal, e aí entra uma evolução. Só essa evolução depende de design, tá? Também então para ver o que que é viável ter em tela, né? Porque hoje a pessoa pode escolher entre várias ofertas ali. A gente não coloca as oito disponíveis, mas coloca quatro, até quatro. E dependendo do end point lá de price que a gente usa, não é tão simples de fazer essa experiência tendo quatro opções em campo.  
**Vinicius Villar:** Tá, pode crer. Beleza, acho que é isso, galera. Valeu pelo pelo tempo. E aí, qualquer coisa, a gente vai vai trocando figurinha lá no no canal lá e alinhando,  
**Renato Filippelli:** É,  
**Vinicius Villar:** beleza?  
**Renato Filippelli:** o que eu entendo no resumo assim, esse Es esse BO vai para vocês, né? É isso, né?  
   
 

### 00:30:16

   
**Renato Filippelli:** Vocês que vão  
**Marcelo Lucio Onofre Nogueira:** Não, Bo, né? A gente é, a gente tava tentando ajudar vocês,  
**Renato Filippelli:** cuidar,  
**Marcelo Lucio Onofre Nogueira:** mas agora a gente vai desenvolver do nosso lado mesmo, vai esquecer vocês aí.  
**Vinicius Villar:** Sì.  
**Renato Filippelli:** não é? Assim, na verdade, isso virou um componente com que aí tem uma equipe dedicada para evoluir,  
**Marcelo Lucio Onofre Nogueira:** Ah.  
**Renato Filippelli:** né? Acho que é a mesma coisa que tá acontecendo com os outros com as outras partes.  
**Tatiana Nogueira:** É isso aí. É, é isso  
**Renato Filippelli:** A gente só acelerou para de fato entregar,  
**Tatiana Nogueira:** aí.  
**Renato Filippelli:** né? né? Tem uma em algum ali pra gente conseguir lançar, mas acho que é isso.  
**Tatiana Nogueira:** É, mas o que a gente puder apoiar, a gente se se organiza aqui, tá, pessoal? Yeah.  
**Aurelio Saraiva:** Parabéns, Marcelinho.  
**Tatiana Nogueira:** Eu tem outro,  
**Aurelio Saraiva:** Você ganhou um componente,  
**Vinicius Villar:** Да.  
**Aurelio Saraiva:** tá?  
**Tatiana Nogueira:** né?  
**Renan Santos:** É,  
**Aurelio Saraiva:** Vamos  
**Renan Santos:** esse esse também vai cair para vocês depois, tá?  
**Aurelio Saraiva:** lá.  
**Renan Santos:** Uma telinha de resumo de oferta.  
**Marcelo Lucio Onofre Nogueira:** Ah, beleza. Vamos, tem emprego, né? Tá, tá bom.  
   
 

### A transcrição foi encerrada após 00:31:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr