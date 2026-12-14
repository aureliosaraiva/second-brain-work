# **ð Observações**  

 ago. 14, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Kaique Alves](mailto:kaique.alves@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) <thiago.caetano@kanastra.com.br> [Maria Cazorla](mailto:maria.cazorla@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Karina Oliveira](mailto:karina.oliveira@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br>

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjA4MTRUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?usp=drive_web&tab=t.q15m9vpljph8) *(Algumas gravações estão indisponíveis)*

  
  

### **Resumo**

Reunião definiu ordem de migração para fundos e debateu melhorias operacionais em processos de auditoria e despesas.  
  
**Definição da ordem migratória**  
Definida a ordem lógica de migração para fundos como Auto 11 e Auto 10. A priorização visa mitigar riscos operacionais durante a transição para o ambiente de produção.  
  
**Otimização de checklists operacionais**  
Protocolos de transferência foram aprimorados para exigir comprovação legal de encerramento bancário. Procedimentos foram revisados para garantir a organização documental necessária para futuras auditorias.  
  
**Aprimoramento do controle contábil**  
Proposta a automatização do lançamento de despesas atrelada ao histórico para reduzir erros de classificação. Equipes buscarão padronizar o registro de custos de retomada de veículos.

  
  

### **Próximas etapas**

  - \[Fabio Margulies\] Alinhar Fluxo Angá: Agendar uma reunião com a Angá para alinhar o fluxo de integração dos fundos 10 e 12 e envolver o Felipe Aurelio nesta discussão.
  - \[Fabio Margulies\] Convidar Elisa: Convidar a Elisa Basbaum De Souza Vieira para participar da reunião com a Angá.
  - \[Thiago Caetano\] Validar Conciliação TED: Verificar com o Didico a conclusão do desenvolvimento referente à conciliação de TED e atualizar o status no sistema.
  - \[The group\] Cobrar Encerramento FitBank: Cobrar a comprovação do encerramento da conta do FitBank e a transferência de saldo residual.
  - \[Jonathas\] Enviar ajustes DF: Enviar os ajustes da Demonstração Financeira para a PWC hoje.
  - \[O grupo\] Revisar despesas: Revisar a lista de tipos de despesa e suas classificações contábeis. Garantir que todos os itens de despesa estejam contemplados corretamente na lista.
  - \[Ana Lucia\] Enviar nomes: Enviar para Kaique via Slack os nomes dos responsáveis pelo processo de custo de retomada.
  - \[Karina Oliveira, Ana Lucia, Fabio Margulies\] Organizar recuperação: Discutir e definir os responsáveis pela melhoria do fluxo de informação dos custos de retomada. Formalizar o processo de envio desses dados.
  - \[Netto, Jonathas\] Reunião despesas: Realizar reunião na segunda-feira às 19:30. Discutir os impactos e as melhorias necessárias para o módulo de despesas.

  
  

### **Detalhes**

*Did the screenshots in this section make your notes* [*better*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?entryPoint=multimodal&isGoogler=False&isBetter=True&confid=Nafzc8F8T-RIxH0Ex85UDxIWOBABMgUIigIgABgFCA) *or* [*worse*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?entryPoint=multimodal&isGoogler=False&isBetter=False&confid=Nafzc8F8T-RIxH0Ex85UDxIWOBABMgUIigIgABgFCA)*?*

  - **Planejamento do Novo Fluxo de Reestruturação**: Fabio Margulies abriu a discussão questionando se o tema de reestruturação ("de banguela") estava sob o escopo de Elisa Basbaum De Souza Vieira, mencionando que se trata de um novo fluxo diferenciado. Elisa Basbaum De Souza Vieira esclareceu que, embora seu time esteja auxiliando no processo juntamente com Igor, o desenvolvimento principal será realizado pela equipe de benefícios, especificamente com Carol, uma vez que a alteração impactará a área de L. Fabio Margulies mencionou que Erica (do time de Bank) organizou um grupo para discutir o assunto e agendou uma conversa com ele para detalhar o contexto e passar todas as informações necessárias ainda naquela tarde. Fabio Margulies informou que participaria da reunião atual em paralelo com outra da SUAP sobre cartões de benefícios ([00:00:44](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.llq4jr1o8jik)). Ao final, Fabio Margulies sugeriu iniciar as apresentações de planejamento, e Elisa Basbaum De Souza Vieira disponibilizou-se a projetar o roadmap que estruturou em épicos e temas ([00:01:43](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.vgazr2m6uq0t)).

  - **Roadmap de Desenvolvimento e Ordem de Migração dos Fundos**: Elisa Basbaum De Souza Vieira detalhou que o desenvolvimento da parte de fundação foi iniciado na mesma semana, visando preparar a primeira cessão da SCD para o primeiro fundo. O cronograma foi dividido em semanas, com previsão de finalização e migração total do primeiro fundo em 09/10, estando a equipe pronta para operar no ambiente de produção na segunda-feira subsequente (13/10), devido ao feriado de 12/10. Para mitigar riscos operacionais, Fabio Margulies sugeriu iniciar a migração por fundos com menor volume de movimentação, propondo o Auto 10 ou Auto 11, e postergar os fundos Tempos 2 e Tempos 4 para o final. Thiago Caetano recomendou especificamente o Auto 11 como ponto de partida para evitar o envolvimento inicial da gestora Angá no processo, observando que eles realizam a validação de critérios. Fabio Margulies inicialmente acreditava que a atuação da Angá restringia-se a assinaturas, mas Maíra Pincerato confirmou que, no Auto 10, a Creditas envia os dados para a Angá, que roda as validações de cessão como gestora e depois os transmite via API para a Canastra ([00:02:47](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.tb4c2464hggd)) ([00:11:53](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.hizjdhixpxme)). Após debates sobre a complexidade da rota de integração, Maíra Pincerato, Elisa Basbaum De Souza Vieira e Fabio Margulies definiram que a ordem lógica de migração será: Auto 11, Auto 10 (ou Auto 12, que compartilha o mesmo fluxo), Tempos 4 e Tempos 2 ([00:03:50](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.vq7qbsdsx4rw)).

  - **Estratégia de Integração e Alinhamento com a Gestora Angá**: Com a definição de que o Auto 10 exige a integração com a Angá, Fabio Margulies comprometeu-se a acionar Miguel, da Angá, para alinhar os ajustes técnicos e operacionais, incluindo Thiago Caetano na conversa ([00:04:35](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.tfq7wm16y1aw)). Thiago Caetano sugeriu que, durante o alinhamento, seja avaliada a real necessidade de os dados transitarem pelo sistema da Angá, visto que os critérios de elegibilidade podem ser montados e validados diretamente de forma interna, permitindo o envio direto do Auto 10 para a Canastra ([00:05:34](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.9n6hwj4veypk)). Netto ressaltou que a Angá, na condição de gestora, é responsável legal pelos critérios e provavelmente exigirá a validação ("newway"). Fabio Margulies relembrou que a estrutura desenvolvida por API para o Auto 11, Tempos 2 e Tempos 4 deve ser padronizada para qualquer administrador ou gestor. Netto explicou que o fluxo do sistema processa de duas formas: ou o originador envia os dados e os validadores processam diretamente, ou o sistema pausa na etapa de aprovação do gestor para que este consuma as informações e devolva um \*webhook\* de aprovação ou rejeição ([00:06:37](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.ui76obf60wpn)). Netto enfatizou a necessidade de manter um fluxo padrão da Creditas através do "Tub", plugando a Angá estritamente na etapa de aprovação do gestor, rejeitando soluções temporárias ("gambiarras") de triangulação de dados. O grupo concordou em alinhar o discurso técnico e comercial firme na reunião semanal de quarta-feira antes de formalizar a proposta à Angá ([00:08:14](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.h8r8qnhhdovv)).
  - **Fluxo Atual de Dados e Relatórios com a Angá**: Em resposta ao questionamento de Netto sobre o funcionamento do fluxo atual com a Angá, Fabio Margulies e Maíra Pincerato explicaram que a Creditas envia as informações para a gestora no formato de arquivo. A Angá realiza as validações pertinentes, transforma os dados em um comando de cessão e os transmite para a Canastra via API integrada, fechando o bloco da sessão ([00:09:32](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.udityzexyc7a)). Maíra Pincerato informou que, no modelo do Auto 10, a ponta de recebimento da Creditas para a Angá repete o padrão atual, e o envio da Angá para a Canastra já é totalmente automatizado via API. Netto indagou sobre quais dados da Tech Hub a Angá consome, e Maíra Pincerato indicou que, a princípio, são consumidos apenas relatórios financeiros e operacionais, como os de liquidação, comprometendo-se a checar os detalhes técnicos para confirmar. Netto validou que todos os envolvidos operam atualmente na versão V3 do sistema ([00:10:29](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.c6pckm3tzw9y)).
  - **Alinhamento do Cronograma Interno e Interdependências no Notion**: Netto solicitou a revisão do status do projeto no Notion para avaliar os impactos e as interdependências técnicas que poderiam travar a entrega da reestruturação total da Creditas. Elisa Basbaum De Souza Vieira reapresentou o roadmap focado em integração estrutural, detalhando as etapas de fundação, saída, preparação, integração, liquidação, renegociação e revertância ([00:10:29](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.c6pckm3tzw9y)) ([00:12:43](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.l937m4a0xe1x)). Thiago Caetano e Maíra Pincerato revisaram os pontos em andamento: o desenvolvimento de rotas via API para retorno na tela da CERC foi agendado para a semana de 13/10 e não atua como indexador de bloqueio técnico, pois é um processo 100% interno. O fluxo de controle de CDB e o armazenamento interno de laços da plataforma de guarda de termos também foram classificados como sem impacto de travamento para a Creditas ([00:14:12](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.as71rj201gk5)). Thiago Caetano informou que o desenvolvimento de retorno via API para a CERC sobre a efetivação das cessões já está em andamento do lado técnico e alinhado com Adriano, sendo que para o fluxo de cessões o mecanismo já existe ([00:24:33](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.2alj45329l6)). Elisa Basbaum De Souza Vieira pontuou que o sistema atual já acusa erros retornados pela CERC, mas carece da especificação detalhada de tais falhas na interface para que a operação consiga atuar e corrigir os problemas, o que ficou definido como uma pendência de tratamento ([00:25:41](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.t0iyqgz678qn)).
  - **Automação da Conciliação de TED e Implementação do Cockpit**: Thiago Caetano reportou que a automatização da conciliação de TED, anteriormente realizada de forma manual, está em fase de conclusão técnica, restando apenas uma validação com Didico para atualizar o status para concluído no Notion ([00:15:28](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.hywnsc783v0)). Quanto ao Cockpit de conciliação, Netto questionou se o sistema havia sido liberado para a equipe da Creditas. Thiago Caetano explicou que o atraso na liberação ocorreu devido a exigências rigorosas de \*cybersecurity\* e do time de dados, pois o modelo anterior consumia cerca de 50 GB por requisição, gerando custos excessivos. Como solução estrutural, a equipe de engenharia eliminou o trâmite de arquivos físicos e espelhou os estoques da CERC diretamente no banco de dados BigQuery (BQ). A conciliação passará a rodar integralmente via BQ, e o Cockpit atuará apenas como interface para a exportação (\*exports\*) dos resultados consolidados ([00:18:43](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.ug207q2leooj)). Com o envio do IP da Creditas por Rafa para atender aos requisitos de segurança, Thiago Caetano estipulou que a liberação do Cockpit ocorrerá imprevisivelmente na semana seguinte ([00:19:49](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.npulwzvfn77s)).
  - **Políticas de Estoque e Alinhamento sobre Cancelamento de Contratos**: Thiago Caetano ressaltou a necessidade de alinhar com os cedentes (como a Bank e a Angá) os critérios para cancelamento de contratos em cessões realizadas fora da CERC, citando dificuldades de registro enfrentadas no Auto 8 ([00:19:49](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.npulwzvfn77s)). Fabio Margulies explicou que existem duas frentes de alinhamento coordenadas com a Bank: a obrigatoriedade de manter o estoque da CERC permanentemente atualizado para viabilizar cessões a qualquer momento e a resolução de falhas sistêmicas que ocorrem durante renegociações de títulos. Fabio Margulies enfatizou que o processo desenhado exige que movimentações excepcionais sejam tratadas por cancelamento administrativo e não por liquidação financeira, eliminando problemas operacionais históricos. Fabio Margulies confirmou que Rafa já notificou o time da Angá (através de André, contato operacional dos fundos 8, 9 e 10) sobre essa diretriz ([00:20:45](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.6cpdye6nx34r)). Para evitar o envio de contratos desconciliados ou com renegociações concomitantes a uma cessão no mesmo dia, Fabio Margulies informou que o controle definitivo será automatizado no projeto de integração, mas atualmente a equipe realiza a validação manual do estoque do fundo antes do envio ([00:15:28](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.hywnsc783v0)). Elisa Basbaum De Souza Vieira complementou que o acordo com o time de tecnologia da Canastra prevê que qualquer validação ou erro reportado pela CERC reflita diretamente no sistema, travando novas comunicações até que o comando anterior receba o \*status\* de sucesso ("OK"), ordenando os fluxos entre Creditas, Canastra e CERC ([00:17:43](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.piz6bhv0giw7)).
  - **Automação de Assinaturas de CCB e CCI na Plataforma IDT**: Netto e Thiago Caetano cobraram Fabio Margulies sobre o andamento do fluxo automatizado e assinatória de CCI para os fundos de Home Equity, destacando que esta era a terceira reunião consecutiva em que o tema era pautado sem evolução ([00:21:51](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.fy4jtl3ztkgh)). Thiago Caetano apontou que a plataforma IDT atualmente comporta apenas CCBs (sendo denominada inclusive de "iCCB"). Fabio Margulies esclareceu que a IDT foi contratada especificamente para o fluxo de Auto e Consignado devido à necessidade de automação de endossos exigida pela Clix. As operações de Home Equity permanecem sob o processo manual legado, onde os termos são recebidos e validados por e-mail, o que Thiago Caetano classificou como uma rotina dolorosa para a equipe ([00:23:00](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.s5mtxan9zoiy)). Fabio Margulies reconheceu que o tema estava estagnado e comprometeu-se a revisar o processo, propondo avaliar a migração da assinatura dos termos de Home Equity para a IDT através de certificado digital A1 automático, caso a plataforma demonstre suporte técnico ([00:24:33](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.2alj45329l6)).
  - **Organização do Passivo de Documentos Legados e Checklist de Auditoria**: Netto relembrou o redesenho dos fluxos operacionais conduzido com o time jurídico para centralizar o armazenamento de documentos de forma organizada para auditorias, evitando cobranças recorrentes à Creditas ([00:25:41](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.t0iyqgz678qn)). Jonathas (da contabilidade) confirmou que o checklist de auditoria foi institucionalizado para os eventos futuros. Contudo, persiste um passivo de documentos decorrente de incorporações e cisões de fundos antigos ocorridas nos últimos anos, concentradas majoritariamente na Creditas (cerca de 90% dos casos) ([00:26:53](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.rnlxpm5p7psp)) ([00:35:32](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.6xbz20kt25f3)). Em relação a uma amostragem anterior de 40 documentos, onde 20 estavam pendentes, Jonathas informou que a pendência atual se concentra em eventos de dezembro, especificamente na obtenção de demonstrações financeiras da Banvox para o produto de consignado, além de termos e lastros de sessões de 2023 feitas fora do sistema. Essa listagem de 50 itens pendentes foi formalmente direcionada à equipe de Kaique Alves, com o suporte de Larissa. Thiago Caetano ressaltou que as sessões de setembro de 2023 caíram na amostragem da auditoria e exigem a localização física dos lastros ([00:28:15](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.l95ggqu0wal6)). Jonathas e Netto definiram que, superadas as exigências da auditoria vigente, a equipe não fará buscas retroativas de outros legados, focando estritamente no fluxo documental para frente ([00:29:25](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.pr8rqgzb29y1)).
  - **Saneamento de Extratos Bancários Pendentes e Riscos de Fraude**: Kaique Alves detalhou que as pendências mais críticas de auditoria envolvem extratos bancários dos bancos Fitbank, Santander e Bradesco, vinculados aos fundos Tempos 2 e Tempos 3. Alessandra e Fabio Margulies estipularam o prazo até a data da reunião para coletar os lastros com a auditoria, prevendo uma negociação de escopo caso nem todos sejam localizados ([00:29:25](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.pr8rqgzb29y1)) ([00:36:48](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.qorddymu0wzg)). Maíra Pincerato atualizou o status das negociações com as instituições financeiras: o Santander solicitou uma carta formal assinada, que já foi enviada, restando aguardar o retorno do banco. No Bradesco, o contato com Ricardo permitiu acionar instâncias superiores para acelerar a emissão dos documentos, cuja cobrança por telefone foi mantida ativa devido à morosidade do banco. Quanto ao Fitbank, Maíra Pincerato explicou que as contas do Tempos 2 e Consignado deveriam ter sido zeradas e encerradas pela Banvox após a transferência dos recursos para o Itaú, comando solicitado por Marcos à época. Como a confirmação do encerramento não foi recebida, Thiago Caetano enviou um e-mail formal notificando o Fitbank e incluindo Fabio Margulies para auxiliar na cobrança jurídica ([00:30:37](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.8clynkpzyheb)). Karina Oliveira alertou de forma enfática que divergências em saldos bancários disponíveis em caixa (mesmo valores residuais de R$ 12,00) não possuem margem de negociação ou limite de materialidade com a auditoria, sendo tratados rigidamente sob a matriz de risco de fraude, o que exige a comprovação documental irrefutável do encerramento da conta na data correta para evitar a escalada do apontamento ([00:31:39](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.nz67s5pwnp80)).
  - **Aprimoramento do Checklist de Transferência de Administração**: Diante do atraso de oito meses na oficialização do encerramento das contas junto aos bancos na transferência de administração passada, Karina Oliveira (que assumirá a posição de Kaique Alves durante suas férias) questionou quais procedimentos preventivos estavam sendo adotados na reestruturação ([00:33:20](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.5z436uf7bgj8)). Maíra Pincerato e Netto informaram que o checklist de transferência foi revisado e aprimorado. O modelo anterior focava exclusivamente na obtenção de acessos técnicos e na transferência física do saldo financeiro, falhando em exigir a comprovação legal do encerramento das contas de origem. O novo protocolo exige a inserção em ata e o acompanhamento sistemático até a baixa cartorária e bancária definitiva, sendo o processo do Auto 8 o primeiro caso a rodar sob o novo padrão ([00:34:20](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.284fpz6jw1d)). Thiago Caetano disponibilizou a listagem atualizada no canal de comunicação do grupo, e Karina Oliveira comprometeu-se a validar os critérios na reunião de quarta-feira para assegurar a cobertura total de riscos operacionais ([00:35:32](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.6xbz20kt25f3)). Jonathas adicionou que, para o fundo Angá Consignado, os ajustes das Demonstrações Financeiras (DF) seriam enviados para a auditoria da PWC na mesma data ([00:36:48](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.qorddymu0wzg)).
  - **Qualidade do Fechamento Contábil e Classificação de Despesas**: Kaique Alves contestou o status de "concluído" atribuído aos módulos de despesas, \*servicing\* e contingências no Notion, apontando que a persistência de erros de reclassificação contábil impede que os balancetes enviados no terceiro dia útil reflitam a versão final ([00:36:48](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.qorddymu0wzg)). Karina Oliveira endossou a crítica, argumentando que se os e-mails com apontamentos de erros repetem o mesmo padrão histórico (falhas de provisionamento e classificação), o processo deve retornar para a fase de testes e ter sua causa raiz investigada, recusando-se a chancelar a entrega como concluída com qualidade ([00:39:30](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.ooxike985oth)). Jonathas defendeu que houve evolução quantitativa substancial desde dezembro: o módulo de contingências passou a ser integralmente provisionado nas contas corretas nos últimos cinco meses ([00:41:38](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.4d3skxjc53l5)). Adicionalmente, o volume de despesas a reclassificar caiu de 30 para uma média de seis a sete despesas nos fundos Tempos 2 e Tempos 4. Jonathas explicou que o erro decorre de divergências na informação raiz lançada no Tech Hub (ex.: despesas da Serasa classificadas originalmente como consultoria). Como ação de mitigação, Jonathas propôs que a contabilidade realize um pente fino analítico nas notas fiscais do Tech Hub antes do fechamento oficial para garantir o envio da versão final sem incorreções ([00:42:35](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.yhg7nfqp65cg)). Netto pontuou que o rol de despesas da Creditas é recorrente e cobrou maior senso crítico e rigor analítico dos analistas de processamento na conferência das notas ([00:43:49](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.d94xj1fywtcn)).
  - **Propostas de Melhoria Sistêmica no Módulo de Despesas**: Thiago Caetano relembrou que há cerca de três meses foi confeccionada e distribuída uma matriz de depara correlacionando os tipos de despesas às suas respectivas classificações contábeis para uso diário do time de processamento. Diante da persistência de falhas, Thiago Caetano sugeriu uma alteração estrutural na plataforma interna de despesas: a criação de uma aba de lançamento contábil atrelada ao \*input\* original da despesa ([00:45:10](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.6dq7w86xugnk)). O sistema passaria a carregar o histórico de lançamentos para despesas idênticas de forma automatizada, eliminando a digitação manual e a divergência mensal de critérios. Netto avaliou a proposta como válida devido à experiência prévia de Thiago Caetano na área de processamento, mas ponderou que a responsabilidade estatutária da classificação final deve permanecer com o time de contabilidade da Canastra. Netto solicitou que Thiago Caetano elabore um modelo detalhado da automação para discussão posterior ([00:46:18](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.u2e9fjhuc2pv)). Karina Oliveira sugeriu que, a curto prazo, para o fechamento do mês de julho, seja consolidada uma lista negra dos erros recorrentes identificados para atuação cirúrgica das equipes antes da implementação da solução sistêmica definitiva na raiz ([00:47:46](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.js41tw5iuiwd)).
  - **Rastreabilidade e Tracking dos Custos de Retomada de Veículos (W)**: Elisa Basbaum De Souza Vieira e Kaique Alves trouxeram um problema referente às baixas de contratos classificados em \*Write-Off\* (W), onde os custos associados à retomada de veículos são validados internamente, mas perdem a rastreabilidade ao serem enviados para os fundos. O tracking final desses custos até a escrituração contábil é complexo devido à falta de visibilidade, uma vez que a contabilidade recebe os dados consolidados por Relatório de Transferência (RT) e não de forma analítica ([00:48:41](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.xbbrkkuktray)). Karina Oliveira e Kaique Alves concordaram sobre a necessidade de reformular a fonte da informação para unificar o padrão de dados entre as empresas. Ana Lucia (responsável por ProdTech Collections) informou que a frente de \*repossession\* dentro de Collections está sob sua gestão, mas indicou a necessidade de envolver a equipe operacional de Renata (coordenada por Fabio Margulies) e o time do sistema Flash comandado por Gian e Rafa ([00:49:58](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.epnvmsomtnxz)). Elisa Basbaum De Souza Vieira pontuou que seu time está desenvolvendo a interface de comunicação de provisões e baixas de vendas para a equipe de Renata, sendo imperativo integrar os custos de retomada nesse mesmo escopo para envio unificado à Canastra ([00:50:56](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.lp07v5o0c8yd)). Karina Oliveira, Ana Lucia e Fabio Margulies deliberaram por criar um grupo de trabalho focado em desenhar o fluxo de dados para formalizar os registros contábeis das despesas de retomada. Ao encerramento, Netto agendou uma reunião de desdobramento com Gon e Jonathas para a segunda-feira seguinte, entre 19h00 e 19h30 ([00:51:42](https://docs.google.com/document/d/1S20AJ5pIychgmSTAo9EFpD0vg_eAd7bnbVwRF10RC6U/edit?ouid=108913238464406425154#heading=h.groiykkac5mj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Nafzc8F8T-RIxH0Ex85UDxIWOBABMgUIigIgABgFCA&detailLevel=longer&hasImages=True&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 14, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:00**

  

**Fabio Margulies:** tema de ressuturação de banguela, seria com

**Elisa Basbaum De Souza Vieira:** Hum,

**Fabio Margulies:** você?

**Elisa Basbaum De Souza Vieira:** depende, mas possivelmente sim.

**Fabio Margulies:** Eu eu eu não sei, mas é um novo fluxo diferente aí.

**Elisa Basbaum De Souza Vieira:** Ah, é, não é que meu time que vai fazer,

**Fabio Margulies:** Eu ainda não vi.

**Elisa Basbaum De Souza Vieira:** mas eu tô por dentro sim.

**Fabio Margulies:** Será que eu eu envolvo o Igor, então?

**Elisa Basbaum De Souza Vieira:** É porque a gente tá auxiliando, mas quem vai desenvolver é o time de benefício.

**Fabio Margulies:** Então seria com a

**Elisa Basbaum De Souza Vieira:** É,

**Fabio Margulies:** Carol.

**Rodrigo Silva De Carvalho:** Что?

**Elisa Basbaum De Souza Vieira:** mas é que a gente tá ajudando. Eh,

**Marcos Masuchi:** Tarde.

**Elisa Basbaum De Souza Vieira:** eu e o Igor estamos ajudando ali, tarde,

**Fabio Margulies:** Boa tarde. Tá beleza.

**Elisa Basbaum De Souza Vieira:** porque vai mexer aqui.

**Fabio Margulies:** Depois eu vejo,

**Elisa Basbaum De Souza Vieira:** É porque mexeria em L. Então, a gente tá

  
  

### **00:00:44**

  

**Fabio Margulies:** tá? Porque Éca fez um grupo com o pessoal do Bank também,

**Elisa Basbaum De Souza Vieira:** auxiliando.

**Fabio Margulies:** mas aí confesso que a tô meio perdido nesse tema.

**Elisa Basbaum De Souza Vieira:** Não, eu posso, eu te dou, eu consigo te dar o contexto do que que, qual que é a ideia,

**Kaique Alves:** Yeah.

**Rodrigo Silva De Carvalho:** Yeah.

**Elisa Basbaum De Souza Vieira:** o que que querem fazer,

**Fabio Margulies:** Ah, Erica marcou um papo comigo hoje à tarde. Vai, vai rolar, ela vai me passar tudo.

**Elisa Basbaum De Souza Vieira:** tá? Tá bom. Beleza.

**Fabio Margulies:** Aí depois eu vejo que eu coloco

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Fabio Margulies:** lá.

**Kaique Alves:** Boa tarde, He.

**Fabio Margulies:** Boa tarde,

**Thiago Caetano:** Boa tarde,

**Fabio Margulies:** pessoal.

**Thiago Caetano:** turma. Tudo bem?

**Fabio Margulies:** Pessoal, eu vou ficar um pouco aqui que na verdade eu também tenho que estar numa outra reunião em

**Thiago Caetano:** B

**Fabio Margulies:** paralelo, tá?

**Elisa Basbaum De Souza Vieira:** dividir em dois aí, multiplicar por dois, na verdade.

**Fabio Margulies:** É com a SUAP.

  
  

### **00:01:43**

  

**Maíra Pincerato:** Oi pessoal, tudo bem?

**Fabio Margulies:** Beleza. Negócio nada a ver de cartão de benefícios, nada a ver com o tema. Aqui querem começar. Érica não vai participar.

**netto:** Så

**Thiago Caetano:** Podemos, podemos sim.

**Fabio Margulies:** Ah.

**Thiago Caetano:** Yeah. Tá. Net

**Fabio Margulies:** Aí tá aí eu não sei se vocês querem come puxar algum assunto ou Elisa, não sei se vale a pena mostrar um pouquinho do que a gente tá planejando. Você tava mandando no slack

**Elisa Basbaum De Souza Vieira:** Posso mostrar o map aqui que eu montei? Pera aí, te mandei, mas aí eu perdi a aba dele.

**Fabio Margulies:** e aí eu acho que a gente tá e aí a gente de repente pode até

**Elisa Basbaum De Souza Vieira:** Pera aí.

**Fabio Margulies:** bater a ideia lá da ordem dos fundos quando a gente for ficando pronto para ir tombando. Mas eu imagino que é aquilo que a gente conversou,

**Elisa Basbaum De Souza Vieira:** Beleza, beleza.

**Fabio Margulies:** Elisa.

**Elisa Basbaum De Souza Vieira:** Eh, aqui eu montei o roadmap do nosso lado nas divisões que a gente fez de de épicos dos temas.

  
  

### **00:02:47**

  

**Elisa Basbaum De Souza Vieira:** A gente começou essa semana já o desenvolvimento da parte de fundação para começar ali a primeira sessão. Primeira sessão eu digo que é da SCD. pro primeiro fundo, qual que sair ali a primeira sessão. Eh, a gente tem separou em semanas com a previsão pra gente finalizar o primeiro fundo podendo fazer a migração dele inteiro aqui no dia 9/10. E aí a gente tava conversando sobre qual fundo começar. Eu acho que seria o auto 10, né, Fábio?

**Fabio Margulies:** É, aí Gon, o que eu sugeria é pra gente começar naqueles fundos que tem uma movimentação menor, então poderia ser auto 10 ou 11, sempre deixando tempos dois e quatro por último,

**Thiago Caetano:** Eu sugiro auto 11 para não ter que envolver angar aqui, tá?

**Fabio Margulies:** tá?

**Thiago Caetano:** Não sei se já quer envolver eles

**Fabio Margulies:** Não,

**Thiago Caetano:** processo.

**Fabio Margulies:** mas é que é que Angá no processo acho que só tem questão de assinatura, né?

**Thiago Caetano:** Não, eles fazem validação dos critérios do lado deles também.

**Maíra Pincerato:** É,

**Fabio Margulies:** Ah, tá bom. Então, então 11, Lisa, eh,

  
  

### **00:03:50**

  

**Maíra Pincerato:** exatamente.

**Thiago Caetano:** de acordo.

**Fabio Margulies:** porque aqui estria 100% com pessoal aqui.

**Elisa Basbaum De Souza Vieira:** Tá.

**Fabio Margulies:** Aí depois a gente faz com auto 10.

**Thiago Caetano:** Beleza.

**Fabio Margulies:** Aí a gente vai ter que puxar, tá bom?

**Maíra Pincerato:** Até,

**Fabio Margulies:** A gente puxa o pessoal da canasta para validar.

**Thiago Caetano:** สา

**Maíra Pincerato:** até porque o 10 Margulies, eh, a, a Angar, ela se conecta com a gente já via API. O que acontece é que no AO 10 vocês mandam informação para Angar, angar roda primeiro as validações de sessão como gestor e aí eles passam para nós. Então, aponta pra gente, acaba chegando via PI já no 10. a gente vai ter que envolver eles para fazer a adaptação dessa rota pro novo sistema, mas eu acho que é mais a comunicação de vocês para eles.

**Elisa Basbaum De Souza Vieira:** Então, 11, 10.

**Fabio Margulies:** No.

**Elisa Basbaum De Souza Vieira:** Tem pros quatro, tem pros

**Fabio Margulies:** É, eu tô tô tô começando a achar que vai ser talvez 11,

**Maíra Pincerato:** nessa

  
  

### **00:04:35**

  

**Elisa Basbaum De Souza Vieira:** dois.

**Fabio Margulies:** tempos 4,

**Maíra Pincerato:** ordem.

**Fabio Margulies:** tempos dois e tempos 4, porque o 10 seria integração com angá,

**Maíra Pincerato:** É porque eu acho que o que a gente vai ter que fazer aqui eh a ponta de vocês para com Angar

**Fabio Margulies:** né?

**Maíra Pincerato:** na parte da sessão, eh, vai ter que ter eles no meio do fluxo. Eu acho que a gente já deveria envolvê-los e talvez seja mais simples, porque do nosso lado,

**netto:** Оa.

**Maíra Pincerato:** eh, a Ang só vai ter que ir a a fazer algumas mudanças pequenas de rota. para plugar mesmo fluxo, porque eles já são integrados via PI com a gente para mandar. Não sei como que vai ser o fluxo de vocês para com eles, mas acho que a gente já poderia ver. Mas para mim a ordem lógica do negócio é auto 11, 10, tempos 4, tempos

**Fabio Margulies:** Tá, porque se a gente No, se a gente faz pro 10, tem que mover a angar. Aí eles de repente a gente já faz auto 12 depois também porque 12 faz com eles, tá? Eu de qualquer forma, de qualquer forma assim,

  
  

### **00:05:34**

  

**Elisa Basbaum De Souza Vieira:** P

**Fabio Margulies:** vamos colocar no auto 11. Acho que não muda o cronograma que tá sendo feito aqui. E aí eu puxo com o pessoal lá dangá. Eu acho que tem, eu vou chamar o Miguel, deve ser o Miguel e tento combinar com ele. E aí a gente conversa. Eu puxo um papo, Al, aí você eu chamo você também.

**Maíra Pincerato:** Boa. Ô Ti, tem alguma outra opinião forte?

**Thiago Caetano:** Não, eu só ia acrescentar eh eu acho que vale também nessa conversa com Angar, já adiantando aqui, ver qual a necessidade de ter que passar pelo sistema deles, porque os critérios de eligibilidade a gente consegue montar e validar daqui também. às vezes poderia pular essa etapa de vocês ter que enviar para eles, validar e eles enviam pra gente, sabe? Mas vocês enviar de alto 10 direto pra gente. Pode ser uma descrição que a gente pode levar.

**Fabio Margulies:** Tá, vou vou puxar vou puxar um papo então. Tá, é que aí talvez a gente tem que colocar o out também na conversa, né?

**netto:** Quem? Quem que out.

**Thiago Caetano:** Felipe.

**Fabio Margulies:** Ó, o Felipe Aurelio não conhece lá

  
  

### **00:06:37**

  

**netto:** Ah, tá,

**Fabio Margulies:** Dangá.

**Maíra Pincerato:** Дага.

**netto:** cara. Eh, não, só para você pensar, Gon, porque eles são responsáveis, né, cara, enquanto gestor, pelos critérios. Eh, talvez eles vão querer fazer newway, tá?

**Fabio Margulies:** Mas a gente conversa de de qualquer forma assim, eu acho que se a gente já vai fazer toda a integração para fazer auto 11, tempos dois e 4 para que seja tudo por API, eh a ideia do que o pessoal tá construindo aqui, aí vocês me corrigem, é que seja alguma coisa que a gente possa utilizar para fazer com qualquer administrador. gestor, certo?

**netto:** Sim. Então, porque o fluxo, ô, ô, Margulies, ele ele funciona de dois ele funciona de dois jeitos.

**Fabio Margulies:** Então,

**netto:** Eh, ou você como originador manda e o sistema processa e e a gente coloca ali os validadores, né, de de critério, eh, ou o sistema para na etapa de de aprovação do gestor, aí ele consome as informações, eh,

**Fabio Margulies:** M.

**netto:** e devolve um web hook falando que ele aprova ou não aprova, tá? Eh, independente dele, do fato de ele rodar ou não, essa esteira vai existir, tá? Acho que o que vai mudar é se na etapa de validação do aprovação do gestor, ele quer só ver na tela que os critérios foram com analisados e aprovados ou se ele quer consumir os dados, rodar de lá também e aprovar.

  
  

### **00:08:14**

  

**netto:** Tá aí eu só esperar eh vamos combinar muito bem como levar a a mensagem para eles,

**Fabio Margulies:** Ah.

**netto:** porque o que que eu quero muito, tá? Que Creditas tenham um fluxo padrão aqui, tá? Então, eh, e, e, e aí tem que pensar, ô Gão, que é Creditas manda para todos os fundos e aí a Angar vai ter que se, cara, Angá vai ter que se plugar com a gente se eles quiserem, tá? Eu, eu não faria uma gambiarra de tipo Creditas manda pra gente, manda para eles, aí depois volta pro Creditas, Creditas manda de volta pra gente. Eu seguiria o fluxo padrão do Tub, tá? eh, e plugaria angá lá na etapa de aprovação do gestor, tá?

**Thiago Caetano:** Perfeito.

**netto:** Tá beleza? E aí tem que ser duro com eles, que às vezes eles não vão querer mudar e tal.

**Fabio Margulies:** Tá.

**netto:** Então, por isso que a gente tem que combinar o discurso bem direitinho para já ir pronto,

**Fabio Margulies:** Tá.

**netto:** tá?

**Fabio Margulies:** Se se por caso a gente pode falar talvez na quarta-feira que a gente tem aquela semanal e aí a gente fala não especificamente desse ponto e aí a gente entende certinho como deveria funcionar e e aí a gente puxa para conversar,

**Thiago Caetano:** Então,

  
  

### **00:09:32**

  

**Fabio Margulies:** tá?

**Thiago Caetano:** beleza. Eu acho que seria passar aqui algumação no semana

**Elisa Basbaum De Souza Vieira:** Eu não sei se precisa passar por todas as etapas.

**netto:** Hoje

**Thiago Caetano:** É

**Elisa Basbaum De Souza Vieira:** Acho que a gente pode ir passando toda semana a evolução e a gente vai entrando nos pontos.

**netto:** Ô, só vai não, não tô. Fala aí, fala aí. E só, só para fechar o top, de hangar aqui hoje. Como que é o fluxo? Creditas, manda para eles em que formato e o que que acontece depois?

**Fabio Margulies:** por arquivo também. Eh, fun será mais ou menos como a gente faz com vocês.

**netto:** Tá,

**Thiago Caetano:** Eles

**netto:** você manda para ele aí,

**Fabio Margulies:** Угу.

**Maíra Pincerato:** Aí ele valida e ele manda para cá via PI.

**Thiago Caetano:** validam

**netto:** ele valida.

**Maíra Pincerato:** Ele transforma isso num comando que chega para cá por API,

**Thiago Caetano:** a gente conseguear isso. Yeah.

**Maíra Pincerato:** entendeu?

**netto:** Ah, ele e aí eleama nossa,

**Maíra Pincerato:** Já tem essa ponta já.

**netto:** ele já tem a Bí com a

**Maíra Pincerato:** Ele já integra com a com API. O envio quando é auto 10 já chega pro API.

  
  

### **00:10:29**

  

**netto:** gente.

**Maíra Pincerato:** Então, a ponta da Acreditas é igual da que a gente recebe hoje, só que para nangar. E da ngá para cá já é integrado via PI. Ele valida e fecha o bloquinho da sessão e chama via

**netto:** Entendi, entendi.

**Maíra Pincerato:** API.

**netto:** E o que que ele consome de tech hubaira

**Maíra Pincerato:** Eu acho que eles consomem só relatórios.

**netto:** angar?

**Maíra Pincerato:** Eu vou eu vou checar, não tenho certeza, mas eles consomem só relatórios assim de liquidação, essas coisas, enfim. Mas vou morrer de certeza.

**netto:** Tá bom, tá bom. Eles estão na V3. Já tá bom.

**Maíra Pincerato:** Todo mundo na V3.

**netto:** Beleza. Eh, tá aí. Só do cara que eu queria ver dos status, tá? Elisa, você tava na tela e a gente acabou conversando aqui. Você importaria de colocar de novo aí, só para eu

**Elisa Basbaum De Souza Vieira:** Tá

**netto:** fundação, saída preparação,

**Elisa Basbaum De Souza Vieira:** vendo?

**netto:** integração, liquidação, reneg, revertância.

**Elisa Basbaum De Souza Vieira:** É, tá aí a gente separou pelas nossas coisas que a gente tem aqui, né?

  
  

### **00:11:53**

  

**Elisa Basbaum De Souza Vieira:** Então, pelos processos que a gente tem,

**netto:** Uhum.

**Elisa Basbaum De Souza Vieira:** as cada entrega de cada

**netto:** Entendi.

**Elisa Basbaum De Souza Vieira:** processo.

**netto:** E e isso aqui é para isso aqui é integração estrutural, né? Aí para homologar cada fundo, depois é só ir homologando um por um, né?

**Elisa Basbaum De Souza Vieira:** Isso aqui é a fundação nossa pra gente tá preparado internamente para fazer essa coordenação das comunicações com

**netto:** Tá bom,

**Elisa Basbaum De Souza Vieira:** vocês.

**netto:** cara. Beleza? Então, o primeiro fundo seria 10/10,

**Elisa Basbaum De Souza Vieira:** Isso é 10 é sábado, né? A gente começaria na na segunda-feira. Sábado. É 910 como a sexta.

**netto:** tá?

**Elisa Basbaum De Souza Vieira:** Aí a gente fica pronto para botar na segunda-feira.

**Maíra Pincerato:** terça. Aqui,

**netto:** Tá.

**Maíra Pincerato:** dia 12 é feriada 10,

**Elisa Basbaum De Souza Vieira:** Ai,

**netto:** 13 do 13/10 daqui 2 meses,

**Elisa Basbaum De Souza Vieira:** já 13.

**Maíra Pincerato:** terça-feira.

**Elisa Basbaum De Souza Vieira:** Eh,

  
  

### **00:12:43**

  

**Maíra Pincerato:** Isso.

**netto:** tá?

**Maíra Pincerato:** Exatamente.

**netto:** Ô, ô, ô, Gainon, o que que isso tem de impacto paraa entrega da reestruturação toda de de creditas? O o o que que Vamos lá,

**Thiago Caetano:** Que

**netto:** agora voltando lá pro notion, tá beleza? Se você quiser tirar aí, tá tá claro, tá? Obrigado. Eh, agora voltando lá pro Notion, você tem acesso Elisa aí?

**Thiago Caetano:** abre o todinho aqui

**netto:** Ton

**Thiago Caetano:** que foi parado a mão dele. Data deção secret pagando sessão 75

**netto:** isso? Ô, Gainon, fala pra Dani falar um pouquinho mais baixo aí que eu tô ouvindo mais ela que

**Thiago Caetano:** data feliz.

**netto:** você.

**Thiago Caetano:** Tá. Boa, boa. Você quer passar ponto a ponto aqui ou ou não? data de pagamento.

**netto:** eh, dos que estão em andamento,

**Thiago Caetano:** Certo?

**netto:** eh, É a PI, beleza? Migração do fluxo de controle de CDB.

**Thiago Caetano:** Você vai colocar

**netto:** Então, primeira coisa disso daqui, o que que fica travado?

**Thiago Caetano:** Pronto,

**netto:** até acreditas concluir a integração.

**Thiago Caetano:** no intermédio.

  
  

### **00:14:12**

  

**netto:** Qual que é a interdependência?

**Thiago Caetano:** Boa. É, eu vou passando ponto a ponto aqui, então. Mas todos que estão tec aqui, provavelmente tem alguma interdependência se não for certificadora, tá? Então, desenvolvimento rotas via PI. Acho que aqui então eu já posso colocar 9 de outubro, você falou, né?

**Elisa Basbaum De Souza Vieira:** Isso é de que a gente pode trabalhar com ali a semana do dia 13, já que dia 12 é feriado, eh, 13/10.

**Thiago Caetano:** Eh, isso não trava, isso é 100% nosso aqui, né? De retorno na tela da CERC, tá? Isso aqui tá procuro. Eh,

**netto:** Tá.

**Maíra Pincerato:** De baixo também não trava.

**Thiago Caetano:** baixo não trava a mesmação, cara.

**Maíra Pincerato:** O de baixo também não trava não,

**Thiago Caetano:** Isso aqui não

**netto:** Fluxo de controle. Você receberam

**Maíra Pincerato:** porque assim,

**netto:** trava?

**Thiago Caetano:** trava.

**Maíra Pincerato:** eh, do nosso lado é a gente cuidando. O que vai travar é que em algum,

**Thiago Caetano:** É.

**Maíra Pincerato:** não é travar, mas em algum momento eh algum retorno vai acontecer via PI desse negócio, mas vai fazer parte do desenvolvimento do fluxo, não trava nada do nosso lado, tá?

  
  

### **00:15:28**

  

**Thiago Caetano:** É, pelo menos de termo aqui a gente já tá integrado com eles.

**netto:** Ah.

**Thiago Caetano:** De eles têm lá a plataforma bem parecida com curtos que eles fazem a guarda

**Maíra Pincerato:** Isso.

**Thiago Caetano:** dos laços lá. Mas eu acho que a ideia desse ti aqui seria ter a guarda aqui internamente, mesmo que tenha lá disponível ter aqui também.

**Maíra Pincerato:** Isso.

**Thiago Caetano:** Eh,

**Maíra Pincerato:** Esse também não trava. Isso sempre do nosso lado.

**Thiago Caetano:** esse aqui eu, esse, se eu não me engano tá pronto, tá?

**netto:** Uhum.

**Thiago Caetano:** Falei que o Didico hoje, eu vou ver com ele para poder colocar concluído aqui, mas se eu não me engano tá pronto.

**netto:** Tá bom.

**Thiago Caetano:** Eh, que é conciliação de TED, né? Hoje a gente faz manual e seria automática. Eh, aqui acreditos, acreditos, creditas. venda de ativo. Ô, ô, Marguro, acho que tem tempo que a gente não toca nesse ponto aqui, que é a questão do timing, do envio dessas negociações, né, pra gente vocês iam fazer um controle do lado de vocês para não enviar uma renegociação ou uma baixa de um título que tá sendo cedido no mesmo dia da

  
  

### **00:16:37**

  

**netto:** Угуm.

**Thiago Caetano:** já está lançado.

**Fabio Margulies:** Isso, isso. Ah, isso vai tá contemplado no projeto todo aqui da integração, tá? O que a gente tá tentando é fazer na mão para evitar que isso aconteça, tá? no momento.

**netto:** M.

**Thiago Caetano:** Entendi. Nem precisa boa.

**Fabio Margulies:** Então a gente a gente a gente confere antes de mandar, a gente a gente tem que tá começando a conferir mesmo para ver se se tá envolvido numa sessão, numa baixa antes de de mandar a Reneg, tá? O stock tá certinho. Se não tiver certinho aí não manda, tá? Eu posso se ainda tiver acontecendo casos, eu eu vejo lá com o pessoal,

**netto:** Ô, ô, Margules,

**Fabio Margulies:** tá?

**netto:** vocês vão consultar também o estoque do fundo antes de mandar uma, assim, teoricamente ele vai tá certo porque a gente vai tá acompanhando com mais alta frequência, mas vocês contemplaram aí Porque a gente falou, né, de ser a gente saber se tá certo na CERC e a CERC tem que bater com estoque do fundo e com estoque de vocês,

**Fabio Margulies:** E a ideia é essa aí. Elisa, Elisa, tá,

  
  

### **00:17:43**

  

**netto:** tá?

**Fabio Margulies:** tá contemplado a gente consumi estoque do fundo.

**Elisa Basbaum De Souza Vieira:** É, não,

**Fabio Margulies:** Aí eu não lembro.

**Elisa Basbaum De Souza Vieira:** o que a gente combinou ali com o time até de tecnologia da canastro é que todo OK que viesse de vocês validaria que na CERC também foi OK. Então, se a gente receber um OK de vocês ou um erro, né, o erro vai vir um erro da CERC,

**Fabio Margulies:** Ja.

**Elisa Basbaum De Souza Vieira:** o OK também vai ser da CERC e aí a gente começa a garantir que o fluxo vai funcionar redondo, até porque a gente só vai mandar um novo aviso de comunicação se o anterior tiver sido recebido um OK. Então a gente garante que tudo que acontecer na Creditas vai acontecer exatamente na mesma ordem, na Canastro e na C.

**netto:** Boa. Não,

**Thiago Caetano:** Vai,

**netto:** o que eu tô pensando é assim,

**Thiago Caetano:** vai.

**netto:** se tem um um contrato no estoque da canastra que tá aberto, que tá desconciliado, cara, ao invés da gente mandar esse título para para outro

**Thiago Caetano:** Beleza.

**netto:** fundo, eh, eu retenho ele no fundo que ele tá até corrigir o problema. Faz sentido, Gon, que eu tô falando? Tô falando m\*\*\*\*.

  
  

### **00:18:43**

  

**Thiago Caetano:** Tá certo, mas isso vai tá muitoelado com cockpita, né? trabalho, tipo a pré-seleção dos contratos já elegíveis e conciliados para vocês

**netto:** Tá,

**Thiago Caetano:** são

**netto:** mas conciliados com a CERC e eu e baixa por por pagamento, por liquidação.

**Thiago Caetano:** não conciliado entre credit canast é

**netto:** Ah, boa, garoto. Tá bom, beleza.

**Thiago Caetano:** tudo é tudo

**netto:** Tá bom. By the way, deu certo de subir aqui e liberar para eles ou

**Thiago Caetano:** não,

**netto:** não?

**Thiago Caetano:** eu mandei pro Rafa mais cedo que que acontece tem que passar em vários pré-requisitos tanto de cyber sec quanto de time de dados ali de consumo de dados, tava consumindo quase 50 GB por requisição nossa aqui, né? Tá ficando muito caro. E aí,

**netto:** Entendi.

**Thiago Caetano:** que que o pessoal já fez? Eh, eles criaram os estoques da CERC no banco de dados, no BQ, então a gente não precisa mais mexer com arquivo aqui. E aí a gente vai fazer a conciliação toda via BQ e no cockpit vai ter só os exports dessa conciliação. Antes a gente tava fazendo a conciliação dentro do cockpit, no backpit ali, vamos dizer.

  
  

### **00:19:49**

  

**netto:** Hum. Perfeito.

**Thiago Caetano:** Tá, então diferente,

**netto:** Aham.

**Thiago Caetano:** tá bom? Aí, pós isso, o Rafa, ele me mandou ontem aqui pra gente conseguir liberar para eles. Tem a questão de cyberseg, que é o o IP lá, acreditas, mas o Rafa conseguiu enviar pra gente. Eh, então assim, tá bem encaminhado agora, tá? Yeah. não passa de semana que vem.

**netto:** Tá bom,

**Thiago Caetano:** Eh, é isso, tá? Por isso que a gente não conseguiu liberar essa semana.

**netto:** boa.

**Thiago Caetano:** Não passou os

**netto:** Tá bom.

**Thiago Caetano:** requisitos.

**netto:** Eh, faz sentido. Beleza. Segue aí.

**Thiago Caetano:** Boas são vários. Ô, Margulies, acho que esse ponto aqui também é mais com você. Eh, acho que não só combank aqui para alinhar sobre a questão de cancelamento dos contratos, quando a gente faz uma sessão fora da SEC. Mas independente do cedente aqui, né? Igual a gente tá tendo aquele caso do auto oito que a gente não tá conseguindo

**Fabio Margulies:** Isso. Acho que tem o alinhamento de é que a gente tá tá com dois alinhamentos.

  
  

### **00:20:45**

  

**Thiago Caetano:** registrar.

**Fabio Margulies:** Um é obrigar que todo mundo mantenha o estoque sempre atualizado, porque a qualquer momento a gente pode fazer uma sessão, tá? Então ali com a bank, tudo que a gente faz de sessão, eles ele eles atualizam na CERC, tá? Sempre atualizado. A questão é quando faz uma renegociação que a gente tem tido problema, tá? Então esse é um ponto que eles vão endereçar. Eh, e aí depois é, put, se por algum motivo não tava considerado ter que fazer a movimentação, a gente quer que seja só exceção isso que o processo a gente já passou isso e tá batendo bastante, é por cancelamento e não por pela maldita liquidação, tá? Para não dar essa de cabeça

**Thiago Caetano:** E mas mas só reforçando,

**Fabio Margulies:** toda.

**Thiago Caetano:** essa conversa não foi só com o bbank, foi

**Fabio Margulies:** Não, com também. Com também.

**Thiago Caetano:** causa

**Fabio Margulies:** Tanto que tem agora a gente vai matar lá o auto é angar. Então o Rafa já falou com o pessoal lá da Angar justamente sobre esse ponto, tá?

**Thiago Caetano:** beleza.

**Fabio Margulies:** A a gente tem sido a gente tem sido bastante duro nesse n eh nessa

  
  

### **00:21:51**

  

**Thiago Caetano:** É o

**Fabio Margulies:** questão.

**Thiago Caetano:** André da Angar que atende a gente aqui 10. É, é ele que atende 898.

**Fabio Margulies:** Ele é o nosso contato ali do dia a dia. Sim.

**Thiago Caetano:** Vou trocar

**Fabio Margulies:** Mas, mas tem que garantir porque quando a gente fez aquela faz aquelas sessões lá para pro 12 e a gente

**netto:** Ja.

**Thiago Caetano:** uma

**Fabio Margulies:** pede 100 cerc, a gente leva porrada, né? Então assim, você tem que me garantir que tá tudo certo do seu lado também, então, né? Então a gente a gente cobrou eles, tá?

**Thiago Caetano:** vez. Deixa eu ver aqui

**Kaique Alves:** Posso passar, posso passar aqui por por,

**Thiago Caetano:** técnic.

**Kaique Alves:** por por alguns meus, por favor?

**Thiago Caetano:** Eu acho que só só para terminar de passar que você precisa sair.

**Kaique Alves:** Não, não. Pode, pode terminar então.

**Thiago Caetano:** Acho que tem só mais dois pontos de tec aqui.

**netto:** Só ansioso mesmo.

**Kaique Alves:** Угу.

**Thiago Caetano:** Só tem mais dois pontos aqui. Tombamento por stator aqui, né?

  
  

### **00:23:00**

  

**Thiago Caetano:** Até ponta final. Então, vou jogar lá na no dia dois também. dealizado fluxo automatizado e assinatória de CCI para servir vou adicionar. A gente não conversou desse ponto com a idt ainda.

**netto:** O G tem que pôr para falar você Margulhos.

**Thiago Caetano:** Margulies

**netto:** E é a terceira reunião que a gente passa e fala disso.

**Thiago Caetano:** Sim, eu ia até perguntar pro Margulies se você chegou a tocar nesse ponto com eles algum das reuniões que a gente teve, porque até então eu entendo que a plataforma comporta só CCB, né? Porque ela chama ICCB, inclusive.

**Fabio Margulies:** Não, não, mas assim, idto, idt é só para fluxo de alto e de alto e consignado, pessoal. Tudo que a gente tá fazendo de home continua igual. Se isso aqui acabei não puxando, tá? Então, eh, desenvolver qualquer tipo de assinatura paraas paraas operações de home, aí a gente tem que ver em paralelo, porque isso não mud não muda nada, tá? A operação de home mantém

**Thiago Caetano:** É,

**Fabio Margulies:** igual.

**Thiago Caetano:** mas eu acho que muda muito mais interno aqui Por isso, por isso que assim nem tá como acredit aqui o o Mas termo, a gente sobe manual, a gente recebe no e-mail,

  
  

### **00:24:33**

  

**Fabio Margulies:** Não,

**Thiago Caetano:** então é um processo doloroso pra gente aqui.

**Fabio Margulies:** beleza. Tá,

**Thiago Caetano:** Aí

**Fabio Margulies:** gente, vamos vamos rever esse processo. Isso aí acho que tá mais parado. De fato, não olhei para isso, mas eh o process, sei lá,

**Thiago Caetano:** Ja.

**Fabio Margulies:** a gente pode até migrar esse processo se a gente quiser para idt, se a gente consegue automatizar por lá assinatura eh lá com certificado A1, que vai ser automático também, se funcionar melhor, a gente pode migrar a assinatura dos termos para lá. Eh, mas eh a gente só tava migrando para idt aquilo que envolve endosso, né?

**Thiago Caetano:** Sim.

**Fabio Margulies:** Porque é o que a Clix continuou.

**Thiago Caetano:** É, é porque as assinaturas na certificadora líquido que saem mesmo fora se continua, né? Beleza. Último ponto aqui, então, eh, desenvolvimento de retorno VPIC ser sobre efetivação. Acho que eu entendi, né, Elisa, no último p que a gente teve ali com o Adriano, que isso aqui já tá em desenvolvimento do nosso lado e para sessão já existe, inclusive, né, esses retornos da certinho.

  
  

### **00:25:41**

  

**Thiago Caetano:** Não sei se você teve outro entendimento

**Elisa Basbaum De Souza Vieira:** Eh, eu entendi que hoje vocês já retornam erro quando a C que retorna erro.

**Thiago Caetano:** aqui.

**Elisa Basbaum De Souza Vieira:** O problema é que não tem quais são esses erros pra gente conseguir tratar, que aí era uma coisa que ficou pendente, porque aí a nossa ideia é a gente mostrar pra operação que que a S tá dizendo, porque vai ter que atuar, né? Só responder um erro não dá para resolver.

**Thiago Caetano:** da aprovação. pedindo para ele. Perfeito. Boa. Quer puxar aí agora? Ô C, tem mais algum comentário aqui que desculpa. Fabio, Elisa Neto,

**netto:** Gão, não tá tá claro do meu lado.

**Thiago Caetano:** Rodrigo.

**netto:** Acho que só esse ponto do Ah, tem o controle legado do estoque dos documentos da auditoria. Eh, a gente lembrando, né, a gente redesenhou os fluxos operacionais com time jurídico.

**Thiago Caetano:** Falou

**netto:** Eh, o time de contabilidade não ia entrar aqui, o Gon não ia entrar o Everton ou o Jonathan aqui.

**Thiago Caetano:** a gente vai sair.

**Jonathas:** Tô por aqui,

**netto:** Ah,

  
  

### **00:26:53**

  

**Thiago Caetano:** Tá aí.

**Jonathas:** Neto.

**netto:** ah, ah, e aí, boa. Eh, ô,

**Thiago Caetano:** Valeu,

**netto:** ô, Gon, a gente redesenhou aí, John, você pode me complementar, né? A gente, cara, garantiu que os fluxos de documentação e troca de informação com o jurídico tava eh refinado aqui dentro para que a gente não precisasse ficar pegando com acreditos os documentos e para que a gente garantisse que tava sendo tudo armazenado, né, eh eh e de forma organizada para as auditorias. Entretanto, ainda existiu um legado de documento dos fundos antigos que vieram, né, das incorporações nos últimos anos. Eh, lembro na última conversa que tinha, cara, de 40 documentos, a gente tinha 20, a gente tá vindo atrás dos demais. Primeira pergunta, teve evolução nesses 20, tá, dos 40? E segunda pergunta, além desses documentos que foram requeridos pela auditoria agora, tem outros documentos legados que a gente ainda precisa?

**Jonathas:** Boa, Neto. Acho que aqui de fato a lição de casa foi feita, tá? Então, hoje a gente tá com checklist de de auditoria, então a ideia é que pros próximos eventos aí a gente não tenha mais essa dor, tá? Entre entre eh aqui dentro de casa e Creditas também.

  
  

### **00:28:15**

  

**Jonathas:** Então isso já tá mais organizado, tá? Eh, em relação ao legado, que são os eventos aí de dezembro, principalmente, tanto creditas eh consignado, né, que a gente tá batendo um pouquinho lá na Banvox para pegar a demonstração financeira e tem alguns termos e lastros também que estão pendentes, eh, de fato, ainda continuam pendentes, tá? Eh, a gente direcionou acho que pro time do Caik, acho que a Larissa do nosso time aqui direcionou para vocês o que ainda está pendente de legado, que é da auditoria lá de dezembro, tá, do evento, mas isso já tá direcionado também, tá bom?

**Kaique Alves:** Isso que que o nosso amigo Margulhos vai ajudar a gente com esses 50 itens.

**netto:** São 50 itens.

**Thiago Caetano:** Agora,

**Fabio Margulies:** Так.

**Thiago Caetano:** ô netto,

**Kaique Alves:** É.

**Thiago Caetano:** sessões de 2023 é aquele ponto que eu toquei, sabe?

**Jonathas:** M. Yeah.

**Thiago Caetano:** Eles precisam de lastre. setembro a sessão de 2023 que pegou na amostra dele, sabe? Então, e aí o contexto que eu peguei com é que grande parte dessas sessões pode ter feito sistema, fora fora do sistema,

  
  

### **00:29:25**

  

**netto:** fora do sistema.

**Thiago Caetano:** perdão,

**netto:** Sim.

**Thiago Caetano:** por isso que a gente não encontra aqui, tá?

**netto:** Tá. É, cara, beleza. Aí, tirando esses documentos estão sendo requeridos pela auditoria agora, a gente a gente não vai atrás de outros documentos do legado, né, J? A gente vai olhando pra frente só no no fluxo,

**Jonathas:** É isso.

**netto:** né?

**Jonathas:** Tem tem alguns extratos só pendentes aí de alguns bancos, se eu não me engano, Banco Bradesco, eh CC Fitbank, ã, mas também que tá pendente, mas a gente também tá indo atrás, tá? Mas acho que tá eh esses são mais tranquilos, entre aspas. Acho que o principal aí são os lastros e os termos,

**Kaique Alves:** Tá, os lastros aqui,

**Jonathas:** tá?

**Kaique Alves:** a a Alessandra e o Fábio tão tão ajudando. Eh, ela tinha dado um prazo de consegui-los até hoje. A imagino que ela deva estar terminando. provavelmente ela também não encontre todos e aí a gente negocia com a auditoria o quanto quantos a gente encontrar e verifica uma forma, tá? Em relação aos extratos pendentes, é o Fitbank, o Santander e o Bradesco. Aí Maira e Thiago a gente tinha comentado eh na na reunião de alinhamento que lá paraa quarta-feira vocês teriam uma posição,

  
  

### **00:30:37**

  

**Maíra Pincerato:** Isso.

**Kaique Alves:** tá?

**Maíra Pincerato:** Boa. Sobre isso, Caí,

**Jonathas:** Tak.

**Maíra Pincerato:** que até acabei passando o status ontem pra Érica no WhatsApp e acho que você não tava ali no grupo. Te peço desculpas, mas assim, a gente conseguiu contato com o Santander. Eles pediram uma carta assinada aqui, a gente assinou, a gente já mandou, então a gente agora tá aguardando do lado deles o Bradesco. consegui contato com Ricardo. Ricardo colocou a gente em contato com algumas outras pessoas para ajudar a gente a desengargalar. Eh, e hoje a gente tá ligando para essas pessoas porque ainda tá tendo uma amorosidade, mas pelo menos o Ricardo conseguiu ajudar a intermediar esses contatos, tá? sobre o feitbank. Foi o que eu até comentei com, acho que no grupo também eu avisei o Margulhos, que é o seguinte, eh, na época que o a o Tempos do veio, né, junto com Consig e o Tempos dois vieram, eles trouxeram essa conta e na época o que que a gente fez? O Marcos pediu a transferência de todos os recursos pra conta Itaú e o encerramento dessa conta do FitBank paraa Banvox.

  
  

### **00:31:39**

  

**Maíra Pincerato:** Só que a gente não teve a confirmação do encerramento. Então a gente passou um e-mail, colocou Margulhos em cópia para ajudar a gente a cobrar a comprovação do encerramento dessa conta, porque isso sanaria esse ponto desse extrato aí,

**Kaique Alves:** Sim. Tá

**Karina Oliveira:** É só só uma dúvida.

**Maíra Pincerato:** tá?

**Kaique Alves:** bom.

**Karina Oliveira:** Você diz que a comprovação do encerramento, mas tem saldo, né?

**Maíra Pincerato:** Então pra gente o envio tinha sido integral, por isso que a gente tá pedindo são as duas coisas. Ou você me comprova, né, que existe um saldo residual e que ele não foi enviado ao Itaú, e ela não foi encerrada ou se ela for encerrada eu preciso baixar isso do meu lado numa data correta e aí isso o encerramento serviria isso.

**Karina Oliveira:** Pedra. Vai baixar pra pedra.

**Maíra Pincerato:** Isso nesses 12 acho que são R$ 12 alguma coisa se tiver é um valor bem pequeno, se eu não me engano.

**Karina Oliveira:** É,

**Fabio Margulies:** Ma,

**Karina Oliveira:** acho que só trabal

**Fabio Margulies:** você me copiou?

**Maíra Pincerato:** Foi o Thiago que mandou, né,

**Karina Oliveira:** aqui.

**Maíra Pincerato:** Ti?

**Thiago Caetano:** Acabei de ver que eu não te coloquei em cí.

  
  

### **00:32:29**

  

**Maíra Pincerato:** Então,

**Fabio Margulies:** Ah,

**Maíra Pincerato:** só colocar

**Fabio Margulies:** por isso que me coloca que eu ajudo.

**Karina Oliveira:** É, eu é só um ponto aqui trazer esclarecimento para todos os outros.

**Maíra Pincerato:** Sim,

**Karina Oliveira:** O Kaique consegue discutir com a auditoria, consegue esse ponto do bancos não tem negociação, porque isso não ter dado sobre isso para eles, isso é um eh disponibilidade caixa, dado sensível, dado de fraude, tá? Então, tipo, não tem,

**Maíra Pincerato:** sim.

**Karina Oliveira:** eles estariam teriam muitos problemas. Então esse é o, por mais que seja mais fáceis,

**Maíra Pincerato:** Valor pequeno, né? Sim.

**Karina Oliveira:** é, não, aqui nem trata de materialidade, aqui trata de sensibilidade.

**netto:** É

**Karina Oliveira:** Então,

**Maíra Pincerato:** Ah, tá

**Karina Oliveira:** tem um saldo bancário, você não consegue comprovar,

**Kaique Alves:** M.

**Maíra Pincerato:** bom.

**netto:** sim.

**Karina Oliveira:** você tem contabilizado e não tem, isso vai trata como tema de fraude, disponibilidade sempre fraude, não tem materialidade. Então isso um problema parado.

**netto:** Bacana.

**Karina Oliveira:** Então por isso que a gente tá insistindo outro,

**Maíra Pincerato:** Tá.

**Karina Oliveira:** ah, não tem, ele poderia ressalvar.

  
  

### **00:33:20**

  

**Karina Oliveira:** A gente discutiu vários temas aqui, esse não tem negociação, isso sobe para uma escalada lá dentro que aí tipo, puxa, como que você tá falando que tem um saldo contábel extrato,

**Maíra Pincerato:** Sim.

**Karina Oliveira:** o que que tá por trás disso, né? Leva para um caminho de fraude que não é um caminho muito bom. Então é bem bem complicado. E aí eu acho que entrando nesse tema,

**Maíra Pincerato:** Sim.

**Karina Oliveira:** eu não sei se eu participei, mas qual é o procedimento que vocês estão implementando? Ouv, não sei se vocês já discutiram isso, eu tô chegando agora que o Kaique vai sair de férias e eu vou ficar aqui substituindo. Eh, dado com essas mudanças, né? tem transferência, tem isso, que as coisas vão acontecendo de administrador. Qual é o procedimento que vocês vão implementar para garantir? Por exemplo, essas transferências aconteceram faz 8 meses e não tô não foi acionado os bancos para fazer as transferências do administrador. Que que vocês vão fazer a partir de agora, já que vocês estão mudando, reestruturando tudo para quando ter uma transferência desse checklist que eu tenho que acionar os bancos para mandar a carta, mandar a ata? Tem algum processo que precisa colocar em mente? Dado, dado isso que aconteceu,

  
  

### **00:34:20**

  

**Maíra Pincerato:** Dado que aconteceu, a gente justamente implementou um checklist para garantir que a gente tenha não só a confirmação das transferências, mas até a confirmação final, que foi o que a gente acha que faltou aqui. Na verdade, que faltou aqui nesse caso. É, a gente na época da transferência a gente focou muito em conseguir os acessos às contas,

**Kaique Alves:** Yeah.

**Maíra Pincerato:** mas a gente precisava ter sim esse checklist de ter certeza de que elas também foram encerradas nas origens. Então a gente precisa colocar inclusive em ata que a gente precisa receber essas comprovações.

**Karina Oliveira:** o checklist de checar as contas, informar os bancos e tudo isso. É isso que é o checklist da transferência, né, das contas. É isso. formar mudança do administrador

**Maíra Pincerato:** Isso receber que que a gente tem que receber de transferência de conta a gente recebe o que não. preciso ter uma comprovação de que ela ela foi zerada na origem e que houve o encerramento da conta na origem.

**netto:** Isso. Ô, Karina, complementando, a gente são duas coisas. Uma é a gente aprimorou o checklist de transferência que a gente tinha, tá? Eh, a gente dando um exemplo, checklist de transferência tinha lá eh transferir o saldo da conta, tá?

  
  

### **00:35:32**

  

**netto:** Eh, mas não tinha a efetiva comprovação do encerramento da conta, tá? Eh, e outro é no caso de incorporação de fundo, tá? incorporação incisão de fundo, que a maioria dos casos eh a gente tinha um cheque, cara, nem era um checklist exatamente, porque não é tão comum fazer, né, incorporação e e aí agora a gente fez, né, inclusive esse que tá acontecendo do auto oito,

**Karina Oliveira:** Nossa,

**netto:** se eu não me engano.

**Karina Oliveira:** monte de incorporação aqui desde que eu entrei.

**netto:** Hã,

**Karina Oliveira:** Monte de incorporação comum peloador.

**netto:** não, você não,

**Karina Oliveira:** É.

**netto:** não vou, então vocês acreditas, né? Acho que 90% das incorporações dentro da Kanastra ficam do Acreditas, tá? Incorporação. Eh, então aí agora a gente fez, tá? E para essa a gente tá seguindo já como sendo o primeiro caso.

**Thiago Caetano:** Eu eu mandei a listinha ali agora no canal para vocês. O Karine e Camar de combinar também na quarta, né, C que vocês iam fazer esse check também para ver se a gente tá comportando tudo aqui para garantir que não passa nada batido, tá?

**Kaique Alves:** Fechou. Eu pedi os acessos paraa auditoria e a e a TAT do meu time complementa aqui, tá?

  
  

### **00:36:48**

  

**Kaique Alves:** Quando eles mandarem. Eh, boa. Então, aí eh, para concluir aqui esse tema, então a gente fica com as pendências do tempos dois e três referentes a a extratos, que são as pendências mais críticas, e dos tempos três referente a dezembro, os termos e lastros. Eh, tem alguns pontos também no Tempos dois e no três na no evento de 2026, que é referente algumas provisões que são feitas e aí o racional da composição às vezes não é encontrado. Aí, Jonatas, eu sei que algumas provisões aqui, quem quem quem desafia, né, eh, que elas sejam feitas somos nós mesmos, mas acho que manter o controle desse, dessa composição fica mais fácil para que a gente consiga dizer pro auditor o que foi feito, tá? Porque às vezes não é muito fácil corroborar uma provisão, sendo que o efetivo não vai ser o mesmo valor, tá? Eh, então eu também tô pedir ajuda do time aqui para conseguir trazer essa composição eh e ajudar vocês. Eh,

**Jonathas:** Eita.

**Kaique Alves:** e aí tem o o fundo que tá mais eh pronto para sair, o Angar consignado. E aí você tá devendo os ajustes da DF para PWC, certo?

**Jonathas:** É isso aí.

**Kaique Alves:** Tá.

  
  

### **00:38:07**

  

**Jonathas:** S.

**Kaique Alves:** Yeah. você mandar hoje.

**Jonathas:** A gente manda hoje, tá?

**Kaique Alves:** Boa. Tá bom. Aí, último ponto, não é relacionado à auditoria, mas é relacionado a aos três itens que tão marcados como concluídos ali na lista, eh, que são referentes a ao módulo de despesa, eh, o de servicing e ao de contingências. Eu sei que vocês já fizeram vários avanços aqui em relação a eles, mas a gente ainda identifica algumas conciliações, eh, algumas reconciliações e alguns ajustes contábeis que precisam ser feitos. E aí tem eh o que eu vejo aqui são dois pontos. Na realidade, eu sei que o Jantas ele não consegue ter eh acesso a tudo se a informação raiz não tá boa o suficiente, tá? Então, mais para que a gente, ao invés de, p\*\*\*, tá concluído, beleza, mas que a gente tenha uma visão de manutenção desses itens também, tá? Justamente porque esse fechamento e a gente teve pontos relacionados à provisão de contingências, a gente teve pontos relacionados à classificação de servicing e retomada também. Beleza?

**Thiago Caetano:** Á.

**Kaique Alves:** E aí acaba que a versão final ela não atende o prazo que seria o vocês mandaram no terceiro dia útil, só que a versão final do balancete ainda ficou para depois,

  
  

### **00:39:30**

  

**Karina Oliveira:** Mas assim, só para entender aqui,

**Kaique Alves:** tá?

**Karina Oliveira:** fica claro para eles qual é o problema? Peguei aqui no meu, o processo tá concluído, mas se a gente identifica os mesmos problemas que a gente tinha antes, faz sentido a gente falar que o processo tá concluído ou a gente precisa entender a causa raiz, por que continua vindo? Porque eu acompanho aqui os e-mails que a equipe manda e eu vejo que são parecidos com os e-mails que se mandavam antes desse

**Kaique Alves:** F.

**Karina Oliveira:** processo. Então eu desafio aqui a dizer, faz sentido dizer que esse processo está concluído com qualidade ou concluído, mas não foi revisitado, que nem quando a gente faz implementação do sistema. Concluímos, mas a hora que você vai testar, você vai ver tá rodando porque aquilo não foi visto.

**Kaique Alves:** Ja.

**netto:** Sim.

**Karina Oliveira:** Então assim, eu colocaria ainda como fase de teste porque e talvez é visitar quais são os problemas de fato que a gente tem aqui com a equipe que todo mês eu vejo mais ou menos os mesmos e-mails, eles são repetidos por ordens diferentes, mas essa classificação ficou errada, faltou provisionar isso, faltou aquilo. Para mim, para mim que tô de fora e não acompanhei nada, falou: "É a mesma coisa. Me parece que não evoluímos do lado de cá,

  
  

### **00:40:32**

  

**Karina Oliveira:** tá? quem tá de fora que não acompanhou tudo que foi feito, com todo o respeito, mas eu não sei se eu colocaria como concluído se ele não está efetivo. É, esse é meu desafio aqui.

**netto:** Karina, não acho, acho que você tem um ponto muito válido. Acho que é diferente falar não teve evolução, tá? Eh, mas isso me leva a concluir que não seria concluído. Eh, aí, ô Jonathas, vale te ouvir. Eh, e deixa eu só entender, Kaique o que você tá dizendo é a gente manda uma versão, mas não é a versão final.

**Kaique Alves:** Isso. A gente identifica aqui a, aqui alguns alguns pontos que precisam ser reclassificados contabilmente. E aí o que eu entendo é eles não estão caindo na conta correta, porque eles lá na informação raiz eles não estão sendo alocados

**netto:** Isso é classificação de

**Kaique Alves:** corretamente. Isso classificação ou algum tipo de provisão que algo que não tem entrado.

**netto:** despesa.

**Karina Oliveira:** É, eu acho que assim, para vocês, do lado de vocês, foi tá concluído, tá? Mas o concluído quando a gente olha aqui, tem alguns problemas,

**netto:** Não, não. Tá,

**Karina Oliveira:** problemas de onde derivou,

**netto:** tá.

**Karina Oliveira:** que tipo tem que voltar, reclassificar e perguntar.

  
  

### **00:41:38**

  

**Karina Oliveira:** Então assim, eu digo que é o fechar com aquela qualidade que foi acho que onde derivou várias coisas aqui, entendeu?

**netto:** Ô, Karina, você tá certa? Assim, o concluído aqui do dessa tesque deveria ser mesmo o processo

**Karina Oliveira:** Então,

**netto:** extrafuncional e a gente não está tendo, pelo menos não está tendo as mesmas perguntas, tá?

**Karina Oliveira:** exato. Exceções.

**netto:** Eh,

**Karina Oliveira:** Apareceu uma coisa nova porque entrou uma despesa nova, o que vai ser raro porque a gente a mesma coisa,

**netto:** sim, sim.

**Karina Oliveira:** então não tem por Só se aconteceu um evento excepcional diferente do que é o o Plan Vanil,

**netto:** Sim,

**Karina Oliveira:** entendeu? Então assim, eu só tô te respondendo que assim mandou Bacete,

**netto:** sim,

**Karina Oliveira:** mandou, só que daí gera dúvidas e tal. Então é isso, assim, volta no nos

**netto:** tá. Fala aí,

**Karina Oliveira:** pontos.

**netto:** Jonathas.

**Jonathas:** Boa. Não, eu acho que de fato, pessoal, concordo com vocês, a gente que tá aqui na eh de fato na no fronte, é acho que o concluído é é um pouco forte, mas é o que o Neto falou também, eu acho que evoluímos bastante eh se a gente olhar um pouco lá para trás, né? Então, quando a gente olha aí, só entrando bem no detalhe bem rápido, tá?

  
  

### **00:42:35**

  

**Jonathas:** Contingências, a parte de contingências, ela não era provisionada, hoje ela já é provisionada e ela cai em conta correta. Então, pelo menos nos cinco últimos meses, elas estavam caindo em conta correta, tá? Era um problema que a gente tinha, hoje a gente não tem. O que de fato a gente ainda tem eh de manutenção são algumas despesas eh que lá quando a gente olha lá para dezembro, novembro, a gente tinha 30 despesas para reclassificar. Hoje a gente tem em torno de seis, sete despesas no tempos 4 e no tempos 2, somando os dois fundos. Então, de fato, elas diminuíram, mas ainda continua um um rangezinho ali pra gente ajustar. Eh, e aí é dos dois dos dois lados, tá? tanto nosso aqui, eh, que a gente fez, a gente tá, para mitigar esse risco, a ideia é que antes do fechamento a gente baixe um relatório ali de despesas pra gente fazer um pente fino do tech hub para saber o que que foi o fornecedor, qual que foi a natureza daquela operação e ter o tempo de reclassificar isso no contábil, no fechamento antes de enviar para vocês e já mandar a versão final. Porém, eh, qual que é o outro lado, né, de vocês quando subirem uma despesa, aquela despesa no hub de fato a natureza que ela é.

  
  

### **00:43:49**

  

**Jonathas:** Então, a gente, por exemplo, recebeu algumas despesas eh serasa, mas que a natureza era, por exemplo, consultoria, entendeu? Então, a ideia é a gente alinhando esses dois lados e e fazendo essa manutenção, eu acho que esses erros eles acabam sendo eh superados, tá? Mas, de fato, Evoluímos bastante conforme olhando para dezembro, tá?

**Karina Oliveira:** É,

**Jonathas:** Não sei se ficou claro,

**Karina Oliveira:** eu ficou

**netto:** Ô Jonathas, eu tenho é eu ainda tenho dúvida.

**Jonathas:** pessoal.

**netto:** Ô Elisa, eu sei que você tava com a mão aí, tá? Só já já te passo falar. Ô, Jonathas, eh, eu queria entender, cara. Beleza, tá claro que eram 30 despesas, agora são seis reclassificadas, mas eu entendo que são despesas muito eh recorrentes, né, cara? assim, o roll de despesas que a gente tem nas operações acreditas, ele não muda de um mês pro outro. O o que que é o motivo que leva a gente a não classificar

**Elisa Basbaum De Souza Vieira:** Yeah.

**netto:** corretamente?

**Jonathas:** Boa. É, cara, provavelmente quando é a gente vai olhar lá no hub para poder fazer o processamento da carteira, às vezes o pessoal acaba só olhando a natureza ou às vezes não olha a nota ou às vezes olha a nota acaba não sabendo a natureza e aí não tem essa consulta com a gente nem com acreditas para poder saber a natureza e de fato olhar aquilo,

  
  

### **00:45:10**

  

**netto:** Entendi.

**Jonathas:** tá?

**netto:** É uma questão de de crítica do do do analista

**Jonathas:** Isso do do da nota fiscal é analítica daquele É isso aí.

**netto:** mesmo, de de competência mesmo,

**Jonathas:** É isso aí.

**netto:** pessoa.

**Jonathas:** Mas é um processo que a gente tá que a gente tá de fato azeitando aqui com time de processamento também. Tá fazendo isso a quatro mãos. Nós da contabilidade e eles,

**netto:** Tá,

**Jonathas:** tá?

**Thiago Caetano:** Ô, ô, ô, Netto,

**netto:** tá bom.

**Thiago Caetano:** só, só para você, para te dar visibilidade. A gente fez, né, não sei, há dois ou três meses atrás, uma lista inteira de tipos de despesa e qual que tinha que ser a classificação. Eu sei que o time de processamento usa isso diariamente para fazer esse depara de despesa com a classificação para fazer o lançamento na carteira. Pode ser que tem algum erro na lista quando a gente fez ou que ela não está comportando 100% das classificações eh que deveriam estar ali, tá? Acho que vale a gente revisitar essa lista. E assim, eu tinha dado uma sugestão que eu que pensando hoje eu não acho muito boa, mas eu queria ver se vocês tem alguma ideia e aí abrindo para todo mundo aqui.

  
  

### **00:46:18**

  

**Thiago Caetano:** Eh, como a gente tem a plataforma de despesa hoje interna, poderia ter uma aba ali de eh lançamento contábil ou classificação da despesa, onde você já coloca o título no input da da despesa, qual que deveria ser o lançamento contábil que ela teria, sabe? E aí a gente, cara, deixa uma lista de depara e se a despesa for igual em algum momento, ela já vai puxar o histórico ali desse mesmo tipo de despesa, o que garante que não teria lançamento divergente de um mês pro outro, do do mês pro outro, dado que a despesa é é a mesma, igual vocês comentaram. Não sei se faz sentido, mas eu tinha pensado só um tempo atrás.

**netto:** Não, eu, cara, eu tô pensando, que É mais uma coisa do nosso lado e acho que a gente pode gastar uns minutos aqui, tá? depois eh para discutir no modo de despesa, eh porque quem tem que fazer a classificação de fato somos nós. Eu sei de alguns casos que tem que que cara eh ava uma era acho que reembolso da Creditas, estava para Creditas, mas era uma natureza diferente. Então assim, de fato tinha uma ambiguidade no no lastro da despesa, mas aí acho que a gente pode bater aqui, entender primeiro como que como o que que seria o impacto.

  
  

### **00:47:46**

  

**netto:** Eu sei que você tem uma visão boa, porque seja você já passou na área de processamento. Eh, aí eu traria um pouco mais mastigado, tipo, pessoal, estamos pensando em colocar assim assim assado, entendeu? Eh, eu acho que vale a abrir essa discussão assim, tá? de

**Karina Oliveira:** A eu essa ideia aí,

**Thiago Caetano:** Boa, maravilhos. M.

**Karina Oliveira:** mas o que eu ia falar aqui, Kaique que a gente pode fazer do nosso lado aqui,

**netto:** novo.

**Karina Oliveira:** eu acho que no mesmo que a gente identificou, lista e repasso, ó, sabe? Acho que mapeamento, tipo, ó, vou atacar aqui porque talvez seja o que ajuda. Isso daqui talvez deva estar com erro, sabe? Assim, eu sei que a lista aqui junto, eu sei que vocês também recebem, mas às vezes fica, recebe o e-mail que mandou um e-mail para um, que mandou para outro que respondeu e às vezes são pessoas diferentes. Talvez tem uma listinha nesse mês de julho agora que acabou de acontecer. Esses foram os erros que a gente identificou e que vocês ajustaram. Aí vocês,

**netto:** Угуm.

**Karina Oliveira:** a gente veio que vai atacando e vai limpando. E aí depois tem esse trabalho mais profundo que vocês vão fazer aí de fazer tratar na raiz aqui, entendeu?

  
  

### **00:48:41**

  

**Karina Oliveira:** Mas aí pode dar um guidance de onde que tão, onde ainda pode estar solto aí,

**Kaique Alves:** Bu Tá. Eh, sim,

**Karina Oliveira:** sabe?

**Kaique Alves:** a gente a gente fez esse reporte,

**netto:** Угу.

**Kaique Alves:** mas acho importante um consolidado mesmo dessas informações para que consiga que a gente consiga evoluir. Eu acho, não sei se a Elisa quer falar ainda, mas o que ela ia me falar era alguma coisa relacionada a, ela me chamou aqui no SLEC para falar que era sobre as baixas referentes a a contratos de W, a contratos que entraram em W. Eh, e aí consequentemente que tivemos custos de retomada e foi a uma reunião na reunião que a gente tava e sinceramente eu não sei para quem pedir ajuda aqui dentro da Creditas para pra gente conseguir melhorar nesse tema que é o seguinte, hoje a gente tem uns custos de retomada que são validados por nós e chegam até os fundos, né? E e aí o gestor e o administrador fazem o trâmite deles. Só que a gente tá sem visibilidade do do como esse o end desse custo pra gente, ele não ele é muito difícil fazer o tracking para saber quando essa informação cai lá na contabilidade, tá? Aí, Fabio Margulies, eu acho que você é a pessoa que a gente tem que conversar, tá?

  
  

### **00:49:58**

  

**Karina Oliveira:** de Eu não entendi direito, Cai que assim, talvez o papo tá mais o que que a gente tá falando de qual o processo? Desculpa,

**Elisa Basbaum De Souza Vieira:** M.

**Kaique Alves:** A gente tá falando dos custos de retomada.

**Karina Oliveira:** eu não fez os custos de retomada, daí seria tipo de retomada com melhor junto com a informação que vai para eles,

**Kaique Alves:** É,

**Karina Oliveira:** é melhorar esse da qualidade da informação que chega até

**Kaique Alves:** é isso, porque essa foi uma coisa que inclusive a gente já pediu para vocês,

**Karina Oliveira:** lá.

**Kaique Alves:** só que vocês não têm essa visibilidade. Vocês têm a visibilidade por RT, então não adianta a gente também ficar pedindo a composição sendo que ela nem chega,

**Karina Oliveira:** Ah,

**Kaique Alves:** tá?

**Karina Oliveira:** é aquilo que a gente até falou mais cedo,

**Kaique Alves:** E e exatamente,

**Karina Oliveira:** tá?

**Kaique Alves:** tá? Então, a gente também vai fazer algum trabalho aqui internamente para que vocês também consigam ver e aí a gente comece a falar a mesma língua nessas

**Karina Oliveira:** Acho que é uma dor geral ainda, verdade.

**Kaique Alves:** linhas.

**Karina Oliveira:** melhorar a fonte da informação para que chegue melhor para vocês e conseguir destinar, tipo, bem beleza.

**Ana Lucia:** Aí aqui tá Kaique é o time de reposion dentro de collections frente,

  
  

### **00:50:56**

  

**Kaique Alves:** Tá.

**Ana Lucia:** tá?

**Karina Oliveira:** Mas quem que quem é quem? Você sabe quem a gente poderia

**Ana Lucia:** Prodtech Collections tá comigo,

**Karina Oliveira:** já?

**Ana Lucia:** mas eu acho que a gente tem que envolver também o pessoal que cuida da

**Elisa Basbaum De Souza Vieira:** Eu

**Ana Lucia:** operação

**Fabio Margulies:** É, tem que é o time da Renata aqui é comigo,

**Elisa Basbaum De Souza Vieira:** acho que é antes,

**Ana Lucia:** ali.

**Elisa Basbaum De Souza Vieira:** Fábio.

**Fabio Margulies:** com o Rafa a antes.

**Elisa Basbaum De Souza Vieira:** É o pessoal que cuidava da é que usava flash, que agora é aquela outra plataforma.

**Fabio Margulies:** Ah, tá bom. Que que aí fica aí acho que o time do Gian é

**Elisa Basbaum De Souza Vieira:** Eu não sei,

**Fabio Margulies:** isso,

**Ana Lucia:** Eh,

**Elisa Basbaum De Souza Vieira:** mas

**Ana Lucia:** não sei,

**Elisa Basbaum De Souza Vieira:** vale,

**Ana Lucia:** mas me pinga Kaique aqui por slide a gente encontra aí os nomes que a gente precisa,

**Fabio Margulies:** tá?

**Kaique Alves:** Tá

**Ana Lucia:** tá?

**Elisa Basbaum De Souza Vieira:** é que é o ponto que eu tava falando,

**Kaique Alves:** fechado.

**Elisa Basbaum De Souza Vieira:** Kaique é porque a gente vai ter que fazer essa parte da comunicação da do provisionamento e da baixa de venda, a gente vai ter comunicar com a Nastra para ver.

  
  

### **00:51:42**

  

**Kaique Alves:** Uhum.

**Elisa Basbaum De Souza Vieira:** Aí essa parte a gente tá desenvolvendo aqui pro time da Renata. Só que aí provavelmente as custas a gente vai ter que envolver ali também. Então a gente conversa para tentar ver essas pontas, como é que a gente vai enviar isso para canastra também, o dado que vai tá aqui

**Kaique Alves:** Beleza?

**Elisa Basbaum De Souza Vieira:** dentro.

**Kaique Alves:** Porque nesse processo eu entendo que para fazer as baixas também as custas elas são uma informação relevante, então talvez já esteja tudo dentro do mesmo bolo, só precisa ser direcionado,

**Elisa Basbaum De Souza Vieira:** Sim,

**Kaique Alves:** tá?

**Elisa Basbaum De Souza Vieira:** isso.

**Karina Oliveira:** Bom, aqui então a gente, Ana Lu, a gente vai envolver aqui, que isso foi até um pedido, a gente saiu hoje, Ana Lu, e Margulies, a gente cria uma coisa aqui pra gente discutir quem que vai ajudar, o que que a gente precisa pra gente dar andamento nisso daqui, chegar lá melhor e aí eles dão andamento de lá para formalizar isso. e se chegar nos números registros contábeis, beleza?

**Kaique Alves:** Boa. nosso lado é

**Thiago Caetano:** frente,

**Fabio Margulies:** Beleza,

**Thiago Caetano:** tá?

**Kaique Alves:** isso.

**netto:** Boa. E do nosso lado,

**Fabio Margulies:** fechou.

**netto:** Gon Jo, vamos falar a segunda no final do dia. Pode ser umas 7, 7:30. Beleza,

**Jonathas:** convidado.

**Fabio Margulies:** Ча.

**Kaique Alves:** Obrigado, pessoal.

**netto:** turma.

**Karina Oliveira:** Obrigado.

**netto:** Valeu,

**Karina Oliveira:** No.

**netto:** viu?

**Kaique Alves:** Vou final de semana.

**Maíra Pincerato:** Até mais,

**Elisa Basbaum De Souza Vieira:** M.

**Thiago Caetano:** Abraço.

**Maíra Pincerato:** gente.

**Ana Lucia:** Valeu.

**Rodrigo Silva De Carvalho:** Valeu,

**Ana Lucia:** Ciao.

**Maíra Pincerato:** Val.

**Rodrigo Silva De Carvalho:** pessoal.

**Ana Lucia:** Tá.

**netto:** Obrigado.

**Jonathas:** Obrigado,

**Rodrigo Silva De Carvalho:** Até mais.

**Fabio Margulies:** M.

**Jonathas:** pessoal. M.

  
  

### **A transcrição foi encerrada após 00:53:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr