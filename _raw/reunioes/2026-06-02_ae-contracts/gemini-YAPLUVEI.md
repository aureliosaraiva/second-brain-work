# ð Observações  

 jun. 2, 2026

## AE \<\> Contracts 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [~~Natan Rodrigues De Oliveira~~](mailto:natan.oliveira@creditas.com)

Anexos [AE \<\> Contracts ](https://calendar.google.com/calendar/event?eid=N3FyZmhwZ2JoMTA5ZjhnZWp2aGxrOWxnMjggcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?usp=drive_web&tab=t.mxu4bewy0zpm) 

  
  

### Resumo

Reunião de alinhamento arquitetural definiu manter BSP Contracts V1 priorizando entregas com migração futura para V2.  
  
**Arquitetura e desacoplamento V2**  
A proposta do BSP Contracts V2 visa flexibilizar o orquestrador removendo regras rígidas do componente. O modelo permite controle autônomo de assinaturas e desembolsos pelo orquestrador.  
  
**Análise de prazos e viabilidade**  
Riscos de cronograma e incompatibilidade de componentes Widget inviabilizam a adoção imediata da V2. A equipe decidiu manter a V1 para garantir a entrega das reestruturações prioritárias.  
  
**Decisão técnica final**  
A equipe definiu a continuidade na versão atual do BSP Contracts para atender aos prazos. A migração para a V2 será reavaliada como etapa posterior ao projeto atual.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Natã\] Criar Documentação: Criar documentação detalhando as alterações da versão 2 do BSP Contracts e as mudanças de fluxo em relação a versão 1.
  - \[Renato Filippelli\] Compartilhar Quadro: Disponibilizar o quadro Miro com o fluxo discutido aos participantes da reunião.
  - \[Filipe Zonatto Gusson\] Reportar Problema: Publicar o problema técnico relacionado ao resolvedor de variáveis da versão 2 no canal do PR de Tec. Detalhar as falhas encontradas nos campos de template.

  
  

### Detalhes

  - **Arquitetura do BSP Contracts V2 e Operação FirstLow**: Renato Filippelli apresenta o fluxo atual da operação FirstLow e a integração com a nova arquitetura do BSP Contracts V2, que visa retirar regras rígidas do componente ([00:00:00](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.5ob5zl53mil4)). O objetivo desta versão é permitir que o orquestrador gerencie etapas como assinatura e desembolso de forma flexível, além de utilizar o CJ Widget para a orquestração do frontend ([00:01:16](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.5nm1nal9159t)).
  - **Desacoplamento e Gestão de Eventos na V2**: Aurelio Saraiva questiona o nível de avanço no desacoplamento da assinatura de contratos, e Renato Filippelli confirma que a V2 permite controle total pelo orquestrador ([00:02:58](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.3d8daehre7sj)). Sobre a marcação de etapas (steps), o BSP Contracts V1 continuará sendo responsável pelo histórico na LAP para compatibilidade com esteiras antigas, enquanto a V2 introduzirá novos nomes de passos no orquestrador para esteiras novas ([00:04:26](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.jtfgputw0le5)).
  - **Responsabilidades e Integrações de API**: Henrique Luiz Sousa sugere que os passos de contrato deveriam ser gerenciados fora da LAP, ao que Aurelio Saraiva concorda que o fluxo macro da jornada não deve depender de eventos internos de contratos para conhecer o estado ([00:05:29](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.mourx4lt9bzp)). Renato Filippelli explica que o backend receberá informações do orquestrador para executar ações de forma autônoma, como a solicitação de assinatura, desembolso e onboard, via endpoints específicos ([00:06:48](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.a13eqls357mm)).
  - **Estratégia de Implementação e Prazos**: Filipe Zonatto Gusson expressa preocupação com o prazo de entrega no final de junho, dado que o componente no Widget só estará pronto na segunda quinzena de julho ([00:09:11](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.zgcz2yee7a)). Existe o receio de que migrar para a V2 exija alterações extensas na FirstLow para evitar condicionais complexas no código, tornando a manutenção da V1 uma opção mais viável no curto prazo ([00:10:45](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.fkcyndn03lod)).
  - **Decisão sobre a Versão do BSP Contracts**: Renato Filippelli, Aurelio Saraiva e Henrique Luiz Sousa discutem se a V2 deveria ser um bloqueador. A equipe conclui que a V1 é funcional e suficiente para a entrega imediata da reestruturação, embora com limitações de recursos como assinatura em tela e flexibilidade de templates ([00:15:18](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.m4sgqirz162i)). A migração para a V2 será planejada como uma etapa subsequente após a conclusão das entregas prioritárias ([00:17:20](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.rzplpcri7a26)).
  - **Desafios Técnicos com Variáveis de Template**: Filipe Zonatto Gusson aponta um problema técnico na V2 referente ao resolvedor de variáveis de templates, que não possui as mesmas definições que os builders utilizados na V1 ([00:20:01](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.mphtzehfc00i)). Sem essa correção, documentos gerados na V2 podem apresentar campos em branco ou erros, e o participante se compromete a compartilhar detalhes técnicos para viabilizar futuras correções ([00:21:18](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.bgr5g05eg9ns)).
  - **Status dos Templates e Documentos de Crédito**: Filipe Zonatto Gusson detalha ajustes realizados nos templates para contratos de "Top Aditivo" e cartão de crédito, garantindo que o representante legal não seja definido incorretamente ([00:22:27](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.zgx04h1ayv6j)). O cadastro de novos templates continuará sendo necessário na regra de negócio do BSP Contracts ([00:23:31](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.twk60gr98dev)).
  - **Integração de Tarefas Manuais e Backoffice**: Aurelio Saraiva enfatiza que tarefas de backoffice, como pagamentos de IQ (pendências externas), não devem existir sem rastreabilidade no orquestrador ([00:24:41](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.36ofapwqdpc5)) ([00:27:31](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.cfyrydjg6t5j)). Para a esteira antiga, o processo manual será mantido, mas para a nova esteira, o orquestrador deve centralizar essas ações para garantir o acompanhamento das operações ([00:26:44](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.k6s67u1duwhu)).
  - **Inclusão de Gravame e Averbação**: Aurelio Saraiva ressalta a importância de incluir o Gravame e a averbação como itens rastreáveis no orquestrador ([00:28:12](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.qadi2lq9nq2l)). Filipe Zonatto Gusson explica que essas operações ocorrem após a bancarização e que o sistema precisa de guardas de segurança para garantir que validações internas sejam respeitadas antes de prosseguir com desembolsos ou pagamentos ([00:29:18](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.z4vpi49r3lx9)).
  - **Consenso Final sobre o Fluxo de Trabalho**: Renato Filippelli encerra confirmando que a equipe manterá o desenvolvimento na versão atual do BSP Contracts para atender aos prazos de entrega da reestruturação. A migração para a V2 será avaliada posteriormente, após o alinhamento com outras lideranças e a conclusão das entregas prioritárias ([00:31:31](https://docs.google.com/document/d/1OEeNMUyOEEQFZ_JYY7r07sbBjVJwz7ZbkVdYAPLUVEI/edit?ouid=108913238464406425154#heading=h.srrd88l5o001)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=z04sNxZQ3C_fFs4-iW39DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 2 de jun. de 2026

## AE \<\> Contracts  - Transcrição

### 00:00:00

   
**Renato Filippelli:** Bom, então, qual que é a ideia aqui? Eh, eu vou passar pelo fluxo que a gente tem hoje em Firstow. Vou comentar um pouco sobre o que BSP Contracts reestruturou do lado deles e aí a gente vem e adiciona eh a parte ali do eh dos outros das outras operações do novo autoecit, tá bom? Bom, na nova ster autoe equity, a gente tá usando de fato a operação first low, né, ali na na lap. E a gente tá integrado com BSP Contract no estilo do econsignado, aonde o CJ web chama o microfrontend, que é o mesmo de de consignado. a gente bate em em BSP Contracts e nas APIs e o próprio componente de BSP Contrax, que gerencia todos os steps eh pertinentes à assinatura, eh eh integração com o banquinho e  
**Aurelio Saraiva:** Tá,  
**Renato Filippelli:** desembolso.  
**Aurelio Saraiva:** mas é nessa versão aí a gente eh a gente ainda chama depoint de BSP contrast, né, para criar o contrato, né?  
**Henrique Luiz Sousa:** Sì.  
**Renato Filippelli:** Isso tem esse tr pointing é a única  
**Aurelio Saraiva:** Ou seja,  
**Renato Filippelli:** interação.  
**Aurelio Saraiva:** é que é antes que é antes de chamar o microfone de Ah,  
**Renato Filippelli:** Exato.  
   
 

### 00:01:16

   
**Aurelio Saraiva:** tá beleza.  
**Renato Filippelli:** Aí que que a gente tem na nova no BSP Cont2? a gente,  
**Aurelio Saraiva:** Spr  
**Renato Filippelli:** a ideia é retirar regras que estão no componente e possibilitar a no orquestrador eu, eh, de acordo com cada esteira, eh, a possibilidade de solicitar assinatura em qualquer momento e um desembolso ser de fato gerenciado pela BU e não por BSP contracts. Com isso, a reestruturação ali envolve tanto o o CJ Widget, que é o componente de de da assinatura, né, que foi evoluído aqui para essa nova arquitetura, o CJ Web, que é o orquestrador frontend, BSP e SGM. Aqui a diferença é eh as etapas que BSP Contra B1 executava, na verdade a BU vai precisar executar, que é o onboard do contrato mesmo, é o mesmo que esse, né? Só mudar o, em vez de retornar o number, a gente tá retornando plataforma ID nessa V2. Solicitar assinatura. Abu também vai precisar fazer isso, buscar o template, né? identificar qual que é o template e os os signers daquele processo e também vai ficar paraa BU orquestral o a solicitação de desembolso. E também BSP Control V2 vai ter um evento de respostas dessas API AINC pra conseguir eh numa nova arquitetura completar o step ou caso seja uma um produto que ainda não esteja na nova arquitetura do orquestrador gerenciar esses estados do lado da aplicação atual.  
   
 

### 00:02:58

   
**Aurelio Saraiva:** Eh, dúvida. A gente nessa V2 a gente conseguiu desacoplar todo aquele marenhado lá após assinatura do contrato. É isso. Eh, para mim isso não tava claro assim que a gente tirou todos todo o emaranhado lá de tipo agora eu posso controlar a assinatura via orquestrador, controlar o onboard via  
**Renato Filippelli:** Sim,  
**Aurelio Saraiva:** orquestrador.  
**Renato Filippelli:** já tá contemplado na 92.  
**Aurelio Saraiva:** Isso para mim não tava não não tava claro, né, nessa mudança o quanto que isso tinha avançado, né? E tipo, na minha percepção, a gente tava eh a V2 tava só introduzindo uma nova eh um novo contrato de IPI para simplificar algumas outras coisas, né? Mas não que a gente tinha todo esse aparato por trás aí na no fluxo. Realmente eh essa separação aí é bastante importante pra gente aí conseguir flexibilizar, né?  
**Renato Filippelli:** Perfeito.  
**Aurelio Saraiva:** E aí e aí uma outra dúvida aqui, né? Eh, no BSP Contact TV1, quem escrevia os eventos na de step era o próprio BSP contract V1, ou seja, ele ia lá e falava: "Ó, onboard criado, desembolso criado eh na na V2, eh, não, eu entendo.  
   
 

### 00:04:26

   
**Aurelio Saraiva:** Ou ou isso acontece ainda?  
**Renato Filippelli:** Ah.  
**Aurelio Saraiva:** Como é que funciona?  
**Renato Filippelli:** Boa. Ainda vai acontecer, só que esses steps a gente vai cadastrar no orquestrador numa  
**Aurelio Saraiva:** Угуm.  
**Renato Filippelli:** diferente. Qual que é a ideia aqui? Eh, existe esteiras ainda que vão precisar desses steps da V1 na V2, que é o perfil ouro na esteira atual,  
**Aurelio Saraiva:** Угуm.  
**Renato Filippelli:** né? E a gente eh optou por manter por enquanto na V2. Eh, mas no orquestrador a gente daria um nome de step diferente. Então, a BU respeitaria os steps que tá no orquestrador para interagir aqui,  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** mas a o BSP Contrax ainda continua marcando os steps do como oriente dele, responsabilidade dele a nível de de histórico na Lapi,  
**Aurelio Saraiva:** Tá.  
**Renato Filippelli:** continuaria na Lapi.  
**Aurelio Saraiva:** É, não deve entrar conflito, né? Porque a gente tá falando de pró type diferente, né? Esteira um. era nova, então não deveria, mesmo que fosse o mesmo mesmo nomenclatora, não entraria em conflito, né?  
   
 

### 00:05:29

   
**Henrique Luiz Sousa:** Uma uma dúvida rapidinho,  
**Renato Filippelli:** Eh, na verdade  
**Henrique Luiz Sousa:** só só para reagir sobre essa parte dos steps. Esses steps de contracts, será que eles não deveriam estar fora de da LAP? Ser eles serem gerenciados num num modelo ali de de contracts mesmo?  
**Aurelio Saraiva:** Eh, assim, só contract deveria ter seu próprio step de workflow, tá? Mas aí aí que tá, aí a gente tá falando de steps exclusivamente do processo de contrato, tá? Agora, não é responsabilidade de contrato com gerenciar steps de solicitação desembolso, solicitação de estatura, ou seja, cada um desses componentes solicitar assinatura, não assinatura não faz parte do contrato ainda, né? Mas tipo onbard, desembolso, né? São coisas à parte, deveria ter só próprio ciclo de vida, né? Quando a gente usa os step da Lap, né? Eh, a gente tá falando de workflow macro da eh workflow macro da jornada. O que que isso quer dizer? sabe que eh dentro do fluxo de contract, né, eu não deveria estar olhando pros eventos da longation para conhecer o meu próprio estado. Hum. Faz sentido? Tipo, eu tô no ficando para fora só, mas assim, eu não deveria ir lá na Long Application, beleza?  
   
 

### 00:06:48

   
**Aurelio Saraiva:** Perguntar o contrato tá criado já, o contrato que foi feito onde? Não, eu deveria ter essa informação internamente, né?  
**Henrique Luiz Sousa:** Uhum. Faz faz total sentido.  
**Aurelio Saraiva:** Tá. Então, eh, acaba acontecendo dessa forma aí,  
**Renato Filippelli:** E a gente ainda manteve a atualização dos steps na LAP,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** eh, na nova versão por compatibilidade com a esteira antiga, tá? Esse é o principal ponto. Mas o a a V2 de contracts, ele vai ter um evento próprio do das ações de API eh de respostas a SINC. No caso, esse aqui não, né? Mas o solicitar assinatura e desembolso,  
**Aurelio Saraiva:** Mhm.  
**Renato Filippelli:** a resposta viria e via evento CFC.  
**Aurelio Saraiva:** Tá. Uma outra dúvida, eh, o orquestrador vai falar lá, por exemplo, paga esse cliente. Eh, a gente vai chamar um end point o cliente ou o próprio componente de BSP vai reagir ao evento do orquestrador e vai executar o processo.  
**Renato Filippelli:** daqu vai chamar  
**Aurelio Saraiva:** Como é backend chamar? Então, cada processo, solicitar assinatura é um end point eh autônomo, solicitar desembolso também, onboard também.  
   
 

### 00:08:01

   
**Renato Filippelli:** Isso  
**Aurelio Saraiva:** E tudo isso ficou dentro do do BSP Contract,  
**Renato Filippelli:** sim.  
**Aurelio Saraiva:** tá?  
**Renato Filippelli:** Então, só trazendo o ponto do Aurélio, né? Na verdade, o back end que vai receber a informação do orquestrador e ele que vai executar essas essas ações aqui, no caso.  
**Aurelio Saraiva:** Tá legal? Então a gente tem que implementar lá no auto act, né? A a chamada de cadin de point desse aí.  
**Renato Filippelli:** Perfeito.  
**Aurelio Saraiva:** Tá.  
**Renato Filippelli:** E  
**Aurelio Saraiva:** Tá. Agora para para mim tá para mim tá ficando mais claro agora a mudança entre V1 e V2,  
**Renato Filippelli:** aqui,  
**Aurelio Saraiva:** que para mim não tava claro.  
**Renato Filippelli:** boa. Beleza. Aí eu vou vou aí ô ô Felipe, me corrige aqui se eu tiver falando alguma besteira, tá? Mas agora a gente tá implementando outras operações dentro da LAP. E qual que foi a ideia de a gente já utilizar essa nova estrutura de BSP Contracts? Porque as datas estão muito próximas e o ganho em utilizar essa essa nova eh esse nova versão é a assinatura em tela do cliente e as informações já estarem na nova arquitetura também.  
   
 

### 00:09:11

   
**Filipe Zonatto Gusson:** É, na verdade agora até na algumas coisas ali que tu comentou da V2 eu sabia, mas tem coisas aí, por exemplo, essa parte de de eventos e essa solicitação de desembolso, eu não tava por dentro,  
**Renato Filippelli:** É,  
**Filipe Zonatto Gusson:** né?  
**Renato Filippelli:** eu até pedi para Natã criar uma documentação para deixar claro exatamente o que que muda nessa V2, tá?  
**Filipe Zonatto Gusson:** É, eh, assim, o que a gente tava seguindo, que a gente ia seguir, na verdade, era mais ou menos assim, né? a gente ia usar a V1 MVP e tentar usar a V2, porque o esforço ele parece ser tem o esforço tanto do desenvolvimento, né, pra gente conseguir implementar tudo isso e testar, né? Então, e até porque o o componente lá no no Idgate, ele fica pronto só na segunda quinzena de julho, né? E a gente tem que entregar isso daí no no final de de junho, né? Então assim, acho que em relação a ao desenvolvimento e e teste, a gente não consegue entregar eh tudo isso completo, né? Até porque ã uma um ponto que a gente tava vendo é que se bobear teria que migrar first long também, né?  
   
 

### 00:10:45

   
**Filipe Zonatto Gusson:** não teria como manter as duas em eh em em versões eh distintas, né? Porque eles repr como eles reaproveitam muita coisa ali do eh no no CJ web e Widget, acaba que a gente tem que espalhar um monte de if, né, pelo pelos sistemas para se a first long pega isso, se é e aí já sabe, né, ficar metendo if tudo quanto é lado, algum ponto vai ser vai ser esquecido em algum momento, né? Então a  
**Aurelio Saraiva:** Mas ô Felipe,  
**Filipe Zonatto Gusson:** micro  
**Aurelio Saraiva:** mas você diz os ifs ali, por exemplo, para mostrar aquela tela de resumo.  
**Filipe Zonatto Gusson:** isso para mostrar a tela lá ã do para saber qual componente ele vai usar, né? Tipo, se ele vai eh embedar com parcel ali o o MFE atual, né? que consignado em fort ou se vai eh botar ali o o CJ widget, né, lá no no  
**Aurelio Saraiva:** Ah, tá. Não, mas aí eu acho que entend na nova jornada a gente deveria usar um só, né? Tipo,  
**Filipe Zonatto Gusson:** Isso  
**Aurelio Saraiva:** ou ou a gente ou a gente segue eh com V1 eh tanto fortil reestruturação ou  
   
 

### 00:11:51

   
**Filipe Zonatto Gusson:** aí.  
**Aurelio Saraiva:** a gente vai seguir com com V2. Mas eu entendo aqui que o V2 é o melhor cenário pra gente fazer esse processo, né?  
**Filipe Zonatto Gusson:** Isso não,  
**Aurelio Saraiva:** Porque ele é o que vai ter,  
**Filipe Zonatto Gusson:** mas é é que tá,  
**Aurelio Saraiva:** né?  
**Filipe Zonatto Gusson:** como a gente tem um um período muito, a gente tem que entregar no a experiência pelo menos até o final de junho, a gente tava pensando em seguir com com a V1, né, que já é funcional, mas já implementando pelo menos as modificações necessárias, né, a até os pontos que não vão quebrar, pelo menos, né, que não quebrem a experiência atual da V2, né? Então, por exemplo, carregar todas as APS no Microservice do kit, fazer a as implementações de end points necessários no outro lo, né, para para fazer a solicitação de assinatura lá em contracts. E pelo visto agora essa questão ali da solicitação do desembolso, né? E e aí e assim por diante, né?  
**Renato Filippelli:** Bom,  
**Filipe Zonatto Gusson:** Mas em algum  
**Renato Filippelli:** eu tinha entendido que que já tava direcionado para V2.  
   
 

### 00:13:01

   
**Filipe Zonatto Gusson:** momento não não a  
**Renato Filippelli:** dois. Mas pelo que você tá comentando, não,  
**Filipe Zonatto Gusson:** gente é que aí que tá,  
**Renato Filippelli:** né?  
**Filipe Zonatto Gusson:** a gente tava vendo o esforço, né? Aí tecnicamente a gente imaginava que o esforço ia ser só para para NR, mas aí depois a gente viu que não, o esforço tem que ser para para NR e first low também, né? E aí agora eu, como eu disse, né, eu eu sabia a respeito da, beleza, o onboarding e a solicitação de assinatura, né? Mas agora tem esse essa solicitação de desembolso que eu até sabia da existência dele, mas o Nat tinha comentado que ele não era obrigatório, né? Mas eu preciso entender o como esses casos vão responder a eventos ali do de contracts para disparar, né? A princípio eles iam ser disparados via API mesmo, né? Então, eh, quer dizer, quando oador solicitou o bording, né? a long boarding e em seguida o front lá faria a solicitação eh da assinatura, né?  
**Renato Filippelli:** Isso na V1, na V2 mudou um pouquinho.  
   
 

### 00:14:11

   
**Filipe Zonatto Gusson:** É aí,  
**Renato Filippelli:** Eh,  
**Filipe Zonatto Gusson:** aí que tá  
**Aurelio Saraiva:** Não,  
**Renato Filippelli:** eu acho que a o que a gente precisa entrar o  
**Aurelio Saraiva:** mas eu não tô entendendo ainda. Tipo,  
**Renato Filippelli:** quê?  
**Aurelio Saraiva:** eu ainda não tô entendendo, né? Porque beleza, tem o prazo lá até o final de de junho, tá? Para mim eh, o, sei lá, o time de reestruturação, topapo, ele vai seguir fazendo do jeito que tá fazendo atualmente, né? Assim, se tiver se tiver usando na esteira V1, vai assinar com V1. Se tiver usando com, se tiver integrado com V2, vai usar V2. Então não deveria afetar nada do planejamento de de reestruturação. Aí aí que tá aí a gente tem uma outra eh dúvida aqui, é será que o time de reestruturação, né, à frente ali deveria fazer o iners para mudar para v? Nesse caso, olhando o prazo, para mim talvez não faça sentido, né? Porque eles têm que focar em entregar reestruturação, né? E talvez a gente tenha que migrar para V2, né?  
   
 

### 00:15:18

   
**Aurelio Saraiva:** eh, pós migração de restauração ou, né, a gente prioriza, né, para para fazer antes esse processo aqui. Não sei se eu entendi aqui ou se eu misturei os  
**Renato Filippelli:** Eu acho que o ponto é exatamente esse,  
**Aurelio Saraiva:** assuntos.  
**Renato Filippelli:** Orho. É que quando o pessoal começou a conversar com com o Gui sobre fazer na V1,  
**Filipe Zonatto Gusson:** Mhm.  
**Renato Filippelli:** o Gui falou, sugeriu de fazer já na V2, porque já tá para ser entregue e as datas estão muito condizentes ali. Aí eu peço uma ajuda pro Henrique. Não sei se AV1 comporta tudo que o pessoal tá fazendo de eh se chamando o nome diferente que eu ainda não peguei. Como que você chamou a sigla aqui?  
**Filipe Zonatto Gusson:** reestruturação  
**Renato Filippelli:** tá de reestruturação. Sabe dizer, Henrique? Se na V1 a gente contemplaria  
**Henrique Luiz Sousa:** Cara, não sei. Precisaria entender um pouco melhor, né? Mas tem tem as diferenças que a gente já comentou lá, né? Eh, acho que o primeiro ponto é que a V2 ela já tá já é viável a utilização dela, né?  
   
 

### 00:16:22

   
**Henrique Luiz Sousa:** O que a gente tem como pendência é o componente de assinatura que não tem compatibilidade com a V1, então não teria não eh teria que usar a versão antiga, mas aí você perde aquele recurso de assinar em tela também que autoa, né? Então tem vai eh é possível usar B1, mas vocês vai ter limitações de recurso  
**Aurelio Saraiva:** Não, mas aí é eu não assim eu não vejo problema, sabe de porque assim, a gente tá falando de alimentação de recurso somente na nova esteira, certo?  
**Henrique Luiz Sousa:** na é na gente na utilização da da V1, né?  
**Aurelio Saraiva:** Isso. Mas na nova esteira, né?  
**Henrique Luiz Sousa:** Hum.  
**Aurelio Saraiva:** A gente não tá falando da esteira antiga,  
**Henrique Luiz Sousa:** Hum.  
**Renato Filippelli:** Va.  
**Henrique Luiz Sousa:** Tá na noveceira.  
**Aurelio Saraiva:** é isso, né?  
**Henrique Luiz Sousa:** Aham.  
**Aurelio Saraiva:** Ou seja,  
**Renato Filippelli:** M.  
**Aurelio Saraiva:** é que a gente tem dois aqui, porque eu acho que a esteira, a esteira antiga usa, tá usando microfrontin também, não, né?  
**Vinicius Rodrigues:** Gente,  
**Henrique Luiz Sousa:** A esteira antiga não usa,  
**Vinicius Rodrigues:** não usa.  
**Henrique Luiz Sousa:** né? Hera antiga é só o perfil ouro que passa hoje por  
   
 

### 00:17:20

   
**Aurelio Saraiva:** É, então, mas é assim, se é só a gente, se a gente não vai desponizar a assinatura em tela, porque a limitação nesse momento,  
**Henrique Luiz Sousa:** contracts.  
**Aurelio Saraiva:** né, vai entregar, eh, me parece OK, sabe? Tipo, vamos focar entregar o entregar a restauração, mesmo que tenha a limitação de não ter assinatura em tela, né? E em seguida eh faz a mudança, né?  
**Henrique Luiz Sousa:** Tá, mas aí quem faria a mudança depois que tipo eh vai ser necessário incluir também na experiência assinatura, né? Pelo que eu  
**Aurelio Saraiva:** Não, não. Sim, mas aí, mas aí a gente vai fazer a a vai fazer a migração para V2.  
**Henrique Luiz Sousa:** entendi,  
**Aurelio Saraiva:** Aí quando fizer a migração para V2 vai habilitar automaticamente para paraa assinatura tela também, né? Vai tá disponível, né?  
**Renato Filippelli:** É, provavelmente de implantação,  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** tá? Ô Henrique,  
**Henrique Luiz Sousa:** tá,  
**Renato Filippelli:** é a gente mesmo.  
**Henrique Luiz Sousa:** tá, entendi, entendi.  
**Aurelio Saraiva:** é, mas é que tá,  
**Renato Filippelli:** M.  
   
 

### 00:18:12

   
**Aurelio Saraiva:** não necessariamente pode ser o time de implantação, sabe? E o ponto é que eh depois da entrega de toda a parte de resteração, a gente pode eh a gente pode ver quem que vai fazer esse processo, sabe? Pode ser que porque aí sobra o tempo,  
**Henrique Luiz Sousa:** M.  
**Aurelio Saraiva:** sabe? O foco é ter que entregar isso até até essa data. Depois disso ali, né? Se for pensar,  
**Henrique Luiz Sousa:** Tá.  
**Aurelio Saraiva:** o tipo de respiração também tá um pouco um pouco mais tranquilo também. Eles poderiam pegar essa essa migração ou assim como time de implantação. Então dá para delegar ainda, dá para pensar em como que a gente vai delegar essa esse ponto aqui.  
**Henrique Luiz Sousa:** Mhm.  
**Aurelio Saraiva:** Só que eu acho que para pra entrega ali, né? Eu não vejo que o BSP contract V2 nesse momento deveria ser um blocker pra gente avançar, tipo,  
**Henrique Luiz Sousa:** Mhm.  
**Aurelio Saraiva:** seria um nice to have. né? Eh, mas não é essencial, né? Eh, por mais que eu eu gostaria de p\*\*\*,  
   
 

### 00:19:07

   
**Henrique Luiz Sousa:** Boa.  
**Aurelio Saraiva:** se a gente tivesse tempo, cara, a gente vai para ver agora.  
**Henrique Luiz Sousa:** Tá. É, só tem mais uma limitaçãozinha que eu lembrei, que é aquela questão do template, né? Na V1 o template é hardcoded do lado de contracts e na V2 tem a  
**Renato Filippelli:** Eu  
**Aurelio Saraiva:** Угуm.  
**Henrique Luiz Sousa:** possibilidade de de indicar ali quais são os templates. Mas eh entende seu ponto, Aurélio? Mas por mim não não é um blocker  
**Filipe Zonatto Gusson:** Eu eu só tenho  
**Renato Filippelli:** eu ainda só deixa só complementar esse ponto um pedacinho,  
**Henrique Luiz Sousa:** não.  
**Renato Filippelli:** Felipe. Eu não se eu não sei se tem mais algum outro ponto que a gente tá deixando de trazer para V1 aqui,  
**Filipe Zonatto Gusson:** duas.  
**Renato Filippelli:** Henrique. Talvez vamos dar uma alinhada com Natã, se ele enxerga algum duplicidade de desenvolvimento, provavelmente vai ter, né? Então, acho que esse é só um ponto. Bê, pode falar,  
**Filipe Zonatto Gusson:** Então,  
**Renato Filippelli:** Felipe.  
**Filipe Zonatto Gusson:** só duas observações.  
   
 

### 00:20:01

   
**Renato Filippelli:** M.  
**Filipe Zonatto Gusson:** Primeiro, sobre a V2, eh, ficou uma parte, eu acho que para trás do desenvolvimento, né? Porque em contracts eh tem lá o o resolver de de variáveis das templates, né? E hoje na V1 essas variáveis são setadas pelos documenters, né? que são que que é o que o Henrique falou os templates chumbados lá no código, né? Eles são parametrizados, tudo mais, eles têm a regras de negócio, mas hoje as variáveis estão setadas por esses builders, né? Tem um resolver lá que é um enum de contract variable que ele monta, ele busca os valores que era usado para consignado antigamente, que tá faltando uma série de variáveis que esses builders, que esses docum, que essas templates hoje usam, né? Então, se a gente for migrar, por exemplo, para V2 e não resolver esse esse resolver de de variáveis de template, os documentos vão ficar com um monte de campo em branco lá faltando, porque não tem ã não tem resolver para eles, né?  
**Renato Filippelli:** Você  
**Filipe Zonatto Gusson:** Ou nem ou nem vai ficar em branco, né?  
   
 

### 00:21:18

   
**Filipe Zonatto Gusson:** Vai dar erro erro mesmo, porque esses caras não tão no Enum,  
**Henrique Luiz Sousa:** M.  
**Filipe Zonatto Gusson:** né? na arquitetura lá lá no código, essas variáveis tinham que estar num enum diga: "Ah, beleza, eu tenho que pegar esse valor daqui, né, desse lugar." Eh,  
**Renato Filippelli:** tá dizendo isso na V2?  
**Filipe Zonatto Gusson:** e não isso na V2,  
**Vinicius Rodrigues:** Так.  
**Filipe Zonatto Gusson:** na V2 e na V1, né? Eh, os dois passam pelo mesmo ponto, só que na V1 não dá problema porque o próprio builder já define, né? Então, o builder define, define como variáveis adicionais, né? Aí ele não dá, não dá pau. Se a gente for usar a V2 só pela PI, passando a template, sem nenhuma variável adicional, sem nenhuma indicação de qual valor usar, eu tenho isso uma pedra, posso te mostrar depois se tu quiser, mas eh se a gente for usar direto ela sem ter essa correção, vai dar problema lá em BSP conta.  
**Renato Filippelli:** É, acho que é bom compartilhar eh pra gente incluir na na V2. Isso aí acho que é se puder compartilhar ali no canal do PR de Tec, acho que é justo,  
   
 

### 00:22:27

   
**Filipe Zonatto Gusson:** Sim.  
**Henrique Luiz Sousa:** Boa.  
**Renato Filippelli:** sim.  
**Henrique Luiz Sousa:** e ia pedir isso  
**Filipe Zonatto Gusson:** E e sobre a a V1,  
**Henrique Luiz Sousa:** também.  
**Filipe Zonatto Gusson:** os contratos chumbados, tecnicamente o primeiro que a gente vai entregar é o top aditivo, né? Eh, o aditivo e acho que se bobear o quitativo, né? Que daí é a mesma coisa que o aditivo, só que quitando o contrato, né? tecnicamente já tem lá na V1 os documentos pro cartão de crédito, né, paraa emenda do cartão de crédito e são os mesmos documentos do aditivo, né? Então eu já fiz um ajuste lá, porque para cartão de crédito tá chumbado o assinante como representante legal da Credit-se, né? Eu precisei fazer um ajuste para não chumbar esse representante legal e quando não for aditivo de cartão, pegar os eh pegar então o proponente e o garantidor se tiver, né? Mas podemos usar ajustes que eu fiz, né? Então, tecnicamente as templates já já estão ali, né? Ah, óbvio, se a gente se a gente fizer um outro nesse meio tempo,  
   
 

### 00:23:31

   
**Aurelio Saraiva:** Uma  
**Filipe Zonatto Gusson:** de qualquer jeito vai ter que cadastrar template em DSP conts, né? Mas aí teria que mudar lá o builder do document para  
**Henrique Luiz Sousa:** para apontar pro template cadastrado,  
**Filipe Zonatto Gusson:** eh isso para adicionar template na reca de negócio,  
**Henrique Luiz Sousa:** né?  
**Filipe Zonatto Gusson:** né?  
**Aurelio Saraiva:** dúvida. A a esteira a esteira atual antiga,  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** né, ela vai ela vai usar V1 ou V2? A  
**Henrique Luiz Sousa:** E  
**Filipe Zonatto Gusson:** Como assim? A atual fatilone  
**Aurelio Saraiva:** a atual lá do cor lá do não de modernização. Só só curiosar aqui.  
**Filipe Zonatto Gusson:** ela usa a mesma que você usou, né?  
**Aurelio Saraiva:** Não é que lá eles só usam para fal, né, na na V1,  
**Henrique Luiz Sousa:** é  
**Aurelio Saraiva:** né, se não me engano.  
**Henrique Luiz Sousa:** v,  
**Aurelio Saraiva:** Mas eles têm que migrar lá para todos receber mãe até o final do do mês também,  
**Henrique Luiz Sousa:** eu vou  
**Aurelio Saraiva:** né?  
**Henrique Luiz Sousa:** eu vou Vou confirmar, mas eu acho que a ideia é eles entrarem pela V2 também junto com o perfil ouro que tá passando lá agora.  
   
 

### 00:24:41

   
**Aurelio Saraiva:** Ah, tá. Vai entrar pelo, vai entrar pelo V2, tá? Então eles vão migrar tudo e os templates que vão cadastrar aí é tudo o template de CCB Mã já, né?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Ah,  
**Renato Filippelli:** Eles precisam entrar pela V2 por conta do  
**Aurelio Saraiva:** tá.  
**Renato Filippelli:** IQ só na V2 porque é  
**Aurelio Saraiva:** Ah, o que é só tá disponível nessa?  
**Renato Filippelli:** o que a gente criou na Lap ali,  
**Henrique Luiz Sousa:** Eh,  
**Aurelio Saraiva:** Tá legal.  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** O,  
**Henrique Luiz Sousa:** M.  
**Aurelio Saraiva:** não sei como é que vocês estão aí só mudando de assunto assim, né? Mas a eh o IQ deveria virar uma tarefa do orquestrador, né? Também sabe a pendência de pagamento do IQ, né? de final de finalizar esse processo, porque é um processo manual, não é automático, né? Deveria ser uma tarefa do pro orquestrador, né? Porque isso é uma, tô delegando uma tarefa de backoffice, tá? Então pensa nesses cenários aí, tá?  
   
 

### 00:25:41

   
**Aurelio Saraiva:** Assim,  
**Henrique Luiz Sousa:** M.  
**Aurelio Saraiva:** não pode existir tarefas de backofice não não rastreável no no no orquestrador.  
**Henrique Luiz Sousa:** a gente teve uma uma conversa, eu não sei como que a que o Gui e a Érica tão eh finalizando lá os desenhos da dessa dessa jornada, né? Mas em uma das conversas a gente falou de eh quando tiver o IK externo, por exemplo, após a assinatura, a gente tem uma uma tela ali para solicitar o o boleto, né, que ele precisa mandar, que pelo que o Gui comentou alto, precisa desse boleto o mais próximo possível ali da do desembolso para evitar que que demore muito tempo e tenha eh variação,  
**Aurelio Saraiva:** Угуm.  
**Henrique Luiz Sousa:** né, no no boleto que vai ser quitado. Então, eh, eu peguei algumas conversas falando, né, de dessa, dessa inclusão aí na no componente e aí poderia ser separado,  
**Aurelio Saraiva:** Isso,  
**Henrique Luiz Sousa:** né,  
**Aurelio Saraiva:** mas isso é do cliente.  
**Henrique Luiz Sousa:** para, hã, é, para solicitar pro cliente, né?  
**Aurelio Saraiva:** Isso. Mas a mas uma vez que o cliente informa o boleto, né? Eh, o pagamento desse boleto internamente por nós,  
   
 

### 00:26:44

   
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** ele é manual, né? Então ele precisa derivar para alguém,  
**Henrique Luiz Sousa:** Eum.  
**Aurelio Saraiva:** algum analista, alguma pessoa de bem, né, para fazer o pagamento, pegar aquele boleto, entrar no banco, né,  
**Henrique Luiz Sousa:** Tá,  
**Aurelio Saraiva:** e pagar ele e confirmar, né?  
**Henrique Luiz Sousa:** entendi. Aí isso entraria na no portal de operações,  
**Aurelio Saraiva:** Sim,  
**Renato Filippelli:** É,  
**Aurelio Saraiva:** a gente tem que entrar  
**Renato Filippelli:** mas aqui a gente tá falando de esteira atual antiga,  
**Henrique Luiz Sousa:** tá?  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** no  
**Renato Filippelli:** Não tá no orquestrador.  
**Filipe Zonatto Gusson:** No.  
**Henrique Luiz Sousa:** Ah, boa.  
**Renato Filippelli:** O que a gente tá conversando agora?  
**Henrique Luiz Sousa:** É,  
**Renato Filippelli:** Eh, por fora do orquestrador.  
**Aurelio Saraiva:** da antiga  
**Henrique Luiz Sousa:** mas aí a antiga quando é IQ externo, a gente vai manter como tá, né? Nós não vamos não vamos,  
**Aurelio Saraiva:** Ja.  
**Henrique Luiz Sousa:** ela não vai ser implementada agora, né? Não vai ser tombada da esteira anterior da na esteira atual, né?  
   
 

### 00:27:31

   
**Renato Filippelli:** Ne.  
**Henrique Luiz Sousa:** Não sei se mudou alguma definição,  
**Renato Filippelli:** Não vai,  
**Henrique Luiz Sousa:** né? Mas eu tinha entendido que era  
**Renato Filippelli:** é, é, vai continuar na série antiga. Então, o MDO,  
**Henrique Luiz Sousa:** isso.  
**Renato Filippelli:** tudo que o pessoal faz hoje vai continuar fazendo. A gente só vai alimentar Lap com essas informações.  
**Aurelio Saraiva:** Ah, tá. Mas é o que eu comentei do do dessa de tarefa da presteira nova, né? Quando a gente for implementar tem que ser tem que ser tarefas de backfice,  
**Henrique Luiz Sousa:** Угуm.  
**Aurelio Saraiva:** tá?  
**Renato Filippelli:** Perfetto.  
**Aurelio Saraiva:** Sempre assim, sempre que a gente se se eu precisar delegar alguma tarefa para alguma alguma região,  
**Henrique Luiz Sousa:** О.  
**Aurelio Saraiva:** né? Eu preciso ter uma tarefa de backfice, tá? Eh, mesmo que mesmo que as tarefas não estejam às vezes no no portal de operações, tá gente? Porque o time de BSP tem o próprio ferramenta lá às vezes de dele, sabe? Eh, lá que é o admin,  
**Filipe Zonatto Gusson:** Mas  
**Aurelio Saraiva:** né?  
   
 

### 00:28:12

   
**Aurelio Saraiva:** É, não é o de mim, é que sei o é da plataforma do BSQ, né? Então,  
**Filipe Zonatto Gusson:** Zap.  
**Aurelio Saraiva:** eh, mesmo que eles têm que fazer uma operação manual lá, a gente precisa marcar no restador, só pra gente não perder rastabilidade das ações, tá? E aí o outro ponto que eu vi é que não tem gravame na lista aí que da V2, tá? Aí, não sei como é que ficou isso, tá?  
**Renato Filippelli:** Ah, aqui você disse de ações Só  
**Aurelio Saraiva:** Sim. Uhum. Não, não, assim, não sei se é preciso pra gente fazer agora, tá? Mas é assim, não é um bloque assim,  
**Renato Filippelli:** isso.  
**Aurelio Saraiva:** mas o Gravame deveria ser um item do orquestrador também, tá? Eh, porque não só o Gravame, tá? Mas aí o o aí a gente entra o o como é que é o negócio consignado lá? O de fazer a verbação, tá? A verbação deveria também ser um item de orquestrador, tá?  
**Filipe Zonatto Gusson:** Mas como que Mas como é que isso vai funcionar?  
   
 

### 00:29:18

   
**Renato Filippelli:** Fechou.  
**Filipe Zonatto Gusson:** Porque tudo tudo isso, gravame, a verbação e e pagamento de boleto, seja ele multa, PVA, isso tudo é feito depois da bancarização, da originação no bancarizador, né? É tudo feito depois que o contrato entrou, que a a proposta entrou no banquinho, né? Então, por exemplo, até tava comentando sobre pagamento de IQ,  
**Aurelio Saraiva:** Угуm.  
**Filipe Zonatto Gusson:** né? H, o time de formalização de alta, por exemplo, no na BSP, só faz o pagamento eh de IQ, né, de de multas e e pendências externas e pelas API depois que o Gravame foi ã depois que o Gravame foi confirmado, né? Porque às vezes tem pessoas lá que t, sei lá, R$ 7.000, R$ 10.000 de pendência, né? E e eles não podem fazer esse pagamento antes e o Gravame não não acontecer, né?  
**Aurelio Saraiva:** Isso.  
**Filipe Zonatto Gusson:** Mas isso  
**Aurelio Saraiva:** Mas aí eu Isso, mas aí só ia só iria aparecer a tarefa para eles fazer o pagamento do IQ,  
**Filipe Zonatto Gusson:** tudo  
   
 

### 00:30:27

   
**Aurelio Saraiva:** né? Eh, depois que eu gravo um foi concluído, né? Aí o orquestrador de vai marcar isso, né? Acho que o o fluxo continua igual, né? Só muda onde que que a gente valida esse ponto,  
**Renato Filippelli:** Ja.  
**Aurelio Saraiva:** né? Não significa que vai est uma etapa antes dele,  
**Filipe Zonatto Gusson:** é que é que isso já é tudo meio automático na na  
**Aurelio Saraiva:** né?  
**Filipe Zonatto Gusson:** BSP, né? não tem nenhuma trava lá no banquinho para para isso, né, de esperar o orquestrador teria que teria que ter travas,  
**Aurelio Saraiva:** Então,  
**Filipe Zonatto Gusson:** né, se para para fazer essas solicitações via API, né, ou via evento.  
**Aurelio Saraiva:** eh, sim. Não, assim, tem que eh cada operação aí tem que ter o seu próprio guarda-reios, né? por exemplo, eh, por exemplo, para eu solicitar um desembolso, eu preciso garantir que tem um contrato assinado, né? Ou talvez eu tenha que garantir que eu tenho Gravame. Então, eu tenho eu tenho que fazer, eh, é responsabilidade do do componente de de solicitar desembolso ali, né?  
   
 

### 00:31:31

   
**Aurelio Saraiva:** Garantir que as validações internas dele também estão são sendo respeitadas. Tem um jard de segurança, né? Assim como por exemplo o processo de Q, né? Ele precisa ter de reí, né? E garantir que alguma algumas coisas aconteçam, né? Mas eh até para não correr o risco, né, gente? Eu preciso ir lá para outra, tá? Tô atrasado  
**Renato Filippelli:** Bom, mas eh resumindo,  
**Aurelio Saraiva:** já.  
**Renato Filippelli:** a gente vai continuar a nave um e vai migrar depois. Eh, na verdade o o o tema aqui de refinciamento a gente vai manter na na versão atual de contrax,  
**Aurelio Saraiva:** Isso. Foca em finalizar isso aí, cara.  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** E depois a gente vê como é que a gente faz para migrar para V2 aí na sequência. Aí eu acho que a gente posta ali com o Renan e depois com a Tati.  
**Renato Filippelli:** Boa.  
**Aurelio Saraiva:** Tá,  
**Renato Filippelli:** Fechou.  
**Aurelio Saraiva:** tive priorização disso.  
**Renato Filippelli:** Beleza,  
**Aurelio Saraiva:** Falou,  
**Renato Filippelli:** vou compartilhar esse mira com vocês aqui.  
**Aurelio Saraiva:** gente.  
**Vinicius Rodrigues:** Out  
**Renato Filippelli:** Грама. Fô  
**Henrique Luiz Sousa:** Valeu,  
**Filipe Zonatto Gusson:** Boa.  
**Henrique Luiz Sousa:** falou. Yeah.  
   
 

### A transcrição foi encerrada após 00:32:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr