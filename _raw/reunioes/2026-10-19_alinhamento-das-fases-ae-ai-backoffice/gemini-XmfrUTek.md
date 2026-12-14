# **ð Observações**  

 out. 19, 2026

## **Alinhamento das fases: AE \<\> AI Backoffice**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [David Alves Pereira](mailto:david.pereira@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Alinhamento das fases: AE \<\> AI Backoffice](https://calendar.google.com/calendar/event?eid=MjVsczB1bjVvN2F1MnJrNzV2b3I0dXFzZzcgbWF0ZXVzLm1hbHZhckBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?usp=drive_web&tab=t.racga31pfdt6) 

  
  

### **Resumo**

Reunião abordou integração inicial via chamadas diretas e ajustes arquiteturais para automação de tarefas com inteligência artificial.  
  
**Integração Inicial e Fluxo**  
Equipe definiu contornar o Decision temporariamente com chamadas diretas enquanto a arquitetura assíncrona evolui.  
  
**Arquitetura e Zorro CRM**  
Participantes alinharam eventos de atualização e atribuição de tarefas para integração adequada com o Zorro CRM.  
  
**Rollout e Tratamento de Erros**  
Planejamento estabeleceu início em modo sombra e conversão de falhas em transbordos para mesas humanas.

  
  

### **Decisões**

## **Alinhada**

  - **Integração inicial de endereço sem o Decision** A integração inicial do caso de uso de endereço será realizada chamando o serviço diretamente, sem passar pelo Decision/DS, enquanto a infraestrutura para modelos assíncronos é desenvolvida em paralelo.
  - **Tratamento de grayzone e pendências via backoffice** Os retornos de grayzone e pendência serão tratados utilizando o fluxo de tarefas de backoffice com atribuição inicial a agentes e posterior escalonamento para humanos.
  - **Implementação inicial baseada em Shadow Mode** O fluxo inicial (V0) será implementado em shadow mode utilizando a escuta do evento de criação de análises, antecipando o desenvolvimento antes da ativação das decisões.
  - **Adocao de assign nulo para transbordo** Ficou decidido que o assign inicial será nulo para evitar a necessidade de tratar o transbordo no momento atual.
  - **Alteracao do comportamento no CRM Bridge** Ficou acordado que o CRM Bridge deve ser alterado para enviar dados ao Zorro somente quando a assign chegar para eles como número, devendo também ouvir o evento de updated.
  - **Controle de escalacao por enum no step** Ficou estabelecido o uso de um enum no controle por step, adicionando uma opção para indicar se há escalation sim ou não para garantir granularidade.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] {Atualizar foto}: Registrar a imagem da sala de reuniões atual.
  - \[Marcelo Rodrigues (Marcelinho)\] {Ajustar documentação}: Revisar o documento do fluxo para refletir as definições alinhadas na reunião.
  - \[Mateus Malvar\] {Alinhar integração}: Definir o cronograma de implementação da chamada em modo sombra com Renato Filipell.
  - \[Renan Santos\] {Documentar fluxo}: Adicionar um exemplo prático do funcionamento do fluxo no CRM Breeder.
  - \[Marcelo Rodrigues (Marcelinho)\] Configurar Listener: Configurar listener para o evento de análise criada no Auto Actions. Esta ação antecipa o desenvolvimento necessário para a V0.
  - \[Marcelo Rodrigues (Marcelinho)\] Mapear Escalamento: Mapear o enum da L Application para incluir a regra de escala escalonada. Definir o identificador de escalonamento no step de backoffice.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar Documentação: Desenvolver o documento de fluxos e arquitetura para a integração. Compartilhar os detalhes técnicos com a equipe para alinhamento.
  - \[Mateus Malvar\] Resumir Tópicos: Resumir os tópicos discutidos na reunião em uma mensagem para Tati e Maria. Facilitar a priorização e organização das tarefas entre as equipes.
  - \[David Alves Pereira\] Ajustar CRM Bridge: Ajustar o CRM Bridge para enviar dados para a Zorro apenas quando o assign estiver preenchido corretamente. Implementar a escuta do evento atualizado.

  
  

### **Detalhes**

**Integração Inicial e Fluxo Assíncrono com o Decision**: Aurelio Saraiva aponta que o serviço de decisão se conecta atualmente apenas a serviços síncronos, enquanto os modelos operam de forma assíncrona. Para evitar atrasos, Aurelio Saraiva solicita que a equipe prossiga com uma chamada de serviço direta (iniciando pelo caso de uso de endereço) contornando temporariamente o Decision, enquanto o time de risco evolui a arquitetura para suportar serviços assíncronos ([00:02:43](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.3y398swmg6s2)). Mateus Malvar questiona sobre prazos e priorização, obtendo de Aurelio Saraiva a confirmação de que a evolução será priorizada concomitantemente, exigindo que futuros casos de uso passem obrigatoriamente pelo Decision ([00:03:55](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.hz132d17ggaz)).

-----

**Definição dos Status de Retorno e Tratamento de Pendências**: Mateus Malvar destaca que os retornos atuais abrangem aprovado, reprovado e zona cinzenta (transbordo), levantando dúvidas sobre como gerenciar o status de pendência. Renan Santos e Marcelo Rodrigues (Marcelinho) debatem que a zona cinzenta segue o fluxo normal, enquanto a pendência geralmente exige ajustes por parte da unidade de negócio ou do cliente ([00:06:10](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.pyihmugpxk9b)). Renan Santos sugere tratar inicialmente a zona cinzenta como pendência, pontuando que a inteligência artificial poderia automatizar motivos caso conheça as regras de negócios, embora Aurelio Saraiva e Renan Santos discutam o limite de conhecimento que os agentes devem possuir sobre tais regras ([00:07:12](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.m3d84m2ex1z0)).

-----

**Parametrização de Regras de Negócio para o Caso de Endereço**: Rodolfo Ferreira De Lima aborda a parametrização de regras utilizando o exemplo de validade de endereço (como o limite de 90 dias), explicando que parâmetros de validade podem ser informados durante a chamada de serviço para tornar os agentes mais agnósticos em relação às unidades de negócio ([00:09:51](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.hbh9wopko9o9)). Aurelio Saraiva questiona se essa parametrização ocorre no momento da execução via parâmetros de API ou por meio de parametrização online sem necessidade de implantação, e Rodolfo Ferreira De Lima confirma que a equipe discute internamente a melhor forma para realizar a parametrização nas chamadas ([00:10:54](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.6hm69gguz15u)).

-----

**Arquitetura de Agentes Específicos e Agnósticos**: David Alves Pereira apresenta duas possibilidades estruturais de execução: agentes específicos com regras próprias da unidade de negócio e agentes agnósticos focados em análise de risco e fraude ([00:10:54](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.6hm69gguz15u)). David Alves Pereira detalha que alguns agentes atuam de forma similar a analistas de formalização, analisando comprovantes e tomando decisões de aprovação, reprovação ou pendenciamento ([00:11:57](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.z88db88o1g0i)). Aurelio Saraiva concorda com a estrutura proposta, fazendo uma analogia com políticas de crédito, e direciona o foco de volta à padronização dos retornos emitidos pela inteligência artificial ([00:12:56](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.v1zethnod36m)).

-----

**Alinhamento sobre o Status de Penciamento e a Entidade de Análises**: Aurelio Saraiva questiona a necessidade de manter o status pendenciado em paralelo com a zona cinzenta, visto que ambos delegam a resolução para operadores humanos. David Alves Pereira esclarece que, em autofim, as pendências ocorrem de forma automática porque agentes específicos ajustam parâmetros e devolvem as tarefas para a esteira, ao passo que a zona cinzenta atua como transbordo ([00:12:56](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.v1zethnod36m)). Marcelo Rodrigues (Marcelinho) e Renan Santos observam que os orquestradores atuais dependem fortemente da entidade de análises vinculada ao backoffice, a qual carece de suporte nativo para ações automáticas de pendenciamento sem uma reformulação do fluxo ([00:14:01](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.d1gnlqxfq1b5)).

-----

**Ajustes Técnicos na Entidade de Análises e Tarefas de Backoffice**: Renan Santos aponta que as rejeições são tratadas atualmente como terminais para tarefas automáticas, sugerindo a configuração de pendências automáticas no mesmo molde ([00:14:51](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.wlyf18ll180m)). Aurelio Saraiva propõe projetar um fluxo no qual o orquestrador trate zonas cinzentas e pendências como rejeições dotadas de atributos pendentes, enquanto Marcelo Rodrigues (Marcelinho) ressalta que o componente autoXloans precisa de modificações para impedir a abertura automática da entidade de análises e permitir que a inteligência artificial conduza o escalonamento ([00:15:43](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.oijfy4iqc101)).

-----

**Delegação de Tarefas para Agentes de Inteligência Artificial via API**: Aurelio Saraiva sugere utilizar APIs existentes para remover operadores humanos atribuídos e reatribuir tarefas a agentes de inteligência artificial em casos de zona cinzenta, bem como rejeitar tarefas ao concluir pendências ([00:18:02](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.uie4e1c0qhht)). Aurelio Saraiva explica que tarefas atribuídas a agentes de inteligência artificial ficarão bloqueadas para distribuição a humanos no Zorro CRM por meio de processos de centro de controle até que o agente desatribua a tarefa ao retornar um resultado ([00:19:04](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.flvgr1fb9dtd)). Marcelo Rodrigues (Marcelinho) concorda que a abordagem soluciona o desafio arquitetural e assume o compromisso de atualizar a respectiva documentação ([00:20:02](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.uebywh4svd6x)).

-----

**Eventos de Criação de Análise e Integração com o Zorro CRM**: Renan Santos detalha que a etapa de validação automatizada acionará o Trust e monitorará eventos de criação de análises para atribuir tarefas ao componente autoXloans ([00:20:02](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.uebywh4svd6x)). Marcelo Rodrigues (Marcelinho) e Renan Santos debatem se as tarefas devem nascer nativamente com a inteligência artificial como proprietária para evitar o direcionamento inadequado ao Zorro CRM ([00:21:12](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.4g9868vgqz3m)). Renan Santos sugere que o Zorro CRM passe a escutar eventos de atualização de análises em vez de eventos de criação, filtrando e determinando quando uma tarefa fica oficialmente disponível para captura humana com base no status de atribuição ([00:23:25](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.j1yqufq9a5dv)).

-----

**Tratamento de Atualizações e Atribuição Nula no Zorro CRM**: Renan Santos questiona quais informações específicas no evento de atualização ditarão se uma tarefa pode ser carterizada, visto que o conceito de dessaturação de atribuição não existe atualmente no módulo de análises ([00:23:25](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.j1yqufq9a5dv)). Aurelio Saraiva orienta manter toda a lógica dentro dos eventos de atualização em vez de fragmentar em eventos específicos, cabendo ao criador do CRM filtrar o envio ([00:24:49](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.tijghmom3jwg)). Renan Santos e Marcelo Rodrigues (Marcelinho) discutem se a atribuição de tarefas pode assumir valores nulos ou de sistema para permitir que o Zorro CRM reconheça quando uma tarefa está sem responsável e disponível ([00:24:15](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.lo95kkijqekj)) ([00:25:27](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.o4k9v61sdb57)).

-----

**Padronização de Tarefas com Padrão Humano ou de Inteligência Artificial**: Aurelio Saraiva propõe instituir um mecanismo no módulo de análises para estipular se uma tarefa destina-se a humanos ou a inteligência artificial, fazendo com que todas as novas tarefas nasçam com o padrão humano, exceto as de residência que priorizarão agentes virtuais ([00:25:27](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.o4k9v61sdb57)). Marcelo Rodrigues (Marcelinho) sugere aproveitar os enums existentes nas máquinas de estado de etapas para configurar se uma tarefa de backoffice envolve escalonamento por inteligência artificial ([00:26:13](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.66li3yqyq25k)). Aurelio Saraiva encerra a discussão sobre o ponto devido a restrições de horário, ratificando o alinhamento para prosseguir com a integração da aplicação e os quatro status principais ([00:27:06](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.xzgiexmjbfr5)).

-----

**Estratégia de Rollout em Modo Sombra para a Versão Zero**: Mateus Malvar apresenta o planejamento de implantação da Versão Zero, com início em modo sombra previsto para a semana seguinte, e aponta uma migração em curso de autoXloans para produtos de empréstimo que demanda alinhamento de cronograma com Renato Filipell ([00:28:02](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.n63m60xrjotf)). Renan Santos corrobora que iniciar pelo modo sombra e chamadas assíncronas é viável, embora exija modificações nas camadas de aplicação, criação de novos eventos e atualização de ouvintes de carterização ([00:29:03](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.8i14l2h5gg07)).

-----

**Transição da Versão Zero para a Versão Um com o Decision**: Marcelo Rodrigues (Marcelinho) esclarece que a Versão Zero opera fora do serviço de decisão, enquanto a Versão Um se integrará ao Decision assim que a equipe solucionar a arquitetura de retornos assíncronos ([00:30:08](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.yuufpjei8hir)). Mateus Malvar expressa preocupação sobre as unidades de negócio terem ciência direta de políticas baseadas em agentes em vez de rotear tudo por meio do Decision, mas reconhece a necessidade arquitetural ([00:30:55](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.1dnvwobczc0)). Marcelo Rodrigues (Marcelinho) e Mateus Malvar alinham as convenções de nomenclatura, definindo a integração inicial em sombra como Versão 0.1 antes da migração definitiva para o Decision ([00:32:57](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.g76vej2gpo3b)).

-----

**Detalhamento do Fluxo de Retorno e Tratamento de Eventos na Versão Dois**: Renan Santos mapeia os fluxos da Versão Dois, nos quais o componente autoXloans escuta eventos de criação de análises para acionar avaliações automatizadas ([00:35:05](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.6ub1nyj6gjtb)). Marcelo Rodrigues (Marcelinho) explica que a Versão Zero utiliza um ouvinte do tipo disparo e esquecimento, ao passo que a Versão Dois introduz o tratamento ativo de decisões e retornos de status ([00:36:43](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.e8n060n60pa7)). Mateus Malvar valida a abordagem em modo sombra e convida a equipe a debater a mecânica de retorno de veredictos para a fase subsequente ([00:37:56](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.7r9ptx4hclmf)).

-----

**Uso de Atribuições como Feature Flag Automática**: Marcelo Rodrigues (Marcelinho) propõe utilizar a atribuição de tarefas como uma chave de recurso automática, fazendo com que o componente autoXloans verifique se a tarefa está atribuída à inteligência artificial no momento da criação para decidir entre acionar o fluxo automatizado ou seguir pelo caminho legado ([00:38:57](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.kkuazlsov3is)). Renan Santos e Marcelo Rodrigues (Marcelinho) debatem restrições técnicas referentes a atribuições nulas versus de sistema e como o componente autoXloans deve ser atualizado para criar etapas com atribuições pré-definidas para os novos fluxos ([00:40:57](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.fkzszoxwwyce)). Renan Santos questiona se a aplicação deve gerenciar isso nativamente ou via chaves de implantação, e Marcelo Rodrigues (Marcelinho) confirma que a lógica na aplicação controlará a atribuição ([00:42:41](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.lokgnmkqx923)).

-----

**Macrofluxo do Orquestrador versus Chamadas Prévias de Inteligência Artificial**: David Alves Pereira sugere acionar a inteligência artificial antes de criar a etapa de garantia de automóveis ([00:43:43](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.fub0e7ts04)). Marcelo Rodrigues (Marcelinho) argumenta contra, afirmando que o orquestrador deve manter o controle do macrofluxo emitindo primeiramente o evento de criação de análise, preservando a flexibilidade arquitetural para regras de negócio como atrasos obrigatórios antes do encaminhamento ([00:44:49](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.99x5i4neucii)). David Alves Pereira pondera e concorda que consumir o evento após a criação da etapa é necessário para reter as capacidades de macro-orquestração ([00:45:52](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.ujy8g3ftnesz)).

-----

**Cronograma e Mapeamento de Status para Resposta do Agente**: Mateus Malvar estabelece a meta de iniciar o modo sombra na semana seguinte, seguida pela integração dos veredictos (aprovado, rejeitado, pendente e transbordo) ([00:46:38](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.doseu1pexr3c)). Renan Santos detalha o mapeamento técnico para as respostas, esclarecendo que os status correspondem a aprovação, rejeição (incluindo pendências tratadas pelo orquestrador), transbordo (removendo a atribuição) e atualizações de dados para etapas como comprovante de residência ([00:47:58](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.25cucxm0llja)). Renan Santos sublinha que rejeições e pendências são tratadas estruturalmente como rejeições, cabendo ao orquestrador decidir se o fluxo do cliente deve ser reiniciado com base no código de motivo ([00:50:04](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.ppp9y3py7bkg)).

-----

**Tratamento de Erros e Direcionamento para a Mesa Humana**: Marcelo Rodrigues (Marcelinho) e Renan Santos debatem como tratar falhas em tarefas, com Marcelo argumentando que erros não devem encerrar etapas ou concluir tarefas prematuramente ([00:51:01](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.9xfzrm6jr28u)). David Alves Pereira e Mateus Malvar compartilham exemplos em que falhas de infraestrutura ou de sistemas externos (como indisponibilidade no Detran) são convertidas em transbordos direcionados a mesas humanas com alertas associados, evitando o travamento permanente dos leads ([00:53:14](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.uribcfi67gpe)) ([00:57:15](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.uxgopr31bcqf)). Renan Santos e Marcelo Rodrigues (Marcelinho) convergem no entendimento de que tratar erros via transbordo evita gargalos de capacidade em comparação com deixar tarefas retidas em estado de erro, ponderando contudo sobre a eventual necessidade de mecanismos de disjuntor caso o volume de falhas aumente ([00:55:00](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.s054x4n7c6t0)) ([00:56:22](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.6a2x38qe9i37)).

-----

**Tratamento de Erros e Atribuição de Tarefas**: Renan Santos aponta que falhas na aplicação devem retornar um erro 500, visto que não há um erro mapeado específico. David Alves Pereira classifica essa situação como um cenário catastrófico, enquanto os demais casos são tratados como transbordo. Renan Santos sugere definir a atribuição inicial como nula para os casos de transbordo que não necessitam de tratamento imediato, embora a longo prazo, conforme pontuado por Marcelo Rodrigues (Marcelinho), a disponibilidade de pessoas para tratar tarefas manuais será reduzida ([00:58:54](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.6y61anlebway)).

-----

**Mecanismos de Retentativa e Integração com Sistemas Externos**: Marcelo Rodrigues (Marcelinho) alerta sobre o risco de retornar erros diretamente ao sistema "des", o que provocaria repetições internas (retry). Renan Santos e Mateus Malvar esclarecem que erros 500 ocorrem devido ao crivo e ao fornecedor, que já contam com tratamentos próprios para retentativas ([00:59:31](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.m585fjtidwyn)). David Alves Pereira reforça que, atuando como um novo fornecedor, a camada externa realizará as tentativas necessárias até obter a decisão final, exigindo resiliência da equipe ([01:00:16](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.zciec1cfbgzm)).

-----

**Modificações na Lap e no CRM Bridge**: Renan Santos detalha que a análise na Lap deve nascer associada ao sistema, e a emissão do evento de atualização (\`analysis\_updated\`) precisa ser implementada para gerenciar a alteração de atribuição e a conclusão da etapa. No CRM Bridge, a modificação requer o envio de dados ao Zorro somente quando a atribuição chegar como número, exigindo também a escuta do evento de atualização ([01:00:59](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.g4sy7ht0ssg9)).

-----

**Versão 2 da Lap e Granularidade de Etapas**: David Alves Pereira discute a versão 2 da Lap, indicando que apenas a etapa de endereço deve nascer assinada, enquanto as demais devem começar com atribuição nula. Marcelo Rodrigues (Marcelinho) explica que o controle pode ser gerenciado por tipo de etapa através de um enum existente, no qual será incluída uma opção para definir a presença de escalonamento (\`escalation\`) com granularidade ([01:01:47](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.xql9iigrglg8)). Renan Santos confirma que a análise definirá a atribuição com base nesse enum ([01:02:47](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.79xnb2yn62g5)).

-----

**Validação de Código e Alinhamento de Cronograma**: Marcelo Rodrigues (Marcelinho) compromete-se a revisar o código e elaborar um documento descritivo para orientar Mateus Malvar nas interações ([01:03:33](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.apym5vprkvr6)). Mateus Malvar ressalta a importância de alinhar o cronograma e o rollout com o time responsável pelo "des" ([01:04:32](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.j4xnx55q8f67)). Por fim, Renan Santos discute a indefinição na priorização da equipe de orquestração sob a gestão de Tati, sugerindo que o time de Mateus Malvar pode assumir as implementações caso não haja disponibilidade de recursos, e encerra a reunião propondo um resumo dos tópicos para alinhamento com as partes interessadas ([01:05:32](https://docs.google.com/document/d/1Rv52wLAzg4Ug1yk8wCfET2dfNAkZ7AmnBaxXmfrUTek/edit?ouid=108913238464406425154#heading=h.9l3e6wq51b7a)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=04lIo7tb7T378r186hgrDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 19, 2026

## **Alinhamento das fases: AE \<\> AI Backoffice - Transcrição**

### **00:00:34**

  

**Marcelo Rodrigues (Marcelinho):** E aí,

**Mateus Malvar:** E aí,

**Marcelo Rodrigues (Marcelinho):** beleza?

**Mateus Malvar:** tudo certo?

**Marcelo Rodrigues (Marcelinho):** Sempre presencial,

**Mateus Malvar:** Como é que é? Sempre um presencial.

**Marcelo Rodrigues (Marcelinho):** sempre no presencial.

**Mateus Malvar:** Agora não. E pior que lá na sala que que a gente tá ficando não é nessas baias, né? É o fundo de uma sala de reunião. Depois eu tenho que tirar uma foto de lá.

**Marcelo Rodrigues (Marcelinho):** Tem que tirar atualizar.

**Larissa Castioni:** Bom dia,

**Mateus Malvar:** Você

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Mateus Malvar:** vai em dezembro, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Vou exempar de novo. Você vai também,

**Mateus Malvar:** Será que será que vai ter festa?

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Malvar:** Eu vou.

**Marcelo Rodrigues (Marcelinho):** Pois é, né? Vai ter o presente, né? Faz tempo que não tem presente é festa,

**Mateus Malvar:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

**Rodolfo Ferreira De Lima:** Bom dia, pessoal.

**Mateus Malvar:** Bom dia.

**Larissa Castioni:** Bom dia, Yeah.

**Aurelio Saraiva:** Oi pessoal, bom dia.

**Rodolfo Ferreira De Lima:** Bom dia,

**Mateus Malvar:** Bom dia.

  
  

### **00:01:42**

  

**Mateus Malvar:** Deixa eu ver quem deu a aqui. Acho que foi só a gente. Eu acho que já dá para começar.

**Aurelio Saraiva:** Acho que o ia entrar.

**Mateus Malvar:** Eh,

**Aurelio Saraiva:** Pera aí.

**Mateus Malvar:** ele tava como talvez

**Aurelio Saraiva:** Ah, tá. Acho que deve ter conflito. Tá beleza.

**Mateus Malvar:** eh, bom, então, já iniciando, eu acho que são basicamente duas pautas que a tradou tendo, né? Uma integração de como a gente vai fazer eh a chamada, né, o o gatilho ali para pro fluxo startar. E aí meio que já tá definido ali, pelo menos que o Edu trouxe, de como que a gente vai eh passar no fluxo ali de eh decide, né, de maneira geral ali. Preciso alinhar ainda alinhar ali com ele, mas eu acho que esse daí já tá mais claro de como que a gente vai fazer. Vai lá,

**Aurelio Saraiva:** Tá?

**Mateus Malvar:** velho.

**Aurelio Saraiva:** Eh, esse aí não tá tão claro ainda, não. Tá assim, o fluxo é esse,

**Mateus Malvar:** Não.

**Aurelio Saraiva:** tá? Então, mas eh para linha rapidinho, tá?

  
  

### **00:02:43**

  

**Aurelio Saraiva:** Eh, o fluxo é esse, mas tem uma uma evolução ali em decision que a gente precisa fazer para suportar os modelos, essa essa nova camada de decisão, tá? O decision tava se conectando basicamente a serviços que são síncronos, né? E os modelos são assíncronos, tá? Então tem uma camada ali que o time vai precisar ajustar ainda para suportar outras coisas, tá? Eh, então assim, o o que que a gente vai fazer aqui pra gente não atrasar vocês mais no no processo aí, tá? Eh, vocês vão seguir com aquele serviço lá do Oi, análise engineer, tá?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** Eh, a Marcelinho auto ali, tá? Ele vai chamar o serviço diretamente, tá? Sem passar pro DS inicialmente, tá? Eh, e aí a gente vai integrar ali com, por exemplo, eh, qual que é o primeiro user case que a gente vai fazer? É endereço, né?

**Rodolfo Ferreira De Lima:** Isso.

**Mateus Malvar:** de endereço.

**Rodolfo Ferreira De Lima:** Endereço.

**Mateus Malvar:** M.

**Aurelio Saraiva:** Endereço, né? OK? Aí vocês vão seguir com basicamente com endereço ali, tá?

  
  

### **00:03:55**

  

**Aurelio Saraiva:** Eh, e isso não trava vocês aí, por exemplo, para vocês seguirem, tá? Ou seja, seguem ali, né? Ah, tudo mais. Eh, temos o vamos vai ficar um resíduo aí de que a gente vai precisar rever ali no autoex law, que vai estar se conectando diretamente ao serviço, tá? E esse é o negócio que a gente não quer, né? Eh, em paralelo, tá? Eh, eu já tô vendo com o time de de risque ali, tá? De Protetec, pra gente evoluir essa parte do decision, tá? Para conseguir suportar um um serviço que seja síncrono ali, tá? Eh, e aí depois a gente volta e corrige esse ponto aí do do endereço, tá? Ponto de atenção aqui é, OK, vamos eh vamos fazer o rollout de endereço, mas se a gente for seguir para outro us, o novo us case precisa estar no DS antes, tá? ficou.

**Mateus Malvar:** Beleza. E aí,

**Aurelio Saraiva:** É,

**Mateus Malvar:** só uma dúvida,

**Aurelio Saraiva:** eu eu tô tentando encontrar algum meio termo aqui para não para

  
  

### **00:05:03**

  

**Mateus Malvar:** não? Perfeito. Eh, por mim tranquilo. Inclusive, eh, quando o pessoal habilitar, a gente faz esse essa, esse chaveamento, né, tipo para se passar pro 10, assim. Eh, o único, meu único ponto de atenção seria o com relação ao prazo, assim, que se o pessoal não for priorizar, aí talvez vai prolongar muito as outras integrações, sabe?

**Aurelio Saraiva:** a gente já vai,

**Mateus Malvar:** Eh,

**Aurelio Saraiva:** a gente vai priorizar Agora assim, já o ponto é que ele não vai eh tipo eh ficar pronto isso e depois vocês fazer uma sequência tipo cascata, sabe? Eh, atrasaria muito mais vocês nesse momento, tá? Então, eh, você segue, tá, primeiro piloto ali em cima desse novo serviço. E aí, eh, enquanto vocês estão fazendo isso, a gente já tá tentando, já tá vendo de executar esse ponto ali no decí, tá? E aí quando antes de vocês partirem pro próximo case,

**Mateus Malvar:** M.

**Aurelio Saraiva:** vocês têm esse ponto aí de integração com o DS antes, tá?

**Mateus Malvar:** Beleza,

**Aurelio Saraiva:** Aí é só para só pra gente alinhar para que não com novos use case até que a gente resolva esse ponto aí, tá?

  
  

### **00:06:10**

  

**Mateus Malvar:** tá? Eh, e aí só um outro ponto de visibilidade. Hoje lá retorna aprovado, reprovado e Greyzone. Eh, hoje a gente, o GRE zone hoje pra gente seria transbordo, né? E mas ainda tem um cenário de pendência. Eh, você tem visibilidade se a gente cria um novo ou se a gente faz por baixo por variável, alguma coisa assim. Se é passando por decis,

**Aurelio Saraiva:** Mas no final e no final um transbordo nada mais é comone também, né? O ponto é que eu tenho escalation,

**Mateus Malvar:** o transporo,

**Aurelio Saraiva:** né? Eu tenho escalation.

**Mateus Malvar:** sim. O problema é a pendência.

**Aurelio Saraiva:** Por qual que é a diferença da pendente?

**Mateus Malvar:** Eh, o GRON segue o fluxo, a pendência normalmente pode ter algum cenário de ajuste da BI, por exemplo, ou pro cliente.

**Renan Santos:** Prisone cai pro analista,

**Mateus Malvar:** F.

**Renan Santos:** né? Eh, tomar decisão, porque a IA não conseguiu tomar decisão. O, a pendência é para voltar pro cliente. Seria uma decisão da IA de que, ó, o cliente tem que fazer algo.

  
  

### **00:07:12**

  

**Renan Santos:** Eh, então ainda seria uma decisão. O problema da IA tomar essa decisão hoje é que ela precisa, não é um problema, tá? Mas ela precisa da lista de pendências lá. Mas ela poderia, se ela, se ela lê a nossa lista de pendências, que são motivos de motivo de pendência que a gente fala, né, motivos de recusa, ela conseguiria associar com um dos motivos, ela poderia fazer tipo um refúcio automático do cliente ter essa opção, tá?

**Marcelo Rodrigues (Marcelinho):** É, mas o problema é que a gente não tem hoje a entidade análises, ela só roda em backoffice, né?

**Renan Santos:** É, então isso que eu ia, por isso que eu perguntei lá, Marcelinho, porque no começo da tradurlio falou que a gente ainda usaria análises,

**Aurelio Saraiva:** Sì.

**Renan Santos:** aí eu perguntei se respondeu que ficaria no automátic antes. Ficar no automátic não existe análise ainda. Eh, nesse caso não tem como gerar pendência.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Aí, aí o que eu falei, trata o Grezone como trata como Greyzone, escreve ao contrário, trata como gray zone pendência, tipo, eh, retorna grayzone e o humano faz a pendência lá.

  
  

### **00:08:07**

  

**Renan Santos:** Eh, aí funciona se for rodar no automático, se for rodar dentro de uma análise, literalmente aí, ah, já existia análise, aí ele poderia fazer o automático, tá? Aprendência automática

**Marcelo Rodrigues (Marcelinho):** Mas é que a gente vai precisar repensar então esse esse fluxo, porque assim, hoje não existe penciamento automático, hoje não existe.

**Renan Santos:** hoje não existe.

**Marcelo Rodrigues (Marcelinho):** O que tem é o backoffice que vai lá e coloca lá rejeitei, mas é como que eu resolvo isso? Ah, resolvo com eh cliente, né? Motivo de cliente. Aí ele vai lá e reabre. Mas assim, se der para fazer esse negócio que você falou, acho que funciona, né? Tipo, joga Gray Zone, vai abrir para uma pessoa lá só para ela pegar e jogar pro ela mesmo colocar lá o status lá com pendência. Yeah.

**Renan Santos:** É, se é um se a IA já sabe qual é a pendência, vou dar um exemplo, tá? Documento de residência, mais de 90 dias, a I consegue extrair a data, ela consegue aplicar a regra.

  
  

### **00:09:09**

  

**Renan Santos:** O problema é que ela vai ter que conhecer a regra, que é uma regra de alto, tá? Não sei se é uma regra de alto, sei lá, não sei se eu também pode aceitar mais tempo, tá? Acho que esse que é o ponto. Se a gente quiser colocar essas regras na IA,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** facilita porque eu evito uma ação manual num ano só para fazer a mesma coisa que já sabe.

**Aurelio Saraiva:** M.

**Renan Santos:** Então seria um eh como evolução é interessante, dá para começar com Grazone e depois a gente discute, tá? É uma opção. Mas acho que por isso que eu falei, não é não é só não é só conhecer o motivo, eu tenho que conhecer a regra e a regra fica com a BU. Aí eu não sei o quanto a IA deveria conhecer as regras da BU.

**Aurelio Saraiva:** É, então eu acho que aí deveria conhecer o mínimo de regra,

**Mateus Malvar:** M.

**Aurelio Saraiva:** né? Coisa genérica deveria ser, né? Porque senão eh a cada nova mudança a gente vai ter que mexer na no agente, né?

  
  

### **00:09:51**

  

**Aurelio Saraiva:** Isso vai gerar um trabalho eh estranho, né?

**Rodolfo Ferreira De Lima:** Ah,

**Aurelio Saraiva:** Fala aí,

**Rodolfo Ferreira De Lima:** esse exemplo aí,

**Aurelio Saraiva:** Rodolf.

**Rodolfo Ferreira De Lima:** esse exemplo que só você colocou aí do tempo de validade, a gente pensou como sendo um parâmetro mesmo que eh poderia ser informado. Então, sei lá, eh, em Altofim também é 90 dias, né, que a gente fez, mas se a gente quiser, por exemplo, que isso seja parametrizado, quando foi feita a chamada, você passa o tempo de validade que a BU aceita. Isso é uma das coisas que ele poderia parametrizar, né, nesse case específico de endereço. E aí a ideia é pensar em agentes ali que sejam que recebam ali essas configurações para que eles consigam eh transpor essa regra lá internamente, mas ele receberia essa informação do da data de vencimento aí nesse nessa versão inicial que a gente colocou.

**Renan Santos:** Hoje essa regra tá fixa,

**Rodolfo Ferreira De Lima:** Eh, não, em autofim, sim. no nesse nessa versão mais agnóstica bu a gente tá fazendo, ela é parametrizada, ela vai ser parametrizada no caso,

  
  

### **00:10:54**

  

**Renan Santos:** tá?

**Rodolfo Ferreira De Lima:** né? Eh,

**Aurelio Saraiva:** Mas é parametrizada na hora que a gente tá executando ou vai ter parametrizada de outra forma?

**Rodolfo Ferreira De Lima:** assim a nossa ideia na na chamada, na chamada ali no caso, né? A gente pensou na chamada, mas assim, claro que a gente tá a gente tá ainda discutindo aqui internamente como a gente vai fazer da melhor forma, mas a ideia é isso tudo a gente poder parametrizar.

**Aurelio Saraiva:** Tá? Ante a eh a parte de mentalização assim, se for chamada de IPI ou coisa assim, né? Com parâmetro, OK? Se for desenvolver algum tipo de parametrização online, sabe, sem deploy, eh, aí depois a gente conversa, né?

**Rodolfo Ferreira De Lima:** Tá bom.

**Aurelio Saraiva:** Ja.

**David Alves Pereira:** Falando sobre os agentes, eu vejo eh duas coisas, né, que são de responsabilidade assim nossa aqui da BU de de executar. A gente vai ter agentes que têm regras específicas da BU e agentes agnósticos, sabe? Eu vejo agentes tipo pensados em risco assim de análise de fraude, etc.

  
  

### **00:11:57**

  

**David Alves Pereira:** mesmo, mas a gente igual em Altofim também tem agentes que tomam decisões, vamos se dizer assim, igual um analista mesmo de formalização, sabe? Então ele analisa o de fato o comprovante, vou dar o exemplo, pega a regra que é recebida de uma forma igual o R explicou a agnóstica da BU e toma uma decisão se ele vai aprovar, se ele vai seguir com aquilo, com aquelas informações que ele recebeu ou se ele vai reprovar ou penciar e etc, né? Então, a gente pensou nesses nessas duas possibilidades de de execuções, sabe? Tanto uma orquestração de agentes para tomar uma decisão no lugar de um analista, quanto para agnósticos mesmo de risco, vamos se dizer assim, né, de validação de fraude, esse tipo de coisa. M.

**Aurelio Saraiva:** Não. Eh, eu acho que faz sentido assim, tá? Ah, tá, D. Eh, total total sentido, tá? Quando a gente olha, por exemplo, por uma analogia com as políticas do crio, né, a gente tem política específica por BU, né? Então, eh, tudo bem assim, né?

  
  

### **00:12:56**

  

**Aurelio Saraiva:** Eh, e eu acho que a isso aí a gente pode evoluir com depois com com o tempo, né? Como é que a gente vai especializar cada um deles, né? Mas eh eu acho que na discussão aqui não ficou claro ainda os quatro retornos que a IA vai retornar que o Malvá retornou, né? Tipo, eh, OK, eh, sucesso rejeitado, tá OK? Mas eh, o exone penciado, né? Eu acho que esse penciado é que tá sobrando aqui em termos de padrão, que a gente não sabe exatamente o que fazer, né? Eh, e aí, eh, eu queria entender o o que que a gente tá eh eh OK, a gente tem grezone e a gente tem o penciado, né? OK. Mas o Gone delega pro humano resolver, mas do penciado também delega pro humano resolver. É assim,

**David Alves Pereira:** Não,

**Aurelio Saraiva:** não?

**David Alves Pereira:** o pendenciado tem que ser automático também. Tipo em Altofim, por exemplo, a o igual eu falei,

**Aurelio Saraiva:** Угуm.

**David Alves Pereira:** a gente tem agentes específicos, né, para BU, então ele sabe o que que precisa de ajustar para poder e aí ele já devolve automaticamente pra esteira num tela.

  
  

### **00:14:01**

  

**David Alves Pereira:** É porque Autofim tem a tela de pendência, né? Então um pouco diferente de autoe equity. Então, pensando em altofim, a genteva e já vai pra tela específica ali que ele precisa, que o logista precisa de resolver a pendência e automaticamente ele já resolve lá dentro da esteira mesmo, volta de novo pro fluxo de A, ela valida aí se não consegue tomar decisão. Aí a GRZON que é o transbordo que a gente chama, né? Então é a pendência ela teoricamente é automática também.

**Marcelo Rodrigues (Marcelinho):** É o que acontece com backofficehoje, né? Você lembra lá que o pessoal fala lá em backofice,

**David Alves Pereira:** M.

**Marcelo Rodrigues (Marcelinho):** ah, ele chega na tela e fala rejeitar. Aí você dá um motivo, um, alguns motivos que você selecionar podem ser rejeição mesmo e alguns pode ser penciamento. E aí os que tm resolução lá cliente, ele reabre já automaticamente. Então o orquestrador já sabe. Só que o ponto é que hoje o orquestrador depende da entidade análises.

  
  

### **00:14:51**

  

**Marcelo Rodrigues (Marcelinho):** Ele tá muito focado nessa entidade de análise que tá amarrada ao backoffice.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Aí acho que precisa. precisaria pensar se faria sentido de alguma forma ter essa entidade de análise também, sei lá, com uma outra tipificação para ela também se adequar quando é uma análise automática, porque hoje só análise de bec que tá com essa funcionalidade. Что?

**David Alves Pereira:** Entendi.

**Renan Santos:** Acho que só complementando aqui,

**David Alves Pereira:** Yeah.

**Renan Santos:** Orélio, lá atrás a gente decidiu seguir eh mesmo paraa pendência com status rejected. A gente não quis criar um status de pendência. Eh, e aí a gente tratou a rejeição como dois camisas. Eu posso rejeitar a step e ser uma pendência e posso rejeitar e ser uma rejeição que é o descarte da

**Aurelio Saraiva:** Угу.

**Renan Santos:** lata. Eh, só que isso a gente a gente deixou fixo nas tarefas de backoffice, o tipo backofice. Então, por uma análise automática, talvez não faça sentido marcar ela rejeitada e ela gerar uma nova tarefa,

**Aurelio Saraiva:** Eh,

  
  

### **00:15:43**

  

**Renan Santos:** porque hoje é rejeitado, acho que é terminal, né, Marcelinho, para tarefas automáticas, né? sempre que dá rejeitado a gente descarta,

**Marcelo Rodrigues (Marcelinho):** Não necessariamente.

**Renan Santos:** não necessariamente.

**Marcelo Rodrigues (Marcelinho):** Não necessariamente

**Renan Santos:** Ah, então poderia poderia ser uma uma pendência automática no mesmo molde. Então, só o orquestrador que teria que conhecer esse processo, tipo, não é só becoffice, é também automáticos que podem gerar isso.

**Marcelo Rodrigues (Marcelinho):** é que hoje só rejeita. Hoje a regra é hoje é essa, mas não uma coisa cravada na pedra. Você pode mudar.

**Aurelio Saraiva:** é que eu acho que Eh, a gente pode desenhar um pouquinho melhor, mas eh me parece que eh a gente vai ter que reagir a decisão a decisão do do agente, né, de forma diferente, né, porque no final do dia, por mais que eu tenha por mais que eu tenho a gray zone e o penciamento ali, né, pro orquestrador nada mais é do que um reject com uma pendência. Então, a nível de orquestrador continua igual, né? Agora, quem tá consumindo o evento, né, Marcelinho, então, por exemplo, ah, chegou um evento ali de penciar, né, alguém tem que alguém tem que marcar step na L application, né, que que foi concluída, né, nesse caso vai ser auto Xon, ou seja, se chegou alguma coisa pendente, ele vai rejeitar a tarefa com uma pendência, correto?

  
  

### **00:17:01**

  

**Aurelio Saraiva:** Assim, você chegou a Gone, ele vai tomar uma outra decisão.

**Marcelo Rodrigues (Marcelinho):** Então é que é assim, eh, lembra que a gente falou que a gente tava na linha de backoffice que a gente ia ter escalation? Essa situação me parece o escalation,

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** só que a gente não tá indo pelo caminho de escalation, a gente tá indo pelo caminho do automatic antes de do de chegar no backofice.

**Aurelio Saraiva:** Não, eu tô imaginando direto, na verdade eu tô imaginando o caminho do backoffice, tá? Ou seja, na verdade eu tenho, eu criei uma tarefa de backoffice que ela já foi derivada com uma gray zone da eh de trust, né?

**Marcelo Rodrigues (Marcelinho):** Então aí que tá o problema,

**Aurelio Saraiva:** Ou seja,

**Marcelo Rodrigues (Marcelinho):** né? Porque assim, a tarefa de backoffice hoje ela quem reage é direto front, a gente teria que adequar paraa BU tomar controle, né? Então, AutoCT Lunas passaria, então a gente tem que alterar L application para não abrir automaticamente lá a entidade de análises. E quem reagir à criação do step de coffice pending ser auto para fazer o escalation.

  
  

### **00:18:02**

  

**Aurelio Saraiva:** Não, não, não, mas não necessariamente, tá, Marcelinho, porque assim, eh, continua abrindo a tarefa de análise igual ali assim, sabe? Só que a questão é a tarefa,

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Aurelio Saraiva:** a tarefa de análise, né? Ela vai tá assinada por um agente. Ou seja, se eu se eu assinei ela eh designei ela para um agente resolver, né? Ou seja, significa que eu chamei a a solução aqui do do time de fact, certo?

**Marcelo Rodrigues (Marcelinho):** Mas, mas eu tenho que ter um status.

**Aurelio Saraiva:** E aí a E aí a aí a tarefa tá bloqueada, por exemplo, ela tá bloqueada, ou seja, nenhum humano deveria pegar aquela tarefa porque o agente tá resolvendo ela. Aí é o agente vai devolver o resultado. Dependendo do resultado, ele vai aprovar ou ele vai rejeitar ali. E dependendo da situação, eu vou chegar zone, né? Eh, eu aí sim eu vou fazer um processo de de escalation, ou seja, eu vou tirar a designação do agente e vou talvez reatribuir ela para um humano. Ou seja, a própria análise, ela tem esse o processo de escalation ali.

  
  

### **00:19:04**

  

**Aurelio Saraiva:** Ela tá preparada hoje? Provavelmente não sei.

**Marcelo Rodrigues (Marcelinho):** Ну

**Aurelio Saraiva:** Eh, eu não tenho certeza se eu consigo trocar o a designetização. É, eu acho que sim, tá? Eu acho que tem IPI, tá? para remover a a pessoa que tá atribuída e inserir outra, né? Então assim, eu usaria esse mecanismo aí da análise, né, para fazer essa tomada de decisão dessa forma, tá? Aí sim, aí daria para fazer, ou seja, quando eu chego uma tarefa zone, eu removo o agente de A e delegoo para humano. Quando chega uma tarefa de pendência eu rejeito a tarefa porque ele concluiu,

**Marcelo Rodrigues (Marcelinho):** Perfect.

**Aurelio Saraiva:** né? E com uma com uma atividade em si. No final é uma tarefa de backofficeque eu tô orquestrando, só que em vez de eu eh eu ter um mano, né, eu tô passando pelo pelo agente orquestrando fluxo ali, né? E aí, como a gente vai marcar a tarefa que ela vai est delegada por um agente, né, quando ela for lá para para Zor CRM, tá?

  
  

### **00:20:02**

  

**Aurelio Saraiva:** Eh, essa tarefa ela não vai ser distribuída, porque a gente tem o processo de CC lá, né? Ou seja, ela não vai ser distribuída para um eh para um humano eh resolver, porque ela já tá atribuída com alguém. Ela só deveria voltar a hora que eu desmarcar essa tarefa novamente. Pode ter algum furo nesse fluxo, tá? Mas a gente tem que tá mascaria beres tá.

**Marcelo Rodrigues (Marcelinho):** Mas faz sentido. Acho que agora encaixou mesmo. Eu tinha criado a doc aqui, mas eu vou ajustar.

**Aurelio Saraiva:** What?

**Mateus Malvar:** está no mudo, Renan.

**Renan Santos:** Foi mal, falei bastante. Aqui entra naquilo que eu te passei lá, Marcelinho, no na trad lá. Então, eu tinha entendido lá no início que era isso aqui mesmo, que é o que o Aurélio comentou agora. A gente teria uma a step de validation automática que vai chamar Trush.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Só ela vai retornar sempre GR zone hoje quando ela tem GR zone ela joga aqui pro Residental Backoffice. E o que o A1 vai fazer aqui é aquela sequência que eu comentei, né?

  
  

### **00:21:12**

  

**Renan Santos:** Escuta o evento de análises created, que daí é a a análise que é criada sempre que o BOF você tem aqui. Ah, assina a tarefa. Aí eu não sei exatamente como é que funcionaria isso aqui, porque a teoricamente vai ficar marcado lá que o autoex low está como dono da tarefa, né, pelo padrão. Hoje não tem uma saind que eu posso passar o nome e falar que é i, mas depois a gente discute qual que seria o o correto, tá? Talvez a Ia fazer isso, sei lá.

**Marcelo Rodrigues (Marcelinho):** É que tem aí,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** aí que a gente precisa discutir melhor ali tecnicamente, tá? Porque não vai ser tão simples assim. Eu acho que a própria L application deveria nascer com uma outra coisa para não deixar disponível, porque senão, se ele já nascer assim, ele já vai disparar o evento lá dentro. Ele tem que nascer já com esse saini lá de eh automático, entendeu?

**Renan Santos:** não é?

**Marcelo Rodrigues (Marcelinho):** Porque senão ele vai pra Zorro CRM e vai terizar.

  
  

### **00:21:58**

  

**Renan Santos:** Entendi. É isso que eu ia falar. A gente ia ter que tirar da carteira. Você tá dizendo que eu teria que ter um esquema para criar a tarefa já com a IA antes.

**Marcelo Rodrigues (Marcelinho):** Isso. E aí depois ela fazer escalation. Isso aí. Mas beleza.

**Aurelio Saraiva:** É o o que é o que é o que o que não é o que não é ruim,

**Marcelo Rodrigues (Marcelinho):** Detalhe técnico.

**Aurelio Saraiva:** tá? Porque assim, se for analisar o que que a gente quer de futuro, ué, cara, toda tarefa que eu derivi para uma gorizolin, eu deveria delegar para uma Iá primeiro para depois segir pro humano.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Aurelio Saraiva:** Então, na prática, né, eh, toda a tarefa deveria já ser delegada já pro pro agente resolver,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Aurelio Saraiva:** tá?

**Renan Santos:** Então seria mais,

**Aurelio Saraiva:** Como a gente aí depois a gente só tem que organizar internamente como é que a gente faz isso, né? Eh, só para tarefa de de residência, né? sem afetar as outras, pelo menos tudo uma transição.

  
  

### **00:22:43**

  

**Renan Santos:** mas acho que a a gente já cria a tarefa por padrão com o nome do sistema, Marcelinho. A gente só escondeu no backoffice, mas por default ela já é criada, ela já é assinada para alguém, se eu não me engano.

**Marcelo Rodrigues (Marcelinho):** Mas como é que ela caracteriza? Como é que ela manda pro RM?

**Renan Santos:** A gente faz o a gente troca o ACN, né? Vocês fazem uma novo, n?

**Marcelo Rodrigues (Marcelinho):** Não, mas aí alguém tem que fazer falar assim: "Olha, tá disponível para pegar para avisar lazorro".

**Renan Santos:** Ah, sim. A gente deve fazer um esquema lá de que quando tá para sistema na Zorro fica sem ninguém e aí depois quando alguém

**Marcelo Rodrigues (Marcelinho):** Isso aí. Uhum.

**Renan Santos:** puxa troca, sabe?

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Mas acho que por padrão,

**Marcelo Rodrigues (Marcelinho):** deve ser.

**Renan Santos:** por padrão ela já é criada com a específico.

**Marcelo Rodrigues (Marcelinho):** É, mas deve ser mesmo.

**Renan Santos:** A gente só mudaria lá daí na na Zorro depois, tá? Para, é que eu para mim a Zorro muda um pouco aqui.

  
  

### **00:23:25**

  

**Renan Santos:** Depois eu eu posso até colocar aqui um um exemplo, tá? Mas para mim Azorro deixa de ouvir o evento de created de análises e a gente tem que criar um evento de análises updated, tá? E ela só vai para lá se esse update daqui aí eu não sei como fazer, tá? Se esse update indicar para ela que agora pode ir para lá, sabe? Tipo, ela tem que ter algum sinal de que eh agora eu mandei para lá.

**Aurelio Saraiva:** É, o CRM Breeder pode fazer essa bestação também, tá? Não necessariamente a LAP precisa ter todos os detalhes, tá?

**Renan Santos:** Eh.

**Aurelio Saraiva:** M.

**Renan Santos:** Isso não nem digo que é lá.

**Aurelio Saraiva:** Угуm.

**Renan Santos:** Eu só tô pensando que informação nesse evento de updated que eu vou usar para decidir se pode carterizar

**Marcelo Rodrigues (Marcelinho):** final, né?

**Renan Santos:** ou não, sabe? Esse é o ponto. Porque eu que que eu tenho de informação? Tenho a saic e se eu colocar para sistema,

**Marcelo Rodrigues (Marcelinho):** Analises da siled.

**Renan Santos:** é o assilent lá, né?

  
  

### **00:24:15**

  

**Renan Santos:** Que é o quem eu marquei.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Se eu não tem como eu tirar, não dá para deixar vazio, né?

**Marcelo Rodrigues (Marcelinho):** então, mas podia ser uma análise assigned aí ele não fica porque cada update, cada mexida que você der, ele vai ficar mandando lá para Azurro. Será que a gente quer isso? Bom, não sei. O update ele é mais genérico,

**Renan Santos:** É que não existe o existe Ana sign hoje o desassinar não

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** Não, não He.

**Renan Santos:** tem,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** assign.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** A troca,

**Renan Santos:** então a sign não funciona porque eu eu preciso que a Zorro tem que saber que aquela tarefa tá disponível

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** para qualquer pessoa pegar. Esse é o ponto que seria o one assignante. É uma tarefa que não tem ninguém assinado para ela.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** E aí esse conceito não tem hoje no análise, sabe?

**Marcelo Rodrigues (Marcelinho):** entendi.

  
  

### **00:24:49**

  

**Renan Santos:** Aí precisaria ter algo nessa linha.

**Aurelio Saraiva:** Uhum. É, mas assim,

**Renan Santos:** Ehm

**Aurelio Saraiva:** mas eu manteria tudo em update, tá? Eu não criaria evento específico,

**Marcelo Rodrigues (Marcelinho):** É melhor,

**Aurelio Saraiva:** não, tá?

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** Eh, isso tende a gerar, por exemplo, depois de divergência, né? Aí é e não só isso, né? tenta gerar, olha só, agora que alterou o tipo da tarefa, então eu vou mandar um evento do tipo de tarefa também. Você começo a fragmentar, né?

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** É, se ele quiser ouvir também,

**Aurelio Saraiva:** E e o time o time que tá dando manutenção no momento,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** por exemplo, daqui a há um ano, não tem nem mais eh noção de do motivo da da decisão de dessa separação. Então é melhor manter só o updated,

**Marcelo Rodrigues (Marcelinho):** Eu

**Aurelio Saraiva:** né? E aí o CRM breeder ele faz um filtro do que que ele deveria mandar ou não, tá?

**Renan Santos:** Tá. Mais uma dúvida,

**Aurelio Saraiva:** Eh,

  
  

### **00:25:27**

  

**Renan Santos:** Aurélio. Não tenho na sign de hoje porque a gente entende que não deveria mesmo,

**Aurelio Saraiva:** simplificar não

**Renan Santos:** não deveria ter uma tarefa sem nada, assinada, sem ninguém marcar.

**Aurelio Saraiva:** é toda a tarefa nasce como na gente

**Renan Santos:** É que ela nasce com o sistema que criou, né? Se eu não me engano,

**Marcelo Rodrigues (Marcelinho):** acho que isso aí ficou era um bug que a gente tinha discutido lá um tempo atrás,

**Renan Santos:** será que é bug?

**Aurelio Saraiva:** já.

**Marcelo Rodrigues (Marcelinho):** não era?

**Aurelio Saraiva:** Eh, mas todas elas todas as tarefas sem,

**Renan Santos:** Tá.

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** assim.

**Renan Santos:** Dá para ser um nulo,

**Aurelio Saraiva:** Tá.

**Renan Santos:** por exemplo. Poderia ser um nulo.

**Aurelio Saraiva:** É, poderia ser o nulo, tá? Mas eu acho aqui, ô Marcelinho, eu acho que a gente pode fazer o seguinte, tá? Eh, assim, tem que criar algum mecanismo dentro da do da análise ali, tá? Que diga o seguinte: "Olha, eh, essa é uma tarefa que tá sendo feita para um humano ou um ou uma IA, tá? E aí é o que acontece por definindo essa esse esse essa informação lá dentro,

  
  

### **00:26:13**

  

**Aurelio Saraiva:** ó, toda tarefa que nasce agora, a partir de agora, nasce com padrão humano, tá? exceto a tarefa de residência que nasce com padrão Ia primeiro para depois escalar isso para

**Marcelo Rodrigues (Marcelinho):** Acho que pode ser naquele enum, né, que a gente já tem isso, tipo do type, né?

**Aurelio Saraiva:** ser

**Marcelo Rodrigues (Marcelinho):** Tem tem um enum lá do do type lá que eu acho que daria para configurar lá dentro também, né?

**Renan Santos:** da análise.

**Marcelo Rodrigues (Marcelinho):** Do step.

**Renan Santos:** Dá step.

**Aurelio Saraiva:** esse step máquina de estado.

**Marcelo Rodrigues (Marcelinho):** A step. A Step tem assim, por exemplo, ah, análiseo o nome dela tá lá, mas não é o nome que determina, é um enum que tem lá que fala que esse nome aqui é do tipo backoffice,

**Renan Santos:** Mas a gente criaria um novo paraá.

**Marcelo Rodrigues (Marcelinho):** ela pode No.

**Renan Santos:** Yeah.

**Marcelo Rodrigues (Marcelinho):** É só um parâmetro a mais ali falando se vai rodar por IA ou não. É o mesmo, é o Enum que é usado para justamente abrir a entidade de análises.

  
  

### **00:27:06**

  

**Marcelo Rodrigues (Marcelinho):** A entidade de análise só abre se esse enum aí falar que ele é do tipo análises, tipo backoffice,aliás, desculpa.

**Aurelio Saraiva:** Só eh eh så där Dá para entregar a palavra pro Malvaraí. Eh, não, eu acho que a gente chegou aqui, eu acho que talvez o Malvarque falar isso aí, mas vamos tentar fechar os assuntos aí para destravar o time de Backoffice,

**Marcelo Rodrigues (Marcelinho):** Ele é mais macro.

**Aurelio Saraiva:** depois a gente resolve isso internamente. Mas a eu vou precisar sair em 2 minutos, tá? Malvarassim, mas eh eu acho que a gente tá alinhado ali, tá? Com ponto, cara, segue com a aplicação, tá? Eh, daquele ponto ali, segue com os quatro status ali, tá? sucesso rejeitado Grez Zone e o pendenciado, tá? Eh, e a gente vai só ter que ver depois o nome, combina depois aí entre vocês a nomenclatura que faça sentido, tá? E aí, eh, segue direto com a integração, tá? Para nos eh travar vocês. Em paralelo, eu vou seguir com o time de de 10 ali, tá?

  
  

### **00:28:02**

  

**Renan Santos:** Ótimo.

**Aurelio Saraiva:** Para que na próxima tarefa, que seja, não sei se é documento de CNH, coisas assim, né? a gente já sai já com esse padrão aí para não para não bloquear vocês, tá bom? Eu vou precisar sair,

**Mateus Malvar:** Perfeito.

**Aurelio Saraiva:** tá gente?

**Mateus Malvar:** Boa. Valeu, Aurélio.

**Aurelio Saraiva:** Falou, gente. Tchau.

**Rodolfo Ferreira De Lima:** Valeu,

**Mateus Malvar:** Só aproveitar para amarrar as coisas que o Aurélio já acabou de falar, né? Basicamente, eh, V0. Eh, então a gente só vai ficar em shadow e aí a gente precisaria a igual você mesmo já mencionou e já colocou aí, né, Marcel? Você vai atualizar a documentação para passar pra gente ali. Inclusive um ponto de atenção nosso é porque tá rolando uma migração de autoecity lowans para eh, qual que é o nome? Low product.

**Marcelo Rodrigues (Marcelinho):** Продак

**Mateus Malvar:** Lowan Products. Então aí a gente tem que alinhar ali com o Renato Filipell para ver o timing, onde que a gente vai colocar essa chamada direto que vai ser o shadow mode.

  
  

### **00:29:03**

  

**Mateus Malvar:** Basicamente o segundo momento que a gente vai fazer basicamente é o aprovar, rejeitar, transbordar eciar, que aí é o que a gente tá vendo agora, certo? E aí para mim ainda não ficou muito claro eh o que que a gente vai fazer aqui do ponto de vista nosso, de que que a gente consegue ajudar e também o que que a gente vai solicitar ali até para Tati de priorização, sabe?

**Renan Santos:** Boa. É, então eu eu tava muito na tecla de que fazer tudo isso aqui como ner é bastante coisa para vocês fazerem de contexto, tá? Talvez não seja o ideal vocês puxarem tudo isso aqui como ners, mas é viável, tá? Só precisa desenhar certinho o esquema pro inicial que você comentou, que é só chamar eh chamar a p de vocês lá. Acho que manté o que a gente tinha falado mesmo no residência Faleixa automática ali, vocês adicionam o IA e deixa rodando em Shadow M. Então, para começar acho que vocês conseguem seguir com essa alteração de status aqui, cara, tem bastante coisa para mudar, tá?

  
  

### **00:30:08**

  

**Renan Santos:** A gente tem que mudar a lap, tem que criar um evento novo, tem que mudar lá na carterização para ouvir esse evento novo. Eh, não é só inericle.

**Marcelo Rodrigues (Marcelinho):** A a chamada ali que vocês vão fazer validation automática e depois vai ser essa daí. É a mesma chamada. A gente só moveria de lugar.

**Renan Santos:** Acho que não, porque aqui ainda é Ia, né? Não, não entra naquele padrão do 10 lá que o pessoal tava falando, né? Ou vocês já vão fazer pelo 10.

**Marcelo Rodrigues (Marcelinho):** Ah, não. Ah, não. Eu falo 10 assim o 10 mesmo, né? A gente vai ter que a gente tá fatiando mais ainda, né? Tem a essa inicial ali que é só shadow mode. Tem essa aqui sem o 10. Depois tem o 10.

**Mateus Malvar:** Eh, aí Até para porque o David Alves Pereirajá entrou depois. O que que o que o Aurelio Saraivatrouxe, o David Alves Pereira?que as novas elas vão todas passar por pelo dessa.

  
  

### **00:30:55**

  

**Mateus Malvar:** Então assim, essa agora a gente vai passar direto ali com a gente, mas as demais elas vão passar pelo DS e lá o time precisa fazer uma integração de retorno porque eh a arquitetura só espera síncrono e a gente tá fazendo assíncrono. E aí por isso que a gente não vai iniciar utilizando esse fluxo. Quando eles liberar liberarem a gente vai migrar. Então eu entendo que essa vai nascer direta e mas as demais elas vão nascer direto pelo 10 mesmo, porque já vai ter esse fluxo que ele falou que já vai priorizar agora para não travar a gente. No caso,

**Marcelo Rodrigues (Marcelinho):** Mas aquela chamada que a gente vai pendurar no automático para pro shadon nessa segunda entrega ainda sem o 10 é a mesma, né? A gente só tá mudando de lugar, certo?

**Mateus Malvar:** isso só tá mudando de lugar.

**Marcelo Rodrigues (Marcelinho):** Boa. Então, a gente vai tirar.

**Mateus Malvar:** O o a única coisa que eu acho estranho assim é porque, pô, a Bi sabe que é que é um um agente e o 10 era justamente para colocar uma camada para não saber, mas tudo bem assim, não sei se ficou claro, você vai saber que é uma política,

  
  

### **00:32:06**

  

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Malvar:** uma política agêntica e ok,

**Marcelo Rodrigues (Marcelinho):** sim.

**Mateus Malvar:** eh, au vai saber disso. Basicamente é isso.

**Marcelo Rodrigues (Marcelinho):** É, é que eu acho que o a ideia lá era travar o resultado. Eu não entendi muito bem mesmo no naquela execução,

**Mateus Malvar:** É, é, é só para,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Malvar:** tipo, independente se vai ser, sei lá, alguém externo ou se vai ser agente mesmo. Eh, a Bio não precisa saberidade.

**Marcelo Rodrigues (Marcelinho):** É que eu acho que a ideia era centralizar lá no 10 para ter toda a decisão documentada no mesmo lugar. Eu acho que esse é o objetivo,

**Mateus Malvar:** É, também tem isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Malvar:** É um bom ponto.

**Marcelo Rodrigues (Marcelinho):** Mas porque porque fica redundante realmente, porque a gente tem entidade de análise dentro da Lication,

**Mateus Malvar:** Uhum.

**Marcelo Rodrigues (Marcelinho):** então já estaria fazendo seu papel, mas lá eu entendo, ela é uma parte mais de política, né? fica meio centralizado.

**Mateus Malvar:** Não, mas eu acho que também não é só algo de conceito ali pra gente rever.

  
  

### **00:32:57**

  

**Mateus Malvar:** V, ele não trava.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Malvar:** Então, acho que o Renan tá aí, ó, desenhando tudo aí.

**Marcelo Rodrigues (Marcelinho):** É que a gente acho que vale a gente até colocar assim, tipo, porque senão a gente vai se perder, né? Versão um, versão dois, versão três,

**Mateus Malvar:** É, é,

**Marcelo Rodrigues (Marcelinho):** versão um,

**Mateus Malvar:** pode botar a versão zero,

**Marcelo Rodrigues (Marcelinho):** Shadow,

**Mateus Malvar:** né?

**Marcelo Rodrigues (Marcelinho):** zero,

**Mateus Malvar:** Porque a versão um teoricamente é no 10.

**Marcelo Rodrigues (Marcelinho):** na verdade. Ah, entendi. Então é 0.1. Угуm.

**Mateus Malvar:** É, esse mesmo, ele vai nascer fora do 10. E aí quando a gente vai migrar, só depois que que a gente provavelmente fizer o primeiro fluxo no 10, sabe? É tipo assim, fizemos um outro e depois validamos. A gente vai ainda vai ver ali, mas eh vai nascer assim de shadow, se der tempo, a gente já migra, porque aí a gente já vai ter os dados para avaliar, evoluir. A gente já migra e já fica na correta.

  
  

### **00:33:50**

  

**Marcelo Rodrigues (Marcelinho):** É que acho que é 0.1 e cois.

**Mateus Malvar:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Então zero é o shadow ou a gente bota outro nome? Sei o shadow, certo? A gente tem o shadow ali que é só pendurar ali no automatic. Depois a gente vai migrar para dentro do beof pending. Eh, por que que não pode nascer já dentro dele ler do análiseo e pending? Que ele já estaria no lugar certo, né?

**Mateus Malvar:** Tá no mudo, Renan.

**Renan Santos:** Dá para nascer assim mesmo porque não tem não. Ele poderia ficar aqui.

**Mateus Malvar:** Aí o o V0 com retorno é meio que vamos sair do shadow, né, para de endereço, por exemplo. Aí a gente retorna, coloca uma camadinha ali para não transbordar nenhuma regra, né? faz um depara mais ou menos igual vai sendo do 10, tipo gray zone, rejector e tudo mais e segue o fluxo. Eu eu acho uma boa, só que o meu único ponto é e e esse tanto de coisa aí para fazer Ne.

  
  

### **00:35:05**

  

**Renan Santos:** Não é muito, cara. Na verdade,

**Marcelo Rodrigues (Marcelinho):** É, não tanto não.

**Renan Santos:** eu tô eu tô arrumando aqui até para ficar mais claro, mas eh o que vai mudar o que vai mudar são as coisas

**Marcelo Rodrigues (Marcelinho):** É porque eu

**Renan Santos:** que estão fora dessa decisão da T lows, que a questão do evento, tem umas coisinhas em paralelo que a gente tem que alinhar, tá? Mas o que tem que ficar aqui no outra coisa não. O eu tô eu tô até separando aqui porque na V0 eu entendi então que vai ser sempre Gone, né? V0 e V1.

**Marcelo Rodrigues (Marcelinho):** até essa questão do penciamento, ela já funciona para atividade tipo então isso já não precisa alterar.

**Mateus Malvar:** É, não é nem que vai ser GR,

**Renan Santos:** Você nem vai chamar nada,

**Mateus Malvar:** o o que a gente tá chamando,

**Renan Santos:** né?

**Mateus Malvar:** é porque não vai retornar, na verdade.

**Renan Santos:** Não tem chamada nenhuma.

**Mateus Malvar:** É chama e não retorna. Vem que faz isso. Se não chegou também esquece,

  
  

### **00:35:58**

  

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Malvar:** né?

**Renan Santos:** Isso não tem reação, na verdade,

**Mateus Malvar:** É,

**Renan Santos:** você só chama e não importa o que que o que que precisa ver.

**Mateus Malvar:** exato.

**Renan Santos:** Boa aqui. Então você comentou tipo a ser muita coisa. Eh, a gente sempre cria esse lap análises aqui, né? O que que seria mov? A gente vai escutar esse evento de análisis created.

**Mateus Malvar:** M.

**Renan Santos:** Eh, a gente vai ter que ter um problema lá que a CR falando dele tá nulo, né? Senign já deveria nascer.

**Marcelo Rodrigues (Marcelinho):** Então, mas eu entendi que é no V0, né? Esse o escuta o evento.

**Renan Santos:** E o sen ainda não ainda não.

**Marcelo Rodrigues (Marcelinho):** Então, então, mas o scuta o evento de análisis created, ele já tá com a gente já antecipou o listner, certo? pensando aqui no que a gente vai construindo, né?

**Renan Santos:** Ah, tá tá tá tá tá tá.

**Marcelo Rodrigues (Marcelinho):** A gente já construiu aqui,

**Renan Santos:** Então você tá falando aqui

**Marcelo Rodrigues (Marcelinho):** vai ter que criar aquele lenner do e eu não lembro se o evento tá sendo emitido, ele tá, né?

  
  

### **00:36:43**

  

**Marcelo Rodrigues (Marcelinho):** Acho que ele já emite, né?

**Renan Santos:** análise created.

**Marcelo Rodrigues (Marcelinho):** Analise que então é colocar o list em autoct.

**Renan Santos:** Sim.

**Marcelo Rodrigues (Marcelinho):** Então a tarefa ali nessa V0 é isso, colocar dentro do auto lans esse sinalzinho ali de análisis created. Então isso já antecipa o desenvolvimento. Só que aí ele faz fire forget, só escuta isso daí, dispara e vai embora. Aí na segunda etapa a gente vai começar a fazer a cirurgia ali de tirar do de dentro do de não nascer automaticamente e começar trazer para dentro do autoecil para tomar essa decisão de escalagem.

**Renan Santos:** Beleza? Então, aciona 10a não faz diferença aqui porque já tá lá em cima.

**Mateus Malvar:** Certo. Aí, Marcelinho, só uma dúvida, beleza? V zero, estamos em shadow. E quando a gente começar a tomar a decisão, ou seja, retornar, eh, como que vai ficar o fluxo assim internamente do dentro de

**Marcelo Rodrigues (Marcelinho):** Então o ah dentro de auto, né?

**Mateus Malvar:** Isso?

**Marcelo Rodrigues (Marcelinho):** a gente vai precisar colocar alguma feature flag,

  
  

### **00:37:56**

  

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** provavelmente, né, por causa dos leads em voo, né, mas enfim, aí acho que mais detalhe ali de se eu parei pensar melhor nisso, Vai.

**Renan Santos:** Mas aqui eu entendo que é que a dúvida é sobre isso aqui mesmo ou sobre implementação já.

**Mateus Malvar:** É porque assim o shadow ele vai solicitar e vai esquecer a partir do momento que ele estamos alinhado. Acho que beleza. V Shadow tá tá OK.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Malvar:** Conseguimos colocar, implantar. Eh, e aí meio que vai ficar até mais fácil assim pra gente, porque a gente só entra,

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Malvar:** solicita, esquece, segue o mesmo fluxo atual, integração direta. Acho que isso tá uma alinhado. Aí o segundo passo é que a gente vai querer retornar para dar o nosso veredito, digamos assim. Aí minha dúvida é nesse retorno, porque eu já tô pensando na segunda fase, assim, tá? da segunda fase com integração direta, sem passar por 10.

**Marcelo Rodrigues (Marcelinho):** acho que a gente vai ter que colocar uma feature flag ali.

  
  

### **00:38:57**

  

**Marcelo Rodrigues (Marcelinho):** Yeah. primeiro, né, para para fazer essa derivação ali de alguma forma no análisis created a gente mandar esse sinal. Olha, é um análisis created eh na verdade não mexer no evento, mas talvez no assign, porque a gente vai ter que mudar o assign, né? Esse análisis created a gente vai ter que ou nascer sem assign como é hoje. Enfim, vamos arredondar aqui, né? Vamos falar que é sem hoje ou é nulo. A gente vai ter que mudar isso para associar para IA. a gente vai colocar algum código lá que a gente vai associar paraa. Então a primeira derivação é se eu já tô com esse fluxo ativo de escalation, a primeira tarefa que eu vou ter que fazer é justamente trocar o assign. Ao invés de deixar sem assign, eu já nasço com o assign. Então a própria na própria L application vai ter que mexer ali. Então acho que é na própria criação da da do step ali, quando ele escuta o step de backofice que ele cria a entidade de análise dentro da Lication, a gente já precisa ter algum sinalzinho ali que isso daí já tá indo pelo fluxo novo, né?

  
  

### **00:39:59**

  

**Marcelo Rodrigues (Marcelinho):** A partir da hora que ele já tá entrando no fluxo novo, ele vai já dar o assign diferente. Aí o ponto que a gente precisa entender, esse assign diferente, será que ele já flui no analysis created? Se o assin já fluir, a gente já tem um indicativo. Opa, tá sem aí, é o fluxo antigo, então não faço nada. Fet ainda não tá com aini novo de IA. Opa, agora eu vou lá fazer tratamento porque ele vai est esperando o escalation. Então isso vira a nossa feature flag automática do lead. que aí a gente colocaria autoeance. Eh, escutando isso daí, avalia quem para quem tá o assign. Se tiver para IA, ele vai lá e faz esse fluxo de chamar IA, né? Então ele dispara e ele morre. Aí ela vai fazer o processamento, ela vai lançar um evento, Auto Actons, escuta esse evento de retorno, volta lá na L application. Opa, teve o resultado, teve. Vai lá e eh ah, é Greyzone ainda, né?

  
  

### **00:40:57**

  

**Marcelo Rodrigues (Marcelinho):** foi inconclusivo, ele tem que ir lá fazer escalation forçado. Ele vai ter que trocar o assign lá de algum modo que isso acaba disparando de novo o fluxo como é hoje, tipo a sign vazio, sei lá.

**Renan Santos:** Tá, eu tô pensando aqui, Marcelinho, a gente vai ter que nascer sem ser nulo por default mesmo para fazer isso aí, porque hoje o hoje a carterização olha tudo, né? Sempre no created. E ela tem que continuar olhando no created, porque se eu se eu se eu nascer com ela, vamos dizer assim, qual que seria a regra correta paraa caracterização aqui, tá? A sa nulo. Se a sa é nulo, qualquer um pode puxar.

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Renan Santos:** Então essa é a regra de levar para Zorro.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Se eu não quero levar para Azorro,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** eu tenho que ter um defult que não seja nu.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Então, a Sinh tem Você

**Marcelo Rodrigues (Marcelinho):** É aquele depara que eu te falei do step, aquele, sabe aquele step created que a lap escuta?

  
  

### **00:41:48**

  

**Marcelo Rodrigues (Marcelinho):** A LAP escuta step created é do tipo backoffice? É. Então vou lá e crio a entidade de análises. É nesse momento que ele vai ter que olhar. Pera aí. M. Mas esse aqui, esse step específico, eu já deveria nascer com escalation de A, deveria. Ele vai lá e já preenche o ID da IA.

**Renan Santos:** tá fazendo, você tá falando disso mais por deploy, né? começar o deploy para ter tipo um ter não ter problema com antigo ali, né?

**Marcelo Rodrigues (Marcelinho):** Não, não, para rodar mesmo, para ativar, porque quem cria essa, quem cria a entidade de análises é Long Application.

**Renan Santos:** Certo.

**Marcelo Rodrigues (Marcelinho):** no application cria conforme o próprio step que ela recebe. Ela recebeu o step, tem o if maroto lá. É backofice, é, se é do tipo backofice, cria. A gente vai ter que já colocar um if aí dentro. Pera aí. É um backoffice.Então aqui a gente já vai ter que fazer aquela parada que a gente falou do enum, né?

  
  

### **00:42:41**

  

**Marcelo Rodrigues (Marcelinho):** Talvez colocar o indicador lá no Enum que ah, beleza, é uma tarefa de backofice, mas ela tem escalation sim ou não? Então se ela tarefa de beof ela tem escalation, opa, eu vou lá e coloco, não deixo em branco, eu coloco um assin já. Então isso a própria L application faria. E aí o que acontece? O assai passa a ser nossa fature flag. Se chegar um evento de análisis created sem aini, quer dizer que não tem escalation. Se chegar um análisis created com a sainida. Opa, quer dizer que tem a escalation, entendeu? E vai chegar no momento que depois realmente vai ter só as sempre passando 100% dos leads, sempre com escalation, né? É só nesse momento de transição ali.

**Renan Santos:** Tá, mas aí então que pelo que entendendo a Lap vai fazer isso sempre ou você tá falando para fazer via flag?

**Marcelo Rodrigues (Marcelinho):** Vai fazer isso. Então, na verdade assim, teoricamente vai fazer isso sempre, mas a gente pode fazer uma flag de rollout para com big bang se vocês quiserem.

  
  

### **00:43:43**

  

**Marcelo Rodrigues (Marcelinho):** A, não tem problema.

**Renan Santos:** É porque eu para não afetar a carteira quando fizer essa mudança, eu vou ter que sempre alguém alterando, né? Não, ela mesmo altera, né? que você tá falando. Eh, o meu problema é que se você criar, se ela fizer isso aqui, ó, ela vai nascer com a SA em sistema e eu tô dizendo que a Zorro não vai carterizar porque é sistema não é nulo. Eu vou ter sempre, eu já tenho que chamar sempre aí a para tá fazendo,

**Marcelo Rodrigues (Marcelinho):** Isso. Auto L. Primeiro tem que estar preparado a luar com o

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** escalation para depois ativar isso.

**Mateus Malvar:** Pode falar aí, gente.

**David Alves Pereira:** É assim como sugestão, talvez valse vocês chamarem a IA antes mesmo de criar o step na na auto equity, sabe? Tipo, ou 10 ou não sei quem vai ser primeiro agente, né? Vai ser chamado. Então consumiu e deu groner lá no no trust, né? E aí vocês reagem para que seja criado o step de eh de backofice, né?

  
  

### **00:44:49**

  

**David Alves Pereira:** para com a assinatura de A. Eu acho que nesse momento já deveria chamar a IA e criar o step, né? E aí vocês, a partir do momento que ele tá com assign aí CRM Brid lá, né, que é o o da Zorro não vai eh carterizar para ninguém. E enquanto isso a nossa tá rodando. A partir do momento que vocês têm uma devolução dentro do autoe equity, aí vocês decidem se vão carterizar ou não, né, de acordo com o resultado da da decisão, né, porque senão vocês vão ter que criar o step e escutar o step e a partir daí chamar IA, né,

**Marcelo Rodrigues (Marcelinho):** Não,

**David Alves Pereira:** depois do step assinado.

**Marcelo Rodrigues (Marcelinho):** mas é assim que precisa assim, quem quem manda na no fluxo é o é o orquestrador lá com step da lap.

**David Alves Pereira:** Aham.

**Marcelo Rodrigues (Marcelinho):** É arquitetural, né? A gente não pode fazer os sistemas reagindo sem ter um comando macro do fluxo macro. Então, por exemplo, nasceu, eu não posso chamar IA se eu não tenho uma análise para fazer de backofice ainda.

  
  

### **00:45:52**

  

**Marcelo Rodrigues (Marcelinho):** Então, primeiro eu tenho que emitir o evento lá. Outor fala:

**David Alves Pereira:** Uhum,

**Marcelo Rodrigues (Marcelinho):** "Não, agora é o momento de fazer uma análise de backoffice. Olha, faz aí, pende." Aí a gente reage lá dentro.

**David Alves Pereira:** entendi. Então, de qualquer jeito, vocês vão ter que consumir um evento depois de criar o step só,

**Marcelo Rodrigues (Marcelinho):** É exato.

**David Alves Pereira:** né? Угу.

**Marcelo Rodrigues (Marcelinho):** A ideia do step é falar qual é a próxima atividade, porque, por exemplo, você pode chegar no orquestrador e falar: "Não, não quero que faça essa análise agora. Segura, espera 10 minutos, por exemplo, por causa da minha regra de negócio aqui, que eu quero que espere 10 minutos antes de derivar.

**David Alves Pereira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aí fica automático no orquestrador. Aí a gente não consegue, teria que alterar o sistema.

**David Alves Pereira:** Entendi.

**Marcelo Rodrigues (Marcelinho):** A gente perde a flexibilidade do orquestrador assim, né, do Mas é um bom ponto assim, o orquestrador é uma visão macro, né? Esse é o grande ponto que é difícil, às vezes causa confusão, a gente tem que voltar a pensar de novo, porque ele é um fluxo macro, ele não é micro.

  
  

### **00:46:38**

  

**Marcelo Rodrigues (Marcelinho):** Então pode ver que tem um escalation.

**David Alves Pereira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Dentro dessa atividade de análise de backof, você tem várias microatividades. Então você tem microorquestração dentro desse step.

**David Alves Pereira:** Entendi.

**Mateus Malvar:** Boa. Eh, e aí só eu só queria tentar vol primeiro que a gente já passou de novo, daí na próxima eu marco uma hora. Eh, só trazer o ponto com relação a prazo. Acho que semana que vem a gente já quer pelo menos começar ali no shadow. H, e aí só trazendo isso de visibilidade e muito provável, sem demorar muito tempo, a gente já quer evoluir para trazer o aprovado, rejeitado, penunciado, a gente ainda não vai ser o rejeitado com motivo, não sei. Ou então a gente retorna um pendente e na camada ali a gente só passa pra frente, que é um rejeitado com então motivo de pendente, acho que a gente pode ver um pouco mais paraa frente. E aí o Renan falou que tem algumas camadas que não querem que a gente puxe.

**Renan Santos:** Não que não querem, eh, vocês podem puxar, só que daí foge do escopo do auto lance, tá?

  
  

### **00:47:58**

  

**Renan Santos:** Eu vou deixar tudo agrupadinho aqui para ficar mais claro. Então, só fazendo a sequência, tudo que a gente vai fazer aqui é com base no nesse evento aqui de profanisco e vou até apagar isso aqui para não ficar confundido, faz simples demais. Eh, nas primeiras versões ali vai ser shadow mode. Então vocês vão act aqui de até mudar aqui

**Mateus Malvar:** Ja.

**Renan Santos:** no autor low a gente vai ter uma vez que vai escutar o evento de análisis created que é da LAPAR aqui e vai acionar ainda sem o 10. Aí a gente tá considerando como V1 mudar pro 10, mas ainda ser o shadow mode aqui, né? Então deixa agrupado para V2. que a mudança muda um pouquinho, eh, fica um pouquinho maior. A gente tem que fazer o esquema lá. Então, do que vocês falaram ali, o AutoC vai continuar escutando evento de análisis created. Eh, ele só vai só vai seguir o fluxo aqui se o assign for tem esse sistema aqui, entre aspas, tá? Porque eu não sei como é que ele vai fazer, mas se ele não for nulo, né?

  
  

### **00:48:59**

  

**Renan Santos:** Se for nulo, a Oia não deveria atender. Oa, a a auto decide quando a IA atende ou não. Na prática, ele vai vir sempre marcado do jeito certo para ir atender, tá? Mas você só tem que entender o que que é esse sistema que inverter aqui. Vai escutar o evento de retorno com do que chamou aá. Deixa até colocar aqui para ficar mais claro. Escuta o evento de retorno. Esse evento de retorno vai ter status, ele tem que ter algum motivo que aá definiu e os dados, tá? Eh, o status é isso aqui, esse aprovado, rejeitado. Eu tô fazendo depara de a para step, né? Tendência, transbordo e o erro. Tô na dúvida ainda. Depois a gente chega nele ali. Estatus vai ser aquilo ali. O motivo é o que a gente vai colocar aqui. Esse motivo, em teoria, ele teria que ser com base já no no na nossa lista de motivos lá, tá? Depois eu posso colocar ali, mas ele tem que trazer esse motivo.

  
  

### **00:50:04**

  

**Renan Santos:** E os dados é para essa etapa de atualizar se for necessário. Nesse caso que eu me lembre aqui é o residência, tá? Mas formalização eu sei que tem dados para atualizar e renda não tenho certeza, mas acho que tem um campo lá que o pessoal adiciona que é renda confirmada. Então também tem dados, tá? Então basicamente os três acho que só vistoria que não tem nada para imputar ali de informação, mas o esses outros aqui todos t, tá? Então seria uma uma lance fazendo atualização do dados, depois concluindo a análise. Esse concluir a análise é trocar o status. Até então se aprovado, você vai marcar ela com appro. O rejeitado dela é reject sempre com motivo de rejeição obrigatório. Se for pendência também é um rejected. O que muda aqui é um motivo de pendência. Aí a quem quem decide aqui se vai ser um refluxo ou não, tá? é orquestrador, ele vai decidir com base nesse motivo aqui. Ele já faz isso hoje. Então, tem motivos que ele olha lá que ele tem que voltar pro cliente, tem motivos que ele olha que ele tem que descartar lá porque, enfim, ele decide o que fazer.

  
  

### **00:51:01**

  

**Renan Santos:** Por isso que os dois são rejeição. E o transbordo daí não é um status de grayone mais, tá? Porque na análise não tem status de gray zone, seria basicamente marcar o aimi como nun. É isso que muda e o aí só erro que eu tô na dúvida se a gente erro vai ser marcar o saí como noo fica parado,

**Marcelo Rodrigues (Marcelinho):** Não, erro é erro e fica parado ele.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Hoje, pelo menos, a definição que a gente tem é eh a gente tem retentativas, né? Então, quando ele chega, esgotei todas as retentativas, ele entra no estado de erro. Aí automaticamente vai apitar pra gente lá e o sniper vai atuar.

**Renan Santos:** Mas só lembrando,

**Marcelo Rodrigues (Marcelinho):** Put,

**Renan Santos:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** tem que reprocessar

**Renan Santos:** aqui é uma tarefa, não é uma step. Essa regra que você tá comentando é das steps, né?

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** É uma regra de step.

**Marcelo Rodrigues (Marcelinho):** Mas a step entraria em erro. Entraria.

**Renan Santos:** Ah,

  
  

### **00:51:46**

  

**Marcelo Rodrigues (Marcelinho):** Você atualiza a step.

**Renan Santos:** se eu se eu marcar se eu marcar erro aqui,

**Marcelo Rodrigues (Marcelinho):** Isso não é concluída.

**Renan Santos:** a tarefa é concluída com erro.

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto.

**Renan Santos:** Seria isso que Mas então

**Marcelo Rodrigues (Marcelinho):** O erro não conclui tarefa. O erro, o orquestrador ignora o step erro.

**Renan Santos:** não, mas então não funciona, porque se eu marcar step como erro, em teoria a minha análise morre porque a step já foi concluída, entendeu?

**Marcelo Rodrigues (Marcelinho):** Então, mas na em na L application,

**Renan Santos:** É porque, deixa eu pensar aqui, tô pensando, eu vou marcar step como um status novo, quer dizer que eu concluí aquela step. Eh,

**Marcelo Rodrigues (Marcelinho):** então só para você ver se na L application quando você manda erro lá dentro se ela fecha, né? Se ela conclui mesmo.

**Renan Santos:** é que quem vai,

**Marcelo Rodrigues (Marcelinho):** Eu acho que não deveria.

**Renan Santos:** quem decide a conclusão é orquestrador daí, né? Orquestrador considera que o erro é uma conclusão? Acho que não.

  
  

### **00:52:32**

  

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** não considera, esse é o ponto. Hoje como é que funciona? É que eh hoje não tem erro mesmo. Eu acho que, enfim, a gente pode evoluir lá, mas hoje quando acontece uma, vamos pegar uma automatic, né? Automatic, automatic, ela tentou, tentou, tentou, cansou, caiu na DLQ. C deliqu, ele já recebe status erro, só que ele não avança no fluxo.

**Renan Santos:** certo?

**Marcelo Rodrigues (Marcelinho):** O orquestrador fica lá, ele ignora o status erro, ele continua esperando, fala: "Meu,

**Renan Santos:** Mas como que a gente como que a gente trata,

**Marcelo Rodrigues (Marcelinho):** se resolve,

**Renan Santos:** tipo, ah, deu erro, agora eu quero resolver. Como é que eu trato isso? Eh, rodo de novo.

**Marcelo Rodrigues (Marcelinho):** você manda pending de novo, ele volta o fluxo,

**Renan Santos:** Então, aí não dá. Se você mandar pend, ele vai criar uma tarefa nova. Aí a tarefa tem que fechar, entendeu? Error tem que ser uma conclusão da tarefa. Nesse caso,

**Marcelo Rodrigues (Marcelinho):** então."

  
  

### **00:53:14**

  

**Renan Santos:** seria uma tarefa concluída com erro, entendeu?

**Mateus Malvar:** Eh, assim no o que a gente tá fazendo em autofine,

**Marcelo Rodrigues (Marcelinho):** H

**Mateus Malvar:** né, para trazer como exemplo pra gente conseguir definir, é que se deu erro a gente manda para transbordo, que a gente tá chamando de transbordo, porque, pô, se vai transbordar vai para um humano e que a gente não fica travado, não trava o link. E aí a gente iria tratando os motivos de erro, né?

**Renan Santos:** É, eu eu concordo porque tá no escopo de tarefa, Marcelin. Não tem porque eu concluir a step, porque no fim vai ser o que ele falou, vai dar erro, eu vou tratar o erro, ele vai cair para uma análise de novo, beleza? ele pode rodar automático, só que nesse ponto não não vejo muito como como necessário,

**Marcelo Rodrigues (Marcelinho):** Mas não, mas vai,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** mas é que vai cair naquele Tudo bem assim, a princípio não teria problema hoje, mas vai acontecer que nem acontece na esteira antiga. Ah, dá erro na análise, manda derivar que acontece a mesa não dá, não tem capacity para lidar com isso.

  
  

### **00:54:09**

  

**Mateus Malvar:** E isso é um bom. Vai lá, vai lá, David. Yeah.

**Renan Santos:** Ja.

**David Alves Pereira:** É, no nosso caso, em alto fim, a gente criou alertas para isso, tipo mesmo de direcionando pra mesa, sabe? Tipo, a gente colocou alertas em cima desse tipo de erro para atuar em cima dele.

**Renan Santos:** M.

**David Alves Pereira:** É porque, por exemplo, quando a gente tá falando do fluxo de a, pode dar erro em n coisas e, tipo, eu acho que não é aconselhável a gente travar a análise, tá? Eu acho que a gente realmente deveria derivar pra mesa, porque tem problema no lang flow lá, tem problema com o pessoal lá e às vezes demora a resolver. Então, tipo assim, é pra gente talvez não travar o leíd, né? O erro quando eu acho que pode ter tem especificações de tipos de erro também que podem ser definidas aí, mas num geral, tipo quando vocês chamarem a gente,

**Marcelo Rodrigues (Marcelinho):** Oké,

**David Alves Pereira:** a gente devolver erro ou algum tipo de coisa, eu aconselho sempre vocês a direcionarem ali para um para um eh para um analista, né?

  
  

### **00:55:00**

  

**David Alves Pereira:** E claro, eh a fazer uns alertas, não que do nosso lado não vá ter porque vai também, né? paraa gente analisar o que que tá acontecendo, mas para não deixar o LD parado mesmo.

**Renan Santos:** É, eu entendo que a a visão do Marcelinho é mais ou menos como da Lara Vi, tipo a gente dá o erro para tratar, né? A gente faz isso com análise externa, né? Tipo, Trust bateu no fornecedor, deu erro. Hoje a gente não joga para mesa, a gente deixa travada a lá no erro.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Só que eu concordo assim,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** eu não acho uma boa estratégia hoje, isso que a gente faz, tá? Porque a gente não tem muitos deve para ficar tratando esses erros hoje. Então,

**Marcelo Rodrigues (Marcelinho):** Não, não,

**Renan Santos:** a LAP é comum lá.

**Marcelo Rodrigues (Marcelinho):** mas eu não acho. Mas eu não acho. Porque que a gente gera outro problema aquele ponto do capacity hoje na esira antiga a gente já vai acontecer isso.

  
  

### **00:55:45**

  

**Marcelo Rodrigues (Marcelinho):** Inclusive a gente teve que mudar o fluxo lá, né? A gente, né? Alguém mudou o fluxo, não sei se malvaram ou se deu tempo aqui. Mas tipo, quando deriva, cara, que que acontece? Ah, ficou aquele entulha, cara. fica com várias páginas assim, ó, de coisa para analisar. El falou: "Cara, não dá, não dá,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** reprocessa para mim,

**Renan Santos:** eu entendi teu entendi no teu caso que não é

**Marcelo Rodrigues (Marcelinho):** volta para então. Quer dizer, para que que eu mandei se eu vou ter que puxar de volta, entendeu?

**Renan Santos:** erro pontual, né? É erro de fornecedor tá fora e tudo vai dar erro. A gente joga tudo para análise manual.

**Marcelo Rodrigues (Marcelinho):** Exato,

**Renan Santos:** Pô, aí eu concordo que que entendi o ponto,

**Marcelo Rodrigues (Marcelinho):** exato.

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** Mas,

**Renan Santos:** Faz sentido.

**Marcelo Rodrigues (Marcelinho):** mas eu acho que aquele error mesmo, eu falei errado nesse cenário, porque aquele ponto do por isso que eu falei que confunde, né, a gralidade.

  
  

### **00:56:22**

  

**Marcelo Rodrigues (Marcelinho):** O error realmente não faz sentido a gente colocar no step, porque esse step não não é concluído, né? Ele não chegou no fim para falar que foi erro. Então, acho que realmente a gente tem que tratar de forma interna por fora. É uma é na microorquistração que deu erro, não é no total que deu erro.

**Mateus Malvar:** Eh, depois eu acho que então pelo que o Marcelinho falou, vale a pena a gente ver o quais cenários fazem sentido a gente de fato transbordar, né, ou quando der algum tipo de ou deixar travado.

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Mateus Malvar:** Desejo nosso aqui em Altofim, alguns cenários é ficar travado até resolver. Obviamente a gente não tem esse poder, né? Mas eh para alguns cenários faz sentido igual a focar tá fora, vai ficar parado,

**Marcelo Rodrigues (Marcelinho):** Circuit circuit breaker,

**Mateus Malvar:** sabe?

**Marcelo Rodrigues (Marcelinho):** né? Pode ser meio que ao contrário,

**Mateus Malvar:** É.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Malvar:** E aí é e

**Marcelo Rodrigues (Marcelinho):** Circ meio que meio ao contrário, né? Se começar a dar muito erro, eu na verdade paro de fazer transbordo.

  
  

### **00:57:15**

  

**Marcelo Rodrigues (Marcelinho):** Угу.

**Mateus Malvar:** isso e aí que que que acontece? Eh, mas tem cenários que a gente vai precisar de sempre transbordar. exemplo, caso de Detran direto, né, que é necessário. Pessoal consegue destravar quando vai no eh acessando o Detran. Consegue e não precisa de de um parceiro. Agora tem cenários de enfocar que a gente vai precisar eh travar, consegue travar porque não vai dar para todo mundo, sabe? Aí eu acho que a gente vai precisar olhar casa a casa.

**David Alves Pereira:** Mas é porque assim, nesse caso aí que você deu de exemplo, o Malvar,a gente já devolve como transbordo, né? Eu acho que o cenário de erro aí do que Marcelin tá falando é erro ínfra mesmo assim, porque fora isso a gente já devolve, né, as informações que que eles precisam e a decisão final. Tipo, se eu não conseguir no Detran, eu devolvo como transbordo, porque eu não tenho como garantir a resposta desse cara hoje, entendeu? Então,

**Mateus Malvar:** Perfetto.

**David Alves Pereira:** aí a gente devolve como transbordo, eles já vão direcionar pro analista.

  
  

### **00:58:07**

  

**David Alves Pereira:** Mas erro, eu acho que é um caso muito assim,

**Renan Santos:** Mas você tem um exemplo de erro,

**David Alves Pereira:** né, catastrófico,

**Renan Santos:** cara.

**David Alves Pereira:** né?

**Renan Santos:** Tem um exemplo de erro hoje, tipo, que retornaria erro mesmo, porque a IA, do jeito que você falou, a IA poderia decidir se ela quer retornar um erro ou retornar um transborder. Não precisaria tratar o erro como transborder.

**Mateus Malvar:** É, hoje a gente vai resolver isso, né? A gente tem uma camada, uma camada de abstração que vai resolver esse problema do lado do do Leng Flow ou Leng graph, que seja.

**Renan Santos:** Aí o erro seria só se eu bater no Link Flow, Link Flow tá fora,

**David Alves Pereira:** Isso.

**Renan Santos:** quebrou e aí erro. Mas se você passar,

**Mateus Malvar:** E mesmo assim,

**Renan Santos:** se passar pela Iá, sempre teria uma decisão sem erro, vamos dizer assim.

**Mateus Malvar:** é, pode assim,

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Malvar:** eh, essa é a camada que vai evitar esses erros, mas tem é o problema da nossa aplicação ficar fora, né?

  
  

### **00:58:54**

  

**Renan Santos:** Isso. Se a aplicação fica fora, entendo que é um um retorno de erro, sei lá, um erro 500 seria o caso ali. Você não vai ter um erro mapeado,

**David Alves Pereira:** Uhum.

**Renan Santos:** mas trataria erro 500 aqui.

**Marcelo Rodrigues (Marcelinho):** tava lemb

**David Alves Pereira:** É um cenário mais catastrófico esse do erro assim,

**Mateus Malvar:** eh

**David Alves Pereira:** porque o resto a gente normalmente devolve como transbordo mesmo,

**Renan Santos:** Boa.

**David Alves Pereira:** tá?

**Renan Santos:** Mas vamos fechar então como o assin nulo,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** que daí é o transbordo que a gente não precisa tratar agora. Só que assim, acho que a longo prazo o que o Marcelinho entrou faz sentido, tá?

**David Alves Pereira:** Uhum.

**Renan Santos:** É a mesma questão quando a gente tava atualizando uma análise automática lá atrás que tudo era manual. Na hora de mudar, pô, se der erro, não tem problema. Tá cheio de gente tratando. Hoje já não tem ninguém para tratar praticamente análise de erro lá. Eh, então a longo prazo vai ter muito poucas pessoas tratando tarefas.

  
  

### **00:59:31**

  

**Renan Santos:** O padrão vai ser ir resolver, eventualmente cair para algumas pessoas. A gente vai ter poucas pessoas, vai acontecer o mesmo problema. A galera vai falar: "p\*\*\*\*, não tenho capacity para trazer aqui".

**Marcelo Rodrigues (Marcelinho):** A gente precisa só lembrar dessa dessa treta aí, ó. Depois quando conectar no des, precisa lembrar disso, porque se você retornar erro lá, não vai chegar pra gente, vai ficar dando retry dentro do des.

**Renan Santos:** Mas se for erro 500 até OK,

**Mateus Malvar:** É,

**David Alves Pereira:** Eu

**Renan Santos:** né?

**Mateus Malvar:** a gente não vai ter esse tipo de erro,

**Renan Santos:** dele fica

**Mateus Malvar:** tá? Porque problema, esse erro acontece por causa do crior e crivo, né?

**Marcelo Rodrigues (Marcelinho):** Ah, é isso daí que ele retorna error,

**Mateus Malvar:** Ah,

**Marcelo Rodrigues (Marcelinho):** status, nome?

**Mateus Malvar:** é.

**Marcelo Rodrigues (Marcelinho):** Achei que era uma interface padrão dele.

**Mateus Malvar:** E aí ele E aí ele fica retentando lá.

**David Alves Pereira:** acho que se ele se ele tso. Isso mesmo, 10 hoje, se eu não me engano, do fornecedor,

**Mateus Malvar:** É.

  
  

### **01:00:16**

  

**David Alves Pereira:** né? Como a gente vai ser um fornecedor novo e a gente tá colocando uma camada mais, é isso aí que o Marcelin falou mesmo, ele pode devolver erro, mas aí é uma camada do 10 mesmo que vai ficar lá retentando na gente, né? E não e não de fato autoecota, sabe?

**Renan Santos:** Mas não acho errado,

**David Alves Pereira:** Eh,

**Mateus Malvar:** Oh.

**Renan Santos:** tá?

**David Alves Pereira:** ah, não, não tá errado. Exato. Tipo assim, eles já tratam isso, vão tentar a quantidade de vezes que eles precisarem lá para chamar a gente.

**Marcelo Rodrigues (Marcelinho):** Ah.

**David Alves Pereira:** A gente tem que ser resiliente contar isso, inclusive. Eh, e aí o no final quem é porque assim a no fim quando for o 10 vocês vão receber só a

**Marcelo Rodrigues (Marcelinho):** Угу.

**David Alves Pereira:** decisão final mesmo, né? De fato, tipo só se o 10 não conseguiu de fato 50.000 vezes tentar lá a gente vocês vão receber a resposta. Eh, mas é isso mesmo.

  
  

### **01:00:59**

  

**David Alves Pereira:** M.

**Renan Santos:** Boa. Então, só para concluir aqui, ah, a gente fechou a parte do erro. O que vai mudar na Lap é que a o análise sempre tem que nascer com o sistema que eu acho que já acontece, tá? Ele nasce, a gente vai confirmar ali, mas se não acontecer a gente altera,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** acho que ficaria pra gente fazer a sua alteração, tá? E essa emissão de evento do análise updated, a gente precisa ver como fazer ali, tá? Que é o basicamente alteração de assign que é a única modificação, acho que hoje a gente tem, não é? Não é a única modificação, mas a outra modificação é conclusão da step. da ele já faz tudo, marca as coisas lá, tipo, não tem nada além disso, tá? São duas operações. E lá no CRM Bridge a gente só muda para que o só vá para Zorro quando a sa chegar para eles como número e aí eles têm que ouvir o evento updated também. Isso aqui vocês podem fazer também,

  
  

### **01:01:47**

  

**David Alves Pereira:** Sì.

**Renan Santos:** tá? Quando for a hora ali. Em teoria é do time de CJ que também tá comigo, então eu poderia priorizar lá, mas é mais fácil vocês userem res do que a gente priorizar.

**David Alves Pereira:** Beleza? Eh, a só parte da V2 aí, né, que análises nasce com a Signa, eh, da V2 da Lap, né, vocês só vão ter que ver porque se já nasce com todos, eh, todos com coisa, vai ter que ser só pro endereço por enquanto, né? Os outros vão ter que nascer como nulos. E por enquanto só o de só o step de endereço que precisa ir assinado,

**Renan Santos:** Cinco.

**David Alves Pereira:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Isso é o controle seria por eh step, o step name tem um tem um enum lá dentro que relaciona qual step name step type. Hoje já sim. Aí esse enum a gente colocaria uma opção a mais ali que se é escalation sim ou não. Então dá para você ter granularidade mesmo.

  
  

### **01:02:47**

  

**Marcelo Rodrigues (Marcelinho):** Esse step aqui, apesar de ser também ele não não tem escalation para controlar. Mas eu vou ver.

**David Alves Pereira:** É ocupação um é essa mesmo,

**Marcelo Rodrigues (Marcelinho):** M.

**David Alves Pereira:** tipo, porque se todos estão nascendo já assinados, vocês vão ter que mudar para todos serem nulo e depois mudar, né? Tudo na mesma coisa, mas e depois mudar pro de para esse step específico de residência nascer com a sang, né?

**Renan Santos:** Boa. Eu entendi o teu ponto ali,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** então que seria

**Marcelo Rodrigues (Marcelinho):** é que eu acho que a na mudança a gente já teria que trocar tudo, né?

**David Alves Pereira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** O if já teria que colocar nascer com if, né?

**Renan Santos:** Não dá para trocar tudo. Ah, depende do que você tá falando. Ah, entendi o que você falou, Marcelo. É que daí eu eu teria que descrever melhor aqui se o que eu quis dizer com Nas com a Saino, que é o que você comentou agora. Então, a análise da step decide o assign o assign conforme o enum.

  
  

### **01:03:33**

  

**Renan Santos:** E eu não sei que você tá falando ainda que não tenho certeza,

**Marcelo Rodrigues (Marcelinho):** É, e é, é assim,

**Renan Santos:** mas vamos dar step ali.

**Marcelo Rodrigues (Marcelinho):** eu falei assim de forma macro, mas eu preciso olhar no código que é tanto código que eu não eu não sei,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** as coisas modificam, a galera faz interfirmar se tá assim ainda, mas eu acredito que esteja

**Renan Santos:** se step indica que e a sign é

**Marcelo Rodrigues (Marcelinho):** É o

**Renan Santos:** sistema. É, tipo isso, né? Mais ou menos isso.

**Marcelo Rodrigues (Marcelinho):** isso é depois aí eu que eu

**Renan Santos:** Isso. Mas daí acho que funciona ali com o que o David falou também.

**Marcelo Rodrigues (Marcelinho):** Isso aí quando é quando é nu acho que faz sentido lá não tem nada comigo. Vou mandar lá pra frente para assinar, para alguém dar saindo.

**Mateus Malvar:** Boa. Bastante coisa.

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Mateus Malvar:** Eh,

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Malvar:** e aí só ia te pedir de novo, Marcelinho, igual aquele documento lá de que você tinha me mandado para ver como que seria o Inersus, acho que facilita bem.

  
  

### **01:04:32**

  

**Mateus Malvar:** Eh, e aí a gente vê o faseamento aqui e alinha com vocês as datas, só para vocês também terem eh visibilidade quando a gente vai começar, que deve ser logo. E e também aí a gente alinha ali com o time de 10 para ver quando que eles vão fazer o rollout, porque são duas pontas que a gente tem que ficar conectando. M.

**Marcelo Rodrigues (Marcelinho):** Sim. Não, beleza. Já tô aqui, tô até com a janela aberta aqui escrevendo algumas coisas. Eu vou mandar aqui, vai atualizando lá. Legal que ela já bate com código, já me fala o que que tá errado aqui, já já sai mais no plano.

**Renan Santos:** Boa. Tava pensando aqui que sendo alteração na no application poderiam fazer isso aqui também, tá? Não não obrigatoriamente depende da gente isso aqui, tá? Se vocês tiverem o contexto, é que acho que esse primeiro talvez o contexto seja um pouquinho mais difícil ali, porque talvez a gente tem que criar alguma coisa nova. Se o Marcelinho comentou ali que a gente vai verificar, não tiver funcionando, como a gente espera que funcione, a gente tem que modificar, tá, para alguma coisa que o que estrador entenda.

  
  

### **01:05:32**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Mas o edição de evento ou se já tiver funcional também poderia ser, tá? Eu falo isso porque a princípio a gente não definiu ainda a priorização. Pode ser que a Tati fale: "Pô, não posso ceder ninguém de do time de orquestration para fazer isso aí, só só trazendo isso, tá? Como possibilidade, vocês poderiam puxar tudo. Eh, e a gente apoiaria só na definição ali certinho do que que teria que serado, mas se a gente conseguir disponibilidade de alguém, a gente faz daí essa parte da lap pelo menos.

**Mateus Malvar:** Boa. E aí, só para dar visibilidade pra Pat, que ela tá na trad e ficou muito extensa, você consegue colocar só os tópicos pra gente ver o que que a gente consegue eh ver e se alinhar em questão até de time e se consegue priorizar do lado de orchestration.

**Renan Santos:** mensagem você disse

**Mateus Malvar:** É só pra gente conseguir alinhar ali mesmo, sabe? Porque meio que o como a gente já alinhou aqui.

**Renan Santos:** certo.

**Mateus Malvar:** Eh, o Aurélio também passou aqui o como que a gente vai seguir do do outro lado lá de 10. Então, já tá alinhado como agora é só o timing e quem puxa o quê, em resumo. E aí a gente olha lá com com a Tati, com a Maria e a gente se organiza. Não sei se vale a pena abrir outra trad, né? Mas é só para resumir o que que a gente vai fazer mesmo.

**Renan Santos:** Acho que não é na mesma. Beleza,

**Mateus Malvar:** Foi mal aí pelo tempo, gente. Muito obrigado pelo papo, produtivíssimo.

**Rodolfo Ferreira De Lima:** Obrigado,

**Mateus Malvar:** M.

**Rodolfo Ferreira De Lima:** galera. Muito obrigado aí.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal. Muito bom.

**Renan Santos:** valeu,

**Marcelo Rodrigues (Marcelinho):** Boas ideias aí.

**David Alves Pereira:** Tchau, gente.

  
  

### **A transcrição foi encerrada após 01:07:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr