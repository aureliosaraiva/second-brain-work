# ð Anotações  

 12 de jan. de 2026

## Auto & Creditcard

Convidados [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Eduardo Dias](mailto:eduardo.dias@creditas.com) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Auto & Creditcard](https://www.google.com/calendar/event?eid=MW9kM3VybDV1NnN0MTBqc2pwc2ptc2MwcWwgc2VyZ2lvLnRlbGxlc0BjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.1buei4d1upni) [Gravação](https://drive.google.com/file/d/10ZWorA_wcsOUtvPsR-tlQ6vjzLgS_7Wr/view?usp=drive_web) 

  

### Resumo

Marcelo Rodrigues (Marcelinho), Sergio Orugian Scudelari Telles, Rafaela Grochewski e Eduardo Costa discutiram a integração do cartão de crédito no fluxo de *auto equity*, focando no desenho inicial, na obtenção do "perfil ouro" e nos impactos no cadastro e na interface, com Rafaela Grochewski indicando a ausência de um pensamento sobre a interface do cartão em relação ao *auto equity*. A principal preocupação de Marcelo Rodrigues (Marcelinho) e Eduardo Costa foi o potencial aumento da latência da tela de oferta devido à inclusão da análise de crédito para o cartão, enquanto Anderson Goncalves Alves sugeriu otimizar políticas de risco, e Eduardo Costa e Sergio Orugian Scudelari Telles destacaram que o maior risco impeditivo é a necessidade de gerar múltiplos contratos, o que a estrutura atual do *auto equity* não suporta, além de complexidades na implementação de PEP e biometria. Os participantes concordaram que a definição do momento da oferta do cartão—se atrelada à esteira atual ou adiada para depois da tela de oferta—é crucial, exigindo *input* para os decisores sobre os riscos de cada cenário, e que Sergio Orugian Scudelari Telles buscará esclarecer dúvidas com Lu, Gabi e Igor e Eduardo Costa sugeriu a criação de um documento centralizado no Confluence para o projeto.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Desenho Inicial do Cartão de Crédito e Perfil Ouro** Marcelo Rodrigues (Marcelinho) iniciou a discussão sobre o desenho do cartão de crédito, destacando a necessidade de atenção aos pontos de inserção e, de forma macro, ao momento de obtenção do "perfil ouro" para clientes sem garantidor na operação. Eles mencionaram que o perfil ouro se refere aos clientes que serão atendidos nesta primeira rodada ([00:00:00](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.hic0t51ymgcn)). Marcelo Rodrigues (Marcelinho) e Sergio Orugian Scudelari Telles concordaram que era importante alinhar a todos com a solução projetada, possivelmente começando pela interface antes de entrar na estrutura. Rafaela Grochewski, ao entrar na reunião, esclareceu que ainda não havia um pensamento sobre a interface do cartão de crédito em relação ao *auto equity* ([00:01:12](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.dphdeapq6mov)).
  - **Estrutura Visual e Ferramentas** Marcelo Rodrigues (Marcelinho) usou o desenho de Miro de "Crédito Fácil" como base, embora a tela estivesse um pouco diferente das que ele tinha ([00:02:11](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.c7l27dqxuk9k)). Rafaela Grochewski comentou que o visual apresentado parecia ter sido feito no Figma, possivelmente pela Iumira ([00:02:39](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.9pnpmnsqxfvk)). Sergio Orugian Scudelari Telles e Rafaela Grochewski também mencionaram que o Figma existente para o cartão era mais focado na experiência de gestão do cartão e não tinha um fluxo acoplado à jornada de *auto equity* ([00:06:28](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.7xlhwscwqy5q)).
  - **Impacto no Cadastro e Campos Adicionais** Eduardo Costa levantou a preocupação de que a nova funcionalidade de cartão de crédito poderia exigir a inclusão de novos campos no formulário de simulação (o *litform*, com cerca de 15 campos atualmente), o que geraria impacto logo no início do fluxo de *auto equity* ([00:02:39](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.9pnpmnsqxfvk)). Sergio Orugian Scudelari Telles confirmou que o campo de Pessoa Politicamente Exposta (PEP) será necessário, assim como a biometria ([00:03:35](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.4z5da6ackgp)). Marcelo Rodrigues (Marcelinho) acrescentou que a biometria já é realizada no fluxo atual, mas a maneira como as informações se encaixam ainda é uma preocupação ([00:04:32](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.hipjwswjxlm)).
  - **Visão de Produto para** ***Auto Equity*** **e Cartão de Crédito** O contexto de produto foi esclarecido por Sergio Orugian Scudelari Telles, indicando que o objetivo é oferecer o produto de *auto equity* (com desembolso) e também o saldo residual como limite para o cartão de crédito ([00:04:32](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.hipjwswjxlm)). Isso implica que o cliente pode ter duas visões: desembolso e limite. A conversa complicou-se ligeiramente ao considerar a integração da versão atual com a nova versão de *auto equity* ([00:05:24](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.naxbiewtchq6)).
  - **Jornada Atual de** ***Auto Equity*** **e Pontos Críticos** Marcelo Rodrigues (Marcelinho) optou por apresentar a experiência atual de *auto equity* para facilitar o rastreamento das limitações ([00:06:28](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.7xlhwscwqy5q)). A jornada atual, começando pelo formulário (*leador*), inclui perguntas básicas, informações sobre a garantia (veículo) e leva a uma tela de carregamento para análise de crédito ([00:08:08](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.46awz5torwvv)). O principal impacto seria na tela de oferta, que atualmente exibe as condições normais de empréstimo ([00:09:05](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.68rrylou1hpz)).
  - **Críticas ao Tempo de Análise e Latência da Tela de Oferta** O desvio proposto no fluxo do cartão de crédito ocorreria antes da exibição da tela de oferta normal, direcionando para a experiência do cartão após a análise de elegibilidade. Marcelo Rodrigues (Marcelinho) expressou grande preocupação com o aumento da latência da tela de carregamento, onde o cliente espera a análise de crédito, pois já há um alto abandono (*drop*) nessa etapa ([00:10:10](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.rski5xi1jnxp)).
  - **Otimização de Políticas de Crédito** Anderson Goncalves Alves apontou que uma das políticas de risco (*fin risk*), a *enfocar*, tem um *time out* de 30 segundos e sugeriu repensar seu uso neste momento, pois a política poderia rodar em outro estágio ([00:10:10](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.rski5xi1jnxp)). Marcelo Rodrigues (Marcelinho) demonstrou receio em modificar a esteira de análise de crédito, que atualmente envolve quatro políticas (PQ, PAC, Mesa e AC) e pode ser complexa de otimizar, afetando a garantia do valor ([00:11:10](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.u4i8wog4mjph)). Eduardo Costa concordou que a lentidão das políticas é um problema antigo e que, além das quatro políticas de crédito, existe uma de fraude (validação cadastral), podendo chegar a cinco ([00:13:02](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.wlmc70se8l16)).
  - **Impacto do Cartão de Crédito no Tempo de Análise** Eduardo Costa explicou que a demora atual (30 segundos a 1 minuto) leva muitos clientes a desistirem e há receio de que a inclusão da análise para o cartão de crédito exija a consulta de mais fornecedores externos, aumentando ainda mais o tempo. Eles ressaltaram que, se a oferta do cartão for feita junto com a proposta de crédito, a revisão e possível recriação das políticas de crédito se tornam cruciais, o que depende do time de motores ([00:14:19](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.jrl80r73z3pq)).
  - **Alternativas para o Momento da Oferta do Cartão** Rafaela Grochewski questionou se a oferta do cartão precisa realmente ocorrer na tela de oferta, sugerindo que se considere um momento posterior no fluxo, como foi feito com o MVP de seguros (iniciando no *checkout* para aprender e postergando a análise de crédito) ([00:15:38](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.nq0xtgn283j)). Marcelo Rodrigues (Marcelinho) concordou que, para um MVP, seria mais fácil adiar a oferta no fluxo ([00:17:24](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.u2jhcwgvwihx)).
  - **Incertezas do Fluxo: Titularidade do Veículo e Próximas Etapas** Marcelo Rodrigues (Marcelinho) destacou um problema existente: a verificação de titularidade do veículo é realizada tardiamente, disparada durante a análise de crédito, mas a pessoa ainda não sabe se é dona do veículo ao receber a oferta ([00:17:24](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.u2jhcwgvwihx)). A jornada continua após a oferta, com envio de documentos (*hub* de documentos) e coleta de biometria, o que, junto com as informações adicionais, compõe a "pasta completa" ([00:18:14](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.f5axa1ugef0)).
  - **Política de Contratos e o Perfil Ouro** O envio da "pasta completa" dispara a política de contratos (*BSP Contracts*), que verifica todas as informações e inclui a validação do perfil ouro ([00:20:02](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.cef23b13n281)). Marcelo Rodrigues (Marcelinho) observou que se a premissa for utilizar o *BSP Contracts* para pagamento, isso complica, pois a política de contratos acontece tardiamente na esteira ([00:20:46](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.2yixh9gstqff)). A maior parte dos problemas está relacionada a quando rodar as validações, o que é mais uma definição de produto ([00:21:46](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.9ql41y6v7a4)).
  - **Status da Nova Arquitetura e Estratégia de Decisão** Sergio Orugian Scudelari Telles confirmou que a implementação não será associada à nova arquitetura de *auto equity* devido à falta de tempo hábil ([00:22:49](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.qgcj3grn2qkw)). Eduardo Costa sugeriu que a equipe deve fornecer um *input* aos decisores, delineando os riscos e vantagens de dois cenários: atrelar a oferta à esteira atual (risco de lentidão/necessidade de rever políticas) ou adiar a oferta para depois da tela de oferta (necessidade de uma nova política de análise de cartão) ([00:23:43](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.vjulitvji5xq)). Marcelo Rodrigues (Marcelinho) concordou que não há nada definido e que o *roadmap* do novo fluxo ainda está incerto e fora de definição macro, especialmente para o prazo de abril ([00:24:46](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.lot5m7q70gc9)).
  - **Sugestões para Oferta Posterior** Sergio Orugian Scudelari Telles e Rafaela Grochewski discutiram a possibilidade de oferecer o cartão em um momento posterior, como no final do fluxo ou fora dele (por exemplo, via banner no app, como no caso de seguros) para evitar o impacto nas políticas ([00:25:40](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.nrr05ou71ow)). Marcelo Rodrigues (Marcelinho) considerou que, de forma mais confortável, a oferta poderia ocorrer após a política de contratos, mas antes da geração e assinatura do contrato, para evitar uma experiência quebrada ([00:27:32](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.migpxh3xg359)).
  - **Detalhes da Implementação de PEP e Biometria** Marcelo Rodrigues (Marcelinho) reiterou que o pedido de PEP (Pessoa Politicamente Exposta) é necessário. Sergio Orugian Scudelari Telles e Eduardo Costa concordaram que o PEP envolveria alteração na tela, e minimamente na política, para enviar o dado ([00:29:35](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.ymwq6otvgyid)). Sergio Orugian Scudelari Telles confirmou que a biometria já está implementada via *trust* para todos os clientes, como parte da pasta completa, e acontece colada à tela de envio de documentos ([00:37:05](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.ors89rd1gw2q)).
  - **Pontos de Dúvida e Complexidades do Fluxo** Marcelo Rodrigues (Marcelinho) listou os pontos de atenção, incluindo a necessidade do campo PEP em todos os formulários (e a complexidade de parceiros B2B) ([00:40:07](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.b82vu0ius1bz)). Rafaela Grochewski esclareceu que leads de parceiros não são redirecionados para a *hub* (tela de envio de documentos) e são tratados por um consultor, sugerindo que não é necessário se preocupar com parceiros na primeira entrega ([00:42:13](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.2olqib27yvss)). A equipe concordou que Perfil Ouro para *BSP Contracts* e Perfil Cartões devem ser tratados como diferentes, apesar de ideias semelhantes ([00:44:03](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.2ap8ke4xmhdp)).
  - **Decisão sobre Políticas de Cartão e Contratos** Eduardo Costa sugeriu que se a oferta do cartão for com a oferta de crédito, o pré-requisito é recriar as políticas de crédito; caso contrário, é mais viável uma política separada para elegibilidade do cartão ([00:47:27](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.tecpec4jmfny)). Eduardo Costa também levantou o ponto crítico de que o *auto equity* precisará de integração com o *BSP Contracts*, e questionou se a oferta do cartão exigiria múltiplos contratos separados (como no caso do seguro prestamista para evitar venda casada), o que a estrutura atual do *BSP Contracts* e do *auto equity* não suporta ([00:48:46](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.aga47y2voa4)) ([00:56:36](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.u7svgowha27n)).
  - **Impacto da Oferta no Empréstimo e Escolha de Limite** Eduardo Dias levantou a preocupação de que, se o limite do cartão for subtraído do valor do empréstimo concedido (por exemplo, 50k oferecidos, 10k para o cartão, recebendo apenas 40k), isso poderia reduzir a adesão. Sergio Orugian Scudelari Telles e Marcelo Rodrigues (Marcelinho) concordaram que, como os clientes nem sempre usam o limite máximo, o cartão poderia ser um *upsell* para o residual não utilizado ([00:33:19](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.mmfxf0xov2mh)).
  - **Controle de Limite Global para Top-Up** Marcelo Rodrigues (Marcelinho) alertou sobre a importância de automatizar o controle de limite global do cliente, já que hoje ele é manual. Se o cartão de crédito for ativado, o time de *credit strategy* deve estar alinhado para abater o limite do cartão em operações futuras de *top-up* ([00:53:38](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.w9vowlki6ubh)).
  - **Conclusões e Riscos Prioritários** Marcelo Rodrigues (Marcelinho) e Sergio Orugian Scudelari Telles concordaram que os pontos principais de cuidado são a necessidade de contratos separados para o cartão de crédito e a separação do conceito de "perfil ouro" para fins de cartão ([00:55:31](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.jwt80jj8npn1)). A estrutura atual do *auto equity* não está preparada para múltiplos contratos na mesma operação, o que é um risco grave e impeditivo a ser verificado urgentemente ([00:56:36](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.u7svgowha27n)).
  - **Geração de Contratos para 'Auto Equity' e Cartões** Marcelo Rodrigues (Marcelinho) levantou a questão de que a oferta de "auto equity" juntamente com cartões resultará em dois contratos, necessitando gerar dois contratos separados se a premissa for confirmada. Sergio Orugian Scudelari Telles concordou, e Marcelo Rodrigues (Marcelinho) destacou que um dos números de contrato seria obrigatoriamente gerado pela BSP, que centralizaria tudo, e outro número seria gerado pelo BSP Contracts ([00:58:15](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.uobkopi8oa7i)).
  - **Esclarecimento de Dúvidas e Documentação** Sergio Orugian Scudelari Telles planeja conversar com Lu para esclarecer as dúvidas e definir se será necessária uma agenda com Gabi e Igor para definições. Eduardo Costa sugeriu que algumas dúvidas talvez não possam ser respondidas de imediato e propôs compartilhar itens em canais de crédito e começar a criar um documento para o projeto 'auto equity', centralizando dúvidas, condições, e materiais futuros, possivelmente no Confluence ([00:59:17](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.hn9h5baj138i)).
  - **Impacto da Aprovação de Limite na Calculadora** Marcelo Rodrigues (Marcelinho) levantou a preocupação sobre a aprovação de limite e se o "topping" do limite, ao enviar para o "pricing," poderia influenciar a calculadora, possivelmente exigindo a redução do limite e reprocessamento. Eduardo Dias informou que no fluxo "auto first low" (autofim), 50% das simulações usam o *endpoint* "max requestable," que calcula o valor máximo que pode ser ofertado ao cliente, sem sobras, o que significa que essa sobra só existiria em caso de "refin". Marcelo Rodrigues (Marcelinho) concordou que isso provavelmente exigirá mudanças no mecanismo e na calculadora ([01:00:36](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.9rbjgpdeg2cs)).
  - **Conclusão da Discussão e Próximos Passos** Sergio Orugian Scudelari Telles encerrou a reunião, afirmando que fará uma revisão para garantir o entendimento e enviar o material ao pessoal. Eduardo Costa mencionou que é normal haver muitas dúvidas nesta fase de "discovery" ([01:00:36](https://docs.google.com/document/d/1TDsEUXeB6oWhpBoduH9BVG7bo_hnPp1OqL9zWXfByrY/edit?ouid=108913238464406425154#heading=h.9rbjgpdeg2cs)).

### Próximas etapas sugeridas

  - Eduardo Costa e Sergio Orugian Scudelari Telles irão juntar informações sobre os dois possíveis cenários de oferta do cartão (atrelar à esteira atual com riscos ou ofertar em um segundo momento após a tela de oferta para reduzir a complexidade), incluindo o que se perde em cada um, para ajudar na tomada de decisão dos decisores.
  - Marcelo Rodrigues (Marcelinho) irá confirmar se é premissa do projeto fazer o pagamento por BSP Contrax.
  - Marcelo Rodrigues (Marcelinho) irá revisar a regra de inelegibilidade de leads para BSP Contracts em caso de cancelamento e regeração do contrato.
  - Marcelo Rodrigues (Marcelinho) irá confirmar a solução inicial que define se a pessoa pode escolher quanto quer de limite do cartão e quanto quer de originação ou se todo o limite será direcionado para o cartão de crédito.
  - Sergio Orugian Scudelari Telles irá reforçar em um grupo com mais pessoas que o limite do cartão não seria o limite total do empréstimo.
  - Sergio Orugian Scudelari Telles falará com Lu para esclarecer as dúvidas o mais rápido possível e agendar uma reunião com Gabi e Igor para as definições necessárias.
  - Eduardo Costa começará a criar um documento (por exemplo, uma página no Confluence) para o projeto 'auto' para centralizar dúvidas e informações do projeto.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=bNT3EIO7t1mSbcBKOs3bDxIQOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 12 de jan. de 2026

## Auto & Creditcard - Transcrição

### 00:00:00

   
**Marcelo Rodrigues (Marcelinho):** Aí, Edu Costa vai me ajudando aí também se alguma coisa esquecer, algum ponto aí para ajustar também.  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** Bom, o desenho lá que eles passaram do cartão de crédito, pelo que eu entendi aqui, a gente vai ter algumas inserções, alguns momentos chaves, né? Eu acho que de forma macro aqui o os pontos que a gente vai mais precisar dar atenção  
**Sergio Orugian Scudelari Telles:** Так.  
**Marcelo Rodrigues (Marcelinho):** é acho que vale até a gente anotar aqui, né? Vou só anotar aqui, depois eu consolido lá melhor. Mas basicamente um ponto é eh em qual momento a gente em qual momento eh eh a gente consegue obter esse perfil ouro, né? Então eles deram um nome de perfil ouro para esses perfis que a gente vai atuar nessa nessa primeira rodada, né? Então, seriam os clientes que tão ali, eh, por exemplo, que não tem garantidor na operação. E aí a gente começa a entrar, né, desmembrar em vários pontos, né? Eh, hoje o que acontece, a gente não tem certeza de algumas coisas na esteira, né? Então, a gente consulta muitas coisas via birôs, né, externos.  
   
 

### 00:01:12

   
**Marcelo Rodrigues (Marcelinho):** E aí esse momento aqui ele fica mais paraa frente na esteira de AutoEPT, né?  
**Sergio Orugian Scudelari Telles:** Eu  
**Marcelo Rodrigues (Marcelinho):** Eh, eu não sei se tá todo mundo alinhado com a solução que eles projetaram. A gente pode talvez passar pela pela começar pelo fronte, né, antes de falar propriamente na estrutura.  
**Sergio Orugian Scudelari Telles:** acho que é legal colocar todo mundo na página. A Rafaela entrou aqui também.  
**Marcelo Rodrigues (Marcelinho):** Show. Aí, Rafa, não sei se você tem algum material apartado, mas eu tô me baseando nesses daqui que eles colocaram. Inclusive, a tela tá um pouco diferente aqui. Bom, mas eu imagino que seja só uma aproximação do do que eles queiram fazer, né? Eu não sei se já tem um layout mais definido. Pode  
**Sergio Orugian Scudelari Telles:** Så  
**Marcelo Rodrigues (Marcelinho):** falar.  
**Eduardo Costa:** Pode falar, Rafa.  
**Rafaela Grochewski:** Não é o o cheguei faz um minuto, então a interface eu sei que existem interfaces com relação ao que é o cartão de crédito, mas como a gente tá pensando isso dando de auto equity.  
   
 

### 00:02:11

   
**Rafaela Grochewski:** A gente ainda não pensou.  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Uhum. Ah, sim. Do cartão mesmo fala da da solução pensada assim de forma macro.  
**Rafaela Grochewski:** É.  
**Marcelo Rodrigues (Marcelinho):** Mas aí seria esse desenho mesmo, né?  
**Rafaela Grochewski:** Aham.  
**Marcelo Rodrigues (Marcelinho):** Da do Miro.  
**Sergio Orugian Scudelari Telles:** A gente a gente não tá vendo, Marcelinho. Desculpa.  
**Marcelo Rodrigues (Marcelinho):** Ih, acho que travou. Então,  
**Sergio Orugian Scudelari Telles:** A gente tá vendo ainda o Flux.  
**Marcelo Rodrigues (Marcelinho):** é, ele tá com esse problema de travar. Não sei porquê. Tem ficar parando  
**Sergio Orugian Scudelari Telles:** Você não é o único, não.  
**Marcelo Rodrigues (Marcelinho):** de  
**Sergio Orugian Scudelari Telles:** Beleza, estamos vendo. Crédito fácil. Tá vendo?  
**Marcelo Rodrigues (Marcelinho):** Isso. É esse mesmo. Esse de crédito fácil.  
   
 

### 00:02:39

   
**Marcelo Rodrigues (Marcelinho):** Isso aqui só me chamou atenção que é um pouquinho diferente do que eu tenho das telas, né? Mas e seria esse daqui mesmo,  
**Rafaela Grochewski:** Isso aí,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Rafaela Grochewski:** isso aí parece coisa que foi feito no porque não tá nem verde, né? Isso aí parece coisa da da Iumira fazendo interface.  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi.  
**Rafaela Grochewski:** Parece eu, parece alguma coisa tipo isso.  
**Sergio Orugian Scudelari Telles:** Mas Uhum, a gente tem um outro miro também.  
**Marcelo Rodrigues (Marcelinho):** B  
**Sergio Orugian Scudelari Telles:** Deixa eu pegar aqui.  
**Eduardo Costa:** Ó, mas eh acho que o primeiro ponto que que é legal dizer que vai gerar impacto em alta é o seguinte,  
**Sergio Orugian Scudelari Telles:** Miro, não, desculpa.  
**Eduardo Costa:** né? Eh, acho que a maior preocupação é o é o que o Marcelinho vai trazer, né, sobre o momento que a gente quer analisar e ofertar cartão de crédito e sobre quais informações e consultas precisam ser feitas. Mas eu acho que antes disso, eh, quando hoje a gente cadastra uma nova pessoa para fazer essa simulação,  
**Rafaela Grochewski:** Eh,  
**Eduardo Costa:** que a gente costuma chamar de litform,  
**Rafaela Grochewski:** pode  
   
 

### 00:03:35

   
**Eduardo Costa:** né, que é um formulário com várias perguntas,  
**Rafaela Grochewski:** forar  
**Eduardo Costa:** hoje tem, sei lá, cerca de 15 campos ali, né? Eh,  
**Rafaela Grochewski:** Eh,  
**Eduardo Costa:** a gente precisa só confirmar se vai ser necessário fazer inclusão de algum campo adicional que impacte no cartão  
**Sergio Orugian Scudelari Telles:** M.  
**Rafaela Grochewski:** vaiário  
**Eduardo Costa:** de crédito. Eh, porque se for, a gente já tem um impacto em alto já no começo do fluxo,  
**Rafaela Grochewski:** e  
**Eduardo Costa:** né, que é desde a parte do cadastro. Então, por exemplo, acho que chegaram a comentar que talvez fosse necessário ter uma pergunta explícita sobre a pessoa não ser  
**Rafaela Grochewski:** é  
**Eduardo Costa:** politicamente exposta, né, PEP, para questões de cartão de crédito. Então,  
**Sergio Orugian Scudelari Telles:** Mhm.  
**Eduardo Costa:** até antes de chegar nessa parte aí de análise de perfil e crédito, só trazendo esse ponto, né, se for necessário incluir novos campos, aí a gente vai precisar mexer em mais aplicações ali de contexto de alta, contexto de aquisição, então logo no topo do funil. Amen. Hor  
**Sergio Orugian Scudelari Telles:** Perfeito. Sim, PEP vai ser um campo necessário, assim como biometria também vai ser necessária, né?  
   
 

### 00:04:32

   
**Marcelo Rodrigues (Marcelinho):** Isso. Então,  
**Sergio Orugian Scudelari Telles:** geometria já vai mais paraa frente,  
**Marcelo Rodrigues (Marcelinho):** a a biometria a gente já faz.  
**Sergio Orugian Scudelari Telles:** mas Eh,  
**Marcelo Rodrigues (Marcelinho):** Isso é a biometria, na verdade, a gente faz. É isso. Esse é o ponto que acho que de preocupação assim que as coisas não se encaixam ainda, pelo menos no, no que a gente conversou inicialmente, né? Eh, bom, deixa eu ver aqui. Eh, pelo que eu entendi aqui,  
**Sergio Orugian Scudelari Telles:** Ja.  
**Marcelo Rodrigues (Marcelinho):** aí, bom, é que eu não tenho muita definição também, foi envolvido sexta-feira ali, mas pelo que eu entendi do desenho aqui, a gente tem o caminho inicial seria MCMVP, né? A gente vai seguir só com o limite de cartão. Seria isso? Vocês tm esse contexto?  
**Sergio Orugian Scudelari Telles:** Hum. Não, o contexto que eu tenho, Marcelinho, é aqui a gente vai oferecer o produto de alto e oferecer também o o saldo residual ali, né, como como limitou ao cartão de crédito da da  
   
 

### 00:05:24

   
**Marcelo Rodrigues (Marcelinho):** com desembolso.  
**Sergio Orugian Scudelari Telles:** pessoa.  
**Marcelo Rodrigues (Marcelinho):** Então ele poderia ter esse essas duas visões, né? desembolso e limite.  
**Sergio Orugian Scudelari Telles:** Exato.  
**Marcelo Rodrigues (Marcelinho):** Ч.  
**Sergio Orugian Scudelari Telles:** E aí a gente cai também numa outra história que era o essa tela, né, de produto ser da plataforma e ser exibida de acordo com o cliente, né? Eh, e o produto disponível para ele.  
**Marcelo Rodrigues (Marcelinho):** Entendi. É bom, acho que aí complica um pouco com aquele ponto que a gente falou da versão atual e da versão eh nova, né, de novo autoect, né? Acho que aí a gente precisa escolher aqui o que que vai colocar, né? Bom, acho que simplificando, simplificando um pouco aqui da, pelo que eu entendi, né? A gente vai ter tipo vai ter uma opção lá de ah, na verdade é que acho que aqui tá começando do zero, né? Mas quer ver? Deixa eu pegar o miro do da experiência.  
**Sergio Orugian Scudelari Telles:** É que é, eu ia falar, eu não sei se esse esse desenho tá pronto para ser  
   
 

### 00:06:28

   
**Marcelo Rodrigues (Marcelinho):** É, eu acho que ele tá destoando um pouquinho.  
**Sergio Orugian Scudelari Telles:** utilizado.  
**Marcelo Rodrigues (Marcelinho):** Deixa eu pegar o Isso.  
**Rafaela Grochewski:** Eu tenho um o Figma do  
**Marcelo Rodrigues (Marcelinho):** Figma, tô tent lembrar  
**Rafaela Grochewski:** C do, só que eu não sei se é isso que vocês precisam  
**Sergio Orugian Scudelari Telles:** É, é que o Figma do é o Figma do cartão tá aberto aqui também na minha página,  
**Rafaela Grochewski:** compartilhar.  
**Sergio Orugian Scudelari Telles:** mas eu acho que ele é muito mais uma experiência de gestão do cartão por enquanto.  
**Rafaela Grochewski:** É,  
**Sergio Orugian Scudelari Telles:** Ele não tem um fluxo ali acoplado a jornada de de  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Sergio Orugian Scudelari Telles:** auto.  
**Marcelo Rodrigues (Marcelinho):** né? Mas eu ia pegar, ia puxar o de alto mesmo,  
**Rafaela Grochewski:** não.  
**Marcelo Rodrigues (Marcelinho):** só para mostrar assim a gente passar na experiência atual, que acho que vai ser mais fácil, né? A gente mostrar a experiência atual de  
**Rafaela Grochewski:** Ah,  
**Marcelo Rodrigues (Marcelinho):** alto.  
**Rafaela Grochewski:** isso aqui é experiência de auto atual.  
   
 

### 00:07:06

   
**Rafaela Grochewski:** Pera aí,  
**Marcelo Rodrigues (Marcelinho):** É essa daqui. Será, Rafa?  
**Rafaela Grochewski:** eu vou pegar uma um outro material que a gente tem que a gente tem de  
**Marcelo Rodrigues (Marcelinho):** Por favor.  
**Rafaela Grochewski:** conversão, que eu acho mais fácil da gente ver.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Rafaela Grochewski:** Seguros.  
**Marcelo Rodrigues (Marcelinho):** É porque é melhor a gente partir assim da experiência, depois a gente vai traçando aqui a as limitações, porque senão acho vai ficar muito complexo, né? Não vai dar para entender o racional das coisas depois. Mas eu já coloquei várias dúvidas aqui, ó. São sete itens aqui, ó, pra gente ir tirando com eles lá. Então, acho que por isso que é importante a gente ter alguém de produto aqui para ajudar a gente nessas definições aí.  
**Rafaela Grochewski:** Oi.  
**Marcelo Rodrigues (Marcelinho):** Vamos ver esse aqui,  
**Rafaela Grochewski:** Nesse nesse PPT aí tem a jornada.  
**Marcelo Rodrigues (Marcelinho):** né? Ah, ótimo.  
**Rafaela Grochewski:** Se você for no slide oito,  
**Marcelo Rodrigues (Marcelinho):** Oito. OK.  
   
 

### 00:08:08

   
**Marcelo Rodrigues (Marcelinho):** Show simulação e oferta. Deixa eu  
**Rafaela Grochewski:** isso.  
**Marcelo Rodrigues (Marcelinho):** ver. Acho que carregou, né? Deixa eu dar F11 aqui.  
**Rafaela Grochewski:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Rafaela Grochewski:** Isso. Esse slide aí.  
**Marcelo Rodrigues (Marcelinho):** aqui  
**Rafaela Grochewski:** Esse tem as três etapas do Lad, o loading e vai paraa tela de  
**Marcelo Rodrigues (Marcelinho):** show.  
**Rafaela Grochewski:** ofertas.  
**Marcelo Rodrigues (Marcelinho):** É, então basicamente a a estrutura hoje a é que assim, a gente tem mais de uma porta de entrada para AutoECT, tá? Isso é um ponto de dúvida que eu coloquei lá dentro também, tá? Eh, mas vamos falar aqui em uma das portas de entrada que é aqui que a gente chama de leador, né? Então aqui a gente já tem algumas perguntas aqui dentro, né? E aí quando a pessoa de qual valor que precisa, né? Quanto tempo tal e aí clica em continuar. Aí aqui eh só informa mais algumas coisas, né?  
   
 

### 00:09:05

   
**Marcelo Rodrigues (Marcelinho):** Dados básicos lá nascimento, CP, eh do que que trabalha e por que que quer o empréstimo e depois já vem PIR perguntando sobre a garantia, né? veículo, qual que é o modelo dele e e aí já vai trazer um valor estimado aqui da tabela da Molicar, né? E se tá pagando o veículo ou não. E aí nisso, quando a pessoa confirma essa tela aqui, ela já vai para essa tela de carregamento, ó. Ela fica analisando seu perfil de crédito por trás dos panos aqui. A gente roda uma série de coisas na esteira. Então, a primeira coisa na esteira é pré-qualificação, depois a gente roda umas outras políticas, roda análise de crédito. Então, nesse momento que a gente é a roda análise de crédito, que são inclusive duas políticas, né? A gente faz faseado, terminou essa análise de crédito, ele aparece essa tela aqui de oferta. Então, a gente chama de tela de oferta essa essa daqui da direita, que é justamente aqui mostrando as condições de empréstimo. Eu acho que o primeiro ponto que impactaria seria aqui, né? Porque essa condição aqui da da tela de empréstimo, ela tá falando justamente para originação normal de autoecut.  
   
 

### 00:10:10

   
**Marcelo Rodrigues (Marcelinho):** Eu acho que aqui que é o desvio proposto lá, que a princípio o pessoal tava pensando de ao invés de mostrar direto essa tela, a gente faz essa análise se é ou não, eh, se pode pegar ou não, né, esse cartão de crédito e a gente já direcionar aqui para pra experiência de cartão de crédito. O problema é que essa tela aqui é extremamente crítica, né? Então aqui tem até os números de conversão aqui, né? Então a gente tem muito drop aqui e se demora muito nessa tela aqui como um todo, principalmente nessa daqui,  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** né, que a pessoa fica esperando, eh as pessoas vão desistindo, então a gente tem um drop muito grande, então se a gente aumentar muito a latência dessa tela, a gente vai derrubar os clientes. Esse é o principal receio, tá? Pode pode falar,  
**Anderson Goncalves Alves:** Ô,  
**Marcelo Rodrigues (Marcelinho):** Andre.  
**Anderson Goncalves Alves:** Marcelo, eu posso estar enganado, mas eh a gente tem uma das coisas que impacta bastante aqui falando de fim risk,  
**Sergio Orugian Scudelari Telles:** M.  
**Anderson Goncalves Alves:** é que uma das políticas que a gente tem, ela roda enfocar e a e a enfocar só ela pro só ela tem um time out de 30 segundos.  
   
 

### 00:11:10

   
**Anderson Goncalves Alves:** Será que talvez não seria o caso a gente por aqui? Porque assim, o que o pessoal de políticas falou, o pessoal de motores falou pra gente que ela roda hoje, a enfocar roda nesse estágio hoje, mas ela poderia rodar em um outro momento. Será que não seria o caso da gente junto com a elaboração da tela, por exemplo, a gente repensar, por exemplo, o uso da enfocar nesse momento?  
**Marcelo Rodrigues (Marcelinho):** Então é que aí acho que aumenta mais ainda o escopo, né, do do que a gente tá vendo aqui. Aí eu fico com receio só da gente modificar muito a esteira, porque isso pode ter outras implicações, né? Porque se a gente roda isso por fora, será que a gente vai ter a mesma garantia de que esse valor aqui tá certinho? É, acho que só mais esse receio, mas eu acho que é é uma é uma alternativa que a gente pode validar mesmo, ver ali como um time de motores consegue otimizar, mas de qualquer forma acho que não escapa muito da questão aqui da criticidade, né, dessa desse tempo, né?  
**Anderson Goncalves Alves:** Mas quanto será que será que a gente não ganharia assim pensando só na mudança de enfocar? Eh, e hoje a tela tá em 30 segundos?  
   
 

### 00:12:13

   
**Anderson Goncalves Alves:** Eu acho que dependendo se a gente mudasse, acho que você não acha que a gente teria um ganho no tempo? Em vez de 30 segundos a gente teria um tempo bem melhor.  
**Marcelo Rodrigues (Marcelinho):** É, é que esses 30 segundos eles compreendem executar PQ,  
**Anderson Goncalves Alves:** Ah.  
**Marcelo Rodrigues (Marcelinho):** PAC, a mesa e a C. São quatro políticas, na verdade elas vão em sequência assim rodando, né? Então passa a esteira é meio grande assim, né? E acho que tem sim oportunidade de melhoria, só que às vezes a complexidade é é alta, né? Então a gente tem que olhar certinho. Eu não sei de cabeça a medida qual que impacta mais. Acredito que a análise de crédito seja mais impactante aqui, né? Mas a gente também tem essa política mesa que roda antes, que faz coletas. Então assim, é complexo também de fazer. O time já chegou a fazer, tá? Teve um time que já fez uma otimização. Então acho que muitas dessas questões já foram até resolvidas.  
   
 

### 00:13:02

   
**Marcelo Rodrigues (Marcelinho):** Acho que o mato alto foi cortado, né? Então acho que agora são coisas mais complicadas mesmo de fazer. Pode falar aí.  
**Eduardo Costa:** É,  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** essa questão aí de lentidão das políticas não é algo recente, tá? tem algum tempo que eh tenho o desejo de otimizar esse processo  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Eduardo Costa:** tanto em reduzir o número de políticas, porque além dessas quatro políticas de crédito,  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** tem uma política de meio que de fraude ali, de 100, que é a validação cadastral, então dá para dizer que podem chegar a cinco. Eh, e mesmo independente aí de ofertar não cartão, tem esse desejo, né, de revisar esse fluxo, melhorar o tempo de execução e tudo mais. Eh, mas assim, a gente, o problema não é só política, também acho que tem problemas que tem um fluxo muito antigo aí nos sistemas de auto no meio disso, que é a última última parte ali de análise de crédito. Como o Marcelinho disse, teve algumas melhorias no último quarter, mas ainda tem bastante coisa para melhorar. E e por que que a gente tá trazendo essa questão de é uma preocupação que hoje já demora, né, para retornar a análise de crédito por dois fatores.  
   
 

### 00:14:19

   
**Eduardo Costa:** Um é porque muitos clientes eles desistem de aguardar essa tela porque demora muito. Eh, então isso pode afetar de alguma forma ali essa questão de ofertar cartão de crédito, de as pessoas visualizarem isso. Então, só para ter isso em mente que já é uma dor da estreia de alta. E segundo de que, digamos que hoje para eu aprovar crédito, a gente tá consultando 10 fornecedores externos e isso faz com que o tempo fique nessa média aí de 30 segundos a 1 minuto. Talvez pra gente poder ofertar, fazer na área de crédito e ofertar o cartão, a gente tenha que consultar mais três fornecedores externos, porque a gente precisa às vezes consultar informações de dono do veículo, coisa assim. E aí a gente tá com bastante receio que o tempo vai aumentar ainda mais,  
**Sergio Orugian Scudelari Telles:** Угу.  
**Eduardo Costa:** sabe? Do tipo, se hoje tá de 30 segundos a um minuto para para trazer mais informações para ofertar o cartão, vai ficar bem mais alto. Então, eh, eu, se de fato o objetivo é ofertar o cartão de crédito nesse momento, que é junto com a proposta de crédito, e parece que é fundamental assim revisar a parte das políticas de crédito, né? E aí entra um ponto de atenção que tem uma dependência bastante forte ali com o time de motores, porque precisaria rever essas políticas, talvez reescrever elas e tudo mais.  
   
 

### 00:15:38

   
**Eduardo Costa:** Então, eh, acho que tem tem bastante preocupação sobre esse ponto, que é o momento de fazer a análise do cartão e oferta aí pro cliente.  
**Rafaela Grochewski:** E a minha dúvida é do eh a minha dúvida é se a gente realmente quer fazer isso agora nessa tela de oferta, se a gente já decidiu que a gente vai mostrar essa possibilidade do cartão de crédito na tela de ofertas aqui, porque a gente, eu não sei se a gente poderia pensar em algo parecido com o que a gente fez com a MVP, eh, de ofertar crédito dentro de seguros. Eh, inicialmente a gente queria ofertar eh empréstimo de autoe equity pros usuários de seguros na tela de ofertas. Só que a gente começou a ofertar o crédito na tela de checkout do seguro, mesmo que teria eh menos usuário chegando até a tela de checkout, a gente eh optou por começar na tela de checkout para aprender e postergar a análise do crédito, para que a gente conseguisse, né, entender como é que o usuário se comporta, aprendendo sobre o o tudo que que pode dá certo e dá errado em fazer essa análise de crédito e trabalhar junto com CRM para engajar esse usuário depois. Então, pode ser, não sei se é uma opção fechada que a gente tem que eh fazer aqui ou a gente pode pensar em outras telas, outras telas que a gente pode colocar e a gente posterga algumas análises sem impactar as políticas por agora.  
   
 

### 00:17:24

   
**Marcelo Rodrigues (Marcelinho):** Exato. É, até por isso que eu comentei,  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** né, que talvez assim, será que otimizar seria a melhor opção? Se a gente tá falando de um MVP mesmo, a gente começar a rodar o produto, se a gente pudesse colocar mais para frente na tela, seria mais fácil. Justamente por isso, né,  
**Sergio Orugian Scudelari Telles:** Так.  
**Marcelo Rodrigues (Marcelinho):** de dessa questão aqui, porque a execução, quando a gente fala aprovação em crédito, aprovei em crédito, aparece essa tela. Nesse momento que aparece essa tela, ainda estão rodando algumas outras coisas que são birôs aqui, que também são disparadas na análise de crédito. Uma delas, verificação de titularidade para ver se a pessoa é dona do veículo, que até então a gente não sabe. A gente chega a perguntar aqui, eu não lembro se a gente chega, acho que a gente não pergunta, né, titularidade, né, Rafa? Mais acho que a gente não pergunta mais,  
**Rafaela Grochewski:** Não,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Rafaela Grochewski:** não pergunta.  
   
 

### 00:18:14

   
**Marcelo Rodrigues (Marcelinho):** É, a gente nem sabe se se é dono do veículo ou não. Então, se a gente fala nessa questão aqui do do MVP, por exemplo, o primeiro ponto que a gente já tem complicado aqui é que a gente não sabe se a pessoa é dono do veículo. Eu ofertaria, por exemplo, o cartão para ela, mas ah, não, você não pode pegar porque você não largou o veículo, né? Ter esse problema ali. E outra coisa que acontece também aqui depois dessa análise de crédito, eh, é que aqui a tela continua, né? Não sei se no próximo slide tem um pouco mais para frente também as  
**Rafaela Grochewski:** vai ter no slide 14,  
**Marcelo Rodrigues (Marcelinho):** outras. Ah, 14. Deixa eu ver  
**Rafaela Grochewski:** que daí depois que ele escolhe a oferta,  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Rafaela Grochewski:** ele vai paraa hub de documentos para ele enviar os documentos.  
**Marcelo Rodrigues (Marcelinho):** Show. Esse aqui.  
**Rafaela Grochewski:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Aí tem esse envio de documentos. Então, só dando continuidade, né, na esteira, mas se vocês quiserem perguntar alguma coisa, pode interromper, tá?  
   
 

### 00:19:02

   
**Marcelo Rodrigues (Marcelinho):** Eh, bom, quando ele fez aquela aprovação e disparou esse essa consulta que eu falei de titularidade, ela pode acontecer aí no momento enquanto a pessoa tá preenchendo aqui. Isso aqui é só backoffice, né? Então não vai impactar nada aqui na tela. Mas a pessoa continua com um preenchimento, então ela vai colocar as informações pessoais dela, financeiras, env e fazer também envio de documentos, né, que no caso são esses daqui, né, da tipo documento pessoal de residência, de renda. Quando chega aqui no finalzinho, eh, a gente tem a parte de coletar biometria. Então, a coleta de biometria, depois que a pessoa preenche tudo isso daqui, ela vai para uma outra tela, que é fazer a a biometria. Terminando esse passo de biometria, eu não sei se vai ter aqui essa daqui, será? Deixa eu ver. H,  
**Rafaela Grochewski:** Depois da biometria tem a assinatura do contrato.  
**Marcelo Rodrigues (Marcelinho):** eh, mas eu acho que a tela de biometria não tem aqui,  
**Rafaela Grochewski:** É isso.  
**Marcelo Rodrigues (Marcelinho):** né, o exemplo, né?  
   
 

### 00:20:02

   
**Rafaela Grochewski:** Tem no slide.  
**Marcelo Rodrigues (Marcelinho):** É. Ah,  
**Rafaela Grochewski:** E ah não,  
**Marcelo Rodrigues (Marcelinho):** tá mais paraa frente não tá,  
**Rafaela Grochewski:** ali é top up não tá não.  
**Marcelo Rodrigues (Marcelinho):** né? Ah, mas tranquilo. Eh,  
**Rafaela Grochewski:** M.  
**Marcelo Rodrigues (Marcelinho):** aí a gente tem depois daqui que terminou aqui a essa essas informações, a gente tem essa tela de biometria. A pessoa faz a biometria e aí fica aqui, ele troca para, ele vai ficar pendente aqui, né? tipo, eh, ele vai ficar aparecendo que acho que é, bom, eu não lembro qual tela exatamente,  
**Rafaela Grochewski:** Ele fica em análise.  
**Marcelo Rodrigues (Marcelinho):** em análise. Isso, em análise. Ele vai ficar aqui em análise todos os documentos. Aí nisso é disparada a com a coleta da bometria. E todas essas informações aqui, o que a gente chama de pasta completa. Colocando todas essas informações, ele completa a pasta. Essa é ação de completar a pasta.  
   
 

### 00:20:46

   
**Marcelo Rodrigues (Marcelinho):** E com a esse disparo da pasta completa, a gente começa a iniciar uma outra política que a gente chamou de política de contratos, que ela faz uma verificação em tudo disso daqui. Então ela vai olhar toda a parte de garantia, tudo que antecipa que formalização faria lá na frente, né? Então ela valida todos os dados e uma das coisas é justamente aquela validação do perfil ouro que acontece paraa BSP Contracts que a gente tá fazendo agora também, né? que depois quando a gente vai fazer o pagamento, a gente vai mandar para BSP Contracts. Pelo que entendi também é outra premissa do projeto, né? A gente fazer o pagamento por BSP Contrax,  
**Sergio Orugian Scudelari Telles:** Yeah.  
**Marcelo Rodrigues (Marcelinho):** pelo entendi.  
**Sergio Orugian Scudelari Telles:** Ne.  
**Marcelo Rodrigues (Marcelinho):** Aí eu só preciso confirmar lá, mas se a gente tem essa premissa realmente aí complica um pouquinho por hoje tá dentro dessa política de contratos que ela acontece tardiamente na esteira lá pro final. Aí a gente precisaria repensar se faz sentido a gente antecipar isso, separar em uma nova política. Eh, enfim, eu acho que no assim, no geral é isso.  
   
 

### 00:21:46

   
**Marcelo Rodrigues (Marcelinho):** Acho que a maior parte dos problemas que a gente tem assim é essas definições de que momento a gente vai rodar as coisas e acho que é mais relacionado ao produto, né? Aí do ponto de vista da parte técnica,  
**Sergio Orugian Scudelari Telles:** Ага.  
**Marcelo Rodrigues (Marcelinho):** a gente tem condições de hoje a gente faz sincronismo na plataforma em ponto chave. Então, por exemplo, a gente fez uma análise de crédito, apesar de não tá lá em low application, né, na plataforma, no momento que a gente vai rodar na que a gente termina nessa análise de crédito, tem um processo de sincronismo. Então, o nosso sistema sincroniza esses dados com application. Então, lá no sistema, por exemplo, Cid Tools lá, né, com o sistema do backoffice, né, em si, se abrir lá o sistema de backoffice, vai conseguir consultar informação lá dentro, vão ter os dados disponíveis lá dentro. Então, aquela questão de interface, de conseguir analisar na plataforma de backoffice estaria ali, mas de forma sincronizada, não é real time, são pontos chaves, sabe? Então, também não vejo como uma limitação, não me parece uma limitação eh que vá impactar alguma coisa nesse momento, né?  
   
 

### 00:22:49

   
**Marcelo Rodrigues (Marcelinho):** Então, por isso que a preocupação maior essa questão do timing das políticas, né?  
**Sergio Orugian Scudelari Telles:** Sim. E eu entendo que apesar de ser uma definição de produto, ela incorre em outras questões, né? todas essas que vocês falaram até agora. Então, se eu exibir no começo, eu preciso rever a política.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Sergio Orugian Scudelari Telles:** E foi definido, nós sabemos que a gente não vai fazer essa implementação associada ao novo, a nova arquitetura aí de auto, porque não tem não temos tempo hábil, certo? OK.  
**Marcelo Rodrigues (Marcelinho):** Isso é a  
**Sergio Orugian Scudelari Telles:** Eh, e Uhum.  
**Eduardo Costa:** Isso tá certo já.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Sergio Orugian Scudelari Telles:** Eh,  
**Eduardo Costa:** Eu tava com essa dúvida também.  
**Sergio Orugian Scudelari Telles:** não  
**Marcelo Rodrigues (Marcelinho):** É, então assim, não tem nada amarrado assim,  
**Eduardo Costa:** Eu acho,  
**Marcelo Rodrigues (Marcelinho):** tipo, ó, não vai ser, né?  
**Eduardo Costa:** eu acho que o pessoal espera da gente também um um input do tipo, desses dois possíveis cenários, sabe? Ah, se a gente atrelar no esteira,  
   
 

### 00:23:43

   
**Marcelo Rodrigues (Marcelinho):** Eh  
**Eduardo Costa:** a gente tem esses riscos, tal, tem essas vantagens. Se atrelar a esteira atual, eh, putz, na esteira atual talvez não vale a pena rever as políticas. Então, o momento ali de escolher vai ter que ser depois da tela de oferta, vai ficar um segundo momento. Enfim, acho que acho que a gente pode tentar juntar essas informações para  
**Sergio Orugian Scudelari Telles:** Так.  
**Eduardo Costa:** ajudar nessa tomada de decisão.  
**Sergio Orugian Scudelari Telles:** Então, é exatamente aí que eu queria chegar, Edo. É nesse ponto a gente colocar os dois possíveis caminhos e o que o que o que a gente perde em cada um deles, né, ou tem risco, né? Por exemplo,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Sergio Orugian Scudelari Telles:** ah, vai usar o exis, talvez a gente não vai conseguir ofertar o cartão no começo, então a gente vai ofertar só no final. Qual que seria a proposta? Essa daqui, ah, vamos reescrever para ofertar no começo. Legal, mas a gente encorre a a um problema de de prazo aqui dentro. Acho que é é isso que a gente deveria levantar no meu ponto de vista e colocar pro pros decisores, né?  
   
 

### 00:24:46

   
**Marcelo Rodrigues (Marcelinho):** É isso. É realmente assim, não tem nada batido o martelo. Realmente foi falado na sexta-feira assim, até maçã comentou que fala: "Acho que putz, não seria interessante a gente contar com o que a gente não tem realmente?" E assim, no meu ponto de vista, é um risco bem grande. Se a gente tá falando num prazo de abril, pra gente reconstruir a esteira, a gente vai construir a esteira inteira de Autocet para abril e fazer ela conviver com o que tem do anterior e do próximo, porque a gente não vai poder simplesmente abandonar e ah, estamos na nove, pronto. Eh, é difícil até de mensurar assim, né? Mas eu acho que vale a gente fazer sim esse essa essa reflexão aqui. É que para mim tá muito incerto até o novo. Eu não tenho visão ainda do novo, tá muito fora, sabe? Assim, tipo, se tivesse uma coisa mais sólida, acho que eu poderia opinar melhor e falar: "Pô, dá certo".  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Mas, cara, abriu e ainda não, em definição nem macro do que como a gente vai  
   
 

### 00:25:40

   
**Sergio Orugian Scudelari Telles:** Beleza,  
**Marcelo Rodrigues (Marcelinho):** fazer.  
**Sergio Orugian Scudelari Telles:** tranquilo. Eu eu acho que essa sua resposta já é já é suficiente de que o roadmap nem tá definido, certo?  
**Marcelo Rodrigues (Marcelinho):** Exato. Não tem a estrutura do time ainda não tá definida de quem como vamos atuar.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Então tá muito no início. Acho que o time não  
**Sergio Orugian Scudelari Telles:** Beleza. E aí, só vamos fazer um exercício então do do fluxo  
**Marcelo Rodrigues (Marcelinho):** bateu.  
**Sergio Orugian Scudelari Telles:** is. Se mexer na nas políticas ali, naquele processo de processamento 30 segundos é tão eh sensível, né? O que que onde a gente poderia oferecer esse produto? Onde seria a sugestão?  
**Marcelo Rodrigues (Marcelinho):** Bom,  
**Sergio Orugian Scudelari Telles:** Igual a Rafaela falou de uma experiência que foi feita no produto de home, etc. da parte de seguro, né?  
   
 

### 00:26:34

   
**Rafaela Grochewski:** É de seguros a gente,  
**Sergio Orugian Scudelari Telles:** É.  
**Rafaela Grochewski:** porque a tem o fluxo de processo de compra de seguros, né? Tem as ofertas, daí vai pro checkout e aí tela tela de dados adicionais e tela de sucesso. A gente começou inserindo na tela de sucesso de compra e de checkout e agora  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Rafaela Grochewski:** a gente trouxe pra pra tela de ofertas.  
**Sergio Orugian Scudelari Telles:** Uhum. Porque eh norde quando a gente traz a galera produto aqui para dentro,  
**Rafaela Grochewski:** Uma  
**Sergio Orugian Scudelari Telles:** a gente tem muita discussão de fluxo de qualquer de n possibilidades, né? Mas a gente tem que ter o pé no chão. E uma coisa que eu aí é um achismo meu que a gente poderia,  
**Rafaela Grochewski:** coisa meu  
**Sergio Orugian Scudelari Telles:** né, até propor em cima de algum, sei lá, gerar os dados e fatos para isso, eh, o cliente oferecer o cartão pro cliente, eu acho que no final do fluxo, cara, é positivo também. Eu não vejo. E depois até incentivar aquele cliente a pegar um cartão depois que ele pegou o o empréstimo também  
   
 

### 00:27:32

   
**Rafaela Grochewski:** um empréstimo.  
**Sergio Orugian Scudelari Telles:** é, né? Tip, a gente tem um banner no app com tá ativo em adento, do qual a gente sabe qual é de limite ali para um cartão, é algo que também poderia ser feito e não influen não influenciaria nesse momento aí delicado do das políticas da execução, né? Poderia ser uma proposta nossa oferecer no final do fluxo, mas depois de também oferecer por fora,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Sergio Orugian Scudelari Telles:** né?  
**Marcelo Rodrigues (Marcelinho):** eu acho que assim, confortavelmente assim falando daqui, acho que seria nesse momento aqui que terminou o envio, rodou aquela política, né, que a gente falou antes da assinatura do contrato já seria possível, antes de gerar o contrato a gente conseguiria mostrar pro cliente, olha, você já tem essa opção nova, porque realmente quando eu acho que quando chega na parte da assinatura de contrato é uma coisa que vai mudar dar na solução nova, que vai ser um template novo de assinatura de contrato, aí ficaria ruim mesmo pra experiência dele, né? Ele vai ver um contrato aí, vai cancelar esse contrato para assinar um outro contrato, né?  
   
 

### 00:28:37

   
**Marcelo Rodrigues (Marcelinho):** Então acho que fica meio quebrada a experiência, né?  
**Rafaela Grochewski:** A gente tem aquela etapa ali que ele informa como que ele deseja receber. Então ele pode receber por chave Pix ou por transferência, né, bancária, para quem não tem Pix.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Rafaela Grochewski:** O cartão de crédito, ele é um outro tipo de meio de pagamento ou não?  
**Sergio Orugian Scudelari Telles:** Hum hum. Não, mais ou menos, porque ele teria o desembolso,  
**Rafaela Grochewski:** Hum.  
**Sergio Orugian Scudelari Telles:** mas ele também poderia ter o cartão de crédito, o produto. E aí, por exemplo, a gente falaria que o limite dele é 50.000. a gente dá como limite de desembolso lá de acordo com as políticas de risco, um valor até 50.000, né? E o residual seria oferecido como um crédito de no cartão, mas não seria o 50.000 no cartão. Foi discutido isso como possibilidade. Eu entendi que não seria dessa forma, até por não fazer tanto sentido, né?  
   
 

### 00:29:35

   
**Rafaela Grochewski:** Так. Então o cartão é, ele recebe o desembolso e ele tem mais o cartão para ele  
**Sergio Orugian Scudelari Telles:** É isso.  
**Rafaela Grochewski:** gastar. Não, eu tô pensando se a gente pode fazer aqueles negócios,  
**Eduardo Costa:** Eh,  
**Rafaela Grochewski:** sabe? igual a gente faz eh com o Mas aí é não é muito ético de você lá em benefícios que a gente colocou o seguro prestamista eh escondido, entre aspas pro usuário.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Rafaela Grochewski:** Isso também é uma opção.  
**Sergio Orugian Scudelari Telles:** É, é,  
**Rafaela Grochewski:** Ah.  
**Sergio Orugian Scudelari Telles:** é que a ideia, todo cliente vai estar associado à linha de crédito. Esse cliente vai poder ter um cartão virtual aqui dentro, né? Eh, é isso que eu entendi de produto.  
**Marcelo Rodrigues (Marcelinho):** É só o ponto é que a gente vai precisar também pedir PEP, né? A mais,  
**Sergio Orugian Scudelari Telles:** Então, eu acho que a gente é exatamente,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** por exemplo, a gente pedir a o PEP já envolve alguma alteração nas políticas?  
   
 

### 00:30:38

   
**Sergio Orugian Scudelari Telles:** Creio que não,  
**Marcelo Rodrigues (Marcelinho):** Na política não,  
**Sergio Orugian Scudelari Telles:** certo?  
**Marcelo Rodrigues (Marcelinho):** acho que é só tela, né? É só a tela aqui que a gente vai ter que coletar, que hoje a gente não coleta formalmente nada disso,  
**Eduardo Costa:** Ah,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Eduardo Costa:** minimamente muda alguma política de passar a enviar esse dado, né? Tudo bem que se for uma nova política que só analisa o cartão,  
**Sergio Orugian Scudelari Telles:** Ага.  
**Eduardo Costa:** aí a gente já vai ter que se integrar com ela de qualquer  
**Marcelo Rodrigues (Marcelinho):** Exato. Eu acho que seria uma nova,  
**Eduardo Costa:** jeito.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** Не.  
**Eduardo Costa:** Eu eu já teve alguns momentos que a gente começou a chamar a tela de contrato como se fosse o checkout, no sentido de eu estou contratando algo e esse é o momento onde eu reviso as condições, né? Eu reviso ali o valor que tá sendo contratado, etc. eh as taxas, as condições e uma vez que eu tô de acordo, eu assino o contrato para fixar essa compra, digamos assim, né? E nesse contexto de checkout, é comum a gente oferecer algumas coisas adicionais para as pessoas, né?  
   
 

### 00:31:34

   
**Eduardo Costa:** Uma vez que ela chega ali no final, você ou não no checkout, às vezes é no carrinho, um momento antes, não sei, você fala: "Ah, você não quer adicionar isso aqui também e etc." Então,  
**Sergio Orugian Scudelari Telles:** Угу.  
**Eduardo Costa:** eh, não sei se poderia ser próxima essa etapa, sabe? uma vez que vai assinar o contrato, apresentar ali a opção do cartão e tudo mais, né? mostrar as opções para isso caprelado. Isso considerando a opção de da nossa sugestão de mover a apresentação do contrato mais pro fim da esteira para reduzir a complexidade.  
**Sergio Orugian Scudelari Telles:** Aham. E e onde qu seria essa tela que você falou?  
**Rafaela Grochewski:** A gente não tem essa tela,  
**Marcelo Rodrigues (Marcelinho):** É que não tem print  
**Rafaela Grochewski:** a gente discutiu sobre,  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Sergio Orugian Scudelari Telles:** Ah, tá bom. Beleza.  
**Rafaela Grochewski:** mas a gente não tem esse checkout,  
**Sergio Orugian Scudelari Telles:** Eu achei que tinha perfeito.  
**Rafaela Grochewski:** né?  
**Marcelo Rodrigues (Marcelinho):** Ah, sim.  
**Rafaela Grochewski:** Né?  
**Marcelo Rodrigues (Marcelinho):** O resumo,  
   
 

### 00:32:17

   
**Rafaela Grochewski:** É,  
**Marcelo Rodrigues (Marcelinho):** não é?  
**Sergio Orugian Scudelari Telles:** Tá bom.  
**Rafaela Grochewski:** não,  
**Sergio Orugian Scudelari Telles:** Mas  
**Rafaela Grochewski:** isso é algo que a gente começou a explorar no novo autoe equity que a gente queria ter esse  
**Sergio Orugian Scudelari Telles:** eu sim,  
**Rafaela Grochewski:** checkout.  
**Sergio Orugian Scudelari Telles:** que poderia ser uma mensagem do tipo, né? Com a sua contratação, você tem um cartão disponível, tipo, clique aqui já para emitir o seu cartão virtual, algo assim.  
**Eduardo Costa:** é que, por exemplo, hoje o consignado que usa o BSP ContractX,  
**Rafaela Grochewski:** Uhum.  
**Eduardo Costa:** né, ele tem uma tela ali final de revisão como se fosse checkout, que é mais ou menos isso. Ele mostra as informações principais e faz assinatura.  
**Sergio Orugian Scudelari Telles:** Угуm.  
**Rafaela Grochewski:** Só  
**Eduardo Costa:** Só que se a gente quisesse usar talvez a mesma tela com alguns comportamentos a mais, a gente estaria atrelando que por mais que estaria na esteira atual de alto, teria que estar usando o BSP contracts dentro da nova estrutura. Eh, mas acho que isso não tem como fugir, né? pelo que eu entendi, vai ter que estar no BSP ContX de qualquer jeito.  
   
 

### 00:33:19

   
**Eduardo Dias:** Um ponto sobre essa sugestão desse fluxo, eh, de apresentar nesse momento ali do da assinatura do contrato, enfim, é que o limite do cartão, pelo que a gente conversou, ele vai sair do valor do empréstimo concedido.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Eduardo Dias:** Então, será que vai ter uma boa adesão? Por exemplo, vamos pegar um exemplo prático aqui. O cara, a gente ofereceu 50.000 para ele, ele já tá ali prestes a assinar. A gente oferece um cartão de 10.000, 1000, porém ele vai receber 40 só invés de 50 agora. Eh, será que isso não seria um um implicador aí nesse fluxo?  
**Marcelo Rodrigues (Marcelinho):** Eh, a gente já tem assim, eh, questões das pessoas não quererem tudo. Então, a gente tem essas margens, né?  
**Sergio Orugian Scudelari Telles:** É,  
**Marcelo Rodrigues (Marcelinho):** Elas pegam abaixo do valor que elas elas não pegam o limite máximo sempre, né?  
**Sergio Orugian Scudelari Telles:** é, eu entendi isso. Entendi que a galera não raspa a conta não, eles. A ideia era no quando não raspa a conta a gente  
   
 

### 00:34:13

   
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Sergio Orugian Scudelari Telles:** oferecer.  
**Marcelo Rodrigues (Marcelinho):** isso tipo seria um upscell ali, né? escondido,  
**Sergio Orugian Scudelari Telles:** Uhum. É, pode falar,  
**Marcelo Rodrigues (Marcelinho):** velho.  
**Sergio Orugian Scudelari Telles:** Rafael.  
**Eduardo Dias:** M.  
**Sergio Orugian Scudelari Telles:** Só aí depois eu entro em outro mérito.  
**Rafaela Grochewski:** Não, vocês estavam falando que a eh os elegíveis pro cartão de crédito vão ser as pessoas com perfil ouro.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Rafaela Grochewski:** O perfil ouro são as pessoas que não tm refluxo, Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** Então, aí vem o o outro ponto, né? Hoje, BSP Contracts, como a gente tá construindo lá, elas não têm refluxo. Então, assim, além de todas as características, ela, por exemplo, tem que ser a pessoa no nome do, tem que ser o veículo, nome da da pessoa, eh, não pode ter valor anterior, né, o IQ, né, não pode ter ali esses débitos e e IQ também não pode ter. São aqueles que vão entrar redondinho ali, que não vai ter problema no final.  
   
 

### 00:35:10

   
**Marcelo Rodrigues (Marcelinho):** a gente seguindo, eh, esse é o nosso fluxo hoje BSP Contracts, né?  
**Rafaela Grochewski:** é o nosso aqui  
**Marcelo Rodrigues (Marcelinho):** Esse é o nosso perfil ouro BSP Contracts. Só que a gente tem um detalhe que é se por algum motivo houver um cancelamento nesse fluxo que  
**Rafaela Grochewski:** fale que é  
**Marcelo Rodrigues (Marcelinho):** já tá em BSP Contracts, automaticamente a regeração desse contrato fica como legado,  
**Rafaela Grochewski:** bem consult  
**Marcelo Rodrigues (Marcelinho):** ela torna inelegível. Hoje é essa a regra, mas por questão de simplificação, porque BSP Contas lá que acho que não dá para tratar muito bem isso,  
**Rafaela Grochewski:** Dá para tratar  
**Marcelo Rodrigues (Marcelinho):** né? Então a gente ficou meio com receio ali para pelo menos integrar ali, atender, porque o fluxo de BSP contra que a gente fez mais também por essa questão mais de alto serviço e tudo mais, né? Então são leites que vão entrar realmente e pagar tudo automático. Então isso não tinha prejuízo. Agora aqui a gente vai precisar rever se a gente precisa mudar essa regra. Então inclusive é um item que eu anotei lá, tá? Um ponto de dúvida pra gente trazer.  
   
 

### 00:36:06

   
**Rafaela Grochewski:** É porque a minha dúvida é, a gente sabe, a gente vê o comportamento que as pessoas chegam, elas escolhem uma oferta, elas chegam na hubem todos os documentos. Aí elas ficam esperando a hub atualizar porque elas querem e elas acham que isso vai acontecer automaticamente. Então você vê lá nos usuários ficam 5, 10 minutos dando F5. E aí o que acontece é que a gente vai, a gente não diz pro usuário, né, que a nada vai acontecer ali. A gente não fala para ele isso. Eh, e aí a gente rece e aí a partir daí todo o fluxo é por WhatsApp. Então ele recebe o o hub, ele até muda para para assinar o contrato pela hub, mas ele recebe um link no WhatsApp, ele recebe um e-mail, né? Tem tem algumas coisas que fazem o usuário sair da tela.  
**Marcelo Rodrigues (Marcelinho):** É, é esse  
**Rafaela Grochewski:** Então isso também é um uma um ponto importante de  
**Marcelo Rodrigues (Marcelinho):** ponto  
**Rafaela Grochewski:** repensar isso,  
**Marcelo Rodrigues (Marcelinho):** da da comunicação,  
**Rafaela Grochewski:** né?  
**Marcelo Rodrigues (Marcelinho):** né, também é é que acho que aí são dois pontos,  
**Rafaela Grochewski:** É.  
   
 

### 00:37:05

   
**Marcelo Rodrigues (Marcelinho):** né? A gente tava falando da questão do cancelamento, eu achei que você tava falando do cancelamento na hora que gera o contrato e cancela. Isso realmente torna inelegível. Se eu gerei o contrato por BSP contelei,  
**Rafaela Grochewski:** Hum.  
**Marcelo Rodrigues (Marcelinho):** seja por pedido do usuário, qualquer motivo, ele torna inelegível. Na hora que você vai regerar o contrato desse mesmo lead, ele não entra com BSP contracts, ele entra no formato antigo.  
**Rafaela Grochewski:** Entendi.  
**Marcelo Rodrigues (Marcelinho):** Essação também que a gente tem, tá? A gente pode rever aqui.  
**Sergio Orugian Scudelari Telles:** OK. Então, Pep, a gente sabe que tem alteração em políticas, mas pode ser baixo impacto. Um, um ponto que eu queria entrar também é da biometria, né? Eh, foi falado que pro produto de cartão de crédito a gente precisa fazer a biometria. Como que é colocar a biometria nessa experiência de auto em termos de engenharia?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
   
 

### 00:38:02

   
**Sergio Orugian Scudelari Telles:** Tipo, já tem conexão com trust para as outras validações.  
**Marcelo Rodrigues (Marcelinho):** O hoje já é por trust.  
**Sergio Orugian Scudelari Telles:** Seria muito já tem  
**Marcelo Rodrigues (Marcelinho):** Hoje já tem biometria por trust. Já tem.  
**Eduardo Costa:** Hoje é para todos os  
**Sergio Orugian Scudelari Telles:** biometria.  
**Marcelo Rodrigues (Marcelinho):** Quando hoje é para todos os clientes.  
**Eduardo Costa:** clientes,  
**Marcelo Rodrigues (Marcelinho):** For estilo assim.  
**Eduardo Costa:** tá? Então,  
**Marcelo Rodrigues (Marcelinho):** É um critério de pasta.  
**Eduardo Costa:** dá para dizer que surja então  
**Sergio Orugian Scudelari Telles:** Ah,  
**Marcelo Rodrigues (Marcelinho):** é um critério de pasta completa, inclusive já tem.  
**Sergio Orugian Scudelari Telles:** bacana.  
**Eduardo Costa:** já tem hoje.  
**Sergio Orugian Scudelari Telles:** Eu achei.  
**Marcelo Rodrigues (Marcelinho):** Então para chegar nesse caso, na verdade ele acontece aqui depois, né? Eu não lembro se é antes ou depois. Eu acho que é antes dessa tela, né? Agora não lembro. Rafa,  
**Rafaela Grochewski:** Pelo que eu lembro,  
**Marcelo Rodrigues (Marcelinho):** tô vendo a rudância.  
   
 

### 00:38:37

   
**Rafaela Grochewski:** é depois que o usuário preenche eh informações pessoais ali, informações adicionais, daí habilita a biometria, porque a biometria não fica  
**Marcelo Rodrigues (Marcelinho):** Boa.  
**Rafaela Grochewski:** habilitada.  
**Marcelo Rodrigues (Marcelinho):** Mas é antes de fazer upload, né?  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** É antes do upload, né, dos documentos. Mas enfim, é,  
**Rafaela Grochewski:** Não lembro.  
**Marcelo Rodrigues (Marcelinho):** mas é aqui ou é antes ou é depois dessa tela. É bem coladinho com essa tela aqui. Eh, tudo isso compõe aquela pasta completa que aí depois vai rodar. Terminou a coleta de bometria e todas as informações de documentos e e informações aí adicionais. Isso tudo dispara a política que a gente fala hoje de contratos, que é aquela validação do perfil word. Então já já tá tudo ali no final, né? Então já tem essa questão de biometria integrada na plataforma de trust e já é um modelo novo, já já  
**Rafaela Grochewski:** o  
**Sergio Orugian Scudelari Telles:** Bacana. Mano, é, era um item que tava aqui.  
   
 

### 00:39:28

   
**Marcelo Rodrigues (Marcelinho):** será  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** aí. Deixa eu voltar aqui.  
**Rafaela Grochewski:** Deixa eu voltar aqui.  
**Marcelo Rodrigues (Marcelinho):** Vamos repassar. Então eu tinha alguns itens que eu coloquei aqui, ó. Que que eu imaginei a princípio,  
**Rafaela Grochewski:** ou  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** Exato.  
**Marcelo Rodrigues (Marcelinho):** Então eu acho que o que que a gente tem de mudança aqui em auto, né? Vamos ver se faltou algum detalhe  
**Sergio Orugian Scudelari Telles:** É, o que ia falar também depois era da parte de contrato,  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Sergio Orugian Scudelari Telles:** mas eu vi que você escreveu ali. Então, mas vamos um a um e a gente vai  
**Marcelo Rodrigues (Marcelinho):** Ah, boa.  
**Sergio Orugian Scudelari Telles:** falando.  
**Marcelo Rodrigues (Marcelinho):** Eu não tô conseguindo dar zoom aqui. Que estranho. Tá no zoom máximo já. Acho que tá no máximo.  
**Sergio Orugian Scudelari Telles:** No  
   
 

### 00:40:07

   
**Marcelo Rodrigues (Marcelinho):** Deixa eu aumentar aqui o card.  
**Sergio Orugian Scudelari Telles:** máximo.  
**Marcelo Rodrigues (Marcelinho):** Eh, bom, pedi o campo PEP, né? Campo de PEP.  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** em todos os formulários, né? E aí aqui, esse é um ponto de dúvida que eu já coloquei aqui também, tá? Acabei colocando separado, mas às vezes era melhor ter colocado junto, né? Eh, isso aqui a gente, independente da onde o lead veio, né, de parceiros B2B, porque aquela tela que a gente tá falando em cima é só do nosso formulário. A gente tem um outro canal de entrada que seria uma parceria, né? Então, por exemplo, clicou lá e fez uma simulação, fez uma simulação, uma efetivação lá na tela de parcerias, na tela de parceiros, por exemplo, lá. Eh, isso daí viria direto com end point pra gente, não passa nem por essa tela. Se a gente for colocar isso lá, esse campo é aí, aí complica porque o campo PEP, como é que ficaria, né?  
   
 

### 00:40:58

   
**Marcelo Rodrigues (Marcelinho):** A gente não tem uma experiência fluída para cá, né? Eu fico só como é que faz assim,  
**Eduardo Costa:** M.  
**Marcelo Rodrigues (Marcelinho):** porque quem garante que aquele parceiro não tá atestando uma coisa que não  
**Sergio Orugian Scudelari Telles:** Aham.  
**Marcelo Rodrigues (Marcelinho):** é  
**Sergio Orugian Scudelari Telles:** E quais são os campos que a gente garante que ele já tá dentro da nossa experiência? Os de dados adicionais.  
**Marcelo Rodrigues (Marcelinho):** da nossa experiência aqui.  
**Rafaela Grochewski:** da vossa experiência é na  
**Marcelo Rodrigues (Marcelinho):** Deixa eu ver aqui na hub,  
**Rafaela Grochewski:** hub.  
**Marcelo Rodrigues (Marcelinho):** né? É que eu não lembro de cabeça a na  
**Rafaela Grochewski:** É na huberta no  
**Marcelo Rodrigues (Marcelinho):** cabe é o  
**Rafaela Grochewski:** parceiro.  
**Sergio Orugian Scudelari Telles:** Qual, qual que é a hub? Desculpa.  
**Rafaela Grochewski:** É o que ele envia os documentos.  
**Marcelo Rodrigues (Marcelinho):** 14.  
**Sergio Orugian Scudelari Telles:** Tá, eu enver  
**Marcelo Rodrigues (Marcelinho):** É esse aqui.  
**Rafaela Grochewski:** Esse  
**Marcelo Rodrigues (Marcelinho):** Essa aqui tá atualizada.  
   
 

### 00:41:34

   
**Sergio Orugian Scudelari Telles:** documentos  
**Marcelo Rodrigues (Marcelinho):** Eu acho que essa aqui é a última versão, né, Rafa?  
**Rafaela Grochewski:** eu dá para considerar ele.  
**Marcelo Rodrigues (Marcelinho):** É como tá hoje a tela.  
**Rafaela Grochewski:** Deve ter algumas mudanças de cópia só,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Rafaela Grochewski:** mas é isso aí.  
**Marcelo Rodrigues (Marcelinho):** tá.  
**Sergio Orugian Scudelari Telles:** é a quarta ali, né? Da esquerda pra direita.  
**Rafaela Grochewski:** Não,  
**Sergio Orugian Scudelari Telles:** Certo.  
**Rafaela Grochewski:** a hub é esse esse primeiro coiso começa que é onde ele tem tipo a  
**Sergio Orugian Scudelari Telles:** Ah, já começa na primeira.  
**Marcelo Rodrigues (Marcelinho):** A  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** primeira.  
**Rafaela Grochewski:** os aub de documentos,  
**Sergio Orugian Scudelari Telles:** Aham.  
**Rafaela Grochewski:** que é os dados que ele precisa enviar.  
**Sergio Orugian Scudelari Telles:** A gente não podia pedir o PEP aí, por  
**Marcelo Rodrigues (Marcelinho):** Sim, pode, pode pedir,  
**Sergio Orugian Scudelari Telles:** exemplo.  
**Marcelo Rodrigues (Marcelinho):** né? Que meu ponto só de dúvida lá é com relação não só a hub.  
   
 

### 00:42:13

   
**Marcelo Rodrigues (Marcelinho):** A hub é uma das portas de entrada, mas o lead pode vir por parceiro, né?  
**Sergio Orugian Scudelari Telles:** Então, mas aí o cliente, por exemplo, eu tô no parceiro, el fala: "Pô, legal, comecei a preencher lá, todo o fluxo é feito no parceiro ou em algum momento ele é redirecionado e cai na hub?" Acho que foi essa foi minha pergunta,  
**Marcelo Rodrigues (Marcelinho):** Hum,  
**Sergio Orugian Scudelari Telles:** sabe?  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Sergio Orugian Scudelari Telles:** se todo mundo é redirecionado para  
**Marcelo Rodrigues (Marcelinho):** M.  
**Sergio Orugian Scudelari Telles:** hubo.  
**Rafaela Grochewski:** O parceiro não é, o lead que vem do parceiro não é redirecionado paraa hub,  
**Sergio Orugian Scudelari Telles:** Tá,  
**Rafaela Grochewski:** ele vai ser contratado por um consultor.  
**Sergio Orugian Scudelari Telles:** tá  
**Rafaela Grochewski:** Mas eu não sei se a gente precisa se preocupar com o parceiro agora  
**Sergio Orugian Scudelari Telles:** bom.  
**Eduardo Costa:** É,  
**Rafaela Grochewski:** também.  
**Eduardo Costa:** eu acho que é bem provável que na primeira entrega a gente não não se não vai,  
**Sergio Orugian Scudelari Telles:** Uhum.  
   
 

### 00:42:53

   
**Eduardo Costa:** a gente não deveria considerar leads que vêm de fluxo de parcerias. Eh, para vocês terem ideia como é que é um fluxo de parcerias, imagine que o cliente tá lá no PicPay, aí o app do PicPay faz integrações com algumas APIs acreditas, né, API públicas para fazer esse processo de cadastro do lead simulação e tudo mais. E aí dentro da experiência do PicPay, ele vê do tipo, olha, você tem aqui uma opção com acreditas, tal, faça isso. Mas como eh como a Rafa falou, normalmente esses clientes eles são notificados dentro da experiência do parceiro. Então o parceiro ele recebe web hooks de atualização de status, eles constróem experiência própria, interna. Então é um fluxo bem diferente assim em relação ao acompanhamento da demanda.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** Então eh acho que vale, dá para confirmar, mas eu acho que é bem possível. serinho que não considere assim na primeira entrega, né, esses esses leitad  
**Marcelo Rodrigues (Marcelinho):** Ops. Eh, que isso daqui já impacta na naquela questão do perfil ouro, né, para BSP contra que a gente não considera isso um perfil ouro, mas tudo bem. Eu acho que como tipo são coisas separadas, né? BSP Contracts e isso daqui, né?  
   
 

### 00:44:03

   
**Marcelo Rodrigues (Marcelinho):** Se a gente filtrar aqui também não vai impactar nada lá na questão do BSP Cont. Então aí o só o detalhe que o perfil ouro para BSP Contracts a gente vai ter que reduzir um pouquinho o público para colocar essa verificação a mais para perfil ouro cartões,  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** né? Não te desvincular uma coisa da outra.  
**Eduardo Costa:** É, eu ia falar isso. Eu acho que por mais que a ideia é muito parecida, não se não acho que é o melhor caminho o cartão de crédito ser exatamente o perfil ouro, né? porque podem ter regras diferentes. Então, eh, vai ter o perfil cartão e vai ter o perfil ouro. Acho que são coisas diferentes. Dá, dá para aproveitar muito da ideia, mas eh acho que tende a ter pequenas customizações ali entre eles.  
**Sergio Orugian Scudelari Telles:** Legal. Já já são pontos aí, acho que de engenharia que vão criando os guardios para produto,  
**Eduardo Costa:** Esse negócio de perfil ouro é uma iniciativa desse quarter que vai ser feito,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Sergio Orugian Scudelari Telles:** né?  
**Eduardo Costa:** classificado e tudo mais.  
**Marcelo Rodrigues (Marcelinho):** O perfil ouro você fala de BSP Contracts.  
   
 

### 00:45:10

   
**Marcelo Rodrigues (Marcelinho):** Sim, a gente já tá trabalhando nisso.  
**Eduardo Costa:** É,  
**Marcelo Rodrigues (Marcelinho):** Na verdade já é assim, o perfil Ouro, na verdade é um nome que eles já dão para uma categoria de leads mesmo na esteira de auto, pelo que eu entendi. São aqueles líos que não tem nada, não tem IQ,  
**Eduardo Costa:** tá.  
**Marcelo Rodrigues (Marcelinho):** não tem garantidor, não tem pagamento de débito, é só fazer o desembolso,  
**Sergio Orugian Scudelari Telles:** E curiosidade,  
**Marcelo Rodrigues (Marcelinho):** sabe?  
**Sergio Orugian Scudelari Telles:** por que que perfil ouro tá em BSP Contracts? Porque eu vou falar da minha visão, tá?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Sergio Orugian Scudelari Telles:** Eu vejo o BSP Contracts como já uma parte de de contrato ali em vias de assinatura, né? E aí quando eu ouço o perfil ouro,  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Sergio Orugian Scudelari Telles:** eu tô entendendo que é tipo um cliente que a gente classificou ele. Cara, esse cliente tem perfil  
**Marcelo Rodrigues (Marcelinho):** isso é isso mesmo. Na verdade, o perfil ouro é a classificação do cliente.  
   
 

### 00:45:54

   
**Sergio Orugian Scudelari Telles:** ouro.  
**Marcelo Rodrigues (Marcelinho):** É que pro caso de BSP Contracts, a gente só integra, só vai integrar perfil ouro. Então, se o cliente tem o garantidor ou se ele tem alguma característica que não tá no perfil ouro,  
**Sergio Orugian Scudelari Telles:** Ah,  
**Marcelo Rodrigues (Marcelinho):** não é elegível.  
**Sergio Orugian Scudelari Telles:** não. Perfeito. Então, quem disse que é perfil ouro ou é um é uma outra  
**Marcelo Rodrigues (Marcelinho):** É uma,  
**Sergio Orugian Scudelari Telles:** aplicação?  
**Marcelo Rodrigues (Marcelinho):** então tá hoje tá naquela nossa política de contratos,  
**Eduardo Costa:** É.  
**Marcelo Rodrigues (Marcelinho):** né, que é ela acontece tardiamente, né?  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** Mas ela  
**Sergio Orugian Scudelari Telles:** Não entendi. É,  
**Marcelo Rodrigues (Marcelinho):** tá  
**Sergio Orugian Scudelari Telles:** é que a integração com será de perfil ouro.  
**Marcelo Rodrigues (Marcelinho):** isso de perfilor.  
**Sergio Orugian Scudelari Telles:** OK. É,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
   
 

### 00:46:31

   
**Sergio Orugian Scudelari Telles:** eu tava entendendo que BSP cont que ia definir. OK. É por isso que eu não tava entendendo.  
**Marcelo Rodrigues (Marcelinho):** Ah, ah,  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** desculpa. Não, não é antes. Show. Eh, bom, aí esse daqui depois a gente define essa questão de de parceiro, né? Mas aí pediu esse campo PEP em todos os formulários. Aqui a gente vai precisar enviar um campo para essa política no crio e aí tem a dúvida se é uma política nova, como que é, se a gente vai criar separado ou não. Aqui, eh, aí eu coloquei como um ponto aqui que talvez parece ideal a gente criar separado mesmo para conseguir reutilizar essa estrutura, tanto na antiga quanto na nova, de repente, né? Vamos migrar depois paraa estrutura nova. Se eu tenho aquela política isoladinha que você fez a chamada de um lugar ou de outro, a gente consegue reutilizar, né? Aí acho que é mais com time de motores, pelo que eu entendi, é possível criar uma política chamada por outras duas, né?  
   
 

### 00:47:27

   
**Marcelo Rodrigues (Marcelinho):** Eh, aí a gente vai fazer aí outro ponto de dúvida aqui, a gente vai fazer a a execução pela esteira ou embutimos na AC, por exemplo, na análise de crédito, né? Aqui eu entendi que se a gente for por aquele caminho, pô, não pode ser mais paraa frente na esteira, de repente na análise de crédito a gente já pode disparar, mas na política separada aqui a gente como esteira dispara na análise de crédito e deixa rolando lá enquanto a pessoa vai subindo os arquivos e tudo mais, quando chegar lá na frente já vai falar se é elegível ou não e a tela mostra, né? Eh,  
**Eduardo Costa:** É, acho que a gente tem que colocar assim como material de saída da dessa análise, né? Se a gente quiser ofertar o cartão junto com a oferta de crédito, é um pré-requisito eh revisitar e talvez e talvez recriar as políticas de crédito. Isso falando da esteira atual, então vai ter que revisitar tudo. Eh, se não for possível revisitar as políticas, não é possível ofertar junto da oferta de cartão. Aí vai entrar nesse fluxo de identificar se na próxima tela, se é junto com o contrato e tudo mais. E aí, nesse segundo cenário, aí faz sentido ter uma política apartada só para analisar a elegibilidade de de cartão de crédito.  
   
 

### 00:48:46

   
**Eduardo Costa:** Acho que são esses dois caminhos assim que a gente pode seguir.  
**Marcelo Rodrigues (Marcelinho):** Что?  
**Sergio Orugian Scudelari Telles:** Concordo. Eu anotei exatamente isso. Что?  
**Eduardo Costa:** Aí também deixar explícito, né, que é um pré-requisito autoe equity, disponibilizar integração com BSP contract.  
**Marcelo Rodrigues (Marcelinho):** Eh, é, eu acho que tem aqui, né? Ah, deixa eu ver a execução de de eligibilidade. Criar, a gente vai ter que criar um novo template de contrato também, né, na BSP Contracts, certo? E a gente também vai ter que criar uma decisão de uso de diferentes templates na geração de contrato. Hoje a gente só tem um hoje, né? Então a gente vai precisar fazer esse decisor ali. Pode  
**Eduardo Costa:** É uma boa essa questão de template de contrato, né? Se eu não me engano,  
**Marcelo Rodrigues (Marcelinho):** falar.  
**Eduardo Costa:** quando a gente foi ofertar eh como é que é o nome do seguro lá que você  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Costa:** até comentou, Rafa, que a gente coloca junto, é o prestamista, né?  
   
 

### 00:49:52

   
**Rafaela Grochewski:** presta  
**Eduardo Costa:** em alto fim, quando foi implementar o prestamista, que foi inclusive antes de consignado, o pessoal entrou num num contexto que a gente era necessário passar a ter dois contratos diferentes paraa assinatura, porque se a gente embutisse o seguro prestamista dentro do contrato principal, era como se fosse uma venda casada e isso não pode. Eh, a gente, Será que no cartão de crédito vai ser algo parecido? A gente obrigatoriamente vai precisar ter dois templates e dois contratos pro cliente assinado separadamente. Isso afeta bastante a questão de BSP contrix, porque eu não sei se hoje ele tá preparado para esse cenário.  
**Marcelo Rodrigues (Marcelinho):** Não está, pelo que eu saiba, inclusive nem a gente, porque a gente só solicita uma assinatura. Quem comanda essa geração de contratos é a própria esteirap contrax não faz isso automático.  
**Eduardo Costa:** É porque sempre falaram assim: "Ah, um problema de usar BSP Contra que ele não dá suporte a mais de um contrato e aí não dá para usar seguro prestamista, eles vão ter que evoluir isso." Então acho que é uma dúvida interessante de a gente anotar, porque afeta a experiência de auto, afeta ali o componente da SP contract.  
**Marcelo Rodrigues (Marcelinho):** meu que tá falhando aqui.  
**Eduardo Costa:** É porque se for seguir a mesma ideia desse grupo prestamista, dá entender que vai ter que ser separado também.  
   
 

### 00:51:19

   
**Marcelo Rodrigues (Marcelinho):** É, isso aqui é grave, hein, pra gente ter olhar o quanto antes, porque isso aqui é impeditivo. Eu não sei se dá para trocar a cor ali. Enfim. Eh, vamos ver então, criar essa estrutura aí do de contrato BCP contract, essa decisão aqui. Aí a confirmar, né? Enviar novos campos para geração de contrato. Como for, né? provavelmente vão ter novos campos paraa gente enviar e enviar novos campos paraa BSP informando que o cliente escolheu o cartão de crédito e quais e e qual o valor, né, escolhido, né? Ele vai ter essa escolha na tela também, tipo, ah, eu quero x% lá no desembolso,  
**Rafaela Grochewski:** Eu  
**Marcelo Rodrigues (Marcelinho):** ou ele pede só o auto equity e o que sobrar bota no cartão.  
**Rafaela Grochewski:** acho que é isso que o que sobrar vira limite do cartão. Mas eu tô chutando, é porque faz sentido.  
**Sergio Orugian Scudelari Telles:** É, eu poderia dizer que seria,  
**Eduardo Costa:** M.  
**Sergio Orugian Scudelari Telles:** ele poderia escolher, mas acho que a gente vai trazer uma complexidade grande aqui,  
   
 

### 00:52:40

   
**Marcelo Rodrigues (Marcelinho):** Eh,  
**Sergio Orugian Scudelari Telles:** né?  
**Marcelo Rodrigues (Marcelinho):** então ele fala: "Ah,  
**Sergio Orugian Scudelari Telles:** É,  
**Marcelo Rodrigues (Marcelinho):** não quero cartão." Ele associa às vezes com uma coisa ruim que vai cobrar o valor  
**Sergio Orugian Scudelari Telles:** é.  
**Eduardo Costa:** deixar anotado como a dúvida, né? A gente tá levantando algumas dúvidas.  
**Marcelo Rodrigues (Marcelinho):** dele.  
**Eduardo Costa:** Eh, aí a gente pode até publicar ali num canal ou numa próxima agenda. Então, só para confirmar mesmo.  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** É, eu coloquei já aqui, ó, a solução inicial permitir a pessoa escolher quanto quer no limite do cartão e quanto quer de originação ou todo limite será direcionado pro cartão de crédito. É, mas é um pouquinho diferente, né? Acho que todo o limite não, a gente vai conseguir, vai continuar originando, né? E a última  
**Sergio Orugian Scudelari Telles:** É, eu, Marcelinho, eu entendi que é isso que você falou e o que eu tinha falado antes mesmo, que não seria todo o limite, mas eu reforço ali. Eu vou reforçar num grupo que tem mais pessoas, só para ficar claro para todo mundo.  
   
 

### 00:53:38

   
**Marcelo Rodrigues (Marcelinho):** Ah, boa. É, eu tinha colocado essa dúvida antes da gente conversar aqui, né? Mas é, acho que vale ver,  
**Sergio Orugian Scudelari Telles:** E e assim tem o time jurídico tá pesquisando,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** né, eh, brechas, entendendo o que a gente pode fazer, o que não pode ainda.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Sergio Orugian Scudelari Telles:** Então, tudo que a gente tá falando não quer dizer que tá escrito já como definição do produto, né?  
**Marcelo Rodrigues (Marcelinho):** Sim,  
**Sergio Orugian Scudelari Telles:** A gente tá seguindo o raciocínio só aqui. Eh,  
**Marcelo Rodrigues (Marcelinho):** entendi. Aqui é só o detalhe, tá? Que eu já tinha comentado lá na sexta-feira,  
**Sergio Orugian Scudelari Telles:** Ah.  
**Marcelo Rodrigues (Marcelinho):** mas é que hoje, por exemplo, o crédito de estrata de hoje tem um processo manual que ele define para pegar top aqui na esteira. Isso aqui é um ponto importante. Se a gente ativar o cartão de crédito, o time de crédito em strategy precisa est alinhado lá para eles colocarem na conta deles de lista de pré-aprovados de top hoje para abater o limite, senão a gente vai acabar dando top com mais limite.  
   
 

### 00:54:38

   
**Sergio Orugian Scudelari Telles:** É, entendo que a gente ter deveria ter um limite global, né, do cliente e que esse global tivesse essas condições, né?  
**Marcelo Rodrigues (Marcelinho):** Isso é que hoje esse controle cara é manual, isso mata.  
**Sergio Orugian Scudelari Telles:** É.  
**Marcelo Rodrigues (Marcelinho):** Então eu acho que até abril a gente vai conseguir automatizar isso, imagino.  
**Eduardo Costa:** Mas eu acho que não faz parte do da das primeiras entregas clientes do PAP. É só  
**Marcelo Rodrigues (Marcelinho):** Mas a gente tem top hoje na esteira,  
**Eduardo Costa:** fortil.  
**Marcelo Rodrigues (Marcelinho):** esse é o problema. Tipo, eu falo top atual, né? Porque o cliente pode voltar daqui x tempo e pegar um top e aí o limite dele  
**Eduardo Costa:** Sim.  
**Marcelo Rodrigues (Marcelinho):** em cima do cartão, entendeu? Aí não considera se a gente não fizer nada aqui.  
**Eduardo Costa:** Tá. É só revisitar ali para não deixar errado o limite para top.  
**Marcelo Rodrigues (Marcelinho):** Uhum. Exato. É só para bater o limite. Mas eu acho que é isso. Eu acho que tá coberto assim que a gente entendeu, né?  
   
 

### 00:55:31

   
**Marcelo Rodrigues (Marcelinho):** Acho que o ponto principal aqui pra gente tomar cuidado é esse aqui, né? Ó, esses contratos separados aí, que realmente é é um risco,  
**Sergio Orugian Scudelari Telles:** M.  
**Marcelo Rodrigues (Marcelinho):** né? e a gente deixar separado aí o perfil ouro. Eu acho que é isso. Acho que eu não vejo mais ações além dessas.  
**Sergio Orugian Scudelari Telles:** Aí não, eu só ia tirar uma outra dúvida.  
**Marcelo Rodrigues (Marcelinho):** Опа.  
**Sergio Orugian Scudelari Telles:** Desculpa, até eu vi aqui, passou do horário. Eu ia perguntar da parte dos quando ali na sua dúvida tá múltiplos diferente template de contrato é uma coisa inveros campos para geração.  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Sergio Orugian Scudelari Telles:** Beleza. Queria tipo eu ter, a gente sabe que vai ter contratos específicos de cartão de crédito em que a gente vai falar até que a Pomelo é a nossa parceira, etc. Pelo que eu entendi, eu entendo como um outro contrato ou seria um,  
**Marcelo Rodrigues (Marcelinho):** Hum.  
**Sergio Orugian Scudelari Telles:** sabe,  
   
 

### 00:56:36

   
**Marcelo Rodrigues (Marcelinho):** É uma lista de contratos,  
**Sergio Orugian Scudelari Telles:** eh, de assinatura.  
**Marcelo Rodrigues (Marcelinho):** né? Ele a gente não tá preparado para uma lista de contratos hoje,  
**Sergio Orugian Scudelari Telles:** É, em benefícios, eu sei que a gente recebe uma lista,  
**Marcelo Rodrigues (Marcelinho):** realmente.  
**Sergio Orugian Scudelari Telles:** acho que não, eh, é, são três contratos, né? A gente recebe benefícios. Tem até um e-mail aqui de exemplo, mas essa é uma dúvida minha também, sabe? Porque essa parte de contrato é algo que vai acontecer quando a gente adicionar o cartão de crédito na  
**Marcelo Rodrigues (Marcelinho):** Put, bem observado.  
**Sergio Orugian Scudelari Telles:** jornada.  
**Marcelo Rodrigues (Marcelinho):** Não pensei nisso. É verdade. Hoje a nossa estrutura não suporta. Até a tela do MDO mesmo não mostra. Só mostra um campo lá com valor.  
**Sergio Orugian Scudelari Telles:** Tá. E autoecut é um contrato que eu recebo por e-mail se eu contratar.  
   
 

### 00:57:22

   
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Sergio Orugian Scudelari Telles:** OK. Tá bom.  
**Marcelo Rodrigues (Marcelinho):** É assim, ah, em autoequity existe o conceito de múltiplos contratos, mas não na mesma operação de fato. Por exemplo, a gente tem uma modalidade top aditivo, então a gente tem dois contratos ativos, mas de fato o contrato que eu tô gerando é um só, é só o do aditivo, porque o contrato original ainda existe, né? Então eu não, na mesma originação eu não levo dois.  
**Sergio Orugian Scudelari Telles:** Tá.  
**Marcelo Rodrigues (Marcelinho):** Então isso aqui precis alterar mesmo.  
**Sergio Orugian Scudelari Telles:** Edu. Você concorda com essa dúvida?  
**Eduardo Costa:** sobre número de contratos.  
**Sergio Orugian Scudelari Telles:** Não, que seriam múltiplos contratos?  
**Marcelo Rodrigues (Marcelinho):** É, pelo que eu entendi,  
**Eduardo Costa:** Ah, então  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** É.  
**Eduardo Costa:** No.  
**Marcelo Rodrigues (Marcelinho):** É, pelo que eu entendi lá que vai ter o contrato guarda-chuva e a gente vai pro lugar embaixo lá deles, principalmente porque a gente não, a gente tá fazendo dois em um, né?  
   
 

### 00:58:15

   
**Marcelo Rodrigues (Marcelinho):** A esteira, a gente tá falando de auto equity, a gente tá oferecendo um produto junto que é cartões. Então, inevitavelmente você tem dois contratos na imagina. Acho que tem muito a ver com essa aqui, né? A gente precisa gerar dois contratos separados também, né? Se isso daqui, se vai, se essa premissa se confirmar, aí não tem o que fazer, né? Aí a gente tem que duplicar mesmo,  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** Porque a gente vai ter um obrigatoriamente um que é da BSP, né? O número que a gente gera na BSP. Inclusive, onde é que a gente vai bater para gerar esse número? A BSP que vai centralizar tudo, né? provavelmente, porque hoje eles gera um ar e um número, né? E aí a gente vai ter alguma algum outro número gerado lá pela pro BSP Contracts, provavelmente. Ч.  
**Sergio Orugian Scudelari Telles:** Beleza, temos dúvidas.  
   
 

### 00:59:17

   
**Sergio Orugian Scudelari Telles:** Eu vou falar com a Lu para entender como que a gente esclarece, tá, o mais rápido possível essas dúvidas, o que que ela quer fazer. Uma agenda mais deduzidas com a Gabi, por exemplo, e com Igor, que a gente precisa fazer essa definição, né?  
**Marcelo Rodrigues (Marcelinho):** Sim, concordo. M.  
**Eduardo Costa:** É, e eu acho que alguma delas talvez o pessoal não vai saber responder de baixo pronto. Eu não sei se dentre aqueles canais de crédito se tem algum mais reduzido assim com as pessoas chave que às vezes dera para compartilhar, sabe, alguns itens, tal, ver se alguém já consegue ser respondendo de forma. Eh, e aí eu acho que sobre auto e esse projeto talvez seja legal já começar a criar meio que algum algum  
**Sergio Orugian Scudelari Telles:** Так.  
**Eduardo Costa:** documento, sabe? Que talvez um primeiro momento a gente vai colocar essas dúvidas e condições do tipo, ah, dado um primeiro cenário, a gente entende que se fosse por esse caminho vai ter que fazer cisto, etc. Mas depois, conforme o projeto andar, acho que esse mesmo documento, a gente pode ir centralizando ali alguns materiais e tudo mais. Então, acho que vai ser bom para ter o acompanhamento e essas informações centralizadas. Alguma página no complic, por exemplo.  
   
 

### 01:00:36

   
**Eduardo Costa:** Aí a gente pode ajudar também complementar ali, revisar e etc. Amen.  
**Marcelo Rodrigues (Marcelinho):** Aí eu não sei se a gente tem alguma coisa de a questão da aprovação do limite, né, Ed? Tava pensando aqui pring, na hora que a gente manda para pring, a gente sempre topa o limite, né? Será que isso aí poderia influenciar alguma coisa ali na calculadora? A gente tem que reduzir o limite e reprocessar a calculadora.  
**Eduardo Dias:** esse ponto que eu ia trazer aqui também, por isso que eu tinha levantado aquele aquela preocupação ali em relação ao limite, eh, porque, por exemplo, se a gente pegar aqui autofim, que é o fluxo de first low, eh, 50% das simulações que chegam em pricing, elas usam um end point que a gente chama aqui de max requestable. Basicamente esse de point ele calcula o valor máximo que eu posso ofertar pro cliente.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Dias:** Então não tem sobra, ele tá rapando assim tudo que ele pode aqui na Creditas mesmo. Então para esse fluxo de auto eh de auto first low não teria essa sobra que vocês tinham comentado no início, sabe? Só num caso de refim. M.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Sergio Orugian Scudelari Telles:** Go\!  
**Marcelo Rodrigues (Marcelinho):** é que eu acho que vai vai mexer nesse mecanismo. Eu acho que a gente vai ter que mexer em calculador aqui, provavelmente, realmente, mais por causa disso, né?  
**Sergio Orugian Scudelari Telles:** OK, pessoal, acho que deu tempo. Eh,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Eduardo Costa:** Bom, mas é isso, é muitas dúvidas, né? A gente tá acho que na nessa fase de discovery, etc. Então acho que é normal.  
**Sergio Orugian Scudelari Telles:** não. Perfeito.  
   
 

### A transcrição foi encerrada após 01:02:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr