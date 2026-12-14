# ð Observações  

 mai. 11, 2026

## \[OL/AAH\] Refinamento Técnico

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com)

Anexos [\[OL/AAH\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA1MTFUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?usp=drive_web&tab=t.lytgcdcm9gmk) 

  
  

### Resumo

Reunião alinhou estratégias para nova esteira com foco em aumentar use cases e integração do Segment.  
  
**Estratégia e Nova Esteira**  
Equipe priorizou o aumento de use cases na nova esteira para validar o fluxo. O fluxo de fallback será mantido como estado temporário sem investimentos técnicos adicionais.  
  
**Implementações Técnicas Priorizadas**  
Decidiu-se implementar a busca de opt-in para cartões agora para evitar débito técnico futuro. O cartão seguirá habilitado por padrão para maximizar a conversão de contratos.  
  
**Integração e Alinhamento Cross**  
Priorizou-se a integração com Segment para análise de funil e a melhoria da visibilidade cross-times. Reforçou-se a necessidade de alinhar o processamento de contratos via CCB Mãe.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Adicionar Tag Backoffice: Abrir PR para adicionar tag no backoffice, sinalizando informação de opt-out/opt-in de cartão.
  - \[Tatiana Nogueira\] Questionar Cartões: Questionar Gabi sobre a decisão de padrão de opt-in/opt-out de cartões e o impacto no crédito.
  - \[Gustavo Bertolino\] Criar Card Biometria: Tirar print e criar card no backlog para o erro 500 que prende o usuário na tela de biometria.
  - \[Marcelo Rodrigues (Marcelinho)\] Buscar Task Imutabilidade: Pegar task sobre imutabilidade e versionamento de mudanças de workflow no backlog.
  - \[Renato Filippelli\] Entender CCV: Adquirir conhecimento sobre o conceito de CCV Mãe.
  - \[Renan Santos\] Discutir Reunião: Conversar com Ronaldo sobre implementar uma cerimônia. Criar reunião cross-tribo para visão de projetos.

  
  

### Detalhes

  - **Discussão sobre Fluxo de Fallback e Casos de Negação**: A equipe discutiu o fluxo de fallback, decidindo que qualquer negação na nova esteira seria enviada para a esteira antiga. Foi acordado que não valeria o esforço em adicionar novas regras ou filtros complexos para o fluxo de fallback, pois este é considerado um estado temporário, embora possa durar um bom tempo ([00:00:46](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.xy1h9xgz1wj8)). Aurelio Saraiva afirmou que o foco principal deve ser aumentar o número de \*use cases\* na nova esteira para validar o fluxo, em vez de investir tempo no \*fallback\* ([00:01:53](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.fohfrqv8k8mj)).
  - **Estratégia para Aumentar o Volume de Leads na Nova Esteira**: Aurelio Saraiva enfatizou que o objetivo deve ser aumentar o número de \*use cases\* na nova esteira, o que aumentaria o volume de leads sem a necessidade de aumentar a porcentagem de leads enviados ao \*fallback\*. Isso envolve a remoção de restrições para permitir que mais leads passem pela nova esteira e validem o fluxo. Ao aumentar o número de recursos no filtro, o volume de leads pode aumentar significativamente, como, por exemplo, de 50 para 300 ou 1500 leads diários, dependendo das travas removidas ([00:01:53](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.fohfrqv8k8mj)).
  - **Conforto com o Volume de Contratos e a Continuidade do Fallback**: Renato Filippelli expressou preocupação sobre se todos estavam confortáveis com o número de contratos fechados em um mês, que foi um ([00:02:48](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.gecos19yeh4f)) a um ([00:03:54](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.sktgx74oa2vi)) a mais rápido do que o esperado ([00:02:48](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.gecos19yeh4f)). Aurelio Saraiva sugeriu que a porcentagem de leads para a nova esteira poderia ser desligada, focando em \*use cases\* como vistoria. Renan Santos relembrou que o objetivo da primeira entrega (V1) era testar a arquitetura, e como um contrato já foi fechado, o objetivo foi atingido, mas sugeriu manter o \*fallback\* ligado por mais uma semana para uma comparação de volume mais justa ([00:03:54](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.sktgx74oa2vi)).
  - **Análise dos Indicadores de Desempenho da Nova Esteira**: Renan Santos analisou os indicadores, observando que o volume baixo inicial e problemas corrigidos no início impactaram os dados. A taxa de ofertas mais baixa foi atribuída à falta de uma mensagem de \*inback\* para o cliente retornar à esteira. O maior \*not customer\* faz sentido, pois a nova esteira é mais curta, enquanto a anterior exigia mais etapas ([00:04:50](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.3d0rc6k7wg11)).
  - **\*\*Preocupações com a Formalização e o Volume de \*Use Cases\*\*\***: A formalização na nova esteira é mais restritiva em comparação com a esteira antiga, que tem um processo mais manual ([00:05:46](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.6btw62yn77r6)). Renato Filippelli concordou que o foco deve ser aumentar os \*use cases\* ([00:06:45](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.l4i2jkf37hmy)).
  - **Próximos Passos e Integração com Cartões de Crédito**: Os próximos passos incluem a integração com cartões de crédito. Gustavo Bertolino informou que já está trabalhando no front-end, revisando os componentes da esteira atual e o fluxo de oferta ([00:06:45](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.l4i2jkf37hmy)).
  - **\*\*Discussão sobre a Busca de Informações de \*Opt-in\* na Tela de Oferta\*\***: Vinicius Rodrigues questionou a necessidade de buscar informações de \*opt-in\* na LAP na tela de oferta, visto que o \*opt-in\* só é persistido após a escolha da oferta, e o usuário não volta para essa tela. Renan Santos explicou que isso seria útil no futuro, caso a edição de oferta seja permitida, para garantir que a opção do usuário (marcada ou desmarcada) seja mantida, evitando a geração de um contrato de cartão não desejado ([00:08:05](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.n8lrtehzl3q0)).
  - **\*\*Prioridade da Implementação da Busca de \*Opt-in\*\*\***: A prioridade para a implementação da busca de \*opt-in\* é baixa, mas o time concorda em implementá-la agora para evitar débito técnico futuro e por estarem no contexto. Renato Filippelli e Marcelo Rodrigues (Marcelinho) apoiaram a ideia de deixar a parte técnica pronta para quando a edição de proposta for viabilizada ([00:09:15](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.gdhmr9z59aw7)) ([00:11:15](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.s0qx30y7mif1)).
  - **Mecanismo de Persistência do Opt-out de Cartões**: Foi esclarecido que o atributo de \*opt-out\* existe na LAP. O comportamento padrão é que a oferta de cartões venha habilitada (\*true\*). Quando o usuário desmarca a opção (\*opt-out\*), o valor é salvo como \*false\* na LAP no momento da escolha da proposta ([00:10:20](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.c1xbog70zuaj)) ([00:12:21](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.aktt3cqon7sh)).
  - **Regra de Adesão ao Cartão: Escolha na Proposta**: A adesão ao cartão ocorre no momento da escolha da proposta, replicando a experiência da esteira antiga, apesar de o \*design\* original sugerir um \*pop-up\* de confirmação. Renan Santos orientou a equipe a replicar a experiência da esteira antiga, que não atualiza a tela no \*opt-out\*, mesmo que tecnicamente seria possível ([00:12:21](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.aktt3cqon7sh)).
  - **Comunicação com o Backend para Persistência**: A persistência dos dados de adesão (\*opt-in\*/ \*opt-out\*) não é feita diretamente na LAP a partir do \*front-end\*; ela passa por um \*endpoint\* no BFF, que se comunica com o \*proposal\* para salvar os dados ([00:13:04](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.rxpwjigfwsin)).
  - **Adesão Padrão e Preocupação com o Cliente**: Ficou decidido que o cartão vem habilitado por padrão (\*default\*). Tatiana Nogueira expressou preocupação com a experiência do cliente, que poderia reclamar de querer remover o cartão, sugerindo que a habilitação por padrão é para facilitar a análise de crédito, independentemente da vontade inicial do cliente ([00:13:44](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.48tzybfd3emx)).
  - **Processo de Não Adesão e Descarte de Lead**: O cliente que não quiser o cartão verá a cláusula no contrato e poderá optar por não assiná-lo. Não assinar o contrato levaria ao descarte do lead. Renan Santos explicou que o \*opt-out\* habilitado por padrão é proposital, visando aumentar o número de pessoas que avançam no fluxo, mesmo sem ler completamente o contrato ([00:15:20](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.ocbjddioln6k)).
  - **Risco de Descarte de Leads e Necessidade de Refluxo**: Marcelo Rodrigues (Marcelinho) levantou a preocupação de que a decisão de incluir o cartão por padrão pode levar ao descarte de leads na nova esteira, diferentemente da antiga que tem um fluxo manual. Isso pode forçar a priorização de um refluxo (como a edição da oferta) para permitir que o cliente altere a opção do cartão antes de assinar o contrato ([00:17:50](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.1ieqmxuhrnj8)) ([00:18:53](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.uyo3csy6xczm)).
  - **Alerta sobre o Impacto da Adesão Padrão de Cartões**: Renan Santos concordou que o risco de descarte devido ao cartão deve ser avaliado com base em dados para justificar a priorização de um refluxo. Marcelo Rodrigues (Marcelinho) sugeriu alertar o time para monitorar o número de desistências causadas pelo cartão, com a possibilidade de desligar a funcionalidade se o impacto for alto ([00:19:32](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.fdc02oybh2c2)). Tatiana Nogueira enviou uma mensagem para a pessoa responsável para questionar a decisão ([00:20:56](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.demkfusyf2lx)).
  - **Revisão da Configuração do Workflow do Jira**: Renan Santos identificou uma complicação no \*workflow\* do Jira ao tentar trocar o tipo de uma \*issue\* (Spike para outro tipo), pois elas estavam em \*workflows\* diferentes, exigindo múltiplas confirmações ([00:21:33](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.k2373ebudf6x)). Este problema é um detalhe de configuração do projeto ([00:23:04](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.lsqcx6vzpiao)).
  - **Atualização do Backoffice e Status da LAP**: Renato Filippelli levantou a necessidade de atualizar o \*backoffice\* com informações de \*opt-in\*/ \*opt-out\* de cartão ([00:23:52](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.dwa9bbydnqxo)). Aurelio Saraiva afirmou que não há nada consumido no \*backoffice\* sobre o \*opt-out\* de cartão e que o status atualizado do \*product\* precisaria de uma \*tag\* para sinalizar a informação ([00:24:34](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.qsijm7p7ghdk)).
  - **Ajuste na Exibição do Status no Backoffice**: Aurelio Saraiva explicou que o \*backoffice\* atualmente exibe a \*step\* da LAP, mas precisa exibir o status total quando o \*lead\* é pago ou descartado, substituindo a \*step\* pelo \*status\* para evitar confusão ([00:25:33](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.eh1t0b2kjl2r)). Renan Santos sugeriu que esta melhoria seja tratada separadamente, sendo uma sugestão a ser passada para o time responsável via Slack, por ser um ajuste simples ([00:26:16](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.g6z5cc932u6f)).
  - **Próximos Passos: Integração com Segment**: Renan Santos mudou o foco para a integração com Segment ([00:27:03](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.2gxvc23k616c)). A estratégia será usar o \*event track\* no \*web\* e passar as informações via \*custom props\* para os \*widgets\*, centralizando a emissão de eventos ([00:28:05](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.99vs0eylbl9r)). O mapeamento de eventos está padronizado, focando em \*page view\* e \*form button clicked\* ([00:29:10](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.hcnqwkiryinh)).
  - **Escopo da Entrega do Segment e Dependências**: O escopo da entrega do Segment é predominantemente \*front-end\*, com algumas previsões de trabalho no BFF ([00:30:16](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.1g7gm68luws1)). A implementação é urgente porque a falta desses eventos está atrasando a análise de funil ([00:31:21](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.3csww290tnkw)).
  - **Melhoria na Identificação do Produto no Visualizador de LAP**: Gustavo Bertolino relatou que leads descartados e enviados ao \*fallback\* mantêm o mesmo \*product\* (\*auto equity\*) no \*backoffice\* ([00:31:21](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.3csww290tnkw)). Foi sugerido adicionar uma \*label\* (\*nova esteira\* ou \*antiga\*) ao \*product\* para diferenciá-los no visualizador de LAP. Tatiana Nogueira concordou que a diferenciação é necessária no visualizador de LAP, mas não em decisões assistidas ([00:32:47](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.999xt21e6e8g)).
  - **Dúvida sobre Tratamento de Erro na Tela de Biometria**: Gustavo Bertolino levantou uma dúvida sobre a experiência do usuário na tela de biometria quando o serviço retorna erro 500, pois o usuário fica preso em um \*reload\* sem mensagem de erro ([00:34:22](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.9bkwt9k31gdv)). Ele sugeriu uma tela de erro para informar o cliente e permitir que eles tentem recarregar a biometria, visando uma experiência mais fácil ([00:35:17](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.9a120d1vhzyi)) ([00:36:46](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.quxets6ggeu8)).
  - **\*\*Discussão sobre o Foco e a Prioridade de \*Use Cases\*\*\***: Renato Filippelli expressou uma sensação de que a equipe não estava focada no essencial: aumentar os novos \*use cases\* ([00:38:15](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.dtsfizu2ehi5)). Renan Santos explicou que o foco da equipe de arquitetura e orquestração é a integração de cartões e o Segment. A criação de novos \*use cases\* (vistoria, renda e residência) está distribuída entre outros times (\*Trust\* e \*User Assets\*) ([00:39:09](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.eei3ovqj23e7)).
  - **Visão Geral dos Próximos Desenvolvimentos e Prioridades**: Renan Santos deu um panorama sobre os projetos dos outros times (aumento de contratos automáticos no \*Q2\*, garantidor e débitos no \*Q3\*) e o papel da orquestração ([00:40:22](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.gxeyvt9iaeaz)) ([00:42:14](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.27jd7okss3z9)). A preocupação da equipe de arquitetura e orquestração deve ser com a imutabilidade e o refluxo, que são complexidades técnicas que precisam ser abordadas em breve ([00:45:29](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.tw0d5zwjvevn)) ([00:48:13](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.r5k37o4qwh37)).
  - **Alinhamento e Comunicação com Times Parceiros**: Foi reconhecida a necessidade de um alinhamento mais claro com os times responsáveis pelos \*core components\*. Marcelo Rodrigues (Marcelinho) e Renato Filippelli enfatizaram que a dependência mútua exige que a equipe acompanhe o progresso dos outros times para evitar atrasos na entrega ([00:52:04](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.quehi9s1j5vo)) ([00:54:14](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.mdqdhiol4jax)). O alinhamento semanal com \*components\* foi identificado como o lugar para levantar essas questões e garantir uma melhor visão \*cross-times\* ([00:52:04](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.quehi9s1j5vo)) ([00:55:57](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.8gyy11p6rf6k)).
  - **Discussão sobre CCB Mãe e Backlog**: A conversa abordou a questão do CCB Mãe, que é central para o histórico antigo e o backlog de trabalho. Há uma preocupação de que, se a esteira antiga tiver que passar inteiramente pelo backlog, a situação do backlog será desafiadora. A expectativa é entender melhor a funcionalidade do CCB Mãe ([00:58:37](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.xzozsiiibtvr)).
  - **Estrutura de Contratos e Aditivos**: Marcelo Rodrigues (Marcelinho) explicou que não haverá mais contratos diretos, mas sim uma CCB (Cédula de Crédito Bancário) que funciona como linha de crédito, sob a qual existe o crédito com garantia veicular ([00:58:37](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.xzozsiiibtvr)). Renan Santos perguntou se isso significa ter um modelo CCB Mãe e um modelo CCB Filho no ClickSign, ao que Marcelo Rodrigues (Marcelinho) respondeu que são dois modelos que precisam ser processados simultaneamente, e agora tudo é tratado como aditivo. O objetivo é que tudo gere a CCB Mãe, e o processo já nasça com esses dois contratos ([00:59:25](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.d8i4z4bqhme0)).
  - **Funcionamento de Aditivos e Funding**: Renato Filippelli indicou que a intenção é trabalhar todos os aditivos no mesmo fundo, mantendo o contrato sempre atualizado em vez de completá-lo ou cancelá-lo ([01:00:03](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.cvm76or8wtap)). Gustavo Bertolino levantou a questão de duas sessões de funding, mas Marcelo Rodrigues (Marcelinho) não soube confirmar como isso funciona no funding, acreditando que a sessão possa ser apenas do crédito ([00:59:25](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.d8i4z4bqhme0)). A lógica é similar ao aditivo Top Up, já existente, que deverá permanecer ao lado desse novo modelo ([01:00:03](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.cvm76or8wtap)).
  - **Visão Cross e Comunicação Inter-Times**: Renan Santos enfatizou a importância de ter uma visão cross entre os times, sugerindo que valeria a pena conversar com Ronaldo sobre a reintrodução de cerimônias como o "Monfle da Tribo", onde todos os membros da tribo discutiam suas atividades. Eles observaram que se afastaram da prática de acompanhar o trabalho uns dos outros após a primeira entrega. Renan Santos incentivou a equipe a procurar Renato Filippelli em caso de dúvidas sobre o que os outros times estão fazendo ([01:00:03](https://docs.google.com/document/d/1QFvWsrUUkwaXcI915bfxg4aSOATHH9Io1oCzZHynfo4/edit?ouid=108913238464406425154#heading=h.cvm76or8wtap)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Xa3FXIlY3KO-QKqM8DQDDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 11 de mai. de 2026

## \[OL/AAH\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** Renato falou, mas não tem nada para fazer do fall que lá aquela a gente colocou tudo para jogar pra Nova Estena, mas por exemplo quem for negado ou outro cenário ali a gente vai fazer. Eu não lembro o que que a gente decidiu,  
**Renato Filippelli:** Ora  
**Tatiana Nogueira:** Renan.  
**Renan Santos:** Hoje a gente decidiu que qualquer negativa na nova foi  
**Tatiana Nogueira:** Manda esse esse eu sei,  
**Renan Santos:** aberto.  
**Tatiana Nogueira:** mas é uma coisa que a gente deveria contemplar agora para corrigir ou não deixa assim mesmo?  
**Renan Santos:** Não,  
**Tatiana Nogueira:** Corrigir não, né?  
**Renan Santos:** se a gente eh se a gente tiver um,  
**Tatiana Nogueira:** Mas enfim,  
**Renan Santos:** por exemplo, lá na análise de fallback lá, leades que fizeram o fall,  
**Tatiana Nogueira:** evoluir.  
**Renan Santos:** se eles pegarem lá que tem, sei lá, 30% deles que estão sendo reprovado em análise de crédito e a gente vê que eles também foram reprovado análise de crédito aqui, vale a pena o filtro. Vale a pena a gente filtrar aqui, já que quando for análise de crédito reprovada,  
**Tatiana Nogueira:** Uhum.  
**Renan Santos:** talvez eu já reprove. Vocês esperam?  
**Tatiana Nogueira:** Mas não tá tendo custo dobrado.  
**Renan Santos:** Não tem custo não. Teria mais custo para nós,  
   
 

### 00:00:46

   
**Tatiana Nogueira:** Uhum.  
**Renan Santos:** na verdade, na época ter feito dessa forma, né?  
**Tatiana Nogueira:** Uhum.  
**Renan Santos:** a gente acabou reduzindo o escopo para ter um custo menor.  
**Tatiana Nogueira:** É, ô, ô, Renato, eu acho que assim, se tivesse alguma coisa para fazer, seria isso, sabe, de eh da gente criar uma regra para não mandar para nós ter alguns perfis determinados. Só que como o fluxo de fallback é algo temporário, é um temporário que vai durar um tempo, um bom tempo, né? Mas como é temporário, eu acho que não vale esforço em fazer mais coisas. Acho que talvez possa surgir alguma coisa do tipo, putz, eu não tô conseguindo, vou olhar os resultados do fallos clientes, tá sendo a mesma coisa do que descartar. Aí pode ser que a gente tenha alguma ideia de fazer algum ajuste na nessa experiência para tentar contornar o pro cliente seguir com a gente, mas a princípio não tem nada. Yeah.  
**Aurelio Saraiva:** Então, eh, acho que eu acho que eu nesse ponto que eu assim que eu tava comentando, sabe? Não vale a pena o esforço da gente investir tempo no fall. O fallck a gente já fez, sabe? É assim, eu não quero aumentar o percentual do do de para mandar pro Fallback, né?  
   
 

### 00:01:53

   
**Aurelio Saraiva:** Eh, o que a gente tem que fazer é aumentar o número de case. Se eu aumento o número de case, eu vou tirar uma trava de lá que vai aumentar o número de lead. Eu não aumentei o percentual, mas eu aumentei o percentual sobre a esteira como todo, como o Renan comentou ali, né? A medida que eu vou aumentando o número de recursos ali lá no filtro, né, que a gente tem, né? Então, por exemplo, hoje tá passando 50 L por dia, vamos supor, né? A partir do momento que eu tirar vistoria, esse número de 50 L por dia pula para 300, sabe? A partir do momento que eu colocar eh endereço, esse número agora pula para 1500, porque é é somatória de de combinação,  
**Renato Filippelli:** M.  
**Aurelio Saraiva:** sabe? Ou seja, eu aumento o percentual de pessoas, eu aumento percentual não, eu aumento a quantidade de pessoas que passam na nova esteira para validar todo o fluxo sem me preocupar com em aumentar aumentar a esteira, sabe? Então, eh eh se eu mantenho esse ritmo, né,  
**Renato Filippelli:** Ora  
   
 

### 00:02:48

   
**Aurelio Saraiva:** eu não preciso me preocupar em criar um monte de filtro para FBEC. Porque o FBEC tá sempre num número muito baixo em relação ao percentual da originação como um todo.  
**Renan Santos:** Boa. Beleza. Então, indo aqui pro a  
**Marcelo Rodrigues (Marcelinho):** Até porque a experiência é ruim, né?  
**Aurelio Saraiva:** É, então é o porque senão se a gente quiser começar a resolver aí a gente depois começa a querer resolver também. Ah, vamos sincronizar documento agora com cor para reduzir time. Ah, vamos sincronizar agora a política para poder reduzir time. Agora vamos. Aí a gente começa trabalhar em manter sincronização com o core ali e a gente não vai sair do lugar porque o negócio é complexo, né?  
**Marcelo Rodrigues (Marcelinho):** Exato. Yeah.  
**Renato Filippelli:** É, minha preocupação é se todos estão confortáveis com um contrato em um mês. Só isso.  
**Renan Santos:** Quanto a isso, sim, tá? Foi até foi até mais rápido do que a gente esperava,  
**Renato Filippelli:** Não,  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** tá?  
**Renato Filippelli:** estamos  
**Renan Santos:** A ideia era dois contratos para um volume alto em um mês inteiro  
   
 

### 00:03:54

   
**Renato Filippelli:** M.  
**Renan Santos:** estimativo.  
**Aurelio Saraiva:** Assim, eu eu tô tão confortável, Renato, assim, que por mim poderia desligar o percentual, sabe?  
**Renan Santos:** Esse esse é  
**Aurelio Saraiva:** Por mim poderia poderia desligar o percentual. Por quê? Eu poderia desligar o percentual, deixa voltar lá para esteira antiga.  
**Renan Santos:** o  
**Aurelio Saraiva:** Vou focar aqui agora na na vistoria e e outros use case e aí eu volto a habilitar novamente o processo. Poderia, sabe? Mais aí,  
**Marcelo Rodrigues (Marcelinho):** Ah, inclusive fiquei até em dúvida nisso se a gente não ia fazer isso  
**Renan Santos:** ia eu ia eu ia relembrar o objetivo da nossa  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Renan Santos:** primeira entrega, né, da V1, que era testar a arquitetura. A gente queria fechar um contrato para garantir que a arquitetura funcione de ponta a ponta.  
**Marcelo Rodrigues (Marcelinho):** Isso tá caçada.  
**Renan Santos:** A gente já vagadou com um contrato,  
**Marcelo Rodrigues (Marcelinho):** Eu acho que até seria melhor a gente  
**Renan Santos:** então poderia, tá, desligar o percentual a  
**Marcelo Rodrigues (Marcelinho):** já pra gente visitar aí, porque a gente viu que tem números menores que a esteira antiga.  
   
 

### 00:04:50

   
**Marcelo Rodrigues (Marcelinho):** Eu acho que seria muito melhor,  
**Renan Santos:** Mas então vale vale deixar para entender,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** tá? Porque tem dois pontos ali. A gente começou a o começou com alguns problemas, né,  
**Marcelo Rodrigues (Marcelinho):** Ah, tá.  
**Renan Santos:** que a gente corrigiu depois para questão de comunicação e e o volume muito baixo ainda para  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** fazer uma comparação eh justa, né? Então acho que mais uma semana, talvez na próxima semana ali para ter esses dados, acho que ajuda, tá? Mas oferta eh faz sentido tá baixo lá que a gente falou, o cliente não tinha não tinha o imback, né, a mensagem para ele voltar pr pra esteira. Então, pode ser por isso que não voltou. Tem a questão do tempo maior também é mais factível a pessoa desistir porque a gente leva mais tempo para levar ele para oferta. O nor customer ser maior faz sentido porque é a nossa esteira mais curta. Na anterior a pessoa tem que fazer um monte de outras coisas para conseguir chegar no customer, que é o fechar a pasta, né? Então o nosso é é mais prático para quem chega. E eu acho que aquela porcentagem tá estranha porque a gente passou muito pouca gente que passou por oferta, na verdade não, né?  
   
 

### 00:05:46

   
**Renan Santos:** Todo mundo que passou por oferta foram nove nove pessoas que a gente viu ali, né? Eh, tá dando a entender que a maioria deles passou por custer também. Não acho que seja o caso ali dele. O a gente sabe de alguns casos que não chegaram, né? Não, não, não avançaram dados dos dos outros dados e tal, mas eu não lei um por um ali para entender. E o e o último lá é o formalization, né, que aí no nosso aí não sei a comparação se aquele percentual é só de ouro da ser antiga ou se é um geral da ser antiga. Geral da ser antiga vai passar muito mais formalização porque é manual. O nosso é bem mais recetivo.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** Acho que é mais entender esses casing.  
**Marcelo Rodrigues (Marcelinho):** Último ponto. É, no fim acho que a gente vai deixar ligado sempre, né? Porque aí vem cartões, a gente quer validar, a gente entrega outro negócio,  
**Renan Santos:** É boa.  
**Marcelo Rodrigues (Marcelinho):** quer validar.  
**Renan Santos:** Eh, Renato, confortável, então.  
**Renato Filippelli:** Não,  
**Renan Santos:** Tranquilo.  
**Renato Filippelli:** mas tudo bem. Eu acho que a gente de fato tem que aumentar o uso case.  
   
 

### 00:06:45

   
**Renato Filippelli:** Quero ver se a esteira bombar aí. Acho que é o foco é esse  
**Renan Santos:** Boa. Mas é que agora se a gente aumentar a gente não tem ganho especificamente,  
**Renato Filippelli:** mesmo.  
**Renan Santos:** tá? A gente vaiar mais leídos para um ganho pequeno ainda. Em algum momento a gente vai aumentar pós novos de cas daí acho que vale mais a pena. Boa. Seguindo então pros próximos passos que a gente tem, integração com cartões. Eh, Vini e Gustavo já refinaram, já criaram as tesão puxando algumas. Eh, pelo que a gente conversou até então, acho que de dúvidas aqui tem só a questão do do lado de cartões lá, que é o evento que eles vão emitir, né? Mas do que é nosso aqui, vocês têm alguma dúvida ou tá tudo tudo fechadinho?  
**Gustavo Bertolino:** É, ali do front já peguei ali o os componentes, o o que já tem lá na esteira atual. Aí eu já tô vendo o que a Mari já fez lá no naquele fluxo de oferta para entender o fluxo ali e já começar a trabalhar em cima do do front propriamente, tá?  
**Vinicius Rodrigues:** Tem tem um ponto, Renan, que eu sobre o fronte, é que é sobre aquela aquela tesque lá que eu criei por último que a gente na tela de oferta deve bater na lap para buscar se o team,  
   
 

### 00:08:05

   
**Renan Santos:** M.  
**Vinicius Rodrigues:** lembra aí que a gente conversou ali para entender se realmente era necessário. Eh, ponto de vista prático não faz sentido, né? Porque a tela de oferta eh quando você entra nela pela primeira vez, não tem optim pré-persistido na Lap e você só persiste depois que você escolhe uma oferta. E uma vez que você escolhe a oferta, você não volta mais na você não volta mais para essa tela. Aí se você comentou que isso vai ser útil no futuro. Você sabe exatamente o porqu a gente  
**Renan Santos:** Ja. Eu eu não sei quando vai chegar esse futuro, mas seria no caso de permitir a edição de oferta.  
**Vinicius Rodrigues:** Aí,  
**Renan Santos:** Quando a gente permitir, passar a permitir edição de oferta, eh o ideal é que a gente tivesse mostrar sempre que o usuário já já escolheu. Então ele foi lá, passou pra tela de oferta, deu opt out, desmarcou e seguiu a esteira e decidiu lá no final que ele quer alterar a oferta. ideal que tivesse marcado para não confundir o usuário, senão a gente corre o risco de gerar um contrato de cartão para ele, sendo que ele desmarcou antes, sabe? Cara, muito baixo o usase. Eh, hoje não tenho nenhuma ideia de volume que teria isso, não acho importante, tá?  
   
 

### 00:09:15

   
**Renan Santos:** Eh, eu só só eu só acho legal a gente puxar agora porque a gente já tá com o contexto agora. Eu preferia daí já deixar isso meio pronto do que deixar um débito pro futuro sobre isso. Mas também se débito pro futuro é de cartões ou é de offer ali, não seria nem nosso, tá? Então para mim bem baixa a prioridade assim,  
**Renato Filippelli:** Eu  
**Renan Santos:** se isso for sei lá o prazo depois cara deixa por último ali. Se der tempo, a gente faz, se não der faz. Não sei que que vocês acham aí, Marcelinho, Renato, Aurélio, Так.  
**Renato Filippelli:** acho que essa parte de de editar proposta é um ponto somente técnico de a gente viabilizar, tá? Então assim,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renato Filippelli:** não teria nada de além de de possibilitar tecnicamente essa edição. Tem o processo hoje seria atualizar la para isso. Então se tiver tudo pronto para quando chegar essa parte acho melhor meu ponto de  
**Gustavo Bertolino:** Угу.  
**Renato Filippelli:** vista.  
**Marcelo Rodrigues (Marcelinho):** LAP.  
**Vinicius Rodrigues:** Não, o o a existe o atributo na LAP, mas esse atributo ele vai ser persistido nessa tela de oferta. Então não faz sentido buscar uma informação que é nula.  
   
 

### 00:10:20

   
**Vinicius Rodrigues:** A gente já sabe que é nula.  
**Marcelo Rodrigues (Marcelinho):** Não, mas eu falo do optout, tipo,  
**Renan Santos:** Isso.  
**Vinicius Rodrigues:** Então temos temos o campo na lap.  
**Renan Santos:** Ele tá na lap. Quando o usuário chegar na tela pela primeira vez,  
**Marcelo Rodrigues (Marcelinho):** tá?  
**Renan Santos:** ele vai est nulo, porque ele nunca deu um opt out. Ou na verdade não deveria ser nulo, né? Ele devia ser true por padrão, mas  
**Gustavo Bertolino:** É, ele vai ser por padrão porque sempre no carregamento vai vir a oferta ali de cartões,  
**Renan Santos:** poderia  
**Gustavo Bertolino:** né? Já tipo, já já checa eh dado chequinho ali.  
**Vinicius Rodrigues:** M.  
**Renan Santos:** isso. Mas na prática não faz diferença porque o pelo menos na esteira atual obrigatoriamente esteira atual pelo menos agora na esteira nova ele obrigatoriamente vai escolher uma oferta. Ele tem que escolher uma oferta, ele não consegue pular. Então quando ele escolher vai salvar de qualquer forma. Mas o ponto Marcelinho aqui eu vou salvar, por exemplo, não, ele vai marcar, ele vai dar opt, vou salvar como falso na lap. Eh,  
**Marcelo Rodrigues (Marcelinho):** Sì.  
**Renan Santos:** no futuro, quando tiver uma opção de edição de oferta e ele voltar para essa tela, eu vou mostrar marcado de novo.  
   
 

### 00:11:15

   
**Renan Santos:** Quando ele salvar a oferta, ele corre o risco, tipo, cara, é um probleminha de experiência que talvez aconteça, mas eu eu concordo com o Renato ali, tipo, eu já resolveria agora para não ter que pensar nisso no futuro, tá?  
**Vinicius Rodrigues:** Não, boa.  
**Renan Santos:** Algo relativamente  
**Vinicius Rodrigues:** É só buscar.  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Vinicius Rodrigues:** Acho que a dúvida mesmo foi só levantar eh qual qual que era esse case que ia surgir no  
**Renan Santos:** simples.  
**Vinicius Rodrigues:** futuro. Então agora ficou claro que é porque potencialmente vai ter uma edição de oferta, né?  
**Gustavo Bertolino:** é deixar disponível ali na camada do UFC também com a busca do das informações de proposto com esse campo junto, certo?  
**Vinicius Rodrigues:** Exato. Aí tem um porém aí tem um detalhe eh que eu tava mostrando o go lá pelo na  
**Renato Filippelli:** F.  
**Vinicius Rodrigues:** no design que quando ele clica dá para dar um optinho opt out, sempre tem um um load ali e assim que conclui o load aparece uma caixinha, um um popup assim em cima dizendo se ele habilitou ou desabilitou a o optin. É, e aí veio a dúvida. É, esse processo de escolha de de de adesão ao cartão realmente só deve ser feito quando ele escolher a proposta ou deve ser instantâneo?  
   
 

### 00:12:21

   
**Vinicius Rodrigues:** Pô, cliquei lá já pec na lap.  
**Renan Santos:** É, o que passaram pra gente é que é na escolha da proposta,  
**Vinicius Rodrigues:** Ah, tão  
**Renan Santos:** é o que acontece na esteira atual. E assim, cara,  
**Vinicius Rodrigues:** ótimo.  
**Renan Santos:** eu vi que vocês olharam pelo layout, tá? Eles não implementaram exatamente como tá no layout, na esteira  
**Gustavo Bertolino:** Hum. É, é isso que a gente,  
**Renan Santos:** antiga.  
**Gustavo Bertolino:** isso que você,  
**Vinicius Rodrigues:** Hum. Interessante.  
**Gustavo Bertolino:** isso que ficou claro quando a gente entrou na tradesta, Renan,  
**Renan Santos:** Isso porque exato,  
**Gustavo Bertolino:** pessoal de design.  
**Renan Santos:** por isso que eu até direcionei para simplesmente copiar o que tá feito, cara. Aí aquelas regras, vocês perguntaram até isso,  
**Renato Filippelli:** No.  
**Renan Santos:** cara. Eu concordo com vocês, assim, se eu desmarcar atualizar tela, putz, eu poderia já mostrar desarmar marcado. Só que para fazer isso, eu tenho que gravar no local storage ou já tenho que fazer uma requisição ali mesmo pro back end para salvar. E acho que eles não quiseram fazer isso. E aí o que a gente tá fazendo é replicar a experiência da esteira antiga na nova.  
   
 

### 00:13:04

   
**Renan Santos:** Então a gente mantém o que as decisões que eles tomaram ali,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Tatiana Nogueira:** E no final,  
**Vinicius Rodrigues:** Угуm.  
**Tatiana Nogueira:** gente,  
**Marcelo Rodrigues (Marcelinho):** mas eu achei que com essa feit não falar que Mas com essa feature aí,  
**Renan Santos:** tá?  
**Tatiana Nogueira:** desculpa, fal  
**Marcelo Rodrigues (Marcelinho):** se a gente habilitar tanto faz, né? A gente poderia gravar porque acho que o grande ponto aqui hoje a gente não consulta,  
**Renan Santos:** Poderia,  
**Marcelo Rodrigues (Marcelinho):** é o principal.  
**Renan Santos:** mas aí você tem que criar um end point novo só para isso no só para gravar no front,  
**Marcelo Rodrigues (Marcelinho):** Só para gravar.  
**Renan Santos:** no back,  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renan Santos:** né? Vai passar para BF.  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Renan Santos:** O BFF tem point só para gravar.  
**Marcelo Rodrigues (Marcelinho):** Ah, não é  
**Renan Santos:** Não,  
**Marcelo Rodrigues (Marcelinho):** graf.  
**Renan Santos:** do front não é front. O front por BFF eh, rest.  
**Marcelo Rodrigues (Marcelinho):** Ah, sim.  
**Renan Santos:** O o BFF para plataforma é Graphel.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** BFF para proposal,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
   
 

### 00:13:44

   
**Renan Santos:** que é a API que a gente tem, é R também. Então, graphic é só para comunicação com componentes plataformas. Lap person,  
**Marcelo Rodrigues (Marcelinho):** A gente não grava direto na lap, a gente passa por proposal para gravar.  
**Renan Santos:** se eu não me engano. Sim, cara, para salvar a proposta. Assim, a gente teve essa discussão no passado lá, os gags a gente faz direto da LAP, sem passar por proposal, os post,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Renan Santos:** enfim, para salvar dados ali, a gente passa por propos por  
**Marcelo Rodrigues (Marcelinho):** Uhum. Entendi. Ah, então  
**Renan Santos:** garantido.  
**Tatiana Nogueira:** E e no final ficou como,  
**Vinicius Rodrigues:** Fechou  
**Tatiana Nogueira:** gente, eh, não vem habilitado o cartão e aí se ele quiser, daí ele habilita.  
**Vinicius Rodrigues:** o  
**Renan Santos:** Não,  
**Tatiana Nogueira:** Ao contrário,  
**Gustavo Bertolino:** Bom,  
**Tatiana Nogueira:** credo,  
**Vinicius Rodrigues:** contrário.  
**Tatiana Nogueira:** vai ter um monte de gente,  
**Marcelo Rodrigues (Marcelinho):** É um cha.  
**Gustavo Bertolino:** é bem habilitado de default.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Tatiana Nogueira:** tem um monte de gente vai reclamar depois querendo tirar,  
**Renan Santos:** militado.  
   
 

### 00:14:26

   
**Tatiana Nogueira:** mas tudo  
**Gustavo Bertolino:** É,  
**Tatiana Nogueira:** bem.  
**Gustavo Bertolino:** aí é coloquei lá, tipo, no no reload ele vai precisar remarcar de novo se ele desmarcou.  
**Vinicius Rodrigues:** Não,  
**Renan Santos:** Mas também zoar não tem fenando relógio na tela, né, cara?  
**Gustavo Bertolino:** Mas o usuário é o usuário, ele vai fazer, tipo, pode acontecer qualquer coisa ali.  
**Renan Santos:** Já.  
**Tatiana Nogueira:** Não, mas acho que eu entendi porque eles colocaram desse formato, porque assim, ainda vai passar por uma análise para saber se ele pode de fato ter o cartão. Então, tipo, eles querem fazer essa análise para ver se tem, independente da pessoa ter seguido com cartão por vontade própria, acho, né? Acho que deve ter sido essa decisão.  
**Renan Santos:** Isso.  
**Tatiana Nogueira:** Aí depois se ele quiser, ele ainda vai na confirmação, ele vai dizer se quer ou não,  
**Renan Santos:** Uhum.  
**Tatiana Nogueira:** né?  
**Renan Santos:** Mas a gente  
**Marcelo Rodrigues (Marcelinho):** e uma opção,  
**Vinicius Rodrigues:** É aqui não sei se tem segunda confirmação, tá?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** conversou.  
**Tatiana Nogueira:** Não tem ali na tela do  
**Vinicius Rodrigues:** Eu acho que eh ele tem contato com adesão de cartão no início na tela de  
**Tatiana Nogueira:** contrato.  
**Vinicius Rodrigues:** oferta e e o segundo momento já é no contrato.  
   
 

### 00:15:20

   
**Tatiana Nogueira:** Uhum.  
**Vinicius Rodrigues:** Ele vai receber um contrato com essas cláusulas adicionais aí do cartão aí.  
**Tatiana Nogueira:** Isso é, se ele ler o contrato,  
**Vinicius Rodrigues:** Claro,  
**Tatiana Nogueira:** daí ele vai poder falar:  
**Vinicius Rodrigues:** acho é exato.  
**Tatiana Nogueira:** "Não, não quero".  
**Renan Santos:** Mas  
**Vinicius Rodrigues:** Aí tem tem um ponto, tá? Na nossa nossa esteira,  
**Renan Santos:** é,  
**Vinicius Rodrigues:** caso ele não queira aderir esse contrato, ele ele quer remover cartão,  
**Tatiana Nogueira:** Back.  
**Vinicius Rodrigues:** o que que ele vai que que ele vai fazer?  
**Renan Santos:** ele não vai assinar o contrato. Só isso.  
**Marcelo Rodrigues (Marcelinho):** Vai ser descartado.  
**Renan Santos:** Não tem com quem falar, é, não tem com quem reclamar. Sei, vai, vai pro canto chorado, né? falar, p\*\*\*\*,  
**Tatiana Nogueira:** Ah,  
**Renan Santos:** queria o dinheiro, não queria o cartão, agora ficar sem o dinheiro, sem cartão, sem nada. Mas é proposital, tá?  
**Vinicius Rodrigues:** Tá.  
**Renan Santos:** Não é eles o o fato de escolher OPT out é proposital, você aumenta o o a quantidade de pessoas que vão passar, né? Porque se depender da pessoa marcar, ela provavelmente não marcaria. E acho que eles estão contando com as pessoas que vão passar sem ler e vão acabar marcando.  
   
 

### 00:16:11

   
**Renan Santos:** Eh, e a gente falou muito disso do seguro pestanista na época, se faria sentido fazer optin e optout. E o optem aí do você passar mais pessoas e a pessoa só descobrir depois e eh você você tem a possibilidade do ganho dele, né, da pessoa chegar lá falar: "p\*\*\*\*, não queria cartão, mas agora já tô aqui, eu não quero voltar, vou pegar essa porcaria desse cartão." Pode acontecer, mas vale ver com eles depois daí,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** tá?  
**Marcelo Rodrigues (Marcelinho):** é que é que não tem custo adicional,  
**Renan Santos:** Confirmar.  
**Marcelo Rodrigues (Marcelinho):** né? Eu acho que é diferente do prestamista, né?  
**Renan Santos:** É, esse, esse é diferente.  
**Marcelo Rodrigues (Marcelinho):** O cartão ele não tem custo adicional.  
**Renan Santos:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Ele,  
**Renan Santos:** Mas  
**Marcelo Rodrigues (Marcelinho):** tipo, ele só tá comendo do teu upsel.  
**Renan Santos:** ó,  
**Marcelo Rodrigues (Marcelinho):** Você não consegue fazer um top mais pra frente assim, né?  
**Renan Santos:** exato. Perfeito.  
**Marcelo Rodrigues (Marcelinho):** Mas  
**Renan Santos:** O prestamista seria um custo acional, seria pior, né, pro cliente se ele não prestasse atenção.  
   
 

### 00:16:53

   
**Marcelo Rodrigues (Marcelinho):** é aí seria uma venda casada.  
**Renan Santos:** Nesse caso não é, tinha essa inscrição também do V casada. Enfim, é o que temos, tá? Eh,  
**Tatiana Nogueira:** É, mas eu vou dar uma questionada lá. Achei bem ruim porque assim,  
**Renan Santos:** boa. Vale a pena com eles.  
**Tatiana Nogueira:** eh, esse ponto que o Vini trouxe e aí, o que que a gente vai fazer? Acho que se corre esse risco do cliente, eu acho tudo bem seguir essa estratégia desde que em contrato, se ele notar e quiser tirar, seja tipo uma flag, tipo não quero, tira e segue, sabe? Agora, se for inviabilizar, ele tomar o  
**Vinicius Rodrigues:** Vocês sabem se ele pode  
**Tatiana Nogueira:** crédito,  
**Marcelo Rodrigues (Marcelinho):** A gente vai ter que fazer refluxo, né?  
**Tatiana Nogueira:** vamos fazer uma pesquisa rápida.  
**Marcelo Rodrigues (Marcelinho):** A gente tem que habilitar o refluxo de  
**Tatiana Nogueira:** Vamos supor, vocês,  
**Marcelo Rodrigues (Marcelinho):** proposta.  
**Tatiana Nogueira:** vocês estão lá, vocês não viram que tem cartão? Chegou na hora de assinar o contrato, vocês viram que tem cartão, vocês iam seguir pesquisa rápida.  
**Marcelo Rodrigues (Marcelinho):** Não, eu sempre leio  
   
 

### 00:17:50

   
**Renan Santos:** Ó,  
**Tatiana Nogueira:** É.  
**Vinicius Rodrigues:** Так.  
**Renan Santos:** mas colocando em termos práticos, tá? Eh,  
**Marcelo Rodrigues (Marcelinho):** tudo.  
**Renan Santos:** é uma implementação deles. Para nós não faz menor diferença. Pode ser que afete a nossa performance aqui, nossa, enfim, conversão. Eh, é algo que a BU de auto já tá comprada com isso. Então, não tem muito o que a gente fazer assim. Eles que decidiram assim, acho  
**Marcelo Rodrigues (Marcelinho):** Então, mas tem que tomar cuidado porque eles decidiram assim na esteira atual que não tem descarte de lead aqui vai causar descarte  
**Vinicius Rodrigues:** Ah.  
**Renan Santos:** que  
**Marcelo Rodrigues (Marcelinho):** de nossa esteira. O cartão pode descartar nosso lead na  
**Tatiana Nogueira:** Então ele vai cair no fall, sei lá.  
**Renato Filippelli:** Como assim cartão?  
**Marcelo Rodrigues (Marcelinho):** esteira.  
**Tatiana Nogueira:** Yeah.  
**Renato Filippelli:** Pode descartar.  
**Gustavo Bertolino:** Er  
**Renato Filippelli:** Não entendi.  
**Renan Santos:** a gente não vai descartar pelo cartão, cara.  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Renato Filippelli:** Não é é uma etapa completada.  
**Marcelo Rodrigues (Marcelinho):** eu não quero.  
**Renan Santos:** A pessoa pode não querer assim,  
   
 

### 00:18:26

   
**Marcelo Rodrigues (Marcelinho):** Eu não quero assinar o contrato. O que que você vai fazer? Não vai descartar.  
**Renan Santos:** você perde o  
**Marcelo Rodrigues (Marcelinho):** Então vai descartar.  
**Tatiana Nogueira:** vai ficar parado lá e aí vai entrar em alguma regra de Skype.  
**Renan Santos:** vídeo.  
**Marcelo Rodrigues (Marcelinho):** Você não tem edição esteira nova  
**Gustavo Bertolino:** Não vai, vai, vai ter,  
**Marcelo Rodrigues (Marcelinho):** ainda.  
**Gustavo Bertolino:** vai ter, vai descartar só, só se for por inspiração, né,  
**Renan Santos:** Isso,  
**Gustavo Bertolino:** da proposta.  
**Marcelo Rodrigues (Marcelinho):** É, se a pessoa não quer assim,  
**Renan Santos:** só prosperação.  
**Marcelo Rodrigues (Marcelinho):** eu não quero o cartão, eu queria voltar atrás para corrigir, já era.  
**Gustavo Bertolino:** É,  
**Marcelo Rodrigues (Marcelinho):** Entendeu?  
**Renan Santos:** Mas é que  
**Gustavo Bertolino:** vai ter esse drop.  
**Marcelo Rodrigues (Marcelinho):** Na esteira antiga, não.  
**Gustavo Bertolino:** Se a gente não, se a gente não corrigir,  
**Renan Santos:** nada,  
**Marcelo Rodrigues (Marcelinho):** Na esteira  
**Gustavo Bertolino:** vai ter esse drop mesmo no momento ali de uma quebra de expectativa. Aí é questão de alinhar,  
**Marcelo Rodrigues (Marcelinho):** isso,  
   
 

### 00:18:53

   
**Gustavo Bertolino:** vamos, vamos fazer diferente do que é da esteira atual.  
**Renan Santos:** mas é,  
**Gustavo Bertolino:** Aí realmente concorda.  
**Renan Santos:** mas é uma questão de objetivo, cara. Por isso que eu falo que é o problema mais deles do que nosso.  
**Gustavo Bertolino:** Exato.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renan Santos:** Talvez o objetivo seja massa de dados. Eu quero ter mais clientes ali. Eu quero analisar mais clientes para cartão de crédito e menos do que conversão,  
**Marcelo Rodrigues (Marcelinho):** Tem não. Sim,  
**Renan Santos:** sabe?  
**Marcelo Rodrigues (Marcelinho):** mas o problema é que assim na esteira antiga não impacta porque eles têm fluxo manual, entendeu? Isso força a gente de repente a priorizar um refluxo aqui que a gente não ia fazer. Por exemplo, é um refluxo de oferta. Eu quero mandar pra tela, quero permitir o cliente alterar oferta que eu quero trocar e aí eu desmarco o cartão lá dentro.  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** Pode ser isso,  
**Renan Santos:** Mas aí,  
**Marcelo Rodrigues (Marcelinho):** entendeu?  
**Renan Santos:** mas aí é com, cara, para mim é com dados. Eu tenho que saber se esse cenário vai acontecer,  
   
 

### 00:19:32

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** se o volume vai ser grande,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** se vale a pena priorizar por conta disso. Então é o meu ponto, o meu ponto é que, cara, concordo assim que pode ser ruim,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** pode ser bom, mas a nossa discussão aqui, por exemplo, disso não resolveria com ele, sabe? Tipo, é uma decisão dele, sessão da BU, tipo, vale a gente avisar, aí eu concordo mandar na C, perguntar e tudo mais,  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Renan Santos:** mas a gente tentar pensar na melhor forma hoje não não resolveria,  
**Vinicius Rodrigues:** Sì.  
**Renan Santos:** né?  
**Marcelo Rodrigues (Marcelinho):** Não é só para ficar atento a esse número, porque a gente vai passar batido. Ah, descartou, a gente tá olhando acho que o número, mas assim, ah, a pessoa não avançou, mas por que não avançou? A gente não tá fazendo esse dip di é o motivador. Então, acho que vale um alerta mesmo pro time lá falou: "Olha, fica atento a isso daí. Se esse número aí apontar, a gente vai ter que fazer alguma coisa, desligar cartão de repente.  
   
 

### 00:20:16

   
**Renan Santos:** Ah, de boa. Aí ele na hora de acompanhar os leades ali,  
**Renato Filippelli:** desligar a esteira.  
**Renan Santos:** a gente Ah,  
**Marcelo Rodrigues (Marcelinho):** Desligar esteira é uma opção também. É verdade.  
**Renan Santos:** não, não, não é, não é a pior ideia.  
**Marcelo Rodrigues (Marcelinho):** É que o menos impactante do que cartão,  
**Renan Santos:** Boa. Mas é que é uma análise pontual, cara.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** Tipo, a pessoa não assinar pode ser por vários motivos. Obviamente que quando tiver o cartão gerado junto, ele vai ser um grande motivo motivador ali pra pessoa não assinar. Então isso tem que ser pode  
**Marcelo Rodrigues (Marcelinho):** Ela vai achar que tá tá tipo golpe, né? Aplicando golpe, coisa assim,  
**Renan Santos:** ser.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** O esse OL 182, cara, ele ficou com spike. Eu fiquei na dúvida será para ser uma spike mesmo.  
**Vinicius Rodrigues:** Hum. Ah, foi só um erro, então. Pode conseguir trocar,  
**Renan Santos:** Ah, tá. Porque é porque se fosse sper falar para vocês puxarem antes,  
**Vinicius Rodrigues:** por favor.  
   
 

### 00:20:56

   
**Renan Santos:** né? Porque às vezes pode gerar tesk.  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Renan Santos:** Eu vou mudar aqui para  
**Marcelo Rodrigues (Marcelinho):** não. Parece que simples,  
**Vinicius Rodrigues:** Oi,  
**Renan Santos:** carfow.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Tatiana Nogueira:** Já mandei uma mensagem aqui para Gabi para perguntar,  
**Renan Santos:** Odeio esse workflow.  
**Tatiana Nogueira:** tá gente?  
**Renan Santos:** Beleza. Tud. Só um segundinho aqui. O quando eu vou trocar de spike para algum outro tipo, eu tenho que passar por cinco tela do giro para poder fazer o troca. E nem tem campo, cara. Tá escrito aqui, ó.  
**Renato Filippelli:** Mas por quê?  
**Renan Santos:** Todos os gâos vão alterar  
**Renato Filippelli:** Não, mas vamos vamos fazer junto aí. Vamos lá.  
**Renan Santos:** automaticamente.  
**Renato Filippelli:** Clica no OL 182, por favor.  
**Marcelo Rodrigues (Marcelinho):** É que o Spike, o Spike tá em outro projeto,  
**Renato Filippelli:** Não, não, não,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** Ele é um workflow diferente,  
**Marcelo Rodrigues (Marcelinho):** Faz isso.  
**Renato Filippelli:** não. Mas tem um botãozinho só que se você mudar,  
   
 

### 00:21:33

   
**Renan Santos:** cara.  
**Marcelo Rodrigues (Marcelinho):** É o Não,  
**Renato Filippelli:** abre ele em tela  
**Marcelo Rodrigues (Marcelinho):** mas esse botãozinho mesmo.  
**Renato Filippelli:** cheia.  
**Renan Santos:** É isso mesmo.  
**Marcelo Rodrigues (Marcelinho):** Quer ver? É clicar lá.  
**Renan Santos:** Ele não deixa mudar não.  
**Marcelo Rodrigues (Marcelinho):** Mas eu acho que não estão vendo tua  
**Renan Santos:** É que eu já troquei agora. Não dá.  
**Marcelo Rodrigues (Marcelinho):** tela.  
**Renan Santos:** Mas eu posso pegar um outro spike para vocês verem.  
**Vinicius Rodrigues:** Pô, mas o Renato tá confiante, eu abriria isso aí, cara.  
**Renan Santos:** Deixa eu pegar uma outra spike então que eu dou exemplo para vocês ali. Aí a gente volta aqui. Vou perder um minutinho, mas vai ser por uma causa maior. Ó, tenho essa spike aqui. Eu vou abrir aqui. Ah, is está falando disso aqui, né? Eu posso chegar aqui e trocar pro isso, eu quero, certo? Então,  
**Renato Filippelli:** อ  
**Renan Santos:** não funciona dar spike pros outros porque a spike tá num workflow e os outros estão em outro. É spike a história,  
**Marcelo Rodrigues (Marcelinho):** Ele abre isso.  
**Renan Santos:** se eu não me engano.  
   
 

### 00:22:18

   
**Renan Santos:** Então aqui,  
**Marcelo Rodrigues (Marcelinho):** Ele abre essa tela aí,  
**Renan Santos:** ó,  
**Marcelo Rodrigues (Marcelinho):** ó.  
**Renan Santos:** quando eu quero trocar para algum outro,  
**Renato Filippelli:** Tá,  
**Vinicius Rodrigues:** M.  
**Renan Santos:** acho que vai ficar mais claro aqui na não, na outra ainda, nessa aqui.  
**Renato Filippelli:** ele abriu essa nova tela aí quando você fez  
**Renan Santos:** Isso, ó. Esse aqui é o motivo, ó.  
**Renato Filippelli:** isso.  
**Renan Santos:** O spike ele tá nesse delivery workflow 2, que é um workflow do gira. Esse esse if type especificamente vem desse e eles mapearam para esse projeto.  
**Renato Filippelli:** Entendi.  
**Renan Santos:** Os outros são 2.1. Aí para mudar de um workflow pro outro, ele pede para você fazer essa verificação, porque pode ter campos diferentes.  
**Renato Filippelli:** Entendi.  
**Renan Santos:** Aí você teria que preencher, ele não pode tomar decisão sozinho, porque pode ter um campo que tem no spike que você preencheu e não vai ter no type novo. Aí ele faz você passar por aqui para você confirmar esses campos. O engraçado que do spike pros outros não tem campo nenhum. Ol aqui, ó.  
**Marcelo Rodrigues (Marcelinho):** Ele,  
**Renan Santos:** Todos os campos atualizados.  
   
 

### 00:23:04

   
**Marcelo Rodrigues (Marcelinho):** ele não tem o if, né?  
**Renato Filippelli:** Acho que é novo isso aí,  
**Renan Santos:** Ele não tem diferença.  
**Marcelo Rodrigues (Marcelinho):** É, gira, né,  
**Renato Filippelli:** porque eu lembro de ter feito bastante coisa disso, cara.  
**Renan Santos:** Ele tem entre os,  
**Marcelo Rodrigues (Marcelinho):** cara?  
**Renan Santos:** agora voltando pro outro exemplo lá, entre tesques do mesmo tipo, aí não tem esse problema do mesmo workflow, porque em teoria os campos são todos iguais.  
**Marcelo Rodrigues (Marcelinho):** Isso. Uhum. É que depende da configuração mesmo que tá ali no projeto, sabe? É só esse detalhezinho mesmo. É que eles criaram um spike desse daí em outro workflow. É como se eles evoluíssem metade só, né?  
**Renato Filippelli:** Boa. Desculpa, causa para variar.  
**Marcelo Rodrigues (Marcelinho):** É bom saber esse negócio aí  
**Renan Santos:** Se eu não me engano é o bug lá que tá também. Eu vou, enfim, é que eles fizeram uma cópia, cara, do que a gente tinha em alto, então a gente já tava acostumado com esse problema em alto,  
**Vinicius Rodrigues:** M.  
**Renan Santos:** workflow mesmo que a gente usava lá nos bordes de  
   
 

### 00:23:52

   
**Renato Filippelli:** Aí um ponto, acho que até para vale para status da Lap.  
**Renan Santos:** auto.  
**Renato Filippelli:** Hoje a gente não tá atualizando o backoffice com essas informações, né? A gente deveria um, eu falei status da lápis, mas assim,  
**Renan Santos:** Quais informações?  
**Renato Filippelli:** eh, de cartão e o  
**Marcelo Rodrigues (Marcelinho):** para mostrar que ele tem, né? Opt lá.  
**Renato Filippelli:** Ah,  
**Marcelo Rodrigues (Marcelinho):** É verdade,  
**Renato Filippelli:** e o status da lap de um go em discarted.  
**Marcelo Rodrigues (Marcelinho):** hein?  
**Renato Filippelli:** A gente não tá mostrando isso hoje também. A gente deveria contemplar nas atividades.  
**Renan Santos:** Mas no no no backofice não pega automático os seus status naquele histórico.  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Renan Santos:** Você sabe,  
**Marcelo Rodrigues (Marcelinho):** mas ele não tem a tela,  
**Renato Filippelli:** Так.  
**Renan Santos:** Orelho?  
**Marcelo Rodrigues (Marcelinho):** né? No histórico mostra, né?  
**Renan Santos:** Mas que tela do quê?  
**Marcelo Rodrigues (Marcelinho):** Histórico acho que mostra porque é Jon, né? Ele só não mostra na tela ali no para um consultor que for olhar, ele não vai tá escrito lá, ó.  
   
 

### 00:24:34

   
**Marcelo Rodrigues (Marcelinho):** Opt. Fez optout. Sim.  
**Renan Santos:** Ah, entendi.  
**Aurelio Saraiva:** O que que não mostra o que do para  
**Renan Santos:** Optim,  
**Marcelo Rodrigues (Marcelinho):** Não,  
**Renan Santos:** cara, é escopo de cartões, não é nosso na lap?  
**Aurelio Saraiva:** mostrar lá a informação do optal de cartão tudo.  
**Marcelo Rodrigues (Marcelinho):** isso em  
**Renan Santos:** É,  
**Aurelio Saraiva:** Ah, sim. Isso não tem nada no backof,  
**Renan Santos:** desculpa.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** backoffice.  
**Renan Santos:** Mas você acha que a gente você acha que a gente deveria adicionar já,  
**Aurelio Saraiva:** Não tem nada consumido.  
**Renan Santos:** velho? Ou é com eles lá mesmo?  
**Aurelio Saraiva:** Eh, não, não precisa não. Eh, coisa eu abro um PR ali e adiciono lá. É coisa simples só  
**Renan Santos:** Você  
**Marcelo Rodrigues (Marcelinho):** É porque vai ter na comparação que nem eu, até o Renato falou mesmo,  
**Aurelio Saraiva:** para  
**Marcelo Rodrigues (Marcelinho):** quando você der o DIF lá vai ter porque é Jzon ali aberto. Dá para ver,  
   
 

### 00:25:08

   
**Aurelio Saraiva:** o que que é.  
**Marcelo Rodrigues (Marcelinho):** então V dá para não é para usuário.  
**Aurelio Saraiva:** Pera aí. O quê? Jon. Qual? Onde é que tava Jon?  
**Marcelo Rodrigues (Marcelinho):** O o DIF qu aquela tela de dif.  
**Renan Santos:** não tá, você não tá confundindo com a person,  
**Vinicius Rodrigues:** Ah.  
**Aurelio Saraiva:** Não, você tá confir com a persa.  
**Renan Santos:** Marcelin?  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** É a parça que tem isso.  
**Marcelo Rodrigues (Marcelinho):** é só a força não tem. Ah\!  
**Aurelio Saraiva:** É isso.  
**Marcelo Rodrigues (Marcelinho):** Ah\! É verdade.  
**Aurelio Saraiva:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Ela pina  
**Aurelio Saraiva:** Não, ali, ali a gente vai ter que colocar, a gente vai botar uma tag, tá? Vou ter uma tag ali sinalizando que é  
**Renato Filippelli:** É isso e o status da própria lá.  
**Aurelio Saraiva:** cartão.  
**Renato Filippelli:** Lap na  
**Renan Santos:** Mas o status pega automático,  
**Renato Filippelli:** hora.  
**Renan Santos:** pelo que eu entendi, né?  
**Vinicius Rodrigues:** M.  
   
 

### 00:25:33

   
**Renan Santos:** Se a gente não aper status por status lá na no backups,  
**Aurelio Saraiva:** E é não está.  
**Renato Filippelli:** Status da lata como tudo.  
**Renan Santos:** né?  
**Renato Filippelli:** Não, um  
**Aurelio Saraiva:** É a step. É o problema que ali a gente tá mostrando a step,  
**Renato Filippelli:** step.  
**Aurelio Saraiva:** tá ali cima. E aí eh teve um caso que chegou onde tá, por exemplo, o contrato que foi pago, né? Tá lá parado on boarding, né? Mas o contrato já foi encerrado e aí ele não tá mostrando status, né? Ou seja, quando o status tá dando,  
**Renan Santos:** Ah, tá beleza.  
**Aurelio Saraiva:** eu deveria substituir o step pelo pelo status, né? É uns  
**Renan Santos:** Mas daí eu boa. Mas esse aí é escopo de outro.  
**Aurelio Saraiva:** detalhezinhos.  
**Renan Santos:** A gente poderia puxar esse, tá, Renato? Mas é não é escopo desse époco aqui de cartõ sobre o que  
**Aurelio Saraiva:** Não, gente, nem se preocupa, gente. Esse aí,  
**Renan Santos:** você  
**Aurelio Saraiva:** se ali a gente abre, abre um comando ali no, no cloud, ele coloca e coloca isso aí pra gente.  
   
 

### 00:26:16

   
**Aurelio Saraiva:** Nem se preocupa, tá?  
**Vinicius Rodrigues:** Yes.  
**Aurelio Saraiva:** Isso é coisa  
**Renan Santos:** pô.  
**Aurelio Saraiva:** simples.  
**Renan Santos:** Ah, mas é que é coisa simples, mas se eu não botar uma tesca aqui, a gente esquece, né? Tipo,  
**Aurelio Saraiva:** Você pode botar, você pode botar uma teste para lembrar ali,  
**Renan Santos:** tem que rola.  
**Aurelio Saraiva:** mas para depois passar ali para ser jeitoso, talvez, sabe?  
**Renan Santos:** É, então, mas esse J2 que faria nesse caso é mais é mais fácil falar no Slack mesmo lá.  
**Aurelio Saraiva:** É sim, é mais fácil pular no like deck se quiser.  
**Renan Santos:** avisa eles no slack lá, tipo, como sugestão e eles adicionam. Beleza? Eh, mas esse ponto do cartão acho que valeria a pena, cara. Só que para mim é escopo deles lá. Ninguém vai usar essa informação hoje, talvez, tá? Se a pessoa fez optin opt out ali, mas vai tá na lap. Se eles quiserem depois ter uma aba de cartões ali específica, acho que é válido, mas eu não consideraria obrigatório agora pra gente puxar, tá? Beleza?  
   
 

### 00:27:03

   
**Renan Santos:** Eh, mais alguma dúvida aqui da questão de cartões? Senão eu vou pular pro segment aqui, só paraa gente usar esses minutinhos para falar dele.  
**Renato Filippelli:** Uso o quê? Perdão.  
**Marcelo Rodrigues (Marcelinho):** Seg.  
**Renato Filippelli:** Seg.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renato Filippelli:** Entendi.  
**Renan Santos:** Seguim.  
**Renato Filippelli:** Teg. Eu já falei Jesus.  
**Renan Santos:** Não, então bora lá. Eh, esse aqui tá tá em andamento aqui ainda. É as melhorias que a gente tem lá. Então essa tesca que você falou, se a gente fosse puxar, ficaria aqui, mas eu acho melhor deixar para ser jeitus mesmo. Então tem algumas tesques aqui, mas eu não vou falar disso aqui hoje. Integrar customer journey web a segment. Que que eu salvei aqui? Não foi nada. Pois tem que escrever isso aqui. Eu deixei essa spike aqui só então pra gente fazer o refinamento, tá? Integração com segment. Tinha uma doc, tá? aqui embaixo. Acho que tá com mais conteúdo ali. Resumindo, tá?  
   
 

### 00:28:05

   
**Renan Santos:** O que que é essa integração com segment? A gente decidiu que vai seguir com o event track, que é uma libec lá, a gente já usa em outros serviços. Eh, vai ser feito no web apenas a integração com segment e o web vai passar isso via custom props ali pros widgets, tá? Prosit também poderem emitir os eventos. Aí a gente vai centralizar isso no web. E essa documentação aqui foi o próprio Mateus que fez, tá? Já meio que trazendo mais ou menos o que ele foi o que foi feito lá em benefícios, tá? No app de benefícios. Tá meio extenso aqui, não vou passar por tudo, mas é mais para dizer que já existe Shad aqui, tá? Eh, a spike é basicamente eh revisar essa doc, ver o que que precisa ser feito, o que que tem aqui e acho que já puxar puxar em tesques daí, tá? A implementação é bastante coisa que foi colocado aqui, então tem que ver certinho a melhor forma de dividir e tudo mais. Eh, eu não parei para olhar ainda, tá? Por isso que eu tô só falando que é bastante coisa e não sem muito direcionamento. Então, tem 14 passos aí, 13, na verdade, que é do da parte do web ainda, né?  
   
 

### 00:29:10

   
**Renan Santos:** e o último aqui são para para poder fazer funcionar no nos nos widgets, tá? Isso aqui é paraa gente poder enviar eventos pro segment. Eh, seguindo uma padronização, tá? A gente poderia simplesmente enviar do segment direto aqui do do dos dois sistemas ali, mas aqui é mais para manter uma padronização, para que todo evento que venha dos widgets ali dos componentes tem a mesma estrutura do que o web tá trazendo. Então a gente consegue centralizar um pouco a essa integração, por isso que tá um pouco mais extenso. E aí o mapeamento de eventos a gente já puxou também com o time de design. Mapeamento seria quais eventos a gente vai virar, tá? Então, a gente já tem aqui uma padronização dos campos mais comuns lá, qual vai ser application eh, bu, Jorner, a gente já alinhou. Os event names que a gente vai usar vai ser basicamente o page view, que é quando o cliente acessa a tela e o form button botão clicked por enquanto. Então, pra primeira implementação, a gente só vai pegar cliqus em botões de eh conversão, né, que a gente fala de trocar de tela, de fazer algum submit, alguma coisa. Eh, tem a opção de usar os outros aqui, mas vai ser no mesmo evento deitando categoria.  
   
 

### 00:30:16

   
**Renan Santos:** Ah, aqui é muito detalhe aqui já tá categoria, elemento e tal, mas enfim, vão ser poucos eventos que a gente vai ter ali e já tem uma podização. A lista de eventos tá nessa planilha, então a gente vai ter uma lista de eventos aqui para por componente, já tá separadinho. E o web vai ficar responsável pelos cliques de telas que não estão em componentes, tipo tela de erro e aquela tela nova que a gente fez lá de redirecionar fall e os page views fica com também. Então é a implementação nossa, vai implementar esses eventos. O, uma vez que a gente tem a integração funcional, cada time responsável pelos componentes ali fica responsável por implementar o seus eventos lá, tá? Conforme a estrutura que tá aqui. Isso aqui que é o escopo dessa entrega de segment, tá? Ela é praticamente 100% front end, né? Eh, tem alguma coisa, eu não tinha visto, tá? Mas pelo que o pelo que o Mateus trouxe aqui, tem algumas coisas de BFF que ele previu, tá? E eu não tenho muita certeza ainda do que que ficaria no BFF, mas depois a gente tem que entender melhor, né? A minha ideia era segurar isso aqui até ele voltar, tá? Para ele mesmo apresentar a ideia dele, a proposta e tudo mais.  
   
 

### 00:31:21

   
**Renan Santos:** Só que a gente tá precisando desses eventos agora que o pessoal tá tá querendo usar em bases analíticas informações de interação do usuário com a tela, tá? Então acaba que ess a falta desses eventos fica travando um pouquinho a a questão de funil das entregas lá. Beleza? Alguma dúvida aqui?  
**Gustavo Bertolino:** Bom, eu lembrei de dois pontos que eu identifiquei aqui em testes e tudo mais. Acho que seria interessante só tirar dúvida com vocês aqui, aproveitar essa call. A primeira sobre o producto quando tem um lead descartado e é um lead na esteira nova e ele criado um lead na esteira atual, pelo menos em stage ali no backofice, eu vi que o product fica o mesmo, fica auto equity. A gente precisa eh fazer alguma correção aqui ou isso não é problema?  
**Renan Santos:** Eu seguiria a mesma estratégia que o Aurélio trouxe de falar com CJ Tools para só colocar um parêntese nova esteira ou esteira antiga,  
**Gustavo Bertolino:** Só para não ficar eh eh não ficar  
**Renan Santos:** então.  
**Gustavo Bertolino:** com dúvida. É, eu tô falando sobre esse cenário aqui, ó.  
**Marcelo Rodrigues (Marcelinho):** É estranho, hein? Esse produto aí ele tá obtendo da Lap.  
   
 

### 00:32:47

   
**Gustavo Bertolino:** Não sei, eu preciso aí eu precisaria olhar também, Marcelinho,  
**Renan Santos:** É da Lap, cara. Só que é mapeado,  
**Aurelio Saraiva:** É lá pródigo  
**Renan Santos:** cara. O front mapeia para isso.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renan Santos:** O front mape é tipo o enum para o texto em tela,  
**Marcelo Rodrigues (Marcelinho):** ele mapeia, né?  
**Renan Santos:** só que ficou os dois, né? Fou igual pros dois porque falta o  
**Marcelo Rodrigues (Marcelinho):** Entendi. Tinha que ser colocar, sei lá, antiga só para diferenciar,  
**Tatiana Nogueira:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Tatiana Nogueira:** eu já falei que eu não colocaria isso aí não.  
**Renan Santos:** refincões  
**Tatiana Nogueira:** Eu sei que faz parte no visualizador de LP faz sentido, mas no decisões assistidas acho que não, porque vai ter vai tá filtrado por perfil ali, tipo, ah, eu sou um consultor que atende autoec, só vai aparecer autoe  
**Renan Santos:** assistidas não precisa porque ele é só esteva lá não faz diferença mesmo. Aqui no visualizador de LAP é necessário mesmo, porque a hora que eles forem buscar pro CPF pode acontecer de ter uma estig nova,  
**Tatiana Nogueira:** concordo.  
   
 

### 00:33:33

   
**Renan Santos:** não fica  
**Tatiana Nogueira:** É até legal para ele saber se pra gente tá com mais algum outro produto circulando, né? Isso acho  
**Renan Santos:** claro  
**Tatiana Nogueira:** legal.  
**Marcelo Rodrigues (Marcelinho):** Acho que é detalhe de label, então, né? O time lá que cuida, quem que é? Julos. Acho que valentin só mandar para eles lá, né?  
**Tatiana Nogueira:** O  
**Renan Santos:** já manda os dois lá que o Renato trouxe isso aí também.  
**Marcelo Rodrigues (Marcelinho):** Júli.  
**Gustavo Bertolino:** É o que o Renat aí eu queria tirar o do do que o Renato trouxe.  
**Renan Santos:** Eu  
**Gustavo Bertolino:** Aí ao invés de trazer o além de trazer o status também deveria ter o status da Lap e não só o status do stat. É  
**Marcelo Rodrigues (Marcelinho):** Mas está lá. Entendi que é o Ah, desculpa, não  
**Renan Santos:** faria um merge dos dois aí, tá?  
**Gustavo Bertolino:** isso.  
**Marcelo Rodrigues (Marcelinho):** foi.  
**Renan Santos:** Se se lap descartada ou lapizada mostra o status da lap para qualquer outro. Se tiver um goin, sempre pega dos steps, né?  
**Renato Filippelli:** M.  
**Renan Santos:** Mas de novo,  
**Aurelio Saraiva:** Ко  
   
 

### 00:34:22

   
**Renan Santos:** sugestão proj puxá-lo, tá?  
**Marcelo Rodrigues (Marcelinho):** O que que significa esse status? Eu não entendi muito bem. Ele mostra o último  
**Gustavo Bertolino:** Step da L.  
**Marcelo Rodrigues (Marcelinho):** step.  
**Gustavo Bertolino:** Da é o status do step, tá? da LAP aí não é o status da de descartado, ou seja, não é o status da LAP propriamente.  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** Estranho.  
**Aurelio Saraiva:** eu já expliquei pro pessoal que é estranho, tá?  
**Marcelo Rodrigues (Marcelinho):** Ele foi.  
**Aurelio Saraiva:** Porque a hora que cair, por exemplo, na na situação que o cliente tá com três tarefas pendentes, não vai mostrar o qual delas,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** mas beleza, deixa lá e depois o pessoal descobre que entende o que o que que a gente falou.  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Gustavo Bertolino:** Tá? E a outra dúvida é com relação a a essa tela de biometria aqui, a rota, né? Quando o serviço deles lá retorna 500, o usuário ele fica preso nessa tela aqui de reload, como se fosse um reload, né? Ele fica ali um reload,  
   
 

### 00:35:17

   
**Vinicius Rodrigues:** Так.  
**Gustavo Bertolino:** não, como se fosse um load com esses itens aqui assisentados. E aí eu, tipo, só eu recarregando e aí tendo o sucesso dessa request aqui que ele vai pro edit ali mesmo de biometria. Talvez não seria melhor ter uma tela de erro informando o cliente, ó, recarrega aí para tentar de novo a etapa de geometria. Aí também é um cenário que eu mapei. E não sei se faz sentido ter essa melhoria ou  
**Renato Filippelli:** Mas eu fiquei confuso aqui, peço desculpa. Eu ou uma viajada. A gente estava no segment veio para cá.  
**Renan Santos:** Fechamos, cara.  
**Gustavo Bertolino:** não.  
**Renan Santos:** Não é.  
**Renato Filippelli:** Ah, não. É que eu tinha uma dúvida do  
**Renan Santos:** Então, mas eu eh isso que eu falei, tipo,  
**Renato Filippelli:** segment.  
**Renan Santos:** aí eu perguntei se a gente tinha dúvidas, a gente mudou de assunto. Eu deduzi que a gente não tinha dúvidas. Foi mal, mas se quiser a gente volta ali,  
**Renato Filippelli:** É,  
**Renan Santos:** tá?  
**Renato Filippelli:** é tipo isso é de fato que a gente precisa entregar, priorizar, não é?  
   
 

### 00:36:07

   
**Renato Filippelli:** Use case novo,  
**Renan Santos:** São coisas  
**Renato Filippelli:** essa provocação de novo aqui,  
**Renan Santos:** novas.  
**Gustavo Bertolino:** Não, tipo,  
**Renato Filippelli:** tipo,  
**Gustavo Bertolino:** aqui já acabou o assunto, Renato. Aí se, tipo, você se você tinha mais dúvidas,  
**Renato Filippelli:** não, não  
**Marcelo Rodrigues (Marcelinho):** É B  
**Gustavo Bertolino:** entendeu?  
**Renato Filippelli:** é  
**Gustavo Bertolino:** Aí eu só trouxe esses pontos pra gente ter ter numa radar mesmo,  
**Marcelo Rodrigues (Marcelinho):** não  
**Gustavo Bertolino:** mas não é não é algo prioritado. prioritário. Eu  
**Renato Filippelli:** não, mas de até do próprio segment a minha questionamento, entendeu?  
**Marcelo Rodrigues (Marcelinho):** se o segment é prioridade, se a gente não tem outra as coisas,  
**Gustavo Bertolino:** entendo.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** É porque  
**Renan Santos:** Não é que o Renato,  
**Marcelo Rodrigues (Marcelinho):** Não  
**Renan Santos:** o Renato tinha dúvidas do segment,  
**Renato Filippelli:** tipo  
**Renan Santos:** acho que antes dele conseguir trazer as dúvidas, a gente puxou outro assunto.  
**Marcelo Rodrigues (Marcelinho):** seria  
**Renato Filippelli:** isso  
**Renan Santos:** Eu acho que talvez era esperar fechar ali, ninguém, pô, todo mundo concluiu, ninguém mais tem dúvidas, daí a gente poderia puxar outro assunto.  
   
 

### 00:36:46

   
**Renan Santos:** A gente pode voltar pro pro segment ali, né? Esse aí, Gustavo, que você trouxe, só para não ficar em branco. Vale a pena mapear, mas esse talvez seja nosso, tá? Pode ser uma implementação nossa. Então eu veria depois  
**Marcelo Rodrigues (Marcelinho):** acho que vale botar no backlog, né?  
**Renan Santos:** aí.  
**Gustavo Bertolino:** É porque acho que seria mais fácil ele ter uma experiência mesmo mais mais aliviada,  
**Marcelo Rodrigues (Marcelinho):** Você  
**Gustavo Bertolino:** né? Tipo, ó, retorna uma tela de erro ali, ele recarrega e consegue de novo chamar a biometria ali, sabe?  
**Renan Santos:** Boa. Mas  
**Marcelo Rodrigues (Marcelinho):** puder pedir pro pedir  
**Gustavo Bertolino:** Porque pelo menos quando eu fiz o fluxo,  
**Renan Santos:** simplificando,  
**Gustavo Bertolino:** para mim foi ruim, eu fiquei lá esperando, fiquei um tempão lá e tipo numa dessa o cliente pode dropar,  
**Renato Filippelli:** M.  
**Gustavo Bertolino:** né? Se ele tivesse uma tela, falou, ó, recarrega aí e tenta de novo, acho que seria melhor.  
**Renan Santos:** mas simplificando aí, ó, quando eu tiverem essas dúvidas, pegou um problema de experiência, alguma coisa? Cara, não precisa nem perguntar.  
   
 

### 00:37:27

   
**Renan Santos:** É, toda sugestão é válida, é levar lá pro canal, pro marcar designer, marcar do time responsável e só sugere lá. Não, normalmente não é assim, pode ser que tenha uma dúvida se é nosso ou não é nosso, sabe? Quem que é o time responsável? É beleza, mas a gente consegue tratando assim que também não sem  
**Marcelo Rodrigues (Marcelinho):** É, nesse, como é nosso e a gente já viu que é um bug,  
**Renan Santos:** problemas.  
**Marcelo Rodrigues (Marcelinho):** acho que vale criar lá no backlog, a gente colocar lá que é no customer journey web, isso aí, né, que a gente vai ter que  
**Renan Santos:** É, eu suspeito que sim, tá?  
**Marcelo Rodrigues (Marcelinho):** ver.  
**Renan Santos:** Eu lembro daquele load ali que a gente colocou para várias telas do mesmo load. Então, pode ser que o o widget não carregou o tirometria, por isso que não ficou em branco ali.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Então,  
**Marcelo Rodrigues (Marcelinho):** Aí se puder tirar print e criar um card,  
**Renan Santos:** eh,  
**Marcelo Rodrigues (Marcelinho):** acho que seria bom, porque aí a gente não perde,  
**Gustavo Bertolino:** Boa. É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Gustavo Bertolino:** eu só trouxe agora porque eu lembrei agora mesmo,  
   
 

### 00:38:15

   
**Renan Santos:** boa.  
**Gustavo Bertolino:** então, mas eu já tinha isso no radar também.  
**Marcelo Rodrigues (Marcelinho):** Beleza.  
**Renan Santos:** Beleza, Renato. Vamos voltar do segment aqui.  
**Aurelio Saraiva:** Gente, falou, eu tô saindo, tá?  
**Renato Filippelli:** Valeu. Eu tenho uma ona uma também, mas cara,  
**Renan Santos:** Beleza,  
**Renato Filippelli:** eu tô com sentimento que a gente não tá no foco do que deveria focar. Uma sensação que eu tô e não tô conseguindo externalizar.  
**Renan Santos:** que que você acha que a gente deveria focar,  
**Renato Filippelli:** Que que a gente precisa cases novos para conseguir de fato trazer novas novos clientes para cá para dentro,  
**Renan Santos:** cara?  
**Renato Filippelli:** né? Isso é um o segment eu entendo que é importante,  
**Marcelo Rodrigues (Marcelinho):** Reflu  
**Renato Filippelli:** mas é o que a gente deveria estar olhando  
**Marcelo Rodrigues (Marcelinho):** Ne.  
**Renan Santos:** Cara,  
**Renato Filippelli:** agora.  
**Renan Santos:** sim. Eh, a gente tem, a tua preocupação é core components, tá? A gente aumentar o volume é cor components, tal. A gente tá em dois, você tá em dois times, né? Mas a gente tá aqui em arquitetura e e orquestração, tá?  
   
 

### 00:39:09

   
**Renato Filippelli:** M.  
**Renan Santos:** Pros times de arquitetura e orquestração, esses aqui são os objetivos. A gente precisa atuar na integração de cartões. Essa questão do segment é com a gente, a gente tem que se travar e tal. Eh, sobre aumentar os cases, cara, outros times estão envolvidos. Então, a gente tem o vistoria, deixa eu lembrar agora que é vistoria. A gente tem três para esse Q, tá? Que é o vistoria, o renda e o residência. Eh, tá meio dividido entre trust e usern, tá? Eu não lembro agora exatamente qual, mas acho que renda tá com trust e vistoria e e residência tá com user assets, alguma coisa assim, tá? Então, esses times no backlog deles tem lá a o que eles têm que puxar para aumentar o o share de leads ali, tá? Que é basicamente criar o componente em tela para poder fazer um submit de fazer o upload de documento. Eh, eventualmente alguma análise automática que eles estão falando com algum parceiro externo para fazer análise automática de documento. Backoffice, a parte de backoffice de visualização desses dados, a parte do backoffice de tarefas. Então, para cada um desses três componentes novos, são esses times que vão que tão vendo ali, tá?  
   
 

### 00:40:22

   
**Renan Santos:** Eh, Trust e US. Eh, questão outras coisas pra gente aumentar volume, tá? Contrato, que daí eu tenho um time lá, você acho que tem até mais eh expertiz do que eu ali, que é aumentar o quanto o BSP Contração com BS Contas consegue gerar de contrato automático, né? Então, é não ser só perfil ouro, eu consegui gerar um contrato automático para outros perfis que não são ouro.  
**Renato Filippelli:** M.  
**Renan Santos:** O perfil que eventualmente vai ter uma análise de formatização manual, eh, por mais que não seja um 100% serviço, eu preciso gerar uma formalização manual que vai confirmar e com essa confirmação gerar um contrato automático, né? Sem precisar a pessoa de formalização, gerar o contrato. Então, tá no escopo do time de compras ali.  
**Renato Filippelli:** M.  
**Renan Santos:** Eh, isso também acho que não sei se é para Q2, tá? Porque para Q2 eles tm mais coisas lá, né? Mas você você vai saber melhor que eu, mas tá no escopo lá. E a gente tem, cara, acho que é isso daí CJ T que tá olhando mais para essa questão de backofice. Então, por que que eu não me preocupo, cara, com os problemas de backofice ali?  
   
 

### 00:41:15

   
**Renan Santos:** Porque a gente tem os nossos aqui para se preocupar agora. Quando que a gente vai, talvez, se preocupar com backoffice? Quando a gente fechar nossas entregas aqui, a gente já não tem grandes features para entregar pro cliente final. A gente vai ter hub, vai ter o o a refluxo funcionando, por exemplo, ali junto com essa entrega da hub. Depois disso, é muito provável que a gente atue na parte comercial do backoffice, só que ainda depende um pouco de como que vai ficar isso. Eh, eles estão, a atuação hoje de comercial, ele é ponta a ponta na esteira,  
**Renato Filippelli:** M.  
**Renan Santos:** é poder editar a oferta, calculadora, são coisas que fazem parte aqui mais do time de arquitetura, tá? a gente implementar essa eh o que é necessário para esteira de alta, mas mas eles estão indo para um caminho de talvez fazer com tarefas também dentro do tarefador. Se for para dentro do tarefador vai simplificar um pouco. A gente pode atuar também, né, ali nessa parte doce, mas vai ser bem mais simples do que eu esperava. Mas ainda vai ter calculadora, vai ter, vai ser necessário uma calculadora, porque eles têm que fazer cálculo para falar com o cliente WhatsApp ou telefone, tem esse tipo de implementação, tá?  
   
 

### 00:42:14

   
**Renan Santos:** Então, olhando pro que é importante, a gente tá olhando, só que tá mais dividido. Tem times estão olhando para algumas coisas, times estão olhando para outras, tá? Eh, Q3, que tá previsto para Q3, aí a gente tem garantidor, que é o não dono, né? Uma pessoa que não eh, pessoa que não é titular do veículo para permitir que ela inclua alguém. É bem provável que caia aqui paraa arquitetura. Eh, mas não tenho certeza. Pode ser que caia pelos também. a gente não acho que não tem decidido isso ainda. E a questão de K débitos, que de novo pode ser arquitetura aqui, mas também poderia ficar com um dos outros times ali que estão focados eh na nas part ali ou ou enfim, tem que entender ali certinho com quem fica, mas são os outros que viria depois, tá? Então a gente tem vistoria, residência e renda comprovação, né, para Q2, a gente tem não donos e Q débitos para Q3. O o que que muda ali de não donas e que deles? Não donas a gente tem que pedir dados adicionais da pessoa que seria o garantidor. Então tem que pedir os dados. O contra que você vai ter que gerar um contrato lá de garantidor que é diferente.  
   
 

### 00:43:20

   
**Renan Santos:** Eh, esses dados adicionais vão ficar parcialmente ali em person, que não é só os dados, a gente tem que fazer essa análise de novo, mas tem que entender como vai ficar isso no fluxo, tá? Hoje a gente faz só manualmente na exatual, cliente não consegue imputar dados, só no comercial lá consegue incluir. E eu não sei exceramente como é que eles fazem a análise, tá? Não sei se alguém sabe também, mas se essa análise é, se eles fazem um refluxo para crédito, para fazer análise de crédito dessa pessoa, como é que funciona, mas a gente teria que lidar com isso em Q3. I e débito são débito, se eu não me engano, a pessoa tem que gerar o boleto da quitação desses débitos e aí ela decide se ela mesmo quita ou se ela ou se acredita as quita, mas ela tem que gerar o boleto e passar pra gente pra gente saber o valor completo e poder fazer o o pagamento. E IQ é parecido. O IQ a gente sabe que a pessoa tem IQ, mas a gente não consegue pegar o valor em nenhum birô. O valor é só a pessoa que sabe. E aí ela tem que gerar um boleto e mandar pra gente esse boleto. Isso hoje é feito com comercial. Comercial pede pra pessoa, digo, ah, gera um boleto deitação do teu financiamento.  
   
 

### 00:44:25

   
**Renan Santos:** Aí eles pegam esse boleto, levam ali paraa formalização e a gente combina com o cliente lá de, ó, a gente vai pagar o, vai quitar o teu boleto aqui, teu financiamento e vai contar do valor que ele vai receber. Então isso para automatizar isso depende de contract, depende da gente pedir essa afirmação pro cliente, se a gente vai querer fazer isso via serviço ou se vai querer fazer via comercial. Então tem várias discussões ainda, por isso que ainda não tá para etiqueta. Então dando um panorama geral aí de coisas que a gente tá fazendo, acho que é isso. Não sei se eu esqueci alguma coisa  
**Renato Filippelli:** Mas,  
**Marcelo Rodrigues (Marcelinho):** é em paralelo.  
**Renato Filippelli:** por exemplo,  
**Renan Santos:** também.  
**Renato Filippelli:** o user esses essas partes que os times estão posicionando de de documentos, de novas informações coletadas, a gente não teria que tá vendo a parte de do orquestrador conseguir lidar com isso já também em paralelo.  
**Renan Santos:** poderia, poderia eh vai cair pra gente,  
**Renato Filippelli:** M.  
**Renan Santos:** só que a gente depende da demanda deles lá, né? Tipo de não não que depende da demanda deles, né? depende dele já estarem minimamente pronto ali, mas a gente poderia adiantar, a gente poderia já criar um status de historia, só que a gente não sabe se vai ser automático, se vai ter política, se vai ser dividido igual documentoscopia, que uma é gestão e o outro é análise.  
   
 

### 00:45:29

   
**Renan Santos:** Então tem que entender como que vai ficar essas etapas. A gente não tem insumos ainda, tá? Mas realmente em algum momento e eles já me chamaram algumas vezes lá, tá? Mas é que acho que eles estão andando mais pro fronte ainda para tirar dúvida. Eh, quando eles tiverem dúvida de como vai ficar isso na orquestração, como ficar para implementar, aí deveria cair pra gente. Mas acho que é válido no questionamento, tá? Tem que ter um alinhamento nosso e deles ali, porque a parte da orquestração, de orquestrar isso, de criar esses steps e ter isso na láp orquestradora com a gente.  
**Marcelo Rodrigues (Marcelinho):** Eu acho que do nosso lado mesmo, a maior preocupação aí, Renato, tem tem outras coisas em paralelo, né? As partes técnicas. Então, por exemplo, a gente tá começando agora, a gente já tem um sistema em produção, o lead tá na esteira, a gente vai começar a lidar com o problema do da imutabilidade do temporal. Esse é um assunto que a gente já vai começar a tocar tecnicamente, porque um lead que já tá na esteira, como é que eu faço? Ele não pode, esse pedacinho anterior, ele não pode mudar, senão ele vai quebrar na hora de fazer o replay no tempo.  
   
 

### 00:46:27

   
**Marcelo Rodrigues (Marcelinho):** Então esse é um ponto pra gente lidar. Outro ponto pra gente lidar, mas aí lá pra frente até Q4 é aquela questão de produto, como é que a gente faz um negócio mais plataforma, isolamento do orquestrador, por exemplo, em plataforma. Então a gente tem um monte de coisa também para lidar com isso. Em paralelo também tem a discussão da Lap. A LAP também um monte de vira e mexe. Ah, é campo. Esse campo faz sentido ou não? Então é paralelo. Então realmente acho que a gente tem que olhar só essa questão do foco ali. Agora a construção mesmo, eu acho que é simples, que é uma coisa que a gente já sabe como criar step. Então acho que é o mais preocupante essa questão da imutabilidade do que a criação do step mesmo, né?  
**Renato Filippelli:** É que o STP é uma regra de negócio, né? Hoje a gente não sei se vai ter alguma consulta em cima de alguma informação a mais ali, né? Sei lá, ou se de fato Gray Zone já viraria uma stepp de usuário, por exemplo, para para coletar essas informações.  
   
 

### 00:47:20

   
**Renato Filippelli:** Não sei. Acho que a gente não chegou a conversar isso com eles, não.  
**Renan Santos:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Mas do ponto de vista do orquestrador, ele não tem essa informação externa, né? Ele simplesmente fala assim, ó, depois que conclui esse passo, cria esse outro pendente,  
**Renan Santos:** Ah, eu eu tô tranquilo porque eu acho que a parte de orquestração vai ser bem simples para step, tá? Eh, você falou, é criar step e ouvir painting,  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Renan Santos:** que acho que até meio automático, né? Ouvir pain, ouvir completed ou appropri, depende do do da step que for gerada. Então, a gente tem que criar essas steps, uma ou mais para cada componente e disponibilizar, cara. ouvir Láp ali, tipo, acho que é o Enum na Lap e o orquestrador tendo isso, ouvindo esses eventos lá. Não tem muito muito segredo assim, sabe? Por isso que é mais pontual quando eles souberem lá mais ou menos como vai ficar a implementação deles, se vai ser totalmente manual, se vai ser automático, enfim. Eh, aí a gente começa a se preocupar. Talvez o a questão do refluxo é mais importante, tá?  
   
 

### 00:48:13

   
**Renan Santos:** pro orquestrador, como que a gente lida com refluxo, porque você vai ser um status novo, eh, como é que a gente faz ele voltar para uma etapa e se fazer uma sequência nova de reflow, se tiver um segundo refluxo, por exemplo, sei lá,  
**Marcelo Rodrigues (Marcelinho):** Iso.  
**Renan Santos:** resolvi um, fiz outro, como é que a gente faz pros status? Enfim, acho que é é algo mais para agora assim, tá? Mais próximo assim pra gente ver o que é que é exclusivo nosso aqui, tá? Ele depende de orquestrador  
**Marcelo Rodrigues (Marcelinho):** Isso é,  
**Renan Santos:** mesmo,  
**Marcelo Rodrigues (Marcelinho):** eu acho que esses dois pontos, imutabilidade e refluxo. Mutabilidade. Eu traí até antes aqui.  
**Renan Santos:** mas a gente não tem teste disso, né, Marc?  
**Marcelo Rodrigues (Marcelinho):** Eu acho que tem, mas tá no backlog. Eu acho que a gente só não organizou.  
**Renan Santos:** Tá.  
**Marcelo Rodrigues (Marcelinho):** Vou pegar aqui e vou  
**Renan Santos:** Eh, coloca nesse de modelagem aqui,  
**Marcelo Rodrigues (Marcelinho):** trazer.  
**Renan Santos:** cara. Isso já não tá.  
**Marcelo Rodrigues (Marcelinho):** Deixa eu ver  
   
 

### 00:49:01

   
**Renan Santos:** Ah, tem duas aqui, ó.  
**Marcelo Rodrigues (Marcelinho):** aqui.  
**Renan Santos:** Definir política padrão de retiveries. Estudar como lidar comionamento de mudanças de workflow para não impactar  
**Marcelo Rodrigues (Marcelinho):** Isso é esse mesmo.  
**Renan Santos:** processos.  
**Marcelo Rodrigues (Marcelinho):** Olha um, né?  
**Renan Santos:** É isso. Já tá aqui no no nesse outro app. Eu não falei deles aqui, tá? Mas a gente tem essa questão do Bassem que a gente deixou para depois que era o Bassem ouvir a própria orquestração,  
**Renato Filippelli:** Что?  
**Renan Santos:** porém a gente tá meio aqui indo para um caminho inverso hoje em atualmente, né, de lutas fazer isso. Então pode ser que a gente nem mude o processo aqui e mantenha. Eh, e outro motivo pra gente não se preocupar com bacenha é a vontade de crédito de a gente não ter mais dependência de bacen. Então, em algum momento pode ser que a gente nem precisa fazer nada adicional aqui, tá? E o motivo do descarte, a princípio, ainda não tem uma cobrança pra gente ter isso, tá? Mas acho que é algo que a gente poderia puxar aqui também de implementar como vai ficar. Eh, a gente até conversou do gesto da última, né?  
   
 

### 00:50:00

   
**Renan Santos:** Acho que o próprio Renato falou da gente trazer isso como visão de negócio primeiro, como não veio uma provocação de negócio disso ainda, a gente meio que tá deixando de lado, tá? Mas são discussões que a gente vai puxar na na sequência também aqui. Beleza? Aí assim, tem outra discussão em relação a times que a gente falou da outra vez lá, tá? Porque não tá nada decidido, não vai ter nada decidido tão logo. A gente mantém como a gente tá atuando junto, como se fossem nos times separados aqui, com bordo separado, certinho, não vai ter unificação formal dos times, tá? Se mantém separado. E isso provavelmente só vai virar pauta de novo com a volta das férias do Mã, tá? Maçã voltando de férias, eles devem retomar esse assunto. Eh, não, não tem nenhuma relação com o nosso time isso, tá? Não é por causa da gente tá atuando junto aqui, é porque com algumas saídas dos outros times, os outros times talvez vão precisar de gente lá, tá? Vai precisar de uma reestruturação de times para que, por exemplo, nass, sei lá, se eu não sei quem que tá com dois, duas pessoas lá, dois devs, acho que o o Ronaldo tinha falado.  
   
 

### 00:51:00

   
**Renan Santos:** Agora não lembro se é Trust ou Wizer Natas, tá? Mas tem um time lá que tem poucos debs pro volume de demandas que eles têm. Então essa unificação era mais relacionada a isso, tá? Mas não necessariamente alguém do nosso time que vai para lá. Eh, eles estão planejando ainda como fazer essa unificação para ter para não ter times tão pequenos, tá? Então, a princípio não tem nada sobre isso. Na acho que semana que vem que eu vai ser isso, era dia 18, é semana que vem ali, na terça que vem acho que o Maçã volta de férias, tá? Aí eles provavelmente vão voltar a discutir isso ali naquela semana, mas pode ser que eles precisem de ajuda lá, tá? Eu só queria trazer isso e os enenartes e tal para manter o prazo deles, talvez eles precis alguma ajuda. Então, mesmo que não tenha manificação, talvez a gente faça aí, sei lá, um ajude lá o alguma coisa para dar um apoio  
**Renato Filippelli:** Boa, mano. Acho que deu uma visão, sim. Eu não tava com essa visão cross times aí de cross.  
**Renan Santos:** cara. Eu vou, eu vou. É um problema por ser uma BU nova, tá?  
   
 

### 00:52:04

   
**Renan Santos:** BU não, desculpa, a gente não é BU, uma tribo nova. Eh, a gente tinha esses processos um pouquinho mais fáceis em alta. Não sei como é que era benefícios, em alto a gente tinha conversas recorrentes da tribo. Então, a gente chegou a ter três squads lá, por exemplo, a gente, cara, sabia minimamente o que que os outros times estavam fazendo. Não era tão integrado igual a gente aqui. Aqui o que o outro time tá fazendo precisa fazer uma coisa para entregar. Então a gente tá muito mais integrado, a necessidade é maior ainda da gente conversar mais, sabe, com eles. A gente tem uma conversa semanal que é aquele alinhamento com components, mas acho que tá só steps, eles ali, os os deses tiverem dúvida também, Mari, Vini, Gustavo, eh, relacionado a alguma coisa de processo, me pode me perguntar, Lica, a gente não coloca vocês nessas agendas para não ter muita agenda para vocês mesmo, tá? Então, mas é uma agenda onde a gente normalmente faz essa discussão. Só que nas últimas a gente não tá falando, cara, do que que cada um tá fazendo para entender melhor assim, tipo, a gente acabou puxando outros assuntos, outras discussões. Mas seria ali o lugar hoje, acho que Renato para levantar esse ponto assim, tipo, perguntar pros outros times lá o que eles estão fazendo, se estão precisando de ajuda, quanto que vai chegar a demanda pra gente do que eles estão  
   
 

### 00:53:14

   
**Renato Filippelli:** É, é, é,  
**Renan Santos:** fazendo.  
**Renato Filippelli:** acho que no começo do da V1 a gente tinha claro, né, que cada um tava fazendo e acho que a gente a evolução agora que eu tô sentindo falta,  
**Renan Santos:** A gente passou mais é que  
**Renato Filippelli:** entendeu? Qual que é o próximo marco? a gente sabe que tem eh eh tudo isso tá implícito ali da das plataformas conseguirem  
**Renan Santos:** não  
**Renato Filippelli:** criar a solução para viabilizar o upload de de algumas informações, né? Mas eu eu achei que tá um pouco conectado assim, pelo menos uma sensação que eu tive, não sei se fosse fui só eu. Eu até peço desculpas que talvez eu poderia ter corrido atrás disso também em outro canal.  
**Renan Santos:** é, não tem, cara. Não tem um canal Slack, nada que tá muito claro não. O ponto é que na V1 a gente tinha uma entrega que dependia de todos, por isso que ela era um marco, né? Tinha uma uma milestone lá que a gente chamava, né? Eh, da V1 paraa frente, cara, não existe uma V2, não existe uma entrega mapeada que a gente tem um grupo de coisas para entregar. Cada time tem um backlock próprio, então tem dependências, tem dependências entre si, mas tem um backlock próprio.  
   
 

### 00:54:14

   
**Renan Santos:** Então a gente entregou fall agora, foi uma entrega, não é uma versão dois,  
**Renato Filippelli:** Mhm.  
**Renan Santos:** é uma entrega mais que a gente fez. O quando vistoria subir, por exemplo, antes das outras, ela vai ser entregue antes das outras. Não tem uma entrega relacionada com um que a gente tem de marco agora é final de Q2. Final de Q2, a gente espera ter tudo isso entregue, mas a gente vai entregando ao longo do caminho, sabe? Cada cada squad com um backlog próprio, por isso que talvez tá  
**Marcelo Rodrigues (Marcelinho):** Mas eu acho que ainda seria boa essa visão, Renan, se a gente pudesse realmente, ó, a gente tá esperando tal coisa,  
**Renan Santos:** tampado.  
**Marcelo Rodrigues (Marcelinho):** porque a entrega é nossa no fim, né? Tipo, se alguém escorregar lá, a gente vai escorregar junto. Não adianta, por exemplo, ah, vou entregar lá eh vistoria, legal, mas a gente não altera aqui também não sobe. Ou se eu entrego,  
**Renan Santos:** Ah.  
**Marcelo Rodrigues (Marcelinho):** eu vou, ah, tô preparado para mexer agora. Ih, mas o time não terminou. Eu também  
   
 

### 00:55:06

   
**Renato Filippelli:** Tur  
**Renan Santos:** É, então faz sentido, cara. Faz sentido.  
**Marcelo Rodrigues (Marcelinho):** escorrego.  
**Renan Santos:** A gente tava mandando uma abordagem de independência mesmo, tá? De cada squad ser independente. Nesse caso, não necessariamente eles são independentes, né? Na tua visão ali, tipo, eles são plataforma que vão fornecer um recurso pra gente pra gente poder implementar. Nesse sentido, sim, a gente poderia estar cobrando eles mais, mas daí fica mais com a TAT mesmo, tá?  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Renan Santos:** atar esse acompanhamento de roadmap com eles ali. A gente não traz tanto pro técnico porque não tem uma uma cobrança de engenharia ali que a gente precisa. A gente pode acompanhar e tal, mas acho que é mais o Aurélio que tá olhando todo hoje, tá? Ronaldo também. Talvez o Ronaldo consiga ajudar nesses pontos aí, tá? Do que que outros SP t est tão fazendo. Eu não olho do detalhe, tá? Eu sei o que eles têm que fazer e tal. Sei bem macro assim, mas eu não tenho olhado no detalhe. Então é,  
**Marcelo Rodrigues (Marcelinho):** também muita coisa na cara.  
   
 

### 00:55:57

   
**Renan Santos:** não, eu não conseguiria passar detalhado, tá? Mas eu sei o macro ali, acho que a naquela call lá de alinhamento core components é o local. Vale a pena levantar esse ponto aí de a gente precisa ter uma visão melhor do que cada um tá fazendo e e fazer ali mesmo, cada time mostrar ali o que tá fazendo, como é que tá o backlog, enfim, talvez é  
**Gustavo Bertolino:** talvez no pedir pro pessoal eh comunicar no canal de releases alguma coisa que eles estejam já tipo deixando disponível ou pronta no ar e que possa dar uma visão mais clara pra gente, né? Beleza, agora eles fizeram isso e a gente consegue até antecipar próximos passos ou alguma dependência nossa aqui também, não?  
**Renan Santos:** É, eu concordo. Talvez eles não tenham entregue nada ainda em produção, por isso que não tem nada na release lá,  
**Gustavo Bertolino:** Exato.  
**Renan Santos:** tá? Mas eu acho que o ponto do Renato ver se a gente se adiantar, tá?  
**Gustavo Bertolino:** Isso.  
**Renan Santos:** A gente não deveria saber só na release, a gente deveria já saber antes para se preparar para querendo ou não,  
**Gustavo Bertolino:** Да.  
**Renan Santos:** release faz parte da nossa entrega também,  
**Renato Filippelli:** É,  
**Renan Santos:** né? Tipo, poder gerar uma  
   
 

### 00:56:57

   
**Renato Filippelli:** é que assim,  
**Renan Santos:** relógia,  
**Renato Filippelli:** a gente tá em maio, né? No Q2 é junho. Então, tipo,  
**Renan Santos:** né?  
**Renato Filippelli:** tem bastante coisa, né, para entregar. A gente consegue se ajudar, a gente consegue se antecipar em alguma coisa. É mais essa provocação  
**Vinicius Rodrigues:** Угу.  
**Renato Filippelli:** mesmo  
**Marcelo Rodrigues (Marcelinho):** É que eu acho que a gente também tem um bocadinho de coisa para fazer,  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** né? Eu vou sair de féria semana que vem de novo e ainda a terceira vez  
**Renato Filippelli:** de novo.  
**Marcelo Rodrigues (Marcelinho):** aí.  
**Renan Santos:** Como é que fala, Renata? não te contar,  
**Renato Filippelli:** Não tá sabendo não te contar nada.  
**Renan Santos:** não tá  
**Renato Filippelli:** Eu até esqueci de fazer essa piada com você, Marcelinho,  
**Renan Santos:** sabendo  
**Renato Filippelli:** que eu marquei um papo pra gente, aí vi você negou e férias. Falei: "Como assim você não saiu agora?" Uma semaninha  
**Marcelo Rodrigues (Marcelinho):** Festival de férias agora. Aí eu tô fazendo aos poucos também para não me desacostumar.  
   
 

### 00:57:43

   
**Renato Filippelli:** boa.  
**Marcelo Rodrigues (Marcelinho):** Eu eu tirei cinco dias, agora vou tirar 10, depois tirar 15.  
**Renato Filippelli:** Aí depois é em 30.  
**Renan Santos:** achei que você, achei que você falou que tava fazendo aos poucos aqui para não se acostumar, né, mano. Não vou manter manter o ritmo de férias nessa semaninha, dessas duas semaninhas que eu tô trabalhando. Também não vou correr muito porque eu não quero atrapalhar minhas próximas  
**Marcelo Rodrigues (Marcelinho):** Pelo contrário, eu tô correndo para caramba aqui para entregar logo,  
**Renan Santos:** férias.  
**Marcelo Rodrigues (Marcelinho):** que senão  
**Renato Filippelli:** Não, mas beleza. E eu de fato tô em outro time, né? Tô em contat. Eu o tô conversando com o Ronaldo, talvez eu me aproximar um pouco mais agora, né? dividir de fato as atenções ali que eu tava com foco mais aqui e lá tem bastante desafios, como você falou de desses outros perfis, né? A gente conversou hoje, eh, aparentemente tá caminhado, mas ali tem a questão de plataformizar o BSP Conf também. Então, é um tema que eu vou vou tentar ajudar de alguma forma mais ativamente  
**Renan Santos:** É,  
   
 

### 00:58:37

   
**Renato Filippelli:** lá.  
**Renan Santos:** e lá vai pegar muito essa questão do CCB Mânica que a gente tava falando mais cedo, cara, por causa do da história antiga,  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Renan Santos:** principalmente. Tá, eu não entendi ainda se eles estão esperando que a esteira antiga passe toda por backsp. Se essa for expectativa, vocês estão bem ferrado lá de backlog, tá? Inclusive tem uma conversa agora, não sei se você tá nessa aqui. Importante é o nome da agenda.  
**Renato Filippelli:** Tô,  
**Renan Santos:** Letra maiúscula por é contra você  
**Renato Filippelli:** tô.  
**Renan Santos:** mãe.  
**Renato Filippelli:** Eu ainda preciso entender CCV mãe,  
**Renan Santos:** Cara, eu não deixei o que que tem ainda,  
**Renato Filippelli:** mas vamos por parte.  
**Renan Santos:** cara. Mas a galera tem tanto assunto para conversar que eu nem quis perguntar  
**Renato Filippelli:** É.  
**Marcelo Rodrigues (Marcelinho):** É, é, é complicado.  
**Renan Santos:** ainda.  
**Marcelo Rodrigues (Marcelinho):** É porque a gente não vai ter mais a tipo um contrato de de auto direto. Tem essa CCB que é minha linha de crédito. Olha, você está contratando uma linha de crédito aí embaixo dela tem lá crédito com garantia veículo para  
   
 

### 00:59:25

   
**Renan Santos:** Mas,  
**Marcelo Rodrigues (Marcelinho):** lá.  
**Renan Santos:** por exemplo, basta eu criar um contrato lá no ClickSign,  
**Marcelo Rodrigues (Marcelinho):** Vamos ver aqui.  
**Renan Santos:** que é um modelo CCB mãe, e eu tenho modelo CCB filho. Pronto,  
**Marcelo Rodrigues (Marcelinho):** Não, são dois.  
**Renan Santos:** dois modelos.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Renan Santos:** Então,  
**Marcelo Rodrigues (Marcelinho):** são dois modelos que tem que ir ao mesmo tempo.  
**Renan Santos:** ou então o problema é integração mesmo,  
**Marcelo Rodrigues (Marcelinho):** Tudo é aditivo agora.  
**Renan Santos:** tem que gerar dois  
**Marcelo Rodrigues (Marcelinho):** É tudo.  
**Gustavo Bertolino:** Аз  
**Marcelo Rodrigues (Marcelinho):** Sabe o que que é aquele nem aditivo que gerava dois contr?  
**Renan Santos:** modelos.  
**Marcelo Rodrigues (Marcelinho):** Então agora tudo aditivo, gera essa CB mãe e a coisa já no no forcilõe já nasce com esses dois, tipo, é contrato, dois contratos nasce aí eu não sei como é que  
**Gustavo Bertolino:** e duas sessões também, Marcelinho, lá de funding.  
**Marcelo Rodrigues (Marcelinho):** funciona em fund isso daí eu acho que na verdade a sessão acho que é só do é não sei como é não  
**Gustavo Bertolino:** M.  
**Renato Filippelli:** É, né? Vai, pelo que eu entendi, é assim,  
   
 

### 01:00:03

   
**Marcelo Rodrigues (Marcelinho):** sei  
**Renato Filippelli:** a gente vai conseguir trabalhar tudo em cima do mesmo fundo sempre. A ideia é essa,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renato Filippelli:** e a gente não precisar completar ou cancelar um contrato sem sempre manter ele atualizado, eh, aditivos, né, na medida do  
**Marcelo Rodrigues (Marcelinho):** É, é que nem o top,  
**Renato Filippelli:** possível.  
**Marcelo Rodrigues (Marcelinho):** o top aditivo que a gente já faz hoje nesse vai ficar do lado deles,  
**Gustavo Bertolino:** então.  
**Renan Santos:** Eu eu quase quase te coloquei na agenda,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** Marcelinho. Me segurei na hora que eu li ali, ó, como viabilizar o aditivo para Topap. Fal, ah não, cara,  
**Marcelo Rodrigues (Marcelinho):** Ué, já  
**Renan Santos:** não veio. Quem sabe disso é Marcelinho, só cara.  
**Marcelo Rodrigues (Marcelinho):** vimos  
**Renato Filippelli:** Boa.  
**Renan Santos:** Fechou? Então vamos,  
**Renato Filippelli:** Что?  
**Renan Santos:** fechamos aqui. Qualquer dúvida que vocês tiverem, cara, vale puxar sim, tá? Que o Renato para vocês, se estiverem meio perdido com o que os outros times estão fazendo e tal.  
**Marcelo Rodrigues (Marcelinho):** importante.  
**Renan Santos:** É importante, cara. É legal a gente ter essa visão mais cross. Eh, de vez em quando valeria a pena a gente ter, até vou falar com Ronaldo sobre isso, a gente fazer um, a gente tinha lá em alto Monfle, né, Monfle da Tribo, alguma coisa assim, que é agenda onde normalmente a gente passava a tribo toda, né, todo mundo falava um pouco do que tava fazendo. Então, eh, são cerimônias legais assim, cara, que a gente teve mais junto no na primeira entrega mesmo, porque tinha uma dependência maior e agora a gente se afastou bastante desse foco aí de ver o que os outros estão fazendo, mas acho que é legal. Beleza, então bom final de tarde vocês aí.  
**Gustavo Bertolino:** Bom trabalho.  
**Renan Santos:** serviço precisando um Slack.  
**Vinicius Rodrigues:** Valeu,  
**Marcelo Rodrigues (Marcelinho):** Fechu salto.  
**Vinicius Rodrigues:** It's  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Apresentação de Renan Santos:** M.  
   
 

### A transcrição foi encerrada após 01:01:37

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr