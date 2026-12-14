# **ð Observações**  

 jul. 24, 2026

## **Evolução Kanastra - Checkpoint interno**

convidado [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com)

Anexos [Evolução Kanastra - Checkpoint interno](https://calendar.google.com/calendar/event?eid=MzNkYTZlMGoxdnI5c2NvcDZhc3JmYjNtMHQgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?usp=drive_web&tab=t.w001w77fqnag) 

  
  

### **Resumo**

A equipe definiu a migração para a API da Canastra e a descontinuação da plataforma Admin.  
  
**Transição para API centralizada**  
A migração concentrará a orquestração de eventos na plataforma de funding para garantir a consistência dos dados. Essa estratégia elimina a fragmentação de processos operacionais vigentes.  
  
**Decisão de estratégia técnica**  
O modelo de migração adotado será em transição única, exigindo a extinção da plataforma Admin e integração em tempo real com a CERC. Essa abordagem mitiga falhas de sincronização sistêmica.  
  
**Alinhamento de prazos**  
O cronograma inicial de agosto foi descartado devido à necessidade de validações técnicas adicionais. Equipes elaborarão um plano detalhado para apresentação à diretoria com as novas estimativas.

  
  

### **Próximas etapas**

  - \[Fabio Margulies, Elisa Basbaum De Souza Vieira, Bruno, Rafa\] Definir Pre Requisitos: Realizar reunião na segunda feira para mapear e definir a ordem de prioridade dos requisitos técnicos necessários para a integração da plataforma.
  - \[Ana Lucia\] Consolidar Comunicado: Reunir o plano de migração e os pontos de atenção para apresentar aos gestores Sergio e Erica até a próxima terça feira.
  - \[Aurelio Saraiva\] Compartilhar Credenciais: Enviar as credenciais de acesso ao ambiente de testes para Ana Lucia e Rodrigo.
  - \[Elisa Basbaum De Souza Vieira\] Consolidar Perguntas: Organizar a lista de dúvidas pendentes sobre a API da Canastra em um e mail para pautar a reunião de quarta feira.
  - \[Elisa Basbaum De Souza Vieira, Moreira\] Analisar Esforço: Avaliar o impacto e o esforço necessário para atender às exigências de conexão da interface de programação de aplicações antes da reunião de terça feira.
  - \[Ana Lucia\] Compilar Frentes: Compilar todos os materiais criados ate o momento. Estruturar um resumo das discussoes realizadas.
  - \[Elisa Basbaum De Souza Vieira\] Listar itens roadmap: Identificar tarefas do plano de otimizacao de sessao independentes da parceria com a Canastra. Enviar essa relacao para a equipe.
  - \[Elisa Basbaum De Souza Vieira\] Revisar planejamento: Analisar como a solucao dos problemas com a Canastra impacta as atividades de conciliaçao. Enviar o resultado da revisao para a Ana Lucia.
  - \[Elisa Basbaum De Souza Vieira\] Compartilhar documentacao: Enviar as duas versoes dos documentos produzidos pelo Cloud. Disponibilizar o material para consulta.

  
  

### **Detalhes**

  - **Abertura e Contexto Inicial**: Aurelio Saraiva compartilhou que, em Valência, as comemorações do jogo no domingo contaram com um telão da prefeitura e barulho até as 3h ou 4h da manhã, mas que no dia seguinte a rotina parecia normal, diferentemente do Brasil, onde as festas durariam uma semana. Fabio Margulies mencionou ter visto muitas festas em Madrid ([00:00:44](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.mleoezv2939)). Ana Lucia relatou cansaço por ser sexta-feira e comentou sobre a oscilação do clima, destacando que pegou 34 graus na segunda-feira e foi à praia no domingo, mas que a temperatura já havia caído. Elisa Basbaum De Souza Vieira e Aurelio Saraiva também comentaram sobre a variação brusca do tempo e a baixa imunidade decorrente disso. Adicionalmente, Aurelio Saraiva informou que estará no Brasil a partir da semana que vem e permanecerá até setembro, aproveitando o inverno do sul, o que permitirá agendar reuniões às 18h no horário brasileiro ([00:02:03](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.xyst5lse8z3)).
  - **Objetivo do Checkpoint e Alinhamento**: Ana Lucia explicou que a reunião foi agendada para realizar um checkpoint após o prazo de duas semanas estipulado para fechar os \*discoveries\*, compreender o mapeamento de Fabio Margulies e o andamento das conversas com a Canastra. O intuito foi avaliar os avanços, alinhar o entendimento da equipe antes da reunião subsequente com a Canastra e levantar pendências que dependam de Aurelio Saraiva antes do início de suas férias. Elisa Basbaum De Souza Vieira afirmou ter consolidado as conversas tidas com Fabio Margulies, Rafa e os demais integrantes para garantir que todos estejam na mesma página quanto ao direcionamento do projeto ([00:03:42](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.6i7jtw5f0t3b)).
  - **Migração para API da Canastra e Nova Governança na Plataforma de Funding**: Elisa Basbaum De Souza Vieira explicou que a migração decorre do fato de a nova plataforma da Canastra aceitar apenas conexões via API. O objetivo principal é evoluir a coordenação das comunicações para evitar envios desgovernados, impedindo que a Canastra continue sem replicar fielmente os dados da Creditas ([00:04:51](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.sfw0sv3vdk2f)). Para sanar a fragmentação atual — onde a antecipação de parcelas, o \*funding\* e a renegociação ocorrem em locais distintos —, a proposta é centralizar a orquestração de todas as comunicações na plataforma de \*funding\*. Essa solução será agnóstica, servindo para qualquer fundo ou operação, e não exclusivamente para a Canastra. Fabio Margulies complementou que a centralização em \*funding\* visa controlar rigorosamente a ordem de circulação das informações, evitando, por exemplo, iniciar a cessão de um contrato que ainda está sendo conciliado ou renegociado, além de consolidar os estoques na CERC ([00:05:57](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.nf8h05fu3wwv)). Elisa Basbaum De Souza Vieira concordou que caberá à plataforma de \*funding\* governar essa comunicação, determinando o que pode ou não ser enviado para cada fundo ([00:07:08](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.r0kamilplnjd)).
  - **Separação de Contextos de Negócio**: Aurelio Saraiva manifestou apoio à delegação das atividades para a plataforma de \*funding\*. Argumentou que é benéfico separar claramente os contextos de gestão de contratos da Creditas — que englobam \*servicing\*, cobrança (\*collection\*) e renegociação — das atividades de gestão de fundos, tais como movimentações e conciliação de parcelas. Destacou que, historicamente, as funções de \*funding\* e \*collection\* sempre estiveram excessivamente atreladas como se fossem uma estrutura única. Elisa Basbaum De Souza Vieira acrescentou que os problemas mensais enfrentados na prestação de contas de \*servicing\* deixarão de ser uma atribuição de \*billing\* e passarão a ser responsabilidade de \*funding\* ([00:08:00](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.8mjxyvmo8erd)).
  - **Orquestração de Eventos e Regras de Negócio**: Elisa Basbaum De Souza Vieira esclareceu que, com base em alinhamentos anteriores com Rafa e Fabio Margulies, o sistema precisará mapear a ordem exata em que os eventos acontecem na Creditas para replicá-los na mesma sequência para o fundo. Exemplificou que se uma baixa de pagamento ocorrer simultaneamente a uma renegociação, a renegociação só deverá ser enviada à Canastra após o fundo confirmar o aceite da baixa. Fabio Margulies detalhou o mecanismo, explicando que será criada uma \*block list\*: se o pedido de renegociação chegar primeiro, a renegociação deve ser concluída e apresentar status de "OK" antes que o contrato seja liberado para cessão, mitigando erros de desconciliação e falhas na base de dados ([00:09:05](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.retcxm199jjy)).
  - **Premissas, Pré-requisitos e Fluxo de Cessão**: Fabio Margulies apontou que o fluxo de cessão atual da Canastra funciona bem e não possui interferência manual (diferente do Probank, que exige atuações em exceções), o que viabiliza a migração. Contudo, estabeleceu como premissa mandatória para a virada que a Creditas possua dados em tempo real sobre a situação dos contratos na CERC. Fabio Margulies criticou a prática atual de baixar e cancelar registros manualmente para movimentar e registrar os contratos depois, defendendo que os contratos em qualquer fundo ou banco devem permanecer 100% conciliados com a CERC para permitir movimentações a qualquer momento ([00:10:05](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.tgus8y9243rj)) ([00:17:55](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.k06myp2wxgzt)). Definiram-se como pré-requisitos fundamentais para a migração: a construção do orquestrador de eventos, a extinção da plataforma Admin, a integração em tempo real com a CERC e a migração para a IDT (antiga Clicks) para consumo de informações ([00:21:04](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.yh1z6hyhdpt5)).
  - **Estratégia de Transição e Dependência Tecnológica**: Ocorreu um debate sobre a estratégia de implantação da API. Rodrigo Silva De Carvalho reforçou que a migração para a API não resolverá todos os problemas internos imediatamente, mas é o ponto de partida e um pré-requisito da Canastra, que deixará de aceitar arquivos CNAB. Ana Lucia questionou se o comitê bateria o martelo em migrar primeiro para depois corrigir a estrutura interna ([00:15:47](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.6ijuvl46bbq8)). Fabio Margulies e Aurelio Saraiva concordaram que não se deve tentar resolver todos os problemas de \*funding\* antes da migração, sob o risco de atrasar o projeto até "2050", mas reforçaram que itens críticos não podem ser postergados ([00:18:57](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.k65ngufnhwxh)) ([00:21:04](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.yh1z6hyhdpt5)). Fabio Margulies demonstrou preocupação com a perda de autonomia operacional do time de \*funding ops\*, visto que no modelo CNAB erros são corrigidos "na raça" com apoio de Elisa Basbaum De Souza Vieira e Moreira, enquanto na API haverá total dependência de abertura de chamados para a tecnologia ([00:17:01](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.ja09avg8y0z)). Rodrigo Silva De Carvalho relembrou que, conforme alinhado por Aurelio Saraiva, a virada na Canastra será em modelo \*one shot\* (sem convivência entre CNAB e API) para o processo inteiro. Como alternativa de mitigação, Aurelio Saraiva sugeriu iniciar os testes selecionando um fundo menor primeiro ([00:20:09](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.3a51rdiiftgj)).
  - **Descontinuação da Plataforma Admin**: Elisa Basbaum De Souza Vieira trouxe um ponto administrativo sobre os fundos Tempos 2 e Tempos 4. Ela explicou que o Tempos 4 não possui contratos gerenciados pelo sistema Admin, o que permitiria iniciar a estratégia por ele, se decidido. Contudo, ressaltou que não faz sentido investir no desenvolvimento da API da Canastra dentro do Admin, pois o objetivo é extinguir essa plataforma legada. Desse modo, a lógica acordada é eliminar o Admin primeiro e, uma vez migrados os contratos para a nova estrutura, dar continuidade ao processo. Reforçou que, por ser uma virada em \*one shot\*, a partir do momento em que a Canastra migrar o Tempos 2, o Admin perderá a capacidade de comunicar qualquer dado de contrato que ainda esteja nele. Fabio Margulies entendeu que essa pendência está endereçada e deve ocorrer nas próximas semanas ([00:21:52](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.d9e1wl8dnod)).
  - **Alinhamento do Roadmap e Prazos com a Diretoria**: Ana Lucia relatou que na sexta-feira da semana subsequente haverá uma reunião de alto nível entre Sérgio, Érica e a Canastra. Explicou que havia uma expectativa inicial de entrega para o mês de agosto, mas, como esse prazo não será cumprido, a equipe precisa formular um plano de ação detalhado contendo a nova data e as justificativas. Ana Lucia solicitou que Elisa Basbaum De Souza Vieira, Moreira e Fabio Margulies estimassem o esforço e definissem o cronograma estourando até o final da tarde de terça-feira, permitindo que ela, Fabio Margulies e Igor preparem os diretores Sérgio e Érica com antecedência ([00:24:11](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.tcb9vxaganb8)). Fabio Margulies corroborou que o prazo de agosto era irreal devido a dependências da Canastra com a CERC e ao fato de o time de BP (Business Partner) ter finalizado recentemente o \*discovery\* da orquestração, que revelou que o time de \*funding ops\* falhava nos testes anteriores por tentar enviar contratos que não deveriam ser movimentados ([00:25:46](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.753cuokptrfi)). Na segunda-feira, Fabio Margulies, Elisa Basbaum De Souza Vieira, Bruno e Rafa se reunirão para desenhar os pré-requisitos e a ordem de prioridades, permitindo colher a estimativa técnica com o time de engenharia na terça-feira ([00:26:52](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.e270dmbew4tv)).
  - **Integração Canastra e CERC (Relação Tripartite)**: Aurelio Saraiva relembrou que havia sinalizado em reuniões anteriores que a conexão com a API só trará valor se a Canastra resolver seus problemas de sincronização em tempo real com a CERC. Do contrário, o projeto apenas transferiria os problemas operacionais do formato CNAB para a API. Relatou que existe um entrave financeiro entre a Canastra e a CERC devido ao custo anual elevado cobrado pela CERC para fornecer a conexão em tempo real, gerando uma disputa sobre quem assumirá esse valor. Aurelio Saraiva e Ana Lucia enfatizaram que a Creditas não possui relação técnica, não integra e não escuta eventos diretamente da CERC, sendo esse um processo transparente para a companhia. A responsabilidade de se comunicar com a CERC e retornar se a operação está "sincronizada" ou "não sincronizada" é 100% da Canastra ([00:27:53](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.yrxk1octrw6p)) ([00:33:37](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.hvrjvggx1m41)). Caso ocorra um erro na CERC provocado por dados incorretos enviados originalmente pela Creditas, a Canastra deverá retornar um código de erro com o motivo específico (ex: divergência de parcelas ou transição de fundos) para que o time interno possa reajustar e reenviar ([00:34:34](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.nxrnlqy8x5kk)).
  - **Pendências Documentais e Plataformas da Canastra**: Elisa Basbaum De Souza Vieira informou que utilizou a documentação da API da Canastra e obteve respostas preliminares de Cláudio, mas que restam dúvidas técnicas a serem validadas com Moreira, Rodrigo Silva De Carvalho e a própria Canastra ([00:12:10](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.34u5rtca8eb5)). Apontou que o layout CNAB exige poucas informações, ao passo que a API demanda uma quantidade significativamente maior de campos, o que exigirá um \*discovery\* para avaliar se a Creditas já possui esses dados prontos ou se precisará desenvolvê-los ([00:14:43](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.ljm06txjju40)). Elisa Basbaum De Souza Vieira revelou também que descobriu que a Canastra opera internamente com três plataformas distintas que se comunicam entre si, o que justifica o sumiço frequente de custódias e informações. Aurelio Saraiva sugeriu cruzar a lista de problemas levantados com a planilha Excel de atividades já acordada entre as empresas para mapear o que de fato será solucionado pela migração de plataforma da Canastra e o que pode ser mitigado via ajustes de processo imediatos, o que ajudará a calibrar o nível de urgência ([00:29:00](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.u9a77gdss7lq)) ([00:37:14](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.1cajf2wtaa2i)).
  - **Dúvidas Operacionais para a Agenda Tática**: Ana Lucia orientou a equipe a utilizar a lista de dúvidas técnicas preparada por Cláudio e Elisa Basbaum De Souza Vieira como pauta na reunião de quarta-feira com a Canastra (agenda tática/operacional), enviando as perguntas previamente por e-mail. As dúvidas listadas por Elisa Basbaum De Souza Vieira para validação com a Canastra incluem:  
    a) Confirmar se o processamento dos movimentos é predominantemente assíncrono;  
    b) Validar se a liquidação de condições antigas e a reestruturação contratual precisam de confirmação prévia ou se podem ser enviadas em uma mesma operação na API ([00:29:00](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.u9a77gdss7lq)) ([00:31:33](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.qhasjooavaom));  
    c) Definir o tempo de resposta do fundo (SLA) para retornar o sucesso ou falha após o envio de uma mensagem;  
    d) Compreender as opções de consulta ativa (\*polling\*) pela Creditas caso as notificações não cheguem ([00:35:17](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.ne4s6uai35om));  
    e) Entender os fluxos de reenvio de notificações, cancelamento de movimentações e limites de volume de dados suportados pela API;  
    f) Mapear os procedimentos de contingência em caso de falhas sistêmicas ([00:36:08](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.m1pukhte6c1w)).
  - **Ambiente de Testes e Próximos Passos do Roadmap**: Aurelio Saraiva confirmou que a Canastra disponibiliza um ambiente estável de \*stage/sandbox\* para testes e simulação do processo de API. Ele se comprometeu a extrair as credenciais de acesso e transmiti-las para Elisa Basbaum De Souza Vieira e Rodrigo Silva De Carvalho para distribuição aos desenvolvedores ([00:36:08](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.m1pukhte6c1w)). Por fim, Ana Lucia informou que reservará um tempo na segunda-feira para consolidar todos os materiais produzidos e criar um resumo das frentes de trabalho. Ela solicitou a ajuda de Elisa Basbaum De Souza Vieira para listar quais itens do roadmap original de "otimização de cessão" serão postergados em detrimento da priorização da API. Elisa Basbaum De Souza Vieira explicou que a iniciativa anterior de construir uma ferramenta de "conciliação de estoque" perderá força, pois sua principal motivação era mitigar os erros gerados pelos arquivos CNAB, que deixarão de existir com a API. Ela revisará o roadmap pós-migração — mantendo a meta de implementar a "cessão por um clique" — e enviará o planejamento nos formatos de texto e fluxograma produzidos por Cláudio para compor o documento oficial de Ana Lucia ([00:39:00](https://docs.google.com/document/d/18FuWnBhUu3bLeKcA5l5SSSYqnHctmZeqmj5CSc00vYY/edit?ouid=108913238464406425154#heading=h.4g4etzsevddb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fvYnAlk76DZTHb5Iz-KKDxITOAIIigIgABgFCA&detailid=detailed&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 24, 2026

## **Evolução Kanastra - Checkpoint interno - Transcrição**

### **00:00:44**

  

**Fabio Margulies:** Ara el bom.

**Aurelio Saraiva:** Tudo bom,

**Fabio Margulies:** Beleza. É muita bagunça no domingo ou não?

**Aurelio Saraiva:** cara? Eh, teve festa, o pessoal fez barulho, tá, até umas 3 da manhã, tá? Aí às 4 ainda tinha uns gatos perdido na na rua, tá? no dia seguinte, eh, era como se não tivesse tido um jogo no domingo. Pelo menos essa essa é a realidade de Valência, tá?

**Fabio Margulies:** Em Madrid, eu vi que teve festa para caramba.

**Aurelio Saraiva:** Não, a galera teve fecha aqui. Aqui teve o pessoal colocou o telão, né, o, né,

**Fabio Margulies:** Ja.

**Aurelio Saraiva:** a prefeitura colocou o telão para ver o jogo no domingo, né? Eh, então assim, tava lotado, cheio assim, né? Mas é aquilo, né? Tipo, o pessoal fez festa até 3, 4 da manhã, né? Mas no dia seguinte, ah, era como se nunca tivesse tido copa, tipo isso, sabe? Não tem nada. Eh, claro, as pessoas comentam tudo mais assim, mas não é que nem o brasileiro que faria festa durante uma semana, né?

  
  

### **00:02:03**

  

**Aurelio Saraiva:** O Nalô,

**Ana Lucia:** E aí,

**Aurelio Saraiva:** tá com uma cara de cansada.

**Ana Lucia:** tudo bom?

**Fabio Margulies:** Угу.

**Ana Lucia:** É sexta, né? Sexta-feira. Tô tentando me manter acordado

**Aurelio Saraiva:** Gente, bom, ó, semana que vem,

**Ana Lucia:** hoje.

**Aurelio Saraiva:** ó, tô no Brasil, aí eu consigo ficar nas reuniões no horário de brasileiros. Aí eu posso marcar uma reunião 6 da tarde no da durante a semana no horário do Brasil que faz tempo que

**Ana Lucia:** Tá vendo que louco,

**Aurelio Saraiva:** eu não marco.

**Ana Lucia:** hein? Mas você tá de férias? Você tá no Brasil, mas tá de férias. Aoana que vem vai marcar que reunião?

**Aurelio Saraiva:** Não, é semana não, pera aí, pera aí. Semana que vem, tá? Mas aí eu fico ainda até setembro,

**Ana Lucia:** É. Ah,

**Aurelio Saraiva:** né?

**Ana Lucia:** é verdade. Você vai ficar uma longa estadia, né?

**Aurelio Saraiva:** Uma longa estadia aproveitando o delicioso inverno do sul.

**Ana Lucia:** Ja. M.

**Elisa Basbaum De Souza Vieira:** Já esfriou aqui. S.

  
  

### **00:02:59**

  

**Aurelio Saraiva:** Assim eu espero que esteja bem frio. Calor eu não quero mais

**Elisa Basbaum De Souza Vieira:** Ó, aqui é você vai ter a sorte que der,

**Aurelio Saraiva:** não.

**Elisa Basbaum De Souza Vieira:** porque cada dia não dá paraar nada. É calor num dia, fio no outro, aí volta.

**Fabio Margulies:** Mas 40º você não vai pegar,

**Elisa Basbaum De Souza Vieira:** É isso

**Aurelio Saraiva:** É,

**Fabio Margulies:** pode ter certeza.

**Aurelio Saraiva:** é. Não vou pegar 40º.

**Ana Lucia:** É,

**Aurelio Saraiva:** Uma sensação térmica de

**Elisa Basbaum De Souza Vieira:** não.

**Ana Lucia:** mas eu peguei 34 essa semana,

**Aurelio Saraiva:** 50.

**Ana Lucia:** segunda-feira, saiu para almoçar. Falei: "Meu Deus, que calor, que inferno que tá na rua". Aí termou tava lá 34. Aí, hoje já tá frio.

**Elisa Basbaum De Souza Vieira:** Então é isso.

**Aurelio Saraiva:** Maravilha. Então, mas pelo menos dá uma equilibrada,

**Elisa Basbaum De Souza Vieira:** É 880.

**Ana Lucia:** Domingo eu tava na praia.

**Aurelio Saraiva:** né?

**Ana Lucia:** Domingo tava na

**Elisa Basbaum De Souza Vieira:** Não,

  
  

### **00:03:42**

  

**Ana Lucia:** praia.

**Elisa Basbaum De Souza Vieira:** a imunidade que é

**Aurelio Saraiva:** Mas pelo menos dá uma equilibrada.

**Elisa Basbaum De Souza Vieira:** ruim.

**Ana Lucia:** É bom. Gente, vamos lá. Por que que eu marquei esse papo? Pra gente fazer um checkpoint. A gente tinha falado de duas semanas para fechar os descoves, entender um pouco do mapeamento do Margulhos ali, um pouco do que tava rolando no papo com a Canastra, meio que pra gente circular e o que que vocês conseguiram avançar até aqui, se tem pontos de dúvida, pontos que a gente ainda precisa ajustar. Aurélio, semana que vem está de férias, então se a gente ainda tiver precisando alguma coisa do Aurélio, eu acho que é importante a gente sinalizar aqui. Eh, e hoje tem reunião saindo dessa com a canastra,

**Elisa Basbaum De Souza Vieira:** Eu

**Ana Lucia:** né? Então, acho que era mais pra gente se preparar aqui um pouco sobre o tema primeiro, tá?

**Elisa Basbaum De Souza Vieira:** eu peguei tudo que a gente conversou lá aí todas as conversas, seja que eu tive com Margoles e o Rafa, seja que eu tive com vocês, eu juntei aqui para ver se a gente tá todo mundo pensando a mesma coisa e se a gente tá indo pro caminho certo.

  
  

### **00:04:51**

  

**Elisa Basbaum De Souza Vieira:** E aí dúvidas e coisas que aí eu acho que fica um pouco mais palpável da gente saber. para onde estamos indo, se tá todo mundo de acordo com o que a gente, com o meu entendimento também do que a gente quer fazer, tá? Eh, aí eu vou compartilhar com vocês depois é o é um arquivo, tá? Mas aí basicamente da visão geral que é a gente tá trocando para Canastter porque a Canastra tem os problemas deles, tem a nova plataforma e a nova plataforma só aceita a PI. Eh, e aí com esse ganho da evolução da coordenação das comunicações, que eu acho que é o grande ponto aqui que a gente falou em todas as reuniões, né, que não adianta só trocar a PI pra gente continuar mangando de forma toda desgovernada e vai continuar a canasta não conseguindo replicar as coisas igualzinho da Credit. Eh, aí por fazer isso agora aí o problema atual que é isso, a gente tem domínios diferentes, nenhuma tem organiza um pouquinho, mas não dessa forma concreta pro fundo. Eh, o que que a migração paraa PI resolve, viabiliza e o que a gente quer resolver realmente junto com essa mudança.

  
  

### **00:05:57**

  

**Elisa Basbaum De Souza Vieira:** e a parte de funding, que é F de evoluir para ter tudo isso junto. Então, hoje, por exemplo, passe de parcela tá em um lugar, fund tá em eh renegociação tá em outro. E aí, como a gente seria algo organizado aqui de um evento na Acreditas e a gente começar a organizar isso a partir de um sistema só, a proposta seria a gente trazer as coisas para funding, funding ser o dono dessa orquestração das comunicações. E aí aqui a gente poderia ser para todos os fundos, né? Não é só um coisa da canastra. canais tem o que a gente quer obviamente fazer agora, mas para qualquer fundo, para qualquer coisa, isso seria agnóstico como o orquestrador da comunicação.

**Fabio Margulies:** Eu acho que vale deixar claro o porquê de trazer tudo para funding.

**Elisa Basbaum De Souza Vieira:** F.

**Fabio Margulies:** Eh, acho que tem algumas questões ali de de fato de controlar ordem das informações, como elas circulam. Então, não adianta eu começar a fazer uma sessão de um contrato que tá sendo conciliado e renegociado. Eh, a gente precisa não não só a nossa visão interna do que tá acontecendo, mas a gente também precisa consolidar acho que as informações de eh como tá o estoque na CERC.

  
  

### **00:07:08**

  

**Fabio Margulies:** Eh, como que tá esse contrato dentro da Clicks/IDT? Na verdade, acho que vai ser já já vai ser IDt e naquele momento, porque hoje a gente tem alguns problemas. Não adianta eu mandar um contrato que não tá conciliado na CERC, vai dar problema. Ou não adianta eu mandar é fazer uma sessão Tempos do probank, se de repente aquela CCB não tá no bucket do Tempos 2. O Tempos dois não consegue mandar. Então, e não adianta mandar um contrato que tá sendo que o pagamento chegou e tá sendo conciliado. Eh, então tem alguns cuidados. a gente precisa orquestrar todos esses movimentos. Então, a gente entende que isso deveria estar tudo em fund,

**Elisa Basbaum De Souza Vieira:** no mesmo lugar. Isso é assim,

**Fabio Margulies:** certo?

**Elisa Basbaum De Souza Vieira:** funding aqui eu a plataforma de funding. Onde em funding aí eu já deixo com com dinheiro decidir, mas como governança deveria ser a plataforma que comunica com fundo, que saber o que pode mandar e o que não pode mandar pro fundo, né?

**Fabio Margulies:** Ne.

**Elisa Basbaum De Souza Vieira:** Eu acho que é isso mesmo. Pode falar

  
  

### **00:08:00**

  

**Aurelio Saraiva:** É, eu ia comentar que eh eu acho que faz sentido também,

**Elisa Basbaum De Souza Vieira:** aí.

**Aurelio Saraiva:** tá? Eh, separar, delegar isso tudo para para Fund, né? A gente começar a separar um pouco os contextos que é gestão do contrato Creditas, né? A parte de servicing, né? Cobrança, a parte de renegociação, eh, também de collection ali, né? Eh, separar esses escop que é gestão de de fundo, né? que é conciliação de parcela, fazer movimentação, né? E eh eu acho que seria benéfico, né? Hoje as coisas estão um pouco amarradas, né? Faz muito tempo que a gente sempre vincula eh eh pand collection. E é tudo uma coisa só basicamente, né?

**Elisa Basbaum De Souza Vieira:** Uhum. É. E aí também tem a parte lá de servicing. a gente capenga todo mês com problemas ali para prestação de contas e aí deixa de ser uma responsabilidade do que era billing, né, e vira de funding. Eh, aí aqui basicamente um exemplo concreto é isso.

  
  

### **00:09:05**

  

**Elisa Basbaum De Souza Vieira:** Então, ontem também no outo que a gente teve com com Rafa e Fábio, tava muito na minha cabeça que a gente ia fazer uma ordem de sistema de ordem de eventos, né? Então, sempre um antes do outro, mas não é bem assim. Então, a gente tem que saber exatamente o ordem que ele aconteceu pra gente saber a ordem que a gente envia pro fundo para sempre acredita, tá? Exatamente igual a o fundo. Então, se acontecer uma baixa, a gente comunica a baixa, espera a resposta dessa baixa. Se ao mesmo tempo o cliente baixo pagou e fez uma reneg, a gente tem que enviar essa Reneg depois que a Canastra devolver que ela aceitou a baixa. E se acontecer o contrário também é a mesma coisa pra gente também não impactar a operação. Então Sending tem que saber o que que aconteceu a cada momento para poder viar no fundo, independente do que o cliente decidiu fazer lá no no começo da ponta.

**Fabio Margulies:** É, basicamente você cria uma block list se e o evento que chegou primeiro é o pedido de uma RENEG. Então você primeiro tem que concluir a Reneg quando ela tiver com status de OK, aí você libera aquele contrato para ser cedido,

  
  

### **00:10:05**

  

**Elisa Basbaum De Souza Vieira:** Exato.

**Fabio Margulies:** eh, porque senão a gente começa a ficar maluco, cede o contrato que não tá correto e aí começa todos os problemas de desconfiliação e e os problemas na base. Então, assim, pelo que a gente tava conversando, né, Elisa, mas assim, o fluxo de sessão hoje ele não tem interferência manual, pelo menos paraa canastra, tá? Probank tem uma outra coisinha às vezes que a gente tem que fazer, mas na exceção, mas a gente entende que seria possível a gente fazer a migração. Já é um fluxo que funciona, já funciona bem, mas a gente depende, obviamente, eh, tem alguns pré-requisitos, que é ter o dado em tempo real de como esse contrato está na SEC. A gente não pode fazer exceção de um contrato que não tá conciliado. Hoje a gente faz muita coisa ah sem, né? a gente baixa registro, cancela registro para poder movimentar e depois registra. O que a gente tá fazendo é caminhando para que isso não aconteça mais. os contratos têm que ser mantidos em qualquer fundo ou nobank, sempre 100% conciliados com a CERC para que a gente possa movimentá-los a qualquer momento.

  
  

### **00:11:11**

  

**Fabio Margulies:** Eh,

**Elisa Basbaum De Souza Vieira:** Угу.

**Fabio Margulies:** então essa vai ser uma premissa daquilo que a gente vai fazer aqui. Eh, então eu acho que o que a gente tem que ver é o que que a gente precisa construir aqui. Talvez esse orquestrador, migração para funding de algumas coisas, eh, e de repente também melhorar um pouquinho a forma como a gente faz as renegociações. Não adianta nada eu fazer uma renegociação, começar a fazer uma mudança no contrato, se ele não tiver bem conciliado, tiver divergência nos estoques,

**Elisa Basbaum De Souza Vieira:** Então,

**Fabio Margulies:** tá?

**Elisa Basbaum De Souza Vieira:** mas é aqui eu acho que entra esse ponto aqui que é a gente o o cliente pode fazer a solicitação porque o servic vai tá certo, né? Tipo, ele teve abaixo, ele registrou abaixo. A gente só precisa saber como avisar isso o fundo da mesma forma que a gente recebeu ela.

**Fabio Margulies:** Isso para quando mandar mandar bonitinho.

**Elisa Basbaum De Souza Vieira:** Exato. Так.

**Fabio Margulies:** Ja.

**Elisa Basbaum De Souza Vieira:** Eh, e aí aqui aqui é um exemplo, tá? Depois eu mando para vocês se dá para olhar, mas é um exemplo aqui de um recebeu pagamento, estruturou e quer cd, mas poderia ser o contrário, estruturou, receber um pagamento que CD ou enfim.

  
  

### **00:12:10**

  

**Elisa Basbaum De Souza Vieira:** Eh, aí aqui o que eu peguei, eu peguei as dúvidas que a gente tinha, eu peguei o que a gente fez de conversas e que a gente quer fazer, juntei a PI da a documentação da PI da Canastra e pedi pro Cláudio tentar responder para mim algumas dúvidas ou não. E aí ele deixou em cima aqui o que que a gente talvez precise validar com a canastra. Eh, eu acho que dá pra gente passar ali com o Moreira e Rodrigo, dá para dar uma lida também para ver se o que ele tá perguntando aqui realmente faz sentido, eh, ou não. Aí a Aurélio também, se quiser olhar. Mas basicamente do que a gente quer fazer, o que se as apsastra permitem a certo ponto, não certo ponto. E aí aqui eles colocou as dúvidas possíveis, tá? e coisas que a gente precisa definir internamente, que eu acho que é uma evolução do que do escopo que a gente defini seguir. Mas eu acho que seria isso. Então a gente evolui a comunicação no fundo, migrando para com a Canastra sendo o o inicial ali da da estratégia toda.

**Rodrigo Silva De Carvalho:** E aqui só um complemento, é uma provocação que já fazia um tempo que a gente vinha discutindo, Ana Lúcia, sobre o que é uma plataforma ou quais são as capacidades que essa plataforma deveria oferecer como funding num todo, né?

  
  

### **00:13:23**

  

**Rodrigo Silva De Carvalho:** E aí nas discussões ali com Moreira, com o próprio Manuel, isso aqui é um pontapé inicial para toda essa discussão. Claro que isso aqui casa lá com FINC cor que a gente vem falando, enfim, tem uma série de temas que vão convergir lá na frente,

**Fabio Margulies:** อ

**Rodrigo Silva De Carvalho:** mas aí a gente passa a olhar mais como plataforma e que tipo de capacidade ela tem que ter para atender o negócio,

**Aurelio Saraiva:** Так.

**Rodrigo Silva De Carvalho:** a operação que seja e claro, né, amarrar isso aqui com arquitetura que seja sustentável o suficiente.

**Elisa Basbaum De Souza Vieira:** Iso.

**Ana Lucia:** Nessa direção, eu sei que às vezes é desafiador, mas vale a gente conforme começar a aprofundar o desenho da solução e a implementação, entender como a gente deixa já alguns pontos adaptados a outros fundos. Então, é isso, né? como uma plataforma, a gente deveria ter as nossas capacidades agnósticas a fundo, mas sabendo que eventualmente a gente tem características diferentes em cada fundo que a gente vai precisar adaptar, só pra gente não tomar, só pra gente não correr o risco de escrever uma plataforma super em cima da canastra e que depois pra gente colocar outros fundos aqui, a gente tenha que reescrever tudo porque a gente não pensou antes, tá? Só esse ponto de atenção. M.

  
  

### **00:14:43**

  

**Elisa Basbaum De Souza Vieira:** Sim. Eh, eu acho que é isso. Se quiser a gente passa mais detalhado, mas eu acho que tá, não sei se tá todo mundo na mesma página que eu. Na minha cabeça era isso que fazia sentido. Eh, aí não sei. Tem pontos aqui que a Eu acho que aí é paraa validação. Eh, o que que a gente hoje o que a gente envia no KNAB é pouquíssima informação, tá? Tanto na prestação de contas quanto na sessão. Eh, essa renegociação não entrei, mas também não deve fugir muito. Na PI já são muito mais campos. Aí a gente vai ter um trabalho aqui para validar se todos esses campos que eles precisam a gente já tem for pronto, se a gente vai precisar evoluir alguma coisa para que esses campos sejam enviados. Eh, e aí a gente tem que entrar nesses discoveries para entender o quanto é fácil só essa fazer essa conexão ou se a gente vai ter que desenvolver mais coisas para começar a mandar essas informações, tá? Oi,

**Rodrigo Silva De Carvalho:** Eh,

**Elisa Basbaum De Souza Vieira:** Три.

**Rodrigo Silva De Carvalho:** eu só ia comentar sobre o que a gente fal começou falando na semana passada.

  
  

### **00:15:47**

  

**Rodrigo Silva De Carvalho:** Eu acho que vale a pena a gente reforçar, até porque isso precisa estar presente em todas as conversas, né, da tomada de decisão de de já migrar paraa API, mesmo sem ter resolvido todos os pontos ainda dentro de casa. Reforçando o que a gente falou na última agenda, isso resolve boa parte dos problemas, principalmente do lado da canastra. é um pré-requisito, né, para eles migrarem a plataforma do lado de lá, porque passam a não aceitar mais a comunicação via KNAB. E aí a gente tem que só tomar o cuidado de dentro de casa não parar por aí. O processo ele não é conclusivo só migrando paraa API. Tem o trabalho que precisa ser concluído aqui das dores que precisam ser resolvidas. Eh, e aí a integração com API é só o ponto de partida de todo esse trabalho, tá?

**Fabio Margulies:** Acho acho que a desculpa no vai lá. Yeah.

**Ana Lucia:** Não era alguns pontos que eu acho importante a gente ter alinhado, pensando de forma da estratégia. Era isso até que eu tava com dúvida se a gente tinha batido o martelo nesse ponto ou não. Se a gente entende que tem seu valor, a gente tomar para depois a gente arrumar toda essa estrutura ou se a gente ia resolver as coisas depois ir paraa PI, se isso tá fechado.

  
  

### **00:17:01**

  

**Ana Lucia:** Acho que esse é o primeiro ponto. Eu tenho uma lista aqui,

**Fabio Margulies:** resolver as resolver as coisas e ir paraa

**Ana Lucia:** tá?

**Fabio Margulies:** PI.

**Ana Lucia:** É que a falar do Rodrigo foi outra coisa.

**Elisa Basbaum De Souza Vieira:** É,

**Ana Lucia:** Então eu queria ent na minha cabeça esse ponto tava em aberto.

**Rodrigo Silva De Carvalho:** É, aí aí eu não tô na mesma página, então

**Ana Lucia:** É.

**Aurelio Saraiva:** Eh,

**Elisa Basbaum De Souza Vieira:** é que eu é que eu acho que aqui tem a decisão do que a gente pode fazer para já ter um

**Fabio Margulies:** que foi?

**Elisa Basbaum De Souza Vieira:** ganho contra o medo talvez a gente fazer a PI e isso não virar um ganho, o valor disso aqui se perder e a gente tem a chance de terminar. É isso,

**Fabio Margulies:** Eu acho, eu acho que tem,

**Elisa Basbaum De Souza Vieira:** Margon.

**Fabio Margulies:** tem coisa que é mandatória a gente evoluir e que não dá para fazer e sem talvez algumas coisas que a gente possa fazer depois. Eh, mas assim, historicamente, como acreditas funciona? Ah, vai lá e faz, depois a gente evolui. A gente sabe que não evolui depois. E aqui é processo crítico. Tem se d pau na sessão, a gente muda para PI.

  
  

### **00:17:55**

  

**Fabio Margulies:** Hoje, querendo ou não, eu tenho um time, eu confio que nesse time consegue na raça ali pedindo ajuda da Elisa, pedindo ajuda do Moreira e seja lá o que for, a gente consegue fazer as coisas acontecerem. Quando for por API, aí a gente vai ficar meio que na mão, tipo, eu não consigo gerar um arquivo aqui para mandar, a gente vai ficar abrindo o ticket e vai ficar demandando tecnologia. Entendo o que seria isso. Então essa é a minha preocupação. Acho que tem coisa assim que é mandatória, assim orquestração da ordem da do da da ordem lá que a Elise tava falando, eh, entender exatamente quais as informações que a gente precisa mandar. e de fato ter, por exemplo, eh, os motivos de fazer uma baixa, os motivos de acontecer, como que a gente vai obter esses retornos, como que a gente vai ler esses retornos, eh, para poder saber, para saber como tratar, o que que acontece em caso de exceção. Acho que a gente tem que ter tudo isso já desenhado pra hora que a gente fizer uma virada. Eh, não tô falando que a gente tem que ter estado da arte antes de migrar, mas é assim, não adianta a gente querer migrar se a gente não tiver comunicação em tempo real de como o contrato tá na série.

  
  

### **00:18:57**

  

**Fabio Margulies:** Vai dar m\*\*\*\*. gigantesca.

**Aurelio Saraiva:** Eh, e eu comentar aqui, talvez, acho que a gente tem que selecionar aí o o que o que que é prioridade, tá, pra gente migrar para para IPI e o que que o que não é, sabe? Eh, para mim não faz muito sentido a gente resolver todos os problemas de fund depois conectar IPI, sabe? a gente pode ficar meses aí e nunca sair do lugar para nunca achar que tá suficiente. Só que eu concordo também com o ponto aí de a dependência com com tecnologia, tá? Eh, eu acho que em nenhum MVP, quer dizer, nem MVP, tá? Mas em nenhuma entrega inicial, né? Eh, Fund vai ter 100% de autonomia também, tá? Então, a gente tem que ver onde que a gente quer começar a fazer uns testes, tá? o que que é pré-requisito essencial pra gente migar para IPI e trabalhar nesses essencial. Claro, a gente pode fazer as outras ainda que que impactam o dia a dia também, tá? Mas eh precisa tá bem mapeado isso, tá? Senão a gente não vai ser, a gente nunca vai poder usar IPI.

  
  

### **00:20:09**

  

**Rodrigo Silva De Carvalho:** E e aí eu acho que inclusive nós falamos na última agenda, né, tem uma parte que resolvida na própria Canastra que a gente ainda não conseguiu materializar isso. Não sei se a gente já recebeu, enfim, se isso tá escrito em algum lugar, mas são dois pontos de evolução aqui. Tem melhoria do lado de lá, tem o que o Aurélio falou e eu concordo bastante, tem alguns itens que do nosso lado seriam atividades predecessoras e aí tem que escolher exatamente quais são eles e aí a gente começa a virar. Acho que o único ponto que precisa est claro para todo mundo é que eh acho que o Aurélio confirmou isso na última agenda, para canastra é um shot, virou, não tem mais dois caminhos, não tem caminho alternativo, é API. E aí tá muito seguro do processo que a gente desenhou com o fluxo de PI.

**Fabio Margulies:** e virar toda junta.

**Elisa Basbaum De Souza Vieira:** Так.

**Fabio Margulies:** Yeah. né? Não é que dá para virar um começar com sessão e depois ir para pros outros. Tem que virar tudo

**Rodrigo Silva De Carvalho:** Isso é o processo inteiro.

**Aurelio Saraiva:** Sim,

**Elisa Basbaum De Souza Vieira:** Eh,

**Fabio Margulies:** junto.

**Aurelio Saraiva:** mas dá para mas dá para selecionar um fundo um fundo menor pro primeiro,

  
  

### **00:21:04**

  

**Elisa Basbaum De Souza Vieira:** M.

**Aurelio Saraiva:** tá?

**Fabio Margulies:** Não, isso, isso sim, isso,

**Rodrigo Silva De Carvalho:** Sì.

**Fabio Margulies:** e isso sim. Mas eu eu concordo com os de vocês. Não tô falando que a gente tem que resolver todos os problemas para depois migrar, que senão você vai migrar em 2050.

**Aurelio Saraiva:** Mam

**Fabio Margulies:** Concorda? Tem que ser o que que é o que que é fundamental. E assim, por isso que eu tá falando assim, é fundamental a gente fazer aquela parte da ordem de ter conexão com a Serc. eh de garantir que a gente tá lendo. Eh, eu acho que a gente vai ter, eu esperaria a migração para IDT para consumir, conseguir consumir informação para saber se tá tudo certo com aquele contrato lá para depois mandar. Eh, e tem mais alguns outros pontos que a gente falou ontem, né, Elisa?

**Elisa Basbaum De Souza Vieira:** É, eu ia botar um,

**Fabio Margulies:** Já teria algumas é matar

**Elisa Basbaum De Souza Vieira:** eu ia botar o temperinho aqui que tem um admin.

**Fabio Margulies:** o

**Elisa Basbaum De Souza Vieira:** A gente tem, eh, porque aí, por exemplo, tem, tudo bem,

  
  

### **00:21:52**

  

**Fabio Margulies:** admin.

**Elisa Basbaum De Souza Vieira:** tem dois fundos, tem o Tempos 4 e o tempos dois. O Tempos 4, acho que até onde eu sei, não tem contrato do adminho lá, então ele não entraria nessa história. Então, daria pra gente, por exemplo, começar caso decidido aqui pelo tempos 4, beleza? Mas a gente não para não vai fazer sentido. A gente quer matar o admin e a gente enfiar a PI de canasta no admin.

**Aurelio Saraiva:** Угуm.

**Elisa Basbaum De Souza Vieira:** a gente não vai fazer. Então a lógica é matou o admim. Quando eles tiverem aqui, a gente continua lá. E aí porque não dá pra gente, como é o shot, a partir do momento que a canastra migrar o tempo os dois, o admin comunicar nada de contrato que ainda estiver lá,

**Fabio Margulies:** É, mas isso isso eu entendi que tá endereçado e deve deve acontecer nas próximas semanas,

**Elisa Basbaum De Souza Vieira:** tá?

**Fabio Margulies:** mas também é isso, pré-requisitos assim fundamentais,

**Elisa Basbaum De Souza Vieira:** ไป

**Fabio Margulies:** orquestrador, admin, eh CERC e DT.

  
  

### **00:22:42**

  

**Fabio Margulies:** Eu entendo que a gente tem esses pontos que a gente de fato precisa e talvez mais alguns outros que a gente conversou ontem, né, Elisa, aqui que agora não vou lembrar de cabeça, mas é isso, tem algumas coisas e ver se tem todas as informações, né?

**Ana Lucia:** É nessa direção o que que eu acho que é importante a gente mapear, quais são essas coisas predecessoras? Algumas delas tm data, outras não. A gente e a gente entender esse bolo de coisas predecessoras mais API, nossa estimativa é qual? E a gente ter esse ponto que eu foi o Rodrigo que falou, acho que a lista de coisas que a canastra tá se propondo a resolver, entender se é suficiente com tudo isso que a gente tá falando ou se de repente inclusive tem algum ponto que ninguém ainda se atentou e que eles ainda precisam mexer do lado deles. Esse é um ponto. E aí tem um ponto que é pós migração. Ainda temos evoluções que nós vamos ficar aqui trabalhando em cima disso porque são importantes por motivo X, Y, Z. inclusive pensando depois em a gente tombar outras outras administradoras para cá. Eh, beleza. Falamos disso. O outro ponto que eu ia perguntar, eu acabei já falando, mas que E era para entender se a gente teve alguma conversa alto nível de solução já assim, se a gente tem um cheiro de tamanho disso que a gente tá falando e por vou trazer aqui.

  
  

### **00:24:11**

  

**Ana Lucia:** Argulhes me sinalizou, sexta-feira da semana que vem vai ter uma conversa, Sérgio, Érica e Canastra. E a gente precisa dar uma visibilidade para pros dois antes disso, até porque é aquele ponto que a gente falou, em algum momento do universo existia uma expectativa do mês de agosto. Até o momento, né, o que a gente tá sinalizando é agosto não vamos chegar, mas a gente precisa devolver o quando e esse quando, por e qual que é o plano. Então assim, dados timings, a gente precisaria ter alguma coisa, eu acho que estourando até final de terça para eu conseguir juntar essa visão de vocês com as outras frentes, porque aí o Sérgio e Érica vão querer ver todas as frentes, né, Margulhos, pelo que a gente tava falando, para que eu, Margulhes, Igor aqui, a gente consiga levar a mensagem para essa galera do que que que caiu do roadmap, o que que realmente a gente manteve, qual é o nosso plane planejamento, quais são as dores para eles verem isso com alguma antecedência também antes da reunião deles com a Canastra para eles se prepararem paraa agenda e não ficar muito em cima, tá? Yeah.

**Fabio Margulies:** E echo assim, Aurélio tava Aurélio tava na nas reuniões, aí até entendeu o que que ele tinha entendido, assim, entendeu que o que a gente tava colocando de pressão é para Canasta entregar até final de agosto as melhorias.

  
  

### **00:25:46**

  

**Fabio Margulies:** Eh, e a gente obviamente também tem algumas coisas que a gente começou a fazer do nosso lado e que a gente tá evoluindo. Eh, mas a integração com API era alguma coisa inviável de fazer, até porque tinham algumas coisas, algumas dependências que a gente precisava. Uma delas é eles sinalizar a integração lá com com Serk, a outra era o time de BP acabar a o o esse discovery que a gente fez, que é e toda essa parte do de como a orquestração deveria ser feita, que eu tinha um BP que foi atrás e levantou, porque a gente tava pensando um monte de coisa, tentando fazer um monte de teste no nosso time de lá de funding ops e nada dava certo, sempre travava. foi quando a gente descobriu que, opa, o que a gente não tá fazendo direito é que a gente tá mandando contrato que não deveria, né? Eh, então tem um monte de dependências, um monte de eh eh de assuntos que a gente foi fazendo, foi entendendo como que funcionaria, o que que deveria ser feito, inclusive ao longo desses últimos meses, como que a SERC funciona. A gente aprofundou tentando fazer o trabalho do do dos fundos, eh, para conseguir melhorar o funcionamento de CERC. Então tem um monte de coisa, não assim é irreal achar que em agosto a gente ia ter uma PI integrada.

  
  

### **00:26:52**

  

**Fabio Margulies:** Talvez seja o que esteja na cabeça da Érica. Que tava na cabeça da Érica, que eu já falei quem é. Não tem como. Mas é isso, é só levar uma

**Aurelio Saraiva:** M.

**Fabio Margulies:** data.

**Elisa Basbaum De Souza Vieira:** Só só a data. Eh, eu vou, eu acho que para terça-feira com isso aqui que eu mostrei para vocês, eu acho que a gente tá na mesma página do onde a gente quer chegar com com isso aqui que a gente tá fazendo. Aí eu consigo pegar ali o Moreira pra gente discutir melhor aí um pouco mais no esforço, o que que é o feeling do que que a gente precisa fazer e também essas ordens. Aí a gente consegue também tentar entender. Ai Margulhes, se você puder me ajudar nessa parte do que que precisa oficialmente, o que que é pode ser um pouco depois, sabe? Essa exatamente o que você falou,

**Fabio Margulies:** Isso, isso que ia falar.

**Elisa Basbaum De Souza Vieira:** cerc

**Fabio Margulies:** Isso que eu falar exatamente isso. Seg, vamos segunda-feira,

**Elisa Basbaum De Souza Vieira:** etc.

**Fabio Margulies:** eu, você, o Bruno e o Rafa, a gente mata isso e desenha exatamente tudo aquilo que é pré-requisito que a gente precisa, a ordem de prioridade daquilo que a gente entende e aí na terça-feira consegue pegar esse cheiro o pessoal

  
  

### **00:27:53**

  

**Elisa Basbaum De Souza Vieira:** Tá beleza. É, eu posso, eu eu vou eu já falo com o Moreira, ele já vai dando uma umas pensadas aqui. Eu já mandei isso para ele, inclusive. E aí a gente consegue chegando no do tamanho do problema e aí na ordem e aí a gente acho que sai no outro lado com com prazo para terça-feira.

**Aurelio Saraiva:** Tá. Eh, bom,

**Elisa Basbaum De Souza Vieira:** Par

**Aurelio Saraiva:** eu levantar só para cumprimentar ali o o a visão do do bagulho, né? Eh, a expectativa era que a Canastra resolvesse, tá? E a gente resolvesse problema da canastra. Eh, eu sinalizei em em algumas reuniões que pra gente só faz sentido conectar com a IPI se eles resolverem o problema da ACERC, porque se eles não resolveram para da CERC pra gente receber sincronização de tudo que aconteceu lá, eh, eu só vou transferir o problema de do Kinabre para IPI, tá? Então assim, para mim era um pré era pré-requisito e tava lá uma uma briga para saber quem que quem que assumiria o custo, né, da do do problema com a CERC, né, Margolas.

  
  

### **00:29:00**

  

**Aurelio Saraiva:** E só que eh um ponto também é que na visão da canastra, minha percepção, tá? é que eh muitos problemas eles estão prometendo que resolveria na migração da de plataforma, tá? O que não tá claro, tá? Eh, pelo menos na lista lá, quais dos problemas eh relacionados à migração que resolveria e quais eh é algo que a gente conseguem fazer a nível de processo, tá? Isso não tá muito claro no nos documentos de de problema, né? O que que o que que realmente da lista de todos os problemas levantados, o que que a a migração ela vai resolver e vai ser postergado, né?

**Fabio Margulies:** A gente pode perguntar hoje.

**Aurelio Saraiva:** Uhum. Pode

**Ana Lucia:** Era isso que eu ia falar.

**Aurelio Saraiva:** ser.

**Ana Lucia:** Acho que o foco da agenda hoje a gente podia fazer isso,

**Fabio Margulies:** hoje.

**Ana Lucia:** passar com eles o que que independe da migração e o que que depende Yeah. dizer que a gente ainda tá trabalhando nos nossos levantamentos aqui, etc. pra gente tentar até o meio da semana que vem ter uma coisa um pouco mais palpável para compartilhar com eles. Aí, Elisa, a lista de dúvidas, não sei se você quer aproveitar e repassar, porque eu acho que isso a gente podia endereçando assim que com eles e até usar essa lista de dúvidas como pauta da agenda de quarta com eles, que é aquela agenda mais tática operacional, até pra gente ir aproveitando essas agendas com eles para começar a tirar algumas dúvidas.

  
  

### **00:30:38**

  

**Ana Lucia:** M.

**Fabio Margulies:** Pessoal, eu vou, eu tenho uma agenda agora e Canastra.

**Elisa Basbaum De Souza Vieira:** О.

**Fabio Margulies:** Eu vou ter que, Elisa, eu vou puxar o papo uma hora na segunda-feira pra gente falar e matar todos esses pontos para que a gente consiga dar esse próximo passo, tá? E ho e hoje a gente pergunta para eles também tem reunião é 2:30, né? Nossa, o Gainol até perguntou se vai ter a reunião.

**Elisa Basbaum De Souza Vieira:** Ja.

**Fabio Margulies:** Vou responder para ele. Vai ter. E aí? Aí na terça-feira a gente já tem, na segunda-feira a gente já tem tudo, tudo precisaria e aí você vai te ver, levanta as dúvidas. Se tiver alguma dúvida que precisa de mim, eu me manda no Z, eu respondo.

**Elisa Basbaum De Souza Vieira:** Ja.

**Fabio Margulies:** Pode ser,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Fabio Margulies:** mas eu tenho que ir agora.

**Elisa Basbaum De Souza Vieira:** Não, beleza. As dúvidas aqui é mais sobre a canastra, as que estão aqui, que é o que o Cloud não concluiu com as documentação dele.

**Fabio Margulies:** Tá

**Ana Lucia:** É, mas é isso que eu tava falando.

  
  

### **00:31:33**

  

**Ana Lucia:** Quer quer abrir de novo?

**Elisa Basbaum De Souza Vieira:** Uhum. Ah, tá.

**Ana Lucia:** a gente repassa e aí se a gente tiver mais alguma dúvida paraa canastra,

**Fabio Margulies:** bom.

**Elisa Basbaum De Souza Vieira:** Ó.

**Ana Lucia:** de repente a gente consolidar num e-mail e mandar para eles e falar: "Olha, gente, já formatou esses pontos para conversar na quarto, na agenda de quarto, alguma coisa assim, sabe? M.

**Elisa Basbaum De Souza Vieira:** Tá, tá.

**Fabio Margulies:** Tá beleza.

**Elisa Basbaum De Souza Vieira:** Eh,

**Fabio Margulies:** Eu eu vou eu vou indo. Valeu, pessoal. Qual que vocês avis?

**Elisa Basbaum De Souza Vieira:** valeu. Aí, movimento se é predominantemente assíncrono. Segundo a documentação, aparentemente sim. Eh, mas aí avalidar isso. Eh, liquidação das condições antigas e uma reestruturação precisa estar previamente confirmada ou é processada a mesma operação que cria as novas condições? Esse eu vi, é porque você podia mandar uma baixa com uma RENG, pelo que eu entendi, na mesma PI, se eu não me engano. Aí é meio que tipo precisa ser ou não, eh, algo desse gênero.

  
  

### **00:32:29**

  

**Elisa Basbaum De Souza Vieira:** Eh, acho que isso é importante também, que é o ponto do tipo se deu errado ou não, né? se a gente tem essa informação, a CERC, que acho que é o ponto principal de todas as discussões aqui, eh, como é que vai vir essa informação e como é que ela vem, chega pra gente a gente porque eles falaram que vão desenvolver e vão terminar, porque pelo que eu sei dessa história da CERC, é porque a Canasta tentava registrar na CERC, dava Right. erro e eles não faziam nada a respeito, eles nem viam que dava erro. É isso, né, Aurélio? Você não sei se vai

**Aurelio Saraiva:** Eh, é isso, sabe?

**Elisa Basbaum De Souza Vieira:** disso.

**Aurelio Saraiva:** Eles fazziam a operação e depois eh eh faria fazia a consulta manualmente e atualizava os sistemas internos, tá? E aí o que eles estão tentando fazer é receber,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Aurelio Saraiva:** parece que alguma informação, isso que eu entendi, tá? Eu não entrei muito em detalhe nesse ponto porque eu não conversei com a CERC, eh, que para eles se conectar em real time com a CERC para CC devolver todos os status de tudo que aconteceu, né, eh, das operações, eles registraram internamente em si, tá?

  
  

### **00:33:37**

  

**Aurelio Saraiva:** Então, preciso disso aí. Eh, só que pelo que eu entendi, eh, isso tem um custo altíssimo de valor por ano para da canacha com a CERC e por isso que tá nesse embrolho todo aí de priorização, tá? Assim, para Creditas, tá, Elisa?

**Elisa Basbaum De Souza Vieira:** Ah.

**Aurelio Saraiva:** Eh, TERC é transparente, tá? Creditas não conhece CERC, tá? A gente só tem o status da canastra. A canastra vai dizer assim, ó, tá OK ou não tá OK? Tá. O ponto é o OK da Canastra. Eu preciso que o OK da Canastra esteja sincronizado com a CERC,

**Elisa Basbaum De Souza Vieira:** Isso é é que o Margolhes trouxe um ponto ontem, Margiles ou Rafa,

**Aurelio Saraiva:** tá?

**Elisa Basbaum De Souza Vieira:** que justamente por essa discussão de quem é seu dono dessa história com a Serg era se a gente se eles iam só enviar pra gente e a gente ia ter que tipo entender o que a o que a CERC falou e resolver o problema da CERC que a Cerk tá trazendo ou se a canastra ia pegar esse coisa, informar pra

  
  

### **00:34:34**

  

**Aurelio Saraiva:** Não é tudo, é tudo da canasta,

**Elisa Basbaum De Souza Vieira:** gente.

**Aurelio Saraiva:** tá? a gente não conhece a CERC, a gente não integra com a CERC, não se comunica e não escuta nenhum tipo de evento, tá? Então esse é o problema da canastra com a SEC, né?

**Elisa Basbaum De Souza Vieira:** É,

**Aurelio Saraiva:** E aí uma vez que eles resolvam aí, né? A canastra vai devolver para acreditas, olha, eh, tá sincronizado ou não tá sincronizado,

**Ana Lucia:** Eu acho que a gente não deveria se meter no meio desse processo.

**Elisa Basbaum De Souza Vieira:** mas aí não vai ter uma informação.

**Aurelio Saraiva:** né?

**Elisa Basbaum De Souza Vieira:** Ah, não, não que a gente vá,

**Ana Lucia:** A responsabilidade

**Elisa Basbaum De Souza Vieira:** não que a gente vá conectar com a CERC, mas é que,

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** Uhum.

**Elisa Basbaum De Souza Vieira:** por exemplo, se o erro da CERC for culpa nossa, porque a gente que não não enviou uma informação direito para Canastra con

**Ana Lucia:** Aí tem que devolver um erro com o motivo pra gente

**Elisa Basbaum De Souza Vieira:** lá,

**Ana Lucia:** poder reenviar.

**Aurelio Saraiva:** Isso tá dentro,

  
  

### **00:35:17**

  

**Elisa Basbaum De Souza Vieira:** tá?

**Aurelio Saraiva:** tá dentro do scopo, tá?

**Ana Lucia:** Aquela

**Aurelio Saraiva:** Eles tm que devolver o realmente o motivo aí, tá? Eh, a gente tem que avisar ali o que que deu de errado na no problema. O problema foi uma parcela que tava divergente,

**Elisa Basbaum De Souza Vieira:** Pronto.

**Aurelio Saraiva:** um contrato que tava no meio de uma transição para outro fundo, né? Coisas assim.

**Elisa Basbaum De Souza Vieira:** Então aí então independente de ser certo que se for qualquer tipo de problema pra gente deveria ser totalmente transparente. Quem falou o problema não importa, o importa é que estaria falando.

**Aurelio Saraiva:** Quem falou para não reporter isso.

**Elisa Basbaum De Souza Vieira:** Exato. Tá bom. Eh, aí aqui acho que é o tempo, né, que acho que a gente até falou uma vez, ah, podia ser minutos, podia ser horas, então, tipo, a partir do momento que eu enviei, quanto tempo vocês vão demorar para falar de volta que que deu certo ou deu errado. Eh, a parte de caso A gente se eles a gente não, a gente tem que ficar aguardando ou a gente pode perguntar para eles, né, tipo, chamar lá para ver se alguma coisa funciona ou não.

  
  

### **00:36:08**

  

**Elisa Basbaum De Souza Vieira:** Eh, um reenvio de notificação, cancelamento da da sua movimentação, ah, eu acho que limite de volume e tal. Eh, e aqui é que acho que é o ponto de algum uma falha e etc, que como é que a gente atua caso a gente mande alguma coisa e dê problema. Não sei se vocês pensam em outras coisas que poderiam estar nesse meio neste primeiro momento.

**Ana Lucia:** ambiente de teste com eles. A gente já tem isso bem alinhado, Aurélio. Eles têm um ambiente de sandbox, alguma coisa. É um ambiente estável, é o ambiente de stage deles.

**Aurelio Saraiva:** Eh, tem sim, tá? Eh, bem lembrado que eu tenho que eu vou passar as credenciais, não sei se eu já passei já. Eu acho que eu passei pro Manu, não sei, ou pro Moreira, tá? Mas eu vou passar para você e o Rodrigo, que vai est à frente desse ponto também para você ter e distribuir para quem precisa, mas tem um ambiente de este, tá? Eu tenho os credenciais aqui para simular, tá? o processo,

**Rodrigo Silva De Carvalho:** Boa.

**Elisa Basbaum De Souza Vieira:** É,

**Aurelio Saraiva:** tá?

  
  

### **00:37:14**

  

**Elisa Basbaum De Souza Vieira:** eu mandei a doc pro Moreelha já, mas quase para testar ele vai se divertir.

**Aurelio Saraiva:** Tá? Eh,

**Elisa Basbaum De Souza Vieira:** M.

**Aurelio Saraiva:** outra pergunta que eu acho que a gente tem que fazer, eh, não tá, por exemplo, de todos os problemas que existem de Creditas e Canastra, o que que eh quais são o que eles têm autonomia para resolver sem imigração e quais são dependência da migração, tá? Eu acho que isso não tá claro no nos documentos de de atividades, porque sem isso não dá pra gente eh até eh identificar qual que é o nível de urgência aqui, porque se a maioria dos problemas tá vinculado à migração de plataforma, né, a o nível de urgência muda, sabe? Então, eh,

**Elisa Basbaum De Souza Vieira:** É,

**Aurelio Saraiva:** a gente precisa ter claro o que que é isso, qual qual que é a diferença, né?

**Elisa Basbaum De Souza Vieira:** é, o que eu descobri que aí explica a grande parte dos nossos programas com eles, é que eles têm três plataformas, tá? Então, a gente comunica com uma que se comunica com a outra, que aí se comunica com a outra lá dentro. Então, assim, imagina como essa informação não se passa.

  
  

### **00:38:21**

  

**Elisa Basbaum De Souza Vieira:** Aí, por isso que os cursódium somem, por isso que as informações somem. Mas eu acho que é válido perguntar para eles exatamente uma lista detalhada do que que a gente vai ter solucionado ou não e o que que é culpa nossa, né, no caso. Mas é uma loucura. de três plataformas,

**Aurelio Saraiva:** É,

**Elisa Basbaum De Souza Vieira:** imagina para controlar um

**Aurelio Saraiva:** é, ele ele já ele tem a lista, tá, de atividades em si,

**Elisa Basbaum De Souza Vieira:** contrato.

**Aurelio Saraiva:** tá? Eu acho que a gente pode se basear pela lista de atividades que foi, né, negociado entre Canasta e Creditas, tá? Eh, na planilha, eh, eu não sei se eu te passei, eu passei para para analô, né,

**Elisa Basbaum De Souza Vieira:** Era o Excel.

**Aurelio Saraiva:** o o Excel,

**Ana Lucia:** Ja.

**Elisa Basbaum De Souza Vieira:** M.

**Aurelio Saraiva:** né? né?

**Elisa Basbaum De Souza Vieira:** Sim, passou.

**Aurelio Saraiva:** Tá. É, eu acho que naquele Excel a gente pode ver o que que é endereçado da migração,

  
  

### **00:39:00**

  

**Elisa Basbaum De Souza Vieira:** Passou.

**Aurelio Saraiva:** o que que é endereçado só entre eles e acredita e processo,

**Elisa Basbaum De Souza Vieira:** Tá mais algum

**Aurelio Saraiva:** tá?

**Elisa Basbaum De Souza Vieira:** ponto?

**Ana Lucia:** Não, aí eu vou fazer isso na segunda-feira eu vou tirar um focus time para conseguir tentar todo pegar todos os materiais que já criamos até este momento, tentar fazer um resumo de todas as frentes que a gente discutiu. O que que a gente tá endereçando, não ou não. O que eu vou precisar de ajuda, Elisa? E pode ser uma mensagem no Slack, não precisa ser nada super estruturado. Aí eu me viro para estruturar. É a lista de coisas que tavam no roadmap de otimização de sessão e que não tem a ver com isso e que fica para quando der, porque a gente colocou essas coisas na frente, tá? Só para deixar bem claro pra galera assim, ó. O roadmap até então de otimização de sessão era esse. Tivemos essa conversa. Agora o roadmap está assim e tais coisas foram movimentadas para um dia, quem sabe, talvez.

**Elisa Basbaum De Souza Vieira:** Ó, é, eu vou até precisar rever porque se a gente conserta isso aqui com a canastra, parte do que a gente ia fazer daquela parte de conciliação de estoque, né, da visão de concil de estoque perde um pouco da força, porque era essa conciliação era justamente para ver os problemas que são causados pelos kinabs. Então, eh, eu vou rever um pouco aí eu te mando porque o pós eu acho que seguiria que a sessão por um clique ainda continuaria, mas eu te mando sim.

**Ana Lucia:** Tá bom.

**Elisa Basbaum De Souza Vieira:** Acho que é isso. Eu vou mandar para vocês também isso aqui. Eh, tem assim e tem como documento escrito. O Cloud fez as duas versões. Eu posso mandar para vocês as duas. Eh, e aí você pode usar para para sua do seu documento, né, Lu?

**Ana Lucia:** Tá bom, fechou. Ganhamos uns minutinhos antes de entrar lá com a canastro. Beleza, valeu gente.

**Aurelio Saraiva:** Ho. Ciao. Oh.

**Rodrigo Silva De Carvalho:** Valeu. Até mais.

  
  

### **A transcrição foi encerrada após 00:41:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr