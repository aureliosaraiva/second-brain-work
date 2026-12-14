# ð Observações  

 mai. 14, 2026

## Novo AE \<\> dados

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Kauann Henrique De Oliveira](mailto:kauann.oliveira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Damares Gois](mailto:damares.gois@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Mauricio Adriano Fontes](mailto:mauricio.fontes@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Felipe Garcia De Oliveira](mailto:felipe.garcia@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Ana Peres~~](mailto:ana.peres@creditas.com.br)

Anexos [Novo AE \<\> dados](https://calendar.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjA1MTRUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?usp=drive_web&tab=t.gun7ynkqu2cg) 

  
  

### Resumo

Equipe alinha cronograma de rollout e estratégia de eventos para nova arquitetura com priorização de dados backend.  
  
**Planejamento e cronograma rollout**  
A estratégia de expansão concentra testes no 2º trimestre e amplia volumes no 3º trimestre. O grupo definiu a Braze como ferramenta oficial para comunicações transacionais.  
  
**Mapeamento de dados prioritários**  
Decidiu-se priorizar o mapeamento de comunicações essenciais e seus gatilhos em vez de migrar todo o legado. O foco recai sobre campos críticos para viabilizar o CRM relacional.  
  
**Estratégia de tracking backend**  
A equipe adotará eventos baseados no backend para garantir rastreabilidade multicanal consistente. Essa abordagem substitui a dependência exclusiva do frontend e permite melhor análise de funil.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Daniely Luz Santos\] Priorizar Dados: Apresentar o trade-off de prioridade (dados CRM/experiência front-end vs. COD/Auto Equity) na reunião monográfica com Sérgio.
  - \[Marina Prevot\] Revisar Planilha: Revisar dúvidas/comentários pendentes na planilha de dados CRM antes da reunião de trabalho.
  - \[Damares Gois\] Verificar Caminho: Avaliar caminho de dados (Kafka para Braze ou Segment) e definir funcionalidade para comunicações transacionais.
  - \[Felipe Garcia De Oliveira\] Agendar Monitoramento: Agendar reunião paralela com Aurélio Saraiva para discutir métodos de monitoramento/listagem de eventos utilizados no Customer.
  - \[O grupo\] Mapear Comunicações: Criar lista completa das comunicações CRM/transacionais; definir prazo alvo de uma semana para conclusão.
  - \[Max Barroso\] Identificar Eventos: Continuar identificando eventos que disparam campanhas via Customer API; correlacionar com novos eventos LOAN.
  - \[Daniely Luz Santos\] Compartilhar Catálogo: Validar/compartilhar catálogo de dados/tabelas (Hermes/Customer) que contêm templates de comunicação/campos de trigger com Max Barroso.
  - \[Marina Prevot\] Alinhar Reportes: Alinhar com Mateus o roadmap para ajustar relatórios oficiais (analytics) que consumiam a core/tabelas antigas.
  - \[Lucas Satiro\] Agendar Revisão: Agendar reunião de 30 minutos com Tatiana/Daniely para revisar mapeamento de dados de experiência front-end.
  - \[O grupo\] Mapear Produtos: Mapear produtos de dados necessários; definir escopo e estimar esforço (semanas/trimestre) para construção.
  - \[Marina Prevot\] Exportar Eventos: Realizar o processo para levar eventos de dados para o Mixpanel.
  - \[Lucas Satiro\] Testar Eventos: Testar eventos disponíveis no Mixpanel. Gerar dashboard para determinar melhor lista de eventos.
  - \[Renan Santos, Lucas Satiro\] Mapear Dados: Analisar informações necessárias. Verificar disponibilidade atual de dados no backend.

  
  

### Detalhes

  - **Contexto e falha de comunicação**: Tatiana Nogueira explica que houve uma falha de comunicação interna sobre a prontidão da estrutura de dados, o que gerou dúvidas sobre o que já estava disponível para uso. O objetivo da reunião é alinhar o roadmap de cada frente para a nova arquitetura e definir os próximos passos para a estruturação de dados de funil, experiência e observabilidade, com base no trabalho já iniciado por Zé, Lucas Satiro e Marina Prevot ([00:00:00](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.13i92g2o4g44)).
  - **Roadmap de Marketing e fases de rollout**: Marina Prevot apresenta o roadmap do lado de marketing para o cenário de 100% de funcionamento da nova arquitetura, destacando a necessidade de definir marcos para a V2 e a migração completa. Tatiana Nogueira detalha o cronograma de expansão, onde o Q2 focará em testar a arquitetura com o mínimo de volume possível para não impactar a originação, enquanto o Q3 será reservado para a expansão gradual dos perfis e o Q4 para o rollout efetivo ([00:02:24](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.lj2shkymth47)).
  - **Impacto na mídia paga e CRM**: Marina Prevot destaca que a mídia paga já está adaptada, funcionando independentemente do rollout, mas que ajustes na nomenclatura de eventos serão necessários apenas quando a migração for total. No entanto, a migração do CRM é mais complexa, sendo necessário definir qual porcentagem de rollout do perfil ainda é aceitável sem o CRM pronto, pois essa é a parte que demandará mais esforço no roadmap ([00:03:30](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.v9b57b32opxs)).
  - **Estratégia para CRM relacional e transacional**: Marina Prevot esclarece que o trabalho de CRM envolve réguas relacionais e transacionais, com a necessidade de mapear metadados e, caso a nova arquitetura não atenda a todos os requisitos, criar produtos de dados para cálculos específicos ([00:07:41](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.zh5f3q5fuur2)). Daniely Luz Santos sugere que eventos em tempo real poderiam ser tratados via Mixpanel, enquanto dados internos e calculados demandariam um produto de dados dedicado ([00:08:58](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.z4527ly86er)).
  - **Alinhamento do mapeamento de dados**: Aurelio Saraiva solicita que Marina Prevot envie a planilha com os campos mapeados (atendidos e não atendidos pela nova arquitetura) para que ele possa revisar e adicionar comentários, permitindo uma reunião de trabalho mais eficiente ([00:11:44](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.9tprlsfj45vo)). Marina Prevot concorda e reforça que essa reunião será focada nas réguas relacionais, deixando o tema transacional para uma agenda posterior ([00:12:45](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.sjxynq7jzgy2)).
  - **Estratégia de ferramentas para o transacional**: Damares Gois levanta dúvidas sobre a migração de comunicações transacionais do sistema Customer para a ferramenta Braze ([00:13:45](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.548volaa7bmy)). Felipe Garcia De Oliveira confirma que a decisão é utilizar a Braze em vez de reapontar o legado no Customer, visando evitar retrabalho futuro, dado que o contrato do sistema antigo vence em setembro deste ano ([00:15:59](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.tm3z8vcqutqn)).
  - **Abordagem para o mapeamento de eventos transacionais**: Aurelio Saraiva sugere que a equipe pare de tentar mapear os 180 eventos existentes na plataforma antiga e, em vez disso, foque em mapear quais comunicações são necessárias, identificando seus gatilhos e variáveis ([00:19:05](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.xfs9x792l0ca)). Marina Prevot e Tatiana Nogueira concordam com essa abordagem de caminho reverso, pois a nova arquitetura requer novos eventos e será necessário desenvolver apenas o que for essencial para não interromper as réguas atuais ([00:20:11](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.obzo5ab8lyyl)).
  - **Trabalho paralelo de identificação de campanhas**: Max Barroso informa que está realizando um trabalho manual para identificar na API do Customer quais campanhas estão sendo disparadas, a fim de garantir que nenhuma régua importante seja perdida durante a transição ([00:22:18](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.4vvr07yztsh8)). Daniely Luz Santos sugere que pode haver uma tabela no catálogo de dados que lista templates e variáveis, o que facilitaria essa extração e reduziria o esforço manual ([00:24:30](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.am2f7eytuor2)).
  - **Impacto no Mixpanel**: Marina Prevot alerta que toda essa mudança impacta o Mixpanel, que precisará ser atualizado com os novos eventos e dashboards, sendo este um ponto de atenção para quando a arquitetura atingir um maior volume de tráfego ([00:26:52](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.ot2jlfpkuq41)).
  - **Necessidade de visibilidade dos roadmaps de outras áreas**: Tatiana Nogueira questiona se o roadmap apresentado centraliza todas as frentes ou apenas marketing, enfatizando a necessidade de visibilidade do que precisa ser feito por outras áreas como produto e dados para o Q3 ([00:28:13](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.nigp3xtetz60)). Tatiana propõe que os outros times utilizem o mesmo layout para documentar suas necessidades, prazos e esforços ([00:29:17](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.bz7m8gbz050q)) ([00:43:45](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.zox11fjuk12)).
  - **Planejamento de volumes para Q3**: Tatiana Nogueira explica que o objetivo em Q2 é realizar experimentos com perfis específicos, e em Q3 aumentar o público de forma expressiva, sem chegar necessariamente a 100% de volume imediato ([00:30:09](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.a6nbgkb1wy76)). Marina Prevot ressalta que atingir 20% do share sem o CRM relacional pronto seria inviável, reforçando a necessidade de priorização dessas entregas ([00:31:06](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.kctlln3gnw0b)).
  - **Priorização por campos e não por réguas**: Felipe Garcia De Oliveira argumenta que, diferentemente da migração anterior, não será possível priorizar por régua, pois todos os leads recentes são importantes para a aquisição. Portanto, a priorização deve ocorrer a nível de campos essenciais, conforme já elencado por Marina Prevot ([00:34:39](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.w26mimzfopqz)).
  - **Urgência no mapeamento e prazos**: Aurelio Saraiva destaca a criticidade de mapear todas as comunicações e definir prazos claros, pois a esteira antiga precisa ser desligada até o final do ano ([00:35:35](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.26kqc682y65c)). Ele reitera que é necessário começar um rollout de pelo menos 50% em Q3 para evitar a duplicação de toda a operação e infraestrutura ([00:36:39](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.p4qjn4ddj3jb)).
  - **Desafios na construção de produtos de dados**: Marina Prevot pontua que o principal impedimento para o relacional é a criação de produtos de dados necessários, já que os ETLs antigos não existem mais ([00:37:48](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.md21v1k75g55)). Daniely Luz Santos menciona que levará a discussão sobre a priorização desses produtos de dados, frente a outros projetos como o COD, para um monográfico com Sérgio, visando definir o que é mais urgente para não barrar a expansão ([00:39:51](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.r98fjwkbko4e)) ([00:41:51](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.lzec846mmscg)).
  - **Transição de reportes oficiais**: Marina Prevot pergunta sobre os reportes oficiais de analytics, e Daniely Luz Santos confirma que o time de analytics já entregou as tabelas com o esquema correto desde abril, restando apenas o alinhamento necessário com Mateus para refletir as mudanças ([00:45:50](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.sj0vuo9kackt)).
  - **Agendamento de acompanhamento**: Lucas Satiro e Daniely Luz Santos combinam de buscar um espaço na agenda para finalizar o mapeamento de dados, dado que o tempo na reunião atual foi insuficiente para detalhar toda a proposta de visão de dados ([00:47:38](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.u8n0k7p39zy2)).
  - **Visão de dados de frontend e experiência**: Lucas Satiro apresenta uma proposta de tracking de dados que visa entender a experiência do cliente, como etapas de escolha de oferta, cliques e desistências no meio do caminho ([00:49:11](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.jpm0286hvvgd)). Aurelio Saraiva contesta parte da abordagem, argumentando que muitas das dimensões propostas (como aprovação ou assinatura) não são eventos de frontend, mas sim processos transacionais de backend, e que é preciso separar o que é comportamento de interface do que é status de política ([00:51:39](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.izi0sjpw4v7q)) ([00:57:12](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.saxzoezh3yso)).
  - **Conclusão sobre o objetivo de analytics**: O grupo concorda que o objetivo principal é entender o motivo da desistência dos clientes na experiência ([00:56:11](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.psbuz5aklzf6)). Aurelio Saraiva orienta que Lucas Satiro foque em analisar os dados já disponíveis na aplicação V1 para construir as visões desejadas, identificando quais informações faltantes são efetivamente de frontend e quais deveriam ser tratadas via eventos transacionais ([00:55:03](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.j89dh548qnfo)).
  - **Visão analítica e divergência de dados**: Lucas Satiro enfatiza a necessidade de integrar dados de diferentes ambientes para entender a jornada do cliente, especificamente para distinguir entre desistências e restrições de política. Renan Santos pondera que depender exclusivamente de eventos de visualização do frontend é inviável devido à multicanalidade, como no caso do WhatsApp, sugerindo que os eventos de Analytics sejam baseados no backend, que captura intenções de processo independentemente do canal de acesso ([00:58:52](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.lhcod4mhs9su)).
  - **Estrutura da LAP e eventos de backend**: Renan Santos sugere a criação de status intermediários, como "ongoing", na LAP para registrar quando um processo é iniciado, visto que o sistema atual apenas registra estados pendentes ou completos. A estratégia proposta envolve utilizar eventos de backend, como a intenção de biometria e simulações, para sinalizar o progresso, garantindo maior confiabilidade em comparação aos dados de frontend, que podem ser perdidos caso a operação seja realizada via backoffice ou comercial ([01:00:43](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.u2r4p91a8xj)).
  - **Integração com Mixpanel e análise de funil**: Daniely Luz Santos e Marina Prevot alinham o envio dos eventos para a ferramenta Mixpanel. A recomendação é que Lucas Satiro realize testes assim que os dados estiverem disponíveis para definir a melhor lista de eventos para os dashboards. Marina Prevot orienta que, no Mixpanel, a análise do funil deve ser tratada separadamente entre frontend e backend, permitindo visualizações distintas conforme a necessidade de cada caso ([01:02:25](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.i7075q6bmsk2)).
  - **Monitoramento da experiência do cliente**: Lucas Satiro expressa a preocupação de que a falta de visibilidade sobre o comportamento do cliente no meio do caminho, como interações com sliders ou seleção de ofertas, seja um ponto de questionamento constante por parte de Esperanzini. Renan Santos questiona o valor analítico de registrar cada clique individual, mas concorda que a implementação de status "ongoing" na LAP permitiria identificar se o usuário acessou a tela de oferta, oferecendo um meio-termo para atender aos requisitos de rastreabilidade ([01:03:20](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.2cx1h0itnzme)).
  - **Viabilidade técnica por etapa**: Renan Santos explica que a maioria das etapas, como a simulação de oferta, pode gerar eventos no backend que identificam a origem da ação, seja pelo cliente ou pela equipe comercial no MDO. No entanto, etapas estáticas como "dados adicionais" e o preenchimento de Pix apresentam desafios maiores, pois não possuem eventos de início definidos no backend, exigindo uma abordagem diferente, enquanto outras etapas como a análise de formalização já possuem suporte na LAP ([01:04:59](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.vo6ubdpz09d2)).
  - **Padronização da estratégia de eventos**: Lucas Satiro e Renan Santos discutem a necessidade de atualizar a estrutura da LAP para incluir os dados das etapas que atualmente não possuem rastreamento intermediário. Renan Santos reafirma que a prioridade deve ser consolidar esses eventos via backend para garantir consistência entre todos os canais de atendimento, evitando a dependência de regras específicas do frontend, e planeja avaliar quais regras de negócio devem ser aplicadas para cada etapa do funil ([01:08:02](https://docs.google.com/document/d/103T0QE6UkqNUzXu2e3JZB2Ipqsl46EjN5QD0iqUpX_A/edit?ouid=108913238464406425154#heading=h.ruudad5c0lvd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=H1p69wIaNxONAgZAvav1DxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## Novo AE \<\> dados - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** aqui e daqui a pouco chega do festa. Eh, mas eu vou começando aqui então, pessoal. Vamos lá. Ah, já chegou. Boa. Então, acho que em alguma, nas últimas agendas, né, nem todo mundo conseguiu participar. Eh, e aí a gente o o tema que a gente veio falando, né, acho que mais a Marina conseguiu acompanhar, foi da gente estruturar um roadmap aqui, né, de cada uma das frentes, do que que a gente precisa fazer para essa nova arquitetura e quando a gente vai fazer, como, né? Eh, e aí até tinha um ponto aqui de dor que surgiu na semana passada num dia ali, de gente ter uns os dados de forma mais estruturada ali, os dados de funil, de experiência, observabilidade, né? Eh, e aí esse eu eh eu mesma levantei a mão, né, falando: "Pessoal, a gente tem os dados aqui da forma que a gente estruturou, mas a gente ainda tá no processo de estruturar ali e junto com o time de dados". E aí chegou o assunto, deu uma escalada e a Dani falou: "Pera aí, mas tá pronto?" Aí falou: "Opa, como assim, né?" Então, teve uma falha de comunicação aqui, né?  
   
 

### 00:01:10

   
**Tatiana Nogueira:** Já estava pronto que a gente precisava, a gente não sabia e não estava usando. Então, eh, e aí eh ficou muito claro que a Dani trouxe pra gente que a gente tem que demandar agora outros dados ali, outras da estrutura do que que a gente precisa. E aí o Zé já fez até o trabalho aqui junto com o Lucas Esperanzini. Eh, eu também dei uma olhada, então a gente já tem aqui para mostrar para vocês hoje o que que a gente gostaria. Então, um dos blocos da reunião hoje é mostrar isso para vocês e aí já, né, combinar próximos passos. A outra coisa é o eu eu ouvir de vocês, então do lado de vocês, né? Eh, fora isso que a gente tá colocando aqui dessa estrutura de dados, o que mais tem que fazer? E acho que a Marina já fez esse trabalho aqui, daí talvez seria legal você compartilhar com a gente. Eh, Marina, você prefere começar pelo seu que eu sei que você tá no evento, né? Daí qualquer coisa você precisar sair também você já fica liberada.  
**Marina Prevot:** Oi, gente. Se começar a música atrapalhar, vocês me avisam, tá que lugar. Mas vamos lá. Então, eu sentei com todo mundo para fazer um roadmap aqui do lado de marketing.  
   
 

### 00:02:24

   
**Marina Prevot:** Só vocês estão vendo a minha tela?  
**Tatiana Nogueira:** Sim. M.  
**Marina Prevot:** Show. Então, o que que a gente precisaria, né, para que a gente tivesse um cenário de long 100% funcionando, né? Então eu já anotei aqui os pontos que a gente precisava para V1, né, que todos foram feitos. E depois a gente precisa pensar aqui num cronograma, né, para V2, o que que é a V2, quanto por C é a V2, quanto que vai ser essa V2 e o que que de fato seria ali a a migração 100%, né, que eu acho que isso ainda não tá muito claro pra gente, mas alguém  
**Tatiana Nogueira:** Eu levantei a mão. Posso já falar disso então? Mas então assim,  
**Marina Prevot:** Ah.  
**Tatiana Nogueira:** acho que é bem rápido, tá? Então, pensando em cronograma de expansão aqui, a nossa ideia é ter o maior número possível de use cases na nova esteira, mas cada um deles um pouquinho. Então, em Q2 a gente não tá pensando em rolar ninguém. Eh, eu tenho um pouquinho do perfil ouro, daqui a pouco eu vou ter um pouquinho do perfil de vistoria, de renda, residência e top.  
   
 

### 00:03:30

   
**Tatiana Nogueira:** Em Q3 entra IQ, débitos e garantidor. Eh, ah, e tem parcerias também que é uma deve entrar também agora em Q2, mas cada um deles vai ser um pouquinho. Então, assim, com com intuito de testar a arquitetura e não impactar a originação. Em Q3, a gente começa a pensar em expandir esses perfis. E aí Q3, Q4, ter o rollout dessa superfície, tá? Então, em relação a a volume aqui, eh, vai ser o mínimo possível para não impactar a originação.  
**Marina Prevot:** Boa. Exatamente. Por esse ponto. Cada ponto que vocês foremigrando, impacta diretamente CRE. Acho que o o Fe tá aqui hoje com a gente. Então, conforme vocês forem avançando a porcentagem de perfil, acho que a gente precisa definir o quanto que é a porcentagem que ainda aceitável a gente ficar sem CRM e quando que é um volume que a gente já fala, OK, a gente tem que ter tudo de CRM pronto. Por quê? Porque é a parte que mais vai dar trabalho aqui no nosso roadmap, né? mídia paga, a gente já deixou tudo no formato antigo e funciona independente de quanto que vocês eh tenham de rollout aí, conforme o projeto for evoluindo.  
   
 

### 00:04:43

   
**Marina Prevot:** Quando o projeto já tiver 100%, aí a única coisa que a gente vai ter que fazer é mandar no formato novo, né? O o AC já tá chegando no formato novo, mas teria que chegar o PQ também. a gente teria que mandar esse evento aqui, fazer uns ajustes, né, para mandar esse evento pro Google Ads e pro Meta, testar o evento em AB para ver se não tem nenhum problema ali de de perda de de resultados de campanha e começar a migrar gradualmente as campanhas até a gente tá 100% e a gente conseguir de fato desligar as nomenclaturas antigas, né, o os eventos da nomenclatura antiga. Isso aqui é mais evolução. Então mídia tá OK. A gente resolveu bem daquela maneira, é mais a gente ajustar quando tiver tudo 100% e tudo  
**Tatiana Nogueira:** Tá, mas assim,  
**Marina Prevot:** OK.  
**Tatiana Nogueira:** evolução eh entre parênteses ali, não, entre aspas, sei lá, porque acho que, sei lá, se a gente tá pensando em expandir público eh em Q3, né, Q2 ainda tô falando em ter um pouquinho indicado, então acho que não tem essa preocupação porque, eh, quer dizer, na minha visão não tem essa preocupação, mas Q3 já é uma preocupação. Então, agora entendo que vocês já teriam que começar a trabalhar nisso, não?  
   
 

### 00:05:57

   
**Tatiana Nogueira:** M.  
**Marina Prevot:** Então não, não, porque a mídia paga ela funciona com volume. Então, quando você tiver um volume significativo de pessoas passando pela longa e a gente trabalha, a gente porque vamos  
**Tatiana Nogueira:** Pera aí que falhou. Tá picando.  
**Marina Prevot:** lá.  
**Max Barroso:** Acho que melhor desligar a  
**Tatiana Nogueira:** Ah, é.  
**Max Barroso:** câa.  
**Tatiana Nogueira:** Vamos desligar a câmera.  
**Max Barroso:** Melhorar.  
**Marina Prevot:** É a internet.  
**Max Barroso:** É, acho que  
**Tatiana Nogueira:** Eu acho que sim.  
**Marina Prevot:** Ah, então pera aí, deixa eu trocar a internet.  
**Max Barroso:** sim.  
**Marina Prevot:** Yeah. Pronto. Tô no meu 3G agora. Tá  
**Tatiana Nogueira:** Aham. Que que tá?  
**Marina Prevot:** melhor.  
**Tatiana Nogueira:** É, então aí o ponto é Q3 a gente pensa em aumentar o público. Sim. Tá. Então aí você falou que não teria problema aí acho que teria problema.  
**Marina Prevot:** Não, problema não tem.  
**Tatiana Nogueira:** Não.  
**Marina Prevot:** Enquanto a gente tiver o evento antigo funcionando, não existe pacto paraa mídia. Aqui a gente tá falando só de um ajuste,  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** né? Porque em algum momento vocês querer provavelmente parar de mandar esses eventos na nomenclatura  
   
 

### 00:07:41

   
**Tatiana Nogueira:** Ah, tá bom. Então,  
**Marina Prevot:** antiga.  
**Tatiana Nogueira:** poderia ser só quando eu for fazer rollout de todo mundo,  
**Marina Prevot:** Exato. Quando a gente já tiver tudo pronto,  
**Tatiana Nogueira:** ó.  
**Marina Prevot:** a gente fala: "OK, a gente agora quer desligar o que é legado, né?" A gente começa a fazer essa migração que leva um tempo, tá gente? Porque aí é resultado de campanha, eles têm que ir acompanhando ali para não deixar o CPL eh aumentar muito e tudo mais, mas é uma coisa mais simples, né? Só pra gente desligar uma coisa que é antiga, uma nomenclatura que é antiga. Agora vamos paraa CRM que é um pouco mais complexo. Deixa eu mostrar aqui. No caso do CRM, a gente tem duas questões, a régua relacional e as réguas transacionais. as réguas relacionais. A gente criou esse controle aqui, a gente já listou tudo que é utilizado, a gente já viu tudo que dá para eh ser feito pela LOM e tem algumas coisas que a Lon não vai atender. Então, qual que é o trabalho aqui? A gente precisa marcar uma reunião de trabalho para o que a Lon atende, a gente definir eh quais são exatamente os metadados, dentro de quais eventos eles vão e deixar isso pronto.  
   
 

### 00:08:58

   
**Marina Prevot:** E o que faltar, a gente tá conversando com o time da Dani, que provavelmente a gente vai ter que ou fazer uma solução que a gente vai tentar fazer pelo mixpanel e ver se funciona, ou criar um produto de dados aqui para CRM para atender cálculos, atender coisas que não tem como vir pela estrutura da longa. Então existe eh um trabalho aqui de dados,  
**Aurelio Saraiva:** Ah.  
**Marina Prevot:** né, pra gente ter todas as informações, para poder fazer todas as réguas relacionais que estão acontecendo hoje.  
**Daniely Luz Santos:** Oh. É só trazendo aqui, eu acho que é e tá nesse caso só eh acho que vai ter aqueles eventos que hoje são o leste que hoje que a gente poderia hoje estar trabalhando com esse leste numa visão de eh real time. Hoje a gente não trabalha porque tem que ir pro ambiente analítico, calcular. Então os lestes, né? última, último step. A, esses eu acho que dá pra gente tentar fazer tornar eles real time. E aí, Max? Estamos tendo umas ideias e acho que vale a gente depois fazer um grupo de de discussão, porque a gente já tem esses dados no ambiente, a gente poderia trazer um pouco de inteligência ali dentro do mix mixpion, mas eh eu vejo que a gente tem de qualquer forma a gente tem uma iniciativa que a gente vai ter que tocar que não que que vai ser aqueles outros produtos Mari que vem da leads returning que não é de origem que a gente teria construir um produto de dados aqui.  
   
 

### 00:10:30

   
**Daniely Luz Santos:** Então tem um lado que é a gente vai tentar diminuir a quantidade de coisas que hoje são de menos nu, fazendo ali, utilizando soluções que façam sentido. O outro lado que é para produtos top, para os dados de se aquele cliente foi top, para informações que são internas, crditas, aí a gente tem,  
**Marina Prevot:** Calcular. M.  
**Daniely Luz Santos:** a gente quer calculadas, perfeito. Que são calculadas mesmo, a gente teria que trazer aqui dentro do nosso ambiente. E aí, só para avisar, eh, eu vou levar num monográfico que eu tenho semana que vem com o Sérgio, porque ou a gente pega isso ou a gente pega COD, é para pegar agora ainda esse quarto. Então, eu tenho o monográfico do COD e aí eu vou levar esses dois como dois pontos que são importantes, que a gente precisa conseguir priorizar. COD, eh, e autoe equity, dados para CRM e para E aí, eh, Tati, entra o seu também, que é os da experiência de frontend. Yeah.  
**Aurelio Saraiva:** Tá. Ó, ô, Marina, eh, eu queria que você, se você pudesse enviar para mim quais estão, quais são todos os dados ali que você inclusive citou, dados que atende, dados que não atende no mapeamento, né?  
   
 

### 00:11:44

   
**Aurelio Saraiva:** Eh, para eu dar uma revisada ali, porque aí eu posso ir comentando na planilha e a gente faz uma reunião em cima já dos comentários e do e do das discussões já.  
**Marina Prevot:** Combinado.  
**Aurelio Saraiva:** Так.  
**Marina Prevot:** É isso daqui. Acho que você já tem acesso a sua planilha. Eh, que que você vai ter que olhar? Pera aí que mandar vídeo. Eh, você vai ter que olhar aqui o que os traços que não estão despriorizados, né, que tem algum tipo de prioridade, seja essencial ou prioritário. Só não precisa pegar o cado  
**Aurelio Saraiva:** Ah, acabei, acabei de ver aqui.  
**Marina Prevot:** priorizado.  
**Aurelio Saraiva:** Eu vi essa planilha já. Inclusive tem um comentário meu já em cima dos campos já que eu tá então é,  
**Marina Prevot:** Isso que aí você pôs aqui,  
**Aurelio Saraiva:** então se você não botou mais no campo,  
**Marina Prevot:** né?  
**Aurelio Saraiva:** eu já fiz esse mapeamento já. Então vale dar uma olhada nos comentários ali,  
**Marina Prevot:** Isso.  
**Aurelio Saraiva:** então ali pra gente discutir  
**Marina Prevot:** Exato. Só de fazer uma documentação,  
   
 

### 00:12:45

   
**Aurelio Saraiva:** depois.  
**Marina Prevot:** ó. Então, esse e esse campo vão esse nesse evento com esse e esse nome de parâmetro. É só a gente ter isso mapeado um pouco mais tranquilo. E aí os demais campos aí o trabalho é mais eh comigo e com a Dani aqui da gente ver outras formas de trazer isso, tá? E aí,  
**Aurelio Saraiva:** Tá. E aí? Aí tá Marina, tem alguns campos ali, tá? Que eu tinha colocado dúvidas,  
**Marina Prevot:** gente?  
**Aurelio Saraiva:** tá? Porque eu não não entendi o significado, tá? E aí depois se você puder dar uma olhada também, vê se ficou alguma coisa pendente também.  
**Marina Prevot:** Tá bom. Podemos. Eu acho que a gente pode deixar marcado uma reunião de trabalho para já matar esse tema, porque vai, acho que vai mais rápido, inclusive.  
**Aurelio Saraiva:** Oh.  
**Tatiana Nogueira:** ou se você preferir separado aí essa agenda aqui,  
**Marina Prevot:** Qual?  
**Tatiana Nogueira:** né, que vai ter na semana que vem, eu posso pegar uma sala e a gente faz impon quinta à  
**Marina Prevot:** Ah, tá. Pode ser.  
**Tatiana Nogueira:** tarde.  
**Marina Prevot:** para não ser hoje porque tá caótico aqui.  
   
 

### 00:13:45

   
**Tatiana Nogueira:** Não, não. Eh, é, se você achar melhor puxar outra,  
**Marina Prevot:** A gente pensa fala.  
**Tatiana Nogueira:** puxa outra, mas eu vou colocar uma sala aqui.  
**Marina Prevot:** Se não tiver outros temas para tocar, tudo bem. Se for, né,  
**Tatiana Nogueira:** Não, acho que não vai ter.  
**Marina Prevot:** puxar,  
**Tatiana Nogueira:** A princípio não tem nenhum, não, tá?  
**Marina Prevot:** tá bom? Aí a gente já mata isso, isso para réguas relacionais, tá gente? O que eu acho que vocês não têm visibilidade ainda, e aí eu trouxe aqui pra gente dar uma olhada, é que ainda tem as éguas transacionais. Então, todo esse trabalho que a gente fez de mapear esses campos, de fazer essa planilha, de entender o que que tem na Lon, a gente vai ter que fazer também pros atributos transacionais, uma vez que a gente pensa em trabalhar transacional na brace. Então aqui embaixo tem roadmodo transacionalment  
**Tatiana Nogueira:** Você tá,  
**Marina Prevot:** que  
**Tatiana Nogueira:** você pode compartilhar esse roadmap, por favor, que não tá dando para ver aqui.  
**Marina Prevot:** eu esqueci  
**Damares Gois:** Mari, o transacional que a gente tinha falado da Casmer,  
**Marina Prevot:** de  
**Tatiana Nogueira:** M.  
**Damares Gois:** né, ou não?  
   
 

### 00:14:46

   
**Marina Prevot:** transacional a gente não vai fazer via customer entendi que a gente vai seguir via brace  
**Damares Gois:** Mas esses comunicações,  
**Tatiana Nogueira:** É transacional.  
**Marina Prevot:** Se  
**Damares Gois:** mas são as comunicações que vem da customer  
**Tatiana Nogueira:** Desculpa.  
**Damares Gois:** hoje?  
**Marina Prevot:** isso que hoje a gente tem na customer eu, a gente vai precisar mandar para brace para fazer via  
**Damares Gois:** Sim. Tá,  
**Marina Prevot:** brace.  
**Damares Gois:** isso a gente precisa discutir. Eu já trouxe isso dessa migração sobre os dados hoje que vão para pro para  
**Marina Prevot:** Uhum.  
**Damares Gois:** Cosmario vem da do Cafica e é não tá ativo para braze para pra segment. Então a gente precisa ver se isso vai direto paraa braz ou se vai pela segment e entender como é que vai funcionar, porque no início do ano eh tinha uma uma iniciativa de migração. Eh, o Vini Gomes tinha levantado pra gente e ela foi ela foi um pouco que barrada, não barrada, mas não foi continuada com muito por causa da CDP também, porque a gente não tinha eh eh capacity, então a gente precisa ver isso agora também. É importante.  
**Marina Prevot:** Boa. Isso voltou, tinha sido despriorizado mesmo, mas isso voltou por conta das migrações, tá?  
   
 

### 00:15:59

   
**Marina Prevot:** que não faz sentido a gente migrar pro legado, mas aí o F tá aqui justamente para ajudar a gente a discutir isso e por da sua decisão. E eu acho que até fez, se você puder falar um pouco mais de por customer ou porque brace  
**Felipe Garcia De Oliveira:** ainda, tá? Acho que é o seguinte, eh,  
**Aurelio Saraiva:** Так.  
**Felipe Garcia De Oliveira:** customer era pra gente já ter migrado esse ano, mas ele foi despriorizado não somente por esse tema, mas também por questão prioridade dos times aqui em migração das esteiras e muito próximo do contrato final aqui, que se eu não me engano, vence em setembro, tá, desse ano. Então, a gente postergou isso pro próximo ano. Acho que a decisão que a gente tem aqui é, ao invés, né, da gente fazer qualquer tipo de reapontamento dos eventos eh para as réguas transacionais que hoje existem no customer, né? Então vai ter um esforço de fazer esse reapontamento e aí ter que migrar isso de novo lá na frente, provavelmente final do ano, começo do próximo ano, a gente já tinha imaginado de, opa, já que vai refaturar as esteiras, a gente vai ter que fazer isso para relacional. Vamos fazer isso também para transacional, mas já colocando na ferramenta que a gente tá entendendo divisão de praia, tá?  
   
 

### 00:17:10

   
**Felipe Garcia De Oliveira:** Aí caso exista realmente essa limitação aqui, Dan, que você comentou sobre cap e tudo mais, a gente pode conversar no paralelo para entender o que que é possível, o que que não é possível, se a gente precisa movimentar alguma coisa para isso, tá?  
**Marina Prevot:** E a ideia era aproveitar inclusive esses eventos da Lon, né, que eu imagino que que é transacional. Pode ser que a gente consiga aproveitar esses eventos de step updated que já tem sido criados. Mas aí o Aurélio podear.  
**Aurelio Saraiva:** Uhum. Tá.  
**Damares Gois:** О. M.  
**Aurelio Saraiva:** Eh, dois pontos, tá? Eu acho que independente de braze ou crush maior, a gente tem que fazer um mapeamento dos campos. Campos são independente de qual ferramenta, tá? Então acho que isso a gente tem que andar e enquanto isso a gente anda em paralelo também com a definição da da braz, tá? Então a gente precisa acelerar quais são os campos, né? e as comunicações transacionais, tá? Aí depois a gente vê as ferramentas aí sobre o ponto aí dos eventos, tá? Os eventos, sim, tá?  
   
 

### 00:18:06

   
**Aurelio Saraiva:** Os eventos são exatamente os mesmos que a gente manda hoje, tá? Então assim, a gente não vai reaproveitar eventos que são enviados pela estrutura antiga, então a nomenclatura vai mudar, né, eh, em si, eh, para fazer o o reapontamento, tá? Esses eventos eles já estão indo pro segment, tá? a gente manda tanto pro s quanto os dados de pessoa, dados da proposta, dados de da operação inteira, tá? Aí assim, eh, entendo que tem esse ponto do CAFC aí, né? Mas assim, eh, aí depois você você dá uma olhada aí, tá? Mas assim, eh, tecnicamente não precisaria consumir nenhum tipo de evento do Cafica para régua transacional, tá? Eh, assim, tudo tá no no segment poderia ser apontado e alimentado para para BR, tá? Aí eu não sei como é que tá a estrutura de vocês, tá? Só para comentar isso.  
**Felipe Garcia De Oliveira:** Não, ótimo. Acho que bom ponto aqui. Isso bem linha com que a gente imaginar de fato, né? Dado que boa parte dos eventos que a gente vai aproveitar vai servir pro relacional.  
   
 

### 00:19:05

   
**Felipe Garcia De Oliveira:** p\*\*\*, vamos aproveitar isso pro transacional também. Aurélio, só aproveitando, abrindo parênteses que eu e o Max a gente tá puxando uma trades levados para dentro do customer e quais desses eventos eles realmente são utilizados para compor qualquer tipo de comunicação com a nossa base, tá? Só que isso de verdade aqui tá bem complexo da gente conseguir levantar, por que eu conversei, a gente conversou aqui com o Vittor de Communication, cara, tem mais de 180 eh eventos disponíveis lá e a gente não tem o mapeamento do que tá sendo usado ou não. Então, poxa, teria que fazer uma quer ali para rodar 180 comunicações diferentes para ver qual tá, qual que não tá, enfim. Então, existe alguma forma fácil da gente conseguir monitorar isso daqui e levantar sem ter que ficar indo comunicação a comunicação? você você depois a gente pode puxar uma agenda com você em paralelo esse tema,  
**Aurelio Saraiva:** Tá, mas assim,  
**Felipe Garcia De Oliveira:** tá?  
**Aurelio Saraiva:** eh, não tem forma de fácil resolver, tá? Isso aí.  
**Felipe Garcia De Oliveira:** Так.  
**Aurelio Saraiva:** Eh, assim, o que o que eu iria iria sugerir, tá? É assim, em vez de vocês mapearem eventos que estão sendo mandado plataforma de comunicação antiga, tá?  
   
 

### 00:20:11

   
**Aurelio Saraiva:** Eh, a gente, na verdade, talvez tenha um caminho ao contrário, né, cara? Quais são as regras de quais são as comunicações que eu quero fazer? Sabe? E aí vocês falaram pra gente: "Olha, eu quero fazer essas comunicações baseado nessas ações aqui, tá? E a gente vai criar os eventos ou a gente dado que já tem ou dado que não tem, a gente vai criar em cima do que vocês precisam, tá? Porque senão a gente vai fazer uma réplica do que existe hoje, tá? Então assim, para mim a minha visão aqui é melhor, você já tem uma lista de de de comunicações transracionais que vocês já fazem, tá? Ponto é é mapear essas comunicações transracionais. mapear as variáveis que vão ser o uso na o uso na comunicação, nome, valores, essas coisas assim, né? Eh, e explicar, olha, para essa comunicação eu ela é disparada após o crédito, essa comunicação é disparada tal coisa. Então, aí a gente vai fazendo com relacionando os eventos que a gente tem hoje, em vez de fazer o mapeamento de tudo que existe hoje, tá?  
**Marina Prevot:** Eu ia sugerir a mesma,  
   
 

### 00:21:11

   
**Aurelio Saraiva:** Eh, seria uma uma sugestão melhor, tá?  
**Marina Prevot:** eu ia sugerir a mesma coisa a gente falar gatilhos e variáveis e aí a gente definir aqui o que que é evento, o que que é parâmetro e a gente faz um trade, porque no fim na braze a gente acaba transformando quase tudo em trade. Então é muito mais fácil, em vez de puxar eventos, você puxar as variáveis usadas nas réguas e os gatilhos eh desejados paraas réguas, que aí a gente consegue fazer esse caminho reverso. Sim.  
**Aurelio Saraiva:** Sì.  
**Tatiana Nogueira:** É, eu ia na mesma linha assim, eu não se não sei se isso é uma preocupação, porque na nova estrutura a gente tá criando novos eventos, então não são os mesmos eventos da esteira atual. Então, acho que tá fácil a gente falar quais eventos a gente tem hoje. O Renan deve ter até isso mapeado, não sei. A gente por enquanto só tá com uma régua de comunicação transacional de alto serviço. São umas cinco comunicações, seis, sete no máximo. Eh, então tem os eventos agora que para fazer a régua completa ali depois, eh, provavelmente a gente já tem alguns desses eventos que daí vocês vão falar pra gente do que precisa e outros a gente não vai ter, a gente vai ter que desenvolver.  
   
 

### 00:22:18

   
**Tatiana Nogueira:** Então acho que seria fazer do zero mesmo.  
**Marina Prevot:** É, é, é só esse ponto para as réguas que existem. Hoje a gente não pode deixar de fazer, entendeu? Então a gente tem que só garantir que essas regras que já existem hoje, que já estão em produção, a gente tem como dar continuidade na estrutura da Long, porque a gente não pode ter essa perda de originação dessas regras, entendeu?  
**Aurelio Saraiva:** Sim,  
**Marina Prevot:** M.  
**Aurelio Saraiva:** não é por isso que assim mapeia as comunicações que vocês não podem de abrir mão, sabe? E mapeia quais são os trigger. Uma vez que a gente tem os trigger eh mapeado que vocês precisam, né? Aí a gente vem com dever de casa aqui. Olha, esse evento, eh, esse trig esse evento aqui, esse trigindo, tem que priorizar para desenvolvimento. Então, eh, vamos fazer por esse caminho em si, tá?  
**Max Barroso:** trabalho de formiguinha que eu fiz aqui, gente, também acho que vai talvez de acordo com a visão do Aurélio, que foi até indicação do Felipe, foi eu pegar todos os eventos que estão sendo trigados em campanhas. Então, eu consegui fazer isso pela PI da Customer e identificar quais campanhas estão sendo trigadas por eventos.  
   
 

### 00:23:26

   
**Max Barroso:** E aí eu acho que eu pegar esses eventos que estão sendo mapeados lá, identificar o que a gente pode lançar de campanha ali, que já estão sendo ativados em alto e fazer encagem porque que a gente já tem de novos eventos ali com a nova LO e utilizar essas regras que estão no customer porque a minha dúvida é, a gente não tem nada documentado honestamente na customer, é um limbo ali. Então, tipo assim, se me perguntarem hoje quais são as campanhas que a gente dispara na customer, meio que eu não tenho essa informação, eu só tenho as informações da Braz, então esse esse trabalhinho também para trás, eu acho que ele é que que ele é necessário simplesmente não, como a Mari falou, não deixar nenhuma campanha que é importante, que gera ali receita pra gente, não deixar passar também. Então acho que um um trabalho paralelo que eu tô fazendo aqui é realmente tentar buscar ali na customer todas essas informações de campanha, tá? pra gente poder discutir aqui. Eu acho que acredito que a semana que vem já eu já consigo trazer uma um cheiro ali da das principais réguas ali transacionais que estão funcionando na na antiga esteira ali de auto equity dentro da customer pra gente discutir esses eventos, tá? São só um ado.  
**Daniely Luz Santos:** Max. Eu acho que eu tenho uma ideia de como vocês resolvem isso fácil.  
   
 

### 00:24:30

   
**Max Barroso:** Oi.  
**Daniely Luz Santos:** Não tenho uma certeza,  
**Max Barroso:** Hum.  
**Daniely Luz Santos:** mas eu fiz o descover de das tabelas de comunicação e eu acho que uma das tabelas  
**Max Barroso:** Ah.  
**Daniely Luz Santos:** ali do do Hermes, as tabelas da CMAR, da que tá que estão indo da Toilho ali, eu acho que tem uma tabela que vem templates e aí se você  
**Max Barroso:** Hum. Hum. Isso  
**Daniely Luz Santos:** tiver o distinct da templates com um cloudinho ali,  
**Max Barroso:** ajuda.  
**Daniely Luz Santos:** vem já falando quais são as variáveis. Eh, eu eu abri aqui, eu tava tentando achar, mas eu vou eu vou validar, eu consigo, eu tenho a gente tem um catálogo aqui de todos os dados, campos e o que que é. Eu vou dar um check de sanidade,  
**Max Barroso:** Tak.  
**Daniely Luz Santos:** mas se tiver isso mesmo, acho que tem essa, eh, a gente até teve um problema por quanto essa coluna tem blades,  
**Aurelio Saraiva:** Ora  
**Daniely Luz Santos:** então eu acho que ela existe e já veio o modelinho certinho de como que é a comunicação e aí ali e já  
**Max Barroso:** Ah,  
**Daniely Luz Santos:** vem quais são as variáveis.  
**Max Barroso:** perfeito.  
**Daniely Luz Santos:** Aí você vai ter que botar o cloud para pegar de cada uma, falar qual é a variável e você faz um double check.  
   
 

### 00:25:37

   
**Daniely Luz Santos:** Ou você bota o outro cloud para fazer o check também para para fiscalizar para ver se  
**Max Barroso:** Tá.  
**Daniely Luz Santos:** deu tudo certo. Mas eu acho que tem uma coluna certinho já e tudo já tá no ambiente analítico. Então você conseguiria fazer uma e uma extração geral Excel  
**Max Barroso:** Ah.  
**Daniely Luz Santos:** e fazer,  
**Max Barroso:** Ah, mas  
**Daniely Luz Santos:** eu não falei para você gerar Excel e de exportado é um ambiente analítico jamais,  
**Max Barroso:** tranquilo.  
**Daniely Luz Santos:** mas poderia fazer isso para conseguir gerar isso no futuro não,  
**Max Barroso:** Tá.  
**Daniely Luz Santos:** tá gente? A gente vai conectar tudo.  
**Max Barroso:** Não, perfeito. Eu lembro que antes da na response foi foi um sacrilégio conseguir todas as variáveis, mas se tu tiver me ajuda bastante. Obrigado.  
**Marina Prevot:** Boa. Então, gente, apresentar aqui isso tudo tá listado aqui já nesse roadmap. A gente só não vai definir porque isso aqui já tá definido. Só tirar essa daqui. Não vai ser customer. Então é esse trabalho da gente mapear tudo que a gente precisa. O que for via evento, a gente implementa como parâmetro tradicional nos eventos que já existem na estrutura da Lon, metadados.  
   
 

### 00:26:52

   
**Marina Prevot:** E aí o que faltar, não for dentro dessa aplicação, por outras aplicações, a gente avalia e vê se vai afirmar alguma coisa, não vai e a gente vem. Só que esse aqui não tem produto de dados porque tem que ser tudo real time. Então é só ver qual a aplicação que faz. Eh, tem uma parte de contratação de módulo transacional, tem um trabalho ainda para ser feito dentro da ferramenta Braz, né, dentro da segment que a gente tem que fazer. Então, só pretender que isso aqui é trabalhoso, tá? E aí as datas que a gente definir para isso vai ser um trabalho aqui em conjunto nosso. Então eu sugiro a gente primeiro mapear quais são os campos e aí a gente consegue ter uma noção melhor de quanto cada time aqui demora para fazer cada coisa, porque sem saber o número de campos e o quanto já existe dentro da LON, acho que fica um pouco difícil de estimar. E se vocês tiverem alguma outra sugestão, eh, eu estou aberto à sugestões. Eu só deixei mapeada aqui pra gente não esquecer que isso aferta a mix panel também, tá? Então, em algum momento a gente vai precisar também adicionar os eventos novos, nos mappings do Mixpaniel, né, desbloquear esses eventos lá dentro do adminelar novos dashboards, eh, com os eventos das esteiras novas.  
   
 

### 00:28:13

   
**Marina Prevot:** Mas isso aqui imagino que é mais pra frente mesmo quando a gente tiver trabalhando com estruturas eh share maior, né, de de gente na esteira  
**Tatiana Nogueira:** Tá. Ô, ô, Marina,  
**Marina Prevot:** nova.  
**Tatiana Nogueira:** esse levantamento dos dados aí que você falou é o que precisar fazer junto com a Aurélio que daí ele pôs os comentários lá na planilha de próximos  
**Marina Prevot:** Au\! A gente a gente vai primeiro resolver o que a gente já tem do relacional.  
**Tatiana Nogueira:** passos. Hum.  
**Marina Prevot:** Aí depois a gente precisa resolver o que a gente tem transacional. É um tema à parte, tá?  
**Tatiana Nogueira:** Tá.  
**Marina Prevot:** Ele é e ele é menos prioritário, sendo muito honesto assim.  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** E é mais porque as pessoas acompanham as esteiras dentro do mix panel e isso vai parar de funcionar quando vocês ligarem tipo 40% e 50% dados ali pelo  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** programa.  
**Tatiana Nogueira:** É porque assim agora eh vai primeiro, antes de eu falar aqui uma dúvida, eh aqui você mapeou de todo mundo, inclusive da Dani, do Max, tá de todo mundo aqui ou tem coisa faltando? Porque aqui eu vi que é marketing, tem outras coisas, né?  
   
 

### 00:29:17

   
**Tatiana Nogueira:** além de marketing. Eh, então não sei se o pessoal montou algum roadmap separado aqui ou se tá tudo centralizado nesse. Essa é uma  
**Marina Prevot:** Eu tô dando a visão de marketing,  
**Tatiana Nogueira:** dúvida.  
**Marina Prevot:** tá? Eh, eu coloquei o mixpanel aqui porque hoje eu sou informalmente a dona do mixpanel,  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** foi mais informal,  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** só por isso que eu coloquei aqui, mas é produto também, tá?  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** Então a galera de produto hoje acompanha, a gente teria que listar esses dashboards e mudar,  
**Tatiana Nogueira:** É,  
**Marina Prevot:** mas de novo é um problema para quando vocês falarem: "Não, agora aon vai funcionar 100%".  
**Tatiana Nogueira:** não, não. Eh, vamos contar com Q3. Então, assim, o que eu ia falar é primeiro assim, a gente precisa ter tudo mapeado aqui. Excelente trabalho aqui que você fez, mas o que mais tem das outras áreas? Tem alguma coisa para fazer? Não tenho visibilidade. Não sei se o Aurélio tem. Então, tipo Dani, Damares,  
**Marina Prevot:** Ja.  
**Tatiana Nogueira:** Max, né, todo mundo aqui.  
   
 

### 00:30:09

   
**Tatiana Nogueira:** Tem mais alguma coisa além dessa lista? Tem. O qu? Então, a gente também fazer um roadmap disso e considerando que em Q3 a gente quer expandir público, eh, beleza, vamos todo mundo trabalhar com Q3 ali.  
**Marina Prevot:** Olha  
**Tatiana Nogueira:** Eh, que que você vai fazer primeiro, Marina, né? Ah, beleza, preciso mapear lá os dados junto com a orelha. Tá bom, vamos fazer isso segunda, terça, entendeu? Eh, e já ia, ah, qual que é o próximo? Quando eu terminar, esse é tal coisa. Já estamos no Discovery, tá redondo. Então, tipo, começar a colocar as coisas para rodarem mesmo e ter as datas de  
**Marina Prevot:** você pergunta só.  
**Tatiana Nogueira:** previsibilidade.  
**Marina Prevot:** Quando você fala Q3, você tá imaginando a esteira funcionando 100% Bom,  
**Tatiana Nogueira:** Não,  
**Marina Prevot:** ou só um teste maior  
**Tatiana Nogueira:** 100% não. Eh, eu até pedi pro Zé pra gente fazer uma estimativa de percentuais de tipo quantos por cento dos leaders de autoecity vão ter na nova esteira em Q2. em Q2 vai ser tipo, sei lá, hoje a gente tá em 3,5%, que é só do perfil ouro.  
   
 

### 00:31:06

   
**Tatiana Nogueira:** Eh, quanto que a gente quer chegar? Quer chegar em, sei lá, com os novos perf perfis em 20, não sei, acho que é muito, tá? Eh, daí ele vai fazer essa estimativa para sem impactar a originação. Agora em Q3, desses 20 aí que eu tô estando, vai para quanto? 50. Eh, ele vai aumentar, mas não vai para 100%, entendeu? foi acho que final de Q3 ele a gente pode começar a pensar em se em aumentar uns percentuais mais relevantes,  
**Marina Prevot:** Tá.  
**Tatiana Nogueira:** mas que vai ser 100% é  
**Marina Prevot:** Então a gente tem que participar porque 20%  
**Tatiana Nogueira:** Q4.  
**Marina Prevot:** já é um share que não dá, imaginá para ficar sem régua relacional. a gente teria que ter o relacional pronto antes de ligar 20%.  
**Tatiana Nogueira:** Não,  
**Marina Prevot:** E aí teria que fazer, tem que levar isso consideração, entendeu,  
**Tatiana Nogueira:** tá.  
**Marina Prevot:** Tati? Então, acho importante quando pensar nesses prazos,  
**Tatiana Nogueira:** Uhum.  
**Marina Prevot:** pensar que certas partes desse roadmap precisam estar prontas para esses marcos e  
**Tatiana Nogueira:** Tá bom. E aí a gente pode se alinhar,  
   
 

### 00:31:59

   
**Marina Prevot:** esse trabalho vai demorar.  
**Tatiana Nogueira:** tá? Uhum.  
**Marina Prevot:** Eh, eu acho que a gente só precisa alinhar melhor essas datas,  
**Tatiana Nogueira:** E a gente pode se alinhar porque  
**Marina Prevot:** porque eu acho que vai demorar mais do que a gente tá imaginando.  
**Tatiana Nogueira:** Uhum. Tá bom. Porque assim, o nosso objetivo é passar, sei lá, um, dois, dois leads para testar que deu certo ali esse novo perfil que a gente trouxe, né? Eh, então dá paraa gente tentar equilibrar com o que é viável ali para não impactar também. essa parte da de comunicação de de CRM, né?  
**Daniely Luz Santos:** Eh, eu queria trazer dois pontos aqui. Eh, primeiro sobre Max, a gente tem inclusive um campo que chama eh, Message de Trigger, que traz qual é o trigger e o e tem o campo do template. Eu mandei aqui o nome da tabela, mas também compartilhei com você o catálogo, porque daí tem a origem também. Se você tipo, ai aqui não tá tudo do jeito que eu quero, tem a origem do dado. Aí você vai lá na tabela trusted e consegue usar tudo. Primeiro isso. E o segundo ponto é, eu fiquei pensando aqui e aí eu é bom que o F tá aqui também para apoiar que é a gente quando tiver 20% eh quando a gente fez a migração da braze para da responses para Brazy, a gente priorizou por régua.  
   
 

### 00:33:22

   
**Daniely Luz Santos:** E aí, não sei se aqui também faz sentido a gente ir entendendo quais são as réguas para quando tiver 20%, quais são as réguas para quando tiver tantos por pra gente ir tipo tendo um backlog, porque a gente não precisa est 100% para quando virar. Aí eu não sei se é uma verdade, mas na minha visão talvez a gente não precise estar 100% para quando virar para 20%, mas a gente tem que estar as principais para 20%. as que tem maior conversão, não sei. Aí eh, a gente tentar fazer igual a gente foi fazendo, tipo, tem esse grupo aqui é fase um, fase dois, fase três, porque senão a gente fica ou bloqueia de um lado ou gera um grupo gigante de coisas que a gente vai ter que fazer. E a chance da gente construir legado nessas coisas que t, né, um alto impacto é grande. Então, acho que a gente poderia pensar aqui numa possibilidade de quebrar em fases na visão conforme avançar em quantos por cento, quanto que a gente teria que ter, quais as regras que são essenciais.  
**Marina Prevot:** A gente marcou por campo, tá? Campo que é essencial, campo que tá em quase todas as réguas, porque faz parte da lógica de C. Já tem ali naquela planilha um um do que que é essencial e do que é só prioritário.  
   
 

### 00:34:39

   
**Marina Prevot:** uma evolução, mas aí não é por régua, é por mesmo.  
**Aurelio Saraiva:** Eh,  
**Felipe Garcia De Oliveira:** Só, só para falar, fila rapidinho, Aurélio, só para responder aqui a Dani. Eh, não vai ser aplicável agora, tá, Dani? Porque diferente da migração que foi feita response para Rise,  
**Aurelio Saraiva:** Eh,  
**Felipe Garcia De Oliveira:** a esteira continuou alimentando ali a plataforma de qualquer forma na CDP. Se a gente perder esses leads que estão chegando, que são leads recentes, pra gente é pior, porque são leads que a gente tem uma maior probabilidade de converter eles e eles são muito importantes para compor a nossa aquisição. Então assim, se vai aumentar para 10, 15, 20, p\*\*\*, whatever, se eu vou ter que priorizar uma régua ou não. Na verdade, todas essas pessoas que estão entrando nessa esteira, eu preciso receber para fingir de comunicação. Então, acho que a gente não vai conseguir priorizar réguas aqui. A gente vai ter que priorizar, na verdade, campos, tá? que aí é o que a Mari já elencou aqui como essencial.  
**Aurelio Saraiva:** Tá? Eh, que que eu ia pedir, tá, gente?  
   
 

### 00:35:35

   
**Aurelio Saraiva:** Eu acho que assim, eh, a gente precisa de uma uma lista completa de todas as comunicações de CRM, sabe? e de transacional, gente, a gente precisa colocar algum prazo aqui, assim, semana que vem a gente tem que ter isso pronto, sabe? Não tô nem falando prazo de de execução, tá? Eu acho que a gente tô falando assim visibilidade de qual que é o tamanho do buraco. Então, a gente precisa arrumar um espaço para ter para ter isso, tá? Em seguida, né? A gente precisa eh estimar, gente, qual quanto que você vai tá pronto. É final de Q2, é na duas semanas depois, na segunda semana de de Q3, tá? a gente precisa ter muito claro e assim acordar as datas e ter que ser priorizado, sabe? Q3, assim, Q2 o rollout, eh, a gente vai fazendo muito experimentação ali, experimentação não, a gente vai inserir vários e cases, tá? adicional na esteira, ou seja, a gente vai expandir o número de usar o percentual, tá? Mas em Q3 a gente vai fazer rollout agressivo, tá gente?  
   
 

### 00:36:39

   
**Aurelio Saraiva:** A gente vai fazer rollout agressivo e e assim, não tô falando de 20%, a gente tá falando de 50% pelo menos, tá? Então, a gente precisa ter essas regras e mapeados os prazos acordados corretamente, porque eh esse rollout vai acontecer e a gente precisa garantir que as datas e a gente tá todo mundo bem sincronizado, tá? Porque é o seguinte, a gente não pode chegar final do ano e tá funcionando a esteira antiga, a esteira antiga precisa ser desligada e para eu conseguir desligar ela, eu preciso começar esse rollout de pelo menos 50% em Q3, tá? Eh, senão assim, a gente dobra toda, toda a operação, a gente vou dobrar todo o tipo de operação, eu vou dobrar todo o trabalho de marketing, eu vou dobrar todos os modelos de políticas, tá? Eh, envolvidos aí dentro da da estrutura, fora todo o custo de eh custo de desenvolvimento em cima de manter infraestruturas aí, tá? Então, só para dar um panorama assim, né? eh para para todo mundo aqui pra gente correr com com a entrega do desse mapeamento que ele é bem crítico, tá? E depois a gente mapear o o os o as datas, sabe?  
   
 

### 00:37:48

   
**Aurelio Saraiva:** Pra gente dizer: "Olha, segunda semana de de Q3, a gente vai ter 100% das réguas configuradas, ou seja, estamos seguros já para começar eh subir essa subir esses percentuais aqui, tá?  
**Felipe Garcia De Oliveira:** transacional. Acho que é OK. A gente precisa mapear agora o relacional. O que que tá faltando aqui? Para mim não tá claro porque acho que já tem o mapeamento.  
**Marina Prevot:** transnacional,  
**Felipe Garcia De Oliveira:** Certo.  
**Marina Prevot:** a gente vai ter que construir eh mapear e só documentar,  
**Felipe Garcia De Oliveira:** Não,  
**Marina Prevot:** né,  
**Felipe Garcia De Oliveira:** transacional.  
**Marina Prevot:** o que que vai tá  
**Felipe Garcia De Oliveira:** Transacional sim. Transacional basicamente é a mesma mesma tarefa que a gente fez o relacional.  
**Marina Prevot:** vindo.  
**Felipe Garcia De Oliveira:** A gente vai ter que fazer o transacional. Isso ainda tá pendente, beleza? Mas e o relacional?  
**Marina Prevot:** Isso o relacional,  
**Felipe Garcia De Oliveira:** Qual que é o ponto de impedimento aqui do relacional?  
**Marina Prevot:** a gente vai ter que criar produto de dado que tá faltando, né? Porque esses produtos de ETL hoje que a gente usa consumi de tabelas que consumiam da funil, não existe mais.  
   
 

### 00:38:42

   
**Marina Prevot:** Então existe, a gente precisa fazer um produto de dados CRM e a gente coloca tudo lá, que eu acho que é o caminho mais adequado, ou fazer reapontamentos, né?  
**Daniely Luz Santos:** Eu  
**Marina Prevot:** Mas a Dani já comentou que é melhor a gente fazer um produto eh único para mandar tudo que for até reverso de CRM que ficar faltando e só um uma reunião de trabalho ali pra gente documentar quais esses campos que vem da longe, onde eles vêm, qual que vai ser o parâmetro, qual que é o evento. É mais um trabalho.  
**Felipe Garcia De Oliveira:** que  
**Daniely Luz Santos:** vejo assim Só trazendo adendo, eh, tem uma parte ali do relacional que a gente poderia est resolvendo, que é o a o que a gente colocou ali, mixpen como uma resolutora, que é o último step que a pessoa passou. Não deveria ser feia aí, não sei se você concorda comigo, mas não deveria ser um produto de dados, deveria ser uma inteligência que a mixpenel, quando a pessoa entra de novo, ela busca no histórico de eventos dela qual foi o último step que ela passou, porque a gente tem esses dados agora vindo em eventos. E aí o que que é o ganho disso? É que ele passa a ser dados eh quentes, né?  
   
 

### 00:39:51

   
**Daniely Luz Santos:** Então a pessoa entrou e aí foi isso que eu falei que a gente conversou com o Max e aí a gente diminui aqui o escopo de data ao mesmo tempo que ganha mais flexibilidade de ser o dado mais quente e a gente mata, só vai ficar com D -1, o que é dado enriquecido creditas, né, pré-aprovado e tal, e tem uma parte ali que não é impactada. Eh, o meu ponto é aqui, eu concordo com tudo que vocês falaram. O meu ponto só sobre a parte que é um produto de dados é eu preciso que o Sérgio definoff, tá gente? sendo bem transparente assim, porque como chegou a COD também, acho que o F tá envolvida na COD de alguma forma também, eh a gente tem aí três e 1 bilhão de linhas que vai fazer uma gestão aí para construir os produtos da COD. E aí, basicamente eu vou colocar com qual é a minha, vou levar como tradeof, qual é a prioridade e eu vou levar no, num slide mesmo. Não sei, Auréli, você tá incluído nesse monográfico,  
**Aurelio Saraiva:** Não pode me incluir aí.  
**Daniely Luz Santos:** mas eu não sou, eu acho.  
**Aurelio Saraiva:** Ah, você quer me convidar pro monográfico que você não tá  
   
 

### 00:41:03

   
**Daniely Luz Santos:** Não,  
**Aurelio Saraiva:** convidado.  
**Daniely Luz Santos:** eu tô perguntando se você já tiver convidado, você já faz lá, levanta a mão, gente. Ó, mas eu vou levar, eu vou não sei se eu vou participar.  
**Aurelio Saraiva:** Qual que é o monográfico de Palir que  
**Daniely Luz Santos:** É da COD, eu não sei,  
**Aurelio Saraiva:** é?  
**Daniely Luz Santos:** eu não fui incluída ainda, não sei se eu vou ser incluída efetivamente nele.  
**Aurelio Saraiva:** Tá,  
**Daniely Luz Santos:** Eh,  
**Aurelio Saraiva:** tem vários aqui, mas tem que dar uma checada. Mas o Thiago tá,  
**Daniely Luz Santos:** hum,  
**Aurelio Saraiva:** né?  
**Daniely Luz Santos:** é, o Thiago vai levar.  
**Aurelio Saraiva:** Tá. Eu vou pedir  
**Daniely Luz Santos:** E aí eu já eu já falei com o Thiago, mas agora eu acho que ficou mais claro também essa questão de tá, se eu se eu obrigatoriamente tem que trazer todos esses dados e aí a gente tá falando de dados de cliente  
**Aurelio Saraiva:** para  
**Daniely Luz Santos:** top, algumas marcações ali que a gente vai ter que pegar da forma como o Mateus faz hoje e reajustar paraa nova arquitetura. Tudo isso que a gente vai ter que fazer.  
   
 

### 00:41:51

   
**Daniely Luz Santos:** Eh, a minha dúvida é qual eu pego, tá? Tô usando bem transparente aqui. Vou levar aqui, ó. Isso aqui barra a expansão. Então, talvez eu deixe um pouco mais paraa frente o COD e venha com vocês para não barrar a expansão. Mas eu vou levar lá e aí eu volto também, porque daí se a gente filtrando até mesmo a gente, eu vou acho que eu vou fazer um trabalho eh para fechar um pouco mais pra gente saber o que que é que tá ficando com produto de dados. Eu vou deixar mandar lá na na nessa planilha, deixar o que que vai ser efetivamente o produto de dados e o que que a gente entende que daria para fazer como um campo calculado ali na o trigger da mixpionel, né? Ela recebe e ela calcula e devolve como um  
**Marina Prevot:** É, a gente só tem que ver se funciona primeiro,  
**Daniely Luz Santos:** evento.  
**Aurelio Saraiva:** É, eu acho  
**Daniely Luz Santos:** É. Não, mas assim, tipo, pensando assim,  
**Marina Prevot:** né?  
**Daniely Luz Santos:** agora no momento zero é isso e aí se não funcionar, mas não é possível que não funcione. A amplitude fazia isso, a gente fazia isso na amplitude no  
   
 

### 00:42:46

   
**Marina Prevot:** Eh, que o Mixper tá com uma perda tá de dados,  
**Daniely Luz Santos:** passado.  
**Marina Prevot:** né, do segment para Mixper tem que entender porque que isso tá acontecendo. Se ele perder na ida e perder na volta, já chegou 70% dos dados.  
**Daniely Luz Santos:** Não,  
**Marina Prevot:** Só a gente ver se isso acontece.  
**Daniely Luz Santos:** mas aí a gente vai falar, é, acho que já pode abrir uma trada ver que não deveria perder nada, assim, na no momento zero já não deveria perder nada, mas aí só alinhando a expectativa aqui e eu não sei quando eu consigo trazer  
**Aurelio Saraiva:** Tá, mas aí, mas ô Dani,  
**Daniely Luz Santos:** dados de fronte nesse cenário.  
**Aurelio Saraiva:** tá, não, beleza. Mas assim, mas ó, Dani, eh, eu acho que assim, e independente da da priorização se a gente vai conseguir ou não, acho que a gente precisa mapear exatamente o que que a gente precisa construir, tá? Precisa ter claro, tá? O que que é isso e qual que é o esforço. A gente tá falando de esforço o quê? De duas semanas, três semanas, um quarto, sabe? Então, a gente precisa ter bem claro, acho que eh é essa falta de da dessa visão aqui, né, que a gente não tá tendo pra gente conseguir até até acertar as datas do rolout.  
   
 

### 00:43:45

   
**Aurelio Saraiva:** Qual que é a data do rolout que eu consigo fazer mais agressivo? Eu não consigo porque a gente não tem visibilidade, né? Então, eh, então assim, a gente precisa fazer esse mapeamento do lado de também e aí a gente depois discute com o Sérgio ali essas priorizações aí também, né?  
**Tatiana Nogueira:** É isso. E aí eu ainda continuo com a dúvida, assim, a Marina mapeou bastante coisa aqui, mas isso é tudo que mais que tem, por exemplo, o nosso pedido aqui que o Lucas vai apresentar rapidinho, acho que não tá nessa lista, né? Ficar com o time da Dania, então é, coitada da Dani, né?  
**Daniely Luz Santos:** Minha vida é triste, gente.  
**Marina Prevot:** Gente,  
**Daniely Luz Santos:** Tá  
**Tatiana Nogueira:** É,  
**Marina Prevot:** a gente a gente pode usar essa própria documentação e não o que tiver faltando.  
**Tatiana Nogueira:** ficou ótimo. Esse essa esse layout que você fez tá ótimo.  
**Daniely Luz Santos:** não.  
**Marina Prevot:** Eh,  
**Tatiana Nogueira:** Acho que talvez seria criar aba dos demais times lá no mesmo layout, colocando o que precisa ser feito e aí depois evoluir colocando isso, as datas, quanto tempo, data, esforço, né, pra gente também ter visibilidade. Então, começamos o trabalho, mas é o que o Aurélio disse, a gente tá muito a cegas aqui do que que precisa ser feito, quando vai ser feito, né?  
   
 

### 00:44:49

   
**Tatiana Nogueira:** Então, eh, a gente precisa desse apoio de vocês para ter visibilidade disso. E aí, Dani, acho que no seu caso tem muito alinhamento de, tipo, pode cair um pratinho, né? Que que eu faço para você conseguir mostrar pra gente ali como que você consegue ajudar a gente? Ups.  
**Daniely Luz Santos:** Eh, eu já fiquei até com uma dúvida aqui, porque olhando a tabela, eh, tem um uma coluna de correlatos a Loan. Tudo que tá correlates a LOA foi criado. Eu posso ignorar aqui, só trazer o que é não LOA.  
**Marina Prevot:** Tem um correlato na na L. A gente vai desavir os eventos que o Aurélio já criou. A gente só precisa pôr o metadado como parâmetro. Isso a gente não fez ainda. E aí tem um esforço de tec,  
**Tatiana Nogueira:** Boa. Então,  
**Marina Prevot:** tá ta? De colocar o parâmetro. Tem um esforço de tec,  
**Tatiana Nogueira:** oi.  
**Marina Prevot:** tá? de colocar o parâmetro como um evento, como um parâmetro do evento.  
**Tatiana Nogueira:** Tá. Eh, beleza. Então, por exemplo, aqui, ó, eh, tô até olhando na estrutura, tá, gente?  
   
 

### 00:45:50

   
**Tatiana Nogueira:** Porque tá isso eu fico confuso. Então, Dani, aqui data translator, beleza? Eh, você vai fazer o seu roadmap ali depois, né, contemplando esse essas questões. Eh, data platform foundation, teria que ter alguma coisa daqui. Data products, producting, eh, data intelligence, deveria ter alguma coisa, não sei. Entendeu  
**Marina Prevot:** Os reportes,  
**Daniely Luz Santos:** Temos muitos nomes,  
**Marina Prevot:** os reportes oficiais,  
**Daniely Luz Santos:** né?  
**Marina Prevot:** eles já foram endereçados,  
**Tatiana Nogueira:** isso?  
**Marina Prevot:** Dan? Reportes oficiis que consumiam a as cores.  
**Daniely Luz Santos:** Desculpa, não  
**Marina Prevot:** A parte de analytics já foi feita de pegar os reportes oficiais e tirar a cora e tabela  
**Daniely Luz Santos:** entendi.  
**Marina Prevot:** nova?  
**Daniely Luz Santos:** Aí é com o pessoal de analíticas, né? A gente já entregou todos os dados, já tá entregue desde abril.  
**Tatiana Nogueira:** Ah, que é o que a gente vai falar agora,  
**Marina Prevot:** Quem que é o Quem que é o respons?  
**Tatiana Nogueira:** né? É o Lucas aqui, o Sato.  
**Marina Prevot:** Ah, tá. Então aí é só ver com ele o que que falta da parte  
   
 

### 00:46:44

   
**Tatiana Nogueira:** Isso daí foi esse que foi o que eu falei no começo que deu problema de comunicação,  
**Marina Prevot:** dele.  
**Daniely Luz Santos:** Mas o Mateus também precisa atuar, tá?  
**Tatiana Nogueira:** né?  
**Daniely Luz Santos:** Ô Mari, para refletir lá no de vocês, Mateus também precisa atuar.  
**Marina Prevot:** Você já sinalizaram que aselas prontas?  
**Daniely Luz Santos:** A gente já sinalizou na última reunião que a gente teve com todo mundo, já tinha trago que já tinha as tabelas com a esquima, mas eh também posso mandar aqui para você os nomes e aí você compartilha com eles. Yeah.  
**Marina Prevot:** Tá, eu vou pegar então, fico com responsabilidade aqui com o Mateusar o roadmap dele para ajustar os reportes deles dele no assistamento. M.  
**Tatiana Nogueira:** Tá. E aí o Max não precisa. Max da Maris entendo que não precisam fazer nenhum roadmap porque e nem Felipe porque já tá Não, o Felipe, né? Mas o time do Felipe aqui, time da Maris, do Max.  
**Daniely Luz Santos:** Max tem que levantar os eventos,  
**Tatiana Nogueira:** Eh, tá,  
**Daniely Luz Santos:** né?  
**Max Barroso:** Isso.  
**Daniely Luz Santos:** Transacional. M.  
**Tatiana Nogueira:** mas no roadmap da Marina eu vi que tinha algumas coisas lá de  
**Marina Prevot:** É,  
   
 

### 00:47:38

   
**Tatiana Nogueira:** Não,  
**Marina Prevot:** o meu roadmap já CRM, tá?  
**Max Barroso:** Iso.  
**Marina Prevot:** O que eles precisam é fazer a parte operacional de levantar os campos pra gente continuar.  
**Tatiana Nogueira:** é, tá bom.  
**Marina Prevot:** M.  
**Tatiana Nogueira:** Beleza? Então, acho que é mais o seu, Dani, talvez teu roadmap aqui, você puder ajudar a gente, né, alinhar essas datas e Marina evoluir aqui junto com o Marx, né, também para eh por as datas, mas acho que do de vocês já dá para evoluir em algumas frentes também, já começar a tocar ali, né, evoluir nelas. Boa. Eh, mais algum ponto aqui, gente, senão eu vou abrir pro Zé, é o Lucas, tá? a gente chama ele dizer para ele mostrar a Dani o que que a gente mapeou aqui de de  
**Lucas Satiro:** Então,  
**Daniely Luz Santos:** Eu  
**Lucas Satiro:** eu tava me perguntando se vai dar tempo,  
**Tatiana Nogueira:** dados.  
**Lucas Satiro:** porque é bastante coisa.  
**Tatiana Nogueira:** Tá bom.  
**Lucas Satiro:** Eh, nesses 9 minutinhos,  
**Tatiana Nogueira:** Aí você pode fazer um resumo e aí a gente marca no impor com a Dani de  
**Lucas Satiro:** acho.  
**Tatiana Nogueira:** repente.  
**Daniely Luz Santos:** não tenho mais agenda no importa, não tá gente?  
   
 

### 00:48:31

   
**Lucas Satiro:** É,  
**Tatiana Nogueira:** Como não.  
**Daniely Luz Santos:** Eu tenho dois dias de racatom,  
**Lucas Satiro:** então  
**Daniely Luz Santos:** então eh o resto dos dias já foram  
**Tatiana Nogueira:** Ah, tá bom. Ah, beleza.  
**Daniely Luz Santos:** embora.  
**Lucas Satiro:** eu eu acho que aqui, eu não sei se amanhã a gente tem meia horinha para se juntar. Eu acho que em meia hora a gente mata e também dá ideias a mais aqui, porque é legal ter a visão de todo mundo até do que que a gente tem que colocar mais, como sabe?  
**Tatiana Nogueira:** Tá bom. Você puxa,  
**Lucas Satiro:** Eu acho que seria legal isso.  
**Tatiana Nogueira:** Zé,  
**Lucas Satiro:** Puxa,  
**Tatiana Nogueira:** então acho que vale  
**Daniely Luz Santos:** Mas você você quer pux vocês querem mostrar aqui o que que vocês já fizeram?  
**Lucas Satiro:** puxa.  
**Daniely Luz Santos:** Porque tem 8 minutos aí só pra gente  
**Lucas Satiro:** Ah,  
**Tatiana Nogueira:** nesses poucos minutinhos. Acho isso,  
**Daniely Luz Santos:** ver.  
**Lucas Satiro:** boa.  
**Tatiana Nogueira:** só para dar uma visão geral do que que a gente precisa. Eh, do que que a gente pensou, mas daí a gente coloca aí, Zé. Quer que eu ponha?  
**Lucas Satiro:** Coloca, coloca aqui.  
   
 

### 00:49:11

   
**Lucas Satiro:** Eh, gente, eu tô com a câmera desligada porque eu virei o, eu ia falar smurfy, mas smurf não é roxo, né?  
**Tatiana Nogueira:** Rosa.  
**Lucas Satiro:** Eu virei o bar, então acabou ficando um pouco estranho e eu dei uma desligada aqui. Mas passando rápido no que que a gente tava pensando, tá? Aqui é aquela visão que a gente conversou na última reunião com uma quebra de steps maiores ali e os substeps em si. Então, teria a visão, deixa só eu anotar aqui, teria a visão que a gente já tem hoje com alguns pontos a mais que seria esse escolha de oferta, login no OTP e a o ponto de dados, onde iniciou a colocar os dados e aí teria uma dimensão de substeps em si pra gente entender o que que tá acontecendo ali dentro. Então, nessa parte de escolha de proposta, se, por exemplo, ele clicou, onde ele clicou e se ele chegou a falar alguma coisa, por exemplo, aqui, eh, e aí também tem no ponto de, por exemplo, no iniciou os dados, aí seriam as quebras, se iniciou e colocou o Eig e a CNH, se iniciou e enviou as fotos. Então são quebras pra gente entender se ali dentro da experiência, e aí considerando as telas aqui, a gente levou em consideração o que que seriam as telas de eh que o cliente vai vendo, o que que tá acontecendo ali dentro e se se ele seguiu pela experiência ou não.  
   
 

### 00:50:35

   
**Lucas Satiro:** Aqui no cantinho a gente colocou algumas informações que seriam legais a gente ter. E aí nesse primeiro momento a gente pensou muito no no primeiro milestone, mas é óbvio, teria que expandir, né? E aí aqui teria interação com o front seria se o cliente ele ele falou com a gente pelo WhatsApp, se ele falou, se ele seguiu pela tela ou se ele falou num chat. Dimensão do front seria onde clicou e afins. E aí a gente se foi a se foi uma boa. Pode pode perguntar aí a não.  
**Aurelio Saraiva:** quiser terminar  
**Lucas Satiro:** Eh, era esse aqui é a ideia geral.  
**Aurelio Saraiva:** aí.  
**Lucas Satiro:** E aí aqui do lado a gente fez como se fosse um stress teste aqui, só para dar uma olhada se respondia as nossas perguntas e como em tese deveria aparecer, mas eu posso mostrar depois.  
**Aurelio Saraiva:** Tá bom. Eh, eu acho que aqui eh alguns pontos, tá? Eh, alguns alguns eventos, algumas coisas que você tá colocando aqui, eh, para mim não deveria ser uma informação de frontend, tá? Então, é importante a gente fazer essa reflexão. Por exemplo, assinou, né? Para mim, tanto que faz seu cliente assinou, sabe?  
   
 

### 00:51:39

   
**Aurelio Saraiva:** Eu vou mandar um evento transacional que responde essa essa informação, né? Eh, por quê? Porque nem sempre na tela eu vou ter a opção de assinar. Eu posso ter assinatura que é fora da plataforma ou dentro da plataforma. Então o local mais correto é é ultra racional, tá? Então não interação de frontend eh pasta eh pasta aprovada, assim, esse conceito também não ele não existe mais na nova esteira também, tá? Então assim, existe um conjunto de step, né?  
**Lucas Satiro:** Вот.  
**Aurelio Saraiva:** Beleza? Você pode agrupar se quiser do conceito de pasta pasta aprovada, né? Mas a gente não tem mais esse conceito de pasta aprovada ali, né? E mesmo se tivesse, ele acontece no no transacional, né? E não no frontend. Então só só trazendo alguns pontos aqui para para ver, porque nem tudo é evento de frontend, tá? E aí a gente tem que mesclar as coisas que são o que que é frontend e que é backend,  
**Lucas Satiro:** Sim, concordo. Aqui foi mais uma visão geral que a gente deu de como a gente gostaria de ter essas informações,  
   
 

### 00:52:32

   
**Aurelio Saraiva:** tá?  
**Lucas Satiro:** tá? Só paraa gente conseguir aí respondendo aquela dúvida que o Esperanzinho tava tendo de OK,  
**Aurelio Saraiva:** Não,  
**Lucas Satiro:** aonde o cliente tá parando e como a gente tá gerando conhecimento dado aonde ele parou e aonde ele tá Ne.  
**Aurelio Saraiva:** perfeito.  
**Daniely Luz Santos:** Eh, eu ia propor, acho que alinhadíssimo aqui com o ponto que o Aurélio trouxe e eu fiquei pensando que talvez eh se não varia É a pena tentar gerar uma tabela com essas informações, primeiro olhando pros dados hoje que vem da LOAN, que tá lá na a Luan V1, que é Luan Application V1, porque eu entendo que muitos deles têm ali e aí a gente conseguir saber filtrar o que que seria eventos de fronte efetivamente,  
**Lucas Satiro:** M.  
**Daniely Luz Santos:** que aí vocês sentem falta ali, porque é um ponto importante que é eh a gente falou várias vezes dos eventos aqui E os eventos que vão chegar na segment, uma parte também é eventos da LAN. Então eu vou trazer duplicado, tipo, se eu trouxer e aí eu posso estar falando besteira aqui,  
**Lucas Satiro:** Sim.  
**Daniely Luz Santos:** o Renan e o Aurélio me contradigam, mas vou trazer uma é o mesmo, é o mesmo evento tipo que tá gerando lá para marketing.  
   
 

### 00:53:51

   
**Daniely Luz Santos:** É o evento que eu vou receber, é a informação que eu recebo hoje na tabela. Então, talvez vale dar uma analisada e para vocês, tipo, quando a gente olha esses eventos, o que que vocês sentem falta que não tem na Low Application V0 V1?  
**Lucas Satiro:** Pô,  
**Daniely Luz Santos:** Desculpa.  
**Lucas Satiro:** eu acho, eu acho que aqui e e até responder nesse ponto, tá? Eh, hoje a gente já tem o olhar da visão geral e aí a a V1 que vocês entregaram, eles já entregam isso, que é essa visão eh de etapas maiores ali. E esse é o a gente já consegue. Então, aprovação, como a gente tava falando aqui, se o lead ele é PQ, se o lead PQ, se ele é aprovado em, opa, se ele é aprovado, eh, se ele é aprovado em crédito, se ele fechou passe, isso, se ele assinou, isso não é um problema hoje, isso a gente consegue ter e até com a V1 que você passou. O ponto aqui é mais essas questões do front em si, tá? Então, no fronte hoje a gente hoje, por falta de dados, a gente não consegue ver se o cliente, por exemplo, ele quando ele escolheu a oferta, se ele escolheu a oferta ou não.  
   
 

### 00:55:03

   
**Lucas Satiro:** A gente só sabe que tá ali eh disponível para ele a oferta. E também a gente não sabe se ele chegou a clicar, por exemplo, em algum ponto da oferta, se ele chegou a brincar e desistiu no meio do caminho. Isso a gente não sabe. Esse é o esse é um dos pontos em que a gente precisa entender. Eh, eu acho que aqui eu acho que só para explicar para vocês, porque eu não sei se enquanto eu tava explicando ficou muito claro. Eu entendo esse ponto, tá? Tem coisas que vocês já passaram pra gente e e já tá certo isso. A questão aqui que a gente tentou mostrar é mais como a gente quer olhar os dados e o que que estaria faltando, que seria principalmente esses pontos do fronte, tá? Eu não.  
**Aurelio Saraiva:** Tá, vou vou ficar rapidinho, ô Renato. Eh, mas ô louco, eu acho que aqui eu concordo com esse ponto da Dani, tá? Eu acho que vocês têm que olhar ali para long, tá? Para pras tabelas que já tem, construir as visões que vocês querem, tá? Com base nos dados que estão ali, tá? E aí, à medida que vocês vão construindo, vocês vão sinalizando pra gente: "Olha isso, esse tipo de informação eu não tô conseguindo pegar. Isso é uma informação que deveria tá vindo transacional ou deveria estar vindo do fronte".  
   
 

### 00:56:11

   
**Aurelio Saraiva:** Tá?  
**Lucas Satiro:** Desculpa,  
**Aurelio Saraiva:** Aí a gente discute junto.  
**Lucas Satiro:** eu acho que aqui acho que aqui eu não tô entendendo muito bem por causa dos do seguinte,  
**Aurelio Saraiva:** É.  
**Lucas Satiro:** tá? Hoje eu já tenho essa visão que vocês falaram, eh, eu já tenho, tá? E aí o o que eu tô falando aqui é que eu não consigo gerar esse conhecimento de  
**Aurelio Saraiva:** Угуm.  
**Lucas Satiro:** o que que a pessoa está fazendo na experiência. Eu consigo entender onde ela tá e isso pra gente a gente já tem, mas eu não consigo entender o por que ela saiu da experiência. Eu não tô entendendo. Eu acho que aqui eu não tô entendendo muito bem o ponto que vocês estão tentando trazer para mim de construir dentro da da dentro da tabela que vocês disponibilizaram, tá? Porque eu entendo que a tabela que vocês disponibilizaram, eles não vai dar essa informação de aonde o cliente, o que que o cliente fez na tela, que é um dos pontos que hoje a gente tem dúvida,  
**Aurelio Saraiva:** Não, e eu eu entendo, mas é que assim, é que se for analisar por esse lado que você tá trazendo aí,  
**Lucas Satiro:** tá?  
**Aurelio Saraiva:** tá? Eh, do mesmo jeito, a o mapeamento de dimensões que você está trazendo, ele também não responde esse ponto aí.  
   
 

### 00:57:12

   
**Aurelio Saraiva:** Tá? Por quê? Tá. Aprovação. Aprovação é um negócio que ocorre no backend. Não tem nada a ver com experiência do cliente. Eu não, para mim tanto faz se o cliente mover o mouse pra direita ou mouse pra esquerda. A aprovação ocorre uma política em background, tá?  
**Lucas Satiro:** Не.  
**Aurelio Saraiva:** Quando, por exemplo, olha para ass a assinatura, né? Assinatura e assinatura é aquele que sign lá, você não consegue saber se a pessoa ah enviou três vezes o token lá pro e-mail e só na quinta vez ela tentou enviar, né? E conseguiu, né? Então assim, acho que a gente tá eh eh tem coisas que estão misturadas aqui, tá?  
**Lucas Satiro:** Boa,  
**Aurelio Saraiva:** Uma coisa é você saber o que que o que que acontece.  
**Lucas Satiro:** Tá.  
**Aurelio Saraiva:** Eu ali assim na etapa de documentoscopia,  
**Lucas Satiro:** Boa.  
**Aurelio Saraiva:** a pessoa começou a documentoscopia e levou eh 10 minutos na tela,  
**Lucas Satiro:** Entendi.  
**Aurelio Saraiva:** mexeu o mouse várias vezes, clicou no botão, clicou no botão C, né?  
   
 

### 00:57:59

   
**Aurelio Saraiva:** E beleza, essa é uma dimensão que você quer saber. Mas quando a gente olha essas dimensões que você trouxe aqui, tem várias delas se misturam, coisas de experiência frontend com coisas de transacional,  
**Lucas Satiro:** Legal.  
**Aurelio Saraiva:** tá?  
**Lucas Satiro:** Eh, aqui eu acho que só tentando explicar também. Agora entendi o que você quis dizer. realmente eh, o ponto da aprovação acaba não encostando no cliente, porque o cliente ele nem vai ver isso.  
**Aurelio Saraiva:** Sim. É, é lig também não.  
**Lucas Satiro:** A questão é que aqui a ele ele nem vai saber.  
**Aurelio Saraiva:** E eligibilidade também não. escolha da oferta também não sabe  
**Lucas Satiro:** Agora, qual que é o ponto aqui em analytics, por fora, a gente vai acabar olhando o que que tá acontecendo com esse cliente etapa após etapa. Então, por exemplo, aprovação, o cliente nem vai ver que ele passou para aprovação, ele já vai ver a escolha da oferta. Mas eu preciso entender que o cliente ele olhou a oferta. Por quê? Hoje a gente, com base nos dados em que a gente sabe que a gente conseguiu pegar, a gente sabe que a maioria dos clientes nem olham a oferta. Isso não é uma certeza.  
   
 

### 00:58:52

   
**Lucas Satiro:** Então eu preciso entender, ok, ele foi aprovado, mas ele olhou essa oferta e eu preciso ter uma maneira de juntar esses dois dados, por mais que sejam em ambientes diferentes. Eu entendo o que você tá falando, eh, de, cara, são coisas diferentes e o cliente nem olha. Mas o ponto aqui é que a gente em analytics precisa saber se esse cliente ele passou por esse caminho e passando por esse caminho se eh o que que aconteceu ali que não se foi uma desistência dele ou se foi uma política nossa no meio do caminho, entendeu? Essa daqui seria a visão analíticas, não é? que o cliente vai  
**Aurelio Saraiva:** Sim. Não, mas é, mas é que aí você precisa de um PV view,  
**Lucas Satiro:** olhar.  
**Renan Santos:** Pronto.  
**Aurelio Saraiva:** tá? Eh, nesse caso, tá? Você quer um PV view sobre aquela aquela tela.  
**Renan Santos:** Talvez não seja só o PV viw ali. Mas assim, ó para balizar aqui, então, que a gente entendeu, o, essa tabela aí não é necessariamente evento de frontend, são os eventos que Analytics precisa ter, seja ele do back, seja do front,  
**Lucas Satiro:** Exatamente.  
**Renan Santos:** é o que o Lucas mapeou.  
   
 

### 00:59:46

   
**Renan Santos:** Eh, e tá, o que assim, por causa da multicanalidade que a Curel trouxe ali numa das partes que ele falou, tá? Não acha ideal a gente pegar evento de front, literalmente view, view de tela, porque quando for no WhatsApp a gente não vai ter view, quando for no outro canal talvez não tenha view, então não é o ideal paraa visão de analytics. Eh, a maioria dessas coisas a gente consegue pegar do back end, tá? Ou simular pelo menos de alguma forma no backend. Então, iniciou RG, CNH, a gente tem um processo no backend que eu a gente chama de intenção, né? Intenção de biometria, intenção de documentoscopia. Isso só é gerado quando o cliente acessa a tela, quando o cliente inicia o processo de fato. Isso aí já é um indicativo back end que você pode usar para saber que o usuário eh não, vou tentar tirar o termo viu a tela, tá? Mas ele iniciou o processo, porque o ver a tela para um canal faz sentido,  
**Lucas Satiro:** Ja.  
**Renan Santos:** para outro tal para não. Ele iniciou o processo. Quando ele finaliza o enviou RG, finalização. Aí você tem o step da Lap, que é step completificar, que é o que eu mandei aqui, tá?  
   
 

### 01:00:43

   
**Renan Santos:** A LAP hoje ela tem o dado de a que uma step tá disponível. que é o pending que a gente coloca, ela tá pendente, mas não que foi iniciado, a gente não tem um step iniciado. Talvez, Aurélio, criaram um step goingo alguma coisa do tipo, sabe? para pros status paraas steps da lap de ongoing que a gente atualiza nesses cenários aqui. Aí pode ser a atualização do frontal,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** mas ficaria tudo na lápida aí ou ele pegar de dados derivados, né, que não estão na lápis, que seria o iniciou documentoscopia, é um evento externo que não tá na LAP, não vai ser gravado na LP, que pode ser usado para analíticos, que é o evento de, não sei se tem evento, tá, mas seria a intenção de biometria. Se ela emitir um evento, esse evento pode ser usado para confirmar escolha da oferta. A gente tem a escolha da oferta, a gente tem a própria LAP, mas dá para você ver que o usuário acessou a tela de oferta porque ele vai fazer uma requisição. Então, foi feita uma uma simulação, né? Uma vez que eu faço uma simulação, eu posso emitir um evento de simulação backend, eu consigo saber que ocorreu.  
   
 

### 01:01:41

   
**Renan Santos:** Então, acho que deveria ser esse o caminho para todos ali, tá? A gente olhar o que que acontece no backend para esse backend sinalizar que foi iniciada eh alguma coisa  
**Aurelio Saraiva:** Mhm.  
**Renan Santos:** ali, eh, para você ter esse dado, tá? Se você, porque dado de front end, cara, não é confiável, não é que não é confiável, tá? A pessoa pode ou não iniciar no fronte, pode ser que o quem fez foi o pessoa do comercial para essa pessoa que não é uma ideia agora, mas pode acontecer ainda mesmo na esteira nova, tal, alguém no comercial foi lá,  
**Lucas Satiro:** Угу.  
**Renan Santos:** imputou direto campo em algum lugar. Então esses eventos se perdem se você ficar olhando só pro front, sabe?  
**Aurelio Saraiva:** Tá gente,  
**Renan Santos:** E tirando a questão de  
**Aurelio Saraiva:** eu preciso sair. Desculpa Renan, rapidinho.  
**Renan Santos:** candidat,  
**Aurelio Saraiva:** Eu preciso sair, tá gente? Depois eu pego o call aqui com o restante, tá? R. Valeu, gente.  
**Renan Santos:** beleza?  
**Daniely Luz Santos:** Eu também preciso ir,  
**Renan Santos:** Hum.  
**Daniely Luz Santos:** gente. Mas só Lucas,  
   
 

### 01:02:25

   
**Leonardo Sciola:** M.  
**Daniely Luz Santos:** eh, Marina, a gente vai levar esses eventos para mi da para mixpionel, né?  
**Marina Prevot:** Vamos. Só tem que fazer o processo, né?  
**Daniely Luz Santos:** Acho que aí, Lucas, talvez você fazer um teste assim que os eventos estiver disponíveis lá, porque daí acho que vai ajudar você entender ali, tentar gerar o dashboard que você quer com os eventos e aí você consegue passar pra gente qual é a lista melhor dos eventos. Gente,  
**Lucas Satiro:** com base no mixpel,  
**Daniely Luz Santos:** eu preciso também ir, eh, porque daí lá tem os eventos que vão chegar mesmo,  
**Lucas Satiro:** né?  
**Daniely Luz Santos:** senão você vai receber um monte de coisa que não faz sentido para  
**Marina Prevot:** Vai sair. Eu tenho ponto, tá, Lucas?  
**Daniely Luz Santos:** você.  
**Lucas Satiro:** Tá.  
**Marina Prevot:** Lá no mixel você tem que fazer ou funil com fronte ou funil com back. Você tem misturaris vai dar. Então você faz análises separadas por você quiser.  
**Daniely Luz Santos:** Daria fazer duas visualizações, né, gente? Eu preciso ir lá também. Beijo, beijo. Tchau, tchau.  
**Marina Prevot:** Ой,  
**Lucas Satiro:** Bom, gente,  
   
 

### 01:03:20

   
**Marina Prevot:** Ча.  
**Lucas Satiro:** eu acho que é acho que é isso. Então a gente vai continuando aqui  
**Renan Santos:** Bom, depois a gente pode falar melhor, Lucas,  
**Lucas Satiro:** falando  
**Renan Santos:** dessa questão de dados backend ali. Vamos pegar esse cada um dos do informações que você precisa e ver o que que tem hoje no back. Se a  
**Lucas Satiro:** back end, assim, e, eu acho que backend não é um problema, tá?  
**Renan Santos:** gente  
**Lucas Satiro:** Isso a gente consegue pegar e a gente pega. O problema mesmo é que a gente não tem a mínima ideia do que que o cliente tá fazendo ali no meio do caminho. E esse é um ponto que o Esperanzini ele vai tocar e ele vai ficar tocando, não adianta, sabe?  
**Renan Santos:** Ah, sim.  
**Lucas Satiro:** Porque a experiência em si,  
**Renan Santos:** Mas  
**Lucas Satiro:** em si, a gente não consegue captar e a experiência do aloserviço é o principal,  
**Renan Santos:** ô, mas aí eu concordo com Aurorélio,  
**Lucas Satiro:** né?  
**Renan Santos:** tá? O detalhe do que que a pessoa ficou fazendo,  
**Lucas Satiro:** Eu  
**Renan Santos:** quantas vezes ela clicou no botão, quantas simulações ela fez para chegar no resultado. Não faz sentido, cara.  
**Lucas Satiro:** não acho, eu não acho nem que é isso.  
   
 

### 01:04:13

   
**Lucas Satiro:** Eu acho que é a questão de se clicou ou não.  
**Renan Santos:** Cara,  
**Lucas Satiro:** E eu não sei, é que aqui, por exemplo,  
**Renan Santos:** é que você quer saber, por exemplo,  
**Lucas Satiro:** eh,  
**Renan Santos:** se a pessoa interagiu na tela de oferta para saber se ela teve  
**Lucas Satiro:** isso, exato. Antes, antes, antes, ela, ela continuou, ela selecionou a tela de oferta.  
**Renan Santos:** pouco.  
**Lucas Satiro:** Legal. Eh, se ela não selecionar, ela chegou a encostar em algum lugar ali, brincar um pouco slider, alguma coisa  
**Renan Santos:** Isso aí a etapa que eu falei, cara, Lápis, talvez ter um ongoing, que é o processo iniciado,  
**Lucas Satiro:** parecida.  
**Renan Santos:** já levaria isso pra própria estrutura da LAP. Aí você teria para qualquer componente, qualquer etapa ali de tela que o cliente vê, você poderia ter isso, sabe? Tipo, se alguém viu tal tela, a gente pode associar isso com o evento de back na lapis, sabe? Tipo, renderizei o componente,  
**Lucas Satiro:** Bora.  
**Renan Santos:** sempre que eu renderizei o componente, eu posso atualizar a lápis e falar: "Ó, ongo usuário caiu na tela aqui". E só depois vai pro competited.  
   
 

### 01:04:59

   
**Lucas Satiro:** Угу.  
**Renan Santos:** Não sei se é o melhor caminho, tá? Mas é uma possibilidade. Outra possibilidade é já pegar eventos backend que a gente tem hoje. Quando eu faço uma simulação, o back end gera essa simulação. Essa simulação pode ter um evento. Esse evento você pode usar lá. Esse evento vai para uma base de eventos, imagino, né, que a gente tem ali unificada. Você pode usar esse evento de, ó, evento de simulação de oferta. Acho que tem até o filtro dessa simulação quando é, pelo menos no na anterior tinha, tá? Quando a simulação era feit, acho que não vai ter na nova, tá? Tinha na antiga nova, mas dá para fazer. Se era feita pelo pelo para alguém do comercial no MDO, né, no caso lá, ou aquceria no backoffice, ou se foi feito pelo cliente em tela, você conseguiria ter essa diferença do evento na terra antiga. Isso indica para você que o usuário tá em tela. Só que por que que o evento é melhor, cara? Porque se for o comercial fazendo, você sabe que o aquela etapa foi iniciada, alguém simulou para aquele cliente. Se for o cliente em tela, você sabe, se você tiver marcação ainda, né, se foi tela ou não, você consegue até eh especificar melhor na análise que você vai fazer.  
   
 

### 01:06:02

   
**Renan Santos:** Eh, isso se repete para quase todas as etapas. Documentoscopia vai ter isso, geometria vai ter isso. Eh, aí tem duas etapas que são mais estáticas, eh, que é o que é o imputar dados, né, que é o Pix e o dados adicionais. Esses talvez não tenha um iniciar, sabe? tipo um status de início ali, aí teria que ser realmente o view da tela, tipo o usuário acessor, porque ele não faz requisições, ele é um,  
**Lucas Satiro:** M.  
**Renan Santos:** ele só vai salvar na hora de dele clicar mesmo. Você só tem um complet, você não tinha um, não tem nenhum go nesse caso, são os únicos dois ali. Eh, e aí contrato volta o mesmo padrão. Contrato você consegue ter a intenção do contrato, você consegue ter o que você tá chamando de pasta. Ali a gente tem uma etapa de formalization análisis, por exemplo, que tá no no na lap já, que ela meio que supre essa tua visão de pasta completa.  
**Lucas Satiro:** Sim, sim.  
**Renan Santos:** Eh,  
**Lucas Satiro:** Eu eu utilizei pasta pasta completa aqui unicamente porque é o que a gente já conhece.  
**Renan Santos:** quando é 14. Isso, exato, exatamente.  
**Lucas Satiro:** Fica fácil.  
**Renan Santos:** Mas aí, se você falar pasta completa pro Sev, pra parte técnica, realmente a gente vai falar que não tem, porque não existe fisicamente uma etapa de pasta completa, mas o pasta completa é cliente subiu todos os dados.  
   
 

### 01:07:08

   
**Renan Santos:** Hoje aí é um problema de time, né? Hoje é uma sequência ali, né?  
**Lucas Satiro:** Bo  
**Renan Santos:** Quando eu sumo todos os dados, eu rodo formalization eh no customer formalization analis. Isso aí você teoricamente tua pasta completa. No futuro, como a experiência hoje é modular, tá nova, cara, pode ser que eles troquem, pode ser que eles decidam colocar o exemplo que o pessoal dá sempre, ah, eu posso querer jogar o contrato lá pro início da etapa. Então, você vai ter um contrato, para ter um contrato, talvez você tenha que ter um formalization análisis antes de uma etapa completa. Então, esse que é o problema de associar essa visão de pasta, sabe? eh,  
**Lucas Satiro:** Boa.  
**Renan Santos:** sem elas sem elas existir de fato. Mas aí é assunto para pro outro momento. No geral,  
**Lucas Satiro:** Угу.  
**Renan Santos:** todos maioria deles você conseguiria ter uma visão hoje já de backend para saber se foi iniciado ou não foi iniciado, com exceção ali de dados adicionais, que é dados estáticos e pics, que começa estático, né? Tem que esperar a pessoa preencher. Então você não sabe antes dela preencher que foi feita a requisição, mas você sabe se ela preencheu, aí é quase o competited, né?  
   
 

### 01:08:02

   
**Lucas Satiro:** Mas aí,  
**Renan Santos:** Que tem a validação da letrinha e tal.  
**Lucas Satiro:** mas aí teria que adicionar esses dados na lap também pra gente conseguir olhar eles. Eles não estão hoje lá, né?  
**Renan Santos:** O dados adicionais, tá? Ele não tá o dado lá, mas você tem a step,  
**Lucas Satiro:** tá que a pessoa pode,  
**Renan Santos:** ele é uma etapa.  
**Lucas Satiro:** né?  
**Renan Santos:** É, é, mas ele é uma etapa.  
**Lucas Satiro:** Então,  
**Renan Santos:** Você tem o pending dela ali e tem o completando a pessoa completa essa etapa,  
**Lucas Satiro:** aqui sim  
**Renan Santos:** você não tem o intermediário, né, de que a pessoa viu a tela, que seria o que eu tô chamando ali de um.  
**Lucas Satiro:** ou  
**Renan Santos:** Eh, mas aí a gente pode ver para criar, cara.  
**Lucas Satiro:** sim.  
**Renan Santos:** Eh, não sei se o pessoal é catastro sugestão. Pensei na hora aqui, tipo, de ter, não sei se vale a pena ter na estrutura da lápida. ou se o melhor é realmente pegar outros eventos do backend para você ter isso mais direcionado, sabe? Que é opcional, mas acho que enfim, já dá para ter uma visão um pouco melhor. Dados adicionais e pips, cara, nem é tão importante, tá?  
   
 

### 01:08:47

   
**Renan Santos:** O pessoal vai se apegar mais lá com documentos mesmo e oferta. Acho que são os principais ali, né, que eles vão querer saber o funil.  
**Lucas Satiro:** É, sim,  
**Renan Santos:** Eh,  
**Lucas Satiro:** sim.  
**Renan Santos:** e acho que outros documentos depois, né,  
**Lucas Satiro:** É isso aí,  
**Renan Santos:** que vai ter que daí vai cair no mesmo problema lá porque são mais  
**Lucas Satiro:** não é? Eu acho que assim,  
**Renan Santos:** estátuos.  
**Lucas Satiro:** se a gente conseguisse ver na escolha da oferta dessa pessoa, ela só saiu depois de clicar ou brincar ou ela se ela chegou primeiro, se ela chegou a ver a a oferta, se ela e se ela aquele que não seguiu, se ele mexeu em alguma coisa da tela, eu acho que já seria também uma boa, sabe? Mas eu acho que aqui a gente tem que conversar um pouco mais também. Acho que maturar um pouco a ideia, ver os dados do mixpanel lá também e entender aqui o que que a gente pode fazer pro back end, o que que só seria pro front end.  
**Renan Santos:** Boa. Fechou. Mas é, mas eu ainda mantenho ele, cara. Eu não pegaria evento direto do front, tá? Não vai funcionar a longo prazo.  
   
 

### 01:09:44

   
**Lucas Satiro:** Tá bom boa.  
**Renan Santos:** Tem que ter algum passar pelo backend de uma de forma que todo canal passe pelo  
**Lucas Satiro:** Tranquilo.  
**Renan Santos:** mesmo pela mesma etapa ali, sabe? Pelo mesmo processo. Tipo, esse evento exista para qualquer canal que for iniciar uma oferta, simular uma oferta, o mesmo evento exista. Acho que esse isso que é  
**Lucas Satiro:** Aí a gente teria teria que fazer essas regrinhas,  
**Renan Santos:** importante  
**Lucas Satiro:** né, de ah, o que que é o que que a gente vai considerar que a pessoa viu, o que que a gente vai considerar que a pessoa passou pro X etap,  
**Renan Santos:** isso. Ou ou ou a gente faz com regras eh do que já acontece hoje,  
**Lucas Satiro:** né?  
**Renan Santos:** né, tipo de seleção eh oferta simulada, coisas do tipo, ou a gente joga eh cria essa estrutura de início ali, né, de steps mais granulares na láp. Hoje a láp é pending e complete. Resumindo bastante, né? É o que ela tem. Ela não tem nada intermediário,  
**Lucas Satiro:** Pronto,  
**Renan Santos:** então talvez a gente teria que colocar status intermediários ali na lap para você conseguir ver isso só na lap. Mas hoje pela estrutura que tem aqui,  
**Lucas Satiro:** entendi.  
**Renan Santos:** não daria mesmo.  
**Lucas Satiro:** Tá, valeu, Renan. Acho que é isso,  
**Renan Santos:** Valeu.  
**Lucas Satiro:** então, cara.  
**Renan Santos:** Valeu.  
**Lucas Satiro:** Obrigado.  
**Renan Santos:** Mais.  
   
 

### A transcrição foi encerrada após 01:10:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr