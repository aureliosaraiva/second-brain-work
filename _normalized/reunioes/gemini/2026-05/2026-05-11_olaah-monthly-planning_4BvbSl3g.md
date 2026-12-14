---
title: "[OLAAH] Monthly Planning"
date: 2026-05-11
datetime_madrid: "2026-05-11 20:18"
datetime_brt: "2026-05-11 15:18"
source: gemini-meet-notes
drive_id: 1l2mMAyAD6zdfZXwKC5HFwCQMjcMO2-7mSsu4BvbSl3g
drive_url: "https://docs.google.com/document/d/1l2mMAyAD6zdfZXwKC5HFwCQMjcMO2-7mSsu4BvbSl3g/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Gustavo Bertolino, Marcelo Rodrigues (Marcelinho), Mariana Munari Sampaio, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Mateus Alcova]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-11_olaah-monthly-planning/gemini-4BvbSl3g.md
raw_id: reu-2026-05-11-olaah-monthly-planning
---

# [OLAAH] Monthly Planning

## Resumo

Reunião definiu nova rotina estratégica e prioridades de produto com foco na expansão do autoatendimento.

**Nova rotina e estratégia**
A equipe estabeleceu a realização de reuniões mensais para alinhar visão de produto e impacto estratégico. O foco principal permanece no aumento do volume de autoatendimento via nova arquitetura.

**Prioridades e entregas**
As prioridades incluem o desenvolvimento do Cartão de Crédito, Hub de jornada e integração com Segment. A funcionalidade de Cartão de Crédito tem conclusão prevista para 25 de maio.

**Decisão de rollout**
A equipe decidiu pausar o rollout do perfil ouro e do Cartão de Crédito para investigar métricas. A retomada ocorrerá após a validação do fluxo e correção das divergências.

## Detalhes

- **Discussão sobre Clima e Eventos Presenciais (InPerson)**: Renan Santos e Tatiana Nogueira discutiram sobre o frio e as temperaturas em São Paulo e Bragança, com a mínima chegando a 1 grau, mas melhorando para 19 graus. Eles também comentaram sobre a próxima edição do evento \*InPerson\* na segunda semana de junho, que terá temperaturas amenas, com máxima de 22 e 18 graus. Renan Santos mencionou que não participará do \*InPerson\* devido a uma cirurgia de joelho que estava tentando agendar.
  - **Hábitos de Vestuário para o Frio**: Gustavo Bertolino relatou que Campinas está esfriando bastante, enquanto Renan Santos mencionou que eles estão experimentando casacos antigos. Tatiana Nogueira observou que é a época de tirar botas e casacos de couro do armário, mencionando que alguns itens estão descolando, e Marcelo Rodrigues (Marcelinho) comentou que deixam casacos em São Paulo para usar apenas em viagens. Marcelo Rodrigues (Marcelinho) explicou que precisa de agasalho principalmente em aviões e ônibus devido ao ar-condicionado.
  - **Formato de Reuniões e Comunicação de Estratégia**: A equipe discutiu o formato das reuniões, decidindo que, embora o planejamento semanal seja feito por Slack, haverá uma reunião mensal no início do mês para um panorama geral da estratégia e atualizações. Gustavo Bertolino e Vinicius Rodrigues concordaram que é interessante ter essa visão para entender o impacto das entregas e a visão do produto. Tatiana Nogueira planeja incluir os resultados das entregas nas futuras reuniões.
  - **Prioridades de Entrega e Estratégia de Produto**: A prioridade seguinte, após o fluxo de \*fallback\* entregue, é a funcionalidade de Cartão de Crédito, seguida pelo \*Hub\*. Foi mencionada a necessidade de garantir uma estrutura de dados "bem redondinha" antes de expandir o público, o que está sendo mapeado, mas é provável que já haja documentação suficiente para evitar a necessidade de trabalho adicional. A estratégia está alinhada com a Creditas de que todos os \*leads\* de \*Autoecity\* com perfil ouro recebam ofertas de Cartões até o final do Q2.
  - **Conceito CCB Mãe e Implicações para as Squads**: O desenvolvimento do Cartão de Crédito está ligado ao conceito de CCB mãe, que permite ao cliente ter diversos empréstimos com a mesma garantia. Há um plano para que todos os contratos de \*Autoecut\* nasçam com CCB mãe, independentemente de terem Cartão de Crédito, o que está sendo discutido, mas a expectativa é que isso não gere tarefas para a \*squad\* atual, impactando mais as \*squads\* de estruturação e reestruturação, e o time de \*Contracts\* do Gui.
  - **Estratégia de Autoatendimento e o Papel do Hub**: A equipe está focada na estratégia de autoatendimento, que hoje tem um volume muito baixo (1% dos \*leads\* seguem via autoatendimento na esteira atual). O \*Hub\* é visto como um componente chave para apoiar o cliente, ajudando-os a saber em que etapa estão e possibilitando que tratem refluxos via autoatendimento. Para estimular o autoatendimento, estão avaliando melhorias na tela de oferta e apostam nos Agentes de IA, que só devem ser integrados no Q3 devido a dependências com a AI Factory.
  - **Integração Segment e Débitos Técnicos Prioritários**: Renan Santos destacou a necessidade de integração com o \*Segment\*, que é considerado um débito técnico importante, devido à crescente importância dos eventos de \*front\* para análises de negócio. Essa integração envolve principalmente trabalho de \*frontend\* e seria puxada logo após a conclusão das tarefas em andamento, como as de Mari. Uma correção urgente levantada por Marcelo Rodrigues (Marcelinho) referente à alteração de e-mail no OTP e sincronização de \*application\* também foi priorizada, sendo considerada uma correção a ser colocada na frente do \*Segment\*.
  - **Acompanhamento de Prazos e Performance da Semana Anterior**: A equipe cumpriu o planejado na semana anterior e recebeu parabéns, com o desenvolvimento da funcionalidade de Cartões previsto para ser concluído até 25 de maio. Vinicius Rodrigues mencionou que as tarefas de Cartões são bem tranquilas, mas há uma pendência de alinhamento com o André sobre um evento que será emitido, o que pode destravar tarefas. O time enfatizou a importância de realizar os testes, mesmo com margem de tempo para a entrega final de Cartões no final de junho.
  - **Visão Geral e Funcionalidades do Hub**: O \*Hub\* foi apresentado como uma interface para dar visibilidade do \*status\* da jornada do cliente, um ponto de dor atual. A tela mostrará as etapas concluídas e pendentes, com um \*call to action\* claro para a próxima tarefa (ex: "faça biometria"), e será capaz de direcionar o cliente de volta aos componentes em casos de refluxo. Os tipos de ações mapeadas incluem refazer uma tarefa, resolver uma divergência ou realizar uma nova tarefa, todas visando o autoatendimento e a redução do envolvimento operacional ou comercial.
  - **Desafio e Estratégia para Aumentar o Autoatendimento**: O maior desafio da equipe em Q2 é aumentar o volume de autoatendimento, que hoje é muito baixo (0,1% dos aprovados seguem ponta a ponta). A estratégia de ganhos de negócio está focada em evitar refluxos, possibilitar que o cliente resolva refluxos via autoatendimento e se conectar aos Agentes de IA (em Q3). A expectativa é que o \*Hub\* e melhorias na experiência de oferta ajudem a aumentar o percentual de autoatendimento.
  - **Análise das Causas de Abandono e Refluxo**: Tatiana Nogueira indicou que a maior parte do abandono (46% dos \*leads\*) ocorre no início, na tela de oferta, principalmente por falta de convencimento ou dúvidas sobre as condições da proposta. Outros pontos de dor principais incluem refluxos (segundo maior percentual), comunicação e \*status\*. A equipe está focando em melhorias para tratar refluxos em Q2, já que a integração com Agentes de IA para resolver o convencimento só está prevista para Q3.
  - **Métricas de Funil e Colaboração Inter-Squads**: Vinicius Rodrigues e Renan Santos questionaram as métricas de \*self-service\*, sendo confirmado que apenas 0,1% dos clientes seguem a jornada ponta a ponta. A equipe reconheceu a oportunidade de utilizar a nova arquitetura orientada a etapas para redirecionar clientes a pontos específicos via comunicação externa, como WhatsApp. Marcelo Rodrigues (Marcelinho) levantou a necessidade de alinhar o \*roadmap\* do time de BSP (\*Contracts\*), liderado pelo Gui, para evitar limitações, pois eles estão construindo componentes como biometria, documentoscopia e a parte de assinatura em contrato.
  - **Resultados Iniciais da Nova Esteira e Pontos de Atenção**: O funil da primeira entrega da nova esteira está sendo acompanhado, comparando a conversão com a esteira atual. Foram observadas surpresas, como a conversão na tela de oferta ligeiramente pior e a formalização com um desempenho inferior ao da esteira atual, o que está sendo investigado pela área de \*Analytics\*. Os ofensores identificados incluem a elegibilidade do perfil ouro e a necessidade de comprovar documentos como vistoria e renda.
  - **Decisão sobre Rollout e Próximos Passos**: Foi decidido pausar o \*rollout\* do perfil ouro e do Cartão de Crédito para acompanhar e entender os resultados observados e o fluxo de \*fallback\*. Somente após a confirmação de que tudo está funcionando corretamente, o \*rollout\* será retomado. Marcelo Rodrigues (Marcelinho) confirmou que já houve um contrato pago na nova esteira, o que deve atualizar as métricas na próxima semana.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=dO3eNSzQYbFSX_QiEP_HDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
