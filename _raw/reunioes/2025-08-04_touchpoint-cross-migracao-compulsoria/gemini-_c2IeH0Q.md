# ð Anotações  

 4 de ago. de 2025

## Touchpoint Cross - Migração Compulsória

Convidados [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Vanessa Tsubone](mailto:vanessa.tsubone@creditas.com) [Iarema De Lima Soares](mailto:iarema.soares@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Carine Alexandra Rio Grande Esnaola](mailto:carine.esnaola@creditas.com) [Isabela Machado](mailto:isabela.machado@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Luiz Santos](mailto:luiz.santos@creditas.com.br) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com) [Hudson Silva](mailto:hudson.santos1@creditas.com) [Isabelle Baldussi Chagas](mailto:isabelle.chagas@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Marcos Borba](mailto:marcos.borba@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Walkirya Silva](mailto:walkirya.silva@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com.br) [André Paz](mailto:andre.paz@creditas.com) [Guilherme Ryu Kobori](mailto:guilherme.kobori@creditas.com) [Danilo Souza](mailto:danilo.souza@creditas.com) [~~Natalia Inhauser~~](mailto:natalia.inhauser@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Maria Luíza Amado Servilhano~~](mailto:maria.servilhano@creditas.com) [~~Valdeli Moscatelli~~](mailto:valdeli.moscatelli@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Ivan Domingos Francisco~~](mailto:ivan.francisco@creditas.com)

Anexos [Touchpoint Cross - Migração Compulsória](https://www.google.com/calendar/event?eid=NDZkcmdmN3RlczgyamYzbDQ1OWN0bGd1ampfMjAyNTA4MDRUMjAzMDAwWiBodWRzb24uc2FudG9zMUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.ie2oto2a8udv) 

  

### Resumo

Isabelle Baldussi Chagas e Hudson Silva discutiram a criação de uma API para corrigir problemas de status e valores em contratos, enquanto Marcos Borba explicou a necessidade de chamar duas APIs da Data Prev para averbar contratos. Foi decidido estender o prazo para as correções até quarta-feira, e o tema da alteração do tipo de produto foi identificado como um *blocker* para o dia 20, que pode ser migrado após a averbação. A equipe de Hudson Silva e Elisa Basbaum De Souza Vieira levantou preocupações sobre a data de vencimento dos contratos e propôs opções para lidar com elas. Marcela Mele Lucato Siffert informou que alguns contratos não poderão ser migrados para o Finops, e Rafael Macedo e Guilherme Ryu Kobori discutiram a dificuldade em identificar se um contrato está no MDO ou no admin, sugerindo a criação de uma marcação para auxiliar a consulta. Finalmente, Rafael Macedo, Sérgio Orugian Scudelari Telles e Isabela Machado discutiram a necessidade de uma API para exclusão de contratos quitados na Data Prev.

### Detalhes

  - **API para Correção de Dados de Contrato** Isabelle Baldussi Chagas e Hudson Silva discutiram a criação de uma API para corrigir problemas de status e valores em contratos ([00:00:00](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.86kunlxkb1up)). Hudson Silva explicou que a API refletirá os status e valores corretos, abrangendo tanto os problemas existentes quanto a atualização dos dados do contrato ([00:02:10](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.5wz9xrco4whr)). Rafael Macedo levantou a questão de status de pagamento em contratos que aparecem como pagos no admin, mas em aberto no MDO, o que Hudson Silva esclareceu que se refere a status de contrato em nível de contrato, não de parcela ([00:01:13](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.vzaj3nns0czf)).
  - **Ações de Contratos e Prazo de Correção** Isabelle Baldussi Chagas destacou a necessidade de criar uma API para atualização dos dados de contrato e aguardar o manual em ambiente de homologação para testes. Hudson Silva mencionou que esta API resolverá tanto os problemas de status e valores quanto a atualização dos dados, e Isabelle Baldussi Chagas concordou em agrupar as ações relacionadas ([00:00:00](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.86kunlxkb1up)) ([00:02:10](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.5wz9xrco4whr)). Foi solicitado estender o prazo para as correções até quarta-feira, sendo que o prazo original era até hoje ([00:00:00](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.86kunlxkb1up)).
  - **Verificação de Contratos na Data Prev** Marcos Borba explicou que, para averbar os contratos na Data Prev, será necessário chamar duas APIs que eles disponibilizaram: uma para consulta da matrícula e outra para de fato tombar o contrato ([00:04:41](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.xe2ubmhhgpkh)). Ele também mencionou que a implementação pode começar assim que a API estiver pronta. Isabela Machado questionou se não haveria necessidade de criar nada antes para averbar o contrato, e Marcos Borba esclareceu que se trata apenas de imputar os dados para a Data Prev ([00:03:20](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.3y370ajfd212)).
  - **Alteração do Tipo de Produto** A ação de alterar o tipo de produto ligado para o novo foi discutida. Hudson Silva mencionou que essa ação está relacionada a Billing e Elisa Basbaum De Souza Vieira explicou que envolve a emissão de um evento para que a mudança seja refletida em outros sistemas, para que o pessoal de analytics tenha uma visão atualizada ([00:05:40](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.mdnvc5yssfl4)). Guilherme Moreira perguntou se essa mudança seria um *blocker* para o dia 20, e Hudson Silva confirmou que sim, entendendo que pode ser migrada após a averbação ([00:06:40](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.10armkti0nw4)).
  - **Data de Vencimento de Contratos** A equipe discutiu a questão da data de vencimento dos contratos, especificamente a decisão de manter a data de vencimento do dia 10 para contratos legados, a menos que uma nova portaria permita alterações que resultem em aumento do valor da parcela para o cliente ([00:10:30](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.t0ce6ql89a4s)). Hudson Silva e Elisa Basbaum De Souza Vieira levantaram preocupações sobre a isenção de encargos de atraso e apresentaram duas opções para lidar com as datas: criar uma segunda data de vencimento ou forçar a alteração das datas em *servicing* ([00:11:25](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.9j6lxau0we07)).
  - **Propostas para Gestão de Datas de Vencimento** Elisa Basbaum De Souza Vieira apresentou duas opções para gerenciar as datas de vencimento: criar uma segunda data de vencimento para contratos ativos, o que implicaria perda de juros por 10 dias, ou forçar a alteração de todas as datas em *servicing*, o que Rafael Macedo e Isabela Machado desaprovaram devido aos impactos em cálculos e fundos ([00:12:38](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.a10qeonb2itk)). Rafael Macedo sugeriu que a primeira opção era preferível e que o tema deveria ser aprofundado, comparando-o com lógicas já existentes no Fidicangá ([00:16:06](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.i5rncju5rvcu)).
  - **Manutenção de Contratos no Admin** Marcela Mele Lucato Siffert informou que alguns contratos, aproximadamente 3.000, não poderão ser migrados para o Finops devido a incompatibilidade sistêmica e permanecerão no admin ([00:20:10](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.lrds3t8snr24)). Guilherme Ryu Kobori explicou que o desafio é registrar o histórico de pagamentos de contratos que já tiveram parcelas pagas, e que não há APIs ou viabilidade para isso ([00:21:29](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.tz32p1ifsejq)). Isabela Machado destacou que o objetivo final é desativar o admin, mas compreendeu que a manutenção desses contratos no admin será uma solução temporária ([00:23:54](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.jmfcjqxjskmy)).
  - **Emissão de Evento de Repasse** Elisa Basbaum De Souza Vieira esclareceu que a ação de "emitir evento de contratos que não foram identificados" se refere a informar o admin para conciliação dos repasses, sem relação com *loan* ([00:25:51](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.vwskwfqq60xd)). Rafael Macedo questionou o prazo, preocupado com informações de repasse chegando antes do previsto, como ocorreu no passado ([00:26:56](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.p7jbw8blcpur)). Elisa Basbaum De Souza Vieira afirmou que esta é a última iniciativa em termos de prioridade, mas que as informações de repasse não serão perdidas ([00:28:08](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.as9cxf2nvehw)).
  - **Geração de Eventos e Processo de Conciliação** Elisa Basbaum De Souza Vieira explicou que a escrituração não é confiável e não está sendo usada, portanto, não é possível gerar eventos para ela, mas que será passada para o Finops quando este começar a usá-la ([00:28:54](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.qsghiysuim1b)). Rafael Macedo levantou a questão da necessidade de ajustar o fluxo de conciliação para o novo consignado devido a mudanças nos horários de emissão de *Kinabs* e aprovação de repasses ([00:47:23](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.wdddmrpk7xbj)) ([00:49:25](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.y78t9z9fmwmb)). Elisa Basbaum De Souza Vieira marcou uma reunião para discutir isso ([00:48:23](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.ifeywwc79lsb)).
  - **Identificação de Contratos no MDO ou Admin** Rafael Macedo expressou a dificuldade em identificar se um contrato está no MDO ou no admin ao pesquisar, sugerindo a criação de uma marcação para auxiliar a consulta ([00:31:41](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.xx1whbsgdgi)). Guilherme Ryu Kobori explicou que durante os dois meses de transição será necessário consultar primeiro no admin, e que após a transição, os contratos invalidados que foram para o Finops podem ser marcados. Isabela Machado ressaltou que esse ponto é crucial para a conciliação e a experiência do usuário ([00:32:48](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.fjugx74meink)).
  - **Fechamento para Baixa de Parcelas** Marcos Borba esclareceu que a ação de "criar fechamento para dar baixa nas parcelas recebidas" envolve a mudança na conciliação para ser baseada nos eventos gerados pelo time de Billing ([00:33:52](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.ge7gsrh6jltx)). O prazo para essa ação seria no máximo até novembro, quando os primeiros pagamentos começarão a ser recebidos na Data Prev ([00:34:55](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.it1vpie5lwps)).
  - **Encaminhamento de Contratos para Data Prev** Marcos Borba reforçou que o encaminhamento de contratos para a Data Prev é uma ação necessária e deve ser feita antes, principalmente para os contratos reestruturados, que precisam ser definidos antes de serem migrados ([00:36:06](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.ddm2o323dbr8)). A ação dependerá das definições do grupo de trabalho sobre os contratos estruturados e não estruturados ([00:37:15](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.4izzu09h08bs)).
  - **Marcação de Contratos no Admin e Finops** A criação de uma marcação para contratos que são administrados no admin e não no Finops foi discutida como uma forma de diferenciar os contratos. Marcos Borba e Guilherme Ryu Kobori explicaram que será necessário marcar os contratos que serão invalidados após a migração para o Finops e os que continuarão ativos no admin. Embora o prazo ainda não esteja definido, a ação é esperada para acontecer após a carência, a partir de novembro ([00:38:16](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.38gt1wsiarwe)).
  - **Marcação de Pagamento PFPJ** Isabela Machado e Rafael Macedo enfatizaram a importância de manter a marcação de pagamento PFPJ, já que o admin possui origens de pagamento bem definidas, o que é crucial para análises e conciliação ([00:39:22](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.x6gsy4qszyxf)). Elisa Basbaum De Souza Vieira explicou que isso envolverá a criação de duas novas colunas na tabela, uma para o meio de pagamento (boleto, Pix, TED) e outra para o pagador, e que futuramente poderá ser implementado no MDO ([00:40:51](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.jl1lecpny0uf)).
  - **Exclusão de Contratos Quitados na Data Prev** Rafael Macedo destacou a necessidade de uma API para exclusão de contratos quitados na Data Prev, seja por quitação antecipada ou chegada à última parcela de cobrança, para evitar cobranças indevidas ([00:43:54](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.ti8cv4xhayz5)). Sérgio Orugian Scudelari Telles e Isabela Machado reforçaram que essa exclusão é para quitações gerais e é importante para contratos legados, que têm um volume expressivo ([00:45:00](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.oxjkm2inieit)). O time responsável por essa ação será o de benefícios, sem prazo imediato definido ([00:46:01](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.4s8lzyzcy8bi)).
  - **Marcação de Migração para Data Prev** Isabelle Baldussi Chagas mencionou que para contratos que vão para o Finops e serão migrados para a Data Prev, será preciso criar uma marcação no Finops para evidenciar o que já foi migrado. Guilherme Moreira levantou a dúvida se o time de benefícios realizaria a averbação e o time de LAN controlaria essa informação ([00:52:38](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.vrsowq2140v3)).
  - **Antecipação de Parcelas e Cancelamento de Contratos** Discutiu-se a necessidade de abordar como lidar com a antecipação de parcelas durante o período de migração ([00:55:14](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.emdtty8t0wcu)). Também foi levantada a questão do cancelamento de contratos pós-migração, especialmente aqueles com pagamentos na folha de setembro que vencem em
  - **Grupos de Trabalho** Isabelle Baldussi Chagas propôs discutir os grupos de trabalho, começando pelo tema dos "rescindidos" ([00:57:49](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.gn6ofo1zipru)). Isabela Machado e Elisa Basbaum De Souza Vieira debateram a inclusão de benefícios e collections na discussão, com Isabela Machado sugerindo que o foco principal seria a parte de benefícios e a possibilidade de impacto em collections. Marcos Borba expressou preocupação sobre a viabilidade de incluir os rescindidos no lote atual devido à falta de vínculo ([00:58:56](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.5vxayhnzm2n0)).
  - **Estratégia para Re-empregados** Isabela Machado explicou que o compromisso com Sérgio é tentar incluir os re-empregados, mesmo que a expectativa seja de um resultado negativo. Ela enfatizou a importância de fazer o teste com o mínimo esforço, mantendo-os no sistema "admin" inicialmente e planejando as próximas etapas caso a tentativa seja bem-sucedida. Marcos Borba concordou com a abordagem de testar para evitar ignorar as orientações anteriores ([01:00:11](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.a9xdttkkjbgx)).
  - **Gestão de Carência e Aplicativo** Isabelle Baldussi Chagas trouxe a questão da gestão de duas parcelas de carência no sistema "admin", sugerindo que o fórum apropriado seria com os times de benefícios e collections. Isabela Machado mencionou que o problema do cliente que paga a parcela mas aparece como inadimplente no aplicativo precisa ser resolvido, talvez alterando o status para "em validação" ou "em aberto" em vez de "em atraso" ([01:01:13](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.phpd4yx7oyj)). Elisa Basbaum De Souza Vieira observou que a alteração da regra de atraso afetaria a reflexão no aplicativo ([01:02:32](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.z6bya8vqc19j)).
  - **Impacto do Vencimento no Dia 10** Isabela Machado sugeriu que o impacto do vencimento no dia 10 é um ponto crítico que afeta tanto o aplicativo quanto as estratégias de cobrança e recuperação ([01:02:32](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.z6bya8vqc19j)). Elisa Basbaum De Souza Vieira e Isabela Machado concordaram que seria melhor juntar todas as discussões relacionadas ao vencimento do dia 10 para facilitar a coordenação, pois isso impacta diversas áreas e pode gerar riscos se tratado separadamente ([01:03:40](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.qogbj8cjrpsr)).
  - **Temas Adicionais dos Grupos de Trabalho** Isabelle Baldussi Chagas mencionou a régua de cobrança, que seria de responsabilidade da equipe de collections, e as baixas, que estariam com a equipe de Elisa ([01:03:40](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.qogbj8cjrpsr)). Também foi levantada a questão dos contratos do Endbank, com Isabela Machado sugerindo um diálogo com Margulhes para listar os riscos percebidos ([01:04:50](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.r9rikt1w7ffr)). Por fim, a pauta dos contratos reestruturados foi destacada por Marcos Borba como um tema urgente que precisa ser abordado em breve ([01:05:51](https://docs.google.com/document/d/1j4sW3Vlk9IT7_91T95mXIggnlZd2SLClVc5_c2IeH0Q/edit?ouid=108913238464406425154#heading=h.2sdlx31rb6mb)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HsU9SkYiXwWHaNXc0QErDxIWOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 4 de ago. de 2025

## Touchpoint Cross - Migração Compulsória - Transcrição

### 00:00:00

   
**Isabelle Baldussi Chagas:** Essa PI ela vai pegar tudo, UD, mas de status e valores, né?  
**Hudson Silva:** Os casos que estão errados, os casos que estão dividindos. Estatus, valores, é status, valores. Exatamente.  
**Isabelle Baldussi Chagas:** Vai ter uma até quer que altere o prazo aqui que tá até hoje aqui para corrigir.  
**Hudson Silva:** Ah, a gente vai, acho que a gente vai precisar sim, sei lá, pode volar até feira.  
**Isabelle Baldussi Chagas:** É qual dado? Quarta-feira.  
**Hudson Silva:** Ah, acho que acho que o Manuel não tá aqui, né? Não, não tá, mas acho que pode deixar até quarta-feira, cara.  
**Marcela Mele Lucato Siffert:** UD, vocês vão precisar de alguma coisa da gente?  
**Hudson Silva:** Acho que a princípio não, mas acho que a gente as informações que a gente tem são são já já servem pra gente.  
**Marcela Mele Lucato Siffert:** Tá bom.  
**Isabelle Baldussi Chagas:** Beleza, gente. Aí temos aqui criar API para fazer a atualização dos dados do contrato. Rafa quer falar?  
**Rafael Macedo:** Ô B, posso tirar lá só uma dúvida em relação ao anterior? Ô Wood, você sabe se nesse que a gente vai corrigir alguns problemas ali de status e valores? Eh, quando fala de status é status de pagamento também, porque tem alguns contratos que no admin estão pagos e enfim, ops ali tá em aberto porque quando a gente consulta em Ah, tá.  
   
 

### 00:01:13

   
**Hudson Silva:** É iso. É estát de contrato, mas é nível contrato, tá, Rafa? Não é nível parcela.  
**Rafael Macedo:** Porque acho que isso aqui é um tema também em relação ao saldo devedor na migração, tá bom? Tem contrato que tem pagamento registrado no admin, mas no MDO tá em aberto.  
**Hudson Silva:** É isso. Geralmente isso tem valor de parcela também.  
**Rafael Macedo:** Tá bom.  
**Hudson Silva:** Eh, tem contratos lá que são, sei lá, com R$ 2, R$ 3 diferença entre admin e serv. A gente acha que é arredondamento, tá? Mas a gente vai investigar direitinho ali para corrigir.  
**Rafael Macedo:** Tá bom. Qualquer coisa, precisar de ajuda em relação ao pagamento, me chama aqui também que tem pelo menos eu já vi uns 20, 30 contratos ali, tá bom? Acho que vale deixar no radar. M.  
**Isabelle Baldussi Chagas:** Boa, gente. Aí tem umas tem algumas ações que eu vou passar aqui. Eu preciso muito da ajuda de vocês para entender se elas vão continuar e se são e são de fato para essa área que a gente colocou como responsável, tá? Tem uma aqui que é criar API para fazer a atualização dos dados de contrato.  
   
 

### 00:02:10

   
**Isabelle Baldussi Chagas:** Eh, então tem aqui aguardar manual em ambiente de homologação para realizarmos os testes. Tava com FOPS. É isso mesmo. Tá com vocês?  
**Hudson Silva:** É, é a mesma coisa que eu falei aqui. Ô, ô, a gente vai meio que fazendo a mesma coisa assim junto. A gente vai Isso.  
**Isabelle Baldussi Chagas:** É tipo, é para isso aqui é para resolver o problema de cima, tá?  
**Hudson Silva:** Exatamente. Exatamente. Ó, essa PI, essa PI reflete reflete os status e os valores corretos, entendeu?  
**Isabelle Baldussi Chagas:** Chamar a P de Fos.  
**Hudson Silva:** Então é ela resolver as duas coisas juntas.  
**Isabelle Baldussi Chagas:** Perfeito.  
**Hudson Silva:** Daria para agrupar todo mundo junto ali, mas tá tudo certo.  
**Isabelle Baldussi Chagas:** Tá, eu vou agrupar depois. Acho que só para entender mesmo a relação.  
**Hudson Silva:** Acho que Uhum.  
**Isabelle Baldussi Chagas:** Tem aqui chamar a P de FOPS para atualizar o contrato. Isso aqui seria com benefícios. Isso aqui tava no radar de vocês, gente.  
**Marcos Borba:** Sim, é a API de Finops que eu acho que o Wood comentou, né, que quando eles estiverem pronto a gente vai ter que chamar para para mandar.  
   
 

### 00:03:20

   
**Hudson Silva:** Isso.  
**Isabelle Baldussi Chagas:** Tem esse prazo aqui, ô Marcos, de 118. OK.  
**Marcos Borba:** Acho que mantém. Acho que a gente tá é uma dependência casada aqui, né? Não sei se é tem uma doita de cima, linha de cima também. Entendo que que é que depende aqui, né? Então aí eu não sei, acho que a acho que até compartilhando aqui a gente a gente falou numa tradinha e com o Manuel, mas acho que à medida que vocês tiverem a PI já o contrato já se pudermos  
**Isabelle Baldussi Chagas:** Aí essa parte aqui de Desculpa, pode falar OK.  
**Marcos Borba:** passar, a gente já consegue implementando por aqui, né?  
**Isabelle Baldussi Chagas:** Eh, a ver o contrato na data prévia pacote. Esse daqui a gente colocou pro dia 20 de agosto. Acho que OK, né? eh, o prazo, tal, e que que tá escalado para benefícios.  
**Marcos Borba:** Uhum.  
**Isabelle Baldussi Chagas:** O Isa, pode falar.  
**Isabela Machado:** Gente, mas pra gente aver esse contrato na data prév criar nada antes?  
**Hudson Silva:** Ah.  
**Marcos Borba:** Que aqui é o público que já tá em Sinops, né?  
**Isabela Machado:** Então, mas mesmo assim, tipo, pra gente fazer a verbação lá, vai ser só um um documento com os dados, não vai ter que criar nada diferente disso.  
   
 

### 00:04:41

   
**Marcos Borba:** É, eles disponibilizaram duas APIs, uma que a gente vai precisar consultar a matrícula e a outra para de fato tombar o contrato. Eh, a gente tá falando averbar aqui, mas é tombar, né, na prática. Então, o que a gente precisa fazer é chamar essa API da Data Preve para passar isso para lá. Aqui, como a gente tá falando do público de contratos que não são reestruturados e a gente não vai mexer dentro de casa, o que a gente precisa fazer com eles é basicamente imputar lá paraa data prévia, é chamar  
**Isabela Machado:** Isso. Всё.  
**Marcos Borba:** a SAP deles lá, no caso as duas, né, e mandar.  
**Isabela Machado:** Tá, tá bom.  
**Marcos Borba:** Aí eu acho que essas ações, Isa que tu tá comentando, eh, aí quando a gente fala de estruturados, né, contratos que a gente vai, enfim, queira acertar dentro de casa, a gente precisa fazer antes de mandar para data prévia, aí sim.  
**Isabela Machado:** Não, tá bom. Eu não não achei que eu assim eu vou vou falar que é simples, tá? Mas eu achei que tinham mais coisas para fazer além do que só chamar as duas APIs, mesmo para esses casos mais que já estão mais redondinhos, né?  
   
 

### 00:05:40

   
**Marcos Borba:** Pô, é, pelo que a gente viu da doc deles lá, é basicamente passar contrato, quantidade de parcelas em aberto, as taxas, eh, sabe, as informações voltavas ao contrato mesmo e mandar para lá.  
**Isabela Machado:** Yeah.  
**Marcos Borba:** Não tem, não é para ter surpresa, né? Mas vamos bater na madeira aqui. Boa.  
**Isabelle Baldussi Chagas:** Pô, gente, eh, tem uma outra ação aqui.  
**Marcos Borba:** Isso aí, viu?  
**Isabelle Baldussi Chagas:** Alterar o tipo de produto ligado para o novo. Esse aqui tava com fim ops. Isso aqui, UD, tava no radar.  
**Hudson Silva:** Isso a gente, isso aí tá em Billing, se eu não me engano, né, Elisa? Migraçãouto.  
**Isabelle Baldussi Chagas:** Billy.  
**Elisa Basbaum De Souza Vieira:** É, não, esse é o que eu acabei de mandar lá naquele canal que eu criei de de lan com biling. Eh, porque aí tem que entender que vocês vão ter que, tipo, vocês mudam aí, talvez vão emitir o evento e a gente reflete aqui.  
**Hudson Silva:** É, de qualquer forma.  
**Elisa Basbaum De Souza Vieira:** É, mas não é isso.  
**Hudson Silva:** E aí a gente tem uma criação de subproduto também.  
**Isabelle Baldussi Chagas:** Так.  
   
 

### 00:06:40

   
**Hudson Silva:** Não sei se tá criado aí. Ô B alterar produto, só que o nosso lado a gente vai ter que reverberar em outros sistemas, né?  
**Elisa Basbaum De Souza Vieira:** Alterar. Ah, né? Como alterar não é o subproduto que altera o produto.  
**Hudson Silva:** Então para, sei lá, pro pessoal de analytics não ter a visão quebrada do que eles fazem hoje, eles vão precisar refletir o novo status, entendeu? A a nossa mudança é essa. Bom que que a gente tem aí, né, que a gente fica nessa dúvida, eh, cara, acho acho que é é criação de subprutos e e missão de evento.  
**Isabelle Baldussi Chagas:** Tá. Como que eu posso colocar aqui? Uud.  
**Elisa Basbaum De Souza Vieira:** M.  
**Hudson Silva:** Caraca, o Moreiro abriu a câmera. Vai chover, cara.  
**Guilherme Moreira:** Piscou aí. Não, mas acho que é isso mesmo. Desculpa, o dia eu ia perguntar uma coisa. Se isso é blocker pro dia 20, né?  
**Hudson Silva:** Ah, eu eu entendo que é sim, Moreira.  
**Guilherme Moreira:** Dado que a verbação vai acontecer do lado de benefits.  
**Hudson Silva:** É, cara, eu acho que dá pra gente migrar quando tiver feita a vibação.  
   
 

### 00:07:47

   
**Hudson Silva:** O que que você acha? No momento que faz a verbação, a gente faz, migra aqui e faz os eventos. Faz sentido? Você acha melhor de fazer antes?  
**Guilherme Moreira:** Acho que é um pouco da discussão que o César comentou com o pessoal da BU. se o ideal é a gente fazer essa mudança do produto no momento da verbação ou na hora da transição do fluxo de cobrança para cá.  
**Hudson Silva:** Entendi. É, tem esse ponto aí que o que o Rio falou também.  
**Isabela Machado:** Ja. Ô, ô, gente, assim, eu eu só mudaria o produto do que a gente tiver certeza que migrou, senão a gente vai começar que a verbou, né? senão a gente vai começar a se perder ali. Então, respondendo parte da pergunta, eu acho que a gente precisa fazer isso pós averbação, quando a gente tiver confirmação do que foi averbado ou não. Senão, aí eu acho que a gente pode começar a misturar aí eh os fluxos, tá? E aí, desculpa, aproveitando, quando a gente fala das duas APIs, a API de consulta de vínculo lá, isso a gente vai conseguir chamar essa PI só lá no dia 20, 21 ou a gente consegue fazer isso antes?  
**Guilherme Ryu Kobori:** Acho que não sabemos.  
   
 

### 00:09:12

   
**Marcos Borba:** Acho que a gente não sabe ainda, né? É.  
**Isabela Machado:** Tá, tá bom. Beleza. Que se a gente puder antes, gente, talvez ajude em alguns questionamentos lá para data prévio, mas aí quando a gente tiver essa resposta a gente conversa. M.  
**Isabelle Baldussi Chagas:** Boa gente. Ô UD, posso colocar que prazo aqui para essas alterações de produto subpruto, é início ou final?  
**Hudson Silva:** Cara, acho que acho pode colocar semana que vem eles que início.  
**Isabelle Baldussi Chagas:** Dia 11. Tá bom.  
**Hudson Silva:** É, pode ser dia 11 também. É a visão minha, tá gente? Pode ser que tecnicamente seja um pouco mais complexo aqui. Eu atualizo o a data depois, tá? que não tem ninguém de T lá. É, man, nãoando também não.  
**Isabelle Baldussi Chagas:** Mas aí você pode dar um duplo check, UD, aí pode alterar aqui na planilha, tá? Ou me mandar, eu altero.  
**Hudson Silva:** Tá bom.  
**Isabelle Baldussi Chagas:** Eh, tá bom. Aí, gente, vai entrar aqui as questões de data de vencimento, né? Então, a gente comentou de ter um marcador para informar contratos que ten uma data de de vencimento antiga do dia 10. Eh, só pra gente saber diferenciar, né, quais são os contratos que vão ter ali marca vão vencer no dia 10 ou vão ter aquele vencimento do dia 20. Tá com quem essa ação?  
   
 

### 00:10:30

   
**Elisa Basbaum De Souza Vieira:** Então para querer falar primeiro que eu acho que é sua dúvida e aí a minha complementa a sua dúvida.  
**Hudson Silva:** Fala aí. Você levanta a mão primeiro. Fala aí um.  
**Elisa Basbaum De Souza Vieira:** É, não é que eu sei que você vai falar que você vai perguntar da reestruturação, não é?  
**Hudson Silva:** É.  
**Elisa Basbaum De Souza Vieira:** É. Então é que aí dependendo da sua resposta a gente vai ter aí não vou ter as minhas.  
**Hudson Silva:** Tá bom. Vou perguntar primeiro. Então, eh, a gente bateu o martelo se a gente vai fazer essa reestruturação de data, eh, ou não.  
**Elisa Basbaum De Souza Vieira:** Pode perguntar. Так.  
**Hudson Silva:** Acho que era uma lição da Érica lá, não lembro no que que deu, se a gente muda ou não a data, porque eu lembro que a gente perdia um dinheiro no entrameios ali, né?  
**Isabela Machado:** Não, assim, ó, a decisão que a gente tem é a menos que a gente que sai um saia uma nova portaria, deixando muito claro que a gente vai poder fazer isso refletindo em um aumento de valor de parcela pro cliente, não faremos. A princípio, o que a gente entende é vamos manter o dia 10, tá gente?  
   
 

### 00:11:25

   
**Isabela Machado:** Então, com tudo que a gente tem de informação até hoje é vamos manter o dia 10, não vai mudar. eh o dia 10, dia 15, dia 20, o que era originalmente, não vamos mudar. E tem um outro ponto que a gente entende que é menos provável que eles sugiram uma, que eles permitam uma alteração porque o cliente vai ser descontado no mesmo dia, tá gente? Então assim, no final das contas é, acreditasse que em vez de receber no dia 10, vai receber no dia 20, mas o cliente vai continuar sendo descontado ali na folha dele do mês, né? Então eu eu acho que tem menos possibilidade da gente sair de uma definição diferente dessa, tá?  
**Hudson Silva:** Tá bom.  
**Elisa Basbaum De Souza Vieira:** M.  
**Isabela Machado:** que é manter a data de vencimento do legado.  
**Hudson Silva:** Tá bom. é que a depender desse dessa decisão, o time do da Elisa ali do Moreira vai precisar isentar os os clientes dos encargos de atraso, né?  
**Elisa Basbaum De Souza Vieira:** É, e aí é, aí vem as dúvidas que a gente mapeou duas opções que aí eu queria ver aqui o que que a gente, qual que é a menos pior, tá?  
**Isabela Machado:** الله  
**Elisa Basbaum De Souza Vieira:** Eh, de novo, porque vai ficar aí as duas ideias seria, a primeira é a gente cria uma outra data de vencimento para esses contratos, então ficaria ali um range de data de vencimento, então a original e aí a do data prév.  
   
 

### 00:12:38

   
**Elisa Basbaum De Souza Vieira:** E aí para estes contratos, enquanto eles são eh ativos, a gente considera a segunda data para começar a emitir evento, que seja, pra gente começar a colocar juros, coisas do tipo. Porém, tem um um problema, porque esses esses 10 dias ali a gente vai perder de juros, porque aí a gente vai começar a contar só a partir do dia 20 até o próximo. Então tem este primeiro risco. É, aí era uma dúvida também. Rescindidos a gente teria que botar uma regra pr, por exemplo, esse delta só, né, essa diferença valer só até enquanto ele é ativo. Aí quando é rescindido, a gente volta para começar o vencimento dele, virar essas duas datas iguais. E aí tem uma questão também que os dados podem, quem usa essas tabelas, né, vai ter esse outra data de vencimento ali e aí também os cálculos que que Analytics usa, coisas do tipo, pode ter esse impacto. Essa é uma solução. A outra e que é uma mais acho que talvez até um pouquinho pior se for pensar em riscos, é marretar todas as datas em servicing. Então, tipo, editar em servicing, porém no resto, tipo lowan, coisas do tipo, a gente não recalcularia para essa nova data, a gente só forçaria essa alteração de data, porém eh pros fundos, né, ficaria uma data diferente do que  
   
 

### 00:13:59

   
**Elisa Basbaum De Souza Vieira:** tá em service. né? Então o Rafa já não gostou dessa e rescindido ficaria errado, porque aí na hora que ele rescindiria, a gente não teria como rescindir se não tem como a gente voltar para outra data e aí ficaria essa coisa diferente. Então são duas opções que a gente chegou hoje de solução para isso, tá? Sem porque a gente só mudar a data, se a gente não mudar, vai começar a gerar evento de atraso, né?  
**Isabela Machado:** Tá.  
**Elisa Basbaum De Souza Vieira:** possivelmente vai entrar numa cobrança. Eh, e aí quando também um cliente ligasse aqui nesse intervalo e pedisse um boleto, o sistema ia calcular com juros.  
**Isabela Machado:** Tá. E eu eu assim, a segunda opção, eu também isso aqui nem o Rafa, tá gente? Eu eu diria que não, pelo amor de Deus, não. Isso daí vai alterar inclusive cálculo de valor presente, assim, vai não vai não vai dar certo não, gente.  
**Elisa Basbaum De Souza Vieira:** Mhm.  
**Isabela Machado:** Eh, essa outra eu acho que a gente precisa ter uma discussão maior, que aí é até um dos grupos de trabalho, né, Bell, que você ia puxar sobre impactos de manter o dia 10, tá gente?  
   
 

### 00:15:04

   
**Isabela Machado:** Porque tem um lado que é sim recupera, tem um lado que é app, tem um lado que é seus de atendimento, como é que eles geram ou não o boleto. Então acho que é válido nessa discussão. A gente putz tem essa essa esse caminho aí que a gente pensou se ele atende todos esses outros pontos que a gente tem.  
**Elisa Basbaum De Souza Vieira:** Tá.  
**Isabela Machado:** Mas aí, ô, ô, Elisa, deixa só o primeiro, a gente mantém a data do dia 10 em servic ela vai ficar do dia 20 ela vai ficar onde?  
**Elisa Basbaum De Souza Vieira:** Sim, ela ficaria só na tabela, né? A gente criaria, é como, tipo, a gente criasse uma coluna na tabela falando assim, sei lá, data de vencimento dois para as regras de negócio até ele virar recindido.  
**Isabela Machado:** Ah, entendi.  
**Elisa Basbaum De Souza Vieira:** Aí você também se decidir rescindido volta, tá?  
**Isabela Machado:** Tá.  
**Elisa Basbaum De Souza Vieira:** Mas, por exemplo, aí se ele virar recendido e voltar para data original, todas as regras, então, geração de boleto, contar juros, coisas do tipo, seriam consideradas essa segunda data e aí voltar, tá?  
**Isabela Machado:** Tá, tá bom, tá bom.  
**Elisa Basbaum De Souza Vieira:** Seria algo assim.  
   
 

### 00:16:06

   
**Isabelle Baldussi Chagas:** É, ouvindo assim parece bom, né? Parece uma saída boa.  
**Isabela Machado:** É, me parece que talvez funcionasse porque é mais pro nosso vai vou falar do do backfice ali de geração de boleto automático, gerar enviar para pro recuper etc.  
**Elisa Basbaum De Souza Vieira:** Então tem o ponto é só o único problema maior eu vejo que é isso dos juros, porque aí a gente vai perder esses 10 dias ali, né?  
**Isabelle Baldussi Chagas:** Controle.  
**Elisa Basbaum De Souza Vieira:** Então se o cliente atrasar um mês, o cálculo vai ser feito só a partir do dia 20, não desde o dia 10, tá?  
**Rafael Macedo:** tem, eu acho que daria, ô Eli, se quiser me adicionar depois em alguns outros papos, acho que é interessante esse tema se aprofundar, porque o Fidicangá já faz uma lógica parecida, tá bom? Todo vencimento ele só passa a de fato considerar inadimplência periri do fundo 12 dias depois do vencimento. E passou-se 12 dias, aí conta desde o primeiro vencimento, não seria que nem no dia 20 que você trouxe. Então talvez colocar de fato essa janela e aí se for um ativo, talvez entender qual que é o cenário que a gente considera dia 10 ou dia 20. Mas acho que tem algumas alternativas.  
   
 

### 00:17:06

   
**Rafael Macedo:** Eu gosto mais da primeira opção, tá bom?  
**Elisa Basbaum De Souza Vieira:** Tá. É daí, Bel, se você quiser só quando que é a ideia deste grupo de trabalho para discutir isso?  
**Isabelle Baldussi Chagas:** É, eu eu ia passar no final da agenda os grupos de trabalho que a gente tem aqui no radar. para pra gente justamente pensar em quem precisa participar, tá? Eh, acho que tem em torno ali de oito fóruns com vários temas.  
**Elisa Basbaum De Souza Vieira:** Tá.  
**Isabelle Baldussi Chagas:** Então, acho que como a gente tem bastante gente participando aqui, a gente expressa quem que tem que tá em cada papo, tá?  
**Elisa Basbaum De Souza Vieira:** Tá beleza.  
**Isabelle Baldussi Chagas:** Tem vai ter papo ali de que nem a Isa falou de app, vai ter papo pra gente fazer gestão das carências no admin para falar de rescindido, para falar debank, tem assim n temas. Então, aí a gente vai expressando aqui.  
**Elisa Basbaum De Souza Vieira:** Tá.  
**Isabelle Baldussi Chagas:** Mas assim, Elisa, a gente coloca uma essa ação aqui de ter marcador. Eh, acho que teria que adaptar essa ação, né?  
**Elisa Basbaum De Souza Vieira:** Eh, é, é porque na verdade o marcador é tipo, é para falar que o contrato vai ter esta essa, é porque na verdade o que a gente faria, a gente vai criar essa cola, se forem para esse caminho,  
   
 

### 00:18:07

   
**Isabelle Baldussi Chagas:** Essa data.  
**Elisa Basbaum De Souza Vieira:** a gente vai criar essa coluna, então todos os contratos a partir de agora teriam essa coluna. A única diferença é que esses marcados vão ter uma data diferente. Seria algo assim. Então, tipo, talvez, eh, acho que pode ser, dá paraa gente entender.  
**Isabelle Baldussi Chagas:** É, mas seria seria isso mesmo, né? Deu, acho que dá para e dá pra gente colocar um prazo já amadurecer aqui.  
**Elisa Basbaum De Souza Vieira:** Ah, é que aí vai depender de quando que vai ser esse grupo de trabalho pra gente seguir.  
**Isabelle Baldussi Chagas:** É, tá. Eh, eu vou colocar aqui até dia 15, tá? Que depois a gente amadurece. 15/08.  
**Elisa Basbaum De Souza Vieira:** Tá bom. Tá. M.  
**Isabelle Baldussi Chagas:** Aí tem a questão ali de alteração de régua de cobrança, que também é um outro grupo de trabalho. Então, assim, não, eu não vou entrar muito no mérito dessas ações, tá gente? porque a gente vai ter reuniões para falar disso.  
   
 

### 00:19:00

   
**Isabelle Baldussi Chagas:** Então, a questão do estatus genérico do fluxo de cobrança da da do parcelar de carência, revistar fluxo de cobrança PFPJ, isso aqui tudo a gente vai falar em grupo de trabalho, mas assim, estão sentindo falta de alguma outra ação aqui pro grupo simples? Grupo simples são contratos que já estão em FOPS. Eh, tem alguma outra ação que a gente tem que incluir aqui no controle? Não, tranquilo. Oh.  
**Elisa Basbaum De Souza Vieira:** Acho que tenho mais uma que a gente estava falando hoje, que é uma coisa que vamos ter que entender também, que é na hora que a gente eh vai ter a carência, né, de dois meses do pagamento ali do primeiro. Então, a gente vai ter um período em que o contrato ele vai tá ativo ainda no antigo, né, mais ou menos, né, a gente vai receber de um antes de receber na data préve. Eh, então eles vão estar meio que já em servicing, mas também possivelmente vai ter esse período ali, né, de dois meses ali de um pro outro. Aí vai ter que entender eh como que vai, por exemplo, cobrar esse cliente. Se ele ligar aqui e pedir um boleto, eh vai gerar em servicing.  
   
 

### 00:20:10

   
**Elisa Basbaum De Souza Vieira:** A gente tem que tá liberado quem servic para poder fazer ou não vai ficar na, sabe?  
**Isabelle Baldussi Chagas:** Eu acho que tem um papo de cobrança.  
**Elisa Basbaum De Souza Vieira:** Precisa alinhar isso que aí se tiver Ah, então também me bota mais um só vejo pouco.  
**Isabelle Baldussi Chagas:** PJ e PF. Boa. Elisa, você vai ver bastante a gente essa semana, então. Eh, gente, você já veio pouco, né? Vai ver mais. Eh, gente, beleza? Então, o grupo fácil foi esse. Aí tinha um outro grupo que a gente falou aqui, que seria aqueles caras que eh contratos scd nunca reestruturados e que a gente simplesmente ia fazer um onboard em FOPS. Só que a me trouxe um status aqui, se quiser até complementar, que a gente não vai conseguir migrar eles pro para Finhopes, que a proposta ali do time de benefício seria pegar esses perfis e manter no admir.  
**Marcela Mele Lucato Siffert:** É, ô gente, aqui na verdade é por hã, como que eu posso te explicar? O o servicing não iria conseguir absorver esses contratos, tá? Então, a gente tinha ali mais uns, ah, isso daqui eu acho que era mais ou menos uns 3.000, né, que a gente vai ter que manter no admin.  
   
 

### 00:21:29

   
**Marcela Mele Lucato Siffert:** Então é assim, a gente divide em já está em FOPS, beleza, vai ficar lá, mas o que não foi não irá, vai ficar tudo no admin. Então, todas essas ações aqui agora entendemos que vão ser absorvidas por um próximo grupo, que é eh subir pro data prévio desde o admin e não migrar para Fins. Aí o Rio tá aqui, pode dar mais detalhe, porque houve uma conversa técnica aí, foi assim que a gente chegou nessa conclusão, tá? Mas incompatibilidade sistêmica, digamos assim. Mas tudo bem, gente. Acho que a gente tem mais ou menos 70% já lá em Finops e o resto a gente resolve por aqui.  
**Guilherme Ryu Kobori:** É, o que o César trouxe é que o que pega aí é registrar o histórico de pagamentos. Então, migrar um contrato que já teve parcelas pagas é uma coisa que não a gente não tem APIs ou viabilidade.  
**Isabela Machado:** Mas pro restante dos 70% a gente vai ter o histórico, né, gente?  
**Guilherme Ryu Kobori:** Sim. É, para aqueles que já estão em FPS, é só contratos antes da gente ativar a migração que foram calculados na VSP, mas eles não chegaram a antes da integração, eles ainda eles não foram criados em Fops.  
   
 

### 00:22:41

   
**Isabela Machado:** Tá?  
**Marcela Mele Lucato Siffert:** É porque já tá lá, Isa.  
**Guilherme Ryu Kobori:** a gente só consegue cobrar contratos que foram criados desde o zero.  
**Isabela Machado:** Tá. Então, talvez assim, eu sei que não é pra gente discutir aqui agora, mas talvez seja uma dor para rescindidos também, né? que nada tá em FOOPS, porque a gente cancela infinops quando a gente quando o contrato rescinde.  
**Isabelle Baldussi Chagas:** Ô, ô, Rio, mas assim, uma dúvida. Eh, a gente não consegue trazer ou a gente vai não vai dar tempo da gente fazer essa p de histórico de pagamento?  
**Guilherme Ryu Kobori:** Ah, aí eu acho que o pessoal de Fiamps dá para fazer sempre. Acho que sempre dá para fazer, né? Mas é que realmente tem que bolar o negócio todo ali para puxar o histórico de pagamentos. Talvez trigue alguma coisa também ali de da baixa no fundo. Talvez seja isso que pegue.  
**Isabelle Baldussi Chagas:** É porque se der aí a gente pode ir entendendo ali assim recididos, a gente consegue fazer tipo uma jogar um pouco mais paraa frente, né, para tratar depois.  
**Marcela Mele Lucato Siffert:** Так.  
**Guilherme Ryu Kobori:** Ah, recind.  
   
 

### 00:23:54

   
**Guilherme Ryu Kobori:** É, acho que Rescindidos já era impossível, né? Porque a cobrança parcial do Rescindidos quebrava finça.  
**Isabelle Baldussi Chagas:** Entendi. É, a gente vai ter o papo de recididos também, então acho que a gente vai conseguir expressar esses temas ali que estão em aberto, que também acho que vai ser bem complexo, tá?  
**Marcela Mele Lucato Siffert:** Ai, não, vou só perguntar uma coisa.  
**Isabelle Baldussi Chagas:** Eh, beleza, gente. Então, assim, vamos.  
**Marcela Mele Lucato Siffert:** É que assim, a gente tem algum malefício em manter eles aqui no admin, não passar para Finops, dado que a gente vai levar isso pro data prévio.  
**Isabelle Baldussi Chagas:** Oi, pode falar, pode falar.  
**Isabela Machado:** Ma, é que assim, o objetivo é o admin eventualmente morrer, né? A gente usar tudo que a gente tem de, porque a gente sabe que não é tão simples, ele demanda muito suporte e tudo mais. Então, a gente entende que é melhor a gente investir isso, enfim, ops, do que manter o admino.  
**Marcela Mele Lucato Siffert:** Eh É, é, é, é só,  
**Isabela Machado:** Então, aqui tem dois tipos de discussão, tá gente?  
   
 

### 00:24:58

   
**Isabela Machado:** o que é o imediato, tipo, o que que precisamos fazer pro dia 21. E tem uma discussão mais longa que é o quanto que depois a gente consegue fazendo esses movimentos pra gente otimizar mesmo nossos esforços, né? e pegar eu fazer sustentação de dois, eu pego esse tempo de sustentação do administo em coisas novas para services.  
**Marcela Mele Lucato Siffert:** ô, ô, Isa, sem dúvidas, tá? Eu acho que eu devia ter complementado a minha frase. É o malefício disso, dado que a gente já sabe que vai ter coisas que vão ficar no admim, entendeu?  
**Isabela Machado:** Угу.  
**Marcela Mele Lucato Siffert:** Isso que eu quero dizer. Tipo, acho que 3.000 para cá, 3.000 para lá, no caso que a gente tá agora, que a gente já sabe que vamos ter que pensar mais a longo prazo no que fazer com esses que vão ter que ficar no admin, eu entendo que tudo bem a gente trazer, entendeu? Porque no fim das contas é, tá em Finops, beleza? O que não tá aí a gente vai ter que pensar origem SCD, origem sinal inadimplante.  
   
 

### 00:25:51

   
**Marcela Mele Lucato Siffert:** implant, o que que a gente vai ter que reestruturar, o que que não vai e e passar isso para data prévia e depois ver o que que a gente vai fazer para mandar para Finis.  
**Isabela Machado:** Tá. E aí a minha outra dúvida é o que a gente tá e aí tá beleza. OK. Eu depois eu entro na dúvida, tá gente? Quando a gente chegar no tema, não tem problema não.  
**Isabelle Baldussi Chagas:** Beleza, gente? Aí assumindo que a gente vai ficar ali com em torno de 27% dos contratos no admin. O que que eu tinha mapeado de ações aqui com base nas conversas que a gente teve? Então vai ter aqui um emitir evento de contratos que não foram identificados. Isso daqui tava escrito billing loan. Eh, seria isso mesmo, Elisa?  
**Elisa Basbaum De Souza Vieira:** É, esse na verdade é é os é esse daí que na verdade é para quando for repasse e é que escrituração ainda não escutamos, né? Mas é o repasse. Então é a gente avisar o adminuamento para eles poderem conciliar lá. Aí é só não tem loã não, tá?  
   
 

### 00:26:56

   
**Isabelle Baldussi Chagas:** Tá bom. Eh, a gente pode colocar um um prazo aqui.  
**Elisa Basbaum De Souza Vieira:** um prazo. Então, a gente começou a refinar, eh, só que das nossas prioridades, esse não é a primeira, porque a gente tem um prazo um pouquinho maior, né? Então, eu não consigo dar um prazo agora, porque a gente vai começar o porque assim, em ordem do que a gente tem que fazer, como esse daí a gente vai ainda tem um períodozinho ali um pouco maior para até receber os primeiros repasses de tudo que a gente vai fazer, possivelmente vai ser a última, tá?  
**Isabelle Baldussi Chagas:** Eu acho que o Rafa pode falar.  
**Elisa Basbaum De Souza Vieira:** Isso em novembro mesmo.  
**Rafael Macedo:** Pode não tem chance de chegar uma informação de repasse antes de novembro desses contratos, né? Só, só, só perguntando porque eh eu tô só pensando do mesmo problema que a gente sofreu no comecinho ali, sabe?  
**Isabelle Baldussi Chagas:** Então eu não sei, tem chance, né?  
**Rafael Macedo:** Ah, vai ser, vai acontecer só no final e do nada começaram a chegar alguns pagamentos antes.  
**Isabelle Baldussi Chagas:** A gente sempre trabalha com a chance.  
**Rafael Macedo:** Eu queria só uma uma mar de segurança.  
   
 

### 00:28:08

   
**Rafael Macedo:** Pelo amor de Deus, não mira não.  
**Elisa Basbaum De Souza Vieira:** Ah, não. O que eu digo que vai ficar um pouquinho para depois é tipo das das todas as iniciativas eh histórias, essa vai ser possivelmente a última. Mas não que vai ficar pronto em 31 de outubro.  
**Rafael Macedo:** Tá bom.  
**Isabelle Baldussi Chagas:** em novembro.  
**Elisa Basbaum De Souza Vieira:** É, não.  
**Rafael Macedo:** Beleza.  
**Isabelle Baldussi Chagas:** É, a gente vai fazer vários touch points.  
**Elisa Basbaum De Souza Vieira:** E de qualquer forma, Rafa, a gente vai est recebendo também o repasse. De qualquer forma, tipo, vai tá aqui dentro, tá? Tipo, essa informação não ser perdida.  
**Rafael Macedo:** Boa.  
**Isabelle Baldussi Chagas:** A gente vai ficar em cima da Elisa aqui, ó. A gente vai ficar de olho na Elisa.  
**Elisa Basbaum De Souza Vieira:** Não vou esquecer.  
**Isabelle Baldussi Chagas:** Так.  
**Rafael Macedo:** É que eu acho que diferente do do MDO ali, quando a gente fala do admin, ele tem limitações para gente seguir com baixo, tá? E o Riood prova que tem muita coisa que a gente não consegue baixar, tem que abrir ticket para eles, né? Então que não tem fechamento, não tem alguma coisa assim.  
   
 

### 00:28:54

   
**Rafael Macedo:** Só pra gente pensar na mecânica agora olhando para de mim também.  
**Elisa Basbaum De Souza Vieira:** Sim, é, a gente vai, a gente refinou, vai definir o contrato e já vai passar para para benefícios para eles escutarem o evento, tá?  
**Rafael Macedo:** Yeah.  
**Marcos Borba:** E a gente também do nosso lado eh vai precisar mudar um pouco, né, como é feito hoje, né? Não vai não vai ser essa mecânica de fechamento em cima desses contratos, né? Vai ser com base nesse evento que a Elisa comentou. Então em algum momento vai ter que mudar isso aqui também.  
**Isabelle Baldussi Chagas:** É, eu acho que vocês vão até tirar a dúvida que eu e a Marcela tava no hoje de tarde, que é a gente tá falando de eh vocês gerarem ali eventos de escrituração e repasse. Acho que é só repasse, né? Então aí tem uma ação aqui de gerar evento quando o contrato é estruturado. Isso aqui tô entendendo que benefícios não vai ouvir.  
**Elisa Basbaum De Souza Vieira:** É, é que quando é porque vai, na verdade assim, a gente não falou repasse e escrituração, porque a escrituração ainda segue daquela jeito que tá eh não confiável, então a gente também não tá usando aqui dentro, tipo Finops.  
**Isabelle Baldussi Chagas:** Certo.  
   
 

### 00:29:45

   
**Isabelle Baldussi Chagas:** Aham. Uhum.  
**Elisa Basbaum De Souza Vieira:** Então não tem como a gente fazer um evento de algo que a gente também não tá nem ouvindo.  
**Isabelle Baldussi Chagas:** Sim. Não tá confiável, né?  
**Elisa Basbaum De Souza Vieira:** É, mas assim, a partir do momento que Finops começar a usar escrituração, a gente também vai passar a escrituração para eles, tá?  
**Isabelle Baldussi Chagas:** Então tem que colocar aqui, tem que deixar no nosso world map, tá?  
**Elisa Basbaum De Souza Vieira:** Eh, é, pode botar. É que é que o roadmap esse é um pouco mais para frente, tá?  
**Isabelle Baldussi Chagas:** Seria com vocês mesmo?  
**Elisa Basbaum De Souza Vieira:** É, vai ser a gente.  
**Isabelle Baldussi Chagas:** Eh, gerar o evento, tá?  
**Elisa Basbaum De Souza Vieira:** Isso não.  
**Isabelle Baldussi Chagas:** tava com prazo de 18 de agosto aqui.  
**Elisa Basbaum De Souza Vieira:** Aí você aí tem que cobrar o data prév.  
**Isabelle Baldussi Chagas:** Aí tem o geral evento de quando o contrato for pago, porque uma escritura é é a mesma coisa que o de cima.  
**Elisa Basbaum De Souza Vieira:** É esse daí. É. Eita. Esse é o primeiro.  
   
 

### 00:30:35

   
**Elisa Basbaum De Souza Vieira:** Esse eu tô confusa. Qual? É, mas eu então é que eu acho que então pode ser ser de lô. Eu não sei exatamente o que que é, que aí para mim era o identificado do repasse, porque a gente não identificou aqui, a gente ia passar para eles o repasse. Agora não sei se foi separado em outra coisa. Tem mais alguma coisa que eu não tô sabendo, mas um  
**Isabelle Baldussi Chagas:** É, então porque se não tem nenhum comentário assim, deve ter sido algo que a galera soltou na reunião e é isso. Então, às vezes era uma ação que nem tipo faria tanto sentido. Deixa eu só relembrar como que tava escrito aqui.  
**Guilherme Ryu Kobori:** Isso, isso pode ser algum marcador de quais, quais contratos tem que ser enviados perto de mim?  
**Elisa Basbaum De Souza Vieira:** dá repasse, você disse, mas a não ser um evento, né?  
**Guilherme Ryu Kobori:** É, vocês vão mandar o evento de tudo, independente se admin  
**Elisa Basbaum De Souza Vieira:** É, na verdade, uma das ideias vai ser, a gente vai ter todos os contratos eh do admin guardados aqui. Aí a gente vai quando a gente não achar dentro da nossa base, a gente vai olhar nessa coluna, nessa tabela.  
   
 

### 00:31:41

   
**Elisa Basbaum De Souza Vieira:** Olhando nessa tabela, a gente manda para lá, porque senão vira um erro de conciliação nosso aqui.  
**Guilherme Ryu Kobori:** aqui.  
**Rafael Macedo:** Ô gente, eh, no adminim pros contratos que foram migrados ali pro MDO, ele vai continuar sendo alimentado ou não?  
**Guilherme Ryu Kobori:** durante os dois meses de transição. Sim.  
**Rafael Macedo:** Tá bom. Tá. Ô, e Elisa, tem alguma forma, não sei se é com você ou seria com Wudson, como que a gente vai saber se o contrato ele vai estar no MDO ou no admin? Eh, por exemplo, pesquisei uma CCBX, não achei no MDO, ten que pesquisar no admin. Tipo assim, eu não não vou ter tipo uma informação, ah, CCB permanece no admin, não teria como ter uma tabela auxiliar para quem tiver consultando. Eu pergunto porque já no admin é muito ruim de pesquisar CCB, né? A gente, eu acho que deveria ter uma marcação desses contratos que foram migrados, tá bom? Dos dois lados. Se eu estou trabalhando no MDO, saber que esse contrato permanece no adminim e se eu estou trabalhando no admin esse contrato foi migrado pro MDO, por isso que ele não tem mais pagamentos vinculados, tá bom?  
   
 

### 00:32:48

   
**Rafael Macedo:** Eh, é muito ruim de pesquisar contrato no admin, tá gente? Isso aqui eu digo de experiência de conciliação. Tem casos que a gente fica 10 minutos aqui pesquisando para saber onde que vai fazer uma baixa, tá? Aleluja.  
**Elisa Basbaum De Souza Vieira:** Tá. É, no adminim eu acho que não sei se eu tinha ouvido sem alguma conversa que eles iam ser desativados, não iam depois que migrasse, parasse de ser ativo lá ou não, gente?  
**Guilherme Ryu Kobori:** É sim, depois dos dois meses de transição vão sendo ativados lá.  
**Elisa Basbaum De Souza Vieira:** Então o problema seria nesses dois meses, né? Porque aí vai ficar tipo metade metade.  
**Guilherme Ryu Kobori:** Talvez. Eu acho que durante os dois meses vale consultar sempre primeiro no no admin. Eu acho que as as cobranças ainda vão continuar sendo por ali, né? E aí pós transição, eu acho que quando a gente invalidar, a gente pode marcar ali o que que foi de fato invalidado, porque foi mandado para FOPS. Talvez fique claro. Acho que essa experiência a gente ainda não parou para pensar como vai ficar.  
**Isabelle Baldussi Chagas:** É, preciso adicionar alguma ação aqui, pessoal.  
   
 

### 00:33:52

   
**Isabelle Baldussi Chagas:** Não seria esse, né?  
**Elisa Basbaum De Souza Vieira:** É, não é só é assim, na verdade eu acho que esse primeiro é o a dúvida que eu não sei o que que é esse esse daí, esse primeiro evento, porque aí aquele ali de avisar o admin que esse mesmo pagamento é o de repasse, que é o terceira da a terceira linha. É sim.  
**Isabelle Baldussi Chagas:** Vou deixar grifada aqui, mas qualquer coisa eu arranco fora. Pode ser que seja algo duplicado que a gente falou, tipo, em frases diferentes, ficou subtendido aqui, tá? Aí tem um outro, tá para 18 de agosto, esse daqui, tá, Elisa?  
**Elisa Basbaum De Souza Vieira:** Tá.  
**Isabelle Baldussi Chagas:** Eh, criar fechamento para dar baixa nas parcelas recebidas, se a gente optar por apenas ouvir o evento de pagamento. Isso daqui é, tá com benefícios. Você basicamente ouvir o evento.  
**Marcos Borba:** É, tem v colocou item de cima, né?  
**Elisa Basbaum De Souza Vieira:** É, eu ouvi o evento, velho.  
**Marcos Borba:** É. E saber conciliar com base nisso.  
**Elisa Basbaum De Souza Vieira:** lidar com ele.  
**Marcos Borba:** Exato.  
   
 

### 00:34:55

   
**Marcos Borba:** A gente tem que mudar a conciliação como é feita hoje para ser com base nesse evento, né? Então, eh saber gerar fechamento para isso, é saber conciliar com base nesse evento. Então, mas sim, o gatilho é o evento.  
**Isabelle Baldussi Chagas:** É, vai ter que o prazo vai ter que ser depois daqui do do time de Billing, né?  
**Marcos Borba:** Vai ter que ser entre isso e no máximo até novembro, né, que é quando a gente já começa a cobrar lá no na data prévia, né?  
**Isabelle Baldussi Chagas:** Eu vou colocar DBD.  
**Marcos Borba:** Ou melhor, desculpa. É, tá certo. É isso. Novembro a gente já começa a receber o primeiro pagamento, tá certo?  
**Isabelle Baldussi Chagas:** Tudo que for muito longe a gente vai estressando. Conforme foram forem tendo as entregas, a gente vai meio que nos planejando com os prazos posteriores, tá?  
**Marcos Borba:** Mhm.  
**Isabelle Baldussi Chagas:** Criar um fechamento para dar baixa na parcela. fechamento pode impactar no admin, pois a parcela sempre vai esperar no pagamento PJ que está previsto. Isso daqui vocês sabem o que que faz sentido manter  
**Marcos Borba:** Mesma coisa, não é? mesmo mes  
   
 

### 00:36:06

   
**Guilherme Ryu Kobori:** É, eu acho que sim. Acho que tá dando uma prévia. Talvez a gente nem opte por uma opção que não crie fechamento, mas eu entendo que é o mesmo de cima. A ideia da registrar o pagamento.  
**Isabelle Baldussi Chagas:** aí. Encaminhar contratos para data prév.  
**Marcos Borba:** falou no item de cima. Isso a gente tem que fazer de qualquer forma, né, antes, né? Teve algum item que a gente falou sobre tombar os contratos? Não, a gente passou nele em algum momento.  
**Isabelle Baldussi Chagas:** Tá lá em cima. Será?  
**Marcos Borba:** Ah, desculpa que aqui já é o fase dois, né? É. Eh, a gente falou na fase um aqui, enfim, a gente tem que eh tem que mandar esse contrato para data prévio também, né?  
**Isabelle Baldussi Chagas:** E a data que a gente pode pôr aqui.  
**Marcos Borba:** Ó, desculpa só. Qual que é o público dessa fase aqui?  
**Isabelle Baldussi Chagas:** Esse aqui a gente tá falando de de clientes que estão no admir, vão ficar no admir, não é fase dois ainda. Esse daqui de repente a gente pode jogar pra frente porque é uma fase dois porque a gente tá falando de encaminhar contato com o datapmio.  
   
 

### 00:37:15

   
**Isabelle Baldussi Chagas:** Eu acho que deve ter uma ação dessa aqui já na fase dois.  
**Marcos Borba:** É, a gente tava trabalhando com a data preg sempre no dia 21. Então acho que aqui pra gente conseguir migrar esses contratos para lá, talvez essas reuniões que a gente comentou antes de ter ali para reestruturados, por exemplo,  
**Isabelle Baldussi Chagas:** Eh, sim.  
**Marcos Borba:** a gente tem que definir antes de migrar eles para data prévia, né? Porque a gente tem que acertar o contrato para poder estar íntegro para mandar para lá, né?  
**Isabelle Baldussi Chagas:** Total. Tá total.  
**Marcos Borba:** Não é? Eu acho que essa ação aí ela depende de de algumas definições desses públicos, né? Aqui a gente tá falando dos 30%, né? E 80% entra só sinal, não estruturado, estruturado e tal. Acho que pelo menos as nossas dúvidas são nos estruturados aqui, tá?  
**Isabelle Baldussi Chagas:** Uhum.  
**Marcos Borba:** Dos que a gente vai estruturar. Eu acho que esses são eh a gente precisa estruturar antes, né?  
**Isabelle Baldussi Chagas:** Beleza, concordo. Tá.  
**Marcos Borba:** Uhum.  
**Isabelle Baldussi Chagas:** H, criar marcação que esse contrato está sendo administrado no admin, não fic.  
   
 

### 00:38:16

   
**Isabelle Baldussi Chagas:** Isso aqui também tá com benefícios. Acho que é mais para diferenciar, né?  
**Marcos Borba:** É, eu acho que aqui entra o ponto que o Rio comentou, né?  
**Elisa Basbaum De Souza Vieira:** Yeah.  
**Marcos Borba:** A gente vai marcar o contrato que tá que vai ser invalidado quando ele for migrado e o contrato que continua ativo, né, é o que tá. Então, eh, a gente já tinha mapeado isso aqui também, isso vai ter que ser depois de tudo isso acontecer, né?  
**Isabelle Baldussi Chagas:** Tá. Qual prazo a gente pode pôr?  
**Marcos Borba:** Depois da carência aí também, né?  
**Isabelle Baldussi Chagas:** seria a partir de novembro ou antes.  
**Marcos Borba:** É, seria a partir de novembro, mas a gente não pensou muito ainda como fazer isso, tá?  
**Guilherme Ryu Kobori:** Sim. Não sei se seria necessário uma marcação adicional ou se o contrato está ativo já seria suficiente.  
**Marcos Borba:** Mas beleza, temos que fazer isso até lá. na nossa invalidação dos contratos que a gente migrou para cobrar eh para tirar do admin, vamos dizer assim, né, 70%. Naturalmente já vai acontecer isso, né? Então acho que aqui a nossa ação é invalidar esses contratos, né?  
**Guilherme Ryu Kobori:** Sim.  
   
 

### 00:39:22

   
**Marcos Borba:** Acho que é isso que a gente tem que fazer. Да.  
**Isabelle Baldussi Chagas:** Aí tem aqui criação de marcação de pagamento PFPJ. Hoje para um contrato recendido não temos marcação de pagamento PJ. Ele está se ele está ele estando no admin ou em FOPS. Isso daqui a gente vai criar essa marcação de para diferenciar pagamento PFPJ.  
**Marcos Borba:** Aonde que é essa marcação?  
**Isabela Machado:** por favor.  
**Marcos Borba:** Perdi um pouco o meu filho.  
**Isabelle Baldussi Chagas:** aqui, ó.  
**Isabela Machado:** O ponto aqui, tá gente, é que quando a gente fala do admin, a gente tem origens de pagamento muito bem definidas ali, né? Se foi um boleto de quitação, se foi um boleto de antecipação, se foi um boleto de verba reccisória, de pagamento padrão, etc.  
**Elisa Basbaum De Souza Vieira:** Чте?  
**Isabela Machado:** Isso a gente não pode perder assim, é uma é uma informação bem rica do para um lado analítico, mas também ali pro Rafa. Ô Rafa, entendo que para você também é bem importante ter esse tipo de manter esse tipo de visibilidade, né? Yeah.  
**Rafael Macedo:** Até acho que esse ponto é muito mais olhando para fins do que admin, tá bom?  
   
 

### 00:40:51

   
**Elisa Basbaum De Souza Vieira:** É, é que eu me perdi no na fala ali. Agora, agora que eu li melhor, eu entendi o que que é. É a marcação na base, né? A gente refinou também. Eh, é inclusive uma dúvida que surgiu quando a informação de pagamento é só realmente quem pagou, então PFPJ ou repasse ou vocês também querem saber se foi boleto ou Pix? Além disso, quando tiver Pix, né? Aí no momento seria a saeta, mas se um dia virar chegar a ter Pix importa também, precisaria ter, tá?  
**Rafael Macedo:** Precisa.  
**Elisa Basbaum De Souza Vieira:** Então seriam duas colunas novas, tá, na tabela e aí uma seria meio de pagamento e a outra pagador, algo do gênero, tá? E aí futuramente, Rafa, em algum momento a gente pode tentar botar isso no MDO, tá?  
**Rafael Macedo:** Tá bom.  
**Elisa Basbaum De Souza Vieira:** Nesse momento vai ser só uma tabela.  
**Rafael Macedo:** Até uma dúvida, quando você fala ali das tabelas, a dos dois lados tem que andar em paralelo, tá gente? Pros contratos que ficarem no admin também tem que ter a marcação entre boleto e Pix, tá bom?  
   
 

### 00:41:50

   
**Rafael Macedo:** Então ali eu não sei se é só billing, tem algumas marcações que não vão ter no admin que vão ter em Fops. Eu acho que são as duas squars being em benefícios aqui, porque isso vai envolvendo no Knab. Quando a Elisa comenta ali de Pix, tem um campo no kinab que a gente reporta pro Hangá, por exemplo, que a origem do pagamento, se é boleto ou Pix. E e hoje quando a gente fala de benefício, a gente não tem isso. Inclusive até os pagamentos que vem por TED pra gente, a gente reporta de forma incorreta pro fundo e já foi uma das solicitações e pontos de auditoria que a gente deveria reportar corretamente. Se for aproveitar para mexer nesse momento, eu já colocaria boleto, Pix e TED.  
**Isabelle Baldussi Chagas:** Beleza, gente, anotei aqui. E qual seria o prazo pra gente ter essas informações? Teria que ser no primeiro momento ou poderia ser mais paraa frente?  
**Elisa Basbaum De Souza Vieira:** É, esse a gente também refinou hoje. Eh, eu não não sei um prazo exatamente, tá? Porque esse também seria não é a top um prioridade das outras coisas. Eh, mas tá refinado, tá no no backlog para ser feito na ordem, sabe?  
   
 

### 00:43:01

   
**Elisa Basbaum De Souza Vieira:** Só não ser um prazo.  
**Isabelle Baldussi Chagas:** Cadê Elis?  
**Elisa Basbaum De Souza Vieira:** Isso no lado de Biling.  
**Isabelle Baldussi Chagas:** Acho que vale depois a gente, é, acho que vale depois a gente sentar para você me mostrar qual que é o a ordem que vocês estão planejando em fazer, que vai ser um um bom exercício também.  
**Elisa Basbaum De Souza Vieira:** Tá, tá. É que a gente refinou 2 horas agora como a tarde toda refinando, por isso que eu não tenho nada muito definido para você.  
**Isabelle Baldussi Chagas:** Não, mas boa notícia. Não, mas boa notícia. Sinal que vocês estão vocês estão olhando bastante aqui pro tema. E esse daqui, ó. Escutar os eventos disponibilizados por Billing. Tô entendendo que a gente já falou isso, não falou?  
**Marcos Borba:** tava lá em cima, né?  
**Isabelle Baldussi Chagas:** É, tá duplicado, né?  
**Marcos Borba:** É. Uhum. É, tava ali over eventos fechamento, alguma coisa enfim.  
**Rafael Macedo:** Posso aproveitar que tá falando de evento?  
**Isabelle Baldussi Chagas:** F.  
**Rafael Macedo:** Eh, um dos eventos que tem ali que parte de FOPS é a quitação do contrato na data prévia, tá bom?  
   
 

### 00:43:54

   
**Rafael Macedo:** Todo contrato quitado já tem uma API ativa, faz a exclusão do contrato lá na data pré. Isso de mim também tem que ter, tá bom? Eu não sei se dá para aproveitar o que já tem fins para aproveitar a PI, mas deveria ter. Tá bom. Todo contrato quando ele dá como quitado, a gente tem que ir lá na data préflusão. Isso ou quando ele chega na última parcela também de cobrança, tá, Rio? Se esse mês for a última cobrança dele para não ocorrer no mês que vem de novo, tem que ir lá excluir na data prévia.  
**Guilherme Ryu Kobori:** Que stream. Beleza.  
**Rafael Macedo:** Eu sei que tem a PI porque até semana passada a gente fazia isso manualmente, agora em FOPS tá rolando, mas acho que é legal de deixar no radar, tá bom? Se a gente não faz isso num contrato que foi antecipado, no mês que vem ele vai cobrar de forma indevida. Então, se puder adicionar essa linha, eu não vi isso lugar nenhum. Tá bom.  
**Isabela Machado:** É um bom ponto, Rafa. Bem lembrado.  
**Isabelle Baldussi Chagas:** Vamos lá. Como que a gente pode deixar aqui, Rafa?  
**Rafael Macedo:** Pode colocar a PI de exclusão de contratos data prévia.  
   
 

### 00:45:00

   
**Sergio Orugian Scudelari Telles:** Yeah.  
**Isabelle Baldussi Chagas:** Como que a gente coloca o comentário aqui só pro pessoal lembrar?  
**Rafael Macedo:** Eh, quitações antecipadas.  
**Isabelle Baldussi Chagas:** Perdão.  
**Rafael Macedo:** Quitações antecip acho que colocaria uma coisa de quitação antecipada.  
**Isabelle Baldussi Chagas:** Oh.  
**Rafael Macedo:** Todo contrato com quitação antecipada deve ser excluído na data prévia via P. Aí, Rio, eu não sei se isso ficaria do lado de vocês.  
**Sergio Orugian Scudelari Telles:** Mas não é só quitação, né?  
**Rafael Macedo:** Aqui em Fops, quem tocou foi o Ivan com o time dele, tá bom?  
**Isabela Machado:** Ô, B, eu deixaria Eh, eu ia falar isso porque principalmente pro legado, a gente vai começar a ter muita quitação natural, né?  
**Guilherme Ryu Kobori:** Eh  
**Sergio Orugian Scudelari Telles:** Antecipada, desculpa. É quitação, né?  
**Rafael Macedo:** É quitação, quitação geral, todo contrato quitado.  
**Sergio Orugian Scudelari Telles:** Так.  
**Rafael Macedo:** É, todos.  
**Isabela Machado:** Uhum. Yeah.  
**Sergio Orugian Scudelari Telles:** E e isso é feito por causa da política de precificação, né, que eles cobram por gestão lá do contrato, dados armazenados, uma coisa assim, né, Joel?  
   
 

### 00:46:01

   
**Rafael Macedo:** Uhum.  
**Isabelle Baldussi Chagas:** É quem, qual vai ser o time que vai olhar para isso, gente?  
**Isabela Machado:** Яшка.  
**Isabelle Baldussi Chagas:** Desculpa.  
**Sergio Orugian Scudelari Telles:** Vai ser benefícios, mas assim, só também deixando claro, são dois times, né? o que já faz a gestão hoje e mais agora benefícios dos contratos que vão estar no no sistema legado.  
**Isabelle Baldussi Chagas:** Bom, como a gente ainda nem a gente tocou nesse assunto agora, eu não vou nem pedir prazo, tá, pessoal? Aí a gente refina depois, tá? Eh, Isa, você ia falar alguma coisa?  
**Isabela Machado:** Não, eu ia falar exatamente o ponto que o Sérgio trouxe, tá? Que acho que é bom deixar que a equitação geral, porque no legado a gente já tem, novo consignado, obviamente tem as originações de três meses aí, então vai começar a ter casos, mas no legado a gente tem um volume expressivo de contratos ali que terminam todos os meses, né? Então é importante estar no radar, senão vai ser algo bem bem volumoso pra gente fazer manual, tá gente? É bem relevante mesmo. Que bom que você lembrou, Rafa.  
**Isabelle Baldussi Chagas:** Boa, gente.  
   
 

### 00:47:23

   
**Isabelle Baldussi Chagas:** Eh, fazer a conciliação via admin. Isso aqui tá duplicado também, né, galera? A jornada precisa ser ajustada de novo consignado. Revisitar a regra de consção do novo consignado do legado. Cortar fora aqui.  
**Rafael Macedo:** Não corta não. Não corta não.  
**Isabelle Baldussi Chagas:** Não, fala Rafa.  
**Rafael Macedo:** Volta aí. Isso. Eu acho que lá em cima, quando a gente fala dos eventos de repasse, eu acho que é um ponto, mas o fluxo de conciliação, ele também revisitado, tá bom? Quando a gente fala do admin, a gente não tem autonomia de emitir kinabes. A gente tem todos os knabs que são emitidos eh 2 horas da tarde, eh, e a gente pega essas informações e coloca ali dentro do fundo. Só que no novo consignado, eu não posso mais fazer 2 horas da tarde. Eu tenho que fazer até no máximo 11 horas toda conciliação para subir as informações de repasse pros fundos para todo mundo autorizar. Tanto é que a Elisa até criou pra gente em Fops uma tela de repasses, onde ela mostra pra gente por fundo o quanto que foi conciliado no dia, o quanto que eu vou estar repassando para cada uma das contas.  
   
 

### 00:48:23

   
**Rafael Macedo:** Então aqui a gente precisa verificar essa jornada de novo, tá bom? Não tem mais como ter essa dependência até 2 horas. Não tô falando que precisa ter uma tela de repasse dentro do admin, já que a ideia é em algum momento migrar tudo para fins, mas talvez algum dash para auxiliar a gente na contagem ali do valor de conciliação. M.  
**Elisa Basbaum De Souza Vieira:** É, eu marquei uma reunião na quarta, desculpa, eu marquei uma reunião na quarta para falar disso.  
**Marcos Borba:** esse aqui.  
**Elisa Basbaum De Souza Vieira:** Aí eu adicionei você, Marcos, a Marcela e o e o Rio. Tá aí, se não puder, vocês puderem querem sugerir outro que a gente já ia falar disso daí já a gente já resolve tudo junto.  
**Marcos Borba:** Beleza. Fechou. Fechou. Não, eu fiquei pensando só agora aqui. Eu sei que a gente não falou sobre ainda, mas o processo de conciliação hoje ele já existe, né? Hoje vocês já lidam com isso e já eh resolução desse problema já acontece. Eu imagino que aqui pro admin, posso estar pensando pequeno aqui nesse ponto, tá? Mas eu imagino que aqui pro admin a gente tem que estar preocupado em mais sensibilizar a parcela do que fazer o processo de conciliação, né?  
   
 

### 00:49:25

   
**Marcos Borba:** Então, tipo, eu não entendi esse ponto que o Rafa trouxe, por que ele por que mudaria do que é hoje, sabe?  
**Rafael Macedo:** Isso aí.  
**Marcos Borba:** Dado que o admin, nesse caso, a gente só vai refletir isso na parcela que tá aberto no admin.  
**Rafael Macedo:** Boa, boa. Eh, é porque tem o o ponto final ali da conciliação. Acho que não vai mudar. Acho que vocês lendo o evento a gente não vai ter problema nenhum. até melhor ao meu lado que eu não vou ter mais que fazendo split todo dia, mas todo o quiná de conciliação que foi gerado por adminir no fundo. Só que quando a gente fala do econsignado, eu tenho uma mudança de horário. Eu não faço mais a conciliação na parte da tarde. Então hoje como que funciona o antigo consignado? Duas horas vocês emitem o Knab até umas 4 horas eu consigo fazer os repasses para as contas dos fundos e eu consigo conciliar até às 5 e eu faço todas as baixa dentro do dia. Quando a gente fala do econsignado, uma vez que a gente mudou pro Santander, a minha janela de aprovação de repasses para as contas dos fundos para processar os quinabes até 2 horas. Então eu preciso que os kinabs sejam emitidos mais cedos, entendeu?  
   
 

### 00:50:20

   
**Rafael Macedo:** E o que eu tenho também a informação do valor de conciliação.  
**Marcos Borba:** Perfeito. Entendi. Entendi. Então ainda vai continuar fazendo de mim porque tá lá o o contrato, né? Tá certo.  
**Isabelle Baldussi Chagas:** Beleza, gente. Isso, essa ação tá com prazo do dia 18 de agosto. Seria isso mesmo?  
**Rafael Macedo:** Eu acho que é mais para frente, até porque a gente não vai ter nenhum pagamento para mudar agora nessa jornada, viu?  
**Marcos Borba:** Eh, isso aí  
**Rafael Macedo:** Eu acho que não entra como prioridade, mas é como requisito para operação em novembro.  
**Isabelle Baldussi Chagas:** Beleza. Aí, gente, tem aqui fluxos de cobrança, mas isso é algo que a gente vai falar eh no grupo de trabalho à parte, então acho que eu nem vou entrar muito aqui no mérito. Aí tem uma outração: se preparar para estruturações sem contratos relacionados. Os contratos do admin vão subir no datap prévio, porém não vão entrar em FOPS, ou seja, vai chegar uma esuração em FOPS, onde não vamos localizar o contrato e teremos que trabalhar nesse erro.  
**Elisa Basbaum De Souza Vieira:** É, esse daí entra no mesmo dos dos outros.  
   
 

### 00:51:18

   
**Isabelle Baldussi Chagas:** Acho que é, eu acho que é um é um é um pacote que tá dentro dos demais, né?  
**Elisa Basbaum De Souza Vieira:** Primeiro que a gente agora não vai ouvir a estruturação, mas quando ouvir ela vai ser tratada possivelmente igual a gente trata os erros do repasse. Ne.  
**Isabelle Baldussi Chagas:** Beleza? Aí tem aqui por último envio de contatos ativos não renegociados no pré-targetam SCD mais só sinal. Dependência de fim offs para entendimento das tabelas e cruzamento das informações.  
**Guilherme Ryu Kobori:** Acho aquilo que a gente falou que a gente entendeu que não vai dar para enviar.  
**Isabelle Baldussi Chagas:** Então, já tá concluído, tá concluído, mas tá cancelado.  
**Guilherme Ryu Kobori:** É quase cancelado, na verdade.  
**Marcos Borba:** Stó de pagamentos, né? Uhum.  
**Elisa Basbaum De Souza Vieira:** A conclusão é que não vai ter.  
**Isabelle Baldussi Chagas:** Tá bom, gente? Aí eu acho que esse papo de reestruturação também a gente vai ter que marcar um papo à parte, tá? Eh, porque acho que vai ter muitos alinhamentos para fazer. Eh, aí eu só queria passar com vocês rapidinho, eh, o que que a gente enxerga na fase dois, tá?  
   
 

### 00:52:38

   
**Isabelle Baldussi Chagas:** Aqui eu acho que ficou meio porque assim, vão ter sinergia, porque a gente vai ter contratos em FOPS e contratos no admin. Alguns vai ser ação pros dois, pros dois cenários. Alguns vão ser ações separadas. Então para contratos que vão estar em Fops vão ser ações diferentes, para contratos que estiverem no admin vão ser diferentes. Eh, falando primeiro desses contratos que vão para FOPS, quando a gente for migrar pro data prévio, a gente vai ter que criar uma marcação em FOPS para evidenciar o que já foi migrado pro data prevév, que era o que a gente tava falando, né? eh de criar uma marcação para falar que ele já foi migrado com data prévio. Isso daqui tava com fins e a gente vai ter que disponibilibrar essas informações via PI para benefícios consumir. Eh, não tem ninguém mais de FOPS aqui, né? Todo mundo saiu.  
**Elisa Basbaum De Souza Vieira:** A gente tá, mas acho que desse daí é de lã, eu acho.  
**Rafael Macedo:** Yeah.  
**Elisa Basbaum De Souza Vieira:** Aí eu acho que não tem ninguém.  
**Guilherme Moreira:** É, mas dúvida benefícios vai realizar verbação na data préve e L vai controlar isso?  
   
 

### 00:53:53

   
**Elisa Basbaum De Souza Vieira:** Então não é loua. Quem quer?  
**Guilherme Moreira:** Não, meu ponto é só que é um time que tá realizando ação e e no outro time vai ficar o controle se o dado tá migrado ou não. Ou essa informação de qual a partir de qual esteiro o contrato tá rodando. É qual das duas coisas? Se ele foi averbado ou se ele tá na esteira de cobrança de Finop benefícios.  
**Rafael Macedo:** Ô Moreira, o que eu entendi aqui é que são os contratos que já vão estar em FPS, que aí tem sinergia com LAN, tá bom? Acho que a gente não tá falando dos contratos que ficaram ali no admin. Então eu entendi nesse que também seria o time de Luan de conseguir repassar essas informações, não.  
**Isabelle Baldussi Chagas:** Então não tem ninguém aqui para passar pra gente refinar um prazo, né?  
**Rafael Macedo:** No.  
**Guilherme Moreira:** No.  
**Isabelle Baldussi Chagas:** Beleza? Aí tem aqui adicionar chamada do NPI para remover a cobrança pós migração. Isso daí que teria tá com benefícios. Acho que até o tinha comentado que já existe uma API de cancelamento de cobrança no do NPI. Daí a gente remove esse cara ali dos canais digitais, né, de WhatsApp, pera, app, etc.  
   
 

### 00:55:14

   
**Isabelle Baldussi Chagas:** Então, acho que aqui é mais como como a gente consegue conversar as situações. Isso daqui tá claro para benefícios.  
**Guilherme Ryu Kobori:** Isso é só para novembro, né?  
**Marcos Borba:** ia falar isso agora e em relação à data.  
**Isabelle Baldussi Chagas:** É, a gente tá falando migração para data prév, tá gente? Então, acho que são coisas mais para frente. Aí tem a parte de antecipação de parcelas durante o período de migração. Eh, como que a gente vai, porque assim, se o cliente quiser adiantar alguma adiantar alguma parcela nesse período de migração, o que que a gente vai fazer, né?  
**Guilherme Ryu Kobori:** M. Yeah.  
**Isabelle Baldussi Chagas:** Então, acho que aqui acho que vale até puxar uma conversa para entender melhor. E cancelar os contratos pós migração, mas pagamentos da folha de setembro que vence em outubro. Também entendo que vai ser algo paraa frente, né?  
**Marcos Borba:** É, a gente falou um pouco no item, no no grupo de cima, né, validar aqui, manter ativo no no admin só que de fato tá sendo cobrado, vai continuar sendo cobrado.  
**Isabelle Baldussi Chagas:** Tem mais alguma ação, pessoal, que vocês enxergam no pós aqui?  
   
 

### 00:56:33

   
**Marcos Borba:** Benefícios. Acho que só tem mais uma que é aí voltado paraa esteira do e consignado. Eh, a esteira saber ler o saldo devedor, seja de do admin ou de fins. Hoje para identificar contrato alegado, a gente só olha o admin, né? E aí a partir da virada a gente precisa saber olhar pros dois músos. Isso também tem que ser no pós eh pósmigração.  
**Isabelle Baldussi Chagas:** Para qual grupo você encaixa? Para qual grupo se Ah, não posso.  
**Marcos Borba:** Aham. Aí é uma ação de benefícios também.  
**Isabelle Baldussi Chagas:** Como que como que é? Ô, ô, Gorba.  
**Marcos Borba:** Eh, saber lidar com saldo devedor de Finops mais  
**Isabelle Baldussi Chagas:** Fechado. Aí por último aqui é contratos que estão no admito do datapé. Então o que que a gente precisaria fazer? Chamada para fazer a verbação do contrato. Criar API para verificação dos contratos já verbados. ter API para receber as informações de benefícios e mapear como podemos pegar a informação do vínculo empregatício e matricos clientes nos contratos de benefícios FIOPS.  
   
 

### 00:57:49

   
**Isabelle Baldussi Chagas:** Tinha eh rastreado essas quatro, tá? Eh, algum ponto aqui para trazer algum comentário? Não, é isso, gente.  
**Marcos Borba:** No.  
**Isabelle Baldussi Chagas:** Só os guerreiros ficaram aqui até 6:30, hein?  
**Elisa Basbaum De Souza Vieira:** Fala isso, todo mundo foi embora.  
**Isabelle Baldussi Chagas:** Só ficou os meros mortais aqui, gente.  
**Sergio Orugian Scudelari Telles:** M.  
**Isabelle Baldussi Chagas:** Já que a gente tá aqui, eu vou eu vou mais dois minutos aqui só para compartilhar com vocês os grupos de trabalho que a gente tá e entender quem que precisa participar. Tá? Então, o primeiro grupo que a gente vai ter de recindidos. Quem que deveria estar nesse papo pra gente discutir sobre recindidos?  
**Elisa Basbaum De Souza Vieira:** Eu acho que vale eu entrar porque vai ter umas regras, na verdade é calma. É rede sentidos em que sentido? Tudo.  
**Isabelle Baldussi Chagas:** Como a gente vai atacar os encendidos?  
**Elisa Basbaum De Souza Vieira:** Ah, não. Aí eu acho que talvez eu não. Para mim é mais regras.  
**Isabela Machado:** Eu acho que é benefícios, né, gente?  
   
 

### 00:58:56

   
**Elisa Basbaum De Souza Vieira:** Eu preciso saber de regras que a gente vai atuar nosidos. Cancela.  
**Marcos Borba:** Ja.  
**Isabela Machado:** Porque eu acho que tem uma uma decisão se é a gente mantém eles no admin enquanto não tem uma confirmação se me se consegue fazer a verbação ou não. Me parece que sim. Me parece que é um um caminho melhor. Eh, mas de qualquer forma tem toda a parte de tentar verbar em via benefícios, né, que a gente já tá falando de benefícios a ver todos os contratos ativos. Então, entendo que rescendido seria a mesma lógica. eu acho que é mais benefícios e aí eu não sei se precisa ter alguém talvez de collections, né? Porque pode ser que impacte alguma coisa ali da gente tirar esses caras, tipo, em dando certo, eu averbar se eu não vou precisar tirar ele do recupera.  
**Isabelle Baldussi Chagas:** Tá, coloquei o Vitorou.  
**Elisa Basbaum De Souza Vieira:** É, daí é o Vittor.  
**Isabela Machado:** É, aí eu acho que é o Víor.  
**Elisa Basbaum De Souza Vieira:** É ou não? Eh,  
**Marcos Borba:** Mas o eu fiquei pensando na por enquanto a gente não conseguiria, sabe que não conseguiria levar eles nesse lote, né? Porque provavelmente quando a gente fosse consultar lá o vínculo, ele não tem vínculo, né?  
   
 

### 01:00:11

   
**Isabela Machado:** Então, o que que a gente se comprade, gente? Isso daqui é meio assim, ó. A gente se comprometeu com o Sérgio a tentar, honestamente, eu acho que é muito mindset de tipo o não já temos, tá? Honestamente, com tudo que eu li lá, documentação que a gente conversou e tudo mais, eu acho que a gente vai tentar e vai esbarrar no não. Então, eu acho que vai ser muito uma conversa de tipo, qual que é o mínimo esforço para eu tentar? Então, o mínimo esforço para eu tentar é deixar ele na de mim e já pensar de tipo, putz, deu certo, o que que eu faço? Eu acho que talvez seja isso a conversa, tá gente?  
**Isabelle Baldussi Chagas:** Yeah.  
**Isabela Machado:** Mas acho que o importante vai ser só a gente se comprometer a fazer o teste. E aí se fizer o teste, esbarrou que não pode porque tem a data de desligamento, tá dentro do esperado, tá gente?  
**Marcos Borba:** Beleza.  
**Isabelle Baldussi Chagas:** Só para não falar que a gente vai ignorar o que o que o Big Boss falou, né? É, beleza, gente.  
**Isabela Machado:** É isso. É, é o Não, já temos, gente.  
**Isabelle Baldussi Chagas:** Aí tem a questão de gestão de duas parcela de carência no de mim.  
   
 

### 01:01:13

   
**Isabela Machado:** M.  
**Isabelle Baldussi Chagas:** mesmo fórum é benefícios e collections.  
**Marcos Borba:** benefícios. Com certeza. Eu não sei se mais gente.  
**Isabela Machado:** benefícios, com certeza. Eu acho que talvez collections, porque se a gente não recebesse esse pagamento, a gente precisa decidir o que que faz com a banguela, né? Para onde ela vai, se vai cada uma para, se vai ficar de fato, cada uma não recupera, se a gente vai conseguir ficar com uma banguela.  
**Isabelle Baldussi Chagas:** Tá. Tá. Aplicativo, se a gente quiser mudar uma mensagem pro cliente ali, benefícios, né?  
**Elisa Basbaum De Souza Vieira:** Aí é benefício também, né?  
**Isabela Machado:** Então eu tenho, é, ó, é, eu tenho assim, ó, tem uma parte, gente, que é assim, o cara que vence dia 10, ele vai ficar como inadin e aí ele vai ligar em CX e vai falar: "Mas eu  
**Guilherme Ryu Kobori:** Que tipo de mensagem?  
**Elisa Basbaum De Souza Vieira:** A não ser que seja no pagamento.  
**Marcos Borba:** Acho que não.  
**Elisa Basbaum De Souza Vieira:** É.  
**Isabela Machado:** não tô indo adent, eu paguei a parcela". Então eu acho que ao invés de deixar lá como em atraso, que hoje fica, né, como em atraso, venceu, tá em atraso, eu acho que a gente vai ter que ter uma forma de deixar ele como status em validação ou em aberto, sei lá.  
   
 

### 01:02:32

   
**Elisa Basbaum De Souza Vieira:** Mas, mas aí, se a gente alterar essa regrinha que eu falei para ele não vai tá, porque o aplicativo não vai estar refletindo o atraso, eu acho.  
**Isabela Machado:** Tá? Então aí essa é uma ponta. Se isso for a solução, aí, talvez a conversa que a gente tenha que ter não é só de app, é é vencimento dia 10, né?  
**Elisa Basbaum De Souza Vieira:** É, eu acho que é melhor isso.  
**Isabela Machado:** É tipo impacto do do vencimento no dia 10, que aí talvez com essa solução a gente já contorna o ponto do app. O outro ponto de app que eu acho que pode vir a surgir, tá gente, que não é prioritário agora, seria daqui a pouco, quando a gente souber, tipo, ah, beleza, verbamos no datapev, queremos fazer o cara que eu  
**Elisa Basbaum De Souza Vieira:** Acho que sim.  
**Isabela Machado:** averbei originar, talvez tenha que ter um banner, alguma coisa de tipo agora você está novo consignado, pegue mais, faça uma uma solicitação aqui com a gente, alguma coisa assim, mas num quesito de originação. E eu acho que isso é muito mais novembro do que agosto, tá gente?  
**Isabelle Baldussi Chagas:** Так. Beleza. Réguas de cobrança.  
   
 

### 01:03:40

   
**Isabelle Baldussi Chagas:** É, é, é, é collections, né? Essa parte de a gente estruturar a régua, não recupera a questão de baixas que estão e essa parte de baixas também seria mais o time da Elisa ali, né?  
**Elisa Basbaum De Souza Vieira:** É, é collections.  
**Isabelle Baldussi Chagas:** A gente tava falando ali de fazer baixas manuais.  
**Isabela Machado:** Então, mas eu acho que é tudo, eu não sei se não valeria falar tudo no mesmo tabel, porque assim, ó, o dia 10 ele traz o impacto do cara ficar aí na gllent que aí eu tenho que refletir no app. Ele traz o impacto do cara ficar na implant que eu tenho impactos em recupere estratégia de cobrança. Eu tenho impacto de funding porque no final das contas, pelo que a gente entendeu, tá gente, em algumas conversas, contratos debank, a Elisa, acho que você tava que a gente só a gente consegue fazer a baixa de valor eh inferior ali, né? Só se for manual, se a gente subir um tentar subir em massa hoje, a gente não conseguiria. Então a gente tem que garantir que a gente contorna essa situação, porque vai ter um volume grande de contratos aí nessa situação.  
**Elisa Basbaum De Souza Vieira:** É, é até é e bem o mal dono da informação é a gente, tipo do vencimento.  
   
 

### 01:04:50

   
**Isabela Machado:** Então eu acho que tudo gira em torno do dia 10 da Belle.  
**Isabelle Baldussi Chagas:** Dá para juntar tudo, né?  
**Isabela Machado:** Eu acho que vai facilitar juntar tudo, porque talvez se a gente quebrar vai ter um ponto que a Elisa vai trazer e putz, na verdade ajuda o Víor e aí a gente põe todo mundo junto.  
**Elisa Basbaum De Souza Vieira:** Todos o resto tá escutando a gente. Um, por isso que eu falei que é uma coisa que pode ser um risco, porque o impacto é em todo mundo.  
**Isabelle Baldussi Chagas:** Boa. Beleza. Aí tem a o último que era do Endbank.  
**Elisa Basbaum De Souza Vieira:** O quê?  
**Isabela Machado:** Aha.  
**Elisa Basbaum De Souza Vieira:** Deb.  
**Isabela Machado:** Eh.  
**Isabelle Baldussi Chagas:** Acho que tem que ficar, tem que bater o que que é legado e consignado na Cíntia, né?  
**Elisa Basbaum De Souza Vieira:** Ah, você não é comigo.  
**Isabelle Baldussi Chagas:** Vou te colocar, pô.  
**Isabela Machado:** Esse é, esse é o Fábio que sabe explicar, Belle.  
**Isabelle Baldussi Chagas:** Vou puxar então. Margulhes.  
**Isabela Machado:** Esse é o Mergulhes. Talvez que ter um papo com Mergules para listar todos os riscos que ele enxerga.  
   
 

### 01:05:51

   
**Isabela Machado:** J bank.  
**Isabelle Baldussi Chagas:** Ah, tem um ponto que a gente esqueceu que é a questão dos reestruturados, né?  
**Isabela Machado:** para isso aí.  
**Isabelle Baldussi Chagas:** A gente vai ter que sentar e entender.  
**Marcos Borba:** É esse. Eu acho que inclusive para perto, né?  
**Isabelle Baldussi Chagas:** Acho que eles ter reestrutura o quanto antes, né?  
**Isabela Machado:** É. Sim. Sim. É.  
**Marcos Borba:** Pensando que eu tô a gente tá falando do tombamento, né?  
**Isabelle Baldussi Chagas:** A gente poderia usar amanhã ao final do dia, né? Das 5 às 6. Tem um horário já reservado. A gente poderia falar de reestruturados. Mas é isso, galera. Matamos. Então, mais algum outro ponto?  
**Sergio Orugian Scudelari Telles:** Por enquanto não.  
**Isabelle Baldussi Chagas:** Não, por enquanto não, né?  
**Elisa Basbaum De Souza Vieira:** Só só coisa.  
**Isabela Machado:** Só tudo isso.  
**Elisa Basbaum De Souza Vieira:** Bota mais. Só tá pouca coisa.  
**Sergio Orugian Scudelari Telles:** Quarta tem outro, né?  
**Isabelle Baldussi Chagas:** Gente, vocês vão cansar de ver a nossa cara, sério.  
**Isabela Machado:** É, é isso que eu ia falar.  
**Isabelle Baldussi Chagas:** Sorte que tá tá remoto.  
**Sergio Orugian Scudelari Telles:** Nossa.  
**Isabela Machado:** Esse person, gente, ó, vai chegar voando.  
**Isabelle Baldussi Chagas:** Daqui um mês é inverso. Minha nossa pelo amor de Deus.  
**Isabela Machado:** É, exatamente. Ja.  
   
 

### A transcrição foi encerrada após 01:07:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr