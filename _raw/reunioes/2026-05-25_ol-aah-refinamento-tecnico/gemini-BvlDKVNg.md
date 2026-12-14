# ð Observações  

 mai. 25, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA1MjVUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?usp=drive_web&tab=t.p2rbywnop9f2) [Gravação](https://drive.google.com/file/d/1l1VdPf-KEdSUQhdwhD6yP9YbeRnza466/view?usp=drive_web) 

  
  

### Resumo

O encontro abordou a automação do design system e a estruturação técnica da Hub com foco consolidado.  
  
**Automação e Estratégia Inicial**  
A equipe implementou um sistema automatizado para gerar Pull Requests via Inteligência Artificial a partir do Figma. Foi acordada a fragmentação da entrega em 3 partes macro, priorizando a visibilidade de status para perfis ouro.  
  
**Arquitetura e Fluxos Técnicos**  
Decidiu-se que a Hub será uma solução genérica utilizando Customer Journey Web para garantir consistência de URL via LAP. Implementará regras condicionais para redirecionamento e filtragem de API para recuperar etapas relevantes.  
  
**Validação e Métricas**  
Foi decidido focar em status básicos inicialmente para evitar vulnerabilidades de fraude. O time iniciará o desenvolvimento com spikes técnicas para mapear integrações antes de escalar o escopo do épico.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Notificar retorno de férias: Informar à equipe ou pessoa responsável que Mateus Alcova retornou de férias.
  - \[Tatiana Nogueira\] Validar riscos de fraude: Verificar com o time de Risco se a exibição do status da proposta para o cliente cria vulnerabilidades para fraudadores.
  - \[Vinicius Rodrigues\] Testar filtro de API: Validar se o endpoint da API de Low Application Steps suporta o filtro por tipo de execução.
  - \[Mateus Alcova\] Alinhar com Marcelo: Conversar com Marcelo para alinhar a configuração da aplicação e a integração de novos fluxos de produtos na Hub.
  - \[The group\] Criar histórias no Jira: Definir e preencher as histórias técnicas no Jira para a primeira entrega de valor do projeto.
  - \[Tatiana Nogueira\] Criar Indicadores: Desenvolver métricas para monitorar a retomada da jornada de clientes após abandono no funil.
  - \[Vinicius Rodrigues\] Criar Spikes: Gerar atividades de análise no frontend para o novo componente de hub.
  - \[Vinicius Rodrigues\] Criar Tarefas: Implementar as demandas necessárias no backend da aplicação conforme definido na discussão.
  - \[Tatiana Nogueira\] Discutir Riscos: Conversar com Vitinho sobre potenciais riscos identificados no escopo do épico.
  - \[Aurelio Saraiva\] Discutir Armazenamento: Abrir uma discussão para estruturar os dados de motivos de pendência na plataforma.
  - \[Tatiana Nogueira\] Alinhar Pendências: Alinhar os códigos de rejeição e motivos de pendência para garantir a correta exibição ao cliente e backoffice.

  
  

### Detalhes

  - **Desenvolvimento do Design System**: Aurelio Saraiva e Mateus Alcova discutiram a implementação de um novo design system 100% automatizado por Inteligência Artificial. O processo permite sincronização direta entre modificações realizadas no Figma e a abertura automática de Pull Requests (PRs) para a biblioteca, com a recomendação de que desenvolvedores revisem essas alterações para garantir a segurança e o funcionamento adequado.
  - **Estratégia de Refinamento da Hub**: Tatiana Nogueira e Renato Filippelli iniciaram a discussão sobre a transição do refinamento de negócio para o técnico. A estratégia acordada foi fragmentar a entrega em três partes macro, focando inicialmente na visibilidade do status da proposta para o perfil ouro, dado que os outros fluxos e a gestão de refluxos serão desenvolvidos em etapas subsequentes conforme os componentes forem disponibilizados no portal de operações ([00:01:43](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.45aad65s23ib)).
  - **Visibilidade de Status e Gestão de Riscos**: Foi decidido que a primeira entrega focará apenas em status básicos (concluído, pendente). Tatiana Nogueira destacou que está validando com a equipe de risco se a exposição de todos os detalhes da proposta pode abrir vulnerabilidades a fraudes, e Aurelio Saraiva ressaltou a necessidade de uma classificação que determine quais informações devem ser exibidas ao usuário ([00:02:55](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.vhjcf7k9t1hf)).
  - **Definição de Fluxo e Refluxo**: Renato Filippelli e Aurelio Saraiva alinharam que os "steps" da jornada representam ações do usuário, como biometria ou documentação. Refluxos serão tratados como novas tarefas na linha do tempo do cliente, e o orquestrador deverá ser capaz de identificar e criar essas etapas subsequentes quando necessário ([00:05:32](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.4jd25tov2qwe)) ([00:13:22](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.za30n189j0kf)).
  - **Regras de Redirecionamento e Tratamento de Erros**: Mateus Alcova levantou uma preocupação sobre casos de erro 401, onde o sistema tenta redirecionar o usuário para a Hub sem considerar que ele ainda pode estar na etapa de oferta ou OTP. A equipe concordou que é necessário implementar uma regra de negócio condicional para garantir que o redirecionamento ocorra apenas se o usuário tiver passado dessas etapas iniciais ([00:07:45](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.hkwh154rnvoy)).
  - **Filtros na API de Steps**: A equipe discutiu a necessidade de filtrar a API de "Low Application Steps" pelo \`execution type\`. Visto que não havia um filtro padrão, foi acordado que a equipe deve implementar o filtro necessário no backend para permitir que o sistema recupere apenas as etapas de usuário relevantes ([00:11:19](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.rw8qrecbj8pc)).
  - **Arquitetura da Hub e Componentização**: Mateus Alcova e Aurelio Saraiva debateram se a Hub deveria ser uma aplicação isolada ou um componente genérico. Aurelio Saraiva defendeu que a solução deve ser genérica e independente do produto, utilizando o Customer Journey Web para renderizar componentes com base no que a \`LAP\` (Lead/Application ID) retorna, evitando a criação de múltiplos links específicos para cada operação ([00:15:43](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.ljlag03m1noq)) ([00:17:32](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.nt5s68xjuz5g)).
  - **Padronização da URL e LAP**: Aurelio Saraiva enfatizou que, independentemente da variação da operação (como top-ups ou reestruturação), a URL de operação deve ser a mesma. A consistência é mantida pela \`LAP\`, que serve como base para a jornada e deve estar sempre presente na URL ou ser inferida pelo token do usuário, evitando a fragmentação da jornada e facilitando a orquestração ([00:19:33](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.uvc9yx792wtk)).
  - **Complexidade e Operações do Produto**: Discutiu-se a preocupação com a criação de múltiplos links para diferentes operações. Aurelio Saraiva esclareceu que o Customer Journey Web é capaz de renderizar diferentes componentes conforme necessário, e que adicionar novas operações, como reestruturação, deveria consistir apenas na configuração do orquestrador e do componente, mantendo a rastreabilidade e a URL consistentes ([00:23:24](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.beet3p5r29it)) ([00:25:51](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.b0zm4pi7g20m)).
  - **Responsabilidade dos Times**: Ficou claro que o time de Customer Journey Web, liderado por uma BU dedicada, será responsável pela estrutura geral, enquanto times específicos serão responsáveis pelos componentes individuais (widgets) que compõem a proposta ([00:26:48](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.sn6e7uiwcdv6)).
  - **Revisão do Protótipo da UI**: Tatiana Nogueira apresentou um protótipo visual da Hub. A equipe discutiu a necessidade de exibir estados como "aguardando ação" ou "concluído". Ficou definido que os refluxos serão explicados no próprio componente, e não apenas na Hub, para que o usuário entenda claramente a pendência ([00:28:30](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.yxvmvbf6a1jw)).
  - **Definição das Tarefas no Jira**: A equipe alinhou a necessidade de criar histórias técnicas no Jira. Foi definido que, inicialmente, serão criadas "spikes" para backend e frontend para validar as mudanças, mapear as integrações necessárias (via GraphQL) e definir as consultas à \`LAP\` antes de proceder com as tarefas de desenvolvimento ([00:31:25](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.7no7qp4xjd6)) ([00:47:24](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.lyl28oop9cq8)).
  - **Escopo do Épico e Métricas**: Tatiana Nogueira atualizou o escopo do épico, reiterando que a Hub substituirá os retornos diretos para a última página visitada por uma experiência consolidada. As métricas de sucesso definidas incluem a taxa de retomada de jornada pós-abandono, com o objetivo de reduzir o volume de contatos ao time de CX ([00:37:59](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.uoavfubawnud)) ([00:42:15](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.lr5nsh2zcf76)).
  - **Monitoramento e Eventos**: Aurelio Saraiva destacou que, para medir o sucesso, é preciso definir quais eventos serão monitorados para compor as métricas e a régua de comunicação, tratando isso como um desenvolvimento necessário dentro do escopo do épico ([00:45:06](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.j7k1htlk4z5)).
  - **Alinhamento Final**: Tatiana Nogueira assumiu a responsabilidade de alinhar com a equipe de risco possíveis restrições. Renato Filippelli e Aurelio Saraiva concordaram que, para uma futura entrega, será necessário padronizar no backoffice e na \`LAP\` como os motivos de pendência e rejeição são armazenados e exibidos ao cliente ([00:50:10](https://docs.google.com/document/d/1Ti1UJd9Z85PWU3weHl6M4hIMIwvhwcoK9NFBvlDKVNg/edit?ouid=108913238464406425154#heading=h.6znz5uxd2wa)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wkrsEPDFrFVkSty6DdxlDxIVOBABMgUIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 25 de mai. de 2026

## \[OL/AAH\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Mateus Alcova:** Ah, legal.  
**Aurelio Saraiva:** É,  
**Mateus Alcova:** Beleza.  
**Aurelio Saraiva:** eles estão criando um novo design system lá para design system para  
**Mateus Alcova:** Aí, cara,  
**Aurelio Saraiva:** usuário,  
**Mateus Alcova:** finalmente.  
**Aurelio Saraiva:** mas eh eles estão criando lá 100% 100% com IA,  
**Mateus Alcova:** Top.  
**Aurelio Saraiva:** então com sincronização automática, por exemplo. Então, o próprio time de UX,  
**Mateus Alcova:** Mas  
**Aurelio Saraiva:** né, faz as modificação no Figma e isso e e eles abr o PR automaticamente já no para atualizar o design system. no a biblioteca,  
**Mateus Alcova:** olha que legal.  
**Aurelio Saraiva:** né?  
**Mateus Alcova:** Mas aí passou a template nosso de mano rap ou não?  
**Aurelio Saraiva:** Não, não é uma lib, né?  
**Mateus Alcova:** É uma lib. Ah, tá.  
**Aurelio Saraiva:** É uma lib. É como se fosse uma lib,  
**Mateus Alcova:** Tom.  
**Aurelio Saraiva:** uma lib system, só que gerenciada pelo time de design.  
**Mateus Alcova:** Hum.  
**Aurelio Saraiva:** E aí só tem que ver ali só a questão de ter alguém, alguém de deve para poder revisar os PR deles, né?  
   
 

### 00:00:52

   
**Mateus Alcova:** Ah, tá.  
**Aurelio Saraiva:** E ajustar,  
**Mateus Alcova:** Entendi.  
**Aurelio Saraiva:** ver se se todo o processo funciona, se não fazer mais ajuste, né?  
**Mateus Alcova:** Interessante. Or,  
**Aurelio Saraiva:** A ideia é que o próprio que o X dê manutenção no seu próprio design system no código  
**Mateus Alcova:** mas interessante, cara.  
**Aurelio Saraiva:** também.  
**Mateus Alcova:** Mas você você acha que não poderia abrir abrir pros debs front também fazer essa manutenção? Tipo assim, imagine uma lib ali atualização de segurança.  
**Aurelio Saraiva:** Ah,  
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** eu acho que sim, de atualização de segurança. Sim. Eu acho que isso não só de tipo atualização de ah mudança no design sist deveria pegar  
**Mateus Alcova:** Aham.  
**Aurelio Saraiva:** automaticamente no Figma e replicar no no repositório, né?  
**Mateus Alcova:** Entendi.  
**Aurelio Saraiva:** Aí depois assim depois troca uma ideia com ela ali. Eu vou avisar que você voltou de férias também. Tava esperando voltar.  
**Mateus Alcova:** Beleza.  
**Aurelio Saraiva:** E aí, gente?  
**Renato Filippelli:** Ei,  
**Tatiana Nogueira:** A gente tava na outra sala que a gente antecipou,  
   
 

### 00:01:43

   
**Renato Filippelli:** M.  
**Tatiana Nogueira:** aí a gente pulou para cá. Eh, a gente tava discutindo do refinamento da hub. Eh, o Raul apresentou pra gente na semana passada, a gente fez um refinamento mais de negócio, né? Então agora seria evoluir pro refinamento técnico, mas ficaram muitos pontos em aberto, Aurélio, que a gente tava discutindo ali, eh, sobre o o formato ali, o escopo, né, de dessa hub. Eh, daí eu tava trazendo mais a necessidade de negócio aqui, de que a gente quer dar visibilidade pro cliente do status da proposta, né, para ele saber o que que eh tem para fazer, o que que ele já fez, né? Eh, mas tem muito aquela questão dos refluxos para ele saber que deu algum refluxo, ele poder tratar esse refluxo de alto serviço. Então, a gente combinou aqui de quebrar essa entrega em várias entregas, né? Eh, tem três macroentregas aqui, mas a terceira tem um vai ser quebrada também. Então, a primeira entrega de valor que a gente conversou seria focando no status da proposta das etapas que a gente tem hoje. Então ali, eh, documentoscopia, biometria, né, as que a gente tem hoje pro perfil ouro.  
   
 

### 00:02:55

   
**Tatiana Nogueira:** A segunda entrega ainda é focada em status, mas acrescentando aqueles outros status que vão vir ainda em Q2, que é vistoria, renda e residência. Eh, e aí o terceiro, a terceira entrega de valor seria aquela contemplando refluxos. que aí essa a gente pode quebrar em vários pequenos. Então, conforme os outros times ali dos componentes forem trazendo no portal de operações cada eh componente, a gente vai viabilizando tratar o refluxo na hub, né, mas no próprio componente. Então, ah, o pessoal de Trust trouxe de documentoscopia, vamos pôr documentoscopia, trouxe biometria, põe biometria e por assim por diante, tá? Eh, e aí nessa decisão aqui dessas quebras de entrega de valor, a gente combinou de hoje só refinar essa primeira. Então, essa visão mais focada em status da proposta das etapas que a gente já tem hoje. E aí, com base nisso, a proposta que o Raul trouxe, que é essa que tá na telinha, eh, a gente ajusta ela um pouquinho, né? Eh, a gente não precisa ter todos esses status agora, que foi um ponto que ficou bem aberto na no refinamento de negócio. Então, não vai ficar confuso pro cliente ter todos esses status. E um ponto bem importante que eu tô tentando validar com time de risco, eh, eu posso abrir tudo isso pro cliente, não abre eh brecha para um fraudador, então isso aqui eu vou olhar em paralelo porque isso vai tá mais em relação a refluxo.  
   
 

### 00:04:24

   
**Tatiana Nogueira:** Então a primeira entrega fica mais status básicos ali, tipo, ó, tá concluído, não tá, né? Então, eh, a gente vai seguir assim. Você tem algum ponto dessa decisão?  
**Aurelio Saraiva:** Eh, não, mas o eh a descrição ali, né, que você citou, né? né, de risco, né? É assim, eh, existe informações que a gente coloca pro usuário, existe informações que a gente não coloca, né? Então, por mais que eu tô rejeitado, coisa assim, então a gente vai ter eh vai ter classificação, né? Então essa classificação é que vai dizer o que que vai ser mostrado pelo usuário ou não. Eh, claro, aí depois para criar essa lista de classificação, né, tem que aí sim ela validada com time de risco, né? Então, só para saber exatamente onde que a gente tem que atuar aqui, né? Então, a mensagem muito provavelmente vai ter, sabe, essa informação do que que tá pendente ali, né, em si, né? Eu acho que é só onde que a gente analisa isso, né?  
**Renato Filippelli:** Mais um ponto, Aurélio. a nossa base que a gente tá enxergando aqui em o que que a hub vai disponibilizar de fato, né?  
   
 

### 00:05:32

   
**Renato Filippelli:** Steps de usuário, certo? Então, pensando no cenário que a gente tem hoje,  
**Aurelio Saraiva:** Isso.  
**Renato Filippelli:** que a gente tem cinco steps de usuário, biometria, documentoscopia, enfim, dados adicionais e Pix, eh,  
**Aurelio Saraiva:** Так.  
**Renato Filippelli:** atualmente a gente não tem refluxo e não tem possibilidade de solicitar uma nova informação pro cliente. Então, é é pendente e concluído de fato, porque é uma etapa de usuário, né? Quando a gente começar a evoluir isso e trazer eh a possibilidade do cliente fazer alguma  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** operação novamente, isso seria uma etapa de usuário, uma nova etapa de usuário.  
**Aurelio Saraiva:** Correto. É uma nova etapa usária. A etapa que finalizou, finalizou, né? E eu vou criar uma nova etapa de usuário, sei lá, documentoscopia.  
**Renato Filippelli:** Então,  
**Aurelio Saraiva:** Eh, precisa ser exatamente o mesmo nome. Não sei. A gente pode ver ali se se usa a mesma nomenclatura, se usa outra nomenclatura, se usam talvez algum atributo interno que diga que aquela step é um refluxo, né? Eh, aí a gente pode decidir isso, tá?  
   
 

### 00:06:38

   
**Aurelio Saraiva:** Mas sim, seria um um seria uma tarefa nova, tá? Sempre. Então, se a pessoa rodou no se refluxo cinco vezes em documentoscopia, supondo que a gente deixou, tá? Eh, eu tenho cinco tarefa de documentoscopia na timeline do cliente. Tá, ficou claro aqui?  
**Renato Filippelli:** Boa. Não, para mim ficou que com base em 100% no subcurso steps da low application, né? e filtrando o tipo ali,  
**Aurelio Saraiva:** Isso.  
**Renato Filippelli:** eh, customer, se eu não me engano, é algum algum tipo do contrato que a gente tem  
**Aurelio Saraiva:** Isso.  
**Renato Filippelli:** ali.  
**Aurelio Saraiva:** Fetada pelo tipo Casmer.  
**Renato Filippelli:** Boa. É bom, aí como a Tati comentou, como hoje a gente não tem essa esses refluxos, isso seria o nosso foco, né, dessa criar a estrutura e ter que criar todo o redirecionamento para quando o cliente volta, ele sempre voltar pra hubionado a proposta, né, o a oferta, na verdade, ele só vai ser redirecionado para para essa tela de hubion oferta e fez o ATP, senão ele cai de volta naquela etapa.  
   
 

### 00:07:45

   
**Renato Filippelli:** E se ele já tá na jornada, ele continua, o front continua direcionando nas etapas seguintes, mas se ele entrar de novo ou via outro link ou a sessão dele inspirar, ele volta paraa hub de novo.  
**Aurelio Saraiva:** É, acredito que sim. Para mim parece ele só vai aparecer se ele seou a oferta, né? Se ele passou primeira etapa, né?  
**Mateus Alcova:** É,  
**Aurelio Saraiva:** E não,  
**Mateus Alcova:** nossa, pensando aqui um, ah, falei, foi mal,  
**Aurelio Saraiva:** não, não, não é isso.  
**Mateus Alcova:** porque eh pensando num caso aqui bem caso de borda, talvez é ele fica tanto em oferta que ele recebeu um 401 em oferta, tá, Renato? E a gente manda o refer lá pra ALF com um link de da hub, mas ele não tá na ele não pode ver a hubinda porque ele tá em oferta. Então assim, o vai vai ter que ser uma regra no 401 de tipo que qual a etapa que  
**Aurelio Saraiva:** Kom.  
**Mateus Alcova:** ele estava antes, sabe? Para saber se vai para tá muito confuso.  
**Renato Filippelli:** Sim, eu não entendi.  
**Mateus Alcova:** Tá bom. Eh,  
**Renato Filippelli:** Desculpa.  
   
 

### 00:08:47

   
**Mateus Alcova:** o frontange tem uma inteligência de tipo, se o retornar 401, ele manda pra ele fazer o login de novo, certo? Manda, quer dizer, redireciona pro nosso login web e a gente passa o um refer, né,  
**Renato Filippelli:** M.  
**Mateus Alcova:** que é o PEF para ele voltar pós pós feito o login. Beleza? Eh, a gente tinha conversado, né, de quando é caso 401, ele sempre colocar ali a hub, só que não pode. Se ele tomar um 401 em oferta ou o ATP, como que ficaria?  
**Renato Filippelli:** É, esse redirecionamento,  
**Mateus Alcova:** Eh,  
**Renato Filippelli:** ele só pode ser feito se tiver depois de uma certa etapa, né?  
**Mateus Alcova:** é, e esse é o problema.  
**Renato Filippelli:** vai ter uma condicional dentro do  
**Mateus Alcova:** É uma é uma regra de negócio do 401 ali,  
**Renato Filippelli:** do é que não é  
**Mateus Alcova:** como se fosse, vai acoplar uma regra ali.  
**Renato Filippelli:** do 401, é em teoria desse redirecionamento, pelo que eu entendi, porque assim, sempre quando ele ele tem que tá logado para tá logado qual etapa que ele vai estar aí nessa qual etapa que ele vai estar, a gente vai ter que criar uma regra de negócio.  
   
 

### 00:09:52

   
**Renato Filippelli:** for antes de OTP e seleção da proposta, ele tem que ir paraa tela de proposta. Se se já não for essas, ele vai paraa hub.  
**Mateus Alcova:** Sim. Eh, é só esse detalhe que a gente vai ter que se atentar. Eu não vou entrar muito em detalhes mais técnicos, mas só se eu tentar isso.  
**Renato Filippelli:** Bom,  
**Mateus Alcova:** M.  
**Renato Filippelli:** o que eu queria sugerir aqui é a gente ver também é o o response da PID da Low Application Steps aí no Guini. Você consegue? Eu vou mandar um link fácil para você só sobre pera aí. Porque o que a gente conversou aqui, o, né, que eu falei com o é só etapa de usuário, tal para ficar mais visível. Eh, seria isso aqui, ó.  
**Vinicius Rodrigues:** Pode ser qualquer láp.  
**Renato Filippelli:** Pode. Eu ia pegar mais o API e response mesmo. Essa aqui, ó, mandei aí. Mas pode ser um na prática, não tem problema.  
**Vinicius Rodrigues:** Ah.  
**Renato Filippelli:** Mas basicamente as opções que a gente vai mostrar na hubo com a lapid no sobre recurso steps. Essa aí tem que ter alguma de usuário aí é o execution execution type,  
   
 

### 00:11:19

   
**Vinicius Rodrigues:** aqui aqui.  
**Renato Filippelli:** né?  
**Vinicius Rodrigues:** Vamos ver se a gente encontra alguma aqui. Eh, proposal choice execution type. É custom.  
**Renato Filippelli:** Boa. Talvez a gente precise só criar nesse end point a possibilidade de fazer um filtro por execution  
**Vinicius Rodrigues:** Exato.  
**Renato Filippelli:** type, né, para não não sei se e entendo que faça sentido já ter um filtro direto no back end pra gente filtrar isso. Que que você acha?  
**Aurelio Saraiva:** Ah, sim,  
**Renato Filippelli:** Or,  
**Aurelio Saraiva:** com certeza. Mas a gente não tem Zotype já  
**Renato Filippelli:** já tem o campo, só não sei se tem o filtro.  
**Aurelio Saraiva:** não a gente não tem o filtro, acho  
**Renato Filippelli:** Tenta aí, Vini.  
**Aurelio Saraiva:** aí.  
**Renato Filippelli:** Interrogação execution type customer  
**Tatiana Nogueira:** Ô, gente, a Clod fez aqui um protótipo. Vocês se quiserem eu posso mostrar.  
**Vinicius Rodrigues:** Hum. Aparentemente não. Se eu escrevi certo,  
**Aurelio Saraiva:** Não,  
**Vinicius Rodrigues:** execution type.  
**Aurelio Saraiva:** né?  
**Vinicius Rodrigues:** É,  
**Aurelio Saraiva:** Não, não é só eu achei que tinha,  
   
 

### 00:12:21

   
**Vinicius Rodrigues:** aparentemente não.  
**Aurelio Saraiva:** tá? Mas é, se não apareceu não tem,  
**Vinicius Rodrigues:** Boa.  
**Aurelio Saraiva:** tá? Mas assim,  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** acho que assim, pode criar, a gente poderia estar criando aí quantos filtros a gente achar necessário, tá?  
**Renato Filippelli:** Boa. Aí pensando em você quer trazer,  
**Vinicius Rodrigues:** Perfeito.  
**Renato Filippelli:** Tati, o que você comentou aí? Eu deixa,  
**Tatiana Nogueira:** Como vocês acharam melhor.  
**Renato Filippelli:** deixa só estressar mais um os cenários aqui.  
**Tatiana Nogueira:** Uhum. Yeah.  
**Renato Filippelli:** Eh, volta no Figma, Vini, por favor.  
**Vinicius Rodrigues:** Boa. Conseguem ver já? Boa.  
**Renato Filippelli:** Tá aí, vamos dizer assim, eh, biometria deu alguma falha no step de eh  
**Vinicius Rodrigues:** Foi.  
**Renato Filippelli:** no processo, na política de validação de biometria, né? Não, a gente não tem isso. Quando que vai ser direcionado uma possibilidade de ter uma nova biometria? Em algum momento a gente vai ter que ter uma regra de negócio para fazer isso, né?  
   
 

### 00:13:22

   
**Renato Filippelli:** Eh, mas ele para pra visão de hub isso seria uma tapa de usuário. Então, acho que a gente pode por hora, eh, não pensar nessa nesse fluxo, mas todos que tiverem refluxos ou alguma ação que o usuário vai precisar fazer, a gente precisa no orquestrador conseguir identificar eh e deixar a regra de negócio lá, né, para criar essas etapas de usuário subsequentes.  
**Aurelio Saraiva:** Isso. O orquestrador ele vai ter que dado alguma decisão, tá? De algum em algum ponto que pode ser de de várias formas, tá? Eh, ele vai criar uma step de usuário, tá? Eh, e aí essa essa tela aqui, ela só vai ela vai listar todas as steps de usuários,  
**Renato Filippelli:** О.  
**Aurelio Saraiva:** todas as pera aí, vamos lá. Todas as últimas step usuário, tá? E o status dela. Por quê, né? Porque eu posso ter, eu posso, vamos supor, duas documentoscopia, tá? Faz sentido eu mostrar o resultado da primeira? Não quero mostrar só o seg o status da segunda, se ela foi concluída ou ela tá pendente ou rejeitada, né?  
   
 

### 00:14:33

   
**Aurelio Saraiva:** Então, inclusive, acho que esse esse eu acho que tem um filtro lá, tá? Retorna só a última o último o último step do mesmo  
**Vinicius Rodrigues:** Угу.  
**Aurelio Saraiva:** tipo, né? Então, só para assim e e daria para e daria para testar isso aqui independente do orquestrador, né? Assim, basta criar uma step e deveria estar listando aí, né?  
**Renato Filippelli:** Boa. Beleza. Eu acho que é o que a gente tinha conversado. Tem mais algum ponto que não comentamos aqui?  
**Mateus Alcova:** Eh, tem sim. Sobre o Wner dessa dessa tela daí, Orélio,  
**Tatiana Nogueira:** Bom,  
**Mateus Alcova:** a gente comentou de tipo ser agente mesmo, só que já criar uma tela genérica para outros produtos, sabe? Ela tem que pegar qual o produto que você quer aí validar a huber redirecionar pros pros o pros links dos widgets finais, né? Eh, porque, por exemplo, cada lead formar os seus widgs e suas rotas, né? Então, ao clicar ali para resolver a pendência, a gente teria que saber qual o produto que é e qual link deve abrir o widget,  
**Vinicius Rodrigues:** M.  
   
 

### 00:15:43

   
**Mateus Alcova:** né? Eh, então é uma regra de negócio que seria dentro da hub,  
**Aurelio Saraiva:** Tá.  
**Mateus Alcova:** tá? É isso que a gente pensou. Ou também a gente pode estressar isso, mas tipo, a gente cria um componente reutilizável no mono e os produtos implementam entre si,  
**Aurelio Saraiva:** Угуm.  
**Mateus Alcova:** as suas regras um pouco espalhadas ali, mas lembrando que é olhando sempre paraa lap, né? O back end seria reutilizável, mas o front só a template da tela.  
**Tatiana Nogueira:** É,  
**Aurelio Saraiva:** Eh,  
**Tatiana Nogueira:** ô Aurélio,  
**Aurelio Saraiva:** quer falar aí? Depois eu  
**Tatiana Nogueira:** eu não sei. É rápido, só já te passo a palavra. Eu não sei se vai dar sentido isso ficar com CJ e tudo ou realmente fica com a gente,  
**Aurelio Saraiva:** falo.  
**Tatiana Nogueira:** porque como é algo para outras, né, mais agnóstico,  
**Renato Filippelli:** Sì.  
**Tatiana Nogueira:** nem agnóstico que é a palavra, eh, mas que envolve todas as as outras squad core components, fiquei  
**Aurelio Saraiva:** É,  
**Tatiana Nogueira:** pensando.  
**Aurelio Saraiva:** jeito usa ele é para ferramentas internas, né?  
   
 

### 00:16:33

   
**Aurelio Saraiva:** Não para não pro cliente final. Então tem essa distinção,  
**Tatiana Nogueira:** Tá bom. Então é pra gente mesmo.  
**Aurelio Saraiva:** tá? Eh, a dúvida, a gente tem alguma intenção de usar a huba, além de autoact por enquanto consignada, por exemplo, que não tá usando nova estrutura?  
**Tatiana Nogueira:** Home vai precisar isso.  
**Aurelio Saraiva:** Não, mas a homect é na nova esteira, né?  
**Tatiana Nogueira:** Não estira.  
**Aurelio Saraiva:** Mas alguma vai usar na integração na antiga, tipo consignado. Eu vou est lá. Tem alguma  
**Renato Filippelli:** О.  
**Aurelio Saraiva:** projeção.  
**Tatiana Nogueira:** Bom, a gente não tem falado nada de eu tenho papo amanhã com a Malu, tá?  
**Aurelio Saraiva:** Uhum.  
**Tatiana Nogueira:** Mas eh eu acho que uma hora a gente vai esbarrar e conseguir nada.  
**Aurelio Saraiva:** Tá.  
**Tatiana Nogueira:** Sim.  
**Aurelio Saraiva:** Ah, pensando só no na forma de de abordar isso aqui, né? Porque no geral,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** né? Eh, que o Mateus comentou ali, né? Eh, o componente devia ser construido genérico, né, independente de produto, né?  
   
 

### 00:17:32

   
**Aurelio Saraiva:** Eh, se eu tô usando o custom Journey Web, né, que é onde a gente vai centralizar ali inclusive outro produto. Depois, eh, no final eu tenho o mesmo PF para todos para todos os as step. Pf é o mesmo, né, independente da da step, né? biometria deveria ser o mesmo nomenclatura,  
**Vinicius Rodrigues:** Угу.  
**Aurelio Saraiva:** tanto para auto quanto para ROM, né? Talvez mude ali talvez um um fragmento do PEF que fala qual o produto, né? Mas no geral PEF é o mesmo, não é,  
**Mateus Alcova:** Eu acho que não,  
**Aurelio Saraiva:** Mateus?  
**Mateus Alcova:** eh, o PEF, tipo, ele é muito específico para produto. Por exemplo, vou dar um exemplo, tá? Eh,  
**Aurelio Saraiva:** Uhum.  
**Mateus Alcova:** biometria. Nossa, eu esqueci o link nosso aqui. Eu já vou pegar o final, mas eh tudo que é empréstimo barra autoequity,  
**Aurelio Saraiva:** Угу.  
**Mateus Alcova:** ele é referenciado a first lon aqui dentro de autoe equity, sabe? Eu criei essa, tipo assim, é deploy isolado por aplicação, né?  
   
 

### 00:18:34

   
**Mateus Alcova:** Então ele faz um proxy reverso para esse link aí. Então barra impression/uto equity linca com for low. Eh, como cada produto vai ter o seu controlador de widgets, né, de fluxo ali, eh, a ideia é que ele tenha tenha um novo link para biometria, assim, um link específico pro produto, porque eh isso é bom paraa rastreabilidade no data doog, né, e tudo  
**Aurelio Saraiva:** Ah, não. Mas aí eu tenho só,  
**Mateus Alcova:** mais.  
**Aurelio Saraiva:** mas eu tenho só um eh o PEF, uma um pedaço do PEF eh que muda pro produto dinâmico,  
**Mateus Alcova:** Dinâmico,  
**Aurelio Saraiva:** né? Eu tenho,  
**Mateus Alcova:** isso é isso que eu quero dizer.  
**Aurelio Saraiva:** tipo, eu tenho autoe inform, ou seja, pelo tipo, teoricamente pelo tipo do produto que eu tô exibindo,  
**Mateus Alcova:** Eh  
**Aurelio Saraiva:** eu deveria ser capaz de direcionar o pro widget certo, independente da, sabe, ele ele ele acaba se tornando genérico,  
**Mateus Alcova:** entendi seu ponto,  
**Aurelio Saraiva:** né?  
**Mateus Alcova:** tipo, ah, sim. É, mas eu tenho que especificar um pouco ainda, sabe?  
   
 

### 00:19:33

   
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** Não é isso,  
**Mateus Alcova:** que eu vou mandar uma referência do Aham.  
**Aurelio Saraiva:** mas você vai construir os link, né, com base no produto, né? Porque assim, quando você bater, né, no BFP, né, para construir esse componente aqui, né, ele vai, ele pode trazer tanto as tarefas quanto o tipo de produto que eu tô usando, ser auto ser home, né?  
**Mateus Alcova:** Sim, concordo.  
**Aurelio Saraiva:** E aí com base nisso aí o frontend conseguiria direcionar qual que é para onde que vai cada  
**Mateus Alcova:** Aham.  
**Aurelio Saraiva:** componente, né? Poderia ser uma opção, né?  
**Vinicius Rodrigues:** Além além do da BU, né, auto home, ainda tem a granularidade do produto dentro da BU, né, que é pode ser forow, anopap, reestruturação, como e  
**Aurelio Saraiva:** Aí, mas o a URL deveria ser a mesma, independente do tipo de operação, tá? Autoe autoect,  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** assim, a gente não vai ter uma ORL de top,  
**Vinicius Rodrigues:** Certo.  
**Aurelio Saraiva:** não é? Autoe inclusive é um bom ponto, tá gente?  
   
 

### 00:20:22

   
**Mateus Alcova:** Nossa,  
**Aurelio Saraiva:** Se na no ponto ali no ponto ali envolvendo ali a nova esteira de a o novo processo de  
**Mateus Alcova:** cara. Nossa.  
**Aurelio Saraiva:** top, cara, a URL é a mesma, não muda independente se é alteração de investimento, topup, primeiro top, cartão de crédito, não importa o que tem dentro da operação, a ORL é a mesma para operação inteira,  
**Mateus Alcova:** Pô,  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** aí você me quebra assim, ó, pela no meio, cara. Ah,  
**Aurelio Saraiva:** Ah, desculpa aí, desculpa aí, cara. Mas é é porque senão a gente começa a ter eh,  
**Mateus Alcova:** prendi.  
**Aurelio Saraiva:** cara, aí eu vou ter duas jornadas diferentes e eu não quero ter duas jornadas. Essa jornada tem que ser orquestrada pelo orquestrador, né, e não pelo e não não pelo PEF, né?  
**Mateus Alcova:** Ah, entendi.  
**Vinicius Rodrigues:** Mas aí para pr paraa maior parte desses links reaproveitáveis em to em toda a ABU,  
**Mateus Alcova:** Ah.  
**Vinicius Rodrigues:** ele sempre vai estar acompanhado da LP ali, porque que se num em um PF que não tem a LAP, o sistema tem que se autoresolver, né, para tentar entender se se trata de um first low, se se trata de um top, não sei se vai ter cenários que um pode ter o mesmo pro usuário que tá logado, tipo um o mesmo usuário tá com com oferta de top e com o lead de first low.  
   
 

### 00:21:36

   
**Aurelio Saraiva:** do mesmo produto,  
**Vinicius Rodrigues:** Não sei se isso é possível.  
**Aurelio Saraiva:** isso não acontece. Então, sempre vai ter a LAP, tá? A LAP sempre tem que tá na URL.  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** Ou ou vai tá na URL, tá? Ou ela ou a gente vai inferir ela pelo pelo token do usuário logado, né? Eh, hoje como é que tá na nossa do first long? Quando eu chego na etapa depois é mais avançado?  
**Mateus Alcova:** Sempre tá láp no final. Se eu peguei a conversa, eu dei uma bugada aqui.  
**Aurelio Saraiva:** Sempre tem láp, né? Sempre vai ter a lap na URL,  
**Mateus Alcova:** Láp sempre tem lá.  
**Aurelio Saraiva:** né? É, então, é, então, então aí que tá, eh, de acordo com a Láp ali vai se resolver o que que ele deveria fazer em alteração,  
**Vinicius Rodrigues:** Então isso vira uma premissa, né,  
**Aurelio Saraiva:** tá?  
**Vinicius Rodrigues:** que diz que a LAP tem que tá sempre acompanhado ali no PEF, porque na ausência da Lápis, o sistema teria que se autorresolver, né, buscar entender qual que é a a o o o lead para aquele  
   
 

### 00:22:25

   
**Aurelio Saraiva:** Eh,  
**Vinicius Rodrigues:** usuário.  
**Aurelio Saraiva:** sim, sim,  
**Renato Filippelli:** Hoje a gente tem o redirecionamento.  
**Aurelio Saraiva:** cara. É a LAP. A LAP é a base, a base é a base da qualquer proposta,  
**Renato Filippelli:** Então,  
**Aurelio Saraiva:** tá? Então não é BPL.  
**Vinicius Rodrigues:** Uhum.  
**Aurelio Saraiva:** No caso é que lá em consegu nada a gente usou BPL. Em alto a gente deve ter, existe lá o antigo, né, o lead e o lead ID, application ID, tem vários aí, né? Cada produto criou um dela, por isso que é padronizar com a LAP, né?  
**Vinicius Rodrigues:** Так.  
**Mateus Alcova:** Ah,  
**Renato Filippelli:** É que assim, hoje a gente tem um redirecionamento, né? Aí ele pega a lap. Então, querendo ou não, acho que para cada processo vai acabar existindo esse redirecionamento, mas cada um vai direcionar paraa mesop e e vai trazer a lápis caso o processo não nasça com lapa, né? caso seja um redirecionamento de comunicação ali.  
**Mateus Alcova:** Aham. Orélio, eh depois, cara, podemos estressar mais essa questão do link ser único aí, porque eh eu já eu tive uma reunião mais cedo com o Marcelo, que ele já tá também tá puxando as questões do top lá, né?  
   
 

### 00:23:24

   
**Mateus Alcova:** E a gente tava falando direcionamento e tal e eu indiquei para ele criar um link único para pra aplicação de  
**Aurelio Saraiva:** Uhum.  
**Mateus Alcova:** stop.  
**Aurelio Saraiva:** Não,  
**Mateus Alcova:** Eu não sabia dessa  
**Aurelio Saraiva:** cara, a gente vai ter a gente vai ter 10 operações de diferente,  
**Mateus Alcova:** questão.  
**Aurelio Saraiva:** cara. Tem 10 operações. Imagina só, eu vou ter que criar 10 link diferente, sabe?  
**Mateus Alcova:** Entendi.  
**Aurelio Saraiva:** Ou seja, toda vez que eu colocar toda vez que eu colocar um link novo,  
**Mateus Alcova:** Manejar um  
**Aurelio Saraiva:** uma operação nova, eu vou ter que criar um um link novo,  
**Mateus Alcova:** link ali,  
**Aurelio Saraiva:** sabe? Porque assim,  
**Mateus Alcova:** né?  
**Aurelio Saraiva:** eu tenho topup, topup com aditivo, topup sem aditivo, eu tenho alteração de vencimento, eu tenho pula parcela, eu tenho várias operações de reestruturação que posso tá fazendo, tá?  
**Mateus Alcova:** Mas você Ah,  
**Aurelio Saraiva:** Então eh,  
**Mateus Alcova:** não acabei. Desculpa.  
**Aurelio Saraiva:** então não, e aí e aí acontece, né?  
   
 

### 00:24:05

   
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** Eh eh se eu começo a fragmentar isso, eu começo a gerar uma série de problemas, tá?  
**Mateus Alcova:** entendi. Eh, mas mesmo tendo um link único, você vê como deploy isolado, certo? Ele gerando um link ali do Cloud Flare Workers e único para cada mesmo deploy  
**Aurelio Saraiva:** mesmo ao deploy, cara. Cara, é, é, cara, é exatamente o mesmo leform,  
**Mateus Alcova:** ainda.  
**Aurelio Saraiva:** tanto para top quanto para first low, não muda,  
**Mateus Alcova:** Tá,  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** tá bom.  
**Aurelio Saraiva:** Então, eh, eh, a,  
**Mateus Alcova:** Beleza.  
**Aurelio Saraiva:** o custom journey web ali, cara, ele tá ele vai renderizando conforme o que a LAP tá retornando, sabe? Láp diz biometria, é biometria. Saláp diz reestruturação, é reestruturação. Salap diz eh dados bancários, né? Mostra dados bancários. E por isso que assim essa jornada é independente do produto, sabe? Customer Journey Web, cara, não precisava nem conhecer qual o tipo de operação.  
   
 

### 00:24:59

   
**Aurelio Saraiva:** Ela recebe a estímulo da LAP o que que ela deveria tá tá fazendo, né? Por isso que aí que tá é que por enquanto a gente acabou fazendo o customer journey web e específico para autoeting, né? Eh,  
**Mateus Alcova:** Aha.  
**Aurelio Saraiva:** por pra gente não saber, tá? Mas é detalhe como é que vai funcionar. Mas teoricamente eu poderia ter uma única aplicação CM jour Journey Web para autoecit e para homect e consegue nada. Poderia ser a mesma, só que eh a gente só não foi por esse caminho de ser a mesma porque eh a gente entendeu que seria arriscado demais por produto, né?  
**Mateus Alcova:** Sim. É,  
**Aurelio Saraiva:** É nesse momento,  
**Mateus Alcova:** então o que eu o que eu entendi é o que a gente tá  
**Aurelio Saraiva:** mas por variação de operação a gente segue a mesma  
**Mateus Alcova:** estressando é a variação de operação eh de subfluxos do mesmo produto,  
**Aurelio Saraiva:** aplicação.  
**Mateus Alcova:** né? Por exemplo, eh autoecity, tem top, tem tudo que você falou aí que eu não conheço os outros fluxos mais a fundo. V manja para caramba aí, né?  
   
 

### 00:25:51

   
**Aurelio Saraiva:** Uhum.  
**Mateus Alcova:** Mas eh, cara, bom saber assim. Caraca,  
**Aurelio Saraiva:** Não, cara. É aí que tá.  
**Mateus Alcova:** vou chamar o cara.  
**Aurelio Saraiva:** É que é que é bem mais é aí que tá fazer o top, cara. É bem mais simples do que a gente fazer top. Deveria ser eu colocar no customer journal web um novo componente de reestruturação, né, ou de proposta e configurar no orquestrador. No final e eu tenho biometria, tenho documento de copia, tá tudo funcionando lá. O PF é igual para todo mundo,  
**Mateus Alcova:** Entendi.  
**Aurelio Saraiva:** né? E rastreabilidade, tá?  
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** E rastrabilidade da do tipo de operação é responsabilidade do segment e cara de outras operações, né?  
**Mateus Alcova:** é, eu pensei em isolar por questões de time, né? São outras pessoas trabalhando lá e tal, mas a gente tem o a gente pode trabalhar depois a gente pode estressar isso, tá? A gente tá roubando, mas pode trabalhar com os packages,  
**Aurelio Saraiva:** Uhum.  
**Mateus Alcova:** né, de acordo com cada um com seu time ali e uma aplicação centralizadora, né, tipo auto equity, como é hoje,  
   
 

### 00:26:48

   
**Aurelio Saraiva:** É, é que no final, é que no final vai ser vai ser isso,  
**Mateus Alcova:** entendeu?  
**Aurelio Saraiva:** tá, Mateus? A gente vai, eh, por exemplo, Custom Journey Web, ele vai ficar com um único time como se fosse auto autoecket, cara. é autoect, então ele é responsável por customer e no caso customer jud web autoecity, né? Ou seja, eu tenho time, uma BU dedicada nele e aí eu tenho os times que são responsáveis pelos componentes.  
**Mateus Alcova:** Sim.  
**Aurelio Saraiva:** Eh, então eu vou ter o time lá do Marcelo que ele vai responsável somente por aquele componente de proposalo, mais nada, né?  
**Mateus Alcova:** Ah, tá,  
**Aurelio Saraiva:** Ele é responsável por responsável por aquilo.  
**Mateus Alcova:** entendi.  
**Aurelio Saraiva:** Agora isso,  
**Mateus Alcova:** Pelo Aham.  
**Aurelio Saraiva:** Widget, mas agora todo o resto ali assim é autoect,  
**Mateus Alcova:** Ah, não tava claro para mim, cara.  
**Aurelio Saraiva:** tá?  
**Mateus Alcova:** Para mim ele ser o do Top com uma aplicação isolada.  
**Aurelio Saraiva:** Não, não. Só só aquele pedacinho ali, né? Claro,  
**Mateus Alcova:** Ah.  
   
 

### 00:27:38

   
**Aurelio Saraiva:** ele eles têm influência sobre o fluxo no orquestrador, né? Eles podem falar o seguinte: "Ah, agora pro top de vencimento eu não quero que peça documentoscopia". Aí beleza, tem que alinhar ali com o time de orquestração, né? Ou eles vão lá, faz o inerância para não ter para não ter agora mais documentoscopia como uma etapa do fluxo, né? Tá. Não, sa tranquilo. Eu sabia que talvez ia rolar essa essa confusão aí a partir do momento que a gente começasse a colocar mais. Acho que é legal a gente ter mais conversar.  
**Mateus Alcova:** Eh,  
**Aurelio Saraiva:** Só que eu não sabia que tava tão longe de subir uma nova  
**Mateus Alcova:** a gente precisa aliar. É, o Marcelo já tá passando pro time dele já.  
**Aurelio Saraiva:** aplicação.  
**Mateus Alcova:** Vou ter que chamar urgente ele para trocar uma ideia.  
**Aurelio Saraiva:** Não, beleza. Qualquer qualquer coisa me chama, tá? Aí a gente alinha tudo. Aí a gente evita ter que você fazer uma reunião, depois tem que fazer uma outra.  
   
 

### 00:28:30

   
**Tatiana Nogueira:** Vocês querem dar uma olhadinha no protótipo rapidinho aqui?  
**Mateus Alcova:** Por favor,  
**Tatiana Nogueira:** Acho que é só para ter um norte, tá? Tipo,  
**Mateus Alcova:** Tati.  
**Tatiana Nogueira:** segue o o que o Raul desenhou ali, mas é só pra gente a nível de feature, vai, digamos assim. Eh, eu posso dar um zoom? É que aqui se eu der o zoom vocês não vão ver tudo, mas aqui ele colocou a o resumo aqui. Sua solicitação está pronta para começar. Então, esse é o primeiro cenário que ele eh não fez nada. Então, tipo, tá aqui documentoscopia aguardando sua ação e os demais lá como pendente, biometria, dados adicionais, chave Pix e contrato. Eh, não precisaria, acho que esses labelzinhos aqui, né? Segue que eu quis dizer, é, segue o layout lá do Raul, não precisa ser desse jeito, segue aquele layout do Raul também. Eh, aí, por exemplo, se ele concluiu uma etapa, aparece aqui como concluída, a próxima aguardando e os demais pendentes e aí aquele e aqui muda para em andamento, né?  
**Renato Filippelli:** Boa. É só eh,  
**Tatiana Nogueira:** Eh,  
**Renato Filippelli:** na verdade todos ficariam aguardando a ação, né?  
   
 

### 00:29:34

   
**Renato Filippelli:** É só é só isso que é diferente.  
**Tatiana Nogueira:** qual que ficará?  
**Renato Filippelli:** Todas essas não.  
**Tatiana Nogueira:** Mas esse aqui ele já fez.  
**Renato Filippelli:** Beleza.  
**Tatiana Nogueira:** Hum.  
**Renato Filippelli:** As próximas que tá pendente, né?  
**Tatiana Nogueira:** Pode ser. Pode ser.  
**Renato Filippelli:** É aqui são etapas eh que o usuário pode selecionar,  
**Tatiana Nogueira:** Uhum.  
**Renato Filippelli:** né?  
**Tatiana Nogueira:** Sim.  
**Renato Filippelli:** Hoje tá assim no orquestrador,  
**Tatiana Nogueira:** Melhor.  
**Renato Filippelli:** por  
**Tatiana Nogueira:** Tá bom. Pode ser sim.  
**Renato Filippelli:** exemplo.  
**Tatiana Nogueira:** Porque daí até pensando em depois a gente querer deixar habilitado pro cliente fazer na ordem que ele entende que é melhor, né? Eh, fica fica melhor desse jeito que você falou.  
**Renato Filippelli:** Uhum.  
**Tatiana Nogueira:** E aqui ele pôs duas concluídas, três concluídas e tudo pronto. Eh, deixa eu ver se tem ação. Ah, tá bom. Quando você clica aqui, ele tá com uma descrição. Para validar sua identidade, vocês precisam tal. Não sei se o como é que o Raul colocou aqui quando tem alguma ação. Eh, acho que isso é mais pro refluxo, né?  
   
 

### 00:30:20

   
**Tatiana Nogueira:** Acho que não precisa se preocupar com isso para essa primeira entrega de status, porque no próprio componente vai tá lá explicando o que precisa ser  
**Vinicius Rodrigues:** No, no, no, no, só para eh reagir a isso.  
**Tatiana Nogueira:** feito.  
**Vinicius Rodrigues:** A ideia do Raul é que quando a gente tiver um refluxo, antes da gente ir pro ID, que vai resolver isso, a gente vai plantar a intermediária que vai explicar o que o que aconteceu,  
**Tatiana Nogueira:** A gente explica.  
**Vinicius Rodrigues:** pô, tu documento ultrapassa a data que limite,  
**Tatiana Nogueira:** É isso aí.  
**Vinicius Rodrigues:** coisa do tipo,  
**Tatiana Nogueira:** É isso aí.  
**Vinicius Rodrigues:** tá?  
**Tatiana Nogueira:** Aí ele colocou também aqui um botão de continuar. Então, tipo, para ele continuar da onde ele parou, eh, ficaria aqui em cima, né, o status, a solicitação em andamento. Quando ele clicasse em continuar, ao invés de aparecer isso, jogaria ele pro componente para ele fazer ali onde ele parou. Mas acho que é essa a ideia, só para não sei se tangibilizar um pouquinho melhor para para vocês. Vamos refinar essa primeira, então tecnicamente essa primeira entrega de valor. Vocês têm a história do giro aqui ou Ah, depois com a gravação dá para pedir para ele quebrar, né?  
   
 

### 00:31:25

   
**Tatiana Nogueira:** Criar. Mateus tem até um promptinho já. M. Como vocês costumam fazer, vocês abrem o miro aí. M.  
**Mateus Alcova:** É, seria uma cerimônia nova assim, né, pra gente fazer isso. É um votar ou separar em tarefas mesmo?  
**Vinicius Rodrigues:** Acho que primeiro a gente também vai discutir assim, né? eh o funcionamento básico integrações.  
**Mateus Alcova:** É.  
**Vinicius Rodrigues:** Qual conhece o backend que vai responder a isso? Eu não sei se você já tem alguma ideia, porque acho que na prática o que o back, o que o talvez o lance tem que fornecer aqui ou o próprio application fornecer é essas steps de usuário, né, que é aquele filtro que a gente combinou de implementar. Vocês vem mais alguma outra coisa que tem no backap.  
**Renato Filippelli:** É CJ web, CJ BFF e LAAP. Lá por conta dos steps.  
**Vinicius Rodrigues:** Uhum.  
**Renato Filippelli:** Não teria o backend não.  
**Vinicius Rodrigues:** Hoje isso é o back o back backend no caso seria o próprio a própria plataforma,  
**Renato Filippelli:** M.  
**Vinicius Rodrigues:** né, do  
**Aurelio Saraiva:** Tá, pera aí.  
**Vinicius Rodrigues:** application.  
**Aurelio Saraiva:** C eh C J web eh acho que não, né?  
   
 

### 00:32:49

   
**Aurelio Saraiva:** Porque assim, pense que aqui eu vou ter um widget, né, hub. Então o próprio componente de widget hub tem seu próprio BFF, que ele mesmo vai consultar essa informação na LAP para se autoresolver. Então o custom journey web, né, ele na verdade ele só tá renderizando, né, eh, o componente, né, e sabe quando mostrar o componente, né, de certa forma, né,  
**Vinicius Rodrigues:** M.  
**Aurelio Saraiva:** mas como o componente em si ele é renderizado, como ele pega as step, isso tá no no idget, né,  
**Vinicius Rodrigues:** Ah, no BFF do Willet, né?  
**Renato Filippelli:** Boa.  
**Aurelio Saraiva:** isso  
**Vinicius Rodrigues:** No CJ Willet. Beleza.  
**Renato Filippelli:** Acho que a gente pode começar pelo menos as histórias técnicas, né? E depois a gente vai aumentando, eh, vai aprofundando nelas. Mas acho que o macro a gente já poderia ir preenchendo ali no giro.  
**Mateus Alcova:** Temos o épico bem descrito ali já. Daí, Tati, se a o Cláudio a atualizou lá.  
**Tatiana Nogueira:** atualizou,  
**Renato Filippelli:** M.  
**Tatiana Nogueira:** né? Quer dizer, o o confluence atualizou, o époco, já tava.  
   
 

### 00:34:09

   
**Mateus Alcova:** Ah, beleza. Mas será que ele precisa de alguma alteração de acordo com que a gente conversou aqui?  
**Tatiana Nogueira:** Eu acho que é as quebras de entrega de valor.  
**Mateus Alcova:** Só só as quebras,  
**Tatiana Nogueira:** Deixa eu pegar. É, deixa eu abrir aqui que daí eu já  
**Mateus Alcova:** né?  
**Renato Filippelli:** M.  
**Tatiana Nogueira:** faço.  
**Mateus Alcova:** A gente pode se basear nas quebras daí e definir ali daí.  
**Tatiana Nogueira:** É, no confluência eu coloquei as quebras, mas basicamente, tipo, eu quebrei em duas assim, deixa eu mandar aqui, em duas com subitens, né? Eu acho que a primeira é estáus da proposta e o outro é refluxo. Só que nas duas vão ter as quebras do que é perfil ouro e do que são outros perfis ali. Coloquei assim para ficar mais simples. Aqui então o que a gente faria agora seria esse status da proposta. Etapas para perfil ouro. Deixa eu abrir o épico agora.  
**Vinicius Rodrigues:** Nossa, não sei se é na internet. Eu sei o o gira que tá lento aqui, mas tá difícil, hein?  
**Tatiana Nogueira:** O meu abriu aqui. Não, não atualizou para você o confus.  
   
 

### 00:35:16

   
**Vinicius Rodrigues:** Não, acho que não tá não tá carregando aqui.  
**Tatiana Nogueira:** Ah, tá bom. que eu fiz agora no meio da reunião.  
**Vinicius Rodrigues:** É.  
**Tatiana Nogueira:** M. M.  
**Vinicius Rodrigues:** Str M. É, não carrega não, hein? Que estranho. O teu tá funcionando normal aí, né? Tati tá abrindo o épico normalmente.  
**Renato Filippelli:** Ja.  
**Tatiana Nogueira:** quer que eu compartilhe aqui,  
**Vinicius Rodrigues:** Eu acho que por favor.  
**Tatiana Nogueira:** tá? aparecendo para vocês.  
**Vinicius Rodrigues:** Oi. M.  
**Tatiana Nogueira:** Eh, aqui tem a minha inscrição. Daí deixa eu ver onde eu posso colocar as quebras de entrega do valor. Ah, pode ser aqui fora do escopo. Escopo do eco. Vou colocar dentro do escopo do quebras e entrega de valor. E aí eu coloco passar aqui. Pera aí.  
**Aurelio Saraiva:** M.  
**Tatiana Nogueira:** perfil ouro tem mais depois entra reflu a odei quando isso acontece ele não vai deixar eu fazer a que esse Pronto. Bom, vocês querem passar pela descrição? Acho que a gente estressou bastante, mas vou passar rapidinho.  
   
 

### 00:37:59

   
**Tatiana Nogueira:** Aqui tem ops. Eh, criar a nova hub para centralizar a jornada do lead numa única página, sabendo os status, eh, e habilitar tratamento de refluxo. Aí, substitui o retorno direto à última página visitada por uma experiência consolidada que dá a lei de visibilidade completa do do progresso da contratação. Então, ao invés dele voltar de onde parou, ele ele é direcionado primeiro paraa hub para ele saber eh ali o resumo e de lá ele é redirecionado para onde ele parou. A gente quer que seja um ponto de retorno padrão para voltar à esteira, fique claro o status da etapa, eh direcione paraa próxima ação e suporte ao serviço para tratamento de refluxo. Contexto, eh, tá dentro da modernização da arquitetura. É a peça central que conecta a esteira sequencial nova ao tratamento de refluxo, permitindo que le navegue pela jornada com autonomia. atual, quando ele abandona a esteira, ele retorna ao site é direcionado para onde parou. Não tem essa visão consolidada do progresso, o refluxo ele não consegue tratar. Então, refluxo depende de fluxo orientado pelo sistema ao atendimento sem alto serviço clara para navegação. Aqui na verdade é mais que isso. Atualmente ele tá indo para FBEC, né?  
   
 

### 00:39:28

   
**Tatiana Nogueira:** É, é direcionado para callback. Eh, a próximação a ser tomada nem sempre é explicada. Problemas. O lead não tem contexto, não tem uma tela mãe, o refluxo não tem eh um caminho claro, difícil de identificar as etapas. E aqui é exatamente oposto, né? Eh, ele tem essa tela, tá repetitivo, né? A próximação tem next best action guiando para o passo seguinte. No caso de refluxo,  
**Renato Filippelli:** Ja.  
**Tatiana Nogueira:** ele vai saber qual que é esse refluxo, vai poder ser direcionado pro componente. Eh, aí tem os status aqui que ele tinha colocado, não sei se mudou algum deles. Tá aguardando sua ação em análise validado, não aprovado. Eh, e não aprovado quando é mais de um e disponível em breve. Pode falar, Mateus.  
**Mateus Alcova:** Acho que vai ter eh, Tati, desculpa, eh vai ter mais um eh caso aí que é a questão de ele tá no na tela de oferta, recebeu o 401 ali, ficou muito tempo ali, né? E aí ele não pode ir paraa hub. Então acho que aquele ao retornar um site ele tem que ter essas quebras, né?  
   
 

### 00:40:48

   
**Mateus Alcova:** Tipo, ao,  
**Tatiana Nogueira:** Kbra.  
**Mateus Alcova:** a, tipo, dá um enter ali ao retornar ao site. Eh, aí vai ter duas quebras. Ao retornar ao site, vírgula, aí você dá um enter, a gente vai ter duas possíveis quebras, né? caso o usuário esteja na tela de até o ATP ainda, eh, não tenha passado, né, por avançado, né, do ATP,  
**Tatiana Nogueira:** M.  
**Mateus Alcova:** ele deve retornaronde ele parou mesmo.  
**Tatiana Nogueira:** Bom, vou colocar continuar retornando  
**Mateus Alcova:** É boa.  
**Tatiana Nogueira:** melhor.  
**Mateus Alcova:** continuar retornar.  
**Tatiana Nogueira:** Eh, quando já tiver passo a avançar. Boa.  
**Mateus Alcova:** Boa. Valeu, T.  
**Tatiana Nogueira:** Obrigada a vocês.  
**Mateus Alcova:** Yeah.  
**Tatiana Nogueira:** Aí aqui eu não lembro se ficaram esses etapas, mas acho que a gente pode revisitar depois quando a gente for tratar refluxo. Ã, e aqui tem o Figma, a escopo do épico, construir a página da hub frontend, mais integrações necessárias, implementação dos seis estados de card descritos no Figma, lógica de next best action para o cenário sem refluxo e com refluxo,  
**Renato Filippelli:** Ja.  
   
 

### 00:42:15

   
**Tatiana Nogueira:** redirecionamento do L para hubo no retorno à esteira, eh, pontos de entrada para serviço de refluxo a partir dos cards. E aí eu coloquei as quebras de entrega de valor. A gente focaria agora nessa a I, sei lá, eh, que que ia falar, eu não sei o escopo do épico. Eu tô pensando aqui eh se ele deixou claro aqui as integrações com o orquestrador. Era essa integrações necessárias. Acho que foi isso que ele colocou, mas acho que eh não só com orquestrador, mas não sei se tem alguma coisa com política. Também acho que é só o orquestrador, né? Mas isso eu estressaria no refinamento. Aí fora do escopo, construção dos fluxos de tratamento de refluxo em si por etapa. Isso é cada componente. Mudanças estruturais na esteira sequencial. Comunicação fora do produto. Ah, isso tem que fazer por fora. Dependência e risco. Definição final dos componentes. Não sei o que é isso. Copia dos estados. né? Análise na APIs, contratos que expõ o status atual de cada etapa e os riscos sincronização, mudança de comportamento no retorno do lead e aí tem os capis, taxa de retomada de jornada pós abandono, taxa de tratamento refluxo, tempo médio, volume de atendimento relacionado relacionado à reflux aqui.  
   
 

### 00:43:45

   
**Tatiana Nogueira:** Não vou tirar esse último porque não tem atendimento do consultor, né? Então, de retomada de jornada após abandono. Tá bom. É, eu acho que outro que poderia ser eh redução de eh ligação para o time de CX com dúvida sobre o status. Não sei se a gente consegue acompanhar isso,  
**Renato Filippelli:** sobre É,  
**Tatiana Nogueira:** mas tudo bem.  
**Renato Filippelli:** então minha dúvida é essa. Como que a gente vai correr atrás dos times para criar esses indicadores se não  
**Tatiana Nogueira:** Deixa comigo.  
**Renato Filippelli:** tiver?  
**Tatiana Nogueira:** Se não der, a gente só risca da lista. Eh, mas isso aqui, deixa eu pensar um pra gente já deixar lá registrado mais tangível, porque eu quero que o cliente eh saiba o status da proposta. Eu não vejo outro caminho sem ser essa redução de ligações, porque assim, outro caminho seria ver que ele tá avançando, então a gente poderia colocar mais lonvertendo ali no funil, né? É que é esse aqui. Taxa de retomada de jornada após abandono. É isso aqui. Acho que esse é importante e fica do nosso lado, né? Esse aqui tem pro médio de É,  
**Renato Filippelli:** Acha de retomada após abandono.  
**Aurelio Saraiva:** Então,  
   
 

### 00:45:06

   
**Tatiana Nogueira:** então aqui tipo o cliente abandonou e aí ele volta,  
**Aurelio Saraiva:** mas a a É,  
**Renato Filippelli:** No.  
**Tatiana Nogueira:** vai cair na hubir,  
**Aurelio Saraiva:** então, mas aqui, gente,  
**Tatiana Nogueira:** entendeu?  
**Aurelio Saraiva:** eu acho que beleza, tem um skip aí, né, que eu acho que é interessante a gente analisar, mas eh talvez o principal aqui é eh qual é  
**Vinicius Rodrigues:** О.  
**Aurelio Saraiva:** quais são as informações em termos de métrica de eventual consigo para gerar essas informações aqui,  
**Tatiana Nogueira:** Угу.  
**Aurelio Saraiva:** né? por exemplo, taxa de de retomada ali da Trique V, provavelmente só os pés de fio resolve às vezes, né? Taxa de tratamento de refluxo ao serviço. A gente tem os step, né, que deveriam resolver isso aí. Então, eh, ali no skipi eu tentaria olhar quais são os eventos que eu preciso para monitorar esta etapa.  
**Tatiana Nogueira:** Eu  
**Aurelio Saraiva:** E não necessariamente eu uso as métricas como uma referência de proxy, né, para eu saber os eventos, mas na verdade eu preciso dos eventos. É isso que precisa ser desenvolvido, né? Esse esse que é o ponto final aqui da da desse item,  
   
 

### 00:46:05

   
**Tatiana Nogueira:** até acrescentei aqui escopo do eco,  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** eventos necessários para monitorar etapas e para régua de comunicação, né? Acho que a gente precisa criar isso também. Boa. Agora com vocês. Tinha isso aqui, tá? Não sei o que que é isso. Implementar componente de visualização de progresso de steps.  
**Mateus Alcova:** Acho que aqueles a aqueles steps mesmo a embaixo em cima do título, né? Acho que ele ele não foi implementado nossa lançamento do Fortil.  
**Tatiana Nogueira:** Vou passo a tela aí para vocês agora.  
**Mateus Alcova:** Beleza. Ja.  
**Vinicius Rodrigues:** Aí, deixa eu tirar uma dúvida. Então, o low application vai retornar as steps ali, então vai vir filtrado, né, por steps de usuário. O o BFF do IDET vai acessar esse recurso, deve aplicar ali mais um filtro para ver quais steps realmente devem ir ali pra timeline. Perfeito. E o resto é front, né, que é a construção do id com com as telas ali com da  
**Mateus Alcova:** É as regras de negócio do front. Eu criaria duas spikes.  
**Vinicius Rodrigues:** timeline.  
**Mateus Alcova:** Você você acha viável, Vini?  
   
 

### 00:47:24

   
**Mateus Alcova:** Eh, e pessoal também. ou spike, um no lado do back end e outro por front para ver todas as mudanças e depois aí sim criaria as histórias,  
**Vinicius Rodrigues:** Du.  
**Tatiana Nogueira:** Acho uma boa.  
**Mateus Alcova:** sabe? Porque seria bom estressar mais  
**Tatiana Nogueira:** É, se tiver alguma história já clara a gente já põe,  
**Mateus Alcova:** isso.  
**Tatiana Nogueira:** mas se não tiver vamos ao de Spike mesmo.  
**Mateus Alcova:** Uhum.  
**Vinicius Rodrigues:** pro BFF acessar aula o application, ele passa por algum alguma libária?  
**Mateus Alcova:** Eh,  
**Vinicius Rodrigues:** Como é hoje?  
**Mateus Alcova:** ah, é o processo de autenticação dos serviços mesmo. Eh,  
**Vinicius Rodrigues:** Não,  
**Mateus Alcova:** basicamente  
**Aurelio Saraiva:** Ah, passa pela gráfic.  
**Vinicius Rodrigues:** eu falo a  
**Mateus Alcova:** usando.  
**Aurelio Saraiva:** Eu acho que esse é o ponto, né? Tipo a do víde tem ter o gráfic lá do grafel platform que,  
**Vinicius Rodrigues:** isso.  
**Mateus Alcova:** Ah, tá.  
**Aurelio Saraiva:** ou seja, a consulta não é uma uma chamada rest, né? usar lib lá que já tem o retorno já,  
**Vinicius Rodrigues:** Ah, bom.  
**Aurelio Saraiva:** né?  
   
 

### 00:48:16

   
**Vinicius Rodrigues:** Então tem que mapear esse esse esse esse recurso de steps lá também, porque hoje hoje a gente já busca steps pelo pelo por esse grapho, né?  
**Mateus Alcova:** Busca, Vini. O controle de fluxo é de acordo com isso, mas pelo que eu entendi, eu bateria também.  
**Vinicius Rodrigues:** Ah.  
**Mateus Alcova:** Ah, tá. Não, não entraria. Qual o backend que você tinha falado? A de Lance, né? Não, eu não olharia para ele, né? Eu viria direto na lap mesmo, certo? Ou não? A gente criaria um É só,  
**Renato Filippelli:** É só lápis.  
**Vinicius Rodrigues:** Isso  
**Mateus Alcova:** certo? Eu queria,  
**Renato Filippelli:** Só lápis.  
**Mateus Alcova:** eu quereria algum recurso novo ali,  
**Vinicius Rodrigues:** só é steps com  
**Mateus Alcova:** algum ou esse é os steps mesmo.  
**Renato Filippelli:** É,  
**Vinicius Rodrigues:** filtro novo,  
**Renato Filippelli:** os steps,  
**Vinicius Rodrigues:** né?  
**Mateus Alcova:** Entendi.  
**Renato Filippelli:** talvez tenha alguma condição ali no graphic pra gente filtrar uma operação  
**Mateus Alcova:** É,  
**Renato Filippelli:** específica.  
**Vinicius Rodrigues:** Uhum.  
**Mateus Alcova:** teria que fazer um ajuste lá e criar uma nova carry para isso também no lado do BFF ali, que abstrai essa essa essa chamada,  
   
 

### 00:49:10

   
**Vinicius Rodrigues:** Hum. Perfeito.  
**Mateus Alcova:** basicamente.  
**Vinicius Rodrigues:** Então, de boa, é, eu tô tô eu tô levantando esses pontos só para ver se precisa de spike mesmo, tá?  
**Mateus Alcova:** tempo.  
**Vinicius Rodrigues:** Eh, porque do lado do fronte já conseguiria descrever o matar, o que basicamente a gente precisaria que bate  
**Mateus Alcova:** É, eu tô achando que é bastante coisa,  
**Vinicius Rodrigues:** prontozinho.  
**Mateus Alcova:** cara. Por isso que eu viri a spike e ver tranquilo assim, eh, ver devagar as coisas mesmo,  
**Vinicius Rodrigues:** Boa,  
**Mateus Alcova:** porque é bastante coisa.  
**Renato Filippelli:** Boa. Não,  
**Vinicius Rodrigues:** boa.  
**Renato Filippelli:** a gente pode fazer assim mesmo.  
**Vinicius Rodrigues:** Acho que é a é spike do front e esses e esses pontos aí do do back, né, da do low application.  
**Mateus Alcova:** Aha.  
**Vinicius Rodrigues:** Aí já pode vir ter como tesque mesmo. Acho que não precisa de spike não.  
**Mateus Alcova:** Mhm.  
**Vinicius Rodrigues:** Boa. Eu posso, vou criando aqui então, tá? Vou criar spike e a e a tesque da  
**Mateus Alcova:** Tá.  
**Vinicius Rodrigues:** Luplication.  
**Mateus Alcova:** E eu tô anotando aqui o que a gente acabou de falar, né?  
   
 

### 00:50:10

   
**Mateus Alcova:** É o Widget novo lá da hub. que o Wner seria a gente mesmo, né?  
**Tatiana Nogueira:** Eu vou indo para fazer uma pausa pra próxima, mas aí eu já puxei o vou bater um papo convitinho ali daquela questão do risco para ver se tem alguma questão, tá pessoal? Mas a princípio vamos seguir apresentando todas as etapas que a gente já tem.  
**Renato Filippelli:** É, nesse momento não não vai aparecer como é tapa só de usuário, tá Tati? Não vai ter eh na V1 não vai  
**Tatiana Nogueira:** Esse.  
**Renato Filippelli:** ter.  
**Tatiana Nogueira:** Mas as outras que tem a etapa de usuário também, né? Vistoria, renda, residência. Qual que não seria de  
**Renato Filippelli:** Então,  
**Tatiana Nogueira:** usuário?  
**Renato Filippelli:** essas são o refluxo que aí tem a mensagem que o consultor ou a política devolveu ali, né,  
**Tatiana Nogueira:** Ah, tá bom,  
**Renato Filippelli:** pra gente informar pro cliente.  
**Tatiana Nogueira:** tá bom. É, acho que seria só a forma de apresentar isso, né?  
**Renato Filippelli:** Eh, o que o Aurélio trouxe é que a gente precisa ter o a normalização, né, um código, talvez, não sei se no motor ou não, no backoffice, sim, dizendo qual que é a pendência ou a rejeição.  
   
 

### 00:51:20

   
**Renato Filippelli:** E o que que a gente vai mostrar no pro cliente,  
**Tatiana Nogueira:** Tá bom, fechado.  
**Renato Filippelli:** né?  
**Tatiana Nogueira:** Eu alinho lá.  
**Aurelio Saraiva:** Tá, esse ponto aí,  
**Tatiana Nogueira:** Eu não  
**Aurelio Saraiva:** ô René, eu acho que vale a gente eh Renan,  
**Renato Filippelli:** Eu entend de  
**Aurelio Saraiva:** Renato, eh, R, eh, a gente abri uma outra discussion, né, pra gente ver como é que a gente armazena esses esses motivos de pendência na Lap,  
**Renato Filippelli:** Reni.  
**Aurelio Saraiva:** né, eh, tipo, como é que a gente estrutura isso, porque isso vai ser usado pelo backoffice também ali, né?  
**Tatiana Nogueira:** É, guarda com nome e responde com  
**Renato Filippelli:** Вот.  
**Aurelio Saraiva:** É,  
**Tatiana Nogueira:** outro.  
**Aurelio Saraiva:** é bem isso. É fraude. Não, tentamos aqui, não conseguimos tentar. Pode validar  
**Tatiana Nogueira:** Exatamente.  
**Aurelio Saraiva:** novamente.  
**Tatiana Nogueira:** Valeu,  
**Renato Filippelli:** Beleza.  
**Tatiana Nogueira:** gente.  
**Vinicius Rodrigues:** Boa, fechou. Vou criar as tescas lá,  
**Tatiana Nogueira:** Bom papo.  
**Vinicius Rodrigues:** tá? já estão criadas. Vou só adicionar a descrição lá e a gente já pode mandar pro backlog.  
   
 

### 00:52:12

   
**Tatiana Nogueira:** Tá bom.  
**Aurelio Saraiva:** Valeu,  
**Tatiana Nogueira:** Tá.  
**Vinicius Rodrigues:** Valeu, gente.  
**Aurelio Saraiva:** gente.  
**Vinicius Rodrigues:** Tem mais.  
**Mateus Alcova:** Valeu, valeu galera, um abraço. Ô Aurélio, eu falei pro Marcelo às 16 agora você consegue daqui 4  
**Aurelio Saraiva:** Vamos ver.  
**Mateus Alcova:** minutos você tem outro.  
**Aurelio Saraiva:** Pode ser sim, rapidinho.  
**Mateus Alcova:** É rapidinho.  
**Aurelio Saraiva:** Não, pode ser.  
**Mateus Alcova:** É beleza.  
**Aurelio Saraiva:** Pode ser. Aham. É, não tem outra.  
**Mateus Alcova:** Fechou.  
**Aurelio Saraiva:** Aqui já é 9 noite, né?  
**Mateus Alcova:** É,  
**Aurelio Saraiva:** Não, mas vamos lá. Eh, vê, vê se ele consegue ver,  
**Mateus Alcova:** eu esqueço disso.  
**Aurelio Saraiva:** será que ele consegue entrar  
**Mateus Alcova:** Ah,  
**Aurelio Saraiva:** aí?  
**Mateus Alcova:** deixa eu ver já quanto antes. Melhor. Deixa.  
**Renato Filippelli:** É 9 da noite. É sacanagem, hein?  
**Mateus Alcova:** É, caraca,  
**Renato Filippelli:** Orangel.  
**Aurelio Saraiva:** 9 da noite para ficar falando de código.  
**Mateus Alcova:** velho.  
**Aurelio Saraiva:** Não, o código  
**Mateus Alcova:** Sim, não dá, né?  
**Aurelio Saraiva:** não.  
**Mateus Alcova:** Seria bom a gente pera aí, deixa eu encerrar aqui.  
   
 

### A transcrição foi encerrada após 00:53:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr