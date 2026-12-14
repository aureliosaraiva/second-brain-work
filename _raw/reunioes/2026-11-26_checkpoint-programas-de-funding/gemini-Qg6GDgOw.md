# **ð Observações**  

 nov. 26, 2026

## **Checkpoint - Programas de Funding**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com)

Anexos [Checkpoint - Programas de Funding](https://calendar.google.com/calendar/event?eid=bm11bDU1bXQyN3BkamtxZnAwMHRxNDg2MmZfMjAyNjExMjRUMTkwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?usp=drive_web&tab=t.vi0rbwo9rknn) 

  
  

### **Resumo**

Reunião discutiu otimizações de funding, integração e prazos de entrega via cronograma.  
  
**Calculadora e Roadmap de Funding**  
Ajustes na calculadora de precificação da Reneg foram iniciados para evitar crises. Roadmap unificado definiu o lançamento da polígono para 18 de dezembro.  
  
**Integração e Negociação com Polígono**  
Negociações finais com a polígono reduziram exigências documentais para envio de CCB e garantia. Auditorias trimestrais de lastro foram fixadas em 10 dias úteis.  
  
**Evolução do bbank e Canastra**  
Operações com a canastra registraram 86.001 movimentações com alta autonomia. Lotes de renegociação com o bbank atingiram 92 de aprovação em outubro.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de integração paralela com a Polígono** Ficou alinhado seguir em paralelo com a API para a integração da Polígono independentemente do KINAB, postergando as etapas finais da automação para o início de 2027.
  - **Priorização da plataforma de investimentos e funding** Ficou acordado priorizar o desenvolvimento da plataforma de investimentos e funding como diretriz central de tecnologia e produtos para o próximo ano.
  - **Padronização de envio de dados para a Polígono** Foi definido que o envio de dados para a Polígono via API incluirá apenas a CCB e os códigos de garantia essenciais, ficando os demais documentos restritos à auditoria trimestral de lastro.
  - **Mecanismo de correção manual via CSV no front-end** Decidiu-se implementar a correção manual de baixas e renegociações por meio de upload de CSV no front-end interno para assegurar autonomia operacional e controle de estoque.

  
  

### **Próximas etapas**

  - \[Elisa Basbaum De Souza Vieira\] Comparar dados KNAB: Comparar os dados do arquivo KNAB da Decoval com a API atual. Compartilhar os resultados no canal de comunicacao.
  - \[Elisa Basbaum De Souza Vieira\] Cobrar resposta do Igor: Obter a resposta do Igor sobre os cenarios da Poligono ate o final do dia.
  - \[Elisa Basbaum De Souza Vieira, Rodrigo Silva De Carvalho\] Compilar dados solicitados: Compilar os dados de originacao que estao sendo solicitados pela Poligono e que nao estao facilmente disponiveis. Socializar a lista no canal do projeto para alinhamento.
  - \[O grupo\] Agendar brainstorm: Agendar uma sessao de brainstorm durante o proximo evento de imersao para definir a arquitetura e os objetivos de longo prazo da plataforma de investimentos.
  - \[Elisa Basbaum De Souza Vieira\] Corrigir Webhooks: Investigar a falha de retorno dos web hooks com a Canastra para assegurar o processamento correto de baixas.
  - \[Rodrigo Silva De Carvalho\] Monitorar Processos: Implementar um processo de monitoria ativa para identificar retornos pendentes e abertura automática de incidentes.
  - \[Elisa Basbaum De Souza Vieira, Rafael Macedo\] Ajustar Elegibilidade: Ajustar os critérios de elegibilidade para renegociação visando evitar recusas indevidas por divergência de valor presente.
  - \[Elisa Basbaum De Souza Vieira\] Corrigir Renegociações: Discutir com a equipe a estratégia para corrigir as falhas de processamento dos lotes de renegociação recusados.

  
  

### **Detalhes**

**Atualizações sobre a Calculadora de Precificação e Prazos de Engenharia**: Rodrigo Silva De Carvalho informou que os problemas da calculadora de precificação para a pós-originação na Reneg começaram a ser resolvidos ([00:00:04](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.hnn0i05phrlh)). A lógica de principal e juros ainda precisa ser fechada internamente antes de ser aplicada na calculadora de precificação. Elisa Basbaum De Souza Vieira destacou que o assunto não pode demorar para ser arrumado, para evitar repetir a crise enfrentada nas últimas duas semanas ([00:01:47](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.9c1x90ozso8v)). Para o time de engenharia da IDT, o prazo estimado para entregas é de duas sprints, e Viviane trará uma devolutiva sobre esse tempo na próxima quarta-feira, atuando com o time de engenharia, enquanto Gabriel atua na implantação ([00:02:35](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.cr06z2wd495w)).

-----

**Visão Geral do Roadmap de Otimização de Sessão e Funding**: Elisa Basbaum De Souza Vieira apresentou o roadmap unificado de otimização de sessão e funding, destacando que em outubro foram concluídos os rollouts com a canastra para todos os fundos. Para o início de dezembro, especificamente em 18/12, a meta é colocar a polígono no ar, com a equipe realizando o discovery e mapeando APIs e documentação em paralelo com o KINAB ([00:06:46](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.qu0g28rf2szu)). As etapas finais de automação com a polígono, como retomada, ficarão para o início de 2027. Na evolução de funding, a central de movimentações foi expandida para outros fundos, enquanto o discovery do SAS para FCE e os pontos do Fincore (reestruturação de saldo remanescente, dados históricos da sessão e calculadora de services) foram reprogramados para 2027 ([00:07:44](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.1n2f1glokgqe)).

-----

**Defesa da Frente de Plataforma de Funding para o Próximo Ano**: Ana Lucia defendeu a criação de uma frente dedicada à plataforma de funding para o próximo ano para unificar a arquitetura, remover a conciliação do servicing e modernizar a linguagem legada ([00:08:47](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.ovqa4dpvwhrq)). Erica De Goes Stols confirmou que a plataforma de investimentos é sua prioridade número um e que a arquitetura geral está no radar, embora haja preocupações com a capacidade de atendimento (capacity) com base na alocação atual de headcounts levantada por Pipmi e Prodtec ([00:09:48](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.c16hyr62wl5v)). Erica ressaltou que as conversas iniciais de priorização ainda precisam refletir melhor as discussões executivas e que a inclusão de agentes automatizados ajudará o processo ([00:11:55](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.gib09an07kk)).

-----

**Visão Futura e Arquitetura da Plataforma de Funding para 2027**: Elisa Basbaum De Souza Vieira detalhou a visão de evolução da plataforma até 2027, que inclui elegibilidade configurável, automações via central de movimentações e a introdução de inteligência artificial para recomendar lotes, investigar divergências de cessão e sugerir correções ([00:13:40](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.xb9wjjc0wozl)). A criação de um MCP de funding agnóstico a arquivos facilitará automações para o time de BP e funding ops, reduzindo o esforço evitável estimado em 21 FTEs ([00:14:31](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.u9rzmudigjfc)). Erica De Goes Stols reforçou a importância de pensar em um desenho de arquitetura de longo prazo voltado para operações contínuas e instantâneas 24 horas por dia, sugerindo realizar um brainstorm de 30 a 40 minutos na próxima e última sessão de imersão do ano ([00:16:02](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.47ilg85xjmi4)).

-----

**Cenários de Integração e Validação com a Polígono**: Elisa Basbaum De Souza Vieira apresentou dois cenários discutidos com a polígono para viabilizar a entrada no ar em 18/12 sem depender totalmente da API. O cenário A, mais favorável, utiliza um modelo de KINAB padrão idêntico ao enviado para Decoval com mínimos ajustes de campos ([00:17:51](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.r8h7i8x3i4gh)). O cenário B exige chamadas à API da polígono para validar critérios de elegibilidade comercial antes de enviar o KINAB, o que pode aumentar o esforço de desenvolvimento dependendo de quais campos comerciais sejam exigidos. Erica De Goes Stols destacou que as condições de exceção são declaradas pela Creditas, enquanto os critérios de elegibilidade são de responsabilidade legal do gestor ([00:18:46](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.epd7d7ewibk8)).

-----

**Negociação de Documentos e Critérios de Elegibilidade com a Polígono**: Erica De Goes Stols informou que as negociações com a polígono estão em fase final, com a participação de um competidor interno para acelerar a assinatura ([00:21:08](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.xb0ufb6mpva4)). Na esfera negocial, a exigência inicial de diversos documentos por parte da polígono foi reduzida, ficando acordado o envio apenas da CCB e dos códigos essenciais de garantia (como o gravame do Detran) durante a sessão, enquanto o restante dos dados (como olerites e renda presumida) será auditado por amostragem trimestral ([00:22:08](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.i6rb9qwd28ip)) ([00:24:42](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.extgextllolj)). Rafael Macedo e Elisa Basbaum De Souza Vieira pontuaram os campos solicitados, e Erica reforçou que a equipe pode rejeitar exigências excessivas utilizando os acordos previamente firmados com Igor e a liderança da polígono ([00:24:00](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.l76k0pxgw142)).

-----

**Processo de Auditoria Trimestral e Gestão de Riscos Documentais**: Erica De Goes Stols explicou que, como gestora e detentora legal dos créditos, a polígono tem o direito de solicitar documentos e verificar a conformidade da análise de crédito, justificando os prazos de entrega acordados de 10 dias úteis para a auditoria trimestral de lastro ([00:27:22](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.t79ekni0yfvr)) ([00:30:32](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.pnrefktl5ppr)). Falhas na documentação ou ausência de papéis críticos podem gerar divergências, obrigações de recompra e impacto direto no capital ([00:28:54](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.a8fdqtdnjfm1)). Ana Lucia sugeriu compilar os dados solicitados em um canal compartilhado para alinhamento ([00:29:32](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.6625siwc477i)). Discussões adicionais abrangeram a comprovação de isenções previstas na política de crédito, como laudos de vistoria de veículos ([00:31:20](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.2zxmu2ocojon)). Elisa assumiu o encargo de comparar o Knab da Decoval com a API e cobrar uma resposta de Igor ([00:32:43](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.hyhol6ibpasw)).

-----

**Resultados e Desafios Operacionais da Integração com a Canastra**: Elisa Basbaum De Souza Vieira apresentou os resultados do primeiro mês e meio da API da canastra, registrando 86.001 movimentações (baixas, renegociações e cessões) em quatro fundos com rollout concluído, sendo que 79% ocorreram sem reenvios ou ações manuais. Os insucessos remanescentes decorrem de rejeições normais e de problemas herdados de estoque em fundos intermediários como tempos dois e tempos quatro ([00:33:38](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.ohm5o33bvgjl)). Até o final da próxima semana, a equipe planeja entregar melhorias para total autonomia operacional, incluindo o envio de lastro por API, tratamento de baixa parcial na retomada (com tela desenvolvida para o time de Renata) e correção manual de baixas e renegociações via upload de CSV ([00:34:36](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.3fz5cjt48r3s)).

-----

**Gestão de Status e Tratativa de Divergências com a Canastra**: Rafael Macedo relatou problemas no rastreio de status e atrasos de até três dias na comunicação com a canastra, sugerindo a criação de um painel de controle (dashboard) para dar mais autonomia ao time e reduzir acionamentos à engenharia ([00:36:14](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.l43jxpboyw3)) ([00:38:16](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.4bfwcmsfncmf)). Elisa Basbaum De Souza Vieira esclareceu que há falhas nos retornos de web hooks da canastra, onde operações são concluídas do lado deles sem notificação de retorno, exigindo consultas manuais e tratativas na raiz ([00:36:57](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.7iuol7fq300b)). Rodrigo Silva De Carvalho acrescentou que o time mapeou um processo de monitoramento ativo para identificar a ausência de retornos de web hooks e abrir incidentes proativamente, sem depender exclusivamente da operação ([00:39:52](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.acrx9h87c3tz)).

-----

**Evolução dos Processos e Lotes de Renegociação com o bbank**: Elisa Basbaum De Souza Vieira atualizou os números das renegociações com o bbank, informando que outubro fechou com 92% de aprovação e que o fechamento definitivo ocorreu em 20/11 após correções em principal e juros, totalizando 45.000 renegociações concluídas e 42.000 aprovadas de um total de 50.000 enviadas ([00:39:52](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.acrx9h87c3tz)). Em novembro, realizou-se o primeiro ciclo com elegibilidade automática em piloto com o bbank, enviando 19.000 de um total de 54.000 contratos elegíveis, enquanto o restante correspondia aos 20.000 contratos pendentes de outubro corrigidos ([00:40:58](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.b1rmjlpfhh7y)). Para dezembro, o plano prevê escalar a automação completa da elegibilidade, incluir a modalidade de prestação mensal reduzida e efetivar a verbação automática em data prévia (teimoinha) ([00:42:00](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.aow5d6mbppqs)).

-----

**Divergências de Cálculo e Critérios de Elegibilidade no bbank**: Rafael Macedo apontou que cerca de 2.600 dos 3.000 contratos recusados no lote de novembro apresentavam divergências no valor presente reportado pelo bbank, onde o valor presente de parcelas vincendas equivalia quase ao valor da prestação mensal, ultrapassando o teto de tolerância de 25% sem justificativa em curva de juros ([00:42:55](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.x5y0gmyz0hf0)). Elisa Basbaum De Souza Vieira e Rafael discutiram que tais divergências podem decorrer de falhas anteriores no processamento da Cíntia em renegociações passadas, tema que já foi levado a Simone e Vinícius ([00:44:33](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.6prddieqj08q)). A equipe e Tatiane seguem avaliando esses critérios para evitar novas recusas nos próximos envios de lotes ([00:45:21](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.1f8z47qzdn8)).

-----

**Diretrizes Estratégicas para Relação com a Polígono e Prazos de Assinatura**: Erica De Goes Stols orientou o time sobre a postura nas interações com a polígono, enfatizando que, por atuar mais como investidora em uma transação de grande volume na mezanino B do que como parceira tradicional de infraestrutura, a equipe deve evitar expor fragilidades em processos básicos e centralizar dúvidas internamente ([00:46:51](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.pfoo2qvd1ly)). Sobre a data de 18/12 para a operação, Erica esclareceu que a assinatura do contrato atrasou devido a novos questionamentos da contraparte sobre a carteira, mas a meta de datas é mantida caso a assinatura ocorra no início da próxima semana, havendo alternativas de outros players caso o fechamento não ocorra ([00:47:44](https://docs.google.com/document/d/1VooQ6SlJgi-VIz9drxo_bBPVZ8t0xlxQmgQQg6GDgOw/edit?ouid=108913238464406425154#heading=h.1nfvkcsq65z0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=2UkPqhKuEbtlwumTWDxYDxIQOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 26, 2026

## **Checkpoint - Programas de Funding - Transcrição**

### **00:00:04**

  

**Ana Lucia:** Hello.

**Elisa Basbaum De Souza Vieira:** Tudo bem?

**Ana Lucia:** Vai você é oito idiomas por

**Elisa Basbaum De Souza Vieira:** Tá bem também.

**Ana Lucia:** 10.

**Elisa Basbaum De Souza Vieira:** Acabei nem mandando para você, né? O PowerPoint. Eu mandei pro Rodrigo, esqueci.

**Ana Lucia:** Não, tá tudo bem. Já tô fazendo um exercício, pensando no ano que vem já.

**Elisa Basbaum De Souza Vieira:** É, o ano acabou já.

**Ana Lucia:** Tô usando seu material de alho de base.

**Elisa Basbaum De Souza Vieira:** Boa,

**Ana Lucia:** Eu queria tentar defender pro ano que vem uma frente de modernização de bank.

**Rodrigo Silva De Carvalho:** Olá.

**Ana Lucia:** Acho que estamos precisando, mas depois eu te explico melhor.

**Elisa Basbaum De Souza Vieira:** tá?

**Rodrigo Silva De Carvalho:** Boa tarde,

**Elisa Basbaum De Souza Vieira:** Boa tarde,

**Rodrigo Silva De Carvalho:** A parte dos seus problemas começam a ser resolvido, Lisa. Calculadora de cingça a morrer

**Elisa Basbaum De Souza Vieira:** Para quê? Para qual das pontas?

**Rodrigo Silva De Carvalho:** para pós originação na Reneg.

  
  

### **00:01:47**

  

**Elisa Basbaum De Souza Vieira:** Não, mas no onboarding ou na renegociação? Hum. OF também.

**Rodrigo Silva De Carvalho:** será resolvido lá também, mas não nessa primeira entrega,

**Elisa Basbaum De Souza Vieira:** Ô glória.

**Rodrigo Silva De Carvalho:** porque depende de tex ainda, mas também será.

**Elisa Basbaum De Souza Vieira:** Ô glória. Boas notícias. Fico feliz.

**Rafael Macedo:** E aí, pessoal, tudo bem?

**Rodrigo Silva De Carvalho:** Mas principal e juros ainda é uma discussão que a gente precisa fechar

**Elisa Basbaum De Souza Vieira:** E aí?

**Rodrigo Silva De Carvalho:** aqui.

**Elisa Basbaum De Souza Vieira:** Ah, não. Esse eu sei que não tem para onde correr.

**Rodrigo Silva De Carvalho:** É, aí resolvido isso, a gente leva a lógica para dentro da nova calculadora. nova, não, né? É a calculadora de pring. A gente só vai levar os cases que estão aqui na pós-ordenação para lá. É isso.

**Elisa Basbaum De Souza Vieira:** Bom, é esse do principal juros. Não tem mais como demorar para arrumar

  
  

### **00:02:35**

  

**Rodrigo Silva De Carvalho:** Não dá para esperar.

**Elisa Basbaum De Souza Vieira:** não. Ninguém quer viver as últimas duas semanas que vivemos novamente.

**Rodrigo Silva De Carvalho:** Ст.

**Elisa Basbaum De Souza Vieira:** Nossa, Rafa, tem uma luz saindo de trás de você.

**Rafael Macedo:** Eu É o é o aqui da marcenaria tem uma linha que fica.

**Elisa Basbaum De Souza Vieira:** Ah, é que tá borrado aí. Parece você tá no céu assim.

**Rafael Macedo:** Tô quase, viu? Às vezes eu até me belisco para ver onde que eu tô.

**Elisa Basbaum De Souza Vieira:** Tá tudo claro assim, uma luz parece um pôr do sol assim.

**Rafael Macedo:** Que se eu desligar aqui, ó. Escuta, tá vendo?

**Elisa Basbaum De Souza Vieira:** Ah, é. Eu tô quase no céu. Vai, Rafa, aguento você. Ah, o da idt eles falaram duas sprints, Rafa.

**Rafael Macedo:** Cada sprint são 15 dias deles,

**Elisa Basbaum De Souza Vieira:** Vou, eu acredito que sim. Tem que perguntar,

  
  

### **00:03:41**

  

**Rafael Macedo:** né? Então vamos pelo menos tentar com essa agora da de Bend Bank que já vem na terça.

**Elisa Basbaum De Souza Vieira:** tá? Então, a gente tem que fazer aqui também porque a gente só mandou o modelo, mas a gente não mandou o dado, mas a gente manda. Então, fechou. que esperar também, né? Acho que é muito tempo. É que do jeito que ele falou primeiro já está em testes. O que eu entendi em testes é tá pronto, testando sobe aí de testes vira sprints.

**Rodrigo Silva De Carvalho:** É, na teoria,

**Elisa Basbaum De Souza Vieira:** Eu já é que ele

**Rodrigo Silva De Carvalho:** a Viviane traz uma devolutiva desse tempo na quarta-feira que vem,

**Elisa Basbaum De Souza Vieira:** falou duas sprints.

**Rodrigo Silva De Carvalho:** né? É que não é o time dele, né? O o Gabriel, ele é do time de implantação.

**Elisa Basbaum De Souza Vieira:** Ah.

**Rodrigo Silva De Carvalho:** O time que faz essas customizações é o time de engenharia da IDT.

  
  

### **00:04:26**

  

**Rodrigo Silva De Carvalho:** Aí quem toca é a Viviane.

**Elisa Basbaum De Souza Vieira:** Ah,

**Rodrigo Silva De Carvalho:** Então pode ser que a gente tenha prazos talvez menores.

**Elisa Basbaum De Souza Vieira:** tá.

**Rodrigo Silva De Carvalho:** Tomara, né?

**Elisa Basbaum De Souza Vieira:** É, esperamos que sim, que aí resolve na raiz aí.

**Rodrigo Silva De Carvalho:** Exato.

**Erica De Goes Stols:** E aí, pessoal,

**Elisa Basbaum De Souza Vieira:** Boa tarde.

**Rafael Macedo:** Boa tarde,

**Ana Lucia:** Olá,

**Rodrigo Silva De Carvalho:** Boa tarde,

**Ana Lucia:** tudo bom,

**Erica De Goes Stols:** tudo bom? Tudo bem? Muito bom. E aí, como estamos? Temos vários projetos juntos, hein? Andando. Tem bastante coisa acontecendo, hein? Carinha da Nalu, tá animado?

**Ana Lucia:** um tantinho.

**Erica De Goes Stols:** Fim de Naqu.

**Ana Lucia:** Opa. Todo final de ano eu gosto de me iludir, falar assim: "Não, vai entrar dezembro, vamos tirar um pouco pé do acelerador e tal". Não, nãoista.

**Erica De Goes Stols:** Mas janeiro normalmente dá, vai.

  
  

### **00:05:14**

  

**Erica De Goes Stols:** Janeiro às vezes dá uma melhorada. Não.

**Ana Lucia:** Não, o primeiro ano que eu entrei na Creditas, eu entrei em agosto de 21. Era dia 31 de dezembro. Eu tava no Mercado do Peixe comprando um salmão pra noite para fazer e no telefone com o time porque foi a virada do IOF no governo do Bolsonaro que mudou o cálculo e não sei o quê.

**Elisa Basbaum De Souza Vieira:** Meu Deus.

**Ana Lucia:** Tinha que virar na no dia 31 ali, ó.

**Erica De Goes Stols:** Ea

**Ana Lucia:** Eu lá na fila do salmão e fala do culti.

**Erica De Goes Stols:** maravilha.

**Elisa Basbaum De Souza Vieira:** É que eu aprendi a nunca falar que o ano que vem vai ser mais calmo,

**Erica De Goes Stols:** Não fale bate na madeira.

**Elisa Basbaum De Souza Vieira:** porque É,

**Erica De Goes Stols:** Tipo, bate na madeira. Torce,

**Elisa Basbaum De Souza Vieira:** eu falei isso no passado,

**Erica De Goes Stols:** mas não fala não,

**Elisa Basbaum De Souza Vieira:** né?

**Erica De Goes Stols:** gente. Mas vai,

  
  

### **00:06:04**

  

**Ana Lucia:** Mas vai dar bom, vai dar bom.

**Erica De Goes Stols:** vai tá bom,

**Ana Lucia:** Uma hora a gente vai saindo do outro lado.

**Erica De Goes Stols:** mas tá bom. Ó,

**Ana Lucia:** Vida sem emoção também não é muito legal.

**Erica De Goes Stols:** deixa que graça.

**Ana Lucia:** M.

**Erica De Goes Stols:** Exato. Eh, bom, contem aí do lado de vocês, depois eu vou puxando aqui e atualizo vocês também sobre as conversas com polígono do lado negocial e e outras coisas rolando por aqui para vocês terem só no radar,

**Elisa Basbaum De Souza Vieira:** Ó lá,

**Erica De Goes Stols:** tá bom?

**Elisa Basbaum De Souza Vieira:** ó. Tem até um slide da polígono que a gente conversou ontem. Aí eu acho que até você vai conseguir ajudar a gente.

**Erica De Goes Stols:** Boa.

**Elisa Basbaum De Souza Vieira:** Eh, então sobre agenda, a gente vai passar pelo roadmap, aí o ponto da polígono, trazer alguns resultados de canastra e um pouco de update de como a gente tá com as banguelas.

  
  

### **00:06:46**

  

**Elisa Basbaum De Souza Vieira:** Eh, falando de roadmap, então no geral aqui tá separado entre otimização de sessão, fing bank, mas hoje tá junto, né, o o time de otimização de sessão, a gente juntou os dois no mesmo contexto, os Wordmaps, né, mas a gente entregou, então, em outubro eh todos os rollouts com a canastra de todos os fundos e a gente segue agora fazendo algumas melhorias nos fluxos, nas coisas que a gente tá entendendo que a gente pode melhorar, coisas que, enfim, a gente não tinha tinha identificado antes e semana que vem ali, começo de dezembro a gente já começa com a polígono. Aí aqui eu trouxe já o ponto, depois eu falo mais para frente um pouco sobre esse ponto do KINAB, eh, pra gente viabilizar a data ali do dia 18/12 para botar a polígono no ar,

**Erica De Goes Stols:** Угуm.

**Elisa Basbaum De Souza Vieira:** tá? Eh, mas a gente já tá fazendo toda o discovery, toda a parte de entendimento de como funciona a polígono, eh toda parte pelas APIs, documentação e tudo mais.

  
  

### **00:07:44**

  

**Elisa Basbaum De Souza Vieira:** E a ideia é a gente, independente de que na ou não, a gente seguir paralelo com a API e entregar tudo igual a gente fez com a canasta. E aí escorrega ali para um pouco do começo de 2027 as partes finais dessa automação

**Erica De Goes Stols:** Угуm.

**Elisa Basbaum De Souza Vieira:** com a polígono. Então a parte de retomada, algumas outras partes elas ficariam para o começo de 2027. Eh, e aí evolução de funding no geral, então a gente evoluí a central de movimentações para outros fundos, a parte de voltar a falar sobre o discovery do SAS ali para pra FCE, que era parte do bank e as coisas que eram de fincore que foram para esse roadmap também que é são aqueles pontos do bbank, então restruturação de saldo remanescente, dados históricos da sessão, a calculadora de services pontos ficariam ali em 2027. Fala aí, Угу.

**Ana Lucia:** Só se você me permitir complementar, Lisa, a gente vê como muito relevante, Érica, a gente manter uma frente de plataforma de funding no ano que vem.

  
  

### **00:08:47**

  

**Erica De Goes Stols:** Sì.

**Ana Lucia:** a gente entende que a gente começou a fazer uma plataforma, a gente ainda não tem a plataforma de funding. Então tem coisas como conciliação que tá em servic é uma invasão até de domínio, acoplamento. É servicing,

**Erica De Goes Stols:** Так.

**Ana Lucia:** a gente tem um um uma linguagem ali que é o rub que é defasado de mercado, etc. Então a gente tem vários projetos mexendo e muitas coisas que estão em subscreem que a gente tá removendo de lá porque não faz

**Erica De Goes Stols:** Угуm.

**Ana Lucia:** sentido. Então, a ideia é que a gente tire conciliação de lá e traga pr pra plataforma de funding o ano que vem também. e que realmente qualquer coisa relacionada a funding, essa plataforma atenda e que a gente evolua ela, que ela ainda nasceu num contexto mais tradicional, que ela vai evoluindo para um contexto mais agêntico,

**Erica De Goes Stols:** Угуm.

**Ana Lucia:** tanto na formação dos lotes quanto na questão de repente das regras da elegibilidade. A gente vem se provocando, por exemplo, gente, tem um documento que descreve as regras, aí a pessoa tem que entrar no sistema e cadastrar.

  
  

### **00:09:48**

  

**Ana Lucia:** é melhor do que não ter o sistema para cadastrar e ficar dependendo do time, mas a gente poderia ler aquilo, o documento e já pré-cadastrar as regras, algumas coisas. Então, a Elisa montou até um material aí que se em algum momento de defesa, de priorização pro ano que vem a gente tiver que explicar, a gente tem que ter uma frente importante de plataforma de funding que precisa seguir, tá? Yeah.

**Erica De Goes Stols:** Eh,

**Elisa Basbaum De Souza Vieira:** É,

**Erica De Goes Stols:** só pode falar.

**Elisa Basbaum De Souza Vieira:** pode falar. Ah, não, eu falar que eu já que eu tinha esse slide, mas o meu Cláudio ele arrancou do do da parte da agenda, por isso que não passamos. Mas a gente pode falar já também.

**Erica De Goes Stols:** Eu quero quero ouvir vocês e só para ficar no radar, já está acontecendo essa discussão e já está na minha prioridade número um a plataforma de que que a gente tá chamando de plataforma de investimentos, né? Então, tipo, e aí eu diria até que eu não tive essa conversa com vocês, não sei se o Margulha já teve, mas a ideia é pensar realmente como na arquitetura completa dessa plataforma.

  
  

### **00:10:42**

  

**Erica De Goes Stols:** E aí é o que vocês falaram, uma partezinha talvez a gente já esteja atacando, mas tem coisas que vão ficar plugadas ou que tem que ser pensadas já com a visão do todo, né, com como uma gestão integrada de tudo aquilo que são fundos, parceiros, banco e como a gente faz a gestão de de portfólio interna, basicamente, né, e onde que tá cada pecinha. Então, super alinhados já tá no radar. Mas me ajuda assim, se vocês tiverem argumentos, defesas, até onde eu vi eh, no nos times de produtos e tecnologia, isso apareceu já não sei se todas as linhas que estão programadas dentro do que a gente já mapeou da arquitetura, mas eu vi várias que t a ver com isso, como tier one, mas para mim não tá muito claro, eu não sei o quanto que vocês participam dessa discussão junto com o time de produtos ali, com Masuchi, etc. Mas dando aqui um highlights, por exemplo, para mim, quando você olha a maneira como a primeira versão dessa discussão circulou, capacity versus o capacity usado nas coisas que estão priorizadas antes disso, não sobra capacity, mesmo chamando de tier one aqui.

  
  

### **00:11:55**

  

**Erica De Goes Stols:** Então eu não sei quanto dessa discussão de repente é para ser feita depois ou não foi feita ainda ou enfim, tem tem que pensar e discutir com com as outras frentes envolvidas, mas para mim tá muito clara a importância. Esse aqui é o é o cor do ano que vem. Eu concordo com vocês.

**Ana Lucia:** A gente ainda não chegou nessa parte de capaste, teve um trabalho em Prodtec de levantar iniciativas e acho que teve uma frente que conversou com vocês, né, Érica, com executivos e etc para entender algumas coisas. Pelo que eu tava entendendo ali com aukul que Pipmi tá meio que consolidando essas coisas. E aí o segundo passo vai ser a gente entender como a gente distribui head counts para atender, tá? M.

**Erica De Goes Stols:** Acho que vai ter um passo intermediário. Teve umas primeiras conversas, mas elas foram foram preliminares e superficiais. Então, o arquivo que foi gerado com base nisso, ele tinha muita muitos gaps. Então, a leitura nossa foi que, putz, não não reflete as conversas.

  
  

### **00:12:56**

  

**Erica De Goes Stols:** Eh, então tem tem um trabalho ainda sendo feito nesse sentido para que a discussão inicial de priorização realmente reflita as conversas. Eu acho que essa história de capacity no bom, eu imaginava que já tinha sido discutido porque ela é importante na hora de você dizer quanto que você consegue fazer, né? Então fazer essa conversa de priorizar,

**Ana Lucia:** Não,

**Erica De Goes Stols:** escolher os tiars.

**Ana Lucia:** não falamos ainda de pessoas,

**Erica De Goes Stols:** Thank you.

**Ana Lucia:** não chegamos nessa conta,

**Erica De Goes Stols:** Tá bom.

**Ana Lucia:** tá?

**Erica De Goes Stols:** É pessoas e agentes, gente, vamos ter um exército de agentes aqui ajudando nós. Vai ter. Vocês vão ser ajudados por milhares de agentes. Eu sei. Ajuda, mas não resolve. Eu tô ciente. Fica tranquila.

**Ana Lucia:** Mas se eu for tendo mais novidades ou até se eu precisar um pouco do seu input para algumas coisas,

**Erica De Goes Stols:** Tá,

**Ana Lucia:** eu te pingo, tá, Érica?

  
  

### **00:13:40**

  

**Erica De Goes Stols:** por favor, vamos falando.

**Ana Lucia:** Yeah.

**Erica De Goes Stols:** Sim, acho que é importante ficarmos aí bem próximos.

**Elisa Basbaum De Souza Vieira:** Á, então, já que a gente falou desse ponto, já vou falar desse slide aqui. Eh, aqui é a visão do que a gente já fez e onde a gente gostaria de chegar.

**Erica De Goes Stols:** Угу.

**Elisa Basbaum De Souza Vieira:** E aí 2027, como essa plataforma que a Nalu falou, então hoje a gente já fez, né, a parte de legibilidade configurável, então a gente já começou a tirar regras dos do código, trazendo para uma tela para dar autonomia para operação. A canastra pela PI, eu acho que foi assim o maior gol que a gente teve ali para mais poerto desse também. Então, a gente criou a central de movimentações, já começa a fazer essa comunicação entre o fundo e acredita,

**Erica De Goes Stols:** Угу.

**Elisa Basbaum De Souza Vieira:** já controla esse envio de informações e a gente já começou um pouquinho essa parte. E aí para 2027 o que que a gente tem em mente aqui?

  
  

### **00:14:31**

  

**Elisa Basbaum De Souza Vieira:** Começar a colocar IA. Então, a gente a IA começar a recomendar os lotes da sessão até montar esses lotes, investigar as divergências. Então, por que que aquele contrato não cedeu? Qual que é o problema? Por que que ele não foi? e já talvez corrigir o problema também.

**Erica De Goes Stols:** Угу.

**Elisa Basbaum De Souza Vieira:** A gente criar um MCP de funding, então para as automações, tanto do time de funding OPS quanto BP. E aí facilita qualquer tipo de automação que queiram fazer, invés de conectar com uma API, conecta na SNCP. E aí a gente cria mais autonomia pro time de fundinha, menos no operacional e eles só tratarem as divergências. E a ideia aqui é que ele seja agnóstico a qualquer tipo de arquivo ou comunicação. Então uma das coisas que a gente tá pensando é como a gente faz o KINAB funcionar da mesma forma da API.

  
  

### **00:15:16**

  

**Elisa Basbaum De Souza Vieira:** Por exemplo, se o fundo não tiver um KINAB, não tiver API, como que a gente faz esse controle pela central de movimentações? Também pelo KINAB? Isso foi a provocação até que o Rafa trouxe,

**Erica De Goes Stols:** Так.

**Elisa Basbaum De Souza Vieira:** que eu acho que super faz sentido, porque aí a gente começa um fundo novo, a gente tem menos trabalho, mas também funciona, a gente tem a conciliação cada vez melhor entre o fundo e acreditas.

**Erica De Goes Stols:** Uma

**Elisa Basbaum De Souza Vieira:** E aí aqui da oportunidade é esses 21 FTE de esforço evitável entre esses analistas que hoje foi levantado ali pelo time de BP, esse capacity, tá? Então essa é a visão. Eu mandei um material para Nalu, inclusive que tem duas páginas falando sobre isso aqui, que aí eu acho que pode ajudar também. Aí voltando aqui, vai falar,

**Erica De Goes Stols:** uma só para deixar aqui no radar. Eu gostei, depois compartilhei esse slide comigo.

  
  

### **00:16:02**

  

**Elisa Basbaum De Souza Vieira:** tá bom?

**Erica De Goes Stols:** Mas o uma coisa que eu não gostaria de perder de vista e eu sei que ele não tá no imediato, tá? não é o ganho imediato, mas eu acho que é muito importante a gente pelo menos fazer alguma sessão em que a gente pense arquitetura como um todo, imaginando o que que a gente quer, até sem pensar as pecinhas, o trabalho que cada pecinha vai dar, tal, mas antes de mais nada, pensar o todo que a gente quer e aí relembrar aquelas coisas que a gente falou lá atrás, pô, qual que é o objetivo? Tipo moon shot, sessões contínuas. Originei, cedi no segundo seguinte, dali pro fundo, do outro fundo pro outro fundo. Tô fazendo isso 24 horas por dia, o Pix tá entrando, ninguém tá vendo e tá fazendo nada. Então, um shot, né? Difícil, sabemos que não é imediato e tal, mas o que tipo de desenho viabilizaria isso? O desenho que a gente tá se propondo a fazer, seria um desenho que isso um dia é viável ou a gente tá indo para um outro lado?

  
  

### **00:17:00**

  

**Erica De Goes Stols:** Então, mais pra gente ter isso no radar, eh, pensando os grandes, eh, as grandes disrupções, né? Como é que a gente se disrupta para caramba no futuro, a gente tem que tá aí pro lado certo.

**Elisa Basbaum De Souza Vieira:** Угуm.

**Erica De Goes Stols:** Mas eu gosto aqui do esse esses são objetivos importantes, com certeza. Só vamos ver se a gente tá abarcando aí o o distante. Vocês concordam comigo?

**Ana Lucia:** Sim, acho que mais paraa frente a gente pode marcar uma sessão, né, no Inversion e etc para quando a gente tiver um pouco mais perto desse tema

**Erica De Goes Stols:** Uhum.

**Ana Lucia:** para aterrizar.

**Erica De Goes Stols:** Acho que é uma boa até no bom próximo inerson é o último desse ano e é o último por um tempo,

**Ana Lucia:** É verdade,

**Erica De Goes Stols:** né?

**Ana Lucia:** né?

**Erica De Goes Stols:** Se quiser, eu acho super legal. Vamos, vamos fazer ali com uma lolzinha, tal, fazer um brainstorm,

**Ana Lucia:** Uhum.

**Erica De Goes Stols:** meia hora de brainstorm ou 40 minutos de brainstorm.

  
  

### **00:17:51**

  

**Ana Lucia:** Uhum.

**Erica De Goes Stols:** Eh, é isso.

**Ana Lucia:** Tá bom, a gente puxa.

**Elisa Basbaum De Souza Vieira:** Eh, aí É, aí aqui voltando então pra polígono, eu tava passando no roadmap, acho que sobre a polígono, a gente conversou com eles ontem eh sobre a história de botar o kinab pra gente conseguir antecipar e não depender da PI 100% para botar a operação no ar. E aí o ponto que eles trouxeram eh aqui tem dois cenários porque eles não trouxeram a resposta final à gente, pra gente ainda, pra gente falar qual dos dois cenários que vai realmente acontecer. Eles ficaram de responder até hoje, final do dia pra gente conseguir saber para onde que a gente vai aqui, tá?

**Erica De Goes Stols:** Certo.

**Elisa Basbaum De Souza Vieira:** Mas aí eu tô trazendo os dois só para você visibilidade de onde a gente pode estar. O cenário A que é o mais favorável que é exatamente um kinab igual a gente manda para Decoval. Então é o mesmo modelo, é o mesmo, tudo igual, seria um bucket.

  
  

### **00:18:46**

  

**Elisa Basbaum De Souza Vieira:** Esse aqui é simples da gente colocar no ar. O único ponto que eles ficaram de trazer é qual campo talvez a gente tivesse que adicionar no Kinab que já existe, mas pelo que trouxeram ontem, talvez fosse mais uma informação só. Eh, e aí esse é 100% mais favorável, porque a gente já tá acostumado a fazer e a gente já tem o modelo do KNAB, tudo em paz.

**Erica De Goes Stols:** Tá bom.

**Elisa Basbaum De Souza Vieira:** O cenário B ele já complica um pouco mais porque eles trouxeram talvez a necessidade da gente chamar a PI deles para validar a elegibilidade. Então antes da gente mandar o KNAB, a gente chama essa PI, valida elegibilidade, eles dão esse OK, a gente manda o KINAB da Decoval.

**Erica De Goes Stols:** Nossa, mas como é que eles vão validar a elegibilidade? É, porque assim, tem dois tipos de critério. Eu não sei como é que isso é exatamente feito hoje, mas você tem eh condições de exceção e critério de elegibilidade.

  
  

### **00:19:33**

  

**Erica De Goes Stols:** Legalmente falando dentro do regulamento, eles são funções de personas diferentes, né? Então, condições de sessão a gente declara, então ele não tem que revisar. Ele até pode, mas ele não precisa. A gente tá declarando, então declarou, entrou. E tem os critérios de elegibilidade, que eles são uma responsabilidade do gestor. Em alguns casos, o gestor até subcontrata alguém por causa do sistema para verificar para ele e tal,

**Elisa Basbaum De Souza Vieira:** Eu

**Erica De Goes Stols:** mas é, ele tem mesmo responsabilidade legal. Então aqui o que vocês estão chamando de critério de elegibilidade é realmente só o critério de elegibilidade ou é tudo?

**Elisa Basbaum De Souza Vieira:** não sei dizer, eles trouxeram ontem a questão comercial dessa delegibilidade. Então, o que o Igor falou pra gente ontem é talvez não dê para fazer essa etapa, o cenário A, porque talvez eu precise de alguns campos que só vão conseguir mandar pela PI para essa elegibilidade e ele disse que era alguma coisa comercial.

  
  

### **00:20:28**

  

**Elisa Basbaum De Souza Vieira:** E aí isso que ele ficou de ver pra gente.

**Erica De Goes Stols:** comercial

**Elisa Basbaum De Souza Vieira:** O que eu pedi para ele também era quais são esses campos, porque por que que aumenta o esforço pra gente aqui, dependendo de quais forem esses campos, tem muitas informações que eles pedem na na API que a gente tem na Creditas, mas não em funding. Então a gente tem espalhado pela Creditas. Então, a gente teria que fazer o caminho até chegar em funding. E aí, dependendo do dado, pode ser que essa fique maior o desenvolvimento. Então,

**Erica De Goes Stols:** Tá.

**Elisa Basbaum De Souza Vieira:** é mais isso que tá dependendo, tá? Tá.

**Erica De Goes Stols:** que eu eu vou deixar vocês super livres para Me puxa, não fica com medo de me incomodar, me puxa qualquer dúvida que vocês tenham. Por quê? Porque como esse é um player novo e eles ainda tão em negociações com a gente,

  
  

### **00:21:08**

  

**Elisa Basbaum De Souza Vieira:** Угуm.

**Erica De Goes Stols:** então não tá assinado ainda, tá? Tipo, estamos ali na boca do gol, a gente quer fazer liquidação esse ano, mas a gente inclusive acabou de pôr um calorzinho neles agora, porque a gente trouxe um competidor pra mesa só para ver se eles aceleram logo para assinar, porque eles resolveram perguntar algumas outras coisas, mas fica tranquilo que o o competidor é de dentro de casa, então se o competidor ganhar, vocês estão cobertos já, não é um terceiro gestor.

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Erica De Goes Stols:** Anyway, eh eles tem conversas em esferas diferentes. na esfera negocial,

**Elisa Basbaum De Souza Vieira:** Угуm.

**Erica De Goes Stols:** que eu tô entendendo que é o que ele te falou de comercial, a gente teve um último papo na quinta-feira, agora logo antes do feriado, em que basicamente tudo o que eles tinham pedido, a gente combinou raquetar assim, então eu tô tô resumindo muito a história, tá?

**Elisa Basbaum De Souza Vieira:** Угу.

**Erica De Goes Stols:** Mas eles tinham pedido 1.ão 55.000 coisas para serem enviadas junto com a sessão.

  
  

### **00:22:08**

  

**Erica De Goes Stols:** Eu lembro que o Rafa falou, tava desesperado, coitado, tava quase com cabelos brancos novos. Eh, o negociado foi, galera, não conseguimos, a gente vai mandar para até mandei, é o que eu mandei para você na que é a gente vai mandar para vocês a CCB, que é o documento comprobatório mais importante, e a gente pode tentar dar um jeito de colocar esse e esse código que tem a ver com a garantia, que realmente são eh pontos de formalização muito importantes paraa validade do crédito. O resto, uma vez por trimestre vocês vão bater pra gente, vão pedir pra gente no formato de auditoria, é amostral do lastro, você vai escolher um bloco X de ativos e e vai me pedir e eu te faço um pacotão e mando. Então, ficou combinado isso. Dado isso, não deveria ter mais nada de comercial, negocial, que já não existe no Auto 12, porque todos os critérios de elegibilidade são idênticos, eles são os mesmos, não tem mais nada que não é batido. Então, a diferença que eu vejo são esses dois blocos que eu te falei.

  
  

### **00:23:07**

  

**Erica De Goes Stols:** que é condição de sessão, que é só acreditas que precisa testar. Se ele quiser, se ele tiver querendo bater também, de repente o da não bate, não sei, pode ser alguma coisa assim. Eh, mas ele não deveria precisar, ele pode querer, mas ele não precisa.

**Elisa Basbaum De Souza Vieira:** Так.

**Erica De Goes Stols:** A outra é critérios de elegibilidade. Esse ele precisa. E aí eu não sei como Angar ou Decoval faz hoje. Deveria ser angá, porque é uma responsabilidade legal do gestor, tá? eh, Angal, Canastra, enfim, é sempre o gestor, mas eu sei que, por exemplo, a Canastra, não, a Angá no Auto 10 subcontrata a Limine ou era Canastra, não lembro, para verificar os critérios de elegibilidade. Eu não lembro exatamente como que é o esquema, mas eu sei que eles têm lá um uma subcontratação. Nos outros fundos que é angar com Dico, eu acho que já não tem isso, é angar mesmo que valida os critérios de elegibilidade.

  
  

### **00:24:00**

  

**Elisa Basbaum De Souza Vieira:** Угуm.

**Erica De Goes Stols:** Eh, Rafa, você tá com mãozinha levantada há um tempo, quer complementar alguma coisa?

**Rafael Macedo:** É exatamente isso que eu ia falar. Queria perguntar qual que é a diferença do processo que a gente já tem comar,

**Erica De Goes Stols:** Então,

**Rafael Macedo:** porque a gente já manda para ele os critérios,

**Erica De Goes Stols:** eu não sei qual que é.

**Rafael Macedo:** ele já validam e mandam o que ali pro daoval.

**Erica De Goes Stols:** Eles deveriam conseguir bater. Os critérios de elegibilidade são muito básicos, gente. Então, são coisas que ele deveria conseguir bater com a CCB em mãos e com os dados que vão no Kinab. Por isso que eu tô falando, eu não sei o que mais que ele quer ou se ele tá querendo bater outras coisas que não são critérios e ele tá chamando de critérios.

**Elisa Basbaum De Souza Vieira:** É, talvez seja esse segundo,

**Erica De Goes Stols:** Eu sei.

**Elisa Basbaum De Souza Vieira:** porque assim, quando a gente olhou a PI tinha muito campo e aí desses muito Campos.

  
  

### **00:24:42**

  

**Elisa Basbaum De Souza Vieira:** Grande parte a gente tem, mas tem uma parte que a gente não tem ainda que a gente construir.

**Erica De Goes Stols:** Mas me dá um exemplo de campo, porque pode ser que já tenha sido isso que a gente já resolveu colocar no amostral e o cara tá falando disso de novo porque tá perdido, porque ele tava nessa conversa de quinta, entendeu?

**Elisa Basbaum De Souza Vieira:** Agora de cabeça eu não tenho certeza, mas eram outros que não eram aqueles que você mandou na mensagem, tá? eram era informações do cliente, informações, tipo, teve um, exemplo,

**Erica De Goes Stols:** Lerite,

**Elisa Basbaum De Souza Vieira:** olerite,

**Erica De Goes Stols:** por exemplo, tá bom.

**Elisa Basbaum De Souza Vieira:** teve um

**Erica De Goes Stols:** Então é isso.

**Rafael Macedo:** Uhum.

**Erica De Goes Stols:** Então é exatamente o que eu te falei. Já raquetamos, não vamos mandar.

**Elisa Basbaum De Souza Vieira:** Ah,

**Erica De Goes Stols:** Será por auditoria trimestral de lastro?

**Elisa Basbaum De Souza Vieira:** ah, e o tipo da renda,

**Rafael Macedo:** É aquele ponto são aqueles pontos que a gente conversou ali.

  
  

### **00:25:14**

  

**Elisa Basbaum De Souza Vieira:** por exemplo. Hum.

**Rafael Macedo:** Não são critérios de elegibilidade, aquelas informações,

**Erica De Goes Stols:** Exatamente.

**Rafael Macedo:** viu? Não precisa.

**Erica De Goes Stols:** Cara até pode querer receber,

**Elisa Basbaum De Souza Vieira:** Tá.

**Erica De Goes Stols:** ele não tem a obrigação de receber como critério de elegibilidade. Eles estão pedindo mais do que necessário e a gente já combinou que as documentações vão ser por lastro depois, tá? Então, se na PI for fácil colocar, beleza, mas se for muito difícil vocês podem reclamar e daí me fala,

**Elisa Basbaum De Souza Vieira:** Ah,

**Erica De Goes Stols:** a gente entra juntos. Mas não deveria ser

**Rafael Macedo:** Um dos exemplos era que eles estavam pedindo pra gente informar, ah, é olerite, é renda presumida, são campos que não precisam.

**Elisa Basbaum De Souza Vieira:** dados bancários. Esse dados das bancários eu consegui que eles tirassem. Ontem eu quei eles,

**Erica De Goes Stols:** lá.

**Elisa Basbaum De Souza Vieira:** é verdade, não precisa.

  
  

### **00:25:54**

  

**Elisa Basbaum De Souza Vieira:** Aí,

**Erica De Goes Stols:** Oerite também não. A gente falou explicitamente da intranscrição da conversa e o Igor estava na conversa e o chefe do Igor também. Eh, e o, aliás, você tava, né, Rafa?

**Rafael Macedo:** Tava, tava.

**Erica De Goes Stols:** A gente falou abertamente de olerite ali,

**Rafael Macedo:** Tá aqui. Uhum.

**Erica De Goes Stols:** olerite e qualquer documento complementar. Os únicos documentos que ficou, como vocês podem citar isso, falou: "Ó, negocialmente já foi fechado que não vai ser enviado nada além dos documentos comprobatórios durante a sessão." O que que é documento comprobatório? CCB só.

**Elisa Basbaum De Souza Vieira:** Tá.

**Erica De Goes Stols:** Tá? E a gente combinou de mandar os códigos. Esse eu preciso dar um jeito de mandar os códigos lá de que que era mesmo na registro do Detrã.

**Rafael Macedo:** Getrã gravando.

**Elisa Basbaum De Souza Vieira:** E o e o Gravame?

**Erica De Goes Stols:** Código da ligação, né?

**Rafael Macedo:** M.

**Rodrigo Silva De Carvalho:** gravando, né?

  
  

### **00:26:35**

  

**Erica De Goes Stols:** e o gravando.

**Elisa Basbaum De Souza Vieira:** Tá,

**Rodrigo Silva De Carvalho:** Uhum.

**Erica De Goes Stols:** Esses dois a gente precisa dar um jeito de conseguir mandar e eu entendo o pedido porque eles precisam realmente atestar que é um crédito que tem garantia. Esse é o jeito que eles vão fazer isso.

**Elisa Basbaum De Souza Vieira:** tá.

**Erica De Goes Stols:** O resto vocês podem raquetar. Éca pode meu nome. Inclusive lá Érica falou que já foi fechada a negociação e que isso só entra na auditoria trimestral.

**Elisa Basbaum De Souza Vieira:** Так.

**Rodrigo Silva De Carvalho:** Acho que o que eu ia comentar só é que essa informação é extremamente importante. Porque aí o tom muda agora nas conversas, acho que vai nos ajudar.

**Elisa Basbaum De Souza Vieira:** Угу.

**Rodrigo Silva De Carvalho:** E aquele pud de informações que eles pedem a mais, aquilo de alguma maneira tira algum trabalho operacional nosso aqui ou

**Erica De Goes Stols:** Como assim?

**Rodrigo Silva De Carvalho:** não?

**Erica De Goes Stols:** Em que sentido?

**Rodrigo Silva De Carvalho:** De repente o fato deles já terem alguma dessas informações, a gente tira um step nosso aqui que antecede algão ou qualquer coisa parecida.

  
  

### **00:27:22**

  

**Rodrigo Silva De Carvalho:** Nada.

**Erica De Goes Stols:** Eles só querem, eles têm o direito, tá? Eles são gestores e o fundo oficialmente é o dono desses créditos. A gente se acha dono, mas a gente não é dono. Os créditos são deles.

**Rodrigo Silva De Carvalho:** Sì.

**Erica De Goes Stols:** Então, na figura de gestor, ele pode te pedir qualquer informação sobre o crédito ou o que permeia a validade, a possibilidade de cobrar, a se você originou direito ou não. Então, isso tudo pode ser solicitado. Aí vem daí esses pedidos de olerite, do que que o cara trabalha.

**Rodrigo Silva De Carvalho:** M.

**Erica De Goes Stols:** Quero ver se você verificou, você fez a sua análise de crédito direito. Pá, pá, pá, pá, pá. São coisas que ele pode pedir. Normalmente os gestores não pedem porque eles têm bom senso. Esse cara, ele tá meio exagerando. Eu já dei uma borraquetada no Igor. Ele ficou bravo comigo no começo, mas faz parte da vida.

  
  

### **00:28:06**

  

**Erica De Goes Stols:** As pessoas sofrem um pouco quando elas não tem o que elas querem, mas não dá para ter tudo nessa vida. Então eu não tenho problema de vocês serem um pouco mais firmes, de que cara, olha, a gente entende que é um direito de vocês pedir, mas a gente também sabe que não é uma obrigação enviar no processo de sessão e vocês já acordaram entre as partes negocialmente que estamos OK de mandar e que vai ser por auditoria trimestral de lastro. Então não vai ser na PI, vai ser no bucket, sei lá.

**Rodrigo Silva De Carvalho:** E podemos combinar que esse processo auditório no futuro pode ser automatizado também. Não precisa necessariamente ser agora, mas pode ser feito.

**Erica De Goes Stols:** É isso. A ideia é eles vão fazer um pedido. Aí quando é auditoria, normalmente é amostral. Eles vão falar: "Ó, os últimos o que você me cedeu nos últimos 3 meses, 50% disso eu quero esse, esse, esse, esse documento." Aí vai vir uma batelada de pedido,

  
  

### **00:28:54**

  

**Erica De Goes Stols:** vai vir uma pancada.

**Rodrigo Silva De Carvalho:** Mhm.

**Erica De Goes Stols:** Conhecendo esses caras vai vir, vai vir pedido de muita coisa. A gente entrega em até x dias. A gente tá colocando um prazo que eu não lembro qual que é, mas depois a gente checa. Normalmente a gente põe pelo menos 10 dias úteis. Eu vou colocar um pouco mais aqui. Se der dado dado o escopo do pedido, que eu acho que vai ser grande. E aí você entrega. Se tiver muita discrepância, nós teremos um problema. Então aqui a gente vai vai começar a correr atrás do rabo. Por quê? Não achar documento. O documento tiver c\*\*\*\*\*, tiver errado, eles têm direito. Aí eles vão subindo até a totalidade de tudo que foi cedido. Quanto mais erro tiver, a gente vai ter que recomprar. Aí, ó, impacto de capital na veia.

  
  

### **00:29:32**

  

**Erica De Goes Stols:** faltar um documento que é crucial, crítico, eles podem falar: "Não, não tá formalizado direito". Ou não, não corresponde a qualidade do crédito que eu considero cobrável. X, vou pegar um exemplo. Algum cara que tá inadimplente, eh, e de repente você não tem a o RG do cara, nem o lerite parece que você não fez análise de crédito, vai dar briga, entendeu?

**Rodrigo Silva De Carvalho:** Sim.

**Erica De Goes Stols:** Eh, coisas desse tipo. Que sim,

**Elisa Basbaum De Souza Vieira:** Угу.

**Erica De Goes Stols:** quando eu falo ler pode ser o presumido também, mas tipo se você não tiver os subsídios para mostrar o papel de originador de crédito bem cumprido

**Rodrigo Silva De Carvalho:** Uhum.

**Erica De Goes Stols:** dentro do âmbito do contexto, eu acho que pode no mínimo da briga e com certeza ter um pedido de conta.

**Rodrigo Silva De Carvalho:** Tá bom.

**Erica De Goes Stols:** No.

**Ana Lucia:** É, eu só ia falar que eu acho que vale aí, Elisa e Rodrigo, vocês compilarem o que que são esses dados que estão sendo solicitados e que a gente não tem fácil e socializar nesse canal que eu mandei que estamos todos nós lá, a Érica, Rafa, etc.

  
  

### **00:30:32**

  

**Ana Lucia:** Daí, se a gente precisar dar um double check com todo mundo antes de falar com eles, a gente dá. E pronto.

**Erica De Goes Stols:** É isso. E aí me ajuda também, por exemplo, isso que eu falei, 10 dias úteis é o tempo típico nos documentos que a gente tem, por exemplo, do FIDICEC, eu lembro que é isso, auditoria trimestral de lastro. A partir do momento que o que o gestor pede, ele pode pedir em outros momentos também, tá? Mas a gente combinando que é na trimestral, é onde ele vai pedir pacotão. 10 dias úteis deveria ser o suficiente. Se vocês acharem que, putz, não, pela nossa arquita, eu preciso de 15 dias úteis, vocês me falam. Mas 10 dias úteis vai ser o precedente que eu consigo usar mais fácil. Eh, ou se tiver um desses documentos da lista que, tipo, cara, inferno na terra consegui. Vou dar um exemplo. Acho que tinha escrito lá duas coisas que foi você, Rafa, que falou que era difícil.

  
  

### **00:31:20**

  

**Erica De Goes Stols:** Uma era, não sei se é o olerite ou a renda presumida mesmo, que a gente falou assim: "Pô, o olerite o cliente até que manda, mas e aí a renda presumida? Se aparecer uma tela, eu tenho que tirar foto da tela. Como que guarda? Tá guardado? Eu não sei, eu não tenho a menor ideia de se o time de crédito guarda isso como um documento. A gente vai precisar estabelecer um processo para guardar, sabendo que outros gestores também podem pedir. Só nunca pediram, mas tá escrito no regulamento, tá? Infelizmente isso é algo que eles podem também. Eh, desde os antigos, inclusive. O qual que era a outra coisa que vocês tinham falado? Me lembra, Rafa, tinha algum outro que você falou: "Putz, esse aqui ninguém guarda, vai ter que tirar foto de tela". Ah,

**Rafael Macedo:** Lauro da vistoria também que tem cliente a

**Erica De Goes Stols:** tá.

  
  

### **00:32:06**

  

**Erica De Goes Stols:** Mas aí a gente,

**Rafael Macedo:** gente

**Erica De Goes Stols:** como que a gente exenta? Então tem que tem que ficar claro. Laudo de vistoria é do veículo, né?

**Rafael Macedo:** do

**Erica De Goes Stols:** Tá claro isso na política de crédito que a gente tem caso de zentos.

**Rafael Macedo:** tem.

**Erica De Goes Stols:** Tem tem que tá.

**Rafael Macedo:** Agora, como comprovar que esse foi exemplo?

**Erica De Goes Stols:** E se não então a ver.

**Ana Lucia:** é que a política decidiu que ele é isento. Acho que esse é o ponto da Érica.

**Erica De Goes Stols:** Exato. Eu tenho que mostrar.

**Ana Lucia:** A gente tem que conseguir pelo output da política mostrar que a gente calculou uma isenção.

**Erica De Goes Stols:** É,

**Rodrigo Silva De Carvalho:** É,

**Erica De Goes Stols:** exatamente.

**Rodrigo Silva De Carvalho:** talvez o PDF que o próprio cri disponibiliza, se não tiver nenhum dado sensível, seja uma o item comprobatório. Sì.

**Erica De Goes Stols:** Entendeu? E aí é isso.

  
  

### **00:32:43**

  

**Erica De Goes Stols:** Então, a gente pensem olhando para aquela lista onde a gente pode ter esse tipo de problema pra gente já se preparar e combinar os caminhos aí. Eh, acho que é um bom exercício até pensando que, pô, angar nunca pediu, mas um dia poderia pedir. Então, a gente já pelo menos tem tudo dentro de casa, organizar. para para esses casos e me avisem qualquer um que seja impossível. Aí a gente vê o que faz.

**Elisa Basbaum De Souza Vieira:** Tá, eu vou pegar então os dados do Knab da Decoval, a gente compara com a PI, depois eu mando ali no canal pra gente alinhar como é que vai falar com eles e vou cobrar o Igor também dele me responder hoje. Eh, aí falando de canastro, então nos resultados desse primeiro mês e meio ali que a gente tá tem com a API,

**Erica De Goes Stols:** อ

**Elisa Basbaum De Souza Vieira:** então a gente já concluiu 86.000 1000 movimentações, movimentações eu chamo aqui baixas, renegociações e sessões, eh, que já passaram pela PI e a gente teve 79% que não teve nenhum reenvio nem ação manual.

  
  

### **00:33:38**

  

**Elisa Basbaum De Souza Vieira:** Então, elas foram 100% com sucesso do começo ao fim. Então, o quatro de quatro fundos estão com rollout concluído, essas 86.000 1 movimentações que eu comentei. E aí sobre o ponto dessas que por que que a gente não tem 100%, né, sem reenvio ou nem ação anual, a gente tem ali o normal, né, de uma rejeição, algum problema que aí normal acontecer entre os fundos e acreditas, mas também parte desse volume aqui se dá pelo que a gente herdou de problemas de estoque que a gente tinha ali na Canastra, principalmente no Tempos do e no Tempos 4, que são os fundos intermediários. Acho que principalmente aqui o tempos dois que comprou muitos outros fundos, né, que tiveram as incorporações. Eh, mas esse número ele tende a melhorar quando quanto mais a gente tiver a coisas acontecendo dentro da central de movimentações, esse controle começar a aumentar, a gente vai ter esse número sendo diminuído de rejeições. Então, a gente aumenta para a as coisas concluídas.

  
  

### **00:34:36**

  

**Elisa Basbaum De Souza Vieira:** Eh, aí a gente tem algumas entregas que ainda faltam fazer, que a gente tá com previsão até o final da semana que vem, que é aqui são alguns pedidos da própria canastra que não tinham sido pedidos antes e depois eles foram, então a gente teve que fazer com outras coisas também que a gente entende que vamos que a gente precisou fazer pra gente entregar total autonomia para operação. Então,

**Erica De Goes Stols:** M.

**Elisa Basbaum De Souza Vieira:** a parte do lastro que a gente nunca mandou paraa Canastro por API e eles começaram por API por nenhum lugar, eu acho que alguém mandava um e-mail para ele. Eu acho que até o ponto que você trouxe de a gente mandava por fora e a gente vai começar a mandar pela PI. Eh,

**Erica De Goes Stols:** Так.

**Elisa Basbaum De Souza Vieira:** essa baixa parcial na retomada é porque é um fluxo novo, então retomada era sempre feito ali por fora, baixar por instrução e etc. a gente desenvolveu a tela pro time da Renata para isso ficar automatizado.

  
  

### **00:35:27**

  

**Elisa Basbaum De Souza Vieira:** E aí, por ser um fluxo novo, a gente tá entendendo ali com a canastra ainda exatamente como é que a gente vai mandar essa informação. Então, a baixa parcial tá com problema ainda, a gente tá corrigindo. E a parte de correção manual de baixas e renegociações, então pro time ter total autonomia, então se uma baixa para rejeitada porque o custódia é errado, eles vão poder subir um CSV e corrigir e aí mandar paraa canastra. Por que que a gente tá fazendo isso no nosso fronte? não deixar eles atuarem na canastra, é pra gente ter esse controle e não descasar os estoques novamente.

**Erica De Goes Stols:** Tá bom.

**Elisa Basbaum De Souza Vieira:** E aí, E aí fica para depois a parte da baixa por decisão judicial, que também tem alguns detalhes de motivos pra gente mandar também certinho o motivo para canast. Pode falar, Rafa.

**Rafael Macedo:** Elisa, acha que tem como adicionar de alguma forma uma gestão dos estatus? Tava conversando,

  
  

### **00:36:14**

  

**Elisa Basbaum De Souza Vieira:** Que que você chama de gestão por gestão dos estados?

**Rafael Macedo:** tava conversando hoje com a Carlinha e ela me trouxe que a gente teve um problema nos estatus junto com as baixas na Canastra,

**Elisa Basbaum De Souza Vieira:** Você

**Rafael Macedo:** três dias que ficou aguardando envio, aguardando atualização, alguma coisa assim. Eh, nesses casos a gente procura a Canastra, a gente consegue verificar se eles receberam ou não, mas pensando nessa plataforma que a gente tá evoluindo, tem algo voltado para isso ou não?

**Elisa Basbaum De Souza Vieira:** diz tipo um dashboard mostrando quantos estão a a

**Rafael Macedo:** É que hoje a gente tá a nível contrato,

**Elisa Basbaum De Souza Vieira:** gente É.

**Rafael Macedo:** né? Eh, pensando em escalar o tema, fica ruim essa gestão aqui do nosso lado, tá bom? Pra gente saber o que que tá com problema. É que assim, parece que é 79%, mas os 21% ainda estão dando muito trabalho aqui pra gente no dia a dia,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Rafael Macedo:** só pra gente ter uma visão melhor.

**Elisa Basbaum De Souza Vieira:** Eh,

  
  

### **00:36:57**

  

**Rafael Macedo:** Ja.

**Elisa Basbaum De Souza Vieira:** tá. A gente tá com um problema da canastra mesmo, que a gente já tá falando com eles, que é o retorno dos web hooks. Tem muita informação que a gente tá mandando pra canasta dos web hooks.

**Erica De Goes Stols:** de quê?

**Elisa Basbaum De Souza Vieira:** É das da informação de volta da canastra. Então, tem muita coisa que a gente manda pra Canastra, eles dão concluído, só que eles não avisam a gente de volta. Aí a gente tem que ficar lá perguntando e deu problema inclusive aquela as sessões que não estão sendo baixadas, né? Então a venda de tempos pro para um alto, por exemplo, conclui, tá tudo certo, mas a Canastra não fala que deu certo a venda, a gente não dá baixa naquela sessão aqui.

**Erica De Goes Stols:** Mas isso é um problema antigo já,

**Elisa Basbaum De Souza Vieira:** A gente é

**Erica De Goes Stols:** né? esse problema de não dar baixa, de ter o problema de reconhecimento.

  
  

### **00:37:36**

  

**Elisa Basbaum De Souza Vieira:** que eles estão dando abaixo, eles não estão avisando a gente que eles fizeram.

**Erica De Goes Stols:** Ah,

**Elisa Basbaum De Souza Vieira:** E aí,

**Erica De Goes Stols:** tá,

**Elisa Basbaum De Souza Vieira:** como o sistema guarda, a gente tem que chamar eles. Então isso a gente já tá em tratativa com eles para resolver na raiz.

**Erica De Goes Stols:** tá. Uhum.

**Elisa Basbaum De Souza Vieira:** Mas sobre o ponto do Rafa, a gente pediu já pra gente replicar as tabelas. Então assim,

**Erica De Goes Stols:** Угу.

**Elisa Basbaum De Souza Vieira:** coisa a curto prazo, a gente vai ter pelo a gente consegue montar dashboards e, enfim, controle total de como está as informações, mas acho que a gente pode evoluir para uma informação ali, uma tipo uns uma central que vocês conseguem olhar, né, quanto tá pendente cada fundo. É tipo isso, né,

**Rafael Macedo:** até pra gente acionar menos vocês,

**Elisa Basbaum De Souza Vieira:** Rafa?

**Rafael Macedo:** tá? Eli,

  
  

### **00:38:16**

  

**Elisa Basbaum De Souza Vieira:** Uhum.

**Rafael Macedo:** eu acho que é no sentido de mais autonomia no time vocês terem tempo de continuar desenvolvendo e não ficar tentando

**Elisa Basbaum De Souza Vieira:** Угуm.

**Rafael Macedo:** resolver algum erro que a gente poderia puxar Canastra, entender porque que não retornou, porque teve casos, pelo que eu entendi aqui com o time que o time também não tinha recebido os status, né? ali quando a gente vai paraa canastra. Não, mas não chegou nada aqui pra gente. A gente vai ver aqui do nosso, ela tava como enviado. Outro ponto que conversando com a Renata também, ela trouxe que algumas operações a gente mandou com um código, a canastra processou com outro. Eh, eu acho que é importante estar no radar. Eh, isso foram casos de era para ser parcial, a Canastra recebeu como quitativo. E isso gerou alguns retrabalhos aqui pra gente também.

**Elisa Basbaum De Souza Vieira:** É, os da Renata, é o nosso entendimento. M. com eles do como que a gente deve mandar, porque a gente perguntou a primeira vez, eles falaram uma como é que era, a gente começou a mandar dessa forma, daí já mudou.

  
  

### **00:39:08**

  

**Elisa Basbaum De Souza Vieira:** Então tem, a gente teve problema ali nesse, nessa parte de retomada justamente pelo entendimento de como é, tá, a informação.

**Rafael Macedo:** Uhum.

**Elisa Basbaum De Souza Vieira:** No.

**Rafael Macedo:** Boa. E eu acho que isso é importante ali, porque a gente até deu umas batidas ali na canasta essa semana, porque quando a gente conversou com o Pedro ali do time do Thiago, ele retornou. Ah, mas eu verifiquei que realmente o envio que vocês mandaram não bateu com o meu processamento. Falei: "Pô, Pedro, mas são três dias depois para você avisar a gente que deu um problema, né? Eu acho que você faz o fechamento da carteira todos os dias, você já poderia ter acionado a gente falando: "Olha, tá divergente o comando com processamento". Eh, e não teve também. Então, acho que também é só alinhar ali as responsabilidades com a canasta de gente continuar o acompanhamento com eles, tá bom? que eu tô vendo que eles só estão processando do lado deles,

**Elisa Basbaum De Souza Vieira:** É, teve um inclusive que ele falou que tava certo, voltou dias depois falando que não tava.

  
  

### **00:39:52**

  

**Elisa Basbaum De Souza Vieira:** Então é complexo,

**Rafael Macedo:** tá bom?

**Elisa Basbaum De Souza Vieira:** mas boa.

**Rodrigo Silva De Carvalho:** Só para complementar o ponto da dos web hooks, apesar de estar endereçado com eles, também tem mapeado ao nosso lado um processo de monitoria mais ativo, que a ideia é não ficar esperando ser acionado pelo pela operação e sim identificar que esses retornos não vieram e ter um processo mais ativo de abertura de incidente, entre outras coisas. Então isso já tá aqui no radar e já tá endereçado nessas ações aqui do nosso lado.

**Elisa Basbaum De Souza Vieira:** Isso.

**Erica De Goes Stols:** É bom.

**Elisa Basbaum De Souza Vieira:** E aí, para finalizar o assunto das banguelas, a gente terminou outubro com 92% de renegociações aprovadas pelo Indankem novembro, o primeiro lote que a gente mandou de 20.000, 19.000 foram, não, 19.000 foram enviados e 17.000 foram aceitos. Então, a gente ainda tá na tratativa de corrigir esses últimos que não foram. Então, falando de outubro, né, a gente fechou aqui, tá? o fechamento 20/11 pelas correções dos principais juros que a gente teve que fazer até aqui o dia 20/11.

  
  

### **00:40:58**

  

**Elisa Basbaum De Souza Vieira:** Então a gente mandou 45.000 renegociações, 50.000 renegociações, 45.000 foram renegociados, 42.000 foram aprovadas e a gente teve que recalcular essa base toda na questão do principal e juros para enviar para eles. Então eles, a gente fechou 100% o assunto de outubro ali no dia 20/11 sobre o lote maior. E aí tem algumas pendentes que a gente tá enviando hoje na data na data de hoje, tá? Falando de novembro, a gente teve o primeiro ciclo com elegibilidade automática. Elegibilidade automática. Então, é o sistema, ele ele que identificou quais eram as os contratos que iam ser reestruturados dentre todas as regras de negócio que foram definidas. Então, a gente já teve o piloto validado combank. A gente mandou essas 19.000 eh eh contratos dos 54.000 elegíveis. Então, do total que a gente viu ali com a nossa elegidade automática, 54.000, a gente mandou 19.000 porque ainda tínhamos Temos que corrigir alguns dados de outubro.

  
  

### **00:42:00**

  

**Elisa Basbaum De Souza Vieira:** Então, esses 20.000 contratos eram os mesmos que a gente estava corrigindo em outubro. Esses 20.000 a gente vai mandar amanhã pro Andbank. Eh, a gente também já implementou, vai terminar a implementação pro aplicativo, então a questão pro pro cliente. E a gente já teve também no lote de 23/11 a verbação automática na data préve. Então, a teimoinha que a gente chama, que é aquela verbação que fica tentando todo dia ali a ver, já tá também funcional. E aí para dezembro a ideia é escalar e automatizar. Então a gente já tem um gadetilho automático porque a gente teve elegibidade automática, mas a gente que teve que apertar o botão. Então para dezembro a ideia é que já seja automática essa elegibilidade. E a gente também inclui a parte da PMT reduzida, que é a renegociação que diminui, mas também a verba na data prévia. Então aquela que só reestrutura depois que a verbou.

  
  

### **00:42:55**

  

**Elisa Basbaum De Souza Vieira:** Fala aí,

**Erica De Goes Stols:** Так.

**Elisa Basbaum De Souza Vieira:** Rafa.

**Rafael Macedo:** Quais são esses critérios de elegibilidade?

**Elisa Basbaum De Souza Vieira:** São aquelas regras de negócio de o contrato tem Marcela PJ, então se ele tiver uma parcela, uma dívida PJ, não reestrutura. Se só pode ser PF, são todas aquelas regrinhas para falar se um contrato é elegível ou não paraa reestruturação, tá? Depois a gente posso passar para você.

**Rafael Macedo:** Não tô mais perguntando porque desses 3.000 que foram recusados,

**Elisa Basbaum De Souza Vieira:** Exatamente.

**Rafael Macedo:** né, que vão ser reenviados hoje, eu tava dando uma olhada aqui com o time e a gente viu que na verdade não deveria ter motivo para recusar, tá bom? Quando a gente olha esses contratos, o valor presente bem que tá reportando, tem um cálculo errado, tá bom? Então não sei se daria para incluir como um critério de idade essa validação, até para já pontuar o endo ter esse retrabalho.

**Erica De Goes Stols:** Validação,

**Rafael Macedo:** Exemplo aqui do que a gente viu,

  
  

### **00:43:45**

  

**Erica De Goes Stols:** validação do cálculo. Você tá falando, Rafa?

**Rafael Macedo:** validação do cálculo. Um exemplo que a gente viu aqui era que uma parcela que vence daqui 3 anos no bbank tava com quase o valor presente igual

**Erica De Goes Stols:** Угуm.

**Rafael Macedo:** a PMT. Não fazia sentido nenhum, não tinha nenhuma curva de juros. E aí um dos critérios que teve ali que gerou acho que 2600 dos 3.000 que foram recusados, era porque o valor de aquisição que tava no nosso arquivo tava muito diferente do valor presente do que tinha nobank. Ele já tem um teto com a gente de 25% para aceitar essa divergência, mas estava muito errado comparado combank. Tem contratos lá que estão praticamente o valor presente é igual a PMT, só que o contrato tá totalmente a vencer, não tem nada vencido.

**Elisa Basbaum De Souza Vieira:** R.

**Rafael Macedo:** Então acho que seria um ponto só pra gente olhar para diminuir essa recusa, tá bom?

**Elisa Basbaum De Souza Vieira:** Eh, não, mas isso me deu uma pensamento aqui pel uma coisa que a Simone me trouxe na terça, eu acho.

  
  

### **00:44:33**

  

**Elisa Basbaum De Souza Vieira:** Simone e o Vinícius, eles também quando a gente mandou esses 20.000, eles falaram que estavam todos errados. Aí quando eu fui olhar eles tava toda a análise de valor presente era a soma de todas as PMTs. Aí eu questionei e aí eles trouxeram que a Cínca tava errada. Então será que esses também a CIA não processou alguma Reneg antiga errada?

**Rafael Macedo:** Isso pode ser porque olha eu olhei os por cima, né? né? Mas assim, a análise foi dos 2600, estão dentro trê 3.000. E quando a gente olha pros casos de outubro, que são mais 3.000 que ficaram pendentes, é quase o mesmo motivo, tá bom? Eh, eu acho que vale ajustar esse critério pra gente evitar. Se a gente vai mandar mais um lote de 20 amanhã, provavelmente vai voltar esses mesmos recusados, porque tá só no limite dos 25% e tá contornando ali o programa da Cíntia. Acho que só vale deixar no radar ali para esses próximos lotes, tá bom?

  
  

### **00:45:21**

  

**Rafael Macedo:** Porque vai ser recusado,

**Elisa Basbaum De Souza Vieira:** Так.

**Rafael Macedo:** mas do nosso lado tá efetivada a renegociação e de alguma forma vai ter que colocar no Bank.

**Elisa Basbaum De Souza Vieira:** vai começar por casar. Você já trouxe para Simone, né, esse ponto da PMT?

**Rafael Macedo:** já trouxe para Simone e já teve feita, tá bom? Esses 3.000 casos que a gente tem ali de outubro, já nesse ciclo de conciliação já tá tendo problema nas baixas.

**Elisa Basbaum De Souza Vieira:** Uhum. Tá. Não, vamos falar depois aqui pra gente entender como que a gente pode fazer isso.

**Erica De Goes Stols:** Tem um tem,

**Elisa Basbaum De Souza Vieira:** Mas

**Erica De Goes Stols:** eu falei com a Tati mais cedo também que ela tava entendendo justamente esses critérios todos, o que que deu pau ou não. Vocês estão se falando todos,

**Rafael Macedo:** Sim, sim.

**Erica De Goes Stols:** né?

**Elisa Basbaum De Souza Vieira:** Uhum.

**Rafael Macedo:** A Tati tava na reunião ontem com a gente. A gente puxou o T.

  
  

### **00:45:57**

  

**Erica De Goes Stols:** Tá bom. Beleza.

**Elisa Basbaum De Souza Vieira:** Ó aí, esse aqui já passamos. É isso.

**Erica De Goes Stols:** Boa. Tá bom, gente. Muito bom. Muito obrigada. Se vocês precisarem, então, tiverem dúvida, polígono falou X e Y, não assumam que é não assumam que é verdade. Estamos ainda em negociações. E aí, o que eu falei para vocês, vocês já podem usar porque é a parte que já teoricamente já fechou. Eles podem até voltar atrás, mas isso não significa que a gente deu OK, né? E não deveriam voltar atrás porque são pontos teoricamente fechados da negociação. A gente tá agora discutindo outras coisas.

**Elisa Basbaum De Souza Vieira:** Так.

**Erica De Goes Stols:** Aí vocês vão me puxando. E dúvidas também que eu queria só mindset nas discussões com polígono, tá? diferente. Angá até é parecido com isso, mas bem diferente de canastra que é só um gestor.

  
  

### **00:46:51**

  

**Erica De Goes Stols:** Angar é gestor e às vezes é investidor porque ele entra nas nossas mesas B, mas polígono é mais investidor do que gestor, porque a primeira operação grande que eles estão fazendo com a gente é uma negociação de um cara entendendo se quer colocar dinheiro aqui e tem bastante dinheiro, tá? vai entrar bastante grana, eles vão eles vão fundar e dar uma garantia firme de longo prazo num fundo na mesanino B de toda a

**Elisa Basbaum De Souza Vieira:** Угуm.

**Erica De Goes Stols:** captação de creditas no ano que vem, se eles aprovarem. Então, sempre que a gente tiver falando com eles, a gente não tá falando só com um parceiro da infraestrutura, a gente tá falando com o investidor. Então, que que eu tô querendo dizer com isso? é delicado, mas tipo, se a gente abre muito da cozinha ou tem dúvidas em pontos muito básicos que às vezes a gente mostra uma fragilidade num processo X, é mais delicado ali com eles do que se fosse com a canastra, entendeu?

  
  

### **00:47:44**

  

**Erica De Goes Stols:** Eh, então às vezes menos é mais. Só tem um cuidado às vezes de putz, muitas coisas que a gente quer perguntar, às vezes tá em dúvida, tal. às vezes traz para dentro de casa. Vamos perguntar, pergunta aqui primeiro na cozinha, a gente vê o que que dá para levar para eles ou não. Eh, antes da gente abrir demais ali a as portas de casa, tá bom?

**Elisa Basbaum De Souza Vieira:** Beleza. Aí só uma dúvida. Essa data de 18/12, eh, vai, ela vai realmente acontecer? a nossa expectativa já tem no contrato que dia 18/12,

**Erica De Goes Stols:** seria 15, mas como eu te falei, a gente não assinou o contrato,

**Elisa Basbaum De Souza Vieira:** tá?

**Erica De Goes Stols:** era para ter assinado ontem e eles vieram ontem com pedidos de mais dúvidas, de um de um nova novas conversas para outros temas que são tem a ver com a carteira

**Elisa Basbaum De Souza Vieira:** Ah.

**Erica De Goes Stols:** e com a análise deles de creditas.

  
  

### **00:48:31**

  

**Erica De Goes Stols:** O Emoiu tava com todos os pontos, literalmente todos os pontos batidos. a gente fechou todos os pontos negociais e só tava traduzindo no documento que era para as duas partes assinarem ontem e aí veio isso. Então também tem um outro fator. A gente precisa ainda engajar algum investidor sênnior para essa operação. Eles talvez vão ficar com a sênior também e aí aí seria viável liquidar em dezembro. Mas quanto mais o tempo passa, mais difícil é a gente conseguir liquidar um volume grande em dezembro. Mas algum volume a gente liquidaria. talvez fizesse ali uma primeira liquidação menor que a parcela de mesaninos deles, por exemplo.

**Elisa Basbaum De Souza Vieira:** Так.

**Erica De Goes Stols:** Isso supondo que tudo feche pelas conversas de ontem e de hoje, eu chuto que se se tudo correr bem, deveria ser algo que até o começo da semana, tipo, atrasou uma semana, ao invés de assinar ontem, putz, assinaríamos segundo ou terça.

**Elisa Basbaum De Souza Vieira:** Ah.

  
  

### **00:49:29**

  

**Erica De Goes Stols:** E mas ainda mantendo o mesmo target de datas. E aí, como eu falei para vocês, isso vocês não podem falar para eles, mas eu já falei pra pessoa que a gente tá negociando, mas tipo, o Igor não precisa saber. Eh, a gente, eu já tinha falado para eles que se a gente ainda demorasse mais para assinar, que a gente tinha outros players que queriam também cotar a operação e que eu não tinha acionado porque eles estavam sendo rápidos antes, então a gente acionou outros players. Então, agora a gente tem, na verdade, uma concorrência. Eh, pode ser que a gente acabe não fechando com eles, fechando, sei lá, comar, que aí são os amiguinhos que vocês já conhecem, ou fechando com algum outro. Eh, mas a ideia é acho que mais provável é um desses dois, tá? E o mais provável é que seja a própria polígono mesmo. Mas vamos ver,

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Erica De Goes Stols:** eu vou deixando vocês a par. Vai, vai evoluir rápido aí os próximos dias.

**Elisa Basbaum De Souza Vieira:** Fechado.

**Ana Lucia:** Valeu, gente. Beijo. Tchau. Tchau.

**Elisa Basbaum De Souza Vieira:** Deu.

**Erica De Goes Stols:** Beijo.

**Rafael Macedo:** Linho,

**Elisa Basbaum De Souza Vieira:** Tchau.

**Rafael Macedo:** tá lindo.

**Erica De Goes Stols:** Obrigada. Yeah.

  
  

### **A transcrição foi encerrada após 00:50:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr